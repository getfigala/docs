---
description: Figala pull request-előnézetek: minden pull requesthez saját címmel és adatbázissal rendelkező környezet, védelem, forkok, alvó állapot és a korlátok.
nav: Előnézetek
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Előnézetek

Csatlakoztatott GitHub-repositoryval minden pull request saját környezetet kap. Ebben a pull request head ágából buildelt
szolgáltatások futnak saját címmel, és ha az éles környezetnek van adatbázisa, egy saját, üres adatbázissal. Amikor a pull
request lezárul, az előnézet és az adatbázisa törlődik. Az előnézetek a Pro, Business, Studio és Agency csomagban érhetők el.

| Mi | Érték |
|---|---|
| Környezet neve | `pr-<number>` |
| Cím | `<service>--<project>--pr-<number>.figala.app` |
| Méret | 384 MB memória az appnak, 128 MB az adatbázisnak |
| Egyszerre ébren | Pro projektenként 1, Business 3; Studio 2 és Agency 5 a teljes szervezetben |
| Alvás | 24 óra kérés nélküli időszak után; az első kérés felébreszti |

A pull request kap egy hozzászólást, amely a címmel és az állapottal frissül, valamint egy checket és egy GitHub-telepítést.

## Konfiguráció

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: az előnézet adatbázisa üresen indul (`empty`); a migrációidat és a seedelést a `predeploy` lépésben futtasd.
  Az éles adatok átmásolása egy előnézetbe még nem érhető el.
- `protection`: ki nyithat meg egy előnézetet. `none` (bárki, aki ismeri a címet), `figala-login` (a szervezet tagjai,
  belépés után) vagy `password` (a jelszót a `figala previews protect <pr> password --stdin` paranccsal állítsd be, soha
  ne a fájlban).

## Változók

Egy előnézet a szervezet, a projekt és a saját környezete változóit kapja meg, az éles környezetéit soha.
Az előnézetre szóló értékeket a `--scope environment --env pr-12` kapcsolókkal állítsd be, vagy projektszinten, ha minden előnézetre vonatkoznak.

## Forkokból érkező pull requestek

Forkból érkező pull requestnél semmi sem buildelődik, amíg egy tulajdonos vagy adminisztrátor jóvá nem hagyja: `figala previews approve <pr>`, az `approve_preview`
eszköz (egy embernek kell megerősítenie), vagy egy `/figala approve` hozzászólás egy ilyen felhasználóhoz kapcsolt GitHub-fiókból. Minden új commithoz
új jóváhagyás kell. Egy fork előnézete sem a szervezet, sem a projekt titkait nem kapja meg.

## Parancsok

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

MCP-vel: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Az előnézetek adatbázisairól nem
készül biztonsági mentés.
