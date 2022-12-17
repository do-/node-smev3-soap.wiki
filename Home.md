`node-smev3-soap` -- библиотека node.js для формирования SOAP-запросов к Системе межведомственного электронного взаимодействия 3-й версии [(СМЭВ 3)](https://info.gosuslugi.ru/docs/section/%D0%A1%D0%9C%D0%AD%D0%92_3/).

Здесь рассматривается только задача составления текста сообщений в соответствии с утверждёнными схемами XML. Отправка сообщений по сети, разбор ответов и т. п. задачи должны решаться приложениями, использующими `node-smev3-soap`, а не ей самой.

Подписывание сообщений также не относится к задачам, решаемым данной библиотекой. Она генерирует XML-документы, некоторое из элементов которых помечены атрибутами `Id`. Предполагается, что электронная подпись прикрепляется вызовом отдельного сервиса перед отправкой сообщения в СМЭВ.

# Установка 
```
npm install smev3-soap
```

# Использование 
```js
const {SmevSoap} = require ('smev3-soap')
const smevSoap = new SmevSoap ()

const OriginalMessageID = '59a8e1bd-7cdd-11ed-a125-005056a5851b'
const data = {
  ExportDebtRequestsRequest: {	
    "information-system-id": "b94248ec-d124-4314-a751-8b4774e07a23",
    "organization-id": "33b5b356-0f18-433a-9b94-c27e9eab20c8",
    "request-id": [
      "00340f85-770f-11ed-a004-fb0ae3eac2d0",
      "02fa3465-770f-11ed-8349-a9c992e8328b",
    ],
  }
}

const sendRequestXML = smevSoap.sendRequest (OriginalMessageID, data, 'dom-gosuslugi-ru-smev3-debt-responses.xsd')
const getResponseXML = smevSoap.getResponse ()

const MessageId      = '9552f341-4b2b-4cb3-b0b5-fea58fa165e1'
const ackXML         = smevSoap.ack (MessageId)
```
# Конструктор
```js
const smevSoap = new SmevSoap (/*{
//  soap: '1.1',
//  smev: '1.1',
//  declaration: {encoding: 'UTF-8'},
//  header: '',
}*/)
```
Создаёт экземпляр объекта, пригодный для генерации множества SOAP-сообщений с аналогичным набором опций.
## Опции
| Имя  | По умолчанию | Описание | Примечание |
| ---- | ------------ | -------- | ---------- |
| `soap`  | `'1.1'`  | Версия SOAP | Допустимо '1.1' или '1.2' |
| `smev`  | `'1.1'`  | Версия СМЭВ | Пока допустимо только '1.1' |
| `declaration`  | `{encoding: 'UTF-8'}` | Содержимое декларации XML | Можно подавить вывод декларации, указав `null`, или же установить собствееный `encoding`. В последнем случае, скорее всего, потребуется дополнительное перекодирование результата, поскольку XML генерируется всегда как String|
| `header` | `undefined`  | Содержимое SOAP-элемента Header | По умолчанию (`undefined`) `Header` отсутствует. Иначе он генерируется, причём значение опции `header` подставляется внутрь как есть (без замены скобок, кавычек и т. п.). В частности, если требуется пустой `Header`, можно указать здесь строку нулевой длины (`''`)|

# Методы
## `sendRequest `
```js
const {SmevSoap} = require ('smev3-soap')
const smevSoap = new SmevSoap ()

const OriginalMessageID = '59a8e1bd-7cdd-11ed-a125-005056a5851b'
const data = {
  ExportDebtRequestsRequest: {	
    "information-system-id": "b94248ec-d124-4314-a751-8b4774e07a23",
    "organization-id": "33b5b356-0f18-433a-9b94-c27e9eab20c8",
    "request-id": [
      "00340f85-770f-11ed-a004-fb0ae3eac2d0",
      "02fa3465-770f-11ed-8349-a9c992e8328b",
    ],
  }
}

const sendRequestXML = smevSoap.sendRequest (OriginalMessageID, data, 'dom-gosuslugi-ru-smev3-debt-responses.xsd'/*, {
// Id: 1,
// test: true,
}*/)
```
### Опции
| Имя  | По умолчанию | Описание | Примечание |
| ---- | ------------ | -------- | ---------- |
| `Id` | `'U' + OriginalMessageID` | Атрибут `Id` | Используется для обозначения подписываемого элемента. Значение самостоятельного смысла не имеет, так что необходимость в его использовании маловероятна |
| `test` | `false` | Лобавлять ли `TestMessage` | При истинном значении этой опции `TestMessage` добавляется |
