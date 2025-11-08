---
updated: 05.10.2025
created: 27.09.2025
---

# Patroni - управление высокодоступными кластерами PostgreSQL

Patroni — это Python-фреймворк с открытым исходным кодом для построения отказоустойчивых кластеров PostgreSQL на основе потоковой репликации. Patroni автоматизирует управление кластером, обеспечивает автоматическое переключение на резервный сервер при отказах и упрощает администрирование высокодоступных систем баз данных.[^1][^2]

## Основные концепции и архитектура

### Назначение Patroni

Patroni решает основные проблемы управления PostgreSQL кластерами:

- Автоматическое обнаружение и переключение при отказе master-узла
- Управление репликацией и синхронизацией данных
- Автоматическое восстановление упавших узлов
- Централизованное управление конфигурацией кластера
- Мониторинг состояния всех узлов в режиме реального времени[^3][^4]


### Компоненты архитектуры

**DCS (Distributed Configuration Store)** — распределенное хранилище конфигурации, которое может быть:

- **etcd** — наиболее популярный выбор
- **Consul** — альтернатива с дополнительными возможностями service discovery
- **ZooKeeper** — для интеграции с существующей Hadoop-экосистемой

**Patroni-агенты** работают на каждом узле PostgreSQL и выполняют:

- Мониторинг состояния локального PostgreSQL
- Участие в выборах нового лидера кластера
- Управление репликацией и синхронизацией
- Выполнение failover и switchover операций[^2][^1]


## Установка Patroni

### Предварительные требования

Установка Python и необходимых пакетов:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip python3-dev libpq-dev

# CentOS/RHEL
sudo yum install python3 python3-pip python3-devel postgresql-devel
```


### Установка через pip

```bash
# Обновление инструментов
sudo -H pip3 install --upgrade setuptools
sudo -H pip3 install --upgrade testresources

# Установка Patroni с поддержкой etcd
sudo -H pip3 install patroni[etcd3]
sudo -H pip3 install psycopg2-binary

# Или установка с поддержкой Consul
sudo -H pip3 install patroni[consul]
```


### Установка через пакетный менеджер

**Ubuntu/Debian:**

```bash
sudo apt install patroni python3-etcd3
# или для Consul
sudo apt install patroni python3-consul
```

**CentOS/RHEL:**

```bash
sudo yum install patroni python3-etcd3
```


## Структура файлов и директорий

### Основные директории

**Конфигурация:**

- `/etc/patroni/` — основная директория конфигурации
- `/etc/patroni/config.yml` — главный конфигурационный файл
- `/etc/systemd/system/patroni.service` — systemd unit файл

**Данные PostgreSQL:**

- `/data/patroni/` — директория данных PostgreSQL (настраивается)
- `/var/lib/postgresql/` — стандартная директория данных
- `/var/run/postgresql/` — сокеты и PID файлы

**Логи:**

- `/var/log/patroni/` — логи Patroni
- Логи также выводятся в systemd journal

**Сертификаты (при использовании TLS):**

- `/opt/patroni/.tls/` — сертификаты для шифрованного соединения


### Структура конфигурационного файла

Основной файл `/etc/patroni/config.yml` содержит:

```yaml
scope: postgres-cluster          # имя кластера
name: postgresql1               # уникальное имя узла
namespace: /patroni/            # namespace в DCS

restapi:
  listen: 0.0.0.0:8008         # REST API для управления
  connect_address: 192.168.1.10:8008

etcd3:                          # настройки etcd
  hosts: 
    - 192.168.1.20:2379
    - 192.168.1.21:2379
    - 192.168.1.22:2379

bootstrap:                      # настройки инициализации
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
  
  initdb:
    - encoding: UTF8
    - data-checksums
  
  pg_hba:
    - host replication replicator 127.0.0.1/32 trust
    - host replication replicator 192.168.1.0/24 md5
    - host all all 192.168.1.0/24 md5

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.10:5432
  data_dir: /data/patroni
  
  authentication:
    replication:
      username: replicator
      password: repl_password
    superuser:
      username: postgres
      password: postgres_password
  
  parameters:
    wal_level: replica
    max_wal_senders: 10
    max_replication_slots: 10
    hot_standby: on
