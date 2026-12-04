# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Maicol Esneider Posada Callejas |
| Ficha | 3223873 |
| Nombre del proyecto | Distribución de la propiedad horizontal en las comunas de Medellín |
| Pregunta analítica | ¿En qué comunas de Medellín se concentran los predios habitacionales en propiedad horizontal y qué proporción representan frente al total de predios habitacionales de cada comuna? |
| URL del repositorio | https://github.com/MAICOL-ESNEIDER/PROPIEDAD-HORIZONTAL |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Claude Sonnet 5.5, de Anthropic); Microsoft Copilot (versión por confirmar) |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre `` ``` ``: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text

Pega aquí el prompt completo, tal como lo escribiste.

```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado, restricciones, formato de salida (tabla de 4 columnas) y autoverificación («antes de entregar la tabla, revisa que…») |
| Objetivo del prompt | Dividir la pregunta analítica en subpreguntas medibles con las columnas de mi dataset procesado |
| Evidencia del resultado | Subpreguntas de la sección «Contexto y pregunta analítica» del informe y del notebook `notebooks/analytical_report.ipynb` (commit `f03de1e`, `docs: add analytical report`) |

```text
Actúa como un analista de datos senior que está guiando a un aprendiz de ciencia de datos.

Estoy desarrollando un proyecto de análisis descriptivo sobre la propiedad horizontal en Medellín utilizando datos catastrales de 2021.

Mi pregunta principal de investigación es:

¿En qué comunas de Medellín se concentran los predios habitacionales en propiedad horizontal y qué proporción representan frente al total de predios habitacionales de cada comuna?

Dispongo de un dataset procesado con 575.614 registros, donde cada fila representa una vivienda. Las únicas columnas disponibles para este análisis son:

* `cod_comuna`

* `comuna`

* `barrio`

* `cbml` (identificador del lote)

* `estrato`

* `por_des`

* `en_ph`

* `viviendas_ph_lote`

* `en_ph_grande`

* `area_lote`

* `area_construida`

* `num_pisos`

* `avaluo_total`

Necesito que propongas entre 3 y 5 subpreguntas analíticas que complementen y ayuden a responder la pregunta principal.

Las subpreguntas deben:

* Poder responderse únicamente con las columnas disponibles.

* Ser coherentes con un análisis descriptivo.

* Aportar información relevante sobre la distribución y características de la propiedad horizontal en Medellín.

* No utilizar información de otros años ni variables que no aparecen en la lista.

* No proponer análisis causales, predictivos o inferenciales.

Para cada subpregunta, indica:

1. La subpregunta.

2. Las columnas necesarias para responderla.

3. La operación de Pandas más adecuada (por ejemplo: `groupby()`, `value_counts()`, `agg()`, tablas de frecuencia o cálculo de proporciones).

4. El tipo de gráfico más apropiado según las variables involucradas.

Entrega la respuesta en una tabla con las siguientes columnas:

| Subpregunta | Columnas utilizadas | Operación de Pandas sugerida | Gráfico recomendado |

Antes de entregar la tabla, revisa que cada subpregunta contribuya de forma directa o complementaria a responder la pregunta principal sobre la concentración de la propiedad horizontal por comuna.
```

**Verificación y ajustes:** ejecuté cada operación sugerida sobre `residential_properties.parquet` y todas corren con las columnas indicadas. Contrasté los resultados con el README de la EV07 (Popular 39,0 % y Belén 12,9 % de la propiedad horizontal de la ciudad, avalúo mediano de 40,7 millones en vivienda sin propiedad horizontal frente a 58,0 millones en propiedad horizontal). Ajusté dos cosas: `estrato` tiene 3 valores nulos que hay que excluir en la subpregunta 4, y `avaluo_total` tiene valores extremos (máximo de 53.278 millones), así que el boxplot de la subpregunta 5 se hace con escala logarítmica. Los gráficos coinciden con la tabla de relación entre variables y gráficas de la EV08.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Refinamiento iterativo, autoverificación o crítica, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Corregir la tabla de subpreguntas con los resultados reales del análisis y dejar exactamente 5 subpreguntas defendibles |
| Evidencia del resultado | Subpreguntas finales de la sección «Contexto y pregunta analítica» del informe y del notebook `notebooks/analytical_report.ipynb` (commit `f03de1e`, `docs: add analytical report`) |

```text
Gracias por la tabla. Ahora necesito que la revises y la ajustes utilizando los datos reales que obtuve al ejecutar el análisis en mi notebook.

Datos reales encontrados

* La comuna Popular tiene la proporción más baja de propiedad horizontal (39,0 %).

* La variable estrato presenta 3 valores nulos.

* La variable avaluo_total tiene un valor máximo de 53.278 millones de pesos, muy superior a la mediana, lo que sugiere la presencia de valores extremos.

   * Mediana sin propiedad horizontal: 40,7 millones de pesos.

   * Mediana con propiedad horizontal: 58,0 millones de pesos.

* Solo dispongo de información correspondiente al año 2021; no existen datos de múltiples años para realizar análisis temporales.

Lo que necesito

Revisa críticamente la tabla que propusiste y valida si cada subpregunta realmente puede responderse con estos datos. Si alguna no se sostiene, resulta débil metodológicamente o requiere ajustes debido a los valores nulos, la presencia de valores extremos o la falta de información histórica, modifícala o reemplázala.

Entrégame la versión final con:

* Exactamente 5 subpreguntas.

* El mismo formato de 4 columnas que utilizaste originalmente.

* Una columna adicional llamada "Qué decisión de Domux ayuda a tomar".

* Subpreguntas realistas, defendibles académicamente y alineadas con los datos disponibles.

* Una breve justificación cuando hayas tenido que corregir o reemplazar alguna subpregunta de la versión original.

Antes de mostrar la tabla final, indícame qué cambios realizaste y por qué.
```

**Verificación y ajustes:** antes de aceptar la tabla corregida comprobé con código dos cosas que la IA señaló. (1) Al separar el avalúo mediano por estrato, la vivienda sin propiedad horizontal vale más que la que sí está en propiedad horizontal en los estratos 2 a 6 (por ejemplo, estrato 5: 449,3 frente a 174,1 millones); la diferencia global (40,7 frente a 58,0 millones) aparece porque la propiedad horizontal se concentra en estratos altos. Por eso la subpregunta 5 se compara dentro de cada estrato. (2) En la combinación comuna por estrato, 17 de 96 celdas están vacías y 14 tienen menos de 30 viviendas, así que el mapa de calor debe ocultar las celdas con menos de 30. Además, el 9,5 % de las viviendas son atípicas según el rango intercuartílico: no se eliminan, se usan medianas y escala logarítmica.

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado, delimitadores, few-shot (una fila de ejemplo), formato de salida, restricciones, autoverificación (lista de revisión final) |
| Objetivo del prompt | Obtener el diccionario de datos de las 25 columnas con descripción, tipo en Pandas, tipo de variable estadística y unidad |
| Evidencia del resultado | `data/processed/data_dictionary.csv` (commit `6675f5e`) y la sección «Datos» del informe (commit `f03de1e`) |

```text
Eres un analista de datos encargado de documentar datasets para un equipo de trabajo.

Necesito que construyas el diccionario de datos de mi dataset de viviendas de Medellín correspondiente al Catastro 2021, que contiene 575.614 registros.

Estas son las columnas del dataset junto con sus tipos de datos en Pandas:

Columnas del dataset

cod_comuna (int8), cod_barrio (int8), manzana (int16), lote (int16), cbml (str),

matricula (str), por_des (float64), estrato (Int8), urbanizacion (string),

uso_predial (int8), zona (category), comuna (string), barrio (string),

avaluo_total (float64), tipo_territorio (str), es_vivienda (bool),

en_ph (bool), viviendas_ph_lote (int64), en_ph_grande (bool),

area_lote (float64), area_construida (float64), num_pisos (int16),

