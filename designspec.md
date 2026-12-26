# Designspecifikation – Gravens Arv

Detta dokument beskriver den nya, enhetliga designen för hela sajten ("Förslag C – Registret"). Den ersätter de tre nuvarande visuella spåren (mörk dashboard, parchment, Jekyll-brunt) med ett system.

Grundhållning: sajten är ett **uppslagsverk**, inte en dashboard. Ljus varmgrå läsyta, mörk krom i topp och botten, tunna linjer istället för kort med skuggor, monospace för etiketter och metadata, serif bara för löptext. Inga gradienter, inga emoji som ikoner, en enda accentfärg.

---

## 1. Filstruktur och principer

### 1.1 Delad CSS (viktigast av allt)

Idag är ~500 rader CSS kopierade in i varje HTML-fil, vilket gör att sidorna glider isär. Skapa:

```
assets/css/base.css        /* tokens, reset, typografi, länkar */
assets/css/components.css  /* header, statusrad, rader, tabeller, boxar, modal */
assets/css/pages.css       /* fåtal sidspecifika undantag */
```

Varje HTML-fil laddar dem i `<head>` och har **noll** egen `<style>`-block:

```html
<link rel="stylesheet" href="/assets/css/base.css">
<link rel="stylesheet" href="/assets/css/components.css">
```

Använd rotrelativa sökvägar (`/assets/...`) så att undermappar (`kapitel/`, `fluff/`, `EgetMaterial/projekt/...`) fungerar. Om GitHub Pages ligger på en projektsökväg (`/densomsover/`) — sätt basen konsekvent en gång, inte per fil.

### 1.2 Regler

- Ingen `<style>` inline i sidorna, inga `style="..."`-attribut för annat än engångspositionering.
- Inga färger utanför tokenlistan i avsnitt 2.
- Ingen `background-clip: text`, inga färggradienter på text eller knappar.
- Inga emoji som ikoner (🔍 📍 ⚔️ 📚 🏰 ✅). Använd text, eller en liten SVG-uppsättning med `stroke: currentColor`.
- Inga kort med färgad vänsterkant om färgen inte kodar status.
- Max 2px linjer. Skuggor endast på modal/overlay.

---

## 2. Färgtokens

```css
:root {
  /* Ytor */
  --bg:            #eceae2;  /* sidbakgrund */
  --surface:       #f6f5f0;  /* input, boxar, tabellyta */
  --surface-alt:   #dedbd0;  /* statusrad, tabellhuvud */
  --chrome:        #1e1d1a;  /* header, footer */

  /* Text */
  --ink:           #1e1d1a;  /* primär text */
  --ink-secondary: #4a473f;  /* löptext i sekundär kontext */
  --ink-muted:     #7c786d;  /* metadata, etiketter */
  --ink-faint:     #8a867a;  /* radnummer, svag metadata */
  --on-chrome:     #eceae2;  /* text på mörk krom */
  --on-chrome-dim: #9d9a90;  /* inaktiv nav på mörk krom */

  /* Linjer */
  --rule-strong:   #1e1d1a;  /* 2px under rubriker */
  --rule:          #c9c5b8;  /* ramar */
  --rule-soft:     #d5d1c4;  /* raddelare */
  --hover:         #e3e0d5;  /* radhover */

  /* Accent – används sparsamt */
  --accent:        #a8451f;  /* pågående, aktiv, varning */
  --accent-hover:  #7a3c14;  /* länk-hover */
}
```

**Accentregler.** `--accent` betyder "kräver uppmärksamhet": pågående kapitel, aktiv session, död/försvunnen status, fel. Den används aldrig dekorativt och aldrig som bakgrund på stora ytor. Lila, guld, grön och den tidigare flamorange utgår helt.

**Kontrast.** All text mäts mot sin faktiska bakgrund och ska klara 4.5:1 (rubriker i 24px+ får ligga på 3:1). `--ink-muted` på `--bg` är godkänt; gå inte ljusare än så för text.

---

## 3. Typografi

