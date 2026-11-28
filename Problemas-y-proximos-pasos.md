[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Problemas y próximos pasos

# 🐞 Problemas conocidos

> [!NOTE]
> Estos son los puntos identificados como mejorables en la versión actual (MVP).

- 💳 **Los pagos son simulados.** El checkout (<mark>/pagar/:id</mark>) marca el pago como completado en el backend, pero los datos de la tarjeta son de prueba: no se cobra nada ni hay pasarela de pago real.
- 🖼️ Las fotos de perfil se envían reducidas y se guardan como texto (Base64) en la base de datos, no como archivos.
- 📄 Los listados (solicitudes, resultados de búsqueda) todavía no están paginados.
- 🌍 La aplicación solo está en español.
- 📲 No es una app instalable (PWA) todavía; eso necesita HTTPS.
- 🔐 Todavía no hay verificación en dos pasos.
- 🎨 Algunas vistas todavía tienen colores escritos a mano en el CSS en vez de usar las variables de la paleta.
- 🚫 Una cuenta bloqueada ve el mismo mensaje que con una contraseña incorrecta («Email o contraseña incorrectos, o tu cuenta está bloqueada.»), porque el backend responde igual en los dos casos. Es intencionado, por privacidad.
- 👤 Solo existe un administrador, que se crea desde el backend con variables de entorno: no hay pantalla para crear más ni para cambiar su email.
- 💶 Los pagos solo guardan la fecha en que se crean, no la fecha de cobro: el panel no puede medir cuánto tarda una familia en pagar, y «Sin cobrar» cuenta los días desde que se creó el pago.

# 🗺️ Próximos pasos

- 💳 Conectar el checkout con una pasarela de pago real (por ejemplo Stripe en modo test)
- 🚀 Desplegar frontend y backend (con HTTPS y las variables de entorno de producción)
- 📄 Paginar los listados largos
- 🖼️ Guardar las fotos de perfil como archivos en un almacenamiento externo
- 📲 Convertir la app en una PWA
- 🔐 Verificación en dos pasos
- 🔄 Sincronización del calendario en el otro sentido: hoy solo se lee el calendario externo (la dirección <mark>.ics</mark> es de solo lectura). Habría que ofrecer un enlace <mark>.ics</mark> de salida o conectar con las API de los proveedores
- 📅 Guardar la fecha de cobro de cada pago para poder analizar cuánto tarda en pagarse
- 🎞️ Revisar las animaciones con personas usuarias reales

---
[🏠 Volver al índice](Home)
