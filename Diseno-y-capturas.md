[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Diseño y capturas

# 🎨 Diseño: bocetos, mockups y prototipo

Proceso de diseño: **bocetos → wireframes → mockups → prototipo**, pensado para móvil, tablet y escritorio.

## ✏️ Bocetos iniciales

**<ins>Landing</ins>**
![boceto-landing](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_landing.png?raw=true)

**<ins>Registro</ins>**
![boceto-registro](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_registro.png?raw=true)

**<ins>Buscar cuidadores</ins>**
![boceto-buscar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_buscar.png?raw=true)

**<ins>Perfil de cuidador (vista Familia)</ins>**
![boceto-perfil-familia](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_perfil_familia.png?raw=true)

**<ins>Perfil de cuidador (vista Cuidador)</ins>**
![boceto-perfil-cuidador](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_perfil_cuidador_rol.png?raw=true)

**<ins>Solicitar servicio</ins>**
![boceto-solicitar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_solicitar.png?raw=true)

**<ins>Solicitudes recibidas</ins>**
![boceto-solicitudes](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/src/assets/boceto_solicitudes_cuidador.png?raw=true)

## 🖼️ Mockups (escritorio)

| <ins>Landing</ins> | <ins>Login</ins> | <ins>Registro</ins> |
|---|---|---|
| ![Landing](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/01-landing_escritorio.png?raw=true) | ![Login](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/02-login_escritorio.png?raw=true) | ![Registro](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/03-registro_escritorio.png?raw=true) |

| <ins>Buscar</ins> | <ins>Perfil del cuidador</ins> | <ins>Solicitar</ins> |
|---|---|---|
| ![Buscar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/04-buscar_escritorio.png?raw=true) | ![Perfil](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/05-perfil-cuidador_escritorio.png?raw=true) | ![Solicitar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/06-solicitar_escritorio.png?raw=true) |

| <ins>Mis solicitudes</ins> | <ins>Solicitudes recibidas</ins> | <ins>Historial</ins> | <ins>Valorar</ins> |
|---|---|---|---|
| ![Mis solicitudes](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/07-solicitudes-familia_escritorio.png?raw=true) | ![Solicitudes recibidas](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/08-solicitudes-cuidador_escritorio.png?raw=true) | ![Historial](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/09-historial_escritorio.png?raw=true) | ![Valorar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/design/10-valorar_escritorio.png?raw=true) |

- **Figma:** https://www.figma.com/design/iNrrCJOe6CkQXTxhGzK7rj/Acomp%C3%A1%C3%B1ame
- **Prototipo en Lovable:** https://care-connection-hub-18.lovable.app

# 🪟 Diseño final: cristal y fondo animado

El diseño final parte de los mockups, pero añade un lenguaje visual común a todas las pantallas, que nació en la búsqueda de cuidadores y se extendió al resto:

- 🌫️ **Fondo animado** de degradados coral y verde suaves, igual en todas las pantallas (<mark>.pantalla</mark>).
- 🪟 **Tarjetas de cristal** translúcidas con desenfoque, una franja de color arriba y un brillo verde que sigue al ratón (<mark>.tarjeta-cristal</mark>).
- 🎨 **Un color por estado de la solicitud:** pendiente en coral ⏳, aceptada en verde ✔, completada en azul 🎉 y rechazada en gris ✕.
- 🔤 **Dos fuentes:** DM Sans para el texto y Fraunces (con serifa) para los títulos y el nombre de la marca.
- 🐢 **Movimiento opcional:** las animaciones se apagan si el sistema pide reducir el movimiento.

Capturas de la aplicación con el diseño final (las genera el propio test e2e de Playwright):

| <ins>Login (escritorio)</ins> | <ins>Registro (escritorio)</ins> |
|---|---|
| ![login-escritorio](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-panel-foto-login-escritorio.png?raw=true) | ![registro-escritorio](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-panel-foto-registro-escritorio.png?raw=true) |

| <ins>Login (móvil)</ins> | <ins>Registro (móvil)</ins> |
|---|---|
| ![login-movil](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-panel-foto-login-movil.png?raw=true) | ![registro-movil](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-panel-foto-registro-movil.png?raw=true) |

| <ins>Buscar cuidadores</ins> | <ins>Perfil del cuidador</ins> | <ins>Confirmación</ins> |
|---|---|---|
| ![buscar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-05-buscar.png?raw=true) | ![perfil-cuidador](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-04-perfil-cuidador.png?raw=true) | ![confirmacion](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-06-confirmacion.png?raw=true) |

| <ins>Checkout</ins> | <ins>Mis pagos</ins> |
|---|---|
| ![checkout](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-07-checkout.png?raw=true) | ![pagos-familia](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-12-pagos-familia.png?raw=true) |

| <ins>Panel de administración: resumen</ins> | <ins>Usuarios</ins> | <ins>Solicitudes</ins> |
|---|---|---|
| ![admin-resumen](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-08-admin-resumen.png?raw=true) | ![admin-usuarios](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-09-admin-usuarios.png?raw=true) | ![admin-solicitudes](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-10-admin-solicitudes.png?raw=true) |

| <ins>Mi calendario (persona cuidadora)</ins> |
|---|
| ![mi-calendario](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/mi-calendario.png?raw=true) |

En **Mi calendario** (`/mi-calendario`, solo para el rol cuidador) cada día del mes lleva su color: verde si está libre, azul claro con una barra si tiene algo apuntado y azul fuerte si el día está completo (8 horas o más ocupadas). Debajo se ve el día elegido con su línea de horas, los servicios aceptados y el botón para añadir un rato ocupado.

# 📸 Screenshots

Capturas de la aplicación en funcionamiento (vista de escritorio, salvo las que indican «móvil»).

**<ins>Landing</ins>**
![landing](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/landing.png?raw=true)

**<ins>Login</ins>**
![login](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/login.png?raw=true)

**<ins>Registro (rol cuidador)</ins>**
![registro](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/registro.png?raw=true)

**<ins>Buscar cuidadores</ins>**
![buscar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/buscar.png?raw=true)

**<ins>Solicitar servicio</ins>**
![solicitar](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/solicitar.png?raw=true)

**<ins>Solicitudes recibidas (cuidador)</ins>**
![solicitudes-cuidador](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/solicitudes-cuidador.png?raw=true)

**<ins>Panel de administración (escritorio)</ins>**
![admin-escritorio](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/admin-escritorio.png?raw=true)

**<ins>Registro en vista móvil (responsive, 768px)</ins>**
![registro-movil](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/registro-movil.png?raw=true)

**<ins>Panel de administración en vista móvil (las tablas se convierten en tarjetas)</ins>**
![admin-movil](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/admin-movil.png?raw=true)

**<ins>Panel de administración: sección Pagos</ins>**
![admin-pagos](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-11-admin-pagos.png?raw=true)

---
[🏠 Volver al índice](Home)