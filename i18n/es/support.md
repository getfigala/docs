---
description: Cómo obtener ayuda con Figala: la dirección de soporte, los tiempos de respuesta por plan, qué incluir en el mensaje y dónde informar de una caída del servicio, un abuso o una vulnerabilidad.
updated: 2026-12-23
source: support.md
source_hash: de441f828532afeb
translation: machine
---
# Soporte

Escribe a **support@figala.dev**, en inglés o en húngaro.

| Plan | Primera respuesta |
|---|---|
| Free | sin soporte personal: la documentación, los [códigos de error](errors.md) y tu agente |
| Pro, Studio, Agency | en el plazo de 1 día laborable |
| Business | en el plazo de 4 horas laborables, en primer lugar en la cola |

El horario laborable es de lunes a viernes, de 9:00 a 17:00, hora de Hungría (Europe/Budapest), excepto los festivos nacionales de Hungría.
Las preguntas sobre tu cuenta, una factura, una cancelación, un reembolso o tus datos personales se responden en todos los planes.

## Antes de escribir

- **Un despliegue ha fallado:** `figala deployments` muestra el motivo, y en [Códigos de error](errors.md) se indica el siguiente paso para cada uno.
  Tu agente puede leer el mismo motivo con la herramienta `explain_failure`.
- **Algo parece estar caído:** consulta [status.getfigala.com](https://status.getfigala.com). Funciona fuera de Figala, así que responde
  incluso cuando Figala no lo hace.

## Qué incluir en el mensaje

- el proyecto y el servicio, o la dirección de la aplicación;
- el ID del despliegue o el código de error, si lo hay;
- qué hiciste, qué esperabas y qué ocurrió, con la hora y tu zona horaria.

No envíes nunca contraseñas, tokens ni los valores de variables secretas. Nosotros no los pedimos.

## Otras direcciones

| Para | Dónde |
|---|---|
| Una vulnerabilidad | [Seguridad](security.md) |
| Phishing, malware o contenido ilegal en una aplicación que se ejecuta en Figala | el [formulario de denuncia](https://figala.dev/report) |
| Notificaciones legales | legal@figala.dev |
| Una reclamación sobre el tratamiento de tus datos | el [formulario de reclamación sobre privacidad](https://figala.dev/privacy-complaint) |
