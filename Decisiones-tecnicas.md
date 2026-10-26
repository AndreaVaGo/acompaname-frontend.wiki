[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Decisiones técnicas

# 🧩 Decisiones técnicas

📄 Documento completo con el proceso y los problemas encontrados: [docs/decisiones-tecnicas.pdf](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/decisiones-tecnicas.pdf)

🎨 **BEM + variables CSS globales.** Se adoptó esta convención de nomenclatura (<mark>bloque__elemento--modificador</mark>) junto con variables centralizadas en <mark>:root</mark> para los colores, radios de borde, sombras y espaciados. Esto evita repetir valores sueltos por todo el proyecto y facilita que un cambio de diseño (por ejemplo, el color de acento) se propague automáticamente a todas las vistas sin tener que editarlas una a una.

🧭 **Componente <mark>NavBar</mark> compartido.** Para no repetir la navegación en cada vista, se refactorizó en un único componente incluido en <mark>App.vue</mark>. Muestra distintos enlaces según el rol del usuario (Familia ve "Buscar", Cuidador no, y el Administrador solo ve "Panel", "Cambiar contraseña" y "Cerrar sesión"), y a los visitantes sin sesión les ofrece "Iniciar sesión" y "Registrarme", que se ocultan en las propias pantallas de login y registro.

🔌 **Repository Pattern para el consumo de la API.** Cada entidad tiene su propio repositorio (<mark>UsuarioRepository</mark>, <mark>SolicitudRepository</mark>, etc.) que extiende de una clase base (<mark>Repository.js</mark>) con los métodos genéricos <mark>get</mark>/<mark>post</mark>/<mark>put</mark>/<mark>delete</mark>. Esta clase base añade automáticamente las cabeceras de autenticación (Basic Auth, leyendo las credenciales guardadas en <mark>sessionStorage</mark> tras el login), de forma que las vistas nunca gestionan la autenticación directamente, solo llaman a métodos de negocio como <mark>getMiPerfil()</mark> o <mark>getMisSolicitudes()</mark>. Este patrón también simplifica el testing: los componentes se testean mockeando únicamente el repositorio correspondiente (<mark>vi.spyOn(Repository.prototype, "metodo")</mark>), sin necesidad de levantar el backend real durante los tests.

🍍 **Estado de sesión con Pinia.** El store <mark>useAuthStore</mark> guarda <mark>id</mark>, <mark>email</mark>, <mark>rol</mark> y <mark>credenciales</mark> del usuario autenticado (persistidos en <mark>sessionStorage</mark> para sobrevivir recargas de página), con acciones <mark>login()</mark> y <mark>logout()</mark>. Esto permite que cualquier vista consulte el rol o los datos del usuario activo — por ejemplo, para mostrar u ocultar el botón "Solicitar servicio" en el perfil de un cuidador según si quien lo visualiza es una familia o otro cuidador.

🃏 **Componente <mark>SolicitudCard</mark> reutilizable.** La tarjeta que muestra una solicitud (familia/cuidador, tipo de cuidado, fecha, notas y estado) se repetía casi de forma idéntica en las vistas de "Solicitudes recibidas" y "Solicitudes enviadas", con la única diferencia de mostrar o no los botones de Aceptar/Rechazar. Se refactorizó en un componente único que recibe esos datos por _props_, evitando duplicar el HTML y el CSS en dos archivos.

✅ **Validación de formularios.** Los formularios de Login, Registro, Solicitud de servicio y Valoración comprueban que los campos obligatorios no estén vacíos antes de enviar la petición, mostrando un mensaje de error visible en caso contrario. Además, cada llamada a la API está envuelta en <mark>try/catch</mark> para mostrar un mensaje de error legible si el backend responde con un fallo, en lugar de dejar la interfaz colgada o en blanco.

⚡ **Vistas interactivas.** Varias vistas incluyen lógica funcional más allá de la maqueta visual: el cambio de estado de una solicitud (Aceptar/Rechazar) actualiza la interfaz al instante gracias a <mark>ref()</mark>, el selector de rol en el registro usa _class binding_ dinámico (<mark>:class</mark>), y el selector de estrellas en la valoración es completamente interactivo.

🔎 **Filtros de búsqueda en el navegador.** La lista de cuidadores se carga una vez y los filtros (ciudad, tipo de cuidado, sexo, servicios, disponibilidad, vehículo y valoración mínima) se aplican con una propiedad <mark>computed</mark>. Así la lista se actualiza al instante y sin pedir nada más al servidor, algo razonable con el volumen de datos de este proyecto.

📅 **Filtro por fechas con ayuda del backend.** Saber si un cuidador está libre depende de las solicitudes de todas las familias, y eso solo lo sabe el servidor. Por eso, al elegir las fechas, un <mark>watch</mark> llama a <mark>GET /solicitudes/cuidadores-ocupados</mark> y guarda los ids de los cuidadores ocupados; la propiedad <mark>computed</mark> de los filtros los oculta. Si la fecha de fin es anterior a la de inicio se avisa sin llamar al servidor, y si la llamada falla se muestra un mensaje en vez de dejar la lista rota.

🗂️ **Catálogo de cuidados en un solo archivo.** <mark>catalogoCuidados.js</mark> guarda cada servicio con su código (lo que se guarda en la base de datos) y su nombre (lo que se ve en pantalla). Lo usan el perfil del cuidador y el formulario de solicitud, y así no se repiten las listas ni los textos.

⭐ **Reseñas del cuidador desde un endpoint público.** El perfil público de un cuidador carga sus valoraciones con <mark>GET /valoraciones/cuidador/{id}</mark> y las muestra en una ventana. El listado general de valoraciones (<mark>GET /valoraciones</mark>) solo devuelve las del usuario con sesión, porque el filtrado se hace en el backend y no en el frontend.

⚖️ **Pie de página y páginas legales.** Un componente <mark>AppFooter</mark> compartido enlaza el aviso legal y la política de privacidad desde todas las pantallas, como se espera de una web real.

🧹 **Refactorizar sin cambiar el comportamiento.** Después de la entrega se renombraron las carpetas de las vistas al inglés (<mark>family</mark>, <mark>caregiver</mark>, <mark>common</mark>) y se amplió el conjunto de tests. Cada paso se hizo en su propia rama y su propio commit, y los tests siguen en verde.

📱 **Diseño responsive con media queries.** Todas las vistas incluyen ajustes para pantallas móviles (principalmente en el punto de corte de 768px), transformando disposiciones en columnas (grid, flex en fila) a disposiciones apiladas verticales, y reduciendo espaciados para aprovechar mejor el espacio disponible.

## 🛡 Decisiones del panel de administración

🧱 **Un componente por bloque del panel.** En vez de una vista gigante, <mark>AdminView</mark> reparte los datos por _props_ a trece componentes pequeños (<mark>AdminMenu</mark>, <mark>AdminAvisos</mark>, <mark>AdminTarjetas</mark>, <mark>AdminBarras</mark>, <mark>AdminPagos</mark>, <mark>AdminCuidadores</mark>, <mark>AdminValoraciones</mark>, <mark>AdminUsuarios</mark>, <mark>AdminSolicitudes</mark> y los cuatro de la sección Pagos: <mark>AdminPagosTarjetas</mark>, <mark>AdminPagosMeses</mark>, <mark>AdminPagosBarras</mark> y <mark>AdminPagosTabla</mark>) que avisan con eventos. Solo la vista habla con la API, así cada componente es fácil de probar con datos de ejemplo.

🗂️ **Una sección a la vez.** El panel se divide en Resumen, Solicitudes, Pagos y Usuarios con un menú lateral (en móvil, una fila de pestañas). La vista guarda en una variable qué sección se ve y pinta solo esa con <mark>v-if</mark>. Los datos se cargan una sola vez al entrar, así que cambiar de sección es instantáneo y no hace más peticiones. Se eligió una sola vista y no rutas distintas (por ejemplo <mark>/admin/usuarios</mark>) por sencillez: una única vista habla con la API.

💶 **La sección Pagos solo dibuja; los cálculos los hace el backend.** El backend devuelve ya calculados los totales, los porcentajes, los últimos seis meses y el ranking de cuidadores (<mark>GET /admin/pagos/resumen</mark>), y aparte el detalle con filtro por estado (<mark>GET /admin/pagos</mark>). El frontend solo reparte esos datos a cuatro componentes, así no se repiten cuentas en dos sitios.

♻️ **Se reutiliza <mark>AdminBarras</mark> para «Estado de los pagos».** Cobrados, pendientes y cancelados son tres filas con una cantidad, igual que «Solicitudes por estado», así que no hizo falta un componente nuevo.

🔎 **Estado en el servidor, búsqueda en el navegador.** Al elegir un estado en la tabla de pagos se vuelven a pedir los pagos al backend (<mark>?estado=</mark>); el buscador por familia o cuidador filtra en el navegador la lista que ya está cargada.

📊 **Gráficos hechos con CSS, sin librerías.** Las barras son bloques con un ancho en porcentaje. Así no se añade ninguna dependencia nueva y el panel carga igual de rápido.

🗑️ **Confirmación en la propia fila al eliminar una valoración.** En vez de una ventana emergente del navegador (que bloquea la página y es difícil de probar), el botón Eliminar cambia a la pregunta «¿Eliminar esta valoración?» con los botones «Sí, eliminar» y «Cancelar» en la misma fila.

🔄 **Recargar solo lo que cambia.** Al bloquear a un usuario solo se vuelve a pedir la lista de usuarios; al borrar una valoración se recargan sus listas, la nota de los cuidadores y las estadísticas, porque la media cambia.

📱 **Tablas que se convierten en tarjetas en móvil.** Con un atributo <mark>data-label</mark> en cada celda y CSS (<mark>td::before</mark>), la misma tabla se ve como tarjetas por debajo de 640 px, sin duplicar el contenido en el HTML. Antes se probó que la tabla se deslizara hacia los lados, pero el botón Bloquear quedaba fuera de la pantalla.

🔒 **El administrador no puede bloquearse a sí mismo, ni en el backend ni en el frontend.** En su propia fila no hay botón, solo «Tú». El servidor lo rechaza además con <mark>403</mark> por si alguien llama a la API directamente.

🙈 **El menú del administrador es más corto.** Solo tiene Panel, Cambiar contraseña y Cerrar sesión: no lleva «Mi perfil» ni «Editar mis datos», para que el email del administrador (que se crea desde el backend) no se pueda cambiar desde la web.

💶 **Utilidades pequeñas y probadas.** <mark>formatearEuros</mark> (1.234,50 €) y <mark>mensajeDeError</mark> (el mensaje del servidor o uno por defecto) evitan repetir ese código en cada componente y tienen sus propios tests.

# 🔄 Metodología de trabajo

El desarrollo siguió un enfoque iterativo: primero se construyó la estructura HTML de cada vista con datos de ejemplo, después se aplicaron los estilos comparando visualmente con el prototipo de diseño, posteriormente se refactorizó el CSS a BEM con variables globales, y finalmente se sustituyeron los datos de ejemplo por llamadas reales a la API REST a través del Repository Pattern, una vez que el backend estuvo disponible.

La gestión del proyecto se organizó en **JIRA** (proyecto <mark>ACOM</mark>) con 9 épicas, 19 historias de usuario redactadas con criterios de aceptación en formato Gherkin (Given/When/Then), 120 tareas técnicas y 6 sprints entre agosto y octubre de 2026. El control de versiones se llevó con commits descriptivos en inglés, agrupados por unidad funcional (una vista, un bloque de responsive, un refactor concreto, un archivo de test).

🔗 Tablero de JIRA: https://saludosalamanecer-1780468848301.atlassian.net/jira/software/projects/ACOM/boards/34/timeline?rangeMode=MONTHS

![Cronograma de JIRA](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/jira/jira-cronograma.png?raw=true)

---
[🏠 Volver al índice](Home)
