# Notion → Obsidian: Vollständige Anleitung
> Mike Buder · AMML Student · UZH
> Geschätzter Gesamtaufwand: ~4–5 Stunden (aufgeteilt auf 2 Wochen)

---

## Übersicht

| Phase | Inhalt                                | Zeit      |
| ----- | ------------------------------------- | --------- |
| 0     | Vorbereitung & Downloads              | 15 min    |
| 1     | Obsidian installieren & Vault anlegen | 20 min    |
| 2     | Theme & Visuals konfigurieren         | 20 min    |
| 3     | Plugins installieren & einrichten     | 45 min    |
| 4     | Vault-Struktur & Templates anlegen    | 30 min    |
| 5     | Notion exportieren & migrieren        | 60–90 min |
| 6     | Git-Sync & Multi-Device               | 30 min    |
| 7     | Zotero-Integration                    | 20 min    |
| 8     | Claude / AI-Integration               | 30 min    |
| 9     | VSCode-Bridge                         | 15 min    |
| 10    | Anki & Google Calendar                | 20 min    |

---

## Phase 0 — Vorbereitung (15 min) --- gemacht

### Downloads (alles besorgen bevor du anfängst)

```
✅ Obsidian          → https://obsidian.md/download
✅ Git               → https://git-scm.com (falls nicht installiert)
✅ Node.js (LTS)     → https://nodejs.org
✅ Zotero            → https://www.zotero.org
✅ Zotero Better BibTeX Plugin → https://retorque.re/zotero-better-bibtex/
✅ VSCode            → https://code.visualstudio.com (falls nicht installiert)
```

### GitHub-Repository vorbereiten

1. Gehe zu https://github.com/new
2. Name: `obsidian-vault` (oder `second-brain`)
3. Sichtbarkeit: **Private** ← wichtig
4. README: Nein
5. Klicke **Create repository**
6. Notiere die SSH-URL: `git@github.com:budermike/obsidian-vault.git`

### Notion-Export starten (läuft im Hintergrund)

1. Notion öffnen → **Settings** (oben links) → **Settings**
2. Tab **Export** → **Export all workspace content**
3. Format: **Markdown & CSV**
4. Include subpages: ✅
5. Create folders for subpages: ✅
6. Klicke **Export** → Download läuft im Hintergrund
7. ZIP entpacken → Ordner griffbereit halten

---

## Phase 1 — Obsidian installieren & Vault anlegen (20 min) -- gemacht

### 1.1 Obsidian installieren --- gemacht

Obsidian herunterladen und normal installieren. Beim ersten Start:

1. **Create new vault** wählen
2. Vault Name: `Mike Buder` (oder `Second Brain`)
3. Speicherort wählen:
   - macOS: `~/Documents/obsidian-vault/`
   - Linux (CachyOS): `~/Documents/obsidian-vault/`
   - Dieser Ordner wird dein Git-Repository

### 1.2 Vault-Ordnerstruktur anlegen -- gemacht

Obsidian öffnen → linke Sidebar → Ordner-Icon → Ordner erstellen.

Oder schneller: Terminal im Vault-Ordner:

```bash
cd ~/Documents/obsidian-vault

# Alle Ordner auf einmal anlegen:
mkdir -p \
  "00 - Inbox" \
  "01 - Uni/HS25" \
  "02 - Projekte/Maker/Pikon" \
  "02 - Projekte/Maker/Planter-Buddy" \
  "02 - Projekte/Maker/Binary-Clock" \
  "02 - Projekte/Research/CNF-RNA" \
  "02 - Projekte/Archiv" \
  "03 - Rollen/DM3L-Student-Rep/Meetings" \
  "03 - Rollen/DM3L-Student-Rep/Anliegen" \
  "03 - Rollen/FvM/Events" \
  "03 - Rollen/FvM/Peer-Consultation" \
  "04 - Research/Papers" \
  "04 - Research/Ideen" \
  "05 - Knowledge/Mathematik" \
  "05 - Knowledge/ML-Konzepte" \
  "05 - Knowledge/CS" \
  "06 - Journal/Daily" \
  "06 - Journal/Weekly" \
  "06 - Journal/Monthly" \
  "07 - Code/Cheatsheets" \
  "07 - Code/Snippets" \
  "07 - Code/Repos" \
  "08 - Assets/Papers" \
  "08 - Assets/Skripts" \
  "08 - Assets/Bilder" \
  "09 - Archiv/M3SA" \
  "10 - Templates"

echo "✅ Struktur angelegt"
```

