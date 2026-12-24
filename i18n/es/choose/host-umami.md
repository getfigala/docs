---
description: Ejecuta tu propia analítica web con Umami en servidores de la UE: qué necesita, cuánto cuesta frente a Umami Cloud y PikaPods, la configuración que la despliega en Figala y qué hace con ella el plan gratuito.
nav: Alojar Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Alojar Umami en un servidor europeo

**Respuesta breve.** Umami es analítica web sin cookies, con licencia MIT. Tu propia copia necesita un contenedor con unos
512 MB de memoria y una base de datos PostgreSQL. En Figala, la plantilla inicia ambos en servidores de Alemania en unos dos minutos. El
plan gratuito basta para probarlo y para un sitio con pocos visitantes; para un sitio del que dependes, elige Pro, 12 € al mes, donde Umami
nunca se suspende y tiene su propio dominio. Umami Cloud es la opción adecuada si no quieres actualizar Umami por tu cuenta, y PikaPods es
más barato si te ocupas tú de las copias de seguridad.

Esta página está escrita por Figala. Los datos sobre Umami proceden de su documentación y de su código fuente; los precios, de las
páginas de los propios proveedores, consultadas el 24 de diciembre de 2026 y enumeradas en [Fuentes](sources.md#host-umami).

## Qué necesita Umami

| Necesidad | Motivo |
|---|---|
| Un contenedor con unos 512 MB de memoria | el script de seguimiento, la dirección de recogida de datos y el panel son un solo programa |
| PostgreSQL 12.14 o posterior | Umami 3 solo es compatible con PostgreSQL |
| Un `APP_SECRET` fijo | firma los inicios de sesión y con él se generan los números de sesión anónimos; Umami no se inicia sin él |
| `TWO_FACTOR_ENCRYPTION_KEY` | solo para iniciar sesión con un segundo factor |
| Una dirección HTTPS pública | cada página de tu sitio carga el script desde ella y le envía las visitas |

No necesita ningún volumen ni ningún servicio de correo.

## Cuánto cuesta

Al mes, sin IVA, para un Umami y su base de datos:

| Dónde | Precio | Qué debes saber |
|---|---|---|
| **Figala** Free | 0 € | se suspende sin visitantes ([qué significa](#what-the-free-plan-does-with-it)); base de datos de 500 MB, una copia de seguridad diaria que se conserva 3 días |
| **Figala** Pro | 12 € | nunca se suspende, tu dominio propio; Postgres puede volver a cualquier segundo de los últimos 14 días |
| **Umami Cloud** Hobby | $0 | 1 sitio web, 100,000 eventos al mes, los datos se conservan 6 meses |
| **Umami Cloud** Pro | $20 | 20 sitios web, 1 millón de eventos al mes, los datos se conservan 2 años |
| **PikaPods** | desde $2.75 | actualizaciones incluidas; las copias de seguridad nocturnas van a un almacenamiento S3 que aportas tú |
| **Sliplane** servidor Starter | 9 € | tu propio contenedor de Postgres en el mismo servidor, sin copias de seguridad gestionadas |

Tanto Umami Cloud como PikaPods ofrecen una región en la UE y otra en EE. UU. Un Umami propio no tiene límite de sitios web ni de tiempo
de conservación de los datos; el límite es el tamaño de la base de datos.

## Desplegarlo en Figala

La plantilla está en [figala.dev/templates/umami](https://figala.dev/templates/umami). Con la CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

O díselo a tu agente:

<!-- prompt -->

> Despliega la plantilla de Umami en Figala con una base de datos Postgres y dame la dirección.

<!-- /prompt -->

Esto es lo que contiene la plantilla, por si prefieres tenerla en tu propio repositorio:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Los dos secretos se generan una sola vez y no cambian en ningún despliegue. Cuando medimos la plantilla, Umami estaba en producción a los
98 segundos, con las tablas creadas.

Después:

1. Abre la dirección. **Hasta que la abras a todo el mundo, solo puede verla tu organización de Figala:** un Umami nuevo tiene el
   conocido inicio de sesión `admin` / `umami` y pide una contraseña nueva la primera vez que inicias sesión.
2. Haz pública la dirección en la página del proyecto o con `figala protection off`. Los visitantes de tu sitio solo pueden cargar el
   script después de este paso.
3. En Umami, añade tu sitio web y copia su código de seguimiento en el `<head>` de tus páginas:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` es importante: tu página nunca espera a las estadísticas.

## Qué hace con él el plan gratuito

En el plan gratuito, una aplicación se suspende tras 15 minutos sin visitantes, y su base de datos con ella. Para la analítica, esto significa:

- **La primera visita después de un periodo sin actividad reactiva Umami.** La solicitud del script espera hasta que Umami responde, durante un máximo de 60 segundos.
  Tu página no la espera, pero un visitante que se marcha antes no se contabiliza.
- **Los motores de búsqueda y los bots no lo reactivan.** Umami tampoco los contabiliza.
- **Un sitio que siempre tiene visitantes mantiene Umami activo.** Todas las aplicaciones gratuitas de una cuenta comparten 750 horas de actividad al mes, un poco
  más de lo que necesita una aplicación para un mes entero.
- **Tras 7 días sin ningún visitante, el proyecto se pausa.** Puedes volver a iniciarlo en el panel; los datos se conservan.
- 10 GB de tráfico al mes.

Si perder una visita es un problema, usa Pro.

## Privacidad

Umami no instala cookies en el navegador. En Figala se ejecuta en Núremberg, Alemania, y las copias de seguridad diarias están en un almacenamiento de archivos de la UE.
Cada solicitud pasa por la red de Cloudflare, una empresa estadounidense, como en todas las aplicaciones de Figala;
[Confianza](https://figala.dev/trust) enumera las empresas que intervienen. La propia documentación de Umami dice que el cumplimiento del
RGPD depende de cómo lo configures y lo uses, y que la necesidad de un aviso de cookies depende del resto de tu sitio.

Umami lee la dirección y el país del visitante en las cabeceras que añade Cloudflare, así que no hay que configurar nada para las
estadísticas por país.

## Trasladar un Umami existente

Desde un servidor propio, si ejecuta Umami 2 o 3 con PostgreSQL:

1. Establece el secreto antiguo en el nuevo Umami, `figala env set APP_SECRET`, para que los inicios de sesión sigan siendo válidos y
   los visitantes ya registrados no se cuenten como nuevos. Si el antiguo nunca tuvo un `APP_SECRET`, su valor es la `DATABASE_URL` antigua.
2. Copia la base de datos. `--clean --if-exists` reemplaza las tablas vacías que ha creado el nuevo Umami:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Reinicia Umami con `figala restart`. Al iniciarse, actualiza las tablas de una versión anterior.
4. Cambia la dirección del script en tu sitio. Con tu dominio propio en Pro, puedes mantener la dirección antigua y trasladar solo el
   registro DNS.

Umami 1 y MySQL necesitan un paso previo; la documentación de Umami describe ambos casos. Desde Umami Cloud puedes descargar cada sitio web
en archivos CSV, pero la documentación de Umami solo describe una importación a Umami Cloud, así que en tu propio Umami el recuento empieza de nuevo.

## Cuándo Figala no es el lugar adecuado

- **Quieres que otra persona actualice Umami.** Umami Cloud y PikaPods lo hacen por ti. En Figala, cambias la versión tú mismo.
- **Buscas el precio más bajo y tienes tu propio almacenamiento para copias de seguridad.** PikaPods es más barato.
- **No puede intervenir ninguna empresa estadounidense.** En Figala, el tráfico pasa por Cloudflare.

## Preguntas

### ¿Por qué no aparecen algunos visitantes?

Los bloqueadores de anuncios bloquean `script.js` y `/api/send` en muchas direcciones. Umami puede usar otros nombres: define `TRACKER_SCRIPT_NAME` y
`COLLECT_API_ENDPOINT`, despliega y cambia el código de seguimiento. También ayuda una dirección bajo tu dominio propio.

### ¿Cómo actualizo Umami?

Cambia la versión en `image` y despliega. Umami actualiza sus tablas al iniciarse. Lee antes las notas de la nueva versión; si
algo sale mal, restaura la base de datos al minuto anterior a la actualización y vuelve a la versión anterior.

### ¿Puede un asistente de IA leer mis estadísticas?

Umami tiene un servidor MCP oficial de solo lectura para clientes como Claude, ChatGPT y Cursor.

### ¿Crece la base de datos sin fin?

Sí, Umami lo conserva todo hasta que lo eliminas. `figala db shell` abre la base de datos si quieres eliminar eventos antiguos.
