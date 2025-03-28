### Синтаксис

``` bsl
ОчиститьСообщениеMultipart()
```

### Описание

Очищает содержимое составного (multipart/form-data) сообщения.

### Пример

``` bsl
Curl
   .ДобавитьФайлMultipart("file", "c:/path/to/file.pdf", "application/pdf", "ticket.pdf")
   .Отправить("https://httpbin.org/post")
   .ОчиститьСообщениеMultipart()
   .Отправить("https://httpbin.org/post", Новый Структура("Car", "Audi"));
```