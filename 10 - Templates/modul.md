---
modul: "<% tp.file.title %>"
kürzel: ""
semester: HS25
ects: 
dozent: ""
gruppe: AMML
cover_emoji: 📖
status: aktiv
prüfung: 
prüfungsform: ""
tags: [uni, modul]
---
# <% tp.file.title %>

## 📈 Übersicht

```dataview
TABLE ects, dozent, prüfungsform, prüfung AS "Prüfungsdatum"
WHERE file = this.file
```

## 📖 Notizen
```dataview
LIST FROM "<% tp.file.folder() %>/Notizen" SORT file.mtime DESC
```

## 🏋️ Übungen
```dataview
TABLE status, due AS "Abgabe"
FROM "<% tp.file.folder() %>/Übungen"
SORT due ASC
```

## ✅ Offene Tasks
```dataview
TASK FROM "<% tp.file.folder() %>" WHERE !completed SORT due ASC
```

## 📎 Skripte
> `08 - Assets/Skripts/<% tp.file.title %>/`

## 🔗 Verknüpfte Konzepte