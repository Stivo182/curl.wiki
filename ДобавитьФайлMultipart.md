### Синтаксис
``` bsl
ДобавитьФайлMultipart(<Имя>, <Файл>, <ТипMIME>, <ИмяФайла>)
```

### Параметры

| Имя| Тип | Описание |
| --- | --- | --- |
| **Имя** | `Строка` | Имя поля |
| **Файл** | `Строка`, `ДвоичныеДанные`, `Файл` | Файл.<br>Для `Строка` указывается путь к файлу или адрес двоичных данных во временном хранилище |
| ТипMIME | `Строка` | MIME-тип |
| ИмяФайла | `Строка` | Имя файла |

### Описание

Добавляет файл в составное (multipart) сообщение.

### Пример

``` bsl
Curl
    .ДобавитьФайлMultipart("file1", "path/to/file.pdf", "application/pdf", "ticket.pdf")
    .ДобавитьФайлMultipart("file2", "path/to/booking.pdf")
    .Отправить("https://httpbin.org/post");
```

Команда curl:

``` sh
curl 'https://httpbin.org/post' \
  --request 'POST' \
  --form 'file1=@"path\to\file.pdf";filename=ticket.pdf;type=application/pdf' \
  --form 'file2=@"path\to\booking.pdf"'
```