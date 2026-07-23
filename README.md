# 📊 Business Intelligence & Sales Analytics

Inteligencia de datos con Salesforce y Power BI: transformando información operativa de ventas en conocimiento accionable para la toma de decisiones estratégicas.

*Trabajo realizado para el **Taller de Resolución de Problemas II** — Licenciatura en Ciencia de Datos, Universidad Austral.*

---

## 📌 Descripción

Un Gerente de Ventas necesita ir **"del dato al conocimiento"**: cuenta con información dispersa en su CRM (Salesforce) pero carece de una herramienta que le permita interpretarla de forma clara, dinámica y estratégica.

Este proyecto desarrolla una **solución integral de Business Intelligence** que centraliza, transforma y modela los datos del módulo de ventas de Salesforce para generar tableros interactivos en Power BI. El objetivo es que el área comercial pueda pasar de mirar datos crudos a comprender el rendimiento del negocio, identificar oportunidades y sustentar decisiones en evidencia.

## 🎯 Objetivos

- **General:** diseñar e implementar una solución de Business Intelligence que transforme los datos comerciales de Salesforce en información estratégica para la gestión de ventas.
- Brindar una **visión 360°** del negocio, combinando el triple valor del BI: análisis **descriptivo**, **diagnóstico** y **predictivo**.
- Explorar oportunidades comerciales y evaluar la performance por país, producto, región y vendedor.
- Maximizar la rentabilidad mediante la identificación de patrones, tendencias y desvíos en los indicadores clave.
- Impulsar y apoyar una cultura de decisiones **data-driven** dentro del equipo comercial.

## 🔄 Del dato al conocimiento

```
Salesforce → Integración → Transformación → Modelo → Power BI → Análisis → Decisiones
```

El flujo comienza con la extracción de información desde el **módulo de ventas del CRM Salesforce**, centralizada posteriormente en **SharePoint** mediante archivos Excel y conexiones en la nube. A partir de allí se ejecutan los procesos **ETL** (Extracción, Transformación y Carga) en **Power Query**, y el **modelado de datos** necesario para construir KPIs y reportes. Finalmente, los tableros interactivos se publican en el **servicio web de Power BI**, garantizando a los usuarios finales el acceso a información actualizada para la toma de decisiones.

## 🏗️ Arquitectura de la solución

| Componente | Función |
|---|---|
| **Salesforce (CRM – módulo de ventas)** | Fuente de datos: oportunidades, cuentas, contactos, productos y objetivos comerciales. |
| **SharePoint / Excel** | Centralización intermedia de los datos exportados desde Salesforce. |
| **Power Query** | Procesos de ETL: extracción, transformación y carga hacia el modelo. |
| **Modelo relacional (Power BI)** | Esquema en copo de nieve con tablas de hechos y dimensiones. |
| **DAX** | Medidas calculadas: KPIs, tasas de conversión, clasificación ABC, proyecciones. |
| **Visualizaciones / Power BI Service** | Tableros interactivos publicados en la web, con filtros y formato condicional. |

📄 Documentación técnica ampliada: [`documentation/architecture.md`](./documentation/architecture.md)

## 🗂️ Modelo de datos

El modelo sigue un **esquema en copo de nieve (snowflake schema)**, compuesto por 3 tablas de hechos y 6 de dimensiones:

- **Tablas de hechos:** `Fact_Opportunity` (oportunidades de venta), `Fact_OpportunityLineItem` (detalle de productos por oportunidad) y `Fact_Target` (objetivos de venta planificados).
- **Tablas de dimensión:** `Dim_User` (vendedores), `Dim_Account` (cuentas/clientes), `Dim_Contact` (contactos), `Dim_Calendar` (tiempo), `Dim_Product` (productos/servicios) y `Dim_Continente` (geografía, snowflake desde `Dim_Account`).
- **Granularidad:** una fila por oportunidad (`Fact_Opportunity`), por línea de producto dentro de una oportunidad (`Fact_OpportunityLineItem`) y por producto/mes (`Fact_Target`).
- **Claves principales:** `id` en la mayoría de las tablas; `ProductCode` en `Fact_Target`/`Dim_Product`; `BillingCountry` como clave de unión entre `Dim_Account` y `Dim_Continente`.

Diccionario de datos completo: [`documentation/data_dictionary.md`](./documentation/data_dictionary.md)

![Modelo de datos](./documentation/data_model.png)

## 📊 Metodología

El desarrollo se gestionó bajo **metodología ágil (Scrum)**, dividido en 3 Sprints, con requerimientos relevados en minutas de reunión con el usuario final (Gerente de Ventas) y documentados en **Trello** mediante historias de usuario con criterios de aceptación.

### Sprint 1 — Análisis descriptivo
Construyó la base descriptiva del sistema, respondiendo **qué está pasando**:
- **Oportunidades por país:** monto total, oportunidades ganadas/perdidas y drill-down país → año → mes.
- **Ventas por producto/servicio:** ranking de productos y servicios más vendidos, con formato condicional por percentiles y filtro por trimestre.
- **Ventas por región:** vista geográfica (mapa de burbujas) con ventas por continente y país, ticket promedio y tasa de conversión.
- **Tasa de conversión por vendedor:** comparativa individual de ingresos generados y oportunidades ganadas/perdidas por integrante del equipo.
- **Oportunidades ganadas vs. perdidas:** evolución mensual del cierre de oportunidades en los últimos 6 meses.

