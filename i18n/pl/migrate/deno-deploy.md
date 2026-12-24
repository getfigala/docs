---
description: Przenieś aplikację z Deno Deploy na Figala, zanim usługa zostanie wyłączona w kwietniu 2027: Deno.serve bez zmian, Deno KV do Postgres za pomocą przetestowanego skryptu kopiującego, Deno.cron jako usługa cron, zmienne, baza danych Prisma Postgres i domena.
nav: Z Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migracja z Deno Deploy

Deno Deploy zostanie wyłączone w kwietniu 2027: 9 października 2026 zespół Deno ogłosił, że dołącza do Cloudflare i że Deno Deploy
będzie działać jeszcze przez sześć miesięcy. Płacący klienci otrzymują od zespołu pomoc w przejściu na Cloudflare Workers. Jeśli wolisz zachować proces
serwera i `Deno.serve`, oto droga do Figala: aplikacja działa w kontenerze z tym samym środowiskiem uruchomieniowym Deno.

Stara aplikacja obsługuje Twoich użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisał zespół Figala; to, co mówi
o Deno Deploy, zostało odczytane z własnej dokumentacji Deno 24 grudnia 2026 ([źródła](#sources)). Tego samego dnia wdrożyliśmy przykładową aplikację z tej strony wraz z jej bazą danych
i uruchomiliśmy w kontenerze polecenie jej nocnego zadania.

## 1. Napisz figala.toml

Kod, który odpowiada na żądania, pozostaje bez zmian. Wywołanie `Deno.serve(handler)` nasłuchuje na porcie 8000, więc podaj Figala ten port. Ustawienia
pochodzą z klucza `deploy` w Twoim `deno.json` albo z konfiguracji aplikacji w panelu:

| W Deno Deploy | W `figala.toml` |
|---|---|
| Entrypoint | `start`, z jawnie wypisanymi uprawnieniami |
| Arguments | na końcu `start` |
| Install command, Build command | `build`; pomiń, jeśli wykryte polecenie jest właściwe |
| Pre-deploy command | `predeploy` |
| App directory | `root` |
| `Deno.cron()` | usługa z `type = "cron"` |
| Prisma Postgres | `[databases.db]` z `engine = "postgres"` |
| Deno KV | tabela w tej samej bazie danych Postgres ([krok 3](#3-replace-deno-kv)) |
| Sekrety, zmienne środowiskowe | `figala env set KEY=value` |
| Timelines (production, branch, preview) | środowisko produkcyjne oraz [podglądy](../previews.md) dla pull requestów (od planu Pro wzwyż) |

Kompletny przykład, aplikacja z bazą danych, migracją i nocnym zadaniem:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie `npx figala deploy`. W Deno Deploy środowisko uruchomieniowe ma stały zestaw flag; tutaj polecenie należy do Ciebie, więc nadaj to, czego aplikacja potrzebuje
(na przykład `--allow-read` dla plików), i nic więcej.

## 2. Przenieś zmienne

Skopiuj jawne wartości z sekcji **Environment Variables** aplikacji do pliku `.env`. Deno Deploy nie pokazuje sekretu ponownie
po jego utworzeniu: weź sekrety z miejsca, z którego pochodzą, albo utwórz nowe. Pomiń `DATABASE_URL` i wartości `PG*`, które pochodzą z
własnej bazy danych projektu w Figala. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. `Deno.env.get` odczytuje je tak jak wcześniej. Kod, który odczytuje `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` lub `DENO_TIMELINE`, wymaga Twojej własnej wartości. Po zakończeniu usuń plik `.env`.

## 3. Zastąp Deno KV

Pomiń ten krok, jeśli aplikacja nie wywołuje `Deno.openKv`. Wpisy trafiają do jednej tabeli Postgres, a mały moduł udostępnia kodowi
wywołania, których już używa: `get`, `set` z `expireIn`, `delete` oraz `list` według prefiksu.

`migrate.ts`, polecenie uruchamiane przed wdrożeniem, tworzy tabelę:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` zastępuje wiersz `const kv = await Deno.openKv()`; zaimportuj z niego `kv`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Oba pliki importują `postgres`, więc dodaj go do `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

Czego to nie obejmuje: transakcja `atomic()` staje się transakcją SQL (`sql.begin`), licznik staje się jedną instrukcją `update`, a
`watch` i kolejki wymagają osobnego zaprojektowania. `list` sortuje klucze jako tekst, więc liczba 10 występuje przed 9.

Wygasłe wiersze są ukryte przed kodem, a nocne zadanie z przykładu je usuwa. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Skopiuj wpisy

Wdróż aplikację raz, aby tabela istniała. Następnie uruchom ten skrypt na swoim komputerze. `kv-to-postgres.ts`:

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

Token dostępu tworzy się w ustawieniach organizacji w Deno Deploy; dzięki `read` nie trafia on do historii powłoki. `figala run`
przekazuje skryptowi `DATABASE_URL` aplikacji przez tunel; niczego nie trzeba wystawiać do internetu. Skrypt wypisuje, ile wpisów skopiował, i możesz uruchomić go
ponownie: wpis, który już istnieje, zostaje nadpisany. Deno KV nie informuje, kiedy wpis wygasa, więc skopiowane wpisy pozostają, dopóki ich nie ustawisz lub nie usuniesz.

Uruchomiliśmy skrypt na lokalnej bazie danych Deno KV z 305 wpisami (ciągi znaków, liczby, daty, liczniki, bajty); powyższy adres to ten,
który Deno podaje w dokumentacji dla swoich hostowanych baz danych.

## 4. Skopiuj bazę danych Postgres

Na stronie bazy danych w Deno Deploy skopiuj parametry połączenia (`DATABASE_URL`) produkcyjnej bazy danych. Następnie na swoim komputerze:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z Twojego komputera na bazie danych Figala przez tunel; niczego nie trzeba wystawiać do
internetu. Potem porównaj liczbę wierszy w najważniejszych tabelach: `figala db query "select count(*) from users"`.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Skopiuj raz na potrzeby testów i ponownie tuż przed przełączeniem, do
świeżej bazy danych.

## 5. Zamień Deno.cron na usługę cron

`Deno.cron()` wymaga działającego procesu. W darmowym planie aplikacja usypia, gdy nikt jej nie odwiedza, więc harmonogram wewnątrz aplikacji by się nie uruchomił. Przenieś
treść funkcji obsługi do osobnego pliku i przydziel mu usługę, tak jak `cleanup` w przykładzie. Harmonogram jest w UTC i ma te same pięć pól. `backoffSchedule` nie ma
odpowiednika: nieudane uruchomienie nie jest powtarzane aż do następnego terminu, więc jeśli ma to znaczenie, ponawiaj próby wewnątrz skryptu. Jedno uruchomienie może trwać do godziny.

Darmowy plan obejmuje jedno zadanie cron. Większa liczba zadań musi albo współdzielić skrypt, albo wymaga planu Pro.

## 6. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp
rekordy Deno Deploy tymi, które wypisuje Figala, i usuń stary rekord `_acme-challenge`. Linki do adresu `*.deno.net` wymagają zmiany na nowy adres.

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Samo środowisko uruchomieniowe Deno.** Zespół Deno obiecał rok comiesięcznych wydań z poprawkami błędów i aktualizacjami bezpieczeństwa od października 2026; po
  tym czasie przestaje je rozwijać, a kod pozostaje otwarty. Jeśli później zechcesz z niego zrezygnować, aplikacja Hono działa na Node z `@hono/node-server`, w
  tej samej usłudze.
- **Jeden region**, Norymberga w Niemczech. Dane są przechowywane tam; Deno KV trzyma swoją kopię główną w Wirginii Północnej.
- **Stała cena za projekt.** Pro kosztuje €12 miesięcznie bez VAT za maksymalnie 3 usługi w 1 GB pamięci, wraz z bazą danych
  ([cennik](https://figala.dev/pricing.md)).
- **Darmowy plan** obejmuje jedną usługę webową, jedno zadanie cron i bazę danych Postgres bez karty, także do użytku komercyjnego; aplikacja usypia po 15
  minutach bez żądań.
- **E-mail** jest częścią platformy: [e-mail aplikacji](../email.md) przez SMTP.

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Deno Deploy na Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/deno-deploy.md. Napisz
> figala.toml, zastąp Deno KV i Deno.cron, jeśli aplikacja ich używa, wdróż ją i powiedz mi, zanim skopiujesz dane lub zmienisz DNS.

<!-- /prompt -->

## Źródła {#sources}

Odczytane 24 grudnia 2026:

- [Deno dołącza do Cloudflare](https://deno.com/blog/cloudflare) (9 października 2026) oraz komunikat w [dokumentacji Deno Deploy](https://docs.deno.com/deploy/)
- [Buildy i konfiguracja aplikacji](https://docs.deno.com/deploy/reference/builds/)
- [Zmienne środowiskowe i konteksty](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), z regionami i dostępem z zewnątrz
- [Bazy danych](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domeny](https://docs.deno.com/deploy/reference/domains/)
