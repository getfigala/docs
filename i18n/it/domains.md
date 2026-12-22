---
description: Collega il tuo dominio a un'app Figala: i record DNS, il dominio radice (apex), lo spostamento di un dominio online senza downtime e i passaggi per ciascun provider DNS (Cloudflare, INWX, Rackhost e altri).
nav: Domini personalizzati
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Domini personalizzati

Ogni app ha un indirizzo sotto `figala.app`. Per servirla sul tuo dominio, aggiungi il dominio e imposta due record presso il tuo
provider DNS. Figala emette il certificato e lo rinnova; la zona DNS la gestisci tu, noi ti diciamo solo cosa
impostare.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Con MCP: `add_domain`, poi `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` sul servizio.

## I record

| Tipo | Nome | Valore | Perché |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (dall'output) | dimostra che il dominio è tuo |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (la destinazione del progetto, dall'output) | invia il traffico a Figala |

Figala controlla i record ogni minuto con tre resolver pubblici, poi meno spesso. Quando entrambi sono corretti, il
certificato viene emesso e il dominio va online; con un provider DNS che pubblica rapidamente sono passati 3 minuti dal
CNAME all'HTTPS (2026-11-06). Se qualcosa non va, `figala domains status` indica quale record e cosa mostra invece
il DNS.

- Rimuovi un vecchio record `A` o `AAAA` sullo stesso nome. Un record `CAA` deve consentire uno tra `letsencrypt.org`,
  `pki.goog`, `ssl.com` o `digicert.com`; altrimenti non è possibile emettere alcun certificato, e lo stato lo segnala.
- Un record TXT `_acme-challenge` rimasto da un host precedente può bloccare il certificato; eliminalo.
- I record della posta (MX, SPF, DKIM, DMARC) non vengono toccati.

## Il dominio radice (example.com)

La radice di una zona non può avere un CNAME, quindi il dominio radice (apex) dipende da ciò che offre il tuo provider DNS. Figala riconosce il
provider dai name server e fornisce i record corrispondenti.

| Il tuo provider DNS | Record |
|---|---|
| ha ALIAS o CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (o un `CNAME` con flattening) verso la stessa destinazione, il TXT `_figala` e un altro TXT indicato nell'output |
| non li ha | due record `A` verso gli indirizzi dell'edge di Figala: la modalità `redirect` invia `example.com` a `www.example.com`, la modalità `serve` serve l'app su di esso |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Le modalità con record `A` non sono ancora disponibili. Fino ad allora, usa `www.example.com` come indirizzo principale, oppure sposta il
> DNS del dominio presso un provider con ALIAS (va bene un account Cloudflare gratuito); i record della posta restano invariati.

## Spostare un dominio online senza downtime

Se il dominio ora serve un sito altrove, aggiungilo con `--migration`. Figala fornisce prima i record TXT ed emette il
certificato prima che tu faccia il passaggio; il CNAME (o l'ALIAS) lo cambi per ultimo, e il nuovo host risponde con un certificato valido
fin dalla prima richiesta.

```bash
figala domains add www.example.com --migration
```

## Per provider DNS

### Cloudflare

- Il `CNAME` può essere in modalità proxy (nuvola arancione). In quel caso la tua zona Cloudflare si trova davanti all'edge di Figala, e alcune
  impostazioni della tua zona (cache, regole) si applicano prima delle nostre.
- Il dominio radice funziona con il CNAME flattening: aggiungi `example.com` come `CNAME`.
- Misurato il 2026-11-06 (un account): online con HTTPS in 150 secondi.

### INWX

- Il dominio radice usa un record `ALIAS`, insieme al record TXT aggiuntivo indicato nell'output; senza quel TXT il
  dominio non è andato online, con quel TXT in meno di 2 minuti (2026-11-06).
- I record MX e SPF sul dominio radice restano accanto all'ALIAS.
- Il "URL redirect" di INWX risponde solo su `http`: `https://example.com` non si aprirebbe, quindi Figala non lo usa.

### Rackhost

- Name server `ns1-4.dns24.hu`. Aggiungi il `CNAME` e il `TXT` per un sottodominio nell'editor DNS; misurato il
  2026-11-06: online con HTTPS in 373 secondi.
- Il dominio radice: Rackhost non ha ALIAS, quindi usa `www`, oppure sposta il DNS (vedi la nota sopra).

### Altri provider

Il `CNAME` e il `TXT` funzionano con qualsiasi provider. Alcuni editor vogliono il nome senza il dominio (`www` e
`_figala.www`); `figala domains status` mostra cosa risponde il DNS, così puoi vedere se il record è finito sul nome
giusto.

## Limiti

- I domini personalizzati sono inclusi nei piani a pagamento: Pro 1 (di più con il componente aggiuntivo +1 dominio), Business 5; il piano gratuito non ne include,
  la sua app si trova su `<name>.figala.app`. Un dominio, insieme al suo `www` e agli altri sottodomini, conta come uno.
- Un dominio appartiene a un solo progetto. Dopo la rimozione resta riservato alla tua organizzazione per 30 giorni, così che nessun altro possa
  rivendicarlo nel frattempo.
- Non è possibile aggiungere un dominio durante un deployment eseguito prima di accedere: rivendica prima l'app ([Deployment prima dell'accesso](claim.md)).
