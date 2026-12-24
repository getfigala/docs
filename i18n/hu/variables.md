---
description: "Környezeti változók a Figalán: alapértelmezetten titkok, nyilvános előtagok, build idejű értékek, hatókörök, hivatkozások adatbázisokra és más szolgáltatásokra, generált titkok és az automatikus változók."
nav: Változók és titkok
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Változók és titkok

Az a konfiguráció, ami nem kód, változókba kerül: kulcsok, jelszavak, címek, funkciókapcsolók. Az új változó
**titok**, kivéve, ha a neve nyilvános előtaggal kezdődik: a titok értéke titkosítva van, a build naplójában kitakarva szerepel, és
a változók listázásakor nem kapod vissza. A [Hogyan kezeljük a titkokat](secrets.md) oldal írja le, hogy ki olvashat el mégis egy titkot, és mi a teendő, ha
kiszivárog.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

MCP-vel: `set_env` és `get_env`. A módosítás a következő telepítéskor lép életbe; a `figala redeploy` build nélkül telepíti újra az élő
verziót.

## Nyilvános előtagok és build idejű értékek

A `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` vagy `GATSBY_` előtaggal kezdődő nevű változók
nem titkosak, és a build is megkapja őket, mert a keretrendszer beleteszi őket abba a kódba, amelyet a böngésző kap.
Ha módosítasz egy ilyet, új build kell (`figala deploy` vagy egy push). Bármely más változót a `--build` kapcsolóval tehetsz elérhetővé
a build számára.

## Hatókörök

Egy változó egy szolgáltatáshoz (ez az alapértelmezés), egy környezethez, egy projekthez vagy a szervezethez tartozik (`--scope`). A szűkebb
hatókör az erősebb: a szolgáltatás értéke felülírja a környezetét, az pedig a projektét.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Hivatkozások

Egy érték a `${{name.KEY}}` formával ugyanannak a környezetnek egy másik erőforrására mutathat. A feloldása minden telepítéskor megtörténik,
ezért mindig az aktuális értéket tartalmazza; a titokra mutató hivatkozás maga is titok.

| Hivatkozás | Érték |
|---|---|
| `${{db.DATABASE_URL}}` | a `db` adatbázis (az összes kulcsot az [Adatbázisok](databases.md#the-variables-the-app-gets) oldal sorolja fel) |
| `${{api.PRIVATE_URL}}` | `http://api`: az `api` szolgáltatás a projekt hálózatán belül |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: a `web` nyilvános címe |
| `${{files.S3_BUCKET}}` | a `files` bucket és az `S3_*` kulcsai ([Fájltár](storage.md)) |
| `${{mail.SMTP_URL}}` | app-levél a szolgáltatás saját SMTP hitelesítő adatával ([App-levél](email.md)) |

Az ismeretlen hivatkozás még a build indulása előtt leállítja a telepítést (`build.variables_unresolved`, a hivatkozás
nevével); az előző verzió tovább fut.

## A figala.toml fájlban

A nem titkos értékek és a hivatkozások lehetnek a fájlban; a titkok soha.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

A `{ generate = "secret" }` az első telepítéskor véletlenszerű titkot hoz létre (64 hexadecimális karakter), és utána megtartja: a
sablonok ezt használják a munkamenetkulcsokhoz és a titkosítási kulcsokhoz.

## Automatikus változók

Ezeket minden szolgáltatás megkapja; a nevek foglaltak, ahogy minden `FIGALA_` kezdetű név is.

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

A `figala run` nem ír titkokat a lemezre, az adatbázist pedig helyi alagúton keresztül éri el.
