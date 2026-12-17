---
titulo: "Herramientas del análisis y la IA como analista"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas del análisis y la IA como analista

*Camila Rojas le pregunta a Tomás Quintero por qué usa tanto SQL y tableros si ella puede pegarle la tabla a un asistente de IA y preguntarle. Tomás no dice que no: le enseña cuándo sirve cada herramienta (la hoja de cálculo, el tablero de BI, SQL, Python con pandas y la IA), cómo se le hace una pregunta a un asistente y, sobre todo, cómo se comprueba lo que contesta. Este capítulo hace tres laboratorios y dos prácticas, una con código en el navegador y otra con el asistente que uses.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (una empresa ficticia), vio en una charla que alguien subía una tabla a un asistente de **inteligencia artificial** (IA, *artificial intelligence*) y recibía el análisis en segundos. Le escribe a **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI): «¿Para qué tanto **SQL** (*Structured Query Language*, lenguaje estructurado de consulta) y tanto tablero? ¿Por qué no le pego las ventas a la IA y listo?». Tomás sonríe. No tiene nada contra la IA: la usa. Pero sabe que una herramienta rápida que a veces se equivoca sin avisar es peligrosa justo porque casi siempre acierta. Este capítulo recorre las herramientas del análisis, ubica a la IA entre ellas y deja un método para usarla sin creerle todo. Antes, dos repasos: en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) aprendiste a usar la consola de Python del navegador (Pyodide), y en el [capítulo 5](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html), a preguntarle a una tabla con SQL. Después de este viene el último: los errores y la ética del análisis.

## La caja de herramientas: la llave inglesa no sirve para todos los tornillos

Un buen carpintero no usa el martillo para todo. Tiene serrucho, lija, taladro y, a veces, un amigo con un torno. Elige según la pieza: cuánta madera, si lo va a repetir cien veces o una sola, si es para su casa o para vender.

> **Imagínalo así.** La caja de herramientas del carpintero. Cada herramienta del análisis resuelve bien un tipo de trabajo. La **hoja de cálculo** es el lápiz y el papel: rápida para pensar. El **tablero de BI** es el cartel en la pared: lo ve todo el mundo y se actualiza solo. **SQL** es el pedido al almacén: trae exactamente lo que pides, aunque sean millones de filas. **Python** es el taller propio: haces lo que quieras y puedes repetirlo. Y la **IA** es un ayudante rápido, que propone y explica, pero al que hay que revisarle el trabajo.

Para elegir, Tomás se hace cuatro preguntas, siempre las mismas:

1. **¿Cuántos datos hay?** Mil filas caben en cualquier parte; diez millones, no.
2. **¿Con qué frecuencia se necesita?** Una vez, cada mes o todo el tiempo al día.
3. **¿Quién lo va a ver?** Solo tú, tu equipo o media empresa.
4. **¿Tiene que poder repetirse y revisarse?** Una exploración se puede perder; un informe de cierre de mes, no.

*Diagrama: **Mapa de herramientas.** Cinco tarjetas (hoja de cálculo, BI, SQL, Python con pandas y asistente de IA), cada una con tres líneas: cuántos datos aguanta, cómo se repite el trabajo y quién lo ve, y en qué es fuerte. La hoja gana en explorar rápido, el tablero en mostrarlo a muchos, SQL y Python en grandes volúmenes y en repetir, y la IA en proponer y explicar (su tarjeta va resaltada porque siempre se verifica).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-diagrama-1))

Pruébalo con las cuatro preguntas. Cambia una respuesta cada vez y mira cómo cambia la recomendación: la herramienta ideal depende de la respuesta, no de la moda.

> **Laboratorio interactivo: ¿Qué herramienta uso?**
>
> Responde cuatro preguntas sobre un trabajo de análisis (cuántos datos, con qué frecuencia, quién lo va a ver y si debe poder repetirse) con botones. Mira las barras de puntaje de las cinco herramientas, cuál queda primera y el motivo escrito. Cambia una respuesta a la vez para ver cuándo la recomendación salta de la hoja al tablero, a SQL o a Python.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-lab-1

