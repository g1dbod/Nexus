---
updated: 11.10.2025
created: 27.09.2025
---

# PostgreSQL - система управления базами данных

PostgreSQL — это мощная объектно-реляционная система управления базами данных (СУБД) с открытым исходным кодом, которая считается одной из самых продвинутых СУБД в мире. PostgreSQL отличается высокой надежностью, расширяемостью и соответствием стандартам SQL.[^7]

## Основные концепции

PostgreSQL использует архитектуру клиент-сервер, где сервер управляет файлами базы данных, принимает соединения от клиентских приложений и выполняет действия с базой данных от имени клиентов. В PostgreSQL используется понятие "кластер базы данных" — набор баз данных, управляемых одним экземпляром работающего сервера.[^7]

## Установка PostgreSQL

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```


### CentOS/RHEL

```bash
sudo yum install postgresql-server postgresql-contrib
sudo postgresql-setup initdb
sudo systemctl enable postgresql
sudo systemctl start postgresql
```


## Структура файлов и директорий

### Основные директории

**Директория данных (PGDATA):**

- Ubuntu/Debian: `/var/lib/postgresql/[версия]/main/`
- CentOS/RHEL: `/var/lib/pgsql/data/`

**Конфигурационные файлы:**

- `postgresql.conf` — основной файл конфигурации сервера
- `pg_hba.conf` — файл аутентификации и авторизации
- `pg_ident.conf` — файл соответствия пользователей

**Логи:**

- Ubuntu/Debian: `/var/log/postgresql/`
- CentOS/RHEL: `/var/lib/pgsql/data/log/`

**Исполняемые файлы:**

- `/usr/bin/` — клиентские утилиты (psql, createdb, dropdb)
- `/usr/lib/postgresql/` — серверные компоненты


### Важные файлы данных

- `base/` — директория с файлами баз данных
- `global/` — кластер-широкие таблицы
- `pg_wal/` — журналы транзакций (WAL)
- `pg_stat_tmp/` — временные статистические файлы


## Управление службой PostgreSQL

### Системные команды

```bash
# Запуск службы
sudo systemctl start postgresql

# Остановка службы
sudo systemctl stop postgresql

# Перезагрузка конфигурации
sudo systemctl reload postgresql

# Статус службы
sudo systemctl status postgresql

# Включение автозапуска
sudo systemctl enable postgresql
```


### Переключение на пользователя postgres

```bash
sudo su - postgres
```


## Команды psql

### Подключение к базе данных

```bash
# Подключение к PostgreSQL
psql

# Подключение к конкретной базе
psql -d database_name

# Подключение с указанием пользователя
psql -U username -d database_name

# Подключение к удаленному серверу
psql -h hostname -p port -U username -d database_name

# Выполнение команды без входа в интерактивный режим
psql -U postgres -d dbname -c "SELECT version();"

# Выполнение команд из файла
psql -U postgres -d dbname -f script.sql
```


### Метакоманды psql

Все команды psql начинаются с обратного слэша :[^1][^5]

**Работа с базами данных:**

- `\l` — список баз данных
- `\c database_name` — подключиться к базе данных
- `\conninfo` — информация о текущем подключении

**Работа с таблицами:**

- `\dt` — список таблиц
- `\dt+` — список таблиц с подробной информацией
- `\dt *pattern*` — таблицы, содержащие pattern в имени
- `\d table_name` — описание структуры таблицы
- `\d+` — подробное описание таблицы

**Работа с пользователями и правами:**

- `\du` — список пользователей (ролей)
- `\dp` или `\z` — права доступа к таблицам

**Другие объекты:**

- `\di` — список индексов
- `\dv` — список представлений (views)
- `\ds` — список последовательностей
- `\dS` — системные таблицы

**Справка и навигация:**

- `\?` — справка по командам psql
- `\help` — справка по SQL командам
- `\q` — выход из psql

**Работа с файлами:**

- `\i filename` — выполнить команды из файла
- `\o filename` — перенаправить вывод в файл
- `\e` — открыть редактор для текущего запроса


## Основные SQL команды

### Управление базами данных

```sql
-- Создание базы данных
CREATE DATABASE mydb;

