---
titulo: "Unir tablas, limpiar datos y tratar los datos faltantes"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Unir tablas, limpiar datos y tratar los datos faltantes

*Camila Rojas le pide a Tomás Quintero la venta por región «según la ficha de clientes del CRM (*Customer Relationship Management*, el sistema de relación con clientes)». Tomás une los pedidos con la ficha y el total sube US$2.144,08 sin que nadie haya vendido nada más. Este capítulo explica por qué pasa y cómo evitarlo: los tipos de unión, lo que sale mal al unir, la limpieza de lo que viene sucio, los valores atípicos y los datos que faltan. Hace tres laboratorios y es el único del curso que explica, paso a paso, cómo usar la consola de Python en el navegador con los datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (una empresa ficticia), quiere la venta por región y por canal «según la ficha de clientes del CRM», no según lo que escribió el vendedor en cada pedido. **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI), tiene la tabla de pedidos del ERP (*Enterprise Resource Planning*, el sistema de gestión de la empresa) y la ficha de clientes del CRM. Las junta, suma y le manda la cifra. Camila la compara con la que ya tenía y no coincide: el total de pedidos de la muestra del curso es de US$20.644.426,64 y, después de unir, Tomás tiene US$20.646.570,72. Son US$2.144,08 que no existen. Nadie se equivocó al sumar: la unión duplicó pedidos. Este capítulo es el de los datos que **no cuadran**: cómo se unen sin romperlos, cómo se limpian y qué se hace con lo que falta.

Antes de seguir, dos repasos. En el [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html) viste que cada tabla debe tener una **llave** (una columna que identifica cada fila) y una **granularidad** (qué representa cada fila). Aquí usas las dos para unir. Y en el [capítulo 5](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html) verás la misma unión escrita en SQL (*Structured Query Language*, lenguaje de consulta estructurado).

*Aviso sobre los datos de este capítulo: son sintéticos. Todas las cifras son de la muestra de 1.000 clientes del curso, no de la empresa completa.*

## El cruce de listas: unir pedidos con clientes por una llave común

Imagina una escuela con dos listas. La primera, la de notas, dice «número de lista 14: 8,5». La segunda, la de datos de las familias, dice «número de lista 14: Camila, teléfono…». Ninguna de las dos sirve sola para llamar a la familia de quien sacó 8,5. Hay que **cruzarlas**: tomar el número de lista de cada nota, buscarlo en la otra lista y pegar los datos de la familia al lado.

> **Imagínalo así.** Las dos listas de la escuela. La **unión** (*join*) es cruzar dos tablas por una columna que las dos comparten, la **llave** (*key*). Para cada fila de la primera tabla se busca en la segunda la fila con la misma llave y se pegan las columnas. El número de lista es la llave: sin él, las listas no se pueden cruzar.

En Alimentos Ejemplo, la tabla `pedidos` (19.636 filas, una por pedido) trae `pedido_id`, `fecha`, `cliente_id`, `lineas`, `cajas` y `total`. La tabla `clientes` (la ficha del CRM, 995 filas) trae `cliente_id`, `nombre`, `region`, `canal` y `fecha_alta`. La llave común es `cliente_id`. Después de unirlas, cada pedido tiene al lado el nombre, la región y el canal del cliente, y por fin se puede sumar el total por región de la ficha.

*Diagrama: **El cruce de listas.** A la izquierda, cuatro filas de la tabla de pedidos; a la derecha, cuatro filas de la ficha de clientes. Una línea une cada pedido con la ficha que tiene el mismo `cliente_id`. El pedido del cliente C0916 no encuentra ficha, y la ficha de C0148 no encuentra pedidos. Abajo, la tabla resultante: cada pedido con el nombre y la región pegados. Las filas que no tienen pareja son justo las que el tipo de unión decide conservar o dejar fuera.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-1))

La unión es el paso en que la mayoría de los análisis se estropea en silencio. Una tabla mal unida no marca error: da una cifra distinta, con el mismo formato, que se parece a la buena.

