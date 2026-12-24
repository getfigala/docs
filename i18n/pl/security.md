---
description: Jak zgłosić lukę w zabezpieczeniach Figala, CLI lub serwera MCP, co robimy ze zgłoszeniem, które wersje CLI dostają poprawki i gdzie znajduje się SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Bezpieczeństwo

Jeśli znajdziesz lukę w Figala, powiedz o niej najpierw nam i daj nam czas na jej naprawienie. Ta strona opisuje, jak to zrobić
i czego możesz się po nas spodziewać.

## Zgłoś lukę

Napisz na adres **support@figala.dev**, wpisując w temacie „Security”. Podaj:

- czego dotyczy luka (figala.dev, panel, API, adres w domenie `figala.app`, CLI, serwer MCP, wtyczka
  agenta) oraz wersję, jeśli chodzi o CLI;
- kroki pozwalające ją odtworzyć i co zyskuje atakujący;
- czy wie o niej ktoś jeszcze i kiedy planujesz publikację.

Nie umieszczaj szczegółów w publicznym zgłoszeniu (issue) na GitHub.

| Co robimy | W jakim czasie |
|---|---|
| potwierdzamy, że zgłoszenie dotarło | 2 dni robocze |
| informujemy, czy potrafimy odtworzyć problem i jak poważny jest naszym zdaniem | 10 dni roboczych |
| naprawiamy problem o krytycznej lub wysokiej wadze | tak szybko, jak potrafimy, i podajemy ci datę |
| publikujemy komunikat bezpieczeństwa i wymieniamy cię jako osobę zgłaszającą, jeśli chcesz | gdy poprawka jest już wydana; domyślnie najpóźniej 90 dni po twoim zgłoszeniu, wcześniej, jeśli luka jest wykorzystywana |

Ten sam adres jest podany w [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Co obejmuje zakres

- figala.dev, panel, API (`/v1`), zdalny serwer MCP (`/mcp`), logowanie;
- izolacja między klientami: dotarcie z własnego projektu do aplikacji, bazy danych, plików, logów lub pamięci podręcznej buildów
  innego klienta to dla nas najważniejsza klasa błędów;
- CLI `figala` i jego serwer MCP, wtyczka agenta oraz skille;
- należące do platformy elementy aplikacji w domenie `figala.app`: routing, TLS, proxy wybudzające, strony błędów.

**Poza zakresem:** kod aplikacji, które nasi klienci uruchamiają na Figala. Jeśli aplikacja w domenie `figala.app` lub we własnej domenie
klienta ma lukę, powiadom jej właściciela; jeśli służy do phishingu lub rozpowszechniania złośliwego oprogramowania, użyj [formularza zgłoszeniowego](https://figala.dev/report).

## Zasady testowania

Nie podejmiemy kroków prawnych w związku z badaniami prowadzonymi w dobrej wierze i zgodnie z tymi zasadami:

- używaj tylko własnego konta i własnych projektów; darmowy plan wystarcza prawie do wszystkiego;
- przerwij, gdy tylko zobaczysz dane, które nie należą do ciebie, nie zachowuj ich i powiedz nam, co udało ci się zobaczyć;
- żadnych ataków typu odmowa usługi, testów obciążeniowych, spamu, socjotechniki ani ataków fizycznych;
- żadnego automatycznego skanowania adresów w domenie `figala.app` ani własnych domen: należą do naszych klientów.

## CLI: wspierane wersje i aktualizacje

- Poprawki bezpieczeństwa trafiają do nowego wydania CLI. Najnowsza wersja jest bezpłatna dla wszystkich i działa na tych samych systemach co
  wcześniejsze, dlatego naprawiamy najnowszą wersję i nie przenosimy poprawek do starszych.
- Zapewniamy aktualizacje bezpieczeństwa CLI przez co najmniej pięć lat: przynajmniej do grudnia 2031 r.
- Opcja `--version` pokazuje twoją wersję. Zaktualizuj ją za pomocą `npm install -g figala@latest`, `brew upgrade figala` lub
  [skryptu instalacyjnego](https://figala.dev/install.sh).
- Komunikaty bezpieczeństwa są publikowane na GitHub w repozytorium [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Zestawienie składników oprogramowania (SBOM)

Każde wydanie CLI ma SBOM w formacie CycloneDX: `dist/figala.cdx.json` w pakiecie npm oraz
`figala.cdx.json` i `figala-binaries.cdx.json` przy wydaniu na GitHub. Ich sumy kontrolne znajdują się w pliku `SHA256SUMS`, który
jest opatrzony atestacją pochodzenia buildu.

## Jak chronimy twoje dane

Środki techniczne i organizacyjne są wymienione w Załączniku 1 do
[umowy powierzenia przetwarzania danych](https://figala.dev/legal/dpa). Co oddziela klientów od siebie i co testujemy, wraz z
datą ostatniego uruchomienia testów, opisuje strona [figala.dev/security](https://figala.dev/security). Informacje o firmie, o każdym dostawcy, który ma styczność z twoimi
danymi, i o tym, czego jeszcze brakuje, są na stronie [figala.dev/trust](https://figala.dev/trust). Sekrety mają osobną stronę:
[Jak obsługiwane są sekrety](secrets.md). Sandbox i limity sieciowe twoich aplikacji są opisane na [stronie o limitach](limits.md).
