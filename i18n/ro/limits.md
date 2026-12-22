---
description: Toate limitele Figala într-un singur loc, spuse deschis: edge-ul, sandboxul, build-urile, memoria, bazele de date, logurile, e-mailul, numele și ce nu face Figala.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limite

Ce nu poate face Figala și valorile în care trebuie să se încadreze aplicația dumneavoastră. Limitele care cresc odată cu planul se află pe
[pagina de prețuri](https://figala.dev/pricing.md); această pagină le enumeră pe cele valabile peste tot și ce puteți face în privința fiecăreia.

## Cereri (edge-ul)

Fiecare cerere trece prin edge-ul Cloudflare și printr-un Cloudflare Tunnel până la serverele din Nuremberg.

| Ce | Limită | Ce puteți face |
|---|---|---|
| Corpul cererii | 100 MB | Încărcați fișierele mari direct în [stocarea de fișiere](storage.md#large-uploads) cu un URL presemnat. |
| Timpul până la primul byte al răspunsului | 125 de secunde | Transmiteți răspunsul în flux (streaming) sau mutați lucrul într-un [job](cli.md#figala-job) ori într-un worker și verificați periodic rezultatul. |
| SSE și WebSocket | rămân deschise, dar trimiteți un heartbeat cel puțin la fiecare 30 de secunde | O conexiune inactivă este închisă de edge. |
| Cookie-uri sub `figala.app` | nu sunt izolate între aplicații | `figala.app` nu se află încă pe Public Suffix List: nu setați niciodată un cookie pe `figala.app` însuși și folosiți un domeniu propriu pentru o aplicație cu autentificare sau plăți. |
| Adresa vizitatorului | `CF-Connecting-IP` | Prima intrare din `X-Forwarded-For` este scrisă de vizitator și poate fi falsificată. |

## Sandboxul

Aplicațiile și build-urile rulează sub gVisor, un sandbox între codul dumneavoastră și kernelul serverului.

- **Fără ICMP brut**: `ping` nu funcționează dintr-o aplicație (o verificare de uptime prin HTTP funcționează).
- **Fără Docker în interiorul aplicației**, fără containere privilegiate, fără module de kernel.
- **Conexiunile de ieșire sunt doar IPv4**, iar porturile 25, 465 și 587 sunt închise spre internet: trimiteți e-mailurile prin
  [e-mailul aplicației](email.md) sau prin API-ul HTTP al unui furnizor.
- **Memoria este o limită strictă.** Peste ea, aplicația este repornită (`deploy.oom`); factura nu crește niciodată.
- **Imaginile construite pentru musl (Alpine) sunt mai lente** sub gVisor decât cele glibc (Debian, Ubuntu): preferați o imagine de bază glibc.

## Build-uri

| Ce | Limită |
|---|---|
| Mașină | 2 vCPU și 2 GiB de memorie per build; un build care are nevoie de mai mult eșuează cu `build.oom` |
| Timp | 15 minute (`build.timeout`) |
| Încărcare (`figala deploy`) | 100 MB arhivat, 1 GB dezarhivat, 100,000 de fișiere |
| O încărcare își așteaptă build-ul | 24 de ore |
| Minute de build și build-uri simultane | în funcție de plan |

Cache-ul de dependențe accelerează următorul build; primul build al unui proiect este un build la rece.

## Servicii

- **Memoria** este împărțită între serviciile unui proiect, calculată ca dimensiune × instanțe, în limita planului (gratuit 512 MB, Pro
  1 GB, Business 4 GB, de exemplu două instanțe de 2 GB). Un serviciu poate avea `256mb`, `512mb`, `1gb`, `2gb` sau `4gb` (`size` în `figala.toml`).
- **0-10 instanțe** per serviciu (`replicas`). Fără această setare, decide planul: pe Business, în mediul de producție,
  un serviciu web, static sau de imagine fără volum rulează **2 instanțe pe mașini separate**; toate celelalte rulează 1
  (previzualizări, workeri, joburi cron, servicii cu volum, toate celelalte planuri). `replicas = 1` rulează una. Un serviciu cu volum
  are o singură instanță, iar o versiune nouă o înlocuiește cu o scurtă oprire.
- Programările **Cron** au cinci câmpuri, în UTC.
- **Joburi unice**: cel mult trei simultan per proiect, fiecare de cel mult o oră.
- **O singură regiune**: Nuremberg, Germania. Nu există o a doua regiune și nici funcții edge.

## Date

- **O bază de date per mediu** (Postgres; MariaDB și Valkey începând cu planul Pro). Restaurarea la un moment dat este disponibilă
  doar pentru Postgres; MariaDB restaurează ultimul dump zilnic, Valkey ultimul snapshot orar.
- **Bazele de date de previzualizare** pornesc goale și nu au backup.
- **Cinci bucketuri** per proiect.
- **Logurile** sunt păstrate 30 de zile; planul gratuit poate căuta în ultima zi. Peste volumul lunar de loguri al planului, se păstrează o linie din zece
  până la sfârșitul lunii; aplicația continuă să ruleze.

## E-mail

Doar tranzacțional: fără căsuțe poștale, fără redirecționare, fără newslettere sau e-mailuri în masă. Un destinatar per mesaj, cel mult
10 MB și un număr lunar în funcție de plan. [E-mailul aplicației](email.md#limits).

## Nume

- Numele unui proiect are 3-24 de caractere, cel al unui serviciu și al unei baze de date 1-20: `[a-z0-9-]`, începând cu o literă, fără
  `--`. Un nume folosit devine indisponibil în tot Figala, deoarece face parte din adresă.
- Nume precum `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` sunt rezervate; la fel orice nume de serviciu care începe
  cu `pg-`.

## Suport

Suportul prin e-mail se solicită la `support@figala.dev`, de pe adresa contului dumneavoastră Figala (așa este
recunoscut planul). Pro, Studio și Agency primesc un răspuns în cel mult 1 zi lucrătoare, Business în cel mult 4 ore lucrătoare și pe primul loc în
coadă. Programul de lucru este de luni până vineri, 9:00-17:00, ora Ungariei (Europe/Budapest), cu excepția sărbătorilor legale din Ungaria;
o zi lucrătoare înseamnă 8 ore lucrătoare. Planul gratuit nu are suport prin e-mail: vă ajută documentația și explicația eșecului
(`figala deploy` o afișează când o implementare eșuează; prin MCP, `explain_failure`). Ajutorul plătit din partea unui expert se găsește în dashboard, lângă o implementare eșuată.

Pe pagina unei implementări eșuate, dashboardul poate întreba și un sistem AI de ce a eșuat. Răspunsul este marcat ca AI, iar
modelul de limbaj (Anthropic, în Statele Unite) primește finalul logurilor implementării, ultimele 100 de linii, din care sunt eliminate secretele
proiectului dumneavoastră, și diagnosticul bazat pe reguli. Răspunde în limba dumneavoastră și poate greși. Un răspuns per
implementare, cel mult 10 pe lună per organizație fără abonament și 50 cu abonament; contorul se resetează pe data de 1 a
lunii (UTC). Agenții folosesc `explain_failure`, bazat pe reguli: ei înșiși sunt modele de limbaj.

## Ce nu face Figala

GPU-uri și rularea de modele AI, funcții edge, containere Windows, căsuțe poștale și redirecționarea e-mailurilor, administrarea zonei dumneavoastră DNS
și suport telefonic 24/7. Figala nu cumpără încă domenii în numele dumneavoastră.
