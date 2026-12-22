---
description: Figala Sites to WordPress, który buduje i utrzymuje twój agent AI: tworzenie witryny, narzędzie WordPress, wtyczki, pamięć podręczna edge, e-mail, kopie zapasowe i cofanie zmian oraz limity.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites to WordPress, który twój agent AI buduje i utrzymuje za ciebie. Opisujesz witrynę, jakiej chcesz. Agent
przez serwer MCP Figala instaluje WordPress, wybiera motyw, tworzy strony i menu, dodaje wtyczki i dba o działanie
witryny. Przed każdą zmianą tworzy kopię zapasową, a jedna prośba cofa tę zmianę.

To twoja własna instalacja WordPress, w planie Pro albo w puli Studio lub Agency. Aktualizowanie WordPress, motywów i
wtyczek należy do ciebie. Drobne wydania WordPress oraz aktualizacje wtyczek i motywów instalują się automatycznie.

## Utwórz witrynę

Poproś swojego agenta:

<!-- prompt -->

> Utwórz na Figala witrynę WordPress dla małej piekarni w Wiedniu: stronę główną, stronę menu z cenami, godziny otwarcia
> i formularz kontaktowy.

<!-- /prompt -->

Albo utwórz ją samodzielnie:

```bash
figala templates deploy wordpress
```

W około 85 sekund dostajesz:

- **WordPress** z oficjalnego obrazu, z przesłanymi plikami, motywami i wtyczkami na woluminie;
- **MariaDB** z codzienną kopią zapasową;
- **prawdziwy cron**: zaplanowane zadania WordPress uruchamiają się co 5 minut, nawet bez odwiedzających;
- **e-mail** przez [e-mail aplikacji](email.md): wiadomości o resetowaniu hasła i wiadomości z formularzy wychodzą z twojej domeny;
- **pamięć podręczną edge** dla odwiedzających, którzy nie są zalogowani (opis poniżej);
- **prywatność do zakończenia konfiguracji**: dopóki instalator nie zostanie uruchomiony, adres mogą otworzyć tylko członkowie twojej organizacji.
  Potem udostępnij witrynę publicznie poleceniem `figala protection off` (albo poproś o to agenta).

## Narzędzie WordPress

Agent pracuje z WP-CLI, oficjalnym wierszem poleceń WordPress, przez jedno narzędzie MCP, `wordpress`, albo przez CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Każde wywołanie działa w zadaniu jednorazowym z własnymi plikami i bazą danych witryny, jako użytkownik serwera WWW. Działa każde polecenie WP-CLI,
także własne polecenia wtyczek, z wyjątkiem tych, które mogłyby uruchomić dowolny kod albo odczytać sekrety: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server` oraz `--exec`, `--require`. Hashe haseł i tokeny sesji
nie są wyświetlane.

**Wtyczki** z wordpress.org są najpierw sprawdzane w katalogu wtyczek. Zamknięta lub nieznana wtyczka nie zostanie
zainstalowana, a przy wtyczce bez aktualizacji od dwóch lat pojawia się ostrzeżenie. Wtyczka z adresu URL albo z pliku ZIP wymaga twojego
potwierdzenia (`--yes` w CLI).

## Kopie zapasowe i cofanie zmian

Przed każdym poleceniem, które zmienia witrynę, narzędzie tworzy jej kopię zapasową (tabele bazy danych, wtyczki i motywy;
przechowywanych jest dziesięć ostatnich). Jeśli coś poszło nie tak:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Przywrócenie najpierw tworzy kopię zapasową bieżącego stanu, więc je również można cofnąć. Agent pyta cię o zgodę przed przywróceniem. Przesłane pliki
są na woluminie i nie wchodzą w skład tych kopii zapasowych. Wolumin ma własną cogodzinną kopię zapasową.

## Pamięć podręczna edge

Strony dla odwiedzających, którzy nie są zalogowani, są przechowywane w pamięci podręcznej na edge Cloudflare, blisko odwiedzającego:

| Zmierzono 2026-11-19 | Z edge | Z serwera |
|---|---|---|
| Strona główna | 72-112 ms | 252 ms |
| Wpis | 23-25 ms | 126-135 ms |

Strony dla zalogowanych użytkowników, panel administracyjny, koszyk i kasa zawsze pochodzą z serwera. Gdy wpis, strona lub menu
zostaną zapisane, strony witryny są usuwane z pamięci podręcznej edge. Nowa wersja pojawiła się w ciągu 4 sekund. W przypadku własnej domeny
pamięć podręczna działa tak samo. Powtarzane próby dostępu do `wp-login.php` i `xmlrpc.php` są spowalniane na edge.

## Domyślne ustawienia bezpieczeństwa

- XML-RPC jest wyłączone, a edytor plików w panelu administracyjnym jest zablokowany.
- WP-CLI, kopie zapasowe i wtyczka Figala znajdują się w katalogu `wp-content/figala`, którego serwer WWW nie udostępnia.
- Aktualizacje wtyczek i motywów instalują się automatycznie.

## Limity

- Strona, która nie jest w pamięci podręcznej (zalogowani użytkownicy, koszyk sklepu), jest generowana przez sam WordPress, z 512 MB pamięci i 10
  workerami serwera WWW: 126-257 ms dla małej witryny, więcej przy ciężkich wtyczkach. W naszym pomiarze pamięć podręczna obiektów spowolniła małą witrynę (147 → 194 ms), więc
  nie jest skonfigurowana.
- Żądanie może trwać najwyżej 125 sekund, a przesyłany plik może mieć najwyżej 100 MB.
- Wypróbowanie dużej zmiany najpierw na kopii witryny nie jest jeszcze dostępne. Zabezpieczeniem jest kopia zapasowa tworzona
  przed każdą zmianą.
