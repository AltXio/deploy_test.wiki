# Funcionamiento
Al ejecutar el archivo, se lleva a cabo el siguiente flujo de simulación en la parte inferior del script:

1. **Instanciación de productos:** Se crean dos objetos de tipo `Producto`: una `"Laptop"` (1200€ × 1 unidad) y un `"Mouse"` (20€ × 2 unidades).
2. **Creación del usuario:** Se instancia un objeto `Usuario` llamado `"Juan"`, al cual se le asigna automáticamente un `Carrito` vacío.
3. **Añadido al carrito:** Mediante `usuario.agregarProductoAlCarrito()`, se incorporan ambos productos al carrito del usuario.
4. **Cierre de la compra:** Al invocar `usuario.finalizarCompra()`, el sistema calcula el total (`1200 + 40 = 1240€`), muestra el mensaje de confirmación por consola (`Usuario Juan ha realizado una compra por un total de 1240€`) y vacía el carrito del usuario.