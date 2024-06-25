## 1. Diagrama y descripción del modelo dimensional 

### Aclaraciones
El modelo multidimensional propuesto, tiene una granularidad a nivel de siniestrado en la tabla de hechos. Como puede haber actores y/o vehículos involucrados y cada uno tiene dimensiones distintos, el modelo desarrolla dos tablas de hechos distintas pero con las dimensiones comunes compartidas. Cabe destacar que con la dimensión siniestro se puede obtener todos los involucrados para un siniestro específico sin perder la posibilidad de hacer las consultas propuestas en el ejemplo. Esta misma dimensión permite también hacer agrupaciones para las consultas que requieran consultas a nivel de siniestros en lugar de siniestrados aunque para estos casos quizás sea conveniente otra tabla de hechos a nivel de siniestro con los datos sumarizados de los involucrados.

### Diagrama
![Diagrama ER de base de datos (pata de gallo)](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/80f92102-59d2-42b0-8ea3-4ace1e3e3a27)

## 2. Sentencias SQL para la creación de las tablas
Aparte de crear las tablas de Cliente y Hecho_Movimiento, tuve que agregar las tablas Proveedor y TipoTransaccion a demás de modificar las claves primarias de las tablas Fecha y Producto para que el esquema de la base de datos se parezca al gráfico
```sql
USE Estudiante_58_202413;

ALTER TABLE Fecha
DROP PRIMARY KEY,
ADD COLUMN ID_Fecha SMALLINT PRIMARY KEY;

ALTER TABLE Producto
DROP PRIMARY KEY,
ADD COLUMN ID_Producto_DWH SMALLINT PRIMARY KEY;

CREATE TABLE Cliente (
    ID_Cliente_DWH SMALLINT,
    ID_Cliente_T SMALLINT,
    Nombre VARCHAR(100),
    ClienteFactura VARCHAR(100),
    ID_CiudadEntrega_DWH SMALLINT,
    LimiteCredito FLOAT,
    FechaAperturaCuenta DATETIME,
    DiasPago INT,
    NombreGrupoCompra VARCHAR(100),
    NombreCategoria VARCHAR(100),
    PRIMARY KEY(ID_Cliente_DWH)
);

CREATE TABLE Proveedor (
    ID_Proveedor_DWH SMALLINT,
    ID_Proveedor_T SMALLINT,
    Nombre VARCHAR(100),
    Categoria VARCHAR(100),
    Contacto_principal VARCHAR(100),
    Dias_pago INT,
    Codigo_postal VARCHAR(10),
    PRIMARY KEY(ID_Proveedor_DWH)
);

CREATE TABLE TipoTransaccion (
    ID_Tipo_transaccion_DWH SMALLINT,
    ID_Tipo_transaccion_T SMALLINT,
    Tipo VARCHAR(100),
    PRIMARY KEY(ID_Tipo_transaccion_DWH)
);

CREATE TABLE Hecho_Movimiento (
    ID_Fecha SMALLINT,
    ID_Producto_DWH SMALLINT,
    ID_Proveedor_DWH SMALLINT,
    ID_Cliente_DWH SMALLINT,
    ID_Tipo_transaccion_DWH SMALLINT,
    Cantidad INT,
    FOREIGN KEY (ID_Fecha) REFERENCES Fecha(ID_Fecha),
    FOREIGN KEY (ID_Producto_DWH) REFERENCES Producto(ID_Producto_DWH),
    FOREIGN KEY (ID_Proveedor_DWH) REFERENCES Proveedor(ID_Proveedor_DWH),
    FOREIGN KEY (ID_Cliente_DWH) REFERENCES Cliente(ID_Cliente_DWH),
    FOREIGN KEY (ID_Tipo_transaccion_DWH) REFERENCES TipoTransaccion(ID_Tipo_transaccion_DWH)
);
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
