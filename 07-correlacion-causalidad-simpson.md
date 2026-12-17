---
titulo: "Correlación no es causalidad, confusores y la paradoja de Simpson"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Correlación no es causalidad, confusores y la paradoja de Simpson

*Camila Rojas le muestra a Tomás Quintero dos líneas que suben y bajan casi a la vez y le pregunta si una causa a la otra. Este capítulo enseña qué mide una correlación, por qué un tercer factor la puede fabricar y cómo un resultado total puede decir lo contrario de cada grupo. Harás tres laboratorios: adivinar un coeficiente, ver invertirse una comparación y hacer aparecer y desaparecer una correlación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), le plantea a **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI), un caso hipotético: imagina dos líneas del tablero, las visitas de preventa y las ventas de las cadenas del sur. Las dos bajan juntas. «¿Las ventas bajaron porque visitamos menos?», pregunta, «o visitamos menos porque las ventas ya estaban bajando». Tomás sabe que, con solo esas dos líneas, las dos respuestas caben. Este capítulo trata de esa duda: cuándo dos cosas que se mueven juntas dicen algo y cuándo solo parecen decirlo. En el [capítulo 6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html) viste que un promedio puede esconder dos grupos; aquí verás lo mismo con las comparaciones, y en el [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) y en el [12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) verás cómo se sale de la duda con un experimento.

## El helado y los ahogados: dos cosas que suben en verano sin tocarse

En enero, en la costa, se vende más helado. En enero también se ahogan más personas. Si pones las dos cifras en el mismo gráfico, suben y bajan juntas, mes tras mes. ¿El helado ahoga? Nadie lo cree, porque conocemos la explicación: con el calor, más gente compra helado y más gente se mete al agua. El calor mueve las dos cosas, y las dos cosas entre sí no se tocan.

> **Imagínalo así.** El helado y los ahogados. Dos personas que salen de casa con paraguas el mismo día no se causan una a la otra: las dos miraron el cielo. Cuando dos cifras se mueven juntas, antes de pensar que una empuja a la otra conviene preguntar quién más estaba mirando el cielo.

*Diagrama: **El tercer factor.** Arriba, el calor del verano; de él salen dos flechas, una hacia la venta de helados y otra hacia las personas ahogadas. Entre los dos de abajo hay una línea punteada: se mueven juntas, pero no se causan.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-1))

Casi todo el análisis de negocio tropieza con esta piedra. Las ventas de bebida en polvo suben con la temperatura, las visitas de un vendedor coinciden con pedidos, una campaña coincide con un mejor mes. La pregunta que ordena el capítulo es siempre la misma: ¿lo que se mueve junto se mueve **por** lo otro, o por un tercero?

## Correlación (*correlation*): qué mide el coeficiente, de menos uno a uno, y qué no mide

La **correlación** (*correlation*) mide cuánto se mueven juntas dos columnas de números. Se resume en un solo número, el **coeficiente de correlación** (*correlation coefficient*, de Pearson), que va de −1 a +1:

- Cerca de **+1**: cuando una sube, la otra sube, y los puntos caen casi en una línea que sube.
- Cerca de **−1**: cuando una sube, la otra baja, también casi en línea.
- Cerca de **0**: no hay una línea; los puntos forman una nube sin dirección.

*Diagrama: **La escala del coeficiente.** Tres diagramas de dispersión (*scatter plots*: cada punto es una observación): a la izquierda, puntos que bajan, coeficiente cerca de −1; en el centro, una nube sin forma, cerca de 0; a la derecha, puntos que suben, cerca de +1.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-2))

Un ejemplo con la muestra del curso. En `ventas-mensuales.csv` hay 24 meses con la temperatura media y la venta de bebida en polvo de naranja. Su coeficiente es **0,86**: en los meses calurosos se vende mucho más bebida. En cambio, la temperatura con la venta total de todos los productos da **0,13**, casi nada: la venta total casi no se mueve junto con la temperatura. Cada pareja de columnas tiene su coeficiente y hay que mirarlos de a uno.

