---
titulo: "De la pregunta de negocio a la decisión: hipótesis y método"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la pregunta de negocio a la decisión: hipótesis y método

*Marcela Bustos, gerenta comercial de Alimentos Ejemplo, dice en una reunión que «las ventas del sur bajaron». Camila Rojas, gerente de control de gestión, le pide a Tomás Quintero, analista de inteligencia de negocios, que lo averigüe, y antes de abrir un solo archivo los dos tienen que convertir esa frase en una pregunta que los datos puedan contestar. Este capítulo enseña cómo: la decisión que hay detrás, la población, el periodo, la medida y la comparación, la hipótesis, y el método de trabajo (CRISP-DM y sus parientes). Harás dos laboratorios y una práctica de lectura.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html.

El lunes, en la reunión comercial de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados, **Marcela Bustos**, la gerenta comercial, deja caer una frase: «Las ventas del sur bajaron». Esa tarde **Camila Rojas**, gerente de control de gestión, le escribe a **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI): «¿Puedes mirar lo del sur?». Tomás tiene acceso a todas las ventas de la empresa. Podría abrir el tablero y empezar a sumar. En cambio, le responde con una pregunta: «¿Qué vas a hacer con la respuesta?». Camila se queda pensando y entiende que esa pregunta vale más que cualquier cálculo. Este capítulo trata de aprender a hacerla.

Todos los datos de este curso son **sintéticos**: los generó el propio curso y no son de ninguna empresa real. Los números que verás salen de una **muestra** de 1.000 clientes de Alimentos Ejemplo, no de toda la empresa, y por eso no coinciden con los 8,3 millones de dólares de ventas mensuales de su tablero. Puedes bajar los archivos y repetir cada cuenta.

## El médico y el síntoma: una buena pregunta de negocio nombra la decisión que cambia según la respuesta

Si llegas a un consultorio y dices «me duele», el médico no te receta nada. Te pregunta dónde duele, desde cuándo y qué lo empeora, y compara con lo que es normal en ti. Pero sobre todo está pensando en qué va a decidir: operar, medicar o esperar y observar. Si todas las respuestas llevaran al mismo tratamiento, las preguntas no servirían de nada.

> **Imagínalo así.** El médico y el síntoma. «Las ventas del sur bajaron» es un síntoma, como «me duele». Un buen analista, como un buen médico, no empieza a calcular: pregunta dónde, desde cuándo, comparado con qué y, sobre todo, qué se va a decidir según lo que salga. Una **pregunta de negocio** (*business question*) es la que nombra esa decisión: «Si la baja viene de pocas cadenas, visitaremos a esas cadenas; si viene de todo el sur, habrá que revisar la oferta de la región; si es pasajera, esperaremos».

*Diagrama: **El médico y el analista.** Dos filas paralelas. Arriba, el paciente dice «me duele», el médico pregunta dónde, desde cuándo y comparado con qué, y la consulta termina en una decisión: operar, medicar o esperar. Abajo, Marcela dice «las ventas del sur bajaron», Tomás pregunta qué ventas, de cuándo y frente a qué, y la pregunta termina en una decisión: visitar a las cadenas, hacer un plan para toda la región o esperar. Lo que une las dos filas es la última columna: sin decisión, las preguntas no tienen para qué.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-diagrama-1))

La prueba es sencilla y puedes aplicarla a cualquier pedido de análisis. Antes de empezar, completa esta frase: **«Si la respuesta es A, haremos X; si es B, haremos Y»**. Si no puedes completarla, todavía no tienes una pregunta de negocio: tienes curiosidad, que es respetable pero se contesta de otra manera (con un informe que alguien lee y archiva). Si X e Y son lo mismo, la pregunta no cambia nada y no vale la pena el esfuerzo.

Marcela, por ejemplo, decide qué hacer con sus **cadenas** (las grandes cadenas de supermercados) del sur, que son los clientes que más compran. Con esa decisión en la mano, Tomás ya sabe para qué mira los datos: no para describir el sur, sino para saber si la baja pide una visita, un plan para toda la región o paciencia.

