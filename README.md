# TRIMMERY

TRIMMERY — сервис сокращения ссылок и генерации QR-кодов (https://tr1mmery.ru/).

Учебный full-stack проект по кейсу Т1: "Сервис для сокращения URL-адресов и генерации QR-кодов".

## Краткое описание

Проект позволяет:

- сокращать длинные URL;
- создавать кастомные alias;
- выполнять редирект по короткой ссылке;
- регистрироваться и входить в личный кабинет;
- просматривать свои ссылки;
- видеть базовую статистику переходов;
- получать QR-коды;
- редактировать и удалять ссылки.

## Стек

Frontend:

- React;
- Vite;
- CSS;
- библиотека `qrcode` для анонимных ссылок.

Backend:

- Go;
- Gin;
- PostgreSQL;
- Goose migrations;
- JWT auth;
- Docker Compose.

## Структура проекта

```text
trimmery/
  trimmery/       # frontend на React + Vite
  url-shortener/  # backend на Go + Gin + PostgreSQL
```

Frontend общается с backend по REST API. PostgreSQL поднимается через Docker Compose. Миграции backend выполняются через goose.

## Что реализовано

### Публичные endpoint'ы

- `GET /health` — проверка работоспособности backend;
- `POST /shorten` — создание короткой ссылки, поддерживает обычную генерацию кода и кастомный alias;
- `GET /:code` — редирект по короткому коду на исходный URL;
- `GET /:code` для несуществующей ссылки — HTML-страница "Ссылка не найдена" в стиле сайта.

### Авторизация

- `POST /auth/register` — регистрация пользователя;
- `POST /auth/login` — вход пользователя;
- JWT-авторизация для защищённых endpoint'ов.

### Защищённые endpoint'ы личного кабинета

- `GET /api/links` — список активных ссылок пользователя;
- `GET /api/links/:code/stats` — статистика конкретной ссылки: количество переходов, дата визита, IP и User-Agent;
- `GET /api/links/:code/qr` — генерация QR-кода на backend для ссылки пользователя;
- `PATCH /api/links/:code` — редактирование исходного URL и alias;
- `DELETE /api/links/:code` — мягкое удаление ссылки.

### Frontend

- главная страница с формой сокращения ссылки;
- личный кабинет пользователя;
- просмотр, редактирование и удаление ссылок;
- просмотр статистики переходов;
- frontend fallback QR для анонимных ссылок;
- адаптивный интерфейс.

## Как запустить локально

### Backend

```bash
cd url-shortener
docker compose up -d postgres
set -a && source .env.goose && set +a
go run github.com/pressly/goose/v3/cmd/goose@latest up
set -a && source .env && set +a && go run ./cmd
```

Команды `set -a` и `source` рассчитаны на Git Bash, Linux или macOS. На Windows удобнее запускать их через Git Bash.

### Frontend

```bash
cd trimmery
npm install
npm run dev -- --host 127.0.0.1 --port 3000
```

Локальные URL:

- frontend: <http://127.0.0.1:3000>
- backend: <http://localhost:8080>

## Env-файлы

Реальные `.env` файлы не должны коммититься в git.

Примеры env-файлов:

- `url-shortener/.env.example`
- `url-shortener/.env.goose.example`
- `trimmery/.env.example`

Важные переменные backend:

- `HTTP_ADDR` — адрес запуска HTTP-сервера;
- `BASE_URL` — базовый URL backend для генерации коротких ссылок;
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSLMODE` — подключение backend к PostgreSQL;
- `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` — параметры PostgreSQL для Docker Compose;
- `JWT_SECRET` — секрет для подписи JWT;
- `JWT_ACCESS_TTL` — время жизни access token.

Важные переменные goose:

- `GOOSE_DRIVER` — драйвер миграций;
- `GOOSE_DBSTRING` — DSN подключения к PostgreSQL;
- `GOOSE_MIGRATION_DIR` — папка с миграциями;
- `GOOSE_TABLE` — таблица goose.

Важные переменные frontend:

```env
VITE_API_BASE_URL=http://localhost:8080
```

## Проверка backend

```bash
cd url-shortener
go test ./...
go build ./...
bash run-api-e2e.sh
```

## Проверка frontend

```bash
cd trimmery
npm run build
```

## Сценарий демонстрации

1. Открыть главную страницу.
2. Сократить ссылку без входа.
3. Перейти по short URL.
4. Зарегистрироваться или войти.
5. Создать ссылку с alias.
6. Открыть кабинет.
7. Проверить статистику.
8. Открыть QR-код.
9. Отредактировать ссылку.
10. Удалить ссылку.

## Как запустить на хосте

### URL на хосте

Перед сборкой и деплоем укажите публичный адрес сайта, а не `localhost`.

В `url-shortener/.env`:

```env
BASE_URL=https://tr1mmery.ru
```

В `trimmery/.env` (до `npm run build`):

```env
VITE_API_BASE_URL=https://tr1mmery.ru
```

В `nginx.conf` поле `server_name` должно совпадать с доменом (`tr1mmery.ru www.tr1mmery.ru`).

### Backend

```bash
cd url-shortener
docker compose up -d postgres
set -a && source .env.goose && set +a
go run github.com/pressly/goose/v3/cmd/goose@latest up
set -a && source .env && set +a && go build -o bin/server ./cmd/main.go
```

### Frontend

```bash
cd trimmery
npm install
npm run build
```

### Nginx и systemd

Шаблоны конфигов: `nginx.conf`, `url-shortener.service`.

```bash
nano /etc/nginx/sites-available/url-shortener
nano /etc/systemd/system/url-shortener.service
nginx -t && systemctl reload nginx
systemctl restart url-shortener
```

### SSL-сертификат (Certbot)

Перед выпуском сертификата домен должен указывать на сервер (A-запись), а nginx — быть запущен с конфигом для `tr1mmery.ru`.

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d tr1mmery.ru -d www.tr1mmery.ru
nginx -t && systemctl reload nginx
```