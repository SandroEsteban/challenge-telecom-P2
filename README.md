# 📊 Telecom X — Predicción de Churn (Parte 2)

Análisis **end-to-end** para estimar la **evasión de clientes** en Telecom X, construido sobre el **CSV tratado en la Parte 1**. 

---

## 📌 Objetivo
Construir un pipeline reproducible para **predecir churn** y entender **qué variables** explican mejor la cancelación, priorizando acciones de retención.

---

## 🧭 Flujo del proyecto

**Extracción (E - Extract)**  
- Lee primero `data/datos_tratados_parte1.csv`.  
- Si no existe, usa el RAW público:  
  `https://raw.githubusercontent.com/SandroEsteban/Challenge-TelecomX-P1/main/data/datos_tratados_parte1.csv`  
- Respaldo final: JSON oficial (para no detener la ejecución).

**Transformación**  
- Eliminación de identificadores (`id`, etc.).  
- Imputación de faltantes (**moda** en categóricas, **mediana** en numéricas).  
- Codificación **One-Hot** para todas las columnas `object`.  
- Split **estratificado** 80/20 (`SEED=42`).

**Modelado **  
- Modelos base: **Árbol de Decisión**, **Regresión Logística**, **Random Forest**.  
- Métricas: *Accuracy*, *Precision*, *Recall* y **F1**.

**Validación**  
- **Matriz de confusión**, **ROC**, **Precision-Recall**.  
- **Validación cruzada (5-fold)** y **GridSearch** para ajustar Random Forest.

**Balanceo **  
- **SMOTE** opcional cuando hay desbalance (si está `imbalanced-learn`).

**Interpretación **  
- **Top-features** (importancias o coeficientes) con gráfico.

**Salida**  
- Exporta `predicciones_modelo.csv` con la predicción para **todo** el dataset.

---

## 🗂️ Datos de entrada (desde Parte 1)

`id`, `tieneDependentes`, `mayor65`, `tipoContrato`, `metodoPago`, `cargosMensuales`, `cargosTotales`, **`cancelado`** (objetivo: 0 = sigue, 1 = churn).

---

## 📈 Gráficos incluidos

- Distribución de la clase objetivo.  
- **Tasa de churn por tipo de contrato** y por **método de pago**.  
- Histograma y **boxplot** de `cargosMensuales` (segmentado por churn).  
- **Dispersión** `tenure` vs `cargosTotales` coloreada por churn.  
- **Matriz de confusión**, **ROC** y **Precision-Recall**.  
- **Top-10 variables** más influyentes.

---

## ✅ Resultados (corrida de referencia)

**Mejor modelo:** `logistica`

| Métrica   | Valor |
|-----------|------:|
| **F1**    | **0.544** |
| Precision | 0.633 |
| Recall    | 0.476 |
| Accuracy  | 0.794 |

**Lectura rápida**  
- La **Regresión Logística** equilibró mejor *precision/recall*.  
- Mayor churn en contratos **month-to-month** y en ciertos **métodos de pago**.  
- `cargosMensuales` tiende a ser más alto en quienes cancelan.  
- **tenure–cargosTotales** crece por acumulación natural.

**Decisiones**  
- Mantengo **logistica** salvo que **GridSearch (RF)** aporte una mejora **clara y estable** en F1.  
- **SMOTE** se considera para mejorar *recall* en escenarios desbalanceados, controlando falsos positivos.  
- Uso la probabilidad de churn para **segmentar** y priorizar retención en contratos *mes a mes* y medios de pago más riesgosos.

> *Las métricas pueden variar levemente por el split aleatorio.*

---

## ▶️ Cómo ejecutar

**En Google Colab**
1. Abre el notebook de esta Parte 2.  
2. Ejecuta todo (**Runtime → Run all**).  
3. Si no está `data/datos_tratados_parte1.csv`, el notebook intentará el **RAW** automáticamente.
