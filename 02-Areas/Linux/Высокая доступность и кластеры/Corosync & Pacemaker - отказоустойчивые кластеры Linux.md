---
updated: 03.10.2025
created: 27.09.2025
---

# Corosync \& Pacemaker - отказоустойчивые кластеры Linux

Corosync и Pacemaker — это два взаимосвязанных инструмента с открытым исходным кодом для построения отказоустойчивых кластеров в Linux. Corosync обеспечивает уровень обмена сообщениями и кворума между узлами кластера, а Pacemaker управляет ресурсами и их размещением в кластере.[^1][^2]

## Основные концепции

### Архитектура решения

**Corosync** — это программа, которая предоставляет возможности кластерного членства и обмена сообщениями. Она отвечает за:

- Мониторинг состояния узлов кластера
- Обеспечение кворума для принятия решений
- Синхронизацию времени между узлами
- Предоставление API для взаимодействия с менеджером ресурсов

**Pacemaker** — это менеджер ресурсов кластера, который:

- Принимает решения о размещении ресурсов на узлах
- Мониторит состояние ресурсов и узлов
- Выполняет автоматическое восстановление при отказах
- Управляет зависимостями между ресурсами[^3][^4]


### Типы кластерных конфигураций

**Active/Passive (Активный/Пассивный)** — ресурсы работают только на одном узле, остальные находятся в режиме ожидания.

**Active/Active (Активный/Активный)** — ресурсы распределены по нескольким узлам и работают одновременно.

**N+1 Redundancy** — несколько активных узлов с одним или несколькими резервными узлами.

## Установка Corosync и Pacemaker

### Ubuntu/Debian

```bash
# Установка основных пакетов
sudo apt update
sudo apt install pacemaker corosync resource-agents pcs

# Дополнительные утилиты
sudo apt install crmsh fence-agents-all
```


### CentOS/RHEL/Rocky Linux

```bash
# Установка пакетов
sudo yum install pacemaker corosync pcs fence-agents-all resource-agents

# или для новых версий
sudo dnf install pacemaker corosync pcs fence-agents-all resource-agents
```


### Настройка пользователя кластера

На всех узлах кластера необходимо установить одинаковый пароль для пользователя `hacluster`:

```bash
sudo passwd hacluster
```


### Включение служб

```bash
# Включение и запуск pcsd (Pacemaker Configuration System Daemon)
sudo systemctl enable pcsd
sudo systemctl start pcsd

# Включение автозапуска остальных служб
sudo systemctl enable pacemaker
sudo systemctl enable corosync
```


## Структура файлов и директорий

### Основные директории

**Конфигурация Corosync:**

- `/etc/corosync/` — основная директория конфигурации
- `/etc/corosync/corosync.conf` — главный файл конфигурации
- `/etc/corosync/authkey` — ключ аутентификации узлов
- `/etc/corosync/service.d/` — конфигурация сервисов

**Конфигурация Pacemaker:**

- `/etc/pacemaker/` — конфигурация Pacemaker
- `/var/lib/pacemaker/cib/` — база данных конфигурации кластера (CIB)
- `/var/lib/pacemaker/pengine/` — политики размещения ресурсов

**Логи:**

- `/var/log/cluster/corosync.log` — логи Corosync
- `/var/log/pacemaker/pacemaker.log` — логи Pacemaker
- `/var/log/pcsd/pcsd.log` — логи демона конфигурации

**Системные директории:**

- `/usr/lib/ocf/resource.d/` — скрипты ресурсных агентов
- `/usr/share/pacemaker/` — дополнительные файлы Pacemaker


### Структура CIB (Cluster Information Base)

CIB хранится в XML формате и содержит:

- Конфигурацию узлов кластера
- Определения ресурсов и их зависимостей
- Ограничения размещения (constraints)
- Статус ресурсов и узлов


## Основные команды управления

### pcs - основной инструмент управления

**Аутентификация узлов:**

```bash
# Аутентификация между узлами кластера
pcs host auth node1 node2 node3 -u hacluster

# Проверка статуса аутентификации
pcs host auth status
```

**Создание кластера:**

```bash
# Создание нового кластера
pcs cluster setup mycluster node1 node2 node3

# Запуск кластера на всех узлах
pcs cluster start --all

# Включение автозапуска
pcs cluster enable --all
```


### Управление кластером

