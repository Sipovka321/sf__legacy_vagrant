# PostgreSQL 8.4 Vagrant Environment

Vagrant-окружение для установки PostgreSQL 8.4 на CentOS 6

## Описание
Этот проект автоматизирует установку PostgreSQL 8.4.22 через Vagrant. PostgreSQL компилируется из исходных кодов.

## Требования
- Vagrant 2.0+
- VirtualBox 6.0+

## Запуск
1. Клонируйте репозиторий
2. Выполните команды:
```bash
vagrant up
vagrant ssh
```
3. Внутри виртуальной машины:
```bash
/usr/local/pgsql/bin/psql -U postgres -c "SELECT version();"
```

## Проверка установки
```sql
PostgreSQL 8.4.22 on x86_64-unknown-linux-gnu, compiled by GCC gcc (GCC) 4.4.7 20120313 (Red Hat 4.4.7-23), 64-bit
```

## Структура проекта
- `Vagrantfile` - конфигурация виртуальной машины
- `README.md` - документация

## Порт
PostgreSQL доступен на порту 5432