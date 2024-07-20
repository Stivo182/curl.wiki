### Синтаксис

``` bsl
АутентификацияBearerToken(<Токен>)
```

### Параметры

| Имя| Тип | Описание |
| --- | --- | --- |
| **Токен** | `Строка` |  Токен |

### Описание

Устанавливает Bearer Token аутентификацию.

### Поддерживаемые протоколы
HTTP IMAP LDAP POP3 SMTP

### Пример

``` bsl
Curl
    .АутентификацияBearerToken("token")
    .Получить("https://httpbin.org/get");
```

Команда curl:

``` sh
curl 'https://httpbin.org/get' --oauth2-bearer 'token'
```