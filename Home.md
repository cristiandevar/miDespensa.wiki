
*** 


***

# Producción local
## Iniciar Apache  
`sudo service apache2 start`

## Verificamos que el servidor se ha levantado
Escribimos en el navegador la url: http://localhost y deberiamos recibir respuesta del servidor. Luego en consola escribimos `cd /var/www/html`, esto para crear un archivo php llamado test.php alli y escribimos luego en el navegador http://localhost/test.php 

## Habilitamos modulos para poder servir correctamente
`sudo a2enmod rewrite`  
`sudo systemctl restart apache2`  

# Desarrollo | Flujo de Trabajo
Desarrollo Activo: Ejecuta ambos php artisan serve y npm run dev.
Frontend Enfocado: Puedes usar solo npm run dev si no necesitas el backend de Laravel.
Producción: Solo necesitas php artisan serve o el servidor que uses en producción. Los activos serán precompilados con npm run build