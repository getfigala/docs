---
description: Ospita in autonomia un'app creata con Lovable: che cosa Lovable ti permette di portare con te, che cosa cambia tra le app React e Vite meno recenti e le app TanStack Start più recenti, e che cosa succede a Supabase.
nav: Ospitare un'app Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Ospitare in autonomia un'app creata con Lovable

**Risposta breve.** Il codice e i dati di un'app Lovable sono tuoi, e Lovable documenta come eseguirli altrove. Per prima cosa sincronizza il progetto
con GitHub. Un'app React e Vite meno recente è una cartella di file statici, che qualsiasi host statico può servire; un'app TanStack Start più recente
ha bisogno di un host che esegua Node. La questione che richiede lavoro è il backend: mantenere Supabase, oppure spostare le tabelle in un semplice Postgres
e metterci davanti un piccolo server. Un agente può fare l'una o l'altra cosa a partire da una sola frase.

Questa pagina è scritta da Figala. Le informazioni su Lovable provengono dalla sua documentazione, letta il 23 dicembre 2026 ed elencata
in [Fonti](sources.md#host-a-lovable-app).

## Che tipo di app hai

| | App meno recenti | App più recenti |
|---|---|---|
| Framework | React con Vite | TanStack Start |
| La build produce | file statici in `dist/` | un server e file statici |
| Può essere eseguita su | qualsiasi host statico o CDN | un host che esegue un server Node o un container |
| Come riconoscerla | `package.json` contiene `vite` e non `@tanstack/react-start` | `package.json` contiene `@tanstack/react-start` |

## Due modi per spostarla

**Solo l'app.** Supabase, o il backend integrato di Lovable, resta dov'è. Sposti l'hosting, il dominio e i deployment.
È un'operazione rapida: la build ha bisogno delle stesse variabili `VITE_` di prima.

**L'app e i dati.** Le tabelle passano in un Postgres che controlli tu, e l'app le legge attraverso il proprio server. Richiede più lavoro,
perché in molte app Lovable il browser comunica direttamente con Supabase. Le parti da sostituire sono:

| Nell'app Lovable | Senza Supabase |
|---|---|
| `supabase.from("todos").select()` nel browser | una route del tuo server che esegue la query |
| Row-level security come unica protezione | in quella route, un controllo dell'utente che ha eseguito l'accesso |
| Supabase Auth | una libreria di login nella tua app, per esempio Better Auth |
| Supabase Storage | archiviazione file con un client S3 |
| Edge function | route del server |
| `supabase/migrations` | lo stesso SQL, senza le parti `auth.` e `storage.` |

Se la tua app usa insieme Auth, Storage, Realtime ed edge function, restare con Supabase richiede meno lavoro, ed è un buon
prodotto. Sposta i dati se ti servono le tabelle, o se tutto deve stare presso un unico fornitore nell'UE.

## Quanto costa

| | Prezzo al mese |
|---|---|
| **Figala** Free | 0 €: l'app e un Postgres con backup giornalieri su `<name>.figala.app`; va in sospensione quando nessuno la visita |
| **Figala** Pro | 12 € IVA esclusa: il tuo dominio, sempre attiva, Postgres con ripristino a qualsiasi secondo nell'arco di 14 giorni, e-mail dell'app |
| **Un host statico** per un'app meno recente | spesso gratuito; il backend è separato |

## Far spostare l'app a un agente

Clona il repository con cui Lovable si sincronizza, aprilo in Claude Code, Cursor o Codex e dai all'agente una di queste richieste:

<!-- prompt -->

> Leggi https://figala.dev/agents.md e metti online questa app su Figala. Lascia Supabase così com'è.

<!-- /prompt -->

<!-- prompt -->

> Leggi https://figala.dev/agents.md e metti online questa app su Figala. Sposta le tabelle da Supabase a un database Postgres
> di Figala e dimmi che cos'altro usava Supabase.

<!-- /prompt -->

Abbiamo misurato la seconda richiesta quattro volte con Claude Code, su una piccola app di cose da fare (React, Vite, una tabella in `supabase/migrations`).
Ogni esecuzione si è conclusa con l'app online e la tabella nel Postgres di Figala. Ha richiesto tra 8 e 14 minuti, e l'unico passaggio a carico di una
persona è stato il link di accesso. L'agente ha scritto un piccolo server Node per i file e le query, e ha riscritto la migrazione.
Un'app con accesso degli utenti e caricamento di file richiede più tempo, e devi testarla.

## A mano

1. In Lovable, collega il progetto a GitHub e clona il repository.
2. Eseguilo sul tuo computer: `npm ci`, `npm run build`. Se qui non funziona, non funziona su nessun host.
3. Distribuisci la cartella: `npx figala deploy`. Abbiamo provato entrambi i tipi il 23 dicembre 2026 senza alcuna configurazione: l'app Vite è stata
   compilata e servita come sito statico, la nuova app TanStack Start è stata eseguita sul proprio server Node.
4. Imposta le variabili di cui la build ha bisogno, `figala env set VITE_SUPABASE_URL=…`, e distribuisci di nuovo: una variabile `VITE_` viene
   scritta nei file al momento della build.
5. Per portare i dati, copia il database Postgres come descritto in [Migrare da un'altra piattaforma](../migrate.md).
6. In Supabase, aggiungi il nuovo indirizzo agli indirizzi di reindirizzamento consentiti, altrimenti l'accesso riporta a quello vecchio.
7. Quando tutto funziona, sposta [il dominio](../domains.md).

## Posso ancora modificarla in Lovable?

Sì, se hai spostato solo l'app: Lovable continua a sincronizzarsi con GitHub, e Figala distribuisce ogni push del repository collegato.
Se hai sostituito Supabase, continua con un agente di programmazione. Lovable scriverebbe nuovo codice per il proprio backend.

## Domande

### `VITE_SUPABASE_ANON_KEY` è un segreto?

No, è pensata per stare nel browser. A proteggere i dati è la row-level security su ogni tabella. La chiave `service_role` è
un segreto e non deve mai trovarsi in una variabile `VITE_`.

### Funziona anche per Bolt e v0?

Gli stessi passaggi funzionano per un progetto con un `package.json`. Il report di migrazione di Figala cerca il client Supabase nei progetti Lovable
e Bolt e i pacchetti propri di Vercel negli altri.

### I miei utenti devono registrarsi di nuovo?

Se mantieni Supabase Auth, no. Se lo sostituisci, pianifica il cambiamento: gli hash delle password possono essere spostati solo se la nuova libreria accetta lo
stesso formato.
