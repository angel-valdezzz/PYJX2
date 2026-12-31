# Modelo operativo

## Entidades de Xray

| Entidad | Responsabilidad |
| --- | --- |
| Test Plan | Define el alcance fuente que consulta Setup. |
| Test | Caso de prueba individual con llave y resumen. |
| Test Set | Agrupa los tests originales o sus clones. |
| Test Execution | Ejecución destinataria de los resultados de Sync. |
| Test Run | Resultado de un test dentro de una ejecución; recibe estado y evidencia. |

## Fase 1: Setup

<div class="pyjx2-diagram" markdown>
<div class="layer" markdown>

**Test Plan existente** — consulta de pruebas fuente

</div>
<p class="connector">↓</p>
<div class="layer" markdown>

**Test Set** — clonar o agregar casos

</div>
<p class="connector">↓</p>
<div class="layer" markdown>

**Test Execution** — asociar el conjunto creado

</div>
</div>

La ejecución se resuelve antes del Test Set en código. El diagrama representa la relación lógica de las entidades, no la secuencia de llamadas HTTP. El flujo valida el plan fuente pero no garantiza un vínculo de retorno del Test Execution al Test Plan.

## Fase 2: Sync

<div class="pyjx2-diagram" markdown>
<div class="layer" markdown>

**Test Execution + carpeta local** — obtener casos y escanear archivos

</div>
<p class="connector">↓</p>
<div class="layer" markdown>

**Matching por prefijo del summary** — identificar archivos por test

</div>
<p class="connector">↓</p>
<div class="layer" markdown>

**Test Run** — cambiar estado y subir evidencias

</div>
</div>

Los archivos que no coinciden quedan sin utilizar. Los tests sin evidencias coincidentes no se actualizan.

## Perfiles de uso

| Perfil | Interfaz | Tarea |
| --- | --- | --- |
| QA funcional | TUI | Preparar campañas o sincronizar archivos de pruebas manuales. |
| QA Automation / SDET | CLI y API Python | Orquestar la preparación y publicar resultados de una suite. |
| Mantenedor | API y pruebas | Extender adaptadores, validar contratos y mejorar los flujos. |

[Empezar con una campaña](../getting-started/quickstart.md){ .md-button .md-button--primary }
