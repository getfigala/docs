---
description: Găzduire de aplicații cu un preț lunar fix în locul facturării în funcție de utilizare: ce este inclus în preț, ce se întâmplă peste limită și care prețuri „fixe” au totuși o taxă de trafic.
nav: Găzduire de aplicații la preț fix
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Găzduire de aplicații cu un preț lunar fix

**Răspunsul pe scurt.** Figala, Pethost, Sliplane și Hostim.dev vând găzduire de aplicații la un preț care nu crește odată cu traficul. Render
și DigitalOcean App Platform au prețuri fixe pe instanță, cu o taxă de trafic peste o cotă inclusă, deci factura lor poate crește.
Railway, Vercel, Fly.io, Northflank și Upsun facturează ceea ce utilizați. La un preț fix, întrebarea care trebuie pusă este: ce se întâmplă la
limită?

Această pagină este scrisă de Figala. Informațiile despre ceilalți provin din paginile lor, citite la 23 decembrie 2026 și enumerate
la [Surse](sources.md#fixed-price-app-hosting). Prețurile sunt pe lună, fără TVA.

## Prețuri care nu cresc

| Platformă | Preț | Ce primiți | Bază de date | La limită |
|---|---|---|---|---|
| **Figala** Pro | 12 € pe proiect | până la 3 servicii în 1 GB de memorie și 2 vCPU, un domeniu propriu, 2,500 de e-mailuri, 25 GB de fișiere, 500 GB de trafic | Postgres, MariaDB sau Valkey incluse, Postgres cu restaurare la orice secundă din 14 zile | aplicația încetinește sau repornește; primiți o notificare la 80%; fără taxă de depășire |
| **Figala** Studio | 39 € | același lucru pentru mai multe proiecte dintr-o rezervă comună, 4 cu domeniu propriu | inclusă | la fel |
| **Pethost** Starter | 9.99 € | o mașină cu 2 vCPU, 3 GB de memorie și 30 GB de disc, pentru oricâte proiecte încap | pe aceeași mașină | peste o medie zilnică de 100 Mbit/s, mașina este încetinită la 100 Mbit/s; fără costuri suplimentare pe factură |
| **Sliplane** server Starter | 9 € | 1 vCPU, 1 GB de memorie, 20 GB de disc, oricâte servicii | propriul dumneavoastră container; Postgres administrat de la 19 € | fără plafon strict de trafic; sub 1 TB este „clar în regulă”, depășirea de durată se discută cu dumneavoastră |
| **Hostim.dev** | de la 2.50 € pe aplicație | 1 vCPU, 1 GB de memorie | Postgres cu 256 MB la 0 €, 1 GB la 1 € | traficul nu este contorizat; termenii permit suspendarea pentru utilizare excesivă, fără a indica o cifră |
| **Coolify Cloud** | $5 pentru două servere | panoul de control; serverele le aduceți dumneavoastră | pe serverul dumneavoastră | regulile proprii ale serverului dumneavoastră |

## Preț fix, cu o taxă peste o cotă inclusă

| Platformă | Preț | Trafic inclus | Peste această cotă |
|---|---|---|---|
| **Render** | $7 pentru o aplicație cu 512 MB; Postgres de la $6 | 5 GB pe Hobby, 25 GB pe Pro | $0.15 pe GB |
| **DigitalOcean App Platform** | $5 pentru o aplicație cu 512 MiB; o bază de date de dezvoltare la $7, una administrată de la $15 | 50 GiB | $0.02 pe GiB |
| **Dokploy Cloud** Hobby | $19.99 cu un server | 2 TB | $0.03 pe GB |

**Heroku** se află între cele două: un dyno Basic costă $7 și un Postgres Essential-0 $5, iar traficul are o limită flexibilă de 2 TB
pe aplicație; nu am găsit nicio taxă pe GB. **Hostinger** oferă aplicații web de la $3.99 pe lună dacă plătiți 48 de luni în avans, cu reînnoire la
$16.99; baza de date este MySQL.

## Cele trei întrebări

1. **Poate factura să crească de la sine?** Traficul, minutele de build, stocarea și e-mailurile sunt elementele obișnuite. Pe Figala, niciunul dintre
   ele nu poate face factura să crească: un plan mai mare sau un supliment este întotdeauna decizia dumneavoastră, în pagina de plată.
2. **Ce face aplicația la limită?** Poate să încetinească, să repornească, să răspundă cu erori sau să fie suspendată. Este mai bine
   să știți fiecare dintre aceste lucruri înainte de ziua aglomerată.
3. **Ce nu este inclus în preț?** Adăugați baza de date, copiile ei de rezervă, un al doilea serviciu, e-mailul și domeniul propriu și
   comparați suma respectivă. [Cât costă găzduirea unui SaaS mic](small-saas-hosting-cost.md) face acest calcul pentru un caz de utilizare.

## Prețul fix și agenții AI

Un agent care lucrează la aplicația dumneavoastră implementează (deploy) des și poate porni servicii din proprie inițiativă. La facturarea în funcție de utilizare, fiecare pas costă
ceva, iar dumneavoastră vedeți acest lucru mai târziu. La un preț fix, agentul poate atinge o limită, nu o factură mai mare. Pe Figala, niciun instrument al
agentului nu poate plăti sau schimba planul: agentul vă dă linkul către pagina de plată, iar dumneavoastră decideți.

## Când este mai bună facturarea în funcție de utilizare

- **Aplicația dumneavoastră rulează câteva minute pe zi:** plătiți pentru minute. Planul gratuit Figala este un alt răspuns: aplicația intră în repaus când nu o
  vizitează nimeni și nu costă nimic.
- **Încărcarea dumneavoastră are vârfuri mari:** platformele cu facturare în funcție de utilizare adaugă singure mașini. Pe un plan fix, cumpărați memoria pentru
  vârf.
- **Aveți nevoie de mai mult de o regiune.** Figala are una singură.

## Întrebări

### Limitează Figala viteza traficului?

Nu. Pe un plan plătit, traficul lunar este orientativ: primiți o notificare la 80%, iar dacă îl depășiți permanent, vă contactăm și
vă propunem un plan potrivit. Nu există niciun cost suplimentar și nicio încetinire automată. Pe planul gratuit este o limită strictă de 10 GB: peste
aceasta, aplicația afișează o pagină de informare până la sfârșitul lunii.

### Prețul este pe aplicație sau pe cont?

Pe Free, Pro și Business este pe proiect: web, worker, job cron, bază de date, fișiere și e-mail împreună. Studio și Agency au
un singur preț pentru întreaga organizație.

### Este inclus TVA-ul?

Nu. Toate prețurile de pe această pagină sunt nete. O companie din UE cu un număr de TVA valid plătește prețul net pe Figala; pentru o
persoană fizică, pagina de plată afișează totalul cu TVA înainte de comandă.
