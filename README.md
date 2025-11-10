# Predicción de Recuperación de Oro — Proyecto de Machine Learning

## Descripción General

Este proyecto tiene como objetivo **predecir la eficiencia de recuperación de oro** en un proceso metalúrgico de varias etapas (Rougher → Cleaner → Final).  
El modelo busca optimizar el control del proceso al estimar las variables objetivo:

- `rougher.output.recovery`
- `final.output.recovery`

La métrica oficial de evaluación es **sMAPE (Symmetric Mean Absolute Percentage Error)**, y el puntaje total combina ambas predicciones:

> sMAPE_final = 25% × sMAPE(rougher) + 75% × sMAPE(final)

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

- **Mejor modelo Rougher:** Árbol de Decisión (sMAPE ≈ 6.8%)
- **Mejor modelo Final:** Bosque Aleatorio (sMAPE ≈ 6.4%)
- **Baseline (Dummy):** sMAPE ≈ 11.3%
- **Mejora global:** reducción del error ≈ **42%**
- Las predicciones se mantienen dentro de rangos físicos (0–100%) y muestran distribuciones coherentes con el proceso real.

---

## Conclusiones

- El modelo demuestra **alta capacidad predictiva** y **consistencia industrial**.
- Se validó la comparabilidad entre conjuntos y la robustez de los modelos bajo CV.
- El sistema puede emplearse como apoyo para **detectar desviaciones operativas** o ajustar reactivos en tiempo real.
- Los resultados sugieren que los **procesos con baja recuperación** podrían identificarse automáticamente para optimización futura.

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

`````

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
> sMAPE_final = 25% × sMAPE(rougher) + 75% × sMAPE(final)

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
- **Best Rougher model:** Decision Tree (sMAPE ≈ 6.8%)
- **Best Final model:** Random Forest (sMAPE ≈ 6.4%)
- **Baseline (Dummy):** sMAPE ≈ 11.3%
- **Overall improvement:** ≈ **42% error reduction**
- Predictions remain within physical limits (0–100%) and are statistically coherent.

---

## Conclusions
- The models achieved **strong predictive accuracy** and **industrial consistency**.
- Dataset comparability and cross-validation robustness were verified.
- The framework can support **operational monitoring** and **reactive control optimization**.
- Future improvements may include variable importance analysis or SHAP interpretability.

---

## Tech Stack
- **Python** (3.10+)
- **NumPy · Pandas · Matplotlib · Seaborn**
- **Scikit-Learn**
- **Jupyter Notebook**

---

## Project Structure
````markdown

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

`````

---

## Installation

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```

````

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
````

3. Open the notebook:

   ```bash
   jupyter notebook notebook/gold_recovery_analysis_ml.ipynb
   ```
