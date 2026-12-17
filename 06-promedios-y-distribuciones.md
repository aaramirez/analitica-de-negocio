---
titulo: "Promedios, medianas, dispersión y distribuciones: resumir sin esconder"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Promedios, medianas, dispersión y distribuciones: resumir sin esconder

*Camila Rojas le pregunta a Tomás Quintero cuánto compra un cliente típico de Alimentos Ejemplo. Tomás calcula el promedio: US$20.937,55. Pero la mitad de los clientes compró menos de US$2.125,65. Este capítulo explica por qué los dos números son correctos y por qué el primero engaña: la media, la mediana y la moda, la dispersión y los percentiles, el histograma como la forma de los datos, las distribuciones que se ven en el negocio y cómo reportar cuando el promedio no basta. Hace tres laboratorios y una práctica con Python en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (una empresa ficticia), tiene que decidir cuánto presupuestar para atender a los clientes. Le pregunta a **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI): «¿Cuánto compra un cliente típico?». Tomás suma toda la venta de los 24 meses de la muestra del curso (US$20.644.426,64), la divide entre los 986 clientes que compraron y responde: «US$20.937,55». Camila hace sus cuentas con ese número. Una semana después, una gerente de zona le dice: «Mi cliente típico no compra ni la décima parte de eso». Las dos tienen razón. Camila preguntó por un cliente típico y Tomás le dio un número que no describe a casi nadie: el 87 % de los clientes (858 de 986) compró **menos** que el «promedio». Este capítulo trata de resumir un conjunto de datos con uno o dos números sin esconder lo que de verdad pasa.

Es el primero de la parte de estadística práctica. Repaso en una línea: en el [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html) viste que la **granularidad** (*granularity*: qué representa cada fila) cambia lo que se puede calcular, y en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html), cómo se tratan los **valores atípicos** (*outliers*: datos muy lejos de los demás). Aquí ves cómo cada medida reacciona a ellos. El [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) sigue con qué pasa cuando dos cosas se mueven juntas.

*Los números son de la muestra sintética de 1.000 clientes del curso, no de la empresa completa. Esto es estadística descriptiva sin fórmulas: lo que importa es qué mide cada número y cuándo usarlo.*

## El sueldo promedio del bar: cuando entra una persona muy rica, el promedio dice lo que nadie gana

En un bar hay nueve personas que ganan entre US$800 y US$1.500 al mes: 800, 900, 1.000, 1.000, 1.100, 1.200, 1.300, 1.400 y 1.500. El **promedio** (*mean*) de sueldos es de US$1.133. Entra una persona más, dueña de una cadena de restaurantes, que gana US$100.000 al mes. Ahora el promedio del bar es de US$11.020. Un periódico titula: «El sueldo promedio del bar es de once mil dólares». Es verdad. Y no describe a ninguno de los diez que están ahí: nueve ganan mucho menos y una gana mucho más.

> **Imagínalo así.** El bar y la persona rica. El promedio es el punto de equilibrio de una balanza: si pones todos los sueldos en una tabla, es el lugar donde la tabla se sostiene. Una sola persona lejos hace que el punto de equilibrio se corra hacia ella, aunque los demás no se hayan movido. La **mediana** (*median*), en cambio, es la persona del medio cuando se forma la fila de menor a mayor: la persona rica es una más en la fila y casi no la mueve.

En la fila de los diez sueldos, la mediana se sitúa entre el quinto (1.100) y el sexto (1.200): US$1.150. Antes de que llegara la persona rica era de US$1.100. Subió US$50, mientras el promedio subió casi US$10.000. Esa es la diferencia entre las dos medidas, y la razón de este capítulo.

*Diagrama: **El bar con y sin la persona rica.** Dos rectas de sueldos. Arriba, los nueve sueldos entre 800 y 1.500, con el promedio (1.133) y la mediana (1.100) casi en el mismo punto. Abajo, los mismos nueve más uno de 100.000: la mediana apenas se mueve (1.150) y el promedio salta a 11.020, lejos de todos menos de uno. Una nota recuerda que la recta de abajo está cortada: el punto de 100.000 queda muy a la derecha.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-1))

