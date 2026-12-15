# Проверки 13–14

Каждый запрос проверяет, отклонит ли PostgreSQL некорректные данные. В последнем столбце указан код ошибки.

| Проверка | Проверочный запрос | SQLSTATE |
| --- | --- | --- |
| Пересечение у питомца | INSERT INTO visit (animal_id,doctor_id,type_id,status_id,starts_at,ends_at) VALUES (1,10,1,1,'2026-12-01 09:10+03','2026-12-01 09:20+03'); | 23P01 |
| Недопустимый начальный статус | INSERT INTO visit (animal_id,doctor_id,type_id,status_id,starts_at,ends_at) VALUES (14,10,1,3,'2026-12-01 20:00+03','2026-12-01 20:30+03'); | 23514 |

![Проверки 13–14](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-5-5.png)

[Вернуться к материалу](../Project-BD.md#stage-5)
