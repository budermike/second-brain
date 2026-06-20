---
modul: Untitled
kürzel: ""
semester: HS25
ects:
dozent: ""
gruppe: AMML
cover_emoji: 📖
status: aktiv
prüfung:
prüfungsform: ""
tags:
  - uni
  - modul
---
# Untitled

## 📈 Übersicht

```dataview
TABLE ects, dozent, prüfungsform, prüfung AS "Prüfungsdatum"
WHERE file = this.file
```

## 📖 Notizen
```dataview
LIST FROM "HS25/Notizen" SORT file.mtime DESC
```

## 🏋️ Übungen
```dataview
TABLE status, due AS "Abgabe"
FROM "HS25/Übungen"
SORT due ASC
```

## ✅ Offene Tasks
```dataview
TASK FROM "HS25" WHERE !completed SORT due ASC
```

## 📎 Skripte
> `08 - Assets/Skripts/Untitled/`

## 🔗 Verknüpfte Konzepte