---
description: Trzynaście platform hostingu aplikacji działających w Europie, porównanych według firmy, która za nimi stoi, właściciela serwerów, kopii zapasowych Postgres, zadań w tle i ceny wejściowej z bazą danych.
nav: Europejski hosting aplikacji
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Porównanie europejskich platform hostingu aplikacji

**Krótka odpowiedź.** Jeśli aplikacja z bazą danych musi pozostać w UE, sprawdź Scalingo i Clever Cloud (Francja), Sliplane
i Nodion (Niemcy), Upsun i Scaleway (Francja), Zerops (Czechy) oraz Figala (brytyjska firma z serwerami w
Niemczech). Jeśli serwery nie mogą należeć do amerykańskiej firmy, sprawdź najpierw Scalingo, Clever Cloud w Paryżu, Sliplane i
Hostim.dev i poproś je o pełną listę dalszych podmiotów przetwarzających. Współdzielona platforma Northflank działa w Google Cloud i
Azure, a Figala korzysta w warstwie edge z Cloudflare, firmy amerykańskiej.

Autorem tej strony jest Figala. Informacje o pozostałych platformach pochodzą z ich własnych stron, przeczytanych 23 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#european-app-hosting). „Nieudokumentowane” oznacza, że nie znaleźliśmy żadnej informacji, a nie, że odpowiedź brzmi „nie”.

## Kto prowadzi platformę i na czyich serwerach

