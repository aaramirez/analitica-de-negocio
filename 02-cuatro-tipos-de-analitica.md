---
titulo: "Descriptiva, diagnóstica, predictiva y prescriptiva: qué pregunta responde cada una"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Descriptiva, diagnóstica, predictiva y prescriptiva: qué pregunta responde cada una

*Tomás Quintero le entrega a Marcela Bustos la respuesta a su queja: el Sur bajó 8,8 %. Marcela, lejos de quedarse tranquila, hace tres preguntas seguidas: «¿por qué?», «¿qué va a pasar en diciembre?» y «¿qué hago?». Son tres preguntas de tres tipos distintos, y cada una pide otro análisis, otros datos y otra herramienta. Este capítulo enseña a reconocerlas: la analítica descriptiva, la diagnóstica, la predictiva y la prescriptiva, por qué casi nunca se salta la primera y cómo cambia el reparto con un asistente de inteligencia artificial. Harás dos laboratorios y una práctica con código.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html.

En el [capítulo 1](https://aaramirez.github.io/analitica-de-negocio/01-de-la-pregunta-a-la-decision.html) **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI) de **Alimentos Ejemplo**, convirtió la queja de **Marcela Bustos** en una pregunta con población, periodo, medida y comparación. Su respuesta fue una tabla: en la muestra del curso, el Sur vendió US$645.897,96 entre septiembre y noviembre de 2026, contra US$708.519,50 un año antes (**−8,8 %**). Cuando se la muestra a **Camila Rojas**, gerente de control de gestión, Camila lo detiene: «Tomás, Marcela va a preguntar tres cosas, y no son la misma». Tiene razón. Marcela pregunta primero «¿por qué?», luego «¿qué va a pasar en diciembre?» y al final «¿qué hago?». Cada una es de un tipo distinto de analítica. Este capítulo es la guía para no contestar una pregunta con el análisis de otra.

Recuerda que los datos de este curso son sintéticos y que los números salen de una **muestra** (*sample*) de 1.000 clientes de Alimentos Ejemplo, no de toda la empresa.

## El tablero del auto: lo que marca, la luz que enciende, el aviso de combustible y la ruta que sugiere el GPS

Piensa en el tablero de tu auto. Tiene cuatro cosas que no son lo mismo:

- El **velocímetro** y el **odómetro** te dicen **lo que pasó**: vas a 62 km/h, llevas 48.000 km.
- La **luz del motor** enciende y el mecánico conecta un lector que da un código: te dice **por qué**: el sensor de oxígeno está fallando.
- El **aviso de combustible** dice «te quedan unos 80 km»: te dice **lo que probablemente pasará** si sigues igual.
- El **GPS** te dice «toma la avenida norte, hay tráfico en la central»: te dice **qué hacer**.

Nadie confunde un odómetro con un GPS. En una empresa, en cambio, se confunden todo el tiempo.

> **Imagínalo así.** El tablero del auto. Lo que marca (qué pasó), la luz con su código (por qué pasó), el aviso de combustible (qué pasará) y el GPS (qué conviene hacer) son cuatro tipos de información que se piden y se construyen de manera distinta. Un buen tablero de auto tiene los cuatro. Un buen análisis de negocio también: se llaman analítica **descriptiva**, **diagnóstica**, **predictiva** y **prescriptiva**.

*Diagrama: **Los cuatro tipos con el tablero de un auto.** Cuatro filas. En cada una, a la izquierda, un elemento del tablero (velocímetro y odómetro, luz del motor con su código, aviso de combustible, GPS); en el centro, el tipo de analítica y su pregunta (descriptiva, ¿qué pasó?; diagnóstica, ¿por qué pasó?; predictiva, ¿qué pasará?; prescriptiva, ¿qué hago?); a la derecha, el ejemplo de Alimentos Ejemplo: el Sur vendió 8,8 % menos, las cadenas explican la caída, diciembre del Sur será de unos US$226 mil, y visitar primero a cuatro cadenas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-diagrama-1))

La clasificación es útil porque cada tipo exige cosas distintas: otros datos, otro tiempo de trabajo y otra persona. Pedirle a un analista «dime qué hacer con el Sur» es pedirle de golpe los cuatro tipos, y la mayoría de las veces se entrega solo el primero, con una conclusión que no sale de él. Los iremos recorriendo con el mismo caso, el del Sur.