```


## Настройка systemd службы

### Создание unit файла

Создание файла `/etc/systemd/system/patroni.service`:

```ini
[Unit]
Description=Runners to orchestrate a high-availability PostgreSQL
After=syslog.target network.target

[Service]
Type=simple
User=postgres
Group=postgres
ExecStart=/usr/local/bin/patroni /etc/patroni/config.yml
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=process
TimeoutSec=30
Restart=no

[Install]
WantedBy=multi-user.target
```


### Управление службой

```bash
# Перезагрузка systemd конфигурации
sudo systemctl daemon-reload

# Включение автозапуска
sudo systemctl enable patroni

# Запуск службы
sudo systemctl start patroni

# Проверка статуса
sudo systemctl status patroni

# Просмотр логов
journalctl -u patroni -f
```


## Команды управления Patroni

### patronictl - основной инструмент управления

**Просмотр состояния кластера:**

```bash
# Список узлов кластера
patronictl -c /etc/patroni/config.yml list

# Подробная информация о кластере
patronictl -c /etc/patroni/config.yml list --extended

# Topology кластера
patronictl -c /etc/patroni/config.yml topology
```

**Управление лидером:**

```bash
# Ручное переключение лидера (switchover)
patronictl -c /etc/patroni/config.yml switchover

# Переключение на конкретный узел
patronictl -c /etc/patroni/config.yml switchover --master postgresql1 --candidate postgresql2

# Принудительное переключение (failover)
patronictl -c /etc/patroni/config.yml failover
```


### Управление репликацией

```bash
# Перезапуск узла
patronictl -c /etc/patroni/config.yml restart postgresql1

# Перезагрузка конфигурации
patronictl -c /etc/patroni/config.yml reload postgresql1

# Пересборка реплики
patronictl -c /etc/patroni/config.yml reinit postgresql2

# Пауза/возобновление управления
patronictl -c /etc/patroni/config.yml pause
patronictl -c /etc/patroni/config.yml resume
```


### Мониторинг и диагностика

```bash
# История кластера
patronictl -c /etc/patroni/config.yml history

# Показ конфигурации
patronictl -c /etc/patroni/config.yml show-config

# Редактирование конфигурации
patronictl -c /etc/patroni/config.yml edit-config
```


## Конфигурация кластера

### Базовая конфигурация для трех узлов

**Узел 1 (postgresql1):**

```yaml
scope: postgres-cluster
name: postgresql1
restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.1.10:8008

etcd3:
  hosts: 192.168.1.20:2379,192.168.1.21:2379,192.168.1.22:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        logging_collector: "on"
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - host replication replicator 127.0.0.1/32 trust
    - host replication replicator 192.168.1.0/24 md5
    - host all all 192.168.1.0/24 md5
    - local all all trust

  users:
    admin:
      password: admin_password
      options:
        - createrole
        - createdb

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.10:5432
  data_dir: /data/patroni
  pgpass: /tmp/pgpass
  authentication:
    replication:
      username: replicator
      password: repl_password
    superuser:
      username: postgres
      password: postgres_password
  parameters:
    unix_socket_directories: '/var/run/postgresql'

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
```


### Расширенные настройки

**Watchdog для предотвращения split-brain:**

```yaml
watchdog:
  mode: required
  device: /dev/watchdog
  safety_margin: 5
```

**Настройки синхронной репликации:**

```yaml
bootstrap:
  dcs:
    synchronous_mode: true
    synchronous_mode_strict: false
    synchronous_node_count: 1
```

**Callbacks для кастомных действий:**

```yaml
postgresql:
  callbacks:
    on_start: /scripts/on_start.sh
    on_stop: /scripts/on_stop.sh
    on_role_change: /scripts/on_role_change.sh
