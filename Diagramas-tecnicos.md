[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-frontend/tree/main/Home) · Diagramas técnicos

# 📊 Diagramas técnicos

## Arquitectura del frontend

```mermaid
---
config:
  layout: dagre
---
flowchart TD
    subgraph UI["🖼️ Vistas (Vue)"]
        Login[LoginView]
        Register[RegisterView]
        Buscar[BuscarView]
        Perfil[PerfilCuidadorView]
        Solicitar[SolicitarServicioView]
        SolFam[SolicitudesFamiliaView]
        Checkout[CheckoutView]
        Valorar[ValorarView]
        Historial[HistorialView]
        SolCui[SolicitudesCuidadorView]
        EditPerfil[EditarPerfilView]
        Cuenta[MiPerfil / EditarDatos / CambiarPassword]
        Calendario[MiCalendarioView]
        Chat[ChatView]
        Sugerencias[EnviarSugerenciaView]
        Recuperar[OlvidePassword / RestablecerPassword]
        Pagos[PagosView]
        Admin[AdminView + 16 componentes del panel]
    end

    subgraph STATE["🗂️ Estado global (Pinia)"]
        AuthStore[authStore]
    end

    subgraph REPO["🔌 Repositories"]
        AuthRepo[AuthRepository]
        RoleRepo[RoleRepository]
        UsuarioRepo[UsuarioRepository]
        CuidadorRepo[CuidadorRepository]
        SolicitudRepo[SolicitudRepository]
        PagoRepo[PagoRepository]
        ValoracionRepo[ValoracionRepository]
        AdminRepo[AdminRepository]
        MensajeRepo[MensajeRepository]
        BloqueRepo[BloqueOcupadoRepository]
        SugerenciaRepo[SugerenciaRepository]
    end

    subgraph API["☁️ Backend API"]
        Spring[Spring Boot REST API]
    end

    Login --> AuthRepo
    Register --> AuthRepo
    Register --> RoleRepo
    Buscar --> CuidadorRepo
    Buscar --> SolicitudRepo
    Perfil --> CuidadorRepo
    Perfil --> ValoracionRepo
    Solicitar --> CuidadorRepo
    Solicitar --> SolicitudRepo
    SolFam --> SolicitudRepo
    SolFam --> PagoRepo
    SolFam --> ValoracionRepo
    Checkout --> PagoRepo
    Valorar --> SolicitudRepo
    Valorar --> ValoracionRepo
    Historial --> SolicitudRepo
    Historial --> ValoracionRepo
    SolCui --> SolicitudRepo
    EditPerfil --> CuidadorRepo
    Cuenta --> UsuarioRepo
    Admin --> AdminRepo
    Admin --> AuthStore
    Calendario --> BloqueRepo
    Calendario --> SolicitudRepo
    Chat --> MensajeRepo
    Chat --> SolicitudRepo
    Sugerencias --> SugerenciaRepo
    Recuperar --> AuthRepo
    Pagos --> PagoRepo

    AuthRepo --> AuthStore
    AuthStore --> UI

    AuthRepo --> Spring
    RoleRepo --> Spring
    UsuarioRepo --> Spring
    CuidadorRepo --> Spring
    SolicitudRepo --> Spring
    PagoRepo --> Spring
    ValoracionRepo --> Spring
    AdminRepo --> Spring
    MensajeRepo --> Spring
    BloqueRepo --> Spring
    SugerenciaRepo --> Spring

    classDef ui fill:#fff0eb,stroke:#e8734a,stroke-width:2px,color:#333;
    classDef state fill:#eaf4ff,stroke:#3a7bd5,stroke-width:2px,color:#333;
    classDef repo fill:#eafbea,stroke:#2ecc71,stroke-width:2px,color:#333;
    classDef api fill:#f5eaff,stroke:#8e44ad,stroke-width:2px,color:#333;

    class Login,Register,Buscar,Perfil,Solicitar,SolFam,Checkout,Valorar,Historial,SolCui,EditPerfil,Cuenta,Calendario,Chat,Sugerencias,Recuperar,Pagos,Admin ui;
    class AuthStore state;
    class AuthRepo,RoleRepo,UsuarioRepo,CuidadorRepo,SolicitudRepo,PagoRepo,ValoracionRepo,AdminRepo,MensajeRepo,BloqueRepo,SugerenciaRepo repo;
    class Spring api;
```

## Flujo de navegación

