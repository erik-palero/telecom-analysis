# Telecom Analysis — ConnectaTel

Análisis exploratorio y de segmentación de clientes para **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta el año 2024.

## 🎯 Objetivo

Evaluar el comportamiento de los clientes de ConnectaTel para construir un perfil estadístico, detectar comportamientos atípicos (outliers y valores sentinel), y crear segmentos de clientes que permitan identificar patrones de consumo y sugerir mejoras en la oferta de planes.

## 📂 Datasets utilizados

| Archivo | Descripción |
|---|---|
| `plans.csv` | Información de los planes actuales: precio mensual, minutos incluidos, GB incluidos, mensajes incluidos y costos por excedente. |
| `users.csv` | Información de los clientes: nombre, edad, ciudad, fecha de registro, plan y fecha de cancelación (`churn_date`). |
| `usage.csv` | Detalle del uso real del servicio por usuario: tipo de evento (llamada/mensaje), fecha, duración (llamadas) y longitud (mensajes). |

## 🔍 Etapas del análisis

1. **Carga y exploración inicial** — revisión de la estructura, dimensiones y tipos de datos de los tres datasets.
2. **Identificación de problemas de calidad de datos**
   - Conteo y proporción de valores nulos por columna.
   - Detección de valores inválidos y sentinels (edad `-999`, ciudad `"?"`, fechas de registro imposibles del año 2026).
   - Revisión y estandarización de formatos de fecha.
3. **Limpieza de datos** — corrección de sentinels (imputación con mediana, marcado como `NaN`/`NaT`) y verificación de que los nulos en `duration`/`length` son **MAR** (Missing At Random), dependientes de la columna `type`.
4. **Construcción de un resumen de uso por usuario** — agregación de `usage` por `user_id` (cantidad de mensajes, llamadas y minutos totales) y combinación con la tabla `users`.
5. **Visualización de distribuciones y detección de outliers** — histogramas por tipo de plan y boxplots con el método IQR para `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
6. **Segmentación de clientes**
   - Por **nivel de uso**: Bajo uso, Uso medio, Alto uso.
   - Por **edad**: Joven (<30), Adulto (30-59), Adulto Mayor (60+).
7. **Análisis ejecutivo** — síntesis de hallazgos y recomendaciones de negocio orientadas a segmentación y diseño de planes.

## 📊 Principales hallazgos

- Los problemas de calidad de datos detectados (sentinels, nulos atípicos) representaron, en todos los casos, menos del 1.5% de las filas, por lo que se corrigieron sin afectar significativamente el tamaño de la muestra.
- El comportamiento de uso (mensajes, llamadas, minutos) es muy similar entre los planes **Básico** y **Premium**, lo que sugiere que la oferta actual no segmenta bien según el consumo real.
- La edad tampoco resultó ser un factor determinante del nivel de uso: las proporciones de Bajo/Medio/Alto uso son consistentes entre los tres grupos de edad.
- Se identificó un segmento de **heavy users** (consumo de llamadas superior a ~62 minutos, hasta 155 minutos) que representa una oportunidad comercial para un plan de mayor valor.

## 🛠️ Cómo ejecutar el notebook

### Opción 1: Google Colab
1. Abre [Google Colab](https://colab.research.google.com/).
2. Sube el archivo `telecom-analysis.ipynb` (`Archivo → Subir notebook`).
3. Sube los archivos `plans.csv`, `users_latam.csv` y `usage.csv` a la sesión de Colab, o ajusta las rutas de `pd.read_csv()` según donde los almacenes (por ejemplo, Google Drive).
4. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).

### Opción 2: Entorno local con Jupyter
```bash
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook telecom-analysis.ipynb
```
Asegúrate de tener los tres archivos CSV en la ruta esperada por el notebook (`/datasets/` o la ruta que ajustes en las celdas de carga de datos).

## 📦 Requisitos

- Python 3.9+
- pandas
- numpy
- seaborn
- matplotlib

## 📁 Estructura del repositorio

```
telecom-analysis/
├── telecom-analysis.ipynb   # Notebook con el análisis completo
└── README.md                # Este archivo
```
