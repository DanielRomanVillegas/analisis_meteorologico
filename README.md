# 🌦️ Análisis de Datos Meteorológicos con NumPy

Análisis Exploratorio de Datos sobre registros meteorológicos utilizando Python, Pandas y NumPy.

---

## 📋 Objetivo

Analizar un conjunto de datos meteorológicos del mundo real aplicando técnicas de manipulación de arrays, tratamiento de datos faltantes y análisis estadístico básico. Este proyecto busca poner en práctica los conceptos de **arrays de NumPy**, **limpieza de datos**, **manejo de valores nulos** y **estadística descriptiva**, partiendo de un DataFrame de Pandas.

---

## 📂 Dataset

El archivo `datos_meteorologicos.csv` contiene los registros meteorológicos diarios a analizar. Incluye las siguientes columnas:

| Columna | Descripción |
|---------|-------------|
| `Fecha` | Fecha del registro meteorológico |
| `Temperatura` | Temperatura registrada |
| `Precipitación` | Cantidad de precipitación registrada |
| `Humedad` | Porcentaje de humedad registrado |

- **Nota:** Los valores faltantes en las columnas numéricas se reemplazan por el promedio de su respectivo array.

---

## 🛠️ Tecnologías

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-013243?logo=numpy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 🗂️ Estructura del proyecto

```
analisis-meteorologico/
│
├── Data/
│   ├── datos_meteorologicos.csv              # Dataset con los registros meteorológicos
│   └── resultados.csv                        # Resultados exportados del análisis
├── Análisis_de_Datos_Meteorológicos.ipynb    # Notebook principal con el análisis
└── README.md
```

---

## 📊 Tareas del análisis

1. **Cargar los Datos** — Crear un DataFrame a partir del archivo `datos_meteorologicos.csv`.
2. **Exploración Inicial** — Realizar observaciones iniciales con Pandas (`info`, `describe`, revisión de nulos y duplicados).
3. **Conversión a NumPy** — Convertir las columnas del DataFrame en arrays de NumPy.
4. **Limpieza de Datos** — Identificar los valores faltantes en los arrays y reemplazarlos por el promedio de cada array.
5. **Análisis Estadístico** — Extraer información clave de los arrays:
   - ¿Cuál es la temperatura promedio?
   - ¿Cuál fue el total de precipitaciones?
   - ¿Cuál fue la humedad máxima registrada?
   - ¿Cuál fue la fecha más calurosa?
   - ¿Cuál fue la fecha más fría?
6. **Exportar Resultados** — Guardar los resultados obtenidos en un nuevo archivo CSV (`resultados.csv`).

---

## 🔍 Hallazgos principales

- 🌡️ Se calculó la **temperatura promedio** del periodo analizado.
- 🌧️ Se obtuvo el **total acumulado de precipitaciones**.
- 💧 Se identificó la **humedad máxima registrada**.
- 🔥 Se determinó la **fecha más calurosa** y ❄️ la **fecha más fría** del conjunto de datos.

---

## 👤 Autor

**Daniel Roman Villegas**  
[GitHub](https://github.com/DanielRomanVillegas)
