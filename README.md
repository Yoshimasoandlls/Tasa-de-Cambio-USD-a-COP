# Pipeline ETL Automatizado: Tasa de Cambio USD a COP

Proyecto de portafolio de Ingeniería de Sistemas que implementa un flujo **ETL (Extract, Transform, Load)** automatizado de extremo a extremo: extrae la tasa de cambio del dólar estadounidense a peso colombiano desde una API pública, la almacena en una base de datos relacional y la visualiza en un tablero interactivo.

## Tecnologías utilizadas
* **n8n** (en Docker Desktop) – Orquestación y automatización del flujo ETL.
* **PostgreSQL** (en Docker Desktop) – Almacenamiento persistente de los registros históricos.
* **pgAdmin** – Administración y consulta de la base de datos.
* **Power BI Desktop** – Visualización de datos y diseño del dashboard.
* **API fuente:** `https://open.er-api.com/v6/latest/USD`

## Arquitectura del flujo
1. **Extract (Extracción):** Un nodo HTTP Request en n8n consulta periódicamente la API de tasas de cambio y obtiene el valor actual de `COP`.
2. **Transform (Transformación):** Se mapean los campos necesarios (`moneda` y `valor`), dejando que PostgreSQL genere automáticamente el identificador (`id`) y la marca de tiempo (`fecha_registro`).
3. **Load (Carga):** Los datos se insertan en la tabla `public.registro_tasas` de PostgreSQL.
4. **Visualización:** Power BI Desktop se conecta directamente a `localhost:5432` para actualizar el monitoreo.

## Estructura de la base de datos
Tabla: `public.registro_tasas`
* `id`: Identificador único autoincremental.
* `moneda`: Código de la moneda (`cop`).
* `valor`: Tasa de cambio USD a COP.
* `fecha_registro`: Fecha y hora exacta de la inserción.

## Dashboard en Power BI
El reporte (`Dashboard_Tasas_USD_COP.pbix`) incluye:
* **Gráfico de líneas:** Evolución histórica de la tasa USD/COP.
* **Tarjetas KPI:** Valor actual/último, valor máximo registrado y total de registros almacenados.
* **Tabla de historial:** Registro detallado extraído desde PostgreSQL.

## Capturas de pantalla
### 1. Flujo ETL en n8n
![Flujo n8n](C:\Users\michi\OneDrive\Imágenes\Screenshots\Captura de pantalla 2026-12-27 130835.png)

### 2. Registros en PostgreSQL (pgAdmin)
![Tabla PostgreSQL](C:\Users\michi\OneDrive\Imágenes\Screenshots\Captura de pantalla 2026-12-27 130851.png)

### 3. Dashboard en Power BI
![Dashboard Power BI](img/powerbi_dashboard.png)
