# 🗂️ Diccionario de Datos

Modelo de datos en esquema **copo de nieve (snowflake schema)**, compuesto por 3 tablas de hechos y 6 tablas de dimensiones. La clave primaria de cada tabla se indica como **PK**.

> Ver representación gráfica completa en [`data_model.png`](./data_model.png).

---

## Tablas de hechos (Fact Tables)

### `Fact_Opportunity`
Tabla central que registra los eventos y métricas de las oportunidades de venta. Granularidad: **una fila por oportunidad**.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único de la oportunidad. |
| `OwnerId` | int | Referencia al vendedor responsable de la oportunidad (`Dim_User`). |
| `CloseDate` | date | Fecha de cierre (real o estimada) de la oportunidad. |
| `AccountID` | int | Referencia a la cuenta/cliente asociado (`Dim_Account`). |
| `Amount` | int | Monto total de la oportunidad. |
| `IsWon` | int | Indicador booleano (0/1) de si la oportunidad fue ganada. |
| `IsClosed` | int | Indicador booleano (0/1) de si la oportunidad está cerrada. |

### `Fact_OpportunityLineItem`
Detalle de los productos/servicios asociados a cada oportunidad. Granularidad: **una fila por línea de producto dentro de una oportunidad**.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único de la línea de detalle. |
| `OpportunityId` | int | Referencia a la oportunidad (`Fact_Opportunity`). |
| `Quantity` | int | Cantidad vendida del producto/servicio. |
| `TotalPrice` | int | Precio total de la línea (cantidad × precio unitario). |
| `UnitPrice` | int | Precio unitario del producto/servicio. |
| `PriceBookEntryId` | int | Referencia al producto/servicio (`Dim_Product`). |

### `Fact_Target`
Contiene la planificación de objetivos de venta por producto y período. Granularidad: **una fila por producto y mes**.

| Campo | Tipo | Descripción |
|---|---|---|
| `ProductCode` **(PK)** | int | Referencia al producto (`Dim_Product`). |
| `MonthNumber` | int | Número de mes (1-12) del objetivo. |
| `TargetQuantity` | int | Cantidad de ventas objetivo planificada. |
| `Year` | int | Año del objetivo. |
| `YearMonth` | varchar | Período año-mes concatenado. |
| `YearMonthDay` | varchar | Fecha completa del período en formato texto. |

---

## Tablas de dimensiones (Dim Tables)

### `Dim_Calendar`
Base de tiempo utilizada para segmentar ventas y objetivos.

| Campo | Tipo | Descripción |
|---|---|---|
| `date` **(PK)** | date | Fecha calendario (grano diario). |
| `Month` | int | Número de mes. |
| `MonthNumber` | varchar | Nombre/abreviatura del mes. |
| `Quarter` | varchar | Trimestre correspondiente a la fecha. |
| `Weekday` | varchar | Día de la semana. |
| `Year` | int | Año. |
| `YearMonth` | varchar | Período año-mes concatenado. |

### `Dim_Account`
Contiene los atributos de la cuenta/cliente.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único de la cuenta. |
| `BillingCity` | varchar | Ciudad de facturación. |
| `BillingCountry` | varchar | País de facturación (relaciona con `Dim_Continente`). |
| `Name` | varchar | Nombre de la cuenta/cliente. |
| `Phone` | int | Teléfono de contacto. |
| `CreatedById` | int | Usuario que creó el registro de la cuenta. |

### `Dim_Contact`
Provee los atributos de los contactos asociados a cada cuenta.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único del contacto. |
| `IsDeleted` | int | Indicador booleano (0/1) de baja lógica del contacto. |
| `AccountId` | bigint | Referencia a la cuenta asociada (`Dim_Account`). |
| `FirstName` | bigint | Nombre del contacto. |
| `LastName` | bigint | Apellido del contacto. |

### `Dim_Continente`
Permite segmentar las ventas por región geográfica (dimensión "copo de nieve" desde `Dim_Account`).

| Campo | Tipo | Descripción |
|---|---|---|
| `Billing Country` **(PK)** | varchar | País de facturación (relaciona con `Dim_Account`). |
| `Continente` | varchar | Continente al que pertenece el país. |

### `Dim_Product`
Provee los atributos de los productos y servicios comercializados.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único del producto/servicio. |
| `Categoria` | varchar | Categoría (producto o servicio). |
| `Name` | varchar | Nombre del producto/servicio. |
| `ProductCode` | int | Código de producto (relaciona con `Fact_Target`). |
| `UnitPrice` | int | Precio unitario de referencia. |

### `Dim_User`
Provee los atributos del vendedor (usuario de Salesforce).

| Campo | Tipo | Descripción |
|---|---|---|
| `id` **(PK)** | int | Identificador único del vendedor. |
| `Username` | varchar | Nombre de usuario en el sistema. |
| `FirstName` | varchar | Nombre del vendedor. |
| `Lastname` | varchar | Apellido del vendedor. |
| `Country` | varchar | País asignado al vendedor. |
| `Phone` | int | Teléfono de contacto. |
| `IsActive` | int | Indicador booleano (0/1) de vendedor activo. |

---

## Otras estructuras del modelo

### Tabla Afinidad
Tabla desnormalizada, construida a partir de `Fact_OpportunityLineItem`, utilizada para calcular la frecuencia de ventas conjuntas entre pares de productos (Cross-Selling / Market Basket Analysis). Alimenta la matriz de calor del Sprint 2.

### Custom Measures
Conjunto de medidas calculadas en **DAX** que no forman parte de una tabla física, entre ellas: monto total de ventas, tasa de conversión, ticket promedio, clasificación ABC/Pareto, porcentaje de cumplimiento de objetivos y proyección de ventas.

---

## Relaciones del modelo

| Tabla origen | Tabla destino | Campo de relación |
|---|---|---|
| `Fact_Opportunity` | `Dim_Calendar` | `CloseDate` → `date` |
| `Fact_Opportunity` | `Dim_Account` | `AccountID` → `id` |
| `Fact_Opportunity` | `Dim_Contact` | `AccountID` → `AccountId` |
| `Fact_Opportunity` | `Dim_User` | `OwnerId` → `id` |
| `Fact_OpportunityLineItem` | `Fact_Opportunity` | `OpportunityId` → `id` |
| `Fact_OpportunityLineItem` | `Dim_Product` | `PriceBookEntryId` → `id` |
| `Fact_Target` | `Dim_Product` | `ProductCode` → `ProductCode` |
| `Fact_Target` | `Dim_Calendar` | `YearMonth` → `YearMonth` |
| `Dim_Account` | `Dim_Continente` | `BillingCountry` → `Billing Country` |
