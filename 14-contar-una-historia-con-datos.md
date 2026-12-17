---
titulo: "Contar una historia con datos: el mensaje, el gráfico y la recomendación"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contar una historia con datos: el mensaje, el gráfico y la recomendación

*Tomás Quintero ya sabe por qué bajaron las ventas del sur, pero su primer informe tiene catorce diapositivas y Camila Rojas le pide que se lo diga en una frase. Este capítulo enseña a ordenar un hallazgo para quien decide: la conclusión primero, el gráfico que corresponde a cada pregunta, los gráficos que engañan y la recomendación con responsable, plazo e impacto. Harás tres laboratorios y una práctica que arma las cifras del informe con Python en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html.

**Tomás Quintero**, analista de inteligencia de negocios (*business intelligence*, BI) de **Alimentos Ejemplo**, trabajó con la queja de **Marcela Bustos**, la gerenta comercial: «las ventas del sur bajaron». Ya lo investigó (capítulos [1](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html), [6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html) y [7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html)) y tiene la respuesta. Armó un informe de catorce diapositivas con todo lo que hizo. **Camila Rojas**, gerente de control de gestión, lo mira cinco minutos y le dice: «Tomás, no entendí qué pasó con el sur. Dímelo en una frase».

Esa frase es el objetivo del capítulo. Aquí se decide cómo se cuenta un análisis, y por eso este capítulo es el dueño de la elección de gráficos y de la estructura del mensaje: los demás capítulos usan gráficos, pero solo este enseña a elegirlos. Todas las cifras son de **la muestra sintética del curso** (1.000 clientes de Alimentos Ejemplo), no de las ventas de la empresa completa.

## El comentarista de fútbol: no recita las estadísticas, cuenta lo que importa del partido

Un buen comentarista de fútbol dispone de todas las cifras del partido: posesión, pases, tiros, faltas, fuera de juego. Si las recitara todas, nadie lo escucharía. Elige: «el equipo local ganó porque a los 70 minutos cambió de táctica y atacó por la banda derecha». Las estadísticas están ahí para sostener esa frase, no para sustituirla.

> **Imagínalo así.** El comentarista del partido. Los datos son el acta completa del partido; el análisis es la jugada que decidió el resultado; y el mensaje es la frase que se lleva el aficionado. Quien cuenta un análisis tiene el mismo oficio: de todo lo que calculó, elige lo que **cambia la decisión** y lo dice primero.

Esa es la diferencia entre mostrar datos y **contar una historia con datos** (*data storytelling*): una historia tiene un protagonista (las cuatro cadenas del sur), un conflicto (las ventas del sur caen) y una salida (qué hacer). El gráfico y las cifras son la prueba. Una historia no es adorno ni exageración: sigue siendo exacta, pero está ordenada para que se entienda y se actúe.

## Estructura del mensaje: titular, contexto, hallazgo, por qué importa y qué hacer

Quien decide casi nunca lee todo. Lee el principio y, si le interesa, sigue. Por eso la regla de oro del informe es la que usan los periodistas, la **pirámide invertida** (*inverted pyramid*): **la conclusión primero** y el detalle después. Un informe de una página tiene cinco partes:

1. **Titular:** la conclusión en una frase, con el sujeto y el número. «Cuatro cadenas explican toda la caída del sur».
2. **Contexto:** qué se preguntó y qué se comparó, en una o dos frases: de qué hablamos, qué periodo, qué datos.
3. **Hallazgo:** lo que se encontró, con las pocas cifras que lo sostienen.
4. **Por qué importa:** qué cambia para el negocio: dinero, clientes, riesgo.
5. **Qué hacer:** la recomendación, con responsable y plazo (la sección siete la desarrolla).

Y al final, **el anexo**: el método, la limpieza, las tablas por canal y por mes, para quien quiera comprobar. Va fuera del cuerpo: está a un clic, pero no estorba.

