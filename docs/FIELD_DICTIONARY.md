# Словарь полей и обоснование структуры  (ариант 30  агазин спортивных наколенников)

1. category (category_id PK, name UNIQUE) и subcategory (subcategory_id PK, category_id FK, name, UNIQUE(category_id, name))  справочники категорий и подкатегорий в 3Ф; ON DELETE RESTRICT защищает родительские записи от удаления при наличии дочерних.
2. manufacturer (manufacturer_id PK, name UNIQUE) и size (size_id PK, label UNIQUE)  справочники производителей и размерных маркировок (S, L).
3. product (product_id PK, subcategory_id FK, manufacturer_id FK, name, image_path, description, composition, price DECIMAL(12,2) CHECK(price>0), UNIQUE(name, manufacturer_id))  каталог моделей с текущей ценой прайс-листа.
4. stock_item (item_id PK, product_id FK, size_id FK, available INT CHECK(available>=0), UNIQUE(product_id, size_id))  остатки конкретных размерных позиций; уникальная пара запрещает дублирование позиции модель-размер.
5. app_role (role_id PK, name UNIQUE) и customer (customer_id PK, login UNIQUE, last_name, first_name, patronymic, role_id FK)  роли предметной области и покупатели.
6. sales_order (order_id PK, customer_id FK, ordered_at)  заголовки заказов покупателей.
7. order_line (order_id FK, item_id FK, quantity INT CHECK(quantity>0), unit_price DECIMAL(12,2) CHECK(unit_price>0), PRIMARY KEY(order_id, item_id))  строки заказа с фиксацией исторической цены покупки unit_price, независимой от последующих изменений product.price. ля order_id задано ON DELETE CASCADE, для item_id  ON DELETE RESTRICT.