### Sprint 2 — Análisis avanzado (diagnóstico)
Incorporó una capa analítica para entender **qué productos impulsan los resultados y cómo se relacionan entre sí**:
- **Análisis ABC / Pareto:** clasificación de productos según su contribución al total de ventas (regla 80/20), con categorías A (verde), B (amarillo) y C (rojo).
- **Afinidad entre productos (Market Basket Analysis):** matriz de calor que identifica qué productos se venden conjuntamente con mayor frecuencia, habilitando estrategias de cross-selling.

### Sprint 3 — Control y proyección (predictivo)
Llevó la solución a un nivel de gestión y planificación estratégica:
- **Cumplimiento de objetivos:** comparación de ventas reales vs. objetivo por producto y mes, con indicadores visuales de sobrecumplimiento o bajo rendimiento.
- **Proyección de ventas:** estimación de la cantidad de ventas del último mes del año en base a los 11 meses previos, permitiendo anticipar el cierre del período fiscal.

## 📈 Principales KPIs

| KPI | Descripción |
|---|---|
| **Monto total de ventas** | Suma del monto de todas las oportunidades (USD 831.324.110 en el período analizado). |
| **Tasa de conversión** | Relación entre oportunidades ganadas y el total de oportunidades cerradas (55,98 % global). |
| **Ticket promedio** | Monto promedio por oportunidad cerrada (USD 1.169.232). |
| **Oportunidades ganadas / perdidas** | Cantidad y monto de oportunidades cerradas como ganadas (600 / USD 782.555.430) y perdidas (111 / USD 48.768.680). |
| **Cumplimiento de objetivos (%)** | Relación entre ventas realizadas y ventas esperadas por producto y período. |
| **% de ventas por categoría ABC** | Participación de cada producto en el total de ingresos según su clasificación Pareto. |

## 💡 Principales insights
- Los mercados de EE. UU. y Canadá concentran los mayores montos de venta, mientras que la capacidad de drill-down geográfico permite identificar oportunidades de crecimiento en otras regiones.
- El producto "Pro laptop" es el de mayores ingresos, pero "Cables" es el más vendido en volumen — evidenciando la diferencia entre rentabilidad y rotación.
- La tasa de conversión varía significativamente entre vendedores, lo que permite identificar necesidades de capacitación y reconocer a los mejores conversores (ej. Evelyn Williamson, 78,26 %).
- El análisis de afinidad entre productos revela combinaciones de venta no evidentes a simple vista, útiles para diseñar combos y promociones.
- El seguimiento del cumplimiento de objetivos por producto y mes habilita un control de gestión proactivo, en lugar de reactivo.
- La proyección de ventas convierte al sistema de BI en una herramienta prospectiva, capaz de anticipar resultados y no solo describir el pasado.

## 🛠️ Tecnologías

- Power BI (modelado, DAX y visualización)
- Power Query (ETL)
- Salesforce (CRM — fuente de datos)
- Excel / SharePoint (centralización de datos)
- Trello (gestión de requerimientos — metodología Scrum)

## 📁 Estructura del proyecto

```
business-intelligence-sales-analytics/
├── assets/
├── data/
├── documentation/
│   ├── architecture.md
│   ├── data_dictionary.md
│   └── data_model.png
├── powerbi/
│   └── business_intelligence_sales_analytics.pbix
├── presentation/
│   └── business_intelligence_presentation.pdf
├── reports/
│   └── business_intelligence_report.pdf
├── .gitignore
├── index.html
└── README.md
```

## 📑 Documentación

- 🔬 Documentación técnica: [`documentation/architecture.md`](./documentation/architecture.md) · [`documentation/data_dictionary.md`](./documentation/data_dictionary.md)
- 📄 Informe completo: [`reports/business_intelligence_report.pdf`](./reports/business_intelligence_report.pdf)
- 🎞️ Presentación: [`presentation/business_intelligence_presentation.pdf`](./presentation/business_intelligence_presentation.pdf)
- 💻 Archivo Power BI: [`business_intelligence_sales_analytics.pbix`](./powerbi/business_intelligence_sales_analytics.pbix)

## 🚀 Visualizar el proyecto

🔗 **[Explorar el proyecto en GitHub Pages](https://MatiFasolato.github.io/business-intelligence-sales-analytics/)**

## 👤 Autores

- **Fasolato, Matías** — [@MatiFasolato](https://github.com/MatiFasolato)
- **Borrás, Justo** — [@JustoBorrás](https://github.com/justoborras2006)
- **Tejerina, Wenceslao** — [@WenceslaoTejerina](https://github.com/wenceslao015)
- **Torregiani, Bautista** — [@BautistaTorregiani](https://github.com/BautistaTorregiani)

*Docentes: Mg. Marcelo Vaquero, Esp. Malena Conde*
