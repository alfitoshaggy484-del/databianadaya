<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="0">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QualityForm v3 — BDF QAD</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  --ink:       #0d1b2e;
  --navy:      #0f2744;
  --navy2:     #163a62;
  --blue:      #1b6fc8;
  --blue-lt:   #e0eeff;
  --teal:      #0e7490;
  --green:     #15803d;
  --green-lt:  #dcfce7;
  --red:       #b91c1c;
  --red-lt:    #fee2e2;
  --amber:     #b45309;
  --amber-lt:  #fef3c7;
  --g50:  #f8fafc; --g100: #f1f5f9; --g200: #e2e8f0;
  --g300: #cbd5e1; --g400: #94a3b8; --g500: #64748b;
  --g600: #475569; --g700: #334155; --g900: #0f172a;
  --font: 'Inter', system-ui, sans-serif;
  --mono: 'JetBrains Mono', monospace;
  --r:  10px;
  --sh: 0 1px 3px rgba(0,0,0,.06),0 4px 14px rgba(0,0,0,.06);
  --sh2:0 6px 24px rgba(0,0,0,.12),0 2px 6px rgba(0,0,0,.06);
}

*,*::before,*::after { box-sizing:border-box; margin:0; padding:0; }
body { font-family:var(--font); background:#e8eef6; color:var(--g900);
       min-height:100vh; font-size:14px; line-height:1.55;
       -webkit-font-smoothing:antialiased; }

