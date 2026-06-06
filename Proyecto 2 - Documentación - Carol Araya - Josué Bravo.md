# Proyecto 2 - Visualización de la Información

#### Estudiantes

 - Josué Bravo Quirós · C.2022067969

- Carol Araya Conejo · C.2024089174

Profesor: Armando Arce Orozco

## Enlace a Página Web
* [Project 2 - Olympic Data Visualizations](https://gistvis.netlify.app/?id=7bf14e68bffe129f53d79c6d9a27f975)

## Introducción

Los Juegos Olímpicos representan uno de los eventos deportivos más importantes a nivel mundial, ya que reune atletas de diferentes países y disciplinas en competencias que han evolucionado desde su inicio en 1896. A lo largo del tiempo, este evento ha generado grandes volúmenes de datos que permiten analizar el rendimiento deportivo desde una perspectiva histórica y estadística.

El análisis de datos deportivos es importontante para comprender patrones de rendimiento, identificar factores asociados al éxito y estudiar la evolución de los atletas en diferentes disciplinas.

En este proyecto se realiza un análisis exploratorio de un conjunto de datos históricos de los Juegos Olímpicos modernos, con el objetivo de identificar tendencias en la participación de los atletas y en la distribución de medallas a lo largo del tiempo.

## Descripción del problema
El presente proyecto tiene como objetivo analizar qué países han dominado la obtención de medallas olímpicas y qué características presentan los atletas asociados a estos resultados a lo largo del tiempo.

A partir de un conjunto de datos de atletas olímpicos, se busca identificar patrones en la distribución de medallas entre países, así como explorar las características físicas y demográficas de los atletas que obtienen mejores resultados.

El análisis se enfoca en variables como edad, altura, peso, género, disciplina deportiva y tipo de medalla, con el fin de comprender cómo estas características se relacionan con el éxito deportivo y cómo han evolucionado a lo largo de las distintas ediciones de los Juegos Olímpicos.

## Definición de fuentes de datos
El conjunto de datos utilizado en este proyecto corresponde a un registro histórico de los Juegos Olímpicos modernos, que abarca todas las ediciones desde Atenas 1896 hasta Río 2016. Los datos fueron recopilados originalmente a partir del sitio web sports-reference.com.

Cada fila del conjunto representa la participación de un atleta en un evento olímpico específico, incluyendo información tanto demográfica como deportiva.

El conjunto de datos contiene un total de 271,116 registros y 15 variables, entre las cuales se incluyen características como la edad, el género, la altura, el peso, el país representado, el deporte y el tipo de medalla obtenida.

Es importante destacar que los Juegos Olímpicos de verano e invierno no siempre se han realizado en ciclos alternados. Hasta 1992 ambos se celebraban en el mismo año, y posteriormente se estableció una separación en ciclos de cuatro años entre cada edición.

El siguiente enlace corresponde al conjunto de datos en cuestión, obtenido de la plataforma Kaggle:
* [Kaggle - Olympic History Dataset](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)

## Descripción de Gráficas Principales

## Unidimensionales
### 1.1. Edad.
La gráfica muestra la distribución de la edad de los atletas mediante una curva de densidad, permitiendo identificar las edades más frecuentes dentro de la población analizada.

![Gráfica 1.1. Edad](./Grafico%201.1%20-%20Unidimensional/salida.svg)

Se observa que la mayor concentración de atletas se encuentra en edades intermedias, lo que sugiere que el rendimiento deportivo óptimo suele alcanzarse en la adultez temprana. Las edades muy bajas o muy altas presentan menor frecuencia, indicando menor participación en estos rangos.

### 1.2. Medallas.
La gráfica muestra la frecuencia de cada tipo de medalla obtenida por los atletas, diferenciando entre oro, plata y bronce.

![Gráfica 1.2. Medallas](./Grafico%201.3%20-%20Unidimensional/salida.svg)

Se observa una distribución relativamente equilibrada entre los tipos de medalla, aunque con ligeras diferencias. Esto refleja la estructura competitiva de los Juegos Olímpicos, donde cada evento otorga una medalla de cada tipo, generando proporciones similares.

### 1.3. Deportes.
La gráfica presenta los deportes con mayor participación, mostrando la cantidad de atletas que han competido en cada disciplina.

![Gráfica 1.3. Deportes.](./Grafico%201.4%20-%20Unidimensional/unidimensional_1_4.svg)

Se evidencia que algunos deportes concentran una mayor cantidad de participantes, lo que puede estar relacionado con su popularidad, accesibilidad o cantidad de eventos disponibles dentro del programa olímpico.

## Bidimensionales

### 2.1 Género vs Año
La gráfica muestra la evolución de la proporción de participación por género a lo largo del tiempo, permitiendo observar cambios en la representación de hombres y mujeres.

![Gráfica 2.1. Medallas](./Grafico%202.1%20-%20Bidimensional/salida.svg)

Se evidencia un aumento progresivo en la participación femenina, reduciendo la brecha histórica entre géneros. Esto refleja avances en equidad e inclusión dentro del ámbito deportivo olímpico.

### 2.2. País vs Medallas
La gráfica presenta los países con mayor cantidad de medallas mediante un gráfico de puntos de Cleveland, facilitando la comparación entre ellos.

![Gráfica 2.2. País vs Medallas](./Grafico%202.3%20-%20Bidimensional/bidimensional_2_3.svg)

Se identifica una fuerte concentración de medallas en un grupo reducido de países, lo que evidencia una dominancia histórica en el rendimiento olímpico. Esto puede estar asociado a factores como inversión en deporte, infraestructura y tradición competitiva.

## Multidimensional

### Edad, altura, Total de medallas por tipo y género
La gráfica presenta una relación agregada entre la edad, la altura promedio, el tipo de medalla y el género de los atletas, utilizando el tamaño de los puntos para representar la cantidad de observaciones en cada grupo.

![Gráfica Multidimensional](./Grafico%20-%20Multidimensional/multidimensional.svg)

Se observa que la altura promedio tiende a mantenerse relativamente estable a lo largo de los rangos de edad, aunque con ligeras variaciones según el tipo de medalla y el género. Los grupos con mayor concentración de atletas se ubican en edades intermedias, lo que refuerza la idea de un rango óptimo de rendimiento. Además, no se evidencian diferencias drásticas en altura entre los tipos de medalla, lo que sugiere que el éxito deportivo no depende exclusivamente de esta característica física.

## Conclusiones

A partir del análisis exploratorio del conjunto de datos históricos de los Juegos Olímpicos, logramos extraer diversas conclusiones sobre la participación de los atletas y la distribución de medallas a lo largo del tiempo.

Primero, se observa que el rendimiento deportivo tiende a concentrarse en atletas adultos jóvenes, principalmente en rangos de edad de entre 20 y 30 años. Esto sugiere la existencia de una etapa óptima de rendimiento físico, en la cual los atletas alcanzan sus mejores resultados competitivos.

En cuanto a las características físicas, como la altura y el peso, se evidencia que existen rangos predominantes dentro de los atletas olímpicos, aunque con variaciones significativas según la disciplina deportiva. Esto indica que, si bien ciertas características físicas pueden ser ventajosas en algunos deportes, no determinan de forma absoluta el éxito deportivo.

Respecto a la distribución de medallas, se identifica una fuerte concentración en un grupo reducido de países, lo que refleja desigualdades en términos de inversión deportiva, infraestructura y tradición competitiva. Este patrón sugiere que el éxito olímpico está fuertemente influenciado por factores socioeconómicos y de desarrollo deportivo a nivel nacional.

También, el análisis temporal muestra un incremento progresivo en la participación femenina, lo cual evidencia avances importantes en términos de equidad de género dentro del movimiento olímpico. Esta tendencia refleja cambios sociales y políticas deportivas más inclusivas a lo largo del tiempo. Por otro lado, se observa que algunos deportes concentran una mayor cantidad de atletas y eventos, lo que influye directamente en la distribución de medallas y en la visibilidad de ciertas disciplinas. Esto también contribuye a la desigualdad en la obtención de medallas entre países.

Finalmente, el análisis multidimensional y por facetas permite concluir que el rendimiento deportivo es un fenómeno complejo, influenciado por múltiples variables interrelacionadas, como la edad, el género, la disciplina deportiva y el contexto histórico. En conjunto, estos factores permiten comprender mejor los patrones de éxito en los Juegos Olímpicos y la evolución del deporte a nivel global.

## Gists publicados

### Gráficos Unidimensionales

#### Edad

* [Athletes' Age Density Distribution](https://gistvis.netlify.app/?id=5b26e5cd57cd81f88609eadfdef249b8)

#### Medalla

* [Medal Type Distribution](https://gistvis.netlify.app/?id=61401cb39dc319ecae60ab2e3203d959)

#### Participación en Deportes

* [Sports Participation Distribution](https://gistvis.netlify.app/?id=d86e36ce242aa11ce310612f23ba7578)

### Gráficos Bidimensionales

#### Género vs Año

* [Gender Participation Proportion Over Time](https://gistvis.netlify.app/?id=1e9424c3d62429617327038019a23ee4)

#### Paises vs Medallas

* [Sports Participation Distribution](https://gistvis.netlify.app/?id=9a542c0472ce25470c881256c08bf330)

### Gráfico Multidimensional

#### Edad, altura, Total de medallas por tipo y género

* [Multidimensional Distribution](https://gistvis.netlify.app/?id=fbbaa5c427e4f5fcdfe23f8006114208)