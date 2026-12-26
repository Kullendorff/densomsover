# EON Kampanjwiki — Antigravity-instruktioner & Kompletterande Regler (`GEMINI.md`)

Denna fil kompletterar `AGENTS.md` (som trunkeras vid 24 KB-gränsen kring rad 620) och anpassar Claude-projektets agenter, skills och bygg-pipeline för **Google Antigravity**.

---

## 1. Hur Antigravity använder projektets Skills & Agenter

Projektet skapades ursprungligen för Claude Code (`.claude/agents/` och `.claude/skills/`). Samtliga skills och specialist-agenter finns nu speglade med korrekt YAML-frontmatter i `.agents/skills/` och `.agents/agents/`:

### A. Skills i `.agents/skills/` (laddas automatiskt av Antigravity)
När en uppgift matchar en skill (eller när instruktioner hänvisar till `Skill(skill="...")`), läs motsvarande `SKILL.md`/`Skill.md` med `read_file`:
- **Kampanj & Wiki:**
  - `eon-chronicler` (`.agents/skills/eon-chronicler/SKILL.md`) — Kampanjkrönikör & kontinuitetsvaktare (`master/kampanjkrönika.md`)
  - `eon-data-guardian` (`.agents/skills/eon-data-guardian/SKILL.md`) — Säker uppdatering av kampanjdata via `wiki/` + `bygg/`
  - `eon-doc-extractor` (`.agents/skills/eon-doc-extractor/SKILL.md`) — Extraherar NPCs, platser och händelser från `Eon SL/`
  - `eon-image-curator` (`.agents/skills/eon-image-curator/SKILL.md`) — Bildmatchning mot `kampanjwiki/assets/images/`
  - `eon-kapitel-writer` (`.agents/skills/eon-kapitel-writer/SKILL.md`) — Skriver narrativa HTML-kapitel i `kapitel/` (Abercrombie/Hobb-stil)
  - `eon-midjourney-prompter` (`.agents/skills/eon-midjourney-prompter/SKILL.md`) — Genererar Midjourney v6.1-prompts i `midjourney/`
  - `eon-npc-adder` (`.agents/skills/eon-npc-adder/Skill.md`) — Lägga till nya NPCs i `wiki/Personer/` + bygg-pipeline
- **EgetMaterial-workflow (`EgetMaterial/`):**
  - `eon-projekt-tracker` (`.agents/skills/eon-projekt-tracker/SKILL.md`) — Session-briefing och status-tracking (`STATUS.md`, `NOTES.md`)
  - `eon-material-fas1` (`.agents/skills/eon-material-fas1/Skill.md`) — Fas 1: Syfte & Koncept (skapar projektmapp med projektkod `EM-L/S/P/N/O/R`)
  - `eon-material-fas2-research` (`.agents/skills/eon-material-fas2-research/Skill.md`) — Fas 2: Research mot EON-källtexter/NotebookLM och kampanjdata
  - `eon-material-validering` (`.agents/skills/eon-material-validering/Skill.md`) — Fas 6: Wrapper-workflow för validering
  - `eon-material-validator` (`.agents/skills/eon-material-validator/SKILL.md`) — Faktagranskar `EgetMaterial/` mot krönika, `wiki/` och EON-kanon
  - `eon-parchment-design` (`.agents/skills/eon-parchment-design/Skill.md`) — Parchment-estetik för HTML-sidor i `EgetMaterial/`
- **Generella webb/design-skills:**
  - `frontend-design`, `landing-page-guide-v2`, `tailwind-css`, `brand-guidelines`, `web-artifacts-builder`

### B. Köra en specialist-agent som isolerad Subagent i Antigravity
När instruktionerna i `AGENTS.md` eller `CLAUDE.md` anger `Task(subagent_type="eon-...", prompt="...")` kan du i Antigravity antingen:
1. **Utföra uppgiften direkt** genom att läsa `.agents/skills/<agent-namn>/SKILL.md` och följa dess arbetsflöde, ELLER
2. **Starta en isolerad subagent** (t.ex. vid större batchar, djup research eller parallellt arbete):
   - Läs `.agents/agents/<agent-namn>.md`
   - Registrera subagenten med `define_subagent` (`Name: "<agent-namn>"`, `SystemPrompt: <innehållet i .md-filen>`, `EnableWriteTools: true`) eller använd inbyggda `self`/`research`
   - Starta den med `invoke_subagent` (`TypeName: "<agent-namn>"`, `Role: "..."`, `Prompt: "..."`)

