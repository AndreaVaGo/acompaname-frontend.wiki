[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Tests

# ✅ Tests

El proyecto tiene **1.619 tests unitarios** en 150 archivos (Vitest + Vue Test Utils) y **31 tests e2e** (Playwright). Los unitarios mockean el repositorio correspondiente (<mark>vi.spyOn(Repository.prototype, "metodo")</mark>) para no depender de que el backend esté levantado. Los repositorios tienen además sus propios tests, que simulan <mark>fetch</mark> y comprueban la ruta, el método y los errores de cada llamada.

## Tests unitarios

Están en <mark>src/tests/</mark>, con la misma estructura de carpetas que <mark>src/</mark>:

| Carpeta | Qué comprueba | Archivos |
|---|---|---|
| 🧱 <mark>components/</mark> | <mark>AppFooter</mark>, <mark>NavBar</mark> (enlaces, avisos, menú de la cuenta, nombre de la marca, cerrar sesión, visitante y administrador), <mark>SolicitudCard</mark> (incluida la ventana de detalles), <mark>FotoCuidador</mark>, <mark>CalendarioMensual</mark>, <mark>LineaDelDia</mark>, <mark>SelectorGrupos</mark>, <mark>CampoPassword</mark>, <mark>CaptchaTurnstile</mark> y <mark>PantallaConFoto</mark> | 18 |
| ✨ <mark>components/animation/</mark> | La animación de la portada: <mark>AnimacionComoFunciona</mark>, <mark>AparecerAlVer</mark> y <mark>AvataresPersonas</mark> | 3 |
| 🛡️ <mark>components/admin/</mark> | Los bloques del panel: menú, avisos, tarjetas, barras, cuidadores, valoraciones, <mark>AdminUsuarios</mark>, <mark>AdminSolicitudes</mark>, <mark>AdminSugerencias</mark>, los cuatro de Pagos y los nuevos <mark>AdminCabeceraOrden</mark> y <mark>AdminOrdenar</mark> (ordenar las tablas pulsando la cabecera o con el desplegable del móvil) | 18 |
| 🍍 <mark>stores/</mark> | <mark>AuthStore</mark> (login, logout, rol activo, foto y sesión caducada) | 1 |
| 🧭 <mark>router/</mark> | Rutas privadas, roles (incluido <mark>/admin</mark> solo para el administrador) y redirecciones | 2 |
| 🛠️ <mark>utils/</mark> | Funciones puras: fechas, euros, calendario y turnos, desglose del pago, distancia, contraseñas, CAPTCHA, chat, imágenes y <mark>ordenarTabla</mark> (ordenar filas por texto o número) | 29 |
| 🔑 <mark>views/auth/</mark> | Login, registro, contraseña olvidada y restablecer contraseña (campos vacíos, errores del servidor, cuenta bloqueada y CAPTCHA) | 8 |
| 🌍 <mark>views/common/</mark> | Portada, historial, perfil, editar datos, cambiar contraseña, chat, enviar sugerencia y las páginas legales | 20 |
| 🧑‍⚕️ <mark>views/caregiver/</mark> | Editar perfil, solicitudes del cuidador (aceptar, rechazar y errores) y calendario con sus turnos | 7 |
| 👨‍👩‍👧 <mark>views/family/</mark> | Buscar (filtros y cuidadores cerca), perfil del cuidador, solicitar, solicitudes de la familia, confirmación, pago, pagos y valorar | 18 |
| 📊 <mark>views/admin/</mark> | <mark>AdminView</mark>: carga del panel, errores, bloquear y desbloquear, eliminar valoraciones, filtros y cambio de sección | 1 |
| 🔌 <mark>repositories/</mark> | <mark>Repository</mark> (clase base) y el resto de repositorios (rutas, métodos y errores) | 13 |
| 🎨 <mark>styles/</mark> | Que el diseño de cristal y el fondo animado se mantienen en las pantallas, el panel de administración y los formularios, y que se respeta «reducir movimiento» | 11 |
| 🧩 <mark>App.spec.js</mark> | La estructura de la aplicación | 1 |

El panel de administración tiene además sus tests propios de diseño (<mark>adminCristal.spec.js</mark>), que comprueban que cada sección usa el panel de cristal.

```bash
npm run test:unit
```

![Resultado de los tests del frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/tests-frontend.png?raw=true)

## Cobertura

La cobertura se mide con <mark>@vitest/coverage-v8</mark>. Se genera el informe en la carpeta <mark>coverage/</mark> (abre <mark>coverage/index.html</mark> en el navegador).

```bash
npm run test:coverage
```

Resultado actual (1.619 tests, todos en verde): **98,09 % de sentencias**, **96,81 % de ramas**, **97,26 % de funciones** y **98,16 % de líneas**, por encima del 70 % mínimo que se pedía.

![Cobertura de los tests del frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/cobertura-frontend.png?raw=true)

## Tests e2e (Playwright)

Los tests e2e abren un navegador de verdad y usan la aplicación completa, así que **necesitan el backend arrancado** (con su base de datos). El frontend lo arranca Playwright si no está en marcha.

- 📝 <mark>registro-login.spec.js</mark> (8): registrarse, iniciar sesión, contraseña incorrecta, email repetido, contraseña débil, contraseñas que no coinciden, cerrar sesión y el ojo que enseña u oculta la contraseña.
- 🔄 <mark>flujo-solicitud.spec.js</mark> (1): la familia solicita un servicio, el cuidador lo acepta y lo completa, y la familia paga y ve la confirmación.
- 👀 <mark>visitante.spec.js</mark> (9): un visitante ve los cuidadores y la animación de la portada, las rutas privadas lo mandan al login, llega a los términos desde el pie, cada página tiene su título, <mark>robots.txt</mark> y <mark>sitemap.xml</mark> responden y una dirección inexistente muestra la página 404.
- 🖼️ <mark>panel-foto-auth.spec.js</mark> (6): en el login y el registro se ve la foto con el lema en escritorio, en el móvil no se ve y el formulario se puede usar, y nunca se sale de la pantalla.
- 🛡️ <mark>panel-admin.spec.js</mark> (7): el administrador entra en el panel, cambia entre Resumen, Solicitudes, Pagos y Usuarios con el menú lateral, y en Pagos ve las tarjetas y los gráficos, filtra por estado y busca, y en Usuarios separa por rol y busca.

```bash
npm run test:e2e
```

![Login e2e](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-01-login.png?raw=true)
![Buscar cuidadores e2e](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/screenshots/e2e-05-buscar.png?raw=true)

---
[🏠 Volver al índice](Home)