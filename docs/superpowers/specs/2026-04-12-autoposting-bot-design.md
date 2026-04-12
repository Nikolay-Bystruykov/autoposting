# Autoposting Telegram Bot — Design Spec

**Date:** 2026-04-12  
**Stack:** Laravel (PHP), Vue 3 (TMA), Ollama (Qwen 2.5), HuggingFace Inference API, Docker Compose

---

## Overview

Система автоматического постинга в несколько Telegram-каналов. Управление через два интерфейса:
1. **TMA (Telegram Mini App)** — полноценная панель настроек, открывается кнопкой прямо в Telegram
2. **Бот в чате + inline keyboards** — быстрые действия: одобрить пост, поставить на паузу, одобрить идею

Бэкенд на Laravel генерирует контент через локальную LLM (Ollama + Qwen 2.5), собирает материалы из RSS-лент и Telegram-каналов, публикует посты по расписанию. Посты не должны выглядеть как написанные AI.

---

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│              Telegram Client (пользователь)                 │
│                                                            │
│   ┌──────────────────────┐   ┌────────────────────────┐   │
│   │  TMA (Vue 3 SPA)     │   │  Bot Chat              │   │
│   │  Полные настройки    │   │  Inline keyboards      │   │
│   │  Каналы / Расписание │   │  Одобрить / Отклонить  │   │
│   │  Стиль / Источники   │   │  Пауза / Идеи          │   │
│   │  Идеи / История      │   │                        │   │
│   └──────────┬───────────┘   └────────────┬───────────┘   │
└──────────────┼────────────────────────────┼───────────────┘
               │ HTTPS (API)                │ Webhook
               ▼                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Laravel App                            │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  API Routes  │  │ Bot Webhook  │  │    Scheduler     │  │
│  │  /api/v1/…  │  │  Handler     │  │  (каждую минуту) │  │
│  └──────┬──────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                │                    │            │
│         └────────────────┴────────────────────┘            │
│                          │                                  │
│               ┌──────────▼──────────┐                      │
│               │   GeneratePostJob   │  (Queue Worker)      │
│               └──┬──────────────┬───┘                      │
│                  │              │                          │
│       ┌──────────▼───┐  ┌───────▼─────────┐               │
│       │ContentParser │  │  OllamaService  │               │
│       │ RSS + TG     │  │  (Qwen 2.5)     │               │
│       └──────────────┘  └───────┬─────────┘               │
│                                 │                          │
│                        ┌────────▼────────┐                 │
│                        │  ImageService   │                 │
│                        │  (HuggingFace)  │                 │
│                        └────────┬────────┘                 │
│                                 │                          │
│                        ┌────────▼────────┐                 │
│                        │ TelegramService │                 │
│                        │  (Bot API)      │                 │
│                        └─────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Two Interfaces

### TMA (Telegram Mini App)

Vue 3 SPA, собирается в статику, раздаётся Laravel через `/tma` маршрут или nginx.

- Открывается через кнопку `⚙️ Управление` в боте (MenuButton)
- Авторизация: валидация `initData` из Telegram Web App SDK на бэкенде
- Использует REST API `/api/v1/…`

**Экраны TMA:**
```
/               — список каналов
/channels/new   — добавить канал
/channels/:id   — дашборд канала
  /style        — настройка стиля и тона
  /sources      — RSS и TG-источники
  /schedule     — правила расписания
  /ideas        — список идей (генерация, одобрение)
  /history      — история постов
/posts/:id      — просмотр и редактирование поста
```

### Bot Chat + Inline Keyboards

Бот обрабатывает команды и callback_query от кнопок. Используется для уведомлений и быстрых действий.

**Команды:**
```
/start          — приветствие + кнопка открыть TMA
/channels       — список каналов с кнопками управления
/ideas          — список ожидающих идей
/pause <name>   — поставить канал на паузу
/resume <name>  — возобновить канал
```

**Inline keyboard сценарии:**

1. **Moderation mode** — при генерации поста бот присылает превью с кнопками:
   ```
   [✅ Опубликовать]  [✏️ Редактировать]  [❌ Отклонить]
   ```
   "Редактировать" открывает TMA на экране `/posts/:id`.

2. **Новая идея** — бот присылает сгенерированную идею:
   ```
   [👍 Одобрить]  [👎 Отклонить]  [📅 Запланировать]
   ```

3. **Управление каналом:**
   ```
   [⏸ Пауза]  [▶️ Возобновить]  [⚙️ Открыть настройки]
   ```

---

## Entities

