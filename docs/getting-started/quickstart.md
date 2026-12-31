# Recorrido guiado

Este ejemplo usa llaves ficticias. Duplica el flujo en un entorno de pruebas autorizado; no ejecuta Jira por sí solo.

## 1. Configura la conexión

Completa el entorno según la [guía de configuración](configuration.md). Confirma los permisos y el Test Plan de origen antes de hacer cambios.

## 2. Prepara la ejecución

~~~bash
pyjx2 setup --env QA --test-plan PROJ-100 --execution-summary "Regresión login" --application APP_WEB --test-mode clone
~~~

La consola informa de las llaves creadas. Conserva el Test Execution devuelto, por ejemplo `PROJ-200`. No reutilices esta llave de ejemplo literalmente.

## 3. Ejecuta las pruebas y prepara los archivos

Consulta el summary de los tests en la ejecución destino. Si estos se llaman `Login válido` y `Login inválido`, una carpeta de evidencias compatible podría ser:

~~~text
evidencias/
├── Login válido - captura.png
├── Login válido - reporte.pdf
└── Login inválido - reporte.pdf
~~~

## 4. Sincroniza

~~~bash
pyjx2 sync --env QA --execution PROJ-200 --folder ./evidencias --status PASS --extensions .pdf,.png --mode append
~~~

El estado global se aplica a todo test que tenga evidencia coincidente. Si hay tests fallidos, utiliza [sobrescrituras por llave](../user-guides/sync.md#estados-por-test) para no reportar resultados incorrectos.

## 5. Comprueba los resultados

- Revisa los tests actualizados y sin evidencia.
- Comprueba los archivos subidos y no utilizados.
- Verifica errores y coteja los estados y adjuntos en Xray.

!!! warning "No repetir a ciegas"
    Setup puede crear nuevos objetos cada vez. Sync en modo append puede duplicar evidencias; replace puede eliminar archivos previos. Revisa primero el estado real de la ejecución.
