# Neoversity. RDB. Homeworks 7

Опис домашнього завдання

1. Напишіть SQL-запит, який для таблиці `orders` з атрибута `date` витягує рік, місяць і число. Виведіть на екран їх у три окремі атрибути поряд з атрибутом `id` та оригінальним атрибутом `date` (всього вийде 5 атрибутів).

    ```sql
    SELECT
        id,
        date,
        YEAR(date)  AS date_year,
        MONTH(date) AS date_month,
        DAY(date)   AS date_day
    FROM orders;
    ```

    !['Result 1'](data/p1.png)

2. Напишіть SQL-запит, який для таблиці `orders` до атрибута `date` додає один день. На екран виведіть атрибут `id`, оригінальний атрибут `date` та результат додавання.

    ```sql
    SELECT
        id,
        date,
        DATE_ADD(date, INTERVAL 1 DAY) AS date_plus_day
    FROM orders;
    ```

    !['Result 2'](data/p2.png)

3. Напишіть SQL-запит, який для таблиці `orders` для атрибута `date` відображає кількість секунд з початку відліку (показує його значення `timestamp`). Для цього потрібно знайти та застосувати необхідну функцію. На екран виведіть атрибут `id`, оригінальний атрибут `date` та результат роботи функції.

    ```sql
    SELECT
        id,
        date,
        UNIX_TIMESTAMP(date) AS timestamp_seconds
    FROM orders;
    ```

    !['Result 3'](data/p3.png)

4. Напишіть SQL-запит, який рахує, скільки таблиця `orders` містить рядків з атрибутом `date` у межах між `1996-07-10 00:00:00` та `1996-10-08 00:00:00`.

    ```sql
    SELECT COUNT(*) AS total_rows
    FROM orders
    WHERE date BETWEEN '1996-07-10 00:00:00' AND '1996-10-08 00:00:00';
    ```

    !['Result 4'](data/p4.png)

5. Напишіть SQL-запит, який для таблиці `orders` виводить на екран атрибут `id`, атрибут `date` та JSON-об’єкт `{"id": <атрибут id рядка>, "date": <атрибут date рядка>}`. Для створення JSON-об’єкта використайте функцію.

    ```sql
    SELECT
        id,
        date,
        JSON_OBJECT(
            'id', id,
            'date', date
        ) AS json_value
    FROM orders;
    ```

    !['Result 5'](data/p5.png)
