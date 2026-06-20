---
epoch: 1781729908492
modelKey: "gemma4:e4b|ollama"
topic: "Liste aller Vault-Inhalte"



tags:
  - copilot-conversation
---

**user**: was ist alles in meinem vault
[Timestamp: 2026/06/17 22:58:28]

**ai**: Basierend auf den bereitgestellten Dokumenten enthält dein Obsidian-Vault eine strukturierte Sammlung von Notizen, Templates und Assets. Hier ist ein Überblick über die Inhalte:

### 1. Ordnerstruktur (Vault-Struktur) [^3]
Der Vault folgt einer numerisch sortierten Struktur zur Organisation verschiedener Lebensbereiche:

| Nummer | Kategorie | Inhalt / Unterpunkte |
|---|---|---|
| **00** | Inbox | Temporäre Notizen, die noch nicht kategorisiert sind. |
| **01** | Uni/HS25 | Prüfungsunterlagen und Vorlesungsmitschriften der Hochschule 2025. |
| **02** | Projekte/Maker & Research | Maker-Projekte (Pikon, Planter-Buddy, Binary-Clock) sowie Forschungsprojekte (CNF-RNA). Ein Archiv-Ordner ist ebenfalls vorhanden. |
| **03** | Rollen | Notizen für die Rolle als DM3L Student Rep (Meetings, Anliegen) und FvM Events/Peer Consultation. |
| **04** | Research/Papers & Ideen | Forschungsarbeiten und gesammelte Ideen. |
| **05** | Knowledge | Wissensbasis in Mathematik, ML-Konzepte und CS. |
| **06** | Journal/Daily, Weekly, Monthly | Tagebuch-Notizen (Daily), Wochenrückblicke (Weekly) und Monatsberichte (Monthly). |
| **07** | Code/Cheatsheets & Snippets & Repos | Programmierhilfen, Code-Schnipsel und Repositorys. |
| **08** | Assets/Papers, Skripts, Bilder | Externe Dateien wie PDF-Papiere, Python-Skripte und Bilddateien. Hier wird auch die Zotero-Bibliothek (`library.json`) gespeichert [^9]. |
| **09** | Archiv/M3SA | Langzeitarchiv für spezifische Projekte (z.B. M3SA). |
| **10** | Templates | Vorlagen-Ordner, z.B. `paper.md`, `daily.md` und `weekly.md`. Dieser Ordner wird von Foam ignoriert [^9]. |

### 2. Home Dashboard (`Home.md`) [^5]
Im Root des Vaults befindet sich eine zentrale Datei namens **[[Home]]**. Diese dient als Startpunkt (Dashboard) und zeigt:
*   Einen persönlichen Begrüßungstext ("🏠 Mike Buder").
*   Eine Liste aller unvollendeten Aufgaben (`TASK`), die bis heute fällig sind, sortiert nach Fälligkeit [^5].

### 3. Konfiguration & Plugins
Der Vault ist mit spezifischen Obsidian-Plugins konfiguriert:
*   **Dataview:** Für Datenbankabfragen (z.B. in der Home-Dashboard) [^10].
*   **Templater:** Automatische Generierung von Daily/Weekly Notes basierend auf Templates im Ordner `10 - Templates` [^10].
*   **Tasks & Calendar:** Verwaltung und Visualisierung von Aufgaben und Terminen (Startwoche: Montag, 250 Wörter pro Punkt) [^10].
*   **Obsidian Git:** Automatische Synchronisation mit GitHub. Das Plugin commitet alle 20 Minuten automatisch ("vault: auto-save {{date}}") und synchronisiert bei Start oder nach Änderungen [^6][^8].
*   **Minimal Theme & Style Settings:** Für das visuelle Design (z.B. dunkles Farbschema `#1a1a2e`) [^9].

### 4. Externe Integrationen
Der Vault ist mit externen Tools verbunden:
*   **Zotero:** Die Bibliothek wird als JSON-Datei (`library.json`) im Ordner `08 - Assets` gespeichert und automatisch synchronisiert [^7].
*   **Claude Code / Continue.dev:** KI-Assistent, der direkt aus dem Vault-PDFs Paper-Zusammenfassungen erstellt oder fehlende Links vorschlägt. Dies wird über die Konfiguration in VSCode (`~/.continue/config.json`) gesteuert [^8][^12].
*   **Excalidraw:** Handgezeichnete Diagramme (z.B. `CNF-Architektur.excalidraw`), die direkt im Vault gespeichert und eingebettet werden können [^10].

### 5. Synchronisation & Backup
Der gesamte Ordner ist ein Git-Repository (`budermike/obsidian-vault`) auf GitHub gehostet, was eine Versionierung ermöglicht. Für den Sync mit einem iPad wird empfohlen, die App **Working Copy** zu nutzen, um das Repository zu klonen und Änderungen manuell oder automatisch (Auto Fetch) abzurufen [^13].

#### Sources
[^1]: [[notion-to-obsidian-anleitung]]
[^2]: [[notion-to-obsidian-anleitung]]
[^3]: [[notion-to-obsidian-anleitung]]
[^4]: [[notion-to-obsidian-anleitung]]
[^5]: [[notion-to-obsidian-anleitung]]
[^6]: [[notion-to-obsidian-anleitung]]
[^7]: [[notion-to-obsidian-anleitung]]
[^8]: [[notion-to-obsidian-anleitung]]
[^9]: [[notion-to-obsidian-anleitung]]
[^10]: [[notion-to-obsidian-anleitung]]
[^11]: [[obsidian-moeglichkeiten-amml]]
[^12]: [[notion-to-obsidian-anleitung]]
[^13]: [[notion-to-obsidian-anleitung]]
[Timestamp: 2026/06/17 23:05:02]

