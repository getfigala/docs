---
description: "Figala Sites è WordPress che il tuo agente AI crea e gestisce: avviare un sito, lo strumento WordPress, i plugin, la cache edge, l'e-mail, i backup e l'annullamento, e i limiti."
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites è WordPress che il tuo agente AI crea e gestisce per te. Descrivi il sito che vuoi; l'agente installa
WordPress, sceglie un tema, crea le pagine e il menu, aggiunge i plugin e lo mantiene in funzione, tramite il server MCP
di Figala. Prima di ogni modifica fa un backup, e basta una richiesta per annullare la modifica.

È la tua installazione WordPress, sul piano Pro o in un pool Studio o Agency. L'aggiornamento di WordPress, dei temi e dei
plugin spetta a te; le release minori di WordPress e gli aggiornamenti di plugin e temi si installano automaticamente.

## Avvia un sito

Chiedi al tuo agente:

<!-- prompt -->

> Crea un sito WordPress su Figala per una piccola panetteria a Vienna: una home page, una pagina del menu con i prezzi,
> gli orari di apertura e un modulo di contatto.

<!-- /prompt -->

Oppure avvialo tu stesso:

```bash
figala templates deploy wordpress
```

Cosa ottieni, in circa 85 secondi:

- **WordPress** dall'immagine ufficiale, con upload, temi e plugin su un volume;
- **MariaDB**, con un backup giornaliero;
- **un vero cron**: le attività pianificate di WordPress vengono eseguite ogni 5 minuti, anche senza visitatori;
- **e-mail** tramite l'[e-mail dell'app](email.md): i reset delle password e i messaggi dei moduli partono dal tuo dominio;
- **la cache edge** per i visitatori che non hanno effettuato l'accesso (vedi sotto);
- **privato fino alla configurazione**: finché l'installer non è stato eseguito, solo i membri della tua organizzazione possono aprire l'indirizzo.
  Poi rendilo pubblico con `figala protection off` (o chiedilo all'agente).

## Lo strumento WordPress

L'agente lavora con WP-CLI, la riga di comando ufficiale di WordPress, tramite un unico strumento MCP, `wordpress`, oppure con la CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Ogni chiamata viene eseguita in un job una tantum con i file e il database del sito, come utente del web server. Funzionano
tutti i comandi WP-CLI, anche quelli propri dei plugin, tranne quelli che potrebbero eseguire codice arbitrario o leggere segreti: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, e `--exec`, `--require`. Gli hash delle password e i token di sessione
non vengono mostrati.

I **plugin** da wordpress.org vengono prima verificati nella directory dei plugin: un plugin chiuso o sconosciuto non viene
installato, e per uno senza aggiornamenti da due anni viene mostrato un avviso. Un plugin da un URL o da uno ZIP richiede la tua
conferma (`--yes` nella CLI).

## Backup e annullamento

Prima di ogni comando che modifica il sito, lo strumento ne fa un backup (le tabelle del database, i plugin e i temi; vengono
conservati gli ultimi dieci). Se qualcosa è andato storto:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Un ripristino fa prima un backup dello stato attuale, quindi anche il ripristino può essere annullato. L'agente ti chiede conferma prima di un ripristino. Gli upload
si trovano sul volume e non fanno parte di questi backup; il volume ha un proprio backup orario.

## La cache edge

Le pagine per i visitatori che non hanno effettuato l'accesso vengono memorizzate nella cache sull'edge di Cloudflare, vicino al visitatore:

| Misurato il 2026-11-19 | Dall'edge | Dal server |
|---|---|---|
| Home page | 72-112 ms | 252 ms |
| Un post | 23-25 ms | 126-135 ms |

Gli utenti che hanno effettuato l'accesso, l'admin, il carrello e il checkout vengono sempre serviti dal server. Quando si salva un post, una pagina o un menu,
le pagine del sito vengono rimosse dall'edge; la nuova versione è comparsa entro 4 secondi. Sul tuo dominio la
cache funziona allo stesso modo. I tentativi ripetuti su `wp-login.php` e `xmlrpc.php` vengono rallentati sull'edge.

## Impostazioni di sicurezza predefinite

- XML-RPC è disattivato e l'editor di file nell'admin è disabilitato.
- WP-CLI, i backup e il plugin di Figala si trovano in `wp-content/figala`, che il web server non serve.
- Gli aggiornamenti di plugin e temi si installano automaticamente.

## Limiti

- Una pagina non in cache (utenti che hanno effettuato l'accesso, il carrello di un negozio) arriva da WordPress stesso, con 512 MB di memoria e 10
  worker del web server: 126-257 ms per un sito piccolo, di più con plugin pesanti. Nella nostra misurazione una cache degli oggetti ha reso più lento un sito piccolo (147 → 194 ms), quindi
  non è configurata.
- Una richiesta può durare al massimo 125 secondi e un upload può pesare al massimo 100 MB.
- Provare prima una modifica importante su una copia del sito non è ancora disponibile; la rete di sicurezza è il backup
  prima di ogni modifica.
