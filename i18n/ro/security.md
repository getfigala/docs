---
description: Cum raportați o vulnerabilitate de securitate în Figala, în CLI sau în serverul MCP, ce facem cu raportul, ce versiuni ale CLI primesc remedieri și unde se află SBOM-ul.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Securitate

Dacă ați găsit o vulnerabilitate în Figala, anunțați-ne mai întâi pe noi și acordați-ne timp să o remediem. Această pagină explică cum
procedați și la ce vă puteți aștepta din partea noastră.

## Raportarea unei vulnerabilități

Scrieți la **support@figala.dev** cu „Security” în subiect. Includeți:

- ce este afectat (figala.dev, panoul de control, API-ul, o adresă de sub `figala.app`, CLI-ul, serverul MCP, pluginul
  pentru agenți) și versiunea, dacă este vorba despre CLI;
- pașii pentru reproducere și ce obține un atacator;
- dacă ați mai anunțat pe altcineva și când intenționați să publicați.

Vă rugăm să nu puneți detaliile într-un issue public pe GitHub.

| Noi | În termen de |
|---|---|
| confirmăm că raportul a ajuns | 2 zile lucrătoare |
| vă spunem dacă putem reproduce problema și cât de gravă considerăm că este | 10 zile lucrătoare |
| remediem o problemă de gravitate critică sau ridicată | cât de repede putem și vă comunicăm data |
| publicăm un aviz de securitate și vă menționăm ca autor al raportului, dacă doriți | când remedierea este disponibilă; în mod implicit, cel târziu la 90 de zile după raportul dumneavoastră, mai devreme dacă vulnerabilitatea este exploatată |

Aceeași adresă este indicată în [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Ce este inclus

- figala.dev, panoul de control, API-ul (`/v1`), serverul MCP la distanță (`/mcp`), autentificarea;
- izolarea dintre clienți: accesul din propriul proiect la aplicația, baza de date, fișierele, jurnalele sau cache-ul de build
  ale altui client este cea mai importantă clasă de erori pentru noi;
- CLI-ul `figala` și serverul său MCP, pluginul pentru agenți și skill-urile;
- componentele platformei dintr-o aplicație de sub `figala.app`: rutarea, TLS, proxy-ul de trezire, paginile de eroare.

**Ce nu este inclus:** codul aplicațiilor pe care clienții noștri le rulează pe Figala. Dacă o aplicație de sub `figala.app` sau de pe un domeniu propriu este
vulnerabilă, anunțați proprietarul acesteia; dacă este folosită pentru phishing sau malware, folosiți [formularul de raportare](https://figala.dev/report).

## Reguli de testare

Nu vom întreprinde acțiuni în justiție împotriva cercetărilor efectuate cu bună-credință care respectă aceste reguli:

- folosiți numai contul și proiectele dumneavoastră; planul gratuit este suficient pentru aproape orice;
- opriți-vă imediat ce vedeți date care nu vă aparțin, nu le păstrați și spuneți-ne ce ați văzut;
- fără atacuri de tip denial of service, teste de încărcare, spam, inginerie socială sau atacuri fizice;
- fără scanarea automată a adreselor de sub `figala.app` sau a domeniilor proprii: acestea aparțin clienților noștri.

## CLI-ul: versiuni acceptate și actualizări

- Remedierile de securitate sunt livrate într-o versiune nouă a CLI-ului. Cea mai recentă versiune este gratuită pentru toată lumea și rulează pe aceleași sisteme ca
  cele anterioare, așa că remediem cea mai recentă versiune și nu portăm remedierile în versiunile mai vechi.
- Oferim actualizări de securitate pentru CLI timp de cel puțin cinci ani: cel puțin până în decembrie 2031.
- Opțiunea `--version` afișează versiunea dumneavoastră. Actualizați cu `npm install -g figala@latest`, `brew upgrade figala` sau cu
  [scriptul de instalare](https://figala.dev/install.sh).
- Avizele de securitate sunt publicate pe GitHub, la [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista componentelor software (SBOM)

Fiecare versiune a CLI-ului are un SBOM în format CycloneDX: `dist/figala.cdx.json` în pachetul npm, precum și
`figala.cdx.json` și `figala-binaries.cdx.json` alături de versiunea publicată pe GitHub. Sumele lor de control se află în `SHA256SUMS`, care
conține o atestare a provenienței build-ului.

## Cum vă protejăm datele

Măsurile tehnice și organizatorice sunt enumerate în Anexa 1 la
[Acordul de prelucrare a datelor](https://figala.dev/legal/dpa). Ce îi separă pe clienți unii de alții și ce testăm, cu
data ultimei rulări, se află pe [figala.dev/security](https://figala.dev/security). Compania, fiecare furnizor care intră în contact cu
datele dumneavoastră și ce lipsește încă se află pe [figala.dev/trust](https://figala.dev/trust). Secretele au o pagină separată:
[Cum sunt gestionate secretele](secrets.md). Sandboxul și limitele de rețea ale aplicațiilor dumneavoastră se află pe [pagina despre limite](limits.md).
