# Лабораторная работа №7

**Тема:** многоконтейнерное приложение через Docker Compose  
**Студент:** Raetchi Danila  
**Группа:** I2402  

## Цель выполнения

В данной работе приложение из предыдущей работы переносится в `docker-compose.yml`. Теперь в проекте три сервиса: nginx, PHP-FPM и MySQL.

## Структура проекта

- `docker-compose.yml` - описание сервисов, сети и volume.
- `nginx/default.conf` - правила nginx для PHP-файлов.
- `mysql.env` - параметры базы данных.
- `app.env` - версия приложения.
- `mounts/site/index.php` - тестовая PHP-страница.
- `mounts/site/styles.css` - оформление страницы.

## Compose-файл

В проекте описаны три сервиса:

```yaml
services:
  frontend:
    image: nginx:1.19
  backend:
    image: php:7.4-fpm
  database:
    image: mysql:8.0
```

Сервис `frontend` публикует порт `80:80`. Сервисы `backend` и `database` доступны только внутри сети `internal`.

Данные MySQL сохраняются в volume:

```yaml
volumes:
  db_data: {}
```

## Запуск

Команда запуска:

```text
docker compose up -d
```

Проверка состояния:

```text
docker compose ps
NAME                       SERVICE    STATUS    PORTS
containers07-backend-1     backend    running   9000/tcp
containers07-database-1    database   running   3306/tcp, 33060/tcp
containers07-frontend-1    frontend   running   0.0.0.0:80->80/tcp
```

В браузере открывается:

```text
http://localhost
```

На странице выводится версия из файла `app.env`:

```text
APP_VERSION=1.0.2-raetchi
```

## Ответы на вопросы

**В каком порядке запускаются контейнеры?**  
Compose создает необходимые сети и volume, затем запускает сервисы. В файле нет `depends_on`, поэтому порядок запуска не стоит считать гарантией готовности MySQL. Для надежного запуска обычно добавляют проверки готовности.

**Где хранятся данные базы данных?**  
Они находятся в volume `db_data`, который подключается к `/var/lib/mysql`.

**Как называются контейнеры проекта?**  
При обычном запуске Compose формирует имена вида `containers07-frontend-1`, `containers07-backend-1`, `containers07-database-1`.

**Как добавить `app.env` для `frontend` и `backend`?**  
Нужно создать файл:

```text
APP_VERSION=1.0.2-raetchi
```

и подключить его в сервисах:

```yaml
env_file:
  - app.env
```

## Замечания по безопасности

Файл `mysql.env` подходит для учебной работы, но реальные пароли нельзя публиковать в репозитории. Для production-среды лучше использовать секреты Docker, переменные CI/CD или отдельный secret manager.

## Итоговый вывод

Docker Compose делает запуск многоконтейнерного приложения более аккуратным: все сервисы, сеть, тома и переменные окружения описываются в одном файле. Это удобнее, чем запускать каждый контейнер отдельной длинной командой.

## Источники

- Docker Compose Documentation.
- nginx Documentation: FastCGI.
- MySQL Docker image documentation.
