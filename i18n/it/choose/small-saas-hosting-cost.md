---
description: Un piccolo SaaS (web, worker, cron job orario, Postgres con ripristino a un momento preciso, file, 2,000 e-mail) con i prezzi di sette piattaforme di hosting, voce per voce, più i piani Postgres più economici con ripristino a un momento preciso.
nav: Quanto costa un piccolo SaaS
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Quanto costa ospitare un piccolo SaaS

**Risposta breve.** Per un servizio web, un worker, un cron job orario, Postgres con ripristino a un momento preciso, alcuni file e 2,000
e-mail al mese, calcoliamo 12 € su Figala Pro, 15 € su un tuo server con Coolify, da 20 a 31 € su Railway, 43 € su Fly.io, 48 €
su Render, 60 € su Heroku e da 75 a 143 € su Vercel con Neon. Il database con ripristino è di solito la voce più grande. L'e-mail è
inclusa in Figala e si paga a parte sulle altre piattaforme.

Questa pagina è scritta da Figala. Il calcolo usa i listini pubblici dei fornitori, letti il 22 dicembre 2026 ed elencati
in [Fonti](sources.md#what-a-small-saas-costs). Li rileggiamo ogni mese.

## Il carico di lavoro

| Parte | Dimensione |
|---|---|
| Servizio web, sempre attivo | 0.5 vCPU, 512 MB |
| Worker, sempre attivo | 0.25 vCPU, 256 MB |
| Cron job | un minuto ogni ora |
| Postgres | 2 GB, backup giornalieri e ripristino a un momento preciso |
| File | 5 GB |
| Traffico | 50 GB in uscita |
| E-mail | 2,000 messaggi |
| Team | due persone |
| Regione | nell'UE |

## Il conto, al mese, IVA esclusa

| Piattaforma | Totale | Nella valuta del fornitore | La voce più grande | Finestra di ripristino | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | il piano; include tutto | qualsiasi secondo di 14 giorni | inclusa, 2,500 |
| **Coolify Cloud** con un server Hetzner | **14.67 €** | $5 + 9.99 € | il server; aggiornamenti, backup e incidenti sono a carico tuo | solo dump pianificati | a parte |
| **Railway** Pro | **da 20.02 a 31.38 €** | da $21.40 a $33.54 | web e database; dipende da quanto è occupato il processore | circa 4 settimane | a parte |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, con una macchina in standby | 10 giorni | a parte |
| **Render** Pro | **47.94 €** | $51.25 | il workspace per due persone, $25 | 7 giorni | a parte |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | fino a 4 giorni | a parte |
| **Vercel** Pro con Neon | **da 75.20 a 142.95 €** | da $80.39 a $152.81 | due postazioni utente e il tempo di processore | 7 giorni | a parte |

Conversione al tasso della Banca centrale europea del 22 dicembre 2026: 1 € = $1.069. E-mail **a parte** significa un secondo fornitore:
Resend, per esempio, è gratuito fino a 100 e-mail al giorno e oltre questa soglia costa $20 al mese.

Ogni voce, con l'ipotesi su cui si basa, è nelle nostre pagine di confronto: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) e
[Coolify](https://figala.dev/compare/coolify). Mostrano anche un progetto hobby e un'agenzia con dieci siti, e i casi in cui l'altra
piattaforma risulta migliore.

## Come può scendere il totale

- **Senza ripristino a un momento preciso.** Con i soli backup giornalieri, Heroku costa $23.12, e Fly.io molto meno con un Postgres che gestisci
  tu su una macchina. In quel caso puoi perdere fino a un giorno di dati.
- **Da solo.** Il workspace di Render per una persona non ha un canone mensile: il totale è quindi di circa $29, con meno traffico incluso e
  una finestra di ripristino di 3 giorni.
- **Su un tuo server.** Il server costa poco; il prezzo è il tuo tempo. Considera gli aggiornamenti, il backup che devi testare e
  chi è sveglio quando il disco è pieno.
- **Su un piano gratuito.** Per una prova o un progetto secondario. Quello di Figala ha un servizio web, un cron job e un Postgres con backup
  giornalieri per 0 €, ma nessun worker separato e nessun dominio personalizzato, e l'app va in sospensione quando nessuno la visita.

## Come può salire il totale

- **Traffico.** 50 GB sono pochi. Le piattaforme a consumo e quelle con una quota inclusa fatturano ogni GB oltre tale quota. Vedi
  [Hosting di app a prezzo fisso](fixed-price-app-hosting.md).
- **Più memoria.** Con i piani fissi passi a uno più grande; con quelli a consumo il conto segue la memoria.
- **Un secondo ambiente.** Una copia di staging raddoppia il web, il worker e il database sulla maggior parte delle piattaforme.
- **Persone.** Alcune piattaforme fatturano per postazione utente.

## Postgres con ripristino a un momento preciso: i piani più piccoli

Un backup giornaliero ti restituisce la notte scorsa. Il ripristino a un momento preciso ti restituisce il minuto prima del `DELETE` sbagliato. Questi sono i
piani più piccoli per cui lo abbiamo trovato documentato:

| Database | Piano più piccolo che lo include | Prezzo al mese | Quanto indietro nel tempo |
|---|---|---|---|
| **Neon** | Free | $0 | 6 ore |
| **Nodion** | 256 MB con l'opzione di backup | 1.80 € | 7 giorni |
| **PlanetScale Postgres** | PS-5, un nodo | $5 | 2 giorni |
| **Render** | 256 MB su un workspace Hobby | $6 | 3 giorni |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 giorni |
| **Crunchy Bridge** | Hobby-0 | $9 più lo spazio di archiviazione | 10 giorni |
| **UpCloud** | Developer, 1 GB | 9 € | 3 giorni |
| **Figala** Pro | 512 MB, nel piano insieme all'app | 12 € | 14 giorni |
| **DigitalOcean** | un nodo, 1 GB | $15 | 7 giorni |
| **Sliplane** | PG Starter | 19 € | 7 giorni |
| **Ubicloud** | hobby-1 | $19.54 | 7 giorni |
| **Fly.io** | Managed Postgres Basic | $38 più lo spazio di archiviazione | 10 giorni |
| **Heroku** | Standard-0 | $50 | fino a 4 giorni |
| **Aiven** | Startup | $75 | 2 giorni |
| **Supabase** | Pro con il componente aggiuntivo | $125 | 7 giorni |

Railway conserva circa quattro settimane senza un costo separato, ma fattura lo spazio di archiviazione utilizzato; la funzione è disattivata per impostazione predefinita. Hostim.dev dichiara
di non averlo. Per Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio e Ploi Cloud non abbiamo trovato nulla al riguardo nella loro
documentazione.

Poni altre tre domande: il ripristino avviene **accanto** al database in esecuzione o lo sovrascrive, quanto tempo richiede, e
qualcuno lo ha mai provato? Su Figala avviene in un nuovo database accanto a quello vecchio; confronti i due e poi passi al nuovo. Una volta al mese
ripristiniamo il backup di ogni Postgres a pagamento in un cluster temporaneo e ne contiamo le tabelle e le righe, e il risultato è nella
pagina del database. [Database](../databases.md)

## Domande

### Perché il database è così costoso?

Un Postgres gestito è una macchina a sé, spesso con uno standby, e qualcuno si occupa dei backup. Su Figala Pro il
database ha 512 MB di memoria e nessuno standby; uno standby su una seconda macchina è incluso in Business, 49 €.

### 12 € bastano quando l'app cresce?

Pro ha 1 GB di memoria e 2 vCPU per l'app, 5 GB di database e 500 GB di traffico. Oltre questi valori il passo successivo è Business
o un componente aggiuntivo. L'app non genera una fattura da sola: raggiunge un limite, ricevi un avviso e decidi tu.

### Posso verificare i numeri?

Sì. Le [fonti](sources.md#what-a-small-saas-costs) sono pubbliche, le ipotesi sono nelle pagine di confronto. Se trovi un errore, scrivi a support@figala.dev e lo
correggiamo.