Una advertencia que Tomás repite: **casi nunca se usa una sola**. Un flujo común es traer los datos con SQL, limpiarlos con Python o la hoja, y mostrarlos en un tablero. Elegir una herramienta es decidir qué parte del camino hace cada una.

## La hoja de cálculo: explorar rápido, y los límites de las filas, de las versiones y de la repetición

La **hoja de cálculo** (*spreadsheet*: Excel, LibreOffice Calc y Google Sheets son ejemplos del mercado) es la herramienta que casi todos conocen. Para explorar no tiene rival: abres un archivo, ordenas, filtras, haces una **tabla dinámica** (*pivot table*, capítulo 5) y en cinco minutos sabes qué forma tienen los datos. Para una pregunta de una vez, con pocos datos y para ti, suele ser la mejor opción.

Sus límites son tres, y conviene conocerlos antes de que aparezcan.

**Límite 1: el tamaño.** Una hoja de Excel admite 1.048.576 filas (según las [especificaciones y límites que publica Microsoft](https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3)), y Google Sheets, a diciembre de 2026, hasta 20 millones de celdas por archivo (según la [ayuda de Google Drive](https://support.google.com/drive/answer/37603)). La muestra del curso, de 46.919 líneas de pedido, cabe sobrada: ocupa 4,5 % de una hoja de Excel. Pero el tablero de la empresa completa registra 83.300 pedidos en un solo mes, y con las 2,4 líneas por pedido de la muestra serían unas 199.000 líneas al mes (una estimación): a ese ritmo la hoja se llena en unos cinco meses.

*Diagrama: **Cuántas filas caben contra cuántas hay.** Cuatro barras horizontales en la misma escala: la muestra del curso (46.919 filas, una barra apenas visible), el formato antiguo .xls (65.536), un mes de pedidos de toda la empresa (unas 199.000, estimadas) y el límite de una hoja de Excel actual (1.048.576). Debajo, el cálculo del mes: 83.300 pedidos por unas 2,4 líneas cada uno.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-diagrama-2))

Y no es solo teoría. En octubre de 2020 las autoridades sanitarias de Inglaterra perdieron casos de COVID-19 en sus cifras porque el programa que reunía los resultados usaba el formato antiguo de Excel (.xls), con un tope de unas 65.000 filas por hoja, y los casos de más «simplemente se dejaron fuera», según [la crónica de la BBC](https://www.bbc.com/news/technology-54423988). Nadie vio un error en pantalla: la hoja se llenó y siguió funcionando.

**Límite 2: las versiones.** `ventas_final.xlsx`, `ventas_final_v2.xlsx`, `ventas_final_v2_REAL.xlsx`. Cuando hay varias copias circulando, nadie sabe cuál es la buena. Un tablero o un programa tienen una sola fuente; una hoja, tantas como correos reenviados.

**Límite 3: la repetición y la revisión.** Una fórmula arrastrada hasta la fila equivocada no avisa. El caso más citado es el de un artículo económico de 2010 sobre deuda pública y crecimiento: tres economistas que revisaron su hoja de cálculo en 2013 encontraron errores de codificación y la exclusión de datos disponibles, y al corregirlos el crecimiento promedio de los países con deuda alta pasó de −0,1 % a 2,2 % (según el resumen de [Wikipedia sobre el artículo](https://en.wikipedia.org/wiki/Growth_in_a_Time_of_Debt)). Una hoja es difícil de revisar porque la lógica está repartida en celdas.

Esto no significa «no uses hojas»: significa usarlas para explorar, y cuando lo que descubras tenga que repetirse cada mes o ser revisado por otros, pasarlo a algo que deje escritos los pasos.

## BI: Power BI, Looker Studio y Metabase como ejemplos del mercado

El **BI** (*Business Intelligence*, inteligencia de negocios) es el conjunto de herramientas que conectan datos, los modelan y los muestran en **tableros** (*dashboards*). Tres ejemplos del mercado, entre muchos: **Power BI** (de Microsoft), **Looker Studio** (de Google, gratuito) y **Metabase** (de código abierto, que se puede instalar en la empresa). Los tres hacen más o menos lo mismo, con matices de precio, control y facilidad que cambian cada año.

Por ejemplo, una herramienta de BI se conecta al **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa: donde se factura y se lleva el inventario), al **CRM** (*Customer Relationship Management*, gestión de la relación con clientes: la ficha de los clientes de los vendedores) y a la tienda en línea.

*Diagrama: **Las capas de una herramienta de BI.** De arriba abajo, cinco bloques unidos por flechas: las fuentes (el ERP, el CRM y la tienda en línea), la conexión (los datos llegan solos, sin copiar), el modelo («venta» definida una sola vez), el tablero (hecho en Power BI, Looker Studio o Metabase) y quien decide (Valeria Saavedra, que mira el tablero de Tomás).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-diagrama-3))

