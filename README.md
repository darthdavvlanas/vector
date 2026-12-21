# Ansible-роль Vector

Роль устанавливает [Vector](https://vector.dev) — высокопроизводительный конвейер для сбора, преобразования и отправки логов и метрик — на выбранные хосты из архива с официального дистрибутива, настраивает системного пользователя, конфигурацию и сервис systemd. В поставляемой конфигурации Vector читает системные логи и отправляет их в ClickHouse.

## Требования

- Целевые хосты: Linux x86_64 с systemd (используется сборка `x86_64-unknown-linux-gnu`).
- Доступ с управляемого узла к `https://install.datadoghq.com` для скачивания архива.
- Права root или `become: true` (пишутся файлы в `/usr/bin`, `/etc`, `/usr/lib/systemd/system`).
- Ansible с коллекцией `ansible.builtin` (входит в поставку).
- В инвентаре должна существовать группа `clickhouse`: адрес первого хоста группы подставляется в шаблон конфигурации. У хоста должна быть задана переменная `ansible_host`.
- На сервере ClickHouse должны существовать база `logs` и таблица `system_logs`, доступные по HTTP на порту 8123.

## Переменные роли

| Переменная | Значение по умолчанию | Где задана | Описание |
|---|---|---|---|
| `vector_version` | `0.63.0` | `defaults/main.yml` | Версия Vector для установки. |
| `vector_extract_dir` | `/opt` | `defaults/main.yml` | Каталог, куда распаковывается архив. |
| `vector_clickhouse_use_default` | `true` | `defaults/main.yml` | Не передавать HTTP-авторизацию. ClickHouse использует `default` с пустым паролем. |
| `vector_clickhouse_password` | Ansible Vault | `defaults/main.yml` | Используется только при `vector_clickhouse_use_default: false` для пользователя `vector`. |
| `vector_archive_name` | `vector-{{ vector_version }}-x86_64-unknown-linux-gnu` | `vars/main.yml` | Имя архива (без `.tar.gz`). Внутренняя переменная. |
| `vector_install_dir` | `{{ vector_extract_dir }}/vector-x86_64-unknown-linux-gnu` | `vars/main.yml` | Каталог распакованного дистрибутива. Внутренняя переменная. |

Переменные из `defaults` можно переопределять в playbook, `group_vars` или `host_vars`. Переменные из `vars` имеют высокий приоритет, и менять их не рекомендуется.

Из глобального контекста роль использует `groups['clickhouse']` и `hostvars[...]['ansible_host']`.

## Что делает роль

Задачи выполняются по порядку из `tasks/main.yml`:

1. `download_vector.yml` — скачивает архив в `/tmp/<vector_archive_name>.tar.gz` и распаковывает его в `vector_extract_dir`. Распаковка пропускается, если уже есть `bin/vector`.
2. `config_vector.yml` — создаёт системного пользователя `vector` (без домашнего каталога, shell `/sbin/nologin`), каталоги `/var/lib/vector` (владелец `vector`) и `/etc/vector`.
3. `copy_files.yml` — копирует бинарный файл в `/usr/bin/vector`, разворачивает конфигурацию `/etc/vector/vector.yaml` из шаблона и копирует unit-файл в `/usr/lib/systemd/system/vector.service`.

### Обработчик

`Start vector service` — перезапускает сервис `vector`, включает его в автозагрузку и выполняет `daemon-reload`. Вызывается при изменении конфигурации или unit-файла.

## Конфигурация Vector

Шаблон `templates/vector.yml.j2` создаёт `/etc/vector/vector.yaml`:

- источник `system_logs` — файлы `/var/log/messages` и `/var/log/syslog`, чтение с начала (`read_from: beginning`);
- приёмник `clickhouse_sink` — ClickHouse по адресу `http://<ansible_host первого хоста группы clickhouse>:8123`, база `logs`, таблица `system_logs`, `skip_unknown_fields: true`.

Чтобы изменить источники или приёмники, отредактируйте шаблон.

### Подключение к ClickHouse

В учебном режиме роль не добавляет секцию `auth` и не требует расшифровки
пароля Vector. По [правилам HTTP-интерфейса ClickHouse](https://clickhouse.com/docs/concepts/features/connect-to-clickhouse/protocols/http)
без учётных данных используется пользователь `default` с пустым паролем.
Роль не меняет пользователей, сетевые ограничения или таблицы ClickHouse.
Проверьте с хоста Vector, указав внутренний адрес сервера вместо примера:

```sh
curl --noproxy '*' -fsSG 'http://10.0.0.10:8123/' \
  --data-urlencode 'query=SELECT currentUser()'
```

Ожидается `default`. Если получен HTTP 403, проверьте ограничения по IP
и пароль на сервере. Не открывайте беспарольный доступ для всей сети.
Вне изолированного стенда используйте отдельного пользователя с правом
записи только в нужную таблицу. Для прежнего режима Basic Auth задайте
`vector_clickhouse_use_default: false` и пароль пользователя `vector` через
Ansible Vault. При изменении конфигурации роль проверит её и перезапустит
службу. Успешная проверка подключения не гарантирует наличие таблицы.

## Зависимости

Нет (`dependencies: []`).

## Пример использования

Инвентарь:

```ini
[vector]
app01

[clickhouse]
ch01 ansible_host=10.0.0.10
```

Playbook:

```yaml
- hosts: vector
  become: true
  roles:
    - role: vector
      vars:
        vector_version: "0.63.0"
```

Запуск:

```bash
ansible-playbook -i inventory site.yml
```

## Тестирование

В каталоге `tests/` лежат минимальные `inventory` и `test.yml` (запуск на `localhost`):

```bash
ansible-playbook -i tests/inventory tests/test.yml
```

Для проверки в инвентаре тоже нужна группа `clickhouse`.

## Известные проблемы в коде роли

Опечатка в `copy_files.yml`, неверный путь шаблона и жёстко заданный путь к unit-файлу исправлены. Остаются замечания:

- Конфигурация названа `vector.yaml`, а шаблон — `vector.yml.j2`; сервис по умолчанию читает `/etc/vector/vector.yaml`, это согласовано, но unit-файл стоит проверить на путь к конфигурации.
- Скачиваемый архив не проверяется по контрольной сумме.
- Пользователь `vector` должен иметь право читать `/var/log/messages` и `/var/log/syslog`, иначе файлы не будут прочитаны.

## Лицензия

MIT (указана в `meta/main.yml`).

## Автор

Guskov Kirill, castle-it.
