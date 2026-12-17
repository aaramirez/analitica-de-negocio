---
titulo: "De dónde salen los datos: tablas, filas, columnas y granularidad"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De dónde salen los datos: tablas, filas, columnas y granularidad

*Tomás Quintero ya tiene una pregunta bien formulada sobre el Sur. Ahora tiene que ir a buscar los datos, y descubre que cada sistema de Alimentos Ejemplo guarda los suyos a su manera. Este capítulo recorre de dónde salen los datos, cómo se ve una tabla bien armada y la idea que más errores evita en todo el curso: la granularidad, es decir, qué representa cada fila. Harás dos laboratorios y dos prácticas con el archivo de ventas del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html.

Con la pregunta de **Marcela Bustos** bien escrita (capítulo 1) y los cuatro tipos de análisis claros (capítulo 2), **Tomás Quintero** va a buscar los números. Sabe que son «las ventas del Sur», pero no tiene claro **dónde viven**: la facturación está en un sistema, los clientes en otro, los pedidos que toman los vendedores en la calle, en un tercero. **Camila Rojas**, gerente de control de gestión, le pregunta si ya los tiene, y Tomás responde con la frase que más repiten los analistas: «Sí, pero primero tengo que saber qué es cada fila». Este capítulo explica por qué esa frase importa tanto.

Una advertencia que vale para todo el curso: los datos son **sintéticos** y los números salen de una **muestra** (*sample*) de 1.000 clientes de Alimentos Ejemplo, un fabricante ficticio de alimentos envasados. No son los de toda la empresa (su tablero de noviembre de 2026 muestra US$8,3 millones de ventas) ni los de ninguna empresa real. Puedes bajar los archivos y repetir cada cuenta.

## El archivo de la oficina: cada sistema guarda lo suyo (ERP, CRM, facturación, tienda en línea, encuestas, hojas de cálculo sueltas)

En una oficina antigua, cada área tenía su archivador: ventas guardaba las órdenes, contabilidad las facturas y atención al cliente las cartas de reclamo. Cada uno ordenaba sus papeles a su manera, con sus propios nombres y su propio criterio. Si alguien quería saber cuánto le compró un cliente y cuántas veces reclamó, había que abrir dos archivadores y ponerse de acuerdo en cómo se llamaba el cliente.

> **Imagínalo así.** El archivo de la oficina. Cada sistema de la empresa es un archivador: guarda lo que necesita para hacer su trabajo, con su propia forma de nombrar las cosas. Analizar es abrir varios archivadores a la vez, y por eso lo primero es saber **qué guarda cada uno** y **cómo se llama allí lo que buscas**.

Estos son los archivadores de Alimentos Ejemplo, con las siglas explicadas:

- El **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) es el sistema donde se factura y se lleva el inventario. Es la fuente de las ventas «oficiales».
- El **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) es donde los vendedores anotan a sus clientes, con su región, su canal y su fecha de alta.
- La **app de preventa** es la aplicación del celular con la que los vendedores toman pedidos en la calle; esos pedidos terminan en el ERP.
- La **tienda en línea** (`alimentos-ejemplo.test`) guarda sus propios pedidos web.
- Las **encuestas** (por ejemplo, la de satisfacción que arma mercadeo) guardan opiniones.
- Las **hojas de cálculo sueltas** son listas que cada persona mantiene por su cuenta: la de un vendedor con sus clientes especiales, la de compras con precios acordados. No son un sistema, pero casi toda empresa depende de varias.

Para no abrir cada archivador cada vez, las empresas copian lo que cada sistema guarda a un solo lugar: el **almacén de datos** (*data warehouse*), una base de datos hecha para analizar, no para facturar. Ahí las ventas del ERP y los clientes del CRM quedan en tablas con las mismas definiciones, y de ahí se alimentan los tableros. El tablero «Ventas · noviembre 2026» de Tomás sale del almacén. Cómo se construye y se mantiene es del curso «Ingeniería de datos» ([capítulo 2, fuentes e ingesta](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html)); aquí interesa lo que llega a la mesa del analista.

