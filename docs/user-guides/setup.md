# Setup: preparar una ejecución

Setup recibe un Test Plan existente y crea un Test Execution y un Test Set en el proyecto de destino. Escribe objetos reales en Jira/Xray.

## Entradas y proceso

| Entrada | Ejemplo |
| --- | --- |
| Test Plan fuente | `PROJ-100` |
| Resumen de ejecución | `Regresión Sprint 8` |
| Aplicación | `APP_WEB` |
| Modo | `clone` o `add` |
| Proyecto destino (opcional) | `PROJ` |

1. Valida el Test Plan y consulta sus tests.
2. Crea la ejecución y resuelve su Test Set.
3. Deduplica o valida los casos de origen según las reglas internas.
4. Clona los tests o incorpora sus llaves originales; intenta añadir la etiqueta `CICD-Pipeline`.
5. Asocia los tests al set y el set a la ejecución.

El flujo no actualiza explícitamente el vínculo del Test Plan con la nueva ejecución. Verifica en Xray cualquier vínculo adicional que necesites.

## Elegir modo

<div class="pyjx2-comparison" markdown>
<div class="pyjx2-selected" markdown>

### Clone

Crea nuevos casos con llaves distintas.

**Cuándo usarlo:** cuando quieras separar los casos de esa campaña de los originales.

Puede generar duplicados al reejecutar.

</div>
<div markdown>

### Add

Utiliza las llaves de casos existentes.

**Cuándo usarlo:** regresiones con casos compartidos.

No clona los casos, pero puede actualizar sus etiquetas.

</div>
</div>

## Ejecutar desde CLI

~~~bash
pyjx2 setup --env QA --test-plan PROJ-100 --execution-summary "Regresión Sprint 8" --application APP_WEB --test-mode clone
~~~

Para usar originales, cambia `--test-mode clone` por `--test-mode add`. Con `--project-key DEST` se selecciona un proyecto de destino distinto.

## Entender la salida

El resumen muestra ejecuciones y sets creados, tests clonados y agregados. Conserva la llave del Test Execution para Sync.

!!! warning "Operaciones parciales"
    No hay un rollback global si se produce un error luego de crear objetos. Antes de repetir Setup inspecciona el proyecto y sus llaves.

[Continuar con Sync](sync.md){ .md-button .md-button--primary }
