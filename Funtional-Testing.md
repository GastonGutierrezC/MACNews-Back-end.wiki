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

