Welcome to the TitanicDataCleaning wiki!

Este Repositorio contiene los datos generales para este proyecto, **Practica 2** de la asignatura M2.851 - Tipología y ciclo de vida de los datos del Master en Ciencia de Datos de la Universitat Oberta de Catalunya en el periodo 2020-2021.

__Desarrollado por los alumnos Francisco Javier Melchor y Enrique Otero.__  

# Presentación
En esta práctica se elabora un caso práctico orientado a aprender a identificar los datos relevantes para un proyecto analítico y usar las herramientas de integración, limpieza, validación y análisis de las mismas. Para hacer esta práctica tendréis que trabajar en grupos de 2 personas. Tendréis que entregar un solo archivo con el enlace Github ([GitHub](https://github.com)) donde se encuentren las soluciones incluyendo los nombres de los componentes del equipo. Podéis utilizar la Wiki de Github para describir vuestro equipo y los diferentes archivos que corresponden a vuestra entrega. Cada miembro del equipo tendrá que contribuir con su usuario Github. Aunque no se trata del mismo enunciado, los siguientes ejemplos de ediciones anteriores os pueden servir como guía:
- Ejemplo: https://github.com/Bengis/nba-gap-cleaning
- Ejemplo complejo (archivo adjunto).

# Competencias
En esta práctica se desarrollan las siguientes competencias del Máster de Data Science:  

A. Capacidad de analizar un problema en el nivel de abstracción adecuado a cada situación y aplicar las
habilidades y conocimientos adquiridos para abordarlo y resolverlo.  

B.Capacidad para aplicar las técnicas específicas de tratamiento de datos (integración, transformación,
limpieza y validación) para su posterior análisis.  

# Objetivos
Los objetivos concretos de esta práctica son:
1. Aprender a aplicar los conocimientos adquiridos y su capacidad de resolución de problemas en entornos
nuevos o poco conocidos dentro de contextos más amplios o multidisciplinares.
2. Saber identificar los datos relevantes y los tratamientos necesarios (integración, limpieza y validación)
para llevar a cabo un proyecto analítico.
3. Aprender a analizar los datos adecuadamente para abordar la información contenida en los datos.
4. Identificar la mejor representación de los resultados para aportar conclusiones sobre el problema
planteado en el proceso analítico.
5. Actuar con los principios éticos y legales relacionados con la manipulación de datos en Tipología y ciclo
de vida de los datos Práctica 2 pág 2 función del ámbito de aplicación.
6. Desarrollar las habilidades de aprendizaje que les permitan continuar estudiando de un modo que
tendrá que ser en gran medida autodirigido o autónomo.
7. Desarrollar la capacidad de búsqueda, gestión y uso de información y recursos en el ámbito de la ciencia
de datos.

# Descripción de la Práctica a realizar
El objetivo de esta actividad será el tratamiento de un dataset, que puede ser el creado en la práctica 1 o
bien cualquier dataset libre disponible en Kaggle (https://www.kaggle.com). Algunos ejemplos de dataset
con los que podéis trabajar son:  

- Red Wine Quality (https://www.kaggle.com/uciml/red-wine-quality-cortez-et-al-2009)  
- Titanic: Machine Learning from Disaster (https://www.kaggle.com/c/titanic)  

El último ejemplo corresponde a una competición activa de Kaggle de manera que, opcionalmente, podéis
aprovechar el trabajo realizado durante la práctica para entrar en esta competición.

# Descripcion del dataset.
Para nuestra practica especifica hemos elegido el dataset asociado al ejemplo de Kaggle:  
__Titanic: Machine Learnin from Disaster__  

El hundimiento del Titanic es uno de los naufragios más trágicos de la historia.  

El 15 de abril de 1912, durante su viaje inaugural, el RMS Titanic, ampliamente considerado “insumergible”,
se hundió tras chocar con un iceberg. Desafortunadamente, no había suficientes botes salvavidas para todos a
bordo, lo que resultó en la muerte de 1502 de los 2224 pasajeros y la tripulación.  

Si bien hubo algún elemento de suerte involucrado en sobrevivir, parece que algunos grupos de personas
tenían más probabilidades de sobrevivir que otros.  

En este desafío, se pide crear un modelo predictivo que responda a la pregunta: “¿Qué tipo de personas
tenían más probabilidades de sobrevivir?” utilizando datos de pasajeros (es decir, nombre, edad, sexo,
clase socioeconómica, etc.). En términos de análitica se trata de un problema de clasificación, esto es, usar
esas variables independientes para predecir la categoría a la que pertenece cada registro, o, dicho de otra
manera, predecir si un pasajero dado va a sobrevivir o no.  

El enlace de descarga de este ejemplo contiene tres ficheros:  

1. __train.csv.__ Se trata del dataset test sobre el que entrenamos a nuestros modelos de analítica.
2. __test.csv.__ Es el dataset donde probamos, con nuevos datos, nuestros modelos de analítica. Para este caso no se incluye el resultado (variable dependiente Survived) ya que es el objetivo del concurso.
3. __gender_submission.csv.__ Contiene un ejemplo de como debe presentarse el formato de salida con el resultado de nuestros modelos. Se trata de un conjunto de predicciones que asumen que todas y solo mujeres sobreviven.  

Según los datos proporcionados en la web de Kaggle, las variables de los datasets son:


| __Variable__ | __Definition__ | __Key__ | 
|:-------------|:---------------|:------- |
| __Survived__ | If passenger survived | 0 = No, 1 = Yes |
| __Pclass__ | Ticket Class | 1 = 1st, 2 = 2nd, 3 = 3rd |
| __Sex__ | Passenger Sex | |
| __Age__ | Passenger Age in years | |
| __SibSp__ | Number of sibings/spouses of the passenger aboard the Titanic | |
| __Parch__ | Number of parents/children of the passenger aboard the Titanic | |
| __Ticket__ | Ticket number | |
| __Fare__ | Passenger fare | |
| __Cabin__ | Cabin Number | |
| __Embarked__ | Port of Embarkation | |  

# Estrategias y Analisis aplicados

Se han planteado y desarrollado 2 tipos de estrategias de analisis de los datos:  

1. __Analisis estadistico inferencial__ centrado en 2 contrastes de Hipotesis.  

2. __Modelizacion predictiva__ aplicando 3 modelos de clasificacion (regresion logistica, Random Forest y
Support Vector Machine - SVM).  

# Descripcion de Ficheros y Carpetas del Repositorio

Este Repositorio de GitHub contiene la siguiente estructura de carpetas y ficheros:

- Fichero __M2.851_20201_Practica2.pdf__. Es el enunciado de la practica con las preguntas y formato de los documentos a entrear entre otras cosas.

- Fichero __M2851 - Tipología y ciclo de vida de los datos - Practica2 FM-EO.Rmd__. Se trata del fichero en formato R Markdown con el ejercicio completo, incluyendo el codigo R, comentarios y respuestas a todas y cada una de las preguntas del enunciado.

- Fichero __M2851---Tipología-y-ciclo-de-vida-de-los-datos---Practica2-FM-EO.pdf__. Es el fichero pdf que general el fichero R Markdown anterior y contiene a memoria completa de la practica, incluyendo tambien el codigo R, comentarios y respuestas a todas y cada una de las preguntas del enunciado.

- Fichero __M2851 - Tipología y ciclo de vida de los datos - Practica2 FM-EO.R__. Es un fichero similar a los dos anteriores aunque solo contiene el codigo R de la practica completa.

- Carpeta __Data__. Contiene los ficheros originales descargados de Kaggle y usados en nuestros analisis.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__train.csv.__ Se trata del dataset test sobre el que entrenamos a nuestros modelos de analítica.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__test.csv.__ Es el dataset donde probamos, con nuevos datos, nuestros modelos de analítica. Para este caso no se incluye el resultado (variable dependiente Survived) ya que es el objetivo del concurso.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__gender_submission.csv.__ Contiene un ejemplo de como debe presentarse el formato de salida con el resultado de nuestros modelos. Se trata de un conjunto de predicciones que asumen que todas y solo mujeres sobreviven.  

- Carpeta __DataSetsResults__. Contiene los ficheros tras aplicar todos los procesos de limpieza y selección y previamente a aplicar los modelos de clasificación:

__Es importante adelantar aquí que, para poder evaluar el rendimiento de nuestros modelos, el fichero original de Kaggle (__train.csv.__) se ha particionado a su vez en subsets de entrenamiento y prueba. Debido fundamentalmente a que el fichero de prueba en Kaggle (__test.csv.__) no incluia el resultado y por lo tanto no es valido para verificar el rendimiento de los modelos de clasificación.??  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__ttc_train_clean.csv__ Es el fichero final limpio usado para el entrenamiento de nuestros modelos de clasificación.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__ttc_test_clean.csv__ Es el fichero final limpio usado para verificar el rendimiento de nuestros modelos de clasificación.  

Adicionalmente en esta carpeta se incluye el fichero __Kaggle_test_results.csv__ que es nuestro resultado de clasificación para el problema de Kaggle.
