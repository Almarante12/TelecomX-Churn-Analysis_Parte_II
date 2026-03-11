# TelecomX-Churn-Analysis
# 📊 TelecomX -- Análisis de Evasión de Clientes (Churn Analysis)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

------------------------------------------------------------------------

# 📑 Tabla de Contenidos

1.  Descripción del Proyecto\
2.  Objetivos\
3.  Estructura del Proyecto\
4.  Dataset\
5.  Tecnologías Utilizadas\
6.  Instalación y Ejecución\
7.  Preparación y Limpieza de Datos\
8.  Análisis Exploratorio de Datos\
9.  Visualizaciones\
10. Insights Principales\
11. Recomendaciones Estratégicas\
12. Posibles Problemas y Soluciones\
13. Contribuciones\
14. Licencia\
15. Autor

------------------------------------------------------------------------

# 📌 Descripción del Proyecto

La **evasión de clientes (Churn)** es uno de los principales desafíos en
las empresas de telecomunicaciones. Cuando un cliente cancela su
servicio, la empresa pierde ingresos y aumenta el costo de adquisición
de nuevos clientes.

Este proyecto analiza los datos de clientes de **TelecomX** con el
objetivo de identificar patrones asociados con la cancelación del
servicio. A través de técnicas de **limpieza de datos, análisis
exploratorio y visualización**, se busca comprender el comportamiento de
los clientes y detectar factores que influyen en la evasión.

El análisis fue desarrollado utilizando **Python en Google Colab**,
aplicando herramientas comunes en ciencia de datos.

------------------------------------------------------------------------

# 🎯 Objetivos

-   Comprender el comportamiento de los clientes de TelecomX.
-   Identificar factores asociados con la **evasión de clientes
    (Churn)**.
-   Realizar **limpieza y transformación de datos** para mejorar la
    calidad del dataset.
-   Desarrollar un **Análisis Exploratorio de Datos (EDA)**.
-   Generar **visualizaciones que permitan identificar patrones
    relevantes**.
-   Proponer **recomendaciones estratégicas para mejorar la retención de
    clientes**.

------------------------------------------------------------------------

# 📂 Estructura del Proyecto

TelecomX-Churn-Analysis │ ├── TelecomX_Analysis.ipynb\
│ Notebook principal con: │ - Importación de datos\
│ - Limpieza y transformación\
│ - Análisis exploratorio\
│ - Visualizaciones\
│ - Conclusiones\
│ ├── TelecomX_Data.json\
│ Dataset original utilizado para el análisis\
│ ├── TelecomX_diccionario.md\
│ Diccionario de datos con descripción de las variables\
│ └── README.md\
Documentación completa del proyecto

------------------------------------------------------------------------

# 📊 Dataset

El dataset contiene información sobre los clientes de TelecomX,
incluyendo:

-   Información demográfica
-   Servicios contratados
-   Facturación
-   Tipo de contrato
-   Método de pago
-   Indicador de cancelación del servicio

## Variables principales

  Variable          Descripción
  ----------------- -----------------------------------------------------
  customerID        Identificador único del cliente
  gender            Género del cliente
  SeniorCitizen     Indica si el cliente es adulto mayor
  Partner           Indica si el cliente tiene pareja
  Dependents        Indica si el cliente tiene dependientes
  tenure            Tiempo que el cliente ha permanecido con la empresa
  PhoneService      Servicio telefónico
  InternetService   Tipo de servicio de internet
  Contract          Tipo de contrato
  PaymentMethod     Método de pago
  MonthlyCharges    Cargo mensual
  TotalCharges      Total pagado por el cliente
  Churn             Indica si el cliente canceló el servicio

------------------------------------------------------------------------

# 🛠 Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando:

-   Python 3
-   Google Colab
-   Pandas
-   Matplotlib

------------------------------------------------------------------------

# ⚙ Instalación y Ejecución

## 1️⃣ Clonar el repositorio

git clone https://github.com/Almarante12/TelecomX-Churn-Analysis.git

