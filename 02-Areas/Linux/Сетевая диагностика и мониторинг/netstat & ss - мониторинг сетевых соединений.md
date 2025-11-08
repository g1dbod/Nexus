---
updated: 03.10.2025
created: 26.09.2025
---
# netstat & ss - мониторинг сетевых соединений

Netstat и ss — это две ключевые утилиты для мониторинга сетевых соединений и статистики сокетов в Linux. Ss является современной заменой netstat, предлагая улучшенную производительность и расширенные возможности анализа сетевых подключений.[^1][^7]

## Основные различия между netstat и ss

### Принцип работы и архитектура

**Netstat** — классическая утилита, которая:

- Сканирует всю директорию `/proc` для получения информации о сетевых соединениях
- Читает содержимое специальных файлов ядра (например, `/proc/net/tcp`)
- Парсит эти файлы и представляет информацию в удобном виде
- Считается устаревшим инструментом в современных дистрибутивах[^6][^7]

**SS (Socket Statistics)** — современный инструмент, который:

- Напрямую обращается к netlink-сокетам ядра
- Построен на базе отдельной подсистемы без сканирования `/proc`
- Получает информацию быстрее и без лишних накладных расходов
- Предоставляет больше деталей о состоянии TCP-соединений[^1][^6]


### Производительность и ресурсы

**Сравнение скорости:**

- SS работает значительно быстрее netstat, особенно на системах с большим количеством соединений
- SS потребляет меньше системных ресурсов
- SS более эффективно обрабатывает системы с тысячами активных соединений[^4][^1]


## Установка утилит

### Netstat (пакет net-tools)

```bash
# Ubuntu/Debian
sudo apt install net-tools

# CentOS/RHEL
sudo yum install net-tools     # CentOS 7
sudo dnf install net-tools     # CentOS 8+
```


### SS (входит в iproute2)

```bash
# Проверка наличия (обычно уже установлен)
which ss

# Если не установлен в Ubuntu/Debian
sudo apt install iproute2

# CentOS/RHEL
sudo yum install iproute        # CentOS 7
sudo dnf install iproute2       # CentOS 8+
```


## Основные команды и их эквиваленты

### Таблица соответствия команд

| Функция | Netstat | SS |
| :-- | :-- | :-- |
| Все соединения | `netstat -a` | `ss` |
| TCP соединения | `netstat -t` | `ss -t` |
| UDP соединения | `netstat -u` | `ss -u` |
| Прослушивающие порты | `netstat -l` | `ss -l` |
| Информация о процессах | `netstat -p` | `ss -p` |
| Числовой вывод | `netstat -n` | `ss -n` |
| Все прослушивающие порты | `netstat -tulpn` | `ss -tulpn` |
| Статистика протоколов | `netstat -s` | `ss -s` |

### Популярные комбинации параметров

```bash
# Netstat - самая используемая команда
netstat -tulpn                 # все TCP/UDP порты с процессами в числовом виде

# SS - эквивалент
ss -tulpn                      # то же самое, но быстрее
```


## Практические примеры использования

### Базовые команды netstat

```bash
# Все активные соединения
netstat -a

# Только прослушивающие TCP порты
netstat -tln

# TCP соединения с информацией о процессах
netstat -tlp

# Поиск процесса на конкретном порту
netstat -tlnp | grep :80

# Статистика сетевых протоколов
netstat -s
```


### Базовые команды ss

```bash
# Все сокеты
ss

# Только прослушивающие TCP сокеты
ss -tln

# TCP соединения с процессами
ss -tlp

# Поиск процесса на порту 80
ss -tlnp | grep :80

# Статистика протоколов
ss -s
```


## Расширенные возможности ss

### Фильтрация по состояниям

```bash
# Соединения в состоянии ESTABLISHED
ss state established

# Соединения в состоянии LISTENING
ss state listening

# Все состояния кроме LISTENING
ss state all exclude listening

# Комбинирование состояний
ss state connected
```


### Фильтрация по адресам и портам

```bash
# Соединения на конкретном порту
ss sport = :80
ss dport = :443

# Соединения с конкретным адресом
ss dst 192.168.1.100

# Соединения в определенной подсети
ss src 192.168.1.0/24
```


### Расширенная информация

```bash
# Информация о таймерах TCP
ss -o

# Расширенная информация о сокетах
ss -e

# Внутренняя информация TCP
ss -i

# Информация об использовании памяти
ss -m
```


## Анализ сетевых соединений

### Поиск проблемных соединений

