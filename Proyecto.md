# Escuela Politécnica Nacional – Facultad de Ingeniería de Sistemas 

**Proyecto de Business Intelligence: Análisis de Ventas en Restaurante-Hostal El Leñador**
**Asignatura:** Business Intelligence  
**Integrantes:** Jonathan Cuasapaz, Ruben Cuenca, Jeremy Jimenez, Alvaro Montalvan. 

---


## 1. Descripción del Negocio, Problema, Fuentes de Datos y Preguntas de Negocio

### 1.1 Descripción del Negocio
El proyecto se desarrolla en torno a un negocio real del sector gastronómico y hotelero: **Restaurante-Hostal El Leñador**. El establecimiento ofrece servicios de alimentación y hospedaje, operando desde su matriz principal (`SUCURSAL VENTAS MATRIZ`).

### 1.2 Problema o Necesidad de Información
Actualmente, el sistema de punto de venta (POS) del establecimiento genera reportes transaccionales en formato de hoja de cálculo diseñados únicamente para visualización e impresión humana, mas no para el análisis de datos. Esto genera los siguientes inconvenientes:
* **Falta de estructura tabular:** Los productos vendidos aparecen como encabezados agrupadores encima de cada bloque de transacciones, acompañados de filas intermedias de subtotales ("Total venta", "Total impuestos", "Stock actual").
* **Toma de decisiones reactiva:** La administración no puede identificar de forma ágil qué platos generan mayor rentabilidad, cuáles son las horas o días pico de demanda, ni cómo evolucionan las ventas por categoría de producto a lo largo del tiempo.

### 1.3 Fuentes de Datos
* **Fuente principal:** Archivo en formato Microsoft Excel (`REPORTE_VENTAS_PRODUCTOS.xlsx`) exportado directamente del sistema transaccional del restaurante-hostal.
* **Características de los datos crudos:** El reporte contiene metadatos en las primeras 11 filas (razón social, rango de fechas del reporte, descripción), seguidos de bloques dinámicos por cada producto vendido con 16 columnas mapeadas (incluyendo celdas combinadas, número de transacción, fecha y hora exacta, cliente, sucursal, número de recibo, estado de la transacción, cantidad, precio unitario, descuento, impuestos y total).
* **Datos normalizados (entrada del ETL de carga):** Tras la transformación de limpieza se obtuvieron dos archivos planos, `Reporte2025.xls` (1.858 líneas) y `Reporte2026.xls` (147 líneas), con 12 columnas: `Plato_Vendido, N_Transaccion, Fecha, Cliente, Sucursal, Cod_Recibo, Estado, Cantidad, P.Unitario, Descuento, Impuesto, Total`.
* **Fuente auxiliar:** `etl/mapeo_categorias.csv`, tabla de 127 filas que asigna a cada producto una *categoría* (Comida, Bebida, Hospedaje, Otros servicios) y una *subcategoría* (p. ej. Platos fuertes, Combos ejecutivos, Jugos y refrescos). El POS no entrega esta clasificación, por lo que se construyó manualmente.
* **Volumen y cobertura:** 2.005 líneas de venta, 555 recibos, 127 productos y **27 días distintos de venta** entre el 01/01/2025 y el 17/02/2026 (el reporte no contiene todos los días del período; ver limitaciones en la sección 5).

### 1.4 Preguntas de Negocio
Para guiar el análisis dimensional y apoyar la toma de decisiones gerenciales, se plantean las siguientes preguntas de negocio:
1. **Análisis de Productos (Top Ventas):** ¿Cuáles son los platos y bebidas que generan el mayor volumen de ingresos y cuáles tienen la mayor rotación?
2. **Análisis Temporal (Estacionalidad y Horarios):** ¿Cuáles son los días de la semana y las franjas horarias con mayor afluencia de ventas en el restaurante?
3. **Comportamiento de Clientes y Facturación:** ¿Qué proporción de las ventas corresponde a "Consumidor Final" frente a clientes con datos registrados, y cuál es el ticket promedio por transacción?

