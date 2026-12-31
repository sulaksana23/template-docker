# Laravel Docker Template

English | [Bahasa Indonesia](README.id.md)

[![CI](https://github.com/sulaksana23/template-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/sulaksana23/template-docker/actions/workflows/ci.yml) ![Laravel 13](https://img.shields.io/badge/Laravel-13-ff2d20?logo=laravel&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-16a34a)

Start a Laravel project with FrankenPHP, PostgreSQL and Redis using one command. The first start downloads Laravel, installs the packages, builds the frontend and runs the migrations.

## What you get

- **FrankenPHP** as the application server, so no separate Nginx or PHP-FPM
- **PostgreSQL 15 and Redis** with memory limits suited to a small machine
- **React, Inertia.js, TypeScript and Tailwind CSS** through Laravel Breeze
- **Roles and permissions** with Spatie Permission, and an activity log with Spatie Activitylog
- **A dashboard layout** to build on
- **CI** that installs everything from scratch and checks that the app answers

## Quick start

You need Docker with Docker Compose.

```bash
git clone https://github.com/sulaksana23/template-docker.git my-app
cd my-app
cp .env.example .env
docker compose up -d --build
docker compose logs -f app
```

The first start takes a few minutes. When the log shows `Starting FrankenPHP`, open `http://localhost:8000`.

## Ports

Set these in `.env`. With `0`, Docker picks a free port, which `docker compose ps` shows.

| Setting | Default | Service |
| --- | --- | --- |
| `APP_PORT` | `8000` | Application |
| `VITE_PORT` | `0` | Vite |
| `FORWARD_DB_PORT` | `0` | PostgreSQL |
| `FORWARD_REDIS_PORT` | `0` | Redis |

## Before production

This template is for development. Change the default database password, set `APP_DEBUG=false`, and don't publish the database ports.

## Support

If it saves you time, you can [buy me a coffee on Trakteer](https://trakteer.id/bali_techsolution).

## License

[MIT](LICENSE)
