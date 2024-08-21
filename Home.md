# Preparando entorno para desarrollo:

## Actualizamos nuestro SO Linux

`sudo apt update`
`sudo apt upgrade`

## Instalar Apache

`sudo apt install apache2`

## Instalar MySQL y configurar contraseña para user root

`sudo apt install mysql-server mysql-client`
`sudo service mysql start`
`sudo mysql -u root`

## Instalamos PHP

`sudo apt install php`


# Producción local
## Iniciar Apache
`sudo service apache2 start`

## Verificamos que el servidor se ha levantado
Escribimos en el navegador la url: http://localhost y deberiamos recibir respuesta del servidor. Luego en consola escribimos `cd /var/www/html`, esto para crear un archivo php llamado test.php alli y escribimos luego en el navegador http://localhost/test.php 

## Habilitamos modulos para poder servir correctamente
`sudo a2enmod rewrite`
`sudo systemctl restart apache2`