# dux

- DuckDB のデスクトップアプリ
- DuckDB のTUIをそのままGUIのアプリにしたかんじ。
- SQL の実行とかグラフ化とかできる。
- AI とも繋げられる？らしい

sample sql
```sql
-- create orders table
CREATE OR REPLACE TABLE orders AS
SELECT
  i AS order_id,
  DATE '2026-01-01' + CAST(floor(random() * 365) AS INTEGER) AS ordered_on,
  ['東京', '大阪', '福岡', '札幌'][1 + CAST(floor(random() * 4) AS INTEGER)] AS city,
  ['coffee', 'tea', 'juice'][1 + CAST(floor(random() * 3) AS INTEGER)] AS product,
  1 + CAST(floor(random() * 10) AS INTEGER) AS quantity,
  (300 + floor(random() * 700))::INTEGER AS unit_price
FROM range(1000000) AS r(i);

-- show column statistics
SUMMARIZE orders;

-- select all
SELECT * FROM orders;

-- revenue by city and product
SELECT city, product, count(*) AS order_count, sum(quantity * unit_price) AS revenue
FROM orders
GROUP BY ALL
ORDER BY revenue DESC;
```

## Links
- https://github.com/duckdb/dux
