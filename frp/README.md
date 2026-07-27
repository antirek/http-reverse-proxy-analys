# frp — пример под сценарий skeep

Локальный стенд: один `frps` на домене/хосте, два клиента регистрируют разные path-prefix и пробрасывают на разные локальные порты.

```text
curl http://localhost:8080/project1  -->  app-project1 (порт 3000)
curl http://localhost:8080/project2  -->  app-project2 (порт 3001)
```

## Быстрый старт (всё на одной машине)

```bash
cd frp
docker-compose up -d
docker-compose ps

# Host должен совпадать с customDomains в frpc (здесь: localhost)
curl -s http://localhost:8080/project1/
curl -s http://localhost:8080/project2/

# Dashboard: http://localhost:7500  (admin / admin)
```

Остановка:

```bash
docker-compose down
```

## Что внутри

| Сервис | Роль |
| --- | --- |
| `frps` | публичный сервер, HTTP vhost `:8080`, control `:7000`, dashboard `:7500` |
| `app-project1` / `app-project2` | имитация локальных приложений (`traefik/whoami`) |
| `frpc-project1` | клиент: `locations = ["/project1"]` → app:80 |
| `frpc-project2` | клиент: `locations = ["/project2"]` → app:80 |

Конфиги:

- сервер: [`server/frps.toml`](server/frps.toml)
- клиенты: [`client/frpc.project1.toml`](client/frpc.project1.toml), [`client/frpc.project2.toml`](client/frpc.project2.toml)

## Раздельный запуск (как в проде)

**На VPS с доменом** (`server.com`):

```bash
# поправить auth.token в server/frps.toml
docker-compose -f docker-compose.server.yml up -d
```

Пробросить наружу `7000` (клиенты) и `8080` (HTTP; или 80 через reverse proxy / TLS terminator). Dashboard `:7500` лучше не светить в интернет без TLS/VPN — смените `webServer.password`.

**На машине разработчика:**

1. В `client/frpc.project1.toml` выставить `serverAddr = "server.com"` (или IP VPS).
2. Поднять локальное приложение на порту `3000`.
3. Запустить клиент:

```bash
docker-compose -f docker-compose.client.yml up -d
# или только project1:
docker-compose -f docker-compose.client.yml up -d frpc-project1
```
Без Docker:

```bash
frpc -c client/frpc.project1.toml
```

## Важно про path

frp передаёт путь **как есть**: запрос `/project1/api` придёт на локальное приложение как `/project1/api`. Если приложение ждёт корень `/`, нужна поддержка base path или внешний rewrite (nginx/caddy перед приложением).

## Auth

В примерах `auth.token = "skeep-demo-token"` — для демо. В проде замените на длинный секрет в `frps.toml` и всех `frpc*.toml`.
