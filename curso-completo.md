# Analítica de datos para el negocio: de la pregunta a la decisión

> Cómo analizar datos para decidir sin ser de tecnología: formular la pregunta, las hipótesis y el método (CRISP-DM y otros), los cuatro tipos de analítica, los datos (tablas, granularidad, uniones, limpieza y faltantes), lo mínimo de SQL y de tablas dinámicas, la estadística práctica (promedios, dispersión, correlación y causalidad, paradoja de Simpson, tamaño de la muestra), las técnicas del negocio (segmentación, cohortes, embudos, Pareto, canasta, RFM, precio-volumen-mezcla y varianza contra el presupuesto), pruebas A/B y diferencias en diferencias, predicción sencilla, contar una historia con datos, las herramientas (hoja de cálculo, BI, Python y SQL en el navegador, la IA como analista) y los errores y la ética del análisis.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/analitica-de-negocio/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas.*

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

---

# Lo mínimo de SQL y de tablas dinámicas para preguntarle a los datos

*Camila Rojas pregunta qué región vende más y qué cambia si mira solo las cadenas. Tomás Quintero podría contestar con una tabla dinámica en la hoja de cálculo o con una consulta de cuatro líneas, y cada camino tiene su momento. Este capítulo enseña las cinco o seis instrucciones de SQL que resuelven casi todas las preguntas, la tabla dinámica como la misma idea con el ratón y cómo leer el SQL que te propone una IA antes de confiar en él. La práctica corre en el navegador, sobre la base de datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html.

A las nueve de la mañana, **Camila Rojas** (gerente de control de gestión de **Alimentos Ejemplo**, una empresa ficticia) le escribe a **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI): «¿Qué región vende más? Y si miro solo a las cadenas, ¿sigue igual?». Tomás tiene la tabla de ventas, con 46.919 líneas de pedido de la muestra del curso. Puede contestar de dos maneras: arrastrando campos en una **tabla dinámica** (*pivot table*) de la hoja de cálculo o escribiendo una consulta en **SQL**. Las dos hacen lo mismo, y este capítulo enseña ambas, lo mínimo de cada una, con los mismos datos.

Esta es la parte técnica del curso. *Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* Las instrucciones de SQL que verás son pocas, y casi se leen en español. Para el modelo relacional y el SQL a fondo está el curso [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/); aquí solo hace falta lo que un analista usa a diario. Del capítulo anterior sabes unir y limpiar ([capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)); y de las tablas y su **granularidad** (*granularity*: qué representa cada fila), del [capítulo 3](https://aaramirez.github.io/analitica-de-negocio/03-de-donde-salen-los-datos.html).

*Los números de este capítulo son de la muestra sintética de 1.000 clientes del curso: no son los de la empresa completa.*

## Preguntar a una tabla con una frase casi en español: `SELECT`, `FROM` y `WHERE`

Imagina que le pides algo a la persona encargada del archivo de la oficina: «De la carpeta **ventas**, tráeme la **región** y la **venta**, pero solo de las líneas del **canal cadenas**». Una frase tiene tres partes: qué quieres (las columnas), de dónde (la tabla) y bajo qué condición (las filas que cumplen). SQL pide exactamente eso.

> **Imagínalo así.** El archivista. Una consulta de SQL es un pedido al archivo: «de esta carpeta, trae estas columnas, solo de las filas que cumplan esta condición». **SQL** (*Structured Query Language*, lenguaje estructurado de consultas) es el idioma en que se le pide a una **base de datos relacional** (*relational database*: un conjunto de tablas relacionadas por llaves, como las del capítulo 3) lo que necesitas. La base no se equivoca ni se cansa: hace exactamente lo que dice la frase, incluso cuando la frase está mal.

La consulta del archivista se escribe así:

```
SELECT region, venta
FROM ventas
WHERE canal = 'cadenas';
```

- `SELECT` (*seleccionar*): las **columnas** que quieres ver. `SELECT *` significa «todas».
- `FROM` (*de*): la **tabla** donde están los datos. Aquí, `ventas`.
- `WHERE` (*donde*): la **condición** que deben cumplir las filas. Los textos van entre comillas simples; los números, sin ellas. Se combinan con `AND` (y) y `OR` (o), y se comparan con `=`, `<>` (distinto), `<`, `>`, `BETWEEN` (entre) e `IN` (en una lista).
- El `;` del final cierra la consulta. En la mayoría de las herramientas es opcional.

Dos cosas que sorprenden al principio: SQL no distingue mayúsculas en las palabras clave (puedes escribir `select`), pero los **valores** entre comillas pueden contar, según la base y su configuración (`'cadenas'` y `'Cadenas'` pueden ser distintos). Y el orden de las instrucciones es fijo: siempre `SELECT`, `FROM`, `WHERE`, en ese orden, aunque la máquina las ejecute en otro.

SQL existe desde hace décadas y hoy lo hablan casi todas las bases de datos: PostgreSQL, MySQL, SQL Server, Oracle, BigQuery y **SQLite**, que es la que usa este curso porque cabe en un solo archivo y funciona dentro del navegador. Cada una tiene pequeñas diferencias de estilo (por ejemplo, para quedarse con las primeras filas), pero `SELECT`, `FROM`, `WHERE` y las demás de este capítulo se escriben igual en todas.

### Cómo se corre SQL en el navegador

Para practicar no hace falta instalar una base de datos. Este curso usa **Sqlime** ([sqlime.org](https://sqlime.org/)), un sitio gratuito y sin registro hecho por Anton Zhiyanov, de código abierto, que trae SQLite compilado para correr dentro del navegador: no hay servidor, y las consultas no salen de tu computador, según su documentación. Sqlime puede abrir una base de datos desde su dirección web: si le pasas `https://sqlime.org/#` seguido de la dirección de un archivo `.sqlite`, la descarga y la deja lista. Probado el 17 de diciembre de 2026 con la base del curso: abre sin cambios y las consultas de este capítulo dan, en Sqlime, las mismas cifras que en SQLite instalado en una computadora.

La base de datos del curso es `ventas-ejemplo.sqlite` (unos 5 MB) y tiene seis tablas: `ventas` (una fila por línea de pedido: `pedido_id`, `fecha`, `cliente_id`, `region`, `canal`, `producto_id`, `producto`, `categoria`, `cajas`, `precio_caja`, `venta`), `pedidos`, `clientes`, `productos`, `presupuesto` y `ventas_mensuales`. Es la misma muestra del `ventas-ejemplo.csv` del capítulo 3.

*Diagrama: **Una consulta se escribe en un orden y se ejecuta en otro.** A la izquierda, la consulta como se escribe: `SELECT region, SUM(venta)`, `FROM ventas`, `WHERE canal = 'cadenas'`, `GROUP BY region`, `HAVING SUM(venta) > 3500000`, `ORDER BY 2 DESC` y `LIMIT 1`. A la derecha, el orden en que la base la resuelve, con lo que queda en cada paso: de 46.919 filas de ventas se pasa a 19.793 filas de cadenas (`WHERE`), a 3 grupos de región (`GROUP BY`), a 2 grupos con más de US$3,5 millones (`HAVING`), a dos columnas calculadas (`SELECT`), a esas dos filas ordenadas de mayor a menor (`ORDER BY`) y a una sola fila (`LIMIT`): Centro, con 4.363.594,87.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-1))

## Agrupar y resumir: `GROUP BY` con `SUM`, `COUNT` y `AVG`, y la diferencia entre `WHERE` y `HAVING`

Hasta ahora la consulta devuelve filas sueltas: 19.793 líneas de cadenas. Camila no quiere 19.793 líneas: quiere **una cifra por región**. Para eso se agrupa. La analogía: cuentas el dinero de la caja separando los billetes en pilas por denominación y sumando cada pila. El `GROUP BY` hace las pilas y las funciones de resumen suman cada pila:

```
SELECT region, SUM(venta)
FROM ventas
GROUP BY region
ORDER BY 2 DESC;
```

- `GROUP BY region` forma una pila por cada región (tres).
- `SUM(venta)` suma la columna `venta` dentro de cada pila. Las funciones de resumen más usadas son `SUM` (suma), `COUNT` (cuenta filas), `AVG` (*average*, promedio), `MIN` (mínimo) y `MAX` (máximo).
- La regla: todo lo que aparezca en el `SELECT` y no sea una función de resumen debe estar en el `GROUP BY`.

El resultado, con la muestra completa: Norte US$7.683.411,62, Centro US$7.527.594,66 y Sur US$5.433.420,36. Norte vende más. Ahora la segunda pregunta de Camila: ¿y si miro solo a las cadenas? Se agrega la condición antes de agrupar:

```
SELECT region, SUM(venta)
FROM ventas
WHERE canal = 'cadenas'
GROUP BY region
ORDER BY 2 DESC;
```

Con el filtro, Centro pasa a ser la primera, con US$4.363.594,87, seguida de Norte (US$3.713.816,89) y Sur (US$3.190.758,06). **La respuesta cambió con el filtro**: la región que más vende en total no es la que más vende a las cadenas. Es el tipo de hallazgo que justifica preguntar con cuidado.

### `WHERE` filtra filas; `HAVING` filtra grupos

Hay dos filtros y se confunden. La regla es el momento en que actúan: **`WHERE` filtra las filas antes de agrupar y `HAVING` filtra los grupos después de resumirlos**. Para quedarte solo con las regiones que venden más de seis millones, hay que mirar la suma, y la suma solo existe después de agrupar:

```
SELECT region, SUM(venta)
FROM ventas
GROUP BY region
HAVING SUM(venta) > 6000000;
```

Devuelve Norte y Centro; Sur, con 5.433.420,36, queda fuera. Si escribes `WHERE SUM(venta) > 6000000` la base protesta con un error, porque en ese momento la suma todavía no existe. Una frase para recordarlo: `WHERE` es la puerta de entrada (decide qué filas pasan a las pilas) y `HAVING` es la báscula de la salida (decide qué pilas se quedan).

*Diagrama: **`WHERE` y `HAVING` actúan en momentos distintos.** Una línea de tiempo con cuatro estaciones: las filas de `ventas` (46.919), el `WHERE` (que filtra filas: se queda con las 19.793 de cadenas), el `GROUP BY` (que forma tres pilas de región con su suma) y el `HAVING` (que filtra pilas: se queda con las que suman más de 3,5 millones, Centro y Norte). A la izquierda de la línea quedan las preguntas sobre una fila (`canal = 'cadenas'`); a la derecha, las preguntas sobre un resumen (`SUM(venta) > 3500000`).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-2))

### Contar bien: líneas, pedidos y clientes

`COUNT(*)` cuenta filas, y en `ventas` una fila es **una línea de pedido**, no un pedido. Con la granularidad del capítulo 3 en la cabeza: `SELECT COUNT(*) FROM ventas` da 46.919, pero el número de pedidos es 19.636, y se cuenta con `COUNT(DISTINCT pedido_id)`, que cuenta valores distintos. Para cada región: Centro tiene 16.955 líneas y 7.056 pedidos; Norte, 17.312 y 7.259; Sur, 12.652 y 5.321. Si alguien dice «vendimos 46.919 pedidos», contó líneas. Es el error de contar dos veces del capítulo 3, ahora en SQL.

## Ordenar y limitar: `ORDER BY` y `LIMIT` para encontrar los diez mejores o los diez peores

`GROUP BY` entrega las pilas en el orden que quiera. Para ponerlas en orden, `ORDER BY` (*ordenar por*): `DESC` es de mayor a menor (*descending*) y `ASC`, de menor a mayor (es lo que se hace si no dices nada). `LIMIT` (*límite*) se queda con las primeras filas: ordenado y limitado, es el «top 10» de toda la vida.

```
SELECT cliente_id, SUM(venta)
FROM ventas
GROUP BY cliente_id
ORDER BY 2 DESC
LIMIT 5;
```

Esto da los cinco clientes que más compran: C0020 (US$353.534,80), C0031 (315.833,97), C0065 (310.014,38), C0111 (288.831,18) y C0094 (279.764,50). Con `ASC` en lugar de `DESC`, salen los cinco que menos compran: C0666 (US$42,00), C0901 (44,10) y C0917 (46,35), entre otros. El `2` de `ORDER BY 2` significa «la segunda columna del `SELECT`», un atajo cómodo para no repetir `SUM(venta)`. Otra manera es ponerle nombre al resumen: `SUM(venta) AS total` y `ORDER BY total DESC`.

Una advertencia de estilo para quien viene de otras bases: SQLite, MySQL y PostgreSQL usan `LIMIT`; SQL Server usa `SELECT TOP 5`. A diciembre de 2026 es así, y si la herramienta te da error en esa línea, revisa cuál usa. Todo lo demás de este capítulo se escribe igual.

## Unir tablas en SQL con `JOIN`, la misma unión del capítulo anterior

La consulta anterior dice `C0020`, que a Camila no le dice nada. Los nombres están en la tabla `clientes`, y para traerlos se **unen** las dos tablas por la llave `cliente_id`, tal cual el cruce de listas del [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html):

```
SELECT c.nombre, SUM(v.venta)
FROM ventas v
JOIN clientes c ON c.cliente_id = v.cliente_id
GROUP BY c.cliente_id, c.nombre
ORDER BY 2 DESC
LIMIT 5;
```

- `ventas v` y `clientes c` ponen un **alias** (nombre corto) a cada tabla, para escribir `v.venta` y `c.nombre` sin ambigüedad.
- `JOIN … ON …` es la unión: pega a cada línea de venta la ficha del cliente con el mismo `cliente_id`. `JOIN` solo es una unión interna (*inner join*); `LEFT JOIN` es la izquierda. La completa (`FULL OUTER JOIN`) casi nunca hace falta.

El primer lugar es «Supermercados La Plaza 0020» con 353.534,80, igual que antes. Pero la advertencia del capítulo anterior sigue vigente, y en SQL pasa lo mismo: la ficha de clientes tiene tres clientes repetidos y 8 clientes en línea sin ficha. Mira cuántas filas da la unión:

- `SELECT COUNT(*) FROM ventas` da **46.919**.
- Con `LEFT JOIN clientes` da **46.938**: 19 líneas de más, que son las de los clientes con ficha repetida.
- Con `JOIN clientes` (interna) da **46.905**: pierde las 33 líneas de los 8 clientes sin ficha y suma las 19 repetidas.

*Diagrama: **El `JOIN` de SQL es la unión del capítulo 4.** A la izquierda, `ventas` (46.919 filas) con su `cliente_id`; a la derecha, `clientes` (995 filas, 992 clientes). El `ON` une las filas con el mismo `cliente_id`. Debajo, tres resultados con sus filas: `LEFT JOIN` (46.938: 19 filas duplicadas por tres fichas repetidas), `JOIN` (46.905: pierde 33 líneas de clientes sin ficha) y el arreglo, un `LEFT JOIN` contra `(SELECT DISTINCT * FROM clientes)`, que da 46.919, igual que la tabla de ventas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-3))

El arreglo es el mismo que en pandas: quitar las fichas repetidas **antes** de unir. En SQL se hace con una **subconsulta** (*subquery*, una consulta dentro de otra): `LEFT JOIN (SELECT DISTINCT * FROM clientes) c ON c.cliente_id = v.cliente_id` da exactamente 46.919 filas. (`DISTINCT` descarta las filas idénticas; las tres fichas repetidas del curso son idénticas, por eso funciona.) La regla del capítulo 4 no cambia: **antes de unir, sabes cuántas filas esperas; después de unir, las cuentas**.

## La tabla dinámica: filas, columnas, valores y filtros, el `GROUP BY` con el ratón

Todo lo que hiciste con `GROUP BY` lo hace la hoja de cálculo sin escribir una línea. Una **tabla dinámica** es una tabla de resumen que armas arrastrando campos a cuatro zonas:

- **Filas:** lo que baja por el lado izquierdo (por ejemplo, la región). Es un `GROUP BY`.
- **Columnas:** lo que se abre hacia la derecha (por ejemplo, el canal). Es un segundo `GROUP BY`, pero girado: cada canal es una columna en lugar de una fila.
- **Valores:** lo que se calcula en cada cruce (por ejemplo, la suma de `venta`). Es el `SUM`, `COUNT` o `AVG`.
- **Filtros:** lo que se aparta antes de resumir (por ejemplo, solo el producto «Salsa de tomate»). Es el `WHERE`.

La tabla dinámica de región por canal tiene doce celdas, más los totales. Es el mismo resumen que `GROUP BY region, canal`, solo que SQL entrega doce filas y la hoja las acomoda en una cuadrícula:

| Región | Cadenas | Distribuidores | En línea | Tiendas | Total |
|---|---|---|---|---|---|
| Centro | 4.363.594,87 | 2.509.484,18 | 44.276,47 | 610.239,14 | 7.527.594,66 |
| Norte | 3.713.816,89 | 3.260.488,36 | 53.476,30 | 655.630,07 | 7.683.411,62 |
| Sur | 3.190.758,06 | 1.701.914,73 | 29.560,26 | 511.187,31 | 5.433.420,36 |
| **Total** | **11.268.169,82** | **7.471.887,27** | **127.313,03** | **1.777.056,52** | **20.644.426,64** |

Fíjate en que la columna «Total» es la primera consulta de la sección anterior (la venta por región) y la columna «Cadenas» es la segunda (la misma venta con `WHERE canal = 'cadenas'`). La tabla dinámica es la manera de ver todas esas consultas a la vez.

*Diagrama: **La tabla dinámica y el `GROUP BY` son lo mismo.** A la izquierda, las cuatro zonas de una tabla dinámica de la hoja de cálculo: Filtros (aquí vacío), Filas (región), Columnas (canal) y Valores (suma de venta). Una flecha las une con las partes de la consulta de la derecha: el `WHERE` (que quedaría vacío, porque no se filtró ningún producto), `GROUP BY region, canal` y `SUM(venta)`. Debajo, la cuadrícula resultante de región por canal con sus totales, y al lado la misma información en forma de lista (doce filas), que es lo que devuelve SQL.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-4))

En el laboratorio armas una tabla dinámica de verdad (con clic o arrastrando), y a su lado ves la consulta de SQL equivalente cambiar.

> **Laboratorio interactivo: Constructor de consultas**
>
> Arma una consulta con bloques sobre las ventas de Alimentos Ejemplo (46.919 líneas): elige las columnas por las que agrupar y la medida, agrega filtros (`WHERE`), un umbral sobre el resumen (`HAVING`), el orden y el límite. La consulta de SQL se escribe sola, y debajo ves la tabla de resultados cambiar con cada bloque. Prueba el filtro de cadenas con la región: mira cómo cambia quién va primero.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-lab-1

> **Laboratorio interactivo: Tabla dinámica en vivo**
>
> Arrastra (o toca un campo y luego una zona) región, canal, producto y mes a filas, columnas o filtros, elige la medida en valores, y mira cómo se reorganiza el resumen. Al lado verás el `SELECT` equivalente. Si pones un campo que no cabe en columnas, el laboratorio te avisa y lo manda a filas.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-lab-2

## Cuándo conviene cada una: la hoja para explorar, SQL para repetir y para datos que no caben en la hoja

Ninguna es mejor en todo. Se parecen a una cuchara y a una olla: para probar un poco, la cuchara; para cocinar para cien, la olla.

|  | Tabla dinámica (hoja de cálculo) | SQL |
|---|---|---|
| Se aprende | En una tarde, con el ratón | Unas pocas instrucciones y práctica |
| Explorar | Excelente: cambias y ves al instante | Buena, pero escribes cada cambio |
| Repetir cada semana | Hay que rehacer o actualizar a mano | La consulta se guarda y se vuelve a correr |
| Auditar | Los pasos quedan en la cabeza de quien la armó | El texto de la consulta es la receta |
| Tamaño | Hasta 1.048.576 filas (el límite de Excel); antes se puede poner lenta | Millones y más, en el servidor |
| Varias tablas | Difícil (`BUSCARV`, relaciones) | Natural: `JOIN` |
| Quién la lee | Casi cualquier persona | Quien conozca SQL |

Una regla práctica: **explora con la hoja y repite con SQL**. Cuando la pregunta se hace una vez, un clic basta. Cuando se hace cada lunes, o cuando los datos viven en una base de datos de la empresa y no caben en una hoja, SQL. Muchas herramientas de inteligencia de negocios (BI), como Power BI, Looker Studio y Metabase, arman estos resúmenes con el ratón y los alimentan de bases de datos que se consultan con SQL; en el [capítulo 15](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) se compara toda la caja de herramientas.

*Diagrama: **¿Hoja o SQL?** Un árbol de decisión de tres preguntas. ¿Los datos caben en la hoja (hasta 1.048.576 filas, el límite de Excel)? Si no, SQL. ¿La pregunta se repetirá cada semana? Si sí, SQL, para guardar la consulta. ¿Es una exploración de una vez, para ver qué hay? Entonces, tabla dinámica. Al lado de cada hoja, un ejemplo de Alimentos Ejemplo: explorar la venta por región y canal (tabla dinámica) y el resumen del lunes para Camila (SQL).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-5))

### Práctica (en el navegador): Corre SQL sobre la base de datos del curso en el navegador (Sqlime)

*Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.* Vas a abrir `ventas-ejemplo.sqlite` en **Sqlime**, un sitio gratuito y sin registro que corre SQLite dentro de tu navegador, y a hacer las consultas de este capítulo. No instalas nada y nada sale de tu computador.