El laboratorio repite el bar con las compras de Alimentos Ejemplo: nueve tiendas de ejemplo y un cliente grande que tú arrastras hacia la derecha. Fíjate en cuál de las dos medidas se mueve y cuál se queda.

> **Laboratorio interactivo: El promedio engañoso**
>
> Nueve tiendas de ejemplo compran entre US$450 y US$4.600 en el periodo. Arrastra el rombo del cliente grande hacia la derecha (o usa el deslizador o los botones, que se manejan con el teclado) y mira cómo se mueven la media y la mediana. El eje es logarítmico: cada marca vale diez veces la anterior, para que se vea a la vez la tienda de US$450 y la cadena de US$353.535. Un botón pone al cliente en el valor del cliente más grande de la muestra del curso.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-lab-1

## Media, mediana y moda: qué mide cada una y cuál usar con ventas, tiempos de entrega y salarios

Hay tres maneras clásicas de decir «lo típico», y cada una responde a una pregunta distinta:

- **Media** o promedio (*mean*): la suma de todos los valores entre cuántos son. Responde: «si todos tuvieran lo mismo, ¿cuánto sería?». Es la única que permite **reconstruir el total**: la media por cliente (US$20.937,55) por los 986 clientes da exactamente la venta total, US$20.644.426,64. Por eso es la que sirve para presupuestar o repartir un total.
- **Mediana** (*median*): el valor del medio cuando se ordenan los datos. La mitad de los casos está por debajo y la mitad, por encima. Responde: «¿cuánto vende el cliente del medio?». En la muestra del curso, US$2.125,65.
- **Moda** (*mode*): el valor que más se repite. Responde: «¿qué es lo más común?». Es la única que sirve para categorías. De las 46.919 líneas de pedido, la categoría más común de canal es «cadenas» (19.793 líneas); pero de los 986 clientes, la moda es «tiendas» (702). La moda depende, como todo, de qué cuenta una fila.

La granularidad cambia el resultado, aun con los mismos datos. Estas son la media y la mediana de la venta calculadas con tres definiciones de «una fila»:

| Qué es una fila | Filas | Media | Mediana |
|---|---|---|---|
| Una línea de pedido | 46.919 | US$440,00 | US$408,24 |
| Un pedido | 19.636 | US$1.051,36 | US$894,25 |
| Un cliente (venta de los 24 meses) | 986 | US$20.937,55 | US$2.125,65 |

Por línea de pedido, la media y la mediana casi coinciden (440,00 y 408,24): los datos son parejos, sin valores extremos. Por cliente, la media es casi **diez veces** la mediana: unos pocos clientes enormes la arrastran. La conclusión de la sección es práctica: **la distancia entre la media y la mediana es el primer síntoma**. Si son parecidas, cualquiera sirve. Si se separan mucho, los datos tienen una cola larga y hay que decir cuál se usa y por qué.

*Diagrama: **Media y mediana con dos definiciones de fila.** Dos rectas con los mismos datos de Alimentos Ejemplo. Arriba, por línea de pedido (46.919 líneas): la mediana (408,24) y la media (440,00) casi juntas. Abajo, por cliente (986 clientes): la mediana (2.125,65) a la izquierda y la media (20.937,55) muy a la derecha, con una etiqueta que dice que el 87 % de los clientes está por debajo de la media. La recta de abajo es logarítmica: cada marca vale diez veces la anterior.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-2))

¿Cuál usar? Una regla corta según el trabajo:

- **Ventas por cliente, salarios, precios de casas, tiempos de espera:** la **mediana**, porque son datos con una cola larga hacia arriba.
- **Un total que hay que repartir** (el presupuesto por cliente, el costo por unidad): la **media**, porque es la que suma bien.
- **Tiempos de entrega:** la mediana para lo «normal» y un percentil alto (como el 90) para lo «peor razonable», porque los clientes recuerdan las entregas tardías (más abajo).
- **Categorías** (canal, producto, región): la **moda**.

