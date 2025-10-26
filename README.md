# Ansible Role: ClickHouse

[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)

## Описание

Роль для установки и настройки ClickHouse на Ubuntu 22.04/20.04.

Роль выполняет следующие действия:

- Устанавливает необходимые зависимости
- Добавляет официальный репозиторий ClickHouse
- Устанавливает пакеты ClickHouse (client, server, common-static)
- Запускает сервис ClickHouse
- Создаёт указанную базу данных

## Требования

- Ansible >= 2.12
- Ubuntu 22.04 (Jammy) или Ubuntu 20.04 (Focal)
- Права sudo на целевом хосте
- Доступ к интернету для загрузки пакетов

## Переменные роли

### defaults/main.yml

| Переменная                   | Описание                        | Значение по умолчанию                                              |
| ---------------------------- | ------------------------------- | ------------------------------------------------------------------ |
| `clickhouse_version`         | Версия ClickHouse для установки | `"22.3.3.44"`                                                      |
| `clickhouse_packages`        | Список пакетов для установки    | `[clickhouse-client, clickhouse-server, clickhouse-common-static]` |
| `clickhouse_database`        | Имя базы данных для создания    | `"logs"`                                                           |
| `clickhouse_service_name`    | Имя systemd сервиса             | `"clickhouse-server"`                                              |
| `clickhouse_service_enabled` | Автозапуск сервиса              | `yes`                                                              |
| `clickhouse_service_state`   | Состояние сервиса               | `"started"`                                                        |

### vars/main.yml

Технические переменные (не рекомендуется изменять):

| Переменная                 | Описание                   | Значение                                |
| -------------------------- | -------------------------- | --------------------------------------- |
| `clickhouse_repo_url`      | URL репозитория ClickHouse | `"https://packages.clickhouse.com/deb"` |
| `clickhouse_gpg_keyserver` | Сервер GPG ключей          | `"keyserver.ubuntu.com"`                |
| `clickhouse_gpg_key_id`    | ID GPG ключа ClickHouse    | `"8919F6BD2B48D754"`                    |

## Зависимости

Роль не имеет зависимостей от других ролей.

## Пример использования

### Базовое использование

```yaml
---
- name: Install ClickHouse
  hosts: clickhouse_servers
  become: yes

  roles:
    - role: clickhouse
```

### С кастомными переменными

```yaml
---
- name: Install ClickHouse with custom settings
  hosts: clickhouse_servers
  become: yes

  roles:
    - role: clickhouse
      vars:
        clickhouse_version: "23.8.2.7"
        clickhouse_database: "my_custom_db"
        clickhouse_packages:
          - clickhouse-client
          - clickhouse-server
```

### Использование с tags

```yaml
# Установить только ClickHouse без создания базы
ansible-playbook site.yml --tags clickhouse --skip-tags database
```

## Теги

Роль использует следующие теги:

- `clickhouse` - применяется ко всем задачам роли

## Поддерживаемые платформы

- Ubuntu 22.04 (Jammy Jellyfish)
- Ubuntu 20.04 (Focal Fossa)

## Лицензия

MIT

## Автор

Dmitry Pavlenko  
GitHub: [@PavlenkoDm](https://github.com/PavlenkoDm)

## Ссылки

- [Официальная документация ClickHouse](https://clickhouse.com/docs)
- [ClickHouse GitHub](https://github.com/ClickHouse/ClickHouse)