## Tipos de unión (*join*): interna, izquierda y completa, con un dibujo de dos círculos para cada una

Si cada tabla es un círculo (el conjunto de sus llaves), las llaves que están en las dos tablas forman la zona de en medio, donde los círculos se tocan. Lo que cambia entre un tipo de unión y otro es **qué zonas se conservan**.

- **Unión interna** (*inner join*): solo la zona de en medio. Quedan los pedidos que tienen ficha, y las fichas que tienen pedidos. Lo demás se descarta.
- **Unión izquierda** (*left join*): todo el círculo de la izquierda (los pedidos) y, de la derecha, solo lo que le corresponde. Los pedidos sin ficha se conservan, con las columnas de la ficha vacías. Es la que más se usa: «quiero todos mis pedidos, y las fichas que existan».
- **Unión completa** (*full outer join*): los dos círculos enteros. Se conservan los pedidos sin ficha y también las fichas sin pedidos, con vacíos de un lado o del otro.

Existe también la unión derecha (*right join*), que es la izquierda con las tablas en el otro orden, y por eso casi no se usa.

Con los datos del curso, las tres uniones dan números distintos con las mismas dos tablas:

| Tipo de unión | Filas del resultado | Qué conserva |
|---|---|---|
| Interna | 19.632 | Pedidos con ficha |
| Izquierda | 19.646 | Todos los pedidos (19.636) y 10 filas más por fichas repetidas |
| Completa | 19.660 | Lo anterior, más 14 fichas sin pedidos |

*Diagrama: **Los tres tipos de unión, con dos círculos cada una.** El círculo izquierdo son los pedidos y el derecho, la ficha de clientes. En la unión interna se pinta solo la zona de en medio (19.632 filas). En la izquierda se pinta todo el círculo de los pedidos (19.646 filas, incluidos 14 pedidos sin ficha y 10 filas de más por fichas repetidas). En la completa se pintan los dos círculos (19.660 filas, con 14 fichas sin pedidos). Bajo cada dibujo, el nombre en pandas y en SQL.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-2))

Los tres números salen de las mismas tablas y ninguno es «el correcto» en sí mismo: **depende de la pregunta**. Para el total de ventas, la unión izquierda no pierde pedidos; para saber qué clientes no compraron nada, la completa muestra las fichas sin pedidos. Elegir bien es pensar primero qué filas no te puedes permitir perder.

> **Laboratorio interactivo: Une dos tablas**
>
> Pedidos y fichas en miniatura: cinco pedidos y cinco filas de ficha (cuatro clientes, con C03 repetido), un pedido sin ficha (C09) y una ficha sin pedidos (C04). Elige el tipo de unión (interna, izquierda o completa) y mira qué filas se conservan, cuáles se pierden y cuáles se duplican. Marca la casilla para quitar la ficha repetida antes de unir y compara el total con el verdadero (550). La lectura te da, además, las filas y el total de la unión con las tablas reales del curso.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-lab-1

## Qué sale mal al unir: llaves repetidas, llaves que no coinciden y filas que se multiplican

En la unión del laboratorio salieron tres problemas. Son los tres que casi siempre aparecen, y conviene reconocerlos por separado.

**1. La llave se repite en la tabla de al lado: las filas se multiplican.** En la ficha del CRM hay 995 filas pero solo 992 clientes distintos: C0405, C0713 y C0897 están dos veces. Cada pedido de esos tres clientes (10 en total) aparece dos veces después de unir. Por eso la unión izquierda da 19.646 filas y no 19.636, y por eso el total sube US$2.144,08. Es la **explosión de filas** (*row explosion*): la causa más frecuente de una cifra inflada.

**2. La llave no coincide: aparecen vacíos.** Hay ocho clientes (C0916, C0917, C0930, C0931 y C0942 a C0945) que compraron en la tienda en línea y no tienen ficha en el CRM: son 14 pedidos. Con una unión izquierda, esos pedidos se conservan con el nombre y la región **vacíos**; con una interna, desaparecen y el total baja. En los dos casos el número está mal sin avisar.

