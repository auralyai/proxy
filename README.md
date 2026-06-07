# OpenAI proxy на Caddy

Прокси принимает HTTP-запросы без домена и перенаправляет маршруты `/v1` и
`/v1/*` на `https://api.openai.com`, сохраняя переданный клиентом заголовок
`Authorization`.

## Запуск

```bash
docker compose up -d --build
```

Проверка состояния:

```bash
curl http://45.152.22.67:5432/health
```

Проверка OpenAI API:

```bash
curl http://45.152.22.67:5432/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

URL для OpenAI-совместимых клиентов:

```text
http://45.152.22.67:5432/v1
```

Например, для OpenAI SDK достаточно указать этот URL как `base_url`, а ключ
передавать обычным способом через `OPENAI_API_KEY`.

## Остановка

```bash
docker compose down
```

## Безопасность

Соединение клиента с `http://45.152.22.67:5432` не шифруется, поэтому API-ключ
передается по сети открытым текстом. Ограничьте доступ к порту `5432` через
firewall/VPN или добавьте домен и HTTPS перед использованием через публичный
интернет.
