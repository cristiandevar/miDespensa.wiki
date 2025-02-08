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