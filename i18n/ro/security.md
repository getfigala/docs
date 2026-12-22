---
description: Cum raportați o vulnerabilitate de securitate în Figala, în CLI sau în serverul MCP, ce facem cu raportul, care versiuni ale CLI primesc remedieri și unde găsiți SBOM-ul.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Securitate

Dacă ați găsit o vulnerabilitate în Figala, spuneți-ne mai întâi nouă și acordați-ne timp să o remediem. Această pagină explică
cum să procedați și ce puteți aștepta de la noi.

## Raportați o vulnerabilitate

Scrieți la **support@figala.dev** cu „Security” în subiect. Includeți:

- ce este afectat (figala.dev, panoul de control, API-ul, o adresă sub `figala.app`, CLI-ul, serverul MCP, plugin-ul pentru
  agent) și versiunea, dacă este vorba de CLI;
- pașii pentru reproducere și ce câștigă un atacator;
- dacă ați mai informat pe altcineva și când intenționați să publicați.

Vă rugăm să nu includeți detaliile într-un issue public pe GitHub.

| Noi | În termen de |
|---|---|
| confirmăm că raportul a sosit | 2 zile lucrătoare |
| vă comunicăm dacă îl putem reproduce și cât de grav considerăm că este | 10 zile lucrătoare |
| remediem o problemă de severitate critică sau ridicată | cât de repede putem, și vă comunicăm data |
| publicăm un aviz de securitate și vă menționăm numele, dacă doriți | când remedierea este disponibilă; implicit cel târziu la 90 de zile după raportul dumneavoastră, mai devreme dacă vulnerabilitatea este exploatată |

Aceeași adresă este indicată în [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Ce intră în domeniul de aplicare

- figala.dev, panoul de control, API-ul (`/v1`), serverul MCP la distanță (`/mcp`), autentificarea;
- izolarea dintre clienți: accesarea aplicației, bazei de date, fișierelor, jurnalelor sau cache-ului de build al altui client din
  propriul proiect este, pentru noi, cea mai importantă categorie de erori;
- CLI-ul `figala` și serverul său MCP, plugin-ul pentru agent și skill-urile;
- componentele de platformă ale unei aplicații sub `figala.app`: rutarea, TLS, proxy-ul de trezire, paginile de eroare.

**Nu intră în domeniul de aplicare:** codul aplicațiilor pe care clienții noștri le rulează pe Figala. Dacă o aplicație sub `figala.app` sau pe un domeniu propriu
este vulnerabilă, anunțați-i proprietarul; dacă este folosită pentru phishing sau malware, folosiți [formularul de raportare](https://figala.dev/report).

## Reguli pentru testare

Nu vom întreprinde acțiuni în justiție împotriva cercetărilor efectuate cu bună-credință care respectă aceste reguli:

- folosiți doar propriul Cont și propriile proiecte; planul gratuit este suficient pentru aproape orice;
- opriți-vă imediat ce vedeți date care nu vă aparțin, nu le păstrați și spuneți-ne ce ați văzut;
- fără atacuri de tip denial of service, teste de încărcare, spam, inginerie socială sau atacuri fizice;
- fără scanare automată a adreselor sub `figala.app` sau a domeniilor proprii: acestea aparțin clienților noștri.

## CLI-ul: versiuni acceptate și actualizări

- Remedierile de securitate sunt livrate într-o nouă versiune a CLI. Cea mai recentă versiune este gratuită pentru toată lumea și rulează pe aceleași sisteme ca
  versiunile anterioare, așa că remediem cea mai recentă versiune și nu portăm remedierile în versiunile mai vechi.
- Oferim actualizări de securitate pentru CLI timp de cel puțin cinci ani: cel puțin până în decembrie 2031.
- Opțiunea `--version` afișează versiunea dumneavoastră. Actualizați cu `npm install -g figala@latest`, `brew upgrade figala` sau
  [scriptul de instalare](https://figala.dev/install.sh).
- Avizele de securitate sunt publicate pe GitHub, în [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista de materiale software (SBOM)

Fiecare versiune a CLI are un SBOM în format CycloneDX: `dist/figala.cdx.json` în pachetul npm, iar
`figala.cdx.json` și `figala-binaries.cdx.json` alături de versiunea publicată pe GitHub. Sumele lor de control se află în `SHA256SUMS`, care
are o atestare a provenienței build-ului.

## Cum vă protejăm datele

Măsurile tehnice și organizatorice sunt enumerate în Anexa 1 a
[Acordului de prelucrare a datelor](https://figala.dev/legal/dpa). Izolarea de tip sandbox și limitele de rețea ale aplicațiilor dumneavoastră sunt descrise pe
[pagina despre limite](limits.md).
