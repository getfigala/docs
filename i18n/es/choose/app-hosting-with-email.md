---
description: Qué plataformas de alojamiento de aplicaciones pueden enviar el correo de tu aplicación (enlaces de inicio de sesión, recibos), cuánto cuesta y cuáles bloquean los puertos SMTP 25, 465 y 587.
nav: Alojamiento que envía correo
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: dd3c73349aa08f5b
translation: machine
---
# Alojamiento de aplicaciones que puede enviar correo

**Respuesta corta.** La mayoría de las plataformas de aplicaciones no envían correo y varias bloquean los puertos SMTP, así que tu aplicación necesita un segundo proveedor con
una API HTTP. En Figala y Upsun, el correo de la aplicación forma parte del plan. Nodion y Scaleway tienen su propio servicio con un precio por
mensaje, Cloudflare incluye 3,000 mensajes en Workers Paid, y Heroku y Clever Cloud lo ofrecen como complemento.

Esta página está escrita por Figala. Los datos sobre los demás proceden de sus propias páginas, consultadas el 23 de diciembre de 2026 y enumeradas
en [Fuentes](sources.md#hosting-that-sends-email). Trata del correo **transaccional**: un enlace de inicio de sesión, un recibo, una notificación. Los boletines necesitan un
servicio de boletines en todas las plataformas.

## ¿Está el correo incluido en el plan?

| Plataforma | Correo desde la aplicación | Precio |
|---|---|---|
| **Figala** | en todos los planes, por SMTP, desde tu dominio propio en los de pago | 200 mensajes al mes en Free, 2,500 en Pro, 5,000 en Business |
| **Upsun** | en el plan, un relay a través de SendGrid; sin garantía de entrega | incluido |
| **Nodion** | su propio relay SMTP | 0.00025 € por mensaje entregado |
| **Scaleway** | su propio servicio, un producto aparte | 300 mensajes gratis, después 0.25 € por cada 1,000 |
| **Cloudflare** | su propio servicio con Workers Paid, mediante una API o SMTP | 3,000 al mes incluidos, después $0.35 por cada 1,000 |
| **Clever Cloud** | un complemento (MailPace) | según el tamaño del complemento |
| **Heroku** | complementos de otras empresas | lo fija cada empresa |
| **Scalingo**, **Hostim.dev** | no, y así lo indican | |
| **Pethost** | no incluido; indica los puertos que funcionan con otro proveedor | |

En el caso de Render, Railway, Vercel, Fly.io, Sliplane, Northflank y Zerops, no encontramos ningún servicio de correo propio en su
documentación.

## Qué plataformas bloquean SMTP

Si tu framework envía por SMTP, comprueba esto primero: la aplicación funciona en tu ordenador y, en el servidor, la conexión agota el tiempo
de espera.

| Plataforma | Puerto 25 | Puerto 465 | Puerto 587 |
|---|---|---|---|
| **Figala** | cerrado | cerrado hacia otros servidores, abierto hacia el suyo propio, `smtp.figala.app` | cerrado |
| **DigitalOcean App Platform** | cerrado | cerrado | cerrado |
| **Pethost** | cerrado | cerrado | cerrado; 2525 y 2587 funcionan |
| **Railway** en Free, Trial y Hobby | cerrado | cerrado | cerrado; abierto a partir de Pro |
| **Render** en servicios web gratuitos | cerrado | cerrado | cerrado; en los de pago solo está cerrado el 25 |
| **Scaleway** Serverless Containers | cerrado | cerrado | no figura en la lista de puertos cerrados |
| **Zerops** | cerrado | cerrado | abierto |
| **Vercel**, **Upsun** | cerrado | abierto | abierto |
| **Scalingo**, **Koyeb** | cerrado | no documentado | el puerto recomendado |
| **Heroku** | cerrado en el Common Runtime | no documentado | no documentado |

En el caso de Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev y Fly.io, no encontramos ninguna lista de puertos cerrados.

Las plataformas cierran estos puertos porque una sola aplicación secuestrada que envía spam arruina la dirección de todos los que están en el mismo servidor.

## Enviar correo desde tu aplicación en Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Después del siguiente despliegue, cada servicio tiene `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` y
`SMTP_FROM`. Cualquier biblioteca que use SMTP funciona con ellas:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Para tu dominio propio, añade tres registros `CNAME`; Figala firma los mensajes con DKIM y gestiona los rebotes. Tu buzón en Google
o Microsoft no cambia. Hasta que el dominio esté activo, la aplicación envía desde una dirección de `apps.figala.app`, hasta 50
mensajes al día y 200 al mes. Todo lo demás está en [Correo de la aplicación](../email.md).

Tu agente también puede hacerlo:

<!-- prompt -->

> Activa el correo para esta aplicación en Figala, envía el restablecimiento de contraseña desde example.com y dime qué registros DNS tengo que añadir.

<!-- /prompt -->

## Cuándo es mejor un proveedor de correo aparte

- **Más de unos 15,000 mensajes al mes,** o una dirección IP dedicada.
- **Boletines y marketing.** Figala rechaza el envío masivo: si un mismo mensaje va a muchas direcciones, el envío se detiene.
- **Recibir correo.** Figala no recibe mensajes para tu aplicación.
- **Tus otras aplicaciones ya envían a través del mismo proveedor.** Usa su API HTTP en Figala; va por el puerto 443, que está
  abierto.

## Preguntas

### ¿Necesito SPF, DKIM y DMARC?

Sí, en todas las plataformas. Sin ellos, el mensaje acaba en la carpeta de spam. En Figala, los tres registros `CNAME` contienen SPF y
DKIM, y mostramos un registro DMARC si tu dominio no tiene ninguno.

### ¿Qué ocurre al superar el límite mensual?

En Figala recibes un aviso al llegar al 80%. Al 100%, el servidor rechaza los mensajes nuevos con un error claro hasta el mes siguiente o hasta que compres un
paquete de 10,000. No hay ningún cargo automático.

### ¿Puedo ver si un mensaje ha llegado?

`figala mail log --recipient anna@example.org` muestra qué ha pasado con cada mensaje. Una dirección que ha rebotado pasa a una
lista de supresión, de modo que tu dominio conserva su reputación.