```


## Интеграция с балансировщиками нагрузки

### HAProxy конфигурация

```haproxy
global
    daemon

defaults
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend postgres_frontend
    bind *:5000
    default_backend postgres_backend

backend postgres_backend
    option httpchk GET /master
    server postgresql1 192.168.1.10:5432 check port 8008
    server postgresql2 192.168.1.11:5432 check port 8008 backup
    server postgresql3 192.168.1.12:5432 check port 8008 backup
```


### PgBouncer интеграция

```ini
[databases]
mydb = host=127.0.0.1 port=5000 dbname=mydb

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
pool_mode = transaction
max_client_conn = 100
default_pool_size = 20
```


## Мониторинг и алертинг

### REST API endpoints

Patroni предоставляет REST API для мониторинга:

```bash
# Проверка статуса лидера
curl http://192.168.1.10:8008/master

# Проверка статуса реплики
curl http://192.168.1.10:8008/replica

# Получение конфигурации
curl http://192.168.1.10:8008/config

# Метрики кластера
curl http://192.168.1.10:8008/metrics
```


### Prometheus метрики

Настройка экспорта метрик для Prometheus:

```yaml
postgresql:
  parameters:
    shared_preload_libraries: 'pg_stat_statements'
    
restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.1.10:8008
  optional_services: prometheus
```


## Резервное копирование и восстановление

### WAL-архивирование

```yaml
postgresql:
  parameters:
    archive_mode: "on"
    archive_command: "cp %p /backup/wal/%f"
    
bootstrap:
  dcs:
    postgresql:
      parameters:
        restore_command: "cp /backup/wal/%f %p"
```


### Интеграция с pgBackRest

```yaml
postgresql:
  callbacks:
    on_start: pgbackrest --stanza=main stanza-create
  recovery_conf:
    restore_command: pgbackrest --stanza=main archive-get %f "%p"
```


## Решение проблем и диагностика

### Типичные проблемы

**Split-brain ситуации:**

```bash
# Проверка состояния DCS
patronictl -c /etc/patroni/config.yml show-config

# Ручная очистка DCS при необходимости
patronictl -c /etc/patroni/config.yml remove postgresql2
```

**Проблемы с репликацией:**

```bash
# Пересборка реплики
patronictl -c /etc/patroni/config.yml reinit postgresql2

# Проверка lag репликации
patronictl -c /etc/patroni/config.yml list --extended
```


### Логирование и отладка

```bash
# Включение детального логирования
export PATRONI_LOG_LEVEL=DEBUG

# Анализ логов
journalctl -u patroni -f --since "1 hour ago"

# Проверка статуса PostgreSQL
sudo -u postgres psql -c "SELECT * FROM pg_stat_replication;"
```

Patroni значительно упрощает управление высокодоступными PostgreSQL кластерами, автоматизируя большинство рутинных операций и обеспечивая надежную работу в производственных средах. Правильная настройка мониторинга и alerting критически важна для успешной эксплуатации Patroni-кластеров.
<span style="display:none">[^10][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://habr.com/ru/companies/jetinfosystems/articles/847872/

[^2]: https://www.dmosk.ru/miniinstruktions.php?mini=patroni-consul-ubuntu

[^3]: https://its.1c.ru/db/metod8dev/content/5971/hdoc

[^4]: https://pgconf.ru/talk/1588270

[^5]: https://efsol.ru/manuals/postgresql-patroni-install/

[^6]: https://elma365.com/ru/help/configure-postgresql.html

[^7]: https://vk.com/@kodepteam-ustanovka-klastera-psql-s-pomoschu-patroni-ubuntu-2204

[^8]: https://itdraft.ru/2023/08/14/nastrojka-otkazoustojchivogo-klastera-postgresql-v-linux/

[^9]: https://postgrespro.ru/clusters/patroni

[^10]: https://linx.ru/knowledge/linxcs-docs/patroni/