### C. Lärdomar & Projektminne
- Läs `.agents/memory/learnings.md` (och `.claude/memory/learnings.md`) för dokumenterade lärdomar.
- Läs `CURRENT_STATE.md` för aktuell arkitektur och status efter de senaste migreringarna.

---

## 2. Aktuell Arkitektur & 3-stegs Bygg-pipeline (2026-09-06)

**`wiki/` är SINGLE SOURCE OF TRUTH** för alla NPCs (`wiki/Personer/`), platser (`wiki/Platser/`), fraktioner (`wiki/Fraktioner/`) och kapitel (`wiki/Kapitel/`).

- **Redigera ALDRIG genererade filer för hand:**
  - `master/wiki_data.js` och `fraktioner_data.js`
  - `register/npcer.html`, `register/platser.html`, `register/fraktioner.html`, `register/orter.html`
  - `data/npcer.json`, `data/platser.json`, `data/fraktioner.json`, `data/orter.json`
  - De genererade blocken i `index.html` (`<!-- GENERATED:COUNTERS:START/END -->`, `<!-- GENERATED:CHAPTER-CARDS:START/END -->`, `<!-- GENERATED:GEO-TREE:START/END -->`)
- **Efter varje ändring i `wiki/`, kör alla 3 bygg-skript i denna ordning:**
  ```bash
  node bygg/bygg-wiki-data.js
  node bygg/bygg-sidor.js
  node bygg/bygg-index.js
  ```
  *(En pre-commit-hook i `.git/hooks/pre-commit` kör `--check` på alla tre och blockerar commits om någon genererad fil är osynkad med `wiki/`.)*

---

## 3. Fortsättning från `AGENTS.md` (Delen efter 24 KB-gränsen, rad 620–1081)

### `eon-kapitel-writer` (fortsättning)
- **Stil:**
  - **Joe Abercrombie (40%):** Cynisk ton, rå realism, direkt action, mörk humor
  - **Robin Hobb (40%):** Emotionell introspektiv, långsamma konsekvenser, rika relationer
  - **Fokus (20%):** Moraliska gråzoner, personliga kostnader, atmosfär
- **KRITISK REGEL:**
  - **100% baserad på `master/kampanjkrönika.md`** (master source of truth)
  - ALDRIG avvika från krönikan eller uppfinna händelser
  - Vid konflikt: krönikan har alltid rätt
  - Markera luckor: `[BEHÖVER BEKRÄFTELSE från Johan: fråga]`
- **Status:** Alla kapitel för Bok 1 finns (`kapitel/prolog-tirakgraven.html` + `kapitel-1` till `kapitel-10-skugglandet.html`).

### `eon-midjourney-prompter`
- **Fil:** `.agents/agents/eon-midjourney-prompter.md` / `.agents/skills/eon-midjourney-prompter/SKILL.md`
- **Syfte:** Generera Midjourney v6.1-prompts för kapitel, platser, NPC-porträtt och nyckelscener.
- **Regional estetik:**
  - **Cermira/Mithera:** Nordisk/slavisk (skog, dimma, snö, kalla färger)
  - **Muhad:** Arabisk/persisk (öken, vit sten, gyllene kupoler, varma färger)
  - **Jargien:** Imperial (städer, militär, ordning, grå/röda toner)
  - **Skugglandet:** Demoniskt (förvrängd verklighet, Lovecraftian horror)

---

## 4. Kampanjdata (Snabbreferens)

### Spelarkaraktärer (6 st)
1. **Gordon Nahrzezia** — Cirefalier, Legosoldat, ~30 år (Spelare: Calle)
2. **Thrakka "Järnhanden"** — Tirak, f.d. Gladiator/Livvakt (Spelare: Andreas)
3. **Umnatak** — Auser, Spejare/Schaman (Spelare: Christofer)
4. **Kazrik klan Ghor** — Dvärg, Författare "Den resande" (Spelare: Jonas)
5. **Corvus Askhar** — Människa, f.d. Kommendör Arvorns Hammare, 31 år (Spelare: Daniel)
6. **Zentri Bredarsson** — Asharier, Köpmansson/Krigarmagiker, försvunnen i Skugglandet (f.d. Spelare: Andreas)

