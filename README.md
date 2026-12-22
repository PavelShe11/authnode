# Authnode

**Основа для собственного сервиса аутентификации на Go.** Если вашему приложению нужен вход без пароля, сделайте форк, подключите свой сервис аккаунтов и настройте отправку писем. В Authnode уже есть регистрация, вход по одноразовому коду из письма и обновление пары JWT.

Например, для интернет-магазина и учебной платформы нужны разные профили пользователей. Магазин может запросить имя покупателя, а платформа — ещё и учебную группу. Какие поля принимать, как их проверять и что включать в токен, решает ваш сервис аккаунтов. Логику отправки и проверки кодов можно оставить общей.

[Сценарии](#сценарии) · [Архитектура C4](#архитектура-c4) · [Адаптация форка](#адаптация-форка) · [Локальный запуск](#локальный-запуск) · [HTTP API](#http-api) · [Разработка](#разработка)

## Сценарии

Представьте, что кто-то вводит чужой адрес в форму входа. Приложению нужно показать следующий шаг, при этом ответ сервера не должен прямо сообщать, есть ли у владельца адреса аккаунт.

| Ситуация | Как ведёт себя Authnode |
| --- | --- |
| Вход с неизвестным email | Возвращает формат кода и срок действия, как для существующего аккаунта. Письмо не отправляет. |
| Регистрация на занятый email | При корректных данных возвращает тот же набор полей, что и для нового адреса. Код регистрации не отправляет. |
| Пользователь дважды запросил код | Пока код действует и аккаунт не изменился, сервис сохраняет прежний срок и не отправляет второе письмо. |
| Код ввели слишком поздно | Сервис проверяет срок при подтверждении, даже если запись ещё есть в базе. В базе для проверки кода хранится хеш bcrypt. |
| Между запросом кода и входом адрес перешёл к другому аккаунту | Сервис повторно запрашивает аккаунт по email и сверяет его ID с сохранённым в сессии. При несовпадении токены не выдаёт. |
| Приложение обновляет токены | Сервис проверяет JWT и сессию в базе, заново запрашивает данные для access-токена, выпускает пару и пытается удалить старую сессию. |

Для интерфейса подойдёт сообщение «Если адрес подходит для входа, мы отправим на него код». Успешный ответ означает, что запрос обработан. Доставку письма он не подтверждает.

Одинаковая структура ответа уменьшает объём раскрываемых сведений. Время обработки запросов может различаться. Перед публичным запуском стоит отдельно проверить это поведение и ограничить частоту запросов и попыток ввода кода.

## Архитектура C4

### 1. Контекст системы

Вариант интеграции с вашим продуктом. Пользователь получает код в почте и вводит его в приложении. После входа приложение передаёт access-токен вашему API, где вы определяете права доступа.

```mermaid
flowchart TB
    user(["Пользователь"])
    app["Ваше приложение<br/>Веб или мобильный клиент"]
    auth["Authnode<br/>Регистрация, вход и сессии"]
    api["API вашего продукта<br/>Проверка прав доступа"]
    mail["Почтовый сервис"]
    accounts["Ваша система аккаунтов<br/>Профили пользователей"]
    user -->|Вводит email и код| app
    app <-->|Запросы входа и JWT| auth
    app -->|Запрос с access-токеном| api
    auth -->|Запрашивает отправку кода| mail
    mail -->|Письмо с кодом| user
    auth -->|Проверяет и создаёт аккаунты| accounts
```

### 2. Контейнеры локального примера

В [Docker Compose](sample/docker-compose.yml) роль вашей системы аккаунтов выполняет `userMicro`. У каждого сервиса своя база. Клиент обращается только к HTTP API через Traefik.

```mermaid
flowchart TB
    client["Клиент"] -->|"HTTP · /auth/v1/*"| gateway["Traefik · :80"]
    subgraph core["Аутентификация"]
        auth["authMicro · Go / Echo"]
        sessions[("PostgreSQL 16 + pg_cron<br/>Сессии и сроки действия")]
        auth -->|SQL| sessions
    end
    subgraph sample["Пример сервиса аккаунтов"]
        users["userMicro · Go / gRPC"]
        profiles[("PostgreSQL 16<br/>Профили")]
        users -->|SQL| profiles
    end
    gateway -->|HTTP| auth
    auth -->|"AccountService · gRPC :9092"| users
    auth -->|SMTP| smtp["Внешний почтовый сервер"]
```

### 3. Компоненты authMicro

[Точка входа](authMicro/cmd/app/main.go) связывает обработчики, бизнес-логику и адаптеры. При подтверждении входа [AuthenticateUser](authMicro/internal/usecase/authenticate_user.go) объединяет проверку кода и выпуск токенов в транзакцию.

```mermaid
flowchart TB
    http["HTTP-обработчики · Echo"]
    http -->|Регистрация| reg["RegistrationService"]
    http -->|Запрос кода| login["LoginService"]
    http -->|Подтверждение входа| uc["AuthenticateUser"]
    http -->|Обновление пары| tokens["TokenService"]
    uc -->|1. Проверяет код| login
    uc -->|2. Выпускает JWT| tokens
    reg & login --> mail["EmailSender<br/>SMTP-адаптер"]
    reg & login & tokens --> accounts["AccountProvider<br/>gRPC-адаптер"]
    reg & login & tokens --> db["Репозитории сессий<br/>PostgreSQL"]
```

## Адаптация форка

1. **Подключите аккаунты.** Реализуйте [AccountService](authMicro/grpcApi/proto/account_service.proto) в своём сервисе и замените адрес `AccountServiceGrpcAddr` в Compose. Если у вас уже есть другой API, реализуйте [AccountProvider](authMicro/internal/port/account_provider.go) и подключите его вместо [gRPC-адаптера](authMicro/internal/infrastructure/outbound/grpc/).
2. **Определите поля профиля.** Authnode использует `email` для поиска сессии и `code` для подтверждения. Остальные поля регистрации задаёт ваш сервис. В [примере](sample/userMicro/internal/entity/account.go) обязательны `firstName` и `lastName`.
3. **Выберите данные для JWT.** Метод `GetAccessTokenPayload` возвращает поля access-токена. Включайте только то, что нужно потребителям токена.
4. **Настройте письма.** Для SMTP укажите параметры подключения и проверьте [локализации](authMicro/locales/). Для другого способа отправки реализуйте [EmailSender](authMicro/internal/port/email_sender.go).

| Метод AccountService | Что требуется от вашей реализации |
| --- | --- |
| `ValidateAccountData` | Проверить поля при запросе кода регистрации и при подтверждении |
| `GetAccountByEmail` | Найти аккаунт и вернуть его стабильный идентификатор либо сообщить, что аккаунт отсутствует |
| `CreateAccount` | Создать профиль после подтверждения адреса |
| `GetAccessTokenPayload` | Вернуть актуальные данные по ID при входе и обновлении токенов |

## Локальный запуск

Понадобятся Docker с Compose v2 и тестовый SMTP-сервер. Для сборки в контейнерах устанавливать Go на хост не нужно.

> [!IMPORTANT]
> Файл `sample/.env` отслеживается Git. Для своего окружения переопределите значения через переменные оболочки. Используйте отдельные тестовые ключи и почтовые реквизиты. В режиме `debug` в журнал попадают коды, тела запросов и ответов с токенами.

Из корня репозитория выполните команды ниже. Замените параметры SMTP данными своего тестового сервера.

```bash
cd sample
export LOG_LEVEL=info
export JWT_SECRET="$(openssl rand -hex 32)"
export INTERNAL_API_KEY="$(openssl rand -hex 32)"
export SMTP_HOST=smtp.example.org SMTP_PORT=587
export SMTP_USERNAME=demo SMTP_PASSWORD=replace-me SMTP_FROM=demo@example.org
export ACCESS_TOKEN_LIFETIME=15 REFRESH_TOKEN_LIFETIME=10080

docker compose config -q
docker compose up -d --build
docker compose ps
curl -fsS http://localhost/auth/v1/health
```

Ответ `{"status":"ok"}` показывает, что HTTP-обработчик доступен. Для проверки почты и связи с сервисом аккаунтов пройдите регистрацию ниже. Повторный запуск команд `openssl` сменит ключи, поэтому для проверки уже выданных токенов сохраните прежние значения.

| Параметр Compose | Что задаёт |
| --- | --- |
| `CODE_TTL` | Срок действия кода в секундах. В примере — 120 |
| `CODE_PATTERN`, `CODE_MAX_LENGTH` | В примере код состоит из шести цифр |
| `ACCESS_TOKEN_LIFETIME`, `REFRESH_TOKEN_LIFETIME` | Сроки действия в **минутах**. Выше заданы 15 минут и 7 дней |

[Compose](sample/docker-compose.yml) передаёт сроки в приложение как `JWT_ACCESS_EXPIRATION` и `JWT_REFRESH_EXPIRATION`. Единицы измерения определены в [конфигурации Go](authMicro/internal/config/config.go).

Из каталога `sample/` можно посмотреть журналы командой `docker compose logs -f auth-service user-service` и остановить стенд командой `docker compose down`. Данные останутся в томах PostgreSQL.

## HTTP API

Базовый адрес — `http://localhost/auth/v1`. Для запросов POST используйте `Content-Type: application/json`.

| Шаг | Метод и путь | Тело запроса | Успешный ответ |
| --- | --- | --- | --- |
| 1. Запросить регистрацию | `POST /registration` | Профиль с email | `codeExpires`, `codePattern` |
| 2. Создать аккаунт | `POST /registration/confirmEmail` | Весь профиль и `code` | HTTP 200 без тела |
| 3. Запросить вход | `POST /login/sendCodeEmail` | `email` | `codeExpires`, `codePattern` |
| 4. Войти | `POST /login/confirmEmail` | `email`, `code` | `accessToken`, `refreshToken` и сроки действия |
| 5. Обновить сессию | `POST /refreshToken` | `refreshToken` | Новая пара токенов и сроки действия |

### Пример регистрации и входа

Замените адрес на свой тестовый ящик. Выполняйте запросы по очереди. Код передавайте строкой, чтобы сохранить начальные нули.

```bash
base=http://localhost/auth/v1
curl -i "$base/registration" -H 'Content-Type: application/json' \
  -d '{"email":"anna@example.org","firstName":"Анна","lastName":"Орлова"}'
```

В ответ придут шаблон кода и `codeExpires` — время истечения в секундах Unix. Подставьте код из письма вместо `012345` и повторите данные профиля.

```bash
curl -i "$base/registration/confirmEmail" -H 'Content-Type: application/json' \
  -d '{"email":"anna@example.org","firstName":"Анна","lastName":"Орлова","code":"012345"}'
```

После регистрации запросите **отдельный код для входа**. Замените `654321` кодом из второго письма.

```bash
curl -i "$base/login/sendCodeEmail" -H 'Content-Type: application/json' \
  -d '{"email":"anna@example.org"}'

curl -i "$base/login/confirmEmail" -H 'Content-Type: application/json' \
  -d '{"email":"anna@example.org","code":"654321"}'
```

### Особенности текущей версии

- В [TokenService](authMicro/internal/service/token.go) поле ответа `refreshTokenExpires` получает срок access-токена. У самого refresh-токена и записи в базе свой срок. Учтите это при настройке обновления сессии на клиенте.
- [Swagger UI](http://localhost/auth/v1/swagger/index.html) запрашивает описание по пути `/swagger/doc.json`, а [роутер](authMicro/internal/infrastructure/inbound/rest/router.go) использует префикс `/auth/v1`. Если UI не загрузил схему, откройте [JSON напрямую](http://localhost/auth/v1/swagger/doc.json) или [YAML в репозитории](authMicro/docs/swagger.yaml).

## Разработка

В репозитории четыре Go-модуля. Их объединяет [sample/go.work](sample/go.work) с версией Go 1.25.5.

| Каталог | Назначение |
| --- | --- |
| [authMicro](authMicro/) | HTTP API, [сценарии](authMicro/internal/service/), [интерфейсы](authMicro/internal/port/) и [миграции](authMicro/db/migrations/) |
| [authMicro/grpcApi](authMicro/grpcApi/) | Контракты Protobuf и сгенерированный Go-код |
| [common](common/) | Общие ошибки, валидация, логирование и переводы |
| [sample/userMicro](sample/userMicro/) | Пример реализации AccountService со своей базой |

Команды из корня репозитория используют [Makefile](authMicro/Makefile). Для интеграционных и сквозных тестов нужен Docker.

```bash
make -C authMicro test-unit
make -C authMicro test-integration
make -C authMicro test-e2e
make -C authMicro test
```

В [модульных тестах регистрации](authMicro/internal/service/registration_test.go) остались ожидания вызова `CleanExpired`. Текущая реализация использует задания `pg_cron` для очистки сессий, поэтому эти проверки падают.

<details>
<summary>Отладка с Delve и обновление Swagger</summary>

Из корня репозитория запустите стенд с дополнительной конфигурацией. Порты Delve по умолчанию — `40000` для Authnode и `40001` для сервиса аккаунтов.

```bash
cd sample
docker compose -f docker-compose.yml -f docker-compose.debug.yml up -d --build
```

Для обновления [документации API](authMicro/docs/) после правки аннотаций запустите из корня репозитория команду с установленным `swag`.

```bash
cd authMicro
swag init -g internal/infrastructure/inbound/rest/router.go --parseDependency --parseInternal
```

</details>
