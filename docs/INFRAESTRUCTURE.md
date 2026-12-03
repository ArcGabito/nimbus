# Nimbus — Infrastructure

> **Estado:** diseño de infraestructura objetivo. La presencia de Docker Compose y scripts en el repositorio representa una base inicial; las capacidades descritas como objetivos no deben considerarse disponibles hasta que exista implementación, pruebas y documentación operativa.

## 1. Objetivo

Este documento define cómo instalar, configurar y operar Nimbus como una plataforma cloud self-hosted.

Nimbus debe comenzar en un único servidor y evolucionar hacia múltiples nodos sin cambiar el modelo conceptual de administración.

La infraestructura se divide en tres categorías:

- **Nimbus Core:** componentes necesarios para operar la plataforma.
- **Managed Workloads:** aplicaciones y servicios desplegados mediante Nimbus.
- **External Integrations:** proveedores externos opcionales, como Cloudflare y SMTP Relay.

## 2. Topología de infraestructura

### 2.1 Single-node

La primera versión debe funcionar en un único servidor Linux.

```mermaid
flowchart TB
    INTERNET((Internet)) --> CF[Cloudflare DNS / Tunnel]
    CF --> EDGE[Ingress / Reverse Proxy]
    EDGE --> WEB[Nimbus Web / API]

    subgraph HOST[Linux Server]
        WEB --> META[(Metadata Database)]
        WEB --> QUEUE[Operations Queue]
        WEB --> DOCKER[Docker Engine]

        DOCKER --> APPS[Applications / Frontends / APIs]
        DOCKER --> DB[Managed Databases]
        DOCKER --> CACHE[Redis / Valkey]
        DOCKER --> STORAGE[Object Storage]
        DOCKER --> AI[Ollama / AI Workloads]
        DOCKER --> MAIL[SMTP Relay]
        DOCKER --> CRON[Scheduled Jobs]
    end

    APPS --> VOL[(Persistent Volumes)]
    DB --> VOL
    STORAGE --> VOL
    AI --> VOL

    HOST --> BACKUP[External Backup Destination]
```

La meta inicial es permitir instalar, actualizar, respaldar y restaurar Nimbus en un host sin depender de un cluster.

### 2.2 Multi-node futuro

```mermaid
flowchart TB
    USERS[Users / API / Terraform] --> CP[Nimbus Control Plane]
    CP --> META[(Metadata Database)]
    CP --> QUEUE[Durable Operations Queue]

    QUEUE --> A1[Nimbus Agent — Node A]
    QUEUE --> A2[Nimbus Agent — Node B]
    QUEUE --> A3[Nimbus Agent — Node C]

    A1 --> D1[Docker Workloads]
    A2 --> D2[Docker Workloads]
    A3 --> D3[Docker Workloads]

    A1 --> OBS[Central Telemetry]
    A2 --> OBS
    A3 --> OBS
```

La topología multi-node requiere agentes autenticados, protocolo versionado, heartbeat, control de capacidad y recuperación ante desconexiones.

Docker Compose por sí solo no proporciona scheduling distribuido.

## 3. Requisitos del host

### 3.1 Sistema operativo

Objetivo inicial:

- Distribución Linux Server con soporte vigente.
- Arquitectura x86_64 como primera plataforma.
- Docker Engine.
- Docker Compose Plugin.
- Acceso administrativo durante la instalación.
- Conectividad DNS y acceso saliente a Internet.

Las distribuciones soportadas deben publicarse después de probar instalación, actualización y desinstalación en cada una.

### 3.2 Recursos del servidor

Valores orientativos para planificar instalaciones:

| Perfil | CPU | RAM | Almacenamiento |
|---|---:|---:|---:|
| Laboratorio | 2 vCPU | 4 GB | 40 GB SSD |
| Instalación pequeña | 4 vCPU | 8 GB | 100 GB SSD |
| Producción con workloads | Según carga | Según carga | Según datos |
| IA local | Según modelo | Según modelo | SSD amplio; GPU opcional |

Estos valores no son requisitos certificados. Bases de datos, compilaciones, Ollama y almacenamiento pueden necesitar recursos considerablemente mayores.

### 3.3 Red y puertos

- Publicar únicamente los puertos necesarios.
- Preferir túneles salientes cuando se utilice Cloudflare Tunnel.
- No exponer Docker Engine ni su socket a Internet.
- Mantener bases de datos y cache en redes privadas.
- Definir puertos administrativos.
- Documentar reglas de firewall.
- Restringir la comunicación entre nodos.

Los puertos concretos deben definirse en el despliegue real y documentarse en la configuración de instalación.

## 4. Componentes de infraestructura

### 4.1 Nimbus Core

Componentes lógicos:

