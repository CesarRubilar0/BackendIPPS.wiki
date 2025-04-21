
MR Consultoría 
Arquitectura del Proyecto 
Introducción 
Este documento describe la arquitectura del proyecto MR Consultoría, un sistema 
web para la gestión de servicios de consultoría tecnológica. El proyecto está 
diseñado para ser modular, escalable y fácil de mantener. 
Arquitectura del Proyecto 
Estructura de Carpetas 
La estructura de carpetas del proyecto es la siguiente: 

/MR Consultores 
/controllers 
serviciosController.php 
/models 
serviciosModel.php 
/views 
serviciosView.php 
contactoView.php 
indexView.php 
/sql 
consultas.sql 

        creacionTablas.sql 
    /thunderclient 
        thunder-collection_set.json 
    /css 
        styles.css 
    /js 
        script.js 
        validarFormulario.js 
        mode.js 
        validarEmail.js 
        validarTelefono.js 
    /paginas 
        home.html 
    /images 
        logo.jpg 
        Img1.jpg 
        Img3.jpg 
        Img5.jpg 
        img8.jpg 
    config.php 
    database.php 
    index.php 
Descripción de Componentes 
Controllers 
Los controladores manejan la lógica de la aplicación y actúan como intermediarios 
entre las vistas y los modelos. 
• serviciosController.php: Maneja las solicitudes relacionadas con los 
servicios. Este controlador se encarga de obtener los datos de los servicios 
desde el modelo y pasarlos a la vista correspondiente. 
Models 
Los modelos interactúan con la base de datos y realizan operaciones CRUD. 
• serviciosModel.php: Contiene la lógica para interactuar con la tabla de 
servicios en la base de datos. Este modelo incluye métodos para obtener 
todos los servicios, insertar nuevos servicios, actualizar servicios existentes 
y eliminar servicios. 
Views 
Las vistas renderizan la interfaz de usuario. 
• serviciosView.php: Muestra la lista de servicios disponibles. Esta vista 
recibe los datos de los servicios desde el controlador y los presenta en un 
formato adecuado para el usuario. 
• contactoView.php: Muestra el formulario de contacto. Esta vista permite a 
los usuarios enviar mensajes y solicitudes de cotización. 
• indexView.php: Página principal del proyecto. Esta vista incluye la estructura 
básica de la página y enlaces a otras secciones del sitio. 
SQL 
Archivos SQL para la creación y manipulación de la base de datos. 
• consultas.sql: Contiene las consultas SQL necesarias para insertar datos 
en la tabla de servicios. 

• creacionTablas.sql: Script para crear la base de datos y las tablas 
necesarias para el proyecto. 
Thunderclient 
Configuración para Thunder Client. 
• thunder-collection_set.json: Colección de endpoints para probar la API del 
proyecto. Este archivo incluye las configuraciones necesarias para realizar 
pruebas de los endpoints de la API. 
CSS 
Archivos CSS para el estilo de la aplicación. 
• styles.css: Contiene los estilos generales del proyecto. Este archivo define 
el diseño y la apariencia de la aplicación, incluyendo colores, tipografías y 
disposiciones de elementos. 
JS 
Archivos JavaScript para la funcionalidad del frontend. 
• script.js: Script principal que incluye funciones generales para la aplicación. 
• validarFormulario.js: Script para la validación del formulario de contacto. 
• mode.js: Script para habilitar y deshabilitar el modo oscuro en la aplicación. 
• validarEmail.js: Script para la validación del campo de correo electrónico en 
el formulario de contacto. 
• validarTelefono.js: Script para la validación del campo de número de 
teléfono en el formulario de contacto. 
Paginas 
Páginas HTML del proyecto. 
• home.html: Página principal del proyecto que incluye la estructura básica y 
enlaces a otras secciones del sitio. 

Images 
Imágenes utilizadas en el proyecto. 
• logo.jpg, Img1.jpg, Img3.jpg, Img5.jpg, img8.jpg: Imágenes utilizadas en 
la aplicación para mejorar la apariencia visual y proporcionar contenido 
gráfico relevante. 