-- Создание базы с параметрами
CREATE DATABASE mydb
    WITH OWNER = myuser
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8';

-- Удаление базы данных
DROP DATABASE mydb;

-- Изменение базы данных
ALTER DATABASE mydb RENAME TO newdb;
```


### Управление таблицами

```sql
-- Создание таблицы
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    hire_date DATE NOT NULL,
    salary NUMERIC(10, 2),
    department_id INTEGER REFERENCES departments(id)
);

-- Изменение структуры таблицы
ALTER TABLE employees ADD COLUMN phone VARCHAR(15);
ALTER TABLE employees DROP COLUMN phone;
ALTER TABLE employees ALTER COLUMN salary TYPE NUMERIC(12, 2);

-- Удаление таблицы
DROP TABLE employees;
```


### Работа с данными

```sql
-- Вставка данных
INSERT INTO employees (first_name, last_name, email, hire_date, salary)
VALUES ('John', 'Doe', 'john.doe@example.com', '2023-01-15', 75000);

-- Множественная вставка
INSERT INTO employees (first_name, last_name, email, hire_date, salary)
VALUES 
    ('Jane', 'Smith', 'jane.smith@example.com', '2023-02-01', 80000),
    ('Bob', 'Johnson', 'bob.johnson@example.com', '2023-02-15', 70000);

-- Обновление данных
UPDATE employees SET salary = 78000 WHERE id = 1;

-- Удаление данных
DELETE FROM employees WHERE id = 1;
```


### Выборка данных

```sql
-- Простая выборка
SELECT * FROM employees;

-- Выборка конкретных столбцов
SELECT first_name, last_name, salary FROM employees;

-- Выборка с условием
SELECT * FROM employees WHERE salary > 75000;

-- Сортировка
SELECT * FROM employees ORDER BY last_name ASC, first_name ASC;

-- Группировка
SELECT department_id, COUNT(*) as employee_count, AVG(salary) as avg_salary
FROM employees 
GROUP BY department_id;

-- Ограничение результатов
SELECT * FROM employees LIMIT 10 OFFSET 5;
```


## Управление пользователями и ролями

PostgreSQL использует концепцию ролей для управления правами доступа :[^7]

### Создание и управление ролями

```sql
-- Создание роли
CREATE ROLE myuser WITH LOGIN PASSWORD 'mypassword';

-- Создание роли с правами
CREATE ROLE admin WITH LOGIN PASSWORD 'adminpass' SUPERUSER;

-- Создание роли без права входа (для группировки прав)
CREATE ROLE readonly_users;

-- Изменение роли
ALTER ROLE myuser WITH PASSWORD 'newpassword';
ALTER ROLE myuser WITH SUPERUSER;

-- Удаление роли
DROP ROLE myuser;
```


### Управление правами

```sql
-- Предоставление прав на базу данных
GRANT CONNECT ON DATABASE mydb TO myuser;

-- Предоставление прав на таблицу
GRANT SELECT, INSERT, UPDATE ON employees TO myuser;
GRANT ALL PRIVILEGES ON employees TO admin;

-- Предоставление прав на схему
GRANT USAGE ON SCHEMA public TO myuser;
GRANT CREATE ON SCHEMA public TO myuser;

-- Отзыв прав
REVOKE INSERT ON employees FROM myuser;
```


## Конфигурация PostgreSQL

### Основные параметры postgresql.conf

```ini
# Подключения и аутентификация
listen_addresses = 'localhost'          # IP адреса для прослушивания
port = 5432                             # Порт PostgreSQL
max_connections = 100                   # Максимальное количество подключений

