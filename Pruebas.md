# Pruebas

A continuación se muestran los `test cases` que se realizaron a la aplicación para su correcto funcionamiento.

## Inicio de sesión

* ### Si la cuenta/correo no existe existen

* * Si se intenta iniciar sesión y la cuenta/correo no existen, se mostrara un mensaje indicando que **El correo no se encuentra registrado**
![inicar_sesión_sin_cuenta_creada](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fseguridad%2Finicar_sesi%C3%B3n_sin_cuenta_creada.jpg?alt=media&token=5fdf2f1f-ee88-4fcb-a537-1dd0891b7d48)

* ### Creación de cuenta

* * Al momento de crear una cuenta se mandara un correo electrónico para confirmar el correo registrado.
![validación_correo](
![sesion_registrada](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fseguridad%2Fsesi%C3%B3n_registrada.jpg?alt=media&token=60af29ed-f6c6-4c7a-9c8f-9723dab09e8f)
![sesion_registrada](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fseguridad%2Fcorreo_confirmar_cuenta.jpg?alt=media&token=93d599b8-3475-4d35-ab18-1ffae0ff415f)


* ### Si la cuenta ya fue creada pero no se a confirmado por medio de correo electrónico

 * * La cuenta ya fue registrada pero si no se a confirmado el correo electrónico, entonces no se podrá iniciar sesión.
![sesión_sin_confirmar_correo](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fseguridad%2Fsesi%C3%B3n_sin_confirmar_correo.jpg?alt=media&token=f58a8651-edf8-4174-a6c7-2408172282f5)

* ### Si la cuenta fue bloqueada

* * Se mostrara un mensaje notificando si la cuenta fue bloqueada después de haber intentado ingresar poniendo la contraseña mas de 3 veces.
![cuenta_bloqueda](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Flogin_cuentaBloqueada.jpg?alt=media&token=18572b0f-4101-40b3-8e15-7b2c0714394b)


* ### Si la cuenta se encuentra bloqueada

* * Se mostrara un mensaje notificando si la cuenta fue bloqueada

![sesión_sin_confirmar_correo](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fseguridad%2Fsesi%C3%B3n_sin_confirmar_correo.jpg?alt=media&token=f58a8651-edf8-4174-a6c7-2408172282f5)

* ### Correo electrónico para reactivar la cuenta

 * * Se recibirá un correo electrónico pidiendo que se cambie la contraseña, esto siempre y cuando un **Administrador** la reactive nuevamente.
![correo_reactivación_cuenta](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fcorreo_reactivaci%C3%B3n_cuenta.jpg?alt=media&token=e7e3b89b-3864-4513-85b5-f22a36ac77ae)


## Acceso a usuarios en base a su Rol

* ### Sin cuenta registrada

* * Se mostrará la pagina con la pura vista de `home` sin la barra de opciones lateral.
![vista_home](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fhome_without_login.jpg?alt=media&token=7477ab39-f6d7-4aaf-b537-6b812cc0fe31)

* ### Con cuenta registrada, rol **User**

* * Se mostrará la pagina la barra de opciones lateral pero solo con los botones de `home`, `Analytics` y salir.
![inicar_sesión_con_cuenta_creada](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fvistas%20usuarios%2Fusuario%2Fhome.jpg?alt=media&token=8d70e554-e902-4c14-8045-a9aecf942133)

* ### Con cuenta registrada, rol **Administrator**

* * Se mostrará la pagina la barra de opciones lateral pero solo con los botones de `home`, `Analytics`, `ReactiveAccess` y salir.
![inicar_sesión_con_cuenta_admin](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fvistas%20usuarios%2Fadministrador%2Fadministrador.jpg?alt=media&token=cdcfe83e-a3e2-4244-80f1-aca8912ef350)


* ### Con cuenta registrada, rol **Owner**

* * Se mostrará la pagina la barra de opciones lateral pero solo con los botones de `home`, `Analytics`, `ReactiveAccess`, `RoleAccess` y salir.
![inicar_sesión_con_cuenta_owner](https://firebasestorage.googleapis.com/v0/b/gbm-challenge-ipc.appspot.com/o/Images%2Fvistas%20usuarios%2Fowner%2Fowner.jpg?alt=media&token=be4b2ec5-40f7-4546-80f8-bb328e611451)