*Diagrama: **De los archivadores al análisis.** A la izquierda, seis fuentes: el ERP (facturación e inventario), el CRM (clientes de los vendedores), la app de preventa, la tienda en línea, las encuestas y las hojas sueltas. Las cinco primeras alimentan el almacén de datos (al centro), que las junta en tablas con las mismas definiciones; las hojas sueltas llegan con una flecha punteada y naranja, porque nadie las controla y cambian sin aviso. A la derecha, lo que se hace con el almacén: el tablero de Tomás y los análisis que él arma con SQL (*Structured Query Language*, lenguaje de consulta estructurado), hoja de cálculo o Python.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-1))

Las **hojas sueltas** merecen una palabra más. No son malas (a veces tienen el único dato que existe), pero son frágiles: sin historial de cambios, sin dueño claro y con columnas que cambian de nombre cuando alguien las edita. Si un análisis depende de una, se anota en la ficha del pedido de qué hoja, de quién y de qué fecha viene.

Para los analistas, lo más práctico es que casi todo sistema sabe **exportar** a un archivo de texto con columnas separadas por comas (CSV, de *comma-separated values*, valores separados por comas), y que muchos exponen una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), una puerta por donde otro programa pide los datos. Las herramientas de **BI** (*Business Intelligence*, inteligencia de negocios), como Power BI, Looker Studio o Metabase, traen conectores para los sistemas más comunes. Para ver cómo se ve un ERP o un CRM por dentro están los cursos «Sistemas ERP» ([aquí](https://aaramirez.github.io/sistemas-erp/)) y «Sistemas CRM» ([aquí](https://aaramirez.github.io/sistemas-crm/)).

## Datos estructurados, semiestructurados y de texto libre: qué se analiza fácil y qué no

No todos los datos llegan con la misma forma, y la forma decide cuánto trabajo cuesta analizarlos:

- Los datos **estructurados** (*structured data*) caben en una tabla: filas y columnas con un significado fijo. Las ventas del ERP son así. Se suman, se filtran y se agrupan directamente.
- Los datos **semiestructurados** (*semi-structured data*) tienen campos con nombre, pero no caben en una tabla plana. Un pedido de la tienda en línea, por ejemplo, llega como un mensaje en formato **JSON** (*JavaScript Object Notation*, un texto con campos y listas anidadas) que trae dentro una lista de productos. Hay que **aplanarlo**: convertir cada producto en una fila.
- El **texto libre** (*free text* o *unstructured data*, datos no estructurados) son frases sin forma fija: un comentario de cliente, un correo de reclamo, la nota de un vendedor. Hay que leerlo o procesarlo para sacar categorías («entrega tardía», «producto dañado»).

*Diagrama: **Tres formas de los datos.** Tres columnas. Estructurados: tres líneas de una tabla con el pedido, el cliente y el producto; se suman y se agrupan directo. Semiestructurados: un pedido de la tienda en línea con una lista de productos adentro; hay que aplanarlo en una tabla antes de analizarlo. Texto libre: un comentario de un cliente sobre unas arvejas que llegaron aplastadas; hay que leerlo o procesarlo para sacar categorías. De izquierda a derecha, más trabajo previo.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-2))

Esta distinción importa por una razón práctica: **se analiza lo que se puede poner en una tabla**. Con lo semiestructurado se hace un paso previo (en Python, la biblioteca pandas trae `json_normalize` para eso). Con el texto libre se hace más, y aquí los asistentes de inteligencia artificial ayudan mucho: pueden leer cientos de comentarios y asignarles una categoría. Eso se hace con cuidado, porque la categoría que asigna se verifica con una muestra leída a mano (capítulo 15). Este curso trabaja casi todo con datos estructurados, que son la mayoría de lo que llega a la mesa de un analista de negocio.

## La tabla: una fila por cosa, una columna por característica, y una llave que identifica cada fila

