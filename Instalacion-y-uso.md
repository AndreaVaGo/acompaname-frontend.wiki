[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Instalación y uso

# 🚀 Instalación y uso

```bash
# Clonar el repositorio
git clone https://github.com/AndreaVaGo/acompaname-frontend.git

# Entrar en la carpeta del proyecto
cd acompaname-frontend

# Instalar las dependencias
npm install

# Arrancar el servidor de desarrollo
npm run dev
```

La aplicación quedará disponible en <mark>http://localhost:5173</mark> 🎉.

> [!IMPORTANT]
> Para que funcione completamente, el backend debe estar arrancado en <mark>http://localhost:8080</mark> (ver el README del repositorio de backend). Para entrar como administrador, el backend tiene que haberse arrancado con las variables <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark>.

| Comando | Descripción |
|---|---|
| <mark>npm run dev</mark> | Servidor de desarrollo |
| <mark>npm run build</mark> | Build de producción |
| <mark>npm run preview</mark> | Previsualizar el build |
| <mark>npm run test:unit</mark> | Ejecutar los tests unitarios |
| <mark>npm run test:coverage</mark> | Tests unitarios con informe de cobertura (en <mark>coverage/index.html</mark>) |
| <mark>npm run test:e2e</mark> | Tests e2e con Playwright (necesitan el backend arrancado) |

# ⚙️ Configuración

Copia <mark>.env.example</mark> como <mark>.env.local</mark> y cámbialo si lo necesitas. Las dos variables son opcionales en desarrollo.

| Variable | Valor por defecto | Para qué sirve |
|---|---|---|
| <mark>VITE_API_URL</mark> | <mark>http://localhost:8080/api/v1</mark> | Dirección de la API del backend |
| <mark>VITE_TURNSTILE_SITE_KEY</mark> | _(vacío)_ | Clave **pública** del sitio de Cloudflare Turnstile. Si está vacía, no se muestra el CAPTCHA en el registro ni en el login |

Vite mete estos valores en el código al compilar, así que hay que definirlos al ejecutar <mark>npm run build</mark>.

## 🤖 CAPTCHA

El CAPTCHA protege el registro y el login y hay que activarlo en **los dos lados**:

1. **Frontend:** definir <mark>VITE_TURNSTILE_SITE_KEY</mark>.
2. **Backend:** definir <mark>CAPTCHA_ENABLED=true</mark> y <mark>CAPTCHA_SECRET</mark>.

Para probarlo en local sin cuenta de Cloudflare se pueden usar sus claves de prueba: la clave del sitio <mark>1x00000000000000000000AA</mark> en el frontend y el secreto <mark>1x0000000000000000000000000000000AA</mark> en el backend (las dos siempre pasan). En producción hay que crear un sitio de Turnstile de verdad y usar sus claves.

# 🛡 Entrar como administrador

El administrador no se registra desde la web: lo crea el **backend** al arrancar. Para poder entrar en el panel:

1. Arranca el backend definiendo antes dos variables de entorno, <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark> (los comandos exactos están en el apartado «Crear el administrador» de la wiki del backend).
2. En el frontend, inicia sesión en <mark>/login</mark> con ese email y esa contraseña.
3. Te lleva directamente al panel (<mark>/admin</mark>).

Si el backend se arranca sin esas variables, no existe ningún administrador y no se puede entrar en el panel.

# 🧰 Herramientas

- 💻 Visual Studio Code
- 🖖 Vue 3 (Composition API)
- 🍍 Pinia
- 🧭 Vue Router
- ⚡ Vite
- ✅ Vitest + Vue Test Utils
- 🎭 Playwright (tests e2e)
- 📮 Postman (pruebas de integración con el backend)
- 🗄️ DBeaver (inspección de la base de datos durante el desarrollo)
- 📋 JIRA (gestión del proyecto)

---
[🏠 Volver al índice](Home)