Все обращения к БД только через Entity-классы. Прямые запросы через Eloquent вне Entity запрещены.

### ChannelEntity
Telegram-канал с настройками стиля и конфигурацией.

**Поля:** `id`, `name`, `bot_token`, `chat_id`, `owner_telegram_id`, `topic`, `style_config` (JSON), `image_enabled`, `moderation_mode`, `is_active`, `created_at`, `updated_at`

`owner_telegram_id` — Telegram ID владельца, которому бот шлёт уведомления и inline keyboards.

**style_config JSON:**
```json
{
  "tone": "разговорный | экспертный | провокационный | нейтральный",
  "voice": "от автора | обезличенно | от редакции",
  "example_posts": ["пример 1", "пример 2"],
  "forbidden_phrases": ["в заключение", "следует отметить"]
}
```

**Методы:** `getById`, `getAllActive`, `getByOwnerId`, `create`, `update`, `getStyleConfig`, `setActive`

### ContentSourceEntity
Источник контента (RSS или Telegram-канал).

**Поля:** `id`, `channel_id`, `type` (rss|telegram_channel), `url`, `telegram_username`, `last_fetched_at`

**Методы:** `getByChannelId`, `create`, `delete`, `updateLastFetchedAt`

### ScheduleEntity
Правило расписания публикаций.

**Поля:** `id`, `channel_id`, `type` (fixed|random_window|weekdays), `config` (JSON), `is_active`, `paused_until`

Одна строка = одно правило публикации. Для нескольких постов в день создаётся несколько строк для одного канала.

**config JSON (примеры):**
```json
// fixed — каждый день в 11:00
{"time": "11:00"}

// random_window — каждый день, время случайное в окне
{"from": "10:00", "to": "13:00"}

// weekdays — только в указанные дни
{"days": ["mon", "wed", "fri"], "time": "18:00"}
```

**Методы:** `getByChannelId`, `getActiveDueNow`, `create`, `update`, `pause`, `resume`

### PostIdeaEntity
Идея поста, сгенерированная AI, ожидающая одобрения.

**Поля:** `id`, `channel_id`, `title`, `body_draft`, `status` (pending|approved|rejected|published), `scheduled_at`, `created_at`

**Методы:** `getByChannelId`, `getPending`, `create`, `approve`, `reject`, `markPublished`

### PostEntity
Запланированный или опубликованный пост.

**Поля:** `id`, `channel_id`, `post_idea_id` (nullable), `text`, `image_url` (nullable), `source_content` (JSON), `status` (draft|scheduled|published|failed), `scheduled_at`, `published_at`, `telegram_message_id`, `created_at`

**Методы:** `getByChannelId`, `getScheduledBefore`, `create`, `markPublished`, `markFailed`, `getHistory`

---

## Services

### OllamaService
HTTP-клиент к Ollama API (`http://ollama:11434`).

- `generatePost(string $prompt): string` — основная генерация поста
- `humanize(string $text): string` — второй проход для удаления AI-клише
- `generateIdeas(string $topic, string $style, int $count = 10): array` — генерация идей

### TelegramService
Работа с Telegram Bot API — публикация в каналы и общение с владельцем.

- `sendMessage(string $botToken, string $chatId, string $text, ?array $keyboard = null): int`
- `sendPhoto(string $botToken, string $chatId, string $text, string $imageUrl, ?array $keyboard = null): int`
- `editMessage(string $botToken, string $chatId, int $messageId, string $text, ?array $keyboard = null): void`
- `fetchChannelPosts(string $username, int $limit = 20): array`
- `answerCallbackQuery(string $botToken, string $callbackQueryId, string $text): void`

### BotNotificationService
Отправка уведомлений владельцу с inline keyboards.

- `notifyDraftPost(PostEntity $post): void` — пост ожидает одобрения
- `notifyNewIdea(PostIdeaEntity $idea): void` — новая идея ожидает одобрения
- `notifyPublished(PostEntity $post): void` — пост опубликован

### BotWebhookHandler
Обработка входящих update от Telegram (команды + callback_query).

- `handleUpdate(array $update): void`
- Диспетчеризует на команды (`/start`, `/channels` и т.д.) и callback_query (`post:approve:123`, `idea:reject:456`)

### ContentParserService
- `fetchRss(string $url): array`
- `fetchTelegramChannel(string $username): array`
- `collectForChannel(int $channelId): array`

### ImageService
- `generate(string $prompt): string` — HuggingFace Inference API
- Модель: `stabilityai/stable-diffusion-xl-base-1.0`