---

## 2. Justificación del Modelo Dimensional y su Granularidad

### 2.1 Esquema Seleccionado: Modelo Estrella (Star Schema)
Para la implementación del Data Mart de Ventas se ha seleccionado un **Esquema en Estrella**. Esta arquitectura es idónea para el volumen de datos transaccionales del restaurante-hostal porque:
* Minimiza la cantidad de uniones (`JOIN`) necesarias al momento de ejecutar consultas analíticas y alimentar los tableros en Power BI.
* Facilita la comprensión del modelo por parte de los usuarios de negocio.
* Optimiza el rendimiento de las operaciones OLAP (*Slice, Dice, Drill-Down, Roll-Up*).
* Las dimensiones son pequeñas y no tienen jerarquías que justifiquen normalizarlas (*snowflake*): la jerarquía categoría → subcategoría → plato vive dentro de `dim_producto` y año → trimestre → mes → día dentro de `dim_tiempo`.

### 2.2 Definición de Granularidad
La granularidad de la tabla de hechos se define al nivel más atómico posible permitido por la fuente de datos: **una línea de detalle por producto vendido dentro de un comprobante de venta en una fecha y hora específica**. Cada fila de `fact_ventas` corresponde a una fila del reporte normalizado.

Consecuencias de esta decisión:
* `Recibos` se calcula como `COUNT(DISTINCT id_documento)`, no como cuenta de filas.
* El **ticket promedio** es `SUM(total_venta) / COUNT(DISTINCT id_documento)`.

### 2.3 Estructura del Modelo (Tablas de Hechos y Dimensiones)

```mermaid
erDiagram
    dim_tiempo    ||--o{ fact_ventas : id_tiempo
    dim_producto  ||--o{ fact_ventas : id_producto
    dim_cliente   ||--o{ fact_ventas : id_cliente
    dim_sucursal  ||--o{ fact_ventas : id_sucursal
    dim_documento ||--o{ fact_ventas : id_documento

    fact_ventas {
        serial id_venta PK
        int id_tiempo FK
        int id_producto FK
        int id_cliente FK
        int id_sucursal FK
        int id_documento FK
        int n_transaccion
        numeric cantidad
        numeric precio_unitario
        numeric descuento
        numeric impuestos
        numeric total_venta
    }
    dim_tiempo {
        serial id_tiempo PK
        timestamp fecha_hora
        date fecha
        smallint anio
        smallint trimestre
        smallint mes
        varchar nombre_mes
        varchar anio_mes
        smallint dia
        smallint num_dia_semana
        varchar dia_semana
        boolean es_fin_semana
        smallint hora
        varchar franja_horaria
    }
    dim_producto {
        serial id_producto PK
        varchar nombre_plato
        varchar categoria
        varchar subcategoria
    }
    dim_cliente {
        serial id_cliente PK
        varchar nombre_cliente
        varchar tipo_cliente
    }
    dim_sucursal {
        serial id_sucursal PK
        varchar nombre_sucursal
    }
    dim_documento {
        serial id_documento PK
        varchar numero_recibo
        varchar estado_transaccion
        varchar tipo_recibo
        varchar rango_ticket
    }
```

* **Tabla de Hechos: `fact_ventas`**
  * *Claves foráneas (FK):* `id_tiempo`, `id_producto`, `id_cliente`, `id_sucursal`, `id_documento`.
  * *Métricas (hechos):* `cantidad`, `precio_unitario`, `descuento`, `impuestos`, `total_venta` (todas aditivas salvo `precio_unitario`, que es semi-aditiva y se usa promediada).
  * *Dimensión degenerada:* `n_transaccion` (correlativo del producto dentro del reporte).

