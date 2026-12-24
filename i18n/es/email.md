---
description: Correo transaccional desde tu aplicación en Figala: cómo activarlo, las variables SMTP, tu dominio de envío con tres CNAME y DMARC, los límites mensuales, los rebotes y el registro.
nav: Correo de la aplicación
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# Correo de la aplicación

Tu aplicación puede enviar correo transaccional (confirmaciones de registro, restablecimientos de contraseña, recibos, notificaciones) desde tu propio
dominio por SMTP. Figala recibe el mensaje, lo conserva hasta que se entrega y registra los rebotes y las quejas. No
hay buzones, ni reenvío, ni boletines: el correo de la aplicación es para mensajes que una persona recibe porque ha hecho
algo en tu aplicación.

## Actívalo

```toml
[mail]
smtp = true
domains = ["example.com"]
```

O bien `figala mail enable` y `figala mail domains add example.com`; con MCP: `mail_setup`. Cada servicio del proyecto
obtiene entonces su propia credencial SMTP a través de estas variables:

| Variable | Valor |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS desde el primer byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | la credencial del servicio |
| `SMTP_FROM` | `noreply@<your domain>` cuando hay un dominio de envío activo; antes de eso, la dirección compartida, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Haz referencia a ellas en `figala.toml` como `${{mail.SMTP_URL}}`. La credencial solo funciona desde el entorno de ese
mismo servicio; una aplicación que esté en otro lugar no puede usarla.

## Tu dominio de envío

El remitente (`From`, y también el del sobre) debe estar en un dominio de envío del proyecto o en un subdominio de este. Añade la raíz
(`example.com`); Figala te da tres registros `CNAME`, y un registro `DMARC` si el dominio no tiene ninguno:

| Tipo | Nombre | Apunta a |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nombre bajo `dk.figala.app` (de la salida) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nombre bajo `dk.figala.app` (de la salida) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (los rebotes vuelven aquí) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, solo si aún no tienes DMARC (hacerlo más estricto es decisión tuya) |

La salida indica cuál es tu proveedor de DNS, enlaza a su página de DNS y da los nombres de los registros tal como los pide esa página
([Dominios propios](domains.md) da más detalles). En Cloudflare, deja estos registros `CNAME` en solo DNS (nube gris).

Tu correo actual (MX, SPF de tu proveedor de buzones) no cambia. `figala mail domains status example.com` (o
`mail_dns_status`) muestra cada registro con lo que responde el DNS en este momento.

## Antes de que tu dominio esté activo

La aplicación envía desde la dirección compartida `<name>@apps.figala.app`, donde `<name>` es la dirección figala.app del proyecto, a cualquier
destinatario. Las respuestas llegan al propietario del proyecto, salvo que la aplicación defina su propio `Reply-To`. Las reglas de esta dirección son las mismas
en todos los planes:

- como máximo **50 mensajes al día y 200 al mes** por proyecto;
- una queja de spam o tres rebotes en 30 días la cierran para el proyecto, porque todas las aplicaciones que usan la dirección comparten su
  reputación. En un plan de pago, tu propio dominio sigue enviando; en el plan gratuito, el envío se detiene hasta que lo hayamos revisado.

En el plan gratuito este es el único remitente: un dominio de envío propio requiere un plan de pago. En un plan de pago, cuando tu dominio esté
activo, **vuelve a desplegar**: el despliegue pone la nueva dirección en `SMTP_FROM`. Hasta entonces, la aplicación en ejecución puede seguir enviando
desde la dirección compartida.

## Límites

- **Al mes**, con el plan: gratuito 200 (como máximo 50 al día), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  mensajes; más en paquetes de 10,000 (no en el plan gratuito). Al 80% recibes un aviso; al 100% el servidor rechaza los mensajes nuevos (`550 [mail.quota]`) hasta el mes
  siguiente o hasta que añadas un paquete. Desde la dirección compartida, como máximo 200 de estos.
- **En los primeros 14 días de un proyecto nuevo**: como máximo 100 mensajes al día en un plan de pago (el plan gratuito se mantiene en 50 al día). Después
  no hay límite diario: cuenta el mensual, y como máximo una cuarta parte de este sale en una hora (`451` por encima de eso).
- **Un destinatario por mensaje**, como máximo 10 MB.
- **El envío masivo se rechaza.** Si el mismo mensaje va a muchas direcciones distintas en el plazo de una hora (20 para un proyecto
  nuevo), el envío se detiene para el proyecto: este es el aspecto que tiene un formulario de contacto secuestrado.
- Un rechazo temporal es `451`: reinténtalo más tarde, como hacen por sí solos los clientes SMTP.

## Rebotes, quejas y el registro

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un rebote permanente o una queja de spam ponen la dirección en la lista de supresión del proyecto: los mensajes dirigidos a ella se rechazan con
`550`, de modo que tu reputación como remitente se mantiene limpia. Si la dirección vuelve a funcionar, quítala con
`figala mail suppressions remove <address>`. Con MCP: `mail_log`, `mail_suppressions`.

## SMTP saliente hacia otros proveedores

Los servidores no permiten conexiones salientes a internet en los puertos 25, 465 y 587. Para enviar a través de otro
proveedor (un servicio de boletines, por ejemplo), usa su API HTTP.
