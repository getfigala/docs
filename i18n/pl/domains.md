---
description: Podłącz własną domenę do aplikacji w Figala: rekordy DNS, domena główna (apex), przeniesienie działającej domeny bez przestoju oraz kroki dla poszczególnych dostawców DNS (Cloudflare, INWX, Rackhost i inni).
nav: Własne domeny
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Własne domeny

Każda aplikacja ma adres w domenie `figala.app`. Aby udostępnić ją pod własną domeną, dodaj domenę i ustaw dwa rekordy u swojego
dostawcy DNS. Figala wystawia certyfikat i go odnawia. Strefą DNS zarządzasz sam, a my podajemy tylko, co w niej
ustawić.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Przez MCP: `add_domain`, a potem `domain_status`. W `figala.toml`: `domains = ["www.example.com"]` w usłudze.

## Rekordy

| Typ | Nazwa | Wartość | Po co |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (z wyniku polecenia) | potwierdza, że domena należy do ciebie |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (cel projektu, z wyniku polecenia) | kieruje ruch do Figala |

Figala sprawdza rekordy co minutę za pomocą trzech publicznych resolverów, a potem rzadziej. Gdy oba są poprawne,
wystawiany jest certyfikat i domena zaczyna działać na żywo. U dostawcy DNS, który szybko publikuje zmiany, od ustawienia
CNAME do działającego HTTPS minęły 3 minuty (2026-11-06). Jeśli coś jest nie tak, `figala domains status` pokazuje, którego rekordu to
dotyczy i co zamiast tego zwraca DNS.

- Usuń stary rekord `A` lub `AAAA` o tej samej nazwie. Rekord `CAA` musi dopuszczać jeden z wystawców: `letsencrypt.org`,
  `pki.goog`, `ssl.com` lub `digicert.com`. W przeciwnym razie nie da się wystawić certyfikatu, o czym informuje status.
- Rekord TXT `_acme-challenge` pozostały po poprzednim hostingu może blokować wystawienie certyfikatu. Usuń go.
- Rekordy poczty (MX, SPF, DKIM, DMARC) pozostają nienaruszone.

## Domena główna (apex): example.com

Korzeń strefy nie może mieć rekordu CNAME, więc konfiguracja domeny głównej zależy od tego, co oferuje twój dostawca DNS. Figala rozpoznaje
dostawcę po serwerach nazw i podaje odpowiednie rekordy.

| Twój dostawca DNS | Rekordy |
|---|---|
| obsługuje ALIAS lub spłaszczanie CNAME (Cloudflare, INWX, Namecheap, Gandi) | rekord `ALIAS` (lub spłaszczony `CNAME`) wskazujący ten sam cel, rekord TXT `_figala` oraz jeszcze jeden rekord TXT podany w wyniku polecenia |
| nie obsługuje | dwa rekordy `A` wskazujące adresy edge Figala: tryb `redirect` przekierowuje `example.com` na `www.example.com`, a tryb `serve` udostępnia pod tym adresem aplikację |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Tryby z rekordami `A` nie są jeszcze dostępne. Do tego czasu używaj `www.example.com` jako adresu głównego albo przenieś
> DNS domeny do dostawcy obsługującego ALIAS (wystarczy darmowe konto Cloudflare). Rekordy poczty pozostają bez zmian.

## Przeniesienie działającej domeny bez przestoju

Jeśli domena obsługuje obecnie stronę w innym miejscu, dodaj ją z opcją `--migration`. Figala najpierw podaje rekordy TXT i wystawia
certyfikat, zanim przełączysz ruch. CNAME (lub ALIAS) zmieniasz na samym końcu, a nowy host odpowiada z ważnym certyfikatem
już od pierwszego żądania.

```bash
figala domains add www.example.com --migration
```

## Poszczególni dostawcy DNS

### Cloudflare

- Rekord `CNAME` może działać w trybie proxy (pomarańczowa chmurka). Wtedy twoja własna strefa Cloudflare znajduje się przed edge Figala, a niektóre
  ustawienia twojej strefy (pamięć podręczna, reguły) są stosowane przed naszymi.
- Domena główna działa dzięki spłaszczaniu CNAME: dodaj `example.com` jako rekord `CNAME`.
- Pomiar z 2026-11-06 (jedno konto): domena działała na żywo z HTTPS po 150 sekundach.

### INWX

- Domena główna używa rekordu `ALIAS` wraz z dodatkowym rekordem TXT podanym w wyniku polecenia. Bez tego rekordu TXT
  domena nie zaczęła działać, a z nim zaczęła działać w niecałe 2 minuty (2026-11-06).
- Rekordy MX i SPF w domenie głównej pozostają obok rekordu ALIAS.
- Funkcja „URL redirect” w INWX odpowiada tylko przez `http`. Adres `https://example.com` by się nie otworzył, dlatego Figala z niej nie korzysta.

### Rackhost

- Serwery nazw: `ns1-4.dns24.hu`. Rekordy `CNAME` i `TXT` dla subdomeny dodaj w edytorze DNS. Pomiar z
  2026-11-06: domena działała na żywo z HTTPS po 373 sekundach.
- Domena główna: Rackhost nie obsługuje ALIAS, więc użyj `www` albo przenieś DNS (patrz uwaga powyżej).

### Inni dostawcy

Rekordy `CNAME` i `TXT` działają u każdego dostawcy. Niektóre edytory wymagają nazwy bez domeny (`www` i
`_figala.www`). `figala domains status` pokazuje, co odpowiada DNS, więc widzisz, czy rekord trafił pod właściwą
nazwę.

## Limity

- Własne domeny są dostępne w płatnych planach: Pro: 1 (więcej z dodatkiem +1 domena), Business: 5. Plan darmowy nie obejmuje żadnej domeny,
  a jego aplikacja działa pod adresem `<name>.figala.app`. Domena wraz z `www` i pozostałymi subdomenami liczy się jako jedna.
- Domena należy do jednego projektu. Po usunięciu jest przez 30 dni zarezerwowana dla twojej organizacji, aby nikt inny nie mógł
  jej w tym czasie przejąć.
- Nie można dodać domeny podczas wdrożenia przed zalogowaniem. Najpierw przejmij aplikację ([Wdrożenie przed zalogowaniem](claim.md)).
