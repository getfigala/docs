---
description: Exportați un proiect Figala și treceți la alt furnizor, la propria infrastructură sau plecați cu ștergerea datelor (Regulamentul UE privind datele): conținutul și formatele exportului, comenzile de restaurare, pașii schimbării, restricțiile cunoscute și interfețele deschise.
nav: Export și schimbarea furnizorului
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Export și schimbarea furnizorului

Tot ce rulați pe Figala poate fi preluat, gratuit, oricând și fără preaviz. Această pagină este planul de ieșire
conform Regulamentului UE privind datele (Regulamentul (UE) 2023/2854, articolele 25 și 26): procedura, instrumentele, formatele,
restricțiile cunoscute și modul de estimare a duratei. Partea contractuală se află în [Condițiile privind schimbarea furnizorului și exportul](/legal/switching).

## Porniți un export

Un export conține întregul proiect: fiecare bază de date, volum, variabilă, setările și ultima sursă încărcată.

| Unde | Cum |
|---|---|
| Dashboard | Setările proiectului, Export |
| CLI | `figala export --download ./export` (așteaptă, apoi salvează fiecare parte în dosar) |
| API | `POST /v1/projects/{id}/export`, apoi `GET /v1/exports/{id}` până când `status` este `ready` |
| MCP | `export_project` |

Doar proprietarii și administratorii pot porni un export, deoarece acesta conține toate secretele. Părțile sunt asamblate din instantanee
recente și rămân disponibile pentru descărcare 7 zile. `GET /v1/exports/{id}` oferă un link semnat pentru fiecare parte finalizată, valabil o oră;
fiecare cerere oferă linkuri noi și este înregistrată în jurnalul de audit.

## Ce conține

| Calea în export | Conținut | Format și standard | Restaurare |
|---|---|---|---|
| `figala.toml` | serviciile, bazele de date, volumele, stocarea de fișiere, setările e-mailului aplicației | TOML 1.0; schema se află în [figala.toml](/docs/figala-toml) | citit de `figala deploy` sau traduceți-l în configurația noii platforme |
| `variables.json` | variabilele de la fiecare nivel, cu secretele | JSON (RFC 8259) | importați-le în depozitul de secrete al noii platforme |
| `env/<service>.env` | variabilele de runtime rezolvate ale fiecărui serviciu | dotenv (`KEY=value`, câte una pe linie) | `--env-file` în Docker sau încărcați-l în shell |
| `databases/<name>.dump` | bază de date Postgres | dump Postgres în format custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | bază de date MariaDB | dump SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | bază de date Valkey | fișier RDB (Valkey și Redis) | puneți-l în directorul de date ca `dump.rdb` înainte de pornire |
| `volumes/<name>.tar.gz` | un volum | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (ca root, proprietarii și permisiunile se păstrează) |
| `file-storage/<bucket>.json` | lista obiectelor din fiecare bucket | JSON | copiați obiectele cu cheia S3 a bucketului (mai jos) |
| `source/` | ultima sursă încărcată a fiecărui serviciu | fișierele așa cum au fost încărcate | faceți build-ul pe noua platformă; codul din GitHub rămâne în repository-ul dumneavoastră |
| `manifest.json`, `README.md` | părțile cu dimensiunile lor, pașii de mai sus | JSON, Markdown | |

Obiectele din stocarea de fișiere nu sunt copiate în export: ele rămân în bucket până la ștergerea contului, iar
dumneavoastră le copiați direct cu orice instrument S3. Obțineți cheia bucketului cu `GET /v1/buckets/{id}/credentials`, apoi, de exemplu:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Ce mai puteți prelua

| Date | Cum |
|---|---|
| Imaginea de container a versiunii care rulează | la cerere, gratuit: scrieți la support@figala.dev, indicând proiectul și serviciul. Primiți o arhivă de imagine OCI (OCI Image Format Specification), care poate fi încărcată cu `docker load`, `podman load` sau `skopeo copy oci-archive:...` |
| Jurnalele aplicației, de build și de implementare | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (în perioada de păstrare a planului) |
| Istoricul implementărilor, utilizarea, domeniile, membrii și rolurile, setările de notificare, jurnalul de audit | prin API, în format JSON ([API](/docs/api)) |
| Jurnalul de livrare al e-mailului aplicației și lista de suprimare | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Facturi | PDF, pe pagina Facturare |

Nu pot fi exportate, deoarece privesc doar funcționarea internă a platformei: jurnalele și metricile interne ale
componentelor proprii ale platformei, configurația infrastructurii noastre, regulile noastre de detectare a abuzurilor și software-ul nostru. Cheile
private care semnează e-mailul aplicației dumneavoastră rămân la noi; noul furnizor își creează propriile chei.

## Schimbarea furnizorului sau plecarea

Folosiți opțiunea de schimbare a furnizorului din formularul de reziliere (Facturare, Reziliați contractele aici) sau
`POST /v1/orgs/{org}/cancellations` cu `switching`, sau scrieți la legal@figala.dev. Funcționează pentru întregul abonament sau
pentru un singur proiect.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Ce se întâmplă |
|---|---|
| `provider` | trecerea la alt furnizor: perioada de preaviz (restul ciclului plătit, cel mult două luni, inclusiv la facturarea anuală), apoi perioada de tranziție aleasă (0-30 zile) la tariful obișnuit |
| `on_premises` | mutarea pe propria infrastructură: la fel ca `provider` |
| `erase` | plecarea fără schimbarea furnizorului: contractul încetează la sfârșitul perioadei de preaviz, iar datele sunt șterse imediat după aceea (pot fi restaurate la cerere timp de 7 zile); `keep_data: true` le păstrează în schimb disponibile pentru descărcare 76 de zile |

