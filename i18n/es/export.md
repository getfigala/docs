---
description: Exporta un proyecto de Figala y cámbiate a otro proveedor o a tu propia infraestructura, o vete con borrado de datos (Reglamento de Datos de la UE): el contenido y los formatos de la exportación, los comandos de restauración, los pasos del cambio, las restricciones conocidas y las interfaces abiertas.
nav: Exportación y cambio de proveedor
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Exportación y cambio de proveedor

Puedes sacar todo lo que ejecutas en Figala de forma gratuita, en cualquier momento y sin preaviso. Esta página es el plan de salida
conforme al Reglamento de Datos de la UE (Reglamento (UE) 2023/2854, artículos 25 y 26): el procedimiento, las herramientas, los formatos,
las restricciones conocidas y cómo estimar el tiempo. La parte contractual está en las [Condiciones de cambio de proveedor y exportación](/legal/switching).

## Iniciar una exportación

Una exportación contiene el proyecto completo: todas las bases de datos, volúmenes y variables, la configuración y el último código fuente subido.

| Dónde | Cómo |
|---|---|
| Panel | en el proyecto, Configuración, Exportar |
| CLI | `figala export --download ./export` (espera y después guarda cada parte en la carpeta) |
| API | `POST /v1/projects/{id}/export` y después `GET /v1/exports/{id}` hasta que `status` sea `ready` |
| MCP | `export_project` |

Solo los propietarios y los administradores pueden iniciar una exportación, porque contiene todos los secretos. Las partes se generan a partir de instantáneas recientes
y se pueden descargar durante 7 días. `GET /v1/exports/{id}` devuelve un enlace firmado para cada parte terminada, válido durante una hora;
cada petición devuelve enlaces nuevos y queda anotada en el registro de auditoría.

## Qué contiene

| Ruta en la exportación | Contenido | Formato y estándar | Restauración |
|---|---|---|---|
| `figala.toml` | servicios, bases de datos, volúmenes, almacenamiento de archivos, configuración del correo de la aplicación | TOML 1.0; el esquema está en [figala.toml](/docs/figala-toml) | lo lee `figala deploy`; también puedes traducirlo a la configuración de tu nueva plataforma |
| `variables.json` | las variables de todos los ámbitos, con los secretos | JSON (RFC 8259) | impórtalas en el almacén de secretos de la nueva plataforma |
| `env/<service>.env` | las variables de ejecución resueltas de cada servicio | dotenv (`KEY=value`, una por línea) | `--env-file` en Docker, o cárgalo en tu shell |
| `databases/<name>.dump` | base de datos Postgres | volcado de Postgres en formato custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | base de datos MariaDB | volcado SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | base de datos Valkey | archivo RDB (Valkey y Redis) | colócalo en el directorio de datos como `dump.rdb` antes de arrancar |
| `volumes/<name>.tar.gz` | un volumen | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (como root se conservan los propietarios y los permisos) |
| `file-storage/<bucket>.json` | la lista de objetos de cada bucket | JSON | copia los objetos con la clave S3 del bucket (ver más abajo) |
| `source/` | el último código fuente subido de cada servicio | los archivos tal como se subieron | haz el build en la nueva plataforma; el código que viene de GitHub sigue en tu repositorio |
| `manifest.json`, `README.md` | las partes con sus tamaños, los pasos anteriores | JSON, Markdown | |

Los objetos del almacenamiento de archivos no se copian en la exportación: permanecen en el bucket hasta que se elimina la cuenta, y
los copias directamente con cualquier herramienta S3. Obtén la clave del bucket con `GET /v1/buckets/{id}/credentials` y después, por ejemplo:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Qué más puedes llevarte

| Datos | Cómo |
|---|---|
| Imagen de contenedor de la versión en ejecución | bajo petición y de forma gratuita: escribe a support@figala.dev indicando el proyecto y el servicio. Recibes un archivo de imagen OCI (OCI Image Format Specification), que puedes cargar con `docker load`, `podman load` o `skopeo copy oci-archive:...` |
| Logs de la aplicación, del build y del despliegue | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (dentro del periodo de retención de tu plan) |
| Historial de despliegues, uso, dominios, miembros y roles, configuración de notificaciones, registro de auditoría | a través de la API, en JSON ([API](/docs/api)) |
| Registro de entregas y lista de supresión del correo de la aplicación | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Facturas | en PDF, en la página Facturación |

No son exportables, porque solo afectan al funcionamiento interno de la plataforma: los logs y las métricas internos de los
componentes propios de la plataforma, la configuración de nuestra infraestructura, nuestras reglas de detección de abusos y nuestro software. Las claves
privadas que firman el correo de tu aplicación se quedan con nosotros; el nuevo proveedor genera las suyas.

## Cambiar de proveedor o irte

Usa la opción de cambio de proveedor del formulario de baja (Facturación, Finalizar contratos aquí), o
`POST /v1/orgs/{org}/cancellations` con `switching`, o escribe a legal@figala.dev. Sirve para toda la suscripción o
para un solo proyecto.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Qué ocurre |
|---|---|
| `provider` | cambio a otro proveedor: primero corre el plazo de preaviso (el resto del ciclo pagado, como máximo dos meses, también con facturación anual) y después la transición que hayas elegido (0-30 días), a la tarifa habitual |
| `on_premises` | traslado a tu propia infraestructura: igual que `provider` |
| `erase` | irte sin cambiar de proveedor: el contrato termina al final del plazo de preaviso y los datos se borran justo después (se pueden restaurar bajo petición durante 7 días); con `keep_data: true`, en cambio, siguen descargables durante 76 días |

