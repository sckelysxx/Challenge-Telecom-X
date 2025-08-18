# Challenge-Telecom-X

# Análisis de Evasión de Clientes (Churn Analysis)

## 📌 Descripción del Proyecto
Este proyecto tiene como objetivo analizar un conjunto de datos de clientes para identificar patrones y factores que influyen en la evasión de clientes (*churn*) en un servicio de telecomunicaciones. El dataset incluye información personal, servicios contratados y detalles financieros. Se trabaja sobre datos anidados, los cuales fueron transformados para facilitar el análisis.

---

## 🗂️ Estructura del Proyecto

### 🔹 Carga y Limpieza de Datos
- Se importaron los datos desde un archivo `.json` alojado en GitHub.
- Se eliminaron valores nulos, duplicados y estructuras inconsistentes.
- Se normalizaron los datos anidados (servicios, información del cliente, pagos).

### 🔹 Transformación de Variables
- Se creó la variable `Cuentas_Diarias` a partir del cargo mensual dividido por 30.
- La variable objetivo `Churn` fue transformada de valores booleanos a formato binario y categórico para facilitar análisis numérico y visual.
- Se agruparon servicios y se calcularon recuentos por cliente.

### 🔹 Análisis Exploratorio
- Se utilizaron histogramas, gráficos KDE, boxplots y barras para explorar diferencias entre clientes que se quedan y los que se van.
- Se analizaron variables como el género, método de pago, tipo de contrato, duración de permanencia y cantidad de servicios.

### 🔹 Correlación
- Se generó una matriz de correlación para variables numéricas clave.
- Se identificaron relaciones entre la evasión y variables como `tenure`, `monthly_charges` y `Cuentas_Diarias`.

### 🔹 Visualización
- Se utilizaron gráficos de dispersión, mapas de calor y comparativas por categorías (`Contrato`, `Método de Pago`, etc.) para visualizar patrones.

---

## 💾 Requisitos

- Python 3.x  
- Pandas  
- Matplotlib  
- Seaborn  
- Jupyter Notebook (o Google Colab)
- 
