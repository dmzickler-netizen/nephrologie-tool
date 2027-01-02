# CLAUDE.md — Klinische Entscheidungstools

## Was dieses Projekt ist

Zwei klinische Entscheidungstools für den Stationsalltag. Zielgruppe: Stationsärzte, die schnell eGFR-adjustierte Dosierungsempfehlungen, Risikoscores und klinische Algorithmen am Bett brauchen.

**Deployment:** GitHub Pages — `https://dmzickler-netizen.github.io/nephrologie-tool/`
**Repository:** `https://github.com/dmzickler-netizen/nephrologie-tool.git`
**Autor:** KSchlieps / Dzickler

Alle Berechnungen laufen clientseitig — kein Backend, kein Build-Schritt, kein Framework. Die Dateien können direkt im Browser geöffnet werden.

---

## Technologie-Stack

- **Reines HTML5 / CSS3 / Vanilla JavaScript** — keine Abhängigkeiten, kein npm
- **Keine Build-Pipeline** — direktes Bearbeiten der `.html`-Dateien, dann commit + push
- **Kein Framework** (kein React, Vue, jQuery)
- **Lokale Entwicklung:** `python3 -m http.server 8080` im Projektverzeichnis, dann `http://localhost:8080`
- **Deployment:** GitHub Pages, automatisch aus `main`-Branch nach `git push`

---

## Projektstruktur

```
/Users/dzickler/Dropbox/Claude/
│
├── index.html              ← HAUPTDATEI 1 — Nephrologie/Kardiologie, 9 Tabs (~530 KB)
├── crit-care.html          ← HAUPTDATEI 2 — Intensivmedizin, eigene Tabs (rot/crimson)
├── pd.html                 ← PD-Tool (Peritonealdialyse), eigenständig, Petrol #00796b
│
├── lae.html                ← Standalone LAE-Tool (Altbestand, aufgegangen in crit-care.html)
├── ckd-staging.html        ← Standalone CKD-Staging (Altbestand)
├── antikoag.html           ← Standalone Antikoagulations-Tool (Altbestand, ersetzt durch Tab in index.html)
│
├── ckd-app/
│   └── index.html          ← Ältere CKD-App (standalone, weitgehend in index.html aufgegangen)
│
├── lipid-tool/
│   └── index.html          ← Älterer standalone Lipid-Assistent
│
├── CLAUDE.md               ← Diese Datei
│
├── AKI/                    ← Referenz-PDFs: Akutes Nierenversagen
├── VHFli/                  ← Referenz-PDFs: Vorhofflimmern
├── Lipide/                 ← Referenz-PDFs: Lipidtherapie
├── LuAE/                   ← Referenz-PDFs: Lungenarterienembolie
├── Thromboagg und AK/      ← Referenz-PDFs: Antiaggregation & Antikoagulation
├── GI-Eisen-Pleura/        ← Quellen GI-Blutung, iFOBT, Eisen, Pleura + Werte.md (in .gitignore, nie hochladen)
├── Herzinsuffizienz/       ← ESC 2026 + Anhang, NVL 2023 + Werte.md (in .gitignore, nie hochladen)
├── PD/                     ← Referenz-PDFs Peritonealdialyse + Werte.md (in .gitignore, nie hochladen)
│
└── KDIGO-*.pdf, Plan 2-*.pdf, *.pdf   ← Leitlinien direkt im Root
```

**Zwei aktive Hauptdateien:**
- `index.html` — Nephrologie/Kardiologie (blaues Theme, 9 Tabs)
- `crit-care.html` — Intensivmedizin (rotes/crimson Theme, eigene Tabs)

---

## Tool 1: index.html — Nephrologie & Kardiologie

### Die 9 Tabs

| data-tab | Div-ID | Emoji | Inhalt |
|---|---|---|---|
| `ckd` | `tab-ckd` | 🫘 | CKD-Staging, eGFR-Berechnung (CKD-EPI 2021), KDIGO Risikomatrix, Medikamenten-Dosisrechner, Elektrolyt-Grenzwerte, Arztbrief-Textbausteine |
| `mbd` | `tab-mbd` | 🩸 | Anämie bei CKD, Calcium-Phosphat-Stoffwechsel, MBD |
| `lipid` | `tab-lipid` | 💊 | 5-Schritt-Wizard: Lipidtherapie nach ACC/AHA 2026 |
| `diabetes` | `tab-diabetes` | 🩺 | Diabetes-Management bei CKD nach KDIGO 2022/2026 |
| `htn` | `tab-htn` | ❤️‍🩹 | Hypertonie bei CKD, KDIGO 2021 BP Guideline |
| `hi` | `tab-hi` | 💔 | Herzinsuffizienz nach ESC 2026: Einteilung, vier Säulen, HFpEF, Zusatzmedikamente, Geräte |
| `vhf` | `tab-vhf` | 💜 | Vorhofflimmern: CHA₂DS₂-VASc, HAS-BLED, Therapieempfehlung |
| `tah` | `tab-tah` | 🔴 | Antiaggregation: KHK, Stent, ACS, Stroke, pAVK |
| `antikoag` | `tab-antikoag` | 💉 | NMH/UFH Antikoagulation: Prophylaxe, Therapie, UFH-Perfusor, HIT II |
| `aki` | `tab-aki` | 🚨 | AKI-Staging, Ätiologie, Management |
| `ckm` | `tab-ckm` | 🫀 | CKM-Syndrom: Stadien 0–4, PREVENT-Rechner, nierenprotektive Therapiekaskade, Screening-Intervalle |
| `gib` | `tab-gib` | 🩸 | GI-Blutung (akut, Oakland-Score, Blutverdünner), iFOBT und Eisenmangel |
| `pleura` | `tab-pleura` | 🫁 | Pleurapunktion: Empyem/Infektion, Light-Kriterien, Chylothorax, Vorbereitung, Ursachen |
| `cvrisk` | `tab-cvrisk` | 📈 | KV-Risiko bei CKD: KDIGO-/ESC-Kategorien, PREVENT, Score-Vergleich, Biomarker, Bildgebung |

