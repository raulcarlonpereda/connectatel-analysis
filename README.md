# 📡 ConnectaTel: Análisis de clientes y patrones de uso

## 🎯 Objetivo
Analizar el comportamiento de los clientes de ConnectaTel para identificar segmentos, patrones de uso y oportunidades comerciales que ayuden a mejorar la oferta de planes.

## 📂 Datasets
- **users:** 4,000 clientes (edad, ciudad, plan, fecha de registro y de baja).
- **usage:** 40,000 eventos de uso (llamadas y mensajes, enero a junio de 2024).
- **plans:** características de los planes Básico y Premium.

## 🔎 Etapas del análisis
1. Carga y exploración inicial de los datos.
2. Identificación de problemas de calidad (nulos, valores sentinel, fechas imposibles).
3. Limpieza y tratamiento de nulos (incluida la verificación MAR).
4. Resumen estadístico por usuario.
5. Visualización de distribuciones y detección de outliers (IQR).
6. Segmentación de clientes por nivel de uso y por edad.
7. Insight ejecutivo y recomendaciones.

## 💡 Hallazgos principales
- El plan Básico concentra ~70% de los clientes.
- El uso intensivo de llamadas y minutos se concentra en clientes Premium.
- El segmento de Uso medio es el predominante y representa una oportunidad de migración a Premium.

## ▶️ Cómo ejecutar
1. Abre el notebook en Google Colab o Jupyter.
2. Instala las librerías: `pandas`, `numpy`, `matplotlib`, `seaborn`.
3. Ejecuta las celdas en orden (Run All).

## 🛠️ Herramientas
Python · pandas · numpy · matplotlib · seaborn

## 👤 Autor
Raúl Carlón
