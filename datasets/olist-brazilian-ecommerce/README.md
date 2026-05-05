# Olist Brazilian E-Commerce Public Dataset

Material académico para el curso de **Data Engineering — UTEC**.

## Descripción

Dataset público publicado por [Olist](https://www.olist.com), el mayor agregador de tiendas en marketplaces de Brasil. Contiene información de **~100,000 pedidos** realizados entre **2016 y 2018** en múltiples marketplaces brasileños. Permite analizar un pedido desde múltiples dimensiones: estado, precio, pago, performance de envío, ubicación del cliente, atributos del producto y reviews.

> Los datos son reales y han sido anonimizados. Las referencias a tiendas y partners fueron reemplazadas por nombres de las grandes casas de Game of Thrones.

## Fuente y licencia

- **Origen**: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Publicado por**: Olist (`olistbr`) — colaboradores: `andresionek`, `franciscomagioli`, `dabague`
- **Licencia**: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — uso no comercial, atribución requerida, derivados con la misma licencia.

## Archivos

Los 9 CSV originales están en [`raw/`](./raw/), sin modificaciones.

| Archivo | Filas | Descripción | Columnas clave |
|---|---:|---|---|
| `olist_orders_dataset.csv` | 99,441 | Tabla principal de pedidos: timestamps, status, fechas estimadas y reales de entrega. | `order_id` (PK), `customer_id` (FK) |
| `olist_order_items_dataset.csv` | 112,650 | Items por pedido (un pedido puede tener varios items y varios sellers). | `order_id` (FK), `product_id` (FK), `seller_id` (FK) |
| `olist_order_payments_dataset.csv` | 103,886 | Pagos por pedido: tipo (credit_card, boleto, voucher, debit_card), cuotas, valor. | `order_id` (FK) |
| `olist_order_reviews_dataset.csv` | 104,719 | Reviews escritos por los clientes: puntaje 1–5, título, mensaje, timestamps. | `review_id` (PK), `order_id` (FK) |
| `olist_customers_dataset.csv` | 99,441 | Clientes (uno por pedido — usar `customer_unique_id` para identificar al mismo cliente entre pedidos). | `customer_id` (PK), `customer_unique_id`, `customer_zip_code_prefix` |
| `olist_products_dataset.csv` | 32,951 | Catálogo de productos: categoría (en portugués), dimensiones, peso, número de fotos. | `product_id` (PK), `product_category_name` |
| `olist_sellers_dataset.csv` | 3,095 | Sellers: ubicación (ciudad, estado, zip). | `seller_id` (PK), `seller_zip_code_prefix` |
| `olist_geolocation_dataset.csv` | 1,000,163 | Mapeo de zip code prefix brasileño a coordenadas (lat/lng) y ciudad/estado. | `geolocation_zip_code_prefix` |
| `product_category_name_translation.csv` | 70 | Traducción de las categorías de producto de portugués a inglés. | `product_category_name`, `product_category_name_english` |

## Modelo relacional

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_PAYMENTS : has
    ORDERS ||--o{ ORDER_REVIEWS : receives
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    SELLERS ||--o{ ORDER_ITEMS : fulfills
    PRODUCTS }o--|| CATEGORY_TRANSLATION : translated_by
    CUSTOMERS }o--o{ GEOLOCATION : located_at
    SELLERS }o--o{ GEOLOCATION : located_at

    CUSTOMERS {
        string customer_id PK
        string customer_unique_id
        string customer_zip_code_prefix FK
        string customer_city
        string customer_state
    }
    ORDERS {
        string order_id PK
        string customer_id FK
        string order_status
        timestamp order_purchase_timestamp
        timestamp order_approved_at
        timestamp order_delivered_carrier_date
        timestamp order_delivered_customer_date
        date order_estimated_delivery_date
    }
    ORDER_ITEMS {
        string order_id FK
        int order_item_id
        string product_id FK
        string seller_id FK
        timestamp shipping_limit_date
        float price
        float freight_value
    }
    ORDER_PAYMENTS {
        string order_id FK
        int payment_sequential
        string payment_type
        int payment_installments
        float payment_value
    }
    ORDER_REVIEWS {
        string review_id PK
        string order_id FK
        int review_score
        string review_comment_title
        string review_comment_message
        timestamp review_creation_date
        timestamp review_answer_timestamp
    }
    PRODUCTS {
        string product_id PK
        string product_category_name FK
        int product_name_lenght
        int product_description_lenght
        int product_photos_qty
        float product_weight_g
        float product_length_cm
        float product_height_cm
        float product_width_cm
    }
    SELLERS {
        string seller_id PK
        string seller_zip_code_prefix FK
        string seller_city
        string seller_state
    }
    GEOLOCATION {
        string geolocation_zip_code_prefix
        float geolocation_lat
        float geolocation_lng
        string geolocation_city
        string geolocation_state
    }
    CATEGORY_TRANSLATION {
        string product_category_name PK
        string product_category_name_english
    }
```

**Notas de integridad**:
- `customer_id` en `orders` es único por pedido. Para identificar al mismo comprador entre pedidos usar `customer_unique_id`.
- `geolocation` tiene varios registros por `zip_code_prefix` (uno por punto reportado): para joins requiere agregación previa (p. ej. promedio o primer registro).
- Algunos `product_category_name` no tienen traducción en `product_category_name_translation` y viceversa.

## Cómo usar

### Python (pandas)

```python
import pandas as pd

base = "datasets/olist-brazilian-ecommerce/raw"

orders     = pd.read_csv(f"{base}/olist_orders_dataset.csv", parse_dates=[
    "order_purchase_timestamp", "order_approved_at",
    "order_delivered_carrier_date", "order_delivered_customer_date",
    "order_estimated_delivery_date",
])
customers  = pd.read_csv(f"{base}/olist_customers_dataset.csv")
items      = pd.read_csv(f"{base}/olist_order_items_dataset.csv", parse_dates=["shipping_limit_date"])
payments   = pd.read_csv(f"{base}/olist_order_payments_dataset.csv")
products   = pd.read_csv(f"{base}/olist_products_dataset.csv")
sellers    = pd.read_csv(f"{base}/olist_sellers_dataset.csv")

revenue_by_state = (
    orders.merge(customers, on="customer_id")
          .merge(items, on="order_id")
          .groupby("customer_state")["price"].sum()
          .sort_values(ascending=False)
)
print(revenue_by_state.head())
```

### SQL (DuckDB / SQLite — carga directa de CSV)

```sql
-- DuckDB: lectura directa, sin ingestar
CREATE OR REPLACE VIEW orders        AS SELECT * FROM read_csv_auto('raw/olist_orders_dataset.csv');
CREATE OR REPLACE VIEW order_items   AS SELECT * FROM read_csv_auto('raw/olist_order_items_dataset.csv');
CREATE OR REPLACE VIEW customers     AS SELECT * FROM read_csv_auto('raw/olist_customers_dataset.csv');

SELECT c.customer_state, SUM(oi.price) AS revenue
FROM orders o
JOIN customers   c  ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
GROUP BY 1
ORDER BY revenue DESC;
```

## Casos de uso sugeridos para Data Engineering

- **Modelado dimensional / star schema**: hechos `fact_order_items` + dimensiones `dim_customer`, `dim_product`, `dim_seller`, `dim_date`, `dim_geography`. Buen ejercicio para SCD tipo 1 vs tipo 2 sobre `dim_product`.
- **Pipelines ETL/ELT**: ingestar los CSV crudos a una zona *bronze* (parquet), limpiar y tipar a *silver*, modelar a *gold* (medallion architecture).
- **Orquestación**: armar DAGs en Airflow / Dagster / Prefect para refrescar el modelo dimensional incremental por `order_purchase_timestamp`.
- **Calidad de datos**: validaciones con Great Expectations / dbt tests (unicidad de `order_id`, no nulos en FKs, rangos de `review_score`).
- **Streaming simulado**: replay de `orders` por timestamp para alimentar Kafka y procesar con Flink/Spark Structured Streaming.
- **Data warehousing**: cargar a Snowflake / BigQuery / Redshift y construir vistas materializadas.
- **Geoanálisis**: joins con `geolocation` para computar distancia seller↔customer y su correlación con freight value y delivery time.

## Cómo se obtuvo este dataset

```bash
kaggle datasets download -d olistbr/brazilian-ecommerce --unzip
```

CSVs colocados sin modificación en [`raw/`](./raw/).
