---
titulo: "Cohortes, embudos y análisis de canasta: seguir el comportamiento en el tiempo"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
