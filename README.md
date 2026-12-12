# El Game Awards Effect: Cuasiexperimento para la edición 2023

Tiziano Francisco Leccadito Puente, diciembre 2026

tizianoapple6@gmail.com

## Respuesta corta (TL;DR)

**No se encontró evidencia estadísticamente significativa de un "Game Awards Effect" positivo en la edición 2023 de The Game Awards.** Comparando 3 meses antes y 3 meses después de la ceremonia, los videojuegos nominados no mostraron un aumento significativo en su cantidad de jugadores en Steam respecto de un grupo de control de juegos no nominados. Tampoco se detectó un cambio significativo para los juegos que ganaron algún premio.

- **Método:** Diferencias en Diferencias (MCO, modelo en logaritmos, errores estándar agrupados por videojuego).
- **Muestra:** 70 juegos (35 tratados y 35 de control); el modelo base "limpio" usa 50 juegos.
- **Datos:** promedios de jugadores en Steam extraídos de SteamDB.
- **Supuesto de tendencias paralelas:** verificado (test de Wald, p-valor = 0,588).
- **Resultado central:** el efecto estimado (ϕ) no es significativo en ninguna especificación (p-valores entre 0,231 y 0,898).

## English translation

**The Game Awards Effect: Quasi-experiment for the 2023 edition**

*Tiziano Francisco Leccadito Puente, December 2026*

**Abstract**

The Game Awards are probably the most important awards ceremony in the video game industry: it would be normal to believe that being nominated for or receiving an award should inevitably lead to a larger number of players. The objective of this study is to empirically evaluate this hypothesis using Difference-in-Differences (DiD), with a sample of 35 games as the treatment group, and an equal number as the control group, for a total of 70 games. Two 3-month windows are compared: a pre-award period from September 6, 2023 (or from the release date if it was later than that day) to December 6, 2023, and a second post-award window from December 8, 2023 to March 8, 2024.

The results do not allow us to claim the existence of a statistically significant positive effect. The parallel trends assumption was verified (p-value = 0.588) and the results show that there is no sustained boost in any of the three following months. Although independent and smaller-scale titles show positive descriptive variations after the gala, these improvements cannot be statistically attributed to the event.

Keywords: The Game Awards, video games, econometrics, difference-in-differences, Steam.

---

## Abstract

Los Game Awards son probablemente la premiación más importante de la industria de los videojuegos: sería normal creer que ser nominado o recibir un galardón debería inevitablemente devenir en mayor cantidad de jugadores. El objetivo de este estudio es evaluar esta hipótesis empíricamente utilizando Diferencias en Diferencias (Dif-en-Dif), utilizando una muestra de 35 juegos como grupo de tratamiento, y un mismo número, pero como grupo de control, totalizando 70 juegos. Se comparan dos ventanas de 3 meses: un momento pre-premiación desde el 6 de septiembre de 2023 (o desde la fecha de lanzamiento si fue posterior a este día) hasta el 6 de diciembre de 2023, y una segunda ventana post-premiación desde el 8 de diciembre de 2023 hasta el 8 de marzo de 2024.

Los resultados no permiten afirmar la existencia de un efecto positivo estadísticamente significativo. Se verificó el supuesto de tendencias paralelas (p-valor= 0,588) y muestra que no existe un impulso sostenido en ninguno de los tres meses posteriores. Aunque los títulos independientes y de menor escala exhiben variaciones descriptivas positivas tras la gala, no se pueden atribuir estadísticamente dichas mejoras al evento.

Palabras clave: The Game Awards, videojuegos, econometría, diferencias en diferencias, Steam.

## 1-Introducción y objetivo

Este 10 de diciembre se celebrará otra edición de los Game Awards. Entre el fenómeno de GTA VI y la importancia que tiene esta ceremonia me surgió la siguiente pregunta: ¿tiene algún efecto positivo sobre la base de jugadores haber participado en este evento? ¿El efecto es más importante si se gana?  
El objetivo de este experimento será revisar esta hipótesis y cuantificar el efecto (si lo hubiese). Contrasté a un grupo selecto (debido a algunas limitaciones, ver 4.2) con un grupo de control, y formando algunos subgrupos posteriormente para ver algunos resultados particulares.

