 mysql> SELECT * FROM products LIMIT 20;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '+------------+------------------+---------------------------+----------+--------' at line 1
```
mysql> +------------+------------------+---------------------------+----------+----------------+---------------------+
    -> | product_id | name             | description               | price    | stock_quantity | created_at          |
    -> +------------+------------------+---------------------------+----------+----------------+---------------------+
    -> |          1 | Chu?i tiêu       | Chu?i chín vàng ng?t th?m | 15000.00 |            200 | 2025-09-29 00:47:37 |
    -> |          2 | Cam sành         | Cam t??i m?ng n??c        | 25000.00 |            150 | 2025-09-29 00:47:37 |
    -> |          3 | D?a h?u          | D?a h?u ?? ru?t ng?t      | 18000.00 |             80 | 2025-09-29 00:47:37 |
    -> |          4 | Xoài cát Hòa L?c | Xoài th?m ngon, ng?t l?m  | 35000.00 |            120 | 2025-09-29 00:47:37 |
    -> |          5 | Lê Hàn Qu?c      | Lê giòn, ng?t thanh       | 40000.00 |             90 | 2025-09-29 00:47:37 |
    -> +------------+------------------+---------------------------+----------+----------------+---------------------+
    -> 5 rows in set (0.05 sec)

```