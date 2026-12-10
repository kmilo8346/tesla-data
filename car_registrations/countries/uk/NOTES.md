# Reino Unido (SMMT)

## `smmt` (marcas — `registrations_by_brand.csv`)

- **Cambio de formato `.xls` a `.xlsx` (desde 2025-12):** a partir de diciembre 2025 (`Cars_12_2025.xlsx`), SMMT publica el Excel de marcas dentro del ZIP mensual en formato `.xlsx` en vez de `.xls`. En `_/smmt/` se guardan con extensión `.xls` (`YYYY_M.xls`) para mantener `fileext: 'xls'` sin tocar los 27 archivos existentes (`2023_1.xls` a `2025_3.xls`); SheetJS detecta el formato por los bytes del archivo.
- **Fila de total:** en los archivos hasta `2025-10` se llama `Total`, en `2025-11`..`2026-01` se llama `Total Market` y desde `2026-02` se llama `Grand Total`.
- **Normalización de marcas:** en `2025-11` SMMT publicó el typo `Porshce` (se normaliza a `PORSCHE`) y desde `2025-12` cambió `Mercedes-Benz` a `Mercedes` (se normaliza a `MERCEDES-BENZ`) para mantener continuas las series históricas.
- **Re-descarga de meses existentes:** al volver a descargar `2023-01`..`2025-03`, 24 archivos coinciden byte a byte y 3 (`2024-01`, `2024-09`, `2024-11`) tienen el mismo tamaño y exactamente las mismas celdas con diferencias menores en metadatos binarios; los archivos originales no se tocaron.

## `smmt_model` (top 10 modelos — `top_10_registrations_by_model.csv` y `top_10_ytd_registrations_by_model.csv`)

- **Cambio de fuente a notas mensuales (`/post_category/registrations/`):** la página `vehicle-data/car-registrations/` solo muestra el último mes vigente sin historial. Desde diciembre 2024 las notas mensuales de `Car registrations` en `/post_category/registrations/` incluyen las mismas dos tablas HTML (top 10 mensual y top 10 YTD), lo que permitió recuperar todos los meses faltantes (`2025-04`..`2026-11`) sin huecos.
- **Formato de 4 columnas en `2025-11` y `2025-12`:** en esos dos meses la tabla HTML separa marca y modelo en dos columnas (en algunos casos repitiendo la marca, p. ej. `MG` | `MG HS`, `MINI` | `MINI COOPER`); el extractor los une evitando duplicar el prefijo de marca.
- **Meses anteriores (`2023-01`..`2025-03`):** se mantienen intactos tal como estaban guardados en `tesla-data`.
