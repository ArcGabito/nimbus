# Nimbus — Features & Roadmap

Este documento define el alcance funcional objetivo de Nimbus. Es una especificación viva: los módulos enumerados no se consideran implementados por el mero hecho de aparecer aquí.

## Leyenda de estado

- [x] **Presente en la estructura:** hay archivos, proyectos o infraestructura inicial relacionada; no implica que la funcionalidad esté completa.
- [ ] **Planificado:** forma parte del alcance objetivo, pendiente de implementación o validación.
- [~] **En evaluación:** requiere decisión técnica, pruebas o definición adicional.

## 1. Control plane

### 1.1 Dashboard y administración
- [ ] Dashboard con resumen de infraestructura, aplicaciones, servicios, consumo y alertas.
- [ ] Vista global de hosts y nodos.
- [ ] Estado de recursos: healthy, degraded, stopped, failed y provisioning.
- [ ] Actividad reciente y timeline de operaciones.
- [ ] Búsqueda, filtros y etiquetas.
- [ ] Centro de notificaciones y alertas.

### 1.2 Identidad y acceso
- [ ] Usuarios, invitaciones y recuperación de acceso.
- [ ] Roles: Owner, Admin, Operator, Developer y Viewer.
- [ ] RBAC por organización, proyecto y recurso.
- [ ] Sesiones revocables y gestión de dispositivos.
- [ ] MFA / TOTP.
- [ ] API tokens con scopes, expiración y revocación.
- [ ] Auditoría de accesos y operaciones.

### 1.3 Organizaciones, proyectos y entornos
- [ ] Organizaciones y espacios de trabajo.
- [ ] Proyectos con recursos asociados.
- [ ] Entornos Development, Staging y Production.
- [ ] Variables y secretos por entorno.
- [ ] Cuotas y límites por proyecto.
- [ ] Etiquetas, metadatos y políticas de retención.

## 2. Application Platform / PaaS

### 2.1 Fuentes y despliegues
- [ ] Conexión con repositorios Git.
- [ ] Integración con GitHub, GitLab y proveedores compatibles.
- [ ] Deploy por push, webhook o ejecución manual.
- [ ] Buildpacks y Dockerfile.
- [ ] Deploy de frontend, backend, API, worker y aplicaciones estáticas.
- [ ] Deploy de imágenes desde OCI registries.
- [ ] Variables de entorno y secretos por deployment.
- [ ] Build logs, runtime logs y estado del deployment.
- [ ] Historial de deployments.
- [ ] Rollback a una versión anterior.
- [ ] Health checks y políticas de restart.
- [ ] Estrategias rolling y blue/green cuando la topología lo permita.
- [ ] Monorepos y configuración de build context.
- [ ] Configuración de recursos: CPU, memoria y almacenamiento.

### 2.2 Contenedores y servicios Docker
- [x] Infraestructura Docker inicial presente en `infra/docker/`.
- [ ] Crear, iniciar, detener, reiniciar y eliminar contenedores.
- [ ] Definir imágenes, comandos, entrypoints y variables.
- [ ] Gestionar puertos, redes y volúmenes.
- [ ] Health checks, restart policies y límites de recursos.
- [ ] Consola de logs y eventos.
- [ ] Exec controlado en contenedores.
- [ ] Gestión de stacks multi-container.
- [ ] Compatibilidad con Docker Compose como formato de entrada.
- [ ] Registro de cambios y operaciones.

### 2.3 Dominios, routing y TLS
- [ ] Dominios personalizados.
- [ ] Subdominios automáticos.
- [ ] Reverse proxy administrado.
- [ ] Certificados TLS automáticos y renovación.
- [ ] Redirects HTTP a HTTPS.
- [ ] Rutas por host y path.
- [ ] Configuración de headers y límites de request.
- [ ] WebSocket y streaming.
- [ ] Exposición privada, pública o restringida.

