---
updated: 30.09.2025
created: 26.09.2025
---

# Nginx - веб-сервер и обратный прокси

Nginx (произносится как "engine-x") - это высокопроизводительный веб-сервер, обратный прокси-сервер и балансировщик нагрузки с открытым исходным кодом.[^1][^2]

## Установка Nginx

### Установка на Ubuntu/Debian

Обновление списка пакетов и установка:

```bash
sudo apt update
sudo apt install nginx
```


### Установка на CentOS/RHEL 8+

```bash
sudo yum update
sudo yum install nginx
```


### Установка на CentOS 7

Сначала установите репозиторий EPEL:

```bash
sudo yum install epel-release
sudo yum install nginx
```


### Установка из официального репозитория nginx

Для получения самой свежей версии можно использовать официальные репозитории nginx.org.

**Для Ubuntu/Debian:**

```bash
# Создание файла репозитория
echo "deb http://nginx.org/packages/ubuntu/ $(lsb_release -cs) nginx" | sudo tee /etc/apt/sources.list.d/nginx.list

# Добавление ключа
curl -fsSL https://nginx.org/keys/nginx_signing.key | sudo apt-key add -

# Установка
sudo apt update
sudo apt install nginx
```

**Для CentOS/RHEL:**

```bash
# Создание файла репозитория
sudo tee /etc/yum.repos.d/nginx.repo <<EOF
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/\$releasever/\$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
EOF

# Установка
sudo yum install nginx
```

После установки добавьте nginx в автозагрузку:

```bash
sudo systemctl enable nginx
```


## Управление службой Nginx

### Основные команды systemctl

**Проверка статуса службы:**

```bash
sudo systemctl status nginx
```

**Запуск службы:**

```bash
sudo systemctl start nginx
```

**Остановка службы:**

```bash
sudo systemctl stop nginx
```

**Перезапуск службы:**

```bash
sudo systemctl restart nginx
```

**Перезагрузка конфигурации без остановки:**

```bash
sudo systemctl reload nginx
```

**Включение автозагрузки:**

```bash
sudo systemctl enable nginx
```

**Отключение автозагрузки:**

```bash
sudo systemctl disable nginx
```

**Проверка активности службы:**

```bash
sudo systemctl is-active nginx
sudo systemctl is-enabled nginx
```


### Команды управления nginx напрямую

**Проверка синтаксиса конфигурации:**

```bash
sudo nginx -t
```

**Горячая перезагрузка конфигурации:**

```bash
sudo nginx -s reload
```

**Остановка nginx:**

```bash
sudo nginx -s stop    # быстрая остановка
sudo nginx -s quit    # корректная остановка
```

**Проверка версии:**

```bash
nginx -v              # краткая версия
nginx -V              # подробная информация с модулями
```


## Структура файлов и директорий

### Основные директории

**`/etc/nginx/`** — основная директория с файлами настроек:

- **`nginx.conf`** — главный конфигурационный файл
- **`sites-available/`** — конфигурации всех сайтов (Ubuntu/Debian)
- **`sites-enabled/`** — символические ссылки на активные сайты (Ubuntu/Debian)
- **`conf.d/`** — дополнительные конфигурационные файлы (CentOS/RHEL)
- **`snippets/`** — переиспользуемые фрагменты конфигурации
- **`modules-enabled/`** — подключаемые модули

**`/var/www/html/`** — корневая директория для веб-файлов по умолчанию

**`/var/log/nginx/`** — директория с логами:

- **`access.log`** — логи доступа к серверу
- **`error.log`** — логи ошибок сервера[^3][^1]


## Структура конфигурации

### Основной файл nginx.conf

Главный конфигурационный файл имеет иерархическую структуру контекстов:

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 768;
}

