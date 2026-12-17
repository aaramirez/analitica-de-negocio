---
titulo: "Lo mínimo de SQL y de tablas dinámicas para preguntarle a los datos"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lo mínimo de SQL y de tablas dinámicas para preguntarle a los datos

*Camila Rojas pregunta qué región vende más y qué cambia si mira solo las cadenas. Tomás Quintero podría contestar con una tabla dinámica en la hoja de cálculo o con una consulta de cuatro líneas, y cada camino tiene su momento. Este capítulo enseña las cinco o seis instrucciones de SQL que resuelven casi todas las preguntas, la tabla dinámica como la misma idea con el ratón y cómo leer el SQL que te propone una IA antes de confiar en él. La práctica corre en el navegador, sobre la base de datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html.

A las nueve de la mañana, **Camila Rojas** (gerente de control de gestión de **Alimentos Ejemplo**, una empresa ficticia) le escribe a **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI): «¿Qué región vende más? Y si miro solo a las cadenas, ¿sigue igual?». Tomás tiene la tabla de ventas, con 46.919 líneas de pedido de la muestra del curso. Puede contestar de dos maneras: arrastrando campos en una **tabla dinámica** (*pivot table*) de la hoja de cálculo o escribiendo una consulta en **SQL**. Las dos hacen lo mismo, y este capítulo enseña ambas, lo mínimo de cada una, con los mismos datos.

Esta es la parte técnica del curso. *Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* Las instrucciones de SQL que verás son pocas, y casi se leen en español. Para el modelo relacional y el SQL a fondo está el curso [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/); aquí solo hace falta lo que un analista usa a diario. Del capítulo anterior sabes unir y limpiar ([capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)); y de las tablas y su **granularidad** (*granularity*: qué representa cada fila), del [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html).

*Los números de este capítulo son de la muestra sintética de 1.000 clientes del curso: no son los de la empresa completa.*

## Preguntar a una tabla con una frase casi en español: `SELECT`, `FROM` y `WHERE`

Imagina que le pides algo a la persona encargada del archivo de la oficina: «De la carpeta **ventas**, tráeme la **región** y la **venta**, pero solo de las líneas del **canal cadenas**». Una frase tiene tres partes: qué quieres (las columnas), de dónde (la tabla) y bajo qué condición (las filas que cumplen). SQL pide exactamente eso.

> **Imagínalo así.** El archivista. Una consulta de SQL es un pedido al archivo: «de esta carpeta, trae estas columnas, solo de las filas que cumplan esta condición». **SQL** (*Structured Query Language*, lenguaje estructurado de consultas) es el idioma en que se le pide a una **base de datos relacional** (*relational database*: un conjunto de tablas relacionadas por llaves, como las del capítulo 3) lo que necesitas. La base no se equivoca ni se cansa: hace exactamente lo que dice la frase, incluso cuando la frase está mal.

La consulta del archivista se escribe así:

```
SELECT region, venta
FROM ventas
WHERE canal = 'cadenas';
```

- `SELECT` (*seleccionar*): las **columnas** que quieres ver. `SELECT *` significa «todas».
- `FROM` (*de*): la **tabla** donde están los datos. Aquí, `ventas`.
- `WHERE` (*donde*): la **condición** que deben cumplir las filas. Los textos van entre comillas simples; los números, sin ellas. Se combinan con `AND` (y) y `OR` (o), y se comparan con `=`, `<>` (distinto), `<`, `>`, `BETWEEN` (entre) e `IN` (en una lista).
- El `;` del final cierra la consulta. En la mayoría de las herramientas es opcional.

Dos cosas que sorprenden al principio: SQL no distingue mayúsculas en las palabras clave (puedes escribir `select`), pero los **valores** entre comillas pueden contar, según la base y su configuración (`'cadenas'` y `'Cadenas'` pueden ser distintos). Y el orden de las instrucciones es fijo: siempre `SELECT`, `FROM`, `WHERE`, en ese orden, aunque la máquina las ejecute en otro.

