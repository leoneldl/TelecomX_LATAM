# 📊 Telecom X - Análisis de Evasión de Clientes (Churn)

## 📌 Descripción del Proyecto

Este proyecto analiza la **evasión de clientes (Churn)** en Telecom X.  
La empresa enfrenta una alta tasa de cancelación de servicios y necesita comprender qué factores influyen en la decisión de los clientes de abandonar la compañía.

A través de técnicas de **análisis de datos**, este proyecto busca identificar **patrones, tendencias y variables relevantes** que ayuden a desarrollar estrategias para mejorar la retención de clientes.

---

# 🎯 Objetivos

- Importar y manipular datos desde una API en formato JSON.
- Aplicar el proceso **ETL (Extracción, Transformación y Carga)**.
- Realizar **limpieza y transformación de datos**.
- Ejecutar un **Análisis Exploratorio de Datos (EDA)**.
- Crear visualizaciones para identificar patrones de evasión.
- Generar insights que ayuden a reducir el churn.

---

# 🛠 Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando las siguientes herramientas:

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Requests**


# 📂 Estructura del Proyecto

---

# 🔄 Proceso de Análisis

## 1️⃣ Extracción de Datos

Los datos fueron obtenidos desde una API en formato JSON y convertidos en un DataFrame de Pandas.

```python
url = "https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json"

data = requests.get(url).json()

df = pd.json_normalize(data)
