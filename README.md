# Практическая работа П08 — Docker Compose и мониторинг (Prometheus + Blackbox Exporter + Grafana)

Репозиторий с файлами для восьмой практической работы: приложение на Flask с счётчиком посещений в Redis и стек мониторинга на базе Prometheus, Blackbox Exporter и Grafana, поднятые через `docker compose` на виртуальной машине Ubuntu (`192.168.56.15`).

## 1. Сетевые интерфейсы и трассировка до проверяемых узлов

Перед настройкой мониторинга проверил сетевую конфигурацию виртуальной машины, адреса интерфейсов Docker-сетей и маршруты до всех узлов, которые дальше опрашивает Blackbox Exporter (`192.168.56.15`, `etis.psu.ru`, `student.psu.ru`).

![Сетевые интерфейсы ВМ](screenshots/01_ip_addr_vm.png)

Полный вывод `ip addr` на виртуальной машине `ubuntu`:

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 08:00:27:81:77:0a brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s3
       valid_lft 75243sec preferred_lft 75243sec
    inet6 fd00::e62f:66a9:a678:9537/64 scope global temporary dynamic 
       valid_lft 86295sec preferred_lft 14295sec
    inet6 fd00::a00:27ff:fe81:770a/64 scope global dynamic mngtmpaddr 
       valid_lft 86295sec preferred_lft 14295sec
    inet6 fe80::a00:27ff:fe81:770a/64 scope link 
       valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 08:00:27:24:2d:45 brd ff:ff:ff:ff:ff:ff
    inet 192.168.56.15/24 brd 192.168.56.255 scope global noprefixroute enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe24:2d45/64 scope link 
       valid_lft forever preferred_lft forever
4: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1280 qdisc noqueue state DOWN group default 
    link/ether 36:9b:d1:6c:cd:cc brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
5: br-c095a3dff5e1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1280 qdisc noqueue state DOWN group default 
    link/ether 6e:a8:ab:20:6d:6d brd ff:ff:ff:ff:ff:ff
    inet 192.168.49.1/24 brd 192.168.49.255 scope global br-c095a3dff5e1
       valid_lft forever preferred_lft forever
    inet6 fe80::6ca8:abff:fe20:6d6d/64 scope link 
       valid_lft forever preferred_lft forever
8: br-b08edd6471dc: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether c2:15:33:18:31:77 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-b08edd6471dc
       valid_lft forever preferred_lft forever
    inet6 fe80::c015:33ff:fe18:3177/64 scope link 
       valid_lft forever preferred_lft forever
9: veth5757b94@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-b08edd6471dc state UP group default 
    link/ether e2:ea:16:4c:7a:df brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::e0ea:16ff:fe4c:7adf/64 scope link 
       valid_lft forever preferred_lft forever
10: vetha5d997e@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-b08edd6471dc state UP group default 
    link/ether 42:60:02:b4:83:f0 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::4060:2ff:feb4:83f0/64 scope link 
       valid_lft forever preferred_lft forever
11: br-bfe3a741625b: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 92:d7:d5:ff:05:da brd ff:ff:ff:ff:ff:ff
    inet 172.19.0.1/16 brd 172.19.255.255 scope global br-bfe3a741625b
       valid_lft forever preferred_lft forever
    inet6 fe80::90d7:d5ff:feff:5da/64 scope link 
       valid_lft forever preferred_lft forever
12: vethd06ce13@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-bfe3a741625b state UP group default 
    link/ether b6:75:4f:f3:1d:2c brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::b475:4fff:fef3:1d2c/64 scope link 
       valid_lft forever preferred_lft forever
13: veth480dd3a@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-bfe3a741625b state UP group default 
    link/ether fa:57:96:89:95:4b brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::f857:96ff:fe89:954b/64 scope link 
       valid_lft forever preferred_lft forever
