---
updated: 27.09.2025
created: 26.09.2025
---

# Docker Compose - оркестрация многоконтейнерных приложений

Docker Compose — это инструмент для определения и запуска многоконтейнерных Docker приложений. С помощью YAML-файла можно настроить все сервисы приложения, а затем одной командой создать и запустить все контейнеры.[^1][^2]

## Основные концепции

Docker Compose позволяет решить проблему управления сложными приложениями, состоящими из нескольких связанных контейнеров. Вместо запуска каждого контейнера отдельно с множеством параметров, все настройки описываются в файле `docker-compose.yml`.[^3][^8]

**Ключевые преимущества:**

- Декларативное описание инфраструктуры
- Управление зависимостями между сервисами
- Автоматическое создание сетей для взаимодействия контейнеров
- Простое масштабирование сервисов
- Изоляция окружений разработки


## Установка Docker Compose

### Установка как отдельного инструмента

**На Ubuntu/Debian:**

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

**Установка через pip:**

```bash
pip install docker-compose
```


### Установка как плагин Docker CLI

**Современный способ (рекомендуемый):**

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins/
sudo curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

**Проверка установки:**

```bash
docker-compose --version          # старая версия
docker compose version            # новая версия (плагин)
```

В современных дистрибутивах Docker Compose часто поставляется вместе с Docker Engine.[^5][^7]

## Структура файла docker-compose.yml

### Базовый шаблон

Основная структура конфигурационного файла выглядит следующим образом:

```yaml
version: '3.8'  # версия формата docker-compose

services:       # определение сервисов
  service_name:
    image: image_name
    container_name: container_name
    hostname: hostname
    restart: unless-stopped
    environment:
      - TZ=Europe/Moscow

volumes:        # определение томов
  volume_name:

networks:       # определение сетей
  network_name:
```


### Описание сервисов

**Основные параметры сервиса:**

```yaml
services:
  web:
    image: nginx:alpine              # использование готового образа
    # ИЛИ
    build: ./nginx                   # сборка из Dockerfile
    container_name: my-nginx
    hostname: webserver
    restart: unless-stopped
    
    ports:                           # проброс портов
      - "80:80"
      - "443:443"
    
    volumes:                         # монтирование томов
      - ./website:/var/www/html
      - nginx_config:/etc/nginx/conf.d
    
    environment:                     # переменные окружения
      - NGINX_HOST=localhost
      - NGINX_PORT=80
    
    depends_on:                      # зависимости
      - database
    
    networks:                        # подключение к сетям
      - frontend
      - backend
```


## Основные команды Docker Compose

### Управление жизненным циклом

**Запуск приложения:**

```bash
docker-compose up                  # запуск в интерактивном режиме
docker-compose up -d               # запуск в фоновом режиме (detached)
docker-compose up --build          # пересборка образов при запуске
docker-compose up --scale web=3    # запуск с масштабированием
```

**Остановка приложения:**

```bash
docker-compose down                # остановка и удаление контейнеров
docker-compose down -v             # с удалением томов
docker-compose stop                # остановка без удаления
docker-compose start               # запуск остановленных контейнеров
```

**Перезапуск:**

```bash
docker-compose restart             # перезапуск всех сервисов
docker-compose restart web         # перезапуск конкретного сервиса
```


### Управление отдельными сервисами

**Сборка:**

```bash
docker-compose build               # сборка всех сервисов
docker-compose build web           # сборка конкретного сервиса
docker-compose build --no-cache    # сборка без использования кэша
```

**Выполнение команд:**

```bash
docker-compose exec web bash       # подключение к запущенному контейнеру
docker-compose run web ls -la      # разовое выполнение команды
docker-compose run --rm app bash   # с автоудалением контейнера
```


### Мониторинг и диагностика

**Просмотр состояния:**

```bash
docker-compose ps                  # список запущенных контейнеров
docker-compose ps -a               # все контейнеры (включая остановленные)
docker-compose top                 # процессы в контейнерах
```

**Логирование:**

```bash
docker-compose logs                # логи всех сервисов
docker-compose logs web            # логи конкретного сервиса
docker-compose logs -f web         # следить за логами в реальном времени
docker-compose logs --tail=100 web # последние 100 строк логов
```


## Работа с сетями

### Автоматические сети

Docker Compose автоматически создает bridge-сеть для проекта, позволяя сервисам взаимодействовать по именам:

```yaml
services:
  web:
    image: nginx
    depends_on:
      - database
  
  database:
    image: mysql:8.0
```

В этом примере веб-сервер может обращаться к базе данных по имени `database`.[^8][^5]

### Пользовательские сети

```yaml
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge

services:
  web:
    networks:
      - frontend
      - backend
  
  database:
    networks:
      - backend
```


## Управление данными

### Типы томов

**Named volumes (именованные тома):**

