# 🏗️ Arquitectura de la Solución

## Visión general

La solución fue diseñada como un sistema integral de Business Intelligence orientado a transformar la información operativa del área comercial (registrada en Salesforce) en conocimiento accionable para un Gerente de Ventas. **Power BI** funciona como herramienta central para la integración, el modelado y la visualización de los datos.

## Flujo de datos: del dato al conocimiento

```
Salesforce (CRM)  →  SharePoint  →  Power Query (ETL)  →  Power BI (Modelo + DAX)  →  Power BI Service (Dashboards web)  →  Decisiones
```

1. **Salesforce – CRM (módulo de ventas):** fuente primaria de datos. Contiene las oportunidades de venta, cuentas, contactos, productos, usuarios (vendedores) y objetivos comerciales.
2. **SharePoint:** los datos extraídos de Salesforce se centralizan mediante archivos Excel y conexiones en la nube, actuando como capa intermedia de almacenamiento accesible para el equipo.
3. **Power Query:** ejecuta los procesos de **ETL** (Extracción, Transformación y Carga), limpiando y adaptando los datos crudos antes de cargarlos al modelo.
4. **Power BI – Modelado:** se construye un modelo de datos relacional (esquema en copo de nieve) con tablas de hechos y dimensiones, sobre el cual se definen medidas calculadas en **DAX** (KPIs, tasas de conversión, proyecciones, clasificaciones ABC, etc.).
5. **Power BI Service:** los tableros interactivos se publican en el servicio web de Power BI, garantizando a los usuarios finales (equipo comercial) acceso a información actualizada y relevante desde cualquier dispositivo.
6. **Decisiones:** el Gerente de Ventas utiliza los dashboards para identificar mercados de mayor rendimiento, priorizar productos, evaluar vendedores, detectar oportunidades de venta cruzada y anticipar el cierre de objetivos.

## Componentes de la arquitectura

| Componente | Rol en la arquitectura |
|---|---|
| **Salesforce (CRM – módulo de ventas)** | Fuente de datos transaccional: oportunidades, cuentas, contactos, productos y objetivos de venta. |
| **SharePoint** | Repositorio intermedio en la nube que centraliza los archivos Excel exportados/conectados desde Salesforce. |
| **Power Query** | Motor de ETL: limpieza, transformación y carga de los datos hacia el modelo de Power BI. |
| **Modelo relacional (Power BI)** | Esquema en copo de nieve compuesto por tablas de hechos (`Fact_*`) y de dimensiones (`Dim_*`), con relaciones 1:N entre ellas. |
| **DAX** | Lenguaje utilizado para construir medidas y columnas calculadas: KPIs, tasas de conversión, clasificación ABC/Pareto, proyecciones de ventas, etc. |
| **Visualizaciones / Power BI Service** | Tableros interactivos publicados en la web, con filtros, segmentaciones y formato condicional, accesibles para el usuario final. |

## Metodología de gestión del proyecto

- **Metodología ágil:** Scrum, con el desarrollo dividido en **3 Sprints**, cada uno con objetivos y entregables específicos.
- **Gestión de requerimientos:** Trello, donde cada requerimiento se documentó como una historia de usuario con criterios de aceptación verificables.
- **Ciclo de trabajo:** cada requerimiento surgió de una reunión (minuta) entre el equipo de desarrollo y el usuario final (Gerente de Ventas), seguida de la implementación del tablero correspondiente y su validación contra los criterios de aceptación.

## Alcance por Sprint

| Sprint | Enfoque | Tipo de análisis |
|---|---|---|
| **Sprint 1** | Reportes fundamentales del negocio (oportunidades por país, ventas por producto/servicio, ventas por región, tasa de conversión por vendedor, ganadas vs. perdidas) | Descriptivo |
| **Sprint 2** | Priorización y relación entre productos (clasificación ABC/Pareto, afinidad entre productos / market basket analysis) | Diagnóstico |
| **Sprint 3** | Control y proyección (cumplimiento de objetivos, proyección de ventas) | Predictivo |

## Modelo de datos

El modelo de datos implementado sigue un **esquema en copo de nieve (snowflake schema)**. El detalle completo de tablas y campos se encuentra en [`data_dictionary.md`](./data_dictionary.md) y su representación gráfica en [`data_model.png`](./data_model.png).
