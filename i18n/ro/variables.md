---
description: Variabile de mediu pe Figala: secrete în mod implicit, prefixe publice, valori la build, domenii de aplicare, referințe la baze de date și la alte servicii, secrete generate și variabilele automate.
nav: Variabile și secrete
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variabile și secrete

Configurația care nu este cod se pune în variabile: chei, parole, adrese, comutatoare de funcționalități. O variabilă nouă este un
**secret**, cu excepția cazului în care numele ei are un prefix public: valoarea unui secret este criptată, mascată în jurnalul de build și nu este
returnată atunci când listați variabilele. [Cum sunt gestionate secretele](secrets.md) arată cine mai poate citi un secret și ce trebuie făcut când
acesta se scurge.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Cu MCP: `set_env` și `get_env`. O modificare intră în vigoare la următoarea implementare (deployment); `figala redeploy` implementează din nou versiunea
online, fără build.

## Prefixe publice și momentul build-ului

Numele care încep cu `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` sau `GATSBY_`
nu sunt secrete și sunt transmise și build-ului, deoarece framework-ul le include în codul pe care îl primește browserul.
Modificarea unei astfel de variabile necesită un build nou (`figala deploy` sau un push). Orice altă variabilă poate fi pusă la dispoziția build-ului cu
`--build`.

## Domenii de aplicare

O variabilă aparține unui serviciu (implicit), unui mediu, unui proiect sau organizației (`--scope`). Are prioritate domeniul mai
restrâns: valoarea serviciului o suprascrie pe cea a mediului, care o suprascrie pe cea a proiectului.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Referințe

O valoare poate indica o altă resursă din același mediu cu `${{name.KEY}}`. Referința este rezolvată la fiecare implementare (deployment),
astfel încât are întotdeauna valoarea curentă; o referință la un secret este ea însăși un secret.

| Referință | Valoare |
|---|---|
| `${{db.DATABASE_URL}}` | baza de date `db` ([Baze de date](databases.md#the-variables-the-app-gets) enumeră toate cheile) |
| `${{api.PRIVATE_URL}}` | `http://api`: serviciul `api` din interiorul rețelei proiectului |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: adresa publică a serviciului `web` |
| `${{files.S3_BUCKET}}` | bucketul `files` și cheile sale `S3_*` ([Stocare de fișiere](storage.md)) |
| `${{mail.SMTP_URL}}` | e-mailul aplicației, cu datele de autentificare SMTP proprii ale serviciului ([E-mail al aplicației](email.md)) |

O referință necunoscută oprește implementarea (deployment) înainte de începerea build-ului (`build.variables_unresolved`, cu numele
referinței); versiunea anterioară continuă să ruleze.

## În figala.toml

Valorile care nu sunt secrete și referințele pot sta în fișier; secretele, niciodată.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` creează un secret aleatoriu (64 de caractere hexazecimale) la prima implementare (deployment) și îl păstrează ulterior:
șabloanele îl folosesc pentru cheile de sesiune și de criptare.

## Variabile automate

Fiecare serviciu le primește pe acestea; numele sunt rezervate, la fel ca orice nume care începe cu `FIGALA_`.

| Variabilă | Valoare |
|---|---|
| `PORT` | portul pe care trebuie să asculte aplicația, pe `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production` sau numele previzualizării (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | ID-ul implementării (deployment) care rulează |
| `FIGALA_PUBLIC_URL` | adresa publică a serviciului, dacă are una |

## Dezvoltare locală

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` nu scrie secrete pe disc și accesează baza de date printr-un tunel local.
