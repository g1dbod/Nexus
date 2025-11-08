---
updated: 27.09.2025
created: 21.09.2025
---
# Установка TeamSpeak Server на CentOS 9 Stream
## Предварительные требования
- Сервер с CentOS 9 Stream
- Доступ root или пользователя с sudo привилегиями
- Интернет-соединение

## Шаг 1: Установка необходимых пакетов
```bash
sudo apt update -y
sudo apt install -y lbzip2 wget tar
```

## Шаг 2: Создание пользователя teamspeak
```bash
useradd teamspeak -d /home/teamspeak -m -s /bin/bash -c "Teamspeak user"
passwd teamspeak
```

## Шаг 3: Переключение на пользователя teamspeak
```bash
su - teamspeak
cd /home/teamspeak
```

## Шаг 4: Скачивание TeamSpeak Server
```bash
wget https://files.teamspeak-services.com/releases/server/3.13.7/teamspeak3-server_linux_amd64-3.13.7.tar.bz2 -O teamspeak-server.tar.bz2
```

## Шаг 5: Распаковка архива
```bash
tar xvfj teamspeak-server.tar.bz2
cd teamspeak3-server_linux_amd64/
```

## Шаг 6: Принятие лицензионного соглашения
```bash
touch ~/.ts3server_license_accepted
```

## Шаг 7: Первый запуск сервера
```bash
./ts3server_startscript.sh start license_accepted=1
```
**Важно!** Сохраните токен сервера (server token), который появится в выводе - он понадобится для получения прав администратора.
4TVXWVKUeYk38mQPm84kskIYJeXjfd6ifyZw8Co4

Остановите сервер:
```bash
./ts3server_startscript.sh stop
```

Выйдите из пользователя teamspeak:
```bash
exit
```

## Шаг 8: Создание systemd сервиса

```bash
sudo vi /etc/systemd/system/teamspeak.service
```

```ini
[Unit]
Description=TeamSpeak 3 Server
After=network.target

[Service]
Type=forking
User=teamspeak
Group=teamspeak
WorkingDirectory=/home/teamspeak/teamspeak3-server_linux_amd64
ExecStart=/home/teamspeak/teamspeak3-server_linux_amd64/ts3server_startscript.sh start
ExecStop=/home/teamspeak/teamspeak3-server_linux_amd64/ts3server_startscript.sh stop
ExecReload=/home/teamspeak/teamspeak3-server_linux_amd64/ts3server_startscript.sh restart
PIDFile=/home/teamspeak/teamspeak3-server_linux_amd64/ts3server.pid
RestartSec=15
Restart=always

[Install]
WantedBy=multi-user.target
```

## Шаг 9: Запуск и настройка автозапуска
```bash
sudo systemctl daemon-reload
sudo systemctl enable teamspeak
sudo systemctl start teamspeak
```

```bash
sudo systemctl status teamspeak
```

## Шаг 10: Настройка файрволла

```bash
sudo firewall-cmd --permanent --add-port=9987/udp   # Голосовой трафик
sudo firewall-cmd --permanent --add-port=10011/tcp  # ServerQuery (для администрирования)
sudo firewall-cmd --permanent --add-port=30033/tcp  # FileTransfer
sudo firewall-cmd --reload
```

## Управление сервисом
```bash
# Запуск сервера
sudo systemctl start teamspeak

# Остановка сервера
sudo systemctl stop teamspeak

# Перезапуск сервера
sudo systemctl restart teamspeak

# Просмотр логов
sudo journalctl -u teamspeak -f
```
