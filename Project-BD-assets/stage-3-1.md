# Логическая схема девяти таблиц

В центре схемы находится приём. Он связывает животное, врача, тип и статус визита. Назначения и анализы относятся к конкретному приёму.

| Внешний ключ | Ссылается на | ON UPDATE | ON DELETE |
| --- | --- | --- | --- |
| Животное · код владельца | ладелец | CASCADE | RESTRICT |
| Животное · код вида | ид животного | CASCADE | RESTRICT |
| Приём · код животного | ивотное | CASCADE | RESTRICT |
| Приём · код врача | рач | CASCADE | RESTRICT |
| Приём · код типа | ип приёма | CASCADE | RESTRICT |
| Приём · код статуса | татус приёма | CASCADE | RESTRICT |
| Назначение · номер приёма | риём | CASCADE | RESTRICT |
| Анализ · номер приёма | риём | CASCADE | RESTRICT |

![Логическая схема девяти таблиц](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-3-1.png)

[Вернуться к материалу](../Project-BD.md#stage-3)
