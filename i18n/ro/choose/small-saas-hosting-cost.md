---
description: Un SaaS mic (web, worker, job cron orar, Postgres cu restaurare la un moment dat, fișiere, 2,000 de e-mailuri) calculat la prețurile a șapte platforme de găzduire, element cu element, plus cele mai ieftine planuri Postgres cu restaurare la un moment dat.
nav: Cât costă un SaaS mic
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Cât costă găzduirea unui SaaS mic

**Răspunsul pe scurt.** Pentru un serviciu web, un worker, un job cron orar, Postgres cu restaurare la un moment dat, câteva fișiere și 2,000
de e-mailuri pe lună, calculăm 12 € pe Figala Pro, 15 € pe propriul server cu Coolify, între 20 și 31 € pe Railway, 43 € pe Fly.io, 48 €
pe Render, 60 € pe Heroku și între 75 și 143 € pe Vercel cu Neon. Baza de date cu restaurare este de obicei elementul cel mai scump. E-mailul este
inclus la Figala și se plătește separat la celelalte.

Această pagină este scrisă de Figala. Calculul folosește listele publice de prețuri ale furnizorilor, citite pe 22 decembrie 2026 și enumerate
la [Surse](sources.md#what-a-small-saas-costs). Le recitim în fiecare lună.

## Configurația calculată

| Componentă | Dimensiune |
|---|---|
| Serviciu web, pornit permanent | 0.5 vCPU, 512 MB |
| Worker, pornit permanent | 0.25 vCPU, 256 MB |
| Job cron | un minut în fiecare oră |
| Postgres | 2 GB, backupuri zilnice și restaurare la un moment dat |
| Fișiere | 5 GB |
| Trafic | 50 GB la ieșire |
| E-mail | 2,000 de mesaje |
| Echipă | două persoane |
| Regiune | în UE |

## Factura, pe lună, fără TVA

| Platformă | Total | În moneda furnizorului | Elementul cel mai scump | Fereastra de restaurare | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | planul; totul este inclus în el | orice secundă din 14 zile | inclus, 2,500 |
| **Coolify Cloud** cu un server Hetzner | **14.67 €** | $5 + 9.99 € | serverul; actualizările, backupurile și incidentele sunt în sarcina dumneavoastră | doar dumpuri programate | separat |
| **Railway** Pro | **între 20.02 și 31.38 €** | între $21.40 și $33.54 | web și baza de date; depinde de cât de solicitat este procesorul | aproximativ 4 săptămâni | separat |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, cu o mașină standby | 10 zile | separat |
| **Render** Pro | **47.94 €** | $51.25 | spațiul de lucru pentru două persoane, $25 | 7 zile | separat |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | până la 4 zile | separat |
| **Vercel** Pro cu Neon | **între 75.20 și 142.95 €** | între $80.39 și $152.81 | două locuri de utilizator și timpul de procesor | 7 zile | separat |

Conversia este făcută la cursul Băncii Centrale Europene din 22 decembrie 2026: 1 € = $1.069. E-mail **separat** înseamnă un al doilea furnizor:
Resend, de exemplu, este gratuit până la 100 de e-mailuri pe zi și costă $20 pe lună peste această limită.

Fiecare element, împreună cu ipoteza pe care se bazează, se găsește în paginile noastre de comparație: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) și
[Coolify](https://figala.dev/compare/coolify). Acestea prezintă și un proiect de hobby și o agenție cu zece site-uri, precum și cazurile în care cealaltă
platformă iese mai bine.

## Cum poate scădea totalul

- **Fără restaurare la un moment dat.** Doar cu backupuri zilnice, Heroku costă $23.12, iar Fly.io mult mai puțin, cu un Postgres pe care îl administrați
  dumneavoastră pe o mașină. În acest caz puteți pierde datele de până la o zi.
- **De unul singur.** Spațiul de lucru Render pentru o singură persoană nu are taxă lunară: totalul este atunci de aproximativ $29, cu mai puțin trafic inclus și
  o fereastră de restaurare de 3 zile.
- **Pe propriul server.** Serverul este ieftin; prețul este timpul dumneavoastră. Luați în calcul actualizările, backupul pe care trebuie să îl testați și
  cine este treaz când se umple discul.
- **Pe un plan gratuit.** Pentru un test sau un proiect secundar. Cel de la Figala are un serviciu web, un job cron și un Postgres cu backupuri
  zilnice pentru 0 €, dar nu are worker separat și nici domeniu propriu, iar aplicația intră în repaus când nu o vizitează nimeni.

## Cum poate crește totalul

- **Traficul.** 50 GB înseamnă puțin. Platformele cu plată în funcție de utilizare și cele cu o cotă inclusă facturează fiecare GB peste aceasta. Consultați
  [Găzduirea aplicațiilor la preț fix](fixed-price-app-hosting.md).
- **Mai multă memorie.** La planurile fixe treceți la unul mai mare; la cele cu plată în funcție de utilizare, factura urmează memoria.
- **Un al doilea mediu.** O copie de staging dublează serviciul web, workerul și baza de date pe majoritatea platformelor.
- **Persoanele.** Unele platforme taxează fiecare loc de utilizator.

## Postgres cu restaurare la un moment dat: cele mai mici planuri

Un backup zilnic vă redă starea de noaptea trecută. Restaurarea la un moment dat vă redă minutul dinaintea acelui `DELETE` greșit. Acestea sunt
cele mai mici planuri pentru care am găsit-o documentată:

| Bază de date | Cel mai mic plan care o include | Preț pe lună | Cât de mult în urmă |
|---|---|---|---|
| **Neon** | Free | $0 | 6 ore |
| **Nodion** | 256 MB cu opțiunea de backup | 1.80 € | 7 zile |
| **PlanetScale Postgres** | PS-5, un nod | $5 | 2 zile |
| **Render** | 256 MB într-un spațiu de lucru Hobby | $6 | 3 zile |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 zile |
| **Crunchy Bridge** | Hobby-0 | $9 plus stocarea | 10 zile |
| **UpCloud** | Developer, 1 GB | 9 € | 3 zile |
| **Figala** Pro | 512 MB, în planul care include aplicația | 12 € | 14 zile |
| **DigitalOcean** | un nod, 1 GB | $15 | 7 zile |
| **Sliplane** | PG Starter | 19 € | 7 zile |
| **Ubicloud** | hobby-1 | $19.54 | 7 zile |
| **Fly.io** | Managed Postgres Basic | $38 plus stocarea | 10 zile |
| **Heroku** | Standard-0 | $50 | până la 4 zile |
| **Aiven** | Startup | $75 | 2 zile |
| **Supabase** | Pro cu suplimentul | $125 | 7 zile |

Railway păstrează aproximativ patru săptămâni fără o taxă separată, dar facturează stocarea folosită; funcția este dezactivată implicit. Hostim.dev afirmă
că nu oferă așa ceva. Pentru Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio și Ploi Cloud nu am găsit nimic despre acest subiect în
documentația lor.

Puneți încă trei întrebări: restaurarea se face **lângă** baza de date care rulează sau peste ea, cât durează și dacă a încercat-o
cineva. Pe Figala, restaurarea se face într-o bază de date nouă, lângă cea veche; le comparați pe cele două și apoi comutați. O dată pe lună
restaurăm backupul fiecărui Postgres plătit într-un cluster temporar și îi numărăm tabelele și rândurile, iar rezultatul se află pe
pagina bazei de date. [Baze de date](../databases.md)

## Întrebări

### De ce este baza de date atât de scumpă?

Un Postgres administrat este o mașină de sine stătătoare, adesea cu un standby, iar cineva se ocupă de backupuri. Pe Figala Pro,
baza de date are 512 MB de memorie și niciun standby; un standby pe o a doua mașină este inclus în Business, 49 €.

### Sunt suficienți 12 € când aplicația crește?

Pro are 1 GB de memorie și 2 vCPU pentru aplicație, 5 GB de bază de date și 500 GB de trafic. Peste acestea, pasul următor este Business
sau un supliment. Aplicația nu generează singură o factură: atinge o limită, primiți o notificare și decideți dumneavoastră.

### Pot verifica cifrele?

Da. [Sursele](sources.md#what-a-small-saas-costs) sunt publice, iar ipotezele se află în paginile de comparație. Dacă găsiți o greșeală, scrieți la support@figala.dev și o
corectăm.
