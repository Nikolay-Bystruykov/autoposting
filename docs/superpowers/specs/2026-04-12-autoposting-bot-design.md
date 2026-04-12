# Autoposting Telegram Bot — Design Spec

**Date:** 2026-04-12  
**Stack:** Laravel (PHP), Ollama (Qwen 2.5), HuggingFace Inference API, Docker Compose

---

## Overview

Веб-приложение на Laravel для автоматического постинга в несколько Telegram-каналов. Бот генерирует контент через локальную LLM (Ollama + Qwen 2.5), собирает материалы из RSS-лент и Telegram-каналов, публикует посты по расписанию. Посты должны выглядеть как написанные человеком.

---

## Architecture

Монолитное Laravel-приложение. Ollama запускается как отдельный Docker-контейнер, Laravel обращается к нему по HTTP.

```
┌─────────────────────────────────────────────────────┐
│                   Web Panel (Blade)                  │
│  Каналы │ Расписание │ Идеи постов │ История │ Стиль │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│                  Laravel App                         │
│                                                      │
│  Scheduler ──► PostScheduleJob                       │
│                      │                              │
│           ┌──────────▼──────────┐                   │
│           │   GeneratePostJob   │  (Queue Worker)   │
│           └──┬──────────────┬───┘                   │
│              │              │                       │
│    ┌─────────▼───┐   ┌──────▼──────────┐            │
│    │ContentParser│   │  OllamaService  │            │
│    │ RSS + TG    │   │  (Qwen 2.5)     │            │
│    └─────────────┘   └──────┬──────────┘            │
│                             │                       │
│                    ┌────────▼────────┐               │
│                    │  ImageService   │               │
│                    │  (HuggingFace)  │               │
│                    └────────┬────────┘               │
│                             │                       │
│                    ┌────────▼────────┐               │
│                    │ TelegramService │               │
│                    │  (Bot API)      │               │
│                    └─────────────────┘               │
└──────────────────────────────────────────────────────┘
```

---

## Entities

Все обращения к БД только через Entity-классы. Прямые запросы через Eloquent вне Entity запрещены.

### ChannelEntity
Telegram-канал с настройками стиля и конфигурацией.

**Поля:** `id`, `name`, `bot_token`, `chat_id`, `topic`, `style_config` (JSON), `image_enabled`, `moderation_mode`, `is_active`, `created_at`, `updated_at`

**style_config JSON:**
```json
{
  "tone": "разговорный | экспертный | провокационный | нейтральный",
  "voice": "от автора | обезличенно | от редакции",
  "example_posts": ["пример 1", "пример 2"],
  "forbidden_phrases": ["в заключение", "следует отметить"]
}
```

**Методы:** `getById`, `getAllActive`, `create`, `update`, `getStyleConfig`, `setActive`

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
Работа с Telegram Bot API.

- `sendMessage(string $botToken, string $chatId, string $text): int` — возвращает message_id
- `sendPhoto(string $botToken, string $chatId, string $text, string $imageUrl): int`
- `fetchChannelPosts(string $username, int $limit = 20): array` — парсинг постов из канала

### ContentParserService
Сбор материалов из источников.

- `fetchRss(string $url): array` — последние статьи из RSS
- `fetchTelegramChannel(string $username): array` — делегирует в TelegramService
- `collectForChannel(int $channelId): array` — собирает со всех источников канала

### ImageService
Генерация изображений через HuggingFace Inference API (бесплатный tier).

- `generate(string $prompt): string` — возвращает URL или base64 изображения
- Модель: `stabilityai/stable-diffusion-xl-base-1.0` через HuggingFace

### PromptBuilderService
Сборка промптов из конфигурации канала.

- `buildPostPrompt(ChannelEntity $channel, array $sourceContent): string`
- `buildHumanizePrompt(string $text, ChannelEntity $channel): string`
- `buildIdeasPrompt(ChannelEntity $channel): string`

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
   └── Если moderation_mode=true → PostEntity::create(status=draft)
   └── Если moderation_mode=false → TelegramService::sendMessage/sendPhoto()
                                  → PostEntity::create(status=published)
```

---

## Scheduling Types

| Тип | Описание |
|-----|----------|
| `fixed` | Каждый день в конкретное время |
| `random_window` | Каждый день, время случайное в заданном окне |
| `weekdays` | Только в указанные дни недели |

Поддержка паузы: `paused_until` — канал не публикует до указанной даты.

---

## Web Panel Routes

```
GET  /channels                        — список каналов
GET  /channels/create                 — форма создания
POST /channels                        — сохранить канал
GET  /channels/{id}/style             — настройка стиля
POST /channels/{id}/style             — сохранить стиль
GET  /channels/{id}/sources           — источники контента
POST /channels/{id}/sources           — добавить источник
DELETE /channels/{id}/sources/{sid}   — удалить источник
GET  /channels/{id}/schedule          — правила расписания
POST /channels/{id}/schedule          — сохранить расписание
GET  /channels/{id}/ideas             — список идей
POST /channels/{id}/ideas/generate    — сгенерировать новые идеи
POST /channels/{id}/ideas/{iid}/approve   — одобрить идею
POST /channels/{id}/ideas/{iid}/reject    — отклонить идею
GET  /channels/{id}/history           — история постов
GET  /posts/{id}                      — просмотр/редактирование поста
POST /posts/{id}/publish              — опубликовать вручную (moderation mode)
```

---

## "Human-like" Post Strategy

Каждый канал имеет `style_config` с:
- **tone** — тон текста
- **voice** — от чьего лица пишется
- **example_posts** — 3–5 реальных примеров постов канала (модель учится на них)
- **forbidden_phrases** — список шаблонных AI-фраз для исключения

Промпт включает примеры и запреты. После генерации — второй проход `humanize()` убирает оставшиеся клише.

Режим **moderation** позволяет просмотреть пост перед публикацией — редактировать и отправлять вручную.

---

## Database Schema

```sql
channels (id, name, bot_token, chat_id, topic, style_config, image_enabled, moderation_mode, is_active, created_at, updated_at)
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
  nginx:      # Web server
  mysql:      # Database
  redis:      # Queue driver
  queue:      # Laravel Queue Worker
  scheduler:  # Laravel Scheduler (runs every minute)
  ollama:     # Ollama with Qwen 2.5 model
```

HuggingFace Inference API вызывается через HTTP — отдельный контейнер не нужен.

---

## Out of Scope

- Авторизация/мультипользовательность — одна установка, один пользователь
- Аналитика и статистика постов
- A/B тестирование контента
- Fine-tuning модели
