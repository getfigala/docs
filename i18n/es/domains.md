---
description: Conecta tu propio dominio a una aplicación de Figala: los registros DNS, cómo configurarlos en tu proveedor de DNS, el dominio raíz (apex), cómo mover un dominio en producción sin interrupciones y los pasos para cada proveedor de DNS (Cloudflare, INWX, Rackhost y otros).
nav: Dominios propios
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Dominios propios

Cada aplicación tiene una dirección bajo `figala.app`. Para servirla en tu propio dominio, añade el dominio y configura dos registros en tu
proveedor de DNS. Figala emite el certificado y lo renueva; tu zona DNS la gestionas tú, nosotros solo te decimos qué
configurar.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

La salida indica el nombre de tu proveedor de DNS y enlaza a su página de DNS. Con MCP: `add_domain` y después `domain_status`. En `figala.toml`: `domains = ["www.example.com"]` en el servicio.

## Los registros

| Tipo | Nombre | Valor | Por qué |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (de la salida) | demuestra que el dominio es tuyo |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (el destino del proyecto, de la salida) | envía el tráfico a Figala |

Figala comprueba los registros cada minuto con tres resolutores públicos y, después, con menos frecuencia. Cuando ambos son correctos, se
emite el certificado y el dominio pasa a estar en producción; con un proveedor de DNS que publica rápido, pasaron 3 minutos desde el
CNAME hasta HTTPS (2026-11-06). Si algo está mal, `figala domains status` indica qué registro es y qué muestra el DNS
en su lugar.

- Elimina cualquier registro `A` o `AAAA` antiguo con el mismo nombre. Si hay un registro `CAA`, debe permitir uno de estos: `letsencrypt.org`,
  `pki.goog`, `ssl.com` o `digicert.com`; de lo contrario, no se puede emitir ningún certificado, y el estado lo indica.
- Un registro TXT `_acme-challenge` que haya quedado de un alojamiento anterior puede bloquear el certificado; elimínalo.
- Los registros de correo (MX, SPF, DKIM, DMARC) no se tocan.

## Configurar los registros en tu proveedor

Figala consulta los servidores de nombres del dominio y reconoce 35 proveedores de DNS a partir de ellos. La página del dominio en el panel,
`figala domains add` y `add_domain` proporcionan entonces:

- el nombre del proveedor y un enlace a la página donde sus clientes editan los registros DNS;
- los nombres de los registros tal como los piden los editores de DNS, sin el dominio (`www` y `_figala.www`; `@` es el propio
  dominio);
- las particularidades de ese proveedor, por ejemplo, que necesita un punto al final del valor de un `CNAME`.

### Con un clic

[Domain Connect](https://www.domainconnect.org/) es un estándar abierto compatible con Cloudflare, GoDaddy, IONOS, Vercel y otros
proveedores. Cuando el proveedor ha aprobado la plantilla de Figala, un botón te lleva a la página del propio proveedor. Allí
inicias sesión, ves los registros y los apruebas. Figala nunca ve tu contraseña, no obtiene acceso a tu zona DNS y
no puede cambiar nada en ella más adelante. El enlace está firmado, y el proveedor comprueba la firma con la clave pública que está en el
DNS de la propia Figala.

> [!NOTE]
> Las plantillas de Figala están listas y todavía no están activas en ningún proveedor (24 de diciembre de 2026): cada proveedor las revisa primero.
> Hasta que un proveedor las tenga, aparecen en su lugar el enlace a su página de DNS y los registros. Figala consulta al proveedor cada vez,
> así que el botón aparece por sí solo en cuanto la plantilla está activa allí.

La opción de un clic es para subdominios, incluido `www`. El dominio raíz (apex) y un traslado con `--migration` necesitan los pasos siguientes.

## El dominio raíz (apex) (example.com)

La raíz de una zona no puede tener un CNAME, así que el dominio raíz (apex) depende de lo que ofrezca tu proveedor de DNS. Figala reconoce el
proveedor a partir de los servidores de nombres y proporciona los registros correspondientes.

| Tu proveedor de DNS | Registros |
|---|---|
| tiene ALIAS o CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (o un `CNAME` con flattening) al mismo destino, el TXT `_figala` y un TXT más que proporciona la salida |
| no lo tiene | dos registros `A` a las direcciones del edge de Figala: el modo `redirect` envía `example.com` a `www.example.com`, el modo `serve` sirve la aplicación en él |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Los modos con registros `A` todavía no están disponibles. Hasta que lo estén, usa `www.example.com` como dirección principal o mueve el
> DNS del dominio a un proveedor con ALIAS (sirve una cuenta gratuita de Cloudflare); los registros de correo se quedan como están.

## Mover un dominio en producción sin interrupciones

Si el dominio sirve ahora un sitio en otro lugar, añádelo con `--migration`. Figala proporciona primero los registros TXT y emite el
certificado antes de que hagas el cambio; el CNAME (o ALIAS) lo cambias al final, y el nuevo alojamiento responde con un certificado válido
desde la primera petición.

```bash
figala domains add www.example.com --migration
```

## Por proveedor de DNS

### Cloudflare

- El `CNAME` puede pasar por el proxy (nube naranja). En ese caso, tu propia zona de Cloudflare queda delante del edge de Figala, y algunos
  ajustes de tu zona (caché, reglas) se aplican antes que los nuestros.
- El dominio raíz (apex) funciona con CNAME flattening: añade `example.com` como `CNAME`.
- Medido el 2026-11-06 (una cuenta): en producción con HTTPS en 150 segundos.

### INWX

- El dominio raíz (apex) usa un registro `ALIAS`, junto con el registro TXT adicional que indica la salida; sin ese TXT, el
  dominio no llegó a estar en producción; con él, lo estuvo en menos de 2 minutos (2026-11-06).
- Los registros MX y SPF del dominio raíz (apex) se mantienen junto al ALIAS.
- La "redirección de URL" de INWX solo responde en `http`: `https://example.com` no se abriría, por lo que Figala no la usa.

### Rackhost

- Servidores de nombres `ns1-4.dns24.hu`. Añade el `CNAME` y el `TXT` de un subdominio en el editor de DNS; medido el
  2026-11-06: en producción con HTTPS en 373 segundos.
- El dominio raíz (apex): Rackhost no tiene ALIAS, así que usa `www` o mueve el DNS (consulta la nota anterior).

### Otros proveedores

El `CNAME` y el `TXT` funcionan con todos los proveedores. La mayoría de los editores piden el nombre sin el dominio (`www` y
`_figala.www`), y la salida lo proporciona así; `figala domains status` muestra lo que responde el DNS, para que puedas ver si
el registro ha quedado en el nombre correcto.

## Límites

- Los dominios propios se incluyen en los planes de pago: Pro 1 (más con el complemento de +1 dominio), Business 5; el plan gratuito no incluye ninguno,
  su aplicación está en `<name>.figala.app`. Un dominio cuenta como uno solo junto con su `www` y sus demás subdominios.
- Un dominio pertenece a un solo proyecto. Tras eliminarlo, queda reservado durante 30 días para tu organización, para que nadie más pueda
  reclamarlo mientras tanto.
- No es posible añadir un dominio durante un despliegue antes de iniciar sesión: reclama primero la aplicación ([Desplegar antes de iniciar sesión](claim.md)).
