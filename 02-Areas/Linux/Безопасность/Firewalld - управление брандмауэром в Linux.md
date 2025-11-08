---
updated: 26.09.2025
created: 26.09.2025
---

# Firewalld - управление брандмауэром в Linux

Firewalld - это динамический демон управления брандмауэром, который предоставляет D-Bus интерфейс для настройки правил сетевого экрана в Linux. Он использует подсистему ядра netfilter и предлагает более удобную альтернативу iptables с возможностью изменения правил без перезагрузки службы.[^1][^5]

## Установка и запуск

### Установка firewalld

**В CentOS/RHEL/Fedora:**

```bash
sudo yum install firewalld        # CentOS 7
sudo dnf install firewalld        # CentOS 8+, Fedora
```

**В Ubuntu/Debian:**

```bash
sudo apt-get install firewalld
```


### Управление службой

**Запуск и активация:**

```bash
sudo systemctl start firewalld
sudo systemctl enable firewalld
```

**Проверка статуса:**

```bash
sudo systemctl status firewalld
sudo firewall-cmd --state
```

**Остановка и отключение:**

```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

При использовании firewalld рекомендуется отключить ufw в Ubuntu/Debian, так как не следует использовать несколько брандмауэров одновременно.[^5]

## Основные команды firewall-cmd

### Синтаксис команд

Базовый синтаксис:

```bash
firewall-cmd [опции]
firewall-cmd --конфигурация --zone=зона [опции]
```


### Общие команды управления

**Проверка состояния:**

```bash
firewall-cmd --state                    # статус службы
firewall-cmd --get-default-zone         # зона по умолчанию
firewall-cmd --get-active-zones         # активные зоны
firewall-cmd --list-all                 # все правила текущей зоны
```

**Перезагрузка конфигурации:**

```bash
firewall-cmd --reload                   # мягкая перезагрузка
firewall-cmd --complete-reload          # полная перезагрузка с разрывом соединений
```

**Сохранение изменений:**

```bash
firewall-cmd --runtime-to-permanent     # сохранить текущие правила как постоянные
```


## Концепция зон

### Предустановленные зоны

Firewalld использует концепцию зон безопасности для группировки правил:

- **drop** — блокируется весь входящий трафик без уведомлений
- **block** — блокируется входящий трафик с отправкой ICMP-ошибок
- **public** — зона по умолчанию, разрешены только выбранные соединения
- **external** — для внешних сетей с включенным маскарадингом
- **dmz** — для серверов в демилитаризованной зоне
- **work** — для рабочих сетей с ограниченным доверием
- **home** — для домашних сетей с большим доверием
- **internal** — для внутренних сетей
- **trusted** — все соединения разрешены[^7][^9]


### Управление зонами

**Просмотр зон:**

```bash
firewall-cmd --get-zones                # список всех зон
firewall-cmd --list-all-zones           # подробная информация по всем зонам
firewall-cmd --info-zone=public         # информация о конкретной зоне
```

**Изменение зоны по умолчанию:**

```bash
firewall-cmd --set-default-zone=home
```

**Назначение интерфейса зоне:**

```bash
firewall-cmd --zone=public --change-interface=eth0 --permanent
```


## Управление портами и сервисами

### Работа с портами

**Открытие портов:**

```bash
firewall-cmd --add-port=80/tcp                    # временно
firewall-cmd --add-port=80/tcp --permanent        # постоянно
firewall-cmd --add-port=8000-8100/tcp --permanent # диапазон портов
```

**Закрытие портов:**

```bash
firewall-cmd --remove-port=80/tcp --permanent
```

**Просмотр открытых портов:**

```bash
firewall-cmd --list-ports
firewall-cmd --zone=public --list-ports
```


### Управление сервисами

**Добавление сервисов:**

```bash
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --add-service=ssh --permanent
```

**Удаление сервисов:**

```bash
firewall-cmd --remove-service=http --permanent
```

**Просмотр сервисов:**

```bash
firewall-cmd --list-services                      # активные сервисы
firewall-cmd --get-services                       # все доступные сервисы
```

**Информация о сервисе:**

```bash
firewall-cmd --info-service=http
```


## Rich Rules (расширенные правила)

Rich rules позволяют создавать сложные правила с детальными условиями:

**Синтаксис rich rule:**

```bash
firewall-cmd --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" accept'
```

**Примеры rich rules:**

```bash
# Разрешить SSH только с определенной сети
firewall-cmd --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" service name="ssh" accept' --permanent

# Блокировать конкретный IP
firewall-cmd --add-rich-rule='rule family="ipv4" source address="192.168.1.100" drop' --permanent

# Разрешить доступ к порту только с определенного IP
firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.0.0.5" port port="3306" protocol="tcp" accept' --permanent

# Ограничение частоты подключений
firewall-cmd --add-rich-rule='rule service name="ssh" accept limit value="3/m"' --permanent
```

**Управление rich rules:**

```bash
firewall-cmd --list-rich-rules                    # просмотр всех rich rules
firewall-cmd --remove-rich-rule='правило'         # удаление правила
```


## NAT и проброс портов

### Маскарадинг (NAT)

**Включение маскарадинга:**

```bash
firewall-cmd --zone=external --add-masquerade --permanent
firewall-cmd --add-masquerade --permanent         # для текущей зоны
```

**Проверка маскарадинга:**

```bash
firewall-cmd --query-masquerade
```


### Проброс портов

**Перенаправление портов:**

```bash
# Перенаправить порт 80 на 8080
firewall-cmd --add-forward-port=port=80:proto=tcp:toport=8080 --permanent

