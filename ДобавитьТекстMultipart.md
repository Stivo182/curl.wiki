### Синтаксис
``` bsl
ДобавитьТекстMultipart(<Имя>, <Текст>, <ТипMIME>)
```

### Параметры

| Имя| Тип | Описание |
| --- | --- | --- |
| **Имя** | `Строка` | Имя поля |
| **Текст** | `Строка` | Значение поля |
| ТипMIME | `Строка` | MIME-тип |

### Описание

Добавляет текст в составное (multipart/form-data) сообщение.

### Пример

``` bsl
Curl
   .ДобавитьТекстMultipart("Name", "Tom", "text/plain")
   .ДобавитьТекстMultipart("Age", "45")
   .Отправить("https://httpbin.org/post");
```

Команда curl:

``` sh
curl 'https://httpbin.org/post' \
  --form 'Name="Tom";type=text/plain' \
  --form 'Age="45"'
```