```bash
# Большое количество соединений TIME_WAIT
ss state time-wait | wc -l
netstat -an | grep TIME_WAIT | wc -l

# Соединения с определенным хостом
ss dst 8.8.8.8
netstat -an | grep 8.8.8.8

# Топ процессов по количеству соединений (netstat)
netstat -tulpn | awk '{print $7}' | sort | uniq -c | sort -nr

# То же самое с ss
ss -p | grep -o 'pid=[0-9]*' | sort | uniq -c | sort -nr
```


### Мониторинг веб-серверов

```bash
# Соединения к веб-серверу
ss -t dst :80
ss -t dst :443

# Количество соединений к nginx/apache
ss -p | grep nginx | wc -l
netstat -p | grep httpd | wc -l
```


## Диагностика проблем производительности

### Анализ состояний TCP

```bash
# Распределение состояний TCP соединений (ss)
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c

# То же самое с netstat
netstat -tan | awk 'NR>2 {print $6}' | sort | uniq -c
```


### Мониторинг использования портов

```bash
# Самые активные порты (ss)
ss -tan | awk 'NR>1 {split($4,a,":"); print a[length(a)]}' | sort | uniq -c | sort -nr

# Процессы, использующие больше всего сокетов
ss -p | grep -o 'users:(("[^"]*"' | sort | uniq -c | sort -nr
```


## Автоматизация и скрипты

### Скрипт мониторинга сетевой активности

```bash
#!/bin/bash
LOG_FILE="/var/log/network-monitoring.log"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    
    # Общее количество соединений
    TOTAL_CONN=$(ss -tan | wc -l)
    
    # Соединения в состоянии ESTABLISHED
    ESTABLISHED=$(ss state established | wc -l)
    
    # Соединения в состоянии TIME_WAIT
    TIME_WAIT=$(ss state time-wait | wc -l)
    
    echo "$TIMESTAMP - Total: $TOTAL_CONN, Established: $ESTABLISHED, Time-Wait: $TIME_WAIT" >> "$LOG_FILE"
    
    sleep 60
done
```


### Скрипт совместимости

```bash
#!/bin/bash
# Универсальный скрипт с проверкой доступности утилит

if command -v ss >/dev/null 2>&1; then
    echo "Используем ss для анализа сети"
    ss -tulpn | grep LISTEN
elif command -v netstat >/dev/null 2>&1; then
    echo "Используем netstat для анализа сети"
    netstat -tulpn | grep LISTEN
else
    echo "Ни ss, ни netstat не найдены в системе"
    exit 1
fi
```


## Рекомендации по выбору утилиты

### Когда использовать netstat

- Работа на старых дистрибутивах Linux где ss недоступен
- Совместимость со старыми скриптами и документацией
- Привычка к синтаксису netstat и нежелание переучиваться
- Базовые задачи мониторинга на системах с небольшой нагрузкой[^4]


### Когда использовать ss

- Высоконагруженные системы с большим количеством соединений
- Необходимость в детальном анализе состояний сокетов
- Создание новых скриптов мониторинга
- Продвинутая фильтрация и анализ сетевого трафика
- Современные дистрибутивы Linux[^8][^9]

Ss является предпочтительным выбором для современных Linux-систем благодаря своей производительности, богатому функционалу и активной поддержке разработчиками. Netstat остается полезным инструментом для обратной совместимости и базовых задач диагностики.[^7]
<span style="display:none">[^10][^2][^3][^5]</span>

<div align="center">⁂</div>

[^1]: https://blog.sedicomm.com/2018/03/28/komanda-ss-s-primerami-otobrazhenie-informatsii-o-seti-sokete-tcp-udp-v-linux/

[^2]: https://habr.com/ru/companies/ruvds/articles/346744/

[^3]: https://www.andreyus.com/netstat-i-analogi/

[^4]: https://alexhost.com/ru/faq/proverka-otkrytyh-i-proslushivaemyh-portov-v-linux-s-pomoshhyu-netstat-i-ss/

[^5]: https://go.lightnode.com/ru/tech/linux-netstat-command

[^6]: https://www.itworkroom.com/util-ss-linux/

[^7]: https://arenda-server.cloud/blog/izuchenie-netstat-i-ss-prosmotr-soketov-seti-v-linux/

[^8]: https://ligtech.ru/commands/using-netstat-ss-and-netcat-utilities-for-network-diagnostics-and-management/

[^9]: https://statuser.cloud/blog/utilita-ss-sovremennaya-alternativa-netstat

[^10]: https://redos.red-soft.ru/base/redos-7_3/7_3-network/7_3-mon-network/7_3-ss/

