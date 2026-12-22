---
description: Figala Sites es WordPress que tu agente de IA construye y gestiona: crear un sitio, la herramienta de WordPress, los plugins, la caché en el edge, el correo, las copias de seguridad y deshacer cambios, y los límites.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites es WordPress que tu agente de IA construye y gestiona por ti. Describes el sitio que quieres; el agente instala
WordPress, elige un tema, crea las páginas y el menú, añade los plugins y lo mantiene en funcionamiento, a través del servidor
MCP de Figala. Antes de cada cambio hace una copia de seguridad, y basta una petición para deshacer el cambio.

Es tu propia instalación de WordPress, en el plan Pro o en un pool de Studio o Agency. Actualizar WordPress, los temas y los
plugins es responsabilidad tuya; las versiones menores de WordPress y las actualizaciones de plugins y temas se instalan automáticamente.

## Crear un sitio

Pídeselo a tu agente:

<!-- prompt -->

> Crea un sitio de WordPress en Figala para una pequeña panadería de Viena: una página de inicio, una página con la carta y los precios,
> el horario de apertura y un formulario de contacto.

<!-- /prompt -->

O créalo tú mismo:

```bash
figala templates deploy wordpress
```

Lo que obtienes, en unos 85 segundos:

- **WordPress** a partir de la imagen oficial, con los archivos subidos, los temas y los plugins en un volumen;
- **MariaDB**, con una copia de seguridad diaria;
- **un cron real**: las tareas programadas de WordPress se ejecutan cada 5 minutos, incluso sin visitantes;
- **correo** a través del [correo de la aplicación](email.md): los restablecimientos de contraseña y los mensajes de los formularios salen desde tu dominio;
- **la caché en el edge** para los visitantes que no han iniciado sesión (más abajo);
- **privado hasta que esté configurado**: hasta que se haya ejecutado el instalador, solo los miembros de tu organización pueden abrir la dirección.
  Después, hazlo público con `figala protection off` (o pídeselo al agente).

## La herramienta de WordPress

El agente trabaja con WP-CLI, la línea de comandos oficial de WordPress, a través de una herramienta MCP, `wordpress`, o de la CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Cada llamada se ejecuta en una tarea puntual con los archivos y la base de datos del propio sitio, como el usuario del servidor web. Funcionan todos
los comandos de WP-CLI, también los propios de los plugins, salvo los que podrían ejecutar código arbitrario o leer secretos: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, y `--exec`, `--require`. No se muestran los hashes de contraseñas ni los tokens
de sesión.

Los **plugins** de wordpress.org se comprueban primero en el directorio de plugins: un plugin cerrado o desconocido no
se instala, y uno que lleva dos años sin actualizarse genera una advertencia. Un plugin desde una URL o un ZIP necesita tu
confirmación (`--yes` en la CLI).

## Copias de seguridad y deshacer cambios

Antes de cada comando que modifica el sitio, la herramienta hace una copia de seguridad (las tablas de la base de datos, los plugins y los temas; se
conservan las diez últimas). Si algo ha salido mal:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Una restauración hace primero una copia de seguridad del estado actual, así que también se puede deshacer. El agente te pregunta antes de restaurar. Los archivos subidos
están en el volumen y no forman parte de estas copias de seguridad; el volumen tiene su propia copia de seguridad cada hora.

## La caché en el edge

Las páginas para los visitantes que no han iniciado sesión se guardan en caché en el edge de Cloudflare, cerca del visitante:

| Medido el 2026-11-19 | Desde el edge | Desde el servidor |
|---|---|---|
| Página de inicio | 72-112 ms | 252 ms |
| Una entrada | 23-25 ms | 126-135 ms |

Los usuarios que han iniciado sesión, el panel de administración, el carrito y el proceso de pago siempre se sirven desde el servidor. Cuando se guarda una entrada, una página o un menú,
las páginas del sitio se purgan del edge; la nueva versión apareció en 4 segundos como máximo. En tu dominio propio la
caché funciona igual. Los intentos repetidos en `wp-login.php` y `xmlrpc.php` se ralentizan en el edge.

## Seguridad por defecto

- XML-RPC está desactivado, y el editor de archivos del panel de administración está deshabilitado.
- WP-CLI, las copias de seguridad y el plugin de Figala están en `wp-content/figala`, que el servidor web no sirve.
- Las actualizaciones de plugins y temas se instalan automáticamente.

## Límites

- Una página que no está en caché (usuarios que han iniciado sesión, el carrito de una tienda) la sirve el propio WordPress, con 512 MB de memoria y 10
  workers del servidor web: 126-257 ms para un sitio pequeño, más con plugins pesados. En nuestra medición, una caché de objetos hizo más lento un sitio pequeño (147 → 194 ms), así que
  no está configurada.
- Una petición puede durar como máximo 125 segundos, y un archivo subido puede ocupar como máximo 100 MB.
- Todavía no es posible probar primero un cambio grande en una copia del sitio; la copia de seguridad antes de cada cambio es la red
  de seguridad.
