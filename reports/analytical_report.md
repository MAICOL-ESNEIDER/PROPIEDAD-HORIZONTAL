---
title: "Distribución de la propiedad horizontal en las comunas de Medellín"
---

<div class="portada">

# Distribución de la propiedad horizontal en las comunas de Medellín

**Informe analítico**

Análisis descriptivo con datos catastrales de 2021

&nbsp;

**Aprendiz:** Maicol Esneider Posada Callejas

**Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)

**Ficha:** 3223873

**Instructor:** Carlos Navia

**Servicio Nacional de Aprendizaje (SENA)**

3 de diciembre de 2026

**Repositorio:** https://github.com/MAICOL-ESNEIDER/PROPIEDAD-HORIZONTAL

</div>

<div class="salto"></div>

## 1. Resumen ejecutivo

Este informe responde en qué comunas de Medellín se concentran las viviendas en propiedad horizontal y qué proporción representan en cada una, para decidir dónde enfocar primero Domux, un software de administración de propiedades horizontales. Se analizaron 575.614 viviendas de las 16 comunas del Catastro de Medellín de 2021.

El 75,2 % de las viviendas (432.859) está en propiedad horizontal. La proporción dentro de cada comuna va de 97,1 % en El Poblado a 39,0 % en Popular. En número de viviendas, Belén (12,9 %) y El Poblado (11,2 %) son las comunas que más aportan al total de la ciudad. Los conjuntos y edificios grandes, de más de 20 viviendas, son el 30,3 % y se concentran en El Poblado (85,2 %), La Candelaria (57,3 %), Belén (46,2 %) y Robledo (40,9 %).

Se recomienda priorizar las comunas según tres criterios: porcentaje de propiedad horizontal, número de viviendas y presencia de conjuntos grandes. El Poblado es la única que queda entre las cuatro primeras en los tres. Los resultados describen solo 2021 y no indican qué propiedades tienen administración.

## 2. Contexto y pregunta analítica

**Contexto.** Domux es un software de administración de propiedades horizontales (conjuntos residenciales y edificios de apartamentos) que se desarrolla como proyecto de grado. Antes de buscar los primeros clientes conviene saber en qué zonas de la ciudad hay más viviendas de este tipo.

**Pregunta analítica.** ¿En qué comunas de Medellín se concentran los predios habitacionales en propiedad horizontal y qué proporción representan frente al total de predios habitacionales de cada comuna?

**Tipo de análisis.** Descriptivo: se describe cómo se distribuyen los datos de 2021, sin buscar causas ni hacer predicciones.

**Subpreguntas.** Cada una complementa la pregunta principal y se responde solo con las columnas del dataset.

| N.º | Subpregunta | Decisión de Domux que ayuda a tomar |
|---|---|---|
| 1 | ¿Qué porcentaje de las viviendas de cada comuna está en propiedad horizontal? | En qué comunas es más probable encontrar propiedad horizontal |
| 2 | ¿Cuánto pesa cada comuna en el total de viviendas en propiedad horizontal de la ciudad? | Dónde hay más viviendas en total |
| 3 | ¿Qué porcentaje de las viviendas de cada comuna está en conjuntos o edificios grandes (más de 20 viviendas en propiedad horizontal)? | Qué comunas dejar para después aunque tengan mucha propiedad horizontal |
| 4 | ¿Cómo cambia el porcentaje de propiedad horizontal según el estrato dentro de cada comuna? | En qué zona de una comuna buscar un primer conjunto |
| 5 | ¿Cómo se compara el avalúo entre estratos y entre viviendas dentro y fuera de propiedad horizontal? | Qué tan distintas son las viviendas de ambos grupos |

## 3. Datos

**Fuente.** Información Predios e Información Lotes de MEData, el portal de datos abiertos de la Alcaldía de Medellín (Alcaldía de Medellín, 2021a, 2021b). Los dos archivos se unen por el código `cbml`, que identifica cada lote.

**Dataset analizado.** `data/processed/residential_properties.parquet`: una fila por vivienda, con 575.614 filas y 25 columnas, de las 16 comunas de la ciudad. El diccionario completo está en `data/processed/data_dictionary.csv`.

**Variables usadas.**