### 1.3 Obsidian-Einstellungen (Basics) -- gemacht

**Settings → Files & Links:**
- Default location for new notes: `00 - Inbox`
- Default location for new attachments: `08 - Assets/Bilder`
- Use `[[Wikilinks]]`: ✅
- Detect all file extensions: ✅

**Settings → Editor:**
- Default editing mode: Live Preview ✅
- Strict line breaks: ❌ (aus)
- Show line numbers: ✅

**Settings → Appearance:**
- Font size: 15
- Translucent window: nach Geschmack

---

## Phase 2 — Theme & Visuals (20 min)

### 2.1 Minimal Theme installieren -- gemacht

1. Settings → **Appearance** → **Themes** → Browse
2. Suche: `Minimal`
3. **Install and use**

### 2.2 Community Plugins aktivieren -- gemacht

Settings → **Community plugins** → **Turn on community plugins** → OK

### 2.3 Style Settings konfigurieren -- gemacht

*(Plugin zuerst installieren — kommt in Phase 3)*

Nach Plugin-Installation: Settings → **Style Settings** → **Minimal Theme**:

```
Interface font:        Inter (oder System UI)
Text font:             iA Writer Quattro S
Monospace font:        JetBrains Mono
Base font size:        16
Accent color:          #7C6AF7

Aktivieren:
✅ Colorful headings
✅ Trim Dataview rows
✅ Cards (für Gallery-Ansichten)
✅ Image grids

Table width:           Wide
Line width:            Readable (~680px)
```

### 2.4 Iconize — Ordner-Icons -- gemacht

*(Nach Plugin-Installation)*

Rechtsklick auf jeden Ordner → **Change icon**:

```
00 - Inbox              → inbox (ti-inbox)
01 - Uni                → school (ti-school)
02 - Projekte           → briefcase (ti-briefcase)
03 - Rollen             → user-star (ti-user-star)
04 - Research           → microscope (ti-microscope)
05 - Knowledge          → brain (ti-brain)
06 - Journal            → notebook (ti-notebook)
07 - Code               → code (ti-code)
08 - Assets             → paperclip (ti-paperclip)
09 - Archiv             → archive (ti-archive)
10 - Templates          → template (ti-template)
```

---

## Phase 3 — Plugins installieren (45 min) -- gemacht

Settings → Community plugins → Browse → Suchen → Install → Enable

### 3.1 Pflicht-Plugins (in dieser Reihenfolge)

**1. Dataview**
- Install → Enable
- Settings: Enable JavaScript Queries ✅, Enable Inline Queries ✅

**2. Templater**
- Install → Enable
- Settings:
  - Template folder: `10 - Templates`
  - Trigger on new file creation: ✅
  - Automatic jump to cursor: ✅

**3. Tasks**
- Install → Enable
- Settings:
  - Global task filter: (leer lassen)
  - Date format: `YYYY-MM-DD`
  - Set created date on every task: ✅

**4. Calendar**
- Install → Enable
- Settings:
  - Start week on Monday: ✅
  - Words per dot: 250

**5. Periodic Notes**
- Install → Enable
- Settings:
  ```
  Daily Notes:
    Format: YYYY-MM-DD
    Template: 10 - Templates/daily.md
    Folder: 06 - Journal/Daily

  Weekly Notes:
    Format: YYYY-[W]WW
    Template: 10 - Templates/weekly.md
    Folder: 06 - Journal/Weekly

  Monthly Notes:
    Format: YYYY-MM
    Template: 10 - Templates/monthly.md
    Folder: 06 - Journal/Monthly
  ```