## 2 - Metodología

### 2.1 -Bases utilizadas

Se utilizaron bases de datos extraídas de SteamDB para la construcción de libros de Excel para el posterior procesamiento de estas. Acoplado a un código de Python para la generación de los promedios de las ventanas, se utilizó R para el desarrollo analítico/econométrico.

### 2.2 - Especificación econométrica

La base teórica de Dif-en-Dif nos permite utilizar la siguiente ecuación:

$$ln(Jugadores_{it}) = \beta_{0} + \beta_{1}Trat_{i} + \beta_{2}Post_{t} + \phi\left( Trat_{i}xPost_{t} \right) + u_{i}$$

El parámetro ϕ (phi) captura el efecto que estamos buscando. Se usó un modelo en logaritmos para medir los efectos en términos porcentuales. Todos los modelos fueron estimados con MCO (Mínimos Cuadrados Ordinarios). Los errores estándar están agrupados (*clustered*) a nivel de videojuego.

### 2.3 – Filtros y categorías

Diferencié entre algunas categorías para comprobar más al detalle si los efectos positivos existen. La categoría *Cat_Mayor* indica si el juego estuvo en al menos una categoría “importante” (definida según importancia percibida), como por ejemplo Mejor Narrativa o Juego del Año (GOTY). *Cat_Impacto* indica si fue parte de la categoría Juegos para el Impacto (Games for Impact) que premia los mensajes emocionales o relevantes para la sociedad. Por último, Clean_Numbers fue creada con la intención de señalar a aquellos juegos que NO fueron lanzados después de la ventana de corte (fecha de salida posterior al 6 de septiembre del 2023).

Lo mismo aplica para el grupo de control. Este tiene un 0 en la categoría Mayor e Impacto, pero puede pertenecer a la categoría Clean_Numbers si cumple la propiedad.

## 3 -Resultados

### 3.1 - Verificación de tendencias paralelas

La validez del estimador de diferencias en diferencias descansa en el supuesto de tendencias paralelas. Se obtuvo que ambos grupos tuvieron un desempeño previo equivalente. Desagregué 6 subperiodos de 30 a 31 días aproximadamente. Los juegos con *Clean_Numbers*=0 fueron excluidos para evitar distorsiones.

**Tabla 1. Estudio de eventos y test de tendencias paralelas previas (Clean_Numbers = 1)**

| **Período relativo a TGA 2023**        | **Ventana calendario**      | **Coeficiente (β)** | **Var. relativa** | **Error estándar** | **Estadístico t** | **p-value** |
|----------------------------------------|-----------------------------|---------------------|-------------------|--------------------|-------------------|-------------|
| **t = −3 × Trat (3 meses antes)**      | 06/09/2023 – 06/10/2023     | +0,1227             | +13,05%           | 0,2038             | +0,60             | 0,5499      |
| **t = −2 × Trat (2 meses antes)**      | 07/10/2023 – 06/11/2023     | −0,0297             | −2,93%            | 0,1331             | −0,22             | 0,8242      |
| **t = −1 × Trat (mes base de ref.)**   | **07/11/2023 – 06/12/2023** | **0,0000**          | **0,00%**         | **—**              | **—**             | **—**       |
| **t = +1 × Trat (1.er mes post-gala)** | 08/12/2023 – 07/01/2024     | +0,0814             | +8,48%            | 0,1071             | +0,76             | 0,4512      |
| **t = +2 × Trat (2.º mes post-gala)**  | 08/01/2024 – 07/02/2024     | +0,0383             | +3,90%            | 0,0980             | +0,39             | 0,6978      |
| **t = +3 × Trat (3.er mes post-gala)** | 08/02/2024 – 08/03/2024     | +0,0112             | +1,13%            | 0,1356             | +0,08             | 0,9345      |

Nota: 50 juegos, 300 observaciones; efectos fijos de juego y período; errores agrupados por juego. Test de Wald: p-valor = 0,588.

