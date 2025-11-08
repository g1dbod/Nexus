---
updated: 27.09.2025
created: 27.09.2025
---

# Работа с файлами и папками в Linux

Управление файлами и директориями является основой работы в Linux. Файловая система Linux организована в виде единого дерева, начинающегося с корневой директории `/`, и включает различные типы объектов: обычные файлы, директории, символические ссылки, устройства и другие специальные файлы.

## Навигация по файловой системе

### Основные команды навигации

**pwd (Print Working Directory)** — показывает текущую директорию:

```bash
pwd
# Вывод: /home/username/documents
```

**cd (Change Directory)** — смена текущей директории:

```bash
cd /home/user/documents     # переход в абсолютный путь
cd documents               # переход в относительный путь
cd ..                      # переход на уровень вверх
cd ~                       # переход в домашнюю директорию
cd -                       # возврат в предыдущую директорию
cd                         # переход в домашнюю директорию (без параметров)
```


### Просмотр содержимого директорий

**ls (List)** — просмотр содержимого директории:

```bash
ls                         # содержимое текущей директории
ls -l                      # подробный список с правами доступа
ls -la                     # включая скрытые файлы
ls -lh                     # размеры в удобном формате (KB, MB, GB)
ls -t                      # сортировка по времени изменения
ls -r                      # обратная сортировка
ls -R                      # рекурсивный просмотр подкаталогов
ls /path/to/directory      # просмотр конкретной директории
```

**Расшифровка вывода ls -l:**

```
drwxr-xr-x 2 user group 4096 Dec 25 10:30 directory
-rw-r--r-- 1 user group 1024 Dec 25 10:25 file.txt
```

Где:

- Первый символ: тип объекта (`d` - директория, `-` - файл, `l` - ссылка)
- Следующие 9 символов: права доступа (rwx для владельца, группы и остальных)
- Число: количество жестких ссылок
- Владелец и группа
- Размер в байтах
- Дата и время последнего изменения
- Имя файла или директории


## Создание файлов и директорий

### Создание файлов

**touch** — создание пустого файла или обновление времени модификации:

```bash
touch filename.txt         # создание нового файла
touch file1 file2 file3    # создание нескольких файлов
touch -t 202512251030 file # установка конкретного времени
```

**Создание файлов с содержимым:**

```bash
echo "Hello World" > file.txt        # перезапись содержимого
echo "New line" >> file.txt          # добавление к существующему
cat > newfile.txt                    # ввод с клавиатуры (Ctrl+D для завершения)
```


### Создание директорий

**mkdir (Make Directory)** — создание директорий:

```bash
mkdir dirname              # создание одной директории
mkdir dir1 dir2 dir3       # создание нескольких директорий
mkdir -p path/to/nested/dir # создание вложенных директорий
mkdir -m 755 dirname       # создание с конкретными правами доступа
```


## Копирование и перемещение

### Команда cp (Copy)

```bash
cp source.txt destination.txt        # копирование файла
cp file1 file2 /destination/         # копирование в директорию
cp -r source_dir dest_dir            # рекурсивное копирование директории
cp -a source dest                    # архивное копирование (сохранение всех атрибутов)
cp -i source dest                    # интерактивное копирование (с подтверждением)
cp -u source dest                    # копирование только новых файлов
cp -v source dest                    # подробный вывод процесса копирования
```

**Полезные комбинации параметров:**

```bash
cp -riv source/ destination/         # рекурсивное, интерактивное, подробное
cp -a --backup=numbered file.txt /backup/ # с созданием пронумерованных резервных копий
```


### Команда mv (Move)

```bash
mv oldname.txt newname.txt           # переименование файла
mv file.txt /new/location/           # перемещение файла
mv dir1 dir2                         # переименование/перемещение директории
mv file1 file2 file3 /destination/  # перемещение нескольких файлов
mv -i source dest                    # интерактивное перемещение
mv -v source dest                    # подробный вывод
```


## Удаление файлов и директорий

### Команда rm (Remove)

```bash
rm filename.txt            # удаление файла
rm -i file.txt            # интерактивное удаление с подтверждением
rm -f file.txt            # принудительное удаление без подтверждений
rm -r directory/          # рекурсивное удаление директории
rm -rf directory/         # принудительное рекурсивное удаление
rm -v file.txt            # подробный вывод процесса удаления
rm *.txt                  # удаление файлов по маске
```

**⚠️ Важно:** Команда `rm -rf` безвозвратно удаляет файлы. В Linux нет "корзины" по умолчанию.

### Команда rmdir

```bash
rmdir dirname             # удаление пустой директории
rmdir -p path/to/empty/   # удаление цепочки пустых директорий
```


## Поиск файлов и директорий

### Команда find

