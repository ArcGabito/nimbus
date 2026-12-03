# Nimbus — Architecture

> **Estado:** Arquitectura objetivo y guía de implementación. Este documento describe cómo debe evolucionar Nimbus; no implica que todos los componentes estén implementados actualmente.

## 1. Propósito

Nimbus es una plataforma cloud self-hosted para aprovisionar, desplegar y administrar aplicaciones y servicios sobre infraestructura propia.

Su objetivo es proporcionar una experiencia similar a una plataforma cloud, permitiendo administrar desde un único lugar:

- Aplicaciones frontend y backend.
- APIs y microservicios.
- Bases de datos relacionales y NoSQL.
- Servicios de cache.
- Almacenamiento persistente y object storage.
- Dominios, certificados TLS y networking.
- Cloudflare Tunnel.
- Cron jobs y workers.
- Servicios de inteligencia artificial mediante Ollama.
- Agentes de IA.
- Servicios SMTP.
- Backups y restauraciones.
- Infraestructura como código mediante Terraform.

Nimbus no pretende reinventar los runtimes especializados. Docker ejecutará los workloads, los motores administrarán sus bases de datos y los proveedores externos proporcionarán capacidades específicas.

Nimbus será responsable de coordinar, configurar, desplegar, supervisar y administrar estos servicios.

## 2. Principios arquitectónicos

1. **Self-hosted first:** el plano de control y los datos administrativos deben ejecutarse en infraestructura controlada por el operador.
2. **Docker-native:** Docker será el runtime inicial para aplicaciones y servicios.
3. **API-first:** las operaciones importantes de la interfaz deben estar disponibles mediante una API versionada.
4. **Declarative infrastructure:** los recursos deben tener una configuración deseada y un estado observado.
5. **Modular architecture:** las integraciones deben implementarse mediante adaptadores intercambiables.
6. **Secure by default:** mínimo privilegio, secretos protegidos, aislamiento y auditoría.
7. **Observable operations:** cada operación debe generar eventos, logs y estados consultables.
8. **Incremental scalability:** comenzar con un único servidor y evolucionar hacia múltiples nodos.
9. **Infrastructure independence:** evitar dependencias obligatorias de proveedores cloud externos.
10. **Recoverability:** todos los componentes críticos deben tener estrategias de backup y recuperación.

## 3. Arquitectura de alto nivel

Nimbus se divide conceptualmente en dos planos principales.

### 3.1 Control Plane

Responsable de administrar Nimbus.

Incluye:

- Web UI.
- API.
- Autenticación y autorización.
- Organizaciones, proyectos y entornos.
- Inventario de recursos.
- Configuración deseada.
- Operaciones y tareas.
- Gestión de secretos.
- Auditoría.
- Integraciones.
- API para Terraform.

### 3.2 Execution Plane

Responsable de ejecutar los workloads.

Incluye:

- Docker Engine.
- Contenedores.
- Redes.
- Volúmenes.
- Bases de datos.
- Cache.
- Storage.
- Workers.
- Cron jobs.
- Servicios de IA.
- Agentes de ejecución.
- Recolección de logs y métricas.

En una instalación single-node, ambos planos pueden ejecutarse en el mismo servidor. La separación lógica permitirá distribuir la ejecución posteriormente.

### 3.3 Diagrama general

```mermaid
flowchart TB
    U[Users / Terraform / CI] --> UI[Nimbus Web UI]
    UI --> API[Nimbus API]
    TF[Terraform Provider] --> API
    CI[CI / Webhooks] --> API

    subgraph CP[Control Plane]
        API --> APP[Application Layer]
        APP --> DOMAIN[Domain Model]
        APP --> DB[(Metadata Database)]
        APP --> QUEUE[Operations Queue]
        APP --> AUDIT[Audit / Events]
        APP --> SEC[Secrets Service]
    end

    QUEUE --> ORCH[Orchestrator]
    ORCH --> ADAPTERS[Infrastructure Adapters]

    subgraph EP[Execution Plane]
        ADAPTERS --> AGENT[Nimbus Agent]
        AGENT --> DOCKER[Docker Engine]

        DOCKER --> APPS[Applications / APIs]
        DOCKER --> DATABASES[Databases]
        DOCKER --> CACHE[Cache]
        DOCKER --> STORAGE[Storage]
        DOCKER --> AI[Ollama / AI Workloads]
        DOCKER --> JOBS[Cron Jobs / Workers]

        AGENT --> OBS[Logs / Metrics / Health]
    end

    ADAPTERS --> NETWORK[Ingress / Cloudflare Tunnel]
```

> Este diagrama representa la arquitectura objetivo. La primera versión puede ejecutar operaciones localmente mediante un adaptador Docker, sin requerir agentes remotos.

