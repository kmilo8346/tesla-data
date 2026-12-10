# Reino Unido (SMMT)

## `smmt` (marcas — `registrations_by_brand.csv`)

- **Cambio de formato `.xls` a `.xlsx` (desde 2025-12):** a partir de diciembre 2025 (`Cars_12_2025.xlsx`), SMMT publica el Excel de marcas dentro del ZIP mensual en formato `.xlsx` en vez de `.xls`. En `_/smmt/` se guardan con extensión `.xls` (`YYYY_M.xls`) para mantener `fileext: 'xls'` sin tocar los 27 archivos existentes (`2023_1.xls` a `2025_3.xls`); SheetJS detecta el formato por los bytes del archivo.
- **Fila de total:** en los archivos hasta `2025-10` se llama `Total`, en `2025-11`..`2026-01` se llama `Total Market` y desde `2026-02` se llama `Grand Total`.
- **Normalización de marcas:** en `2025-11` SMMT publicó el typo `Porshce` (se normaliza a `PORSCHE`) y desde `2025-12` cambió `Mercedes-Benz` a `Mercedes` (se normaliza a `MERCEDES-BENZ`) para mantener continuas las series históricas.
- **Re-descarga de meses existentes:** al volver a descargar `2023-01`..`2025-03`, 24 archivos coinciden byte a byte y 3 (`2024-01`, `2024-09`, `2024-11`) tienen el mismo tamaño y exactamente las mismas celdas con diferencias menores en metadatos binarios; los archivos originales no se tocaron.

## `smmt_model` (top 10 modelos — `top_10_registrations_by_model.csv` y `top_10_ytd_registrations_by_model.csv`)

- **Sin historial en la web (hueco `2025-04`..`2026-10`):** la página `https://www.smmt.co.uk/vehicle-data/car-registrations/` solo publica las tablas del último mes vigente, sin archivo ni selector histórico. En los ZIP mensuales de SMMT el top 10 de modelos solo se incluye como imagen PNG (no en tabla). Por eso los CSV quedan con el hueco `2025-04`..`2026-10` y retoman en `2026-11`.
