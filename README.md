# П08. Docker Compose, Prometheus и Grafana (мониторинг Flask + Redis)

## Цель работы

Освоить оркестрацию многоконтейнерных приложений с помощью `docker compose`, а также настроить стек мониторинга (`Prometheus`, `Grafana`, `Blackbox Exporter`) для сбора бизнес-метрик приложения и проверки доступности HTTP-сервисов.

## Структура проекта

```
devopsP08/
├── flask_redis/
│   ├── app.py
│   ├── compose.yaml
│   ├── dockerfile
│   └── requirements.txt
├── monitoring/
│   ├── compose.yaml
│   ├── grafana/
│   │   └── provisioning/
│   │       ├── dashboards/
│   │       │   ├── flask_monitoring.json
│   │       │   └── provider.yml
│   │       └── datasources/
│   │           └── datasource.yml
│   └── prometheus/
│       └── prometheus.yml
├── screenshots/
│   ├── 00_project_tree.png
│   ├── 01_flask_redis_running.png
│   ├── 02_monitoring_targets.png
│   ├── 03_flask_web_ui.png
│   ├── 04_prometheus_targets_ui.png
│   └── 05_grafana_dashboard_ui.png
└── README.md
```

![Структура проекта devopsP08 на ВМ](screenshots/00_project_tree.png)

## Ход выполнения работы

### 1. Приложение Flask + Redis с экспортом метрик Prometheus

В приложении [flask_redis/app.py](flask_redis/app.py) реализованы:
- `/` — инкремент счётчика посещений `hits` в Redis и вывод количества просмотров с именем контейнера (`socket.gethostname()`);
- `/metrics` — эндпоинт в формате Prometheus с метрикой `view_count{service="Flask-Redis-App"}`.

Стек приложения описан в [flask_redis/compose.yaml](flask_redis/compose.yaml) (сервисы `web` на порту `8000:5000` и `redis:alpine`).

Запуск и проверка работы в терминале ВМ:

```bash
cd /home/ubuntu/devopsP08/flask_redis
docker compose up -d --build
curl -s http://127.0.0.1:8000/
curl -s http://127.0.0.1:8000/metrics
```

![Запуск и проверка Flask + Redis](screenshots/01_flask_redis_running.png)

### 2. Стек мониторинга: Prometheus, Blackbox Exporter и Grafana

В [monitoring/compose.yaml](monitoring/compose.yaml) развёрнуты:
- `prom/prometheus` (порт `9090`) — сбор метрик с `/metrics` приложения (`job_name: view_total`) и HTTP-проб (`job_name: blackbox-http`) согласно [monitoring/prometheus/prometheus.yml](monitoring/prometheus/prometheus.yml);
- `prom/blackbox-exporter` (порт `9115`) — проверка HTTP-доступности `http://192.168.56.15:8000`, `https://etis.psu.ru`, `https://student.psu.ru`;
- `grafana/grafana` (порт `3000`) — визуализация метрик с автоматическим provisioning datasource ([datasource.yml](monitoring/grafana/provisioning/datasources/datasource.yml)) и дашборда ([flask_monitoring.json](monitoring/grafana/provisioning/dashboards/flask_monitoring.json)).

Проверка состояния таргетов и PromQL-запросов из ВМ:

![Проверка контейнеров мониторинга, таргетов Prometheus и PromQL](screenshots/02_monitoring_targets.png)

### 3. Веб-интерфейсы сервисов

Счётчик посещений Flask-приложения в браузере:

![Веб-интерфейс Flask + Redis](screenshots/03_flask_web_ui.png)

Страница `Status -> Target health` в Prometheus (`blackbox-http`, `prometheus`, `view_total` в состоянии `UP`):

![Таргеты Prometheus в веб-интерфейсе](screenshots/04_prometheus_targets_ui.png)

Дашборд `DevOps Flask & Blackbox Monitoring` в Grafana с графиками интенсивности запросов `rate(view_count[30s])`, статуса HTTP-проб `probe_success` и времени отклика `probe_duration_seconds`:

![Дашборд Grafana](screenshots/05_grafana_dashboard_ui.png)

## Вывод

Стек `Flask + Redis` и система мониторинга `Prometheus + Blackbox Exporter + Grafana` успешно развёрнуты в Docker Compose на виртуальной машине Ubuntu 24.04. Настроены сбор метрик приложения (`/metrics`), HTTP-мониторинг через Blackbox Exporter и автоматический provisioning дашбордов Grafana.
