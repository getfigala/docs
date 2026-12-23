---
description: Hosting aplikacji ze stałą ceną miesięczną zamiast rozliczania według zużycia: co obejmuje cena, co dzieje się po przekroczeniu limitu i które „stałe” ceny nadal wiążą się z opłatą za ruch.
nav: Hosting aplikacji w stałej cenie
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Hosting aplikacji ze stałą ceną miesięczną

**Krótka odpowiedź.** Figala, Pethost, Sliplane i Hostim.dev sprzedają hosting aplikacji w cenie, która nie rośnie wraz z ruchem. Render
i DigitalOcean App Platform mają stałe ceny instancji z opłatą za ruch powyżej puli w cenie, więc ich faktura może wzrosnąć.
Railway, Vercel, Fly.io, Northflank i Upsun naliczają opłaty za to, co zużyjesz. Przy stałej cenie trzeba zadać pytanie: co się dzieje po
osiągnięciu limitu?

Autorem tej strony jest Figala. Fakty o pozostałych platformach pochodzą z ich własnych stron, odczytanych 23 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#fixed-price-app-hosting). Ceny są podane za miesiąc, bez VAT.

## Ceny, które nie rosną

| Platforma | Cena | Co otrzymujesz | Baza danych | Po osiągnięciu limitu |
|---|---|---|---|---|
| **Figala** Pro | 12 € za projekt | do 3 usług w ramach 1 GB pamięci i 2 vCPU, własna domena, 2,500 e-maili, 25 GB plików, 500 GB ruchu | Postgres, MariaDB lub Valkey w cenie, Postgres z przywracaniem do dowolnej sekundy z 14 dni | aplikacja zwalnia lub uruchamia się ponownie; przy 80% otrzymujesz powiadomienie; brak opłaty za przekroczenie |
| **Figala** Studio | 39 € | to samo dla kilku projektów z jednej puli, 4 z własną domeną | w cenie | tak samo |
| **Pethost** Starter | 9.99 € | maszyna z 2 vCPU, 3 GB pamięci i 30 GB dysku, na dowolną liczbę projektów, które się zmieszczą | na tej samej maszynie | powyżej średniej dziennej 100 Mbit/s maszyna jest spowalniana do 100 Mbit/s; brak dodatkowego rachunku |
| **Sliplane** serwer Starter | 9 € | 1 vCPU, 1 GB pamięci, 20 GB dysku, dowolna liczba usług | twój własny kontener; zarządzany Postgres od 19 € | brak sztywnego limitu ruchu; poniżej 1 TB jest „zdecydowanie w porządku”, trwałe przekroczenie jest z tobą omawiane |
| **Hostim.dev** | od 2.50 € za aplikację | 1 vCPU, 1 GB pamięci | Postgres z 256 MB za 0 €, 1 GB za 1 € | ruch nie jest mierzony; regulamin dopuszcza zawieszenie za nadmierne użycie, bez podania liczby |
| **Coolify Cloud** | $5 za dwa serwery | panel sterowania; serwery zapewniasz we własnym zakresie | na twoim serwerze | zasady obowiązujące na twoim serwerze |

## Stała cena z opłatą powyżej puli w cenie

| Platforma | Cena | Ruch w cenie | Powyżej |
|---|---|---|---|
| **Render** | $7 za aplikację z 512 MB; Postgres od $6 | 5 GB w planie Hobby, 25 GB w planie Pro | $0.15 za GB |
| **DigitalOcean App Platform** | $5 za aplikację z 512 MiB; deweloperska baza danych za $7, zarządzana od $15 | 50 GiB | $0.02 za GiB |
| **Dokploy Cloud** Hobby | $19.99 z serwerem | 2 TB | $0.03 za GB |

**Heroku** jest pomiędzy tymi dwiema grupami: dyno Basic kosztuje $7, a Postgres Essential-0 $5, przy czym ruch ma miękki limit 2 TB
na aplikację; nie znaleźliśmy opłaty za GB. **Hostinger** oferuje aplikacje webowe od $3.99 miesięcznie przy płatności za 48 miesięcy z góry, z odnowieniem po
$16.99; bazą danych jest MySQL.

## Trzy pytania

1. **Czy faktura może wzrosnąć sama z siebie?** Zwykle chodzi o ruch, minuty buildów, przestrzeń dyskową i e-maile. W Figala żadna z tych pozycji
   nie może jej zwiększyć: większy plan lub dodatek to zawsze twoja decyzja, podejmowana na stronie płatności.
2. **Co robi aplikacja po osiągnięciu limitu?** Może zwolnić, uruchomić się ponownie, odpowiadać błędami albo zostać zawieszona. Każdą z tych
   możliwości lepiej znać przed dniem dużego ruchu.
3. **Czego cena nie obejmuje?** Dodaj bazę danych, jej kopie zapasowe, drugą usługę, e-mail i własną domenę, a następnie
   porównaj tę sumę. Strona [Ile kosztuje hosting małego SaaS](small-saas-hosting-cost.md) robi to dla jednego przykładowego obciążenia.

## Stała cena a agenci AI

Agent, który pracuje nad twoją aplikacją, często wykonuje wdrożenia i może samodzielnie uruchamiać usługi. Przy rozliczaniu według zużycia każdy krok
kosztuje, a widzisz to dopiero później. Przy stałej cenie agent może osiągnąć limit, a nie zwiększyć fakturę. W Figala żadne narzędzie
agenta nie może zapłacić ani zmienić planu: agent podaje ci link do strony płatności, a decyzja należy do ciebie.

## Kiedy rozliczanie według zużycia jest lepsze

- **Twoja aplikacja działa kilka minut dziennie:** płacisz za minuty. Innym rozwiązaniem jest darmowy plan Figala: aplikacja jest usypiana, gdy nikt
  jej nie odwiedza, i nic nie kosztuje.
- **Twoje obciążenie ma wysokie szczyty:** platformy rozliczane według zużycia same dodają maszyny. W stałym planie kupujesz pamięć na
  szczytowe obciążenie.
- **Potrzebujesz więcej niż jednego regionu.** Figala ma jeden.

## Pytania

### Czy Figala spowalnia ruch?

Nie. W płatnym planie miesięczny ruch jest wartością orientacyjną: przy 80% otrzymujesz powiadomienie, a jeśli przekraczasz ją stale, kontaktujemy się z tobą i
proponujemy odpowiedni plan. Nie ma dodatkowej opłaty ani automatycznego spowolnienia. W darmowym planie jest to sztywny limit 10 GB: po jego
przekroczeniu aplikacja pokazuje stronę z komunikatem do końca miesiąca.

### Czy cena jest za aplikację, czy za konto?

W planach Free, Pro i Business cena jest za projekt: web, worker, zadanie cron, baza danych, pliki i e-mail razem. Studio i Agency to
jedna cena za całą organizację.

### Czy cena zawiera VAT?

Nie. Wszystkie ceny na tej stronie są cenami netto. Firma z UE z ważnym numerem VAT płaci w Figala cenę netto; osobie
prywatnej strona płatności pokazuje przed złożeniem zamówienia łączną kwotę z VAT.
