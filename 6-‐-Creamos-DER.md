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
  * Unidad de medida
  * Categoría
* Unidad de Medida
  * Nombre
  * Abreviatura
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
  * Tipo de Uso
* Tipo de Uso
  * Nombre

Respecto a los usuarios, entiéndase que se contempla también lo necesario para poder aplicar niveles de usuarios (Usuario, Rol, Permiso)

## DER
![image](https://github.com/user-attachments/assets/99e450ff-7e74-4a90-8774-001599e6e3de)

Este DER fue creado mediante PowerArchitect, el archivo será incluido en el repositorio tambien.


