# Preparando entorno para desarrollo:

***

## Actualizamos nuestro SO Linux

`sudo apt update`  
`sudo apt upgrade`  

## Instalamos Apache

`sudo apt install apache2`
  
***

## Instalamos MySQL y configuramos contraseña para user root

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

*** 

## Iniciamos Proyecto Laravel:  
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

## Instalamos TailWind:
1. Instalar TailWind en Laravel:  
`npm install -D tailwindcss postcss autoprefixer`  
`npx tailwindcss init -p`  
2. Editamos el archivo tailwind.config.js:  
`content: [  
    './resources/**/*.blade.php',  
    './resources/**/*.{js,ts,jsx,tsx}',  
    './resources/js/*.{js,ts,jsx,tsx}', 
  ],
`  
3. Editar el archivo /resources/css/app.css:  
`@tailwind base;`  
`@tailwind components;`  
`@tailwind utilities;`  
4. Luego se debe ejecutar:  
`npm run dev`  
Toda esta informacion la encontramos en [el sitio oficial](https://tailwindcss.com/docs/guides/laravel) de Tailwind.

***

## Integramos 'TailADmin + React'
1. Debemos descargar el archivo de TailAdmin + React desde [la pagina oficial](https://tailadmin.com/download)  
2. Una vez descargado se debe extraer el contenido y copiar el contenido de la carpeta src a la carpeta resources/js/tailadmin
3. Se debe copiar el contenido de package.json de la carpeta raíz
4. Se debe eliminar duplicidad de dependencia, conservando las versiones mas recientes
5. Ejecutar  
`rm -r node_modules/`  
`rm -r vendor/`  
`npm install `  
`composer install`
6. Editar el archivo tailwind.config.js en *content* agregandole la sgte linea:  
`  'resources/js/tailadmin/src/**/*.{js,ts,jsx,tsx}'  `
7. Editar vite.config.js para que quede de la sgte manera:  
`import { defineConfig } from 'vite';`  
`import laravel from 'laravel-vite-plugin';`  
`import react from '@vitejs/plugin-react';`  
`export default defineConfig({`  
`    plugins: [`  
`        laravel({`  
`            input: [`  
`                'resources/js/app.tsx',`  
`                'resources/css/app.css'`  
`            ]`  
`        }),`  
`        react(),`  
`    ],`  
`});`
8. Copiar a la raíz los archivos tsconfig.json y tsconfig.node.json
9. Editar el archivo tsconfig.json en el item 'include' y agregandole el item 'exclude'  
`"include": ["./resources/js/tailadmin/lib.d.ts"],`  
`"exclude": ["node_modules"],`
10. Crear el archivo ./resources/views/dashboard.blade.php con el siguiente contenido:  
`<!DOCTYPE html>`  
`<html lang="en">`  
`<head>`  
`    <meta charset="UTF-8">`  
`    <meta name="viewport" content="width=device-width, initial-scale=1.0">`  
`    @viteReactRefresh`  
`    @vite('resources/js/app.tsx')`  
`    <title>Dashboard</title>`  
`</head>`  
`<body>`  
`    <div id="root"></div>`  
`</body>`  
`</html>`  

11. Crear el archivo ./resources/js/app.tsx, con el sgte contenido:  
`import React from 'react';`  
`import ReactDOM from 'react-dom/client';`  
`import { BrowserRouter as Router } from 'react-router-dom';`  
`import App from './tailadmin/App';`  
`import './tailadmin/css/style.css';`  
`import './tailadmin/css/satoshi.css';`  
`import 'jsvectormap/dist/jsvectormap.css';`  
`import 'flatpickr/dist/flatpickr.min.css';`  
`ReactDOM.createRoot(document.getElementById('root') as HTMLElement).render(`  
`  <React.StrictMode>`  
`    <Router>`  
`      <App />`  
`    </Router>`  
`  </React.StrictMode>,`  
`);`  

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