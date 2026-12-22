---
description: Figala Sites este WordPress pe care agentul dumneavoastră AI îl construiește și îl administrează: pornirea unui site, instrumentul WordPress, pluginurile, cache-ul edge, e-mailul, backupurile și anularea, precum și limitele.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites este WordPress pe care agentul dumneavoastră AI îl construiește și îl administrează pentru dumneavoastră. Descrieți site-ul pe care îl doriți; agentul instalează
WordPress, alege o temă, creează paginile și meniul, adaugă pluginurile și menține site-ul în funcțiune, prin serverul MCP
Figala. Înainte de fiecare modificare face un backup, iar o singură cerere anulează modificarea.

Este propria dumneavoastră instalare WordPress, pe planul Pro sau într-un pool Studio sau Agency. Actualizarea WordPress, a temelor și a
pluginurilor vă revine dumneavoastră; versiunile minore WordPress și actualizările de pluginuri și teme se instalează automat.

## Porniți un site

Cereți agentului dumneavoastră:

<!-- prompt -->

> Creează un site WordPress pe Figala pentru o mică brutărie din Viena: o pagină principală, o pagină de meniu cu prețuri, programul de funcționare și
> un formular de contact.

<!-- /prompt -->

Sau porniți-l chiar dumneavoastră:

```bash
figala templates deploy wordpress
```

Ce obțineți, în aproximativ 85 de secunde:

- **WordPress** din imaginea oficială, cu fișierele încărcate, temele și pluginurile pe un volum;
- **MariaDB**, cu un backup zilnic;
- **un cron real**: sarcinile programate ale WordPress rulează la fiecare 5 minute, chiar și fără vizitatori;
- **e-mail** prin [e-mailul aplicației](email.md): resetările de parolă și mesajele din formulare pleacă de pe domeniul dumneavoastră;
- **cache-ul edge** pentru vizitatorii care nu sunt autentificați (vedeți mai jos);
- **privat până la configurare**: până când rulează programul de instalare, doar membrii organizației dumneavoastră pot deschide adresa.
  Apoi faceți-l public cu `figala protection off` (sau cereți acest lucru agentului).

## Instrumentul WordPress

Agentul lucrează cu WP-CLI, linia de comandă oficială a WordPress, printr-un singur instrument MCP, `wordpress`, sau prin CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Fiecare apel rulează într-un job unic, cu fișierele și baza de date proprii ale site-ului, ca utilizator al serverului web. Orice comandă WP-CLI
funcționează, inclusiv comenzile proprii ale pluginurilor, cu excepția celor care ar putea rula cod arbitrar sau citi secrete: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, precum și `--exec`, `--require`. Hash-urile parolelor și tokenurile de sesiune
nu sunt afișate.

**Pluginurile** de pe wordpress.org sunt verificate mai întâi în directorul de pluginuri: un plugin închis sau necunoscut nu este
instalat, iar unul fără nicio actualizare de doi ani primește un avertisment. Un plugin dintr-un URL sau dintr-un fișier ZIP necesită
confirmarea dumneavoastră (`--yes` în CLI).

## Backupuri și anulare

Înainte de fiecare comandă care modifică site-ul, instrumentul face un backup al acestuia (tabelele bazei de date, pluginurile și temele; se
păstrează ultimele zece). Dacă ceva nu a mers bine:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

O restaurare face mai întâi un backup al stării curente, astfel încât poate fi și ea anulată. Agentul vă întreabă înainte de a restaura. Fișierele încărcate
se află pe volum și nu fac parte din aceste backupuri; volumul are propriul backup orar.

## Cache-ul edge

Paginile pentru vizitatorii care nu sunt autentificați sunt stocate în cache la edge-ul Cloudflare, aproape de vizitator:

| Măsurat la 2026-11-19 | De la edge | De la server |
|---|---|---|
| Pagina principală | 72-112 ms | 252 ms |
| O postare | 23-25 ms | 126-135 ms |

Pentru utilizatorii autentificați, panoul de administrare, coș și finalizarea comenzii, răspunsul vine întotdeauna de la server. Când se
salvează o postare, o pagină sau un meniu, paginile site-ului sunt eliminate din edge; noua versiune a apărut în cel mult 4 secunde. Pe domeniul dumneavoastră propriu,
cache-ul funcționează la fel. Încercările repetate pe `wp-login.php` și `xmlrpc.php` sunt încetinite la edge.

## Setări de securitate implicite

- XML-RPC este oprit, iar editorul de fișiere din panoul de administrare este dezactivat.
- WP-CLI, backupurile și pluginul Figala se află în `wp-content/figala`, pe care serverul web nu îl servește.
- Actualizările de pluginuri și teme se instalează automat.

## Limite

- O pagină care nu este în cache (utilizatori autentificați, coșul unui magazin) vine direct de la WordPress, cu 512 MB de memorie și 10
  workeri ai serverului web: 126-257 ms pentru un site mic, mai mult cu pluginuri grele. Un cache de obiecte a făcut un site mic mai lent în măsurătoarea noastră (147 → 194 ms), așa că
  nu este configurat.
- O cerere poate dura cel mult 125 de secunde, iar o încărcare poate avea cel mult 100 MB.
- Încercarea unei modificări mari mai întâi pe o copie a site-ului nu este încă disponibilă; backupul făcut înainte de fiecare modificare este plasa
  de siguranță.