**6. Minimal Theme Settings**
- Install → Enable (ermöglicht Style Settings für Minimal)

**7. Style Settings**
- Install → Enable

**8. Iconize**
- Install → Enable

**9. Obsidian Git**
- Install → Enable
- Settings (nach Git-Setup in Phase 6):
  ```
  Auto-Commit Interval: 20 Minuten
  Auto-Pull Interval: 10 Minuten
  Push on auto-commit: ✅
  Pull on startup: ✅
  Commit message: "vault: auto-save {{date}} ({{hostname}})"
  ```

**10. Local REST API**
- Install → Enable
- Settings: Notiere den **API Key** (brauchst du in Phase 8)
- Port: 27123 (Standard)

### 3.2 Phase-2-Plugins (Woche 2)

**11. Citations**
```
Zotero-Integration — Setup in Phase 7
```

**12. Kanban**
- Install → Enable
- Keine speziellen Settings nötig

**13. Excalidraw**
- Install → Enable
- Settings:
  - Excalidraw folder: `08 - Assets/Bilder/Excalidraw`
  - Default mode: Light

**14. Smart Connections**
- Install → Enable
- Erfordert API-Key (OpenAI oder lokal via Ollama — du hast Ollama schon)

**15. Obsidian to Anki**
- Install → Enable
- Setup in Phase 10

**16. Full Calendar**
- Install → Enable
- Google Calendar Setup in Phase 10

**17. Execute Code**
- Install → Enable
- Settings: Python path: `/usr/bin/python3`

---

## Phase 4 — Templates anlegen (30 min)

Erstelle folgende Dateien in `10 - Templates/`:

### 4.1 Daily Note (`10 - Templates/daily.md`)

```markdown
---
date: <% tp.date.now("YYYY-MM-DD") %>
wochentag: <% tp.date.now("dddd") %>
kw: <% tp.date.now("[KW]WW") %>
energie: 
tags: [daily]
---

# <% tp.date.now("DD. MMMM YYYY") %>

## 🎯 Top 3 heute
1. 
2. 
3. 

## 📅 Termine & Meetings


## ✅ Tasks
```dataview
TASK
WHERE !completed
AND (due = date(today) OR priority = "hoch")
SORT priority DESC
```

## 📚 Uni & Research


## 💭 Gedanken & Ideen


## 🌙 End-of-Day
**Lief gut:**
**Morgen:**
**Energie (1–5):** <% tp.file.cursor() %>

---
⬅ [[<% tp.date.now("YYYY-MM-DD", -1) %>]] · ➡ [[<% tp.date.now("YYYY-MM-DD", 1) %>]]
```

### 4.2 Weekly Review (`10 - Templates/weekly.md`)

```markdown
---
kw: <% tp.date.now("YYYY-[W]WW") %>
tags: [weekly]
---

# <% tp.date.now("[KW ]WW · YYYY") %>

## 📊 Rückblick — Tage
```dataview
LIST
FROM "06 - Journal/Daily"
WHERE kw = this.kw
SORT file.name ASC
```

## ✅ Was erreicht?


## ❌ Was blieb liegen?


## 📈 Fortschritt
| Bereich | Fortschritt |
|---|---|
| Uni | |
| Research / CNF | |
| DM3L Rep | |
| FvM | |
| Projekte | |

## 🎯 Fokus nächste Woche
1. 
2. 
3. 

## 💭 Reflexion
```

### 4.3 Modul-Übersicht (`10 - Templates/modul.md`)

```markdown
---
modul: "<% tp.file.title %>"
kürzel: ""
semester: HS25
ects: 
dozent: ""
status: aktiv
prüfung: 
prüfungsform: ""
tags: [uni, modul, hs25]
---

# <% tp.file.title %>

## 📖 Notizen & Zusammenfassungen
```dataview
TABLE file.mtime AS "Bearbeitet"
FROM "<% tp.file.folder() %>/Notizen"
SORT file.mtime DESC
```

## 🏋️ Übungen
```dataview
TABLE status, due AS "Abgabe"
FROM "<% tp.file.folder() %>/Übungen"
SORT due ASC
```

## ✅ Offene Tasks
```dataview
TASK
FROM "<% tp.file.folder() %>"
WHERE !completed
SORT due ASC
```

## 📎 Skripte & Materialien
> Ordner: `08 - Assets/Skripts/<% tp.file.title %>/`

## 🔗 Verknüpfte Konzepte
```

