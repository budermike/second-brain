# Obsidian — Möglichkeiten für AMML Studenten
> 32 konkrete Use Cases · 8 Kategorien

---

## ∑ Mathematik & Formeln

### LaTeX direkt in Markdown `Built-in`
Obsidian rendert LaTeX via MathJax nativ. Inline oder als Block — kein separates Tool nötig.
```
Inline:  $f(x) = \sigma(Wx+b)$

Block:
$$\mathcal{L}(\theta) = -\mathbb{E}_{x \sim p_{data}}[\log p_\theta(x)]$$
```

### Theorem / Lemma / Beweis `Callouts`
Callout-Blocks als strukturierte Mathe-Umgebungen — wie in einem Lehrbuch formatiert.
```
> [!theorem] Satz von Bayes
> $P(A|B) = \frac{P(B|A)\cdot P(A)}{P(B)}$

> [!proof]
> Folgt direkt aus der Definition der bedingten Wahrscheinlichkeit...
```

### Gleichungsblätter für Prüfungen `Pandoc Export`
Formelsammlungen pro Modul als `.md`, exportierbar zu PDF via Pandoc. LaTeX-Qualität, Markdown-Einfachheit.
```
# ANA3 Formelblatt
## Fourier-Transformation
$$\hat{f}(\xi) = \int_{-\infty}^{\infty} f(x)\,e^{-2\pi i x \xi}\,dx$$
```

### Konzept-Verlinkung über Module `Zettelkasten`
Ein Konzept wie `[[Gradient Descent]]` verlinkt in ML Theory UND Optimierung — Wissen vernetzt sich automatisch über Modulgrenzen hinweg.
```
In der Vorlesung wurde [[Gradient Descent]] eingeführt.
Verwandt: [[Adjoint Method]], [[Backpropagation]]
```

---

## ⬡ ML & Research

### Paper-Notes mit Zotero `Zotero + Citations`
Jedes Paper bekommt eine strukturierte Note — automatisch aus Zotero befüllt. Kernaussage, Methodik, Relevanz, GoodNotes-Link. Dein CNF-RNA Projekt hat sofort eine vollständige Paper-Bibliothek.
```yaml
---
title: Neural ODEs
authors: Chen et al.
year: 2018
status: gelesen
relevanz: hoch
---
## Kernaussage
ODEs als kontinuierliche Tiefe im Netzwerk...
```

### Experiment-Tracking `Dataview`
Trainings-Runs, Hyperparameter, Resultate direkt neben der Theorie. Dataview erstellt automatisch Vergleichstabellen über alle Experimente.
```yaml
---
modell: CNF-v3
lernrate: 0.001
batch_size: 64
val_loss: 0.342
datum: 2025-11-15
---
## Beobachtungen
Trace-Schätzung instabil bei grossen Batch-Sizes...
```

### Architektur-Diagramme `Excalidraw`
Excalidraw direkt im Vault — Netzwerk-Architekturen, Datenflüsse, Konzept-Maps. Einbettbar in jede Note.
```
![[CNF-Architektur.excalidraw]]

Das Modell parametrisiert den Flow $z_0 \to z_T$
via einem ODE-Solver (Dormand-Prince RK45)...
```

### Ideen-Capture `Second Brain`
Schnell Ideen in Inbox → später ausarbeiten → verlinken. Der Research-Ideen-Bereich wächst organisch mit dem Zettelkasten.
```
# Idee: Flow Matching als CNF-Alternative
**Intuition:** Direktere Interpolation ohne ODE-Solver nötig
**Verbunden mit:** [[CNF]], [[Diffusion Models]]
**Status:** #idee #zu-vertiefen
```

---

## </> Code & Engineering

### PyTorch Cheatsheets `Snippet-Library`
Durchsuchbare, verlinkte Cheatsheets für PyTorch, NumPy, Pandas — immer griffbereit, auch offline auf dem iPad.
```python
# PyTorch Tensor Ops
x = torch.randn(B, C, H, W)
x.permute(0, 2, 3, 1)              # → BHWC
torch.einsum('bchw,bchw->bc', x, y) # → (B, C)
x.view(B, -1)                       # flatten
```

### Code direkt ausführen `Execute Code`
Mit dem Execute Code Plugin läuft Python direkt im Vault. Gut für Quick-Berechnungen, Formeln verifizieren, Matrizen debuggen.
````
```python run
import numpy as np
A = np.array([[1,2],[3,4]])
print(np.linalg.eigvals(A))
# Output: [-0.372  5.372]
```
````

### Repo-Dokumentation `Repo-Notes`
Jedes GitHub-Repo bekommt eine Obsidian-Note mit Architektur, Setup, offenen Issues, Erkenntnissen — Kontext der in keiner README steht.
```yaml
---
github: budermike/neural-ode-galaxy-gen
sprachen: [Python, PyTorch, CUDA]
status: aktiv
---
## Architektur
![[model-arch.excalidraw]]
## Key Findings
FiLM-Conditioning instabil bei LR > 1e-3...
```

