---
description: Ce trimit CLI-ul Figala și serverele MCP și ce nu trimit. Fără telemetrie, fără identificator de instalare, fără rapoarte de eroare; antetele exacte, ce părăsește folderul dumneavoastră la o implementare (deployment) și cât timp se păstrează.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Ce trimite CLI-ul

CLI-ul Figala nu are telemetrie. Nu trimite evenimente de utilizare, identificator de instalare sau rapoarte de eroare și nu verifică dacă există actualizări. Nu
este nimic de dezactivat.

Se conectează la `api.figala.dev` numai atunci când o comandă are nevoie de platformă: `figala help` și `figala --version` nu deschid nicio conexiune
(măsurat cu versiunea 0.3.0 la 2026-12-24). Se conectează în altă parte în două cazuri: o implementare (deployment) dintr-un folder încarcă pachetul la
adresa dată de API, iar `figala db connect`, `figala db shell` și `figala run` deschid un tunel către baza dumneavoastră de date.

## La fiecare cerere

- Un antet `User-Agent`: versiunea CLI-ului, sistemul de operare și versiunea Node.js, de exemplu `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Tokenul dumneavoastră, dacă sunteți autentificat, și organizația în care lucrați.

Jurnalul de conexiuni (adresa IP, calea, ora) se păstrează 30 de zile, pentru securitate și depanare.

## La o implementare (deployment) dintr-un folder

- Fișierele din folder, cu excepția celor excluse de `.gitignore` și `.figalaignore`. `.git`, `node_modules`, `.figala` și toate fișierele `.env*`
  rămân întotdeauna pe computerul dumneavoastră.
- Fără un cont ([implementare înainte de autentificare](claim.md)), și versiunea CLI-ului și numele agentului care îl rulează, dacă agentul îl
  indică într-o variabilă de mediu (`claude-code`, `codex`, `cursor`), altfel `figala-cli`. Împreună cu adresa dumneavoastră IP, acestea servesc la aplicarea
  limitei zilnice și sunt șterse după 30 de zile.

## Serverele MCP

- **Local** (`figala mcp`): este chiar CLI-ul, deci tot ce este descris mai sus rămâne valabil. Nu trimite conversația sau prompturile dumneavoastră; un apel de instrument
  trimite numai propriii parametri.
- **Găzduit** (`mcp.figala.dev`): primește apelurile de instrumente pe care le face agentul dumneavoastră, cu parametrii lor, și numele clientului pe care
  l-ați autorizat. Nu poate vedea computerul dumneavoastră și nici conversația.

Modificările făcute de o persoană sau de un agent se află în jurnalul de audit al organizației dumneavoastră timp de un an: ce persoană sau ce token, ce, când și de la ce
adresă IP.

## Pe computerul dumneavoastră

- `.figala/` în proiect: cărui proiect îi aparține folderul. Înainte de autentificare, și tokenul aplicației temporare.
- Tokenul de autentificare, în keychain-ul sistemului; în lipsa unui keychain, într-un fișier pe care numai dumneavoastră îl puteți citi.

Codul sursă al CLI-ului și al serverului MCP local este public: [github.com/getfigala/cli](https://github.com/getfigala/cli). Lista completă
a datelor pe care le prelucrăm se află în [nota de confidențialitate](https://figala.dev/legal/privacy).