## Dispersión: rango, desviación estándar (*standard deviation*) y percentiles; dos tiendas con el mismo promedio y vidas muy distintas

Dos tiendas de barrio venden, cada una, US$2.500 al mes en promedio. La tienda A vende casi lo mismo todos los meses: entre 2.000 y 3.000. La tienda B tiene meses de 500 y meses de 8.000. El promedio es igual y las dos vidas son muy distintas: la B es mucho más difícil de abastecer, de financiar y de pronosticar. Lo que las separa es la **dispersión** (*spread*): qué tan desparejos son los datos alrededor de lo típico.

Hay tres maneras de medirla:

- **Rango** (*range*): del mínimo al máximo. Es fácil de entender y muy frágil: un solo valor extremo lo cambia. En la muestra, los clientes van de US$42,00 a US$353.534,80.
- **Desviación estándar** (*standard deviation*): en una frase, **cuánto se aleja un dato típico de la media**. Entre más grande, más desparejos los datos. Se mide en las mismas unidades que los datos (dólares), y como la media, la mueve un valor extremo. En la venta por cliente es de US$53.471,55, **más del doble de la media**: la señal de que el promedio no describe bien. Una regla útil, que solo vale para datos con forma de campana: cerca de dos de cada tres datos caen a menos de una desviación estándar de la media.
- **Percentiles** (*percentiles*): el **percentil** 10 es el valor bajo el cual está el 10 % de los datos; el 50 es la mediana; el 90, el valor que solo el 10 % supera. Como solo cuentan posiciones, los valores extremos no los mueven. Los más usados son el 25 y el 75, que encierran **la mitad central de los datos**.

En la venta por cliente de Alimentos Ejemplo, los percentiles cuentan la historia completa:

| Percentil | Venta del cliente (US$) |
|---|---|
| 10 | 318 |
| 25 | 789 |
| 50 (mediana) | 2.126 |
| 75 | 4.385 |
| 90 | 98.812 |

Lee el salto: del percentil 75 al 90 la venta pasa de US$4.385 a US$98.812. Entre el 75 % y el 90 % de los clientes hay una brecha enorme, y eso dice, sin ver una sola gráfica, que los clientes son de **dos clases**: un grupo grande de clientes chicos y un grupo pequeño de clientes enormes.

*Diagrama: **Mismo promedio, vidas distintas.** Dos histogramas de cien tiendas cada uno, ambos con promedio de US$2.500. A la izquierda, el grupo A, parejo: casi todas las tiendas entre 1.500 y 3.500 (desviación estándar 632, percentil 10 de 1.769 y percentil 90 de 3.321). A la derecha, el grupo B, desparejo: la mayoría por debajo del promedio y unas pocas muy por encima (desviación estándar 2.244, percentil 10 de 668, percentil 90 de 5.007 y mediana de 1.828). Una línea vertical marca el promedio, igual en los dos, y otra la mediana.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-3))

En el laboratorio ajustas la dispersión de los dos grupos y ves cómo el histograma, la mediana y los percentiles cuentan una historia distinta con el mismo promedio.

> **Laboratorio interactivo: Mismo promedio, distinta historia**
>
> Dos grupos de cien tiendas con el mismo promedio de venta mensual (US$2.500). Ajusta con un deslizador qué tan desparejas son las tiendas de cada grupo y mira cómo cambian el histograma, la mediana, la desviación estándar y los percentiles 10 y 90. El promedio no se mueve nunca: las demás medidas sí. Los datos de las tiendas son simulados para el laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-lab-2

## El histograma: la forma de los datos de un vistazo

Una tabla de percentiles resume, pero un dibujo muestra todo. El **histograma** (*histogram*) es el dibujo para esto. La analogía: tienes un puñado de monedas mezcladas y las separas en frascos según su valor; cuando terminas, miras qué frasco quedó más lleno. Cada frasco es una **barra** (*bin*), cuyo ancho es un intervalo de valores y cuya altura es cuántos datos cayeron ahí. Tres pasos: (1) elegir los intervalos (por ejemplo, de US$10.000 en US$10.000); (2) contar cuántos datos caen en cada uno; (3) dibujar una barra por intervalo.