### 2.4 Cloudflare Tunnel
- [ ] Aprovisionamiento y administración de Cloudflared.
- [ ] Vincular túneles a servicios y dominios.
- [ ] Rutas públicas y privadas.
- [ ] Gestión de credenciales del túnel como secretos.
- [ ] Estado y logs del conector.
- [ ] Múltiples túneles y políticas de failover.
- [ ] Integración opcional con Cloudflare Access.
- [ ] No requerir puertos entrantes en el host cuando se use Tunnel.

> Cloudflare Tunnel es una integración con un proveedor externo. El uso de Nimbus no implica que Cloudflare sea obligatorio ni que sus servicios sean gratuitos.

## 3. Data Platform

### 3.1 Bases de datos
- [ ] Catálogo de motores soportados con versiones explícitas.
- [ ] Aprovisionamiento de instancias y bases de datos.
- [ ] Usuarios, roles y credenciales.
- [ ] Configuración de recursos y persistencia.
- [ ] Redes privadas y políticas de acceso.
- [ ] Backups programados y bajo demanda.
- [ ] Restauración completa y recuperación a un punto disponible según motor.
- [ ] Descarga y retención de backups.
- [ ] Métricas de conexiones, espacio y rendimiento.
- [ ] Actualización controlada de versiones.
- [ ] Importación de instancias existentes.

Motores candidatos:
- [ ] PostgreSQL.
- [ ] MySQL / MariaDB.
- [ ] Microsoft SQL Server.
- [ ] MongoDB.
- [ ] Otros motores mediante adaptadores.

La lista definitiva dependerá de pruebas de ciclo de vida, backup, restore, upgrades y licenciamiento de imágenes.

### 3.2 Cache y mensajería
- [ ] Redis.
- [ ] Valkey como alternativa compatible.
- [ ] Configuración de persistencia y memoria.
- [ ] Credenciales y ACL.
- [ ] Métricas y logs.
- [ ] Servicios de colas como módulo futuro.
- [ ] Políticas de backup cuando correspondan.

### 3.3 Object Storage y volúmenes
- [ ] Volúmenes persistentes para contenedores.
- [ ] Buckets de objetos.
- [ ] API compatible con S3 mediante un proveedor self-hosted.
- [ ] Access keys y políticas por bucket.
- [ ] Cuotas, versionado y lifecycle.
- [ ] Descarga y subida desde la interfaz.
- [ ] Uso de storage como destino de backups.
- [ ] Explorador de archivos con permisos.
- [ ] Replicación y redundancia como capacidad futura.

## 4. Compute & Scheduling

### 4.1 Hosts y nodos
- [ ] Registro de hosts.
- [ ] Agente Nimbus para nodos remotos.
- [ ] Inventario de CPU, RAM, disco y sistema operativo.
- [ ] Estado, heartbeat y conectividad.
- [ ] Etiquetas y grupos de nodos.
- [ ] Asignación manual de workloads.
- [ ] Scheduling multi-node como fase posterior.
- [ ] Drenado de nodos y mantenimiento.
- [ ] Políticas de capacidad y colocación.

### 4.2 Cron jobs y tareas programadas
- [ ] Crear tareas con expresión cron y zona horaria.
- [ ] Ejecutar comandos o contenedores aislados.
- [ ] Variables y secretos específicos.
- [ ] Timeout, retry y concurrencia.
- [ ] Historial de ejecuciones y exit codes.
- [ ] Logs por ejecución.
- [ ] Notificaciones ante fallos.
- [ ] Pausar, reanudar y ejecutar manualmente.

### 4.3 Workers
- [ ] Servicios worker persistentes.
- [ ] Procesos one-shot.
- [ ] Colas y consumidores.
- [ ] Límites de concurrencia.
- [ ] Reinicio y supervisión.

## 5. AI Platform