La forma ideal de un dato para analizar es la **tabla** (*table*): un rectángulo donde cada **fila** (*row*) es **una cosa** (un pedido, un cliente, un producto) y cada **columna** (*column*) es **una característica** de esa cosa (la fecha, la región, el precio). La idea tiene nombre en la estadística: el estadístico Hadley Wickham la llamó *datos ordenados* (*tidy data*) y la resume en tres reglas: cada variable es una columna, cada observación es una fila y cada tipo de cosa va en su propia tabla (fuente: [Wickham, «Tidy Data», 2014](https://www.jstatsoft.org/article/view/v059i10)).

Esto es lo que se ve en el archivo de ventas del curso, `ventas-ejemplo.csv`, con tres filas del pedido P000004:

| pedido_id | fecha | cliente_id | region | canal | producto_id | cajas | precio_caja | venta |
|---|---|---|---|---|---|---|---|---|
| P000004 | 2024-12-01 | C0033 | Sur | cadenas | P01 | 19 | 37,80 | 718,20 |
| P000004 | 2024-12-01 | C0033 | Sur | cadenas | P04 | 13 | 30,60 | 397,80 |
| P000004 | 2024-12-01 | C0033 | Sur | cadenas | P05 | 13 | 49,50 | 643,50 |

(En el archivo, el punto es el separador decimal y el archivo trae además el nombre del producto y la categoría; aquí se omiten para que quepa.) Cada fila es **un producto dentro de un pedido**: el pedido P000004, del cliente C0033, tiene tres productos y por eso ocupa tres filas.

Para que la tabla sirva, cada fila tiene que poder **identificarse**: hace falta una **llave** (*key*), una columna o una combinación de columnas que no se repite. En esta tabla ninguna columna sola alcanza: el pedido aparece tres veces y el producto aparece en miles de pedidos. La llave es la **combinación** `pedido_id` + `producto_id`: nunca hay dos filas con el mismo pedido y el mismo producto (en la muestra se comprueba: 46.919 filas y ninguna repetida). Cuando una llave se repite, la tabla está rota. El archivo `clientes.csv` lo muestra: tiene 995 filas pero solo 992 clientes distintos, porque tres (C0405, C0713 y C0897) aparecen dos veces. Eso se arregla en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html).

*Diagrama: **Anatomía de una tabla de ventas.** Una tabla con tres filas del pedido P000004 y nueve columnas, coloreadas por su papel. Verde: la llave (`pedido_id` y `producto_id`, juntas), que identifica cada fila. Azul: las dimensiones (fecha, cliente, región, canal y producto), con que se agrupa y se filtra. Naranja: las medidas (cajas, precio por caja y venta), los números que se miden. Debajo, una advertencia: no toda medida se suma; el precio por caja se promedia ponderado por las cajas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-3))

## Tipos de columna: números, categorías, fechas y texto; medidas contra dimensiones

Cada columna tiene un **tipo** (*data type*), que decide qué se puede hacer con ella:

- **Números** (*numeric*): se pueden sumar, promediar y comparar: `cajas`, `venta`.
- **Categorías** (*categorical*): etiquetas que agrupan. Aunque se vean como número, no son números: `region` (Norte, Centro, Sur), `canal`, y también `cliente_id` (C0033) y `producto_id` (P01). Un código postal o un teléfono son categorías aunque se escriban con cifras; sumarlos no tiene sentido.
- **Fechas** (*dates*): se ordenan y se agrupan por mes o año. El archivo las guarda como `2024-12-01` (año-mes-día), un formato que se ordena solo, y que es el recomendado por la norma internacional ISO 8601 (de la *International Organization for Standardization*, Organización Internacional de Normalización).
- **Texto** (*text*): palabras libres, como el nombre de un cliente.

Y hay una distinción que usarás en todo el curso, entre dos papeles de una columna:

- Una **dimensión** (*dimension*) es una columna con la que se **agrupa y se filtra**: región, canal, producto, mes. Responde «¿por qué?» o «¿de quién?».
- Una **medida** (*measure*) es una columna que se **mide**, un número que se suma, se promedia o se cuenta: `cajas`, `venta`. Responde «¿cuánto?».

Con esas dos palabras se lee cualquier consulta: «la **venta** (medida) por **región** y **canal** (dimensiones)». Un tablero, una tabla dinámica y una consulta SQL son esa misma frase.

