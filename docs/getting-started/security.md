# Seguridad y cifrado

## Manejo recomendado

- Utiliza credenciales de alcance limitado y almacénalas en el gestor de secretos de CI/CD.
- No publiques archivos `pyjx2.toml` o `pyjx2.json` con datos reales, ni credenciales en logs, capturas o historial de terminal.
- Usa un entorno de pruebas y confirma el destino antes de ejecutar Setup o Sync.
- Rota las credenciales si sospechas que se han expuesto.

## Formato ENC

La herramienta ofrece cifrado simétrico Fernet mediante `cryptography` y espera el prefijo `ENC:` para tokens cifrados.

!!! danger "Límite de seguridad"
    La implementación actual deriva la llave de una semilla y sal fijas incluidas en el código. Por lo tanto, `ENC:` evita mostrar texto plano directamente, pero **no constituye un almacén seguro frente a alguien que tenga acceso al código y al token**. No publiques ni siquiera credenciales cifradas de esta forma.

## Utilidades CLI

Los ejemplos usan valores ficticios:

~~~bash
pyjx2 config encrypt-pass VALOR_DE_EJEMPLO
pyjx2 config decrypt-pass "ENC:TOKEN_DE_EJEMPLO"
~~~

El segundo comando muestra texto descifrado cuando el token es válido. Evita utilizar secretos reales como argumentos de terminal o registrar la salida.

## Desde Python

~~~python
from pyjx2 import PyJX2

token = PyJX2.encrypt_password("valor-de-ejemplo")
assert PyJX2.decrypt_password(token) == "valor-de-ejemplo"
~~~

La API no convierte esta facilidad en una infraestructura de gestión de secretos. Para automatizaciones productivas, inyecta credenciales desde tu almacén de secretos.
