---
description: Cómo guarda Figala los secretos. Cifrado de las variables, quién puede leer un valor, dónde se enmascara y dónde no, builds, vistas previas, agentes, rotación tras una filtración, exportación y eliminación.
nav: Cómo se gestionan los secretos
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Cómo se gestionan los secretos

Un secreto es un valor que tu aplicación necesita y que nadie más debería ver: una clave de API, una contraseña, una clave de firma. En Figala es una
[variable](variables.md), y toda variable nueva es un secreto salvo que su nombre tenga un prefijo público. Esta página explica dónde se
guarda el valor, quién puede leerlo y qué hacer cuando se filtra uno.

## Dónde se guarda un valor

| Lugar | Cómo |
|---|---|
| La base de datos de la plataforma | Cifrado con AES-256-GCM. Cada valor tiene su propia clave de datos, y esa clave se cifra a su vez con una clave maestra (cifrado de sobre). El valor cifrado está vinculado a su fila: si se copia a otra, no se puede descifrar |
| Copias de seguridad de esa base de datos | Los mismos valores cifrados. La clave maestra no está ni en la base de datos ni en sus copias de seguridad |
| El clúster | Mientras la aplicación se ejecuta, sus variables están en un Secret de Kubernetes en el namespace propio del proyecto, y el clúster guarda los Secrets cifrados |
| Tu aplicación | Variables de entorno del proceso, en texto plano, como las espera cualquier aplicación |
| Despliegues anteriores | Cada despliegue conserva una copia cifrada de los valores con los que se ejecutó, para que una reversión inicie la aplicación tal como estaba |

La clave maestra está en poder de Figala. No hay claves gestionadas por el cliente: los datos que Figala no deba poder leer, cífralos
en el navegador o por tu parte, con una clave que nunca guardes aquí.
[Quién gestiona Figala](https://figala.dev/trust) explica lo que eso significa.

## Quién puede leer un valor

| Quién | Qué obtiene |
|---|---|
| Listar variables: el panel, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Los nombres. El valor de un secreto es `null` para todos, incluidos los propietarios |
| `figala run`, `figala db connect` | Los valores, para un único comando o conexión local. Requiere ser propietario o administrador, o un token con el ámbito `admin`, y cada uso queda en el registro de auditoría |
| `figala export` | Los valores, en `variables.json` y `env/`. Solo los propietarios y administradores pueden iniciarla, y cada descarga queda en el registro de auditoría |
| Tu agente a través de MCP | Nunca un valor. Ninguna herramienta devuelve uno, así que no puede acabar en una conversación |
| Tu aplicación | Sus propias variables. Otro proyecto no puede acceder a ellas |
| El personal de Figala | La administración interna no tiene ninguna vista de los valores |

Los cambios quedan en el registro de auditoría con los nombres de las variables, sin los valores.

## Dónde se enmascaran los valores y dónde no

Los valores secretos conocidos se sustituyen por `[redacted]` en:

- el log del build,
- el log de una migración y de una tarea puntual (`figala job`),
- el extracto que se envía para la explicación por IA de un despliegue fallido. Ahí también se eliminan los formatos de clave habituales, las contraseñas dentro de URL y
  las direcciones de correo electrónico, aunque nunca se hayan definido como variable.

**El log de ejecución no se enmascara.** Lo que tu aplicación imprime mientras se ejecuta se guarda tal cual. No imprimas tokens, cabeceras de petición
completas ni el entorno.

Los valores de menos de 4 caracteres no se enmascaran en ningún sitio: enmascararlos haría ilegible el log.

## Secretos en un build

- Un build recibe solo las variables marcadas para el momento del build (`--build`) y las que tienen un prefijo público.
- El valor llega al build como un archivo secreto montado, así que no se escribe en una capa de la imagen. Un paso de build
  propio sí puede copiarlo a un archivo: no lo hagas.
- `NEXT_PUBLIC_`, `VITE_` y los demás [prefijos públicos](variables.md#public-prefixes-and-build-time) son para valores que
  recibe el navegador. Todo lo que tenga un nombre así es público.

## Vistas previas

Una vista previa recibe las variables de la organización, del proyecto y de su propio entorno, nunca las de producción. Una vista previa
de una pull request procedente de un fork no recibe ningún secreto de la organización ni del proyecto, y su build no se ejecuta hasta que un propietario o
administrador la aprueba ([Vistas previas](previews.md)).

## Definir un secreto de forma segura

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Si se trata de un valor que nadie necesita conocer, deja que Figala lo cree. En `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

No incluyas secretos en tus commits: `figala deploy` excluye los archivos `.env` de la subida.

## Cuando se filtra un secreto

1. **Crea la clave nueva** en el servicio que la emitió.
2. **Defínela:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Vuelve a desplegar:** `figala redeploy`. Las instancias en ejecución conservan el valor antiguo hasta entonces.
4. **Revoca la clave antigua** en el servicio que la emitió. Este paso es el que detiene el uso indebido. Una reversión a un despliegue anterior recupera
   el valor con el que se ejecutó ese despliegue, así que una clave antigua ya no debe funcionar.
5. **Busca en el registro de auditoría** del panel `variables.reveal` y `variables.update`.

Qué se puede sustituir en Figala:

| Credencial | Cómo |
|---|---|
| Token de API (`fgl_…`) | Revócalo en el panel y crea uno nuevo. Los tokens caducan como máximo a los 365 días, y solo se guarda un hash de ellos |
| Credencial SMTP | `figala mail smtp revoke <id>` y después `figala mail smtp create` |
| Claves de un bucket | `POST /v1/buckets/{id}/keys`, o la página del bucket en el panel |
| Un secreto generado | `figala env set SESSION_SECRET --stdin` con un valor nuevo |
| Contraseña de una base de datos | Aún no disponible. El acceso desde internet está desactivado de forma predeterminada, y `figala db public off` lo cierra de inmediato; dentro del clúster, ningún otro proyecto puede acceder a la base de datos |

## Exportación y eliminación

Una exportación contiene todos los secretos, porque el proyecto es tuyo; sus partes están cifradas en reposo y se descargan mediante enlaces
que funcionan durante una hora ([Exportación y cambio de proveedor](export.md)).

Cuando se elimina un proyecto, sus variables se conservan cifradas durante 7 días, para que se pueda restaurar, y después se eliminan
de forma permanente.

## Informar de un problema

Si un secreto aparece donde esta página dice que no puede aparecer, avísanos: [Seguridad](security.md).