**3. La llave se escribe distinto en cada sistema.** `C0405`, `c0405` y `C0405 ` (con un espacio al final) parecen el mismo cliente para una persona y son tres para la máquina. No pasa en los datos del curso, pero en las empresas reales es de lo más común: el ERP guarda ceros a la izquierda y el CRM no, o uno escribe el número de cédula con puntos y el otro sin ellos. La cura es la limpieza de la sección siguiente, antes de unir.

*Diagrama: **Tres cosas que salen mal al unir.** Tres tarjetas. La primera, llave repetida: la ficha de C0405 está dos veces, el pedido se copia y el total se infla. La segunda, llave que no coincide: el pedido de C0916 no tiene ficha, y según el tipo de unión sale con vacíos o desaparece. La tercera, llave escrita distinto: `C0405` y `c0405 ` no se reconocen. Debajo de cada tarjeta, la comprobación que lo detecta.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-3))

La defensa es siempre la misma y cabe en una regla: **antes de unir, sabes cuántas filas esperas; después de unir, las cuentas**. Con una unión izquierda donde cada pedido debe tener a lo sumo una ficha, el resultado debe tener exactamente tantas filas como pedidos. Si tiene más, hay llaves repetidas. Si hay vacíos, hay llaves que no coinciden. Y si el total cambió, algo se duplicó o se perdió.

Las herramientas ayudan a comprobarlo. Cada una lo dice a su manera, y todas son ejemplos del mercado:

- **Hoja de cálculo:** las funciones de búsqueda (`BUSCARV` en Excel y en Google Sheets, `VLOOKUP` en inglés) hacen una unión izquierda; devuelven el primer resultado y callan los repetidos, así que **no avisan** de la fila de más.
- **SQL:** `JOIN` (capítulo 5) hace la unión que le pidas. Es tuya la tarea de contar antes y después.
- **Python con pandas:** `merge` admite `validate="many_to_one"` («muchos pedidos por cliente, una ficha por cliente») y se detiene con un error si la ficha tiene llaves repetidas, y `indicator=True` marca de dónde viene cada fila.
- **Herramientas de BI** como Power BI o Looker Studio: unen tablas con una relación o una combinación de datos, y el mismo cuidado aplica: la llave debe ser única en el lado «uno».

### Práctica (en el navegador): Une pedidos y clientes en la consola de Python de tu navegador (Pyodide)

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* **Pyodide** es Python que corre dentro de tu navegador, sin instalar nada. Su consola pública es gratuita y no pide registro. Cargas los datos del curso desde su dirección en internet, los unes con `pandas` (la biblioteca de Python para tablas) y comparas las filas. Este es el paso a paso de la consola que usarán todos los demás capítulos del curso.

**Paso 1.** Abre [pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html). La primera vez tarda unos segundos en cargar. Cuando veas el símbolo `>>>` al final de la pantalla, está lista. Es una línea de órdenes: escribes una instrucción, pulsas Entrar y responde. Tu trabajo vive en esa pestaña: si la recargas, empiezas de cero.

**Paso 2.** Copia la línea siguiente con su botón «Copiar» y pégala en la consola (haz clic en la zona negra antes, para que el cursor esté ahí). `import` trae una biblioteca; `pandas` se descarga la primera vez, así que verás mensajes de carga. Pulsa Entrar.

```
import pandas as pd
```

**Paso 3.** Pega la línea que sigue. Trae `open_url`, la función de Pyodide que lee un archivo de una dirección web (la consola no tiene carpetas de tu computador, pero sí acceso a internet).

```
from pyodide.http import open_url
```

**Paso 4.** Guarda la dirección de los datos del curso en un nombre corto, `URL`. Cada `=` guarda un valor en un nombre; no muestra nada.

```
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
```

**Paso 5.** Carga las dos tablas. `pd.read_csv` lee un archivo CSV (texto con columnas separadas por comas) y lo convierte en una tabla de pandas, un **DataFrame**. Cada una queda guardada en su nombre.

