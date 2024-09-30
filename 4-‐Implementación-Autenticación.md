## Instalamos Laravel Breeze  
`composer require laravel/breeze --dev`  
`php artisan breeze:install react`  
`npm install`  
`npm run dev`  

Todo esto instalara Laravel Breeze e instalara las dependencias para controlar el frontend con React. Se instala Inertia el cual servira como puente para conectar con laravel que manejara el backend.

***

## Redefinimos archivos  
Hasta ahora, nuestra aplicación estaba centralizada (one page) en el archivo app.blade.php el cual renderizaba según la lógica del archivo App.jsx que esta dentro de tailadmin. Pero al instalar Laravel Breeze, Inertia nos proporcionara una manera de simular una aplicación centralizada (one page). Pero ésto crea una estructura diferente por lo que adaptamos algunos archivos y dejamos de lado la carpeta tailadmin, para que se pueda usar solo como una fuente de componentes desde donde podemos extraer componentes ya definidos de ser necesario.  
Adjuntaremos los archivos que se modificaron.

[archivos_modificados.zip](https://github.com/user-attachments/files/17183181/archivos_modificados.zip)



***

## Nuevos archivos
Al instalar Laravel Breeze se crean componentes y reemplazamos algunos de ellos, dado que TailAdmin justamente será nuestra guía para definir nuestro frontend. Éstos también se adjuntaran. 

[archivos_agregados.zip](https://github.com/user-attachments/files/17183280/archivos_agregados.zip)

***
## A desarrollar
Una vez se hayan reemplazado los archivos modificados y se hayan agregado los nuevos archivos, ya tendriamos nuestro proyecto Laravel 11.1.4 con Laravel Breeze React listo para comenzar a desarrollar.