### Kampanjstruktur
- **Namn:** "Gravens Arv"
- **Nuvarande plats:** Kapitel 10 — Skugglandet
- **Huvudantagonist:** Demonen Urkhath (hela kampanjen)
- **Aktuell antagonist:** Lord VinterGlöd (håller Zentri fången)
- **Kapitel (Bok 1):**
  - Prolog: Tirakgraven (Gränstrakterna Cermira/Mithera)
  - Kapitel 1: Jakten (Cermiras skogar → Grensfortet)
  - Kapitel 2: Muhad (Jarla → Jen)
  - Kapitel 3: Tarkas (Kust/öken)
  - Kapitel 4: Jargien (Kejsardömet)
  - Kapitel 5: Vargnäset (Första besöket)
  - Kapitel 6: Vitterdal (Återkomst)
  - Kapitel 7: Vargnäset igen (Ockuperat)
  - Kapitel 8: Evakueringen (Flykt genom Drunok)
  - Kapitel 9: Mithera (Skogen)
  - Kapitel 10: Skugglandet (Förvrängd verklighet)

### Viktiga Fraktioner
1. **Arvorns Hammare** — Fiende (jagar gruppen, anti-magi-fanatiker)
2. **Zorian-orden / Systrarna** — Komplex relation (jagar demonkorruption, osäker allierad)
3. **Sanari-alverna** — Potentiell allierad (har bindningsföremål)
4. **Dvärgarna (Klan Drezin)** — Potentiell allierad (demonkunskap)
5. **Vitterdals hov** — Allierad (Hagge, Lady Soffia)
6. **Stålsvärds Kavalerister** — Bakgrund (f.d. arbetsgivare)

### Kritiska Kontinuitets- & Geografifakta (KÄNDA MISSTAG ATT UNDVIKA)
- **Jarla** ligger i **norra Asharien, vid gränsen mot Cermira, vid Raunfloden** (gränsfloden mellan de två regionerna) — INTE i eller vid Vitterdal. Förväxla aldrig.
- **Vitterdal** är ett **baroni** i Cermira — förväxla inte baroniet med en stad.
- **Talarra** är Hagges **äldre bror** (som anklagade honom på falska grunder och förvisade honom, och dog före Hagges återkomst) — INTE hans son eller far.
- **Vargnäset-flyktingarna:** **41** överlevde attacken/belägringen på byn; **37** överlevde hela flykten till Grensfortet (3 dog under marschen, 1 under revolten på Månljuset). Använd 41 för antalet direkt efter attacken, 37 för slutresultatet efter evakueringen.

---

## 5. Kampanjreferenser & EON-kanon

### Damarien — Politiskt & Militärt Läge
- **Fil:** `master/damarien-politiska-läget.md`
- **Innehåll:** Storfurste Thamas Vitfjäders regim, **KRITISK HEMLIGHET:** Drottning Ariandra ÄR en inkarnation av Xinu och kontrollerar en hemlig vandöd-armé, Xinukultens planer, ruinerna under Helm.
- **Relevans:** Gordons bror Ethan har tagit värvning med Bronshjälmarna i Damarien; kopplingar till cirefalier, Arvorns Hammare, lamior och vandöda.

### EON Regelbok & Världsbeskrivning (NotebookLM + Lokala Källtexter)
- **NotebookLM-resurs:** `https://notebooklm.google.com/notebook/6633c085-c455-46a7-bcf2-6267a249a622` (`eon-komplett-regelbok-och-v-rl`)
- **Lokala källtexter i repot (använd direkt med grep/read_file!):**
  - `Eon SL/hemsidan/source_pdfs/extracted_text/*.txt` (extraherade EON-moduler och regelböcker)
  - `Eon SL/*.md` (kampanjens regionala och äventyrsspecifika källdokument)
  - `master/kampanjkrönika.md` och `master/character_reference.md`
- **Prioriteringsordning vid faktagranskning:**
  1. `master/kampanjkrönika.md` (HÖGST PRIORITET — vår spelade kampanj har alltid företräde)
  2. `wiki/` (och genererad `master/wiki_data.js`)
  3. Officiell EON-kanon (lokala källtexter / NotebookLM)

---

## 6. `EgetMaterial/` och Encoding-regler

- **`EgetMaterial/`:** Innehåller egenproducerat kampanjmaterial (länder, städer, platser, NPCs, organisationer, regioner/baronier som Vitterdal EM-R001) med 7-fas-arbetsflöde. Se `EgetMaterial/AGENTS.md` och `EgetMaterial/CLAUDE.md` för fullständig dokumentation.
- **UTF-8 utan BOM:** Alla filer i projektet MÅSTE läsas och skrivas i UTF-8 utan BOM så att svenska tecken (`å`, `ä`, `ö`) aldrig korrumperas.
