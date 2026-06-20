---
titel: "<% tp.file.title %>" 
modul: "" 
kürzel: "" 
semester: HS25 
typ: zusammenfassung 
erstellt: <% tp.date.now("YYYY-MM-DD") %> 
aktualisiert: <% tp.date.now("YYYY-MM-DD") %> 
prüfung: 
fortschritt: 0 
tags: [uni, zusammenfassung]
---
# <% tp.file.title %>

> **Modul:** · **Prüfung:** · **Erstellt:** <% tp.date.now("DD. MMMM YYYY") %>

## 📊 Fortschritt

```dataview
TABLE WITHOUT ID
  choice(fortschritt >= 80, "🟢 Bereit", choice(fortschritt >= 50, "🟡 In Arbeit", "🔴 Ausstehend")) AS "Status",
  string(fortschritt) + "%" AS "Fortschritt",
  prüfung AS "Prüfungsdatum"
WHERE file = this.file
```

### Topic-Checkliste

- [ ]
- [ ]
- [ ]
- [ ]

---

## 🗺️ Übersicht & Struktur

> Kurze Übersicht über die Hauptthemen und wie sie zusammenhängen. Kann auch als Mindmap in Excalidraw ergänzt werden: [[<% tp.file.title %>.excalidraw]]

---

## 📖 Inhalte


$$

$$

---

## ⚡ Kurzfassung (für den Tag vor der Prüfung)

> Maximal 10 Punkte — das Allerwichtigste

---

## 🔗 Verknüpfte Notizen

```dataview
LIST
FROM "01 - Uni"
WHERE modul = this.modul AND typ = "notiz"
SORT file.name ASC
```

---

## ❓ Noch unklar

> [!warning] Offene Punkte Was vor der Prüfung noch geklärt werden muss:
> 
> - [ ]
> - [ ]