/* ── NAV ─────────────────────────────────────────────── */
.app-nav {
  background:var(--navy);
  color:#fff; padding:0 28px; height:58px;
  display:flex; align-items:center; gap:10px;
  position:sticky; top:0; z-index:200;
  box-shadow:0 2px 12px rgba(0,0,0,.28);
  border-bottom:1px solid rgba(255,255,255,.07);
}
.app-nav .brand { font-weight:800; font-size:16.5px; letter-spacing:-.4px; flex:1; }
.app-nav .brand span { color:#5bbcf7; }

.nav-btn {
  display:inline-flex; align-items:center; gap:5px;
  padding:6px 14px; border-radius:7px;
  font-size:12.5px; font-weight:600; cursor:pointer; border:none;
  font-family:var(--font); transition:all .14s; white-space:nowrap;
}
.nav-btn.primary  { background:#1b6fc8; color:#fff; }
.nav-btn.primary:hover  { background:#1560b0; transform:translateY(-1px); }
.nav-btn.success  { background:var(--green); color:#fff; }
.nav-btn.success:hover  { background:#166534; transform:translateY(-1px); }
.nav-btn.outline  { background:rgba(255,255,255,.09); color:rgba(255,255,255,.88);
                    border:1px solid rgba(255,255,255,.18); }
.nav-btn.outline:hover  { background:rgba(255,255,255,.16); color:#fff; }
.nav-btn.danger   { background:var(--red); color:#fff; }

/* ── SYNC BADGE ── */
#sync-indicator {
  display:flex; align-items:center; gap:6px; font-size:11.5px; font-weight:500;
  color:rgba(255,255,255,.55); padding:4px 10px; border-radius:20px;
  background:rgba(255,255,255,.07); border:1px solid rgba(255,255,255,.1);
}
#sync-dot { width:6px; height:6px; border-radius:50%;
            background:var(--g400); flex-shrink:0; transition:background .3s; }

/* ── TABS ── */
.tab-bar {
  background:#fff; border-bottom:1px solid var(--g200);
  display:flex; padding:0 28px; gap:0; overflow-x:auto;
  box-shadow:0 1px 4px rgba(0,0,0,.05);
}
.tab { padding:13px 20px; font-size:12.5px; font-weight:600; color:var(--g500);
       cursor:pointer; border-bottom:2.5px solid transparent; margin-bottom:-1px;
       transition:all .14s; border-top:none; border-left:none; border-right:none;
       background:transparent; font-family:var(--font); white-space:nowrap; }
.tab:hover { color:var(--navy2); }
.tab.active { color:var(--navy); border-bottom-color:var(--blue); }

/* ── LAYOUT ── */
.main-wrap { max-width:1040px; margin:0 auto; padding:28px 20px; }

/* ── MENU ── */
.menu-screen { display:block; }
.menu-hero { text-align:center; padding:36px 20px 24px; margin-bottom:20px; }
.menu-hero img { height:62px; margin-bottom:18px; filter:drop-shadow(0 4px 14px rgba(0,0,0,.18)); }
.menu-hero h1 { font-size:23px; font-weight:800; color:var(--navy);
                letter-spacing:-.5px; margin-bottom:6px; }
.menu-hero p  { font-size:13.5px; color:var(--g500); }

.form-cards { display:grid; grid-template-columns:repeat(3,1fr); gap:14px; }
@media(max-width:700px){ .form-cards{grid-template-columns:1fr;} }
@media(max-width:900px) and (min-width:701px){ .form-cards{grid-template-columns:1fr 1fr;} }

.form-card {
  background:#fff; border-radius:14px; box-shadow:var(--sh);
  padding:22px 20px 18px; cursor:pointer; transition:all .2s;
  border:1.5px solid var(--g200);
  text-align:left; font-family:var(--font);
  position:relative; overflow:hidden;
}
.form-card::after {
  content:''; position:absolute; bottom:0; left:0; right:0; height:3px;
  background:linear-gradient(90deg,var(--blue),var(--teal));
  transform:scaleX(0); transform-origin:left; transition:transform .24s;
}
.form-card:hover { border-color:transparent; box-shadow:var(--sh2); transform:translateY(-3px); }
.form-card:hover::after { transform:scaleX(1); }
.fc-icon { font-size:22px; margin-bottom:12px; width:44px; height:44px;
           background:var(--blue-lt); border-radius:10px;
           display:flex; align-items:center; justify-content:center; }
.fc-code { font-family:var(--mono); font-size:9.5px; color:var(--blue);
           background:var(--blue-lt); padding:2px 8px; border-radius:20px;
           display:inline-block; margin-bottom:7px; }
.fc-title { font-size:14px; font-weight:700; color:var(--navy); margin-bottom:5px; }
.fc-desc  { font-size:12px; color:var(--g500); line-height:1.5; padding-right:22px; }
.fc-arrow { position:absolute; right:16px; top:50%; transform:translateY(-50%);
            font-size:17px; color:var(--g300); transition:all .2s; }
.form-card:hover .fc-arrow { color:var(--blue); transform:translateY(-50%) translateX(4px); }

/* ── CARD ── */
.card { background:#fff; border-radius:var(--r); box-shadow:var(--sh);
        margin-bottom:14px; overflow:hidden; }
.card-header {
  background:var(--navy); color:#fff; padding:11px 20px;
  font-size:10.5px; font-weight:700; letter-spacing:.8px;
  text-transform:uppercase; display:flex; align-items:center; gap:8px;
}
.card-header .back-btn {
  background:rgba(255,255,255,.12); border:none; color:#fff;
  padding:4px 10px; border-radius:5px; cursor:pointer;
  font-size:12px; font-family:var(--font); margin-right:4px;
}
.card-header .back-btn:hover { background:rgba(255,255,255,.22); }
.card-body { padding:20px; }

/* ── FORM FIELDS ── */
.form-grid { display:grid; gap:14px; }
.g2 { grid-template-columns:1fr 1fr; }
.g3 { grid-template-columns:1fr 1fr 1fr; }
.g4 { grid-template-columns:1fr 1fr 1fr 1fr; }
.span2 { grid-column:span 2; } .span3 { grid-column:span 3; } .span4 { grid-column:span 4; }
.field { display:flex; flex-direction:column; gap:5px; }
.field label { font-size:10.5px; font-weight:700; text-transform:uppercase;
               letter-spacing:.6px; color:var(--g500); }
.field input,.field select,.field textarea {
  border:1.5px solid var(--g200); border-radius:8px;
  padding:9px 12px; font-size:13.5px; font-family:var(--font);
  color:var(--g900); outline:none; transition:all .14s; background:var(--g50);
}
.field input:focus,.field select:focus,.field textarea:focus {
  border-color:var(--blue); background:#fff;
  box-shadow:0 0 0 3px rgba(27,111,200,.12);
}
.field textarea { min-height:70px; resize:vertical; }

/* ── VISUAL TABLE ── */
.vtable { width:100%; border-collapse:collapse; }
.vtable th { background:var(--g100); padding:9px 12px; text-align:left;
             font-size:10.5px; font-weight:700; text-transform:uppercase;
             letter-spacing:.5px; color:var(--g700); border:1px solid var(--g200); }
.vtable th.center { text-align:center; }
.vtable td { border:1px solid var(--g200); padding:3px 5px; }
.vtable input { width:100%; border:none; padding:6px 8px; font-size:13px;
                font-family:var(--font); background:transparent; outline:none; }
.vtable input:focus { background:var(--blue-lt); border-radius:4px; }
.vtable .del-btn { background:transparent; border:none; color:var(--g300);
                   cursor:pointer; font-size:16px; padding:4px 6px;
                   border-radius:4px; transition:all .14s; }
.vtable .del-btn:hover { color:var(--red); background:var(--red-lt); }

/* ── KET TABLE ── */
.ket-table { width:100%; border-collapse:collapse; margin-top:12px; }
.ket-table th { background:var(--g100); border:1px solid var(--g200);
                padding:8px 12px; font-size:10.5px; font-weight:700;
                text-transform:uppercase; letter-spacing:.5px; color:var(--g700); text-align:center; }
.ket-table td { border:1px solid var(--g200); padding:0; vertical-align:middle; }
.ket-table .ket-lbl-cell { width:32px; text-align:center; font-weight:700;
                            font-size:13px; color:var(--navy); background:var(--g100);
                            padding:6px 8px; }
.ket-table input { width:100%; border:none; padding:7px 10px; font-size:13px;
                   font-family:var(--font); background:transparent; outline:none; }
.ket-table input:focus { background:var(--blue-lt); }

/* ── STATUS LOT ── */
.lot-row { display:flex; gap:10px; margin-top:12px; }
.lot-btn { flex:1; padding:13px; border:2px solid var(--g200); border-radius:9px;
           font-size:14.5px; font-weight:700; font-family:var(--font);
           cursor:pointer; background:var(--g50); transition:all .2s; }
.lot-btn.ok { color:var(--green); }
.lot-btn.ok:hover,.lot-btn.ok.active { background:var(--green-lt); border-color:var(--green); }
.lot-btn.ok.active { box-shadow:0 0 0 3px rgba(21,128,61,.15); }
.lot-btn.no { color:var(--red); }
.lot-btn.no:hover,.lot-btn.no.active { background:var(--red-lt); border-color:var(--red); }
.lot-btn.no.active { box-shadow:0 0 0 3px rgba(185,28,28,.15); }

/* ── RESULT TABLE ── */
.result-table { width:100%; border-collapse:collapse; }
.result-table th { background:var(--g100); padding:9px 12px; text-align:left;
                   font-size:10.5px; font-weight:700; text-transform:uppercase;
                   letter-spacing:.5px; color:var(--g700); border:1px solid var(--g200); }
.result-table td { border:1px solid var(--g200); padding:7px 10px;
                   font-size:13px; vertical-align:middle; }
.result-table .section-header td { background:#dbeafe; font-weight:700;
                                    color:var(--navy); font-size:11.5px;
                                    text-transform:uppercase; letter-spacing:.4px; }
.result-table input[type=text] { width:100%; border:none; padding:4px 6px;
                                  font-size:13px; font-family:var(--font);
                                  background:transparent; outline:none; }
.result-table input[type=text]:focus { background:var(--blue-lt); border-radius:3px; }

/* ── OK/NO BUTTONS ── */
.ok-no-cell { display:flex; gap:4px; justify-content:center; align-items:center; }
.okno-btn { padding:5px 13px; font-size:11.5px; font-weight:700;
            border:1.5px solid var(--g200); border-radius:6px;
            background:var(--g50); color:var(--g400);
            cursor:pointer; font-family:var(--font); transition:all .14s; min-width:44px; }
.okno-btn.ok-active { background:var(--green-lt); color:var(--green); border-color:var(--green); }
.okno-btn.no-active { background:var(--red-lt); color:var(--red); border-color:var(--red); }
.okno-btn:hover:not(.ok-active):not(.no-active) { background:var(--g100);
                                                    color:var(--g700); border-color:var(--g300); }

/* ── ADD ROW ── */
.add-row-btn {
  display:flex; align-items:center; gap:6px; background:transparent;
  border:1.5px dashed var(--g300); border-radius:8px; padding:8px 16px;
  color:var(--navy2); font-size:13px; font-weight:600; cursor:pointer;
  margin-top:8px; transition:all .14s; font-family:var(--font);
}
.add-row-btn:hover { background:var(--blue-lt); border-style:solid;
                     border-color:var(--blue); color:var(--blue); }

/* ── BOTTOM ACTIONS ── */
.bottom-actions { display:flex; gap:10px; padding:16px 0 32px; flex-wrap:wrap; }
.big-btn { flex:2; min-width:140px; padding:13px 16px; border:none;
           border-radius:9px; font-size:13.5px; font-weight:700;
           font-family:var(--font); cursor:pointer; transition:all .14s; }
.big-btn.save { background:var(--navy); color:#fff; }
.big-btn.save:hover { background:var(--ink); transform:translateY(-1px);
                       box-shadow:0 4px 16px rgba(15,39,68,.3); }
.big-btn.save:disabled { opacity:.5; cursor:not-allowed; transform:none; }
.big-btn.print-btn { background:var(--amber); color:#fff; flex:1.5; }
.big-btn.print-btn:hover { background:#9a4506; transform:translateY(-1px); }
.big-btn.reset { background:var(--g100); color:var(--g700); flex:1;
                 border:1.5px solid var(--g200); }
.big-btn.reset:hover { background:var(--g200); }

/* ── RECORDS ── */
.rec-toolbar { display:flex; gap:10px; margin-bottom:14px; flex-wrap:wrap; align-items:center; }
.search-input { flex:1; min-width:180px; padding:9px 14px; border:1.5px solid var(--g200);
                border-radius:8px; font-size:13px; font-family:var(--font);
                outline:none; background:var(--g50); }
.search-input:focus { border-color:var(--blue); background:#fff;
                      box-shadow:0 0 0 3px rgba(27,111,200,.1); }
.filter-sel { padding:9px 12px; border:1.5px solid var(--g200); border-radius:8px;
              font-size:13px; font-family:var(--font); background:var(--g50);
              cursor:pointer; outline:none; }

.rec-table { width:100%; border-collapse:separate; border-spacing:0;
             border-radius:10px; overflow:hidden; border:1px solid var(--g200); }
.rec-table th { background:var(--navy); color:#fff; padding:11px 14px;
                font-size:10.5px; text-align:left; font-weight:700;
                letter-spacing:.6px; text-transform:uppercase; }
.rec-table td { padding:12px 14px; font-size:13px;
                border-bottom:1px solid var(--g100); background:#fff; }
.rec-table tbody tr:last-child td { border-bottom:none; }
.rec-table tbody tr:hover td { background:var(--blue-lt); cursor:pointer; }

.status-badge { display:inline-block; padding:3px 11px; border-radius:20px;
                font-size:10.5px; font-weight:700; text-transform:uppercase; letter-spacing:.4px; }
.s-ok   { background:var(--green-lt); color:var(--green); }
.s-no   { background:var(--red-lt); color:var(--red); }
.s-pend { background:var(--amber-lt); color:var(--amber); }
.rec-actions button { background:transparent; border:none; font-size:14px;
                      cursor:pointer; padding:5px 7px; border-radius:6px; transition:all .14s; }
.rec-actions .edit-btn { color:var(--blue); }
.rec-actions .edit-btn:hover { background:var(--blue-lt); }
.rec-actions .del-btn { color:var(--red); }
.rec-actions .del-btn:hover { background:var(--red-lt); }
.type-badge { font-family:var(--mono); font-size:9.5px; font-weight:500;
              background:var(--blue-lt); color:var(--blue);
              padding:2px 7px; border-radius:20px; display:inline-block; }

/* ── STAT CARDS ── */
.stat-row { display:grid; grid-template-columns:repeat(4,1fr); gap:12px; margin-bottom:18px; }
.stat-card { background:#fff; border-radius:var(--r); padding:18px 20px;
             box-shadow:var(--sh); border-left:4px solid var(--g200); }
.stat-card.blue   { border-left-color:var(--navy); }
.stat-card.green  { border-left-color:var(--green); }
.stat-card.red    { border-left-color:var(--red); }
.stat-card.orange { border-left-color:var(--amber); }
.stat-label { font-size:10.5px; font-weight:700; text-transform:uppercase;
              letter-spacing:.6px; color:var(--g400); margin-bottom:8px; }
.stat-val { font-size:32px; font-weight:800; color:var(--navy); line-height:1; letter-spacing:-1px; }
.stat-sub { font-size:11px; color:var(--g400); margin-top:5px; }

/* ── TOAST ── */
.toast { position:fixed; bottom:24px; left:50%;
         transform:translateX(-50%) translateY(80px);
         background:var(--navy); color:#fff; padding:11px 22px;
         border-radius:9px; font-size:13.5px; font-weight:600; z-index:9999;
         transition:transform .3s cubic-bezier(.34,1.56,.64,1);
         box-shadow:0 8px 28px rgba(0,0,0,.28); white-space:nowrap; }
.toast.show { transform:translateX(-50%) translateY(0); }
.toast.ok  { background:var(--green); }
.toast.err { background:var(--red); }

/* ── MISC ── */
.empty-state { text-align:center; padding:60px 20px; color:var(--g400); }
.empty-icon  { font-size:48px; margin-bottom:12px; }

/* ── TABLE SCROLL WRAPPER ── */
.tbl-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  padding: 0 0 6px 0;
}
.tbl-scroll::-webkit-scrollbar { height: 6px; }
.tbl-scroll::-webkit-scrollbar-track { background: var(--g100); border-radius: 3px; }
.tbl-scroll::-webkit-scrollbar-thumb { background: var(--g300); border-radius: 3px; }
.tbl-scroll table { min-width: max-content; }

/* Fix: ukur-table wrapper */
.ukur-wrap { overflow-x: auto; -webkit-overflow-scrolling: touch; }
.ukur-table { border-collapse: collapse; min-width: 600px; width: 100%; }
.ukur-table th,.ukur-table td { border:1px solid var(--g200); padding:5px 8px;
  font-size:12.5px; text-align:center; }
.ukur-table th { background:var(--g100); font-size:10.5px; font-weight:700;
  text-transform:uppercase; letter-spacing:.5px; color:var(--g700); }
.ukur-table .col-af { min-width:80px; }
.ukur-table .col-hasil { min-width:90px; background:#e8f5e9; font-weight:700; color:var(--green); }
.ukur-table td input { width:100%; border:none; padding:5px 6px; font-size:13px;
  font-family:var(--font); background:transparent; outline:none; }
.ukur-table td input:focus { background:var(--blue-lt); border-radius:3px; }
.spin { display:inline-block; width:14px; height:14px;
        border:2px solid rgba(255,255,255,.3); border-top-color:white;
        border-radius:50%; animation:spin .7s linear infinite;
        vertical-align:middle; margin-right:6px; }
@keyframes spin { to { transform:rotate(360deg); } }

/* ── RESPONSIVE ── */
@media(max-width:700px){
  .g2,.g3,.g4 { grid-template-columns:1fr; }
  .span2,.span3,.span4 { grid-column:1; }
  .stat-row { grid-template-columns:1fr 1fr; }
  .bottom-actions { flex-direction:column; }
  .big-btn { flex:none; width:100%; }
  .main-wrap { padding:16px 14px; }
  .app-nav { padding:0 14px; gap:8px; }
  .nav-btn { padding:6px 10px; font-size:12px; }
}
</style>

<style>
/* ══════════════════════════════════════════════
   PRINT STYLES  —  clean A4-landscape document
   ══════════════════════════════════════════════ */
@media print {
  * { -webkit-print-color-adjust:exact !important; print-color-adjust:exact !important; }
  body > *:not(#print-area) { display:none !important; }
  body { background:#fff !important; margin:0 !important; padding:0 !important; }
  #print-area { display:block !important; }
  @page { size:A4 landscape; margin:8mm 10mm; }
}
#print-area { display:none; }

/* ── PRINT WRAPPER ── */
.pv { font-family:Arial,Helvetica,sans-serif; font-size:8.5pt; color:#111; width:100%; }

/* ── PRINT HEADER BOX ── */
.ph {
  display:table; width:100%; border-collapse:collapse;
  border:2px solid #0f2744; margin-bottom:7px;
}
.ph-logo {
  display:table-cell; width:68px; background:#0f2744;
  padding:8px; text-align:center; vertical-align:middle;
}
.ph-logo img { height:44px; width:auto; }
.ph-body { display:table-cell; vertical-align:top; }
.ph-title {
  background:#0f2744; color:#fff;
  padding:7px 12px; font-size:11.5pt; font-weight:900;
  letter-spacing:.2px; display:block;
}
.ph-row { display:table; width:100%; border-collapse:collapse; }
.ph-cell {
  display:table-cell; border-top:1px solid #c5d5e8;
  border-right:1px solid #c5d5e8;
  padding:3px 10px; font-size:7.5pt; vertical-align:middle;
}
.ph-cell:last-child { border-right:none; }
.ph-cell b { color:#0f2744; }
.ph-code {
  display:table-cell; width:150px; background:#1b6fc8;
  color:#fff; font-weight:900; font-size:10pt;
  text-align:center; vertical-align:middle; padding:4px 10px;
  border-left:2px solid #0f2744; letter-spacing:.4px;
}

/* ── PRINT INFO BAR ── */
.pi {
  display:table; width:100%; border-collapse:collapse;
  border:1px solid #bbb; margin-bottom:6px; border-radius:2px;
}
.pi-c {
  display:table-cell; padding:5px 10px;
  border-right:1px solid #ccc; font-size:8.5pt; vertical-align:middle;
}
.pi-c:last-child { border-right:none; }
.pi-c b { color:#0f2744; }

/* ── PRINT TABLE ── */
.pt { width:100%; border-collapse:collapse; font-size:8pt; }
.pt th {
  background:#d6e6f7; border:1px solid #7ca3c8;
  padding:5px 4px; text-align:center; font-size:7.5pt;
  font-weight:700; color:#0c1f3a; vertical-align:middle; line-height:1.3;
}
.pt th.dk { background:#0f2744; color:#fff; border-color:#0f2744; }
.pt td {
  border:1px solid #aabcce; padding:4px 5px;
  vertical-align:middle; height:22px; font-size:8pt;
}
.pt td.c { text-align:center; }
.pt tbody tr:nth-child(even) td { background:#f4f8fc; }
.pt .sh-dk td { background:#0f2744 !important; color:#fff !important;
                font-weight:700; font-size:8pt; padding:5px 8px; }
.pt .sh-lt td { background:#d6e6f7 !important; font-weight:700;
                font-size:7.5pt; padding:4px 8px; color:#0c1f3a; }
.pt .sh-ref td { background:#f4f8fc; font-size:7.5pt;
                  color:#555; padding:4px 8px; font-style:italic; }

/* ── PRINT STATUS ── */
.pstat {
  display:inline-block; padding:4px 14px; border-radius:3px;
  font-size:10pt; font-weight:900; letter-spacing:.3px;
}
.pstat.ok { background:#dcfce7; border:2px solid #15803d; color:#14532d; }
.pstat.no { background:#fee2e2; border:2px solid #b91c1c; color:#7f1d1d; }
.pstat.nd { background:#f1f5f9; border:2px solid #94a3b8; color:#475569; }

/* ── PRINT SIGNATURE ROW ── */
.psign { display:table; width:100%; border-collapse:collapse;
          border:1px solid #bbb; margin-top:8px; }
.psign-c { display:table-cell; text-align:center; padding:8px 10px;
            border-right:1px solid #ccc; font-size:8pt; vertical-align:bottom; }
.psign-c:last-child { border-right:none; }
.psign-c .name-line { border-top:1px solid #888; margin-top:36px;
                       padding-top:4px; font-weight:700; }
.psign-c .role-line { font-size:7.5pt; color:#666; }
</style>
</head>
<body>

<!-- NAV -->
<div class="app-nav">
  <div class="brand">Quality<span>Form</span> <span style="font-size:12px;font-weight:400;opacity:0.6;" id="nav-subtitle">— BDF QAD</span></div>
  <button class="nav-btn success" onclick="sendEmailAll()" id="nav-email-btn" style="display:none;">📧 Kirim ke Email</button>
  <button class="nav-btn outline" id="nav-home-btn" onclick="showHome()" style="display:none;">🏠 Menu</button>
  <button class="nav-btn outline" id="nav-records-btn" onclick="showTab('records')" style="display:none;">📋 Riwayat</button>
  <button class="nav-btn primary" id="nav-new-btn" onclick="showHome()" style="display:none;">➕ Form Baru</button>
  <img id="nav-logo" src="" alt="BD" style="height:36px;width:auto;border-radius:4px;">
</div>


<!-- TABS (hidden until form selected) -->
<div class="tab-bar" id="tab-bar" style="display:none;">
  <button class="tab active" id="tab-form" onclick="showTab('form')">📝 Isi Form</button>
  <button class="tab" id="tab-records" onclick="showTab('records')">📋 Semua Record</button>
</div>

<div class="main-wrap">

<!-- ===== MENU SCREEN ===== -->
<div id="scr-menu" class="menu-screen">
  <div class="menu-hero">
    <div style="margin-bottom:16px;"><img id="menu-logo" src="" style="height:60px;width:auto;" alt="BD"></div>
    <h1>Quality Form — BDF QAD</h1>
    <p>Pilih formulir yang ingin diisi</p>
  </div>
  <div class="form-cards">

    <button class="form-card" onclick="openForm('incoming')">
      <div class="fc-icon">📦</div>
      <div class="fc-code">BDF-MCD-001-001</div>
      <div class="fc-title">Incoming Form</div>
      <div class="fc-desc">Pemeriksaan incoming material — cek visual &amp; pengukuran</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('frekuensi')">
      <div class="fc-icon">⚡</div>
      <div class="fc-code">BDF-QAD-001-001</div>
      <div class="fc-title">Frekuensi Daya</div>
      <div class="fc-desc">Pengukuran tahanan frekuensi daya kubikel TM6</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('isolasi')">
      <div class="fc-icon">🛡️</div>
      <div class="fc-code">BDF-QAD-001-002</div>
      <div class="fc-title">Tahanan Isolasi</div>
      <div class="fc-desc">Pengujian nilai tahanan insulasi PHBTM</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('roadcard')">
      <div class="fc-icon">🗂️</div>
      <div class="fc-code">BDF-QAD-001-003</div>
      <div class="fc-title">Road Card PHBTM</div>
      <div class="fc-desc">Monitoring proses Panel Hubung Bagi Tegangan Menengah</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('kontak')">
      <div class="fc-icon">🔌</div>
      <div class="fc-code">BDF-QAD-001-004</div>
      <div class="fc-title">Tahanan Kontak</div>
      <div class="fc-desc">Pengukuran tahanan kontak kubikel TM6</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('konstruksi')">
      <div class="fc-icon">🔧</div>
      <div class="fc-code">BDF-QAD-001-005</div>
      <div class="fc-title">Konstruksi</div>
      <div class="fc-desc">Pemeriksaan konstruksi kubikel TM6</div>
      <div class="fc-arrow">›</div>
    </button>

    <button class="form-card" onclick="openForm('ujifungsi')">
      <div class="fc-icon">⚙️</div>
      <div class="fc-code">BDF-QAD-001-006</div>
      <div class="fc-title">Uji Fungsi &amp; Kesesuaian</div>
      <div class="fc-desc">Uji fungsi dan kesesuaian kubikel TM6</div>
      <div class="fc-arrow">›</div>
    </button>

  </div>
</div>

<!-- ===== FORM SCREENS ===== -->
<div id="scr-form" style="display:none;">

  <!-- ===== FORM: INCOMING (BDF-MCD-001-001) ===== -->
  <div id="form-incoming" style="display:none;">
    <div class="card">
      <div class="card-header">ℹ️ Informasi Umum — BDF-MCD-001-001</div>
      <div class="card-body">
        <div class="form-grid g2">
          <div class="field"><label>Spesifikasi</label><input type="text" id="spesifikasi" placeholder="e.g. Marker tube"></div>
          <div class="field"><label>Kode Material</label><input type="text" id="kode_material" placeholder="Kode material"></div>
          <div class="field"><label>Supplier</label><input type="text" id="supplier" placeholder="Nama supplier"></div>
          <div class="field"><label>No. PO</label><input type="text" id="no_po" placeholder="PO-..."></div>
          <div class="field"><label>Tgl Inspeksi</label><input type="date" id="tgl_inspeksi"></div>
          <div class="field"><label>AQL / Level</label><input type="text" id="aql" placeholder="AQL Level"></div>
          <div class="field"><label>Jumlah Datang</label><input type="text" id="jml_datang" placeholder="e.g. 7 roll"></div>
          <div class="field"><label>Jumlah Sample</label><input type="text" id="jml_sample" placeholder="e.g. 3 roll"></div>
          <div class="field span2"><label>STD / SERT / TAS</label><input type="text" id="std_sert" placeholder="Standar / Sertifikat / TAS"></div>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-header">👁️ Cek Visual</div>
      <div class="card-body">
        <table class="vtable">
          <thead><tr><th style="width:36px;">No.</th><th>Item yang Diperiksa</th><th class="center" style="width:100px;">Jumlah OK</th><th class="center" style="width:100px;">Jumlah NO</th><th style="width:36px;"></th></tr></thead>
          <tbody id="visual-tbody"></tbody>
        </table>
        <button class="add-row-btn" onclick="addVisual()">＋ Tambah Item</button>
      </div>
    </div>
    <div class="card">
      <div class="card-header">📏 Cek Pengukuran</div>
      <div class="card-body">
        <div class="ukur-wrap">
          <table class="ukur-table">
            <thead><tr><th>No.</th><th class="col-af">A</th><th class="col-af">B</th><th class="col-af">C</th><th class="col-af">D</th><th class="col-af">E</th><th class="col-af">F</th><th class="col-hasil">HASIL</th><th></th></tr></thead>
            <tbody id="ukur-tbody"></tbody>
          </table>
        </div>
        <button class="add-row-btn" onclick="addUkur()">＋ Tambah Baris Pengukuran</button>
        <div style="margin-top:18px; padding-top:14px; border-top:2px solid #e8edf3;">
          <div style="font-size:12px;font-weight:700;color:#1e3a5f;text-transform:uppercase;letter-spacing:0.6px;margin-bottom:10px;">Keterangan Pengukuran</div>
          <table class="ket-table">
            <thead><tr><th colspan="2" style="width:50%;">Keterangan</th><th colspan="2" style="width:50%;">Keterangan</th></tr></thead>
            <tbody>
              <tr><td class="ket-lbl-cell">A</td><td><input type="text" id="ket_a" placeholder="Keterangan A..."></td><td class="ket-lbl-cell">D</td><td><input type="text" id="ket_d" placeholder="Keterangan D..."></td></tr>
              <tr><td class="ket-lbl-cell">B</td><td><input type="text" id="ket_b" placeholder="Keterangan B..."></td><td class="ket-lbl-cell">E</td><td><input type="text" id="ket_e" placeholder="Keterangan E..."></td></tr>
              <tr><td class="ket-lbl-cell">C</td><td><input type="text" id="ket_c" placeholder="Keterangan C..."></td><td class="ket-lbl-cell">F</td><td><input type="text" id="ket_f" placeholder="Keterangan F..."></td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-header">📝 Catatan &amp; Status Lot</div>
      <div class="card-body">
        <div class="form-grid g2">
          <div class="field"><label>Catatan</label><textarea id="catatan" placeholder="Catatan tambahan..."></textarea></div>
          <div class="field">
            <label>No. NCR</label><input type="text" id="no_ncr" placeholder="No NCR (jika ada)">
            <label style="margin-top:12px; display:block;">Inspector</label><input type="text" id="inspector_name" placeholder="Nama inspector">
            <label style="margin-top:10px; display:block;">Spv Inspector</label><input type="text" id="spv_name" placeholder="Nama SPV">
          </div>
        </div>
        <div style="margin-top:14px;">
          <div style="font-size:12px;font-weight:700;color:#555;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:8px;">Status Lot</div>
          <div class="lot-row">
            <button class="lot-btn ok" id="btn-diterima" onclick="setStatus('DITERIMA')">✓ DITERIMA</button>
            <button class="lot-btn no" id="btn-ditolak" onclick="setStatus('DITOLAK')">✗ DITOLAK</button>
          </div>
        </div>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" id="btn-save" onclick="saveRecord()">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printForm()">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="newForm()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: FREKUENSI DAYA (BDF-QAD-001-001) ===== -->
  <div id="form-frekuensi" style="display:none;">
    <!-- HEADER INFO PERSIS SEPERTI FORM ASLI -->
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="overflow-x:auto;-webkit-overflow-scrolling:touch;padding:16px;">
        <table style="min-width:900px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:4px;">
          <!-- Judul -->
          <tr>
            <td colspan="16" style="padding:6px 14px;background:white;">
              <div style="display:flex;align-items:center;justify-content:space-between;">
                <div style="font-size:18pt;font-weight:900;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
                <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
              </div>
            </td>
          </tr>
          <!-- Form label + Form no -->
          <tr>
            <td colspan="11" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Form  Pengukuran tahanan frekuensi daya</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td colspan="3" style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;text-align:center;">BDF-QAD-001-001</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="6" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;">Sebagai lembar pencatatan hasil pengetesan ketahanan frekuensi daya kubikel TM6</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;">Issue Date</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td colspan="4" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 8px;"></td>
            <td colspan="6" style="border:1px solid #aaa;padding:3px 8px;"></td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;text-align:center;">00</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;text-align:center;"></td>
            <td style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;text-align:center;">00</td>
            <td style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;">Page no.</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 8px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>

        <!-- TABEL UTAMA PERSIS SEPERTI GAMBAR REFERENSI -->
        <!-- Total leaf columns: 31
          No(1) Op(1) Tgl(1) NoSeri(1)
          VPIS: L1[2] L2[2] L3[2] = 6
          Tertutup: S1(L1)[L1,L2,L3] S1(L2)[L1,L2,L3] S1(L3)[L1,L2,L3] ArusBocor S1S2F[L2,L3,S1+F] ArusBocor = 14
          Terbuka: S1+F S2+F ArusBocor = 3
          Hasil: Lulus Gagal = 2
          Ket(1) Del(1)
        -->
        <table id="fd-main-table" style="min-width:1400px;border-collapse:collapse;font-family:Arial,sans-serif;font-size:7.5pt;margin-top:8px;width:100%;">
          <colgroup>
            <col style="width:30px"><!-- No -->
            <col style="min-width:65px"><!-- Operator -->
            <col style="min-width:70px"><!-- Tanggal -->
            <col style="min-width:80px"><!-- NoSeri -->
            <col style="min-width:38px"><col style="min-width:38px"><!-- VPIS L1 -->
            <col style="min-width:38px"><col style="min-width:38px"><!-- VPIS L2 -->
            <col style="min-width:38px"><col style="min-width:38px"><!-- VPIS L3 -->
            <col style="min-width:42px"><col style="min-width:42px"><col style="min-width:42px"><!-- S1(L1) -->
            <col style="min-width:42px"><col style="min-width:42px"><col style="min-width:42px"><!-- S1(L2) -->
            <col style="min-width:42px"><col style="min-width:42px"><col style="min-width:42px"><!-- S1(L3) -->
            <col style="min-width:34px"><!-- ArusBocor1 -->
            <col style="min-width:42px"><col style="min-width:42px"><col style="min-width:42px"><!-- S1S2F -->
            <col style="min-width:34px"><!-- ArusBocor2 -->
            <col style="min-width:48px"><col style="min-width:48px"><col style="min-width:34px"><!-- Terbuka -->
            <col style="min-width:36px"><col style="min-width:36px"><!-- Hasil -->
            <col style="min-width:60px"><!-- Ket -->
            <col style="width:28px"><!-- Del -->
          </colgroup>
          <thead>
            <!-- ROW 1 -->
            <tr>
              <th rowspan="4" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;">No</th>
              <th rowspan="4" style="border:1px solid #555;padding:3px 4px;background:#dde8f4;text-align:center;">Operator</th>
              <th rowspan="4" style="border:1px solid #555;padding:3px 4px;background:#dde8f4;text-align:center;">Tanggal</th>
              <th rowspan="4" style="border:1px solid #555;padding:3px 4px;background:#dde8f4;text-align:center;">No Seri /<br>Nomer JO</th>
              <th colspan="6" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;font-size:8pt;">VPIS (Voltage Presence Indicating System)</th>
              <th colspan="14" style="border:1px solid #555;padding:4px;background:#c8dff5;text-align:center;font-size:8pt;">Posisi Saklar TERTUTUP</th>
              <th colspan="3" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;font-size:8pt;">Posisi Saklar TERBUKA</th>
              <th colspan="2" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;font-size:8pt;">Hasil Uji</th>
              <th rowspan="4" style="border:1px solid #555;padding:3px 4px;background:#dde8f4;text-align:center;">Ket</th>
              <th rowspan="4" style="border:1px solid #555;background:#f0f4f8;"></th>
            </tr>
            <!-- ROW 2 -->
            <tr>
              <!-- VPIS -->
              <th colspan="2" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;">L1</th>
              <th colspan="2" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;">L2</th>
              <th colspan="2" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;">L3</th>
              <!-- Tertutup -->
              <th colspan="3" style="border:1px solid #555;padding:2px 3px;background:#c8dff5;text-align:center;font-size:7pt;">S1(L1)<br>F+S1(L2,L3)</th>
              <th colspan="3" style="border:1px solid #555;padding:2px 3px;background:#c8dff5;text-align:center;font-size:7pt;">S1(L2)<br>F+S1(L1,L3)</th>
              <th colspan="3" style="border:1px solid #555;padding:2px 3px;background:#c8dff5;text-align:center;font-size:7pt;">S1(L3)<br>F+S1(L1,L2)</th>
              <th rowspan="2" style="border:1px solid #555;padding:2px 2px;background:#c8dff5;text-align:center;font-size:7pt;writing-mode:vertical-rl;min-width:30px;">Arus bocor<br>(mA)</th>
              <th colspan="3" style="border:1px solid #555;padding:2px 3px;background:#c8dff5;text-align:center;font-size:7pt;">S1+S2+F</th>
              <th rowspan="2" style="border:1px solid #555;padding:2px 2px;background:#c8dff5;text-align:center;font-size:7pt;writing-mode:vertical-rl;min-width:30px;">Arus bocor<br>(mA)</th>
              <!-- Terbuka -->
              <th colspan="3" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;font-size:7pt;">S1+S2+F</th>
              <!-- Hasil -->
              <th rowspan="2" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;font-size:7pt;">&#x221a;<br>Lulus</th>
              <th rowspan="2" style="border:1px solid #555;padding:2px 3px;background:#dde8f4;text-align:center;font-size:7pt;">X<br>Gagal</th>
            </tr>
            <!-- ROW 3 -->
            <tr>
              <!-- VPIS L1 sub -->
              <th colspan="2" style="border:1px solid #555;padding:2px 2px;background:#dde8f4;text-align:center;font-size:6.5pt;">Kriteria<br>diterima</th>
              <th colspan="2" style="border:1px solid #555;padding:2px 2px;background:#dde8f4;text-align:center;font-size:6.5pt;">Kriteria<br>diterima</th>
              <th colspan="2" style="border:1px solid #555;padding:2px 2px;background:#dde8f4;text-align:center;font-size:6.5pt;">Kriteria<br>diterima</th>
              <!-- Tertutup S1(L1) sub -->
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L1</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L2</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L3</th>
              <!-- S1(L2) sub -->
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L1</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L2</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L3</th>
              <!-- S1(L3) sub -->
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L1</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L2</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L3</th>
              <!-- S1S2F sub -->
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L2</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">L3</th>
              <th style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;">S1+F</th>
              <!-- Terbuka sub -->
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">S1+F</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">S2+F</th>
              <th style="border:1px solid #555;padding:2px 2px;background:#dde8f4;text-align:center;font-size:6.5pt;writing-mode:vertical-rl;">Arus bocor (mA)</th>
            </tr>
            <!-- ROW 4: sub-sub labels -->
            <tr>
              <!-- VPIS leaf -->
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6pt;">Tdk menyala<br>10% Un</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6pt;">Nyala<br>45% Un</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">10%</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">45%</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">10%</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;">45%</th>
              <!-- Tertutup leaf (9 + 1 + 3 + 1 = 14, but 9 already in row3, row4 just spans/continues) -->
              <th colspan="9" style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;"></th>
              <!-- ArusBocor placeholder (rowspan2 from row2) -->
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#c8dff5;text-align:center;font-size:6.5pt;"></th>
              <!-- Terbuka placeholder -->
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:6.5pt;"></th>
            </tr>
          </thead>
          <tbody id="fd-tbody"></tbody>
        </table>
        </table>
        <button class="add-row-btn" onclick="addFDRow()" style="margin:10px 0;">＋ Tambah Baris</button>
      </div>
    </div>

    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('frekuensi', collectFD)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('frekuensi')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetFD()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: TAHANAN ISOLASI (BDF-QAD-001-002) ===== -->
  <div id="form-isolasi" style="display:none;">
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="overflow-x:auto;padding:16px;">
        <!-- Header form -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;">
          <tr><td colspan="8" style="padding:6px 4px;">
  <div style="display:flex;align-items:center;justify-content:space-between;">
    <div style="font-size:18pt;font-weight:900;font-family:Arial,sans-serif;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
    <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
  </div>
</td></tr>
          <tr>
            <td colspan="5" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Form  pengujian ketahanan insulasi</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;text-align:center;">BDF-QAD-001-002</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Sebagai lembar pencatatan hasil pengujian nilai tahanan insulasi  PHBTM</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Issue Date</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">00 &nbsp; Revision no. &nbsp; 00</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Page no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>
        <!-- Tabel data -->
        <table style="min-width:700px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-top:10px;">
          <thead>
            <tr>
              <th rowspan="2" style="border:1px solid #555;padding:5px 4px;background:#dde8f4;text-align:center;width:30px;">No</th>
              <th rowspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;min-width:80px;">Operator</th>
              <th rowspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;min-width:90px;">Tanggal tes</th>
              <th rowspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;min-width:70px;">Tipe</th>
              <th rowspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;min-width:90px;">Nomer Seri /<br>JO</th>
              <th colspan="6" style="border:1px solid #555;padding:5px;background:#dde8f4;text-align:center;">Titik pengujian</th>
              <th rowspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;min-width:80px;">Keterangan</th>
              <th rowspan="2" style="border:1px solid #555;padding:4px;background:#f0f4f8;width:28px;"></th>
            </tr>
            <tr>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L1-G</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L2-G</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L3-G</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L1-L2</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L1-L3</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:50px;">L2-L3</th>
            </tr>
          </thead>
          <tbody id="ir-tbody"></tbody>
        </table>
        <button class="add-row-btn" onclick="addIRRow()" style="margin:10px 0;">＋ Tambah Baris</button>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('isolasi', collectIR)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('isolasi')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetIR()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: ROAD CARD (BDF-QAD-001-003) ===== -->
  <div id="form-roadcard" style="display:none;">
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="padding:16px;overflow-x:auto;">
        <!-- Header -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;">
          <tr><td colspan="8" style="padding:6px 4px;">
  <div style="display:flex;align-items:center;justify-content:space-between;">
    <div style="font-size:18pt;font-weight:900;font-family:Arial,sans-serif;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
    <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
  </div>
</td></tr>
          <tr>
            <td colspan="5" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Road card PHBTM</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;">BDF-QAD-001-003</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Sebagai monitoring proses Panel Hubung Bagi Tegangan Menengah (PHBTM) TM6</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Issue Date</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td><td colspan="3" style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">00 &nbsp; Revision no. &nbsp; 00</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Page no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>
        <!-- Info baris Type & JO -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:6px;">
          <tr>
            <td style="border:1px solid #555;padding:5px 8px;width:50%;"><b>Type :</b> <input type="text" id="rc_type" placeholder="..." style="border:none;outline:none;width:70%;font-family:Arial;font-size:9pt;background:transparent;border-bottom:1px solid #aaa;"></td>
            <td style="border:1px solid #555;padding:5px 8px;"><b>Nomer seri/JO :</b> <input type="text" id="rc_jo" placeholder="..." style="border:none;outline:none;width:60%;font-family:Arial;font-size:9pt;background:transparent;border-bottom:1px solid #aaa;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #555;padding:5px 8px;"><b>Spesifikasi :</b> <input type="text" id="rc_spesifikasi" placeholder="..." style="border:none;outline:none;width:70%;font-family:Arial;font-size:9pt;background:transparent;border-bottom:1px solid #aaa;"></td>
            <td style="border:1px solid #555;padding:5px 8px;"></td>
          </tr>
        </table>
        <!-- Section 1: Pemeriksaan Kontruksi -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;margin-bottom:4px;">
          <tr>
            <td style="background:#1a6fa8;color:white;font-weight:700;padding:5px 8px;border:1px solid #1a6fa8;width:35%;">Pemeriksaan kontruksi</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:14%;">Operator QC</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:11%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">Good</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">NG</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;">Referensi</td>
          </tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Dimensi</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;font-size:8.5pt;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;font-size:8.5pt;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td><td rowspan="6" style="border:1px solid #555;padding:5px 8px;font-size:7.5pt;color:#555;text-align:center;vertical-align:middle;">BDF-QAD-001-005</td></tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Ketebalan pelat rangka dan penutup</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;font-size:8.5pt;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;font-size:8.5pt;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td></tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Ketebalan cat (min 80 mikron)</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td></tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Jarak udara≥220mm</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td></tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Ketebalan cat (min 80 mikron)</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td></tr>
          <tr><td style="border:1px solid #555;padding:4px 8px;">Kontinuitas selungkup 30AdC</td><td style="border:1px solid #555;"><input type="text" class="rc-oqc" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;"><input type="text" class="rc-tgl" style="width:100%;border:none;outline:none;padding:4px;"></td><td style="border:1px solid #555;padding:2px 3px;text-align:center;"><div class="ok-no-cell" style="justify-content:center;"><input type="hidden" class="rc-good-val" value=""><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:3px 8px;font-size:11px;min-width:36px;" onclick="toggleOkNo(this,'NO')">NO</button></div></td></tr>
        </table>
        <!-- Section 2: Kelengkapan Aksesoris -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;margin-bottom:4px;">
          <tr>
            <td style="background:#1a6fa8;color:white;font-weight:700;padding:5px 8px;border:1px solid #1a6fa8;width:25%;">Kelengkapan Aksesoris</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:13%;">Operator Produksi</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:10%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:13%;">Operator QC</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:10%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:8%;">Good</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:8%;">NG</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;">Referensi</td>
          </tr>
          <tbody id="rc-aks-tbody">
          </tbody>
        </table>
        <!-- Section 3: Pengujian Torsi -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;margin-bottom:4px;">
          <tr>
            <td style="background:#1a6fa8;color:white;font-weight:700;padding:5px 8px;border:1px solid #1a6fa8;width:25%;">Pengujian torsi</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:10%;">Ukuran baut</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:10%;">Torsi (Nm)</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:13%;">Operator QC</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:10%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:8%;">Good</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:8%;">NG</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;">Referensi</td>
          </tr>
          <tbody id="rc-torsi-tbody"></tbody>
        </table>
        <!-- Section 4: Pengujian Mekanis -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;margin-bottom:4px;">
          <tr>
            <td style="background:#1a6fa8;color:white;font-weight:700;padding:5px 8px;border:1px solid #1a6fa8;width:35%;">Daftar pengujian mekanis</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:14%;">Operator QC</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:11%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">Good</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">NG</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;">Referensi</td>
          </tr>
          <tbody id="rc-mek-tbody"></tbody>
        </table>
        <!-- Section 5: Pengujian Elektrik -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;margin-bottom:4px;">
          <tr>
            <td style="background:#1a6fa8;color:white;font-weight:700;padding:5px 8px;border:1px solid #1a6fa8;width:35%;">Daftar pengujian elektrik dan dielektrik</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:14%;">Operator QC</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:11%;">Tanggal</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">Good</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;width:9%;">NG</td>
            <td style="background:#dde8f4;font-weight:700;padding:5px 8px;border:1px solid #555;text-align:center;">Referensi</td>
          </tr>
          <tbody id="rc-elek-tbody"></tbody>
        </table>
        <table style="width:100%;border-collapse:collapse;margin-top:2px;font-family:Arial,sans-serif;font-size:8pt;">
          <tr><td style="border:1px solid #555;padding:5px 8px;font-style:italic;"><b>Note : kosongi kolom yang tidak diperlukan dan tidak dilakukan pengujian</b></td></tr>
        </table>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('roadcard', collectRC)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('roadcard')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetRC()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: TAHANAN KONTAK (BDF-QAD-001-004) ===== -->
  <div id="form-kontak" style="display:none;">
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="overflow-x:auto;-webkit-overflow-scrolling:touch;padding:16px;">
        <table style="min-width:860px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;">
          <tr><td colspan="8" style="padding:6px 4px;">
  <div style="display:flex;align-items:center;justify-content:space-between;">
    <div style="font-size:18pt;font-weight:900;font-family:Arial,sans-serif;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
    <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
  </div>
</td></tr>
          <tr>
            <td colspan="5" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Form  Pengukuran tahanan kontak</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;text-align:center;">BDF-QAD-001-004</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Sebagai pencatatan hasil pengukuran tahanan kontak kubikel TM6</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Issue Date</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td><td colspan="3" style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">00 &nbsp; Revision no. &nbsp; 00</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Page no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>
        <table style="min-width:900px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8pt;">
          <thead>
            <tr>
              <th rowspan="4" style="border:1px solid #555;padding:4px 3px;background:#dde8f4;text-align:center;width:28px;">No</th>
              <th rowspan="4" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:80px;">Tanggal /<br>Operator</th>
              <th rowspan="4" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:90px;">Nomer Seri /<br>Nomer JO</th>
              <th colspan="4" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;">Tipe</th>
              <th colspan="12" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;">Titik ukur</th>
              <th rowspan="4" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:70px;">Keterangan</th>
              <th rowspan="4" style="border:1px solid #555;background:#f0f4f8;width:28px;"></th>
            </tr>
            <tr>
              <th rowspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;width:28px;">1<br>CB</th>
              <th rowspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;width:28px;">3<br>VT</th>
              <th rowspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;width:28px;">2<br>TP</th>
              <th rowspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;width:28px;">4<br>LBS</th>
              <th colspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7pt;">1 Total (A1-A5)<br>2 Total (A1-A3)<br>3 Total (A1-A3)<br>4 Total (A1-A3)</th>
              <th colspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7pt;">1 DS (A1-A2)<br>2 LBS (A2-A3)<br>3 LBS (A1-A2)<br>4 LBS (A1-A2)</th>
              <th colspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7pt;">1 CB (A2-A3)<br>2 FUSE 63 A<br>3 -<br>4 -</th>
              <th colspan="3" style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7pt;">1 CT (A3-A4)<br>2 -<br>3 -<br>4 -</th>
            </tr>
            <tr>
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">LI &nbsp; L2 &nbsp; L3</th>
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">LI &nbsp; L2 &nbsp; L3</th>
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">LI &nbsp; L2 &nbsp; L3</th>
              <th colspan="3" style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">LI &nbsp; L2 &nbsp; L3</th>
            </tr>
            <tr>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">LI</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L2</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L3</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">LI</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L2</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L3</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">LI</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L2</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L3</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">LI</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L2</th><th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;min-width:36px;">L3</th>
            </tr>
          </thead>
          <tbody id="tk-tbody"></tbody>
        </table>
        <button class="add-row-btn" onclick="addTKRow()" style="margin:10px 0;">＋ Tambah Baris</button>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('kontak', collectTK)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('kontak')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetTK()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: KONSTRUKSI (BDF-QAD-001-005) ===== -->
  <div id="form-konstruksi" style="display:none;">
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="overflow-x:auto;-webkit-overflow-scrolling:touch;padding:16px;">
        <table style="min-width:860px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;">
          <tr><td colspan="8" style="padding:6px 4px;">
  <div style="display:flex;align-items:center;justify-content:space-between;">
    <div style="font-size:18pt;font-weight:900;font-family:Arial,sans-serif;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
    <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
  </div>
</td></tr>
          <tr>
            <td colspan="5" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Form  pemeriksaan kontruksi</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;text-align:center;">BDF-QAD-001</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Sebagai lembar pencatatan hasil pemeriksaan kontruksi kubikel TM6</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Issue Date</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td><td colspan="3" style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">00 &nbsp; Revision no. &nbsp; 00</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Page no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>
        <table style="min-width:900px;width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8pt;">
          <thead>
            <tr>
              <th rowspan="3" style="border:1px solid #555;padding:4px 3px;background:#dde8f4;text-align:center;width:28px;">No</th>
              <th rowspan="3" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:70px;">Operator</th>
              <th rowspan="3" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:80px;">Tanggal tes</th>
              <th rowspan="3" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:90px;">Nomer Seri /<br>Nomer JO</th>
              <th colspan="9" style="border:1px solid #555;padding:4px;background:#dde8f4;text-align:center;">Persyaratan standar (mm)</th>
              <th rowspan="2" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;font-size:7pt;writing-mode:vertical-rl;">Jarak udara ≥220mm</th>
              <th rowspan="2" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;font-size:7pt;writing-mode:vertical-rl;">Ketebalan pelat rangka min 2mm</th>
              <th rowspan="2" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;font-size:7pt;writing-mode:vertical-rl;">Ketebalan cat (≥80 mikron)</th>
              <th rowspan="2" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;font-size:7pt;writing-mode:vertical-rl;">Kontinuitas TNHC</th>
              <th rowspan="2" style="border:1px solid #555;padding:3px 2px;background:#dde8f4;text-align:center;font-size:7pt;writing-mode:vertical-rl;">Drag Volt ≥30</th>
              <th rowspan="3" style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;min-width:60px;">Keterangan</th>
              <th rowspan="3" style="border:1px solid #555;background:#f0f4f8;width:28px;"></th>
            </tr>
            <tr>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">A</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">B</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">C</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">D</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">E</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">F</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">G</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">H</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;text-align:center;font-size:7.5pt;min-width:38px;">I</th>
            </tr>
            <tr>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">500/<br>TS-<br>10005</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">480</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">1900</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">460</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">390</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">407</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">310</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">1875</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">950</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;">1-2mm</th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;"></th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;"></th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;"></th>
              <th style="border:1px solid #555;padding:2px;background:#dde8f4;text-align:center;font-size:7pt;"></th>
            </tr>
          </thead>
          <tbody id="ks-tbody"></tbody>
        </table>
        <button class="add-row-btn" onclick="addKSRow()" style="margin:10px 0;">＋ Tambah Baris</button>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('konstruksi', collectKS)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('konstruksi')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetKS()">↺ Baru</button>
    </div>
  </div>

  <!-- ===== FORM: UJI FUNGSI (BDF-QAD-001-006) ===== -->
  <div id="form-ujifungsi" style="display:none;">
    <div style="background:white;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);margin-bottom:16px;overflow:hidden;">
      <div style="padding:16px;overflow-x:auto;-webkit-overflow-scrolling:touch;">
        <!-- Header form -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;">
          <tr><td colspan="8" style="padding:6px 4px;">
  <div style="display:flex;align-items:center;justify-content:space-between;">
    <div style="font-size:18pt;font-weight:900;font-family:Arial,sans-serif;letter-spacing:0.5px;">QUALITY FORM / FORMULIR MUTU</div>
    <img class="form-logo" src="" style="height:52px;width:auto;" alt="bd">
  </div>
</td></tr>
          <tr>
            <td colspan="5" style="background:#1a6fa8;color:white;font-weight:700;font-size:11pt;padding:6px 10px;border:1px solid #1a6fa8;">Uji fungsi dan kesesuaian</td>
            <td colspan="2" style="border:1px solid #aaa;padding:4px 8px;font-size:8pt;">Form no.</td>
            <td style="border:2px solid #1a6fa8;padding:5px 10px;font-weight:900;font-size:11pt;color:#1a6fa8;">BDF-QAD-001</td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;font-weight:700;">Purpose</td>
            <td colspan="3" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Sebagai lembar pencatatan hasil uji fungsi dan kesesuaian kubikel TM6</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Issue Date</td>
            <td colspan="2" style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">2025-03-01</td>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td>
          </tr>
          <tr>
            <td style="border:1px solid #aaa;padding:3px 6px;"></td><td colspan="3" style="border:1px solid #aaa;padding:3px 6px;"></td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Version no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">00 &nbsp; Revision no. &nbsp; 00</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;">Page no.</td>
            <td style="border:1px solid #aaa;padding:3px 6px;font-size:8pt;text-align:center;">1 of 1</td>
          </tr>
        </table>
        <!-- Info tipe + operator -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:9pt;margin-bottom:8px;border:1px solid #555;">
          <tr>
            <td style="border:1px solid #555;padding:7px 10px;width:50%;">
              <b>Tipe kubikel :</b>
              <label style="margin-left:12px;cursor:pointer;"><input type="checkbox" id="uf_lbs" style="margin-right:4px;">LBS</label>
              <label style="margin-left:12px;cursor:pointer;"><input type="checkbox" id="uf_tp" style="margin-right:4px;">TP</label>
              <label style="margin-left:12px;cursor:pointer;"><input type="checkbox" id="uf_vt" style="margin-right:4px;">VT</label>
              <label style="margin-left:12px;cursor:pointer;"><input type="checkbox" id="uf_cb" onchange="buildUFTable()" style="margin-right:4px;">CB</label>
            </td>
            <td style="border:1px solid #555;padding:7px 10px;">
              <b>Operator :</b> <input type="text" id="uf_operator" placeholder="Nama operator" style="border:none;border-bottom:1px solid #aaa;outline:none;width:65%;font-family:Arial;font-size:9pt;background:transparent;">
            </td>
          </tr>
          <tr>
            <td style="border:1px solid #555;padding:7px 10px;">
              <b>JO/NS :</b> <input type="text" id="uf_jo" placeholder="Nomor JO/NS" style="border:none;border-bottom:1px solid #aaa;outline:none;width:70%;font-family:Arial;font-size:9pt;background:transparent;">
            </td>
            <td style="border:1px solid #555;padding:7px 10px;">
              <b>Tanggal :</b> <input type="date" id="uf_tanggal" style="border:none;border-bottom:1px solid #aaa;outline:none;font-family:Arial;font-size:9pt;background:transparent;">
            </td>
          </tr>
        </table>
        <!-- Tabel mata uji -->
        <table style="width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:8.5pt;">
          <thead>
            <tr>
              <th style="border:1px solid #555;padding:5px 4px;background:#dde8f4;text-align:center;width:30px;">No</th>
              <th style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;width:22%;">Mata uji</th>
              <th style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;">Titik uji</th>
              <th colspan="2" style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;width:120px;">Hasil uji</th>
              <th style="border:1px solid #555;padding:5px 8px;background:#dde8f4;text-align:center;width:100px;">Keterangan</th>
            </tr>
            <tr>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;"></th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;"></th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;"></th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;width:60px;">Lulus</th>
              <th style="border:1px solid #555;padding:4px 6px;background:#dde8f4;text-align:center;width:60px;">Gagal</th>
              <th style="border:1px solid #555;padding:3px;background:#dde8f4;"></th>
            </tr>
          </thead>
          <tbody id="uf-static-table"></tbody>
        </table>
      </div>
    </div>
    <div class="bottom-actions">
      <button class="big-btn save" onclick="saveGenericRecord('ujifungsi', collectUF)">💾 Simpan Record</button>
      <button class="big-btn print-btn" onclick="printGeneric('ujifungsi')">🖨️ Cetak / PDF</button>
      <button class="big-btn reset" onclick="resetUF()">↺ Baru</button>
    </div>
  </div>

</div><!-- end scr-form -->

<!-- ===== RECORDS SCREEN ===== -->
<div id="scr-records" style="display:none;">
  <div class="stat-row">
    <div class="stat-card blue"><div class="stat-label">Total Record</div><div class="stat-val" id="st-total">0</div><div class="stat-sub">semua form</div></div>
    <div class="stat-card green"><div class="stat-label">Diterima / OK</div><div class="stat-val" id="st-ok">0</div></div>
    <div class="stat-card red"><div class="stat-label">Ditolak / NO</div><div class="stat-val" id="st-no">0</div></div>
    <div class="stat-card orange"><div class="stat-label">Bulan Ini</div><div class="stat-val" id="st-month">0</div><div class="stat-sub">record bulan ini</div></div>
  </div>
  <div class="card">
    <div class="card-header">📋 Semua Record <span style="font-size:11px;font-weight:400;opacity:0.7;margin-left:8px;">— data bersama, terbarui otomatis setiap 10 detik</span></div>
    <div class="card-body">
      <div class="rec-toolbar">
        <input class="search-input" type="text" id="search-q" placeholder="🔍 Cari..." oninput="renderRecords()">
        <select class="filter-sel" id="filter-type" onchange="renderRecords()">
          <option value="">Semua Jenis Form</option>
          <option value="incoming">Incoming</option>
          <option value="frekuensi">Frekuensi Daya</option>
          <option value="isolasi">Tahanan Isolasi</option>
          <option value="roadcard">Road Card</option>
          <option value="kontak">Tahanan Kontak</option>
          <option value="konstruksi">Konstruksi</option>
          <option value="ujifungsi">Uji Fungsi</option>
        </select>
        <select class="filter-sel" id="filter-status" onchange="renderRecords()">
          <option value="">Semua Status</option>
          <option value="DITERIMA">Diterima / OK</option>
          <option value="DITOLAK">Ditolak / NO</option>
        </select>
        <button class="nav-btn outline" onclick="loadRecords()" style="padding:8px 14px;background:transparent;border:1.5px solid var(--g200);color:var(--g700);">🔄 Refresh</button>
        <button class="nav-btn success" onclick="sendEmailAll()" style="padding:8px 14px;">📧 Kirim Semua ke Email</button>
        <button class="nav-btn success" onclick="exportCSV()" style="padding:8px 14px;">📥 Export CSV</button>
      </div>
      <div style="overflow-x:auto;">
        <table class="rec-table">
          <thead><tr><th>Tanggal</th><th>Jenis Form</th><th>Identifikasi</th><th>Operator</th><th>Status</th><th>Aksi</th></tr></thead>
          <tbody id="rec-tbody"></tbody>
        </table>
      </div>
      <div id="rec-empty" class="empty-state" style="display:none;"><div class="empty-icon">📂</div><div>Belum ada record tersimpan.<br>Buat form baru untuk memulai.</div></div>
    </div>
  </div>
</div>

</div><!-- end main-wrap -->

<div id="print-area"></div>
<div class="toast" id="toast"></div>

<script>
// ====== DATA ======
const LOGO_SRC = "data:image/png;base64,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";

// ============================================================
// KONFIGURASI EMAIL
// ============================================================
let EMAIL_TO = localStorage.getItem('qf_email') || '';

function setEmailAddress() {
  const e = prompt('Masukkan alamat email tujuan:', EMAIL_TO);
  if (e !== null) {
    EMAIL_TO = e.trim();
    localStorage.setItem('qf_email', EMAIL_TO);
    updateEmailBtn();
    toast(EMAIL_TO ? '✅ Email disimpan: ' + EMAIL_TO : '⚠ Email dihapus', EMAIL_TO ? 'ok' : '');
  }
}

function updateEmailBtn() {
  const btn = document.getElementById('nav-email-btn');
  if (!btn) return;
  if (!EMAIL_TO) {
    btn.textContent = '📧 Set Email';
    btn.title = 'Klik untuk mengatur email tujuan';
  } else {
    btn.textContent = '📧 Kirim ke Email';
    btn.title = 'Kirim semua record ke: ' + EMAIL_TO;
  }
}

function sendEmailAll() {
  if (!EMAIL_TO) { setEmailAddress(); return; }
  if (!records.length) { toast('Belum ada data', 'err'); return; }
  openPrintEmailWindow(records, true);
}

function sendEmail(r) {
  if (!EMAIL_TO) { setEmailAddress(); return; }
  openPrintEmailWindow([r], false);
}

/**
 * Buka jendela baru berisi HTML format print-ready.
 * Pengguna tinggal klik "Cetak / Simpan PDF" lalu lampirkan ke email,
 * atau klik "Kirim via Email" untuk membuka klien email default.
 */
function openPrintEmailWindow(rList, isAll) {
  const meta0 = FORM_META[rList[0].formType] || {};
  const subjectText = isAll
    ? `[QualityForm] Laporan Semua Record (${rList.length} data)`
    : `[QualityForm] ${meta0.label||rList[0].formType} — ${rList[0].id} — ${rList[0].status||'N/A'}`;

  // Bangun semua halaman print
  const pages = rList.map(r => {
    if (r.formType === 'incoming') return buildPrintHTML(r);
    return buildGenericPrintHTML(r);
  }).join('<div style="page-break-after:always;"></div>');

  // Style cetak yang sama dengan halaman utama
  const printCSS = `
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap');
    *{box-sizing:border-box;margin:0;padding:0;}
    body{font-family:Arial,Helvetica,sans-serif;background:#f0f4f8;color:#111;}
    /* ── toolbar (non-print) ── */
    #toolbar{background:#0f2744;color:#fff;padding:14px 24px;display:flex;
             align-items:center;gap:12px;flex-wrap:wrap;
             box-shadow:0 2px 10px rgba(0,0,0,.3);}
    #toolbar h2{flex:1;font-size:15px;font-weight:700;letter-spacing:-.3px;}
    .tb-btn{display:inline-flex;align-items:center;gap:6px;padding:8px 18px;
            border-radius:7px;font-size:13px;font-weight:700;cursor:pointer;
            border:none;font-family:inherit;transition:all .14s;}
    .tb-btn.print{background:#1b6fc8;color:#fff;}
    .tb-btn.print:hover{background:#1560b0;}
    .tb-btn.email{background:#15803d;color:#fff;}
    .tb-btn.email:hover{background:#166534;}
    .tb-btn.close{background:rgba(255,255,255,.12);color:#fff;
                  border:1px solid rgba(255,255,255,.25);}
    .tb-btn.close:hover{background:rgba(255,255,255,.22);}
    #info-bar{background:#1b6fc8;color:#fff;font-size:12px;padding:7px 24px;
              display:flex;align-items:center;gap:8px;}
    /* ── paper ── */
    .paper{background:#fff;margin:20px auto;padding:12mm 10mm;
           max-width:297mm;box-shadow:0 4px 24px rgba(0,0,0,.14);
           border-radius:4px;}
    /* ── print ── */
    @media print{
      *{-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important;}
      #toolbar,#info-bar{display:none!important;}
      body{background:#fff!important;}
      .paper{margin:0!important;padding:8mm 10mm!important;
             box-shadow:none!important;border-radius:0!important;max-width:none!important;}
      @page{size:A4 landscape;margin:0;}
    }
    /* ── form print styles ── */
    .pv{font-family:Arial,Helvetica,sans-serif;font-size:8.5pt;color:#111;width:100%;}
    .ph{display:table;width:100%;border-collapse:collapse;border:2px solid #0f2744;margin-bottom:7px;}
    .ph-logo{display:table-cell;width:68px;background:#0f2744;padding:8px;text-align:center;vertical-align:middle;}
    .ph-logo img{height:44px;width:auto;}
    .ph-body{display:table-cell;vertical-align:top;}
    .ph-title{background:#0f2744;color:#fff;padding:7px 12px;font-size:11.5pt;font-weight:900;letter-spacing:.2px;display:block;}
    .ph-row{display:table;width:100%;border-collapse:collapse;}
    .ph-cell{display:table-cell;border-top:1px solid #c5d5e8;border-right:1px solid #c5d5e8;padding:3px 10px;font-size:7.5pt;vertical-align:middle;}
    .ph-cell:last-child{border-right:none;}
    .ph-cell b{color:#0f2744;}
    .ph-code{display:table-cell;width:150px;background:#1b6fc8;color:#fff;font-weight:900;font-size:10pt;text-align:center;vertical-align:middle;padding:4px 10px;border-left:2px solid #0f2744;letter-spacing:.4px;}
    .pi{display:table;width:100%;border-collapse:collapse;border:1px solid #bbb;margin-bottom:6px;border-radius:2px;}
    .pi-c{display:table-cell;padding:5px 10px;border-right:1px solid #ccc;font-size:8.5pt;vertical-align:middle;}
    .pi-c:last-child{border-right:none;}
    .pi-c b{color:#0f2744;}
    .pt{width:100%;border-collapse:collapse;font-size:8pt;}
    .pt th{background:#d6e6f7;border:1px solid #7ca3c8;padding:5px 4px;text-align:center;font-size:7.5pt;font-weight:700;color:#0c1f3a;vertical-align:middle;line-height:1.3;}
    .pt th.dk{background:#0f2744;color:#fff;border-color:#0f2744;}
    .pt td{border:1px solid #aabcce;padding:4px 5px;vertical-align:middle;height:22px;font-size:8pt;}
    .pt td.c{text-align:center;}
    .pt tbody tr:nth-child(even) td{background:#f4f8fc;}
    .pt .sh-dk td{background:#0f2744!important;color:#fff!important;font-weight:700;font-size:8pt;padding:5px 8px;}
    .pt .sh-lt td{background:#d6e6f7!important;font-weight:700;font-size:7.5pt;padding:4px 8px;color:#0c1f3a;}
    .pt .sh-ref td{background:#f4f8fc;font-size:7.5pt;color:#555;padding:4px 8px;font-style:italic;}
    .pstat{display:inline-block;padding:4px 14px;border-radius:3px;font-size:10pt;font-weight:900;letter-spacing:.3px;}
    .pstat.ok{background:#dcfce7;border:2px solid #15803d;color:#14532d;}
    .pstat.no{background:#fee2e2;border:2px solid #b91c1c;color:#7f1d1d;}
    .pstat.nd{background:#f1f5f9;border:2px solid #94a3b8;color:#475569;}
    .psign{display:table;width:100%;border-collapse:collapse;border:1px solid #bbb;margin-top:8px;}
    .psign-c{display:table-cell;text-align:center;padding:8px 10px;border-right:1px solid #ccc;font-size:8pt;vertical-align:bottom;}
    .psign-c:last-child{border-right:none;}
    .psign-c .name-line{border-top:1px solid #888;margin-top:36px;padding-top:4px;font-weight:700;}
    .psign-c .role-line{font-size:7.5pt;color:#666;}
  `;

  const emailHref = `mailto:${encodeURIComponent(EMAIL_TO)}?subject=${encodeURIComponent(subjectText)}&body=${encodeURIComponent('Terlampir dokumen Quality Form BDF QAD.\n\nSilakan cetak file PDF yang sudah disiapkan dan lampirkan ke email ini.\n\n---\nDikirim dari Quality Form — BDF QAD')}`;

  const html = `<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>${subjectText}</title>
<style>${printCSS}</style>
</head>
<body>
<div id="toolbar">
  <h2>📄 ${isAll ? 'Laporan Semua Record (' + rList.length + ' data)' : subjectText}</h2>
  <button class="tb-btn print" onclick="window.print()">🖨️ Cetak / Simpan PDF</button>
  <button class="tb-btn email" onclick="window.location.href='${emailHref.replace(/'/g,"\\'")}'" title="Buka klien email">📧 Kirim via Email</button>
  <button class="tb-btn close" onclick="window.close()">✕ Tutup</button>
</div>
<div id="info-bar">
  ℹ️ Klik <b>Cetak / Simpan PDF</b> → pilih <b>"Simpan sebagai PDF"</b> → lampirkan ke email Anda.
  &nbsp;|&nbsp; Tujuan email: <b>${EMAIL_TO}</b>
</div>
<div class="paper">
${pages}
</div>
</body>
</html>`;

  const win = window.open('', '_blank', 'width=1100,height=800,scrollbars=yes');
  if (!win) { toast('⚠️ Popup diblokir! Izinkan popup di browser.', 'err'); return; }
  win.document.open();
  win.document.write(html);
  win.document.close();
}

// ============================================================
// PENYIMPANAN LOKAL (localStorage)
// ============================================================
let records = JSON.parse(localStorage.getItem('qf_bdf_v1') || '[]');
let editId = null;
let currentStatus = '';
let vc = 0, uc = 0;
let fdCount = 0, irCount = 0, tkCount = 0;
let currentForm = null;

function saveRecords() {
  localStorage.setItem('qf_bdf_v1', JSON.stringify(records));
}

function loadRecords() {
  records = JSON.parse(localStorage.getItem('qf_bdf_v1') || '[]');
  renderStats();
  if (document.getElementById('scr-records').style.display !== 'none') renderRecords();
}

// ============================================================
// KIRIM KE EMAIL — format data record jadi teks email
// ============================================================
function buildEmailBody(r) {
  const meta = FORM_META[r.formType] || {};
  const lines = [
    '=== QUALITY FORM — BDF QAD ===',
    '',
    `Form       : ${meta.label || r.formType}`,
    `Kode Form  : ${meta.code || ''}`,
    `ID Record  : ${r.id}`,
    `Tanggal    : ${r.tgl_inspeksi || r.tanggal || ''}`,
    `Operator   : ${r.operator || r.inspector || ''}`,
    `Status     : ${r.status || ''}`,
    '',
  ];

  // Tambah field spesifik per form
  if (r.formType === 'incoming') {
    lines.push(`Spesifikasi   : ${r.spesifikasi||''}`);
    lines.push(`Kode Material : ${r.kode_material||''}`);
    lines.push(`Supplier      : ${r.supplier||''}`);
    lines.push(`No. PO        : ${r.no_po||''}`);
    lines.push(`Jml Datang    : ${r.jml_datang||''}`);
    lines.push(`Jml Sample    : ${r.jml_sample||''}`);
    lines.push(`AQL           : ${r.aql||''}`);
    lines.push(`Catatan       : ${r.catatan||''}`);
    if (r.visual && r.visual.length) {
      lines.push(''); lines.push('-- Cek Visual --');
      r.visual.forEach((v,i) => lines.push(`  ${i+1}. ${v.item||''} | OK: ${v.ok||''} | NO: ${v.no||''}`));
    }
  } else if (r.formType === 'frekuensi' || r.formType === 'isolasi' || r.formType === 'kontak' || r.formType === 'konstruksi') {
    lines.push(`No Seri / JO : ${r.noseri||r.jo||''}`);
    if (r.rows && r.rows.length) {
      lines.push(''); lines.push('-- Data Pengukuran --');
      r.rows.forEach((row,i) => {
        const vals = Object.entries(row).filter(([k])=>k!=='no').map(([k,v])=>`${k}:${v}`).join(' | ');
        lines.push(`  Baris ${i+1}: ${vals}`);
      });
    }
  } else if (r.formType === 'roadcard' || r.formType === 'ujifungsi') {
    lines.push(`Type   : ${r.type||r.tipe||''}`);
    lines.push(`JO/NS  : ${r.jo||''}`);
  }

  lines.push(''); lines.push('---');
  lines.push('Dikirim otomatis dari Quality Form — BDF QAD');
  return lines.join('\n');
}

// ====== INIT — set logos immediately ======
(function(){
  const navLogo = document.getElementById('nav-logo');
  if (navLogo) { navLogo.src = LOGO_SRC; }
  document.querySelectorAll('.form-logo').forEach(img => { img.src = LOGO_SRC; });
  const menuLogo = document.getElementById('menu-logo');
  if (menuLogo) { menuLogo.src = LOGO_SRC; }
  updateEmailBtn();
})();

renderStats();


// ====== NAVIGATION ======
function showHome() {
  document.getElementById('scr-menu').style.display = 'block';
  document.getElementById('scr-form').style.display = 'none';
  document.getElementById('scr-records').style.display = 'none';
  document.getElementById('tab-bar').style.display = 'none';
  document.getElementById('nav-home-btn').style.display = 'none';
  document.getElementById('nav-records-btn').style.display = 'none';
  document.getElementById('nav-new-btn').style.display = 'none';
  document.getElementById('nav-email-btn').style.display = 'none';
  document.getElementById('nav-subtitle').textContent = '— BDF QAD';
  currentForm = null;
}

const FORM_META = {
  incoming:    { code:'BDF-MCD-001-001', label:'Incoming Form' },
  frekuensi:   { code:'BDF-QAD-001-001', label:'Frekuensi Daya' },
  isolasi:     { code:'BDF-QAD-001-002', label:'Tahanan Isolasi' },
  roadcard:    { code:'BDF-QAD-001-003', label:'Road Card PHBTM' },
  kontak:      { code:'BDF-QAD-001-004', label:'Tahanan Kontak' },
  konstruksi:  { code:'BDF-QAD-001-005', label:'Konstruksi' },
  ujifungsi:   { code:'BDF-QAD-001-006', label:'Uji Fungsi & Kesesuaian' },
};

function openForm(type) {
  currentForm = type;
  // Hide all sub-forms
  Object.keys(FORM_META).forEach(k => {
    const el = document.getElementById('form-'+k);
    if (el) el.style.display = 'none';
  });
  const target = document.getElementById('form-'+type);
  if (target) target.style.display = 'block';

  document.getElementById('scr-menu').style.display = 'none';
  document.getElementById('scr-form').style.display = 'block';
  document.getElementById('scr-records').style.display = 'none';
  document.getElementById('tab-bar').style.display = 'flex';
  document.getElementById('tab-form').classList.add('active');
  document.getElementById('tab-records').classList.remove('active');
  document.getElementById('nav-home-btn').style.display = 'flex';
  document.getElementById('nav-records-btn').style.display = 'flex';
  document.getElementById('nav-new-btn').style.display = 'none';
  document.getElementById('nav-email-btn').style.display = 'flex';
  const meta = FORM_META[type];
  document.getElementById('nav-subtitle').textContent = '— ' + meta.code;

  // Init form-specific defaults
  if (type === 'incoming') {
    if (!vc) { addVisual(); addVisual(); addVisual(); }
    if (!uc) addUkur();
    document.getElementById('tgl_inspeksi').valueAsDate = new Date();
  } else if (type === 'frekuensi') {
    document.getElementById('fd_tanggal').valueAsDate = new Date();
    if (!fdCount) { addFDRow(); addFDRow(); addFDRow(); addFDRow(); addFDRow(); }
  } else if (type === 'isolasi') {
    document.getElementById('ir_tanggal').valueAsDate = new Date();
    if (!irCount) { addIRRow(); addIRRow(); addIRRow(); addIRRow(); addIRRow(); }
  } else if (type === 'roadcard') {
    buildRCTable();
  } else if (type === 'kontak') {
    document.getElementById('tk_tanggal').valueAsDate = new Date();
    if (!tkCount) { addTKRow(); addTKRow(); addTKRow(); addTKRow(); addTKRow(); }
  } else if (type === 'konstruksi') {
    document.getElementById('ks_tanggal').valueAsDate = new Date();
    if (!window.ksCount) { addKSRow(); addKSRow(); addKSRow(); addKSRow(); addKSRow(); }
  } else if (type === 'ujifungsi') {
    document.getElementById('uf_tanggal').valueAsDate = new Date();
    buildUFTable();
  }
  window.scrollTo(0, 0);
}

function showTab(t) {
  if (t === 'records') {
    document.getElementById('scr-form').style.display = 'none';
    document.getElementById('scr-records').style.display = 'block';
    document.getElementById('scr-menu').style.display = 'none';
    document.getElementById('tab-bar').style.display = 'flex';
    document.getElementById('nav-home-btn').style.display = 'flex';
    document.getElementById('nav-records-btn').style.display = 'none';
    document.getElementById('nav-new-btn').style.display = 'flex';
    document.getElementById('tab-form').classList.remove('active');
    document.getElementById('tab-records').classList.add('active');
    renderRecords();
  } else if (t === 'form') {
    if (!currentForm) { showHome(); return; }
    document.getElementById('scr-form').style.display = 'block';
    document.getElementById('scr-records').style.display = 'none';
    document.getElementById('nav-records-btn').style.display = 'flex';
    document.getElementById('nav-new-btn').style.display = 'none';
    document.getElementById('tab-form').classList.add('active');
    document.getElementById('tab-records').classList.remove('active');
  }
}

// ====== INCOMING FORM LOGIC ======
function addVisual() {
  vc++;
  const n = vc;
  const tr = document.createElement('tr');
  tr.className = 'no-col'; tr.id = 'vr' + n;
  tr.innerHTML = `<td>${n}</td><td><input type="text" id="vi${n}" placeholder="Item yang diperiksa..."></td><td><input type="text" id="vok${n}" placeholder="—" style="text-align:center;"></td><td><input type="text" id="vno${n}" placeholder="—" style="text-align:center;"></td><td class="del-col"><button class="del-btn" onclick="document.getElementById('vr${n}').remove()">×</button></td>`;
  document.getElementById('visual-tbody').appendChild(tr);
}
function addUkur() {
  uc++;
  const n = uc;
  const tr = document.createElement('tr');
  tr.id = 'ur' + n;
  const abcdef = ['a','b','c','d','e','f'].map(l => `<td class="col-af"><button type="button" class="af-toggle" id="u${l}${n}" onclick="toggleAF('${l}','${n}')" title="Klik untuk OK/NO">—</button><input type="hidden" id="u${l}${n}_val" value=""></td>`).join('');
  tr.innerHTML = `<td>${n}</td>${abcdef}<td class="col-hasil"><div class="hasil-btn-wrap"><button type="button" class="hasil-btn" id="uhasil${n}_ok" onclick="toggleUkurHasil('${n}','OK')">OK</button><button type="button" class="hasil-btn" id="uhasil${n}_no" onclick="toggleUkurHasil('${n}','NO')">NO</button></div><input type="hidden" id="uhasil${n}" value=""></td><td><button class="del-btn" onclick="document.getElementById('ur${n}').remove()">×</button></td>`;
  document.getElementById('ukur-tbody').appendChild(tr);
}
function toggleAF(col, n) {
  const btn = document.getElementById('u' + col + n);
  const hid = document.getElementById('u' + col + n + '_val');
  if (!btn || !hid) return;
  if (hid.value === '' || hid.value === 'NO') { hid.value = 'OK'; btn.textContent = '✓'; btn.className = 'af-toggle ok-active'; }
  else { hid.value = 'NO'; btn.textContent = '✗'; btn.className = 'af-toggle no-active'; }
}
function toggleUkurHasil(n, val) {
  const hid = document.getElementById('uhasil' + n);
  const okBtn = document.getElementById('uhasil' + n + '_ok');
  const noBtn = document.getElementById('uhasil' + n + '_no');
  if (!hid) return;
  if (hid.value === val) { hid.value = ''; okBtn.classList.remove('ok-active'); noBtn.classList.remove('no-active'); }
  else { hid.value = val; okBtn.classList.toggle('ok-active', val==='OK'); okBtn.classList.remove('no-active'); noBtn.classList.toggle('no-active', val==='NO'); noBtn.classList.remove('ok-active'); }
}
function setStatus(s) {
  currentStatus = s;
  document.getElementById('btn-diterima').classList.toggle('active', s==='DITERIMA');
  document.getElementById('btn-ditolak').classList.toggle('active', s==='DITOLAK');
}
function v(id) { return (document.getElementById(id)||{}).value||''; }
function collect() {
  const vis = [];
  for (let i=1;i<=vc;i++) {
    if (!document.getElementById('vr'+i)) continue;
    const item = (document.getElementById('vi'+i)||{}).value||'';
    if (!item.trim()) continue;
    vis.push({ item, ok:(document.getElementById('vok'+i)||{}).value||'', no:(document.getElementById('vno'+i)||{}).value||'' });
  }
  const meas = [];
  for (let i=1;i<=uc;i++) {
    if (!document.getElementById('ur'+i)) continue;
    const row = {};
    ['a','b','c','d','e','f'].forEach(l=>{ row[l]=(document.getElementById('u'+l+i+'_val')||{}).value||''; });
    row.hasil=(document.getElementById('uhasil'+i)||{}).value||'';
    meas.push(row);
  }
  return {
    formType: 'incoming',
    spesifikasi: v('spesifikasi'), kode_material: v('kode_material'),
    supplier: v('supplier'), no_po: v('no_po'), tgl_inspeksi: v('tgl_inspeksi'),
    aql: v('aql'), jml_datang: v('jml_datang'), jml_sample: v('jml_sample'),
    std_sert: v('std_sert'), visual: vis, measurement: meas,
    ket_a:v('ket_a'), ket_b:v('ket_b'), ket_c:v('ket_c'),
    ket_d:v('ket_d'), ket_e:v('ket_e'), ket_f:v('ket_f'),
    catatan: v('catatan'), no_ncr: v('no_ncr'),
    inspector: v('inspector_name'), spv: v('spv_name'),
    status: currentStatus
  };
}
function saveRecord() {
  const data = collect();
  if (!data.spesifikasi.trim()) { toast('⚠️ Isi Spesifikasi terlebih dahulu!', 'err'); return; }
  const btn = document.getElementById('btn-save');
  btn.disabled = true; btn.innerHTML = '<span class="spin"></span>Menyimpan...';
  setTimeout(() => {
    if (editId) {
      const idx = records.findIndex(r=>r.id===editId);
      if (idx>=0) { data.id = editId; data.updated = new Date().toISOString(); records[idx]=data; }
      editId = null; btn.textContent = '💾 Simpan Record';
      toast('✅ Record berhasil diupdate!', 'ok');
    } else {
      data.id = Date.now().toString(); data.created = new Date().toISOString();
      records.unshift(data); toast('✅ Record berhasil disimpan!', 'ok');
    }
    saveRecords();
    btn.disabled = false; btn.innerHTML = '💾 Simpan Record';
    renderStats();
    // Tawaran kirim email
    setTimeout(() => {
      const saved = records.find(r=>r.id===(editId||data.id));
      if (saved && confirm('Record berhasil disimpan!\n\nKirim data ini ke email sekarang?')) {
        sendEmail(saved);
      }
    }, 400);
  }, 300);
}
function newForm() {
  editId = null;
  ['spesifikasi','kode_material','supplier','no_po','aql','jml_datang','jml_sample','std_sert','catatan','no_ncr','inspector_name','spv_name','ket_a','ket_b','ket_c','ket_d','ket_e','ket_f'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; });
  document.getElementById('tgl_inspeksi').valueAsDate = new Date();
  document.getElementById('visual-tbody').innerHTML='';
  document.getElementById('ukur-tbody').innerHTML='';
  vc=0; uc=0; setStatus('');
  document.getElementById('btn-save').textContent='💾 Simpan Record';
  addVisual(); addVisual(); addVisual(); addUkur();
  showTab('form'); window.scrollTo(0,0);
}

// ====== GENERIC SAVE/COLLECT FOR OTHER FORMS ======
function collectFD() {
  const rows = [];
  document.querySelectorAll('#fd-tbody tr').forEach((tr,i) => {
    rows.push({
      no: i+1,
      operator: tr.querySelector('.fd-operator')?.value||'',
      tanggal: tr.querySelector('.fd-tanggal')?.value||'',
      noseri: tr.querySelector('.fd-noseri')?.value||'',
      vl1a: tr.querySelector('.fd-vl1a')?.value||'',
      vl1b: tr.querySelector('.fd-vl1b')?.value||'',
      vl2a: tr.querySelector('.fd-vl2a')?.value||'',
      vl2b: tr.querySelector('.fd-vl2b')?.value||'',
      vl3a: tr.querySelector('.fd-vl3a')?.value||'',
      vl3b: tr.querySelector('.fd-vl3b')?.value||'',
      t1l1: tr.querySelector('.fd-t1l1')?.value||'',
      t1l2: tr.querySelector('.fd-t1l2')?.value||'',
      t1l3: tr.querySelector('.fd-t1l3')?.value||'',
      t2l1: tr.querySelector('.fd-t2l1')?.value||'',
      t2l2: tr.querySelector('.fd-t2l2')?.value||'',
      t2l3: tr.querySelector('.fd-t2l3')?.value||'',
      t3l1: tr.querySelector('.fd-t3l1')?.value||'',
      t3l2: tr.querySelector('.fd-t3l2')?.value||'',
      t3l3: tr.querySelector('.fd-t3l3')?.value||'',
      arus1: tr.querySelector('.fd-arus1')?.value||'',
      ss2: tr.querySelector('.fd-ss2')?.value||'',
      ss3: tr.querySelector('.fd-ss3')?.value||'',
      ssf: tr.querySelector('.fd-ssf')?.value||'',
      arus2: tr.querySelector('.fd-arus2')?.value||'',
      tb1: tr.querySelector('.fd-tb1')?.value||'',
      tb2: tr.querySelector('.fd-tb2')?.value||'',
      tb3: tr.querySelector('.fd-tb3')?.value||'',
      lulus: tr.querySelector('.fd-hasil-val')?.value==='OK'?'√':'',
      gagal: tr.querySelector('.fd-hasil-val')?.value==='NO'?'✗':'',
      ket: tr.querySelector('.fd-ket')?.value||'',
    });
  });
  return { formType:'frekuensi', no:v('fd_no'), operator:v('fd_operator'), tanggal:v('fd_tanggal'), noseri:v('fd_noseri'), catatan:v('fd_catatan'), rows, inspector:v('fd_inspector'), spv:v('fd_spv'), status:'' };
}
function collectIR() {
  const rows = [];
  document.querySelectorAll('#ir-tbody tr').forEach((tr,i) => {
    rows.push({
      no: i+1,
      operator: tr.querySelector('.ir-operator')?.value||'',
      tanggal: tr.querySelector('.ir-tanggal')?.value||'',
      tipe: tr.querySelector('.ir-tipe-val')?.value||'',
      noseri: tr.querySelector('.ir-noseri')?.value||'',
      l1g: tr.querySelector('.ir-l1g')?.value||'',
      l2g: tr.querySelector('.ir-l2g')?.value||'',
      l3g: tr.querySelector('.ir-l3g')?.value||'',
      l1l2: tr.querySelector('.ir-l1l2')?.value||'',
      l1l3: tr.querySelector('.ir-l1l3')?.value||'',
      l2l3: tr.querySelector('.ir-l2l3')?.value||'',
      ket: tr.querySelector('.ir-ket')?.value||'',
    });
  });
  return { formType:'isolasi', no:v('ir_no'), operator:v('ir_operator'), tanggal:v('ir_tanggal'), tipe:v('ir_tipe'), noseri:v('ir_noseri'), catatan:v('ir_catatan'), rows, inspector:v('ir_inspector'), spv:v('ir_spv'), status:'' };
}
function collectRC() {
  const rows = [];
  document.querySelectorAll('#rc-tbody tr:not(.section-header)').forEach(tr => {
    const item = tr.querySelector('.rc-item');
    if (item) {
      const hidResult = tr.querySelector('.rc-result-val');
      rows.push({ item: item.textContent, nilai: tr.querySelector('.rc-nilai')?.value||'', hasil: hidResult?.value||'' });
    }
  });
  return { formType:'roadcard', type:v('rc_type'), spesifikasi:v('rc_spesifikasi'), jo:v('rc_jo'), tanggal:v('rc_tanggal'), operator:v('rc_operator'), inspector:v('rc_inspector'), catatan:v('rc_catatan'), rows, status: rows.every(r=>r.hasil==='OK')?'DITERIMA':rows.some(r=>r.hasil==='NO')?'DITOLAK':'' };
}
function collectTK() {
  const rows = [];
  document.querySelectorAll('#tk-tbody tr').forEach((tr,i) => {
    rows.push({
      no: i+1,
      tanggal: tr.querySelector('.tk-tglopr')?.value||'',
      noseri: tr.querySelector('.tk-noseri')?.value||'',
      cb: tr.querySelector('.tk-cb')?.checked||false,
      vt: tr.querySelector('.tk-vt')?.checked||false,
      tp: tr.querySelector('.tk-tp')?.checked||false,
      lbs: tr.querySelector('.tk-lbs')?.checked||false,
      t1l1: tr.querySelector('.tk-t1l1')?.value||'', t1l2: tr.querySelector('.tk-t1l2')?.value||'', t1l3: tr.querySelector('.tk-t1l3')?.value||'',
      t2l1: tr.querySelector('.tk-t2l1')?.value||'', t2l2: tr.querySelector('.tk-t2l2')?.value||'', t2l3: tr.querySelector('.tk-t2l3')?.value||'',
      t3l1: tr.querySelector('.tk-t3l1')?.value||'', t3l2: tr.querySelector('.tk-t3l2')?.value||'', t3l3: tr.querySelector('.tk-t3l3')?.value||'',
      t4l1: tr.querySelector('.tk-t4l1')?.value||'', t4l2: tr.querySelector('.tk-t4l2')?.value||'', t4l3: tr.querySelector('.tk-t4l3')?.value||'',
      ket: tr.querySelector('.tk-ket')?.value||'',
    });
  });
  return { formType:'kontak', no:v('tk_no'), tanggal:v('tk_tanggal'), operator:v('tk_operator'), noseri:v('tk_noseri'), catatan:v('tk_catatan'), rows, inspector:v('tk_inspector'), spv:v('tk_spv'), status:'' };
}
function collectKS() {
  const rows = [];
  document.querySelectorAll('#ks-tbody tr:not(.section-header)').forEach(tr => {
    const item = tr.querySelector('.ks-item');
    if (item) {
      const hidResult = tr.querySelector('.ks-result-val');
      rows.push({ item: item.textContent, nilai: tr.querySelector('.ks-nilai')?.value||'', hasil: hidResult?.value||'' });
    }
  });
  return { formType:'konstruksi', no:v('ks_no'), operator:v('ks_operator'), tanggal:v('ks_tanggal'), noseri:v('ks_noseri'), catatan:v('ks_catatan'), rows, inspector:v('ks_inspector'), spv:v('ks_spv'), status: rows.every(r=>r.hasil==='OK')?'DITERIMA':rows.some(r=>r.hasil==='NO')?'DITOLAK':'' };
}
function collectUF() {
  const tipe = document.getElementById('uf_lbs')?.checked?'LBS':document.getElementById('uf_tp')?.checked?'TP':document.getElementById('uf_vt')?.checked?'VT':document.getElementById('uf_cb')?.checked?'CB':'';
  const rows = [];
  document.querySelectorAll('#uf-static-table tr').forEach(tr => {
    const titik = tr.querySelector('td:first-child');
    if (titik && !titik.hasAttribute('rowspan') && titik.querySelector?.('input') === null) {
      const lulus = tr.querySelector('.uf-lulus')?.value||'';
      const gagal = tr.querySelector('.uf-gagal')?.value||'';
      if (titik.textContent.trim()) rows.push({ item: titik.textContent.trim(), lulus, gagal });
    }
  });
  return { formType:'ujifungsi', tipe, jo:v('uf_jo'), tanggal:v('uf_tanggal'), operator:v('uf_operator'), rows, status:'' };
}

function saveGenericRecord(type, collectFn) {
  const data = collectFn();
  data.id = editId || Date.now().toString();
  data.created = new Date().toISOString();
  if (editId) {
    const idx = records.findIndex(r=>r.id===editId);
    if (idx>=0) { records[idx]=data; } editId=null;
    toast('✅ Record diupdate!', 'ok');
  } else {
    records.unshift(data);
    toast('✅ Record disimpan!', 'ok');
  }
  saveRecords();
  renderStats();
  // Tawaran kirim email
  setTimeout(() => {
    if (confirm('Record berhasil disimpan!\n\nKirim data ini ke email sekarang?')) {
      sendEmail(data);
    }
  }, 400);
}
function makeOkNoCell(cls) {
  return `<div class="ok-no-cell"><input type="hidden" class="${cls}-result-val" value=""><button class="okno-btn" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" onclick="toggleOkNo(this,'NO')">NO</button></div>`;
}
function toggleOkNo(btn, val) {
  const wrap = btn.closest('.ok-no-cell');
  const hid = wrap.querySelector('input[type=hidden]');
  const btns = wrap.querySelectorAll('.okno-btn');
  if (hid.value === val) { hid.value=''; btns.forEach(b=>b.classList.remove('ok-active','no-active')); return; }
  hid.value = val;
  btns.forEach(b=>{ b.classList.remove('ok-active','no-active'); if(b.textContent===val) b.classList.add(val==='OK'?'ok-active':'no-active'); });
}

function addFDRow() {
  fdCount++;
  const n = fdCount;
  const tr = document.createElement('tr');
  tr.className = 'no-col'; tr.id = 'fdr'+n;
  const td  = (cls,ph,w) => `<td style="border:1px solid #e0e0e0;padding:1px;"><input type="text" class="${cls}" placeholder="${ph}" style="width:${w||'100%'};border:none;padding:3px 2px;font-family:Inter,sans-serif;font-size:11px;outline:none;text-align:center;"></td>`;
  const tdL = (cls,ph)   => `<td style="border:1px solid #e0e0e0;padding:1px;"><input type="text" class="${cls}" placeholder="${ph}" style="width:100%;border:none;padding:3px 4px;font-family:Inter,sans-serif;font-size:11px;outline:none;"></td>`;
  // 31 td total matching header leaf columns:
  // 4 info + 6 VPIS + 9 Tertutup(S1L1,S1L2,S1L3) + 1 Arus + 3 S1S2F + 1 Arus + 3 Terbuka + 2 Hasil + 1 Ket + 1 Del
  tr.innerHTML =
    `<td style="text-align:center;color:#999;border:1px solid #e0e0e0;padding:3px;font-size:11px;">${n}</td>` +
    tdL('fd-operator','Operator') +
    tdL('fd-tanggal','Tanggal') +
    tdL('fd-noseri','No Seri/JO') +
    // VPIS L1 (10%, 45%)
    td('fd-vl1a','10%','36px') + td('fd-vl1b','45%','36px') +
    // VPIS L2 (10%, 45%)
    td('fd-vl2a','10%','36px') + td('fd-vl2b','45%','36px') +
    // VPIS L3 (10%, 45%)
    td('fd-vl3a','10%','36px') + td('fd-vl3b','45%','36px') +
    // Posisi Tertutup S1(L1): L1, L2, L3
    td('fd-t1l1','','38px') + td('fd-t1l2','','38px') + td('fd-t1l3','','38px') +
    // S1(L2): L1, L2, L3
    td('fd-t2l1','','38px') + td('fd-t2l2','','38px') + td('fd-t2l3','','38px') +
    // S1(L3): L1, L2, L3
    td('fd-t3l1','','38px') + td('fd-t3l2','','38px') + td('fd-t3l3','','38px') +
    // Arus bocor 1
    td('fd-arus1','mA','32px') +
    // S1+S2+F: L2, L3, S1+F
    td('fd-ss2','','38px') + td('fd-ss3','','38px') + td('fd-ssf','','38px') +
    // Arus bocor 2
    td('fd-arus2','mA','32px') +
    // Posisi Terbuka: S1+F, S2+F, Arus bocor
    td('fd-tb1','','44px') + td('fd-tb2','','44px') + td('fd-tb3','mA','32px') +
    // Hasil: Lulus, Gagal (shared hidden)
    `<td style="border:1px solid #e0e0e0;padding:1px;text-align:center;"><input type="hidden" class="fd-hasil-val" value=""><button class="okno-btn" style="padding:2px 6px;font-size:10px;min-width:32px;" onclick="toggleOkNo(this,'OK')">OK</button></td>` +
    `<td style="border:1px solid #e0e0e0;padding:1px;text-align:center;"><button class="okno-btn" style="padding:2px 6px;font-size:10px;min-width:32px;" onclick="toggleOkNo(this,'NO')">NO</button></td>` +
    tdL('fd-ket','Ket') +
    `<td style="border:1px solid #e0e0e0;text-align:center;"><button class="del-btn" style="background:transparent;border:none;color:#ccc;cursor:pointer;font-size:14px;padding:2px 6px;" onclick="this.closest('tr').remove()">×</button></td>`;
  document.getElementById('fd-tbody').appendChild(tr);
}
function addIRRow() {
  irCount++;
  const n = irCount;
  const tr = document.createElement('tr');
  tr.className = 'no-col'; tr.id = 'irr'+n;
  const inp = (cls,ph,w) => `<input type="text" class="${cls}" placeholder="${ph}" style="width:${w||'100%'};border:none;padding:4px;font-family:Inter,sans-serif;font-size:12px;outline:none;text-align:center;">`;
  tr.innerHTML = `
    <td style="text-align:center;color:#999;border:1px solid #e0e0e0;padding:4px;">${n}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-operator','operator')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-tanggal','tanggal')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-tipe-val','tipe','70px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-noseri','NS/JO')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l1g','L1-G','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l2g','L2-G','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l3g','L3-G','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l1l2','L1-L2','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l1l3','L1-L3','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-l2l3','L2-L3','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ir-ket','keterangan')}</td>
    <td class="del-col" style="border:1px solid #e0e0e0;"><button class="del-btn" onclick="this.closest('tr').remove()">×</button></td>`;
  document.getElementById('ir-tbody').appendChild(tr);
}
function addTKRow() {
  tkCount++;
  const n = tkCount;
  const tr = document.createElement('tr');
  tr.className = 'no-col'; tr.id = 'tkr'+n;
  const inp = (cls,w) => `<input type="text" class="${cls}" style="width:${w||'100%'};border:none;padding:3px;font-family:Inter,sans-serif;font-size:12px;outline:none;text-align:center;">`;
  const chk = (cls) => `<input type="checkbox" class="${cls}" style="width:16px;height:16px;">`;
  tr.innerHTML = `
    <td style="text-align:center;color:#999;border:1px solid #e0e0e0;padding:4px;">${n}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-tglopr')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-noseri')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;text-align:center;">${chk('tk-cb')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;text-align:center;">${chk('tk-vt')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;text-align:center;">${chk('tk-tp')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;text-align:center;">${chk('tk-lbs')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t1l1','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t1l2','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t1l3','50px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t2l1','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t2l2','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t2l3','50px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t3l1','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t3l2','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t3l3','50px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t4l1','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t4l2','50px')}</td><td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-t4l3','50px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('tk-ket')}</td>
    <td class="del-col" style="border:1px solid #e0e0e0;"><button class="del-btn" onclick="this.closest('tr').remove()">×</button></td>`;
  document.getElementById('tk-tbody').appendChild(tr);
}

// ====== ROAD CARD TABLE ======
function buildRCTable() {
  if (document.querySelector('#rc-aks-tbody tr')) return; // already built
  const inp = `<input type="text" style="width:100%;border:none;outline:none;padding:4px;font-size:8.5pt;">`;
  const inpS = `<div class="ok-no-cell" style="padding:2px 4px;"><input type="hidden" class="rc-result-val" value=""><button class="okno-btn" style="padding:4px 8px;font-size:11px;" onclick="toggleOkNo(this,'OK')">OK</button><button class="okno-btn" style="padding:4px 8px;font-size:11px;" onclick="toggleOkNo(this,'NO')">NO</button></div>`;
  const td = `style="border:1px solid #555;padding:2px;"`;
  const tdC = `style="border:1px solid #555;padding:2px;text-align:center;"`;

  // Kelengkapan Aksesoris
  const aksItems = ['Pencegah kondensasi/heater','Pengaman lebur/Fuse','Busbar fasa','Busbar grounding','Transformator arus (CT)','Transformator tegangan (VT)','Voltmeter','Relay','Temporary Power Suply (TPS)'];
  const aksBody = document.getElementById('rc-aks-tbody');
  aksItems.forEach((item,i) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td ${td}>${item}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${tdC}>${inpS}</td><td ${tdC}>${inpS}</td>${i===0?`<td rowspan="9" style="border:1px solid #555;padding:5px 8px;font-size:7.5pt;color:#555;text-align:center;vertical-align:middle;">BDF-PRO-001-002<br>BDF-QAD-001-005<br>BDF-QAD-001-006</td>`:''}`;
    aksBody.appendChild(tr);
  });

  // Pengujian Torsi
  const torsiData = [
    ['Sekunder CT/VT','6x12','8'],['Baut - standart','6x16','8'],['Connector fuse','8x16','15'],
    ['Isolator earthing CB','8x20','15'],['Earth interuptor/isolator/pole CB','8x25','28'],
    ['Deflector upper DS','10x25','35'],['Cu bar connection-isolator CB','10x35','50'],
    ['Pole isolator','10x40','20'],['Primer CT','12x30','30'],['Connection extended busbar','Mur 12','30']
  ];
  const torsiBody = document.getElementById('rc-torsi-tbody');
  torsiData.forEach((d,i) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td ${td}>${d[0]}</td><td ${tdC}>${d[1]}</td><td ${tdC}>${d[2]}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${tdC}>${inpS}</td><td ${tdC}>${inpS}</td>${i===0?`<td rowspan="10" style="border:1px solid #555;padding:5px 8px;font-size:7.5pt;color:#555;text-align:center;vertical-align:middle;">BDF-QAD-001-006</td>`:''}`;
    torsiBody.appendChild(tr);
  });

  // Pengujian Mekanis
  const mekItems = ['Peralatan switching (Close-Open)','Mekanisme silih kunci','Uji kekencangan saklar (≤250Nm)'];
  const mekBody = document.getElementById('rc-mek-tbody');
  mekItems.forEach((item,i) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td ${td}>${item}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${tdC}>${inpS}</td><td ${tdC}>${inpS}</td>${i===0?`<td rowspan="3" style="border:1px solid #555;padding:5px 8px;font-size:7.5pt;color:#555;text-align:center;vertical-align:middle;">BDF-QAD-001-006</td>`:''}`;
    mekBody.appendChild(tr);
  });

  // Pengujian Elektrik
  const elekItems = [
    'Pengukuran tahanan kontak 100A','Pengujian ketahanan insulasi sirkit utama 5kV',
    'Pengujian ketahanan insulasi sirkit bantu 2kV','Pengujian ketahanan tegangan frekuensi daya 50kV',
    'Uji fungsi sirkit bantu/kontinuitas','Tes dielektrik sirkit bantu  1kv, 60s',
    'Uji fungsi VIPS (menyala pada 45% Un)','Uji fungsi peralatan pencegah  kondensasi/heater'
  ];
  const elekBody = document.getElementById('rc-elek-tbody');
  elekItems.forEach((item,i) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td ${td}>${item}</td><td ${td}>${inp}</td><td ${td}>${inp}</td><td ${tdC}>${inpS}</td><td ${tdC}>${inpS}</td>${i===0?`<td rowspan="8" style="border:1px solid #555;padding:5px 8px;font-size:7.5pt;color:#555;text-align:center;vertical-align:middle;">BDF-QAD-001-006<br>BDF-QAD-001-004<br>BDF-QAD-001-003<br>BDF-QAD-001-002</td>`:''}`;
    elekBody.appendChild(tr);
  });
}
function resetRC() {
  ['rc_type','rc_spesifikasi','rc_jo'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; });
  // reset inputs in RC sections
  document.querySelectorAll('#rc-aks-tbody input, #rc-torsi-tbody input, #rc-mek-tbody input, #rc-elek-tbody input').forEach(i=>i.value='');
  document.querySelectorAll('.rc-oqc, .rc-tgl, .rc-good, .rc-ng').forEach(i=>i.value='');
}

// ====== KONSTRUKSI ROW ======
function addKSRow() {
  if (!window.ksCount) window.ksCount = 0;
  window.ksCount++;
  const n = window.ksCount;
  const tr = document.createElement('tr');
  tr.className = 'no-col'; tr.id = 'ksr'+n;
  const inp = (cls,w) => `<input type="text" class="${cls}" style="width:${w||'100%'};border:none;padding:3px;font-family:Inter,sans-serif;font-size:12px;outline:none;text-align:center;">`;
  tr.innerHTML = `
    <td style="text-align:center;color:#999;border:1px solid #e0e0e0;padding:4px;">${n}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-opr')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-tgl')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-ns')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-a','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-b','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-c','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-d','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-e','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-f','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-g','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-h','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-i','55px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-jarak','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-plat','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-cat','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-kont','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-drag','60px')}</td>
    <td style="border:1px solid #e0e0e0;padding:2px;">${inp('ks-ket')}</td>
    <td class="del-col" style="border:1px solid #e0e0e0;"><button class="del-btn" onclick="this.closest('tr').remove()">×</button></td>`;
  document.getElementById('ks-tbody').appendChild(tr);
}
function collectKS() {
  const rows = [];
  document.querySelectorAll('#ks-tbody tr').forEach((tr,i) => {
    rows.push({
      no:i+1,
      operator: tr.querySelector('.ks-opr')?.value||'',
      tanggal: tr.querySelector('.ks-tgl')?.value||'',
      noseri: tr.querySelector('.ks-ns')?.value||'',
      a:tr.querySelector('.ks-a')?.value||'', b:tr.querySelector('.ks-b')?.value||'',
      c:tr.querySelector('.ks-c')?.value||'', d:tr.querySelector('.ks-d')?.value||'',
      e:tr.querySelector('.ks-e')?.value||'', f:tr.querySelector('.ks-f')?.value||'',
      g:tr.querySelector('.ks-g')?.value||'', h:tr.querySelector('.ks-h')?.value||'',
      i:tr.querySelector('.ks-i')?.value||'',
      jarak:tr.querySelector('.ks-jarak')?.value||'',
      ket_plat:tr.querySelector('.ks-plat')?.value||'',
      ket_cat:tr.querySelector('.ks-cat')?.value||'',
      kontinuitas:tr.querySelector('.ks-kont')?.value||'',
      drag:tr.querySelector('.ks-drag')?.value||'',
      ket:tr.querySelector('.ks-ket')?.value||'',
    });
  });
  return { formType:'konstruksi', no:v('ks_no'), operator:v('ks_operator'), tanggal:v('ks_tanggal'), noseri:v('ks_noseri'), catatan:v('ks_catatan'), rows, inspector:v('ks_inspector'), spv:v('ks_spv'), status:'' };
}
function resetKS() {
  ['ks_no','ks_operator','ks_noseri','ks_catatan','ks_inspector','ks_spv'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; });
  document.getElementById('ks_tanggal').valueAsDate = new Date();
  document.getElementById('ks-tbody').innerHTML='';
  window.ksCount=0;
  addKSRow(); addKSRow(); addKSRow();
}

// ====== UJI FUNGSI TABLE ======
const UF_ITEMS = {
  common: [
    { section: '1. Pemeriksaan Visual', desc: 'Kriteria: Fisik dalam keadaan baik dan sesuai dengan gambar kerja.' },
    { item: 'Kesesuaian layout' }, { item: 'Kelengkapan komponen' },
    { item: 'Kelengkapan marker' }, { item: 'Kesesuaian warna kabel' },
    { item: 'Kesesuaian ukuran kabel' }, { item: 'Kerapian wiring' },
    { section: '2. Uji Fungsi', desc: 'Kriteria: Koneksi sesuai gambar kerja dan setiap komponen berfungsi.' },
    { item: 'Kontinuiti semua kontak terminal' }, { item: 'Thermostart' },
    { item: 'Heater' }, { item: 'Relay' },
    { item: 'TPS (Temporary Power Supply)' }, { item: 'Voltmeter' },
    { item: 'MCB' }, { item: 'Selector switch' },
    { section: '3. Uji Dielektrik', desc: 'Kriteria: Tahan terhadap tegangan uji' },
    { item: '1kV, durasi 1 detik' }, { item: '2kV, durasi 1 menit' },
  ],
  LBS: [
    { section: '4. Uji Mekanik — Tipe LBS', desc: 'Kriteria: Sistem silih kunci berfungsi sesuai poin tes' },
    { item: 'Pintu depan dapat dibuka/ditutup jika LBS posisi pembumian' },
    { item: 'LBS dapat dibuka tutup hanya jika pintu depan tertutup' },
    { item: 'Kubikel dilengkapi padlock mekanis' },
    { section: '5. Uji Torsi LBS', desc: 'Kriteria: Nilai torsi ≤ 250 Nm' },
    { item: 'LBS (Load Break Switch)' }, { item: 'DS (Disconnecting Switch)' },
  ],
  TP: [
    { section: '4. Uji Mekanik — Tipe TP', desc: 'Kriteria: Sistem silih kunci berfungsi sesuai poin tes' },
    { item: 'Pintu depan dapat dibuka/ditutup jika LBS posisi pembumian, ES posisi tertutup' },
    { item: 'LBS dapat dibuka tutup hanya jika pintu depan tertutup' },
    { item: 'ES dapat dibuka tutup jika LBS pada posisi buka' },
    { section: '5. Uji Torsi TP', desc: 'Kriteria: Nilai torsi ≤ 250 Nm' },
    { item: 'LBS (Load Break Switch)' }, { item: 'ES (Earthing Switch)' },
  ],
  VT: [
    { section: '4. Uji Mekanik — Tipe VT', desc: 'Kriteria: Sistem silih kunci berfungsi sesuai poin tes' },
    { item: 'Pintu depan dapat dibuka/ditutup jika DS pada posisi pembumian' },
    { item: 'DS dapat dioperasikan hanya jika pintu depan tertutup' },
    { section: '5. Uji Torsi VT', desc: 'Kriteria: Nilai torsi ≤ 250 Nm' },
    { item: 'DS (Disconnecting Switch)' },
  ],
  CB: [
    { section: '4. Uji Mekanik — Tipe CB', desc: 'Kriteria: Sistem silih kunci berfungsi sesuai poin tes' },
    { item: 'Pintu depan dapat dibuka/ditutup jika DS posisi pembumian, ES tertutup dan sirkit bantu aktif' },
    { item: 'ES dapat ditutup hanya jika CB terbuka' },
    { item: 'CB dapat ditutup hanya jika ES terbuka dan DS tertutup' },
    { item: 'DS dapat dibuka tutup jika CB terbuka' },
    { section: '5. Uji Torsi CB', desc: 'Kriteria: Nilai torsi ≤ 250 Nm' },
    { item: 'DS (Disconnecting Switch)' }, { item: 'ES (Earthing Switch)' },
  ],
};
function buildUFTable() {
  const tipe = (document.getElementById('uf_lbs')?.checked?'LBS':document.getElementById('uf_tp')?.checked?'TP':document.getElementById('uf_vt')?.checked?'VT':document.getElementById('uf_cb')?.checked?'CB':'');
  const container = document.getElementById('uf-static-table');
  container.innerHTML = '';
  const tdS = `style="border:1px solid #555;padding:4px 6px;font-size:8.5pt;"`;
  const tdC = `style="border:1px solid #555;padding:4px 6px;text-align:center;font-size:8.5pt;"`;
  const secS = `style="border:1px solid #555;padding:4px 8px;font-weight:700;background:#eaf0f8;font-size:8.5pt;"`;
  const secDescS = `font-weight:400;font-size:7.5pt;color:#666;margin-top:2px;`;

  // Sections data
  const sections = [
    { no:1, mata:'Pemeriksaan Visual', desc:'Kriteria: Fisik dalam keadaan baik dan sesuai dengan gambar kerja.',
      items:['Kesesuain layout','Kelengkapan komponen','Kelengkapan marker','Kesesuaian warna kabel','Kesesuaian ukuran kabel','Kerapian wiring'] },
    { no:2, mata:'Uji Fungsi', desc:'Kriteria: Koneksi sesuai dengan gambar kerja dan setiap komponen dapat berfungsi dengan baik',
      items:['Kontinuiti semua kontak terminal','Thermostart','Heater','Relay','TPS (Temporary Power Supply)','Voltmeter','MCB','Selector switch'] },
    { no:3, mata:'Uji dieletrik', desc:'Kriteriria: Tahan terhadap tegangan uji',
      items:['1kV, durasi 1 detik','2kV, durasi 1 menit'] },
    { no:4, mata:'Uji mekanik', desc:'Kriteria: Sistem silih kunci dapat berfungsi dengan baik sesuai poin tes',
      subsections: [
        { label:'Tipe LBS', show:(!tipe||tipe==='LBS'), items:['Pintu depan dapat dibuka dan ditutup jika LBS pada posisi pembumian','LBS dpat dibuka tutup hanya jika pintu depan tertutup','Kubikel dilengkapi padlock mekanis untuk mencegah pengoperasian kubikel ketika PHBTM disisi yang lebih hilir sedang ada pekerjaan'] },
        { label:'Tipe TP',  show:(!tipe||tipe==='TP'),  items:['Pintu depan dapat dibuka dan ditutup jika LBS pada posisi pembumian, ES pada posisi tertutup','LBS dpat dibuka tutup hanya jika pintu depan tertutup','ES dpat dibuka tutup jika LBS pada posisi buka'] },
        { label:'Tipe VT',  show:(!tipe||tipe==='VT'),  items:['Pintu depan dapat dibuka dan ditutup jika DS pada posisi pembumian','DS dapat dioperasikan hanya jika pintu depan tertutup'] },
        { label:'Tipe CB',  show:(!tipe||tipe==='CB'),  items:['Pintu depan dapat dibuka dan ditutup jika DS pada posisi pembumian, ES pada posisi tertutup dan sirkit bantu aktif.','ES dapat ditutup hanya jika CB terbuka','CB dapat ditutup hanya jika ES terbuka dan DS tertutup','DS dapat dibuka tutup jika CB terbuka'] },
      ]
    },
    { no:5, mata:'Uji torsi operasi saklar', desc:'Kriteria: Nilai torsi operasi tutup buka tidak boleh lebih dari 250Nm',
      items:['LBS (Load Break Switch)','DS (Disconecting Switch)'] },
  ];

  sections.forEach(sec => {
    if (sec.subsections) {
      // Count visible items
      const visibleItems = sec.subsections.filter(s=>s.show).reduce((a,s)=>a+s.items.length+1,0);
      const totalRows = visibleItems + 1; // +1 for section header row
      // Header row
      const headerTr = document.createElement('tr');
      headerTr.innerHTML = `<td ${tdC} rowspan="${totalRows}" style="border:1px solid #555;padding:4px;text-align:center;vertical-align:middle;font-weight:700;">${sec.no}</td><td ${tdS} rowspan="${totalRows}" style="border:1px solid #555;padding:4px 6px;vertical-align:top;"><b>${sec.mata}</b><div style="${secDescS}">${sec.desc}</div></td><td colspan="3" ${secS}></td>`;
      container.appendChild(headerTr);
      sec.subsections.filter(s=>s.show).forEach(sub => {
        const subTr = document.createElement('tr');
        subTr.innerHTML = `<td colspan="3" ${secS}><b>${sub.label}</b></td>`;
        container.appendChild(subTr);
        sub.items.forEach(item => {
          const tr = document.createElement('tr');
          tr.innerHTML = `<td ${tdS}>${item}</td><td colspan="2" style="border:1px solid #555;padding:3px 4px;text-align:center;"><div class="ok-no-cell"><input type="hidden" class="uf-hasil-val" value=""><button class="okno-btn" style="padding:3px 10px;font-size:11px;" onclick="toggleOkNo(this,\'OK\')">OK</button><button class="okno-btn" style="padding:3px 10px;font-size:11px;" onclick="toggleOkNo(this,\'NO\')">NO</button></div></td>`;
          container.appendChild(tr);
        });
      });
    } else {
      const totalRows = sec.items.length + 1;
      const headerTr = document.createElement('tr');
      headerTr.innerHTML = `<td ${tdC} rowspan="${totalRows}" style="border:1px solid #555;padding:4px;text-align:center;vertical-align:middle;font-weight:700;">${sec.no}</td><td ${tdS} rowspan="${totalRows}" style="border:1px solid #555;padding:4px 6px;vertical-align:top;"><b>${sec.mata}</b><div style="${secDescS}">${sec.desc}</div></td><td colspan="3" ${secS}></td>`;
      container.appendChild(headerTr);
      sec.items.forEach(item => {
        const tr = document.createElement('tr');
        tr.innerHTML = `<td ${tdS}>${item}</td><td colspan="2" style="border:1px solid #555;padding:3px 4px;text-align:center;"><div class="ok-no-cell"><input type="hidden" class="uf-hasil-val" value=""><button class="okno-btn" style="padding:3px 10px;font-size:11px;" onclick="toggleOkNo(this,\'OK\')">OK</button><button class="okno-btn" style="padding:3px 10px;font-size:11px;" onclick="toggleOkNo(this,\'NO\')">NO</button></div></td><td ${tdS}></td>`;
        container.appendChild(tr);
      });
    }
  });
}
function resetFD() { document.getElementById('fd-tbody').innerHTML=''; fdCount=0; addFDRow(); addFDRow(); addFDRow(); addFDRow(); addFDRow(); }
function resetIR() { document.getElementById('ir-tbody').innerHTML=''; irCount=0; addIRRow(); addIRRow(); addIRRow(); addIRRow(); addIRRow(); }
function resetTK() { document.getElementById('tk-tbody').innerHTML=''; tkCount=0; addTKRow(); addTKRow(); addTKRow(); addTKRow(); addTKRow(); }
function resetUF() { ['uf_jo','uf_operator'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; }); ['uf_lbs','uf_tp','uf_vt','uf_cb'].forEach(id=>{ const el=document.getElementById(id); if(el) el.checked=false; }); const td=document.getElementById('uf_tanggal'); if(td) td.valueAsDate=new Date(); buildUFTable(); }

// ====== RECORDS ======
function renderRecords() {
  const q = (document.getElementById('search-q')||{}).value?.toLowerCase()||'';
  const ft = (document.getElementById('filter-type')||{}).value||'';
  const st = (document.getElementById('filter-status')||{}).value||'';
  const filtered = records.filter(r=>{
    const mq = !q || JSON.stringify(r).toLowerCase().includes(q);
    const mft = !ft || r.formType===ft;
    const ms = !st || r.status===st;
    return mq && mft && ms;
  });
  const tbody = document.getElementById('rec-tbody');
  const empty = document.getElementById('rec-empty');
  if (!filtered.length) { tbody.innerHTML=''; empty.style.display='block'; return; }
  empty.style.display='none';
  tbody.innerHTML = filtered.map(r => {
    const meta = FORM_META[r.formType]||{label:'—',code:'—'};
    const tgl = r.tgl_inspeksi||r.tanggal||r.tgl||'—';
    let ident = r.spesifikasi||r.noseri||r.jo||r.type||'—';
    const op = r.operator||r.inspector||'—';
    const badge = r.status==='DITERIMA'?'s-ok':r.status==='DITOLAK'?'s-no':'s-pend';
    return `<tr onclick="viewRecord('${r.id}')">
      <td>${tgl}</td>
      <td><span class="type-badge">${meta.code}</span><br><span style="font-size:12px;color:#555;">${meta.label}</span></td>
      <td style="font-weight:600;">${ident}</td>
      <td style="color:#555;">${op}</td>
      <td><span class="status-badge ${badge}">${r.status||'PENDING'}</span></td>
      <td class="rec-actions" onclick="event.stopPropagation()">
        <button class="del-btn" onclick="deleteRecord('${r.id}')">🗑️</button>
        <button class="edit-btn" onclick="printGenericById('${r.id}')">🖨️</button>
        <button style="background:transparent;border:none;font-size:14px;cursor:pointer;padding:5px 7px;border-radius:6px;color:var(--green);transition:all .14s;" title="Kirim ke Email" onclick="sendEmail(records.find(x=>x.id==='${r.id}'))">📧</button>
      </td>
    </tr>`;
  }).join('');
}

function viewRecord(id) {
  const r = records.find(x=>x.id===id);
  if (!r) return;
  // Just open the form type and show data (simplified view for now)
  toast('ℹ️ Buka form untuk edit: ' + (FORM_META[r.formType]||{}).label, '');
}

function deleteRecord(id) {
  if (!confirm('Hapus record ini?')) return;
  records = records.filter(r=>r.id!==id);
  saveRecords();
  renderRecords(); renderStats();
  toast('🗑️ Record dihapus', 'ok');
}

function renderStats() {
  const now = new Date();
  document.getElementById('st-total').textContent = records.length;
  document.getElementById('st-ok').textContent = records.filter(r=>r.status==='DITERIMA').length;
  document.getElementById('st-no').textContent = records.filter(r=>r.status==='DITOLAK').length;
  document.getElementById('st-month').textContent = records.filter(r=>{
    const tgl = r.tgl_inspeksi||r.tanggal;
    if (!tgl) return false;
    const d = new Date(tgl); return d.getMonth()===now.getMonth()&&d.getFullYear()===now.getFullYear();
  }).length;
}

// ====== EXPORT CSV ======
function exportCSV() {
  if (!records.length) { toast('Belum ada data','err'); return; }
  const h = ['ID','Form Type','Form Code','Tanggal','Identifikasi','Operator','Status'];
  const rows = records.map(r => {
    const meta = FORM_META[r.formType]||{};
    return [r.id, r.formType, meta.code||'', r.tgl_inspeksi||r.tanggal||'', r.spesifikasi||r.noseri||r.jo||'', r.operator||r.inspector||'', r.status||''];
  });
  const csv = [h,...rows].map(r=>r.map(v=>`"${v||''}"`).join(',')).join('\n');
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([csv],{type:'text/csv'}));
  a.download = 'quality-form-'+new Date().toISOString().slice(0,10)+'.csv';
  a.click();
}

// ====== PRINT ======
function printForm() {
  const r = collect();
  r.id = editId||'preview';
  const area = document.getElementById('print-area');
  area.innerHTML = buildPrintHTML(r);
  area.style.display='block';
  setTimeout(()=>{ window.print(); setTimeout(()=>{ area.style.display='none'; },500); },300);
}
function printGeneric(type) {
  const collectMap = { frekuensi:collectFD, isolasi:collectIR, roadcard:collectRC, kontak:collectTK, konstruksi:collectKS, ujifungsi:collectUF };
  const r = collectMap[type] ? collectMap[type]() : {};
  const area = document.getElementById('print-area');
  area.innerHTML = buildGenericPrintHTML(r);
  area.style.display='block';
  setTimeout(()=>{ window.print(); setTimeout(()=>{ area.style.display='none'; },500); },300);
}
function printGenericById(id) {
  const r = records.find(x=>x.id===id);
  if (!r) return;
  const area = document.getElementById('print-area');
  if (r.formType==='incoming') area.innerHTML = buildPrintHTML(r);
  else area.innerHTML = buildGenericPrintHTML(r);
  area.style.display='block';
  setTimeout(()=>{ window.print(); setTimeout(()=>{ area.style.display='none'; },500); },300);
}

// ============================================================
// SHARED PRINT HEADER (logo + title + form info bar)
// ============================================================
// ═══════════════════════════════════════════════════════════
// PRINT HELPERS
// ═══════════════════════════════════════════════════════════

/** Shared document header (logo + title bar + meta row) */
function printHeader(title, code, purpose) {
  return `
  <div class="ph">
    <div class="ph-logo"><img src="${LOGO_SRC}" alt="BD"></div>
    <div class="ph-body">
      <span class="ph-title">QUALITY FORM / FORMULIR MUTU — ${title}</span>
      <div class="ph-row">
        <div class="ph-cell" style="width:38%;"><b>Purpose :</b> ${purpose}</div>
        <div class="ph-cell"><b>Issue Date :</b> 2025-03-01</div>
        <div class="ph-cell"><b>Version :</b> 00 &nbsp;|&nbsp; <b>Rev :</b> 00</div>
        <div class="ph-cell"><b>Page :</b> 1 of 1</div>
        <div class="ph-code">${code}</div>
      </div>
    </div>
  </div>`;
}

/** One info-bar cell */
function piCell(label, value, width) {
  return `<div class="pi-c" ${width ? `style="width:${width}"` : ''}><b>${label} :</b> ${value||'—'}</div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-MCD-001-001  Incoming Form
// ─────────────────────────────────────────────────────────────
function buildPrintHTML(r) {
  const tgl = r.tgl_inspeksi
    ? new Date(r.tgl_inspeksi+'T00:00:00').toLocaleDateString('id-ID',{day:'2-digit',month:'long',year:'numeric'})
    : '—';
  const statusLabel = r.status==='DITERIMA' ? 'DITERIMA' : r.status==='DITOLAK' ? 'DITOLAK' : '—';
  const statusClass = r.status==='DITERIMA' ? 'ok' : r.status==='DITOLAK' ? 'no' : 'nd';

  const vizRows = (r.visual||[]).map((v,i)=>`
    <tr>
      <td class="c" style="width:30px;">${i+1}</td>
      <td>${v.item||''}</td>
      <td class="c" style="width:80px;">${v.ok||''}</td>
      <td class="c" style="width:80px;">${v.no||''}</td>
    </tr>`).join('');
  const vizPad = Math.max(0, 5-(r.visual||[]).length);
  const vizEmpty = Array.from({length:vizPad}).map(()=>`<tr><td style="height:20px;"></td><td></td><td></td><td></td></tr>`).join('');

  const measRows = (r.measurement||[]).map((m,i)=>`
    <tr>
      <td class="c" style="width:28px;">${i+1}</td>
      ${['a','b','c','d','e','f'].map(l=>`<td class="c">${m[l]==='OK'?'✓':m[l]==='NO'?'✗':''}</td>`).join('')}
      <td class="c" style="font-weight:700;">${m.hasil||''}</td>
    </tr>`).join('');
  const measPad = Math.max(0, 5-(r.measurement||[]).length);
  const measEmpty = Array.from({length:measPad}).map(()=>`<tr><td style="height:20px;"></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>`).join('');

  return `<div class="pv">
    ${printHeader('Incoming Form','BDF-MCD-001-001','Form pemeriksaan incoming material')}

    <div class="pi">
      ${piCell('Spesifikasi', r.spesifikasi, '30%')}
      ${piCell('Kode Material', r.kode_material, '20%')}
      ${piCell('Tgl Inspeksi', tgl, '25%')}
      ${piCell('AQL', r.aql)}
    </div>
    <div class="pi">
      ${piCell('Supplier', r.supplier, '30%')}
      ${piCell('No. PO', r.no_po, '20%')}
      ${piCell('Jumlah Datang', r.jml_datang)}
      ${piCell('Jumlah Sample', r.jml_sample)}
    </div>

    <table style="width:100%;border-collapse:collapse;margin-bottom:6px;">
    <tr>
    <td style="width:60%;vertical-align:top;padding-right:6px;">
      <div style="font-weight:700;font-size:9pt;background:#0f2744;color:#fff;padding:5px 10px;margin-bottom:0;">CEK VISUAL</div>
      <table class="pt" style="width:100%">
        <thead><tr>
          <th style="width:28px;">No</th>
          <th style="text-align:left;">Item yang Diperiksa</th>
          <th style="width:78px;">Jml OK</th>
          <th style="width:78px;">Jml NO</th>
        </tr></thead>
        <tbody>${vizRows}${vizEmpty}</tbody>
      </table>
    </td>
    <td style="vertical-align:top;padding-left:6px;">
      <div style="font-weight:700;font-size:9pt;background:#0f2744;color:#fff;padding:5px 10px;margin-bottom:0;">CEK PENGUKURAN</div>
      <table class="pt" style="width:100%">
        <thead><tr>
          <th style="width:24px;">No</th>
          <th>A</th><th>B</th><th>C</th><th>D</th><th>E</th><th>F</th>
          <th style="width:56px;">Hasil</th>
        </tr></thead>
        <tbody>${measRows}${measEmpty}</tbody>
      </table>
      <div style="margin-top:5px;font-size:7.5pt;font-weight:700;color:#0f2744;margin-bottom:3px;">Keterangan Pengukuran :</div>
      <table class="pt" style="font-size:7.5pt;">
        <tr><td class="c" style="width:20px;background:#d6e6f7;font-weight:700;">A</td><td>${r.ket_a||''}</td>
            <td class="c" style="width:20px;background:#d6e6f7;font-weight:700;">D</td><td>${r.ket_d||''}</td></tr>
        <tr><td class="c" style="background:#d6e6f7;font-weight:700;">B</td><td>${r.ket_b||''}</td>
            <td class="c" style="background:#d6e6f7;font-weight:700;">E</td><td>${r.ket_e||''}</td></tr>
        <tr><td class="c" style="background:#d6e6f7;font-weight:700;">C</td><td>${r.ket_c||''}</td>
            <td class="c" style="background:#d6e6f7;font-weight:700;">F</td><td>${r.ket_f||''}</td></tr>
      </table>
    </td>
    </tr>
    </table>

    <table style="width:100%;border-collapse:collapse;border:1px solid #bbb;">
    <tr>
      <td style="width:55%;border-right:1px solid #bbb;padding:7px 10px;vertical-align:top;">
        <div style="font-weight:700;font-size:8pt;margin-bottom:4px;">Catatan :</div>
        <div style="font-size:8pt;min-height:36px;white-space:pre-wrap;">${r.catatan||''}</div>
      </td>
      <td style="vertical-align:top;padding:0;">
        <div style="padding:6px 10px;border-bottom:1px solid #bbb;">
          <span style="font-weight:700;font-size:8pt;">Status Lot : </span>
          <span class="pstat ${statusClass}">${statusLabel}</span>
        </div>
        <div style="padding:5px 10px;border-bottom:1px solid #bbb;font-size:8pt;">
          <b>No. NCR :</b> ${r.no_ncr||''}
        </div>
        <table style="width:100%;border-collapse:collapse;">
        <tr>
          <td style="text-align:center;padding:6px 8px;border-right:1px solid #bbb;width:50%;">
            <div style="font-weight:700;font-size:8pt;margin-bottom:2px;">Melaporkan</div>
            <div style="height:40px;"></div>
            <div style="border-top:1px solid #888;padding-top:3px;">
              <div style="font-weight:700;font-size:8pt;">${r.inspector||''}</div>
              <div style="font-size:7.5pt;color:#666;">Inspector</div>
            </div>
          </td>
          <td style="text-align:center;padding:6px 8px;">
            <div style="font-weight:700;font-size:8pt;margin-bottom:2px;">Mengetahui</div>
            <div style="height:40px;"></div>
            <div style="border-top:1px solid #888;padding-top:3px;">
              <div style="font-weight:700;font-size:8pt;">${r.spv||''}</div>
              <div style="font-size:7.5pt;color:#666;">Spv Inspector</div>
            </div>
          </td>
        </tr>
        </table>
      </td>
    </tr>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-001  Frekuensi Daya
// ─────────────────────────────────────────────────────────────
function buildPrintFrekuensi(r) {
  const TH = (t,rs,cs,extra) =>
    `<th ${rs?`rowspan="${rs}"`:''}${cs?` colspan="${cs}"`:''}${extra||''}>${t}</th>`;
  const VRT = (t,rs) => TH(t,rs,0,'style="writing-mode:vertical-rl;font-size:6.5pt;padding:4px 2px;"');
  const rows = Array.from({length:12}).map((_,i)=>{
    const d=(r.rows||[])[i]||{};
    const c=(v)=>`<td class="c">${v||''}</td>`;
    return `<tr>
      ${c(d.no||i+1)}${c(d.operator)}${c(d.tanggal)}${c(d.noseri)}
      ${c(d.vl1a)}${c(d.vl1b)}${c(d.vl2a)}${c(d.vl2b)}${c(d.vl3a)}${c(d.vl3b)}
      ${c(d.t1l1)}${c(d.t1l2)}${c(d.t1l3)}
      ${c(d.t2l1)}${c(d.t2l2)}${c(d.t2l3)}
      ${c(d.t3l1)}${c(d.t3l2)}${c(d.t3l3)}
      ${c(d.arus1)}
      ${c(d.ss2)}${c(d.ss3)}${c(d.ssf)}
      ${c(d.arus2)}
      ${c(d.tb1)}${c(d.tb2)}${c(d.tb3)}
      ${c(d.lulus)}${c(d.gagal)}
      <td style="text-align:left;padding:2px 4px;">${d.ket||''}</td>
    </tr>`;
  }).join('');

  return `<div class="pv">
    ${printHeader('Pengukuran Ketahanan Frekuensi Daya','BDF-QAD-001-001',
      'Pencatatan hasil pengetesan ketahanan frekuensi daya kubikel TM6')}
    <table class="pt" style="table-layout:auto;width:100%;font-size:7pt;">
      <thead>
        <tr>
          ${TH('No',4)} ${TH('Operator',4)} ${TH('Tanggal',4)} ${TH('No Seri / JO',4)}
          ${TH('VPIS (Voltage Presence Indicating System)',0,6)}
          ${TH('Posisi Saklar TERTUTUP',0,14)}
          ${TH('Posisi Saklar TERBUKA',0,3)}
          ${TH('Hasil Uji',0,2)}
          ${TH('Ket',4)}
        </tr>
        <tr>
          ${TH('L1',0,2)} ${TH('L2',0,2)} ${TH('L3',0,2)}
          ${TH('S1(L1)<br>F+S1(L2,L3)',0,3)}
          ${TH('S1(L2)<br>F+S1(L1,L3)',0,3)}
          ${TH('S1(L3)<br>F+S1(L1,L2)',0,3)}
          ${VRT('Arus bocor (mA)',2)}
          ${TH('S1+S2+F',0,3)}
          ${VRT('Arus bocor (mA)',2)}
          ${TH('S1+S2+F',0,3)}
          ${TH('\u221a Lulus',2)} ${TH('X Gagal',2)}
        </tr>
        <tr>
          ${TH('10%')} ${TH('45%')} ${TH('10%')} ${TH('45%')} ${TH('10%')} ${TH('45%')}
          ${TH('L1')} ${TH('L2')} ${TH('L3')}
          ${TH('L1')} ${TH('L2')} ${TH('L3')}
          ${TH('L1')} ${TH('L2')} ${TH('L3')}
          ${TH('L2')} ${TH('L3')} ${TH('S1+F')}
          ${TH('S1+F')} ${TH('S2+F')} ${VRT('Arus bocor (mA)')}
        </tr>
        <tr>
          ${TH('Tdk nyala<br>10% Un')} ${TH('Nyala<br>45% Un')}
          ${TH('10%')} ${TH('45%')} ${TH('10%')} ${TH('45%')} ${TH('10%')} ${TH('45%')}
          ${TH('')}${TH('')}${TH('')}${TH('')}${TH('')}${TH('')}
          ${TH('')}${TH('')}${TH('')}${TH('')}${TH('')}${TH('')}
          ${TH('')}${TH('')}${TH('')}
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-002  Tahanan Isolasi
// ─────────────────────────────────────────────────────────────
function buildPrintIsolasi(r) {
  const rows = Array.from({length:14}).map((_,i)=>{
    const d=(r.rows||[])[i]||{};
    const c=(v)=>`<td class="c">${v||''}</td>`;
    return `<tr>
      ${c(d.no||i+1)}${c(d.operator)}${c(d.tanggal)}${c(d.tipe)}${c(d.noseri)}
      ${c(d.l1g)}${c(d.l2g)}${c(d.l3g)}${c(d.l1l2)}${c(d.l1l3)}${c(d.l2l3)}
      <td style="text-align:left;padding:2px 5px;">${d.ket||''}</td>
    </tr>`;
  }).join('');

  return `<div class="pv">
    ${printHeader('Pengujian Ketahanan Insulasi','BDF-QAD-001-002',
      'Pencatatan hasil pengujian nilai tahanan insulasi PHBTM')}
    <table class="pt" style="margin-top:8px;">
      <thead>
        <tr>
          <th rowspan="2" style="width:30px;">No</th>
          <th rowspan="2">Operator</th>
          <th rowspan="2">Tanggal Tes</th>
          <th rowspan="2">Tipe</th>
          <th rowspan="2">No Seri / JO</th>
          <th colspan="6">Titik Pengujian (MΩ)</th>
          <th rowspan="2">Keterangan</th>
        </tr>
        <tr>
          <th>L1-G</th><th>L2-G</th><th>L3-G</th>
          <th>L1-L2</th><th>L1-L3</th><th>L2-L3</th>
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-003  Road Card PHBTM
// ─────────────────────────────────────────────────────────────
function buildPrintRoadcard(r) {
  const sHdr = (label, cols, ref) =>
    `<tr class="sh-dk"><td colspan="${cols}"><b>${label}</b></td></tr>` +
    `<tr class="sh-lt"><td style="width:36%;">Item</td>
       <td style="width:13%;text-align:center;">Operator QC</td>
       <td style="width:10%;text-align:center;">Tanggal</td>
       ${ref ? `<td style="width:9%;text-align:center;">Good</td><td style="width:9%;text-align:center;">NG</td><td style="font-size:7pt;color:#555;">${ref}</td>` :
               `<td style="width:9%;text-align:center;">Good</td><td style="width:9%;text-align:center;">NG</td><td></td>`}
     </tr>`;
  const dataRow = (item) =>
    `<tr><td style="padding:4px 6px;">${item}</td>
      <td class="c"></td><td class="c"></td><td class="c"></td><td class="c"></td><td></td>
    </tr>`;

  const aksHdr = (label,cols,ref)=>
    `<tr class="sh-dk"><td colspan="${cols}"><b>${label}</b></td></tr>` +
    `<tr class="sh-lt">
       <td style="width:30%;">Item</td>
       <td style="width:11%;text-align:center;">Op. Produksi</td>
       <td style="width:9%;text-align:center;">Tgl</td>
       <td style="width:11%;text-align:center;">Operator QC</td>
       <td style="width:9%;text-align:center;">Tgl</td>
       <td style="width:9%;text-align:center;">Good</td>
       <td style="width:9%;text-align:center;">NG</td>
       <td style="font-size:7pt;color:#555;">${ref||''}</td>
     </tr>`;
  const aksRow = (item) =>
    `<tr><td style="padding:4px 6px;">${item}</td>
      <td class="c"></td><td class="c"></td><td class="c"></td>
      <td class="c"></td><td class="c"></td><td class="c"></td><td></td>
    </tr>`;

  const torsiHdr =
    `<tr class="sh-dk"><td colspan="8"><b>Pengujian Torsi</b></td></tr>` +
    `<tr class="sh-lt">
       <td>Item</td>
       <td style="text-align:center;">Ukuran Baut</td>
       <td style="text-align:center;">Torsi (Nm)</td>
       <td style="text-align:center;">Operator QC</td>
       <td style="text-align:center;">Tgl</td>
       <td style="text-align:center;">Good</td>
       <td style="text-align:center;">NG</td>
       <td style="font-size:7pt;color:#555;">Ref</td>
     </tr>`;
  const torsiItems = [
    ['Sekunder CT/VT','6×12','8'],['Baut standar','6×16','8'],['Connector fuse','8×16','15'],
    ['Isolator earthing CB','8×20','15'],['Earth interuptor/isolator/CB','8×25','28'],
    ['Deflector upper DS','10×25','35'],['Cu bar — isolator CB','10×35','50'],
    ['Pole isolator','10×40','20'],['Primer CT','12×30','30'],['Extended busbar','Mur 12','30']
  ];
  const torsiRows = torsiItems.map(d=>
    `<tr><td style="padding:4px 6px;">${d[0]}</td>
      <td class="c">${d[1]}</td><td class="c">${d[2]}</td>
      <td class="c"></td><td class="c"></td><td class="c"></td><td class="c"></td>
      <td style="font-size:7pt;color:#555;">BDF-QAD-001-006</td>
    </tr>`).join('');

  return `<div class="pv">
    ${printHeader('Road Card PHBTM','BDF-QAD-001-003',
      'Monitoring proses Panel Hubung Bagi Tegangan Menengah (PHBTM) TM6')}
    <div class="pi">
      ${piCell('Type', r.type, '33%')}
      ${piCell('No Seri / JO', r.jo, '33%')}
      ${piCell('Spesifikasi', r.spesifikasi)}
    </div>
    <table class="pt" style="margin-top:5px;width:100%;">
      ${sHdr('PEMERIKSAAN KONSTRUKSI', 6, 'BDF-QAD-001-005')}
      ${['Dimensi','Ketebalan pelat rangka & penutup','Ketebalan cat (min 80 mikron)',
         'Jarak udara ≥ 220 mm','Kontinuitas selungkup 30A DC'].map(dataRow).join('')}

      ${aksHdr('KELENGKAPAN AKSESORIS', 8, 'BDF-PRO-001-002 / BDF-QAD-001-005')}
      ${['Pencegah kondensasi / heater','Pengaman lebur / Fuse','Busbar fasa',
         'Busbar grounding','Transformator arus (CT)','Transformator tegangan (VT)',
         'Voltmeter','Relay','Temporary Power Supply (TPS)'].map(aksRow).join('')}

      ${torsiHdr}${torsiRows}

      ${sHdr('PENGUJIAN MEKANIS', 6, 'BDF-QAD-001-006')}
      ${['Peralatan switching (Close–Open)','Mekanisme silih kunci',
         'Uji kekencangan saklar (≤ 250 Nm)'].map(dataRow).join('')}

      ${sHdr('PENGUJIAN ELEKTRIK & DIELEKTRIK', 6,
             'BDF-QAD-001-006 / BDF-QAD-001-004 / BDF-QAD-001-003 / BDF-QAD-001-002')}
      ${['Pengukuran tahanan kontak 100A',
         'Pengujian ketahanan insulasi sirkit utama 5kV',
         'Pengujian ketahanan insulasi sirkit bantu 2kV',
         'Pengujian ketahanan tegangan frekuensi daya 50kV',
         'Uji fungsi sirkit bantu / kontinuitas',
         'Tes dielektrik sirkit bantu 1kV, 60s',
         'Uji fungsi VIPS (menyala pada 45% Un)',
         'Uji fungsi peralatan pencegah kondensasi / heater'].map(dataRow).join('')}
    </table>
    <p style="margin-top:4px;font-size:7.5pt;font-style:italic;color:#555;">
      * Kosongkan kolom yang tidak diperlukan / tidak dilakukan pengujian.
    </p>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-004  Tahanan Kontak
// ─────────────────────────────────────────────────────────────
function buildPrintKontak(r) {
  const rows = Array.from({length:12}).map((_,i)=>{
    const d=(r.rows||[])[i]||{};
    const c=(v)=>`<td class="c">${v||''}</td>`;
    const chk=(v)=>`<td class="c">${v?'☑':'☐'}</td>`;
    return `<tr>
      ${c(d.no||i+1)}${c(d.tanggal)}${c(d.noseri)}
      ${chk(d.cb)}${chk(d.vt)}${chk(d.tp)}${chk(d.lbs)}
      ${c(d.t1l1)}${c(d.t1l2)}${c(d.t1l3)}
      ${c(d.t2l1)}${c(d.t2l2)}${c(d.t2l3)}
      ${c(d.t3l1)}${c(d.t3l2)}${c(d.t3l3)}
      ${c(d.t4l1)}${c(d.t4l2)}${c(d.t4l3)}
      <td style="text-align:left;padding:2px 5px;">${d.ket||''}</td>
    </tr>`;
  }).join('');

  return `<div class="pv">
    ${printHeader('Pengukuran Tahanan Kontak','BDF-QAD-001-004',
      'Pencatatan hasil pengukuran tahanan kontak kubikel TM6')}
    <table class="pt" style="margin-top:8px;table-layout:fixed;width:100%;">
      <thead>
        <tr>
          <th rowspan="4" style="width:28px;">No</th>
          <th rowspan="4">Tgl / Operator</th>
          <th rowspan="4">No Seri / JO</th>
          <th colspan="4">Tipe</th>
          <th colspan="12">Titik Ukur (μΩ)</th>
          <th rowspan="4">Ket</th>
        </tr>
        <tr>
          <th rowspan="3">CB</th><th rowspan="3">VT</th>
          <th rowspan="3">TP</th><th rowspan="3">LBS</th>
          <th colspan="3">1 Total (A1–A5)<br>2 Total (A1–A3)</th>
          <th colspan="3">1 DS (A1–A2)<br>2 LBS (A2–A3)</th>
          <th colspan="3">1 CB (A2–A3)<br>2 FUSE 63A</th>
          <th colspan="3">1 CT (A3–A4)<br>2 —</th>
        </tr>
        <tr>
          <th colspan="3">L1 / L2 / L3</th>
          <th colspan="3">L1 / L2 / L3</th>
          <th colspan="3">L1 / L2 / L3</th>
          <th colspan="3">L1 / L2 / L3</th>
        </tr>
        <tr>
          <th>L1</th><th>L2</th><th>L3</th>
          <th>L1</th><th>L2</th><th>L3</th>
          <th>L1</th><th>L2</th><th>L3</th>
          <th>L1</th><th>L2</th><th>L3</th>
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-005  Pemeriksaan Konstruksi
// ─────────────────────────────────────────────────────────────
function buildPrintKonstruksi(r) {
  const rows = Array.from({length:12}).map((_,i)=>{
    const d=(r.rows||[])[i]||{};
    const c=(v)=>`<td class="c">${v||''}</td>`;
    return `<tr>
      ${c(d.no||i+1)}${c(d.operator)}${c(d.tanggal)}${c(d.noseri)}
      ${c(d.a)}${c(d.b)}${c(d.c)}${c(d.d)}${c(d.e)}${c(d.f)}${c(d.g)}${c(d.h)}${c(d.i)}
      ${c(d.jarak)}${c(d.ket_plat)}${c(d.ket_cat)}${c(d.kontinuitas)}${c(d.drag)}
      <td style="text-align:left;padding:2px 5px;">${d.ket||''}</td>
    </tr>`;
  }).join('');

  const STD = (v)=>`<th style="writing-mode:vertical-rl;font-size:7pt;padding:6px 3px;">${v}</th>`;

  return `<div class="pv">
    ${printHeader('Pemeriksaan Konstruksi','BDF-QAD-001-005',
      'Pencatatan hasil pemeriksaan konstruksi kubikel TM6')}
    <table class="pt" style="margin-top:8px;table-layout:fixed;width:100%;">
      <thead>
        <tr>
          <th rowspan="3" style="width:28px;">No</th>
          <th rowspan="3">Operator</th>
          <th rowspan="3">Tanggal</th>
          <th rowspan="3">No Seri / JO</th>
          <th colspan="9">Persyaratan Standar (mm)</th>
          ${STD('Jarak udara ≥220mm')}${STD('Tebal pelat ≥2mm')}${STD('Tebal cat ≥80μm')}
          ${STD('Kontinuitas TNHC')}${STD('Drag Volt ≥30')}
          <th rowspan="3">Ket</th>
        </tr>
        <tr>
          <th>A</th><th>B</th><th>C</th><th>D</th><th>E</th>
          <th>F</th><th>G</th><th>H</th><th>I</th>
          <th rowspan="2" style="font-size:7pt;">1–2mm</th>
          <th colspan="4" rowspan="2"></th>
        </tr>
        <tr>
          <th style="font-size:7pt;">500/<br>TS-10005</th>
          <th>480</th><th>1900</th><th>460</th><th>390</th>
          <th>407</th><th>310</th><th>1875</th><th>950</th>
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// BDF-QAD-001-006  Uji Fungsi & Kesesuaian
// ─────────────────────────────────────────────────────────────
function buildPrintUjiFungsi(r) {
  const tipe = r.tipe||'';
  const tipes = ['LBS','TP','VT','CB'];
  const tipeBoxes = tipes.map(t=>`<span style="margin-right:10px;">${t===tipe?'☑':'☐'} ${t}</span>`).join('');

  const ITEMS = [
    { no:1, mata:'Pemeriksaan Visual',
      desc:'Fisik dalam keadaan baik & sesuai gambar kerja',
      rows:['Kesesuaian layout','Kelengkapan komponen','Kelengkapan marker',
            'Kesesuaian warna kabel','Kesesuaian ukuran kabel','Kerapian wiring'] },
    { no:2, mata:'Uji Fungsi',
      desc:'Koneksi sesuai gambar kerja, setiap komponen berfungsi baik',
      rows:['Kontinuiti semua kontak terminal','Thermostart','Heater','Relay',
            'TPS (Temporary Power Supply)','Voltmeter','MCB','Selector switch'] },
    { no:3, mata:'Uji Dielektrik',
      desc:'Tahan terhadap tegangan uji',
      rows:['1kV, durasi 1 detik','2kV, durasi 1 menit'] },
    { no:4, mata:'Uji Mekanik',
      desc:'Sistem silih kunci berfungsi sesuai poin tes',
      groups:[
        { sub:'Tipe LBS', rows: tipe==='LBS'||!tipe ? [
            'Pintu depan dapat dibuka & ditutup jika LBS pada posisi pembumian',
            'LBS dapat dibuka/tutup hanya jika pintu depan tertutup',
            'Kubikel dilengkapi padlock mekanis'] : []},
        { sub:'Tipe TP', rows: tipe==='TP'||!tipe ? [
            'Pintu dapat dibuka/tutup jika LBS posisi pembumian & ES tertutup',
            'LBS dapat dibuka/tutup hanya jika pintu depan tertutup',
            'ES dapat dibuka/tutup jika LBS posisi buka'] : []},
        { sub:'Tipe VT', rows: tipe==='VT'||!tipe ? [
            'Pintu dapat dibuka/tutup jika DS posisi pembumian',
            'DS dapat dioperasikan hanya jika pintu depan tertutup'] : []},
        { sub:'Tipe CB', rows: tipe==='CB'||!tipe ? [
            'Pintu dapat dibuka/tutup jika DS posisi pembumian, ES tertutup & sirkit bantu aktif',
            'ES dapat ditutup hanya jika CB terbuka',
            'CB dapat ditutup hanya jika ES terbuka & DS tertutup',
            'DS dapat dibuka/tutup jika CB terbuka'] : []},
      ]
    },
    { no:5, mata:'Uji Torsi Operasi Saklar',
      desc:'Torsi operasi tutup/buka ≤ 250Nm',
      rows:['LBS (Load Break Switch)','DS (Disconnecting Switch)'] },
  ];

  let tbody = '';
  ITEMS.forEach(sec => {
    if (sec.groups) {
      const total = sec.groups.reduce((s,g)=>s+(g.rows.length>0?g.rows.length+1:0),0);
      if (total===0) return;
      tbody += `<tr>
        <td class="c" rowspan="${total+1}" style="vertical-align:middle;font-weight:700;background:#f4f8fc;">${sec.no}</td>
        <td rowspan="${total+1}" style="vertical-align:top;padding:4px 6px;background:#f4f8fc;">
          <b>${sec.mata}</b><br><span style="font-size:7.5pt;color:#555;">${sec.desc}</span>
        </td>
        <td colspan="3" style="background:#f4f8fc;"></td></tr>`;
      sec.groups.forEach(g=>{
        if (!g.rows.length) return;
        tbody += `<tr class="sh-lt"><td colspan="3"><b>${g.sub}</b></td></tr>`;
        g.rows.forEach(row=>{
          tbody += `<tr><td style="padding:3px 8px;">${row}</td><td class="c"></td><td class="c"></td></tr>`;
        });
      });
    } else {
      tbody += `<tr>
        <td class="c" rowspan="${sec.rows.length+1}" style="vertical-align:middle;font-weight:700;background:#f4f8fc;">${sec.no}</td>
        <td rowspan="${sec.rows.length+1}" style="vertical-align:top;padding:4px 6px;background:#f4f8fc;">
          <b>${sec.mata}</b><br><span style="font-size:7.5pt;color:#555;">${sec.desc}</span>
        </td>
        <td colspan="3" style="background:#f4f8fc;"></td></tr>`;
      sec.rows.forEach(row=>{
        tbody += `<tr><td style="padding:3px 8px;">${row}</td><td class="c"></td><td class="c"></td></tr>`;
      });
    }
  });

  return `<div class="pv">
    ${printHeader('Uji Fungsi dan Kesesuaian','BDF-QAD-001-006',
      'Pencatatan hasil uji fungsi dan kesesuaian kubikel TM6')}
    <div class="pi">
      <div class="pi-c" style="width:50%;"><b>Tipe Kubikel :</b> ${tipeBoxes}</div>
      ${piCell('Operator', r.operator)}
    </div>
    <div class="pi">
      ${piCell('JO / No Seri', r.jo, '50%')}
      ${piCell('Tanggal', r.tanggal)}
    </div>
    <table class="pt" style="margin-top:5px;width:100%;">
      <thead>
        <tr>
          <th style="width:30px;">No</th>
          <th style="width:20%;">Mata Uji</th>
          <th>Titik Uji</th>
          <th colspan="2">Hasil Uji</th>
        </tr>
        <tr>
          <th></th><th></th><th></th>
          <th style="width:60px;">Lulus ✓</th>
          <th style="width:60px;">Gagal ✗</th>
        </tr>
      </thead>
      <tbody>${tbody}</tbody>
    </table>
  </div>`;
}

// ─────────────────────────────────────────────────────────────
// ROUTER
// ─────────────────────────────────────────────────────────────
function buildGenericPrintHTML(r) {
  switch(r.formType) {
    case 'frekuensi':  return buildPrintFrekuensi(r);
    case 'isolasi':    return buildPrintIsolasi(r);
    case 'roadcard':   return buildPrintRoadcard(r);
    case 'kontak':     return buildPrintKontak(r);
    case 'konstruksi': return buildPrintKonstruksi(r);
    case 'ujifungsi':  return buildPrintUjiFungsi(r);
    default: return `<div style="font-family:Arial;padding:20px;">Form tidak dikenal: ${r.formType}</div>`;
  }
}
// ====== TOAST ======
function toast(msg, type) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.className = 'toast show ' + (type||'');
  setTimeout(()=>t.className='toast', 2600);
}
</script>
</body>
</html>