Hay una trampa. **No toda medida se suma.** Las cajas y la venta, sí: suman 475.358 cajas y US$20.644.426,64. El **precio por caja**, no: sumar los 46.919 precios da US$2.116.472,96, una cifra sin sentido. Lo correcto es un promedio **ponderado** por las cajas: la venta dividida entre las cajas, que da US$43,43 por caja. Si se promedia sin ponderar, se obtiene US$45,11, que sobrestima el precio porque trata igual una línea de 1 caja que una de 25. Lo mismo pasa con los porcentajes, los saldos y los conteos de clientes: se suman con cuidado o no se suman. La regla práctica es preguntarse: «Si junto dos filas, ¿tiene sentido sumar este número?».

## Granularidad (*grain*): ¿una fila es un pedido, una línea de pedido, un cliente o un cliente por mes?

La **granularidad** (*grain*) es lo que representa cada fila de una tabla. Es la pregunta más importante que se le hace a un dato, y la guía de modelado más conocida la llama un «contrato vinculante»: lo primero que se declara de una tabla es qué representa una fila, y todo lo demás debe ser coherente con eso (fuente: [Kimball Group, «Grain»](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/)).

Las mismas ventas de la muestra se pueden guardar con distinta granularidad:

| Una fila es… | Filas en la muestra | Qué contesta |
|---|---|---|
| una **línea de pedido** (un producto en un pedido) | 46.919 | qué producto se vende más, qué se compra junto |
| un **pedido** | 19.636 | cuánto vale un pedido típico, cuántos hubo |
| un **cliente por mes** | 8.679 | cuántos clientes compraron cada mes |
| un **cliente** | 986 | quién compra más en total |

El total vendido es el mismo en las cuatro: US$20.644.426,64. Lo que cambia es **qué puedes preguntar**. Y hay una asimetría que conviene grabar: **de una tabla fina puedes pasar a una más gruesa** (sumando), pero **de una gruesa no puedes volver a una fina**: el detalle perdido no se recupera. Por eso las empresas guardan el dato lo más fino posible y resumen después.

*Diagrama: **Cuatro granularidades de las mismas ventas.** Cuatro filas, de la más fina a la más resumida, con barras proporcionales al número de filas: línea de pedido (46.919), pedido (19.636), cliente por mes (8.679) y cliente (986). A la derecha, lo que contesta cada una: qué producto se vende y qué se compra junto, cuánto vale un pedido típico, cuántos clientes compraron cada mes, quién compra más en total. Una flecha avisa que, al resumir, se pierde detalle y no se recupera.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-4))

La granularidad también explica diferencias que parecen contradicciones. En el [capítulo 6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html) verás que, por cliente, la venta media (US$20.937,55) está muy lejos de la mediana (US$2.125,65), pero por línea de pedido casi coinciden (US$440,00 y US$408,24). Es la misma venta, vista con otra fila.

El primer laboratorio es justo esto: eliges la granularidad y ves cuántas filas tiene la tabla, cómo se ve y qué preguntas puedes contestar.

> **Laboratorio interactivo: Cambia la granularidad**
>
> Elige una de las cuatro granularidades de las ventas de Alimentos Ejemplo (línea de pedido, pedido, cliente por mes o cliente). El laboratorio te muestra cuántas filas tiene, tres filas de ejemplo y seis preguntas con una marca de si esa tabla las puede contestar (y con qué respuesta) o si ya perdió el detalle que hace falta. Empieza por la línea de pedido y ve subiendo: observa cuándo desaparece cada pregunta.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-lab-1

**Con qué se hace.** Pasar de una granularidad a otra es un `GROUP BY` en SQL (capítulo 5), una tabla dinámica en la hoja de cálculo o un `groupby` en Python con pandas. Para saber la granularidad de una tabla que te entregan, se pide a quien la hizo, se mira el nombre de la llave y se **cuenta**: filas contra valores distintos de la llave.

### Práctica (en el navegador): Descarga el archivo de ventas y descubre qué es una fila

No necesitas instalar nada. Descarga [`ventas-ejemplo.csv`](https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.csv) (clic derecho y «guardar enlace como», o ábrelo y guárdalo) y ábrelo con un editor de texto (el Bloc de notas sirve) y después con la hoja de cálculo que tengas (Excel, LibreOffice Calc o Google Sheets). Si en la hoja todo aparece en una sola columna, usa la opción de importar un texto o CSV (en Excel, «Datos» y «Desde texto/CSV») y elige la coma como separador.