## 4. Arquitectura de la solución .NET

La solución actual está organizada mediante los siguientes proyectos:

```text
Nimbus.slnx
│
├── core/
│   ├── Nimbus.Domain/
│   ├── Nimbus.Application/
│   ├── Nimbus.Infrastructure/
│   └── Nimbus.Web/
│
├── docs/
├── infra/
├── scripts/
└── tests/
```

La arquitectura debe conservar las responsabilidades de cada capa.

### 4.1 Nimbus.Domain

Contiene el modelo de dominio y las reglas de negocio.

Responsabilidades:

- Entidades.
- Agregados.
- Value Objects.
- Enumeraciones.
- Invariantes.
- Reglas de negocio.
- Eventos de dominio.
- Transiciones de estado.

Conceptos de dominio previstos:

- Organization.
- Project.
- Environment.
- Node.
- Application.
- Deployment.
- ManagedService.
- DatabaseInstance.
- CacheInstance.
- DomainRoute.
- ScheduledJob.
- StorageBucket.
- Operation.
- SecretReference.

El dominio no debe depender de ASP.NET Core, Entity Framework Core, Docker SDK ni SDKs de proveedores externos.

### 4.2 Nimbus.Application

Contiene los casos de uso y las abstracciones necesarias para ejecutarlos.

Responsabilidades:

- Commands.
- Queries.
- Handlers.
- Validaciones.
- Autorización de casos de uso.
- Interfaces de repositorios.
- Interfaces de proveedores.
- Coordinación de operaciones largas.
- Idempotencia.
- Control de concurrencia.
- Eventos de aplicación.

Ejemplos de casos de uso:

- CreateProject.
- RegisterNode.
- CreateApplication.
- DeployApplication.
- RollbackDeployment.
- ProvisionDatabase.
- CreateScheduledJob.
- ConfigureDomainRoute.
- StartBackup.
- RestoreBackup.

Los handlers deben depender de abstracciones y no ejecutar directamente comandos Docker o llamadas HTTP específicas de proveedores.

### 4.3 Nimbus.Infrastructure

Contiene las implementaciones técnicas de las abstracciones definidas por Application.

Responsabilidades:

- Persistencia mediante Entity Framework Core.
- Implementaciones de repositorios.
- Integración con Docker Engine.
- Comunicación con agentes Nimbus.
- Integraciones con Cloudflare.
- Proveedores de object storage.
- Adaptadores de bases de datos.
- Adaptadores de cache.
- Integración SMTP.
- Integración con Ollama.
- Cola y scheduler.
- Cifrado y protección de secretos.
- Logging y telemetría.

Cada integración externa debe estar encapsulada en un adaptador sustituible y comprobable.

### 4.4 Nimbus.Web

Es el punto de entrada HTTP y la interfaz administrativa.

La estructura actual utiliza Blazor.

Responsabilidades:

- Dashboard.
- Páginas administrativas.
- Componentes de interfaz.
- Endpoints HTTP.
- API.
- Autenticación.
- Autorización web.
- Modelos Request/Response.
- OpenAPI cuando corresponda.
- Actualizaciones en tiempo real mediante SignalR o mecanismo equivalente.

Los componentes de interfaz no deben acceder directamente a Entity Framework Core, Docker ni APIs de proveedores.

## 5. Dirección de dependencias

```mermaid
flowchart TD
    DOMAIN[Nimbus.Domain]
    APPLICATION[Nimbus.Application]
    INFRA[Nimbus.Infrastructure]
    WEB[Nimbus.Web]

    APPLICATION --> DOMAIN
    INFRA --> APPLICATION
    INFRA --> DOMAIN
    WEB --> APPLICATION
    WEB --> INFRA
```

Reglas:

- `Nimbus.Domain` no referencia otros proyectos de Nimbus.
- `Nimbus.Application` puede referenciar Domain.
- `Nimbus.Infrastructure` implementa los contratos de Application.
- `Nimbus.Web` compone la aplicación y configura Infrastructure.
- Ningún proyecto interno debe depender de Nimbus.Web.
- Las pruebas de arquitectura deben validar estas reglas.

## 6. Recursos y operaciones

Nimbus debe diferenciar tres conceptos fundamentales.

### 6.1 Resource

Representa un recurso administrable.

Ejemplos:

- Aplicación.
- Base de datos.
- Cache.
- Volumen.
- Bucket.
- Dominio.
- Túnel.
- Cron job.
- Servicio de IA.

Cada recurso debe contar con:

- Identificador único.
- Organización y proyecto propietario.
- Tipo de recurso.
- Proveedor.
- Configuración deseada.
- Estado observado.
- Versión de configuración.
- Etiquetas.
- Fecha de creación y actualización.
- Referencias a secretos.