Ni en t = −3 (p = 0,550) ni en t = −2 (p = 0,824) las diferencias respecto del mes base son estadísticamente distintas de cero, y el test conjunto de Wald (p = 0,588) tampoco las detecta. Por lo tanto, *no se encuentra evidencia en contra del supuesto de tendencias paralelas.* Después de la gala, los coeficientes son positivos, pero no significativos: +8,48% en el primer mes (p = 0,451), +3,90% en el segundo (p = 0,698) y +1,13% en el tercero (p = 0,935).

### 3.2 – Comprobación de hipótesis central

La Tabla 2 presenta las estimaciones de Diferencias en Diferencias para el modelo base “limpio” (Columna 1), la muestra total incluyendo lanzamientos tardíos de otoño (para EE. UU., primavera para Argentina) (Columna 2) y las desagregaciones para las categorías mayores y para la categoría *Games for Impact.*

**Tabla 2. Estimaciones de diferencias en diferencias del «Game Awards Effect» (edición 2023)**

| **Variable / Estadístico** | **(1) Base** | **(2) Completo** | **(3) Cat. Mayor** | **(4) Cat. Impacto** |
|---|---|---|---|---|
| **Constante (β0)** | 6,744\*\*\* (0,262) | 6,858\*\*\* (0,238) | 6,744\*\*\* (0,263) | 6,744\*\*\* (0,266) |
| **Tratamiento (β1)** | 0,345 (0,663) | 0,428 (0,530) | 0,802 (0,801) | −2,760\*\*\* (0,700) |
| **Post (β2)** | −0,155 (0,092) | −0,470\*\*\* (0,126) | −0,155 (0,093) | −0,155 (0,094) |
| **Trat × Post (ϕ, DiD)** | **−0,020 (0,152)** | **0,069 (0,170)** | **−0,102 (0,181)** | **0,227 (0,186)** |
| **Cambio porcentual exacto DiD** | −1,94% | +7,13% | −9,73% | +25,47% |
| **p-value de ϕ** | 0,898 | 0,686 | 0,575 | 0,231 |
| **Observaciones (Juegos)** | 100 (50) | 140 (70) | 86 (43) | 60 (30) |
| **R² ajustado** | −0,024 | 0,000 | −0,006 | 0,334 |

Nota: Variable dependiente: ln(Jugadores). Errores estándar agrupados por juego entre paréntesis. \* p \< 0,05, \*\* p \< 0,01, \*\*\* p \< 0,001. Las columnas (3) y (4) usan solo juegos con Clean_Numbers = 1 y comparan cada subgrupo con los 25 títulos de control limpios.

Analicemos los resultados:

- Se aprecia que **ningún resultado es estadísticamente significativo: no se puede afirmar que participar en los Game Awards genere un efecto positivo en la cantidad de jugadores.** Es destacable la posibilidad de que futuros desarrollos puedan afirmar que pertenecer a la categoría (4) si pudiese tener algún efecto (su p-value es el más bajo de todos).

- La constante es significativa en los cuatro modelos.

- Los R<sup>2</sup> tampoco informan nada importante. Excepto el último, todos son muy cercanos a 0, lo que indica baja capacidad de ajuste, aunque probablemente se deba a la variedad de escala entre videojuegos.

### 3.3 – Diferenciación por subgrupos

**Tabla 3. Impacto frente a controles pequeños, y ganadores**

| **Variable / Estadístico** | **(1) Impacto vs. controles pequeños** | **(2) Ganadores vs. todos los controles** |
|---|---|---|
| **Constante (β0)** | 5,646\*\*\* (0,188) | 6,744\*\*\* (0,266) |
| **Grupo tratado (β1)** | −1,662\* (0,700) | 2,535\* (1,041) |
| **Post (β2)** | −0,153 (0,114) | −0,155 (0,094) |
| **Interacción grupo × Post (ϕ, DiD)** | **0,225 (0,202)** | **−0,162 (0,270)** |
| **Cambio porcentual exacto DiD** | +25,22% | −14,92% |
| **p-value de ϕ** | 0,283 | 0,555 |
| **Observaciones (Juegos)** | 32 (16) | 62 (31) |
| **R² ajustado** | 0,340 | 0,252 |

