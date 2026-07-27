# Анализ существующих решений

Вопрос: можно ли собрать целевую схему (`server.com` + `client --prefix=/project1 --port=3000`) на уже имеющемся проекте, без написания своего туннеля с нуля?

Краткий ответ: **да, почти один в один уже есть** у нескольких проектов. Ближе всего — **frp** (зрелый) и **lite-http-tunnel** (UX ближе к желаемому CLI). Ниже — сравнение по сути цели, а не «кто круче ngrok».

## Что именно нужно от инструмента

| Критерий | Нужно для цели |
| --- | --- |
| Self-hosted сервер на своём домене | да |
| Исходящий клиент из-за NAT | да |
| Маршрутизация по **path prefix** на одном хосте | да |
| Префикс и порт задаёт **клиент**, сервер не правится | да |
| Несколько клиентов одновременно на разных префиксах | да |
| CLI уровня `client --prefix=... --port=...` | желательно |

Многие «туннели» решают другую задачу: **один туннель = один hostname/subdomain** или **TCP port forward**. Path-based multi-tenant на одном домене — более узкий кейс.

---

## Ближайшие совпадения

### 1. [frp](https://github.com/fatedier/frp) — лучший зрелый кандидат

Поддерживает HTTP-прокси и **URL routing** через `locations` на стороне клиента (`frpc`):

```toml
# frpc.toml
[[proxies]]
name = "project1"
type = "http"
localPort = 3000
customDomains = ["server.com"]
locations = ["/project1"]
```

Запросы к `server.com/project1...` уходят на локальный порт клиента. Longest prefix match. Несколько клиентов/прокси могут делить один `customDomains` с разными `locations`.

| Плюсы | Минусы относительно цели |
| --- | --- |
| Зрелый, активно поддерживается, HTTP/HTTPS/TCP/UDP | Конфиг через TOML, не однострочный CLI |
| Path routing из коробки | Нужны `frps` + домен/vhostHTTPPort |
| Аутентификация, TLS, плагины | Чуть тяжелее «лёгкого» HTTP-only туннеля |

**Вывод:** цель достижима **сегодня** через frp. Отличие — DX (файл конфига vs флаги `--prefix/--port`), не архитектура.