*Diagrama: **El informe de una página sobre el sur.** Cinco bloques apilados: el titular («Cuatro cadenas explican toda la caída del sur»), el contexto (septiembre a noviembre de 2026 contra el mismo trimestre de 2025), el hallazgo (el sur cayó 8,8 %; el Norte subió 10,2 % y el Centro 11,7 %), por qué importa (sin esas cuatro cadenas, el sur habría crecido 9,1 %) y qué hacer (Marcela Bustos visita a las cuatro cadenas antes del 31-1-2027). Abajo, separado con línea punteada, el anexo con el método y las tablas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-diagrama-1))

Así quedó el informe de Tomás después de que Camila le pidió que lo dijera en una frase:

**Cuatro cadenas explican toda la caída del sur**

- **Contexto.** Marcela Bustos preguntó si las ventas del sur de verdad bajaron. Se comparó septiembre a noviembre de 2026 con el mismo trimestre de 2025, en la muestra de 1.000 clientes.
- **Hallazgo.** El sur cayó 8,8 % (de US$708.519,50 a US$645.897,96), mientras el Norte subió 10,2 % y el Centro 11,7 %. Las cuatro cadenas grandes del sur pasaron de 146.407,50 a 32.797,41: restan 113.610,09 y explican toda la caída.
- **Por qué importa.** Sin esas cuatro cadenas, el sur habría crecido 9,1 %: el problema es de cuatro clientes, no de la región. El sur ya estaba 7,4 % por debajo de su presupuesto de enero a noviembre.
- **Qué hacer.** Marcela Bustos visita esta semana a las cuatro cadenas para renegociar su espacio en góndola; propuesta antes del 31 de enero de 2027. Impacto esperado: recuperar la mitad de lo perdido valdría unos US$56.800 por trimestre en la muestra. Aún no sabemos por qué perdieron el espacio.

Son menos de doscientas palabras. Camila puede leer el titular y decidir si sigue. Prueba reordenar las frases del informe en el laboratorio: es más difícil de lo que parece, porque casi todas las frases suenan importantes y solo algunas pertenecen al cuerpo.

> **Laboratorio interactivo: Reordena el mensaje**
>
> Diez frases sueltas del informe de Tomás Quintero y cinco bloques: contexto, hallazgo, por qué importa, qué hacer y anexo. Elige una frase y pulsa el bloque donde va (también puedes arrastrarla). Dos frases de cada bloque; las del anexo no deben ir en el cuerpo. Pulsa «Revisar el informe» para ver cuáles están bien colocadas.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-lab-3

## Conocer a la audiencia: la directora financiera, el gerente de ventas y el equipo de campo no necesitan lo mismo

El mismo hallazgo se cuenta distinto según quién lo lee. No es que se cambie la verdad: se cambia qué se pone primero y cuánto detalle trae. Antes de armar el informe, Tomás se hace tres preguntas: **¿quién lo va a leer, qué decisión tiene que tomar y cuánto tiempo tiene?**

| Quién | Qué decisión toma | Qué necesita ver | Cómo se le cuenta |
|---|---|---|---|
| **Valeria Saavedra**, directora financiera | Si el sur pone en riesgo el presupuesto | La cifra, el efecto sobre el presupuesto (−7,4 % en el sur) y el puente que explica el cambio | Una página: titular, puente y la desviación contra el presupuesto |
| **Marcela Bustos**, gerenta comercial | A qué clientes visitar y qué ofrecerles | Cuáles son las cuatro cadenas, cuánto compraban y desde cuándo bajaron | Lista de clientes con cifras y una recomendación concreta |
| **Equipo de campo**, los vendedores | Qué conversación tener esta semana | El nombre de la cadena, su comprador y qué decir | Una ficha por cliente, sin estadística |
| **Ricardo Benavides**, director general | Si autoriza condiciones especiales para las cadenas | Una frase y la decisión que le toca | El titular y la recomendación; el anexo, si lo pide |