Nota: Variable dependiente: ln(Jugadores). Errores estándar agrupados por juego entre paréntesis. \* p \< 0,05, \*\* p \< 0,01, \*\*\* p \< 0,001. En (1), 5 juegos de impacto frente a 11 controles con menos de 600 jugadores en Promedio_Pre.

Extendiendo el modelo a este subgrupo, obtenemos resultados similares: ningún parámetro de interacción es empíricamente relevante. Es destacable que: **haber ganado en alguna categoría tampoco genera un cambio significativo.**

## 4 – Discusión

### 4.1 – Awareness Ceiling

¿Qué porcentaje del público que asistió o vio a la ceremonia no conocía a un porcentaje importante de los videojuegos participantes? Sería normal creer que ese número es bajo. Los resultados de la categoría de ganadores lo acompañan; si los juegos ganadores no hubiesen sido relevantes para la industria previo a la ceremonia, entonces debería verse un gran salto luego de recibir el premio. Este techo es el Awareness Ceiling.  
Pero, y como ya comenté en 3.2, valdría la pena ver lo que ocurre con más detalle en las categorías de Games for Impact o Best Indie Games, ya que es más probable pensar que estos últimos no son juegos que hayan podido realizar grandes campañas de publicidad como un AAA.

### 4.2 – Limitaciones y complicaciones

Enfrenté 5 limitaciones que pueden afectar a la capacidad de extender o calificar de “definitivos” a los resultados de este proyecto:

- Para utilizar datos confiables solo utilicé una muestra de juegos cuyo conteo de jugadores estuviese disponible en la página SteamDB. Esto limita la muestra ligeramente en tamaño, pero sí en relevancia ya que algunos de los nominados a Game of the Year (The Legend of Zelda: Tears of the Kingdom, para Nintendo, y Marvel’s Spider-Man 2 para PlayStation) no poseen un registro fiable.

- La amplitud de la ventana previa a la ceremonia busca reducir efectos distorsionadores, pero aun así algunos nominados fueron lanzados dentro de ese tiempo. Intenté controlar este efecto con la categoría Clean_Numbers. La ventana posterior genera otro tipo de problema: no estoy midiendo ventas, sino cantidad de jugadores, y la posibilidad de un videojuego de mantener una subida o pico creciente luego de la ceremonia, tiene efectos cualitativos ajenos al análisis de este experimento. Las nominaciones se anunciaron el 13 de noviembre de 2023, dentro del período previo, por lo que no se midió el efecto completo de ser nominado.

- Haber excluido algunas categorías por su posible mínima relevancia en el crecimiento de la base de jugadores (como Innovation in Accessibility y Best Adaptation) fue una decisión propia.

- No fueron tenidos en cuenta eventos que es sabido que tienen efectos (temporales, a corto plazo) muy importantes, como días gratis, nuevas temporadas, introducción de nuevos personajes o principalmente rebajas de Steam.

- Finalmente, tomar un solo año (2023) puede ocultar características particulares de esta edición que afecten gravemente a la validez de los resultados. Es necesario extender este estudio a otras ediciones (ha habido otras 11 ediciones de The Game Awards, 12 si contamos la de 2026) para demostrar lo obtenido con mayor robustez (o contrastar estos resultados, y refutarlos).

### 4.3 – Contrastes con el estudio de Alinea Analytics

Un informe de Alinea Analytics (Elliott, 2026) estudió los nominados a Juego del Año de 2024 y 2025. Concluye que los ganadores se beneficiaron incluso sin rebajas, mientras que los demás nominados tuvieron en general aumentos pequeños. La comparación es solo orientativa, ya que analiza otras ediciones, estima ventas en Steam, PlayStation y Xbox, y usa un plazo más corto.

## 5 – Conclusiones

