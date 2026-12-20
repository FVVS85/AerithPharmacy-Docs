# 🏥 AerithPharmacy — Documentación Técnica y Arquitectónica del Sistema

> **Versión:** 1.0.0  
> **Estado:** En Producción / Desarrollo Activo  
> **Frontend URL (Producción):** [https://farmaciaaerith.netlify.app](https://farmaciaaerith.netlify.app)  
> **Entorno:** FastAPI (Python 3.12+) + Django ORM + Angular (v22+) + PostgreSQL / SQLite  

---

## 📑 Tabla de Contenidos
1. [Visión General y Propósito del Proyecto](#1-visión-general-y-propósito-del-proyecto)
2. [Alcance Funcional y Módulos de Negocio](#2-alcance-funcional-y-módulos-de-negocio)
3. [Stack Tecnológico](#3-stack-tecnológico)
4. [Arquitectura de Software por Capas](#4-arquitectura-de-software-por-capas)
   - [4.1 Arquitectura del Backend (FastAPI + Django ORM)](#41-arquitectura-del-backend-fastapi--django-orm)
   - [4.2 Arquitectura del Frontend (Angular v22+)](#42-arquitectura-del-frontend-angular-v22)
5. [Estrategia de Autenticación, Sesión Única, Polling y Cookies](#5-estrategia-de-autenticación-sesión-única-polling-y-cookies)
   - [5.1 Mecanismo de Sesión Única (Single Active Session)](#51-mecanismo-de-sesión-única-single-active-session)
   - [5.2 Polling / Heartbeat de Sesión en Frontend (cada 30s)](#52-polling--heartbeat-de-sesión-en-frontend-cada-30s)
   - [5.3 Configuración Técnica de Cookies y Seguridad Cross-Site](#53-configuración-técnica-de-cookies-y-seguridad-cross-site)
6. [Manejo de Transacciones y Reglas Críticas de Negocio](#6-manejo-de-transacciones-y-reglas-críticas-de-negocio)
7. [Auditoría y Trazabilidad](#7-auditoría-y-trazabilidad)
8. [Infraestructura y Despliegue](#8-infraestructura-y-despliegue)

---

## 1. Visión General y Propósito del Proyecto

**AerithPharmacy** es una plataforma integral de grado empresarial diseñada para la gestión operativa, comercial y administrativa de farmacias modernas. Su objetivo principal es resolver los desafíos críticos de la industria farmacéutica:

- **Control riguroso de inventario y fechas de caducidad** mediante despacho inteligente basado en **FEFO** (*First Expired, First Out*).
- **Punto de Venta (POS) ultrarrápido**, intuitivo y optimizado para transacciones de mostrador con múltiples métodos de pago, clientes y descuentos dinámicos.
- **Sesión única activa y seguridad bancaria**, impidiendo accesos simultáneos con las mismas credenciales y monitoreando en tiempo real mediante *heartbeat polling*.
- **Facturación y trazabilidad legal**, garantizando correlativos numéricos consecutivos, reportes impositivos e inmutabilidad de registros.
- **Gestión de compras y proveedores**, monitoreando fluctuaciones de costos y reposición de stock.
- **Auditoría continua en tiempo real**, registrando cada acción relevante con usuario, IP y metadatos de cambio.

```mermaid
flowchart LR
    subgraph Entrada ["1. Abastecimiento"]
        PROV["Proveedores"] -->|"Facturas y Precios"| PURCH["Módulo Compras"]
        PURCH -->|"Ingreso de Lotes"| INV["Inventario Central\n(Control FEFO)"]
    end

    subgraph PuntoDeVenta ["2. Punto de Venta (POS)"]
        USER["Cajero / Usuario\n(Sesión Única RBAC)"] -->|"Inicia Turno"| POS["Terminal POS"]
        CLI["Directorio Clientes\n(Historial y Crédito)"] -->|"Identificación"| POS
        PROM["Motor Promociones\n(2x1, % Descuento)"] -->|"Calcula Descuentos"| POS
        INV <-->|"Consulta y Reserva Stock"| POS
    end

    subgraph Salida ["3. Facturación"]
        POS -->|"Cierre de Venta"| FACT["Facturación Fiscal\n(Correlativo e IVA)"]
        FACT -->|"Entrega Ticket / Factura"| CLI
    end

    subgraph Trazabilidad ["4. Auditoría Continua"]
        AUD["Logs de Auditoría\n(Snapshot JSON, IP, Usuario)"]
        INV -.-> AUD
        POS -.-> AUD
        FACT -.-> AUD
        USER -.-> AUD
    end
```

---

## 2. Alcance Funcional y Módulos de Negocio

El sistema está compuesto por submódulos de dominio desacoplados pero interconectados:

| Módulo | Descripción y Capacidades Principales |
| :--- | :--- |
| **`users` & `auth`** | Gestión de usuarios, autenticación segura mediante JWT en Cookies HttpOnly, **sesión única activa**, control de intentos fallidos, bloqueo temporal y RBAC con Roles y Permisos granulares. |
| **`products`** | Catálogo maestro de medicamentos, categorías, principios activos, indicación de receta médica obligatoria, medicamentos fraccionables (pastilla vs. caja), y lotes (`Batch`) con fechas de fabricación y caducidad. |
| **`sales` (POS)** | Módulo de facturación rápida de mostrador. Manejo de carrito en memoria reactivo con Angular Signals, aplicación de promociones en tiempo real, desglose de impuestos (IVA), cálculo de cambio/vuelto y soporte para efectivo, tarjetas y transferencias. |
| **`invoicing`** | Emisión formal de facturas (`Invoice` y `InvoiceDetail`). Estados de factura (Emitida, Pagada, Anulada), numeración correlativa y anulación con reversión auditada de inventario. |
| **`promotions`** | Motor de descuentos y promociones: porcentaje directo, montos fijos, combos/2x1, con fechas de vigencia y límites de uso. |
| **`purchases` & `suppliers`** | Registro de proveedores, catálogo de productos por proveedor, órdenes y facturas de compra (`PurchaseInvoice`), ingreso de nuevos lotes al almacén y trazabilidad histórica de precios (`PurchasePriceHistory`). |
| **`clients`** | Directorio de clientes con documento de identidad/RUT/cédula, información de contacto, historial de compras y gestión de saldos/créditos. |
| **`audit`** | Sistema automatizado de auditoría mediante señales Django que captura creación, actualización y eliminación de entidades con snapshot JSON de cambios. |
| **`analytics`** | Tableros de métricas en tiempo real: ventas diarias/mensuales, productos con bajo stock, alertas de medicamentos próximos a caducar y reportes de rentabilidad. |

---

## 3. Stack Tecnológico

### 3.1 Backend
* **Lenguaje:** Python 3.12+
* **Framework Web / API:** **FastAPI** (Rendimiento asíncrono ASGI, validación nativa con OpenAPI/Swagger).
* **Capa ORM & Persistencia:** **Django 6.0 ORM** (Modelos relacionales maduros, migraciones consistentes, transacciones ACID).
* **Validación de Datos & Esquemas:** **Pydantic v2** (Esquemas tipados de entrada y salida DTO).
* **Seguridad & Tokens:** `PyJWT` (Autenticación sin estado vía JWT) y `passlib[bcrypt]` (Hashing seguro de contraseñas).
* **Protección & Throttling:** `SlowAPI` (Rate Limiting preventivo contra ataques de fuerza bruta).
* **Base de Datos:** PostgreSQL en producción (vía Render) / SQLite para entornos de prueba y desarrollo local.
* **Servidor ASGI:** Uvicorn.

### 3.2 Frontend
* **Framework:** **Angular v22+** (Arquitectura basada al 100% en *Standalone Components*).
* **Manejo de Estado & Reactividad:** **Angular Signals** (`signal`, `computed`, `effect`) combinado con **RxJS** para flujos asíncronos y polling.
* **Sistema de Estilos:** **Tailwind CSS 3.4** + utilidades CSS personalizadas para interfaces POS y de alta densidad de datos.
* **Validación en Cliente:** **Zod 4.4** para validación tipada y segura en tiempo de ejecución de DTOs y formularios.
* **Componentes UI y Visuales:** **SweetAlert2** para alertas interactivas y **Three.js** para experiencias visuales y animaciones 3D.
* **Empaquetador & Build:** Angular CLI con `@angular/build` (Vite/Esbuild).

---

## 4. Arquitectura de Software por Capas

Tanto el backend como el frontend de **AerithPharmacy** siguen estrictamente el principio de **Separación de Responsabilidades (SoC)** y **Clean Architecture**.

```mermaid
graph TB
    subgraph Frontend ["Frontend (Angular v22)"]
        UI["Componentes UI y Páginas (Signals)"]
        SVC_FE["Servicios y Estado Frontend (Signal Stores / Facades)"]
        REPO_FE["Repositorios Frontend (HttpClient con withCredentials)"]
        DTO_FE["Esquemas Zod y Modelos TypeScript"]
        UI --> SVC_FE
        SVC_FE --> REPO_FE
        REPO_FE --> DTO_FE
    end

    subgraph Backend ["Backend (FastAPI + Django ORM)"]
        MW["Middlewares (CORS, JWT Cookie, Context, RateLimit)"]
        ROUTES["Rutas y Controladores FastAPI (APIRouter)"]
        SVC_BE["Capa de Servicios (Lógica de Negocio Pura)"]
        REPO_BE["Capa de Repositorios (QuerySets y CRUD)"]
        SCHEMAS_BE["Esquemas Pydantic v2 (DTO Entrada y Salida)"]
        MODELS_BE["Modelos Django ORM (PostgreSQL / SQLite)"]
        
        MW --> ROUTES
        ROUTES --> SCHEMAS_BE
        ROUTES --> SVC_BE
        SVC_BE --> REPO_BE
        REPO_BE --> MODELS_BE
    end

    REPO_FE <==>|"HTTP REST con Cookie access_token"| MW
```

---

### 4.1 Arquitectura del Backend (FastAPI + Django ORM)

El backend combina la velocidad de **FastAPI** para la capa de transporte HTTP con la solidez de **Django ORM** para el modelado de datos:

1. **Capa de Entrada y Middlewares (`farmacia_core/middlewares/`):**
   * `CORSMiddleware`: Permite peticiones seguras desde `https://farmaciaaerith.netlify.app` y `localhost:4200` con `allow_credentials=True`.
   * `RequestContextMiddleware`: Inyecta el usuario autenticado y la IP en un contexto accesible globalmente para la auditoría.
   * `JwtCookieMiddleware`: Extrae la cookie `access_token`, valida su firma criptográfica y verifica la validez del `session_token` fresco en base de datos.
   * `CloseDbConnectionMiddleware`: Asegura que las conexiones de base de datos se cierren limpiamente al finalizar cada request HTTP.
   * `ErrorHandler`: Estandariza las respuestas de error en formato JSON consistente.
2. **Capa de Controladores / Rutas (`<modulo>/routes/`):**
   * Endpoints RESTful (`@router.get`, `@router.post`, etc.).
   * Reciben parámetros validados por Pydantic y delegan el procesamiento a la capa de servicios.
3. **Capa de Servicios (`<modulo>/services/`):**
   * Contiene **toda la lógica de negocio**: validación de stock disponible, verificación de fechas de caducidad, cálculo de descuentos, transacciones de venta y anulación.
   * Ejecuta operaciones compuestas dentro de bloques `with transaction.atomic():` para garantizar consistencia ACID.
4. **Capa de Repositorios (`<modulo>/repositories/`):**
   * Encapsula las operaciones de acceso a base de datos.
   * Utiliza métodos optimizados como `select_related()` y `prefetch_related()` para evitar problemas de consultas *N+1*.
5. **Capa de Esquemas / DTOs (`<modulo>/schemas/`):**
   * Clases Pydantic `BaseModel` que tipan estrictamente los datos de entrada (`CreateDTO`, `UpdateDTO`) y salida (`ResponseDTO`, `FilterDTO`).
6. **Capa de Modelos y Datos (`<modulo>/models/`):**
   * Clases `models.Model` de Django con restricciones relacionales (`ForeignKey`, `DecimalField`, `CheckConstraint`, `UniqueConstraint`).

---

### 4.2 Arquitectura del Frontend (Angular v22+)

El frontend está estructurado en módulos autocontenidos con componentes independientes (*Standalone*):

1. **Vistas y Componentes (`src/app/pages/`, `src/app/ui/`):**
   * Interfaces reactivas que consumen datos a través de **Signals**.
   * Formularios tipados y componentes específicos para el Punto de Venta (catálogo de medicamentos, carrito de compras, panel de cobro, lista de promociones).
2. **Servicios de Estado y Fachadas (`src/app/services/`):**
   * Centralizan el estado de la UI (ej. `AuthService`, `BillingService`, `CartService`, `LanguageService`).
   * Exponen `signals` de solo lectura hacia los componentes para garantizar un flujo unidireccional de datos.
3. **Capa de Repositorios e Infraestructura (`src/app/repositories/`, `src/app/infrastructure/`):**
   * Clientes HTTP basados en `HttpClient` de Angular con la cabecera `{ withCredentials: true }` para el intercambio transparente de cookies de sesión.
4. **Validaciones y DTOs (`src/app/zod/`, `src/app/core/dtos/`):**
   * Esquemas Zod para validar la respuesta del servidor antes de inyectarla al estado del cliente, previniendo errores de datos en runtime.
5. **Guardianes de Ruta (`src/app/guards/auth.guard.ts`):**
   * Protegen las rutas privadas verificando el estado de autenticación y roles antes de permitir la navegación.

---

## 5. Estrategia de Autenticación, Sesión Única, Polling y Cookies

La arquitectura de seguridad de **AerithPharmacy** implementa un modelo de **Zero-Trust en Cliente** con control estricto de sesión única y transporte cifrado mediante cookies `HttpOnly`.

```mermaid
sequenceDiagram
    autonumber
    actor Usuario1 as Usuario (Navegador A)
    actor Usuario2 as Mismo Usuario (Navegador B)
    participant Frontend as Frontend Angular (Netlify)
    participant Backend as Backend FastAPI (Render)
    participant DB as PostgreSQL

    Usuario1->>Frontend: Login (email/pass)
    Frontend->>Backend: POST /api/auth/login
    Backend->>DB: Genera UUID nuevo -> session_token = 'ABC-123'
    Backend-->>Frontend: Set-Cookie: access_token (con payload session_token='ABC-123')
    Note over Usuario1,Frontend: Navegador A trabaja con sesión 'ABC-123'

    Usuario2->>Backend: Login desde Navegador B (mismas credenciales)
    Backend->>DB: Sobrescribe en BD -> session_token = 'XYZ-999'
    Backend-->>Usuario2: Set-Cookie: access_token ('XYZ-999')
    Note over Usuario2,DB: La sesión válida ahora es 'XYZ-999'

    Note over Frontend,Backend: Heartbeat Polling cada 30 segundos (o llamada a API)
    Frontend->>Backend: GET /api/auth/me (Cookie 'ABC-123')
    Backend->>DB: Lee session_token fresco ('XYZ-999')
    Backend-->>Frontend: HTTP 401 Unauthorized (Motivo: 'concurrent')
    Frontend->>Usuario1: Muestra Alerta Modal SweetAlert2: "Sesión abierta en otro dispositivo"
    Frontend->>Usuario1: Cierre automático y redirección al Login
```

---

### 5.1 Mecanismo de Sesión Única (Single Active Session)

Para prevenir el uso compartido indebido de cuentas entre cajeros y proteger la integridad de las transacciones farmacéuticas:

1. **Generación del Identificador de Sesión:**
   * En cada inicio de sesión exitoso (`POST /api/auth/login`), el backend genera un UUID v4 único (`session_token`).
   * Este token se guarda en la base de datos en la tabla de usuarios (`User.session_token`) y se incrusta dentro del payload del JWT.
2. **Validación en Tiempo de Ejecución (Lectura Fresca):**
   * En cada petición entrante, el middleware `JwtCookieMiddleware` extrae el `session_token` del JWT.
   * Ejecuta una lectura fresca desde la base de datos (`user.refresh_from_db(fields=['session_token'])`), evitando caché del ORM.
   * Si el token del JWT no coincide con el de la base de datos (porque el usuario inició sesión en otro navegador o PC), la petición es rechazada inmediatamente con **`HTTP 401 Unauthorized`** y se elimina la cookie obsoleta.

---

### 5.2 Polling / Heartbeat de Sesión en Frontend (cada 30s)

El frontend en Angular (`DashboardLayout`) no espera a que el usuario haga clic para enterarse de que su sesión fue terminada en otro dispositivo:

* **Ciclo de Polling Reactivo:**  
  Utilizando operadores RxJS (`interval(30000)` + `switchMap`), el frontend emite un *heartbeat* en segundo plano cada **30 segundos** hacia `/api/auth/me` con `{ withCredentials: true }`.
* **Manejo de Respuestas:**
  * Si la respuesta es exitosa (200), refresca los datos y permisos del usuario activo.
  * Si la respuesta es 401 por sesión concurrente o expiración por inactividad, el `errorInterceptor` emite un evento al canal `authService.onSessionExpired$`.
* **Notificación al Usuario:**  
  Se despliega una alerta modal bloqueante con **SweetAlert2** informando claramente:
  > *"Se ha iniciado sesión con estas credenciales en otro navegador o dispositivo, por lo que esta sesión será cerrada automáticamente."*
  Al confirmar, se purga la caché de sesión y se redirige a la pantalla de inicio.

---

### 5.3 Configuración Técnica de Cookies y Seguridad Cross-Site

| Atributo | Valor en Producción | Valor en Desarrollo Local | Propósito de Seguridad |
| :--- | :--- | :--- | :--- |
| **Nombre** | `access_token` | `access_token` | Nombre estandarizado de la cookie de sesión JWT. |
| **`HttpOnly`** | `True` | `True` | **Inaccesible desde JavaScript (`document.cookie`)**, protegiendo el token contra ataques XSS. |
| **`Secure`** | `True` | `False` | Garantiza que la cookie viaje **únicamente por conexiones HTTPS**. |
| **`SameSite`** | `None` | `Lax` | `None` es **indispensable para comunicación Cross-Site** entre Netlify (`https://farmaciaaerith.netlify.app`) y Render (`https://*.onrender.com`). |
| **`Path`** | `/` | `/` | Válido para todos los endpoints del backend (`/api/*`). |
| **`Max-Age`** | Tiempo de vida del JWT (ej. 8-24 horas) | Configurable | Caducidad automática del token. |

#### Cabeceras HTTP de Seguridad Adicionales:
* `X-Content-Type-Options: nosniff` (previene interpretación errónea de tipos MIME).
* `X-Frame-Options: DENY` (inmunidad contra ataques de *Clickjacking*).
* `X-XSS-Protection: 1; mode=block` (activación de filtros XSS en navegadores legados).
* **Rate Limiting:** Implementado con `SlowAPI` en `/api/auth/login` para mitigar ataques de fuerza bruta y diccionario.

---

## 6. Manejo de Transacciones y Reglas Críticas de Negocio

### 6.1 Control de Inventario Inteligente (Estrategia FEFO)
* En cada venta, el sistema despacha automáticamente los medicamentos pertenecientes al lote cuya **fecha de caducidad (`expiry_date`) sea la más próxima**, reduciendo mermas y pérdidas económicas.
* **Control de Fraccionamiento:** Los medicamentos que admiten venta por fracción (ej. pastillas individuales extraídas de una caja) controlan el stock de fracciones y recalculan el saldo total automáticamente.
* **Stock no negativo:** No es posible registrar una venta o egreso si la cantidad solicitada excede el stock físico disponible en lotes activos y no vencidos.

### 6.2 Integridad en Ventas y Facturación
* Toda venta se ejecuta dentro de una transacción atómica `with transaction.atomic():`. Si ocurre un fallo en la generación de la factura o en la reserva del lote, se revierte la totalidad de la operación (*Rollback*).
* **Inmutabilidad de Facturas:** Las facturas emitidas no pueden eliminarse físicamente de la base de datos. En caso de error o devolución, se realiza un proceso formal de **Anulación**, el cual:
  1. Cambia el estado de la factura a `CANCELLED`.
  2. Genera un movimiento de stock de tipo `ADJUSTMENT_IN` / `RETURN` para reintegrar las unidades a sus lotes de origen.
  3. Registra el evento en la auditoría con el motivo y usuario responsable.

---

## 7. Auditoría y Trazabilidad

El módulo `audit` opera de manera transparente mediante señales de Django (`post_save`, `post_delete`), monitoreando las entidades críticas del sistema:

* **Entidades Auditadas:** `Medication`, `Category`, `Batch`, `User`, `Client`, `Supplier`, `Promotion`, `Invoice`, `PurchaseInvoice`, `StockMovement`.
* **Datos Capturados por Evento:**
  * **Acción:** `CREATE`, `UPDATE`, `DELETE`.
  * **Modelo y Registro Afectado:** Nombre de la entidad y su clave primaria (`record_id`).
  * **Snapshot de Cambios:** Datos anteriores vs. datos nuevos en formato JSON.
  * **Metadatos de Contexto:** Usuario autenticado que ejecutó la acción, dirección IP de origen y fecha/hora exacta.

---

## 8. Infraestructura y Despliegue

```mermaid
graph LR
    subgraph ClientLayer ["Navegadores y Terminales POS"]
        UserBrowser["Usuarios / Farmacéuticos / Cajeros"]
    end

    subgraph HostingNetlify ["Frontend Hosting (Netlify)"]
        NetlifyApp["https://farmaciaaerith.netlify.app (Angular v22 CDN)"]
    end

    subgraph HostingRender ["Backend Hosting (Render)"]
        FastApiServer["FastAPI + Django ORM App (Uvicorn ASGI)"]
        PostgresDB[("Base de Datos PostgreSQL")]
    end

    UserBrowser -->|"Petición HTTPS"| NetlifyApp
    NetlifyApp -->|"Llamadas REST API (CORS y Cookies)"| FastApiServer
    FastApiServer -->|"Consultas y Transacciones SQL"| PostgresDB
```

1. **Frontend en Netlify:**
   * Despliegue continuo conectado a la rama de producción de Git.
   * Reglas de redirección SPA en `_redirects` (`/* /index.html 200`) para soportar el enrutador de Angular.
2. **Backend en Render:**
   * Servicio Web ASGI ejecutando `uvicorn main:app --host 0.0.0.0 --port $PORT`.
   * Variables de entorno configuradas: `DEBUG=False`, `COOKIE_SECURE=True`, `ALLOWED_HOSTS`, `SECRET_KEY`, credenciales de PostgreSQL.

---

*Documento técnico generado para el ecosistema **AerithPharmacy**.*


---

## 9. Capturas de Pantalla

### Escritorio (`pc_bp`)
#### Inicio (Home)
![Home Escritorio](./assets/home_pc_bp.png)

#### Inicio de Sesión (Login)
![Login Escritorio](./assets/login_pc_bp.png)

#### Facturación y POS
![Billing Escritorio](./assets/billing_pc_bp.png)

#### Medicamentos
![Medications Escritorio](./assets/medications_pc_bp.png)

### Tablet (`tab_bp`)
#### Usuarios
![Users Tablet](./assets/users_tab_bp.png)

#### Roles y Permisos
![Roles & Permissions Tablet](./assets/roles&permissions_tab_bp.png)

#### Compras
![Purchases Tablet](./assets/purchase_tab_bp.png)

### Móvil (`mob_bp`)
#### Catálogo
![Catalog Móvil](./assets/catalog_mob_bp.png)

#### Categorías
![Categories Móvil](./assets/categories_mob_bp.png)

#### Analítica
![Analytics Móvil](./assets/Analytics_mob_bp.png)

#### Configuración
![Settings Móvil](./assets/settings_mob_bp.png)
