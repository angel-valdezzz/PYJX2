# Integración con CI/CD

La herramienta no ejecuta los tests ni infiere su estado desde un reporte de automatización. La suite de pruebas debe generar sus evidencias y determinar los resultados; PYJX2 recibe esos datos explícitamente.

## Flujo recomendado

<div class="pyjx2-steps" markdown>

1. Prepara o elige una ejecución destino.
2. Ejecuta la suite de Robot Framework, pytest u otro framework.
3. Organiza los archivos para que sus nombres comiencen con el summary del test en Xray.
4. Convierte el resultado de cada test a un estado válido de PYJX2.
5. Publica evidencias con Sync y verifica errores y conteos.

</div>

## Ejemplo de etapa de publicación

Este fragmento es ilustrativo; `JIRA_EXEC_KEY` debe venir del paso que crea o selecciona la ejecución, y `QA_STATUS` de tu lógica de resultados. No asignes PASS indiscriminadamente.

~~~bash
pyjx2 sync --env QA --execution "$JIRA_EXEC_KEY" --folder ./evidencias --status "$QA_STATUS" --extensions .pdf,.png
~~~

Inyecta `PYJX2_AUTH_USERNAME` y `PYJX2_AUTH_PASSWORD` desde los secretos del pipeline, sin registrar sus valores. Para lotes con estados distintos, utiliza un mapa por test.

## Control de errores con Python

~~~python
from pyjx2 import PyJX2

client = PyJX2.from_config()
result = client.sync(
    execution_key="PROJ-200",
    folder="./evidencias",
    status="FAIL",
    status_overrides={"PROJ-101": "PASS"},
    allowed_extensions=[".pdf", ".png"],
    upload_mode="append",
)

if result.errors or result.tests_without_evidence or result.files_unused:
    raise SystemExit("Sincronización incompleta; revisar resultado")
~~~

El comando CLI puede imprimir errores parciales sin salir con código distinto de cero. La API permite aplicar una política explícita de fallos y validar los conteos. Comprueba además que los estados se actualizaron y que los adjuntos esperados están en Xray.

## Relación con EviDoc

EviDoc puede generar evidencias a partir de tests automatizados; PYJX2 puede publicar los archivos resultantes siempre que sus nombres comiencen por el summary de los tests destino. La integración es por archivos, no mediante un conector nativo entre los proyectos.
