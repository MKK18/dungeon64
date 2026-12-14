# dungeon64.dk

Hjemmeside for **Dungeon 64**, folkeoplysende forening på Amagerbro for figur-, kort- og rollespil.

Statiske filer. Ingen build, ingen dependencies, ingen database. Ret HTML, push, så er siden opdateret.

| | |
|---|---|
| Produktion | https://www.dungeon64.dk |
| Hosting | Railway (Caddy i Docker) |
| Repo | https://github.com/MKK18/dungeon64 |
| Sprog | Dansk (`lang="da"`) |

---

## Sider

| Rute | Fil | Indhold |
|---|---|---|
| `/` | `public/index.html` | Bekendtgørelsen, ugens opslag, sådan er her, kontingent |
| `/om/` | `public/om/index.html` | Hvem står bag, lokalet, vores kodeks, sådan finder du os |
| `/indmeldelse/` | `public/indmeldelse/index.html` | De tre medlemskaber, betaling og tilmelding |
| `/kalender/` | `public/kalender/index.html` | Ugens opslag, levende Google-kalender, bookingregler |
| `/regler/` | `public/regler/index.html` | De syv ordensregler, tryghed, vedtægter og referater |
| `404` | `public/404.html` | Fejlside |

```
.
├── public/
│   ├── index.html · om/ · indmeldelse/ · kalender/ · regler/ · 404.html
│   ├── favicon.svg · robots.txt · sitemap.xml
│   └── assets/
│       ├── css/tavle.css           hele stylesheetet
│       ├── js/tavle.js             ugens program, foldemenu
│       ├── fonts/                  Cinzel og Vollkorn (woff2, OFL)
│       └── img/                    logo, ordbillede, to malerier
├── Dockerfile                      Caddy, cache-stempling
├── Caddyfile
└── railway.json
```

Der er ingen templating. Topbar og footer står i hver fil, så en ændring i menuen skal laves seks steder. Det er bevidst: seks filer uden værktøjskæde er lettere at overtage for en frivillig end en site-generator der skal holdes ved lige. Bliver det til flere end otte-ti sider, er afvejningen en anden.

---

## Ret indhold

De ting der oftest skal opdateres.

| Hvad | Hvor |
|---|---|
| Ugens program | Se afsnittet nedenfor. Står to steder, hold dem ens. |
| Priser og medlemskaber | `.fees` i `indmeldelse/index.html`, plus prisspændet i `.act-sub` på forsiden |
| Ordensregler | `.rows` i `regler/index.html` |
| Bestyrelsen | `.roster` i `om/index.html` |
| Links til vedtægter og referater | Footeren i alle seks filer, plus `regler/index.html` |
| Adresse og mail | Footeren i alle seks filer |

Google-kalenderen på `/kalender/` skal ikke opdateres. Den henter direkte fra foreningens kalender (`dungeond64@gmail.com`), så det bestyrelsen skriver ind, står på siden med det samme.

**Ugens program er derimod håndskrevet.** Det er den eneste del af siden der kan blive forkert uden at nogen opdager det.

---

## Ugens program

Opslagstavlen viser syv sedler, en for hver ugedag, med kun de hold der rent faktisk kører i den uge man kigger i. Det regner `tavle.js` ud i browseren.

Hver dag er en seddel:

```html
<li class="note dag tear-2 tilt-c" data-weekday="4">
```

`data-weekday` er 1 for mandag til 7 for søndag. `tear-` og `tilt-` er kun udseende, revnet kant og hældning.

Hvert hold er et opslag på sedlen:

```html
<li class="post" data-anker="2026-01-22" data-interval="2">
  <span class="post-navn">D&amp;D hold 4</span>
  <span class="post-om">Fast hold med frivillig dungeon master.</span>
  <span class="post-linje"><b>17.30 til 21</b><span>11 til 17 år</span></span>
</li>
```

| Attribut | Betyder |
|---|---|
| `data-anker` | En dato hvor holdet faktisk kørte. Alle andre spilgange regnes ud derfra. |
| `data-interval="1"` | Hver uge |
| `data-interval="2"` | Hver anden uge |
| `data-anker="last-fr"` med `data-interval="0"` | Sidste fredag i måneden, brugt til Fredagsbaren |
| `data-slut="2027-02-25"` | Sidste gang. Opslaget forsvinder af sig selv dagen efter. |

