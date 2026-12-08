# laravel11-2025

Laravel 11 study project: REST API, authentication and tests.

## What it is

A study project built with Laravel 11 to practice back-end development with user management. It has a `UserController` with routes to list users (including soft-deleted ones), show a user, soft-delete a user and restore a soft-deleted user:

| Route | Action |
| --- | --- |
| `GET /admin/usuarios` | List all users |
| `GET /admin/usuarios/{user}` | Show a user |
| `DELETE /admin/usuarios/{user}` | Soft-delete a user |
| `PATCH /admin/usuarios/{user}/restaurar` | Restore a soft-deleted user |

## Stack

- PHP 8.4, Laravel 11
- MySQL 8.0, Redis
- Laravel Sail (Docker), Meilisearch, Mailpit
- PHPUnit (tests)

## How to run

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Or with Laravel Sail (Docker):

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate
```

## Tests

```bash
php artisan test
```