*Diagrama: **La escalera de los cuatro tipos.** Cuatro escalones que suben de izquierda a derecha. Primero, la descriptiva (*descriptive*): ¿qué pasó?, con totales, promedios y comparaciones; se hace con hoja de cálculo, SQL (*Structured Query Language*, lenguaje de consulta estructurado) o tablero; ejemplo, «el Sur vendió 8,8 % menos». Segundo, la diagnóstica (*diagnostic*): ¿por qué pasó?, con desgloses y comparaciones; con SQL, tabla dinámica o Python; ejemplo, «las cadenas explican la caída». Tercero, la predictiva (*predictive*): ¿qué pasará?, con pronósticos y modelos; ejemplo, «diciembre del Sur: unos US$226 mil». Cuarto, la prescriptiva (*prescriptive*): ¿qué conviene hacer?, con reglas, simulaciones y optimización; ejemplo, «visitar primero a cuatro cadenas». Una flecha debajo recuerda que cada escalón pide más datos, más tiempo y más gente.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-diagrama-2))

Para entrenar el ojo, el primer laboratorio te da diez preguntas de Alimentos Ejemplo y te pide ponerlas en su tipo.

> **Laboratorio interactivo: Clasifica la pregunta**
>
> Diez preguntas de Alimentos Ejemplo, cuatro tipos de analítica. Toca una pregunta y luego el tipo al que pertenece (también puedes arrastrarla). Cuando una pregunta queda en un tipo, el laboratorio te dice si acertaste. Si te equivocas, te explica qué análisis harías por error y qué te faltaría. Toca cualquier pregunta ya clasificada para ver el porqué. Truco: mira el verbo y lo que se quiere decidir.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-lab-1

## Analítica descriptiva (*descriptive*): qué pasó, con totales, promedios y comparaciones

La **analítica descriptiva** resume lo que ya ocurrió. Usa cuentas sencillas: totales, promedios, conteos, porcentajes y comparaciones con otro periodo. Es la que está detrás de cualquier tablero: «las ventas de noviembre de 2026 fueron US$944.837,83 en la muestra, un 5,6 % más que octubre (US$894.455,89)». Y es la que contestó la primera pregunta de Marcela: Norte +10,2 %, Centro +11,7 % y Sur −8,8 % frente al mismo trimestre del año anterior.

Se le suele llamar «el análisis aburrido», y no lo es: **la mayor parte del trabajo diario de un analista es descriptivo**, y hacerlo bien es difícil. Para sumar las ventas del Sur hace falta saber qué es una «venta» (¿facturada o cobrada?, ¿con o sin devoluciones?), qué representa cada fila de la tabla (lo verás en el [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html)) y qué se compara con qué. Un error en este escalón se arrastra a los otros tres.

También tiene un límite claro: **describir no explica**. El −8,8 % dice cuánto, no por qué. Con una descriptiva la conversación con Marcela termina con «¿y por qué?». Eso lo trata el siguiente tipo.

**Con qué se hace.** Con una hoja de cálculo (sumas, promedios y tablas dinámicas), con SQL (`SUM`, `COUNT`, `AVG`) o con un tablero de **BI** (*Business Intelligence*, inteligencia de negocios) como Power BI, Looker Studio o Metabase, que dejan las cifras publicadas y actualizadas. Los capítulos 5 y 6 enseñan las cuentas.

## Analítica diagnóstica (*diagnostic*): por qué pasó, con desgloses, comparaciones y búsqueda de causas

La **analítica diagnóstica** busca dónde está y qué explica lo que pasó. Su herramienta principal es el **desglose** (*drill-down*): partir la cifra total en pedazos hasta encontrar dónde se concentra el cambio. Tomás lo hace en dos pasos con el Sur:

1. **Por canal.** El Sur bajó US$62.621,54 en el trimestre. Cadenas −US$90.282,16, tiendas −US$4.701,78, en línea +US$332,66 y distribuidores +US$32.029,74. La caída está casi toda en un canal, y los distribuidores compensan una parte (no sabemos todavía si venden a las mismas tiendas: sería otra pregunta).
2. **Por cliente, dentro de cadenas.** Cuatro cadenas grandes del Sur, los clientes **C0054, C0065, C0076 y C0036**, caen US$41.763,72, US$38.237,37, US$22.516,76 y US$11.092,24: US$113.610,09 en total. Es más que toda la caída del Sur, porque el resto de las cadenas sube US$23.327,93.