### PromptBuilderService
- `buildPostPrompt(ChannelEntity $channel, array $sourceContent): string`
- `buildHumanizePrompt(string $text, ChannelEntity $channel): string`
- `buildIdeasPrompt(ChannelEntity $channel): string`

### TmaAuthService
- `validateInitData(string $initData, string $botToken): array` — валидирует подпись Telegram, возвращает данные пользователя

---

## Post Generation Pipeline

```
1. Scheduler (каждую минуту)
   └── ScheduleEntity::getActiveDueNow() → список каналов к публикации
   └── Dispatch GeneratePostJob для каждого

2. GeneratePostJob (Queue Worker)
   └── ContentParserService::collectForChannel()
   └── PromptBuilderService::buildPostPrompt()
   └── OllamaService::generatePost()
   └── OllamaService::humanize()
   └── ImageService::generate() (если channel->image_enabled)
   └── Если moderation_mode=true:
       → PostEntity::create(status=draft)
       → BotNotificationService::notifyDraftPost()  ← inline keyboard в чат
   └── Если moderation_mode=false:
       → TelegramService::sendMessage/sendPhoto()
       → PostEntity::create(status=published)
       → BotNotificationService::notifyPublished()
```

---

## API Routes (Laravel → TMA)

```
POST /api/v1/auth/validate          — валидация initData

GET  /api/v1/channels               — список каналов
POST /api/v1/channels               — создать канал
GET  /api/v1/channels/{id}          — данные канала
PUT  /api/v1/channels/{id}          — обновить канал
PUT  /api/v1/channels/{id}/style    — сохранить стиль
POST /api/v1/channels/{id}/toggle   — вкл/выкл канал

GET  /api/v1/channels/{id}/sources          — источники
POST /api/v1/channels/{id}/sources          — добавить источник
DELETE /api/v1/channels/{id}/sources/{sid}  — удалить источник

GET  /api/v1/channels/{id}/schedules        — расписания
POST /api/v1/channels/{id}/schedules        — добавить правило
PUT  /api/v1/channels/{id}/schedules/{sid}  — обновить правило
DELETE /api/v1/channels/{id}/schedules/{sid}

POST /api/v1/channels/{id}/ideas/generate   — сгенерировать идеи
GET  /api/v1/channels/{id}/ideas            — список идей
POST /api/v1/ideas/{id}/approve             — одобрить
POST /api/v1/ideas/{id}/reject              — отклонить

GET  /api/v1/channels/{id}/history          — история постов
GET  /api/v1/posts/{id}                     — пост для редактирования
PUT  /api/v1/posts/{id}                     — сохранить правки
POST /api/v1/posts/{id}/publish             — опубликовать вручную
POST /api/v1/posts/{id}/reject              — отклонить черновик
```

---

## Bot Webhook Route

```
POST /webhook/{token}   — Telegram шлёт update сюда
```

`{token}` — секретный токен для защиты от посторонних запросов.

---

## "Human-like" Post Strategy

Каждый канал имеет `style_config` с:
- **tone** — тон текста
- **voice** — от чьего лица пишется
- **example_posts** — 3–5 реальных примеров постов канала (модель учится на них)
- **forbidden_phrases** — список шаблонных AI-фраз для исключения

Промпт включает примеры и запреты. После генерации — второй проход `humanize()` убирает оставшиеся клише.

---

## Database Schema

```sql
channels (id, name, bot_token, chat_id, owner_telegram_id, topic, style_config, image_enabled, moderation_mode, is_active, created_at, updated_at)
content_sources (id, channel_id, type, url, telegram_username, last_fetched_at)
schedules (id, channel_id, type, config, is_active, paused_until)
post_ideas (id, channel_id, title, body_draft, status, scheduled_at, created_at)
posts (id, channel_id, post_idea_id, text, image_url, source_content, status, scheduled_at, published_at, telegram_message_id, created_at)
```

Без foreign keys на уровне БД. Целостность обеспечивается в Entity-методах.

---

## Docker Compose Services

```yaml
services:
  app:        # Laravel + PHP-FPM
  nginx:      # Web server + отдаёт TMA статику
  mysql:      # Database
  redis:      # Queue driver
  queue:      # Laravel Queue Worker
  scheduler:  # Laravel Scheduler (runs every minute)
  ollama:     # Ollama with Qwen 2.5 model
```

HuggingFace Inference API вызывается через HTTP — отдельный контейнер не нужен.

---

## Out of Scope

- Мультипользовательность — одна установка, один владелец
- Аналитика и статистика постов
- A/B тестирование контента
- Fine-tuning модели
