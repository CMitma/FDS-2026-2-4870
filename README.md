# Análisis de tendencias de videos de YouTube en Francia

## 1. Objetivo del proyecto

Desarrollar un proyecto de Ciencia de Datos para analizar los registros de videos en tendencia de YouTube en Francia, con el propósito de identificar patrones de popularidad, interacción y comportamiento temporal que permitan apoyar las decisiones de una empresa de marketing digital.

El proyecto aplica la metodología CRISP-DM, incluyendo el entendimiento del negocio y de los datos, su preparación, el análisis de requerimientos, la construcción de un modelo predictivo y la formulación de conclusiones y recomendaciones.

## 2. Integrantes

Proyecto desarrollado por estudiantes de Ciencias de la Computación de la Universidad Peruana de Ciencias Aplicadas (UPC).

| Código | Integrante |
|---|---|
| u202420007 | Cielo Anahí Mitma Ayala |
| u202321351 | Iyari Maryuri Karin Alejandro Zelada |
| u202419766 | Nicole Abigail Sánchez Martínez |

## 3. Descripción del conjunto de datos

Se utilizó el conjunto de datos Trending YouTube Video Statistics correspondiente a Francia.

**Archivos utilizados:**

- `FRvideos_cc50_202101.csv`: contiene los registros diarios de videos que alcanzaron tendencias en YouTube en Francia.
- `FR_category_id.json`: contiene la descripción de las categorías identificadas mediante códigos numéricos.

**Características principales:**

- Registros originales: 40 724.
- Variables originales: 20.
- Videos únicos: 30 581.
- Periodo analizado: 14 de noviembre de 2017 al 14 de junio de 2018.
- País: Francia.

Cada fila representa la aparición de un video en una fecha determinada de tendencia. Un mismo video puede aparecer en diferentes fechas.

Durante la preparación se integraron los archivos CSV y JSON, se revisaron los valores faltantes y duplicados, se analizaron los valores atípicos y se construyeron dos variables derivadas: `days_to_trend` y `total_interactions`.

**Estructura del conjunto de datos:**

- `data/`: contiene los archivos originales y el conjunto de datos preparado.

## 4. Principales conclusiones

- **Presencia por categorías:** Entertainment, People & Blogs, Comedy y Sports concentran aproximadamente el 60 % de los registros de tendencia analizados.
- **Interacción:** Music destaca por su promedio de Me gusta por registro. Entertainment presenta una proporción de Me gusta inferior al promedio global.
- **Relación entre vistas y comentarios:** se identifican diferencias entre categorías en la cantidad relativa de comentarios respecto a las visualizaciones.
- **Presencia de canales:** Troom Troom FR registra la mayor frecuencia, con 195 apariciones y 149 videos únicos.
- **Modelo predictivo:** la regresión lineal múltiple obtuvo un MAE de 231 617 vistas y un RMSE de 613 252 vistas. Frente al modelo de persistencia, redujo el MAE aproximadamente 13,8 % y el RMSE 25,5 %.

Los resultados corresponden exclusivamente a los registros de tendencias de Francia durante el periodo analizado. Las variables geográficas incorporadas al conjunto de datos fueron asignadas aleatoriamente y no permiten formular conclusiones geográficas reales.

## 5. Estructura del repositorio

```text
FDS-2026-2-4870/
│
├── data/
│   ├── FRvideos_cc50_202101.csv
│   ├── FR_category_id.json
│   └── FRvideos_preparado.csv
│
├── code/
│   └── Trabajo_TB2_YouTube_Francia.ipynb
│
└── README.md
```

## 6. Licencia

La licencia del código fuente del proyecto está pendiente de definición por parte del equipo.

Los archivos originales del conjunto de datos mantienen las condiciones de uso y distribución establecidas por su fuente original. La inclusión de datos en este repositorio no implica que el equipo sea titular de sus derechos.