Qué **no** mide el coeficiente, y es lo que más se olvida:

1. **No mide causa.** Dice «se mueven juntas», nunca «una mueve a la otra».
2. **No mide el tamaño del efecto.** Un 0,86 no dice cuántas cajas más se venden por cada grado; eso lo da una recta, que se verá en el [capítulo 13](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html).
3. **Solo ve líneas.** Si la relación es una curva (muchas ventas a temperatura media, pocas en los extremos), el coeficiente puede dar casi 0 aunque haya una relación clarísima.
4. **Un punto extraño lo mueve.** Un valor atípico (*outlier*, un dato muy lejos de los demás) lejano puede subir o bajar mucho el coeficiente. Siempre se mira la nube antes de fiarse del número.

Cómo se calcula en cada herramienta, siempre como ejemplos del mercado: en una hoja de cálculo, la función `CORREL` (en Excel en español, `COEF.DE.CORREL`); en pandas, `DataFrame.corr()`; en SQL (*Structured Query Language*, el lenguaje para consultar tablas), algunas bases de datos como PostgreSQL traen la función `corr` (SQLite no la trae); en una herramienta de BI como Power BI, Looker Studio o Metabase, se suele dibujar el diagrama de dispersión y mirar la nube. Un asistente de inteligencia artificial (*artificial intelligence*, IA) puede calcularlo, pero conviene pedirle también la gráfica: un solo número esconde casos como el de la curva.

> **Laboratorio interactivo: Correlación a ojo**
>
> Mira la nube de puntos, mueve tu apuesta entre −1 y 1 y pulsa «Comprobar» para ver el coeficiente exacto. Con «Nueva nube de puntos» juegas otra ronda. Después agrega un punto rojo con el control y llévalo lejos de la nube: verás cuánto cambia el coeficiente por un solo dato.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-lab-1

## Causa, confusor (*confounder*) y causalidad inversa: tres explicaciones posibles de una misma correlación

Cuando A y B se mueven juntas, hay tres historias posibles. Antes de elegir una hay que haberlas escrito las tres.

1. **A causa B.** La llamada de reposición hace que la tienda pida. Es la que quisiéramos demostrar.
2. **B causa A** (**causalidad inversa**, *reverse causation*). Los vendedores visitan más a las tiendas que ya compran mucho, así que las ventas altas «causan» las visitas, y no al revés. En Alimentos Ejemplo podría pasar con las cadenas grandes: reciben más visitas porque compran más. Es solo una **hipótesis** (*hypothesis*: una explicación por comprobar), porque la muestra del curso no trae datos de visitas.
3. **Un tercero, C, causa A y B** (**confusor**, *confounder*). El calor sube la bebida en polvo y los helados; la temporada de lluvias baja los pedidos de las tiendas y también las visitas de preventa a zonas de difícil acceso. El tercero se llama confusor porque *confunde* la relación entre las otras dos.

*Diagrama: **Tres caminos para una misma correlación.** Tres paneles con las letras A y B: en el primero, la flecha va de A a B; en el segundo, de B a A (causalidad inversa); en el tercero, un tercer factor C tiene una flecha hacia A y otra hacia B (confusor).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-3))

Con la pregunta de Camila: las visitas bajan y las ventas del sur bajan. Camino 1: visitar menos hace vender menos. Camino 2: como las ventas ya iban a la baja, se priorizaron otras zonas y se visitó menos. Camino 3: algo que no está en las dos líneas, por ejemplo que cuatro cadenas grandes del sur perdieron espacio en la góndola, bajó las ventas y, de paso, redujo la razón para visitarlas. Las tres historias producen las mismas dos líneas que bajan; solo una mirada más detallada (qué clientes, desde cuándo, en qué orden) distingue cuál ocurrió.

## Correlaciones espurias: azar, tendencias comunes y búsqueda de patrones hasta encontrar alguno

Una **correlación espuria** (*spurious correlation*) es una que existe en los números y no tiene explicación en el mundo. Hay tres fábricas:

