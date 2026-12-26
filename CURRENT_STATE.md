# CURRENT STATE: Gravens Arv Kampanjwiki

## Datum: 2026-11-01

**KAMPANJLÄGE (SL-beslut 2026-10-31). Gäller före allt äldre nedan:**
- **Thrakka, Umnatak och Ulzak är KVAR I SKUGGLANDET.** Thrakka vaktar kniven med Umnatak (själ) och ringen. Umnataks kropp, med Ulzak i, är också där. När de kommer tillbaka är okänt. SL använder dem som sällsynta inhopp (SLP), inte som rollpersoner.
- **Orsak:** Yelgothas första offer var Säkerheten (vetskapen om återkomst).
- **Spelare:** Andreas spelar Zentri. Christofer spelar Xian-Li (Sung-munk, han, dold pneumotropist) som väntar i Grensfortet.
- **Gruppen i Grensfortet** (juli/augusti): Gordon, Kazrik, Zentri, Corvus + Xian-Li.
- **Ringen finns inte i Mundana.** Urkhath vet det.
- Bok 2-planering: inspirationssida från Claude/Grok/Antigravity (bk-trådar eon-bok2-*).

## Datum: 2026-09-06

## Status: DESIGNMIGRERING PÅBÖRJAD — ETAPP 0 KLAR (delad CSS-grund + pilotkonvertering)

**NYTT (2026-09-06):** Designspecifikationen `designspec.md` granskades mot repot (54
HTML-filer, ~12 000 rader inline-CSS, 32 duplicerade `:root`-tokenset — betydligt större
scope än specens ~20-filers antagande). Omarbetad plan i
`~/.claude/plans/titta-p-hur-du-federated-marble.md` skalar om till kärnsajten (~25 filer)
i etapper, med genererade sidor via `bygg/` istället för handredigering.

