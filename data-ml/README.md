# Física computacional · Quincena 01

**50 h · 10 sesiones · 30 bloques** · [Registro compartido](PROGRESO.md) · [Prompts para los tres chats](PROMPTS.md) · [Abrir en Codespaces](https://codespaces.new/saldano21joaquin-hub/Theoretical_Mechanics)

Cinco días de estudio por semana como mínimo. Distribuye los bloques libremente, incluso dos del mismo curso seguidos. Cada fila equivale a 5 h y cada columna avanza a su ritmo. Si adelantas, usa el tiempo restante para ensayar la clase y revisar errores. Una sesión extensa puede quedar parcial.

## Laboratorio solar

¿Podemos anticipar la irradiancia horizontal global una hora mejor que con persistencia? Usaremos [NASA POWER Hourly](https://power.larc.nasa.gov/docs/services/api/temporal/hourly/) en UTC. Son estimaciones en grilla. Empieza con Calama (−22.46, −68.93) y Concepción (−36.83, −73.05) en 2023–2024. Amplía luego a cinco sitios y diez años. Registra unidades, coordenadas, fill values y consulta original. Clave única (site_id, timestamp_utc).

Para S01–S04 basta una muestra pequeña descargada en Python. Si aún no está lista, ensaya con datos simulados etiquetados. Para M01–M04 usa datos sintéticos con solución conocida. Antes de M05 completa D05. Predice GHI(t+1) con información hasta t. Usa 2023 para desarrollo con cortes temporales, deja 2024 intacto hasta M10 y excluye de training cualquier etiqueta que cruce el corte. Compara MAE global y en horas diurnas definidas por posición solar. En S03–S05 modela solo valores positivos a una hora fija por sitio y temporada. Reporta por separado la frecuencia de ceros. En M06–M09 usa ejemplos sintéticos y en M10 vuelve a regresión con salida lineal.

## Semana 1 · Ajustes, regresión y SQL

| Statistics · 2 h | ML · 2 h | Data · 1 h |
|---|---|---|
| **S01** Deriva la ECDF y su varianza puntual bajo IID. Contrasta dos localidades a la misma hora. | **M01** Minimiza SSE en una recta a mano. Comprueba pendiente e intercepto con NumPy. | **D01** Explora samples.nyctaxi.trips con DESCRIBE, SELECT, WHERE y CAST. Guarda la consulta. |
| **S02** Descompón MSE en Bias² + Variance. Simula el efecto de dividir por n o n−1. | **M02** Deriva las Normal Equations. Compara QR y SVD con columnas casi colineales. | **D02** GROUP BY y HAVING. Resume viajes por distancia redondeada y verifica conteos. |
| **S03** Ajuste paramétrico. Deriva el MLE lognormal para irradiancia positiva y examina un Q–Q plot. | **M03** Deriva el gradiente de MSE. Compruébalo por diferencias finitas y prueba tres learning rates. | **D03** Carga datos solares y metadatos de sitios. Usa LEFT JOIN y busca duplicados por sitio y hora. |
| **S04** Ajuste no paramétrico. Construye KDE gaussiano y estudia bandwidth y sesgo en el borde cero. | **M04** Deriva Ridge. Traza error de validación frente a λ con escalado ajustado solo en training. | **D04** Usa CTE y CASE para separar nulos, ceros y datos válidos. Reconcilia los totales. |
| **S05** Compara KDE y lognormal con log score fuera de muestra. Estima error de la media con Bootstrap por días y discute dependencia. | **M05** Compara persistencia, OLS y Ridge con expanding window. Reserva el último tramo para test. | **D05** Usa LAG por sitio y verifica que el salto sea de una hora. Exporta una tabla pequeña para NumPy. |

**Entrega 1** · Mini clase de 10 minutos sobre ajuste paramétrico vs KDE, notebook de regresión validado y cinco consultas SQL. Incluye un ejercicio sin resolver.

## Semana 2 · Redes, inferencia y ejecución distribuida

| Statistics · 2 h | ML · 2 h | Data · 1 h |
|---|---|---|
| **S06** Deriva Jackknife para la media por día. Compara con Bootstrap y cambia el tamaño de bloque. | **M06** Construye un Perceptron con dos variables. Dibuja la frontera y prueba XOR. | **D06** Reproduce los filtros en PySpark. Identifica Scan, Filter y Project con EXPLAIN. |
| **S07** Formula H₀, error tipo I y Power. Simula un test con pares IID y discute qué cambia con autocorrelación. | **M07** Deriva Binary Cross Entropy desde Bernoulli y entrena Logistic Regression con logits estables. | **D07** Compara GROUP BY en SQL y PySpark. Localiza Exchange y explica el Shuffle. |
| **S08** Deriva el posterior Beta–Bernoulli y compara MAP con MLE en un ejemplo IID. | **M08** Implementa el forward pass de una MLP de una capa oculta. Verifica dimensiones y resuelve XOR con pesos elegidos a mano. | **D08** Compara cardinalidad antes y después de un JOIN. Mide Data Skew por sitio y simula una clave dominante. |
| **S09** Construye una Markov Chain de dos estados, deriva su distribución estacionaria y contrasta frecuencias simuladas. | **M09** Deriva Backpropagation por regla de la cadena. Verifica cada gradiente con diferencias finitas en una red pequeña. | **D09** Guarda features en Delta en un schema propio. Inspecciona DESCRIBE HISTORY y reproduce la lectura. |
| **S10** Implementa Metropolis–Hastings para un posterior Beta conocido. Compara media, histograma y autocorrelación. | **M10** Compara SGD y Adam con iguales pesos iniciales y presupuesto. Evalúa el modelo elegido una vez sobre test y contrasta con persistencia. | **D10** Reejecuta el pipeline. Comprueba claves, cobertura temporal y ausencia de datos futuros. Documenta cómo reproducirlo. |

**Entrega 2** · Notebook docente del Perceptron a Backpropagation con gradient check, pipeline reproducible y tabla de MAE frente a persistencia. Explica cuándo falla el modelo.

## Flujo entre equipos

1. Desde el navegador abre Codespaces sobre main y vuelve al mismo entorno desde [tus Codespaces](https://github.com/codespaces). Revisa la cuota antes de crear otro. Usa Jupyter en el editor o Colab para notebooks y Databricks Free Edition para SQL y Spark.
2. Antes de editar sincroniza la rama. Guarda en data-ml/notebooks/S01.ipynb o data-ml/sql/D01.sql según corresponda. En Colab guarda una copia en GitHub y desde Databricks exporta el código. Los datos crudos y credenciales quedan fuera del repo.
3. En 120 min dedica 40 a álgebra, 50 a código propio, 20 a validación y 10 al cierre. En 60 min usa 10, 30, 10 y 10. Deja una figura mínima, una interpretación y una pregunta docente cuando corresponda.
4. Actualiza PROGRESO.md y haz commit y push antes de cambiar de equipo. Un chat nuevo debe leer el registro y los archivos citados. El entorno de ejecución y las variables en memoria no se transfieren con Git.

**Lecturas** · Casella & Berger, Statistical Inference, caps. 7–9. Wasserman, All of Statistics, caps. 8, 9, 20 y 24. ISLP, caps. 3, 5, 6 y 10. Learning SQL y Learning Spark, 2.ª ed., como consulta práctica.