Un truco: imagina que quien lee solo tiene el ascensor entre el segundo y el quinto piso. ¿Qué le dirías? Eso es el titular. Y no uses la jerga del análisis con quien no la usa: «la desviación estándar» sobra para un gerente de ventas; sirve «las ventas de cada tienda cambian mucho de mes a mes».

## El gráfico correcto para cada pregunta: comparar, evolucionar, repartir, relacionar y explicar un cambio

Un gráfico bueno **contesta una pregunta de un vistazo**. Elegirlo es mirar la pregunta, no los datos. Camila trae cinco tipos de pregunta, y a cada una le corresponde un gráfico:

- **Comparar** (¿quién vendió más?): **barras** (*bar chart*), una barra por categoría, todas desde cero.
- **Evolucionar** (¿cómo va en el tiempo?): **líneas** (*line chart*), con el tiempo de izquierda a derecha.
- **Repartir** (¿cómo se divide el total?): **barras apiladas** (*stacked bars*), donde cada tramo es una parte y la pila entera, el total.
- **Relacionar** (¿se mueven juntas dos medidas?): **dispersión** (*scatter plot*), un punto por observación.
- **Explicar un cambio** (¿por qué subió o bajó?): **puente** (*waterfall*), del valor inicial al final con una barra por cada causa (cómo se calcula, en el [capítulo 11](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html)).

*Diagrama: **Cada pregunta, su gráfico.** Cinco filas con la pregunta de Camila Rojas, el verbo que la resume y un dibujo del gráfico: comparar regiones, barras desde cero; evolución mensual, líneas; reparto de la venta del sur entre canales, barras apiladas; relación entre temperatura y venta de bebida, dispersión (un punto por mes); por qué cayó el sur, un puente con una barra por causa.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-diagrama-2))

Algunas reglas que ahorran errores:

- **Las barras empiezan en cero**, porque lo que se compara es su largo. Las líneas pueden no empezar en cero si el eje está bien marcado: lo que importa en una línea es la pendiente. La documentación de *From Data to Viz* (enlazada al final) explica este consenso y sus excepciones.
- **Ordena las barras** de mayor a menor, salvo que haya un orden natural (los meses).
- **Cuando hay muchas categorías, barras horizontales**: los nombres largos caben mejor.
- **Una tabla también es un gráfico válido**: cuando el lector necesita la cifra exacta de cada fila, una tabla ordenada le sirve mejor que un dibujo.
- **Menos es más:** una pregunta, un gráfico. Si en un gráfico caben tres historias, está contando ninguna.

> **Laboratorio interactivo: Elige el gráfico**
>
> Seis preguntas de Camila Rojas sobre las ventas de Alimentos Ejemplo y seis tipos de gráfico a elegir (barras, líneas, barras apiladas, dispersión, puente y torta). Elige el que contesta cada pregunta de un vistazo y mira la explicación y el gráfico dibujado con los datos reales de la muestra. Si te equivocas, ves por qué el gráfico elegido no contesta esa pregunta.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-lab-1

**Dónde se dibujan.** Los gráficos se hacen con todas las herramientas del curso. En una **hoja de cálculo** (Excel, LibreOffice Calc, Google Sheets) basta seleccionar la tabla e insertar el gráfico; Excel trae uno de cascada, el nombre que usa para el puente. Las herramientas de **BI** (Power BI, Looker Studio, Metabase) los dibujan conectadas a los datos y se actualizan solas; Power BI también tiene un visual de cascada. En **Python** se usan bibliotecas como `matplotlib` o `plotly`. Y un **asistente de inteligencia artificial** (IA, *artificial intelligence*) puede proponer el gráfico y escribir su código, pero escoge sin conocer a tu lector: tú decides la pregunta y el titular (el capítulo 15 muestra cómo trabajar con él).

## Gráficos que engañan: ejes cortados, tortas de doce porciones, doble eje y colores que no significan nada

