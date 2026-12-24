---
description: Conectați propriul domeniu la o aplicație Figala: înregistrările DNS, configurarea lor la furnizorul dumneavoastră de DNS, domeniul rădăcină (apex), mutarea fără întrerupere a unui domeniu online și pașii pentru fiecare furnizor de DNS (Cloudflare, INWX, Rackhost și alții).
nav: Domenii proprii
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Domenii proprii

Fiecare aplicație are o adresă sub `figala.app`. Pentru a o servi pe propriul domeniu, adăugați domeniul și configurați două înregistrări la
furnizorul dumneavoastră de DNS. Figala emite certificatul și îl reînnoiește; zona DNS o administrați dumneavoastră, noi vă spunem doar ce
trebuie configurat.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Rezultatul indică numele furnizorului dumneavoastră de DNS și conține un link către pagina sa de DNS. Cu MCP: `add_domain`, apoi `domain_status`. În `figala.toml`: `domains = ["www.example.com"]` la serviciu.

## Înregistrările

| Tip | Nume | Valoare | Motiv |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (din rezultat) | dovedește că domeniul vă aparține |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (ținta proiectului, din rezultat) | trimite traficul către Figala |

Figala verifică înregistrările în fiecare minut cu trei resolvere publice, apoi mai rar. Când ambele sunt corecte,
certificatul este emis și domeniul devine online; cu un furnizor de DNS care publică rapid, a durat 3 minute de la
CNAME până la HTTPS (2026-11-06). Dacă ceva nu este în regulă, `figala domains status` indică înregistrarea în cauză și ce arată DNS
în schimb.

- Eliminați o înregistrare `A` sau `AAAA` veche de pe același nume. O înregistrare `CAA` trebuie să permită una dintre valorile `letsencrypt.org`,
  `pki.goog`, `ssl.com` sau `digicert.com`; în caz contrar nu se poate emite niciun certificat, iar starea indică acest lucru.
- O înregistrare TXT `_acme-challenge` rămasă de la o gazdă anterioară poate bloca certificatul; ștergeți-o.
- Înregistrările de e-mail (MX, SPF, DKIM, DMARC) nu sunt modificate.

## Configurarea înregistrărilor la furnizorul dumneavoastră

Figala caută serverele de nume ale domeniului și recunoaște după ele 35 de furnizori de DNS. Pagina domeniului din panou,
`figala domains add` și `add_domain` oferă apoi:

- numele furnizorului și un link către pagina pe care clienții săi editează înregistrările DNS;
- numele înregistrărilor în forma cerută de editoarele DNS, fără domeniu (`www` și `_figala.www`; `@` este domeniul
  în sine);
- ce este specific la acel furnizor, de exemplu faptul că are nevoie de un punct la sfârșitul valorii unui `CNAME`.

### Cu un singur clic

