# Resultados y convenciones

## SetupResult

| Campo | Significado |
| --- | --- |
| `test_executions` | Ejecuciones resueltas para el flujo. |
| `test_sets` | Sets resueltos. |
| `tests` | Objetos de tests clonados durante la operación. |
| `metrics` | Métricas de creación/reutilización, clones, vínculos, errores y advertencias. |

Métricas: `executions_created`, `executions_reused`, `sets_created`, `sets_reused`, `tests_cloned`, `tests_linked`, `errors` y `warnings`. `tests_added` es un alias de `tests_linked`.

## SyncResult

| Campo | Significado |
| --- | --- |
| `test_execution` | Llave de la ejecución destino. |
| `processed_tests` | Tests consultados de esa ejecución. |
| `updated_tests` | Tests cuyo cambio de estado devolvió éxito. |
| `files_uploaded` | Cargas individuales devueltas como exitosas. |
| `tests_without_evidence` | Llaves de tests sin coincidencias. |
| `files_unused` | Nombres de archivos que no coincidieron con ningún test. |
| `errors` | Errores registrados durante el flujo. |

!!! important
    `updated_tests` no implica que todos sus archivos se subieran correctamente. Además, un fallo de carga no convierte un archivo asociado en un archivo sin coincidencia. Verifica las métricas, errores y el estado de Xray conjuntamente.

## Convenciones

| Concepto | Valores |
| --- | --- |
| Llaves | `PROJ-123`; los value objects normalizan y validan llaves. |
| Estado | PASS, FAIL, TODO, EXECUTING, ABORTED |
| Modo Setup | clone, add (link en la API) |
| Modo Sync | append, replace |
| Entorno | QA, DEV |

El estado de un test debe provenir de su resultado real. PYJX2 no interpreta el contenido de PDFs ni de capturas ni decide si un test pasó.