zona_geo (string), pisos_incoherentes (bool), num_pisos_valido (float64)

Formato requerido

Debes generar una tabla con una fila por cada variable y las siguientes columnas:

| variable | descripción | tipo en Pandas | tipo de variable estadística | unidad |

Ejemplo:

variable	descripción	tipo en Pandas	tipo de variable estadística	unidad

estrato	Estrato socioeconómico del predio, de 1 a 6	Int8	cualitativa ordinal	nivel (1 a 6)

Reglas importantes

Completa el diccionario para todas las columnas de la lista, sin omitir ninguna.

Utiliza exclusivamente una de estas categorías para el campo tipo de variable estadística:

cualitativa nominal

cualitativa ordinal

cuantitativa discreta

cuantitativa continua

Si el significado, interpretación o unidad de una variable no puede determinarse con suficiente certeza a partir del nombre de la columna, escribe "por confirmar" en la descripción y/o unidad según corresponda.

No inventes definiciones ni supongas significados que no estén razonablemente sustentados por el nombre de la variable.

Mantén descripciones breves, precisas y orientadas a documentación técnica.

Verificación final

Antes de entregar la tabla, revisa que:

Estén documentadas las 25 columnas.

Ninguna variable tenga un tipo estadístico fuera de las cuatro categorías permitidas.

Las variables booleanas estén clasificadas correctamente.

Los campos con significado incierto estén marcados como "por confirmar" en lugar de recibir una explicación inventada.

La tabla final quede lista para incluirse directamente en un informe académico o técnico.
```

**Verificación y ajustes:** comprobé con código que las 25 columnas del diccionario son exactamente las del archivo `residential_properties.parquet`, en el mismo orden, y que el tipo en Pandas coincide con el real. Contrasté las descripciones con los diccionarios oficiales de MEData (`data/raw/Informacion_Predios.json` e `Informacion_Lotes.json`). Ajustes: (1) `zona` es el indicador urbano o rural (valores U y R), no la «zona homogénea física» de la tabla de Lotes. (2) `uso_predial`, `es_vivienda` y `tipo_territorio` tienen un solo valor en este dataset (1, verdadero y «comuna»), así que no sirven para comparar. (3) La fuente no dice las unidades de `area_lote`, `area_construida` ni `avaluo_total`; las dejé como m² y pesos «por confirmar». (4) `area_construida`, `num_pisos` y `zona_geo` son datos del lote que se repiten en cada vivienda, por lo que no se pueden sumar entre viviendas. (5) `urbanizacion` está vacía en el 71,9 % de los registros. (6) Las 5 columnas booleanas quedaron como cualitativa nominal y `num_pisos_valido` como discreta, aunque sea decimal por los nulos.

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones, paso a paso (explicación después de cada celda) |
| Objetivo del prompt | Obtener las celdas que cargan el dataset procesado con ruta relativa y lo validan contra el diccionario de datos |
| Evidencia del resultado | Celdas 1 a 5 de «Momento 3» en `notebooks/analytical_report.ipynb`, commit `83ddddb` (`feat: add data dictionary and load processed data`) |

```text
Contexto

Actúa como un instructor de Python especializado en ciencia de datos que está guiando a un aprendiz principiante.

Estoy creando el notebook `notebooks/analytical_report.ipynb` y necesito escribir las primeras celdas para validar que el dataset procesado coincide con el diccionario de datos del proyecto.

Un notebook de Jupyter ejecuta el código por celdas, por lo que quiero que me entregues la solución organizada exactamente de esa manera.

Estructura del proyecto

* Notebook: `notebooks/analytical_report.ipynb`

* Dataset procesado: `data/processed/residential_properties.parquet`

* Diccionario de datos: `data/processed/data_dictionary.csv`

Las rutas son relativas al proyecto.

Información del dataset

* 575.614 filas

* 25 columnas

El archivo `data_dictionary.csv` contiene las columnas:

* `variable`

* `descripcion`

* `tipo_pandas`

* `tipo_variable_estadistica`

* `unidad`

Lo que necesito

Entrégame el contenido de las primeras celdas del notebook, separadas claramente y listas para copiar y pegar.

Las celdas deben:

1. Importar `pandas`, `matplotlib` y `seaborn`.

2. Cargar el archivo Parquet utilizando una ruta relativa que funcione correctamente al ejecutar el notebook desde la carpeta `notebooks/`.

3. Mostrar:

   * `shape`

   * `dtypes`

   * `info()`

4. Cargar el diccionario de datos.

5. Verificar mediante `assert` que:

   * Las columnas del dataset son exactamente las mismas que aparecen en el diccionario.

   * Los tipos de datos del dataset coinciden con los definidos en el diccionario.

6. Mostrar un mensaje de éxito cuando todas las verificaciones pasen correctamente.

Requisitos de explicación

Después de cada celda, agrega una explicación sencilla para un aprendiz principiante indicando:

* Qué hace la celda.

* Por qué es importante.

* Qué resultado debería esperarse al ejecutarla.

* Qué problema ayudaría a detectar si algo estuviera mal.

Restricciones

* Usa únicamente `pandas`, `matplotlib` y `seaborn`.

* No utilices librerías adicionales.

* No utilices funciones inexistentes o experimentales; todo el código debe estar respaldado por la documentación oficial de pandas.

* Evita bucles `for` innecesarios cuando exista una alternativa más simple con pandas.

* Utiliza buenas prácticas de ciencia de datos y código legible.

* Incluye comentarios breves en cada línea importante para facilitar el aprendizaje.

* El resultado final debe parecer el material de una guía didáctica para alguien que está aprendiendo análisis de datos con Python y Jupyter Notebook.

Formato de salida

Organiza la respuesta de esta forma:

Plain Text

Celda 1

[código]

 

Explicación:

...

 

Celda 2

[código]

 

Explicación:

...

 

Celda 3

[código]

 

Explicación:

...

Y continúa así hasta completar todas las celdas necesarias para la validación inicial del dataset.
```

**Verificación y ajustes:** ejecuté el notebook completo desde cero y las 5 celdas corren sin errores: `shape` es (575614, 25) y el diccionario tiene 25 filas. Comprobé que las funciones usadas existen en la documentación oficial de pandas (`read_parquet`, `read_csv`, `DataFrame.dtypes`, `DataFrame.info`, `Series.astype`, `Series.map`, `DataFrame.set_index`). Hice una prueba negativa: al cambiarle a propósito el tipo de `estrato` en el diccionario, el `assert` lo detecta. Ajustes: (1) según la versión de pandas, el texto aparece como `str`, `string` u `object`, así que la comparación de tipos los trata como el mismo tipo «texto»; sin eso el `assert` falla por una diferencia que no es un error. (2) Usé rutas relativas con `..` porque el notebook se ejecuta desde `notebooks/`. (3) Agregué `matplotlib` y `seaborn` a `requirements.txt`.

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado, delimitación por secciones, formato de salida, restricciones, descomposición (cuatro bloques de trabajo) y paso a paso (explicación después de cada celda) |
| Objetivo del prompt | Obtener las celdas del análisis univariado: resumen estadístico de las variables cuantitativas, histogramas, frecuencias de las cualitativas y gráficos de barras |
| Evidencia del resultado | Celdas 6 a 18 de «Momento 4» en `notebooks/analytical_report.ipynb`, commit `f11dba5` (`feat: add univariate analysis`) |

```text
Actúa como un analista de datos senior que está guiando a un aprendiz principiante en la elaboración de un informe analítico en Jupyter Notebook.

Estoy continuando el notebook notebooks/analytical_report.ipynb. Ya cargué el DataFrame df, validé que coincide con el diccionario de datos y confirmé que contiene 575.614 registros y 25 variables.

Ahora necesito desarrollar la sección de análisis univariado (estudio de una variable a la vez).

Contexto del dataset

Variables cuantitativas relevantes

por_des → variable continua (%).