SQL existe desde hace décadas y hoy lo hablan casi todas las bases de datos: PostgreSQL, MySQL, SQL Server, Oracle, BigQuery y **SQLite**, que es la que usa este curso porque cabe en un solo archivo y funciona dentro del navegador. Cada una tiene pequeñas diferencias de estilo (por ejemplo, para quedarse con las primeras filas), pero `SELECT`, `FROM`, `WHERE` y las demás de este capítulo se escriben igual en todas.

### Cómo se corre SQL en el navegador

Para practicar no hace falta instalar una base de datos. Este curso usa **Sqlime** ([sqlime.org](https://sqlime.org/)), un sitio gratuito y sin registro hecho por Anton Zhiyanov, de código abierto, que trae SQLite compilado para correr dentro del navegador: no hay servidor, y las consultas no salen de tu computador, según su documentación. Sqlime puede abrir una base de datos desde su dirección web: si le pasas `https://sqlime.org/#` seguido de la dirección de un archivo `.sqlite`, la descarga y la deja lista. Probado el 17 de diciembre de 2026 con la base del curso: abre sin cambios y las consultas de este capítulo dan, en Sqlime, las mismas cifras que en SQLite instalado en una computadora.

La base de datos del curso es `ventas-ejemplo.sqlite` (unos 5 MB) y tiene seis tablas: `ventas` (una fila por línea de pedido: `pedido_id`, `fecha`, `cliente_id`, `region`, `canal`, `producto_id`, `producto`, `categoria`, `cajas`, `precio_caja`, `venta`), `pedidos`, `clientes`, `productos`, `presupuesto` y `ventas_mensuales`. Es la misma muestra del `ventas-ejemplo.csv` del capítulo 3.

*Diagrama: **Una consulta se escribe en un orden y se ejecuta en otro.** A la izquierda, la consulta como se escribe: `SELECT region, SUM(venta)`, `FROM ventas`, `WHERE canal = 'cadenas'`, `GROUP BY region`, `HAVING SUM(venta) > 3500000`, `ORDER BY 2 DESC` y `LIMIT 1`. A la derecha, el orden en que la base la resuelve, con lo que queda en cada paso: de 46.919 filas de ventas se pasa a 19.793 filas de cadenas (`WHERE`), a 3 grupos de región (`GROUP BY`), a 2 grupos con más de US$3,5 millones (`HAVING`), a dos columnas calculadas (`SELECT`), a esas dos filas ordenadas de mayor a menor (`ORDER BY`) y a una sola fila (`LIMIT`): Centro, con 4.363.594,87.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-1))

## Agrupar y resumir: `GROUP BY` con `SUM`, `COUNT` y `AVG`, y la diferencia entre `WHERE` y `HAVING`

Hasta ahora la consulta devuelve filas sueltas: 19.793 líneas de cadenas. Camila no quiere 19.793 líneas: quiere **una cifra por región**. Para eso se agrupa. La analogía: cuentas el dinero de la caja separando los billetes en pilas por denominación y sumando cada pila. El `GROUP BY` hace las pilas y las funciones de resumen suman cada pila:

```
SELECT region, SUM(venta)
FROM ventas
GROUP BY region
ORDER BY 2 DESC;
```

- `GROUP BY region` forma una pila por cada región (tres).
- `SUM(venta)` suma la columna `venta` dentro de cada pila. Las funciones de resumen más usadas son `SUM` (suma), `COUNT` (cuenta filas), `AVG` (*average*, promedio), `MIN` (mínimo) y `MAX` (máximo).
- La regla: todo lo que aparezca en el `SELECT` y no sea una función de resumen debe estar en el `GROUP BY`.

El resultado, con la muestra completa: Norte US$7.683.411,62, Centro US$7.527.594,66 y Sur US$5.433.420,36. Norte vende más. Ahora la segunda pregunta de Camila: ¿y si miro solo a las cadenas? Se agrega la condición antes de agrupar:

```
SELECT region, SUM(venta)
FROM ventas
WHERE canal = 'cadenas'
GROUP BY region
ORDER BY 2 DESC;
```