```
pedidos = pd.read_csv(open_url(URL + "pedidos.csv"))
clientes = pd.read_csv(open_url(URL + "clientes.csv"))
```

**Paso 6.** Pregunta cuántas filas tiene cada una. La consola escribe el resultado de lo último que pidas, sin necesidad de `print`.

```
len(pedidos)
len(clientes)
```

**Paso 7.** Cuenta las fichas distintas y mira las repetidas. `duplicated(keep=False)` marca todas las filas cuyo `cliente_id` aparece más de una vez.

```
clientes["cliente_id"].nunique()
clientes[clientes["cliente_id"].duplicated(keep=False)]
```

**Paso 8.** Haz las tres uniones. `on="cliente_id"` es la llave; `how` es el tipo. Después cuenta las filas de cada una.

```
interna = pedidos.merge(clientes, on="cliente_id", how="inner")
izquierda = pedidos.merge(clientes, on="cliente_id", how="left")
completa = pedidos.merge(clientes, on="cliente_id", how="outer")
len(interna)
len(izquierda)
len(completa)
```

**Paso 9.** Busca los vacíos y el efecto en el total. `isna()` marca los vacíos y `sum()` los cuenta.

```
izquierda["nombre"].isna().sum()
pedidos["total"].sum()
izquierda["total"].sum()
```

**Paso 10.** Repara: deja una sola fila por cliente con `drop_duplicates`, une de nuevo y pide a pandas que **verifique** que la ficha no tenga llaves repetidas (`validate`).

```
unicos = clientes.drop_duplicates("cliente_id")
ok = pedidos.merge(unicos, on="cliente_id", how="left", validate="many_to_one")
len(ok)
ok["total"].sum()
```

**Paso 11.** Prueba la verificación sobre la ficha original: la consola debe negarse y explicar por qué.

```
pedidos.merge(clientes, on="cliente_id", validate="many_to_one")
```

**Qué observar:** `len(pedidos)` da 19636 y `len(clientes)`, 995, pero `nunique()` da 992: tres fichas repetidas (C0405, C0713 y C0897). Las uniones dan 19632 filas la interna, 19646 la izquierda y 19660 la completa, es decir, ninguna es igual a 19636. `isna().sum()` da 14: pedidos sin ficha. El total de pedidos es 20644426.64 y el de la unión izquierda, 20646570.72, unos 2.144 más. Tras quitar la repetición, `ok` tiene 19636 filas, el total vuelve a 20644426.64 y los 14 vacíos siguen ahí (no se arreglan quitando duplicados: son pedidos sin ficha). La última línea falla con `MergeError: Merge keys are not unique in right dataset; not a many-to-one merge`: justo el aviso que quería la regla del capítulo. Si un resultado aparece como `np.int64(14)` y no como `14`, es el mismo número con otro formato. Los números se muestran con punto decimal y sin separador de miles porque así los escribe Python.

Dos cosas más sobre la consola, porque el resto del curso las da por sabidas. Pega cada bloque (de una a pocas líneas, como los de cada paso) y espera la respuesta antes del siguiente; si te equivocas al escribir, usa la flecha hacia arriba para traer la línea anterior y corrígela. Y si la consola dice `NameError: name 'pedidos' is not defined`, es que recargaste la pestaña y perdiste lo cargado: vuelve a pegar las líneas 2 a 5.

*Diagrama: **Cómo se usa la consola de Pyodide con los datos del curso.** Cinco pasos de arriba hacia abajo. 1: abrir pyodide.org/en/stable/console.html y esperar el símbolo `>>>`. 2: pegar `import pandas as pd` y `from pyodide.http import open_url`. 3: guardar la dirección con `URL = ...`. 4: cargar cada tabla con `pd.read_csv(open_url(URL + "archivo.csv"))`. 5: preguntar (`len`, `merge`, `describe`) y leer la respuesta. A la derecha, el aviso de que recargar la pestaña borra lo cargado.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-6))

## Limpiar (*data cleaning*): duplicados, mayúsculas y espacios, fechas en varios formatos, unidades mezcladas y valores imposibles

