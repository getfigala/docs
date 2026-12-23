---
description: Alojamiento de aplicaciones con un precio mensual fijo en lugar de facturación por uso: qué incluye el precio, qué ocurre por encima del límite y qué precios «fijos» siguen teniendo una tarifa por tráfico.
nav: Alojamiento de aplicaciones a precio fijo
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Alojamiento de aplicaciones con un precio mensual fijo

**Respuesta breve.** Figala, Pethost, Sliplane y Hostim.dev venden alojamiento de aplicaciones a un precio que no crece con el tráfico. Render
y DigitalOcean App Platform tienen precios fijos por instancia con una tarifa por el tráfico que supera una cantidad incluida, así que su factura puede crecer.
Railway, Vercel, Fly.io, Northflank y Upsun facturan lo que usas. Con un precio fijo, la pregunta que hay que hacer es: ¿qué ocurre al
llegar al límite?

Esta página la escribe Figala. Los datos sobre los demás proceden de sus propias páginas, consultadas el 23 de diciembre de 2026 y enumeradas
en [Fuentes](sources.md#fixed-price-app-hosting). Los precios son mensuales, sin IVA.

## Precios que no crecen

| Plataforma | Precio | Qué obtienes | Base de datos | Al llegar al límite |
|---|---|---|---|---|
| **Figala** Pro | 12 € por proyecto | hasta 3 servicios en 1 GB de memoria y 2 vCPU, un dominio propio, 2,500 correos, 25 GB de archivos, 500 GB de tráfico | Postgres, MariaDB o Valkey incluidos, Postgres con restauración a cualquier segundo de un periodo de 14 días | la aplicación se ralentiza o se reinicia; recibes un aviso al 80%; sin tarifa por exceso |
| **Figala** Studio | 39 € | lo mismo para varios proyectos que comparten los mismos recursos, 4 con dominio propio | incluida | lo mismo |
| **Pethost** Starter | 9.99 € | una máquina con 2 vCPU, 3 GB de memoria y 30 GB de disco, para tantos proyectos como quepan | en la misma máquina | por encima de una media diaria de 100 Mbit/s, la máquina se ralentiza a 100 Mbit/s; sin factura adicional |
| **Sliplane** servidor Starter | 9 € | 1 vCPU, 1 GB de memoria, 20 GB de disco, cualquier número de servicios | tu propio contenedor; Postgres gestionado desde 19 € | sin tope estricto de tráfico; menos de 1 TB está «claramente bien», el exceso continuado se habla contigo |
| **Hostim.dev** | desde 2.50 € por aplicación | 1 vCPU, 1 GB de memoria | Postgres con 256 MB por 0 €, 1 GB por 1 € | el tráfico no se mide; las condiciones permiten la suspensión por uso excesivo, sin indicar una cifra |
| **Coolify Cloud** | $5 por dos servidores | el panel de control; los servidores los pones tú | en tu servidor | las reglas de tu propio servidor |

## Precio fijo, con una tarifa por encima de una cantidad incluida

| Plataforma | Precio | Tráfico incluido | Por encima |
|---|---|---|---|
| **Render** | $7 por una aplicación con 512 MB; Postgres desde $6 | 5 GB en Hobby, 25 GB en Pro | $0.15 por GB |
| **DigitalOcean App Platform** | $5 por una aplicación con 512 MiB; una base de datos de desarrollo por $7, una gestionada desde $15 | 50 GiB | $0.02 por GiB |
| **Dokploy Cloud** Hobby | $19.99 con un servidor | 2 TB | $0.03 por GB |

**Heroku** está entre ambos grupos: un dyno Basic cuesta $7 y un Postgres Essential-0, $5, y el tráfico tiene un límite flexible de 2 TB
por aplicación; no hemos encontrado ninguna tarifa por GB. **Hostinger** ofrece aplicaciones web desde $3.99 al mes si pagas 48 meses por adelantado, con renovación a
$16.99; la base de datos es MySQL.

## Las tres preguntas

1. **¿Puede la factura crecer por sí sola?** El tráfico, los minutos de build, el almacenamiento y los correos son los conceptos habituales. En Figala ninguno
   de ellos puede hacerla crecer: un plan mayor o un complemento es siempre decisión tuya, en el proceso de pago.
2. **¿Qué hace la aplicación al llegar al límite?** Puede ralentizarse, reiniciarse, responder con errores o quedar suspendida. Conviene saber cuál de estas cosas
   ocurrirá antes del día de mucha actividad.
3. **¿Qué queda fuera del precio?** Suma la base de datos, sus copias de seguridad, un segundo servicio, el correo y el dominio propio, y
   compara ese total. [Cuánto cuesta alojar un SaaS pequeño](small-saas-hosting-cost.md) lo hace para una carga de trabajo concreta.

## Precio fijo y agentes de IA

Un agente que trabaja en tu aplicación despliega a menudo y puede iniciar servicios por su cuenta. Con la facturación por uso, cada paso cuesta
algo, y lo ves más tarde. Con un precio fijo, el agente puede llegar a un límite, no a una factura mayor. En Figala, ninguna herramienta del
agente puede pagar ni cambiar el plan: te da el enlace de pago y tú decides.

## Cuándo es mejor la facturación por uso

- **Tu aplicación se ejecuta unos minutos al día:** pagas por minutos. El plan gratuito de Figala es otra respuesta: la aplicación se suspende cuando nadie
  la visita y no cuesta nada.
- **Tu carga tiene picos altos:** las plataformas con facturación por uso añaden máquinas por sí solas. En un plan fijo compras la memoria necesaria para el
  pico.
- **Necesitas más de una región.** Figala tiene una.

## Preguntas

### ¿Limita Figala la velocidad del tráfico?

No. En un plan de pago, el tráfico mensual es orientativo: recibes un aviso al 80% y, si lo superas de forma permanente, nos ponemos en contacto contigo y
te proponemos un plan adecuado. No hay ningún cargo adicional ni ralentización automática. En el plan gratuito es un límite estricto de 10 GB: por encima
de él, la aplicación muestra una página de aviso hasta final de mes.

### ¿El precio es por aplicación o por cuenta?

En Free, Pro y Business es por proyecto: web, worker, tarea cron, base de datos, archivos y correo juntos. Studio y Agency tienen
un precio único para toda la organización.

### ¿Está incluido el IVA?

No. Todos los precios de esta página son netos. Una empresa de la UE con un número de IVA válido paga el precio neto en Figala; a un
particular, el proceso de pago le muestra el total con IVA antes del pedido.
