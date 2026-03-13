# 🌎 **Análisis Multitemporal de la Transformación del Territorio en Áreas Protegidas de Argentina (1985–2024)**  
### *Proyecto de análisis espacial con Python, MapBiomas y datos oficiales de Áreas Protegidas*

---

## 📌 **Descripción general del proyecto**

Este repositorio contiene el pipeline completo para analizar la **evolución de la transformación del territorio** dentro de las **Áreas Protegidas (AP) de Argentina** entre **1985 y 2024**, utilizando datos de cobertura del suelo de **MapBiomas Argentina** y el shapefile oficial de áreas protegidas del país.

El objetivo principal es construir un conjunto de indicadores robustos que permitan evaluar:

- la **superficie transformada (ST)** dentro de cada AP a lo largo del tiempo,  
- la **estabilidad y tendencia** de la transformación,  
- la **comparación entre AP y su entorno (buffers)**,  
- y la base para un **índice de efectividad de conservación**.

El análisis está diseñado para ser **reproducible, escalable y transparente**, siguiendo buenas prácticas de ciencia de datos y análisis espacial.

---

## 🎯 **Objetivos del proyecto**

1. **Calcular ST (Superficie Transformada)** para cada AP y para cada año entre 1985 y 2024.  
2. **Filtrar áreas protegidas pequeñas** donde la resolución del raster no permite un análisis confiable.  
3. **Construir una base multianual** con ST y cantidad de píxeles válidos por AP.  
4. Preparar el pipeline para:
   - análisis temporal,  
   - tasas de cambio,  
   - comparación AP vs buffer,  
   - integración con NDVI, incendios y otros indicadores,  
   - visualización en Power BI,  
   - y construcción del índice de efectividad.

---

## 🧩 **Datos utilizados**

### **1. MapBiomas Argentina – Colección anual de cobertura del suelo (1985–2024)**  
- Resolución: **30 metros**  
- Formato: **GeoTIFF**  
- Archivos renombrados como:  
  ```
  1985.tif
  1986.tif
  ...
  2024.tif
  ```

### **2. Shapefile de Áreas Protegidas de Argentina**  
Incluye parques nacionales, reservas provinciales, áreas municipales y otras categorías.

---

## 🛠️ **Pipeline del análisis**

### **1. Carga de datos**
- Se carga el shapefile de AP.  
- Se cargan automáticamente todos los rasters desde 1985 hasta 2024.  
- Se verifica y unifica el CRS.

### **2. Definición de clases transformadas**
Basado en la leyenda oficial de MapBiomas Argentina.  
Incluye agricultura, urbano, pasturas intensivas, mosaico agropecuario, etc.

### **3. Cálculo de ST por AP**
Para cada AP y cada año:
- se recorta el raster al polígono,  
- se excluyen píxeles NoData,  
- se cuentan píxeles transformados,  
- se calcula ST = transformados / válidos.

### **4. Cálculo de píxeles válidos**
Se registra cuántos píxeles del raster aportan información real dentro de cada AP.

### **5. Filtrado por umbral**
Para garantizar robustez estadística:

- **≥ 100 píxeles válidos** → análisis descriptivo multianual  
- **≥ 300 píxeles válidos** → comparaciones AP vs buffer  

Esto evita que áreas muy pequeñas o parcialmente cubiertas generen indicadores inestables.

### **6. Unión multianual**
Se genera una tabla final con columnas:

- `ST_1985`, `ST_1986`, …, `ST_2024`  
- `Pix_1985`, `Pix_1986`, …, `Pix_2024`  

---

## 📊 **Justificación del filtrado por tamaño mínimo**

La resolución de 30 m implica que cada píxel representa 900 m².  
Cuando un AP tiene muy pocos píxeles válidos:

- el indicador ST se vuelve inestable,  
- los valores extremos (0 o 1) no reflejan la realidad ecológica,  
- y las comparaciones AP vs buffer se vuelven inválidas.

Por eso se aplican umbrales mínimos de píxeles válidos, asegurando que los indicadores reflejen patrones reales y no artefactos de resolución.

---

## 📁 **Estructura del repositorio**

```
├── data/
│   ├── rasters/ (1985.tif ... 2024.tif)
│   ├── shapefiles/
│   └── outputs/
│
├── notebooks/
│   └── 01_ST_multianual.ipynb
│
├── src/
│   └── st_pipeline.py
│
└── README.md
```

---

## 🚀 **Próximos pasos del proyecto**

- Calcular **tasas de cambio** de ST por década.  
- Generar **buffers** y comparar AP vs entorno.  
- Integrar **NDVI**, **incendios** y **cambios abruptos**.  
- Construir un **índice de efectividad de conservación**.  
- Exportar todo a **SQL** y **Power BI** para visualización interactiva.  
- Preparar un informe técnico o paper.

---

## 🤝 **Contribuciones**

Este proyecto está en desarrollo activo.  
Se aceptan sugerencias, mejoras y revisiones metodológicas.

---
