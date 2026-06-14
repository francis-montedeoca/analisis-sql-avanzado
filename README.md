-- ================================================
-- SQL AVANZADO — Consultas de práctica
-- Dataset: ventas (15 registros)
-- ================================================

-- 1. CTE BÁSICA — Ventas por región
WITH ventas_por_region AS (
    SELECT 
        region,
        COUNT(*) as total_ventas,
        SUM(monto) as total_monto,
        AVG(monto) as promedio_monto
    FROM ventas
    GROUP BY region
)
SELECT *
FROM ventas_por_region
ORDER BY total_monto DESC;

-- ================================================

-- 2. CTEs MÚLTIPLES — Clasificar regiones
WITH 
ventas_region AS (
    SELECT region, SUM(monto) as total_region
    FROM ventas
    GROUP BY region
),
promedio_general AS (
    SELECT AVG(total_region) as promedio
    FROM ventas_region
),
clasificacion AS (
    SELECT 
        v.region,
        v.total_region,
        p.promedio,
        CASE 
            WHEN v.total_region > p.promedio THEN 'Por encima del promedio'
            ELSE 'Por debajo del promedio'
        END as rendimiento
    FROM ventas_region v, promedio_general p
)
SELECT * FROM clasificacion
ORDER BY total_region DESC;

-- ================================================

-- 3. WINDOW FUNCTIONS — ROW_NUMBER, RANK, DENSE_RANK
SELECT 
    vendedor,
    monto,
    ROW_NUMBER() OVER (ORDER BY monto DESC) as row_num,
    RANK()       OVER (ORDER BY monto DESC) as rank,
    DENSE_RANK() OVER (ORDER BY monto DESC) as dense_rank
FROM ventas
ORDER BY monto DESC;

-- ================================================

-- 4. TOP 2 VENTAS POR VENDEDOR — CTE + Window Function
WITH ventas_ranked AS (
    SELECT 
        vendedor,
        cliente,
        monto,
        ROW_NUMBER() OVER (
            PARTITION BY vendedor 
            ORDER BY monto DESC
        ) as ranking
    FROM ventas
)
SELECT vendedor, cliente, monto, ranking
FROM ventas_ranked
WHERE ranking <= 2
ORDER BY vendedor, ranking;

-- ================================================

-- 5. CASE WHEN — Segmentación de ventas
WITH ventas_segmentadas AS (
    SELECT 
        vendedor,
        categoria,
        monto,
        CASE 
            WHEN monto >= 1000 THEN 'Premium'
            WHEN monto >= 300  THEN 'Medio'
            WHEN monto >= 100  THEN 'Básico'
            ELSE 'Mínimo'
        END as segmento
    FROM ventas
)
SELECT 
    vendedor,
    segmento,
    COUNT(*) as cantidad,
    SUM(monto) as total,
    ROUND(SUM(monto) * 100.0 / SUM(SUM(monto)) OVER (PARTITION BY vendedor), 1) as pct_del_vendedor
FROM ventas_segmentadas
GROUP BY vendedor, segmento
ORDER BY vendedor, total DESC;

-- ================================================

-- 6. RETO INTEGRADOR — Ranking completo de vendedores
WITH ventas_por_vendedor AS (
    SELECT
        vendedor,
        COUNT(*) AS cantidad_ventas,
        SUM(monto) AS total_ventas,
        ROUND(AVG(monto), 2) AS promedio_por_venta
    FROM ventas
    GROUP BY vendedor
)
SELECT
    vendedor,
    cantidad_ventas,
    total_ventas,
    promedio_por_venta,
    ROUND(
        total_ventas * 100.0 /
        SUM(total_ventas) OVER (),
        2
    ) AS porcentaje_del_total,
    DENSE_RANK() OVER (
        ORDER BY total_ventas DESC
    ) AS ranking
FROM ventas_por_vendedor
ORDER BY ranking;
