```md
# Segmentación de Clientes para Estrategia de Marketing

## Descripción del Proyecto

Este proyecto se centra en la **segmentación de clientes** para **La Vía Láctea**, una empresa de helados que busca diseñar una campaña de marketing más efectiva y personalizada.  
A partir de datos históricos de clientes, el objetivo es identificar grupos de clientes con comportamientos de compra similares y traducir estos hallazgos en estrategias de marketing accionables.

El análisis es completamente **data-driven** y combina análisis exploratorio, reducción dimensional y técnicas de clustering.

---

## Dataset

- **Archivo:** `customer_data.csv`  
- **Descripción:** Dataset a nivel de cliente que incluye información demográfica, comportamiento de compra por canal, gasto por categoría de producto y respuestas a campañas anteriores.

---

## Metodología

El proyecto sigue un flujo de trabajo analítico estructurado:

### 1. Análisis Exploratorio de Datos (EDA)
- Análisis de distribuciones de gasto y heterogeneidad de clientes  
- Identificación de correlaciones clave (por ejemplo, ingresos vs. gasto en productos premium)  
- Evaluación del desempeño de campañas de marketing previas

### 2. Reducción Dimensional (PCA)
- Reducción de 27 variables a 5 componentes principales que explican aproximadamente el 70% de la varianza  
- Identificación de dimensiones clave como valor del cliente, sensibilidad a promociones, comportamiento digital y recencia  
- El PCA se utiliza como marco interpretativo, no directamente para el clustering

### 3. Análisis de Clustering
- Selección de variables guiada por los resultados del PCA  
- Estandarización mediante `StandardScaler`  
- Evaluación de distintos algoritmos:
  - Clustering jerárquico (descartado por sobresegmentación)
  - DBSCAN (utilizado principalmente para detección de outliers)
  - **K-Means (método seleccionado)**  
- Modelo final: **K-Means con k = 3**, equilibrando calidad estadística e interpretabilidad de negocio

---

## Resultados Principales

Se identificaron tres segmentos de clientes accionables:

- **Clientes de Bajo Consumo (~40–45%)**  
  Compradores ocasionales con bajo gasto y frecuencia, pero con potencial de crecimiento.

- **Clientes de Consumo Intermedio (~35–40%)**  
  Clientes regulares con comportamiento equilibrado y potencial de migración a mayor valor.

- **Clientes de Alto Valor (~15–20%)**  
  Clientes premium y leales con niveles muy altos de gasto, que representan el núcleo de los ingresos.

Los clusters se diferencian principalmente por una **dimensión de valor del cliente**, impulsada por ingresos, gasto en productos premium y frecuencia de compra.

---

## Herramientas y Tecnologías

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook
``