```mermaid
---
config:
  layout: dagre
---
flowchart LR
    Start([Usuario entra]) --> Landing[Landing]
    Landing --> Login[LoginView]
    Landing --> Register[RegisterView]
    Login -- "no tiene cuenta" --> Register
    Login -- "olvidó la contraseña" --> Recuperar[OlvidePassword y RestablecerPassword]
    Recuperar --> Login
    Register --> Login
    Login -- "autenticado" --> Nav[NavBar]
    Login -- "administrador" --> Admin[AdminView /admin]

    Nav -- "Familia" --> Buscar[BuscarView]
    Nav -- "Familia" --> SolFam[SolicitudesFamiliaView]
    Nav -- "Cuidador" --> SolCui[SolicitudesCuidadorView]
    Nav -- "Cuidador" --> EditPerfil[EditarPerfilView]
    Nav -- "Cuidador" --> Calendario[MiCalendarioView]
    Nav -- "Familia" --> Pagos[PagosView]
    Nav --> Sugerencias[EnviarSugerenciaView]
    SolFam -- "chat" --> Chat[ChatView]
    SolCui -- "chat" --> Chat
    Nav --> Historial[HistorialView]
    Nav --> Cuenta[MiPerfil y datos de la cuenta]

    Buscar --> Perfil[PerfilCuidadorView]
    Perfil --> Solicitar[SolicitarServicioView]
    Solicitar --> Confirm[ConfirmacionView]
    Confirm --> SolFam
    SolFam -- "solicitud completada" --> Checkout[CheckoutView]
    Checkout --> SolFam
    SolFam -- "servicio completado" --> Valorar[ValorarView]
    Historial --> Valorar
    Valorar --> Historial

    classDef entry fill:#fff0eb,stroke:#e8734a,stroke-width:2px;
    classDef nav fill:#eaf4ff,stroke:#3a7bd5,stroke-width:2px;
    classDef view fill:#eafbea,stroke:#2ecc71,stroke-width:2px;

    class Start,Landing,Login,Register,Recuperar entry;
    class Nav nav;
    class Buscar,SolFam,SolCui,EditPerfil,Historial,Cuenta,Perfil,Solicitar,Confirm,Checkout,Valorar,Calendario,Pagos,Sugerencias,Chat,Admin view;
```

## Casos de uso

**<ins>Visitante</ins>**

```mermaid
flowchart LR
    V([Visitante])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Registrarse como Familia o Cuidador])
        U2([Iniciar sesión])
        U3([Ver cuidadores disponibles])
        U4([Filtrar cuidadores])
        U5([Ver perfil de un cuidador])
        U6([Ver reseñas del cuidador])
        U7([Consultar aviso legal, privacidad y términos])
        U8([Recuperar la contraseña por correo])
    end
    V --- U1
    V --- U8
    V --- U2
    V --- U3
    V --- U5
    V --- U7
    U3 -.->|include| U4
    U5 -.->|include| U6
```

**<ins>Familia</ins>**

```mermaid
flowchart LR
    F([Familia])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Ver cuidadores disponibles])
        U4([Filtrar cuidadores, también por fechas libres])
        U5([Ver perfil de un cuidador])
        U6([Ver reseñas del cuidador])
        U7([Solicitar servicio])
        U8([Ver mis solicitudes])
        U9([Pagar solicitud completada])
        U10([Ver historial])
        U11([Valorar al cuidador])
        U12([Editar mis datos de contacto])
        U13([Cambiar contraseña])
        U14([Ver el aviso de solicitudes completadas sin pagar])
        U15([Chatear con el cuidador de una solicitud])
        U16([Buscar cuidadores por distancia])
        U17([Enviar una sugerencia])
    end
    F --- U1
    F --- U2
    F --- U3
    F --- U5
    F --- U7
    F --- U8
    F --- U10
    F --- U12
    F --- U13
    F --- U14
    F --- U15
    F --- U17
    U16 -.->|extend| U3
    U3 -.->|include| U4
    U5 -.->|include| U6
    U7 -.->|include| U5
    U9 -.->|extend| U8
    U11 -.->|extend| U10
```

**<ins>Cuidador</ins>**

```mermaid
flowchart LR
    C([Cuidador])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Editar mi perfil profesional])
        U4([Ver mi perfil público y mis reseñas])
        U5([Ver solicitudes recibidas])
        U6([Aceptar o rechazar solicitud])
        U7([Ver historial])
        U8([Editar mis datos de contacto])
        U9([Cambiar contraseña])
        U10([Marcar servicio como completado])
        U11([Ver el aviso de solicitudes pendientes])
        U12([Llevar mi calendario de tiempo ocupado])
        U13([Importar un calendario .ics])
        U14([Chatear con la familia de una solicitud])
        U15([Enviar una sugerencia])
    end
    C --- U1
    C --- U2
    C --- U3
    C --- U5
    C --- U7
    C --- U8
    C --- U9
    C --- U11
    C --- U12
    C --- U14
    C --- U15
    U13 -.->|extend| U12
    U3 -.->|include| U4
    U6 -.->|extend| U5
    U10 -.->|extend| U5
```

