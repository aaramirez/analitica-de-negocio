---
titulo: "Segmentación, Pareto y RFM: no todos los clientes valen lo mismo"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Segmentación, Pareto y RFM: no todos los clientes valen lo mismo

*Marcela Bustos, la gerenta comercial de Alimentos Ejemplo, quiere hacer algo con los clientes, pero no con todos igual: no hay vendedores ni presupuesto para visitar a 986. Camila Rojas le pide a Tomás Quintero que diga a quién tratar de qué manera. Este capítulo enseña a dividir una cartera en grupos que se tratan distinto, a encontrar con la regla del 80/20 los pocos clientes que concentran casi todo el valor y a puntuar a cada cliente por recencia, frecuencia y monto (RFM). Harás tres laboratorios y una práctica con los datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo**, entra al puesto de **Tomás Quintero** con una pregunta que parece sencilla: «Marcela quiere lanzar una acción comercial para los clientes. ¿A quiénes?». Tomás abre la muestra del curso: 986 clientes con compras entre diciembre de 2024 y noviembre de 2026. Sabe que no puede mandar el mismo mensaje, la misma visita y el mismo descuento a todos. Este capítulo es el de las técnicas que contestan «¿a quiénes, y qué hacemos con cada grupo?». Una advertencia: la práctica de este capítulo tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio. Todos los datos son sintéticos: una muestra de 1.000 clientes de una empresa inventada, no los 200.000 clientes activos del tablero de Tomás.

Un capítulo que ya viste, [promedios y distribuciones](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html), dejó una pista: el cliente promedio de la muestra compra US$20.937,55 en dos años, pero el cliente del medio (la mediana) compra US$2.125,65. Un promedio así describe a casi nadie. Segmentar es la respuesta práctica a esa pista: en lugar de resumir a todos con un número, se separan en grupos que se parecen entre sí.

## El cartero de un barrio: tratar igual a todos es tratar mal a casi todos

Imagina un cartero que reparte el mismo folleto, a la misma hora y con el mismo saludo a todas las puertas de un barrio. A la panadería de la esquina le llega un folleto de hipotecas; al edificio de oficinas, uno de paletas de helado; a la señora que espera una carta importante, ninguna atención especial. Un cartero que conoce el barrio hace otra cosa: lleva las cartas certificadas a mano, deja los paquetes en la portería y a la panadería le avisa cuando llega la factura que espera.

> **Imagínalo así.** El cartero del barrio. Un mensaje único para todos es barato de preparar y caro de sostener: casi nadie lo siente suyo. **Segmentar** (*segmentation*) es lo que hace el cartero que conoce el barrio: separar a las personas en grupos según lo que importa para actuar y darle a cada grupo un trato distinto. El análisis solo sirve de verdad si al final hay más de una acción posible.

*Diagrama: **Un mensaje para todos contra un trato por grupo.** A la izquierda, los 986 clientes de la muestra reciben el mismo mensaje. A la derecha, los mismos clientes agrupados por canal: 130 cuentas grandes (cadenas y distribuidores), que hacen el 90,8 % de la venta y reciben la visita de un vendedor; 702 tiendas, que reciben llamadas y catálogo; y 154 clientes en línea, que reciben mensajes desde la tienda en línea. Los grupos salen de una tabla de clientes; las acciones salen de una decisión de negocio.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-diagrama-1))

Los tres personajes que conviene tener en mente son los de siempre en este curso. Camila pide; Tomás analiza; y Marcela decide qué hacer. Sin Marcela, el análisis termina en una tabla; con ella, termina en una visita, una llamada o un descuento. De eso trata la prueba que se repite a lo largo del capítulo: un segmento solo vale si alguien puede hacerle algo distinto.

## Segmentar (*segmentation*): por reglas de negocio o por similitud de comportamiento

Hay dos maneras de armar grupos.

