---
description: Conectați propriul domeniu la o aplicație Figala: înregistrările DNS, domeniul rădăcină (apex), mutarea unui domeniu online fără întrerupere și pașii pentru fiecare furnizor DNS (Cloudflare, INWX, Rackhost și alții).
nav: Domenii proprii
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Domenii proprii

Fiecare aplicație are o adresă sub `figala.app`. Pentru a o servi pe propriul domeniu, adăugați domeniul și setați două
înregistrări la furnizorul DNS. Figala emite certificatul și îl reînnoiește; zona DNS o gestionați dumneavoastră, noi vă
spunem doar ce trebuie să setați.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Cu MCP: `add_domain`, apoi `domain_status`. În `figala.toml`: `domains = ["www.example.com"]` la nivelul serviciului.

## Înregistrările

| Tip | Nume | Valoare | De ce |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (din rezultat) | dovedește că domeniul vă aparține |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (ținta proiectului, din rezultat) | trimite traficul către Figala |

Figala verifică înregistrările în fiecare minut cu trei resolvere publice, apoi mai rar. Când ambele sunt corecte,
certificatul este emis și domeniul devine online; la un furnizor DNS care publică rapid, de la CNAME la HTTPS au trecut
3 minute (2026-11-06). Dacă ceva nu este în regulă, `figala domains status` indică ce înregistrare și ce arată DNS
în locul ei.

- Ștergeți o înregistrare `A` sau `AAAA` veche cu același nume. O înregistrare `CAA` trebuie să permită una dintre
  `letsencrypt.org`, `pki.goog`, `ssl.com` sau `digicert.com`; altfel nu poate fi emis niciun certificat, iar statusul indică acest lucru.
- O înregistrare TXT `_acme-challenge` rămasă de la o gazdă anterioară poate bloca certificatul; ștergeți-o.
- Înregistrările de e-mail (MX, SPF, DKIM, DMARC) rămân neatinse.

## Domeniul rădăcină (apex, example.com)

Rădăcina unei zone nu poate avea un CNAME, așa că domeniul rădăcină depinde de ce oferă furnizorul dumneavoastră DNS.
Figala recunoaște furnizorul după serverele de nume și indică înregistrările potrivite.

| Furnizorul dumneavoastră DNS | Înregistrări |
|---|---|
| are ALIAS sau aplatizare CNAME (CNAME flattening) (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (sau un `CNAME` aplatizat) către aceeași țintă, TXT-ul `_figala` și încă un TXT indicat în rezultat |
| nu are | două înregistrări `A` către adresele edge ale Figala: modul `redirect` trimite `example.com` către `www.example.com`, modul `serve` servește aplicația pe acest domeniu |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Modurile cu înregistrări `A` nu sunt încă disponibile. Până atunci, folosiți `www.example.com` ca adresă principală sau
> mutați DNS-ul domeniului la un furnizor cu ALIAS (un cont Cloudflare gratuit este suficient); înregistrările de e-mail rămân neschimbate.

## Mutarea unui domeniu online fără întrerupere

Dacă domeniul servește în prezent un site în altă parte, adăugați-l cu `--migration`. Figala vă indică mai întâi înregistrările TXT și
emite certificatul înainte de comutare; schimbați CNAME-ul (sau ALIAS-ul) la final, iar noua gazdă răspunde cu un certificat valid
încă de la prima cerere.

```bash
figala domains add www.example.com --migration
```

## Pentru fiecare furnizor DNS

### Cloudflare

- Înregistrarea `CNAME` poate trece prin proxy (norul portocaliu). În acest caz, propria dumneavoastră zonă Cloudflare se află
  în fața edge-ului Figala, iar unele setări ale zonei (cache, reguli) se aplică înaintea celor ale noastre.
- Domeniul rădăcină funcționează cu aplatizarea CNAME: adăugați `example.com` ca `CNAME`.
- Măsurat pe 2026-11-06 (un singur cont): online cu HTTPS în 150 de secunde.

### INWX

- Domeniul rădăcină folosește o înregistrare `ALIAS`, împreună cu înregistrarea TXT suplimentară indicată în rezultat; fără acel TXT
  domeniul nu a devenit online, cu el a devenit online în mai puțin de 2 minute (2026-11-06).
- Înregistrările MX și SPF de pe rădăcină rămân alături de ALIAS.
- Funcția „URL redirect” de la INWX răspunde doar pe `http`: `https://example.com` nu s-ar deschide, așa că Figala nu o folosește.

### Rackhost

- Servere de nume `ns1-4.dns24.hu`. Adăugați înregistrările `CNAME` și `TXT` pentru un subdomeniu în editorul DNS; măsurat pe
  2026-11-06: online cu HTTPS în 373 de secunde.
- Domeniul rădăcină: Rackhost nu are ALIAS, așa că folosiți `www` sau mutați DNS-ul (vedeți nota de mai sus).

### Alți furnizori

Înregistrările `CNAME` și `TXT` funcționează la orice furnizor. Unele editoare cer numele fără domeniu (`www` și
`_figala.www`); `figala domains status` arată ce răspunde DNS, astfel încât puteți vedea dacă înregistrarea a ajuns pe
numele corect.

## Limite

- Domeniile proprii sunt incluse într-un plan plătit: Pro 1 (mai multe cu suplimentul +1 domeniu), Business 5; planul gratuit nu are niciunul,
  aplicația sa este disponibilă la `<name>.figala.app`. Un domeniu, împreună cu `www` și celelalte subdomenii ale sale, se numără ca unul singur.
- Un domeniu aparține unui singur proiect. După eliminare, este rezervat timp de 30 de zile pentru organizația dumneavoastră, astfel încât
  nimeni altcineva să nu îl poată revendica între timp.
- Nu se poate adăuga un domeniu în timpul unei implementări înainte de autentificare: revendicați mai întâi aplicația ([Implementare înainte de autentificare](claim.md)).
