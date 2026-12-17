---
titulo: "Precio, volumen y mezcla, y la varianza contra el presupuesto"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