avaluo_total → variable continua (pesos colombianos).

area_lote → variable continua (m²).

area_construida → variable continua (m²).

num_pisos → variable discreta.

viviendas_ph_lote → variable discreta.

Variables cualitativas relevantes

comuna → cualitativa nominal.

estrato → cualitativa ordinal (presenta 3 valores nulos).

en_ph → booleana.

en_ph_grande → booleana.

Consideración metodológica importante

Las variables:

area_lote

area_construida

num_pisos

viviendas_ph_lote

son atributos del lote, no de cada vivienda individual. Como esos valores se repiten para todas las viviendas pertenecientes al mismo lote, su descripción estadística debe realizarse usando una sola observación por lote:

Python

df_lotes = df.drop_duplicates("cbml")

Valores extremos

La variable avaluo_total contiene valores atípicos importantes:

Máximo: 53.278 millones de pesos.

Por tanto, quiero que los gráficos utilicen una visualización adecuada para distribuciones muy sesgadas (por ejemplo, escala logarítmica cuando corresponda).

Lo que necesito

Genera las siguientes secciones del notebook en celdas separadas, listas para copiar y pegar.

Antes de cada bloque de código incluye un encabezado de Markdown apropiado.

1. Resumen estadístico de variables cuantitativas

Construye una única tabla que incluya para cada variable:

cantidad de observaciones

media

mediana

desviación estándar

mínimo

primer cuartil (Q1)

tercer cuartil (Q3)

máximo

rango

Utiliza describe() complementado con métodos de pandas cuando sea necesario.

Ten en cuenta que:

por_des y avaluo_total deben analizarse usando df.

area_lote, area_construida, num_pisos y viviendas_ph_lote deben analizarse usando df_lotes.

2. Distribuciones de variables cuantitativas

Genera una celda independiente para cada variable cuantitativa.

Cada gráfico debe incluir:

histograma

título descriptivo

nombre del eje X

nombre del eje Y

unidad correspondiente

Cuando exista fuerte asimetría o valores extremos, utiliza una escala logarítmica adecuada y documenta la decisión mediante un comentario breve en el código.

No interpretes todavía los resultados.

3. Frecuencias de variables cualitativas

Para cada variable cualitativa:

frecuencia absoluta con value_counts()

frecuencia relativa con value_counts(normalize=True)

Presenta ambos resultados juntos en un DataFrame claramente etiquetado.

Incluye los valores nulos cuando corresponda.

4. Gráficos de variables cualitativas

Genera una celda independiente para cada variable cualitativa.

Utiliza gráficos de barras mostrando:

categoría

frecuencia

Incluye:

título descriptivo

etiquetas de ejes

tamaño de figura adecuado para buena legibilidad

No interpretes los resultados todavía.

Explicación requerida

Después de cada celda agrega una explicación breve para un aprendiz principiante indicando:

qué hace la celda;

por qué se realiza ese análisis;

por qué se usa df o df_lotes según corresponda;

qué resultado se espera observar.

Restricciones

Utiliza únicamente:

pandas

matplotlib

seaborn

No utilices librerías adicionales.

No utilices funciones inexistentes o experimentales.

Evita bucles for cuando no aporten claridad.

Usa únicamente funciones documentadas oficialmente en pandas, matplotlib y seaborn.

No guardes figuras en archivos.

No realices interpretaciones estadísticas todavía.

El resultado debe estar organizado como material didáctico para un estudiante que está aprendiendo análisis exploratorio de datos en Jupyter Notebook.

Formato esperado

Plain Text

Markdown

 

Celda de código

 

Explicación

 

Markdown

 

Celda de código

 

Explicación

Y continúa así hasta completar toda la sección de análisis univariado.
```

**Verificación y ajustes:** Ejecuté todas las celdas desde cero sin errores. Comprobé que las frecuencias de `comuna`, `estrato`, `en_ph` y `en_ph_grande` suman 575.614 viviendas y que las frecuencias relativas suman 1. También comprobé que `df_lotes` tiene 224.379 lotes y que `area_lote` tiene 42 nulos (por eso aparecen 224.337 observaciones). Ajustes que hubo que hacer sobre el primer resultado: (1) `area_construida` tiene 1.543 lotes con valor 0 y el logaritmo de 0 no existe, así que para ese histograma se excluyen esos lotes y el título lo avisa; (2) `num_pisos` y `viviendas_ph_lote` también tienen ceros (en `viviendas_ph_lote` son la mayoría), por lo que la escala logarítmica se aplicó al eje Y y no al X; (3) la tabla resumen salía en notación científica y se cambió a 2 decimales con separador de miles; (4) la frecuencia relativa de los 3 nulos de `estrato` se redondeaba a 0 y se subió a 6 decimales. Como pedía el prompt, todavía no se interpretó ningún resultado.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Microsoft Copilot (versión por confirmar) |
| Técnica(s) de prompting | Rol implícito, contexto estructurado con delimitadores (###), formato de salida y restricciones; además se pidió a la herramienta que redactara el prompt de forma más natural |
| Objetivo del prompt | Obtener la interpretación en Markdown de cada resultado univariado usando solo los resultados reales |
| Evidencia del resultado | Respuesta de Copilot que no cumplió lo pedido (no hay cambios en el repositorio por este prompt) |

```text
Gracias por las celdas del análisis univariado. Ya las ejecuté y estos son los resultados reales. Quiero que me ayudes a interpretarlos para escribir las celdas de Markdown del notebook.

###

Resumen de variables cuantitativas (df = 575.614 viviendas; df_lotes = 224.379 lotes):

- por_des (df, %): media 38,11; mediana 25,87; desviación 39,16; mín 0; Q1 1,85; Q3 73; máx 100.

- avaluo_total (df, pesos): media 104.354.778; mediana 53.072.000; desviación 224.778.897; mín 163.000; Q1 27.615.000; Q3 114.942.000; máx 53.277.908.000.

- area_lote (df_lotes, m²): 224.337 observaciones (42 nulos); media 194,59; mediana 94; desviación 1.938,22; mín 1; Q1 60; Q3 148; máx 478.253.

- area_construida (df_lotes, m²): media 304,20; mediana 160; desviación 1.444,72; mín 0 (1.543 lotes con 0); Q1 91; Q3 257; máx 92.168.

- num_pisos (df_lotes): media 2,58; mediana 2; desviación 1,71; mín 0; Q1 2; Q3 3; máx 39.

- viviendas_ph_lote (df_lotes): media 1,93; mediana 0; desviación 12,13; mín 0; Q1 0; Q3 2; máx 1.179.

Frecuencias de variables cualitativas (df):

- en_ph: True 432.859 (75,2 %); False 142.755 (24,8 %).

- en_ph_grande: False 401.014 (69,7 %); True 174.600 (30,3 %).

- estrato: 1 = 9,8 %; 2 = 25,7 %; 3 = 30,8 %; 4 = 15,5 %; 5 = 11,2 %; 6 = 7,0 %; 3 nulos.

- comuna (las 3 con más viviendas): Belén 65.730 (11,4 %); Robledo 50.457 (8,8 %); El Poblado 49.835 (8,7 %). La que menos tiene: Guayabal 16.983 (3,0 %).

Gráficos: usé escala logarítmica en avaluo_total, area_lote y area_construida, y en el eje Y de num_pisos y viviendas_ph_lote.

###

Necesito, para cada variable (las 6 cuantitativas y las 4 cualitativas), una interpretación de máximo 3 frases en lenguaje sencillo para un aprendiz principiante, que incluya:

1. Qué indica el centro (media y mediana, o la categoría más frecuente) y si difieren entre sí.

2. Qué indica la dispersión o la distribución.

3. Qué indica la comparación entre media y mediana sobre la asimetría.

Si algo no se puede concluir con estos datos, dilo en lugar de suponerlo.

