---
updated: 27.09.2025
created: 26.09.2025
---

# Docker - контейнеризация приложений

Docker — это платформа для создания, развертывания и управления контейнерами приложений, которая позволяет упаковать приложение и его зависимости в легковесную, переносимую среду исполнения.[^1][^2]

## Установка Docker

### Установка на Ubuntu/Debian

**Подготовка системы:**

```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

**Установка из официального репозитория:**

```bash
# Добавление GPG ключа Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Добавление репозитория Docker
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Обновление списка пакетов
sudo apt update

# Установка Docker
sudo apt install docker-ce docker-ce-cli containerd.io
```

**Быстрая установка из Ubuntu репозитория:**

```bash
sudo apt update
sudo apt install docker.io docker-buildx
```


### Установка на CentOS/RHEL

**CentOS 8/9, Rocky Linux:**

```bash
# Установка wget для загрузки репозитория
sudo dnf install wget

# Загрузка конфигурации репозитория
sudo wget -P /etc/yum.repos.d/ https://download.docker.com/linux/centos/docker-ce.repo

# Установка Docker
sudo dnf install docker-ce docker-ce-cli containerd.io
```

**CentOS 7:**

```bash
sudo yum install wget
sudo wget -P /etc/yum.repos.d/ https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io
```


### Запуск и настройка службы

**Включение и запуск Docker:**

```bash
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

**Добавление пользователя в группу docker:**

```bash
sudo usermod -aG docker $USER
newgrp docker  # или перелогиньтесь
```

После добавления в группу можно выполнять команды Docker без `sudo`.[^3][^4]

## Основные команды Docker

### Управление службой Docker

**Системные команды:**

```bash
docker version                    # версия Docker
docker info                       # информация о системе Docker
docker --help                     # справка по командам
```


### Работа с образами

**Поиск и загрузка образов:**

```bash
docker search ubuntu              # поиск образов в Docker Hub
docker pull ubuntu:22.04          # загрузка образа
docker pull nginx:latest          # загрузка последней версии
```

**Просмотр образов:**

```bash
docker images                     # список локальных образов  
docker images -a                  # показать все образы включая промежуточные
docker image ls                   # альтернативная команда
```

**Удаление образов:**

```bash
docker rmi nginx                  # удалить образ
docker rmi $(docker images -q)    # удалить все образы
docker image prune                # удалить неиспользуемые образы
```


### Управление контейнерами

**Запуск контейнеров:**

```bash
docker run ubuntu                 # запуск контейнера
docker run -it ubuntu bash        # интерактивный режим с bash
docker run -d nginx               # запуск в фоновом режиме (демон)
docker run -p 8080:80 nginx       # проброс порта 80 контейнера на 8080 хоста
docker run --name webserver nginx # назначение имени контейнера
```

**Просмотр контейнеров:**

```bash
docker ps                         # запущенные контейнеры
docker ps -a                      # все контейнеры (включая остановленные)
docker container ls               # альтернативная команда
```

**Управление запущенными контейнерами:**

```bash
docker exec -it webserver bash    # подключение к запущенному контейнеру
docker attach webserver           # подключение к главному процессу
docker logs webserver             # просмотр логов контейнера
docker logs -f webserver          # следить за логами в реальном времени
```

**Остановка и запуск контейнеров:**

```bash
docker stop webserver             # корректная остановка
docker kill webserver             # принудительная остановка
docker start webserver            # запуск остановленного контейнера
docker restart webserver          # перезапуск контейнера
```

**Удаление контейнеров:**

```bash
docker rm webserver               # удалить остановленный контейнер
docker rm -f webserver            # принудительно удалить запущенный контейнер
docker container prune            # удалить все остановленные контейнеры
```


## Создание собственных образов

### Dockerfile

Dockerfile — это текстовый файл с инструкциями для создания образа контейнера:

**Базовая структура Dockerfile:**

```dockerfile
# Базовый образ
FROM ubuntu:22.04

# Метаданные
LABEL maintainer="admin@example.com"
LABEL description="Web server with nginx"

# Установка пакетов
RUN apt-get update && apt-get install -y \
    nginx \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Копирование файлов
COPY ./website /var/www/html
COPY ./nginx.conf /etc/nginx/nginx.conf

# Настройка переменных окружения
ENV NGINX_HOST localhost
ENV NGINX_PORT 80

# Открытие порта
EXPOSE 80

# Создание пользователя
RUN useradd -r -s /bin/false nginx-user

# Рабочая директория
WORKDIR /var/www/html

# Том для данных
VOLUME ["/var/log/nginx"]

# Команда по умолчанию
CMD ["nginx", "-g", "daemon off;"]
```

**Основные инструкции Dockerfile:**

- **FROM** — базовый образ
- **RUN** — выполнение команд при сборке
- **COPY/ADD** — копирование файлов в образ
- **ENV** — переменные окружения
- **EXPOSE** — объявление портов
- **WORKDIR** — рабочая директория
- **USER** — пользователь для выполнения команд
- **CMD** — команда по умолчанию
- **ENTRYPOINT** — точка входа


### Сборка образов

**Создание образа:**

```bash
docker build -t myapp:1.0 .       # сборка из текущей директории
docker build -t myapp:latest -f Dockerfile.prod . # указание конкретного Dockerfile
```

**Теги и версии:**

```bash
docker tag myapp:1.0 myapp:latest # добавление тега
docker tag myapp:1.0 registry.example.com/myapp:1.0 # для приватного реестра
```


## Docker Compose

Docker Compose позволяет описать многоконтейнерные приложения в YAML файле и управлять ими как единым целым.[^5]

