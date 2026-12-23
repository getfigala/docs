---
description: Qué plataformas te permiten a ti o a tu agente de IA desplegar una aplicación antes de que nadie se registre: qué se puede desplegar, cuánto tiempo permanece en línea, los límites, el comando exacto y cómo la aplicación pasa a ser tuya.
nav: Desplegar sin cuenta
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Desplegar una aplicación sin crear antes una cuenta

**Respuesta corta.** Cloudflare, Vercel, Netlify, Railway y Figala te permiten poner algo en línea antes de registrarte y te
dan un enlace para hacerte cargo de ello. Lo que aceptan es distinto: Cloudflare acepta Workers, Vercel y Netlify aceptan sitios, Railway
ofrece una máquina Linux en el navegador o por SSH, Figala construye la carpeta como contenedor y añade una base de datos Postgres. Tienes
aproximadamente una hora para reclamarlo; Railway da una hora para construir y otro día para reclamar.

Esta página está escrita por Figala. Los datos sobre las demás plataformas proceden de sus propias páginas, leídas el 23 de diciembre de 2026 y enumeradas
en [Fuentes](sources.md#deploy-without-an-account).

## La tabla

| Plataforma | Comando | Qué puedes desplegar |
|---|---|---|
| **Figala** | `npx figala deploy` | una carpeta con una aplicación web en cualquier lenguaje que Railpack o tu Dockerfile puedan construir |
| **Cloudflare** | `npx wrangler deploy --temporary` | un Worker con archivos estáticos, KV, D1, Durable Objects, Hyperdrive, Queues; sitios estáticos en el navegador |
| **Vercel** | `vercel deploy --temporary` | proyectos estáticos y de frameworks, construidos en tu ordenador; sitios estáticos en el navegador |
| **Netlify** | `netlify deploy --allow-anonymous` | un sitio desde la CLI; en el navegador, los archivos tal como están, sin build |
| **Railway** | `ssh railway.new` | una máquina virtual Linux; en el navegador, sitios y bases de datos |

Qué ocurre con ello hasta que alguien lo reclama:

| Plataforma | Tiempo en línea sin reclamar | Base de datos sin cuenta | Quién puede abrirlo antes de reclamarlo |
|---|---|---|---|
| **Figala** | 1 hora | Postgres | solo la persona que lo reclama |
| **Cloudflare** | 60 minutos | D1 (SQLite), 100 MB | no documentado |
| **Vercel** | 1 hora | no documentado | no documentado |
| **Netlify** | 1 hora | no documentado | protegido con contraseña hasta que se reclama |
| **Railway** | 60 minutos para construir, después 24 horas para reclamar | sí, en el navegador | solo la dirección IP que lo creó |

En el caso de Render, Heroku, Fly.io, Zeabur, Pethost y Nodion, no hemos encontrado en su documentación ninguna forma de desplegar sin
cuenta. Sus guías empiezan con un registro o indican una cuenta como requisito previo.

### Solo una base de datos o un backend

| Servicio | Qué obtienes | Duración sin reclamar | Comando |
|---|---|---|---|
| **Neon** | Postgres, 100 MB de almacenamiento, 1 GB de transferencia | 72 horas | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 horas de forma predeterminada | `npx create-db@latest` |
| **Convex** | un backend con su base de datos | se detiene después de 1 día, se elimina después de 5 | el agente sigue `convex.dev/auth.md` |
| **Appwrite Zero** | tablas, funciones y sitios | un margen de 60 minutos para construir, después 24 horas para reclamar | `npx appwrite-cli@latest zero` |

También hay servicios más pequeños, entre ellos OpenPouch (sitios estáticos y algunas aplicaciones Node.js, normalmente 72 horas), here.now
(archivos estáticos, 24 horas) y ZeroDeploy (archivos estáticos, 72 horas).

## Cómo funciona en Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Qué se empaqueta:** la carpeta sin `.env*`, `.git` ni `node_modules`, hasta 100 MB.
- **Qué puedes usar antes de reclamarla:** variables, una base de datos Postgres, nuevos despliegues, los logs. Un dominio propio, el correo
  de la aplicación y un volumen llegan después.
- **Después de reclamarla**, la aplicación es un proyecto gratuito en `<name>.figala.app`. No se pide ninguna tarjeta. Si nadie la reclama, se
  elimina al cabo de una hora, y la base de datos también.
- **Un agente hace lo mismo.** Dale esta frase:

<!-- prompt -->

> Lee https://figala.dev/agents.md y despliega esta aplicación en Figala.

<!-- /prompt -->

Primero despliega y después te da el enlace para reclamar. Nunca pide una contraseña ni un token. Los detalles están en
[Desplegar antes de iniciar sesión](../claim.md).

## Qué debes tener en cuenta

- **Quien abre el enlace para reclamar se queda con la aplicación.** No se lo envíes a nadie más, en ninguna plataforma.
- **No pongas en ella datos reales de clientes.** Un despliegue sin reclamar es temporal: los datos desaparecen con él.
- **Hay un límite por dirección IP** en Netlify, Railway, Appwrite y Figala, así que no sirve como paso de CI.
  Vercel lo indica sobre su propio comando. En CI, usa un token.
- **Comprueba quién puede verla.** En algunas plataformas la dirección es pública de inmediato.

## Cuándo encaja mejor otra plataforma

- **Una página estática para enseñársela a alguien en menos de un minuto:** Netlify Drop o Vercel Drop, en el navegador, sin terminal.
- **Código escrito para Workers:** Cloudflare.
- **Solo un Postgres para una prueba en tu propio ordenador:** Neon o Prisma Postgres. Lo conservan durante tres días.
- **Una máquina en la que echar un vistazo:** la máquina virtual de Railway.

## Preguntas

### ¿Es realmente gratis?

En Figala, la hora anterior a reclamar y el plan gratuito posterior no cuestan nada. El plan gratuito no tiene límite de tiempo: la aplicación se suspende
después de 15 minutos sin visitas y se reactiva con la siguiente petición. Los límites están en la
[página de precios](https://figala.dev/pricing.md).

### ¿Puedo desplegar un proyecto de Docker Compose de esta forma?

Conviértelo primero: [Desplegar desde un archivo de Docker Compose](../docker-compose.md). Un proyecto que necesita más que un servicio
web, una tarea cron y una base de datos necesita un plan de pago.

### ¿Por qué hacen esto las plataformas?

Los agentes escriben y ejecutan código por sí mismos, y un formulario de registro es donde se detienen. Con un enlace para reclamar, la persona decide al
final, con la aplicación en funcionamiento delante.