**<ins>Administrador</ins>**

```mermaid
flowchart LR
    A([Administrador])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Cambiar contraseña])
        U4([Ver el resumen de actividad y los avisos])
        U5([Ver los cuidadores mejor valorados])
        U6([Ver las últimas valoraciones])
        U7([Eliminar una valoración inadecuada])
        U8([Ver los usuarios])
        U9([Bloquear o desbloquear una cuenta])
        U10([Ver las solicitudes y filtrarlas por estado])
        U11([Analizar los pagos])
        U12([Leer las sugerencias de los usuarios])
    end
    A --- U1
    A --- U2
    A --- U3
    A --- U4
    A --- U5
    A --- U6
    A --- U8
    A --- U10
    A --- U11
    A --- U12
    U7 -.->|extend| U6
    U9 -.->|extend| U8
```

## Secuencia: registro y login

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant F as Frontend Vue
    participant C as UsuarioController / AuthController
    participant S as UsuarioServiceImpl
    participant D as MySQL (Docker)

    U->>F: Rellena el formulario de registro
    F->>C: GET /api/v1/roles
    C-->>F: Lista de roles (FAMILIA, CUIDADOR)
    F->>C: POST /api/v1/usuarios {nombre, email, telefono, password, roles}
    C->>S: storeEntity(dto)
    S->>S: Cifra la contraseña (BCrypt)
    S->>D: INSERT usuarios y roles_usuarios
    opt El rol es CUIDADOR
        S->>D: INSERT perfilcuidadores (perfil vacío)
    end
    S-->>C: UsuarioDTOResponse
    C-->>F: 201 Created
    U->>F: Inicia sesión
    F->>C: POST /api/v1/login {email, password, captchaToken}
    alt Contraseña incorrecta o cuenta bloqueada
        C-->>F: 401 Unauthorized
        F->>F: Muestra "Email o contraseña incorrectos, o tu cuenta está bloqueada."
    else Credenciales válidas y cuenta activa
        C-->>F: 200 OK {id, username, roles, token JWT}
        F->>F: Pinia guarda la sesión y el token en sessionStorage
    end
```

## Secuencia: solicitar un servicio

```mermaid
sequenceDiagram
    autonumber
    actor Fam as Familia
    actor Cui as Cuidador
    participant F as Frontend Vue
    participant A as API REST (Spring Security)
    participant S as SolicitudServiceImpl
    participant D as MySQL

    Fam->>F: Abre el perfil de un cuidador y pulsa "Solicitar servicio"
    F->>A: GET /api/v1/cuidadores/{id}
    A-->>F: Datos del perfil
    Fam->>F: Rellena fechas, dirección y necesidades, y lo envía
    F->>A: POST /api/v1/solicitudes (Bearer token, rol FAMILIA)
    A->>S: storeEntity(dto)
    S->>D: INSERT solicitudes (estado PENDIENTE)
    A-->>F: 201 Created

    Cui->>F: Abre "Solicitudes recibidas"
    F->>A: GET /api/v1/solicitudes/mis-solicitudes
    A->>S: getMisSolicitudes()
    S-->>F: Solo las suyas (la dirección va vacía mientras no acepte)

    Cui->>F: Pulsa Aceptar
    F->>A: PATCH /api/v1/solicitudes/{id}/estado {ACEPTADA}
    A->>S: cambiarEstado(id, ACEPTADA)
    S->>S: verificarCuidador() y verificarSolapamiento()
    alt Las fechas se cruzan con otro servicio ya aceptado
        S-->>F: 409 Conflict
    else Sin solapamiento
        S->>D: UPDATE estado = ACEPTADA
        S-->>F: 200 OK (la dirección ya se muestra; todavía no hay pago)
    end

    Cui->>F: Tras el servicio, lo marca como completado
    F->>A: PATCH /api/v1/solicitudes/{id}/estado {COMPLETADA}
    A->>S: cambiarEstado(id, COMPLETADA)
    S->>D: UPDATE estado = COMPLETADA
    S->>D: INSERT pagos (PENDIENTE, tarifa del cuidador)

    Fam->>F: Ve la solicitud COMPLETADA y pulsa "Pagar"
    F->>A: PATCH /api/v1/pagos/{id}/pagar
    A->>D: UPDATE pagos COMPLETADO (solo la familia y solo si está PENDIENTE)

    Fam->>F: Ya completado, deja una valoración
    F->>A: POST /api/v1/valoraciones {puntuacion, comentario}
    A->>D: INSERT valoraciones