### 6.2 Operation

Representa una acción que puede tardar en ejecutarse.

Ejemplos:

- Build.
- Deploy.
- Provision.
- Start.
- Stop.
- Backup.
- Restore.
- Update.
- Delete.

Cada operación debe registrar:

- Operation ID.
- Idempotency key.
- Recurso afectado.
- Usuario que inició la operación.
- Estado.
- Fecha de inicio.
- Fecha de finalización.
- Progreso cuando sea medible.
- Logs.
- Eventos.
- Errores normalizados.

Estados recomendados:

```text
Pending
Queued
Running
Succeeded
Failed
Cancelled
```

Las operaciones largas no deben mantener una petición HTTP abierta. La API debe crear la operación, devolver su identificador y permitir consultar su progreso.

### 6.3 Observed State

Representa el estado real obtenido desde Docker, un agente o un proveedor.

No debe confundirse con la configuración deseada. Enviar una orden de despliegue no significa que el despliegue haya finalizado correctamente.

## 7. Desired State y Reconciliation

Nimbus debe utilizar un modelo declarativo para administrar los recursos.

El usuario define cómo debe quedar un recurso. Nimbus compara esa configuración con el estado observado y ejecuta las acciones necesarias.

Flujo recomendado:

1. Recibir la configuración deseada.
2. Validar la configuración.
3. Verificar permisos.
4. Persistir una nueva revisión.
5. Crear una operación durable.
6. Encolar la operación.
7. Resolver el proveedor y nodo destino.
8. Ejecutar los cambios.
9. Consultar el estado real.
10. Actualizar el estado observado.
11. Emitir eventos.
12. Registrar auditoría.

Los procesos de reconciliación deben ser idempotentes siempre que sea posible.

## 8. Nimbus Agent y arquitectura multi-node

La primera versión puede utilizar Docker Engine local.

En una evolución multi-node, cada servidor administrado deberá ejecutar un componente denominado **Nimbus Agent**.

Responsabilidades del agente:

- Registrar el estado del nodo.
- Reportar heartbeat.
- Informar recursos disponibles.
- Ejecutar operaciones autorizadas.
- Administrar contenedores.
- Administrar redes y volúmenes.
- Reportar logs y métricas.
- Informar errores.
- Aplicar límites de recursos.

Requisitos de seguridad:

- Identidad única por nodo.
- Credenciales rotables.
- Comunicación autenticada y cifrada.
- Revocación de nodos.
- Protocolo versionado.
- Conexiones salientes hacia el control plane cuando sea posible.
- No exponer directamente Docker Engine a Internet.

El agente remoto es una evolución arquitectónica y no un requisito para la primera versión.

## 9. Sistema de proveedores y adaptadores

Nimbus debe definir contratos por capacidad.

| Capacidad | Contrato conceptual | Adaptadores candidatos |
|---|---|---|
| Container Runtime | `IContainerRuntime` | Docker Engine |
| Ingress | `IIngressProvider` | Reverse Proxy |
| Tunnel | `ITunnelProvider` | Cloudflare Tunnel |
| Database | `IDatabaseProvider` | PostgreSQL, MySQL, SQL Server |
| Cache | `ICacheProvider` | Redis, Valkey |
| Object Storage | `IObjectStorageProvider` | S3-compatible |
| Email | `IEmailProvider` | SMTP Relay |
| AI Runtime | `IAiRuntimeProvider` | Ollama |
| Secrets | `ISecretStore` | Local encrypted store |
| Telemetry | `ITelemetryProvider` | OpenTelemetry-compatible |

Estos contratos son conceptuales y no implican que las interfaces ya existan en el código.

Cada adaptador debe declarar:

- Capacidades.
- Versiones compatibles.
- Configuración requerida.
- Limitaciones.
- Errores conocidos.
- Estrategias de recuperación.

## 10. Persistencia

Nimbus administra dos categorías de datos.

### Control Plane Data

Incluye:

- Usuarios.
- Organizaciones.
- Proyectos.
- Configuraciones.
- Inventario de recursos.
- Operaciones.
- Auditoría.
- Referencias a secretos.

### Workload Data

Incluye:

- Bases de datos.
- Archivos.
- Objetos.
- Volúmenes.
- Datos de aplicaciones.

Ambas categorías deben tener ciclos de vida y políticas de eliminación independientes.

La persistencia de metadatos debe contar con migraciones versionadas y backups. Los datos de workloads necesitan mecanismos específicos según cada motor o servicio.

## 11. Seguridad

Requisitos arquitectónicos:

