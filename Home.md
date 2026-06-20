---
cssclass: dashboard wide-page
tags:
  - home
  - dashboard
---
---

```dataviewjs
// ═══════════════════════════════════════════════════════
//  MIKE BUDER — HOME DASHBOARD
//  Credits werden automatisch aus Modul-Notes berechnet
//  Modul-Frontmatter braucht: modul, semester, ects, status
//  Status-Werte: bestanden | aktiv | geplant
// ═══════════════════════════════════════════════════════

const CFG = {
  name:         "Mike Buder",
  subtitle:     "AMML · UZH · Semester 3",
  uni_path:     "01 - Uni",          // alle Semester-Unterordner werden gescannt
  proj_path:    "02 - Projekte",
  termin_tag:   "termin",
  todo_tag:     "todo",
  credits_ziel: 180,                  // Abschluss-ECTS (fix)
  groups: {
    AMML: { color:"#7C6AF7", bg:"#1e1830" },
    CS:   { color:"#3B82F6", bg:"#151e30" },
    MAT:  { color:"#10B981", bg:"#0f2420" },
  },
  nav: [
    { label:"📚 Skripts",  path:"01 - Uni" },
    { label:"🏋️ Übungen", path:"01 - Uni" },
    { label:"📋 Module",   path:"01 - Uni" },
    { label:"📅 Journal",  path:"06 - Journal" },
    { label:"🔨 Projects", path:"02 - Projekte" },
    { label:"🎖️ M3L Rep", path:"03 - Rollen/DM3L-Student-Rep" },
    { label:"🔬 Research", path:"04 - Research" },
  ]
};

// ── HELPERS ─────────────────────────────────────────────
const c      = dv.container;
const today  = dv.date("today");
const ns     = "http://www.w3.org/2000/svg";
const mkSVG  = (tag, attrs={}) => {
  const e = document.createElementNS(ns, tag);
  for (const [k,v] of Object.entries(attrs)) e.setAttribute(k,v);
  return e;
};
const openFile = path => app.workspace.openLinkText(path, "");
const dueLabel = d => {
  if (!d) return { text:"Kein Datum", cls:"" };
  const diff = d.diff(today,"days").days;
  if (diff < 0)  return { text:`⚠ ${d.toFormat("dd.MM")} überfällig`, cls:"mb-late" };
  if (diff <= 3) return { text:`📅 ${d.toFormat("dd. MMM")} — bald`,   cls:"mb-soon" };
  return { text:`📅 ${d.toFormat("dd. MMM yyyy")}`, cls:"" };
};
const artCls = a => {
  if (!a) return "mb-art mb-art-e";
  const l = a.toLowerCase();
  if (l.includes("prüf"))  return "mb-art mb-art-p";
  if (l.includes("abgab")) return "mb-art mb-art-a";
  if (l.includes("meet"))  return "mb-art mb-art-m";
  return "mb-art mb-art-e";
};

// ── SEMESTER SORT ────────────────────────────────────────
// HS24 < FS25 < HS25 < FS26 ...
const semOrder = sem => {
  if (!sem || sem.length < 4) return 9999;
  const type = sem.substring(0,2).toUpperCase();
  const year = parseInt(sem.substring(2));
  const fy   = year < 100 ? 2000 + year : year;
  return fy * 2 + (type === "HS" ? 1 : 0);
};

// ── DATA QUERIES ─────────────────────────────────────────
// Alle Modul-Notes (alle Semester)
const allModules = dv.pages(`"${CFG.uni_path}"`)
  .where(p => p.modul && p.semester && p.ects)
  .array();

// Module im aktuellen Semester (für Galerie)
const curSemester = allModules.length
  ? [...new Set(allModules.map(m => m.semester))].sort((a,b) => semOrder(b)-semOrder(a))[0]
  : null;
const curModules = allModules.filter(m => m.semester === curSemester);

// Alle einzigartigen Semester, chronologisch sortiert
const semesters = [...new Set(allModules.map(m => m.semester))]
  .sort((a,b) => semOrder(a) - semOrder(b));

// ── CREDITS BERECHNEN ────────────────────────────────────
// Für jedes Semester: kumulative ECTS (bestanden) + (alle geplant)
let cumBestanden = 0;
let cumGeplant   = 0;
const chartData  = semesters.map(sem => {
  const semMods    = allModules.filter(m => m.semester === sem);
  const ectsB      = semMods.filter(m => m.status === "bestanden").reduce((s,m) => s+(m.ects||0), 0);
  const ectsAll    = semMods.reduce((s,m) => s+(m.ects||0), 0);
  cumBestanden    += ectsB;
  cumGeplant      += ectsAll;
  const hasBest    = ectsB > 0;
  return { sem, cumBestanden, cumGeplant, hasBest, ectsAll };
});

// Letzte Linie der "Bestanden"-Linie
const lastBestIdx = [...chartData].reverse().findIndex(d => d.hasBest);
const stopBestAt  = lastBestIdx >= 0 ? chartData.length - 1 - lastBestIdx : -1;

const curEcts = stopBestAt >= 0 ? chartData[stopBestAt].cumBestanden : 0;
const pct     = Math.min(100, (curEcts / CFG.credits_ziel) * 100).toFixed(0);

// Tasks + Projekte + Termine
const tasks    = dv.pages().where(p => p.tags?.includes(CFG.todo_tag))
  .filter(t => t.status !== "done" && t.status !== "Done")
  .array().sort((a,b) => {
    if (!a.due && !b.due) return 0;
    if (!a.due) return 1; if (!b.due) return -1;
    return a.due - b.due;
  });
const projects = dv.pages(`"${CFG.proj_path}"`).where(p => p.status === "aktiv").array();
const termine  = dv.pages().where(p => p.tags?.includes(CFG.termin_tag) && p.date >= today)
  .array().sort((a,b) => a.date-b.date).slice(0,8);

// ── STYLES ──────────────────────────────────────────────
const st = c.createEl("style");
st.textContent = `
.mb { font-family:var(--font-interface,system-ui,sans-serif); }
.mb-hdr { background:linear-gradient(135deg,#1a1525,#151520); border:1px solid #2e2840; border-radius:10px; padding:14px 18px; margin-bottom:10px; display:flex; align-items:center; justify-content:space-between; gap:12px; }
.mb-hdr h1 { font-size:20px; font-weight:600; color:#f0f0f0; margin:0; letter-spacing:-.3px; }
.mb-hdr p  { font-size:12px; color:#555; margin:3px 0 0; }
.mb-hright { display:flex; flex-direction:column; align-items:flex-end; gap:7px; }
.mb-pills  { display:flex; gap:5px; }
.mb-pill   { background:#1e1e2e; border:1px solid #2e2e4e; border-radius:20px; padding:3px 10px; font-size:11px; color:#777; }
.mb-pill b { color:#7C6AF7; }
.mb-ew     { display:flex; align-items:center; gap:8px; }
.mb-ebar   { width:130px; height:4px; background:#252530; border-radius:2px; overflow:hidden; }
.mb-efill  { height:100%; background:linear-gradient(90deg,#7C6AF7,#a78bfa); border-radius:2px; transition:width .6s ease; }
.mb-elbl   { font-size:11px; color:#555; white-space:nowrap; }
.mb-elbl b { color:#7C6AF7; }
.mb-nav { display:flex; flex-wrap:wrap; gap:5px; margin-bottom:10px; }
.mb-nb  { background:#1a1a1a; border:1px solid #252525; border-radius:6px; padding:5px 11px; font-size:12px; color:#666; cursor:pointer; transition:all .12s; }
.mb-nb:hover { border-color:#7C6AF7; color:#c4b8ff; background:#1e1a2e; }
.mb-grid { display:grid; grid-template-columns:1.15fr 1fr; gap:10px; margin-bottom:10px; align-items:start; }
.mb-left { display:flex; flex-direction:column; gap:0; }
.mb-card { background:#161616; border:1px solid #222; border-radius:10px; padding:13px; }
.mb-left-card { background:#161616; border:1px solid #222; border-radius:10px; padding:13px; }
.mb-st { font-size:10px; font-weight:700; text-transform:uppercase; letter-spacing:.08em; color:#444; display:flex; align-items:center; gap:6px; margin-bottom:10px; }
.mb-dot { width:6px; height:6px; border-radius:50%; flex-shrink:0; }
.mb-div { border:none; border-top:1px solid #1e1e1e; margin:12px 0; }

/* Module */
.mb-glbl { display:inline-block; font-size:10px; font-weight:700; text-transform:uppercase; letter-spacing:.1em; padding:2px 8px; border-radius:4px; margin-bottom:7px; }
.mb-mgrid { display:grid; grid-template-columns:repeat(3,1fr); gap:7px; margin-bottom:9px; }
.mb-mc { border:1px solid #222; border-radius:8px; overflow:hidden; cursor:pointer; background:#1b1b1b; transition:transform .1s; }
.mb-mc:hover { transform:translateY(-1px); }
.mb-mcov { height:40px; display:flex; align-items:center; justify-content:center; font-size:19px; background:#141414; }
.mb-mi   { padding:5px 8px; }
.mb-mn   { font-size:11px; font-weight:500; color:#e0e0e0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.mb-mk   { font-size:10px; color:#3a3a3a; margin-top:1px; }
.mb-msts { font-size:9px; margin-top:2px; }
.mb-best { color:#34d399; } .mb-aktiv { color:#F59E0B; } .mb-gepl { color:#555; }

/* Tasks */
.mb-task { display:flex; align-items:flex-start; gap:7px; padding:7px 0; border-bottom:1px solid #1d1d1d; }
.mb-task:last-of-type { border-bottom:none; }
.mb-badge { flex-shrink:0; font-size:9px; font-weight:700; padding:2px 6px; border-radius:4px; margin-top:1px; }
.mb-doing { background:#2a1f00; color:#F59E0B; }
.mb-todo  { background:#1e1e1e; color:#555; }
.mb-tn    { font-size:12px; color:#ddd; cursor:pointer; }
.mb-tn:hover { color:#a78bfa; }
.mb-td    { font-size:10px; color:#3a3a3a; margin-top:1px; }
.mb-soon  { color:#F59E0B !important; }
.mb-late  { color:#ef4444 !important; }

/* Projects */
.mb-prow { display:flex; align-items:center; gap:7px; padding:5px 0; border-bottom:1px solid #1d1d1d; }
.mb-prow:last-of-type { border-bottom:none; }
.mb-pt   { font-size:9px; font-weight:700; padding:2px 6px; border-radius:4px; flex-shrink:0; }
.mb-res  { background:#1e1a2e; color:#a78bfa; }
.mb-mak  { background:#0f2a1a; color:#34d399; }
.mb-pn   { font-size:12px; color:#ccc; cursor:pointer; }
.mb-pn:hover { color:#a78bfa; }
.mb-pd   { font-size:10px; color:#3a3a3a; margin-top:1px; }

/* Termine */
.mb-bot { background:#161616; border:1px solid #222; border-radius:10px; padding:13px; }
.mb-tbl { width:100%; border-collapse:collapse; }
.mb-tbl th { font-size:9px; font-weight:700; text-transform:uppercase; letter-spacing:.08em; color:#3a3a3a; text-align:left; padding:3px 8px 8px; border-bottom:1px solid #1e1e1e; }
.mb-tbl td { padding:7px 8px; font-size:12px; color:#aaa; border-bottom:1px solid #191919; vertical-align:middle; }
.mb-tbl tr:last-child td { border-bottom:none; }
.mb-art   { font-size:9px; font-weight:700; padding:2px 7px; border-radius:4px; }
.mb-art-p { background:#2a0a0a; color:#f87171; }
.mb-art-a { background:#2a1800; color:#fbbf24; }
.mb-art-m { background:#1a1a2e; color:#a78bfa; }
.mb-art-e { background:#0a2a18; color:#34d399; }
.mb-tag   { font-size:10px; color:#444; background:#1e1e1e; padding:1px 6px; border-radius:3px; }
.mb-empty { font-size:12px; color:#3a3a3a; padding:6px 2px; font-style:italic; }
`;

// ── ROOT ────────────────────────────────────────────────
const root = c.createEl("div",{cls:"mb"});

// ── HEADER ──────────────────────────────────────────────
const hdr = root.createEl("div",{cls:"mb-hdr"});
const hl  = hdr.createEl("div");
hl.createEl("h1",{text:CFG.name});
hl.createEl("p",{text:`${CFG.subtitle} · ${curSemester || ""}`});
const hr2  = hdr.createEl("div",{cls:"mb-hright"});
const pills = hr2.createEl("div",{cls:"mb-pills"});
const mkPill = (val,lbl) => { const p=pills.createEl("div",{cls:"mb-pill"}); p.innerHTML=`<b>${val}</b> ${lbl}`; };
mkPill(allModules.filter(m=>m.status==="bestanden").length, "bestanden");
mkPill(curModules.length, "aktuell");
mkPill(projects.length, "Projekte");
const ew = hr2.createEl("div",{cls:"mb-ew"});
ew.createEl("div",{cls:"mb-ebar"}).createEl("div",{cls:"mb-efill",attr:{style:`width:${pct}%`}});
const elbl = ew.createEl("div",{cls:"mb-elbl"});
elbl.innerHTML = `<b>${curEcts}</b> / ${CFG.credits_ziel} ECTS`;

// ── NAV ─────────────────────────────────────────────────
const nav = root.createEl("div",{cls:"mb-nav"});
for (const n of CFG.nav) {
  const btn = nav.createEl("div",{cls:"mb-nb",text:n.label});
  btn.onclick = () => openFile(n.path);
}

// ── 2-COLUMN GRID ───────────────────────────────────────
const grid  = root.createEl("div",{cls:"mb-grid"});
const leftCard  = grid.createEl("div",{cls:"mb-left-card"});
const rightCard = grid.createEl("div",{cls:"mb-card"});

// ╔═══════════════════════════════╗
// ║  LEFT — CHART (oben)         ║
// ╚═══════════════════════════════╝
const cst = leftCard.createEl("div",{cls:"mb-st"});
cst.createEl("div",{cls:"mb-dot",attr:{style:"background:#10B981"}});
cst.createEl("span",{text:"Credits Verlauf"});

if (chartData.length === 0) {
  leftCard.createEl("div",{cls:"mb-empty",text:"Keine Module mit semester: und ects: gefunden"});
} else {
  // SVG Chart — dynamisch aus vault-Daten
  const W=320, H=115, PL=26, PR=24, PT=8, PB=22;
  const cW=W-PL-PR, cH=H-PT-PB;
  const maxV = Math.max(CFG.credits_ziel * 1.05, chartData[chartData.length-1].cumGeplant * 1.05);
  const n    = chartData.length;
  const toX  = i => PL + (n > 1 ? i*(cW/(n-1)) : cW/2);
  const toY  = v => PT + cH - (v/maxV)*cH;

  const svg = leftCard.createEl("svg");
  svg.setAttribute("viewBox",`0 0 ${W} ${H}`);
  svg.style.cssText = "width:100%;display:block;";

  // Defs: zwei Gradienten
  const defs = svg.appendChild(mkSVG("defs"));
  const gB = defs.appendChild(mkSVG("linearGradient",{id:"gBest",x1:"0",y1:"0",x2:"0",y2:"1"}));
  gB.appendChild(mkSVG("stop",{offset:"0%","stop-color":"#7C6AF7","stop-opacity":"0.30"}));
  gB.appendChild(mkSVG("stop",{offset:"100%","stop-color":"#7C6AF7","stop-opacity":"0.02"}));

  // Grid-Linien + Y-Labels
  const steps = [50,100,150,200].filter(v => v <= maxV + 10);
  steps.forEach(v => {
    const y = toY(v);
    svg.appendChild(mkSVG("line",{x1:PL,y1:y,x2:W-PR,y2:y,stroke:"#1e1e1e","stroke-width":"1"}));
    const t = svg.appendChild(mkSVG("text",{x:PL-3,y:y+3,"text-anchor":"end",fill:"#333","font-size":"7"}));
    t.textContent = v;
  });

  // Ziel-Linie
  const zy = toY(CFG.credits_ziel);
  svg.appendChild(mkSVG("line",{x1:PL,y1:zy,x2:W-PR,y2:zy,stroke:"#10B981","stroke-width":"0.8","stroke-dasharray":"2,3",opacity:"0.7"}));
  const zt = svg.appendChild(mkSVG("text",{x:W-PR+2,y:zy+3,fill:"#10B981","font-size":"6.5"}));
  zt.textContent = `${CFG.credits_ziel}`;

  // ── LINIE 2: Geplant (gestrichelt, heller) ──
  const projPts = chartData.map((d,i) => `${toX(i)},${toY(d.cumGeplant)}`).join(" ");
  svg.appendChild(mkSVG("polyline",{
    points: projPts,
    fill:"none", stroke:"#7C6AF7", "stroke-width":"1.2",
    "stroke-dasharray":"3,3", opacity:"0.35"
  }));
  // Dot am Ende
  const lastP = chartData[chartData.length-1];
  const lpX = toX(chartData.length-1), lpY = toY(lastP.cumGeplant);
  svg.appendChild(mkSVG("circle",{cx:lpX,cy:lpY,r:"2",fill:"#7C6AF7",opacity:"0.4"}));
  const projLbl = svg.appendChild(mkSVG("text",{x:lpX,y:lpY-4,"text-anchor":"middle",fill:"#666","font-size":"7","font-style":"italic"}));
  projLbl.textContent = lastP.cumGeplant;

  // ── LINIE 1: Bestanden (voll ausgefüllt) ──
  // Nur bis letztes Semester mit bestandenen Modulen
  const bestDone = chartData.filter(d => d.hasBest);
  if (bestDone.length > 0) {
    const bestPts = bestDone.map(d => {
      const i = chartData.indexOf(d);
      return `${toX(i)},${toY(d.cumBestanden)}`;
    }).join(" ");

    // Area fill
    const firstI = chartData.indexOf(bestDone[0]);
    const lastI  = chartData.indexOf(bestDone[bestDone.length-1]);
    svg.appendChild(mkSVG("path",{
      d:`M${toX(firstI)},${toY(0)} ${bestPts} L${toX(lastI)},${toY(0)} Z`,
      fill:"url(#gBest)"
    }));

    // Solid line
    svg.appendChild(mkSVG("polyline",{
      points: bestPts,
      fill:"none", stroke:"#7C6AF7", "stroke-width":"2",
      "stroke-linecap":"round", "stroke-linejoin":"round"
    }));

    // Punkte + Labels
    bestDone.forEach(d => {
      const i = chartData.indexOf(d);
      const x = toX(i), y = toY(d.cumBestanden);
      svg.appendChild(mkSVG("circle",{cx:x,cy:y,r:"3",fill:"#7C6AF7",stroke:"#111","stroke-width":"1"}));
      const t = svg.appendChild(mkSVG("text",{x,y:y-5,"text-anchor":"middle",fill:"#9b8ff5","font-size":"7.5","font-weight":"700"}));
      t.textContent = d.cumBestanden;
    });
  }

  // X-Labels (Semester)
  chartData.forEach((d,i) => {
    const isBest = d.hasBest;
    const xl = svg.appendChild(mkSVG("text",{x:toX(i),y:H-2,"text-anchor":"middle",fill:isBest?"#555":"#2e2e2e","font-size":"6.5"}));
    xl.textContent = d.sem;
  });

  // Legende
  const leg = leftCard.createEl("div");
  leg.style.cssText = "display:flex;gap:12px;margin-top:5px;font-size:10px;color:#3a3a3a;";
  [["#7C6AF7","Bestanden",false],["rgba(124,106,247,.5)","Geplant",true],["#10B981","Ziel ("+CFG.credits_ziel+")",false]].forEach(([col,lbl,dash])=>{
    const it = leg.createEl("div");
    it.style.cssText = "display:flex;align-items:center;gap:4px;";
    const d = it.createEl("div");
    d.style.cssText = `width:14px;height:2px;background:${col};flex-shrink:0;${dash?"border-top:1px dashed "+col+";background:none;":""}`;
    it.createEl("span",{text:lbl});
  });
}

// ── Trennlinie ───────────────────────────────────────────
leftCard.createEl("hr",{cls:"mb-div"});

// ╔═══════════════════════════════╗
// ║  LEFT — MODULE (unten)       ║
// ╚═══════════════════════════════╝
const mst = leftCard.createEl("div",{cls:"mb-st"});
mst.createEl("div",{cls:"mb-dot",attr:{style:"background:#7C6AF7"}});
mst.createEl("span",{text:`Module — ${curSemester || "Aktuell"}`});

if (curModules.length === 0) {
  leftCard.createEl("div",{cls:"mb-empty",text:"Keine Module im aktuellen Semester — füge semester: und modul: ins Frontmatter ein"});
} else {
  const groups = {};
  for (const p of curModules) {
    const g = p.gruppe || "Andere";
    if (!groups[g]) groups[g] = [];
    groups[g].push(p);
  }
  for (const [gname, mods] of Object.entries(groups)) {
    const gcfg = CFG.groups[gname] || {color:"#555",bg:"#1e1e1e"};
    const glbl = leftCard.createEl("div",{cls:"mb-glbl"});
    glbl.style.background = gcfg.bg;
    glbl.style.color = gcfg.color;
    glbl.textContent = `${gname} · ${mods.length}`;

    const mg = leftCard.createEl("div",{cls:"mb-mgrid"});
    for (const p of mods) {
      const mc = mg.createEl("div",{cls:"mb-mc"});
      mc.style.borderTop = `2px solid ${gcfg.color}`;
      mc.createEl("div",{cls:"mb-mcov",text:p.cover_emoji||"📖"});
      const mi = mc.createEl("div",{cls:"mb-mi"});
      mi.createEl("div",{cls:"mb-mn",text:p.modul});
      mi.createEl("div",{cls:"mb-mk",text:p.kürzel||""});
      // Status-Badge
      const stCls = p.status==="bestanden" ? "mb-best" : p.status==="aktiv" ? "mb-aktiv" : "mb-gepl";
      const stLbl = p.status==="bestanden" ? "✓ bestanden" : p.status==="aktiv" ? "● aktiv" : "○ geplant";
      mi.createEl("div",{cls:`mb-msts ${stCls}`,text:stLbl});
      mc.onclick = () => openFile(p.file.path);
    }
  }
}

// ╔═══════════════════════════════╗
// ║  RIGHT — TASKS               ║
// ╚═══════════════════════════════╝
const tst = rightCard.createEl("div",{cls:"mb-st"});
tst.createEl("div",{cls:"mb-dot",attr:{style:"background:#F59E0B"}});
tst.createEl("span",{text:"Offene Tasks"});

if (tasks.length === 0) {
  rightCard.createEl("div",{cls:"mb-empty",text:"Keine Tasks — tagge Notes mit #todo"});
} else {
  for (const t of tasks.slice(0,7)) {
    const row  = rightCard.createEl("div",{cls:"mb-task"});
    const st2  = (t.status||"todo").toLowerCase();
    row.createEl("div",{cls:`mb-badge ${st2==="doing"?"mb-doing":"mb-todo"}`,text:st2==="doing"?"Doing":"To Do"});
    const body = row.createEl("div",{attr:{style:"min-width:0;flex:1;"}});
    const tn   = body.createEl("div",{cls:"mb-tn",text:t.file.name});
    tn.onclick = () => openFile(t.file.path);
    if (t.due) {
      const dl = dueLabel(t.due);
      body.createEl("div",{cls:`mb-td ${dl.cls}`,text:dl.text});
    }
  }
}

rightCard.createEl("hr",{cls:"mb-div"});

const pst = rightCard.createEl("div",{cls:"mb-st"});
pst.createEl("div",{cls:"mb-dot",attr:{style:"background:#34d399"}});
pst.createEl("span",{text:"Aktive Projekte"});

if (projects.length === 0) {
  rightCard.createEl("div",{cls:"mb-empty",text:"Keine aktiven Projekte (status: aktiv)"});
} else {
  for (const p of projects.slice(0,5)) {
    const row  = rightCard.createEl("div",{cls:"mb-prow"});
    const typ  = (p.typ||"").toLowerCase();
    row.createEl("div",{cls:`mb-pt ${typ==="research"?"mb-res":"mb-mak"}`,text:p.typ||"Projekt"});
    const body = row.createEl("div");
    const pn   = body.createEl("div",{cls:"mb-pn",text:p.titel||p.file.name});
    pn.onclick = () => openFile(p.file.path);
    if (p.deadline) body.createEl("div",{cls:"mb-pd",text:`📅 ${p.deadline.toFormat("dd. MMM yyyy")}`});
  }
}

// ── TERMINE (volle Breite) ───────────────────────────────
const bot = root.createEl("div",{cls:"mb-bot"});
const bst = bot.createEl("div",{cls:"mb-st"});
bst.createEl("div",{cls:"mb-dot",attr:{style:"background:#60a5fa"}});
bst.createEl("span",{text:"Termine & Deadlines"});

if (termine.length === 0) {
  bot.createEl("div",{cls:"mb-empty",text:"Keine Termine — tagge Notes mit #termin und füge date: hinzu"});
} else {
  const tbl   = bot.createEl("table",{cls:"mb-tbl"});
  const thead = tbl.createEl("thead").createEl("tr");
  ["","Name","Datum","Art","Modul"].forEach(h => thead.createEl("th",{text:h}));
  const tbody = tbl.createEl("tbody");
  for (const t of termine) {
    const row = tbody.createEl("tr");
    const emo = t.art?.toLowerCase().includes("prüf")?"🔴":t.art?.toLowerCase().includes("abgab")?"🟡":t.art?.toLowerCase().includes("meet")?"🟣":"🟢";
    row.createEl("td",{text:emo});
    const ntd = row.createEl("td");
    const nl  = ntd.createEl("span",{cls:"mb-tn",text:t.file.name});
    nl.onclick = () => openFile(t.file.path);
    const dtd = row.createEl("td");
    const d   = t.date || t.due;
    if (d) { dtd.textContent = d.toFormat("dd. MMM yyyy"); const dl=dueLabel(d); if(dl.cls) dtd.className=dl.cls; }
    const atd = row.createEl("td");
    if (t.art) atd.createEl("div",{cls:artCls(t.art),text:t.art});
    const mtd = row.createEl("td");
    if (t.modul) mtd.createEl("span",{cls:"mb-tag",text:t.modul});
  }
}
```