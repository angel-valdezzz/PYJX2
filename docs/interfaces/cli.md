# CLI: comandos y opciones

La CLI está construida con Typer. Puedes consultar los parámetros actuales sin conectar Jira:

~~~bash
pyjx2 --help
pyjx2 setup --help
pyjx2 sync --help
pyjx2 config --help
~~~

## Autenticación y proyecto

Estas opciones se indican **después** de `setup` o `sync`, no antes del subcomando.

| Opción | Alias | Descripción |
| --- | --- | --- |
| `--config` | `-c` | Ruta al archivo TOML/JSON. |
| `--env` | | QA por defecto o DEV. |
| `--jira-username` | `-u` | Usuario Jira. |
| `--password` | `-p` | Credencial (mejor inyectar mediante entorno). |
| `--project-key` | | Proyecto de destino. |

## Setup

~~~bash
pyjx2 setup --test-plan PROJ-100 --execution-summary "Sprint 10" --application APP_WEB --test-mode clone
~~~

| Opción | Alias | Requerido / valor por defecto |
| --- | --- | --- |
| `--test-plan` | | Requerido |
| `--execution-summary` | `-e` | Requerido |
| `--application` | `-a` | Requerido |
| `--test-mode` | `-m` | `clone` (o `add`) |

## Sync

~~~bash
pyjx2 sync --execution PROJ-200 --folder ./evidencias --status FAIL --extensions .pdf,.png --mode append
~~~

| Opción | Alias | Requerido / valor por defecto |
| --- | --- | --- |
| `--execution` | `-e` | Requerido |
| `--folder` | `-f` | Requerido |
| `--status` | `-s` | Requerido |
| `--recursive / --no-recursive` | `-r / -R` | Recursivo |
| `--mode` | `-m` | `append` (o `replace`) |
| `--extensions` | | `.pdf` |
| `--status-map` | | JSON de estados por llave |

## Utilidades

| Comando | Acción |
| --- | --- |
| `pyjx2 tui` | Abre la TUI. Admite `--config`. |
| `pyjx2 docs` | Abre manual empaquetado o inicia MkDocs si hay repositorio local. |
| `pyjx2 config encrypt-pass VALOR` | Cifra el valor ficticio. |
| `pyjx2 config decrypt-pass TOKEN` | Descifra un token; muestra texto plano. |

Consulta [Seguridad](../getting-started/security.md) antes de manejar credenciales.

## Códigos de salida

Setup y Sync manejan errores fatales con código de salida 1 y determinados parámetros inválidos con código 1 o 2. Algunas operaciones parciales de Sync solo se reflejan en el resumen o los errores de la salida. No trates el código cero como garantía de que todos los archivos fueron cargados.
