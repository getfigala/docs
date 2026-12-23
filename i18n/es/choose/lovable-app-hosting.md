---
description: Aloja tú mismo una aplicación hecha con Lovable: qué te permite llevarte Lovable, qué cambia entre las aplicaciones antiguas de React y Vite y las nuevas de TanStack Start, y qué pasa con Supabase.
nav: Alojar una aplicación de Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Aloja tú mismo una aplicación hecha con Lovable

**Respuesta corta.** El código y los datos de una aplicación de Lovable son tuyos, y Lovable documenta cómo ejecutarlos en otro sitio. Primero sincroniza el proyecto
con GitHub. Una aplicación antigua de React y Vite es una carpeta de archivos estáticos que cualquier alojamiento estático puede servir; una aplicación nueva de TanStack Start
necesita un alojamiento que ejecute Node. Lo que da trabajo es decidir qué hacer con el backend: conservar Supabase, o mover las tablas a un Postgres normal
y poner delante un pequeño servidor. Un agente puede hacer cualquiera de las dos cosas a partir de una sola frase.

Esta página la escribe Figala. Los datos sobre Lovable proceden de su documentación, consultada el 23 de diciembre de 2026 y recogida
en [Fuentes](sources.md#host-a-lovable-app).

## Qué tipo de aplicación tienes

| | Aplicaciones antiguas | Aplicaciones nuevas |
|---|---|---|
| Framework | React con Vite | TanStack Start |
| El build genera | archivos estáticos en `dist/` | un servidor y archivos estáticos |
| Puede ejecutarse en | cualquier alojamiento estático o CDN | un alojamiento que ejecute un servidor Node o un contenedor |
| Cómo saberlo | `package.json` tiene `vite` y no tiene `@tanstack/react-start` | `package.json` tiene `@tanstack/react-start` |

## Dos formas de hacer el traslado

**Solo la aplicación.** Supabase, o el backend integrado de Lovable, se queda donde está. Trasladas el alojamiento, el dominio y los despliegues.
Es rápido: el build necesita las mismas variables `VITE_` que antes.

**La aplicación y los datos.** Las tablas pasan a un Postgres que controlas tú, y la aplicación las lee a través de su propio servidor. Es más trabajo,
porque en muchas aplicaciones de Lovable el navegador habla directamente con Supabase. Las partes que hay que sustituir son:

| En la aplicación de Lovable | Sin Supabase |
|---|---|
| `supabase.from("todos").select()` en el navegador | una ruta de tu servidor que ejecuta la consulta |
| Seguridad a nivel de fila como única protección | una comprobación del usuario que ha iniciado sesión en esa ruta |
| Supabase Auth | una biblioteca de inicio de sesión en tu aplicación, por ejemplo Better Auth |
| Supabase Storage | almacenamiento de archivos con un cliente S3 |
| Edge functions | rutas del servidor |
| `supabase/migrations` | el mismo SQL, sin las partes de `auth.` y `storage.` |

Si tu aplicación usa a la vez Auth, Storage, Realtime y edge functions, seguir con Supabase da menos trabajo, y es un buen
producto. Mueve los datos si lo que necesitas son las tablas, o si todo tiene que estar con un único proveedor en la UE.

## Cuánto cuesta

| | Precio al mes |
|---|---|
| **Figala** Free | 0 €: la aplicación y un Postgres con copias de seguridad diarias en `<name>.figala.app`; entra en reposo cuando nadie la visita |
| **Figala** Pro | 12 € sin IVA: tu dominio propio, siempre activa, Postgres con restauración a cualquier segundo de los últimos 14 días, correo de la aplicación |
| **Un alojamiento estático** para una aplicación antigua | a menudo gratis; el backend va aparte |

## Deja que un agente haga el traslado

Clona el repositorio con el que Lovable se sincroniza, ábrelo en Claude Code, Cursor o Codex, y dale una de estas peticiones:

<!-- prompt -->

> Lee https://figala.dev/agents.md y pon esta aplicación en línea en Figala. Deja Supabase como está.

<!-- /prompt -->

<!-- prompt -->

> Lee https://figala.dev/agents.md y pon esta aplicación en línea en Figala. Mueve las tablas de Supabase a una base de datos Postgres
> de Figala y dime qué más usaba Supabase.

<!-- /prompt -->

Medimos la segunda cuatro veces con Claude Code, en una pequeña aplicación de tareas pendientes (React, Vite, una tabla en `supabase/migrations`).
Todas las ejecuciones terminaron con la aplicación en línea y la tabla en el Postgres de Figala. Tardaron entre 8 y 14 minutos, y el único paso que tuvo que hacer una
persona fue abrir el enlace para iniciar sesión. El agente escribió un pequeño servidor Node para los archivos y las consultas, y reescribió la migración.
Una aplicación con inicio de sesión y subida de archivos lleva más tiempo, y tienes que probarla.

## A mano

1. En Lovable, conecta el proyecto a GitHub y clona el repositorio.
2. Ejecútalo en tu ordenador: `npm ci`, `npm run build`. Si esto falla, falla en cualquier alojamiento.
3. Despliega la carpeta: `npx figala deploy`. Probamos los dos tipos el 23 de diciembre de 2026 sin ninguna configuración: la aplicación de Vite se
   compiló y se sirvió como sitio estático, y la aplicación nueva de TanStack Start se ejecutó en su propio servidor Node.
4. Define las variables que necesita el build, `figala env set VITE_SUPABASE_URL=…`, y vuelve a desplegar: una variable `VITE_` se
   escribe en los archivos durante el build.
5. Para traer los datos, copia la base de datos Postgres como se describe en [Migrar desde otra plataforma](../migrate.md).
6. En Supabase, añade la nueva dirección a las direcciones de redirección permitidas; de lo contrario, el inicio de sesión vuelve a la antigua.
7. Cuando todo funcione, traslada [el dominio](../domains.md).

## ¿Puedo seguir editándola en Lovable?

Sí, si solo has trasladado la aplicación: Lovable sigue sincronizando con GitHub, y Figala despliega cada push del repositorio conectado.
Si has sustituido Supabase, continúa con un agente de programación. Lovable escribiría código nuevo para su propio backend.

## Preguntas

### ¿Es `VITE_SUPABASE_ANON_KEY` un secreto?

No, está pensada para estar en el navegador. Lo que protege los datos es la seguridad a nivel de fila en todas las tablas. La clave `service_role` es
un secreto y nunca debe estar en una variable `VITE_`.

### ¿Funciona también para Bolt y v0?

Los mismos pasos sirven para un proyecto con un `package.json`. El informe de migración de Figala busca el cliente de Supabase en proyectos de Lovable
y Bolt, y los paquetes propios de Vercel en otros.

### ¿Tienen que volver a registrarse mis usuarios?

Si conservas Supabase Auth, no. Si lo sustituyes, planifica el cambio: los hashes de las contraseñas solo se pueden trasladar si la nueva biblioteca acepta el
mismo formato.
