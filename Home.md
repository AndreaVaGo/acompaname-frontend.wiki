![Acompáñame — Frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/banner-front.png?raw=true)

# 🤝 Acompáñame — Frontend

**Acompáñame** es una plataforma de marketplace que conecta a familias que necesitan cuidados para un ser querido con cuidadores profesionales verificados. Nace para cubrir el hueco entre la atención residencial a tiempo completo y las listas de espera de la atención formal.

Este repositorio contiene la **aplicación web** del proyecto, desarrollada con **Vue 3**. La API REST (Spring Boot) vive en un repositorio independiente, enlazado más abajo.

Proyecto final del bootcamp de Desarrollo Web Full Stack (850h) en **Factoría F5 — Digital Academy**.

![Vue](https://img.shields.io/badge/Vue-3-42b883) ![Vite](https://img.shields.io/badge/Vite-8-646CFF) ![Pinia](https://img.shields.io/badge/Pinia-estado-yellow) ![Vitest](https://img.shields.io/badge/tests-Vitest-success) ![E2E](https://img.shields.io/badge/e2e-Playwright-45ba4b) ![Responsive](https://img.shields.io/badge/responsive-768px-blue)

---

## 📚 Índice de la wiki

- **[Instalación y uso](Instalacion-y-uso)** — cómo arrancar el frontend, entrar como administrador y herramientas usadas
- **[Estructura y pantallas](Estructura-y-pantallas)** — carpetas del proyecto, rutas de cada pantalla, calendario del cuidador y panel de administración
- **[Decisiones técnicas](Decisiones-tecnicas)** — decisiones técnicas y forma de trabajar
- **[Diseño y capturas](Diseno-y-capturas)** — bocetos, mockups y capturas de la app
- **[Diagramas técnicos](Diagramas-tecnicos)** — arquitectura, navegación, casos de uso, secuencias, ER y clases
- **[Tests](Tests)** — unitarios, cobertura y e2e con Playwright
- **[Problemas y próximos pasos](Problemas-y-proximos-pasos)** — limitaciones actuales y mejoras previstas

---

## 📖 Descripción del proyecto

**Acompáñame** resuelve un problema real: encontrar apoyo puntual y de confianza para el cuidado de personas mayores o dependientes, sin necesidad de contratar servicios residenciales completos.

Las **familias** pueden:
- 📝 Registrarse e iniciar sesión (con CAPTCHA) y recuperar su contraseña por correo
- 🔎 Buscar cuidadores por ciudad, tipo de cuidado, sexo, servicios, disponibilidad, vehículo, valoración mínima, fechas libres y **distancia** («cuidadores cerca de mí»), y consultar su perfil y sus reseñas
- 📋 Enviar solicitudes de servicio para **hasta 5 personas** (cada una con su grupo de edad) y ver un precio estimado antes de enviarla
- 💬 Hablar con el cuidador por el chat de la solicitud, con un aviso de mensajes sin leer
- 📍 Abrir la dirección del servicio en un mapa desde la tarjeta de la solicitud
- 💳 Pagar el servicio una vez que el cuidador lo ha completado (pago simulado) y consultar su historial de pagos
- ⭐ Valorar el servicio una vez completado (una sola vez)
- 👤 Editar sus datos de contacto, cambiar la contraseña y enviar sugerencias al equipo

Los **cuidadores** pueden:
- 🧑‍⚕️ Registrarse y gestionar su perfil profesional (foto, especialidad, tipos de cuidado, tarifa, vehículo, disponibilidad y distancia de desplazamiento)
- 📥 Recibir solicitudes y aceptarlas o rechazarlas
- 🗓️ Llevar un **calendario de tiempo ocupado** para que las familias solo los vean cuando están libres de verdad
- 💬 Hablar con las familias por el chat de cada solicitud

El **administrador** tiene su propio panel (<mark>/admin</mark>), donde puede:
- 📊 Ver un resumen de la actividad: familias, cuidadores, solicitudes, ingresos y valoración media, con gráficos y avisos
- 🚫 Bloquear y desbloquear cuentas de usuario
- 🗑️ Eliminar valoraciones inadecuadas
- 💶 Analizar los pagos: lo cobrado y lo pendiente, con gráficos por mes, por estado, por tipo de cuidado y por cuidador, y una tabla de detalle con filtro y buscador
- 📋 Consultar las solicitudes y filtrarlas por estado
- 💡 Leer las sugerencias que envían los usuarios

Cualquier visitante puede consultar el **aviso legal**, la **política de privacidad** y los **términos y condiciones** desde el pie de página.

---

## 🛠 Tecnologías utilizadas

| Categoría | Tecnología |
|---|---|
| 🖖 Framework | Vue 3 (Composition API, <mark>&lt;script setup&gt;</mark>) |
| ⚡ Build tool | Vite 8 |
| 🍍 Estado | Pinia |
| 🧭 Rutas | Vue Router 5 |
| 🔌 Consumo de API | Repository Pattern sobre <mark>fetch</mark>, con un token JWT en la cabecera <mark>Bearer</mark> |
| 🛡️ CAPTCHA | Cloudflare Turnstile (opcional, se activa con una variable de entorno) |
| 🎨 Estilos | CSS puro, BEM y variables CSS, con diseño de cristal y fondo animado (fuentes DM Sans y Fraunces) |
| 🧪 Tests | Vitest, Vue Test Utils, jsdom; Playwright para los e2e |

---

## 🔗 Enlaces del proyecto

| Recurso | Enlace |
|---|---|
| 🍃 Repositorio backend | https://github.com/AndreaVaGo/acompaname-backend |
| 🖥️ Repositorio frontend | https://github.com/AndreaVaGo/acompaname-frontend |
| 📊 Gestión del proyecto (JIRA) | https://saludosalamanecer-1780468848301.atlassian.net/jira/software/projects/ACOM/boards/34/timeline?rangeMode=MONTHS |
| 🎨 Diseño en Figma | https://www.figma.com/design/iNrrCJOe6CkQXTxhGzK7rj/Acomp%C3%A1%C3%B1ame |
| 💜 Prototipo (Lovable) | https://care-connection-hub-18.lovable.app |
| 🎤 Presentación | [docs/presentacion.pdf](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/presentacion.pdf) |

---

## 👩‍💻 Autora

**Andrea Vallina González** — Proyecto Final, Bootcamp Desarrollo Web Full Stack, Factoría F5.

- GitHub: [@AndreaVaGo](https://github.com/AndreaVaGo)
- LinkedIn: [Andrea Vallina González](https://www.linkedin.com/in/andrea-vallina-gonzalez/)
