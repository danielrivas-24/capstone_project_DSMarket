# 🛒 DS Market – Retail Analytics & Demand Forecasting

## 📌 Descripción
Este proyecto forma parte del Trabajo de Fin de Máster (TFM) en Data Science & AI.  
Su objetivo es transformar la gestión tradicional de una cadena de retail en un sistema **data-driven**, utilizando análisis de datos y machine learning para optimizar la toma de decisiones.

El proyecto se basa en datos históricos de ventas, precios y calendario, abarcando más de 5 años de información y más de 3000 productos en múltiples tiendas.  

---

## 🎯 Objetivos del Proyecto
- Construir un dataset analítico integrado a partir de múltiples fuentes
- Analizar patrones de ventas, estacionalidad y comportamiento del negocio
- Segmentar productos y tiendas mediante técnicas de clustering
- Desarrollar un modelo predictivo de demanda
- Aplicar los resultados a un caso real: optimización del abastecimiento

---

## ⚙️ Metodología

El proyecto sigue un pipeline completo de Data Science:

1. **Data Engineering**
   - Integración de datasets (ventas, precios, calendario)
   - Transformación y agregación semanal

2. **EDA (Análisis Exploratorio)**
   - Identificación de patrones de consumo
   - Análisis por categorías, regiones y eventos

3. **Clustering**
   - Segmentación de productos (K-Means)
   - Segmentación de tiendas
   - Generación de insights de negocio accionables

4. **Forecasting**
   - Modelos de predicción de ventas (LightGBM)
   - Validación temporal (time series)
   - Horizonte de predicción: 4 semanas

5. **Caso de Negocio**
   - Sistema de reposición inteligente de stock
   - Reducción de roturas de stock y sobreinventario

---

## 🤖 Resultados Clave

- Modelo predictivo con:
  - **R² ≈ 0.84**
  - **MAE ≈ 3.86 unidades por producto/semana**  

- Identificación de:
  - 5 segmentos de productos
  - 4 perfiles de tiendas

- Sistema capaz de:
  - Optimizar inventario
  - Reducir desperdicio
  - Mejorar la planificación logística

---

## 🧠 Impacto en Negocio

El proyecto permite pasar de una gestión:
➡️ Reactiva (basada en intuición)  
a  
➡️ Predictiva (basada en datos)

Mejorando:
- Disponibilidad de productos
- Eficiencia logística
- Rentabilidad del negocio

---

## 🛠️ Tecnologías

- Python (Pandas, NumPy, Scikit-learn)
- LightGBM
- Matplotlib / Seaborn
- Power BI
- Jupyter Notebook

---

## 📊 Outputs

- Dataset analítico integrado
- Modelos de clustering
- Modelo de predicción de ventas
- Dashboards en Power BI
- Propuesta de API para automatización

---

## 👨‍💻 Autores

- Daniel Rivas  
- Gerard Inglés  
- Aleix Ferrer  

Máster en Data Science & AI – Nuclio Digital School

---

## 🚀 Conclusión

Este proyecto demuestra cómo aplicar Data Science en retail genera valor real, permitiendo tomar decisiones más precisas, escalables y orientadas al negocio.
