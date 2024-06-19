## Código de la entrega:
- [Notebook](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/blob/main/Entrega_1_entendimiento.ipynb)
- [Reporte de perfilamiento](https://github.com/rnhuni/MISW-4402-Analisis-y-Modelado-de-datos/blob/main/reporte_prefilamiento.html)

## 1. Perfilamiento de datos:
1. Hay 204.292 registros de movimientos y 9 variables para analizar.

2. En la tabla de movimientos tenemos información relacionada con el producto, la cantidad modificada, la fecha y otras entidades relevantes como clientes, proveedores y ordenes de compra y cada fila de representa un movimiento específico de un producto fruto de la ejecución de una determinada transacción.

3. Hay 3 variables de tipo entero, 3 de tipo flotante y 3 de tipo caracter, de las cuales las podemos agrupar: en 7 variable numéricas (TransaccionProductoID, ProductoID, ClienteID, InvoiceID, ProveedorID, OrdenDeCompraID y Cantidad) 1 categorica (TipoTransaccionID) y una de tipo Fecha (FechaTransaccion)  

## 2. Resultado del análisis de calidad de datos:
1. El 0% de los datos está vacío.

2. El 15% de los registros están duplicados

3. La mayoría de las cantidades son negativas lo que coincide con que la mayoría de las transacciones son de tipo 10, lo cuál tiene sentido.La mayoría de las cantidades son negativas lo que coincide con que la mayoría de las transacciones son de tipo 10, lo cuál tiene sentido. Por otro lado, el  96.5% de los registros tienen los campos ProveedorID y OrdenDeCompraID vacíos.

4. Se encuentra la utilización de distintos tipos de datos para la representación de identificadores de entidades lo cuál puede indicar un error. Un porcentaje de las variables ClienteID e InvoiceID tienen cero como valor lo cuál al ser referencias de otras entidades, no debería ser posible. Más del 30% de las fechas no cumplen con el estándar especificado

## 3. Conclusión del entendimiento de datos

### Cumplimiento de las reglas de negocio:

1. La regla 1 no es cierta ya que la cantidad máxima de productos movidos es menor al número informado.

2. La regla 2 no es cierta ya que la cantidad total de registros es de 204292, es decir, es menor al número informado. 

3. La regla 3 no es cierta ya que solo se encontraron 664 clientes distintos.

4. Para la regla 4, más del 30% de los registros no cumplen con el formato de fecha establecido.

5. La regla 5 es correcta ya que la cantidad de proveedores únicos es menor al número informado.

### Justificación
Si es posible pero hace falta aplicar las correcciones de los problemas encontrados en los análisis de calidad, contar con información dle resto de las tablas y responder las dudas para entender mejor las características del negocio.

### Síntesis de la representación de una fila promedio
La fila promedio contiene el registro de un movimiento que indica una actualización de cantidades negativas de un producto por la ejecución de una transacción de tipo 10 por parte de un cliente específico en una fecha específica asociado a una factura específica, sin información sobre el proveedor y orden de compra.

### Lista de preguntas:
1. ¿Porqué hay tantos movimientos relacionados con un mismo tipo de transacción?

2. ¿Porqué se usan distintos tipos de datos para representar identificadores de entidades?

3. ¿Hay alguna razón que determine la poca variedad en el origen de los movimientos?

4. ¿Como es la estructura del resto de las entidades?

5. ¿Se puede contar con una muestra más grande de datos para analizar o esos son todos los disponibles?

6. ¿Porqué se representan las fechas con distintos formatos? ¿Hay distintos sistemas actualizando la misma tabla?
