# Predicción de Recuperación de Oro — Proyecto de Machine Learning

## Descripción General

Este proyecto tiene como objetivo **predecir la eficiencia de recuperación de oro** en un proceso metalúrgico de varias etapas (Rougher → Cleaner → Final).  
El modelo busca optimizar el control del proceso al estimar las variables objetivo:

- `rougher.output.recovery`
- `final.output.recovery`

La métrica oficial de evaluación es **sMAPE (Symmetric Mean Absolute Percentage Error)**, y el puntaje total combina ambas predicciones:

> sMAPE_combined = 0.25 × sMAPE(rougher) + 0.75 × sMAPE(final)

---

## Flujo de Trabajo

### Preparación y Limpieza de Datos

- Se integraron y validaron tres fuentes (`train`, `test`, `full`).
- Se eliminaron **valores centinela** (≈ −800 a −200) y negativos imposibles.
- Se aplicó **imputación controlada**:
  - `feed_*` y `*_air` → _forward fill_ en entrenamiento, mediana en prueba.
  - Reactivos (`sulfate`, `xanthate`, `depressant`) → mediana.
- Se validó la **consistencia temporal y física** de los datos.

### Análisis Exploratorio (EDA)

- Distribuciones normales en las variables objetivo con pocos valores extremos.
- El tamaño de partícula (`feed_size`) mostró **consistencia entre train y test**, validando la comparabilidad.
- Las concentraciones de metales evolucionaron lógicamente:
  - Oro (**Au**) aumenta a través de las etapas.
  - Plata (**Ag**) disminuye en el concentrado final.
  - Plomo (**Pb**) aumenta progresivamente.
- Se detectaron **outliers masivos** en `full_data`, ausentes en `train/test` debido a la filtración previa de columnas no utilizadas.

### Modelado Predictivo

Se entrenaron **seis modelos** (uno por variable objetivo y tipo de modelo):

- **Regresión Lineal**
- **Árbol de Decisión**
- **Bosque Aleatorio**
- Además, un **DummyRegressor** como línea base (baseline).

Cada modelo fue evaluado mediante:

- **Pipeline** con `StandardScaler` cuando aplicaba.
- **Validación cruzada (KFold)**.
- **GridSearchCV** para ajuste de hiperparámetros.

### Resultados y Métricas

Los objetivos `final.output.recovery` (Final Recovery) y `rougher.output.recovery` (Rougher Recovery) se predicen por separado. Las salidas guardadas del notebook reportan los siguientes resultados de validación cruzada utilizados para seleccionar modelos.

| Objetivo o agregado | Modelo | sMAPE de selección por CV |
| --- | --- | --- |
| Final Recovery | Bosque Aleatorio | 6.47% |
| Rougher Recovery | Árbol de Decisión | 6.84% |
| Combinado, 25% Rougher + 75% Final | Modelos seleccionados por objetivo | 6.57% |
| Combinado, 25% Rougher + 75% Final | DummyRegressor con predicción de la media por objetivo | 11.29% |

La comparación 6.57% frente a 11.29% usa el mismo agregado ponderado. El 11.29% corresponde al baseline combinado y no es el baseline individual de Final o Rougher. Menor sMAPE indica menor error.

Los modelos y el Dummy usan las mismas características, objetivos, métrica y particiones de `KFold(n_splits=5, shuffle=True, random_state=12345)`. Los modelos ajustados se seleccionaron mediante `GridSearchCV.best_score_` y comparación de familias sobre esos mismos folds. El Dummy se evaluó mediante `cross_val_score`. Esta comparación describe los resultados de selección por CV y puede ser optimista tras elegir hiperparámetros y modelos.

No se reporta sMAPE sobre un conjunto de prueba independiente ni una evaluación externa mediante CV anidada. El notebook genera predicciones sobre test y examina sus distribuciones, pero no calcula allí el error respecto a valores reales. Por ello se omite la anterior afirmación de mejora porcentual y no se presenta esta tabla como rendimiento independiente de prueba.

La evidencia está en [el notebook](notebook/gold_recovery_analysis_ml.ipynb), usando índices de celda JSON desde cero: 65 para la ponderación, 67 para los folds, 72 y 74 para los objetivos, 77–79 para el Dummy y 80–81 para la selección y el combinado. Los valores son las salidas guardadas, sin recalcular el agregado a partir de cifras redondeadas.

---

## Conclusiones

- La selección por CV favorece un Árbol de Decisión para Rougher Recovery y un Bosque Aleatorio para Final Recovery.
- El sMAPE combinado de selección es menor que el del Dummy combinado bajo los folds documentados.
- Para estimar el rendimiento independiente, hace falta evaluar los modelos seleccionados sobre datos reservados o mediante una evaluación externa que separe selección y evaluación.
- El apoyo al control del proceso es una aplicación potencial que requiere validación operativa adicional. Estos resultados no demuestran mejoras industriales realizadas.

---

## Tecnologías Principales

- **Python** (3.10+)
- **NumPy · Pandas · Matplotlib · Seaborn**
- **Scikit-Learn**
- **Jupyter Notebook**

---

## Estructura del Proyecto