Restricciones: usa solo los números que te di, no agregues datos externos ni causas que no estén en los datos, y no respondas todavía la pregunta analítica. Entrega cada interpretación como una celda de Markdown con un encabezado con el nombre de la variable. Antes de entregar, revisa que cada cifra que cites aparezca en los datos que te di.

Lo que yo veo en los gráficos: [escribe aquí con tus palabras lo que observas en 2 o 3 gráficos].
```

**Verificación y ajustes:** Copilot no entregó las interpretaciones: respondió recomendando completar primero la frase «Lo que yo veo en los gráficos», que había quedado como texto por rellenar dentro del prompt. Esto se detectó como un problema del prompt (quedó incompleto) y no del código, y se corrigió en el prompt 3.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Microsoft Copilot (versión por confirmar) |
| Técnica(s) de prompting | Refinamiento iterativo, contexto aportado por el usuario (sus observaciones de los gráficos), formato de salida, restricciones y autoverificación |
| Objetivo del prompt | Repetir el prompt 2 con las observaciones de los gráficos ya escritas para obtener las interpretaciones |
| Evidencia del resultado | 10 celdas «Interpretación de …» en `notebooks/analytical_report.ipynb` (después de las celdas 8 a 13 y 15 a 18), commit `7ace574` (`docs: add univariate interpretation`) |

```text
Gracias por las celdas del análisis univariado. Ya las ejecuté y estos son los resultados reales. Quiero que me ayudes a interpretarlos para escribir las celdas de Markdown del notebook.

###

Resumen de variables cuantitativas (df = 575.614 viviendas; df_lotes = 224.379 lotes):

- por_des (df, %): media 38,11; mediana 25,87; desviación 39,16; mín 0; Q1 1,85; Q3 73; máx 100.

- avaluo_total (df, pesos): media 104.354.778; mediana 53.072.000; desviación 224.778.897; mín 163.000; Q1 27.615.000; Q3 114.942.000; máx 53.277.908.000.

- area_lote (df_lotes, m²): 224.337 observaciones (42 nulos); media 194,59; mediana 94; desviación 1.938,22; mín 1; Q1 60; Q3 148; máx 478.253.

- area_construida (df_lotes, m²): media 304,20; mediana 160; desviación 1.444,72; mín 0 (1.543 lotes con 0); Q1 91; Q3 257; máx 92.168.

- num_pisos (df_lotes): media 2,58; mediana 2; desviación 1,71; mín 0; Q1 2; Q3 3; máx 39.

- viviendas_ph_lote (df_lotes): media 1,93; mediana 0; desviación 12,13; mín 0; Q1 0; Q3 2; máx 1.179.

Frecuencias de variables cualitativas (df):

- en_ph: True 432.859 (75,2 %); False 142.755 (24,8 %).

- en_ph_grande: False 401.014 (69,7 %); True 174.600 (30,3 %).

- estrato: 1 = 9,8 %; 2 = 25,7 %; 3 = 30,8 %; 4 = 15,5 %; 5 = 11,2 %; 6 = 7,0 %; 3 nulos.

- comuna (las 3 con más viviendas): Belén 65.730 (11,4 %); Robledo 50.457 (8,8 %); El Poblado 49.835 (8,7 %). La que menos tiene: Guayabal 16.983 (3,0 %).

Gráficos: usé escala logarítmica en avaluo_total, area_lote y area_construida, y en el eje Y de num_pisos y viviendas_ph_lote.

###

Necesito, para cada variable (las 6 cuantitativas y las 4 cualitativas), una interpretación de máximo 3 frases en lenguaje sencillo para un aprendiz principiante, que incluya:

1. Qué indica el centro (media y mediana, o la categoría más frecuente) y si difieren entre sí.

2. Qué indica la dispersión o la distribución.

3. Qué indica la comparación entre media y mediana sobre la asimetría.

Si algo no se puede concluir con estos datos, dilo en lugar de suponerlo.

Restricciones: usa solo los números que te di, no agregues datos externos ni causas que no estén en los datos, y no respondas todavía la pregunta analítica. Entrega cada interpretación como una celda de Markdown con un encabezado con el nombre de la variable. Antes de entregar, revisa que cada cifra que cites aparezca en los datos que te di.

Lo que yo veo en los gráficos:

- avaluo_total (escala logarítmica): tiene forma de campana con el centro entre 10^7 y 10^8 pesos, y hay viviendas desde cerca de 10^5 hasta más de 10^10.

- por_des: hay dos barras muy altas en los extremos, una de 0 a 5 % y otra de 95 a 100 %. En el medio hay menos viviendas, repartidas de forma irregular.

- num_pisos (eje Y logarítmico): la mayoría de los lotes tiene entre 1 y 4 pisos, y hay muy pocos con más de 20 pisos. El máximo llega a 39.

- viviendas_ph_lote (eje Y logarítmico): hay una barra altísima en 0 y una cola muy larga hacia la derecha, con algunos lotes de varios cientos de viviendas y uno de más de 1.000.

- estrato: los estratos 2 y 3 son los más altos y el estrato 6 es el más bajo.

- comuna: Belén es la barra más larga y Guayabal la más corta.
```

**Verificación y ajustes:** Comparé cada cifra de las interpretaciones con las tablas de las celdas 7 y 14 y todas coinciden. Revisé además con el DataFrame que el 95 % de los lotes tiene entre 1 y 4 pisos y que el 63 % tiene 0 viviendas en propiedad horizontal, así que «la mayoría» y «más de la mitad» son correctos. Ajuste: reemplacé el símbolo `$` por la palabra «pesos», porque Jupyter lo interpreta como fórmula matemática. Las interpretaciones no responden todavía la pregunta analítica, como se pidió.

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado (tabla de variables), descomposición (cinco comparaciones independientes), formato de salida, restricciones y paso a paso (explicación después de cada celda) |
| Objetivo del prompt | Obtener las celdas del análisis bivariado y por segmentos: proporción de propiedad horizontal por comuna, participación en el total, conjuntos grandes, mapa de calor comuna por estrato y diagrama de cajas del avalúo |
| Evidencia del resultado | Celdas 19 a 23 de «Momento 5» en `notebooks/analytical_report.ipynb`, commit `53c02c1` (`feat: add bivariate and segment analysis`) |

```text
Actúa como un analista de datos senior que está guiando a un aprendiz principiante en la construcción de un informe analítico en Jupyter Notebook.

Estoy continuando el notebook notebooks/analytical_report.ipynb. Ya finalicé el análisis univariado y ahora quiero desarrollar la sección de análisis bivariado y análisis por segmentos, es decir, comparaciones entre dos variables para entender cómo se relacionan entre sí.

Contexto del proyecto

Dispongo de los siguientes DataFrames:

df: 575.614 viviendas (una fila por vivienda).

df_lotes: obtenido mediante df.drop_duplicates("cbml"), con 224.379 lotes únicos.

Variables que se utilizarán

Variable	Tipo	Descripción

comuna	Cualitativa nominal	16 comunas de Medellín

estrato	Cualitativa ordinal	Valores de 1 a 6, con 3 registros nulos

en_ph	Booleana	Indica si la vivienda está en propiedad horizontal

en_ph_grande	Booleana	Indica si la vivienda pertenece a un lote con más de 20 viviendas en propiedad horizontal

avaluo_total	Cuantitativa continua	Avalúo en pesos colombianos; presenta fuerte asimetría y valores extremos

Consideraciones metodológicas

avaluo_total presenta una distribución muy sesgada hacia valores altos.

El valor máximo observado es de 53.278 millones de pesos.

Por esta razón, cuando corresponda, los gráficos deben utilizar escala logarítmica.

Al cruzar comuna y estrato existen combinaciones con muy pocas observaciones:

17 combinaciones sin registros.

14 combinaciones con menos de 30 viviendas.

Estas celdas deben tratarse cuidadosamente para evitar interpretaciones engañosas.

Lo que necesito

Quiero que generes el código para las siguientes cinco comparaciones, cada una en una sección independiente del notebook.

