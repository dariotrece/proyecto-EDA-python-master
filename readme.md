### Proyecto

Análisis exploratorio de datos (EDA) sobre campañas de marketing bancario y características de clientes.

Este proyecto forma parte del módulo **“Python for Data”** y tiene como objetivo practicar limpieza de datos, análisis descriptivo y visualización sencilla con **pandas** y  **numpy** .

### Objetivos

* Unir dos fuentes de datos (CSV + Excel) para obtener un dataset enriquecido.
* Limpiar y transformar datos clave.
* Calcular métricas básicas y responder preguntas iniciales sobre las campañas.
* Exportar tablas y métricas para crear un dashboard en Google Sheets / Excel.

### Datos usados

1. **bank-additional.csv** – Campañas de marketing directo.
2. **customer-details.xlsx** – Detalles demográficos y de comportamiento de clientes (3 hojas integradas).

### Pasos realizados

1. **Carga y limpieza básica** del CSV:
   * Eliminación de índice fantasma y duplicados por `id_`.
   * Conversión de columnas clave a tipo `str`.
2. **Carga y unión** del Excel de clientes con el CSV mediante `id_`.
3. **Cálculo de KPIs**: número de registros y % de suscripción (“yes”).
4. **Control de calidad** : nulos y tipos en columnas clave.
5. **Creación de columnas sencillas** :

* `tenure_months`: meses como cliente.
* `kids_total`: suma de niños y adolescentes en el hogar.

1. **Análisis descriptivo** (groupby) y tabla resumen:
   * % de “yes” por método de contacto.
   * % de “yes” por educación y mes de contacto (tablas).
2. **Visualización en Python** : un gráfico de barras de % “yes” por método de contacto.
3. **Exportación** de datasets y resúmenes a la carpeta `data_final/` para usarlos en un dashboard.

### Archivos generados en `data_final/`

* `bank_join_base.csv` – Dataset combinado.
* `summary_yes_by_contact.csv` – % yes por método de contacto.
* `summary_yes_by_education.csv` – % yes por educación.
* `summary_yes_by_month.csv` – % yes por mes.
* `kpis_bank.csv` – KPIs básicos.

### Tecnologías usadas

* **Python 3** ,  **pandas** ,  **numpy** , **matplotlib** (solo para un gráfico sencillo).
* Visual Studio Code / Jupyter Notebook.

### Conclusiones iniciales

* El método de contacto influye en la tasa de suscripción.
* Se observan diferencias según educación y mes de contacto.
