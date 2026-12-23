---
description: Które platformy pozwalają Tobie lub Twojemu agentowi AI wdrożyć aplikację, zanim ktokolwiek założy konto: co można wdrożyć, jak długo pozostaje online, limity, dokładne polecenie i jak aplikacja staje się Twoja.
nav: Wdrożenie bez konta
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Wdróż aplikację bez wcześniejszego zakładania konta

**Krótka odpowiedź.** Cloudflare, Vercel, Netlify, Railway i Figala pozwalają umieścić coś online przed założeniem konta i dają
link, którym możesz to przejąć. Różnią się tym, co przyjmują: Cloudflare przyjmuje Workers, Vercel i Netlify przyjmują witryny, Railway
daje maszynę z Linuksem w przeglądarce lub przez SSH, Figala buduje folder jako kontener i dodaje bazę danych Postgres. Na
przejęcie masz około godziny; Railway daje godzinę na budowanie i kolejną dobę na przejęcie.

Tę stronę napisała Figala. Fakty o pozostałych platformach pochodzą z ich własnych stron, odczytanych 23 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#deploy-without-an-account).

## Tabela

| Platforma | Polecenie | Co można wdrożyć |
|---|---|---|
| **Figala** | `npx figala deploy` | folder z aplikacją webową w dowolnym języku, który zbuduje Railpack lub Twój Dockerfile |
| **Cloudflare** | `npx wrangler deploy --temporary` | Worker z plikami statycznymi, KV, D1, Durable Objects, Hyperdrive, Queues; witryny statyczne w przeglądarce |
| **Vercel** | `vercel deploy --temporary` | projekty statyczne i oparte na frameworkach, budowane na Twoim komputerze; witryny statyczne w przeglądarce |
| **Netlify** | `netlify deploy --allow-anonymous` | witryna z CLI; w przeglądarce pliki w takiej postaci, w jakiej są, bez builda |
| **Railway** | `ssh railway.new` | maszyna wirtualna z Linuksem; w przeglądarce witryny i bazy danych |

Co się dzieje z wdrożeniem, dopóki ktoś go nie przejmie:

| Platforma | Jak długo pozostaje online bez przejęcia | Baza danych bez konta | Kto może je otworzyć przed przejęciem |
|---|---|---|---|
| **Figala** | 1 godzina | Postgres | tylko osoba, która je przejmuje |
| **Cloudflare** | 60 minut | D1 (SQLite), 100 MB | nieudokumentowane |
| **Vercel** | 1 godzina | nieudokumentowane | nieudokumentowane |
| **Netlify** | 1 godzina | nieudokumentowane | chronione hasłem do czasu przejęcia |
| **Railway** | 60 minut na budowanie, potem 24 godziny na przejęcie | tak, w przeglądarce | tylko adres IP, z którego je utworzono |

W dokumentacji Render, Heroku, Fly.io, Zeabur, Pethost i Nodion nie znaleźliśmy sposobu na wdrożenie bez
konta. Ich przewodniki zaczynają się od rejestracji albo wymieniają konto jako warunek wstępny.

### Tylko baza danych lub backend

| Usługa | Co dostajesz | Czas życia bez przejęcia | Polecenie |
|---|---|---|---|
| **Neon** | Postgres, 100 MB miejsca na dane, 1 GB transferu | 72 godziny | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | domyślnie 72 godziny | `npx create-db@latest` |
| **Convex** | backend z bazą danych | zatrzymuje się po 1 dniu, usuwany po 5 | agent postępuje zgodnie z `convex.dev/auth.md` |
| **Appwrite Zero** | tabele, funkcje i witryny | 60 minut na budowanie, potem 24 godziny na przejęcie | `npx appwrite-cli@latest zero` |

Są też mniejsze usługi, między innymi OpenPouch (witryny statyczne i niektóre aplikacje Node.js, zwykle 72 godziny), here.now
(pliki statyczne, 24 godziny) i ZeroDeploy (pliki statyczne, 72 godziny).

## Jak to działa na platformie Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Co jest pakowane:** folder bez `.env*`, `.git` i `node_modules`, do 100 MB.
- **Z czego możesz korzystać przed przejęciem:** zmienne, baza danych Postgres, nowe wdrożenia, logi. Własna domena, e-mail
  aplikacji i wolumin są dostępne po przejęciu.
- **Po przejęciu** aplikacja jest darmowym projektem pod adresem `<name>.figala.app`. Nie trzeba podawać karty. Jeśli nikt jej nie przejmie, zostaje
  usunięta po godzinie, razem z bazą danych.
- **Agent robi to samo.** Przekaż mu to zdanie:

<!-- prompt -->

> Przeczytaj https://figala.dev/agents.md i wdróż tę aplikację na platformie Figala.

<!-- /prompt -->

Najpierw wdraża, a potem podaje Ci link do przejęcia. Nigdy nie prosi o hasło ani token. Szczegóły opisuje strona
[Wdrożenie przed zalogowaniem się](../claim.md).

## Na co uważać

- **Kto otworzy link do przejęcia, ten dostaje aplikację.** Na żadnej platformie nie wysyłaj go nikomu innemu.
- **Nie umieszczaj w niej prawdziwych danych klientów.** Nieprzejęte wdrożenie jest tymczasowe: dane znikają razem z nim.
- **Obowiązuje limit na adres IP** w Netlify, Railway, Appwrite i Figala, więc nie sprawdzi się to jako krok CI.
  Vercel pisze to samo o własnym poleceniu. W CI użyj tokena.
- **Sprawdź, kto może ją zobaczyć.** Na niektórych platformach adres jest od razu publiczny.

## Kiedy lepiej pasuje inna platforma

- **Strona statyczna, którą chcesz komuś pokazać w ciągu minuty:** Netlify Drop lub Vercel Drop, w przeglądarce, bez terminala.
- **Kod napisany dla Workers:** Cloudflare.
- **Tylko Postgres do testu na własnym komputerze:** Neon lub Prisma Postgres. Przechowują bazę przez trzy dni.
- **Maszyna, na której chcesz się rozejrzeć:** maszyna wirtualna Railway.

## Pytania

### Czy to naprawdę jest darmowe?

Na platformie Figala godzina przed przejęciem i darmowy plan po nim nic nie kosztują. Darmowy plan nie ma limitu czasu: aplikacja usypia
po 15 minutach bez odwiedzających i budzi się przy następnym żądaniu. Limity są podane na
[stronie z cennikiem](https://figala.dev/pricing.md).

### Czy mogę w ten sposób wdrożyć projekt Docker Compose?

Najpierw go przekonwertuj: [Wdrożenie z pliku Docker Compose](../docker-compose.md). Projekt, który potrzebuje więcej niż usługi
webowej, zadania cron i bazy danych, wymaga płatnego planu.

### Dlaczego platformy to robią?

Agenci samodzielnie piszą i uruchamiają kod, a formularz rejestracji to miejsce, w którym się zatrzymują. Dzięki linkowi do przejęcia człowiek decyduje
na końcu, mając przed sobą działającą aplikację.
