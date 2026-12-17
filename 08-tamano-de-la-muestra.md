---
titulo: "Cuántos datos bastan: muestras, incertidumbre y significancia sin fórmulas"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