### 5.1 Ollama y modelos locales
- [ ] Aprovisionar Ollama como servicio administrado.
- [ ] Descargar, listar y eliminar modelos.
- [ ] Configurar almacenamiento de modelos.
- [ ] Configurar CPU, memoria y aceleración GPU.
- [ ] Exponer endpoints internos.
- [ ] Exposición externa explícita y protegida.
- [ ] Health checks y métricas.
- [ ] Gestión de versiones y actualización.

### 5.2 Agentes y workloads de IA
- [ ] Plantillas para desplegar agentes de IA en contenedores.
- [ ] Variables, secretos y herramientas por agente.
- [ ] Conexión a modelos locales mediante Ollama.
- [ ] APIs internas para aplicaciones y workers.
- [ ] Límites de recursos y cuotas.
- [ ] Logs, trazas y consumo.
- [ ] Aislamiento de agentes y herramientas.
- [ ] Catálogo de plantillas y stacks de IA.

Nimbus administrará la infraestructura de los agentes; no se asume que implementará por sí mismo un framework universal de agentes.

## 6. Email Platform

- [ ] Configuración de SMTP relay.
- [ ] Credenciales y secretos por proyecto.
- [ ] Dominios y remitentes autorizados.
- [ ] Configuración de SPF, DKIM y DMARC asistida.
- [ ] Integración con proveedores SMTP externos.
- [ ] Opción self-hosted mediante componentes compatibles.
- [ ] Logs de entrega, errores y rebotes cuando el proveedor lo soporte.
- [ ] Límites de envío y protección anti-abuso.
- [ ] Prueba de conexión y envío de prueba.

El envío de correo requiere reputación de IP, DNS correcto y controles anti-spam. No se debe prometer entregabilidad solo por desplegar un servidor SMTP.

## 7. Networking

- [ ] Redes Docker administradas.
- [ ] Segmentación por proyecto y entorno.
- [ ] DNS interno para servicios.
- [ ] Reglas de exposición y puertos.
- [ ] Comunicación service-to-service.
- [ ] Firewall host-aware.
- [ ] TLS y certificados.
- [ ] Integración Cloudflare Tunnel.
- [ ] VPN o acceso privado como integración futura.
- [ ] Políticas de egreso como capacidad avanzada.

## 8. Observability & Operations

### 8.1 Logs y métricas
- [ ] Logs centralizados por recurso.
- [ ] Filtros por host, servicio, entorno y periodo.
- [ ] Streaming de logs.
- [ ] Métricas CPU, RAM, disco, red y contenedores.
- [ ] Métricas específicas de bases de datos.
- [ ] Alertas configurables.
- [ ] Retención y exportación.
- [ ] Integración con OpenTelemetry como objetivo.

### 8.2 Backups y recuperación
- [x] Scripts iniciales `backup.sh` y `restore.sh` presentes.
- [ ] Backups por recurso y por proyecto.
- [ ] Programación y retención.
- [ ] Destinos locales y S3-compatible.
- [ ] Cifrado de backups.
- [ ] Verificación de integridad.
- [ ] Pruebas de restauración.
- [ ] Políticas de recuperación documentadas.
- [ ] Exportación de configuración de Nimbus.

### 8.3 Actualizaciones y mantenimiento
- [x] Scripts iniciales `install.sh`, `update.sh` y `uninstall.sh` presentes.
- [ ] Actualización controlada de Nimbus.
- [ ] Migraciones con preflight y rollback cuando sea viable.
- [ ] Actualización de servicios administrados.
- [ ] Ventanas de mantenimiento.
- [ ] Registro de versiones y cambios.

## 9. API & Terraform

### 9.1 API pública
- [ ] API versionada.
- [ ] Autenticación por tokens con scopes.
- [ ] OpenAPI / Swagger.
- [ ] Idempotency keys para operaciones críticas.
- [ ] Paginación, filtros y límites.
- [ ] Webhooks y eventos.
- [ ] Rate limiting.
- [ ] Auditoría de operaciones.

