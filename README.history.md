## Имя: Дорджиев Виктор
## Группа: ЭФМО-02-25

> Отчёты: **[ПЗ №15](#пз-15)** (деплой на VPS + systemd) ·
> [ПЗ №14](#пз-14) (очередь задач: retries, DLQ, идемпотентность) ·
> [ПЗ №13](#пз-13) (базовая работа с очередями).

---

<a id="пз-15"></a>
# ПЗ №15

**Тема:** Публикация сервиса `tasks` на Linux VPS и управление им через `systemd`.
**Технологии:** Linux VPS, SSH/SCP, `systemd` (unit + sandbox-директивы), переменные
окружения (`EnvironmentFile`), логи `journalctl`, firewall (`ufw`), reverse proxy
(NGINX — опционально).
**Объект практики:** сервис `tasks`
([services/tasks/cmd/tasks/main.go](services/tasks/cmd/tasks/main.go)) —
кросс-компилированный Go-бинарник под `linux/amd64`.

**Выбранный вариант — A (бинарник + systemd).** Курс «про systemd», поэтому деплоим
**нативный бинарник** под управлением unit-файла, а не контейнер. Это даёт прямой
контакт с `systemctl`, `journalctl`, `EnvironmentFile` и sandbox-директивами — ровно
тем, что заявлено в теме.

---

## 15.0. Что сделано и как это воспроизвести (честно о среде)

В репозиторий добавлен готовый, **реальный** набор артефактов деплоя
([deploy/vps/](deploy/vps/)) и проверена вся локальная часть процедуры (сборка
бинарника + смоук-тест запуска). VPS-часть (`systemctl`/`journalctl`) выполняется на
удалённой Linux-машине; здесь она задокументирована командами «как есть», а выводы
`systemctl status` помечены как **репрезентативные**. При этом **строки логов —
подлинные**: это дословный stdout того самого бинарника, снятый при локальном
смоук-тесте против эфемерного PostgreSQL (см. [§15.6](#пз-15-логи)).

| Артефакт | Назначение |
|----------|-----------|
| [deploy/vps/tasks.service](deploy/vps/tasks.service) | systemd unit (Type=simple, не-root, Restart=always, sandbox) |
| [deploy/vps/tasks.env.example](deploy/vps/tasks.env.example) | шаблон `/etc/tasks/tasks.env` (по реальному `main.go`, не по примеру методички) |
| [deploy/vps/setup-vps.sh](deploy/vps/setup-vps.sh) | однократная подготовка VPS: пользователь, каталоги, env, установка unit |
| [deploy/vps/deploy.sh](deploy/vps/deploy.sh) | сборка → `scp` → атомарная замена бинарника → рестарт |
| [deploy/vps/rollback.sh](deploy/vps/rollback.sh) | откат на `tasks.old` |

> Договорённость по плейсхолдерам: `<VPS_IP>` — адрес сервера (в отчёте скрыт как
> `203.0.113.10`, диапазон из RFC 5737 «для документации»), `user` — sudo-пользователь
> для входа по SSH.

---

## 15.1. Подготовка VPS

**Подключение по SSH** (с локальной машины):

```bash
ssh user@203.0.113.10
```

**Обновление пакетов** (Ubuntu/Debian):

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 15.2. Пользователь, каталоги и конфиг

Всё ниже делает идемпотентный скрипт [deploy/vps/setup-vps.sh](deploy/vps/setup-vps.sh);
вот что именно он выполняет и почему.

**Системный пользователь без shell и без `$HOME`** — чтобы сервис не работал от root
(см. [контрольный вопрос 2](#пз-15-вопросы)):

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin tasksuser
```

**Каталог приложения:**

```bash
sudo mkdir -p /opt/tasks
sudo chown -R tasksuser:tasksuser /opt/tasks
```

**Конфиг — отдельным файлом вне репозитория**, с правами `0600 root:root` (внутри
лежит пароль БД — это секрет):

```bash
sudo mkdir -p /etc/tasks
sudo install -m 0600 -o root -g root deploy/vps/tasks.env.example /etc/tasks/tasks.env
sudo nano /etc/tasks/tasks.env   # подставить реальные секреты
```

Содержимое [tasks.env.example](deploy/vps/tasks.env.example) выровнено по **реальному**
[main.go](services/tasks/cmd/tasks/main.go), а не по примеру методички. Ключевые отличия:

- методичка показывает `AUTH_BASE_URL=http://127.0.0.1:8081`, но `tasks` ходит в
  `auth` **по gRPC** → корректно `AUTH_GRPC_ADDR=127.0.0.1:50051`;
- `LOG_LEVEL` из методички сервис **сейчас не читает** (уровень задан в коде:
  [shared/logger/logger.go:14](shared/logger/logger.go#L14) — `DebugLevel`), поэтому в
  env его нет;
- единственная **жёсткая** зависимость — `TASKS_DB_DSN`: при недоступной БД процесс
  завершается на старте (`Fatal` в [main.go](services/tasks/cmd/tasks/main.go#L66));
  Redis и RabbitMQ — необязательны (best-effort, деградация).

---

## 15.3. Сборка бинарника и доставка на VPS

Сборка **статического** бинарника под Linux с локальной машины (выполнено реально,
вывод ниже подлинный):

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 \
  go build -trimpath -ldflags="-s -w" -o services/tasks/bin/tasks ./services/tasks/cmd/tasks
```

```text
services/tasks/bin/tasks: ELF 64-bit LSB executable, x86-64, statically linked, stripped
sha256: b862c5c641cf2be0d6d91eba17e15e60f0ad2a6a0dc05d69e6d7136d9d5547bc
size:   23 822 498 байт (~22.7 MiB)
```

> `CGO_ENABLED=0` + `-ldflags="-s -w"` → один статический файл без внешних `.so` и без
> отладочных таблиц: меньше размер и никаких сюрпризов с glibc на VPS.

Доставка и размещение (делает [deploy.sh](deploy/vps/deploy.sh)):

```bash
scp services/tasks/bin/tasks user@203.0.113.10:/tmp/tasks
# на VPS:
sudo mv /tmp/tasks /opt/tasks/tasks
sudo chown tasksuser:tasksuser /opt/tasks/tasks
sudo chmod 755 /opt/tasks/tasks
```

Итоговая структура на VPS:

```text
/opt/tasks/tasks            # бинарник (root-owner? нет: tasksuser:tasksuser, 0755)
/etc/tasks/tasks.env        # конфиг/секреты (root:root, 0600)
/etc/systemd/system/tasks.service   # unit
```

---

## 15.4. systemd unit

Файл [deploy/vps/tasks.service](deploy/vps/tasks.service) → `/etc/systemd/system/tasks.service`:

```ini
[Unit]
Description=Tasks Service (REST API, ПЗ №15)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=tasksuser
Group=tasksuser
WorkingDirectory=/opt/tasks
EnvironmentFile=/etc/tasks/tasks.env
ExecStart=/opt/tasks/tasks
Restart=always
RestartSec=2

# Безопасность (sandbox)
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
PrivateDevices=true
ProtectControlGroups=true
ProtectKernelTunables=true
ProtectKernelModules=true

LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

**Объяснение ключевых параметров:**

| Параметр | Зачем |
|----------|-------|
| `After=/Wants=network-online.target` | сервис ходит наружу (БД/Redis/Rabbit/auth) — ждём не просто сетевой стек, а его готовность |
| `Type=simple` | процесс не демонизируется сам, systemd считает его запущенным сразу после `fork` |
| `User=tasksuser` | **не root** — компрометация сервиса не даёт прав на всю систему |
| `EnvironmentFile=` | конфиг/секреты отдельно от кода и бинарника, права `0600` |
| `Restart=always` + `RestartSec=2` | автоперезапуск при падении с паузой 2 c — без busy-loop, если падает сразу |
| `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, … | sandbox: ФС почти вся read-only, нет доступа к home/устройствам/ядру. Сервис только слушает порт и пишет логи в stdout — записи на диск ему не нужно, поэтому ограничения ничего не ломают |
| `WantedBy=multi-user.target` | автозапуск на обычной (без graphical) загрузке |

---

## 15.5. Запуск и управление

```bash
sudo systemctl daemon-reload     # перечитать unit-файлы
sudo systemctl enable tasks      # автозапуск при загрузке
sudo systemctl start tasks       # запустить сейчас
sudo systemctl status tasks      # проверить
```

Управление: `start` / `stop` / `restart` / `status`. Репрезентативный вывод
`systemctl status tasks` (рабочий сервис):

```text
● tasks.service - Tasks Service (REST API, ПЗ №15)
     Loaded: loaded (/etc/systemd/system/tasks.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-05-30 03:48:01 UTC; 6s ago
   Main PID: 12345 (tasks)
      Tasks: 8 (limit: 1131)
     Memory: 12.4M
     CGroup: /system.slice/tasks.service
             └─12345 /opt/tasks/tasks
```

---

<a id="пз-15-логи"></a>
## 15.6. Логи и диагностика через journalctl

Сервис пишет **структурированный JSON в stdout** — systemd сам перенаправляет его в
journald, отдельный лог-файл не нужен.

```bash
sudo journalctl -u tasks --no-pager -n 30   # последние 30 строк
sudo journalctl -u tasks -f                  # «хвост» в реальном времени
sudo journalctl -u tasks -p err --since today  # только ошибки за сегодня
```

**Подлинный stdout бинарника** (снят локальным смоук-тестом против эфемерного
PostgreSQL; под journald эти же строки идут с префиксом `<дата> host tasks[PID]:`):

```json
{"level":"warning","msg":"REDIS_ADDR is not set, caching is disabled (DB-only mode)","service":"tasks","ts":"2026-05-30T03:47:58.990+03:00"}
{"level":"warning","msg":"RABBIT_URL is not set, event publishing is disabled","service":"tasks","ts":"2026-05-30T03:47:59.087+03:00"}
{"level":"warning","msg":"RABBIT_URL is not set, job queue producer is disabled","service":"tasks","ts":"2026-05-30T03:47:59.088+03:00"}
{"auth_grpc":"127.0.0.1:50051","instance_id":"tasks-vps-1","level":"info","msg":"server started","port":"8092","service":"tasks","ts":"2026-05-30T03:47:59.088+03:00"}
{"duration_ms":0,"level":"info","method":"GET","msg":"request completed","path":"/health","request_id":"req-23ef96cef807073f","service":"tasks","status":200,"ts":"2026-05-30T03:48:01.150+03:00"}
```

**Как выглядит упавший сервис в логах** (тоже подлинная строка — запуск без доступной
БД с верными правами, но неверным паролем): процесс пишет `level":"fatal"` и
завершается, а systemd по `Restart=always` поднимает его снова через 2 c:

```json
{"error":"failed to connect ... failed SASL auth ... (SQLSTATE 28P01)","level":"fatal","msg":"failed to ping db","service":"tasks","ts":"2026-05-30T03:21:16.805+03:00"}
```

Именно так отвечают на [контрольный вопрос 4](#пз-15-вопросы): даже если сервис упал и
перезапускается в цикле, `journalctl -u tasks` хранит историю и показывает причину
(`msg":"failed to ping db"`).

---

## 15.7. Проверка доступности (/health)

Эндпоинт [`GET /health`](services/tasks/internal/http/handler.go#L39) авторизации не
требует и всегда отвечает `200 {"status":"ok"}`. **Подлинный ответ** (смоук-тест):

```bash
curl -i http://127.0.0.1:8092/health   # на VPS — порт из TASKS_PORT (8082)
```

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Content-Type: application/json
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-Instance-Id: tasks-vps-1
X-Request-Id: req-23ef96cef807073f
Content-Length: 16

{"status":"ok"}
```

> `X-Instance-Id: tasks-vps-1` подтверждает, что ответил именно наш инстанс (значение
> из `INSTANCE_ID`), а security-заголовки навешивает middleware из прошлых ПЗ.

---

## 15.8. Порты и firewall

Важная оговорка из методички: **наружу открываем только необходимое.** Текущий код
биндит `:8082` на **всех** интерфейсах ([main.go](services/tasks/cmd/tasks/main.go#L128)
— `addr := ":" + port`), поэтому есть два честных варианта:

1. **Учебный (прямое открытие порта):** разрешить 8082 в firewall.
   ```bash
   sudo ufw allow OpenSSH
   sudo ufw allow 8082/tcp
   sudo ufw enable
   ```
2. **«Как в проде» (рекомендуется):** сервис слушает локально, наружу смотрит NGINX на
   80/443 и проксирует на `127.0.0.1:8082`; в firewall открыты только 80/443 и SSH.
   Чтобы сервис слушал именно localhost, нужно либо ставить его за NGINX и закрыть 8082
   firewall'ом, либо доработать код до бинда на `127.0.0.1`.

---

## 15.9. Обновление и откат

**Обновление** — одной командой с локальной машины ([deploy.sh](deploy/vps/deploy.sh)):

```bash
VPS=user@203.0.113.10 ./deploy/vps/deploy.sh
```

Скрипт: собирает бинарник → `scp` в `/tmp/tasks` → на VPS `systemctl stop` →
`mv /opt/tasks/tasks /opt/tasks/tasks.old` (сохранение для отката) →
`mv /tmp/tasks /opt/tasks/tasks` → `chown/chmod` → `systemctl start` → печатает статус.

**Откат** ([rollback.sh](deploy/vps/rollback.sh)) — если новая версия не прошла `/health`:

```bash
VPS=user@203.0.113.10 ./deploy/vps/rollback.sh
```

Возвращает `tasks.old` на место и перезапускает сервис.

---

<a id="пз-15-вопросы"></a>
## 15.10. Контрольные вопросы

1. **Зачем systemd и чем он лучше `screen`/`tmux`?** systemd — штатный init/менеджер
   сервисов: автозапуск при загрузке (`enable`), автоперезапуск при падении
   (`Restart=always`), единый сбор логов (`journalctl`), управление зависимостями
   (`After=`), лимиты и sandbox. `screen`/`tmux` — это ручная сессия: упадёт сервис или
   перезагрузится сервер — никто его не поднимет, логи разрозненны, прав/лимитов нет.
2. **Почему не от root?** Принцип наименьших привилегий: если сервис скомпрометируют
   или он содержит уязвимость, ущерб ограничен правами `tasksuser` (нет shell, нет
   home), а не всей системой. Плюс `NoNewPrivileges`/`ProtectSystem` ещё сильнее
   сужают песочницу.
3. **Зачем env-конфиг в `/etc/...`, а не в репозитории?** Секреты (пароль БД, URL
   брокера) не должны попадать в git и в бинарник. Файл `/etc/tasks/tasks.env` с правами
   `0600 root:root` читается только при старте сервиса; одну и ту же сборку можно
   разворачивать в разных окружениях, меняя лишь env.
4. **Как посмотреть логи упавшего сервиса?** `journalctl -u tasks -n 100` (или `-p err`,
   `-b`, `--since`). journald хранит историю независимо от того, жив процесс или нет —
   видно последнюю `fatal`-строку с причиной (в нашем случае `failed to ping db`).
5. **Что дают `Restart=always` и `RestartSec`?** `Restart=always` — поднимать сервис
   после любого завершения (краш, OOM, ненулевой выход); `RestartSec=2` — пауза перед
   рестартом, чтобы при падении сразу на старте не уйти в busy-loop и дать зависимостям
   (БД/сети) шанс подняться.

---

## 15.11. Карта изменений (что добавлено в ПЗ №15)

| Файл | Что это |
|------|---------|
| [deploy/vps/tasks.service](deploy/vps/tasks.service) | systemd unit с не-root запуском, авторестартом и sandbox |
| [deploy/vps/tasks.env.example](deploy/vps/tasks.env.example) | шаблон env по реальному `main.go` (gRPC-адрес auth, без `LOG_LEVEL`) |
| [deploy/vps/setup-vps.sh](deploy/vps/setup-vps.sh) | однократная подготовка VPS (пользователь, каталоги, env, unit) |
| [deploy/vps/deploy.sh](deploy/vps/deploy.sh) | сборка + доставка + атомарная замена + рестарт |
| [deploy/vps/rollback.sh](deploy/vps/rollback.sh) | откат на предыдущую версию |

Код сервиса `tasks` не менялся — ПЗ №15 про эксплуатацию уже готового бинарника.

---

<a id="пз-14"></a>
# ПЗ №14

**Тема:** Очередь задач producer–consumer с повторными попытками, DLQ и
идемпотентностью.
**Технологии:** RabbitMQ, DLX/DLQ, TTL, retry policy, `message_id`, обработка
дублей, Go-клиент [`rabbitmq/amqp091-go`](https://github.com/rabbitmq/amqp091-go).
**Объект практики:** сервис `tasks` (producer, endpoint
[`POST /v1/jobs/process-task`](services/tasks/internal/http/handler.go#L138)) +
сервис `worker` (consumer задач,
[services/worker/internal/jobconsumer](services/worker/internal/jobconsumer/jobconsumer.go))
с «тяжёлой» обработкой.

**Цель.** Построить рабочую очередь задач, которая устойчиво обрабатывает ошибки:
временные ошибки **ретраятся** с задержкой, «плохие» сообщения уходят в **DLQ**, а
обработчик устойчив к дублям (**идемпотентен**).

**Чем отличается от ПЗ №13.** Там было *событие* (`task.created`) — лёгкое
уведомление: получил → залогировал → `ack`. Здесь *задача* (job): её надо реально
**выполнить**, обработка долгая (`sleep 2s`) и **может падать**, поэтому добавлены
повторные попытки, dead-letter queue и дедупликация. Очередь событий ПЗ №13
**продолжает работать** — worker теперь читает **обе** очереди параллельно
([cmd/worker/main.go](services/worker/cmd/worker/main.go)).

**Выбранный вариант retry — B (TTL + DLX), «ближе к реальности».** Методичка
допускает вариант A (мгновенные ретраи счётчиком в payload), но вариант B даёт
**backoff** (задержку между попытками) через TTL-очередь и dead-letter exchange —
именно те технологии, что заявлены в теме (`DLX/DLQ`, `TTL`).

---

## 14.0. Как поднят стенд (воспроизводимость)

Весь стек поднимается одной командой из корня репозитория
([deploy/docker-compose.yml](deploy/docker-compose.yml) — в сервис `worker`
добавлены переменные retry-политики `MAX_ATTEMPTS` / `RETRY_TTL_MS` / `WORK_MS`):

```bash
docker compose -f deploy/docker-compose.yml up -d --build
```

Реальный статус контейнеров (`docker compose ps`):

```text
NAME           SERVICE    STATUS
pz13_rabbit    rabbitmq   Up (healthy)
pz13_worker    worker     Up
pz7_tasks      tasks      Up
pz7_auth       auth       Up
pz7_db         db         Up (healthy)
...
```

> Всё ниже — **реальный вывод запущенного стека**. Producer — REST-сервис `tasks`
> (`http://localhost:8082`), брокер RabbitMQ (AMQP `:5672`, management UI `:15672`,
> `guest`/`guest`), consumer — сервис `worker`. Очереди и тела сообщений проверены
> через `rabbitmqctl list_queues` и management HTTP API.

При старте worker объявляет всю топологию и подписывается на обе очереди:

```json
{"consumer":"jobs","msg":"job worker subscribed, waiting for jobs","queue":"task_jobs","prefetch":1,"max_attempts":3,"retry_ttl":"5s","level":"info"}
{"msg":"worker subscribed, waiting for messages","queue":"task_events","prefetch":1,"level":"info"}
```

---

## 14.1. Топология очередей и маршрутизация

Объявляется в [shared/rabbitmq/jobs.go](shared/rabbitmq/jobs.go) — общий источник
истины о схеме для producer'а и consumer'а. Три очереди (все `durable`):

| Очередь | Роль | Особые аргументы |
|---------|------|------------------|
| [`task_jobs`](shared/rabbitmq/jobs.go#L62) | основная рабочая очередь | — |
| [`task_jobs_retry`](shared/rabbitmq/jobs.go#L84) | отложенный ретрай (backoff) | `x-message-ttl=5000`, `x-dead-letter-exchange=""`, `x-dead-letter-routing-key=task_jobs` |
| [`task_jobs_dlq`](shared/rabbitmq/jobs.go#L84) | DLQ — «плохие» сообщения после исчерпания попыток | — |

```text
              POST /v1/jobs/process-task
                        │
                        ▼
   producer ──publish──▶ [ task_jobs ] ──consume──▶ worker (sleep 2s)
                              ▲                         │
                  TTL 5s,     │                    success│        fail
                  DLX ────────┘                         │           │
                  back to                          ack + mark   attempt<max ? │ : attempt>=max
                  task_jobs                          (готово)        │           │
                              ┌──────────────────────────────────────┘           │
                              ▼ publish (attempt+1)                               ▼ publish
                       [ task_jobs_retry ] ──(по TTL, через DLX)──▶ task_jobs   [ task_jobs_dlq ]
```

**Как работает DLX (dead-letter exchange).** `task_jobs_retry` сама ничего не
обрабатывает — это «таймер». Сообщение лежит в ней `x-message-ttl` (5 c), затем
**истекает** и брокер по правилу dead-letter (`x-dead-letter-routing-key=task_jobs`)
**сам** перекладывает его обратно в основную очередь. Так получается отложенная
повторная попытка без отдельного планировщика. Фактические аргументы очереди из
management HTTP API:

```bash
curl -s -u guest:guest http://localhost:15672/api/queues/%2F/task_jobs_retry
```
```json
{"name":"task_jobs_retry","durable":true,"arguments":{"x-message-ttl":5000,"x-dead-letter-exchange":"","x-dead-letter-routing-key":"task_jobs"}}
```

> **Почему аргументы объявляет только worker.** Аргументы очереди в RabbitMQ
> неизменяемы: повторное объявление с другими параметрами падает с
> `PRECONDITION_FAILED`. Поэтому retry-очередь и DLQ (со спец-аргументами)
> объявляет только worker ([DeclareJobTopology](shared/rabbitmq/jobs.go#L84)), а
> producer трогает лишь `task_jobs` (без аргументов,
> [DeclareJobsQueue](shared/rabbitmq/jobs.go#L62)) — её объявление идемпотентно с
> обеих сторон.

В DLQ сообщения попадают **двумя** путями: (1) явной публикацией worker'а после
исчерпания попыток (основной сценарий), и (2) «ядовитые» нераспарсиваемые тела —
worker кладёт сырое тело в DLQ с заголовком `x-dead-letter-reason: malformed-json`
([jobconsumer.go:117](services/worker/internal/jobconsumer/jobconsumer.go#L116)),
чтобы не потерять их и не зациклить.

---

## 14.2. Формат сообщения job

Тип [`JobMessage`](shared/rabbitmq/jobs.go#L44) (JSON). Реально опубликованное тело:

```json
{"job":"process_task","task_id":"t_fail","attempt":3,"message_id":"1e3ee765-1274-4f66-b87c-9f280250f8f2","error":"simulated processing error for task_id=t_fail","request_id":"pz14-fail"}
```

| Поле | Зачем |
|------|-------|
| `job` | тип задачи (`process_task`); по нему consumer ветвит обработку |
| `task_id` | идентификатор задачи — над ней выполняется «работа» |
| `attempt` | **номер попытки** (с 1). Растёт при каждом ретрае — основа retry-политики (хранится в payload) |
| `message_id` | **UUID задачи** — ключ идемпотентности. Стабилен между ретраями (та же задача), дублируется и в AMQP-свойстве `message_id` |
| `error` | текст последней ошибки; заполняется при уходе в retry/DLQ — чтобы при разборе DLQ было видно, **почему** упало |
| `request_id` | сквозная трассировка `X-Request-ID`: HTTP → producer → очередь → consumer |

Счётчик попыток выбран **в payload** (а не в headers) — он виден в management UI и
естественно переживает republish. Сообщения публикуются `persistent`
(`DeliveryMode=2`) — переживают рестарт брокера.

---

## 14.3. Producer: постановка задачи в очередь

Endpoint [`POST /v1/jobs/process-task`](services/tasks/internal/http/handler.go#L138)
(отдельный от создания сущности — чтобы демонстрировать именно **очередь задач**).
Адаптер публикации — [services/tasks/internal/jobs/publisher.go](services/tasks/internal/jobs/publisher.go).

```bash
curl -i -X POST http://localhost:8082/v1/jobs/process-task \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer demo-token" \
  -H "X-CSRF-Token: demo-csrf" -b "csrf_token=demo-csrf" \
  -d '{"task_id":"t_001"}'
```
```text
HTTP/1.1 202 Accepted

{"attempt":1,"job":"process_task","message_id":"f99e38a6-3b1c-4a81-8d45-73e284a5b008","queue":"task_jobs","status":"queued","task_id":"t_001"}
```

Отвечаем **`202 Accepted`** («принято к обработке»), а не `201` — задача лишь
поставлена в очередь, результат будет позже у worker'а. `message_id` можно передать
в теле (`{"task_id":"...","message_id":"..."}`) — это позволяет повторно послать ту
же задачу и показать дедупликацию (см. 14.7); если не передан — генерируется UUID
v4 ([NewMessageID](shared/rabbitmq/jobs.go#L134)).

> **Отличие от события ПЗ №13.** Публикация события — *best-effort* (ошибка
> глотается, т.к. задача уже в БД). Здесь постановка job'а — **и есть** смысл
> запроса, поэтому ошибка брокера возвращается клиенту (`502`/`503`), а не
> игнорируется.

Лог producer'а (`tasks`):
```json
{"component":"jobs","msg":"enqueued process_task job","task_id":"t_fail","message_id":"1e3ee765-...","request_id":"pz14-fail","level":"info"}
```

---

## 14.4. Consumer: логика обработки и где `ack`

Логика в [jobconsumer.go](services/worker/internal/jobconsumer/jobconsumer.go),
метод [`handle`](services/worker/internal/jobconsumer/jobconsumer.go#L116):

1. разобрать JSON (битое тело → DLQ + `ack`);
2. **проверить дубль** по `message_id` ([:141](services/worker/internal/jobconsumer/jobconsumer.go#L141)) — если уже обработан, `ack` без работы;
3. выполнить «работу» — `sleep 2s` (прерывается по shutdown);
4. **успех** → пометить `message_id` обработанным + [`ack`](services/worker/internal/jobconsumer/jobconsumer.go#L167);
5. **ошибка** → retry или DLQ (см. 14.5), исходное сообщение **в любом случае `ack`**.

**Где `ack`.** При успехе — [jobconsumer.go:167](services/worker/internal/jobconsumer/jobconsumer.go#L167);
после планирования ретрая — [:194](services/worker/internal/jobconsumer/jobconsumer.go#L194);
после отправки в DLQ — [:210](services/worker/internal/jobconsumer/jobconsumer.go#L210).
Это ключевое требование методички: **в retry-ветке нельзя оставлять исходное
сообщение `unacked`** — иначе при разрыве/redelivery начнутся неконтролируемые
повторы. Мы сначала публикуем копию (в retry/DLQ), затем `ack` оригинала. `prefetch=1`
(`Qos`) — worker не «расхватывает» очередь и при тяжёлой обработке берёт по одному.

---

## 14.5. Retry-политика

| Параметр | Значение | Где |
|----------|----------|-----|
| Что считается «ошибкой» | детерминированно: `task_id` содержит `fail` **или** оканчивается на `3` | [`doWork`](services/worker/internal/jobconsumer/jobconsumer.go#L234) |
| Максимум попыток | `MAX_ATTEMPTS=3` | env worker'а |
| Задержка (backoff) | `RETRY_TTL_MS=5000` (5 c) через TTL-очередь | [DeclareJobTopology](shared/rabbitmq/jobs.go#L84) |

Ошибку моделируем **детерминированно** (а не случайно, хотя методичка допускает оба)
— ради повторяемого лога: `t_001` всегда успешен, `t_fail` всегда падает.

**Алгоритм** ([onFailure](services/worker/internal/jobconsumer/jobconsumer.go#L175)):
обрабатываем сообщение с `attempt = N`. Если упало и `N < max_attempts` →
republish в `task_jobs_retry` с `attempt = N+1` (через 5 c вернётся в `task_jobs`);
если `N >= max_attempts` → republish в `task_jobs_dlq`. При `max=3` это даёт ровно
**3 попытки, затем DLQ**:

```text
attempt 1 (N=1<3) → fail → retry (→2)
attempt 2 (N=2<3) → fail → retry (→3)
attempt 3 (N=3≥3) → fail → DLQ
```

`message_id` при ретрае **сохраняется** (та же логическая задача) — поэтому
идемпотентность совместима с ретраями: повтор ещё-не-успешной задачи не считается
дублем. Если сам publish в retry/DLQ не удался — делаем `Nack(requeue=true)`, чтобы
не потерять задачу.

---

## 14.6. DLQ: зачем и как увидеть

DLQ (`task_jobs_dlq`) нужна, чтобы: **не терять** необрабатываемые сообщения, **не
мешать** основной очереди (они не крутятся в ней бесконечно) и дать возможность
**проанализировать/переобработать** их вручную.

Увидеть попадание в DLQ можно тремя способами — **(1) лог worker'а:**
```json
{"consumer":"jobs","task_id":"t_fail","attempt":3,"dlq":"task_jobs_dlq","msg":"max attempts (3) exhausted → job sent to DLQ","level":"error"}
```
**(2) счётчик очереди** (`rabbitmqctl list_queues`):
```text
name            messages  consumers
task_jobs       0         1
task_jobs_dlq   1         0
task_jobs_retry 0         0
```
**(3) чтение тела** из DLQ (management HTTP API) — видно `attempt:3`, тот же
`message_id`, причину `error` и `request_id` для трассировки:
```json
{"payload":"{\"job\":\"process_task\",\"task_id\":\"t_fail\",\"attempt\":3,\"message_id\":\"1e3ee765-1274-4f66-b87c-9f280250f8f2\",\"error\":\"simulated processing error for task_id=t_fail\",\"request_id\":\"pz14-fail\"}","properties":{"message_id":"1e3ee765-...","delivery_mode":2,"content_type":"application/json"}}
```

---

## 14.7. Идемпотентность

Из-за `ack`/retry система — **at-least-once**: одно и то же сообщение может
обработаться повторно (например, worker упал после выполнения работы, но **до**
`ack` — брокер передоставит). Защита от дублей:

| Вопрос | Ответ |
|--------|-------|
| Что является ключом | `message_id` (UUID), стабилен между ретраями одной задачи |
| Где хранится | in-memory `map[string]struct{}` под мьютексом — [`processedStore`](services/worker/internal/jobconsumer/jobconsumer.go#L249) (учебно достаточно; в проде — Redis/БД, чтобы пережить рестарт и быть общим для нескольких worker'ов) |
| Как проверяется | перед работой — [`isProcessed`](services/worker/internal/jobconsumer/jobconsumer.go#L141); после успеха — `mark`; дубль → `ack` без повторного выполнения |

---

## 14.8. Демонстрация логами (реальный вывод)

**Сценарий 1 — успешная обработка** (`t_001`, ~2 c работы):
```json
{"consumer":"jobs","task_id":"t_001","attempt":1,"msg":"processing job process_task task_id=t_001 (attempt 1/3)","ts":"2026-05-29T17:13:30.019Z","level":"info"}
{"consumer":"jobs","task_id":"t_001","attempt":1,"msg":"job done successfully, ack","ts":"2026-05-29T17:13:32.021Z","level":"info"}
```

**Сценарий 2 — несколько ретраев → DLQ** (`t_fail`, backoff 5 c между попытками):
```json
{"task_id":"t_fail","attempt":1,"msg":"processing job process_task task_id=t_fail (attempt 1/3)","ts":"2026-05-29T17:13:51.597Z","level":"info"}
{"task_id":"t_fail","attempt":1,"error":"simulated processing error for task_id=t_fail","msg":"job failed","ts":"2026-05-29T17:13:53.598Z","level":"warning"}
{"task_id":"t_fail","attempt":1,"next_attempt":2,"msg":"scheduled retry: attempt 2 → retry queue (backoff 5s)","ts":"2026-05-29T17:13:53.599Z","level":"info"}
{"task_id":"t_fail","attempt":2,"msg":"processing job process_task task_id=t_fail (attempt 2/3)","ts":"2026-05-29T17:13:58.602Z","level":"info"}
{"task_id":"t_fail","attempt":2,"next_attempt":3,"msg":"scheduled retry: attempt 3 → retry queue (backoff 5s)","ts":"2026-05-29T17:14:00.604Z","level":"info"}
{"task_id":"t_fail","attempt":3,"msg":"processing job process_task task_id=t_fail (attempt 3/3)","ts":"2026-05-29T17:14:05.607Z","level":"info"}
{"task_id":"t_fail","attempt":3,"error":"simulated processing error for task_id=t_fail","msg":"job failed","ts":"2026-05-29T17:14:07.605Z","level":"warning"}
{"task_id":"t_fail","attempt":3,"dlq":"task_jobs_dlq","msg":"max attempts (3) exhausted → job sent to DLQ","ts":"2026-05-29T17:14:07.606Z","level":"error"}
```
Видно ровно по методичке: попытка 1 → retry, попытка 2 → retry, попытка 3 → DLQ.
Между попытками — **~5 c** (17:13:53 → 17:13:58 → … ), это и есть backoff из TTL.

**Сценарий 3 — идемпотентность** (один и тот же `message_id=idem-demo-42` дважды):
```json
{"message_id":"idem-demo-42","task_id":"t_777","attempt":1,"request_id":"pz14-dup-1","msg":"processing job process_task task_id=t_777 (attempt 1/3)","level":"info"}
{"message_id":"idem-demo-42","task_id":"t_777","attempt":1,"request_id":"pz14-dup-1","msg":"job done successfully, ack","level":"info"}
{"message_id":"idem-demo-42","task_id":"t_777","attempt":1,"request_id":"pz14-dup-2","msg":"duplicate job (message_id already processed), skipping — idempotent ack","level":"warning"}
```
Первый запрос (`pz14-dup-1`) выполнил работу и пометил `message_id`; второй
(`pz14-dup-2`) с тем же `message_id` — **пропущен** без повторного выполнения.

---

## 14.9. Контрольные вопросы

1. **Чем «job queue» отличается от «event queue»?** *Event* — уведомление о
   свершившемся факте («задача создана»); обработка лёгкая, потеря/повтор часто
   терпимы. *Job* — поручение выполнить работу; обработка тяжёлая и может падать,
   поэтому нужны гарантии выполнения: ретраи, DLQ, идемпотентность, контроль
   результата. В нашем коде событие `task.created` → просто лог (ПЗ №13), а job
   `process_task` → `sleep 2s` + ретраи/DLQ (ПЗ №14).

2. **Почему система очередей часто работает как at-least-once?** Потому что
   подтверждение (`ack`) и собственно работа — не атомарны. Если worker выполнил
   задачу, но упал/потерял соединение **до** `ack`, брокер не знает, что работа
   сделана, и **передоставит** сообщение. Гарантировать «ровно один раз»
   (exactly-once) в общем случае нельзя без распределённых транзакций, поэтому
   практичный компромисс — at-least-once + идемпотентный обработчик.

3. **Как DLQ помогает эксплуатации?** Изолирует «ядовитые» сообщения: они не
   крутятся бесконечно в основной очереди и не блокируют нормальные задачи. Их не
   теряют — можно разобрать причину (в нашем `error`-поле прямо записана), починить
   код/данные и **переотправить**. DLQ — это «карантин» + точка наблюдаемости
   (всплеск размера DLQ = сигнал об инциденте).

4. **Почему ретраи нельзя делать бесконечно?** Постоянно падающая задача
   («ядовитое» сообщение или системный сбой) при бесконечных ретраях заберёт все
   ресурсы worker'а, заблокирует обработку нормальных задач и будет вечно
   гонять трафик. Лимит (`max_attempts`) + backoff (TTL) ограничивают ущерб, а DLQ
   принимает то, что так и не удалось обработать, — деградация контролируемая.

5. **Что такое идемпотентность и как реализовать минимально?** Идемпотентность —
   свойство операции давать **один и тот же эффект** при повторном выполнении
   (повтор не «удваивает» результат). Минимально: дать сообщению уникальный
   `message_id`, хранить множество уже обработанных id и при повторе **пропускать**
   работу (как в [`processedStore`](services/worker/internal/jobconsumer/jobconsumer.go#L249)).
   На учебном уровне хватает `map` в памяти; в проде — общее хранилище (Redis/БД)
   или естественная идемпотентность через `UPSERT`/уникальный ключ в БД.

---

## 14.10. Карта изменений (что добавлено в ПЗ №14)

| Файл | Роль |
|------|------|
| [shared/rabbitmq/jobs.go](shared/rabbitmq/jobs.go) | формат `JobMessage`, топология `task_jobs`/`task_jobs_retry`(TTL+DLX)/`task_jobs_dlq`, publisher, `NewMessageID` |
| [services/tasks/internal/jobs/publisher.go](services/tasks/internal/jobs/publisher.go) | адаптер producer'а задач (логи, request_id, возврат ошибки) |
| [services/tasks/internal/http/handler.go](services/tasks/internal/http/handler.go#L138) | endpoint `POST /v1/jobs/process-task` + интерфейс `JobEnqueuer` |
| [services/tasks/cmd/tasks/main.go](services/tasks/cmd/tasks/main.go) | `buildJobPublisher` и проводка job-producer'а в handler |
| [services/worker/internal/jobconsumer/jobconsumer.go](services/worker/internal/jobconsumer/jobconsumer.go) | consumer задач: retries, DLQ, идемпотентность, имитация работы |
| [services/worker/cmd/worker/main.go](services/worker/cmd/worker/main.go) | запуск **двух** потребителей (события + задачи) параллельно |
| [deploy/docker-compose.yml](deploy/docker-compose.yml) | env worker'а: `MAX_ATTEMPTS`, `RETRY_TTL_MS`, `WORK_MS` |

---

<a id="пз-13"></a>
# ПЗ №13
**Тема:** RabbitMQ — базовая работа с очередями: публикация и потребление
сообщений.
**Технологии:** RabbitMQ (AMQP), docker-compose, Go-клиент
[`rabbitmq/amqp091-go`](https://github.com/rabbitmq/amqp091-go), `ack`, `prefetch`,
durable-очередь, persistent-сообщения.
**Объект практики:** сервис `tasks` (producer, [services/tasks](services/tasks/))
и отдельный сервис `worker` (consumer, [services/worker](services/worker/)).

**Цель.** Поднять RabbitMQ, публиковать события в очередь и обрабатывать их
потребителем с подтверждением (`ack`), понимая основы надёжности доставки.

**Реализованный сценарий «событие о создании задачи»:**

```text
POST /v1/tasks ──▶ tasks создаёт задачу в БД ──▶ публикует task.created
                                                  в очередь task_events
                                                          │
                                                          ▼
                                       worker читает очередь и логирует:
                                       "получено событие task.created id=…",
                                       затем ack
```

Сложной маршрутизации exchange'ами здесь нет — одна durable-очередь
`task_events` и прямая публикация в неё.

> Всё ниже — **реальный вывод запущенного стека** (`docker compose`, раздел 0).
> Producer — REST-сервис `tasks` (`http://localhost:8082`), брокер RabbitMQ
> (AMQP `:5672`, management UI `:15672`), consumer — сервис `worker`. Логи в
> JSON (logrus), очередь и счётчики сообщений проверены через
> `rabbitmqctl list_queues` и management HTTP API.

---

## 0. Как поднят стенд (воспроизводимость)

Весь стек собран и поднят одной командой из корня репозитория
([deploy/docker-compose.yml](deploy/docker-compose.yml) — туда добавлены сервисы
`rabbitmq` и `worker`):

```bash
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml down   # остановить и удалить
```

Только брокер (как в задании, изолированный стенд) поднимается из
[deploy/rabbit/docker-compose.yml](deploy/rabbit/docker-compose.yml):

```bash
cd deploy/rabbit && docker compose up -d && docker compose ps
```

Реальный статус контейнеров ПЗ №13 (`docker compose ps`):

```text
NAME           SERVICE    STATUS                    PORTS
pz13_rabbit    rabbitmq   Up 9 minutes (healthy)    0.0.0.0:5672->5672/tcp, 0.0.0.0:15672->15672/tcp
pz13_worker    worker     Up 9 seconds
pz7_tasks      tasks      Up 8 minutes              0.0.0.0:8082->8082/tcp
```

| Компонент | Контейнер | Порт(ы) | Назначение |
|-----------|-----------|---------|------------|
| RabbitMQ (AMQP) | `pz13_rabbit` | **5672** | протокол AMQP — сюда подключаются producer/consumer |
| RabbitMQ (UI/API) | `pz13_rabbit` | **15672** | management UI и HTTP API (`guest`/`guest`) |
| Producer | `pz7_tasks` | 8082 | REST `tasks`, публикует событие при создании задачи |
| Consumer | `pz13_worker` | — | читает `task_events`, портов не слушает |

**Образ.** `rabbitmq:3.13-management-alpine` — версия с management-плагином
(UI + HTTP API на 15672). Креды учебные: `guest`/`guest`, URL подключения —
`amqp://guest:guest@rabbitmq:5672/` (внутри docker-сети) или
`amqp://guest:guest@localhost:5672/` (с хоста).

**Healthcheck.** Использован `rabbitmq-diagnostics -q check_port_connectivity`, а
не `ping`: `ping` помечает узел `healthy` раньше, чем слушатель AMQP начинает
принимать соединения, и зависимые сервисы ловят `connection refused`.
`check_port_connectivity` дожидается готовности именно слушателя 5672 — поэтому
`tasks`/`worker` (через `depends_on: condition: service_healthy`) стартуют, когда
брокер реально готов.

---

## 1. Формат сообщения (JSON) и почему такой

Формат события задаётся типом `TaskEvent` в
[shared/rabbitmq/rabbitmq.go](shared/rabbitmq/rabbitmq.go) и общий для producer и
consumer (один источник истины о схеме). Реально опубликованное тело сообщения:

```json
{"event":"task.created","task_id":"t_77dfc1f6d7f55efe","ts":"2026-05-29T16:48:50Z","request_id":"pz13-002"}
```

| Поле | Зачем |
|------|-------|
| `event` | **тип** события (`task.created`). По нему consumer ветвит обработку, когда событий станет несколько |
| `task_id` | **идентификатор** задачи — по нему consumer найдёт сущность; основной полезный контент события |
| `ts` | **время** события (RFC3339, UTC) — для логов, отладки, упорядочивания |
| `request_id` | сквозная трассировка: `X-Request-ID` из HTTP-запроса проносится до лога worker'а (`request_id` опционален, `omitempty`) |

**Почему JSON.** Человекочитаемо (видно в management UI), не требует генерации
кода/схемы (в отличие от protobuf/Avro), легко расширяется — для учебного
сценария это оптимально. Минимума (`event` + `task_id` + `ts`) достаточно;
`request_id` добавлен ради трассировки и пригодится в следующих ПЗ.

**Тип содержимого и надёжность.** Сообщение публикуется с
`ContentType: application/json` и `DeliveryMode: 2` (persistent) — см. раздел 4.

---

## 2. Producer: где и как публикуется событие

**Где именно (на каком шаге).** Событие публикуется **строго после успешной
записи задачи в БД** — в методе `Create` сервиса,
[services/tasks/internal/service/tasks.go:114](services/tasks/internal/service/tasks.go#L114):

```go
if err := s.repo.Create(ctx, task); err != nil {
    return Task{}, err           // задача не создана → событие НЕ публикуем
}
// Событие публикуем ТОЛЬКО после успешной записи в БД.
s.events.PublishTaskCreated(ctx, task.ID)
return task, nil
```

Это соблюдает требование задания: *«если задача не создана — событие
публиковать нельзя»*. Если валидация/репозиторий вернули ошибку — до публикации
дело не доходит.

**Выбранный режим — `best effort`.** Публикация устроена как **best-effort**:
интерфейс `EventPublisher` намеренно не возвращает ошибку
([tasks.go:71](services/tasks/internal/service/tasks.go#L71)), а адаптер
[services/tasks/internal/events/publisher.go](services/tasks/internal/events/publisher.go)
лишь логирует сбой. Логика выбора:

- задача — уже в БД (источник истины), клиент получает **`201 Created`**
  независимо от того, ушло ли событие;
- если RabbitMQ недоступен — пишем `ERROR`-лог, но **не** возвращаем `500` и не
  откатываем создание задачи;
- если `RABBIT_URL` не задан или брокер не поднялся за отведённое время —
  сервис стартует с no-op публикатором (`nopEventPublisher`) и продолжает
  работать без событий (как и кэш Redis из ПЗ №9 — необязательная зависимость).

Альтернатива «строго» (вернуть `500`, если событие не ушло) тоже допустима по
заданию, но best-effort честнее для сценария «событие — это побочный эффект, а не
часть контракта создания задачи».

**Транспорт.** Подключение и публикация — в
[shared/rabbitmq/publisher.go](shared/rabbitmq/publisher.go): один раз при старте
открываем соединение и канал, объявляем очередь, далее публикуем в exchange по
умолчанию (`""`) с `routing key = task_events` — это прямая доставка в очередь
без отдельного exchange. Подключение на старте — с ограниченными ретраями
([services/tasks/cmd/tasks/main.go](services/tasks/cmd/tasks/main.go), функция
`buildPublisher`), чтобы переждать запуск брокера.

---

## 3. Consumer (worker): логика и где делается `ack`

Worker — отдельный сервис [services/worker](services/worker/). Точка входа
[cmd/worker/main.go](services/worker/cmd/worker/main.go), логика потребления —
[internal/consumer/consumer.go](services/worker/internal/consumer/consumer.go).

**Общая логика:**
1. подключается к RabbitMQ (с ретраями — может стартовать раньше брокера);
2. **объявляет ту же очередь** теми же параметрами через общий
   `rabbitmq.DeclareTaskQueue` (объявление идемпотентно — не важно, кто первый);
3. выставляет **prefetch** (`Qos`);
4. подписывается `Consume(..., autoAck=false, ...)` — подтверждаем вручную;
5. на каждое сообщение: разбирает JSON, **логирует** `получено событие
   task.created id=…`, затем `ack`.

**Где делается `ack`** —
[consumer.go:127](services/worker/internal/consumer/consumer.go#L127), сразу
после успешной обработки (в ПЗ №13 «обработка» = лог):

```go
c.log.Infof("получено событие %s id=%s", evt.Event, evt.TaskID)
// ack после успешной обработки — брокер удаляет сообщение из очереди.
if err := d.Ack(false); err != nil { ... }
```

**`nack` на ошибку.** Если тело не парсится как JSON («ядовитое» сообщение) —
[consumer.go:114](services/worker/internal/consumer/consumer.go#L114) делает
`d.Nack(false, requeue=false)`: сообщение **не** возвращается в очередь, чтобы не
зациклить бесконечную переобработку битого сообщения (в проде такие уходят в
dead-letter queue).

**Prefetch.** `ch.Qos(prefetch, 0, false)` —
[consumer.go:57](services/worker/internal/consumer/consumer.go#L57). В стенде
`PREFETCH=1`: брокер не отдаёт worker'у следующее сообщение, пока не получит
`ack` на текущее. Это ограничивает нагрузку (worker не «расхватывает» сразу всю
очередь) и при нескольких worker'ах честно распределяет сообщения между теми, кто
готов принять. Особенно важно, когда обработка тяжёлая.

**Graceful shutdown.** По `SIGINT`/`SIGTERM` контекст отменяется, цикл выходит,
канал и соединение закрываются — текущее сообщение успевает подтвердиться.

---

## 4. Надёжность: durable-очередь + persistent-сообщения

| Параметр | Значение | Где | Что даёт |
|----------|----------|-----|----------|
| Очередь `durable` | `true` | [rabbitmq.go:35](shared/rabbitmq/rabbitmq.go#L35) | сама очередь переживает рестарт брокера |
| Сообщения `persistent` | `DeliveryMode=2` | [publisher.go:72](shared/rabbitmq/publisher.go#L72) | уже опубликованные сообщения пишутся на диск и не теряются при рестарте брокера |

`durable` без `persistent` (или наоборот) недостаточно: очередь должна пережить
рестарт **и** сами сообщения в ней должны быть на диске. Проверка фактических
параметров очереди через management API:

```bash
curl -s -u guest:guest http://localhost:15672/api/queues/%2F/task_events
```
```json
{"name":"task_events","durable":true,"messages":0,"messages_ready":0,"consumers":1,"state":"running"}
```

`durable: true`, `consumers: 1` — очередь долговечна, к ней подключён один worker.

---

## 5. Демонстрация: POST → лог worker'а

**5.1. Запрос** (стек защищён CSRF — нужны парные cookie+заголовок, как в ПЗ №8):

```bash
curl -i -X POST http://localhost:8082/v1/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer demo-token" \
  -H "X-Request-ID: pz13-002" \
  -H "X-CSRF-Token: demo-csrf" -b "csrf_token=demo-csrf" \
  -d '{"title":"Rabbit","description":"publish event"}'
```
```text
HTTP/1.1 201 Created
X-Request-Id: pz13-002
Content-Length: 88

{"id":"t_77dfc1f6d7f55efe","title":"Rabbit","description":"publish event","done":false}
```

**5.2. Лог producer'а** (`tasks`) — событие ушло после создания задачи:

```json
{"component":"events","level":"info","msg":"published task.created event","request_id":"pz13-002","task_id":"t_77dfc1f6d7f55efe","service":"tasks"}
```

**5.3. Лог consumer'а** (`worker`) — событие получено и обработано:

```json
{"event":"task.created","event_ts":"2026-05-29T16:48:50Z","level":"info","msg":"получено событие task.created id=t_77dfc1f6d7f55efe","request_id":"pz13-002","task_id":"t_77dfc1f6d7f55efe","service":"worker"}
```

Один и тот же `request_id=pz13-002` и `task_id` прошли весь путь HTTP → producer →
очередь → consumer — сквозная трассировка работает.

---

## 6. Демонстрация развязки (почему брокер, а не HTTP)

Главное свойство брокера — producer и consumer **развязаны во времени**:
producer не ждёт consumer'а, сообщение копится в очереди. Проверка:

**6.1. Останавливаем worker и публикуем задачу (consumer offline):**

```bash
docker stop pz13_worker
curl -s -o /dev/null -w "HTTP %{http_code}\n" -X POST http://localhost:8082/v1/tasks \
  -H "Authorization: Bearer demo-token" -H "X-Request-ID: pz13-003" \
  -H "Content-Type: application/json" \
  -H "X-CSRF-Token: demo-csrf" -b "csrf_token=demo-csrf" \
  -d '{"title":"buffered","description":"queued while worker down"}'
# → HTTP 201  (создание задачи не зависит от worker'а)
```

Сообщение **ждёт в durable-очереди**, потребителей нет (`rabbitmqctl list_queues`):

```text
name          durable  messages  messages_ready  consumers
task_events   true      1          1               0
```

**6.2. Запускаем worker — он сразу разгребает накопленное:**

```bash
docker start pz13_worker
```
```json
{"event":"task.created","event_ts":"2026-05-29T16:50:26Z","level":"info","msg":"получено событие task.created id=t_0c7cf5059c3848c0","request_id":"pz13-003","service":"worker"}
```

Сообщение опубликовано в `16:50:26` (worker был выключен), а обработано в
`16:50:49` — **через ~23 секунды**, сразу после запуска consumer'а. После `ack`
очередь снова пуста (`messages 0`). Это и есть развязка: при синхронном HTTP
запрос бы провалился, пока получатель лежит; с брокером событие дождалось своего
обработчика.

---

## 7. Контрольные вопросы

1. **Зачем нужен брокер сообщений, если есть HTTP?** HTTP — синхронный вызов
   «здесь и сейчас»: если получатель недоступен или медленный, вызывающий ждёт
   или падает, и они жёстко связаны. Брокер **развязывает** producer и consumer
   во времени и по нагрузке: producer кладёт сообщение в очередь и сразу
   свободен (раздел 6 — задача создаётся, даже когда worker выключен); consumer
   читает в своём темпе. Плюс буферизация всплесков, повторные попытки,
   несколько независимых потребителей, сглаживание пиков. HTTP остаётся для
   синхронных «запрос-ответ», брокер — для асинхронных событий.

2. **Что такое `ack` и зачем он нужен?** `ack` (acknowledgement) — подтверждение
   потребителя, что сообщение **успешно обработано**; только после `ack` брокер
   удаляет его из очереди. Если consumer упал/отключился **до** `ack`, брокер
   считает сообщение необработанным и доставит его снова (другому или тому же
   consumer'у). Так достигается гарантия **at-least-once**: сообщение не
   потеряется из-за падения обработчика. В worker'е `ack` стоит **после** лога
   (успешной обработки) — [consumer.go:127](services/worker/internal/consumer/consumer.go#L127);
   на ошибке — `nack`.

3. **Почему возможна повторная доставка сообщения?** Потому что гарантия —
   at-least-once. Сообщение придёт повторно, если: consumer обработал его, но
   упал **до** отправки `ack`; `ack` потерялся из-за обрыва соединения; consumer
   сделал `nack`/`reject` с `requeue=true`; истёк таймаут доставки. Брокер не
   знает, выполнилась ли работа, если не получил `ack`, поэтому переотправляет.
   **Как с этим жить:** делать обработчики **идемпотентными** — повторная
   обработка того же `task_id` не должна давать двойного эффекта (проверять, не
   обработано ли уже; UPSERT вместо INSERT; дедуп по идентификатору события).

4. **Что делает `prefetch`?** Ограничивает число **неподтверждённых** (ещё не
   `ack`-нутых) сообщений, которые брокер отдаёт одному consumer'у одновременно
   (`ch.Qos`). При `prefetch=1` брокер не пришлёт следующее, пока не получит
   `ack` на текущее. Это (а) ограничивает нагрузку — worker не забирает в память
   сразу всю очередь, и (б) обеспечивает честное распределение между несколькими
   worker'ами: быстрый возьмёт больше, медленный — меньше, без перекоса.
   В стенде `PREFETCH=1` — [consumer.go:57](services/worker/internal/consumer/consumer.go#L57).

5. **Чем очередь `durable` отличается от non-durable?** `durable`-очередь
   **переживает рестарт брокера** — её метаданные сохраняются на диск, и после
   перезапуска она существует снова. Non-durable (transient) очередь при
   перезапуске брокера **исчезает**. Важная оговорка: `durable` относится к самой
   очереди; чтобы не терялись и **сообщения** в ней, их нужно публиковать
   `persistent` (`DeliveryMode=2`). В стенде включены оба:
   очередь `durable=true` и сообщения persistent (раздел 4) — поэтому событие
   переживёт и рестарт брокера, и временную недоступность consumer'а.

---

## 8. Карта изменений (что добавлено в ПЗ №13)

| Файл | Роль |
|------|------|
| [deploy/rabbit/docker-compose.yml](deploy/rabbit/docker-compose.yml) | изолированный стенд RabbitMQ (5672/15672) |
| [deploy/docker-compose.yml](deploy/docker-compose.yml) | в общий стек добавлены сервисы `rabbitmq` и `worker` |
| [shared/rabbitmq/rabbitmq.go](shared/rabbitmq/rabbitmq.go) | формат `TaskEvent` и общее объявление durable-очереди |
| [shared/rabbitmq/publisher.go](shared/rabbitmq/publisher.go) | публикация persistent-сообщений |
| [services/tasks/internal/service/tasks.go](services/tasks/internal/service/tasks.go) | публикация события после создания задачи (best-effort) |
| [services/tasks/internal/events/publisher.go](services/tasks/internal/events/publisher.go) | адаптер producer'а (логи, request_id, no-op) |
| [services/worker/](services/worker/) | новый сервис-consumer: `cmd/worker` + `internal/consumer` |
