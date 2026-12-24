---
description: Rulați propria instanță Umami de analiză web pe servere din UE: de ce are nevoie, cât costă în comparație cu Umami Cloud și PikaPods, configurația care o implementează (deploy) pe Figala și ce face planul gratuit cu ea.
nav: Găzduirea Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Găzduiți Umami pe un server european

**Răspunsul pe scurt.** Umami este un instrument de analiză web fără cookie-uri, sub licența MIT. Propria dumneavoastră copie are nevoie de un container cu aproximativ
512 MB de memorie și de o bază de date PostgreSQL. Pe Figala, șablonul le pornește pe amândouă pe servere din Germania în aproximativ două minute. Planul
gratuit este suficient pentru a-l încerca și pentru un site cu puțini vizitatori; pentru un site pe care vă bazați, alegeți Pro, 12 € pe lună, unde Umami
nu intră niciodată în repaus și are propriul domeniu. Umami Cloud este alegerea potrivită dacă nu doriți să actualizați Umami singur, iar PikaPods este
mai ieftin dacă vă ocupați dumneavoastră de copiile de rezervă.

Această pagină este scrisă de Figala. Informațiile despre Umami provin din documentația și din codul său sursă, iar prețurile din
paginile furnizorilor, citite la 24 decembrie 2026 și enumerate la [Surse](sources.md#host-umami).

## De ce are nevoie Umami

| Cerință | De ce |
|---|---|
| Un container cu aproximativ 512 MB de memorie | scriptul de urmărire, adresa de colectare și panoul de statistici sunt un singur program |
| PostgreSQL 12.14 sau o versiune ulterioară | Umami 3 acceptă numai PostgreSQL |
| Un `APP_SECRET` fix | semnează autentificările, iar numerele anonime de sesiune sunt create cu el; Umami nu pornește fără el |
| `TWO_FACTOR_ENCRYPTION_KEY` | numai pentru autentificarea cu un al doilea factor |
| O adresă HTTPS publică | fiecare pagină a site-ului dumneavoastră încarcă scriptul de la ea și îi trimite vizitele |

Nu are nevoie de volum și nici de un serviciu de e-mail.

## Cât costă

Pe lună, fără TVA, pentru o instanță Umami și baza ei de date:

| Unde | Preț | Ce trebuie să știți |
|---|---|---|
| **Figala** Free | 0 € | intră în repaus fără vizitatori ([ce înseamnă acest lucru](#what-the-free-plan-does-with-it)); bază de date de 500 MB, o copie de rezervă zilnică păstrată 3 zile |
| **Figala** Pro | 12 € | nu intră niciodată în repaus, domeniu propriu; Postgres poate reveni la orice secundă din ultimele 14 zile |
| **Umami Cloud** Hobby | $0 | 1 site web, 100,000 de evenimente pe lună, date păstrate 6 luni |
| **Umami Cloud** Pro | $20 | 20 de site-uri web, 1 milion de evenimente pe lună, date păstrate 2 ani |
| **PikaPods** | de la $2.75 | actualizări incluse; copiile de rezervă din fiecare noapte ajung într-o stocare S3 pe care o furnizați dumneavoastră |
| **Sliplane** server Starter | 9 € | propriul container Postgres pe același server, fără copii de rezervă administrate |

Umami Cloud și PikaPods oferă ambele o regiune în UE și una în SUA. O instanță Umami proprie nu are nicio limită pentru numărul de site-uri web sau pentru durata
de păstrare a datelor; limita este dimensiunea bazei de date.

## Implementați (deploy) pe Figala

Șablonul se află la [figala.dev/templates/umami](https://figala.dev/templates/umami). Cu CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Sau spuneți-i agentului dumneavoastră:

<!-- prompt -->

> Implementează (deploy) șablonul Umami pe Figala cu o bază de date Postgres și dă-mi adresa.

<!-- /prompt -->

Acesta este conținutul șablonului, dacă preferați să îl păstrați în propriul depozit:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Cele două secrete sunt generate o singură dată și rămân aceleași la fiecare implementare (deployment). Când am măsurat șablonul, Umami era online după
98 de secunde, cu tabelele create.

Apoi:

1. Deschideți adresa. **Până când o deschideți pentru toată lumea, numai organizația dumneavoastră Figala o poate vedea:** o instanță Umami nouă are
   datele de autentificare bine cunoscute `admin` / `umami` și cere o parolă nouă la prima autentificare.
2. Faceți adresa publică pe pagina proiectului sau cu `figala protection off`. Vizitatorii site-ului dumneavoastră pot încărca
   scriptul numai după acest pas.
3. În Umami, adăugați site-ul dumneavoastră web și copiați codul lui de urmărire în `<head>`-ul paginilor dumneavoastră:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` este important: pagina dumneavoastră nu așteaptă niciodată statisticile.

## Ce face planul gratuit cu Umami

În planul gratuit, o aplicație intră în repaus după 15 minute fără vizitatori, împreună cu baza ei de date. Pentru analiza web, aceasta înseamnă:

- **Prima vizită după o perioadă de liniște trezește Umami.** Cererea pentru script așteaptă până când Umami răspunde, cel mult 60 de secunde.
  Pagina dumneavoastră nu o așteaptă, dar un vizitator care pleacă înainte de acel moment nu este numărat.
- **Motoarele de căutare și boții nu îl trezesc.** Nici Umami nu îi numără.
- **Un site care are mereu vizitatori ține Umami activ.** Toate aplicațiile gratuite ale unui cont împart 750 de ore de activitate pe lună, puțin
  mai mult decât îi trebuie unei aplicații pentru o lună întreagă.
- **După 7 zile fără niciun vizitator, proiectul este pus în pauză.** Îl porniți din nou din panou; datele rămân.
- 10 GB de trafic pe lună.

Dacă o vizită lipsă este o problemă, folosiți Pro.

## Confidențialitate

Umami nu setează cookie-uri în browser. Pe Figala rulează în Nürnberg, Germania, iar copiile de rezervă zilnice se află într-o stocare de fișiere din UE.
Fiecare cerere trece prin rețeaua Cloudflare, o companie americană, ca la orice aplicație de pe Figala;
pagina [Încredere](https://figala.dev/trust) enumeră companiile implicate. Documentația Umami precizează că respectarea GDPR
depinde de modul în care îl configurați și îl folosiți și că necesitatea unei notificări privind cookie-urile depinde de restul site-ului dumneavoastră.

Umami citește adresa și țara vizitatorului din anteturile pe care le adaugă Cloudflare, așa că nu trebuie să configurați nimic pentru
statisticile pe țări.

## Mutați o instanță Umami existentă

De pe un server propriu, dacă rulează Umami 2 sau 3 pe PostgreSQL:

1. Setați secretul vechi pe noua instanță Umami, `figala env set APP_SECRET`, pentru ca autentificările să rămână valabile, iar
   vizitatorii deja văzuți să nu fie numărați ca noi. Dacă instanța veche nu a avut niciodată un `APP_SECRET`, valoarea lui este vechiul `DATABASE_URL`.
2. Copiați baza de date. `--clean --if-exists` înlocuiește tabelele goale pe care le-a creat noua instanță Umami:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Reporniți Umami cu `figala restart`. La pornire, acesta aduce la zi tabelele unei versiuni mai vechi.
4. Schimbați adresa scriptului pe site-ul dumneavoastră. Cu un domeniu propriu în planul Pro, puteți păstra adresa veche și muta numai
   înregistrarea DNS.

Umami 1 și MySQL necesită un pas înainte de aceștia; documentația Umami le descrie pe ambele. Din Umami Cloud puteți descărca fiecare site web
sub formă de fișiere CSV, dar documentația Umami descrie un import numai în Umami Cloud, așa că pe propria instanță Umami numărătoarea începe din nou.

## Când Figala nu este locul potrivit

- **Doriți ca altcineva să actualizeze Umami.** Umami Cloud și PikaPods fac acest lucru pentru dumneavoastră. Pe Figala schimbați versiunea singur.
- **Căutați cel mai mic preț și aveți propria stocare pentru copii de rezervă.** PikaPods este mai ieftin.
- **Nu poate fi implicată nicio companie americană.** Pe Figala, traficul trece prin Cloudflare.

## Întrebări

### De ce nu apar unii vizitatori?

Programele de blocare a reclamelor blochează `script.js` și `/api/send` la multe adrese. Umami poate folosi alte nume: setați `TRACKER_SCRIPT_NAME` și
`COLLECT_API_ENDPOINT`, implementați (deploy) și schimbați codul de urmărire. Ajută și o adresă sub propriul dumneavoastră domeniu.

### Cum actualizez Umami?

Schimbați versiunea din `image` și implementați (deploy). Umami își actualizează tabelele la pornire. Citiți mai întâi notele noii versiuni; dacă
ceva nu merge bine, restaurați baza de date la minutul dinaintea actualizării și reveniți la versiunea anterioară.

### Poate un asistent AI să îmi citească statisticile?

Umami are un server MCP oficial, numai pentru citire, pentru clienți precum Claude, ChatGPT și Cursor.

### Crește baza de date la nesfârșit?

Da, Umami păstrează totul până când ștergeți dumneavoastră datele. `figala db shell` deschide baza de date dacă doriți să ștergeți evenimente vechi.
