---
description: Treisprezece platforme de găzduire a aplicațiilor care rulează în Europa, comparate după compania care le operează, proprietarul serverelor, backupurile Postgres, joburile în fundal și prețul de pornire cu o bază de date.
nav: Găzduire europeană de aplicații
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Platforme europene de găzduire a aplicațiilor, comparate

**Răspuns scurt.** Pentru o aplicație cu o bază de date care trebuie să rămână în UE, luați în considerare Scalingo și Clever Cloud (Franța), Sliplane
și Nodion (Germania), Upsun și Scaleway (Franța), Zerops (Republica Cehă) și Figala (o companie britanică cu servere în
Germania). Dacă serverele nu trebuie să aparțină unei companii americane, verificați mai întâi Scalingo, Clever Cloud la Paris, Sliplane și
Hostim.dev și cereți-le lista completă a subprocesatorilor. Platforma partajată Northflank rulează pe Google Cloud și
Azure, iar Figala folosește Cloudflare, o companie americană, la edge-ul rețelei.

Această pagină este scrisă de Figala. Informațiile despre celelalte platforme provin din propriile lor pagini, citite la 23 decembrie 2026 și enumerate
la [Surse](sources.md#european-app-hosting). „Nedocumentat” înseamnă că nu am găsit nicio declarație, nu înseamnă „nu”.

## Cine o operează și pe serverele cui

| Platformă | Companie | Unde rulează aplicația și baza dumneavoastră de date | Ale cui sunt serverele | Acord de prelucrare a datelor |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Regatul Unit | Nuremberg, Germania | netcup (Germania); Cloudflare (SUA) la edge-ul rețelei și pentru stocarea fișierelor și a backupurilor în jurisdicția sa din UE | [public](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Franța | Franța | 3DS Outscale (Franța) | public |
| **Clever Cloud** | Clever Cloud SAS, Franța | Paris și alte regiuni, inclusiv în afara Europei | proprii la Paris; în alte locuri OVHcloud, Scaleway, Ionos și alții | public |
| **Sliplane** | Sliplane GmbH, Germania | Germania, Finlanda, de asemenea SUA și Singapore | Hetzner în Europa | public |
| **Nodion** | Nodion GmbH, Germania | Frankfurt, de asemenea SUA și Singapore | Leaseweb | în panoul de control |
| **Hostim.dev** | HOSTIM.DEV UG, Germania | Falkenstein, Germania | Hetzner | public |
| **Pethost** | o întreprindere individuală înregistrată în Polonia | în UE, locul nu este numit | comunicat la cerere | nedocumentat |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Franța | Paris, Amsterdam, Varșovia, Milano | proprii | public |
| **Upsun** | Platform.sh SAS, Franța | se alege pentru fiecare proiect | AWS, Google Cloud, Azure, IBM Cloud sau OVHcloud | public |
| **Northflank** | Northflank Ltd, Regatul Unit | mai multe regiuni europene | Google Cloud; Azure pentru planul gratuit; este posibilă folosirea propriului cont de cloud | nedocumentat |
| **Zerops** | Zerops s.r.o., Republica Cehă | Praga, de asemenea SUA | vshosting la Praga | public |
| **Ploi Cloud** | Ploi Cloud B.V., Țările de Jos | Amsterdam, Frankfurt, Londra, de asemenea SUA | UpCloud (Finlanda) | neverificat |
| **Deploio** | Nine Internet Solutions AG, Elveția | Elveția | proprii | neverificat |

## Baza de date, joburile, e-mailul și prețul

Prețul este pentru o aplicație care nu intră niciodată în repaus, cu 512 MB până la 1 GB de memorie, și cel mai mic Postgres administrat care nu este o bază de date
gratuită de test, pe lună, fără TVA. Cu excepția Figala, Pethost și a rândurilor cu un singur preț, este suma calculată de noi din prețurile afișate.

| Platformă | Backupuri Postgres | Worker și cron | E-mail din aplicație | Aplicație și Postgres |
|---|---|---|---|---|
| **Figala** Pro | la orice secundă din ultimele 14 zile, incluse | da, ambele | 2,500 pe lună incluse | 12 €, cu un domeniu propriu |
| **Scalingo** | zilnice și la un moment dat (7 zile pe Starter), incluse | da; containerele planificatorului se facturează | neinclus | 21.60 € |
| **Clever Cloud** | zilnice, păstrate 7 zile; la un moment dat prin serviciul de asistență | da; fără workeri în aplicațiile Docker | supliment contra cost (MailPace) | aproximativ 10.90 € |
| **Sliplane** | la un moment dat, 7 zile, incluse | workeri ca servicii; cron nedocumentat | nedocumentat | 28 € |
| **Nodion** | opționale, 20% din prețul bazei de date pentru 7 zile | da, ambele | releu propriu, 0.00025 € per mesaj | 5 €, în funcție de utilizare; 5.60 € cu backupuri pe 7 zile |
| **Hostim.dev** | zilnice, păstrate 7 zile; fără restaurare la un moment dat | da | neinclus | 3.50 € |
| **Pethost** | în fiecare noapte, păstrate 14 zile | orice în Docker; cron la nivel de platformă nedocumentat | neinclus | 9.99 € pentru o mașină pe care o împart aplicațiile și bazele de date |
| **Scaleway** | zilnice, păstrate 7 zile | declanșatoare cron | produs separat, 300 pe lună gratuit | aproximativ 26.60 € plus stocarea |
| **Upsun** | zilnice, păstrate implicit 2 zile | da, ambele | inclus, prin SendGrid | de la 9 € per proiect plus resursele |
| **Northflank** | programări orare, zilnice sau săptămânale | da, ambele | nedocumentat | aproximativ $25 |
| **Zerops** | zilnice, săptămânale și lunare | cron inclus | numai portul 587 | în funcție de utilizare; $3.60 pentru 1 GB de memorie și un CPU partajat |
| **Ploi Cloud** | automate, perioadă de păstrare nedocumentată | un worker este o aplicație separată, cu plată | neverificat | 30.66 € |
| **Deploio** | zilnice | da, ambele | neverificat | 23 CHF |

Prețurile de pornire ascund diferențe. Sliplane vă permite și să rulați propriul container Postgres pe serverul pentru care plătiți, fără
cost suplimentar și fără backupuri administrate. Hostim.dev și Nodion sunt cele mai ieftine pentru o singură aplicație mică; Pethost, pentru multe aplicații mici.

## Ce poate însemna „în UE”

Există trei întrebări separate, iar o platformă poate răspunde diferit la fiecare:

1. **Unde sunt stocate datele?** Regiunea aplicației, a bazei de date și a backupurilor. Toate platformele de mai sus au o locație în
   Europa; la unele trebuie să o alegeți când creați proiectul.
2. **Ce companie le prelucrează?** O companie din afara UE are nevoie de un temei juridic pentru transfer. UE are decizii privind caracterul adecvat al nivelului de protecție
   pentru Regatul Unit și Elveția.
3. **Cine deține infrastructura de dedesubt?** Un proprietar american poate primi un ordin de la o autoritate americană chiar dacă
   serverul se află la Frankfurt. Dacă acest lucru contează este decizia dumneavoastră sau a clientului dumneavoastră.

Pentru evidențele dumneavoastră GDPR aveți nevoie de acordul de prelucrare a datelor și de lista subprocesatorilor. Cele ale Figala sunt publice:
[acordul](https://figala.dev/legal/dpa), [subprocesatorii](https://figala.dev/legal/subprocessors).

## Când să alegeți fiecare platformă

- **Nicio companie americană pe traseul datelor dumneavoastră:** întrebați Scalingo sau Clever Cloud pentru regiunea sa din Paris. Figala nu se potrivește:
  Cloudflare se află în fața aplicațiilor și stochează backupurile.
- **Un mediu certificat pentru sectorul public francez:** Scalingo are o regiune SecNumCloud la cerere.
- **Cel mai mic preț pentru o singură aplicație mică:** Hostim.dev sau Nodion.
- **Multe proiecte mici la un singur preț:** Pethost, un server Sliplane sau planurile Studio și Agency de la Figala.
- **Un preț fix care include baza de date, restaurarea, e-mailul și domeniul, cu operare de către agentul dumneavoastră AI:** Figala.
- **Mai multe regiuni sau o regiune în afara Europei:** Clever Cloud, Northflank sau Upsun.

## Întrebări

### Este Figala o companie din UE?

Nu. Figala Tech Ltd este înregistrată în Regatul Unit. Aplicațiile, bazele de date și buildurile rulează la Nuremberg, Germania, iar
backupurile sunt stocate în UE.

### Care dintre ele are un plan gratuit?

Figala are unul fără limită de timp și fără card; aplicația intră în repaus când nu o vizitează nimeni. Northflank are un sandbox gratuit
care cere un card. Scalingo are o perioadă de probă de 30 de zile, Upsun de 15 zile, Hostim.dev și Ploi Cloud de 5 zile.

### Cum migrez de la Heroku, Render, Railway sau Vercel?

[Migrarea de pe altă platformă](../migrate.md) conține pașii, iar [convertorul Docker Compose](../docker-compose.md)
scrie configurația pornind de la fișierul dumneavoastră.
