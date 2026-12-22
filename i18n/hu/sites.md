---
description: A Figala Sites olyan WordPress, amelyet az AI-ügynököd épít fel és üzemeltet: webhely indítása, a WordPress-eszköz, bővítmények, a peremgyorsítótár, e-mail, mentések és visszavonás, valamint a korlátok.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

A Figala Sites olyan WordPress, amelyet az AI-ügynököd épít fel és üzemeltet helyetted. Leírod, milyen webhelyet szeretnél; az
ügynök a Figala MCP-szerveren keresztül feltelepíti a WordPresst, kiválaszt egy témát, létrehozza az oldalakat és a menüt,
hozzáadja a bővítményeket, és működésben tartja a webhelyet. Minden változtatás előtt mentést készít, és egyetlen kérés
visszavonja a változtatást.

Ez a saját WordPress-telepítésed, a Pro csomagban vagy egy Studio- vagy Agency-keretben. A WordPress, a témák és a
bővítmények frissítése a te feladatod; a WordPress kisebb kiadásai, valamint a bővítmény- és témafrissítések automatikusan települnek.

## Webhely indítása

Kérd meg az ügynöködet:

<!-- prompt -->

> Készíts egy WordPress-webhelyet a Figalán egy kis bécsi pékségnek: kezdőlap, egy kínálati oldal árakkal, nyitvatartás és
> egy kapcsolatfelvételi űrlap.

<!-- /prompt -->

Vagy indítsd el magad:

```bash
figala templates deploy wordpress
```

Amit nagyjából 85 másodperc alatt kapsz:

- **WordPress** a hivatalos image-ből, a feltöltésekkel, témákkal és bővítményekkel egy köteten;
- **MariaDB**, napi mentéssel;
- **valódi cron**: a WordPress ütemezett feladatai 5 percenként lefutnak, látogatók nélkül is;
- **e-mail** az [app-levél](email.md) révén: a jelszó-visszaállítások és az űrlapüzenetek a te domainedről mennek ki;
- **a peremgyorsítótár** a be nem lépett látogatóknak (lent);
- **privát a beállításig**: amíg a telepítő le nem futott, csak a szervezeted tagjai nyithatják meg a címet.
  Utána tedd nyilvánossá a `figala protection off` paranccsal (vagy kérd meg az ügynököt).

## A WordPress-eszköz

Az ügynök a WP-CLI-t, a WordPress hivatalos parancssorát használja, egyetlen MCP-eszközön (`wordpress`) vagy a CLI-n keresztül:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Minden hívás egy egyszeri feladatban fut, a webhely saját fájljaival és adatbázisával, a webszerver felhasználójaként. Minden
WP-CLI-parancs működik, a bővítmények saját parancsai is, kivéve azokat, amelyek tetszőleges kódot futtathatnának vagy titkokat
olvashatnának ki: `eval`, `eval-file`, `shell`, `db`, `config`, `cli`, `package`, `server`, valamint `--exec`, `--require`.
A jelszó-hashek és a munkamenet-tokenek nem jelennek meg.

A wordpress.org **bővítményei** először ellenőrzésen mennek át a bővítménykönyvtárban: lezárt vagy ismeretlen bővítmény nem
települ, a két éve nem frissített bővítménynél pedig figyelmeztetés jelenik meg. Egy URL-ről vagy ZIP-ből telepített
bővítményhez a megerősítésed kell (a CLI-ben `--yes`).

## Mentések és visszavonás

Minden olyan parancs előtt, amely módosítja a webhelyet, az eszköz mentést készít (az adatbázistáblákról, a bővítményekről és
a témákról; az utolsó tízet megtartja). Ha valami elromlott:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

A visszaállítás előbb elmenti a jelenlegi állapotot, így az is visszavonható. Az ügynök visszaállítás előtt megkérdez. A feltöltések
a köteten vannak, és nem részei ezeknek a mentéseknek; a kötetnek saját, óránkénti mentése van.

## A peremgyorsítótár

A be nem lépett látogatóknak szóló oldalak a Cloudflare peremén, a látogató közelében kerülnek gyorsítótárba:

| Mérés: 2026-11-19 | A peremről | A szerverről |
|---|---|---|
| Kezdőlap | 72-112 ms | 252 ms |
| Egy bejegyzés | 23-25 ms | 126-135 ms |

Belépett felhasználóknak, az adminban, a kosárban és a pénztárban az oldalak mindig a szerverről jönnek. Egy bejegyzés, oldal
vagy menü mentésekor a webhely oldalai törlődnek a peremről; az új változat 4 másodpercen belül megjelent. Saját domainen
a gyorsítótár ugyanígy működik. A `wp-login.php` és az `xmlrpc.php` címre érkező ismételt próbálkozásokat a perem lelassítja.

## Biztonsági alapbeállítások

- Az XML-RPC ki van kapcsolva, és az admin fájlszerkesztője le van tiltva.
- A WP-CLI, a mentések és a Figala bővítménye a `wp-content/figala` mappában találhatók, amelyet a webszerver nem szolgál ki.
- A bővítmény- és témafrissítések automatikusan települnek.

## Korlátok

- A gyorsítótárba nem kerülő oldalt (belépett felhasználók, egy webshop kosara) maga a WordPress szolgálja ki, 512 MB memóriával és 10
  webszerver-folyamattal: kis webhelynél 126-257 ms, nehéz bővítményekkel több. Egy objektum-gyorsítótár a mérésünkben lelassított egy kis webhelyet (147 → 194 ms), ezért
  nincs beállítva.
- Egy kérés legfeljebb 125 másodpercig tarthat, egy feltöltés legfeljebb 100 MB lehet.
- Egy nagyobb változtatást még nem tudsz előbb a webhely egy másolatán kipróbálni; a biztonsági hálót az egyes változtatások
  előtti mentés adja.