Kører der ingen hold på en dag, skriver `tavle.js` selv "Ingen faste hold denne dag" på sedlen.

Har et forløb et fast antal gange, skal `data-slut` sættes til den sidste dato. Står der ikke noget, bliver opslaget på tavlen for evigt. Et introscenarie over fire torsdage ser sådan ud:

```html
<li class="post" data-anker="2027-01-14" data-interval="2" data-slut="2027-02-25">
```

I kalenderen svarer det til `COUNT=4` i en `RRULE`. Tæl frem fra `DTSTART` med intervallet. Den sidste dato er den der skal stå.

### Hvor tallene kommer fra

Foreningens Google-kalender er facit. Anker og interval skal tages derfra, ikke gættes:

```bash
curl -s "https://calendar.google.com/calendar/ical/dungeond64%40gmail.com/public/basic.ics"
```

For hvert hold står der et `DTSTART` og en `RRULE`. `DTSTART` er ankeret, og `INTERVAL=2` i `RRULE` betyder hver anden uge. Står der `UNTIL=` med en dato der er passeret, er holdet stoppet og skal væk fra siden. Alle klokkeslæt er `TZID=Europe/Copenhagen`, altså dansk tid uden omregning.

### To ting der er lette at overse

**Programmet står to steder**, i `index.html` og i `kalender/index.html`, med præcis samme indhold. Retter man kun det ene sted, lyver det andet.

**Et hold der er stoppet skal fjernes aktivt.** Siden lover det ellers videre. I oktober 2026 stod MtG-draften på siden tre uger efter sidste spilgang, fordi kalenderen havde fået et `UNTIL` som ingen opdagede.

---

## Lokal kørsel

```bash
cd public && python3 -m http.server 8058
```

Eller præcis som i produktion:

```bash
docker build -t dungeon64 . && docker run --rm -p 8080:8080 -e PORT=8080 dungeon64
```

Docker-versionen er den der gælder, hvis noget opfører sig forskelligt. Den tester også pæne URL'er (`/kalender` uden skråstreg), cache-stemplingen og at 404-siden svarer med en rigtig 404-status.

---

## Deploy

Railway bygger `Dockerfile` og deployer automatisk ved hvert push til `main`. Caddy lytter på `$PORT`, som Railway sætter. Der er ingen CI og ingen test, så et push går direkte i luften.

Rollback: **Deployments** → vælg et tidligere deploy → **Redeploy**.

### Cache-stempling

`tavle.css` og `tavle.js` serveres som `immutable` i et år. Det holder kun fordi byggetrinnet i `Dockerfile` giver dem en ny URL hver gang indholdet ændrer sig:

```
/assets/css/tavle.css?v=<hash af filens indhold>
```

Trinnet finder selv filerne og fejler hvis der ikke blev stemplet noget. Den tidligere udgave havde filnavnene skrevet ind. Da de blev døbt om, stemplede den i stilhed ingenting. Resultatet var at alle der havde været forbi, beholdt en gammel udgave i et år. Derfor: byg aldrig uden at trinnet kører.

### Omdirigeringer fra den gamle side

Den tidligere WordPress-side brugte to andre stier. `Caddyfile` sender dem videre med 301, så gamle bogmærker ikke ender i en 404:

| Gammel | Ny |
|---|---|
| `/kalender-og-booking/` | `/kalender/` |
| `/ordenregler-vedtaegter-og-moder/` | `/regler/` |

---

## Identitet

Siden er en opslagstavle i et mørkt rum. Alt permanent ligger på brættet. Alt der skiftes ud, står på papir der er naglet op. Den regel afgør hvor en ny ting hører hjemme.

**Overfladen ejer farven.** `--text` og `--text-dim` skifter værdi inde i `.note`, så en komponent arver den rigtige blækfarve uden at vide hvor den ligger. Skriver man en farve direkte i en komponent, går den i stykker så snart komponenten genbruges på den anden flade.