### Установка Docker Compose

**Установка на Linux:**

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

**Установка как плагин Docker CLI:**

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


### Файл docker-compose.yml

**Базовая структура:**

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8080:80"
    volumes:
      - ./website:/var/www/html
    environment:
      - ENV=production
    depends_on:
      - database
    restart: unless-stopped

  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secretpassword
      MYSQL_DATABASE: myapp
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  db_data:

networks:
  default:
    driver: bridge
```


### Команды Docker Compose

**Управление стеком:**

```bash
docker-compose up                 # запуск всех сервисов
docker-compose up -d              # запуск в фоновом режиме
docker-compose down               # остановка и удаление контейнеров
docker-compose restart            # перезапуск всех сервисов
```

**Работа с отдельными сервисами:**

```bash
docker-compose start web          # запуск конкретного сервиса
docker-compose stop database      # остановка сервиса
docker-compose logs web           # просмотр логов сервиса
docker-compose exec web bash      # подключение к сервису
```

**Масштабирование:**

```bash
docker-compose up --scale web=3   # запуск 3 экземпляров веб-сервиса
```


## Управление данными

### Docker Volumes

**Создание и управление томами:**

```bash
docker volume create mydata       # создание тома
docker volume ls                  # список томов
docker volume inspect mydata      # информация о томе
docker volume rm mydata           # удаление тома
docker volume prune               # удаление неиспользуемых томов
```

**Использование томов:**

```bash
docker run -v mydata:/data ubuntu # монтирование именованного тома
docker run -v /host/path:/container/path ubuntu # bind mount
docker run -v /container/path ubuntu # анонимный том
```


### Bind Mounts и tmpfs

**Типы монтирования:**

```bash
# Bind mount - привязка к файлу/папке хоста
docker run -v /home/user/data:/app/data myapp

# tmpfs - временное хранилище в памяти
docker run --tmpfs /tmp myapp

# Именованный том
docker run -v myvolume:/data myapp
```


## Управление сетями

### Docker Networks

**Создание и управление сетями:**

```bash
docker network create mynetwork   # создание сети
docker network ls                 # список сетей
docker network inspect bridge     # информация о сети
docker network rm mynetwork       # удаление сети
```

**Подключение контейнеров к сетям:**

```bash
docker run --network mynetwork nginx # запуск в конкретной сети
docker network connect mynetwork container_name # подключение к сети
docker network disconnect mynetwork container_name # отключение от сети
```

**Типы сетевых драйверов:**

- **bridge** — изолированная сеть (по умолчанию)
- **host** — использование сети хоста
- **none** — без сетевого доступа
- **overlay** — для Docker Swarm


## Файлы конфигурации Docker

### Конфигурация демона

**Файл `/etc/docker/daemon.json`:**

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "registry-mirrors": ["https://mirror.gcr.io"],
  "insecure-registries": ["registry.local:5000"],
  "default-address-pools": [
    {
      "base": "172.17.0.0/12",
      "size": 20
    }
  ]
}
```


### Docker Registry

**Запуск приватного реестра:**

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

**Работа с реестром:**

```bash
docker tag myapp:latest localhost:5000/myapp:latest
docker push localhost:5000/myapp:latest
docker pull localhost:5000/myapp:latest
```


## Мониторинг и отладка

### Мониторинг ресурсов

**Статистика контейнеров:**

```bash
docker stats                      # использование ресурсов в реальном времени
docker stats --no-stream          # однократный вывод статистики
docker system df                  # использование дискового пространства
docker system events              # системные события Docker
```

**Информация о контейнере:**

```bash
docker inspect container_name     # подробная информация о контейнере
docker port container_name        # проброшенные порты
docker diff container_name        # изменения файловой системы
```


### Очистка системы

**Команды очистки:**

```bash
docker system prune               # удаление неиспользуемых ресурсов
docker system prune -a            # агрессивная очистка (включая неиспользуемые образы)
docker container prune            # удаление остановленных контейнеров
docker image prune                # удаление неиспользуемых образов
docker volume prune               # удаление неиспользуемых томов
docker network prune              # удаление неиспользуемых сетей
```


### Логирование

**Настройка логирования:**

```bash
docker run --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 nginx
```

**Просмотр логов:**

```bash
docker logs container_name        # все логи
docker logs -f container_name     # следить за логами
docker logs --since=2h container_name # логи за последние 2 часа
docker logs --tail 100 container_name # последние 100 строк
```

Docker предоставляет мощную и гибкую платформу для контейнеризации приложений, упрощая развертывание, масштабирование и управление сложными приложениями в изолированных средах.[^2][^1]
<span style="display:none">[^10][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://cloud.obit.ru/instructions/docker/docker-ustanovka-i-ispolzovanie/

[^2]: https://ruvds.com/ru/helpcenter/kak-ustanovit-docker-i-docker-compose/

[^3]: https://selectel.ru/blog/docker-install-ubuntu/

[^4]: https://www.dmosk.ru/miniinstruktions.php?mini=docker-install-linux

[^5]: https://purpleschool.ru/knowledge-base/article/compose-config

[^6]: https://redos.red-soft.ru/base/redos-7_3/7_3-administation/7_3-containers/7_3-docker-install/

[^7]: https://www.altlinux.org/Docker

[^8]: https://wiki.astralinux.ru/pages/viewpage.action?pageId=158601444

[^9]: https://timeweb.cloud/tutorials/docker/kak-ustanovit-docker-na-ubuntu-22-04

[^10]: https://habr.com/ru/articles/760916/

