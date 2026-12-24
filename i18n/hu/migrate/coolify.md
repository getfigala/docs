---
description: Alkalmazások átköltöztetése saját üzemeltetésű Coolify-szerverről a Figalára: erőforrások szolgáltatásként, Docker Compose, környezeti változók, a Postgres-adatbázis, időzített feladatok, a domain, és mikor érdemes a Coolify-nál maradni.
nav: Coolify-ról
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Költözés a Coolify-ról

A Coolify egy általad karbantartott szerveren futtatja az alkalmazásaidat. Ha a Figalára költözöl, a szerverrel, a frissítéseivel, a mentéseivel és a monitorozásával
már nem neked kell foglalkoznod. Maguk az alkalmazások alig változnak: a Figala ugyanazt a Dockerfile-t, ugyanazt a Compose-fájlt és ugyanazokat a Railpack-projekteket buildeli.

A régi alkalmazás az utolsó lépésig kiszolgálja a felhasználóidat, így bármikor megállhatsz. Ezt az oldalt a Figala írta; amit
a Coolify-ról állít, azt a Coolify saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Írd meg a figala.toml fájlt

| A Coolify-on | A Figalán |
|---|---|
| Gitből származó alkalmazás, Nixpacks vagy Railpack builddel | szolgáltatás; a Railpack felismeri, többnyire konfiguráció nélkül |
| alkalmazás Dockerfile-lal | ugyanaz a `Dockerfile` |
| Docker Compose erőforrás | a `figala init --from docker-compose.yml` megírja a `figala.toml` fájlt ([Docker Compose](../docker-compose.md)) |
| kész image | `type = "image"` pontos taggel |
| Ports Exposes | `port`, vagy figyelj a `PORT` változóban megadott porton |
| Pre-deployment command | `predeploy`: az új image-ben fut az átváltás előtt; a Coolify a régi konténerben futtatja |
| Post-deployment command | [egyszeri feladat](../cli.md#figala-job) |
| Scheduled Tasks | szolgáltatás `type = "cron"`, `schedule` és `command` beállítással; a Figala ütemezése UTC szerinti, a Coolify-é a szerver időzónáját követi |
| Persistent storage | `volume = { path = "/data", size = "1gb" }`, vagy [fájltár](../storage.md) |
| Postgres erőforrás | `[databases.db]` ezzel: `engine = "postgres"` |
| egykattintásos szolgáltatás (n8n, Umami, …) | az egyik [sablon](https://figala.dev/templates), vagy a szolgáltatás image-e |

Egy teljes példa:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután futtasd: `npx figala deploy`. Egy Figala-projekt egy alkalmazás a szolgáltatásaival és egy adatbázissal; a szerveren lévő minden alkalmazáshoz hozz létre egy projektet.

## 2. Költöztesd át a változókat

Az erőforrás **Environment Variables** oldalán válts Developer nézetre: ez az összes értéket `.env` formátumban mutatja. Másold őket egy
`.env` fájlba. A zárolt értéket nem lehet visszaolvasni: szerezd meg onnan, ahonnan származik, vagy hozz létre újat. Töröld az adatbázis címét, mert az
a Figalán a projekt saját adatbázisából jön. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. Ha a kód a `COOLIFY_URL`, a `COOLIFY_FQDN` vagy egy `SERVICE_FQDN_…` változót olvassa, ahhoz saját értéket kell megadnod. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A szerver a tiéd, így semmit sem kell megnyitni. SSH-n keresztül, az adatbázis konténerének nevével:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

A `figala db shell` a saját géped `psql` programját futtatja a Figala-adatbázison egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

Utána hasonlítsd össze a legfontosabb tábláid sorainak számát: `figala db query "select count(*) from users"`. A Coolify által készített
mentésfájl a `pg_dump` custom formátumában van; a `pg_restore --no-owner --no-acl -f dump.sql <file>` SQL-lé alakítja.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végső másolás idejére állítsd a régi alkalmazást csak olvasható vagy karbantartási
módba, vagy másolj egyszer próbaképpen, majd közvetlenül az átváltás előtt újra, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizd, majd állítsd át a domaint

Az alkalmazás először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál töröld a szerveredre mutató `A` rekordot, és állítsd be a Figala által kiírt `CNAME` rekordot. A gyökérdomainről lásd:
[a csupasz domain](../domains.md#the-apex-domain-examplecom).

Tartsd meg a régi alkalmazást néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Mikor maradj a Coolify-nál

- **Sok kis alkalmazás egy szerveren:** a szerver ugyanannyiba kerül, akárhány alkalmazást futtat. Egy tíz kis oldalt kezelő ügynökségnek a Coolify
  olcsóbb; a számokat a [Figala és Coolify összehasonlítása](https://figala.dev/compare/coolify) mutatja.
- **Root hozzáférésre van szükséged**, nyers TCP- vagy UDP-portokra, GPU-ra, vagy olyan szoftverre, amely egy egész gépet igényel.
- **Szeretsz szervereket üzemeltetni**, és valaki átveszi tőled, amikor szabadságon vagy.

Amit a Figala elvégez helyetted: rendszer- és adatbázis-frissítések, mentések visszaállítási próbával, tanúsítványok, monitorozás, az alkalmazások
elkülönítése egymástól gVisorral, valamint levélkézbesítés. A Pro projektenként havi €12, áfa nélkül.

## AI-ügynökkel

Illeszd be ezt a Claude Code, a Codex, a Cursor vagy egy másik ügynök felületére, az alkalmazás repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az alkalmazást a Coolify-ról a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/coolify.md. Írd meg a
> figala.toml fájlt, telepítsd az alkalmazást, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [Környezeti változók](https://coolify.io/docs/applications/configuration/environment-variables)
- [Általános konfiguráció: build packek, telepítés előtti és utáni parancsok](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Mentések](https://coolify.io/docs/databases/backups)
- [Időzített feladatok](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domainek](https://coolify.io/docs/core/networking/domains)
