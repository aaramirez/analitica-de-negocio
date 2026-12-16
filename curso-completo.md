# Analítica de datos para el negocio: de la pregunta a la decisión

> Cómo analizar datos para decidir sin ser de tecnología: formular la pregunta, las hipótesis y el método (CRISP-DM y otros), los cuatro tipos de analítica, los datos (tablas, granularidad, uniones, limpieza y faltantes), lo mínimo de SQL y de tablas dinámicas, la estadística práctica (promedios, dispersión, correlación y causalidad, paradoja de Simpson, tamaño de la muestra), las técnicas del negocio (segmentación, cohortes, embudos, Pareto, canasta, RFM, precio-volumen-mezcla y varianza contra el presupuesto), pruebas A/B y diferencias en diferencias, predicción sencilla, contar una historia con datos, las herramientas (hoja de cálculo, BI, Python y SQL en el navegador, la IA como analista) y los errores y la ética del análisis.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/analitica-de-negocio/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/temario.html.

## Parte 1 · De la pregunta a la decisión

Qué es analizar para decidir, cómo se formula una pregunta que se pueda contestar con datos y qué tipo de análisis responde a cada pregunta.

### 01. De la pregunta de negocio a la decisión: hipótesis y método

Cómo se convierte «las ventas están flojas» en una pregunta que los datos pueden contestar, con una hipótesis, una decisión asociada y un método de trabajo.

- El médico y el síntoma: una buena pregunta de negocio nombra la decisión que cambia según la respuesta
- De una queja a una pregunta analizable: población, periodo, medida y comparación
- Hipótesis: qué creemos, qué evidencia la sostendría y qué evidencia la tumbaría
- CRISP-DM (*Cross-Industry Standard Process for Data Mining*, proceso estándar para minería de datos): entender el negocio, los datos, preparar, modelar, evaluar y desplegar
- Otros métodos que existen: KDD (*Knowledge Discovery in Databases*, descubrimiento de conocimiento en bases de datos), SEMMA y el proceso de ciencia de datos en equipo (TDSP) de Microsoft; qué tienen en común
- Qué cuenta como una decisión: la acción, el responsable, el plazo y el valor de acertar
- El análisis es un ciclo, no una línea: lo que se aprende cambia la pregunta

**Laboratorios**

- Afina la pregunta: elige una queja de Alimentos Ejemplo («las ventas del sur bajaron») y completa población, periodo, medida y comparación; mira cómo pasa de una frase vaga a una pregunta que una tabla puede contestar
- El ciclo CRISP-DM: arrastra las seis fases a su lugar y mira qué pasa cuando los datos descubiertos obligan a volver a entender el negocio

**Prácticas**

- Abre en el navegador el artículo público de la guía CRISP-DM 1.0 y la página de Wikipedia sobre KDD. Qué observar: cuántas fases tiene cada método y en cuál de ellas aparece la decisión de negocio

**La idea clave:** Un análisis vale lo que vale la decisión que lo pidió: sin una decisión detrás, una pregunta es curiosidad y la respuesta es un dato más.

### 02. Descriptiva, diagnóstica, predictiva y prescriptiva: qué pregunta responde cada una

Qué pasó, por qué pasó, qué pasará y qué hacer: los cuatro tipos de analítica con ejemplos de ventas, cobranza y compras, y por qué casi nunca hay que saltarse el primero.

- El tablero del auto: lo que marca, la luz que enciende, el aviso de combustible y la ruta que sugiere el GPS
- Analítica descriptiva (*descriptive*): qué pasó, con totales, promedios y comparaciones
- Analítica diagnóstica (*diagnostic*): por qué pasó, con desgloses, comparaciones y búsqueda de causas
- Analítica predictiva (*predictive*): qué es probable que pase, con pronósticos y modelos
- Analítica prescriptiva (*prescriptive*): qué conviene hacer, con reglas, simulaciones y optimización
- Madurez analítica: por qué se avanza en orden y qué cuesta cada escalón en datos, tiempo y gente
- Cómo cambia con la IA: más preguntas contestadas por conversación, pero los mismos cuatro tipos de pregunta