Документация: [Routing / URL Routing](https://gofrp.org/en/docs/features/http-https/route/).

### 2. [lite-http-tunnel](https://github.com/web-tunnel/lite-http-tunnel) — самый близкий UX

Node.js сервер + npm-клиент. С `0.2.0` несколько клиентов шарят один host по path prefix:

```bash
lite-http-tunnel config server https://server.com
lite-http-tunnel config path /project1
lite-http-tunnel start 3000
```

Маршрутизация: host + path, longest-prefix wins. Туннель — persistent WebSocket (Socket.IO), JWT.

| Плюсы | Минусы |
| --- | --- |
| Почти целевой сценарий | Маленький проект (~100★), риск поддержки |
| Path prefix конфигурируется на клиенте | Prefix через `config path`, не флаг `--prefix` |
| HTTP + WebSocket | Стек Node/Socket.IO |

**Вывод:** функционально это и есть целевой продукт в миниатюре. Имеет смысл как референс или форк, если нужен именно простой HTTP-path туннель без зоопарка протоколов frp.

### 3. [proxera](https://github.com/wenisch-tech/proxera) + agent

Self-hosted reverse tunnel (K8s-сервер + агент). Маршрут = domain + **optional path prefix** → local URL агента.

| Плюсы | Минусы |
| --- | --- |
| Path prefix в модели маршрутов | Маршруты задаются в админке/дашборде, не «флагами клиента» |
| Dashboard, live logs | Тяжелее (K8s-ориентирован) |

**Вывод:** закрывает path-routing, но не модель «клиент сам регистрирует prefix при старте».

### 4. [expose](https://github.com/koltyakov/expose)

Self-hosted HTTP tunnel, TLS, WAF. Multi-route через `expose.yml` — несколько сервисов под одним subdomain с path-based routing.

| Плюсы | Минусы |
| --- | --- |
| Path routes в одном конфиге | Обычно один клиент/хост с несколькими локальными портами |
| Современный self-hosted DX | Не multi-client регистрация префиксов с разных машин «на лету» |

**Вывод:** удобно для «одна машина — много локальных сервисов», слабее для «много разработчиков регистрируют `/projectN` на общем server.com».

### 5. [pgrok](https://github.com/pgrok/pgrok)

SSH remote port forwarding + HTTP. Есть `dynamic_forwards` по path — но это **локальная** развилка внутри одного туннеля (разные local ports у одного клиента), а не регистрация префикса разными клиентами на shared host. Публичный URL обычно subdomain-based.

---

## Популярные туннели, которые цель закрывают плохо или иначе

### chisel

TCP/UDP tunnel поверх HTTP, reverse port forward. Сервер может быть reverse proxy (`--backend`), но **нет** модели «клиент регистрирует HTTP path prefix». Для цели — не то.

### ngrok

Золотой стандарт subdomain/URL туннелей. Path-based routing есть через **Traffic Policy / Cloud Endpoints**, но это облачный/политический слой, не self-hosted `client --prefix`. Self-host ngrok (старый open-source) и коммерческий продукт — другая модель.

### Cloudflare Tunnel (`cloudflared`)

Ingress по hostname (+ опционально path regex) в конфиге **локального** `cloudflared`. Path можно, но:

- привязка к экосистеме Cloudflare;
- правила на машине с агентом, не «много независимых клиентов регистрируют prefix на твоём server.com»;
- типичный паттерн — subdomain per service.

### rathole, bore и аналоги frp/ngrok

В основном TCP (иногда TLS) port mapping. HTTP path routing на уровне продукта обычно отсутствует — его пришлось бы строить снаружи (nginx + отдельные TCP-туннели на порты), что уже не «клиент конфигурирует prefix».

### localtunnel / zrok / типичные share-URL

Один share → один endpoint/hostname. Path multi-tenant на одном домене — не основной сценарий.

---

## Сводная таблица

| Проект | Self-host | Path на одном домене | Prefix с клиента | Близость к цели |
| --- | --- | --- | --- | --- |
| **frp** | да | да (`locations`) | да (в `frpc`) | ★★★★★ |
| **lite-http-tunnel** | да | да | да (`config path`) | ★★★★★ |
| **proxera** | да | да | частично (admin) | ★★★☆☆ |
| **expose** | да | да (yml) | частично | ★★★☆☆ |
| **pgrok** | да | dynamic_forwards (локально) | нет multi-client prefix | ★★☆☆☆ |
| **cloudflared** | нет (CF edge) | path в ingress | на одной машине | ★★☆☆☆ |
| **ngrok** | ограничено | через policy | облачная модель | ★★☆☆☆ |
| **chisel / rathole** | да | нет (TCP) | нет | ★☆☆☆☆ |

---

## Рекомендации для проекта skeep

1. **Если цель — сразу пользоваться:** поднять **frp** (`frps` на `server.com`, у клиентов `locations = ["/project1"]`). Это закрывает сценарий без написания кода.
2. **Если цель — продукт с UX `client --prefix --port`:** смотреть **lite-http-tunnel** как референс/базу; либо тонкую обёртку над frp (CLI → генерация `frpc.toml` + запуск).
3. **Писать с нуля имеет смысл**, если нужны жёсткие требования, которых нет у готовых:
   - минимальный бинарник/протокол без TOML и Socket.IO;
   - динамическая регистрация/освобождение prefix с auth и conflict policy;
   - strip/rewrite prefix, WebSocket/SSE edge-cases;
   - multi-tenant изоляция и квоты на общем домене.
4. **Не путать** с TCP tunnel: chisel/rathole решают «проброс порта», а не «HTTP path → локальный HTTP origin». Для path-модели нужен HTTP-aware reverse proxy на сервере + control-plane регистрации маршрутов.

### Практичный MVP без своего протокола

```text
[Internet] -> nginx/caddy (TLS) -> frps (vhost + locations)
                                         ^
                                         | control + data
                                      frpc (locations=/project1, localPort=3000)
```

Или замена frp на lite-http-tunnel, если хочется проще и HTTP-only.

---

## Источники

- [frp README / URL Routing](https://github.com/fatedier/frp)
- [frp docs: Routing](https://gofrp.org/en/docs/features/http-https/route/)
- [lite-http-tunnel](https://github.com/web-tunnel/lite-http-tunnel)
- [proxera](https://github.com/wenisch-tech/proxera)
- [expose](https://github.com/koltyakov/expose)
- [pgrok](https://github.com/pgrok/pgrok)
- [chisel](https://github.com/jpillora/chisel)
- [Cloudflare Tunnel configuration](https://developers.cloudflare.com/tunnel/advanced/local-management/configuration-file/)
- [ngrok path-based routing (Cloud Endpoints)](https://ngrok.com/docs/universal-gateway/cloud-endpoints/routing-and-policy-decentralization)