La primera usa **reglas de negocio**: criterios que ya existen en la empresa y que cualquiera entiende. El tamaño del cliente, la región, el canal de venta, el sector, la antigüedad. En Alimentos Ejemplo, el canal es la regla más natural, y la tabla de la muestra lo muestra con claridad:

| Canal | Clientes | Porcentaje de la venta |
|---|---|---|
| Cadenas de supermercados | 80 | 54,6 % |
| Distribuidores | 50 | 36,2 % |
| Tiendas de barrio | 702 | 8,6 % |
| En línea | 154 | 0,6 % |

Con una sola columna y una suma, Tomás ya sabe algo útil: 130 clientes (cadenas y distribuidores, el 13,2 % de la cartera) hacen el 90,8 % de la venta. Las 702 tiendas son más de siete de cada diez clientes y menos de una décima de la venta. Esta tabla sale con una **tabla dinámica** (*pivot table*) o con un `GROUP BY` de SQL (*Structured Query Language*, lenguaje de consulta estructurado), las dos herramientas del [capítulo 5](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html).

La segunda manera busca **similitud de comportamiento**: en lugar de decidir los grupos de antemano, se mira cómo compra cada cliente (cuánto, cada cuánto, qué productos) y se juntan los que se comportan parecido. Es más flexible y puede encontrar grupos que nadie había nombrado, pero hay que ponerles nombre y comprobar que sirven. La técnica automática más usada se explica al final del capítulo.

Una buena segmentación cumple tres condiciones. Se puede **medir** con los datos que ya existen. Los grupos son **distintos entre sí** en algo que importa para actuar. Y cada grupo es **accionable**: hay algo diferente que hacer con él. Las dos primeras las verifica el analista con la tabla; la tercera la verifica quien decide.

## Pareto (*Pareto principle*) y la curva ABC: pocos clientes y pocos productos concentran casi todo el valor

La regla del 80/20 dice que, en muchos fenómenos, cerca del 80 % de los efectos viene del 20 % de las causas. Se llama **principio de Pareto** por el economista italiano Vilfredo Pareto, que mostró en su *Cours d'économie politique* (1896-1897) que cerca del 80 % de la tierra de Italia era de cerca del 20 % de los propietarios. Fue el consultor Joseph Juran quien, en 1941, lo popularizó en el control de calidad con el nombre de «los pocos vitales» (fuente: [Wikipedia, principio de Pareto](https://en.wikipedia.org/wiki/Pareto_principle)). No es una ley: es una regularidad que a veces se cumple, a veces con otros números, y que siempre hay que comprobar con los datos propios.

En la muestra, la concentración es todavía más fuerte que 80/20. Si se ordenan los 986 clientes de mayor a menor venta y se suma la venta de cada uno, el cliente número 100 llega al 80 % del total: **100 de 986 clientes (10,1 %) hacen el 80 % de la venta**. Y el 20 % de los clientes con más venta hace el 92,9 %. El cliente más grande, solo, pesa el 1,7 %; los diez más grandes, el 13,8 %.

Esa lista ordenada, con el acumulado al lado, es la **curva de Pareto** (*Pareto curve*), y sobre ella se apoya la **clasificación ABC** (*ABC analysis*) que sigue. Si todos los clientes compraran lo mismo, sería una diagonal. Cuanto más se arquea hacia arriba, más concentrada está la venta.

*Diagrama: **La curva de Pareto de los clientes de la muestra.** En el eje horizontal, el porcentaje de clientes, ordenados del que más compra al que menos; en el vertical, el porcentaje acumulado de la venta. La curva sube casi vertical al principio y se aplana: con el 10,1 % de los clientes se llega al 80 % de la venta, con el 29,8 % al 95 %, y los 692 clientes restantes aportan el 5,0 %. La línea punteada diagonal sería el reparto perfectamente igual. A la derecha, las tres clases del análisis ABC con su número de clientes y su porcentaje de la venta.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-diagrama-2))

