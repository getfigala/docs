---
description: Todos los límites de Figala en un solo lugar, con franqueza: el edge, el sandbox, los builds, la memoria, las bases de datos, los logs, el correo, los nombres y lo que Figala no hace.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Límites

Lo que Figala no puede hacer y las cifras a las que tiene que ajustarse tu aplicación. Los límites que crecen con el plan están en la
[página de precios](https://figala.dev/pricing.md). Esta página recoge los que se aplican en todas partes y qué hacer con cada uno.

## Peticiones (el edge)

Cada petición pasa por el edge de Cloudflare y por un Cloudflare Tunnel hasta los servidores de Núremberg.

| Qué | Límite | Qué hacer |
|---|---|---|
| Cuerpo de la petición | 100 MB | Sube los archivos grandes directamente al [almacenamiento de archivos](storage.md#large-uploads) con una URL prefirmada. |
| Tiempo hasta el primer byte de la respuesta | 125 segundos | Envía la respuesta en streaming, o pasa el trabajo a una [tarea puntual](cli.md#figala-job) o a un worker y consulta su estado periódicamente. |
| SSE y WebSocket | permanecen abiertos, pero envía un heartbeat al menos cada 30 segundos | El edge cierra las conexiones inactivas. |
| Cookies bajo `figala.app` | no están aisladas entre aplicaciones | `figala.app` todavía no está en la Public Suffix List: nunca establezcas una cookie en el propio `figala.app` y usa un dominio propio para una aplicación con inicio de sesión o pagos. |
| La dirección del visitante | `CF-Connecting-IP` | La primera entrada de `X-Forwarded-For` la escribe el visitante y se puede falsificar. |

## El sandbox

Las aplicaciones y los builds se ejecutan bajo gVisor, un sandbox entre tu código y el kernel del servidor.

- **Sin ICMP en bruto**: `ping` no funciona desde una aplicación (una comprobación de disponibilidad por HTTP sí funciona).
- **Sin Docker dentro de la aplicación**, sin contenedores privilegiados y sin módulos del kernel.
- **Las conexiones salientes son solo IPv4**, y los puertos 25, 465 y 587 están cerrados hacia internet: envía el correo a través del
  [correo de la aplicación](email.md) o de la API HTTP de un proveedor.
- **La memoria es un límite estricto.** Si la aplicación lo supera, se reinicia (`deploy.oom`); la factura nunca aumenta.
- **Las imágenes compiladas para musl (Alpine) son más lentas** bajo gVisor que las de glibc (Debian, Ubuntu): elige preferentemente una imagen base con glibc.

## Builds

| Qué | Límite |
|---|---|
| Máquina | 2 vCPU y 2 GiB de memoria por build; un build que necesite más falla con `build.oom` |
| Tiempo | 15 minutos (`build.timeout`) |
| Subida (`figala deploy`) | 100 MB empaquetado, 1 GB desempaquetado, 100,000 archivos |
| Una subida espera su build | 24 horas |
| Minutos de build y builds simultáneos | según el plan |

La caché de dependencias acelera el siguiente build; el primer build de un proyecto es un build en frío.

## Servicios

- **La memoria** la comparten los servicios de un proyecto, contada como tamaño × instancias, dentro del plan (gratuito 512 MB, Pro
  1 GB, Business 4 GB, por ejemplo dos instancias de 2 GB). Un servicio admite `256mb`, `512mb`, `1gb`, `2gb` o `4gb` (`size` en `figala.toml`).
- **0-10 instancias** por servicio (`replicas`). Si no lo indicas, decide el plan: en Business, en el entorno de producción,
  un servicio web, estático o de imagen sin volumen ejecuta **2 instancias en máquinas distintas**; todo lo demás ejecuta 1
  (vistas previas, workers, tareas cron, servicios con volumen, todos los demás planes). `replicas = 1` ejecuta una. Un servicio con volumen
  tiene una sola instancia, y una versión nueva la sustituye con una breve parada.
- **Las programaciones cron** tienen cinco campos, en UTC.
- **Tareas puntuales**: como máximo tres a la vez por proyecto, cada una de una hora como máximo.
- **Una sola región**: Núremberg, Alemania. No hay segunda región ni funciones en el edge.

## Datos

- **Una base de datos por entorno** (Postgres; MariaDB y Valkey a partir del plan Pro). La restauración a un momento concreto es
  solo para Postgres; MariaDB restaura el último volcado diario y Valkey, la última instantánea horaria.
- **Las bases de datos de las vistas previas** empiezan vacías y no tienen copia de seguridad.
- **Cinco buckets** por proyecto.
- **Los logs** se conservan 30 días; el plan gratuito puede buscar en el último día. Por encima del volumen mensual de logs del plan, se conserva una de cada diez líneas
  hasta final de mes; la aplicación sigue funcionando.

## Correo

Solo transaccional: sin buzones, sin reenvío, sin newsletters ni envíos masivos. Un destinatario por mensaje, 10 MB como
máximo y una cantidad mensual según el plan. [Correo de la aplicación](email.md#limits).

## Nombres

- El nombre de un proyecto tiene 3-24 caracteres; el de un servicio y el de una base de datos, 1-20: `[a-z0-9-]`, empieza por una letra, sin
  `--`. Un nombre en uso queda ocupado en todo Figala, ya que forma parte de la dirección.
- Nombres como `www`, `api`, `app`, `admin`, `status`, `mail` o `docs` están reservados; también lo está todo nombre de servicio que empiece
  por `pg-`.

## Soporte

El soporte por correo electrónico se atiende en `support@figala.dev`; escribe desde la dirección de tu cuenta de Figala (así se reconoce el
plan). Pro, Studio y Agency reciben respuesta en 1 día laborable; Business, en 4 horas laborables y en primer lugar de la
cola. El horario laboral es de lunes a viernes, de 9:00 a 17:00, hora de Hungría (Europe/Budapest), excepto los festivos de Hungría;
un día laborable equivale a 8 horas laborables. El plan gratuito no tiene soporte por correo electrónico: te ayudan la documentación y la explicación del fallo
(`figala deploy` la muestra cuando un despliegue falla; con MCP, `explain_failure`). La ayuda experta de pago está en el panel, junto a un despliegue fallido.

En la página de un despliegue fallido, el panel también puede preguntar a un sistema de IA por qué falló. Está marcado como IA, y el
modelo de lenguaje (Anthropic, en Estados Unidos) recibe el final de los logs del despliegue, las últimas 100 líneas sin los secretos de tu
proyecto, y el diagnóstico basado en reglas. Responde en tu idioma y puede equivocarse. Una respuesta por
despliegue, como máximo 10 al mes por organización sin suscripción y 50 con suscripción; el contador se reinicia el día 1 de
cada mes (UTC). Los agentes usan `explain_failure`, basado en reglas, porque ellos mismos son modelos de lenguaje.

## Lo que Figala no hace

GPU y ejecución de modelos de IA, funciones en el edge, contenedores Windows, buzones y reenvío de correo, gestión de tu zona DNS
y soporte telefónico 24/7. Figala todavía no compra dominios por ti.
