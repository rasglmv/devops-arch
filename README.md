# devops-arch – архитектура: Сервис заметок (Notes Service)

Тема: сервис заметок (notes)
Компоненты: nginx gateway, API x2 (образ rasglmv/devops-kt4-api:1.0), PostgreSQL 16, Redis 7

## Запуск
cp .env.example .env  # и заполнить значения
docker compose up -d --scale api=2
docker compose ps

## Проверка
curl -i http://localhost:8080/health
curl http://localhost:8080/api/notes
bash check-arch.sh

Схемы C4 — в architecture.md, картинки — в diagrams/.