**Paso 1.** Haz clic en este enlace, que es Sqlime con la base del curso ya cargada: [sqlime.org con ventas-ejemplo.sqlite](https://sqlime.org/#https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.sqlite). Todo lo que sigue a `#` es la dirección del archivo de la base; Sqlime la descarga (unos 5 MB). Cuando veas arriba el nombre `ventas-ejemplo.sqlite` y una tabla con diez filas, está lista. El botón «tables» muestra las seis tablas y sus columnas.

**Paso 2.** Haz clic en el cuadro de texto de arriba, selecciona todo (Ctrl+A, o ⌘+A en Mac) y pega la primera consulta. Ejecútala con el botón «run» (o con Ctrl+Enter, ⌘+Enter en Mac). Cada línea de código de esta práctica es una consulta: cópiala y ejecútala por separado, reemplazando el texto anterior.

```
SELECT region, SUM(venta) FROM ventas GROUP BY region ORDER BY 2 DESC
```

**Paso 3.** Reemplaza el texto por la segunda consulta, la de las cadenas, y ejecútala.

```
SELECT region, SUM(venta) FROM ventas WHERE canal = 'cadenas' GROUP BY region ORDER BY 2 DESC
```

**Paso 4.** Prueba `HAVING`: solo las regiones que venden más de seis millones.

```
SELECT region, SUM(venta) FROM ventas GROUP BY region HAVING SUM(venta) > 6000000
```

**Paso 5.** Prueba el top 5 de clientes con sus nombres (un `JOIN`), y después cuenta las filas de la unión para ver el error de las fichas repetidas.

```
SELECT c.nombre, SUM(v.venta) FROM ventas v JOIN clientes c ON c.cliente_id = v.cliente_id GROUP BY c.cliente_id, c.nombre ORDER BY 2 DESC LIMIT 5
SELECT COUNT(*) FROM ventas
SELECT COUNT(*) FROM ventas v LEFT JOIN clientes c ON c.cliente_id = v.cliente_id
SELECT COUNT(*) FROM ventas v LEFT JOIN (SELECT DISTINCT * FROM clientes) c ON c.cliente_id = v.cliente_id
```

**Qué observar:** la primera consulta da Norte con 7683411.62, Centro con 7527594.66 y Sur con 5433420.36 (SQLite escribe los números con punto decimal y sin separador de miles). Con `WHERE canal = 'cadenas'` el orden cambia: Centro 4363594.87, Norte 3713816.89 y Sur 3190758.06. Con `HAVING` solo quedan Norte y Centro. El top 5 empieza con Supermercados La Plaza 0020 (353534.8). Y los tres conteos dan 46919, 46938 y 46919: la unión con las fichas repetidas inventa 19 líneas, y quitar las repeticiones antes de unir la deja igual a la tabla de ventas. Es el mismo problema del capítulo 4, ahora en SQL.

### Práctica (en el navegador): La misma pregunta con una tabla dinámica en tu hoja de cálculo

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets, por ejemplo. No hace falta ninguna en particular. Descarga [ventas-ejemplo.csv](https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.csv) (unos 4 MB, 46.919 filas) y ábrelo en tu hoja.

1. Selecciona los datos y crea una tabla dinámica. Los menús dependen del programa y de la versión; a diciembre de 2026 las guías oficiales son [Microsoft Excel](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576), [Google Sheets](https://support.google.com/docs/answer/1272900) y [LibreOffice Calc](https://help.libreoffice.org/latest/en-US/text/scalc/guide/datapilot.html).
2. Arrastra `region` a Filas, `canal` a Columnas y `venta` a Valores como suma.
3. Agrega `producto` a Filtros y elige «Salsa de tomate». Después quítalo.
4. Compara el total general y la columna «cadenas» con los números de la sección anterior.

**Qué observar:** el total general debe ser 20.644.426,64 y las regiones, las mismas del SQL (Norte 7.683.411,62, Centro 7.527.594,66, Sur 5.433.420,36). La columna de cadenas debe dar Centro 4.363.594,87, Norte 3.713.816,89 y Sur 3.190.758,06. Es la misma consulta hecha con el ratón. Si tu hoja muestra otra cifra, mira si dejó una fila de totales dentro de los datos o si guardó los números como texto.

## Pedirle el SQL a la IA y leerlo antes de confiar en él

Un asistente de inteligencia artificial (IA) escribe SQL muy bien, y por eso es tentador copiar y pegar. Pero el SQL que parece correcto y da una cifra equivocada es el peor, porque no avisa. Un ejemplo con la base del curso. Tomás le pide a un asistente: «Dame la venta por región según la ficha de clientes». El asistente propone:

```
SELECT c.region, SUM(v.venta)
FROM ventas v
JOIN clientes c ON c.cliente_id = v.cliente_id
GROUP BY c.region
ORDER BY 2 DESC;
```

Es una consulta limpia y que corre. Devuelve Norte 7.682.447,98, Centro 7.528.559,12 y Sur 5.432.893,32. Parece lo mismo que antes, pero Centro es **US$964,46 más alto** que la cifra verdadera (7.527.594,66), y el total ya no es 20.644.426,64 sino 20.643.900,42. La causa es la de siempre: la unión interna duplicó líneas de clientes con ficha repetida y descartó las de clientes sin ficha.

Cuando una IA te dé SQL, léelo con cinco preguntas, de una en una:

1. **¿De qué tabla sale?** `FROM ventas` y `FROM pedidos` cuentan cosas distintas (líneas y pedidos).
2. **¿Qué filtra?** Lee el `WHERE`: ¿el periodo, el canal y la región son los que pediste? ¿Dejó algo fuera por un filtro que no pediste?
3. **¿Qué une?** Si hay un `JOIN`, cuenta las filas antes y después. ¿Es interna o izquierda? ¿La llave es única en la tabla de al lado?
4. **¿Qué cuenta y qué suma?** `COUNT(*)` o `COUNT(DISTINCT …)`; `SUM` de una medida que se pueda sumar (un porcentaje o un precio no se suman).
5. **¿Cuadra con una cifra que ya conoces?** El total general (20.644.426,64) o un valor del tablero. Si no cuadra, no se usa.

*Diagrama: **Pedirle el SQL a la IA, leerlo y comprobarlo.** Seis pasos en una línea. Tú describes la pregunta y las tablas; la IA propone un `SELECT`; tú lo lees con cinco preguntas (tabla, filtros, unión, qué cuenta y qué suma, y si cuadra); lo ejecutas en Sqlime o en tu base; comparas el resultado con un total conocido (20.644.426,64) y decides. Una flecha de vuelta lleva del «no cuadra» al segundo paso: se le muestra a la IA la cifra que no cuadra y se corrige.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/05-sql-y-tablas-dinamicas.html#05-diagrama-6))

Un buen pedido a una IA incluye lo que ella no puede adivinar: los nombres de las tablas y de las columnas, qué representa cada fila (la granularidad) y el periodo. Pegarle las cabeceras y dos o tres filas de cada tabla (de datos que no sean confidenciales: los de este curso son sintéticos y públicos) suele bastar. Y pedirle que **explique la consulta línea por línea** es la mejor manera de detectar un supuesto que no compartes. El capítulo 15 vuelve sobre esto con más cuidado.

> **En la práctica.** Un patrón frecuente entre equipos de análisis, contado de forma genérica: el SQL de un informe semanal pasa de mano en mano y, un día, alguien lo corrige para «arreglar» una cifra sin avisar. Los equipos que guardan las consultas en un archivo compartido, con una nota de qué hace y de qué fecha es, pueden comparar versiones y saber cuándo y por qué cambió la cifra. Es la ventaja de SQL sobre la hoja: el texto se guarda y se compara.

La idea clave: **SQL y la tabla dinámica hacen lo mismo, filtrar, agrupar y resumir, y quien entiende una entiende la otra.**

### Pruébate

- **¿Cuál es la diferencia entre `WHERE` y `HAVING`?**
  Respuesta: `WHERE` filtra filas antes de agrupar (por ejemplo, `canal = 'cadenas'`); `HAVING` filtra grupos después de resumirlos (por ejemplo, `SUM(venta) > 6000000`). Un filtro sobre una suma solo puede ir en `HAVING`.
- **En la base del curso, ¿por qué `SELECT COUNT(*) FROM ventas` da 46.919 si hubo 19.636 pedidos?**
  Respuesta: Porque una fila de `ventas` es una línea de pedido, no un pedido. Los pedidos se cuentan con `COUNT(DISTINCT pedido_id)`.
- **Al unir `ventas` con `clientes` con `LEFT JOIN`, salen 46.938 filas en lugar de 46.919. ¿Por qué y cómo se arregla?**
  Respuesta: Porque tres clientes están dos veces en la ficha, y sus líneas de venta se copian. Se arregla quitando la repetición antes de unir (`SELECT DISTINCT * FROM clientes`).
- **¿Qué zona de la tabla dinámica corresponde al `WHERE` y cuál al `GROUP BY`?**
  Respuesta: Los Filtros corresponden al `WHERE`; las Filas y las Columnas, al `GROUP BY` (la hoja gira las columnas, SQL las entrega como filas); los Valores, a `SUM`, `COUNT` o `AVG`.
- **Una IA te da una consulta que corre y devuelve US$20.643.900,42 en total. ¿Qué haces?**
  Respuesta: Comparo con el total que ya conozco (20.644.426,64). No cuadra: reviso la unión (cuántas filas antes y después) y se lo muestro a la IA para que la corrija.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **índice** (*index*) en una base de datos y por qué hace más rápidas las consultas sobre tablas muy grandes?
   Pista: busca «database index explicación sencilla».
2. ¿Qué es **SQLite** y por qué viene dentro de tantos programas (celulares, navegadores)?
   Pista: busca «SQLite most widely deployed database».
3. ¿Qué es una **ventana** (*window function*) en SQL y qué pregunta de negocio resuelve que `GROUP BY` no puede, como el acumulado de ventas del año?
   Pista: busca «SQL window functions running total».
4. ¿Qué diferencia hay entre una base de datos **transaccional** (el ERP, el sistema de gestión de la empresa) y un **almacén de datos** (*data warehouse*) para consultar?
   Pista: busca «OLTP vs OLAP».
5. ¿Qué es la **inyección de SQL** (*SQL injection*) y por qué no se arma una consulta pegando texto que escribe un usuario?
   Pista: busca «SQL injection explicación para no técnicos».

### Para saber más

- [Sqlime: el cuaderno de SQLite en el navegador (inglés)](https://sqlime.org/) · herramienta
- [SQLite: la instrucción SELECT (inglés)](https://www.sqlite.org/lang_select.html) · referencia
- [SQLite: funciones de resumen (inglés)](https://www.sqlite.org/lang_aggfunc.html) · referencia
- [Crear una tabla dinámica en Excel (Microsoft, inglés)](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576) · referencia
- [Curso «Bases de datos»: el modelo relacional y SQL a fondo](https://aaramirez.github.io/bases-de-datos/) · curso hermano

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

---

# Cuántos datos bastan: muestras, incertidumbre y significancia sin fórmulas

*Andrea Salas, coordinadora de mercadeo de Alimentos Ejemplo, encuestó a 120 clientes sobre las Arvejas en conserva y 73,3 % dijo estar satisfecho con el sabor. Camila Rojas le pide a Tomás Quintero una sola cosa: que le diga cuánto se puede creer esa cifra. Este capítulo enseña qué es una muestra, por qué una cifra sin su margen de error es medio dato, qué dicen y qué no dicen el intervalo de confianza y el valor p, y cuánta muestra pide una decisión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), hizo una encuesta de satisfacción sobre las Arvejas en conserva. Recibió 120 respuestas y **73,3 %** (88 de 120) dijo estar satisfecho con el sabor. Se lo cuenta a **Camila Rojas**, gerente de control de gestión, que decide si se cambia la receta. Camila no pregunta por el 73,3 %: pregunta «¿y eso cuánto se puede creer? Si hubiera encuestado a otros 120, ¿saldría 73 otra vez, o 60, o 85?». Es la pregunta de este capítulo, y se la pasa a **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI). Este capítulo es el **dueño de tres ideas** que el resto del curso usa sin repetir: la muestra, el **intervalo de confianza** (*confidence interval*: el rango donde probablemente está el valor verdadero) y el **valor p** (*p-value*: qué tan raro sería el resultado si no hubiera nada). El [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) las aplica a las pruebas A/B; el [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) ya dejó claro que una correlación puede ser azar, y aquí se aprende a medir cuánto.

## La sopa que se prueba con una cucharada: de una muestra a toda la olla

Para saber si la sopa está sosa no te tomas la olla entera: la revuelves y pruebas una cucharada. Si la olla está bien mezclada, la cucharada cuenta cómo está todo. Si no revolviste, la cucharada solo cuenta cómo está la superficie.

> **Imagínalo así.** La sopa y la cucharada. Probar una cucharada permite juzgar la olla entera, pero con dos condiciones: que la cucharada se tome después de revolver y que se acepte que otra cucharada sabría un poco distinto. Una muestra es una cucharada; la verdad completa es la olla.

*Diagrama: **La olla y la cucharada.** A la izquierda, la población: toda la olla, con muchos puntos. Una flecha, «tomas una muestra», lleva a la cucharada: 50 líneas al azar. Otra flecha lleva al promedio de la muestra, que se parece al de la olla pero no es exacto.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-diagrama-1))

Todo el análisis de negocio vive de esto. Casi nunca se mide **todo**: una encuesta llega a unos cientos de personas y no a los 200.000 clientes activos; una prueba de un correo se hace con una parte de la lista; un control de calidad abre algunas cajas y no todas. El truco es cómo se toma la cucharada y cuánto pesa la diferencia entre una cucharada y la olla.

## Muestra y población (*sample*, *population*), y por qué una muestra al azar vale más que una grande y sesgada

La **población** (*population*) es el conjunto completo sobre el que se quiere saber algo: todos los clientes activos, todas las líneas de pedido, todos los correos que se podrían enviar. La **muestra** (*sample*) es la parte que realmente se mide. Lo que se calcula con la muestra (el 73,3 %) es una **estimación**; lo que se quisiera saber (el porcentaje en toda la población) es el **valor verdadero**, que casi nunca se conoce.

Lo que decide si una muestra sirve **no es solo su tamaño, sino cómo se eligió**. Una **muestra al azar** (*random sample*) es aquella donde cada integrante de la población tiene la misma probabilidad de entrar. Una muestra grande pero **sesgada** (*biased*), en la que unos grupos entran más que otros, se equivoca siempre para el mismo lado, y más datos no lo arreglan.

*Diagrama: **Al azar contra grande y sesgada.** A la izquierda, pocos puntos elegidos al azar y repartidos por toda la población: se equivoca poco y sin inclinarse. A la derecha, muchos puntos, pero solo de un lado: más datos no corrigen la inclinación.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-diagrama-2))

El ejemplo de Alimentos Ejemplo: si la encuesta de Andrea se envía solo por correo a quienes abrieron los últimos tres correos de la tienda en línea, quienes contestan son los clientes más cercanos a la marca. Su 73,3 % puede ser alto para todos los clientes aunque haya 2.000 respuestas. En cambio, 120 respuestas de una lista sorteada de todos los clientes valen más para estimar la población. Otros sesgos frecuentes: contestan más quienes están muy contentos o muy enojados, quienes tienen más tiempo, quienes están en la ciudad. El [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html) ordena estos sesgos.

Cómo se saca una muestra al azar con las herramientas del curso, siempre como ejemplos: en una hoja de cálculo, una columna con la función `ALEATORIO` (en Google Sheets, `RAND`) y se ordena por ella; en SQL (*Structured Query Language*, lenguaje de consulta), `ORDER BY RANDOM() LIMIT 100` en SQLite y PostgreSQL; en pandas, `df.sample(100)`. Una muestra «a mano» (las primeras 100 filas, los clientes de la agenda del vendedor) casi nunca es al azar.

## Variación por azar: el mismo proceso da números distintos cada vez

Lanza una moneda justa 20 veces. Lo esperado son 10 caras, pero rara vez salen exactamente 10: a veces 7, a veces 13. Nadie cambió la moneda; es el azar. Con 20 lanzamientos, la fracción de caras se aleja bastante del 50 %; con 2.000, casi no.

> **Laboratorio interactivo: Lanza la moneda**
>
> Elige 20, 200 o 2.000 lanzamientos por tanda y pulsa «Lanzar la moneda». Mira cuánto se aleja el porcentaje de caras del 50 %, cómo se angosta el intervalo con más lanzamientos y dónde caen los resultados de las últimas tandas.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-lab-1

Dos hechos que salen del laboratorio y sirven para todo lo demás:

1. **Con pocos datos, el azar pesa mucho.** Una diferencia de tres puntos entre dos grupos de 20 personas no significa nada.
2. **Con más datos, la variación baja, pero despacio.** Para que el azar se reduzca a la mitad hay que multiplicar el número de datos por cuatro. Esto se verá con números en la sección del margen de error.

Lo mismo pasa con el promedio de una muestra de ventas: con 50 líneas de pedido sacadas al azar, el promedio cambia bastante de una muestra a otra; con 500, mucho menos. Es lo que hace el tercer laboratorio y la práctica.

## Margen de error e intervalo de confianza (*confidence interval*): la cifra más el rango en que probablemente está la verdad

Como una muestra no da la verdad exacta, una cifra honesta lleva dos partes: la **estimación** y su **incertidumbre**. El **intervalo de confianza** es el rango en que probablemente está el valor verdadero, y el **margen de error** (*margin of error*) es la mitad de ese rango, el «más o menos».

La encuesta de Andrea: 88 de 120 satisfechos, 73,3 %. El margen de error al 95 % sale de unos **±7,9 puntos** (con la fórmula aproximada que usan casi todas las hojas de cálculo: 1,96 veces la raíz cuadrada de p por (1 − p) dividido entre n, que puedes comprobar en la práctica de abajo). Entonces el intervalo es de 65,4 % a 81,2 %.

*Diagrama: **El intervalo de la encuesta.** Una recta de 50 a 100 % con la cifra 73,3 % marcada con un punto y el rango sombreado de 65,4 % a 81,2 %: el intervalo de confianza del 95 %, con un margen de error de unos 7,9 puntos.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-diagrama-3))

Qué quiere decir «**95 %**». Si Andrea repitiera la encuesta muchas veces, con muestras nuevas al azar, y cada vez calculara su intervalo con este método, **cerca del 95 % de esos intervalos contendría el valor verdadero**. En otras palabras: el método acierta el 95 % de las veces, y esta vez es uno de esos intentos. Es el significado correcto; la frase «hay 95 % de probabilidad de que el verdadero esté en este intervalo» es una simplificación imprecisa que la gente usa: el valor verdadero no es azaroso, o está en este intervalo o no está, y lo que tiene probabilidad es el método. Como idea general sí sirve: el rango es el que probablemente cubre la verdad.

Lo que la encuesta de Andrea sí permite decir: «más de la mitad de los clientes está satisfecha» (todo el intervalo, de 65,4 % a 81,2 %, está sobre el 50 %). Lo que no permite: «tres de cada cuatro» (75 % cae dentro del intervalo, pero también 68 %, y la diferencia puede importar). Y para comparar con la encuesta del año pasado (por ejemplo, 70 %), el 70 % cae dentro del intervalo: con estos datos **no se puede decir que la satisfacción cambió**.

Qué determina el margen de error, y de ahí salen las decisiones de cuántos datos pedir:

- **El tamaño de la muestra:** más respuestas, margen más chico.
- **Qué tan repartida está la respuesta:** cerca del 50 % hay más incertidumbre; cerca del 5 % o del 95 %, menos.
- **El nivel de confianza:** exigir 99 % en lugar de 95 % ensancha el intervalo.

Y **no** depende (casi) del tamaño de la población: 120 respuestas sirven para un barrio de 5.000 clientes y para un país de 5 millones, si la muestra es al azar.

> **Laboratorio interactivo: Encuesta de clientes**
>
> Cambia el número de respuestas y el porcentaje de satisfechos y mira el margen de error alrededor de la cifra. Con el botón «Caso de Andrea» vuelves a 120 respuestas y 73,3 %. La lectura te dice cuántas respuestas harían falta para un margen de ±3 puntos.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-lab-2

*Diagrama: **Cuánto baja el margen.** Barras horizontales del margen de error al 95 % para un 50 % de satisfechos: 30 respuestas, ±17,9 puntos; 100, ±9,8; 400, ±4,9; 1.000, ±3,1; 2.000, ±2,2. Para dividir el margen por 2 hay que multiplicar la muestra por 4.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-diagrama-4))

Mira las barras: de 100 a 400 respuestas el margen baja a la mitad (de ±9,8 a ±4,9), y de 1.000 a 2.000 apenas baja un punto. **Los primeros datos valen mucho; los últimos, poco.** Por eso las encuestas serias suelen quedarse en el entorno de los mil encuestados, y por eso no tiene sentido pedir diez mil respuestas para saber si «la mayoría está contenta».

## Significancia estadística y valor p (*p-value*), contados con una moneda: qué dicen y qué no dicen

Hasta aquí se estimó una cifra. Muchas veces la pregunta es otra: ¿**hay** una diferencia, o es azar? Por ejemplo: el correo A convirtió 4,0 % y el B, 4,4 %, ¿el B es mejor o tuvo suerte? Para eso sirve el **valor p**, que se entiende con una moneda.

Te dan una moneda que «dicen» que es justa. La lanzas 10 veces y salen **9 caras**. ¿Te creerías que es justa? Si lo fuera, ver 9 caras o algo todavía más raro (0, 1, 9 o 10 caras) pasaría 22 veces de cada 1.024: un **2,1 %**. Ese 2,1 % es el valor p de tu resultado. Dicho en general:

> El **valor p** es qué tan raro sería ver un resultado como el tuyo, o más raro, **si en realidad no hubiera nada** (la moneda fuera justa, los dos correos fueran iguales).

*Diagrama: **El valor p con una moneda.** Barras con la frecuencia de cada número de caras al lanzar 10 veces una moneda justa: lo común es cerca de 5; las de los extremos (0, 1, 9 y 10 caras) están resaltadas y suman 2,1 %.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-diagrama-5))

Un valor p chico (por convención, menor que 0,05) dice: «si no hubiera diferencia, esto sería muy raro; entonces desconfío de que no haya diferencia». Se llama **significancia estadística** (*statistical significance*): la diferencia es «significativa» cuando el azar solo difícilmente la explicaría.

Qué **no** dice el valor p, y es donde más se tropieza. La Asociación Estadounidense de Estadística (*American Statistical Association*, ASA) lo puso por escrito en 2016, en una declaración de seis principios (fuente: [comunicado de la ASA](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf)):

- **No es la probabilidad de que la hipótesis (*hypothesis*, lo que se supone cierto y se quiere poner a prueba) sea cierta**, ni la de que los datos se deban solo al azar. Un p de 0,02 no quiere decir «hay 98 % de probabilidad de que el correo B sea mejor».
- **No mide el tamaño del efecto ni su importancia.** Una diferencia diminuta puede tener un valor p diminuto si la muestra es enorme.
- **Las decisiones no deberían basarse solo en que el valor p pase un umbral.** El 0,05 es una convención, no una ley natural; 0,049 y 0,051 son prácticamente lo mismo.
- **Hace falta decirlo todo:** cuántas comparaciones se hicieron y no solo la que salió bien (el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) y el [16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html) vuelven sobre esto).

En la práctica, el intervalo de confianza dice más que el valor p: dice **cuánta** diferencia hay y con qué incertidumbre, y no solo si «pasó la raya». Por eso en este curso se reporta primero el intervalo y después el valor p. Ambos nacen de la misma cuenta: si el intervalo del 95 % de la diferencia no incluye el cero, el valor p sale menor que 0,05, y al revés.

> **En la práctica.** Dos grupos de 20 tiendas de barrio reciben dos afiches distintos; el grupo B vendió 8 % más de salsa. Un analista le calcula el valor p y sale 0,4. No dice «los afiches son iguales»: dice «con 20 tiendas por grupo, una diferencia de 8 % puede ser puro azar». Si la decisión importa, se repite con más tiendas. Sin el valor p, alguien habría celebrado el 8 %.

## Cuánto es suficiente: tamaño de muestra, diferencia mínima que importa y riesgo que se acepta

«¿Cuántos datos necesito?» no tiene una respuesta única: depende de tres cosas que se deciden **antes** de recoger los datos.

1. **La diferencia mínima que importa.** ¿Qué tan chica puede ser una diferencia y aun así cambiar mi decisión? Detectar una diferencia de 1 punto pide muchos más datos que detectar una de 10.
2. **Cuánto riesgo de equivocarse acepto.** Dos errores posibles: decir que hay diferencia cuando no la hay (se controla con el 5 % del valor p) y no ver una diferencia que sí existe (se controla con la **potencia**, *statistical power*, que casi siempre se fija en 80 %: si la diferencia real es la mínima que importa, la prueba la encuentra 8 de cada 10 veces).
3. **Qué tan «ruidosa» es la medida.** Una conversión de 4 % tiene más ruido relativo que una de 40 %; las ventas por cliente de la muestra del curso (con una cola larga, de unos pocos clientes enormes) son muy variables.

