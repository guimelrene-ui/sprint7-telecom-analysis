# sprint7-telecom-analysis
📡 ConnectaTel --- Análisis de Uso y Segmentación de Clientes

🎯 Objetivo del proyecto

El objetivo de este proyecto es analizar el comportamiento de los
clientes de ConnectaTel a partir de sus datos demográficos y
registros de uso. El análisis busca detectar problemas de calidad de
datos, estudiar los patrones de llamadas y mensajes, identificar valores
atípicos y segmentar a los clientes por edad y nivel de uso para generar
insights útiles para la toma de decisiones.

🗂️ Datasets utilizados

El análisis utiliza tres archivos CSV:

users.csv: información de los usuarios, como identificador,
edad, ciudad, plan y fecha de registro.

usage.csv: registros de uso de los clientes, incluyendo
llamadas, mensajes, duración y fecha.

plans.csv: información relacionada con los planes disponibles
de ConnectaTel.

Los nombres o rutas de los archivos deben coincidir con los utilizados
en el notebook.

🧩 Etapas del análisis

El proyecto se desarrolló siguiendo las siguientes etapas:

Carga y exploración inicial

Importación de librerías.

Lectura de los tres archivos CSV.

Revisión de las primeras filas, dimensiones y tipos de datos.

Calidad y limpieza de datos

Identificación de valores nulos.

Cálculo del porcentaje de valores faltantes.

Revisión de variables numéricas y categóricas.

Identificación y corrección de valores sentinels.

Conversión y validación de fechas.

Análisis de valores faltantes en duration y length según el
tipo de actividad.

Construcción del perfil de usuario

Agregación de usage por user_id.

Cálculo de cantidad de mensajes, cantidad de llamadas y minutos
acumulados.

Integración de las métricas de uso con la información de
clientes.

Análisis exploratorio

Estadísticas descriptivas.

Distribución de usuarios por plan.

Histogramas de edad, mensajes, llamadas y minutos de llamada.

Comparación visual de las distribuciones entre planes.

Análisis de outliers

Creación de boxplots.

Identificación de valores extremos.

Cálculo de límites mediante el método IQR.

Evaluación de si los valores atípicos debían conservarse o
eliminarse.

Segmentación de clientes

Segmentación por nivel de uso: Bajo uso, Uso medio y
Alto uso.

Segmentación por edad: Joven, Adulto y Adulto Mayor.

Visualización de los segmentos.

Cruce entre grupo de edad y nivel de uso.

Insights ejecutivos

Interpretación de los principales patrones encontrados.

Identificación de segmentos relevantes para ConnectaTel.

Recomendaciones orientadas a planes, clientes de alto consumo y
oportunidades comerciales.

▶️ Cómo ejecutar el notebook

Opción 1: Google Colab

Descarga o clona este repositorio.

Accede a Google Colab.

Selecciona Archivo → Abrir notebook.

En la pestaña GitHub, pega la URL de este repositorio;
alternativamente, utiliza la opción Subir para abrir el archivo
.ipynb.

Si los CSV no están incluidos en el entorno, súbelos a la sesión de
Colab.

Verifica que las rutas utilizadas en pd.read_csv() coincidan con
la ubicación de los archivos.

Ejecuta las celdas en orden desde el inicio.

Opción 2: Jupyter Notebook local

Se requiere Python y las librerías principales del proyecto:

pip install pandas numpy matplotlib seaborn jupyter

Después, desde la carpeta del proyecto:

jupyter notebook

Abre el archivo .ipynb y ejecuta las celdas en orden.

🔄 Guía breve de reproducción

Para reproducir el análisis:

Mantén disponibles los archivos users.csv, usage.csv y
plans.csv.

Abre el notebook en Google Colab o Jupyter Notebook.

Instala o importa pandas, numpy, matplotlib y seaborn.

Ajusta las rutas de los CSV si es necesario.

Ejecuta las celdas secuencialmente para conservar las
transformaciones realizadas sobre los DataFrames.

Comprueba la limpieza de sentinels, valores nulos y fechas antes de
continuar.

Genera la tabla agregada por usuario y construye user_profile.

Ejecuta las estadísticas, histogramas y boxplots.

Calcula los límites IQR y revisa los valores atípicos.

Ejecuta la segmentación por edad y nivel de uso.

Revisa los resultados y conclusiones ejecutivas al final del
notebook.

🛠️ Tecnologías utilizadas

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook / Google Colab

📌 Nota de reproducibilidad

Los resultados dependen de utilizar los mismos datasets y de ejecutar
las celdas en el orden establecido. Si se modifican los archivos
originales, los criterios de limpieza o las reglas de segmentación, los
resultados pueden variar.

📊 Principales resultados

El análisis permitió identificar que el Uso medio es el segmento
predominante y que los Adultos constituyen el grupo de edad más
numeroso. La combinación Adulto + Uso medio concentra 1,500 usuarios.
También se identificaron valores atípicos de consumo que se conservaron
al considerarse comportamientos plausibles de clientes con mayor
actividad.

Para determinar qué segmento genera mayor rentabilidad sería necesario
complementar este análisis con información financiera, como ingresos,
costos y margen por cliente o plan.