* **Tablas de Dimensiones:**
  * **`dim_producto`:** catálogo normalizado de platos y bebidas extraídos de los encabezados del reporte, más `categoria` y `subcategoria` (vienen de `mapeo_categorias.csv`). 127 filas.
  * **`dim_tiempo`:** grano *fecha + hora*. Desglosa la marca temporal para estacionalidad: año, trimestre, mes (número y nombre), `anio_mes`, día, día de la semana (número 1 = lunes … 7 = domingo y nombre), `es_fin_semana`, hora y `franja_horaria` (**1. Desayuno** < 11h · **2. Almuerzo** 11–15h · **3. Tarde** 15–19h · **4. Noche** ≥ 19h). 214 filas.
  * **`dim_cliente`:** comprador y su tipo (`Consumidor Final` / `Con Datos`). 2 filas.
  * **`dim_sucursal`:** punto de operación. 1 fila (`SUCURSAL VENTAS MATRIZ`); se mantiene como dimensión para que el modelo escale si se abren más sucursales.
  * **`dim_documento`:** información de control del comprobante: número de recibo, estado y dos atributos derivados útiles para análisis: `tipo_recibo` (*Con hospedaje* / *Solo restaurante*) y `rango_ticket` (monto total del recibo en 4 rangos). 555 filas.

<!-- > **Ajustes respecto del diseño inicial.** (1) `Dim_Tiempo` quedó a grano hora (no al segundo) para que sea una dimensión realmente compacta; (2) se añadieron `subcategoria`, `trimestre`, `es_fin_semana`, `tipo_recibo` y `rango_ticket` para poder responder las preguntas de negocio sin cálculos complejos; (3) los nombres de tablas y columnas se dejaron en minúsculas (`snake_case`) por convención de PostgreSQL. -->

El DDL completo, con claves primarias, claves foráneas e índices, está en [`sql/01_ddl_modelo_estrella.sql`](sql/01_ddl_modelo_estrella.sql). El mismo modelo se ve en Power BI (vista de modelo, relaciones uno a varios con filtro en un solo sentido, desde cada dimensión hacia el hecho):

![Modelo estrella en Power BI](img/modelo_estrella_powerbi.png)

---

## 3. Descripción del Proceso ETL y de la Implementación en PostgreSQL

El ETL se implementó en **Pentaho Data Integration (Spoon/Kitchen 10.2)** y se ejecuta de principio a fin con un único Job.

```mermaid
flowchart LR
    A[(Reporte2025.xls<br/>Reporte2026.xls)] --> T1
    B[(mapeo_categorias.csv)] --> T1
    subgraph J[Job J_carga_dw_ventas.kjb]
        direction LR
        S([START]) --> D[Crear esquema<br/>01_ddl_modelo_estrella.sql]
        D --> T1[T1 carga staging]
        T1 --> T2[T2 carga dimensiones]
        T2 --> T3[T3 carga hechos]
        T3 --> OK([Éxito])
    end
    T1 --> ST[(stg_ventas<br/>stg_categoria)]
    T2 --> DIM[(5 dimensiones)]
    T3 --> F[(fact_ventas)]
```

### 3.1 Fase de Extracción (E)
Debido a que el archivo Excel original (`REPORTE_VENTAS_PRODUCTOS.xlsx`) presenta celdas combinadas y encabezados desplazados hasta la fila 12, la lectura directa colapsaba los datos en una sola columna. Para resolverlo en Pentaho:
* Se utilizó el paso **`Microsoft Excel Input`**.
* Se configuró la lectura desde la fila `0` y columna `0`, definiendo manualmente los 16 campos de entrada (`Columna_0` a `Columna_15`) como tipo `String` para capturar la estructura cruda completa sin pérdida de metadatos.

Para la carga al Data Mart, la transformación **T1** lee directamente los dos archivos normalizados con un único paso `Excel Input` (hoja `Sheet1`, 12 campos tipados: texto con *trim*, numéricos como `Number`) y el catálogo de categorías con un paso `CSV Input` (UTF-8).

