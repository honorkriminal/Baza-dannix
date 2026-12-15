# Проверки 4–6

Каждый запрос проверяет, отклонит ли PostgreSQL некорректные данные. В последнем столбце указан код ошибки.

| Проверка | Проверочный запрос | SQLSTATE |
| --- | --- | --- |
| Окончание равно началу | UPDATE visit SET ends_at = starts_at WHERE id = 19; | 23514 |
| Результат раньше взятия | UPDATE lab_test SET result_at = sampled_at - INTERVAL '1 minute' WHERE id = 1; | 23514 |
| Результат без даты | UPDATE lab_test SET result_at = NULL WHERE id = 1; | 23514 |

![Проверки 4–6](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-5-2.png)

[Вернуться к материалу](../Project-BD.md#stage-5)