[Domain Connect](https://www.domainconnect.org/) este un standard deschis pe care îl acceptă Cloudflare, GoDaddy, IONOS, Vercel și alți
furnizori. Acolo unde furnizorul a aprobat șablonul Figala, un buton vă duce la pagina proprie a furnizorului. Vă
autentificați acolo, vedeți înregistrările și le aprobați. Figala nu vă vede niciodată parola, nu primește acces la zona dumneavoastră DNS și
nu poate modifica nimic în ea ulterior. Linkul este semnat, iar furnizorul verifică semnătura cu cheia publică din
DNS-ul propriu al Figala.

> [!NOTE]
> Șabloanele Figala sunt gata și nu sunt încă active la niciun furnizor (24 decembrie 2026): fiecare furnizor le examinează mai întâi.
> Până când un furnizor le are, apar în schimb linkul către pagina sa de DNS și înregistrările. Figala întreabă furnizorul de fiecare dată,
> astfel că butonul apare de la sine odată ce șablonul este activ acolo.

Configurarea cu un singur clic este pentru subdomenii, inclusiv `www`. Domeniul rădăcină (apex) și o mutare cu `--migration` necesită pașii de mai jos.

## Domeniul rădăcină (apex) (example.com)

Rădăcina unei zone nu poate avea un CNAME, așa că domeniul rădăcină (apex) depinde de ce oferă furnizorul dumneavoastră de DNS. Figala recunoaște
furnizorul după serverele de nume și oferă înregistrările potrivite.

| Furnizorul dumneavoastră de DNS | Înregistrări |
|---|---|
| are ALIAS sau aplatizare CNAME (CNAME flattening) (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (sau un `CNAME` aplatizat) către aceeași țintă, înregistrarea TXT `_figala` și încă o înregistrare TXT indicată în rezultat |
| nu are | două înregistrări `A` către adresele edge ale Figala: modul `redirect` trimite `example.com` către `www.example.com`, modul `serve` servește aplicația pe acesta |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Modurile cu înregistrări `A` nu sunt încă disponibile. Până atunci, folosiți `www.example.com` ca adresă principală sau mutați
> DNS-ul domeniului la un furnizor cu ALIAS (un cont Cloudflare gratuit este suficient); înregistrările de e-mail rămân așa cum sunt.

## Mutarea fără întrerupere a unui domeniu online

Dacă domeniul servește în prezent un site în altă parte, adăugați-l cu `--migration`. Figala oferă mai întâi înregistrările TXT și emite
certificatul înainte de comutare; modificați CNAME (sau ALIAS) la final, iar noua gazdă răspunde cu un certificat valid
de la prima cerere.

```bash
figala domains add www.example.com --migration
```

## Pentru fiecare furnizor de DNS

### Cloudflare

- Înregistrarea `CNAME` poate trece prin proxy (norul portocaliu). În acest caz, propria zonă Cloudflare se află în fața rețelei edge a Figala, iar unele dintre
  setările zonei dumneavoastră (cache, reguli) se aplică înaintea celor ale noastre.
- Domeniul rădăcină (apex) funcționează cu aplatizare CNAME: adăugați `example.com` ca `CNAME`.
- Măsurat la 2026-11-06 (un cont): online cu HTTPS în 150 de secunde.

### INWX

- Domeniul rădăcină (apex) folosește o înregistrare `ALIAS`, împreună cu înregistrarea TXT suplimentară indicată în rezultat; fără acea înregistrare TXT,
  domeniul nu a devenit online, iar cu ea a devenit online în mai puțin de 2 minute (2026-11-06).
- Înregistrările MX și SPF de pe domeniul rădăcină (apex) rămân alături de ALIAS.
- Funcția „URL redirect” de la INWX răspunde doar pe `http`: `https://example.com` nu s-ar deschide, așa că Figala nu o folosește.

### Rackhost

- Servere de nume `ns1-4.dns24.hu`. Adăugați `CNAME` și `TXT` pentru un subdomeniu în editorul DNS; măsurat la
  2026-11-06: online cu HTTPS în 373 de secunde.
- Domeniul rădăcină (apex): Rackhost nu are ALIAS, așa că folosiți `www` sau mutați DNS-ul (consultați nota de mai sus).

### Alți furnizori

Înregistrările `CNAME` și `TXT` funcționează cu orice furnizor. Majoritatea editoarelor cer numele fără domeniu (`www` și
`_figala.www`), iar rezultatul îl oferă în această formă; `figala domains status` arată ce răspunde DNS, astfel încât să puteți vedea dacă
înregistrarea a ajuns pe numele corect.

## Limite

- Domeniile proprii sunt incluse într-un plan plătit: Pro 1 (mai multe cu suplimentul de +1 domeniu), Business 5; planul gratuit nu include niciunul,
  aplicația sa se află la `<name>.figala.app`. Un domeniu se numără împreună cu `www` și cu celelalte subdomenii ale sale ca unul singur.
- Un domeniu aparține unui singur proiect. După eliminare, este păstrat 30 de zile pentru organizația dumneavoastră, astfel încât nimeni altcineva să nu îl
  poată revendica între timp.
- Adăugarea unui domeniu în timpul unei implementări (deployment) înainte de autentificare nu este posibilă: revendicați mai întâi aplicația ([Implementare (deployment) înainte de autentificare](claim.md)).
