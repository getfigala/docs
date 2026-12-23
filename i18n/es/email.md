---
description: Correo transaccional desde tu aplicación en Figala: cómo activarlo, las variables SMTP, tu dominio de envío con tres CNAME y DMARC, los límites mensuales, los rebotes y el registro.
nav: Correo de la aplicación
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# Correo de la aplicación

Tu aplicación puede enviar correo transaccional (confirmaciones de registro, restablecimientos de contraseña, recibos, notificaciones) desde tu propio
dominio por SMTP. Figala recibe el mensaje, lo conserva hasta que se entrega y registra los rebotes y las quejas. No
hay buzones, ni reenvío, ni boletines: el correo de la aplicación es para mensajes que recibe una persona porque ha hecho
algo en tu aplicación.

## Actívalo

```toml
[mail]
smtp = true
domains = ["example.com"]
```

O bien `figala mail enable` y `figala mail domains add example.com`; con MCP: `mail_setup`. Cada servicio del proyecto
obtiene entonces su propia credencial SMTP mediante estas variables:

| Variable | Valor |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS desde el primer byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | la credencial del servicio |
| `SMTP_FROM` | `noreply@<your domain>` cuando hay un dominio de envío activo; antes de eso, en el plan gratuito `<name>@apps.figala.app`, en un plan de pago el remitente de prueba |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Haz referencia a ellas en `figala.toml` como `${{mail.SMTP_URL}}`. La credencial solo funciona desde el entorno de ese
mismo servicio; una aplicación alojada en otro lugar no puede usarla.

## Tu dominio de envío

El remitente (`From`, y el sobre) debe estar en un dominio de envío del proyecto o en un subdominio de este. Añade el dominio raíz
(`example.com`); Figala te da tres registros `CNAME`, y un registro `DMARC` si el dominio no tiene ninguno:

| Tipo | Nombre | Apunta a |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nombre bajo `dk.figala.app` (de la salida) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nombre bajo `dk.figala.app` (de la salida) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (los rebotes vuelven aquí) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, solo si aún no tienes DMARC (endurecerlo depende de ti) |

Tu correo actual (MX, SPF de tu proveedor de buzones) no cambia. `figala mail domains status example.com` (o
`mail_dns_status`) muestra cada registro con lo que responde el DNS en ese momento.

Hasta que un dominio esté activo:

- **En el plan gratuito** no hay dominio de envío propio (un dominio propio requiere un plan de pago). La aplicación envía desde
  `<name>@apps.figala.app`, donde `<name>` es la dirección figala.app del proyecto, a cualquier destinatario. Las respuestas llegan al
  propietario del proyecto, salvo que la aplicación defina su propio `Reply-To`.
- **En un plan de pago** la aplicación puede enviar mensajes de prueba desde `<project>@sandbox.figala.dev`, solo a las direcciones verificadas
  del equipo del proyecto (50 al día por proyecto).

## Límites

- **Al mes**, según el plan: gratuito 200 (como máximo 50 al día), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  mensajes; más en paquetes de 10,000 (no en el plan gratuito). Al 80% recibes un aviso; al 100% el servidor rechaza los mensajes nuevos (`550 [mail.quota]`) hasta el mes
  siguiente o hasta que haya un paquete.
- **En los primeros 14 días de un proyecto nuevo**: como máximo 100 mensajes al día en un plan de pago (el plan gratuito se mantiene en 50 al día).
- **Un destinatario por mensaje**, como máximo 10 MB.
- **El envío masivo se rechaza.** Si el mismo mensaje va a muchas direcciones distintas en el plazo de una hora (20 en un proyecto
  nuevo), el envío se detiene para el proyecto: este es el aspecto que tiene un formulario de contacto secuestrado.
- Un rechazo temporal es `451`: vuelve a intentarlo más tarde, como hacen los clientes SMTP por sí solos.

## Rebotes, quejas y el registro

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un rebote permanente o una queja por spam incluye la dirección en la lista de supresión del proyecto: los mensajes a esa dirección se rechazan con
`550`, para que tu reputación como remitente se mantenga limpia. Si la dirección vuelve a funcionar, quítala con
`figala mail suppressions remove <address>`. Con MCP: `mail_log`, `mail_suppressions`.

## SMTP saliente a otros proveedores

Los servidores no permiten conexiones salientes a internet en los puertos 25, 465 y 587. Para enviar a través de otro
proveedor (un servicio de boletines, por ejemplo), usa su API HTTP.