### 3.2 Fase de Transformación (T)
El objetivo de esta fase fue convertir un reporte jerárquico/visual en una tabla plana relacional normalizada (transformación `Transformation 2.ktr`, carpeta *Tranformaciones y normalizaciones*):
1. **Propagación del Nombre del Plato (*Fill Down*):** Mediante el paso **`Modified Java Script Value`**, se programó una variable en memoria (`plato_actual`). El script evalúa cada fila: cuando `Columna_0` contiene texto y `Columna_1` (Fecha) es nula —excluyendo textos de cabecera como *"Ventas generales"*, *"N°"*, *"Información"* o *"Descripción:"*— captura el nombre del plato y lo arrastra hacia todas las filas de transacciones inferiores hasta detectar el siguiente producto.
2. **Limpieza de Subtotales y Filas Basura:** Se utilizó el paso **`Filter Rows`** evaluando que el campo de estado (`Columna_10`) contenga el valor `"GENERADA"` (o validando que la columna de fecha no sea nula). De esta forma, el flujo descartó automáticamente los encabezados iniciales, las filas vacías y los pies de resumen (*"Stock actual:"*, *"Total impuestos:"*, *"Total venta:"*).
3. **Estandarización, Reordenamiento y Tipado:** Con el paso **`Select Values`**, se descartaron las columnas vacías producto de celdas combinadas, se reordenó la columna `Plato_Vendido` a la primera posición, se renombraron los campos a su estándar de negocio y se castearon los tipos de datos (`Date` para fechas y `Number` para métricas monetarias y cantidades).

Transformaciones adicionales aplicadas durante la carga (T1–T3):

4. **Tipado de la marca temporal:** `Select Values` convierte `Fecha` (texto `2025/10/11 17:18:50.771`) a `Timestamp` con máscara `yyyy/MM/dd HH:mm:ss.SSS` y renombra los campos a `snake_case`.
5. **Normalización de nombres de producto:** se eliminan espacios sobrantes (inicio, fin y dobles internos, p. ej. `HUEVOS DUROS  DESAYUNO`) con `regexp_replace(TRIM(...), '\s+', ' ')`. Sin este paso, 2 productos quedaban sin categoría al cruzar con el mapeo.
6. **Clasificación:** cada producto se cruza (insensible a mayúsculas) con `stg_categoria` para obtener categoría y subcategoría; no quedó ningún producto como *Sin clasificar*.
7. **Atributos derivados:** `dim_tiempo` (nombre de mes y de día en español, trimestre, fin de semana, franja horaria) y `dim_documento` (`tipo_recibo`, `rango_ticket`) se calculan en SQL dentro de las consultas de origen de T2.

### 3.3 Fase de Carga (L) e Implementación en PostgreSQL
La base de datos es **`restaurante_dw`** (PostgreSQL 18, UTF-8). El flujo implementado en `etl/` es:

| Paso del Job | Archivo | Qué hace | Filas |
|---|---|---|---|
| Crear esquema estrella | `sql/01_ddl_modelo_estrella.sql` | Entrada *SQL* del Job: elimina y crea `stg_*`, 5 dimensiones (`SERIAL PRIMARY KEY`) y `fact_ventas` con `FOREIGN KEY` e índices. | 8 tablas |
| **T1** Carga staging | `T1_carga_staging.ktr` | `Excel Input` → `Select Values` → `Table Output` (`stg_ventas`, con *truncate*); `CSV Input` → `Table Output` (`stg_categoria`). | 2.005 + 127 |
| **T2** Carga dimensiones | `T2_carga_dimensiones.ktr` | Por cada dimensión: `Table Input` (SELECT DISTINCT con atributos derivados) → **`Insert/Update`** por clave natural. Las claves subrogadas las genera el `SERIAL`. | producto 127 · tiempo 214 · cliente 2 · sucursal 1 · documento 555 |
| **T3** Carga hechos | `T3_carga_hechos.ktr` | `Table Input` que resuelve las FK con `JOIN` contra las 5 dimensiones → `Table Output` en `fact_ventas`. | 2.005 |

