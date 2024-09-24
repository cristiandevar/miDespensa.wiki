## Creamos Proyecto Laravel  
1. Desde la carpeta donde clonamos el repositorio, abrimos una consola bash y ejecutamos los sgtes comandos  
Creamos el proyecto:  
`composer create-project --prefer-dist laravel/laravel temp "11.*"`   
Movemos el contenido de temp (proyecto creado) hacia el repositorio clonado:  
`cp -a ./temp/* ./ && cp -a ./temp/. ./`  
`rm -r ./temp/`
``  
2. Modificamos el archivo .env y el archivo .gitignore:  
Podemos usar el contenido del archivo .env que se encuentra en el repositorio de github como guia: [env  git hub](https://github.com/laravel/laravel/blob/11.x/.env.example)  
En mi caso configurare el archivo .env para poder usar MySQL agregando las sgtes lineas:  
`DB_CONNECTION=mysql`  
`DB_HOST=127.0.0.1`  
`DB_PORT=3306`  
`DB_DATABASE=miDespensaDB`  
`DB_USERNAME=username`  
`DB_PASSWORD=password`  
Y al archivo .gitignore agregare la linea  
`!.gitignore`  
3. Creamos Key de la Aplicacion ejecutando:  
`php artisan key:generate`
4. Ejecutamos las migraciones asi se crea la BD y las tablas necesarias:  
`php artisan migrate`
5. Por ultimo Levantamos el servidor:  
`php artisan serve`

***

## Instalamos paquete de traducción al español

1. `composer require laraveles/spanish`  
2. `php artisan vendor:publish --tag=lang`  
3. Modificamos del archivo .env las siguientes variables:  
`APP_LOCALE=es`  
`APP_FALLBACK_LOCALE=es`  
`APP_FAKER_LOCALE=es_AR`

***

## Instalamos Tailwind  
1. Instalar TailWind en Laravel:  
`npm install -D tailwindcss postcss autoprefixer`  
`npx tailwindcss init -p`  
2. Editamos el archivo tailwind.config.js:  
`content: [`  
`    './resources/**/*.blade.php',`  
`    './resources/**/*.{js,ts,jsx,tsx}',`  
`    './resources/js/*.{js,ts,jsx,tsx}',`  
`  ],`  
3. Editar el archivo /resources/css/app.css:  
`@tailwind base;`  
`@tailwind components;`  
`@tailwind utilities;`  
4. Luego se debe ejecutar:  
`npm run dev`  
Toda esta informacion la encontramos en [el sitio oficial](https://tailwindcss.com/docs/guides/laravel) de Tailwind.


***

## Instalamos TailADmin + React  
1. Debemos descargar el archivo de TailAdmin + React desde [la pagina oficial](https://tailadmin.com/download) el archivo que yo descargue fue este:   
[free-react-tailwind-admin-dashboard-main.zip](https://github.com/user-attachments/files/16858871/free-react-tailwind-admin-dashboard-main.zip)  

2. Una vez descargado se debe extraer el contenido y copiar todo el contenido de la carpeta src a una nueva carpeta llamada tailadmin ubicada en resources/js, se debe por lo tanto ejecutar:  
`mkdir ./resources/js/tailadmin`
`cp -a /ruta/al/archivo/descomprimido/free-react-tailwind-admin-dashboard-main/src/* ./resources/js/tailadmin`

3. Se debe copiar el contenido del archivo /ruta/al/archivo/descomprimido/free-react-tailwind-admin-dashboard-main/package.json de la carpeta descomprimida. Una vez copiado se debe pegar en el archivo package.json del proyecto y eliminar duplicidad de dependencia en devDependencies y dependencies, conservando las versiones mas recientes

4. Editar el archivo tailwind.config.js en *content* agregandole la sgte linea:  
`'resources/js/tailadmin/src/**/*.{js,ts,jsx,tsx}'`

5. Editar vite.config.js para que quede de la sgte manera:  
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
6. Copiar a la raíz del repositorio clonado, los archivos tsconfig.json y tsconfig.node.json del archivo descomprimido, se puede ejecutar:  
`cp /ruta/al/archivo/descomprimido/free-react-tailwind-admin-dashboard-main/tsconfig.json ./`  
`cp /ruta/al/archivo/descomprimido/free-react-tailwind-admin-dashboard-main/tsconfig.node.json ./`

7. Editar el archivo tsconfig.json copiado, modificando el item 'include' y agregandole el item 'exclude'  
`"include": ["./resources/js/tailadmin/lib.d.ts"],`  
`"exclude": ["node_modules"],`
8. Crear el archivo ./resources/views/dashboard.blade.php con el siguiente contenido:  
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

9. Crear el archivo ./resources/js/app.tsx, con el sgte contenido:  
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

10. Se debe reemplazar en cada aparicion de la sentencia:  
`import "jsvectormap/dist/css/jsvectormap.css"`  
por  
`import "jsvectormap/dist/jsvectormap.css"`

11. Editar el archivo routes/web.php, reemplazar la view a renderizar por la creada anteriormente llamada 'dashboard', deberia quedar asi:  
`Route::get('/', function () {`  
`    return view('dashboard');`  
`});` 

12. Por ultimo Ejecutamos este comando compuesto:  
`rm -r node_modules/ && rm -r vendor/ && rm package-lock.json && rm composer.lock && npm install && composer install && npm run build`  
Esto elimina la carpeta node_modules y vendor, tambien los archivos package-lock.json y composer.lock. Vuelve a crearlas y al ultimo compila los archivos para comprobar si todo a resultado bien.


### Archivos Adjuntos
[Descargar los Archivos Finales](https://github.com/user-attachments/files/16860435/archivos-finales.zip)
