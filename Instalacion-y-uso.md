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
> Para que funcione completamente, el backend debe estar arrancado en <mark>http://localhost:8080</mark> (ver el README del repositorio de backend).

| Comando | Descripción |
|---|---|
| <mark>npm run dev</mark> | Servidor de desarrollo |
| <mark>npm run build</mark> | Build de producción |
| <mark>npm run preview</mark> | Previsualizar el build |
| <mark>npm run test:unit</mark> | Ejecutar los tests unitarios |
| <mark>npm run test:coverage</mark> | Tests unitarios con informe de cobertura (en <mark>coverage/index.html</mark>) |
| <mark>npm run test:e2e</mark> | Tests e2e con Playwright (necesitan el backend arrancado) |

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