Decisiones de diseño:
* **Parametrizado y sin secretos:** el Job declara los parámetros `DW_HOST`, `DW_PORT`, `DW_DB`, `DW_USER` y `DW_PASS`. La contraseña **no se guarda** en el repositorio: se indica al ejecutar.
* **Rutas relativas** (`${Internal.Entry.Current.Directory}/../datos/…`): el repositorio funciona clonado en cualquier carpeta.
* **Carga completa e idempotente:** cada ejecución recrea el esquema y recarga todo, por lo que repetirla da el mismo resultado.
* **Resolución de llaves por `JOIN` en SQL** (en lugar de pasos `Database lookup` fila a fila): es más eficiente y deja la lógica en una sola sentencia auditable.


**Validación de la carga (reconciliación contra el Excel):**

| Control | Excel normalizado | `fact_ventas` |
|---|---|---|
| Líneas de venta | 2.005 | 2.005 |
| Total vendido | $12.562,01 | $12.562,01 |
| Unidades | 2.746 | 2.746 |
| Recibos distintos | 555 | 555 |

Resultado del Job: `Finished job entry [Exito] (result=[true])`, sin filas con error en ninguno de los pasos.

---

## 4. Resultados, Consultas, Dashboard y Análisis OLAP

Todas las consultas se ejecutaron sobre `restaurante_dw` (los scripts están en `sql/` y la salida completa en `resultados/`). **Resumen general:** 2.005 líneas, 555 recibos, 2.746 unidades e ingresos de **$12.562,01** en 27 días con venta.

### 4.1 Pregunta 1 – Productos: ingresos y rotación

**Top 10 por ingresos** (`02_consultas_negocio.sql`, Q1.1):

| # | Producto | Categoría | Ingresos | % del total | % acumulado |
|---|---|---|---:|---:|---:|
| 1 | HOSPEDAJE | Hospedaje | $1.626,45 | 12,95 % | 12,95 % |
| 2 | GALLINA-TRUCHA COMBO EJECUTIVO | Comida | $1.358,00 | 10,81 % | 23,76 % |
| 3 | GALLINA-CHURRASCO COMBO EJECUTIVO | Comida | $707,00 | 5,63 % | 29,39 % |
| 4 | CHURRASCO | Comida | $623,00 | 4,96 % | 34,35 % |
| 5 | FRITADA | Comida | $442,50 | 3,52 % | 37,87 % |
| 6 | CALDO DE GALLINA | Comida | $390,00 | 3,10 % | 40,97 % |
| 7 | TRUCHA A LA PLANCHA | Comida | $376,50 | 3,00 % | 43,97 % |
| 8 | PATA-TRUCHA COMBO EJECUTIVO | Comida | $329,00 | 2,62 % | 46,59 % |
| 9 | TRUCHA SALSA DE CAMARÓN | Comida | $304,00 | 2,42 % | 49,01 % |
| 10 | TRUCHA FRITA | Comida | $283,00 | 2,25 % | 51,26 % |

**Top 10 por unidades (rotación)** (Q1.2): GALLINA-TRUCHA COMBO EJECUTIVO (194), COLA VIDRIO (136), HOSPEDAJE (103 noches), GALLINA-CHURRASCO COMBO (101), CHURRASCO (89), CHOCLO CON QUESO (85), CALDO DE GALLINA (78), SALCHIPAPA (61), FRITADA (56) y TRUCHA A LA PLANCHA (56).

**Ingresos por categoría y subcategoría** (Q1.3): Platos fuertes 30,5 % · Combos ejecutivos 21,6 % · Hospedaje 12,9 % · Desayunos 7,1 % · Sopas y caldos 5,4 % · Jugos y refrescos 5,4 %. Por categoría: **Comida 76,7 %**, Hospedaje 12,9 %, Bebida 10,3 %, Otros servicios 0,1 %.