### 4.4 Paper Note (`10 - Templates/paper.md`)

```markdown
---
title: "<% tp.file.title %>"
authors: ""
year: 
venue: ""
doi: ""
zotero: ""
goodnotes: ""
tags: [paper, unread]
status: unread
relevanz: 
themen: []
---

# <% tp.file.title %>

## 📌 Kernaussage (1–2 Sätze)


## 🔑 Hauptbeiträge
1. 
2. 
3. 

## 🧮 Methodik


## 📊 Resultate


## 💡 Relevanz für mich


## ❓ Offene Fragen


## 🔗 Verknüpfte Konzepte
- [[]]

## 📎 GoodNotes
[In GoodNotes öffnen](<% tp.frontmatter.goodnotes %>)

## Notizen & Zitate
```

### 4.5 Projekt (`10 - Templates/projekt.md`)

```markdown
---
titel: "<% tp.file.title %>"
typ: maker
status: aktiv
priorität: mittel
beginn: <% tp.date.now("YYYY-MM-DD") %>
deadline: 
github: ""
tags: [projekt]
kollaboratoren: []
---

# <% tp.file.title %>

## 🎯 Ziel


## 📊 Aktueller Stand
> [!NOTE] Status — <% tp.date.now("DD.MM.YYYY") %>
> 

## 🗂️ Kanban

### 📋 Backlog
- [ ] 

### 🔄 In Progress
- [ ] 

### ✅ Erledigt


## 📁 Ressourcen
- GitHub: <% tp.frontmatter.github %>

## 💭 Notizen & Ideen
```

### 4.6 Konzept / Zettelkasten (`10 - Templates/konzept.md`)

```markdown
---
konzept: "<% tp.file.title %>"
erstellt: <% tp.date.now("YYYY-MM-DD") %>
status: entwurf
modul: ""
tags: [konzept]
related: []
---

# <% tp.file.title %>

## Kernidee


## Erklärung & Intuition


## Mathematik
$$

$$

## Beispiele


## Verbindungen
- 

## Quellen
- 

---
*Flashcard:* #card
**Frage:**
**Antwort:**
```

### 4.7 Meeting Note (`10 - Templates/meeting.md`)

```markdown
---
datum: <% tp.date.now("YYYY-MM-DD") %>
thema: ""
teilnehmer: []
rolle: DM3L-Student-Rep
tags: [meeting]
---

# Meeting — <% tp.date.now("DD.MM.YYYY") %>

**Thema:** 
**Teilnehmer:** 

## Agenda


## Diskussion & Beschlüsse


## Action Items
- [ ] 

## Nächstes Meeting
```

---

## Phase 5 — Notion Migration (60–90 min)

### 5.1 yarle installieren (bereinigt den Export)

```bash
npm install -g yarle-edam-to-md
```

*(yarle ist primär für Evernote, für Notion-Exports reicht oft direktes Verschieben)*

### 5.2 Mapping — Was wohin

Öffne deinen entpackten Notion-Export. Folge diesem Mapping:

#### Meeting Notes (Student Rep)
```
Quelle: Mike Buder/M3L Students/Meeting Notes/
Ziel:   03 - Rollen/DM3L-Student-Rep/Meetings/

Aktion: Alle .md Dateien direkt kopieren.
Umbenennen: Entferne die langen Hash-IDs am Ende (z.B. "...7203894.md" → "First-Meeting.md")
```

```bash
# Beispiel-Befehl (Pfad anpassen):
cp "Mike Buder/M3L Students/Meeting Notes/"*.md \
   ~/Documents/obsidian-vault/03\ -\ Rollen/DM3L-Student-Rep/Meetings/
```

