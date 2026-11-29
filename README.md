<div align="center">

# Predicción del Rendimiento Académico

### Proyecto del Primer Parcial · Aprendizaje Automático · Grupo D

**Universidad de Guayaquil**  
Facultad de Ciencias Matemáticas y Físicas  
Carrera de Ciencia de Datos e Inteligencia Artificial

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=black) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-Trabajo_colaborativo-181717?logo=github&logoColor=white)

**De los datos a decisiones educativas más oportunas y responsables.**

[📓 Abrir notebook principal](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/blob/main/ProyectoP1_Paralelo_GrupoD.ipynb) · [🚀 Abrir en Google Colab](https://colab.research.google.com/github/caritopuya-ops/ProyectoP1_AA_GrupoD/blob/main/ProyectoP1_Paralelo_GrupoD.ipynb) · [👥 Ver aportes individuales](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/tree/main/REPORTES)

</div>

---

## Presentación del proyecto

El objetivo es construir y evaluar un **pipeline de aprendizaje automático** para analizar el rendimiento académico de estudiantes y responder dos preguntas:

1. **¿Qué calificación final podría obtener un estudiante?** Mediante **regresión lineal múltiple**.
2. **¿Es probable que el estudiante apruebe o repruebe?** Mediante **regresión logística**.

El enfoque es académico y preventivo: las predicciones podrían orientar tutorías y apoyos oportunos, **no etiquetar ni sancionar estudiantes**. Son resultados de un conjunto de datos educativo y no sustituyen la evaluación de docentes u orientadores.

## 🗂️ Datos utilizados

| Característica | Descripción |
|---|---|
| Dataset | Student Performance / Student Alcohol Consumption |
| Archivo | [`student-mat.csv`](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/blob/main/student-mat.csv) |
| Asignatura | Matemáticas |
| Observaciones | **395 estudiantes** |
| Variables originales | **33 columnas** |
| Objetivo de regresión | `G3`: calificación final, escala 0–20 |
| Objetivo de clasificación | `aprueba = 1` si `G3 >= 10`; `0` en caso contrario |
| Fuente | [Kaggle: Student Alcohol Consumption](https://www.kaggle.com/datasets/uciml/student-alcohol-consumption) |

**Nota metodológica:** el CSV original no contiene valores nulos. Para demostrar imputación, se introdujeron de manera reproducible aproximadamente un 5 % de faltantes en cada variable `absences` y `studytime`. El archivo original no se modificó.

## 🔬 Metodología

```text
Dataset original → Análisis exploratorio (EDA)
                     ↓
       División entrenamiento/prueba (80/20)
                     ↓
     Preprocesamiento dentro de Pipeline
   (imputación, codificación One-Hot, escalado)
                     ↓
        ┌────────────┴────────────┐
        ↓                         ↓
  Regresión lineal           Regresión logística
  Predicción de G3          Predicción de aprueba
        ↓                         ↓
   MSE · RMSE · R²        Exactitud · Precisión · Recall
        └────────────┬────────────┘
                     ↓
       Interpretación técnica y ética
```

Además, el trabajo incluye revisión de valores atípicos mediante IQR, evaluación de supuestos de regresión lineal y análisis complementario con Ridge y Lasso. Las transformaciones del `Pipeline` se ajustan únicamente con los datos de entrenamiento para evitar fuga de información.

### Modelos y evaluaciones

- **Regresión lineal A:** utiliza `G1` y `G2` entre las variables explicativas.
- **Regresión lineal B:** excluye `G1` y `G2`, para evaluar un escenario de predicción más temprana.
- **Regresión logística:** estima si el estudiante aprueba, sin usar `G1`, `G2` o `G3` como predictores.
- **Umbrales:** se comparan `0.3`, `0.5` y `0.7` para analizar el equilibrio entre alertas y estudiantes en riesgo no detectados.
- **Regularización:** comparación complementaria con Ridge y Lasso.

> **Interpretación:** disponer de notas anteriores suele aumentar la capacidad predictiva, pero condiciona en qué momento puede utilizarse el modelo. Las correlaciones no prueban causalidad.

## 📊 Resultados principales

En la partición de prueba del notebook integrado se obtuvieron los siguientes resultados de regresión lineal:

| Modelo | MSE | RMSE | R² |
|---|---:|---:|---:|
| A: con `G1` y `G2` | 2.7692 | 1.6641 | 0.8565 |
| B: sin `G1` y `G2` | 16.9075 | 4.1119 | 0.1237 |

El **Modelo A** predice la nota final con menor error en esta evaluación, mientras que el **Modelo B** permite estudiar una intervención anterior a las calificaciones parciales, aunque con menor capacidad explicativa. Las métricas completas, los diagnósticos, la clasificación y sus gráficos están disponibles en el [notebook principal](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/blob/main/ProyectoP1_Paralelo_GrupoD.ipynb).

## 👥 Integrantes y responsabilidades

| Integrante | Responsabilidad |
|---|---|
| Caroline Yomaira Puya Gómez | Análisis exploratorio (EDA) |
| Marvin Alex Galán Martínez | Preprocesamiento y `Pipeline` |
| Jeremy Freddy González Baquerizo | Regresión lineal múltiple, modelos A y B |
| Jeremi Anthony Pincay Ramírez | Regresión logística y análisis de umbrales |
| Angy Belén Soto Lozano | Correlaciones, conclusiones y ética |
| Jhon Franklin Mejía Castro | Supuestos estadísticos, Ridge/Lasso e integración |

**Paralelo:** CDDEIA-ELNO-4-2 · **Grupo:** D · **Período:** 2026–2027 CII

Los aportes individuales se encuentran en [`REPORTES/`](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/tree/main/REPORTES). El historial de GitHub permite consultar los cambios realizados en el repositorio, sin que el número de colaboradores por sí solo demuestre autoría de commits.

## 📁 Estructura actual del repositorio

```text
ProyectoP1_AA_GrupoD/
├── README.md                         # Documentación del proyecto
├── ProyectoP1_Paralelo_GrupoD.ipynb # Notebook final integrado
├── student-mat.csv                   # Dataset original
└── REPORTES/                         # Notebooks de aportes individuales
```

## ▶️ Cómo ejecutar el proyecto

**En Google Colab:**

1. Abrir [el notebook desde GitHub en Colab](https://colab.research.google.com/github/caritopuya-ops/ProyectoP1_AA_GrupoD/blob/main/ProyectoP1_Paralelo_GrupoD.ipynb).
2. En el panel **Archivos** de Colab, subir `student-mat.csv` desde el repositorio. **La copia en GitHub no aparece automáticamente en el sistema de archivos de Colab**.
3. Comprobar que `student-mat.csv` se encuentre en `/content/` y ejecutar **Entorno de ejecución → Ejecutar todas**.
4. Confirmar que se generen las tablas, gráficos y métricas sin errores.

**En JupyterLab:** colocar `ProyectoP1_Paralelo_GrupoD.ipynb` y `student-mat.csv` en la misma carpeta, abrir el notebook y ejecutar todas las celdas con un entorno que tenga `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` y `statsmodels`.

## 🔀 Colaboración y trazabilidad

Los aportes de cada estudiante quedan identificados en `REPORTES/`. Para revisar su historial, consultar [Commits](https://github.com/caritopuya-ops/ProyectoP1_AA_GrupoD/commits/main). La integración no reemplaza la evidencia individual de las contribuciones.

## ⚖️ Consideraciones éticas

Las predicciones tienen limitaciones: el conjunto de datos procede de un contexto educativo específico, las asociaciones no necesariamente son causales y podrían surgir sesgos si se aplicara el modelo a otras instituciones o poblaciones. Su uso debe limitarse al análisis académico y a la orientación educativa responsable.

## 🤖 Uso de herramientas de IA

Se utilizó **ChatGPT** como apoyo para la organización, revisión técnica y documentación del proyecto. Los resultados del notebook deben ser verificados por los integrantes, quienes son responsables de comprender sus secciones y describir sus contribuciones reales. Esta declaración se mantiene para cumplir la consigna académica.

## 📚 Referencias

- Cortez, P., & Silva, A. (2008). *Using data mining to predict secondary school student performance*. En *Proceedings of the 5th Future Business Technology Conference* (pp. 5–12).
- UCI Machine Learning Repository. [Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance).
- Scikit-learn. [User guide](https://scikit-learn.org/stable/user_guide.html).

---

<div align="center">

**Grupo D · Aprendizaje Automático · Universidad de Guayaquil**  
*Aprender de los datos para acompañar mejor a los estudiantes.*

</div>
