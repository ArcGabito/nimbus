# Política de seguridad

La seguridad es crítica para Nimbus porque la plataforma administra contenedores, redes, credenciales, bases de datos y servicios que pueden estar expuestos a Internet.

## Versiones con soporte

Durante la etapa inicial de desarrollo, la rama principal puede cambiar de forma incompatible. Las versiones que reciben actualizaciones de seguridad deberán indicarse en las notas de cada release.

No asumas que una versión de desarrollo es adecuada para producción.

## Reportar una vulnerabilidad

**No publiques vulnerabilidades sin corregir en Issues, Pull Requests ni discusiones públicas.**

Para reportar un problema:

1. Utiliza la función **Private vulnerability reporting** del repositorio, si está habilitada.
2. Si no está disponible, contacta de forma privada a los mantenedores mediante el canal de seguridad publicado en el perfil u organización oficial del proyecto.
3. Incluye pasos de reproducción, impacto potencial, versión afectada y cualquier prueba de concepto no destructiva.

No se ha definido una dirección de correo de seguridad en este documento para evitar publicar una dirección no confirmada. Los mantenedores deben configurar un canal privado antes de anunciar Nimbus como apto para producción.

## Qué incluir en un reporte

- Descripción y contexto.
- Versiones, commit o release afectado.
- Configuración necesaria para reproducir el problema.
- Pasos de reproducción.
- Impacto y escenarios de explotación.
- Evidencia, logs o PoC, eliminando secretos y datos personales.
- Mitigación conocida, si existe.

## Alcance de seguridad

Son especialmente relevantes:

- Escalada de privilegios entre usuarios, proyectos o tenants.
- Acceso no autorizado al Docker Engine o al host.
- Ejecución arbitraria de comandos fuera del contenedor previsto.
- Escape de contenedores o aislamiento insuficiente.
- Exposición de secretos, tokens, claves o variables sensibles.
- Acceso no autorizado a bases de datos, volúmenes o backups.
- SSRF, path traversal, injection y deserialización insegura.
- Fallos de autenticación, autorización o gestión de sesiones.
- Abuso de API, webhooks, cron jobs o agentes.
- Exposición accidental de servicios internos mediante proxy o túneles.
- Vulnerabilidades en la cadena de suministro de imágenes y dependencias.

## Objetivos de respuesta

Los siguientes son objetivos operativos, no una garantía contractual:

- Acuse de recibo: dentro de 5 días hábiles.
- Evaluación inicial: dentro de 10 días hábiles.
- Actualizaciones: cuando exista nueva información material.
- Divulgación coordinada: después de disponer de una corrección o mitigación razonable.

La severidad se determinará según impacto, explotabilidad, alcance y privilegios requeridos. Los casos críticos pueden requerir una respuesta acelerada.

## Prácticas de seguridad para operadores

- No expongas el socket de Docker a redes públicas.
- Ejecuta Nimbus con el mínimo privilegio posible.
- Mantén Docker, el host y las imágenes actualizados.
- No reutilices credenciales entre servicios.
- Guarda secretos fuera del repositorio y de los logs.
- Usa TLS en las interfaces expuestas.
- Restringe el acceso a paneles administrativos.
- Separa redes de aplicaciones, bases de datos y servicios internos.
- Cifra y protege los backups.
- Prueba periódicamente la restauración.
- Revisa los permisos de túneles, tokens y webhooks.
- Mantén un inventario de imágenes y dependencias.

## Divulgación responsable

Solicitamos que los investigadores den a los mantenedores una oportunidad razonable para validar y corregir el problema antes de divulgarlo públicamente. Actúa de buena fe, evita acceder a datos de terceros y no interrumpas servicios ni destruyas información.

## Secretos publicados accidentalmente

Si detectas una credencial expuesta, no la copies en un Issue. Notifica el incidente por el canal privado. El operador debe revocar o rotar inmediatamente la credencial, evaluar el alcance y revisar los logs de acceso.