Con el filtro, Centro pasa a ser la primera, con US$4.363.594,87, seguida de Norte (US$3.713.816,89) y Sur (US$3.190.758,06). **La respuesta cambió con el filtro**: la región que más vende en total no es la que más vende a las cadenas. Es el tipo de hallazgo que justifica preguntar con cuidado.

### `WHERE` filtra filas; `HAVING` filtra grupos

Hay dos filtros y se confunden. La regla es el momento en que actúan: **`WHERE` filtra las filas antes de agrupar y `HAVING` filtra los grupos después de resumirlos**. Para quedarte solo con las regiones que venden más de seis millones, hay que mirar la suma, y la suma solo existe después de agrupar:

```
SELECT region, SUM(venta)
FROM ventas
GROUP BY region
HAVING SUM(venta) > 6000000;
```

Devuelve Norte y Centro; Sur, con 5.433.420,36, queda fuera. Si escribes `WHERE SUM(venta) > 6000000` la base protesta con un error, porque en ese momento la suma todavía no existe. Una frase para recordarlo: `WHERE` es la puerta de entrada (decide qué filas pasan a las pilas) y `HAVING` es la báscula de la salida (decide qué pilas se quedan).

*Diagrama: **`WHERE` y `HAVING` actúan en momentos distintos.** Una línea de tiempo con cuatro estaciones: las filas de `ventas` (46.919), el `WHERE` (que filtra filas: se queda con las 19.793 de cadenas), el `GROUP BY` (que forma tres pilas de región con su suma) y el `HAVING` (que filtra pilas: se queda con las que suman más de 3,5 millones, Centro y Norte). A la izquierda de la línea quedan las preguntas sobre una fila (`canal = 'cadenas'`); a la derecha, las preguntas sobre un resumen (`SUM(venta) > 3500000`).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-2))

### Contar bien: líneas, pedidos y clientes

`COUNT(*)` cuenta filas, y en `ventas` una fila es **una línea de pedido**, no un pedido. Con la granularidad del capítulo 3 en la cabeza: `SELECT COUNT(*) FROM ventas` da 46.919, pero el número de pedidos es 19.636, y se cuenta con `COUNT(DISTINCT pedido_id)`, que cuenta valores distintos. Para cada región: Centro tiene 16.955 líneas y 7.056 pedidos; Norte, 17.312 y 7.259; Sur, 12.652 y 5.321. Si alguien dice «vendimos 46.919 pedidos», contó líneas. Es el error de contar dos veces del capítulo 3, ahora en SQL.

## Ordenar y limitar: `ORDER BY` y `LIMIT` para encontrar los diez mejores o los diez peores

`GROUP BY` entrega las pilas en el orden que quiera. Para ponerlas en orden, `ORDER BY` (*ordenar por*): `DESC` es de mayor a menor (*descending*) y `ASC`, de menor a mayor (es lo que se hace si no dices nada). `LIMIT` (*límite*) se queda con las primeras filas: ordenado y limitado, es el «top 10» de toda la vida.

```
SELECT cliente_id, SUM(venta)
FROM ventas
GROUP BY cliente_id
ORDER BY 2 DESC
LIMIT 5;
```

Esto da los cinco clientes que más compran: C0020 (US$353.534,80), C0031 (315.833,97), C0065 (310.014,38), C0111 (288.831,18) y C0094 (279.764,50). Con `ASC` en lugar de `DESC`, salen los cinco que menos compran: C0666 (US$42,00), C0901 (44,10) y C0917 (46,35), entre otros. El `2` de `ORDER BY 2` significa «la segunda columna del `SELECT`», un atajo cómodo para no repetir `SUM(venta)`. Otra manera es ponerle nombre al resumen: `SUM(venta) AS total` y `ORDER BY total DESC`.

Una advertencia de estilo para quien viene de otras bases: SQLite, MySQL y PostgreSQL usan `LIMIT`; SQL Server usa `SELECT TOP 5`. A diciembre de 2026 es así, y si la herramienta te da error en esa línea, revisa cuál usa. Todo lo demás de este capítulo se escribe igual.

