---
description: Cum stochează Figala secretele. Criptarea variabilelor, cine poate citi o valoare, unde este mascată și unde nu, build-uri, previzualizări, agenți, rotația după o scurgere, exportul și ștergerea.
nav: Cum sunt gestionate secretele
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Cum sunt gestionate secretele

Un secret este o valoare de care aplicația dumneavoastră are nevoie și pe care nimeni altcineva nu ar trebui să o vadă: o cheie API, o parolă, o cheie de semnare. Pe Figala, acesta este o
[variabilă](variables.md), iar fiecare variabilă nouă este un secret, cu excepția cazului în care numele ei are un prefix public. Această pagină arată unde este stocată
valoarea, cine o poate citi și ce trebuie făcut când un secret se scurge.

## Unde este stocată o valoare

| Loc | Cum |
|---|---|
| Baza de date a platformei | Criptată cu AES-256-GCM. Fiecare valoare are propria cheie de date, iar acea cheie este criptată la rândul ei cu o cheie principală (envelope encryption). Valoarea criptată este legată de rândul ei: copiată în alt rând, nu poate fi decriptată |
| Copiile de rezervă ale acelei baze de date | Aceleași valori criptate. Cheia principală nu se află nici în baza de date, nici în copiile ei de rezervă |
| Clusterul | Cât timp aplicația rulează, variabilele ei se află într-un Kubernetes Secret din namespace-ul propriu al proiectului, iar clusterul stochează obiectele Secret criptat |
| Aplicația dumneavoastră | Variabile de mediu ale procesului, în text simplu, așa cum le așteaptă orice aplicație |
| Implementările anterioare | Fiecare implementare păstrează o copie criptată a valorilor cu care a rulat, astfel încât un rollback să pornească aplicația așa cum era |

Cheia principală este deținută de Figala. Nu există o cheie gestionată de client: datele pe care Figala nu trebuie să le poată citi trebuie criptate
în browser sau de partea dumneavoastră, cu o cheie pe care nu o stocați niciodată aici.
[Cine administrează Figala](https://figala.dev/trust) explică ce înseamnă acest lucru.

## Cine poate citi o valoare

| Cine | Ce primește |
|---|---|
| Listarea variabilelor: panoul de control, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Numele. Valoarea unui secret este `null` pentru toată lumea, inclusiv pentru proprietari |
| `figala run`, `figala db connect` | Valorile, pentru o singură comandă locală sau conexiune. Este nevoie de un proprietar sau administrator ori de un token cu scope-ul `admin`, iar fiecare utilizare apare în jurnalul de audit |
| `figala export` | Valorile, în `variables.json` și `env/`. Numai proprietarii și administratorii îl pot porni, iar fiecare descărcare apare în jurnalul de audit |
| Agentul dumneavoastră prin MCP | Niciodată o valoare. Niciun instrument nu returnează vreuna, deci nu poate ajunge într-o conversație |
| Aplicația dumneavoastră | Propriile variabile. Alt proiect nu poate ajunge la ele |
| Personalul Figala | Interfața internă de administrare nu afișează valorile |

Modificările apar în jurnalul de audit cu numele variabilelor, fără valori.

## Unde sunt mascate valorile și unde nu

Valorile secrete cunoscute sunt înlocuite cu `[redacted]` în:

- jurnalul de build,
- jurnalul unei migrări și al unui job unic (`figala job`),
- extrasul trimis pentru explicația generată de AI a unei implementări eșuate. Acolo sunt eliminate și formatele uzuale de chei, parolele din URL-uri și
  adresele de e-mail, chiar dacă nu au fost setate niciodată ca variabilă.

**Jurnalul de rulare nu este mascat.** Ceea ce afișează aplicația dumneavoastră în timp ce rulează este stocat ca atare. Nu afișați tokenuri, antete
complete ale cererilor sau variabilele de mediu.

Valorile mai scurte de 4 caractere nu sunt mascate nicăieri: mascarea lor ar face jurnalul ilizibil.

## Secretele într-un build

- Un build primește numai variabilele marcate pentru momentul build-ului (`--build`) și pe cele cu un prefix public.
- Valoarea ajunge în build ca fișier secret montat, deci nu este scrisă într-un strat al imaginii. Un pas de build
  propriu o poate totuși copia într-un fișier: nu faceți acest lucru.
- `NEXT_PUBLIC_`, `VITE_` și celelalte [prefixe publice](variables.md#public-prefixes-and-build-time) sunt pentru valorile pe care
  le primește browserul. Orice variabilă cu un astfel de nume este publică.

## Previzualizări

O previzualizare primește variabilele organizației, ale proiectului și ale propriului mediu, niciodată pe cele de producție. O previzualizare
a unui pull request dintr-un fork nu primește niciun secret al organizației sau al proiectului și nu este construită până când un proprietar sau
un administrator nu o aprobă ([Previzualizări](previews.md)).

## Setarea unui secret în siguranță

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Pentru o valoare pe care nimeni nu trebuie să o cunoască, lăsați Figala să o creeze. În `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Nu includeți secrete în commituri: `figala deploy` nu include fișierele `.env` în încărcare.

## Când un secret se scurge

1. **Creați cheia nouă** la serviciul care a emis-o.
2. **Setați-o:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Implementați din nou:** `figala redeploy`. Instanțele care rulează păstrează valoarea veche până atunci.
4. **Revocați cheia veche** la serviciul care a emis-o. Acest pas oprește utilizarea abuzivă. Un rollback la o implementare mai veche readuce
   valoarea cu care a rulat acea implementare, deci o cheie veche nu trebuie să mai funcționeze.
5. **Verificați jurnalul de audit** din panoul de control, căutând `variables.reveal` și `variables.update`.

Ce poate fi înlocuit pe Figala:

| Credențial | Cum |
|---|---|
| Token API (`fgl_…`) | Revocați-l în panoul de control și creați unul nou. Tokenurile expiră după cel mult 365 de zile și se stochează numai un hash al lor |
| Credențial SMTP | `figala mail smtp revoke <id>`, apoi `figala mail smtp create` |
| Cheile unui bucket | `POST /v1/buckets/{id}/keys` sau pagina bucketului din panoul de control |
| Un secret generat | `figala env set SESSION_SECRET --stdin` cu o valoare nouă |
| Parola unei baze de date | Nu este disponibil încă. Accesul din internet este dezactivat în mod implicit, iar `figala db public off` îl închide imediat; în interiorul clusterului, niciun alt proiect nu poate ajunge la baza de date |

## Export și ștergere

Un export conține toate secretele, deoarece proiectul este al dumneavoastră; părțile lui sunt criptate în repaus și se descarcă prin linkuri
care funcționează timp de o oră ([Export și schimbarea furnizorului](export.md)).

Când un proiect este șters, variabilele lui sunt păstrate criptat timp de 7 zile, astfel încât proiectul să poată fi restaurat, apoi sunt șterse
definitiv.

## Raportarea unei probleme

Dacă un secret apare acolo unde această pagină spune că nu poate apărea, anunțați-ne: [Securitate](security.md).