La **limpieza de datos** (*data cleaning*) es arreglar lo que está mal escrito o mal registrado para que se pueda sumar, contar y unir. No significa embellecer: significa que dos cosas iguales se escriban igual. Las cinco suciedades más comunes son:

1. **Duplicados:** la misma fila dos veces (un pedido que se cargó dos veces del ERP al almacén de datos).
2. **Mayúsculas y espacios:** `Norte`, `norte`, `NORTE` y `Norte ` son cuatro regiones para la máquina. Un `GROUP BY` o una tabla dinámica las separa en cuatro filas.
3. **Fechas en varios formatos:** `2026-11-03` y `03/11/2026` conviven. Peor: `03/11/2026` es 3 de noviembre o 11 de marzo según el país. Ordenadas como texto, no quedan en orden de calendario.
4. **Unidades mezcladas:** cajas y unidades, dólares y pesos, kilos y gramos en una misma columna.
5. **Valores imposibles:** un precio de 5.000.000 dólares por caja, una cantidad negativa, una fecha de 2062.

La imagen que ayuda es la de lavar la ropa antes de plancharla: la limpieza es un paso previo, aburrido y obligatorio, y un error aquí arruina todo lo de después. Se ordena como una línea de lavado, un paso por tipo de suciedad.

*Diagrama: **La limpieza como línea de pasos.** De izquierda a derecha y en dos filas: mirar la tabla (filas, columnas, vacíos), quitar duplicados, unificar el texto (mayúsculas y espacios), unificar las fechas, unificar las unidades y revisar los valores imposibles. Bajo cada paso, un ejemplo antes y después: `Norte ` pasa a `Norte`, `03/11/2026` pasa a `2026-11-03`, `5000000` pasa a `50,00`. Al final, un paso aparte: anotar lo que se hizo.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-4))

