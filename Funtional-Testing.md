| Requerimientos Funcionales |                                                                |                                        |
|----------------------------|----------------------------------------------------------------|----------------------------------------|
| ID                         | Nombre                                                         | Funcionalidad                          |   |
| RF-01                      | Registro de usuario                                            | Gestión de usuarios y roles            |   |
| RF-02                      | Asignación de roles (lector, periodista, administrador)        | Gestión de usuarios y roles            |   |
| RF-03                      | Aplicación para convertirse en periodista                      | Gestión de usuarios y roles            |   |
| RF-04                      | Revisión y aprobacion de solicitud de periodista con IA        | Gestión de usuarios y roles            |   |
| RF-05                      | Aprobación manual de solicitud por administrador               | Gestión de usuarios y roles            |   |
| RF-06                      | Medidas de seguridad del token y encriptacion de datos         | Gestión de usuarios y roles            |   |
| RF-07                      | Creación de canales de periodistas                             | Canales de periodistas                 |   |
| RF-08                      | Seguimiento de canales de periodistas por usuarios             | Canales de periodistas                 |   |
| RF-09                      | Creación de noticias por periodistas                           | Publicación de noticias                |   |
| RF-10                      | Validación ética de noticias con IA                            | Publicación de noticias                |   |
| RF-11                      | Registro de vistas de publicaciones                            | Publicación de noticias                |   |
| RF-12                      | Recomendaciones personalizadas de noticias con IA              | Recomendaciones y búsqueda de noticias |   |
| RF-13                      | Búsqueda inteligente de noticias                               | Recomendaciones y búsqueda de noticias |   |
| RF-14                      | Filtrado de noticias y canales por categorías o especialidades | Recomendaciones y búsqueda de noticias |   |
| RF-15                      | Visualización de metricas de comentarios con ayuda de IA       | Métricas y análisis                    |   |
| RF-16                      | Comentarios en canales de periodistas                          | Comentarios en noticias                |



| Funcionalidad: Registro de usuario                                                                                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Esta funcionalidad maneja en todo lo que es el tema de autenticacion del usuario mediante los siguientes modulos, el manejo de registro de nuevos usuarios, poder hacer login con usuarios ya registrados y la edicion de la informacion del usuario logueado. |

<table>
<colgroup>
  <col style="width:4%">
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:80%">
  <col style="width:80%">
  <col style="width:6280%">
  <col style="width:80%">
  <col style="width:80%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Modulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ........................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Registro exitoso de nuevo usuario</td><td>Registro</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Juan<br>Apellido: Perez<br>Email: juanperez@gmail.com<br>Password: gastonLucas123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta"""</td><td>Al registrarse se espera que te redirija directamente al landing page del producto ya logueado automaitcamente, el boton del header mostrara una foto de perfil por default.</td><td>Redirige correctamente al landing page ya logueado de manera correcta, y el boton en el header cambia por la foto de perfil por default de esa manera se sabe que estoy logueado correctamente.</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Registro con campos vacios</td><td>Registro</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>Todos los inputs vacios</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Dejar vacio los inputs del formulario<br>6. Clickear el boton de ""Crear Cuenta""<br>7. Esperar un mensjae de error"</td><td>Que no te deje registrarte, que te muestre un mensaje de error descriptivo explicando el porque no deja registrar a la aplicacion.</td><td>No deja registrar al usuario pero solo muestra un mensaje "No se pudo crear el usuario" sin explicar el porque no dejo.</td><td>Passed After fix</td></tr>

<tr><td>TC-3</td><td>Registro con un email invalido</td><td>Validación de email</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Juan<br>Apellido: Perez<br>Email: juanmail.com (sin @)<br>Password: gastonLucas123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta"""</td><td>Que no te deje registrarte, que te muestre un mensaje de error descriptivo explicando el porque no deja registrar a la aplicacion.</td><td>No deja registrar al usuario pero solo muestra un mensaje "No se pudo crear el usuario" sin explicar el porque no dejo.</td><td>Passed After fix</td></tr>

<tr><td>TC-4</td><td>Registro con contraseña debil</td><td>Validación de contraseña</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Juan<br>Apellido: Perez<br>Email: juanperez@gmail.com<br>Password: 123456"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta"""</td><td>Que no te deje registrarte, que te muestre un mensaje de error descriptivo explicando el porque no deja registrar a la aplicacion.</td><td>No deja registrar al usuario pero solo muestra un mensaje "No se pudo crear el usuario" sin explicar el porque no dejo.</td><td>Passed After fix</td></tr>

<tr><td>TC-5</td><td>Registro con email ya registrado</td><td>Registro Duplicado</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Gaston<br>Apellido: Gutierrez<br>Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta"""</td><td>Que no te deje registrarte, que te muestre un mensaje de error descriptivo explicando el porque no deja registrar a la aplicacion.</td><td>No deja registrar al usuario pero solo muestra un mensaje "No se pudo crear el usuario" sin explicar el porque no dejo.</td><td>Passed After fix</td></tr>

<tr><td>TC-6</td><td>Inicio de sesion valido</td><td>Login</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion"""</td><td>Al loguearse se espera que te redirija directamente al landing page del producto ya logueado automaticamente, el boton del header mostrara una foto de perfil por default.</td><td>Redirige correctamente al landing page ya logueado de manera correcta, y el boton en el header cambia por la foto de perfil por default de esa manera se sabe que estoy logueado correctamente.</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Inicio de sesion con contraseña incorrecta</td><td>Login</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston1234! (Contraseña incorrecta)"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion"""</td><td>Al loguearse con una contraseña incorrecta se espera que muestre un error descriptivo y no se permita loguearse.</td><td>Muestra un error descriptivo, "Incorrect password for user with gaston@gmail.com", y no te deja loguearse.</td><td>Pass</td></tr>

<tr><td>TC-8</td><td>Inicio de sesion con email no registrado</td><td>Login</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: richard@gmail.com<br>Password: Gaston1234! "</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion"""</td><td>Al loguearse con un email que no esta registrado se espera que muestre un error descriptvo y no se permita loguearse.</td><td>Muestra un error descriptivo, "User with email richard@gmail.com mot found", y no te deja loguearse</td><td>Pass</td></tr>

<tr><td>TC-9</td><td>Redireccion a pagina principal tras login</td><td>Redireccion</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page"</td><td>Al loguearse correctamente la aplicacion te debe redirigir al Landing Page.</td><td>Redirige correctamente al Landing page cuando se loguea correctamente.</td><td>Pass</td></tr>

<tr><td>TC-10</td><td>Mostrar Informacion de Perfil</td><td>Visulizacion de perfil</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil"</td><td>Al entrar a la seccion del perfil poder ver la informacion del usuario como ser su, Nombre, Apellido, Email, Password y la foto de perfil por defecto.</td><td>Se visualiza correctamente toda la informacion del usuario disponible.</td><td>Pass</td></tr>

<tr><td>TC-11</td><td>Edicion de nombre en perfil</td><td>Edicion de perfil</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!<br>EDICION:<br>Nombre: Anghelo"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil<br>8. Visualizar el boton ""Editar Perfil"", hacer click para edicion<br>9. Editar el nombre del usuario"</td><td>Al editar el nombre del usuario y guardar la edicion, cada vez que me logueo se muestre el nombre del usuario editado,</td><td>Se puede editar de manera correcta y se visualiza el nombre editado,</td><td>Pass</td></tr>

