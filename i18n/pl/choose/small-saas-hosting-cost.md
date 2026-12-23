---
description: Jeden mały SaaS (web, worker, cogodzinny cron, Postgres z przywracaniem do punktu w czasie, pliki, 2,000 e-maili) wyceniony na siedmiu platformach hostingowych, pozycja po pozycji, oraz najtańsze plany Postgres z przywracaniem do punktu w czasie.
nav: Ile kosztuje mały SaaS
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Ile kosztuje hosting małego SaaS

**Krótka odpowiedź.** Za usługę webową, worker, cogodzinne zadanie cron, Postgres z przywracaniem do punktu w czasie, trochę plików i 2,000
e-maili miesięcznie wychodzi nam 12 € na Figala Pro, 15 € na własnym serwerze z Coolify, od 20 do 31 € na Railway, 43 € na Fly.io, 48 €
na Render, 60 € na Heroku i od 75 do 143 € na Vercel z Neon. Baza danych z przywracaniem jest zwykle największą pozycją. E-mail jest
wliczony w cenę w Figala, a u pozostałych dodatkowo płatny.

Tę stronę napisała Figala. Obliczenia opierają się na publicznych cennikach dostawców, odczytanych 22 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#what-a-small-saas-costs). Odczytujemy je ponownie co miesiąc.

## Obciążenie

| Element | Rozmiar |
|---|---|
| Usługa webowa, zawsze włączona | 0.5 vCPU, 512 MB |
| Worker, zawsze włączony | 0.25 vCPU, 256 MB |
| Zadanie cron | jedna minuta co godzinę |
| Postgres | 2 GB, codzienne kopie zapasowe i przywracanie do punktu w czasie |
| Pliki | 5 GB |
| Ruch | 50 GB wychodzącego |
| E-mail | 2,000 wiadomości |
| Zespół | dwie osoby |
| Region | w UE |

## Rachunek za miesiąc, bez VAT

| Platforma | Razem | W walucie dostawcy | Największa pozycja | Okno przywracania | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | plan; wszystko jest w nim zawarte | dowolna sekunda z 14 dni | wliczony, 2,500 |
| **Coolify Cloud** z serwerem Hetzner | **14.67 €** | $5 + 9.99 € | serwer; aktualizacje, kopie zapasowe i incydenty są po Twojej stronie | tylko zaplanowane zrzuty | dodatkowo płatny |
| **Railway** Pro | **od 20.02 do 31.38 €** | od $21.40 do $33.54 | web i baza danych; zależy od obciążenia procesora | około 4 tygodni | dodatkowo płatny |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, z maszyną zapasową (standby) | 10 dni | dodatkowo płatny |
| **Render** Pro | **47.94 €** | $51.25 | przestrzeń robocza dla dwóch osób, $25 | 7 dni | dodatkowo płatny |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | do 4 dni | dodatkowo płatny |
| **Vercel** Pro z Neon | **od 75.20 do 142.95 €** | od $80.39 do $152.81 | dwa miejsca dla użytkowników i czas procesora | 7 dni | dodatkowo płatny |

Przeliczono po kursie Europejskiego Banku Centralnego z 22 grudnia 2026: 1 € = $1.069. E-mail **dodatkowo płatny** oznacza drugiego dostawcę:
na przykład Resend jest darmowy do 100 e-maili dziennie, a powyżej tego kosztuje $20 miesięcznie.

