---
description: Notificaciones de Figala por correo electrónico, webhook, Slack, Discord y Telegram: los eventos, la solicitud de webhook firmada y cómo verificarla, los reintentos durante 24 horas y cómo conectar cada canal.
nav: Notificaciones y webhooks
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Notificaciones y webhooks

Figala te avisa cuando algo requiere tu atención: un despliegue ha fallado, un dominio está en producción, un límite está cerca, una
copia de seguridad está fallando. Cada evento puede ir al correo electrónico, a tu propio endpoint como webhook firmado y a Slack, Discord o
Telegram. Lo eliges por evento en la página **Notificaciones** de la configuración de tu organización, o con la
[API](/docs/api).

## Canales

| Canal | Cómo conectarlo | Qué llega |
|---|---|---|
| Correo electrónico | siempre activo | un mensaje a cada propietario y administrador con una dirección verificada |
| Webhook | una URL https tuya | un `POST` JSON firmado por cada evento |
| Slack | una URL de webhook entrante (`https://hooks.slack.com/services/…`) | un mensaje breve con un enlace |
| Discord | una URL de webhook del canal (`https://discord.com/api/webhooks/…`) | un mensaje breve con un enlace; las menciones están desactivadas |
| Telegram | un enlace de un solo uso al bot de Figala, en un chat privado o en un grupo | un mensaje breve con un enlace |

Una organización puede tener hasta 10 canales. Un canal nuevo de Slack, Discord o Telegram recibe un mensaje de prueba al momento.
Los destinos se guardan cifrados; el panel y la API muestran solo el host y los cuatro últimos caracteres.

## Eventos

| Evento | Cuándo | Correo por defecto |
|---|---|---|
| `deployment.failed` | ha fallado un build o un arranque, en cualquier entorno | sí |
| `deployment.succeeded` | un nuevo despliegue está en vivo en producción | no |
| `deployment.rolled_back` | una reversión está en vivo en producción | no |
| `deployment.created` | se ha puesto un despliegue en cola | no |
| `preview.approval_required` | una pull request desde un fork espera tu aprobación | sí |
| `job.finished` | una tarea puntual ha terminado o ha fallado | no |
| `service.crashed` | un servicio en vivo en producción se reinicia una y otra vez: 3 reinicios en 10 minutos, o 4 en 30; `data.restarts` contiene el número y la ventana, `data.exit` el último código de salida | sí |
| `service.oom` | un servicio en vivo en producción se ha quedado sin memoria y se ha reiniciado; `data.memory.limit_mb` es su límite, `data.memory.plan_limit_mb` la memoria de aplicación del proyecto según su plan, `data.memory.instances` el número de instancias en las que se ejecuta (comparten esa memoria) | sí |
| `domain.verified` | un dominio propio está verificado y se está emitiendo su certificado | sí |
| `certificate.issued` | un dominio propio está en producción con HTTPS | sí |
| `domain.failed` | la configuración de un dominio propio se ha quedado atascada o sus registros han desaparecido | sí |
| `domain.down` | un dominio propio en producción ha dejado de responder (tres comprobaciones seguidas desde fuera: sin conexión o un 5xx); una vez por caída | sí |
| `domain.recovered` | el dominio vuelve a responder tras una caída; `data.domain.down_minutes` es su duración | sí |
| `certificate.expiring` | el certificado de un dominio propio en producción caduca en los próximos 7 días (la renovación está atascada) | sí |
| `mail.domain_verified` | un dominio de envío para el correo de la aplicación está listo | sí |
| `mail.domain_failed` | un dominio de envío no puede enviar (registros desaparecidos, configuración caducada, en pausa) | sí |
| `mail.suspended` | se ha suspendido el envío del correo de la aplicación (rebotes o quejas por encima del umbral) | sí |
| `quota.warning` | un límite está al 80% | sí |
| `quota.reached` | se ha alcanzado un límite | sí |
| `project.plan_changed` | un proyecto ha pasado a otro plan, por ejemplo de vuelta al plan gratuito cuando ha terminado un contrato de pago | sí |
| `project.paused` | un proyecto gratuito se ha puesto en pausa tras 7 días sin tráfico real | siempre |
| `project.deletion_warning` | un proyecto gratuito en pausa se eliminará dentro de 30 o de 7 días; se está preparando una exportación nueva de sus datos, que se podrá descargar en la página del proyecto durante 7 días una vez terminada | siempre |
| `project.deleted` | un proyecto gratuito en pausa se ha eliminado tras seis meses | siempre |
| `billing.payment_failed` | ha fallado un pago | siempre |
| `database.backup_failed` | la copia de seguridad continua de una base de datos está fallando | sí |
| `database.restore_test_failed` | ha fallado la prueba mensual de restauración de una base de datos | sí |
| `database.restored` | ha terminado una restauración | no |
| `security.scan_findings` | la comprobación previa al despliegue ha encontrado un secreto en el código, una vulnerabilidad crítica o un `.env` incluido en un commit | siempre |
| `maintenance.scheduled` | Figala ha anunciado un mantenimiento de la plataforma: planificado con al menos 5 días de antelación, o con menos antelación si es una corrección de seguridad urgente; `data.maintenance` contiene el título, el tipo, el inicio, el fin y los componentes afectados | siempre |
| `maintenance.reminder` | el mantenimiento anunciado empieza dentro de 24 horas | siempre |
| `maintenance.canceled` | el mantenimiento anunciado no se llevará a cabo; `data.maintenance.cancel_reason` indica el motivo | siempre |

