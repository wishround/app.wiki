# Общая информация #
## Запросы ##
Каждый запрос должен содержать public key и должен быть подписан private key. 
Базовый адрес для доступа к API: ..../xxxx, где xxxx - название метода. 
Все методы, кроме метода Ping должны вызываться с помощью POST запроса. 
Запрос должен содержать два параметра: 

* **data** - тело запроса (параметры), JSON объект в виде строки
* **signature** - подпись запроса, строка 

## Тело запроса ##
Каждый запрос обязательно должен содержать следующие параметры: 

* **version** - версия API, должно быть 1.0
* **public_key** - публичный ключ 

## Подпись ##
Попись запроса генерируется следующим образом:
signature = base64(sha1(private_key + data + private_key))

* **base64** - функция кодирования информации в 64-разрядный код
* **sha1** - функция хеширования алгоритмом SHA1
* **private_key** - закрытый ключ
* **data** - тело запроса

## Ответ сервера ##
Ответ формируется в виде JSON объекта, который содержит следующие параметры:

* **result** - общий результат обработки запроса, ok - успешно, error - ошибка

В случае ошибки дополнительно добавляются параметры:

* **err_code** - код ошибки (см. ниже)
* **err_description** - описание ошибки

Пример ответа с ошибкой:

```
#!json

{
    "result": "error",
    "err_code": 1000,
    "err_description": "Invalid signature"
}
```

# ----- Методы API ----- #

# Метод: Ping #

**Не требует подписи**

**HTTP метод**: GET  
**Формат запроса**: нет  
**Описание:**  
Служит для проверки работоспособности сервера.  
**Формат ответа:**

```
#!json
{
   "result": "ok",
   "timestamp": 635623828769954693
}
```
* **timestamp** - текущие дата/время сервера (UTC) в тиках (DateTime)

# Метод: SearchWish #

**HTTP method:** POST  
**Описание:** Выполняет поиск по желаниям (кампаниям). Поиск выполняется по фамилии/имени автора желания, фамилии/имени получателя желания (включая их латинские варианты), по номеру телефона автора желания, по e-mail автора желания, по короткой ссылке и хеш-тегам. Метод возвращает список желаний c полями id, owner_name, recipient_name, wish_title, wish_amount, amount_collected, owner_avatar_url, recipient_avatar_url, wish_url, wish_code, not_for_owner.

**Формат запроса:**  

```
#!json

{
    "version": "1.0"
    "public_key": "xxx",
    "query": "Yuri"
}
```

* **query** - Текст запроса (string, 128)

**Формат ответа**

```
#!json
{
    "result": "ok",
    "wishes": [
        {
            "id": "eedc1bcc-d354-4a0e-bb6b-8ff9617aff02",
            "owner_name": "Юрий Шевченко",
            "recipient_name": null,
            "wish_title": "iPhone 7",
            "wish_amount": 12345.0,
            "amount_collected": 111.0,
            "owner_avatar_url": "https://az798174.vo.msecnd.net/mainprodcdn/f003b1adaf4c4497bedd086adfd9e02aa708cd0aed404fc485c8ec90fd30460a.png",
            "recipient_avatar_url": null,
            "wish_url": "https://wirnd.com/ykzo0",
            "wish_code": "ykzo0",
            "not_for_owner": false
        }
    ]
}
```

* **wishes** - массив с результатами поиска

Поля у обеъкта из результатов поиска:

* **id** - Идентификатор желания в сервисе Wishround (GUID)
* **owner_name** - Имя и фамилия автора (владельца) желания (string, 128)
* **recipient_name** - Имя и фамилия получателя желания, может быть пустым, задаётся, если желание создавалось для друга, а не для автора желания (string, 128)
* **wish_title** - Название желания (string, 256)
* **wish_amount** - Сумма, которую необходимо собрать (float)
* **amount_collected** - Сумма собранных средств (float)
* **owner_avatar_url** - Адрес изображения - аватарки автора желания
* **recipient_avatar_url** - Адрес изображения - аватарки получателя желания
* **wish_url** - Ссылка на желание
* **wish_code** - Короткий код желания (для ссылки)
* **not_for_owner** - Желание было создано не для автора, а для другого человека

# Метод: WishChipIn #

**HTTP method:** POST  
**Описание:** Взнос на желание (подтверждение уже оплаченного взноса)

**Формат запроса:**  

```
#!json

{
    "version": "1.0"
    "public_key": "xxx",
    "wish_id": "eedc1bcc-d354-4a0e-bb6b-8ff9617aff02",
    "payment_id": "XXX",
    "amount": 123.0,
    "greet": "С днём рождения!",
    "contributor_name": "Yuri Schevchenko",
    "contributor_email": "ys@wishround.com",
    "contributor_phone": "+380123456789",
    "contributor_avatar": "https://az798174.vo.msecnd.net/mainprodcdn/f003b1adaf4c4497bedd086adfd9e02aa708cd0aed404fc485c8ec90fd30460a.png",
    "hide_amount": false,
    "anonymous": false
}
```

* **wish_id** - Идентификатор желания в сервисе Wishround (GUID)
* **payment_id** - Идентификатор платежа, по которому потом можно будет перепроверить его достоверность
* **amount** - Сумма взноса (float)
* **greet** - Пожелание к взносу (string, 1000)
* **contributor_name** - Имя и фамилия человека, сделавшего взнос (string, 128)
* **contributor_email** - E-mail человека, сделавшего взнос (string, 128)
* **contributor_phone** - Номер телефона человека, сделавшего взнос (string, +380XXXXXXXXX)
* **contributor_avatar** - Адрес изображения - аватарки человека, сделавшего взнос (string, 255)
* **hide_amount** - Скрыть сумму подарка от друзей на странице желания
* **anonymous** - Отметить взнос как анонимный на странице желания

**Формат ответа**

```
#!json
{
    "result": "ok"
}
```
