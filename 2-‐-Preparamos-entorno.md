## Actualizamos Sistema Linux  

`sudo apt update`  
`sudo apt upgrade`  

***

## Instalamos de Apache  

`sudo apt install apache2`

***

## Instalamos MySQL  

`sudo apt install mysql-server mysql-client`  
`sudo service mysql start`  
`sudo mysql -u root`  
  
La proxima vez que ingrese mediante el comando anterior se debera proporcionar la contraseña creada.
Luego se debera crear una BD:
1. Si lo hace desde una consola entonces habria que tipear:
`create database miDespensaBD;`  
2. Si lo hace desde algun Framework entoces debera cosnultar con la documentacion del mismo

En ambos casos debera asegurar que se esta creando sobre la misma conexion


***

## Instalamos PHP  

`sudo apt install php`

***

## Instalamos Composer  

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

***

## Instalamos paquete de traducción al español

1. `composer require laraveles/spanish`  
2. `php artisan vendor:publish --tag=lang`  
3. Modificamos del archivo .env las siguientes variables:  
`APP_LOCALE=es`  
`APP_FALLBACK_LOCALE=es`  
`APP_FAKER_LOCALE=es_AR`  