---
updated: 03.10.2025
created: 26.09.2025
---

# dig \& nslookup - диагностика DNS

Dig (Domain Information Groper) и nslookup (Name Server Lookup) — это два основных инструмента командной строки для работы с системой доменных имен (DNS), предназначенные для выполнения DNS-запросов, извлечения различных типов DNS-записей и устранения проблем с DNS.[^4]

## Основные различия между dig и nslookup

### Функциональность и детализация

**Dig** является более современным и функциональным инструментом:

- Предоставляет подробный и всесторонний вывод
- Поддерживает более широкий спектр типов DNS-записей
- Предлагает больше опций и гибкости для продвинутых запросов
- Использует системные библиотеки операционной системы для разрешения имён
- Предпочитается многими сетевыми администраторами за исчерпывающий вывод[^1][^3]

**Nslookup** считается более простым в использовании:

- Обеспечивает менее детализированный вывод по сравнению с dig
- Более удобен для быстрых базовых запросов
- Считается устаревшим инструментом, не обладает некоторыми расширенными функциями
- Не использует системные библиотеки ОС для разрешения имён[^5][^4]


### Важное отличие утилиты host

Следует отметить, что утилита **host** работает напрямую с DNS, в отличие от dig и nslookup, которые также проверяют файл `/etc/hosts`.[^2]

## Установка утилит

### Установка в Linux

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install dnsutils          # содержит dig
sudo apt install bind9-utils       # альтернативный пакет
```

**CentOS/RHEL:**

```bash
sudo yum install bind-utils         # CentOS 7
sudo dnf install bind-utils         # CentOS 8+
```

**Проверка установки:**

```bash
dig -v                             # версия dig
nslookup -version                  # версия nslookup
```


## Команда dig

### Базовый синтаксис

```bash
dig [параметры] [домен] [тип_записи] [@DNS-сервер]
```


### Основные параметры dig

| Параметр | Описание |
| :-- | :-- |
| `+short` | Краткий вывод (только результат) |
| `+trace` | Трассировка DNS-запроса |
| `+noall +answer` | Показать только секцию ответов |
| `+tcp` | Использовать TCP вместо UDP |
| `@сервер` | Указать конкретный DNS-сервер |
| `-x IP` | Обратный DNS-запрос (PTR) |

### Примеры использования dig

**Базовые запросы:**

```bash
dig google.com                     # A-запись домена
dig google.com MX                  # MX-записи (почтовые серверы)
dig google.com NS                  # NS-записи (серверы имён)
dig google.com TXT                 # TXT-записи
dig google.com SOA                 # SOA-запись (Start of Authority)
```

**Краткий вывод:**

```bash
dig +short google.com              # только IP-адрес
dig +short google.com MX           # только MX-записи
```

**Запросы к конкретному DNS-серверу:**

```bash
dig @8.8.8.8 google.com            # запрос через Google DNS
dig @1.1.1.1 google.com            # запрос через Cloudflare DNS
```

**Обратные DNS-запросы:**

```bash
dig -x 8.8.8.8                     # PTR-запись для IP
dig +short -x 142.250.191.14       # обратный запрос с кратким выводом
```

**Трассировка DNS-запроса:**

```bash
dig +trace google.com              # полная трассировка от корневых серверов
```


### Расширенные возможности dig

**Множественные запросы:**

```bash
dig google.com A google.com MX google.com NS
```

**Вывод только определённых секций:**

```bash
dig +noall +answer google.com      # только секция ответов
dig +noall +authority google.com   # только секция полномочий
```

**TCP-запросы:**

```bash
dig +tcp google.com                # принудительное использование TCP
```


## Команда nslookup

### Режимы работы nslookup

Nslookup может работать в двух режимах:

- **Интерактивный режим** — для выполнения нескольких запросов
- **Неинтерактивный режим** — для разовых запросов


### Неинтерактивный режим

```bash
nslookup домен [DNS-сервер]
```

**Примеры:**

```bash
nslookup google.com                # базовый запрос
nslookup google.com 8.8.8.8        # запрос через конкретный сервер
```


### Интерактивный режим

```bash
nslookup                           # вход в интерактивный режим
> google.com                       # запрос домена
> set type=MX                      # установка типа записи
> google.com                       # запрос MX-записей
> server 8.8.8.8                  # смена DNS-сервера
> exit                             # выход из режима
```


### Основные команды интерактивного режима

| Команда | Описание |
| :-- | :-- |
| `set type=A` | Запрос A-записей |
| `set type=MX` | Запрос MX-записей |
| `set type=NS` | Запрос NS-записей |
| `set type=TXT` | Запрос TXT-записей |
| `set type=SOA` | Запрос SOA-записи |
| `set type=PTR` | Обратный DNS-запрос |
| `server IP` | Смена DNS-сервера |
| `help` | Справка по командам |

### Примеры использования nslookup

**Различные типы запросов:**

```bash
nslookup -type=MX google.com       # MX-записи
nslookup -type=NS google.com       # NS-записи
nslookup -type=TXT google.com      # TXT-записи
```

**Обратные DNS-запросы:**

```bash
nslookup 8.8.8.8                  # PTR-запрос для IP
```


## Практические примеры диагностики

### Проверка работы DNS-сервера

```bash
# Проверка через разные DNS-серверы
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com
nslookup example.com 8.8.8.8
```


### Диагностика почтовых настроек

```bash
# Проверка MX-записей
dig +short example.com MX
nslookup -type=MX example.com
```


### Проверка распространения DNS

```bash
# Проверка через разные DNS-серверы
for server in 8.8.8.8 1.1.1.1 208.67.222.222; do
    echo "Сервер: $server"
    dig @$server +short example.com
    echo
