---
description: Cómo informar de una vulnerabilidad de seguridad en Figala, la CLI o el servidor MCP, qué hacemos con el informe, qué versiones de la CLI reciben correcciones y dónde está el SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Seguridad

Si has encontrado una vulnerabilidad en Figala, cuéntanoslo primero a nosotros y danos tiempo para corregirla. Esta página explica cómo hacerlo y qué puedes
esperar de nosotros.

## Informar de una vulnerabilidad

Escribe a **support@figala.dev** con "Security" en el asunto. Incluye:

- qué está afectado (figala.dev, el panel, la API, una dirección bajo `figala.app`, la CLI, el servidor MCP, el plugin
  para agentes) y la versión, si se trata de la CLI;
- los pasos para reproducirla y qué consigue un atacante;
- si se lo has contado a alguien más y cuándo tienes previsto publicarla.

No incluyas los detalles en una issue pública de GitHub, por favor.

| Nosotros | En un plazo de |
|---|---|
| confirmamos que el informe ha llegado | 2 días laborables |
| te decimos si podemos reproducirla y qué gravedad creemos que tiene | 10 días laborables |
| corregimos un problema de gravedad crítica o alta | lo más rápido que podamos, y te comunicamos la fecha |
| publicamos un aviso de seguridad y te mencionamos, si quieres | cuando la corrección esté publicada; por defecto, 90 días después de tu informe como máximo, o antes si se está explotando |

La misma dirección figura en [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Dentro del alcance

- figala.dev, el panel, la API (`/v1`), el servidor MCP remoto (`/mcp`), el inicio de sesión;
- el aislamiento entre clientes: acceder a la aplicación, la base de datos, los archivos, los logs o la caché de build de otro cliente desde tu propio
  proyecto es la clase de fallo más importante para nosotros;
- la CLI `figala` y su servidor MCP, el plugin para agentes y las skills;
- las partes de una aplicación bajo `figala.app` que corresponden a la plataforma: el enrutamiento, TLS, el proxy de activación, las páginas de error.

**Fuera del alcance:** el código de las aplicaciones que nuestros clientes ejecutan en Figala. Si una aplicación bajo `figala.app` o un dominio propio es
vulnerable, avisa a su propietario; si se usa para phishing o malware, utiliza el [formulario de denuncia](https://figala.dev/report).

## Reglas para las pruebas

No emprenderemos acciones legales contra investigaciones realizadas de buena fe que sigan estas reglas:

- usa solo tu propia cuenta y tus propios proyectos; el plan gratuito basta para casi todo;
- detente en cuanto veas datos que no son tuyos, no los conserves y cuéntanos qué has visto;
- nada de denegación de servicio, pruebas de carga, spam, ingeniería social ni ataques físicos;
- nada de escaneos automatizados de direcciones bajo `figala.app` ni de dominios propios: pertenecen a nuestros clientes.

## La CLI: versiones con soporte y actualizaciones

- Las correcciones de seguridad se publican en una nueva versión de la CLI. La última versión es gratuita para todo el mundo y funciona en los mismos sistemas que
  las anteriores, así que corregimos la última versión y no trasladamos las correcciones a versiones anteriores.
- Ofrecemos soporte para la CLI con actualizaciones de seguridad durante al menos cinco años: como mínimo, hasta diciembre de 2031.
- La opción `--version` muestra tu versión. Actualiza con `npm install -g figala@latest`, `brew upgrade figala` o el
  [script de instalación](https://figala.dev/install.sh).
- Los avisos de seguridad se publican en GitHub, en [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista de materiales de software

Cada versión de la CLI tiene un SBOM en formato CycloneDX: `dist/figala.cdx.json` dentro del paquete npm, y
`figala.cdx.json` y `figala-binaries.cdx.json` junto a la versión en GitHub. Sus sumas de verificación están en `SHA256SUMS`, que
incluye una atestación de procedencia del build.

## Cómo protegemos tus datos

Las medidas técnicas y organizativas figuran en el anexo 1 del
[Acuerdo de tratamiento de datos](https://figala.dev/legal/dpa). Lo que separa a unos clientes de otros, y lo que probamos, con la
fecha de la última ejecución, está en [figala.dev/security](https://figala.dev/security). La empresa, cada proveedor que interviene en el tratamiento de tus
datos y lo que todavía falta están en [figala.dev/trust](https://figala.dev/trust). Los secretos tienen su propia página:
[Cómo se gestionan los secretos](secrets.md). El sandbox y los límites de red de tus aplicaciones están en la [página de límites](limits.md).