Un gráfico puede ser exacto en cada número y engañar en su conjunto. Los engaños no suelen ser mentiras deliberadas: casi siempre son comodidad. Los cinco más comunes:

1. **El eje cortado.** Un gráfico de barras cuyo eje empieza en 600.000 en vez de 0 exagera cualquier diferencia. Con la venta del sur (708.519,50 en 2025 contra 645.897,96 en 2026), la caída real es de 8,8 %; con el eje cortado en 600.000 la barra de 2026 parece medir menos de la mitad de la de 2025, una caída de 57,7 %. Una medida de este abuso es el **factor de exageración** (*lie factor*): el tamaño del efecto en el dibujo dividido por el tamaño del efecto en los datos (descrito en la página de Wikipedia sobre gráficos engañosos). Aquí es de 6,5 veces; un gráfico honesto tiene un factor de 1.
2. **La torta con muchas porciones.** Una **torta** (*pie chart*) reparte un total en ángulos, y los seres humanos leemos mal los ángulos (así lo dice *From Data to Viz*). Con dos o tres porciones se aguanta; con doce, nadie ve cuál es mayor. Con ocho productos, unas barras ordenadas se leen de un vistazo.
3. **El doble eje.** Un gráfico con dos escalas verticales distintas (una a cada lado) permite hacer que dos series cualesquiera «se muevan juntas» al ajustar las escalas. Quien dibuja decide cuándo coinciden. Es mejor dibujar dos gráficos, uno encima del otro.
4. **Los colores que no significan nada.** Si cada barra es de un color diferente y los colores no codifican nada, el lector busca un significado que no existe. Y el rojo de alarma anuncia una crisis antes de que se lea la cifra. Regla: **gris para todo y un color solo para lo que quieres que se mire**.
5. **El tipo de gráfico equivocado.** Una torta para comparar dos años, unas líneas que unen categorías sin orden, una pila de ocho tramos. El gráfico engaña porque **su forma dice algo que los datos no dicen**.

*Diagrama: **Los mismos datos, dos mensajes.** Dos gráficos de barras con la venta del sur: 708.519,50 en 2025 y 645.897,96 en 2026. A la izquierda el eje parte de cero: la barra de 2026 mide 91 % de la de 2025 y se ve una caída de 8,8 %. A la derecha el eje está cortado en 600.000: la barra de 2026 parece medir 42 % de la de 2025, una caída aparente de 57,7 % y un factor de exageración de 6,5 veces.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-diagrama-3))

El laboratorio te deja hacerlo con la misma tabla. Es una buena manera de aprender a desconfiar: tras cortar el eje, ve cuánto cambia la conclusión de quien mira solo el dibujo.

> **Laboratorio interactivo: Gráfico que engaña**
>
> La venta del sur (708.519,50 contra 645.897,96) en un gráfico que puedes cambiar: corta el eje con el deslizador, cambia entre barras, línea y torta, y mueve los colores. Dos barras comparan lo que dicen los datos con lo que ve un lector que mira solo el dibujo, con el factor de exageración. Ninguna cifra cambia: solo cambia cómo se dibuja.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-lab-2

Una advertencia que protege a quien cuenta: **engañar sin querer también es un error**. Si presentas un gráfico con el eje cortado y alguien lo descubre, el costo es la confianza en todos tus gráficos siguientes. Los detalles éticos (periodo elegido, gráfico elegido, datos omitidos) están en el [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html).

## Titular el gráfico con la conclusión, no con el nombre de la medida

Mira dos títulos para el mismo gráfico. «Ventas por región y canal, septiembre a noviembre» describe lo que el gráfico contiene: el lector tiene que descubrir qué hay que mirar. «Cuatro cadenas explican toda la caída del sur» dice lo que el gráfico **demuestra**: el lector lo mira ya sabiendo qué buscar. El primero es una etiqueta; el segundo, un titular.

