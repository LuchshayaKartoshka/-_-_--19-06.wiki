# Тема: «Разработка средств информационной поддержки для анализа и систематизации стандартов в области цифровой промышленности»

**Цель исследования** – обеспечение процесса доступа к систематизированным стандартам с помощью средств информационной поддержки.

**Объект исследования** – средства информационной поддержки для анализа и систематизации стандартов.

**Предмет исследования** – цифровая среда для качественной разработки средств информационной поддержки.

***

Рассмотрим процесс заполнения базы данных.

### Use case

![Use case](https://user-images.githubusercontent.com/79278441/208305653-8ab157b5-7069-4871-a122-628631eb1bd9.PNG)

_Код:_

`@startuml`

`skinparam monochrome true`

`hide circle`

`hide methods`

`left to right direction`

`actor P1 as "Эксперт"`

`actor M1 as "ПО"`

`usecase F1 as "Определение правил заполнения"`

`usecase F2 as "Классифицирование стандартов"`

`usecase F3 as "Заполнение справочников"`

`P1 -- (F1)`

`P1 -- (F2)`

`P1 -- (F3)`

`(F1) -- M1`

`(F2) -- M1`

`(F3) -- M1`

`@enduml`

***

### ERD (Class)

![ERD](https://user-images.githubusercontent.com/79278441/208305957-3b77acc9-f258-4b55-9cec-07cfdf900508.PNG)

_Код:_

`@startuml`

`skinparam class {`

`BackgroundColor White`

`ArrowColor Black`

`BorderColor Black`

`}`

`class In as "Входящий"`

`class Out as "Выходящий"`

`class man as "Управляющий"`

`class inf as "Информация"`

`class vnesh as "Внешний"`

`class vnutr as "Внутренний"`

`class comp as "Занесенный в базу стандарт"`

`class no as "Стандарт не соответствует теме"`

`class res as "Стандарт"`

`class rule as "Правила электронного документооборота"`

`class Use as "Должностные инструкции"`

`Потоки <|-- In`

`Потоки <|-- Out`

`Потоки <|-- man`

`In <|-- inf`

`man <|-- vnesh`

`man <|-- vnutr`

`Out<|-- comp`

`Out<|-- no`

`inf<|-- res`

`vnesh <|-- rule`

`vnutr <|-- Use`

`hide members`

`hide circle`

`hide methods`

`@enduml`

***

### Uml (Sequence)

![S](https://user-images.githubusercontent.com/79278441/208306577-a4bcebf8-c9dc-49d6-a596-d835c993eca0.PNG)

_Код:_

`@startuml`

`skinparam monochrome true`

`actor Эксперт as user`

`participant "Интерфейс 1С" as web`

`database "База данных" as base`

`user -> web : Внесение данных`

`activate web`

`web -> base : Обновление информации `

`activate base`

`base -> web : Успешное внесение данных`

`web -> user : Отображение внесенных данных`

`deactivate base`

`deactivate web`

`@enduml`