**Concentración (Pareto)** (Q1.4): solo **32 de 127 productos** (25 %) generan el 80 % de los ingresos.

### 4.2 Pregunta 2 – Días de la semana y franjas horarias

| Día | Ingresos | Recibos | Ticket prom. | Días operados | Ingreso prom. por día operado |
|---|---:|---:|---:|---:|---:|
| Lunes | $1.996,56 | 94 | $21,24 | 3 | $665,52 |
| Martes | $516,47 | 26 | $19,86 | 3 | $172,16 |
| Miércoles | $719,60 | 29 | $24,81 | 1 | $719,60 |
| Jueves | $1.076,35 | 45 | $23,92 | 1 | $1.076,35 |
| Viernes | $1.990,15 | 88 | $22,62 | 3 | $663,38 |
| **Sábado** | **$3.790,08** | **172** | $22,04 | 8 | $473,76 |
| Domingo | $2.472,80 | 101 | $24,48 | 8 | $309,10 |

| Franja horaria | Ingresos | Recibos | % de ingresos |
|---|---:|---:|---:|
| 1. Desayuno (< 11h) | $676,68 | 38 | 5,4 % |
| 2. Almuerzo (11–15h) | $3.898,98 | 175 | 31,0 % |
| **3. Tarde (15–19h)** | **$5.001,60** | **204** | **39,8 %** |
| 4. Noche (≥ 19h) | $2.984,75 | 138 | 23,8 % |

Por hora, el máximo es a las **15h ($1.580,90)**, seguido de las 14h ($1.524,38); entre 13h y 17h se concentra el **55 %** de los ingresos, con un segundo repunte a las 21–22h. La matriz día × franja muestra que el cruce más fuerte es **Sábado–Tarde ($1.331,60)**, seguido de Viernes–Tarde ($1.256,80) y Sábado–Noche ($1.246,10).

### 4.3 Pregunta 3 – Clientes y facturación

| Tipo de cliente | Recibos | Ingresos | % de ingresos |
|---|---:|---:|---:|
| Consumidor Final | 554 | $12.558,01 | **99,97 %** |
| Con Datos | 1 | $4,00 | 0,03 % |

* **Ticket promedio: $22,63** · mediana $18,00 · máximo $105,00 · 3,6 líneas y 4,9 unidades por recibo.
* Distribución del ticket: el 44,7 % de los recibos (248) supera los $20 y concentra el **71,9 %** de los ingresos ($9.035,35); solo 29 recibos son menores a $5.
* **Recibos con hospedaje:** 37 recibos (6,7 %) con ticket promedio de **$47,45** frente a **$20,86** de los recibos solo de restaurante. Un 65 % de los recibos incluye al menos una bebida.

### 4.4 Análisis OLAP

Las operaciones OLAP se resolvieron en dos niveles: en SQL (`03_analisis_olap.sql`) y en Power BI.

| Operación | Implementación en SQL | Ejemplo de resultado |
|---|---|---|
| **Roll-up** | `GROUP BY ROLLUP (categoria, subcategoria)` y `ROLLUP (anio, anio_mes)` | Bebida $1.288,10 = Jugos 675,00 + Aguas 387,60 + Calientes 169,00 + Cerveza 56,50; año 2025 $11.638,71 y 2026 $923,30 → total $12.562,01. |
| **Drill-down** | franja horaria → hora | La franja Tarde se explica sobre todo por las 15h ($1.580,90) y 17h ($1.324,25). |
| **Slice** | `WHERE categoria = 'Comida'` por día de la semana | Sábado concentra $2.863,88 de comida (el 29,7 % del total de comida). |
| **Dice** | Bebidas × fin de semana × tarde/noche | Jugos y refrescos en la tarde: $132,00 (37 u.), la combinación más fuerte. |
| **CUBE** | `CUBE (categoria, franja_horaria)` | Todas las combinaciones con subtotales y total en una sola consulta. |
| **GROUPING SETS** | día, categoría y total general en una consulta | Total por día + total por categoría + $12.562,01. |
| **Pivot** | `SUM(...) FILTER (WHERE num_dia_semana = n)` | Categoría en filas × lun…dom en columnas. |
| **Funciones de ventana** | `LAG`, `RANK() OVER (PARTITION BY categoria)` | Variación mensual y top 3 por categoría (p. ej. bebida n.º 1: JARRA NARANJA $212,00). |

