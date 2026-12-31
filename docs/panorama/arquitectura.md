# Arquitectura técnica

PYJX2 separa las interfaces de los casos de uso, y las reglas de negocio de los detalles HTTP. Los repositorios del dominio actúan como contratos; la infraestructura implementa esos contratos.

## Componentes

<div class="pyjx2-diagram" markdown>
<div class="layer" markdown>

**Interfaces**  
`cli/app.py` · `tui/app.py` · scripts Python

</div>
<p class="connector">↓ fachada / composición de dependencias</p>
<div class="layer" markdown>

**API pública y bootstrap**  
`api/client.py` · `bootstrap.py`

</div>
<p class="connector">↓ llamadas a casos de uso</p>
<div class="layer" markdown>

**Aplicación**  
`SetupInteractor` · `SyncService`

</div>
<p class="connector">↓ depende de contratos</p>
<div class="layer" markdown>

**Dominio**  
Entidades · value objects · interfaces de repositorios

</div>
<p class="connector">↑ implementa contratos</p>
<div class="layer" markdown>

**Infraestructura**  
Adaptadores Jira y Xray · configuración · cifrado

</div>
<p class="connector">↕ HTTP / filesystem</p>
<div class="layer" markdown>

**Sistemas externos**  
Jira · Xray · archivos locales

</div>
</div>

| Componente | Responsabilidad |
| --- | --- |
| `PyJX2` | Fachada: operaciones unitarias, Setup y Sync. |
| `bootstrap.py` | Construir settings, clientes, repositorios y servicios. |
| `SetupInteractor` | Validar plan, resolver ejecución y set, materializar casos y devolver métricas. |
| `SyncService` | Escanear, asociar archivos, actualizar estados y acumular resultados. |
| `domain/repositories/` | Contratos de acceso a tests, planes, sets y ejecuciones. |
| `infrastructure/xray/repositories.py` | Adaptadores concretos de los contratos. |

## Beneficios

Los casos de uso pueden validarse con repositorios sustitutos sin llamar a Jira. El dominio encapsula estados, llaves y modos; el bootstrap mantiene la composición fuera de los flujos.

Consulta [Calidad de código](../advanced/code-quality.md) para ejecutar pruebas unitarias, BDD y verificaciones de dependencias.
