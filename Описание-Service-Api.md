#Аутентификация в системе

```HTTP
POST http://host:port/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=<username>&password=<password>
```

Ответ:

```JSON
{
    "token_type" : "Bearer",
    "access_token": "...",
    "expires_in": "1800"
}
```
или 409 при неверном логине/пароле



#Отправка фотографии

```HTTP
POST http://host:port/rest/photo
Content-Type: application/json
Authorization: Bearer <token>

```
Запрос:
```JSON
{
    "image" : "_image_",
    "timestamp" : "_timestamp_"
}
```

Ответ: ID сессии

#Отправка пульса

```HTTP
POST http://host:port/rest/pulse
Content-Type: application/json
Authorization: Bearer <token>

```

Запрос:
```JSON
{
    "pulse" : <pulse>,
    "sessionId" : <sessionId>,
    "timestamp" : "_timestamp_"
}
```

Ответ: HTTP Status codes
200 в случае корректного запроса

#Окончание тренировки

```HTTP
POST http://host:port/rest/finished
Content-Type: application/json
Authorization: Bearer <token>

```

Запрос:
```JSON
{
    "sessionId" : <sessionId>
}
```

Ответ: HTTP Status codes 
200 в случае корректного запроса
400 - сессия не совпала с сессией в базе или сессия пуста
409 - если сессия уже вдруг завершена