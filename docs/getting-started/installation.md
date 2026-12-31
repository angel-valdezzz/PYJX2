# Instalación

## Requisitos

- Python 3.10 o superior, conforme a `pyproject.toml`.
- Acceso al repositorio y conexión a la instancia Jira/Xray compatible.
- Credenciales y permisos para consultar el plan, crear objetos y modificar resultados.
- Terminal para CLI o TUI.

!!! warning "Adaptación a tu instancia"
    Los perfiles QA y DEV de la versión actual utilizan URLs de ejemplo. Antes de operar contra una instancia real, revisa la [configuración y sus límites](configuration.md).

## Instalar desde el repositorio

~~~bash
git clone https://github.com/angel-valdezzz/PYJX2.git
cd PYJX2
~~~

=== "Pip"

    ~~~bash
    python -m venv .venv
    ~~~

    En PowerShell activa el entorno con:

    ~~~powershell
    .\.venv\Scripts\Activate.ps1
    python -m pip install .
    ~~~

    En Bash:

    ~~~bash
    source .venv/bin/activate
    python -m pip install .
    ~~~

=== "Poetry"

    ~~~bash
    poetry install --with dev,docs
    poetry run pyjx2 --help
    ~~~

Para desarrollo con Pip, usa `python -m pip install -e .` en lugar de la instalación normal.

## Verificar instalación

~~~bash
pyjx2 --help
pyjx2 setup --help
pyjx2 sync --help
~~~

## Abrir el manual y la interfaz

~~~bash
pyjx2 docs
pyjx2 tui
~~~

El comando `docs` abre primero la documentación empaquetada, si existe; para trabajar con la última fuente Markdown ejecuta `poetry run mkdocs serve` desde el repositorio. La [versión web](https://angel-valdezzz.github.io/PYJX2/) se publica por separado mediante GitHub Pages.

## Construir documentación en desarrollo

~~~bash
poetry install --with docs
poetry run mkdocs build --strict --site-dir site
poetry run mkdocs serve
~~~

Para regenerar el contenido distribuido dentro del paquete usa `poetry run mkdocs build --strict` antes de construir el wheel. No se descarga documentación ni se necesitan credenciales Jira para construir el sitio.
