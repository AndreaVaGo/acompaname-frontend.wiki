![Acompáñame — Frontend](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/banner-front.png?raw=true)

# 🤝 Acompáñame — Frontend

**Acompáñame** es una plataforma de marketplace que conecta a familias que necesitan cuidados para un ser querido con cuidadores profesionales verificados. Nace para cubrir el hueco entre la atención residencial a tiempo completo y las listas de espera de la atención formal.

Este repositorio contiene la **aplicación web** del proyecto, desarrollada con **Vue 3**. La API REST (Spring Boot) vive en un repositorio independiente, enlazado más abajo.

Proyecto final del bootcamp de Desarrollo Web Full Stack (850h) en **Factoría F5 — Digital Academy**.

![Vue](https://img.shields.io/badge/Vue-3-42b883) ![Vite](https://img.shields.io/badge/Vite-8-646CFF) ![Pinia](https://img.shields.io/badge/Pinia-estado-yellow) ![Vitest](https://img.shields.io/badge/tests-522-success) ![Responsive](https://img.shields.io/badge/responsive-768px-blue)

---

## 📚 Índice de la wiki

- **[Instalación y uso](Instalacion-y-uso)** — cómo arrancar el frontend, entrar como administrador y herramientas usadas
- **[Estructura y pantallas](Estructura-y-pantallas)** — carpetas del proyecto, rutas de cada pantalla y el panel de administración
- **[Decisiones técnicas](Decisiones-tecnicas)** — decisiones técnicas y forma de trabajar
- **[Diseño y capturas](Diseno-y-capturas)** — bocetos, mockups y capturas de la app
- **[Diagramas técnicos](Diagramas-tecnicos)** — arquitectura, navegación, casos de uso, secuencias, ER y clases
- **[Tests](Tests)** — unitarios, cobertura y e2e con Playwright
- **[Problemas y próximos pasos](Problemas-y-proximos-pasos)** — limitaciones actuales y mejoras previstas

---

## 📖 Descripción del proyecto

**Acompáñame** resuelve un problema real: encontrar apoyo puntual y de confianza para el cuidado de personas mayores o dependientes, sin necesidad de contratar servicios residenciales completos.

Las **familias** pueden:
- 📝 Registrarse e iniciar sesión
- 🔎 Buscar cuidadores con filtros (ciudad, tipo de cuidado, sexo, servicios, disponibilidad, vehículo, valoración mínima y fechas libres) y consultar su perfil y sus reseñas
- 📋 Enviar solicitudes de servicio y seguir su estado
- 💳 Pagar el servicio una vez que el cuidador lo ha completado (el pago se marca como completado en el backend, se muestra una confirmación y la solicitud pasa a verse como pagada; los datos de la tarjeta son de prueba)
- ⭐ Valorar el servicio una vez completado y ver en el historial qué servicios ya están valorados
- 👤 Editar sus datos de contacto y cambiar la contraseña

Los **cuidadores** pueden:
- 🧑‍⚕️ Registrarse y gestionar su perfil profesional
- 📥 Recibir solicitudes y aceptarlas o rechazarlas
- 👤 Editar sus datos de contacto y cambiar la contraseña

El **administrador** tiene su propio panel (<mark>/admin</mark>), donde puede:
- 📊 Ver un resumen de la actividad: familias, cuidadores, solicitudes, ingresos y valoración media, con gráficos y avisos
- 🚫 Bloquear y desbloquear cuentas de usuario
- 🗑️ Eliminar valoraciones inadecuadas
- 💶 Analizar los pagos: lo cobrado y lo pendiente, con gráficos por mes, por estado, por tipo de cuidado y por cuidador, y una tabla de detalle con filtro y buscador
- 📋 Consultar las solicitudes y filtrarlas por estado, todo en un menú lateral con cuatro secciones (Resumen, Solicitudes, Pagos y Usuarios)

Cualquier visitante puede consultar el **aviso legal** y la **política de privacidad** desde el pie de página.

---

## 🛠 Tecnologías utilizadas

| Categoría | Tecnología |
|---|---|
| 🖖 Framework | Vue 3 (Composition API, <mark>&lt;script setup&gt;</mark>) |
| ⚡ Build tool | Vite 8 |
| 🍍 Estado | Pinia |
| 🧭 Rutas | Vue Router 5 |
| 🔌 Consumo de API | Repository Pattern sobre <mark>fetch</mark> con Basic Auth |
| 🎨 Estilos | CSS puro, BEM y variables CSS |
| 🧪 Tests | Vitest, Vue Test Utils, jsdom |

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
