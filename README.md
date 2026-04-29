# Laboratorio CRUD con Laravel

 El objetivo principal de este laboratorio fue crear un CRUD básico para manejar productos dentro de una base de datos. Un CRUD permite realizar las operaciones principales de crear, ver, editar y eliminar registros. En este caso, el sistema trabaja con productos, los cuales tienen una descripción, un precio y una cantidad disponible en stock.

Para desarrollar este laboratorio se utilizó Laravel como framework principal, MySQL como base de datos, Blade para las vistas, Bootstrap para el diseño básico de la interfaz, Composer para instalar dependencias de PHP y npm para compilar los archivos del frontend. También se utilizó GitHub para subir el proyecto y entregar el enlace del repositorio.

Primero se creó un proyecto nuevo de Laravel llamado `crud_rapido`. Luego se configuró la conexión con la base de datos desde el archivo `.env`, colocando el nombre de la base de datos, el usuario y la contraseña correspondiente de MySQL. En mi caso, la base de datos utilizada se llamó `crud_rapido`.

Después se creó el modelo `Product` junto con su migración usando el comando `php artisan make:model Product -m`. Este comando generó el modelo dentro de `app/Models` y también creó el archivo de migración dentro de la carpeta `database/migrations`. En esa migración se agregaron los campos necesarios para la tabla de productos: `description`, `price` y `stock`, además de los campos automáticos `id`, `created_at` y `updated_at`.

Luego se ejecutaron las migraciones con el comando `php artisan migrate`. Este paso fue importante porque permitió crear las tablas reales dentro de la base de datos. Al revisar la base de datos en phpMyAdmin, se pudo confirmar que la tabla `products` fue creada correctamente con sus respectivos campos.

Para facilitar la creación del CRUD, se instaló el paquete `ibex/crud-generator` usando Composer. Después se publicaron los archivos necesarios del paquete y se ejecutó el comando para generar el CRUD de productos. Esto permitió crear de forma más rápida el controlador y las vistas necesarias para listar, crear, mostrar, editar y eliminar productos.

También se agregó la ruta principal del CRUD en el archivo `routes/web.php` usando `Route::resource('products', ProductController::class);`. Esta ruta permite que Laravel genere automáticamente las rutas necesarias para las diferentes acciones del CRUD, como `index`, `create`, `store`, `show`, `edit`, `update` y `destroy`.

Durante el desarrollo aparecieron algunos errores que se fueron corrigiendo. Uno de ellos estuvo relacionado con la conexión a la base de datos, ya que Laravel no podía acceder a MySQL porque la contraseña no estaba configurada correctamente en el archivo `.env`. Otro error estuvo relacionado con Vite, porque hacía falta compilar los archivos del frontend. Ese problema se solucionó ejecutando `npm install` y luego `npm run build`.

También apareció un error relacionado con el archivo `ProductRequest`, ya que el controlador lo necesitaba para validar los datos enviados desde el formulario. Para solucionarlo, se creó y configuró ese archivo, cambiando el método `authorize()` para que devolviera `true` y agregando reglas de validación para los campos del producto. Las reglas utilizadas fueron que la descripción fuera obligatoria y de tipo texto, que el precio fuera obligatorio y numérico, y que el stock fuera obligatorio y entero.

El sistema permite ver una lista de productos registrados, crear nuevos productos, ver la información de un producto específico, editar sus datos y eliminarlo. Para probar el funcionamiento, se creó un producto de ejemplo y luego se verificó que apareciera correctamente en la lista. También se probaron las opciones de mostrar, editar y eliminar, confirmando que el CRUD funcionaba correctamente.

Para ejecutar este proyecto en otra computadora, primero se debe clonar el repositorio, entrar a la carpeta del proyecto, instalar las dependencias con `composer install` y `npm install`, copiar el archivo `.env.example` como `.env`, generar la clave de la aplicación con `php artisan key:generate`, configurar la base de datos en el archivo `.env`, ejecutar las migraciones con `php artisan migrate`, compilar los archivos frontend con `npm run build` y finalmente iniciar el servidor con `php artisan serve`.

Una vez iniciado el servidor, el sistema se puede abrir desde el navegador ingresando a `http://127.0.0.1:8000/products`. Desde esa ruta se puede acceder directamente al listado de productos y utilizar las opciones del CRUD.

En conclusión, este laboratorio me permitió practicar varios conceptos importantes de Laravel, como el uso de rutas, modelos, migraciones, controladores, vistas Blade, validaciones y conexión con una base de datos MySQL. También me ayudó a entender mejor cómo se organiza un proyecto en Laravel y cómo se construye un CRUD básico paso a paso. Aunque aparecieron errores durante el desarrollo, estos sirvieron para aprender a revisar la configuración del proyecto, corregir problemas de conexión y entender mejor el funcionamiento general del framework.

Autor: Samuel El Zaghir  
Materia: VII Desarrollo de Software  
Profesora: Ing. Irina Fong  
Fecha: 28 de abril de 2026