**Laboratorios**

- Clasifica la pregunta: diez preguntas de Alimentos Ejemplo («¿cuánto vendimos?», «¿a quién le va a faltar producto?»…); arrástralas al tipo de analítica y mira por qué se equivoca quien la clasifica mal
- La escalera de la madurez: elige un caso de cobranza y sube un escalón a la vez; mira qué dato nuevo pide cada nivel y cuánto valor agrega

**La idea clave:** Cada tipo de analítica responde una pregunta distinta, y se construye sobre el anterior: no se predice bien lo que antes no se supo describir.

## Parte 2 · Los datos con que se analiza

De dónde salen los datos, cómo están organizados en tablas, cómo se unen y se limpian, y lo mínimo de SQL y de tablas dinámicas para consultarlos.

### 03. De dónde salen los datos: tablas, filas, columnas y granularidad

Los sistemas que producen los datos, cómo se ve una tabla bien armada y por qué la granularidad (qué representa cada fila) decide qué se puede analizar.

- El archivo de la oficina: cada sistema guarda lo suyo (ERP, CRM, facturación, tienda en línea, encuestas, hojas de cálculo sueltas)
- Datos estructurados, semiestructurados y de texto libre: qué se analiza fácil y qué no
- La tabla: una fila por cosa, una columna por característica, y una llave que identifica cada fila
- Tipos de columna: números, categorías, fechas y texto; medidas contra dimensiones
- Granularidad (*grain*): ¿una fila es un pedido, una línea de pedido, un cliente o un cliente por mes?
- El error clásico de la granularidad: sumar lo que ya estaba sumado y contar dos veces
- Datos propios, de terceros y abiertos; cuáles se pueden usar y con qué permiso

**Laboratorios**

- Cambia la granularidad: la misma venta de Alimentos Ejemplo como línea de pedido, pedido, cliente y cliente por mes; mira cómo cambian el número de filas y qué preguntas se pueden contestar
- Detecta el doble conteo: suma una columna de una tabla con filas repetidas y mira cuánto se infla el total hasta que eliges la granularidad correcta

**Prácticas**

- Descarga del curso `ventas-ejemplo.csv` y ábrelo en cualquier editor de texto o en la hoja de cálculo que tengas. Qué observar: qué representa cada fila, cuál columna la identifica y qué columnas son medidas y cuáles dimensiones

**La idea clave:** Antes de calcular nada, di en una frase qué representa cada fila: la mayoría de los errores de un análisis nacen de no saberlo.

### 04. Unir tablas, limpiar datos y tratar los datos faltantes

Cómo se juntan las tablas de distintos sistemas sin perder ni duplicar filas, qué suciedad es normal en los datos y qué hacer cuando falta un valor.

- El cruce de listas: unir pedidos con clientes por una llave común
- Tipos de unión (*join*): interna, izquierda y completa, con un dibujo de dos círculos para cada una
- Qué sale mal al unir: llaves repetidas, llaves que no coinciden y filas que se multiplican
- Limpiar (*data cleaning*): duplicados, mayúsculas y espacios, fechas en varios formatos, unidades mezcladas y valores imposibles
- Valores atípicos (*outliers*): errores que se corrigen y casos reales que se conservan
- Datos faltantes (*missing data*): por qué faltan, cuándo se descartan, cuándo se rellenan y cuándo se deja el vacío a propósito
- Documentar cada paso: un análisis que no se puede repetir no se puede confiar

**Laboratorios**

- Une dos tablas: elige el tipo de unión entre pedidos y clientes de Alimentos Ejemplo y mira qué filas se conservan, cuáles se pierden y cuáles se duplican
- Limpiador de datos: arregla una tabla con duplicados, fechas mezcladas y un precio de 5.000.000 dólares; mira cómo cambian el promedio y el total después de cada arreglo
- Faltantes: elige descartar, rellenar con el promedio o rellenar con la mediana y mira cuánto cambia el resultado cuando los vacíos no eran al azar