1. En el editor de texto, mira las primeras cinco líneas. ¿Cómo se separan las columnas?
2. En la hoja, mira la fila 1 (los nombres de las columnas) y las filas del pedido `P000004`.
3. Anota qué representa cada fila y cuál columna, o qué combinación, la identifica.
4. Clasifica cada columna como medida o dimensión.
5. Cuenta las filas de datos (selecciona la columna `pedido_id`: la barra inferior de la hoja las cuenta) y cuenta cuántos `pedido_id` distintos hay (en Google Sheets, `=COUNTUNIQUE(A2:A46920)` si `pedido_id` está en la columna A; en Excel y LibreOffice, una tabla dinámica o la herramienta «Quitar duplicados» sobre una copia de la columna).

**Qué observar:** cada fila es una línea de pedido, y el pedido `P000004` ocupa tres. La llave es `pedido_id` junto con `producto_id`. Las dimensiones son fecha, cliente, región, canal y producto; las medidas, cajas, precio por caja y venta. Debe haber 46.919 filas de datos y 19.636 pedidos distintos: en promedio, 2,39 líneas por pedido.

## El error clásico de la granularidad: sumar lo que ya estaba sumado y contar dos veces

Hay un error que aparece en casi todo equipo y que no avisa: el **doble conteo** (*double counting*). Sucede cuando se combinan dos tablas de distinta granularidad y un número que pertenece a una fila gruesa queda repetido en varias filas finas.

El ejemplo con los datos del curso: el archivo `pedidos.csv` tiene una fila por pedido, con su `total`. Si alguien pega ese total a cada línea del pedido (para tener «todo en una tabla») y después suma la columna, **cada pedido se suma una vez por línea**. El pedido P000004 vale US$1.759,50 y tiene tres líneas: la suma da US$5.278,50, tres veces lo real. En toda la muestra, sumar ese total sobre las 46.919 líneas da **US$59.604.761,14** en lugar de los **US$20.644.426,64** reales: 2,89 veces lo real. Ese 2,89 es el número de líneas por pedido promediado según el valor de cada pedido (el promedio simple es 2,39 líneas). Nadie ve el error en el tablero: las cifras se ven «grandes», no «mal».

*Diagrama: **El doble conteo.** A la izquierda, el pedido P000004 con sus tres líneas (718,20; 397,80; 643,50) y, al lado, el total del pedido, 1.759,50, repetido tres veces. Sumar la venta de cada línea da 1.759,50, correcto; sumar el total repetido da 5.278,50, tres veces lo real. A la derecha, el mismo error en toda la muestra: 20.644.426,64 reales contra 59.604.761,14 si se suma el total del pedido sobre las líneas, 2,89 veces más. Abajo, la pregunta que lo evita: qué representa cada fila y a cuál pertenece esta columna.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-5))

El mismo error aparece de otras formas:

- **Contar filas en lugar de cosas.** Con una fila por línea, `COUNT(*)` cuenta líneas, no pedidos. Para contar pedidos hay que contar los **distintos**: 19.636, no 46.919. Pasa igual con los clientes.
- **Unir con una llave repetida.** Si se une `pedidos.csv` con `clientes.csv` y la ficha de un cliente aparece dos veces, sus pedidos se duplican. Con los tres clientes repetidos de la muestra, la unión da 19.646 filas en lugar de 19.636 y la suma de los totales sube US$2.144,08 (de 20.644.426,64 a 20.646.570,72). Es un error pequeño que se ve gracias a que sabemos el resultado, y que se capta contando filas antes y después de unir (capítulo 4).
- **Sumar lo que no se suma.** Sumar saldos de cada mes (un saldo es una foto, no un flujo) o promedios de promedios.

La defensa tiene dos pasos. Antes de calcular: **di en una frase qué es cada fila** de cada tabla. Después de calcular: **compara con un total que ya conozcas** (el que muestra el sistema de origen) y que cuadre. El segundo laboratorio te deja provocar el error y verlo crecer.