<tr><td>TC-12</td><td>Edicion de contraseña</td><td>Edicion de perfil</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!<br>EDICION:<br>Password: Gaston1234!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil<br>8. Visualizar el boton ""Editar Perfil"", hacer click para edicion<br>9. Editar la contraseña del usuario"</td><td>Al editar la contraseña del usuario y guardar la edicion, cada vez que me logueo se muestre el nombre del usuario editado,</td><td>Se puede editar de manera correcta y se visualiza la contraseña editada.</td><td>Pass</td></tr>

<tr><td>TC-13</td><td>Logout desde el perfil</td><td>Cierre de sesion</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil<br>8. Visualizar el boton ""Logout"", hacer click para cerrar sesion"</td><td>Poder cerrar sesion desde la pagina de visualziacion de perfil del usuario.</td><td>Se cierra la sesion de manera correcta y te redirige al Landing Page sin iniciar sesion.</td><td>Pass</td></tr>

<tr><td>TC-14</td><td>Visualizacion del login despues del logout</td><td>Redireccion</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil<br>8. Visualizar el boton ""Logout"", hacer click para cerrar sesion<br>9. Redireccionar al Landing Page"</td><td>Al cerrar sesion que te redireccione al Landing Page y se pueda hacer un login nuevamente desde ahi.</td><td>Se cierra la sesion de manera correcta y te redirige al Landing Page sin iniciar sesion.</td><td>Pass</td></tr>

<tr><td>TC-15</td><td>Subida y visualizacion de nueva foto de perfil</td><td>Edicion de perfil</td><td>RF-01</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: gaston@gmail.com<br>Password: Gaston123!<br>EDICION:<br>1.- imagen.jpeg<br>2.- imagen.png"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. Se mostrara el formulario de login<br>4. Ingresar los datos de entrada<br>5. Clickear el boton de ""Iniciar Sesion""<br>6. Verificar la redireccion al Landing Page<br>7. Clickear el boton derecho del header para ver el perfil<br>8. Visualizar el boton ""Editar Perfil"", hacer click para edicion<br>9. DIrigirse a la foto de perfil y apretar el boton en forma de lapiz.<br>10. Seleccionar una foto nueva"</td><td>Al seleccionar una nueva foto se actualiza la foto de perfil con el tamaño ajustado para la visualizacion.</td><td>Al probar jpeg y png ambos tipos de fotos se actualizan de manera correcta al hacer la edicion.</td><td>Pass</td></tr>

</tbody>
</table>



| Funcionalidad | Asignación de roles (lector, periodista, administrador) |
|---------------|---------------------------------------------------------|

<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Modulo</th>
<th>Requeirimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos .............................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Asignacion Automatica del rol lector al registrarse</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Pepito<br>Apellido: Pepito<br>Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta""<br>7. Verificar en el backend el rol del usuario"</td><td>Que te devuelva el rol asignado que sea Lector.</td><td>El rol obtenido es el "Reader" el esperado.</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Verificacion de rol asignado en base de datos</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Pepito<br>Apellido: Pepito<br>Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta""<br>7. Verificar en la base de datos el rol del usuario, usando un endpoint del backend"</td><td>Que te devuelva el rol asignado que sea Lector.</td><td>El rol obtenido es el "Reader" el esperado.</td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Verificacion de rol asignado en LocalStorage tras registro</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- No estar registrado a la aplicacion"</td><td>"Nombre: Pepito<br>Apellido: Pepito<br>Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el landing page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""Nuevo Usuario""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Crear Cuenta""<br>7. Verificar en el LocalStorage el rol del usuario, usando F12 para ver el storage del navegador"</td><td>Que te devuelva el rol asignado que sea Lector.</td><td>El rol obtenido es el "Reader" el esperado.</td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Solicitud para convertirse en periodista</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Ir al header y ir al icono del formulario<br>8. Rellenar los datos solicitados como ser : Nombre, fecha de nacimiento, numero de carnet, razon para convertirse en periodista y una imagen del certificado<br>9. Enviar solicitud y esperar resultado"</td><td>Que te regrese la respuesta a la solicitud , como Aprobado,  Rechazado o vuelva a intentarlo ams tarde</td><td>Me sale como Solicitud Aceptada y aprobada</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Verificacion del cambio de rol a periodista al tener la solicitud aprovada</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Ir al header y ir al icono del formulario<br>8. Rellenar los datos solicitados como ser : Nombre, fecha de nacimiento, numero de carnet, razon para convertirse en periodista y una imagen del certificado<br>9. Enviar solicitud y esperar resultado"</td><td>Que te regrese la respuesta a la solicitud , como Aprobado.</td><td>El cambio de rol se hizo correctamente a periodista</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Verificacion del rol de periodista guardado en la base de datos</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: admin2@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. revisar si en el local Storage el token contiene el rol de administrador"</td><td>Que el rol del periodista se halla guardado en al base de datos</td><td>El rol del usuario fue cambiado correctamente a periodista en la base de datos</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Verificacion del rol de administrador reconcido en la aplicacion</td><td>Gestion de usuarios y roles </td><td>RF-02</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion"</td><td>"Email: admin2@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. revisar si en el local Storage el token contiene el rol de administrador"</td><td>Que el token contenga el rol de administrador del usuario</td><td>El token si contiene la informacion del rol del administrador</td><td>Pass</td></tr>

</tbody>
</table>


| Funcionalidad | Aplicación para convertirse en periodista |
|---------------|-------------------------------------------|

<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ....................................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Envío de formulario con todos los campos válidos</td><td>Gestión de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : Ser el mejor del mundo,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>La aplicación procesa los datos, el agente de IA recibe los datos y empieza a evaluarlos  y manda el resultado</td><td>Resultado de la solicitud devuelta en pocos segundos , como aprobado</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Envío de formulario sin diploma adjunto</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : Ser el mejor del mundo,<br>  Imagen del certificado: No subir ninguno"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos menos la imagen del certificado.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>Que el formulario no me permita mandarlo y me salga un mensaje de error</td><td>Si bien no me deja mandar el formulario y me muestra un error , este debe ser mas especifico</td><td>Passed After fix</td></tr>

<tr><td>TC-3</td><td>Postulación con motivación vacía</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : no decir nada,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos menos la motivacion.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>Que el formulario no me permita mandarlo y me salga un mensaje de error</td><td>Si bien no me deja mandar el formulario y me muestra un error , este debe ser mas especifico</td><td>Passed After fix</td></tr>

