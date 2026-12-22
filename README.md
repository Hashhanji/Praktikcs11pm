# У .11  ариант 30: агазин спортивных наколенников

- сновная : pm11_v30 (сравнение utf8mb4_bin)
- роверочная копия: pm11_check_v30
-  чистого развёртывания: pm11_restore_v30

## орядок чистого развёртывания
1. Создать пустую  со сравнением utf8mb4_bin.
2. мпортировать sql/01_schema.sql (создание 10 предметных таблиц в 3Ф).
3. мпортировать sql/02_staging.sql (создание 5 stg-таблиц и журнала import_issue).
4. агрузить 5 CSV-файлов из data/variant-30/ в формате UTF-8 с пропуском 1 строки заголовка и явным указанием столбцов:
   - stg_products <- products.csv: category,subcategory,image_path,name,manufacturer,description,composition,price
   - stg_sizes <- sizes.csv: label
   - stg_stock <- stock.csv: name,manufacturer,size,available
   - stg_users <- users.csv: last_name,first_name,patronymic,login,role
   - stg_orders <- orders.csv: order_id,ordered_at,full_name,category,name,manufacturer,size,quantity,unit_price
5. мпортировать sql/03_import.sql (транзакционный перенос данных с контролем журнала import_issue).
6. мпортировать sql/04_queries.sql (создание представлений catalog и order_totals и сверка контрольных сумм: 5, 2, 10, 2, 1, 1, остатки 19, история 130.00).