# Перенаправить на другой сервер
firewall-cmd --add-forward-port=port=80:proto=tcp:toaddr=192.168.1.100:toport=80 --permanent
```

**Просмотр перенаправлений:**

```bash
firewall-cmd --list-forward-ports
```


## Файлы конфигурации

### Структура файлов

**Основные директории:**

- `/etc/firewalld/` — пользовательские конфигурации
- `/usr/lib/firewalld/` — системные конфигурации по умолчанию
- `/etc/firewalld/firewalld.conf` — основной файл конфигурации

**Файлы зон:**

- `/etc/firewalld/zones/` — пользовательские настройки зон
- `/usr/lib/firewalld/zones/` — стандартные зоны

**Файлы сервисов:**

- `/etc/firewalld/services/` — пользовательские сервисы
- `/usr/lib/firewalld/services/` — предустановленные сервисы


### Основной конфигурационный файл

Файл `/etc/firewalld/firewalld.conf` содержит базовые настройки:

```ini
# firewalld config file
DefaultZone=public
MinimalMark=100
CleanupOnExit=yes
Lockdown=no
IPv6_rpfilter=yes
IndividualCalls=no
LogDenied=off
```


### Создание пользовательского сервиса

Пример создания файла сервиса `/etc/firewalld/services/myapp.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>MyApp</short>
  <description>My Custom Application</description>
  <port protocol="tcp" port="8080"/>
  <port protocol="udp" port="8081"/>
</service>
```


## Временные и постоянные правила

### Режимы конфигурации

Firewalld поддерживает два режима правил:

- **Runtime** — правила действуют только до перезагрузки
- **Permanent** — правила сохраняются после перезагрузки

**Работа с временными правилами:**

```bash
firewall-cmd --add-service=http                   # только runtime
firewall-cmd --list-services                      # показать runtime правила
```

**Работа с постоянными правилами:**

```bash
firewall-cmd --add-service=http --permanent       # добавить в permanent
firewall-cmd --list-services --permanent          # показать permanent правила
```

**Синхронизация правил:**

```bash
firewall-cmd --runtime-to-permanent               # runtime → permanent
firewall-cmd --reload                            # permanent → runtime
```


## Мониторинг и отладка

### Просмотр логов

**Системные логи:**

```bash
journalctl -u firewalld                          # логи службы firewalld
journalctl -u firewalld -f                       # мониторинг в реальном времени
```

**Включение логирования отклоненных пакетов:**

```bash
firewall-cmd --set-log-denied=all --permanent    # логировать все отклонения
firewall-cmd --get-log-denied                    # проверить настройку
```


### Диагностика проблем

**Проверка конфигурации:**

```bash
firewall-cmd --check-config                      # проверка синтаксиса
firewall-cmd --list-all --permanent              # полная конфигурация
```

**Тестирование правил:**

```bash
# Временное добавление правила для тестирования
firewall-cmd --add-service=http
# Тестирование подключения
# При успешном тесте делаем правило постоянным
firewall-cmd --add-service=http --permanent
```


### Резервное копирование конфигурации

**Создание резервной копии:**

```bash
sudo tar -czf firewalld-backup-$(date +%Y%m%d).tar.gz /etc/firewalld/
```

**Восстановление из резервной копии:**

```bash
sudo systemctl stop firewalld
sudo tar -xzf firewalld-backup-20250926.tar.gz -C /
sudo systemctl start firewalld
```

Firewalld предоставляет мощный и гибкий интерфейс для управления сетевой безопасностью, позволяя создавать как простые, так и сложные конфигурации брандмауэра с возможностью динамических изменений без прерывания работы системы.[^4][^8][^1]
<span style="display:none">[^10][^2][^3][^6]</span>

<div align="center">⁂</div>

[^1]: https://www.dmosk.ru/miniinstruktions.php?mini=firewalld-centos

[^2]: https://redos.red-soft.ru/base/redos-8_0/8_0-network/8_0-sec-firewall/8_0-configuring-firewall/

[^3]: https://reg.cloud/support/servery-vps/oblachnyye-servery/ustanovka-programmnogo-obespecheniya/nastrojka-firewalld-v-centos

[^4]: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-8-ru

[^5]: https://profitserver.ru/knowledge-base/configuration_firewall_linux/

[^6]: https://www.nic.ru/help/firewalld-kak-nastroit6-v-centos_11760.html

[^7]: https://help.sweb.ru/entry/1316/?ajax=1

[^8]: https://kurshub.ru/journal/blog/nastrojka-firewalld-v-centos-ot-bazovyh-pravil-k-nadezhnoj-zashhite/

[^9]: https://alexhost.com/ru/faq/nastrojka-brandmauera-s-pomoshhyu-firewalld/

[^10]: https://www.altlinux.org/Firewalld

