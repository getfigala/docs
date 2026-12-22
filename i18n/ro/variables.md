---
description: Variabilele de mediu pe Figala: secrete în mod implicit, prefixe publice, valori disponibile la build, domenii de aplicare, referințe la baze de date și la alte servicii, secrete generate și variabilele automate.
nav: Variabile și secrete
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Variabile și secrete

Configurația care nu este cod se pune în variabile: chei, parole, adrese, indicatori de funcționalitate (feature flags). O variabilă nouă este un
**secret**, cu excepția cazului în care numele ei are un prefix public: valoarea unui secret este criptată, mascată în jurnalul de build și nu este
returnată niciodată de API, de CLI sau de un instrument MCP.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Prin MCP: `set_env` și `get_env`. O modificare se aplică la următoarea implementare; `figala redeploy` implementează din nou
versiunea online, fără build.

## Prefixe publice și momentul build-ului

Variabilele ale căror nume încep cu `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` sau `GATSBY_`
nu sunt secrete și sunt transmise și build-ului, deoarece framework-ul le include în codul primit de browser.
Modificarea uneia dintre ele necesită un build nou (`figala deploy` sau un push). Orice altă variabilă poate fi pusă la dispoziția build-ului cu
`--build`.

## Domenii de aplicare

O variabilă aparține unui serviciu (implicit), unui mediu, unui proiect sau organizației (`--scope`). Are prioritate cea mai
restrânsă: valoarea unui serviciu o înlocuiește pe cea a mediului, care o înlocuiește pe cea a proiectului.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Referințe

O valoare poate indica o altă resursă din același mediu cu `${{name.KEY}}`. Referința este rezolvată la fiecare implementare,
deci are mereu valoarea curentă; o referință la un secret este ea însăși un secret.

| Referință | Valoare |
|---|---|
| `${{db.DATABASE_URL}}` | baza de date `db` ([Baze de date](databases.md#the-variables-the-app-gets) enumeră toate cheile) |
| `${{api.PRIVATE_URL}}` | `http://api`: serviciul `api` în rețeaua proiectului |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: adresa publică a serviciului `web` |
| `${{files.S3_BUCKET}}` | bucket-ul `files` și cheile sale `S3_*` ([Stocare de fișiere](storage.md)) |
| `${{mail.SMTP_URL}}` | e-mailul aplicației, cu credențialul SMTP propriu al serviciului ([E-mail al aplicației](email.md)) |

O referință necunoscută face ca implementarea să eșueze cu `deploy.variables_unresolved`; versiunea anterioară continuă să ruleze.

## În figala.toml

Valorile care nu sunt secrete și referințele pot fi păstrate în fișier; secretele, niciodată.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` creează un secret aleatoriu (64 de caractere hexazecimale) la prima implementare și îl păstrează ulterior:
șabloanele îl folosesc pentru cheile de sesiune și de criptare.

## Variabile automate

Fiecare serviciu primește aceste variabile; numele sunt rezervate, la fel ca orice nume care începe cu `FIGALA_`.

| Variabilă | Valoare |
|---|---|
| `PORT` | portul pe care aplicația trebuie să asculte, pe `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production` sau numele previzualizării (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | id-ul implementării care rulează |
| `FIGALA_PUBLIC_URL` | adresa publică a serviciului, dacă are una |

## Dezvoltare locală

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` nu scrie secrete pe disc și accesează baza de date printr-un tunel local.
