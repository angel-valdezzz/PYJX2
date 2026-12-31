# TUI: interfaz de terminal

La interfaz Textual permite ejecutar las operaciones desde una terminal y ofrece controles de autenticación, preparación, sincronización y seguridad.

~~~bash
pyjx2 tui
~~~

## Navegación

| Atajo | Pantalla |
| --- | --- |
| F1 | Autenticación |
| F2 | Preparación (Setup) |
| F3 | Sincronización (Sync) |
| F4 | Seguridad |
| Ctrl+Q / Ctrl+C | Salir |

F5 corresponde a Configuración, actualmente deshabilitada. Usa Tab para pasar entre controles y el ratón cuando la terminal lo admita.

## F1 · Autenticación

Selecciona QA o DEV e introduce usuario y contraseña/token. La TUI requiere estos datos en el panel de autenticación; el archivo puede ser opcional.

## F2 · Preparación

1. Proporciona el Test Plan, título de la ejecución y aplicación.
2. Selecciona Clonar o Agregar.
3. Pulsa Ejecutar y revisa las llaves que aparecen en la bitácora.

!!! note "Controles aún no conectados"
    La pantalla muestra controles de fuentes de tests (archivo/Xray/manual), pero la ejecución actual llama a la fachada Setup con plan, título, aplicación y modo. No presupongas que esos controles modifican el origen.

## F3 · Sincronización

1. Ingresa la llave del Test Execution y selecciona la carpeta.
2. Indica estado, modo y extensiones.
3. Añade subgrupos por llave si necesitas estados distintos.
4. Ejecuta y revisa las entradas y resultados en la bitácora.

El flujo actual llama a la API sin transmitir explícitamente la casilla de recursividad; se utiliza el valor predeterminado recursivo. Para controlarlo, usa CLI o API.

## F4 · Seguridad

Los controles permiten convertir un texto en un token ENC, descifrarlo y copiarlo. Revisa los [límites de seguridad](../getting-started/security.md) antes de usar credenciales reales.

## Ayuda integrada

El botón de documentación abre el manual empaquetado cuando está disponible o inicia MkDocs en un repositorio local. Consulta la [documentación web](https://angel-valdezzz.github.io/PYJX2/) para ver la versión publicada.