Con la encuesta: para un margen de ±3 puntos con un 73,3 % de satisfechos hacen falta unas **835 respuestas**, siete veces las 120 de Andrea. Si a Camila le basta con saber si «más de la mitad» está satisfecha, 120 alcanzan; si necesita comparar con el 70 % del año pasado, no. **El tamaño de la muestra lo decide la decisión, no el costo de la encuesta.** El fondo técnico (poblaciones chicas, muestreo por grupos, cálculos de potencia) está en el curso «Muestreo y control de calidad» (con su [temario](https://aaramirez.github.io/mate-muestreo/temario.html) publicado); para las pruebas A/B, en el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html).

> **Laboratorio interactivo: Sembrar muestras**
>
> Toma 100 muestras de las líneas de pedido de Alimentos Ejemplo con un tamaño que eliges (de 10 a 500 líneas) y mira dónde caen sus promedios respecto del promedio verdadero de US$440. Compara el abanico con 10 líneas y con 500.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html#08-lab-3

### Práctica (en el navegador): Mira cuánto varía el promedio de una muestra a otra

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* Abre la consola de Python de Pyodide ([pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html), gratuita y sin registro) y pega las líneas de una en una. El [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica cómo abrir la consola y qué hace cada línea.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
print(round(df.venta.mean(), 2))
```

1. La última línea imprime el promedio verdadero de la venta por línea de pedido: **440.0** (la consola no escribe el cero final; son US$440,00).
2. Escribe `df.sample(50).venta.mean()` y pulsa Enter. Repítelo diez veces anotando cada número.
3. Cambia el 50 por 500 y repite otras diez veces.
4. Compara el margen de la encuesta de Andrea: `p = 88 / 120` y luego `1.96 * (p * (1 - p) / 120) ** 0.5`.

**Qué observar:** con muestras de 50 líneas, los promedios fueron de alrededor de US$350 a US$510 (en una corrida de prueba: 356 a 508), y con 500 líneas, de US$430 a US$475 (429 a 474). Tus números serán otros, porque la muestra es al azar, pero el abanico de 500 debería ser unas tres veces más angosto que el de 50: la raíz de 10 es 3,2. En el punto 4 debe salir cerca de 0.079 (7,9 puntos si lo multiplicas por 100): el margen de error de la encuesta.

## Significativo no es importante: una diferencia real puede ser demasiado pequeña para actuar

Con muchos datos, hasta una diferencia diminuta sale «significativa». Imagina que el correo de la tienda en línea se envía a un millón de personas por grupo y el B convierte 4,1 % frente a 4,0 % del A. El valor p es de unos 0,0003: la diferencia **no es azar**. Pero son 0,1 puntos: unas mil compras más por millón de correos. Si el correo B cuesta más de producir o se llevó el trabajo de tres personas, puede no valer la pena. **Significativo** responde «¿es real?», no «¿es importante?». La importancia depende del negocio: cuánto vale cada punto, cuánto cuesta el cambio y cuánto riesgo trae.

Lo contrario también ocurre: una diferencia grande con pocos datos puede no ser significativa. Eso no prueba que no exista; prueba que **los datos no alcanzan para decidir**. La respuesta correcta es «no sabemos todavía», y no «no hay efecto».

Un buen informe incluye las tres cosas: la **cifra** (la diferencia), su **intervalo** y su **importancia** para la decisión. En el [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) se ve cómo contarlo sin jerga a quien decide.

La idea clave: **Una cifra sin su incertidumbre es medio dato: el tamaño de la muestra decide cuánto se puede creer de una diferencia.**

### Pruébate

- **¿Qué diferencia hay entre población y muestra, y cuál es la estimación?**
  Respuesta: La población es el conjunto completo sobre el que se quiere saber algo; la muestra, la parte que se mide. La estimación es lo que se calcula con la muestra, y es una aproximación al valor verdadero de la población.
- **¿Por qué una muestra grande y sesgada puede ser peor que una pequeña al azar?**
  Respuesta: Porque el sesgo se equivoca siempre para el mismo lado y más datos no lo corrigen; el azar, en cambio, se equivoca sin inclinarse y baja al crecer la muestra.
- **La encuesta de Andrea dio 73,3 % con un margen de ±7,9 puntos. ¿Qué se puede decir y qué no?**
  Respuesta: Se puede decir que la verdad probablemente está entre 65,4 % y 81,2 %, así que más de la mitad de los clientes está satisfecha. No se puede decir que sean «tres de cada cuatro» con precisión, ni que haya cambiado frente a un 70 % anterior.
- **¿Cuántas respuestas hay que sumar para reducir el margen de error a la mitad?**
  Respuesta: Cuatro veces más. Por eso pasar de 100 a 400 respuestas baja el margen de ±9,8 a ±4,9 puntos, y duplicar de 1.000 a 2.000 apenas lo baja un punto.
- **¿Qué es el valor p y qué no es?**
  Respuesta: Es qué tan raro sería ver un resultado como el obtenido, o más raro, si no hubiera diferencia real. No es la probabilidad de que la hipótesis sea cierta ni mide el tamaño o la importancia del efecto.
- **¿Por qué «significativo» no quiere decir «importante»?**
  Respuesta: Porque con una muestra enorme una diferencia diminuta puede ser real y estadísticamente significativa, y aun así no valer lo que cuesta actuar sobre ella.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **desviación estándar** y cómo entra en el margen de error de un promedio?
   Pista: busca «error estándar de la media explicado».
2. ¿Qué es el **teorema del límite central** y por qué hace que los promedios de muestras se parezcan a una campana?
   Pista: busca «teorema del límite central explicado sin fórmulas».
3. ¿Qué es la **potencia estadística** (*statistical power*) y por qué se suele fijar en 80 %?
   Pista: busca «statistical power 80 percent why».
4. ¿Qué es el **problema de las comparaciones múltiples** y cómo se corrige (por ejemplo, con la corrección de Bonferroni)?
   Pista: busca «multiple comparisons problem explained».
5. ¿Qué es el **muestreo estratificado** y cuándo gana al muestreo simple al azar?
   Pista: busca «stratified sampling vs simple random sampling».

### Para saber más

- [Wikipedia: Margin of error (inglés)](https://en.wikipedia.org/wiki/Margin_of_error) · lectura
- [Wikipedia: Confidence interval (inglés)](https://en.wikipedia.org/wiki/Confidence_interval) · lectura
- [Wikipedia: p-value (inglés)](https://en.wikipedia.org/wiki/P-value) · lectura
- [Comunicado de la ASA sobre significancia estadística y valores p, 2016 (inglés)](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf) · referencia
- [Wikipedia: Sampling (statistics) (inglés)](https://en.wikipedia.org/wiki/Sampling_%28statistics%29) · lectura
- [«Muestreo y control de calidad»: cómo se elige y se dimensiona una muestra](https://aaramirez.github.io/mate-muestreo/temario.html) · curso hermano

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

---

# Cohortes, embudos y análisis de canasta: seguir el comportamiento en el tiempo

*Camila Rojas le hace tres preguntas a Tomás Quintero. ¿La promoción de bienvenida de marzo de 2025 trajo clientes que valieron la pena? ¿En qué paso de la preventa se pierden los pedidos? ¿Qué productos conviene ofrecer juntos? Este capítulo enseña las tres herramientas que las contestan: la cohorte y su matriz de retención, el embudo y el análisis de canasta, con soporte, confianza y lift. Harás tres laboratorios y dos prácticas con los datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo**, llega con tres preguntas a la mesa de **Tomás Quintero**. La primera: en marzo de 2025 mercadeo hizo una promoción de bienvenida para tiendas nuevas, ¿esos clientes se quedaron? La segunda: de cada mil visitas de los vendedores de preventa, ¿cuántas terminan en un pago, y dónde se caen las demás? La tercera: **Marcela Bustos**, la gerenta comercial, quiere armar combos, ¿qué productos se compran juntos? Son tres preguntas de la misma familia: no miran un total, miran **cómo se comporta algo a lo largo del tiempo o de un proceso**. Una advertencia: las prácticas de este capítulo tienen código; si no programas, lee el primer párrafo de cada una y salta a los laboratorios. Todos los datos son sintéticos: una muestra de 1.000 clientes de una empresa inventada.

En el [capítulo 9](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html) los clientes se dividieron por cuánto y con qué frecuencia compran. Aquí se agrega una dimensión nueva, el tiempo, y se anticipa el [capítulo 11](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html), que explica por qué cambió una cifra y no solo cómo se comportó.

## Los alumnos de una promoción: comparar a quienes empezaron en el mismo momento

Imagina que una universidad quiere saber si sus egresados consiguen empleo. Un promedio de todos los egresados, de todos los años, mezclaría a quien se graduó ayer con quien se graduó hace veinte años. Lo útil es comparar a **la promoción de 2020 un año después de graduarse** con **la promoción de 2021 un año después de graduarse**: la misma edad, grupos distintos.

> **Imagínalo así.** Las promociones de egresados. Un total de todos los clientes mezcla a los que llegaron ayer con los que llevan años: no se puede saber si algo mejora, porque los jóvenes y los viejos se comportan distinto. Una **cohorte** (*cohort*) es la «promoción»: el grupo de clientes que empezó en el mismo mes. Compararlas, siempre a la misma edad, es lo que permite ver si las promociones nuevas salen mejores o peores que las viejas.

La idea parece pequeña, pero cambia la pregunta. «¿Cuántos clientes activos tenemos?» da un número que sube y baja por mil razones. «De los clientes que empezaron en marzo de 2025, ¿cuántos siguen comprando seis meses después?» tiene una respuesta que se puede comparar con la de cualquier otro mes.

## Cohorte (*cohort*) y matriz de retención: filas por mes de ingreso, columnas por meses de antigüedad

La herramienta que ordena esa comparación es la **matriz de retención** (*retention matrix*) o matriz de cohortes. Se arma en tres pasos:

1. A cada cliente se le asigna su cohorte: el mes de su primera compra.
2. Para cada compra se calcula la **antigüedad** (*age*): cuántos meses pasaron desde la primera compra. El mes de la primera compra es el mes 0.
3. Se cuenta, para cada cohorte y cada antigüedad, qué porcentaje del grupo original compró ese mes.

Cada fila es una cohorte; cada columna, una antigüedad; cada celda, un porcentaje. La primera columna (mes 0) es siempre 100 %, por definición. Ojo con el significado: aquí **retención** quiere decir «compró ese mes», no «sigue siendo cliente». Una tienda de barrio que compra cada dos meses aparece y desaparece de la matriz aunque nunca se haya ido. Por eso las curvas de esta muestra se estabilizan alrededor del 20 %, y no en cero ni en cien.

*Diagrama: **De la fecha de calendario a la antigüedad.** Arriba, tres tiendas de ejemplo con sus meses de compra en el calendario: A compra en marzo, abril y junio; B, en abril, mayo y julio; C, en marzo y abril. En el medio, cada compra se reubica por antigüedad al restar el mes de la primera compra: A y B compran en los meses 0, 1 y 3, y C en los meses 0 y 1. Abajo, la matriz: la cohorte de marzo (A y C) y la de abril (B), con cuántas tiendas de cada una compraron en cada mes de antigüedad.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-diagrama-1))

En la muestra del curso hay **347 clientes nuevos** (dados de alta desde diciembre de 2024, entre tiendas y clientes en línea) repartidos en 24 cohortes, una por cada mes de la ventana de datos. Tienen un tamaño muy desigual: de 8 a 20 clientes cada una, salvo la de marzo de 2025, que tiene **71**. Esa cohorte es especial: es la de la promoción de bienvenida, que trajo 60 tiendas nuevas.

Con qué se hace, con herramientas públicas del mercado:

| Herramienta | Cómo se arma la matriz |
|---|---|
| Hoja de cálculo (Excel, LibreOffice Calc, Google Sheets) | Una columna con el mes de la primera compra, otra con la antigüedad, y una tabla dinámica (*pivot table*) con cohorte en filas, antigüedad en columnas y conteo distinto de clientes |
| SQL (*Structured Query Language*, lenguaje de consulta estructurado) | Una consulta intermedia con la primera compra por cliente (`MIN(fecha)`; en SQLite, con una [expresión de tabla común](https://www.sqlite.org/lang_with.html)) y un `GROUP BY` por cohorte y antigüedad |
| Python con pandas | `pivot_table` con `aggfunc="nunique"`, que es lo que hace la primera práctica de este capítulo |
| Analítica web y de producto, como Google Analytics 4 | Trae una exploración de cohortes ya hecha ([ayuda de Google](https://support.google.com/analytics/answer/9670133)) |
| Herramientas de inteligencia de negocios (*Business Intelligence*, BI) como Power BI, Looker Studio o Metabase | Un mapa de calor sobre la tabla dinámica de cohortes, que se mantiene viva en un tablero |
| Un asistente de inteligencia artificial (*artificial intelligence*, IA) | Puede escribir el código de la matriz; hay que verificar a mano una cohorte pequeña (capítulo 15) |

## Cómo leer una matriz de cohortes: curva que se aplana, cohortes que mejoran o empeoran y el efecto de una promoción

Una matriz de cohortes se lee en tres direcciones.

**De izquierda a derecha, por fila**: la curva de una cohorte. Casi siempre cae rápido en los primeros meses y después **se aplana**: quienes se quedaron más allá de cierto mes tienden a seguir. El punto donde se aplana dice cuánto vale un cliente nuevo: si la curva se aplana en 25 %, de cada cuatro clientes nuevos uno se vuelve habitual.

**De arriba hacia abajo, por columna**: ¿las cohortes nuevas son mejores o peores que las viejas? Si en el mes 3 las cohortes de 2025 retienen alrededor del 35 % y las de 2026 el 50 %, el proceso de captación mejoró. Esa es la comparación que ningún total puede hacer.

**En diagonal**: una franja de color que cruza varias cohortes a la vez señala un mes del calendario, no una antigüedad. Un diciembre de ventas altas pinta una diagonal clara, y no tiene nada que ver con cuántos meses llevaba cada cliente.

*Diagrama: **Matriz de retención de las cohortes de 2025.** Cada fila es el mes de la primera compra de un grupo de clientes nuevos (entre paréntesis, su tamaño) y cada columna, los meses desde esa primera compra. El color más fuerte indica un porcentaje más alto de clientes que compraron ese mes. La fila de marzo de 2025, con 71 clientes, es la de la promoción de bienvenida: entre los meses 2 y 6 queda de 5 a 10 puntos por debajo de las demás cohortes juntas (28, 28, 28, 21 y 20 % contra 38, 34, 33, 29 y 28 %), una diferencia que sugiere un enfriamiento pero que está dentro del ruido. Las celdas vacías de la esquina inferior derecha son meses que todavía no pasaron, no clientes perdidos.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-diagrama-2))

La cohorte de la promoción de marzo de 2025 es un buen ejemplo de lectura. Al mes 1 compra el 38 % de sus 71 clientes, casi igual que el 37 % del resto de las cohortes juntas. Pero del mes 2 al mes 6 cae a 28 %, 28 %, 28 %, 21 % y 20 %, y las demás cohortes, sumadas, están en 38 %, 34 %, 33 %, 29 % y 28 %. Entre los meses 2 y 6, los clientes de la promoción compran **de 5 a 10 puntos menos** que los otros clientes nuevos. Eso **sugiere** que una parte de ellos se enfrió antes, pero la diferencia es del tamaño del ruido: con 71 clientes contra poco más de 200 del resto, el margen de error al 95 % de una diferencia entre dos porcentajes así es de unos ±12 puntos. Del mes 8 en adelante, las dos curvas se confunden. En palabras de Tomás para Camila: la promoción trajo muchos clientes y los datos sugieren que una parte se enfrió en el segundo trimestre, pero con esta muestra no alcanza para afirmarlo.

Dos cuidados que cambian la conclusión.

**Las cohortes chicas son ruidosas.** Con 8 clientes, un solo cliente que vuelve o no vuelve mueve la celda 12,5 puntos. Con 20 clientes, 5 puntos. Con 71, 1,4 puntos. Por eso, en esta muestra, las cohortes de 8 a 20 clientes se ven a los saltos, y una cifra como «62,5 % en el mes 4» de la cohorte de febrero de 2026 es apenas 5 clientes de 8. Antes de decir que una cohorte «mejoró», hay que mirar su tamaño. Es el mismo problema de la muestra pequeña del [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html), pero ahora repetido fila por fila.

**La diferencia entre cohortes no prueba qué la causó.** La promoción atrajo a un tipo de cliente (el que llega por una oferta) y es posible que esa gente se comporte distinto con o sin promoción. Para saber si la promoción **causó** la diferencia haría falta comparar con un grupo parecido al que no se le hizo, y eso lo enseña el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html).

Y hay que cuidarse de leer la parte vacía como mala noticia. Las cohortes más recientes no han tenido tiempo de llegar a los meses 6 o 12; esas celdas **no existen todavía** y no se pintan como cero.

> **Laboratorio interactivo: Matriz de cohortes**
>
> Elige el mes de ingreso de una cohorte de tiendas y clientes nuevos y mira su curva de retención frente a la de la promoción de marzo de 2025 y a la del resto de las cohortes juntas. Con el control de antigüedad fija el mes que quieres leer y mira cuántos clientes hay detrás del porcentaje: con una cohorte chica, un solo cliente mueve la cifra varios puntos. Debajo está la matriz completa, con la cohorte elegida resaltada.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-lab-1

## Embudo (*funnel*): visita, cotización, pedido, entrega y pago; conversión por paso y dónde está la fuga mayor

Una cohorte sigue a las personas a través de los meses. Un **embudo** (*funnel*) las sigue a través de **los pasos de un proceso**. Se llama así por su forma: ancho arriba, angosto abajo, porque en cada paso se pierde gente.

El de preventa de Alimentos Ejemplo tiene cinco pasos, que sirven para ubicar qué sistema guarda cada dato: la **visita** del vendedor al cliente (registrada en la app de preventa), la **cotización** que arma el vendedor, el **pedido** que entra al sistema de gestión empresarial (*Enterprise Resource Planning*, ERP), la **entrega** que sale del almacén y el **pago**. Los números del ejemplo, de cada mil visitas:

| Paso | Clientes | Conversión desde el paso anterior | Se pierden |
|---|---|---|---|
| Visita | 1.000 |  |  |
| Cotización | 600 | 60,0 % | 400 |
| Pedido | 420 | 70,0 % | 180 |
| Entrega | 400 | 95,2 % | 20 |
| Pago | 380 | 95,0 % | 20 |

La **conversión** (*conversion rate*) de un paso es la fracción que pasa al siguiente. La conversión total, de visita a pago, es de 38 %. De las 620 visitas que no terminan en pago, 400 se pierden entre la visita y la cotización: ahí está la **fuga mayor**, casi dos tercios de las pérdidas (400 de 620) en una sola esquina. Son cifras de ejemplo del curso y no salen de los archivos de datos; las usa solo el laboratorio de este capítulo.

*Diagrama: **El embudo de preventa.** Cinco barras horizontales que se angostan: 1.000 visitas, 600 cotizaciones, 420 pedidos, 400 entregas y 380 pagos. Entre cada par de barras, la conversión del paso (60,0 %, 70,0 %, 95,2 % y 95,0 %) y las pérdidas. La fuga mayor, de visita a cotización, se marca en un color distinto con el texto «Fuga mayor: 400 clientes».* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-diagrama-3))

Mirar dónde está la mayor fuga es el primer paso, no el último. Hay tres preguntas que Tomás se hace antes de proponer algo:

- **¿Cuánto cuesta arreglar ese paso?** Perder una cotización es perder una oportunidad; perder una entrega es perder una venta que ya se hizo y que ya se movió en el almacén. Una fuga más chica al final del embudo puede ser más cara.
- **¿Es una fuga o es lo normal?** Que solo 60 de cada 100 visitas terminen en cotización puede ser sano: no todas las visitas buscan comprar.
- **¿Mido a las mismas personas?** Las 380 personas que pagan este mes pueden venir de visitas del mes pasado. Un embudo bien hecho sigue al **mismo grupo de visitas** de principio a fin, que es una cohorte de visitas.

Una cuenta que ayuda a priorizar: mejorar en 5 puntos cada paso, uno a la vez, no rinde lo mismo. Subir la conversión de visita a cotización de 60 % a 65 % lleva de 380 a 412 pagos (unos 32 más); subir la de entrega a pago de 95,0 % a 100 % solo lleva de 380 a 400 (20 más). El laboratorio lo calcula por ti.

## Embudos con segmentos: el mismo proceso se comporta distinto en cada canal

Un embudo promedio puede esconder el problema, igual que el promedio del [capítulo 6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html). Si se parte el mismo embudo por región, aparece otra historia. Con los números de ejemplo del curso, repartidos para que sumen exactamente los de arriba:

| Región | Visitas | Cotizaciones | Pedidos | Entregas | Pagos | De visita a pago |
|---|---|---|---|---|---|---|
| Norte | 380 | 240 | 170 | 163 | 156 | 41,1 % |
| Centro | 350 | 220 | 160 | 153 | 146 | 41,7 % |
| Sur | 270 | 140 | 90 | 84 | 78 | 28,9 % |

El Sur convierte 51,9 % de las visitas en cotización, contra 63,2 % del Norte y 62,9 % del Centro, y 64,3 % de las cotizaciones en pedidos, contra 70,8 % y 72,7 %. Ningún paso del Sur está roto del todo, pero el Sur pierde un poco en cada uno, y eso se nota solo al partir el embudo. Partir un embudo es **segmentar** (capítulo 9) un proceso en lugar de una cartera: por región, por canal, por vendedor, por producto cotizado, por mes de ingreso del cliente.

Con las herramientas del mercado, un embudo se arma con una tabla dinámica de conteos por paso y segmento, con un gráfico de embudo de Power BI o Looker Studio, o con las exploraciones de embudo que traen las herramientas de analítica web (por ejemplo, la [exploración de embudo de Google Analytics 4](https://support.google.com/analytics/answer/9327974)). En la hoja de cálculo es una columna de conteos y otra de divisiones.

> **Laboratorio interactivo: Embudo de pedidos**
>
> Mueve la conversión de cada uno de los cuatro pasos del embudo de preventa y mira cuántos clientes llegan al pago. Puedes cambiar a la vista de una región para ver su propio embudo. La tabla de abajo te dice cuántos pagos más da subir 5 puntos cada paso, para decidir cuál conviene mejorar primero.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-lab-2

## Análisis de canasta (*market basket analysis*): qué productos se compran juntos, con soporte, confianza y *lift*, explicados con frutas y panes

El análisis de canasta (*market basket analysis*) mira **qué entra junto en el mismo carrito**. Su unidad no es el cliente ni el mes: es el pedido, la «canasta». Nació en los supermercados, con los datos de las cajas registradoras, y su descripción formal más citada es de 1993 (Agrawal, Imieliński y Swami; ver la [explicación en Wikipedia](https://en.wikipedia.org/wiki/Association_rule_learning)).

Tres medidas lo cuentan todo. Se explican con una panadería de barrio que mira diez tiques de caja.

> **Imagínalo así.** Diez tiques de una panadería. En 5 de los 10 tiques hay pan; en 4, mantequilla; en 3, las dos cosas. **Soporte** (*support*): en qué fracción de todos los tiques aparecen las dos juntas, 3 de 10, o 30 %. **Confianza** (*confidence*): de los tiques con pan, ¿en cuántos hay también mantequilla?, 3 de 5, o 60 %. ***Lift***: cuántas veces más de lo esperado por azar. La mantequilla aparece en el 40 % de todos los tiques; con pan aparece en el 60 %; 60 entre 40 es 1,5. La gente que lleva pan lleva mantequilla 1,5 veces más de lo que se esperaría si las dos cosas no tuvieran nada que ver.

La misma panadería ayuda a leer el *lift* en las otras direcciones. Si el *lift* es **1**, las dos cosas se compran juntas lo que se esperaría por azar: no hay relación. Si es **mayor que 1**, se compran juntas más de lo esperado. Si es **menor que 1**, menos: probablemente son **sustitutos**. En esa panadería, las manzanas y las peras casi nunca van en el mismo tique, porque quien lleva manzanas no necesita peras: con manzanas en 6 tiques, peras en 4 y las dos juntas en 1, el soporte es de 10 %, la confianza de manzana a pera es de 16,7 % y el *lift* es de 0,42.

*Diagrama: **Diez tiques y tres medidas.** Diez recuadros, uno por tique de la panadería; cada uno marca si lleva pan (P) o mantequilla (M). Cinco llevan pan, cuatro llevan mantequilla y tres llevan las dos cosas. A la derecha, el cálculo paso a paso: soporte de pan y mantequilla = 3 de 10 = 30 %; confianza de pan a mantequilla = 3 de 5 = 60 %; soporte de la mantequilla = 4 de 10 = 40 %; *lift* = 60 % entre 40 % = 1,5.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-diagrama-4))

Con los pedidos de la muestra (19.636 pedidos, 46.919 líneas) los números son estos:

| Par de productos | Soporte | Confianza | *Lift* | Lectura |
|---|---|---|---|---|
| Pasta larga con salsa de tomate | 19,7 % | 65,7 % (de pasta a salsa) | 1,32 | Se compran juntas más de lo esperado |
| Pasta corta con salsa de tomate | 17,3 % | 67,0 % (de pasta a salsa) | 1,34 | Igual: es la asociación más fuerte de la muestra |
| Galletas de chocolate con bebida en polvo de naranja | 6,5 % | 24,5 % (de galletas a bebida) | 0,79 | Se compran juntas **menos** de lo esperado |

La salsa de tomate está en el 49,8 % de todos los pedidos; con pasta larga está en el 65,7 %, y con pasta corta, en el 67,0 %. De ahí el *lift* de 1,32 y 1,34. La confianza **no es simétrica**: de salsa a pasta larga es de solo 39,6 %, porque mucha gente lleva salsa sin pasta. El *lift*, en cambio, es igual en las dos direcciones.

*Diagrama: **La escala del *lift*.** Una regla horizontal con el 1 en el centro, que es lo que daría el azar. A la izquierda, en rojo, lo que se compra junto menos de lo esperado; a la derecha, en verde, más de lo esperado. Sobre la escala están tres pares de la muestra: galletas de chocolate con bebida en polvo de naranja (0,79), pasta larga con salsa de tomate (1,32) y pasta corta con salsa de tomate (1,34).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-diagrama-5))

Casi todos los demás pares de la muestra tienen un *lift* entre 0,73 y 0,85. Una razón probable: un pedido tiene pocas líneas (de una a cinco), y cada producto que entra le quita lugar a otro. Lo que destaca, entonces, son los dos pares de pasta con salsa. Cuidado con una trampa: el *lift* a secas premia los pares raros. Un par que aparece en 3 pedidos de 19.636 puede tener un *lift* altísimo sin ninguna importancia comercial. Por eso las reglas se filtran siempre con un **soporte mínimo**, por debajo del cual la regla no se mira.

> **Laboratorio interactivo: Canasta de Alimentos Ejemplo**
>
> Elige dos productos de los ocho y mira su soporte, su confianza en las dos direcciones y su *lift*, con una lectura en palabras. Con el control de soporte mínimo filtras la lista de los 28 pares: mira qué pares quedan y cuáles se compran juntos más de lo esperado.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html#10-lab-3

### Práctica (en el navegador): Un análisis de canasta en la consola de Pyodide

Esta práctica tiene código; si no programas, lee este párrafo y salta al laboratorio de canasta. Abre la consola de Python de Pyodide (`https://pyodide.org/en/stable/console.html`, gratuita y sin registro, explicada en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)) y pega el bloque. Calcula el soporte, la confianza y el *lift* de pasta larga con salsa de tomate.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
canasta = df.groupby("pedido_id").producto.apply(set)
N = len(canasta)
def soporte(*productos):
    return sum(all(p in c for p in productos) for c in canasta) / N
a, b = "Pasta larga", "Salsa de tomate"
sab, sa, sb = soporte(a, b), soporte(a), soporte(b)
print("pedidos:", N)
print("soporte:", round(sab * 100, 1), "%")
print("confianza:", round(sab / sa * 100, 1), "%")
print("lift:", round(sab / (sa * sb), 2))
```

1. Pega el bloque y espera el resultado.
2. Cambia `a` por `"Galletas de chocolate"` y `b` por `"Bebida en polvo de naranja"`, y vuelve a correr desde la línea de `a, b`.
3. Prueba con `"Mayonesa"` y `"Arvejas en conserva"`.

**Qué observar:** que pasta larga con salsa da un *lift* de 1,32 y que galletas de chocolate con bebida da 0,79, menos de lo que daría el azar. Compara con el laboratorio y piensa qué le dirías a Marcela: ¿qué par pondrías junto en un combo, y por qué no el otro?

## De la asociación a la acción: ubicación en el estante, combos y recomendaciones, y el riesgo de confundir compra conjunta con causa

Una regla de canasta es una hipótesis para actuar. En un supermercado se traduce en **ubicación**: poner la salsa cerca de la pasta, o a propósito lejos para que el cliente cruce el pasillo. En el catálogo de preventa y en la tienda en línea, en **combos** («pasta y salsa con un precio especial») y en **recomendaciones** («quienes llevaron esto también llevaron aquello»). Para Alimentos Ejemplo, el combo de pasta y salsa es la propuesta natural, y Tomás se la llevaría a Marcela con los dos números que cuentan: cerca de dos de cada tres pedidos con pasta ya llevan salsa, así que el margen para crecer está en el tercio restante.

Un hallazgo trivial no es un hallazgo. Que la pasta se compre con salsa lo sabía cualquier vendedor. Las reglas que valen la pena son las **no evidentes que además tienen soporte suficiente**. Para encontrarlas con muchas referencias se usan algoritmos como Apriori, que están en bibliotecas públicas como [`mlxtend`](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/association_rules/) de Python. Para ocho productos basta contar a mano, como hace la práctica.

Y la advertencia de siempre: **compra conjunta no es causa**. Que la pasta y la salsa se lleven juntas no demuestra que bajar el precio de la salsa venda más pasta. Puede que ambas dependan de algo que no está en la tabla, como la receta que el cliente ya tenía en mente. Un combo es una intervención, y una intervención se prueba con un experimento, como se verá en el [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html).

### Práctica (en el navegador): Una matriz de cohortes con `pivot_table`

Esta práctica tiene código; si no programas, lee este párrafo y salta al laboratorio de cohortes. En la misma consola de Pyodide, pega el bloque. Une los clientes nuevos con sus compras, calcula la cohorte (mes de la primera compra) y la antigüedad de cada compra, y arma la matriz de retención con `pivot_table`.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"))
cli = pd.read_csv(open_url(URL + "clientes.csv")).drop_duplicates("cliente_id")
df["mes"] = df.fecha.str[:7]
primera = df.groupby("cliente_id").mes.min().rename("cohorte")
nuevos = cli[cli.fecha_alta >= "2024-12-01"].cliente_id
d = df[df.cliente_id.isin(nuevos)].drop_duplicates(["cliente_id", "mes"]).join(primera, on="cliente_id")
d["edad"] = (pd.PeriodIndex(d.mes, freq="M") - pd.PeriodIndex(d.cohorte, freq="M")).map(lambda x: x.n)
m = d.pivot_table(index="cohorte", columns="edad", values="cliente_id", aggfunc="nunique", fill_value=0)
ret = m.div(m[0], axis=0).mul(100).round(0)
print(m[0].loc["2025-01":"2025-06"])
print(ret.iloc[:, :9].loc["2025-01":"2025-06"])
```

1. Pega el bloque. La primera tabla es el tamaño de cada cohorte y la segunda, su retención de los meses 0 a 8.
2. Mira la fila de `2025-03` y compárala con sus vecinas.
3. Cambia `.loc["2025-01":"2025-06"]` por `.loc["2026-06":"2026-11"]` y mira los ceros de la esquina.

**Qué observar:** en qué mes se aplana la curva de cada cohorte, que la cohorte `2025-03` tiene 71 clientes y las demás entre 8 y 20, y que las celdas en cero de las cohortes recientes son meses que todavía no ocurrieron. Con `fill_value=0` no se distingue «no volvió» de «todavía no pasó»: esa distinción, que el laboratorio sí hace, hay que hacerla a mano.

> **En la práctica.** Imagina que un fabricante regional con ventas por preventa mide su embudo con el total del mes y ve una conversión estable. Al partirlo por zona podría descubrir que una de ellas convierte bastante menos en el primer paso, y una hipótesis a revisar sería que sus vendedores cotizan sin consultar el inventario y luego el cliente se enfría. Habría que comprobarlo con los datos de esa zona; si fuera cierto, arreglarlo costaría una conversación, no una campaña. La lección: un embudo promedio puede estar estable mientras un segmento se cae, y eso solo se ve al partirlo.

### Pruébate

- **¿Por qué la primera columna de una matriz de retención siempre es 100 %?**
  Respuesta: Porque el mes 0 es el de la primera compra, y por definición todos los clientes de una cohorte compraron en su primer mes.
- **La cohorte de febrero de 2026 tiene 8 clientes y muestra 62,5 % en el mes 4. ¿Qué tanto se puede creer?**
  Respuesta: Poco: 62,5 % son 5 clientes de 8, y un cliente más o menos mueve la cifra 12,5 puntos. Con cohortes chicas hay que mirar el conteo, no solo el porcentaje.
- **En un embudo, 1.000 visitas llegan a 600 cotizaciones. ¿Cuánto es la conversión del paso y cuánto la total si al final pagan 380?**
  Respuesta: La conversión del paso es 600 entre 1.000, 60 %. La total es 380 entre 1.000, 38 %.
- **Si el *lift* de dos productos es 0,79, ¿qué significa?**
  Respuesta: Se compran juntos menos de lo que se esperaría por azar: probablemente se sustituyen o compiten por lugar en el pedido. No sirven como combo sin otra evidencia.
- **¿Por qué la confianza de pasta a salsa (65,7 %) no es igual a la de salsa a pasta (39,6 %)?**
  Respuesta: Porque parten de grupos distintos: la salsa aparece en casi la mitad de los pedidos y la pasta larga en el 30 %, así que muchos pedidos llevan salsa sin pasta. El *lift* sí es simétrico.
- **¿La cohorte de la promoción de marzo de 2025 demuestra que la promoción causó que los clientes se enfriaran?**
  Respuesta: No. Muestra que ese grupo compró menos entre los meses 2 y 6; para atribuirlo a la promoción haría falta compararlo con un grupo parecido sin promoción.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **análisis de supervivencia** (*survival analysis*) y la **curva de Kaplan-Meier**, que sí tratan los datos que todavía no se pueden observar?
   Pista: busca «Kaplan-Meier curve explicación sencilla».
2. ¿Qué es una **cohorte de comportamiento** (*behavioral cohort*, grupos por lo que hace el cliente y no por cuándo empezó) y cuándo conviene más que una por mes de ingreso?
   Pista: busca «behavioral cohorts vs acquisition cohorts».
3. ¿Cómo funciona el algoritmo **Apriori** y por qué usa el soporte mínimo para ahorrar cálculos?
   Pista: busca «Apriori algorithm downward closure explicación».
4. Además del soporte, la confianza y el *lift*, existe la **convicción** (*conviction*). ¿Qué mide?
   Pista: busca «conviction association rules».

### Para saber más

- [Wikipedia: análisis de cohortes (inglés)](https://en.wikipedia.org/wiki/Cohort_analysis) · lectura
- [Wikipedia: aprendizaje de reglas de asociación (inglés)](https://en.wikipedia.org/wiki/Association_rule_learning) · lectura
- [Ayuda de Google Analytics 4: exploración de cohortes](https://support.google.com/analytics/answer/9670133) · referencia
- [Ayuda de Google Analytics 4: exploración de embudos](https://support.google.com/analytics/answer/9327974) · referencia
- [mlxtend: reglas de asociación en Python (inglés)](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/association_rules/) · referencia

La idea clave: **El promedio de todos los clientes mezcla cohortes jóvenes y viejas: para ver si algo mejora hay que comparar grupos que empezaron al mismo tiempo.**

---

# Precio, volumen y mezcla, y la varianza contra el presupuesto

*Valeria Saavedra, la directora financiera de Alimentos Ejemplo, mira el tablero de Tomás Quintero y hace dos preguntas que no se contestan con un total: por qué las ventas de tres productos subieron frente al año pasado y por qué la venta real quedó por debajo del presupuesto. Este capítulo enseña a repartir una variación en efectos que suman el total: volumen, precio y mezcla, dibujados en un puente, y la varianza contra el presupuesto, que baja de la cifra total a la región y al mes. Harás dos laboratorios y dos prácticas con los datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html.

**Valeria Saavedra**, la directora financiera (*Chief Financial Officer*, CFO) de **Alimentos Ejemplo**, abre el tablero «Ventas · noviembre 2026» de **Tomás Quintero** y señala dos cosas. Primera: los tres productos más vendidos suman US$307 mil más que el año pasado, pero casi no vendieron más cajas. «¿De dónde salió el aumento?». Segunda: la venta real de enero a noviembre quedó 2,4 % por debajo del presupuesto. «¿Y de dónde salió la diferencia?». **Camila Rojas** le recuerda a Tomás la regla del curso: la respuesta no puede ser una tabla de cifras ni una jerga de finanzas; tiene que ser una explicación en pasos que se pueda contar en un minuto. Este capítulo es el de esas explicaciones. Una advertencia: las prácticas de este capítulo tienen código (o una hoja de cálculo); si no programas, lee el primer párrafo de cada una y salta a los laboratorios. Todo es sintético: una muestra de clientes de una empresa inventada, no los US$100 millones de ventas anuales de la empresa.

En el [capítulo 6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html) se vio cómo un promedio puede esconder dos grupos. Aquí pasa algo parecido con el precio medio: una cifra que cambia puede esconder tres historias a la vez. Y el [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) enseñará a contar el resultado como mensaje; aquí se aprende a encontrarlo.

## El supermercado que vende más y gana menos: tres razones posibles para un mismo resultado

Un supermercado vende este año 1.100 cajas de un producto y el año pasado vendía 1.000. Pero el ingreso bajó de US$10.000 a US$9.570. ¿Cómo es posible? Hay tres explicaciones, y las tres pueden ser ciertas a la vez:

- **Precio**: cada caja se vendió más barata (rebajas, ofertas, descuentos a los grandes clientes).
- **Volumen**: se vendieron más cajas en total (esto, por sí solo, sube el ingreso).
- **Mezcla** (*mix*): dentro de las cajas vendidas, hubo más de lo barato y menos de lo caro, así que el precio medio bajó aunque ningún precio individual cambiara.

> **Imagínalo así.** La bolsa del mercado. Piensa en una bolsa de compras. Pagar más porque subieron los precios (precio), llevar más cosas (volumen) y llevar más cosas baratas que caras (mezcla) son tres razones distintas para que la cuenta cambie, y la cajera solo ve el total. El analista de negocio hace de «auditor de la bolsa»: separa la cuenta en esas tres partes, para que cada una se explique con una causa distinta y se le asigne una acción distinta.

*Diagrama: **Un mismo ingreso, tres explicaciones.** A la izquierda, el ingreso del supermercado de ejemplo cae de US$10.000 a US$9.570 aunque las cajas suben de 1.000 a 1.100. A la derecha, tres tarjetas con las razones posibles: el precio (se vendió más barato), el volumen (se vendió más cantidad) y la mezcla (más de lo barato y menos de lo caro). Una flecha lleva de las tres a una sola pregunta de quien decide: ¿cuál pesó más?* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-diagrama-1))

Por qué importa separar las tres: cada una pide una decisión distinta. Un efecto precio negativo habla de la política de descuentos. Un efecto volumen negativo, de la demanda o de la distribución. Un efecto mezcla negativo, de qué productos se promueven y qué clientes crecen. Si el analista solo dice «las ventas bajaron», la directora no sabe a quién llamar.

## Efecto volumen, efecto precio y efecto mezcla (*price-volume-mix*, PVM): la descomposición paso a paso con tres productos

El método se llama **precio, volumen y mezcla** (*price-volume-mix*, **PVM**) y lo usan las áreas de finanzas de muchos sectores. Su idea es **mover una cosa a la vez** y ver cuánto cambia el ingreso en cada paso. Se aprende mejor con un ejemplo chico antes de pasar a los datos reales.

Dos productos de ejemplo, el año pasado y este año:

| Producto | Año pasado | Este año |
|---|---|---|
| Galletas | 100 cajas × US$40 = US$4.000 | 140 cajas × US$42 = US$5.880 |
| Salsa | 100 cajas × US$60 = US$6.000 | 90 cajas × US$66 = US$5.940 |
| **Total** | **200 cajas, US$10.000** (precio medio US$50) | **230 cajas, US$11.820** |

El ingreso subió US$1.820. Se mueve una cosa a la vez:

1. **Volumen**: ¿cuánto habría subido el ingreso solo por vender 30 cajas más, con la misma proporción de productos y los mismos precios? Con 230 cajas al precio medio del año pasado, US$11.500. Efecto volumen: +US$1.500.
2. **Mezcla**: ahora se cambia la proporción. De las 230 cajas, 140 son de galletas (la barata) y 90 de salsa (la cara), en lugar de mitad y mitad. Con los precios del año pasado, eso vale 140 × 40 + 90 × 60 = US$11.000. Es US$500 menos que los US$11.500 del paso anterior. Efecto mezcla: −US$500.
3. **Precio**: por último, se ponen los precios de este año. De US$11.000 se pasa a US$11.820. Efecto precio: +US$820.

Los tres efectos suman exactamente la variación: 1.500 − 500 + 820 = 1.820. Esa es la prueba que siempre hay que hacer: **si los efectos no suman el total, hay un error**.

*Diagrama: **Tres pasos, cada uno cambia una sola cosa.** De izquierda a derecha: el ingreso del año pasado (US$10.000, 200 cajas, precio medio US$50); el ingreso con más cajas y la misma proporción de productos (US$11.500: efecto volumen +1.500); el ingreso con las cajas de este año, pero con los precios del año pasado (US$11.000: efecto mezcla −500); y el ingreso de este año con sus precios (US$11.820: efecto precio +820). Abajo, la suma de los tres efectos, 1.820, es la variación total.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-diagrama-3))

Con los datos del curso, el ejercicio es el mismo, con **tres productos** y los 11 primeros meses de cada año (enero a noviembre): las galletas de avena, la salsa de tomate y la bebida en polvo de naranja. Los números salen del archivo `puente-pvm.csv`:

| Producto | Cajas 2025 | Precio medio 2025 | Cajas 2026 | Precio medio 2026 |
|---|---|---|---|---|
| Galletas de avena | 31.270 | US$37,35 | 32.994 | US$39,20 |
| Salsa de tomate | 45.195 | US$48,94 | 42.905 | US$52,86 |
| Bebida en polvo de naranja | 27.371 | US$51,54 | 28.117 | US$54,63 |
| **Total** | **103.836** | **US$46,13** | **104.016** | **US$49,01** |

La venta de los tres productos pasó de **US$4.790.253,10 a US$5.097.422,70**: una variación de **+US$307.169,60** (+6,4 %). Las cajas casi no cambiaron (+0,2 %). Aplicando los tres pasos:

- **Efecto volumen: +US$8.303,92.** Se vendieron 180 cajas más en total, a US$46,13 de precio medio de 2025.
- **Efecto mezcla: −US$17.529,22.** La salsa de tomate perdió 5,1 % de sus cajas y bajó de 43,5 % a 41,2 % del total, mientras las galletas de avena subieron de 30,1 % a 31,7 %: se vendió más de lo barato (galletas a US$37,35, muy por debajo del precio medio) y menos de lo que estaba por encima de él (la salsa, a US$48,94). Con los precios de 2025 pero la mezcla de 2026, el precio medio habría sido de US$45,96 y no de US$46,13: 17 centavos menos por caja, en 104.016 cajas.
- **Efecto precio: +US$316.394,90.** Todos los precios subieron (avena 4,9 %, bebida 6,0 %, salsa 8,0 %, que coincide con la subida de lista de enero de 2026), y se aplicaron a las cajas de 2026.

Suman **US$307.169,60**, la variación completa. Una nota para quien revise con calculadora: el archivo trae los precios redondeados a dos decimales, y si se usan esos precios redondeados los efectos suman US$294,32 menos que el total. Para que cuadre al centavo, el precio de cada producto se calcula como la venta entre las cajas, sin redondear, que es lo que hace la práctica.

Dos cosas importantes que el método no oculta.

**La descomposición no es única.** Otros analistas definen el efecto precio con las cajas del año pasado o reparten de otra forma el término cruzado entre precio y volumen. Los números cambian algo, aunque la historia es la misma. Lo que no puede faltar: que los efectos sumen el total y que la convención quede escrita al pie del puente.

**«Precio» aquí es el precio realizado**, venta entre cajas. Incluye la subida de la lista y también cualquier cambio en descuentos por canal. Para separar esos dos hay que bajar más en los datos.

Con qué se hace, en herramientas públicas:

| Herramienta | Cómo se calcula |
|---|---|
| Hoja de cálculo (Excel, LibreOffice Calc, Google Sheets) | Una fila por producto y fórmulas con `SUMA` y `SUMAPRODUCTO` (la práctica da las tres); un gráfico de cascada |
| SQL (*Structured Query Language*, lenguaje de consulta estructurado) | Un `GROUP BY` por producto y año con cajas y venta, y los efectos como operaciones sobre esas columnas |
| Python con pandas | Las mismas operaciones sobre columnas, como en la práctica |
| Herramientas de inteligencia de negocios (*Business Intelligence*, BI) como Power BI o Metabase | Un gráfico de cascada sobre una tabla de efectos |
| Un asistente de inteligencia artificial (*artificial intelligence*, IA) | Puede proponer el cálculo, pero hay que comprobar que los efectos sumen la variación y pedirle que escriba su convención |

> **Laboratorio interactivo: Puente PVM**
>
> Cambia las cajas y el precio de 2026 de los tres productos de Alimentos Ejemplo y mira cómo se reparte la variación de ingresos entre volumen, mezcla y precio. Comienzas con los datos reales. La figura es el puente; abajo, la tabla muestra los aportes de cada producto y que los tres efectos siempre suman la variación.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-lab-1

## El puente (*waterfall*): del ingreso del año pasado al de este año, con una barra por cada efecto

El **puente** (*waterfall chart*, también «cascada») es el gráfico que muestra esa explicación de un vistazo. Empieza con una barra con el ingreso del año pasado, sigue con una barra flotante por cada efecto (hacia arriba si suma, hacia abajo si resta, con cada una colgada del final de la anterior) y termina con la barra del ingreso de este año. El ojo sigue la cascada y entiende «de dónde a dónde, y por qué».

*Diagrama: **El puente de ventas de enero a noviembre, de 2025 a 2026.** Cinco barras: la venta de 2025 (US$4.790.253), el efecto volumen (+8.304), el efecto mezcla (−17.529), el efecto precio (+316.395) y la venta de 2026 (US$5.097.423). Cada efecto cuelga del final del anterior; verde si suma, rojo si resta. El eje vertical empieza en US$4,70 millones, no en cero, y así se indica en la figura: es la única manera de que se vean los efectos pequeños, pero hace que las barras de 2025 y 2026 parezcan más distintas de lo que son (la diferencia es de 6,4 %).* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-diagrama-2))

Una advertencia de honestidad: las barras de 2025 y 2026 miden millones y los efectos, miles. Un puente con el eje en cero no dejaría ver el volumen ni la mezcla. Por eso casi todos los puentes cortan el eje, y por eso hay que **decirlo** en el pie del gráfico. Otra forma es dibujar solo los efectos, de cero a la variación total. El [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) vuelve sobre los ejes cortados.

Los puentes se dibujan hoy con los gráficos de cascada de las herramientas de uso común: [Excel](https://support.microsoft.com/en-us/office/create-a-waterfall-chart-8de1ece4-ff21-4d37-acd7-546f5527f185), [Power BI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-waterfall-charts) y [Metabase](https://www.metabase.com/docs/latest/questions/visualizations/waterfall-chart) lo traen incorporado, a diciembre de 2026.

### Práctica (en el navegador): Calcula los tres efectos del puente

Esta práctica tiene código; si no programas, lee este párrafo, usa la alternativa de la hoja de cálculo de abajo o salta al laboratorio. Abre la consola de Python de Pyodide (`https://pyodide.org/en/stable/console.html`, gratuita y sin registro, explicada en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)) y pega el bloque. Descarga las cajas y las ventas de tres productos y calcula el efecto volumen, el de mezcla y el de precio.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
pv = pd.read_csv(open_url(URL + "puente-pvm.csv"))
q0, q1 = pv.cajas_2025, pv.cajas_2026
p0, p1 = pv.venta_2025 / q0, pv.venta_2026 / q1
Q0, Q1 = q0.sum(), q1.sum()
volumen = (Q1 - Q0) * (pv.venta_2025.sum() / Q0)
mezcla = ((q1 / Q1 - q0 / Q0) * Q1 * p0).sum()
precio = ((p1 - p0) * q1).sum()
print(round(volumen, 2), round(mezcla, 2), round(precio, 2))
print(round(volumen + mezcla + precio, 2), round(pv.venta_2026.sum() - pv.venta_2025.sum(), 2))
```

1. Pega el bloque y espera el resultado. La primera línea impresa son los tres efectos; la segunda, su suma y la variación.
2. Cambia `p0, p1 = pv.venta_2025 / q0, pv.venta_2026 / q1` por `p0, p1 = pv.precio_2025, pv.precio_2026` y vuelve a correr desde esa línea. Verás que la suma ya no cuadra con la variación.
3. **Con una hoja de cálculo:** descarga [`puente-pvm.xlsx`](https://aaramirez.github.io/analitica-de-negocio/datos/puente-pvm.xlsx), reemplaza los precios redondeados de las columnas C y F por la venta entre las cajas, sin redondear (`=D2/B2` y `=G2/E2`, y cópialas hasta la fila 4). En Excel en inglés (en español, separa con punto y coma), con las filas 2 a 4: volumen `=(SUM(E2:E4)-SUM(B2:B4))*SUM(D2:D4)/SUM(B2:B4)`; mezcla `=SUMPRODUCT(E2:E4/SUM(E2:E4)-B2:B4/SUM(B2:B4),C2:C4)*SUM(E2:E4)`; precio `=SUMPRODUCT(F2:F4-C2:C4,E2:E4)`. Las columnas son B cajas 2025, C precio 2025, D venta 2025, E cajas 2026, F precio 2026 y G venta 2026.

**Qué observar:** que los tres efectos dan 8.303,92, −17.529,22 y 316.394,90, y que suman exactamente la variación de 307.169,60. Observa también que con los precios redondeados del archivo la suma se desvía unos 294 dólares: no es un error de la fórmula, es el redondeo.

## Varianza contra el presupuesto (*budget variance*): real menos presupuesto, favorable o desfavorable

El PVM compara con el año pasado. La **varianza contra el presupuesto** (*budget variance*) compara con **lo que la empresa dijo que iba a pasar**. Es la cuenta más simple de las finanzas: **real menos presupuesto**. Se expresa en dinero y en porcentaje del presupuesto.

En Alimentos Ejemplo, de enero a noviembre de 2026, el presupuesto era de **US$9.857.800** y la venta real, de **US$9.618.462,39**. La varianza es de **−US$239.337,61**, un **−2,4 %**. En el ejemplo del curso, el presupuesto se armó con la venta del mismo mes y la misma región de 2025 más un 8 %, redondeada a cientos. Es un presupuesto de crecimiento: dice «cada región debía crecer 8 %».

Una varianza se califica como **favorable** o **desfavorable**, y el signo engaña:

- En una partida de **ingreso**, real **mayor** que el presupuesto es favorable (se vendió más de lo previsto).
- En una partida de **costo**, real **mayor** que el presupuesto es desfavorable (se gastó más de lo previsto).

Por eso conviene escribir la palabra junto al número, y no dejar que el lector adivine si «+50.000» es buena o mala noticia. Los semáforos, con texto y no solo con color.

> **Laboratorio interactivo: Varianza contra presupuesto**
>
> El presupuesto y el real de enero a noviembre de 2026, por región. Mira la varianza de cada región y haz clic en una barra para bajar a sus meses; sube de nuevo con el botón. Cambia la partida de ingreso a costo para ver cómo cambia la palabra favorable o desfavorable sin que cambien las cifras.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-lab-2

## Descomponer la varianza: de la cifra total a producto, región y cliente

Una varianza total, por sí sola, dice poco. La técnica es **bajar** un nivel cada vez: del total a la región, de la región al mes o al cliente, hasta llegar a algo sobre lo que se puede actuar. Cada paso se llama a veces *drill-down* (perforar). La regla de cada nivel: **las partes deben sumar el nivel de arriba**.

1. **El total:** −US$239.337,61 (−2,4 %).
2. **Por región:** Centro +US$96.605,91 (+2,8 %), Norte −US$138.029,53 (−3,7 %) y Sur −US$197.913,99 (−7,4 %). Suman −239.337,61. El Sur es la región con la varianza más grande, en dinero y en porcentaje; el Centro compensa en parte lo que restan el Norte y el Sur.
3. **El Sur, por mes:** el peor mes es octubre, −US$78.112 (real 208.488 contra presupuesto 286.600). Pero 8 de los 11 meses del Sur son negativos: el problema no es de un solo mes.
4. **El Sur, contra el año pasado.** Aquí aparece una complicación: el presupuesto de ejemplo no existe por cliente ni por canal, así que para bajar más se compara contra 2025. De enero a noviembre, el Sur vendió US$2.465.186,01 en 2026 contra US$2.465.795,35 en 2025: **prácticamente lo mismo (−0,02 %)**. El presupuesto pedía un +8 %, o US$197.305 más; esa es casi toda la varianza del Sur (−197.304,65 por no crecer lo presupuestado y −609,34 por quedar igual que 2025).

*Diagrama: **La varianza por región.** Cuatro barras horizontales desde un eje central en cero: Centro +US$96.606 (+2,8 %, favorable, a la derecha); Norte −US$138.030 (−3,7 %, desfavorable, a la izquierda); Sur −US$197.914 (−7,4 %, desfavorable); y el total −US$239.338 (−2,4 %, desfavorable). La longitud de cada barra es proporcional al dinero, no al porcentaje: el Sur es la barra más larga.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-diagrama-4))

Esa es una diferencia importante con la historia que se sigue en el curso. La queja de **Marcela Bustos**, «las ventas del sur bajaron», viene de comparar septiembre a noviembre de 2026 con el mismo trimestre de 2025, donde el Sur cayó 8,8 % y las cuatro cadenas grandes del sur compraron un 77,6 % menos en ese trimestre. La varianza contra el presupuesto cuenta otra cosa: el Sur no cayó en el año, simplemente no creció lo que se había prometido. Son **dos preguntas distintas con dos líneas de base distintas**, y confundirlas es el error más común. Las cuatro cadenas, de enero a noviembre, vendieron US$84.227 menos que en 2025 (de 491.156 a 406.929); el resto del Sur vendió US$83.618 más (de 1.974.639 a 2.058.257), y casi se compensan. La lección: la base de comparación cambia la historia, y por eso el puente y la varianza llevan siempre escrita su base.

Una cosa más: **el presupuesto no baja a producto; para eso se compara contra el año anterior.** Con esa base, de enero a noviembre de 2026 contra 2025, el Sur tuvo 274 clientes con compras: 157 compraron menos y 117 más. Las cuatro cadenas grandes concentran la caída: pasaron de US$491.156 a US$406.929 y pidieron 260 veces en lugar de 346. Por producto, esas cuatro cadenas bajaron en siete de los ocho: la salsa de tomate cayó US$29.892 (de 124.196 a 94.303), las arvejas en conserva US$17.779, la pasta larga US$16.495 y las galletas de avena US$15.407; solo la bebida en polvo de naranja subió (+US$6.547). Son pistas de dónde mirar, no causas.

*Diagrama: **De la cifra total a lo que se puede actuar.** Un árbol de arriba abajo: la varianza total (−239.338) se abre en tres regiones; el Sur (−197.914) se abre por mes (octubre, el peor, con −78.112) y se compara contra 2025: se explica casi todo por el crecimiento de 8 % que no ocurrió (−197.305) y −609 por quedar igual que el año pasado; y esos −609 salen de las cuatro cadenas grandes (−84.227) y del resto de los clientes (+83.618). Cada nivel suma el de arriba.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html#11-diagrama-5))

Con qué se hace: una tabla dinámica (*pivot table*) con presupuesto y real por mes y región (capítulo 5) y una columna de varianza; en SQL, un `GROUP BY` sobre las dos tablas unidas; en los tableros de BI, un puente de varianza que se abre con un clic. Un asistente de IA puede armar la tabla, pero hay que comprobar que las partes sumen el total.

### Práctica (en el navegador): La varianza por región en la consola de Pyodide

Esta práctica tiene código; si no programas, lee este párrafo y salta al laboratorio. En la consola de Pyodide, pega el bloque. Calcula la varianza por región y los meses peores del Sur.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
pr = pd.read_csv(open_url(URL + "presupuesto-2026.csv"))
t = pr.groupby("region")[["presupuesto", "real"]].sum()
t["varianza"] = t.real - t.presupuesto
t["pct"] = (t.varianza / t.presupuesto * 100).round(1)
print(t.round(2))
print(round(t.varianza.sum(), 2))
sur = pr[pr.region == "Sur"].assign(varianza=lambda x: x.real - x.presupuesto)
print(sur.sort_values("varianza").head(3).round(0))
```

1. Pega el bloque y compara la tabla con el laboratorio de varianza.
2. Cambia `"Sur"` por `"Norte"` y mira en qué meses está su caída.

**Qué observar:** que la suma de las tres varianzas de región da −239.337,61, igual que el total, y que el peor mes del Sur es octubre de 2026. Piensa qué información agregarías para explicar por qué el Sur no creció lo presupuestado, y de dónde la sacarías.

## Lo que el análisis no dice: tras la causa en las cifras viene la causa en el negocio

Un puente dice **qué** cambió y **cuánto**, no **por qué**. Que el efecto mezcla sea −US$17.529 no dice por qué la salsa de tomate perdió 5,1 % de sus cajas. Puede ser el precio (subió 8 %), un competidor, un problema de surtido, una cadena que dejó de comprar. Son **hipótesis** y se comprueban: hablando con ventas, mirando los clientes que más cayeron o con una prueba, que es el tema del [capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html). Quien presenta el puente debe decir dónde termina lo que sabe y dónde empieza lo que supone.

La otra advertencia es sobre el dinero. Un efecto de US$316.395 en el ingreso **no** son US$316.395 más de ganancia. El efecto precio es casi todo margen (el costo de la caja no cambia porque se cobre más), pero un efecto volumen es margen solo por la parte que sobra después de pagar el costo de las cajas adicionales. Para pasar de una cifra de ventas a la utilidad antes de intereses, impuestos, depreciación y amortización (*Earnings Before Interest, Taxes, Depreciation and Amortization*, **EBITDA**), el curso «Árboles de valor: del indicador al EBITDA» ([enlace al curso](https://aaramirez.github.io/arboles-de-valor/)) enseña a trazar el camino de una cifra hasta la utilidad. El mismo método de PVM se puede repetir sobre el margen, agregando el efecto del costo.

> **En la práctica.** Imagina que, en el cierre del año, las ventas de una empresa de consumo masivo suben una cifra pequeña y todo el mundo lo celebra. Al hacer el puente podría salir que el efecto precio es positivo y grande, el volumen casi cero y la mezcla negativa. La conclusión ya no sería «crecimos», sino «subimos precios, vendimos lo mismo y la gente se movió a lo más barato». Es justo la forma del puente de tres productos de este capítulo, y cambiaría la conversación sobre el año siguiente: ya no se discutiría cómo crecer más, sino cuánto más se aguanta de precio. La lección: el total suele contar la mitad de la historia y el puente cuenta el resto.

## Presentar el puente a quien decide: un orden, una sola moneda y una frase por barra

Un puente bien hecho se entiende en cinco segundos. Cuatro reglas:

1. **Un orden fijo**: primero el volumen, luego la mezcla, luego el precio, siempre el mismo; así quien lo ve cada mes sabe dónde mirar.
2. **Una sola moneda y una sola unidad**: todas las barras en dólares; el porcentaje, aparte y en el título. No mezclar cajas y dólares en el mismo gráfico.
3. **Una frase por barra**: «el precio aportó US$316 mil porque la lista subió entre 5 % y 8 % en enero», «la mezcla restó US$18 mil porque se vendió más de la galleta barata y menos de la salsa». Si una barra no se puede explicar en una frase, falta análisis.
4. **Dilo en el título y escribe la base**: «Las ventas de tres productos subieron US$307 mil (+6,4 %) por el precio; el volumen no ayudó». Y al pie: «enero a noviembre de 2026 contra el mismo periodo de 2025; los efectos suman la variación».

Y el cierre es el mismo del resto del curso: una recomendación con acción, responsable y plazo. Tomás le lleva a Valeria el puente con una propuesta: revisar el precio de la salsa de tomate, el producto de mayor peso y el único que perdió cajas.

### Pruébate

- **Las ventas suben 6,4 % y las cajas, 0,2 %. ¿Qué efecto explica casi todo el aumento?**
  Respuesta: El efecto precio: con casi las mismas cajas, lo que subió es el precio medio por caja.
- **¿Qué prueba se hace para saber si un puente está bien calculado?**
  Respuesta: Que los tres efectos (volumen, mezcla y precio) sumen exactamente la variación total entre los dos periodos.
- **¿Qué significa un efecto mezcla negativo?**
  Respuesta: Que, dentro de lo vendido, se movió peso hacia los productos de precio más bajo (o se perdió de los de precio alto), y por eso el precio medio bajó aunque ningún precio cambiara.
- **En una partida de costo, el real está US$50.000 por encima del presupuesto. ¿La varianza es favorable?**
  Respuesta: No, es desfavorable: gastar más de lo previsto es malo. En un ingreso, el mismo signo sería favorable.
- **¿Por qué el Sur tiene −7,4 % contra el presupuesto aunque casi no cayó contra 2025?**
  Respuesta: Porque el presupuesto pedía un crecimiento de 8 % y el Sur quedó igual que el año anterior (−0,02 %): la varianza mide contra lo prometido, no contra lo vivido.
- **Un puente tiene el eje vertical cortado en US$4,70 millones. ¿Qué debe hacer quien lo presenta?**
  Respuesta: Decirlo en el pie de la figura, y recordar que la diferencia real entre los dos extremos es de 6,4 %.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **elasticidad precio de la demanda** y cómo ayudaría a explicar por qué la salsa de tomate perdió cajas tras subir 8 %?
   Pista: busca «elasticidad precio de la demanda ejemplos».
2. ¿Qué es un **presupuesto base cero** (*zero-based budgeting*) y en qué cambia lo que significa una varianza?
   Pista: busca «zero-based budgeting vs presupuesto incremental».
3. ¿Qué es un **pronóstico continuo** (*rolling forecast*) y por qué algunas empresas lo usan junto al presupuesto anual?
   Pista: busca «rolling forecast vs budget».
4. ¿Qué diferencia hay entre el **efecto de tasa** y el **efecto de mezcla** en la descomposición de un promedio (la paradoja de Simpson aparece ahí)?
   Pista: busca «rate and mix effects decomposition Simpson».

### Para saber más

- [Wikipedia: varianza en contabilidad de gestión (inglés)](https://en.wikipedia.org/wiki/Variance_%28accounting%29) · lectura
- [Wikipedia: gráfico de cascada (inglés)](https://en.wikipedia.org/wiki/Waterfall_chart) · lectura
- [Microsoft: crear un gráfico de cascada en Excel (inglés)](https://support.microsoft.com/en-us/office/create-a-waterfall-chart-8de1ece4-ff21-4d37-acd7-546f5527f185) · referencia
- [Power BI: gráficos de cascada](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-waterfall-charts) · referencia
- [«Árboles de valor: del indicador al EBITDA»](https://aaramirez.github.io/arboles-de-valor/) · curso hermano

La idea clave: **Una variación se entiende cuando se divide en efectos que suman el total: sin la descomposición, cualquier explicación suena razonable.**

---

# Experimentos: pruebas A/B y diferencias en diferencias

*Andrea Salas quiere saber si un correo nuevo para la tienda en línea de Alimentos Ejemplo vende más que el de siempre, y Camila Rojas le pide a Tomás Quintero que le diga cómo averiguarlo sin engañarse. Este capítulo enseña la prueba A/B, cómo se dimensiona, cómo se lee su resultado y qué trampas la dañan, y qué hacer cuando no se puede asignar al azar: diferencias en diferencias con dos tiendas de fábrica. Harás tres laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), rediseñó el correo que invita a comprar en la tienda en línea. El nuevo tiene otro asunto y un botón más grande. Cree que vende más, pero **Camila Rojas**, gerente de control de gestión, quiere evidencia. «Si lo mandas a toda la lista y las compras suben, ¿cómo sabes que fue el correo y no la quincena?». Le pide a **Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI), que arme la prueba. En el [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) viste que dos cosas que se mueven juntas no tienen por qué causarse y que la salida cara pero limpia es un experimento. Este es ese capítulo. Usa sin volver a explicar lo que ya enseñó el [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html): muestra, intervalo de confianza y valor p. Si algo de eso te suena nuevo, vuelve allá primero.

## Las dos recetas: probar una a un grupo y otra a otro es la forma más limpia de saber cuál es mejor

Un restaurante quiere saber si su salsa nueva gusta más que la de siempre. Si sirve la nueva solo en diciembre y compara con noviembre, no sabrá si cambió el gusto o los clientes de diciembre, que son más y más alegres. Si, en cambio, esta misma noche sirve la salsa de siempre a la mitad de las mesas y la nueva a la otra mitad, elegidas con una moneda, los dos grupos viven el mismo día, el mismo clima y el mismo servicio. Lo único que cambia es la salsa.

> **Imagínalo así.** Dos recetas, dos mesas, una noche. Para comparar dos recetas, se sirven al mismo tiempo en mesas elegidas al azar. Como la moneda no sabe quién es quién, no hay motivo para que los clientes de una mesa sean distintos de los de la otra: la única diferencia sistemática es la receta.

Eso es un **experimento** (*experiment*): quien analiza decide quién recibe cada cosa. Es la herramienta más fuerte que hay para pasar de «se mueven juntas» a «una causa la otra», porque la asignación al azar rompe cualquier confusor (el [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) explicó qué es): ningún factor oculto puede estar más de un lado que del otro, salvo por azar, y el azar es justamente lo que miden el intervalo y el valor p.

## Prueba A/B (*A/B test*): control, variante, asignación al azar y una sola métrica principal

Una **prueba A/B** (*A/B test*) es un experimento con dos versiones de algo, la A y la B. Sus piezas:

- **Control** (*control*, el grupo A): recibe lo de siempre.
- **Variante** (*variant*, el grupo B): recibe el cambio.
- **Asignación al azar** (*random assignment*): cada persona cae en un grupo por sorteo, no por criterio. Se hace antes de que cualquiera vea el cambio.
- **Una sola métrica principal** (*primary metric*), elegida de antemano. Para el correo de Andrea es la **conversión**: de cada 100 personas que reciben el correo, cuántas terminan comprando en la tienda en línea. La conversión del correo de siempre es de **4 %**.
- **Una decisión anotada antes de empezar**: «si el correo B gana, se envía a toda la lista; si no, se queda el A».

*Diagrama: **Flujo de una prueba A/B.** Quienes reciben el correo pasan por una asignación al azar (una moneda por persona). Un grupo es A, el control, con el correo de siempre; el otro es B, la variante, con el cambio. Ambos se miden con una sola métrica, la conversión. Abajo: se compara con intervalo y valor p, la decisión se anota antes y no se mira el resultado hasta llegar a la muestra planeada.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-diagrama-1))

La clave está en **cuándo** se sortea. Si Andrea manda el correo nuevo a las personas que abrieron más correos y el viejo al resto, los grupos ya difieren de antemano y no hay experimento, hay otra comparación con confusor. Con las herramientas del mercado, como ejemplos: las plataformas de correo (por ejemplo, Mailchimp) y de experimentación (por ejemplo, Optimizely) hacen el sorteo y los cálculos por ti; en una hoja de cálculo se sortea con una columna de `ALEATORIO` y se cuentan los resultados por grupo; en SQL (*Structured Query Language*, lenguaje de consulta), un `GROUP BY` por variante; en Python con pandas, un `groupby` y, para el contraste, la biblioteca `statsmodels`. Un asistente de inteligencia artificial (*artificial intelligence*, IA) puede proponer el diseño y los cálculos, pero la asignación al azar y la métrica deben quedar definidas **antes** y por ti.

## Cuánta gente y cuánto tiempo: tamaño de muestra, diferencia mínima que importa y no mirar los resultados antes de tiempo

Se definen tres cosas antes de lanzar, igual que en el [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html):

1. **La conversión base**: 4 % (4,0 %).
2. **La diferencia mínima que importa**: Andrea quiere detectar una mejora de **10 % relativo**, o sea de 4,0 % a 4,4 %. Una mejora menor no cambiaría su decisión.
3. **El riesgo que acepta**: 5 % de falso positivo y 80 % de potencia, las dos convenciones que explica el [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html).

Con esos datos, la **calculadora de pruebas A/B de Evan Miller** (una herramienta pública, gratuita y sin registro) da **38.210 personas por grupo**, unas 76.400 en total. Si al repetirlo ves un número un poco distinto, vale el que muestre la calculadora.

*Diagrama: **La muestra se dispara con la mejora pequeña.** Barras con las personas por grupo que pide una conversión base de 4 % (80 % de potencia, 5 % de riesgo): para una mejora de 20 % relativo, 9.683; para 10 %, 38.210; para 5 %, 151.776. Mejora a la mitad, cuatro veces más gente.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-diagrama-2))

Mira las barras: si Andrea se conforma con detectar una mejora de 20 %, bastan unas 9.700 personas por grupo; si quiere detectar una de 5 %, hacen falta unas 151.800. **La muestra crece con el cuadrado de lo difícil que es ver la diferencia**. Por eso la «diferencia mínima que importa» es una decisión de negocio y no de estadística: depende de cuánto vale cada punto de conversión.

Y el **tiempo**: lo manda el ritmo al que llega la gente. Si cada día el correo sale a 1.000 personas por grupo, 38.210 son unos 38 días: unas 6 semanas si se redondea a semanas completas. El fondo de cómo se planea un experimento está en el curso hermano [«Diseño de experimentos»](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html). Hay tres reglas de sentido común:

- **Semanas completas.** Se compra distinto el lunes que el sábado; si la prueba termina en miércoles, sobran miércoles.
- **Un ciclo de compra completo.** Si la gente tarda dos semanas en decidir, medir a los tres días mide poco.
- **No mirar antes de tiempo para decidir.** Está en una de las trampas, más adelante.

### Práctica (en el navegador): Calcula la muestra de la prueba del correo

No necesitas registrarte. Abre la [calculadora de tamaño de muestra de Evan Miller](https://www.evanmiller.org/ab-testing/sample-size.html).

1. En «Baseline conversion rate» (conversión base) escribe `4`.
2. En «Minimum Detectable Effect» escribe `10` y elige **Relative** (relativo). Deja la potencia en 80 % y la significancia en 5 %.
3. Anota el número de «Sample size» por grupo.
4. Cambia el efecto mínimo a `5` (relativo) y anota el nuevo número. Luego prueba con `20`.

**Qué observar:** con 10 % relativo debe dar 38.210 por grupo (si ves un número un poco distinto, vale el de la calculadora). Con 5 % debe dar unas cuatro veces más, cerca de 151.800, y con 20 %, unas cuatro veces menos, cerca de 9.700. Es la regla que viste en el capítulo 8: dividir entre dos lo que buscas detectar cuadruplica los datos.

## Leer el resultado: diferencia, intervalo y valor p, y por qué ganar por poco no es ganar

La prueba corrió con 38.210 personas por grupo. Resultados (datos inventados): el correo A convirtió **1.528** de 38.210, el **4,00 %**; el B, **1.681** de 38.210, el **4,40 %**. Se lee en cuatro pasos:

1. **La diferencia:** 4,40 − 4,00 = **0,40 puntos** de conversión (una mejora relativa de 10 %).
2. **El intervalo del 95 %** de esa diferencia (el [capítulo 8](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) explica qué es): de **0,12 a 0,68 puntos**. Todo el rango está sobre cero.
3. **El valor p** (también del capítulo 8): unos **0,006**, muy por debajo de 0,05.
4. **La importancia:** 0,12 puntos serían poco más de 1 compra más por cada mil correos; 0,68, casi 7. ¿Vale la pena? Esa pregunta se contesta con lo que cuesta producir y mantener el correo nuevo.

*Diagrama: **Tres intervalos contra el cero.** Una línea vertical en cero (sin diferencia) y tres intervalos del 95 %: la prueba chica, de −0,2 a 0,9 puntos, cruza el cero y no permite decir nada; la prueba grande, de 0,12 a 0,68, queda a la derecha del cero y la diferencia es distinguible de cero; la que gana por poco, de 0,02 a 0,10, queda a la derecha pero es diminuta.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-diagrama-3))