> ⚠️ **Diese Tabelle ist unvollständig.** `index.html` enthält tatsächlich **23 Tabs** (Stand 12/2026).
> Nicht dokumentiert sind u.a.: `sd` (Schilddrüse), `gicht`, `tma` (TTP/HUS/HELLP),
> `gn` (Glomerulonephritis), `ns` (Nephrotisches Syndrom), `elektrolyte`, `abx`, `hwi`, `medcheck`.

### CKM-Tab — Detail

**Quelle:** 2026 AHA/ACC/ADA/ASN CKM Guideline (Ndumele CE et al., *JACC* 2026;87(22S):e1889–e2007;
*Circulation* doi:10.1161/CIR.0000000000001453). Verifiziert über den offiziellen AHA-Foliensatz —
der Volltext ist paywalled.

**Bewusste Designentscheidung:** Die CKM-Leitlinie enthält **keinen eigenen Blutdruck-Zielwert und
keine eigene Statin-Schwelle** — sie verweist auf die Hypertonie- (2025) und Dyslipidämie-Leitlinie (2026).
Der Tab bildet das ab und verlinkt per `switchToolTab()` auf den HTN- und Lipid-Tab, statt eigene
Zielwerte zu nennen. **So entstehen keine Widersprüche zu den bestehenden Tabs — das bitte beibehalten.**

**PREVENT-Gleichungen** (Khan SS et al., *Circulation* 2024;149:430–449) sind vollständig implementiert
(Basismodelle, 10 + 30 Jahre, Total CVD / ASCVD / HF). Koeffizienten programmatisch aus dem R-Paket
`preventr` (MIT) extrahiert, validiert gegen Supplement-Tabelle S25 — max. Abweichung 0,044 Prozentpunkte.
**BMI geht ausschließlich in die HF-Modelle ein**, in ASCVD/Total-CVD ist der Koeffizient exakt 0.
Der Männerpfad hat keinen publizierten Ankerwert und sollte einmal gegen den AHA-Rechner geprüft werden.

### KV-Risiko-Tab (`cvrisk`) — Detail

**Quelle:** Correa S, Cunningham JW, Mc Causland FR. *Atherosclerotic Cardiovascular Disease in CKD:
Contemporary Insights into Pathogenesis, Diagnosis, and Management.* Clin J Am Soc Nephrol 2026,
doi:10.2215/CJN.0000001199 (Tabellen 1–3).

**Sub-Tabs:** Rechner / Score-Vergleich / Biomarker / Bildgebung / Info & Quellen

**Wichtig — keine zweite PREVENT-Kopie.** Der Tab nutzt die im CKM-Tab geprüfte Implementierung
über `window.preventCalc` und `window.kdigoRiskCat`, die am Ende des CKM-IIFE exponiert werden.
**Beim Ändern der PREVENT-Koeffizienten also nur den CKM-Block anfassen.** Das erweiterte
PREVENT-Modell (uACR, HbA1c) ist nicht implementiert; uACR geht ausschließlich in die
kategoriale KDIGO-/ESC-Einstufung ein.

**Bewusste Designentscheidung (wie beim CKM-Tab):** Der Tab nennt keine eigenen LDL-Zielwerte und
keine eigenen Blutdruckziele, sondern verlinkt per `switchToolTab()` auf den Lipid-, HTN- und
CKM-Tab. Einzige Ausnahme ist die KDIGO-2024-Statinregel, die ausdrücklich als Leitliniendivergenz
zu ACC/AHA („fire and forget“ vs. zielwertorientiert) ausgewiesen ist.

**Logik der Ergebnisausgabe (Reihenfolge ist Absicht):**
1. Manifeste ASCVD → Sekundärprävention, Primärpräventions-Score wird gar nicht erst gerechnet
2. Kategoriale KDIGO-/ESC-Einstufung (eGFR < 30 oder uACR ≥ 300 → sehr hoch; eGFR 30–59 → hoch)
3. PREVENT 10 / 30 Jahre mit Schwellen nach ACC/AHA 2026 (<3 / 3–5 / 5–10 / ≥10 %)
4. Warnboxen: nicht validiert bei G4–G5/Dialyse; Albuminurie nicht im Basismodell
5. Cross-Links in Lipid-, HTN- und CKM-Tab

**Reihenfolge in der Navigationsleiste:**
CKD → Anämie/Ca-P → Lipid → Diabetes → Hypertonie → VHF → Antiaggregation → Antikoagulation → AKI

### JavaScript-Architektur (index.html)

#### Tab-Switching

```javascript
function switchToolTab(tabName) { ... }   // global, Zeile ~5698
```

Setzt alle Tab-Divs auf `display:none`, aktiviert den gewählten. Ruft beim Öffnen `window.XxxAutoImport()` auf, um Patientendaten (Gewicht, eGFR, Alter) aus anderen Tabs zu übernehmen.

#### IIFE-Muster (jedes Tool isoliert)

Jedes Tool-Modul ist in einem IIFE (`(function(){ 'use strict'; ... })()`) gekapselt. Kein globaler Namespace-Konflikt. Benötigte Funktionen werden explizit als `window.xyz = function()` exponiert.