Antes de cada bloque incluye un encabezado Markdown adecuado y, después del código, una explicación dirigida a un aprendiz principiante.

1. Proporción de viviendas en propiedad horizontal por comuna

Calcular para cada comuna:

porcentaje de viviendas con en_ph = True;

ordenar los resultados de mayor a menor.

Entregar:

tabla de resultados;

gráfico de barras horizontales.

2. Participación de cada comuna en el total de viviendas en propiedad horizontal de Medellín

Calcular para cada comuna:

número de viviendas en propiedad horizontal;

porcentaje que representan sobre el total de viviendas en propiedad horizontal de la ciudad.

Entregar:

tabla de resultados;

gráfico de barras.

3. Proporción de viviendas en conjuntos o edificios grandes por comuna

Calcular para cada comuna:

porcentaje de viviendas con en_ph_grande = True.

Entregar:

tabla de resultados;

gráfico de barras.

4. Propiedad horizontal por comuna y estrato

Construir un mapa de calor utilizando Seaborn que muestre:

filas: comunas;

columnas: estratos;

valor de cada celda: porcentaje de viviendas en propiedad horizontal.

Requisitos adicionales:

excluir los registros sin estrato;

ocultar las celdas con menos de 30 viviendas;

indicar claramente en el título o mediante un comentario que dichas celdas fueron ocultadas por bajo tamaño de muestra.

5. Avalúo total por estrato y tipo de propiedad

Construir un diagrama de cajas (boxplot) para comparar:

avaluo_total;

estrato;

en_ph.

Requisitos:

eje Y en escala logarítmica;

etiquetas claras;

leyenda legible.

Formato esperado para cada sección

Para cada una de las cinco comparaciones entrega:

Encabezado Markdown

Celda de código

El código debe incluir comentarios breves en las líneas más importantes para facilitar el aprendizaje.

Explicación

Después del bloque de código explica:

qué hace el análisis;

por qué es útil;

qué variables está comparando;

qué resultado debería esperar ver un aprendiz al ejecutarlo.

Restricciones

Utiliza únicamente:

pandas

matplotlib

seaborn

No utilices librerías adicionales.

No utilices funciones inexistentes o experimentales.

Evita bucles for cuando no sean necesarios.

Utiliza únicamente funciones documentadas oficialmente.

Incluye títulos descriptivos en todos los gráficos.

Etiqueta correctamente los ejes y sus unidades cuando corresponda.

Usa tamaños de figura adecuados para garantizar la legibilidad.

No guardes figuras en archivos.

No realices interpretaciones estadísticas todavía.

El objetivo en esta etapa es únicamente generar y visualizar los resultados para su posterior análisis.
```

**Verificación y ajustes:** Ejecuté todo el notebook desde cero sin errores. Contrasté los resultados con los de la EV07: Popular 39,0 % (la más baja), El Poblado 97,1 % (la más alta) y Belén 12,9 % del total de viviendas en propiedad horizontal de la ciudad coinciden. En el mapa de calor se ocultan 31 celdas (17 vacías y 14 con menos de 30 viviendas), igual que el dato de calidad del prompt. Ajustes: en el mapa de calor las celdas ocultas quedan en blanco y el título lo avisa; para crear las etiquetas de la leyenda del diagrama de cajas se usó una columna auxiliar con «En propiedad horizontal» y «Fuera de propiedad horizontal». Todavía no se interpretó ningún resultado, como se pidió.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado con datos reales, restricciones, formato de salida, cadena de pensamiento (explicar por qué la mediana global se invierte) y autoverificación («verifica que cada cifra aparezca exactamente…») |
| Objetivo del prompt | Obtener la interpretación en Markdown de las cinco comparaciones bivariadas, sin responder todavía la pregunta analítica |
| Evidencia del resultado | 5 celdas «Interpretación — Comparación …» en `notebooks/analytical_report.ipynb` (después de las celdas 19 a 23), commit `a7db0bd` (`docs: add bivariate interpretation`) |

```text
Actúa como un analista de datos senior que está guiando a un aprendiz de ciencia de datos en la redacción de un informe analítico.

Estoy trabajando en el notebook notebooks/analytical_report.ipynb y ya ejecuté todas las celdas correspondientes al análisis bivariado. Ahora necesito redactar las celdas de Markdown donde se interpretan los resultados obtenidos.

Mi objetivo es escribir interpretaciones claras, correctas y fáciles de entender para alguien que está aprendiendo análisis de datos, sin adelantar conclusiones finales ni responder todavía la pregunta principal de investigación.

Resultados obtenidos

1. Proporción de viviendas en propiedad horizontal por comuna

Porcentaje de viviendas en propiedad horizontal (de mayor a menor):

El Poblado: 97,1 %

Laureles: 90,4 %

La América: 88,4 %

La Candelaria: 88,3 %

Belén: 84,7 %

Castilla: 79,7 %

Buenos Aires: 77,7 %

Robledo: 77,3 %

Guayabal: 72,2 %

Aranjuez: 69,7 %

Doce de Octubre: 68,6 %

San Javier: 67,5 %

Santa Cruz: 56,7 %

Manrique: 53,7 %

Villa Hermosa: 52,3 %

Popular: 39,0 %

Promedio de toda la ciudad: 75,2 %.

2. Participación de cada comuna en el total de viviendas en propiedad horizontal de Medellín

Total de viviendas en propiedad horizontal: 432.859.

Belén: 55.701 (12,9 %)

El Poblado: 48.402 (11,2 %)

Robledo: 39.003 (9,0 %)

Laureles: 37.389 (8,6 %)

Buenos Aires: 33.565 (7,8 %)

La América: 29.418 (6,8 %)

San Javier: 25.753 (5,9 %)

La Candelaria: 25.103 (5,8 %)

Doce de Octubre: 24.628 (5,7 %)

Castilla: 23.325 (5,4 %)

Aranjuez: 21.867 (5,1 %)

Manrique: 17.776 (4,1 %)

Villa Hermosa: 17.648 (4,1 %)

Guayabal: 12.257 (2,8 %)

Santa Cruz: 11.389 (2,6 %)

Popular: 9.635 (2,2 %)

3. Viviendas en conjuntos o edificios grandes por comuna

Porcentaje de viviendas ubicadas en lotes con más de 20 viviendas en propiedad horizontal:

El Poblado: 85,2 %

La Candelaria: 57,3 %

Belén: 46,2 %

Robledo: 40,9 %

La América: 39,0 %

Laureles: 36,6 %

Buenos Aires: 34,7 %

San Javier: 24,0 %

Villa Hermosa: 9,7 %

Guayabal: 8,1 %

Doce de Octubre: 7,4 %

Aranjuez: 6,5 %

Castilla: 6,1 %

Santa Cruz: 2,7 %

Manrique: 1,4 %

Popular: 1,4 %

Promedio de toda la ciudad: 30,3 %.

4. Mapa de calor comuna × estrato

La visualización muestra el porcentaje de viviendas en propiedad horizontal para cada combinación de comuna y estrato.

Durante la preparación de los datos:

Se excluyeron 3 viviendas sin estrato.

Se ocultaron 31 de las 96 combinaciones posibles:

17 combinaciones sin observaciones.

14 combinaciones con menos de 30 viviendas.

Algunos ejemplos visibles en el mapa son:

El Poblado:

Estrato 2 = 33 %

Estrato 4 = 87 %

Estrato 5 = 98 %

Estrato 6 = 98 %

Manrique:

Estrato 1 = 18 %

Estrato 3 = 72 %

Popular:

Estrato 1 = 27 %

Estrato 2 = 47 %

Villa Hermosa:

Estrato 1 = 24 %

Estrato 4 = 88 %

Belén:

Estrato 6 = 100 %

Laureles:

Estrato 3 = 70 %

5. Avalúo total por estrato y tipo de propiedad

