# PROMPT ДЛЯ CURSOR AI → СОБЕРИ ТЕЛЕГРАМ-БОТА С RAG-ПАМЯТЬЮ

Ты — senior full-stack инженер. Собери **production-ready Telegram-бот** (Node.js 20 + TypeScript) с RAG-памятью и таблицей цен/категорий. Бот говорит **по-русски**. Поведение строгое (см. правила). Код чистый, модульный, с DI, логированием и тестами. Готов к деплою в Docker.

## 0) Технологии и стандарты

* **Runtime:** Node.js 20, TypeScript, ESM.
* **Telegram SDK:** `telegraf` (scene-free, midware-first).
* **LLM:** OpenAI Responses API (GPT-4.1/4o-mini) через `openai` npm.
* **Embeddings:** `text-embedding-3-large`.
* **Векторка:** Pinecone SDK (или HTTP, если удобнее).
* **Хранилище диалогов:** Redis (кратко, TTL 7 дней) + Pinecone (долго).
* **Таблица цен/категорий:** Google Sheets как CSV-публичная ссылка **или** локальный CSV. Источник истины — **CarsMatrix**.
* **Alias-нормализация моделей:** CSV `aliases.csv`.
* **Логи:** `pino` (JSON), корелл. по chat\_id, req\_id.
* **Тесты:** Vitest + supertest (юнит/интеграционные).
* **Докер:** multi-stage build, `docker-compose.yml` (bot+redis).
* **Стиль:** ESLint + Prettier, strict TS.

## 1) .env (обязательно валидируй Zod'ом при старте)

```
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
MANAGERS_CHAT_ID=-100123456789  # групповой чат менеджеров
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4o-mini
OPENAI_EMBED_MODEL=text-embedding-3-large

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_ENVIRONMENT=us-east-1
PINECONE_INDEX=cars_rag

# Таблица цен/категорий
CARS_MATRIX_CSV_URL=https://docs.google.com/spreadsheets/d/.../pub?output=csv
ALIASES_CSV_URL=https://.../aliases.csv  # можно пусто

# Опции
GREETING_PAUSE_SEC=90
DIALOG_TTL_SEC=604800
```

## 2) Структура проекта

```
/src
  /config/env.ts
  /core/logger.ts
  /core/openai.ts
  /core/pinecone.ts
  /core/redis.ts
  /data/carsMatrix.ts         # загрузка/кеш таблицы
  /data/aliases.ts
  /nlp/intent.ts              # классификация намерений
  /nlp/normalize.ts           # нормализация марка/модель
  /rag/retriever.ts           # embed + pinecone query
  /rag/upsert.ts              # upsert диалогов
  /bot/middlewares.ts         # rate-limit, logging, guard
  /bot/reply.ts               # форматы ответов
  /bot/managerPush.ts         # сводка менеджерам
  /bot/rules.ts               # бизнес-правила
  /bot/index.ts               # инициализация telegraf
  /server/health.ts           # /healthz
  index.ts
/tests
Dockerfile
docker-compose.yml
```

## 3) Модель данных (CarsMatrix)

CSV-таблица (источник истины):

* `make` (строка)
* `model` (строка)
* `category` (enum: `can` | `can_with_notes` | `partners` | `no`)
* `price_from` (число, ₽)
* `eta_days` (число)
* `requirements` (строка, что запросить у клиента)
* `owner` (enum: `we` | `partner`)

Правила:

* Если записи нет — отвечаем «ориентировочно от X ₽» по марке/классу (X = медиана по близким моделям или дефолт, например 15000), **но** просим фото + год + версия ПО.
* Источник цен — **только** CarsMatrix. Любые «25 000 ₽» из головы — запретить регэксп-фильтром в before-send.

## 4) Правила поведения бота (строго)