En Power BI (`powerbi/`): el modelo define las jerarquías **Calendario** (Año → Trimestre → Mes → Día), **Horario** (Franja → Hora) y **Catálogo** (Categoría → Subcategoría → Plato) para *drill-down/roll-up* con un clic; las **segmentaciones** (año, categoría, día de la semana, fin de semana, tipo de recibo) hacen *slice/dice*; y la matriz *día × franja* es un *pivot* con mapa de calor.

### 4.5 Dashboard en Power BI

El dashboard (`powerbi/Restaurante_Hostal_BI.pbip`) se conecta a **PostgreSQL** (`localhost:5432`, base `restaurante_dw`, modo *Import*) y tiene 4 páginas. Las cifras coinciden con las consultas SQL ($12.562,01 · 555 recibos · $22,63).

**Medidas DAX principales** (definidas en `fact_ventas`): `Ingresos`, `Unidades`, `Recibos` (`DISTINCTCOUNT`), `Ticket promedio`, `Ticket mediano`, `Ticket maximo`, `Dias operados`, `Ingreso promedio por dia`, `% del total`, `% Consumidor Final` y los rankings `Ranking producto ingresos` / `unidades` (`RANKX`) que alimentan los filtros *Top 10*.

**Página 1 – Resumen ejecutivo:** KPIs, ingresos por mes, por categoría y por franja, Top 10 de productos y promedio por día operado.

![Dashboard – Resumen ejecutivo](img/dashboard_1_resumen.png)

**Página 2 – Productos (pregunta 1):** Top 10 por ingresos y por unidades, treemap por subcategoría y matriz expandible categoría → producto.

![Dashboard – Productos](img/dashboard_2_productos.png)

**Página 3 – Estacionalidad y horarios (pregunta 2):** ingresos totales vs. promedio por día operado, ingresos por hora, matriz de calor día × franja y participación por franja.

![Dashboard – Estacionalidad y horarios](img/dashboard_3_tiempo.png)

**Página 4 – Clientes y ticket (pregunta 3):** ticket promedio/mediano/máximo, ingresos por tipo de cliente, distribución del ticket, y comparación con/sin hospedaje.

![Dashboard – Clientes y ticket](img/dashboard_4_clientes.png)

**Cómo abrirlo:** abrir `powerbi/Restaurante_Hostal_BI.pbip` en Power BI Desktop → *Actualizar ahora* → ingresar usuario y contraseña de PostgreSQL cuando lo solicite (las credenciales no se guardan en el proyecto). El servidor y la base se cambian en los parámetros `Servidor` y `BaseDatos` (*Transformar datos → Administrar parámetros*).

---

## 5. Insights Obtenidos y Recomendaciones para el Negocio

### Hallazgos clave