done
```


### Анализ делегирования домена

```bash
# Проверка NS-записей
dig +trace example.com
dig example.com NS
nslookup -type=NS example.com
```


## Интерпретация результатов

### Структура вывода dig

```
; <<>> DiG 9.16.1 <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             299     IN      A       142.250.191.14

;; Query time: 15 msec
;; SERVER: 192.168.1.1#53(192.168.1.1)
;; WHEN: Fri Sep 26 22:24:00 MSK 2025
;; MSG SIZE  rcvd: 55
```

**Ключевые элементы:**

- **HEADER** — статус запроса и флаги
- **QUESTION** — что запрашивалось
- **ANSWER** — ответ DNS-сервера
- **Query time** — время ответа
- **SERVER** — использованный DNS-сервер


### Типичные проблемы и их диагностика

**NXDOMAIN (домен не существует):**

```bash
dig nonexistentdomain.com
# status: NXDOMAIN указывает на несуществующий домен
```

**SERVFAIL (ошибка сервера):**

```bash
# Проблемы на стороне DNS-сервера
dig @проблемный-сервер example.com
```

**Timeout (превышение времени ожидания):**

```bash
# Сетевые проблемы или недоступность DNS-сервера
dig +time=5 example.com
```


## Автоматизация DNS-проверок

### Скрипт мониторинга DNS

```bash
#!/bin/bash
DOMAIN="example.com"
DNS_SERVERS=("8.8.8.8" "1.1.1.1" "208.67.222.222")

for server in "${DNS_SERVERS[@]}"; do
    echo "Проверка через $server:"
    RESULT=$(dig @$server +short $DOMAIN)
    if [ -n "$RESULT" ]; then
        echo "Успех: $RESULT"
    else
        echo "Ошибка: нет ответа"
    fi
    echo "---"
done
```


### Мониторинг времени ответа DNS

```bash
#!/bin/bash
DOMAIN="google.com"
LOG_FILE="/var/log/dns-monitoring.log"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    QUERY_TIME=$(dig $DOMAIN | grep "Query time" | awk '{print $4}')
    echo "$TIMESTAMP - DNS query time: ${QUERY_TIME}ms" >> $LOG_FILE
    sleep 300
done
```

Как dig, так и nslookup остаются важными инструментами для диагностики DNS, причём dig предпочтителен для детального анализа и автоматизации, а nslookup удобен для быстрых проверок и интерактивной работы.
<span style="display:none">[^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://ya.ru/neurum/c/tehnologii/q/chem_otlichaetsya_rabota_utilit_nslookup_i_cd07e709

[^2]: https://qna.habr.com/q/249232

[^3]: https://ya.ru/neurum/c/tehnologii/q/v_chem_raznica_mezhdu_instrumentami_nslookup_3fa389ee

[^4]: https://blog.sedicomm.com/2019/11/26/kak-ustanovit-i-ispolzovat-komandy-dig-i-nslookup-v-linux/

[^5]: https://go.lightnode.com/ru/tech/nslookup-command

[^6]: https://forum.altlinux.org/index.php?topic=36199.0

[^7]: https://serverspace.kz/support/help/diagnostika-setevogo-podklyucheniya-ping-arp-traceroute-dig-nslookup/

[^8]: https://help.reg.ru/support/dns-servery-i-nastroyka-zony/nastroyka-resursnykh-zapisey-dns/chto-takoye-nslookup-i-kak-yey-polzovatsya

[^9]: https://serverspace.ru/support/help/diagnostika-setevogo-podklyucheniya-ping-arp-traceroute-dig-nslookup/

