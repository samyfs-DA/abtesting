# **Validando hipótesis de negocio con pruebas estadísticas**

En el equipo de **marketing digital** de una empresa de ecommerce se ejecutó un **experimento A/B en la página de inicio (landing page)**, comparando dos versiones (A y B) con el objetivo de mejorar la tasa de conversión y el valor económico por usuario.

## **Experimento A/B en página de inicio**

<img width="48" height="48" src="https://img.icons8.com/clouds/100/python.png" alt="python" title="Python"/> <img width="42" height="42" src="https://img.icons8.com/color/48/pandas.png" alt="pandas" title="Pandas"/> <img width="42" height="42" src="https://img.icons8.com/color/48/numpy.png" alt="numpy" title="Numpy"/> <img width="42" height="42" src="https://img.icons8.com/color/48/matplotlib.png" alt="matplotlib" title="Matplotlib"/> <img width="42" height="42" src="https://raw.githubusercontent.com/gilbarbara/logos/refs/heads/main/logos/seaborn-icon.svg" alt="seaborn" title="Seaborn"/> <img width="42" height="42" src="https://dashboardicons.com/api/icons/external/simpleicons/scipy/brand.png" alt="scipy" title="Scipy"/> <img width="42" height="42" src="https://github.com/user-attachments/assets/6f840c17-9a9a-421b-850b-f53faa91d69f" alt="statsmodels" title="Statsmodels" />


La empresa necesita una decisión basada en datos para definir qué versión implementar, considerando la tasa de conversión, el gasto promedio y el comportamiento por canal de tráfico y tipo de usuario.

El archivo landing_experiment.csv contiene información de usuarios expuestos a dos versiones de la página de inicio (landing page) dentro del experimento A/B. Incluye región, dispositivo, fuente de tráfico, tipo de usuario, conversión y gasto.

## **Objetivo**

Explorar, validar y analizar estadísticamente el experimento A/B para identificar **diferencias significativas** entre las páginas y traducir los resultados en **recomendaciones para el negocio.**

### **🔍 Detalles y consideraciones importantes**

- **Unidad de análisis:** cada fila representa un usuario expuesto a una única versión de la página de inicio.
- La variable landing define los grupos del experimento A/B:
  - `A`: versión de control (página A)
  - `B`: versión de prueba (página B)
- `converted` es la variable objetivo principal del experimento:
  - `1` → El usuario realizó una compra
  - `0` → El usuario no convirtió
- La variable gasto solo tiene valores mayores a cero cuando `converted = 1`.
  
  Esto es importante para:
  - Filtrar correctamente al comparar gasto promedio.
  - Evitar sesgos al incluir usuarios que no convirtieron.
- Las variables `region`, `traffic_source` y `user_type` permiten analizar la conversión por segmentos y validar si existen efectos diferenciales.
- El experimento está *balanceado* entre las versiones A y B, lo que permite aplicar pruebas estadísticas con confianza.

## **🔄 Flujo general del proyecto**

Paso | Descripción
-----|--------
1 | 🔍 Explorar y validar los datos.
2 | 💰 Comparar el gasto promedio por usuario entre la página A y B.
3 | 🎯 Comparar la tasa de conversión entre la página A y B.
4 | 🌐 Revisar la relación entre la fuente de tráfico y la conversión.
5 | 👤 Revisar la relación entre el tipo de usuario y la conversión.
6 | 📈 Visualizar los resultados: Respalda tus conclusiones mediante gráficos claros.

## Ejecutar el Notebook.

Adjunto se encuentra el notebook: "Landing_Experiment.ipynb" para que sea explorado en Google Colab, para ejecutar:

¿Cómo ejecutar el notebook?
1. Da click en el logo de Open in Colab <a href="https://colab.research.google.com/github/samyfs-DA/abtesting/blob/main/Landing_Experiment.ipynb">
<img width="151" height="29" alt="image" src="https://github.com/user-attachments/assets/929c4364-5fa9-46d3-82ac-37ccb6d6ba5b" /> </a>