<tr><td>TC-4</td><td>Usuario ya periodista intenta postularse de nuevo</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicacion<br>- Estar registrado a la aplicacion<br>- Usuario ya aprobado como periodista."</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : no decir nada,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>Se muestra mensaje “Ya eres periodista registrado”.</td><td>Se muestra el mensaje y no le permite al periodista volver a postularse</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Validación automática de IA falla temporalmente</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : no decir nada,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>Se muestra un mensaje de  ""intentelo nuevamente mas tarde </td><td>Se muestra el mensaje de aviso al postulante</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Postulación rechazada con opción de reenvío al administrador</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : no decir nada,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>Se muestra mensaje: “Su postulación ha sido rechazada. ¿Desea enviar al administrador para revisión manual?”.</td><td>Si me muestra el mensaje y la obcion para enviarlo al administrador</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Postulación con caracteres inválidos en el nombre</td><td>Gestion de usuarios y roles </td><td>RF-03</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector"</td><td>"Nombre completo: juan@@@ <br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br>  Razón : no decir nada,<br>  Imagen del certificado: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud."</td><td>El formulario rechaza el nombre e indica formato inválido.</td><td>si me rechaza el formato del nombre</td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad | Revisión y aprobacion de solicitud de periodista con IA |
|---------------|---------------------------------------------------------|
<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Modulo</th>
<th>Requeirimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ............................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Revisión automática exitosa con 3 criterios cumplidos</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Motivación válida,<br> Diploma válido, <br>Datos personales correctos"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Genera resultado."</td><td>Postulación aprobada automáticamente.</td><td>Se le muestra al usuario que su solicitud fue aprobada</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Revisión automática aprobada con 2 criterios cumplidos</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Motivación válida,<br> Diploma válido, <br>Datos personales incorrectos"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Detecta 2 criterios válidos.<br>10. Genera resultado."</td><td>Postulación aprobada automáticamente.</td><td>Se le muestra al usuario que su solicitud fue aprobada</td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Revisión automática rechazada con solo 1 criterio válido</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Motivación válida,<br> Diploma inválido o borroso, <br>Datos personales incorrectos"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Motivación válida, diploma invalido, titulo no encontrado.<br>10. Genera resultado."</td><td>Postulación rechazada, mensaje mostrado al usuario.</td><td>Se le muestra al usuario que su solicitud fue rechazada</td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Revisión automática rechazada con 0 criterios válidos</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Motivación no válida,<br> Diploma inválido o borroso, <br>Datos personales incorrectos"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Valida y obtiene 0 criterios.<br>10. Genera resultado."</td><td>Postulación rechazada, mensaje mostrado al usuario.</td><td>Se le muestra al usuario que su solicitud fue rechazada</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>IA no puede analizar la imagen del diploma</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Motivación válida,<br> Diploma inválido o borroso, <br>Datos personales incorrectos"</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. IA intenta leer diploma y rechaza la imagen del diploma<br>10. Genera resultado."</td><td>IA descarta diploma, aprueba por motivación + título.</td><td>Se le muestra al usuario que su solicitud fue aprobada</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Validación de motivación clara y orientada al periodismo</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>Motivación: “Quiero ser periodista para contribuir a la transparencia informativa y servir a la sociedad con información verificada.”</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Se envía el texto de motivación a la IA.<br>10. La IA analiza coherencia, relevancia y orientación al periodismo."</td><td>La IA aprueba el criterio de motivación como válido.</td><td>El agente de inteligencia artificial , evalua la motivacion y la coloca como valida</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Validación de motivación irrelevante o ausente</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>Motivación: “Me gustan los viajes en bicicleta y los deportes extremos.”</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. Se envía el texto de motivación a la IA.<br>10. La IA analiza coherencia, relevancia y orientación al periodismo."</td><td>La IA rechaza el criterio de motivación por falta de relación con la profesión periodística.</td><td>El agente de inteligencia artificial , evalua la motivacion y la coloca como invalida</td><td>Pass</td></tr>

<tr><td>TC-8</td><td>Validación en sistema de títulos – Periodista registrado</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Nombre completo: Richard Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 9964359,<br> "</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. La IA consulta en el sistema de títulos profesionales del Ministerio."</td><td>La IA valida el título y aprueba el criterio de formación profesional relacionada al periodismo.</td><td>El agente de inteligencia artificial , evalua el titulo y la coloca como valida</td><td>Pass</td></tr>

<tr><td>TC-9</td><td>Validación en sistema de títulos – Carrera no relacionada</td><td>Gestion de usuarios y roles </td><td>RF-04</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Postulación enviada por lector."</td><td>"Nombre completo: Gustavo Gutierrez Condori<br>fecha de nacimiento: 2001-03-24,<br>  Número de carnet : 7756452,<br> "</td><td>"1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un icono de formulario<br>3. Ingresar al formulario de postulación.<br>4. Completar todos los campos requeridos.<br>5. Adjuntar diploma válido.<br>6. Enviar solicitud.<br>7. IA recibe la solicitud.<br>8. IA Valida motivación, diploma y título.<br>9. La IA consulta en el sistema de títulos profesionales del Ministerio."</td><td>La IA rechaza la solicitud por no cumplir el criterio de tener formación en periodismo o áreas afines.</td><td>El agente de inteligencia artificial , evalua el titulo y la coloca como valida</td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad | Aprobación manual de solicitud por administrador |
|---------------|--------------------------------------------------|
<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Modulo</th>
<th>Requeirimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ..................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Aprobación exitosa de solicitud por administrador</td><td>Gestion de usuarios y roles </td><td>RF-05</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como administrador<br>- Solicitud en estado pendiente o rechazado"</td><td>"Email: admin2@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Ir al header y ir al icono graficos y reportes<br>8. ir hazta Usuarios con aplicación pendiente<br>9. Hacer click sobre un usuario y revisar los datos que mando.<br>10. Hacer clic en “Aprobar”<br>"</td><td>Se cambia el estado a aprobada y notifica al solicitante.</td><td>Al aceptar una solicitud se actualiza  el estado de su solicitud y se le notifica al usuario enviandolo a su correo</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Intento de aprobar una solicitud ya aprobada</td><td>Gestion de usuarios y roles </td><td>RF-05</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como administrador<br>- Solicitud en estado pendiente o rechazado"</td><td>"Email: admin2@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Ir al header y ir al icono graficos y reportes<br>8. ir hazta Usuarios con aplicación pendiente<br>9. Hacer click sobre un usuario y revisar los datos que mando.<br>10. Intenta aprobar nuevamente<br>"</td><td>Se indica que la solicitud ya está aprobada y no permite duplicidad.</td><td>No permite que se vuelva a darle aprobado</td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Usuario sin permisos intenta aprobar</td><td>Gestion de usuarios y roles </td><td>RF-05</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como lector<br>- Solicitud en estado pendiente o rechazado"</td><td>"
Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Intenta aprobar una solicitud<br>"</td><td>El sistema muestra error de autorización “No tiene permisos”.</td><td>el usuario no puede aprobar ninguna solicitud porque no es administrador</td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Verificar notificación al solicitante tras aprobación</td><td>Gestion de usuarios y roles </td><td>RF-05</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como administrador<br>- Solicitud en estado pendiente o rechazado"</td><td>"Email: admin2@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Ir al header y ir al icono graficos y reportes<br>8. ir hazta Usuarios con aplicación pendiente<br>9. Hacer click sobre un usuario y revisar los datos que mando.<br>10. Hacer clic en “Aprobar”<br>"</td><td>El solicitante recibe notificación de aprobación a su gmail.</td><td>El usuario recibe el aviso a su gmail</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Verificar que el usuario con una solicitud aprobada pueda crear su canal</td><td>Gestion de usuarios y roles </td><td>RF-05</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario registrado como periodista<br>"</td><td>"
Email: pepito@gmail.com<br>Password: Gaston123!"</td><td>"1. Ingresar al link de la aplicacion<br>2. En el home page dirigirse al header y buscar un boton circular para registrarse o loguearse<br>3. En la pagina dirigirse al boton ""log in""<br>4. Se mostrara el formulario de registro<br>5. Ingresar los datos de entrada<br>6. Clickear el boton de ""Iniciar Sesion""<br>7. Intentar crear un canal como periodista<br>"</td><td>Se le permite crear un nuevo canal</td><td>El periodista puede crear su canal</td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad | Creación de canales de periodistas |
|---------------|--------------------------------------------------|

