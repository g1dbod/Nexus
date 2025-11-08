---
updated: 27.09.2025
created: 26.09.2025
---

# Systemctl - управление службами в systemd

Systemctl — это основной инструмент командной строки для управления системой инициализации systemd, которая используется в современных дистрибутивах Linux. Systemd заменила традиционные системы инициализации (SysV init) и предоставляет более быстрый запуск системы, параллельное выполнение служб и расширенные возможности управления.[^1][^2]

## Основы systemd и systemctl

### Что такое systemd

Systemd — это система инициализации и системный менеджер, который:

- Запускается первым после загрузки ядра Linux (PID 1)
- Инициализирует все системные компоненты
- Управляет службами, сокетами, устройствами и другими ресурсами
- Контролирует состояние системы в течение всего времени работы


### Концепция Unit'ов

Systemd работает с концепцией "единиц" (units) — ресурсов, которыми может управлять система:


| Тип Unit | Расширение | Описание |
| :-- | :-- | :-- |
| Service | .service | Системные службы и демоны |
| Target | .target | Группы единиц для достижения определенного состояния |
| Socket | .socket | Сокеты межпроцессного взаимодействия |
| Device | .device | Устройства, распознаваемые ядром |
| Mount | .mount | Точки монтирования файловых систем |
| Timer | .timer | Планировщик задач (аналог cron) |
| Path | .path | Мониторинг файлов и каталогов |

## Основные команды systemctl

### Синтаксис команды

```bash
systemctl [команда] [имя-службы]
```

Большинство команд требуют привилегий суперпользователя, поэтому используется `sudo`.

### Управление состоянием служб

**Запуск служб:**

```bash
sudo systemctl start nginx        # запуск службы
sudo systemctl start nginx.service # полное имя с расширением
```

**Остановка служб:**

```bash
sudo systemctl stop nginx         # остановка службы
sudo systemctl kill nginx         # принудительная остановка
```

**Перезапуск служб:**

```bash
sudo systemctl restart nginx      # полный перезапуск (stop + start)
sudo systemctl try-restart nginx  # перезапуск только если служба запущена
```

**Перезагрузка конфигурации:**

```bash
sudo systemctl reload nginx       # перезагрузка конфигурации без перезапуска
sudo systemctl reload-or-restart nginx # reload или restart если reload недоступен
```


### Проверка состояния служб

**Статус конкретной службы:**

```bash
systemctl status nginx            # подробная информация о службе
systemctl is-active nginx         # проверка активности (active/inactive)
systemctl is-enabled nginx        # проверка автозагрузки (enabled/disabled)
systemctl is-failed nginx         # проверка на ошибки (failed/not-failed)
```

**Пример вывода команды status:**

```
● nginx.service - A high performance web server and a reverse proxy server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Mon 2025-09-26 22:14:15 MSK; 2h 45min ago
     Docs: man:nginx(8)
 Main PID: 12345 (nginx)
    Tasks: 5 (limit: 4915)
   Memory: 8.2M
   CGroup: /system.slice/nginx.service
           ├─12345 nginx: master process /usr/sbin/nginx -g daemon off;
           └─12346 nginx: worker process
```


## Управление автозагрузкой

### Включение и отключение автозагрузки

**Включение службы в автозагрузку:**

```bash
sudo systemctl enable nginx       # включить автозапуск при загрузке системы
sudo systemctl enable --now nginx # включить автозапуск и сразу запустить
```

**Отключение автозагрузки:**

```bash
sudo systemctl disable nginx      # отключить автозапуск
sudo systemctl disable --now nginx # отключить автозапуск и остановить службу
```

**Маскирование служб:**

```bash
sudo systemctl mask nginx         # полный запрет запуска службы
sudo systemctl unmask nginx       # снятие запрета
```

Маскирование создает символическую ссылку на `/dev/null`, что делает невозможным запуск службы любыми способами.

## Просмотр служб и их состояний

### Список служб

**Все активные единицы:**

```bash
systemctl list-units              # все активные единицы
systemctl list-units --all        # все единицы (включая неактивные)
```

**Только службы:**

```bash
systemctl list-units --type=service           # все службы
systemctl list-units --type=service --all     # все службы (включая остановленные)
systemctl list-units --type=service --state=running # только запущенные службы
```

**Файлы единиц:**

```bash
systemctl list-unit-files          # все unit файлы
systemctl list-unit-files --type=service # только service файлы
```


### Фильтрация по состояниям

Доступные состояния для фильтрации:

- `active` — активные службы
- `inactive` — неактивные службы
- `running` — запущенные службы
- `dead` — мертвые службы
- `exited` — завершенные службы
- `failed` — службы с ошибками
- `listening` — прослушивающие сокеты

```bash
systemctl list-units --type=service --state=failed    # службы с ошибками
systemctl list-units --type=service --state=active    # активные службы
```


## Работа с логами

### Просмотр логов служб

```bash
journalctl -u nginx                # логи конкретной службы
journalctl -u nginx -f             # следить за логами в реальном времени
journalctl -u nginx --since today  # логи за сегодня
journalctl -u nginx --since "2025-09-26 10:00:00" # логи с определенного времени
journalctl -u nginx -n 50          # последние 50 записей
journalctl -u nginx --no-pager     # вывод без пейджера
```