```bash
# Поиск по имени
find /path -name "filename"
find . -name "*.txt"
find /home -iname "*.PDF"    # регистронезависимый поиск

# Поиск по типу
find /path -type f           # только файлы
find /path -type d           # только директории
find /path -type l           # только символические ссылки

# Поиск по размеру
find /path -size +100M       # файлы больше 100 МБ
find /path -size -1K         # файлы меньше 1 КБ

# Поиск по времени
find /path -mtime -7         # измененные за последние 7 дней
find /path -atime +30        # не открывались более 30 дней

# Выполнение действий с найденными файлами
find /path -name "*.tmp" -delete
find /path -name "*.log" -exec rm {} \;
find /path -type f -exec chmod 644 {} \;
```


### Команда locate

```bash
locate filename            # быстрый поиск в индексированной базе
locate -i filename         # регистронезависимый поиск
sudo updatedb             # обновление базы для locate
```


## Просмотр содержимого файлов

### Команды просмотра

```bash
cat filename.txt           # вывод всего содержимого файла
less filename.txt          # постраничный просмотр (q для выхода)
more filename.txt          # простой постраничный просмотр
head filename.txt          # первые 10 строк
head -n 20 filename.txt    # первые 20 строк
tail filename.txt          # последние 10 строк
tail -n 50 filename.txt    # последние 50 строк
tail -f filename.log       # отслеживание изменений в реальном времени
```


### Команды для работы с текстом

```bash
wc filename.txt            # количество строк, слов, символов
wc -l filename.txt         # только количество строк
grep "pattern" filename.txt # поиск строк с шаблоном
sort filename.txt          # сортировка содержимого
uniq filename.txt          # удаление дубликатов
```


## Управление правами доступа

### Команда chmod

**Символьное представление:**

```bash
chmod u+r file.txt         # добавить право чтения владельцу
chmod g-w file.txt         # убрать право записи у группы
chmod o=r file.txt         # установить только чтение для остальных
chmod a+x script.sh        # добавить право выполнения всем
chmod u+rw,g+r,o-rwx file  # комбинированные изменения
```

**Числовое представление:**

```bash
chmod 755 file.txt         # rwxr-xr-x
chmod 644 file.txt         # rw-r--r--
chmod 600 private.txt      # rw-------
chmod -R 755 directory/    # рекурсивно для директории
```


### Смена владельца и группы

```bash
chown user file.txt                    # смена владельца
chown user:group file.txt              # смена владельца и группы
chown -R user:group directory/         # рекурсивно
chgrp group file.txt                   # смена только группы
```


## Создание ссылок

### Жесткие и символические ссылки

```bash
ln source.txt hardlink.txt             # создание жесткой ссылки
ln -s /path/to/source.txt symlink.txt  # создание символической ссылки
ln -s /path/to/directory/ linkdir      # ссылка на директорию
readlink symlink.txt                   # показать цель символической ссылки
```


## Архивирование и сжатие

### Команда tar

```bash
# Создание архива
tar -czf archive.tar.gz directory/     # создание сжатого архива
tar -cf archive.tar directory/         # создание несжатого архива

# Просмотр содержимого
tar -tzf archive.tar.gz                # содержимое сжатого архива
tar -tf archive.tar                    # содержимое несжатого архива

# Извлечение
tar -xzf archive.tar.gz                # извлечение сжатого архива
tar -xf archive.tar                    # извлечение несжатого архива
tar -xzf archive.tar.gz -C /path/      # извлечение в конкретную директорию
```


## Использование дискового пространства

### Команды мониторинга

```bash
df -h                      # использование файловых систем
du -h directory/           # размер директории
du -sh *                   # размер всех объектов в текущей директории
du -ah --max-depth=1       # размеры с ограничением глубины
```

Эффективная работа с файлами и директориями в Linux требует знания базовых команд и понимания структуры файловой системы. Регулярная практика использования этих команд позволяет значительно повысить продуктивность работы в командной строке.
<span style="display:none">[^1][^10][^2][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://timeweb.cloud/tutorials/linux/osnovnye-komandy-linux

[^2]: https://selectel.ru/blog/tutorials/files-and-directories-in-linux/

[^3]: https://firstvds.ru/technology/basic-linux-commands

[^4]: https://gitverse.ru/blog/articles/development/183-osnovnye-komandy-v-terminale-linux-dlya-novichkov

[^5]: https://koroteev.site/text/os11-4/

[^6]: http://kharchuk.ru/home/15-unix-foundations/75-files-commands

[^7]: https://www.datahata.by/info/articles/spravochnik-poleznyix-komand-linux.html

[^8]: https://putty.org.ru/articles/unix-linux-ref

[^9]: https://omgubuntu.ru/10-polieznykh-komand-dlia-raboty-s-failovoi-sistiemoi-v-linux/

[^10]: https://www.inp.nsk.su/~bolkhov/teach/inpunix/start_basiccmds.ru.html