- **El azar.** Con pocos datos, dos columnas cualesquiera pueden alinearse sin motivo. Diez meses de dos series al azar dan a veces un coeficiente alto. El [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) enseña a medir cuánto puede dar el azar.
- **Tendencias comunes.** Si dos cosas crecen año tras año (el número de clientes y el gasto en electricidad de la fábrica, por ejemplo), correlacionan solo por crecer, aunque no tengan nada que ver.
- **Buscar hasta encontrar.** Si pruebas miles de parejas, algunas darán coeficientes altos solo por azar. El sitio público *Spurious Correlations* hace justo eso a propósito: según su propia página, a diciembre de 2026, compara 25.237 variables y hace 636.906.169 cálculos, y presenta como curiosidades las parejas que salen alineadas aunque, como dice el sitio, no tengan un vínculo causal probable. Es un chiste, pero muestra algo serio: **un análisis que revisa cientos de cruces y cuenta solo el que salió bien está fabricando correlaciones**. El tema vuelve en el [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html) como *p-hacking*.

> **En la práctica.** Un analista de una empresa de alimentos cruza 30 indicadores con 30 más y encuentra que las visitas de los martes correlacionan 0,8 con las devoluciones de los jueves. Antes de contárselo a nadie se pregunta: ¿cuántos cruces probé?, ¿tiene sentido un mecanismo?, ¿sale también si miro otro año? Si la respuesta a las dos últimas es «no sé», lo reporta como una pista para investigar y no como un hallazgo.

> **Laboratorio interactivo: Tercer factor**
>
> Mueve el efecto de la promoción en el volumen de un producto. Con «Todas las semanas» mira la correlación entre precio y cajas vendidas; después cambia a «Solo sin promoción» o «Solo con promoción» y mira qué pasa con ella dentro de cada grupo.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-lab-2

La técnica que usó este laboratorio es la defensa más básica contra un confusor: **comparar dentro de grupos parecidos**. Si el volumen sube con el precio bajo, pero dentro de las semanas sin promoción el precio ya no explica nada, el que movía el volumen era la promoción.

## La paradoja de Simpson (*Simpson's paradox*): la tasa mejora en cada grupo y empeora en el total

Es la forma más espectacular de un confusor: una comparación que da un resultado en cada grupo y el **contrario** cuando los grupos se suman. Se llama **paradoja de Simpson** (*Simpson's paradox*), por Edward H. Simpson, que la describió en 1951, aunque Karl Pearson (1899) y Udny Yule (1903) ya habían visto efectos parecidos; el nombre se lo puso Colin Blyth en 1972 (fuente: [Wikipedia, «Simpson's paradox»](https://en.wikipedia.org/wiki/Simpson%27s_paradox)).

Un ejemplo de Alimentos Ejemplo, con datos inventados para esta explicación. Marcela Bustos, la gerenta comercial, hace una campaña: se llama a 200 clientes para recordarles el pedido. A otros 100 no se les llama. ¿Sirvió la llamada? Se mira qué porcentaje recompró.

| Grupo | Con llamada | Sin llamada |
|---|---|---|
| Cadenas | 18 de 20 (90 %) | 68 de 80 (85 %) |
| Tiendas | 90 de 180 (50 %) | 8 de 20 (40 %) |
| **Total** | **108 de 200 (54 %)** | **76 de 100 (76 %)** |

En cadenas, la llamada mejora la recompra (90 contra 85). En tiendas, también (50 contra 40). Pero en el total, los llamados recompran **menos** (54 contra 76). No hay error de cuenta: el truco está en el reparto. Casi todas las llamadas fueron a tiendas, un grupo que recompra menos por naturaleza, y casi todos los no llamados eran cadenas, que recompran más. El total mezcla dos poblaciones desiguales.

*Diagrama: **Simpson con las llamadas.** Tres grupos de barras (cadenas, tiendas y total), cada uno con la recompra con llamada y sin llamada. La llamada gana en cadenas (90 contra 85) y en tiendas (50 contra 40), y pierde en el total (54 contra 76).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-4))