| Token | Værdi | Bruges til |
|---|---|---|
| `--dark` | `#16120E` | rummet bagved |
| `--wood` | `#241C15` | bjælken og foden |
| `--paper` | `#DED3B8` | papir, plus tekst på brættet |
| `--ink` | `#1B1610` | skrift på papir |
| `--seal` | `#7C1D13` | dyb rød: blæk og voks, på papir |
| `--ember` | `#E2685C` | glødrød: accent på brættet |

Der er to dybder af rød med vilje. Den dybe er flot på papir men forsvinder på det mørke bræt. Den lyse er omvendt. Én rød kan ikke bære begge flader.

Skrifterne er **Cinzel** til det indbrændte (overskrifter, etiketter, menu) og **Vollkorn** til læsning. Begge er selvhostede.

---

## Teknisk

**Tilgængelighed.** Springlink til indhold, synlige fokusmarkeringer, brødkrummer som rigtige `<nav>`-landmærker, foldemenu med `aria-expanded`, plus skjult `(i dag)` til skærmlæsere på dagens seddel.

Foldemenuen på telefon er progressiv: knappen ligger skjult i HTML og bliver først slået til af scriptet. Uden JavaScript står menuen udfoldet som før, med alle fem links synlige. Der er aldrig en død knap.

**Kontrast.** Målt på alle seks sider ved 390, 768 og 1280 pixels: ingen fejl. Teksten på malerierne er målt mod selve billedet, ikke mod en antaget baggrund.

| Sted | Kontrast |
|---|---|
| Papir på bræt | 11,3:1 |
| Blæk på papir | over 10:1 |
| Seglrød på papir | 6,9:1 |
| Lys tekst på maleri, værste punkt | 5,5:1 |

Sløret over malerierne er vandret, ikke ensartet. Teksten står i venstre side, så sløret er mørkt der og næsten væk i højre, hvor maleriet får lov at være lyst. Under 820 pixels flader det ud, fordi teksten dér fylder hele bredden. Under `.44` falder brødteksten under 4,5:1.

**Ydelse.** Ingen eksterne kald bortset fra Google-kalenderens iframe på `/kalender/`, som er `loading="lazy"`. Siderne vejer 140 til 216 KB i alt, 8 til 10 forespørgsler. `/kalender/` vejer mere, fordi Googles iframe selv henter omkring 500 KB.

**Ingen animationer.** Der er hverken `transition` eller `@keyframes` i arket, så `prefers-reduced-motion` har kun blød scroll og de statiske hældninger at slå fra.

**SEO.** Hver side har `<title>`, `meta description`, canonical og Open Graph med absolutte URL'er. Ændres domænet, skal det rettes i `sitemap.xml`, `robots.txt` og i alle seks `<head>`-blokke.

---

## Kunst og skrifttyper

Baggrundsmalerierne er public domain, hentet fra Wikimedia Commons. De krediteres i footeren.

| Placering | Værk | Kunstner | År |
|---|---|---|---|
| `.room` (toppen af hver side) | *Pandemonium* | John Martin (d. 1854) | 1841 |
| `.room-2` (kontingent, sådan finder du os) | *Vandreren over tågehavet* | Caspar David Friedrich (d. 1840) | 1818 |

Begge serveres som WebP med JPEG som reserve, i to størrelser.

Cinzel og Vollkorn er under SIL Open Font License, som tillader indlejring og selvhosting.

---

## Kendte mangler

**Bestyrelsen på `/om/` er ikke bekræftet.** De fem navne stammer fra mødereferaterne fra 2025 og er aldrig bekræftet som aktuelle. Det er rigtige mennesker på en offentlig side, så det bør tjekkes.

**Programmet synkroniserer ikke selv.** Ændrer kalenderen sig, skal nogen rette HTML. Det er den fejl der er sket flest gange.

**Der er ingen billeder af klubben.** Malerierne er pladsholdere. Foreningens egne fotos af lokalet eller malede figurer vil være et markant løft. Billeder af medlemmer under 18 kræver forældresamtykke før de må lægges op.

**To indgange til onsdagens voksenhold.** Kalenderen har både "DND voksen" og "DnD - Voksenhold (Nicholas)" i samme tidsrum. Siden viser ét hold. Hvad de to dækker over, er et spørgsmål til bestyrelsen.
