# Carrito 🛒
Gestiona la colección de productos que un usuario va acumulando antes de pagar.
* **Atributos:**
  * `productos` *(Producto[])*: Array que se inicializa vacío y almacena instancias de la clase `Producto`.
* **Métodos:**
  * `agregarProducto(producto)`: Añade una nueva instancia de `Producto` al array `productos`.
  * `calcularTotalCarrito()`: Recorre la lista de productos usando `.reduce()`, sumando el resultado de `calcularTotal()` de cada uno para obtener el importe global.
  * `vaciarCarrito()`: Reinicia el array `productos` dejándolo vacío (`[]`).