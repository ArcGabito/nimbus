# Nimbus

![Wallpaper](docs/WALLPAPER.png)

**Tu infraestructura. Tu hardware. Tu cloud.**

Nimbus es una plataforma self-hosted orientada a convertir uno o varios servidores propios en una plataforma de infraestructura y despliegue administrable desde un único panel. Su objetivo es reunir en una experiencia coherente capacidades que normalmente se contratan por separado en proveedores cloud: despliegue de aplicaciones, bases de datos, caché, almacenamiento, redes, tareas programadas, correo transaccional y cargas de inteligencia artificial.

Nimbus toma como referencia la simplicidad operativa de plataformas como Dokploy, pero aspira a ir más allá de un PaaS de despliegue: ofrecer una capa de administración de servicios de infraestructura, con automatización mediante Docker y una API preparada para integraciones declarativas con Terraform.

> **Estado del proyecto:** Nimbus se encuentra en desarrollo temprano. Este repositorio ya contiene una solución .NET 10 organizada por capas, una aplicación web Blazor, infraestructura Docker inicial, scripts operativos y proyectos de pruebas. Las capacidades cloud descritas en este documento representan la visión y el alcance objetivo; no deben interpretarse como funcionalidades ya disponibles. Consulta [FEATURES.md](FEATURES.md) para conocer el estado y el roadmap.

---

## Tabla de contenidos