- Nimbus Web.
- Nimbus API.
- Persistencia de metadatos.
- Procesador de operaciones.
- Cola durable o mecanismo equivalente.
- Gestión de secretos.
- Auditoría.
- Telemetría.

En la primera versión, algunos componentes pueden residir en el mismo proceso o contenedor. La separación debe responder a necesidades reales de disponibilidad, escalabilidad o aislamiento.

### 4.2 Docker Engine

Docker Engine será el runtime inicial.

Nimbus deberá administrar:

- Imágenes OCI.
- Registros de contenedores.
- Contenedores.
- Políticas de reinicio.
- Redes.
- Puertos.
- Volúmenes.
- Health checks.
- Límites de CPU y memoria.
- Logs.
- Eventos.
- Aplicaciones compuestas por múltiples contenedores.

El acceso al Docker socket equivale a privilegios elevados sobre el host. Debe minimizarse quién puede acceder y evitar montarlo en workloads de usuarios.

### 4.3 Ingress y Cloudflare Tunnel

Nimbus debe soportar dos patrones.

**Ingress tradicional**

- Reverse proxy en el servidor.
- DNS apuntando al host.
- Certificados TLS.
- Enrutamiento por hostname.
- Reglas de acceso.

**Cloudflare Tunnel**

- Conector saliente.
- Publicación de servicios internos.
- Sin necesidad de abrir puertos entrantes para el túnel.
- Configuración de hostnames.
- Gestión de credenciales.
- Supervisión del estado de conexión.

Cloudflare debe ser una integración opcional. Nimbus no debe requerir una cuenta de Cloudflare para funcionar.

Requisitos del módulo:

- Asociar hostname con servicio y puerto interno.
- Validar conflictos.
- Proteger tokens.
- Mostrar estado del túnel.
- Gestionar cambios de configuración.
- Permitir rollback.
- Soportar rutas privadas cuando el proveedor lo permita.

Cloudflare Tunnel no reemplaza la autenticación propia de las aplicaciones.

### 4.4 Bases de datos

Motores candidatos:

- PostgreSQL.
- MySQL / MariaDB.
- Microsoft SQL Server.
- MongoDB, sujeto a priorización.

Cada servicio debe definir:

- Versión de imagen soportada.
- Configuración.
- Volumen persistente.
- Usuarios.
- Credenciales.
- Red.
- Exposición.
- Health check.
- Backup.
- Restore.
- Upgrade.
- Logs.
- Métricas.

Una base de datos no debe tratarse como un contenedor efímero. La persistencia y la recuperación forman parte del aprovisionamiento.

### 4.5 Cache

Redis y/o Valkey podrán ofrecerse como servicios administrados.

Configuración:

- Versión de imagen.
- Memoria máxima.
- Política de eviction.
- Autenticación o ACL.
- Persistencia configurable.
- Red privada.
- Health checks.
- Logs y métricas.

La persistencia debe adaptarse al uso. Una cache descartable no tiene los mismos requisitos que un servicio que conserva datos en memoria.

### 4.6 Object Storage y volúmenes

Nimbus debe diferenciar:

**Persistent Volumes**

Almacenamiento asociado al ciclo de vida de un contenedor o servicio.

**Object Storage**

Buckets y objetos accesibles mediante API.

Un proveedor S3-compatible puede utilizarse para ofrecer almacenamiento self-hosted o externo.

Requisitos:

- Creación de buckets.
- Gestión de credenciales.
- Políticas de acceso.
- Cuotas.
- Uso de almacenamiento.
- Versionado cuando esté soportado.
- Lifecycle cuando esté soportado.
- Backups.
- Cifrado.
- Separación de datos.

El almacenamiento local de un único host no equivale a almacenamiento redundante.

### 4.7 Cron Jobs y Workers

Las tareas programadas deben soportar:

- Expresión cron.
- Zona horaria explícita.
- Imagen o comando.
- Variables de entorno.
- Secretos.
- Timeout.
- Reintentos.
- Concurrencia.
- Historial.
- Logs.
- Código de salida.

El scheduler debe persistir la planificación y el historial. No debe depender exclusivamente de timers en memoria dentro del proceso web.

### 4.8 Ollama y servicios de IA

Ollama será un servicio opcional.

Requisitos:

- Volumen persistente para modelos.
- Límites de CPU.
- Límites de RAM.
- Acceso a GPU cuando esté soportado.
- Red interna por defecto.
- Descarga de modelos.
- Actualización controlada.
- Health checks.
- Métricas.
- Protección de endpoints externos.

Los agentes de IA se ejecutarán como workloads independientes. Nimbus administrará su infraestructura, configuración y conectividad; la lógica de los agentes pertenecerá a las aplicaciones o frameworks utilizados.

### 4.9 SMTP y correo electrónico

Nimbus debe permitir conectar un relay SMTP externo y, como opción avanzada, desplegar componentes de correo self-hosted.

