<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# ClamAV - антивирусная защита Linux

ClamAV (Clam AntiVirus) — это бесплатный антивирус с открытым исходным кодом, предназначенный для обнаружения вирусов, троянских программ, вредоносного ПО и других угроз в Unix-подобных системах. ClamAV широко используется для защиты почтовых серверов, файловых серверов, веб-серверов и FTP-серверов.[^3][^4]

## Основные возможности и назначение

ClamAV предназначен для:

- Проверки почтового трафика на MTA серверах
- Сканирования файловых систем и пользовательских каталогов
- Мониторинга FTP и Samba серверов
- Интеграции с веб-серверами для проверки загружаемых файлов
- Антивирусного сканирования в реальном времени
- Командной строки и автоматизированных проверок


## Системные требования

Для эффективной работы ClamAV необходимы следующие ресурсы:

- **Минимум 3 ГБ оперативной памяти** (база вирусных сигнатур загружается в память)
- **1 ядро процессора с частотой от 2.0 ГГц**
- **Минимум 5 ГБ свободного дискового пространства**
- Стабильное интернет-соединение для обновления баз данных[^4]


## Установка ClamAV

### Установка в CentOS/RHEL

Добавление репозитория EPEL и установка пакетов:

```bash
sudo yum install epel-release -y
sudo yum install -y clamav-server clamav-data clamav-update clamav-filesystem clamav clamav-scanner-systemd clamav-devel clamav-lib clamav-server-systemd
```


### Установка в Ubuntu/Debian

```bash
sudo apt update
sudo apt install clamav clamav-daemon clamav-freshclam
```


### Проверка установки

```bash
clamscan --version                 # проверка версии
systemctl status clamav-freshclam  # статус службы обновления баз
```


## Базовая настройка

### Настройка основного конфигурационного файла

**В CentOS/RHEL:**

```bash
# Удаление строк-примеров из конфигурации
sudo sed -i -e "s/^Example/#Example/" /etc/clamd.d/scan.conf

# Редактирование конфигурации
sudo nano /etc/clamd.d/scan.conf
```

Основные параметры для настройки:

```ini
# Раскомментировать следующие строки
LocalSocket /run/clamd.scan/clamd.sock
User clamscan
LogFile /var/log/clamd.scan.log
PidFile /run/clamd.scan/clamd.pid
```

**В Ubuntu/Debian:**

```bash
sudo nano /etc/clamav/clamd.conf
```


### Настройка Freshclam

Freshclam — утилита для автоматического обновления антивирусных баз:

```bash
# Создание резервной копии конфигурации
sudo cp /etc/freshclam.conf /etc/freshclam.conf.bak

# Удаление строк-примеров
sudo sed -i -e "s/^Example/#Example/" /etc/freshclam.conf
```

Основные настройки в `/etc/freshclam.conf`:

```ini
DatabaseDirectory /var/lib/clamav
LogFile /var/log/freshclam.log
PidFile /run/freshclam.pid
DatabaseOwner clamav
UpdateLogFile /var/log/freshclam.log
DatabaseMirror database.clamav.net
```


## Управление службами

### Запуск и настройка демонов

```bash
# Включение автозапуска служб
sudo systemctl enable clamav-freshclam
sudo systemctl enable clamav-daemon

# Запуск служб
sudo systemctl start clamav-freshclam
sudo systemctl start clamav-daemon

# Проверка статуса
sudo systemctl status clamav-freshclam
sudo systemctl status clamav-daemon
```


### Создание пользовательской службы (при необходимости)

Создание службы для freshclam в `/usr/lib/systemd/system/clam-freshclam.service`:

```ini
[Unit]
Description=freshclam scanner
After=network.target

[Service]
Type=forking
ExecStart=/usr/bin/freshclam -d -c 4
Restart=on-failure
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```


## Обновление антивирусных баз

### Ручное обновление

```bash
# Остановка службы автообновления
sudo systemctl stop clamav-freshclam

# Ручное обновление баз
sudo freshclam

# Запуск службы
sudo systemctl start clamav-freshclam
```


### Автоматическое обновление через cron

```bash
# Добавление задания в crontab
sudo crontab -e

# Обновление баз каждый день в 02:00
0 2 * * * /usr/bin/freshclam >/dev/null 2>&1
```