**user**: was ist in meinem vault
[Context: Notes: notion-to-obsidian-anleitung.md]
[Timestamp: 2026/06/17 23:12:02]

**ai**: Dein Obsidian Vault, das als [[notion-to-obsidian-anleitung]] dokumentiert wurde, ist sehr umfassend strukturiert und dient als zentrales Wissensmanagement-System. Es umfasst eine detaillierte Ordnerstruktur, viele Plugins und spezifische Workflows für verschiedene Lernbereiche.

Hier ist eine Zusammenfassung dessen, was in deinem Vault enthalten ist:

### 1. Struktur und Organisation
Der Vault ist nach einem klaren Schema organisiert, das durch numerische Präfixe unterstützt wird [^3]:

*   **00 - Inbox:** Für temporäre Notizen.
*   **01 - Uni/HS25:** Speziell für deine Studienunterlagen der Hochschule 2025.
*   **02 - Projekte/Maker & Research:** Enthält Unterordner für verschiedene Maker-Projekte (wie Pikon, Planter-Buddy) und Forschungsbereiche wie CNF-RNA [^3].
*   **03 - Rollen:** Notizen zu deinen verschiedenen Rollen (z.B. DM3L Student Rep oder FvM Events).
*   **04 - Research/Papers & Ideen:** Dein Bereich für wissenschaftliche Arbeiten und gesammelte Ideen.
*   **05 - Knowledge:** Deine Wissensbasis, unterteilt in Mathematik, ML-Konzepte und CS [^3].
*   **06 - Journal/Daily, Weekly, Monthly:** Der Ort für deine täglichen, wöchentlichen und monatlichen Reflexionen (Journaling) [^3].
*   **07 - Code/Cheatsheets & Snippets & Repos:** Dein technischer Bereich.
*   **08 - Assets/Papers, Skripts, Bilder:** Ein Speicherort für externe Dateien wie PDFs oder Zotero-Datenbanken (`library.json`) [^3].
*   **09 - Archiv/M3SA:** Für archivierte Materialien.
*   **10 - Templates:** Enthält alle Vorlagen (z.B. `daily.md`, `paper.md`), die du für neue Notizen verwendest [^3].

### 2. Kernfunktionen und Tools
Der Vault ist mit vielen Plugins ausgestattet, um die Funktionalität zu erweitern:

*   **Dashboard (`Home.md`):** Dies ist dein zentraler Startpunkt, der automatisch über **Dataview** folgende Informationen anzeigt:
    *   Überfällige Aufgaben (Tasks) [^5].
    *   Übersicht über Module und Projekte.
    *   Deine Leseliste für Papers.
*   **Aufgabenmanagement:** Das **Tasks**-Plugin verwaltet alle ToDos, die in deinen Notizen verstreut sind.
*   **Wissensverknüpfung:** Du nutzt Templates wie `konzept.md` mit mathematischen Formeln ($$...$$) und Verlinkungen, um Konzepte zu verknüpfen [^3].
*   **KI-Integration:** Über **Continue.dev** kannst du Claude direkt im Vault nutzen, um beispielsweise Paper-Notizen aus PDFs zu erstellen oder Zusammenfassungen zu generieren [^8][^9].

### 3. Workflow-Elemente (Templates)
Du hast spezifische Templates für verschiedene Arten von Inhalten erstellt:

*   **Paper Note (`paper.md`):** Für wissenschaftliche Artikel, mit Feldern für Kernaussage, Methodik und Relevanz.
*   **Modul-Übersicht (`modul.md`):** Eine zentrale Seite pro Modul, die automatisch alle zugehörigen Notizen und Aufgaben auflistet [^3].
*   **Meeting Note (`meeting.md`):** Strukturiert für Protokolle mit klaren Action Items.

### 4. Synchronisation und Backup
Der Vault ist professionell auf mehreren Ebenen gesichert:

*   **Git-Sync:** Der gesamte Ordner wird als Git-Repository verwaltet, was eine vollständige Versionskontrolle ermöglicht [^6].
*   **Multi-Device Sync:** Für iPad/iPhone nutzt du die **Working Copy App**, um das Repository zu synchronisieren [^13].
*   **Zotero Integration:** Deine Literaturdatenbank wird über `library.json` integriert, und das **Citations**-Plugin ermöglicht dir das automatische Erstellen von Paper-Notizen basierend auf Zotero-Einträgen [^7].

#### Quellen
[^1]: [[notion-to-obsidian-anleitung]]
[^2]: [[notion-to-obsidian-anleitung]]
[^3]: [[notion-to-obsidian-anleitung]]
[^5]: [[notion-to-obsidian-anleitung]]
[^6]: [[notion-to-obsidian-anleitung]]
[^7]: [[notion-to-obsidian-anleitung]]
[^8]: [[notion-to-obsidian-anleitung]]
[^9]: [[notion-to-obsidian-anleitung]]
[^10]: [[notion-to-obsidian-anleitung]]
[^13]: [[notion-to-obsidian-anleitung]]
[Timestamp: 2026/06/17 23:20:42]