La regla de lectura: **si el intervalo cruza el cero, no se puede decir que haya diferencia** (la prueba «no es concluyente»); si no lo cruza, la diferencia es **distinguible de cero**, y falta preguntar si **importa**. Fíjate en el tercer caso del dibujo: un intervalo que apenas se despega del cero puede tener un valor p menor que 0,05 y una diferencia tan chica que cambiar de correo no valdría el trabajo. Ganar por poco, aunque sea estadísticamente, no es ganar.

> **Laboratorio interactivo: Prueba A/B**
>
> Cambia el tamaño de cada grupo y la mejora real del correo nuevo. «Resultado esperado» muestra lo que saldría sin azar; «Correr una prueba al azar» da una prueba simulada. Mira cuándo el intervalo deja de cruzar el cero y cómo, con pocas personas, la misma mejora real da resultados muy distintos cada vez.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-lab-1

Cuando la prueba no es concluyente, hay tres salidas honestas: **seguir con el correo de siempre** (no hay evidencia de que el nuevo sea mejor); **repetir con una muestra nueva**, fijada de antemano, si la diferencia posible aún valdría la pena (ampliar la misma prueba tras ver el resultado es mirar antes de tiempo); o **aceptar que la diferencia, si existe, es menor que la que podíamos ver** y que el cambio no era tan importante. Lo que no se hace es «tomar el 4,4 % de todos modos porque se veía bien».

