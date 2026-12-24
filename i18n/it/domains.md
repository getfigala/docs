---
description: Collega il tuo dominio a un'app Figala: i record DNS, come impostarli presso il tuo provider DNS, il dominio radice (apex), lo spostamento di un dominio online senza interruzioni e i passaggi per ogni provider DNS (Cloudflare, INWX, Rackhost e altri).
nav: Domini personalizzati
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Domini personalizzati

Ogni app ha un indirizzo sotto `figala.app`. Per servirla sul tuo dominio, aggiungi il dominio e imposta due record presso il tuo
provider DNS. Figala emette il certificato e lo rinnova; la zona DNS la gestisci tu, noi ti diciamo solo che cosa
impostare.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

L'output indica il nome del tuo provider DNS e contiene un link alla sua pagina DNS. Con MCP: `add_domain`, poi `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` nel servizio.

## I record

| Tipo | Nome | Valore | Perché |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (dall'output) | dimostra che il dominio è tuo |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (la destinazione del progetto, dall'output) | invia il traffico a Figala |

Figala controlla i record ogni minuto con tre resolver pubblici, poi meno spesso. Quando entrambi sono corretti, il
certificato viene emesso e il dominio va online; con un provider DNS che pubblica rapidamente sono passati 3 minuti dal
CNAME a HTTPS (2026-11-06). Se qualcosa non va, `figala domains status` indica quale record è errato e che cosa mostra invece
il DNS.

- Rimuovi un vecchio record `A` o `AAAA` sullo stesso nome. Un record `CAA` deve consentire uno tra `letsencrypt.org`,
  `pki.goog`, `ssl.com` o `digicert.com`; altrimenti non è possibile emettere alcun certificato, e lo stato lo segnala.
- Un record TXT `_acme-challenge` rimasto da un host precedente può bloccare il certificato; eliminalo.
- I record di posta (MX, SPF, DKIM, DMARC) non vengono toccati.

## Impostare i record presso il tuo provider

Figala cerca i name server del dominio e da questi riconosce 35 provider DNS. La pagina del dominio nel pannello,
`figala domains add` e `add_domain` forniscono quindi:

- il nome del provider e un link alla pagina in cui i suoi clienti modificano i record DNS;
- i nomi dei record nella forma richiesta dagli editor DNS, senza il dominio (`www` e `_figala.www`; `@` è il dominio
  stesso);
- le particolarità di quel provider, per esempio che richiede un punto alla fine del valore di un `CNAME`.

### Con un clic

[Domain Connect](https://www.domainconnect.org/) è uno standard aperto supportato da Cloudflare, GoDaddy, IONOS, Vercel e altri
provider. Dove il provider ha approvato il modello di Figala, un pulsante ti porta alla pagina del provider stesso. Lì
accedi, vedi i record e li approvi. Figala non vede mai la tua password, non ottiene alcun accesso alla tua zona DNS e
non può modificarvi nulla in seguito. Il link è firmato e il provider verifica la firma con la chiave pubblica nel
DNS di Figala.

> [!NOTE]
> I modelli di Figala sono pronti ma non ancora attivi presso alcun provider (24 dicembre 2026): ogni provider prima li esamina.
> Finché un provider non li ha, al loro posto compaiono il link alla sua pagina DNS e i record. Figala interroga il provider ogni volta,
> quindi il pulsante compare da solo quando il modello è attivo presso quel provider.

Il clic unico vale per i sottodomini, `www` incluso. Il dominio radice (apex) e uno spostamento con `--migration` richiedono i passaggi seguenti.

## Il dominio radice (apex) (example.com)

La radice di una zona non può avere un CNAME, quindi il dominio radice (apex) dipende da ciò che offre il tuo provider DNS. Figala riconosce il
provider dai name server e fornisce i record corrispondenti.

| Il tuo provider DNS | Record |
|---|---|
| ha ALIAS o il CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (o un `CNAME` con flattening) verso la stessa destinazione, il TXT `_figala` e un altro TXT fornito dall'output |
| non li ha | due record `A` verso gli indirizzi edge di Figala: la modalità `redirect` reindirizza `example.com` a `www.example.com`, la modalità `serve` serve l'app su di esso |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Le modalità con record `A` non sono ancora disponibili. Finché non lo saranno, usa `www.example.com` come indirizzo principale oppure sposta il
> DNS del dominio presso un provider con ALIAS (va bene un account Cloudflare gratuito); i record di posta restano come sono.

## Spostare un dominio online senza interruzioni

Se il dominio ora serve un sito altrove, aggiungilo con `--migration`. Figala fornisce prima i record TXT ed emette il
certificato prima del passaggio; il CNAME (o ALIAS) lo cambi per ultimo, e il nuovo host risponde con un certificato valido
fin dalla prima richiesta.

```bash
figala domains add www.example.com --migration
```

## Per provider DNS

### Cloudflare

- Il `CNAME` può passare dal proxy (nuvola arancione). In questo caso la tua zona Cloudflare si trova davanti all'edge di Figala e alcune
  impostazioni della tua zona (cache, regole) si applicano prima delle nostre.
- Il dominio radice (apex) funziona con il CNAME flattening: aggiungi `example.com` come `CNAME`.
- Misurato il 2026-11-06 (un account): online con HTTPS in 150 secondi.

### INWX

- Il dominio radice (apex) usa un record `ALIAS`, insieme al record TXT aggiuntivo elencato nell'output; senza quel TXT il
  dominio non è andato online, con il TXT è andato online in meno di 2 minuti (2026-11-06).
- I record MX e SPF sul dominio radice (apex) restano accanto all'ALIAS.
- Il "reindirizzamento URL" di INWX risponde solo su `http`: `https://example.com` non si aprirebbe, quindi Figala non lo usa.

### Rackhost

- Name server `ns1-4.dns24.hu`. Aggiungi il `CNAME` e il `TXT` per un sottodominio nell'editor DNS; misurato il
  2026-11-06: online con HTTPS in 373 secondi.
- Il dominio radice (apex): Rackhost non ha ALIAS, quindi usa `www` oppure sposta il DNS (vedi la nota sopra).

### Altri provider

Il `CNAME` e il `TXT` funzionano con ogni provider. La maggior parte degli editor richiede il nome senza il dominio (`www` e
`_figala.www`), e l'output lo fornisce in questa forma; `figala domains status` mostra che cosa risponde il DNS, così puoi vedere se
il record è finito sul nome giusto.

## Limiti

- I domini personalizzati sono inclusi nei piani a pagamento: Pro 1 (di più con il componente aggiuntivo +1 dominio), Business 5; il piano gratuito non ne ha,
  la sua app si trova su `<name>.figala.app`. Un dominio conta come uno solo insieme al suo `www` e agli altri suoi sottodomini.
- Un dominio appartiene a un solo progetto. Dopo la rimozione resta riservato per 30 giorni alla tua organizzazione, in modo che nel frattempo nessun altro possa
  rivendicarlo.
- Non è possibile aggiungere un dominio durante un deploy prima dell'accesso: rivendica prima l'app ([Deploy prima dell'accesso](claim.md)).
