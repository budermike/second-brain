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
- 

## 💭 Gedanken & Ideen
- 

## 🌙 End-of-Day
**Lief gut:**
**Morgen:**
**Energie (1–5):** <% tp.file.cursor() %>

---
⬅ [[<% tp.date.now("YYYY-MM-DD", -1) %>]] · ➡ [[<% tp.date.now("YYYY-MM-DD", 1) %>]]