### Debugging-Journal `Knowledge-Base`
Probleme und Lösungen dokumentiert — nie zweimal dasselbe googlen. Volltext-durchsuchbar über alle Projekte hinweg.
```
## Bug: Trace-Cheating in CNF
**Problem:** Hutchinson-Schätzung divergiert nach Ep. 50
**Ursache:** Kein Gradient-Clipping beim ODE-Solver
**Gelöst:** clamp([-10, 10]) + LR auf 5e-4
**Referenz:** [[Adjoint Method]], [[NeuralODE Paper]]
```

---

## ◎ Lernen & Prüfungen

### Anki-Flashcards aus Notizen `Anki Integration`
Mit Obsidian-to-Anki Plugin: ein `#card` Tag in der Note → automatisch Flashcard. Kein manuelles Übertragen mehr.
```
Was ist die KL-Divergenz? #card
$$D_{KL}(P||Q) = \sum_x P(x)\log\frac{P(x)}{Q(x)}$$
Misst den Informationsverlust wenn Q statt P verwendet wird.
```

### Prüfungsvorbereitung `Dataview`
Dataview listet alle offenen Prüfungsthemen, Wissenslücken und Formelblätter. Gezieltes Lernen statt blindes Wiederholen.
````
```dataview
TABLE thema, status, priorität
FROM #prüfung AND #ana3
WHERE status != "verstanden"
SORT priorität DESC
```
````

### Progressive Summarization `Lerntechnik`
Vorlesungsnotizen → Zusammenfassung → Kernpunkte → Flashcard. Jede Verdichtungsstufe in der selben Note, ein System.
```
## Rohe Mitschrift
[ausführliche Vorlesungsnotizen...]

## Zusammenfassung
[komprimiert auf das Wesentliche...]

## ==Kernpunkte==
[die 3 wichtigsten Aussagen, highlighted]

## Flashcard #card
```

### Lernfortschritt tracken `Progress Tracking`
Status-Property in jeder Konzept-Note: `unbekannt → in-bearbeitung → verstanden → angewendet`. Dashboard zeigt deinen Stand sofort.
```yaml
---
konzept: Variational Inference
status: in-bearbeitung
modul: ML-Theory
zuletzt-gelernt: 2025-11-10
---
```

---

## ⊞ Planung & Rollen

### Student-Rep Dashboard `DM3L Rep`
Alle Anliegen, Meetings mit Furrer/Müller, offene Punkte — strukturiert und durchsuchbar. Kein Vergessen mehr, klare Übersicht vor jedem Meeting.
```
## Offene Anliegen
- [ ] Rückmeldung Prüfungsmodalitäten ANA3 📅 2025-11-20
- [ ] Budget-Antrag FvM Herbstevent 📅 2025-11-25

## Nächste Meetings
[[2025-11-20 Meeting Furrer]]
[[2025-11-28 DM3L Institutsversammlung]]
```

### Weekly Review `Periodic Notes`
Jeden Freitag: Zusammenfassung der Woche, Fortschritt, Fokus nächste Woche. 20 Minuten → klarer Kopf für das Wochenende.
```
# KW 47 Review
## Erreicht
- CNF Modell trainiert ✓
- Meeting mit Ben: nächste Schritte definiert ✓
## Offen
- [ ] Übungsserie 5 (ANA3)
## Fokus nächste Woche
1. Val-Loss unter 0.3 drücken
2. FvM Event-Planung starten
```

### Deadline-Übersicht `Dataview`
Alle Abgaben, Prüfungen, Projektdeadlines — über alle Module und Rollen in einem einzigen View, priorisiert nach Dringlichkeit.
````
```dataview
TABLE due, modul, typ
FROM #deadline
WHERE due >= date(today)
SORT due ASC
LIMIT 10
```
````

### FvM Event-Planung `FvM`
Jedes Event hat eine Note mit Checkliste, Teilnehmerliste, Budget, Nachbereitung — alles an einem Ort, jederzeit abrufbar.
```yaml
---
event: Herbst-Apéro
datum: 2025-11-28
ort: ETH CAB
teilnehmer: ~40
budget: 200
status: planung
---
## Checkliste
- [ ] Raum reservieren (bis 15.11.)
- [ ] Einladung versenden
- [ ] Getränke bestellen
```

---

## ◈ AI-Integration

### Paper → Note automatisch `Claude Code`
PDF in Assets ablegen, Claude Code aufrufen → strukturierte Paper-Note wird automatisch erstellt mit Kernaussage, Methodik, Relevanz und Verlinkungen.
```bash
# Im Vault-Verzeichnis:
claude "Lies 08-Assets/Papers/chen2018.pdf
        und erstelle eine Paper-Note in 04-Research/Papers/
        nach dem Template 10-Templates/paper.md"
```

