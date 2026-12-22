---
description: Conecta tu propio dominio a una aplicación de Figala: los registros DNS, el dominio raíz (apex), cómo trasladar un dominio en producción sin interrupciones y los pasos para cada proveedor de DNS (Cloudflare, INWX, Rackhost y otros).
nav: Dominios propios
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Dominios propios

Cada aplicación tiene una dirección bajo `figala.app`. Para servirla en tu propio dominio, añade el dominio y configura dos registros en tu
proveedor de DNS. Figala emite el certificado y lo renueva. Tú gestionas tu zona DNS y nosotros solo te indicamos qué
configurar.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Con MCP: `add_domain` y después `domain_status`. En `figala.toml`: `domains = ["www.example.com"]` en el servicio.

## Los registros

| Tipo | Nombre | Valor | Para qué |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (de la salida) | demuestra que el dominio es tuyo |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (el destino del proyecto, de la salida) | envía el tráfico a Figala |

Figala comprueba los registros cada minuto con tres resolvedores públicos y, después, con menos frecuencia. Cuando ambos son correctos, se
emite el certificado y el dominio pasa a estar en producción. Con un proveedor de DNS que publica rápido, pasaron 3 minutos desde el
CNAME hasta HTTPS (2026-11-06). Si algo está mal, `figala domains status` indica qué registro falla y qué muestra DNS
en su lugar.

- Elimina cualquier registro `A` o `AAAA` antiguo con el mismo nombre. Un registro `CAA` debe permitir uno de estos: `letsencrypt.org`,
  `pki.goog`, `ssl.com` o `digicert.com`. Si no, no se puede emitir ningún certificado, y el estado lo indica.
- Un registro TXT `_acme-challenge` que haya quedado de un alojamiento anterior puede bloquear el certificado; elimínalo.
- Los registros de correo (MX, SPF, DKIM, DMARC) no se tocan.

## El dominio raíz (example.com)

La raíz de una zona no puede tener un CNAME, así que el dominio raíz (apex) depende de lo que ofrezca tu proveedor de DNS. Figala reconoce el
proveedor por los servidores de nombres y te da los registros correspondientes.

| Tu proveedor de DNS | Registros |
|---|---|
| tiene ALIAS o aplanamiento de CNAME (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (o un `CNAME` aplanado) al mismo destino, el TXT `_figala` y otro TXT más que indica la salida |
| no los tiene | dos registros `A` a las direcciones del edge de Figala: el modo `redirect` envía `example.com` a `www.example.com` y el modo `serve` sirve la aplicación en él |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Los modos con registros `A` aún no están disponibles. Hasta que lo estén, usa `www.example.com` como dirección principal o traslada el
> DNS del dominio a un proveedor con ALIAS (sirve una cuenta gratuita de Cloudflare). Los registros de correo se quedan como están.

## Trasladar un dominio en producción sin interrupciones

Si el dominio sirve ahora un sitio en otro lugar, añádelo con `--migration`. Figala te da primero los registros TXT y emite el
certificado antes del cambio. Tú cambias el CNAME (o el ALIAS) al final, y el nuevo alojamiento responde con un certificado válido
desde la primera petición.

```bash
figala domains add www.example.com --migration
```

## Por proveedor de DNS

### Cloudflare

- El `CNAME` puede pasar por el proxy (nube naranja). En ese caso, tu propia zona de Cloudflare se sitúa delante del edge de Figala, y algunos
  ajustes de tu zona (caché, reglas) se aplican antes que los nuestros.
- El dominio raíz funciona con aplanamiento de CNAME: añade `example.com` como `CNAME`.
- Medido el 2026-11-06 (una cuenta): en producción con HTTPS en 150 segundos.

### INWX

- El dominio raíz usa un registro `ALIAS`, junto con el registro TXT adicional que indica la salida. Sin ese TXT el
  dominio no pasó a producción; con él, lo hizo en menos de 2 minutos (2026-11-06).
- Los registros MX y SPF del dominio raíz se mantienen junto al ALIAS.
- La "redirección de URL" de INWX solo responde en `http`: `https://example.com` no se abriría, así que Figala no la usa.

### Rackhost

- Servidores de nombres `ns1-4.dns24.hu`. Añade el `CNAME` y el `TXT` de un subdominio en el editor de DNS. Medido el
  2026-11-06: en producción con HTTPS en 373 segundos.
- El dominio raíz: Rackhost no tiene ALIAS, así que usa `www` o traslada el DNS (consulta la nota anterior).

### Otros proveedores

El `CNAME` y el `TXT` funcionan con cualquier proveedor. Algunos editores quieren el nombre sin el dominio (`www` y
`_figala.www`). `figala domains status` muestra lo que responde DNS, así que puedes ver si el registro ha quedado en el
nombre correcto.

## Límites

- Los dominios propios vienen con un plan de pago: Pro 1 (más con el complemento +1 dominio), Business 5. El plan gratuito no tiene ninguno;
  su aplicación está en `<name>.figala.app`. Un dominio, con su `www` y sus demás subdominios, cuenta como uno.
- Un dominio pertenece a un solo proyecto. Tras eliminarlo, se reserva durante 30 días para tu organización, para que nadie más pueda
  reclamarlo mientras tanto.
- No se puede añadir un dominio durante un despliegue antes de iniciar sesión: primero reclama la aplicación ([Desplegar antes de iniciar sesión](claim.md)).
