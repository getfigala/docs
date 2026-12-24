---
description: Podłącz własną domenę do aplikacji w Figala: rekordy DNS, ustawianie ich u dostawcy DNS, domena główna (apex), przenoszenie działającej domeny bez przestoju oraz kroki dla poszczególnych dostawców DNS (Cloudflare, INWX, Rackhost i inni).
nav: Własne domeny
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Własne domeny

Każda aplikacja ma adres w domenie `figala.app`. Aby udostępnić ją pod własną domeną, dodaj domenę i ustaw dwa rekordy u swojego
dostawcy DNS. Figala wystawia certyfikat i go odnawia; swoją strefą DNS zarządzasz samodzielnie, my tylko podajemy, co
ustawić.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Wynik polecenia podaje nazwę Twojego dostawcy DNS i link do jego strony DNS. Przez MCP: `add_domain`, potem `domain_status`. W `figala.toml`: `domains = ["www.example.com"]` w usłudze.

## Rekordy

| Typ | Nazwa | Wartość | Po co |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (z wyniku polecenia) | potwierdza, że domena należy do Ciebie |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (adres docelowy projektu, z wyniku polecenia) | kieruje ruch do Figala |

Figala sprawdza rekordy co minutę za pomocą trzech publicznych resolverów, a później rzadziej. Gdy oba są prawidłowe,
certyfikat zostaje wystawiony, a domena zaczyna działać; u dostawcy DNS, który szybko publikuje zmiany, od ustawienia
CNAME do działania HTTPS minęły 3 minuty (2026-11-06). Jeśli coś się nie zgadza, `figala domains status` wskazuje, o który rekord chodzi i co DNS pokazuje
zamiast niego.

- Usuń stary rekord `A` lub `AAAA` o tej samej nazwie. Rekord `CAA` musi zezwalać na jeden z urzędów: `letsencrypt.org`,
  `pki.goog`, `ssl.com` lub `digicert.com`; w przeciwnym razie nie da się wystawić certyfikatu, a status o tym informuje.
- Rekord TXT `_acme-challenge` pozostały po poprzednim hostingu może zablokować certyfikat; usuń go.
- Rekordy poczty (MX, SPF, DKIM, DMARC) pozostają nienaruszone.

## Ustawianie rekordów u dostawcy

Figala sprawdza serwery nazw domeny i rozpoznaje na ich podstawie 35 dostawców DNS. Strona domeny w panelu,
`figala domains add` i `add_domain` podają wtedy:

- nazwę dostawcy i link do strony, na której jego klienci edytują rekordy DNS;
- nazwy rekordów w takiej postaci, jakiej wymagają edytory DNS, bez domeny (`www` i `_figala.www`; `@` oznacza samą
  domenę);
- to, co jest specyficzne dla danego dostawcy, na przykład że wymaga kropki na końcu wartości `CNAME`.

### Jednym kliknięciem