| Variable | Tipo | Descripción |
|---|---|---|
| `comuna` | Cualitativa nominal | Comuna de Medellín (16 categorías) |
| `estrato` | Cualitativa ordinal | Estrato socioeconómico de 1 a 6 (3 valores nulos) |
| `en_ph` | Booleana | La vivienda está en propiedad horizontal |
| `en_ph_grande` | Booleana | La vivienda está en un lote con más de 20 viviendas en propiedad horizontal |
| `por_des` | Cuantitativa continua (%) | Porcentaje que ocupa el predio dentro de su lote |
| `avaluo_total` | Cuantitativa continua (pesos) | Avalúo catastral de la vivienda |
| `area_lote`, `area_construida` | Cuantitativas continuas (m²) | Áreas del lote (la unidad está por confirmar en el diccionario) |
| `num_pisos`, `viviendas_ph_lote` | Cuantitativas discretas | Pisos del lote y viviendas en propiedad horizontal del lote |

**Calidad y preparación.** Los datos se limpiaron en el diagnóstico de calidad y en la preparación previa (`notebooks/data_quality.ipynb` y `notebooks/data_preparation.ipynb`). Una vivienda se considera en propiedad horizontal cuando su porcentaje dentro del lote (`por_des`) es menor que 100. Entre los problemas conocidos están 3 viviendas sin estrato, un avalúo con valores extremos (máximo de 53.278 millones de pesos) y que las variables de área, pisos y viviendas del lote se repiten en cada vivienda del mismo lote.

## 4. Metodología

1. **Carga y validación.** Se cargó el dataset procesado y se verificó con `assert` que coincide con el diccionario de datos (tamaño, columnas y tipos).
2. **Análisis univariado.** Se resumieron las variables una por una: media, mediana, desviación estándar, cuartiles y rango para las cuantitativas, y frecuencias absolutas y relativas para las cualitativas. Las variables del lote se describieron con una sola fila por lote (`df.drop_duplicates("cbml")`, 224.379 lotes), para que los lotes con muchas viviendas no pesen más de lo debido.
3. **Análisis bivariado y por segmentos.** Se compararon las variables por comuna y por estrato con tablas agrupadas, un mapa de calor y un diagrama de cajas.
4. **Decisiones metodológicas.** Se usó escala logarítmica en el avalúo por su fuerte asimetría y no se eliminaron los valores extremos. En el mapa de calor se ocultaron las combinaciones comuna-estrato con menos de 30 viviendas, porque con tan pocos datos el porcentaje puede engañar, y se excluyeron las 3 viviendas sin estrato.
5. **Herramientas.** Python con pandas (McKinney, 2010), matplotlib (Hunter, 2007) y seaborn (Waskom, 2021), en un notebook de Jupyter. El código está en `notebooks/analytical_report.ipynb` y las figuras en `reports/figures/`.

**Uso de inteligencia artificial.** Se usó Claude (Anthropic, 2026) como asistente para plantear las subpreguntas, escribir el código del notebook, redactar las interpretaciones y este informe. En el análisis univariado también se usó Microsoft Copilot (Microsoft, 2026) para redactar las interpretaciones. Todo el código se ejecutó, las cifras se compararon con las tablas del notebook y las referencias se comprobaron. Los prompts usados están registrados en `prompts.md`.

## 5. Resultados

### 5.1 Análisis univariado

Los avalúos están muy sesgados: la media (104.354.778 pesos) es casi el doble de la mediana (53.072.000 pesos), por eso se usó escala logarítmica y las comparaciones se hacen con medianas.

**Tabla 1.** Resumen de variables cuantitativas

| Variable | Base | Media | Mediana | Desv. estándar | Mín. | Máx. |
|---|---|---|---|---|---|---|
| `por_des` (%) | Viviendas | 38,11 | 25,87 | 39,16 | 0 | 100 |
| `avaluo_total` (millones de pesos) | Viviendas | 104,4 | 53,1 | 224,8 | 0,16 | 53.277,9 |
| `area_lote` (m²) | Lotes | 194,59 | 94 | 1.938,22 | 1 | 478.253 |
| `area_construida` (m²) | Lotes | 304,20 | 160 | 1.444,72 | 0 | 92.168 |
| `num_pisos` | Lotes | 2,58 | 2 | 1,71 | 0 | 39 |
| `viviendas_ph_lote` | Lotes | 1,93 | 0 | 12,13 | 0 | 1.179 |

*Nota.* Base de viviendas: 575.614. Base de lotes: 224.379 (`area_lote` tiene 42 nulos). El avalúo se muestra en millones de pesos.

![Figura 1. Distribución del avalúo total de las viviendas en escala logarítmica](figures/fig01_avaluo_histogram_log.png)