Tre typsnitt, hämtas i ett anrop:

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&family=Newsreader:ital,opsz,wght@0,6..72,400;1,6..72,400&display=swap" rel="stylesheet">
```

```css
:root {
  --font-ui:    'Archivo', system-ui, sans-serif;   /* gränssnitt, rubriker, listor */
  --font-mono:  'IBM Plex Mono', ui-monospace, monospace; /* etiketter, metadata, koder */
  --font-prose: 'Newsreader', Georgia, serif;        /* löptext och narrativ */
}
body { font-family: var(--font-ui); color: var(--ink); background: var(--bg); }
```

### 3.1 Skala

| Roll | Font | Storlek | Vikt | Övrigt |
| --- | --- | --- | --- | --- |
| Ordmärke | mono | 14px | 500 | uppercase, `letter-spacing: .2em` |
| Huvudnav | mono | 12px | 400 | uppercase, `.12em` |
| Etikett/eyebrow | mono | 11px | 400 | uppercase, `.12–.16em`, `--ink-muted` |
| Sektionsrubrik (h2) | ui | `clamp(20px, 2.4vw, 26px)` | 600 | 2px understrykning `--rule-strong` |
| Underrubrik (h3) | ui | 18px | 600 | ingen linje |
| Radtitel i listor | ui | 16px | 500 | |
| Radmetadata | mono | 12px | 400 | `--ink-muted` |
| Löptext (narrativ) | prose | 19px / 1.6 | 400 | `max-width: 68ch`, `text-wrap: pretty` |
| Löptext (kort/sammanfattning) | prose | 16px / 1.5 | 400 | `--ink-secondary` |
| Sidtitel (h1, läsvyer) | ui | `clamp(30px, 5vw, 46px)` | 600 | `letter-spacing: -0.01em` |
| Citat/stämningstext | prose | 20px / 1.7 | 400 italic | `--ink-secondary` |
| Footer | mono | 11px | 400 | uppercase, `.12em` |

Aldrig under 12px. Löptext aldrig under 16px.

### 3.2 Länkar

```css
a { color: var(--ink); text-decoration: none; }
a:hover { color: var(--accent-hover); }
.prose a { text-decoration: underline; text-decoration-color: var(--rule); text-underline-offset: 3px; }
.prose a:hover { text-decoration-color: var(--accent-hover); }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

---

## 4. Layout

```css
.wrap { max-width: 1240px; margin: 0 auto; padding-inline: clamp(14px, 3vw, 36px); }
```

- Sidbredd 1240px, innehåll flödar och krymper — inga fasta pixelbredder på textblock.
- Huvudrutnät på startsidan: `grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: clamp(28px, 4vw, 52px); align-items: start;` där huvudkolumnen får `grid-column: span 2`. Under ~900px lägger sidokolumnen sig automatiskt under.
- Läsvyer (kapitel, eget material, fluff) är enkolumniga med `max-width: 68ch` på löptexten.
- Vertikal rytm: 8px-bas. Sektionsavstånd `clamp(28px, 5vw, 56px)`.

---

## 5. Komponenter

### 5.1 Header (identisk på alla sidor)

Mörk rad, ordmärke till vänster, nav till höger, inget annat. Ersätter både den nuvarande dashboard-navigationen och den fasta "← Tillbaka"-pillen (som lägger sig över innehållet och ska bort).

```html
<header class="chrome">
  <div class="wrap chrome__row">
    <a class="wordmark" href="/">Gravens Arv</a>
    <nav class="nav">
      <a href="/#kampanjen" aria-current="page">Kampanjen</a>
      <a href="/#register">Register</a>
      <a href="/eget-material/">Eget material</a>
      <a href="/sessioner/">SL</a>
      <a href="/fluff/">Fluff</a>
    </nav>
  </div>
</header>
```