> **Laboratorio interactivo: Detecta el doble conteo**
>
> Con cuatro pedidos reales de la muestra, elige qué es una fila (una línea o un pedido), qué columna sumas (la venta de la línea o el total del pedido, que está repetido) y qué cuentas (filas o pedidos distintos). Arriba ves la tabla, con los totales repetidos resaltados; abajo, tu suma contra la correcta, y tu conteo contra el de pedidos reales. Mueve el deslizador para incluir más pedidos y ver cómo crece el error. El botón final muestra el efecto en las 46.919 líneas de toda la muestra.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-lab-2

### Práctica (en el navegador): Cuenta las filas de cada granularidad con Python

Esta práctica tiene código; si no programas, lee el primer párrafo y salta al siguiente apartado. Abre la [consola de Pyodide](https://pyodide.org/en/stable/console.html) (gratuita y sin registro) y pega el bloque. Cómo se usa la consola, paso a paso, se explica en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html).

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
ped = pd.read_csv(open_url(URL + "pedidos.csv"))
print(len(df), df.pedido_id.nunique(), df.cliente_id.nunique())
df["mes"] = df.fecha.str[:7]
print(df.groupby(["cliente_id", "mes"]).ngroups)
print(df.duplicated(["pedido_id", "producto_id"]).any())
print(round(df.venta.sum(), 2))
j = df.merge(ped[["pedido_id", "total"]], on="pedido_id")
print(round(j.total.sum(), 2))
print(round(df.venta.sum() / df.cajas.sum(), 2), round(df.precio_caja.mean(), 2))
```

**Qué observar:** el primer `print` da 46919, 19636 y 986: líneas, pedidos y clientes. El segundo, 8679: las filas de cliente por mes. El tercero da `False`: no hay dos filas con el mismo pedido y el mismo producto, así que esa pareja es una llave. La venta suma 20644426.64 (con punto decimal) y, al unirle el total del pedido a cada línea, la suma da 59604761.14, el doble conteo. La última línea da 43.43 (precio ponderado) contra 45.11 (promedio simple).

## Datos propios, de terceros y abiertos: cuáles se pueden usar y con qué permiso

Hasta ahora todos los datos eran de la empresa. Pero se analiza con tres orígenes, y cada uno tiene reglas distintas:

- Los **datos propios** (*first-party data*) los genera la empresa con sus sistemas: las ventas del ERP, los clientes del CRM, los pedidos de la tienda en línea. Son los que más se usan y los más fáciles de conseguir, pero **si describen personas** (los clientes de la tienda en línea son personas naturales; los dueños de tiendas de barrio también pueden serlo) se recogieron con un fin concreto, y usarlos para otro puede necesitar permiso.
- Los **datos de terceros** (*third-party data*) los entrega otra empresa: un estudio de mercado comprado, una base de un proveedor de datos, información de un distribuidor. Se usan bajo un **contrato** que dice para qué se pueden usar, por cuánto tiempo y si se pueden mezclar con otros datos. Se lee antes de usarlos.
- Los **datos abiertos** (*open data*) los publican gobiernos e instituciones para que cualquiera los use: estadísticas de institutos de estadística, datos de precios o de población. La idea de «abierto» tiene una definición precisa: se pueden usar, modificar y compartir con una licencia que lo permite y, normalmente, citando la fuente (fuente: [Open Definition](https://opendefinition.org/)). Cada conjunto tiene su licencia; se mira.

*Diagrama: **Tres orígenes de los datos.** Tres tarjetas. Propios: los que genera la empresa (ventas del ERP, clientes del CRM, pedidos de la tienda en línea); antes de usarlos, revisar si contienen datos personales y para qué se recogieron. De terceros: los que entrega otra empresa (una base de un proveedor, un estudio de mercado comprado); revisar el contrato, qué uso permite y hasta cuándo. Abiertos: los que se publican para todos (estadísticas de institutos o del gobierno); revisar la licencia y citar la fuente. Abajo: en los tres casos, la pregunta es si hay permiso para usar el dato con ese fin.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html#03-diagrama-6))

Una pregunta práctica que conviene hacerse siempre: **¿hay permiso para usar este dato con este fin?** Cuando los datos describen personas, la respuesta toca la ley de protección de datos de cada país y las políticas de la empresa. Eso es tema del curso «Protección de datos» ([temario](https://aaramirez.github.io/proteccion-de-datos/temario.html)), y en el [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html) se vuelve sobre él. Y para saber **qué significa** una columna, de dónde viene y quién la mantiene, las empresas usan un **catálogo de datos** (un inventario con la definición de cada dato); eso lo explica el curso «Ciclo de vida y gobierno del dato» ([capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html)).

> **En la práctica.** Antes de analizar, Tomás hace una lista de cinco renglones para cada tabla que va a usar y la pega en la ficha del pedido: **de qué sistema sale** (ERP, CRM, hoja suelta), **cuándo se extrajo** (la muestra del curso llega hasta el 30 de noviembre de 2026), **qué es una fila**, **cuál es la llave** y **quién es la persona a quien preguntar** si algo no cuadra. La lista toma cinco minutos y evita semanas de discusión. Con un asistente de inteligencia artificial puedes pedirle que te haga estas cinco preguntas sobre una tabla nueva y revisar lo que responde con un conteo propio.

La idea clave: **Antes de calcular nada, di en una frase qué representa cada fila: la mayoría de los errores de un análisis nacen de no saberlo.**

### Pruébate

- **¿Qué es la granularidad de una tabla?**
  Respuesta: Lo que representa cada fila. En `ventas-ejemplo.csv` es una línea de pedido: un producto dentro de un pedido.
- **¿Por qué ninguna columna sola es la llave de `ventas-ejemplo.csv`?**
  Respuesta: Porque el pedido aparece en varias filas (una por producto) y el producto aparece en miles de pedidos. La llave es la pareja `pedido_id` y `producto_id`, que no se repite.
- **¿Por qué no se puede sumar el precio por caja?**
  Respuesta: Porque es una medida que no se suma: sumarla da una cifra sin sentido. Se promedia ponderado por las cajas: la venta dividida entre las cajas (US$43,43, no el promedio simple de US$45,11).
- **Una tabla tiene una fila por cliente. ¿Se puede saber cuántos pedidos hubo en noviembre de 2026 con ella?**
  Respuesta: No, porque se perdió el mes (y el pedido). De una tabla fina se pasa a una gruesa, pero de una gruesa no se vuelve a una fina.
- **¿Por qué sumar el total del pedido sobre las líneas infla el resultado?**
  Respuesta: Porque el total pertenece al pedido y se repite en cada línea; cada pedido se suma una vez por línea. En la muestra da US$59.604.761,14 en lugar de US$20.644.426,64.
- **¿Qué se revisa antes de usar datos de un tercero?**
  Respuesta: El contrato: para qué se pueden usar, por cuánto tiempo y si se pueden combinar con otros datos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **lago de datos** (*data lake*) y en qué se diferencia del almacén de datos?
   Pista: busca «data lake vs data warehouse».
2. ¿Qué es un **esquema de estrella** (*star schema*) y cómo se relaciona con las medidas y las dimensiones?
   Pista: busca «star schema hechos y dimensiones».
3. ¿Qué diferencia hay entre una **base de datos transaccional** y un **almacén de datos**, y por qué no se analiza directamente en la primera?
   Pista: busca «OLTP vs OLAP».
4. ¿Qué es el formato **Parquet** y por qué pesa menos y se lee más rápido que un CSV?
   Pista: busca «Parquet vs CSV».
5. ¿Qué licencias abiertas existen (por ejemplo, Creative Commons y ODbL) y qué obligaciones tiene quien usa los datos?
   Pista: busca «licencias de datos abiertos comparación».

### Para saber más

- [Hadley Wickham, «Tidy Data», Journal of Statistical Software, 2014 (inglés)](https://www.jstatsoft.org/article/view/v059i10) · artículo
- [Kimball Group: «Grain» (inglés)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/) · referencia
- [Open Definition: qué significa «abierto» (inglés)](https://opendefinition.org/) · referencia
- [«Ingeniería de datos», capítulo 2: fuentes e ingesta](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html) · curso hermano
- [«Bases de datos», capítulo 2: el modelo relacional](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html) · curso hermano