## De una queja a una pregunta analizable: población, periodo, medida y comparación

Una queja se queda corta porque deja cuatro cosas sin decir. Cada una es una pieza que hay que completar antes de tocar los datos:

- **Población** (*population*): ¿de quién hablamos? «Las ventas» ¿de todos los clientes, de una región, de un canal? En el ejemplo, los **clientes de la región Sur**.
- **Periodo** (*period*): ¿cuándo? «Últimamente» no son fechas. En el ejemplo, **septiembre a noviembre de 2026**, el último trimestre completo.
- **Medida** (*measure*): ¿qué cantidad se mira? Dólares facturados, cajas, número de pedidos. Son tres cosas distintas. En el ejemplo, la **venta facturada** en dólares.
- **Comparación** (*comparison*): ¿frente a qué? Un número solo no dice si es mucho o poco. En el ejemplo, **el mismo trimestre de 2025**, porque así se descartan las temporadas.

Juntas forman una pregunta que una tabla sí puede contestar: *«¿Bajó la venta facturada de los clientes del Sur entre septiembre y noviembre de 2026 frente al mismo trimestre de 2025?»*.

*Diagrama: **De la queja a la pregunta.** A la izquierda, la queja de Marcela. De ella salen cuatro flechas hacia las cuatro piezas que faltaban: la población (clientes de la región Sur), el periodo (septiembre a noviembre de 2026), la medida (venta facturada en dólares) y la comparación (el mismo trimestre de 2025). Las cuatro convergen en la pregunta, a la derecha, que una tabla contesta: la venta del Sur pasó de 708.519,50 a 645.897,96 dólares, una baja de 8,8 %.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-diagrama-2))

Con las cuatro piezas, la respuesta sale de una sola cuenta sobre la tabla de ventas: en la muestra del curso, el Sur vendió US$708.519,50 entre septiembre y noviembre de 2025 y US$645.897,96 en el mismo trimestre de 2026: **−8,8 %**. Las otras dos regiones subieron: el Norte, +10,2 % y el Centro, +11,7 %. Marcela tenía razón, pero ahora la frase tiene números y se puede discutir.

Un detalle que parece menor cambia mucho: **cada pieza cambia la respuesta**. Si en lugar de septiembre a noviembre miras solo noviembre, el Sur casi no se mueve (−0,5 %, de US$229.111,60 a US$227.888,85). Si miras de enero a noviembre, queda igual que el año anterior (US$2.465.795,35 contra US$2.465.186,01). Y si en lugar de dólares miras cajas, la baja del trimestre es mayor, −13,0 %, porque los precios subieron en enero y cada caja vale más. No hay una respuesta «verdadera» a «¿bajaron las ventas del sur?»: hay una para cada forma de preguntar. Por eso se escribe la pregunta completa y se guarda.

El primer laboratorio es justo este ejercicio: armas la pregunta pieza por pieza, con opciones vagas y concretas, y ves cómo cambia la respuesta.

> **Laboratorio interactivo: Afina la pregunta**
>
> Parte de la queja «las ventas del sur bajaron» y completa las cuatro piezas con los selectores: población, periodo, medida y comparación. Cada selector te dice si lo que elegiste es concreto o vago. Mientras una de las tres primeras piezas (población, periodo, medida) esté vaga, el laboratorio no puede calcular nada; con las tres concretas calcula la cifra, pero sin comparación avisa que no responde, y cuando las cuatro están completas muestra la respuesta de la muestra de 1.000 clientes con su comparación. Cambia solo una pieza a la vez (por ejemplo, el periodo) y mira la lista «lo que has probado»: la misma queja da respuestas distintas.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-lab-1

En un equipo real, la pregunta se anota en una **ficha** corta (una hoja de cálculo, una página de la wiki o un ticket) con las cuatro piezas, la decisión y quién la toma. Así, dentro de seis meses alguien puede ver qué se preguntó exactamente y repetirlo.

