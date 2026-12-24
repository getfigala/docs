---
description: Trece plataformas de alojamiento de aplicaciones que funcionan en Europa, comparadas por la empresa que está detrás, el propietario de los servidores, las copias de seguridad de Postgres, las tareas en segundo plano y el precio de entrada con una base de datos.
nav: Alojamiento europeo de aplicaciones
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Comparativa de plataformas europeas de alojamiento de aplicaciones

**Respuesta breve.** Para una aplicación con una base de datos que tiene que permanecer en la UE, mira Scalingo y Clever Cloud (Francia), Sliplane
y Nodion (Alemania), Upsun y Scaleway (Francia), Zerops (República Checa) y Figala (una empresa británica con servidores en
Alemania). Si los servidores no deben pertenecer a una empresa estadounidense, comprueba primero Scalingo, Clever Cloud en París, Sliplane y
Hostim.dev, y pídeles la lista completa de subencargados del tratamiento. La plataforma compartida de Northflank funciona sobre Google Cloud y
Azure, y Figala usa Cloudflare, una empresa estadounidense, en el edge de la red.

Esta página está escrita por Figala. Los datos sobre las demás proceden de sus propias páginas, consultadas el 23 de diciembre de 2026 y enumeradas
en [Fuentes](sources.md#european-app-hosting). "No documentado" significa que no encontramos ninguna afirmación al respecto, no significa "no".

## Quién la gestiona y en los servidores de quién

| Plataforma | Empresa | Dónde se ejecutan tu aplicación y tu base de datos | De quién son los servidores | Acuerdo de tratamiento de datos |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Reino Unido | Núremberg, Alemania | netcup (Alemania); Cloudflare (EE. UU.) en el edge de la red y para almacenar archivos y copias de seguridad en su jurisdicción de la UE | [público](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Francia | Francia | 3DS Outscale (Francia) | público |
| **Clever Cloud** | Clever Cloud SAS, Francia | París y otras regiones, también fuera de Europa | propios en París; en el resto, OVHcloud, Scaleway, Ionos y otros | público |
| **Sliplane** | Sliplane GmbH, Alemania | Alemania, Finlandia, también EE. UU. y Singapur | Hetzner en Europa | público |
| **Nodion** | Nodion GmbH, Alemania | Fráncfort, también EE. UU. y Singapur | Leaseweb | en el panel de control |
| **Hostim.dev** | HOSTIM.DEV UG, Alemania | Falkenstein, Alemania | Hetzner | público |
| **Pethost** | un empresario individual registrado en Polonia | en la UE, no se indica el lugar | se indica bajo petición | no documentado |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Francia | París, Ámsterdam, Varsovia, Milán | propios | público |
| **Upsun** | Platform.sh SAS, Francia | se elige por proyecto | AWS, Google Cloud, Azure, IBM Cloud u OVHcloud | público |
| **Northflank** | Northflank Ltd, Reino Unido | varias regiones europeas | Google Cloud; Azure para el plan gratuito; es posible usar tu propia cuenta en la nube | no documentado |
| **Zerops** | Zerops s.r.o., República Checa | Praga, también EE. UU. | vshosting en Praga | público |
| **Ploi Cloud** | Ploi Cloud B.V., Países Bajos | Ámsterdam, Fráncfort, Londres, también EE. UU. | UpCloud (Finlandia) | no comprobado |
| **Deploio** | Nine Internet Solutions AG, Suiza | Suiza | propios | no comprobado |

## Base de datos, tareas, correo y precio

El precio corresponde a una aplicación que nunca se suspende, con entre 512 MB y 1 GB de memoria, y al Postgres gestionado más pequeño que no sea una base de datos
gratuita de prueba, al mes, sin IVA. Salvo en Figala, Pethost y las filas con un único precio, es nuestra propia suma de los precios publicados.

| Plataforma | Copias de seguridad de Postgres | Worker y cron | Correo desde la aplicación | Aplicación y Postgres |
|---|---|---|---|---|
| **Figala** Pro | a cualquier segundo de los últimos 14 días, incluidas | sí, ambos | 2,500 al mes incluidos | 12 €, con un dominio propio |
| **Scalingo** | diarias, y a un momento concreto (7 días en Starter), incluidas | sí; los contenedores del planificador se facturan | no incluido | 21.60 € |
| **Clever Cloud** | diarias, se conservan 7 días; a un momento concreto a través de soporte | sí; sin workers en aplicaciones Docker | complemento de pago (MailPace) | unos 10.90 € |
| **Sliplane** | a un momento concreto, 7 días, incluidas | workers como servicios; cron no documentado | no documentado | 28 € |
| **Nodion** | opcionales, 20% del precio de la base de datos por 7 días | sí, ambos | su propio servicio de retransmisión, 0.00025 € por mensaje | 5 €, según uso; 5.60 € con copias de seguridad de 7 días |
| **Hostim.dev** | diarias, se conservan 7 días; sin restauración a un momento concreto | sí | no incluido | 3.50 € |
| **Pethost** | cada noche, se conservan 14 días | cualquier cosa en Docker; cron de la plataforma no documentado | no incluido | 9.99 € por una máquina que comparten aplicaciones y bases de datos |
| **Scaleway** | diarias, se conservan 7 días | activadores cron | producto aparte, 300 al mes gratis | unos 26.60 € más almacenamiento |
| **Upsun** | diarias, se conservan 2 días de forma predeterminada | sí, ambos | incluido, a través de SendGrid | desde 9 € por proyecto más los recursos |
| **Northflank** | programación por horas, diaria o semanal | sí, ambos | no documentado | unos $25 |
| **Zerops** | diarias, semanales y mensuales | cron incluido | solo el puerto 587 | según uso; $3.60 por 1 GB de memoria y una CPU compartida |
| **Ploi Cloud** | automatizadas, retención no documentada | un worker es una aplicación de pago aparte | no comprobado | 30.66 € |
| **Deploio** | diarias | sí, ambos | no comprobado | 23 CHF |

Los precios de entrada ocultan diferencias. Sliplane también te permite ejecutar tu propio contenedor de Postgres en el servidor que pagas, sin
coste adicional y sin copias de seguridad gestionadas. Hostim.dev y Nodion son las más baratas para una sola aplicación pequeña; Pethost, para muchas pequeñas.

## Qué puede significar "en la UE"

Hay tres preguntas distintas, y una plataforma puede responder a cada una de forma diferente:

1. **¿Dónde se almacenan los datos?** La región de la aplicación, de la base de datos y de las copias de seguridad. Todas las plataformas anteriores tienen una ubicación en
   Europa; en algunas tienes que elegirla al crear el proyecto.
2. **¿Qué empresa los trata?** Una empresa de fuera de la UE necesita una base jurídica para la transferencia. La UE tiene decisiones de
   adecuación para el Reino Unido y Suiza.
3. **¿Quién es el propietario de la infraestructura que hay debajo?** Un propietario estadounidense puede recibir una orden de una autoridad estadounidense aunque el
   servidor esté en Fráncfort. Si eso importa o no es decisión tuya, o de tu cliente.

Para tu documentación del RGPD necesitas el acuerdo de tratamiento de datos y la lista de subencargados del tratamiento. Los de Figala son públicos:
[acuerdo](https://figala.dev/legal/dpa), [subencargados del tratamiento](https://figala.dev/legal/subprocessors).

## Cuándo elegir cada una

- **Ninguna empresa estadounidense en el recorrido de tus datos:** pregunta a Scalingo, o a Clever Cloud por su región de París. Figala no encaja:
  Cloudflare está delante de las aplicaciones y almacena las copias de seguridad.
- **Un entorno certificado para el sector público francés:** Scalingo tiene una región SecNumCloud bajo petición.
- **El precio más bajo para una sola aplicación pequeña:** Hostim.dev o Nodion.
- **Muchos proyectos pequeños por un solo precio:** Pethost, un servidor de Sliplane o los planes Studio y Agency de Figala.
- **Un precio fijo que incluya base de datos, restauración, correo y dominio, operado por tu agente de IA:** Figala.
- **Varias regiones, o una región fuera de Europa:** Clever Cloud, Northflank o Upsun.

## Preguntas

### ¿Es Figala una empresa de la UE?

No. Figala Tech Ltd está registrada en el Reino Unido. Las aplicaciones, las bases de datos y los builds se ejecutan en Núremberg, Alemania, y las
copias de seguridad se almacenan en la UE.

### ¿Cuál tiene un plan gratuito?

Figala tiene uno sin límite de tiempo y sin tarjeta; la aplicación se suspende cuando nadie la visita. Northflank tiene un sandbox gratuito
que pide una tarjeta. Scalingo tiene una prueba de 30 días, Upsun de 15 días, Hostim.dev y Ploi Cloud de 5 días.

### ¿Cómo migro desde Heroku, Render, Railway o Vercel?

[Migrar desde otra plataforma](../migrate.md) contiene los pasos, y el [conversor de Docker Compose](../docker-compose.md)
escribe la configuración a partir de tu archivo.
