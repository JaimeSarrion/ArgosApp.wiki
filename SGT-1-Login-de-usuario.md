### Descripción

Como médico quiero registrarme y logearme para poder entrar a páginas restringidas sólo para mi.
Incluir en la página de registro sólo los datos básicos: usuario, email y contraseña. El resto de datos del médico se introducirá en una página de actualización del perfil.

### COS - Condiciones de satisfacción

**Registro**

+ En el registro deberá pedirse: usuario, email, contraseña y ID

Nombre del campo | Descripción | Obligatorio | Criterios de aceptación | Especificación
--------------- | --------------- | --------------- | --------------- | ---------------
**Usuario** | Nombre de usuario escogido por el usuario|  Si | Debe ser único | Texto: máximo 20 caracteres
**Email** | Correo eléctronico del usuario | Si |  | Texto: máximo 20 caracteres
**Contraseña** | Contraseña del usuario | Si | | Texto: máximo 10 caracteres
**ID** | DNI del usuario | Si | Debe ser único | Texto: máximo  13 caracteres

**Login**

+ Si el login ya existe se deberá dar un mensaje de error.
+ En el login se pedirá el usuario y la contraseña. Si se introduce correctamente, se aparecerá un mensaje de bienvenida.
+ Una vez logeado se podrá acceder a páginas restringidas.
+ Si no se está logeado no debe de poder acceder a ninguna de las páginas.

### Relación con otras features

**Actualización del perfil**

Una futura página permitirá actualizar los datos anteriores, junto con otros datos del perfil del usuario: nombre, apellidos, fecha de nacimiento.

Nombre del campo | Descripción | Obligatorio | Criterios de aceptación | Especificación
--------------- | --------------- | --------------- | --------------- | ---------------
**Nombre** | Cadena con el nombre | No |  | Texto: máximo de 20 caracteres
**Apellidos** | Cadena con los apellidos | No |  | Texto: máximo 50 caracteres
**Fecha de nacimiento** | Fecha de nacimiento | No | No puede ser menor de 1900 | Formato Date

### Issues

- [x]  [**Crear proyecto, modelo de Médico**](https://github.com/JaimeSarrion/ArgosApp/issues/1)
- [x]  [**Crear acciones, vistas y métodos de servicio para el registro de un nuevo usuario**](https://github.com/JaimeSarrion/ArgosApp/issues/2)
- [x]  [**Login de usuarios registrados**](https://github.com/JaimeSarrion/ArgosApp/issues/3)
- [x] [**Autenticación**](https://github.com/JaimeSarrion/ArgosApp/issues/4)