*Diagrama: **Un puente con su titular.** La venta del sur parte de 708.519,50 en septiembre a noviembre de 2025. Las cuatro cadenas grandes restan 113.610,09; las otras 17 cadenas suman 23.327,93; los distribuidores suman 32.029,74; las tiendas restan 4.701,78 y la tienda en línea suma 332,66. Termina en 645.897,96. El titular es la conclusión: «Las cuatro cadenas grandes explican toda la caída del sur». Abajo, una frase por cada dato clave.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-diagrama-4))

Fíjate en cómo ayuda el diseño. Los cinco pasos de un buen gráfico con titular:

- **El titular dice la conclusión** con el sujeto y el número («explican toda la caída», no «Ventas por canal»).
- **El subtítulo dice qué se mide**: sus unidades, el periodo, el origen («Venta del sur, US$, muestra de 1.000 clientes»).
- **El color enfatiza**: todo en gris, salvo la barra de las cuatro cadenas, en un color fuerte. El ojo va solo adonde quieres.
- **Las etiquetas están en el dibujo**: el valor sobre la barra y el nombre bajo ella, sin leyendas lejanas.
- **Sobra lo que no ayuda**: fuera las líneas de cuadrícula de más, el fondo con relleno y las sombras.

Con los datos de la muestra, el titular podría haber sido otro y más llamativo («El sur cayó 8,8 %»), y sería verdad, pero no ayudaría a decidir: no dice dónde actuar. El titular que ayuda es el que contesta el «¿por qué?», y el puente es el gráfico que lo sostiene. Un titular debe ser además **exacto**: aquí no valen las cifras redondas que suenan mejor. Las cuatro cadenas restan 113.610,09, más que la caída total del sur (62.621,54), porque los distribuidores y las demás cadenas compensaron una parte. «Toda la caída y algo más» es lo que dicen los datos.

### Práctica (en el navegador): Arma con Python las cifras del informe del sur

**Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.** En una consola de Python en el navegador, sin instalar nada, calculas las cifras del puente del sur: la venta de cada trimestre, lo que aportó cada grupo de clientes y lo que habría pasado sin las cuatro cadenas grandes. Son los números del titular. Si nunca has usado la consola, el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica paso a paso cómo abrirla y pegar el código.

1. Abre [pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html) y espera la bienvenida.
2. Carga los datos y convierte la fecha:

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
df["fecha"] = pd.to_datetime(df["fecha"])
```

3. Deja solo el sur y marca los grupos (las cuatro cadenas grandes aparte):

```
sur = df[df.region == "Sur"].copy()
grandes = ["C0036", "C0054", "C0065", "C0076"]
sur["grupo"] = sur.canal.mask(sur.canal == "cadenas", "otras cadenas")
sur["grupo"] = sur.grupo.mask(sur.cliente_id.isin(grandes), "4 cadenas grandes")
```

4. Calcula el trimestre de septiembre a noviembre de cada año y el cambio total:

```
def trimestre(t, año):
    return t[(t.fecha >= f"{año}-09-01") & (t.fecha <= f"{año}-11-30")]