*Diagrama: **El desglose de la caída del Sur.** Dos paneles de barras con la variación del trimestre de 2026 frente al de 2025, en dólares de la muestra. Arriba, por canal: cadenas, −90.282,16; tiendas, −4.701,78; en línea, +332,66; distribuidores, +32.029,74; total, −62.621,54. Abajo, dentro de cadenas, por cliente: C0054, C0065, C0076 y C0036 bajan (suman −113.610,09) y el resto de las cadenas sube 23.327,93. La caída del Sur es, en realidad, la caída de cuatro clientes.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-diagrama-3))

Falta preguntar **cuándo** empezó. Tomás mira esas cuatro cadenas mes a mes: entre marzo y julio de 2026 compraban en promedio unos US$51.800 al mes y entre agosto y noviembre, unos US$13.200: unos tres cuartos menos (−74 % entre marzo–julio y agosto–noviembre de 2026). La caída empieza en agosto, siete meses después de la subida de precios de enero, y está en cuatro clientes y no en todo el Sur. De las tres **hipótesis** (*hypotheses*) del capítulo 1, la tercera (los precios) es poco probable porque no encaja con la fecha, la primera (toda la demanda) pierde fuerza y la segunda (unas cadenas grandes) queda en pie.

Un diagnóstico bueno dice **dónde** y **desde cuándo**, y a veces no puede decir **por qué en el negocio**. Esa respuesta sigue siendo una hipótesis. Marcela, que habla con esas cadenas, sabe algo que ninguna tabla de ventas muestra: perdieron espacio en góndola. Es una causa que se confirma conversando con las cadenas, no con una consulta, y es un buen recordatorio de que el análisis de datos y el conocimiento del negocio se necesitan mutuamente. La **correlación** (*correlation*: que dos cosas se muevan juntas) ayuda a buscar causas pero no las prueba: el [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) lo explica.

**Con qué se hace.** Con tablas dinámicas, con SQL (`GROUP BY` por canal y por cliente) o con Python y pandas. Un tablero de BI deja hacer el desglose con un clic. Para la causa en el negocio no hay herramienta: se pregunta.

## Analítica predictiva (*predictive*): qué es probable que pase, con pronósticos y modelos

La **analítica predictiva** estima lo que es probable que ocurra, a partir de lo que ocurrió antes. Hay dos familias: el **pronóstico** (*forecast*), que estima un valor futuro («¿cuánto venderemos en diciembre?»), y el **modelo de probabilidad**, que estima la posibilidad de un hecho («¿pagará tarde esta factura?»).

Una cuenta de servilleta para el Sur: en diciembre de 2025 vendió US$247.774,60. Si diciembre de 2026 tuviera la misma variación del trimestre anterior (−8,8 %), vendería unos **US$225.875,38**. Es un parecido al pronóstico **ingenuo estacional** (*seasonal naive*, que repite el mismo mes del año anterior), pero con el cambio del trimestre aplicado: supone que el futuro se parece al pasado reciente. Sirve como piso de comparación y para orientarse; sus cifras no son la verdad. Un buen pronóstico dice también cuánto puede equivocarse, y se prueba contra lo que realmente pasó (capítulo 13; a fondo, en el curso «Series de tiempo», [temario aquí](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)).

Dos cuidados que conviene aprender desde ya. Uno: **predecir no es adivinar**: toda predicción es una estimación con incertidumbre, y se la compara con lo que después ocurre. Dos: **un modelo predice bien lo que se parece al pasado**; si el mundo cambia (una cadena que pierde góndola, un precio nuevo), lo que aprendió deja de valer. Un modelo que predijera las ventas del Sur con los datos hasta julio de 2026 habría fallado en agosto.

