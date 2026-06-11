# Proyecto Aprendizaje Automático

Análisis exploratorio de datos y modelos de clasificación para predecir `id_ProductoGeneral` a partir del dataset `Datos.csv`.

---

## Estructura del proyecto

```
Proyecto Aprendizaje Automatico/
├── Datos.csv
├── analisis_exploratorio - K-nn.ipynb
├── analisis_exploratorio - Random Forest.ipynb
├── requirements.txt
└── README.md
```

---

## Notebooks

### `analisis_exploratorio - K-nn.ipynb`

Análisis exploratorio completo más modelo de clasificación **K-Nearest Neighbors (K-NN)**.

| Sección | Descripción |
|---------|-------------|
| 1. Importar librerías | Carga de dependencias |
| 2. Cargar datos | Lectura de `Datos.csv` (separador `;`, encoding UTF-8) |
| 3. Dimensiones | Filas, columnas y nombres de variables |
| 4. Tipos de datos | Clasificación numérica vs. categórica |
| 5. Valores faltantes | Conteo y porcentaje por columna con visualización |
| 6. Cardinalidad | Valores únicos por variable categórica |
| 7. Resumen estadístico | Estadísticos descriptivos numéricos y categóricos |
| 8. Label Encoding | Codificación de `ClaveProdServ`, `RFC_Emisor`, `RFC_Receptor`, `cl_ClaveProductoVolumetricos`, `cl_ClaveSubProductoVolumetricos` |
| 9. Correlación | Matriz de correlación de Pearson con mapa de calor |
| 10. Modelo K-NN | Entrenamiento, selección de K óptimo y evaluación |

**Features del modelo K-NN:**
- `RFC_Emisor_encoded`
- `RFC_Receptor_encoded`
- `ClaveProdServ_encoded`
- `ValorUnitario`
- `nu_Cantidad`
- `id_Plaza`

**Métricas evaluadas:** Accuracy, F1-Score (weighted), AUC-ROC (macro One-vs-Rest)

---

### `analisis_exploratorio - Random Forest.ipynb`

Análisis exploratorio completo más modelo de clasificación **Random Forest** con features numéricas + texto (TF-IDF).

| Sección | Descripción |
|---------|-------------|
| 1–9 | Igual que el notebook K-NN |
| 10. Preparación de datos | Combinación de features numéricas y vectorización TF-IDF de `DescripcionConcepto` |
| 11. Modelo Random Forest | Entrenamiento con 200 árboles, evaluación y análisis de importancia de features |

**Features del modelo Random Forest:**
- `RFC_Emisor_encoded`, `RFC_Receptor_encoded`, `ClaveProdServ_encoded`, `ValorUnitario`, `nu_Cantidad`, `id_Plaza` (numéricas)
- `DescripcionConcepto` (texto vectorizado con TF-IDF, máx. 300 términos, bigramas)

**Métricas evaluadas:** Accuracy, F1-Score (weighted), AUC-ROC (weighted One-vs-Rest)

---

## Dataset

| Parámetro | Valor |
|-----------|-------|
| Archivo | `Datos.csv` |
| Separador | `;` |
| Encoding | UTF-8 |
| Columna fecha | `fh_Documento` |
| Variable objetivo | `id_ProductoGeneral` |

---

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

Abrir cada notebook en VS Code o Jupyter y ejecutar las celdas en orden secuencial. Las celdas deben ejecutarse desde la **celda 1** hasta la última, ya que el DataFrame `df` se construye y enriquece progresivamente.
