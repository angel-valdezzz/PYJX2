---
hide:
  - toc
---

# Manual de PYJX2

<div class="pyjx2-hero" markdown>

<div markdown>

## Del plan a la evidencia

Prepara ejecuciones de prueba en Jira/Xray y sincroniza resultados y archivos de evidencia desde la misma herramienta.

[Empezar :material-arrow-right:](getting-started/quickstart.md){ .md-button .md-button--primary }
[Ver referencia CLI](interfaces/cli.md){ .md-button }

</div>

<div class="pyjx2-flow" markdown>

**:material-clipboard-list-outline: Planifica**  
Test Plan y casos fuente

:material-arrow-down:

**:material-source-branch: Prepara**  
Test Execution y Test Set

:material-arrow-down:

**:material-cloud-upload-outline: Sincroniza**  
Estados y evidencias

</div>

</div>

## ¿Qué necesitas hacer?

<div class="grid cards" markdown>

-   :material-rocket-launch-outline:{ .lg .middle } **Instalar y configurar**

    ---

    Prepara Python, el entorno y la autenticación.

    [Instalación :material-arrow-right:](getting-started/installation.md)

-   :material-clipboard-text-outline:{ .lg .middle } **Preparar una regresión**

    ---

    Crea una ejecución y organiza tests clonados u originales.

    [Guía Setup :material-arrow-right:](user-guides/setup.md)

-   :material-sync:{ .lg .middle } **Subir evidencias**

    ---

    Asocia archivos por resumen, aplica estados y revisa resultados.

    [Guía Sync :material-arrow-right:](user-guides/sync.md)

-   :material-console:{ .lg .middle } **Automatizar por consola**

    ---

    Consulta comandos, argumentos y ejemplos reproducibles.

    [CLI :material-arrow-right:](interfaces/cli.md)

-   :material-monitor-dashboard:{ .lg .middle } **Operar manualmente**

    ---

    Utiliza la interfaz Textual desde la terminal.

    [TUI :material-arrow-right:](interfaces/tui.md)

-   :material-code-braces:{ .lg .middle } **Integrar con Python**

    ---

    Consume la fachada pública y controla los resultados del proceso.

    [API Python :material-arrow-right:](advanced/python-api.md)

</div>

## Ruta rápida

<div class="pyjx2-steps" markdown>

1. Instala PYJX2 y selecciona el entorno Jira/Xray correcto.
2. Ejecuta `setup` a partir de un Test Plan.
3. Ejecuta tus pruebas con tu framework habitual y conserva los archivos de evidencia.
4. Usa `sync` sobre la ejecución resultante y comprueba los estados y adjuntos en Xray.

</div>

!!! tip "Antes de utilizar la herramienta con datos reales"
    Consulta las [limitaciones de configuración](getting-started/configuration.md) y las [buenas prácticas de operación](operation/troubleshooting.md). Setup y Sync modifican objetos remotos.

[Arquitectura](panorama/arquitectura.md) · [Resultados y convenciones](reference/results.md) · [Solución de problemas](operation/troubleshooting.md)
