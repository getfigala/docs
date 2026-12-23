---
description: Ejecuta tu propio n8n con PostgreSQL, HTTPS, webhooks, correo y copias de seguridad: qué necesita, cuánto cuesta en varias plataformas y la configuración que lo despliega en Figala.
nav: Alojar n8n con Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Alojar n8n con PostgreSQL

**Respuesta corta.** Un n8n autoalojado necesita un contenedor que nunca se suspenda, alrededor de 1 GB de memoria, una base de datos PostgreSQL, una dirección
HTTPS pública para los webhooks y una clave de cifrado fija. En Figala, la plantilla de n8n configura todo esto en unos dos minutos en
Pro, 12 € al mes, y Postgres puede volver a cualquier segundo de los últimos 14 días. Un servidor propio o una plataforma que ejecute cualquier
contenedor sale más barato si te ocupas tú de las copias de seguridad. n8n Cloud es la opción adecuada si no quieres actualizar n8n por tu cuenta.

Esta página está escrita por Figala. Los datos sobre n8n proceden de su documentación; los precios, de las páginas de los propios proveedores,
consultadas el 23 de diciembre de 2026 y enumeradas en [Fuentes](sources.md#host-n8n-with-postgres).

## Por qué PostgreSQL

n8n usa SQLite de forma predeterminada: un solo archivo junto al programa. También es compatible con PostgreSQL 16, 17 y 18. Con PostgreSQL

- los flujos de trabajo, las credenciales y el historial de las ejecuciones están en una base de datos con copias de seguridad de verdad,
- el contenedor se puede sustituir o actualizar sin perderlos,
- más adelante puedes pasar al modo de cola con varios workers.

## Qué necesita n8n

| Necesidad | Por qué |
|---|---|
| Un contenedor siempre activo | un flujo de trabajo con una programación o un webhook no se inicia en una aplicación suspendida |
| Alrededor de 1 GB de memoria | el editor y las ejecuciones comparten un mismo proceso |
| PostgreSQL | ver más arriba |
| Una `N8N_ENCRYPTION_KEY` fija | n8n cifra con ella las credenciales guardadas; con una clave nueva no se pueden leer |
| La dirección pública en `N8N_WEBHOOK_URL` | de lo contrario, n8n muestra direcciones de webhook a las que nadie puede acceder |
| SMTP | invitaciones y restablecimiento de contraseñas |
| Un volumen pequeño para `/home/node/.n8n` | ajustes y archivos escritos por los flujos de trabajo |

## Cuánto cuesta

Precio al mes, sin IVA, para un n8n y su PostgreSQL:

| Dónde | Precio | Quién actualiza y hace las copias de seguridad |
|---|---|---|
| **Figala** Pro | 12 € | Figala gestiona Postgres y sus copias de seguridad; tú cambias la versión de n8n |
| **Hostim.dev** | unos 3.50 € | copias de seguridad diarias de la base de datos, 7 días; tú cambias la versión de n8n |
| **Sliplane** servidor Starter | 9 € | tu propio contenedor de Postgres en el mismo servidor, sin copias de seguridad gestionadas; con Postgres gestionado, 28 € |
| **Pethost** Starter | 9.99 € | instantáneas cada noche; la máquina tiene espacio para más aplicaciones |
| **n8n Cloud** Starter | 20 €, con facturación anual | n8n se encarga de todo; 2,500 ejecuciones al mes |

n8n autoalojado no tiene límite en el número de ejecuciones. En Figala usa toda la memoria de Pro, así que planifícalo como un proyecto independiente.

## Desplegarlo en Figala

La plantilla está en [figala.dev/templates](https://figala.dev/templates). Con la CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

O díselo a tu agente:

<!-- prompt -->

> Despliega la plantilla de n8n en Figala con una base de datos Postgres y dame la dirección.

<!-- /prompt -->

Necesita un plan de pago, porque nunca se suspende y tiene un volumen; el comando te da el enlace de pago. Esto es lo que
contiene la plantilla, si prefieres guardarla en tu propio repositorio:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

La clave de cifrado se genera una sola vez y se mantiene igual en cada despliegue. Cuando medimos la plantilla, n8n respondió en su
dirección de comprobación de estado 130 segundos después del inicio, con las tablas creadas.

**El primer visitante se convierte en el propietario de n8n.** Por eso la dirección permanece cerrada para todos menos para ti hasta que hayas creado la
cuenta de propietario y la hayas abierto.

## Trasladar un n8n existente

1. Define la clave de cifrado antigua en el nuevo n8n: `figala env set N8N_ENCRYPTION_KEY`, con el valor del `.env` antiguo o del
   archivo `config` de su carpeta `.n8n`. Sin ella no se pueden leer las credenciales guardadas.
2. Si el antiguo usa PostgreSQL, copia la base de datos como se describe en [Migrar desde otra plataforma](../migrate.md); los
   flujos de trabajo, los usuarios y las credenciales se trasladan con ella.
3. Si usa SQLite, descarga los flujos de trabajo en el editor antiguo, impórtalos en el nuevo y vuelve a introducir las credenciales.
4. Abre cada flujo de trabajo que se inicie con un webhook y cambia la dirección en el servicio que lo llama.

Si tienes un archivo Compose, [el conversor](../docker-compose.md) escribe la configuración a partir de él.

## Cuándo Figala no es el lugar adecuado

- **Necesitas el modo de cola con varios workers.** Eso supone un n8n principal, workers y Valkey, más que la memoria de Pro: cuenta con
  Business, 49 €.
- **Ofreces n8n a tus clientes.** La licencia de n8n permite tu propio uso interno, en cualquier alojamiento.
- **Tus flujos de trabajo consumen horas de procesador todos los días.** Un servidor propio sale más barato.

## Preguntas

### ¿Puede n8n funcionar en un plan gratuito?

No de forma útil. En el plan gratuito de Figala la aplicación se suspende tras 15 minutos sin visitantes, y una programación dentro de n8n no la
reactiva.

### ¿Cómo actualizo n8n?

Cambia la versión en `image` y despliega. n8n se detiene un momento, porque dos copias no pueden usar el mismo volumen. Antes de un
salto grande, lee las notas de n8n sobre cambios incompatibles; si algo sale mal, restaura la base de datos al minuto anterior a la actualización y
vuelve a la versión anterior.

### ¿Puede n8n acceder a mi base de datos en otro proveedor?

Sí, las conexiones salientes están abiertas, excepto en los puertos SMTP 25, 465 y 587.
