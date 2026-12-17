---
titulo: "Experimentos: pruebas A/B y diferencias en diferencias"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
