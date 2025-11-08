<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Apache HTTP Server - веб-сервер

*Возможно, имелся в виду Apache HTTP Server, поскольку утилиты "apatch" не существует. Если нужна информация о другом инструменте, уточните название.*

Apache HTTP Server (часто называемый просто Apache) — это свободный кроссплатформенный веб-сервер с открытым исходным кодом, который является одним из самых популярных веб-серверов в мире.[^1][^5]

## Что такое Apache

Apache — это программное обеспечение, которое устанавливается на сервер для создания веб-сервера. Его название происходит от шуточного "a patchy server" (сервер с заплатками), поскольку изначально он создавался как набор патчей для популярного в то время сервера NCSA HTTPd.[^5][^1]

### Основные функции Apache

- Обработка HTTP-запросов от клиентов
- Доставка статических и динамических веб-страниц
- Поддержка множества языков программирования (PHP, Python, Perl, Ruby)
- Управление виртуальными хостами
- Обеспечение безопасности и контроля доступа


## Установка Apache

### Установка в Ubuntu/Debian

```bash
sudo apt update
sudo apt install apache2
sudo systemctl enable apache2
sudo systemctl start apache2
```


### Установка в CentOS/RHEL

```bash
sudo yum install httpd          # CentOS 7
sudo dnf install httpd          # CentOS 8+
sudo systemctl enable httpd
sudo systemctl start httpd
```


### Проверка установки

```bash
systemctl status apache2       # Ubuntu/Debian
systemctl status httpd         # CentOS/RHEL
```


## Структура файлов Apache

### Основные директории

**В Ubuntu/Debian:**

- `/etc/apache2/` — основная директория конфигурации
- `/etc/apache2/apache2.conf` — главный файл конфигурации
- `/etc/apache2/sites-available/` — доступные сайты
- `/etc/apache2/sites-enabled/` — активные сайты
- `/var/www/html/` — корневая директория веб-файлов
- `/var/log/apache2/` — логи сервера

**В CentOS/RHEL:**

- `/etc/httpd/` — основная директория конфигурации
- `/etc/httpd/conf/httpd.conf` — главный файл конфигурации
- `/etc/httpd/conf.d/` — дополнительные конфигурации
- `/var/www/html/` — корневая директория веб-файлов
- `/var/log/httpd/` — логи сервера


## Управление Apache

### Основные команды systemctl

```bash
# Ubuntu/Debian
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2
sudo systemctl status apache2

# CentOS/RHEL
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl status httpd
```


### Проверка синтаксиса конфигурации

```bash
# Ubuntu/Debian
sudo apache2ctl configtest

# CentOS/RHEL
sudo httpd -t
```


## Конфигурация Apache

### Основной файл конфигурации

Главный файл конфигурации содержит базовые настройки сервера:

```apache
# Основные настройки сервера
ServerRoot "/etc/apache2"
PidFile ${APACHE_PID_FILE}
Timeout 300
KeepAlive On
MaxKeepAliveRequests 100
KeepAliveTimeout 5

# Настройки MPM (Multi-Processing Module)
<IfModule mpm_prefork_module>
    StartServers 5
    MinSpareServers 5
    MaxSpareServers 10
    MaxRequestWorkers 150
    MaxConnectionsPerChild 0
</IfModule>

# Загрузка модулей
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule ssl_module modules/mod_ssl.so
```


### Создание виртуального хоста

**В Ubuntu/Debian:**

```bash
sudo nano /etc/apache2/sites-available/example.com.conf
```

**Конфигурация виртуального хоста:**

```apache
<VirtualHost *:80>
    ServerAdmin admin@example.com
    ServerName example.com
    ServerAlias www.example.com
    DocumentRoot /var/www/example.com/html
    
    ErrorLog ${APACHE_LOG_DIR}/example.com_error.log
    CustomLog ${APACHE_LOG_DIR}/example.com_access.log combined
    
    <Directory /var/www/example.com/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```


### Активация сайта

**В Ubuntu/Debian:**

```bash
sudo a2ensite example.com.conf
sudo systemctl reload apache2
```

**В CentOS/RHEL:**
Создать файл в `/etc/httpd/conf.d/example.com.conf` и перезапустить httpd.

## Модули Apache

### Управление модулями

**В Ubuntu/Debian:**

```bash
sudo a2enmod rewrite          # включить модуль
sudo a2dismod rewrite         # отключить модуль
sudo a2enmod ssl              # включить SSL
```

**В CentOS/RHEL:**
Модули загружаются через директивы `LoadModule` в конфигурационных файлах.

### Популярные модули

- **mod_rewrite** — переписывание URL
- **mod_ssl** — поддержка HTTPS
- **mod_php** — поддержка PHP
- **mod_deflate** — сжатие содержимого
- **mod_headers** — управление HTTP заголовками


## Настройка HTTPS

### Включение SSL модуля

```bash
# Ubuntu/Debian
sudo a2enmod ssl
sudo a2ensite default-ssl
sudo systemctl reload apache2
```


### Конфигурация SSL виртуального хоста

```apache
<VirtualHost *:443>
    ServerName example.com
    DocumentRoot /var/www/example.com/html
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/example.com.key
    
    # Современные SSL настройки
    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
    SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
    SSLHonorCipherOrder off
</VirtualHost>
```


## Настройка .htaccess

Файл `.htaccess` позволяет настраивать поведение Apache на уровне директорий:

```apache
# Переписывание URL
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/$1 [L]

# Кэширование
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
    ExpiresByType image/png "access plus 1 year"
</IfModule>

# Безопасность
<Files ".htaccess">
    Require all denied
</Files>
```


## Мониторинг и логирование

### Просмотр логов

```bash
# Логи доступа
sudo tail -f /var/log/apache2/access.log

# Логи ошибок
sudo tail -f /var/log/apache2/error.log

# Логи конкретного сайта
sudo tail -f /var/log/apache2/example.com_access.log
```


### Статистика производительности

```bash
# Активные соединения
sudo netstat -tulpn | grep :80

# Статус Apache (если включен mod_status)
curl http://localhost/server-status
```


## Оптимизация производительности

### Настройка MPM

```apache
<IfModule mpm_prefork_module>
    StartServers 8
    MinSpareServers 5
    MaxSpareServers 20
    ServerLimit 256
    MaxRequestWorkers 256
    MaxConnectionsPerChild 4000
</IfModule>
```


### Включение сжатия

```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>
```

Apache остается одним из наиболее надежных и гибких веб-серверов, обеспечивающих работу миллионов сайтов по всему миру благодаря своей модульной архитектуре и обширным возможностям конфигурации.
<span style="display:none">[^10][^2][^3][^4][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://ru.wikipedia.org/wiki/Apache_HTTP_Server

[^2]: https://reg.cloud/support/servery-vps/oblachnyye-servery/ustanovka-programmnogo-obespecheniya/chto-takoye-apache

[^3]: https://wiki.merionet.ru/articles/ustanovka-apache-v-linux

[^4]: https://2domains.ru/support/vps-i-servery/shto-takoye-apache

[^5]: https://blog.skillfactory.ru/glossary/apache/

[^6]: https://itglobal.com/ru-ru/company/glossary/apache/

[^7]: https://timeweb.com/ru/blog/authors/viktor-buhteev/articles/chto-takoe-veb-server-apache-i-kak-im-polzovatsya/

[^8]: https://compress.ru/article.aspx?id=18173

[^9]: https://www.nic.ru/help/chto-takoe-apache-i-chem-on-mozhet-byt6-vam-polezen_11047.html

[^10]: https://reg.cloud/blog/chto-takoe-apache-i-gde-on-ispolzuetsya/

