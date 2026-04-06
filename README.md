# 🌎 **Evaluación Multianual de la Efectividad de Áreas Protegidas en Argentina (1985–2024)**  
### *Proyecto de análisis espacial con Python, SQL, MapBiomas y datos oficiales de Áreas Protegidas*

---
## 🌱 1. Introducción
Las áreas protegidas (AP) son la herramienta central para conservar la biodiversidad frente a los procesos de transformación del territorio. Sin embargo, su existencia no garantiza automáticamente la conservación efectiva. Tal como señala Sánchez‑Cordero et al. (2008):
“En la mayor parte de las AP… se perdió vegetación primaria y se incrementó la cobertura de superficies transformadas; ello indica que ambos sistemas… se encuentran sometidos a una importante presión de cambio.”

Inspirado en este enfoque, este proyecto evalúa la efectividad ecológica del sistema de áreas protegidas terrestres de Argentina entre 1985 y 2024, utilizando datos de cobertura del suelo (MapBiomas) y comparando:
- cada AP,
- su entorno inmediato (buffer),
- y su ecorregión correspondiente.
El objetivo es construir una base de datos multianual completa, lista para análisis avanzados en Python, SQL y Power BI.

## 🎯 2. Objetivo general
Evaluar la efectividad de las áreas protegidas argentinas para contener procesos de cambio de uso del suelo y vegetación (CUSV) entre 1985 y 2024, mediante indicadores espaciales multianuales y comparaciones multiescalares.

## 🎯 3. Objetivos específicos
- Construir una tabla multianual (1985–2024) con indicadores ecológicos para cada AP.
- Calcular la proporción de superficie transformada (ST) y vegetación natural por año.
- Generar buffers estandarizados alrededor de cada AP (p.ej. 10 km).
- Calcular ST y vegetación natural también para:
- el buffer,
- la ecorregión.
- Incorporar NDVI anual como indicador de productividad y vigor de la vegetación.
- Calcular tasas de cambio por década y para todo el período.
- Clasificar cada AP según categorías de efectividad adaptadas del Cuadro 3.2 del capítulo mexicano:
- Efectiva
- Efectiva amenazada
- No efectiva
- No efectiva amenazada
- Deteriorada
- Integrar la base final en SQL para análisis tabulares avanzados.
- Construir un dashboard en Power BI para comunicar hallazgos.

## 🧠 4. Justificación conceptual
Este proyecto se apoya en el marco de integridad ecológica y planeación sistemática de la conservación, siguiendo la literatura internacional y el enfoque del capítulo:
“El estado de conservación, medido en función de los cambios en el uso del suelo y la vegetación (CUSV), constituye un indicador clave de integridad ecológica.”

La efectividad de un área protegida no se evalúa en aislamiento, sino en relación con:
- su entorno inmediato (buffer),
- y su ecorregión (unidad ecológica mayor).
Además, incorporamos NDVI anual como indicador complementario de integridad ecológica. NDVI permite detectar degradación sutil incluso cuando no hay cambios de categoría en MapBiomas, por ejemplo:
- pérdida de vigor o productividad vegetal,
- efectos de incendios, sequías o sobrepastoreo,
- degradación dentro de clases que permanecen “naturales”,
- recuperación post-disturbio.
Por eso, NDVI se convierte en un indicador esencial para complementar ST y obtener una visión más completa de la integridad ecológica de cada AP.

## 🧱 5. Metodología general
5.1. Datos utilizados
- MapBiomas Argentina (1985–2024)
- Shapefile de Áreas Protegidas (APN + provinciales + municipales)
- Ecorregiones de Argentina (Burkart / Olson)
- NDVI anual (Landsat o dataset equivalente)
5.2. Indicadores principales
- ST = proporción de superficie transformada
- Nat = proporción de vegetación natural
- Pix_validos = cantidad de píxeles válidos por año
- NDVI = índice de vegetación de diferencia normalizada (promedio anual)
- ΔST = tasa de cambio de ST
- ΔNDVI = tendencia temporal del NDVI
El NDVI anual se calcula para:
- cada AP,
- su buffer de 10 km,
- y su ecorregión.
5.3. Escalas de análisis
- AP
- Buffer de 10 km
- Ecorregión
5.4. Pipeline técnico (Python)
- Cargar shapefile de AP.
- Reproyectar al CRS de los rasters.
- Calcular ST y Pix_validos por AP para cada año (1985–2024).
- Generar buffer de 10 km por AP.
- Calcular ST y Pix_validos por buffer.
- Calcular ST y Pix_validos por ecorregión.
- Calcular NDVI anual por AP, buffer y ecorregión.
- Construir tabla multianual final (sin merges pesados).
- Calcular tasas de cambio por década y totales.
- Clasificar efectividad según matriz adaptada del Cuadro 3.2.

## 🧩 6. Clasificación de efectividad (adaptación del Cuadro 3.2)
Basada en comparaciones de ΔST:
|  |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 


NDVI se utiliza como indicador secundario para interpretar integridad ecológica:
- NDVI_AP < NDVI_buffer → presión externa alta
- NDVI_AP < NDVI_ecorregión → integridad ecológica baja
- NDVI_AP en aumento → recuperación
- NDVI_AP en descenso → degradación

## 🗂️ 7. Estructura de la tabla multianual final
### 7.1. Variables estáticas
- Nombre
- Provincia
- Ecorregión
- Categoría de protección
- Superficie (ha)
- Año de creación
### 7.2. Variables anuales (AP)
- ST_YYYY
- Nat_YYYY
- Pix_YYYY
- NDVI_YYYY
### 7.3. Variables anuales (buffer)
- ST_buf10_YYYY
- Nat_buf10_YYYY
- Pix_buf10_YYYY
- NDVI_buf10_YYYY
### 7.4. Variables anuales (ecorregión)
- ST_ecorreg_YYYY
- Nat_ecorreg_YYYY
- NDVI_ecorreg_YYYY
### 7.5. Derivadas
- ΔST_1985_2024
- ΔST_buf10_1985_2024
- ΔST_ecorreg_1985_2024
- ΔNDVI_1985_2024
- ΔNDVI_buf10_1985_2024
- ΔNDVI_ecorreg_1985_2024
- Clasificación_efectividad
Nota: No se incluyen NDVI mínimo, máximo ni desviación estándar para mantener la tabla liviana.
Estos valores pueden calcularse fácilmente en SQL o Power BI si se necesitan.


## 🧰 8. Integración con SQL
La tabla final se exporta a SQLite para:
- análisis tabulares,
- creación de vistas,
- consultas analíticas,
- preparación para Power BI.
Ejemplos de consultas:
- Ranking de AP por efectividad
- Tendencias por ecorregión
- Comparación AP vs buffer
- Identificación de AP amenazadas

## 📊 9. Visualización en Power BI
El dashboard incluirá:
- mapa interactivo de efectividad (ST + NDVI),
- tendencias temporales por AP,
- comparaciones AP–buffer–ecorregión,
- análisis por provincia/ecorregión,
- indicadores clave (KPIs).

## 🧭 10. Limitaciones
Siguiendo el capítulo mexicano:
“La metodología excluye procesos socioeconómicos y políticos asociados a los cambios en el uso del suelo.”

Este análisis es biofísico y espacial; la interpretación debe complementarse con información social y de manejo.