## Trampas: mirar demasiadas métricas, parar al primer verde y grupos que se contaminan entre sí

**1. Mirar demasiadas métricas.** Si se miden veinte cosas (conversión, ticket, visitas, clics, devoluciones…) y se declara ganador por la que salió «verde», se está jugando a la lotería: con veinte métricas sin diferencia real, la probabilidad de que **alguna** salga con p menor que 0,05 es de cerca de 64 % (1 menos 0,95 elevado a 20). Por eso se elige **una** métrica principal antes y las demás se tratan como pistas. Es el mismo problema de «buscar hasta encontrar» del capítulo 7, y vuelve como *p-hacking* (buscar entre muchos análisis hasta que uno salga con p menor que 0,05 y presentar solo ese) en el [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html).

**2. Parar al primer verde.** El valor p se calcula suponiendo que la cantidad de gente se fijó de antemano. Si se mira cada día y se frena la primera vez que baja de 0,05, el riesgo de equivocarse se infla mucho. Evan Miller lo simuló en un caso extremo, mirando después de cada observación, y, con una conversión de 50 % y 150 observaciones, los falsos positivos subieron a 26,1 % en lugar de 5 % (fuente: [How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)). El laboratorio siguiente lo reproduce con tus ojos.

> **Laboratorio interactivo: Parar muy pronto**
>
> Simula una prueba en la que los dos correos son idénticos: el valor p se calcula cada día con lo acumulado, y los puntos rojos marcan los días «verdes». Después repite 200 pruebas y compara cuántas se verían ganadoras si se frena al primer verde contra las que lo son al esperar los 28 días.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-lab-2

