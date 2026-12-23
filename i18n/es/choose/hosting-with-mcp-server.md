---
description: Diecisiete plataformas de alojamiento con un servidor MCP oficial, comparadas por lo que un agente puede hacer con él: desplegar una carpeta local, leer logs, revertir, crear Postgres y restaurarlo a un momento concreto.
nav: Alojamiento con un servidor MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Alojamiento de aplicaciones con un servidor MCP que despliega, lee logs y revierte

**Respuesta corta.** Casi todas las plataformas de aplicaciones tienen ya un servidor MCP oficial, así que un agente como Claude Code, Cursor o
Codex puede desplegar en la mayoría de ellas. Se diferencian en lo que ocurre cuando algo sale mal. Para volver a una versión
anterior encontramos una herramienta documentada en Vercel, Pethost y Figala. Para restaurar una base de datos Postgres a un momento concreto
encontramos una en Railway, Fly.io, Sliplane y Figala. Si tu proyecto es una carpeta sin repositorio Git, mira Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev o Figala.

Esta página la escribe Figala. Los datos sobre las demás plataformas proceden de su propia documentación, sus repositorios y sus paquetes
publicados, consultados el 23 de diciembre de 2026 y enumerados en [Fuentes](sources.md#hosting-with-an-mcp-server).

## La comparación

**Sí** significa que existe una herramienta o una declaración del proveedor al respecto. **En parte** significa que funciona con una restricción, explicada
debajo de las tablas. **No documentado** significa que no encontramos ninguna declaración en un sentido ni en otro: puede que funcione igualmente.

### Despliegue, logs y vuelta atrás

| Plataforma | Despliega una carpeta local | Logs de ejecución y de build | Vuelve a una versión anterior |
|---|---|---|---|
| **Figala** | sí, el servidor local | ambos | sí, `rollback` |
| **Vercel** | en parte: contenido de archivos, hasta 300 archivos y 4 MiB | ambos | sí, `request_rollback` |
| **Netlify** | sí | logs de peticiones | no documentado |
| **Render** | no documentado | ambos | no documentado |
| **Railway** | sí, el servidor local | ambos | no documentado |
| **Fly.io** | no documentado | ambos | en parte: desplegar un commit o una imagen anterior |
| **Heroku** | sí, el servidor local | ejecución | no documentado |
| **Cloudflare** | no documentado | ambos | sí para Pages, mediante una herramienta general |
| **DigitalOcean** | no documentado | ambos | no documentado |
| **Northflank** | no documentado | sí, `diagnose` | no documentado |
| **Koyeb** | sí | ambos | no documentado |
| **Zeabur** | no documentado | ambos | no documentado |
| **Sliplane** | no documentado | ejecución | en parte: desplegar una etiqueta de imagen anterior |
| **Clever Cloud** | no | ejecución | en parte: desplegar un commit anterior |
| **Pethost** | sí | ambos | sí, `DeployProject` con un despliegue anterior |
| **Nodion** | en parte: un push a su remoto Git | sí | no documentado |
| **Hostim.dev** | sí | ambos | no documentado |

### Base de datos y dominio

| Plataforma | Crea Postgres | Restaura Postgres a un momento concreto | Añade un dominio propio |
|---|---|---|---|
| **Figala** | sí | sí, en una base de datos nueva | sí |
| **Vercel** | no documentado | no documentado | sí |
| **Netlify** | en parte: solo instrucciones | no documentado | no documentado |
| **Render** | sí | no documentado | no documentado |
| **Railway** | sí | sí, en el plan Pro, si se activó antes | sí, el servidor local |
| **Fly.io** | sí | sí, en un clúster nuevo | no, los certificados son de solo lectura |
| **Heroku** | en parte: una herramienta general de complementos | no documentado | no documentado |
| **Cloudflare** | no documentado (D1 es SQLite) | no documentado para Postgres | sí |
| **DigitalOcean** | sí | no documentado | sí |
| **Northflank** | sí | no documentado | no documentado |
| **Koyeb** | no documentado | no documentado | no documentado |
| **Zeabur** | en parte: a partir de una plantilla | no documentado | sí |
| **Sliplane** | sí | sí, en una base de datos nueva | sí |
| **Clever Cloud** | sí, mediante una herramienta general | no documentado | sí, mediante una herramienta general |
| **Pethost** | sí | no documentado; restaura instantáneas | sí |
| **Nodion** | sí | no documentado | no documentado |
| **Hostim.dev** | sí | no | sí |

### Direcciones

| Plataforma | Dirección o comando del servidor |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, o `figala mcp` en tu ordenador |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, o `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, o `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, o `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | se instala desde su repositorio |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

En el caso de Scalingo no encontramos ningún servidor MCP oficial ni en su documentación ni en su organización de GitHub.

Una lista de herramientas no es toda la plataforma. Render, por ejemplo, tiene reversiones y recuperación a un momento concreto en su panel;
las tablas solo indican lo que hacen las herramientas MCP documentadas. Railway tiene dos servidores con herramientas distintas. Cloudflare, Clever Cloud
y Northflank tienen además una herramienta general que puede llegar a más partes de su API que las herramientas con nombre propio.

## Qué comprobar antes de dejar que un agente despliegue

1. **¿Ve tus archivos?** Un servidor remoto no puede leer tu ordenador. O bien el proyecto está en un repositorio Git, o bien
   necesitas un servidor local o una CLI.
2. **¿Puede leer por qué ha fallado un despliegue?** Sin el log de build y el log de ejecución, el agente adivina.
3. **¿Puede deshacer?** Busca una reversión de la aplicación y una restauración de la base de datos. Son dos cosas distintas: volver
   a la versión anterior no recupera las filas eliminadas.
4. **¿Quién confirma un paso destructivo?** El agente debería preguntarte antes de una reversión, una restauración o una eliminación.
5. **¿Quién puede gastar?** Con la facturación por uso, un agente que añade servicios o despliega en bucle cambia tu factura.
6. **¿Llegan los secretos al modelo?** Todo lo que devuelve una herramienta entra en el contexto del modelo.

## Cómo funciona en Figala

Las herramientas son las mismas en ambos servidores; la [referencia de MCP](../mcp.md) las enumera todas con sus parámetros.

| Paso | Herramienta |
|---|---|
| Desplegar una carpeta, un repositorio o una plantilla | `deploy` |
| Esperar el resultado, leer la causa de un fallo | `deployment_status`, `explain_failure` |
| Leer el log de ejecución o un log de build | `logs` |
| Volver a un despliegue anterior | `rollback` (lo confirmas tú) |
| Crear una base de datos, consultarla en modo de solo lectura | `add_database`, `query_database` |
| Restaurar a un momento concreto, en una base de datos nueva junto a la antigua | `restore_database` |
| Añadir un dominio, configurar el correo de la aplicación | `add_domain`, `mail_setup` |

- **Dinero:** ninguna herramienta de Figala puede pagar, cambiar el plan ni eliminar un proyecto. En su lugar, el agente te da un enlace. Un
  plan tiene un precio fijo, así que un bucle de despliegues no cambia la factura.
- **Secretos:** ningún resultado contiene el valor de un secreto, una contraseña o un token.
- **Antes de tener una cuenta:** el servidor local despliega primero la carpeta y te da un enlace para reclamar la aplicación.
  [Desplegar antes de iniciar sesión](../claim.md).

Para probarlo, instala la CLI y añade el servidor a Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Los demás clientes están en [Conecta tu agente](../agents.md). Después pide:

<!-- prompt -->

> Despliega esta aplicación en Figala con una base de datos Postgres y avísame cuando esté en producción.

<!-- /prompt -->

## Cuándo encaja mejor otra plataforma

- **Tu aplicación es un front end de Next.js que necesita una red edge o muchas regiones:** Vercel. Figala funciona en una sola región,
  Nuremberg.
- **Ya trabajas con Railway, Render o Fly.io:** sus servidores cubren despliegues, logs y bases de datos. Un servidor MCP por sí solo
  no es motivo para cambiar.
- **Desarrollas sobre Workers:** Cloudflare.
- **Quieres un servidor entero para muchos proyectos pequeños:** Pethost lo vende a un precio fijo.

## Preguntas

### ¿Es mejor un servidor MCP que una CLI para un agente?

Para un agente en un terminal, ambas opciones son parecidas: puede ejecutar igual de bien una CLI con salida JSON. Un servidor MCP ayuda donde
no hay terminal (claude.ai, ChatGPT) y describe por sí mismo sus herramientas al modelo. Figala tiene ambos, con las mismas
funciones.

### ¿Puede el agente revertir por sí solo?

En Figala puede iniciar la reversión, y tú la confirmas. Claude Code te pregunta en cada llamada; en una ejecución sin una persona
rechaza el paso, y no cambia nada.

### ¿Qué clientes funcionan?

Cualquier cliente compatible con MCP sobre HTTP o stdio. Hemos comprobado Figala con Claude Code, Codex y claude.ai.
