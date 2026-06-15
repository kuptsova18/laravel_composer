# Homework Laravel

Учебный проект на Laravel.

## Установка проекта

Проект создан на актуальной версии Laravel 13.14.0

Команда создания проекта:

```bash
composer create-project laravel/laravel homework-laravel
```

Переход в папку проекта:

```bash
cd homework-laravel
```

Запуск локального сервера:

```bash
php artisan serve
```

После запуска проект доступен по адресу:

```text
http://localhost:8000
```

## Настройка `.env.example`

В файле `.env.example` были изменены следующие параметры:

```env
APP_NAME="Homework Laravel"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000
```

`APP_NAME` — название проекта.

`APP_ENV=local` — локальное окружение разработки.

`APP_DEBUG=true` — включён режим отладки.

`APP_URL=http://localhost:8000` — адрес локального проекта.

## Composer-пакеты Laravel после установки

Основные зависимости проекта указаны в файле `composer.json`.

### Основные пакеты

```json
"require": {
    "php": "^8.3",
    "laravel/framework": "^13.8",
    "laravel/tinker": "^3.0"
}
```

### Пакеты для разработки

```json
"require-dev": {
    "fakerphp/faker": "^1.23",
    "laravel/pail": "^1.2.5",
    "laravel/pao": "^1.0.6",
    "laravel/pint": "^1.27",
    "mockery/mockery": "^1.6",
    "nunomaduro/collision": "^8.6",
    "phpunit/phpunit": "^12.5.12"
}
```

Описание пакетов:

* `laravel/framework` — основной фреймворк Laravel.
* `laravel/tinker` — консоль для интерактивной работы с приложением.
* `fakerphp/faker` — генерация тестовых данных.
* `laravel/pail` — просмотр логов приложения.
* `laravel/pao` — пакет Laravel для работы окружения разработки.
* `laravel/pint` — инструмент для форматирования PHP-кода.
* `mockery/mockery` — библиотека для создания mock-объектов в тестах.
* `nunomaduro/collision` — красивый вывод ошибок в консоли.
* `phpunit/phpunit` — фреймворк для тестирования PHP-кода.

Полный список установленных composer-пакетов можно посмотреть командой:

```bash
composer show
```

## Директория `config`

В директории `config` хранятся конфигурационные файлы Laravel-приложения.

Основные файлы:

* `app.php` — основные настройки приложения: имя, окружение, язык, timezone и другие параметры.
* `auth.php` — настройки авторизации и аутентификации.
* `cache.php` — настройки кеширования.
* `database.php` — настройки подключения к базе данных.
* `filesystems.php` — настройки файловой системы и дисков хранения.
* `logging.php` — настройки логирования.
* `mail.php` — настройки отправки почты.
* `queue.php` — настройки очередей.
* `services.php` — настройки сторонних сервисов.
* `session.php` — настройки пользовательских сессий.

## Где хранится бизнес-логика приложения

Основные классы приложения хранятся в директории:

```text
app/
```

В этой директории находятся основные классы проекта. Например:

* `app/Models` — модели приложения.
* `app/Http/Controllers` — контроллеры.
* `app/Providers` — сервис-провайдеры.
* `app/Rules` — пользовательские правила валидации, если они будут созданы.
* `app/Jobs` — задачи очередей, если они будут созданы.

Таким образом, основные файлы с бизнес-логикой Laravel-приложения обычно размещаются в директории `app`.