La Figura 1 muestra una forma de campana sobre el eje logarítmico, con viviendas desde cerca de 100.000 pesos hasta más de 10.000 millones. La mayoría de los lotes tiene entre 1 y 4 pisos y el 63 % no tiene viviendas en propiedad horizontal, según `viviendas_ph_lote`. Entre las variables cualitativas, el estrato 3 es el más frecuente (30,8 %) y el estrato 6 el menos (7,0 %), y la comuna con más viviendas es Belén (65.730, 11,4 %) y la de menos Guayabal (16.983, 3,0 %).

### 5.2 Propiedad horizontal por comuna

![Figura 2. Porcentaje de viviendas en propiedad horizontal por comuna](figures/fig02_ph_share_by_comuna_bar.png)

La Figura 2 responde directamente la pregunta: El Poblado (97,1 %) y Laureles (90,4 %) tienen la mayor proporción y Popular (39,0 %) la menor. Ocho comunas superan el promedio de la ciudad (75,2 %) y ocho quedan por debajo.

![Figura 3. Participación de cada comuna en el total de viviendas en propiedad horizontal de Medellín](figures/fig03_ph_participation_by_comuna_bar.png)

La Figura 3 muestra el peso de cada comuna en la ciudad. Belén aporta 55.701 viviendas (12,9 % del total de 432.859) y El Poblado 48.402 (11,2 %). Las ocho comunas con más peso suman el 68,0 %.

### 5.3 Conjuntos y edificios grandes

![Figura 4. Porcentaje de viviendas en conjuntos o edificios grandes por comuna](figures/fig04_large_ph_share_by_comuna_bar.png)

En la Figura 4, El Poblado (85,2 %), La Candelaria (57,3 %), Belén (46,2 %) y Robledo (40,9 %) son las que más viviendas tienen en lotes de más de 20 viviendas. Siete comunas superan el promedio de la ciudad (30,3 %), y Manrique y Popular tienen solo 1,4 %.

### 5.4 Estrato y avalúo

![Figura 5. Porcentaje de viviendas en propiedad horizontal por comuna y estrato](figures/fig05_ph_share_comuna_estrato_heatmap.png)

En la Figura 5, el porcentaje cambia mucho entre estratos de una misma comuna: en El Poblado es 33 % en el estrato 2 y 98 % en los estratos 5 y 6, y en Manrique es 18 % en el estrato 1 y 72 % en el estrato 3. Se ocultaron 31 de las 96 combinaciones (17 sin viviendas y 14 con menos de 30).

![Figura 6. Avalúo total por estrato según propiedad horizontal](figures/fig06_avaluo_by_estrato_ph_boxplot.png)

En la Figura 6, la mediana del avalúo sube con el estrato dentro y fuera de propiedad horizontal. Entre los estratos 2 y 6 la mediana es mayor fuera de propiedad horizontal y en el estrato 1 son similares. Sin embargo, la mediana global es mayor en propiedad horizontal (58,0 frente a 40,7 millones de pesos). Esto puede ocurrir porque la mediana global mezcla todos los estratos, y el mapa de calor muestra porcentajes altos de propiedad horizontal en los estratos 4, 5 y 6 de varias comunas. Con estos resultados no se puede comprobar que esa sea la causa.

## 6. Respuesta a la pregunta y hallazgos

**Respuesta.** La propiedad horizontal es la forma más común de vivienda en Medellín: 432.859 viviendas, el 75,2 % del total. Su proporción dentro de cada comuna va de 97,1 % en El Poblado a 39,0 % en Popular. En número de viviendas se concentra sobre todo en Belén, El Poblado, Robledo y Laureles. Los conjuntos o edificios grandes se concentran en El Poblado, La Candelaria, Belén y Robledo.

**Hallazgos**

1. **La propiedad horizontal es la mayoría de las viviendas.** 432.859 viviendas (75,2 %) (Figura 2).
2. **El porcentaje dentro de cada comuna varía mucho.** De 97,1 % (El Poblado) a 39,0 % (Popular): 8 comunas por encima del promedio y 8 por debajo (Figura 2).
3. **El peso en la ciudad no sigue el mismo orden que el porcentaje.** Belén es la que más viviendas aporta (12,9 %) pero es la quinta en porcentaje (84,7 %); El Poblado es la primera en porcentaje y la segunda en peso (11,2 %). Las 8 comunas con más peso suman el 68,0 % (Figura 3).
4. **Los conjuntos y edificios grandes están concentrados en pocas comunas.** Tener mucha propiedad horizontal no implica tener muchos conjuntos grandes: Castilla tiene 79,7 % en propiedad horizontal pero solo 6,1 % en conjuntos grandes (Figuras 2 y 4).
5. **Dentro de una misma comuna el porcentaje cambia con el estrato, y la mediana del avalúo sube con el estrato** (Figuras 5 y 6).