La **clasificación ABC** (*ABC analysis*) pone cortes sobre esa curva para que se pueda actuar. Hay convenciones distintas; esta es una común: la clase **A** son los clientes que reúnen el primer 80 % de la venta, la **B** los que llevan hasta el 95 %, y la **C**, el resto. En la muestra:

| Clase | Clientes | Venta | Quiénes son |
|---|---|---|---|
| A | 100 | 80,5 % | 61 cadenas y 39 distribuidores |
| B | 194 | 14,6 % | 163 tiendas, 19 cadenas, 11 distribuidores y 1 cliente en línea |
| C | 692 | 5,0 % | 539 tiendas y 153 clientes en línea |

Hay una lectura que enlaza con la historia del curso. Las cuatro cadenas grandes del sur que desde agosto de 2026 compran mucho menos (−77,6 % de septiembre a noviembre frente al mismo trimestre de 2025) (C0036, C0054, C0065 y C0076) están todas en la clase A: son los clientes número 3, 7, 25 y 26 de la lista. Por eso una caída de pocos clientes pesa tanto en el total. El [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) cuenta ese hallazgo como un mensaje para quien decide.

Pareto también se aplica a los productos, aunque con menos fuerza. En la muestra, la salsa de tomate reúne el 23,9 % de la venta, la bebida en polvo de naranja el 15,9 % y las galletas de avena el 13,0 %: tres productos de ocho hacen el 52,9 %. Con solo ocho productos no hay una cola larga que descartar; con 3.000 referencias sí la habría.

Un límite que conviene decir en voz alta: Pareto ordena por una sola medida. Aquí, la venta. Un cliente que compra mucho pero con descuentos grandes puede dejar menos margen que uno mediano con precio de lista. Antes de recortar nada porque «está en la clase C», hay que mirar la rentabilidad, no solo el volumen.

> **Laboratorio interactivo: Curva de Pareto**
>
> Los 986 clientes de la muestra ordenados por venta, del mayor al menor. Elige cómo cortar: por porcentaje de clientes (los de arriba de la lista) o por porcentaje de la venta (cuántos clientes hacen falta para llegar). Mueve el control y mira el punto sobre la curva, el tamaño de las clases A, B y C y qué tipo de cliente hay en el grupo que elegiste.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-lab-1

## RFM (*Recency, Frequency, Monetary*, recencia, frecuencia y monto): tres preguntas para puntuar a cada cliente

El **RFM** nació en el mercadeo directo, el de los catálogos y los correos, y sigue en uso porque cabe en tres preguntas que se contestan con una tabla de pedidos (fuente: [Wikipedia, RFM](https://en.wikipedia.org/wiki/RFM_%28market_research%29)):

- **Recencia** (*recency*): ¿cuándo compró por última vez? Se mide en días hasta una fecha de corte. Menos es mejor.
- **Frecuencia** (*frequency*): ¿cuántas veces compró en el periodo? Aquí, el número de pedidos de los últimos 12 meses.
- **Monto** (*monetary value*): ¿cuánto compró en ese periodo? Aquí, la venta de los últimos 12 meses.

Por qué tres y no una. Un cliente que compró US$50.000 hace dos años y nada desde entonces no es igual a otro que compró US$50.000 este mes. Uno que compró una sola vez una cantidad grande no es igual a uno que compra todas las semanas. La recencia avisa cuándo alguien se enfría; la frecuencia, cuánto hábito hay; el monto, cuánto vale.

Con el corte al 30 de noviembre de 2026, **818 clientes** compraron al menos una vez en los últimos 12 meses (los otros 168 clientes con compras de la muestra no compraron en ese periodo). La cifra del medio, para ubicarse: la recencia mediana es de 34 días, la frecuencia mediana de 6 pedidos y el monto mediano de US$1.414,30. Fíjate otra vez en la forma: el monto máximo es de US$187.047,60, casi 130 veces la mediana.

Hay dos formas de convertir esos tres números en una puntuación. La clásica los reparte en **quintiles** (*quintiles*, cinco grupos con la misma cantidad de clientes) y da a cada cliente un puntaje de 1 a 5 en cada dimensión: el quinto con la compra más reciente recibe un 5 en recencia, el 20 % de mayor monto recibe un 5 en monto. Un cliente «5-5-5» es el mejor en las tres; uno «1-1-1», el peor. La otra forma, que usan los laboratorios de este capítulo, define **umbrales** a mano: reciente es «compró en los últimos 90 días»; frecuente, «seis pedidos o más en el año»; de monto alto, «US$3.000 o más en el año». Los quintiles se adaptan solos a los datos; los umbrales se explican solos al directivo. Casi siempre conviene probar los dos.

*Diagrama: **De la tabla de pedidos a las tres medidas.** Arriba, la tabla de pedidos con cliente, fecha y monto. Se agrupa por cliente y salen tres columnas nuevas: la recencia (días desde la última compra hasta el corte del 30-11-2026), la frecuencia (pedidos distintos en 12 meses) y el monto (suma de la venta en 12 meses). Cada tarjeta muestra la mediana de la muestra. Al final, cada medida se convierte en un puntaje de 1 a 5, que se junta en un código como «5-4-5».* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-diagrama-3))

