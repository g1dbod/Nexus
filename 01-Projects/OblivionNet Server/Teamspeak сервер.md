---
updated: 27.09.2025
created: 27.09.2025
---

# Инструкция по установке TeamSpeak 3 Server на Ubuntu 24.04

TeamSpeak 3 Server версии 3.13.7 является актуальной версией для установки на Ubuntu 24.04 с полной поддержкой всех функций голосовой связи.[^1][^2]

## Подготовка системы

Обновите пакеты системы перед установкой:

```bash
sudo apt update && sudo apt upgrade -y
```

Установите необходимые пакеты:

```bash
sudo apt install wget tar ufw cron -y
```


## Создание пользователя teamspeak

Создайте системного пользователя `teamspeak` с домашней директорией `/home/teamspeak`:

```bash
sudo useradd -m -d /home/teamspeak -s /bin/bash teamspeak
```

Установите пароль для пользователя (опционально):

```bash
sudo passwd teamspeak
```


## Скачивание и установка TeamSpeak 3 Server

Переключитесь на пользователя `teamspeak`:

```bash
sudo su - teamspeak
```

Создайте директорию для сервера:

```bash
mkdir -p /home/teamspeak/ts3server
cd /home/teamspeak/ts3server
```

Скачайте последнюю версию TeamSpeak 3 Server (3.13.7):

```bash
wget https://files.teamspeak-services.com/releases/server/3.13.7/teamspeak3-server_linux_amd64-3.13.7.tar.bz2
```

Распакуйте архив:

```bash
tar -xjf teamspeak3-server_linux_amd64-3.13.7.tar.bz2 --strip-components=1
```

Удалите архив после распаковки:

```bash
rm teamspeak3-server_linux_amd64-3.13.7.tar.bz2
```

Создайте файл принятия лицензии:

```bash
touch .ts3server_license_accepted
```

Выйдите из пользователя teamspeak:

```bash
exit
```


## Создание systemd сервиса

Создайте файл сервиса:

```bash
sudo vi /etc/systemd/system/teamspeak.service
```

Добавьте следующее содержимое:

```ini
[Unit]
Description=TeamSpeak 3 Server
After=network.target

[Service]
Type=forking
User=teamspeak
Group=teamspeak
WorkingDirectory=/home/teamspeak/ts3server
ExecStart=/home/teamspeak/ts3server/ts3server_startscript.sh start
ExecStop=/home/teamspeak/ts3server/ts3server_startscript.sh stop
ExecReload=/home/teamspeak/ts3server/ts3server_startscript.sh restart
Restart=always
RestartSec=15

[Install]
WantedBy=multi-user.target
```

Перезагрузите systemd и включите автозапуск:

```bash
sudo systemctl daemon-reload
sudo systemctl enable teamspeak
```


## Настройка файрвола

Откройте необходимые порты для TeamSpeak сервера с помощью UFW :[^3][^4]

```bash
# Голосовая связь (обязательный)
sudo ufw allow 9987/udp

# Файловые переводы (обязательный)  
sudo ufw allow 30033/tcp

# ServerQuery (опциональный)
sudo ufw allow 10011/tcp

# TSDNS (опциональный)
sudo ufw allow 41144/tcp
```

Включите файрвол:

```bash
sudo ufw enable
```

Проверьте статус файрвола:

```bash
sudo ufw status
```


## Запуск и первоначальная настройка

Запустите TeamSpeak сервер:

```bash
sudo systemctl start teamspeak
```

Проверьте статус сервиса:

```bash
sudo systemctl status teamspeak
```

Получите токен администратора из логов:

```bash
sudo journalctl -u teamspeak --no-pager | grep -i token
```

**Важно:** Сохраните этот токен - он нужен для подключения администратора к серверу.[^5]

## Настройка автоматического бэкапа

Создайте директорию для бэкапов:

```bash
sudo mkdir -p /home/teamspeak/ts3server/backup
sudo chown teamspeak:teamspeak /home/teamspeak/ts3server/backup
```

Создайте скрипт бэкапа:

```bash
sudo vi /home/teamspeak/backup_script.sh
```

Добавьте следующее содержимое:

```bash
#!/bin/bash

# Переменные
BACKUP_DIR="/home/teamspeak/ts3server/backup"
TS3_DIR="/home/teamspeak/ts3server"
DATE=$(date +%Y%m%d_%H%M%S)

# Создание бэкапа
cd "$TS3_DIR"
tar -czf "$BACKUP_DIR/ts3_backup_$DATE.tar.gz" \
    ts3server.sqlitedb \
    files/ \
    ts3server.ini 2>/dev/null

# Удаление бэкапов старше 3 дней
find "$BACKUP_DIR" -name "ts3_backup_*.tar.gz" -type f -mtime +3 -exec rm -f {} \;

# Логирование
echo "$(date): Backup completed - ts3_backup_$DATE.tar.gz" >> "$BACKUP_DIR/backup.log"
```

Сделайте скрипт исполняемым:

```bash
sudo chmod +x /home/teamspeak/backup_script.sh
sudo chown teamspeak:teamspeak /home/teamspeak/backup_script.sh
```

Добавьте задачу в cron для пользователя teamspeak:

```bash
sudo crontab -u teamspeak -e
```

Добавьте строку для запуска бэкапа каждый день в 5:00:

```bash
0 5 * * * /home/teamspeak/backup_script.sh >/dev/null 2>&1
```


## Проверка работы системы

Проверьте статус сервиса:

```bash
sudo systemctl status teamspeak
```

Проверьте открытые порты:

```bash
sudo netstat -tulpn | grep -E "(9987|30033|10011|41144)"
```

Проверьте работу cron:

```bash
sudo crontab -u teamspeak -l
```


## Управление сервером