# Настройки памяти
shared_buffers = 128MB                  # Разделяемые буферы
work_mem = 4MB                          # Память для операций сортировки
maintenance_work_mem = 64MB             # Память для операций обслуживания

# Настройки WAL
wal_level = replica                     # Уровень логирования WAL
checkpoint_timeout = 5min               # Интервал checkpoint'ов
max_wal_size = 1GB                      # Максимальный размер WAL

# Логирование
logging_collector = on                  # Включение сборщика логов
log_directory = 'log'                   # Директория логов
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_statement = 'none'                  # Логирование SQL запросов
```


### Файл pg_hba.conf

Файл pg_hba.conf контролирует аутентификацию клиентов:

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer

# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
host    all             all             192.168.1.0/24          md5

# IPv6 local connections:
host    all             all             ::1/128                 md5
```


## Утилиты командной строки

### Создание и управление базами

```bash
# Создание базы данных
createdb -U postgres mydb

# Удаление базы данных
dropdb -U postgres mydb

# Создание пользователя
createuser -U postgres --interactive newuser

# Удаление пользователя
dropuser -U postgres newuser
```


### Резервное копирование и восстановление

```bash
# Создание резервной копии базы данных
pg_dump -U postgres -h localhost -d mydb > backup.sql

# Создание бинарной резервной копии
pg_dump -U postgres -h localhost -d mydb -Fc > backup.dump

# Резервная копия всего кластера
pg_dumpall -U postgres > cluster_backup.sql

# Восстановление из SQL файла
psql -U postgres -d mydb < backup.sql

# Восстановление из бинарной копии
pg_restore -U postgres -d mydb backup.dump
```


## Мониторинг и диагностика

### Просмотр активности

```sql
-- Текущие подключения
SELECT pid, usename, application_name, client_addr, state, query 
FROM pg_stat_activity;

-- Долгие запросы
SELECT pid, now() - pg_stat_activity.query_start AS duration, query 
FROM pg_stat_activity 
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes';

-- Статистика по таблицам
SELECT schemaname, tablename, n_tup_ins, n_tup_upd, n_tup_del 
FROM pg_stat_user_tables;

-- Размеры баз данных
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database;
```


### Управление процессами

```sql
-- Завершение запроса
SELECT pg_cancel_request(pid) FROM pg_stat_activity WHERE pid = 12345;

-- Принудительное завершение соединения
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE pid = 12345;
```

PostgreSQL предоставляет мощные инструменты для управления данными на уровне предприятия, сочетая надежность, производительность и богатую функциональность SQL. Правильное понимание структуры файлов, команд и конфигурации критично для эффективного администрирования PostgreSQL-серверов.
<span style="display:none">[^10][^2][^3][^4][^6][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://www.oslogic.ru/knowledge/598/shpargalka-po-osnovnym-komandam-postgresql/

[^2]: https://ligtech.ru/soft/postgresql/postgresql-cheat-sheet-basic-commands-and-concepts/

[^3]: https://gitverse.ru/blog/articles/data/296-poleznye-komandy-postgresql

[^4]: https://postgrespro.ru/docs/postgresql/current/sql-commands

[^5]: https://pyatilistnik.org/osnovnyie-komandyi-postgresql/

[^6]: https://tproger.ru/articles/osnovy-postgresql-dlya-nachinayushhih--ot-ustanovki-do-pervyh-zaprosov-250851

[^7]: https://platformv.sbertech.ru/blog/baza-dannyh-postgre-sql-chto-eto-takoe

[^8]: https://reg.cloud/support/servery-vps/oblachnyye-bazy-dannykh/postgresql/kak-upravlyat-bazami-dannykh-v-postgresql

[^9]: https://alexhost.com/ru/faq/perechislenie-i-pereklyuchenie-baz-dannyh-v-postgresql-ischerpyvayushhee-rukovodstvo/

[^10]: https://postgrespro.ru/docs/postgresql/current/app-psql

