# ДЗ_5

Задание выполнено на 10б. 

## 4. Готовый инструмент на localhost

Запуск из папки `starter` (Python 3.14)

```powershell
python -m pip install -r requirements.txt
python server.py
```

Запросы из второго окна PowerShell 7.6

```text
PS> $url = 'http://127.0.0.1:8000/mcp'
PS> $headers = '-H', 'Content-Type: application/json', '-H', 'Accept: application/json, text/event-stream'

PS> curl.exe -i $url $headers -d '{
  "jsonrpc": "2.0", "id": 1, "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {"name": "curl", "version": "1.0"}
  }
}'
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":1,"result":{
  "capabilities":{
    "prompts":{"listChanged":false},
    "resources":{"listChanged":false,"subscribe":false},
    "tools":{"listChanged":false}
  },
  "protocolVersion":"2025-11-25",
  "serverInfo":{"name":"Клубное расписание","version":"0.1.0"}
}}

PS> $headers += '-H', 'MCP-Protocol-Version: 2025-11-25'
PS> curl.exe -i $url $headers -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
content-length: 0

PS> $list = '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
PS> curl.exe -i $url $headers -d $list
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[{
  "description":"Проверить связь с сервером",
  "inputSchema":{"properties":{},"type":"object","title":"pingArguments"},
  "name":"ping",
  "outputSchema":{
    "properties":{"result":{"title":"Result","type":"string"}},
    "required":["result"],"type":"object","title":"pingOutput"
  }
}]}}
```

Согласованная версия протокола — `2025-11-25`. В `inputSchema` у `ping` указано `"properties": {}` и нет поля `required`. Аргументы не нужны, поэтому в запросе `"arguments": {}`.

```text
PS> curl.exe -i $url $headers -d '{
  "jsonrpc": "2.0", "id": 3, "method": "tools/call",
  "params": {"name": "ping", "arguments": {}}
}'
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{
  "content":[{"text":"pong","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"pong"}
}}
```

## 6. Поиск аудитории на localhost

Функция [lookup_club_room](starter/tools.py) ищет точное совпадение `club_id` с учётом регистра.

```text
PS> python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

`tools/list` после [регистрации инструмента](starter/server.py) и результаты поиска

```text
PS> $reply = curl.exe -s $url $headers -d $list | ConvertFrom-Json
PS> $reply.result.tools.name
ping
lookup_club_room

PS> $orbit = '{
  "jsonrpc": "2.0", "id": 4, "method": "tools/call",
  "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}
}'
PS> curl.exe -i $url $headers -d $orbit
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":4,"result":{
  "content":[{"text":"Б-204","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Б-204"}
}}

PS> curl.exe -i $url $headers -d '{
  "jsonrpc": "2.0", "id": 5, "method": "tools/call",
  "params": {"name": "lookup_club_room", "arguments": {"club_id": "ORBIT"}}
}'
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":5,"result":{
  "content":[{"text":"Клуб не найден","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Клуб не найден"}
}}
```

## 8. Контейнер в Docker

Сборка и запуск из папки `starter` ([Dockerfile](starter/Dockerfile))

```powershell
docker build -t hw5-club-mcp .
docker run --rm -d --name hw5 -p 127.0.0.1:8000:8000 hw5-club-mcp
```

Проверка в сеансе PowerShell

```text
PS> docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                      NAMES
b638e4930330   hw5-club-mcp   "python server.py --…"   4 seconds ago   Up 3 seconds   127.0.0.1:8000->8000/tcp   hw5

PS> $reply = curl.exe -s $url $headers -d $list | ConvertFrom-Json
PS> $reply.result.tools.name
ping
lookup_club_room

PS> curl.exe -i $url $headers -d $orbit
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":4,"result":{
  "content":[{"text":"Б-204","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Б-204"}
}}

PS> docker stop hw5
hw5
```

## 10. Вопрос ассистенту

OpenCode подключён к MCP-серверу `clubs` по адресу `http://127.0.0.1:8000/mcp`.

**Вопрос**

> в какую аудиторию идти на встречу с клубом с id orbit?

**Вызов инструмента и результат**

```text
clubs.lookup_club_room({"club_id":"orbit"})
{"result":"Б-204"}
```

**Ответ OpenCode**

> Встреча с клубом **orbit** проходит в аудитории **Б-204**.

[Скриншот диалога](opencode.png) · [Вызов и результат в журнале OpenCode](opencode-call.json)