## 2️⃣ Instalar dependencias

pip install pandas matplotlib

## 3️⃣ Ejecutar el proyecto

Abrir el archivo:

TelecomX_Analysis.ipynb

y ejecutarlo en **Google Colab o Jupyter Notebook**.

------------------------------------------------------------------------

# 🧹 Preparación y Limpieza de Datos

Antes de realizar el análisis se realizaron varios pasos de preparación:

-   Importación del dataset desde un archivo JSON.
-   Exploración inicial de la estructura del dataset.
-   Verificación de tipos de datos.
-   Conversión de la columna **TotalCharges** a tipo numérico.
-   Identificación y tratamiento de valores faltantes.
-   Eliminación de registros duplicados.
-   Creación de una nueva variable **Cuentas_Diarias** a partir de los
    cargos mensuales.
-   Estandarización de algunas variables categóricas.

Estos pasos permitieron obtener un dataset consistente y listo para el
análisis.

------------------------------------------------------------------------

# 📈 Análisis Exploratorio de Datos

El análisis exploratorio permitió comprender mejor la distribución de
las variables y su relación con la evasión de clientes.

Se analizaron tres aspectos principales:

### Distribución de la evasión

Resultados aproximados:

-   **73% de los clientes permanecen**
-   **27% de los clientes cancelan**

Esto indica que aproximadamente **1 de cada 4 clientes abandona el
servicio**.

### Variables categóricas analizadas

-   Género
-   Tipo de contrato
-   Método de pago
-   Servicio de internet
-   Soporte técnico

### Variables numéricas analizadas

-   Tenure
-   MonthlyCharges
-   TotalCharges
-   Cuentas_Diarias

El análisis mostró diferencias claras entre clientes que cancelan y los
que permanecen.

------------------------------------------------------------------------

# 📊 Visualizaciones

Durante el análisis se generaron gráficos como:

-   Distribución de evasión de clientes
-   Evasión por tipo de contrato
-   Evasión por método de pago
-   Evasión por servicio de internet
-   Comparación de variables numéricas según evasión

Estas visualizaciones permiten identificar patrones importantes en los
datos.

------------------------------------------------------------------------

# 💡 Insights Principales

-   Aproximadamente **26‑27% de los clientes cancelan el servicio**.
-   Los **contratos mensuales presentan mayor tasa de evasión**.
-   Los clientes con **menor antigüedad** tienden a cancelar más.
-   Algunos **métodos de pago muestran mayor relación con la evasión**.
-   El nivel de **gasto mensual puede influir en la cancelación**.

------------------------------------------------------------------------

# 🚀 Recomendaciones Estratégicas

A partir del análisis se sugieren las siguientes acciones:

-   Incentivar **contratos a largo plazo**.
-   Crear **programas de fidelización para nuevos clientes**.
-   Evaluar estrategias de precios para planes con cargos altos.
-   Fortalecer el **soporte técnico y atención al cliente**.
-   Implementar modelos predictivos para detectar clientes con riesgo de
    evasión.

------------------------------------------------------------------------

# ⚠ Posibles Problemas y Soluciones

### Error al convertir valores numéricos

pd.to_numeric(columna, errors='coerce')

### Valores faltantes en TotalCharges

df\['TotalCharges'\] =
df\['TotalCharges'\].fillna(df\['TotalCharges'\].median())

------------------------------------------------------------------------

# 🤝 Contribuciones

Las contribuciones son bienvenidas.\
Puedes contribuir de las siguientes formas:

-   Reportando problemas (issues)
-   Proponiendo mejoras
-   Enviando pull requests

------------------------------------------------------------------------

# 📄 Licencia

Este proyecto se comparte con fines educativos y de análisis de datos.

------------------------------------------------------------------------

# 👨‍💻 Autor

Proyecto desarrollado como parte de un ejercicio de **Análisis de Datos
enfocado en evasión de clientes (Churn Analysis)** utilizando Python.

git clone https://github.com/Almarante12/TelecomX-Churn-Analysis.git