```yaml
volumes:
  db_data:
  redis_data:

services:
  database:
    volumes:
      - db_data:/var/lib/mysql
```

**Bind mounts (привязка к хостовой системе):**

```yaml
services:
  web:
    volumes:
      - ./website:/var/www/html      # относительный путь
      - /host/logs:/var/log/nginx    # абсолютный путь
```

**Временные тома:**

```yaml
services:
  app:
    tmpfs:
      - /tmp
```


## Переменные окружения и конфигурация

### Использование переменных

**В docker-compose.yml:**

```yaml
services:
  database:
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
```

**Файл .env:**

```env
DB_ROOT_PASSWORD=secretrootpass
DB_NAME=myapp
DB_USER=appuser
DB_PASSWORD=userpass
COMPOSE_PROJECT_NAME=myproject
```


### Файлы переменных окружения

```yaml
services:
  web:
    env_file:
      - ./config/web.env
      - ./secrets.env
```


## Примеры практических конфигураций

### Веб-приложение с базой данных

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    container_name: webserver
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./website:/var/www/html
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - php
    networks:
      - frontend

  php:
    build: ./php
    container_name: php-fpm
    volumes:
      - ./website:/var/www/html
    depends_on:
      - database
    networks:
      - frontend
      - backend

  database:
    image: mysql:8.0
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: webapp
      MYSQL_USER: webuser
      MYSQL_PASSWORD: webpass
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - backend

  redis:
    image: redis:alpine
    container_name: redis-cache
    ports:
      - "6379:6379"
    networks:
      - backend

volumes:
  db_data:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```


### Мониторинг стек

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro

volumes:
  prometheus_data:
  grafana_data:
```


## Продвинутые возможности

### Здоровье сервисов (Health Checks)

```yaml
services:
  web:
    image: nginx
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    
  database:
    image: postgres
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    depends_on:
      database:
        condition: service_healthy
```


### Ограничения ресурсов

```yaml
services:
  web:
    image: nginx
    deploy:
      resources:
        limits:
          cpus: '1.5'
          memory: 512M
        reservations:
          cpus: '1.0'
          memory: 256M
```


### Профили для разных окружений

```yaml
services:
  web:
    image: nginx
    
  database:
    image: mysql
    
  debug:
    image: debug-tools
    profiles: ["debug"]
    
  test-db:
    image: mysql
    profiles: ["testing"]
```

**Использование профилей:**

```bash
docker-compose --profile debug up     # запуск с debug сервисами
docker-compose --profile testing up   # запуск тестового окружения
```


## Масштабирование и развертывание

### Горизонтальное масштабирование

```bash
docker-compose up --scale web=3 --scale worker=5
```


### Использование с Docker Swarm

```yaml
version: '3.8'

services:
  web:
    image: nginx
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
    ports:
      - "80:80"
```

**Развертывание в Swarm:**

```bash
docker stack deploy -c docker-compose.yml myapp
```


## Отладка и решение проблем

### Диагностические команды

```bash
docker-compose config                  # валидация и вывод конфигурации
docker-compose config --services      # список сервисов
docker-compose config --volumes       # список томов
docker-compose images                 # список образов проекта
docker-compose port web 80            # узнать проброшенный порт
```


### Типичные проблемы

**Проблемы с сетью:**

```bash
docker-compose down                    # полная остановка
docker network prune                  # очистка неиспользуемых сетей
docker-compose up                     # повторный запуск
```

**Проблемы с томами:**

```bash
docker-compose down -v                # остановка с удалением томов
docker volume prune                   # очистка неиспользуемых томов
```

**Просмотр логов для диагностики:**

```bash
docker-compose logs --timestamps web   # логи с временными метками
docker-compose events                  # события контейнеров
```

Docker Compose значительно упрощает разработку и развертывание многоконтейнерных приложений, предоставляя декларативный способ описания сложной инфраструктуры и мощные инструменты для управления жизненным циклом приложений.[^2][^4]
<span style="display:none">[^10][^6][^9]</span>

<div align="center">⁂</div>

[^1]: https://habr.com/ru/companies/ruvds/articles/450312/

[^2]: https://wiki.merionet.ru/articles/nastrojka-i-ispolzovanie-docker-compose

[^3]: https://1cloud.ru/blog/docker-compose

[^4]: https://www.dmosk.ru/miniinstruktions.php?mini=docker-compose-examples

[^5]: https://purpleschool.ru/knowledge-base/article/compose-config

[^6]: https://docs.astralinux.ru/latest/guide/virtual/docker/compose/

[^7]: https://jino.ru/spravka/articles/docker_compose.html

[^8]: https://slurm.io/blog/docker-compose-chto-eto

[^9]: https://www.youtube.com/watch?v=sXjkAEqFZEI

[^10]: https://ivan-shamaev.ru/docker-compose-tutorial-container-image-install/

