Proyecto personal de administración de usuarios en el que es posible realizar 
las siguientes acciones: crear, consultar, actualizar y borrar usuarios, 
también permite la carga de imágenes de perfil a los usuarios registrarlos al 
editarlos o crearlos y agregar datos personales: nombre, correos 
electrónicos, género, estatus del usuario, etc. 
El backend del proyecto fue creado con el Framework: Spring Boot, Java SE 
y MySql, se creó el APIRest para la administración de usuarios con los 
siguientes Endpoints: getAllUsers (obtener usuarios), getUser (obtener un 
usuario específico), deleteUser (borrar un usuario específico), 
editUser (editar un usuario específico), addUser (crear usuario), desplegado 
con Tomcat y túnel Ngrok.
El frontend del proyecto fue creado implementando las tecnologías de: 
JavaScript, JQuery, HTML, CSS y Boostrap, en la que se muestran las 
diferentes pantallas para agregar funcionalidad para la administración de 
usuarios: crear, editar, eliminar y consultar, realizando la funcionalidad y 
llamadas al API mediante fetch de JavaScript.
La documentación del API se encuentra dentro del proyecto con Swagger.
