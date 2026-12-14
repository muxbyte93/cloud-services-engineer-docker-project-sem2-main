# Momo Store

[![Portfolio CI](https://github.com/muxbyte93/cloud-services-engineer-docker-project-sem2-main/actions/workflows/portfolio-ci.yml/badge.svg?branch=main)](https://github.com/muxbyte93/cloud-services-engineer-docker-project-sem2-main/actions/workflows/portfolio-ci.yml)

Containerized Go API, Vue frontend and Nginx routing for delivery coursework.

**Stack:** Go · Vue · Docker · Nginx

[Portfolio](https://github.com/muxbyte93/muxbyte93) · [CI checks](https://github.com/muxbyte93/cloud-services-engineer-docker-project-sem2-main/actions/workflows/portfolio-ci.yml)

## Architecture

~~~mermaid
flowchart LR
    Browser --> Nginx --> Frontend[Vue]
    Nginx --> Backend[Go API]
~~~

## Build and verification

The separate Portfolio CI workflow uses GitHub-hosted runners, read-only repository permissions and no deployment credentials.

Run these Go commands from backend/.

~~~sh
go build ./...
go test ./cmd/api/app -run "^TestFakeAppIntegrational$" -count=1 -timeout=60s
~~~

## Scope and known limitations

Automated checks cover the Go backend and its in-memory test. The older frontend Webpack build fails with modern Node/OpenSSL; no dependency or production deployment changes made.

## Original project notes

<details>
<summary>Detailed reference documentation (preserved)</summary>

# Momo Store Project – Docker Deployment

Этот проект представляет собой веб-приложение "Momo Store" с backend на Go и frontend на Vue.js.

## Структура проекта

- **backend/** – Go REST API сервер.
- **frontend/** – Vue.js одностраничное приложение (SPA).
- **docker-compose.yml** – оркестрация контейнеров (backend, frontend, proxy).
- **nginx.conf** – конфигурация Nginx для реверс-прокси.
- **.github/workflows/deploy.yaml** – CI/CD workflow для сборки, сканирования и деплоя Docker-образов.
- **README.md** – текущее описание и инструкции.

## Быстрый старт

Требования: Docker и Docker Compose установлены локально.

Запустить приложение:
```bash
docker compose --profile production build
docker compose --profile production up -d
```

</details>
