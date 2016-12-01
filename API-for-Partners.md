# Общие сведения

Для начала работы с API необходимо:

Получить приватный и публичный ключи (напишите запрос на api@wishround.com)

Запросы необходимо отправлять методом POST на URL https://wishround.com/ua/api/request с двумя параметрами **data** и **signature**, где:

**data** - результат функции:
**base64\_encode( $json\_string )**

**signature** - результат функции:
**base64\_encode(sha1($private\_key . $data . $private\_key, 1))**

Ответ сервер возвращает в виде json строки

## Общие параметры запроса

| **Param** | **Required** | **Type** | **Description** |
| --- | --- | --- | --- |
| version | yes | Number | Версия API. Текущее значение – 1 |
| public\_key | yes | String | Публичный ключ |
| action | yes | String | Необходимый метод API (см. ниже) |

# Допустимые методы

## **Метод** **SearchWishes (**action:&#39;search\_wishes&#39;**)**

Поиск желания по:

- Название желания
- Имя получателя желания
- Имя получателя желания латиницей
- Номер телефона автора желания
- E-mail автора желания
- Короткая ссылка на желание

**Запрос:**

| **Param** | **Required** | **Type** | **Description** |
| --- | --- | --- | --- |
| version | yes | Number | Версия API. Текущее значение – 1 |
| public\_key | yes | String | Публичный ключ |
| action | yes | String | search\_wishes |
| query | yes | String | Текст для поиска (минимум 3 символа) |

**Ответ:**

| **Field** | **Type** | **Description** |
| --- | --- | --- |
| err\_code | Number | Код ошибки (в случае, если возникла ошибка) |
| err\_description | String | Описание ошибки (в случае, если возникла ошибка) |
| version | Number | Версия API. Текущее значение – 1 |
| action | String | search\_wishes |
| wishes | Array (Object) | Найденные желания (описание объекта см. ниже) |

**Объект**  **wish** :

| **Field** | **Type** | **Description** |
| --- | --- | --- |
| id | String (36) | Идентификатор желания (Guid) |
| title | String (500) | Название желания |
| amount | Number (0.00) | Сумма, которую собирает автор желания |
| balance | Number (0.00) | Собранная на текущий момент сумма |
| anniversary\_type | String (20) | Тип события, связанный с желанием: **birthday** – день рождения, **party** – вечеринка, **wedding** – свадьба, **travel** – путешествие, **child** – рождение ребёнка, **housewarming** – новоселье, **no\_reason** – просто так, **womens\_day** – 8-е марта |
| recipient\_name | String (200) | Имя и фамилия получателя желания |
| recipient\_avatar | String (500) | URL изображения – аватарка получателя желания |

## **Метод** **GetWishInfo (**action:&#39;get\_wish&#39;**)**

Получение информации о желании по его идентификатору

**Запрос:**

| **Param** | **Required** | **Type** | **Description** |
| --- | --- | --- | --- |
| version | yes | Number | Версия API. Текущее значение – 1 |
| public\_key | yes | String | Публичный ключ |
| action | yes | String | get\_wish |
| wish\_id | yes | String | Идентификатор желания (Guid) |

**Ответ:**

| **Field** | **Type** | **Description** |
| --- | --- | --- |
| err\_code | Number | Код ошибки (в случае, если возникла ошибка) |
| err\_description | String | Описание ошибки (в случае, если возникла ошибка) |
| version | Number | Версия API. Текущее значение – 1 |
| action | String | get\_wish |
| wish\_id | String (36) | Идентификатор желания (Guid) |
| wish\_url | String (128) | Ссылка на желание вида https://wirnd.com/xxxxx |
| wish\_title | String (500) | Название желания |
| wish\_amount | Number (0.00) | Сумма, которую собирает автор желания |
| wish\_balance | Number (0.00) | Собранная на текущий момент сумма |
| wish\_anniversary\_type | String (20) | Тип события, связанный с желанием: **birthday** – день рождения, **party** – вечеринка, **wedding** – свадьба, **travel** – путешествие, **child** – рождение ребёнка, **housewarming** – новоселье, **no\_reason** – просто так, **womens\_day** – 8-е марта  |
| wish\_date | String (10) | Дата события, указанная автором при создании в виде **дд.мм.гггг** |
| wish\_owner\_name | String (200) | Имя и фамилия автора желания |
| wish\_owner\_avatar | String (500) | URL изображения – аватарка автора желания |
| wish\_not\_for\_owner | Bool | Желание создано не для автора, а для другого человека |
| wish\_recipient\_name | String (200) | Имя и фамилия получателя желания (следует использовать только если желание создано не для автора) |
| wish\_recipient\_avatar | String (500) | URL изображения – аватарка получателя желания (следует использовать только если желание создано не для автора) |
| wish\_description | String (1000) | Описание желания, указанное автором при создании желания |
| wish\_user\_link | String (500) | Ссылка на товар, указанная автором желания либо установленная автоматически при создании желания с сайта-партнёра |
| wish\_merchant | String (128) | Название сайта-партнёра, если желание было создано не вручную |
| wish\_images | Array (String) | Массив строк, содержащий изображения, загруженные автором желания |

MethodNotAllowed = 1,
        DataIsEmpty = 2,
        SignatureIsEmpty = 3,
        FailToParseData = 4,
        InvalidApiVersion = 5,
        InvalidPublicKey = 6,
        InvalidSignature = 7,
        InvalidAction = 8,
        InvalidRequest = 9,
        InternalErrorUnexpectedBranch = 80,
        InvalidEntityState = 90,
        InvalidRegionalSite = 97,
        EntityNotFound = 98,
        InternalErrorDb = 99,
        InvalidWishId = 101,
## Коды ошибок
| **Code** | **Description** |
| --- | --- |
| 2 | Параметр data пуст |
| 3 | Параметр signature пуст |
| 4 | Ошибка разбора запроса |
| 5 | Недопустимая версия API |
| 6 | Неверный публичный ключ |
| 7 | Неверная подпись |
| 8 | Недопустимый метод API |
| 9 | Неверный/неполный запрос |
| 90 | Недопустимый статус объекта |
| 97 | Недопустимый рег. сайт желания |
| 98 | Объект не найден |
| 99 | Внутренняя ошибка |
| 101 | Неверный идентификатор желания |