- RBAC por organización, proyecto y recurso.
- Separación de credenciales de usuario, API y nodos.
- Secretos cifrados en reposo.
- Redacción de secretos en logs.
- Autorización en servidor.
- Validación de entradas.
- Límites de recursos.
- Aislamiento de redes.
- Contenedores sin privilegios innecesarios.
- Auditoría de acciones sensibles.
- Rotación y revocación de credenciales.
- Protección contra SSRF, command injection y path traversal.

El acceso al Docker socket debe considerarse una capacidad privilegiada sobre el host.

## 12. Eventos y observabilidad

Nimbus debe generar eventos estructurados para las operaciones y cambios de estado.

Convenciones recomendadas:

- Correlation ID por petición.
- Operation ID por operación.
- Resource ID para recursos afectados.
- Timestamps UTC.
- Logs estructurados.
- Redacción de información sensible.
- Retención configurable.
- Métricas del control plane y los nodos.

OpenTelemetry es una alternativa para instrumentar trazas, métricas y logs sin imponer un backend específico.

## 13. Terraform e infraestructura como código

La integración Terraform debe consumir la API pública de Nimbus.

El provider futuro podrá administrar:

- Proyectos.
- Entornos.
- Aplicaciones.
- Despliegues.
- Dominios.
- Bases de datos.
- Cache.
- Buckets.
- Volúmenes.
- Cron jobs.
- Servicios administrados.

Requisitos:

- CRUD completo.
- Data sources.
- Importación de recursos cuando sea viable.
- IDs estables.
- Operaciones asíncronas.
- Plan/apply predecible.
- Atributos sensibles.
- Versionado compatible con la API.

No debe anunciarse compatibilidad Terraform hasta que exista un provider funcional y publicado.

## 14. Evolución por fases

### Fase 1 — Single-node

- Control plane modular.
- Docker Engine local.
- Persistencia de metadatos.
- Operaciones durables.
- Despliegue básico de contenedores.
- Logs y health checks.
- Backups iniciales.

### Fase 2 — Servicios administrados

- Bases de datos.
- Cache.
- Storage.
- Dominios.
- TLS.
- Cloudflare Tunnel.
- Cron jobs.
- Workers.
- Gestión de secretos.

### Fase 3 — Automatización

- API pública estable.
- Webhooks.
- Terraform Provider.
- Catálogo de plantillas.
- Reconciliación.
- Idempotencia.

### Fase 4 — Multi-node

- Nimbus Agent.
- Registro de nodos.
- Autenticación de agentes.
- Scheduling.
- Colocación de workloads.
- Drenado y mantenimiento.
- Recuperación ante desconexiones.

### Fase 5 — Plataforma avanzada

- Observabilidad centralizada.
- Cuotas y políticas.
- Ollama y workloads de IA.
- Alta disponibilidad del control plane.
- Recuperación avanzada.

## 15. Architecture Decision Records

Las siguientes decisiones deben documentarse mediante ADR antes de convertirse en compromisos técnicos:

- Base de datos de metadatos.
- Cola y ejecución durable.
- Scheduler.
- Reverse proxy.
- Gestión de certificados.
- Estrategia de secretos.
- Comunicación entre control plane y agentes.
- Proveedor de object storage.
- Sistema de logs y métricas.
- Versionado de API.
- Protocolo de agentes.
- Modelo de multi-tenancy y aislamiento.

## 16. Estructura de código futura

```text
core/
├── Nimbus.Domain/
│   ├── Organizations/
│   ├── Projects/
│   ├── Resources/
│   ├── Deployments/
│   └── Operations/
│
├── Nimbus.Application/
│   ├── Abstractions/
│   ├── Organizations/
│   ├── Projects/
│   ├── Deployments/
│   ├── Services/
│   └── Operations/
│
├── Nimbus.Infrastructure/
│   ├── Persistence/
│   ├── Docker/
│   ├── Networking/
│   ├── Storage/
│   ├── Databases/
│   ├── Scheduling/
│   ├── Security/
│   └── Observability/
│
└── Nimbus.Web/
    ├── Components/
    ├── Endpoints/
    ├── Presentation/
    └── Services/
```

Esta estructura es orientativa. Los módulos deben crearse cuando exista funcionalidad real que justifique su separación.

## 17. Criterios de aceptación arquitectónica

Una capacidad se considera integrada cuando:

- Tiene un caso de uso y reglas de autorización.
- Su configuración se valida y persiste.
- Su operación es observable y recuperable.
- Sus errores están normalizados.
- No filtra secretos.
- Cuenta con pruebas unitarias y de integración relevantes.
- Tiene documentación operativa.
- La UI y API presentan estados coherentes.
- Los cambios de infraestructura tienen rollback cuando sea viable.