#### Whitepaper
```
Quelle: Mike Buder/M3L Students/Whitepaper Student Body DM3L...md
Ziel:   03 - Rollen/DM3L-Student-Rep/Whitepaper-DM3L.md
```

#### Projekte
```
Quelle: Mike Buder/Projects/project database/Pikon/
Ziel:   02 - Projekte/Maker/Pikon/

Quelle: Mike Buder/Projects/project database/Planter Buddy/
Ziel:   02 - Projekte/Maker/Planter-Buddy/

Quelle: Mike Buder/Projects/project database/Binary Clock...md
Ziel:   02 - Projekte/Maker/Binary-Clock/Binary-Clock.md

Quelle: Mike Buder/Projects/project database/Ben CNF Project...md
Ziel:   02 - Projekte/Research/CNF-RNA/CNF-Projekt.md
```

#### Skripts & Notizen aufteilen
```
Quelle: Mike Buder/Skripts Notizen/Skripts Notizen Database/

Gehe durch jeden Eintrag und entscheide:
├── Ist es eine eigene Zusammenfassung/Notiz?
│   → Ziel: 01 - Uni/[Semester]/[Modul]/Notizen/
└── Ist es ein Vorlesungsskript / PDF?
    → Ziel: 08 - Assets/Skripts/[Modul]/
```

**Tipp:** Grosse Dateien (>500 KB) sind fast immer PDFs/Attachments → Assets. Kleine Dateien (<100 KB) sind eigene Notizen.

#### Übungen
```
Quelle: Mike Buder/Übungen/Übungen Database/
Ziel:   01 - Uni/[Semester]/[Modul]/Übungen/

Aktion: Pro Modul in den richtigen Unterordner sortieren.
```

#### Module
```
Quelle: Mike Buder/Module/Module Database (CSV)
Aktion: CSV öffnen → für jedes Modul eine _Übersicht.md anlegen
        via Modul-Template in 10 - Templates/modul.md
```

```bash
# CSV anschauen:
head -3 "Mike Buder/Module/Module Database 332f20..."*.csv
# Zeigt dir: Modulname, ECTS, Dozent, Status etc.
```

#### M3SA archivieren
```
Quelle: M3SA/ (ganzer Ordner)
Ziel:   09 - Archiv/M3SA/

Aktion: Direkt kopieren. Nichts löschen.
```

#### Planung (Termine + ToDo CSV)
```
Aktion: NICHT migrieren.
Begründung: Tasks leben ab jetzt in den relevanten Notes.
Wichtige ToDos manuell in die passenden Notes übertragen.
```

### 5.3 Links reparieren

Notion-Export erzeugt hässliche Links mit Hash-IDs. Suche & Ersetze:

In VSCode (Vault als Workspace öffnen):
- `CMD+SHIFT+H` → Suchen & Ersetzen in allen Dateien
- Suche: ` [0-9a-f]{32}` (Regex aktivieren)
- Ersetze: (leer)
- → Entfernt alle Hash-IDs aus Dateinamen

### 5.4 Qualitätskontrolle

```
Checklist nach Migration:
✅ Meeting Notes in 03 - Rollen/ vorhanden
✅ Projekte in 02 - Projekte/ vorhanden
✅ M3SA in 09 - Archiv/ archiviert
✅ Mindestens 1 Modul komplett (Notizen + Übungen + _Übersicht.md)
✅ Keine Hash-IDs mehr in Dateinamen
✅ Home.md erstellt (siehe unten)
```

### 5.5 Home Dashboard erstellen

Neue Datei im Vault-Root: `Home.md`