## Unir tablas en SQL con `JOIN`, la misma unión del capítulo anterior

La consulta anterior dice `C0020`, que a Camila no le dice nada. Los nombres están en la tabla `clientes`, y para traerlos se **unen** las dos tablas por la llave `cliente_id`, tal cual el cruce de listas del [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html):

```
SELECT c.nombre, SUM(v.venta)
FROM ventas v
JOIN clientes c ON c.cliente_id = v.cliente_id
GROUP BY c.cliente_id, c.nombre
ORDER BY 2 DESC
LIMIT 5;
```

- `ventas v` y `clientes c` ponen un **alias** (nombre corto) a cada tabla, para escribir `v.venta` y `c.nombre` sin ambigüedad.
- `JOIN … ON …` es la unión: pega a cada línea de venta la ficha del cliente con el mismo `cliente_id`. `JOIN` solo es una unión interna (*inner join*); `LEFT JOIN` es la izquierda. La completa (`FULL OUTER JOIN`) casi nunca hace falta.

El primer lugar es «Supermercados La Plaza 0020» con 353.534,80, igual que antes. Pero la advertencia del capítulo anterior sigue vigente, y en SQL pasa lo mismo: la ficha de clientes tiene tres clientes repetidos y 8 clientes en línea sin ficha. Mira cuántas filas da la unión:

- `SELECT COUNT(*) FROM ventas` da **46.919**.
- Con `LEFT JOIN clientes` da **46.938**: 19 líneas de más, que son las de los clientes con ficha repetida.
- Con `JOIN clientes` (interna) da **46.905**: pierde las 33 líneas de los 8 clientes sin ficha y suma las 19 repetidas.

*Diagrama: **El `JOIN` de SQL es la unión del capítulo 4.** A la izquierda, `ventas` (46.919 filas) con su `cliente_id`; a la derecha, `clientes` (995 filas, 992 clientes). El `ON` une las filas con el mismo `cliente_id`. Debajo, tres resultados con sus filas: `LEFT JOIN` (46.938: 19 filas duplicadas por tres fichas repetidas), `JOIN` (46.905: pierde 33 líneas de clientes sin ficha) y el arreglo, un `LEFT JOIN` contra `(SELECT DISTINCT * FROM clientes)`, que da 46.919, igual que la tabla de ventas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-3))

El arreglo es el mismo que en pandas: quitar las fichas repetidas **antes** de unir. En SQL se hace con una **subconsulta** (*subquery*, una consulta dentro de otra): `LEFT JOIN (SELECT DISTINCT * FROM clientes) c ON c.cliente_id = v.cliente_id` da exactamente 46.919 filas. (`DISTINCT` descarta las filas idénticas; las tres fichas repetidas del curso son idénticas, por eso funciona.) La regla del capítulo 4 no cambia: **antes de unir, sabes cuántas filas esperas; después de unir, las cuentas**.

## La tabla dinámica: filas, columnas, valores y filtros, el `GROUP BY` con el ratón

Todo lo que hiciste con `GROUP BY` lo hace la hoja de cálculo sin escribir una línea. Una **tabla dinámica** es una tabla de resumen que armas arrastrando campos a cuatro zonas:

- **Filas:** lo que baja por el lado izquierdo (por ejemplo, la región). Es un `GROUP BY`.
- **Columnas:** lo que se abre hacia la derecha (por ejemplo, el canal). Es un segundo `GROUP BY`, pero girado: cada canal es una columna en lugar de una fila.
- **Valores:** lo que se calcula en cada cruce (por ejemplo, la suma de `venta`). Es el `SUM`, `COUNT` o `AVG`.
- **Filtros:** lo que se aparta antes de resumir (por ejemplo, solo el producto «Salsa de tomate»). Es el `WHERE`.

La tabla dinámica de región por canal tiene doce celdas, más los totales. Es el mismo resumen que `GROUP BY region, canal`, solo que SQL entrega doce filas y la hoja las acomoda en una cuadrícula:

