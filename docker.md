# Docker — шпаргалка

## Образы (images)
```bash
docker images                           # список локальных образов
docker images -a                        # включая промежуточные
docker pull <образ>                     # скачать с registry
docker pull <образ>:<тег>               # конкретная версия
docker rmi <образ>                      # удалить
docker rmi $(docker images -q)          # удалить все
docker image prune                      # удалить "висячие" (dangling)
docker image prune -a                   # удалить все неиспользуемые
docker search <имя>                     # поиск в Docker Hub
docker history <образ>                  # история слоёв
docker inspect <образ>                  # подробности (JSON)
docker tag <образ> <новый_тег>          # тегировать
```

## Контейнеры
```bash
docker ps                               # запущенные
docker ps -a                            # все, включая остановленные
docker ps -q                            # только ID
docker run <образ>                      # запустить
docker run -d <образ>                   # в фоне (detached)
docker run -it <образ> bash             # интерактивно с TTY
docker run --rm <образ>                 # удалить после остановки
docker run --name <имя> <образ>         # с именем
docker run -p 8080:80 <образ>           # проброс портов (host:container)
docker run -v $(pwd):/app <образ>       # монтирование volume
docker run -e VAR=value <образ>         # переменная окружения
docker run --env-file .env <образ>      # переменные из файла
docker run --network <сеть> <образ>
docker run --restart unless-stopped <образ>
```

## Управление жизненным циклом
```bash
docker start <контейнер>
docker stop <контейнер>                 # мягкая остановка (SIGTERM)
docker kill <контейнер>                 # принудительно (SIGKILL)
docker restart <контейнер>
docker pause / unpause <контейнер>
docker rm <контейнер>
docker rm -f <контейнер>                # принудительно (даже запущенный)
docker rm $(docker ps -aq)              # удалить все остановленные
docker container prune                  # то же, безопаснее
```

## Взаимодействие с контейнером
```bash
docker exec -it <контейнер> bash        # войти в работающий
docker exec <контейнер> <команда>       # выполнить команду
docker logs <контейнер>                 # логи
docker logs -f <контейнер>              # следить (tail -f)
docker logs --tail 100 <контейнер>
docker logs --since 10m <контейнер>
docker attach <контейнер>               # подключиться к stdin/stdout
docker cp <контейнер>:/path ./local     # скопировать из контейнера
docker cp ./local <контейнер>:/path     # скопировать в контейнер
docker top <контейнер>                  # процессы внутри
docker stats                            # статистика CPU/RAM в реальном времени
docker inspect <контейнер>              # подробности (JSON)
docker diff <контейнер>                 # изменения в FS
```

## Сборка образов (Dockerfile)
```bash
docker build .                          # из текущей папки (Dockerfile)
docker build -t myapp:1.0 .             # с тегом
docker build -f Dockerfile.prod .       # другой файл
docker build --no-cache .               # без кэша
docker build --build-arg VAR=value .    # передать ARG
docker build --target stage .           # до конкретного stage (multi-stage)
```

### Базовый Dockerfile
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
ENV PYTHONUNBUFFERED=1
CMD ["python", "main.py"]
```

### Основные инструкции
```dockerfile
FROM <образ>                            # базовый образ
WORKDIR /app                            # рабочая директория
COPY src dst                            # скопировать файлы
ADD src dst                             # как COPY + распаковка/URL
RUN <команда>                           # выполнить при сборке (создаёт слой)
ENV KEY=value                           # переменная окружения
ARG KEY=default                         # аргумент сборки
EXPOSE 8000                             # документирует порт
VOLUME /data                            # точка монтирования
USER appuser                            # сменить пользователя
CMD ["python", "app.py"]                # команда по умолчанию
ENTRYPOINT ["./entrypoint.sh"]          # неизменяемая точка входа
HEALTHCHECK CMD curl -f localhost:8000
```

### Multi-stage build
```dockerfile
FROM node:20 AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

## Volumes (хранилища)
```bash
docker volume create <имя>
docker volume ls
docker volume inspect <имя>
docker volume rm <имя>
docker volume prune                     # удалить неиспользуемые

# Использование
docker run -v myvolume:/data <образ>            # именованный volume
docker run -v $(pwd):/app <образ>               # bind mount
docker run -v $(pwd):/app:ro <образ>            # read-only
docker run --mount type=bind,src=$(pwd),dst=/app <образ>
```

## Сети
```bash
docker network ls
docker network create <имя>
docker network create --driver bridge <имя>
docker network inspect <имя>
docker network rm <имя>
docker network prune
docker network connect <сеть> <контейнер>
docker network disconnect <сеть> <контейнер>
```

## Registry (Docker Hub и др.)
```bash
docker login                            # ввести логин/пароль
docker login <registry>                 # для приватного registry
docker logout
docker push <user>/<образ>:<тег>
docker pull <user>/<образ>:<тег>
docker tag myapp <user>/myapp:1.0       # перед push нужно тегировать
```

## Docker Compose
```bash
docker compose up                       # запустить (по docker-compose.yml)
docker compose up -d                    # в фоне
docker compose up --build               # пересобрать образы
docker compose down                     # остановить и удалить
docker compose down -v                  # включая volumes
docker compose ps                       # статус сервисов
docker compose logs -f <сервис>
docker compose exec <сервис> bash
docker compose run <сервис> <команда>   # одноразовый запуск
docker compose restart <сервис>
docker compose pull                     # обновить образы
docker compose config                   # проверить и показать итоговый конфиг
```

### Базовый docker-compose.yml
```yaml
services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgres://db:5432/app
    volumes:
      - ./src:/app/src
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

## Очистка системы
```bash
docker system df                        # сколько места занято
docker system prune                     # удалить неиспользуемое
docker system prune -a                  # включая неиспользуемые образы
docker system prune -a --volumes        # включая volumes (осторожно!)
docker container prune
docker image prune
docker volume prune
docker network prune
docker builder prune                    # кэш сборок
```

## Полезные шаблоны
```bash
# Войти в новый контейнер для отладки
docker run -it --rm <образ> bash

# Запустить временный postgres
docker run --rm -d -p 5432:5432 -e POSTGRES_PASSWORD=secret postgres:16

# Остановить все контейнеры
docker stop $(docker ps -q)

# Удалить всё (контейнеры, образы, volumes)
docker system prune -a --volumes

# Размер контейнеров
docker ps -s

# IP-адрес контейнера
docker inspect -f '{{.NetworkSettings.IPAddress}}' <контейнер>

# Выполнить от root, даже если USER задан
docker exec -u 0 -it <контейнер> bash
```

## .dockerignore
```
.git
node_modules
__pycache__
*.pyc
.env
.venv
*.log
.DS_Store
```

## Что использовать часто (если забываешь)
- `docker compose up -d` + `docker compose logs -f` — повседневный воркфлоу
- `docker exec -it <c> bash` — залезть внутрь работающего контейнера
- `docker run --rm -it <образ> bash` — попробовать образ, не оставив мусора
- `docker system prune -a` — когда диск забит
- Multi-stage build — меньше итоговый образ
- `.dockerignore` — ускоряет сборку и не тащит лишнее
- `--restart unless-stopped` — для прод-сервисов
- Именованные volumes для данных, bind mounts для разработки
