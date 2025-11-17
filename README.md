## **Detección de Riesgo de Stroke Utilizando Machine Learning y Análisis Exploratorio**

**Descripción del Proyecto — Análisis de ACV (Stroke) con Python**

Este proyecto tiene como objetivo analizar un conjunto de datos clínicos para identificar patrones asociados al riesgo de accidente cerebrovascular (ACV o *stroke*) y construir un modelo predictivo capaz de clasificar pacientes según su probabilidad de sufrirlo.

Para ello, se utiliza el dataset **“healthcare-dataset-stroke-data.csv”**, que contiene información de pacientes como edad, género, hipertensión, enfermedades cardiacas, nivel de glucosa, IMC, estado civil, tipo de trabajo y lugar de residencia, entre otros.

El proyecto incluye:


##  **1. Exploración del Dataset**

Se realiza una inspección completa del conjunto de datos:

* Vista previa de las primeras filas
* Tipos de variables
* Estadísticos descriptivos
* Distribución de clases (casos con y sin ACV)

Esto permite comprender la estructura del dataset y detectar desbalanceo entre clases, valores faltantes o inconsistencias.


##  **2. Gráficos y Análisis Descriptivo**

Se implementa un dashboard interactivo en **Streamlit** que muestra visualizaciones clave para entender las relaciones entre variables:

* **Boxplot de edad por presencia de ACV**
  → Permite observar si los pacientes con ACV tienden a ser mayores.

* **Distribución de niveles de glucosa por ACV**
  → Útil para identificar si la glucosa elevada se asocia al riesgo de ACV.

* **Frecuencia de ACV en el dataset**
  → Muestra el fuerte desbalance de clases (muy pocos casos de ACV), lo cual impacta en el entrenamiento de modelos.

Estas visualizaciones ayudan a entender el comportamiento de las variables más importantes.


##  **3. Modelo Predictivo**

Se construye un sistema de machine learning basado en un **RandomForestClassifier**, integrado dentro de un pipeline con:

* **Preprocesamiento automático**

  * Escalado de variables numéricas
  * One-Hot Encoding para variables categóricas

* **Entrenamiento con estratificación** para evitar sesgos en clases desbalanceadas

* **Evaluación del desempeño** mediante:

  * Matriz de confusión
  * Métrica ROC-AUC
  * Reporte de clasificación (precision, recall, f1-score)

El modelo permite estimar la probabilidad de ACV según los factores clínicos del paciente.

---

##  **4. Interfaz Web con Streamlit**

El archivo `index.py` genera un dashboard completamente interactivo donde el usuario puede:

* Navegar entre pestañas del dataset, gráficos y modelo
* Visualizar resultados actualizados
* Entrenar el modelo con un solo clic
* Interpretar métricas y gráficos generados dinámicamente

Esto convierte el análisis en una herramienta accesible incluso para personas sin experiencia técnica.


##  **5. Estructura del Proyecto**



##  **Objetivo General**

Aplicar un modelo machine learning sobre datos clínicos provenientes de Australia, con el fin de identificar qué población es más propensa a sufrir ataques cerebrovasculares.


 ## **Tecnologías utilizadas**

* Python
* Pandas
* NumPy
* Seaborn y Matplotlib
* Scikit-Learn
* Streamlit