**Prácticas**

- Abre en el navegador la consola de Python de Pyodide (pyodide.org/en/stable/console.html), carga `pandas` y ejecuta `pd.merge` sobre las dos tablas de ejemplo del curso. Qué observar: cuántas filas tiene el resultado frente a las tablas de origen y por qué cambia con el tipo de unión

**La idea clave:** Una unión mal hecha da números que parecen buenos y están mal: después de unir, siempre se cuentan las filas y se compara con lo que se esperaba.

### 05. Lo mínimo de SQL y de tablas dinámicas para preguntarle a los datos

Las cinco o seis instrucciones de SQL que resuelven la mayoría de las preguntas, y la tabla dinámica de la hoja de cálculo como la misma idea con el ratón.

- Preguntar a una tabla con una frase casi en español: `SELECT`, `FROM` y `WHERE`
- Agrupar y resumir: `GROUP BY` con `SUM`, `COUNT` y `AVG`, y la diferencia entre `WHERE` y `HAVING`
- Ordenar y limitar: `ORDER BY` y `LIMIT` para encontrar los diez mejores o los diez peores
- Unir tablas en SQL con `JOIN`, la misma unión del capítulo anterior
- La tabla dinámica (*pivot table*): filas, columnas, valores y filtros, el `GROUP BY` con el ratón
- Cuándo conviene cada una: la hoja para explorar, SQL para repetir y para datos que no caben en la hoja
- Pedirle el SQL a la IA y leerlo antes de confiar en él

**Laboratorios**

- Constructor de consultas: arma una consulta con bloques (`SELECT`, `WHERE`, `GROUP BY`) sobre las ventas de Alimentos Ejemplo y mira la tabla de resultados cambiar con cada bloque
- Tabla dinámica en vivo: arrastra región, canal, producto y mes a filas, columnas y valores y mira el resumen reorganizarse y el SQL equivalente

**Prácticas**

- Abre en el navegador un cuaderno de SQLite sin registro (por ejemplo, sqlime.org), carga la base de ejemplo del curso y corre `SELECT region, SUM(venta) FROM ventas GROUP BY region ORDER BY 2 DESC`. Qué observar: qué región vende más y qué cambia si agregas `WHERE canal = 'cadenas'`

**La idea clave:** SQL y la tabla dinámica hacen lo mismo: filtrar, agrupar y resumir. Quien entiende una entiende la otra.

## Parte 3 · Estadística práctica para no engañarse

La estadística que sí hace falta en el negocio: resumir bien, distinguir correlación de causa, desconfiar de los promedios y saber cuánto dato basta.

### 06. Promedios, medianas, dispersión y distribuciones: resumir sin esconder

Cuándo el promedio engaña, por qué la mediana y la dispersión cuentan más de lo que parece y cómo se ve la forma de los datos con un histograma.

- El sueldo promedio del bar: cuando entra una persona muy rica, el promedio dice lo que nadie gana
- Media, mediana y moda: qué mide cada una y cuál usar con ventas, tiempos de entrega y salarios
- Dispersión: rango, desviación estándar (*standard deviation*) y percentiles; dos tiendas con el mismo promedio y vidas muy distintas
- El histograma: la forma de los datos de un vistazo
- Distribuciones que se ven en el negocio: la campana (normal), la cola larga (ventas por cliente) y la de dos jorobas (dos grupos mezclados)
- Valores atípicos y cómo afectan a cada medida
- Resumir en una frase: qué reportar cuando el promedio no basta

**Laboratorios**

- El promedio engañoso: arrastra un cliente grande hacia la derecha y mira cómo se mueven la media y la mediana de las compras de Alimentos Ejemplo
- Mismo promedio, distinta historia: ajusta la dispersión de dos grupos de tiendas con el mismo promedio de venta y mira cómo cambian el histograma y los percentiles
- Cola larga: cambia el ancho de las barras del histograma de ventas por cliente y mira cuándo aparecen las dos jorobas

