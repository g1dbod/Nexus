---
updated: 28.10.2025
created: 26.09.2025
---

# Docker Swarm - оркестратор контейнеров

Docker Swarm — это встроенный инструмент оркестрации контейнеров, который входит в состав Docker Engine начиная с версии 1.12. Он позволяет объединить несколько Docker-хостов в единый кластер и автоматически управлять запуском, масштабированием и балансировкой нагрузки контейнеров.[^2][^3]

## Основные концепции

### Типы узлов

Docker Swarm состоит из двух основных типов узлов:

**Manager nodes (управляющие узлы)** — отвечают за управление кластером:

- Принимают решения о размещении контейнеров
- Координируют действия в кластере
- Выполняют мониторинг состояния сервисов
- Обеспечивают автоматическое восстановление при сбоях
- Хранят состояние кластера и обеспечивают консенсус

**Worker nodes (рабочие узлы)** — выполняют задачи:

- Запускают контейнеры по команде manager nodes
- Отчитываются о состоянии контейнеров
- Не принимают управленческих решений[^4][^2]


### Ключевые сущности

**Service (сервис)** — описание того, какие контейнеры должны запускаться:

- Определяет образ, количество реплик, порты
- Аналогичен сервису в docker-compose.yml
- Может включать дополнительные параметры развертывания

**Task (задача)** — конкретный запущенный контейнер:

- Создается на основе описания сервиса
- Swarm следит за его состоянием
- Автоматически перезапускается при сбоях

**Stack (стек)** — набор связанных сервисов:

- Логически связанная группа сервисов
- Описывается в docker-compose.yml файле
- Может распределяться по разным узлам[^5][^6]


## Инициализация и управление кластером

### Создание кластера

**Инициализация Swarm на manager node:**

```bash
docker swarm init --advertise-addr <IP-адрес-менеджера>
```

Команда выводит токен для подключения worker nodes:

```bash
docker swarm join --token SWMTKN-1-xxxxx <IP-менеджера>:2377
```

**Добавление worker nodes:**
На каждом рабочем узле выполните команду join с токеном, полученным при инициализации.

**Добавление manager nodes:**

```bash
docker swarm join-token manager  # получить токен для менеджеров
```


### Управление узлами

**Просмотр узлов кластера:**

```bash
docker node ls                    # список всех узлов
docker node inspect node-id       # подробная информация об узле
```

**Управление доступностью узлов:**

```bash
docker node update --availability drain node-id    # вывод узла из работы
docker node update --availability active node-id   # возврат узла в работу
docker node update --availability pause node-id    # приостановка назначения новых задач
```

**Повышение/понижение роли узла:**

```bash
docker node promote node-id       # превратить worker в manager
docker node demote node-id        # превратить manager в worker
```


## Управление сервисами

### Создание сервисов

**Базовое создание сервиса:**

```bash
docker service create --name web-server --replicas 3 -p 80:80 nginx
```

**Создание с дополнительными параметрами:**

```bash
docker service create \
  --name database \
  --replicas 1 \
  --constraint 'node.role == manager' \
  --mount type=volume,source=db-data,target=/var/lib/mysql \
  --env MYSQL_ROOT_PASSWORD=secret \
  -p 3306:3306 \
  mysql:8.0
```


### Управление сервисами

**Просмотр сервисов:**

```bash
docker service ls                 # список всех сервисов
docker service ps web-server      # задачи конкретного сервиса
docker service inspect web-server # подробная информация о сервисе
```

**Масштабирование сервисов:**

```bash
docker service scale web-server=5        # масштабирование до 5 реплик
docker service scale web=3 db=1 cache=2  # множественное масштабирование
```

**Обновление сервисов:**

```bash
docker service update --image nginx:alpine web-server      # обновление образа
docker service update --replicas 10 web-server            # изменение количества реплик
docker service update --env-add NEW_VAR=value web-server  # добавление переменной окружения
```

**Rolling updates (постепенное обновление):**

```bash
docker service update \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  --image nginx:latest \
  web-server
```


### Удаление сервисов

```bash
docker service rm web-server      # удаление одного сервиса
docker service rm web db cache    # удаление нескольких сервисов
```


## Работа со стеками

### Развертывание стека

Docker Swarm может использовать docker-compose.yml файлы для развертывания сложных приложений:

**Пример docker-compose.yml для Swarm:**

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
    networks:
      - webnet

  redis:
    image: redis:alpine
    deploy:
      placement:
        constraints: [node.role == manager]
    networks:
      - webnet

networks:
  webnet:
    driver: overlay

volumes:
  redis-data:
