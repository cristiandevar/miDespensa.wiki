Para poder desarrollar la aplicación de manera organizada, vamos a definir la estructura de nuestra BD mediante un DER, donde intervengan modelos relevantes.

## Entidades
Dada la necesidad planteada podemos rescatar las siguientes entidades:
* Productos
* Categoría
* Compras
* Detalles de Compra
* Usos
* Detalles de Uso
* Usuarios
* Roles

## Atributos relevantes
De las entidades enlistadas nombraremos sus atributos relevantes
* Productos
  * Nombre
  * Precio actual
  * Cantidad
  * Unidad de peso
  * Categoría
* Categoría
  * Nombre
* Compras
  * Fecha
* Detalles de Compra
  * Compra
  * Producto
  * Cantidad
  * Precio unitario
* Usos
  * Fecha
* Detalles de Uso
  * Uso
  * Producto
  * Cantidad

Respecto a los usuarios, entiéndase que se contempla también lo necesario para poder aplicar niveles de usuarios (Usuario, Rol, Permiso)

