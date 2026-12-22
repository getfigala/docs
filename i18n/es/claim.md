---
description: Despliega una carpeta antes de tener una cuenta de Figala y luego hazte cargo de la aplicación con un enlace para reclamar; los límites de un despliegue antes de iniciar sesión.
nav: Desplegar antes de iniciar sesión
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Desplegar antes de iniciar sesión

Puedes desplegar una carpeta antes de tener una cuenta. La aplicación se compila y se ejecuta al momento, pero solo la persona que la reclame
puede abrirla. Así es como un agente te muestra primero una aplicación en producción y te pide que te registres después.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

La herramienta `deploy` del servidor MCP local devuelve directamente el enlace para reclamar (`claim_url`).

## Qué puedes hacer antes de iniciar sesión

| Sí | No |
|---|---|
| desplegar la carpeta, una y otra vez | un dominio propio |
| definir variables | correo de la aplicación |
| una base de datos | un volumen |
| leer los logs | hacer pública la aplicación |

La dirección de la aplicación funciona desde el principio, pero todos, salvo quien la reclama, ven una página neutra hasta que se reclama.

## Las reglas

- **Una hora.** Una aplicación que nadie reclama se elimina pasada una hora.
- **Un enlace para reclamar es válido durante 15 minutos.** Pedir uno nuevo (`figala claim`) anula el anterior, así que un agente
  lo crea cuando estés listo para abrirlo.
- **Quien acepta el enlace se queda con la aplicación.** No lo reenvíes; un agente te lo entrega sin modificarlo y nunca lo abre
  por su cuenta.
- **Después de reclamarla**, la aplicación es un proyecto gratuito en tu organización personal, en la dirección que elijas
  (`<name>.figala.app`); tras una breve revisión del contenido, cualquiera puede abrirla. No hace falta tarjeta. El acceso
  temporal del agente termina: para continuar, el agente inicia sesión (`figala login`).
- **Se aplica un límite diario** por dirección de red, y la plataforma puede rechazar despliegues antes de iniciar sesión cuando
  está saturada (`sandbox.daily_limit`, `sandbox.no_capacity`). Los despliegues con sesión iniciada no tienen ese límite.

## Para un agente

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

La API que hay detrás: `POST https://api.figala.dev/v1/sandbox/deployments` sin autenticación devuelve el despliegue
y un `agent_token` temporal; `POST /v1/sandbox/deployments/{id}/claim` devuelve `claim_url`, `user_code`, `expires_in`
e `interval`. Consulta `GET /v1/sandbox/deployments/{id}` cada `interval` segundos hasta que `status` sea `claimed`. La
guía completa de inicio de sesión para agentes: `https://figala.dev/auth.md`.
