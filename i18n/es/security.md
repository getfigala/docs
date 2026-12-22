---
description: Cómo informar de una vulnerabilidad de seguridad en Figala, la CLI o el servidor MCP, qué hacemos con el informe, qué versiones de la CLI reciben correcciones y dónde está el SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Seguridad

Si has encontrado una vulnerabilidad en Figala, avísanos primero a nosotros y danos tiempo para corregirla. Esta página explica cómo hacerlo
y qué puedes esperar de nosotros.

## Informar de una vulnerabilidad

Escribe a **support@figala.dev** con "Security" en el asunto. Incluye:

- qué está afectado (figala.dev, el panel, la API, una dirección bajo `figala.app`, la CLI, el servidor MCP, el plugin
  para agentes) y la versión, si se trata de la CLI;
- los pasos para reproducirla y qué obtiene un atacante;
- si se lo has contado a alguien más y cuándo piensas publicarla.

Por favor, no pongas los detalles en un issue público de GitHub.

| Qué hacemos | Plazo |
|---|---|
| confirmamos que el informe ha llegado | 2 días hábiles |
| te decimos si podemos reproducirla y qué gravedad le atribuimos | 10 días hábiles |
| corregimos un problema de gravedad crítica o alta | lo antes posible, y te indicamos la fecha |
| publicamos un aviso de seguridad y te damos el crédito, si quieres | cuando la corrección esté disponible; por defecto, como muy tarde 90 días después de tu informe, antes si se está explotando |

La misma dirección figura en [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Dentro del alcance

- figala.dev, el panel, la API (`/v1`), el servidor MCP remoto (`/mcp`), el inicio de sesión;
- el aislamiento entre clientes: acceder a la aplicación, la base de datos, los archivos, los logs o la caché de build de otro cliente desde tu propio
  proyecto es para nosotros la clase de fallo más importante;
- la CLI `figala` y su servidor MCP, el plugin para agentes y las skills;
- las partes de la plataforma de una aplicación bajo `figala.app`: el enrutamiento, TLS, el proxy de reactivación, las páginas de error.

**Fuera del alcance:** el código de las aplicaciones que nuestros clientes ejecutan en Figala. Si una aplicación bajo `figala.app` o un dominio propio
es vulnerable, avisa a su propietario; si se usa para phishing o malware, usa el [formulario de denuncia](https://figala.dev/report).

## Normas para las pruebas

No emprenderemos acciones legales contra investigaciones realizadas de buena fe que sigan estas normas:

- usa solo tu propia cuenta y tus propios proyectos; el plan gratuito basta para casi todo;
- detente en cuanto veas datos que no sean tuyos, no los conserves y cuéntanos qué has visto;
- nada de denegación de servicio, pruebas de carga, spam, ingeniería social ni ataques físicos;
- nada de escaneos automatizados de direcciones bajo `figala.app` ni de dominios propios: pertenecen a nuestros clientes.

## La CLI: versiones con soporte y actualizaciones

- Las correcciones de seguridad se publican en una nueva versión de la CLI. La última versión es gratuita para todos y funciona en los mismos sistemas que
  las anteriores, así que corregimos la última versión y no aplicamos las correcciones a versiones anteriores.
- Damos soporte a la CLI con actualizaciones de seguridad durante al menos cinco años: como mínimo hasta diciembre de 2031.
- La opción `--version` muestra tu versión. Actualiza con `npm install -g figala@latest`, `brew upgrade figala` o el
  [script de instalación](https://figala.dev/install.sh).
- Los avisos de seguridad se publican en GitHub en [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista de materiales de software

Cada versión de la CLI incluye un SBOM en formato CycloneDX: `dist/figala.cdx.json` dentro del paquete de npm, y
`figala.cdx.json` y `figala-binaries.cdx.json` junto a la versión publicada en GitHub. Sus sumas de comprobación están en `SHA256SUMS`, que
lleva una atestación de procedencia del build.

## Cómo protegemos tus datos

Las medidas técnicas y organizativas figuran en el Anexo 1 del
[Acuerdo de tratamiento de datos](https://figala.dev/legal/dpa). El sandbox y los límites de red de tus aplicaciones están en la
[página de límites](limits.md).