14: vethf218848@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-bfe3a741625b state UP group default 
    link/ether 9e:dc:1a:d2:e2:af brd ff:ff:ff:ff:ff:ff link-netnsid 4
    inet6 fe80::9cdc:1aff:fed2:e2af/64 scope link 
       valid_lft forever preferred_lft forever
```

На интерфейсе `enp0s3` поднят VirtualBox NAT (`10.0.2.15/24`), на `enp0s8` — внутренняя сеть Host-Only (`192.168.56.15/24`), а `br-b08edd6471dc` (`172.18.0.1/16`) и `br-bfe3a741625b` (`172.19.0.1/16`) — bridge-сети обоих проектов Docker Compose.

При трассировке маршрутов из гостевой ВМ с VirtualBox NAT стандартные UDP-пакеты режутся NAT-движком после шлюза, поэтому для внешних узлов `etis.psu.ru` и `student.psu.ru` дополнительно использовались ICMP (`-I`) и TCP на 443 порт (`-T -p 443`). В этом режиме VirtualBox NAT сам проксирует ответ от целевого узла, поэтому конечный адрес отвечает на 1-м хопе.

![Трассировка до всех проверяемых узлов](screenshots/02_traceroute_all_targets.png)

Вывод трассировки для каждого из трёх проверяемых узлов (`192.168.56.15`, `etis.psu.ru`, `student.psu.ru`):

```text
ubuntu@ubuntu:~/devopsP08$ traceroute -n 192.168.56.15
traceroute to 192.168.56.15 (192.168.56.15), 10 hops max, 60 byte packets
 1  192.168.56.15  0.089 ms  1.735 ms  0.035 ms
ubuntu@ubuntu:~/devopsP08$ sudo traceroute -T -p 8000 192.168.56.15
traceroute to 192.168.56.15 (192.168.56.15), 10 hops max, 60 byte packets
 1  192.168.56.15 (192.168.56.15)  0.130 ms  0.042 ms *
ubuntu@ubuntu:~/devopsP08$ sudo traceroute -I -m 12 -w 2 etis.psu.ru
traceroute to etis.psu.ru (212.192.80.42), 12 hops max, 60 byte packets
 1  212.192.80.42 (212.192.80.42)  496.337 ms  496.155 ms  496.024 ms
ubuntu@ubuntu:~/devopsP08$ sudo traceroute -T -p 443 -m 12 -w 2 etis.psu.ru
traceroute to etis.psu.ru (212.192.80.42), 12 hops max, 60 byte packets
 1  212.192.80.42 (212.192.80.42)  504.790 ms  504.597 ms  504.439 ms
ubuntu@ubuntu:~/devopsP08$ sudo traceroute -I -m 12 -w 2 student.psu.ru
traceroute to student.psu.ru (212.192.70.18), 12 hops max, 60 byte packets
 1  212.192.70.18 (212.192.70.18)  494.377 ms  486.103 ms  484.113 ms
ubuntu@ubuntu:~/devopsP08$ sudo traceroute -T -p 443 -m 12 -w 2 student.psu.ru
traceroute to student.psu.ru (212.192.70.18), 12 hops max, 60 byte packets
 1  212.192.70.18 (212.192.70.18)  492.308 ms  488.914 ms  488.219 ms
```

## 2. Приложение Flask + Redis в Docker Compose

В каталоге [flask_redis/](flask_redis/) собрано приложение [app.py](flask_redis/app.py), которое хранит счётчик просмотров `hits` в Redis и отдаёт два маршрута:
- `/` — увеличивает счётчик на единицу и выводит `Hello World! I have been seen <N> times. My name is: <hostname>`;
- `/metrics` — отдаёт текущее значение в формате Prometheus (`view_count{service="Flask-Redis-App"} <N>`) без инкремента счётчика, чтобы регулярные запросы Prometheus не накручивали просмотры.

Образ собирается по [dockerfile](flask_redis/dockerfile) на базе `python:3.10-alpine` с зависимостями из [requirements.txt](flask_redis/requirements.txt) и запускается через [compose.yaml](flask_redis/compose.yaml) вместе с `redis:alpine` с пробросом порта `8000:5000`.

После запуска `docker compose up -d --build` проверил статус контейнеров и ответы приложения по `/` и `/metrics`:

![Запуск flask_redis и проверка curl](screenshots/03_flask_redis_compose_curl.png)

Открыл страницу `http://192.168.56.15:8000/` с хостовой машины в браузере — счётчик продолжает расти при каждом обновлении:

