---
titulo: "Predicción sencilla: regresión, pronóstico y árboles, y cómo leer un modelo sin construirlo"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
