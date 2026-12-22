---
description: Környezeti változók a Figalán: alapból titkok, nyilvános előtagok, build-időben használt értékek, hatókörök, hivatkozások adatbázisokra és más szolgáltatásokra, generált titkok és az automatikus változók.
nav: Változók és titkok
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Változók és titkok

A konfiguráció, ami nem kód, változókba kerül: kulcsok, jelszavak, címek, funkciókapcsolók. Egy új változó
**titok**, hacsak a neve nem nyilvános előtaggal kezdődik: a titok értéke titkosítva van, a build-naplóban maszkolva jelenik meg,
és soha nem kapod vissza az API-ból, a CLI-ból vagy egy MCP-eszközből.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

MCP-vel: `set_env` és `get_env`. A változtatás a következő telepítéskor lép életbe; a `figala redeploy` build nélkül
újra telepíti az élő verziót.

## Nyilvános előtagok és build-idő

A `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` vagy `GATSBY_` előtaggal kezdődő nevek
nem titkok, és a build is megkapja őket, mert a keretrendszer beleteszi őket a böngészőnek küldött kódba.
Ha egyet módosítasz, új build kell (`figala deploy` vagy egy push). Bármely más változót a `--build` kapcsolóval tehetsz
elérhetővé a build számára.

## Hatókörök

Egy változó tartozhat egy szolgáltatáshoz (ez az alapértelmezés), egy környezethez, egy projekthez vagy a szervezethez (`--scope`).
A szűkebb nyer: a szolgáltatás értéke felülírja a környezetét, a környezeté pedig a projektét.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Hivatkozások

Egy érték a `${{name.KEY}}` alakkal mutathat ugyanannak a környezetnek egy másik erőforrására. Minden telepítéskor feloldódik,
így mindig az aktuális értéket adja; egy titokra mutató hivatkozás maga is titok.

| Hivatkozás | Érték |
|---|---|
| `${{db.DATABASE_URL}}` | a `db` adatbázis (az [Adatbázisok](databases.md#the-variables-the-app-gets) oldal minden kulcsot felsorol) |
| `${{api.PRIVATE_URL}}` | `http://api`: az `api` szolgáltatás a projekt hálózatán belül |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: a `web` nyilvános címe |
| `${{files.S3_BUCKET}}` | a `files` bucket és az `S3_*` kulcsai ([Fájltár](storage.md)) |
| `${{mail.SMTP_URL}}` | app-levél a szolgáltatás saját SMTP-hitelesítő adatával ([App-levél](email.md)) |

Egy ismeretlen hivatkozás miatt a telepítés `deploy.variables_unresolved` hibával meghiúsul; az előző verzió tovább fut.

## A figala.toml fájlban

A nem titkos értékek és a hivatkozások szerepelhetnek a fájlban; a titkok soha.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

A `{ generate = "secret" }` az első telepítéskor létrehoz egy véletlen titkot (64 hexadecimális karakter), és utána megtartja:
a sablonok ezt használják munkamenet- és titkosítási kulcsokhoz.

## Automatikus változók

Minden szolgáltatás megkapja ezeket; a nevek foglaltak, ahogy minden `FIGALA_` előtaggal kezdődő név is.

| Változó | Érték |
|---|---|
| `PORT` | a port, amelyen az appnak figyelnie kell, a `0.0.0.0` címen |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, vagy az előnézet neve (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | a futó telepítés azonosítója |
| `FIGALA_PUBLIC_URL` | a szolgáltatás nyilvános címe, ha van neki |

## Helyi fejlesztés

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

A `figala run` nem ír titkokat a lemezre, az adatbázist pedig egy helyi alagúton keresztül éri el.