```javascript
(function(){
  'use strict';
  // private Variablen und Hilfsfunktionen
  window.akCalcProphylaxe = function() { ... };  // exponiert für onclick
  window.akAutoImport = function() { ... };       // exponiert für switchToolTab
})();
```

#### Auto-Import-Muster

Wenn ein Tab geöffnet wird, wird `akAutoImport()` (oder `diabAutoImport()` etc.) aufgerufen und liest Werte aus anderen Tabs:

```javascript
var ckdW = document.getElementById('weight');       // aus CKD-Tab
var ckdEgfr = document.getElementById('egfr-result-val');
```

### CSS-Architektur (index.html)

#### Tool-spezifische CSS-Präfixe

| Präfix | Tool |
|---|---|
| `diab-` | Diabetes (und als Basis für TAH/HTN wiederverwendet) |
| `ak-` | Antikoagulation (gescopert in `#tab-antikoag`) |
| `tah-` | Antiaggregation |
| `vhf-` | Vorhofflimmern |
| `aki-` | AKI |
| `htn-` | Hypertonie |
| `mbd-` | Anämie / MBD |

**Wichtig:** Das Antikoagulations-CSS steht innerhalb des `<div id="tab-antikoag">` in einem `<style>`-Block, gescopert mit `#tab-antikoag .ak-*`. Alle anderen Tool-CSS stehen im `<head>`.

### Wie man einen neuen Tab in index.html hinzufügt

**Checkliste — 4 Stellen anpassen:**

```html
<!-- 1. CSS im <head> -->
#tab-xyz { display: none; }

<!-- 2. Nav-Button (in .nav-tabs-bar) -->
<button class="nav-tab-btn" data-tab="xyz" onclick="switchToolTab('xyz')">🔴 Name</button>

<!-- 3. Tab-Content (nach dem letzten Tab-Div) -->
<div id="tab-xyz">
  <style> /* scoped CSS mit xyz- Präfix */ </style>
  <div class="diab-container">
    <!-- Inhalt -->
  </div>
  <script>(function(){ 'use strict'; window.xyzAutoImport=function(){...}; })();</script>
</div><!-- end tab-xyz -->

<!-- 4. switchToolTab() Funktion -->
document.getElementById('tab-xyz').style.display = tabName === 'xyz' ? 'block' : 'none';
if (tabName === 'xyz' && window.xyzAutoImport) { window.xyzAutoImport(); }
```

### Antikoagulations-Tab — Detail

**Sub-Tabs:** Prophylaxe / Therapie NMH / UFH-Perfusor / HIT II / Info
**Datenquelle:** Plan 2 – Version 18.2 (09/2024, KSchlieps)

**Funktionen (alle exponiert als window.ak*):**
- `akSelectPInd(i)` — Prophylaxe-Indikation auswählen
- `akCalcProphylaxe()` — Prophylaxe-Empfehlung berechnen
- `akCalcTherapie()` — NMH-Therapiedosis berechnen (Fragmin + Clexane)
- `akCalcUFH()` — UFH-Perfusor-Dosierung + s.c.-Schema
- `akCalcHIT()` — HIT-II-Empfehlung + Argatra-Rechner
- `akAutoImport()` — wird von `switchToolTab('antikoag')` aufgerufen

### ABx-Tab (`abx`) — Detail

- **`abxData` steht zeichengleich in `index.html` und `crit-care.html`.** Änderungen immer in beiden Dateien machen und prüfen, dass die Blöcke identisch bleiben.
- **PD-Zeilen:** i.p. Dosen bei PD-Peritonitis nach ISPD 2022 (Li PK et al., *Perit Dial Int* 2022;42(2)), Tabelle 5, S. 124. i.p. Dosen werden ab Etappe 2 nur noch in `pd.html` gepflegt (siehe Tool 3).
- **`abxAutoImport()` (nur `index.html`):** `dialysis_status` hat Vorrang vor der eGFR (`peritoneal` → `PD`, `haemodialysis` → `HD`). Manuelle Auswahl bleibt möglich, bis der Tab neu geöffnet oder der CKD-Tab geändert wird.

### GI-Blutung/iFOBT (`gib`) und Pleurapunktion (`pleura`) — Detail

Nur für Erwachsene. Quellen-PDFs und geprüfte Werte liegen lokal in `GI-Eisen-Pleura/` (`Werte.md`, in `.gitignore`, **nie hochladen**).