Una herramienta de BI tiene siempre las mismas capas:

- **Conexión**: se enlaza a los sistemas (o al almacén de datos, *data warehouse*) y trae los datos sola, cada hora o cada día. Nadie copia y pega.
- **Modelo**: la parte menos vistosa y más importante. Aquí se dice qué es una «venta» (¿con o sin impuestos?), qué es un «cliente activo» y cómo se unen las tablas (capítulo 4). Se escribe **una vez**, y todos los tableros usan esa misma definición. Si no se hace, cada persona calcula su «venta» y aparecen dos cifras para lo mismo: en Alimentos Ejemplo, la directora financiera presenta 200.000 clientes activos y la gerenta comercial, 231.500, como cuenta el curso [Ciclo de vida y gobierno del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/).
- **Tablero**: los gráficos, las tarjetas y los filtros con que ve el resultado quien decide. El «Ventas · noviembre 2026» de Tomás es uno: US$8,3 millones, 83.300 pedidos y margen bruto de 40 %.

El BI gana cuando muchas personas necesitan ver lo mismo y al día. Pierde en dos cosas: no es la herramienta para descubrir qué preguntar (para eso, la hoja o SQL) y un tablero hermoso con un modelo flojo solo hace más convincente un error. La construcción de tableros se enseña en el curso «[Tableros de indicadores](https://aaramirez.github.io/tableros-de-indicadores/temario.html)». Y si lo que quieres es que una IA te construya una página interactiva a partir de tus datos, mira «[Artefactos interactivos en Claude](https://aaramirez.github.io/artefactos-en-claude/)».

## SQL y Python con pandas: cuando los datos son grandes o el análisis se repite

**SQL** y **Python** con **pandas** (la biblioteca de Python para trabajar con tablas) son las herramientas de «el taller»: más trabajo para empezar, pero se pueden **repetir** y **revisar**. Cada paso queda escrito. Sirven cuando los datos son grandes, cuando hay que repetir el análisis cada semana o cuando otra persona debe poder comprobarlo.

La misma pregunta, «¿cuánto vendió cada región?», se escribe así:

```
SELECT region, SUM(venta) FROM ventas GROUP BY region ORDER BY 2 DESC
```

```
df.groupby("region").venta.sum().sort_values(ascending=False)
```

La primera línea es SQL y la segunda, pandas. Dicen lo mismo: agrupa por región, suma la venta y ordena de mayor a menor. Se escriben una vez y se pueden volver a correr mañana con datos nuevos. Eso es lo que la hoja de cálculo no hace bien.

¿Dónde se corren? Hay dos caminos sin instalar nada difícil:

- **En el navegador**, con herramientas públicas, gratuitas y sin registro: la consola de Python de **Pyodide** (la que usas desde el capítulo 4) y un cuaderno de SQLite como sqlime.org.
- **En tu computadora**, con Python instalado. En Windows, macOS o Linux, un solo comando instala pandas:

```
# Windows
py -m pip install pandas

# macOS y Linux
python3 -m pip install pandas
```

Para este curso basta el navegador. La programación en Python se estudia a fondo en «[Programación en Python](https://aaramirez.github.io/programacion-python/)»; el modelo relacional y el SQL completo, en «[Bases de datos](https://aaramirez.github.io/bases-de-datos/)».

### Práctica (en el navegador): Calcula tú la respuesta de referencia en la consola de Python del navegador

*Esta sección tiene código; si no programas, lee este primer párrafo y salta a la siguiente sección.* En la práctica del final de este capítulo le vas a pedir a un asistente de IA un total por región. Aquí obtienes primero la respuesta de referencia con pandas, para poder compararla. Abre la consola de Pyodide ([pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html)), pega estos bloques, uno por uno (el paso a paso de la consola está en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)), y pulsa Entrar después de cada línea.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
```

```
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
```

```
len(df), round(df.venta.sum(), 2)
```

```
df.groupby("region").venta.sum().round(2).sort_values(ascending=False)
```

```
df.head(29).groupby("region").venta.sum().round(2)
```

**Qué observar:** (1) el archivo tiene 46.919 filas y suma US$20.644.426,64; (2) por región: Norte 7.683.411,62, Centro 7.527.594,66 y Sur 5.433.420,36; (3) la última línea suma solo las primeras 29 filas (las que cabrían al pegar las primeras 30 líneas del archivo en un chat): ahí el Sur sale primero, con 8.557,20, y el total es apenas 16.121,00. Con una porción chica del archivo, el orden de las regiones es otro. Guarda estas cifras: son tu referencia.

## La IA como analista: subir una tabla y preguntarle en español, o pedirle el código y el SQL

Un **asistente de IA** (*AI assistant*) como Claude, ChatGPT, Gemini o Copilot, por citar ejemplos públicos, está hecho con un **modelo de lenguaje** (*large language model*, LLM): un programa entrenado con enormes cantidades de texto para producir la continuación más probable de una frase. Eso lo vuelve sorprendentemente útil y explica su defecto principal: **produce texto que suena correcto**, no necesariamente cálculos que lo son.

> **Imagínalo así.** El practicante brillante y confiado. Imagina a un practicante que entiende cualquier pregunta, contesta en segundos y nunca dice «no sé». Casi siempre acierta. Pero cuando se equivoca, lo hace con la misma seguridad con que acierta, y no se nota por el tono. Con él trabajas bien si le pides que te muestre sus cuentas y las compruebas tú.

Hay tres maneras de usarla como analista, de menos a más segura:

1. **Preguntarle directo a una tabla** (subir o pegar los datos y preguntar «¿cuánto vendió cada región?»). Es la más cómoda y la más arriesgada. Si el asistente no ejecuta código (qué hace exactamente depende del producto, el plan y la fecha), «calcula» como quien suma de cabeza una columna larga: puede fallar sin avisar. Si sí lo ejecuta, la cuenta es real, pero la pregunta que respondió puede no ser la tuya.
2. **Pedirle el código o el SQL** («escríbeme la consulta SQL que da la venta por región»). Mucho más segura: tú corres la consulta en tu herramienta y el resultado sale de los datos, no de la memoria del asistente. Por eso en el capítulo 5 se recomendó leer el SQL antes de confiar en él.
3. **Pedirle que explique** un resultado, una fórmula o un código ajeno («¿qué hace esta consulta?»). Útil para aprender, siempre que lo que explique se pruebe.

La calidad de la respuesta depende, sobre todo, de la calidad de la pregunta. Lo que aprendiste en el capítulo 1 sirve aquí sin cambios: una pregunta con **población**, **periodo**, **medida** y **comparación** da una respuesta comprobable. Una vaga obliga al asistente a adivinar, y adivina sin decirlo.

> **Laboratorio interactivo: Mejora la pregunta**
>
> Empiezas con la pregunta vaga «¿cómo van las ventas?». Con cuatro selectores agregas población, periodo, medida y comparación. Mira cómo se escribe tu pregunta, qué contesta el asistente (una respuesta escrita de antemano, sin IA conectada) y cuántos supuestos escondidos le quedaron. Cada elemento que agregas elimina una suposición y deja una cifra que puedes comprobar.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-lab-3

## Verificar sus respuestas: recalcular a mano, pedir el cómo, probar con un caso conocido y desconfiar de lo que suena demasiado bien

Verificar no es desconfiar de todo: es tener cuatro comprobaciones rápidas que se hacen en minutos. Tomás las aplica a cada cifra que va a usar.

1. **Recalcula un dato a mano.** Elige una cifra y calcúlala tú con otra herramienta: un `SUM` en SQL, una tabla dinámica, la consola de pandas. Si coincide, sube la confianza en el resto; si no, hay un problema.
2. **Pídele que muestre cómo lo calculó.** «¿Qué filtros aplicaste? ¿Qué hiciste con las filas vacías? ¿Qué código ejecutaste?». Un buen asistente muestra el código o la consulta. Si no, la cifra no es comprobable.
3. **Pruébalo con un caso conocido.** Antes de preguntarle algo nuevo, pregúntale algo cuya respuesta ya sabes (por ejemplo, el total de la muestra, US$20.644.426,64). Si falla en lo que sabes, no le creas en lo que no.
4. **Desconfía de lo que suena demasiado bien.** Una causa ordenada («bajaron por el sabor») sin ninguna columna que la respalde, una conclusión redonda o una cifra con muchos decimales que no estaba en los datos son señales de alarma.

*Diagrama: **Las cuatro comprobaciones.** Cuatro tarjetas con un ejemplo: recalcula a mano (SUM por región; el Norte debe dar 7.683.411,62), pídele el cómo (que muestre código, filtros y supuestos), prueba un caso conocido (el total de la muestra, US$20.644.426,64) y desconfía de lo bonito («bajó por el sabor»: ¿qué columna lo dice?). Debajo, la regla: si una comprobación falla, la respuesta aún no se usa.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-diagrama-4))

Ahora hazlo tú. Lee cinco respuestas de un asistente a preguntas de Tomás sobre las ventas de la muestra y decide cuáles resisten. Después de cada elección verás el cálculo que la confirma o la desmiente.

> **Laboratorio interactivo: Verifica a la IA**
>
> Cinco respuestas escritas de antemano de un asistente sobre la muestra de Alimentos Ejemplo. Para cada una eliges «Resiste» o «No resiste». Al elegir ves la comprobación (la consulta o el cálculo) que la confirma o la desmiente, y un marcador te dice cuántas llevas bien. Puedes empezar de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-lab-2

Mira lo que enseña el laboratorio: dos de las tres respuestas que fallan traen **cifras exactas**. El error no está en el número sino en la pregunta que contestó (el orden «sin filtro» en lugar del filtro, la media en lugar de la mediana). Por eso la verificación no es solo sumar: es comprobar que la cifra responde a *tu* pregunta.

### Práctica (en el navegador): Pídele a un asistente de IA un total por región y compáralo con tu referencia

**Sin datos confidenciales:** los datos de este curso son sintéticos y públicos, así que puedes pegarlos en cualquier asistente. Nunca hagas lo mismo con datos reales de clientes de tu empresa sin permiso. Abre el asistente de IA que uses. (a) Descarga [ventas-ejemplo.csv](https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.csv), ábrelo en un editor de texto, copia las primeras 30 líneas (el encabezado y 29 filas) y pégalas en el chat con esta pregunta: «Con estas filas, dame la venta total por región y dime qué supuestos hiciste». (b) Si tu asistente permite adjuntar archivos, adjunta el archivo completo y pregunta: «Dame la venta total por región de todo el archivo, dime cómo la calculaste y cuántas filas procesaste». Compara las cifras con las de tu consola de Pyodide.

**Qué observar:** (1) en (a), si su cifra coincide con la que obtuviste con `df.head(29)` (Centro 3.821,40, Norte 3.742,40 y Sur 8.557,20) y si avisó que eran solo 29 filas y no la venta total de la empresa; (2) en (b), si su cifra coincide con la del `groupby` completo (Norte 7.683.411,62, Centro 7.527.594,66 y Sur 5.433.420,36) y si dijo cuántas filas procesó (deben ser 46.919); (3) qué supuesto dijo haber hecho (por ejemplo, tratar `venta` como dinero o ignorar filas) y si su explicación del cálculo se parece a lo que hizo tu `SUM`. Las respuestas de un asistente cambian de una vez a otra: si no coincide, pídele que muestre el código que ejecutó y compáralo línea por línea.

## Riesgos: números inventados, supuestos ocultos, datos confidenciales y la caja negra

Cuatro riesgos, todos manejables si se conocen:

- **Números inventados.** El asistente puede escribir una cifra que no sale de ninguna parte, con el mismo aplomo que una real. Se llama **alucinación** (*hallucination*). Un asistente que no ejecutó código y te da un total con muchos decimales debería encender la alarma.
- **Supuestos ocultos.** Decide por ti cuando la pregunta es ambigua: qué periodo, qué moneda, qué hacer con los vacíos. Es el defecto del laboratorio anterior. La defensa es doble: preguntar bien (población, periodo, medida, comparación) y pedirle que enumere sus supuestos.
- **Datos confidenciales.** Cuando subes una tabla a un asistente externo, esos datos salen de la empresa. Las tablas de clientes, precios o salarios no se suben sin permiso: la política de tu empresa manda, y la respuesta puede estar en el área de protección de datos (el fondo, en «[Protección de datos](https://aaramirez.github.io/proteccion-de-datos/)»). Una salida es probar con datos sintéticos, como los de este curso, o con una versión agregada que no identifique a nadie.
- **La caja negra.** Si no sabes cómo llegó el asistente a una cifra y nadie puede reproducirla, no puedes defenderla frente a Valeria Saavedra. Una cifra que no se puede explicar no se puede presentar. Y si el análisis depende cada vez más de una herramienta que no controlas, cambia el proveedor o el modelo y cambian tus resultados. De ahí que el código y la consulta valgan: quedan escritos y se pueden repetir aunque cambie el asistente.

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: alguien del área comercial sube a un asistente externo un extracto con clientes y precios de lista para pedirle un resumen. El resumen es útil y rápido, y nadie se acuerda de preguntar si esos datos podían salir de la empresa. Los equipos que lo manejan bien hacen dos cosas desde el principio: acuerdan qué tipo de datos se puede subir a qué herramienta, y sustituyen los identificadores por códigos antes de preguntar. La lección: la velocidad de la IA hace que el permiso se olvide, y por eso hay que escribirlo antes de empezar.

## Un flujo de trabajo recomendado: tú formulas la pregunta, la IA propone el análisis, tú verificas y decides

Todo lo anterior cabe en un flujo de cuatro pasos, con la responsabilidad repartida de forma clara:

1. **Tú formulas la pregunta**, con población, periodo, medida y comparación, y sin datos confidenciales.
2. **La IA propone el análisis**: el código, la consulta, la explicación, con sus supuestos a la vista.
3. **Tú verificas**: recalculas una cifra, pruebas un caso conocido, lees los supuestos.
4. **Tú decides** (y contestas por la decisión): si las cifras coinciden, sigues; si no, corriges la pregunta o descartas la respuesta.

*Diagrama: **El flujo con la IA.** Diagrama de secuencia con tres participantes: Tomás, el asistente de IA y los datos. ① Tomás pregunta con población, periodo, medida y comparación. ② El asistente propone el análisis con el código o el SQL y sus supuestos. ③ Tomás corre el código o recalcula a mano sobre los datos. ④ Los datos devuelven la cifra de referencia. ⑤ Tomás compara las dos cifras: si coinciden, decide; si no, corrige o descarta. Debajo, el reparto: tú formulas, la IA propone, tú verificas y decides.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html#15-diagrama-5))

El reparto no es burocracia: es la forma de aprovechar la velocidad del asistente sin perder el control del análisis. La IA acelera dos pasos (proponer y explicar); los otros dos, la pregunta y la verificación, siguen siendo de quien decide. Y recuerda lo que viste en los capítulos anteriores: una IA no sabe qué decisión hay detrás de la pregunta (capítulo 1), no distingue por sí sola correlación de causa (capítulo 7) y no decide cómo contar el hallazgo (capítulo 14). Eso lo pones tú.

La idea clave: **La IA acelera el análisis, pero la responsabilidad de la pregunta y de la verificación sigue siendo de quien decide.**

### Pruébate

- **Camila quiere un tablero que vea toda la gerencia y que se actualice solo cada día. ¿Qué herramienta del capítulo le conviene, y por qué no una hoja de cálculo?**
  Respuesta: Un tablero de BI: se conecta a los datos, se actualiza solo y se comparte con un enlace. La hoja no se actualiza sola, se copia en versiones y no ofrece una definición única de las cifras.
- **Un asistente de IA que no ejecutó código te da el total de ventas con cuatro decimales. ¿Qué haces antes de usarlo?**
  Respuesta: Recalcularlo con otra herramienta (por ejemplo, un SUM en SQL o pandas) y pedirle que muestre cómo lo calculó. Una cifra tan precisa y sin cálculo visible puede ser inventada.
- **¿Por qué pedirle a una IA el SQL es más seguro que pedirle directamente la cifra?**
  Respuesta: Porque la consulta la corres tú sobre los datos, y el resultado sale de ellos, no de lo que el asistente «recuerde» o estime. Además, la consulta queda escrita y se puede revisar y repetir.
- **Un asistente te contesta que «el Norte vende más en las cadenas» con una cifra exacta del Norte. ¿Por qué la cifra correcta no basta para confiar?**
  Respuesta: Porque puede responder otra pregunta: en el laboratorio, la cifra del Norte era exacta pero el orden era el de todos los canales, y con solo cadenas lidera el Centro. Hay que comprobar que la cifra responde tu pregunta (el filtro y el periodo), no solo que esté bien sumada.
- **¿Qué cuatro elementos debe tener una pregunta para un asistente de IA y qué pasa si falta uno?**
  Respuesta: Población, periodo, medida y comparación. Si falta uno, el asistente decide por ti (todo el periodo, dólares en vez de cajas, sin comparar) y rara vez lo dice, así que la cifra puede ser correcta para su suposición y no para la tuya.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuaderno de Jupyter (*Jupyter notebook*) y en qué se parece a una hoja de cálculo?
   Pista: busca «Jupyter notebook para analistas» y mira cómo mezcla texto, código y resultados.
2. ¿Qué es el control de versiones (por ejemplo, Git) y qué problema de las copias «final_v2» resuelve?
   Pista: busca «Git para no programadores».
3. ¿Qué es una capa semántica (*semantic layer*) en BI y por qué ayuda a que todos usen la misma definición de «venta»?
   Pista: busca «semantic layer BI definición de métricas».
4. ¿Qué diferencia hay entre consultar los datos «en vivo» y trabajar con un «extracto» en una herramienta de BI?
   Pista: busca «DirectQuery contra import Power BI» o «live connection extract».
5. ¿Qué es la «ventana de contexto» de un asistente de IA y por qué importa cuando le pegas una tabla grande?
   Pista: busca «ventana de contexto modelos de lenguaje tokens».

### Para saber más

- [Microsoft: especificaciones y límites de Excel (inglés)](https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3) · referencia
- [BBC: por qué se perdieron casos de COVID-19 por una hoja de cálculo (inglés)](https://www.bbc.com/news/technology-54423988) · lectura
- [Looker Studio, de Google](https://lookerstudio.google.com/) · herramienta
- [Metabase, BI de código abierto (inglés)](https://www.metabase.com/) · herramienta
- [Documentación de pandas (inglés)](https://pandas.pydata.org/docs/) · referencia
- [Consola de Python de Pyodide](https://pyodide.org/en/stable/console.html) · herramienta
- [SQLime: SQLite en el navegador](https://sqlime.org) · herramienta
- [Curso «Ciencia de datos»: modelos y aprendizaje automático](https://aaramirez.github.io/ciencia-de-datos/) · curso hermano
- [Curso «IA responsable»](https://aaramirez.github.io/ia-responsable/) · curso hermano
