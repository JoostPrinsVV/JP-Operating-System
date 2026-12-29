# My Intelligent Workspace

Persoonlijk werkbesturingssysteem voor de AI-rol binnen Audit & Assurance:
planning, urenregistratie, taken, overleggen, declaraties, doelen, KPI's,
kennis, AI-tips, ideeën, ontwikkeling en weekreview.

Eén HTML-bestand, geen build, geen server, geen afhankelijkheden. Alle
gegevens blijven in de browser van de gebruiker en gaan nergens heen.

---

## Wat hier staat

| Bestand | Waarvoor |
|---|---|
| `index.html` | De hele applicatie |
| `ONBOARDING.md` | Een nieuwe gebruiker van niets naar klaar: app, map, stromen, prompts |
| `manifest.webmanifest` | Maakt hem installeerbaar als bureaublad-app |
| `sw.js` | Service worker: offline openen en installeerbaarheid |
| `icon-192.png`, `icon-512.png` | App-icoon |
| `icon-maskable-512.png` | Icoon met marge, voor ronde/afgeronde maskers |
| `apple-touch-icon.png`, `favicon-32.png` | iOS-startscherm en browsertabblad |
| `fonts/` | IBM Plex Sans (tekst) en Blacker Pro Display (koppen), de letters van de huisstijl — uit deze map, niet van een CDN |
| `.nojekyll` | Zegt GitHub Pages de bestanden ongemoeid te laten |

---

## Publiceren met GitHub Pages

Je hebt geen git nodig; het kan volledig via de webinterface.

1. Maak een repository aan, bijvoorbeeld **`joost-os`**.
2. **Add file → Upload files**, sleep alle bestanden uit deze map erin, en commit.
3. **Settings → Pages**. Zet *Source* op **Deploy from a branch**, kies de
   branch (`main`) en map **`/ (root)`**. Opslaan.
4. Na een minuut of twee staat hij op
   `https://<organisatie>.github.io/joost-os/`.

> **Let op bij een privérepository.** GitHub Pages vanaf een privérepo werkt
> alleen met GitHub Team of Enterprise. Op een gratis account wordt de site
> openbaar, ook als de repo privé staat. De app bevat geen gegevens — die
> blijven in je browser — maar de pagina is dan wel door iedereen met de URL
> te openen. `index.html` stuurt zoekmachines weg met `noindex`, maar dat is
> een verzoek, geen slot.

---

## Installeren als bureaublad-app

Open de URL in **Edge** of **Chrome**. Rechts in de adresbalk verschijnt een
installatie-icoon (een scherm met een pijl), of via het menu
**… → Apps → Deze site als app installeren**.

Daarna staat My Intelligent Workspace als los venster in je startmenu en op je taakbalk, met
eigen icoon en zonder adresbalk. Hij opent ook zonder internetverbinding.

Op iOS: Safari → Deel → *Zet op beginscherm*.

---

## Je bestaande gegevens meenemen

**Lees dit voordat je overstapt.** De app bewaart alles in de opslag van
de browser, en die is gebonden aan het webadres. Een nieuwe URL betekent dus
een lege app — je oude gegevens zijn niet weg, maar staan op het oude adres.

1. Open de app op het **oude** adres.
2. **Instellingen → Je gegevens → Back-up downloaden**. Je krijgt een `.json`-bestand met
   alles erin: alle tabbladen, je instellingen, de indeling van je dashboard,
   je taal en je thema.
3. Open de **nieuwe** URL.
4. **Instellingen → Je gegevens → Back-up terugzetten**, kies dat bestand, bevestig.

Hetzelfde geldt andersom: de app op je telefoon en die op je laptop zijn twee
aparte werkruimtes. Er is geen synchronisatie; het back-upbestand is de manier
om iets over te zetten.

### Automatisch

**Instellingen → Je gegevens → Automatische back-up naar een map.** Wijs een map aan — in
OneDrive is het nuttigst — en de app houdt daar een actuele kopie bij
(`mijn-werkplek-actueel.json`, ongeveer een minuut na elke wijziging) en zet er
elke werkdag om 17:00 een dagkopie neer, met de laatste veertien bewaard. Was de
laptop op dat moment dicht, dan gebeurt het bij het eerstvolgende openen.

Dit is een andere map dan je agendamap en een ander recht: die wordt alleen
gelezen, hierin wordt alleen geschreven.

---

## Bijwerken

`index.html` is het hele programma — er is geen bronbestand en geen build.
Wijzigen doe je in dat bestand, en dat is meteen wat er live staat.

De service worker haalt de pagina netwerk-eerst op, dus bij de eerstvolgende
keer openen mét verbinding heb je de nieuwe versie, zonder cache te legen.
Verander je `sw.js` zelf, verhoog dan `VERSION` bovenin dat bestand, anders
blijft de oude cache staan.

### Werkwijze

1. Wijzigen in `index.html`
2. `powershell -ExecutionPolicy Bypass -File tools\check.ps1` — statische controles
3. `powershell -ExecutionPolicy Bypass -File tools\serve.ps1` — lokaal uitproberen
   op <http://localhost:8099/>, inclusief service worker
4. Commit, en in GitHub Desktop de wijziging nakijken en pushen
5. Pages publiceert binnen een minuut of twee

### Controles

`tools\check.ps1` vangt wat een compiler zou vangen als die er was: een knop
zonder afhandeling, een vertaalsleutel die niet bestaat, een icoon dat niet is
getekend, een element dat wordt opgezocht maar nergens staat, een woordenlijst
die zichzelf aanroept, verminkte tekencodering, en Liquid-tekens waar Jekyll
over struikelt.

Wat het níét vangt is of de app werkelijk doet wat je bedoelt. Daarvoor is
`serve.ps1` er: open de pagina en klik erdoorheen.

---

## Privacy

De app doet **geen enkel verzoek aan derden**. Geen analytics, geen telemetrie,
geen server, geen lettertype van buiten — alleen de bestanden in deze map. In
de code staat geen `fetch`, `XMLHttpRequest`, `sendBeacon`, WebSocket of
`EventSource`; er is dus geen manier waarop gegevens de browser verlaten.

Wat je invult blijft in de opslag van je eigen browser staan (localStorage en
IndexedDB), plus in de back-upmap als je die aanwijst. Mail,
briefings en transcriptie-invoer worden gelezen uit een map die je zelf
aanwijst en gaan nergens heen.

Op drie plekken schrijft de app iets weg dat een stroom in Power Automate
daarna oppakt, steeds als bestand in je eigen agendamap en nooit als
netwerkverzoek: een afspraak die naar Outlook moet, een vraag aan de
**Persoonlijke Assistent**, en het verzoek achter **Genereer mail** bij een
verslag. In dat laatste staan het verslag, de ontvangers en je schrijfstijl. Bij
een vraag aan de assistent staan in het bestand je vraag en de gegevens uit de app
die erbij horen (agenda, taken, projecten, planning, uren en wat de
zoekfunctie bij de vraag vindt; geen mail, behalve het onderwerp van een mail
met een vlag, want dat is de titel van een taak). De stroom geeft die tekst aan een
taalmodel binnen je Microsoft 365-omgeving. Stel je geen vragen en genereer je
geen mail, dan gaat er niets naar een taalmodel. `ONBOARDING.md` beschrijft de stroom.

De pagina zelf staat wel openbaar op GitHub Pages: het *programma* is dus voor
iedereen met de URL te openen, de *inhoud* niet — die staat per bezoeker in
zijn eigen browser. Houd daarom ook niets persoonlijks in de code zelf.