- **Gemeinsame Bausteine:** CSS `gp-*` steht im `<style>` von `#tab-gib` und gilt auch für `#tab-pleura`. `window.gpUtil` (Hilfsfunktionen), `window.gpShow(tab, id, btn)` (Unterreiter), `window.gpReset()` (für `clearAllTabs()`) stehen im IIFE von `#tab-gib`; `#tab-pleura` muss danach geladen werden.
- **Berechnung:** `gibCalc()` und `pleuraCalc()` rechnen alles neu, dazu `gibAutoImport()` und `pleuraAutoImport()` (beide auch in `ckdPushLive`). `gib-age`, `gib-hb`, `gib-fer`, `gib-tsat` hängen in `NUMERIC_GROUPS`, `gib-sex-m/f` in `SEX_GROUPS`. Blutdruck und Puls werden bewusst nicht übernommen (Akutwerte). Ein Dialysestatus im CKD-Tab setzt `pleura-hd` bzw. `pleura-pd`.
- **Herkunftsmarken:** `<span class="gp-src gp-s-X">`, X = D (DGVS S2k 12/2025), K (S3 KRK 3.2), G (G-BA), O (Onkopedia), N (KDIGO 2026), B (BTS bzw. im GI-Tab BSG), S (Studie). Jeder Wert braucht Jahr, Seite und Grad.
- **Oakland-Score:** Objekt `OAK` nach Oakland 2020, Tab. 1. Testfälle: 72 J., Mann, Hb 8,2, RR 95, Puls 112, Voraufnahme und Blut rektal ja → 29; 39 J., Frau, Hb 13, RR 130, Puls 69, beides nein → 6.
- **Bewusst nicht enthalten:** Glasgow-Blatchford-Punktetabelle (steht nur im nicht gelesenen Supplement; nur Kriterien für 0–1 Punkt, S. 24) und Dosen der Gegenmittel (Edoxaban-Angabe in Tab. 7, S. 50 unplausibel). Desmopressin, heparinfreie Dialyse und Transfusionsgrenzen bei Dialyse: „in der Leitlinie nicht angegeben“.
- **Pleura, Reihenfolge ist Absicht:** eitrig → drainieren; pH ≤ 7,2 → drainieren; > 7,2 bis < 7,4 → LDH (Text > 900, Entscheidungspfad ≥ 900; umgesetzt ab 900 mit Hinweis); ≥ 7,4 → keine sofortige Drainage. Ohne pH ersatzweise Glukose < 3,3 mmol/l, keine stille Umrechnung aus mg/dl. „Transsudat“ nur, wenn alle drei Light-Kriterien geprüft sind.
- **Abgrenzung:** Leck bei Peritonealdialyse bleibt in `pd.html#troubleshooting` (`pleura()`), hier nur Link. Eisentherapie rechnet weiter der Tab `mbd`.
- **Widersprüche zwischen Quellen** stehen in lila Kästen (`gp-conf`) und werden nicht gemittelt.

### Herzinsuffizienz-Tab (`hi`) — Detail

**Quelle:** ESC 2026 (Køber L, Adamo M et al., *Eur Heart J* 2026;47:5346–5457) mit Anhang („Suppl. S.“). Ersetzt ESC 2021/2023. PDFs und geprüfte Werte liegen lokal in `Herzinsuffizienz/` (`Werte.md`, in `.gitignore`, **nie hochladen**).

- **HFmrEF ist abgeschafft, nicht wieder einführen:** HFrEF = LVEF < 50 %, HFpEF = LVEF ≥ 50 % und früher nie < 50 %. Das gilt auch für die Radios `diab-hf-type`, `htn-hf-type` und die Checkboxen `vhf-hfref`/`vhf-hfpef`. Nur die Texterkennung im CKD-Tab kennt `hfmref` noch, damit alte Arztbriefe als Herzinsuffizienz erkannt werden.
- **`classify(lvef)`** liefert `hfref`, `hfpef` oder `gebessert` (LVEF ≥ 50 % und Radio `hi-lvef-frueher` = `ja`). `gebessert` heißt: Therapie fortsetzen (I C), keine HFpEF.
- **Grenzen je Säule** stehen in `hiCalcGDMT()`; ACE-Hemmer/Sartan und ARNI unterscheiden sich (Kalium > 5,5: stoppen bzw. halbieren; RR < 90: Vorsicht bzw. kontraindiziert).
- **NT-proBNP:** ambulant 125/250/500, akut < 300 Ausschluss und > 450/900/1800; Altersgrenzen < 50, 50–74, ≥ 75.
- **Eisenmangel:** nur TSAT < 20 %, Ferritin zählt nicht mehr. Eisen i.v. nur bei HFrEF empfohlen.
- **In der Leitlinie nicht angegeben:** Eisendosis (1000/1500 mg ist alte Tool-Angabe ohne geprüfte Quelle), Zielherzfrequenz, SGLT2-Inhibitor an der Dialyse, Dosis Semaglutid/Tirzepatid.
- **Widersprüche** stehen im Unterreiter „Quellen“: NVL 2023 (führt HFmrEF weiter), Finerenon bei LVEF 40–49 % (ESC gegen KDIGO 2026), eGFR-Grenze zum Absetzen, Kalium vor MRA, Ivabradin. Nicht mitteln.
- **Vorhofflimmern:** Bei HFrEF mit eingetragener LVEF > 40 % zeigt der Tab die Ablation nur als „erwägen“ (ESC 2026, IIa C). LVEF < 50 % ohne HFrEF-Häkchen löst einen Hinweis aus.
- **`clearAllTabs()`** leert den ganzen Tab, sonst bliebe die frühere LVEF beim nächsten Patienten stehen.
- **US-Leitlinie:** neue Fassung laut ACC erst Ende 2027. Dann neu abgleichen.

### Glomerulonephritis-Tab (`gn`): IgAN und Lupus — Detail

- **Marken:** `gn-src gn-s-k` (KDIGO), `gn-src gn-s-s` (S3 2025), `gn-na` (nicht angegeben), `gn-conf` (Widerspruch). Jeder Wert mit Nummer, Seite und Grad; Practice Points haben keinen Grad.
- **Seiten:** Lupus 2024: PDF-Seite = S-Seite + 1. IgAN 2025: PDF-Seite = S-Seite. S3: Kapitelseiten (z. B. „S. 3-3“).
- **IgAN:** Behandlung ab 0,5 g/d, beide Säulen gleichzeitig. Die frühere Stufe „erst 3–6 Monate supportiv“ und die Grenze > 1 g/d nicht wieder einführen. Steroide nur reduziert dosiert und nur ohne Nefecon (KDIGO); S3 sieht sie nach Nefecon.
- **Lupus:** Voclosporin nur bei eGFR > 45 (Abb. 5, S30). Der Empfehlungstext (S17) druckt „≤ 45“, steht als Widerspruch im Tool. Belimumab-Startdosen alle 2 Wochen, nicht wöchentlich.
- **Sparsentan:** EU-Zulassung nur IgAN (Fachinformation, Stand 12/2025), FSGS nur USA (04/2026, ohne nephrotisches Syndrom, Zieldosis 800 mg bei > 50 kg). EU-Status bei Gelegenheit neu prüfen. Marke `gn-src gn-s-f`.
- **Gleiche Angaben auch im CKD-Tab:** `recAdd('krankheit', '[IgA-N] …')`, `'[Lupus] …'` und `buildTherapyPanel()` immer mit ändern.