| Región | Cadenas | Distribuidores | En línea | Tiendas | Total |
|---|---|---|---|---|---|
| Centro | 4.363.594,87 | 2.509.484,18 | 44.276,47 | 610.239,14 | 7.527.594,66 |
| Norte | 3.713.816,89 | 3.260.488,36 | 53.476,30 | 655.630,07 | 7.683.411,62 |
| Sur | 3.190.758,06 | 1.701.914,73 | 29.560,26 | 511.187,31 | 5.433.420,36 |
| **Total** | **11.268.169,82** | **7.471.887,27** | **127.313,03** | **1.777.056,52** | **20.644.426,64** |

Fíjate en que la columna «Total» es la primera consulta de la sección anterior (la venta por región) y la columna «Cadenas» es la segunda (la misma venta con `WHERE canal = 'cadenas'`). La tabla dinámica es la manera de ver todas esas consultas a la vez.

*Diagrama: **La tabla dinámica y el `GROUP BY` son lo mismo.** A la izquierda, las cuatro zonas de una tabla dinámica de la hoja de cálculo: Filtros (aquí vacío), Filas (región), Columnas (canal) y Valores (suma de venta). Una flecha las une con las partes de la consulta de la derecha: el `WHERE` (que quedaría vacío, porque no se filtró ningún producto), `GROUP BY region, canal` y `SUM(venta)`. Debajo, la cuadrícula resultante de región por canal con sus totales, y al lado la misma información en forma de lista (doce filas), que es lo que devuelve SQL.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-4))

En el laboratorio armas una tabla dinámica de verdad (con clic o arrastrando), y a su lado ves la consulta de SQL equivalente cambiar.

> **Laboratorio interactivo: Constructor de consultas**
>
> Arma una consulta con bloques sobre las ventas de Alimentos Ejemplo (46.919 líneas): elige las columnas por las que agrupar y la medida, agrega filtros (`WHERE`), un umbral sobre el resumen (`HAVING`), el orden y el límite. La consulta de SQL se escribe sola, y debajo ves la tabla de resultados cambiar con cada bloque. Prueba el filtro de cadenas con la región: mira cómo cambia quién va primero.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-lab-1

> **Laboratorio interactivo: Tabla dinámica en vivo**
>
> Arrastra (o toca un campo y luego una zona) región, canal, producto y mes a filas, columnas o filtros, elige la medida en valores, y mira cómo se reorganiza el resumen. Al lado verás el `SELECT` equivalente. Si pones un campo que no cabe en columnas, el laboratorio te avisa y lo manda a filas.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-lab-2

## Cuándo conviene cada una: la hoja para explorar, SQL para repetir y para datos que no caben en la hoja

Ninguna es mejor en todo. Se parecen a una cuchara y a una olla: para probar un poco, la cuchara; para cocinar para cien, la olla.

|  | Tabla dinámica (hoja de cálculo) | SQL |
|---|---|---|
| Se aprende | En una tarde, con el ratón | Unas pocas instrucciones y práctica |
| Explorar | Excelente: cambias y ves al instante | Buena, pero escribes cada cambio |
| Repetir cada semana | Hay que rehacer o actualizar a mano | La consulta se guarda y se vuelve a correr |
| Auditar | Los pasos quedan en la cabeza de quien la armó | El texto de la consulta es la receta |
| Tamaño | Hasta 1.048.576 filas (el límite de Excel); antes se puede poner lenta | Millones y más, en el servidor |
| Varias tablas | Difícil (`BUSCARV`, relaciones) | Natural: `JOIN` |
| Quién la lee | Casi cualquier persona | Quien conozca SQL |

Una regla práctica: **explora con la hoja y repite con SQL**. Cuando la pregunta se hace una vez, un clic basta. Cuando se hace cada lunes, o cuando los datos viven en una base de datos de la empresa y no caben en una hoja, SQL. Muchas herramientas de inteligencia de negocios (BI), como Power BI, Looker Studio y Metabase, arman estos resúmenes con el ratón y los alimentan de bases de datos que se consultan con SQL; en el [capítulo 15](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) se compara toda la caja de herramientas.

