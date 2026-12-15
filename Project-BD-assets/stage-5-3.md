# Проверки 7–9

Каждый запрос проверяет, отклонит ли PostgreSQL некорректные данные. В последнем столбце указан код ошибки.

| Проверка | Проверочный запрос | SQLSTATE |
| --- | --- | --- |
| Результат без времени взятия | UPDATE lab_test SET sampled_at = NULL WHERE id = 1; | 23514 |
| Пустой результат | UPDATE lab_test SET result = ' ' WHERE id = 1; | 23514 |
| Завершение без заключения | UPDATE visit SET status_id = 2 WHERE id = 19; | 23514 |

![Проверки 7–9](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-5-3.png)

[Вернуться к материалу](../Project-BD.md#stage-5)