**Проверка состояния:**

```bash
# Общий статус кластера
pcs status

# Подробный статус с деталями
pcs status --full

# Статус узлов
pcs cluster status

# Статус Corosync
pcs cluster corosync

# Конфигурация кластера
pcs cluster config
```

**Управление узлами:**

```bash
# Остановка узла
pcs cluster stop node1

# Запуск узла
pcs cluster start node1

# Перевод узла в standby режим
pcs node standby node1

# Возврат узла в активное состояние
pcs node unstandby node1

# Перезагрузка узла
pcs cluster node clear node1
```


## Конфигурация Corosync

### Файл /etc/corosync/corosync.conf

Базовая конфигурация для трехузлового кластера:

```ini
totem {
    version: 2
    cluster_name: mycluster
    transport: knet
    crypto_cipher: aes256
    crypto_hash: sha256
}

nodelist {
    node {
        ring0_addr: 192.168.1.10
        name: node1
        nodeid: 1
    }
    node {
        ring0_addr: 192.168.1.11
        name: node2
        nodeid: 2
    }
    node {
        ring0_addr: 192.168.1.12
        name: node3
        nodeid: 3
    }
}

quorum {
    provider: corosync_votequorum
    expected_votes: 3
    two_node: 0
}

logging {
    to_logfile: yes
    logfile: /var/log/cluster/corosync.log
    to_syslog: yes
    timestamp: on
}
```


### Генерация ключа аутентификации

```bash
# Генерация ключа на первом узле
sudo corosync-keygen

# Установка прав доступа
sudo chown root:root /etc/corosync/authkey
sudo chmod 400 /etc/corosync/authkey

# Копирование на остальные узлы
sudo scp /etc/corosync/authkey root@node2:/etc/corosync/
sudo scp /etc/corosync/authkey root@node3:/etc/corosync/
```


## Управление ресурсами

### Типы ресурсов

**Primitive Resources** — базовые ресурсы (сервисы, IP-адреса, файловые системы).

**Group Resources** — логически связанные ресурсы, которые должны работать на одном узле.

**Clone Resources** — ресурсы, которые могут работать на нескольких узлах одновременно.

**Master/Slave Resources** — ресурсы с отношением главный/подчиненный.

### Создание ресурсов

**Виртуальный IP-адрес:**

```bash
# Создание ресурса виртуального IP
pcs resource create VirtualIP IPaddr2 \
    ip=192.168.1.100 \
    cidr_netmask=24 \
    op monitor interval=10s

# Проверка статуса ресурса
pcs resource show VirtualIP
```

**Веб-сервер Apache:**

```bash
# Создание ресурса Apache
pcs resource create WebServer apache \
    configfile=/etc/apache2/apache2.conf \
    op monitor interval=10s timeout=60s \
    op start timeout=60s \
    op stop timeout=60s
```

**Файловая система:**

```bash
# Создание ресурса файловой системы
pcs resource create SharedFS Filesystem \
    device=/dev/drbd0 \
    directory=/mnt/shared \
    fstype=ext4 \
    op monitor interval=10s timeout=40s
```


### Группировка ресурсов

```bash
# Создание группы ресурсов
pcs resource group add WebGroup VirtualIP SharedFS WebServer

# Просмотр групп
pcs resource show --groups

# Удаление из группы
pcs resource group remove WebGroup WebServer
```


### Constraints (Ограничения)

**Location Constraints** — предпочтения размещения ресурсов:

```bash
# Предпочтение узла для ресурса
pcs constraint location WebServer prefers node1=100

# Запрет размещения на узле
pcs constraint location WebServer avoids node2
```

**Colocation Constraints** — совместное размещение ресурсов:

```bash
# Размещение ресурсов на одном узле
pcs constraint colocation add WebServer with VirtualIP
```

**Order Constraints** — порядок запуска ресурсов:

```bash
# Определение порядка запуска
pcs constraint order VirtualIP then WebServer
```


## Мониторинг и диагностика

### Проверка состояния кластера

```bash
# Детальный статус кластера
pcs status --full

# История событий кластера
pcs status --history

# Проверка конфигурации CIB
pcs cluster cib-get

# Валидация конфигурации
pcs cluster verify
```


### Просмотр логов

