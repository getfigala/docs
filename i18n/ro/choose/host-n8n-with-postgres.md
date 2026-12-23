---
description: Rulați propriul n8n cu PostgreSQL, HTTPS, webhookuri, e-mail și backupuri: de ce are nevoie, cât costă pe mai multe platforme și configurația care îl implementează pe Figala.
nav: Găzduirea n8n cu Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Găzduirea n8n cu PostgreSQL

**Pe scurt.** Un n8n găzduit pe cont propriu are nevoie de un container care nu intră niciodată în repaus, de aproximativ 1 GB de memorie, de o bază de date PostgreSQL, de o adresă
HTTPS publică pentru webhookuri și de o cheie de criptare fixă. Pe Figala, șablonul n8n configurează toate acestea în aproximativ două minute pe
Pro, 12 € pe lună, iar Postgres poate reveni la orice secundă din ultimele 14 zile. Un server propriu sau o platformă care rulează orice
container este mai ieftină dacă vă ocupați dumneavoastră de backupuri. n8n Cloud este alegerea potrivită dacă nu doriți să actualizați n8n dumneavoastră înșivă.

Această pagină este scrisă de Figala. Informațiile despre n8n provin din documentația sa, iar prețurile din paginile furnizorilor,
citite la 23 decembrie 2026 și enumerate la [Surse](sources.md#host-n8n-with-postgres).

## De ce PostgreSQL

n8n folosește implicit SQLite: un singur fișier lângă program. Acceptă și PostgreSQL 16, 17 și 18. Cu PostgreSQL

- fluxurile de lucru, credențialele și istoricul rulărilor se află într-o bază de date cu backupuri reale,
- containerul poate fi înlocuit sau actualizat fără ca acestea să se piardă,
- puteți trece mai târziu la modul cu coadă (queue mode), cu mai mulți workeri.

## De ce are nevoie n8n

| Cerință | Motiv |
|---|---|
| Un container care rulează permanent | un flux de lucru cu o programare sau un webhook nu pornește într-o aplicație aflată în repaus |
| Aproximativ 1 GB de memorie | editorul și rulările împart un singur proces |
| PostgreSQL | vedeți mai sus |
| O valoare `N8N_ENCRYPTION_KEY` fixă | n8n criptează cu ea credențialele salvate; cu o cheie nouă, acestea nu pot fi citite |
| Adresa publică în `N8N_WEBHOOK_URL` | altfel n8n afișează adrese de webhook la care nu poate ajunge nimeni |
| SMTP | invitații și resetări de parolă |
| Un volum mic pentru `/home/node/.n8n` | setări și fișiere scrise de fluxurile de lucru |

## Cât costă

Pe lună, fără TVA, pentru un n8n și baza sa PostgreSQL:

| Unde | Preț | Cine actualizează și face backupurile |
|---|---|---|
| **Figala** Pro | 12 € | Figala administrează Postgres și backupurile sale; dumneavoastră schimbați versiunea n8n |
| **Hostim.dev** | aproximativ 3.50 € | backupuri zilnice ale bazei de date, 7 zile; dumneavoastră schimbați versiunea n8n |
| **Sliplane** server Starter | 9 € | propriul container Postgres pe același server, fără backupuri gestionate; cu Postgres gestionat, 28 € |
| **Pethost** Starter | 9.99 € | snapshoturi în fiecare noapte; mașina are loc pentru mai multe aplicații |
| **n8n Cloud** Starter | 20 €, cu facturare anuală | n8n se ocupă de tot; 2,500 de rulări pe lună |

n8n găzduit pe cont propriu nu are nicio limită pentru numărul de rulări. Pe Figala folosește întreaga memorie a planului Pro, așa că planificați-l ca proiect separat.

## Implementarea pe Figala

Șablonul se găsește la [figala.dev/templates](https://figala.dev/templates). Cu CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Sau spuneți-i agentului dumneavoastră:

<!-- prompt -->

> Implementează șablonul n8n pe Figala cu o bază de date Postgres și dă-mi adresa.

<!-- /prompt -->

Este necesar un plan plătit, deoarece n8n nu intră niciodată în repaus și are un volum; comanda vă dă linkul de plată. Iată ce
conține șablonul, dacă preferați să îl păstrați în propriul repository:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

Cheia de criptare este generată o singură dată și rămâne aceeași la fiecare implementare. Când am măsurat șablonul, n8n a răspuns la
adresa de verificare a stării la 130 de secunde după pornire, cu tabelele create.

**Primul vizitator devine proprietarul n8n.** De aceea, adresa rămâne închisă pentru toată lumea în afară de dumneavoastră până când ați creat
contul de proprietar și ați deschis-o.

## Mutarea unui n8n existent

1. Setați vechea cheie de criptare pe noul n8n: `figala env set N8N_ENCRYPTION_KEY`, cu valoarea din vechiul `.env` sau din
   fișierul `config` din folderul său `.n8n`. Fără ea, credențialele salvate nu pot fi citite.
2. Dacă cel vechi folosește PostgreSQL, copiați baza de date așa cum descrie [Migrarea de pe altă platformă](../migrate.md);
   fluxurile de lucru, utilizatorii și credențialele sunt transferate odată cu ea.
3. Dacă folosește SQLite, descărcați fluxurile de lucru din vechiul editor, importați-le în cel nou și introduceți din nou credențialele.
4. Deschideți fiecare flux de lucru care pornește cu un webhook și schimbați adresa la serviciul care îl apelează.

Dacă aveți un fișier Compose, [convertorul](../docker-compose.md) scrie configurația pe baza lui.

## Când Figala nu este locul potrivit

- **Aveți nevoie de modul cu coadă, cu mai mulți workeri.** Aceasta înseamnă un n8n principal, workeri și Valkey, mai mult decât memoria planului Pro: luați în calcul
  Business, 49 €.
- **Oferiți n8n clienților dumneavoastră.** Licența n8n permite uzul intern propriu, pe orice gazdă.
- **Fluxurile dumneavoastră de lucru folosesc ore de timp de procesor în fiecare zi.** Un server propriu este mai ieftin.

## Întrebări

### Poate rula n8n pe un plan gratuit?

Nu într-un mod util. Pe planul gratuit Figala, aplicația intră în repaus după 15 minute fără vizitatori, iar o programare din n8n nu o
trezește.

### Cum actualizez n8n?

Schimbați versiunea din `image` și faceți o implementare. n8n se oprește pentru un moment, deoarece două copii nu pot folosi același volum. Înaintea unui
salt mare de versiune, citiți notele n8n despre modificările incompatibile; dacă ceva nu merge bine, restaurați baza de date la minutul dinaintea actualizării și
reveniți la versiunea anterioară.

### Poate n8n să ajungă la baza mea de date de la alt furnizor?

Da, conexiunile de ieșire sunt deschise, cu excepția porturilor SMTP 25, 465 și 587.