- **Förarbete:** `mcpServers.obsidian` i `.claude.json` moderniserad till multi-vault-syntax
  (`eon` → `wiki/`, `starwars`, personliga vaulten pausad). Den döda EON-kopian i
  `C:\Users\kulle\Obsidian\Vault\10_Rollspel\EON\` (450 filer, oanvänd sedan innan juni
  2026) raderad och ersatt med en pekarnot. Global `CLAUDE.md`/`/obsidian`-skillen
  uppdaterade i enlighet.
- **Etapp 0 klar:** `assets/css/{base,components,pages}.css` skapade enligt designspec.md
  §2–5. `kapitel/kapitel-9-mithera.html` konverterad helt till läsvyn som pilot — eget
  `<style>`-block (239 rader) borttaget, verifierat i Chrome med noll konsolfel.
  Sidoeffekt: den trasiga `../wiki_data.js`-sökvägen (filen finns bara i `master/`) fixad
  på den sidan, vilket gjorde att auto-länkningen (428 entiteter) fungerade för första
  gången.
- **Lokalt grenläge städat:** lokal `main` låg långt efter (`ac0356e`) trots att PR #51
  redan var mergad på GitHub (`fdfd3c7`). Fast-forwardad. Arbete sker nu direkt på `main`
  per plan (varje etapp committas komplett, publiceras direkt på Pages).
- **Nästa steg:** Etapp 1 (bygg om `index.html`, hash-routing, ta bort trasig
  `handleUrlParams()`).

---

## Datum: 2026-09-05

## Status: OBSIDIAN-MIGRERING GENOMFÖRD OCH MERGAD TILL MAIN (PR #51, `fdfd3c7`)

**NYTT (2026-09-05) — natt-session, Johan sov, agent jobbade autonomt enligt godkänd plan:**
- **Obsidian-vault** skapat ovanpå repo-roten (`D:\rollspel\EON` = vault). Ny mapp `wiki/`
  är nu SINGLE SOURCE OF TRUTH för NPCs/platser/fraktioner/kapitel/sessioner/rollpersoner:
  - `wiki/Personer/` — 327 NPC-noter (317 ur gamla `wiki_data.js` + 10 som bara fanns i
    den övergivna Jekyll-wikin `kampanjwiki/_npcs`)
  - `wiki/Platser/` — 58, `wiki/Fraktioner/` — 48 (45 ur JS + 3 handelshus som bara
    fanns i Jekyll-wikin, se nedan), `wiki/Kapitel/` — 11, `wiki/Sessioner/` — 11,
    `wiki/Rollpersoner/` — 6
  - Alla noter har YAML-frontmatter + `[[wiki-länkar]]` mellan varandra (2329 länkar
    tillagda i brödtext, se `bygg/bygg-wiki-data.js` och migreringsplanen)
- **`master/wiki_data.js` + `fraktioner_data.js` är nu GENERERADE**, inte handredigerade.
  `node bygg/bygg-wiki-data.js` bygger om dem ur `wiki/`. Round-trip verifierad
  byte-semantiskt exakt mot originalet innan mergen (317/58/11/45, noll skillnader).
  Pre-commit-hooken (`.git/hooks/pre-commit`) blockerar nu commits om JS-filerna
  redigerats direkt istället för via `wiki/`.
- **Två buggar hittade och fixade under slutverifieringen** (efter att kärnmigreringen
  först rapporterades klar):
  1. En "no data loss"-kontroll av `wiki/Fraktioner/` mot den gamla vaulten visade att
     3 handelshus — **Al-Zahir, Banu Qadisha, Bayt Al-Laila** (centrala i Hagges
     frigivningshandling i Muhad, Fas 3) — bara fanns i Jekyll-wikin och missats av
     Etapp 3:s NPC-fokuserade jämförelse. Skapade som nya noter i `wiki/Fraktioner/`.
  2. Faktisk rendering av dashboarden i Chrome visade att `[[wiki-länkar]]` läckte ut
     som rå text i NPC-modalernas beskrivning (t.ex. "Andligt överhuvud i [[Jen]]").
     `bygg/bygg-wiki-data.js` strippade bara länkar i enstaka frontmatter-fält
     (plats/fraktion), inte i löpande brödtext. Fixat med en ny `stripAllLinks()`
     som körs på hela `beskrivning`-fältet för NPCs, platser och fraktioner.
  Slutgiltiga siffror efter fixarna: **327 npcs, 58 platser, 48 fraktioner, 11 kapitel**
  — verifierat med `node bygg/bygg-wiki-data.js --check` och en riktig Chrome-rendering
  av både dashboarden och `kapitel/kapitel-4-jargien.html` (noll konsolfel).
- **Dashboarden (`index.html`) är OFÖRÄNDRAD** — läser samma `master/wiki_data.js` som
  förut, bara byggkedjan bakom filen är ny.
- **Gammalt material arkiverat i `_ARKIV/`** (gitignored, INTE raderat — Johan bad
  uttryckligen om att inget skulle raderas under natten): Jekyll-wikin
  (`kampanjwiki/_npcs` m.fl.), den tidigare separata Obsidian-vaulten
  (`C:\Users\kulle\Obsidian\Vault\10_Rollspel\EON`, verifierat att 238 av dess 239
  NPC-filer var rena dubbletter av Jekyll-versionen — bara `hakim-al-rashid.md` hade
  unikt innehåll, som räddades in), gamla backup-filer, döda Python/JS-skript.
- **Uppföljning samma natt (efter att Johan vaknade till/svarade):** Johan godkände
  radering av den bekräftat redundanta delen av `_ARKIV/` (~379 MB): `jekyll-wiki/`,
  `jekyll-build-site/`, `drive-sync-skrap/`, `backupfiler/`, `doda-skript/`,
  `lostfiler/`, `gammal-vault-eon/Fluff/`. Innan `jekyll-wiki/` raderades matchades de
  tre tidigare "för tvetydiga att mergea"-NPC:erna (`amina.md`, `fatima-bint.md`,
  `layla-bint.md`) entydigt mot **Amina bint-Farid**, **Fatima bint-Ali**,
  **Layla bint-Hussein** via identiska bildfilnamn (amina_muhad.png, fatima_bint.png,
  layla.bint2.png) — alias tillagda, sedan raderat.
- **Resten av `_ARKIV/` verifierat och raderat också** (samma natt, efter ytterligare
  kontroll): `gammal-vault-eon/SL/` (51 filer, 50 byte-identiska med `Eon SL/`/`master/`,
  den enda avvikande redan räddad som `Eon SL/femte-fasen-resan-till-vitterdal.md`) och
  `gammal-vault-eon/Projekt/` (alla filer identiska med eller ÄLDRE utkast av de
  aktuella `EgetMaterial/projekt/`-versionerna). **`_ARKIV/` innehåller nu bara en
  README som förklarar historiken — inget gammalt material kvar.** Originalet av den
  separata Obsidian-vaulten finns fortfarande orört i
  `C:\Users\kulle\Obsidian\Vault\10_Rollspel\EON\` (bara kopian här togs bort).
- **`EgetMaterial/` omstrukturerat på Johans begäran:** de sju typmapparna borttagna.
  `Klart/` = flat mapp med bara de 7 färdiga HTML-versionerna. All markdown bor
  permanent i `projekt/EM-XXX_namn/`, även efter avslut. **Inget EgetMaterial-projekt
  pågår just nu — alla sex befintliga (Muhad, Jen, Mithrahus, Vitterdal-baronieriet,
  Grensfortet, Legokompaniet) är klara** (den gamla `_index.md` sa felaktigt att
  Legokompaniet bara var 15 % klart — rättat).
- **Allt committat, pushat och mergat till `main`** (`9945dd1` hela migreringen, 699
  filer · `30da1e4` tog bort ett oklart inslaget nyårsmeny-material:
  `nyarsmeny/index.html` + `arkiv/icke-kampanj/matrecept/nyarsmeny_2025*.md`,
  personligt matrecept utan koppling till kampanjen · `fdfd3c7` mergecommit, PR #51).
  `main` och `obsidian-vault` är nu identiska.
- **Kända datakvalitetsproblem (flaggade i noterna, EJ åtgärdade — kräver Johans
  beslut):**
  - "Dubbel-Orm" (gruvarbetare, Rampor) finns som TRE separata poster i källdatan med
    olika detaljnivå men samma person: `wiki/Personer/Dubbel-Orm.md`,
    `-Dubbel-Orm-.md`, `-Dubbel-Orm- (Rampor).md`
  - 4 evakuerade Vargnäset-invånare (Lilla-Maja Björkgren, Margareta Lindkvist, Sigrid
    Falkemo, Torkel Falkemo) finns som 2 identiska dubbletter var — fanns redan i
    ORIGINAL wiki_data.js, inte introducerat av migreringen
  - De 6 spelarkaraktärernas Jekyll-bios (`wiki/Rollpersoner/`) var skrivna FÖRE
    Bok 1-finalen — status/plats i frontmatter är korrigerad till aktuell kanon
    (Grensfortet/Mundana, Umnatak permanent i kniven, Zentri räddad), men källtextens
    BRÖDTEXT kan fortfarande referera till "vi är i Skugglandet"
- **EJ gjort ännu (nästa steg, se plan i `~/.claude/plans/jag-skulle-vilja-g-ra-flickering-treehouse.md`):**
  - Gren `obsidian-vault` är INTE mergad till `main` — Johan bör granska diffen först
  - `.obsidian/`-konfiguration skapad (excluded files, mallar, Dataview-queries i
    `wiki/_Vyer.md`) men Dataview-PLUGINEN måste installeras manuellt i appen
    (Inställningar → Community plugins → sök "Dataview" → Installera)
  - EgetMaterial/, Eon SL/, midjourney/, fluff/ är INTE konverterade till Obsidian-noter
    (medvetet avgränsat till kärndata i natt, se plan)
  - `.agents/`, `.codex/` (speglingar av `.claude/agents` och `.claude/skills` i andra
    format) är INTE uppdaterade med den nya arbetsgången — bara `.claude/` och
    CLAUDE.md/AGENTS.md är patchade

---

## Datum: 2026-02-03

## Status: BOK 1 AVSLUTAD! 🎯 Zentri Räddad från Skugglandet

**NYTT (2026-02-03):**
- **BOK 1 AVSLUTAD (Kapitel 1-10):** "Frostspiran Final - Zentris Befrielse"
  * ✅ **Zentri RÄDDAD:** Andreas spelar honom igen
    - Gordon sjöng och krossade kristallen genom resonans
    - Gråtonen bar själen ner till kroppen i sarkofagen
    - Återförening genomförd framgångsrikt
  * ⚠️ **PERMANENT FÖRÄNDRING - Umnatak & Ulzak:**
    - **Umnatak:** PERMANENT fängslad i meteoritjärnskniven, ankare för Urkhaths ring
    - **Ulzak:** PERMANENT i Umnataks kropp
    - Christofer spelar nu BÅDE "kniv-Umnatak" OCH "Ulzak i kroppen"
  * 🔮 **Ritualen genomförd:**
    - Umnataks själ i kniven → nytt ankare för ringen
    - Ringen bunden till kniven (inte till Zentri längre)
    - Thrakka vaktar kniven i sin egen kropp
  * 🌅 **VinterGlöds ed bruten:**
    - Han hjälpte med instruktioner (sång/resonans)
    - Eden brast när Zentri återförenades
    - VinterGlöd STANNADE i Skugglandet (fri men ensam)
    - Gruppen nämnde ALDRIG Yelgotha
  * 👿 **Urkhath tillfälligt neutraliserad:**
    - Rasade när ringen flyttades
    - Vet att Zentri är fri
    - KOMMER TILLBAKA
  * 🏰 **Tillbaka i Mundana:**
    - Grensfortet, högsommar
    - Tidsförskjutning: Flera MÅNADER har gått
  * 📚 **Kampanjdata uppdaterad:**
    - `master/kampanjkrönika.md` - Ny session tillagd + Appendix uppdaterad
    - `master/wiki_data.js` - Ulzak, VinterGlöd, Kapitel 10 uppdaterade
    - `_index.md` - Status uppdaterad till Bok 1 avslutad
    - `index.html` - Navigering fixad (alla knappar lika stora)

**TIDIGARE (2026-01-22):**
- **KONTINUITETSSYSTEM FULLSTÄNDIGT:** Självförstärkande kontinuitet för kampanjen
  * **Learnings.md utökad:** 15 kategorier (från 9) med:
    - Geografi: Distanser och resvägar (etablerad kanon)
    - Tidslinje: Händelseordning (Zentri, Thrakka, Corvus, Umnatak)
    - Relationer: NPC-kontinuitet (Arvorns Hammare, Serafina, Systrarna)
    - Status-ändringar: Levande/Död (Silvius, Timron, Pertil, etc.)
    - Världsbygge: Fluff-kontinuitet (123 örter, Mithera-fragment, Thrakka-sånger)
    - Stilguide: Narrativ kontinuitet (Abercrombie + Hobb, färgschema)
  * **Kontinuitets-dashboard:** `kontinuitet.html` - Real-time status
    - Kontinuitetspoäng (0-100) baserat på validering
    - Systemvalideringar (wiki_data.js syntax, kampanjkrönika, learnings)
    - Aktiva konflikter-tabell (tom nu men struktur finns)
    - Databasstatistik (NPCs, platser, bilder, kapitel)
    - Auto-refresh varje 5 minuter
  * **Pre-commit hook:** `.git/hooks/pre-commit` - Automatisk validering
    - wiki_data.js syntax-check
    - UTF-8 encoding-check
    - Kampanjkrönika uppdateringskontroll (varnar om >30 dagar)
    - Learnings.md existens
    - Blockerar commit vid kritiska fel
  * **eon-chronicler utökad:** Djup kontinuitetsvalidering
    - 9-stegs arbetsflöde för fullständig audit
    - Kronologisk validering (Zentri, Thrakka, Corvus, Umnatak)
    - Geografisk validering (mot learnings.md distanser)
    - Status-validering (död/levande cross-check)
    - Relations-validering (konsistens över tid)
    - Cross-referens kampanjkrönika ↔ wiki_data.js
    - Learnings-compliance (15 kategorier)
    - Kontinuitetspoäng-algoritm (0-100)
    - Slutrapport med rekommenderade åtgärder

**TIDIGARE (2026-01-06):**
- **GLOBAL HOOKS-SYSTEM IMPLEMENTERAT:** Auto-loading av projekt-filer vid session-start
  * `~/.claude/hooks/session-start.js` - Node.js hook som laddar projekt-context automatiskt
  * `~/.claude/settings.json` - Uppdaterad med SessionStart hook
  * **Laddar automatiskt:**
    - `_index.md` (entry point)
    - `CLAUDE.md` (projekt-instruktioner)
    - `CURRENT_STATE.md` (nuvarande läge)
    - Global `learnings.md` (globala lärdomar)
    - Projekt-specifik `learnings.md` (EON-lärdomar)
- **MEMORY-STRUKTUR SKAPAD:** Dokumentation av lärdomar på två nivåer
  * **Global:** `~/.claude/memory/learnings.md` - Lärdomar som gäller alla projekt
    - Edit-verktyget (matcha korta strängar)
    - Git triple-check
    - Validering efter kritiska ändringar
    - Ogmios-analys (vad vi tog, vad vi skippa de)
  * **EON-specifik:** `.claude/memory/learnings.md` - EON-specifika lärdomar
    - wiki_data.js validering
    - eon-npc-adder vs eon-data-guardian
    - kampanjkrönika.md som master source
    - Bildmatchning fuzzy ≥85%
    - Kapitel-sidor baserade på krönika
  * **Trip19-specifik:** `Delta Green/trip19/.claude/memory/learnings.md` - Trip19-lärdomar
    - Svenska + engelsk fackterminologi
    - Inline CSS-regel
    - Character colors
    - Historiska källor (REAL + fictional gap-filling)
- **BASERAT PÅ:** Ogmios-analys (Carl Heath's PAI-system)
  * Tog: Hooks, memory-struktur, hybrid-approach
  * Skippade: Voice-system, global PAI.md, MCP Zotero, enforcement
  * **Filosofi:** Ta det bästa, skippa resten

**TIDIGARE (2026-01-05):**
- **ÖRTER & DROGER - KOMPLETT DATABAS:** 123 örter totalt i kampanjvärlden
  * `orter.html` - Interaktiv webbsida med alla örter, sök och regional filtrering
  * `dashboard/örter eon.md` - Källdata (50 nya örter skapade)
  * **Inkluderar:**
    - 22 klassiska örter från Stora Slätterna
    - 14 vulkaniska örter från Tarkas
    - 15 nordiska örter från Cermira/Mithera (inkl. 5 nya Mithera-droger)
    - 20 arabiska örter från Muhad/Öken
    - 6 imperiella örter från Jargien
    - 6 demoniska örter från Skugglandet
    - 12 kustnära örter från Hav/Kust
    - 15 europeiska skogsörter (ny kategori)
    - 5 underjordiska örter från Dvärgar
    - 5 barbariska örter från Tirak
    - 8 magiska örter från Alv/Sunari
  * **Nya Mithera-droger (5 st):**
    - Vinterraseri (Flugsvamp) - Rusgivande/aggression
    - Rimfrostlav - Schamanisk trance
    - Blodfeber-röt - Stridsstimulans
    - Skuggblomma - Smärtstillande/skuggseende
    - Isfrostkristall - Kryotropisk immunitet
  * **32 örter från Spelledarguiden** integrerade i rätt regioner
  * **13 gifter** taggade
  * Kampanjkopplingar till NPCs: Ingvild, Dr. Yusuf, Häxan Fredricca, Thrakka, Umnatak
- **WEBBSIDA:** Komplett regional filtrering, sök, gift-filter, kampanj-filter
- **GIT:** Committat och pushat (commit `cc57467`)

**TIDIGARE (2026-01-04):**
- **FLUFF-SIDOR SKAPAD:** Kampanjvärlden utökad med levande material
  * `fluff/mithera-fragment.html` - KOMPLETT (alla 24 fragment tillagda)
  * `fluff/thrakka-sånger.html` - NY! 8 sånger om Thrakka från olika kulturer
    - Cermirian hjältesaga, Sung-poesi, Tirakisk krigssång
    - Drunokisk barnvisa, Muhad-tavernsång, Dvärgisk dryckesvisa
    - Arvorns Hammare hatpredikan, Vitterdals hovballad
    - Baserat på Iskvarnsbryggan-striden där hon fortsatte med pil genom ögat
  * `fluff/kokbok.html` - NY! 10 autentiska recept från kampanjens platser
    - Muhad (Jens Kryddade Lamm, Öken-dadlar)
    - Cermira (Vargnäsets Viltgryta, Vitterdals Julgrogg)
    - Dvärgiska traditioner (Tunnbröd, Öl-brygd)
    - Grensfortet, Festmat, Tirakisk mat
    - Alla recept är faktiskt kokbara med riktiga mått
  * `fluff/index.html` - UPPDATERAD med länkar till nya sidor
- **GIT:** Committat och pushat (commit `3f3e748`)

**TIDIGARE (2026-01-03):**
- **SESSIONSPLAN SKAPAD:** `sessioner/frostspiran_final.html`
  * Komplett scenplan från kristallrummet till flykt
  * 8 scener: VinterGlöd, Kristallen, Gråtonen, Återförening, Raseriet, Ritualen, Frihet, Flykt
  * Progress bar och navigation
  * Character badges för varje spelares roll i ritualen
  * Fokus på Alternativ F: Religiös Ritual där ALLA deltar
  * Tidsram: ~2-2.5 timmar
- **KAMPANJKRÖNIKA UPPDATERAD:** Ny session tillagd
  * Gruppen genom portalen
  * Iskristallkonstrukter besegrade
  * Zentris kropp i sarkofagen
  * Gråtonen sedd (hon, fågel)
  * VinterGlöd och hans hov (fruset)
  * Samtal - Yelgotha INTE nämnd
  * Kristallrummet nått
- **CHARACTER_REFERENCE.MD KORRIGERAD:**
  * Ulzak är i UMNATAKS kropp (inte Thrakka)
  * Thrakka bär kniven men är INTE besatt
  * Umnatak fängslad i kniven

---

## KAMPANJENS NULÄGE

**Kapitel:** BOK 1 AVSLUTAD (Kapitel 1-10)
**Plats:** Grensfortet, Cermira (högsommar)
**Senaste session:** 2026-02-03 - "Frostspiran Final - Zentris Befrielse"

### Gruppens Status (vid Grensfortet)
| Karaktär | Status |
|----------|--------|
| **Gordon** | Oskadad, sjöng och bröt kristallen |
| **Kazrik** | Oskadad, dokumenterade allt |
| **Thrakka** | Spräckt skalle. KVAR I SKUGGLANDET, vaktar kniven med ringen (SLP) |
| **Zentri** | ✅ FRI! Andreas spelar honom igen |
| **Arcadius** | Tom efter trådbrottet, hålet i bröstet kvarstår |
| **Umnatak** | I kniven, KVAR I SKUGGLANDET (SLP) |
| **Ulzak** | I Umnataks kropp, KVAR I SKUGGLANDET (SLP) |

### Zentris Status
- **Status:** FRI från Skugglandet, återförenad kropp + själ
- **Ringen:** INTE längre på Zentri - nu bunden till kniven
- **Försvagad:** Efter månaders separation, men levande
- **Spelas av:** Andreas (tillbaka!)

### Ringen & Urkhath
- **Ringen:** Bunden till meteoritjärnskniven (Umnatak är ankaret)
- **Thrakka:** Vaktar kniven i sin egen kropp
- **Urkhath:** Tillfälligt neutraliserad, vet att ringen flyttats, KOMMER TILLBAKA

### VinterGlöd
- **Status:** Fri från eden (bruten när Zentri återförenades)
- **Plats:** Stannade i Skugglandet (ensam)
- **Relation:** Hjälpte gruppen, men ingen stark relation byggdes

### Viktiga NPCs i Grensfortet
- **Arcadius:** Med gruppen, levande men tom
- **Xian-Li:** Sung-munk, finns i fortet. Christofers nya rollperson (Bok 2)

---

## NÄSTA SESSION: BOK 2 BÖRJAR

**Status:** ✅ Bok 1 avslutad - planering för Bok 2 behövs

### Vad händer nu?
- Gruppen återhämtar sig efter Skugglandet
- Månader har gått - vad har hänt i Mundana?
- Nästa mål: Förstöra ringen permanent
- Thrakka bär den farligaste artefakten i världen

### Ring-alternativ framåt
- ✅ **Genomfört:** Umnataks offer (permanent i kniven)
- ⏳ **Återstående:** Hitta sätt att förstöra ringen permanent
- 💀 **Hot:** Urkhath kommer att försöka återta ringen

---

## VIKTIGA FILER

### Master-filer
| Fil | Beskrivning |
|-----|-------------|
| `master/kampanjkrönika.md` | Kronologisk tidslinje (UPPDATERAD) |
| `master/character_reference.md` | Karaktärsfakta (KORRIGERAD) |
| `master/wiki_data.js` | Dashboard-databas |
| `master/masterplot.md` | Kampanjplot |

### Memory-filer (🆕)
| Fil | Beskrivning |
|-----|-------------|
| `~/.claude/memory/learnings.md` | **Global** - Lärdomar som gäller alla projekt |
| `.claude/memory/learnings.md` | **EON-specifik** - 15 kategorier lärdomar (expanderad 2026-01-22) |
| `~/.claude/hooks/session-start.js` | Auto-loader hook (Node.js) |
| `~/.claude/settings.json` | Hooks-konfiguration |

### Kontinuitetssystem (🆕 2026-01-22)
| Fil | Beskrivning |
|-----|-------------|
| `kontinuitet.html` | **Kontinuitets-dashboard** - Real-time status, poäng 0-100 |
| `.git/hooks/pre-commit` | **Pre-commit hook** - Automatisk validering före commit |
| `.claude/agents/eon-chronicler.md` | **Utökad** - Djup kontinuitetsvalidering (9-stegs audit) |

### Session-filer
| Fil | Beskrivning |
|-----|-------------|
| `sessioner/frostspiran_final.html` | **SPELAD** (2026-02-03, Bok 1 slut) |
| `guider/vinterglod_guide.html` | VinterGlöd SL-guide |
| `sessioner/arkiv/zentri-rescue/` | Tidigare sessionsplan |

### Fluff-filer (worldbuilding)
| Fil | Beskrivning |
|-----|-------------|
| `fluff/index.html` | Hub för alla fluff-sidor |
| `orter.html` | **123 örter & droger** - Komplett databas |
| `dashboard/örter eon.md` | Källdata för örter (markdown) |
| `fluff/mithera-fragment.html` | 24 fragment om Mithera & Skugglandet |
| `fluff/thrakka-sånger.html` | 8 sånger om Thrakka från olika kulturer |
| `fluff/kokbok.html` | 10 kokbara recept från kampanjens platser |
| `fluff/lera-sånger.html` | Sånger om Lera Skuggskeppare |
| `fluff/resedagbocker.html` | Skorda, Xian-Li, Margarets brev |
| `fluff/silvius-sangbok.html` | Silvius sista dikt |

---

## TIDIGARE SESSIONER (Bok 1)

### Session: Frostspiran Final - Zentris Befrielse (2026-02-03)
- ✅ VinterGlöd gav instruktioner (sång/resonans)
- ✅ Gordon sjöng och bröt kristallen
- ✅ Gråtonen bar själen till kroppen
- ✅ Återförening genomförd (Zentri + själ)
- ✅ Ritualen: Umnataks själ → kniven, ringen bunden till kniven
- ✅ Urkhath rasade när ringen flyttades
- ✅ VinterGlöds ed bruten (stannade i Skugglandet)
- ✅ Flykt genom portalen
- ✅ Tillbaka i Mundana (Grensfortet, högsommar, månader har gått)

### Session: In i Frostspiran
- Genom portalen (Arcadius tom efter trådbrottet)
- 2 iskristallkonstrukter besegrade
- Zentris kropp i sarkofagen
- Spiraltrappan uppåt
- Gråtonen sedd (kort möte)
- VinterGlöds hov (fruset när de kom)
- Samtal med VinterGlöd (Yelgotha INTE nämnd)
- Kristallrummet nått

### Session: Skugglandet/Titanen
- Arcadius tråd bruten
- Umnatak fängslad i kniven
- Ulzak i Umnataks kropp
- Thrakka spräckt skalle
- Colonisk portal till Frostspiran

---

## GIT STATUS

**Branch:** main
**Senaste commits:**
- `cc57467` - Komplett örter & droger-uppdatering: 123 örter totalt (2026-01-05)
- `e12c968` - Lägg till alla 86 örter till webbsidan (2026-01-05)
- `9fd4d78` - Lägg till 50 nya örter och interaktiv webbsida (2026-01-05)
- `3f3e748` - Lägg till Thrakkas sånger och kokbok som ny fluff (2026-01-04)

**🆕 Uncommitted changes (Bok 1 Avslutad):**
- `master/kampanjkrönika.md` - Ny session "Frostspiran Final" + Appendix uppdaterad
- `master/wiki_data.js` - Ulzak, VinterGlöd, Kapitel 10 uppdaterade (validerat ✅)
- `_index.md` - Status: Bok 1 avslutad
- `CURRENT_STATE.md` - Detta dokument (uppdaterat)
- `index.html` - Navigering fixad (alla knappar lika stora)

**Tidigare uncommitted (Kontinuitetssystem):**
- `.claude/memory/learnings.md` - 15 kategorier
- `kontinuitet.html` - Kontinuitets-dashboard
- `.git/hooks/pre-commit` - Pre-commit validering
- `.claude/agents/eon-chronicler.md` - Djup kontinuitetsvalidering
- `CLAUDE.md` - Memory-sektion tillagd (2026-01-06)
- `~/.claude/` - Global hooks och memory (ej i repo)

---

## KVARVARANDE ARBETE

### Bok 1 Avslutad ✅
- ✅ Session genomförd: "Frostspiran Final - Zentris Befrielse"
- ✅ Kampanjkrönika uppdaterad med ny session
- ✅ Wiki_data.js uppdaterad (Ulzak, VinterGlöd, Kapitel 10)
- ✅ _index.md uppdaterad
- ✅ CURRENT_STATE.md uppdaterad
- ✅ Index.html navigering fixad

### Dokumentation kvarstår
- ✅ `master/character_reference.md` uppdaterad (Zentri, Umnatak, Ulzak, Arcadius)
- ✅ `CLAUDE.md` korrigerad (alla kapitel FINNS!)
- [ ] Commit Bok 1-avslutning till Git
- ✅ **Alla kapitel-sidor FINNS redan:** Prolog + Kapitel 1-10 (BOK 1 KOMPLETT!)

### Bok 2 Planering
- [ ] Nästa session-planering (Bok 2 början)
- [ ] Vad har hänt i Mundana under månader?
- [ ] Gruppens nästa mål (förstöra ringen permanent)
- [ ] Urkhaths återkomst (när?)

### Fluff-expansion
- ✅ Mithera-fragment komplett (24 fragment)
- ✅ Thrakka-sånger skapad (8 sånger)
- ✅ Kokbok skapad (10 recept)
- ✅ Örter & Droger komplett (123 örter)
- ✅ Fluff-index uppdaterad
- [ ] Övriga fluff-förslag (se `master/fluff-förslag-analys.md` för idéer)

### Bildgenerering
- [ ] Midjourney-prompts för Frostspiran-scener
- [ ] Midjourney-prompts för nya fluff-sidor
- [ ] NPC-bilder för saknade (121 NPCs saknar bilder)

---

---

## HOOKS + MEMORY-SYSTEM (Nytt!)

### Hur det fungerar

**Vid session-start:**
1. SessionStart-hook körs automatiskt
2. Hook läser projekt-filer (_index.md, CLAUDE.md, CURRENT_STATE.md)
3. Hook läser global learnings.md
4. Hook läser EON-specifik learnings.md
5. Allt laddas automatiskt - inget manuellt "läs denna fil först"!

**Fördelar:**
- ✅ Konsistent context varje session
- ✅ Ingen glömda filer
- ✅ Globala + projekt-specifika lärdomar
- ✅ Dokumenterade best practices

**Baserat på:**
- Ogmios (Carl Heath's PAI-system) - analyserat och adapterat
- Hybrid-approach: Global hooks + projekt-specifik content
- Node.js (inte Bun) för Windows-kompatibilitet

---

*Senast uppdaterad: 2026-02-03*
*Status: BOK 1 AVSLUTAD - Zentri räddad från Skugglandet*
