### Синтаксис

``` bsl
ОчиститьСодержимоеMultipart()
```

### Описание

Очищает содержимое multipart.

### Примеры

``` bsl
Curl
   .ДобавитьФайлMultipart("file", "c:/path/to/file.pdf", "application/pdf", "ticket.pdf")
   .Отправить("https://httpbin.org/post")
   .ОчиститьСодержимоеMultipart()
   .Отправить("https://httpbin.org/post", Новый Структура("Car", "Audi"));
```