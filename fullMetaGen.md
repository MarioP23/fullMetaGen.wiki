# Introducción

*fullMetaGen* es un pipeline diseñado para el análisis completo de muestras metagenómicas obtenidas mediante estrategia shallow shotgun (WGS). Es un análisis compuesto de dos partes principales en función de la cantidad de muestras que se analizan en cada parte. En primer lugar se realiza un análisis colectivo de las muestras agrupadas para posteriormente completar el análisis con análisis filogenéticos y taxonómicos de cada muestra individual. 

# Análisis colectivo de muestras. Qiime2 x Shallow shotgun.

El análisis de muestras metagenómicas está compuesto por **4 partes principales** de las que se obtiene una caracterización general de una o varias poblaciones microbianas obtenidas de muestras de distintas procedencias y naturalezas. Para realizar esta parte del análisis se ha utilizado el software [Qiime2](https://github.com/qiime2/), un framework especializado a través del cual se ejecutan distintos [plugins](https://library.qiime2.org/plugins/) para la realización de las etapas del análisis. 

Qiime2 es un software desarrollado para el análisis de muestras 16S, mientras que este pipeline se ha diseñado para el análisis de muestras obtenidas mediante shotgun sequencing. Las diferencias se han tratado de solventar *utilizando una base de datos de secuencias de referencia diferente a la predeterminada* con el fin de realizar alineamientos y búsqueda de OTUs frente a genomas completos de referencia y no solamente frente a secuencias 16S.

### Análisis taxonómico

El análisis taxonómico permite conocer la *composición taxonómica* de las muestras a nivel de especie. La principal diferencia que existe entre el análisis taxonómico colectivo e individual reside en que a nivel colectivo se pueden presentar las muestras en conjunto en función de las distintas variables estudiadas con el fin de observar patrones de similaridad o diferencias entre las muestras en función de dichas variables.

### Análisis de abundancia diferencial



### Análisis de diversidad

##### Diversidad alfa

##### Diversidad beta

### Genes de resistencia a antibióticos

# Análisis de muestras individuales. MetaPhlAn3

# Requisitos previos

# Ejecución del análisis

# Visualización de resultados