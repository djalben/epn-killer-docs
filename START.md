# Старт проекта EPN Killer

## Три репозитория

1. **epn-killer-mvp** — бэкенд (Go). В корне: `go.mod`, `go.sum`, `Makefile`, `README.md`. Внутри: `cmd/main.go`, `internal/` (вся логика).
2. **epn-killer-web** — фронтенд (React).
3. **epn-killer-docs** — документация, ТЗ, отчёты, мануалы.

## Локальный запуск (полный стек)

1. Клонировать все три репозитория (или один монорепо с тремя папками).
2. **Бэкенд:** задать `DATABASE_URL`, выполнить `go build ./cmd` в epn-killer-mvp, запустить бинарник.
3. **БД:** применить схему из `epn-killer-mvp/schema.sql` (PostgreSQL).
4. **Фронтенд:** в epn-killer-web выполнить `npm install`, `npm run dev` (или использовать Docker).
5. Открыть фронт (обычно http://localhost:5173 или порт из конфига), бэкенд — http://localhost:8080.

## Docker (основная папка проекта)

В основной рабочей папке проекта (например `C:\Users\aalab\epn-killer-project`) обычно есть `docker-compose.yml`, объединяющий backend, frontend и Postgres. Запуск: `docker compose up -d`.

Подробности — в README основного проекта и в epn-killer-mvp / epn-killer-web.