1. **El negocio vive de pocos productos.** 32 de 127 productos explican el 80 % de los ingresos. Los **combos ejecutivos** (21,6 % de los ingresos) y los **platos fuertes** (30,5 %), con la trucha y el churrasco al frente, son el motor; el **hospedaje** es el producto individual n.º 1 (12,95 %).
2. **Hospedaje: pocas ventas, mucho valor.** Solo 37 recibos (6,7 %), pero con un ticket de $47,45, más del doble que el de un recibo solo de restaurante ($20,86); la estadía promedio es de 2,8 noches.
3. **La demanda es de tarde.** El 70,8 % de los ingresos se genera entre las 11h y las 19h, con el pico a las 14–17h; el desayuno aporta apenas 5,4 % (473 unidades de desayunos generan solo 7,1 % de los ingresos por su bajo precio unitario) y hay un segundo repunte nocturno a las 21–22h.
4. **El fin de semana domina.** Sábado y domingo suman el 49,9 % de los ingresos, y Sábado–Tarde es la celda más fuerte de la matriz. Entre semana, el martes es consistentemente el día más débil ($172 por día operado).
5. **Casi no hay datos de clientes.** El 99,97 % de los ingresos es «Consumidor Final»: solo 1 de 555 recibos tiene un cliente identificado. Con este dato el negocio no puede medir recurrencia ni fidelización.
6. **Ticket sano pero con cola corta.** Ticket promedio $22,63 (mediana $18,00); los recibos de más de $20 (44,7 %) generan el 71,9 % de los ingresos. Las bebidas están en el 65 % de los recibos, pero aportan solo 10,3 % de los ingresos ($1,9 por unidad); cerveza y licores, apenas 0,4 %.
7. **Categorías de poco aporte.** Alitas, pizzas, hamburguesas, sánduches, postres y snacks suman en conjunto ~8,3 % de los ingresos, con muchos ítems y baja rotación.

### Recomendaciones

* **Proteger y empujar el núcleo del menú:** garantizar disponibilidad (insumos, trucha, gallina) de los 32 productos que dan el 80 % de los ingresos y mantenerlos visibles en la carta y en la oferta del día.
* **Venta cruzada en combos y almuerzos:** ofrecer bebida/postre «premium» dentro del combo ejecutivo para subir el valor de bebidas ($1,9 por unidad) y postres (casi inexistentes); meta sugerida: llevar el ticket de $22,63 a $25.
* **Hospedaje + restaurante:** crear paquetes y promocionar el restaurante a los huéspedes; el ticket de estos recibos es 2,3 veces el normal.
* **Reforzar el desayuno (5,4 %) y los días flojos (martes–jueves):** desayunos combinados con precio atractivo y promociones de almuerzo entre semana para equilibrar la demanda del fin de semana.
* **Dotación y compras por horario:** concentrar personal y preparación para el pico de 13h–17h y la noche del viernes/sábado (la matriz día × franja del dashboard sirve de guía de turnos).
* **Capturar datos del cliente:** registrar nombre/teléfono/correo en la facturación para poder medir recurrencia y personalizar ofertas; es la brecha de información más grande detectada.
* **Racionalizar el menú:** revisar o agrupar los ítems de bajo aporte para reducir complejidad de cocina y mermas.

### Limitaciones del análisis (importante para interpretar los resultados)
* **Cobertura parcial:** los reportes contienen solo **27 días distintos** (p. ej. 1–5 de enero y fines de semana puntuales de 2025, y 14–17 de febrero de 2026), no todos los días del período. Por eso los **totales por mes** o por día de la semana dependen de cuántos días se exportaron: no representan una caída real de ventas de enero a junio. Para comparar días se debe usar el **ingreso promedio por día operado**, y miércoles y jueves tienen un solo día observado, así que sus promedios no son concluyentes.
* El análisis temporal por mes y las tendencias deben revalidarse cuando se cargue el historial completo; el ETL está listo para ello (basta agregar archivos al `Excel Input` de T1).
* No hay costos en el reporte, por lo que el análisis es de **ingresos**, no de rentabilidad (la pregunta de rentabilidad de la sección 1.2 requeriría el costo por plato).
* La clasificación en categorías/subcategorías es manual (`mapeo_categorias.csv`) y debe actualizarse cuando aparezcan productos nuevos; los no mapeados quedan como *Sin clasificar*.
