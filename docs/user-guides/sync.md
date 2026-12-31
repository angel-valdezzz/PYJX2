# Sync: estados y evidencias

Sync trabaja sobre un Test Execution existente. Consulta sus tests, escanea una carpeta, encuentra archivos coincidentes y actualiza estados y evidencias.

## Regla de matching

La versión actual compara el nombre del archivo sin extensión (stem) con el **inicio exacto del summary del test**, ignorando mayúsculas/minúsculas. No convierte espacios ni guiones y no busca automáticamente por llave de Jira.

Supongamos que el summary de `PROJ-101` es `Login válido`:

| Archivo | Resultado | Motivo |
| --- | --- | --- |
| `Login válido.pdf` | :material-check-circle: Coincide | Mismo summary |
| `login válido - captura.png` | :material-check-circle: Coincide | Comienza con el summary |
| `PROJ-101.pdf` | :material-close-circle: No | La llave sola no es el summary |
| `Login_valido.pdf` | :material-close-circle: No | No hay normalización de espacios ni acentos |
| `resultado Login válido.pdf` | :material-close-circle: No | El summary no está al inicio |

!!! warning "Resúmenes ambiguos"
    Dos casos con el mismo summary o prefijos superpuestos pueden recibir el mismo archivo. Utiliza resúmenes distinguibles y comprueba la correspondencia antes de subir.

## Modos de subida

| Modo | Efecto |
| --- | --- |
| `append` (predeterminado) | Añade archivos conservando los previos; puede duplicar evidencias. |
| `replace` | Solicita borrar las evidencias existentes del test coincidente y luego sube las nuevas. |

!!! danger "Replace es destructivo"
    Utilízalo únicamente cuando tengas archivos correctos y puedas reemplazar evidencias anteriores. No hay rollback automático si alguna carga falla.

## Extensiones y carpetas

La CLI filtra a `.pdf` por defecto. Usa `--extensions .pdf,.png,.jpg` para incluir otros tipos. El escaneo recursivo está habilitado por defecto en CLI y puede desactivarse con `--no-recursive`.

~~~bash
pyjx2 sync --env QA --execution PROJ-200 --folder ./evidencias --status PASS --mode append --extensions .pdf,.png --recursive
~~~

## Estados por test

Los estados admitidos son `PASS`, `FAIL`, `TODO`, `EXECUTING` y `ABORTED`. El mapa usa llaves de los tests en el Test Execution **destino**, que pueden diferir del plan cuando se clonaron.

=== "Bash"

    ~~~bash
    pyjx2 sync --env QA --execution PROJ-200 --folder ./evidencias --status PASS --status-map '{"PROJ-101":"FAIL","PROJ-102":"ABORTED"}'
    ~~~

=== "PowerShell"

    ~~~powershell
    $mapa = '{"PROJ-101":"FAIL","PROJ-102":"ABORTED"}'
    pyjx2 sync --env QA --execution PROJ-200 --folder ./evidencias --status PASS --status-map $mapa
    ~~~

    Si tu versión de PowerShell altera comillas JSON al llamar programas nativos, utiliza la [API Python](../advanced/python-api.md) con un diccionario.

El estado se actualiza antes de la carga de archivos. Un test que no tenga coincidencias no cambia de estado mediante este flujo.

## Resultados

Consulta [Resultados y convenciones](../reference/results.md) para interpretar `updated_tests`, `files_uploaded`, tests sin evidencia y fallos parciales.
