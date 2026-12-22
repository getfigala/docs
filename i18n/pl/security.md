---
description: Jak zgłosić podatność bezpieczeństwa w Figala, CLI lub serwerze MCP, co robimy ze zgłoszeniem, które wersje CLI otrzymują poprawki i gdzie znajduje się SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Bezpieczeństwo

Jeśli znajdziesz podatność w Figala, zgłoś ją najpierw nam i daj nam czas na jej naprawienie. Ta strona wyjaśnia, jak to zrobić
i czego możesz od nas oczekiwać.

## Zgłoś podatność

Napisz na adres **support@figala.dev**, wpisując w temacie „Security”. Podaj:

- czego dotyczy problem (figala.dev, panel, API, adres w domenie `figala.app`, CLI, serwer MCP, wtyczka dla
  agentów) oraz wersję, jeśli chodzi o CLI;
- kroki pozwalające odtworzyć problem oraz to, co zyskuje atakujący;
- czy podatność zgłoszono już komuś innemu i kiedy planujesz publikację.

Nie umieszczaj szczegółów w publicznym issue w serwisie GitHub.

| Co robimy | W ciągu |
|---|---|
| potwierdzamy otrzymanie zgłoszenia | 2 dni robocze |
| informujemy, czy udało nam się odtworzyć problem i jak oceniamy jego wagę | 10 dni roboczych |
| naprawiamy problem o krytycznej lub wysokiej wadze | najszybciej, jak możemy, i podajemy ci termin |
| publikujemy biuletyn bezpieczeństwa i wymieniamy cię jako autora zgłoszenia, jeśli chcesz | po wydaniu poprawki; domyślnie najpóźniej 90 dni po twoim zgłoszeniu, wcześniej, jeśli podatność jest wykorzystywana |

Ten sam adres znajduje się w pliku [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Zakres

- figala.dev, panel, API (`/v1`), zdalny serwer MCP (`/mcp`), logowanie;
- izolacja między klientami: dostęp z własnego projektu do aplikacji, bazy danych, plików, logów lub pamięci podręcznej
  buildów innego klienta to dla nas najważniejsza klasa błędów;
- CLI `figala` i jego serwer MCP, wtyczka dla agentów oraz umiejętności (skills);
- elementy platformy w aplikacji pod adresem w `figala.app`: routing, TLS, proxy wybudzające, strony błędów.

**Poza zakresem:** kod aplikacji, które nasi klienci uruchamiają w Figala. Jeśli aplikacja pod adresem w `figala.app` lub we
własnej domenie ma podatność, poinformuj jej właściciela; jeśli służy do phishingu lub rozpowszechniania złośliwego
oprogramowania, skorzystaj z [formularza zgłoszeniowego](https://figala.dev/report).

## Zasady testowania

Nie podejmiemy kroków prawnych wobec badań prowadzonych w dobrej wierze, które są zgodne z tymi zasadami:

- korzystaj wyłącznie z własnego Konta i projektów; do prawie wszystkiego wystarczy darmowy plan;
- przerwij, gdy tylko zobaczysz dane, które nie należą do ciebie, nie zachowuj ich i powiedz nam, jakie dane były widoczne;
- żadnych ataków typu denial of service, testów obciążeniowych, spamu, socjotechniki ani ataków fizycznych;
- żadnego automatycznego skanowania adresów w `figala.app` ani własnych domen: należą one do naszych klientów.

## CLI: wspierane wersje i aktualizacje

- Poprawki bezpieczeństwa trafiają do nowego wydania CLI. Najnowsza wersja jest bezpłatna dla wszystkich i działa na tych
  samych systemach co wcześniejsze, dlatego naprawiamy najnowszą wersję i nie przenosimy poprawek do starszych (backport).
- Zapewniamy aktualizacje bezpieczeństwa CLI przez co najmniej pięć lat: co najmniej do grudnia 2031.
- Flaga `--version` pokazuje twoją wersję. Zaktualizuj CLI za pomocą `npm install -g figala@latest`, `brew upgrade figala` lub
  [skryptu instalacyjnego](https://figala.dev/install.sh).
- Biuletyny bezpieczeństwa są publikowane w serwisie GitHub w repozytorium [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Wykaz składników oprogramowania

Każde wydanie CLI ma SBOM w formacie CycloneDX: `dist/figala.cdx.json` w pakiecie npm oraz
`figala.cdx.json` i `figala-binaries.cdx.json` dołączone do wydania w serwisie GitHub. Ich sumy kontrolne znajdują się w pliku
`SHA256SUMS`, który jest opatrzony atestacją pochodzenia buildu (build provenance attestation).

## Jak chronimy twoje dane

Środki techniczne i organizacyjne są wymienione w załączniku 1 do
[umowy powierzenia przetwarzania danych](https://figala.dev/legal/dpa). Sandbox i limity sieciowe twoich aplikacji znajdziesz na
[stronie o limitach](limits.md).
