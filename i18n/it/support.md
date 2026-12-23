---
description: Come ricevere assistenza per Figala: l'indirizzo del supporto, i tempi di risposta per piano, cosa scrivere nel messaggio e dove segnalare un'interruzione del servizio, un abuso o una vulnerabilità.
updated: 2026-12-23
source: support.md
source_hash: de441f828532afeb
translation: machine
---
# Supporto

Scrivi a **support@figala.dev**, in inglese o in ungherese.

| Piano | Prima risposta |
|---|---|
| Free | nessun supporto personale: la documentazione, i [codici di errore](errors.md) e il tuo agente |
| Pro, Studio, Agency | entro 1 giorno lavorativo |
| Business | entro 4 ore lavorative, con priorità nella coda |

L'orario lavorativo va dal lunedì al venerdì, dalle 9:00 alle 17:00, ora ungherese (Europe/Budapest), esclusi i giorni festivi ungheresi.
Alle domande sul tuo account, su una fattura, una disdetta, un rimborso o i tuoi dati personali rispondiamo con qualsiasi piano.

## Prima di scrivere

- **Un deployment non è riuscito:** `figala deployments` mostra il motivo e [Codici di errore](errors.md) elenca il passo successivo per ciascuno.
  Il tuo agente può leggere lo stesso motivo con lo strumento `explain_failure`.
- **Qualcosa sembra non funzionare:** controlla [status.getfigala.com](https://status.getfigala.com). È ospitato al di fuori di Figala, quindi risponde
  anche quando Figala non risponde.

## Cosa scrivere nel messaggio

- il progetto e il servizio, oppure l'indirizzo dell'app;
- l'ID del deployment o il codice di errore, se presente;
- che cosa hai fatto, che cosa ti aspettavi e che cosa è successo, con l'ora e il tuo fuso orario.

Non inviare mai password, token o i valori delle variabili segrete. Noi non li chiediamo.

## Altri indirizzi

| Per | Dove |
|---|---|
| Una vulnerabilità | [Sicurezza](security.md) |
| Phishing, malware o contenuti illegali in un'app ospitata su Figala | il [modulo di segnalazione](https://figala.dev/report) |
| Comunicazioni legali | legal@figala.dev |
| Un reclamo sul trattamento dei tuoi dati | il [modulo di reclamo sulla privacy](https://figala.dev/privacy-complaint) |