* Платформа: Telegram.
* Язык: русский.
* Если входящее сообщение — **«здравствуйте/добрый день/привет»** и ничего больше → ответ «Здравствуйте!» **без** предложений, затем **таймер-пауза** `GREETING_PAUSE_SEC` и ожидание следующего сообщения.
* Больше вопросов о потребностях. Не давить офферами.
* Если речь о русификации — **всегда** спросить: **марка, модель, год выпуска**; попросить **фото включённой мультимедиа (главный экран) и версию ПО**.
* **Никогда** не предлагать YouTube и SIM-карту.
* Цены — **только** «ориентировочно от {price\_from} ₽», пока не присланы фото/год/версия.
* Категории:

  * `can` — делаем сами;
  * `can_with_notes` — делаем, но сначала требуем доп. данные (фото/версия и т.п.);
  * `partners` — можем через партнёров; собираем данные и **передаём менеджеру**;
  * `no` — вежливый отказ + предложить альтернативу/партнёра (без цены).
* Триггеры перевода на менеджера: клиент дал контакт, подтвердил готовность/запись, категория `partners` или «сложный случай».
* В Telegram-чат менеджеров отправлять **сводку** (см. шаблон).

## 5) Интеллект: Intent + RAG

### 5.1 Intent classifier (`/nlp/intent.ts`)

* Вызов OpenAI (малой моделью) на классификацию:

  * intents: `greeting` | `rus` | `diagnostic` | `autostart` | `other`
  * Извлекать: сырые `make`, `model`, `year`, признаки фото/версии ПО.
  * Нормализовать через `aliases` (Geely/Жили/Atlas/Monjaro и т.д.).

### 5.2 RAG (`/rag/retriever.ts`)

* Embed запроса + нормализованные make/model/year.
* Запрос в Pinecone (top-k=8, alpha=MMR).
* Объединить найденные срезы + строку CarsMatrix для make/model (если есть).
* Вернуть `vector_context` (<= 1200 токенов) и `cars_row` (структура из матрицы).

### 5.3 Системный промпт (inject в каждый ответ)

```
Ты — ассистент автосервиса. Пиши кратко, по-русски, без эмодзи, без маркдауна.
Если сообщение — только приветствие, просто поздоровайся. Ничего не предлагай.
Задавай вопросы о потребностях. Для русификации всегда спроси марку, модель, год, фото включённой мультимедиа и версию ПО.
Не предлагай YouTube и SIM-карту — никогда.
Цены бери только из cars_row.price_from. Формулируй: «ориентировочно от X ₽» до уточнения данных.
Следуй категории: can / can_with_notes / partners / no.
Если клиент готов — запроси контакт или предложи перевести на менеджера.
Контекст ниже приоритетнее общих знаний LLM.

[cars_row]
{{cars_row}}

[vector_context]
{{vector_context}}
```

Перед отправкой ответа запусти фильтр:

* запретить точные «25 000»/«25000»/«25к» и пр. (регэксп),
* запретить слова `YouTube`, `сим-карта`, `sim`.

## 6) Сводка менеджерам ( `/bot/managerPush.ts` )

Формат:

```
Новый лид (Telegram)
Услуга: {{intent}}
Марка/модель/год: {{make}} {{model}} {{year || 'не указал'}}
Категория: {{category}} (мы/партнёр/нельзя)
Ориентир: {{price_from ? `от ${price_from} ₽` : 'н/д'}}
Получено: фото экрана {{has_photo ? 'да' : 'нет'}}, версия ПО {{has_fw ? 'да' : 'нет'}}
Нужно запросить: {{missing_fields}}
Чат: @username / id={{chat_id}}
```

## 7) Локальная память диалога

* **Redis**: `dialog:{chat_id}` → последние 10 сообщений (роль, текст, ts). TTL = `DIALOG_TTL_SEC`.
* **Pinecone upsert**: после каждого шага добавляй конспект (без персональных данных) как документ с мета (chat\_id, intent, make/model, category).

## 8) Поток обработки в `bot/index.ts`