## Hipótesis: qué creemos, qué evidencia la sostendría y qué evidencia la tumbaría

Con la pregunta clara, aparece la tentación de calcular lo que sea y ver qué sale. Es lo que hace un detective que arresta al primer sospechoso. Un buen detective, en cambio, propone explicaciones y se pregunta qué pista confirmaría cada una y cuál la descartaría, antes de mirar las pistas.

Una **hipótesis** (*hypothesis*) es una explicación posible, escrita de manera que los datos puedan contradecirla. Se escribe con tres partes: lo que creemos, la evidencia que la sostendría y la evidencia que la tumbaría. Tomás anota tres para el Sur:

1. **La demanda baja en todo el sur.** La sostendría que bajen los clientes de todos los canales. La tumbaría que unos pocos clientes expliquen toda la caída.
2. **Unas cadenas grandes compran menos.** La sostendría que pocos clientes tengan una caída fuerte y el resto se mantenga. La tumbaría que las cadenas del sur compren igual que el año pasado.
3. **La subida de precios de enero espantó clientes.** La sostendría que el Sur cayera y las otras regiones no, con el mismo aumento. La tumbaría que la caída empiece meses después de la subida.

*Diagrama: **Hipótesis con su evidencia.** Tres filas, una por hipótesis, y tres columnas: lo que creemos (azul), la evidencia que la sostendría (verde) y la evidencia que la tumbaría (naranja). Abajo, la regla: una hipótesis que ningún dato podría tumbar no sirve, y se escribe antes de mirar los datos para no elegir después la evidencia que conviene.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-diagrama-3))

Hay dos reglas que ahorran muchos errores. La primera: **la hipótesis se escribe antes de mirar los datos**. Si se escribe después, uno tiende a elegir justo la que los datos confirman, sin darse cuenta. La segunda: **debe poder fallar**. «Las ventas del sur dependen de muchos factores» es verdadera siempre y no dice nada. A la idea de que una afirmación debe poder ser desmentida se le llama **falsabilidad** (*falsifiability*), y la propuso el filósofo Karl Popper para la ciencia; en el negocio funciona igual.

Los datos de las dos primeras hipótesis se mirarán en el capítulo siguiente, con el análisis diagnóstico. La tercera se pone en duda con una pregunta barata: ¿cuándo empezó la caída? Si la subida fue en enero y las ventas del Sur de enero a julio de 2026 no bajaron frente a 2025 (US$1.592.682,37 contra US$1.530.994,80, un 4,0 % más), la subida no encaja con la fecha de una caída que empieza en agosto: es una causa poco probable, aunque un efecto tardío no queda del todo descartado. Con una hipótesis bien escrita, la evidencia que la tumba suele estar a una consulta de distancia.

## CRISP-DM: entender el negocio, los datos, preparar, modelar, evaluar y desplegar