```markdown
---
tags: [home, dashboard]
---

# 🏠 Mike Buder

## ⚠️ Heute & Überfällig
```dataview
TASK
WHERE !completed
AND due <= date(today)
SORT due ASC
LIMIT 8
```

## 🎓 Module — HS25
```dataview
TABLE ects, dozent, status
FROM "01 - Uni/HS25"
WHERE modul
SORT modul ASC
```

## 🔨 Aktive Projekte
```dataview
TABLE typ, status, deadline
FROM "02 - Projekte"
WHERE status = "aktiv"
SORT deadline ASC
```

## 🎖️ Rollen
```dataview
TASK
FROM "03 - Rollen"
WHERE !completed
SORT priority DESC
LIMIT 5
```

## 📚 Papers — Leseliste
```dataview
TABLE authors, year
FROM "04 - Research/Papers"
WHERE status = "unread"
SORT year DESC
LIMIT 5
```

## 🕐 Zuletzt bearbeitet
```dataview
LIST
SORT file.mtime DESC
LIMIT 8
```


**Home.md anpinnen:**
Linke Sidebar → Rechtsklick auf `Home.md` → **Pin** (oder als Tab offen lassen)


## Phase 6 — Git-Sync & Multi-Device (30 min)

### 6.1 Git initialisieren (PC / CachyOS)

```bash
cd ~/Documents/obsidian-vault

# Git initialisieren
git init
git remote add origin git@github.com:budermike/obsidian-vault.git

# .gitignore anlegen
cat > .gitignore << 'EOF'
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/plugins/obsidian-git/data.json
.trash/
*.DS_Store
*.sync-conflict*
**/.DS_Store
EOF

# Ersten Commit
git add .
git commit -m "vault: initial setup"
git push -u origin main
```

### 6.2 Obsidian Git Plugin konfigurieren

Settings → **Obsidian Git**:
```
Vault backup interval (minutes): 20
Auto pull interval (minutes): 10
Commit message: "vault: auto-save {{date}}"
Push on backup: ✅
Pull updates on startup: ✅
Show status bar: ✅
```

### 6.3 iPad-Sync einrichten

**Methode: Working Copy App (empfohlen)**

1. **Working Copy** im App Store installieren (~20 CHF, einmalig)
2. Working Copy öffnen → **+** → Clone Repository
3. GitHub verbinden → `budermike/obsidian-vault` klonen
4. **Obsidian Mobile** installieren
5. In Obsidian Mobile: **Open folder as vault**
6. Working Copy → Vault-Ordner → **Share** → Obsidian
7. In Working Copy: Repository → **Settings** → Auto Fetch: ✅

**Tagesablauf iPad:**
- Morgens: Working Copy öffnen → Pull
- Abends: Working Copy → Commit + Push
- (Oder: Obsidian Git Plugin macht es automatisch wenn WLAN vorhanden)

### 6.4 iPhone-Sync

Identisch wie iPad. Obsidian Mobile + Working Copy.

---

## Phase 7 — Zotero-Integration (20 min)

### 7.1 Zotero + Better BibTeX

1. Zotero installieren
2. Better BibTeX Plugin installieren:
   - Zotero → Tools → Add-ons → Zahnrad → Install Add-on From File
   - Datei: `zotero-better-bibtex-x.x.x.xpi`
3. Neustart Zotero
4. Better BibTeX: Bearbeiten → Einstellungen → Better BibTeX
   - Citation key format: `[auth:lower][year]` (z.B. `chen2018`)

### 7.2 Library exportieren

Zotero → Meine Bibliothek → Rechtsklick → **Export Library**
- Format: **Better CSL JSON**
- Speicherort: `~/Documents/obsidian-vault/08 - Assets/library.json`
- Keep updated: ✅ (auto-sync)

### 7.3 Citations Plugin konfigurieren

Settings → **Citations**:
```
Citation database format: BibTeX / BetterBibTeX JSON
Citation database path: 08 - Assets/library.json
Literature notes folder: 04 - Research/Papers
Literature note title: @{{citekey}}
```

### 7.4 Paper-Notes erstellen

In Obsidian: `CMD+SHIFT+P` → **Citations: Open literature note**
- Tippe Autornamen oder Titel
- Note wird automatisch nach Template erstellt

---

## Phase 8 — Claude / AI-Integration (30 min)

### 8.1 Claude Code (sofort nutzbar)

```bash
# Claude Code installieren (falls noch nicht):
npm install -g @anthropic-ai/claude-code

