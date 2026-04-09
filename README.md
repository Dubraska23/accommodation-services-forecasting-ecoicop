# 🏨 Time Series Forecasting: Servicios de Alojamiento (ECOICOP)
### Comparativa de Modelos: SARIMA vs. Machine Learning (Random Forest & GBM)

Este proyecto desarrolla un sistema predictivo de alta precisión para la serie temporal de servicios de alojamiento en España, utilizando los índices nacionales de subgrupos ECOICOP. El estudio se centra en encontrar el modelo con el menor error porcentual absoluto medio (MAPE), comparando enfoques econométricos tradicionales con algoritmos de ensamble.

---

## 🛡️ Visión de Gobierno de Datos y Rigor Analítico
Como especialista en **Data Governance**, este proyecto de forecasting integra controles de calidad para asegurar que las proyecciones económicas sean activos de información confiables:

1. **Procedencia del Dato (Data Provenance):** Uso de índices oficiales de la clasificación ECOICOP. Se asegura el linaje del dato desde la fuente nacional hasta el procesamiento final, garantizando que el análisis se base en métricas económicas estandarizadas.
2. **Gobernanza del Modelo (Model Selection):** Implementación de una metodología de validación rigurosa basada en la minimización del MAPE. La elección del modelo final (SARIMA) no es arbitraria, sino el resultado de un proceso de auditoría técnica que demostró una precisión superior (~8% MAPE).
3. **Control de Estacionalidad y Diferenciación:** Aplicación de protocolos de transformación de datos (diferenciación de orden 1 y estacional de 12) para garantizar la estacionariedad de la serie, un requisito de gobierno para evitar correlaciones espurias en series temporales.
4. **Trazabilidad de Experimentos:** Documentación comparativa entre modelos lineales y no lineales (Random Forest/GBM), permitiendo la replicabilidad y justificación técnica del modelo seleccionado ante stakeholders de negocio.

---

## 🎯 Capacidades Técnicas
- **Modelado SARIMA:** Configuración óptima (0,1,1)(0,1,1,12) para capturar la dinámica temporal y estacional de los servicios de alojamiento.
- **Machine Learning para Series Temporales:** Adaptación de algoritmos de regresión (`Skforecast`) para el tratamiento de series temporales con diferenciación.
- **Evaluación de Error:** Análisis exhaustivo mediante la métrica MAPE para cuantificar el impacto de la precisión en la planificación financiera.
- **Análisis de Residuos:** Validación de la bondad de ajuste y comportamiento de los errores de predicción.

---

## 📊 Fuente de los Datos
- **Archivo de datos:** `Índices nacionales de subgrupos ECOICOP.csv`.
- **Contexto:** Índices de precios al consumo para subgrupos de servicios de alojamiento en el mercado español.

---

## 🛠️ Stack Tecnológico
- **Lenguaje:** Python 3.10+
- **Forecasting:** `Statsmodels` (SARIMA), `Skforecast`.
- **Machine Learning:** `Scikit-learn` (Random Forest, Gradient Boosting).
- **Análisis de Datos:** `Pandas`, `Numpy`.
- **Visualización:** `Matplotlib`, `Seaborn`.

---

## 🚀 Cómo utilizar este proyecto
1. Clona el repositorio.
2. Coloca el archivo `Índices nacionales de subgrupos ECOICOP.csv` en la carpeta raíz.
3. Instala las dependencias necesarias:
   ```bash
   pip install pandas numpy matplotlib statsmodels scikit-learn skforecast
4. Ejecuta el notebook forecasting_servicios_alojamiento.ipynb para ver la comparativa de modelos y la proyección final.