### Wichtige Element-IDs (für Auto-Import aus CKD-Tab)

| ID | Inhalt |
|---|---|
| `weight` | Körpergewicht (kg) |
| `age` | Alter (Jahre) |
| `egfr-result-val` | Berechneter eGFR-Wert (Text) |
| `sex` | Geschlecht (radio: `male`/`female`) |
| `dialysis_status` | Dialysestatus (`praedialysis`/`haemodialysis`/`peritoneal`) |

---

## Tool 2: crit-care.html — Intensivmedizin

### Übersicht

Eigenständiges Tool (keine Verbindung zu index.html). **Rotes/Crimson-Farbschema** (`#b71c1c`). Gleiche Vanilla-JS-Architektur, aber eigenes Tab-Switching-System.

**Aktuell ein Tool aktiv:** 🫁 Lungenarterienembolie (LAE)
**Geplant (auskommentiert):** Sepsis, ARDS

### Tab-Switching (crit-care.html)

```javascript
window.switchTool = function(name) {
  document.querySelectorAll('.nav-tab-btn').forEach(function(b){ b.classList.remove('active'); });
  document.querySelector('.nav-tab-btn[data-tool="'+name+'"]').classList.add('active');
  document.getElementById('tool-lae').style.display = name === 'lae' ? 'block' : 'none';
  // weitere tools: name === 'sepsis' etc.
};
```

Nav-Buttons verwenden `data-tool` (nicht `data-tab` wie in index.html).

### LAE-Tool (crit-care.html)

**Tool-Container-ID:** `tool-lae`
**Sub-Tabs:** 🔍 Diagnose / 📊 Risiko / 💊 Therapie / 🔄 Nachsorge

**Sub-Tab-Switching:**
```javascript
window.laeShowTab = function(id, btn) {
  document.querySelectorAll('.lae-tab').forEach(function(t){ t.classList.remove('active'); });
  document.querySelectorAll('.lae-tab-btn').forEach(function(b){ b.classList.remove('active'); });
  document.getElementById('lae-' + id).classList.add('active');
  btn.classList.add('active');
};
```

**CSS-Präfix:** `lae-` (z.B. `lae-card`, `lae-tab`, `lae-check`, `lae-result`, `lae-r-low/mid/high`)

**JS-Funktionen (alle als `window.lae*` exponiert):**
- `laeShowTab(id, btn)` — Sub-Tab wechseln
- `laeCalcWells()` — Wells-Score für LAE
- `laeCalcPERC()` — PERC-Regel
- `laeCalcDDimer()` — D-Dimer-Schwellenwert-Berechnung
- `laeCalcSPESI()` — sPESI-Score
- `laeCalcRisk()` — ESC-Risikoklassifikation
- `laeCalcHIT()` — 4T-Score (HIT)
- `laeCalcCTEPH()` — CTEPH-Nachsorgerisiko
- `laeCalcBLEED()` — Blutungsrisiko
- `laeCalcNMH()` — Antikoagulationsdosis (NMH/DOAC)
- `laeCalcHESTIA()` — HESTIA-Kriterien (ambulante Therapie)
- `laeHaemoChange()` — Hämodynamik-Auswahl
- `laeRenderScoreForm()` — Score-Formular neu rendern
- `laeToggleAcc(id)` — Accordion ein-/ausklappen

### Wie man ein neues Tool in crit-care.html hinzufügt

```html
<!-- 1. Nav-Button -->
<button class="nav-tab-btn" data-tool="sepsis" onclick="switchTool('sepsis')">🔴 Sepsis</button>

<!-- 2. Tool-Container -->
<div id="tool-sepsis" style="display:none;">
  <style> /* scoped CSS mit sepsis- Präfix */ </style>
  <!-- Inhalt -->
  <script>(function(){ 'use strict'; /* JS mit sepsis* Präfix */ })();</script>
</div>

<!-- 3. switchTool() erweitern -->
document.getElementById('tool-sepsis').style.display = name === 'sepsis' ? 'block' : 'none';
```

---

## Tool 3: pd.html — Peritonealdialyse

Eigenständiges Tool, nur für Erwachsene. Farbe Petrol `#00796b`, CSS- und ID-Präfix `pd-`, zuerst für 390 px gestaltet. Reines HTML/CSS/JS, ein IIFE, Auto-Berechnung bei jeder Eingabe.