Resultados observados en el diagrama de cajas (escala logarítmica):

La mediana del avalúo aumenta a medida que aumenta el estrato.

Este patrón se observa tanto dentro como fuera de la propiedad horizontal.

Entre los estratos 2 y 6, la mediana del avalúo fuera de propiedad horizontal es mayor que la mediana dentro de propiedad horizontal.

En el estrato 1, ambas medianas son similares.

Medianas globales:

Viviendas fuera de propiedad horizontal: 40,7 millones de pesos.

Viviendas en propiedad horizontal: 58,0 millones de pesos.

Lo que necesito

Redacta una interpretación para cada una de las cinco comparaciones anteriores.

Cada interpretación debe:

Estar escrita en lenguaje sencillo y pedagógico para un aprendiz principiante.

Tener un máximo de 3 frases.

Describir únicamente lo que muestran los resultados.

Basarse exclusivamente en los datos proporcionados.

Evitar afirmaciones causales o explicaciones que no se puedan demostrar con estos resultados.

Indicar explícitamente cuando algo no pueda concluirse a partir de los datos disponibles.

Requisito especial para la comparación 5

Además de describir los resultados, explica por qué puede suceder que:

la mediana global sea mayor en las viviendas en propiedad horizontal (58,0 millones),

mientras que dentro de los estratos 2 a 6 la mediana sea mayor en las viviendas fuera de propiedad horizontal.

La explicación debe construirse únicamente con la información suministrada y sin introducir causas externas o supuestos adicionales.

Formato de salida

Entrega la respuesta como cinco celdas de Markdown independientes:

Markdown

# Comparación 1

Interpretación...

 

# Comparación 2

Interpretación...

 

# Comparación 3

Interpretación...

 

# Comparación 4

Interpretación...

 

# Comparación 5

Interpretación...

Antes de generar las interpretaciones, verifica que cada cifra mencionada aparezca exactamente en los resultados proporcionados y que no se incorporen datos externos ni conclusiones no respaldadas por la evidencia disponible.
```

**Verificación y ajustes:** Comparé cada cifra de las interpretaciones con las tablas de las celdas 19 a 22 y todas coinciden (8 comunas por encima y 8 por debajo del promedio de 75,2 % en la comparación 1; 7 por encima y 9 por debajo del 30,3 % en la comparación 3). Comprobé con el DataFrame los datos de la comparación 5: las medianas por estrato y tipo de propiedad coinciden con lo descrito (estratos 2 a 6 más altas fuera de propiedad horizontal; estrato 1 similares, 15,7 frente a 16,9 millones). La explicación de la comparación 5 (la mediana global mezcla estratos y la propiedad horizontal pesa más en los estratos altos) también se confirma con los datos: el porcentaje de viviendas en propiedad horizontal sube de 36,4 % en el estrato 1 a 98,3 % en el estrato 6. En las celdas se presenta solo como explicación posible, porque la comparación no prueba la causa.

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado, few-shot (ejemplo del patrón de nombre `fig02_ph_share_by_comuna_bar.png`), formato de salida, restricciones y descomposición (una celda por figura) |
| Objetivo del prompt | Obtener las celdas que guardan 6 figuras PNG en `reports/figures/` con nombres estandarizados y verifican que se crearon |
| Evidencia del resultado | Celdas 24 a 31 de «Momento 6» en `notebooks/analytical_report.ipynb` y las 6 figuras de `reports/figures/`, commit `841028f` (`feat: export report figures`) |

```text
Actúa como un analista de datos senior que está guiando a un aprendiz principiante en la elaboración de un informe analítico en Jupyter Notebook.

Estoy finalizando el notebook notebooks/analytical_report.ipynb. Ya completé el análisis univariado y bivariado junto con sus visualizaciones, y ahora quiero agregar una sección al final del notebook para exportar las figuras más importantes a archivos PNG que luego utilizaré en el informe.

Contexto del proyecto

El notebook se ejecuta desde la carpeta:

Plain Text

notebooks/

Por lo tanto, las figuras deben guardarse en:

Plain Text

../reports/figures/

Objetivo

Necesito crear las celdas necesarias para:

Generar la carpeta de destino si aún no existe.

Guardar las figuras con una nomenclatura estandarizada.

Mantener exactamente las mismas visualizaciones que ya construí en el notebook.

Verificar al final que todos los archivos fueron creados correctamente.

Variables ya disponibles

Estas variables ya fueron calculadas anteriormente en el notebook y deben reutilizarse tal como están, sin volver a calcularlas:

df

df_lotes

prop_ph

tabla_participacion

prop_grande

pct_visible

df_caja

Figuras que deben guardarse

Genera una celda independiente para cada una de las siguientes figuras y guárdalas con estos nombres exactos:

Archivo	Descripción

fig01_avaluo_histogram_log.png	Histograma del avalúo total con eje X logarítmico (celda 9)

fig02_ph_share_by_comuna_bar.png	Barras horizontales del porcentaje de viviendas en propiedad horizontal por comuna (celda 19)

fig03_ph_participation_by_comuna_bar.png	Barras de la participación de cada comuna en el total de viviendas en propiedad horizontal (celda 20)

fig04_large_ph_share_by_comuna_bar.png	Barras del porcentaje de viviendas en conjuntos o edificios grandes por comuna (celda 21)

fig05_ph_share_comuna_estrato_heatmap.png	Mapa de calor comuna × estrato (celda 22)

fig06_avaluo_by_estrato_ph_boxplot.png	Diagrama de cajas del avalúo por estrato y tipo de propiedad (celda 23)

Convención de nombres

Quiero seguir el siguiente patrón:

Plain Text

fig02_ph_share_by_comuna_bar.png

 

Donde:

figXX utiliza numeración de dos dígitos;

la temática se escribe en inglés;

todas las palabras van en minúsculas;

se utilizan guiones bajos (_);

el nombre termina indicando el tipo de gráfico.

Lo que necesito

Celda 1: configuración de exportación

Genera una celda que:

importe os;

cree la carpeta ../reports/figures/ si no existe;

defina una función:

Python

guardar_figura(fig, nombre)

La función debe:

construir automáticamente la ruta de destino;

guardar la figura con fig.savefig();

usar:

dpi=150

bbox_inches="tight"

fondo blanco;

imprimir la ruta donde se guardó el archivo.

Celdas 2 a 7: exportación de figuras

Genera una celda independiente para cada figura.

En cada celda:

vuelve a crear la visualización utilizando el mismo enfoque empleado anteriormente en el notebook;

agrega título;

agrega etiquetas de ejes;

agrega unidades cuando corresponda;

guarda la figura mediante guardar_figura();

muestra la figura después de guardarla.

No modifiques las celdas anteriores del notebook ni recalcules objetos que ya existen.

Celda final: verificación

Genera una última celda que:

liste todos los archivos almacenados en ../reports/figures/;

muestre el tamaño de cada archivo en KB;

permita comprobar rápidamente que las seis figuras fueron creadas correctamente.

Explicación requerida

Después de cada celda incluye una explicación breve orientada a un aprendiz principiante indicando:

qué hace la celda;

por qué es necesaria;

qué resultado debería observar después de ejecutarla.

Restricciones

Utiliza únicamente:

pandas

matplotlib

seaborn

os

No utilices librerías adicionales.

Utiliza únicamente funciones documentadas oficialmente.

Evita bucles for cuando no aporten claridad o sean innecesarios.

No modifiques ninguna de las celdas previas del notebook.

No recalcules tablas o DataFrames que ya existen.

No interpretes resultados estadísticos.

El objetivo de esta sección es únicamente exportar y verificar las figuras generadas durante el análisis.

Formato esperado

Organiza la respuesta de la siguiente manera:

Plain Text

Markdown

 

Celda de código

 

Explicación

 

Markdown

 

Celda de código

 

Explicación

