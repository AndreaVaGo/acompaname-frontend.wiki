[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Estructura y pantallas

# 📁 Estructura del proyecto

```
src/
├── assets/          Imágenes, bocetos y diagramas
├── components/      Piezas reutilizables (NavBar, AppFooter, SolicitudCard, CalendarioMensual, LineaDelDia, CaptchaTurnstile, SelectorGrupos, PantallaConFoto...)
│   ├── admin/       Piezas del panel de administración (menú, avisos, tarjetas, barras, pagos, usuarios, valoraciones, sugerencias, filtros...)
│   └── animation/   Animaciones de la página de inicio
├── pinia/           Configuración de Pinia
├── repositories/    Una clase por recurso de la API, todas extienden un Repository base
├── router/          Definición de rutas y guardas de navegación
├── stores/          auth.js (estado de sesión)
├── styles/          variables.css, base.css y estilos compartidos
├── tests/           Tests unitarios (componentes, vistas, rutas, store, repositorios, utilidades y estilos)
├── utils/           Funciones puras (calendario, turnos, estimación del precio, catálogos, formato...)
├── views/           Una vista por pantalla, en carpetas: admin, auth, caregiver, common, family
├── App.vue
└── main.js
e2e/                 Tests de extremo a extremo con Playwright
docs/                Banner, capturas, imágenes de diseño y PDFs del proyecto
```

Esta estructura separa claramente responsabilidades: las **vistas** (<mark>views/</mark>) representan pantallas completas, los **componentes** (<mark>components/</mark>) contienen piezas reutilizables entre vistas, los **repositorios** (<mark>repositories/</mark>) encapsulan toda la comunicación con la API, el **store** guarda el estado de la sesión y las **utilidades** (<mark>utils/</mark>) son funciones pequeñas y puras, fáciles de probar.

# 📱 Pantallas y rutas

Las rutas privadas comprueban en el router que haya sesión y, cuando hace falta, el rol (<mark>FAMILIA</mark>, <mark>CUIDADOR</mark> o <mark>ADMIN</mark>). Si no hay sesión, redirigen al login; con un rol que no corresponde, a la página de inicio. Cualquier dirección que no existe muestra una página «no encontrada».

## 🌐 Públicas

| Pantalla | Ruta | Descripción |
|---|---|---|
| 🏠 **Landing** | <mark>/</mark> | Bienvenida con la propuesta de valor, un «cómo funciona» animado y accesos a registro y login |
| ✍️ **Registro** | <mark>/registro</mark> | Formulario con selección de rol (Familia / Cuidador), medidor de la fuerza de la contraseña y CAPTCHA |
| 🔑 **Inicio de sesión** | <mark>/login</mark> | Email y contraseña con CAPTCHA; el administrador entra directamente en su panel |
| 📧 **He olvidado mi contraseña** | <mark>/olvide-password</mark> | Pide un enlace por correo para restablecerla |
| 🔐 **Restablecer contraseña** | <mark>/restablecer-password</mark> | Elegir una contraseña nueva con el enlace del correo (de un solo uso) |
| 🔍 **Búsqueda de cuidadores** | <mark>/buscar</mark> | Listado con filtros y distancia; oculta a los cuidadores que están ocupados en las fechas elegidas |
| 🧑‍⚕️ **Perfil de cuidador** | <mark>/cuidador/:id</mark> | Datos profesionales, valoración media y reseñas |
| ⚖️ 🛡️ 📃 **Aviso legal, privacidad y términos** | <mark>/aviso-legal</mark>, <mark>/privacidad</mark>, <mark>/terminos</mark> | Páginas legales |

## 👨‍👩‍👧 Familias (<mark>FAMILIA</mark>)

| Pantalla | Ruta | Descripción |
|---|---|---|
| 📝 **Solicitud de servicio** | <mark>/solicitar/:id</mark> | Tipo de cuidado, dirección u hospital, fechas y horas, hasta 5 personas con su grupo de edad, necesidades y precio estimado |
| ✅ **Confirmación** | <mark>/confirmacion</mark> | Aviso de solicitud enviada |
| 📨 **Mis solicitudes** | <mark>/solicitudes</mark> | Estado de cada solicitud, con chat y enlace al mapa |
| 💳 **Checkout** | <mark>/pagar/:id</mark> | Pago de un servicio completado (simulado) |
| 💶 **Mis pagos** | <mark>/pagos</mark> | Importes pagados y pendientes |
| ⭐ **Valorar** | <mark>/valorar/:id</mark> | De 1 a 5 estrellas y un comentario, una sola vez por solicitud completada |
| 👤 **Mi perfil** | <mark>/mi-perfil</mark> | Datos de la cuenta |

## 🧑‍⚕️ Cuidadores (<mark>CUIDADOR</mark>)

| Pantalla | Ruta | Descripción |
|---|---|---|
| 📥 **Solicitudes recibidas** | <mark>/solicitudes-cuidador</mark> | Aceptar o rechazar, con chat |
| ✏️ **Editar perfil** | <mark>/editar-perfil</mark> | Foto (JPG, PNG o WebP, reducida en el navegador), especialidad, ciudad, tipos de cuidado y servicios, tarifa, descripción, vehículo, disponibilidad y distancia de desplazamiento |
| 🗓️ **Mi calendario** | <mark>/mi-calendario</mark> | Tiempo ocupado, turnos, repetir e importar un archivo <mark>.ics</mark> (ver más abajo) |

## 🤝 Familias y cuidadores

| Pantalla | Ruta | Descripción |
|---|---|---|
| 💬 **Chat** | <mark>/chat/:id</mark> | Conversación sobre una solicitud |
| 💡 **Sugerencias** | <mark>/sugerencias</mark> | Enviar una idea o un problema al equipo |

## 🔓 Cualquier usuario con sesión

| Pantalla | Ruta | Descripción |
|---|---|---|
| 📜 **Historial** | <mark>/historial</mark> | Estado final de cada solicitud; la familia ve cuáles ya están valoradas |
| 🧾 **Editar datos** | <mark>/editar-datos</mark> | Nombre, email y teléfono |
| 🔑 **Cambiar contraseña** | <mark>/cambiar-password</mark> | Contraseña actual, nueva y repetida |

## 🛡 Administrador (<mark>ADMIN</mark>)

| Pantalla | Ruta | Descripción |
|---|---|---|
| 📊 **Panel de administración** | <mark>/admin</mark> | Menú lateral con las secciones Resumen, Solicitudes, Pagos, Usuarios y Sugerencias |

Cada vista incluye sus estados vacíos (por ejemplo, «Aún no tienes solicitudes») y mensajes de error ante fallos de carga o de envío, para que la interfaz nunca se muestre rota ni en blanco.

# 🗓️ Calendario del cuidador

La pantalla <mark>/mi-calendario</mark> permite a los cuidadores decir cuándo **no** están disponibles, para que las familias no les envíen solicitudes en esos momentos. Se compone de un calendario mensual (<mark>CalendarioMensual</mark>) y una línea del tiempo del día elegido (<mark>LineaDelDia</mark>).

**Colores de los días**

| Color | Significado |
|---|---|
| Verde suave | Libre: no hay nada anotado |
| Azul claro | Parcialmente ocupado: hay bloques o servicios aceptados, pero quedan horas libres |
| Azul intenso, texto blanco | **Día completo**: 8 horas o más ocupadas |

Los servicios aceptados también cuentan como tiempo ocupado. Debajo del calendario, cada día lista sus servicios aceptados y sus bloques ocupados en tarjetas con una etiqueta («Servicio aceptado» u «Ocupado»). Si un servicio dura varios días, se muestra como «Desde … hasta …» en dos líneas.

**Qué puede hacer el cuidador**

- ➕ **Añadir un bloque ocupado** en un día, con hora de inicio, hora de fin y un motivo opcional.
- ⏱️ **Turnos rápidos:** un botón para Mañana (07:00–15:00), Tarde (15:00–23:00) y Noche (23:00–07:00). Las horas se pueden cambiar después. Un turno que acaba antes de empezar es un turno de noche y continúa al día siguiente.
- 🔁 **Repetir** un bloque en los días de la semana que elija (de lunes a viernes, todos los días o cualquier combinación) hasta una fecha, con un máximo de 183 días (unos seis meses). La app dice cuántos bloques se añadieron y cuántos ya existían.
- 📥 **Importar un calendario <mark>.ics</mark>** (Google Calendar, Outlook, Apple Calendar…). Se dejan fuera los eventos repetidos, cancelados, marcados como libres o que ya han pasado, y un resumen dice cuántos se importaron, cuántos estaban duplicados y cuántos se omitieron.
- 🔄 **Sincronizar con otro calendario** (Google, Outlook o iCloud): se pega una vez la dirección secreta <mark>.ics</mark> y los ratos ocupados se mantienen al día solos (al abrir la pantalla y cada 15 minutos; también hay un botón «Sincronizar ahora»). **Es de un solo sentido:** solo se lee el calendario externo, la dirección es de solo lectura, así que lo que se apunta en la app no aparece fuera. Solo se leen fechas y horas, nunca los títulos. Se puede desvincular cuando se quiera, y se quitan los bloques que venían de él pero no los apuntados a mano.
- 🗑️ Borrar un bloque en cualquier momento.
- 🕒 La línea del tiempo del día muestra los **huecos libres** entre bloques.

El backend usa estos bloques en el filtro de búsqueda y al enviar una solicitud. Las cuentas de fechas y horas están en funciones puras (<mark>utils/calendario.js</mark> y <mark>utils/turnos.js</mark>) con sus propios tests unitarios.

# 🛡 El panel de administración por dentro

La vista <mark>AdminView</mark> es la única que habla con la API (a través de <mark>AdminRepository</mark>). Reparte los datos por <mark>props</mark> a los componentes pequeños de <mark>components/admin/</mark>, que avisan con eventos cuando el administrador pulsa algo:

| Componente | Qué muestra |
|---|---|
| 🧭 <mark>AdminMenu</mark> | Menú lateral con las secciones Resumen, Solicitudes, Pagos, Usuarios y Sugerencias (en móvil, una fila de pestañas) |
| ⚠️ <mark>AdminAvisos</mark> | Qué requiere atención, con un botón que abre la sección Solicitudes ya filtrada por pendientes |
| 🔢 <mark>AdminTarjetas</mark> | Familias, cuidadores (y cuántos están disponibles ahora), solicitudes, ingresos cobrados y valoración media |
| 📊 <mark>AdminBarras</mark> | Barras de «Solicitudes por estado» y «Tipo de cuidado», con el tiempo medio hasta aceptar una solicitud, hechas solo con CSS |
| 💶 <mark>AdminPagos</mark> | Importe cobrado y pendiente, con barra de porcentaje cobrado |
| 🏅 <mark>AdminCuidadores</mark> | Los cuidadores mejor valorados |
| ⭐ <mark>AdminValoraciones</mark> | Las últimas valoraciones, con botón **Eliminar** y confirmación en la propia fila |
| 👥 <mark>AdminUsuarios</mark> | Tabla de usuarios con botones de filtro por rol (con contador), buscador y botón **Bloquear / Desbloquear** (en su propia fila pone «Tú») |
| 📋 <mark>AdminSolicitudes</mark> | Tabla de solicitudes con botones de estado de colores |
| 💡 <mark>AdminSugerencias</mark> | Sugerencias de familias y cuidadores, en tarjetas, con filtro por rol y buscador |
| 💶 <mark>AdminPagosTarjetas</mark> | Sección Pagos: total cobrado, pendiente de cobro, porcentaje cobrado, importe medio y pagos sin cobrar más de 7 días |
| 📅 <mark>AdminPagosMeses</mark> | Sección Pagos: gráfico de barras con lo cobrado y lo pendiente de cada mes |
| 📊 <mark>AdminPagosBarras</mark> | Sección Pagos: barras de lo facturado por tipo de cuidado y de los cuidadores que más han cobrado |
| 🧾 <mark>AdminPagosTabla</mark> | Sección Pagos: tabla de detalle con botones de estado, días sin cobrar destacados y buscador por familia o cuidador |
| 🔘 <mark>AdminFiltros</mark> | Fila de botones para filtrar (por estado o por rol), con colores y contador opcional |
| 💊 <mark>AdminPildora</mark> | Etiqueta de color para un estado, un rol o un tipo de cuidado |

Detalles de diseño:

- El menú del administrador solo tiene **Panel**, **Cambiar contraseña** y **Cerrar sesión**: no aparece «Mi perfil» ni «Editar datos», así que el email del administrador (creado desde el backend) no se puede cambiar desde la web.
- Solo se enseña una sección a la vez y los datos se cargan una sola vez al entrar.
- Los gráficos son texto y CSS, sin librería de gráficos.
- En pantallas de menos de 640 px las tablas se convierten en tarjetas (etiqueta a la izquierda, valor a la derecha), para que el botón Bloquear siempre esté a la vista.
- Si una cuenta está bloqueada, el login muestra «Email o contraseña incorrectos, o tu cuenta está bloqueada.» (el backend responde igual que con una contraseña incorrecta).

---
[🏠 Volver al índice](Home)
