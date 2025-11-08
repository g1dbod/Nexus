---
updated: 25.09.2025
created: 21.09.2025
---
# Firewalld
## Установка
```bash
sudo dnf install firewalld -y #CentOS
sudo apt install firewalld -y #Ubuntu
```
## Активация
```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
```
## Посмотреть зону и правила
```bash
firewall-cmd --get-default-zone
firewall-cmd --list-all
```
## Разрешить сервис
```bash
sudo firewall-cmd --permanent --add-service=ssh #22
sudo firewall-cmd --permanent --add-service=http #80
sudo firewall-cmd --permanent --add-service=https #443
```
## Удалить сервис
```bash
sudo firewall-cmd --permanent --remove-service=XXXXX
```
## Посмотреть сервисы
```bash
sudo firewall-cmd --list-services
```
## Разрешить порты
```bash
sudo firewall-cmd --permanent --add-port=XXXX/tcp
sudo firewall-cmd --permanent --add-port=XXXX/udp
```
## Запретить порты
```bash
sudo firewall-cmd --permanent --remove-port=XXXX/tcp
sudo firewall-cmd --permanent --remove-port=XXXX/udp
```
## Посмотреть порты
```bash
sudo firewall-cmd --list-ports
```
## Приметить настройки
```bash
sudo firewall-cmd --reload
```


# UFW
## Установка
```bash
sudo dnf install ufw -y #CentOS
sudo apt install ufw -y #Ubuntu
```
## Активация
```bash

```
## Посмотреть зону и правила
```bash

```
## Разрешить сервис
```bash

```
## Удалить сервис
```bash

```
## Посмотреть сервисы
```bash

```
## Разрешить порты
```bash

```
## Запретить порты
```bash

```
## Посмотреть порты
```bash

```
## Приметить настройки
```bash

```