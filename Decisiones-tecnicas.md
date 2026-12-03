[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Decisiones técnicas

# 🧩 Decisiones técnicas

📄 Documento completo con el proceso y los problemas encontrados: [docs/decisiones-tecnicas.pdf](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/decisiones-tecnicas.pdf)

🎨 **BEM + variables CSS globales.** Se adoptó esta convención de nomenclatura (<mark>bloque__elemento--modificador</mark>) junto con variables centralizadas en <mark>:root</mark> para los colores, radios de borde, sombras y espaciados. Esto evita repetir valores sueltos por todo el proyecto y facilita que un cambio de diseño (por ejemplo, el color de acento) se propague automáticamente a todas las vistas sin tener que editarlas una a una.

🧭 **Componente <mark>NavBar</mark> compartido.** Para no repetir la navegación en cada vista, se refactorizó en un único componente incluido en <mark>App.vue</mark>. Muestra distintos enlaces según el rol del usuario (Familia ve "Buscar", Cuidador no, y el Administrador solo ve "Panel", "Cambiar contraseña" y "Cerrar sesión"), y a los visitantes sin sesión les ofrece "Iniciar sesión" y "Registrarme", que se ocultan en las propias pantallas de login y registro.

🔌 **Repository Pattern para el consumo de la API.** Cada recurso tiene su propio repositorio (<mark>UsuarioRepository</mark>, <mark>SolicitudRepository</mark>, <mark>MensajeRepository</mark>, etc.) que extiende de una clase base (<mark>Repository.js</mark>) con los métodos genéricos <mark>get</mark>/<mark>post</mark>/<mark>put</mark>/<mark>patch</mark>/<mark>delete</mark>. Esta clase base añade sola la cabecera <mark>Authorization: Bearer</mark> con el token JWT y traduce los errores del servidor, así que ninguna vista tiene que repetir ese código. Las vistas nunca llaman a <mark>fetch</mark> directamente, y en los tests basta con simular el repositorio.

🍍 **Estado de sesión con Pinia.** El store <mark>useAuthStore</mark> guarda <mark>id</mark>, <mark>email</mark>, <mark>rol</mark> y el <mark>token</mark> del usuario autenticado (en <mark>sessionStorage</mark>, así sobreviven a las recargas pero se borran al cerrar la pestaña), con acciones <mark>login()</mark> y <mark>logout()</mark>. La contraseña no se guarda nunca. La foto del perfil se guarda solo en memoria porque puede ser grande. Así cualquier vista puede consultar el rol o los datos del usuario activo, por ejemplo para decidir qué enlaces enseña la barra de navegación o qué rutas deja abrir el router.

🃏 **Componente <mark>SolicitudCard</mark> reutilizable.** La tarjeta que muestra una solicitud (familia/cuidador, tipo de cuidado, fecha, notas y estado) se repetía casi de forma idéntica en las vistas de "Solicitudes recibidas" y "Solicitudes enviadas", con la única diferencia de mostrar o no los botones de Aceptar/Rechazar. Se refactorizó en un componente único que recibe esos datos por _props_, evitando duplicar el HTML y el CSS en dos archivos.

✅ **Validación de formularios.** Los formularios de Login, Registro, Solicitud de servicio y Valoración comprueban que los campos obligatorios no estén vacíos antes de enviar la petición, mostrando un mensaje de error visible en caso contrario. Además, cada llamada a la API está envuelta en <mark>try/catch</mark> para mostrar un mensaje de error legible si el backend responde con un fallo, en lugar de dejar la interfaz colgada o en blanco.

⚡ **Vistas interactivas.** Varias vistas incluyen lógica funcional más allá de la maqueta visual: el cambio de estado de una solicitud (Aceptar/Rechazar) actualiza la interfaz al instante gracias a <mark>ref()</mark>, el selector de rol en el registro usa _class binding_ dinámico (<mark>:class</mark>), y el selector de estrellas en la valoración es completamente interactivo.

🔎 **Filtros de búsqueda en el navegador.** La lista de cuidadores se carga una vez y los filtros (ciudad, tipo de cuidado, sexo, servicios, disponibilidad, vehículo y valoración mínima) se aplican con una propiedad <mark>computed</mark>. Así la lista se actualiza al instante y sin pedir nada más al servidor, algo razonable con el volumen de datos de este proyecto.

📅 **Filtro por fechas con ayuda del backend.** Saber si un cuidador está libre depende de las solicitudes de todas las familias, y eso solo lo sabe el servidor. Por eso, al elegir las fechas, un <mark>watch</mark> llama a <mark>GET /solicitudes/cuidadores-ocupados</mark> y guarda los ids de los cuidadores ocupados; la propiedad <mark>computed</mark> de los filtros los oculta. Si la fecha de fin es anterior a la de inicio se avisa sin llamar al servidor, y si la llamada falla se muestra un mensaje en vez de dejar la lista rota.

🗂️ **Catálogo de cuidados en un solo archivo.** <mark>catalogoCuidados.js</mark> guarda cada servicio con su código (lo que se guarda en la base de datos) y su nombre (lo que se ve en pantalla). Lo usan el perfil del cuidador y el formulario de solicitud, y así no se repiten las listas ni los textos.

⭐ **Reseñas del cuidador desde un endpoint público.** El perfil público de un cuidador carga sus valoraciones con <mark>GET /valoraciones/cuidador/{id}</mark> y las muestra en una ventana. El listado general de valoraciones (<mark>GET /valoraciones</mark>) solo devuelve las del usuario con sesión, porque el filtrado se hace en el backend y no en el frontend.

⚖️ **Pie de página y páginas legales.** Un componente <mark>AppFooter</mark> compartido enlaza el aviso legal, la política de privacidad y los términos y condiciones desde todas las pantallas, como se espera de una web real.

🧹 **Refactorizar sin cambiar el comportamiento.** Después de la entrega se renombraron las carpetas de las vistas al inglés (<mark>family</mark>, <mark>caregiver</mark>, <mark>common</mark>) y se amplió el conjunto de tests. Cada paso se hizo en su propia rama y su propio commit, y los tests siguen en verde.

📱 **Diseño responsive con media queries.** Todas las vistas incluyen ajustes para pantallas móviles (principalmente en el punto de corte de 768px), transformando disposiciones en columnas (grid, flex en fila) a disposiciones apiladas verticales, y reduciendo espaciados para aprovechar mejor el espacio disponible.

## 🛡 Decisiones del panel de administración

🧱 **Un componente por bloque del panel.** En vez de una vista gigante, <mark>AdminView</mark> reparte los datos por _props_ a dieciséis componentes pequeños (<mark>AdminMenu</mark>, <mark>AdminAvisos</mark>, <mark>AdminTarjetas</mark>, <mark>AdminBarras</mark>, <mark>AdminPagos</mark>, <mark>AdminCuidadores</mark>, <mark>AdminValoraciones</mark>, <mark>AdminUsuarios</mark>, <mark>AdminSolicitudes</mark> y los cuatro de la sección Pagos: <mark>AdminPagosTarjetas</mark>, <mark>AdminPagosMeses</mark>, <mark>AdminPagosBarras</mark> y <mark>AdminPagosTabla</mark>) que avisan con eventos. Solo la vista habla con la API, así cada componente es fácil de probar con datos de ejemplo.

🗂️ **Una sección a la vez.** El panel se divide en Resumen, Solicitudes, Pagos, Usuarios y Sugerencias con un menú lateral (en móvil, una fila de pestañas). La vista guarda en una variable qué sección se ve y pinta solo esa con <mark>v-if</mark>. Los datos se cargan una sola vez al entrar, así que cambiar de sección es instantáneo y no hace más peticiones. Se eligió una sola vista y no rutas distintas (por ejemplo <mark>/admin/usuarios</mark>) por sencillez: una única vista habla con la API.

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

## 🔑 Decisiones de seguridad y sesión

🔑 **Sesión con JWT en <mark>sessionStorage</mark>.** El login devuelve un token que se guarda en <mark>sessionStorage</mark> (se borra al cerrar la pestaña) y se manda en cada petición. Si el servidor responde <mark>401</mark> con una sesión abierta (token caducado o cuenta bloqueada), el repositorio base borra la sesión y lleva al usuario al login. Antes se usaba Basic Auth, que enviaba la contraseña en cada petición.

🛡️ **CAPTCHA como componente opcional.** <mark>CaptchaTurnstile</mark> solo se muestra si existe la variable <mark>VITE_TURNSTILE_SITE_KEY</mark>. Sin ella no sale nada y los formularios funcionan como siempre, así que en desarrollo y en los tests no hace falta ninguna clave. La clave del sitio es pública; el secreto vive solo en el backend.

🔁 **Recuperar la contraseña sin revelar nada.** La pantalla «He olvidado mi contraseña» muestra siempre el mismo mensaje exista o no el correo, igual que el backend, y el enlace del correo es de un solo uso.

💪 **Contraseña segura comprobada en el navegador.** <mark>validarPassword.js</mark> usa la misma regla que el backend y el formulario va enseñando qué falta, para que la persona no se entere de los requisitos solo cuando el servidor rechaza el registro.

🚪 **Cerrar sesiones y descargar mis datos, en Cambiar contraseña.** La pantalla <mark>CambiarPasswordView</mark> tiene dos tarjetas: «Tus datos», que descarga el JSON de <mark>GET /usuarios/{id}/mis-datos</mark>, y «Tus sesiones abiertas», que pide confirmación y llama a <mark>POST /usuarios/{id}/cerrar-sesiones</mark>. Después de cerrar todas las sesiones, la persona vuelve al login.

⚖️ **Textos legales de una intermediaria.** Los Términos, el Aviso legal y la Privacidad dicen que Acompáñame conecta a familias y personas cuidadoras, que estas son profesionales independientes y que la app no es un servicio sanitario ni de urgencias. El porcentaje de la tarifa de servicio vive en un solo sitio (<mark>utils/tarifaDeServicio.js</mark>) y los Términos lo enseñan con un ejemplo calculado con <mark>formatearEuros</mark>. Mientras no haya cobro real, es una propuesta y no se cobra nada.

✅ **Consentimiento explícito en la solicitud.** Para enviar una solicitud hay que marcar una casilla que nunca viene marcada de inicio, con enlace a la Privacidad en una pestaña nueva (así no se pierde lo escrito). <mark>validarSolicitud</mark> comprueba la casilla y el formulario manda <mark>consentimiento: true</mark>. Se quitó el cuadro de texto libre «Información sobre la persona cuidada» para no recoger datos de salud sin necesidad; quedan solo las casillas de necesidades.

✅ **Datos mínimos de la persona cuidada.** El formulario de solicitud pide solo el nombre de pila (sin apellidos), «planta y habitación» en un hospital (sin el servicio o área, que ya revela información de salud) y las necesidades como «Ayuda que necesita (opcional)», con un aviso de que no hace falta indicar enfermedades ni diagnósticos. Al eliminar la cuenta de una familia, el back borra además esos datos de sus solicitudes (ver Privacidad, sección 7). Pendiente opcional: redactar como tareas las opciones del catálogo más cercanas a un diagnóstico («Deterioro cognitivo», «Cuidados paliativos»); el catálogo es compartido con el perfil de la persona cuidadora.

✅ **Avisos en el texto libre.** El chat y el comentario de las valoraciones son texto libre y no se pueden filtrar, así que se avisa donde se escribe: en el chat, de que no se compartan diagnósticos, informes ni datos bancarios; en Valorar, de que el comentario es público y no lleva datos de salud ni nombres de otras personas. La Privacidad lo explica, nombra a Google Maps como tercero del enlace «Ver en el mapa» (solo recibe la dirección cuando se pulsa) y adelanta que, cuando haya servidor, correo o pagos reales, se nombrarán esos proveedores.

## 🗓️ Decisiones del calendario, la solicitud y el chat

🧮 **La lógica de fechas y horas, en funciones puras.** Todo lo que calcula el calendario (qué color tiene un día, los huecos libres, los turnos de noche que acaban al día siguiente) está en <mark>utils/calendario.js</mark> y <mark>utils/turnos.js</mark>. Los componentes solo pintan. Es lo que más se rompe con una hora mal puesta, así que tiene muchos tests.

📥 **Importar <mark>.ics</mark> en el navegador, con resumen.** El archivo se lee en el navegador y se manda al backend, que devuelve cuántos eventos entraron, cuántos estaban duplicados y cuántos se omitieron (repetidos, cancelados, marcados como libres o pasados). La persona ve ese resumen y no se queda con la duda de qué ha pasado.

🔄 **Sincronizar con otro calendario, en un solo sentido.** La dirección secreta <mark>.ics</mark> es de solo lectura, así que la app lee el calendario de Google, Outlook o iCloud pero nunca escribe en él. Se eligió así para no pedir acceso a la cuenta de la persona (OAuth, que además exigiría la verificación de la app por Google y una política de privacidad). Lo que se apunta en la app no aparece en el calendario externo, y un bloque sincronizado que se borra aquí vuelve en la siguiente lectura mientras la cita siga allí. La pantalla lee sola al abrirse si hace más de 5 minutos de la última lectura, y el servidor lo hace cada 15 minutos.

👨‍👩‍👧 **Hasta cinco personas por solicitud.** La solicitud permite añadir personas, cada una con su nombre, edad y grupo de edad (<mark>SelectorGrupos</mark>). Las funciones de <mark>personasSolicitud.js</mark> unen los nombres y resumen el grupo, y siguen funcionando con las solicitudes antiguas de una sola persona.

💶 **Precio estimado antes de enviar.** <mark>estimacionImporte.js</mark> calcula en el navegador un precio orientativo (horas × tarifa, más el recargo por personas extra). Es solo una ayuda: el importe real lo calcula siempre el backend.

💬 **Chat por consulta periódica.** El chat pregunta cada pocos segundos por los mensajes nuevos (<mark>?desde=</mark>), en vez de usar WebSockets. Es lo más sencillo y suficiente para este volumen. La barra de navegación enseña un contador de mensajes sin leer.

📍 **El mapa se abre en un enlace.** La dirección de la solicitud abre un mapa externo (<mark>enlaceMapa.js</mark>), sin cargar ninguna librería de mapas.

📏 **Búsqueda por distancia con ayuda del backend.** «Cuidadores cerca de mí» pide al backend las distancias (<mark>GET /cuidadores/cerca</mark>) y el navegador ordena la lista. Si no se encuentra el lugar, se avisa en lugar de ordenar con datos falsos.

🖼️ **Las fotos se reducen en el navegador.** <mark>reducirImagen.js</mark> baja el tamaño de la foto antes de subirla, y el backend vuelve a comprobar el tamaño y el tipo real de imagen.

## 🎨 Decisiones del diseño de cristal

🪟 **Un fondo y una tarjeta compartidos por todas las pantallas.** Dos clases globales en <mark>base.css</mark> dan el mismo aspecto a toda la app: <mark>.pantalla</mark> (fondo animado de degradados coral y verde) y <mark>.tarjeta-cristal</mark> (tarjeta translúcida con desenfoque, franja de color arriba y un brillo verde que sigue al ratón). Antes cada vista tenía su fondo y sus tarjetas. Se hizo primero en Buscar y luego se extendió a todas las vistas.

🎨 **Un color por estado.** Pendiente en coral, aceptada en verde, completada en azul y rechazada en gris apagado, y cada estado lleva además un icono (⏳ ✔ 🎉 ✕) para que no dependa solo del color. Así se distinguen las solicitudes a simple vista.

🧊 **Las tarjetas con formularios no se levantan al pasar el ratón.** El efecto de levantarse y brillar queda bien en una lista, pero molesta mientras se escribe, así que en tarjetas con formularios, chat o texto largo se apaga.

🪟 **Los diálogos van fuera del desenfoque.** Un elemento con <mark>backdrop-filter</mark> convierte en su «contenedor» a cualquier hijo con <mark>position: fixed</mark>, y el diálogo se quedaría encerrado en la tarjeta. Por eso las tarjetas que contienen una ventana (como la de «Ver detalles») no llevan desenfoque, y en las páginas legales la clase <mark>.pantalla</mark> va en un contenedor exterior.

🐢 **Movimiento que se puede apagar.** Todas las animaciones respetan <mark>prefers-reduced-motion</mark> y los efectos de ratón solo se activan con ratón (<mark>@media (hover: hover)</mark>).

🧪 **El diseño también se prueba.** Una serie de tests (<mark>src/tests/styles/</mark>) lee los archivos y comprueba que cada pantalla usa las clases y los colores previstos, para que un retoque no deshaga el diseño sin que nadie se dé cuenta.

# 🔄 Metodología de trabajo

El desarrollo siguió un enfoque iterativo: primero se construyó la estructura HTML de cada vista con datos de ejemplo, después se aplicaron los estilos comparando visualmente con el prototipo de diseño, posteriormente se refactorizó el CSS a BEM con variables globales, y finalmente se sustituyeron los datos de ejemplo por llamadas reales a la API REST a través del Repository Pattern, una vez que el backend estuvo disponible.

La gestión del proyecto se organizó en **JIRA** (proyecto <mark>ACOM</mark>) con 9 épicas, 19 historias de usuario redactadas con criterios de aceptación en formato Gherkin (Given/When/Then), 120 tareas técnicas y 6 sprints entre agosto y octubre de 2026. El control de versiones se llevó con commits descriptivos en inglés, agrupados por unidad funcional (una vista, un bloque de responsive, un refactor concreto, un archivo de test).

🔗 Tablero de JIRA: https://saludosalamanecer-1780468848301.atlassian.net/jira/software/projects/ACOM/boards/34/timeline?rangeMode=MONTHS

![Cronograma de JIRA](https://github.com/AndreaVaGo/acompaname-frontend/blob/main/docs/jira/jira-cronograma.png?raw=true)

---
[🏠 Volver al índice](Home)
