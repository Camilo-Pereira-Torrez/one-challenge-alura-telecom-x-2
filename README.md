# Telecom X LATAM - Predicción de Churn - Part 2

Este proyecto contiene el preprocesamiento de datos y la construcción de modelos
de Machine Learning para predecir la fuga de clientes (Churn) de **Telecom X LATAM**.
Partiendo del dataset limpio generado en la Parte 1, se entrenan y evalúan modelos
predictivos para identificar clientes en riesgo de cancelación.

## 📂 Estructura del Proyecto

* `TelecomX_LATAM.ipynb`: Jupyter Notebook principal con todo el pipeline de ML.
* `data.csv`: Dataset limpio generado en la Parte 1, listo para modelado.
* `requirements.txt`: Dependencias del proyecto.

## Requisitos y Dependencias

Para ejecutar el notebook se recomienda utilizar el entorno virtual (`venv`) incluido
y el archivo de dependencias `requirements.txt`.

1. **Activar el entorno virtual:**
   * En Linux/macOS:

     ```bash
     source venv/bin/activate
     ```

   * En Windows (CMD):

     ```cmd
     venv\Scripts\activate.bat
     ```

   * En Windows (PowerShell):

     ```powershell
     .\venv\Scripts\Activate.ps1
     ```

2. **Instalar las dependencias:**

   ```bash
   pip install -r requirements.txt
   ```

## Cómo Ejecutar el Proyecto

1. Abre tu terminal y navega hasta la carpeta del proyecto.
2. Ejecuta el servidor de Jupyter:

   ```bash
   jupyter notebook
   ```

3. Abre el archivo `TelecomX_LATAM.ipynb` y ejecuta las celdas secuencialmente.

También puedes usar VSCode directamente mediante extensiones.

## Pipeline de Machine Learning

1. **Eliminación de columnas irrelevantes** — Se elimina `customerID`
2. **Encoding** — Variables categóricas codificadas con `get_dummies` y `drop_first=True`
3. **Verificación de desbalance** — 73.42% No Churn / 26.58% Churn
4. **Separación de datos** — Split 80/20 con `stratify=y`
5. **Entrenamiento de modelos**:
   * Regresión Logística con `StandardScaler` y `class_weight='balanced'`
   * Random Forest con `class_weight='balanced'`
6. **Evaluación** — Accuracy, Precision, Recall, F1-Score y matriz de confusión
7. **Análisis de importancia de variables**

## Resultados

| Métrica | Regresión Logística | Random Forest |
| --- | --- | --- |
| Accuracy | 0.7456 | 0.7846 |
| Precision | 0.5138 | 0.6310 |
| Recall | 0.7968 | 0.4572 |
| F1-Score | 0.6247 | 0.5302 |

La **Regresión Logística** fue seleccionada como modelo principal por su alto Recall,
detectando el 79% de los clientes que realmente cancelan.

## Posibles Problemas y Soluciones

* **Error: `ModuleNotFoundError`**
  * *Solución:* Asegúrate de tener el entorno virtual activado e instala las
    dependencias con `pip install -r requirements.txt`.

* **Error al cargar `data.csv`**
  * *Solución:* Verifica que el archivo `data.csv` esté en la misma carpeta
    que el notebook. Este archivo es generado por el notebook de la Parte 1.