Con qué se hace, hoy, en las herramientas públicas del mercado:

| Herramienta | Cómo se calcula el RFM |
|---|---|
| Hoja de cálculo (Excel, LibreOffice Calc, Google Sheets) | Una tabla dinámica por cliente con la última fecha, el conteo de pedidos y la suma de la venta; los puntajes con las funciones de percentil |
| SQL | Un `GROUP BY` por cliente con `MAX(fecha)`, `COUNT(DISTINCT pedido_id)` y `SUM(venta)`; los puntajes con la función de ventana `NTILE(5)` ([SQLite la documenta aquí](https://www.sqlite.org/windowfunctions.html)) |
| Python con pandas | `groupby` por cliente y `pd.qcut` para los quintiles ([documentación de `qcut`](https://pandas.pydata.org/docs/reference/api/pandas.qcut.html)); es lo que hace la práctica de este capítulo |
| Herramientas de inteligencia de negocios (*Business Intelligence*, BI) como Power BI, Looker Studio o Metabase | Tres medidas por cliente y un segmento calculado con una regla; el tablero lo mantiene vivo (en «Tableros de indicadores») |
| Un asistente de inteligencia artificial (*artificial intelligence*, IA) | Se le sube la tabla y se le pide el RFM; hay que pedirle el código o la fórmula y comprobar a mano las cifras de un cliente (capítulo 15) |

Un detalle técnico que sorprende: la frecuencia tiene muchos empates (cientos de clientes con 1, 2 o 3 pedidos: 241 de los 818), así que cortarla en cinco grupos exactamente iguales es imposible y `qcut` pide indicaciones. Los umbrales evitan ese problema.

> **Laboratorio interactivo: Cortes de RFM**
>
> Tres controles fijan qué es «reciente», qué es «frecuente» y qué es «monto alto». Mira cómo se reparten los 818 clientes entre seis segmentos y cuánta de la venta de los últimos 12 meses hace cada uno. Con el selector de base puedes probar los mismos cortes solo con las cuentas grandes o solo con las tiendas y los clientes en línea, y ver por qué un umbral único no sirve para todos.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-lab-2

## De los puntajes a los segmentos: campeones, leales, en riesgo, dormidos y nuevos, y qué acción corresponde a cada uno

Los tres números de un cliente se convierten en un nombre con reglas sencillas. Estas son las de los laboratorios (se aplican en este orden, y cada cliente cae en un solo segmento):

1. **Campeones**: compró hace poco, con frecuencia y con monto alto.
2. **Nuevos**: hizo su primera compra en los últimos 90 días.
3. **Leales**: compró hace poco y con frecuencia, pero con monto bajo.
4. **En riesgo**: compraba con frecuencia, pero ya pasaron más de 90 días.
5. **Ocasionales**: compró hace poco, pero pocas veces.
6. **Dormidos**: compraba poco y ya pasaron más de 90 días.

Una aclaración sobre el temario: aparecen seis segmentos y no cinco porque el cuadro de dos por dos de recencia y frecuencia deja una celda (compra reciente, pocas veces) que no es ni campeón, ni leal, ni nuevo. En lugar de esconderla en «dormidos», se le pone su nombre.

*Diagrama: **La rejilla de recencia y frecuencia.** El eje horizontal separa los clientes por recencia (hasta 90 días a la izquierda, más de 90 a la derecha); el vertical, por frecuencia (seis pedidos o más arriba, menos de seis abajo). Arriba a la izquierda están los campeones (si el monto es alto) y los leales; arriba a la derecha, los clientes en riesgo; abajo a la izquierda, los ocasionales y los nuevos; abajo a la derecha, los dormidos. Con los cortes del laboratorio (90 días, 6 pedidos, US$3.000) quedan 191 campeones, 191 leales, 179 ocasionales, 40 nuevos, 32 en riesgo y 185 dormidos, y cada celda lleva la acción típica.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-diagrama-4))

Con esos cortes, de los 818 clientes quedan seis segmentos. Cada uno pesa distinto en clientes y en venta de los últimos 12 meses:

| Segmento | Clientes | % de clientes | % de la venta |
|---|---|---|---|
| Campeones | 191 | 23,3 % | 92,8 % |
| Leales | 191 | 23,3 % | 3,6 % |
| Dormidos | 185 | 22,6 % | 1,1 % |
| Ocasionales | 179 | 21,9 % | 1,5 % |
| Nuevos | 40 | 4,9 % | 0,2 % |
| En riesgo | 32 | 3,9 % | 0,9 % |

Lo que más enseña es esa asimetría: los campeones son menos de la cuarta parte de los clientes y hacen más de nueve de cada diez dólares.

Cada segmento pide una acción distinta, y esa es la razón de ser de todo el ejercicio:

| Segmento | Qué se hace | Qué no se hace |
|---|---|---|
| Campeones | Cuidarlos: visita del vendedor, prioridad en abastecimiento, aviso temprano de problemas | Regalarles descuentos que no pidieron |
| Leales | Subirles el monto: mostrarles productos que no compran, combos | Tratarlos como si fueran a irse |
| En riesgo | Llamar ya: preguntar qué pasó, resolver la queja, ofrecer una razón para volver | Esperar a que vuelvan solos |
| Ocasionales | Facilitar la recompra: recordatorios, pedido mínimo más bajo | Invertir una visita en cada uno |
| Nuevos | Dar la bienvenida y acompañar la segunda compra (ver [capítulo 10](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html)) | Medirlos con la vara de los campeones |
| Dormidos | Un intento barato de reactivación, y si no responde, dejarlos | Gastar una visita por cada uno |

Sobre esta tabla hay una advertencia que viene de los datos. Las cuentas grandes compran 41 a 47 pedidos al año (mediana) y su última compra es de hace 3 o 4 días; una tienda de barrio compra 5 al año (mediana) y su última compra es de hace 42 días. Con un umbral de 90 días y de 6 pedidos, 126 de las 128 cuentas grandes con compras en el año (cadenas y distribuidores) son campeones de entrada y las otras 2 quedan «en riesgo»: la regla casi no las distingue entre sí. Y una tienda que compra cada dos meses puede parecer «ocasional» solo porque su ritmo es ese. Por eso en la práctica se segmenta en dos pasos: primero por canal (una regla de negocio) y después RFM **dentro** de cada canal, con cortes propios. Prueba esa idea con el selector de base del laboratorio.

> **Laboratorio interactivo: ¿Qué hago con cada uno?**
>
> Elige un segmento y una acción (visita del vendedor, llamada o cupón del 10 %) y mira el resultado esperado: ventas adicionales, margen y costo. Los porcentajes de respuesta son supuestos de ejemplo, no medidos; con el control de respuesta puedes ver qué pasa si la realidad responde la mitad. La tabla de abajo compara las tres acciones en los seis segmentos y marca la mejor de cada fila.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-lab-3

## Cuántos segmentos son útiles: los que se pueden nombrar y a los que se les puede hacer algo distinto

Hay una tentación: más segmentos, más precisión. Con 40 segmentos, nadie recuerda cuál es cuál, y menos aún alguien tiene 40 acciones distintas. Con un solo segmento, no se segmentó nada. Una regla útil: de **cuatro a siete** segmentos, y para cada uno una respuesta clara a tres preguntas.

1. ¿Tiene un nombre que Marcela entiende sin explicación?
2. ¿Hay una acción que solo tiene sentido para ese grupo?
3. ¿Es lo bastante grande como para que la acción valga la pena? (Una visita cuesta lo mismo con 3 clientes que con 300.)

Si un segmento no pasa las tres, se une con otro. Si dos segmentos reciben la misma acción, son uno solo.

Otra cosa que cambia: **la segmentación es una foto, no una condena**. Un cliente nuevo hoy será ocasional o leal dentro de seis meses; un campeón que deja de comprar pasa a «en riesgo». Por eso el cálculo se repite cada mes con la fecha de corte nueva, y lo útil no es solo en qué segmento está cada cliente, sino quién **se movió** de uno a otro. Y recuerda de [«muestra y población»](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) que todo esto se calcula sobre una muestra: con segmentos de 32 o de 40 clientes, las cifras son orientativas.

Por último, la regla de oro de la prueba: la segmentación **no demuestra** que una acción funcione. Que los «en riesgo» respondan mejor a una visita es una hipótesis. Se comprueba con una prueba A/B (*A/B test*, un experimento con dos grupos formados al azar), que se explica en el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html).

> **En la práctica.** Imagina que Marcela pide la lista de «clientes en riesgo» y resulta ser la más pequeña de todas, solo 32 de 818. Es una hipótesis razonable, no un resultado: esos clientes ya conocen el producto, así que quizá solo necesiten un motivo para volver, y quizá muchos tengan una queja sin resolver o un problema de surtido. Para saberlo, Tomás propondría llamar primero a una parte de ellos y comparar con otra a la que no se llama. La lección: un segmento pequeño puede rendir más por acción que uno grande, pero eso se comprueba midiéndolo por separado, no se da por hecho.

## Agrupación automática (*clustering*) como atajo: qué hace y por qué hay que ponerle nombre humano

La agrupación automática, o **clustering**, deja que un algoritmo encuentre los grupos. El más conocido, **k-means**, funciona así: se le dice cuántos grupos (la «k») se quieren, y el algoritmo coloca k puntos centrales, asigna cada cliente al más cercano y mueve los centros hasta que dejan de cambiar. Se usa con las mismas tres medidas del RFM, y a veces con más (qué productos compra, qué canal usa). El tema de fondo, con la matemática y la evaluación, es de «Ciencia de datos» ([enlace al curso](https://aaramirez.github.io/ciencia-de-datos/)), y las funciones listas para usar están en [`scikit-learn`](https://scikit-learn.org/stable/modules/clustering.html).

*Diagrama: **Dos caminos para armar segmentos, un mismo final.** Se lee de arriba hacia abajo. A la izquierda, el camino por reglas de negocio: alguien decide el criterio (canal, tamaño, 90 días sin comprar), se cortan los datos y salen grupos con nombre que se explican y se repiten cada mes. A la derecha, el camino por agrupación automática: se eligen las medidas (recencia, frecuencia, monto), se elige cuántos grupos (la «k») y el algoritmo junta a los parecidos; salen grupos 0, 1, 2… sin nombre. Los dos caminos se juntan en el último paso: ponerle nombre humano y una acción distinta a cada grupo. Si un grupo no tiene nombre ni acción, no se usa.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html#09-diagrama-5))

Para quien analiza datos de ventas, lo que importa es lo que el algoritmo **no** hace:

- **No pone nombre.** Devuelve «grupo 0, 1, 2». Alguien tiene que mirar los promedios de cada grupo y decir «este son las cuentas grandes que compran cada semana». Si no se le puede poner un nombre humano, no se le podrá asignar una acción.
- **Depende de las unidades.** Las medidas del RFM están en escalas muy distintas (días, pedidos, dólares). Si no se las pone en una escala comparable, el monto, con sus miles de dólares, manda sobre las demás.
- **Se confunde con las colas largas.** Con un cliente que compra 130 veces la mediana, un grupo entero puede tener un solo integrante.
- **Cambia con la semilla** (*random seed*, el número de partida del sorteo con que el algoritmo coloca los primeros centros). Corrido dos veces con semillas distintas, puede dar grupos ligeramente distintos.

El clustering es un buen atajo para explorar, sobre todo con muchas variables. Para decidir una acción comercial, las reglas de negocio y el RFM siguen ganando por una razón práctica: se pueden explicar, auditar y repetir cada mes sin matemáticas.

### Práctica (en el navegador): Pareto y RFM en la consola de Pyodide

Esta práctica tiene código; si no programas, lee este párrafo y salta al laboratorio de RFM. Abre la consola de Python de Pyodide (`https://pyodide.org/en/stable/console.html`, gratuita y sin registro, la que se explica paso a paso en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)) y pega el bloque. Calcula el Pareto de clientes, la recencia, la frecuencia y el monto de cada cliente a un corte de 30-11-2026 y los seis segmentos del laboratorio.

```
import pandas as pd
import numpy as np
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"), parse_dates=["fecha"])
vc = df.groupby("cliente_id").venta.sum().sort_values(ascending=False)
acum = vc.cumsum() / vc.sum()
print("clientes para el 80 % de la venta:", (acum < 0.8).sum() + 1, "de", len(vc))
corte = pd.Timestamp("2026-11-30")
u12 = df[df.fecha > corte - pd.Timedelta(days=365)]
g = u12.groupby("cliente_id")
rfm = pd.DataFrame({"r": (corte - g.fecha.max()).dt.days, "f": g.pedido_id.nunique(), "m": g.venta.sum()})
print(rfm.describe().round(1))
primera = df.groupby("cliente_id").fecha.min()
rfm["nuevo"] = (corte - primera[rfm.index]).dt.days <= 90
condiciones = [(rfm.r <= 90) & (rfm.f >= 6) & (rfm.m >= 3000), rfm.nuevo, (rfm.r <= 90) & (rfm.f >= 6), (rfm.r > 90) & (rfm.f >= 6), rfm.r <= 90]
rfm["segmento"] = np.select(condiciones, ["Campeones", "Nuevos", "Leales", "En riesgo", "Ocasionales"], "Dormidos")
t = rfm.groupby("segmento").agg(clientes=("m", "size"), venta=("m", "sum"))
t["pct_venta"] = (t.venta / t.venta.sum() * 100).round(1)
print(t.round(1))
m = rfm.m.sort_values(ascending=False)
print("clientes que suman la mitad de la venta:", (m.cumsum() / m.sum() < 0.5).sum() + 1)
```

1. Pega el bloque en la consola y espera a que termine de cargar `pandas` la primera vez.
2. Compara la primera línea impresa con el laboratorio de Pareto, y la tabla de segmentos con el laboratorio de cortes (con los valores de partida).
3. Cambia el `90` por `60` en una de las condiciones y vuelve a correr las líneas desde `condiciones`.

**Qué observar:** que 100 de 986 clientes reúnen el 80 % de la venta, que quedan 191 campeones que hacen el 92,8 % de la venta de los últimos 12 meses, y que solo 49 clientes de los 818 suman la mitad de ella. Observa también cuánto se mueven los segmentos al cambiar un solo corte: la cifra de segmentos no es un dato del mundo, es una decisión de quien analiza.

> **En la práctica.** Antes de enviar una lista a ventas, Tomás revisa tres cosas: que los cortes de recencia estén explicados en una frase («compró en los últimos 90 días»), que cada segmento tenga una acción con responsable y fecha, y que quede guardado cómo se calculó, para repetirlo el mes siguiente con el corte nuevo. Una lista sin eso es una foto que nadie puede actualizar.

### Pruébate

- **¿Qué porcentaje de los clientes de la muestra hace el 80 % de la venta, y qué dice eso de la regla 80/20?**
  Respuesta: Cien de 986 clientes, un 10,1 %. La regla dice «20 % hace el 80 %», pero es solo una regularidad: aquí la venta está más concentrada, y con otros datos podría estarlo menos.
- **¿Por qué una cadena con 47 pedidos al año y una tienda con 5 no se miden con el mismo corte de frecuencia?**
  Respuesta: Porque su ritmo normal es distinto: una cadena compra casi cada semana y una tienda de barrio cada mes o dos. Con un umbral único, casi todas las cadenas quedan en el mismo segmento y las tiendas parecen ocasionales. Conviene segmentar primero por canal y aplicar RFM dentro de cada uno.
- **¿Qué mide cada letra de RFM?**
  Respuesta: La recencia mide cuántos días pasaron desde la última compra; la frecuencia, cuántos pedidos hizo en el periodo; el monto, cuánto compró en ese periodo.
- **Un segmento tiene 3 clientes y una acción cuesta lo mismo que con 300. ¿Qué haces?**
  Respuesta: Lo unes con un segmento parecido o lo dejas sin acción propia. La tercera pregunta de la prueba es si el grupo es lo bastante grande para que la acción valga la pena.
- **¿Por qué ser de la clase A en Pareto no significa ser el cliente más rentable?**
  Respuesta: Porque Pareto ordena por venta y no mira el margen: un cliente grande con descuentos altos puede dejar menos ganancia que uno mediano.
- **¿Una segmentación RFM demuestra que una acción de ventas funciona?**
  Respuesta: No. Dice a quién conviene probarla; para saber si funciona se necesita una comparación, como una prueba A/B (*A/B test*, dos grupos al azar).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **distribución de Pareto** (una ley de potencia) y qué relación tiene con la regla del 80/20?
   Pista: busca «Pareto distribution power law explicación».
2. ¿Qué es el **coeficiente de Gini** y la **curva de Lorenz**, y cómo se relacionan con la curva de Pareto de una cartera?
   Pista: busca «curva de Lorenz coeficiente de Gini concentración».
3. ¿Qué es el **valor de vida del cliente** (*customer lifetime value*) y qué añade a lo que dice el RFM?
   Pista: busca «customer lifetime value vs RFM».
4. ¿Cómo se elige la «k» en la práctica? ¿Qué son el **método del codo** (*elbow method*) y el **coeficiente de silueta** (*silhouette score*)?
   Pista: busca «elbow method silhouette score k-means».

### Para saber más

- [Wikipedia: principio de Pareto](https://es.wikipedia.org/wiki/Principio_de_Pareto) · lectura
- [Wikipedia: RFM (investigación de mercados, en inglés)](https://en.wikipedia.org/wiki/RFM_%28market_research%29) · lectura
- [pandas.qcut: dividir una columna en cuantiles](https://pandas.pydata.org/docs/reference/api/pandas.qcut.html) · referencia
- [Funciones de ventana de SQLite, entre ellas NTILE](https://www.sqlite.org/windowfunctions.html) · referencia
- [scikit-learn: agrupación (clustering, en inglés)](https://scikit-learn.org/stable/modules/clustering.html) · referencia

La idea clave: **Segmentar sirve cuando cada grupo recibe una acción distinta: un segmento sin acción es solo una etiqueta.**
