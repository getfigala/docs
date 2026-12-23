---
description: Găzduiți dumneavoastră o aplicație creată cu Lovable: ce vă permite Lovable să luați cu dumneavoastră, ce se schimbă la aplicațiile mai vechi cu React și Vite și la aplicațiile mai noi cu TanStack Start și ce se întâmplă cu Supabase.
nav: Găzduirea unei aplicații Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Găzduiți dumneavoastră o aplicație creată cu Lovable

**Răspuns scurt.** Codul și datele unei aplicații Lovable vă aparțin, iar Lovable documentează cum le puteți rula în altă parte. Sincronizați mai întâi proiectul
cu GitHub. O aplicație mai veche cu React și Vite este un director de fișiere statice, pe care îl servește orice găzduire statică; o aplicație mai nouă cu TanStack Start
are nevoie de o găzduire care rulează Node. Partea care cere efort este backendul: păstrați Supabase sau mutați tabelele într-un Postgres
simplu și puneți un server mic în față. Un agent poate face oricare dintre ele pornind de la o singură propoziție.

Această pagină este scrisă de Figala. Informațiile despre Lovable provin din documentația sa, citită la 23 decembrie 2026, și sunt enumerate
la [Surse](sources.md#host-a-lovable-app).

## Ce tip de aplicație aveți

| | Aplicații mai vechi | Aplicații mai noi |
|---|---|---|
| Framework | React cu Vite | TanStack Start |
| Rezultatul buildului | fișiere statice în `dist/` | un server și fișiere statice |
| Poate rula pe | orice găzduire statică sau CDN | o găzduire care rulează un server Node sau un container |
| Cum vă dați seama | `package.json` conține `vite` și nu conține `@tanstack/react-start` | `package.json` conține `@tanstack/react-start` |

## Două moduri de a muta aplicația

**Doar aplicația.** Supabase sau backendul integrat al Lovable rămâne unde este. Mutați găzduirea, domeniul și implementările (deployment).
Este rapid: buildul are nevoie de aceleași variabile `VITE_` ca înainte.

**Aplicația și datele.** Tabelele ajung într-un Postgres pe care îl controlați dumneavoastră, iar aplicația le citește prin propriul server. Este mai mult de lucru,
deoarece în multe aplicații Lovable browserul comunică direct cu Supabase. Părțile care trebuie înlocuite sunt:

| În aplicația Lovable | Fără Supabase |
|---|---|
| `supabase.from("todos").select()` în browser | o rută a serverului dumneavoastră care execută interogarea |
| Securitatea la nivel de rând ca unică protecție | o verificare a utilizatorului autentificat în acea rută |
| Supabase Auth | o bibliotecă de autentificare în aplicația dumneavoastră, de exemplu Better Auth |
| Supabase Storage | stocare de fișiere cu un client S3 |
| Funcții edge | rute ale serverului |
| `supabase/migrations` | același SQL, fără părțile `auth.` și `storage.` |

Dacă aplicația dumneavoastră folosește împreună Auth, Storage, Realtime și funcții edge, este mai puțin de lucru dacă rămâneți la Supabase, iar acesta este un produs
bun. Mutați datele dacă aveți nevoie de tabele sau dacă totul trebuie să fie la un singur furnizor din UE.

## Cât costă

| | Preț pe lună |
|---|---|
| **Figala** Free | 0 €: aplicația și un Postgres cu backupuri zilnice la `<name>.figala.app`; intră în repaus când nu o vizitează nimeni |
| **Figala** Pro | 12 € fără TVA: domeniul dumneavoastră propriu, mereu activă, Postgres cu restaurare la orice secundă din 14 zile, e-mail din aplicație |
| **O găzduire statică** pentru o aplicație mai veche | adesea gratuită; backendul este separat |

## Lăsați un agent să o mute

Clonați repository-ul cu care se sincronizează Lovable, deschideți-l în Claude Code, Cursor sau Codex și dați-i una dintre aceste cereri:

<!-- prompt -->

> Citește https://figala.dev/agents.md și pune această aplicație online pe Figala. Păstrează Supabase așa cum este.

<!-- /prompt -->

<!-- prompt -->

> Citește https://figala.dev/agents.md și pune această aplicație online pe Figala. Mută tabelele din Supabase într-o bază de date Postgres
> de la Figala și spune-mi ce altceva mai folosea Supabase.

<!-- /prompt -->

Am măsurat-o pe a doua de patru ori cu Claude Code, pe o aplicație mică de tip listă de sarcini (React, Vite, un tabel în `supabase/migrations`).
Fiecare rulare s-a încheiat cu aplicația online și cu tabelul în Postgres de la Figala. A durat între 8 și 14 minute, iar singurul pas pentru
o persoană a fost linkul de autentificare. Agentul a scris un server Node mic pentru fișiere și interogări și a rescris migrarea.
O aplicație cu autentificare și încărcare de fișiere durează mai mult și trebuie să o testați.

## Manual

1. În Lovable, conectați proiectul la GitHub și clonați repository-ul.
2. Rulați-l pe calculatorul dumneavoastră: `npm ci`, `npm run build`. Dacă acest pas eșuează, eșuează pe orice găzduire.
3. Implementați (deploy) directorul: `npx figala deploy`. Am încercat ambele tipuri la 23 decembrie 2026 fără nicio configurare: aplicația Vite a trecut
   prin build și a fost servită ca site static, iar aplicația nouă cu TanStack Start a rulat pe propriul server Node.
4. Setați variabilele de care are nevoie buildul, `figala env set VITE_SUPABASE_URL=…`, și implementați din nou: o variabilă `VITE_` este
   scrisă în fișiere în momentul buildului.
5. Pentru a aduce datele, copiați baza de date Postgres așa cum este descris în [Migrarea de pe altă platformă](../migrate.md).
6. În Supabase, adăugați noua adresă la adresele de redirecționare permise, altfel autentificarea duce înapoi la cea veche.
7. Când totul funcționează, mutați [domeniul](../domains.md).

## O mai pot edita în Lovable?

Da, dacă ați mutat doar aplicația: Lovable continuă să sincronizeze cu GitHub, iar Figala implementează fiecare push din repository-ul conectat.
Dacă ați înlocuit Supabase, continuați cu un agent de programare. Lovable ar scrie cod nou pentru propriul backend.

## Întrebări

### Este `VITE_SUPABASE_ANON_KEY` un secret?

Nu, este destinată să fie în browser. Datele sunt protejate de securitatea la nivel de rând pe fiecare tabel. Cheia `service_role` este
un secret și nu trebuie să se afle niciodată într-o variabilă `VITE_`.

### Funcționează și pentru Bolt și v0?

Aceiași pași funcționează pentru un proiect cu un `package.json`. Raportul de migrare al Figala caută clientul Supabase în proiectele Lovable
și Bolt și pachetele proprii ale Vercel în altele.

### Trebuie ca utilizatorii mei să se înregistreze din nou?

Dacă păstrați Supabase Auth, nu. Dacă îl înlocuiți, planificați schimbarea: hashurile parolelor pot fi mutate numai dacă noua bibliotecă acceptă
același format.