În timpul schimbării:

- **Schimbarea este finalizată:** `POST /v1/orgs/{org}/cancellations/{id}/completed` sau butonul de pe pagina Facturare. Contractul
  încetează apoi cât mai curând posibil: la sfârșitul perioadei de preaviz sau după aproximativ o oră, dacă aceasta a trecut deja.
- **Nefinalizată:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Contractul continuă la tariful obișnuit până când
  trimiteți o nouă notificare de schimbare; nimic nu se oprește și nimic nu se șterge. Scrieți la support@figala.dev despre ce s-a blocat.
- **Mai mult timp:** `POST /v1/orgs/{org}/cancellations/{id}/transition` cu `ends_at`. Tranziția poate fi prelungită o singură dată, cu până la 12
  luni, și scurtată până la sfârșitul perioadei de preaviz, până cu o oră înainte de încheierea ei.
- Fără niciun mesaj, schimbarea se consideră finalizată la sfârșitul tranziției; vă întrebăm prin e-mail cu șapte zile înainte.

După încetare, taxele deja plătite pentru perioada de după încetare sunt rambursate printr-o notă de credit. Un proiect mutat la alt furnizor nu
revine la planul gratuit decât dacă setați `stay_free: true`; acesta se oprește, iar datele sale pot fi exportate timp de 76 de zile. După aceea
datele sunt șterse; ele pot fi restaurate la cerere încă 7 zile, apoi sunt șterse definitiv, inclusiv copiile de rezervă, iar noi
confirmăm acest lucru prin e-mail. Facturile sunt păstrate conform cerințelor legale.

## Procedura

1. **Pregătiți destinația.** Creați serviciile, bazele de date și bucketurile pe noua platformă; `figala.toml` enumeră ce vă trebuie.
2. **Export de probă.** Rulați un export din timp: `manifest.json` arată dimensiunea fiecărei părți, iar exportul arată cât a durat.
   Aceasta este estimarea dumneavoastră de timp pentru rularea finală.
3. **Configurați mai întâi e-mailul.** E-mailul aplicației se oprește când înregistrările domeniului dumneavoastră nu mai indică spre noi: configurați noul expeditor
   înainte să mutați domeniul.
4. **Opriți scrierile, exportul final.** Un export este un instantaneu: ce scrie aplicația după el nu este inclus. Puneți aplicația
   în modul de mentenanță sau scalați-o la zero (`figala scale 0 --service <service>`), apoi exportați din nou.
5. **Restaurați** cu comenzile din tabelul de mai sus și copiați stocarea de fișiere.
6. **Mutați domeniile.** Reduceți TTL-ul înregistrării DNS cu o zi înainte; resolverele pot folosi adresa veche până la expirarea TTL-ului vechi.
7. **Anunțați-ne** că schimbarea este finalizată.

## Estimarea duratei

Durata este în principal dimensiunea datelor împărțită la viteza celei mai lente verigi: exportul nostru, descărcarea dumneavoastră și
restaurarea pe destinație. `manifest.json` din export indică dimensiunea fiecărei părți, iar un export de probă indică durata pe
partea noastră (`started_at` și `finished_at` din `GET /v1/exports/{id}`). Durata restaurării Postgres depinde de indexuri; `pg_restore --jobs=<n>` restaurează tabelele în paralel. Pentru o
stocare de fișiere mare, copierea obiectelor direct din bucket cu `rclone copy --transfers=<n>` este cea mai rapidă metodă.

## Ștergerea și restaurarea unui proiect

Ștergerea unui proiect (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) oprește imediat aplicațiile sale și elimină
adresele publice, domeniile proprii, domeniile de e-mail ale aplicației și datele de autentificare SMTP. Volumele, bazele de date, stocarea
de fișiere, variabilele, imaginile și copiile de rezervă sunt păstrate 7 zile, iar proiectul poate fi restaurat:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Proiectul restaurat are datele pe care le avea în momentul ștergerii, iar aplicațiile sale pornesc din nou. Adăugați din nou domeniile proprii
(`figala domains add <host>`; acestea rămân rezervate pentru organizația dumneavoastră timp de 30 de zile), precum și domeniile de e-mail ale aplicației și datele
de autentificare SMTP. Un proiect plătit rămâne plătit dacă perioada sa plătită nu s-a încheiat; altfel revine la planul gratuit dacă se
încadrează în acesta sau rămâne oprit până când comandați din nou un plan.

După 7 zile proiectul este șters definitiv, inclusiv copiile de rezervă. Pentru a-l șterge imediat, fără cele 7 zile:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`) sau, pentru un proiect deja
șters, `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Namespace-ul, volumele și
bazele de date dispar în câteva minute, stocarea de fișiere și copiile de rezervă în cel mult o oră, imaginile în cel mult o zi. Această acțiune este ireversibilă.

Și un serviciu șters poate fi restaurat timp de 7 zile, cu volumul și adresa sa: `figala services deleted`, apoi
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Interfețe și standarde deschise

| Interfață | Specificație |
|---|---|
| API REST | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | protocolul frontend/backend PostgreSQL, clienți standard și `pg_dump` |
| MariaDB | protocolul client/server MariaDB, clienți standard |
| Stocare de fișiere | API-ul Amazon S3 (subsetul suportat de Cloudflare R2) |
| E-mailul aplicației | SMTP (RFC 5321) cu TLS |
| Imagini de container | specificațiile OCI Image Format și Distribution |
| Fișiere de date | JSON (RFC 8259), TOML 1.0, tar și gzip (RFC 1952), dotenv |

Toate sunt deschise și gratuite, pentru dumneavoastră și pentru furnizorul la care treceți.
