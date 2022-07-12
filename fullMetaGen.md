# Introducción

*fullMetaGen* es un pipeline diseñado para el análisis completo de muestras metagenómicas obtenidas mediante estrategia shallow shotgun (WGS). Es un análisis compuesto de dos partes principales en función de la cantidad de muestras que se analizan en cada parte. En primer lugar se realiza un análisis colectivo de las muestras agrupadas para posteriormente completar el análisis con análisis filogenéticos y taxonómicos de cada muestra individual. 

## Análisis colectivo de muestras. Qiime2 x Shallow shotgun.

El análisis de muestras metagenómicas está compuesto por **4 partes principales** de las que se obtiene una caracterización general de una o varias poblaciones microbianas obtenidas de muestras de distintas procedencias y naturalezas. Para realizar esta parte del análisis se ha utilizado el software [Qiime2](https://github.com/qiime2/), un framework especializado a través del cual se ejecutan distintos [plugins](https://library.qiime2.org/plugins/) para la realización de las etapas del análisis. 

Qiime2 es un software desarrollado para el análisis de muestras 16S, mientras que este pipeline se ha diseñado para el análisis de muestras obtenidas mediante shotgun sequencing. Las diferencias se han tratado de solventar *utilizando una base de datos de secuencias de referencia diferente a la predeterminada* con el fin de realizar alineamientos y búsqueda de OTUs frente a genomas completos de referencia y no solamente frente a secuencias 16S.

#### Análisis taxonómico

El análisis taxonómico permite conocer la *composición taxonómica* de las muestras a nivel de especie. La principal diferencia que existe entre el análisis taxonómico colectivo e individual reside en que a nivel colectivo se pueden presentar las muestras en conjunto en función de las distintas variables estudiadas con el fin de observar patrones de similaridad o diferencias entre las muestras en función de dichas variables.

#### Análisis de abundancia diferencial

Para referir la presencia de una especie en una muestra o población, se utiliza el concepto de *abundancia relativa*. A la hora de trabajar con proporciones existe un problema principal: **si cambia la abundancia relativa de una especie, cambia la de todas las demás**. La proporción es un término cuyo valor depende directamente de la cantidad que tengan las distintas especies en la muestra, y a la hora de normalizar un valor proporcional que ha cambiado, se normalizan todos los demás de la misma muestra provocando cambios que realmente no se han producido. Para solventar este problema se realiza un análisis de abundancia diferencial. 

#### Análisis de diversidad

Uno de los principales indicadores de la riqueza de las muestras, que complementa al análisis taxonómico es la **diversidad alfa y beta**. El análisis de diversidad permite cuantificar en función de distintos índices la cantidad de especies que hay en una muestra o población (diversidad alfa) o entre distintas muestras o poblaciones (diversidad beta).

## Análisis de muestras individuales. MetaPhlAn3 y ResFinder.

En el análisis de las distintas muestras de forma individual se presentan tres etapas principales: el análisis filogenético, análisis taxonómico y análisis de genes de resistencia a antibióticos. El análisis filogenético y taxonómico se realiza mediante la herramienta desarrollada por la Universidad de Harvard [MetaPhlAn3](https://github.com/biobakery/biobakery/wiki/metaphlan3), la cual realiza un perfil taxonómico de una o varias muestras metagenómicas obtenidas por shallow shotgun, y a partir de este perfil taxonómico se pueden realizar representaciones del árbol filogenético de las especies presentes en la muestra mediante el software [Krona](https://github.com/marbl/Krona) o [GraPhlAn](https://github.com/biobakery/graphlan). Para el análisis de genes de resistencia a antibióticos se utiliza el software [ResFinder](https://github.com/cadms/resfinder), el cual identifica genes total o parcialmente identificados en el genoma de las distintas especies microbianas presentes en las muestras. 

# Requisitos previos

## Anaconda

Para instalar Anaconda o Miniconda en Linux son necesarios los siguientes pasos:

1. Descargar el último shell script con el instalador

`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`

2. Hacer el script descargado ejecutable

`chmod +x Miniconda3-latest-Linux-x86_64.sh`

3. Ejecutar el script de instalación

`/Miniconda3-latest-Linux-x86_64.sh`

4. *Cleanup* opcional

`rm Miniconda3-latest-Linux-x86_64.sh`

5. Testear la instalación

`conda update conda`

## Qiime2

En este [link](https://docs.qiime2.org/2022.2/install/native/) se explica cómo se realiza la instalación nativa de Qiime2 mediante la terminal de comandos de Linux. 

1. Descargar el archivo .yml para crear el entorno virtual

`wget https://data.qiime2.org/distro/core/qiime2-2022.2-py38-linux-conda.yml`

2. Crear el entorno virtual

`conda env create -n qiime2-2022.2 --file qiime2-2022.2-py38-linux-conda.yml`

3. *Cleanup* opcional

`rm qiime2-2022.2-py38-linux-conda.yml`

4. Activar el entorno de Qiime2

`conda activate qiime2-2022.2`

5. Testear la instalación

`qiime --help`

## MetaPhlAn3

Para la instalación de MetaPhlAn3 hay dos opciones, o bien realizar la instalación manualmente o mediante el script `install_metaphlan.sh`. Para la instalación manual son necesarios los siguientes pasos:

1. Crear entorno virtual

`conda create -n biobakery3 python=3.7`

2. Activar el entorno virtual

`conda activate biobakery3`

3. Actualizar los canales

`conda config --add channels defaults`

`conda config --add channels bioconda`

4. Instalar metaphlan

`conda install -c bioconda metaphlan`

# Ejecución del análisis

# Visualización de resultados