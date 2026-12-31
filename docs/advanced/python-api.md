# API Python

`PyJX2` es la fachada pública que permite consumir operaciones de negocio y operaciones unitarias sin depender de los adaptadores HTTP directamente.

## Inicialización

~~~python
from pyjx2 import PyJX2

client = PyJX2.from_config()
# O especificar la ruta:
client = PyJX2.from_config("pyjx2.toml")
~~~

`from_credentials(username, password, env="QA")` permite construir el cliente a partir de credenciales obtenidas de un almacén de secretos. Consulta los perfiles de servidor en [Configuración](../getting-started/configuration.md).

## Preparar una ejecución

~~~python
result = client.setup(
    test_plan_key="PROJ-100",
    execution_summary="Regresión semanal",
    application="APP_WEB",
    test_mode="clone",
    progress_callback=print,
)

for execution in result.test_executions:
    print(execution.key)
print(result.metrics.tests_cloned)
print(result.metrics.tests_linked)
~~~

`setup` acepta `clone` y `add`; `link` se procesa como incorporación sin clonar. No asumas que `result.tests` contiene todos los tests vinculados: incluye los objetos clonados.

## Sincronizar

~~~python
result = client.sync(
    execution_key="PROJ-200",
    folder="./evidencias",
    status="PASS",
    status_overrides={"PROJ-101": "FAIL"},
    allowed_extensions=[".pdf", ".png"],
    upload_mode="append",
    recursive=True,
    progress_callback=print,
)
print(result.updated_tests, result.files_uploaded)
print(result.errors)
~~~

Los argumentos `status`, `upload_mode` y `recursive` tienen defaults PASS, append y True. A diferencia de CLI, `allowed_extensions=None` en la API no restringe las extensiones. Recomiendo pasar una lista explícita.

## Referencia de operaciones

| Entidad | Métodos |
| --- | --- |
| Test | `get_test(key)`, `create_test(project_key, summary, test_type, labels)`, `clone_test(source_key, target_project_key)` |
| Test Set | `get_test_set(key)`, `create_test_set(project_key, summary)`, `update_test_set(key, **kwargs)`, `add_tests_to_set(test_set_key, test_keys)` |
| Test Execution | `get_test_execution(key)`, `create_test_execution(project_key, summary, **kwargs)`, `update_test_execution(key, **kwargs)`, `add_test_set_to_execution(execution_key, test_set_key)` |
| Test Plan | `get_test_plan(key)`, `get_tests_from_plan(plan_key)` |
| Resultados | `get_tests_from_execution(execution_key)`, `update_test_status(execution_key, test_key, status)`, `upload_test_evidence(execution_key, test_key, file_path)` |

Los métodos de consulta individual pueden devolver `None`. Las llaves y estados del dominio se representan mediante value objects; usa `str(...)` si necesitas serializarlos.

## Operaciones directas

~~~python
test = client.get_test("PROJ-101")
if test is not None:
    print(test.summary)

client.update_test_status("PROJ-200", "PROJ-101", "FAIL")
client.upload_test_evidence(
    "PROJ-200", "PROJ-101", "./evidencias/Login.pdf"
)
~~~

Estos métodos modifican el Test Run remoto. Para métodos HTTP especializados existen las propiedades `jira` y `xray`, pero su uso acopla el script a detalles de infraestructura.

[Referencia de resultados](../reference/results.md)