## Сканирование файлов

### Основные команды сканирования

```bash
# Сканирование отдельного файла
clamscan /path/to/file

# Сканирование директории
clamscan -r /home/user/

# Сканирование с подробным выводом
clamscan -v -r /var/www/

# Сканирование с удалением зараженных файлов
clamscan -r --remove /path/to/directory/

# Сканирование с перемещением зараженных файлов
clamscan -r --move=/quarantine/ /path/to/directory/
```


### Расширенные параметры сканирования

```bash
# Сканирование только определенных типов файлов
clamscan -r --include="\.php$" /var/www/

# Исключение файлов из сканирования
clamscan -r --exclude="\.log$" /var/log/

# Сканирование с логированием
clamscan -r -l /var/log/clamscan.log /home/

# Многопоточное сканирование
clamscan -r --threads=4 /large/directory/
```


## Интеграция с системой

### Создание скрипта автоматического сканирования

```bash
#!/bin/bash
# Скрипт для автоматического сканирования системы

SCAN_DIR="/home /var/www"
LOG_FILE="/var/log/daily_scan.log"
QUARANTINE_DIR="/quarantine"

# Создание директории карантина
mkdir -p $QUARANTINE_DIR

# Запуск сканирования
for dir in $SCAN_DIR; do
    echo "Сканирование $dir - $(date)" >> $LOG_FILE
    clamscan -r --move=$QUARANTINE_DIR --log=$LOG_FILE $dir
done

# Отправка отчета на email (опционально)
mail -s "Daily ClamAV Scan Report" admin@example.com < $LOG_FILE
```


### Мониторинг в реальном времени

Для мониторинга файловой системы в реальном времени можно использовать clamdscan с демоном:

```bash
# Проверка через демон (быстрее)
clamdscan /path/to/file

# Мониторинг директории
clamdscan -m /path/to/monitor/
```


## Настройка логирования

### Конфигурация логов

Основные параметры логирования в конфигурационных файлах:

```ini
# Для clamd
LogFile /var/log/clamd.log
LogVerbose yes
LogSyslog yes
LogTime yes

# Для freshclam
UpdateLogFile /var/log/freshclam.log
LogVerbose yes
LogSyslog yes
```


### Ротация логов

Создание конфигурации logrotate в `/etc/logrotate.d/clamav`:

```ini
/var/log/clamd.log /var/log/freshclam.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        /bin/systemctl reload clamav-daemon > /dev/null 2>&1 || true
    endscript
}
```


## Оптимизация производительности

### Настройка использования ресурсов

```ini
# Ограничение использования памяти
MaxScanSize 100M
MaxFileSize 25M
MaxRecursion 16
MaxFiles 10000

# Многопоточность
MaxThreads 4
```


### Исключения для повышения скорости

```bash
# Исключение системных файлов из сканирования
clamscan -r --exclude-dir="^/proc" --exclude-dir="^/sys" /
```

ClamAV представляет собой надежное решение для антивирусной защиты серверных систем Linux, особенно эффективное при правильной настройке автоматического обновления баз данных и регулярного сканирования критически важных директорий.
<span style="display:none">[^1][^10][^2][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://wiki.merionet.ru/articles/ustanovka-i-nastrojka-clamav-linux

[^2]: https://habr.com/ru/articles/654541/

[^3]: https://winitpro.ru/index.php/2020/01/10/ustanovka-nastrojka-antivirusa-clamav-v-linux/

[^4]: https://firstvds.ru/technology/antivirus-clamav-ustanovka-i-skanirovanie

[^5]: http://blog.inelsis.ru/?p=657

[^6]: https://wiki.archlinux.org/title/ClamAV_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)

[^7]: https://ctrl.qckl.net/knowledgebase/29/-clamav----debian--.html

[^8]: https://interface31.ru/tech_it/2010/06/ubuntu-server-nastraivaem-antivirusnyj-fil-tr-routera-clamav.html

[^9]: https://fornex.com/ru/help/install-clamav/

[^10]: https://interface31.ru/tech_it/2022/06/nastraivaem-antivirusnuyu-zashhitu-v-real-nom-vremeni-na-osnove.html