*Diagrama: **¿Hoja o SQL?** Un árbol de decisión de tres preguntas. ¿Los datos caben en la hoja (hasta 1.048.576 filas, el límite de Excel)? Si no, SQL. ¿La pregunta se repetirá cada semana? Si sí, SQL, para guardar la consulta. ¿Es una exploración de una vez, para ver qué hay? Entonces, tabla dinámica. Al lado de cada hoja, un ejemplo de Alimentos Ejemplo: explorar la venta por región y canal (tabla dinámica) y el resumen del lunes para Camila (SQL).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-5))

### Práctica (en el navegador): Corre SQL sobre la base de datos del curso en el navegador (Sqlime)

*Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.* Vas a abrir `ventas-ejemplo.sqlite` en **Sqlime**, un sitio gratuito y sin registro que corre SQLite dentro de tu navegador, y a hacer las consultas de este capítulo. No instalas nada y nada sale de tu computador.

**Paso 1.** Haz clic en este enlace, que es Sqlime con la base del curso ya cargada: [sqlime.org con ventas-ejemplo.sqlite](https://sqlime.org/#https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.sqlite). Todo lo que sigue a `#` es la dirección del archivo de la base; Sqlime la descarga (unos 5 MB). Cuando veas arriba el nombre `ventas-ejemplo.sqlite` y una tabla con diez filas, está lista. El botón «tables» muestra las seis tablas y sus columnas.

**Paso 2.** Haz clic en el cuadro de texto de arriba, selecciona todo (Ctrl+A, o ⌘+A en Mac) y pega la primera consulta. Ejecútala con el botón «run» (o con Ctrl+Enter, ⌘+Enter en Mac). Cada línea de código de esta práctica es una consulta: cópiala y ejecútala por separado, reemplazando el texto anterior.

```
SELECT region, SUM(venta) FROM ventas GROUP BY region ORDER BY 2 DESC
```

**Paso 3.** Reemplaza el texto por la segunda consulta, la de las cadenas, y ejecútala.

```
SELECT region, SUM(venta) FROM ventas WHERE canal = 'cadenas' GROUP BY region ORDER BY 2 DESC
```

**Paso 4.** Prueba `HAVING`: solo las regiones que venden más de seis millones.

```
SELECT region, SUM(venta) FROM ventas GROUP BY region HAVING SUM(venta) > 6000000
```

**Paso 5.** Prueba el top 5 de clientes con sus nombres (un `JOIN`), y después cuenta las filas de la unión para ver el error de las fichas repetidas.

```
SELECT c.nombre, SUM(v.venta) FROM ventas v JOIN clientes c ON c.cliente_id = v.cliente_id GROUP BY c.cliente_id, c.nombre ORDER BY 2 DESC LIMIT 5
SELECT COUNT(*) FROM ventas
SELECT COUNT(*) FROM ventas v LEFT JOIN clientes c ON c.cliente_id = v.cliente_id
SELECT COUNT(*) FROM ventas v LEFT JOIN (SELECT DISTINCT * FROM clientes) c ON c.cliente_id = v.cliente_id
```

**Qué observar:** la primera consulta da Norte con 7683411.62, Centro con 7527594.66 y Sur con 5433420.36 (SQLite escribe los números con punto decimal y sin separador de miles). Con `WHERE canal = 'cadenas'` el orden cambia: Centro 4363594.87, Norte 3713816.89 y Sur 3190758.06. Con `HAVING` solo quedan Norte y Centro. El top 5 empieza con Supermercados La Plaza 0020 (353534.8). Y los tres conteos dan 46919, 46938 y 46919: la unión con las fichas repetidas inventa 19 líneas, y quitar las repeticiones antes de unir la deja igual a la tabla de ventas. Es el mismo problema del capítulo 4, ahora en SQL.

### Práctica (en el navegador): La misma pregunta con una tabla dinámica en tu hoja de cálculo

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets, por ejemplo. No hace falta ninguna en particular. Descarga [ventas-ejemplo.csv](https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.csv) (unos 4 MB, 46.919 filas) y ábrelo en tu hoja.

1. Selecciona los datos y crea una tabla dinámica. Los menús dependen del programa y de la versión; a diciembre de 2026 las guías oficiales son [Microsoft Excel](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576), [Google Sheets](https://support.google.com/docs/answer/1272900) y [LibreOffice Calc](https://help.libreoffice.org/latest/en-US/text/scalc/guide/datapilot.html).
2. Arrastra `region` a Filas, `canal` a Columnas y `venta` a Valores como suma.
3. Agrega `producto` a Filtros y elige «Salsa de tomate». Después quítalo.
4. Compara el total general y la columna «cadenas» con los números de la sección anterior.

**Qué observar:** el total general debe ser 20.644.426,64 y las regiones, las mismas del SQL (Norte 7.683.411,62, Centro 7.527.594,66, Sur 5.433.420,36). La columna de cadenas debe dar Centro 4.363.594,87, Norte 3.713.816,89 y Sur 3.190.758,06. Es la misma consulta hecha con el ratón. Si tu hoja muestra otra cifra, mira si dejó una fila de totales dentro de los datos o si guardó los números como texto.

## Pedirle el SQL a la IA y leerlo antes de confiar en él

Un asistente de inteligencia artificial (IA) escribe SQL muy bien, y por eso es tentador copiar y pegar. Pero el SQL que parece correcto y da una cifra equivocada es el peor, porque no avisa. Un ejemplo con la base del curso. Tomás le pide a un asistente: «Dame la venta por región según la ficha de clientes». El asistente propone:

```
SELECT c.region, SUM(v.venta)
FROM ventas v
JOIN clientes c ON c.cliente_id = v.cliente_id
GROUP BY c.region
ORDER BY 2 DESC;
```

Es una consulta limpia y que corre. Devuelve Norte 7.682.447,98, Centro 7.528.559,12 y Sur 5.432.893,32. Parece lo mismo que antes, pero Centro es **US$964,46 más alto** que la cifra verdadera (7.527.594,66), y el total ya no es 20.644.426,64 sino 20.643.900,42. La causa es la de siempre: la unión interna duplicó líneas de clientes con ficha repetida y descartó las de clientes sin ficha.

Cuando una IA te dé SQL, léelo con cinco preguntas, de una en una:

1. **¿De qué tabla sale?** `FROM ventas` y `FROM pedidos` cuentan cosas distintas (líneas y pedidos).
2. **¿Qué filtra?** Lee el `WHERE`: ¿el periodo, el canal y la región son los que pediste? ¿Dejó algo fuera por un filtro que no pediste?
3. **¿Qué une?** Si hay un `JOIN`, cuenta las filas antes y después. ¿Es interna o izquierda? ¿La llave es única en la tabla de al lado?
4. **¿Qué cuenta y qué suma?** `COUNT(*)` o `COUNT(DISTINCT …)`; `SUM` de una medida que se pueda sumar (un porcentaje o un precio no se suman).
5. **¿Cuadra con una cifra que ya conoces?** El total general (20.644.426,64) o un valor del tablero. Si no cuadra, no se usa.

*Diagrama: **Pedirle el SQL a la IA, leerlo y comprobarlo.** Seis pasos en una línea. Tú describes la pregunta y las tablas; la IA propone un `SELECT`; tú lo lees con cinco preguntas (tabla, filtros, unión, qué cuenta y qué suma, y si cuadra); lo ejecutas en Sqlime o en tu base; comparas el resultado con un total conocido (20.644.426,64) y decides. Una flecha de vuelta lleva del «no cuadra» al segundo paso: se le muestra a la IA la cifra que no cuadra y se corrige.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-6))