# Im Vault-Verzeichnis starten:
cd ~/Documents/obsidian-vault
claude
```

**Nützliche erste Prompts:**
```
"Erstelle eine neue Paper-Note für 08-Assets/Papers/mein-paper.pdf 
 nach dem Template 10-Templates/paper.md"

"Finde alle Notizen die CNF erwähnen aber nicht auf 
 [[Continuous Normalizing Flow]] verlinkt sind"

"Erstelle die Weekly Review für diese Woche basierend auf 
 den Daily Notes in 06-Journal/Daily/"
```

### 8.2 Local REST API + MCP (für tiefen Agent-Zugriff)

**Schritt 1: API Key notieren**
Settings → Local REST API → API Key kopieren

**Schritt 2: Obsidian MCP installieren**
```bash
npm install -g obsidian-mcp
```

**Schritt 3: MCP konfigurieren**

Datei anlegen: `~/.config/claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "obsidian-mcp",
      "args": [],
      "env": {
        "OBSIDIAN_API_URL": "http://localhost:27123",
        "OBSIDIAN_API_KEY": "DEIN_KEY_AUS_SCHRITT_1"
      }
    }
  }
}
```

**Schritt 4: Testen**
- Claude Desktop öffnen
- Obsidian muss geöffnet sein (REST API läuft nur wenn Obsidian offen)
- Frage Claude: "Was sind meine letzten 5 Notizen?"

### 8.3 Smart Connections (lokale AI-Suche)

**Option A: OpenAI API Key** (kostenpflichtig, beste Qualität)
Settings → Smart Connections → API Key eintragen

**Option B: Ollama (lokal, gratis — du hast es bereits)**
Settings → Smart Connections → Model: `ollama/nomic-embed-text`
```bash
# Embedding-Modell laden:
ollama pull nomic-embed-text
```

---

## Phase 9 — VSCode-Bridge (15 min)

### 9.1 Vault in VSCode öffnen

```bash
code ~/Documents/obsidian-vault
```

Speichere als Workspace: **File → Save Workspace As** → `vault.code-workspace`

### 9.2 VSCode Extensions installieren

Im VSCode Terminal:
```bash
code --install-extension foam.foam-vscode
code --install-extension yzhang.markdown-all-in-one
code --install-extension bierner.markdown-mermaid
code --install-extension mushan.vscode-paste-image
```

**Extensions manuell:**
- Suche in Extensions: `Continue` → Install (Claude in VSCode)

### 9.3 Continue.dev konfigurieren

Datei: `~/.continue/config.json`

```json
{
  "models": [
    {
      "title": "Claude Sonnet",
      "provider": "anthropic",
      "model": "claude-sonnet-4-6",
      "apiKey": "DEIN_ANTHROPIC_API_KEY"
    }
  ],
  "contextProviders": [
    { "name": "file" },
    { "name": "folder" },
    { "name": "codebase" }
  ],
  "slashCommands": [
    {
      "name": "paper",
      "description": "Paper-Note aus aktivem PDF erstellen",
      "prompt": "Lies das aktive Dokument und erstelle eine strukturierte Paper-Note..."
    }
  ]
}
```

**Nutzung in VSCode:**
- `CMD+L` → Claude Chat mit Vault-Kontext
- Markdown-File offen + `CMD+L` → Claude kennt deinen Vault-Inhalt

### 9.4 Foam konfigurieren

`.vscode/settings.json` im Vault:

```json
{
  "foam.files.ignore": [
    "**/.obsidian/**",
    "**/node_modules/**",
    "10 - Templates/**"
  ],
  "foam.graph.style": {
    "background": "#1a1a2e",
    "node": { "regular": { "color": "#7C6AF7" } }
  }
}
```

---

## Phase 10 — Anki & Google Calendar (20 min)

### 10.1 Anki-Integration

**Voraussetzung:** Anki Desktop installiert + AnkiConnect Plugin in Anki

```
Anki öffnen → Tools → Add-ons → Get Add-ons
Code: 2055492159 (AnkiConnect)
Neustart Anki
```

**Obsidian to Anki Plugin konfigurieren:**
Settings → Obsidian to Anki:
```
Anki Connect URL: http://localhost:8765
Default deck: Obsidian
Default note type: Basic

