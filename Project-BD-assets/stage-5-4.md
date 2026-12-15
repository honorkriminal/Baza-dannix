# Проверки 10–12

Каждый запрос проверяет, отклонит ли PostgreSQL некорректные данные. В последнем столбце указан код ошибки.

| Проверка | Проверочный запрос | SQLSTATE |
| --- | --- | --- |
| Повторное открытие завершённого приёма | UPDATE visit SET status_id = 1 WHERE id = 1; | 23514 |
| Удаление используемого вида | DELETE FROM animal_species WHERE id = 1; | 23503 |
| Пересечение у врача | INSERT INTO visit (animal_id,doctor_id,type_id,status_id,starts_at,ends_at) VALUES (14,1,1,1,'2026-12-01 09:10+03','2026-12-01 09:20+03'); | 23P01 |

![Проверки 10–12](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-5-4.png)

[Вернуться к материалу](../Project-BD.md#stage-5)