a, b = trimestre(sur, 2025), trimestre(sur, 2026)
total_a, total_b = a.venta.sum(), b.venta.sum()
print(round(total_a, 2), round(total_b, 2), round((total_b / total_a - 1) * 100, 1))
```

5. Calcula lo que aportó cada grupo, que son las barras del puente:

```
cambio = b.groupby("grupo").venta.sum() - a.groupby("grupo").venta.sum()
puente = cambio.round(2)
print(puente.sort_values())
print(round(puente.sum(), 2))
```

**Qué observar:** (1) El sur pasa de 708.519,50 a 645.897,96, una baja de 8,8 %. (2) El grupo «4 cadenas grandes» aporta −113.610,09, más que toda la caída (−62.621,54): las demás barras suman +50.988,55 (otras cadenas +23.327,93; distribuidores +32.029,74; tiendas −4.701,78; en línea +332,66). (3) La suma de las cinco barras es exactamente la variación total: ese es el control del puente. (4) Si calculas el sur sin las cuatro cadenas (de 562.112,00 a 613.100,55), crece 9,1 %. Es la frase «sin ellas, el sur habría crecido» del informe. Antes de dibujar, ya tienes el titular.

## La recomendación: acción, responsable, plazo, impacto esperado y lo que no se sabe todavía

Un hallazgo sin recomendación es una noticia; con ella, es un plan. Pero «deberíamos mejorar la relación con las cadenas» no es una recomendación: nadie sabe quién hace qué ni cuándo. Una recomendación que se puede ejecutar tiene **cinco partes**:

1. **Acción:** qué se va a hacer, en un verbo concreto. «Renegociar el espacio en góndola con las cuatro cadenas grandes del sur».
2. **Responsable:** una persona, con nombre, no un área. «Marcela Bustos, gerenta comercial».
3. **Plazo:** una fecha, no «pronto». «Primera visita esta semana; propuesta antes del 31 de enero de 2027».
4. **Impacto esperado:** cuánto vale acertar, con la cifra y su base. «Recuperar la mitad de lo perdido valdría unos US$56.800 por trimestre en la muestra».
5. **Lo que no se sabe todavía:** la parte honesta. «No sabemos por qué perdieron el espacio ni si lo recuperarán».

*Diagrama: **Las cinco partes de una recomendación.** Cinco filas con el ejemplo del sur: acción (renegociar el espacio en góndola con las cuatro cadenas grandes), responsable (Marcela Bustos, gerenta comercial), plazo (primera visita esta semana y propuesta antes del 31 de enero de 2027), impacto esperado (unos US$56.800 por trimestre en la muestra si se recupera la mitad) y lo que no se sabe (por qué perdieron el espacio y si lo recuperarán). Abajo, quién decide: Ricardo Benavides, solo si hay que ofrecer condiciones especiales.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html#14-diagrama-5))

La última parte es la que más cuesta y la que más credibilidad da. Un análisis que dice «sé todo» pierde la confianza apenas aparece una excepción; uno que dice «esto sé y esto no» deja claro dónde seguir. Los datos del sur muestran *qué* pasó (cuatro cadenas compran mucho menos desde agosto) y no *por qué*: eso solo lo sabe quien hable con ellas. El análisis termina en una buena pregunta para la conversación, y esa pregunta es parte de la recomendación.

Otras buenas prácticas: da **una recomendación principal** y, si hace falta, una alternativa, no diez; pon **el costo de no hacer nada** (cuatro cadenas que siguen comprando mucho menos cada mes), y deja a quien decide **una forma sencilla de decir que sí**: «Si estás de acuerdo, Marcela empieza el lunes».

> **En la práctica.** Muchos equipos usan una plantilla fija de una página con los cinco bloques del informe y las cinco partes de la recomendación, y la conservan igual todos los meses. Así quien decide sabe dónde buscar cada cosa y el analista no pierde horas en el formato. Si trabajas con un asistente de IA, puedes pedirle que ordene tu hallazgo en esa estructura y revisar que el titular lleve el número correcto: la IA ordena, tú verificas cada cifra.

### Práctica (en el navegador): Recorre el árbol de decisión de gráficos de *From Data to Viz*

No necesitas registrarte. Abre [data-to-viz.com](https://www.data-to-viz.com/) y, en otra pestaña, el laboratorio «Elige el gráfico» que acabas de hacer.

1. En la página principal, elige el tipo de dato que tienes: por ejemplo, «Numeric» (una medida) o «Num & Cat» (una medida por categoría), y sigue las ramas del árbol hasta los gráficos que propone.
2. Haz lo mismo con «Time series» y compara cuáles recomienda para una medida en el tiempo.
3. Abre la sección «Caveats» y lee las fichas sobre el eje cortado, el doble eje y las tortas.
4. Para cada una de las seis preguntas del laboratorio, escribe qué rama del árbol tomarías y qué gráfico recomienda.

**Qué observar:** si el catálogo recomienda para cada pregunta el mismo gráfico que el capítulo, y qué errores comunes marca para cada uno. Observa también que el árbol parte del **tipo de dato** y este capítulo parte de la **pregunta**: dos caminos que deberían llegar al mismo gráfico.

La idea clave: **Un análisis que no se entiende no cambia nada: el gráfico y el mensaje existen para que quien decide pueda actuar en cinco minutos.**

### Pruébate

- **¿Qué va primero en un informe y por qué?**
  Respuesta: La conclusión (el titular), porque quien decide casi nunca lee todo: si solo lee el principio, ya sabe qué pasa. El detalle y el método van después o en el anexo.
- **¿Qué gráfico usarías para explicar por qué cayó el sur y qué lo hace mejor que dos barras?**
  Respuesta: Un puente: parte del valor inicial, resta o suma lo que aportó cada causa y llega al final. Dos barras muestran que cayó; el puente muestra qué grupo lo explica.
- **¿Por qué las barras deben empezar en cero y las líneas pueden no hacerlo?**
  Respuesta: En las barras se compara el largo, que solo es proporcional a la cifra si parte de cero. En una línea importa la pendiente y la posición relativa, y el eje marcado deja claro dónde empieza.
- **La caída real del sur es de 8,8 % y un gráfico con el eje cortado parece mostrar 57,7 %. ¿Cuál es el factor de exageración?**
  Respuesta: 57,7 / 8,8 = unas 6,5 veces. Un gráfico honesto tiene un factor de 1.
- **¿Qué le falta a «mejoremos la relación con las cadenas» para ser una recomendación?**
  Respuesta: Una acción concreta, un responsable con nombre, un plazo, un impacto esperado con su base y lo que todavía no se sabe.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **relación datos-tinta** (*data-ink ratio*) y qué le dice a quien diseña un gráfico?
   Pista: busca «data-ink ratio Tufte».
2. ¿Qué son las **múltiples pequeñas** (*small multiples*) y cuándo sustituyen a un gráfico con muchas series?
   Pista: busca «small multiples gráfico».
3. ¿Qué colores se usan para quienes no distinguen el rojo del verde (**daltonismo**) y cómo se comprueba un gráfico?
   Pista: busca «paletas accesibles daltonismo gráficos».
4. ¿Qué es un **gráfico de bala** (*bullet chart*) o un **gráfico de gauge** y por qué algunos expertos desaconsejan los medidores de tablero?
   Pista: busca «bullet chart vs gauge».
5. ¿Qué tamaño de letra y de gráfico se recomienda para proyectar en una sala?
   Pista: busca «diseño de diapositivas con datos legibilidad».

### Para saber más

- [From Data to Viz: árbol de decisión para elegir un gráfico (inglés)](https://www.data-to-viz.com/) · catálogo gratuito
- [From Data to Viz: errores comunes (caveats): eje cortado, doble eje, tortas (inglés)](https://www.data-to-viz.com/caveats.html) · catálogo gratuito
- [Financial Times: Visual Vocabulary, un gráfico para cada relación entre datos (inglés)](https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary) · guía
- [Wikipedia: gráficos engañosos, con el factor de exageración (inglés)](https://en.wikipedia.org/wiki/Misleading_graph) · referencia
- [Storytelling with Data: recursos y formación sobre narración con datos (inglés)](https://www.storytellingwithdata.com/) · sitio
- [Microsoft: crear un gráfico de cascada en Excel](https://support.microsoft.com/es-es/office/crear-un-gr%C3%A1fico-de-cascada-8de1ece4-ff21-4d37-acd7-546f5527f185) · documentación
- [Microsoft: gráficos de cascada en Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-waterfall-charts) · documentación
- [Curso «Árboles de valor»: del indicador al EBITDA](https://aaramirez.github.io/arboles-de-valor/) · curso hermano