**3. Grupos que se contaminan entre sí.** La prueba supone que lo que le pasa al grupo A no toca al grupo B. No siempre es cierto. Dos hermanos que trabajan en la misma tienda y reciben correos distintos; un cliente que ve el descuento del correo B y se lo cuenta a su compra grupal; un cambio de precio en una tienda de barrio que cambia el comportamiento de la tienda de al lado. Cuando hay contaminación, la diferencia observada se achica o se deforma. La defensa es **asignar por conglomerados** (*cluster*): toda la tienda recibe el mismo correo, se sortea por tienda y no por persona.

Otras trampas que conviene tener en la lista: cambiar el correo a mitad de la prueba, que los dos grupos no sean del mismo tamaño sin motivo (si el sorteo era 50/50 y salen 52/48 hay que preguntarse qué falló) y celebrar una mejora de un día de campaña sin esperar a que se repita.

## Cuando no se puede aleatorizar: diferencias en diferencias (*difference-in-differences*) con una tienda piloto y una tienda de referencia

A veces no se puede sortear. Alimentos Ejemplo tiene **dos tiendas de fábrica**, una en el Norte y otra en el Centro, y quiere probar un exhibidor nuevo. Con dos tiendas no hay a quién sortear: se instala el exhibidor en la del Norte (la **piloto**) y la del Centro queda como **referencia**. Comparar las dos directamente no sirve, porque ya vendían distinto. Comparar solo el Norte antes y después tampoco, porque en esas semanas empezó una temporada alta y todo el mundo vende más.

La técnica se llama **diferencias en diferencias** (*difference-in-differences*) y funciona así: se calcula cuánto **cambió** el piloto, se calcula cuánto cambió la referencia **en el mismo periodo** y se restan los dos cambios. Lo que la referencia cambió es lo que habría cambiado cualquier tienda por la temporada; lo que sobra, se atribuye al exhibidor.

Con los datos de ejemplo, en promedio semanal (8 semanas antes y 8 después):

| Tienda | Antes | Después | Cambio |
|---|---|---|---|
| Norte (piloto, con el exhibidor) | US$4.800 | US$5.700 | +US$900 |
| Centro (referencia) | US$5.200 | US$5.500 | +US$300 |
| **Diferencia entre los cambios** |  |  | **+US$600 por semana** |

El Norte subió US$900, pero US$300 de esa subida los habría tenido igual, como la referencia. La mejora que se le atribuye al exhibidor son los **US$600 por semana**.

*Diagrama: **Diferencias en diferencias.** Dos líneas de ventas semanales, de antes a después: el Norte (piloto) va de 4.800 a 5.700 y el Centro (referencia), de 5.200 a 5.500. Una línea punteada muestra lo que el Norte habría vendido sin el exhibidor, 5.100, y una flecha marca la mejora atribuible al piloto: 600 dólares por semana.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-diagrama-4))

Este método tiene un hermano famoso y público: Card y Krueger (1994, *American Economic Review*) compararon el empleo en restaurantes de comida rápida de Nueva Jersey, donde subió el salario mínimo en 1992, con los de Pensilvania, donde no (fuente: [Wikipedia, «Difference in differences»](https://en.wikipedia.org/wiki/Difference_in_differences)). Es un ejemplo de cómo se compara un lugar que cambió con otro que sirve de referencia.

## Qué supone esa comparación (tendencias paralelas) y cómo se revisa

Toda la cuenta descansa en un supuesto: **sin el exhibidor, las dos tiendas habrían tenido la misma evolución** (las **tendencias paralelas**, *parallel trends*). El Norte vendía 400 menos que el Centro antes del cambio y, sin el exhibidor, habría seguido vendiendo unos 400 menos. Si la tienda de referencia ya venía creciendo más rápido por su cuenta (porque abrió un colegio al lado, por ejemplo), restar su cambio resta de más o de menos y la estimación sale falsa.

Cómo se revisa, en tres pasos:

1. **Mirar el antes.** Se dibujan las ventas semanales de las dos tiendas en las semanas previas: si las líneas van más o menos paralelas, el supuesto es creíble; si ya se separaban o se acercaban, no.
2. **Preguntar qué más cambió** en una tienda y no en la otra durante el periodo (un colegio, una obra, un cambio de gerente).
3. **Probar con una prueba falsa:** aplicar el mismo cálculo a un periodo anterior en que no pasó nada; debería dar casi cero.

Si el supuesto no se sostiene, el resultado es una pista y no una conclusión. Con **dos tiendas** y sin sorteo, además, no hay forma de medir el azar con un valor p como en la prueba A/B: el método da una estimación sin intervalo. Lo prudente es pedir más tiendas de referencia, o repetir el piloto en otra tienda.

> **Laboratorio interactivo: Diferencias en diferencias**
>
> Mueve la semana en que se instala el exhibidor, la tendencia propia de las dos tiendas y la mejora real del piloto, y mira cuánto de la subida del Norte es del exhibidor. Después pulsa «No: la de referencia crece sola» para romper el supuesto de las tendencias paralelas y ver cómo se equivoca la estimación.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html#12-lab-3

> **En la práctica.** Imagina que un operador de supermercados quiere saber si una nueva forma de ordenar la góndola de pastas vende más. No puede sortear: la distribución depende de cada tienda. Elegiría algunas tiendas piloto y otras de referencia, parecidas en tamaño y barrio, y compararía varios meses antes y después. Antes de calcular nada dibujaría las ventas de los dos grupos en los meses previos para comprobar que van paralelas. Y esperaría que la mejora atribuida fuera menor que la que se ve solo en las tiendas piloto, porque en esos meses todas las tiendas venden más por la temporada. Es un ejemplo hipotético, sin cifras.

### Práctica (en el navegador): Mide una diferencia en diferencias con tu hoja de cálculo

Abre la hoja de cálculo que tengas (Excel, LibreOffice Calc o Google Sheets). Escribe una tabla con estas cuatro celdas: Norte antes 4800, Norte después 5700, Centro antes 5200, Centro después 5500.

1. Calcula el cambio del Norte (después menos antes) y el cambio del Centro.
2. Resta los dos cambios: es la estimación de diferencias en diferencias.
3. Cambia el «Centro después» a 6000 y mira cómo cambia la estimación.
4. Pregúntate qué habría pasado si el Centro ya venía creciendo más rápido que el Norte antes del exhibidor.

**Qué observar:** que con los datos del capítulo sale 600, y que con un Centro que sube 800 la mejora atribuida al exhibidor baja a 100. La estimación depende por completo de qué tanto crece la referencia, y por eso el supuesto de las tendencias paralelas es lo primero que se revisa.

### Pruébate

- **¿Qué hace la asignación al azar en una prueba A/B?**
  Respuesta: Reparte entre los grupos, por sorteo, todo lo que no se mide (el tipo de cliente, la quincena, el clima), de modo que la única diferencia sistemática entre ellos es el cambio que se prueba.
- **¿Para qué se elige una sola métrica principal antes de empezar?**
  Respuesta: Para no jugar a la lotería: con muchas métricas, alguna sale «verde» por azar con alta probabilidad, y se la declararía ganadora sin serlo.
- **¿Qué pasa con el tamaño de la muestra si se quiere detectar una mejora la mitad de grande?**
  Respuesta: Se necesita unas cuatro veces más gente: con una conversión base de 4 %, de 38.210 por grupo (mejora de 10 %) a 151.776 (mejora de 5 %).
- **En la prueba del correo, la diferencia fue de 0,40 puntos con un intervalo de 0,12 a 0,68. ¿Qué se concluye?**
  Respuesta: Que el intervalo no cruza el cero y hay una diferencia real a favor del correo B; falta decidir si una mejora de entre 0,12 y 0,68 puntos compensa el costo del cambio.
- **¿Por qué parar la prueba al primer valor p menor que 0,05 es una trampa?**
  Respuesta: Porque el valor p supone una muestra fijada de antemano; mirar cada día y parar al primer verde multiplica la probabilidad de declarar ganador un cambio que no tiene efecto.
- **En diferencias en diferencias con las tiendas de fábrica, ¿por qué se resta el cambio del Centro?**
  Respuesta: Porque lo que el Centro cambió en el mismo periodo (la temporada alta, por ejemplo) habría ocurrido también en el Norte sin el exhibidor; restarlo deja la parte atribuible al piloto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo cambia la muestra necesaria si en vez de una conversión se compara una **media** (por ejemplo, el ticket promedio), que depende de la desviación estándar?
   Pista: busca «sample size continuous metric A/B test standard deviation».
2. ¿Qué son las **pruebas secuenciales** y el **enfoque bayesiano** que permiten mirar antes de tiempo sin inflar el riesgo?
   Pista: busca «sequential testing A/B» y «Bayesian A/B testing».
3. ¿Qué es el **efecto novedad** (*novelty effect*) y cómo se nota en una prueba?
   Pista: busca «novelty effect A/B test».
4. ¿Qué es el **efecto de diseño** (*design effect*) y por qué un experimento por conglomerados necesita más gente que uno por persona?
   Pista: busca «design effect intraclass correlation cluster randomized».
5. ¿Cómo se estima un efecto con **diferencias en diferencias** en una regresión y qué es un «estudio de eventos» (*event study*)?
   Pista: busca «difference in differences event study parallel trends».

### Para saber más

- [Calculadora de tamaño de muestra de Evan Miller (inglés)](https://www.evanmiller.org/ab-testing/sample-size.html) · herramienta
- [Evan Miller: How Not To Run an A/B Test (inglés)](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) · lectura
- [Wikipedia: A/B testing (inglés)](https://en.wikipedia.org/wiki/A/B_testing) · lectura
- [Wikipedia: Difference in differences (inglés)](https://en.wikipedia.org/wiki/Difference_in_differences) · lectura
- [Wikipedia: Multiple comparisons problem (inglés)](https://en.wikipedia.org/wiki/Multiple_comparisons_problem) · lectura
- [«Diseño de experimentos»: el fondo de los experimentos bien planeados](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html) · curso hermano

La idea clave: **Un experimento no demuestra que el cambio es bueno en general: demuestra que, en ese grupo y en ese periodo, hubo una diferencia más grande que el azar.**

---

# Predicción sencilla: regresión, pronóstico y árboles, y cómo leer un modelo sin construirlo

*Camila Rojas necesita saber cuánto venderá Alimentos Ejemplo en diciembre (en total y en bebida en polvo) y, sobre todo, cuánto se puede fiar de la cifra que le den. Tomás Quintero le enseña tres herramientas sencillas (una línea de tendencia, un pronóstico y un árbol de decisión) y, más importante, cómo se evalúa un modelo que hizo otra persona, otra herramienta o una IA. Harás tres laboratorios y una práctica con Python en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html.

**Camila Rojas**, gerenta de control de gestión de **Alimentos Ejemplo**, tiene que fijar el pedido de insumos de diciembre. Le pregunta a **Tomás Quintero**, el analista de inteligencia de negocios (*business intelligence*, BI): «¿Cuánto vamos a vender en diciembre, y cuánto me puedo fiar de tu número?». Son en realidad dos preguntas, la venta total y la bebida en polvo, y se contestan con herramientas distintas. La segunda mitad de la pregunta es la importante. Cualquiera da una cifra; quien sabe de datos dice **qué tan lejos puede estar**.

Este capítulo es el dueño de los modelos sencillos del curso. En el [capítulo 2](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html) viste que la analítica predictiva responde «¿qué es probable que pase?»; aquí aprendes tres maneras de hacerlo y, sobre todo, a juzgar el resultado. No construirás modelos complejos: eso es de «Ciencia de datos» y de «Aprendizaje estadístico» (cursos hermanos, al final del capítulo). Una advertencia: la práctica tiene código; si no programas, lee su primer párrafo y salta al laboratorio.

Todas las cifras salen de **la muestra sintética del curso** (1.000 clientes), no de las ventas de la empresa completa.

## La línea de tendencia: de un conjunto de puntos a una regla para estimar el siguiente

Piensa en la heladería de la esquina. El dueño no usa fórmulas, pero sabe que cuando el termómetro sube, vende más helado. Si apunta en un cuaderno la temperatura de cada día y cuántos helados vendió, los puntos forman una nube que sube hacia la derecha. Si pasa una regla de carpintero por el medio de esa nube, tiene algo muy útil: una **regla para estimar el siguiente día** a partir de la temperatura que anuncian.

> **Imagínalo así.** La regla de carpintero sobre la nube de puntos. La línea no pasa por todos los puntos (ninguna regla recta lo logra) sino lo más cerca posible de todos. Lo que queda entre cada punto y la línea es el **error** (*residual*): lo que la regla no explica.

Con Alimentos Ejemplo es igual. Tomás tiene 24 meses de la muestra con dos datos: la temperatura media del mes y la venta de bebida en polvo. Cada mes es un punto. En verano la gente toma más bebida fría, y los puntos suben hacia la derecha.

*Diagrama: **La recta de la bebida en polvo.** Cada punto gris es un mes de la muestra: temperatura media en el eje horizontal, venta de bebida en el vertical. La línea azul es la recta que pasa lo más cerca posible de los 24 puntos; el triángulo muestra que dos grados más equivalen a unos US$10.580 más. El punto naranja es diciembre de 2025: vendió 187.198 cuando la recta esperaba unos 158.425, un error de más de 28.700.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-1))

¿Cómo se elige «la más cerca posible»? Con una idea sencilla: de todas las rectas imaginables, se escoge la que deja **la menor suma de errores al cuadrado**. Se eleva al cuadrado para que los errores grandes pesen más y para que los de arriba no se cancelen con los de abajo. Es el método de los **mínimos cuadrados** (*least squares*) y lo hace cualquier hoja de cálculo o biblioteca en un instante. Lo que importa no es el cálculo sino leer el resultado, y en el laboratorio verás que mover un solo punto tuerce toda la recta.

> **Laboratorio interactivo: Línea de mejor ajuste**
>
> Los 24 puntos de la bebida en polvo contra la temperatura. Arrastra un punto (o elige un mes y mueve los dos deslizadores) y mira cómo se mueven la recta, el R cuadrado y la predicción para diciembre de 2026. Con el deslizador de temperatura esperada pides la predicción para otro clima; el laboratorio avisa cuando estás extrapolando fuera de lo que vieron los datos. La recta original queda punteada para comparar.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-lab-1

## Regresión en una frase: pendiente, intercepto y R cuadrado

La **regresión** (*regression*) es el nombre del método que acabas de usar. Su trabajo cabe en una frase: **decir cuánto cambia el resultado por cada unidad que cambia un factor**. Con los datos de la muestra, la recta de la bebida es:

> venta de bebida ≈ 16.119 + 5.290 × temperatura

Cada número tiene un nombre y una lectura:

- La **pendiente** (*slope*), 5.290, es lo que sube la venta del mes por cada grado más: unos US$5.290. Es la parte útil de la frase.
- El **intercepto** (*intercept*), 16.119, es donde la recta corta el eje: la venta que daría un mes a 0 °C. Aquí no significa nada: ningún mes de la muestra pasó de 29,2 °C ni bajó de 14,9 °C. El intercepto es un ajuste de la recta, no una predicción.
- El **R cuadrado** (*R-squared*, R²), 0,74, es la parte de las subidas y bajadas de la venta que explica la temperatura: el 74 %. El otro 26 % es de todo lo demás (las fiestas, las promociones, el azar). El R² va de 0 (la recta no explica nada) a 1 (explica todo); y es el cuadrado de la correlación de 0,86 que viste en el [capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html).

La recta se equivoca en promedio unos US$11.000 por mes (error medio absoluto, 10.982) (13.694 si se penalizan más los errores grandes, con la raíz del error cuadrático medio). Con eso Tomás ya puede responder a Camila: «Para un diciembre de 27 grados, la recta dice unos US$159.000 de bebida en polvo, con un error típico de 11 a 14 mil». Y debe agregar lo que la recta no sabe: diciembre de 2025, con 26,9 grados, vendió 187.198, casi 29.000 más de lo esperado. Diciembre vende más por las fiestas y la temperatura no lo explica. **La regresión mide una relación y no una causa**: la recta dice que meses calurosos y ventas altas van juntos, no que el calor *cause* la venta (para eso, el capítulo 7).

Tres precauciones que valen siempre:

1. **No extrapoles.** Fuera del rango de temperaturas que vio, la recta es una suposición: a 40 °C predeciría una venta que nadie ha visto.
2. **Un punto raro puede torcer la recta.** Un solo mes mal registrado cambia la pendiente; mira los valores atípicos del [capítulo 6](https://aaramirez.github.io/analitica-de-negocio/06-promedios-y-distribuciones.html).
3. **Con más de un factor se puede sumar.** La regresión múltiple añade, por ejemplo, el mes o la promoción, cada uno con su propia pendiente. La idea no cambia.

> **En la práctica.** La recta no hay que construirla a mano. En una hoja de cálculo se obtiene con funciones como `TENDENCIA`, `PRONOSTICO.LINEAL` o `ESTIMACION.LINEAL` en Excel, o con el gráfico de dispersión y su «línea de tendencia». En Python, `numpy.polyfit` o `scikit-learn`; en R, `lm`. Los productos de inteligencia de negocios (Power BI, por ejemplo) añaden líneas de tendencia y de pronóstico a sus gráficos de líneas. Las fuentes están al final del capítulo.

## Pronóstico sencillo: el último valor, el promedio móvil, la tendencia y la estacionalidad

Un **pronóstico** (*forecast*) estima valores futuros de una serie en el tiempo (la venta de cada mes). Es distinto de la recta anterior: allí la venta dependía de la temperatura; aquí depende **del calendario**. Hay métodos muy sencillos que conviene conocer porque son los que hay que superar antes de usar uno complicado.

> **Imagínalo así.** El pronóstico del clima de la abuela: «mañana va a ser como hoy». Es un método sin ciencia, y en muchas ciudades acierta más de lo que parece. Cualquier pronóstico del tiempo serio tiene que ganarle a la abuela; si no, no hace falta.

Tomás compara cinco métodos sencillos, todos con la misma regla de juego: usan datos **hasta agosto de 2026** y pronostican septiembre, octubre y noviembre, que ya pasaron y se conocen.

- **Último mes conocido:** septiembre, octubre y noviembre valdrán lo que valió agosto.
- **Promedio móvil** (*moving average*) de tres meses: el promedio de junio, julio y agosto, repetido para los tres meses.
- **Mismo mes del año pasado:** septiembre de 2026 igual a septiembre de 2025, y así los demás.
- **Tendencia:** una recta ajustada a los 21 meses conocidos, en que la venta depende del número de mes. La recta sube unos US$2.519 por mes.
- **Nivel por índice del mes:** el promedio de los últimos doce meses, multiplicado por cuánto suele estar cada mes por encima o por debajo del promedio (la **estacionalidad**, *seasonality*: lo que se repite todos los años; por ejemplo, diciembre vende 16,5 % más que un mes promedio en 2025).

*Diagrama: **El error de cinco pronósticos sencillos.** Barras horizontales con el error medio absoluto al pronosticar septiembre, octubre y noviembre de 2026 con datos hasta agosto: tendencia 44.085 (4,8 %), nivel por índice del mes 49.396 (5,3 %), mismo mes del año pasado 58.591 (6,3 %), último mes conocido 62.711 (6,8 %) y promedio de tres meses 79.805 (8,6 %). La venta real promedió 925.210 al mes; cada porcentaje es el error medio dividido por esa venta media.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-2))

Tres lecciones salen de la figura. Primera: **ningún método baja de un error de 4,8 %**; un pronóstico es una estimación con margen, no una promesa. Segunda: el ganador, la tendencia, es de los más simples. Tercera: los métodos más «naturales» no siempre ganan; el promedio móvil, que suena prudente, fue el peor porque ese trimestre la venta creció y él se quedó atrás. Y una advertencia sobre la estacionalidad: con un solo año de historia no se puede distinguir lo que se repite de lo que fue casualidad (el índice de diciembre de 2025 sale de un único diciembre). Cuando hay más años, la estacionalidad se vuelve confiable, y para eso sirven los métodos de «Series de tiempo».

Para la **venta total** de diciembre de 2026, con estos métodos, las respuestas van de unos US$886.000 (tendencia) a unos US$1.029.000 (nivel por índice, con la estacionalidad de un solo año). Esa **distancia entre métodos** ya le dice a Camila algo importante: la incertidumbre es de más de 100.000 dólares en toda la muestra. Quien da una sola cifra sin su rango esconde ese dato. La bebida en polvo es otra pregunta: su recta con la temperatura (la primera de este capítulo) da unos US$159.000 para diciembre.

### Práctica (en el navegador): Ajusta la recta con Python y mide el error en los meses que no vio

**Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.** Con una consola de Python en el navegador, sin instalar nada, ajustas la recta del tiempo a los primeros 21 meses de la venta de la muestra y ves cuánto se equivoca en los tres últimos. Es el pronóstico de tendencia de la figura 2. La consola no dibuja gráficos, así que se muestra una tabla. Si nunca la has usado, el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html) explica paso a paso cómo abrirla y pegar el código.

1. Abre [pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html) y espera el mensaje de bienvenida.
2. Pega estas líneas (en la consola se pega bloque a bloque si no acepta todo junto) para cargar los datos:

```
import numpy as np
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-mensuales.csv"))
```

3. Ajusta la recta a los primeros 21 meses (de diciembre de 2024 a agosto de 2026; el mes 0 es diciembre de 2024):

```
mes = np.arange(len(df))
pendiente, intercepto = np.polyfit(mes[:21], df.venta[:21], 1)
print(round(intercepto), round(pendiente))
```

4. Compara la recta con los tres meses que no usó:

```
pron = intercepto + pendiente * mes[21:]
tabla = pd.DataFrame({"mes": df.mes[21:], "real": df.venta[21:], "recta": pron.round()})
tabla["error"] = (tabla.real - tabla.recta).round()
print(tabla)
print("error medio:", round(tabla.error.abs().mean()))
```

5. Ajusta ahora la recta de la bebida contra la temperatura, con los 24 meses, y pide la predicción para 27 grados:

```
b, a = np.polyfit(df.temperatura, df.venta_bebida, 1)
r = np.corrcoef(df.temperatura, df.venta_bebida)[0, 1]
print(round(a), round(b), round(r ** 2, 2))
print(round(a + b * 27))
```

**Qué observar:** (1) La recta del tiempo sale con intercepto 825.704 y pendiente 2.519: la venta mensual sube unos 2.500 por mes. (2) En septiembre, octubre y noviembre de 2026 los errores son 57.730, 13.331 y 61.194, con un error medio de 44.085. Es decir, la recta se equivoca en cifras de 50.000 en los meses que no vio, porque la venta de ese trimestre subió más que la tendencia. (3) La segunda recta da 16.119 + 5.290 × temperatura, con R² = 0,74, y 158.954 para 27 grados: son las cifras de los laboratorios.

### Práctica (en el navegador): Repite la recta en una hoja de cálculo

Sin código: en Excel, LibreOffice Calc o Google Sheets puedes verificar la misma recta. Descarga [ventas-mensuales.csv](https://aaramirez.github.io/analitica-de-negocio/datos/ventas-mensuales.csv) y ábrelo en la hoja.

1. Crea un gráfico de dispersión con la columna `temperatura` en el eje horizontal y `venta_bebida` en el vertical.
2. Agrega a los puntos la línea de tendencia lineal y marca «mostrar ecuación» y «mostrar R cuadrado».
3. En una celda, calcula la predicción para 27 grados con la ecuación que muestra el gráfico (por ejemplo, `=16119+5290*27`).
4. Si tu hoja tiene la función `PRONOSTICO.LINEAL` (en inglés, `FORECAST.LINEAR`), úsala con 27 como valor y compara.

**Qué observar:** que la ecuación y el R² coincidan con los de este capítulo (16.119 + 5.290 × temperatura, R² = 0,74), y que la predicción para 27 grados sea cercana a 158.954. Si no coincide, revisa que no hayas incluido la fila de encabezados en el rango.

## Árbol de decisión: una serie de preguntas de sí o no que termina en una predicción

Hay predicciones que no son una cifra sino una clase: ¿este cliente pagará tarde? ¿abandonará? ¿aprobará el crédito? Para eso sirve el **árbol de decisión** (*decision tree*): una serie de preguntas de sí o no que reparte a las personas en grupos cada vez más parecidos entre sí, hasta que cada grupo termina con una predicción.

> **Imagínalo así.** El juego de las veinte preguntas. Quien adivina no pregunta al azar: pregunta primero lo que más reduce las dudas («¿es un animal?») y deja los detalles para después. Un árbol hace lo mismo, y en lugar de la intuición usa los datos para elegir la pregunta que mejor separa a los que pagan a tiempo de los que pagan tarde.

Un ejemplo, con una advertencia: la muestra del curso no trae datos de pagos, así que este caso es **inventado para el capítulo**. Alimentos Ejemplo tiene 400 clientes con crédito; 119 pagaron tarde (29,8 %). Camila quiere saber a quién vigilar. Tomás deja que el árbol pregunte tres cosas posibles: si el plazo de pago es de 60 días, si el cliente es una cadena y si es nuevo (menos de un año).

*Diagrama: **Un árbol de dos preguntas.** La raíz reúne los 400 clientes y pregunta por el plazo de 60 días. Los de plazo largo (160, de los cuales 82 pagan tarde) se separan por si son cadenas: las cadenas (60 clientes, 80 % tarde) se predicen «paga tarde» y las demás (100 clientes, 34 % tarde) «a tiempo». Los de plazo corto (240, con 37 tardíos) se separan por si son nuevos: ambos grupos se predicen «a tiempo». Cada recuadro del final es una **hoja**.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-3))

Se lee de arriba hacia abajo, y cada recorrido es una regla: «si el plazo es de 60 días **y** es una cadena, probablemente paga tarde». Cada **hoja** (*leaf*) tiene su **pureza** (*purity*): qué tan parecidos son entre sí los clientes que la forman. Una hoja con 80 % de morosos es bastante pura; una con 50 % es una moneda al aire. El árbol elige cada pregunta probando todas y quedándose con la que deja las hojas más puras. Hay un índice para eso (el de Gini, que va de 0 a 0,5) y el laboratorio lo muestra, pero la idea es la intuición de las veinte preguntas.

El árbol tiene dos ventajas para el negocio. Se puede **leer y explicar** sin conocimientos técnicos, y sirve para encontrar qué grupos de clientes merecen atención. Y un riesgo: si lo dejas crecer sin límite, termina con una hoja casi por cada cliente, que es el sobreajuste de más abajo.

> **Laboratorio interactivo: Árbol de decisión**
>
> Elige la primera pregunta y, para cada rama, la segunda, y mira cómo se reparten los 400 clientes entre hojas, la pureza de cada hoja y el acierto del árbol contra la línea base «todos pagan a tiempo». Hay una combinación que llega a 79,25 % y otras que apenas mejoran; el botón te lleva a la primera.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-lab-2

## Medir un modelo: error medio, acierto, falsos positivos y falsos negativos

Un modelo sin medida es una opinión con números. Hay dos familias de medidas, según lo que se predice.

**Cuando se predice una cifra** (la venta de diciembre), se mide el **error**: cuánto se aleja la predicción de lo real. La más fácil de entender es el **error medio absoluto** (*mean absolute error*, MAE): el promedio de las diferencias, sin importar si fueron por arriba o por abajo. En el pronóstico de arriba, la tendencia tuvo un MAE de US$44.085 sobre ventas medias de US$925.210: un 4,8 % (44.085 ÷ 925.210).

**Cuando se predice una clase** (¿pagará tarde?), se cuenta cuántas veces acertó y cómo se equivocó. El **acierto** (*accuracy*) es el porcentaje de casos bien clasificados. Pero el acierto solo no basta, porque el error de cada tipo cuesta distinto. Para verlo se usa la **matriz de confusión** (*confusion matrix*), una tabla de dos por dos con lo que el modelo dijo y lo que pasó.

*Diagrama: **La matriz de confusión del árbol de dos preguntas.** De los 119 clientes que pagaron tarde, el árbol atrapó a 48 (verdadero positivo) y dejó escapar a 71 (falso negativo). De los 281 que pagaron a tiempo, descartó bien a 269 (verdadero negativo) y dio falsa alarma con 12 (falso positivo). Acierto total: 79,25 %; línea base: 70,25 %; atrapa 40,3 % de los morosos; cuando avisa, acierta 80 %.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-4))

