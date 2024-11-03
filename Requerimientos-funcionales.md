## Funcionalidad o lógica de negocio de la aplicación 

### 1. Catálogo de productos
> Listar los productos consumidos de la API
> 
> ![image](https://github.com/user-attachments/assets/81cb5453-2a1b-41b3-8235-aed3cbba48e6)

### 2. Abrir modal por producto
> Cada producto mostrado debe tener un evento o acción que despliegue un modal con los detalles del producto: Título, precio, descripción.
> 
> ![image](https://github.com/user-attachments/assets/e18953fd-4546-4615-aca0-b85b853ecce9)

### 3. Funcionalidades del modal
> El modal debe poder cerrarse desde la opción ‘X’ o desde el botón “agregar al carrito” y regresar al listado de los productos.

### 4. Persistencia del Carrito en localStorage y toast de notificación
> Cuando se agrega al carrito el producto, éste debe ser almacenado en el localstorage y **debe mostrar mostrar un mensaje al usuario que el producto se agregó al carrito**.

### 5. Acceso al carrito en barra de navegación y drawer (sidebar) para listar
> Dentro de la barra de navegación debe aparecer el icono de carrito. El ícono debe tener un evento lo cual abrirá un sidebar o modal con el listado de los productos seleccionados previamente.
> 
> ![image6](https://github.com/user-attachments/assets/b7129cf7-e95c-4c07-88a5-c58e9b5fe70d)
> ![image2](https://github.com/user-attachments/assets/fd5cc9d6-626a-4f0a-bb52-6015cd6c6194)

### 6. Funcionalidades de las cards del drawer
> Dentro del sidebar, cada producto debe tener: imagen, título, btn (-), cantidad ,btn (+), btn eliminar, y el precio final del producto.

> a. **btn (-)**: debe poder descontar la cantidad del producto. Debe ponerse en deshabilitado cuando es igual 1.
> 
> b. **btn(+)**: debe poder aumentar la cantidad del producto. Debe habilitar el btn (-) cuando sea mayor a 1
> 
> c. **btn eliminar**: elimina el producto de la lista.
> 
> d. **precio final del producto**: debe variar de acuerdo a la cantidad del producto elegido por el precio. 
> 
> **Cada acción debe actualizar el localstorage.**


### 7. Funcionalidades del drawer: comprar
> El side debe tener un btn finalizar compra, lo cual limpie el carrito de compras, limpie datos del localstorage  y muestre un mensaje al usuario.  
> 
> ![image8](https://github.com/user-attachments/assets/4128f426-aeb9-441c-8e8d-033e43015010)

### 8. Funcionalidades del drawer: limpiar
> El sidebar debe tener otro btn eliminar el cual elimine todos los productos del carrito, y borre los datos del localstorage. 

### 9. Barra de búsqueda
> Extra: Ver Clase 1 donde se agrega el requerimiento.
>
> Debe haber un input de búsqueda que filtre los productos en tiempo real