Y continúa con esa estructura hasta completar todas las celdas necesarias para la exportación y verificación de las seis figuras.
```

**Verificación y ajustes:** Ejecuté el notebook completo desde cero sin errores y la celda de verificación listó las 6 figuras, todas con más de 50 KB. Revisé las imágenes una por una. Ajuste: en la figura 6 la leyenda quedaba arriba a la izquierda y tapaba un punto extremo del estrato 2, así que se movió a abajo a la derecha, donde no cubre ningún dato. Los 4 tipos de gráfico guardados son histograma, barras, mapa de calor y diagrama de cajas (la guía pide mínimo 3).

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Sonnet 5.5) |
| Técnica(s) de prompting | Rol, contexto estructurado con delimitadores (###), cadena de pensamiento («razona paso a paso: resultado, hallazgo, recomendación»), generación de alternativas (dos formas de priorizar comunas), restricciones, formato de salida y autoverificación |
| Objetivo del prompt | Obtener la respuesta a la pregunta analítica, de 3 a 5 hallazgos con su cifra y figura, al menos 3 recomendaciones para Domux y las limitaciones y próximos pasos, usando solo los resultados reales del notebook |
| Evidencia del resultado | Secciones «Respuesta y hallazgos», «Recomendaciones» y «Limitaciones y próximos pasos» de `reports/analytical_report.md` (commit `f03de1e`) |

```text
Actúa como analista de datos senior que guía a un aprendiz principiante en la redacción de las conclusiones de un informe analítico.

Mi proyecto analiza la propiedad horizontal en Medellín con datos catastrales de 2021 (análisis descriptivo). Su propósito es decidir en qué comunas enfocar primero Domux, un software de administración de propiedades horizontales que desarrollo como proyecto de grado y que sirve sobre todo para conjuntos y edificios con administración.

Pregunta analítica: ¿En qué comunas de Medellín se concentran los predios habitacionales en propiedad horizontal y qué proporción representan frente al total de predios habitacionales de cada comuna?

###

Datos: Catastro de Medellín 2021, 575.614 viviendas de 16 comunas (224.379 lotes). Una vivienda se marca en propiedad horizontal (en_ph) si su porcentaje dentro del lote es menor que 100; "conjunto o edificio grande" (en_ph_grande) es una vivienda en un lote con más de 20 viviendas en propiedad horizontal.

Resultados reales del notebook:

1. En toda la ciudad, 432.859 viviendas (75,2 %) están en propiedad horizontal y 174.600 (30,3 %) están en conjuntos o edificios grandes. (fig02 y fig04)

2. Porcentaje de viviendas en propiedad horizontal por comuna: El Poblado 97,1; Laureles 90,4; La América 88,4; La Candelaria 88,3; Belén 84,7; Castilla 79,7; Buenos Aires 77,7; Robledo 77,3; Guayabal 72,2; Aranjuez 69,7; Doce de Octubre 68,6; San Javier 67,5; Santa Cruz 56,7; Manrique 53,7; Villa Hermosa 52,3; Popular 39,0. Ocho comunas están por encima del promedio de la ciudad y ocho por debajo. (fig02)

3. Participación de cada comuna en el total de viviendas en propiedad horizontal de la ciudad: Belén 12,9 %; El Poblado 11,2 %; Robledo 9,0 %; Laureles 8,6 %; Buenos Aires 7,8 %; La América 6,8 %; San Javier 5,9 %; La Candelaria 5,8 %; las demás entre 5,7 % y 2,2 % (Popular, la menor). Estas 8 comunas suman el 68,0 %. (fig03)

4. Porcentaje de viviendas en conjuntos o edificios grandes por comuna: El Poblado 85,2; La Candelaria 57,3; Belén 46,2; Robledo 40,9; La América 39,0; Laureles 36,6; Buenos Aires 34,7; San Javier 24,0; Villa Hermosa 9,7; Guayabal 8,1; Doce de Octubre 7,4; Aranjuez 6,5; Castilla 6,1; Santa Cruz 2,7; Manrique 1,4; Popular 1,4. Siete comunas superan el promedio de la ciudad. (fig04)

5. Por comuna y estrato (fig05): el porcentaje cambia mucho entre estratos dentro de la misma comuna (por ejemplo, El Poblado 33 % en estrato 2 y 98 % en estratos 5 y 6; Manrique 18 % en estrato 1 y 72 % en estrato 3). Se ocultaron 31 de las 96 combinaciones por tener menos de 30 viviendas o ninguna.

6. Avalúo (fig06): la mediana sube con el estrato dentro y fuera de propiedad horizontal; en los estratos 2 a 6 la mediana es mayor fuera de propiedad horizontal; la mediana global es mayor en propiedad horizontal (58,0 frente a 40,7 millones de pesos).

Limitaciones conocidas: solo existe el año 2021 (sin comparación en el tiempo); 3 viviendas sin estrato; avalúo con valores extremos (máximo de 53.278 millones de pesos); los datos de área y número de pisos son del lote y se repiten en cada vivienda; no hay datos de cuántas de esas propiedades tienen administración ni de cuántos clientes podría tener Domux.

###

Necesito, en este orden:

1. Respuesta a la pregunta analítica en un solo párrafo de máximo 5 frases.

2. Entre 3 y 5 hallazgos. Cada uno con: la afirmación, la cifra que la respalda y la figura donde se ve (fig02 a fig06).

3. Al menos 3 recomendaciones para Domux. Cada una con: el hallazgo en que se apoya y qué decisión de Domux ayuda a tomar. Incluye dos formas distintas de priorizar comunas (por el porcentaje dentro de la comuna y por el peso en el total de la ciudad) y di en qué se diferencian sus resultados.

4. Limitaciones y próximos pasos, usando las limitaciones conocidas y sugiriendo próximos pasos realistas para mi proyecto.

Razona paso a paso: primero qué muestra cada resultado, luego qué hallazgo se puede afirmar y solo después qué recomendación se deriva.

Restricciones: usa solo los números que te di; no uses datos externos, no afirmes causas ni predicciones; marca como supuesto cualquier cosa que no se pueda comprobar con estos datos; no inventes figuras ni cifras. Lenguaje sencillo, entrega todo en Markdown.

Antes de entregar, revisa que cada cifra citada aparezca en los resultados y que cada recomendación tenga un hallazgo que la respalde.
```

**Verificación y ajustes:** Comprobé cada cifra del resultado contra las tablas de las celdas 19 a 22 y contra las figuras fig02 a fig06. Verifiqué por mi cuenta las sumas y posiciones que la IA calculó: las 8 comunas con más peso suman 68,0 %, las 4 primeras suman 41,7 %, y los lugares por porcentaje, por peso y por conjuntos grandes de El Poblado, Belén, Robledo y La Candelaria. Cada recomendación tiene un hallazgo que la respalda y lo que no se puede comprobar con los datos (por ejemplo, que los lotes de más de 20 viviendas tengan administración) aparece marcado como supuesto.

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1 — estructura y redacción:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Por completar |
| Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Redactar el informe analítico en Markdown con las secciones indicadas, usando solo cifras del notebook y referencias en APA 7.ª edición |
| Evidencia del resultado | Por completar |

```text
Actúa como un analista de datos senior que guía a un aprendiz principiante.

Contexto: proyecto de ciencia de datos sobre la distribución de la propiedad horizontal en las comunas de Medellín, con datos del Catastro de Medellín 2021. Ya tengo el notebook con el análisis univariado y bivariado, 6 figuras en reports/figures/, y la respuesta a la pregunta analítica con 5 hallazgos y 4 recomendaciones.

Tarea: redacta el informe analítico en Markdown con estas 10 secciones: portada, resumen ejecutivo, contexto y pregunta analítica, datos, metodología, resultados con las figuras, respuesta y hallazgos, recomendaciones, limitaciones y próximos pasos, referencias, anexos.

Restricciones:

Usa solo cifras que salgan del notebook, no inventes ninguna.

Referencias en formato APA 7.ª edición, solo de fuentes que existan.