Mira lo que revela. El árbol acierta con 79,25 % de los casos y suena muy bien, pero un modelo tonto que dijera «todos pagan a tiempo» acertaría con 70,25 %. Esa es la **línea base** (*baseline*), el modelo que hay que superar para que valga la pena. Y de cada diez morosos, el árbol solo atrapa cuatro (40,3 %); seis se le escapan. Aquí está la decisión de negocio:

- Un **falso negativo** (*false negative*: el moroso que se escapa) cuesta cartera sin cobrar.
- Un **falso positivo** (*false positive*: la falsa alarma) cuesta una llamada de cobro a un cliente que pagaba bien, y quizá enojarlo.

Qué error es peor lo decide el negocio, no el modelo. Si cobrar es barato, conviene un árbol que atrape más morosos aunque dé más falsas alarmas. Quien pide el modelo debe decir cuál prefiere. Si hace falta, el árbol se ajusta para que atrape más morosos aunque acierte menos en total.

## Sobreajuste: el modelo que se aprendió los datos de memoria

Un alumno que memoriza las respuestas del examen del año pasado saca diez en ese examen y fracasa con uno nuevo: no aprendió, memorizó. En los modelos esto se llama **sobreajuste** (*overfitting*): el modelo se pega tanto a los datos con que se ajustó, ruido y casualidades incluidos, que falla con datos nuevos.

La defensa es separar los datos en dos partes. Los **datos de entrenamiento** (*training data*) sirven para ajustar el modelo; los **datos de prueba** (*test data*) se guardan sin tocar y se usan al final para ver cómo se porta con lo que nunca vio. Un modelo se juzga por la segunda medida, nunca por la primera.

Tomás lo prueba con la bebida en polvo. Ajusta curvas cada vez más complejas (polinomios de grado 1 a 9: la recta, la parábola, etc.) usando los primeros 12 meses, y las prueba con los 12 siguientes.

*Diagrama: **El error con datos conocidos y con datos nuevos, según la complejidad.** Dos líneas: el error con los 12 meses de entrenamiento baja de 9.170 a 4.025 al subir del grado 1 al 9; el error con los 12 meses nuevos se mantiene cerca de 20.000 hasta el grado 6, sube a 28.590 en el 7 y se dispara a 166.977 en el 8 y 187.873 en el 9.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-5))

La curva más complicada es la que mejor «explica el pasado» y la peor para predecir. Con 12 puntos y 10 números que ajustar, el grado 9 casi pasa por cada punto, y fuera de ellos da valores absurdos. Es el cuadro típico del sobreajuste: el error en lo conocido baja siempre y el error en lo nuevo, a partir de cierto punto, sube.

> **Laboratorio interactivo: Sobreajuste**
>
> Sube la complejidad del modelo (grado del polinomio, de 1 a 9) y mira la curva sobre los 12 puntos de entrenamiento (rellenos) y los 12 nuevos (huecos). La tabla compara, grado por grado, el error con lo que el modelo vio y con lo que no vio. Busca el grado en que el segundo empieza a subir.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-lab-3

Cómo se evita en la práctica: modelos más simples cuando hay pocos datos, datos de prueba reservados desde el principio y, cuando hay muchos datos, **validación cruzada** (que se menciona en las preguntas para investigar). Y sentido común: si un modelo parece perfecto con los datos viejos, desconfía.

## Leer un modelo sin construirlo: datos, línea base, fecha de prueba y qué pasa cuando falla

Lo más probable es que casi nunca construyas un modelo, pero cada vez más personas te lo van a mostrar: un colega, una herramienta de BI con pronóstico automático o una **inteligencia artificial** (IA, *artificial intelligence*) que ajustó una recta a una tabla que le pegaste. Quien decide tiene que saber **leerlo**. Seis preguntas bastan, y no hace falta saber matemáticas para hacerlas.

*Diagrama: **Seis preguntas para leer un modelo.** Una, qué predice y para cuándo. Dos, con qué datos aprendió (de qué periodo y de dónde). Tres, contra qué se compara: la línea base simple. Cuatro, si se probó con datos que no vio. Cinco, cuánto se equivoca y en qué sentido. Seis, quién lo vigila y qué pasa si falla. Si falta una respuesta, el modelo aún no merece confianza.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html#13-diagrama-6))

1. **¿Qué predice y para cuándo?** «Ventas» no es una respuesta; «venta de bebida en polvo de diciembre de 2026, en dólares» sí.
2. **¿Con qué datos aprendió?** Si solo vio dos veranos, no sabe qué pasa en un invierno raro; si faltan los clientes en línea, no los conoce.
3. **¿Contra qué se compara?** Un modelo sin línea base no demuestra nada: ¿gana a «igual que el mes pasado»?
4. **¿Se probó con datos nuevos?** El error con los datos de ajuste siempre es optimista. Pide el error con los datos que el modelo no vio, y la fecha en que se evaluó.
5. **¿Cuánto se equivoca y en qué sentido?** El error medio, y qué cuesta equivocarse por arriba y por abajo; en una clasificación, la matriz de confusión.
6. **¿Quién lo vigila y qué pasa si falla?** Los datos cambian: un modelo bueno en 2025 puede fallar en 2027. Debe haber alguien que revise el error cada tanto, y una regla clara para dejar de usarlo.

Si es una IA quien ajustó el modelo, las seis preguntas valen igual, y las respuestas se pueden verificar: pídele el código y córrelo, o repite el cálculo con una función de la hoja. Un asistente puede ajustar mal una recta o mezclar los datos de entrenamiento y de prueba (el [capítulo 15](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) trata cómo verificarlo). Y los modelos que tocan a personas (quién recibe crédito, a quién se llama primero) plantean cuestiones de justicia que veremos en el [capítulo 16](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html).