Un buen pedido a una IA incluye lo que ella no puede adivinar: los nombres de las tablas y de las columnas, qué representa cada fila (la granularidad) y el periodo. Pegarle las cabeceras y dos o tres filas de cada tabla (de datos que no sean confidenciales: los de este curso son sintéticos y públicos) suele bastar. Y pedirle que **explique la consulta línea por línea** es la mejor manera de detectar un supuesto que no compartes. El capítulo 15 vuelve sobre esto con más cuidado.

> **En la práctica.** Un patrón frecuente entre equipos de análisis, contado de forma genérica: el SQL de un informe semanal pasa de mano en mano y, un día, alguien lo corrige para «arreglar» una cifra sin avisar. Los equipos que guardan las consultas en un archivo compartido, con una nota de qué hace y de qué fecha es, pueden comparar versiones y saber cuándo y por qué cambió la cifra. Es la ventaja de SQL sobre la hoja: el texto se guarda y se compara.

La idea clave: **SQL y la tabla dinámica hacen lo mismo, filtrar, agrupar y resumir, y quien entiende una entiende la otra.**

### Pruébate

- **¿Cuál es la diferencia entre `WHERE` y `HAVING`?**
  Respuesta: `WHERE` filtra filas antes de agrupar (por ejemplo, `canal = 'cadenas'`); `HAVING` filtra grupos después de resumirlos (por ejemplo, `SUM(venta) > 6000000`). Un filtro sobre una suma solo puede ir en `HAVING`.