**Con qué se hace.** Con la línea de tendencia de una hoja de cálculo, con Python (bibliotecas como `statsmodels` y `scikit-learn`), con funciones de pronóstico que traen algunas herramientas de BI y, cada vez más, con asistentes de **inteligencia artificial** (IA) que escriben ese código. La construcción a fondo de modelos es del curso «Ciencia de datos» ([temario](https://aaramirez.github.io/ciencia-de-datos/temario.html)).

### Práctica (en el navegador): Los primeros tres escalones con cuatro cuentas

Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio. Vas a repetir en el navegador los números del Sur con Python y pandas, sin instalar nada. Abre la [consola de Pyodide](https://pyodide.org/en/stable/console.html) (gratuita y sin registro), espera a que diga que está lista, y pega el bloque siguiente, línea por línea o todo junto. Si es tu primera vez, el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica la consola paso a paso.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
sur = df[df.region == "Sur"]
t25 = sur[(sur.fecha >= "2025-09-01") & (sur.fecha <= "2025-11-30")]
t26 = sur[(sur.fecha >= "2026-09-01") & (sur.fecha <= "2026-11-30")]
print(round(t25.venta.sum(), 2), round(t26.venta.sum(), 2))
print(round((t26.venta.sum() / t25.venta.sum() - 1) * 100, 1))
print((t26.groupby("canal").venta.sum() - t25.groupby("canal").venta.sum()).round(2))
c25 = t25[t25.canal == "cadenas"].groupby("cliente_id").venta.sum()
c26 = t26[t26.canal == "cadenas"].groupby("cliente_id").venta.sum()
print(c26.sub(c25, fill_value=0).sort_values().head(5).round(2))
dic25 = sur[sur.fecha.str.startswith("2025-12")].venta.sum()
print(round(dic25 * (t26.venta.sum() / t25.venta.sum()), 2))
```

1. Los dos primeros `print` son el escalón descriptivo: los dos totales y el cambio porcentual.
2. El tercero es el diagnóstico por canal y el cuarto, por cliente dentro de cadenas.
3. El último es la cuenta de servilleta para diciembre (ingenuo estacional con el cambio del trimestre).

**Qué observar:** el total del trimestre pasa de 708519.5 a 645897.96 y el cambio es −8.8 (en el código, el punto es el decimal). El canal cadenas baja 90282.16 y distribuidores sube 32029.74. Los cuatro clientes con mayor caída son C0054, C0065, C0076 y C0036, y el quinto, C0056, baja bastante menos (10287.9). Y la cuenta de servilleta para diciembre da 225875.38: más que una predicción, es un punto de partida para discutir.

## Analítica prescriptiva (*prescriptive*): qué conviene hacer, con reglas, simulaciones y optimización

La **analítica prescriptiva** recomienda una acción. No se queda en lo que va a pasar: compara opciones y dice cuál conviene según el objetivo y las restricciones. Tiene tres formas, de la más simple a la más compleja:

- **Reglas** (*rules*): «si una cadena baja más de 30 % dos meses seguidos, el vendedor la visita esa semana». Una regla es una decisión escrita de antemano.
- **Simulación** (*simulation*, *what-if*): «¿qué pasa si…?». Se arma un escenario con supuestos y se calcula el resultado de cada opción.
- **Optimización** (*optimization*): se busca la mejor combinación posible dentro de unas restricciones, por ejemplo cuántas visitas hace cada vendedor con sus horas disponibles.

Marcela tiene tres opciones para el Sur, y Tomás las pone a la par con supuestos explícitos (que son de ejemplo y se discuten, porque el modelo es tan bueno como sus supuestos):

| Opción | Supuesto de ejemplo | Efecto por trimestre en la muestra |
|---|---|---|
| **A. Visitar a las cuatro cadenas** con un plan de góndola | Recuperan la mitad de lo que perdieron | +US$56.805 (la mitad de 113.610,09) |
| **B. Bajar 3 % el precio a todo el Sur** | Se aplica a las ventas del trimestre | −US$19.377 de ingreso (3 % de 645.897,96), y solo ayudaría si la causa fuera el precio, que el diagnóstico no sugiere |
| **C. Esperar** | La caída continúa igual | Se siguen perdiendo unos US$113.610 |

Sin el diagnóstico, la opción B parecería razonable. Con él, la comparación cambia: la prescripción **depende** de lo que explicó el escalón anterior. Es la razón de fondo para subir en orden, que veremos enseguida.

**Con qué se hace.** Las reglas, con una hoja de cálculo o con las reglas de un sistema (el **CRM**, de *Customer Relationship Management*, gestión de la relación con clientes, o el **ERP**, de *Enterprise Resource Planning*, planificación de recursos empresariales, las puede ejecutar). Las simulaciones, con una hoja de cálculo con escenarios o con Python. La optimización, con complementos de hoja de cálculo como Solver o con bibliotecas de Python. Y, cada vez más, con un asistente de IA que ayuda a plantear los supuestos; la decisión la sigue tomando una persona.

## Madurez analítica: por qué se avanza en orden y qué cuesta cada escalón en datos, tiempo y gente

Las cuatro analíticas se apilan como una escalera, y casi nunca conviene saltarse escalones por tres razones:

- **Cada escalón usa el resultado del anterior.** Un pronóstico parte de datos que alguien describió y limpió. Una recomendación parte de un diagnóstico.
- **Cada escalón cuesta más.** Pide más datos (otras tablas, más historia), más tiempo (de un día a meses) y más gente (el analista, un especialista en modelos, el área operativa).
- **Un salto sin base da respuestas que parecen buenas.** Es el peor caso, porque nadie desconfía de ellas.

En empresas y libros se publican varios **modelos de madurez analítica** (*analytics maturity models*) con distintos nombres y niveles; este curso usa los cuatro tipos como escalones, porque es lo que importa a quien decide. Y **no hace falta subir siempre**: muchas decisiones se resuelven bien con el segundo escalón. Subir cuesta, y solo vale la pena si la decisión justifica el costo, la misma idea del valor de acertar del capítulo 1.

*Diagrama: **Lo que pide cada escalón en un caso de cobranza (cifras inventadas).** Una tabla de cuatro filas. Descriptiva: ¿cuánto está vencido?; pide facturas con fecha de vencimiento y de pago; 1 día; un analista. Diagnóstica: ¿por qué se paga tarde?; pide entregas y reclamos de cada cliente; 1 semana; analista con apoyo de logística. Predictiva: ¿quién pagará tarde?; pide el historial de pagos de 24 meses; 1 mes; alguien con experiencia en modelos. Prescriptiva: ¿a quién llamar primero?; pide la capacidad del equipo y el efecto de una llamada; 2 a 3 meses; la gente de cobranza.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-diagrama-4))

El segundo laboratorio es un caso de cobranza (una cifra inventada para el ejercicio, no de la muestra). Subes un escalón a la vez, ves qué dato nuevo pide y cuánto rinde, y puedes ver qué pasa cuando te saltas la base.

> **Laboratorio interactivo: La escalera de la madurez**
>
> Elige un escalón de la escalera de cobranza (descriptiva, diagnóstica, predictiva o prescriptiva) y mira la pregunta, una respuesta de ejemplo, el dato nuevo que pide, los días de trabajo y el valor que agrega. Después marca la casilla «me salto los escalones anteriores» y compara: el costo es casi el mismo, el valor baja y aparece lo que sale mal.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-lab-2

## Cómo cambia con la IA: más preguntas contestadas por conversación, pero los mismos cuatro tipos de pregunta

A diciembre de 2026, muchos asistentes de inteligencia artificial de uso general pueden, según el asistente y el plan, recibir una tabla, escribir la consulta en SQL o el código de Python que la analiza, ejecutarlo y explicar el resultado en español. Esto cambia mucho **cómo** se contesta una pregunta: Camila puede escribir «¿qué canal explica la caída del Sur?» en lugar de pedírselo a Tomás. Lo que no cambia es **qué tipo de pregunta** es.

*Diagrama: **La conversación con un asistente de IA sobre una tabla.** Cinco pasos en una fila: (1) Camila hace la pregunta en español; (2) el asistente propone una consulta SQL o código de Python; (3) se ejecuta sobre la tabla de ventas; (4) el asistente devuelve cifras y una explicación; (5) Camila verifica una cifra a mano antes de usarla. Debajo, los cuatro tipos con una pregunta de ejemplo para cada uno. Abajo, un recuadro: lo que cambia es la forma de preguntar, no el tipo de pregunta, y la responsabilidad de la pregunta y de la verificación sigue siendo de quien decide.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html#02-diagrama-5))

Tres consecuencias prácticas:

1. **Saber el tipo de pregunta ayuda a preguntar mejor.** «¿Qué pasó con el Sur?» y «¿qué hago con el Sur?» llevan a respuestas distintas. Si no dices cuál quieres, el asistente adivina, y suele contestar una descriptiva con tono de recomendación.
2. **La IA no salta escalones.** Un asistente te dará, si se lo pides, una «predicción» o una «recomendación» sin haber descrito ni diagnosticado nada, porque le resulta igual de fácil. El orden lo pones tú.
3. **Verificar sigue siendo tuyo.** Los asistentes pueden inventar números o hacer supuestos que no dicen. Se verifica recalculando una cifra por otro camino (por ejemplo, con la consulta `SUM` del capítulo 5). El capítulo 15 trata esto con detalle.

> **En la práctica.** Una tabla corta ayuda a pedir y a verificar. En la fila de cada tipo, el producto que se espera, la herramienta típica y la verificación: la **descriptiva** entrega una cifra (hoja, SQL o tablero) y se verifica recalculándola; la **diagnóstica** entrega un desglose (tabla dinámica o SQL) y se verifica con que las partes sumen el total; la **predictiva** entrega un número con un rango (Python o una función de pronóstico) y se verifica comparando con lo que pasó después; la **prescriptiva** entrega una opción con sus supuestos (hoja de escenarios) y se verifica cambiando los supuestos. Cuando le pidas algo a un asistente de IA, di el tipo: «Describe…», «Explica por qué…», «Estima…», «Compara las opciones…».

La idea clave: **Cada tipo de analítica responde una pregunta distinta, y se construye sobre el anterior: no se predice bien lo que antes no se supo describir.**

### Pruébate

- **Marcela pregunta «¿por qué bajó el Sur?». ¿De qué tipo es y qué análisis pide?**
  Respuesta: Es diagnóstica. Pide desglosar la cifra (por canal, por cliente, por mes) hasta encontrar dónde y desde cuándo se concentra la baja.
- **¿Qué tipo de pregunta es «¿qué descuento conviene dar para llenar la capacidad de la planta?»?**
  Respuesta: Prescriptiva: compara opciones con un objetivo y restricciones. Se contesta con simulación u optimización, y depende de los escalones anteriores.
- **¿Por qué la cuenta de servilleta (ingenuo estacional con el cambio del trimestre) para diciembre de 2026 del Sur no es una verdad?**
  Respuesta: Supone que el futuro se parece al pasado reciente y no dice cuánto puede equivocarse. Sirve de punto de comparación, y un buen pronóstico se prueba con lo que ocurre después.
- **¿Por qué no conviene saltarse del primer escalón al tercero?**
  Respuesta: Porque el modelo predictivo aprende de datos que nadie describió ni revisó y de definiciones que nadie acordó. Acierta con confianza sobre algo que el negocio no necesita.
- **¿Qué cambia con un asistente de IA y qué no?**
  Respuesta: Cambia la forma de preguntar y la rapidez de contestar. No cambia el tipo de pregunta, el orden de los escalones ni la responsabilidad de verificar.
- **En el caso del Sur, ¿qué dato dice «dónde» y cuál dice «por qué en el negocio»?**
  Respuesta: Las tablas de ventas dicen dónde (cuatro cadenas) y desde cuándo (agosto). El porqué en el negocio (perdieron espacio en góndola) viene de conversar con las cadenas, no de una consulta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **aprendizaje automático** (*machine learning*) y en qué se diferencia de una regla escrita a mano?
   Pista: busca «machine learning explicado sin matemáticas».
2. ¿Qué es un **intervalo de predicción** y por qué un pronóstico sin él está incompleto?
   Pista: busca «prediction interval forecasting».
3. ¿Qué es la **optimización lineal** y para qué se usa en logística?
   Pista: busca «programación lineal ejemplo de producción».
4. ¿Qué es una **alucinación** (*hallucination*) de un modelo de lenguaje y por qué importa al analizar datos?
   Pista: busca «hallucination modelo de lenguaje qué es».
5. ¿Qué es un **modelo de madurez analítica** y qué niveles proponen los más conocidos?
   Pista: busca «analytics maturity model».

### Para saber más

- [Wikipedia: Business analytics (inglés)](https://en.wikipedia.org/wiki/Business_analytics) · lectura
- [Wikipedia: Predictive analytics (inglés)](https://en.wikipedia.org/wiki/Predictive_analytics) · lectura
- [Wikipedia: Prescriptive analytics (inglés)](https://en.wikipedia.org/wiki/Prescriptive_analytics) · lectura
- [Hyndman y Athanasopoulos, «Forecasting: Principles and Practice», métodos sencillos (inglés)](https://otexts.com/fpp3/simple-methods.html) · libro gratuito
- [Consola de Pyodide, para repetir las cuentas del capítulo](https://pyodide.org/en/stable/console.html) · práctica
