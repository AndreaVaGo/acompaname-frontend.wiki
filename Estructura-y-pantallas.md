[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Estructura y pantallas

# 📁 Estructura del proyecto

```
src/
├── assets/          Imágenes, bocetos y diagramas
├── components/      NavBar, AppFooter, SolicitudCard, FotoCuidador (reutilizables)
│   └── admin/       Piezas del panel: Menu, Avisos, Tarjetas, Barras, Pagos, Cuidadores, Valoraciones, Usuarios, Solicitudes y cuatro piezas de la sección Pagos
├── pinia/           Configuración de Pinia
├── repositories/    Admin, Auth, Cuidador, Pago, Role, Solicitud, Usuario, Valoracion + Repository base
├── router/          Definición de rutas
├── stores/          auth.js (estado de sesión)
├── styles/          variables.css, base.css, style.css
├── tests/           Tests de componentes, vistas, rutas, store y repositorios
├── utils/           catalogoCuidados.js, formatearEuros.js, formatearFecha.js, mensajeDeError.js, reducirImagen.js
├── views/           Una vista por pantalla, en carpetas: admin, auth, caregiver, common, family
├── App.vue
└── main.js
```

Esta estructura separa claramente responsabilidades: las **vistas** (<mark>views/</mark>) representan pantallas completas, los **componentes** (<mark>components/</mark>) contienen piezas reutilizables entre vistas, los **repositorios** (<mark>repositories/</mark>) encapsulan toda la comunicación con la API, el **store** (<mark>stores/</mark>) centraliza el estado de sesión, y los **estilos globales** (<mark>styles/</mark>) evitan duplicar valores de diseño (colores, espaciados) en cada archivo.

# 📱 Pantallas y rutas

| # | Pantalla | Ruta | Descripción |
|---|---|---|---|
| 1 | 🏠 **Landing** | <mark>/</mark> | Página pública de bienvenida, con propuesta de valor y accesos a registro/login |
| 2 | ✍️ **Registro** | <mark>/registro</mark> | Formulario con selección de rol (Familia / Cuidador), cargado dinámicamente desde la API |
| 3 | 🔑 **Inicio de sesión** | <mark>/login</mark> | Acceso con email y contraseña; el administrador entra directamente en su panel |
| 4 | 🔍 **Búsqueda de cuidadores** | <mark>/buscar</mark> | Listado con filtros por ciudad, tipo de cuidado, sexo, servicios, disponibilidad, vehículo propio, valoración mínima y fechas (oculta a los cuidadores que ya tienen un servicio aceptado esos días) |
| 5 | 🧑‍⚕️ **Perfil de cuidador** (público) | <mark>/cuidador/:id</mark> | Datos profesionales, valoración media y ventana con las reseñas de las familias |
| 6 | 📝 **Solicitud de servicio** | <mark>/solicitar/:id</mark> | Formulario para pedir el acompañamiento a un cuidador concreto (tipo de cuidado, dirección u hospital, fechas, paciente y necesidades) |
| 7 | ✅ **Confirmación de solicitud** | <mark>/confirmacion</mark> | Aviso de solicitud enviada |
| 8 | 📜 **Historial de solicitudes** | <mark>/historial</mark> | Estado final de cada acompañamiento; la familia puede valorar y ve cuáles ya están valoradas |
| 9 | 📨 **Solicitudes enviadas** (Familia) | <mark>/solicitudes</mark> | Estado de las solicitudes enviadas a distintos cuidadores |
| 10 | 💳 **Checkout** (Familia) | <mark>/pagar/:id</mark> | Pago de un servicio (tarjeta de prueba) con pantalla de confirmación |
| 11 | ⭐ **Formulario de valoración** (Familia) | <mark>/valorar/:id</mark> | Puntuación de 1 a 5 estrellas y comentario |
| 12 | 📥 **Solicitudes recibidas** (Cuidador) | <mark>/solicitudes-cuidador</mark> | Gestión de aceptar/rechazar |
| 13 | 👤 **Mi perfil** (Familia) | <mark>/mi-perfil</mark> | Datos de la cuenta |
| 14 | ✏️ **Editar perfil** (Cuidador) | <mark>/editar-perfil</mark> | Foto (se elige desde el ordenador), especialidad, ciudad, tipo y servicios de cuidado, sexo, experiencia, tarifa, descripción, vehículo y disponibilidad |
| 15 | 🧾 **Editar datos** | <mark>/editar-datos</mark> | Cambiar nombre, email y teléfono |
| 16 | 🔐 **Cambiar contraseña** | <mark>/cambiar-password</mark> | Contraseña actual, nueva y repetida |
| 17 | ⚖️ **Aviso legal** | <mark>/aviso-legal</mark> | Datos del titular y condiciones de uso (público) |
| 18 | 🛡️ **Política de privacidad** | <mark>/privacidad</mark> | Cómo se tratan los datos personales (público) |
| 19 | 📊 **Panel de administración** (Administrador) | <mark>/admin</mark> | Menú lateral con cuatro secciones: Resumen, Solicitudes, Pagos y Usuarios |

Las rutas privadas comprueban en el router que haya sesión y, cuando hace falta, el rol (<mark>FAMILIA</mark>, <mark>CUIDADOR</mark> o <mark>ADMIN</mark>); si no se cumple, redirigen al login.

Cada vista incluye sus correspondientes estados vacíos (por ejemplo, "Aún no tienes solicitudes") y mensajes de error ante fallos de carga o de envío, para que la interfaz nunca se muestre rota ni en blanco.

## 🛡 El panel de administración por dentro

La vista <mark>AdminView</mark> es la única que habla con la API (a través de <mark>AdminRepository</mark>). Reparte los datos por <mark>props</mark> a trece componentes pequeños de <mark>components/admin/</mark>, que avisan con eventos cuando el administrador pulsa algo:

| Componente | Qué muestra |
|---|---|
| 🧭 <mark>AdminMenu</mark> | Menú lateral con las secciones Resumen, Solicitudes, Pagos y Usuarios (en móvil, una fila de pestañas) |
| ⚠️ <mark>AdminAvisos</mark> | Qué requiere atención, con un botón que abre la sección Solicitudes ya filtrada por pendientes |
| 🔢 <mark>AdminTarjetas</mark> | Familias, cuidadores (y cuántos están disponibles ahora), solicitudes, ingresos cobrados y valoración media |
| 📊 <mark>AdminBarras</mark> | Barras de «Solicitudes por estado» y «Tipo de cuidado», hechas solo con CSS |
| 💶 <mark>AdminPagos</mark> | Importe cobrado y pendiente, con barra de porcentaje cobrado |
| 🏅 <mark>AdminCuidadores</mark> | Los cuidadores mejor valorados |
| ⭐ <mark>AdminValoraciones</mark> | Las últimas valoraciones, con botón **Eliminar** y confirmación en la propia fila |
| 👥 <mark>AdminUsuarios</mark> | Tabla de usuarios con botones por rol, buscador y botón **Bloquear / Desbloquear** (en su propia fila pone «Tú») |
| 📋 <mark>AdminSolicitudes</mark> | Tabla de solicitudes con botones de estado de colores |
| 💶 <mark>AdminPagosTarjetas</mark> | Sección Pagos: total cobrado, pendiente de cobro, porcentaje cobrado, importe medio y pagos sin cobrar más de 7 días |
| 📅 <mark>AdminPagosMeses</mark> | Sección Pagos: gráfico de barras con lo cobrado y lo pendiente de cada mes |
| 📊 <mark>AdminPagosBarras</mark> | Sección Pagos: barras de lo facturado por tipo de cuidado y de los cuidadores que más han cobrado |
| 🧾 <mark>AdminPagosTabla</mark> | Sección Pagos: tabla de detalle con botones de estado, días sin cobrar destacados y buscador por familia o cuidador |

En pantallas de menos de 640 px las tablas de usuarios y solicitudes se convierten en tarjetas (etiqueta a la izquierda, valor a la derecha), para que el botón Bloquear siempre esté a la vista.

---
[🏠 Volver al índice](Home)