```bash
# Логи Corosync
sudo tail -f /var/log/cluster/corosync.log

# Логи Pacemaker
sudo tail -f /var/log/pacemaker/pacemaker.log

# Логи через journald
journalctl -u corosync -f
journalctl -u pacemaker -f
```


### Отладочная информация

```bash
# Детальная информация о ресурсах
crm_mon -1 -A -f

# Статус репликации (если используется DRBD)
sudo drbdadm status

# Проверка кворума
corosync-quorumtool -s
```


## Управление STONITH

### Что такое STONITH

STONITH (Shoot The Other Node In The Head) — механизм для принудительного отключения неисправных узлов кластера. Это критически important для предотвращения split-brain ситуаций.

### Настройка STONITH

```bash
# Отключение STONITH для тестирования (НЕ для продакшена)
pcs property set stonith-enabled=false

# Включение STONITH
pcs property set stonith-enabled=true

# Создание STONITH ресурса для IPMI
pcs stonith create ipmi-node1 fence_ipmilan \
    pcmk_host_list="node1" \
    ipaddr="192.168.1.101" \
    login="admin" \
    passwd="password" \
    op monitor interval="60s"
```


## Конфигурация для двухузлового кластера

### Специальные настройки

Для двухузлового кластера требуются дополнительные настройки:

```bash
# Игнорирование кворума для двухузлового кластера
pcs property set no-quorum-policy=ignore

# Настройка two_node в corosync.conf
pcs quorum expected-votes 2
pcs quorum two-node
```


### Пример конфигурации corosync.conf для двух узлов

```ini
totem {
    version: 2
    cluster_name: twonodecluster
    transport: knet
}

nodelist {
    node {
        ring0_addr: 192.168.1.10
        name: node1
        nodeid: 1
    }
    node {
        ring0_addr: 192.168.1.11
        name: node2
        nodeid: 2
    }
}

quorum {
    provider: corosync_votequorum
    expected_votes: 2
    two_node: 1
}
```


## Лучшие практики

### Сетевая конфигурация

```bash
# Настройка брандмауэра
sudo firewall-cmd --permanent --add-service=high-availability
sudo firewall-cmd --reload

# Или открытие конкретных портов
sudo firewall-cmd --permanent --add-port=2224/tcp  # pcsd
sudo firewall-cmd --permanent --add-port=3121/tcp  # pacemaker
sudo firewall-cmd --permanent --add-port=5405/udp  # corosync
```


### Рекомендации по настройке

1. **Синхронизация времени** — используйте NTP на всех узлах кластера
2. **Резервные сетевые интерфейсы** — настройте redundant ring для corosync
3. **Мониторинг ресурсов** — настройте reasonable интервалы мониторинга
4. **STONITH** — обязательно настройте для продакшена
5. **Тестирование** — регулярно тестируйте failover сценарии

### Резервное копирование конфигурации

```bash
# Создание резервной копии CIB
pcs cluster cib-get backup.xml

# Восстановление конфигурации
pcs cluster cib-set backup.xml

# Экспорт конфигурации узла
tar -czf cluster-backup.tar.gz /etc/corosync/ /etc/pacemaker/
```

Corosync и Pacemaker предоставляют надежную платформу для построения высокодоступных кластеров Linux, обеспечивая автоматическое восстановление при отказах и эффективное управление ресурсами в распределенной среде.
<span style="display:none">[^10][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://www.altlinux.org/DRBD_Pacemaker

[^2]: https://redos.red-soft.ru/base/redos-8_0/8_0-administation/8_0-failover-cluster/8_0-cluster/

[^3]: https://fibex.su/corosync-pacemaker

[^4]: https://ealebed.github.io/posts/2015/active-passive-cluster-в-linux-часть-2-установка-и-настройка-pacemaker-и-corosync/

[^5]: https://docs.altlinux.org/ru-RU/cloud/10.0/html/cloud-server/ch21s02.html

[^6]: https://wiki.astralinux.ru/pages/viewpage.action?pageId=137562641

[^7]: https://it-lux.ru/nginx-pacemaker-corosync/

[^8]: https://learn.microsoft.com/ru-ru/sql/linux/sql-server-linux-availability-group-cluster-pacemaker?view=sql-server-ver17

[^9]: https://xakep.ru/2019/01/24/corosync-pacemaker/

[^10]: https://www.opennet.ru/tips/3211_postgresql_cluster_debian_pacemaker_corosync.shtml

