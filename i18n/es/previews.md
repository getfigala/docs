---
description: Vistas previas de pull requests en Figala: un entorno con su propia dirección y base de datos para cada pull request, protección, forks, suspensión y los límites.
nav: Vistas previas
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Vistas previas

Con un repositorio de GitHub conectado, cada pull request tiene su propio entorno: los servicios compilados a partir del head de la pull
request, con su propia dirección y, si producción tiene una base de datos, una base de datos vacía propia. Cuando se cierra la pull
request, se eliminan la vista previa y su base de datos. Las vistas previas están disponibles en Pro, Business, Studio y Agency.

| Qué | Valor |
|---|---|
| Nombre del entorno | `pr-<number>` |
| Dirección | `<service>--<project>--pr-<number>.figala.app` |
| Tamaño | 384 MB de memoria para la aplicación, 128 MB para la base de datos |
| Activas a la vez | Pro 1 por proyecto, Business 3; Studio 2 y Agency 5 en toda la organización |
| Suspensión | tras 24 horas sin ninguna petición; la primera petición la reactiva |

La pull request recibe un comentario que se actualiza con la dirección y el estado, un check y un despliegue de GitHub.

## Configuración

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: la base de datos de la vista previa empieza vacía (`empty`); ejecuta tus migraciones y la carga de datos iniciales en `predeploy`.
  Todavía no se pueden copiar datos de producción a una vista previa.
- `protection`: quién puede abrir una vista previa. `none` (cualquiera que tenga la dirección), `figala-login` (los miembros de la organización,
  tras iniciar sesión) o `password` (define la contraseña con `figala previews protect <pr> password --stdin`, nunca en el
  archivo).

## Variables

Una vista previa recibe las variables de la organización, del proyecto y de su propio entorno, nunca las de producción.
Define valores solo para vistas previas con `--scope environment --env pr-12`, o en el ámbito del proyecto para todas las vistas previas.

## Pull requests desde forks

No se compila nada de un fork hasta que un propietario o administrador lo aprueba: `figala previews approve <pr>`, la herramienta `approve_preview`
(una persona lo confirma) o un comentario `/figala approve` desde una cuenta de GitHub vinculada a uno de esos usuarios. Cada commit nuevo
necesita una nueva aprobación. La vista previa de un fork no recibe ningún secreto de la organización ni del proyecto.

## Comandos

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Con MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. No se hacen copias de seguridad de las bases de datos
de las vistas previas.