En la metodología declara qué herramientas de IA se usaron y para qué.

Explica cada sigla la primera vez que aparezca.

Formato de salida: un archivo Markdown, con cada figura numerada y con una frase que diga qué muestra.
```

**Verificación y ajustes:** Por completar.

**Prompt 2 — verificación:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Por completar |
| Técnica(s) de prompting | Autoverificación |
| Objetivo del prompt | Verificar el informe contra el notebook (tabla de cifras) y comprobar que las referencias APA existen |
| Evidencia del resultado | Por completar |

```text
Revisa el informe analítico que acabas de escribir contra el notebook. Haz una tabla con cada cifra del informe, la celda del notebook de donde sale y si coincide. Después verifica que cada referencia APA 7 existe de verdad (autor, año, título y enlace) y dime cuáles no pudiste comprobar. Si encuentras errores, corrígelos y dime qué cambió.
```

**Verificación y ajustes:** Por completar.

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1 — README:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Por completar |
| Técnica(s) de prompting | Rol, contexto estructurado, restricciones |
| Objetivo del prompt | Actualizar el README.md y revisar que requirements.txt y .gitignore estén correctos |
| Evidencia del resultado | Por completar |

```text
Actúa como un ingeniero de datos que revisa el repositorio de un aprendiz.

Contexto: el repositorio tiene data/, notebooks/, reports/figures/, reports/analytical_report.md y .pdf, prompts.md y requirements.txt.

Tarea: actualiza el README.md con la descripción del proyecto, los resultados principales (con dos figuras), la estructura de carpetas, las instrucciones para ejecutar el notebook paso a paso y un enlace a prompts.md. Revisa también que requirements.txt incluya matplotlib y seaborn y que .gitignore no excluya las figuras ni el dataset procesado.

Restricciones: no agregues nada que el repositorio no tenga. Explica cada sigla la primera vez que aparezca.
```

**Verificación y ajustes:** Por completar.

**Prompt 2 — Git:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Por completar |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), restricciones |
| Objetivo del prompt | Obtener los comandos de Git, paso a paso, para la rama feature/analytical-report, los commits, las fusiones a develop y main y la etiqueta v1.0.0 |
| Evidencia del resultado | Por completar |

```text
Explícname paso a paso, con los comandos exactos, cómo hacer lo siguiente en Git: trabajar en la rama feature/analytical-report con commits con estos mensajes: feat: add univariate analysis, docs: add univariate interpretation, feat: add bivariate and segment analysis, docs: add bivariate interpretation, feat: export report figures, docs: add analytical report, docs: update README with results and run instructions, docs: complete prompt log and AI reflection. Luego fusionar la rama en develop y después en main, y crear y subir la etiqueta v1.0.0. Explica qué hace cada comando. No agregues líneas de coautor en los commits.
```

**Verificación y ajustes:** Por completar.

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Por completar |
| Técnica(s) de prompting | Rol, generación de alternativas, formato de salida |
| Objetivo del prompt | Preparar la sustentación: estructura con tiempos, las 3 figuras más importantes y 10 preguntas con respuesta modelo |
| Evidencia del resultado | Por completar |

```text
Actúa como el instructor de un curso de ciencia de datos que evalúa una sustentación de 8 a 10 minutos.

Contexto: el proyecto analiza la distribución de la propiedad horizontal en las comunas de Medellín con datos del Catastro 2021. El informe y el notebook están en el repositorio.

Tarea:

Propón la estructura de la sustentación con el tiempo de cada parte.

Elige las 3 figuras más importantes y explica por qué.

Hazme 10 preguntas que podría hacer el instructor, con una respuesta modelo corta para cada una, en palabras sencillas.

Formato de salida: una lista numerada. Explica cada término técnico que uses.
```

**Verificación y ajustes:** Por completar.

---

## 11. Depuración y corrección de errores


**no se presento ningun error durante la elavoracion.**



---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Todos los apartados tienen al menos un prompt. En total se aplicaron 11 de las 12 técnicas del catálogo (no se usó zero-shot). Las técnicas de los apartados 8 a 11 son las indicadas en cada prompt.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento |  |  | X | X | X |  | X |  |  | X | X |  |
| 2. Diccionario de datos |  | X | X | X | X | X | X |  |  |  | X |  |
| 3. Carga y validación |  |  | X | X | X |  | X | X |  |  |  |  |
| 4. Análisis univariado |  |  | X | X | X | X | X | X | X | X | X |  |
| 5. Análisis bivariado |  |  | X | X | X |  | X | X | X |  | X |  |
| 6. Visualización |  | X | X | X | X |  | X |  | X |  |  |  |
| 7. Hallazgos |  |  | X | X | X | X | X | X |  |  | X | X |
| 8. Informe |  |  | X | X | X |  | X |  |  |  | X |  |
| 9. Repositorio |  |  | X | X |  |  | X | X |  |  |  |  |
| 10. Sustentación |  |  | X |  | X |  |  |  |  |  |  | X |
| 11. Depuración |  |  |  | X |  |  | X |  |  |  |  |  |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 1. Planteamiento | La primera tabla traía subpreguntas débiles: dos de ellas no se sostenían con los datos reales (nulos en estrato, valores extremos en el avalúo y un solo año) | Al compararlas con los resultados reales del notebook | Segundo prompt pidiendo una revisión crítica con los datos reales; quedaron 5 subpreguntas defendibles |
| 4. Análisis univariado | Copilot no interpretó los resultados: respondió pidiendo que completara la frase «Lo que yo veo en los gráficos», que había quedado sin rellenar en el prompt | Al leer la respuesta, que no traía las interpretaciones | Repetí el prompt con mis observaciones de los gráficos ya escritas |
| 4. Análisis univariado | El prompt pedía escala logarítmica en las variables sesgadas, pero varias tienen valores 0 (1.543 lotes con área construida 0) y el logaritmo de 0 no existe | Al revisar los mínimos de cada variable antes de graficar | Excluí esos lotes solo del gráfico (y lo dice el título) y en las variables con muchos ceros puse la escala logarítmica en el eje Y |
| 4. Análisis univariado | En las interpretaciones el símbolo `$` hacía que Jupyter mostrara el texto como fórmula matemática | Al abrir las celdas de Markdown | Reemplacé el símbolo por la palabra «pesos» |
| 6. Visualización | En la figura 6 la leyenda tapaba un punto extremo del estrato 2 | Al revisar cada imagen guardada | Moví la leyenda abajo a la derecha, donde no cubre datos |

### 12.3 Reflexión final

1. **¿En qué apartados te ayudó más la IA y por qué?** Me ayudó más en el planteamiento de las subpreguntas, en el código del notebook y en la redacción de los hallazgos y del informe. Casi no sé programar, y con el código explicado celda por celda pude entender qué hace cada paso y por qué.

2. **¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo.** El refinamiento iterativo con datos reales. La primera tabla de subpreguntas tenía partes débiles; cuando le di los resultados reales del notebook y le pedí que la revisara con crítica, la corrigió y quedó mejor. Otro ejemplo: el prompt de interpretaciones falló sin mis observaciones de los gráficos y funcionó al agregarlas.

3. **¿Qué decisiones del proyecto tomaste tú y no la IA?** El tema y la pregunta analítica, el propósito de usar los resultados para decidir dónde enfocar Domux, qué herramienta usar en cada prompt, y qué conservar o corregir después de revisar lo que la IA entregaba.

4. **¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?** Que da mejores respuestas cuando le doy contexto, los datos reales, restricciones claras y el formato que quiero. También que hay que verificar lo que entrega (cifras, referencias, gráficos), porque se equivoca, y que un prompt incompleto produce una respuesta que no sirve.

### 12.4 Conversaciones completas (opcional)

No se adjuntan conversaciones completas; los prompts literales están en cada apartado.

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Maicol Esneider Posada Callejas **Fecha:** 3 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:

> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