http {
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Логирование
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    # Включение конфигураций сайтов
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```


### Контексты конфигурации

**Основные контексты:**

- **main** — глобальные настройки nginx
- **events** — настройки обработки соединений
- **http** — настройки HTTP-сервера
- **server** — настройки виртуального хоста
- **location** — настройки для конкретных URI[^4][^5]


## Настройка виртуальных хостов

### Создание конфигурации сайта

**На Ubuntu/Debian:**

```bash
sudo nano /etc/nginx/sites-available/example.com
```

**На CentOS/RHEL:**

```bash
sudo nano /etc/nginx/conf.d/example.com.conf
```


### Базовая конфигурация виртуального хоста

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name example.com www.example.com;
    root /var/www/example.com/html;
    index index.html index.htm index.nginx-debian.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Логи для конкретного сайта
    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;
}
```


### Активация сайта (Ubuntu/Debian)

Создание символической ссылки:

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

Удаление дефолтной конфигурации:

```bash
sudo rm /etc/nginx/sites-enabled/default
```


## Настройка обратного прокси

### Базовая настройка прокси

```nginx
upstream backend {
    server 127.0.0.1:8080;
    server 127.0.0.1:8081 backup;
}

server {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Таймауты
        proxy_connect_timeout 300s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }
}
```


### Настройка для Node.js/Express приложения

```nginx
server {
    listen 80;
    server_name app.example.com;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```


## SSL/TLS настройка

### Конфигурация с SSL

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    
    server_name example.com www.example.com;
    
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    
    # Современные SSL настройки
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    
    # Безопасность
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    
    root /var/www/example.com/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# Редирект с HTTP на HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}
```


## Полезные директивы и настройки

### Ограничение размера файлов

```nginx
client_max_body_size 50m;  # максимальный размер загружаемого файла
```


### Сжатие содержимого

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types
    text/plain
    text/css
    text/xml
    text/javascript
    application/javascript
    application/json
    application/xml+rss;
```


### Кэширование статики

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```


### Блокировка по IP

```nginx
location / {
    deny 192.168.1.100;
    allow 192.168.1.0/24;
    deny all;
}
```


## Тестирование и отладка

### Проверка конфигурации

```bash
sudo nginx -t                    # тест синтаксиса
sudo nginx -T                    # показать всю конфигурацию
sudo nginx -T | grep -E "error|warn"  # поиск ошибок
```


### Просмотр логов

```bash
sudo tail -f /var/log/nginx/access.log    # мониторинг доступа
sudo tail -f /var/log/nginx/error.log     # мониторинг ошибок
journalctl -u nginx -f                    # системные логи службы
```


### Анализ производительности

```bash
nginx -V 2>&1 | grep -o with-http_stub_status_module  # проверка модуля статистики
```

Добавление в конфигурацию для мониторинга:

```nginx
location /nginx_status {
    stub_status on;
    allow 127.0.0.1;
    deny all;
}
```

После внесения любых изменений в конфигурацию обязательно проверяйте синтаксис командой `nginx -t` и выполняйте горячую перезагрузку командой `systemctl reload nginx` для применения настроек без прерывания обслуживания.[^2][^6][^4]
<span style="display:none">[^10][^11][^12][^13][^14][^15][^16][^17][^18][^19][^20][^21][^22][^23][^24][^25][^26][^27][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://timeweb.cloud/tutorials/ubuntu/kak-ustanovit-nginx-na-ubuntu

[^2]: https://selectel.ru/blog/install-nginx/

[^3]: https://help.sweb.ru/chto-takoe-nginx_1371.html

[^4]: https://firstvds.ru/technology/ustanovka-i-nastroyka-nginx

[^5]: https://platformv.sbertech.ru/docs/public/SLO/9.6.0/common/documents/administration-guide/nginx-configuration.html

[^6]: https://itsm365.com/smp/Content/admin_instal/nginx.htm?TocPath=%D0%90%D0%B4%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D1%80%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5+inHouse%7C%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D0%BE%D0%B3%D0%BE+%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0%7C%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0+%D0%B8+%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0+nginx%7C_____1

[^7]: https://nginx.org/ru/docs/beginners_guide.html

[^8]: https://wiki.merionet.ru/articles/ustanovka-nginx-v-linux

[^9]: https://kb.comindware.ru/article/nginx-ustanovka-i-nastrojka-kratkoe-rukovodstvo-2096.html

[^10]: https://skillbox.ru/media/code/server-nginx-kak-on-rabotaet-i-kak-ego-nastroit/

[^11]: https://redos.red-soft.ru/base/redos-7_3/7_3-network/7_3-sett-web-servers/7_3-nginx-install/

[^12]: https://serveradmin.ru/ustanovka-i-nastrojka-nginx/

[^13]: https://www.8host.com/blog/struktura-i-konteksty-konfiguracionnogo-fajla-nginx/

[^14]: https://timeweb.cloud/docs/unix-guides/service-management-in-systemd

[^15]: https://linuxcookbook.ru/articles/komanda-systemctl

[^16]: https://www.reg.ru/web-tools/nginx-config-generator

[^17]: https://rwsite.ru/systemd-osnovnye-komandy/

[^18]: https://doka.guide/tools/nginx-web-server/

[^19]: https://jino.ru/spravka/articles/systemctl.html

[^20]: https://docs.plesk.com/ru-RU/onyx/administrator-guide/вебсерверы/вебсерверы-apache-и-nginx-linux/файлы-конфигурации-apache-и-nginx.68678/

[^21]: https://blog.sedicomm.com/2019/06/06/10-naibolee-chasto-ispolzuemyh-komand-upravleniya-nginx-kotorye-dolzhen-znat-kazhdyj-administrator-linux/

[^22]: https://1cloud.ru/blog/nginx_work_and_setup

[^23]: https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units-ru

[^24]: https://alexhost.com/ru/faq/kak-upravlyat-nginx-s-pomoshhyu-zapuska-ostanovki-i-perezapuska/

[^25]: https://arenda-server.cloud/blog/kak-ispolzovat-systemctl-dlja-upravlenija-sluzhbami-i-junitami-systemd/

[^26]: https://procloud.ru/blog/cases/kak-ispolzovat-systemctl-dlya-upravleniya-sluzhbami-i-blokami-systemd/

[^27]: https://datacheap.ru/about/blog/kak-perezapustit-nginx/