```markdown
gold_recovery_analysis_ML/
├─ data/
│ ├─ gold_recovery_train.csv
│ ├─ gold_recovery_test.csv
│ └─ gold_recovery_full.csv
├─ notebook/
│ └─ gold_recovery_analysis_ml.ipynb
├─ requirements.txt
├─ LICENSE
└─ README.md
```

---

## Instalación y Ejecución

1. Crear entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # o .venv\Scripts\activate en Windows
   ```


2. Instalar dependencias:

   ```bash
   pip install -r requirements.txt
   ```
3. Abrir el notebook:

   ```bash
   jupyter notebook notebook/gold_recovery_analysis_ml.ipynb
   ```

---


# Gold Recovery Prediction — Machine Learning Project

## Overview
This project aims to **predict the gold recovery efficiency** in a multi-stage metallurgical flotation process (Rougher → Cleaner → Final).
The goal is to optimize process control by accurately estimating:
- `rougher.output.recovery`
- `final.output.recovery`

The evaluation metric is **sMAPE (Symmetric Mean Absolute Percentage Error)**:
> sMAPE_combined = 0.25 × sMAPE(rougher) + 0.75 × sMAPE(final)

---

## Workflow

### Data Cleaning & Preparation
- Merged and validated three datasets (`train`, `test`, `full`).
- Removed **sentinel values** (≈ −800 to −200) and physically impossible negatives.
- Applied **controlled imputation**:
  - `feed_*` and `*_air` → forward fill on train, median on test.
  - Reagents (`sulfate`, `xanthate`, `depressant`) → median.
- Ensured **temporal and physical consistency** across features.

### Exploratory Data Analysis (EDA)
- Targets show well-shaped distributions with limited extreme values.
- `feed_size` distributions are **consistent between train and test**.
- Metal concentrations behave logically:
  - Gold (**Au**) increases through the process.
  - Silver (**Ag**) decreases in the final concentrate.
  - Lead (**Pb**) gradually increases.
- Massive outliers detected in `full_data` were **absent in train/test**, ensuring cleaner modeling.

### Predictive Modeling
Trained **six supervised models** (one per target × model type):
- **Linear Regression**
- **Decision Tree**
- **Random Forest**
- Plus a **Dummy Regressor** as baseline.

Each model used:
- **Pipelines** with `StandardScaler` when required.
- **K-Fold cross-validation**.
- **GridSearchCV** for hyperparameter tuning.

### Results

The targets `final.output.recovery` (Final Recovery) and `rougher.output.recovery` (Rougher Recovery) are predicted separately. Saved notebook outputs report the following cross-validation results used for model selection.

| Target or aggregate | Model | Selection CV sMAPE |
| --- | --- | --- |
| Final Recovery | Random Forest | 6.47% |
| Rougher Recovery | Decision Tree | 6.84% |
| Combined, 25% Rougher + 75% Final | Selected model for each target | 6.57% |
| Combined, 25% Rougher + 75% Final | Mean-prediction DummyRegressor for each target | 11.29% |

The 6.57% versus 11.29% comparison uses the same weighted aggregate. The 11.29% value is the combined baseline, not the baseline for either individual target. Lower sMAPE indicates lower error.

Models and Dummy baselines use the same features, targets, scorer and `KFold(n_splits=5, shuffle=True, random_state=12345)` splits. Tuned models were selected using `GridSearchCV.best_score_` and model-family comparisons on those same folds. Dummy scores use `cross_val_score`. This is a descriptive comparison of selection CV results and may be optimistic after hyperparameter and model selection.

The notebook does not report held-out test sMAPE or an outer evaluation using nested CV. It generates test predictions and examines their distributions without calculating test error against observed targets. The earlier percentage-improvement claim is therefore omitted. This table does not establish independent test performance.

Evidence is in [the notebook](notebook/gold_recovery_analysis_ml.ipynb), using zero-based JSON cell indexes: 65 for weights, 67 for folds, 72 and 74 for target scores, 77–79 for Dummy scores, and 80–81 for selection and combined scores. Values reproduce saved outputs rather than recomputing the aggregate from rounded target scores.

---

## Conclusions

- Selection CV favors Decision Tree for Rougher Recovery and Random Forest for Final Recovery.
- The selected-model combined sMAPE is lower than the combined Dummy score under the documented folds.
- Independent performance estimation requires evaluation on reserved data or an outer procedure separating model selection from evaluation.
- Process monitoring is a potential application that requires operational validation. These results do not demonstrate realized industrial improvements.
- Future analysis could examine feature importance or SHAP explanations.

---

## Tech Stack
- **Python** (3.10+)
- **NumPy · Pandas · Matplotlib · Seaborn**
- **Scikit-Learn**
- **Jupyter Notebook**

---

## Project Structure
```text

gold_recovery_analysis_ML/
├─ data/
│  ├─ gold_recovery_train.csv
│  ├─ gold_recovery_test.csv
│  └─ gold_recovery_full.csv
├─ notebook/
│  └─ gold_recovery_analysis_ml.ipynb
├─ requirements.txt
├─ LICENSE
└─ README.md

```

---

## Installation

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:

   ```bash
   jupyter notebook notebook/gold_recovery_analysis_ml.ipynb
   ```