Los datasets ya están en este repositorio y solo debes ejecutar las celdas en orden desde la primera hasta la última (Runtime > Run all).

<img width="638" height="108" alt="image" src="https://github.com/user-attachments/assets/c9d2bf1c-32ac-42dc-a605-9a2ff20214c5" />

# **🌟 Insight Ejecutivo basado en el Experimento A/B**

## **🔍 Comparación de página (A vs B)**

**Gasto promedio por usuario que convirtió:**

Es importante aclarar que, de la muestra de 40,000 registros que se tenían originalmente al realizar el filtrado de la conversión de las páginas, se bajó a una muestra de 5,706 usuarios. Al segmentar, se obtiene un desbalance en el uso de cada landing A: 2512, B: 3194. Dado que la prueba t de Student es susceptible a valores atípicos, se trabaja con dos opciones:


- **Observación Opción topada con valor IQR**

  En esta opción se tiene un desbalance en la muestra final aplicando el tipo de IQR en las landings A: 50, B: 116.

  Para esta opción, estadísticamente No se rechazó la hipótesis nula, la cual indica que el gasto promedio de los clientes es igual en la landing A y en la landing B. es decir, no hay evidencia suficiente de una diferencia.

  **Interpretación de negocio:**

  Con base en la prueba t de Student de las muestras, no se encuentra evidencia estadística de diferencia en el gasto promedio entre las landings A y B.

  En promedio, los usuarios que convirtieron gastaron estadísticamente igual en ambas landings; sin embargo, al revisar puntualmente encontramos una diferencia en el promedio de gasto en landing A que en landing B (6.91).

  Este resultado se basa en una muestra de usuarios que realizaron una compra y no evalúa si la diferencia observada es suficiente para justificar un cambio desde la perspectiva de negocio. Este test, como se ha mencionado desde su inicio, cuenta con pocos registros, por lo que no se puede considerar la cantidad de muestras suficiente para establecer un precedente estadístico que permita determinar una tendencia.

- **Opción winsorizada percentil 99**

  En esta opción se tiene un desbalance en la muestra final aplicando la winsorización en los landings A: 2512, B: 3194.

  Para esta opción, estadísticamente se rechaza la hipótesis nula y se trabaja con la hipótesis Alternativa que nos indica que el gasto promedio de los clientes es diferente en la landing A y en la landing B. es decir, hay evidencia suficiente de una diferencia.

  **Interpretación de negocio:**

  Con base en la prueba t de Student de las muestras, se encuentra evidencia estadística de, que hay evidencia de la diferencia del gasto promedio entre las landings A y B.

  En promedio, los usuarios que convirtieron gastaron más en landing B que en landing A; estadísticamente, la diferencia es de 7.63.

  Este resultado se basa en una muestra de usuarios que realizaron una compra y no evalúa si la diferencia observada es suficiente para justificar un cambio desde la perspectiva de negocio. Este test, como se ha mencionado desde su inicio, cuenta con registros winsorizados con el fin de entender el comportamiento del gasto promedio en una muestra un poco más significativa (5,706 usuarios); sin embargo, la muestra presenta un desbalance; se observan más usuarios en landing B y esto tiende a inclinar el análisis hacia esta landing.

  **Tasa de conversión:**

  Al trabajar la tasa de conversión, estadísticamente nos indica que rechazamos la hipótesis nula y se trabaja con la hipótesis alternativa, que nos indica: La tasa de conversión es diferente entre ambas landings. Hay un factor que influye en la decisión de compra.

  **Interpretación de negocio:**

  Con base en la prueba Z para proporciones, encontramos evidencia estadística de una diferencia en la tasa de conversión entre las landings A y B.

  En particular, la landing B muestra una tasa de conversión 3.38% mayor que la landing A.

  Este resultado se basa en una muestra de usuarios y no evalúa si la magnitud de la diferencia es suficiente para justificar una decisión de negocio. Se ve una tendencia que favorece a la landing B; sin embargo, no hay que olvidar que no son proporcionales: la muestra está desbalanceada y predomina la landing B.

