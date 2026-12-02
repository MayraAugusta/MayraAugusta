-- Extensão do projeto store-database
-- Objetivo: ligar vendas a produtos e registrar a data, para permitir análises.
-- ATENÇÃO: não testei estas consultas. Rode no pgAdmin com dados de exemplo
-- e ajuste os nomes se o seu store.sql for diferente.

-- 1) Data da venda e itens da venda ------------------------------------------
ALTER TABLE sales ADD COLUMN IF NOT EXISTS sale_date DATE DEFAULT CURRENT_DATE;

CREATE TABLE IF NOT EXISTS sales_items (
    id_item     SERIAL PRIMARY KEY,
    sale_id     INTEGER NOT NULL REFERENCES sales(id_sales),
    product_id  INTEGER NOT NULL REFERENCES products(id_product),
    quantity    INTEGER NOT NULL CHECK (quantity > 0)
);

-- 2) Faturamento por categoria (JOIN + GROUP BY) ------------------------------
SELECT p.category,
       SUM(p.price::numeric * si.quantity) AS revenue
FROM sales_items si
JOIN products p ON p.id_product = si.product_id
GROUP BY p.category
ORDER BY revenue DESC;

-- 3) Ranking de vendedores por faturamento -----------------------------------
SELECT s.sel_name,
       COUNT(DISTINCT sa.id_sales)                  AS total_sales,
       SUM(p.price::numeric * si.quantity)          AS revenue
FROM sales sa
JOIN sellers s       ON s.id_seller   = sa.seller_id
JOIN sales_items si  ON si.sale_id    = sa.id_sales
JOIN products p      ON p.id_product  = si.product_id
GROUP BY s.sel_name
ORDER BY revenue DESC;

-- 4) Ticket médio por venda (CTE) --------------------------------------------
WITH sale_totals AS (
    SELECT si.sale_id,
           SUM(p.price::numeric * si.quantity) AS total
    FROM sales_items si
    JOIN products p ON p.id_product = si.product_id
    GROUP BY si.sale_id
)
SELECT ROUND(AVG(total), 2) AS average_ticket
FROM sale_totals;

-- 5) Top 3 produtos de cada categoria (função de janela) ---------------------
WITH product_revenue AS (
    SELECT p.category,
           p.prod_name,
           SUM(p.price::numeric * si.quantity) AS revenue
    FROM sales_items si
    JOIN products p ON p.id_product = si.product_id
    GROUP BY p.category, p.prod_name
)
SELECT *
FROM (
    SELECT category,
           prod_name,
           revenue,
           RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS position
    FROM product_revenue
) ranked
WHERE position <= 3
ORDER BY category, position;

-- 6) Faturamento mensal e variação sobre o mês anterior ----------------------
WITH monthly AS (
    SELECT DATE_TRUNC('month', sa.sale_date) AS month,
           SUM(p.price::numeric * si.quantity) AS revenue
    FROM sales sa
    JOIN sales_items si ON si.sale_id   = sa.id_sales
    JOIN products p     ON p.id_product = si.product_id
    GROUP BY DATE_TRUNC('month', sa.sale_date)
)
SELECT month,
       revenue,
       ROUND(
           (revenue - LAG(revenue) OVER (ORDER BY month))
           / NULLIF(LAG(revenue) OVER (ORDER BY month), 0) * 100, 1
       ) AS variation_pct
FROM monthly
ORDER BY month;
