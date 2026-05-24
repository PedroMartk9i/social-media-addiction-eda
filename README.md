# Estudio Estadistico: Impacto de la Adiccion a Redes Sociales en Estudiantes

Investigacion cientifica basada en datos que analiza la relacion entre la adiccion a redes sociales y variables asociadas al bienestar estudiantil, incluyendo calidad del sueno, salud mental, rendimiento academico y habitos digitales.

## Descripcion

Este proyecto constituye un **Analisis Exploratorio de Datos (EDA)** completo con formulacion y validacion de hipotesis mediante pruebas estadisticas inferenciales. A traves de tecnicas de estadistica descriptiva e inferencial, se identifican patrones significativos y se cuantifica el impacto potencial del uso excesivo de redes sociales sobre distintos indicadores conductuales y psicologicos en estudiantes.

### Pregunta de investigacion

> *Existen relaciones estadisticamente significativas entre variables asociadas al uso de redes sociales --como genero, plataforma mas utilizada y tiempo de uso diario-- y factores relacionados con adiccion, salud mental y percepcion del impacto academico en estudiantes?*

## Dataset

**Student Social Media Addiction Analysis Dataset**
- **Fuente:** [Kaggle](https://www.kaggle.com/datasets/zahranusratt/student-social-media-addiction-analysis-dataset)
- **Registros:** 705 estudiantes
- **Variables:** 13 columnas (demograficas, academicas y comportamentales)
- **Cobertura:** Estudiantes de multiples paises

### Variables principales

| Variable | Tipo | Descripcion |
|---|---|---|
| `Avg_Daily_Usage_Hours` | Continua | Tiempo promedio diario en redes sociales |
| `Addicted_Score` | Discreta (1-10) | Indice de adiccion a redes sociales |
| `Mental_Health_Score` | Discreta (1-10) | Indicador de salud mental |
| `Most_Used_Platform` | Categorica | Plataforma de redes sociales mas usada |
| `Affects_Academic_Perf` | Binaria | Percepcion de impacto academico (Si/No) |
| `Gender` | Categorica | Genero del estudiante |
| `Sleep_Hours_Per_Night` | Continua | Horas de sueno por noche |

## Estructura del analisis

El notebook sigue una estructura de investigacion cientifica rigurosa:

1. **Seleccion del dataset** -- Justificacion y descripcion de las variables
2. **Planteamiento del problema** -- Formulacion de la pregunta de investigacion
3. **Limpieza y preparacion de datos** -- Tratamiento de valores nulos, seleccion de variables, transformaciones
4. **Analisis exploratorio de datos (EDA)**
   - Estadistica descriptiva (medidas de tendencia central, dispersion)
   - Analisis por segmentos de edad, genero, plataforma
   - Visualizaciones: histogramas, boxplots, heatmaps, diagramas de barras
   - Matriz de correlacion de Spearman
5. **Formulacion de hipotesis** -- 3 hipotesis con H0 y H1 formales
6. **Seleccion de pruebas estadisticas** -- Validacion de supuestos (normalidad, homocedasticidad, independencia)
7. **Aplicacion de pruebas estadisticas** -- Ejecucion e interpretacion de resultados
8. **Interpretacion de resultados** -- Analisis estadistico y contextual
9. **Discusion** -- Limitaciones y consideraciones metodologicas
10. **Conclusiones** -- Hallazgos finales
11. **Referencias** -- Soporte bibliografico

## Hipotesis y pruebas estadisticas

### Hipotesis 1: Genero y Puntaje de Adiccion
- **Prueba:** U de Mann-Whitney (no parametrica)
- **Supuestos evaluados:** Normalidad (Shapiro-Wilk), Homocedasticidad (Levene)
- **Resultado:** No se rechaza H0 (p = 0.1125). No se encontro diferencia significativa entre generos

### Hipotesis 2: Plataforma mas Usada y Rendimiento Academico
- **Prueba:** Chi-cuadrado con simulacion de Monte Carlo (10,000 iteraciones)
- **Supuestos evaluados:** Independencia de observaciones, exclusividad mutua, regla de Cochran
- **Resultado:** Se rechaza H0. Existe asociacion significativa entre plataforma y percepcion de impacto academico

### Hipotesis 3: Uso Diario y Salud Mental
- **Prueba:** Correlacion de Spearman
- **Supuestos evaluados:** Normalidad (Shapiro-Wilk), Linealidad
- **Resultado:** Se rechaza H0 (rho = -0.8019, p = 2.20 x 10^-159). Correlacion negativa muy fuerte entre horas de uso diario y salud mental

## Hallazgos clave del EDA

- Correlacion muy fuerte entre adiccion y conflictos interpersonales (rho = 0.95)
- Correlacion negativa muy fuerte entre adiccion y salud mental (rho = -0.95)
- Mayor tiempo de uso se asocia con mayor puntaje de adiccion (rho = 0.84)
- El sueno disminuye significativamente conforme aumenta la adiccion (rho = -0.79)

## Tecnologias utilizadas

- **Python 3**
- **Pandas** -- Manipulacion y analisis de datos
- **NumPy** -- Operaciones numericas
- **Matplotlib & Seaborn** -- Visualizacion de datos
- **SciPy** -- Pruebas estadisticas (Mann-Whitney, Chi-cuadrado, Spearman, Shapiro-Wilk, Levene)
- **KaggleHub** -- Carga del dataset desde Kaggle

## Autores

- Jhorman David Gonzalez Pilonieta
- Lina Alexandra Quiros Obando
- Pedro Esteban Martinez Santamaria
- Ernesto Alejandro Rincon Mora

**Curso:** Estadistica para la Ciencia de Datos -- Universidad Autonoma de Bucaramanga (UNAB)

## Como ejecutar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/PedroMartk9i/social-media-addiction-eda.git
   ```
2. Instalar las dependencias:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy kagglehub
   ```
3. Abrir el notebook en Jupyter o Google Colab
4. Ejecutar las celdas secuencialmente

## Licencia

Este proyecto es de uso academico y educativo.
