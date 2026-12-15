# Проверки 1–3

Каждый запрос проверяет, отклонит ли PostgreSQL некорректные данные. В последнем столбце указан код ошибки.

| Проверка | Проверочный запрос | SQLSTATE |
| --- | --- | --- |
| Повтор первичного ключа | INSERT INTO animal_species (id,name) OVERRIDING SYSTEM VALUE VALUES (1,'Тест'); | 23505 |
| Несуществующий владелец | INSERT INTO animal (owner_id,name,species_id) VALUES (9999,'Тест',1); | 23503 |
| Повтор логина | INSERT INTO owner (full_name,phone,login) VALUES ('Тест','000','client1'); | 23505 |

![Проверки 1–3](https://raw.githubusercontent.com/honorkriminal/Baza-dannix/a3961d09f71678446daa827a6989251897f98b27/Project-BD-assets/stage-5-1.png)

[Вернуться к материалу](../Project-BD.md#stage-5)