[Domain Connect](https://www.domainconnect.org/) to otwarty standard, który obsługują Cloudflare, GoDaddy, IONOS, Vercel i inni
dostawcy. Jeśli dostawca zatwierdził szablon Figala, przycisk przenosi Cię na stronę samego dostawcy. Tam
logujesz się, widzisz rekordy i je zatwierdzasz. Figala nigdy nie widzi Twojego hasła, nie uzyskuje dostępu do Twojej strefy DNS i
nie może później niczego w niej zmienić. Link jest podpisany, a dostawca sprawdza podpis względem klucza publicznego we
własnym DNS Figala.

> [!NOTE]
> Szablony Figala są gotowe, ale nie działają jeszcze u żadnego dostawcy (24 grudnia 2026): każdy dostawca najpierw je weryfikuje.
> Dopóki dostawca ich nie ma, zamiast przycisku pojawiają się link do jego strony DNS i rekordy. Figala za każdym razem pyta dostawcę,
> więc przycisk pojawi się sam, gdy szablon zacznie u niego działać.

Jedno kliknięcie dotyczy subdomen, w tym `www`. Domena główna (apex) i przeniesienie z `--migration` wymagają poniższych kroków.

## Domena główna (apex) (example.com)

Katalog główny strefy nie może mieć rekordu CNAME, więc obsługa domeny głównej (apex) zależy od tego, co oferuje Twój dostawca DNS. Figala rozpoznaje
dostawcę na podstawie serwerów nazw i podaje odpowiednie rekordy.

| Twój dostawca DNS | Rekordy |
|---|---|
| ma ALIAS lub CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | `ALIAS` (lub spłaszczony `CNAME`) do tego samego adresu docelowego, rekord TXT `_figala` i jeszcze jeden rekord TXT podany w wyniku polecenia |
| nie ma | dwa rekordy `A` do adresów edge Figala: tryb `redirect` przekierowuje `example.com` na `www.example.com`, tryb `serve` udostępnia aplikację pod tą domeną |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Tryby z rekordami `A` nie są jeszcze dostępne. Do tego czasu używaj `www.example.com` jako głównego adresu albo przenieś
> DNS domeny do dostawcy z obsługą ALIAS (wystarczy darmowe konto Cloudflare); rekordy poczty pozostają bez zmian.

## Przenoszenie działającej domeny bez przestoju

Jeśli domena obsługuje teraz stronę w innym miejscu, dodaj ją z opcją `--migration`. Figala najpierw podaje rekordy TXT i wystawia
certyfikat, zanim przełączysz ruch; CNAME (lub ALIAS) zmieniasz na końcu, a nowy hosting odpowiada z ważnym certyfikatem
od pierwszego żądania.

```bash
figala domains add www.example.com --migration
```

## Według dostawcy DNS

### Cloudflare

- Ruch dla rekordu `CNAME` może przechodzić przez proxy (pomarańczowa chmura). Wtedy Twoja własna strefa Cloudflare znajduje się przed edge Figala, a niektóre
  ustawienia Twojej strefy (pamięć podręczna, reguły) są stosowane przed naszymi.
- Domena główna (apex) działa dzięki CNAME flattening: dodaj `example.com` jako `CNAME`.
- Pomiar z 2026-11-06 (jedno konto): domena działała z HTTPS po 150 sekundach.

### INWX

- Domena główna (apex) używa rekordu `ALIAS` razem z dodatkowym rekordem TXT podanym w wyniku polecenia; bez tego rekordu TXT
  domena nie zaczęła działać, a z nim zaczęła w niecałe 2 minuty (2026-11-06).
- Rekordy MX i SPF w domenie głównej (apex) pozostają obok rekordu ALIAS.
- Przekierowanie „URL redirect” w INWX odpowiada tylko po `http`: `https://example.com` by się nie otworzyło, więc Figala go nie używa.

### Rackhost

- Serwery nazw `ns1-4.dns24.hu`. Dodaj `CNAME` i `TXT` dla subdomeny w edytorze DNS; pomiar z
  2026-11-06: domena działała z HTTPS po 373 sekundach.
- Domena główna (apex): Rackhost nie ma rekordu ALIAS, więc użyj `www` albo przenieś DNS (zobacz uwagę powyżej).

### Inni dostawcy

Rekordy `CNAME` i `TXT` działają u każdego dostawcy. Większość edytorów wymaga nazwy bez domeny (`www` i
`_figala.www`) i w takiej postaci podaje ją wynik polecenia; `figala domains status` pokazuje, co odpowiada DNS, więc możesz sprawdzić, czy
rekord trafił pod właściwą nazwę.

## Limity

- Własne domeny są dostępne w płatnym planie: Pro 1 (więcej z dodatkiem +1 domena), Business 5; darmowy plan nie obejmuje żadnej,
  a jego aplikacja jest dostępna pod adresem `<name>.figala.app`. Domena wraz z `www` i pozostałymi subdomenami liczy się jako jedna.
- Domena należy do jednego projektu. Po usunięciu jest zarezerwowana dla Twojej organizacji przez 30 dni, aby nikt inny nie mógł
  jej w tym czasie przejąć.
- Dodanie domeny podczas wdrożenia przed zalogowaniem się nie jest możliwe: najpierw przejmij aplikację ([Wdrożenie przed zalogowaniem się](claim.md)).