```css
.chrome { background: var(--chrome); color: var(--on-chrome); }
.chrome__row { display: flex; flex-wrap: wrap; align-items: center; gap: 8px 26px; padding-block: 14px; }
.wordmark { font: 500 14px/1 var(--font-mono); letter-spacing: .2em; text-transform: uppercase; color: var(--on-chrome); margin-right: auto; }
.nav { display: flex; flex-wrap: wrap; gap: 4px 20px; font: 400 12px/1.6 var(--font-mono); letter-spacing: .12em; text-transform: uppercase; }
.nav a { color: var(--on-chrome-dim); }
.nav a:hover, .nav a[aria-current] { color: var(--on-chrome); }
```

**Inga hover-dropdowns.** De fungerar inte på touch. Wiki-ingångarna ligger i registret på startsidan; behövs en undernivå görs den som en andra rad med samma navstil, alltid synlig.

På undersidor läggs en brödsmulerad direkt under headern:

```html
<div class="crumbs"><div class="wrap"><a href="/">Start</a> / <a href="/#kampanjen">Kapitel</a> / <span>Kapitel 9 – Mithera</span></div></div>
```

```css
.crumbs { background: var(--surface-alt); border-bottom: 1px solid var(--rule); font: 400 11px/1 var(--font-mono); letter-spacing: .12em; text-transform: uppercase; color: var(--ink-muted); }
.crumbs .wrap { padding-block: 10px; }
```

### 5.2 Statusrad

Ersätter de fyra gradientkorten som ligger med negativ marginal över hero-bilden. Ren typografi, ingen ram, ingen färgkodning.

```html
<div class="statusbar">
  <div class="wrap statusbar__row">
    <div class="stat"><span class="stat__label">Status</span><span class="stat__value">Bok 1 avslutad</span></div>
    <div class="stat"><span class="stat__label">Nu</span><span class="stat__value">Grensfortet, högsommar</span></div>
    <div class="stat"><span class="stat__label">Pågående kapitel</span><span class="stat__value">10 · Skugglandet</span></div>
    <div class="stat"><span class="stat__label">Registret</span><span class="stat__value">240 NPC:er</span></div>
  </div>
</div>
```

```css
.statusbar { background: var(--surface-alt); border-bottom: 1px solid var(--rule); }
.statusbar__row { display: flex; flex-wrap: wrap; gap: 14px 44px; padding-block: 20px; }
.stat__label { display: block; font: 400 11px/1 var(--font-mono); letter-spacing: .16em; text-transform: uppercase; color: var(--ink-muted); }
.stat__value { display: block; margin-top: 4px; font: 400 15px/1.3 var(--font-mono); }
```

Värdena ska vara **statiska fakta**, inte räknare som ändras av filtrering. (Nuvarande bugg: `npc-count` skrivs över med antalet filtrerade träffar, så "240" ändras när man söker. Träffräknaren hör hemma vid sökfältet, inte här.)

### 5.3 Sektionsrubrik

```html
<div class="section-head">
  <h2>Kampanjen</h2>
  <span class="meta">11 kapitel · 1 pågående</span>
</div>
```

```css
.section-head { display: flex; align-items: baseline; justify-content: space-between; gap: 16px; border-bottom: 2px solid var(--rule-strong); padding-bottom: 8px; }
.section-head h2 { margin: 0; font: 600 clamp(20px, 2.4vw, 26px)/1.2 var(--font-ui); letter-spacing: -0.01em; }
.meta { font: 400 11px/1 var(--font-mono); letter-spacing: .14em; text-transform: uppercase; color: var(--ink-muted); }
```

### 5.4 Datarader (bärande mönster – ersätter kortrutnäten)

Detta är sajtens viktigaste komponent. Alla listor (kapitel, NPC:er, platser, fraktioner, örter, sessioner) är täta rader, inte kort. 240 NPC-kort i rutnät går inte att skanna; rader med kolumner går.

```html
<ol class="rows">
  <li><a class="row row--kapitel" href="/kapitel/kapitel-9-mithera.html">
    <span class="row__nr">09</span>
    <span class="row__title">Mithera</span>
    <span class="row__meta">Mithera-skogen</span>
    <span class="row__status">Klart</span>
  </a></li>
</ol>
```

