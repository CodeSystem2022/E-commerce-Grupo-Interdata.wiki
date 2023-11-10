# Estructura básica del documento:

`<!DOCTYPE html>`: Es una declaración que define que el documento es un documento HTML5.

`<html lang="en">`: Es el elemento raíz del documento.

`lang="en"`: Especifica que el lenguaje del contenido del documento es inglés.

## Cabecera del documento (`<head>`):

`<meta charset="UTF-8">`: Define la codificación de caracteres del documento como UTF-8.

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Hace que la página web sea responsive, adaptándose al ancho del dispositivo.

Links a fuentes: Se vinculan las fuentes de Google Fonts y Font Awesome.

`<link href='https://fonts.googleapis.com/css?family=Roboto:400,100,300,700' rel='stylesheet' type='text/css'>`

`<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">`

`<link rel="stylesheet" href="./main.css">`: Se vincula un archivo CSS personalizado.

`<link rel="stylesheet" href="./css/stylenav.css">`: Se vincula otro archivo CSS personalizado exclusivamente para la NavBar.

`<title>Interdata</title>`: Define el título que aparece en la pestaña del navegador.

## Cuerpo del documento (`<body>`):

### CABECERA:

`<section class="ftco-section"> ... </section>`: Es una sección con un contenedor para el logo, número de teléfono y enlaces a redes sociales.

`<div class="wrap"> ... </div>`: Es otro contenedor para información de contacto y enlaces a redes sociales.

`<nav class="navbar navbar-expand-lg ... > ... </nav>`: Es una barra de navegación que incluye el logo de "Interdata", un campo de búsqueda y enlaces como Home, Productos destacados, Catalog, Mi carrito y Mi cuenta.

### Productos para la venta:

`<main> <section id="categories"> ... </section> </main>`: Una sección para mostrar productos destacadoss que incluye tarjetas de producto con imagen, información del producto y botón de "Add in cart".

### Modal de Mi Carrito:

`<div class="modal fade" id="cartModal" ..."> ... </div>`: Un modal para mostrar los productos agregados al carrito de compra.

### Scripts:

`<script src="js/jquery.min.js"></script>`: Se incluye jQuery, una librería de JavaScript popular.

`<script src="js/popper.js"></script>`: Se incluye Popper, otra librería de JavaScript necesaria para el uso de Bootstrap.

`<script src="js/bootstrap.min.js"></script>`: Se incluye el JavaScript de Bootstrap.

`<script src="./main.js"></script>`: Se vincula un archivo JavaScript personalizado llamado "main.js".

`<script src="./indexx.js"></script>`: Se vincula otro archivo JavaScript personalizado llamado "indexx.js".

`<script src="./addToCart.js"></script>`: Se vincula otro archivo JavaScript personalizado llamado "addToCart.js".