Tres ideas para llevarte. Primera: **una predicción sin su margen de error es medio dato**, como una cifra sin su intervalo (capítulo 8). Segunda: **el modelo se juzga con datos que no vio y contra una línea base simple**, no por lo bien que explica el pasado. Tercera: **quien decide decide el costo de equivocarse**: el modelo solo calcula. Cómo contar estos resultados sin confundir a quien los recibe, con el gráfico correcto y la frase correcta, es el tema del [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html). Para el fondo técnico de cada herramienta, el curso hermano [«Ciencia de datos»](https://aaramirez.github.io/ciencia-de-datos/) construye los modelos; [«Aprendizaje estadístico»](https://aaramirez.github.io/aprendizaje-estadistico/) los explica con rigor; y [«Series de tiempo»](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) (con temario publicado) trata los pronósticos a fondo.

> **Un caso real.** Un ejemplo ilustrativo, inventado pero realista, de lo que le pasa a muchos equipos: un equipo entrega un modelo de demanda que «acierta 95 %» y la planificación lo adopta. Meses después descubren que el 95 % se midió con los mismos datos con que se ajustó y que el modelo no superaba a «lo mismo que el año pasado». El problema no era el modelo sino que nadie hizo la pregunta cuatro: ¿se probó con datos que no vio? Desde entonces, el equipo exige para cada modelo su línea base, sus datos de prueba y una fecha de revisión.

La idea clave: **Un modelo se confía por cómo funciona con datos que no vio y no por lo bien que explica el pasado.**

### Pruébate

- **La recta de la bebida tiene R² = 0,74. ¿Qué significa en una frase?**
  Respuesta: Que la temperatura explica el 74 % de las subidas y bajadas de la venta de bebida de un mes a otro; el otro 26 % se debe a otros factores y al azar.
- **La pendiente de la recta es 5.290. ¿Cómo se lee?**
  Respuesta: Por cada grado más de temperatura media, la venta del mes sube unos US$5.290 en promedio, dentro del rango de temperaturas que vieron los datos.
- **Un árbol acierta con 79 % de los clientes. ¿Qué dato necesitas antes de aplaudir?**
  Respuesta: La línea base: si un modelo trivial («todos pagan a tiempo») acierta con 70 %, la mejora es de nueve puntos, no de 79. Y la matriz de confusión: cuántos de los casos que importan atrapa.
- **¿Por qué un modelo con el mejor ajuste a los datos viejos puede ser el peor para predecir?**
  Respuesta: Porque se aprendió el ruido y las casualidades de esos datos (sobreajuste): su error baja con lo conocido y sube con lo nuevo.
- **Una IA te entrega un pronóstico de ventas «con 98 % de acierto». ¿Qué preguntas le haces?**
  Respuesta: Con qué datos lo midió (¿datos de prueba que no vio?), contra qué línea base, de qué periodo y cuánto se equivoca en cifras. Y le pides el código para repetirlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **validación cruzada** (*cross-validation*) y qué ventaja tiene sobre separar una sola vez los datos de entrenamiento y de prueba?
   Pista: busca «validación cruzada k-fold explicación».
2. ¿Qué es un **intervalo de predicción** (*prediction interval*) y en qué se diferencia del intervalo de confianza de una media?
   Pista: busca «prediction interval vs confidence interval regression».
3. ¿Qué es la **regresión logística** y por qué, a pesar de su nombre, se usa para clasificar?
   Pista: busca «regresión logística para principiantes».
4. ¿Qué hace un **bosque aleatorio** (*random forest*) con muchos árboles de decisión?
   Pista: busca «random forest explicado sin matemáticas».
5. ¿Cómo se **ajusta el umbral** de un clasificador para que atrape más morosos aunque dé más falsas alarmas, y qué muestra la **curva ROC** (*receiver operating characteristic*)?
   Pista: busca «curva ROC explicación sin matemáticas».
6. ¿Qué es un **modelo aditivo y uno multiplicativo** de estacionalidad?
   Pista: busca «seasonality additive multiplicative forecasting».

### Para saber más

- [Hyndman y Athanasopoulos, Forecasting: Principles and Practice (3.ª edición, en línea, inglés)](https://otexts.com/fpp3/) · libro gratuito
- [scikit-learn: árboles de decisión (inglés)](https://scikit-learn.org/stable/modules/tree.html) · documentación
- [scikit-learn: ejemplo de subajuste y sobreajuste (inglés)](https://scikit-learn.org/stable/auto_examples/model_selection/plot_underfitting_overfitting.html) · documentación
- [NumPy: polyfit (inglés)](https://numpy.org/doc/stable/reference/generated/numpy.polyfit.html) · documentación
- [Microsoft: función PRONOSTICO.LINEAL](https://support.microsoft.com/es-es/office/funci%C3%B3n-pronostico-lineal-50ca49c9-7b40-4892-94e4-7ad38bbeda99) · documentación
- [Microsoft: función TENDENCIA](https://support.microsoft.com/es-es/office/funci%C3%B3n-tendencia-e2f135f0-8827-4096-9873-9a7cf7b51ef1) · documentación
- [Microsoft: panel de análisis de Power BI, con líneas de tendencia y pronóstico (inglés)](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) · documentación
- [Curso «Ciencia de datos»](https://aaramirez.github.io/ciencia-de-datos/) · curso hermano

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

---

# Errores, sesgos y ética del análisis: no engañarse y no engañar

*Camila Rojas le pide a Tomás Quintero un último informe sobre el Sur, y Tomás se da cuenta de que podría escribir tres versiones, todas con cifras ciertas y conclusiones opuestas. Este capítulo recorre los sesgos que llevan a conclusiones falsas (ver solo lo que uno quiere ver, olvidar a los que no están en los datos, elegir el periodo o la prueba que sale bien), la diferencia entre lo que pasó y lo que se debe hacer, las reglas de privacidad al analizar datos de personas y los sesgos de los modelos. Hace tres laboratorios y dos prácticas, una de ellas con código en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html.

**Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (una empresa ficticia), le pide a **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI), el informe final sobre las ventas del Sur para **Valeria Saavedra**. Tomás tiene los datos limpios, los gráficos hechos y una conclusión. Y se da cuenta de algo incómodo: con los mismos datos podría escribir tres informes distintos, con cifras exactas y mensajes opuestos, según el periodo que elija, los clientes que incluya y las pruebas que muestre. Ningún cálculo fallaría. Lo que cambia el mensaje es lo que él decida mirar, y callar. Este capítulo trata de eso: de los errores que no se ven en una fórmula y de la responsabilidad de quien analiza datos de personas. Es el último del curso y usa lo que ya viste: la [paradoja de Simpson](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html), el [valor p](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) (*p-value*) y los [gráficos que engañan](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html).

*Diagrama: **Mapa de los sesgos por etapa del análisis.** Cinco filas, una por etapa. Pregunta: la confirmación (buscar solo lo que ya creías). Datos: la selección y el superviviente (lo que falta) y los datos personales de más. Análisis: elegir el periodo o la prueba que sale bien y aplicar el promedio de un grupo a cada persona. Mensaje: ejes y titulares que exageran y límites callados. Decisión: confundir lo que pasó con lo que se debe hacer y los modelos que perjudican a un grupo. Un sesgo puede entrar en cualquier etapa.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-1))

## Ver lo que uno quiere ver: el sesgo de confirmación y el análisis que busca la respuesta que ya tenía

Un detective que ya decidió quién es el culpable encuentra pistas por todas partes: cada huella, cada coartada débil, cada mirada. Las que no encajan, las olvida. No miente: solo mira donde la luz le conviene.

> **Imagínalo así.** El detective con culpable. El **sesgo de confirmación** (*confirmation bias*) es la tendencia a buscar, recordar e interpretar la información de modo que confirme lo que ya creemos. No es mala fe: es la forma en que funciona la mente, y los analistas no son una excepción. El resultado es un análisis que empieza por la conclusión.

El psicólogo Peter Wason lo mostró en 1960 con un experimento sencillo: les dijo a los participantes que la secuencia 2, 4, 6 cumplía una regla y les pidió descubrirla proponiendo otras secuencias. Casi todos probaban secuencias que encajaban con su idea (8, 10, 12) y, al recibir un «sí», se sentían confirmados. Pocos probaban una que pudiera *tumbar* su idea. La regla era mucho más amplia (cualquier secuencia creciente), pero el que solo confirma nunca la descubre (el [resumen de Wikipedia sobre el sesgo de confirmación](https://en.wikipedia.org/wiki/Confirmation_bias) cuenta el experimento).

Un caso de Alimentos Ejemplo. Camila sospecha: «las ventas del Sur bajaron por la subida de precios de enero». Tomás busca evidencia y la encuentra enseguida: entre septiembre y noviembre de 2026, las cajas vendidas en el Sur cayeron 13,0 % contra el mismo trimestre de 2025, y el precio medio por caja subió. Parece cerrado. Pero Tomás se hace una pregunta que *podría tumbar* la idea: ¿cómo les fue a las regiones que sufrieron la misma subida?

| Región | Precio medio por caja | Cajas vendidas |
|---|---|---|
| Norte | +5,2 % | +4,8 % |
| Centro | +6,5 % | +4,9 % |
| Sur | +4,8 % | −13,0 % |

(Septiembre a noviembre de 2026 contra el mismo trimestre de 2025, en la muestra del curso. El precio medio por caja incluye el efecto de la mezcla de productos.)

El precio subió igual en las tres regiones, y las otras dos vendieron *más* cajas. La hipótesis del precio no explica por qué cayó solo el Sur. Lo que sí lo explica es lo que se vio en el capítulo 1: las cuatro cadenas grandes del Sur compran mucho menos desde agosto de 2026 (−77,6 % de septiembre a noviembre frente al mismo trimestre de 2025), y ellas solas explican toda la caída. Quien solo hubiera buscado confirmación habría presentado una causa equivocada, con cifras ciertas.

Tres defensas sencillas:

- **Escribe antes qué evidencia tumbaría tu hipótesis.** Si no puedes decirlo, no es una hipótesis, es una creencia (capítulo 1).
- **Busca el caso que no encaja.** Pregúntate dónde debería verse el efecto si fuera cierto, y míralo.
- **Pídele a alguien que defienda lo contrario.** Un colega que intente demostrar que te equivocas es la mejor revisión que existe.

## Sesgo de selección y sesgo del superviviente: lo que no está en los datos también cuenta

En la Segunda Guerra Mundial se necesitaba decidir dónde poner blindaje en los aviones, y la única información era el daño de los aviones que volvían de las misiones. La idea intuitiva es reforzar las zonas con más impactos. El estadístico Abraham Wald, del grupo de investigación estadística de la Universidad de Columbia, vio el problema de fondo: todos los aviones que se estudiaban eran los que habían *vuelto*, y los que no regresaron, que eran los que más importaban, no estaban en los datos. Escribió métodos para estimar la vulnerabilidad de cada zona con esa limitación en cuenta (según el resumen de [Wikipedia sobre el sesgo del superviviente](https://en.wikipedia.org/wiki/Survivorship_bias)). En la versión popular de la historia, la conclusión es que las zonas sin impactos visibles eran justo las que había que reforzar.

El **sesgo del superviviente** (*survivorship bias*) aparece cuando se analiza solo lo que «sobrevivió» a un filtro y se saca una conclusión como si fuera todo. Es un caso del **sesgo de selección** (*selection bias*): la muestra que tienes no se parece a la población sobre la que quieres hablar. En una empresa se ve en todas partes:

- El promedio de compra de los clientes **activos** hoy, sin contar a los que se fueron.
- La encuesta de satisfacción que responde quien quiere: solo los clientes contentos o los muy molestos (si la de Andrea Salas sobre las Arvejas en conserva, del capítulo 8, fuera voluntaria, tendría este riesgo).
- La conclusión sobre «qué hacen bien las tiendas exitosas», sin mirar a las que cerraron haciendo lo mismo.

*Diagrama: **El superviviente con las tiendas de la muestra.** Tres barras con la compra promedio de enero a junio de 2025: las 524 tiendas que compraban entonces (US$829,44), las 351 que siguen comprando hoy (US$928,69) y las 173 que dejaron de comprar (US$628,08). Quedarse solo con las que siguen sube el promedio 12,0 %, sin que ninguna tienda haya comprado un dólar más.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-2))

Con los datos de la muestra: 524 tiendas compraron entre enero y junio de 2025 y compraron en promedio US$829,44 en esos seis meses. Si se da por «cerrada» a la tienda que no hizo ningún pedido en los últimos seis meses hasta el 30-11-2026 (en esta muestra sintética no sabemos si cerró de verdad), quedan 351 que siguen y 173 que se fueron. Las que siguen promediaban US$928,69 y las que se fueron, US$628,08. Un informe que hable solo de «nuestras tiendas» activas dirá que en 2025 compraban US$928,69, 12,0 % más que la realidad. Nadie mintió; faltaba la mitad de la historia. Mueve el criterio de «cerrada» y mira cuánto cambia.

> **Laboratorio interactivo: Sesgo del superviviente**
>
> Con un deslizador eliges cuántos meses sin comprar hacen que una tienda se dé por cerrada (de 1 a 12). Con dos botones, miras todas las tiendas o quitas las cerradas. Las barras muestran la compra promedio de enero a junio de 2025 de todas, de las que siguen y de las cerradas, y la lectura dice cuánto sube el promedio al quitarlas. Mira que el promedio de las que siguen es siempre mayor, sin importar el criterio.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-lab-2

La defensa es preguntarse siempre **«¿quién falta?»**: qué clientes, productos o periodos quedaron fuera por el filtro y si ese filtro tiene que ver con el resultado. Y decirlo en el informe: «promedio de las 351 tiendas que siguen comprando; excluye las 173 que se fueron».

### Práctica (en el navegador): Mide el sesgo del superviviente con las ventas de la muestra en la consola de Python

*Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.* Vas a repetir en la consola de Pyodide el cálculo del laboratorio, con los datos del curso. Abre [pyodide.org/en/stable/console.html](https://pyodide.org/en/stable/console.html) y carga los datos con las cuatro primeras líneas (el paso a paso está en el [capítulo 4](https://aaramirez.github.io/analitica-de-negocio/04-unir-limpiar-faltantes.html)); después pega el resto, una línea por vez.

```
import pandas as pd
from pyodide.http import open_url
URL = "https://aaramirez.github.io/analitica-de-negocio/datos/"
df = pd.read_csv(open_url(URL + "ventas-ejemplo.csv"), parse_dates=["fecha"])
```

```
tiendas = df[df.canal == "tiendas"]
base = tiendas[(tiendas.fecha >= "2025-01-01") & (tiendas.fecha <= "2025-06-30")]
venta_base = base.groupby("cliente_id").venta.sum()
```

```
ultima = tiendas.groupby("cliente_id").fecha.max()
limite = pd.Timestamp("2026-05-31")
siguen = [c for c in venta_base.index if ultima[c] > limite]
dejaron = [c for c in venta_base.index if ultima[c] <= limite]
```

```
len(venta_base), round(venta_base.mean(), 2)
len(siguen), round(venta_base[siguen].mean(), 2)
len(dejaron), round(venta_base[dejaron].mean(), 2)
```

**Qué observar:** (1) las 524 tiendas de la base promedian 829,44; (2) las 351 que siguen comprando promedian 928,69 y las 173 que dejaron de comprar, 628,08; (3) 928,69 contra 829,44 es un 12,0 % más, solo por haber quitado a quienes se fueron. Cambia la fecha de `limite` (por ejemplo, a `2026-08-31` para tres meses sin comprar) y mira cómo cambian las dos medias y los tamaños de cada grupo.

## *Cherry picking* y *p-hacking*: elegir el periodo, el gráfico o la prueba que sale bien y callar los demás

El **cherry picking** (*cherry picking*, «escoger solo las cerezas») es presentar únicamente los datos, periodos o resultados que apoyan la conclusión que se quiere, y dejar fuera los que no. Quien lo hace no necesita falsificar nada: le basta con elegir.

El caso más frecuente en una empresa es **elegir el periodo**. Las ventas mensuales de la muestra, de diciembre de 2024 a noviembre de 2026, cambian 3,0 % en total. Pero si se comienza en julio de 2025 y se termina en noviembre de 2026, el titular es «las ventas crecieron 14,0 %». Si se comienza en diciembre de 2025 (el mes más alto del año) y se termina en julio de 2026, es «las ventas cayeron 15,9 %». Los tres números son ciertos. Y a veces ocurre sin querer: una comparación de «este trimestre contra el anterior» mezcla estaciones distintas.

*Diagrama: **El mismo año, tres historias.** La serie de ventas mensuales de la muestra, de diciembre de 2024 a noviembre de 2026, con tres ventanas debajo: todo el periodo (+3,0 %), de julio de 2025 a noviembre de 2026 (+14,0 %) y de diciembre de 2025 a julio de 2026 (−15,9 %). Los tres números son ciertos y cuentan historias distintas.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-3))

> **Laboratorio interactivo: Elige el periodo**
>
> Mueve dos deslizadores, inicio y fin, sobre la serie mensual de ventas de Alimentos Ejemplo (de diciembre de 2024 a noviembre de 2026). El gráfico resalta tu ventana y la lectura te dice cuánto cambió y qué titular saldría. Tres botones saltan a la ventana de 3 meses o más más favorable, a la más desfavorable y al periodo completo. Busca un periodo que cuente la historia contraria a la del total.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-lab-1

La misma trampa se repite con otras elecciones: el **gráfico** (un eje cortado, como viste en el capítulo 14), el **grupo de comparación** (compararse con el peor mes del año pasado) y la **prueba**. Cuando la elección es de la prueba estadística, se llama **p-hacking** (*p-hacking*, «manipular el valor p» o *p-value*): hacer muchas pruebas, o cambiar el análisis una y otra vez, hasta que alguna dé un valor p menor a 0,05, y presentar solo esa.

El problema es de aritmética. Con el criterio habitual del 5 % (capítulo 8), si no existe ninguna diferencia real, cada prueba tiene un 5 % de «salir significativa» por puro azar. Con 20 pruebas independientes, la probabilidad de que *alguna* salga significativa es de 1 − 0,95²⁰ = 64,2 %. Probar 20 segmentos de clientes y presentar el que «salió» es la forma más común, y a veces involuntaria, de encontrar un descubrimiento que no existe. Un estudio que analizó la literatura científica concluyó que el p-hacking es probablemente frecuente, aunque con un efecto débil frente a los efectos reales que se miden ([Head y otros, 2015](https://doi.org/10.1371/journal.pbio.1002106)).

*Diagrama: **Cuántas pruebas, cuánta chance de «descubrir» algo que no existe.** Cinco barras: con 1 prueba, 5,0 %; con 5, 22,6 %; con 10, 40,1 %; con 20, 64,2 %; con 50, 92,3 %. Supone pruebas independientes, un nivel del 5 % y ninguna diferencia real.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-4))

La defensa es de honestidad, no de técnica:

- **Decide antes**: el periodo, la comparación y la prueba, antes de mirar los resultados. Así lo hace una prueba A/B bien planeada (capítulo 12).
- **Cuenta todo lo que probaste.** Si probaste 20 segmentos, dilo: «se probaron 20 segmentos y uno salió significativo; con tantas pruebas, eso se espera por azar».
- **Muestra el panorama completo**: todo el periodo junto a la ventana que elegiste, y todos los segmentos, no solo el ganador.
- **Confirma con datos nuevos.** Un hallazgo que sobrevive en un periodo que no se miró es mucho más creíble que uno encontrado mirando.

## Confundir lo que pasó con lo que se debe hacer, y los promedios de grupos aplicados a personas

Dos errores de interpretación que no vienen de los datos sino de lo que se hace con ellos.

**Lo que pasó no dice lo que se debe hacer.** Un análisis describe, y una decisión pesa además costos, objetivos y alternativas. Ejemplo: en el capítulo 10, las tiendas que llegaron con la promoción de bienvenida de marzo de 2025 (60 tiendas nuevas) se van más rápido que las demás. De ahí no se sigue «eliminar la promoción». Habría que preguntar cuánto cuesta cada una, cuánto compró antes de irse, si sin la promoción habría llegado y cuánto valen esos 60 clientes comparado con no tenerlos. Los datos informan la decisión; no la reemplazan. Es la distancia entre la analítica descriptiva y la prescriptiva del capítulo 2.

**Un promedio de grupo no describe a cada persona.** La llamada **falacia ecológica** (*ecological fallacy*) es atribuirle a cada individuo lo que se ve en el promedio de su grupo (el [resumen de Wikipedia](https://en.wikipedia.org/wiki/Ecological_fallacy) la explica con el trabajo de W. S. Robinson de 1950). Con los datos de la muestra: las ventas del Sur bajaron 8,8 % entre septiembre y noviembre de 2026. Pero de los 224 clientes del Sur que compraron en alguno de los dos trimestres, **108 compraron más** y 116 compraron menos (o dejaron de comprar). Si se excluyen las cuatro cadenas grandes, el resto del Sur vendió US$613.100,55 contra US$562.112,00 un año antes: 9,1 % *más*.

Tratar a todos los clientes del Sur como «en caída» (por ejemplo, recortar las visitas a todos) sería castigar a casi la mitad que está creciendo. El mensaje correcto no es «el Sur bajó» sino «el Sur bajó por cuatro cadenas grandes; el resto del Sur creció». Es un cuidado cercano a la paradoja de Simpson del capítulo 7: el promedio de arriba esconde lo que pasa abajo.

## Privacidad: datos personales, anonimizar frente a seudonimizar, y usar solo lo necesario

Analizar datos de personas (clientes, empleados, usuarios) trae una responsabilidad que no aparece en ninguna fórmula. Un **dato personal** (*personal data*) es cualquier información sobre una persona identificada o que se puede identificar: su nombre, su correo, su teléfono, pero también lo que combinado la señala. Las leyes de protección de datos varían de un país a otro y se tratan a fondo en el curso «[Protección de datos](https://aaramirez.github.io/proteccion-de-datos/)»; aquí van las tres ideas que todo analista debe tener a mano. Y una regla práctica: si dudas de si puedes usar o compartir una tabla con datos de personas, pregunta al área responsable antes, no después.

**1. Usa solo lo necesario.** Es el principio de **minimización de datos** (*data minimisation*): pedir y mostrar solo los datos adecuados, pertinentes y limitados a lo que hace falta para el propósito (así lo dice el [artículo 5 del reglamento europeo de protección de datos](https://gdpr-info.eu/art-5-gdpr/), una referencia pública muy citada). Si el informe es de ventas por región, no necesita el teléfono de nadie. La pregunta útil: ¿esta columna me hace falta para contestar la pregunta?

**2. Seudonimizar no es anonimizar.** Son dos cosas distintas, y se confunden a menudo:

- **Seudonimizar** (*pseudonymisation*) es sustituir lo que identifica (el nombre) por un código, y guardar la tabla de equivalencias aparte. Quien tiene la llave puede volver a la persona. El reglamento europeo la define así: el tratamiento de los datos de modo que ya no puedan atribuirse a una persona sin información adicional que se guarda por separado y protegida ([artículo 4](https://gdpr-info.eu/art-4-gdpr/)). Por eso **sigue siendo dato personal**: protege más, pero no libera de la responsabilidad.
- **Anonimizar** (*anonymisation*) es transformar los datos de modo que la persona ya no pueda identificarse, y sin llave para volver. Los datos verdaderamente anónimos quedan fuera de las reglas de protección de datos personales (según el [considerando 26](https://gdpr-info.eu/recitals/no-26/) del mismo reglamento). Anonimizar de verdad es más difícil de lo que parece.

*Diagrama: **Seudonimizar contra anonimizar.** Arriba, la tabla original (nombre, teléfono y venta), de la que salen dos ramas. A la izquierda, seudonimizar: el nombre se cambia por un código (K-17) y la llave se guarda aparte, así que con ella se vuelve a la persona y el dato sigue siendo personal. A la derecha, anonimizar: se agrupa (venta por región) y no hay llave para volver. Abajo, la advertencia: quitar el nombre no basta, porque fecha de nacimiento, sexo y código postal juntos identificaban a cerca del 87 % de la población de EE. UU., según la investigadora Latanya Sweeney.* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-5))

**3. Quitar el nombre no basta.** La investigadora Latanya Sweeney mostró, con datos de un censo de Estados Unidos, que combinaciones de datos aparentemente inofensivos (fecha de nacimiento, sexo y código postal) identificaban de forma única a cerca del 87 % de la población ([su ficha en Wikipedia](https://en.wikipedia.org/wiki/Latanya_Sweeney) resume el hallazgo). Una tabla «sin nombres» puede seguir señalando a alguien. El riesgo crece con los grupos chicos: en una cohorte de ocho clientes, un promedio o un porcentaje casi describe a una persona. Si un informe muestra un segmento con muy pocos clientes, agrúpalo con otros o no lo publiques.

## Sesgos en las personas y en los modelos: cuando un análisis perjudica a un grupo y por qué eso importa para el negocio

Los sesgos de las secciones anteriores son de quien analiza. Los modelos añaden otro: aprenden de datos del pasado, y el pasado puede traer desigualdades. Un modelo no es neutral por ser matemático: **reproduce lo que hay en sus datos y en lo que se le pidió predecir**.

> **Un caso real.** En 2019, un estudio publicado en la revista *Science* analizó un algoritmo comercial muy usado por los sistemas de salud de Estados Unidos para identificar a los pacientes con necesidades complejas y ofrecerles atención adicional. Los autores encontraron un sesgo racial importante: con el mismo puntaje de riesgo, los pacientes negros estaban considerablemente más enfermos que los blancos. La causa no era una instrucción racista sino una elección de diseño: el algoritmo predecía el **costo** de la atención médica, no la **enfermedad**, y como hay menos acceso a la atención para algunos grupos, se gasta menos dinero en ellos aunque estén igual de enfermos. Corregirlo habría subido de 17,7 % a 46,5 % la proporción de pacientes negros que recibían ayuda adicional (Obermeyer y otros, [*Science*, 2019](https://www.science.org/doi/10.1126/science.aax2342)). La lección: una variable conveniente (el costo) que parece un buen sustituto de lo que importa (la salud) puede cargar una desigualdad entera.

Para Alimentos Ejemplo, imagina un modelo que asigna límites de crédito a las tiendas usando su historial de compras. Si las tiendas de barrio nuevas, o las de una región con menos presencia de vendedores, tienen un historial corto, el modelo les asignará crédito bajo, vendrán menos productos a esas tiendas y su historial seguirá corto: el modelo habría fabricado el resultado que predecía. Esto importa para el negocio por tres razones: se pierden clientes que sí eran buenos, se toman decisiones peores y, cuando el grupo afectado son personas, hay riesgo legal y de reputación.

Cuatro costumbres que ayudan:

- **Pregunta qué mide de verdad la variable.** ¿La variable que predice es lo que quieres, o solo es lo que había a mano?
- **Cuidado con los sustitutos.** Una variable inocente (el código postal, el tipo de teléfono) puede sustituir a algo que no debería usarse.
- **Mide el resultado por grupos.** Un acierto total de 90 % puede ser 98 % en un grupo y 60 % en otro. Es lo mismo que hace una paradoja de Simpson: separa por grupos.
- **Mantén a una persona en la decisión** cuando afecta a personas, y que pueda revertirla.

El fondo, con métricas y ejemplos, está en el curso «[IA responsable](https://aaramirez.github.io/ia-responsable/)» y en «[Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/)».

## Buenas prácticas: documentar, compartir el método, pedir revisión de un colega y decir qué no se sabe

Casi todos los problemas de este capítulo se evitan con hábitos, no con técnica. Los cuatro que Tomás usa antes de enviar cualquier informe:

1. **Documentar**: qué datos usó (de qué sistema, con qué corte, con qué filtros), qué hizo con los vacíos y los atípicos, y qué código o consulta produjo cada cifra (capítulo 4).
2. **Compartir el método**: que otra persona pueda repetirlo. Si nadie más puede, nadie puede comprobarlo.
3. **Pedir revisión de un colega**: alguien que no participó mira el informe con la tarea de buscarle fallas.
4. **Decir qué no se sabe**: los límites, los datos que faltan y lo que el análisis no puede afirmar. Un informe que no admite dudas suele ser el que no las buscó.

Todo eso cabe en una lista de ocho preguntas, que Tomás repasa antes de publicar:

*Diagrama: **Antes de publicar: ocho preguntas.** (1) ¿Qué decisión sirve este análisis? (2) ¿Qué periodo usé y por qué ese? (3) ¿Qué dejé fuera de los datos? (4) ¿Cuántos datos hay detrás de cada cifra? (5) ¿Cuántas cosas probé hasta que salió esto? (6) ¿Qué más pudo cambiar al mismo tiempo? (7) ¿Se ven datos personales que no hacen falta? (8) ¿Quién lo revisó y qué no sé todavía?* ([ver el diagrama](https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-diagrama-6))

Para que las definiciones, los datos y su historial queden ordenados en la empresa, existe la **gobernanza del dato** (*data governance*), que se trata en el curso «[Ciclo de vida y gobierno del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/)». Aplícalo ahora a un informe con defectos:

> **Laboratorio interactivo: Antes de publicar**
>
> Lee un borrador de informe con diez partes: ocho tienen un defecto (periodo elegido, eje cortado, muestra chica, datos personales visibles, causa sin diseño, superviviente, muchas pruebas y falta de método) y dos están bien hechas. Marca con un botón las que no publicarías tal como están y pulsa «Revisar mi lista»: cada tarjeta dice si acertaste, y la lectura cuenta cuántos defectos detectaste y cuántas falsas alarmas diste.
>
> Se usa en la página: https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html#16-lab-3

Y una última regla, que resume el capítulo: **mira siempre los datos, no solo el resumen.** Un resumen (la media, la correlación) puede ser idéntico en conjuntos de datos totalmente distintos.

### Práctica (en el navegador): Mira cuatro conjuntos con el mismo resumen y formas distintas

En 1973, el estadístico Francis Anscombe publicó cuatro conjuntos de once puntos con prácticamente el mismo promedio, la misma dispersión y la misma correlación, pero con formas completamente distintas. En 2017, Matejka y Fitzmaurice (de Autodesk Research) presentaron el *Datasaurus Dozen*: trece conjuntos (el dinosaurio y doce formas más) con las mismas estadísticas y dibujos muy diferentes, uno de ellos un dinosaurio. Abre las dos páginas: [el cuarteto de Anscombe en Wikipedia](https://en.wikipedia.org/wiki/Anscombe%27s_quartet) y [«Same Stats, Different Graphs», de Matejka y Fitzmaurice](https://www.research.autodesk.com/publications/same-stats-different-graphs/).

**Qué observar:** (1) en el cuarteto, que los cuatro conjuntos comparten el promedio, la correlación y la recta, y aun así uno es una curva, otro tiene un punto que arrastra la recta y otro tiene todos los puntos en el mismo valor menos uno; (2) en el *Datasaurus*, que los trece dibujos muy distintos comparten las mismas estadísticas con dos decimales; (3) qué habría pasado si el informe solo mostrara la media y la correlación: lo que se esconde en el resumen es justo lo que el gráfico habría delatado.

La idea clave: **Un análisis honesto muestra también lo que no le conviene: el método, los límites y los datos que se dejaron fuera.**

### Pruébate

- **Un informe dice que «los clientes activos compran US$928,69 en promedio». ¿Qué falta preguntar?**
  Respuesta: ¿Quién falta? Si solo cuenta los clientes que siguen comprando, deja fuera a los que se fueron (que compraban menos) y el promedio sale inflado: es el sesgo del superviviente.
- **Probaste 20 segmentos de clientes y uno salió «significativo». ¿Por qué no basta con presentarlo?**
  Respuesta: Con 20 pruebas y un criterio del 5 %, la probabilidad de que alguna salga significativa solo por azar es de 64,2 %. Hay que decir cuántas se probaron y confirmar el hallazgo con datos nuevos.
- **¿Por qué «el Sur bajó 8,8 %» no significa que cada cliente del Sur compre menos?**
  Respuesta: Porque un promedio de grupo no describe a cada miembro: en la muestra, 108 de los 224 clientes del Sur compraron más, y sin las cuatro cadenas grandes el resto del Sur creció. Atribuir el promedio a cada persona es la falacia ecológica.
- **¿En qué se diferencian seudonimizar y anonimizar, y cuál libera de las reglas de datos personales?**
  Respuesta: Seudonimizar cambia el nombre por un código y guarda la llave aparte: se puede volver a la persona, así que sigue siendo dato personal. Anonimizar elimina la posibilidad de identificarla, sin llave de regreso, y solo ahí los datos quedan fuera de las reglas de protección de datos personales.
- **Los clientes de la promoción de marzo de 2025 se van más rápido. ¿Por qué eso no basta para decidir eliminarla?**
  Respuesta: Porque describe lo que pasó, no lo que conviene hacer: falta comparar el costo, lo que compraron antes de irse, si habrían llegado sin la promoción y qué otras alternativas hay. Los datos informan la decisión; no la toman.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **corrección de Bonferroni** y qué problema de las pruebas múltiples intenta resolver?
   Pista: busca «corrección de Bonferroni pruebas múltiples».
2. ¿Qué es el **preregistro** (*preregistration*) de un análisis y cómo ayuda a evitar el p-hacking?
   Pista: busca «preregistro análisis estadístico».
3. ¿Qué es el **k-anonimato** (*k-anonymity*) y cómo se usa para proteger un conjunto de datos?
   Pista: busca «k-anonymity explicación sencilla».
4. ¿Qué es el **sesgo de no respuesta** (*non-response bias*) en una encuesta y en qué se diferencia del sesgo del superviviente?
   Pista: busca «sesgo de no respuesta encuestas».
5. ¿Qué es la **privacidad diferencial** (*differential privacy*) y por qué algunas organizaciones la usan al publicar estadísticas?
   Pista: busca «privacidad diferencial para no técnicos».

### Para saber más

- [Wikipedia: sesgo del superviviente (inglés)](https://en.wikipedia.org/wiki/Survivorship_bias) · lectura
- [Head y otros (2015): la extensión del p-hacking en la ciencia (inglés)](https://doi.org/10.1371/journal.pbio.1002106) · artículo
- [Obermeyer y otros (2019): sesgo racial en un algoritmo de salud (inglés)](https://www.science.org/doi/10.1126/science.aax2342) · artículo
- [Reglamento europeo de protección de datos, artículo 4: definiciones (inglés)](https://gdpr-info.eu/art-4-gdpr/) · referencia
- [Matejka y Fitzmaurice (2017): Same Stats, Different Graphs (inglés)](https://www.research.autodesk.com/publications/same-stats-different-graphs/) · artículo
- [Curso «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano
- [Curso «IA responsable»](https://aaramirez.github.io/ia-responsable/) · curso hermano