```css
.rows { list-style: none; margin: 22px 0 0; padding: 0; }
.row { display: grid; gap: 6px 14px; align-items: baseline; padding: 11px 6px; border-bottom: 1px solid var(--rule-soft); }
.row:hover { background: var(--hover); }
.row__nr    { font: 400 12px/1.4 var(--font-mono); color: var(--ink-faint); }
.row__title { font: 500 16px/1.4 var(--font-ui); }
.row__meta  { font: 400 12px/1.4 var(--font-mono); color: var(--ink-muted); }
.row__status{ font: 400 11px/1.4 var(--font-mono); letter-spacing: .1em; text-transform: uppercase; text-align: right; color: var(--on-chrome-dim); }
.row__status--aktiv { color: var(--accent); }

.row--kapitel { grid-template-columns: 34px minmax(0,1.1fr) minmax(0,1fr) 78px; }
.row--npc     { grid-template-columns: minmax(0,1.4fr) minmax(0,.8fr) minmax(0,1fr) minmax(0,1fr) 78px; } /* namn, ras, plats, fraktion, status */

@media (max-width: 640px) {
  .row { grid-template-columns: 1fr auto !important; }
  .row__meta:nth-of-type(n+2) { display: none; } /* visa namn + en metadata på mobil */
}
```

Statusord i klartext ("Pågår", "Klart", "Död", "Försvunnen") — inte färgade prickar eller emoji. Endast "Pågår"/"Försvunnen" får `--accent`.

### 5.5 Sök och filter

```html
<div class="search">
  <label class="sr-only" for="q">Sök i registret</label>
  <input id="q" type="search" placeholder="Sök namn, plats, fraktion…">
</div>
<div class="filters">
  <button class="chip" aria-pressed="true">Alla</button>
  <button class="chip" aria-pressed="false">Cermira</button>
  <button class="chip chip--clear">Rensa</button>
</div>
<p class="result-count" role="status">240 träffar</p>
```

```css
.search input { width: 100%; background: var(--surface); border: 1px solid var(--rule); padding: 11px 14px; font: 400 15px/1.4 var(--font-ui); color: var(--ink); }
.search input:focus-visible { border-color: var(--accent); outline: none; box-shadow: 0 0 0 1px var(--accent); }
.filters { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.chip { background: transparent; border: 1px solid var(--rule); padding: 6px 12px; font: 400 12px/1 var(--font-mono); letter-spacing: .1em; text-transform: uppercase; color: var(--ink-muted); cursor: pointer; }
.chip:hover { background: var(--hover); color: var(--ink); }
.chip[aria-pressed="true"] { background: var(--chrome); border-color: var(--chrome); color: var(--on-chrome); }
.result-count { margin: 12px 0 0; font: 400 11px/1 var(--font-mono); letter-spacing: .12em; text-transform: uppercase; color: var(--ink-muted); }
```

Krav: alltid synlig träffräknare, alltid en "Rensa"-knapp, filterknappar är riktiga `<button>` med `aria-pressed`. Rundade "pills" utgår.

### 5.6 Boxar (info, varning, stämningstext)

Ersätter de tidigare färgade kortkanterna. Fyra varianter, samma form:

```css
.box { background: var(--surface); border: 1px solid var(--rule); padding: 18px 20px; margin: 20px 0; }
.box__label { font: 400 11px/1 var(--font-mono); letter-spacing: .16em; text-transform: uppercase; color: var(--ink-muted); margin-bottom: 8px; display: block; }
.box--warning { border-color: var(--accent); }
.box--warning .box__label { color: var(--accent); }
.box--quote { background: transparent; border: 0; border-left: 2px solid var(--rule); padding: 4px 0 4px 20px; font: italic 400 20px/1.7 var(--font-prose); color: var(--ink-secondary); }
```

### 5.7 Modal (NPC-/platsdetalj)

Behåll modalen, men: `<dialog>` eller `role="dialog" aria-modal="true"`, stängning med Esc, fokus flyttas in vid öppning och tillbaka vid stängning, klick på överlägget stänger. Stängkryss som textknapp `×` i `--ink-muted`, inte röd cirkel.