La evidencia cuasiexperimental correspondiente a la edición 2023 de The Game Awards en Steam no permite afirmar la existencia de un «Game Awards Effect» positivo y estadísticamente significativo en la concurrencia trimestral de jugadores. Respaldado por el cumplimiento formal del supuesto de tendencias paralelas previas, el análisis no detecta que la nominación general o la obtención de un premio alteren de manera significativa la trayectoria de audiencia frente a títulos comparables no nominados. Si bien los juegos independientes y de menor escala exhiben un comportamiento descriptivo más favorable que las producciones masivas tras la ceremonia, la alta dispersión muestral impide atribuir estadísticamente ese desempeño puramente al impacto de la premiación.

## 6 – Fuentes y referencias

Para la recopilación de información sobre la edición de 2023 de The Game Awards se utilizó Wikipedia: <https://en.wikipedia.org/wiki/The_Game_Awards_2023>

Para las bases de datos se recopiló información obtenida según SteamDB:  
<https://steamdb.info/>

Artículo de Rhys Elliott, 2026: <https://alineaanalytics.substack.com/p/does-winning-game-of-the-year-sell>

Inteligencia artificial fue utilizada para diversas tareas, como construcción de código o búsqueda de información.

---

## Preguntas frecuentes (FAQ)

**¿Ser nominado a The Game Awards aumenta la cantidad de jugadores en Steam?**
En la edición 2023, no se encontró un aumento estadísticamente significativo. El coeficiente de interacción del modelo base es ϕ = −0,020 (p = 0,898), es decir, un cambio de −1,94% no distinguible de cero.

**¿Ganar un premio en The Game Awards hace crecer la base de jugadores?**
Tampoco se detectó un efecto significativo para los ganadores frente a todos los controles: cambio estimado de −14,92% (p = 0,555).

**¿Qué pasa con los juegos independientes o de la categoría Games for Impact?**
Muestran variaciones descriptivas positivas después de la gala (+25,47% y +25,22% en las dos especificaciones de impacto), pero no son estadísticamente significativas (p = 0,231 y p = 0,283). No se pueden atribuir al evento.

**¿Qué método se usó?**
Diferencias en Diferencias (Dif-en-Dif) con MCO, variable dependiente en logaritmo (ln de jugadores), errores estándar agrupados por videojuego y verificación de tendencias paralelas mediante un estudio de eventos y un test de Wald (p = 0,588).

**¿Qué ventanas de tiempo se compararon?**
Una ventana pre-premiación (6 de septiembre al 6 de diciembre de 2023) y una post-premiación (8 de diciembre de 2023 al 8 de marzo de 2024).

**¿De dónde salen los datos?**
De SteamDB (conteo de jugadores en Steam). La información sobre la edición 2023 de The Game Awards proviene de Wikipedia.

**¿Los resultados son definitivos?**
No. Es un solo año (2023), mide jugadores en Steam (no ventas) y no controla rebajas ni eventos in-game. Los resultados deben leerse como evidencia preliminar.

**¿Qué es el "Awareness Ceiling"?**
Es la idea de que gran parte de la audiencia ya conoce a los juegos participantes antes de la ceremonia, por lo que el premio no genera un salto relevante de visibilidad.

---

## Cómo citar

**APA (7.ª edición):**

> Leccadito Puente, T. F. (2026). *El Game Awards Effect: Cuasiexperimento para la edición 2023* [Short paper]. GitHub. https://github.com/TizianoLP/el-game-awards-effect-2023

**BibTeX:**

```bibtex
@misc{leccadito2026gameawards,
  author       = {Leccadito Puente, Tiziano Francisco},
  title        = {El Game Awards Effect: Cuasiexperimento para la edici{\'o}n 2023},
  year         = {2026},
  month        = {12},
  howpublished = {GitHub},
  url          = {https://github.com/TizianoLP/el-game-awards-effect-2023},
  note         = {Short paper. Difference-in-differences quasi-experiment on Steam player counts}
}
```

---

**Palabras clave:** The Game Awards, videojuegos, econometría, diferencias en diferencias, Steam, SteamDB, cuasiexperimento, estudio de eventos, tendencias paralelas, cantidad de jugadores, efecto de los premios, Games for Impact, Awareness Ceiling.
 
