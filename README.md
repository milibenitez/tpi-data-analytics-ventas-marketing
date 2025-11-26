# 📊 Proyecto Final Integrador – Data Analytics  
## Análisis de Ventas y Efectividad de Campañas de Marketing  

**Autora:** Milagros Benítez  
**Comisión:** 25261  

---

## 📌 Descripción del proyecto

Este proyecto forma parte del **Trabajo Práctico Integrador del curso Data Analytics – SynthData**.  

El objetivo principal es aplicar el flujo completo de análisis de datos:

- Recopilación de datos  
- Limpieza y preprocesamiento  
- Integración de fuentes  
- Análisis estadístico y exploratorio  
- Visualización de datos  
- Generación de **insights accionables** para el negocio  

La temática seleccionada se enfoca en **ventas** y **efectividad de campañas de marketing**, analizando cómo la **inversión publicitaria** influye en el rendimiento comercial de distintos productos.

---

## 📁 Estructura del repositorio

```bash
📦 TPI-Data-Analytics
└── 📄 README.md

```
---
## 🧹 Etapas 1 & 2 – Limpieza y Preparación de Datos

Se trabajó sobre **tres datasets principales**: `ventas.csv`, `clientes.csv` y `marketing.csv`.

### ✔ Limpieza aplicada
- Eliminación de **duplicados**
- Tratamiento de **valores nulos**
- Corrección de **tipos de datos**
- Normalización de texto (categorías, productos)
- Conversión de **fechas** y **montos**
- Depuración de caracteres no válidos

### ✔ Transformaciones realizadas
- Cálculo de métricas:
  - `ventas_totales`
  - `unidades_vendidas`
  - `inversion_total`
  - `ROAS` (Return On Advertising Spend)
- Creación de **segmentos de ventas**:
  - `Alto`
  - `Medio`
  - `Bajo`
- Integración de datasets con `merge()`
  → Permite obtener una **visión consolidada** de ventas + marketing.

---

## 📊 Etapa 3 – Análisis Exploratorio y Estadístico

### ✔ Estadística descriptiva
- Medidas de **tendencia central** y **dispersión**
- Identificación de **outliers**
- Análisis por **categoría** y **segmento**

### ✔ EDA con visualizaciones
- Ventas por categoría
- Relación **inversión vs ventas**
- Segmentación por desempeño
- Heatmap de **correlaciones**

### ✔ Correlación
Variables analizadas:
- Precio  
- Cantidad  
- Inversión en marketing  
- Ventas  

Incluye:
- Matriz visual de correlación  
- Interpretación de relaciones relevantes para el negocio  

---

## 📈 Etapa 4 – Visualización de Datos

Se utilizaron múltiples librerías para analizar patrones, tendencias y eficiencia.

### 📉 Matplotlib
- Gráficos de líneas  
- Gráficos de barras  
- Gráficos de dispersión  

### 🧪 Seaborn
- Histogramas  
- Boxplots  
- Stripplots  
- Heatmaps  

### 🌐 Plotly (interactivo)
- ROAS vs Ventas Totales  
- Inversión vs Ventas  
- Segmentación por categoría  
- Dashboard interactivo de eficiencia  

---

## 🔍 Insights clave del análisis

1. Los productos del **segmento Alto** concentran la mayor parte de las ventas y presentan la **mayor eficiencia publicitaria** (ROAS elevado).  
2. Existe una **relación positiva** entre inversión y ventas: mayor inversión tiende a generar mejores resultados comerciales.  
3. El **segmento Bajo** contiene productos con bajo rendimiento y baja eficiencia → **oportunidad de optimización** de campañas.  
4. Se identificaron **clusters eficientes** con ventas entre **45k–55k** y ROAS entre **3.000–4.200**.  
5. Los **productos estrella** superan las **75k ventas** y presentan ROAS > **5.000**, recomendándose **mayor inversión estratégica**.

---

## 📄 Archivos entregables

- ✔ Notebook completo (`.ipynb`)
- ✔ Visualizaciones estáticas e interactivas
- ✔ PDF de presentación final (`Entrega_Final.pdf`)
- ✔ Datasets originales (`ventas.csv`, `clientes.csv`, `marketing.csv`)

---

## 🚀 Tecnologías utilizadas

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Plotly Express**
- **Google Colab**
- **GitHub**

---
---

## 📎 Accesos directos a los archivos del proyecto

| Archivo / Recurso | Enlace |
|-------------------|--------|
| 📄 **Detalle DataSet – PDF** | 👉 [Ver PDF en Drive](https://drive.google.com/file/d/18LPw8ZcBA-eC57yv93JJAXc8V8cPASOu/view?usp=drive_link) |
| 🧠 **Notebook Final – Google Colab** | 👉 [Abrir Notebook](https://colab.research.google.com/drive/19MsMea00a9_fI8KW9yg6a0trr0rPPkJE?usp=drive_link) |
| 📁 **Carpeta Completa del Proyecto** | 👉 [Acceder a Google Drive](https://drive.google.com/drive/u/0/folders/18cFMimunqh8v7g_TvOar6YDnnb5NkXWR) |

---

### 📌 Notas sobre los archivos
- La carpeta en Drive contiene todos los datasets (`ventas.csv`, `clientes.csv`, `marketing.csv`), los PDF y los notebooks utilizados en este TPI.
- El notebook en Colab está completamente ejecutado y documentado.
- El PDF incluye la presentación final con insights, conclusiones y visualizaciones.

---

