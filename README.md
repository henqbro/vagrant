# Vagrant-окружение: два Ubuntu-сервера

Данный `Vagrantfile` разворачивает два виртуальных сервера на базе **Ubuntu 20.04 LTS** в изолированной приватной сети (`192.168.56.0/24`).

***

## Требования

- [Vagrant](https://www.vagrantup.com/) 2.x+
- [VirtualBox](https://www.virtualbox.org/)

***

## Виртуальные машины

| Параметр       | `ubuntu-original`  | `ubuntu-clone`     |
|----------------|--------------------|--------------------|
| ОС             | Ubuntu 20.04 LTS   | Ubuntu 20.04 LTS   |
| IP-адрес       | `192.168.56.10`    | `192.168.56.11`    |
| ОЗУ            | 1024 МБ            | 1024 МБ            |
| CPU            | 1                  | 1                  |
| Имя хоста      | `ubuntu-original`  | `ubuntu-clone`     |

***

## Быстрый старт

```bash
# Поднять обе машины
vagrant up

# Поднять только одну из машин
vagrant up ubuntu-original
vagrant up ubuntu-clone

# Подключиться по SSH
vagrant ssh ubuntu-original
vagrant ssh ubuntu-clone

# Перезагрузить машину
vagrant reload ubuntu-original

# Остановить машины (без удаления)
vagrant halt

# Удалить машины
vagrant destroy -f
```

***

## Сеть

Обе машины находятся в одной приватной сети и могут взаимодействовать между собой напрямую:

```
Хост-машина
    ├── ubuntu-original  →  192.168.56.10
    └── ubuntu-clone     →  192.168.56.11
```

Хост-машина также имеет доступ к обоим серверам по указанным IP-адресам.

***

## Provisioning

При первом запуске (`vagrant up`) на каждой VM автоматически выполняется shell-скрипт:

- Обновление списка пакетов — `apt-get update`
- Установка утилит `net-tools` и `curl`
- Вывод имени хоста и IP-адреса в консоль для подтверждения успешного запуска

***

## Структура проекта

```
.
└── Vagrantfile
```
