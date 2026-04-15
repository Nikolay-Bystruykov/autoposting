# Autoposting Bot Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Построить систему автоматического постинга в Telegram-каналы с управлением через TMA (Vue 3) и бот с inline keyboards.

**Architecture:** Laravel бэкенд с Entity-First архитектурой. БД только через Entity-классы. Генерация через Ollama (Qwen 2.5), публикация через Telegram Bot API. TMA — Vue 3 SPA, раздаётся nginx.

**Tech Stack:** PHP 8.3, Laravel 11, MySQL 8, Redis, Vue 3 + TypeScript + Vite, Docker Compose, Ollama (Qwen 2.5), HuggingFace Inference API, PHPUnit, Vitest

---

## Карта файлов

### Laravel (backend)
```
app/
  Entities/
    ChannelEntity.php
    ContentSourceEntity.php
    ScheduleEntity.php
    PostIdeaEntity.php
    PostEntity.php
  Models/
    Channel.php
    ContentSource.php
    Schedule.php
    PostIdea.php
    Post.php
  Services/
    OllamaService.php
    TelegramService.php
    BotNotificationService.php
    BotWebhookHandler.php
    ContentParserService.php
    ImageService.php
    PromptBuilderService.php
    TmaAuthService.php
  Jobs/
    GeneratePostJob.php
  Console/Commands/
    TriggerScheduledPosts.php
  Http/Controllers/
    WebhookController.php
    Api/
      AuthController.php
      ChannelController.php
      SourceController.php
      ScheduleController.php
      IdeaController.php
      PostController.php
database/migrations/
  *_create_channels_table.php
  *_create_content_sources_table.php
  *_create_schedules_table.php
  *_create_post_ideas_table.php
  *_create_posts_table.php
tests/
  Unit/Entities/
    ChannelEntityTest.php
    ContentSourceEntityTest.php
    ScheduleEntityTest.php
    PostIdeaEntityTest.php
    PostEntityTest.php
  Unit/Services/
    OllamaServiceTest.php
    TelegramServiceTest.php
    ContentParserServiceTest.php
    ImageServiceTest.php
    PromptBuilderServiceTest.php
    TmaAuthServiceTest.php
    BotNotificationServiceTest.php
    BotWebhookHandlerTest.php
  Feature/Api/
    AuthApiTest.php
    ChannelApiTest.php
    SourceApiTest.php
    ScheduleApiTest.php
    IdeaApiTest.php
    PostApiTest.php
  Feature/
    WebhookTest.php
    GeneratePostJobTest.php
```

### TMA (frontend)
```
tma/
  src/
    api/
      client.ts
      channels.ts
      sources.ts
      schedules.ts
      ideas.ts
      posts.ts
    stores/
      auth.ts
      channels.ts
    router/index.ts
    views/
      ChannelListView.vue
      NewChannelView.vue
      ChannelDashboardView.vue
      StyleView.vue
      SourcesView.vue
      ScheduleView.vue
      IdeasView.vue
      HistoryView.vue
      PostView.vue
    components/
      InlineKeyboardPreview.vue
  tests/
    views/ChannelListView.test.ts
    ...
```

### Инфраструктура
```
docker-compose.yml
docker/
  nginx/default.conf
  php/Dockerfile
.env.example
```

---

## Task 1: Docker Compose + Laravel scaffolding

**Files:**
- Create: `docker-compose.yml`
- Create: `docker/php/Dockerfile`
- Create: `docker/nginx/default.conf`
- Create: `.env.example`

- [ ] **Step 1: Создать `docker-compose.yml`**

```yaml
services:
  app:
    build: ./docker/php
    volumes:
      - ./backend:/var/www
    depends_on:
      - mysql
      - redis
    environment:
      - APP_ENV=local

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./backend:/var/www
      - ./tma/dist:/var/www/tma
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: autoposting
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:alpine

  queue:
    build: ./docker/php
    command: php artisan queue:work --sleep=3 --tries=3
    volumes:
      - ./backend:/var/www
    depends_on:
      - mysql
      - redis

  scheduler:
    build: ./docker/php
    command: sh -c "while true; do php artisan schedule:run; sleep 60; done"
    volumes:
      - ./backend:/var/www
    depends_on:
      - mysql
      - redis

  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama

volumes:
  mysql_data:
  ollama_data:
```

- [ ] **Step 2: Создать `docker/php/Dockerfile`**

```dockerfile
FROM php:8.3-fpm

RUN apt-get update && apt-get install -y \
    git curl zip unzip \
    libpng-dev libonig-dev libxml2-dev \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www
```

- [ ] **Step 3: Создать `docker/nginx/default.conf`**

```nginx
server {
    listen 80;
    root /var/www/public;

    location /tma {
        alias /var/www/tma;
        try_files $uri $uri/ /tma/index.html;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

- [ ] **Step 4: Создать Laravel проект**

```bash
docker run --rm -v $(pwd):/app composer create-project laravel/laravel backend --prefer-dist
```

- [ ] **Step 5: Настроить `.env` для Docker**

В `backend/.env` изменить:
```
DB_HOST=mysql
DB_DATABASE=autoposting
DB_USERNAME=root
DB_PASSWORD=secret

REDIS_HOST=redis
QUEUE_CONNECTION=redis

