---
updated: 26.09.2025
created: 26.09.2025
---

# tracepath \& traceroute - трассировка сетевых маршрутов

Tracepath и traceroute — это две ключевые утилиты для диагностики сетевых маршрутов в Linux, которые позволяют отслеживать путь пакетов от источника до назначения и выявлять проблемы в сетевой инфраструктуре.[^1][^2]

## Принцип работы

Обе утилиты работают по одному фундаментальному принципу:

1. Отправляют пакеты с постепенно увеличивающимся значением TTL (Time To Live)
2. Каждый промежуточный маршрутизатор декрементирует TTL на единицу
3. Когда TTL достигает нуля, маршрутизатор отправляет ICMP сообщение "Time Exceeded" обратно к источнику
4. Получив такое сообщение, утилита фиксирует адрес промежуточного узла
5. Процесс повторяется с увеличенным TTL до достижения целевого узла[^4]

## Основные различия

### Привилегии пользователя

**Tracepath:**

- Не требует прав суперпользователя для выполнения
- Может быть запущен любым пользователем системы
- Более безопасен для использования обычными пользователями[^6][^1]

**Traceroute:**

- Некоторые опции требуют прав суперпользователя (root)
- Работает с сырыми сетевыми пакетами
- Для полного функционала необходимо запускать с sudo


### Функциональность и опции

**Tracepath:**

- Ограниченный набор опций
- Автоматически отображает MTU (Maximum Transmission Unit) для каждого участка маршрута
- Простой в использовании для базовой диагностики
- Особенно полезен для диагностики проблем с фрагментацией пакетов[^2]

**Traceroute:**

- Широкий набор настраиваемых параметров
- Поддержка различных протоколов (UDP, ICMP, TCP)
- Возможность выбора типа пакетов для трассировки
- Больше возможностей для детального анализа[^1]


### Протоколы передачи

**Tracepath:**

```bash
tracepath google.com               # использует UDP пакеты
```

**Traceroute:**

```bash
traceroute google.com              # UDP по умолчанию
traceroute -I google.com           # ICMP пакеты
traceroute -T google.com           # TCP пакеты
```


## Практические примеры

### Базовое использование tracepath

```bash
tracepath 8.8.8.8                 # трассировка до Google DNS
tracepath ya.ru                   # трассировка до домена
```

Типичный вывод tracepath:

```
1?: [LOCALHOST]                      pmtu 1500
1:  192.168.1.1                                          0.849ms 
2:  10.0.0.1                                            15.234ms 
3:  203.0.113.1                                         25.678ms 
4:  8.8.8.8                                             50.123ms reached
```


### Базовое использование traceroute

```bash
traceroute google.com              # стандартная трассировка
traceroute -n google.com           # без разрешения DNS имен
traceroute -m 15 google.com        # максимум 15 хопов
```


### Расширенные возможности traceroute

```bash
# ICMP трассировка (часто проходит лучше чем UDP)
traceroute -I google.com

# TCP трассировка на конкретный порт
traceroute -T -p 80 google.com

# Увеличение количества проб на каждый хоп
traceroute -q 5 google.com

# Установка размера пакета
traceroute -s 1400 google.com
```


## Анализ результатов

### Интерпретация вывода tracepath

Tracepath показывает:

- Номер хопа
- IP-адрес и DNS имя узла (если доступно)
- Время отклика (RTT)
- PMTU (Path MTU) - максимальный размер пакета без фрагментации
- Асимметричные маршруты (если обнаружены)


### Интерпретация вывода traceroute

Traceroute отображает:

- Номер хопа
- IP-адрес и DNS имя узла
- Три измерения времени отклика для каждого хопа
- Звездочки (*) при отсутствии ответа


## Диагностика сетевых проблем

### Выявление проблемных участков

```bash
# Поиск узлов с высокими задержками
traceroute -n target.com | grep -E '[0-9]+ms'

# Сравнение маршрутов через разные протоколы
traceroute target.com
traceroute -I target.com
```


### Анализ MTU проблем

```bash
# tracepath автоматически показывает MTU
tracepath target.com

# traceroute с разными размерами пакетов
traceroute -s 1500 target.com
traceroute -s 1400 target.com
```


### Обход блокировок

Многие сетевые администраторы блокируют UDP или ICMP трафик. В таких случаях:

```bash
# Если UDP блокируется
traceroute -I target.com           # попробовать ICMP

# Если ICMP блокируется  
traceroute -T -p 80 target.com     # попробовать TCP на порт 80
traceroute -T -p 443 target.com    # попробовать TCP на порт 443
```


## Автоматизация и скрипты

### Скрипт сравнения маршрутов

```bash
#!/bin/bash
TARGET="$1"

echo "=== UDP трассировка ==="
traceroute "$TARGET"

echo "=== ICMP трассировка ==="
traceroute -I "$TARGET"

echo "=== tracepath с MTU ==="
tracepath "$TARGET"
```


### Мониторинг изменений маршрута

```bash
#!/bin/bash
TARGET="google.com"
LOGFILE="/var/log/route-monitoring.log"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    ROUTE=$(traceroute -n "$TARGET" 2>/dev/null | grep -E "^ *[0-9]+" | wc -l)
    echo "$TIMESTAMP - Хопов до $TARGET: $ROUTE" >> "$LOGFILE"
    sleep 3600  # каждый час
done
```


## Выбор подходящего инструмента

**Используйте tracepath когда:**

- Нужна быстрая диагностика без привилегий root
- Важна информация о MTU на маршруте
- Требуется простое решение для базовых задач
- Диагностируете проблемы с фрагментацией пакетов

**Используйте traceroute когда:**

- Нужна максимальная гибкость в настройках
- Требуется работа с разными протоколами
- Выполняете детальный анализ сетевых проблем
- Необходимо обойти сетевые ограничения

В практической работе чаще всего используется команда `traceroute -I` для универсальности, поскольку ICMP трафик обычно проходит успешнее UDP. Для специфических задач анализа MTU незаменим tracepath, который предоставляет эту информацию автоматически.
<span style="display:none">[^3][^5][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://itsecforu.ru/2021/12/09/🖧-tracepath-и-traceroute-в-чем-разница/

[^2]: https://set-os.ru/traceroute-tracert-i-tracepath/

[^3]: https://forum.altlinux.org/index.php?topic=14609.0

[^4]: https://habr.com/ru/articles/281272/

[^5]: https://ru.ruodiantong.com/c1020148/d1020157/202210/1020130255.html

[^6]: https://www.opennet.ru/man.shtml?topic=tracepath\&category=8\&russian=0

[^7]: https://itsecforu.ru/2021/12/09/🖧-tracepath-и-traceroute-в-чем-разница/tracepath/

[^8]: https://www.redhat.com/en/blog/traceroute-tracepath-network-troubleshooting

[^9]: https://62yun.ru/blog/article/linux-network-tracing-traceroute-tracepath-mtr

