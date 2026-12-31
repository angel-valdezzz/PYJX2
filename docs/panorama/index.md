# Panorama

PYJX2 es una herramienta Python para gestionar dos fases de una campaña de pruebas en Jira/Xray: la preparación de la estructura de ejecución y la publicación de estados y evidencias.

- [Modelo operativo](modelo-operativo.md): entidades, fases y responsabilidades.
- [Arquitectura técnica](arquitectura.md): interfaces, casos de uso, dominio y adaptadores.

No sustituye al framework que ejecuta las pruebas: Robot Framework, Selenium, Playwright, pytest u otra herramienta generan los resultados originales; PYJX2 se ocupa de sincronizar los archivos y estados proporcionados.
