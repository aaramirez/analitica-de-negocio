---
titulo: "Errores, sesgos y ética del análisis: no engañarse y no engañar"
curso: "Analítica de datos para el negocio: de la pregunta a la decisión"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/analitica-de-negocio/16-errores-sesgos-y-etica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
