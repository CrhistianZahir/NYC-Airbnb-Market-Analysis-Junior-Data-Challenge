🗽 NYC Airbnb Market Analysis: Junior Data Challenge
📌 Escenario de Negocio
Una firma de inversión inmobiliaria busca entender el panorama de alquileres de corto plazo en Nueva York para el año 2026. Como Data Analyst, se me ha encomendado la tarea de transformar los datos crudos de Airbnb en una serie de insights accionables que definan la estrategia de precios y popularidad por distritos.

🎯 El Reto (Technical Challenge)
El objetivo es demostrar habilidades en la manipulación de datos con Python, limpieza de datasets ruidosos y comunicación visual de resultados. El proyecto se divide en tres fases críticas:

1. Preparación y Sanitización (ETL)
Limpieza de Precios: Transformación de datos tipo string a formato numérico, eliminando caracteres especiales ($ ,).

Tratamiento de Nulos: Imputación lógica de valores faltantes en la métrica de reseñas mensuales (reviews_per_month).

Filtrado de Calidad: Eliminación de registros con precios erróneos ($0) y acotación de valores atípicos para un análisis realista del mercado masivo.

2. Análisis Descriptivo (EDA)
Identificación de la composición del mercado por tipo de habitación.

Cálculo de benchmarks de precios promedio por cada distrito (Neighbourhood Groups).

Análisis de la disponibilidad y rotación de inventario.

3. Visualización de Correlaciones
Construcción de gráficos de dispersión para validar la hipótesis: ¿Influye el precio en la cantidad de reseñas recibidas?

🛠️ Herramientas Utilizadas
Python 3.x

Pandas: Para la manipulación y limpieza de estructuras de datos.

Matplotlib & Seaborn: Para la creación de visualizaciones estadísticas.

Jupyter Notebook: Como entorno de desarrollo y documentación del análisis.

📊 Principales Hallazgos
Dominio de Privacidad: Los apartamentos completos representan la mayoría del mercado, sugiriendo que el cliente de NYC prioriza la independencia.

Efecto Precio-Volumen: Existe una correlación inversa clara; los alojamientos con precios menores a $200 concentran el 80% de la actividad de reseñas.

Distrito Premium: Manhattan se mantiene como el líder en precios, duplicando el promedio de distritos como el Bronx o Staten Island.


El dataset se obtuvo desde kaggle, adjunto enlace a continuación: https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data