Cada paso tiene su herramienta a mano. En la **hoja de cálculo**: «Quitar duplicados», `ESPACIOS` (`TRIM` en inglés) y `MAYUSC`. En **SQL**: `DISTINCT`, `TRIM` y `UPPER`. En **pandas**: `drop_duplicates()`, `.str.strip()` y `pd.to_datetime()`. En **Power Query** (el editor de transformaciones de Excel y de Power BI, [descripción de Microsoft](https://learn.microsoft.com/en-us/power-query/power-query-what-is-power-query)): botones para cada una y, además, un registro de los pasos. Y **OpenRefine**, un programa gratuito de código abierto ([sitio oficial](https://openrefine.org/)), junta valores que se escriben distinto, como `Abarrotes La Paz` y `Abarrotes la paz.`.

Una observación sobre los datos del curso. Las tablas de ventas, pedidos y clientes del curso vienen **sin duplicados ni vacíos** dentro de cada tabla: las únicas fallas están en las llaves, y ya las viste. Para practicar los demás arreglos, el laboratorio usa una tabla de diez líneas de pedido preparada con estas suciedades. Están inventadas, y por eso las cifras de ese laboratorio no son las de la muestra.

> **Laboratorio interactivo: Limpiador de datos**
>
> Diez líneas de pedido con cuatro problemas: una fila repetida, regiones escritas de cuatro maneras, fechas en dos formatos y un precio de 5.000.000 dólares por caja. Aplica los arreglos en el orden que quieras, uno por uno, y mira cómo cambian las filas, las regiones distintas, la venta total y el precio medio. Un solo precio imposible lleva la venta total a cien millones: fíjate en cuánto pesa.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-lab-2

El precio de 5.000.000 se corrige y no se borra: la lista de precios de la fila dice 50,00 y el error fue de dedo. La regla es **corregir cuando sabes el valor correcto** y, si no lo sabes, marcar la fila, no inventar. Un valor imposible que no se puede corregir se convierte en un vacío, y los vacíos tienen su sección más abajo.

## Valores atípicos (*outliers*): errores que se corrigen y casos reales que se conservan

Un **valor atípico** (*outlier*) es un dato que se aleja mucho del resto. El 5.000.000 es atípico, y el cliente C0020 de la muestra, que compró US$353.534,80 en dos años cuando la mediana de los clientes es de US$2.125,65, también lo es. La diferencia entre los dos es la pregunta de esta sección: **uno es un error y el otro es real**.

Tres preguntas ayudan a separarlos, en este orden:

1. **¿Es posible?** Un precio de 5.000.000 dólares por una caja de galletas no lo es; un cliente grande que compra mucho, sí. Los imposibles se corrigen o se marcan.
2. **¿Se puede explicar?** C0020 es una cadena de supermercados; las cadenas compran muchas cajas por pedido, todos los meses, desde hace dos años. Si el patrón se repite y tiene causa, es un caso real.
3. **¿Cambia la decisión?** Si el valor se saca y la conclusión no cambia, da igual. Si cambia, hay que decidirlo con quien conoce el negocio y **dejar escrito** qué se hizo.

La regla que sirve en el negocio es esta: **los errores se corrigen, los casos reales se conservan y los dudosos se marcan y se muestran con y sin ellos**. Borrar un atípico «porque estorba» es la forma más fácil de hacer que un análisis dé la respuesta que uno quería. Cuando los atípicos son la parte más valiosa del negocio (las pocas cadenas que hacen buena parte de la venta), borrarlos es borrar el negocio. El capítulo 6 muestra con números cómo cada medida (media, *mean*; mediana, *median*; desviación estándar, *standard deviation*) reacciona a un atípico, y en el capítulo 9 verás que ese 10 % de clientes que hacen el 80 % de la venta es justo lo que más importa.

## Datos faltantes (*missing data*): por qué faltan, cuándo se descartan, cuándo se rellenan y cuándo se deja el vacío a propósito

Un **dato faltante** (*missing data*) es una celda vacía donde debería haber un valor. Lo primero no es qué hacer con él, sino **por qué falta**, porque de eso depende todo. Hay tres razones, y se entienden con un ejemplo de la vida diaria: la encuesta de satisfacción que no todos contestan.

- **Falta por azar.** El cliente se distrajo, la conexión se cortó. Los que no contestaron se parecen a los que sí. Descartarlos solo hace la muestra más chica.
- **Falta por una razón visible en otras columnas.** Los clientes en línea contestan menos que los de cadenas. Si lo sabes, puedes ajustar mirando por canal.
- **Falta por la razón del propio valor.** Los clientes más enojados no contestan. Aquí está la trampa: lo que falta es justo lo que más cambiaría la conclusión, y ningún relleno lo recupera.

> **Imagínalo así.** La encuesta sin contestar. Si de diez clientes solo contestan los contentos, el promedio de satisfacción sale alto y es falso. Rellenar las respuestas faltantes con el promedio de los que contestaron no arregla nada: reparte la opinión de los contentos entre los que callaron.

Con eso hay cuatro caminos, y ninguno es «el mejor»:

- **Descartar** las filas con vacíos (en pandas, `dropna()`). Sirve cuando faltan pocas y por azar. Si falta mucho, deja la muestra chica; si falta por una razón, la deja sesgada.
- **Rellenar con un valor típico**, como la media o la mediana de los que sí tienen dato (`fillna()`). Es rápido y conserva las filas, pero **achata** la variación (todos los rellenos son iguales) y, si los vacíos no eran al azar, repite el error.
- **Rellenar con un valor calculado de otras columnas** (por ejemplo, el pedido medio de su canal). Es más cuidadoso y va más allá de este curso; se estudia a fondo en los cursos «Ciencia de datos» y [«Aprendizaje estadístico»](https://aaramirez.github.io/aprendizaje-estadistico/).
- **Dejar el vacío a propósito**, y contarlo. Hay vacíos que son información: «fecha de baja» vacía quiere decir que el cliente sigue activo, y un precio vacío puede significar «sin cotizar». Llenarlos con cero o con un promedio borra esa información. En los reportes se pone una fila «Sin dato» con su total, para que el vacío se vea.

En los datos del curso hay un caso exacto: los **14 pedidos sin ficha** que vienen de **8 clientes en línea**. No faltan por azar: en el ejemplo, suponemos que faltan porque la ficha de un cliente en línea se crea en otro sistema y no siempre llega al CRM (el motivo real habría que confirmarlo con quien mantiene el CRM). Rellenar su región con la más frecuente sería inventar; la salida honesta es mantenerlos con «Sin ficha» y avisar a Camila que suman US$2.670,30 y no se pueden repartir por región.

*Diagrama: **Qué hacer cuando falta un valor.** Un árbol de decisión que empieza por «¿por qué falta?». Si el vacío significa algo (fecha de baja de un cliente activo, precio sin cotizar), se deja y se cuenta. Si falta por azar y son pocos, se descarta o se rellena con la mediana. Si falta por una razón ligada al propio valor (los más grandes no contestan), no se rellena a ciegas: se busca el dato en la fuente, se muestra el resultado con y sin esas filas y se avisa del sesgo. Cada hoja del árbol lleva un ejemplo de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-diagrama-5))

El laboratorio lo muestra con doce clientes de los que se conoce la verdad: el pedido medio verdadero es de US$309,17 y se pierden cuatro valores, primero al azar y después los cuatro más grandes.

> **Laboratorio interactivo: Faltantes: descartar o rellenar**
>
> Doce clientes con su último pedido. Faltan cuatro valores. Elige cómo faltan (al azar o los cuatro más grandes) y cómo tratarlos (descartar, rellenar con la media, rellenar con la mediana o dejar en cero) y compara el pedido medio estimado con el verdadero, que el laboratorio sí conoce y tú, en la vida real, no. Fíjate en qué pasa con el total cuando faltan los más grandes.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html#04-lab-3

## Documentar cada paso: un análisis que no se puede repetir no se puede confiar

Un análisis tiene dos productos: la cifra y **la receta con que se llegó a ella**. Si tres semanas después alguien pregunta «¿cómo salió el 20.644.426,64?» y la respuesta es «lo hice en la hoja, no me acuerdo», la cifra deja de valer: nadie puede repetirla ni revisarla. Y cuando los datos se actualicen, habrá que rehacer todo a mano.

Se documenta lo mínimo, en una frase por paso, con el **antes y el después en filas**:

- de dónde vienen los datos y con qué fecha de corte (el corte de los del curso es el 30-11-2026);
- qué unión se hizo, por qué llave, y cuántas filas entraron y cuántas salieron;
- qué se limpió, qué se descartó y por qué (con el conteo de filas afectadas);
- qué atípicos se conservaron y cuáles se corrigieron;
- cómo se trataron los faltantes y cuántos eran.

Cada herramienta guarda la receta a su manera. En **Power Query**, los «pasos aplicados» quedan en una lista que se puede revisar y repetir con un clic al actualizar los datos. En **SQL**, la consulta misma es la receta: se guarda en un archivo. En **Python**, el guion (o un cuaderno) es la receta y se vuelve a correr entero. En la **hoja de cálculo**, la receta suele estar en la cabeza de quien la hizo: ahí conviene escribir una pestaña «Notas» con los pasos y los conteos de filas. Lo que se puede volver a correr tiene una ventaja más: cuando un colega o una inteligencia artificial (IA) proponen una cifra distinta, se compara receta contra receta.

> **En la práctica.** Una lista de cinco líneas basta como receta. Para el caso del principio, la de Tomás queda así: «Pedidos (ERP, corte 30-11-2026): 19.636 filas. Ficha de clientes (CRM): 995 filas, 992 clientes; quité 3 fichas repetidas (C0405, C0713, C0897). Unión izquierda por `cliente_id`: 19.636 filas, 14 sin ficha (8 clientes en línea), US$2.670,30 sin región. Total: 20.644.426,64, igual al de pedidos». Quien la lee sabe en un minuto qué hizo y puede repetirlo.

Las cifras anteriores son las de la práctica de este capítulo. Como regla de bolsillo, cada unión termina con tres números en la receta: filas antes, filas después y el total que no debía cambiar. La calidad del dato como disciplina de la empresa (reglas, dueños y medición) es el tema de [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html); aquí solo importa lo que hace falta antes de analizar.

El capítulo siguiente escribe la misma unión en SQL: lo que aquí fue `merge` allá se llama `JOIN`, y las filas se cuentan igual.

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: el análisis de ventas por zona da una cifra más alta que la contabilidad, y durante semanas se busca el error en las ventas. Estaba en la ficha de clientes: un mismo cliente aparecía dos veces, y cada pedido se contaba por partida doble al cruzar. La corrección toma una línea (quitar la repetición antes de unir); lo que cuesta semanas es no haber contado las filas después de la unión. La lección: la cifra que no cuadra se busca primero en la unión.

La idea clave: **Una unión mal hecha da números que parecen buenos y están mal: después de unir, siempre se cuentan las filas y se compara con lo que se esperaba.**

### Pruébate

- **La ficha de clientes tiene 995 filas y 992 clientes distintos. Al unir 19.636 pedidos con ella por `cliente_id` en una unión izquierda, ¿cuántas filas esperas y por qué?**
  Respuesta: 19.646: los 19.636 pedidos más 10 filas de más, porque los pedidos de los tres clientes repetidos (C0405, C0713 y C0897; 10 pedidos en total) aparecen dos veces.
- **¿Qué tipo de unión usarías para saber qué fichas del CRM nunca compraron?**
  Respuesta: La completa (o una izquierda con la ficha a la izquierda): conserva las fichas sin pedidos, que son las que quedan con vacíos en las columnas del pedido.
- **¿Por qué un precio de 5.000.000 se corrige y el cliente que compró US$353.534,80 no?**
  Respuesta: El primero es imposible y tiene un valor correcto conocido (la lista de precios); el segundo es posible, tiene explicación (una cadena que compra todos los meses) y es parte real del negocio.
- **Faltan los pedidos de los clientes más grandes en una encuesta. ¿Sirve rellenarlos con la media de los que contestaron?**
  Respuesta: No: la media de los que contestaron es más baja que la verdadera, y el relleno repite el error. Hay que buscar el dato en la fuente o mostrar el resultado con el aviso del sesgo.
- **¿Qué tres números se anotan al terminar cada unión?**
  Respuesta: Las filas antes, las filas después y el total que no debía cambiar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **código postal con ceros a la izquierda** y por qué Excel suele borrarlos al abrir un CSV?
   Pista: busca «ceros a la izquierda CSV Excel».
2. ¿Cuál es la diferencia entre el formato de fecha **ISO 8601** y el de `dd/mm/aaaa`, y por qué conviene el primero entre sistemas?
   Pista: busca «ISO 8601 fecha».
3. ¿Qué es la **codificación de caracteres** (UTF-8) y por qué a veces «Doña» aparece como «DoÃ±a»?
   Pista: busca «mojibake UTF-8».
4. ¿Qué hace la **imputación múltiple** (*multiple imputation*) con los datos faltantes y por qué se prefiere a rellenar con un solo valor?
   Pista: busca «multiple imputation explicación sencilla».
5. ¿Qué es una **llave sustituta** (*surrogate key*) y cómo ayuda a que dos sistemas se puedan unir?
   Pista: busca «surrogate key data warehouse».

### Para saber más

- [pandas: DataFrame.merge (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html) · referencia
- [pandas: trabajar con datos faltantes (inglés)](https://pandas.pydata.org/docs/user_guide/missing_data.html) · referencia
- [Consola de Python de Pyodide (inglés)](https://pyodide.org/en/stable/console.html) · herramienta
- [Power Query: qué es (Microsoft Learn, inglés)](https://learn.microsoft.com/en-us/power-query/power-query-what-is-power-query) · referencia
- [OpenRefine: limpiar datos desordenados (inglés)](https://openrefine.org/) · herramienta
