---
description: Alkalmazás költöztetése a Koyebről a Figalára: szolgáltatások és portok a figala.toml fájlban, környezeti változók, a Postgres-adatbázis, a domain, és ami a Koyebnél 2026-ban változott.
nav: Koyebről
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Költöztetés a Koyebről

A Koyeb 2026 februárjában csatlakozott a Mistral AI-hoz, és bejelentette, hogy a Starter csomagja az új felhasználók számára megszűnik, a meglévő szervezetek pedig megtartják,
amijük van. Ha egy webalkalmazást és a hozzá tartozó Postgres-adatbázist szeretnéd átköltöztetni, ez az út vezet a Figalára.

A régi alkalmazás az utolsó lépésig kiszolgálja a felhasználóidat, így bármikor megállhatsz. Ezt az oldalt a Figala írta; amit a
Koyebről állít, az a Koyeb saját dokumentációjából származik, 2026. december 24-i olvasás alapján ([források](#sources)).

## 1. Írd meg a figala.toml fájlt

A Koyeb a szolgáltatások beállításait az irányítópultján tárolja, fájlban nem, ezért írd le őket egyszer:

| A Koyeben | A `figala.toml` fájlban |
|---|---|
| Web Service | szolgáltatás `primary = true` beállítással |
| Worker | `type = "worker"` (Pro csomagtól felfelé) |
| Build command, Run command | `build`, `start`; hagyd ki őket, ahol a felismert parancs megfelelő |
| `web:` a `Procfile` fájlban | `start` |
| a megnyitott port | `port`, vagy figyelj a `PORT` porton |
| HTTP állapot-ellenőrzés | `health` |
| Volume | `volume = { path = "/data", size = "1gb" }` |
| Database Service | `[databases.db]` ezzel: `engine = "postgres"` |
| Secret | `figala env set KEY=value` |
| automatikus skálázás, több régió | nem elérhető: a `replicas` rögzített szám, egy régióban |
| GPU-s példányok | nem elérhető |

Egy teljes példa:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután jön az `npx figala deploy`. A Koyeb dokumentációja nem ír le telepítés előtti parancsot és időzített feladatot; a Figalán ezek a `predeploy`, illetve egy szolgáltatás
`type = "cron"` beállítással.

## 2. Vidd át a változókat

A szolgáltatás Settings oldalán, az **Environment variables and files** alatt nyisd meg a **Bulk Edit** nézetet: ez `NAME=VALUE` sorokként mutatja a változókat. Másold
őket egy `.env` fájlba. Ha egy érték Koyeb-titokból származik, a `koyeb secrets reveal <name>` megmutatja. Hagyd ki az adatbázis
címét, mert az a Figalán a projekt saját adatbázisából jön. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. A `KOYEB_PUBLIC_DOMAIN` vagy a `KOYEB_APP_NAME` változót olvasó kódnak saját értéket kell megadnod. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A kapcsolati sztring a Database Service **Connection Details** lapján van; a szem ikon megmutatja a jelszót. A végén hagyd meg az `sslmode=require` részt.

A Figala átmásolja helyetted az adatbázist, és minden táblában összehasonlítja a sorok számát a két oldalon. A panelen ez a
**Költöztetés** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati sztringet
titkosítva tároljuk, és a másolás végén töröljük.

Kézzel:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

A `figala db shell` a számítógépeden lévő `psql` programot futtatja a Figala-adatbázison egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végleges másoláshoz állítsd a régi alkalmazást csak olvasható vagy karbantartási módba,
vagy másolj egyszer próbaképpen, majd közvetlenül az átállás előtt újra, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizd, majd állítsd át a domaint

Az alkalmazás először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain költöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a `….cname.koyeb.app` címre mutató `CNAME` rekordot arra, amelyet a Figala kiír.

Tartsd meg a régi alkalmazást még néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Miben más

- **Rögzített ár projektenként.** A Pro havi 12 € áfa nélkül, legfeljebb 3 szolgáltatással 1 GB memóriában, és ebben az adatbázis is benne van
  ([árak](https://figala.dev/pricing.md)).
- **Az ingyenes csomag** egy webszolgáltatást, egy időzített feladatot és egy Postgres-adatbázist futtat bankkártya nélkül, kereskedelmi célra is; az alkalmazás 15
  perc kérés nélküli idő után elalszik.
- **Egy régió**, a németországi Nürnberg, és nincs GPU. AI-modellek kiszolgálására továbbra is a Koyeb illik jobban.
- **Az e-mail** a platform része: [app-levél](../email.md) SMTP-n keresztül.

## Két hónap jóváírás

Az utolsó Koyeb-számláddal kéthavi Figala-díjat kapsz jóváírásként, szervezetenként egyszer: [így küldd
el](../migrate.md#migration-credit).

## AI-ügynökkel

Illeszd be ezt a Claude Code, a Codex, a Cursor vagy egy másik ügynök felületére, az alkalmazás repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az alkalmazást a Koyebről a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/koyeb.md. Írd meg a
> figala.toml fájlt, telepítsd az alkalmazást, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [A Koyeb csatlakozik a Mistral AI-hoz](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Környezeti változók](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build Gitből](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Adatbázisok](https://www.koyeb.com/docs/databases)
- [Koyeb CLI-referencia](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domainek](https://www.koyeb.com/docs/run-and-scale/domains)