Durante el cambio:

- **El cambio se ha completado:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, o el botón de la página Facturación. El
  contrato termina entonces lo antes posible: al final del plazo de preaviso o, si este ya ha pasado, aproximadamente una hora después.
- **El cambio no se ha completado:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. El contrato continúa a la tarifa habitual hasta
  que envíes un nuevo aviso de cambio; no se detiene nada ni se borra nada. Escribe a support@figala.dev para contarnos dónde te has atascado.
- **Más tiempo:** `POST /v1/orgs/{org}/cancellations/{id}/transition` con `ends_at`. La transición se puede ampliar una vez, como máximo 12
  meses, o acortar hasta el final del plazo de preaviso; puedes hacerlo hasta una hora antes de que termine.
- Si no nos dices nada, el cambio se considera completado al final de la transición; te lo preguntamos por correo siete días antes.

Una vez terminado el contrato, te reembolsamos con una factura rectificativa lo que ya hayas pagado por el periodo posterior a esa fecha. Un proyecto que ha cambiado de proveedor
no vuelve al plan gratuito salvo que indiques `stay_free: true`; se detiene y sus datos se pueden exportar durante 76 días. Después,
los datos se borran; se pueden restaurar bajo petición durante 7 días más y luego se borran de forma definitiva, incluidas las copias de seguridad, y
te lo confirmamos por correo. Las facturas se conservan durante el tiempo que exige la ley.

## El procedimiento

1. **Prepara el destino.** Crea los servicios, las bases de datos y los buckets en la nueva plataforma; `figala.toml` enumera lo que necesitas.
2. **Haz una exportación de prueba.** Haz una exportación con antelación: `manifest.json` muestra el tamaño de cada parte y la exportación muestra cuánto ha tardado.
   Con eso puedes estimar el tiempo de la exportación final.
3. **Configura primero el correo.** El correo de la aplicación deja de funcionar cuando los registros de tu dominio ya no apuntan a nosotros: configura el nuevo remitente antes
   de trasladar el dominio.
4. **Detén las escrituras y haz la exportación final.** Una exportación es una instantánea: lo que tu aplicación escriba después no estará en ella. Pon la aplicación
   en modo mantenimiento o escálala a cero (`figala scale 0 --service <service>`) y vuelve a exportar.
5. **Restaura** con los comandos de la tabla anterior y copia el almacenamiento de archivos.
6. **Traslada los dominios.** Reduce el TTL del registro DNS un día antes; los resolvers pueden seguir usando la dirección antigua hasta que caduque el TTL antiguo.
7. **Avísanos** de que el cambio se ha completado.

## Estimar el tiempo

El tiempo depende sobre todo del tamaño de los datos dividido entre la velocidad del eslabón más lento: nuestra exportación, tu descarga y la
restauración en el destino. El `manifest.json` de la exportación indica el tamaño de cada parte, y una exportación de prueba te da la duración por
nuestra parte (`started_at` y `finished_at` de `GET /v1/exports/{id}`). El tiempo de restauración de Postgres depende de los índices; `pg_restore --jobs=<n>` restaura las tablas en paralelo. Si el
almacenamiento de archivos es grande, lo más rápido es copiar los objetos directamente desde el bucket con `rclone copy --transfers=<n>`.

## Eliminar un proyecto y restaurarlo

Eliminar un proyecto (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) detiene sus aplicaciones de inmediato y elimina
sus direcciones públicas, sus dominios propios, sus dominios de correo de la aplicación y sus credenciales SMTP. Sus volúmenes, bases de datos, almacenamiento
de archivos, variables, imágenes y copias de seguridad se conservan durante 7 días, y el proyecto se puede restaurar:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

El proyecto restaurado conserva los datos que tenía en el momento de eliminarlo, y sus aplicaciones vuelven a arrancar. Vuelve a añadir sus dominios propios
(`figala domains add <host>`; quedan reservados para tu organización durante 30 días), así como sus dominios de correo de la aplicación y sus credenciales
SMTP. Un proyecto de pago sigue siendo de pago si su periodo pagado no ha terminado; si ha terminado, vuelve al plan gratuito si cabe en sus límites, o
permanece detenido hasta que vuelvas a contratar un plan.

Pasados 7 días, el proyecto se elimina de forma definitiva, incluidas sus copias de seguridad. Para borrarlo de inmediato, sin esperar los 7 días:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`) o, si el proyecto ya está
eliminado, `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Su espacio de nombres, sus volúmenes y
sus bases de datos se borran en cuestión de minutos; su almacenamiento de archivos y sus copias de seguridad, en menos de una hora; sus imágenes, en menos de un día. Esto no se puede deshacer.

Un servicio eliminado también se puede restaurar durante 7 días, con su volumen y su dirección: `figala services deleted` y después
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Interfaces y estándares abiertos

| Interfaz | Especificación |
|---|---|
| API REST | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | el protocolo frontend/backend de PostgreSQL, clientes estándar y `pg_dump` |
| MariaDB | el protocolo cliente/servidor de MariaDB, clientes estándar |
| Almacenamiento de archivos | la API de Amazon S3 (el subconjunto compatible con Cloudflare R2) |
| Correo de la aplicación | SMTP (RFC 5321) con TLS |
| Imágenes de contenedor | las especificaciones OCI Image Format y OCI Distribution |
| Archivos de datos | JSON (RFC 8259), TOML 1.0, tar y gzip (RFC 1952), dotenv |

Todas son abiertas y gratuitas, para ti y para el proveedor al que te cambies.
