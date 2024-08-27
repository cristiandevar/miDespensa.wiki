# Preparando entorno para desarrollo:

***

## Actualizamos nuestro SO Linux

`sudo apt update`  
`sudo apt upgrade`  

## Instalar Apache

`sudo apt install apache2`  

## Instalar MySQL y configurar contraseña para user root

`sudo apt install mysql-server mysql-client`  
`sudo service mysql start`  
`sudo mysql -u root`  
  
La proxima vez que ingrese mediante el comando anterior se debera proporcionar la contraseña creada.
Luego se debera crear una BD:
1. Si lo hace desde una consola entonces habria que tipear:
`create database miDespensaBD;`  
2. Si lo hace desde algun Framework entoces debera cosnultar con la documentacion del mismo

En ambos casos debera asegurar que se esta creando sobre la misma conexion

## Instalamos PHP

`sudo apt install php`

## Instalamos composer

1. Descargamos el instalador de Composer:  
`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
2. Ejecutamos el isntalador descargado:  
`php composer-setup.php`
3. Mover Composer a un directorio en tu PATH para que puedas llamarlo desde cualquier lugar:  
`sudo mv composer.phar /usr/local/bin/composer`
4. Verificar la instalación:  
`composer --version`
5. Si ya se tiene una version anterior instalada, se puede actualizar a la version mas reciente disponible mediante:  
`composer self-update`  

## Proyecto Laravel:  
1. Creamos el proyecto:  
`composer create-project --prefer-dist laravel/laravel miDespensa "11.*"`  
(En mi caso como ya tenia un repositorio con el nombre de mi app lo que hice fue crear una carpeta temp, crear ahi el proyecto y luego copiar los archivos que se encontraban en la carpeta temporal.)  
2. Creamos archivo .env:  
Podemos usar el contenido del archivo .env que se encuentra en el repositorio de github como guia: [env  git hub](https://github.com/laravel/laravel/blob/11.x/.env.example)  
En mi caso configurare el archivo .env para poder usar MySQL
3. Creamos Key de la Aplicacion ejecutando:  
`php artisan key:generate`
4. Ejecutamos las migraciones asi se crea la BD y las tablas necesarias:  
`php artisan migrate`
5. Por ultimo Levantamos el servidor:  
`php artisan serve`

***
## TailWind:

***

# Producción local
## Iniciar Apache
`sudo service apache2 start`

## Verificamos que el servidor se ha levantado
Escribimos en el navegador la url: http://localhost y deberiamos recibir respuesta del servidor. Luego en consola escribimos `cd /var/www/html`, esto para crear un archivo php llamado test.php alli y escribimos luego en el navegador http://localhost/test.php 

## Habilitamos modulos para poder servir correctamente
`sudo a2enmod rewrite`  
`sudo systemctl restart apache2`  