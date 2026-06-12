# Análisis Geoespacial y Comercial de Barberías en Mérida, Yucatán

Un proyecto integral de Ciencia de Datos y *Location Intelligence* diseñado para explorar la distribución, densidad, calidad y patrones comerciales del mercado de barberías en Mérida, Yucatán. 

Este análisis combina estadística inferencial, algoritmos espaciales y procesamiento de lenguaje natural para revelar realidades del mercado que van más allá del simple "rating" en mapas.

---

## Descripción del Proyecto
El objetivo de este proyecto es desmitificar la competencia en el sector del cuidado personal masculino local. A través de la extracción de datos reales y la aplicación de métricas avanzadas (como el Wilson Score y la Curva de Lorenz), se identificaron zonas de hipercompetencia ("océanos rojos"), oportunidades geográficas ("océanos azules"), y los factores operativos que determinan el éxito o fracaso de un negocio en la ciudad.

*Nota: Este análisis fue desarrollado como entrega final de la asignatura CD-15 Ciencia de Datos, con fines académicos y de investigación técnica.*

## 🗂️ Fuente de Datos (Data Sourcing)
Toda la información geoespacial, de negocio, reseñas y horarios operativos utilizada en este análisis fue extraída de manera automatizada consumiendo la **Google Places API (New)**. 
Se procesó un total de **744 barberías** y **38,157 reseñas**, manejando respuestas en formato JSON e implementando paginación y manejo de tokens para barrer el área metropolitana de Mérida mediante una cuadrícula de coordenadas espaciales.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python
* **Entorno:** Jupyter Notebook
* **Extracción:** API REST (Google Places API), `requests`, `json`
* **Procesamiento de Datos:** `pandas`, `numpy`
* **Análisis Espacial y ML:** `scipy.stats`, `sklearn.neighbors` (BallTree)
* **Visualización:** `matplotlib`, `seaborn`, `folium` (HeatMaps y Marcadores)

---

## 📊 Hallazgos y Conclusiones Principales

El análisis reveló descubrimientos estratégicos vitales sobre el comportamiento del mercado digital y físico en la ciudad:

### 1. El engaño del "Rating Promedio" y la solución del Wilson Score
* La mediana de calificación de las barberías en Mérida es de **4.9 estrellas**, y el 81.6% tiene calificaciones mayores a 4.5. El rating crudo resultó ser inútil para medir calidad real.
* Se implementó el **Wilson Score** (Límite inferior del intervalo de confianza) para penalizar negocios con calificaciones perfectas pero sin volumen de reseñas. Esto alteró radicalmente el ranking: locales con "5.0" estrellas pero solo 1 reseña cayeron casi 600 posiciones, revelando a los verdaderos líderes del mercado.

### 2. Desigualdad Digital Extrema (Índice de Gini)
* Se calculó la Curva de Lorenz para la visibilidad digital, resultando en un **Coeficiente de Gini de 0.7410** (una desigualdad más extrema que la distribución de ingresos del país). 
* El **80% de las barberías tiene solo el 23.6% de las reseñas**, mientras que un solo negocio concentra más del 12% del total de las opiniones del mercado.

### 3. Minería de Texto (NLP) y Satisfacción del Cliente
El análisis de sentimientos en el texto de las reseñas demostró empíricamente qué factores dictan el éxito:
* **El mayor punto de dolor:** El tiempo de espera y la impuntualidad arrastran las calificaciones a un promedio crítico de **3.69 estrellas**.
* **El motor del 5.0:** El ambiente, las instalaciones (climatización) y el confort elevan la satisfacción a un promedio de **4.70 estrellas**.

### 4. Canibalización y Geografía Comercial (KNN & Heatmaps)
* Mediante árboles espaciales (`BallTree`) y métrica Haversine, se descubrió que la distancia mediana entre un negocio y su competidor más cercano es de apenas **205 metros**. 
* Existen "Zonas Rojas" de hipercompetencia (Centro Histórico, Caucel) donde la distancia física deja de ser un diferenciador.
* Se descubrió la "Paradoja del Sureste": Zonas con ratings altísimos pero nula validación estadística (pocas reseñas).

### 5. Océanos Azules Operativos
La minería de horarios de apertura reveló dos ventajas competitivas masivas para nuevos negocios:
* **Mercado Dominical:** El 49% de las barberías cierran los domingos.
* **Mercado Nocturno:** La hora estándar de cierre en la ciudad son las 8:00 PM, dejando desatendida a gran parte de la clase trabajadora que sale a esa hora.

---

## 🚀 Cómo visualizar el proyecto
Debido a que los mapas interactivos de Folium no siempre se renderizan de forma nativa en la vista previa de GitHub:
1. Clona este repositorio: `git clone [TU_ENLACE_AQUI]`
2. Instala las dependencias necesarias.
3. Abre el archivo principal `.ipynb` en tu entorno local (Jupyter Lab/Notebook) o cárgalo en Google Colab para poder interactuar con los mapas de calor, el clustering espacial y las gráficas.