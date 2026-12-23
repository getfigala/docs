---
description: Un SaaS pequeño (web, worker, tarea cron cada hora, Postgres con restauración a un momento concreto, archivos y 2,000 correos) con su precio en siete plataformas de alojamiento, partida por partida, y los planes de Postgres más baratos con restauración a un momento concreto.
nav: Cuánto cuesta un SaaS pequeño
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Cuánto cuesta alojar un SaaS pequeño

**Respuesta corta.** Para un servicio web, un worker, una tarea cron cada hora, Postgres con restauración a un momento concreto, algunos archivos y 2,000
correos al mes, calculamos 12 € en Figala Pro, 15 € en tu propio servidor con Coolify, de 20 a 31 € en Railway, 43 € en Fly.io, 48 €
en Render, 60 € en Heroku y de 75 a 143 € en Vercel con Neon. La base de datos con restauración suele ser la partida más grande. El correo está
incluido en Figala y se paga aparte en las demás.

Esta página la escribe Figala. El cálculo usa las listas de precios públicas de los proveedores, consultadas el 22 de diciembre de 2026 y enumeradas
en [Fuentes](sources.md#what-a-small-saas-costs). Las volvemos a consultar cada mes.

## La carga de trabajo

| Parte | Tamaño |
|---|---|
| Servicio web, siempre activo | 0.5 vCPU, 512 MB |
| Worker, siempre activo | 0.25 vCPU, 256 MB |
| Tarea cron | un minuto cada hora |
| Postgres | 2 GB, copias de seguridad diarias y restauración a un momento concreto |
| Archivos | 5 GB |
| Tráfico | 50 GB de salida |
| Correo | 2,000 mensajes |
| Equipo | dos personas |
| Región | en la UE |

## La factura, al mes, sin IVA

| Plataforma | Total | En la moneda del proveedor | La partida más grande | Ventana de restauración | Correo |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | el plan; incluye todo | cualquier segundo de 14 días | incluido, 2,500 |
| **Coolify Cloud** con un servidor de Hetzner | **14.67 €** | $5 + 9.99 € | el servidor; las actualizaciones, las copias de seguridad y las incidencias corren de tu cuenta | solo volcados programados | aparte |
| **Railway** Pro | **de 20.02 a 31.38 €** | de $21.40 a $33.54 | web y base de datos; depende de lo ocupado que esté el procesador | unas 4 semanas | aparte |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, con una máquina en espera | 10 días | aparte |
| **Render** Pro | **47.94 €** | $51.25 | el espacio de trabajo para dos personas, $25 | 7 días | aparte |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | hasta 4 días | aparte |
| **Vercel** Pro con Neon | **de 75.20 a 142.95 €** | de $80.39 a $152.81 | dos puestos y el tiempo de procesador | 7 días | aparte |

Conversión al tipo de cambio del Banco Central Europeo del 22 de diciembre de 2026: 1 € = $1.069. Correo **aparte** significa un segundo proveedor:
Resend, por ejemplo, es gratis hasta 100 correos al día y cuesta $20 al mes por encima de esa cantidad.

Cada partida, con el supuesto en el que se basa, está en nuestras páginas de comparación: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) y
[Coolify](https://figala.dev/compare/coolify). También muestran un proyecto personal y una agencia con diez sitios web, y en qué casos la otra
plataforma sale mejor.

## Cómo puede bajar el total

- **Sin restauración a un momento concreto.** Solo con copias de seguridad diarias, Heroku cuesta $23.12, y Fly.io mucho menos con un Postgres que administras
  tú en una máquina. En ese caso puedes perder hasta un día de datos.
- **En solitario.** El espacio de trabajo de Render para una persona no tiene cuota mensual: el total es entonces de unos $29, con menos tráfico incluido y
  una ventana de restauración de 3 días.
- **En tu propio servidor.** El servidor es barato; el precio es tu tiempo. Cuenta las actualizaciones, la copia de seguridad que tienes que probar y
  quién está despierto cuando se llena el disco.
- **En un plan gratuito.** Para una prueba o un proyecto secundario. El de Figala tiene un servicio web, una tarea cron y un Postgres con copias de seguridad
  diarias por 0 €, pero sin worker independiente ni dominio propio, y la aplicación se suspende cuando nadie la visita.

## Cómo puede subir el total

- **Tráfico.** 50 GB es poco. Las plataformas de pago por uso y las que incluyen una cantidad fija facturan cada GB por encima de ella. Consulta
  [Alojamiento de aplicaciones a precio fijo](fixed-price-app-hosting.md).
- **Más memoria.** En los planes fijos pasas a uno mayor; en los de pago por uso, la factura sigue a la memoria.
- **Un segundo entorno.** Una copia de staging duplica la web, el worker y la base de datos en la mayoría de las plataformas.
- **Personas.** Algunas plataformas cobran por puesto.

## Postgres con restauración a un momento concreto: los planes más pequeños

Una copia de seguridad diaria te devuelve la noche anterior. La restauración a un momento concreto te devuelve el minuto anterior al `DELETE` equivocado. Estos son los
planes más pequeños en los que la encontramos documentada:

| Base de datos | Plan más pequeño que la incluye | Precio al mes | Hasta cuándo se remonta |
|---|---|---|---|
| **Neon** | Free | $0 | 6 horas |
| **Nodion** | 256 MB con la opción de copias de seguridad | 1.80 € | 7 días |
| **PlanetScale Postgres** | PS-5, un nodo | $5 | 2 días |
| **Render** | 256 MB en un espacio de trabajo Hobby | $6 | 3 días |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 días |
| **Crunchy Bridge** | Hobby-0 | $9 más almacenamiento | 10 días |
| **UpCloud** | Developer, 1 GB | 9 € | 3 días |
| **Figala** Pro | 512 MB, en el plan junto con la aplicación | 12 € | 14 días |
| **DigitalOcean** | un nodo, 1 GB | $15 | 7 días |
| **Sliplane** | PG Starter | 19 € | 7 días |
| **Ubicloud** | hobby-1 | $19.54 | 7 días |
| **Fly.io** | Managed Postgres Basic | $38 más almacenamiento | 10 días |
| **Heroku** | Standard-0 | $50 | hasta 4 días |
| **Aiven** | Startup | $75 | 2 días |
| **Supabase** | Pro con el complemento | $125 | 7 días |

Railway conserva unas cuatro semanas sin una tarifa aparte, pero factura el almacenamiento que ocupa; está desactivada de forma predeterminada. Hostim.dev indica
que no la ofrece. Sobre Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio y Ploi Cloud no encontramos nada al respecto en su
documentación.

Haz tres preguntas más: si la restauración se hace **junto a** la base de datos en funcionamiento o encima de ella, cuánto tarda y si
alguien la ha probado. En Figala se hace en una base de datos nueva junto a la antigua; comparas las dos y después cambias. Una vez al mes
restauramos la copia de seguridad de cada Postgres de pago en un clúster temporal y contamos sus tablas y filas, y el resultado aparece en la
página de la base de datos. [Bases de datos](../databases.md)

## Preguntas

### ¿Por qué es tan cara la base de datos?

Un Postgres gestionado es una máquina propia, a menudo con otra en espera, y alguien se ocupa de las copias de seguridad. En Figala Pro, la
base de datos tiene 512 MB de memoria y ninguna réplica en espera; la réplica en espera en una segunda máquina viene con Business, 49 €.

### ¿Bastan 12 € cuando la aplicación crece?

Pro tiene 1 GB de memoria y 2 vCPU para la aplicación, 5 GB de base de datos y 500 GB de tráfico. Por encima de eso, el siguiente paso es Business
o un complemento. La aplicación no genera una factura por sí sola: alcanza un límite, recibes un aviso y decides tú.

### ¿Puedo comprobar las cifras?

Sí. Las [fuentes](sources.md#what-a-small-saas-costs) son públicas y los supuestos están en las páginas de comparación. Si encuentras un error, escribe a support@figala.dev y lo
corregimos.
