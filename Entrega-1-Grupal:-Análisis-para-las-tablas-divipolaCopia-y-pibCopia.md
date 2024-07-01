## 1. Perfilamiento de datos:

### Tabla divipolaCopia
1. Hay 9508 registros y 12 variables
2. La tabla contiene registros con los datos que identifican las distintas divisiones poblacionales incluyendo los datos de los centros poblados como son: su código de identificación, nombre, tipo y datos de ubicación de latitud y longitud. Además especifica el departamento donde se ubica, detallando su código y nombre, los nombres del municipio, distrito y área metropolitana donde se encuentra y la indicación si se trata de un municipio en si o de una área no municipalizada.
3. De las 12 variables encontradas, 7 se pueden considerar categóricas (Nombre Departamento, Nombre Municipio, Nombre Centro Poblado, Tipo Centro Poblado, Nombre Distrito, Municipio/Áreas No Municipalizadas (ANM), Nombre Área Metropolitana) y 5 numéricas (Código Departamento, Código Municipio, Código Centro Poblado, Longitud, Latitud)

### Tabla pibCopia
1. Hay 27 registros y 10 variables
2. La tabla contiene registros con valores de pbi sin especificar la moneda o la unidad para los años 2006, 2007, 2008, 2010, 2011, 2012, 2013 y 2014 incluyendo el código y nombre de departamento.
3. De las 10 variables encontradas, 9 son de tipo numéricas (CodigoDepartamento(DIVIPOLA), 2006, 2007, 2008, 2010, 2011, 2012, 2013, 2014) y una de tipo categórica (DEPARTAMENTOS)

## 2. Resultado del análisis de calidad de datos:

### Tabla divipolaCopia
1. Completitud : El 0% de los datos está vacío.
2. Unicidad: No hay registros duplicados
3. Consistencia: 
  - No hay consistencia en el uso de mayúsculas o minúsculas en la descripción de los nombres. 
  - El código de departamento siempre es el mismo (41) pero su nombre cambia lo cuál no es consistente.
  - La variable Nombre Municipio tiene 1 solo valor en todas las muestras, en cambio la variable Código Municipio tiene 1121 valores distintos lo cuál no es consistente.
  - No hay consistencia entre las variables código y nombre del centro poblado, ya que el primero 7879 hay valores distintos y en el segundo solo 5512.
  - El 96% de los valores de la variable Nombre Distrito están vacíos.
  - Casi el 95% de los valores de la variable Nombre Área Metropolitana están vacíos
  - Hay 3 valores posibles para la variable Municipio/Áreas No Municipalizadas (ANM) lo cuál no es consistente con su nombre que indica solo dos valores posibles.
  - No hay consistencia en la forma de nombrar las variables
 
3. Validez:
  - El 1,5% de los valores de longitud es cero, lo cuál no es inválido considerando las proyecciones más comunes.
  - El valor de la variable Nombre Municipio es siempre el mismo lo cuál erróneo considerando el resto de los datos de población.
 
### Tabla pibCopia
1. Completitud : El 0% de los datos está vacío.
2. Unicidad: hay 10 registros duplicados.
3. Consistencia: 
  - No hay consistencia en el uso de mayúsculas o minúsculas y codificación en la descripción de los nombres de departamentos. 
  - Faltan los datos de pbi del año 2009, lo cuál no es consistente con la progresión de datos ofrecidos.
  - La cantidad de códigos y nombres de departamentos, es consistente.
  - Los valores de pbi parecen consistentes, ya que los valores máximos, mínimos y media indican una progresión año tras año lo cuál es consistente con el reflejo de un crecimiento de la región. Tampoco se encuentran valores negativos ni diferencias entre la cantidad de datos únicos. 
3. Validez:
  - La variable CodigoDepartamento(DIVIPOLA) contiene 1 valores cero lo cuál puede ser un error.
  - Los valores de la variable DEPARTAMENTOS en muchos casos son inválidos o están mal escritos.

## 3. Conclusión del entendimiento de datos:
### Tabla divipolaCopia
#### Cumplimiento de las reglas de negocio:
1. Hay información del PIB para los 32 departamentos desde 2005 hasta 2018: no aplica
2. Se tiene la información de proyecciones de vida por género y edad para los 32 departamentos desde 2005 hasta 2015: no aplica
3. El total de hombres de valle del cauca para 2014 es 2110069: No aplica
4. Hay información de 605.448 vuelos entre 2004 y 2018 y de 865 aeropuertos construidos desde 2013 hasta 2020: No aplica
5. Hay información de 7879 centros poblados: es cierto porque hay 7879 valores distintos en la variable Código Centro Poblado. Sin embargo la información del resto de las variables no es consistente

#### Justificación
Puede ser posible siempre y cuando se corrijan los errores e inconsistencias reportadas las cuales son muchas como se detalla en el análisis. 
#### Síntesis de la representación de una fila promedio
Una fila promedio contiene la información que representa una división poblacional, incluyendo código, nombre y su ubicación, como así también de la jerarquía política donde se encuentra incluyendo la información de poblado, municipio, distrito, departamento y área metropolitana 
#### Lista de preguntas:
1. Para interpretar los valores de latitud y longitud, ¿Utilizan la proyección Geográfica u otra proyección?
2. ¿Porque razón hay inconsistencias y errores en los valores de división poblacional? ¿La carga la realizaron en forma manual o tienen problemas de integración de servicios o aplicaciones?
3. ¿Es correcto que la variable Municipio/Áreas No Municipalizadas (ANM) tenga 3 valores posibles en lugar de 2?

### Tabla pibCopia
#### Cumplimiento de las reglas de negocio:
1. Hay información del PIB para los 32 departamentos desde 2005 hasta 2018: no es cierto, ya que falta información del PBI para los años 2009 y del 2015 en adelante. Además, la cantidad de valores distintos para la tabla CodigoDepartamento(DIVIPOLA) es de solo 17.
2. Se tiene la información de proyecciones de vida por género y edad para los 32 departamentos desde 2005 hasta 2015: no aplica
3. El total de hombres de valle del cauca para 2014 es 2110069: No aplica
4. Hay información de 605.448 vuelos entre 2004 y 2018 y de 865 aeropuertos construidos desde 2013 hasta 2020: No aplica
5. Hay información de 7879 centros poblados: No aplica
#### Justificación
Con los datos ofrecidos, no es posible ya que falta información de períodos y de departamentos necesarios para los análisis. Si se suministra la información restante, entendemos que puede ser posible.
#### Síntesis de la representación de una fila promedio
Una fila promedio contiene una secuencia histórica de datos de PBI que van desde el 2006 al 2008 y del 2010 al 2014 para un determinado departamento.
#### Lista de preguntas:
1. ¿Cuál es la unidad y moneda utilizadas para representar los datos de PBI?
2. ¿Porqué razón faltan datos del 2009 y desde el 2015 en adelante?
3. ¿Porqué están mal cargados los datos de la variable DEPARTAMENTOS? ¿La carga la realizaron en forma manual o tienen problemas de integración de servicios o aplicaciones?