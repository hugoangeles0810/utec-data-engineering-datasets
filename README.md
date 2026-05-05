# UTEC — Data Engineering Datasets

Datasets utilizados en el curso de **Data Engineering** de **UTEC**. Cada dataset vive en su propio subdirectorio con su README, los archivos crudos sin modificar y, cuando aplique, scripts de ingesta o transformación.

## Datasets disponibles

| Dataset | Subdirectorio | Tamaño | Licencia | Descripción |
|---|---|---|---|---|
| Olist Brazilian E-Commerce | [`datasets/olist-brazilian-ecommerce/`](./datasets/olist-brazilian-ecommerce/) | ~125 MB (9 CSV) | CC BY-NC-SA 4.0 | ~100k pedidos de marketplaces brasileños (2016–2018) — orders, customers, products, payments, reviews, sellers, geolocation. Ideal para modelado dimensional / star schema. |

## Estructura del repositorio

```
datasets/
  <nombre-del-dataset>/
    raw/         # archivos originales sin modificar
    README.md    # descripción, schema, fuente, licencia, ejemplos
```

## Convenciones

- Los archivos en `raw/` se mantienen **tal cual fueron descargados** (no se renombran ni se editan).
- Cada dataset incluye un `README.md` con: fuente, licencia, descripción de archivos, modelo relacional y ejemplos de uso (Python/SQL).
- Datasets que excedan el límite de 100 MB de GitHub deben usar Git LFS o, si la licencia lo permite, alojarse externamente con un script de descarga.

## Licencias

Cada dataset conserva la licencia de su fuente original — ver el README de cada uno antes de redistribuir o usar comercialmente.
