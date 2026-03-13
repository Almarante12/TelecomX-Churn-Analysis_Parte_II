# 📊 TelecomX -- Análisis y Predicción de Cancelación de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Machine
Learning](https://img.shields.io/badge/Machine-Learning-green)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

------------------------------------------------------------------------

# 📑 Tabla de Contenidos

1.  Descripción del Proyecto\
2.  Objetivos\
3.  Estructura del Proyecto\
4.  Dataset\
5.  Tecnologías Utilizadas\
6.  Preparación y Limpieza de Datos\
7.  Análisis Exploratorio de Datos (EDA)\
8.  Preparación para Machine Learning\
9.  Modelos Predictivos\
10. Evaluación de Modelos\
11. Variables más relevantes para la cancelación\
12. Insights del negocio\
13. Estrategias de retención\
14. Cómo ejecutar el proyecto\
15. Autor

------------------------------------------------------------------------

# 📌 Descripción del Proyecto

La evasión de clientes (**Churn**) representa uno de los mayores
desafíos para las empresas de telecomunicaciones. Cuando un cliente
cancela su servicio, la empresa pierde ingresos y aumenta el costo de
adquirir nuevos clientes.

Este proyecto analiza los datos de clientes de **TelecomX** con el
objetivo de identificar los factores que influyen en la cancelación del
servicio y desarrollar modelos de **Machine Learning** que permitan
predecir qué clientes tienen mayor probabilidad de abandonar la
compañía.

El análisis incluye:

-   Limpieza y preparación de datos\
-   Análisis exploratorio de datos (EDA)\
-   Ingeniería de variables\
-   Construcción de modelos predictivos\
-   Evaluación del desempeño de los modelos

------------------------------------------------------------------------

# 🎯 Objetivos

Los principales objetivos del proyecto son:

-   Analizar el comportamiento de los clientes de TelecomX.
-   Identificar los factores que influyen en la cancelación del
    servicio.
-   Preparar los datos para su uso en modelos de Machine Learning.
-   Desarrollar modelos predictivos capaces de estimar la probabilidad
    de churn.
-   Evaluar el desempeño de distintos algoritmos.
-   Proponer estrategias de retención basadas en los resultados
    obtenidos.

------------------------------------------------------------------------

# 📂 Estructura del Proyecto

TelecomX-Churn-Analysis │ ├── TelecomX_Analysis.ipynb │ Notebook
principal con todo el análisis: │ - Limpieza de datos │ - Análisis
exploratorio │ - Preparación para Machine Learning │ - Entrenamiento de
modelos │ - Evaluación de resultados │ ├── TelecomX_datos_limpios.xlsx │
Dataset procesado listo para modelos predictivos │ ├──
TelecomX_diccionario.md │ Diccionario de datos con la descripción de
variables │ └── README.md Documentación del proyecto

------------------------------------------------------------------------

# 📊 Dataset

El dataset contiene información sobre los clientes de TelecomX,
incluyendo:

-   Datos demográficos
-   Servicios contratados
-   Información de facturación
-   Tipo de contrato
-   Método de pago
-   Cancelación del servicio

### Variable objetivo

Churn

0 → Cliente permanece\
1 → Cliente cancela el servicio

------------------------------------------------------------------------

# 🛠 Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando:

-   Python
-   Google Colab
-   Pandas
-   Numpy
-   Matplotlib
-   Seaborn
-   Scikit-Learn

------------------------------------------------------------------------

# 🧹 Preparación y Limpieza de Datos

Antes de realizar el análisis se llevaron a cabo varios pasos de
preparación:

-   Importación del dataset original en formato JSON
-   Exploración de la estructura del dataset
-   Corrección de tipos de datos
-   Tratamiento de valores faltantes
-   Eliminación de duplicados
-   Eliminación de variables irrelevantes como `customerID`
-   Creación de nuevas variables como `Cuentas_Diarias`
-   Transformación de variables categóricas mediante **One-Hot
    Encoding**

Estos pasos permitieron obtener un dataset limpio y listo para el
análisis predictivo.

------------------------------------------------------------------------

# 📈 Análisis Exploratorio de Datos (EDA)

El análisis exploratorio permitió identificar patrones importantes
asociados con la cancelación.

### Distribución de la cancelación

Aproximadamente:

-   73% de los clientes permanecen
-   27% de los clientes cancelan

Esto indica un **desbalance moderado**, pero suficiente para entrenar
modelos predictivos.

### Variables categóricas relevantes

El análisis mostró que la cancelación está relacionada con:

-   Tipo de contrato
-   Método de pago
-   Servicios adicionales
-   Tipo de servicio de internet

Los clientes con **contrato mensual** presentan mayor probabilidad de
cancelar.

### Variables numéricas relevantes

Las variables numéricas también revelaron patrones importantes:

-   Clientes con **menor antigüedad (tenure)** cancelan más.
-   Los clientes que cancelan suelen tener **menor gasto total**.
-   Los cargos mensuales altos pueden aumentar el riesgo de cancelación.

------------------------------------------------------------------------

# 🤖 Preparación para Machine Learning

Antes de entrenar los modelos se realizaron varios pasos:

-   Eliminación de variables irrelevantes
-   Transformación de variables categóricas a numéricas
-   Evaluación del desbalance de clases
-   División del dataset en entrenamiento y prueba

Se utilizó una división estándar:

80% entrenamiento\
20% prueba

------------------------------------------------------------------------

# 🤖 Modelos Predictivos

Se desarrollaron dos modelos principales:

### Regresión Logística

Este modelo permite interpretar cómo cada variable afecta la
probabilidad de cancelación.

Se aplicó **normalización** para evitar que variables con mayor escala
influyan más en el modelo.

### Árbol de Decisión

Este modelo permite capturar relaciones no lineales entre las variables.

Los árboles de decisión no requieren normalización, ya que funcionan
mediante reglas de división de datos.

------------------------------------------------------------------------

# 📊 Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   Matriz de Confusión

Estas métricas permiten evaluar no solo la exactitud general, sino
también la capacidad del modelo para identificar correctamente a los
clientes que cancelan.

------------------------------------------------------------------------

# 🔎 Variables más relevantes para la cancelación

A partir del análisis de coeficientes e importancia de variables se
identificaron factores clave.

### Variables asociadas con mayor cancelación

-   Contrato mensual
-   Cargos mensuales elevados
-   Falta de soporte técnico
-   Falta de seguridad en línea
-   Método de pago electrónico

### Variables asociadas con menor cancelación

-   Mayor antigüedad del cliente
-   Contratos de largo plazo
-   Servicios adicionales activos
-   Mayor gasto acumulado

------------------------------------------------------------------------

# 💡 Insights del negocio

Los resultados indican que la cancelación está fuertemente relacionada
con:

1.  Tipo de contrato\
2.  Antigüedad del cliente\
3.  Costo del servicio\
4.  Servicios complementarios

Los clientes nuevos con contratos mensuales presentan mayor riesgo de
cancelación.

------------------------------------------------------------------------

# 🚀 Estrategias de Retención

Basado en el análisis realizado, se proponen las siguientes estrategias:

### Incentivar contratos de largo plazo

Ofrecer beneficios o descuentos para clientes que migren a contratos
anuales.

### Retención temprana

Implementar programas de fidelización para clientes nuevos.

### Optimización de precios

Revisar planes con cargos elevados para mejorar la percepción de valor.

### Promoción de servicios adicionales

Servicios como soporte técnico y seguridad en línea ayudan a reducir la
cancelación.

------------------------------------------------------------------------

# ▶ Cómo Ejecutar el Proyecto

1.  Clonar el repositorio

git clone https://github.com/Almarante12/TelecomX-Churn-Analysis.git

2.  Instalar dependencias

pip install pandas numpy matplotlib seaborn scikit-learn

3.  Abrir el notebook

TelecomX_Analysis.ipynb

y ejecutar las celdas en Google Colab o Jupyter Notebook.

------------------------------------------------------------------------

# 👨‍💻 Autor

Proyecto desarrollado como parte de un análisis de datos enfocado en la
**predicción de cancelación de clientes (Churn Prediction)** utilizando
técnicas de Machine Learning.