**Prácticas**

- En la consola de Pyodide ejecuta `df['venta'].describe()` y `df['venta'].hist()` sobre `ventas-ejemplo.csv`. Qué observar: la distancia entre la media y la mediana y qué dice sobre la forma de los datos

**La idea clave:** Un promedio solo es un resumen honesto cuando se acompaña de la mediana y de cuánto se dispersan los datos.

### 07. Correlación no es causalidad, confusores y la paradoja de Simpson

Por qué dos cosas que se mueven juntas no tienen por qué causarse, cómo un tercer factor engaña y cómo un resultado total puede decir lo contrario de cada grupo.

- El helado y los ahogados: dos cosas que suben en verano sin tocarse
- Correlación (*correlation*): qué mide el coeficiente, de menos uno a uno, y qué no mide
- Causa, confusor (*confounder*) y causalidad inversa: tres explicaciones posibles de una misma correlación
- Correlaciones espurias: azar, tendencias comunes y búsqueda de patrones hasta encontrar alguno
- La paradoja de Simpson (*Simpson's paradox*): la tasa mejora en cada grupo y empeora en el total
- Un caso real público: el de las admisiones de la Universidad de California en Berkeley en 1973
- Cómo defenderse: desglosar por grupos, preguntar qué más cambió y pedir un experimento cuando la decisión es cara

**Laboratorios**

- Correlación a ojo: mueve puntos en un diagrama de dispersión y adivina el coeficiente antes de verlo; mira cómo un solo punto lo cambia
- Simpson en acción: cambia cómo se reparten los clientes de Alimentos Ejemplo entre dos canales y mira cómo la comparación total se invierte respecto a la de cada grupo
- Tercer factor: activa el confusor «promoción» entre precio y volumen y mira desaparecer o aparecer la correlación

**Prácticas**

- Abre el sitio público Spurious Correlations y la página de Wikipedia sobre la paradoja de Simpson. Qué observar: qué tercer factor explica cada correlación absurda y cómo se llama el grupo que invierte la tendencia

**La idea clave:** Antes de creer que A causa B, pregunta qué más cambió y si el resultado se sostiene dentro de cada grupo.

### 08. Cuántos datos bastan: muestras, incertidumbre y significancia sin fórmulas

Por qué una diferencia pequeña con pocos datos no se puede creer, qué significan el margen de error, el intervalo y el valor p, y cuánta muestra pide una decisión.

- La sopa que se prueba con una cucharada: de una muestra a toda la olla
- Muestra y población (*sample*, *population*), y por qué una muestra al azar vale más que una grande y sesgada
- Variación por azar: el mismo proceso da números distintos cada vez
- Margen de error e intervalo de confianza (*confidence interval*): la cifra más el rango en que probablemente está la verdad
- Significancia estadística y valor p (*p-value*), contados con una moneda: qué dicen y qué no dicen
- Cuánto es suficiente: tamaño de muestra, diferencia mínima que importa y riesgo que se acepta (el fondo técnico, en «Muestreo y control de calidad»)
- Significativo no es importante: una diferencia real puede ser demasiado pequeña para actuar

**Laboratorios**

- Lanza la moneda: simula 20, 200 y 2.000 lanzamientos y mira cuánto se aleja el resultado del 50 % y cómo se estrecha el intervalo
- Encuesta de clientes: cambia el tamaño de la muestra y el porcentaje de satisfechos y mira el margen de error alrededor de la cifra
- Sembrar muestras: toma 100 muestras de las ventas de Alimentos Ejemplo y mira dónde caen sus promedios respecto al promedio verdadero

**Prácticas**

- En la consola de Pyodide ejecuta `df.sample(50).venta.mean()` diez veces. Qué observar: cuánto varía el promedio de una muestra a otra y cuánto se reduce si la muestra es de 500

**La idea clave:** Una cifra sin su incertidumbre es medio dato: el tamaño de la muestra decide cuánto se puede creer de una diferencia.

## Parte 4 · Las técnicas del análisis de negocio

Las herramientas de cada día del analista: dividir a los clientes, seguirlos en el tiempo, medir el embudo, encontrar lo que importa y explicar por qué cambiaron los resultados.

### 09. Segmentación, Pareto y RFM: no todos los clientes valen lo mismo

Cómo se divide una cartera en grupos que se tratan distinto, la regla del 80/20 para encontrar lo que más pesa y la clasificación RFM por recencia, frecuencia y monto.

- El cartero de un barrio: tratar igual a todos es tratar mal a casi todos
- Segmentar (*segmentation*): por reglas de negocio (tamaño, región, canal) o por similitud de comportamiento
- Pareto (*Pareto principle*) y la curva ABC: pocos clientes y pocos productos concentran casi todo el valor
- RFM (*Recency, Frequency, Monetary*, recencia, frecuencia y monto): tres preguntas para puntuar a cada cliente
- De los puntajes a los segmentos: campeones, leales, en riesgo, dormidos y nuevos, y qué acción corresponde a cada uno
- Cuántos segmentos son útiles: los que se pueden nombrar y a los que se les puede hacer algo distinto
- Agrupación automática (*clustering*) como atajo: qué hace y por qué hay que ponerle nombre humano (a fondo en «Ciencia de datos»)

**Laboratorios**

- Curva de Pareto: ordena los clientes de Alimentos Ejemplo por venta y mueve el corte; mira qué porcentaje de clientes reúne el 80 % de las ventas
- Cortes de RFM: mueve los umbrales de recencia, frecuencia y monto y mira cómo se reparten los clientes entre campeones, en riesgo y dormidos
- ¿Qué hago con cada uno?: elige un segmento y una acción (descuento, visita, llamada) y mira el efecto esperado con cada elección

**Prácticas**

- En Pyodide calcula la recencia, la frecuencia y el monto de cada cliente con `groupby` sobre `ventas-ejemplo.csv`. Qué observar: cuántos clientes quedan en cada segmento y cuáles aportan la mitad de la venta

**La idea clave:** Segmentar sirve cuando cada grupo recibe una acción distinta: un segmento sin acción es solo una etiqueta.

### 10. Cohortes, embudos y análisis de canasta: seguir el comportamiento en el tiempo

Cómo se compara a los clientes que empezaron juntos, dónde se pierde la gente en un proceso de varios pasos y qué se compra a la vez.

- Los alumnos de una promoción: comparar a quienes empezaron en el mismo momento
- Cohorte (*cohort*) y matriz de retención: filas por mes de ingreso, columnas por meses de antigüedad
- Cómo leer una matriz de cohortes: curva que se aplana, cohortes que mejoran o empeoran y el efecto de una promoción
- Embudo (*funnel*): visita, cotización, pedido, entrega y pago; conversión por paso y dónde está la fuga mayor
- Embudos con segmentos: el mismo proceso se comporta distinto en cada canal
- Análisis de canasta (*market basket analysis*): qué productos se compran juntos, con soporte, confianza y *lift*, explicados con frutas y panes
- De la asociación a la acción: ubicación en el estante, combos y recomendaciones, y el riesgo de confundir compra conjunta con causa

**Laboratorios**

- Matriz de cohortes: elige el mes de ingreso de las tiendas y mira cómo se pinta la retención; compara la cohorte de la promoción con las demás
- Embudo de pedidos: arrastra la conversión de cada paso y mira cuántos clientes llegan al pago y qué paso mejorar da más pedidos
- Canasta de Alimentos Ejemplo: elige dos productos y mira su soporte, su confianza y su *lift*; mira qué pares se compran juntos más de lo esperado

**Prácticas**

- En la consola de Pyodide pivota los pedidos por mes de primera compra y mes de compra con `pivot_table`. Qué observar: en qué mes se aplana la curva de retención y qué cohorte se separa del resto

**La idea clave:** El promedio de todos los clientes mezcla cohortes jóvenes y viejas: para ver si algo mejora hay que comparar grupos que empezaron al mismo tiempo.

### 11. Precio, volumen y mezcla, y la varianza contra el presupuesto

Cómo se explica en pasos por qué el ingreso o el margen cambiaron frente al año pasado o al presupuesto, y cómo se separa lo que pasó por precio, por volumen y por mezcla de productos.

- El supermercado que vende más y gana menos: tres razones posibles para un mismo resultado
- Efecto volumen, efecto precio y efecto mezcla (*price-volume-mix*, PVM): la descomposición paso a paso con tres productos
- El puente (*waterfall*): del ingreso del año pasado al de este año, con una barra por cada efecto
- Varianza contra el presupuesto (*budget variance*): real menos presupuesto, favorable o desfavorable
- Descomponer la varianza: de la cifra total a producto, región y cliente
- Lo que el análisis no dice: tras la causa en las cifras viene la causa en el negocio (la conexión con el EBITDA, en «Árboles de valor»)
- Presentar el puente a quien decide: un orden, una sola moneda y una frase por barra

**Laboratorios**

- Puente PVM: cambia precio, unidades y participación de tres productos de Alimentos Ejemplo y mira cómo se reparte la variación de ingresos entre volumen, precio y mezcla
- Varianza contra presupuesto: carga un presupuesto y un real por región y mira el puente de variaciones; haz clic en una barra para bajar a producto

**Prácticas**

- Descarga `puente-pvm.xlsx` o `puente-pvm.csv` del curso y calcula el efecto precio, volumen y mezcla con una hoja de cálculo o con Pyodide. Qué observar: que los tres efectos suman exactamente la variación total

**La idea clave:** Una variación se entiende cuando se divide en efectos que suman el total: sin la descomposición, cualquier explicación suena razonable.

## Parte 5 · Experimentar, predecir y contar

Probar si algo funciona, anticipar lo que viene sin construir modelos a mano, contar el hallazgo y usar con juicio las herramientas, la IA y las reglas del análisis honesto.

### 12. Experimentos: pruebas A/B y diferencias en diferencias

Cómo se sabe si un cambio funcionó, con dos grupos al azar y, cuando no se puede, comparando antes y después contra un grupo de referencia.

- Las dos recetas: probar una a un grupo y otra a otro es la forma más limpia de saber cuál es mejor
- Prueba A/B (*A/B test*): control, variante, asignación al azar y una sola métrica principal
- Cuánta gente y cuánto tiempo: tamaño de muestra, diferencia mínima que importa y no mirar los resultados antes de tiempo (el fondo, en «Diseño de experimentos»)
- Leer el resultado: diferencia, intervalo y valor p, y por qué ganar por poco no es ganar
- Trampas: mirar demasiadas métricas, parar al primer verde y grupos que se contaminan entre sí
- Cuando no se puede aleatorizar: diferencias en diferencias (*difference-in-differences*) con una tienda piloto y una tienda de referencia
- Qué supone esa comparación (tendencias paralelas) y cómo se revisa

**Laboratorios**

- Prueba A/B: cambia el tamaño de cada grupo y la mejora real y mira cuándo el intervalo deja de cruzar el cero
- Parar muy pronto: mira el resultado de una prueba día a día y comprueba cuántas veces parece ganadora por azar si la detienes al primer verde
- Diferencias en diferencias: mueve el momento del cambio y la tendencia de la tienda de referencia y mira cuánto de la mejora es del piloto

**Prácticas**

- Con la calculadora de pruebas A/B de Evan Miller (sitio público) calcula la muestra para detectar una mejora del 10 % relativo sobre una conversión del 4 %. Qué observar: cómo se dispara la muestra cuando la mejora esperada baja a la mitad

**La idea clave:** Un experimento no demuestra que el cambio es bueno en general: demuestra que, en ese grupo y en ese periodo, hubo una diferencia más grande que el azar.

### 13. Predicción sencilla: regresión, pronóstico y árboles, y cómo leer un modelo sin construirlo

Qué hacen una línea de tendencia, un pronóstico simple y un árbol de decisión, y cómo evaluar un modelo que construyó otra persona, otra herramienta o una IA.

- La línea de tendencia: de un conjunto de puntos a una regla para estimar el siguiente
- Regresión (*regression*) en una frase: cuánto cambia el resultado por cada unidad que cambia un factor; pendiente, intercepto y R cuadrado
- Pronóstico (*forecast*) sencillo: lo de la semana pasada, el promedio móvil y la tendencia con estacionalidad (a fondo en «Series de tiempo»)
- Árbol de decisión (*decision tree*): una serie de preguntas de sí o no que termina en una predicción; leer sus ramas
- Medir un modelo: error medio, acierto, falsos positivos y falsos negativos
- Sobreajuste (*overfitting*): el modelo que se aprendió los datos de memoria y falla con datos nuevos
- Leer un modelo sin construirlo: qué datos usó, contra qué se comparó, cuándo se evaluó y qué pasa cuando falla (la construcción, en «Ciencia de datos»)

**Laboratorios**

- Línea de mejor ajuste: arrastra los puntos de venta contra temperatura y mira cómo se mueven la recta, el R cuadrado y la predicción del mes siguiente
- Árbol de decisión: elige las preguntas que dividen a los clientes que pagan tarde y mira la pureza de cada hoja y el acierto del árbol
- Sobreajuste: sube la complejidad del modelo y mira cómo el error en los datos conocidos baja mientras el error en datos nuevos sube

**Prácticas**

- En la consola de Pyodide ajusta `numpy.polyfit` sobre las ventas mensuales del curso y dibuja la recta. Qué observar: cuánto se equivoca la recta en los meses que no usó para ajustarse

**La idea clave:** Un modelo se confía por cómo funciona con datos que no vio y no por lo bien que explica el pasado.

### 14. Contar una historia con datos: el mensaje, el gráfico y la recomendación

Cómo se ordena un hallazgo para que quien decide lo entienda y actúe: la estructura del mensaje, el gráfico que corresponde a cada pregunta y la recomendación.

- El comentarista de fútbol: no recita las estadísticas, cuenta lo que importa del partido
- Estructura del mensaje (*data storytelling*): contexto, hallazgo, por qué importa y qué hacer; la conclusión primero
- Conocer a la audiencia: la directora financiera, el gerente de ventas y el equipo de campo no necesitan lo mismo
- El gráfico correcto para cada pregunta: comparar (barras), evolucionar (líneas), repartir (barras apiladas), relacionar (dispersión) y explicar un cambio (puente)
- Gráficos que engañan: ejes cortados, tortas de doce porciones, doble eje y colores que no significan nada
- Titular el gráfico con la conclusión («Las cadenas explican el 70 % de la caída»), no con el nombre de la medida
- La recomendación: acción, responsable, plazo, impacto esperado y lo que no se sabe todavía

**Laboratorios**

- Elige el gráfico: para seis preguntas de Camila Rojas elige el tipo de gráfico y mira cuál contesta la pregunta de un vistazo
- Gráfico que engaña: corta el eje, cambia el tipo de gráfico y mueve el color y mira cómo cambia la conclusión que saca un lector de la misma tabla
- Reordena el mensaje: arrastra las frases de un informe de Tomás Quintero a la estructura contexto, hallazgo, por qué importa y qué hacer

**Prácticas**

- Abre el catálogo público «From Data to Viz» y recorre su árbol de decisión para elegir un gráfico. Qué observar: qué gráfico recomienda para tu tipo de datos y qué errores comunes marca para cada uno

**La idea clave:** Un análisis que no se entiende no cambia nada: el gráfico y el mensaje existen para que quien decide pueda actuar en cinco minutos.

### 15. Herramientas del análisis y la IA como analista

Qué herramienta conviene para cada trabajo (hoja de cálculo, BI, SQL, Python) y cómo se usa un asistente de IA para preguntarle a los datos sin creerle todo.

- La caja de herramientas: la llave inglesa no sirve para todos los tornillos
- La hoja de cálculo: explorar rápido, y los límites de las filas, del control de versiones y de la repetición
- BI (*Business Intelligence*, inteligencia de negocios): Power BI, Looker Studio y Metabase como ejemplos del mercado; conexión, modelo y tablero (la construcción, en «Tableros de indicadores»)
- SQL y Python con pandas: cuando los datos son grandes o el análisis se repite; correrlos en el navegador o en la terminal
- La IA como analista: subir una tabla y preguntarle en español, o pedirle el código y el SQL
- Verificar sus respuestas: recalcular un dato a mano, pedirle que muestre cómo lo calculó, probar con un caso conocido y desconfiar de lo que suena demasiado bien
- Riesgos: números inventados, supuestos ocultos, datos confidenciales subidos a una herramienta sin permiso y dependencia de una caja negra
- Un flujo de trabajo recomendado: tú formulas la pregunta, la IA propone el análisis, tú verificas y decides

**Laboratorios**

- ¿Qué herramienta uso?: responde cuatro preguntas (cuántos datos, con qué frecuencia, quién lo va a ver, si debe repetirse) y mira la herramienta recomendada y el motivo
- Verifica a la IA: lee cinco respuestas de un asistente sobre las ventas de Alimentos Ejemplo y marca cuáles resisten la comprobación; mira el cálculo que desmiente a la que se equivocó
- Mejora la pregunta: reescribe una pregunta vaga a un asistente de IA con la población, el periodo y la medida; mira cómo cambia la calidad de la respuesta

**Prácticas**

- Pega en el asistente de IA que uses, sin datos confidenciales, las primeras filas de `ventas-ejemplo.csv` y pídele el total por región. Qué observar: si su cifra coincide con la de `SUM` en SQL y qué supuesto dice haber hecho

**La idea clave:** La IA acelera el análisis, pero la responsabilidad de la pregunta y de la verificación sigue siendo de quien decide.

### 16. Errores, sesgos y ética del análisis: no engañarse y no engañar

Los sesgos que llevan a conclusiones falsas, el cherry picking y otras malas prácticas, y las reglas de privacidad y de responsabilidad al analizar datos de personas.

- Ver lo que uno quiere ver: el sesgo de confirmación y el análisis que busca la respuesta que ya tenía
- Sesgo de selección y sesgo del superviviente (*survivorship bias*): lo que no está en los datos también cuenta
- *Cherry picking* y *p-hacking*: elegir el periodo, el gráfico o la prueba que sale bien y callar los demás
- Confundir lo que pasó con lo que se debe hacer, y los promedios de grupos aplicados a personas
- Privacidad: datos personales, anonimizar frente a seudonimizar, y usar solo lo necesario (el fondo, en «Protección de datos»)
- Sesgos en las personas y en los modelos: cuando un análisis perjudica a un grupo y por qué eso importa para el negocio
- Buenas prácticas: documentar, compartir el método, pedir revisión de un colega y decir qué no se sabe (la gobernanza del dato, en «Ciclo de vida y gobierno del dato»)

**Laboratorios**

- Elige el periodo: mueve el inicio y el fin de la serie de ventas de Alimentos Ejemplo y mira cómo la misma historia puede mostrar crecimiento o caída
- Sesgo del superviviente: elimina las tiendas que cerraron y mira cuánto mejora el promedio de las que quedan
- Antes de publicar: revisa un informe con ocho defectos (periodo elegido, eje cortado, muestra chica, datos personales visibles) y marca los que detectas

**Prácticas**

- Abre el cuarteto de Anscombe y el *Datasaurus* en sus páginas públicas. Qué observar: cómo conjuntos con el mismo promedio y la misma correlación tienen formas completamente distintas

**La idea clave:** Un análisis honesto muestra también lo que no le conviene: el método, los límites y los datos que se dejaron fuera.