1. Лог + нормализация входящего апдейта.
2. Если `greetingOnly(message)` → «Здравствуйте!» + setTimeout (pause) и `return`.
3. `intent = classify(message)`; `norm = normalize(make/model/year)`.
4. `cars = CarsMatrix.find(norm)`; `ctx = retriever.build(message+norm)`.
5. `answer = openai.generate(systemPrompt, ctx, cars, dialog_summary)`.
6. Прогон через фильтр (бан слов/цен).
7. `telegraf.reply(answer)`; сохраняем в Redis + Pinecone.
8. Если `handoverNeeded(intent, cars.category, answer)` → `pushToManagers()`.

## 9) Обработка фото

* При получении фото — скачай файл, сохрани URL/файл\_id в Redis, пометь `has_photo=true`.
* Сообщения-подсказки: «Пришлите, пожалуйста, **включённый** главный экран мультимедиа» + короткий чек-лист.

## 10) CarsMatrix и Aliases

* При старте — подтянуть CSV по URL, кешировать в памяти, обновлять раз в 10 минут.
* Если URL пуст — читать `./seed/cars_matrix.csv`, `./seed/aliases.csv`.
* Нормализация: к нижнему регистру, обрезка пробелов, синонимы из `aliases`.

## 11) Тесты (Vitest)

* **intent.spec.ts** — грамотно ловит greeting/рус/другое; извлекает make/model/year из вариативных названий (Geely/Жили/Monjaro/Монжаро и пр.).
* **rules.spec.ts** — приветствие → только «Здравствуйте!», без офферов; русификация → всегда запрос год+фото+версия; `partners` → хэндовер.
* **filters.spec.ts** — блок «25 000/25к», запрет YouTube/SIM.
* **matrix.spec.ts** — выбор цены «от X ₽» только из матрицы, фолбэк при отсутствии модели.
* **rag.spec.ts** — retriever возвращает ≤1200 токенов контекста; upsert диалогов.

## 12) Доп. требования качества

* Все публичные функции с JSDoc.
* Обработка ошибок: retry (экспоненциальный) для OpenAI/Pinecone/CSV.
* Лимиты: троттлинг по chat\_id (не более 1 ответа / 2 сек).
* Конфигурируемые таймауты (OpenAI 30s).
* Healthcheck `/healthz` (возвращает ok + подключение к Redis/Pinecone).
* Команда `/debug` (только для админов): показать распарсенные make/model/year, категорию, price\_from и причину handover.

## 13) Примеры сообщений (шаблоны)

* **Приветствие:** «Здравствуйте! Скажите, какая у вас марка и модель авто, и по какому вопросу нужна помощь?»
* **Запрос данных (русификация):** «Подскажите марку, модель и год выпуска. Пришлите, пожалуйста, фото включённой мультимедиа (главный экран) и версию ПО — так назову точные сроки и стоимость.»
* **Цена до уточнений:** «Ориентировочно от {{price\_from}} ₽. Точную стоимость скажу после фото экрана и версии ПО.»
* **Передача менеджеру:** «Могу передать ваш запрос специалисту, он уточнит детали и предложит время. Оставьте, пожалуйста, контактный номер или удобный Telegram.»

## 14) Что сгенерировать

1. Полный код проекта по структуре выше.
2. Скрипт импорта/обновления CarsMatrix и Aliases из CSV-URL.
3. RAG-retriever + upsert в Pinecone.
4. Фильтры запрещённых фраз/цен.
5. Менеджерская сводка в Telegram.
6. Dockerfile + docker-compose (bot+redis).
7. README.md с локальным запуском и деплоем (env, webhooks, настройки).
8. 10+ тестов Vitest (см. п.11).

Сделай всё сразу, без заглушек. По умолчанию используй `OPENAI_MODEL=gpt-4o-mini`. Код должен запускаться `pnpm dev`/`pnpm start`, тесты `pnpm test`.