¿Cuál cifra es la «verdadera»: la de cada grupo o la del total? Depende de la historia causal, y ese es el punto: **los números solos no lo dicen**. Aquí la llamada no cambió quién es cadena y quién es tienda, así que la comparación dentro de cada canal es la justa. En otros ejemplos, el total es el que cuenta. Lo que enseña la paradoja es que hay que mirar cómo se reparten los grupos antes de comparar totales.

> **Laboratorio interactivo: Simpson en acción**
>
> Cambia qué parte de las llamadas fue a tiendas y mira cómo se comparan las tasas por canal y en el total. Con 90 % de las llamadas a tiendas la comparación total se invierte; con el mismo reparto que sin llamada, no.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-lab-3

La misma trampa acecha a cualquier promedio de grupos mezclados. Un ejemplo hipotético: si Tomás compara el pedido promedio del sur de un año a otro, un cambio en cuántas cadenas compran (que casi no cambia lo que compra cada cadena) mueve el promedio total aunque cada canal siga igual. Por eso, cuando un total cambia, se mira primero cómo cambió la mezcla de grupos y después cómo cambió cada grupo.

## Un caso real público: el de las admisiones de la Universidad de California en Berkeley en 1973

En el otoño de 1973, 8.442 hombres y 4.321 mujeres pidieron entrar a los estudios de posgrado de la Universidad de California en Berkeley. Fueron admitidos el **44 %** de los hombres y el **35 %** de las mujeres. Parecía una discriminación clara contra las mujeres, y la universidad fue demandada. Tres estadísticos, P. J. Bickel, E. A. Hammel y J. W. O'Connell, revisaron los datos departamento por departamento y publicaron en 1975 el artículo «Sex Bias in Graduate Admissions: Data from Berkeley», en la revista *Science*.

Esto es lo que mostró la tabla de los seis departamentos con más solicitantes, que la página de Wikipedia sobre la paradoja de Simpson recoge:

| Departamento | Hombres: solicitantes | Hombres: admitidos | Mujeres: solicitantes | Mujeres: admitidas |
|---|---|---|---|---|
| A | 825 | 62 % | 108 | 82 % |
| B | 560 | 63 % | 25 | 68 % |
| C | 325 | 37 % | 593 | 34 % |
| D | 417 | 33 % | 375 | 35 % |
| E | 191 | 28 % | 393 | 24 % |
| F | 373 | 6 % | 341 | 7 % |
| **Total de los seis** | **2.691** | **45 %** | **1.835** | **30 %** |

*Diagrama: **Berkeley, 1973.** Barras horizontales con el porcentaje de admitidos de hombres y mujeres: en el total, 44 y 35; por departamento (A a F), hombres contra mujeres: 62 y 82, 63 y 68, 37 y 34, 33 y 35, 28 y 24, 6 y 7.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-5))

Mira las dos primeras columnas de porcentajes: en los departamentos A, B, D y F, la tasa de admisión de las mujeres es **más alta** que la de los hombres; en C y E es más baja, por pocos puntos. El patrón de fondo, según la misma fuente, es que las mujeres se postulaban sobre todo a departamentos muy competitivos, de pocas plazas, y los hombres a departamentos con más cupos. El departamento A admite a más del 60 %; el F, a entre el 6 y el 7 %. Las mujeres se concentran en los departamentos C a F, de admisión baja (593 postularon al C; en total 1.702 de 1.835, el 93 %, a C–F), mientras que los hombres se reparten más hacia A y B, de admisión alta (1.385 de 2.691, algo más de la mitad). Eso basta para que el total diga lo contrario de cada departamento. La conclusión del estudio, también según la fuente, fue que, al tener en cuenta el departamento, no había una discriminación contra las mujeres en la admisión y que el sesgo de la tabla total venía de cómo se repartían las postulaciones.