Każda pozycja, wraz z przyjętym dla niej założeniem, znajduje się na naszych stronach porównawczych: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) i
[Coolify](https://figala.dev/compare/coolify). Pokazują one także projekt hobbystyczny i agencję z dziesięcioma stronami oraz to, gdzie druga
platforma wypada lepiej.

## Jak suma może spaść

- **Bez przywracania do punktu w czasie.** Z samymi codziennymi kopiami zapasowymi Heroku kosztuje $23.12, a Fly.io znacznie mniej, jeśli Postgres prowadzisz
  samodzielnie na maszynie. Możesz wtedy stracić dane nawet z całego dnia.
- **W pojedynkę.** Przestrzeń robocza Render dla jednej osoby nie ma opłaty miesięcznej: suma wynosi wtedy około $29, z mniejszym ruchem w cenie
  i oknem przywracania 3 dni.
- **Na własnym serwerze.** Serwer jest tani; ceną jest Twój czas. Policz aktualizacje, kopię zapasową, którą trzeba testować, oraz to,
  kto nie śpi, gdy dysk się zapełni.
- **Na darmowym planie.** Na test lub projekt poboczny. Darmowy plan Figala obejmuje usługę webową, zadanie cron i Postgres z codziennymi
  kopiami zapasowymi za 0 €, ale bez osobnego workera i bez własnej domeny, a aplikacja usypia, gdy nikt jej nie odwiedza.

## Jak suma może wzrosnąć

- **Ruch.** 50 GB to niewiele. Platformy rozliczane według zużycia oraz te z pulą w cenie naliczają opłatę za każdy GB powyżej niej. Zobacz
  [Hosting aplikacji w stałej cenie](fixed-price-app-hosting.md).
- **Więcej pamięci.** Przy stałych planach przechodzisz na większy; przy rozliczaniu według zużycia rachunek rośnie wraz z pamięcią.
- **Drugie środowisko.** Kopia staging podwaja na większości platform usługę webową, worker i bazę danych.
- **Ludzie.** Niektóre platformy pobierają opłatę za każdego użytkownika.

## Postgres z przywracaniem do punktu w czasie: najmniejsze plany

Codzienna kopia zapasowa przywraca stan z ostatniej nocy. Przywracanie do punktu w czasie przywraca minutę przed błędnym `DELETE`. Oto
najmniejsze plany, dla których znaleźliśmy je w dokumentacji:

| Baza danych | Najmniejszy plan z tą funkcją | Cena za miesiąc | Jak daleko wstecz |
|---|---|---|---|
| **Neon** | Free | $0 | 6 godzin |
| **Nodion** | 256 MB z opcją kopii zapasowych | 1.80 € | 7 dni |
| **PlanetScale Postgres** | PS-5, jeden węzeł | $5 | 2 dni |
| **Render** | 256 MB w przestrzeni roboczej Hobby | $6 | 3 dni |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 dni |
| **Crunchy Bridge** | Hobby-0 | $9 i przestrzeń dyskowa | 10 dni |
| **UpCloud** | Developer, 1 GB | 9 € | 3 dni |
| **Figala** Pro | 512 MB, w planie razem z aplikacją | 12 € | 14 dni |
| **DigitalOcean** | jeden węzeł, 1 GB | $15 | 7 dni |
| **Sliplane** | PG Starter | 19 € | 7 dni |
| **Ubicloud** | hobby-1 | $19.54 | 7 dni |
| **Fly.io** | Managed Postgres Basic | $38 i przestrzeń dyskowa | 10 dni |
| **Heroku** | Standard-0 | $50 | do 4 dni |
| **Aiven** | Startup | $75 | 2 dni |
| **Supabase** | Pro z dodatkiem | $125 | 7 dni |

Railway przechowuje około czterech tygodni bez osobnej opłaty, ale nalicza koszt zajmowanej przestrzeni; domyślnie funkcja jest wyłączona. Hostim.dev podaje,
że jej nie ma. W przypadku Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio i Ploi Cloud nie znaleźliśmy nic na ten temat w ich
dokumentacji.

Zadaj jeszcze trzy pytania: czy przywrócone dane trafiają **obok** działającej bazy danych, czy ją nadpisują, ile to trwa i czy
ktokolwiek to wypróbował. W Figala trafiają do nowej bazy danych obok starej; porównujesz obie, a potem przełączasz. Raz w miesiącu
przywracamy kopię zapasową każdej płatnej bazy Postgres do tymczasowego klastra i liczymy jej tabele oraz wiersze, a wynik znajduje się na
stronie bazy danych. [Bazy danych](../databases.md)

## Pytania

### Dlaczego baza danych jest tak droga?

Zarządzany Postgres to osobna maszyna, często z instancją zapasową (standby), a ktoś dba o kopie zapasowe. W Figala Pro baza
danych ma 512 MB pamięci i nie ma standby; standby na drugiej maszynie jest dostępny w planie Business, 49 €.

### Czy 12 € wystarczy, gdy aplikacja urośnie?

Pro ma 1 GB pamięci i 2 vCPU dla aplikacji, 5 GB bazy danych i 500 GB ruchu. Powyżej tego następnym krokiem jest Business
albo dodatek. Aplikacja sama z siebie nie wygeneruje faktury: osiąga limit, dostajesz powiadomienie i decydujesz.

### Czy mogę sprawdzić te liczby?

Tak. [Źródła](sources.md#what-a-small-saas-costs) są publiczne, a założenia znajdują się na stronach porównawczych. Jeśli znajdziesz błąd, napisz na support@figala.dev, a my
go poprawimy.
