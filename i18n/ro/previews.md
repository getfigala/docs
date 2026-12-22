---
description: Previzualizări pentru pull request-uri pe Figala: un mediu cu propria adresă și bază de date pentru fiecare pull request, protecție, fork-uri, repaus și limitele.
nav: Previzualizări
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Previzualizări

Cu un depozit GitHub conectat, fiecare pull request primește propriul mediu: serviciile construite din head-ul pull
request-ului, cu propria adresă și, dacă producția are o bază de date, o bază de date goală proprie. Când pull
request-ul este închis, previzualizarea și baza ei de date sunt șterse. Previzualizările sunt disponibile în Pro, Business, Studio și Agency.

| Ce | Valoare |
|---|---|
| Numele mediului | `pr-<number>` |
| Adresă | `<service>--<project>--pr-<number>.figala.app` |
| Dimensiune | 384 MB de memorie pentru aplicație, 128 MB pentru baza de date |
| Active în același timp | Pro 1 per proiect, Business 3; Studio 2 și Agency 5 în întreaga organizație |
| Repaus | după 24 de ore fără nicio cerere; prima cerere o trezește |

Pull request-ul primește un comentariu care este actualizat cu adresa și starea, o verificare (check) și o implementare (deployment) GitHub.

## Configurare

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: baza de date a previzualizării pornește goală (`empty`); rulați migrările și popularea inițială (seed) în `predeploy`. Copierea
  datelor din producție într-o previzualizare nu este încă disponibilă.
- `protection`: cine poate deschide o previzualizare. `none` (oricine are adresa), `figala-login` (membrii organizației,
  după autentificare) sau `password` (setați parola cu `figala previews protect <pr> password --stdin`, niciodată în
  fișier).

## Variabile

O previzualizare primește variabilele organizației, ale proiectului și ale propriului mediu, niciodată pe cele ale producției.
Setați valorile destinate doar previzualizării cu `--scope environment --env pr-12` sau la nivel de proiect pentru toate previzualizările.

## Pull request-uri din fork-uri

Nimic dintr-un fork nu intră în build până când un proprietar sau un administrator nu îl aprobă: `figala previews approve <pr>`, instrumentul `approve_preview`
(o persoană confirmă) sau un comentariu `/figala approve` de la un cont GitHub asociat unui astfel de utilizator. Fiecare commit nou
necesită o nouă aprobare. Previzualizarea unui fork nu primește niciun secret al organizației sau al proiectului.

## Comenzi

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Cu MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Bazele de date ale previzualizărilor nu
au copii de rezervă.