La entrega de correo requiere:

- Dominio propio.
- SPF.
- DKIM.
- DMARC.
- Gestión de reputación IP.
- Protección contra abuso.
- Límites de envío.
- Monitoreo de errores y rebotes.

Instalar un servidor SMTP no garantiza que los correos lleguen a la bandeja de entrada. Para muchos despliegues será más fiable utilizar un proveedor de correo transaccional.

## 5. Redes y aislamiento

### 5.1 Segmentación

Separar conceptualmente:

- Red del Control Plane.
- Red de Ingress.
- Redes de aplicaciones.
- Redes de datos.
- Red administrativa de nodos.

Los servicios de datos no deben publicarse automáticamente.

La conectividad entre workloads debe ser explícita y limitarse al proyecto o entorno correspondiente.

### 5.2 DNS y dominios

Nimbus deberá gestionar:

- Hostnames de aplicaciones.
- Resolución interna.
- Validación de conflictos.
- Certificados.
- Renovación.
- Rutas HTTP y HTTPS.
- WebSockets.
- Streaming cuando el proxy lo soporte.

La integración con APIs de proveedores DNS será opcional.

### 5.3 Seguridad de red

- No publicar bases de datos por defecto.
- No compartir redes entre proyectos sin autorización.
- Evitar contenedores privilegiados.
- Restringir capacidades y montajes del host.
- Aplicar límites de CPU, memoria y almacenamiento.
- Controlar el tráfico entre servicios.

## 6. Persistencia y estructura de almacenamiento

La ruta raíz de datos debe ser configurable.

Como convención propuesta:

```text
/var/lib/nimbus/
│
├── control-plane/
│   ├── database/
│   ├── queue/
│   └── state/
│
├── workloads/
│   ├── volumes/
│   └── bind-mounts/
│
├── storage/
├── models/
├── backups/
└── logs/
```

Este layout es una propuesta, no una ruta fija ya implementada.

Se deben documentar permisos, ownership, espacio requerido y políticas de eliminación.

Los datos del Control Plane no deben mezclarse con los datos de los workloads.

## 7. Backups y recuperación

### 7.1 Datos que deben respaldarse

- Base de datos de metadatos.
- Configuración del Control Plane.
- Secretos cifrados.
- Material de claves mediante procedimiento seguro.
- Volúmenes seleccionados.
- Bases de datos.
- Buckets.
- Configuración de nodos.
- Inventario de recursos.

### 7.2 Política de backups

Cada recurso debe definir:

- Frecuencia.
- Retención.
- Destino.
- Cifrado.
- Ventana de ejecución.
- Política ante fallos.
- Procedimiento de restauración.

Los backups deben copiarse fuera del host para protegerse ante pérdida física o compromiso del servidor.

Un backup no verificado no debe considerarse una estrategia completa de recuperación.

### 7.3 Restore

Procedimiento recomendado:

1. Verificar integridad.
2. Confirmar compatibilidad de versiones.
3. Identificar recursos afectados.
4. Advertir sobre sobrescrituras.
5. Restaurar en un entorno controlado.
6. Validar salud y consistencia.
7. Registrar operación y resultado.

Los scripts `backup.sh` y `restore.sh` presentes en el proyecto representan una base inicial. Cada motor requiere pruebas específicas.

## 8. Instalación, actualización y desinstalación

El repositorio contiene scripts iniciales:

```text
scripts/
├── install.sh
├── update.sh
├── uninstall.sh
├── backup.sh
└── restore.sh
```

### 8.1 Instalación

El instalador debe:

- Validar distribución y permisos.
- Comprobar dependencias.
- Verificar puertos y rutas.
- Crear directorios con permisos restrictivos.
- Generar o solicitar secretos seguros.
- Descargar imágenes con versiones fijadas.
- Aplicar migraciones controladamente.
- Verificar health checks.
- Mostrar URLs y pasos de DNS.

### 8.2 Actualización

El actualizador debe:

- Verificar compatibilidad.
- Verificar espacio disponible.
- Crear backup previo cuando corresponda.
- Descargar versiones fijadas.
- Aplicar migraciones.
- Actualizar servicios en orden.
- Verificar health checks.
- Permitir rollback documentado cuando sea viable.

### 8.3 Desinstalación

El desinstalador debe:

- Diferenciar eliminar Nimbus de eliminar workloads.
- Solicitar confirmación explícita para borrar datos.
- Permitir conservar volúmenes.
- Permitir conservar backups.
- No eliminar recursos externos sin autorización.
- Informar qué datos permanecen en el host.

## 9. Configuración y gestión de secretos

Principios:

