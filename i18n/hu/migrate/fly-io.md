---
description: Fly.io-alkalmazás átköltöztetése a Figalára: fly.toml helyett figala.toml, titkok, Managed Postgres a fly mpg proxy segítségével, kötetek, időzített feladatok, a domain, és ami eltér.
nav: Fly.io-ról
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Átköltözés a Fly.io-ról

Egy Fly.io-alkalmazás általában egy Dockerfile és egy `fly.toml`. A Figala ugyanazt a Dockerfile-t buildeli; a `fly.toml` helyére a `figala.toml` lép, az
adatbázis pedig a Fly saját proxyján keresztül költözik át.

A régi alkalmazás az utolsó lépésig kiszolgálja a felhasználóidat, így bármikor megállhatsz. Ezt az oldalt a Figala írta; amit a
Fly.io-ról állít, azt a Fly.io saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Alakítsd át a fly.toml fájlt figala.toml fájllá

Ha a fájl nincs a repositoryban, a `fly config save -a <app>` kiírja.

| A `fly.toml` fájlban | A `figala.toml` fájlban |
|---|---|
| `[build] dockerfile` | `dockerfile`; a gyökérben lévő, `Dockerfile` nevű fájlt enélkül is megtalálja |
| `[http_service] internal_port` | `port`, vagy hagyd el, és figyelj a `PORT` változóban megadott porton |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | mindegyikhez egy szolgáltatás: a webes folyamat `primary = true` beállítással, a többi `type = "worker"` beállítással (Pro csomagtól felfelé) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, ütemezett Machine-ek | egy szolgáltatás `type = "cron"`, `schedule` (UTC) és `command` beállítással |
| Managed Postgres | `[databases.db]` `engine = "postgres"` beállítással |
| `<app>.internal` | a szolgáltatás neve hosztnévként, a projekten belül |
| `primary_region`, `fly scale count` több régióban | nem érhető el: egy régió van, több példányhoz a `replicas` használható |

Egy teljes példa:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután: `npx figala deploy`.

## 2. Költöztesd át a változókat

A Fly a titoknak csak a nevét mutatja meg, az értékét soha. A futó alkalmazásod környezetében viszont ott vannak az értékek:

```bash
fly ssh console -a <app> -C printenv > .env
```

Csak a saját változóidat hagyd meg a fájlban: töröld a `FLY_*`, `PATH`, `HOME` és hasonló változókat, valamint a `DATABASE_URL` változót, amely a Figalán
a projekt saját adatbázisából jön. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. Az a kód, amely a `FLY_REGION`, `FLY_APP_NAME` vagy `PRIMARY_REGION` változót olvassa, egy általad megadott értéket igényel, vagy a sor törölhető. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A Fly Managed Postgres szolgáltatása az internetről nem érhető el, ezért a saját gépedről másold át. Az egyik terminálban:

```bash
fly mpg proxy <cluster id>
```

Ez a `localhost:16380` címen figyel. Egy másikban, a klaszter felhasználójával, jelszavával és adatbázisnevével:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

A `figala db shell` a gépeden lévő `psql` programot futtatja a Figala-adatbázison, egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

A régebbi, nem menedzselt Fly Postgres esetén a parancs `fly proxy 5432 -a <database app>`.

Utána hasonlítsd össze a legfontosabb tábláid sorainak számát: `figala db query "select count(*) from users"`.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végleges másoláshoz állítsd a régi alkalmazást csak olvasható vagy karbantartási
módba, vagy másolj egyszer tesztelésre, majd közvetlenül az átállás előtt újra, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizd, majd állítsd át a domaint

Az alkalmazás először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál töröld a névhez tartozó, Flyra mutató `A` és `AAAA` rekordokat, és állítsd be a Figala által kiírt `CNAME` rekordot. A gyökérdomainhez lásd:
[a csupasz domain](../domains.md#the-apex-domain-examplecom).

Tartsd meg a régi alkalmazást néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Ami eltér

- **Egy régió.** Ha az alkalmazásod több kontinensen, a felhasználókhoz közel fut, az a Fly erőssége, és a Figala ezt nem váltja ki. A Figala
  a németországi Nürnbergben fut, a Cloudflare pereme mögött.
- **Fix ár a használatalapú díj helyett.** A Pro ára havi €12 áfa nélkül, projektenként, és az adatbázis is benne van.
  A [Figala és a Fly.io összehasonlítása](https://figala.dev/compare/fly) három terhelést számol végig tételenként, ott is, ahol a Fly.io olcsóbb.
- **Nincs virtuális gép:** az alkalmazások konténerként futnak gVisor alatt. Az alkalmazásba nem lehet `ssh` segítségével belépni; az [egyszeri feladatok](../cli.md#figala-job) az élő verzió
  image-ével és változóival futtatnak egy parancsot.
- **Csak HTTP, WebSocket és SSE** érkezhet be az internetről: a nyers TCP- vagy UDP-szolgáltatás nem költöztethető át.
- **Az adatbázishoz** a Pro csomagban időpontra visszaállítás jár: az utolsó 14 nap bármely másodpercére.

## AI-ügynökkel

Illeszd be ezt a Claude Code, a Codex, a Cursor vagy egy másik ügynök felületére, az alkalmazás repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az alkalmazást a Fly.io-ról a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/fly-io.md. Írd meg a
> figala.toml fájlt, telepítsd az alkalmazást, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasás dátuma: 2026. december 24.

- [fly.toml-referencia](https://docs.fly.io/reference/configuration)
- [Titkok](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: létrehozás és csatlakozás](https://docs.fly.io/postgres/create-and-connect)
- [Feladatok ütemezése](https://docs.fly.io/blueprints/task-scheduling)
- [Saját domainek](https://docs.fly.io/networking/custom-domain)