`service.crashed` y `service.oom` llegan como máximo una vez por hora por servicio, y cada uno como máximo una vez al día para el mismo
despliegue; no se envían mientras el servicio se despliega, está en reposo o está detenido. Un fallo durante un despliegue llega como `deployment.failed`.

El correo no se puede desactivar para `billing.payment_failed`, `security.scan_findings`, los eventos de proyectos gratuitos
(`project.paused`, `project.deletion_warning`, `project.deleted`) y el mantenimiento de la plataforma (`maintenance.*`; el estado
en tiempo real y cada incidencia están en https://status.getfigala.com). Un canal nuevo de webhook, Slack, Discord o Telegram recibe
los despliegues fallidos y en producción, los fallos y los reinicios por falta de memoria en producción, las vistas previas pendientes de aprobación,
los dominios, los eventos de proyectos gratuitos, las copias de seguridad y pruebas de restauración que fallan, los hallazgos de seguridad y el mantenimiento de la plataforma; puedes cambiarlo por
evento.

## La solicitud del webhook

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` es el mismo en cada reintento del mismo evento: procesa cada `id` una sola vez.
- `ping` es el evento de prueba (desde **Enviar prueba** en la página, o con `POST /v1/webhooks/{id}/test`).
- Responde con cualquier `2xx` en 10 segundos como máximo. No se siguen las redirecciones.

## Verificar la firma

El secreto de firma (`fgl_whsec_…`) se muestra una sola vez, cuando creas el webhook o rotas su secreto. La firma es
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calcúlala sobre el cuerpo sin procesar, antes de analizar el JSON, y rechaza un
`t` que se aleje más de 5 minutos de tu reloj.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

Tras rotar el secreto, cada solicitud lleva dos valores `v1` durante 24 horas, uno con el secreto nuevo y otro con el
anterior, para que puedas hacer el cambio sin perder ningún evento.

## Reintentos

Una entrega que no recibe un `2xx` se reintenta aproximadamente 1 minuto, 5 minutos, 30 minutos, 2 horas, 6 horas, 12 horas
y 24 horas después del evento (8 intentos). Se respeta un `429` con `Retry-After`. Tras 10 entregas fallidas seguidas,
el canal se desactiva y los propietarios reciben un correo; vuelve a activarlo en la página. Los canales de Slack y Discord se
desactivan de inmediato cuando el destino ya no existe (se ha archivado el canal o se ha eliminado el webhook), y los de Telegram cuando el bot
se ha bloqueado o se ha eliminado del grupo. Las últimas 50 entregas de un canal, con el código de respuesta, están en la página
y en `GET /v1/notification-channels/{id}/deliveries`; una entrega fallida se puede volver a enviar.

## Direcciones de webhook

La URL debe empezar por `https://`, no contener nombre de usuario ni contraseña, usar el puerto 443 o 1024-65535 y resolverse solo a
direcciones públicas. Esto se comprueba cuando añades el webhook y de nuevo antes de cada solicitud, y la solicitud va a la
dirección que se ha comprobado.

## Conectar Slack, Discord o Telegram

- **Slack:** en Slack, crea un webhook entrante para el canal (una aplicación con Incoming Webhooks activado), copia su
  URL y pégala en la página, en el apartado **Slack**.
- **Discord:** en la configuración del canal, **Integraciones**, **Webhooks**, crea un webhook, copia su URL y pégala en el apartado
  **Discord**.
- **Telegram:** elige **Conectar** en el apartado **Telegram**. El enlace abre el bot de Figala; pulsa **Iniciar** (o elige un grupo al que
  añadir el bot). El enlace es válido durante 30 minutos y funciona una sola vez.