Dos precauciones, para no contar el caso como una moraleja simple. Primero, que el departamento explique la diferencia no significa que no haya un problema: puede haber desigualdades previas en quién llega a postular a cada departamento; el análisis responde solo a la pregunta «¿se rechazó a las mujeres en la ventanilla?». Segundo, el desglose resuelve una pregunta y abre otra: ¿por qué se reparten así las postulaciones? La paradoja no cierra la discusión; la ordena.

## Cómo defenderse: desglosar por grupos, preguntar qué más cambió y pedir un experimento cuando la decisión es cara

Cuatro hábitos, en orden de costo:

1. **Desglosar.** Antes de comparar totales, partir por los grupos que podrían estar mezclados (canal, región, tamaño del cliente, producto, mes). Si el resultado cambia al desglosar, hay Simpson o un confusor.
2. **Preguntar qué más cambió.** Una campaña, una subida de precios, una temporada, un cambio de sistema. Escribir la lista y ver si algo de ella explica las dos cifras a la vez.
3. **Comparar dentro de grupos parecidos.** Semanas con promoción contra semanas con promoción; tiendas del mismo canal contra tiendas del mismo canal.
4. **Experimentar.** Si la decisión es cara (rediseñar el exhibidor de mil tiendas), se asigna **al azar** quién recibe el cambio y quién no. Así, por construcción, ningún confusor queda más de un lado que del otro. Es lo que se explica en el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html). El fondo técnico está en el curso «Diseño de experimentos» (hoy con su [temario](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html) publicado).

*Diagrama: **Cómo defenderse.** Cuatro pasos en fila: desglosar, preguntar qué más cambió, comparar dentro de cada grupo y, si la decisión es cara, experimentar con asignación al azar. Debajo, cómo leer lo que sale de los tres primeros pasos.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html#07-diagrama-6))

Hay también un orden de lectura, útil para cualquier análisis que alguien te presente: primero **qué comparan**, luego **qué más cambió**, luego **si hay grupos mezclados** y al final **si hubo asignación al azar**. Si una conclusión causal («la campaña subió las ventas») no pasa por esas cuatro preguntas, tómala como hipótesis.

### Práctica (en el navegador): Mira correlaciones absurdas y la paradoja de Simpson