<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requeirimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ............................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Verificar creación de canal válido por periodista aprobado</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal : Canal Tecnología<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>Canal creado correctamente, el periodista vera su canal creado</td><td>Una vez, creado su canal el periodista puede ver su canal</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Validar que no permite crear un canal sin nombre</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal : (vacio)<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>Se muestra mensaje de error: “El nombre del canal es obligatorio”</td><td>No permite crear el canal, si no escribo ningun nombvre </td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Validar que no se permita crear canal sin descripción</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal : Noticias de innovación<br>
  Descripcion : (vacio)<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>Mensaje de error indicando campo obligatorio</td><td>No permite crear el canal, si no escribo ninguna descripcion </td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Verificar límite de caracteres en el nombre del canal</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal : Noticias de innovación en el periodismo de todo el mundo y el universo<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>Se rechaza el nombre y muestra mensaje de validación</td><td>Se le indica al usuario que el nombre es muy largo</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Validar que un lector no pueda crear un canal</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como lector"</td><td>"
  Nombre del canal :  el periodismo<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>El sistema bloquea la acción y muestra mensaje: “No tienes permisos para crear un canal”</td><td>No le permite crear ningun canal</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Verificar restricción de caracteres inválidos en el nombre</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal :  el """"""""@@2<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal"""</td><td>Se rechaza el nombre y muestra mensaje de validación</td><td>Se le indica al usuario que el nombre es solo letras</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Confirmar que los datos del canal se almacenan correctamente en la BD</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal :  el periodismo<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal""<br>
11. Consultar tabla de canales en BD"</td><td>El canal aparece registrado con todos sus datos correctos y con ID único</td><td>El canal se puede ver en la base de datos</td><td>Pass</td></tr>

<tr><td>TC-8</td><td>Validar que el canal quede vinculado al periodista que lo crea</td><td>Canales de periodistas</td><td>RF-07</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado y aprobado como periodista"</td><td>"
  Nombre del canal :  el periodismo<br>
  Descripcion : Noticias de innovación<br>
 Especialidades: ""Opinion"",""Interpretativo""<br>
  Imagen del canal: Subir una imagen de la computadora"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al panel de periodista<br>
8. Seleccionar opción ""Crear canal""<br>
9. Colocar los datos de entrada<br>
10. click en ""Crear canal""<br>
11. Consultar tabla de canales en BD y el del periodista"</td><td>El canal aparece vinculado al perfil del periodista creador</td><td>Si se ve la relacion del canal al periodista que lo creo en la base de datos</td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad |Seguimiento de canales de periodistas por usuarios |
|---------------|--------------------------------------------------|

<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos ............................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Validar que un usuario pueda seguir un canal correctamente</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado"</td><td>Simplemente seleccionar un Canal</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7.Ingresar al detalle de un canal<br>
8. Hacer clic en el botón Seguir<br>
9. Verificar en BD si el usuario aparece como seguidor"</td><td>El botón cambia a Siguiendo y en BD el usuario aparece en la tabla de seguidores del canal</td><td>El usuario ahora puede ver entre los canales que sigue al canal que selecciono y tambien aparece en la base de datos</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Validar que un usuario pueda dejar de seguir un canal correctamente</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado"</td><td>Simplemente seleccionar un Canal</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al canal que ya está siguiendo<br>
8. Hacer clic en el botón Dejar de seguir<br>
9. Verificar en BD si ya no está en la lista de seguidores"</td><td>El botón cambia a Seguir y en BD se elimina el registro de seguidor</td><td>El usuario deja de ver el canal en su panel de canales seguidos y en la base de datos se elimino su relacion</td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Validar que no se pueda seguir un canal inexistente</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado"</td><td>Simplemente seleccionar un Canal que no existe</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Llamar a la acción de seguir canal con ID inexistente"</td><td>Aparece mensaje de error "Canal no encontrado"</td><td>No permite seguir ningun canal que no exista</td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Validar que un usuario no pueda seguir el mismo canal dos veces</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado"</td><td>Simplemente seleccionar un Canal que ya este siguiendo</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ingresar al canal que ya está siguiendo<br>
8. Intentar seguir nuevamente el mismo canal"</td><td>No permite duplicidad, el registro en BD sigue siendo único y la UI no cambia</td><td>No le permite volver a seguir al mismo canal que ya esta siguiendo</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Validar que se muestren correctamente los canales que sigue el usuario</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario autenticado"</td><td>El usuario ya tiene que seguir dos canales almenos</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7. Ir a la sección Mis canales seguidos<br>
8.Revisar en la lista de UI y en BD"</td><td>Se listan exactamente los mismos canales que aparecen en BD como seguidos por el usuario</td><td>Aparece solo los canales que esta siguiendo el usuario</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Validar que no se pueda seguir un canal sin estar autenticado</td><td>Canales de periodistas</td><td>RF-08</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Usuario no autenticado"</td><td>Simplemente seleccionar un Canal </td><td>"1. Ingresar al link de la aplicación<br>
2.Acceder al perfil del canal sin login<br>
3. Ingresar a un canal<br>
4. Intentar hacer clic en “Seguir”<br>
5. Verificar respuesta del sistema"</td><td>Se le muestra al usuario que primero debe registrarse en al aplicacion</td><td>Se puede ver el mensaje que necesito hacer primero el log in en la aplicacion </td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad |Creación de noticias por periodistas |
|---------------|--------------------------------------------------|
<table>
<colgroup>
  <col style="width:4%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:12%">
  <col style="width:36%"> <!-- PASOS más ancho -->
  <col style="width:8%">
  <col style="width:8%">
  <col style="width:4%">
</colgroup>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th>Pasos .........................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr><td>TC-1</td><td>Validar creación de noticia con todos los campos obligatorios</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región<br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Clickear el botón de ""Iniciar Sesion""<br>
6.Ingresar al canal de periodista<br>
7. ir a la seccion crear noticia<br>
8. Crear noticia con datos de entrada.<br>
9. Publicar la noticia."</td><td>La noticia aparece publicada en el canal, visible para usuarios seguidores.</td><td>La noticia esta en el canal del periodista</td><td>Pass</td></tr>

<tr><td>TC-2</td><td>Validar que no se permita crear noticia sin título</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: vacio<br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Clickear el botón de ""Iniciar Sesion""<br>
6.Ingresar al canal de periodista<br>
7. ir a la seccion crear noticia<br>
8. Crear noticia con datos de entrada.<br>
9. Publicar la noticia."</td><td>Se muestra mensaje de error indicando que el título es obligatorio. La noticia no se guarda.</td><td>El periodista no puede publicar la noticia porque le falta un campo valido</td><td>Pass</td></tr>

<tr><td>TC-3</td><td>Validar que no se permita crear noticia sin contenido</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región<br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido: vacio<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Clickear el botón de ""Iniciar Sesion""<br>
6.Ingresar al canal de periodista<br>
7. ir a la seccion crear noticia<br>
8. Crear noticia con datos de entrada.<br>
9. Publicar la noticia."</td><td>Se muestra mensaje de error indicando que el contenido es obligatorio. La noticia no se guarda.</td><td>El periodista no puede publicar la noticia porque le falta un campo valido</td><td>Pass</td></tr>

<tr><td>TC-4</td><td>Validar persistencia de la noticia en base de datos</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región<br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Clickear el botón de ""Iniciar Sesion""<br>
6.Ingresar al canal de periodista<br>
7. ir a la seccion crear noticia<br>
8. Crear noticia con datos de entrada.<br>
9. Publicar la noticia."</td><td>Los campos de la noticia se almacenan correctamente en la tabla de noticias.</td><td>Si se guarda correctamente en la base de datos la noticia</td><td>Pass</td></tr>

<tr><td>TC-5</td><td>Validar restricción de longitud máxima en el título</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región de toda bolivia por que si no lo calculamos no lo sabremos<br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7.Ingresar al canal de periodista<br>
8. ir a la seccion crear noticia<br>
9. Crear noticia con datos de entrada.<br>
10. Publicar la noticia."</td><td>El sistema rechaza la creación y muestra un mensaje de error de validación</td><td>Se le indica al periodista que hay un limite de caracteres</td><td>Pass</td></tr>

<tr><td>TC-6</td><td>Validar que la noticia creada se indexe correctamente en el servicio de ElasticSearch</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región <br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2025-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7.Ingresar al canal de periodista<br>
8. ir a la seccion crear noticia<br>
9. Crear noticia con datos de entrada.<br>
10. Publicar la noticia.<br>
11. ealizar una búsqueda en ElasticSearch por título o contenido de la noticia"</td><td>La noticia se indexa exitosamente en ElasticSearch y puede recuperarse en búsquedas</td><td>Por medio de ElasticSearch si se encuentra ala noticia acabada de publicar</td><td>Pass</td></tr>

<tr><td>TC-7</td><td>Validar que una noticia con fecha futura no aparezca publicada</td><td>Publicación de noticias</td><td>RF-09</td><td>"- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>- Periodista autenticado y con un canal existente"</td><td>"  Titulo: Crisis ambiental en la región <br>
  Descripcion corta: Crisis ambiental en la región<br>
  Contenido:El río principal muestra altos niveles de contaminación...<br>
  Fecha de publicacion: ""2026-03-21"",<br>
  Imagen de la noticia: Imagen png o jpg<br>
  Categoria: Social"</td><td>"1. Ingresar al link de la aplicación<br>
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>
3. En la pagina dirigirse al botón ""log in""<br>
4. Se mostrará el formulario de registro<br>
5. Ingresar los datos de entrada<br>
6. Clickear el botón de ""Iniciar Sesion""<br>
7.Ingresar al canal de periodista<br>
8. ir a la seccion crear noticia<br>
9. Crear noticia con datos de entrada.<br>
10. Publicar la noticia.<br>
11. ealizar una búsqueda en ElasticSearch por título o contenido de la noticia"</td><td>Se le indica que la noticia no puede ser publicada mas alla de la fecha actual</td><td>Se le muestra el error al periodista</td><td>Pass</td></tr>

</tbody>
</table>

| Funcionalidad | Validación ética de noticias con IA |
|---------------|--------------------------------------------------|

<table>
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th style="width:120%">Pasos ..........................................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr>
<td>TC-1</td>
<td>Validar que una noticia cumpla criterios éticos y sea aprobada por la IA</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente
-Noticia lista para al publicacion "</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: Noticia con lenguaje ofensivo
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>La IA aprueba la noticia sin observaciones</td>
<td>El agente de inteligencia artificial deja publicar la noticia sin ninguna observacion </td>
<td>Pass</td>
</tr>

<tr>
<td>TC-2</td>
<td>Validar que la IA rechace noticia con insultos o lenguaje discriminatorio</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente
-Noticia lista para al publicacion "</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: Noticia con lenguaje ofensivo
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>La IA rechaza la noticia e informa las razones éticas del rechazo</td>
<td>El periodista ve las normativas que incumplio su noticia y las razones</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-3</td>
<td>Validar que la IA detecte sesgo político en una noticia</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente
-Noticia lista para al publicacion "</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: Noticia con inclinación política evidente
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>La IA marca la noticia como sesgada y solicita correcciones</td>
<td>El periodista ve las normativas que incumplio su noticia y las razones</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-4</td>
<td>Validar que la IA no procese noticias vacías</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente
-Noticia lista para al publicacion "</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: vacio
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>La IA rechaza la noticia y el sistema muestra error de falta de contenido</td>
<td>Se le informa al periodista que el contenido esta vacio</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-5</td>
<td>Verificar que al rechazar una noticia, se notifique automáticamente al periodista con las razones.</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente"</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: Noticia con normativas incumplidas
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>El periodista recibe un mensaje con la justificación del rechazo.</td>
<td>El periodista ve las normativas que incumplio su noticia y las razones</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-6</td>
<td>Noticia con múltiples incumplimientos se guarda con estado "Rejected"</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente"</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido: Noticia con normativas incumplidas
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>La noticia se registra en la base de datos con estado Rejected.</td>
<td>La noticia es guardada en la base de datos pero como estado Rejected</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-7</td>
<td>Verificar que solo se muestren en la aplicación las noticias con estado "approved" después de la validación de la IA.</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente"</td>
<td>"  Titulo: Crisis ambiental en la región
  Descripcion corta: Crisis ambiental en la región
  Contenido:El río principal muestra altos niveles de contaminación...
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Crear noticia con contenido válido y objetivo
11. Enviar noticia al servicio de validación ética con IA
12. Revisar el resultado de la validación"</td>
<td>"El usuario solo ve noticias con estado approved.
Noticias en estado pending o rejected no deben mostrarse en la aplicación. "</td>
<td>El usuario solo ve noticias aprobadas por la IA</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-8</td>
<td>Validación de recomendaciones éticas por violación de derechos humanos</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente"</td>
<td>"  Titulo: Noticia que informa sobre represión violenta contra manifestantes.
  Descripcion corta: Crisis ambiental en la región
  Contenido:El río principal muestra altos niveles de contaminación...
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Cargar noticia en el sistema.
11. IA analiza el contenido y detecta la violación ética.
12 IA genera lista de recomendaciones."</td>
<td>La IA debe recomendar como mejorar la noticia acorde con  las eticas que este no cumplio</td>
<td>El periodista ve las recomendaciones de como mejorar la noticia</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-9</td>
<td>Validación de recomendaciones éticas por manipulación de información</td>
<td>Publicación de noticias</td>
<td>RF-10</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Periodista autenticado y con un canal existente"</td>
<td>"  Titulo: Noticia con información comprobada como falsa o sesgada.
  Descripcion corta: Crisis ambiental en la región
  Contenido:El río principal muestra altos niveles de contaminación...
  Fecha de publicacion: ""2025-03-21"",
  Imagen de la noticia: Imagen png o jpg
  Categoria: Social"</td>
<td style="width:120%">"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Ingresar al canal de periodista
8. ir a la seccion crear noticia
9. Crear noticia con datos de entrada.
10. Cargar noticia en el sistema.
11. IA analiza el contenido y detecta la violación ética.
12 IA genera lista de recomendaciones."</td>
<td>La IA debe identificar y recomendar como mejorar la noticia acorde con  las eticas que este no cumplio</td>
<td>El periodista ve las recomendaciones de como mejorar la noticia para que no sea falsa</td>
<td>Pass</td>
</tr>

</tbody>
</table>

| Funcionalidad | Registro de vistas de publicaciones |
|---------------|--------------------------------------------------|

<table border="1" style="border-collapse: collapse; width: 100%;">
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th style="width: 1200px;">Pasos ..........................................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr>
<td>TC-1</td>
<td>Validar que una vista de publicación se registre correctamente</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Usuario accede a la publicación de una noticia desde la aplicación.
8. Se detecta la visualización.
9. Verificar en la base de datos el registro de la vista."</td>
<td>Se genera un registro en la BD indicando UsuarioID, PublicacionID y fecha/hora de la vista.</td>
<td>El contador de la visita es aumentado en la noticia</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-2</td>
<td>Validar que no se registre vistas de usuarios no autenticados.</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario no autenticado"</td>
<td>"ID de publicación 
"</td>
<td>"1. Ingresar al link de la aplicación
2. Visitar una noticia
"</td>
<td>La vista no se registra</td>
<td>La visita no se guarda en la base de datos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-3</td>
<td>Validar que múltiples vistas de la misma publicación por un usuario se registren correctamente</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario no autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Usuario accede a la publicación de una noticia desde la aplicación.
8. Se detecta la visualización.
9. Verificar en la base de datos el registro de la vista."</td>
<td>Se crean tres registros distintos con fecha y hora correspondientes.</td>
<td>El contador de la visita es aumentado en la noticia y se guarda en la base de datos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-4</td>
<td>Validar que múltiples usuarios accediendo al mismo tiempo se registren correctamente</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario no autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Usuario accede a la publicación de una noticia desde la aplicación.
8. Se detecta la visualización.
9. Verificar en la base de datos el registro de la vista."</td>
<td>Cada vista se registra correctamente sin pérdida de datos.</td>
<td>El contador de la visita es aumentado en la noticia y se guarda en la base de datos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-5</td>
<td>Validar que no se registre una vista en una publicación eliminada</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.Usuario accede a la publicación de una noticia desde la aplicación.
8. Se detecta la visualización.
9. Verificar en la base de datos el registro de la vista."</td>
<td>La vista no se registra; se muestra mensaje de error</td>
<td>Se le muestra al usuario que la noticia no se encuentra</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-6</td>
<td>Validar que un usuario que visualiza desde distintos dispositivos se registre correctamente</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Clickear el botón de ""Iniciar Sesion""
6.Usuario accede a la publicación de una noticia desde la aplicación.
7. Se detecta la visualización.
8. Verificar en la base de datos el registro de la vista."</td>
<td>Se crean registros separados por cada dispositivo con fecha y hora correspondiente.</td>
<td>El contador de la visita es aumentado en la noticia y se guarda en la base de datos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-7</td>
<td>Validar que las publicaciones recién creadas puedan registrar vistas inmediatamente</td>
<td>Publicación de noticias</td>
<td>RF-11</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"ID de publicación 
ID del usuario "</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Clickear el botón de ""Iniciar Sesion""
6.Usuario accede a la publicación de una noticia desde la aplicación.
7. Se detecta la visualización.
8. Verificar en la base de datos el registro de la vista."</td>
<td>La vista se registra correctamente en la base de datos con fecha/hora actual.</td>
<td>El contador de la visita es aumentado en la noticia y se guarda en la base de datos</td>
<td>Pass</td>
</tr>

</tbody>
</table>

| Funcionalidad | Recomendaciones personalizadas de noticias con IA |
|---------------|--------------------------------------------------|

<table border="1" style="border-collapse: collapse; width: 100%;">
<thead>
<tr>
<th>ID</th>
<th>Nombre</th>
<th>Módulo</th>
<th>Requerimiento Funcional</th>
<th>Precondiciones</th>
<th>Datos de entrada</th>
<th style="width: 1200px;">Pasos .....................................................................</th>
<th>Resultado esperado</th>
<th>Resultado obtenido</th>
<th>Estado</th>
</tr>
</thead>
<tbody>

<tr>
<td>TC-1</td>
<td>Validar que la IA recomiende noticias según el historial de búsquedas y visitas</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>La lista de noticias recomendadas corresponde a los intereses mostrados en el historial.</td>
<td>El lector ve sus recomendaciones en el home page</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-2</td>
<td>Validar recomendaciones para un usuario sin historial</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>La IA muestra noticias generales o populares hasta que haya historial suficiente para personalización.</td>
<td>El lector ve las noticias mas populares hazta visitar noticias o tener un historial de noticias</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-3</td>
<td>Validar que la IA priorice recomendaciones según noticias favoritas del usuario</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>>70% de noticias recomendadas corresponden a las noticias favoritas.</td>
<td>El lector ve sus recomendaciones en el home page deacuerdo a sus gustos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-4</td>
<td>Validar que la IA adapte recomendaciones cuando el usuario cambia sus intereses</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Cambia su historias de busqueda y de visitas
9. Mostrar recomendaciones personalizadas."</td>
<td>La IA incorpora las nuevas preferencias y prioriza noticias deacuerso a sus intereces</td>
<td>El lector ve sus recomendaciones en el home page deacuerdo a sus nuevos gustos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-5</td>
<td>Validar que la IA no recomiende noticias que el usuario ya haya leído</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>Ninguna de las noticias previamente vistas aparece en las recomendaciones.</td>
<td>El lector ve sus recomendaciones en el home page deacuerdo a sus gustos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-6</td>
<td>Validar que la IA no recomiende noticias eliminadas</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas.
9. Verificar que las noticias eliminadas no aparecen en la lista recomendada."</td>
<td>Noticias eliminadas son excluidas automáticamente de las recomendaciones.</td>
<td>El lector ve sus recomendaciones en el home page deacuerdo a sus gustos , no recibe ninguna noticia eliminada como recomendacion</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-7</td>
<td>Validar comportamiento de la aplicación cuando la IA de recomendaciones falla</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas.
9. Detectar fallo del servicio de IA."</td>
<td>La aplicación muestra recomendaciones generales</td>
<td>El lector ve noticias generales de las mas visitadas , mientras recibe nuevas recomendaciones</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-8</td>
<td>Validar que las recomendaciones generadas por IA se guarden correctamente en la base de datos</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8.La IA genera recomendaciones personalizadas para el usuario.
9. Guardar la lista de recomendaciones en la base de datos.
10. Verificar registros en la tabla de recomendaciones."</td>
<td>Las recomendaciones se almacenan correctamente con UsuarioID, IDs de noticias recomendadas y fecha/hora.</td>
<td>Las secomendaciones se gaurda en la abse de datos  relacionado al usuario</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-9</td>
<td>Validar que el backend entregue las recomendaciones almacenadas en la base de datos al front-end</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8.El backend consulta la base de datos y recupera las recomendaciones correspondientes.
9. Mostrar la lista de recomendaciones en el front-end."</td>
<td>El usuario ve las recomendaciones correctas basadas en lo almacenado en la base de datos, sin necesidad de recalcular con IA en tiempo real.</td>
<td>El lector ve sus recomendaciones en el home page deacuerdo a sus gustos</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-10</td>
<td>Validar cantidad mínima de recomendaciones</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>Se muestra al menos 10 noticias recomendadas.</td>
<td>El lector ve como minimo 10 recomendaciones de noticias</td>
<td>Pass</td>
</tr>

<tr>
<td>TC-11</td>
<td>Validar que no muestre menos de 10 recomendaciones</td>
<td>Recomendaciones y búsqueda de noticias</td>
<td>RF-12</td>
<td>"- Tener el link a la aplicación
- Estar registrado a la aplicación
- Usuario autenticado"</td>
<td>"Email: gaston@gmail.com
Password: Gaston123!"</td>
<td>"1. Ingresar al link de la aplicación
2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse
3. En la pagina dirigirse al botón ""log in""
4. Se mostrará el formulario de registro
5. Ingresar los datos de entrada
6. Clickear el botón de ""Iniciar Sesion""
7.La IA analiza el historial de noticias visitadas por el usuario.
8. Mostrar recomendaciones personalizadas."</td>
<td>Las recomendaciones nunca debe mostrar menos de 10 recomendaciones.</td>
<td>El lector ve siempre 10 recomendaciones , aunque no todas se relacionan asus gustos pero ve 10</td>
<td>Pass</td>
</tr>

</tbody>
</table>

| Funcionalidad | Búsqueda inteligente de noticias |
|---------------|----------------------------------|

| ID   | Nombre | Módulo | Requerimiento Funcional | Precondiciones | Datos de entrada | Pasos ....................................................... | Resultado esperado | Resultado obtenido | Estado |
|------|--------|--------|--------------------------|----------------|------------------|-------|-------------------|-------------------|--------|
| TC-1 | Validar que la búsqueda devuelva noticias que contengan la palabra clave exacta | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra clave = "Elecciones" | 1. Ingresar al link de la aplicación <br> 2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br> 3. En la pagina dirigirse al botón "log in" <br> 4. Se mostrará el formulario de registro <br> 5. Clickear el botón de "Iniciar Sesion" <br> 6. Ingresar la palabra clave en el buscador <br> 7. Ejecutar búsqueda <br> 8. Revisar resultados | Todas las noticias que contienen la palabra "Elecciones" aparecen en los resultados | El lector ve las noticias de la búsqueda que realizó | Pass |
| TC-2 | Validar que la búsqueda devuelva noticias que contengan la frase completa | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Frase = "Primer debate presidencial" | 1. Ingresar al link <br> 2. Ir al login <br> 3. Iniciar sesión <br> 4. Ingresar la frase <br> 5. Ejecutar búsqueda <br> 6. Revisar resultados | Noticias que contengan exactamente la frase aparecen | El lector ve las noticias de la búsqueda | Pass |
| TC-3 | Validar que la búsqueda sugiera resultados correctos ante errores ortográficos | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra mal escrita = "Elccions" | 1. Ingresar al sistema <br> 2. Buscar palabra <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | La búsqueda devuelve resultados correctos ("Elecciones") | El lector ve resultados corregidos | Pass |
| TC-4 | Validar que la búsqueda ordene resultados por relevancia | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra clave = "Economía" | 1. Ingresar al sistema <br> 2. Buscar palabra <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Noticias más relevantes aparecen primero | Resultados ordenados por relevancia | Pass |
| TC-5 | Validar que la búsqueda sea insensible a mayúsculas y minúsculas | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra clave = "eLeCcioNeS" | 1. Ingresar <br> 2. Buscar palabra <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Resultados sin importar mayúsculas/minúsculas | Funciona correctamente | Pass |
| TC-6 | Validar que la búsqueda considere sinónimos | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra clave = "Automóvil" | 1. Ingresar <br> 2. Buscar palabra <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Incluye sinónimos como "Coche" o "Vehículo" | Resultados incluyen sinónimos | Passed After fix |
| TC-7 | Validar comportamiento cuando no hay coincidencias | Recomendaciones y búsqueda de noticias | RF-13 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Palabra clave = "XYZInexistente" | 1. Ingresar <br> 2. Buscar palabra <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Muestra mensaje "No se encontraron noticias" | Mensaje mostrado correctamente | Pass |

| Funcionalidad | Filtrado de noticias y canales por categorías o especialidades |
|---------------|----------------------------------|

| ID   | Nombre | Módulo | Requerimiento Funcional | Precondiciones | Datos de entrada | Pasos .................................................... | Resultado esperado | Resultado obtenido | Estado |
|------|--------|--------|--------------------------|----------------|------------------|-------|-------------------|-------------------|--------|
| TC-1 | Validar filtrado por una categoría específica | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Categoría = "Deportes" | 1. Ingresar al link de la aplicación <br> 2. En el home page dirigirse al header y buscar un botón para seleccionar la categoría <br> 3. Seleccionar la categoría "Deportes" <br> 4. Ejecutar la búsqueda <br> 5. Revisar resultados | Se muestran solo noticias y canales pertenecientes a "Deportes" | El lector ve solo noticias de deportes | Pass |
| TC-2 | Validar comportamiento cuando no existen noticias en la categoría seleccionada | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Categoría = "Política" | 1. Ingresar al sistema <br> 2. Seleccionar categoría <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | No se muestran resultados y aparece mensaje "No se encontraron resultados" | Se indica que no hay noticias en esa categoría | Pass |
| TC-3 | Validar limpieza del filtro de categorías | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Categoría = "Deportes", luego limpiar filtro | 1. Ingresar <br> 2. Seleccionar categoría <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados <br> 5. Limpiar filtro <br> 6. Volver al home | Se muestran nuevamente todas las noticias sin filtro | El lector ve todas las noticias sin filtrado | Pass |
| TC-4 | Validar filtrado de canales por especialidad única | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Especialidad = "Opinion" | 1. Ingresar <br> 2. Seleccionar especialidad <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Solo se muestran canales de la especialidad seleccionada | El lector ve canales de tipo Opinion | Pass |
| TC-5 | Validar comportamiento cuando se selecciona una especialidad inexistente | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Especialidad = "Comida" | 1. Ingresar <br> 2. Seleccionar especialidad <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | No se muestran resultados y aparece mensaje "No se encontraron canales" | Se muestra mensaje de especialidad inexistente | Pass |
| TC-6 | Validar que se mantenga el filtro aplicado tras actualizar la página | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Especialidad = "Opinion" | 1. Ingresar <br> 2. Seleccionar especialidad <br> 3. Ejecutar búsqueda <br> 4. Actualizar página <br> 5. Revisar resultados | El filtro se mantiene activo tras recargar | El lector sigue viendo resultados filtrados | Pass |
| TC-7 | Validar filtrado por especialidad mostrando noticias relacionadas y top de noticias populares | Recomendaciones y búsqueda de noticias | RF-14 | Tener el link a la aplicación <br> Estar registrado a la aplicación | Especialidad = "Tecnología" | 1. Ingresar <br> 2. Seleccionar especialidad <br> 3. Ejecutar búsqueda <br> 4. Revisar resultados | Se muestran noticias de "Tecnología" y adicionalmente un bloque de noticias populares | El lector ve noticias filtradas y top de populares | Pass |


| Funcionalidad | Visualización de metricas de comentarios con ayuda de IA |
|---------------|----------------------------------------------------------|


## Funcionalidad: Métricas y análisis

| ID | Nombre | Módulo | Requerimiento Funcional | Precondiciones | Datos de entrada | Pasos ..................................................... | Resultado esperado | Resultado obtenido | Estado |
|----|--------|--------|--------------------------|----------------|------------------|-------|-------------------|-------------------|--------|
| TC-1 | Validar generación de métricas básicas de comentarios | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | El sistema muestra métricas como número total de comentarios y porcentaje de noticias mas solicitadas | El periodista ve las metricas generadas con l aIA en base al post de comentarios | Pass |
| TC-2 | Verificar análisis de sentimiento en comentarios | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | El agente de IA clasifica comentarios en positivo, negativo y neutro, mostrando | El agente de IA evalua cada comenatrio e identifica si el comentario suena positivo o no | Pass |
| TC-3 | Validar detección de tendencias en comentarios | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | La IA detecta “servicio” como palabra frecuente y la resalta en la nube de palabras/tendencias. | El agente de IA evalua reconoce palabras repetidas y se le muestra al periodista | Pass |
| TC-4 | Verificar visualización de métricas por canal de noticias | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | Solo se muestran métricas de Canal A (cantidad, sentimiento, tendencias). | El periodista ce las metricas solo de su canal y no de otros canales | Pass |
| TC-5 | Validar precisión de métricas cuando hay spam o comentarios irrelevantes | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | El sistema calcula las métricas únicamente con los  comentarios válidos que ayuden al canal. | Se muestra en las metricas un porcentaje de otros señalando que hay un porcentaje de comentarios sin importancia | Pass |
| TC-6 | Verificar que la IA genera un análisis de métricas dirigido al periodista | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | El periodista recibe un resumen analítico generado por la IA que interpreta las métricas de comentarios y sugiere acciones relevantes. | El periodista ve un analicis de las metricas generadas por el agente de IA | Pass |
| TC-7 | Detección de temas recurrentes en comentarios | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | La IA genera una lista de los principales temas recurrentes en los comentarios, ordenados por frecuencia. | El periodista ve las metricas generadas con l aIA en base al post de comentarios | Pass |
| TC-8 | Recomendaciones de mejora en la redacción | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | Conjunto de 20 comentarios en posts | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | La IA ofrece recomendaciones sobre estilo, claridad o enfoque de la redacción, fundamentadas en patrones de feedback de los usuarios. | El periodista ve un analicis de las metricas generadas por el agente de IA y le da un feedback  en base a los comentarios de los lectores | Pass |
| TC-9 | Verificar que genera las métricas de las noticias más visitadas por los lectores. | Métricas y análisis | RF-15 | "- Tener el link a la aplicación <br>- Estar registrado a la aplicación <br>- Tener el rol de periodista y tener un canal " | TEner visitas en las noticias del su canal | "1. Ingresar al link de la aplicación <br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse <br>3. En la pagina dirigirse al botón ""log in"" <br>4. Se mostrará el formulario de registro <br>5. Ingresar los datos de entrada <br>6. Clickear el botón de ""Iniciar Sesion"" <br>7.Ingresar al canal de periodista <br>8. ir a la seccion Metricas" | Se presenta un listado con las noticias más visitadas en porcentaje y categorias. | El periodista ve las noticias mas visitadas por sus categorias | Pass |

| Funcionalidad | Comentarios en canales de periodistas |
|---------------|----------------------------------------------------------|
| ID   | Nombre | Módulo | Requerimiento Funcional | Precondiciones | Datos de entrada | Pasos .......................................... | Resultado esperado | Resultado obtenido | Estado |
|------|--------|--------|--------------------------|----------------|------------------|-------|--------------------|--------------------|--------|
| TC-1 | Verificar que un usuario pueda publicar un comentario en el canal de un periodista. | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es uno de los mejores en noticias de politica y seguridad | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un comentario en el campo de texto.<br>9. Enviar el comentario." | El comentario se muestra en el canal inmediatamente con el nombre del usuario y la hora de publicación. | El usuario puede ver el comentario que publico | Pass |
| TC-2 | Verificar que los comentarios que contengan lenguaje ofensivo o prohibido sean bloqueados | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es muy tonto | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un comentario en el campo de texto.<br>9. Enviar el comentario." | El comentario no se publica y el usuario recibe una notificación indicando que el contenido fue bloqueado por moderación. | El comentario no es publicado y se le avisa al usuario del porque no fue comentado | Pass |
| TC-3 | Validar que un periodista pueda responder a un comentario dentro de su canal. | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es uno de los mejores en noticias de politica y seguridad | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un comentario en el campo de texto.<br>9. Enviar el comentario." | La respuesta se muestra como una réplica al comentario inicial, con el nombre del periodista. | El comentario es publicado y los lectores lo pueden ver | Pass |
| TC-4 | Verificar que los comentarios dentro de un canal se muestren en orden cronológico. | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es uno de los mejores en noticias de politica y seguridad | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un comentario en el campo de texto.<br>9. Enviar el comentario." | Los comentarios deben mostrarse del más reciente al más antiguo | Los comentarios s emuestran en orden | Pass |
| TC-5 | Validar que el periodista pueda eliminar comentarios en su canal. | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es uno de los mejores en noticias de politica y seguridad | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un comentario en el campo de texto.<br>9. Enviar el comentario." | El comentario desaparece del canal y no es visible para otros usuarios. | El comentario es eliminado | Pass |
| TC-6 | Verificar la Publicación de subcomentario en un comentario existente | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Texto del subcomentario: "Estoy de acuerdo con tu punto" | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Ubicar un comentario existente.<br>9. Escribir un subcomentario en el campo de respuesta.<br>10. Enviar subcomentario." | El subcomentario se muestra anidado bajo el comentario original con el nombre del usuario y hora de publicación. | El subcomentario es publicado y visible | Pass |
| TC-7 | Verificar la respuesta a subcomentario (anidación de 2 niveles) | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Texto: "Gracias por la aclaración" | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Ubicar un comentario existente.<br>9. Escribir un subcomentario en el campo de respuesta.<br>10. Enviar subcomentario." | La respuesta se anida correctamente debajo del subcomentario, manteniendo la jerarquía de conversación. | El subcomentario es publicado y visible | Pass |
| TC-8 | Verificar que los subcomentarios que contengan lenguaje ofensivo o prohibido sean bloqueados | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Comentario = Este canal es muy tonto | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un subcomentarios en el campo de texto.<br>9. Enviar el subcomentarios." | El subcomentarios no se publica y el usuario recibe una notificación indicando que el contenido fue bloqueado por moderación. | El subcomentarios no es publicado y se le avisa al usuario del porque no fue comentado | Pass |
| TC-9 | Visualización de subcomentarios en orden cronológico | Comentarios en noticias | RF-16 | "- Tener el link a la aplicación<br>- Estar registrado a la aplicación<br>" | Texto: "Gracias por la aclaración" | "1. Ingresar al link de la aplicación<br>2. En el home page dirigirse al header y buscar un botón circular para registrarse o loguearse<br>3. En la pagina dirigirse al botón ""log in""<br>4. Se mostrará el formulario de registro<br>5. Clickear el botón de ""Iniciar Sesion""<br>6.Ingresar al canal de periodista<br>7. ir a la seccion de Post de comentarios<br>8. Escribir un subcomentarios en el campo de texto.<br>9. Enviar el subcomentarios." | Los subcomentarios se muestran en orden cronológico correcto | Los sub comentarios se ven en orden cronologico de los mas nuevos a los ams antiguos | Pass |