```css
.modal { background: var(--surface); border: 1px solid var(--rule); box-shadow: 0 24px 60px rgba(30,29,26,.28); max-width: 720px; width: min(92vw, 720px); max-height: 85vh; overflow: auto; padding: 28px; }
.modal::backdrop, .overlay { background: rgba(30,29,26,.55); }
```

Varje detalj ska också ha en **egen URL** (se 7.1) så att den kan länkas från kapiteltexter — det är vad `?modal=`-hacket försöker lösa idag.

### 5.8 Footer

```css
.footer { background: var(--chrome); color: var(--on-chrome-dim); }
.footer .wrap { display: flex; flex-wrap: wrap; gap: 8px 24px; padding-block: 20px; font: 400 11px/1 var(--font-mono); letter-spacing: .12em; text-transform: uppercase; }
```

Vänster: "Gravens Arv · EON 4:e utgåvan". Höger: senast uppdaterad.

---

## 6. Sidmallar

### 6.1 Startsida (`index.html`)

Ordning, uppifrån:

1. Header (5.1)
2. Statusrad (5.2) — fyra fakta
3. Rutnät:
   - **Huvudkolumn (span 2): "Kampanjen"** – sektionsrubrik, en kort sammanfattning i `--font-prose` 19px (max 68ch) om var gruppen står nu, sedan alla 11 kapitel som `.row--kapitel` med statuskolumn. Pågående kapitel markeras med "Pågår" i `--accent`.
   - **Sidokolumn:** "Registret" (sökfält + rader NPC:er/Platser/Fraktioner/Örter & droger med antal), "Eget material" (kod i mono, titel, en rads beskrivning i prose 16px), "SL & fluff" (rader med typ-etikett till höger).
4. Footer

Ingen hero-bild, ingen negativ marginal, inga stat-kort. Vill du behålla en bild hör den på kapitel- och materialsidorna, inte över navigationen.

### 6.2 Registervy (NPC:er, platser, fraktioner, örter)

Egen sida per typ (`/register/npcer.html` etc.) eller hash-flikar på startsidan — men samma mall: brödsmulor, sektionsrubrik, sök + filter + träffräknare, `.row--npc`-rader, och paginering eller inkrementell rendering (rendera 60 rader, ladda mer vid scroll). 240 noder får inte längre byggas i ett svep med `innerHTML`.

Kolumner NPC: Namn · Ras · Plats · Fraktion · Status. Sorterbar på namn och plats (klick på kolumnhuvud, `aria-sort`).

### 6.3 Läsvy (kapitel, eget material, fluff)

Enkolumnig, `max-width: 68ch` på texten, `--font-prose` 19px/1.6.

1. Brödsmulor
2. Eyebrow i mono ("Kapitel 09"), h1, en rads underrubrik i `--ink-muted`
3. Valfri bild i full innehållsbredd med bildtext i mono 11px
4. Text, med `.box--quote` för stämningstexter och `.box` för fakta
5. Föregående/nästa kapitel som två rader längst ned
6. Footer

Ingressens första stycke får gärna behålla anfangen från parchment-designen, men i `--font-prose` och `--ink`:

```css
.prose--lead > p:first-of-type::first-letter { float: left; font: 400 3.4em/0.78 var(--font-prose); margin: .06em .12em 0 0; color: var(--accent); }
```

### 6.4 Sessioner / SL-vy

Samma mall som registervy men utan sök: "Aktiv session" som en `.box` (eller en tydlig tom-text), "SL-guider" som rader, "Arkiv" som `<details>`-listor med samma radstil.

---

## 7. Beteende och kända fel att åtgärda

### 7.1 Routing

