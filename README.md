# Práctica de Estadística – Máster en Data Science

Este repositorio contiene la práctica del módulo de Estadística del Máster en Data Science. El objetivo del trabajo es aplicar los principales conceptos estadísticos y de modelado vistos en clase, combinando análisis exploratorio, modelos de regresión y análisis de series temporales.

El trabajo se ha desarrollado en Python utilizando Jupyter Notebook.

---

## Contenido del proyecto

### 1. Análisis exploratorio de datos
- Descripción y limpieza del dataset.
- Agrupación de variables categóricas.
- Análisis de distribuciones, outliers, asimetría y curtosis.
- Visualización de relaciones entre variables.

### 2. Inferencia y modelado
- Análisis de correlación (Pearson y Spearman).
- Estudio de relaciones bivariantes mediante gráficos.
- Regresión lineal con Scikit-Learn y evaluación del modelo.
- Regresión logística para clasificar salarios altos y bajos.
- Comparación entre regresión lineal y logística y análisis de resultados.

### 3. Regresión lineal “from scratch”
- Implementación de una regresión lineal desde cero usando NumPy.
- Predicción y cálculo manual de métricas (MSE y R²).
- Comparación de resultados con `LinearRegression()` de Scikit-Learn.

### 4. Series temporales (datos simulados)
- Generación de una serie temporal con tendencia, estacionalidad y ruido.
- Resampleo mensual y medias móviles.
- Comparación de distintos suavizados.
- Descomposición estacional para analizar tendencia, estacionalidad y residuo.

---

## Estructura del repositorio

├── PracticaEstadistica_gomezpicazo_david.ipynb
├── data/
│ └── salaries.csv
└── README.md

---

## Tecnologías utilizadas
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-Learn
- Statsmodels

---

## Notas finales
El trabajo está pensado para mostrar la comprensión de los conceptos estadísticos y su aplicación práctica, más que para optimizar modelos complejos. Las conclusiones se basan en el análisis de los resultados obtenidos y en la interpretación de las gráficas generadas.

---