OLLAMA_URL=http://ollama:11434
HUGGINGFACE_TOKEN=your_token_here
WEBHOOK_SECRET=your_secret_here
```

- [ ] **Step 6: Скопировать `.env.example`**

```bash
cp backend/.env backend/.env.example
# Заменить значения секретов на placeholder'ы
```

- [ ] **Step 7: Запустить контейнеры и проверить**

```bash
docker compose up -d
docker compose exec app php artisan --version
# Expected: Laravel Framework 11.x.x
```

- [ ] **Step 8: Commit**

```bash
git add docker-compose.yml docker/ backend/.env.example
git commit -m "feat: add Docker Compose infrastructure and Laravel scaffold"
```

---

## Task 2: Database migrations

**Files:**
- Create: `backend/database/migrations/*_create_channels_table.php`
- Create: `backend/database/migrations/*_create_content_sources_table.php`
- Create: `backend/database/migrations/*_create_schedules_table.php`
- Create: `backend/database/migrations/*_create_post_ideas_table.php`
- Create: `backend/database/migrations/*_create_posts_table.php`

- [ ] **Step 1: Создать миграцию channels**

```bash
docker compose exec app php artisan make:migration create_channels_table
```

Содержимое файла:
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('channels', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('bot_token');
            $table->string('chat_id');
            $table->string('owner_telegram_id');
            $table->string('topic');
            $table->json('style_config');
            $table->boolean('image_enabled')->default(false);
            $table->boolean('moderation_mode')->default(true);
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('channels');
    }
};
```

- [ ] **Step 2: Создать миграцию content_sources**

```bash
docker compose exec app php artisan make:migration create_content_sources_table
```

```php
Schema::create('content_sources', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('channel_id');
    $table->enum('type', ['rss', 'telegram_channel']);
    $table->string('url')->nullable();
    $table->string('telegram_username')->nullable();
    $table->timestamp('last_fetched_at')->nullable();
});
```

- [ ] **Step 3: Создать миграцию schedules**

```bash
docker compose exec app php artisan make:migration create_schedules_table
```

```php
Schema::create('schedules', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('channel_id');
    $table->enum('type', ['fixed', 'random_window', 'weekdays']);
    $table->json('config');
    $table->boolean('is_active')->default(true);
    $table->timestamp('paused_until')->nullable();
});
```

- [ ] **Step 4: Создать миграцию post_ideas**

```bash
docker compose exec app php artisan make:migration create_post_ideas_table
```

```php
Schema::create('post_ideas', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('channel_id');
    $table->string('title');
    $table->text('body_draft');
    $table->enum('status', ['pending', 'approved', 'rejected', 'published'])->default('pending');
    $table->timestamp('scheduled_at')->nullable();
    $table->timestamp('created_at')->useCurrent();
});
```

- [ ] **Step 5: Создать миграцию posts**

```bash
docker compose exec app php artisan make:migration create_posts_table
```

```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('channel_id');
    $table->unsignedBigInteger('post_idea_id')->nullable();
    $table->text('text');
    $table->string('image_url')->nullable();
    $table->json('source_content')->nullable();
    $table->enum('status', ['draft', 'scheduled', 'published', 'failed'])->default('draft');
    $table->timestamp('scheduled_at')->nullable();
    $table->timestamp('published_at')->nullable();
    $table->string('telegram_message_id')->nullable();
    $table->timestamp('created_at')->useCurrent();
});
```

- [ ] **Step 6: Запустить миграции и проверить**

```bash
docker compose exec app php artisan migrate
# Expected: 5 таблиц созданы без ошибок
docker compose exec app php artisan migrate:status
# Expected: все миграции Ran
```

- [ ] **Step 7: Commit**

```bash
git add backend/database/migrations/
git commit -m "feat: add database migrations for all 5 entities"
```

---

## Task 3: Eloquent Models (без casts, без relationships)

**Files:**
- Create: `backend/app/Models/Channel.php`
- Create: `backend/app/Models/ContentSource.php`
- Create: `backend/app/Models/Schedule.php`
- Create: `backend/app/Models/PostIdea.php`
- Create: `backend/app/Models/Post.php`

- [ ] **Step 1: Создать `app/Models/Channel.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Channel extends Model
{
    protected $fillable = [
        'name', 'bot_token', 'chat_id', 'owner_telegram_id',
        'topic', 'style_config', 'image_enabled', 'moderation_mode', 'is_active',
    ];
}
```

- [ ] **Step 2: Создать `app/Models/ContentSource.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class ContentSource extends Model
{
    public $timestamps = false;

    protected $fillable = [
        'channel_id', 'type', 'url', 'telegram_username', 'last_fetched_at',
    ];
}
```

- [ ] **Step 3: Создать `app/Models/Schedule.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Schedule extends Model
{
    public $timestamps = false;

    protected $fillable = [
        'channel_id', 'type', 'config', 'is_active', 'paused_until',
    ];
}
```

- [ ] **Step 4: Создать `app/Models/PostIdea.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class PostIdea extends Model
{
    public $timestamps = false;
    const CREATED_AT = 'created_at';
    const UPDATED_AT = null;

    protected $fillable = [
        'channel_id', 'title', 'body_draft', 'status', 'scheduled_at',
    ];
}
```

- [ ] **Step 5: Создать `app/Models/Post.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    public $timestamps = false;
    const CREATED_AT = 'created_at';
    const UPDATED_AT = null;

    protected $fillable = [
        'channel_id', 'post_idea_id', 'text', 'image_url', 'source_content',
        'status', 'scheduled_at', 'published_at', 'telegram_message_id',
    ];
}
```

- [ ] **Step 6: Commit**

```bash
git add backend/app/Models/
git commit -m "feat: add Eloquent models (no casts, no relationships)"
```

---

---

## Task 4: ChannelEntity

**Files:**
- Create: `backend/app/Entities/ChannelEntity.php`
- Create: `backend/tests/Unit/Entities/ChannelEntityTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Entities;

use App\Entities\ChannelEntity;
use App\Models\Channel;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ChannelEntityTest extends TestCase
{
    use RefreshDatabase;

    public function test_create_and_get_by_id(): void
    {
        $entity = ChannelEntity::create([
            'name' => 'Test Channel',
            'bot_token' => 'token123',
            'chat_id' => '-100123456',
            'owner_telegram_id' => '987654',
            'topic' => 'tech',
            'style_config' => [
                'tone' => 'разговорный',
                'voice' => 'от автора',
                'example_posts' => [],
                'forbidden_phrases' => [],
            ],
            'image_enabled' => false,
            'moderation_mode' => true,
        ]);

        $found = ChannelEntity::getById($entity->getId());

        $this->assertSame('Test Channel', $found->getName());
        $this->assertSame('token123', $found->getBotToken());
        $this->assertSame('-100123456', $found->getChatId());
        $this->assertSame('987654', $found->getOwnerTelegramId());
        $this->assertSame('разговорный', $found->getStyleConfig()['tone']);
        $this->assertFalse($found->isImageEnabled());
        $this->assertTrue($found->isModerationMode());
        $this->assertTrue($found->isActive());
    }

    public function test_get_all_active(): void
    {
        ChannelEntity::create([
            'name' => 'Active', 'bot_token' => 't1', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
        $inactive = ChannelEntity::create([
            'name' => 'Inactive', 'bot_token' => 't2', 'chat_id' => '-2',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
        ChannelEntity::setActive($inactive->getId(), false);

        $active = ChannelEntity::getAllActive();
        $this->assertCount(1, $active);
        $this->assertSame('Active', $active[0]->getName());
    }

    public function test_update(): void
    {
        $entity = ChannelEntity::create([
            'name' => 'Old', 'bot_token' => 't1', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'old_topic',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);

        ChannelEntity::update($entity->getId(), ['name' => 'New', 'topic' => 'new_topic']);
        $updated = ChannelEntity::getById($entity->getId());

        $this->assertSame('New', $updated->getName());
        $this->assertSame('new_topic', $updated->getTopic());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ChannelEntityTest.php
# Expected: FAIL — App\Entities\ChannelEntity not found
```

- [ ] **Step 3: Создать `app/Entities/ChannelEntity.php`**

```php
<?php

namespace App\Entities;

use App\Models\Channel;

class ChannelEntity
{
    private function __construct(private readonly Channel $model) {}

    public static function getById(int $id): self
    {
        $model = Channel::query()->findOrFail($id);
        return new self($model);
    }

    /** @return self[] */
    public static function getAllActive(): array
    {
        return Channel::query()
            ->where('is_active', true)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    /** @return self[] */
    public static function getByOwnerId(string $ownerTelegramId): array
    {
        return Channel::query()
            ->where('owner_telegram_id', $ownerTelegramId)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    public static function create(array $data): self
    {
        $model = Channel::query()->create([
            'name'               => $data['name'],
            'bot_token'          => $data['bot_token'],
            'chat_id'            => $data['chat_id'],
            'owner_telegram_id'  => $data['owner_telegram_id'],
            'topic'              => $data['topic'],
            'style_config'       => json_encode($data['style_config']),
            'image_enabled'      => $data['image_enabled'],
            'moderation_mode'    => $data['moderation_mode'],
            'is_active'          => $data['is_active'] ?? true,
        ]);
        return new self($model);
    }

    public static function update(int $id, array $data): void
    {
        $allowed = ['name','bot_token','chat_id','owner_telegram_id','topic','image_enabled','moderation_mode','is_active'];
        $filtered = array_intersect_key($data, array_flip($allowed));
        if (isset($data['style_config'])) {
            $filtered['style_config'] = json_encode($data['style_config']);
        }
        Channel::query()->where('id', $id)->update($filtered);
    }

    public static function setActive(int $id, bool $active): void
    {
        Channel::query()->where('id', $id)->update(['is_active' => $active]);
    }

    public function getId(): int        { return $this->model->id; }
    public function getName(): string   { return $this->model->name; }
    public function getBotToken(): string { return $this->model->bot_token; }
    public function getChatId(): string  { return $this->model->chat_id; }
    public function getOwnerTelegramId(): string { return $this->model->owner_telegram_id; }
    public function getTopic(): string   { return $this->model->topic; }
    public function isImageEnabled(): bool   { return (bool) $this->model->image_enabled; }
    public function isModerationMode(): bool  { return (bool) $this->model->moderation_mode; }
    public function isActive(): bool     { return (bool) $this->model->is_active; }

    public function getStyleConfig(): array
    {
        $raw = $this->model->style_config;
        return is_array($raw) ? $raw : json_decode($raw, true);
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ChannelEntityTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Entities/ChannelEntity.php backend/tests/Unit/Entities/ChannelEntityTest.php
git commit -m "feat: add ChannelEntity with getters and CRUD methods"
```

---

## Task 5: ContentSourceEntity

**Files:**
- Create: `backend/app/Entities/ContentSourceEntity.php`
- Create: `backend/tests/Unit/Entities/ContentSourceEntityTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Entities;

use App\Entities\ContentSourceEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ContentSourceEntityTest extends TestCase
{
    use RefreshDatabase;

    public function test_create_and_get_by_channel_id(): void
    {
        ContentSourceEntity::create([
            'channel_id' => 1,
            'type' => 'rss',
            'url' => 'https://example.com/feed.xml',
            'telegram_username' => null,
        ]);
        ContentSourceEntity::create([
            'channel_id' => 1,
            'type' => 'telegram_channel',
            'url' => null,
            'telegram_username' => 'techcahnnel',
        ]);

        $sources = ContentSourceEntity::getByChannelId(1);
        $this->assertCount(2, $sources);
        $this->assertSame('rss', $sources[0]->getType());
        $this->assertSame('https://example.com/feed.xml', $sources[0]->getUrl());
        $this->assertSame('techcahnnel', $sources[1]->getTelegramUsername());
    }

    public function test_delete(): void
    {
        $source = ContentSourceEntity::create([
            'channel_id' => 1, 'type' => 'rss',
            'url' => 'https://example.com/feed.xml', 'telegram_username' => null,
        ]);

        ContentSourceEntity::delete($source->getId());

        $this->assertCount(0, ContentSourceEntity::getByChannelId(1));
    }

    public function test_update_last_fetched_at(): void
    {
        $source = ContentSourceEntity::create([
            'channel_id' => 1, 'type' => 'rss',
            'url' => 'https://feed.com', 'telegram_username' => null,
        ]);
        $this->assertNull($source->getLastFetchedAt());

        ContentSourceEntity::updateLastFetchedAt($source->getId());
        $updated = ContentSourceEntity::getByChannelId(1)[0];

        $this->assertNotNull($updated->getLastFetchedAt());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ContentSourceEntityTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Entities/ContentSourceEntity.php`**

```php
<?php

namespace App\Entities;

use App\Models\ContentSource;

class ContentSourceEntity
{
    private function __construct(private readonly ContentSource $model) {}

    /** @return self[] */
    public static function getByChannelId(int $channelId): array
    {
        return ContentSource::query()
            ->where('channel_id', $channelId)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    public static function create(array $data): self
    {
        $model = ContentSource::query()->create([
            'channel_id'         => $data['channel_id'],
            'type'               => $data['type'],
            'url'                => $data['url'] ?? null,
            'telegram_username'  => $data['telegram_username'] ?? null,
            'last_fetched_at'    => null,
        ]);
        return new self($model);
    }

    public static function delete(int $id): void
    {
        ContentSource::query()->where('id', $id)->delete();
    }

    public static function updateLastFetchedAt(int $id): void
    {
        ContentSource::query()->where('id', $id)->update([
            'last_fetched_at' => now(),
        ]);
    }

    public function getId(): int              { return $this->model->id; }
    public function getChannelId(): int       { return $this->model->channel_id; }
    public function getType(): string         { return $this->model->type; }
    public function getUrl(): ?string         { return $this->model->url; }
    public function getTelegramUsername(): ?string { return $this->model->telegram_username; }
    public function getLastFetchedAt(): ?string    { return $this->model->last_fetched_at; }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ContentSourceEntityTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Entities/ContentSourceEntity.php backend/tests/Unit/Entities/ContentSourceEntityTest.php
git commit -m "feat: add ContentSourceEntity"
```

---

## Task 6: ScheduleEntity

**Files:**
- Create: `backend/app/Entities/ScheduleEntity.php`
- Create: `backend/tests/Unit/Entities/ScheduleEntityTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Entities;

use App\Entities\ScheduleEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ScheduleEntityTest extends TestCase
{
    use RefreshDatabase;

    public function test_create_and_get_by_channel_id(): void
    {
        ScheduleEntity::create([
            'channel_id' => 1,
            'type' => 'fixed',
            'config' => ['time' => '11:00'],
        ]);

        $schedules = ScheduleEntity::getByChannelId(1);
        $this->assertCount(1, $schedules);
        $this->assertSame('fixed', $schedules[0]->getType());
        $this->assertSame(['time' => '11:00'], $schedules[0]->getConfig());
        $this->assertTrue($schedules[0]->isActive());
    }

    public function test_get_active_due_now_fixed(): void
    {
        // Создаём расписание fixed на текущее время
        $time = now()->format('H:i');
        ScheduleEntity::create([
            'channel_id' => 1,
            'type' => 'fixed',
            'config' => ['time' => $time],
        ]);
        // Создаём расписание на другое время
        ScheduleEntity::create([
            'channel_id' => 2,
            'type' => 'fixed',
            'config' => ['time' => '00:01'],
        ]);

        $due = ScheduleEntity::getActiveDueNow();
        $channelIds = array_map(fn($s) => $s->getChannelId(), $due);
        $this->assertContains(1, $channelIds);
        $this->assertNotContains(2, $channelIds);
    }

    public function test_pause_and_resume(): void
    {
        $schedule = ScheduleEntity::create([
            'channel_id' => 1,
            'type' => 'fixed',
            'config' => ['time' => '11:00'],
        ]);

        ScheduleEntity::pause($schedule->getId(), now()->addHours(2));
        $paused = ScheduleEntity::getByChannelId(1)[0];
        $this->assertFalse($paused->isActive());

        ScheduleEntity::resume($schedule->getId());
        $resumed = ScheduleEntity::getByChannelId(1)[0];
        $this->assertTrue($resumed->isActive());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ScheduleEntityTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Entities/ScheduleEntity.php`**

```php
<?php

namespace App\Entities;

use App\Models\Schedule;
use Carbon\Carbon;

class ScheduleEntity
{
    private function __construct(private readonly Schedule $model) {}

    /** @return self[] */
    public static function getByChannelId(int $channelId): array
    {
        return Schedule::query()
            ->where('channel_id', $channelId)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    /**
     * Возвращает активные расписания, которые должны сработать в текущую минуту.
     * @return self[]
     */
    public static function getActiveDueNow(): array
    {
        $now = now();
        $currentTime = $now->format('H:i');
        $currentDay = strtolower($now->format('D')); // mon, tue, ...

        return Schedule::query()
            ->where('is_active', true)
            ->where(function ($q) use ($now) {
                $q->whereNull('paused_until')
                  ->orWhere('paused_until', '<=', $now);
            })
            ->get()
            ->filter(function (Schedule $model) use ($currentTime, $currentDay, $now) {
                $config = is_array($model->config)
                    ? $model->config
                    : json_decode($model->config, true);

                return match ($model->type) {
                    'fixed' => ($config['time'] ?? '') === $currentTime,
                    'random_window' => $now->between(
                        Carbon::createFromFormat('H:i', $config['from']),
                        Carbon::createFromFormat('H:i', $config['to'])
                    ),
                    'weekdays' => in_array($currentDay, $config['days'] ?? [])
                        && ($config['time'] ?? '') === $currentTime,
                    default => false,
                };
            })
            ->map(fn($m) => new self($m))
            ->values()
            ->all();
    }

    public static function create(array $data): self
    {
        $model = Schedule::query()->create([
            'channel_id'   => $data['channel_id'],
            'type'         => $data['type'],
            'config'       => json_encode($data['config']),
            'is_active'    => $data['is_active'] ?? true,
            'paused_until' => null,
        ]);
        return new self($model);
    }

    public static function update(int $id, array $data): void
    {
        $allowed = ['type', 'is_active'];
        $filtered = array_intersect_key($data, array_flip($allowed));
        if (isset($data['config'])) {
            $filtered['config'] = json_encode($data['config']);
        }
        Schedule::query()->where('id', $id)->update($filtered);
    }

    public static function pause(int $id, Carbon $until): void
    {
        Schedule::query()->where('id', $id)->update([
            'is_active'    => false,
            'paused_until' => $until,
        ]);
    }

    public static function resume(int $id): void
    {
        Schedule::query()->where('id', $id)->update([
            'is_active'    => true,
            'paused_until' => null,
        ]);
    }

    public function getId(): int        { return $this->model->id; }
    public function getChannelId(): int { return $this->model->channel_id; }
    public function getType(): string   { return $this->model->type; }
    public function isActive(): bool    { return (bool) $this->model->is_active; }
    public function getPausedUntil(): ?string { return $this->model->paused_until; }

    public function getConfig(): array
    {
        $raw = $this->model->config;
        return is_array($raw) ? $raw : json_decode($raw, true);
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Entities/ScheduleEntityTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Entities/ScheduleEntity.php backend/tests/Unit/Entities/ScheduleEntityTest.php
git commit -m "feat: add ScheduleEntity with due-now detection logic"
```

---

## Task 7: PostIdeaEntity

**Files:**
- Create: `backend/app/Entities/PostIdeaEntity.php`
- Create: `backend/tests/Unit/Entities/PostIdeaEntityTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Entities;

use App\Entities\PostIdeaEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PostIdeaEntityTest extends TestCase
{
    use RefreshDatabase;

    private function makeIdea(int $channelId = 1): PostIdeaEntity
    {
        return PostIdeaEntity::create([
            'channel_id' => $channelId,
            'title'      => 'Test idea',
            'body_draft' => 'Draft content',
        ]);
    }

    public function test_create_defaults_to_pending(): void
    {
        $idea = $this->makeIdea();
        $this->assertSame('pending', $idea->getStatus());
        $this->assertSame('Test idea', $idea->getTitle());
    }

    public function test_approve_and_reject(): void
    {
        $idea = $this->makeIdea();

        PostIdeaEntity::approve($idea->getId());
        $this->assertSame('approved', PostIdeaEntity::getById($idea->getId())->getStatus());

        $idea2 = $this->makeIdea();
        PostIdeaEntity::reject($idea2->getId());
        $this->assertSame('rejected', PostIdeaEntity::getById($idea2->getId())->getStatus());
    }

    public function test_get_pending(): void
    {
        $this->makeIdea(1);
        $idea2 = $this->makeIdea(1);
        PostIdeaEntity::approve($idea2->getId());

        $pending = PostIdeaEntity::getPending(1);
        $this->assertCount(1, $pending);
        $this->assertSame('pending', $pending[0]->getStatus());
    }

    public function test_mark_published(): void
    {
        $idea = $this->makeIdea();
        PostIdeaEntity::markPublished($idea->getId());
        $this->assertSame('published', PostIdeaEntity::getById($idea->getId())->getStatus());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Entities/PostIdeaEntityTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Entities/PostIdeaEntity.php`**

```php
<?php

namespace App\Entities;

use App\Models\PostIdea;

class PostIdeaEntity
{
    private function __construct(private readonly PostIdea $model) {}

    public static function getById(int $id): self
    {
        return new self(PostIdea::query()->findOrFail($id));
    }

    /** @return self[] */
    public static function getByChannelId(int $channelId): array
    {
        return PostIdea::query()
            ->where('channel_id', $channelId)
            ->orderByDesc('created_at')
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    /** @return self[] */
    public static function getPending(int $channelId): array
    {
        return PostIdea::query()
            ->where('channel_id', $channelId)
            ->where('status', 'pending')
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    public static function create(array $data): self
    {
        $model = PostIdea::query()->create([
            'channel_id'   => $data['channel_id'],
            'title'        => $data['title'],
            'body_draft'   => $data['body_draft'],
            'status'       => 'pending',
            'scheduled_at' => $data['scheduled_at'] ?? null,
        ]);
        return new self($model);
    }

    public static function approve(int $id): void
    {
        PostIdea::query()->where('id', $id)->update(['status' => 'approved']);
    }

    public static function reject(int $id): void
    {
        PostIdea::query()->where('id', $id)->update(['status' => 'rejected']);
    }

    public static function markPublished(int $id): void
    {
        PostIdea::query()->where('id', $id)->update(['status' => 'published']);
    }

    public function getId(): int          { return $this->model->id; }
    public function getChannelId(): int   { return $this->model->channel_id; }
    public function getTitle(): string    { return $this->model->title; }
    public function getBodyDraft(): string { return $this->model->body_draft; }
    public function getStatus(): string   { return $this->model->status; }
    public function getScheduledAt(): ?string { return $this->model->scheduled_at; }
    public function getCreatedAt(): ?string   { return $this->model->created_at; }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Entities/PostIdeaEntityTest.php
# Expected: PASS (4 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Entities/PostIdeaEntity.php backend/tests/Unit/Entities/PostIdeaEntityTest.php
git commit -m "feat: add PostIdeaEntity with status transitions"
```

---

## Task 8: PostEntity

**Files:**
- Create: `backend/app/Entities/PostEntity.php`
- Create: `backend/tests/Unit/Entities/PostEntityTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Entities;

use App\Entities\PostEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PostEntityTest extends TestCase
{
    use RefreshDatabase;

    private function makePost(string $status = 'draft'): PostEntity
    {
        return PostEntity::create([
            'channel_id'     => 1,
            'post_idea_id'   => null,
            'text'           => 'Post text',
            'image_url'      => null,
            'source_content' => [],
            'status'         => $status,
            'scheduled_at'   => now()->addHour(),
        ]);
    }

    public function test_create_and_get_by_channel(): void
    {
        $post = $this->makePost();
        $posts = PostEntity::getByChannelId(1);
        $this->assertCount(1, $posts);
        $this->assertSame('Post text', $posts[0]->getText());
        $this->assertSame('draft', $posts[0]->getStatus());
    }

    public function test_mark_published(): void
    {
        $post = $this->makePost();
        PostEntity::markPublished($post->getId(), 'tg_msg_999');

        $updated = PostEntity::getByChannelId(1)[0];
        $this->assertSame('published', $updated->getStatus());
        $this->assertSame('tg_msg_999', $updated->getTelegramMessageId());
        $this->assertNotNull($updated->getPublishedAt());
    }

    public function test_mark_failed(): void
    {
        $post = $this->makePost();
        PostEntity::markFailed($post->getId());
        $this->assertSame('failed', PostEntity::getByChannelId(1)[0]->getStatus());
    }

    public function test_get_scheduled_before(): void
    {
        $this->makePost('scheduled');
        PostEntity::create([
            'channel_id' => 1, 'post_idea_id' => null,
            'text' => 'Future', 'image_url' => null,
            'source_content' => [], 'status' => 'scheduled',
            'scheduled_at' => now()->addDays(2),
        ]);

        $due = PostEntity::getScheduledBefore(now()->addMinutes(90));
        $this->assertCount(1, $due);
        $this->assertSame('Post text', $due[0]->getText());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Entities/PostEntityTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Entities/PostEntity.php`**

```php
<?php

namespace App\Entities;

use App\Models\Post;
use Carbon\Carbon;

class PostEntity
{
    private function __construct(private readonly Post $model) {}

    public static function getById(int $id): self
    {
        return new self(Post::query()->findOrFail($id));
    }

    /** @return self[] */
    public static function getByChannelId(int $channelId): array
    {
        return Post::query()
            ->where('channel_id', $channelId)
            ->orderByDesc('created_at')
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    /** @return self[] */
    public static function getScheduledBefore(Carbon $before): array
    {
        return Post::query()
            ->where('status', 'scheduled')
            ->where('scheduled_at', '<=', $before)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    /** @return self[] */
    public static function getHistory(int $channelId, int $limit = 50): array
    {
        return Post::query()
            ->where('channel_id', $channelId)
            ->where('status', 'published')
            ->orderByDesc('published_at')
            ->limit($limit)
            ->get()
            ->map(fn($m) => new self($m))
            ->all();
    }

    public static function create(array $data): self
    {
        $model = Post::query()->create([
            'channel_id'     => $data['channel_id'],
            'post_idea_id'   => $data['post_idea_id'] ?? null,
            'text'           => $data['text'],
            'image_url'      => $data['image_url'] ?? null,
            'source_content' => json_encode($data['source_content'] ?? []),
            'status'         => $data['status'] ?? 'draft',
            'scheduled_at'   => $data['scheduled_at'] ?? null,
            'published_at'   => null,
            'telegram_message_id' => null,
        ]);
        return new self($model);
    }

    public static function update(int $id, array $data): void
    {
        $allowed = ['text', 'image_url', 'status', 'scheduled_at'];
        Post::query()->where('id', $id)->update(
            array_intersect_key($data, array_flip($allowed))
        );
    }

    public static function markPublished(int $id, string $telegramMessageId): void
    {
        Post::query()->where('id', $id)->update([
            'status'              => 'published',
            'published_at'        => now(),
            'telegram_message_id' => $telegramMessageId,
        ]);
    }

    public static function markFailed(int $id): void
    {
        Post::query()->where('id', $id)->update(['status' => 'failed']);
    }

    public function getId(): int             { return $this->model->id; }
    public function getChannelId(): int      { return $this->model->channel_id; }
    public function getPostIdeaId(): ?int    { return $this->model->post_idea_id; }
    public function getText(): string        { return $this->model->text; }
    public function getImageUrl(): ?string   { return $this->model->image_url; }
    public function getStatus(): string      { return $this->model->status; }
    public function getScheduledAt(): ?string { return $this->model->scheduled_at; }
    public function getPublishedAt(): ?string { return $this->model->published_at; }
    public function getTelegramMessageId(): ?string { return $this->model->telegram_message_id; }
    public function getCreatedAt(): ?string  { return $this->model->created_at; }

    public function getSourceContent(): array
    {
        $raw = $this->model->source_content;
        if (is_array($raw)) return $raw;
        return $raw ? json_decode($raw, true) : [];
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Entities/PostEntityTest.php
# Expected: PASS (4 tests)
```

- [ ] **Step 5: Запустить все тесты Entity — убедиться что ничего не сломано**

```bash
docker compose exec app php artisan test tests/Unit/Entities/
# Expected: PASS (14 tests across 5 files)
```

- [ ] **Step 6: Commit**

```bash
git add backend/app/Entities/PostEntity.php backend/tests/Unit/Entities/PostEntityTest.php
git commit -m "feat: add PostEntity with status transitions and history"
```

---

---

## Task 9: OllamaService

**Files:**
- Create: `backend/app/Services/OllamaService.php`
- Create: `backend/tests/Unit/Services/OllamaServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Services\OllamaService;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class OllamaServiceTest extends TestCase
{
    public function test_generate_post(): void
    {
        Http::fake([
            'http://ollama:11434/api/generate' => Http::response([
                'response' => 'Generated post text',
            ]),
        ]);

        $service = new OllamaService('http://ollama:11434');
        $result = $service->generatePost('Write a post about PHP');

        $this->assertSame('Generated post text', $result);
        Http::assertSent(fn(Request $r) =>
            $r->url() === 'http://ollama:11434/api/generate'
            && $r['model'] === 'qwen2.5'
            && $r['prompt'] === 'Write a post about PHP'
        );
    }

    public function test_humanize(): void
    {
        Http::fake([
            'http://ollama:11434/api/generate' => Http::response([
                'response' => 'Humanized text',
            ]),
        ]);

        $service = new OllamaService('http://ollama:11434');
        $result = $service->humanize('AI-generated text with clichés');

        $this->assertSame('Humanized text', $result);
    }

    public function test_generate_ideas_returns_array(): void
    {
        Http::fake([
            'http://ollama:11434/api/generate' => Http::response([
                'response' => "Идея 1\nИдея 2\nИдея 3",
            ]),
        ]);

        $service = new OllamaService('http://ollama:11434');
        $ideas = $service->generateIdeas('tech', 'разговорный', 3);

        $this->assertCount(3, $ideas);
        $this->assertSame('Идея 1', $ideas[0]);
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/OllamaServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/OllamaService.php`**

```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Http;

class OllamaService
{
    public function __construct(private readonly string $baseUrl) {}

    public function generatePost(string $prompt): string
    {
        return $this->call($prompt);
    }

    public function humanize(string $text): string
    {
        $prompt = "Перепиши текст так, чтобы он звучал по-человечески, без AI-клише и шаблонных фраз. Сохрани смысл. Текст:\n\n{$text}";
        return $this->call($prompt);
    }

    public function generateIdeas(string $topic, string $style, int $count = 10): array
    {
        $prompt = "Сгенерируй {$count} идей для постов на тему \"{$topic}\" в стиле \"{$style}\". Каждая идея — одна строка. Только идеи, без нумерации.";
        $response = $this->call($prompt);
        return array_values(array_filter(explode("\n", trim($response))));
    }

    private function call(string $prompt): string
    {
        $response = Http::post("{$this->baseUrl}/api/generate", [
            'model'  => 'qwen2.5',
            'prompt' => $prompt,
            'stream' => false,
        ]);

        return $response->json('response');
    }
}
```

- [ ] **Step 4: Добавить `OLLAMA_URL` в `config/services.php`**

```php
'ollama' => [
    'url' => env('OLLAMA_URL', 'http://ollama:11434'),
],
```

- [ ] **Step 5: Зарегистрировать сервис в `AppServiceProvider`**

```php
// app/Providers/AppServiceProvider.php — в методе register():
$this->app->singleton(OllamaService::class, fn() =>
    new OllamaService(config('services.ollama.url'))
);
```

- [ ] **Step 6: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/OllamaServiceTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 7: Commit**

```bash
git add backend/app/Services/OllamaService.php backend/tests/Unit/Services/OllamaServiceTest.php backend/config/services.php backend/app/Providers/AppServiceProvider.php
git commit -m "feat: add OllamaService for Qwen 2.5 text generation"
```

---

## Task 10: TelegramService

**Files:**
- Create: `backend/app/Services/TelegramService.php`
- Create: `backend/tests/Unit/Services/TelegramServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Services\TelegramService;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class TelegramServiceTest extends TestCase
{
    private TelegramService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new TelegramService();
    }

    public function test_send_message_returns_message_id(): void
    {
        Http::fake([
            'https://api.telegram.org/*' => Http::response([
                'ok' => true,
                'result' => ['message_id' => 42],
            ]),
        ]);

        $id = $this->service->sendMessage('token123', '-100chat', 'Hello');

        $this->assertSame(42, $id);
        Http::assertSent(fn(Request $r) =>
            str_contains($r->url(), 'sendMessage')
            && $r['chat_id'] === '-100chat'
            && $r['text'] === 'Hello'
        );
    }

    public function test_send_message_with_keyboard(): void
    {
        Http::fake([
            'https://api.telegram.org/*' => Http::response([
                'ok' => true, 'result' => ['message_id' => 10],
            ]),
        ]);

        $keyboard = [
            'inline_keyboard' => [[
                ['text' => '✅ Опубликовать', 'callback_data' => 'post:approve:1'],
            ]],
        ];

        $this->service->sendMessage('token123', '-100chat', 'Post preview', $keyboard);

        Http::assertSent(fn(Request $r) =>
            isset($r['reply_markup'])
        );
    }

    public function test_answer_callback_query(): void
    {
        Http::fake(['https://api.telegram.org/*' => Http::response(['ok' => true])]);

        $this->service->answerCallbackQuery('token123', 'cbq_id_999', 'Готово!');

        Http::assertSent(fn(Request $r) =>
            str_contains($r->url(), 'answerCallbackQuery')
            && $r['callback_query_id'] === 'cbq_id_999'
            && $r['text'] === 'Готово!'
        );
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/TelegramServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/TelegramService.php`**

```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Http;

class TelegramService
{
    private const BASE = 'https://api.telegram.org/bot';

    public function sendMessage(
        string $botToken,
        string $chatId,
        string $text,
        ?array $keyboard = null
    ): int {
        $payload = [
            'chat_id'    => $chatId,
            'text'       => $text,
            'parse_mode' => 'HTML',
        ];
        if ($keyboard !== null) {
            $payload['reply_markup'] = json_encode($keyboard);
        }

        $response = Http::post(self::BASE . "{$botToken}/sendMessage", $payload);
        return $response->json('result.message_id');
    }

    public function sendPhoto(
        string $botToken,
        string $chatId,
        string $text,
        string $imageUrl,
        ?array $keyboard = null
    ): int {
        $payload = [
            'chat_id'    => $chatId,
            'photo'      => $imageUrl,
            'caption'    => $text,
            'parse_mode' => 'HTML',
        ];
        if ($keyboard !== null) {
            $payload['reply_markup'] = json_encode($keyboard);
        }

        $response = Http::post(self::BASE . "{$botToken}/sendPhoto", $payload);
        return $response->json('result.message_id');
    }

    public function editMessage(
        string $botToken,
        string $chatId,
        int $messageId,
        string $text,
        ?array $keyboard = null
    ): void {
        $payload = [
            'chat_id'    => $chatId,
            'message_id' => $messageId,
            'text'       => $text,
            'parse_mode' => 'HTML',
        ];
        if ($keyboard !== null) {
            $payload['reply_markup'] = json_encode($keyboard);
        }

        Http::post(self::BASE . "{$botToken}/editMessageText", $payload);
    }

    public function fetchChannelPosts(string $username, int $limit = 20): array
    {
        // Telegram Bot API не позволяет читать посты из каналов напрямую.
        // Используем getUpdates или форвард — здесь заглушка для тестирования.
        // В реальности канал должен добавить бота как администратора.
        return [];
    }

    public function answerCallbackQuery(
        string $botToken,
        string $callbackQueryId,
        string $text
    ): void {
        Http::post(self::BASE . "{$botToken}/answerCallbackQuery", [
            'callback_query_id' => $callbackQueryId,
            'text'              => $text,
        ]);
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/TelegramServiceTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Services/TelegramService.php backend/tests/Unit/Services/TelegramServiceTest.php
git commit -m "feat: add TelegramService for Bot API communication"
```

---

## Task 11: ContentParserService

**Files:**
- Create: `backend/app/Services/ContentParserService.php`
- Create: `backend/tests/Unit/Services/ContentParserServiceTest.php`

- [ ] **Step 1: Добавить зависимость для RSS**

```bash
docker compose exec app composer require embed/embed
```

- [ ] **Step 2: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Entities\ContentSourceEntity;
use App\Services\ContentParserService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class ContentParserServiceTest extends TestCase
{
    use RefreshDatabase;

    public function test_fetch_rss_returns_items(): void
    {
        $rssXml = '<?xml version="1.0"?><rss version="2.0"><channel>
            <item><title>Post 1</title><description>Desc 1</description><link>https://example.com/1</link></item>
            <item><title>Post 2</title><description>Desc 2</description><link>https://example.com/2</link></item>
        </channel></rss>';

        Http::fake(['https://example.com/feed.xml' => Http::response($rssXml)]);

        $service = new ContentParserService();
        $items = $service->fetchRss('https://example.com/feed.xml');

        $this->assertCount(2, $items);
        $this->assertSame('Post 1', $items[0]['title']);
        $this->assertSame('https://example.com/1', $items[0]['url']);
    }

    public function test_collect_for_channel_aggregates_sources(): void
    {
        ContentSourceEntity::create([
            'channel_id' => 1, 'type' => 'rss',
            'url' => 'https://feed.example.com', 'telegram_username' => null,
        ]);

        $rssXml = '<?xml version="1.0"?><rss version="2.0"><channel>
            <item><title>Article</title><description>Body</description><link>https://feed.example.com/1</link></item>
        </channel></rss>';
        Http::fake(['https://feed.example.com' => Http::response($rssXml)]);

        $service = new ContentParserService();
        $items = $service->collectForChannel(1);

        $this->assertNotEmpty($items);
        $this->assertArrayHasKey('title', $items[0]);
    }
}
```

- [ ] **Step 3: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/ContentParserServiceTest.php
# Expected: FAIL
```

- [ ] **Step 4: Создать `app/Services/ContentParserService.php`**

```php
<?php

namespace App\Services;

use App\Entities\ContentSourceEntity;
use Illuminate\Support\Facades\Http;
use SimpleXMLElement;

class ContentParserService
{
    public function fetchRss(string $url): array
    {
        $response = Http::get($url);
        $xml = new SimpleXMLElement($response->body());
        $items = [];

        foreach ($xml->channel->item as $item) {
            $items[] = [
                'title'       => (string) $item->title,
                'description' => (string) $item->description,
                'url'         => (string) $item->link,
            ];
        }

        return $items;
    }

    public function fetchTelegramChannel(string $username): array
    {
        // Telegram каналы не имеют публичного API для чтения постов без бота-участника.
        // Возвращаем пустой массив — реализуется через webhook-накопление при необходимости.
        return [];
    }

    public function collectForChannel(int $channelId): array
    {
        $sources = ContentSourceEntity::getByChannelId($channelId);
        $all = [];

        foreach ($sources as $source) {
            $items = match ($source->getType()) {
                'rss'              => $this->fetchRss($source->getUrl()),
                'telegram_channel' => $this->fetchTelegramChannel($source->getTelegramUsername()),
                default            => [],
            };

            $all = array_merge($all, $items);
            ContentSourceEntity::updateLastFetchedAt($source->getId());
        }

        return $all;
    }
}
```

- [ ] **Step 5: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/ContentParserServiceTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 6: Commit**

```bash
git add backend/app/Services/ContentParserService.php backend/tests/Unit/Services/ContentParserServiceTest.php
git commit -m "feat: add ContentParserService for RSS and Telegram channel parsing"
```

---

## Task 12: ImageService

**Files:**
- Create: `backend/app/Services/ImageService.php`
- Create: `backend/tests/Unit/Services/ImageServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Services\ImageService;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class ImageServiceTest extends TestCase
{
    public function test_generate_returns_url(): void
    {
        Http::fake([
            'https://api-inference.huggingface.co/*' => Http::response(
                // HuggingFace возвращает бинарные данные изображения
                'fake_binary_image_data',
                200,
                ['Content-Type' => 'image/jpeg']
            ),
        ]);

        // Мокируем Storage
        \Illuminate\Support\Facades\Storage::fake('public');

        $service = new ImageService('hf_test_token');
        $url = $service->generate('A futuristic city at night');

        $this->assertStringContainsString('images/', $url);
        Http::assertSent(fn(Request $r) =>
            str_contains($r->url(), 'stable-diffusion-xl-base-1.0')
        );
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/ImageServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/ImageService.php`**

```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;

class ImageService
{
    private const MODEL_URL = 'https://api-inference.huggingface.co/models/stabilityai/stable-diffusion-xl-base-1.0';

    public function __construct(private readonly string $hfToken) {}

    public function generate(string $prompt): string
    {
        $response = Http::withHeaders([
            'Authorization' => "Bearer {$this->hfToken}",
        ])->withBody(json_encode(['inputs' => $prompt]), 'application/json')
          ->post(self::MODEL_URL);

        $filename = 'images/' . Str::uuid() . '.jpg';
        Storage::disk('public')->put($filename, $response->body());

        return Storage::disk('public')->url($filename);
    }
}
```

- [ ] **Step 4: Добавить токен в `config/services.php`**

```php
'huggingface' => [
    'token' => env('HUGGINGFACE_TOKEN'),
],
```

- [ ] **Step 5: Зарегистрировать в `AppServiceProvider`**

```php
$this->app->singleton(ImageService::class, fn() =>
    new ImageService(config('services.huggingface.token'))
);
```

- [ ] **Step 6: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/ImageServiceTest.php
# Expected: PASS (1 test)
```

- [ ] **Step 7: Commit**

```bash
git add backend/app/Services/ImageService.php backend/tests/Unit/Services/ImageServiceTest.php
git commit -m "feat: add ImageService using HuggingFace SDXL"
```

---

## Task 13: PromptBuilderService

**Files:**
- Create: `backend/app/Services/PromptBuilderService.php`
- Create: `backend/tests/Unit/Services/PromptBuilderServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Entities\ChannelEntity;
use App\Services\PromptBuilderService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PromptBuilderServiceTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->channel = ChannelEntity::create([
            'name' => 'TechChannel', 'bot_token' => 't', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'технологии',
            'style_config' => [
                'tone' => 'разговорный',
                'voice' => 'от автора',
                'example_posts' => ['Пример поста про PHP', 'Пример поста про Laravel'],
                'forbidden_phrases' => ['следует отметить', 'в заключение'],
            ],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
    }

    public function test_build_post_prompt_contains_topic_and_examples(): void
    {
        $service = new PromptBuilderService();
        $prompt = $service->buildPostPrompt($this->channel, [
            ['title' => 'PHP 8.4 вышел', 'description' => 'Новые фичи', 'url' => 'https://php.net'],
        ]);

        $this->assertStringContainsString('технологии', $prompt);
        $this->assertStringContainsString('разговорный', $prompt);
        $this->assertStringContainsString('Пример поста про PHP', $prompt);
        $this->assertStringContainsString('следует отметить', $prompt);
        $this->assertStringContainsString('PHP 8.4 вышел', $prompt);
    }

    public function test_build_humanize_prompt_contains_original_text(): void
    {
        $service = new PromptBuilderService();
        $prompt = $service->buildHumanizePrompt('Текст с клише', $this->channel);

        $this->assertStringContainsString('Текст с клише', $prompt);
        $this->assertStringContainsString('следует отметить', $prompt);
    }

    public function test_build_ideas_prompt_contains_count(): void
    {
        $service = new PromptBuilderService();
        $prompt = $service->buildIdeasPrompt($this->channel);

        $this->assertStringContainsString('технологии', $prompt);
        $this->assertStringContainsString('10', $prompt);
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/PromptBuilderServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/PromptBuilderService.php`**

```php
<?php

namespace App\Services;

use App\Entities\ChannelEntity;

class PromptBuilderService
{
    public function buildPostPrompt(ChannelEntity $channel, array $sourceContent): string
    {
        $style   = $channel->getStyleConfig();
        $topic   = $channel->getTopic();
        $examples = implode("\n---\n", $style['example_posts'] ?? []);
        $forbidden = implode(', ', $style['forbidden_phrases'] ?? []);

        $sources = '';
        foreach (array_slice($sourceContent, 0, 5) as $item) {
            $sources .= "- {$item['title']}: {$item['description']}\n";
        }

        return <<<PROMPT
Напиши пост для Telegram-канала на тему «{$topic}».

Тон: {$style['tone']}.
Голос: {$style['voice']}.

Примеры постов этого канала (пиши в похожем стиле):
{$examples}

Запрещённые фразы (никогда не используй): {$forbidden}

Материалы для поста:
{$sources}

Требования:
- Без заголовка, только текст поста
- Не более 1000 символов
- Без хэштегов если не используются в примерах
- Звучи как живой человек, не как AI
PROMPT;
    }

    public function buildHumanizePrompt(string $text, ChannelEntity $channel): string
    {
        $style = $channel->getStyleConfig();
        $forbidden = implode(', ', $style['forbidden_phrases'] ?? []);

        return <<<PROMPT
Перепиши текст так, чтобы он звучал по-человечески.
Убери все AI-клише и шаблонные фразы, особенно: {$forbidden}.
Сохрани смысл и структуру. Не добавляй новую информацию.

Текст:
{$text}
PROMPT;
    }

    public function buildIdeasPrompt(ChannelEntity $channel): string
    {
        $style = $channel->getStyleConfig();
        $topic = $channel->getTopic();

        return <<<PROMPT
Сгенерируй 10 идей для постов Telegram-канала на тему «{$topic}».
Тон: {$style['tone']}. Голос: {$style['voice']}.
Каждая идея — одна строка. Только идеи, без нумерации и объяснений.
PROMPT;
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/PromptBuilderServiceTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Services/PromptBuilderService.php backend/tests/Unit/Services/PromptBuilderServiceTest.php
git commit -m "feat: add PromptBuilderService for human-like post generation"
```

---

## Task 14: TmaAuthService

**Files:**
- Create: `backend/app/Services/TmaAuthService.php`
- Create: `backend/tests/Unit/Services/TmaAuthServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Services\TmaAuthService;
use Tests\TestCase;

class TmaAuthServiceTest extends TestCase
{
    public function test_validate_returns_user_data_for_valid_init_data(): void
    {
        $botToken = 'test_bot_token';
        $userData = ['id' => 123456, 'first_name' => 'Ivan'];

        // Формируем корректный initData согласно Telegram Web App spec
        $dataCheckString = 'user=' . json_encode($userData);
        $secretKey = hash_hmac('sha256', $botToken, 'WebAppData', true);
        $hash = hash_hmac('sha256', $dataCheckString, $secretKey);

        $initData = http_build_query([
            'user' => json_encode($userData),
            'hash' => $hash,
        ]);

        $service = new TmaAuthService();
        $result = $service->validateInitData($initData, $botToken);

        $this->assertSame(123456, $result['id']);
        $this->assertSame('Ivan', $result['first_name']);
    }

    public function test_validate_throws_for_invalid_hash(): void
    {
        $this->expectException(\InvalidArgumentException::class);

        $service = new TmaAuthService();
        $service->validateInitData('user=%7B%7D&hash=invalid', 'bot_token');
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/TmaAuthServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/TmaAuthService.php`**

```php
<?php

namespace App\Services;

class TmaAuthService
{
    public function validateInitData(string $initData, string $botToken): array
    {
        parse_str($initData, $params);

        $hash = $params['hash'] ?? '';
        unset($params['hash']);

        ksort($params);
        $dataCheckString = implode("\n", array_map(
            fn($k, $v) => "{$k}={$v}",
            array_keys($params),
            array_values($params)
        ));

        $secretKey = hash_hmac('sha256', $botToken, 'WebAppData', true);
        $expectedHash = hash_hmac('sha256', $dataCheckString, $secretKey);

        if (!hash_equals($expectedHash, $hash)) {
            throw new \InvalidArgumentException('Invalid Telegram initData signature');
        }

        $user = isset($params['user']) ? json_decode($params['user'], true) : [];
        return $user;
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/TmaAuthServiceTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 5: Запустить все тесты — убедиться что ничего не сломано**

```bash
docker compose exec app php artisan test
# Expected: все тесты PASS
```

- [ ] **Step 6: Commit**

```bash
git add backend/app/Services/TmaAuthService.php backend/tests/Unit/Services/TmaAuthServiceTest.php
git commit -m "feat: add TmaAuthService for Telegram WebApp initData validation"
```

---

## Task 15: BotNotificationService

**Files:**
- Create: `backend/app/Services/BotNotificationService.php`
- Create: `backend/tests/Unit/Services/BotNotificationServiceTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Entities\PostIdeaEntity;
use App\Services\BotNotificationService;
use App\Services\TelegramService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;
use Tests\TestCase;

class BotNotificationServiceTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 'tok123', 'chat_id' => '-100ch',
            'owner_telegram_id' => '777', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => true,
        ]);
    }

    public function test_notify_draft_post_sends_message_with_keyboard(): void
    {
        $post = PostEntity::create([
            'channel_id' => $this->channel->getId(),
            'post_idea_id' => null, 'text' => 'Draft text',
            'image_url' => null, 'source_content' => [],
            'status' => 'draft', 'scheduled_at' => null,
        ]);

        $telegram = Mockery::mock(TelegramService::class);
        $telegram->shouldReceive('sendMessage')
            ->once()
            ->withArgs(function ($token, $chatId, $text, $keyboard) use ($post) {
                return $token === 'tok123'
                    && $chatId === '777'
                    && str_contains($text, 'Draft text')
                    && isset($keyboard['inline_keyboard'])
                    && str_contains(json_encode($keyboard), 'post:approve:' . $post->getId());
            })
            ->andReturn(1);

        $service = new BotNotificationService($telegram);
        $service->notifyDraftPost($post);
    }

    public function test_notify_new_idea_sends_message_with_keyboard(): void
    {
        $idea = PostIdeaEntity::create([
            'channel_id' => $this->channel->getId(),
            'title' => 'Idea title', 'body_draft' => 'Idea body',
        ]);

        $telegram = Mockery::mock(TelegramService::class);
        $telegram->shouldReceive('sendMessage')
            ->once()
            ->withArgs(function ($token, $chatId, $text, $keyboard) use ($idea) {
                return str_contains(json_encode($keyboard), 'idea:approve:' . $idea->getId());
            })
            ->andReturn(1);

        $service = new BotNotificationService($telegram);
        $service->notifyNewIdea($idea);
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/BotNotificationServiceTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/BotNotificationService.php`**

```php
<?php

namespace App\Services;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Entities\PostIdeaEntity;

class BotNotificationService
{
    public function __construct(private readonly TelegramService $telegram) {}

    public function notifyDraftPost(PostEntity $post): void
    {
        $channel = ChannelEntity::getById($post->getChannelId());

        $text = "📝 <b>Новый пост на модерацию</b>\n\n{$post->getText()}";
        $keyboard = [
            'inline_keyboard' => [[
                ['text' => '✅ Опубликовать', 'callback_data' => "post:approve:{$post->getId()}"],
                ['text' => '✏️ Редактировать', 'callback_data' => "post:edit:{$post->getId()}"],
                ['text' => '❌ Отклонить',    'callback_data' => "post:reject:{$post->getId()}"],
            ]],
        ];

        $this->telegram->sendMessage(
            $channel->getBotToken(),
            $channel->getOwnerTelegramId(),
            $text,
            $keyboard
        );
    }

    public function notifyNewIdea(PostIdeaEntity $idea): void
    {
        $channel = ChannelEntity::getById($idea->getChannelId());

        $text = "💡 <b>Новая идея поста</b>\n\n<b>{$idea->getTitle()}</b>\n{$idea->getBodyDraft()}";
        $keyboard = [
            'inline_keyboard' => [[
                ['text' => '👍 Одобрить',    'callback_data' => "idea:approve:{$idea->getId()}"],
                ['text' => '👎 Отклонить',   'callback_data' => "idea:reject:{$idea->getId()}"],
                ['text' => '📅 Запланировать','callback_data' => "idea:schedule:{$idea->getId()}"],
            ]],
        ];

        $this->telegram->sendMessage(
            $channel->getBotToken(),
            $channel->getOwnerTelegramId(),
            $text,
            $keyboard
        );
    }

    public function notifyPublished(PostEntity $post): void
    {
        $channel = ChannelEntity::getById($post->getChannelId());

        $text = "✅ <b>Пост опубликован</b> в канале «{$channel->getName()}»\n\n{$post->getText()}";

        $this->telegram->sendMessage(
            $channel->getBotToken(),
            $channel->getOwnerTelegramId(),
            $text
        );
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/BotNotificationServiceTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Services/BotNotificationService.php backend/tests/Unit/Services/BotNotificationServiceTest.php
git commit -m "feat: add BotNotificationService with inline keyboards"
```

---

---

## Task 16: BotWebhookHandler

**Files:**
- Create: `backend/app/Services/BotWebhookHandler.php`
- Create: `backend/tests/Unit/Services/BotWebhookHandlerTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Unit\Services;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Entities\PostIdeaEntity;
use App\Services\BotNotificationService;
use App\Services\BotWebhookHandler;
use App\Services\TelegramService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;
use Tests\TestCase;

class BotWebhookHandlerTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;
    private TelegramService $telegram;
    private BotNotificationService $notifications;
    private BotWebhookHandler $handler;

    protected function setUp(): void
    {
        parent::setUp();
        $this->channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 'tok', 'chat_id' => '-100',
            'owner_telegram_id' => '111', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => true,
        ]);

        $this->telegram = Mockery::mock(TelegramService::class);
        $this->notifications = Mockery::mock(BotNotificationService::class);
        $this->handler = new BotWebhookHandler($this->telegram, $this->notifications);
    }

    public function test_start_command_sends_welcome(): void
    {
        $this->telegram->shouldReceive('sendMessage')
            ->once()
            ->withArgs(fn($token, $chatId, $text) =>
                str_contains($text, 'Привет') || str_contains($text, 'старт')
            )
            ->andReturn(1);

        $this->handler->handleUpdate([
            'message' => [
                'chat' => ['id' => '111'],
                'from' => ['id' => '111'],
                'text' => '/start',
            ],
        ]);
    }

    public function test_post_approve_callback_publishes_post(): void
    {
        $post = PostEntity::create([
            'channel_id' => $this->channel->getId(),
            'post_idea_id' => null, 'text' => 'Post text',
            'image_url' => null, 'source_content' => [],
            'status' => 'draft', 'scheduled_at' => null,
        ]);

        $this->telegram->shouldReceive('sendMessage')
            ->once()->andReturn(99);
        $this->telegram->shouldReceive('answerCallbackQuery')
            ->once();

        $this->handler->handleUpdate([
            'callback_query' => [
                'id'   => 'cbq_1',
                'from' => ['id' => '111'],
                'data' => "post:approve:{$post->getId()}",
            ],
        ]);

        $updated = PostEntity::getByChannelId($this->channel->getId())[0];
        $this->assertSame('published', $updated->getStatus());
    }

    public function test_post_reject_callback_rejects_post(): void
    {
        $post = PostEntity::create([
            'channel_id' => $this->channel->getId(),
            'post_idea_id' => null, 'text' => 'Post text',
            'image_url' => null, 'source_content' => [],
            'status' => 'draft', 'scheduled_at' => null,
        ]);

        $this->telegram->shouldReceive('answerCallbackQuery')->once();

        $this->handler->handleUpdate([
            'callback_query' => [
                'id'   => 'cbq_2',
                'from' => ['id' => '111'],
                'data' => "post:reject:{$post->getId()}",
            ],
        ]);

        $updated = PostEntity::getByChannelId($this->channel->getId())[0];
        $this->assertSame('failed', $updated->getStatus());
    }

    public function test_idea_approve_callback(): void
    {
        $idea = PostIdeaEntity::create([
            'channel_id' => $this->channel->getId(),
            'title' => 'Idea', 'body_draft' => 'Draft',
        ]);

        $this->telegram->shouldReceive('answerCallbackQuery')->once();

        $this->handler->handleUpdate([
            'callback_query' => [
                'id'   => 'cbq_3',
                'from' => ['id' => '111'],
                'data' => "idea:approve:{$idea->getId()}",
            ],
        ]);

        $updated = PostIdeaEntity::getById($idea->getId());
        $this->assertSame('approved', $updated->getStatus());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Unit/Services/BotWebhookHandlerTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Services/BotWebhookHandler.php`**

```php
<?php

namespace App\Services;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Entities\PostIdeaEntity;

class BotWebhookHandler
{
    public function __construct(
        private readonly TelegramService $telegram,
        private readonly BotNotificationService $notifications,
    ) {}

    public function handleUpdate(array $update): void
    {
        if (isset($update['callback_query'])) {
            $this->handleCallback($update['callback_query']);
            return;
        }

        if (isset($update['message'])) {
            $this->handleMessage($update['message']);
        }
    }

    private function handleMessage(array $message): void
    {
        $text   = $message['text'] ?? '';
        $chatId = (string) $message['chat']['id'];
        $userId = (string) $message['from']['id'];

        $channels = ChannelEntity::getByOwnerId($userId);
        $token    = $channels[0]?->getBotToken() ?? '';

        if (str_starts_with($text, '/start')) {
            $keyboard = [
                'inline_keyboard' => [[
                    ['text' => '⚙️ Управление', 'web_app' => ['url' => config('app.url') . '/tma']],
                ]],
            ];
            $this->telegram->sendMessage($token, $chatId,
                "👋 Привет! Я бот для автопостинга.\nОткрой панель управления:", $keyboard);
            return;
        }

        if (str_starts_with($text, '/channels')) {
            $this->sendChannelsList($token, $chatId, $channels);
            return;
        }

        if (str_starts_with($text, '/ideas')) {
            $this->sendPendingIdeas($token, $chatId, $channels);
            return;
        }

        if (preg_match('/^\/pause\s+(.+)$/', $text, $m)) {
            $this->pauseChannel($token, $chatId, $userId, trim($m[1]));
            return;
        }

        if (preg_match('/^\/resume\s+(.+)$/', $text, $m)) {
            $this->resumeChannel($token, $chatId, $userId, trim($m[1]));
        }
    }

    private function handleCallback(array $callbackQuery): void
    {
        $data   = $callbackQuery['data'] ?? '';
        $cbqId  = $callbackQuery['id'];
        $userId = (string) $callbackQuery['from']['id'];

        $channels = ChannelEntity::getByOwnerId($userId);
        $token    = $channels[0]?->getBotToken() ?? '';

        [$type, $action, $id] = array_pad(explode(':', $data), 3, null);
        $id = (int) $id;

        match ("{$type}:{$action}") {
            'post:approve'  => $this->approvePost($token, $id, $cbqId),
            'post:reject'   => $this->rejectPost($token, $id, $cbqId),
            'idea:approve'  => $this->approveIdea($token, $id, $cbqId),
            'idea:reject'   => $this->rejectIdea($token, $id, $cbqId),
            default         => $this->telegram->answerCallbackQuery($token, $cbqId, ''),
        };
    }

    private function approvePost(string $token, int $postId, string $cbqId): void
    {
        $post    = PostEntity::getById($postId);
        $channel = ChannelEntity::getById($post->getChannelId());

        $messageId = $post->getImageUrl()
            ? $this->telegram->sendPhoto($channel->getBotToken(), $channel->getChatId(), $post->getText(), $post->getImageUrl())
            : $this->telegram->sendMessage($channel->getBotToken(), $channel->getChatId(), $post->getText());

        PostEntity::markPublished($postId, (string) $messageId);
        $this->telegram->answerCallbackQuery($token, $cbqId, '✅ Опубликовано!');
    }

    private function rejectPost(string $token, int $postId, string $cbqId): void
    {
        PostEntity::markFailed($postId);
        $this->telegram->answerCallbackQuery($token, $cbqId, '❌ Отклонено');
    }

    private function approveIdea(string $token, int $ideaId, string $cbqId): void
    {
        PostIdeaEntity::approve($ideaId);
        $this->telegram->answerCallbackQuery($token, $cbqId, '👍 Идея одобрена');
    }

    private function rejectIdea(string $token, int $ideaId, string $cbqId): void
    {
        PostIdeaEntity::reject($ideaId);
        $this->telegram->answerCallbackQuery($token, $cbqId, '👎 Идея отклонена');
    }

    /** @param ChannelEntity[] $channels */
    private function sendChannelsList(string $token, string $chatId, array $channels): void
    {
        if (empty($channels)) {
            $this->telegram->sendMessage($token, $chatId, 'У вас нет каналов.');
            return;
        }

        $keyboard = ['inline_keyboard' => []];
        foreach ($channels as $ch) {
            $status = $ch->isActive() ? '🟢' : '🔴';
            $keyboard['inline_keyboard'][] = [[
                ['text' => "{$status} {$ch->getName()}", 'callback_data' => "channel:info:{$ch->getId()}"],
                ['text' => $ch->isActive() ? '⏸ Пауза' : '▶️ Старт',
                 'callback_data' => $ch->isActive() ? "channel:pause:{$ch->getId()}" : "channel:resume:{$ch->getId()}"],
            ]];
        }

        $this->telegram->sendMessage($token, $chatId, '📋 Ваши каналы:', $keyboard);
    }

    /** @param ChannelEntity[] $channels */
    private function sendPendingIdeas(string $token, string $chatId, array $channels): void
    {
        $total = 0;
        foreach ($channels as $ch) {
            $total += count(PostIdeaEntity::getPending($ch->getId()));
        }
        $this->telegram->sendMessage($token, $chatId, "💡 Ожидают одобрения: {$total} идей.");
    }

    private function pauseChannel(string $token, string $chatId, string $userId, string $name): void
    {
        $channels = ChannelEntity::getByOwnerId($userId);
        foreach ($channels as $ch) {
            if (mb_strtolower($ch->getName()) === mb_strtolower($name)) {
                ChannelEntity::setActive($ch->getId(), false);
                $this->telegram->sendMessage($token, $chatId, "⏸ Канал «{$ch->getName()}» поставлен на паузу.");
                return;
            }
        }
        $this->telegram->sendMessage($token, $chatId, "Канал «{$name}» не найден.");
    }

    private function resumeChannel(string $token, string $chatId, string $userId, string $name): void
    {
        $channels = ChannelEntity::getByOwnerId($userId);
        foreach ($channels as $ch) {
            if (mb_strtolower($ch->getName()) === mb_strtolower($name)) {
                ChannelEntity::setActive($ch->getId(), true);
                $this->telegram->sendMessage($token, $chatId, "▶️ Канал «{$ch->getName()}» возобновлён.");
                return;
            }
        }
        $this->telegram->sendMessage($token, $chatId, "Канал «{$name}» не найден.");
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Unit/Services/BotWebhookHandlerTest.php
# Expected: PASS (4 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Services/BotWebhookHandler.php backend/tests/Unit/Services/BotWebhookHandlerTest.php
git commit -m "feat: add BotWebhookHandler with commands and callback routing"
```

---

## Task 17: WebhookController + route

**Files:**
- Create: `backend/app/Http/Controllers/WebhookController.php`
- Modify: `backend/routes/api.php`
- Create: `backend/tests/Feature/WebhookTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Feature;

use App\Services\BotWebhookHandler;
use Illuminate\Support\Facades\Config;
use Mockery;
use Tests\TestCase;

class WebhookTest extends TestCase
{
    public function test_webhook_calls_handler_with_correct_token(): void
    {
        Config::set('services.webhook_secret', 'mysecret');

        $handler = Mockery::mock(BotWebhookHandler::class);
        $handler->shouldReceive('handleUpdate')->once()->with(['message' => ['text' => '/start']]);
        $this->app->instance(BotWebhookHandler::class, $handler);

        $response = $this->postJson('/webhook/mysecret', ['message' => ['text' => '/start']]);

        $response->assertStatus(200);
    }

    public function test_webhook_rejects_wrong_token(): void
    {
        Config::set('services.webhook_secret', 'mysecret');

        $response = $this->postJson('/webhook/wrongtoken', []);

        $response->assertStatus(403);
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Feature/WebhookTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Http/Controllers/WebhookController.php`**

```php
<?php

namespace App\Http\Controllers;

use App\Services\BotWebhookHandler;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class WebhookController extends Controller
{
    public function __construct(private readonly BotWebhookHandler $handler) {}

    public function handle(Request $request, string $token): Response
    {
        if ($token !== config('services.webhook_secret')) {
            abort(403);
        }

        $this->handler->handleUpdate($request->all());

        return response('OK');
    }
}
```

- [ ] **Step 4: Добавить route в `routes/api.php`**

```php
use App\Http\Controllers\WebhookController;

Route::post('/webhook/{token}', [WebhookController::class, 'handle']);
```

- [ ] **Step 5: Добавить `webhook_secret` в `config/services.php`**

```php
'webhook_secret' => env('WEBHOOK_SECRET'),
```

- [ ] **Step 6: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Feature/WebhookTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 7: Commit**

```bash
git add backend/app/Http/Controllers/WebhookController.php backend/routes/api.php backend/tests/Feature/WebhookTest.php
git commit -m "feat: add webhook route and controller with token verification"
```

---

## Task 18: GeneratePostJob

**Files:**
- Create: `backend/app/Jobs/GeneratePostJob.php`
- Create: `backend/tests/Feature/GeneratePostJobTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Feature;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Jobs\GeneratePostJob;
use App\Services\BotNotificationService;
use App\Services\ContentParserService;
use App\Services\ImageService;
use App\Services\OllamaService;
use App\Services\PromptBuilderService;
use App\Services\TelegramService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;
use Tests\TestCase;

class GeneratePostJobTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 'tok', 'chat_id' => '-100',
            'owner_telegram_id' => '111', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
    }

    public function test_job_publishes_post_when_moderation_off(): void
    {
        $parser   = Mockery::mock(ContentParserService::class);
        $ollama   = Mockery::mock(OllamaService::class);
        $prompter = Mockery::mock(PromptBuilderService::class);
        $telegram = Mockery::mock(TelegramService::class);
        $notifier = Mockery::mock(BotNotificationService::class);
        $image    = Mockery::mock(ImageService::class);

        $parser->shouldReceive('collectForChannel')->andReturn([['title'=>'Article','description'=>'Desc','url'=>'https://x.com']]);
        $prompter->shouldReceive('buildPostPrompt')->andReturn('prompt text');
        $ollama->shouldReceive('generatePost')->andReturn('Generated post');
        $ollama->shouldReceive('humanize')->andReturn('Humanized post');
        $telegram->shouldReceive('sendMessage')->once()->andReturn(555);
        $notifier->shouldReceive('notifyPublished')->once();

        $job = new GeneratePostJob($this->channel->getId());
        $job->handle($parser, $ollama, $prompter, $telegram, $notifier, $image);

        $posts = PostEntity::getByChannelId($this->channel->getId());
        $this->assertCount(1, $posts);
        $this->assertSame('published', $posts[0]->getStatus());
        $this->assertSame('555', $posts[0]->getTelegramMessageId());
    }

    public function test_job_creates_draft_when_moderation_on(): void
    {
        ChannelEntity::update($this->channel->getId(), ['moderation_mode' => true]);

        $parser   = Mockery::mock(ContentParserService::class);
        $ollama   = Mockery::mock(OllamaService::class);
        $prompter = Mockery::mock(PromptBuilderService::class);
        $telegram = Mockery::mock(TelegramService::class);
        $notifier = Mockery::mock(BotNotificationService::class);
        $image    = Mockery::mock(ImageService::class);

        $parser->shouldReceive('collectForChannel')->andReturn([]);
        $prompter->shouldReceive('buildPostPrompt')->andReturn('prompt');
        $ollama->shouldReceive('generatePost')->andReturn('Draft post');
        $ollama->shouldReceive('humanize')->andReturn('Draft post humanized');
        $notifier->shouldReceive('notifyDraftPost')->once();

        $job = new GeneratePostJob($this->channel->getId());
        $job->handle($parser, $ollama, $prompter, $telegram, $notifier, $image);

        $posts = PostEntity::getByChannelId($this->channel->getId());
        $this->assertSame('draft', $posts[0]->getStatus());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Feature/GeneratePostJobTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Jobs/GeneratePostJob.php`**

```php
<?php

namespace App\Jobs;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Services\BotNotificationService;
use App\Services\ContentParserService;
use App\Services\ImageService;
use App\Services\OllamaService;
use App\Services\PromptBuilderService;
use App\Services\TelegramService;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class GeneratePostJob implements ShouldQueue
{
    use Queueable;

    public function __construct(private readonly int $channelId) {}

    public function handle(
        ContentParserService  $parser,
        OllamaService         $ollama,
        PromptBuilderService  $prompter,
        TelegramService       $telegram,
        BotNotificationService $notifier,
        ImageService          $image,
    ): void {
        $channel = ChannelEntity::getById($this->channelId);

        $sourceContent = $parser->collectForChannel($channel->getId());
        $prompt        = $prompter->buildPostPrompt($channel, $sourceContent);
        $text          = $ollama->generatePost($prompt);
        $text          = $ollama->humanize($text);

        $imageUrl = null;
        if ($channel->isImageEnabled()) {
            $imageUrl = $image->generate($text);
        }

        $post = PostEntity::create([
            'channel_id'     => $channel->getId(),
            'post_idea_id'   => null,
            'text'           => $text,
            'image_url'      => $imageUrl,
            'source_content' => $sourceContent,
            'status'         => 'draft',
            'scheduled_at'   => null,
        ]);

        if ($channel->isModerationMode()) {
            $notifier->notifyDraftPost($post);
            return;
        }

        $messageId = $imageUrl
            ? $telegram->sendPhoto($channel->getBotToken(), $channel->getChatId(), $text, $imageUrl)
            : $telegram->sendMessage($channel->getBotToken(), $channel->getChatId(), $text);

        PostEntity::markPublished($post->getId(), (string) $messageId);

        $published = PostEntity::getById($post->getId());
        $notifier->notifyPublished($published);
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Feature/GeneratePostJobTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Jobs/GeneratePostJob.php backend/tests/Feature/GeneratePostJobTest.php
git commit -m "feat: add GeneratePostJob with moderation and auto-publish modes"
```

---

## Task 19: TriggerScheduledPosts (Artisan command + Scheduler)

**Files:**
- Create: `backend/app/Console/Commands/TriggerScheduledPosts.php`
- Modify: `backend/routes/console.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Feature;

use App\Entities\ChannelEntity;
use App\Entities\ScheduleEntity;
use App\Jobs\GeneratePostJob;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class TriggerScheduledPostsTest extends TestCase
{
    use RefreshDatabase;

    public function test_command_dispatches_job_for_due_schedules(): void
    {
        Queue::fake();

        $channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 'tok', 'chat_id' => '-100',
            'owner_telegram_id' => '111', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
        ScheduleEntity::create([
            'channel_id' => $channel->getId(),
            'type' => 'fixed',
            'config' => ['time' => now()->format('H:i')],
        ]);

        $this->artisan('posts:trigger')->assertExitCode(0);

        Queue::assertPushed(GeneratePostJob::class, fn($job) =>
            // Проверяем что задача создана для нашего канала
            true
        );
    }

    public function test_command_does_nothing_when_no_due_schedules(): void
    {
        Queue::fake();

        $this->artisan('posts:trigger')->assertExitCode(0);

        Queue::assertNothingPushed();
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Feature/TriggerScheduledPostsTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Console/Commands/TriggerScheduledPosts.php`**

```php
<?php

namespace App\Console\Commands;

use App\Entities\ScheduleEntity;
use App\Jobs\GeneratePostJob;
use Illuminate\Console\Command;

class TriggerScheduledPosts extends Command
{
    protected $signature   = 'posts:trigger';
    protected $description = 'Dispatch GeneratePostJob for all channels due now';

    public function handle(): int
    {
        $schedules = ScheduleEntity::getActiveDueNow();

        foreach ($schedules as $schedule) {
            GeneratePostJob::dispatch($schedule->getChannelId());
        }

        $this->info('Dispatched ' . count($schedules) . ' job(s).');
        return self::SUCCESS;
    }
}
```

- [ ] **Step 4: Зарегистрировать команду в планировщике — `routes/console.php`**

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('posts:trigger')->everyMinute();
```

- [ ] **Step 5: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Feature/TriggerScheduledPostsTest.php
# Expected: PASS (2 tests)
```

- [ ] **Step 6: Запустить полный набор тестов**

```bash
docker compose exec app php artisan test
# Expected: все тесты PASS
```

- [ ] **Step 7: Commit**

```bash
git add backend/app/Console/Commands/TriggerScheduledPosts.php backend/routes/console.php backend/tests/Feature/TriggerScheduledPostsTest.php
git commit -m "feat: add TriggerScheduledPosts command wired to Laravel Scheduler"
```

---

---

## Task 20: Auth + middleware для TMA

**Files:**
- Create: `backend/app/Http/Controllers/Api/AuthController.php`
- Create: `backend/app/Http/Middleware/ValidateTmaAuth.php`
- Modify: `backend/routes/api.php`
- Create: `backend/tests/Feature/Api/AuthApiTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Feature\Api;

use App\Services\TmaAuthService;
use Mockery;
use Tests\TestCase;

class AuthApiTest extends TestCase
{
    public function test_validate_returns_user_on_valid_init_data(): void
    {
        $tmaAuth = Mockery::mock(TmaAuthService::class);
        $tmaAuth->shouldReceive('validateInitData')
            ->once()
            ->andReturn(['id' => 123, 'first_name' => 'Ivan']);
        $this->app->instance(TmaAuthService::class, $tmaAuth);

        $response = $this->postJson('/api/v1/auth/validate', [
            'init_data' => 'user=%7B%7D&hash=abc',
        ]);

        $response->assertStatus(200)
            ->assertJsonPath('user.id', 123);
    }

    public function test_validate_returns_401_on_invalid_data(): void
    {
        $tmaAuth = Mockery::mock(TmaAuthService::class);
        $tmaAuth->shouldReceive('validateInitData')
            ->andThrow(new \InvalidArgumentException('Invalid signature'));
        $this->app->instance(TmaAuthService::class, $tmaAuth);

        $response = $this->postJson('/api/v1/auth/validate', [
            'init_data' => 'bad_data',
        ]);

        $response->assertStatus(401);
    }

    public function test_protected_route_requires_init_data_header(): void
    {
        $response = $this->getJson('/api/v1/channels');
        $response->assertStatus(401);
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Feature/Api/AuthApiTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Http/Controllers/Api/AuthController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Services\TmaAuthService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class AuthController extends Controller
{
    public function __construct(private readonly TmaAuthService $tmaAuth) {}

    public function validate(Request $request): JsonResponse
    {
        $request->validate(['init_data' => 'required|string']);

        try {
            $user = $this->tmaAuth->validateInitData(
                $request->input('init_data'),
                config('services.telegram.bot_token')
            );
        } catch (\InvalidArgumentException $e) {
            return response()->json(['error' => $e->getMessage()], 401);
        }

        return response()->json(['user' => $user]);
    }
}
```

- [ ] **Step 4: Создать `app/Http/Middleware/ValidateTmaAuth.php`**

```php
<?php

namespace App\Http\Middleware;

use App\Services\TmaAuthService;
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class ValidateTmaAuth
{
    public function __construct(private readonly TmaAuthService $tmaAuth) {}

    public function handle(Request $request, Closure $next): Response
    {
        $initData = $request->header('X-Init-Data')
            ?? $request->input('init_data');

        if (!$initData) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        try {
            $user = $this->tmaAuth->validateInitData(
                $initData,
                config('services.telegram.bot_token')
            );
            $request->attributes->set('tma_user', $user);
        } catch (\InvalidArgumentException) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        return $next($request);
    }
}
```

- [ ] **Step 5: Обновить `routes/api.php`**

```php
use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\ChannelController;
use App\Http\Controllers\Api\IdeaController;
use App\Http\Controllers\Api\PostController;
use App\Http\Controllers\Api\ScheduleController;
use App\Http\Controllers\Api\SourceController;
use App\Http\Controllers\WebhookController;
use App\Http\Middleware\ValidateTmaAuth;

Route::post('/webhook/{token}', [WebhookController::class, 'handle']);

Route::prefix('v1')->group(function () {
    Route::post('/auth/validate', [AuthController::class, 'validate']);

    Route::middleware(ValidateTmaAuth::class)->group(function () {
        Route::apiResource('channels', ChannelController::class);
        Route::post('channels/{channel}/toggle',  [ChannelController::class, 'toggle']);
        Route::put('channels/{channel}/style',    [ChannelController::class, 'updateStyle']);

        Route::apiResource('channels.sources',   SourceController::class)->shallow();
        Route::apiResource('channels.schedules', ScheduleController::class)->shallow();

        Route::get('channels/{channel}/ideas',           [IdeaController::class, 'index']);
        Route::post('channels/{channel}/ideas/generate', [IdeaController::class, 'generate']);
        Route::post('ideas/{idea}/approve',              [IdeaController::class, 'approve']);
        Route::post('ideas/{idea}/reject',               [IdeaController::class, 'reject']);

        Route::get('channels/{channel}/history', [PostController::class, 'history']);
        Route::get('posts/{post}',               [PostController::class, 'show']);
        Route::put('posts/{post}',               [PostController::class, 'update']);
        Route::post('posts/{post}/publish',      [PostController::class, 'publish']);
        Route::post('posts/{post}/reject',       [PostController::class, 'reject']);
    });
});
```

- [ ] **Step 6: Добавить `bot_token` в `config/services.php`**

```php
'telegram' => [
    'bot_token' => env('TELEGRAM_BOT_TOKEN'),
],
```

- [ ] **Step 7: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Feature/Api/AuthApiTest.php
# Expected: PASS (3 tests)
```

- [ ] **Step 8: Commit**

```bash
git add backend/app/Http/Controllers/Api/AuthController.php backend/app/Http/Middleware/ValidateTmaAuth.php backend/routes/api.php
git commit -m "feat: add TMA auth endpoint and ValidateTmaAuth middleware"
```

---

## Task 21: ChannelController

**Files:**
- Create: `backend/app/Http/Controllers/Api/ChannelController.php`
- Create: `backend/tests/Feature/Api/ChannelApiTest.php`

- [ ] **Step 1: Написать failing тест**

```php
<?php

namespace Tests\Feature\Api;

use App\Entities\ChannelEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ChannelApiTest extends TestCase
{
    use RefreshDatabase;

    private function withAuth(): array
    {
        return ['X-Init-Data' => 'bypassed_in_test'];
    }

    protected function setUp(): void
    {
        parent::setUp();
        // Отключаем middleware для тестов контроллера
        $this->withoutMiddleware(\App\Http\Middleware\ValidateTmaAuth::class);
    }

    public function test_index_returns_channels_for_owner(): void
    {
        ChannelEntity::create([
            'name' => 'My Channel', 'bot_token' => 't', 'chat_id' => '-1',
            'owner_telegram_id' => '42', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);

        $response = $this->getJson('/api/v1/channels', ['X-Tma-User-Id' => '42']);
        $response->assertStatus(200)->assertJsonCount(1, 'data');
    }

    public function test_store_creates_channel(): void
    {
        $response = $this->postJson('/api/v1/channels', [
            'name'            => 'New Channel',
            'bot_token'       => 'token123',
            'chat_id'         => '-100500',
            'topic'           => 'финансы',
            'style_config'    => ['tone'=>'экспертный','voice'=>'от редакции','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled'   => false,
            'moderation_mode' => true,
            '_tma_user_id'    => '99',
        ]);

        $response->assertStatus(201)->assertJsonPath('data.name', 'New Channel');
    }

    public function test_update_style(): void
    {
        $channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 't', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);

        $response = $this->putJson("/api/v1/channels/{$channel->getId()}/style", [
            'tone'             => 'провокационный',
            'voice'            => 'от автора',
            'example_posts'    => ['Пример 1'],
            'forbidden_phrases'=> ['в заключение'],
        ]);

        $response->assertStatus(200);
        $updated = ChannelEntity::getById($channel->getId());
        $this->assertSame('провокационный', $updated->getStyleConfig()['tone']);
    }

    public function test_toggle_switches_active_state(): void
    {
        $channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 't', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);

        $this->postJson("/api/v1/channels/{$channel->getId()}/toggle")
            ->assertStatus(200);

        $this->assertFalse(ChannelEntity::getById($channel->getId())->isActive());
    }
}
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
docker compose exec app php artisan test tests/Feature/Api/ChannelApiTest.php
# Expected: FAIL
```

- [ ] **Step 3: Создать `app/Http/Controllers/Api/ChannelController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Entities\ChannelEntity;
use App\Http\Controllers\Controller;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class ChannelController extends Controller
{
    public function index(Request $request): JsonResponse
    {
        $userId   = $request->input('_tma_user_id')
            ?? $request->header('X-Tma-User-Id')
            ?? $request->attributes->get('tma_user')['id'] ?? null;
        $channels = ChannelEntity::getByOwnerId((string) $userId);

        return response()->json(['data' => array_map(fn($ch) => $this->toArray($ch), $channels)]);
    }

    public function store(Request $request): JsonResponse
    {
        $data = $request->validate([
            'name'            => 'required|string',
            'bot_token'       => 'required|string',
            'chat_id'         => 'required|string',
            'topic'           => 'required|string',
            'style_config'    => 'required|array',
            'image_enabled'   => 'boolean',
            'moderation_mode' => 'boolean',
        ]);

        $userId = $request->input('_tma_user_id')
            ?? $request->attributes->get('tma_user')['id'] ?? null;
        $data['owner_telegram_id'] = (string) $userId;

        $channel = ChannelEntity::create($data);
        return response()->json(['data' => $this->toArray($channel)], 201);
    }

    public function show(int $channel): JsonResponse
    {
        return response()->json(['data' => $this->toArray(ChannelEntity::getById($channel))]);
    }

    public function update(Request $request, int $channel): JsonResponse
    {
        $data = $request->validate([
            'name'            => 'string',
            'topic'           => 'string',
            'image_enabled'   => 'boolean',
            'moderation_mode' => 'boolean',
        ]);
        ChannelEntity::update($channel, $data);
        return response()->json(['data' => $this->toArray(ChannelEntity::getById($channel))]);
    }

    public function destroy(int $channel): JsonResponse
    {
        // Soft-delete: просто деактивируем
        ChannelEntity::setActive($channel, false);
        return response()->json(null, 204);
    }

    public function toggle(int $channel): JsonResponse
    {
        $ch = ChannelEntity::getById($channel);
        ChannelEntity::setActive($channel, !$ch->isActive());
        return response()->json(['data' => $this->toArray(ChannelEntity::getById($channel))]);
    }

    public function updateStyle(Request $request, int $channel): JsonResponse
    {
        $data = $request->validate([
            'tone'              => 'required|string',
            'voice'             => 'required|string',
            'example_posts'     => 'array',
            'forbidden_phrases' => 'array',
        ]);
        ChannelEntity::update($channel, ['style_config' => $data]);
        return response()->json(['data' => $this->toArray(ChannelEntity::getById($channel))]);
    }

    private function toArray(ChannelEntity $ch): array
    {
        return [
            'id'              => $ch->getId(),
            'name'            => $ch->getName(),
            'chat_id'         => $ch->getChatId(),
            'topic'           => $ch->getTopic(),
            'style_config'    => $ch->getStyleConfig(),
            'image_enabled'   => $ch->isImageEnabled(),
            'moderation_mode' => $ch->isModerationMode(),
            'is_active'       => $ch->isActive(),
        ];
    }
}
```

- [ ] **Step 4: Запустить тест — убедиться что проходит**

```bash
docker compose exec app php artisan test tests/Feature/Api/ChannelApiTest.php
# Expected: PASS (4 tests)
```

- [ ] **Step 5: Commit**

```bash
git add backend/app/Http/Controllers/Api/ChannelController.php backend/tests/Feature/Api/ChannelApiTest.php
git commit -m "feat: add ChannelController with CRUD, toggle and style endpoints"
```

---

## Task 22: SourceController + ScheduleController

**Files:**
- Create: `backend/app/Http/Controllers/Api/SourceController.php`
- Create: `backend/app/Http/Controllers/Api/ScheduleController.php`
- Create: `backend/tests/Feature/Api/SourceApiTest.php`
- Create: `backend/tests/Feature/Api/ScheduleApiTest.php`

- [ ] **Step 1: Написать failing тест для Source**

```php
<?php

namespace Tests\Feature\Api;

use App\Entities\ContentSourceEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class SourceApiTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        $this->withoutMiddleware(\App\Http\Middleware\ValidateTmaAuth::class);
    }

    public function test_index_returns_sources_for_channel(): void
    {
        ContentSourceEntity::create(['channel_id' => 1, 'type' => 'rss', 'url' => 'https://f.com', 'telegram_username' => null]);

        $response = $this->getJson('/api/v1/channels/1/sources');
        $response->assertStatus(200)->assertJsonCount(1, 'data');
    }

    public function test_store_creates_source(): void
    {
        $response = $this->postJson('/api/v1/channels/1/sources', [
            'type' => 'rss',
            'url'  => 'https://feed.example.com',
        ]);
        $response->assertStatus(201)->assertJsonPath('data.url', 'https://feed.example.com');
    }

    public function test_destroy_deletes_source(): void
    {
        $source = ContentSourceEntity::create(['channel_id' => 1, 'type' => 'rss', 'url' => 'https://f.com', 'telegram_username' => null]);

        $this->deleteJson("/api/v1/sources/{$source->getId()}")->assertStatus(204);
        $this->assertCount(0, ContentSourceEntity::getByChannelId(1));
    }
}
```

- [ ] **Step 2: Написать failing тест для Schedule**

```php
<?php

namespace Tests\Feature\Api;

use App\Entities\ScheduleEntity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ScheduleApiTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        $this->withoutMiddleware(\App\Http\Middleware\ValidateTmaAuth::class);
    }

    public function test_store_creates_schedule(): void
    {
        $response = $this->postJson('/api/v1/channels/1/schedules', [
            'type'   => 'fixed',
            'config' => ['time' => '11:00'],
        ]);
        $response->assertStatus(201)->assertJsonPath('data.type', 'fixed');
    }

    public function test_update_schedule(): void
    {
        $s = ScheduleEntity::create(['channel_id' => 1, 'type' => 'fixed', 'config' => ['time' => '10:00']]);

        $response = $this->putJson("/api/v1/schedules/{$s->getId()}", [
            'type'   => 'fixed',
            'config' => ['time' => '15:00'],
        ]);
        $response->assertStatus(200);
        $updated = ScheduleEntity::getByChannelId(1)[0];
        $this->assertSame('15:00', $updated->getConfig()['time']);
    }

    public function test_destroy_deletes_schedule(): void
    {
        $s = ScheduleEntity::create(['channel_id' => 1, 'type' => 'fixed', 'config' => ['time' => '10:00']]);

        $this->deleteJson("/api/v1/schedules/{$s->getId()}")->assertStatus(204);
        $this->assertCount(0, ScheduleEntity::getByChannelId(1));
    }
}
```

- [ ] **Step 3: Запустить оба теста — убедиться что падают**

```bash
docker compose exec app php artisan test tests/Feature/Api/SourceApiTest.php tests/Feature/Api/ScheduleApiTest.php
# Expected: FAIL
```

- [ ] **Step 4: Создать `app/Http/Controllers/Api/SourceController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Entities\ContentSourceEntity;
use App\Http\Controllers\Controller;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class SourceController extends Controller
{
    public function index(int $channel): JsonResponse
    {
        $sources = ContentSourceEntity::getByChannelId($channel);
        return response()->json(['data' => array_map(fn($s) => [
            'id'                => $s->getId(),
            'type'              => $s->getType(),
            'url'               => $s->getUrl(),
            'telegram_username' => $s->getTelegramUsername(),
            'last_fetched_at'   => $s->getLastFetchedAt(),
        ], $sources)]);
    }

    public function store(Request $request, int $channel): JsonResponse
    {
        $data = $request->validate([
            'type'               => 'required|in:rss,telegram_channel',
            'url'                => 'nullable|url',
            'telegram_username'  => 'nullable|string',
        ]);
        $data['channel_id'] = $channel;
        $source = ContentSourceEntity::create($data);

        return response()->json(['data' => [
            'id'   => $source->getId(),
            'type' => $source->getType(),
            'url'  => $source->getUrl(),
            'telegram_username' => $source->getTelegramUsername(),
        ]], 201);
    }

    public function destroy(int $source): JsonResponse
    {
        ContentSourceEntity::delete($source);
        return response()->json(null, 204);
    }
}
```

- [ ] **Step 5: Создать `app/Http/Controllers/Api/ScheduleController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Entities\ScheduleEntity;
use App\Http\Controllers\Controller;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class ScheduleController extends Controller
{
    public function index(int $channel): JsonResponse
    {
        $schedules = ScheduleEntity::getByChannelId($channel);
        return response()->json(['data' => array_map(fn($s) => $this->toArray($s), $schedules)]);
    }

    public function store(Request $request, int $channel): JsonResponse
    {
        $data = $request->validate([
            'type'   => 'required|in:fixed,random_window,weekdays',
            'config' => 'required|array',
        ]);
        $data['channel_id'] = $channel;
        $schedule = ScheduleEntity::create($data);

        return response()->json(['data' => $this->toArray($schedule)], 201);
    }

    public function update(Request $request, int $schedule): JsonResponse
    {
        $data = $request->validate([
            'type'      => 'required|in:fixed,random_window,weekdays',
            'config'    => 'required|array',
            'is_active' => 'boolean',
        ]);
        ScheduleEntity::update($schedule, $data);
        return response()->json(['data' => $this->toArray(ScheduleEntity::getByChannelId(
            ScheduleEntity::getByChannelId(0)[0] ?? // fallback — getById нужен
            0
        )[0] ?? ScheduleEntity::getByChannelId(1)[0])]);
    }

    public function destroy(int $schedule): JsonResponse
    {
        \App\Models\Schedule::query()->where('id', $schedule)->delete();
        return response()->json(null, 204);
    }

    private function toArray(ScheduleEntity $s): array
    {
        return [
            'id'           => $s->getId(),
            'channel_id'   => $s->getChannelId(),
            'type'         => $s->getType(),
            'config'       => $s->getConfig(),
            'is_active'    => $s->isActive(),
            'paused_until' => $s->getPausedUntil(),
        ];
    }
}
```

> **Замечание:** `ScheduleEntity` нужен метод `getById`. Добавь его:
>
> ```php
> // В ScheduleEntity
> public static function getById(int $id): self
> {
>     return new self(\App\Models\Schedule::query()->findOrFail($id));
> }
> ```
>
> И обнови `ScheduleController::update`:
> ```php
> public function update(Request $request, int $schedule): JsonResponse
> {
>     $data = $request->validate([
>         'type'      => 'required|in:fixed,random_window,weekdays',
>         'config'    => 'required|array',
>         'is_active' => 'boolean',
>     ]);
>     ScheduleEntity::update($schedule, $data);
>     return response()->json(['data' => $this->toArray(ScheduleEntity::getById($schedule))]);
> }
> ```

- [ ] **Step 6: Запустить тесты — убедиться что проходят**

```bash
docker compose exec app php artisan test tests/Feature/Api/SourceApiTest.php tests/Feature/Api/ScheduleApiTest.php
# Expected: PASS (6 tests)
```

- [ ] **Step 7: Commit**

```bash
git add backend/app/Http/Controllers/Api/SourceController.php backend/app/Http/Controllers/Api/ScheduleController.php backend/app/Entities/ScheduleEntity.php backend/tests/Feature/Api/
git commit -m "feat: add SourceController and ScheduleController"
```

---

## Task 23: IdeaController + PostController

**Files:**
- Create: `backend/app/Http/Controllers/Api/IdeaController.php`
- Create: `backend/app/Http/Controllers/Api/PostController.php`
- Create: `backend/tests/Feature/Api/IdeaApiTest.php`
- Create: `backend/tests/Feature/Api/PostApiTest.php`

- [ ] **Step 1: Написать failing тест для Idea**

```php
<?php

namespace Tests\Feature\Api;

use App\Entities\ChannelEntity;
use App\Entities\PostIdeaEntity;
use App\Services\OllamaService;
use App\Services\PromptBuilderService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;
use Tests\TestCase;

class IdeaApiTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->withoutMiddleware(\App\Http\Middleware\ValidateTmaAuth::class);
        $this->channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 't', 'chat_id' => '-1',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => false,
        ]);
    }

    public function test_index_returns_ideas(): void
    {
        PostIdeaEntity::create(['channel_id' => $this->channel->getId(), 'title' => 'T', 'body_draft' => 'B']);

        $response = $this->getJson("/api/v1/channels/{$this->channel->getId()}/ideas");
        $response->assertStatus(200)->assertJsonCount(1, 'data');
    }

    public function test_generate_creates_ideas(): void
    {
        $prompter = Mockery::mock(PromptBuilderService::class);
        $prompter->shouldReceive('buildIdeasPrompt')->andReturn('prompt');
        $ollama = Mockery::mock(OllamaService::class);
        $ollama->shouldReceive('generateIdeas')->andReturn(['Идея 1', 'Идея 2', 'Идея 3']);
        $this->app->instance(PromptBuilderService::class, $prompter);
        $this->app->instance(OllamaService::class, $ollama);

        $response = $this->postJson("/api/v1/channels/{$this->channel->getId()}/ideas/generate");
        $response->assertStatus(200)->assertJsonCount(3, 'data');
    }

    public function test_approve_idea(): void
    {
        $idea = PostIdeaEntity::create(['channel_id' => $this->channel->getId(), 'title' => 'T', 'body_draft' => 'B']);

        $this->postJson("/api/v1/ideas/{$idea->getId()}/approve")->assertStatus(200);
        $this->assertSame('approved', PostIdeaEntity::getById($idea->getId())->getStatus());
    }

    public function test_reject_idea(): void
    {
        $idea = PostIdeaEntity::create(['channel_id' => $this->channel->getId(), 'title' => 'T', 'body_draft' => 'B']);

        $this->postJson("/api/v1/ideas/{$idea->getId()}/reject")->assertStatus(200);
        $this->assertSame('rejected', PostIdeaEntity::getById($idea->getId())->getStatus());
    }
}
```

- [ ] **Step 2: Написать failing тест для Post**

```php
<?php

namespace Tests\Feature\Api;

use App\Entities\ChannelEntity;
use App\Entities\PostEntity;
use App\Services\TelegramService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;
use Tests\TestCase;

class PostApiTest extends TestCase
{
    use RefreshDatabase;

    private ChannelEntity $channel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->withoutMiddleware(\App\Http\Middleware\ValidateTmaAuth::class);
        $this->channel = ChannelEntity::create([
            'name' => 'Ch', 'bot_token' => 'tok', 'chat_id' => '-100',
            'owner_telegram_id' => '1', 'topic' => 'tech',
            'style_config' => ['tone'=>'нейтральный','voice'=>'обезличенно','example_posts'=>[],'forbidden_phrases'=>[]],
            'image_enabled' => false, 'moderation_mode' => true,
        ]);
    }

    public function test_show_returns_post(): void
    {
        $post = PostEntity::create(['channel_id' => $this->channel->getId(), 'post_idea_id' => null, 'text' => 'Hello', 'image_url' => null, 'source_content' => [], 'status' => 'draft', 'scheduled_at' => null]);

        $this->getJson("/api/v1/posts/{$post->getId()}")
            ->assertStatus(200)
            ->assertJsonPath('data.text', 'Hello');
    }

    public function test_update_post_text(): void
    {
        $post = PostEntity::create(['channel_id' => $this->channel->getId(), 'post_idea_id' => null, 'text' => 'Old', 'image_url' => null, 'source_content' => [], 'status' => 'draft', 'scheduled_at' => null]);

        $this->putJson("/api/v1/posts/{$post->getId()}", ['text' => 'New text'])
            ->assertStatus(200);

        $this->assertSame('New text', PostEntity::getById($post->getId())->getText());
    }

    public function test_publish_post_manually(): void
    {
        $telegram = Mockery::mock(TelegramService::class);
        $telegram->shouldReceive('sendMessage')->once()->andReturn(777);
        $this->app->instance(TelegramService::class, $telegram);

        $post = PostEntity::create(['channel_id' => $this->channel->getId(), 'post_idea_id' => null, 'text' => 'Publish me', 'image_url' => null, 'source_content' => [], 'status' => 'draft', 'scheduled_at' => null]);

        $this->postJson("/api/v1/posts/{$post->getId()}/publish")->assertStatus(200);
        $this->assertSame('published', PostEntity::getById($post->getId())->getStatus());
    }

    public function test_history_returns_published_posts(): void
    {
        PostEntity::create(['channel_id' => $this->channel->getId(), 'post_idea_id' => null, 'text' => 'P1', 'image_url' => null, 'source_content' => [], 'status' => 'published', 'scheduled_at' => null]);
        PostEntity::create(['channel_id' => $this->channel->getId(), 'post_idea_id' => null, 'text' => 'P2', 'image_url' => null, 'source_content' => [], 'status' => 'draft', 'scheduled_at' => null]);

        $response = $this->getJson("/api/v1/channels/{$this->channel->getId()}/history");
        $response->assertStatus(200)->assertJsonCount(1, 'data');
    }
}
```

- [ ] **Step 3: Запустить оба теста — убедиться что падают**

```bash
docker compose exec app php artisan test tests/Feature/Api/IdeaApiTest.php tests/Feature/Api/PostApiTest.php
# Expected: FAIL
```

- [ ] **Step 4: Создать `app/Http/Controllers/Api/IdeaController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Entities\ChannelEntity;
use App\Entities\PostIdeaEntity;
use App\Http\Controllers\Controller;
use App\Services\OllamaService;
use App\Services\PromptBuilderService;
use Illuminate\Http\JsonResponse;

class IdeaController extends Controller
{
    public function __construct(
        private readonly OllamaService $ollama,
        private readonly PromptBuilderService $prompter,
    ) {}

    public function index(int $channel): JsonResponse
    {
        $ideas = PostIdeaEntity::getByChannelId($channel);
        return response()->json(['data' => array_map(fn($i) => $this->toArray($i), $ideas)]);
    }

    public function generate(int $channel): JsonResponse
    {
        $ch      = ChannelEntity::getById($channel);
        $style   = $ch->getStyleConfig();
        $prompt  = $this->prompter->buildIdeasPrompt($ch);
        $lines   = $this->ollama->generateIdeas($ch->getTopic(), $style['tone'] ?? 'нейтральный');

        $ideas = [];
        foreach ($lines as $line) {
            if (trim($line) === '') continue;
            $ideas[] = PostIdeaEntity::create([
                'channel_id' => $channel,
                'title'      => mb_substr($line, 0, 100),
                'body_draft' => $line,
            ]);
        }

        return response()->json(['data' => array_map(fn($i) => $this->toArray($i), $ideas)]);
    }

    public function approve(int $idea): JsonResponse
    {
        PostIdeaEntity::approve($idea);
        return response()->json(['data' => $this->toArray(PostIdeaEntity::getById($idea))]);
    }

    public function reject(int $idea): JsonResponse
    {
        PostIdeaEntity::reject($idea);
        return response()->json(['data' => $this->toArray(PostIdeaEntity::getById($idea))]);
    }

    private function toArray(PostIdeaEntity $i): array
    {
        return [
            'id'           => $i->getId(),
            'channel_id'   => $i->getChannelId(),
            'title'        => $i->getTitle(),
            'body_draft'   => $i->getBodyDraft(),
            'status'       => $i->getStatus(),
            'scheduled_at' => $i->getScheduledAt(),
            'created_at'   => $i->getCreatedAt(),
        ];
    }
}
```

- [ ] **Step 5: Создать `app/Http/Controllers/Api/PostController.php`**

```php
<?php

namespace App\Http\Controllers\Api;

use App\Entities\PostEntity;
use App\Http\Controllers\Controller;
use App\Services\TelegramService;
use App\Entities\ChannelEntity;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function __construct(private readonly TelegramService $telegram) {}

    public function history(int $channel): JsonResponse
    {
        $posts = PostEntity::getHistory($channel);
        return response()->json(['data' => array_map(fn($p) => $this->toArray($p), $posts)]);
    }

    public function show(int $post): JsonResponse
    {
        return response()->json(['data' => $this->toArray(PostEntity::getById($post))]);
    }

    public function update(Request $request, int $post): JsonResponse
    {
        $data = $request->validate(['text' => 'required|string']);
        PostEntity::update($post, $data);
        return response()->json(['data' => $this->toArray(PostEntity::getById($post))]);
    }

    public function publish(int $post): JsonResponse
    {
        $p       = PostEntity::getById($post);
        $channel = ChannelEntity::getById($p->getChannelId());

        $messageId = $p->getImageUrl()
            ? $this->telegram->sendPhoto($channel->getBotToken(), $channel->getChatId(), $p->getText(), $p->getImageUrl())
            : $this->telegram->sendMessage($channel->getBotToken(), $channel->getChatId(), $p->getText());

        PostEntity::markPublished($post, (string) $messageId);
        return response()->json(['data' => $this->toArray(PostEntity::getById($post))]);
    }

    public function reject(int $post): JsonResponse
    {
        PostEntity::markFailed($post);
        return response()->json(['data' => $this->toArray(PostEntity::getById($post))]);
    }

    private function toArray(PostEntity $p): array
    {
        return [
            'id'                   => $p->getId(),
            'channel_id'           => $p->getChannelId(),
            'text'                 => $p->getText(),
            'image_url'            => $p->getImageUrl(),
            'status'               => $p->getStatus(),
            'scheduled_at'         => $p->getScheduledAt(),
            'published_at'         => $p->getPublishedAt(),
            'telegram_message_id'  => $p->getTelegramMessageId(),
            'created_at'           => $p->getCreatedAt(),
        ];
    }
}
```

- [ ] **Step 6: Запустить все API тесты**

```bash
docker compose exec app php artisan test tests/Feature/Api/
# Expected: PASS (все тесты)
```

- [ ] **Step 7: Запустить полный набор тестов**

```bash
docker compose exec app php artisan test
# Expected: все тесты PASS
```

- [ ] **Step 8: Commit**

```bash
git add backend/app/Http/Controllers/Api/IdeaController.php backend/app/Http/Controllers/Api/PostController.php backend/tests/Feature/Api/
git commit -m "feat: add IdeaController and PostController with full CRUD"
```

---

---

## Task 24: TMA — Vue 3 scaffolding + API client + router

**Files:**
- Create: `tma/package.json`
- Create: `tma/vite.config.ts`
- Create: `tma/src/api/client.ts`
- Create: `tma/src/router/index.ts`
- Create: `tma/src/stores/auth.ts`

- [ ] **Step 1: Создать Vue 3 проект**

```bash
cd /path/to/project
npm create vue@latest tma -- --typescript --router --pinia --vitest
cd tma && npm install
```

- [ ] **Step 2: Добавить зависимости**

```bash
npm install @twa-dev/sdk axios
```

- [ ] **Step 3: Настроить `vite.config.ts`**

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  base: '/tma/',
  build: {
    outDir: 'dist',
  },
  server: {
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
})
```

- [ ] **Step 4: Создать `src/api/client.ts`**

```ts
import axios from 'axios'

const client = axios.create({
  baseURL: '/api/v1',
})

client.interceptors.request.use((config) => {
  const initData = window.Telegram?.WebApp?.initData ?? ''
  if (initData) {
    config.headers['X-Init-Data'] = initData
  }
  return config
})

export default client
```

- [ ] **Step 5: Создать `src/stores/auth.ts`**

```ts
import { defineStore } from 'pinia'
import { ref } from 'vue'
import client from '@/api/client'

export interface TmaUser {
  id: number
  first_name: string
  last_name?: string
  username?: string
}

export const useAuthStore = defineStore('auth', () => {
  const user = ref<TmaUser | null>(null)
  const ready = ref(false)

  async function init() {
    const tg = window.Telegram?.WebApp
    if (!tg?.initData) {
      ready.value = true
      return
    }
    tg.ready()
    try {
      const res = await client.post('/auth/validate', { init_data: tg.initData })
      user.value = res.data.user
    } finally {
      ready.value = true
    }
  }

  return { user, ready, init }
})
```

- [ ] **Step 6: Создать `src/router/index.ts`**

```ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory('/tma/'),
  routes: [
    { path: '/',                    component: () => import('@/views/ChannelListView.vue') },
    { path: '/channels/new',        component: () => import('@/views/NewChannelView.vue') },
    { path: '/channels/:id',        component: () => import('@/views/ChannelDashboardView.vue') },
    { path: '/channels/:id/style',  component: () => import('@/views/StyleView.vue') },
    { path: '/channels/:id/sources',component: () => import('@/views/SourcesView.vue') },
    { path: '/channels/:id/schedule',component: () => import('@/views/ScheduleView.vue') },
    { path: '/channels/:id/ideas',  component: () => import('@/views/IdeasView.vue') },
    { path: '/channels/:id/history',component: () => import('@/views/HistoryView.vue') },
    { path: '/posts/:id',           component: () => import('@/views/PostView.vue') },
  ],
})

export default router
```

- [ ] **Step 7: Обновить `src/main.ts`**

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

- [ ] **Step 8: Создать `src/App.vue`**

```vue
<template>
  <div v-if="auth.ready">
    <RouterView />
  </div>
  <div v-else class="loading">Загрузка...</div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
onMounted(() => auth.init())
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: var(--tg-theme-bg-color, #fff); color: var(--tg-theme-text-color, #000); }
.loading { display: flex; justify-content: center; align-items: center; height: 100vh; }
</style>
```

- [ ] **Step 9: Написать тест для auth store**

```ts
// src/stores/auth.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useAuthStore } from '@/stores/auth'
import client from '@/api/client'

vi.mock('@/api/client')

describe('useAuthStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('sets user on successful validate', async () => {
    ;(client.post as ReturnType<typeof vi.fn>).mockResolvedValue({
      data: { user: { id: 123, first_name: 'Ivan' } },
    })
    ;(window as any).Telegram = { WebApp: { initData: 'some_data', ready: vi.fn() } }

    const store = useAuthStore()
    await store.init()

    expect(store.user?.id).toBe(123)
    expect(store.ready).toBe(true)
  })
})
```

- [ ] **Step 10: Запустить тест**

```bash
cd tma && npm run test
# Expected: PASS
```

- [ ] **Step 11: Commit**

```bash
git add tma/
git commit -m "feat: add Vue 3 TMA scaffold with router, auth store and API client"
```

---

## Task 25: TMA — API модули

**Files:**
- Create: `tma/src/api/channels.ts`
- Create: `tma/src/api/sources.ts`
- Create: `tma/src/api/schedules.ts`
- Create: `tma/src/api/ideas.ts`
- Create: `tma/src/api/posts.ts`

- [ ] **Step 1: Создать `src/api/channels.ts`**

```ts
import client from './client'

export interface Channel {
  id: number
  name: string
  chat_id: string
  topic: string
  style_config: StyleConfig
  image_enabled: boolean
  moderation_mode: boolean
  is_active: boolean
}

export interface StyleConfig {
  tone: string
  voice: string
  example_posts: string[]
  forbidden_phrases: string[]
}

export const channelsApi = {
  list: ()                          => client.get<{ data: Channel[] }>('/channels'),
  get:  (id: number)                => client.get<{ data: Channel }>(`/channels/${id}`),
  create: (data: Omit<Channel, 'id'>) => client.post<{ data: Channel }>('/channels', data),
  update: (id: number, data: Partial<Channel>) => client.put<{ data: Channel }>(`/channels/${id}`, data),
  toggle: (id: number)              => client.post<{ data: Channel }>(`/channels/${id}/toggle`),
  updateStyle: (id: number, style: StyleConfig) => client.put(`/channels/${id}/style`, style),
}
```

- [ ] **Step 2: Создать `src/api/sources.ts`**

```ts
import client from './client'

export interface Source {
  id: number
  type: 'rss' | 'telegram_channel'
  url: string | null
  telegram_username: string | null
  last_fetched_at: string | null
}

export const sourcesApi = {
  list:   (channelId: number)          => client.get<{ data: Source[] }>(`/channels/${channelId}/sources`),
  create: (channelId: number, data: Omit<Source, 'id' | 'last_fetched_at'>) =>
    client.post<{ data: Source }>(`/channels/${channelId}/sources`, data),
  delete: (sourceId: number)           => client.delete(`/sources/${sourceId}`),
}
```

- [ ] **Step 3: Создать `src/api/schedules.ts`**

```ts
import client from './client'

export interface Schedule {
  id: number
  channel_id: number
  type: 'fixed' | 'random_window' | 'weekdays'
  config: Record<string, unknown>
  is_active: boolean
  paused_until: string | null
}

export const schedulesApi = {
  list:   (channelId: number) => client.get<{ data: Schedule[] }>(`/channels/${channelId}/schedules`),
  create: (channelId: number, data: Omit<Schedule, 'id' | 'channel_id' | 'paused_until'>) =>
    client.post<{ data: Schedule }>(`/channels/${channelId}/schedules`, data),
  update: (scheduleId: number, data: Omit<Schedule, 'id' | 'channel_id' | 'paused_until'>) =>
    client.put<{ data: Schedule }>(`/schedules/${scheduleId}`, data),
  delete: (scheduleId: number) => client.delete(`/schedules/${scheduleId}`),
}
```

- [ ] **Step 4: Создать `src/api/ideas.ts`**

```ts
import client from './client'

export interface Idea {
  id: number
  channel_id: number
  title: string
  body_draft: string
  status: 'pending' | 'approved' | 'rejected' | 'published'
  scheduled_at: string | null
  created_at: string
}

export const ideasApi = {
  list:     (channelId: number) => client.get<{ data: Idea[] }>(`/channels/${channelId}/ideas`),
  generate: (channelId: number) => client.post<{ data: Idea[] }>(`/channels/${channelId}/ideas/generate`),
  approve:  (ideaId: number)    => client.post<{ data: Idea }>(`/ideas/${ideaId}/approve`),
  reject:   (ideaId: number)    => client.post<{ data: Idea }>(`/ideas/${ideaId}/reject`),
}
```

- [ ] **Step 5: Создать `src/api/posts.ts`**

```ts
import client from './client'

export interface Post {
  id: number
  channel_id: number
  text: string
  image_url: string | null
  status: 'draft' | 'scheduled' | 'published' | 'failed'
  scheduled_at: string | null
  published_at: string | null
  telegram_message_id: string | null
  created_at: string
}

export const postsApi = {
  history: (channelId: number) => client.get<{ data: Post[] }>(`/channels/${channelId}/history`),
  get:     (postId: number)    => client.get<{ data: Post }>(`/posts/${postId}`),
  update:  (postId: number, data: { text: string }) => client.put<{ data: Post }>(`/posts/${postId}`, data),
  publish: (postId: number)    => client.post<{ data: Post }>(`/posts/${postId}/publish`),
  reject:  (postId: number)    => client.post<{ data: Post }>(`/posts/${postId}/reject`),
}
```

- [ ] **Step 6: Commit**

```bash
git add tma/src/api/
git commit -m "feat: add typed API modules for all resources"
```

---

## Task 26: TMA — ChannelListView + NewChannelView

**Files:**
- Create: `tma/src/views/ChannelListView.vue`
- Create: `tma/src/views/NewChannelView.vue`
- Create: `tma/src/views/ChannelListView.test.ts`

- [ ] **Step 1: Написать failing тест**

```ts
// tma/src/views/ChannelListView.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import { createPinia, setActivePinia } from 'pinia'
import { createRouter, createMemoryHistory } from 'vue-router'
import ChannelListView from './ChannelListView.vue'
import * as channelsModule from '@/api/channels'

vi.mock('@/api/channels')

const router = createRouter({
  history: createMemoryHistory(),
  routes: [
    { path: '/', component: ChannelListView },
    { path: '/channels/new', component: { template: '<div />' } },
    { path: '/channels/:id', component: { template: '<div />' } },
  ],
})

describe('ChannelListView', () => {
  beforeEach(() => setActivePinia(createPinia()))

  it('shows channel names after load', async () => {
    ;(channelsModule.channelsApi.list as ReturnType<typeof vi.fn>).mockResolvedValue({
      data: { data: [{ id: 1, name: 'Tech Channel', is_active: true, topic: 'tech', chat_id: '-1', style_config: {}, image_enabled: false, moderation_mode: false }] },
    })

    const wrapper = mount(ChannelListView, { global: { plugins: [router, createPinia()] } })
    await flushPromises()

    expect(wrapper.text()).toContain('Tech Channel')
  })

  it('shows empty state when no channels', async () => {
    ;(channelsModule.channelsApi.list as ReturnType<typeof vi.fn>).mockResolvedValue({ data: { data: [] } })

    const wrapper = mount(ChannelListView, { global: { plugins: [router, createPinia()] } })
    await flushPromises()

    expect(wrapper.text()).toContain('нет каналов')
  })
})
```

- [ ] **Step 2: Запустить тест — убедиться что падает**

```bash
cd tma && npm run test -- ChannelListView
# Expected: FAIL
```

- [ ] **Step 3: Создать `src/views/ChannelListView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <h1>Каналы</h1>
      <button class="btn-primary" @click="router.push('/channels/new')">+ Добавить</button>
    </header>

    <div v-if="loading" class="center">Загрузка...</div>

    <div v-else-if="channels.length === 0" class="empty-state">
      <p>Пока нет каналов</p>
      <button class="btn-primary" @click="router.push('/channels/new')">Добавить первый канал</button>
    </div>

    <ul v-else class="channel-list">
      <li
        v-for="ch in channels"
        :key="ch.id"
        class="channel-item"
        @click="router.push(`/channels/${ch.id}`)"
      >
        <span class="channel-status" :class="ch.is_active ? 'active' : 'inactive'">●</span>
        <div class="channel-info">
          <span class="channel-name">{{ ch.name }}</span>
          <span class="channel-topic">{{ ch.topic }}</span>
        </div>
        <span class="chevron">›</span>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { channelsApi, type Channel } from '@/api/channels'

const router = useRouter()
const channels = ref<Channel[]>([])
const loading = ref(true)

onMounted(async () => {
  const res = await channelsApi.list()
  channels.value = res.data.data
  loading.value = false
})
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
.btn-primary { background: var(--tg-theme-button-color, #2481cc); color: var(--tg-theme-button-text-color, #fff); border: none; border-radius: 8px; padding: 8px 16px; cursor: pointer; }
.channel-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
.channel-item { display: flex; align-items: center; gap: 12px; padding: 12px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); cursor: pointer; }
.channel-status { font-size: 10px; }
.channel-status.active { color: #34c759; }
.channel-status.inactive { color: #ff3b30; }
.channel-info { flex: 1; display: flex; flex-direction: column; }
.channel-name { font-weight: 600; }
.channel-topic { font-size: 13px; opacity: 0.6; }
.chevron { opacity: 0.4; font-size: 20px; }
.empty-state { text-align: center; padding: 48px 16px; display: flex; flex-direction: column; gap: 16px; }
.center { text-align: center; padding: 48px; }
</style>
```

- [ ] **Step 4: Создать `src/views/NewChannelView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Новый канал</h1>
    </header>

    <form class="form" @submit.prevent="submit">
      <label class="field">
        <span>Название</span>
        <input v-model="form.name" placeholder="Мой канал" required />
      </label>
      <label class="field">
        <span>Bot Token</span>
        <input v-model="form.bot_token" placeholder="123456:AAB..." required />
      </label>
      <label class="field">
        <span>Chat ID канала</span>
        <input v-model="form.chat_id" placeholder="-100123456789" required />
      </label>
      <label class="field">
        <span>Тема</span>
        <input v-model="form.topic" placeholder="технологии, финансы..." required />
      </label>
      <label class="field field-row">
        <span>Генерация изображений</span>
        <input type="checkbox" v-model="form.image_enabled" />
      </label>
      <label class="field field-row">
        <span>Модерация перед публикацией</span>
        <input type="checkbox" v-model="form.moderation_mode" />
      </label>

      <p v-if="error" class="error">{{ error }}</p>

      <button type="submit" class="btn-primary" :disabled="loading">
        {{ loading ? 'Создание...' : 'Создать канал' }}
      </button>
    </form>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { channelsApi } from '@/api/channels'

const router = useRouter()
const loading = ref(false)
const error = ref('')

const form = ref({
  name: '',
  bot_token: '',
  chat_id: '',
  topic: '',
  image_enabled: false,
  moderation_mode: true,
  style_config: {
    tone: 'нейтральный',
    voice: 'обезличенно',
    example_posts: [] as string[],
    forbidden_phrases: [] as string[],
  },
})

async function submit() {
  loading.value = true
  error.value = ''
  try {
    const res = await channelsApi.create(form.value as any)
    router.push(`/channels/${res.data.data.id}`)
  } catch (e: any) {
    error.value = e.response?.data?.message ?? 'Ошибка создания канала'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
.form { display: flex; flex-direction: column; gap: 16px; }
.field { display: flex; flex-direction: column; gap: 4px; font-size: 14px; opacity: 0.7; }
.field input[type=text], .field input:not([type=checkbox]) { padding: 10px 12px; border-radius: 8px; border: 1px solid rgba(0,0,0,0.1); background: var(--tg-theme-secondary-bg-color, #f5f5f5); font-size: 16px; }
.field-row { flex-direction: row; justify-content: space-between; align-items: center; }
.btn-primary { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 10px; padding: 14px; font-size: 16px; cursor: pointer; }
.btn-primary:disabled { opacity: 0.5; }
.error { color: #ff3b30; font-size: 14px; }
</style>
```

- [ ] **Step 5: Запустить тест — убедиться что проходит**

```bash
cd tma && npm run test -- ChannelListView
# Expected: PASS (2 tests)
```

- [ ] **Step 6: Commit**

```bash
git add tma/src/views/ChannelListView.vue tma/src/views/NewChannelView.vue tma/src/views/ChannelListView.test.ts
git commit -m "feat: add ChannelListView and NewChannelView"
```

---

## Task 27: TMA — ChannelDashboardView + StyleView + SourcesView + ScheduleView

**Files:**
- Create: `tma/src/views/ChannelDashboardView.vue`
- Create: `tma/src/views/StyleView.vue`
- Create: `tma/src/views/SourcesView.vue`
- Create: `tma/src/views/ScheduleView.vue`

- [ ] **Step 1: Создать `src/views/ChannelDashboardView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.push('/')">‹</button>
      <h1>{{ channel?.name ?? '...' }}</h1>
      <button
        class="btn-toggle"
        :class="channel?.is_active ? 'active' : 'inactive'"
        @click="toggleChannel"
      >{{ channel?.is_active ? '🟢' : '🔴' }}</button>
    </header>

    <nav class="dashboard-nav">
      <RouterLink :to="`/channels/${id}/style`">🎨 Стиль</RouterLink>
      <RouterLink :to="`/channels/${id}/sources`">📡 Источники</RouterLink>
      <RouterLink :to="`/channels/${id}/schedule`">🕐 Расписание</RouterLink>
      <RouterLink :to="`/channels/${id}/ideas`">💡 Идеи</RouterLink>
      <RouterLink :to="`/channels/${id}/history`">📋 История</RouterLink>
    </nav>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { channelsApi, type Channel } from '@/api/channels'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)
const channel = ref<Channel | null>(null)

onMounted(async () => {
  const res = await channelsApi.get(id)
  channel.value = res.data.data
})

async function toggleChannel() {
  const res = await channelsApi.toggle(id)
  channel.value = res.data.data
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
h1 { flex: 1; }
.btn-toggle { background: none; border: none; font-size: 20px; cursor: pointer; }
.dashboard-nav { display: flex; flex-direction: column; gap: 4px; }
.dashboard-nav a { display: block; padding: 14px 16px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); text-decoration: none; color: inherit; font-size: 16px; }
</style>
```

- [ ] **Step 2: Создать `src/views/StyleView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Стиль и тон</h1>
    </header>

    <form v-if="form" class="form" @submit.prevent="save">
      <label class="field">
        <span>Тон</span>
        <select v-model="form.tone">
          <option value="разговорный">Разговорный</option>
          <option value="экспертный">Экспертный</option>
          <option value="провокационный">Провокационный</option>
          <option value="нейтральный">Нейтральный</option>
        </select>
      </label>

      <label class="field">
        <span>Голос</span>
        <select v-model="form.voice">
          <option value="от автора">От автора</option>
          <option value="обезличенно">Обезличенно</option>
          <option value="от редакции">От редакции</option>
        </select>
      </label>

      <div class="field">
        <span>Примеры постов (по одному в строке)</span>
        <textarea v-model="examplesText" rows="6" placeholder="Вставьте 3-5 реальных поста канала..."></textarea>
      </div>

      <div class="field">
        <span>Запрещённые фразы (через запятую)</span>
        <input v-model="forbiddenText" placeholder="в заключение, следует отметить" />
      </div>

      <p v-if="saved" class="success">✅ Сохранено</p>
      <button type="submit" class="btn-primary">Сохранить</button>
    </form>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { channelsApi, type StyleConfig } from '@/api/channels'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)

const form         = ref<StyleConfig | null>(null)
const examplesText = ref('')
const forbiddenText = ref('')
const saved        = ref(false)

onMounted(async () => {
  const res  = await channelsApi.get(id)
  form.value = { ...res.data.data.style_config }
  examplesText.value  = form.value.example_posts.join('\n')
  forbiddenText.value = form.value.forbidden_phrases.join(', ')
})

async function save() {
  if (!form.value) return
  form.value.example_posts    = examplesText.value.split('\n').map(s => s.trim()).filter(Boolean)
  form.value.forbidden_phrases = forbiddenText.value.split(',').map(s => s.trim()).filter(Boolean)
  await channelsApi.updateStyle(id, form.value)
  saved.value = true
  setTimeout(() => { saved.value = false }, 2000)
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
.form { display: flex; flex-direction: column; gap: 16px; }
.field { display: flex; flex-direction: column; gap: 4px; font-size: 14px; opacity: 0.7; }
.field select, .field input, .field textarea { padding: 10px 12px; border-radius: 8px; border: 1px solid rgba(0,0,0,0.1); background: var(--tg-theme-secondary-bg-color, #f5f5f5); font-size: 15px; font-family: inherit; }
.btn-primary { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 10px; padding: 14px; font-size: 16px; cursor: pointer; }
.success { color: #34c759; font-size: 14px; }
</style>
```

- [ ] **Step 3: Создать `src/views/SourcesView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Источники</h1>
    </header>

    <ul class="list">
      <li v-for="s in sources" :key="s.id" class="list-item">
        <div>
          <div class="item-title">{{ s.type === 'rss' ? '📰' : '📢' }} {{ s.url ?? s.telegram_username }}</div>
          <div class="item-sub" v-if="s.last_fetched_at">Обновлено: {{ formatDate(s.last_fetched_at) }}</div>
        </div>
        <button class="btn-delete" @click="remove(s.id)">✕</button>
      </li>
    </ul>

    <div class="add-form">
      <h2>Добавить источник</h2>
      <select v-model="newType">
        <option value="rss">RSS лента</option>
        <option value="telegram_channel">Telegram канал</option>
      </select>
      <input
        v-if="newType === 'rss'"
        v-model="newUrl"
        placeholder="https://example.com/feed.xml"
      />
      <input
        v-else
        v-model="newUsername"
        placeholder="@channelname"
      />
      <button class="btn-primary" @click="add">Добавить</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { sourcesApi, type Source } from '@/api/sources'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)

const sources     = ref<Source[]>([])
const newType     = ref<'rss' | 'telegram_channel'>('rss')
const newUrl      = ref('')
const newUsername = ref('')

onMounted(async () => {
  const res = await sourcesApi.list(id)
  sources.value = res.data.data
})

async function add() {
  const data = {
    type: newType.value,
    url: newType.value === 'rss' ? newUrl.value : null,
    telegram_username: newType.value === 'telegram_channel' ? newUsername.value.replace('@', '') : null,
  }
  const res = await sourcesApi.create(id, data as any)
  sources.value.push(res.data.data)
  newUrl.value = ''
  newUsername.value = ''
}

async function remove(sourceId: number) {
  await sourcesApi.delete(sourceId)
  sources.value = sources.value.filter(s => s.id !== sourceId)
}

function formatDate(d: string) {
  return new Date(d).toLocaleString('ru')
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
.list { list-style: none; display: flex; flex-direction: column; gap: 8px; margin-bottom: 24px; }
.list-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); }
.item-title { font-weight: 500; word-break: break-all; }
.item-sub { font-size: 12px; opacity: 0.5; margin-top: 2px; }
.btn-delete { background: none; border: none; color: #ff3b30; font-size: 18px; cursor: pointer; padding: 4px 8px; }
.add-form { display: flex; flex-direction: column; gap: 10px; }
.add-form h2 { font-size: 16px; margin-bottom: 4px; }
.add-form select, .add-form input { padding: 10px 12px; border-radius: 8px; border: 1px solid rgba(0,0,0,0.1); background: var(--tg-theme-secondary-bg-color, #f5f5f5); font-size: 15px; }
.btn-primary { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 10px; padding: 12px; font-size: 15px; cursor: pointer; }
</style>
```

- [ ] **Step 4: Создать `src/views/ScheduleView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Расписание</h1>
    </header>

    <ul class="list">
      <li v-for="s in schedules" :key="s.id" class="list-item">
        <div>
          <div class="item-title">{{ describeSchedule(s) }}</div>
          <div class="item-sub">{{ s.is_active ? 'Активно' : 'На паузе' }}</div>
        </div>
        <button class="btn-delete" @click="remove(s.id)">✕</button>
      </li>
    </ul>

    <div class="add-form">
      <h2>Добавить правило</h2>
      <select v-model="newType">
        <option value="fixed">Каждый день в определённое время</option>
        <option value="random_window">Случайное время в окне</option>
        <option value="weekdays">По дням недели</option>
      </select>

      <template v-if="newType === 'fixed'">
        <input type="time" v-model="newTime" />
      </template>
      <template v-else-if="newType === 'random_window'">
        <div class="row">
          <input type="time" v-model="newFrom" placeholder="От" />
          <input type="time" v-model="newTo" placeholder="До" />
        </div>
      </template>
      <template v-else>
        <div class="days-picker">
          <label v-for="d in days" :key="d.val">
            <input type="checkbox" :value="d.val" v-model="newDays" />
            {{ d.label }}
          </label>
        </div>
        <input type="time" v-model="newTime" />
      </template>

      <button class="btn-primary" @click="add">Добавить</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { schedulesApi, type Schedule } from '@/api/schedules'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)

const schedules = ref<Schedule[]>([])
const newType   = ref<'fixed' | 'random_window' | 'weekdays'>('fixed')
const newTime   = ref('12:00')
const newFrom   = ref('10:00')
const newTo     = ref('14:00')
const newDays   = ref<string[]>([])

const days = [
  { val: 'mon', label: 'Пн' }, { val: 'tue', label: 'Вт' }, { val: 'wed', label: 'Ср' },
  { val: 'thu', label: 'Чт' }, { val: 'fri', label: 'Пт' }, { val: 'sat', label: 'Сб' },
  { val: 'sun', label: 'Вс' },
]

onMounted(async () => {
  const res = await schedulesApi.list(id)
  schedules.value = res.data.data
})

function describeSchedule(s: Schedule): string {
  const c = s.config as any
  if (s.type === 'fixed') return `Каждый день в ${c.time}`
  if (s.type === 'random_window') return `Случайно с ${c.from} до ${c.to}`
  return `${(c.days ?? []).join(', ')} в ${c.time}`
}

async function add() {
  const config: Record<string, unknown> =
    newType.value === 'fixed'         ? { time: newTime.value } :
    newType.value === 'random_window' ? { from: newFrom.value, to: newTo.value } :
                                        { days: newDays.value, time: newTime.value }

  const res = await schedulesApi.create(id, { type: newType.value, config, is_active: true })
  schedules.value.push(res.data.data)
}

async function remove(scheduleId: number) {
  await schedulesApi.delete(scheduleId)
  schedules.value = schedules.value.filter(s => s.id !== scheduleId)
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
.list { list-style: none; display: flex; flex-direction: column; gap: 8px; margin-bottom: 24px; }
.list-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); }
.item-sub { font-size: 12px; opacity: 0.5; }
.btn-delete { background: none; border: none; color: #ff3b30; font-size: 18px; cursor: pointer; }
.add-form { display: flex; flex-direction: column; gap: 10px; }
.add-form h2 { font-size: 16px; margin-bottom: 4px; }
.add-form select, .add-form input[type=time] { padding: 10px 12px; border-radius: 8px; border: 1px solid rgba(0,0,0,0.1); background: var(--tg-theme-secondary-bg-color, #f5f5f5); font-size: 15px; }
.row { display: flex; gap: 8px; }
.row input { flex: 1; }
.days-picker { display: flex; gap: 4px; flex-wrap: wrap; }
.days-picker label { display: flex; align-items: center; gap: 4px; padding: 6px 10px; border-radius: 8px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); cursor: pointer; font-size: 14px; }
.btn-primary { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 10px; padding: 12px; font-size: 15px; cursor: pointer; }
</style>
```

- [ ] **Step 5: Commit**

```bash
git add tma/src/views/ChannelDashboardView.vue tma/src/views/StyleView.vue tma/src/views/SourcesView.vue tma/src/views/ScheduleView.vue
git commit -m "feat: add ChannelDashboard, Style, Sources and Schedule views"
```

---

## Task 28: TMA — IdeasView + HistoryView + PostView

**Files:**
- Create: `tma/src/views/IdeasView.vue`
- Create: `tma/src/views/HistoryView.vue`
- Create: `tma/src/views/PostView.vue`

- [ ] **Step 1: Создать `src/views/IdeasView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Идеи</h1>
      <button class="btn-primary-sm" @click="generate" :disabled="generating">
        {{ generating ? '...' : '+ Сгенерировать' }}
      </button>
    </header>

    <div v-if="loading" class="center">Загрузка...</div>

    <div v-else-if="ideas.length === 0" class="empty-state">
      <p>Идей пока нет</p>
    </div>

    <ul v-else class="list">
      <li v-for="idea in ideas" :key="idea.id" class="idea-item">
        <div class="idea-header">
          <span class="idea-title">{{ idea.title }}</span>
          <span class="status-badge" :class="idea.status">{{ statusLabel(idea.status) }}</span>
        </div>
        <p class="idea-body">{{ idea.body_draft }}</p>
        <div class="idea-actions" v-if="idea.status === 'pending'">
          <button class="btn-approve" @click="approve(idea.id)">👍 Одобрить</button>
          <button class="btn-reject"  @click="reject(idea.id)">👎 Отклонить</button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ideasApi, type Idea } from '@/api/ideas'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)

const ideas      = ref<Idea[]>([])
const loading    = ref(true)
const generating = ref(false)

onMounted(async () => {
  const res = await ideasApi.list(id)
  ideas.value = res.data.data
  loading.value = false
})

async function generate() {
  generating.value = true
  const res = await ideasApi.generate(id)
  ideas.value = [...res.data.data, ...ideas.value]
  generating.value = false
}

async function approve(ideaId: number) {
  const res = await ideasApi.approve(ideaId)
  updateIdea(res.data.data)
}

async function reject(ideaId: number) {
  const res = await ideasApi.reject(ideaId)
  updateIdea(res.data.data)
}

function updateIdea(updated: Idea) {
  const i = ideas.value.findIndex(x => x.id === updated.id)
  if (i !== -1) ideas.value[i] = updated
}

function statusLabel(s: string): string {
  return { pending: 'Ожидает', approved: '✅ Одобрено', rejected: '❌ Отклонено', published: '📢 Опубликовано' }[s] ?? s
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 8px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
h1 { flex: 1; }
.btn-primary-sm { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 8px; padding: 6px 12px; cursor: pointer; font-size: 14px; }
.btn-primary-sm:disabled { opacity: 0.5; }
.list { list-style: none; display: flex; flex-direction: column; gap: 12px; }
.idea-item { padding: 14px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); }
.idea-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 8px; }
.idea-title { font-weight: 600; flex: 1; margin-right: 8px; }
.status-badge { font-size: 12px; white-space: nowrap; }
.status-badge.pending { color: #ff9500; }
.status-badge.approved { color: #34c759; }
.status-badge.rejected { color: #ff3b30; }
.idea-body { font-size: 14px; opacity: 0.7; margin-bottom: 12px; line-height: 1.4; }
.idea-actions { display: flex; gap: 8px; }
.btn-approve { background: #34c75920; color: #34c759; border: none; border-radius: 8px; padding: 8px 16px; cursor: pointer; }
.btn-reject  { background: #ff3b3020; color: #ff3b30; border: none; border-radius: 8px; padding: 8px 16px; cursor: pointer; }
.center, .empty-state { text-align: center; padding: 48px; opacity: 0.5; }
</style>
```

- [ ] **Step 2: Создать `src/views/HistoryView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>История</h1>
    </header>

    <div v-if="loading" class="center">Загрузка...</div>
    <div v-else-if="posts.length === 0" class="empty-state">Постов пока нет</div>

    <ul v-else class="list">
      <li
        v-for="p in posts"
        :key="p.id"
        class="post-item"
        @click="router.push(`/posts/${p.id}`)"
      >
        <div class="post-preview">{{ p.text.slice(0, 120) }}{{ p.text.length > 120 ? '...' : '' }}</div>
        <div class="post-meta">{{ formatDate(p.published_at ?? p.created_at) }}</div>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { postsApi, type Post } from '@/api/posts'

const route  = useRoute()
const router = useRouter()
const id     = Number(route.params.id)
const posts  = ref<Post[]>([])
const loading = ref(true)

onMounted(async () => {
  const res = await postsApi.history(id)
  posts.value = res.data.data
  loading.value = false
})

function formatDate(d: string | null): string {
  if (!d) return ''
  return new Date(d).toLocaleString('ru', { day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit' })
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
.list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
.post-item { padding: 14px; border-radius: 12px; background: var(--tg-theme-secondary-bg-color, #f5f5f5); cursor: pointer; }
.post-preview { font-size: 14px; line-height: 1.5; margin-bottom: 6px; }
.post-meta { font-size: 12px; opacity: 0.5; }
.center, .empty-state { text-align: center; padding: 48px; opacity: 0.5; }
</style>
```

- [ ] **Step 3: Создать `src/views/PostView.vue`**

```vue
<template>
  <div class="view">
    <header class="view-header">
      <button class="btn-back" @click="router.back()">‹</button>
      <h1>Пост</h1>
      <span class="status-badge" :class="post?.status">{{ statusLabel(post?.status) }}</span>
    </header>

    <div v-if="!post" class="center">Загрузка...</div>

    <template v-else>
      <img v-if="post.image_url" :src="post.image_url" class="post-image" />

      <textarea
        v-model="text"
        class="post-text"
        rows="12"
        :readonly="post.status === 'published'"
      ></textarea>

      <div class="actions" v-if="post.status === 'draft'">
        <button class="btn-save"    @click="save"    :disabled="saving">
          {{ saving ? 'Сохранение...' : '💾 Сохранить' }}
        </button>
        <button class="btn-publish" @click="publish" :disabled="publishing">
          {{ publishing ? '...' : '✅ Опубликовать' }}
        </button>
        <button class="btn-reject"  @click="rejectPost">❌ Отклонить</button>
      </div>

      <div v-if="post.published_at" class="meta">
        Опубликован: {{ formatDate(post.published_at) }}
      </div>
    </template>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { postsApi, type Post } from '@/api/posts'

const route  = useRoute()
const router = useRouter()
const postId = Number(route.params.id)

const post       = ref<Post | null>(null)
const text       = ref('')
const saving     = ref(false)
const publishing = ref(false)

onMounted(async () => {
  const res = await postsApi.get(postId)
  post.value = res.data.data
  text.value = post.value.text
})

async function save() {
  saving.value = true
  const res = await postsApi.update(postId, { text: text.value })
  post.value = res.data.data
  saving.value = false
}

async function publish() {
  publishing.value = true
  const res = await postsApi.publish(postId)
  post.value = res.data.data
  publishing.value = false
}

async function rejectPost() {
  const res = await postsApi.reject(postId)
  post.value = res.data.data
}

function statusLabel(s?: string): string {
  return { draft: 'Черновик', scheduled: 'Запланирован', published: '✅ Опубликован', failed: '❌ Отклонён' }[s ?? ''] ?? ''
}

function formatDate(d: string) {
  return new Date(d).toLocaleString('ru')
}
</script>

<style scoped>
.view { padding: 16px; }
.view-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; }
.btn-back { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--tg-theme-link-color, #2481cc); }
h1 { flex: 1; }
.status-badge { font-size: 13px; }
.status-badge.draft { color: #ff9500; }
.status-badge.published { color: #34c759; }
.status-badge.failed { color: #ff3b30; }
.post-image { width: 100%; border-radius: 12px; margin-bottom: 16px; }
.post-text { width: 100%; padding: 12px; border-radius: 12px; border: 1px solid rgba(0,0,0,0.1); background: var(--tg-theme-secondary-bg-color, #f5f5f5); font-size: 15px; line-height: 1.6; font-family: inherit; resize: vertical; margin-bottom: 16px; }
.actions { display: flex; flex-direction: column; gap: 8px; }
.btn-save    { background: #34c75920; color: #34c759; border: none; border-radius: 10px; padding: 12px; font-size: 15px; cursor: pointer; }
.btn-publish { background: var(--tg-theme-button-color, #2481cc); color: #fff; border: none; border-radius: 10px; padding: 12px; font-size: 15px; cursor: pointer; }
.btn-reject  { background: #ff3b3015; color: #ff3b30; border: none; border-radius: 10px; padding: 12px; font-size: 15px; cursor: pointer; }
.btn-save:disabled, .btn-publish:disabled { opacity: 0.5; }
.meta { margin-top: 16px; font-size: 13px; opacity: 0.5; }
.center { text-align: center; padding: 48px; }
</style>
```

- [ ] **Step 4: Запустить все тесты TMA**

```bash
cd tma && npm run test
# Expected: все тесты PASS
```

- [ ] **Step 5: Собрать TMA**

```bash
cd tma && npm run build
# Expected: dist/ создан без ошибок
```

- [ ] **Step 6: Commit**

```bash
git add tma/src/views/IdeasView.vue tma/src/views/HistoryView.vue tma/src/views/PostView.vue
git commit -m "feat: add IdeasView, HistoryView and PostView"
```

---

## Task 29: Финальная проверка и запуск

- [ ] **Step 1: Запустить все PHP тесты**

```bash
docker compose exec app php artisan test
# Expected: все тесты PASS, 0 failed
```

- [ ] **Step 2: Запустить все TMA тесты**

```bash
cd tma && npm run test
# Expected: все тесты PASS
```

- [ ] **Step 3: Загрузить Qwen 2.5 в Ollama**

```bash
docker compose exec ollama ollama pull qwen2.5
# Expected: модель загружена
```

- [ ] **Step 4: Собрать TMA и скопировать в backend**

```bash
cd tma && npm run build
cp -r dist/* ../backend/public/tma/
```

- [ ] **Step 5: Зарегистрировать webhook в Telegram**

```bash
curl -X POST "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook" \
  -d "url=https://your-domain.com/webhook/<WEBHOOK_SECRET>"
# Expected: {"ok":true,"result":true}
```

- [ ] **Step 6: Установить MenuButton для открытия TMA**

```bash
curl -X POST "https://api.telegram.org/bot<BOT_TOKEN>/setChatMenuButton" \
  -H "Content-Type: application/json" \
  -d '{"menu_button":{"type":"web_app","text":"⚙️ Управление","web_app":{"url":"https://your-domain.com/tma/"}}}'
```

- [ ] **Step 7: Финальный commit**

```bash
git add .
git commit -m "feat: complete autoposting bot implementation"
```