```

**Команды управления стеками:**

```bash
docker stack deploy -c docker-compose.yml myapp    # развертывание стека
docker stack ls                                    # список стеков
docker stack services myapp                        # сервисы в стеке
docker stack ps myapp                              # задачи стека
docker stack rm myapp                              # удаление стека
```


## Сети в Docker Swarm

### Overlay сети

Docker Swarm автоматически создает overlay сети для связи между узлами:

**Создание overlay сети:**

```bash
docker network create --driver overlay --attachable mynet
```

**Подключение сервиса к сети:**

```bash
docker service create --name web --network mynet nginx
```

**Просмотр сетей:**

```bash
docker network ls                 # список сетей
docker network inspect mynet      # информация о сети
```


## Секреты и конфигурации

### Управление секретами

```bash
# Создание секрета
echo "mypassword" | docker secret create db_password -

# Создание секрета из файла
docker secret create ssl_cert /path/to/cert.pem

# Использование секрета в сервисе
docker service create \
  --name database \
  --secret db_password \
  mysql:8.0

# Просмотр секретов
docker secret ls
docker secret inspect db_password
```


### Управление конфигурациями

```bash
# Создание конфигурации
docker config create nginx_config /path/to/nginx.conf

# Использование конфигурации
docker service create \
  --name web \
  --config source=nginx_config,target=/etc/nginx/nginx.conf \
  nginx

# Просмотр конфигураций
docker config ls
```


## Балансировка нагрузки

Docker Swarm включает встроенную балансировку нагрузки:

**Встроенный load balancer:**

- Автоматически распределяет запросы между репликами
- Работает на сетевом уровне (Layer 4)
- Использует IPVS (IP Virtual Server)

**External load balancer:**

```bash
docker service create \
  --name web \
  --publish published=80,target=80,mode=host \
  --replicas 3 \
  nginx
```


## Мониторинг и диагностика

### Просмотр состояния кластера

```bash
docker system df                  # использование дискового пространства
docker system events             # системные события
docker node ps                   # задачи на текущем узле
docker node ps $(docker node ls -q)  # задачи на всех узлах
```


### Логирование

```bash
docker service logs web-server           # логи сервиса
docker service logs -f web-server        # следить за логами
docker service logs --since=1h web-server # логи за последний час
```


## Резервное копирование и восстановление

### Backup manager node

```bash
# Остановка Docker на manager node
sudo systemctl stop docker

# Создание резервной копии
sudo tar -czvf swarm-backup.tar.gz /var/lib/docker/swarm/

# Запуск Docker
sudo systemctl start docker
```


### Восстановление кластера

```bash
# На новом manager node
sudo systemctl stop docker
sudo rm -rf /var/lib/docker/swarm
sudo tar -xzvf swarm-backup.tar.gz -C /
sudo systemctl start docker
docker swarm init --force-new-cluster --advertise-addr <IP>
```


## Преимущества и недостатки

### Преимущества Docker Swarm

- **Простота настройки** — встроен в Docker, не требует дополнительной установки
- **Совместимость** — использует тот же API что и Docker
- **Легковесность** — минимальные накладные расходы
- **Автоматическая балансировка** — встроенный load balancer
- **Интеграция с Docker Compose** — использует знакомый синтаксис[^7]


### Недостатки Docker Swarm

- **Ограниченная функциональность** по сравнению с Kubernetes
- **Меньше возможностей автоматизации**
- **Привязка к Docker API** ограничивает расширяемость
- **Менее развитая экосистема** инструментов мониторинга[^7]

Docker Swarm представляет собой отличное решение для организаций, которые уже используют Docker и нуждаются в простом оркестраторе для небольших и средних кластеров. Он обеспечивает хороший баланс между функциональностью и простотой использования.[^6][^9]
<span style="display:none">[^1][^10][^8]</span>

<div align="center">⁂</div>

[^1]: https://habr.com/ru/articles/659813/

[^2]: https://timeweb.cloud/blog/docker-swarm-i-kubernetes-obzor-i-sravnenie

[^3]: https://purpleschool.ru/knowledge-base/article/docker-swarm

[^4]: https://learn.microsoft.com/ru-ru/virtualization/windowscontainers/manage-containers/swarm-mode

[^5]: https://upgrade.webdad.by/skills/docker-swarm

[^6]: https://arenda-server.cloud/blog/pochemu-voobshhe-nuzhen-docker-swarm/

[^7]: https://corpsoft24.ru/about/blog/docker-swarm-vs-kubernetes-vybiraem-favorita/

[^8]: https://wiki.merionet.ru/articles/kubernetes-vs-docker-swarm-v-chem-raznica

[^9]: https://adminvps.ru/blog/orkestracziya-kontejnerov-docker-obzor-docker-swarm-kubernetes-k8s-i-apache-mesos/

[^10]: https://track.habr.com/frontend/skill/docker-swarm

