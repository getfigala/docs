---
description: Podglądy pull requestów w Figala: środowisko z własnym adresem i bazą danych dla każdego pull requesta, ochrona, forki, usypianie i limity.
nav: Podglądy
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Podglądy

Jeśli masz połączone repozytorium GitHub, każdy pull request dostaje własne środowisko: usługi zbudowane z bieżącego stanu (head)
pull requesta, z własnym adresem oraz, jeśli produkcja ma bazę danych, z własną pustą bazą danych. Po zamknięciu pull
requesta podgląd i jego baza danych są usuwane. Podglądy są dostępne w planach Pro, Business, Studio i Agency.

| Co | Wartość |
|---|---|
| Nazwa środowiska | `pr-<number>` |
| Adres | `<service>--<project>--pr-<number>.figala.app` |
| Rozmiar | 384 MB pamięci dla aplikacji, 128 MB dla bazy danych |
| Aktywne jednocześnie | Pro 1 na projekt, Business 3; Studio 2 i Agency 5 w całej organizacji |
| Uśpienie | po 24 godzinach bez żądania; pierwsze żądanie je wybudza |

Pull request dostaje jeden komentarz, aktualizowany o adres i stan, kontrolę (check) oraz wdrożenie w GitHub.

## Konfiguracja

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: baza danych podglądu startuje jako `empty`; migracje i seed uruchom w `predeploy`. Kopiowanie danych
  produkcyjnych do podglądu nie jest jeszcze dostępne.
- `protection`: kto może otworzyć podgląd. `none` (każdy, kto zna adres), `figala-login` (członkowie organizacji,
  po zalogowaniu się) albo `password` (hasło ustaw poleceniem `figala previews protect <pr> password --stdin`, nigdy w
  pliku).

## Zmienne

Podgląd dostaje zmienne organizacji, projektu i swojego środowiska, nigdy zmiennych produkcji.
Wartości tylko dla podglądu ustaw za pomocą `--scope environment --env pr-12` albo w zakresie projektu dla każdego podglądu.

## Pull requesty z forków

Nic z forka nie jest budowane, dopóki właściciel lub administrator tego nie zatwierdzi: `figala previews approve <pr>`, narzędzie `approve_preview`
(potwierdza człowiek) albo komentarz `/figala approve` z konta GitHub powiązanego z takim użytkownikiem. Każdy nowy commit
wymaga ponownego zatwierdzenia. Podgląd z forka nie dostaje żadnych sekretów organizacji ani projektu.

## Polecenia

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Przez MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Bazy danych podglądów nie mają
kopii zapasowych.