- **Tabs per Anker:** `pd.html#katheter`, `#andialyse`, `#peritonitis`, `#pet`, `#regime`, `#troubleshooting`, `#quellen`. Ohne Anker öffnet sich `#peritonitis`. Navigation über `<a class="pd-tab" data-tab="…">`, Panels `pd-tab-<name>`, Umschalten über `hashchange`.
- **Stand:** Peritonitis fertig (Etappe 2), Katheteranlage und Andialyse fertig (Etappe 3), PET sowie Regime und Dosis fertig (Etappe 4), Troubleshooting fertig (Etappe 5).
- **Patientenleiste:** `pd-gewicht`, `pd-groesse`, `pd-alter`, `pd-geschlecht` (m/w), `pd-urin`, `pd-verfahren` (CAPD/APD), `pd-beutel`. Warnung bei Gewicht < 30 oder > 200 kg und Beutel > 3 l. Nichts wird gespeichert, nichts in die Adresse geschrieben, `autocomplete="off"`.
- **Übergabe aus index.html:** `window.pdHandover()` schreibt `{gewicht, groesse, alter, geschlecht:'m'|'w'}` in `sessionStorage['pd-uebergabe']`. `pd.html` liest den Schlüssel einmal, löscht ihn sofort und füllt nur leere Felder. Das Tool funktioniert auch ohne Übergabe.
- **Links auf pd.html:** Kopf von `index.html` („💧 PD-Tool“), CKD-Tab (`#ckd-pd-link`, nur sichtbar bei `dialysis_status === 'peritoneal'`, gesteuert über `window.pdLinkAutoImport`, das auch in `ckdPushLive` hängt), Feature-Karte auf `nephro-tool-landing.html`.
- **Dosisrechner:** Array `AB` = ISPD 2022 Tab. 5 (S. 124). Fehlt eine nötige Eingabe, erscheint keine Dosis, sondern „Keine Dosis ohne: …“. Keine Höchstdosis erfinden. +25 % (Fußnote d) nur bei kontinuierlicher Gabe von Cefazolin, Cefepim, Ceftazidim und Urin > 100 ml/Tag. „Ergebnis kopieren“ ohne Datum und Uhrzeit.
- **Katheteranlage (Etappe 3):** ISPD 2019 (Crabtree). Check vorher, selbst gezeichnete SVG-Skizze (Symphyse, Cuffs, Exit), Technikwahl `technik()` aus Objekt `TAB2` = Tab. 2 S. 419 (Radios `pd-kt-narkose`, `pd-kt-voroper`), OP-Tag nach Tab. 1 S. 418, Spülen/Verband/Qualitätsziele S. 430, Sonderfälle. Exit-Abstand mit beiden Angaben: ≥ 2 cm (Tab. 1) und 2–4 cm (Text S. 417).
- **Andialyse (Etappe 3):** `andialyse()` mit `pd-ad-tage`, `pd-ad-dring`, `pd-ad-kof`. Elektiv ≥ 14 Tage (1B), dringlich < 14 Tage (1C). Füllvolumen nur beim dringlichen Start: Ghaffari 2013 (≤ 1,65 m² 500 / ≤ 1,8 m² 750 / > 1,8 m² 1000 ml, Marke Review/Experte) plus Widerspruchskasten Teitelbaum 2018 (750/1000/1250 ml). Körperoberfläche wird eingegeben, nicht berechnet (keine Quelle nennt eine Formel). AKI getrennt: `aki()` nach ISPD 2020 Abb. 1 S. 26 aus `pd-gewicht` (< 60 kg 1500 ml/120 min, 60–80 kg 2000/120, 80–100 kg 2000/90; genau 80 kg wird als nicht eindeutig gezeigt; > 100 kg nicht angegeben).
- **PET (Etappe 4):** ISPD 2021 (Morelle). `pet()` mit Radio `pd-pet-lsg` (227/386) und `pd-pet-dkrea`, `pd-pet-pkrea`, `pd-pet-ein`, `pd-pet-aus`, `pd-pet-na0`, `pd-pet-na60`; wertet jedes vollständige Messwertpaar einzeln. D/P-Kreatinin gegen den typischen Mittelwert 0,65 (Tab. 1), keine Transportklassen (S. 366), Konfliktkasten 0,7 (S. 355). Netto-UF < 400 ml (3,86 %) bzw. < 100 ml (2,27 %), 1B; UK-Abweichung < 200 ml inkl. Overfill. Natrium-Dip ≤ 5 mmol/l und/oder Sieving ≤ 0,03 (2B) nur bei 3,86 %; Widerspruchskasten zu Tab. 1 (< 0,07). Durchführung nur aus dem Leitlinientext, da Online-Anhang 3 fehlt. Speichert das letzte D/P in `lastDP` für den Hinweis im Regime-Tab.
- **Regime und Dosis (Etappe 4):** Kein „bestes Regime“. `regime()` zeigt immer 2–3 Optionen aus Radios `pd-rg-rkf`, `pd-rg-trans` (schnell / nicht = um den Mittelwert / niedrig / unbekannt; das UK-Beispiel 5 × 2,5 l nur bei „niedrig“), `pd-rg-vol`, `pd-rg-alltag` (fällt sonst auf `pd-verfahren` zurück). Trockene Tage/Nächte nur „bei deutlicher Restfunktion“ (ISPD Tab. 1) mit UK-Gegenposition (kontinuierlich, S. 20). Körperwasser `getV()` aus Radio `pd-rg-v`: 0,6 × Gewicht (Teitelbaum), 0,58 × Gewicht (UK 2017) oder selbst (`pd-rg-veigen`). **Keine Watson-Formel**: Original nicht einsehbar, UK-Abdruck weicht ab. Startrechner `startCalc()` nach Teitelbaum: (0,25 − tägliches renales Kt/V) × V − UF (`pd-rg-uf`, Vorgabe 1 l) = Mindestvolumen; Hinweis bei mehr als 4–5 APD-Wechseln; Toleranz 1,25–1,5 l/m² nur mit eingegebener KOF (`pd-rg-kof`). `ktv()`: wöchentlich D/P × Auslauf × 7 / V plus U/P × Urin × 7 / V, Einordnung als Text nach Brown, Boudville und UK (keine Ampel). `ern()`: Eiweiß 1,0–1,2 g/kg (1B), Energie 25–35 kcal/kg (1C), etwa 5 kcal/kg aus dem Dialysat; Formel für das angepasste Gewicht bewusst nicht übernommen. Kalium „im Normbereich“, 4–5 mmol/l nur bei Hypokaliämie (2C).
- **Troubleshooting (Etappe 5):** Einstieg über Radio `pd-ts-sym` (11 Symptome plus „alle“); Karten `.pd-ts[data-ts=…]`, `tsShow()` setzt `.show`. Querverweise als Buttons `data-ts-go="…"` (`tsGo()`), Links auf `#pet`, `#peritonitis`, `#andialyse`, `#regime`. Schritte vom Einfachen zum Invasiven, jeder mit Marke. Quellen: ISPD 2019 (Crabtree) für Auslauf, Leck, Hernie, Pleura; ISPD 2021 (Morelle) für UF; ISPD 2022 (Li, Tab. 4 S. 121) für trübes Dialysat; ISPD 2015 (Wang, Teil 1) und UK 2017 für Überwässerung; ISPD 2017 (Brown, Positionspapier ohne Grade) für EPS. „tPA“ statt „Alteplase“ (Quellwortlaut). Blutiges Dialysat als „schwache Datenlage“ (Lew 2007 nur Abstract, Warnzeichen nicht angegeben). Furosemid 250 mg/Tag nur als UK-Beispiel ohne Grad, keine Höchstdosis. Kontamination nur Kurzfassung, vollständig im Tab Peritonitis. Pleura-Rechner `pleura()` (`pd-ts-pl`, `pd-ts-se`, Radio `pd-ts-einheit`): Quotient und Differenz in der eingegebenen Einheit, **keine Umrechnung mmol/l ↔ mg/dl** (keine Quelle nennt den Faktor). Drei Kriterien einzeln: Quotient > 1 (UK 2021 S. 31, Bohra 2020); Differenz > 0,1 mmol/l (UK 2021, nur bei mmol/l geprüft); Differenz > 50 mg/dl (Bohra 2020, Review/Experte, nur bei mg/dl geprüft). Kein Gesamturteil; Widerspruchskasten. Testfall 12,5/5,1 mmol/l → 2,45 und 7,4 mmol/l.
- **Einmalige Pflege:** i.p. Dosen bei PD-Peritonitis werden nur in `pd.html` gepflegt. `abxData` in `index.html` und `crit-care.html` führt für PD nur noch i.v./p.o. plus Link auf `pd.html#peritonitis` (umgestellt nach dem Go-live von Etappe 2).
- **Quellenregeln:** Jeder Wert stammt aus `PD/` (lokal, gitignored; Werte und Abgleich in `PD/Werte.md`). Herkunftsmarken `ISPD`, `UK 2017`, `Review/Experte` mit Jahr, Seite und GRADE-Grad. Tabellen als Seitenbild prüfen. Leukozyten im Dialysat pro µl. Widersprechen sich Quellen, beide nennen. Seitenzuordnung: ISPD 2022 Journalseite = PDF-Seite + 109; ISPD 2019 = PDF + 413; ISPD 2020 AKI = PDF + 14; ISPD 2021 (Morelle) = PDF + 351; ISPD 2020 Brown = PDF + 243; ISPD 2020 Boudville = PDF + 253; ISPD 2026 (Wang, Online-Vorabfassung), UK 2017 und UK 2021 (Sood) = PDF-Seite. Die Marke `UK 2021` steht für die UK-Zugangsleitlinie (Sood) und nutzt dieselbe Farbe wie `UK 2017`.

