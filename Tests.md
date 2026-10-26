[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Tests

# ✅ Tests

El proyecto tiene **540 tests unitarios** en 51 archivos (Vitest + Vue Test Utils) y **16 tests e2e** (Playwright). Los unitarios mockean el repositorio correspondiente (<mark>vi.spyOn(Repository.prototype, "metodo")</mark>) para no depender de que el backend esté levantado. Los repositorios tienen además sus propios tests, que simulan <mark>fetch</mark> y comprueban la ruta, el método y los errores de cada llamada.

## Tests unitarios

Están en <mark>src/tests/</mark>, con la misma estructura de carpetas que <mark>src/</mark>:

| Carpeta | Qué comprueba | Tests |
|---|---|---|
| 🧱 <mark>components/</mark> | <mark>AppFooter</mark>, <mark>NavBar</mark> (enlaces, avisos, menú de la cuenta, cerrar sesión, visitante y administrador), <mark>FotoCuidador</mark> y <mark>SolicitudCard</mark> (incluido que Pagar solo sale con la solicitud completada) | 89 |
| 🛡️ <mark>components/admin/</mark> | Los trece bloques del panel: <mark>AdminMenu</mark> (menú lateral), <mark>AdminAvisos</mark>, <mark>AdminTarjetas</mark>, <mark>AdminBarras</mark>, <mark>AdminPagos</mark>, <mark>AdminCuidadores</mark>, <mark>AdminValoraciones</mark> (con la confirmación al eliminar), <mark>AdminUsuarios</mark> (filtros por rol, buscador, Bloquear, Desbloquear y «Tú»), <mark>AdminSolicitudes</mark> (botones de estado) y los cuatro de la sección Pagos (<mark>AdminPagosTarjetas</mark>, <mark>AdminPagosMeses</mark>, <mark>AdminPagosBarras</mark> y <mark>AdminPagosTabla</mark>) | 89 |
| 🍍 <mark>stores/</mark> | <mark>AuthStore</mark> (login, logout, rol activo y foto) | 11 |
| 🧭 <mark>router/</mark> | Rutas privadas, roles (incluido <mark>/admin</mark> solo para el administrador) y redirecciones | 11 |
| 🛠️ <mark>utils/</mark> | <mark>formatearFecha</mark>, <mark>formatearEuros</mark>, <mark>mensajeDeError</mark> y <mark>reducirImagen</mark> | 25 |
| 🔑 <mark>views/auth/</mark> | <mark>LoginView</mark> y <mark>RegisterView</mark> (campos vacíos, acceso correcto, errores del servidor y cuenta bloqueada) | 14 |
| 🌍 <mark>views/common/</mark> | <mark>LandingView</mark>, <mark>HistorialView</mark>, <mark>MiPerfilView</mark>, <mark>EditarDatosView</mark>, <mark>CambiarPasswordView</mark> y las páginas legales | 56 |
| 🧑‍⚕️ <mark>views/caregiver/</mark> | <mark>EditarPerfilView</mark> y <mark>SolicitudesCuidadorView</mark> (aceptar, rechazar, errores y foto de perfil) | 39 |
| 👨‍👩‍👧 <mark>views/family/</mark> | <mark>BuscarView</mark> (filtros, incluido el de fechas), <mark>PerfilCuidadorView</mark> (reseñas), <mark>SolicitarServicioView</mark>, <mark>SolicitudesFamiliaView</mark>, <mark>ConfirmacionView</mark>, <mark>CheckoutView</mark> y <mark>ValorarView</mark> | 116 |
| 📊 <mark>views/admin/</mark> | <mark>AdminView</mark>: carga del panel, errores, bloquear y desbloquear, eliminar valoraciones, filtro de solicitudes y cambio de sección con el menú y la sección Pagos | 27 |
| 🔌 <mark>repositories/</mark> | <mark>Repository</mark> (clase base), <mark>UsuarioRepository</mark>, <mark>AdminRepository</mark> y el resto de repositorios (rutas, métodos y errores) | 63 |

Entre los componentes, las utilidades y la vista, el panel de administración tiene **116 tests unitarios**.

```bash
npm run test:unit
```

![Resultado de los tests del frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/tests-frontend.png?raw=true)

## Cobertura

La cobertura se mide con <mark>@vitest/coverage-v8</mark>. Se genera el informe en la carpeta <mark>coverage/</mark> (abre <mark>coverage/index.html</mark> en el navegador).

```bash
npm run test:coverage
```

Resultado actual: **98 % de líneas**, **98 % de ramas**, **98 % de sentencias** y **98 % de funciones**, por encima del 70 % mínimo que se pedía.

![Cobertura de los tests del frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/cobertura-frontend.png?raw=true)

## Tests e2e (Playwright)

Los tests e2e abren un navegador de verdad y usan la aplicación completa, así que **necesitan el backend arrancado** (con su base de datos). El frontend lo arranca Playwright si no está en marcha.

- 📝 <mark>registro-login.spec.js</mark> (5): registrarse, iniciar sesión, contraseña incorrecta, email repetido y cerrar sesión.
- 🔄 <mark>flujo-solicitud.spec.js</mark> (1): la familia solicita un servicio, el cuidador lo acepta y la familia paga y ve la confirmación y la solicitud como pagada.
- 👀 <mark>visitante.spec.js</mark> (3): un visitante ve los cuidadores y las rutas privadas lo mandan al login.
- 🛡️ <mark>panel-admin.spec.js</mark> (7): el administrador entra en el panel, cambia entre Resumen, Solicitudes, Pagos y Usuarios con el menú lateral, y en Pagos ve las tarjetas y los gráficos, filtra por estado y busca, y en Usuarios separa por rol y busca.


```bash
npm run test:e2e
```

![Login e2e](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-01-login.png?raw=true)
![Buscar cuidadores e2e](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-05-buscar.png?raw=true)

---
[🏠 Volver al índice](Home)