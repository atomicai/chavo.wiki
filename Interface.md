# Что лежит в очереди?

Отправляем и принимаем JSON свернутый в строку. Как?

> `Go` https://www.sohamkamani.com/golang/json/

> `JS` https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON#converting_between_objects_and_text

> `Python` https://www.w3schools.com/python/python_json.asp

## PathQuery

Здесь лежат входные данные

```json
{
  "startPoint": {
    "lat": 55.0,
    "lon": 37.0,
  },
  "endPoint": {
    "lat": 55.1,
    "lon": 37.1,
  },
  "userId": "1",
}
```

## PathResponse

Здесь лежит результат

```json
{
  "path": [
    {
      "lat": 55.0,
      "lon": 37.0,
    },
    {
      "lat": 55.1,
      "lon": 37.1,
    },
  ],
  "userId": "1",
}
```

## RerankQuery

```json
{
  "ready": false,
}
```

## RerankResponse

```json
{
  "ready": true,
}
```