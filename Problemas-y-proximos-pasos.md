[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Problemas y próximos pasos

# 🐞 Problemas conocidos

> [!NOTE]
> Estos son los puntos identificados como mejorables en la versión actual (MVP).

- 💳 El checkout (<mark>/pagar/:id</mark>) llama al endpoint <mark>PATCH /pagos/{id}/pagar</mark> del backend y el pago queda como completado, pero los datos de la tarjeta son de prueba: no se cobra nada ni hay pasarela de pago real.
- 🔑 La autenticación es Basic Auth: las credenciales viajan en cada petición.
- 🎨 Algunas vistas todavía tienen colores escritos a mano en el CSS en vez de usar las variables de la paleta (pendiente de <mark>refactorizar</mark>).
- 🎭 Los tests e2e todavía no cubren el panel de administración (sí lo cubren sus 60 tests unitarios y la comprobación manual).
- 🚫 Una cuenta bloqueada ve el mismo mensaje que con una contraseña incorrecta («Email o contraseña incorrectos, o tu cuenta está bloqueada.»), porque el backend responde igual en los dos casos.
- 👤 Solo existe un administrador, que se crea desde el backend con variables de entorno: no hay pantalla para crear más ni para cambiar su email.

# 🗺️ Próximos pasos

- 🔐 Implementar autenticación basada en JWT (actualmente Basic Auth)
- 🌐 Revisar la configuración de CORS tras la migración a JWT
- 💳 Conectar el checkout con una pasarela de pago real (por ejemplo Stripe en modo test)
- 🖼️ Guardar las fotos de perfil como archivos en un almacenamiento externo (ahora se envían reducidas a 300 px y se guardan como texto)
- 🎭 Añadir tests e2e del panel de administración
- 🚀 Desplegar frontend y backend

---
[🏠 Volver al índice](Home)