*Diagrama: **Cómo se arma un histograma.** Tres pasos de izquierda a derecha. Uno: una fila de puntos con los datos de doce clientes sobre una recta de dólares. Dos: la recta dividida en cuatro intervalos con los puntos agrupados en cada uno (5, 4, 2 y 1). Tres: cuatro barras, una por intervalo, con la altura igual a cuántos puntos tiene. Debajo, un aviso: el ancho de la barra es una decisión; con barras muy anchas se esconden las formas, y con barras muy angostas el dibujo se vuelve ruido.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-4))

El ancho de las barras es una decisión del analista, y cambia lo que se ve. Con barras muy anchas, todo cae en una o dos y no se ve nada. Con barras muy angostas, cada barra tiene dos o tres datos y el dibujo es ruido. Se prueba con varios anchos hasta que la forma se estabilice. Las herramientas lo hacen a su manera: en la **hoja de cálculo**, el gráfico de histograma de Excel o de Google Sheets (con un ancho de intervalo que se puede cambiar); en **pandas**, `hist()` o `value_counts(bins=…)`; en las herramientas de **BI** como Power BI, Looker Studio o Metabase, un gráfico de barras sobre una columna agrupada en intervalos.

### Práctica (en el navegador): Resume la venta por cliente en la consola de Python de tu navegador (Pyodide)

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* Vas a calcular la media, la mediana, los percentiles y un histograma de texto de la venta por cliente, con los datos del curso. La consola de Pyodide no muestra gráficos (`hist()` dibuja con una biblioteca que la consola no presenta), así que el histograma se hace contando cuántos clientes caen en cada intervalo. Si todavía no usaste la consola, el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica paso a paso cómo abrirla y pegar líneas; aquí van las líneas, una a una.

