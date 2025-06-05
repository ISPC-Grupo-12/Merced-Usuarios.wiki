## **Base de Datos: Sistema_Tienda**

* La base de datos Sistema_Tienda gestiona un sistema de ventas y tienda online. Está base de datos esta diseñada para manejar usuarios, productos, pedidos, pagos, proveedores, categorías, carritos de compra, y comentarios de clientes.

# Tablas

## 1.Usuario

- **Id_Usuario**: Identificador único del usuario.
- **Documento**: Documento de identidad del usuario.
- **NombreCompleto**: Nombre y apellido.
- **Correo**: Correo electrónico.
- **Clave**: Contraseña cifrada.
- **Telefono**: Número de contacto.
- **Direccion**: Dirección completa del usuario.
- **Estado**: Activo (1) / Inactivo (0).
- **FechaRegistro**: Fecha de creación de usuario.

## 2.Categoria

- **Id_Categoria**: ID único de la categoría.
- **Descripcion**: Nombre o descripción de la categoría.
- **Estado**: Activo / Inactivo.
- **FechaRegistro**: Fecha de registro.

## 3.Proveedor

- **Id_Proveedor**: Identificador del proveedor.
- **Nombre**: Nombre de la persona de contacto.
- **Correo**: Correo electrónico del proveedor.
- **Telefono**: Número de contacto.
- **Direccion**: Dirección física del proveedor.
- **Empresa**: Nombre de la empresa.
- **Estado**: Activo / Inactivo.
- **FechaRegistro**: Fecha de alta del proveedor.

## 4.Orden

- **Id_Orden**: Identificador de la orden.
- **Usuario_Id**: Usuario que realizó la compra (FK).
- **Fecha**: Fecha de creación de la orden.
- **Total**: Monto total de la compra.
- **Estado**: Estado de la orden (pendiente, pagado, enviado, entregado, cancelado).
- **Metodo_Pago**: Método utilizado para el pago.

## 5.Pago

- **Id_Pago**: ID del pago.
- **Orden_Id**: Orden asociada (FK).
- **Metodo_Pago**: Método utilizado (Ej. tarjeta, transferencia).
- **Estado_Pago**: Estado del pago.
- **Fecha_pago**: Fecha de realización del pago.

## 6.Carrito

- **Id_Carrito**: ID del carrito.
- **Usuario_Id**: Usuario dueño del carrito (FK).
- **FechaRegistro**: Fecha de creación del carrito.

## 7.Producto

- **Id_Producto**: Identificador único del producto.
- **Codigo**: Código del producto.
- **Nombre**: Nombre del producto.
- **Descripcion**: Descripción detallada.
- **Precio**: Precio unitario.
- **Stock**: Cantidad disponible.
- **Categoria_Id**: Categoría a la que pertenece (FK).
- **Proveedor_Id**: Proveedor del producto (FK).
- **Estado**: Activo / Inactivo.
- **FechaRegistro**: Fecha de alta del producto.

## 8.Carrito_Detalle

- **Id_DetalleCarrito**: Identificador del detalle.
- **Carrito_Id**: Carrito al que pertenece (FK).
- **Producto_Id**: Producto agregado (FK).
- **Cantidad**: Cantidad del producto en el carrito.

## 9.Orden_Detalle

- **Id_DetalleOrden**: ID del detalle de la orden.
- **Orden_Id**: Orden a la que pertenece (FK).
- **Producto_Id**: Producto comprado (FK).
- **Cantidad**: Número de unidades compradas.
- **Precio_Unitario**: Precio por unidad en el momento de compra.

## 10.Comentarios

- **Id_Comentario**: Identificador del comentario.
- **Usuario_Id**: Usuario que comenta (FK).
- **Producto_Id**: Producto comentado (FK).
- **Comentario**: Texto del comentario.
- **Calificacion**: Valoración del producto (1 a 5).
- **Fecha**: Fecha en que se hizo el comentario.

## **Relaciones entre Tablas**
### Relaciones entre tablas del sistema de tienda online

1. **Usuario —< Carrito**
   - Relación: Uno a muchos
   - Un `Usuario` puede tener varios `Carrito`.
   - `Carrito(Usuario_Id)` → `Usuario(Id_Usuario)`

2. **Usuario —< Orden**
   - Relación: Uno a muchos
   - Un `Usuario` puede generar muchas `Orden`.
   - `Orden(Usuario_Id)` → `Usuario(Id_Usuario)`

3. **Orden —< Pago**
   - Relación: Uno a muchos
   - Una `Orden` puede tener múltiples registros de `Pago`.
   - `Pago(Orden_Id)` → `Orden(Id_Orden)`

4. **Carrito —< Carrito_Detalle >— Producto**
   - Relación: Muchos a muchos (resuelta con tabla intermedia `Carrito_Detalle`)
   - Un `Carrito` puede contener muchos `Producto`, y un `Producto` puede estar en muchos `Carrito`.
   - `Carrito_Detalle(Carrito_Id)` → `Carrito(Id_Carrito)`
   - `Carrito_Detalle(Producto_Id)` → `Producto(Id_Producto)`

5. **Orden —< Orden_Detalle >— Producto**
   - Relación: Muchos a muchos (resuelta con tabla intermedia `Orden_Detalle`)
   - Una `Orden` puede incluir muchos `Producto`, y un `Producto` puede estar en muchas `Orden`.
   - `Orden_Detalle(Orden_Id)` → `Orden(Id_Orden)`
   - `Orden_Detalle(Producto_Id)` → `Producto(Id_Producto)`

6. **Producto —< Comentario >— Usuario**
   - Relación: Muchos a muchos (resuelta con tabla `Comentario`)
   - Un `Producto` puede tener comentarios de muchos `Usuario`, y un `Usuario` puede comentar muchos `Producto`.
   - `Comentario(Usuario_Id)` → `Usuario(Id_Usuario)`
   - `Comentario(Producto_Id)` → `Producto(Id_Producto)`

7. **Producto — Categoria**
   - Relación: Muchos a uno
   - Muchos `Producto` pertenecen a una `Categoria`.
   - `Producto(Categoria_Id)` → `Categoria(Id_Categoria)`

8. **Producto — Proveedor**
   - Relación: Muchos a uno
   - Muchos `Producto` pueden ser provistos por un `Proveedor`.
   - `Producto(Proveedor_Id)` → `Proveedor(Id_Proveedor)`






  