![Страница Flask в браузере](screenshots/04_flask_web_browser.png)

## 3. Стек мониторинга: Prometheus, Blackbox Exporter и Grafana

В каталоге [monitoring/](monitoring/) описаны три сервиса в [compose.yaml](monitoring/compose.yaml):
- `prometheus` (`prom/prometheus`, порт `9090`) с конфигом [prometheus.yml](monitoring/prometheus/prometheus.yml) и постоянным томом `prom_data`;
- `grafana` (`grafana/grafana`, порт `3000`, `admin` / `grafana`) с подключением источника данных из [datasource.yml](monitoring/grafana/datasource.yml) и томом `grafana_data`;
- `blackbox` (`prom/blackbox-exporter`, порт `9115`) для HTTP-проверок.

В [prometheus.yml](monitoring/prometheus/prometheus.yml) настроены три `job_name`: `prometheus`, `blackbox-http` (проверяет `http://192.168.56.15:8000`, `https://etis.psu.ru`, `https://student.psu.ru` модулем `http_2xx`) и `view_total` (снимает `/metrics` с `192.168.56.15:8000`).

После `docker compose up -d` проверил структуру каталога, запущенные контейнеры и прямой запрос к Blackbox Exporter (`/probe?target=http://192.168.56.15:8000&module=http_2xx`):

![Структура monitoring, контейнеры и проверка blackbox](screenshots/05_monitoring_compose_blackbox.png)

Затем открыл веб-интерфейс Prometheus (`http://192.168.56.15:9090/targets`) — все 5 таргетов в группах `blackbox-http`, `prometheus` и `view_total` перешли в состояние `UP`:

![Prometheus Targets UP](screenshots/06_prometheus_targets_ui.png)

## 4. Explore в Grafana и импорт дашборда 13659

В Grafana (`http://192.168.56.15:3000`) зашёл в раздел **Explore**, выбрал источник **Prometheus** и выполнил запрос `rate(prometheus_http_requests_total[$__rate_interval])`:

![Grafana Explore Prometheus](screenshots/07_grafana_explore_prometheus.png)

После этого через **Dashboards -> New -> Import** импортировал официальный дашборд **13659** (*Blackbox Exporter (HTTP prober)*), привязал его к источнику `Prometheus`, выставил диапазон `Last 15 minutes` и автообновление `5s`. В таблице `HTTP Probe Overview` отобразились все три узла (`http://192.168.56.15:8000` — `UP 200`, `https://student.psu.ru` — `UP 200`, `TLS 1.3`, а `https://etis.psu.ru` периодически уходил в таймаут `2.51s` за `scrape_timeout: 3s`), а ниже на `HTTP Probe Duration` — график длительности проверок:

![Импортированный дашборд 13659 в Grafana](screenshots/08_grafana_import_13659.png)

## 5. Пользовательская панель счётчика посещений

На последнем этапе создал нагрузку серией обращений к `http://192.168.56.15:8000/`, перешёл в редактирование дашборда (**Edit -> Add -> Visualization**) и добавил график **Visits per second** с PromQL-выражением `rate(view_count{service="Flask-Redis-App"}[30s])`:

![Редактирование панели Visits per second](screenshots/09_grafana_visits_panel_edit.png)

Вернул панель в общий дашборд, перенёс **Visits per second** в верхнюю часть над `HTTP Probe Overview` и сохранил изменения:

![Сохранённый дашборд в Grafana с Visits per second](screenshots/10_grafana_full_dashboard.png)
