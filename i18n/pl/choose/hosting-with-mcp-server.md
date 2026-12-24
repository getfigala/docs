---
description: Siedemnaście platform hostingowych z oficjalnym serwerem MCP, porównanych pod kątem tego, co agent może z nim zrobić: wdrożyć lokalny folder, odczytać logi, wycofać wdrożenie, utworzyć bazę Postgres i przywrócić ją do punktu w czasie.
nav: Hosting z serwerem MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Hosting aplikacji z serwerem MCP, który wdraża, czyta logi i wycofuje wdrożenia

**Krótka odpowiedź.** Prawie każda platforma aplikacyjna ma już oficjalny serwer MCP, więc agent taki jak Claude Code, Cursor lub
Codex może wdrażać na większości z nich. Różnią się tym, co się dzieje, gdy coś pójdzie nie tak. Udokumentowane narzędzie do powrotu do wcześniejszej
wersji znaleźliśmy na platformach Vercel, Pethost i Figala. Narzędzie do przywracania bazy danych Postgres do punktu w czasie
znaleźliśmy na platformach Railway, Fly.io, Sliplane i Figala. Jeśli twój projekt to folder bez repozytorium Git, sprawdź Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev lub Figala.

Autorem tej strony jest Figala. Fakty o pozostałych platformach pochodzą z ich własnej dokumentacji, repozytoriów i opublikowanych
pakietów, przeczytanych 23 grudnia 2026 i wymienionych na stronie [Źródła](sources.md#hosting-with-an-mcp-server).

## Porównanie

**Tak** oznacza, że istnieje odpowiednie narzędzie lub stwierdzenie dostawcy. **Częściowo** oznacza, że działa to z ograniczeniem, wyjaśnionym
pod tabelami. **Nieudokumentowane** oznacza, że nie znaleźliśmy stwierdzenia ani za, ani przeciw: może mimo to działać.

### Wdrażanie, logi i powrót do wcześniejszej wersji

| Platforma | Wdraża lokalny folder | Logi działania i logi builda | Wraca do wcześniejszej wersji |
|---|---|---|---|
| **Figala** | tak, serwer lokalny | oba rodzaje | tak, `rollback` |
| **Vercel** | częściowo: zawartość plików, do 300 plików i 4 MiB | oba rodzaje | tak, `request_rollback` |
| **Netlify** | tak | logi żądań | nieudokumentowane |
| **Render** | nieudokumentowane | oba rodzaje | nieudokumentowane |
| **Railway** | tak, serwer lokalny | oba rodzaje | nieudokumentowane |
| **Fly.io** | nieudokumentowane | oba rodzaje | częściowo: wdrożenie wcześniejszego commita lub obrazu |
| **Heroku** | tak, serwer lokalny | logi działania | nieudokumentowane |
| **Cloudflare** | nieudokumentowane | oba rodzaje | tak dla Pages, przez ogólne narzędzie |
| **DigitalOcean** | nieudokumentowane | oba rodzaje | nieudokumentowane |
| **Northflank** | nieudokumentowane | tak, `diagnose` | nieudokumentowane |
| **Koyeb** | tak | oba rodzaje | nieudokumentowane |
| **Zeabur** | nieudokumentowane | oba rodzaje | nieudokumentowane |
| **Sliplane** | nieudokumentowane | logi działania | częściowo: wdrożenie wcześniejszego tagu obrazu |
| **Clever Cloud** | nie | logi działania | częściowo: wdrożenie wcześniejszego commita |
| **Pethost** | tak | oba rodzaje | tak, `DeployProject` z wcześniejszym wdrożeniem |
| **Nodion** | częściowo: push do zdalnego repozytorium Git tej platformy | tak | nieudokumentowane |
| **Hostim.dev** | tak | oba rodzaje | nieudokumentowane |

### Baza danych i domena

| Platforma | Tworzy bazę Postgres | Przywraca bazę Postgres do punktu w czasie | Dodaje własną domenę |
|---|---|---|---|
| **Figala** | tak | tak, do nowej bazy danych | tak |
| **Vercel** | nieudokumentowane | nieudokumentowane | tak |
| **Netlify** | częściowo: tylko instrukcje | nieudokumentowane | nieudokumentowane |
| **Render** | tak | nieudokumentowane | nieudokumentowane |
| **Railway** | tak | tak, w planie Pro, jeśli wcześniej to włączono | tak, serwer lokalny |
| **Fly.io** | tak | tak, do nowego klastra | nie, certyfikaty są tylko do odczytu |
| **Heroku** | częściowo: ogólne narzędzie do dodatków | nieudokumentowane | nieudokumentowane |
| **Cloudflare** | nieudokumentowane (D1 to SQLite) | nieudokumentowane dla Postgres | tak |
| **DigitalOcean** | tak | nieudokumentowane | tak |
| **Northflank** | tak | nieudokumentowane | nieudokumentowane |
| **Koyeb** | nieudokumentowane | nieudokumentowane | nieudokumentowane |
| **Zeabur** | częściowo: z szablonu | nieudokumentowane | tak |
| **Sliplane** | tak | tak, do nowej bazy danych | tak |
| **Clever Cloud** | tak, przez ogólne narzędzie | nieudokumentowane | tak, przez ogólne narzędzie |
| **Pethost** | tak | nieudokumentowane; przywraca migawki | tak |
| **Nodion** | tak | nieudokumentowane | nieudokumentowane |
| **Hostim.dev** | tak | nie | tak |

### Adresy

| Platforma | Adres serwera lub polecenie |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp` lub `figala mcp` na twoim komputerze |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp` lub `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com` lub `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp` lub `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | instalowany z repozytorium platformy |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

W przypadku Scalingo nie znaleźliśmy oficjalnego serwera MCP ani w dokumentacji, ani w organizacji tej platformy w serwisie GitHub.

Lista narzędzi to nie cała platforma. Na przykład Render ma w swoim panelu wycofania i przywracanie do punktu w czasie;
tabele mówią tylko, co robią udokumentowane narzędzia MCP. Railway ma dwa serwery z różnymi narzędziami. Cloudflare, Clever Cloud
i Northflank mają też ogólne narzędzie, które sięga do większej części ich API niż narzędzia wymienione z nazwy.

## Co sprawdzić, zanim pozwolisz agentowi wdrażać

1. **Czy widzi twoje pliki?** Serwer zdalny nie może czytać z twojego komputera. Albo projekt jest w repozytorium Git, albo
   potrzebujesz serwera lokalnego lub CLI.
2. **Czy może odczytać, dlaczego wdrożenie się nie powiodło?** Bez logu builda i logu działania agent zgaduje.
3. **Czy może cofnąć zmiany?** Poszukaj wycofania aplikacji i przywracania bazy danych. To dwie różne rzeczy: powrót
   do poprzedniej wersji nie przywraca usuniętych wierszy.
4. **Kto potwierdza destrukcyjny krok?** Agent powinien zapytać cię przed wycofaniem, przywróceniem lub usunięciem.
5. **Kto może wydawać pieniądze?** Przy rozliczaniu według zużycia agent, który dodaje usługi lub wdraża w pętli, zmienia twoją fakturę.
6. **Czy sekrety trafiają do modelu?** Wszystko, co zwraca narzędzie, trafia do kontekstu modelu.

## Jak to działa na platformie Figala

Narzędzia są takie same na obu serwerach; [dokumentacja referencyjna MCP](../mcp.md) zawiera listę wszystkich wraz z parametrami.

| Krok | Narzędzie |
|---|---|
| Wdrożenie folderu, repozytorium lub szablonu | `deploy` |
| Oczekiwanie na wynik, odczytanie przyczyny niepowodzenia | `deployment_status`, `explain_failure` |
| Odczytanie logu działania lub logu builda | `logs` |
| Powrót do wcześniejszego wdrożenia | `rollback` (ty to potwierdzasz) |
| Utworzenie bazy danych, zapytania do niej tylko do odczytu | `add_database`, `query_database` |
| Przywrócenie do punktu w czasie, do nowej bazy danych obok starej | `restore_database` |
| Dodanie domeny, konfiguracja e-maila z aplikacji | `add_domain`, `mail_setup` |

- **Pieniądze:** żadne narzędzie Figala nie może zapłacić, zmienić planu ani usunąć projektu. Zamiast tego agent daje ci link.
  Plan ma stałą cenę, więc pętla wdrożeń nie zmienia faktury.
- **Sekrety:** żaden wynik nie zawiera wartości sekretu, hasła ani tokena.
- **Zanim masz konto:** serwer lokalny najpierw wdraża folder, a potem daje ci link, którym możesz przejąć aplikację.
  [Wdrożenie przed zalogowaniem się](../claim.md).

Aby to wypróbować, zainstaluj CLI i dodaj serwer do Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Inne klienty znajdziesz na stronie [Podłącz swojego agenta](../agents.md). Następnie poproś:

<!-- prompt -->

> Wdróż tę aplikację na platformie Figala z bazą danych Postgres i powiedz mi, kiedy będzie działać na żywo.

<!-- /prompt -->

## Kiedy lepiej pasuje inna platforma

- **Twoja aplikacja to front end w Next.js, który potrzebuje sieci edge lub wielu regionów:** Vercel. Figala działa w jednym regionie,
  Norymberga.
- **Korzystasz już z Railway, Render lub Fly.io:** ich serwery obejmują wdrożenia, logi i bazy danych. Sam serwer MCP
  nie jest powodem do przenosin.
- **Tworzysz na Workers:** Cloudflare.
- **Chcesz mieć jeden cały serwer na wiele małych projektów:** Pethost sprzedaje go w stałej cenie.

## Pytania

### Czy serwer MCP jest dla agenta lepszy niż CLI?

Dla agenta w terminalu różnica jest niewielka: równie dobrze może uruchamiać CLI z wyjściem JSON. Serwer MCP pomaga tam, gdzie
nie ma terminala (claude.ai, ChatGPT), i sam opisuje modelowi swoje narzędzia. Figala ma jedno i drugie, z tymi samymi
funkcjami.

### Czy agent może sam wycofać wdrożenie?

Na platformie Figala może rozpocząć wycofanie, a ty je potwierdzasz. Claude Code pyta cię przy każdym wywołaniu; w uruchomieniu bez udziału człowieka
odmawia wykonania tego kroku i nic się nie zmienia.

### Które klienty działają?

Każdy klient, który obsługuje MCP przez HTTP lub stdio. Sprawdziliśmy działanie Figala z Claude Code, Codex i claude.ai.
