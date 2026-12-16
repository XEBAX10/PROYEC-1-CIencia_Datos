# Grupo 3 — Proyecto 4: Presuntos homicidios en Colombia (2015–2024)

Código reproducible del artículo del P4 (Ciencia de Datos, Univalle sede Tuluá).
Pregunta: ¿se puede predecir si un presunto homicidio fue cometido con arma de fuego, y el modelo funciona igual para todos los grupos?

**Integrantes:** Sebastián Barco · Alejandra · Santiago Montoya · Laura Sofía Rivera Arias
**Repositorio de los proyectos 1, 2 y 3:** https://github.com/XEBAX10/PROYEC-1-CIencia_Datos

## Contenido
| Archivo | Qué es |
|---|---|
| `notebook_final.ipynb` | Todo el proceso CRISP-DM: EDA, Pipeline, Cross Validation (K=5 estratificado), Grid Search, análisis de errores y de sesgo |
| `homicidios_colombia_2015_2024.csv` | Dataset *Presuntos Homicidios. Colombia, 2015 a 2024. Cifras definitivas* (Medicina Legal, datos.gov.co) |
| `requirements.txt` | Librerías necesarias |

## Cómo reproducirlo
1. Instalar Python 3.11 o superior.
2. En la carpeta del proyecto:
   ```bash
   pip install -r requirements.txt
   ```
3. Abrir `notebook_final.ipynb` en Jupyter o VS Code, dejando el CSV en la **misma carpeta**.
4. Ejecutar **Restart + Run All**. Tarda entre 15 y 25 minutos; lo más lento es el Grid Search del Random Forest.

Al terminar se generan la carpeta `figuras/` (8 figuras del artículo), `tabla_metricas_cv.csv`, `tabla_grid_search.csv`, `tabla_sesgo.csv` y `modelo_final.joblib` (Pipeline entrenado).

## Reproducibilidad
Se usa `random_state=42` en todos los modelos, en los folds del Cross Validation, en la muestra del Grid Search y en las búsquedas.