- Sektionsväxling med `display:none` utan URL gör bakåtknappen och djuplänkar obrukbara. Inför **hash-routing**: `#kampanjen`, `#register`, `#register/npcer`, `#npc/gordon-nahrzezia`. Läs `location.hash` vid `load` och `hashchange`, sätt `aria-current` i navet därefter.
- Detaljmodaler öppnas av `#npc/<slug>`. Då kan kapitelsidorna länka rakt in i en NPC utan `?modal=`-parametrar.
- **Bugg:** `handleUrlParams()` i `index.html` letar efter `.nav-link` och `[data-section="…"]` som inte finns i markupen — funktionen kastar och djuplänkning till modaler fungerar inte. Tas bort i samband med hash-routingen.
- **Bugg:** `npc-count` i statusraden skrivs över av antalet filtrerade träffar (se 5.2).

### 7.2 Tillgänglighet

- Klickbara `<div class="card" onclick>` ersätts av `<a>` (navigering) eller `<button>` (öppnar modal) så att tangentbord och skärmläsare fungerar.
- `:focus-visible`-stil enligt 3.2 på allt interaktivt.
- Modal: Esc, fokusfälla, fokus tillbaka till utlösaren.
- Bilder får `alt`; dekorativa får `alt=""`.
- Kontrast enligt 2.

### 7.3 Prestanda

- `dashboard/hero-bg.png` (1,4 MB) och NPC-/miljöbilder på 2 MB+ konverteras till WebP och skalas till använd storlek (max 1600px bred för hero, 320px för porträtt i listor, 1200px för lightbox). `loading="lazy"` och `width`/`height` på alla bilder i listor.
- `master/wiki_data.js` (458 kB) laddas idag på varje sida. Dela upp per typ (`npcs.json`, `platser.json`, `fraktioner.json`) och hämta bara det sidan behöver, via `fetch` efter första render.
- Rendera listor inkrementellt (6.2).

### 7.4 Metadata

Varje sida: `<title>` i formen "Sidnamn – Gravens Arv", `<meta name="description">`, favicon, och `<meta property="og:*">` med titel, beskrivning och en bild. Finns inte idag.

---

## 8. Migrering – ordning och checklista

1. `assets/css/base.css` + `components.css` enligt avsnitt 2–5.
2. Bygg om `index.html` enligt 6.1. Ta bort hela dess `<style>`-block.
3. Inför hash-routing och ta bort `handleUrlParams`-hacket (7.1).
4. Bygg registervyn med rader, sök, filter, träffräknare, paginering (6.2).
5. Konvertera `fluff/index.html` och `sessioner/index.html` till läsvy/SL-vy och radera deras kopierade CSS och den fasta "Tillbaka"-pillen (ersätts av header + brödsmulor).
6. Konvertera de tio kapitelsidorna i `kapitel/` till läsvyn (6.3).
7. Anpassa parchment-sidorna i `EgetMaterial/projekt/**`: behåll den lugna enkolumniga läsupplevelsen, men byt typsnitt till `--font-prose`/`--font-ui`, färger till tokens, och lägg på samma header, brödsmulor och footer. Uppdatera `.agents/skills/eon-parchment-design/Skill.md` så att den refererar hit istället för att beskriva ett eget färgschema.
8. Ge Jekyll-wikin (`kampanjwiki/_layouts/*.html`) samma header/footer och samma CSS — den bruna Segoe UI-layouten utgår.
9. Optimera bilder och dela upp `wiki_data.js` (7.3).
10. Lägg till metadata och favicon (7.4).

### Klart när

- [ ] Ingen HTML-fil har eget `<style>`-block eller egna hexfärger
- [ ] Endast Archivo, IBM Plex Mono och Newsreader används
- [ ] Ingen `background-clip: text`, inga gradienter, inga emoji-ikoner
- [ ] Alla listor är rader med kolumner; inga kortrutnät över 12 poster
- [ ] Varje NPC, plats och fraktion har en länkbar URL
- [ ] Tangentbordsnavigering fungerar genom nav, filter, listor och modal
- [ ] Ingen bild över 400 kB; ingen sida laddar mer än 150 kB JSON
- [ ] Sidorna fungerar från 360px bredd och uppåt utan horisontell scroll

---

Referensimplementation av startsidan finns i projektet som `Startsida förslag C.dc.html` (samma tokens och komponenter som ovan).