## 7. Recomendaciones para Domux

1. **Empezar a explorar por las comunas con mayor porcentaje de propiedad horizontal.** Se apoya en el hallazgo 2: El Poblado, Laureles, La América, La Candelaria y Belén superan el 84 %. *Decisión que ayuda a tomar:* en qué comunas es más probable que una vivienda esté en propiedad horizontal.
2. **Priorizar también por volumen de viviendas.** Se apoya en el hallazgo 3: Belén, El Poblado, Robledo y Laureles suman 41,7 % de las viviendas en propiedad horizontal de la ciudad. *Decisión que ayuda a tomar:* dónde hay más viviendas en total. Se diferencia de la recomendación 1 en que, por porcentaje, Belén es la quinta y Robledo la octava, mientras que, por volumen, Belén es la primera y Robledo la tercera; La Candelaria es cuarta por porcentaje pero octava por volumen.
3. **Usar el indicador de conjuntos o edificios grandes como filtro principal, porque Domux sirve sobre todo a conjuntos y edificios con administración.** Se apoya en el hallazgo 4: El Poblado, La Candelaria, Belén y Robledo tienen el mayor porcentaje. *Decisión que ayuda a tomar:* qué comunas dejar para después aunque tengan mucha propiedad horizontal (Castilla, Manrique y Popular). *Supuesto:* que los lotes de más de 20 viviendas son los que tienen administración; los datos no lo confirman.
4. **Mirar el estrato antes de escoger una zona dentro de la comuna.** Se apoya en el hallazgo 5. *Decisión que ayuda a tomar:* en qué zona de una comuna buscar el primer conjunto para una prueba. Solo sirve para las combinaciones que aparecen en el mapa de calor.

Al comparar las tres medidas, El Poblado es la única comuna entre las cuatro primeras en porcentaje de propiedad horizontal, en peso y en conjuntos grandes. Belén y Robledo están entre las cuatro primeras en peso y en conjuntos grandes, pero no en porcentaje.

## 8. Limitaciones y próximos pasos

**Limitaciones**

- Solo hay datos de 2021: no se puede ver si la propiedad horizontal crece o disminuye.
- No se sabe cuáles de esas propiedades tienen administración ni cuántos clientes podría tener Domux.
- 3 viviendas no tienen estrato y 31 de las 96 combinaciones comuna-estrato quedaron ocultas por tener muy pocos datos.
- El avalúo tiene valores extremos; por eso se usaron medianas y escala logarítmica.
- Los datos de área y número de pisos son del lote y se repiten en cada vivienda; por eso se describen con una fila por lote.
- El corte de «más de 20 viviendas» es una definición propia del proyecto, y la propiedad horizontal se estima con el porcentaje dentro del lote porque los datos no la marcan directamente.

**Próximos pasos**

1. Conseguir un dato que indique qué conjuntos o edificios tienen administración y compararlo con estos resultados.
2. Repetir el análisis con otro año del catastro, si está disponible, para ver la evolución.
3. Probar otros cortes distintos de 20 viviendas para ver si las comunas prioritarias cambian.
4. Probar Domux con un conjunto real de una de las comunas prioritarias y revisar si lo observado en los datos se confirma.

## 9. Referencias

Alcaldía de Medellín. (2021a). *Información Predios* [Conjunto de datos]. MEData. https://medata.gov.co/node/16594

Alcaldía de Medellín. (2021b). *Información Lotes* [Conjunto de datos]. MEData. https://medata.gov.co/node/16593

Anthropic. (2026). *Claude* (Claude Sonnet 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56-61). https://doi.org/10.25080/Majora-92bf1922-00a

Microsoft. (2026). *Copilot* [Modelo de lenguaje de gran tamaño]. https://copilot.microsoft.com

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021

## 10. Anexos

- Notebook con todo el análisis: `notebooks/analytical_report.ipynb`.
- Bitácora de prompts y reflexión sobre el uso de la IA: `prompts.md`.
- Diccionario de datos: `data/processed/data_dictionary.csv`.
- Figuras del informe: `reports/figures/`.
