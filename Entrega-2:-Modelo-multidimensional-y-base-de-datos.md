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
INSERT INTO Fecha (Fecha, Dia, Mes, Anio, Numero_semana_ISO, ID_Fecha)
VALUES 
('2024-01-01', 1, 'Jan', 2024, 1, 1),
('2024-01-02', 2, 'Jan', 2024, 1, 2),
('2024-01-03', 3, 'Jan', 2024, 1, 3),
('2024-01-04', 4, 'Jan', 2024, 1, 4),
('2024-01-05', 5, 'Jan', 2024, 1, 5);

INSERT INTO Producto (ID_Producto_DWH, ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario)
VALUES 
(1, 1, 'Producto 1', 'Marca A', 'Paquete 1', 'Rojo', FALSE, 5, 10, 20.0, 'Paquete 1', 15.0),
(2, 2, 'Producto 2', 'Marca B', 'Paquete 2', 'Azul', FALSE, 10, 15, 30.0, 'Paquete 2', 25.0),
(3, 3, 'Producto 3', 'Marca C', 'Paquete 3', 'Verde', TRUE, 7, 20, 40.0, 'Paquete 3', 35.0),
(4, 4, 'Producto 4', 'Marca D', 'Paquete 4', 'Amarillo', FALSE, 3, 25, 50.0, 'Paquete 4', 45.0),
(5, 5, 'Producto 5', 'Marca E', 'Paquete 5', 'Negro', TRUE, 14, 30, 60.0, 'Paquete 5', 55.0);

INSERT INTO Cliente (ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra, NombreCategoria)
VALUES 
(1, 1, 'Cliente 1', 'ClienteFactura 1', 1, 5000.0, '2023-01-01', 30, 'Grupo 1', 'Categoria 1'),
(2, 2, 'Cliente 2', 'ClienteFactura 2', 2, 6000.0, '2023-01-02', 60, 'Grupo 2', 'Categoria 2'),
(3, 3, 'Cliente 3', 'ClienteFactura 3', 3, 7000.0, '2023-01-03', 90, 'Grupo 3', 'Categoria 3'),
(4, 4, 'Cliente 4', 'ClienteFactura 4', 4, 8000.0, '2023-01-04', 120, 'Grupo 4', 'Categoria 4'),
(5, 5, 'Cliente 5', 'ClienteFactura 5', 5, 9000.0, '2023-01-05', 150, 'Grupo 5', 'Categoria 5');

INSERT INTO Proveedor (ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_principal, Dias_pago, Codigo_postal)
VALUES 
(1, 1, 'Proveedor 1', 'Categoria A', 'Contacto 1', 30, '12345'),
(2, 2, 'Proveedor 2', 'Categoria B', 'Contacto 2', 60, '23456'),
(3, 3, 'Proveedor 3', 'Categoria C', 'Contacto 3', 90, '34567'),
(4, 4, 'Proveedor 4', 'Categoria D', 'Contacto 4', 120, '45678'),
(5, 5, 'Proveedor 5', 'Categoria E', 'Contacto 5', 150, '56789');

INSERT INTO TipoTransaccion (ID_Tipo_transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
(1, 1, 'Venta'),
(2, 2, 'Compra'),
(3, 3, 'Devolución'),
(4, 4, 'Transferencia'),
(5, 5, 'Ajuste');

INSERT INTO Hecho_Movimiento (ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_transaccion_DWH, Cantidad)
VALUES 
(1, 1, 1, 1, 1, 100),
(2, 2, 2, 2, 2, 200),
(3, 3, 3, 3, 3, 300),
(4, 4, 4, 4, 4, 400),
(5, 5, 5, 5, 5, 500);
```

## 4. Sentencias SQL para resolver las consultas solicitadas 
```sql
-- CONSULTA POR CLIENTE
SELECT f.Fecha, c.Nombre AS Cliente, p.Nombre AS Producto, tt.Tipo AS TipoTransaccion, SUM(hm.Cantidad) AS CantidadTotal
FROM Hecho_Movimiento hm
JOIN Fecha f ON hm.ID_Fecha = f.ID_Fecha
JOIN Producto p ON hm.ID_Producto_DWH = p.ID_Producto_DWH
JOIN Cliente c ON hm.ID_Cliente_DWH = c.ID_Cliente_DWH
JOIN TipoTransaccion tt ON hm.ID_Tipo_transaccion_DWH = tt.ID_Tipo_transaccion_DWH
WHERE f.Fecha BETWEEN '2024-01-01' AND '2024-01-05'
GROUP BY f.Fecha, c.Nombre, p.Nombre, tt.Tipo
ORDER BY f.Fecha, c.Nombre, p.Nombre;

-- CONSULTA POR PROVEEDOR
SELECT f.Fecha, pr.Nombre AS Proveedor, p.Nombre AS Producto, tt.Tipo AS TipoTransaccion, SUM(hm.Cantidad) AS CantidadTotal
FROM Hecho_Movimiento hm
JOIN Fecha f ON hm.ID_Fecha = f.ID_Fecha
JOIN Producto p ON hm.ID_Producto_DWH = p.ID_Producto_DWH
JOIN Proveedor pr ON hm.ID_Proveedor_DWH = pr.ID_Proveedor_DWH
JOIN TipoTransaccion tt ON hm.ID_Tipo_transaccion_DWH = tt.ID_Tipo_transaccion_DWH
WHERE f.Fecha BETWEEN '2024-01-01' AND '2024-01-05'
GROUP BY f.Fecha, pr.Nombre, p.Nombre, tt.Tipo
ORDER BY f.Fecha, pr.Nombre, p.Nombre;

-- CONSULTA POR TIPO DE TRANSACCION
SELECT f.Fecha, tt.Tipo AS TipoTransaccion, p.Nombre AS Producto, SUM(hm.Cantidad) AS CantidadTotal
FROM Hecho_Movimiento hm
JOIN Fecha f ON hm.ID_Fecha = f.ID_Fecha
JOIN Producto p ON hm.ID_Producto_DWH = p.ID_Producto_DWH
JOIN TipoTransaccion tt ON hm.ID_Tipo_transaccion_DWH = tt.ID_Tipo_transaccion_DWH
WHERE f.Fecha BETWEEN '2024-01-01' AND '2024-01-05'
GROUP BY f.Fecha, tt.Tipo, p.Nombre
ORDER BY f.Fecha, tt.Tipo, p.Nombre;
```

## 5. Evidencia de la ejecución de sentencias SQL -creación de las tablas, inserción. y consulta en  mySql
#### Captura de creación de tablas
![Screenshot 2024-06-25 at 6 48 43 PM](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/0574ca00-7294-4a15-b53c-9da2a5ade61b)

#### Captura de inserción de datos
![Screenshot 2024-06-25 at 7 16 28 PM](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/45b79ca4-7ace-4a5d-b139-915c4f30dbc3)

#### Capturas de ejecución de consultas
![Screenshot 2024-06-25 at 7 15 14 PM](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/5fc1da64-2091-4c2b-8fed-6e78a8ca181a)
![Screenshot 2024-06-25 at 7 14 58 PM](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/2ebda6f2-3da4-4352-861a-9be88b0850db)
![Screenshot 2024-06-25 at 7 14 34 PM](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/assets/124000087/f0d5b879-43fc-42a2-a41f-f3a5418a481a)