**Paso 1.** Abre [pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html), espera el símbolo `>>>` y pega estas cuatro líneas, una a la vez. Es la misma carga de siempre (la tabla grande, `ventas-ejemplo.csv`, tarda unos segundos).

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
```

**Paso 2.** Suma la venta de cada cliente: `groupby` agrupa por cliente y `sum()` suma cada grupo (es el `GROUP BY` del capítulo 5). Después pide el resumen estadístico.

```
por_cliente = df.groupby("cliente_id")["venta"].sum()
por_cliente.describe()
```

**Paso 3.** Pide la mediana y los percentiles que usamos en el capítulo, y cuenta cuántos clientes quedan por debajo de la media.

```
por_cliente.median()
por_cliente.quantile([0.1, 0.25, 0.5, 0.75, 0.9])
(por_cliente < por_cliente.mean()).sum()
```

**Paso 4.** Arma el histograma de texto: `value_counts(bins=10)` reparte los clientes en diez intervalos de igual ancho, y `sort_index()` los pone en orden.

```
por_cliente.value_counts(bins=10).sort_index()
```

**Paso 5.** Compara con la venta por línea de pedido, sin agrupar, y mira la media y la mediana de cada canal.

```
df["venta"].describe()
df.groupby("canal")["venta"].agg(["mean", "median"]).round(2)
```

**Qué observar:** `describe()` de `por_cliente` muestra 986 clientes, media 20937.552373, mediana (la fila 50 %) 2125.655 (unos US$2.125,65), desviación estándar 53471.55 y máximo 353534.8. La media es casi diez veces la mediana. Los percentiles dan 318.24, 789.385, 2125.655, 4385.43 y 98811.765: del 75 % al 90 % hay un salto enorme. Quedan 858 clientes por debajo de la media. El histograma de texto pone a **858 de los 986 clientes en el primer intervalo** (de 0 a unos 35.000) y deja los otros 128 repartidos en nueve: una cola larga. En cambio, por línea de pedido la media es 440.00 y la mediana, 408.24: casi iguales. Y por canal, las medianas por línea son 544.50 (cadenas), 656.37 (distribuidores), 66.96 (en línea) y 116.00 (tiendas): cuatro grupos muy distintos mezclados en una sola columna.

## Distribuciones que se ven en el negocio: la campana (normal), la cola larga (ventas por cliente) y la de dos jorobas (dos grupos mezclados)

La **forma** de los datos (su **distribución**, *distribution*) dice qué resumen usar. En el negocio se repiten tres formas.

**La campana** (*normal distribution*, distribución normal): los datos se agrupan alrededor del centro y se reparten parejo hacia los dos lados, como la altura de las personas. Aquí la media y la mediana coinciden y la desviación estándar describe bien la dispersión. En Alimentos Ejemplo se parece a una campana la venta por línea de pedido **de las cadenas** (media 569,30, mediana 544,50, 19.793 líneas): nueve de cada diez entre 200 y 900 dólares, con pocas por debajo de 200 o por encima de 1.000. Es una campana algo asimétrica: los errores de medición y muchos procesos físicos dan campanas más limpias, y las ventas casi nunca son perfectas.

**La cola larga** (*long tail*, o distribución asimétrica a la derecha): casi todos los datos son chicos y unos pocos, enormes. La venta por cliente lo es: 856 de los 986 clientes compraron menos de US$10.000 en 24 meses, y el mayor compró US$353.534,80. Pasa con sueldos, precios de casas, tamaños de ciudades, visitas a páginas web y tiempos de reparación. Aquí la media sube por la cola y se aleja de la mediana. Se resume con la mediana y los percentiles.

**Las dos jorobas** (*bimodal*, bimodal): dos montañas con un valle en medio. Casi siempre significan que **dos grupos distintos están mezclados** en la misma columna. La venta por línea de pedido de **todos** los canales las tiene: tiendas y clientes en línea compran líneas chicas (la montaña de la izquierda, alrededor de 100 a 150 dólares) y cadenas y distribuidores compran líneas grandes (la montaña de la derecha, alrededor de 600). Un promedio de todas (US$440) describe mal a los dos grupos: la línea media de las tiendas es de US$122 y la de las cadenas y los distribuidores, de US$569 y US$688. La lección no es resumir mejor; es **separar los grupos** y resumir cada uno.

*Diagrama: **Las tres formas que se ven en el negocio, con datos de Alimentos Ejemplo.** Tres histogramas. A la izquierda, la campana: venta por línea de pedido de las cadenas (19.793 líneas, media 569,30 y mediana 544,50). Al centro, la cola larga: venta por cliente de los 24 meses (986 clientes, casi todos a la izquierda y unos pocos hasta 353.535; media 20.937,55, mediana 2.125,65). A la derecha, las dos jorobas: venta por línea de todos los canales (46.919 líneas), con un valle cerca de 250 a 300 dólares. Debajo de cada una, qué resumen usar.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-5))

Una advertencia: las dos jorobas dependen del ancho de las barras, y de la escala. La venta por cliente **también** tiene dos grupos (130 clientes de cadenas y distribuidores, que hacen el 91 % de la venta, y 856 de tiendas y en línea), pero la montaña de los grandes es tan baja al lado de la de los chicos que no se ve a simple vista: hay que comprimir la altura para encontrarla. El tercer laboratorio lo muestra.

> **Laboratorio interactivo: Cola larga y dos jorobas**
>
> Elige la venta por cliente (986 clientes) o la venta por línea de pedido (46.919 líneas) y cambia el ancho de las barras. Con las líneas de pedido, mira en qué ancho aparecen las dos jorobas y en cuál se funden en una sola. Con los clientes, mira la cola larga y activa las alturas comprimidas para descubrir la segunda joroba. Un botón colorea las barras según los canales para ver de dónde sale cada montaña.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-lab-3

## Valores atípicos y cómo afectan a cada medida

El [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) enseñó a decidir si un atípico es un error o un caso real. Aquí interesa otra cosa: **qué hace un valor lejano a cada medida**. El bar de la primera sección lo muestra:

| Medida | Antes de la persona rica | Después | Cambió |
|---|---|---|---|
| Media | 1.133 | 11.020 | casi 10 veces |
| Mediana | 1.100 | 1.150 | 50 dólares |
| Desviación estándar | 235 | 31.265 | 133 veces |
| Rango (máximo menos mínimo) | 700 | 99.200 | 142 veces |
| Percentil 25 | 1.000 | 1.000 | nada |

La conclusión es una regla de resistencia. **La mediana y los percentiles son resistentes**: un valor lejano casi no los mueve, porque solo cuentan posiciones. **La media, la desviación estándar y el rango son frágiles**: un solo valor los cambia por completo. Por eso, con datos de cola larga o con atípicos que no se pueden quitar, se prefiere la mediana, y la desviación estándar se mira con desconfianza.

Un caso de Alimentos Ejemplo: la media de los 986 clientes es de US$20.937,55. Si se saca al cliente más grande (C0020, con US$353.534,80), baja solo a US$20.599,89 (−1,6 %) y la mediana pasa de 2.125,65 a unos 2.124,67. Un solo cliente no la mueve porque hay otros ciento treinta grandes: **la cola entera** es la que arrastra la media, no un atípico solitario. Quitar un cliente «para limpiar» no habría arreglado nada y habría borrado al mayor comprador.

## Resumir en una frase: qué reportar cuando el promedio no basta

Cuando el promedio no basta, no hay que dar un solo número: hay que dar **uno o dos números y la forma**. Una receta que sirve:

1. **Mira el histograma** y di la forma: campana, cola larga o dos grupos.
2. **Campana:** media y desviación estándar. «Las líneas de las cadenas venden en promedio US$569, con una variación típica de US$224.»
3. **Cola larga:** mediana y la mitad central (percentiles 25 y 75), más lo que pasa arriba (percentil 90) y el total. «El cliente típico compra US$2.126 en 24 meses; la mitad compra entre US$789 y US$4.385; el 10 % de los clientes compra más de US$98.812.»
4. **Dos jorobas:** separa los grupos y resume cada uno. «Hay 130 clientes grandes (cadenas y distribuidores) con una mediana de US$125.559 y 856 chicos (tiendas y en línea) con una mediana de US$1.685; los grandes hacen el 91 % de la venta.»

*Diagrama: **Qué reportar según la forma.** Un árbol de decisión que empieza en «¿qué forma tiene el histograma?». Campana: media y desviación estándar. Cola larga: mediana, percentiles 25 y 75, percentil 90 y total. Dos jorobas: separar los grupos y resumir cada uno. Cada rama lleva su frase de ejemplo con cifras de la muestra de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html#06-diagrama-6))

Esto cambia lo que se dice del hilo del curso, «las ventas del sur bajaron». En septiembre a noviembre de 2026, la venta del sur cayó 8,8 % contra el mismo trimestre de 2025 (de US$708.519,50 a US$645.897,96). Pero el cliente promedio del sur casi no se movió: US$3.914,47 por cliente con compras en 2025 y US$3.867,65 en 2026 (−1,2 %), y el cliente de la mediana pasó de US$508,00 a US$641,31. (Cuentan solo los clientes que compraron en cada trimestre: 181 en 2025 y 167 en 2026, es decir, hay menos clientes comprando, y el promedio por cliente no lo muestra.) Cuatro cadenas grandes del sur (C0036, C0054, C0065 y C0076) pasaron de US$146.407,50 a US$32.797,41. Cada medida cuenta una cosa distinta, y quien solo mira el promedio por cliente diría que el sur está igual. La caída es de **cuatro clientes**, no del sur típico. De ahí en adelante el curso sigue ese hilo ([capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) y el 14).

> **En la práctica.** Las herramientas ayudan, pero no deciden por ti. La hoja de cálculo calcula `PROMEDIO`, `MEDIANA`, `MODA`, `DESVEST` y `PERCENTIL` (en inglés `AVERAGE`, `MEDIAN`, `MODE`, `STDEV` y `PERCENTILE`). En SQL (*Structured Query Language*, el lenguaje de consultas a bases de datos), `AVG` y `SUM` existen en todas las bases, pero la mediana y los percentiles dependen de cada base (PostgreSQL tiene `percentile_cont`; en otras hay que escribir la consulta a mano, y conviene mirar la documentación de la tuya). En pandas, `describe()` da el resumen de un vistazo. Muchas herramientas de BI muestran por defecto la media, y es fácil olvidar cambiarla por la mediana en una columna de cola larga. Regla de oro: **al ver una media, pide siempre su mediana y su histograma**.

> **En la práctica.** Un patrón que se repite en muchas empresas, contado de forma genérica: un equipo de atención al cliente informa «el tiempo promedio de respuesta es de 4 horas» y la meta es de 6, así que todo parece en orden. Al mirar el histograma aparecen dos jorobas: la mayoría de los casos se atiende en menos de una hora, y un grupo de casos complejos tarda más de dos días. El promedio cae entre las dos montañas, un tiempo que casi ningún caso vive. Al reportar la mediana y el percentil 90 por tipo de caso, el equipo descubre que los casos complejos incumplen siempre la meta. El promedio escondía el problema.

La idea clave: **Un promedio solo es un resumen honesto cuando se acompaña de la mediana y de cuánto se dispersan los datos.**

### Pruébate

- **Un bar tiene nueve personas que ganan entre 800 y 1.500 dólares y entra una que gana 100.000. ¿Qué pasa con la media y qué pasa con la mediana?**
  Respuesta: La media salta de 1.133 a 11.020, y la mediana apenas cambia, de 1.100 a 1.150. La mediana cuenta posiciones, y la persona rica es una sola posición.
- **La venta por cliente de la muestra tiene media de US$20.937,55 y mediana de US$2.125,65. ¿Qué te dice la diferencia?**
  Respuesta: Que hay una cola larga: unos pocos clientes enormes arrastran la media hacia arriba. El 87 % de los clientes compra menos que el promedio. Para un cliente típico, la mediana describe mejor.
- **¿Cuándo es la media la medida correcta y no la mediana?**
  Respuesta: Cuando se necesita reconstruir o repartir un total: la media por cliente por el número de clientes da la venta total, algo que la mediana no permite.
- **Dos grupos de tiendas tienen el mismo promedio mensual. ¿Qué otra medida te dice cuál es más difícil de pronosticar?**
  Respuesta: La desviación estándar (o los percentiles 10 y 90): el grupo con más dispersión tiene meses muy buenos y muy malos, y el mismo promedio no lo muestra.
- **Un histograma de la venta por línea de pedido muestra dos jorobas. ¿Qué hay que hacer antes de calcular un promedio?**
  Respuesta: Averiguar qué dos grupos están mezclados (aquí, tiendas y clientes en línea frente a cadenas y distribuidores) y resumir cada grupo por separado: un promedio de todo describe mal a los dos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **distribución normal** (la campana de Gauss) y por qué aparece en tantos fenómenos de la naturaleza?
   Pista: busca «teorema del límite central explicación sencilla».
2. ¿Qué es el **rango intercuartil** (*interquartile range*) y cómo se usa en un diagrama de caja para marcar valores atípicos?
   Pista: busca «box plot interquartile range outliers».
3. ¿Qué es la **media recortada** (*trimmed mean*) y en qué se parece y en qué se distingue de la mediana?
   Pista: busca «trimmed mean vs median».
4. ¿Qué es la **ley de potencias** (*power law*) y por qué se dice que las ventas de muchos productos siguen una «cola larga»?
   Pista: busca «long tail Chris Anderson» y «power law distribution».
5. ¿Por qué el sueldo y los precios de las casas suelen resumirse con la mediana y no con el promedio en las estadísticas oficiales?
   Pista: busca «median income vs mean income».

### Para saber más

- [pandas: describe (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html) · referencia
- [pandas: value_counts (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html) · referencia
- [Consola de Python de Pyodide (inglés)](https://pyodide.org/en/stable/console.html) · herramienta
- [Curso «Aprendizaje estadístico»](https://aaramirez.github.io/aprendizaje-estadistico/) · curso hermano
