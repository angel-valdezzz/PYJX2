# Buenas prácticas y solución de problemas

## Antes de operar

- [ ] Confirmar entorno y proyecto de destino.
- [ ] Validar permisos, llaves y resúmenes del plan/ejecución.
- [ ] Revisar evidencias y correspondencias en una muestra.
- [ ] Elegir clone/add y append/replace conscientemente.
- [ ] Inyectar credenciales desde secretos y evitar logs sensibles.

## Diagnóstico rápido

| Síntoma | Qué revisar |
| --- | --- |
| Missing required configuration | Variables `PYJX2_AUTH_*`, archivo seleccionado y claves bajo `auth`. |
| Error de esquema | Un archivo presente debe cumplir el esquema antes de aplicar variables de entorno. |
| Falla de conexión | Perfiles QA/DEV, endpoints, red, permisos y configuración de la instancia. |
| Test Plan no válido | Llave fuente, proyecto, existencia y permisos de consulta. |
| Directorio no encontrado | Ruta relativa desde el directorio de ejecución, permisos y existencia. |
| Archivos sin asociación | Nombre empieza por summary exacto, extensión permitida y subcarpetas. |
| Test sin evidencia | Confirmar summary de la ejecución destino y existencia del archivo. |
| Estado inválido | Usar PASS, FAIL, TODO, EXECUTING o ABORTED. |
| Estado incorrecto | Mapa por llave destino y estado por defecto, especialmente tras clonar. |
| Test actualizado pero sin adjunto | Revisar errores de carga y permisos de evidencia en Xray. |
| El manual local está desactualizado | Regenerar MkDocs antes de construir el paquete o abrir la versión web. |

## Reejecución

No existe una garantía de idempotencia global.

- Setup: revisa los objetos existentes; volver a ejecutar puede crear duplicados.
- Sync append: comprueba los archivos ya subidos antes de repetir.
- Sync replace: conserva una copia de las evidencias que necesitas y verifica el resultado tras reemplazar.
- No bases el éxito de un pipeline exclusivamente en el código de salida de la CLI.

## Mantenimiento del manual

Ejecuta desde la raíz:

~~~bash
poetry run mkdocs build --strict --site-dir site
poetry run mkdocs serve
~~~

El sitio web se crea desde Markdown mediante GitHub Actions; no necesita acceso a Jira/Xray. Para preparar un wheel con contenido actualizado, ejecuta `poetry run mkdocs build --strict` antes de empaquetar.