## **📊 Segmentación por fuente de tráfico**

Cuando se revisó la segmentación por fuente de tráfico, estadísticamente nos indica que se debe rechazar la hipótesis nula, y se considera la hipótesis alternativa que nos indica: la existencia de relación entre la variable `fuente de tráfico (traffic_source)` y `conversión (converted)`, es decir, no son independientes.

**Interpretación de negocio:**

Con base en el test chi-cuadrado de independencia encontramos evidencia estadística de que la conversión está asociada a la fuente de tráfico.

Estadísticamente, se observa la relación entre la fuente de tráfico y la conversión, en donde el tipo de fuente *orgánica* (`Organic`) muestra un 6,2% mayor en comparación con los *referidos* (`Referral`) que representan apenas un 1.3%.

Este resultado se basa en una muestra de usuarios y no implica causalidad directa ni evalúa si esta diferencia justifica decisiones diferenciadas desde una perspectiva de negocio. 

## **📊 Segmentación por tipo de usuario**

Al revisar la relación entre el tipo de usuario y la conversión, se determina estadísticamente que no se rechaza la hipótesis nula, la cual indica que no existe relación entre la variable tipo de usuario (`user_type`) y la conversión (`converted`), es decir, son independientes.

**Interpretación de negocio:**

Con base en el test chi-cuadrado de independencia, encontramos evidencia estadística de que la conversión (`converted`) no está asociada al tipo de usuario (`user_type`).

Esto se observa dado que la prueba A/B está enfocada en muestras de población que conocen con anterioridad "el producto" y lo que observamos en la tabla estadística, es que solo el 4.92% de usuarios Recurrentes está realizando la conversión, en contraste con el 9.34% de usuarios Nuevos.

Este resultado se basa en una muestra de usuarios y no implica causalidad directa ni evalúa si esta diferencia justifica decisiones diferenciadas desde una perspectiva de negocio. Si se observa una muestra donde predominan usuarios en landing B, para que la muestra sea precisa, se requiere que sean usuarios que ya conocen "el producto".

Las visualizaciones siguientes respaldan los resultados estadísticos que se revisaron.

<img width="716" height="449" alt="image" src="https://github.com/user-attachments/assets/c1c619ed-52f5-445a-9bf6-4dd60f67fc1f" /> <br>
Este gráfico muestra la cantidad de usuarios que **convirtieron y no convirtieron** según la fuente de tráfico.
Observamos que el tipo de usuario **Nuevo es de donde se concentra el mayor volumen de conversión**, mientras que el menor proviene de Recurrente.

<img width="775" height="497" alt="image" src="https://github.com/user-attachments/assets/1c58188a-2839-4d31-9852-415955c16e8e" /> <br>
Este gráfico muestra que el **volumen total** de usuarios *Recurrentes* es la mitad de usuarios *Nuevos*, y se observa que el porcentaje de conversión de ambos está muy por debajo del 10% en ambos casos.


# **💡 Recomendaciones de negocio:**

Las recomendaciones que se sugieren son las siguientes:

* Contar con una muestra que permita representar landing A y B, la muestra con la que se trabajó se encuentra desbalanceada.
* La muestra representativa con la que se trabajó mostró un mayor número de usuarios nuevos, por lo que se debe revisar si así es el comportamiento de la población.
* Revisar si el comportamiento del gasto promedio en la población es similar al de la muestra, dado que la prueba t-test es susceptible a los outliers y, al toparla con IQR, los valores a considerar quedan muy reducidos y, con la gráfica de histograma, se observa que la desviación es considerable, y esto, estadísticamente, podría realizar un cambio en la toma de la hipótesis.