### Konzepte vernetzen `Agent`
Claude scannt deinen Vault und schlägt fehlende `[[Links]]` vor — Konzepte die inhaltlich zusammengehören aber noch nicht verbunden sind.
```bash
claude "Finde alle Notizen in 05-Knowledge die
        CNF erwähnen aber nicht auf
        [[Continuous Normalizing Flow]] verlinken"
```

### Prüfungsfragen generieren `Exam Prep`
Aus deinen Notizen zu einem Modul generiert Claude Übungsfragen — personalisiert auf deinen Lernstand, mit Musterlösungen.
```bash
claude "Lies alle Notizen in 01-Uni/HS25/ML-Theory/Notizen/
        und generiere 10 Prüfungsfragen mit Musterlösungen,
        Fokus auf Themen die ich als 'offen' markiert habe"
```

### Weekly Summary auto-fill `Automation`
Claude liest deine Daily Notes der Woche und befüllt den Weekly Review automatisch mit Highlights, Fortschritt und offenen Punkten.
```bash
claude "Lese Daily Notes KW47 in 06-Journal/Daily/
        und fülle das Weekly Review Template
        06-Journal/Weekly/KW47.md aus"
```

---

## ⬡ Visualisierung

### Graph View — Wissen sichtbar `Built-in`
Obsidian's Graph View zeigt alle Notizen als vernetztes Netz. Je mehr Links, desto stärker das Second Brain. Cluster zeigen Interessengebiete auf einen Blick.
```
Öffnen:  CMD+G
Filtern: tags:#ml-konzept
Farben:  Gruppen nach Ordner oder Tag

Erwartete Cluster:
  Mathematik ↔ ML-Konzepte ↔ Research ↔ Projekte
```

### Mermaid Diagramme `Mermaid`
Flowcharts, Sequenzdiagramme, Gantt-Charts direkt in Markdown — kein externes Tool, keine Exports, versioniert mit Git.
````
```mermaid
graph LR
  Data --> Encoder
  Encoder --> Latent
  Latent --> |ODE Solver| Flow
  Flow --> Decoder
  Decoder --> Output
```
````

### Excalidraw Sketches `Excalidraw`
Handgezeichnete Diagramme direkt im Vault, einbettbar in jede Note. Ideal für intuitive ML-Konzept-Sketches und Architektur-Entwürfe.
```
![[CNF-Fluss-Visualisierung.excalidraw]]

Der Normalizing Flow transformiert
die Verteilung $p_0 \to p_T$ entlang
eines gelernten Vektorfeldes...
```

### Dataview Tabellen & Charts `Dataviewjs`
Dynamische Tabellen aus deinen Notizen — Lernfortschritt, Paper-Status, Experiment-Vergleiche. Aktualisieren sich automatisch.
````
```dataviewjs
dv.table(
  ['Konzept', 'Status', 'Modul'],
  dv.pages('#ml-konzept')
    .map(p => [p.file.link, p.status, p.modul])
)
```
````

---

## ↗ Teilen & Publizieren

### PDF Export `Pandoc`
Markdown → LaTeX-qualitatives PDF via Pandoc. Für Berichte, Zusammenfassungen, Formelblätter die du abgibst oder einreichst.
```bash
pandoc note.md \
  -o output.pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=2cm \
  --highlight-style=tango
```

### Kollaboration via Git `Obsidian Git`
Ben und andere Kollaboratoren können in geteilten Vault-Bereichen arbeiten. Pull Requests für Notizen, genau wie bei Code.
```bash
# Shared Research Branch:
git checkout -b ben/cnf-experiments
# Ben commitet seine Notizen
git merge ben/cnf-experiments
# Merge-Konflikte = einfaches Markdown
```

### Portfolio & LinkedIn `Public Profile`
Deine Knowledge-Notes zu ML-Konzepten und Projekten sind die direkte Basis für Blog-Posts, LinkedIn-Artikel und dein GitHub README.
```
05-Knowledge/ML-Konzepte/CNF.md
         ↓ copy + adapt
GitHub README (neural-ode-galaxy-gen)
         ↓ expand
LinkedIn Artikel: "Continuous Normalizing Flows erklärt"
         ↓ curate
PhD-Bewerbungs-Portfolio
```

### Obsidian Publish `Obsidian Publish`
Bestimmte Vault-Bereiche als öffentliche Website publizieren — z.B. deine ML-Konzepte als Study-Wiki. Stark für PhD-Bewerbungen und Networking.
```
Öffentlich machen:
  ✅ 05 - Knowledge/ML-Konzepte/
  ✅ 04 - Research/Papers/ (ausgewählte)
  ✅ 02 - Projekte/ (Maker-Projekte)

Privat halten:
  🔒 06 - Journal/
  🔒 03 - Rollen/
  🔒 01 - Uni/ (Prüfungsunterlagen)
```

---

*32 Möglichkeiten · 8 Kategorien · Stand Juni 2026*
*Vault: budermike/obsidian-vault*