Cuando el trabajo es una sola pregunta, basta una libreta. Cuando son muchas, con varias personas y datos de distintos sistemas, hace falta un **método**: un orden compartido para no olvidar pasos. El más conocido se llama **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*, proceso estándar entre industrias para minería de datos). Lo concibió un consorcio de empresas en 1996 y su versión 1.0, la guía que todavía se cita, es de 1999 y 2000 (fuente: [guía CRISP-DM 1.0](https://www.kde.cs.uni-kassel.de/wp-content/uploads/lehre/ws2012-13/kdd/files/CRISPWP-0800.pdf)). Tiene más de veinte años y sigue siendo el que más mencionan las encuestas de profesionales, aunque esas encuestas son de revistas especializadas y no una medición científica (fuente: [Wikipedia, CRISP-DM](https://en.wikipedia.org/wiki/Cross-industry_standard_process_for_data_mining)).

La **minería de datos** (*data mining*) es el nombre antiguo de buscar patrones útiles en datos; hoy se dice casi igual «analítica» o «ciencia de datos». CRISP-DM tiene seis fases, que Tomás recorre con la pregunta del Sur:

1. **Entender el negocio** (*business understanding*). Qué decisión hay detrás, cuál es el criterio de éxito y qué se puede hacer con la respuesta. Es todo lo que hicimos en las secciones anteriores. Tomás y Marcela acuerdan que el éxito es poder decidir esta semana si hay que visitar a las cadenas.
2. **Entender los datos** (*data understanding*). Qué tablas existen, de qué sistema vienen y qué calidad tienen. Tomás revisa que las ventas del **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales: el sistema donde se factura y se lleva el inventario) estén completas hasta el 30 de noviembre.
3. **Preparar los datos** (*data preparation*). Unir, limpiar y armar la tabla de trabajo. Es la fase que más tiempo se lleva, y los capítulos 3 y 4 son de ella.
4. **Modelar** (*modeling*). Aplicar la técnica: un total, un desglose, una comparación, o un modelo estadístico. Es la parte que la gente imagina cuando piensa en «análisis», y suele ser la más corta.
5. **Evaluar** (*evaluation*). Revisar si la respuesta contesta la pregunta del negocio y si se puede creer.
6. **Desplegar** (*deployment*). Entregar el resultado a quien decide y dejarlo en uso: un informe, un tablero, una acción.

*Diagrama: **El ciclo de CRISP-DM.** Seis fases en círculo, en el sentido de las agujas del reloj: entender el negocio, entender los datos, preparar los datos, modelar, evaluar y desplegar. De desplegar sale una flecha verde que vuelve a entender el negocio, porque lo aprendido cambia la pregunta. Tres flechas punteadas naranjas muestran retrocesos habituales: si los datos no alcanzan, de la fase 2 a la 1; si falta otro dato, de la 4 a la 3; si la respuesta no sirve para decidir, de la 5 a la 1.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-diagrama-4))

Lo más importante del dibujo son las flechas que vuelven. **Casi nunca se recorre de corrido.** Si al mirar los datos Tomás descubre que el **CRM** (*Customer Relationship Management*, gestión de la relación con clientes: el sistema donde los vendedores anotan a sus clientes) no guarda quién decide la góndola en cada cadena, la pregunta «¿por qué compran menos?» no se puede contestar con esos datos y hay que volver a la fase 1. Si al evaluar la respuesta ve que es cierta pero inútil, vuelve a empezar con una pregunta mejor. El segundo laboratorio te deja recorrer el ciclo y ver cuándo aparecen esas vueltas.

> **Laboratorio interactivo: El ciclo CRISP-DM**
>
> En la parte 1, ordena las seis fases: toca una fase y luego el lugar donde va, o arrástrala (con teclado y con clic también funciona). Cada lugar te dice si acertaste. En la parte 2, recorre el ciclo con el caso del Sur: avanza de fase en fase y, cuando el botón de retroceso se activa, mira qué problema obliga a volver y cuántas vueltas atrás acumulas. El contador solo cuenta las vueltas atrás: en un proceso real, volver cuando hace falta es normal y no es un error.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-lab-2

## Otros métodos que existen: KDD, SEMMA y el proceso de ciencia de datos en equipo de Microsoft

CRISP-DM no es el único. Tres más aparecen en libros, cursos y ofertas de trabajo:

