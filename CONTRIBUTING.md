# Guía de contribución

Gracias por tu interés en contribuir a Nimbus. El objetivo es construir una plataforma self-hosted de infraestructura que sea segura, observable, extensible y mantenible.

## Antes de empezar

1. Lee el `README.md` para conocer la visión y la estructura.
2. Consulta `FEATURES.md` para identificar el alcance y el estado de los módulos.
3. Revisa `docs/ARCHITECTURE.md` y `docs/INFRAESTRUCTURE.md`.
4. Comprueba Issues y Pull Requests existentes para evitar trabajo duplicado.
5. Para cambios grandes, abre primero una discusión o Issue con la propuesta.

## Entorno de desarrollo

La solución observada utiliza .NET 10 y está organizada en:

```text
core/
├── Nimbus.Domain/
├── Nimbus.Application/
├── Nimbus.Infrastructure/
└── Nimbus.Web/

tests/
├── Nimbus.Application.UnitTests/
├── Nimbus.ArchitectureTests/
├── Nimbus.Domain.UnitTests/
└── Nimbus.Infrastructure.IntegrationTests/
```

Requisitos generales:

- .NET SDK 10.
- Git.
- Docker Engine y Docker Compose plugin para las pruebas que los necesiten.
- Bash para scripts operativos.
- Editor compatible con C# y .NET.

Comandos habituales:

```bash
dotnet restore Nimbus.slnx
dotnet build Nimbus.slnx
dotnet test Nimbus.slnx
dotnet run --project core/Nimbus.Web/Nimbus.Web.csproj
```

Si una contribución requiere servicios externos, documenta cómo configurarlos y cómo ejecutar las pruebas sin utilizar credenciales reales.

## Principios de arquitectura

- Mantén el dominio independiente de Docker, Cloudflare, Ollama y proveedores externos.
- Coloca reglas de negocio en Domain/Application, no en componentes de interfaz.
- Implementa integraciones externas mediante adaptadores en Infrastructure.
- Evita acoplar el dominio a modelos de SDK de terceros.
- Define contratos claros para operaciones de ciclo de vida.
- Favorece operaciones idempotentes y estados explícitos.
- No ejecutes operaciones privilegiadas desde la UI sin pasar por una capa autorizada.
- Documenta decisiones arquitectónicas importantes.

## Estándares de código

- Usa nombres descriptivos y consistentes.
- Prefiere código simple y explícito.
- Evita clases o métodos con responsabilidades múltiples.
- Valida entradas en los límites del sistema.
- Maneja errores de forma consistente y accionable.
- No registres contraseñas, tokens, claves privadas ni secretos.
- Utiliza cancelación en operaciones asíncronas largas cuando corresponda.
- Mantén las dependencias actualizadas y justificadas.
- No introduzcas dependencias solo para resolver una abstracción trivial.

## Cambios en infraestructura

Todo cambio que afecte Docker, redes, volúmenes, túneles, backups o servicios administrados debe explicar:

- Qué recursos crea o modifica.
- Qué permisos necesita.
- Qué puertos expone.
- Cómo almacena los datos.
- Qué ocurre al actualizar o eliminar el recurso.
- Cómo se realiza backup y restore.
- Cómo se recupera de un fallo parcial.
- Qué riesgos de seguridad introduce.

No publiques configuraciones con credenciales reales. Usa placeholders y ejemplos seguros.

## Pruebas

Incluye pruebas adecuadas al tipo de cambio:

- **Unit tests:** reglas de dominio y lógica de aplicación.
- **Architecture tests:** dependencias y límites entre capas.
- **Integration tests:** persistencia, adaptadores y operaciones externas.
- **Acceptance tests:** flujos completos de aprovisionamiento cuando existan.

Para operaciones destructivas, prueba explícitamente los errores, reintentos, cancelaciones y fallos parciales.

Antes de enviar un PR:

```bash
dotnet restore Nimbus.slnx
dotnet build Nimbus.slnx
dotnet test Nimbus.slnx
```

Si no puedes ejecutar una prueba, indícalo claramente en el Pull Request y explica el motivo.

## Commits

Se recomienda Conventional Commits:

```text
feat: add application deployment workflow
fix: prevent duplicate resource provisioning
docs: clarify backup and restore process
test: cover docker adapter lifecycle
refactor: isolate cloud provider integration
chore: update dependencies
security: restrict secret exposure in logs
```

Mantén cada commit enfocado y evita mezclar refactors no relacionados con cambios funcionales.

## Pull Requests

Un Pull Request debe incluir:

1. Resumen del problema y la solución.
2. Issue relacionado, si existe.
3. Alcance y decisiones de diseño.
4. Pruebas ejecutadas y resultados.
5. Cambios de configuración o migraciones.
6. Capturas de pantalla para cambios de UI cuando sean útiles.
7. Riesgos, limitaciones y pasos de operación.
8. Actualización de documentación cuando corresponda.

Mantén los PR pequeños y revisables. No marques una funcionalidad como completa si solo existe la interfaz o el contrato sin implementación operativa.

## Documentación y FEATURES

Actualiza `FEATURES.md` cuando una funcionalidad cambie de estado. Usa la leyenda definida en ese archivo:

- Presente en la estructura.
- Planificado.
- En evaluación.

La documentación debe reflejar el comportamiento real, incluyendo limitaciones y requisitos.

## Seguridad

No reportes vulnerabilidades públicamente. Sigue el proceso de `SECURITY.md`. Los cambios de autenticación, autorización, secretos, ejecución de comandos, Docker o exposición de red requieren especial atención.

## Licencia de contribuciones

Al enviar una contribución intencional para su inclusión en Nimbus, aceptas que se distribuya bajo la licencia del proyecto, GNU AGPL v3.0, salvo que se acuerde expresamente otra cosa con los titulares de derechos.

Debes tener derecho a enviar el código y conservar los avisos de copyright y licencias de terceros. No envíes código copiado de fuentes incompatibles ni contenido cuya licencia no puedas acreditar.

## Código de conducta

Se espera una participación respetuosa, técnica y constructiva. No se toleran acoso, discriminación, amenazas, ataques personales ni publicación de información privada.

Los mantenedores pueden editar, rechazar o cerrar contribuciones que incumplan estas reglas o que no se ajusten a los objetivos y estándares del proyecto.

---

Gracias por ayudar a construir Nimbus.
