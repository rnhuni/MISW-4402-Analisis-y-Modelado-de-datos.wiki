## 1. Diagrama y descripción del modelo dimensional 

### Aclaraciones
El modelo multidimensional propuesto, tiene una granularidad a nivel de siniestrado en la tabla de hechos. Como puede haber actores y/o vehículos involucrados y cada uno tiene dimensiones distintos, el modelo desarrolla dos tablas de hechos distintas pero con las dimensiones comunes compartidas. Cabe destacar que con la dimensión siniestro se puede obtener todos los involucrados para un siniestro específico sin perder la posibilidad de hacer las consultas propuestas en el ejemplo. Esta misma dimensión permite también hacer agrupaciones para las consultas que requieran consultas a nivel de siniestros en lugar de siniestrados aunque para estos casos quizás sea conveniente otra tabla de hechos a nivel de siniestro con los datos sumarizados de los involucrados.

### Diagrama
![Diagrama ER de base de datos (pata de gallo)](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/80f92102-59d2-42b0-8ea3-4ace1e3e3a27)

## 2. Sentencias SQL para la creación de las tablas
```sql
CREATE TABLE
```

## 3. Sentencias SQL para la inserción de datos en las tablas
```sql
INSERT
```

## 4. Sentencias SQL para resolver las consultas solicitadas 
```sql
SELECT
```

## 5. Evidencia de la ejecución de sentencias SQL -creación de las tablas, inserción. y consulta en  mySql
