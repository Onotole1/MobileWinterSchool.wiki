#Аутентификация в системе

```HTTP
POST http://host:port/rest/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=<username>&password=<password>
```

Запрос:
```JSON
{
	"userName" : "...",
	"password" : "..."
}

```

Ответ:

```
{
    "token_type" : "Bearer",
    "access_token": "...",
    "expires_in": 1800
}
```
или 409 при неверном логине/пароле



#Отправка фотографии

```HTTP
POST http://host:port/rest/face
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
          "pulse" : "_pulse_",
          "id" : "_id_",
          "timestamp" : "_tiestamp_"
}
```

Ответ: HTTP Status codes

#Окончание тренировки

```HTTP
POST http://host:port/rest/finished
Content-Type: application/json
Authorization: Bearer <token>

```

Запрос:
```JSON
{
          "finished" : 1
}
```

Ответ: HTTP Status codes