---
description: Despliega una carpeta antes de tener una cuenta de Figala y toma después el control de la aplicación con un enlace para reclamar; los límites de un despliegue antes de iniciar sesión.
nav: Desplegar antes de iniciar sesión
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Desplegar antes de iniciar sesión

Puedes desplegar una carpeta antes de tener una cuenta. El build de la aplicación se hace y esta se ejecuta de inmediato, pero solo la persona que la reclama
puede abrirla. Así, un agente te enseña primero una aplicación en producción y te pide que te registres después.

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

Un `figala.toml` en la carpeta también se aplica aquí, dentro de estos límites: la configuración de un servicio, un Postgres y las
variables. Lo que tiene que esperar a que inicies sesión (más servicios, volúmenes, almacenamiento de archivos, correo, dominios propios) se omite, y
`config.warnings` en el resultado indica cada parte. La CLI lo hace desde la versión 0.3.0; las versiones anteriores ignoran el archivo antes de
iniciar sesión.

La dirección de la aplicación funciona desde el principio, pero todos, excepto quien la reclama, ven una página neutra hasta que se reclama.

## Las reglas

- **Una hora.** Una aplicación que nadie reclama se elimina al cabo de una hora.
- **Un enlace para reclamar funciona durante 15 minutos.** Pedir uno nuevo (`figala claim`) anula el anterior, así que un agente
  lo crea cuando estás listo para abrirlo.
- **Quien acepta el enlace se queda con la aplicación.** No lo reenvíes; un agente te lo da sin modificar y nunca lo abre
  él mismo.
- **Después de reclamarla**, la aplicación es un proyecto gratuito en tu organización personal, en la dirección que elijas
  (`<name>.figala.app`); tras una breve comprobación del contenido, cualquiera puede abrirla. No se necesita tarjeta. El acceso temporal del agente
  termina: para continuar, inicia sesión (`figala login`).
- **Un límite diario** se aplica por dirección de red, y la plataforma puede rechazar despliegues antes de iniciar sesión cuando está
  ocupada (`sandbox.daily_limit`, `sandbox.no_capacity`). Los despliegues con sesión iniciada no tienen ese límite.

## Para un agente

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

La API que hay detrás: `POST https://api.figala.dev/v1/sandbox/deployments` sin autenticación devuelve el despliegue
y un `agent_token` temporal; `PUT /v1/projects/{project_id}/config` con ese token aplica el texto de un
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` devuelve `claim_url`, `user_code`, `expires_in`
e `interval`. Consulta `GET /v1/sandbox/deployments/{id}` cada `interval` segundos hasta que `status` sea `claimed`. La guía
completa de inicio de sesión para agentes: `https://figala.dev/auth.md`.
