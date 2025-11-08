---
updated: 26.09.2025
created: 26.09.2025
---

# UFW - простой брандмауэр для Ubuntu и Debian

UFW (Uncomplicated Firewall) — это упрощенный интерфейс для управления брандмауэром iptables, который предоставляет простой и удобный способ настройки межсетевого экрана в дистрибутивах Ubuntu и Debian.[^1][^5]

## Установка UFW

### Проверка наличия UFW

UFW по умолчанию предустановлен в Ubuntu, но может отсутствовать в других дистрибутивах:

```bash
which ufw                # проверка наличия UFW
ufw --version           # проверка версии
```


### Установка UFW

**В Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install ufw
```

**В других дистрибутивах Linux:**

```bash
sudo yum install ufw     # CentOS/RHEL (если доступен)
sudo dnf install ufw     # Fedora
```

После установки UFW по умолчанию отключен из соображений безопасности.[^8][^1]

## Управление службой UFW

### Основные команды управления

**Проверка статуса:**

```bash
sudo ufw status                    # краткий статус
sudo ufw status verbose            # подробный статус
sudo ufw status numbered          # нумерованный список правил
```

**Включение и выключение:**

```bash
sudo ufw enable                    # включить UFW
sudo ufw disable                   # выключить UFW
```

**Сброс настроек:**

```bash
sudo ufw --force reset            # сброс всех правил к настройкам по умолчанию
```

⚠️ **Важно**: Перед включением UFW обязательно настройте правило для SSH доступа, иначе можете потерять доступ к серверу.[^5][^1]

## Политики по умолчанию

### Установка базовых политик

Перед созданием конкретных правил необходимо задать политики по умолчанию:

```bash
sudo ufw default deny incoming     # запретить все входящие соединения
sudo ufw default allow outgoing    # разрешить все исходящие соединения
sudo ufw default deny routed       # запретить маршрутизацию (для роутеров)
```

Эти настройки обеспечивают безопасную базовую конфигурацию - блокируют весь входящий трафик и разрешают исходящий.[^5][^8]

## Управление правилами

### Разрешение доступа

**Разрешение по портам:**

```bash
sudo ufw allow 22                  # разрешить порт 22 (SSH)
sudo ufw allow 80                  # разрешить порт 80 (HTTP)
sudo ufw allow 443                 # разрешить порт 443 (HTTPS)
sudo ufw allow 22/tcp              # разрешить TCP порт 22
sudo ufw allow 53/udp              # разрешить UDP порт 53
```

**Разрешение по сервисам:**

```bash
sudo ufw allow ssh                 # разрешить SSH
sudo ufw allow http                # разрешить HTTP
sudo ufw allow https               # разрешить HTTPS
sudo ufw allow ftp                 # разрешить FTP
```

**Разрешение диапазона портов:**

```bash
sudo ufw allow 6000:6007/tcp       # диапазон TCP портов
sudo ufw allow 6000:6007/udp       # диапазон UDP портов
```


### Блокировка доступа

**Запрет по портам:**

```bash
sudo ufw deny 23                   # заблокировать порт 23 (Telnet)
sudo ufw deny 25/tcp               # заблокировать TCP порт 25 (SMTP)
```

**Запрет по сервисам:**

```bash
sudo ufw deny ftp                  # заблокировать FTP
sudo ufw deny telnet               # заблокировать Telnet
```


### Удаление правил

**Удаление по номеру правила:**

```bash
sudo ufw status numbered          # показать нумерованный список
sudo ufw delete 2                 # удалить правило номер 2
```

**Удаление по содержанию правила:**

```bash
sudo ufw delete allow 80          # удалить правило разрешения порта 80
sudo ufw delete allow ssh         # удалить правило разрешения SSH
```


## Расширенные правила

### Правила по IP-адресам

**Разрешение/блокировка конкретных IP:**

```bash
sudo ufw allow from 192.168.1.100              # разрешить с IP
sudo ufw deny from 192.168.1.100               # заблокировать IP
sudo ufw allow from 192.168.1.0/24             # разрешить подсеть
```

**Правила для конкретных портов и IP:**

```bash
sudo ufw allow from 192.168.1.100 to any port 22    # SSH только с IP
sudo ufw allow from 192.168.1.0/24 to any port 80   # HTTP с подсети
```


### Правила по сетевым интерфейсам

```bash
sudo ufw allow in on eth0 to any port 80        # HTTP только через eth0
sudo ufw allow out on eth1 to any port 25       # SMTP исходящий через eth1
```


### Ограничение подключений

```bash
sudo ufw limit ssh                               # ограничение SSH (max 6 попыток за 30 сек)
sudo ufw limit 22/tcp                            # аналогично для порта 22
```


## Логирование

### Настройка логирования

```bash
sudo ufw logging on                # включить логирование
sudo ufw logging off               # выключить логирование
sudo ufw logging low               # минимальный уровень логирования
sudo ufw logging medium            # средний уровень логирования  
sudo ufw logging high              # высокий уровень логирования
sudo ufw logging full              # полное логирование
```


### Просмотр логов

Логи UFW сохраняются в системный журнал:

```bash
sudo tail -f /var/log/ufw.log      # мониторинг логов UFW
sudo journalctl -u ufw -f          # системные логи UFW
sudo dmesg | grep -i ufw           # логи в dmesg
```


## Файлы конфигурации

### Основные файлы настроек

**Главные конфигурационные файлы:**

- `/etc/default/ufw` — основной файл конфигурации UFW
- `/etc/ufw/ufw.conf` — настройки поведения UFW
- `/lib/ufw/user.rules` — пользовательские правила IPv4
- `/lib/ufw/user6.rules` — пользовательские правила IPv6

**Настройка IPv6:**
В файле `/etc/default/ufw`:

```bash
IPV6=yes                           # включить поддержку IPv6
```


### Дополнительные настройки

**Файл `/etc/ufw/ufw.conf`:**

```ini
ENABLED=yes
LOGLEVEL=low
```

**Файл `/etc/default/ufw`:**

```bash
IPV6=yes
DEFAULT_INPUT_POLICY="DROP"
DEFAULT_OUTPUT_POLICY="ACCEPT"
DEFAULT_FORWARD_POLICY="DROP"
DEFAULT_APPLICATION_POLICY="SKIP"
```


## Приложения UFW

### Управление профилями приложений

```bash
sudo ufw app list                  # список доступных приложений
sudo ufw app info "Apache"         # информация о приложении
sudo ufw allow "Apache Full"       # разрешить приложение
sudo ufw delete allow "Apache Full" # удалить правило приложения
```


### Создание пользовательского профиля

Создание файла `/etc/ufw/applications.d/myapp`:

```ini
[MyApp]
title=My Custom Application
description=Custom application on port 8080
ports=8080/tcp
```


## Диагностика и тестирование

### Проверка правил

```bash
sudo ufw --dry-run enable          # тестовый запуск без применения
sudo ufw show raw                  # показать raw iptables правила
sudo ufw show user-rules           # показать пользовательские правила
sudo ufw show builtins             # показать встроенные правила
```


### Отладка проблем

```bash
sudo ufw show listening            # показать прослушиваемые порты
sudo ufw show added                # показать добавленные правила
netstat -tuln                      # проверка открытых портов
ss -tuln                           # альтернатива netstat
```


## Примеры типовых конфигураций

### Базовая настройка веб-сервера

```bash
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```


### Настройка для базы данных

```bash
sudo ufw allow from 192.168.1.0/24 to any port 3306  # MySQL только с локальной сети
sudo ufw allow from 10.0.0.0/8 to any port 5432      # PostgreSQL с приватных сетей
```


### Ограничение административного доступа

```bash
sudo ufw allow from 192.168.1.100 to any port 22     # SSH только с админского IP
sudo ufw limit ssh                                    # ограничение попыток подключения
sudo ufw deny 23                                      # блокировка Telnet
```

UFW обеспечивает простой и эффективный способ настройки базовой сетевой безопасности, скрывая сложность iptables за интуитивно понятными командами, что делает его идеальным выбором для начинающих администраторов и быстрой настройки брандмауэра.[^4][^7][^8]
<span style="display:none">[^10][^2][^3][^6][^9]</span>

<div align="center">⁂</div>

[^1]: https://selectel.ru/blog/tutorials/how-to-configure-firewall-with-ufw-on-ubuntu-20/

[^2]: https://1cloud.ru/help/security/ispolzovanie-utility-ufw-na-inux

[^3]: https://timeweb.cloud/tutorials/ubuntu/nastrojka-faervola-v-ubuntu-s-pomoschyu-utility-ufw

[^4]: https://losst.pro/nastrojka-ufw-ubuntu

[^5]: https://jakondo.ru/nastrojka-brandmauera-s-pomoshhyu-ufw-na-debian/

[^6]: https://www.metalnikovg.ru/snippets/ufw

[^7]: https://firstbyte.ru/manuals/kak-rabotat-s-ufw-v-ubuntu/

[^8]: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04-ru

[^9]: https://www.altlinux.org/UFW

[^10]: https://serverspace.ru/support/help/kak-nastroit-brandmauer-s-ufw-na-ubuntu/

