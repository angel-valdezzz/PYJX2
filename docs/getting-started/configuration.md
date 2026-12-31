# Configuración

## Origen y precedencia

La CLI admite un archivo TOML o JSON, las variables de entorno y parámetros de autenticación/proyecto.

<div class="pyjx2-steps" markdown>

1. Se selecciona el archivo indicado mediante `--config` o se busca `pyjx2.toml` y después `pyjx2.json` en el directorio de trabajo.
2. Si existe el archivo, se valida su esquema **antes** de aplicar variables de entorno.
3. Las variables de entorno no vacías sustituyen sus campos correspondientes.
4. Los valores de autenticación y proyecto enviados por la CLI se aplican encima.

</div>

!!! important "Comportamiento de la versión actual"
    Los comandos Setup y Sync declaran `--env QA` por defecto y requieren sus argumentos operativos (plan, título, aplicación o ejecución, carpeta, estado). Los valores `[setup]` y `[sync]` del archivo se cargan en Settings, pero la CLI actual no los usa para sustituir estos argumentos. Indica `--env DEV` explícitamente si corresponde.

## Variables disponibles

| Variable | Campo |
| --- | --- |
| `PYJX2_AUTH_USERNAME` | `auth.username` |
| `PYJX2_AUTH_PASSWORD` | `auth.password` |
| `PYJX2_AUTH_ENV` | `auth.env` (QA/DEV) |
| `PYJX2_PROJECT_KEY` | `project.key` |

En CI, utiliza secretos del proveedor como variables de entorno, sin imprimir sus valores. Si no hay archivo de configuración, se admiten credenciales aportadas por entorno.

## Ejemplo TOML

~~~toml
[auth]
env = "QA"
username = "usuario-ejemplo"
password = "CREDENCIAL_DE_EJEMPLO"

[project]
key = "PROJ"

[setup]
test_plan_key = "PROJ-100"
execution_summary = "Regresión de ejemplo"
test_mode = "clone"

[sync]
execution_key = "PROJ-200"
folder = "./evidencias"
status = "PASS"
recursive = true
upload_mode = "append"
allowed_extensions = [".pdf", ".png"]
~~~

## Ejemplo JSON equivalente de autenticación

~~~json
{
  "auth": {
    "env": "QA",
    "username": "usuario-ejemplo",
    "password": "CREDENCIAL_DE_EJEMPLO"
  },
  "project": {"key": "PROJ"}
}
~~~

No guardes claves reales en archivos versionados. Consulta los archivos de ejemplo del repositorio y [Seguridad](security.md).

## Entorno y proyecto

El código selecciona perfiles internos QA/DEV mediante `_ENV_ENDPOINTS` en `pyjx2/infrastructure/config/settings.py`. Los perfiles contienen endpoints de ejemplo y rutas Raven. No hay un parámetro público de URL en la CLI ni un campo de URL en el esquema actual; una integración real debe adaptar y validar estos perfiles con su instancia Jira/Xray. No se garantiza compatibilidad directa con Jira Cloud.

El proyecto de destino se toma de `project.key` (o `--project-key`); si no está definido, Setup infiere el prefijo de la llave del Test Plan.
