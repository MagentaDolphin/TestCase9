# DevOps TestCase (№9)

> **Что это?**  
> Минимальный стек «backend + reverse‑proxy», полностью развертываемый через Docker Compose.  
> Backend – простой Python HTTP‑сервер, отдающий Hello-строку.  
> Nginx выступает в роли обратного прокси и слушает порт 80.

---

## 📦 Структура проекта

```
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

---

## 🚀 Как запустить

> **Требования** – Docker ≥ 20.10 и Docker Compose (плагин) или `docker compose` CLI.

```bash
# 1️⃣ Перейти в корень проекта
cd ~/devops-test   # путь к репозиторию

# 2️⃣ Собрать образы и поднять сервисы
docker compose up --build -d

# 3️⃣ Проверяем работоспособность
curl http://localhost
# → Hello from Effective Mobile!
```

### Остановить и удалить контейнеры

```bash
docker compose down          # убирает все сервисы, но оставляет образы
docker system prune -a       # при желании удалить лишние образы/тома
```

---

## 🛠️ Архитектура (ASCII‑схема)

```
+---------------------+      proxy_pass        +-------------------+
|   Client (host)     | <------------------>  |     Nginx          |
+---------------------+                       +-------------------+
                                               | 80 → localhost
                                               |
                                               v
                                            +--------------+
                                            |   Backend    |
                                            | (Python app) |
                                            +--------------+
```

* **Nginx** принимает запросы на порт 80, проксирует их к `backend:8080`.  
* Сервисы находятся в одной Docker‑сети (`appnet`), поэтому имя сервиса (`backend`) разрешается DNS‑внутри контейнеров.  

---

## 🔧 Конфигурация

### backend/Dockerfile

```dockerfile
FROM python:3.11-slim AS base
WORKDIR /app

COPY app.py .

# curl нужен для healthcheck, обычный пользователь (не root)
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 10001 appuser && \
    chown -R appuser:appuser /app
USER appuser

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
    CMD curl -f http://localhost:8080/ || exit 1

CMD ["python", "-u", "app.py"]
```

### nginx/nginx.conf

```nginx
upstream backend {
    server backend:8080;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_http_version 1.1;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### docker-compose.yml

```yaml
services:
  backend:
    build: ./backend
    container_name: backend
    expose:
      - "8080"
    healthcheck:
      test: "curl -f http://localhost:8080/ || exit 1"
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:1.25-alpine
    container_name: nginx
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    ports:
      - "80:80"
    depends_on:
      backend:
        condition: service_healthy
    networks:
      - appnet

networks:
  appnet:
```

---

## 🛡️ Безопасность и лучшие практики

| Практика | Что делает |
|----------|------------|
| `USER appuser` (backend) | Запуск без root, снижает риск привилегий. |
| Healthcheck | Указывает Docker‑у, что сервис «здоров» только после ответа `curl`. |
| `EXPOSE 8080` | Документирует порт внутри контейнера. |
| `--no-install-recommends` | Минимизирует размер образа. |
| Отключение лишних портов | Трафик наружу доступен только через Nginx (порт 80). |

---

## 📚 Как проверить результат

```bash
curl http://localhost
# → Hello from Effective Mobile!
```

Если вы видите эту строку, значит всё работает как задумано.

---