```

## Secuencia: el administrador usa el panel

```mermaid
sequenceDiagram
    autonumber
    actor Adm as Administrador
    participant V as AdminView
    participant R as AdminRepository
    participant A as API REST (/api/v1/admin)

    Adm->>V: Entra en /admin (el router comprueba el rol ADMIN)
    V->>R: getEstadisticas(), getAvisos(), getMejoresCuidadores(), getUltimasValoraciones(), getUsuarios(), getSolicitudes(), getPagosResumen() y getPagos()
    R->>A: GET /admin/estadisticas, /avisos, /cuidadores/mejor-valorados, /valoraciones/ultimas, /usuarios, /solicitudes, /pagos/resumen y /pagos
    A-->>V: Datos del panel
    V->>V: Reparte los datos por props a los componentes de la sección activa

    Adm->>V: Pulsa Bloquear en un usuario
    V->>R: cambiarActivo(id, false)
    R->>A: PATCH /admin/usuarios/{id}/activo {activo: false}
    alt Funciona
        A-->>V: 200 OK
        V->>R: getUsuarios()
        V->>V: Muestra "Usuario bloqueado." y la fila como Bloqueado
    else Falla
        A-->>V: Error
        V->>V: Muestra el mensaje de error del servidor
    end

    Adm->>V: Pulsa Eliminar en una valoración y confirma "Sí, eliminar"
    V->>R: borrarValoracion(id)
    R->>A: DELETE /admin/valoraciones/{id}
    A-->>V: 204 No Content
    V->>R: Vuelve a pedir valoraciones, cuidadores y estadísticas
    V->>V: Muestra "Valoración eliminada."

    Adm->>V: Elige un estado en el filtro de solicitudes
    V->>R: getSolicitudes(estado)
    R->>A: GET /admin/solicitudes?estado=PENDIENTE
    A-->>V: Solicitudes filtradas