| Platforma | Firma | Gdzie działają aplikacja i baza danych | Czyje serwery | Umowa powierzenia przetwarzania danych |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Wielka Brytania | Norymberga, Niemcy | netcup (Niemcy); Cloudflare (USA) w warstwie edge oraz do przechowywania plików i kopii zapasowych w swojej jurysdykcji UE | [publiczna](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Francja | Francja | 3DS Outscale (Francja) | publiczna |
| **Clever Cloud** | Clever Cloud SAS, Francja | Paryż i inne regiony, także poza Europą | własne w Paryżu; gdzie indziej OVHcloud, Scaleway, Ionos i inne | publiczna |
| **Sliplane** | Sliplane GmbH, Niemcy | Niemcy, Finlandia, także USA i Singapur | Hetzner w Europie | publiczna |
| **Nodion** | Nodion GmbH, Niemcy | Frankfurt, także USA i Singapur | Leaseweb | w panelu |
| **Hostim.dev** | HOSTIM.DEV UG, Niemcy | Falkenstein, Niemcy | Hetzner | publiczna |
| **Pethost** | jednoosobowa działalność gospodarcza zarejestrowana w Polsce | w UE, miejsce nie jest podane | podawane na życzenie | nieudokumentowane |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Francja | Paryż, Amsterdam, Warszawa, Mediolan | własne | publiczna |
| **Upsun** | Platform.sh SAS, Francja | wybierane osobno dla każdego projektu | AWS, Google Cloud, Azure, IBM Cloud lub OVHcloud | publiczna |
| **Northflank** | Northflank Ltd, Wielka Brytania | kilka regionów europejskich | Google Cloud; Azure dla darmowego planu; możliwe jest użycie własnego konta w chmurze | nieudokumentowane |
| **Zerops** | Zerops s.r.o., Czechy | Praga, także USA | vshosting w Pradze | publiczna |
| **Ploi Cloud** | Ploi Cloud B.V., Holandia | Amsterdam, Frankfurt, Londyn, także USA | UpCloud (Finlandia) | nie sprawdzono |
| **Deploio** | Nine Internet Solutions AG, Szwajcaria | Szwajcaria | własne | nie sprawdzono |

## Baza danych, zadania, e-mail i cena

Cena obejmuje jedną aplikację, która nigdy nie jest usypiana, z pamięcią od 512 MB do 1 GB, oraz najmniejszą zarządzaną bazę Postgres, która nie jest darmową
bazą testową, miesięcznie, bez VAT. Poza Figala, Pethost i wierszami z jedną ceną jest to nasza własna suma cen z cenników.

| Platforma | Kopie zapasowe Postgres | Worker i cron | E-mail z aplikacji | Aplikacja i Postgres |
|---|---|---|---|---|
| **Figala** Pro | do dowolnej sekundy z ostatnich 14 dni, w cenie | tak, jedno i drugie | 2,500 miesięcznie w cenie | 12 €, z własną domeną |
| **Scalingo** | codziennie oraz do punktu w czasie (7 dni w planie Starter), w cenie | tak; kontenery harmonogramu są płatne | nie jest w cenie | 21.60 € |
| **Clever Cloud** | codziennie, przechowywane 7 dni; do punktu w czasie przez pomoc techniczną | tak; bez workerów w aplikacjach Docker | płatny dodatek (MailPace) | około 10.90 € |
| **Sliplane** | do punktu w czasie, 7 dni, w cenie | workery jako usługi; cron nieudokumentowany | nieudokumentowane | 28 € |
| **Nodion** | opcjonalne, 20% ceny bazy danych za 7 dni | tak, jedno i drugie | własny przekaźnik poczty, 0.00025 € za wiadomość | 5 €, rozliczenie według zużycia; 5.60 € z kopiami zapasowymi z 7 dni |
| **Hostim.dev** | codziennie, przechowywane 7 dni; bez przywracania do punktu w czasie | tak | nie jest w cenie | 3.50 € |
| **Pethost** | co noc, przechowywane 14 dni | wszystko, co działa w Dockerze; cron platformy nieudokumentowany | nie jest w cenie | 9.99 € za maszynę, którą współdzielą aplikacje i bazy danych |
| **Scaleway** | codziennie, przechowywane 7 dni | wyzwalacze cron | osobny produkt, 300 miesięcznie za darmo | około 26.60 € plus przestrzeń dyskowa |
| **Upsun** | codziennie, domyślnie przechowywane 2 dni | tak, jedno i drugie | w cenie, przez SendGrid | od 9 € za projekt plus zasoby |
| **Northflank** | harmonogramy godzinowe, dzienne lub tygodniowe | tak, jedno i drugie | nieudokumentowane | około $25 |
| **Zerops** | codziennie, co tydzień i co miesiąc | cron w cenie | tylko port 587 | rozliczenie według zużycia; $3.60 za 1 GB pamięci i współdzielony procesor |
| **Ploi Cloud** | automatyczne, okres przechowywania nieudokumentowany | worker to osobna płatna aplikacja | nie sprawdzono | 30.66 € |
| **Deploio** | codziennie | tak, jedno i drugie | nie sprawdzono | 23 CHF |

Ceny wejściowe ukrywają różnice. Sliplane pozwala też uruchomić własny kontener Postgres na serwerze, za który płacisz, bez
dodatkowych kosztów i bez zarządzanych kopii zapasowych. Hostim.dev i Nodion są najtańsze dla jednej małej aplikacji, a Pethost dla wielu małych.

## Co może oznaczać „w UE”

Są to trzy osobne pytania, a platforma może na każde z nich odpowiadać inaczej:

1. **Gdzie są przechowywane dane?** Chodzi o region aplikacji, bazy danych i kopii zapasowych. Wszystkie powyższe platformy mają lokalizację w
   Europie; w niektórych trzeba ją wybrać podczas tworzenia projektu.
2. **Która firma je przetwarza?** Firma spoza UE potrzebuje podstawy prawnej do przekazania danych. UE wydała decyzje stwierdzające odpowiedni stopień ochrony
   dla Wielkiej Brytanii i Szwajcarii.
3. **Do kogo należy infrastruktura, na której to działa?** Amerykański właściciel może otrzymać nakaz od amerykańskiego organu, nawet jeśli
   serwer stoi we Frankfurcie. Czy ma to znaczenie, decydujesz ty albo twój klient.

Do dokumentacji RODO potrzebujesz umowy powierzenia przetwarzania danych i listy dalszych podmiotów przetwarzających. Dokumenty Figala są publiczne:
[umowa](https://figala.dev/legal/dpa), [dalsze podmioty przetwarzające](https://figala.dev/legal/subprocessors).

## Kiedy wybrać którą platformę

- **Żadnej amerykańskiej firmy na drodze twoich danych:** zapytaj Scalingo albo Clever Cloud o region w Paryżu. Figala się nie nadaje:
  Cloudflare stoi przed aplikacjami i przechowuje kopie zapasowe.
- **Certyfikowane środowisko dla francuskiego sektora publicznego:** Scalingo ma region SecNumCloud dostępny na życzenie.
- **Najniższa cena za jedną małą aplikację:** Hostim.dev lub Nodion.
- **Wiele małych projektów w jednej cenie:** Pethost, serwer Sliplane albo plany Studio i Agency platformy Figala.
- **Stała cena obejmująca bazę danych, przywracanie, e-mail i domenę, z obsługą przez twojego agenta AI:** Figala.
- **Kilka regionów lub region poza Europą:** Clever Cloud, Northflank lub Upsun.

## Pytania

### Czy Figala jest firmą z UE?

Nie. Figala Tech Ltd jest zarejestrowana w Wielkiej Brytanii. Aplikacje, bazy danych i buildy działają w Norymberdze w Niemczech, a
kopie zapasowe są przechowywane w UE.

### Która platforma ma darmowy plan?

Figala ma darmowy plan bez limitu czasu i bez karty; aplikacja jest usypiana, gdy nikt jej nie odwiedza. Northflank ma darmowy sandbox,
który wymaga podania karty. Scalingo ma 30-dniowy okres próbny, Upsun 15 dni, a Hostim.dev i Ploi Cloud 5 dni.

### Jak przenieść się z Heroku, Render, Railway lub Vercel?

Kroki opisuje strona [Migracja z innej platformy](../migrate.md), a [konwerter Docker Compose](../docker-compose.md)
tworzy konfigurację na podstawie twojego pliku.
