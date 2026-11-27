# Usuario 👤
Representa al cliente que opera en el sistema y posee su propio carrito de compras.
* **Atributos:**
  * `nombre` *(string)*: Nombre del cliente.
  * `correo` *(string)*: Dirección de correo electrónico del cliente.
  * `carrito` *(Carrito)*: Instancia propia de la clase `Carrito` creada automáticamente al instanciar el usuario.
* **Métodos:**
  * `agregarProductoAlCarrito(producto)`: Actúa como intermediario delegando la inserción del producto al método `agregarProducto()` de su instancia de `Carrito`.
  * `finalizarCompra()`: Obtiene el total acumulado del carrito, imprime en consola el resumen de la transacción con el nombre del usuario y el importe final, y vacía el carrito dejando el sistema listo para una nueva compra.