---

## Gemeinsame Konventionen (beide Tools)

1. **Deutsche Sprache** — alle Labels, Hinweise, Warnungen auf Deutsch
2. **Kein Framework** — jede Funktion vanilla JS
3. **IDs mit Tool-Präfix** — `ak-p-weight`, `lae-perc-age`, `tah-age`
4. **eGFR-Stufen** — immer: >50 / 30–50 / 15–30 / <15 / HD
5. **Auto-calc** — immer `oninput="calcXxx()"` — kein Submit-Button
6. **Quellen** — jede medizinische Empfehlung im Info-Tab mit Leitlinienquelle
7. **Klinische Sicherheit** — Disclaimer-Balken auf jeder Seite, KI-Felder rot markiert
8. **IIFE-Kapselung** — jedes Tool in eigenem IIFE, keine globalen Variablen außer window.xyz

---

## Aktueller Stand

### Fertig und live (index.html)

- ✅ CKD-Staging + KDIGO Risikomatrix + eGFR-Berechnung
- ✅ Anämie / Calcium-Phosphat (MBD-Tab)
- ✅ Lipidtherapie 5-Schritt-Wizard (ACC/AHA 2026)
- ✅ Diabetes-Management (KDIGO 2022/2026)
- ✅ Hypertonie (KDIGO 2021 BP)
- ✅ Vorhofflimmern (CHA₂DS₂-VASc, HAS-BLED)
- ✅ Herzinsuffizienz (ESC 2026)
- ✅ Antiaggregation (KHK, Stent, ACS, Stroke, pAVK)
- ✅ Antikoagulation NMH/UFH (Prophylaxe, Therapie, Perfusor, HIT II)
- ✅ AKI (Staging, Ätiologie, Management)
- ✅ Cross-Tab Auto-Import (Gewicht/eGFR/Alter fließt zwischen Tabs)

### Fertig und live (crit-care.html)

- ✅ Lungenarterienembolie (LAE) — vollständiger klinischer Algorithmus
  - Wells-Score, PERC-Regel, D-Dimer-Berechnung
  - sPESI, ESC-Risikoklassifikation, Hämodynamik
  - Therapie (NMH/DOAC nach Körpergewicht + eGFR)
  - HESTIA (ambulante Eignung), 4T-Score (HIT)
  - Nachsorge: CTEPH-Risiko, Rezidivprophylaxe, Blutungsrisiko