- **KDD** (*Knowledge Discovery in Databases*, descubrimiento de conocimiento en bases de datos). Lo describieron Usama Fayyad, Gregory Piatetsky-Shapiro y Padhraic Smyth en 1996. Su dibujo más conocido tiene cinco pasos: selección, preprocesamiento, transformación, minería de datos e interpretación y evaluación. Pero el texto completo del artículo empieza antes de ese dibujo, con **entender el dominio de aplicación e identificar la meta desde el punto de vista del cliente**, y dice que el proceso es «interactivo e iterativo» (fuente: [artículo de Fayyad y otros, 1996](https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf)).
- **SEMMA** (*Sample, Explore, Modify, Model, Assess*, muestrear, explorar, modificar, modelar y evaluar). Lo propuso SAS, una empresa de software de estadística, para organizar su herramienta de minería de datos. SAS misma aclara que no es una metodología sino una forma de ordenar las funciones de su programa (fuente: [Wikipedia, SEMMA](https://en.wikipedia.org/wiki/SEMMA)). Sus cinco pasos empiezan en los datos: ninguno se llama «entender el negocio».
- **TDSP** (*Team Data Science Process*, proceso de ciencia de datos en equipo). Lo publicó Microsoft como una metodología ágil e iterativa, pensada para equipos: define un ciclo de vida, una estructura de proyecto y plantillas de documentos, entre ellas un acta del proyecto (*charter*) al empezar y un informe de cierre al terminar (fuente: [repositorio del proceso en GitHub](https://github.com/Azure/Azure-TDSP-ProjectTemplate), archivado y de solo lectura desde octubre de 2023). A diciembre de 2026, su documentación original en el sitio de Microsoft ya no está en la dirección de siempre, así que este curso no detalla sus etapas.

*Diagrama: **Cuatro métodos en carriles.** CRISP-DM (1999): entender el negocio, entender los datos, preparar, modelar, evaluar y desplegar. KDD (1996): selección, preprocesamiento, transformación, minería de datos e interpretación y evaluación. SEMMA (SAS): muestrear, explorar, modificar, modelar y evaluar. TDSP (Microsoft): un ciclo iterativo con estructura de proyecto y plantillas. Los colores agrupan pasos parecidos: negocio (rosa), datos (azul), preparar (naranja), modelar (morado) y evaluar (verde). La equivalencia es una lectura de este curso, no de los autores.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html#01-diagrama-5))

Fíjate en lo que tienen en común, porque es lo que importa y no la sigla que elijas: todos **parten de entender qué hay y qué se quiere**, **preparan los datos antes de analizarlos**, **evalúan antes de entregar** y **son iterativos**: lo que se aprende obliga a volver. Un equipo puede usar cualquiera, o una mezcla, siempre que acuerde las etapas y las documente. Lo que distingue a CRISP-DM para este curso es que tiene dos fases explícitas, la primera y la última, que conectan el análisis con la decisión; en los cinco pasos de SEMMA no hay una fase con ese nombre.

Las herramientas con que se aplican estos métodos no se ven en ninguno de los dibujos. Los métodos son un orden de trabajo, no un programa. Cada fase se hace con lo que tenga el equipo: una hoja de cálculo para entender los datos, **SQL** (*Structured Query Language*, lenguaje de consulta estructurado) o Python con pandas para prepararlos, un tablero de BI como Power BI, Looker Studio o Metabase para desplegar, y hoy también un asistente de inteligencia artificial para proponer el análisis (se verá en el capítulo 15).

## Qué cuenta como una decisión: la acción, el responsable, el plazo y el valor de acertar

Hasta ahora «la decisión» ha sido una frase. Para que sirva de brújula tiene que ser concreta: **qué se va a hacer, quién lo decide, para cuándo y cuánto vale acertar**. Una decisión con las cuatro partes es una **decisión analizable**; una sin ellas es una intención.

| Parte | Pregunta | Ejemplo del Sur |
|---|---|---|
| **Acción** | ¿Qué se hace distinto según la respuesta? | Visitar a las cadenas que más cayeron y ofrecerles un plan de góndola |
| **Responsable** | ¿Quién decide y quién ejecuta? | Marcela Bustos decide; el equipo comercial del Sur ejecuta |
| **Plazo** | ¿Para cuándo se necesita la respuesta? | Antes de la reunión comercial del lunes siguiente, porque diciembre es el mes fuerte |
| **Valor de acertar** | ¿Cuánto vale acertar, o cuánto cuesta equivocarse? | En la muestra, el canal cadenas del Sur vendió US$90.282,16 menos que un año antes; recuperarlo en parte justifica una visita, no un recorte general de precios |

La cuarta fila es la que menos se escribe y la que más ayuda. Si el valor de acertar es pequeño (cambiar el color de una presentación), no vale la pena un análisis de tres semanas. Si es grande (decidir si se cierra una planta), sí vale la pena y también vale la pena dudar de cada número. El tamaño de la decisión fija cuánto esfuerzo y cuánta prudencia merece el análisis.

Un último filtro, muy práctico: **si ninguna respuesta posible cambiaría lo que van a hacer, no hay que analizar**. Sucede más seguido de lo que parece, cuando alguien pide un informe «para tenerlo» y ya decidió. Decirlo a tiempo es parte del trabajo del analista.

> **En la práctica.** Un equipo de datos serio suele guardar cada pedido en una **ficha de una página**: la pregunta de negocio (con sus cuatro piezas), la decisión (acción, responsable, plazo), las hipótesis y la fecha. Puede ser una hoja de cálculo, un documento compartido o un ticket en la herramienta de tareas; la herramienta da igual. Hoy también se puede escribir la ficha con un asistente de inteligencia artificial, con una instrucción como «hazme las preguntas que haga falta antes de analizar» (el asistente funciona como un colega que pregunta, no como un oráculo). Lo que el asistente no puede poner es la decisión: esa es de quien decide.

## El análisis es un ciclo, no una línea: lo que se aprende cambia la pregunta

La primera respuesta casi nunca es la última. Tomás vuelve con el −8,8 % y Marcela, en lugar de quedarse tranquila, pregunta: «¿Y por qué?». Es una pregunta nueva, más fina que la primera, que pide otro tipo de análisis (el diagnóstico, del capítulo siguiente), y que a su vez abrirá otra: «¿Y qué va a pasar en diciembre?». Cada respuesta cambia la pregunta.

Esto no es un defecto del proceso, es su motor. Por eso los métodos de la sección anterior se dibujan en círculo y por eso conviene **cerrar cada vuelta con algo entregable**: una respuesta corta a la pregunta de ese momento, aunque sea provisional. Un análisis que promete una respuesta completa en tres meses suele terminar contestando una pregunta que ya nadie hace. Uno que entrega una respuesta pequeña cada semana y la mejora llega más lejos y cambia más decisiones.

El curso entero sigue esa idea. En el capítulo 2 se verán los cuatro tipos de pregunta que van apareciendo en cada vuelta: qué pasó, por qué, qué pasará y qué hacer. Y en el [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html) se llega a la fase de los datos: de dónde salen y cómo se organizan. Si quieres profundizar en cómo se define un indicador antes de analizarlo, el curso «Definir indicadores» ([temario](https://aaramirez.github.io/definicion-de-indicadores/temario.html)) lo trata a fondo.

### Práctica (en el navegador): Compara CRISP-DM y KDD en sus fuentes

No necesitas registrarte ni descargar nada. Abre la [guía CRISP-DM 1.0](https://www.kde.cs.uni-kassel.de/wp-content/uploads/lehre/ws2012-13/kdd/files/CRISPWP-0800.pdf) (un PDF; mira el índice de las primeras páginas) y, en otra pestaña, el artículo de Fayyad, Piatetsky-Shapiro y Smyth ([«From Data Mining to Knowledge Discovery in Databases»](https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf)). Si prefieres un resumen, la página de Wikipedia sobre [minería de datos](https://en.wikipedia.org/wiki/Data_mining) lista los pasos de KDD.

1. En el índice de la guía CRISP-DM, cuenta las fases y anota qué tareas tiene la primera (*Business understanding*).
2. En el artículo de Fayyad, busca la figura que muestra los pasos del proceso KDD y cuéntalos. Después busca la frase que empieza con «First is developing an understanding of the application domain».
3. Anota en cuál paso de cada método aparece la meta o la decisión del negocio.

**Qué observar:** CRISP-DM tiene seis fases, y el dibujo de KDD, cinco pasos. Pero en los dos métodos la meta del negocio aparece al principio: en CRISP-DM es toda la fase 1 (con tareas como determinar los objetivos del negocio) y en el texto de Fayyad es el primer paso, antes del dibujo. Observa también que en los dos se habla de volver atrás. Los documentos están en inglés; si te cuesta, pídele a un asistente de inteligencia artificial que traduzca solo el párrafo que marcaste.

La idea clave: **Un análisis vale lo que vale la decisión que lo pidió: sin una decisión detrás, una pregunta es curiosidad y la respuesta es un dato más.**

### Pruébate

- **Marcela dice «las ventas del sur bajaron». ¿Por qué eso no es todavía una pregunta analizable?**
  Respuesta: Porque deja sin decir cuatro cosas: la población (¿todos los clientes del sur o solo las cadenas?), el periodo (¿qué fechas?), la medida (¿dólares, cajas, pedidos?) y la comparación (¿frente a qué?). Con las cuatro completas, una tabla puede contestar.
- **¿Cuál es la frase que sirve de prueba para saber si una pregunta es de negocio?**
  Respuesta: «Si la respuesta es A, haremos X; si es B, haremos Y». Si no puedes completarla, no hay decisión detrás; si X e Y son lo mismo, la respuesta no cambia nada.
- **¿Qué cambia en la respuesta si miras solo noviembre en lugar de septiembre a noviembre?**
  Respuesta: En la muestra del curso, el Sur baja 8,8 % en el trimestre pero solo 0,5 % en noviembre. Por eso el periodo forma parte de la pregunta: la misma queja da respuestas distintas según las fechas elegidas.
- **¿Por qué una hipótesis se escribe antes de mirar los datos y con la evidencia que la tumbaría?**
  Respuesta: Para no elegir, sin darse cuenta, la explicación que los datos confirman. Una hipótesis que ningún dato podría desmentir no dice nada y no sirve para decidir.
- **¿Qué tienen en común CRISP-DM, KDD, SEMMA y TDSP?**
  Respuesta: Parten de entender qué hay y qué se quiere, preparan los datos antes de analizarlos, evalúan antes de entregar y son iterativos: lo que se aprende obliga a volver a una fase anterior.
- **¿Cuáles son las cuatro partes de una decisión analizable?**
  Respuesta: La acción, el responsable, el plazo y el valor de acertar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **minería de datos** (*data mining*) y por qué su nombre se considera engañoso?
   Pista: busca «data mining misnomer» y mira la página de Wikipedia.
2. ¿Qué es el **p-hacking** (también llamado *data dredging*) y cómo ayuda a evitarlo registrar el análisis antes de mirar los datos?
   Pista: busca «p-hacking preregistration explicado».
3. ¿Qué es **ASUM-DM** y qué le agregó IBM a CRISP-DM?
   Pista: busca «ASUM-DM IBM 2015».
4. ¿Qué es el **valor esperado de la información perfecta** (*expected value of perfect information*) y cómo sirve para decidir cuánto vale la pena analizar?
   Pista: busca «value of information decision analysis».
5. ¿Qué es un **acta de proyecto** (*project charter*) y qué suele incluir?
   Pista: busca «project charter qué incluye».

### Para saber más

- [Guía CRISP-DM 1.0, «Step-by-step data mining guide» (PDF, inglés)](https://www.kde.cs.uni-kassel.de/wp-content/uploads/lehre/ws2012-13/kdd/files/CRISPWP-0800.pdf) · referencia
- [Fayyad, Piatetsky-Shapiro y Smyth, «From Data Mining to Knowledge Discovery in Databases», 1996 (PDF, inglés)](https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf) · artículo
- [Wikipedia: CRISP-DM (inglés)](https://en.wikipedia.org/wiki/Cross-industry_standard_process_for_data_mining) · lectura
- [Wikipedia: SEMMA (inglés)](https://en.wikipedia.org/wiki/SEMMA) · lectura
- [Plantilla del proceso TDSP de Microsoft en GitHub (inglés)](https://github.com/Azure/Azure-TDSP-ProjectTemplate) · referencia
