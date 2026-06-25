# Superstore SQL Analysis 📊
Proyecto de análisis de datos realizado con PostgreSQL utilizando el dataset Superstore.

El objetivo fue responder preguntas de negocio relacionadas con ventas, rentabilidad, clientes y tendencias temporales mediante consultas SQL. Durante el proyecto también se realizó un proceso de limpieza y transformación de datos para normalizar formatos de fecha inconsistentes antes de realizar análisis temporales.

---
## 📂 Estructura del Proyecto
* `queries.sql`: Consultas SQL organizadas.
* `results/`: CSVs con los resultados.
* `README.md`: Documentación del proyecto.

## 🚀 Tecnologías Utilizadas
* PostgreSQL
* pgAdmin
* SQL

## 💡 Insights y Conclusiones Principales

### 📈 Rendimiento por Región

El análisis mostró diferencias significativas en las ventas entre regiones, permitiendo identificar las zonas geográficas con mayor contribución a los ingresos de la empresa.

![Ventas region](assets/Ventas_region/image.png)

### 🏆 Productos con Mayor Facturación

Se identificaron los productos con mayores ventas acumuladas, proporcionando información útil para estrategias comerciales, inventario y promociones.

![Ventas productos](assets/Ventas_productos/image.png)

### 💰 Rentabilidad por Categoría

Las categorías presentan distintos niveles de rentabilidad. Este análisis permitió detectar qué líneas de negocio generan mayores beneficios para la empresa.

![Categorias mas rentables](assets/Categorias_rentables/image.png)

### 👥 Clientes con Mayor Valor Comercial

Se identificaron los clientes que generan mayores ingresos, permitiendo reconocer segmentos estratégicos y oportunidades de fidelización.

![Clientes rentables](assets/Clientes_rentables/image.png)

### 🎟️ Ticket Promedio por Región

El ticket promedio permitió comparar el comportamiento de compra entre regiones y analizar diferencias en el valor medio de las transacciones.

![Ticket promedio region](assets/Ticket_promedio/image.png)

### 📅 Evolución Mensual de las Ventas

Durante el análisis se detectó que la columna de fechas contenía formatos inconsistentes (`MM/DD/YYYY` y `DD-MM-YYYY`).

Para solucionar este problema se creó una nueva columna de tipo `DATE` llamada `order_date_clean`, donde se normalizaron los registros mediante funciones de transformación y conversión de fechas.

Una vez estandarizados los datos, fue posible agrupar las ventas por año y mes para analizar tendencias temporales, identificar períodos de crecimiento y observar la evolución del negocio a lo largo del tiempo.

![Evolucion mensual](assets/Evolucion_mensual/image.png)

### 🧹 Limpieza y Preparación de Datos

Antes del análisis se realizó una etapa de preparación de datos que incluyó:

* Creación de una columna de fecha normalizada.
* Conversión de formatos de fecha inconsistentes.
* Validación de registros importados.
* Verificación de integridad de los datos cargados en PostgreSQL.

---
## 🛠️ Consultas Realizadas

### Exploración General

* Cantidad total de registros.
* Ventas totales del negocio.

### Análisis de Ventas

* Ventas por producto.
* Top 10 productos más vendidos.
* Ventas por región.
* Evolución mensual de ventas.

### Análisis de Rentabilidad

* Categorías con mayor beneficio acumulado.
* Clientes con mayor generación de ingresos.

### Análisis Operativo

* Cantidad de pedidos por región.
* Ticket promedio por región.

### Transformación de Datos

* Creación de una nueva columna para fechas normalizadas.
* Conversión y estandarización de formatos de fecha.
* Agrupación temporal por año y mes.

### Dashboard en Excel

![Dashboard en Excel](assets/Dashboard/dashboard_excel.png)

## 🛠️ Cómo Ejecutar las Consultas

1. Clonar el repositorio:

1. Clonar el repositorio:

```bash
git clone https://github.com/tu-usuario/superstore-sql-analysis.git
```

2. Crear una base de datos en PostgreSQL.

3. Importar el dataset Superstore.

4. Ejecutar el script `queries.sql`.

5. Revisar los resultados obtenidos en PostgreSQL o pgAdmin.

---