- No incluir secretos reales en el repositorio.
- Proporcionar `.env.example` sin credenciales sensibles.
- Validar configuración al iniciar.
- Cifrar secretos persistidos.
- Redactar secretos en logs y respuestas API.
- Permitir rotación y revocación.
- Restringir acceso a secretos por proyecto y workload.
- Evitar pasar secretos mediante argumentos de procesos visibles.

Las claves maestras requieren un procedimiento seguro de backup y recuperación. Perderlas puede hacer irrecuperables los secretos cifrados.

## 10. Observabilidad y mantenimiento

Nimbus debe recopilar:

- Salud del Control Plane.
- Estado y heartbeat de nodos.
- CPU.
- RAM.
- Disco.
- Red.
- Estado de contenedores.
- Logs de build.
- Logs de runtime.
- Logs de operaciones.
- Métricas de bases de datos.
- Métricas de cache.
- Resultado de cron jobs.
- Resultado de backups.
- Estado de túneles e ingress.

Se recomienda utilizar instrumentación compatible con OpenTelemetry y exportadores configurables.

La retención debe ser configurable para evitar que logs y métricas llenen el disco.

## 11. Terraform e infraestructura como código

Terraform debe utilizar la API de Nimbus.

No debe conectarse directamente al Docker socket.

El provider futuro debe contemplar:

- Autenticación por token.
- Endpoint configurable.
- Recursos versionados.
- Data sources.
- Operaciones asíncronas.
- Importación de recursos.
- Atributos sensibles.
- Errores y timeouts documentados.

Ejemplo conceptual:

```hcl
terraform {
  required_providers {
    nimbus = {
      source  = "blackmount/nimbus"
      version = "~> 0.1"
    }
  }
}

provider "nimbus" {
  endpoint = var.nimbus_endpoint
  token    = var.nimbus_token
}

resource "nimbus_project" "production" {
  name = "production"
}

resource "nimbus_application" "web" {
  project_id = nimbus_project.production.id
  name       = "web"
  source     = "registry.example.com/acme/web:1.0.0"
  replicas   = 1
}
```

Este ejemplo ilustra la experiencia deseada. No representa recursos disponibles hasta implementar y publicar un provider real.

## 12. Matriz de disponibilidad

| Capacidad | Situación observada en el repositorio | Objetivo |
|---|---|---|
| Solución .NET | Proyectos Domain, Application, Infrastructure y Web | Mantener arquitectura modular |
| Interfaz | Proyecto Blazor inicial | Panel de administración |
| Docker | Dockerfile y Compose iniciales | Gestión de workloads |
| SQL | Script `infra/sql/init.sql` | Persistencia versionada |
| Instalación | Script inicial | Instalador reproducible |
| Backup / Restore | Scripts iniciales | Backups consistentes por servicio |
| Actualización | Script inicial | Actualización segura |
| Cloudflare Tunnel | No confirmado | Integración opcional |
| Bases de datos administradas | No confirmado | Catálogo de motores |
| Redis / Valkey | No confirmado | Cache administrada |
| Object Storage | No confirmado | Buckets S3-compatible |
| Cron / Workers | No confirmado | Scheduler y ejecución aislada |
| Ollama / Agentes | No confirmado | Workloads de IA opcionales |
| SMTP | No confirmado | Relay externo y opción self-hosted |
| Multi-node | No confirmado | Agentes y scheduling |
| Terraform | No confirmado | Provider oficial sobre API |

## 13. Operación segura en producción

Antes de exponer Nimbus a Internet:

- Configurar TLS y dominio.
- Habilitar autenticación fuerte.
- Implementar MFA cuando esté disponible.
- Restringir acceso administrativo.
- Mantener el host y Docker actualizados.
- Configurar firewall.
- Mantener redes privadas.
- Utilizar secretos únicos y rotables.
- Configurar backups externos.
- Probar restauraciones.
- Revisar permisos de volúmenes.
- Evitar contenedores privilegiados.
- Establecer límites de recursos.
- Configurar alertas de disco y memoria.
- Definir retención de logs.
- Documentar recuperación ante incidentes.

Nimbus no debe presentarse como una plataforma de alta disponibilidad mientras el Control Plane, su base de metadatos o el almacenamiento dependan de un único host sin redundancia.

## 14. Decisiones operativas pendientes

Antes de declarar una instalación production-ready, deben definirse y probarse:

- Distribuciones Linux soportadas.
- Versiones de Docker Engine.
- Base de datos de metadatos.
- Cola y workers de operaciones.
- Reverse proxy e ingress.
- Proveedor de certificados.
- Directorio de datos.
- Estrategia de volúmenes.
- Cifrado y recuperación de secretos.
- Proveedores y versiones de bases de datos.
- Política de backups y retención.
- Soporte GPU para Ollama.
- Comunicación y autenticación de agentes.
- Métricas, logs y alertas.
- Compatibilidad y ciclo de vida del Terraform Provider.