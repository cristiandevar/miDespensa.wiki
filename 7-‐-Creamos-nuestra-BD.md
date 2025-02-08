## Migrations, Models y Controllers
Nos guiamos por el DER y creamos los los Migrations, Models y Controllers para representar las entidades y poder dejar todo listo para administrar nuestros datos. Para esto vamos a seguir unos simples pasos

* Crear Migration mediante el siguiente comando:  
`php artisan make:migration create_nombreenplural_table`  
  
* Una vez definidas las columnas ejecutar:  
`php artisan migrate`
* Una vez se haya ejecutado exitosamente el comando migrate ejecutar  
`php artisan make:model Nombreensingular`
* Posteriormente ejecutar :  
`php artisan make:controller --model=NombreSingular`
* Una vez creado el controller llamado NombreensingularController podemos dar por teminado el proceso.

## Nomenclatura
Al investigar sobre la manera convencional de escribir el nombre de las tablas, columnas, modelos y controladores nos dimos con lo siguiente:
* Tabla, Columnas y Variables : Utilizamos snake_case
* Modelos y Controladores: Utilizamos PascalCase
* Nombre de Tablas en plural
* Nombre de Columnas sin prefijo
* Nombre de Columnas, Modelos y Controladores en Singular
* Nombre de Controller contiene sufijo "Controller"

### Ejemplo
Supongamos que debemos crear una tabla llamada "Unidades de Medida" y que tiene una columna para almacenar un "Nombre Compuesto", a partir de dicha tabla crearemos un Modelo y un Controlador

|---|Correcto|Incorrecto|
|---|---|---|
|Tabla|medida_unidades|medidaunidades; medida_unidad; MedidaUnidades|
|Columna|nombre_compuesto|medida_unidad_nombre_compuesto; nombrecompuesto, nombre_compuesto**s**|
|Modelo|MedidaUnidad|Medidaunidad; medidaUnidad; MedidaUnidades|
|Controlador|MedidaUnidadController|medidaUnidadController; MedidaUnidadesController; MedidaUnidad|