- **En la base del curso, ¿por qué `SELECT COUNT(*) FROM ventas` da 46.919 si hubo 19.636 pedidos?**
  Respuesta: Porque una fila de `ventas` es una línea de pedido, no un pedido. Los pedidos se cuentan con `COUNT(DISTINCT pedido_id)`.
- **Al unir `ventas` con `clientes` con `LEFT JOIN`, salen 46.938 filas en lugar de 46.919. ¿Por qué y cómo se arregla?**
  Respuesta: Porque tres clientes están dos veces en la ficha, y sus líneas de venta se copian. Se arregla quitando la repetición antes de unir (`SELECT DISTINCT * FROM clientes`).
- **¿Qué zona de la tabla dinámica corresponde al `WHERE` y cuál al `GROUP BY`?**
  Respuesta: Los Filtros corresponden al `WHERE`; las Filas y las Columnas, al `GROUP BY` (la hoja gira las columnas, SQL las entrega como filas); los Valores, a `SUM`, `COUNT` o `AVG`.
- **Una IA te da una consulta que corre y devuelve US$20.643.900,42 en total. ¿Qué haces?**
  Respuesta: Comparo con el total que ya conozco (20.644.426,64). No cuadra: reviso la unión (cuántas filas antes y después) y se lo muestro a la IA para que la corrija.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **índice** (*index*) en una base de datos y por qué hace más rápidas las consultas sobre tablas muy grandes?
   Pista: busca «database index explicación sencilla».
2. ¿Qué es **SQLite** y por qué viene dentro de tantos programas (celulares, navegadores)?
   Pista: busca «SQLite most widely deployed database».
3. ¿Qué es una **ventana** (*window function*) en SQL y qué pregunta de negocio resuelve que `GROUP BY` no puede, como el acumulado de ventas del año?
   Pista: busca «SQL window functions running total».
4. ¿Qué diferencia hay entre una base de datos **transaccional** (el ERP, el sistema de gestión de la empresa) y un **almacén de datos** (*data warehouse*) para consultar?
   Pista: busca «OLTP vs OLAP».
5. ¿Qué es la **inyección de SQL** (*SQL injection*) y por qué no se arma una consulta pegando texto que escribe un usuario?
   Pista: busca «SQL injection explicación para no técnicos».

### Para saber más

- [Sqlime: el cuaderno de SQLite en el navegador (inglés)](https://sqlime.org/) · herramienta
- [SQLite: la instrucción SELECT (inglés)](https://www.sqlite.org/lang_select.html) · referencia
- [SQLite: funciones de resumen (inglés)](https://www.sqlite.org/lang_aggfunc.html) · referencia
- [Crear una tabla dinámica en Excel (Microsoft, inglés)](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576) · referencia
- [Curso «Bases de datos»: el modelo relacional y SQL a fondo](https://aaramirez.github.io/bases-de-datos/) · curso hermano