```

## Diagrama Entidad-Relación

Son las entidades del backend, que es lo que guarda la API que consume este frontend.

```mermaid
erDiagram
    USUARIO ||--o| PERFILCUIDADOR : usuario
    SOLICITUD ||--o{ MENSAJE : solicitud
    USUARIO ||--o{ MENSAJE : emisor
    USUARIO ||--o{ PASSWORDRESETTOKEN : usuario
    SOLICITUD ||--o| PAGO : solicitud
    SOLICITUD ||--o| VALORACION : solicitud
    PERFILCUIDADOR ||--o{ BLOQUEOCUPADO : cuidador
    USUARIO ||--o{ SOLICITUD : familia
    PERFILCUIDADOR ||--o{ SOLICITUD : cuidador
    USUARIO ||--o{ SUGERENCIA : usuario
    USUARIO }o--o{ ROLE : roles

    PERFILCUIDADOR {
        Long id PK
        String especialidad
        Integer anosExperiencia
        BigDecimal tarifaHora
        String bio
        boolean tieneVehiculo
        boolean disponibleAhora
        Long usuario_id FK
        String foto
        String tipoCuidado
        String servicios
        String sexo
        String ciudad
        String gruposEdad
        String titulaciones
        String otrasTitulaciones
        Integer recargoPersonaExtra
    }
    MENSAJE {
        Long id PK
        Long solicitud_id FK
        Long emisor_id FK
        String texto
        LocalDateTime fecha
        boolean leido
    }
    PASSWORDRESETTOKEN {
        Long id PK
        String tokenHash
        Long usuario_id FK
        LocalDateTime expiraEn
    }
    PAGO {
        Long id PK
        BigDecimal importe
        String estado
        LocalDate fecha
        Long solicitud_id FK
    }
    VALORACION {
        Long id PK
        String comentario
        Integer puntuacion
        LocalDate fecha
        Long solicitud_id FK
    }
    ROLE {
        Long id PK
        String name
    }
    BLOQUEOCUPADO {
        Long id PK
        Long cuidador_id FK
        LocalDate fecha
        LocalTime horaInicio
        LocalTime horaFin
        String motivo
    }
    SOLICITUD {
        Long id PK
        String tipoCuidado
        String nombrePaciente
        String notas
        Integer edadPaciente
        LocalDate fechaCuidado
        LocalDate fechaFin
        String estado
        Long familia_id FK
        Long cuidador_id FK
        String necesidades
        String direccion
        LocalDateTime fechaCreacion
        LocalDateTime fechaAceptacion
        GrupoEdad grupoEdad
        LocalTime horaInicio
        LocalTime horaFin
        List<PersonaCuidada> personas
    }
    SUGERENCIA {
        Long id PK
        String texto
        LocalDateTime fecha
        Long usuario_id FK
    }
    USUARIO {
        Long id PK
        String nombre
        String email
        String telefono
        String password
        boolean activo
    }
```

## Diagrama de clases

```mermaid
classDiagram
    class PerfilCuidadorEntity {
        -Long id
        -String especialidad
        -Integer anosExperiencia
        -BigDecimal tarifaHora
        -String bio
        -boolean tieneVehiculo
        -boolean disponibleAhora
        -UsuarioEntity usuario
        -String foto
        -String tipoCuidado
        -String servicios
        -String sexo
        -String ciudad
        -String gruposEdad
        -String titulaciones
        -String otrasTitulaciones
        -Integer recargoPersonaExtra
    }
    class MensajeEntity {
        -Long id
        -SolicitudEntity solicitud
        -UsuarioEntity emisor
        -String texto
        -LocalDateTime fecha
        -boolean leido
    }
    class PasswordResetTokenEntity {
        -Long id
        -String tokenHash
        -UsuarioEntity usuario
        -LocalDateTime expiraEn
    }
    class PagoEntity {
        -Long id
        -BigDecimal importe
        -EstadoPago estado
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class ValoracionEntity {
        -Long id
        -String comentario
        -Integer puntuacion
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class RoleEntity {
        -Long id
        -String name
        -Set~UsuarioEntity~ users
    }
    class BloqueOcupadoEntity {
        -Long id
        -PerfilCuidadorEntity cuidador
        -LocalDate fecha
        -LocalTime horaInicio
        -LocalTime horaFin
        -String motivo
    }
    class SolicitudEntity {
        -Long id
        -String tipoCuidado
        -String nombrePaciente
        -String notas
        -Integer edadPaciente
        -LocalDate fechaCuidado
        -LocalDate fechaFin
        -EstadoSolicitud estado
        -UsuarioEntity familia
        -PerfilCuidadorEntity cuidador
        -String necesidades
        -String direccion
        -LocalDateTime fechaCreacion
        -LocalDateTime fechaAceptacion
        -GrupoEdad grupoEdad
        -LocalTime horaInicio
        -LocalTime horaFin
        -List~PersonaCuidada~ personas
    }
    class SugerenciaEntity {
        -Long id
        -String texto
        -LocalDateTime fecha
        -UsuarioEntity usuario
    }
    class UsuarioEntity {
        -Long id
        -String nombre
        -String email
        -String telefono
        -String password
        -Set~RoleEntity~ roles
        -boolean activo
    }
    class EstadoPago {
        <<enumeration>>
        PENDIENTE
        COMPLETADO
        CANCELADO
    }
    class EstadoSolicitud {
        <<enumeration>>
        PENDIENTE
        ACEPTADA
        RECHAZADA
        COMPLETADA
        public boolean puedePasarA(EstadoSolicitud nuevoEstado) {
        return switch (this) {
            case PENDIENTE -> nuevoEstado == ACEPTADA || nuevoEstado == RECHAZADA
        case ACEPTADA -> nuevoEstado == COMPLETADA
        case RECHAZADA
        COMPLETADA -> false
    }

    UsuarioEntity "1" -- "0..1" PerfilCuidadorEntity : usuario
    SolicitudEntity "1" -- "0..*" MensajeEntity : solicitud
    UsuarioEntity "1" -- "0..*" MensajeEntity : emisor
    UsuarioEntity "1" -- "0..*" PasswordResetTokenEntity : usuario
    PagoEntity --> EstadoPago
    SolicitudEntity "1" -- "0..1" PagoEntity : solicitud
    SolicitudEntity "1" -- "0..1" ValoracionEntity : solicitud
    PerfilCuidadorEntity "1" -- "0..*" BloqueOcupadoEntity : cuidador
    SolicitudEntity --> EstadoSolicitud
    UsuarioEntity "1" -- "0..*" SolicitudEntity : familia
    PerfilCuidadorEntity "1" -- "0..*" SolicitudEntity : cuidador
    UsuarioEntity "1" -- "0..*" SugerenciaEntity : usuario
    UsuarioEntity "0..*" -- "0..*" RoleEntity : roles
```

---
[🏠 Volver al índice](Home)