### Основные команды

Остановка сервера:

```bash
sudo systemctl stop teamspeak
```

Запуск сервера:

```bash
sudo systemctl start teamspeak
```

Перезапуск сервера:

```bash
sudo systemctl restart teamspeak
```

Просмотр логов:

```bash
sudo journalctl -u teamspeak -f
```


### Восстановление из бэкапа

Для восстановления из бэкапа:

```bash
sudo systemctl stop teamspeak
cd /home/teamspeak/ts3server
sudo -u teamspeak tar -xzf backup/ts3_backup_YYYYMMDD_HHMMSS.tar.gz
sudo systemctl start teamspeak
```


## Подключение к серверу

Скачайте и установите TeamSpeak клиент с официального сайта. При первом подключении используйте:[^6]

- **Адрес сервера:** IP-адрес вашего сервера
- **Порт:** 9987 (по умолчанию)
- **Токен:** NeEktjIGmRJ2FCH8X9PVVLYwtxsTgush9IWF90zB

Ваш TeamSpeak 3 сервер теперь установлен, настроен и готов к использованию с автоматическим ежедневным бэкапом в 5:00 утра и очисткой старых бэкапов.[^7][^8][^9]
<span style="display:none">[^10][^11][^12][^13][^14][^15][^16][^17][^18][^19][^20][^21][^22][^23][^24][^25][^26][^27][^28][^29][^30][^31][^32][^33][^34][^35][^36][^37][^38][^39][^40]</span>

<div align="center">⁂</div>

[^1]: https://www.filehorse.com/download-teamspeak-server-64/

[^2]: https://www.filehorse.com/download-teamspeak-server-32/

[^3]: https://www.transip.eu/knowledgebase/3346-installing-teamspeak-server-in-linux

[^4]: https://support.teamspeak.com/hc/en-us/articles/360002712257-Which-ports-does-the-TeamSpeak-3-server-use

[^5]: https://the.hosting/en/help/teamspeak-server-installation-and-configuration-on-ubuntu-2404-detailed-guide

[^6]: https://www.teamspeak.com/ru/downloads/

[^7]: https://www.veeble.com/kb/how-to-delete-files-older-than-30-days-in-linux/

[^8]: https://community.teamspeak.com/t/backup-full-teamspeak-3-server/62335

[^9]: https://www.baeldung.com/linux/cron-logograte-delete-log-files

[^10]: https://webhost1.ru/help/articles/software-installation/2024-12-24-kak-ustanovit-i-nastroit-teamspeak-na-ubuntu-2404-poshagovaja-instrukcija.html

[^11]: https://www.linuxcloudvps.com/blog/how-to-install-teamspeak-on-ubuntu-24-04/

[^12]: https://www.rosehosting.com/blog/how-to-install-teamspeak-server-on-ubuntu-22-04/

[^13]: https://www.linkedin.com/pulse/how-install-teamspeak-ubuntu-2404-vivek-yadav-utp0f

[^14]: https://community.teamspeak.com/t/resolved-issue-with-ubuntus-firewall-oracle-cloud/22369

[^15]: https://www.reddit.com/r/teamspeak3/comments/cs87u6/teamspeak_3_server_updateinstallbackuprestore/

[^16]: https://tidalmediainc.com/guide-how-to-start-teamspeak-on-ubuntu-server-24-04-on-amazon/

[^17]: https://community.teamspeak.com/t/ts3-framework/40762

[^18]: https://discourse.cubecoders.com/t/teamspeak-3-teamspeak-3-wont-start-install-on-ubuntu-server-24-04-2-with-amp/23942

[^19]: https://noirth.com/threads/teamspeak-3-server-automatic-backup-script.1582/

[^20]: https://linuxthebest.net/yak-vstanoviti-teamspeak-server-na-ubuntu-22-04/

[^21]: https://community.teamspeak.com/t/ports-for-ts3-server-linux/15119

[^22]: https://github.com/triciopo/ts3-autoupdater

[^23]: https://www.eldorado.ru/blog/publications/kak-sdelat-svoy-server-v-teamspeak-42753

[^24]: https://docs.vultr.com/how-to-install-teamspeak-3-on-ubuntu-20-04

[^25]: https://forum.teaspeak.de/index.php?threads%2Fscript-to-automatically-create-snapshots-of-virtual-servers.1537%2F

[^26]: https://community.netcup.com/en/tutorials/install-teamspeak-server

[^27]: https://teamspeak.com/downloads

[^28]: https://www.teamspeak.com

[^29]: https://community.teamspeak.com/t/ts3sqlitedb-file-not-created-when-configured-the-server/19933

[^30]: https://www.techspot.com/downloads/7013-teamspeak-server.html

[^31]: https://www.teamspeak3.com/teamspeak-download.php

[^32]: https://community.teamspeak.com/t/tutorial-how-to-transfer-sqlite-to-mariadb/6184

[^33]: https://www.geeksforgeeks.org/linux-unix/how-to-automatically-delete-remove-files-older-than-x-days-in-linux/

[^34]: https://ts3serv.net/11-skachat-teamspeak-3-klient.html

[^35]: https://community.teamspeak.com/t/backup-your-server-instance-or-migrate-onto-a-new-location/1691

[^36]: https://stackoverflow.com/questions/57585084/how-to-make-crontab-housekeep-script-to-remove-files-older-than-60days-in-a-dire

[^37]: https://www.teamspeak.com/ru/

[^38]: https://community.teamspeak.com/t/backup-your-server-instance-or-migrate-onto-a-new-location/1691?page=3

[^39]: https://blog.devops.dev/crontab-in-linux-beginners-guide-to-schedule-the-deletion-of-outdated-files-e45543f364c0

[^40]: https://teamspeak.com/support/get-started