### Standalone-Altbestand (nicht mehr primär)

- `lae.html` — Vorgänger des LAE-Tools, jetzt in crit-care.html aufgegangen
- `antikoag.html` — Vorgänger, ersetzt durch Tab in index.html
- `ckd-staging.html` — veraltet gegenüber index.html
- `ckd-app/index.html`, `lipid-tool/index.html` — alte Standalone-Versionen

### Offene TODOs

- ✅ **Sepsis-Tab** in crit-care.html auf SSC 2026 umgestellt (Crit Care Med 2026;54(4):725–812; PDF lokal in `Leitlinien/`, nicht im Repo). Klassen `sep-src` (Beleg) und `sep-na` (nicht in der Leitlinie angegeben). Volumenrechner: BMI > 30 → adjustiertes Gewicht.
- ⬜ **Sepsis: Verlagskorrektur prüfen** (10.1007/s00134-026-08410-9, zur Parallelausgabe in Intensive Care Med; Springer war am 28.12.2026 nicht erreichbar)
- ✅ **Reanimations-Tab** in crit-care.html auf ERC/ESICM 2025 umgestellt (Resuscitation 2025;215:110809 mit Korrektur 2026;228:111315; PDF lokal in `Leitlinien/`). Klassen `ca-src` und `ca-na`. Prognoserechner nach Abb. 5, NULL-PLEASE auf 0–14 Punkte korrigiert.
- ⬜ **CAHP-Score** entfernt (falsche Grenzen, Formel ohne Quelle). Neu bauen nur mit der Originalarbeit (Maupain, Eur Heart J 2016;37:3222).
- ⬜ **NEWS2-Rechner** im Sepsis-Tab: Quelle mit Punktwerten fehlt
- ⬜ **ARDS-Tab** in crit-care.html
- ✅ **IgA-Nephropathie (KDIGO 2025) und Lupusnephritis (KDIGO 2024)** im GN-Tab und in den CKD-Textbausteinen, Abgleich mit S3 GN 2025 (AWMF 090-003l)
- ⬜ **ANCA-Vaskulitis auf KDIGO 2024 umstellen** (PDF und Korrektur lokal in `Leitlinien/`). Dosen für RTX, CYC i.v., Avacopan und das Ausschleichschema geprüft und gleich. Offen: Plasmaaustausch (9.3.1.9, S87: auch bei Kreatinin > 3,4 mg/dl, Dialyse, raschem Anstieg erwägen) und Auswahl RTX/CYC (Abb. 7, S86: gebrechliche Ältere eher RTX)
- ⬜ **Überholte Leitlinien einarbeiten** (im Tool mit gelbem Hinweis markiert, Klasse `leitlinien-stand`): ESC/EACTS Herzklappen 2025, ESC Vorhofflimmern 2024, ESC CCS 2024 und ESC CVD/CKD 2026 (Antiaggregation)
- ⬜ **Druckansicht** verbessern (aktuell nur CKD-Arztbrief print-optimiert)
- ⬜ Navigation/Links zwischen index.html und crit-care.html
- ✅ **pd.html Etappe 3:** Katheteranlage und Andialyse
- ✅ **pd.html Etappe 4:** PET sowie Regime und Dosis
- ✅ **pd.html Etappe 5:** Troubleshooting

---

## Medizinische Grundlagen / Leitlinien

| Tool | Quelle |
|---|---|
| CKD-Staging | KDIGO 2021 + CKD-EPI 2021 |
| Blutdruck | KDIGO 2021 BP Guideline |
| Diabetes | KDIGO 2022 + 2026 Update (Draft) |
| Anämie (Eisen, ESA) | KDIGO 2026 Anemia Guideline, S. 20–28; Eisendosis: Fachinformation Ferinject 03/2025 |
| GOÄ | Amtliches Gebührenverzeichnis (gesetze-im-internet.de), Abgleich 28.12.2026 |
| Lipide | ACC/AHA 2026 (Blumenthal et al.) |
| Antikoagulation | Plan 2 – Version 18.2 (09/2024, KSchlieps) |
| AKI | KDIGO + UpToDate-basierte Artikel |
| VHF | ESC + JAMA Reviews |
| Herzinsuffizienz | ESC 2026 (Køber L, Adamo M et al.) mit Anhang; Abgleich NVL 2023 |
| ANCA/Vaskulitis | KDIGO 2024 |
| IgA-Nephropathie / IgA-Vaskulitis | KDIGO 2025 (Kidney Int 2025;108(4S):S1–S71); Abgleich S3 GN 2025 |
| Lupusnephritis | KDIGO 2024 (Kidney Int 2024;105(1S):S1–S69); Abgleich S3 GN 2025 |
| LAE | ESC 2019 LAE-Leitlinie + aktuelle Reviews |
| PD-Peritonitis (i.p. Antibiotika) | ISPD 2022 (Li et al.) |
| GI-Blutung | DGVS S2k V2.0 (12/2025); Oakland 2020 |
| iFOBT / Eisenmangel | S3 KRK 3.2 (2026), G-BA 2025, Onkopedia 2025, BSG 2025, KDIGO Anämie 2026 |
| Pleurapunktion | BTS Guideline + Clinical Statement 2023 |

---

## Deployment-Workflow

```bash
# Änderungen machen, dann:
git add index.html crit-care.html   # oder alle relevanten Dateien
git commit -m "Kurze Beschreibung"
git push origin main
# → GitHub Pages publiziert automatisch (ca. 1–2 min)
```

**Kein Build, kein npm install, kein CI** — nur push → live.