Flashcard-Syntax:
START
Basic
Frage: Was ist KL-Divergenz?
Antwort: $$D_{KL}(P||Q) = \sum_x P(x)\log\frac{P(x)}{Q(x)}$$
END
```

**Karten generieren:**
`CMD+SHIFT+P` → **Anki: Sync notes**

### 10.2 Google Calendar

**Full Calendar Plugin:**
1. Settings → Full Calendar
2. **Add Calendar Source** → Google Calendar (iCal)
3. In Google Calendar: Kalender-Einstellungen → "Öffentliche Adresse im iCal-Format" kopieren
4. URL in Full Calendar einfügen
5. Kalender erscheint in Obsidian (Read-only)

---

## Abschluss — Erster Workflow-Tag

Nach dem kompletten Setup, so sieht dein erster Tag aus:

### Morgens (7 min)
```
1. Obsidian öffnen → Home.md zeigt alles
2. Calendar-Icon in Sidebar → Heute klicken → Daily Note öffnet sich
3. Top 3 Ziele eintragen
4. Tasks checken (Dataview zeigt überfällige automatisch)
```

### Beim Lernen
```
1. Modul-Übersicht öffnen (_Übersicht.md)
2. Neue Notiz in 01 - Uni/[Sem]/[Modul]/Notizen/
3. Konzepte sofort verlinken: [[Gradient Descent]]
4. Flashcard am Ende: #card
```

### Neues Paper
```
1. PDF in 08 - Assets/Papers/ ablegen
2. CMD+SHIFT+P → Citations: Open literature note
3. Template füllt sich automatisch
4. GoodNotes Deep Link einfügen
```

### Abends (5 min)
```
1. Daily Note End-of-Day ausfüllen
2. Obsidian Git: CMD+SHIFT+P → "Git: Commit all changes"
3. Auto-push läuft → iPad & iPhone sync
```

### Freitags (20 min)
```
1. Calendar → Aktuelle Woche → Weekly Note erstellen
2. Weekly Review Template ausfüllen
3. Offene Tasks aus Dataview reviewen
4. Nächste Woche grob planen
```

---

## Troubleshooting

| Problem | Lösung |
|---|---|
| Dataview zeigt nichts | YAML Frontmatter checken (gültige Felder?) |
| Git-Push schlägt fehl | `git pull --rebase` im Terminal |
| Templates funktionieren nicht | Settings → Templater → Template folder korrekt? |
| Local REST API nicht erreichbar | Obsidian muss offen sein; Port 27123 checken |
| Anki Sync schlägt fehl | Anki Desktop muss offen sein während Sync |
| Links nach Migration kaputt | VSCode: Regex Suche `\s[0-9a-f]{32}` → ersetzen |
| iPad sync zu langsam | Working Copy → Manual Pull morgens/abends |

---

## Cheatsheet — Wichtigste Shortcuts

| Shortcut | Aktion |
|---|---|
| `CMD+N` | Neue Note (landet in Inbox) |
| `CMD+O` | Quick Switcher (Note suchen) |
| `CMD+SHIFT+P` | Command Palette |
| `CMD+P` | Command Palette (Alternative) |
| `CMD+G` | Graph View |
| `CMD+E` | Edit / Preview wechseln |
| `[[` | Wikilink einfügen |
| `CMD+T` | Templater: Template einfügen |
| `CMD+SHIFT+F` | Vault-weite Suche |
| Sidebar-Kalender | Daily Note öffnen |
| `CMD+L` (VSCode) | Claude via Continue.dev |

---

*Anleitung erstellt: Juni 2026*
*Vault: budermike/obsidian-vault (Private)*
*Bei Fragen: Alle Phasen sind unabhängig — du kannst einzelne überspringen und später nachholen.*