### Приоритеты логов

```bash
journalctl -u nginx -p err          # только ошибки
journalctl -u nginx -p warning      # предупреждения и выше
journalctl -u nginx -p info         # информационные сообщения и выше
```


## Управление целями (targets)

### Основные цели системы

**Смена уровня выполнения:**

```bash
systemctl isolate multi-user.target    # консольный режим (аналог runlevel 3)
systemctl isolate graphical.target     # графический режим (аналог runlevel 5)
systemctl isolate rescue.target        # режим восстановления
```

**Управление питанием:**

```bash
systemctl poweroff                      # выключение системы
systemctl reboot                        # перезагрузка системы
systemctl suspend                       # перевод в режим сна
systemctl hibernate                     # режим гибернации
```

**Проверка текущей цели:**

```bash
systemctl get-default                   # цель по умолчанию
systemctl list-units --type=target     # активные цели
```


## Создание и редактирование служб

### Расположение unit файлов

**Системные файлы:** `/lib/systemd/system/` или `/usr/lib/systemd/system/`
**Пользовательские файлы:** `/etc/systemd/system/`
**Пользовательские переопределения:** `/etc/systemd/system/служба.service.d/`

### Создание пользовательской службы

```bash
sudo nano /etc/systemd/system/myapp.service
```

**Базовая структура service файла:**

```ini
[Unit]
Description=My Custom Application
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=myuser
Group=mygroup
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/myapp
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**После создания службы:**

```bash
sudo systemctl daemon-reload           # перечитать конфигурацию
sudo systemctl enable myapp.service    # включить службу
sudo systemctl start myapp.service     # запустить службу
```


### Редактирование существующих служб

```bash
sudo systemctl edit nginx              # создать override файл
sudo systemctl edit --full nginx       # редактировать полную копию
```

Команда `edit` создает файл `/etc/systemd/system/nginx.service.d/override.conf`, который переопределяет настройки основного файла службы.

## Диагностика и отладка

### Проверка конфигурации

```bash
systemd-analyze                         # время загрузки системы
systemd-analyze blame                   # службы по времени загрузки
systemd-analyze critical-chain          # критический путь загрузки
systemd-analyze verify nginx.service    # проверка синтаксиса unit файла
```


### Диагностика проблемных служб

```bash
systemctl list-units --failed          # список проваленных служб
systemctl status service-name          # подробный статус проблемной службы
journalctl -u service-name -n 100      # последние 100 записей логов
systemctl cat service-name             # содержимое unit файла
```


### Зависимости служб

```bash
systemctl list-dependencies nginx      # зависимости службы
systemctl list-dependencies --reverse nginx # кто зависит от службы
```


## Практические примеры

### Управление веб-сервером

```bash
# Установка и запуск nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx

# Перезагрузка после изменения конфигурации
sudo systemctl reload nginx

# Проверка логов
journalctl -u nginx -f
```


### Управление базой данных

```bash
# Запуск MySQL/MariaDB
sudo systemctl start mariadb
sudo systemctl enable mariadb

# Проверка состояния
systemctl is-active mariadb
systemctl is-enabled mariadb

# Остановка для обслуживания
sudo systemctl stop mariadb
```


### Управление SSH

```bash
# Перезапуск SSH после изменения конфигурации
sudo systemctl restart sshd

# Проверка статуса и портов
systemctl status sshd
ss -tulpn | grep :22
```


## Системные команды

### Управление демоном systemd

```bash
sudo systemctl daemon-reload           # перечитать все unit файлы
sudo systemctl daemon-reexec           # перезапустить systemd
```


### Сброс состояния

```bash
sudo systemctl reset-failed            # сброс состояния "failed" для всех служб
sudo systemctl reset-failed nginx      # сброс состояния для конкретной службы
```

Systemctl является мощным инструментом управления современными Linux-системами, предоставляя централизованный интерфейс для контроля всех аспектов работы служб и системы в целом. Понимание его возможностей критично для эффективного администрирования серверов.[^4][^5]
<span style="display:none">[^10][^3][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://pingvinus.ru/note/services-systemctl

[^2]: https://timeweb.cloud/tutorials/linux/kak-ispolzovat-systemctl-dlya-upravleniya-sluzhbami-systemd

[^3]: https://jino.ru/spravka/articles/systemctl.html

[^4]: https://itshaman.ru/articles/1099/primery-upravleniya-sluzhbami-v-linux-s-pomoshchyu-systemctl

[^5]: https://www.ispmanager.ru/knowledge-base/rabota-s-systemctl-i-journalctl-v-linux

[^6]: https://timeweb.cloud/docs/unix-guides/service-management-in-systemd

[^7]: https://ava.hosting/ru/faq/systemctl-commands-restart-reload-and-stop-services-in-linux/

[^8]: https://wiki.merionet.ru/articles/kak-zapustit-ostanovit-i-perezapustit-servisy-v-linux

[^9]: https://procloud.ru/blog/cases/kak-ispolzovat-systemctl-dlya-upravleniya-sluzhbami-i-blokami-systemd/

[^10]: https://docs.altlinux.org/ru-RU/archive/7.0.5/html/school-server/ch52s03.html