### 9.2 Terraform Provider
- [ ] Provider oficial `nimbus`.
- [ ] Configuración de endpoint y credenciales.
- [ ] Data sources para consultar recursos.
- [ ] Resources para proyectos y entornos.
- [ ] Resources para aplicaciones y deployments.
- [ ] Resources para dominios y rutas.
- [ ] Resources para bases de datos y Redis.
- [ ] Resources para buckets.
- [ ] Resources para cron jobs.
- [ ] Import de recursos existentes.
- [ ] Plan/apply idempotente y detección de drift.
- [ ] Documentación y ejemplos.
- [ ] Tests de aceptación contra una instancia de Nimbus.

## 10. Governance & Cost Management

- [ ] Cuotas por proyecto.
- [ ] Límites de CPU, RAM, disco y recursos.
- [ ] Consumo histórico.
- [ ] Alertas por umbrales.
- [ ] Asignación interna de costes por recurso.
- [ ] Políticas de retención y apagado.
- [ ] Gestión de capacidad del host.
- [ ] Reportes de utilización.

No se plantea inicialmente un sistema de facturación cloud pública. El primer objetivo es visibilidad y control del consumo de infraestructura propia.

## 11. Extensibilidad

- [ ] Sistema de providers/adapters.
- [ ] Catálogo de servicios y plantillas.
- [ ] Hooks y eventos de ciclo de vida.
- [ ] API para integraciones externas.
- [ ] Plugins con permisos explícitos.
- [ ] Versionado y compatibilidad de providers.

## 12. Roadmap sugerido

### Fase 0 — Fundamentos
- [ ] Definir modelo de organizaciones, proyectos, entornos y recursos.
- [ ] Completar autenticación, autorización y auditoría.
- [ ] Establecer contratos de aplicación e infraestructura.
- [ ] Definir estados y operaciones idempotentes.
- [ ] Documentar configuración y secretos.

### Fase 1 — Docker PaaS
- [ ] CRUD de aplicaciones y servicios.
- [ ] Docker Engine adapter.
- [ ] Redes, volúmenes, logs y health checks.
- [ ] Deploy de imágenes y Dockerfile.
- [ ] Dominios y reverse proxy.
- [ ] Cloudflared.

### Fase 2 — Data Services
- [ ] PostgreSQL.
- [ ] Redis / Valkey.
- [ ] Backups y restauración automatizados.
- [ ] Object storage S3-compatible.

### Fase 3 — Servicios de plataforma
- [ ] Cron jobs.
- [ ] Workers.
- [ ] SMTP relay e integraciones.
- [ ] Observabilidad y alertas.

### Fase 4 — AI Platform
- [ ] Ollama.
- [ ] Gestión de modelos.
- [ ] Plantillas de agentes.
- [ ] GPU/resource scheduling básico.

### Fase 5 — Terraform y API estable
- [ ] API pública versionada.
- [ ] Terraform Provider.
- [ ] Import, drift detection y acceptance tests.

### Fase 6 — Multi-node
- [ ] Agente remoto.
- [ ] Registro y heartbeat de nodos.
- [ ] Scheduling y políticas de colocación.
- [ ] Alta disponibilidad y recuperación.

## 13. Criterios de calidad transversales

Cada módulo que gestione recursos debe cumplir, como mínimo, con:

1. Ciclo de vida explícito: create, read, update, delete.
2. Validación antes de aplicar cambios.
3. Operaciones repetibles sin crear duplicados involuntarios.
4. Estado observable y errores accionables.
5. Logs sin secretos ni credenciales.
6. Límites de recursos y aislamiento.
7. Tests unitarios y de integración.
8. Documentación de configuración, backup, restore y actualización.
9. Compatibilidad versionada.
10. Comportamiento seguro ante fallos parciales.

---

**Principio rector:** Nimbus debe administrar infraestructura real de forma predecible. Una interfaz bonita que no puede reconciliar el estado, recuperar datos o explicar un fallo no es una plataforma cloud.