No necesitas registrarte. Abre el sitio público [Spurious Correlations](https://www.tylervigen.com/spurious-correlations) y la página de Wikipedia [Simpson's paradox](https://en.wikipedia.org/wiki/Simpson%27s_paradox).

1. En Spurious Correlations, elige tres de las parejas que muestra el sitio y, para cada una, escribe qué tercer factor o qué tendencia común podría explicarla, o si te parece puro azar.
2. En la página de Wikipedia, ubica el ejemplo de las admisiones de Berkeley y el de los cálculos renales. En cada uno, anota cuál es el grupo que invierte la tendencia (departamento, tamaño de la piedra).
3. Compara con la tabla de este capítulo: ¿cuál es el «grupo» que invierte la tendencia en el ejemplo de las llamadas de Marcela?

**Qué observar:** que en cada caso de Simpson hay una variable (el departamento, el tamaño de la piedra, el canal) que decide cómo se reparten los grupos y que, al desglosar por ella, la comparación se invierte. Observa también cuántas parejas de Spurious Correlations tienen una tendencia común o ninguna explicación: es un recordatorio de cuántos cruces se pueden probar hasta que alguno salga alineado.

### Práctica (en el navegador): Calcula correlaciones con los datos del curso

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.* Abre la consola pública de Python de Pyodide ([pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html), gratuita y sin registro) y pega las líneas de una en una. Las cuatro primeras cargan los datos igual que en todo el curso; el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica paso a paso cómo abrir la consola y qué hace cada línea.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
m = pd.read_csv(open_url(URL + "ventas-mensuales.csv"))
print(m[["venta", "temperatura", "venta_bebida"]].corr().round(2))
```

1. Mira la tabla: es una matriz de correlaciones entre las tres columnas.
2. Cambia las columnas de la última línea por `["pedidos", "clientes"]` y vuelve a correrla.
3. Pregúntate, para cada coeficiente, cuál de los tres caminos explica la relación.

**Qué observar:** que `venta_bebida` y `temperatura` dan 0,86, que `venta` y `temperatura` dan 0,13 y que `pedidos` y `clientes` dan 0,88. El 0,88 es casi obvio (más clientes comprando, más pedidos) y el 0,86 tiene un mecanismo creíble (el calor da sed); pero el coeficiente solo no distingue entre ellos y una coincidencia: lo que los separa es la explicación de negocio.

La idea clave: **Antes de creer que A causa B, pregunta qué más cambió y si el resultado se sostiene dentro de cada grupo.**

### Pruébate

- **¿Qué dice y qué no dice un coeficiente de correlación de 0,86?**
  Respuesta: Dice que las dos columnas se mueven juntas y casi en línea. No dice que una cause la otra, ni cuánto cambia una por cada unidad de la otra, ni que la relación sea una línea si es una curva.
- **Las visitas de preventa y las ventas del sur bajan juntas. ¿Cuáles son las tres historias posibles?**
  Respuesta: Que visitar menos baja las ventas, que las ventas ya bajas hicieron que se visitara menos (causalidad inversa) o que un tercer factor, como el espacio en góndola de las cadenas, movió las dos.
- **¿Qué es un confusor?**
  Respuesta: Un tercer factor que mueve a las otras dos cifras y fabrica una correlación entre ellas, como el calor entre los helados y los ahogados.
- **En el ejemplo de las llamadas, ¿por qué el total contradice a cada canal?**
  Respuesta: Porque casi todas las llamadas fueron a tiendas, que recompran menos por naturaleza, y casi todos los no llamados eran cadenas, que recompran más: el total mezcla dos poblaciones desiguales.
- **En Berkeley en 1973, ¿qué explicaba la diferencia entre el 44 % y el 35 %?**
  Respuesta: Que las mujeres se postularon sobre todo a departamentos con pocas plazas, de admisión baja, y los hombres a departamentos con más cupos; dentro de cada departamento, la tasa de las mujeres fue igual o mayor en cuatro de los seis más grandes.
- **¿Cuál es el hábito que más protege contra un confusor?**
  Respuesta: Comparar dentro de grupos parecidos y, si la decisión es cara, asignar al azar con un experimento.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **coeficiente de correlación de Spearman** y cuándo conviene en vez del de Pearson?
   Pista: busca «Spearman rank correlation explained».
2. ¿Qué es un **grafo causal** (*causal diagram*) y cómo ayuda a decidir si se debe mirar el total o cada grupo?
   Pista: busca «causal diagram confounder collider simple explanation».
3. ¿Qué es una **variable de colisión** (*collider*) y por qué «controlar» por ella puede fabricar una correlación falsa?
   Pista: busca «collider bias explained».
4. ¿Qué estudió Judea Pearl sobre la causalidad y por qué se le considera un referente?
   Pista: busca «Judea Pearl The Book of Why».
5. ¿Cómo se calcula la **correlación de dos series en el tiempo** sin que la tendencia común la infle?
   Pista: busca «spurious correlation trending time series differencing».

### Para saber más

- [Spurious Correlations, de Tyler Vigen (inglés)](https://www.tylervigen.com/spurious-correlations) · sitio
- [Wikipedia: Simpson's paradox (inglés)](https://en.wikipedia.org/wiki/Simpson%27s_paradox) · lectura
- [Wikipedia: Correlation does not imply causation (inglés)](https://en.wikipedia.org/wiki/Correlation_does_not_imply_causation) · lectura
- [Wikipedia: Confounding (inglés)](https://en.wikipedia.org/wiki/Confounding) · lectura
- [Bickel, Hammel y O'Connell (1975), «Sex Bias in Graduate Admissions: Data from Berkeley», Science 187(4175), 398-404 (inglés)](https://doi.org/10.1126/science.187.4175.398) · artículo original
- [«Diseño de experimentos»: el fondo de los experimentos bien planeados](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html) · curso hermano
