# Diabetes Classification | Machine Learning Project

Proyecto de Machine Learning enfocado en la clasificación binaria de indicadores de diabetes y prediabetes mediante técnicas de análisis exploratorio, ingeniería de atributos, entrenamiento, optimización y explicabilidad de modelos.

## Objetivo del proyecto

Desarrollar y comparar modelos de clasificación supervisada capaces de distinguir entre personas que reportan prediabetes o diabetes y personas que no reportan ninguna de estas condiciones.

El objetivo es evaluar el potencial de los modelos como herramientas exploratorias de priorización para iniciativas de prevención y salud pública.

**Tipo de problema:** clasificación binaria.

**Variable objetivo:** `target_binario`.

- `0`: sin diabetes reportada.
- `1`: prediabetes o diabetes reportada.

La variable se construye a partir de `Diabetes_012`, agrupando las clases originales 1 y 2 en una única clase positiva.

## Dataset

- Registros: 253.680
- Variables originales: 22
- Valores nulos: 0
- Registros duplicados identificados: 23.899
- Proporción de clase positiva: 15,76 %
- Proporción de clase negativa: 84,24 %

El conjunto contiene indicadores de salud, hábitos, condiciones preexistentes y variables sociodemográficas.

El proyecto utiliza el archivo 4_classification_diabetes.csv, proporcionado como material de estudio durante la cursada.

El dataset contiene registros relacionados con indicadores de salud y factores de riesgo asociados a la diabetes.

Nota: El archivo se utiliza exclusivamente con fines educativos y académicos. Su redistribución está sujeta a las condiciones de uso establecidas por el curso.

## Metodología

### 1. Análisis exploratorio de datos (EDA)

- Análisis de dimensiones y tipos de variables.
- Control de valores nulos y duplicados.
- Estadística descriptiva.
- Distribución de la variable objetivo.
- Análisis de variables relacionadas con edad, BMI y salud general.
- Visualización de distribuciones y correlaciones.

### 2. Ingeniería de atributos

Se incorporaron variables derivadas para enriquecer la representación de los datos:

- `BMI_categoria`: categorización del índice de masa corporal.
- `carga_comorbilidad`: indicador construido a partir de hipertensión, colesterol alto, antecedentes de accidente cerebrovascular y enfermedad cardíaca.

También se conservaron variables socioeconómicas como `Education` e `Income`.

### 3. Entrenamiento y optimización

Se compararon cuatro enfoques:

- Dummy Classifier: baseline de referencia.
- Regresión logística.
- Árbol de decisión optimizado.
- XGBoost optimizado.

Se utilizó `GridSearchCV` con validación cruzada estratificada de 3 folds para optimizar el recall de la clase positiva.

La evaluación final se realizó con una partición estratificada del 80 % para entrenamiento y 20 % para prueba, utilizando un umbral de clasificación de 0,50.

### 4. Evaluación de modelos

Se utilizaron las siguientes métricas:

- Accuracy.
- Balanced Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- PR-AUC.
- Matriz de confusión.

## Resultados

Resultados de la ejecución registrada en el notebook:

| Modelo | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| XGBoost | 0,7209 | 0,3350 | **0,7832** | 0,4693 | **0,8235** | **0,4578** |
| Árbol de decisión | 0,7183 | 0,3308 | 0,7699 | 0,4628 | 0,8131 | 0,4353 |
| Regresión logística | **0,7306** | **0,3414** | 0,7637 | **0,4719** | 0,8186 | 0,4460 |
| Dummy Classifier | 0,8424 | 0,0000 | 0,0000 | 0,0000 | 0,5000 | 0,1576 |

### Modelo seleccionado: XGBoost

De acuerdo con el criterio de selección definido, se priorizó XGBoost por obtener el mayor recall de la clase positiva: **78,32 %**.

Esto significa que identificó aproximadamente 78 de cada 100 registros positivos del conjunto de prueba.

Su matriz de confusión fue:

| | Predicción negativa | Predicción positiva |
|---|---:|---:|
| Real negativa | 30.313 | 12.428 |
| Real positiva | 1.733 | 6.262 |

La regresión logística obtuvo el mejor F1-score y precision, por lo que representa una alternativa competitiva cuando se busca un mayor equilibrio entre falsos positivos y falsos negativos.

El baseline Dummy alcanzó un accuracy de 84,24 %, pero no identificó ningún caso positivo. Esto demuestra por qué accuracy no es suficiente para evaluar modelos con clases desbalanceadas.

## Explicabilidad del modelo: SHAP

Se utilizó SHAP (`TreeExplainer`) para interpretar las contribuciones de las variables al comportamiento global de XGBoost, trabajando sobre una muestra de hasta 1.500 observaciones del conjunto de prueba.

Las variables con mayor importancia global según `mean(|SHAP|)` fueron:

| Variable | Mean absolute SHAP |
|---|---:|
| GenHlth | 0,547437 |
| carga_comorbilidad | 0,421613 |
| Age | 0,371191 |
| BMI | 0,307153 |
| HighBP | 0,134770 |
| Income | 0,121586 |

Estos resultados describen qué variables utiliza el modelo para generar sus predicciones. No representan relaciones causales ni efectos clínicos.

## Conclusiones

El proyecto permitió comparar distintos algoritmos de clasificación frente a un problema con desbalance de clases.

XGBoost presentó el mejor recall, ROC-AUC y PR-AUC de los modelos evaluados, por lo que fue seleccionado según el objetivo de reducir falsos negativos.

Sin embargo, su precision de 33,50 % evidencia una cantidad considerable de falsos positivos. Por este motivo, sería necesario evaluar distintos umbrales de clasificación y analizar el equilibrio entre sensibilidad y precisión antes de considerar cualquier aplicación práctica.

El análisis SHAP permitió identificar la salud general, la carga de comorbilidad, la edad y el BMI como las variables de mayor contribución global al modelo.

## Limitaciones y uso responsable

- La variable objetivo agrupa prediabetes y diabetes, por lo que no permite diferenciarlas.
- Los datos son observacionales y autorreportados.
- Se identificaron registros duplicados; su impacto debe evaluarse mediante un análisis de sensibilidad.
- Existe desbalance de clases.
- La validación realizada es interna y no garantiza generalización a otras poblaciones.
- SHAP explica el comportamiento del modelo, pero no demuestra causalidad.
- Para cualquier aplicación real se necesitarían validación externa, evaluación de equidad y calibración.

**Este proyecto tiene fines académicos y exploratorios. No constituye una herramienta diagnóstica y no debe utilizarse para decisiones clínicas individuales.**

## Tecnologías utilizadas

- Python
- Pandas y NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Jupyter Notebook

Proyecto académico de Machine Learning | Clasificación binaria | Data Science