- [Visión](#visión)
- [Principios](#principios)
- [Capacidades objetivo](#capacidades-objetivo)
- [Arquitectura actual](#arquitectura-actual)
- [Arquitectura objetivo](#arquitectura-objetivo)
- [Stack tecnológico](#stack-tecnológico)
- [Requisitos](#requisitos)
- [Desarrollo local](#desarrollo-local)
- [Infraestructura Docker](#infraestructura-docker)
- [Scripts operativos](#scripts-operativos)
- [Terraform e infraestructura como código](#terraform-e-infraestructura-como-código)
- [Seguridad](#seguridad)
- [Documentación](#documentación)
- [Roadmap](#roadmap)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## Visión

La infraestructura cloud no debería estar limitada a quienes pueden asumir el coste y la complejidad de múltiples servicios administrados. Nimbus busca ofrecer una alternativa abierta y autoalojada: instalar la plataforma en hardware propio o alquilado y administrar desde allí aplicaciones y servicios de infraestructura.

El objetivo es que un equipo pueda desplegar un frontend, una API, una base de datos, Redis, almacenamiento compatible con S3, un servicio SMTP y un modelo de IA local sin tener que construir manualmente toda la operación alrededor de cada contenedor.

Nimbus no pretende reemplazar mágicamente a todos los proveedores cloud ni garantizar equivalencia funcional con Azure, AWS o Google Cloud. Busca proporcionar un conjunto práctico, extensible y automatizable de servicios self-hosted.

## Principios

- **Self-hosted first:** los datos y las cargas de trabajo permanecen en la infraestructura que administra el operador.
- **Docker-native:** los servicios se empaquetan y ejecutan principalmente como contenedores.
- **Automatización:** las operaciones deben poder ejecutarse desde la interfaz, API y herramientas de infraestructura como código.
- **Composable:** cada servicio debe poder habilitarse, configurarse, actualizarse y eliminarse de forma independiente.
- **Secure by default:** secretos protegidos, aislamiento de redes, exposición explícita de puertos y mínimo privilegio.
- **Observable:** estado, logs, métricas, eventos y consumo deben ser visibles desde un punto central.
- **Open source:** desarrollo colaborativo bajo GNU AGPL v3.0.

## Capacidades objetivo

| Área | Objetivo |
|---|---|
| Aplicaciones | Deploy de frontends, backends, APIs, workers y servicios Docker |
| Builds | Builds desde Git, Dockerfile y registros de imágenes |
| Dominios y routing | Dominios, certificados TLS y proxy inverso |
| Exposición pública | Túneles Cloudflare mediante Cloudflared |
| Bases de datos | Aprovisionamiento y administración del ciclo de vida de motores SQL y NoSQL |
| Caché y mensajería | Redis y servicios de colas |
| Storage | Volúmenes persistentes y almacenamiento de objetos compatible con S3 |
| Jobs | Cron jobs, tareas programadas y workers |
| IA local | Ollama, modelos locales y endpoints para aplicaciones |
| Correo | SMTP relay, correo transaccional y configuración de dominios |
| IaC | API y provider de Terraform para gestionar recursos Nimbus |
| Operaciones | Backups, restauración, actualizaciones, logs y monitorización |
| Gobierno | Usuarios, roles, proyectos, entornos, cuotas y auditoría |

El detalle de cada módulo, junto con sus criterios de aceptación y prioridades, está en [FEATURES.md](FEATURES.md).

## Arquitectura actual

El árbol compartido del repositorio muestra esta organización principal:

```text
.
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE.md
├── Nimbus.slnx
├── README.md
├── core/
│   ├── Nimbus.Domain/
│   ├── Nimbus.Application/
│   ├── Nimbus.Infrastructure/
│   └── Nimbus.Web/
├── docs/
│   ├── ARCHITECTURE.md
│   └── INFRAESTRUCTURE.md
├── infra/
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   └── sql/
│       └── init.sql
├── scripts/
│   ├── backup.sh
│   ├── install.sh
│   ├── restore.sh
│   ├── uninstall.sh
│   └── update.sh
└── tests/
    ├── Nimbus.Application.UnitTests/
    ├── Nimbus.ArchitectureTests/
    ├── Nimbus.Domain.UnitTests/
    └── Nimbus.Infrastructure.IntegrationTests/
```

La solución está basada en .NET 10 y separa dominio, aplicación, infraestructura y presentación. La interfaz web está construida con Blazor. También existen una infraestructura Docker inicial, scripts Bash de operación y proyectos de pruebas unitarias, de arquitectura e integración.

La presencia de un proyecto o directorio no implica que todos sus módulos estén terminados. La documentación de arquitectura e infraestructura debe evolucionar junto con la implementación.

## Arquitectura objetivo

La arquitectura propuesta separa el plano de control del plano de ejecución:

```text
                    Usuario / Terraform / API
                              |
                              v
                    +-------------------+
                    |   Nimbus Control  |
                    |  Web UI + API     |
                    +-------------------+
                              |
                     Orquestación / Jobs
                              |
                              v
                    +-------------------+
                    | Docker Provider   |
                    | Runtime Adapter   |
                    +-------------------+
                              |
       +----------------------+----------------------+
       |                      |                      |
       v                      v                      v
  Applications          Data Services           Platform Services
  - Frontends            - PostgreSQL            - Cloudflared
  - APIs                 - MySQL                 - SMTP
  - Workers              - SQL Server*           - Object Storage
  - Containers           - Redis                 - Ollama
                         - MongoDB*               - Cron / Workers
       |                      |                      |
       +----------------------+----------------------+
                              |
                              v
                    Host / Volumes / Networks
```

`*` Los motores marcados son opciones de diseño sujetas a evaluación y no una promesa de compatibilidad implementada.

### Plano de control

Responsable de la autenticación, autorización, proyectos, configuración de recursos, estado deseado, operaciones, auditoría y API pública.

### Plano de ejecución

Responsable de aplicar las operaciones sobre Docker y los proveedores de infraestructura. Debe poder evolucionar desde un único host hacia múltiples nodos sin acoplar el dominio a un proveedor concreto.

### Adaptadores

Los servicios externos y motores deben integrarse mediante adaptadores. Esto evita que la lógica de negocio dependa directamente de Docker Engine, Cloudflare, Ollama o un motor de base de datos específico.

## Stack tecnológico

| Componente | Tecnología observada / objetivo |
|---|---|
| Backend y plataforma | C# / .NET 10 |
| Interfaz web | Blazor |
| Arquitectura | Domain, Application, Infrastructure, Web |
| Runtime de servicios | Docker Engine / Docker Compose |
| Exposición de servicios | Cloudflared (objetivo) |
| IA local | Ollama (objetivo) |
| Infraestructura como código | Terraform Provider (objetivo) |
| Persistencia de Nimbus | SQL mediante infraestructura inicial del repositorio; motor definitivo por documentar |
| Automatización operativa | Bash |

Los componentes marcados como objetivo deben considerarse decisiones de arquitectura sujetas a implementación y validación.

## Requisitos

Para trabajar con el estado actual del repositorio:

- .NET SDK 10.
- Docker Engine y Docker Compose plugin para las tareas que utilicen la infraestructura Docker.
- Git.
- Bash para ejecutar los scripts incluidos.
- Un sistema operativo compatible con .NET 10 y Docker.

Para un despliegue real se deberán definir además los requisitos mínimos de CPU, RAM, almacenamiento, sistema operativo, puertos y dominio. Estos valores dependerán de los servicios habilitados y todavía no se fijan aquí.

## Desarrollo local

Clona el repositorio:

```bash
git clone <REPOSITORY_URL>
cd nimbus
```

Restaura y compila la solución:

```bash
dotnet restore Nimbus.slnx
dotnet build Nimbus.slnx
```

Ejecuta las pruebas:

```bash
dotnet test Nimbus.slnx
```

Inicia la aplicación web:

```bash
dotnet run --project core/Nimbus.Web/Nimbus.Web.csproj
```

La URL local y los perfiles disponibles dependen de `core/Nimbus.Web/Properties/launchSettings.json`.

> Estos comandos describen el flujo estándar de .NET para la estructura observada. La configuración completa de dependencias, secretos y servicios auxiliares debe consultarse en `docs/` y en los archivos de configuración del repositorio.

## Infraestructura Docker

La infraestructura Docker inicial se encuentra en:

```text
infra/docker/Dockerfile
infra/docker/docker-compose.yml
infra/sql/init.sql
```

Antes de ejecutar Compose en un entorno real:

1. Revisa las imágenes y versiones fijadas.
2. Configura secretos fuera del repositorio.
3. Verifica volúmenes persistentes y rutas de datos.
4. Revisa puertos publicados y redes.
5. Comprueba las políticas de backup y restauración.
6. No expongas directamente bases de datos ni servicios internos a Internet.

## Scripts operativos

El repositorio incluye scripts para operaciones habituales:

| Script | Propósito indicado por su nombre |
|---|---|
| `scripts/install.sh` | Instalación |
| `scripts/update.sh` | Actualización |
| `scripts/backup.sh` | Copias de seguridad |
| `scripts/restore.sh` | Restauración |
| `scripts/uninstall.sh` | Desinstalación |

Inspecciona cada script y sus requisitos antes de ejecutarlo. No ejecutes scripts de instalación, restauración o desinstalación en hosts con datos importantes sin revisar su comportamiento y contar con un backup verificado.

## Terraform e infraestructura como código

La compatibilidad con Terraform es un objetivo central de Nimbus. La dirección propuesta es desarrollar un provider que permita declarar y administrar recursos como:

- Proyectos y entornos.
- Aplicaciones y deployments.
- Dominios y rutas.
- Bases de datos y cachés.
- Buckets y almacenamiento.
- Tareas programadas.
- Servicios de IA.

Ejemplo conceptual de la experiencia deseada (no es sintaxis de un provider publicado):

```hcl
# Ejemplo ilustrativo. El provider y estos recursos
# todavía deben implementarse y documentarse.

resource "nimbus_project" "production" {
  name = "production"
}

resource "nimbus_application" "api" {
  project_id = nimbus_project.production.id
  name       = "catalog-api"
  source     = "ghcr.io/example/catalog-api:latest"
}
```

El provider deberá gestionar el ciclo de vida completo, detectar drift, soportar importación de recursos cuando sea posible y mantener un comportamiento idempotente.

## Seguridad

Nimbus administra contenedores, redes, secretos y servicios potencialmente expuestos a Internet. Por tanto, la seguridad es un requisito arquitectónico, no un complemento.

La implementación debe contemplar:

- Autenticación robusta y autorización basada en roles.
- Almacenamiento y entrega segura de secretos.
- Aislamiento de redes y servicios internos.
- Validación de imágenes, entradas y operaciones privilegiadas.
- Auditoría de acciones administrativas.
- TLS para endpoints expuestos.
- Backups protegidos y procedimientos de recuperación.
- Actualizaciones controladas y trazabilidad de cambios.

Consulta [SECURITY.md](SECURITY.md) para reportar vulnerabilidades. No utilices una instalación productiva como entorno de pruebas.

## Documentación

- [FEATURES.md](FEATURES.md): módulos, alcance y roadmap.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): arquitectura del sistema.
- [docs/INFRAESTRUCTURE.md](docs/INFRAESTRUCTURE.md): infraestructura.
- [CONTRIBUTING.md](CONTRIBUTING.md): guía de contribución.
- [SECURITY.md](SECURITY.md): reporte responsable de vulnerabilidades.
- [LICENSE.md](LICENSE.md): licencia del proyecto.

## Roadmap

El roadmap se organiza por dependencias, no por una fecha de lanzamiento prometida:

1. **Fundamentos:** identidad, proyectos, persistencia, configuración y auditoría.
2. **Runtime:** Docker provider, ciclo de vida de contenedores, redes y volúmenes.
3. **PaaS:** despliegues desde Git, builds, dominios, TLS y Cloudflared.
4. **Data services:** bases de datos, Redis, backups y restauración.
5. **Platform services:** cron jobs, storage, SMTP y observabilidad.
6. **AI services:** Ollama, modelos y endpoints internos.
7. **Infrastructure as Code:** API estable y Terraform Provider.
8. **Multi-node:** agentes de host, scheduling y gestión de múltiples nodos.

Consulta [FEATURES.md](FEATURES.md) para el desglose y los estados.

## Contribuir

Las contribuciones son bienvenidas. Antes de abrir un Pull Request, revisa [CONTRIBUTING.md](CONTRIBUTING.md). Para reportar vulnerabilidades, utiliza el procedimiento privado de [SECURITY.md](SECURITY.md).

## Licencia

Nimbus se distribuye bajo GNU Affero General Public License v3.0 (AGPL-3.0). Consulta [LICENSE.md](LICENSE.md).

---

**Nimbus — Build your own cloud.**
