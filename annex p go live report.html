<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#00a896">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="mobile-web-app-capable" content="yes">
<title>Wifinity Go-Live Report</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:       #f2f4f7;
  --surface:  #ffffff;
  --surface2: #f7f9fc;
  --border:   #e3e8ef;
  --border2:  #c9d3de;
  --accent:   #00a896;
  --accent-dk:#007a6e;
  --accent-lt:#e0f5f3;
  --blue:     #1a56db;
  --blue-lt:  #ebf0ff;
  --orange:   #e8622a;
  --orange-lt:#fdf0ea;
  --text:     #111827;
  --text2:    #4b5563;
  --text3:    #9ca3af;
  --ok:       #16a34a;
  --ok-lt:    #f0fdf4;
  --ok-bd:    #bbf7d0;
  --slow:     #ca8a04;
  --slow-lt:  #fefce8;
  --slow-bd:  #fef08a;
  --fail:     #dc2626;
  --fail-lt:  #fef2f2;
  --fail-bd:  #fecaca;
  --pass-bg:  #f0fdf4;
  --pass-tx:  #16a34a;
  --font:     'DM Sans', sans-serif;
  --mono:     'DM Mono', monospace;
  --r:        6px;
  --rl:       10px;
  --shadow:   0 1px 4px rgba(0,0,0,0.07);
  --shadow2:  0 4px 16px rgba(0,0,0,0.08);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body { background: var(--bg); color: var(--text); font-family: var(--font); font-size: 13px; line-height: 1.6; }

/* ── Topbar ── */
.topbar {
  background: var(--surface); border-bottom: 1px solid var(--border);
  height: 58px; display: flex; align-items: center;
  padding: 0 2rem; gap: 16px; position: sticky; top: 0; z-index: 200;
  box-shadow: var(--shadow);
}
.topbar-logo { display: flex; align-items: center; gap: 10px; flex-shrink: 0; }
.topbar-sep { width: 1px; height: 26px; background: var(--border); }
.topbar-label { font-size: 11px; font-weight: 600; color: var(--text2); letter-spacing: 0.05em; text-transform: uppercase; }
.topbar-right { margin-left: auto; display: flex; align-items: center; gap: 10px; }
.topbar-clock { font-family: var(--mono); font-size: 12px; color: var(--text3); }

/* ── Layout ── */
.wrap { max-width: 1080px; margin: 0 auto; padding: 2rem 1.5rem 5rem; }

/* ── Tabs ── */
.tabs { display: flex; gap: 2px; background: var(--surface); border: 1px solid var(--border); border-radius: var(--rl); padding: 3px; margin-bottom: 1.5rem; box-shadow: var(--shadow); width: fit-content; }
.tab { font-family: var(--font); font-size: 12px; font-weight: 500; cursor: pointer; padding: 7px 18px; border-radius: 7px; border: none; background: transparent; color: var(--text2); transition: all 0.15s; white-space: nowrap; }
.tab:hover { background: var(--surface2); color: var(--text); }
.tab.active { background: var(--accent); color: #fff; font-weight: 600; }
.tab-panel { display: none; }
.tab-panel.active { display: block; }

/* ── Cards / sections ── */
.card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--rl); box-shadow: var(--shadow); margin-bottom: 1.25rem; overflow: hidden; }
.card-hdr { padding: 0.9rem 1.25rem; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
.card-title { font-size: 11px; font-weight: 700; letter-spacing: 0.09em; text-transform: uppercase; color: var(--text2); display: flex; align-items: center; gap: 8px; }
.card-title::before { content: ''; display: inline-block; width: 3px; height: 14px; background: var(--accent); border-radius: 2px; flex-shrink: 0; }
.card-body { padding: 1.25rem; }

/* ── Buttons ── */
.btn { font-family: var(--font); font-size: 12px; font-weight: 600; cursor: pointer; border-radius: var(--r); border: 1.5px solid var(--accent); background: var(--accent); color: #fff; padding: 8px 18px; display: inline-flex; align-items: center; gap: 7px; transition: all 0.15s; white-space: nowrap; }
.btn:hover { background: var(--accent-dk); border-color: var(--accent-dk); }
.btn:disabled { opacity: 0.45; cursor: not-allowed; }
.btn.outline { background: transparent; color: var(--accent); }
.btn.outline:hover { background: var(--accent-lt); }
.btn.ghost { background: transparent; border-color: var(--border2); color: var(--text2); }
.btn.ghost:hover { background: var(--surface2); }
.btn.orange { background: var(--orange); border-color: var(--orange); }
.btn.orange:hover { background: #c9541f; border-color: #c9541f; }
.btn.danger { background: var(--fail); border-color: var(--fail); }
.btn.sm { padding: 5px 12px; font-size: 11px; }

/* ── Form grid ── */
.form-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; }
.form-group { display: flex; flex-direction: column; gap: 4px; }
.form-label { font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text3); }
.form-input { font-family: var(--font); font-size: 12px; color: var(--text); background: var(--surface2); border: 1.5px solid var(--border); border-radius: var(--r); padding: 7px 10px; outline: none; transition: border-color 0.15s; }
.form-input:focus { border-color: var(--accent); background: #fff; }
.form-input::placeholder { color: var(--text3); }

/* ── Run bar ── */
.run-bar { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.progress-track { flex: 1; min-width: 80px; height: 4px; background: var(--surface2); border-radius: 2px; overflow: hidden; }
.progress-fill { height: 100%; width: 0; background: linear-gradient(90deg, var(--accent), #05c3a1); border-radius: 2px; transition: width 0.2s; }
.run-meta { font-size: 11px; color: var(--text3); font-family: var(--mono); white-space: nowrap; }

/* ── Speed grid ── */
.speed-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; }
.speed-card { background: var(--surface2); border: 1px solid var(--border); border-radius: var(--r); padding: 14px 16px; text-align: center; }
.speed-lbl { font-size: 10px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text3); margin-bottom: 6px; }
.speed-val { font-size: 28px; font-weight: 600; color: var(--text); line-height: 1; font-family: var(--mono); }
.speed-unit { font-size: 10px; color: var(--text2); margin-top: 3px; }
.speed-bar-wrap { height: 3px; background: var(--border); border-radius: 2px; margin-top: 10px; overflow: hidden; }
.speed-bar { height: 100%; width: 0; border-radius: 2px; transition: width 0.5s ease; }
.dl-bar  { background: linear-gradient(90deg, var(--accent), #05c3a1); }
.ul-bar  { background: linear-gradient(90deg, #667eea, #764ba2); }
.lat-bar { background: linear-gradient(90deg, var(--orange), #f6ad55); }
.jit-bar { background: linear-gradient(90deg, #f6ad55, var(--orange)); }
.speed-status { font-size: 11px; color: var(--text2); margin-top: 6px; min-height: 15px; font-weight: 500; }
.speed-log { font-size: 11px; color: var(--text3); font-family: var(--mono); }

/* ── Service cards ── */
.cat-label { font-size: 10px; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase; color: var(--text3); margin: 1.25rem 0 8px; display: flex; align-items: center; gap: 8px; }
.cat-label::after { content: ''; flex: 1; height: 1px; background: var(--border); }
.cat-label:first-child { margin-top: 0; }
.svc-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(190px, 1fr)); gap: 5px; }
.svc-card { background: var(--surface2); border: 1px solid var(--border); border-left: 3px solid transparent; border-radius: var(--r); padding: 8px 10px; display: flex; align-items: center; gap: 8px; transition: all 0.2s; }
.svc-card.ok   { border-left-color: var(--ok); }
.svc-card.slow { border-left-color: var(--slow); }
.svc-card.fail { border-left-color: var(--fail); }
.svc-card.hidden { display: none !important; }
.fav { width: 24px; height: 24px; border-radius: 4px; background: var(--surface); border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; flex-shrink: 0; overflow: hidden; }
.fav img { width: 16px; height: 16px; object-fit: contain; }
.svc-info { flex: 1; min-width: 0; }
.svc-name { font-size: 12px; font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.svc-host { font-size: 10px; color: var(--text3); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.svc-ms   { font-size: 10px; color: var(--text3); font-family: var(--mono); }
.dot { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; background: var(--border2); transition: background 0.3s; }
.dot.pending { animation: blink 1.1s ease-in-out infinite; }
.dot.ok   { background: var(--ok); }
.dot.slow { background: var(--slow); }
.dot.fail { background: var(--fail); }

/* ── Summary pills ── */
.pills { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
.pill { font-size: 11px; font-weight: 600; padding: 3px 12px; border-radius: 20px; }
.pill-ok   { background: var(--ok-lt);   color: var(--ok);   border: 1px solid var(--ok-bd); }
.pill-slow { background: var(--slow-lt); color: var(--slow); border: 1px solid var(--slow-bd); }
.pill-fail { background: var(--fail-lt); color: var(--fail); border: 1px solid var(--fail-bd); }

/* ── Filter bar ── */
.filter-bar { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; margin-bottom: 1rem; }
.filter-lbl { font-size: 10px; font-weight: 700; color: var(--text3); letter-spacing: 0.08em; text-transform: uppercase; }
.fbtn { font-family: var(--font); font-size: 11px; font-weight: 600; cursor: pointer; border: 1.5px solid var(--border2); background: var(--surface); color: var(--text2); padding: 4px 12px; border-radius: 20px; transition: all 0.15s; }
.fbtn:hover { border-color: var(--accent); color: var(--accent); }
.fbtn.active { background: var(--accent); border-color: var(--accent); color: #fff; }
.search-box { font-family: var(--font); font-size: 12px; border: 1.5px solid var(--border2); background: var(--surface); color: var(--text); padding: 4px 10px; border-radius: 20px; outline: none; width: 160px; transition: border-color 0.15s; }
.search-box:focus { border-color: var(--accent); }
.search-box::placeholder { color: var(--text3); }

/* ── Test checklist (manual tests) ── */
.test-table { width: 100%; border-collapse: collapse; font-size: 12px; }
.test-table th { font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text3); padding: 8px 10px; text-align: left; border-bottom: 1px solid var(--border); background: var(--surface2); }
.test-table td { padding: 9px 10px; border-bottom: 1px solid var(--border); vertical-align: top; }
.test-table tr:last-child td { border-bottom: none; }
.test-table tr:hover td { background: var(--surface2); }
.test-num { font-family: var(--mono); font-size: 11px; color: var(--text3); font-weight: 500; }
.test-action { color: var(--text); line-height: 1.5; }
.test-action .device { font-size: 10px; color: var(--text3); margin-top: 2px; }
select.pf-select { font-family: var(--font); font-size: 11px; font-weight: 600; cursor: pointer; border-radius: var(--r); border: 1.5px solid var(--border2); background: var(--surface); color: var(--text2); padding: 4px 6px; outline: none; min-width: 80px; transition: all 0.15s; }
select.pf-select.pass { border-color: var(--ok); background: var(--ok-lt); color: var(--ok); }
select.pf-select.fail { border-color: var(--fail); background: var(--fail-lt); color: var(--fail); }
select.pf-select.na   { border-color: var(--border2); background: var(--surface2); color: var(--text3); }
/* N/A checkbox */
.na-wrap { display: flex; align-items: center; gap: 5px; margin-top: 5px; }
.na-cb { width: 14px; height: 14px; cursor: pointer; accent-color: var(--text3); flex-shrink: 0; }
.na-label { font-size: 10px; font-weight: 600; color: var(--text3); cursor: pointer; user-select: none; letter-spacing: 0.04em; }
tr.na-row td { opacity: 0.45; }
tr.na-row .na-wrap { opacity: 1 !important; }
tr.na-row select.pf-select { pointer-events: none; }
.notes-input { font-family: var(--font); font-size: 11px; border: 1.5px solid var(--border); background: var(--surface); color: var(--text); padding: 4px 8px; border-radius: var(--r); outline: none; width: 100%; resize: vertical; transition: border-color 0.15s; min-height: 28px; }
.notes-input:focus { border-color: var(--accent); }
/* Section header rows */
.section-hdr-row td { background: var(--surface2) !important; }
.section-hdr-cell { font-size: 10px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text2); padding: 8px 12px !important; border-top: 2px solid var(--border) !important; }
.ssid-section-hdr td { background: var(--accent-lt) !important; }
.ssid-hdr-cell { color: var(--accent-dk) !important; border-top: 2px solid #a7e8e2 !important; }

/* ── Photo upload ── */
.photo-cell { display: flex; flex-direction: column; gap: 6px; }
.photo-upload-btn { display: inline-flex; align-items: center; gap: 5px; font-family: var(--font); font-size: 10px; font-weight: 600; color: var(--text3); background: var(--surface2); border: 1.5px dashed var(--border2); border-radius: var(--r); padding: 4px 10px; cursor: pointer; transition: all 0.15s; white-space: nowrap; width: fit-content; }
.photo-upload-btn:hover { border-color: var(--accent); color: var(--accent); background: var(--accent-lt); }
.photo-upload-input { display: none; }
.photo-thumbs { display: flex; flex-wrap: wrap; gap: 5px; }
.photo-thumb-wrap { position: relative; width: 52px; height: 52px; flex-shrink: 0; }
.photo-thumb { width: 52px; height: 52px; object-fit: cover; border-radius: 4px; border: 1px solid var(--border); cursor: pointer; display: block; transition: opacity 0.15s; }
.photo-thumb:hover { opacity: 0.85; }
.photo-del { position: absolute; top: -4px; right: -4px; width: 16px; height: 16px; border-radius: 50%; background: var(--fail); border: 1.5px solid #fff; color: #fff; font-size: 9px; font-weight: 700; display: flex; align-items: center; justify-content: center; cursor: pointer; line-height: 1; }
.photo-del:hover { background: #b91c1c; }

/* ── Lightbox ── */
.lightbox { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85); z-index: 500; align-items: center; justify-content: center; }
.lightbox.open { display: flex; }
.lightbox img { max-width: 92vw; max-height: 88vh; border-radius: var(--r); box-shadow: 0 8px 40px rgba(0,0,0,0.5); }
.lightbox-close { position: fixed; top: 1.25rem; right: 1.25rem; background: rgba(255,255,255,0.15); border: none; color: #fff; font-size: 22px; width: 36px; height: 36px; border-radius: 50%; cursor: pointer; display: flex; align-items: center; justify-content: center; }

/* ── Summary page ── */
.summary-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 10px; margin-bottom: 1.25rem; }
.summary-stat { background: var(--surface2); border: 1px solid var(--border); border-radius: var(--r); padding: 14px 16px; text-align: center; }
.stat-lbl { font-size: 10px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text3); margin-bottom: 6px; }
.stat-val { font-size: 26px; font-weight: 600; color: var(--text); line-height: 1; font-family: var(--mono); }
.stat-val.ok   { color: var(--ok); }
.stat-val.fail { color: var(--fail); }
.stat-val.slow { color: var(--slow); }
.overall-badge { display: inline-flex; align-items: center; gap: 8px; font-size: 14px; font-weight: 700; padding: 10px 20px; border-radius: var(--rl); }
.overall-badge.pass { background: var(--ok-lt); color: var(--ok); border: 2px solid var(--ok-bd); }
.overall-badge.fail { background: var(--fail-lt); color: var(--fail); border: 2px solid var(--fail-bd); }
.overall-badge.pending { background: var(--surface2); color: var(--text3); border: 2px solid var(--border); }

/* ── Export modal ── */
.overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.4); z-index: 300; align-items: center; justify-content: center; }
.overlay.open { display: flex; }
.modal { background: var(--surface); border-radius: var(--rl); border: 1px solid var(--border); padding: 1.5rem; max-width: 500px; width: 92%; box-shadow: 0 20px 60px rgba(0,0,0,0.15); }
.modal-hdr { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.25rem; }
.modal-title { font-size: 14px; font-weight: 700; }
.modal-close { background: none; border: none; cursor: pointer; font-size: 18px; color: var(--text3); padding: 2px 6px; border-radius: 4px; }
.modal-close:hover { background: var(--surface2); }
.exp-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 1.25rem; }
.exp-opt { background: var(--surface2); border: 1.5px solid var(--border); border-radius: var(--r); padding: 14px; cursor: pointer; text-align: center; transition: all 0.15s; }
.exp-opt:hover { border-color: var(--accent); background: var(--accent-lt); }
.exp-opt .ico { font-size: 20px; margin-bottom: 5px; }
.exp-opt .exp-lbl { font-size: 12px; font-weight: 600; }
.exp-opt .exp-desc { font-size: 10px; color: var(--text3); margin-top: 2px; }
.share-row { display: flex; gap: 8px; }
.share-input { flex: 1; font-family: var(--mono); font-size: 11px; border: 1.5px solid var(--border2); background: var(--surface2); color: var(--text2); padding: 6px 10px; border-radius: var(--r); outline: none; overflow: hidden; text-overflow: ellipsis; }

/* ── Lock overlay for incomplete site info ── */
.tab-lock { display: none; position: absolute; inset: 0; background: rgba(242,244,247,0.82); backdrop-filter: blur(2px); z-index: 10; border-radius: var(--rl); align-items: center; justify-content: center; flex-direction: column; gap: 10px; pointer-events: all; }
.tab-lock.visible { display: flex; }
.tab-lock-icon { font-size: 28px; }
.tab-lock-msg { font-size: 12px; font-weight: 600; color: var(--text2); text-align: center; max-width: 260px; line-height: 1.5; }
.tab-lock-link { font-size: 11px; color: var(--accent); cursor: pointer; font-weight: 600; text-decoration: underline; }
.card { position: relative; }

/* ── Form validation ── */
.form-input.invalid { border-color: var(--fail); background: var(--fail-lt); }
.form-input.invalid:focus { border-color: var(--fail); }
.field-error { font-size: 10px; color: var(--fail); font-weight: 600; margin-top: 3px; display: none; }
.field-error.show { display: block; }
.form-label .req { color: var(--fail); margin-left: 2px; }
.ssid-required-error { font-size: 10px; color: var(--fail); font-weight: 600; margin-top: 4px; display: none; }
.ssid-required-error.show { display: block; }

/* ── SSID chips ── */
.ssid-chip { display: inline-flex; align-items: center; gap: 5px; font-size: 11px; font-weight: 600; padding: 4px 10px 4px 12px; border-radius: 20px; background: var(--accent-lt); color: var(--accent-dk); border: 1.5px solid #a7e8e2; }
.ssid-chip button { background: none; border: none; cursor: pointer; color: var(--accent-dk); font-size: 13px; line-height: 1; padding: 0; opacity: 0.6; transition: opacity 0.15s; }
.ssid-chip button:hover { opacity: 1; }
.ssid-preset-btn { font-family: var(--font); font-size: 11px; font-weight: 600; cursor: pointer; border: 1.5px solid var(--border2); background: var(--surface); color: var(--text2); padding: 4px 12px; border-radius: 20px; transition: all 0.15s; }
.ssid-preset-btn:hover { border-color: var(--accent); color: var(--accent); background: var(--accent-lt); }
.ssid-preset-btn.selected { background: var(--accent); border-color: var(--accent); color: #fff; }

/* ── Bespoke test add-row ── */
.bespoke-add-row { display: flex; gap: 8px; align-items: flex-start; padding: 12px 14px; background: var(--surface2); border-top: 1px solid var(--border); flex-wrap: wrap; }
.bespoke-add-row input, .bespoke-add-row select { font-family: var(--font); font-size: 12px; color: var(--text); background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r); padding: 6px 10px; outline: none; transition: border-color 0.15s; }
.bespoke-add-row input:focus, .bespoke-add-row select:focus { border-color: var(--accent); }
.bespoke-add-row input::placeholder { color: var(--text3); }
.bespoke-row td { background: var(--accent-lt) !important; }
.bespoke-badge { display: inline-block; font-size: 9px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--accent-dk); background: var(--accent-lt); border: 1px solid #a7e8e2; border-radius: 3px; padding: 1px 5px; margin-left: 6px; vertical-align: middle; }
.del-btn { background: none; border: none; cursor: pointer; color: var(--text3); font-size: 14px; padding: 2px 5px; border-radius: 4px; line-height: 1; transition: all 0.15s; }
.del-btn:hover { background: var(--fail-lt); color: var(--fail); }
/* Custom connectivity add row */
.conn-add-row { display: flex; gap: 8px; align-items: center; padding: 10px 0 6px; flex-wrap: wrap; }
.conn-add-row input { font-family: var(--font); font-size: 12px; color: var(--text); background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r); padding: 6px 10px; outline: none; transition: border-color 0.15s; }
.conn-add-row input:focus { border-color: var(--accent); }
.conn-add-row input::placeholder { color: var(--text3); }

/* ── Toast ── */
.toast { position: fixed; bottom: 2rem; left: 50%; transform: translateX(-50%); background: var(--text); color: #fff; font-size: 12px; font-weight: 600; padding: 9px 20px; border-radius: 20px; z-index: 400; opacity: 0; transition: opacity 0.2s; pointer-events: none; }
.toast.show { opacity: 1; }

/* ── SSID Switcher ── */
.ssid-switcher { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; padding: 10px 1.25rem; background: var(--surface2); border-bottom: 1px solid var(--border); }
.ssid-switcher-label { font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text3); white-space: nowrap; }
.ssid-tab { font-family: var(--font); font-size: 11px; font-weight: 600; cursor: pointer; border: 1.5px solid var(--border2); background: var(--surface); color: var(--text2); padding: 5px 14px; border-radius: 20px; transition: all 0.15s; white-space: nowrap; display: flex; align-items: center; gap: 5px; }
.ssid-tab:hover { border-color: var(--accent); color: var(--accent); }
.ssid-tab.active { background: var(--accent); border-color: var(--accent); color: #fff; }
.ssid-tab .ssid-done { width: 7px; height: 7px; border-radius: 50%; background: rgba(255,255,255,0.5); display: inline-block; }
.ssid-tab.active .ssid-done { background: rgba(255,255,255,0.8); }
.ssid-tab .ssid-done.has-data { background: #fff; }
.ssid-switcher-empty { font-size: 11px; color: var(--text3); font-style: italic; }

/* ── SSID Summary table ── */
.ssid-summary-wrap { overflow-x: auto; }
.ssid-summary-table { width: 100%; border-collapse: collapse; font-size: 12px; min-width: 500px; }
.ssid-summary-table th { font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text3); padding: 8px 12px; text-align: left; border-bottom: 1px solid var(--border); background: var(--surface2); }
.ssid-summary-table td { padding: 10px 12px; border-bottom: 1px solid var(--border); }
.ssid-summary-table tr:last-child td { border-bottom: none; }
.ssid-name-cell { font-weight: 600; color: var(--text); }
.ssid-badge { display: inline-flex; align-items: center; gap: 5px; font-size: 11px; font-weight: 700; padding: 3px 10px; border-radius: 20px; }
.ssid-badge.pass { background: var(--ok-lt); color: var(--ok); border: 1px solid var(--ok-bd); }
.ssid-badge.fail { background: var(--fail-lt); color: var(--fail); border: 1px solid var(--fail-bd); }
.ssid-badge.pending { background: var(--surface2); color: var(--text3); border: 1px solid var(--border); }

/* ── Misc ── */
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.25} }
@keyframes spin { to { transform: rotate(360deg); } }
.spin { display: inline-block; animation: spin 0.7s linear infinite; }
footer { margin-top: 2rem; padding: 1rem 1.25rem; background: var(--surface); border: 1px solid var(--border); border-radius: var(--rl); font-size: 11px; color: var(--text3); line-height: 1.8; }
footer a { color: var(--accent); text-decoration: none; }
footer strong { color: var(--text2); }
@media (max-width: 500px) {
  .topbar { padding: 0 1rem; }
  .wrap { padding: 1rem 1rem 4rem; }
  .tabs { width: 100%; }
  .exp-grid { grid-template-columns: 1fr; }
}

/* ══ MOBILE STYLES (≤ 640px) ══════════════════════════════════════════════ */
@media (max-width: 640px) {

  /* Base */
  body { font-size: 14px; }

  /* Topbar */
  .topbar { padding: 0 1rem; height: 52px; gap: 10px; }
  .topbar-label { display: none; }
  .topbar-sep { display: none; }
  .topbar-clock { display: none; }
  .topbar-right { gap: 6px; }

  /* Layout */
  .wrap { padding: 0.75rem 0.75rem 6rem; }

  /* Tabs — scrollable pill row pinned below topbar */
  .tabs {
    width: 100%;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
    border-radius: var(--r);
    padding: 3px;
    gap: 2px;
  }
  .tabs::-webkit-scrollbar { display: none; }
  .tab {
    font-size: 11px;
    padding: 8px 14px;
    flex-shrink: 0;
    min-height: 36px;
  }

  /* Cards */
  .card-hdr { padding: 0.75rem 1rem; }
  .card-body { padding: 1rem; }

  /* Buttons — larger touch targets */
  .btn { padding: 11px 18px; font-size: 13px; min-height: 44px; }
  .btn.sm { padding: 9px 14px; font-size: 12px; min-height: 40px; }

  /* Forms */
  .form-grid { grid-template-columns: 1fr; }
  .form-input { font-size: 16px; padding: 10px 12px; min-height: 44px; } /* 16px prevents iOS zoom */
  .form-label { font-size: 11px; }

  /* SSID presets — wrap nicely */
  .ssid-preset-btn { padding: 8px 14px; font-size: 12px; min-height: 40px; }
  .ssid-chip { font-size: 12px; padding: 6px 12px; }

  /* Speed grid — 2 columns on mobile */
  .speed-grid { grid-template-columns: 1fr 1fr; }
  .speed-val { font-size: 22px; }

  /* Run bar */
  .run-bar { gap: 8px; }
  .run-bar .btn { flex: 1; justify-content: center; }
  .progress-track { order: 10; width: 100%; flex-basis: 100%; }
  .run-meta { order: 11; width: 100%; text-align: center; }

  /* Filter bar — scrollable */
  .filter-bar { flex-wrap: nowrap; overflow-x: auto; -webkit-overflow-scrolling: touch; padding-bottom: 4px; }
  .filter-bar::-webkit-scrollbar { display: none; }
  .fbtn { flex-shrink: 0; padding: 8px 14px; min-height: 38px; font-size: 12px; }
  .search-box { flex-shrink: 0; width: 130px; min-height: 38px; }

  /* Service cards — 1 column */
  .svc-grid { grid-template-columns: 1fr 1fr; gap: 4px; }
  .svc-name { font-size: 11px; }

  /* Manual tests table — stack layout instead of wide table */
  .test-table thead { display: none; }
  .test-table, .test-table tbody, .test-table tr, .test-table td { display: block; width: 100%; }
  .test-table tr {
    border: 1px solid var(--border);
    border-radius: var(--r);
    margin-bottom: 8px;
    overflow: hidden;
    background: var(--surface);
  }
  .test-table tr:hover td { background: transparent; }
  .test-table td { border-bottom: 1px solid var(--border); padding: 10px 12px; }
  .test-table td:last-child { border-bottom: none; }
  .test-num { display: flex; align-items: center; gap: 6px; font-size: 12px; background: var(--surface2); }
  .test-num::before { content: 'Test'; font-size: 10px; text-transform: uppercase; letter-spacing: .06em; color: var(--text3); font-weight: 700; }
  .test-action { font-size: 13px; }
  .test-action .device { font-size: 11px; }
  select.pf-select { width: 100%; font-size: 15px; padding: 10px; min-height: 44px; }
  .na-wrap { gap: 10px; }
  .na-cb { width: 20px; height: 20px; }
  .na-label { font-size: 13px; }
  .notes-input { font-size: 14px; padding: 8px; min-height: 60px; }

  /* Photo upload */
  .photo-upload-btn { font-size: 12px; padding: 10px 16px; min-height: 40px; width: 100%; justify-content: center; }
  .photo-thumb-wrap { width: 64px; height: 64px; }
  .photo-thumb { width: 64px; height: 64px; }

  /* Bespoke add row */
  .bespoke-add-row { flex-direction: column; gap: 8px; }
  .bespoke-add-row input, .bespoke-add-row select {
    width: 100%; font-size: 15px; padding: 10px; min-height: 44px;
  }
  .bespoke-add-row .btn { width: 100%; justify-content: center; }

  /* Conn add row */
  .conn-add-row { flex-direction: column; gap: 8px; }
  .conn-add-row input { width: 100%; font-size: 15px; padding: 10px; min-height: 44px; }
  .conn-add-row .btn { width: 100%; justify-content: center; }

  /* Summary grid — 2 columns */
  .summary-grid { grid-template-columns: 1fr 1fr; }
  .stat-val { font-size: 20px; }

  /* Navigation buttons at bottom */
  .tab-panel > div[style*="justify-content:space-between"],
  .tab-panel > div[style*="justify-content: space-between"] {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    background: var(--surface);
    border-top: 1px solid var(--border);
    padding: 10px 16px;
    z-index: 100;
    display: flex !important;
    gap: 10px;
    box-shadow: 0 -4px 12px rgba(0,0,0,0.06);
  }
  .tab-panel > div[style*="justify-content:flex-end"] {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    background: var(--surface);
    border-top: 1px solid var(--border);
    padding: 10px 16px;
    z-index: 100;
    display: flex !important;
    justify-content: flex-end;
    box-shadow: 0 -4px 12px rgba(0,0,0,0.06);
  }
  .tab-panel > div[style*="justify-content:space-between"] .btn,
  .tab-panel > div[style*="justify-content: space-between"] .btn,
  .tab-panel > div[style*="justify-content:flex-end"] .btn { flex: 1; justify-content: center; }

  /* Export modal */
  .modal { padding: 1.25rem 1rem; border-radius: var(--rl) var(--rl) 0 0; position: fixed; bottom: 0; left: 0; right: 0; width: 100%; max-width: 100%; }
  .overlay.open { align-items: flex-end; }
  .exp-grid { grid-template-columns: 1fr 1fr; gap: 8px; }
  .exp-opt { padding: 12px 8px; }
  .exp-opt .ico { font-size: 18px; }
  .exp-opt .exp-desc { display: none; }

  /* Toast — higher above fixed nav */
  .toast { bottom: 80px; }

  /* Footer */
  footer { display: none; }
}

</style>
</head>
<body>

<!-- Topbar -->
<div class="topbar">
  <div class="topbar-logo">
    <svg width="120" height="30" viewBox="0 0 128 34" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="15" cy="26" r="2.8" fill="#00a896"/>
      <path d="M9 21 A8.5 8.5 0 0 1 21 21" stroke="#00a896" stroke-width="2.2" stroke-linecap="round" fill="none"/>
      <path d="M5.5 17 A13.5 13.5 0 0 1 24.5 17" stroke="#00a896" stroke-width="2.2" stroke-linecap="round" fill="none" opacity="0.5"/>
      <path d="M2 13 A19.5 19.5 0 0 1 28 13" stroke="#00a896" stroke-width="2.2" stroke-linecap="round" fill="none" opacity="0.22"/>
      <text x="36" y="25" font-family="DM Sans,sans-serif" font-size="17" font-weight="700" fill="#00a896">wifi</text>
      <text x="69" y="25" font-family="DM Sans,sans-serif" font-size="17" font-weight="700" fill="#111827">nity</text>
    </svg>
    <div class="topbar-sep"></div>
    <span class="topbar-label">Go-Live Report</span>
  </div>
  <div class="topbar-right">
    <button class="btn ghost sm" id="exportBtn" onclick="openExport()">&#8681; Export / Share</button>
    <span class="topbar-clock" id="clock"></span>
  </div>
</div>

<div class="wrap">

  <!-- Tabs -->
  <div class="tabs">
    <button class="tab active" onclick="switchTab('tab-info', this)">1 · Site Info</button>
    <button class="tab" onclick="switchTab('tab-manual', this)">2 · Site Tests</button>
    <button class="tab" onclick="switchTab('tab-ssid', this)">3 · SSID Tests</button>
    <button class="tab" onclick="switchTab('tab-speed', this)">4 · Speed Test</button>
    <button class="tab" onclick="switchTab('tab-conn', this)">5 · Connectivity</button>
    <button class="tab" onclick="switchTab('tab-summary', this)">6 · Summary</button>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 1 · Site Info -->
  <div class="tab-panel active" id="tab-info">
    <div class="card">
      <div class="card-hdr">
        <div class="card-title">Site &amp; Tester Details</div>
      </div>
      <div class="card-body">
        <div class="form-grid">
          <div class="form-group">
            <label class="form-label">Name of Tester</label>
            <input class="form-input" id="f-tester" type="text" placeholder="Full name" oninput="clearFieldError('f-tester')">
            <span class="field-error" id="err-tester">Please enter the tester's name</span>
          </div>
          <div class="form-group">
            <label class="form-label">Company</label>
            <input class="form-input" id="f-company" type="text" value="Wifinity" oninput="clearFieldError('f-company')">
            <span class="field-error" id="err-company">Please enter the company name</span>
          </div>
          <div class="form-group">
            <label class="form-label">Site Name</label>
            <input class="form-input" id="f-site" type="text" placeholder="e.g. Oakfield Court" oninput="clearFieldError('f-site')">
            <span class="field-error" id="err-site">Please enter the site name</span>
          </div>
          <div class="form-group">
            <label class="form-label">Site Reference / ID</label>
            <input class="form-input" id="f-siteid" type="text" placeholder="e.g. WIF-001" oninput="clearFieldError('f-siteid')">
            <span class="field-error" id="err-siteid">Please enter the site reference</span>
          </div>
          <div class="form-group">
            <label class="form-label">Date of Test</label>
            <input class="form-input" id="f-date" type="date" onchange="clearFieldError('f-date')">
            <span class="field-error" id="err-date">Please select the test date</span>
          </div>
          <div class="form-group">
            <label class="form-label">Contracted Package Speed (Mbps)</label>
            <input class="form-input" id="f-package" type="number" placeholder="e.g. 100" oninput="clearFieldError('f-package')">
            <span class="field-error" id="err-package">Please enter the contracted speed</span>
          </div>
          <div class="form-group">
            <label class="form-label">Email Address</label>
            <input class="form-input" id="f-email" type="email" placeholder="name@example.com" oninput="clearFieldError('f-email')">
            <span class="field-error" id="err-email">Please enter a valid email address</span>
          </div>
          <div class="form-group">
            <label class="form-label">Device Used</label>
            <input class="form-input" id="f-device" type="text" placeholder="Make / Model" oninput="clearFieldError('f-device')">
            <span class="field-error" id="err-device">Please enter the device used</span>
          </div>
          <div class="form-group">
            <label class="form-label">Browser Used</label>
            <input class="form-input" id="f-browser" type="text" placeholder="e.g. Chrome 124" oninput="clearFieldError('f-browser')">
            <span class="field-error" id="err-browser">Please enter the browser used</span>
          </div>
          <div class="form-group" style="grid-column:1/-1">
            <label class="form-label">Network Types / SSIDs Tested</label>
            <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:6px" id="ssid-chips"></div>
            <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center">
              <div style="display:flex;gap:6px;flex-wrap:wrap" id="ssid-presets"></div>
              <div style="display:flex;gap:6px;align-items:center;margin-top:4px">
                <input class="form-input" id="ssid-custom-input" type="text" placeholder="Add custom SSID…" style="width:180px;padding:5px 10px">
                <button class="btn sm outline" onclick="addSSID(document.getElementById('ssid-custom-input').value);document.getElementById('ssid-custom-input').value=''">+ Add</button>
              </div>
            </div>
            <span class="ssid-required-error" id="err-ssid">Please select or add at least one network type / SSID</span>
          </div>
        </div>
      </div>
    </div>
    <div style="display:flex;justify-content:flex-end">
      <button class="btn" onclick="validateAndProceed()">Next: Manual Tests ›</button>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 2 · Speed Test -->
  <div class="tab-panel" id="tab-speed">
    <div class="card">
      <div class="tab-lock" id="lock-speed">
        <div class="tab-lock-icon">🔒</div>
        <div class="tab-lock-msg">Complete all required fields on Site Info to enable the speed test.</div>
        <span class="tab-lock-link" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">Go to Site Info →</span>
      </div>
      <div class="card-hdr">
        <div class="card-title">Speed Test</div>
        <span id="speed-log" class="speed-log"></span>
      </div>
      <div id="speed-ssid-switcher" class="ssid-switcher">
        <span class="ssid-switcher-label">Testing SSID:</span>
        <span class="ssid-switcher-empty">Add SSIDs on Site Info tab first</span>
      </div>
      <div class="card-body">
        <div class="run-bar" style="margin-bottom:1rem">
          <button class="btn" id="runSpeedBtn" onclick="runSpeedTest()"><span id="runSpeedIcon">&#9889;</span> Run speed test</button>
          <div class="progress-track"><div class="progress-fill" id="speed-prog"></div></div>
          <span class="run-meta" id="speed-meta"></span>
        </div>
        <div class="speed-grid">
          <div class="speed-card">
            <div class="speed-lbl">Download</div>
            <div class="speed-val" id="sp-dl">—</div>
            <div class="speed-unit">Mbps</div>
            <div class="speed-bar-wrap"><div class="speed-bar dl-bar" id="bar-dl"></div></div>
            <div class="speed-status" id="st-dl"></div>
          </div>
          <div class="speed-card">
            <div class="speed-lbl">Upload</div>
            <div class="speed-val" id="sp-ul">—</div>
            <div class="speed-unit">Mbps</div>
            <div class="speed-bar-wrap"><div class="speed-bar ul-bar" id="bar-ul"></div></div>
            <div class="speed-status" id="st-ul"></div>
          </div>
          <div class="speed-card">
            <div class="speed-lbl">Latency</div>
            <div class="speed-val" id="sp-lat">—</div>
            <div class="speed-unit">ms ping</div>
            <div class="speed-bar-wrap"><div class="speed-bar lat-bar" id="bar-lat"></div></div>
            <div class="speed-status" id="st-lat"></div>
          </div>
          <div class="speed-card">
            <div class="speed-lbl">Jitter</div>
            <div class="speed-val" id="sp-jit">—</div>
            <div class="speed-unit">ms variation</div>
            <div class="speed-bar-wrap"><div class="speed-bar jit-bar" id="bar-jit"></div></div>
            <div class="speed-status" id="st-jit"></div>
          </div>
        </div>
        <!-- Package tolerance check -->
        <div id="pkg-check" style="margin-top:1rem;display:none">
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:var(--r);padding:10px 14px;font-size:12px;">
            <strong>Package tolerance check (10%):</strong> <span id="pkg-result"></span>
          </div>
        </div>
      </div>
    </div>
    <div style="display:flex;justify-content:space-between">
      <button class="btn ghost" onclick="switchTab('tab-ssid', document.querySelectorAll('.tab')[2])">‹ Back</button>
      <button class="btn" onclick="switchTab('tab-conn', document.querySelectorAll('.tab')[4])">Next: Connectivity ›</button>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 3 · Connectivity -->
  <div class="tab-panel" id="tab-conn">
    <div class="card">
      <div class="tab-lock" id="lock-conn">
        <div class="tab-lock-icon">🔒</div>
        <div class="tab-lock-msg">Complete all required fields on Site Info to enable connectivity checks.</div>
        <span class="tab-lock-link" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">Go to Site Info →</span>
      </div>
      <div class="card-hdr">
        <div class="card-title">Service Connectivity Check</div>
        <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
          <div class="pills" id="conn-pills"></div>
          <button class="btn sm" id="runConnBtn" onclick="runConnectivity()"><span id="runConnIcon">&#9654;</span> Run check</button>
        </div>
      </div>
      <div id="conn-ssid-switcher" class="ssid-switcher">
        <span class="ssid-switcher-label">Testing SSID:</span>
        <span class="ssid-switcher-empty">Add SSIDs on Site Info tab first</span>
      </div>
      <div class="card-body">
        <div class="run-bar" style="margin-bottom:1rem">
          <div class="progress-track"><div class="progress-fill" id="conn-prog"></div></div>
          <span class="run-meta" id="conn-meta"></span>
        </div>
        <div class="filter-bar">
          <span class="filter-lbl">Filter:</span>
          <button class="fbtn active" onclick="setFilter('all',this)">All</button>
          <button class="fbtn" onclick="setFilter('ok',this)">&#10003; OK</button>
          <button class="fbtn" onclick="setFilter('slow',this)">&#9654; Slow</button>
          <button class="fbtn" onclick="setFilter('fail',this)">&#10007; Fail</button>
          <input class="search-box" id="svcSearch" type="text" placeholder="&#128269; Search…" oninput="applyFilters()">
        </div>
        <div id="svc-categories"></div>

        <!-- Custom connectivity services -->
        <div class="cat-label" id="custom-svc-label" style="display:none;margin-top:1.25rem">Custom services <span class="bespoke-badge">bespoke</span></div>
        <div class="svc-grid" id="custom-svc-grid"></div>
        <div class="conn-add-row" style="margin-top:0.75rem">
          <input id="cust-svc-name" type="text" placeholder="Service name" style="width:150px">
          <input id="cust-svc-url"  type="text" placeholder="https://example.com" style="flex:1;min-width:180px">
          <button class="btn sm outline" onclick="addCustomService()">+ Add &amp; test</button>
        </div>
      </div>
    </div>
    <div style="display:flex;justify-content:space-between">
      <button class="btn ghost" onclick="switchTab('tab-speed', document.querySelectorAll('.tab')[3])">‹ Back</button>
      <button class="btn" onclick="switchTab('tab-summary', document.querySelectorAll('.tab')[5])">Next: Summary ›</button>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 2 · Site Tests -->
  <div class="tab-panel" id="tab-manual">
    <div class="card">
      <div class="tab-lock" id="lock-manual">
        <div class="tab-lock-icon">🔒</div>
        <div class="tab-lock-msg">Complete all required fields on Site Info to enable manual tests.</div>
        <span class="tab-lock-link" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">Go to Site Info →</span>
      </div>
      <div class="card-hdr">
        <div class="card-title">Site Tests — Infrastructure &amp; Global</div>
        <div style="font-size:11px;color:var(--text3)">
          <span id="manual-pass-count">0</span> passed &nbsp;·&nbsp;
          <span id="manual-fail-count">0</span> failed &nbsp;·&nbsp;
          <span id="manual-na-count">0</span> N/A
        </div>
      </div>
      <div class="card-body" style="padding:0">
        <table class="test-table">
          <thead>
            <tr>
              <th style="width:40px">#</th>
              <th>Test Action</th>
              <th style="width:110px">Pass / Fail</th>
              <th style="width:64px">N/A</th>
              <th>Notes / Screenshot ref</th>
              <th style="width:100px">Photos</th>
              <th style="width:36px"></th>
            </tr>
          </thead>
          <tbody id="manual-tests-body"></tbody>
        </table>
        <!-- Bespoke test add row -->
        <div class="bespoke-add-row">
          <input id="bespoke-action" type="text" placeholder="Bespoke test description…" style="flex:1;min-width:200px">
          <input id="bespoke-device" type="text" placeholder="Device (optional)" style="width:150px">
          <select id="bespoke-pf" style="width:90px">
            <option value="">— result</option>
            <option value="Pass">Pass</option>
            <option value="Fail">Fail</option>
          </select>
          <button class="btn sm" onclick="addBespokeTest()">+ Add test</button>
        </div>
      </div>
    </div>
    <div style="display:flex;justify-content:space-between">
      <button class="btn ghost" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">‹ Back</button>
      <button class="btn" onclick="switchTab('tab-ssid', document.querySelectorAll('.tab')[2])">Next: SSID Tests ›</button>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 3 · SSID Tests -->
  <div class="tab-panel" id="tab-ssid">
    <div class="card">
      <div class="tab-lock" id="lock-ssid">
        <div class="tab-lock-icon">🔒</div>
        <div class="tab-lock-msg">Complete all required fields on Site Info to enable SSID tests.</div>
        <span class="tab-lock-link" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">Go to Site Info →</span>
      </div>
      <div class="card-hdr">
        <div class="card-title">SSID Tests — Per Network</div>
        <div style="font-size:11px;color:var(--text3)">
          <span id="ssid-pass-count">0</span> passed &nbsp;·&nbsp;
          <span id="ssid-fail-count">0</span> failed &nbsp;·&nbsp;
          <span id="ssid-na-count">0</span> N/A
        </div>
      </div>
      <div id="manual-ssid-switcher" class="ssid-switcher">
        <span class="ssid-switcher-label">Active SSID:</span>
        <span class="ssid-switcher-empty">Add SSIDs on Site Info tab first</span>
      </div>
      <div class="card-body" style="padding:0">
        <table class="test-table">
          <thead>
            <tr>
              <th style="width:40px">#</th>
              <th>Test Action</th>
              <th style="width:110px">Pass / Fail</th>
              <th style="width:64px">N/A</th>
              <th>Notes / Screenshot ref</th>
              <th style="width:100px">Photos</th>
              <th style="width:36px"></th>
            </tr>
          </thead>
          <tbody id="ssid-tests-body"></tbody>
        </table>
      </div>
    </div>
    <div style="display:flex;justify-content:space-between">
      <button class="btn ghost" onclick="switchTab('tab-manual', document.querySelectorAll('.tab')[1])">‹ Back</button>
      <button class="btn" onclick="switchTab('tab-speed', document.querySelectorAll('.tab')[3])">Next: Speed Test ›</button>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════ TAB 5 · Summary -->
  <div class="tab-panel" id="tab-summary">
    <div class="card">
      <div class="tab-lock" id="lock-summary">
        <div class="tab-lock-icon">🔒</div>
        <div class="tab-lock-msg">Complete all required fields on Site Info to view the summary.</div>
        <span class="tab-lock-link" onclick="switchTab('tab-info', document.querySelectorAll('.tab')[0])">Go to Site Info →</span>
      </div>
      <div class="card-hdr">
        <div class="card-title">Report Summary</div>
        <div id="overall-badge" class="overall-badge pending">&#9675; Not complete</div>
      </div>
      <div class="card-body">
        <div class="summary-grid" id="summary-stats"></div>
        <div id="summary-detail"></div>
      </div>
    </div>
    <div style="display:flex;gap:10px;flex-wrap:wrap">
      <button class="btn ghost" onclick="switchTab('tab-conn', document.querySelectorAll('.tab')[4])">‹ Back</button>
      <button class="btn" onclick="openExport()">&#8681; Export / Share report</button>
    </div>
  </div>

</div><!-- /wrap -->

<footer>
  <strong>How it works:</strong>
  Speed test measures real throughput against your contracted package speed (10% tolerance).
  Connectivity tests probe each service domain from this browser — green = reachable.
  Manual tests are recorded and saved in-session.
  All data stays in your browser — nothing is sent to Wifinity servers.
  &nbsp;·&nbsp; <a href="https://wifinity.co.uk" target="_blank">wifinity.co.uk</a>
  &nbsp;·&nbsp; <a href="https://wifinity.co.uk/support" target="_blank">Support</a>
</footer>

<!-- Lightbox -->
<div class="lightbox" id="lightbox" onclick="closeLightbox()">
  <button class="lightbox-close" onclick="closeLightbox()">&#10005;</button>
  <img id="lightbox-img" src="" alt="">
</div>

<!-- Export modal -->
<div class="overlay" id="exportModal">
  <div class="modal">
    <div class="modal-hdr">
      <span class="modal-title">&#8681; Export &amp; Share Report</span>
      <button class="modal-close" onclick="closeExport()">&#10005;</button>
    </div>
    <div class="exp-grid">
      <div class="exp-opt" onclick="exportCSV()"><div class="ico">&#128196;</div><div class="exp-lbl">CSV</div><div class="exp-desc">Excel / Sheets compatible</div></div>
      <div class="exp-opt" onclick="exportJSON()"><div class="ico">&#128190;</div><div class="exp-lbl">JSON</div><div class="exp-desc">Full structured data</div></div>
      <div class="exp-opt" onclick="exportText()"><div class="ico">&#128203;</div><div class="exp-lbl">Plain text</div><div class="exp-desc">Copy-paste summary</div></div>
      <div class="exp-opt" onclick="exportHTMLReport()"><div class="ico">&#128442;</div><div class="exp-lbl">HTML report</div><div class="exp-desc">Self-contained report file</div></div>
      <div class="exp-opt" onclick="exportPDF()" style="grid-column:1/-1"><div class="ico">&#128244;</div><div class="exp-lbl">PDF report</div><div class="exp-desc">Download HTML → open → Print → Save as PDF</div></div>
    </div>
    <div>
      <div style="font-size:10px;font-weight:700;color:var(--text3);letter-spacing:.08em;text-transform:uppercase;margin-bottom:6px">Share link (results encoded in URL)</div>
      <div class="share-row">
        <input class="share-input" id="shareUrl" readonly value="">
        <button class="btn sm" onclick="copyShareUrl()">Copy</button>
      </div>
      <div id="share-note" style="font-size:10px;color:var(--text3);margin-top:5px"></div>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════════════════════
// DATA
// ═══════════════════════════════════════════════════════════

const SERVICES = [
  {cat:'Search & general', items:[
    {name:'Google',        url:'https://www.google.com'},
    {name:'Bing',          url:'https://www.bing.com'},
    {name:'DuckDuckGo',    url:'https://duckduckgo.com'},
    {name:'Wikipedia',     url:'https://www.wikipedia.org'},
    {name:'Cloudflare',    url:'https://www.cloudflare.com'},
    {name:'Wolfram Alpha', url:'https://www.wolframalpha.com'},
    {name:'Archive.org',   url:'https://archive.org'},
  ]},
  {cat:'AI & productivity', items:[
    {name:'ChatGPT',       url:'https://chat.openai.com'},
    {name:'Claude',        url:'https://claude.ai'},
    {name:'Gemini',        url:'https://gemini.google.com'},
    {name:'Copilot',       url:'https://copilot.microsoft.com'},
    {name:'Perplexity',    url:'https://www.perplexity.ai'},
  ]},
  {cat:'Video & streaming', items:[
    {name:'YouTube',       url:'https://www.youtube.com'},
    {name:'Netflix',       url:'https://www.netflix.com'},
    {name:'BBC iPlayer',   url:'https://www.bbc.co.uk/iplayer'},
    {name:'Disney+',       url:'https://www.disneyplus.com'},
    {name:'Amazon Prime',  url:'https://www.primevideo.com'},
    {name:'Apple TV+',     url:'https://tv.apple.com'},
    {name:'ITVX',          url:'https://www.itv.com'},
    {name:'Channel 4',     url:'https://www.channel4.com'},
    {name:'Twitch',        url:'https://www.twitch.tv'},
    {name:'Vimeo',         url:'https://www.vimeo.com'},
  ]},
  {cat:'Music', items:[
    {name:'Spotify',       url:'https://www.spotify.com'},
    {name:'Apple Music',   url:'https://music.apple.com'},
    {name:'YouTube Music', url:'https://music.youtube.com'},
    {name:'Deezer',        url:'https://www.deezer.com'},
    {name:'Tidal',         url:'https://tidal.com'},
    {name:'SoundCloud',    url:'https://soundcloud.com'},
    {name:'Amazon Music',  url:'https://music.amazon.co.uk'},
  ]},
  {cat:'Social & messaging', items:[
    {name:'X / Twitter',   url:'https://x.com'},
    {name:'Facebook',      url:'https://www.facebook.com'},
    {name:'Instagram',     url:'https://www.instagram.com'},
    {name:'LinkedIn',      url:'https://www.linkedin.com'},
    {name:'Reddit',        url:'https://www.reddit.com'},
    {name:'TikTok',        url:'https://www.tiktok.com'},
    {name:'WhatsApp Web',  url:'https://web.whatsapp.com'},
    {name:'Telegram',      url:'https://web.telegram.org'},
    {name:'Discord',       url:'https://discord.com'},
    {name:'Snapchat',      url:'https://www.snapchat.com'},
    {name:'Bluesky',       url:'https://bsky.app'},
    {name:'Threads',       url:'https://www.threads.net'},
  ]},
  {cat:'Cloud & productivity', items:[
    {name:'Google Drive',  url:'https://drive.google.com'},
    {name:'Gmail',         url:'https://mail.google.com'},
    {name:'Microsoft 365', url:'https://www.office.com'},
    {name:'OneDrive',      url:'https://onedrive.live.com'},
    {name:'Dropbox',       url:'https://www.dropbox.com'},
    {name:'iCloud',        url:'https://www.icloud.com'},
    {name:'Notion',        url:'https://www.notion.so'},
    {name:'Slack',         url:'https://slack.com'},
    {name:'Zoom',          url:'https://zoom.us'},
    {name:'Teams',         url:'https://teams.microsoft.com'},
    {name:'GitHub',        url:'https://github.com'},
    {name:'Figma',         url:'https://www.figma.com'},
  ]},
  {cat:'Shopping & finance', items:[
    {name:'Amazon UK',     url:'https://www.amazon.co.uk'},
    {name:'eBay UK',       url:'https://www.ebay.co.uk'},
    {name:'PayPal',        url:'https://www.paypal.com'},
    {name:'Revolut',       url:'https://www.revolut.com'},
    {name:'Monzo',         url:'https://monzo.com'},
    {name:'Wise',          url:'https://wise.com'},
  ]},
  {cat:'Gaming', items:[
    {name:'Steam',         url:'https://store.steampowered.com'},
    {name:'Epic Games',    url:'https://www.epicgames.com'},
    {name:'PlayStation',   url:'https://www.playstation.com'},
    {name:'Xbox',          url:'https://www.xbox.com'},
    {name:'Roblox',        url:'https://www.roblox.com'},
  ]},
  {cat:'News & reference', items:[
    {name:'BBC News',      url:'https://www.bbc.co.uk/news'},
    {name:'The Guardian',  url:'https://www.theguardian.com'},
    {name:'Sky News',      url:'https://news.sky.com'},
    {name:'Reuters',       url:'https://www.reuters.com'},
    {name:'The Times',     url:'https://www.thetimes.co.uk'},
    {name:'Independent',   url:'https://www.independent.co.uk'},
  ]},
];

// ── Restructure into SITE_TESTS and SSID_TESTS ────────────
// Map old MANUAL_TESTS into sections
const SITE_TESTS = [
  // Hardware & Infrastructure
  {id:1,  section:'Hardware & Infrastructure', action:'Verify all core, edge, switching and wireless hardware is installed, powered on and located as per the approved design / NI.', device:'N/A'},
  {id:2,  section:'Hardware & Infrastructure', action:'Validate devices are the correct model and physically correspond to the design intent.', device:'N/A'},
  {id:3,  section:'Hardware & Infrastructure', action:'Confirm AP placement aligns with solution type (room-based vs corridor).', device:'N/A'},
  {id:4,  section:'Hardware & Infrastructure', action:'Check all hardware deployed and firmware against the firmware register.', device:'N/A'},
  {id:5,  section:'Hardware & Infrastructure', action:'Flag any deviations or non-standard firmware to the SPOC prior to submission.', device:'N/A'},
  {id:6,  section:'Hardware & Infrastructure', action:'Verify that ALL switches are reachable via controller / SSH.', device:'N/A'},
  {id:7,  section:'Hardware & Infrastructure', action:'Confirm port roles (access/trunk) are correct and operational.', device:'N/A'},
  {id:8,  section:'Hardware & Infrastructure', action:'Verify PoE delivery for each powered device meets vendor-specific requirements.', device:'Laptop'},
  // Wired Connectivity
  {id:9,  section:'Wired Connectivity', action:'Wired: connect to Home Networking port, validate DHCP assignment and VLAN tagging (per switch).', device:'Laptop'},
  {id:10, section:'Wired Connectivity', action:'Wired Home Network: run packet loss tests.', device:'Laptop'},
  {id:11, section:'Wired Connectivity', action:'Wired: connect to service port, validate DHCP assignment and VLAN tagging (per switch).', device:'Laptop'},
  {id:12, section:'Wired Connectivity', action:'Wired Service port: run packet loss tests.', device:'Laptop'},
  // DHCP & DNS
  {id:13, section:'DHCP & DNS', action:'Verify DHCP pool sizes are correctly configured for the expected device count per VLAN. Confirm no risk of pool exhaustion.', device:'N/A'},
  {id:14, section:'DHCP & DNS', action:'Confirm clients receive the correct DNS server addresses via DHCP on each VLAN/SSID.', device:'Laptop'},
  {id:15, section:'DHCP & DNS', action:'Verify DNS resolution works for both internal hostnames and external domains (e.g. google.com, bbc.co.uk) from each SSID.', device:'Laptop'},
  {id:16, section:'DHCP & DNS', action:'Confirm the default gateway is reachable (ping test) from each VLAN/SSID.', device:'Laptop'},
  // MTU & QoS
  {id:17, section:'MTU & QoS', action:'Run MTU path discovery test to confirm no fragmentation issues on the WAN path (test with 1500 byte packets, no-fragment flag).', device:'Laptop'},
  {id:18, section:'MTU & QoS', action:'Verify QoS / traffic shaping policies are applied correctly — confirm per-user or per-SSID bandwidth limits are enforced.', device:'Laptop'},
  // Wireless (Site-wide)
  {id:19, section:'Wireless (Site-wide)', action:'Verify each required SSID is visible and aligned to the NI or Netbox.', device:'Laptop / Tablet'},
  {id:20, section:'Wireless (Site-wide)', action:'Confirm AP channel and transmit power settings match the design — verify APs are not causing co-channel interference.', device:'N/A'},
  {id:21, section:'Wireless (Site-wide)', action:'Verify band steering is operating correctly — dual-band capable devices should prefer 5GHz.', device:'Laptop / Tablet'},
  {id:22, section:'Wireless (Site-wide)', action:'Confirm active authenticated sessions are visible in Starship for the test device used during portal testing.', device:'N/A'},
  {id:23, section:'Wireless (Site-wide)', action:'Verify fast roaming (802.11r) is operational — confirm seamless handoff between APs with minimal packet loss whilst moving.', device:'Laptop'},
  {id:24, section:'Wireless (Site-wide)', action:'Run packet loss tests whilst walking the corridor to confirm minimal packet loss whilst roaming.', device:'Laptop'},
  // Security
  {id:25, section:'Security', action:'Verify client isolation on Guest and PAYG SSIDs — confirm wireless clients cannot communicate directly with each other.', device:'Two laptops / devices'},
  {id:26, section:'Security', action:'Verify VLAN segregation — confirm traffic from Guest/resident VLANs cannot reach the management VLAN or other restricted VLANs.', device:'Laptop'},
  {id:27, section:'Security', action:'Confirm management interfaces (APs, switches, controllers) are NOT accessible from resident-facing SSIDs.', device:'Laptop'},
  // Coverage & Survey
  {id:28, section:'Coverage & Survey', action:'Where an Ekahau survey is required, confirm the Ekahau has been completed.', device:'N/A'},
  {id:29, section:'Coverage & Survey', action:'Within Ekahau, update AP locations to reflect actual installed positions and attach close-up and far photos of each AP.', device:'N/A'},
  {id:30, section:'Coverage & Survey', action:'Check for any obvious wireless coverage gaps in line with the design.', device:'N/A'},
  // Monitoring & Alerting
  {id:31, section:'Monitoring & Alerting', action:'Confirm all deployed devices are visible in Zabbix and that SNMP polling and basic alerting is functional.', device:'N/A'},
  {id:32, section:'Monitoring & Alerting', action:'Trigger a deliberate fault (e.g. disconnect a device or interface) and confirm a Zabbix alert fires within the expected SLA window.', device:'N/A'},
  {id:33, section:'Monitoring & Alerting', action:'Confirm syslog messages are being received by the logging server from all deployed devices.', device:'N/A'},
  {id:34, section:'Monitoring & Alerting', action:'Verify NTP synchronisation — confirm all deployed devices are synced to the correct time source and clocks are accurate.', device:'N/A'},
  {id:35, section:'Monitoring & Alerting', action:'Confirm all deployed devices are visible on any relevant vendor controllers.', device:'N/A'},
  {id:36, section:'Monitoring & Alerting', action:'Update the device inventory with the live status so it matches the deployed environment.', device:'N/A'},
  // Resilience
  {id:37, section:'Resilience', action:'Execute the agreed failover test (link, router or power failover) and confirm service continuity.', device:'N/A'},
  {id:38, section:'Resilience', action:'Where a secondary WAN / SIM failover is configured, confirm automatic failover and failback operates correctly.', device:'N/A'},
];

// Per-SSID tests — repeated for each SSID tested
const SSID_TESTS = [
  {id:101, action:'Connect to this SSID and confirm successful association.', device:'Laptop / Tablet'},
  {id:102, action:'Verify the captive portal loads correctly and redirects over HTTPS with a valid trusted certificate — no browser warnings.', device:'Laptop / Tablet'},
  {id:103, action:'Follow on-site instructions to register / authenticate on the Wifinity network via this SSID.', device:'Laptop / Tablet'},
  {id:104, action:'Where applicable, verify voucher/code redemption flow completes successfully end-to-end.', device:'Laptop / Tablet'},
  {id:105, action:'Where MAC bypass is configured, verify whitelisted devices connect without being redirected to the captive portal.', device:'Laptop / Tablet'},
  {id:106, action:'Verify session timeout — confirm sessions expire after the configured period and re-authentication is required.', device:'Laptop / Tablet'},
  {id:107, action:'Run speed test on this SSID and confirm ≥90% of contracted package speed is achieved. Record result in Speed Test tab.', device:'Laptop / Tablet'},
  {id:108, action:'Run connectivity check on this SSID and confirm ≥90% of services are reachable. Record result in Connectivity tab.', device:'Laptop / Tablet'},
  {id:109, action:'Confirm DHCP lease is correctly assigned on this SSID — verify correct IP range, gateway, and DNS servers.', device:'Laptop / Tablet'},
  {id:110, action:'Verify traffic on this SSID is correctly tagged to the expected VLAN.', device:'Laptop'},
];

const MANUAL_TESTS = SITE_TESTS; // alias used throughout

// SSID_TESTS are all per-SSID; SITE_TESTS are all global
const WIRELESS_TEST_IDS = new Set(SSID_TESTS.map(t => t.id));

// ═══════════════════════════════════════════════════════════
// STATE
// ═══════════════════════════════════════════════════════════

let connResults = {}, connMs = {}, speedResults = {}, manualResults = {}, lastRunTime = null;
let activeFilter = 'all';
let bespokeTests = [];
let customServices = [];
let bespokeIdCounter = 1000;
let ssidList = [];

// Per-SSID results: { [ssid]: { speed: {}, conn: {}, connMs: {}, manual: {} } }
let ssidResults = {};
let activeSpeedSSID  = null;
let activeConnSSID   = null;
let activeManualSSID = null;

const SSID_PRESETS = [
  'Home Networking', 'Guest', 'Corporate', 'Services',
  'Sign Up / PAYG', 'Staff', 'IoT', 'Management'
];

function buildSSIDPresets() {
  const el = document.getElementById('ssid-presets');
  SSID_PRESETS.forEach(name => {
    const btn = document.createElement('button');
    btn.className = 'ssid-preset-btn';
    btn.id = 'ssid-preset-' + name.replace(/\W+/g,'');
    btn.textContent = name;
    btn.onclick = () => {
      if (ssidList.includes(name)) { removeSSID(name); } else { addSSID(name); }
    };
    el.appendChild(btn);
  });
}

function addSSID(name) {
  name = name.trim();
  if (!name || ssidList.includes(name)) return;
  ssidList.push(name);
  if (!ssidResults[name]) ssidResults[name] = { speed: {}, conn: {}, connMs: {}, manual: {} };
  renderSSIDChips();
  renderAllSSIDSwitchers();
  const errEl = document.getElementById('err-ssid');
  if (errEl) errEl.classList.remove('show');
  const presetBtn = document.getElementById('ssid-preset-' + name.replace(/\W+/g,''));
  if (presetBtn) presetBtn.classList.add('selected');
  updateLocks();
}

function removeSSID(name) {
  ssidList = ssidList.filter(s => s !== name);
  delete ssidResults[name];
  if (activeSpeedSSID  === name) activeSpeedSSID  = ssidList[0] || null;
  if (activeConnSSID   === name) activeConnSSID   = ssidList[0] || null;
  if (activeManualSSID === name) activeManualSSID = ssidList[0] || null;
  renderSSIDChips();
  renderAllSSIDSwitchers();
  const presetBtn = document.getElementById('ssid-preset-' + name.replace(/\W+/g,''));
  if (presetBtn) presetBtn.classList.remove('selected');
  updateLocks();
}

function renderSSIDChips() {
  const el = document.getElementById('ssid-chips');
  el.innerHTML = '';
  ssidList.forEach(name => {
    const chip = document.createElement('span');
    chip.className = 'ssid-chip';
    chip.innerHTML = escHtml(name) + '<button onclick="removeSSID(\'' + name.replace(/'/g,"\\'") + '\')" title="Remove">✕</button>';
    el.appendChild(chip);
  });
}

function renderAllSSIDSwitchers() {
  if (!activeSpeedSSID  && ssidList.length) activeSpeedSSID  = ssidList[0];
  if (!activeConnSSID   && ssidList.length) activeConnSSID   = ssidList[0];
  if (!activeManualSSID && ssidList.length) activeManualSSID = ssidList[0];
  renderSSIDSwitcher('speed-ssid-switcher',  'Testing SSID:',  ssidList, activeSpeedSSID,  'setSpeedSSID',  'speed');
  renderSSIDSwitcher('conn-ssid-switcher',   'Testing SSID:',  ssidList, activeConnSSID,   'setConnSSID',   'conn');
  renderSSIDSwitcher('manual-ssid-switcher', 'Wireless SSID:', ssidList, activeManualSSID, 'setManualSSID', 'manual');
  refreshWirelessRows();
}

function renderSSIDSwitcher(containerId, label, ssids, activeSSID, setFn, type) {
  const el = document.getElementById(containerId);
  if (!el) return;
  el.innerHTML = '<span class="ssid-switcher-label">' + label + '</span>';
  if (!ssids.length) {
    el.innerHTML += '<span class="ssid-switcher-empty">Add SSIDs on Site Info tab first</span>';
    return;
  }
  ssids.forEach(name => {
    const r   = ssidResults[name] || {};
    const hasData = type === 'speed'  ? !!(r.speed && r.speed.download)
                  : type === 'conn'   ? !!(r.conn && Object.keys(r.conn).length)
                  : !!(r.manual && Object.keys(r.manual).length);
    const btn = document.createElement('button');
    btn.className = 'ssid-tab' + (name === activeSSID ? ' active' : '');
    btn.innerHTML = escHtml(name) + '<span class="ssid-done' + (hasData ? ' has-data' : '') + '"></span>';
    btn.onclick = () => { window[setFn](name); };
    el.appendChild(btn);
  });
}

function setSpeedSSID(name) {
  activeSpeedSSID = name;
  // Load this SSID's speed results into the display
  const r = (ssidResults[name] && ssidResults[name].speed) || {};
  setSp('dl',  r.download || null); setSpBar('dl',  r.download ? Math.min(100, parseFloat(r.download)) : 0); setSpStatus('dl',  r.dlStatus  || '');
  setSp('ul',  r.upload   || null); setSpBar('ul',  r.upload   ? Math.min(100, parseFloat(r.upload)/50*100) : 0); setSpStatus('ul',  r.ulStatus  || '');
  setSp('lat', r.latency  || null); setSpBar('lat', r.latency  ? Math.max(0, 100-r.latency*0.8) : 0); setSpStatus('lat', r.latStatus || '');
  setSp('jit', r.jitter   || null); setSpBar('jit', r.jitter   ? Math.max(0, 100-r.jitter*3)   : 0); setSpStatus('jit', r.jitStatus || '');
  document.getElementById('speed-prog').style.width = r.download ? '100%' : '0%';
  document.getElementById('pkg-check').style.display = 'none';
  if (r.download) checkPackageTolerance();
  renderSSIDSwitcher('speed-ssid-switcher', 'Testing SSID:', ssidList, activeSpeedSSID, 'setSpeedSSID', 'speed');
}

function setConnSSID(name) {
  activeConnSSID = name;
  // Reset dot states then apply saved results for this SSID
  const r = (ssidResults[name] && ssidResults[name].conn)   || {};
  const m = (ssidResults[name] && ssidResults[name].connMs) || {};
  const all = SERVICES.flatMap(c => c.items);
  all.forEach(s => {
    const state = r[s.name] || 'pending';
    const ms    = m[s.name] || null;
    setDotDisplay(s.name, state, ms);
  });
  updateConnPillsFrom(r);
  renderSSIDSwitcher('conn-ssid-switcher', 'Testing SSID:', ssidList, activeConnSSID, 'setConnSSID', 'conn');
}

function setManualSSID(name) {
  activeManualSSID = name;
  renderSSIDSwitcher('manual-ssid-switcher', 'Active SSID:', ssidList, activeManualSSID, 'setManualSSID', 'manual');
  buildSSIDTests();
  refreshWirelessRows();
  updateManualCounts();
}

// Set dot purely for display (doesn't write to global connResults)
function setDotDisplay(name, state, ms) {
  const id   = slug(name);
  const dot  = document.getElementById('dot-' + id);
  const card = document.getElementById('card-' + id);
  const msEl = document.getElementById('ms-' + id);
  if (dot)  { dot.className = 'dot ' + state; }
  if (card) { card.className = 'svc-card ' + (state === 'pending' ? '' : state); card.setAttribute('data-status', state); }
  if (msEl) msEl.textContent = ms ? ms + 'ms' : '';
}

function updateConnPillsFrom(r) {
  const ok   = Object.values(r).filter(v => v === 'ok').length;
  const slow = Object.values(r).filter(v => v === 'slow').length;
  const fail = Object.values(r).filter(v => v === 'fail').length;
  let h = '';
  if (ok)   h += '<span class="pill pill-ok">'   + ok   + ' ok</span>';
  if (slow) h += '<span class="pill pill-slow">' + slow + ' slow</span>';
  if (fail) h += '<span class="pill pill-fail">' + fail + ' fail</span>';
  document.getElementById('conn-pills').innerHTML = h;
}

// Wireless rows show/hide per-SSID results
function refreshWirelessRows() {
  const ssid = activeManualSSID;
  const r = ssid && ssidResults[ssid] ? (ssidResults[ssid].manual || {}) : {};
  SSID_TESTS.forEach(t => {
    const saved = r[t.id] || {};
    const sel   = document.getElementById('pf-' + t.id);
    const notes = document.getElementById('notes-' + t.id);
    const naCb  = document.getElementById('na-' + t.id);
    const tr    = document.getElementById('tr-' + t.id);
    if (!sel) return;
    const pf = saved.pf || '';
    const na = saved.na || false;
    sel.value = pf;
    sel.className = 'pf-select ' + (na ? 'na' : pf.toLowerCase());
    sel.disabled = na;
    if (naCb) { naCb.checked = na; }
    if (tr) { tr.classList.toggle('na-row', na); }
    if (notes) notes.value = saved.notes || '';
    if (saved.photos && saved.photos.length) renderThumbs(t.id, saved.photos);
    else { const c = document.getElementById('photo-thumbs-' + t.id); if (c) c.innerHTML = ''; }
  });
  updateSSIDCounts();
}

function updateSSIDCounts() {
  const ssid = activeManualSSID;
  const r = ssid && ssidResults[ssid] ? (ssidResults[ssid].manual || {}) : {};
  let pass = 0, fail = 0, na = 0;
  SSID_TESTS.forEach(t => {
    const store = r[t.id] || {};
    if (store.na) na++;
    else if (store.pf === 'Pass') pass++;
    else if (store.pf === 'Fail') fail++;
  });
  const pc = document.getElementById('ssid-pass-count');
  const fc = document.getElementById('ssid-fail-count');
  const nc = document.getElementById('ssid-na-count');
  if (pc) pc.textContent = pass;
  if (fc) fc.textContent = fail;
  if (nc) nc.textContent = na;
}

// ═══════════════════════════════════════════════════════════
// SITE INFO VALIDATION
// ═══════════════════════════════════════════════════════════

const REQUIRED_FIELDS = [
  { id: 'f-tester',  err: 'err-tester' },
  { id: 'f-company', err: 'err-company' },
  { id: 'f-site',    err: 'err-site' },
  { id: 'f-siteid',  err: 'err-siteid' },
  { id: 'f-date',    err: 'err-date' },
  { id: 'f-package', err: 'err-package' },
  { id: 'f-email',   err: 'err-email' },
  { id: 'f-device',  err: 'err-device' },
  { id: 'f-browser', err: 'err-browser' },
];

function clearFieldError(fieldId) {
  const el = document.getElementById(fieldId);
  if (el) el.classList.remove('invalid');
}

function siteInfoComplete() {
  return true;
}

function updateLocks() {
  ['lock-speed', 'lock-conn', 'lock-manual', 'lock-ssid', 'lock-summary'].forEach(id => {
    document.getElementById(id).classList.remove('visible');
  });
}

function validateAndProceed() {
  switchTab('tab-manual', document.querySelectorAll('.tab')[1]);
}

function switchTab(panelId, btn, skipValidation) {
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById(panelId).classList.add('active');
  btn.classList.add('active');
  if (panelId === 'tab-summary') buildSummary();
  if (panelId === 'tab-ssid') { buildSSIDTests(); refreshWirelessRows(); }
  updateLocks();
  renderAllSSIDSwitchers();
}

// ═══════════════════════════════════════════════════════════
// SERVICE CONNECTIVITY
// ═══════════════════════════════════════════════════════════

function buildSvcUI() {
  const el = document.getElementById('svc-categories');
  el.innerHTML = '';
  SERVICES.forEach(cat => {
    const lbl = document.createElement('div');
    lbl.className = 'cat-label';
    lbl.setAttribute('data-cat', cat.cat);
    lbl.textContent = cat.cat;
    el.appendChild(lbl);
    const grid = document.createElement('div');
    grid.className = 'svc-grid';
    grid.setAttribute('data-cat', cat.cat);
    cat.items.forEach(svc => {
      const host = new URL(svc.url).hostname;
      const id = slug(svc.name);
      const fav = 'https://www.google.com/s2/favicons?sz=32&domain=' + host;
      const div = document.createElement('div');
      div.className = 'svc-card';
      div.id = 'card-' + id;
      div.setAttribute('data-name', svc.name.toLowerCase());
      div.setAttribute('data-host', host.toLowerCase());
      div.setAttribute('data-status', 'pending');
      div.innerHTML =
        '<div class="fav"><img src="' + fav + '" alt="" loading="lazy" onerror="this.style.visibility=\'hidden\'"></div>' +
        '<div class="svc-info"><div class="svc-name">' + svc.name + '</div><div class="svc-host">' + host + '</div><div class="svc-ms" id="ms-' + id + '"></div></div>' +
        '<div class="dot" id="dot-' + id + '"></div>';
      grid.appendChild(div);
    });
    el.appendChild(grid);
  });
}

function slug(s) { return s.toLowerCase().replace(/[^a-z0-9]/g,''); }

function setDot(name, state, ms) {
  // Legacy function kept for restore-from-URL compat — writes to global connResults
  setDotDisplay(name, state, ms);
  connResults[name] = state;
  if (ms) connMs[name] = ms;
  applyFilters();
}

function setFilter(f, btn) {
  activeFilter = f;
  document.querySelectorAll('.fbtn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  applyFilters();
}

function addCustomService() {
  if (!siteInfoComplete()) return;
  const nameEl = document.getElementById('cust-svc-name');
  const urlEl  = document.getElementById('cust-svc-url');
  let name = nameEl.value.trim();
  let url  = urlEl.value.trim();
  if (!name || !url) { showToast('Please enter a name and URL'); return; }
  if (!/^https?:\/\//i.test(url)) url = 'https://' + url;
  try { new URL(url); } catch(e) { showToast('Invalid URL'); return; }
  customServices.push({ name, url });
  // show label
  document.getElementById('custom-svc-label').style.display = '';
  // add card to grid
  const grid = document.getElementById('custom-svc-grid');
  const host = new URL(url).hostname;
  const id   = 'cust-' + slug(name + url);
  const fav  = 'https://www.google.com/s2/favicons?sz=32&domain=' + host;
  const div  = document.createElement('div');
  div.className = 'svc-card';
  div.id = 'card-' + id;
  div.setAttribute('data-name', name.toLowerCase());
  div.setAttribute('data-host', host.toLowerCase());
  div.setAttribute('data-status', 'pending');
  div.setAttribute('data-custom', '1');
  div.innerHTML =
    '<div class="fav"><img src="' + fav + '" alt="" loading="lazy" onerror="this.style.visibility=\'hidden\'"></div>' +
    '<div class="svc-info">' +
      '<div class="svc-name">' + escHtml(name) + ' <span class="bespoke-badge">custom</span></div>' +
      '<div class="svc-host">' + host + '</div>' +
      '<div class="svc-ms" id="ms-' + id + '"></div>' +
    '</div>' +
    '<div class="dot pending" id="dot-' + id + '"></div>';
  grid.appendChild(div);
  nameEl.value = ''; urlEl.value = '';
  // immediately probe it
  probe({ url }).then(r => {
    const dot  = document.getElementById('dot-' + id);
    const card = document.getElementById('card-' + id);
    const msEl = document.getElementById('ms-' + id);
    if (dot)  dot.className = 'dot ' + r.state;
    if (card) { card.className = 'svc-card ' + r.state; card.setAttribute('data-status', r.state); }
    if (msEl) msEl.textContent = r.ms + 'ms';
    // Write to active SSID store if set, else global fallback
    if (activeConnSSID && ssidResults[activeConnSSID]) {
      ssidResults[activeConnSSID].conn[name]   = r.state;
      ssidResults[activeConnSSID].connMs[name] = r.ms;
    } else {
      connResults[name] = r.state;
      connMs[name] = r.ms;
    }
    updateConnPills();
    applyFilters();
  });
  showToast(name + ' added — probing…');
}

function applyFilters() {
  const search = document.getElementById('svcSearch').value.toLowerCase().trim();
  document.querySelectorAll('.svc-card').forEach(card => {
    const status = card.getAttribute('data-status') || 'pending';
    const match = activeFilter === 'all' || status === activeFilter;
    const srch  = !search || card.getAttribute('data-name').includes(search) || card.getAttribute('data-host').includes(search);
    card.classList.toggle('hidden', !match || !srch);
  });
  document.querySelectorAll('.cat-label[data-cat]').forEach(lbl => {
    const cat = lbl.getAttribute('data-cat');
    const grid = document.querySelector('.svc-grid[data-cat="' + cat + '"]');
    if (!grid) return;
    const any = Array.from(grid.querySelectorAll('.svc-card')).some(c => !c.classList.contains('hidden'));
    lbl.style.display = any ? '' : 'none';
    grid.style.display = any ? '' : 'none';
  });
  // custom services label visibility
  const custGrid = document.getElementById('custom-svc-grid');
  const custLabel = document.getElementById('custom-svc-label');
  if (custGrid && custLabel && customServices.length > 0) {
    const any = Array.from(custGrid.querySelectorAll('.svc-card')).some(c => !c.classList.contains('hidden'));
    custLabel.style.display = any ? '' : 'none';
    custGrid.style.display = any ? '' : 'none';
  }
}

function probe(svc) {
  return new Promise(resolve => {
    const host = new URL(svc.url).hostname;
    const t0 = performance.now();
    const img = new Image();
    const timer = setTimeout(() => { img.src = ''; resolve({state:'fail', ms:6000}); }, 6000);
    img.onload = img.onerror = () => {
      clearTimeout(timer);
      const ms = Math.round(performance.now() - t0);
      resolve({ state: ms > 3000 ? 'slow' : 'ok', ms });
    };
    img.src = 'https://www.google.com/s2/favicons?sz=16&domain=' + host + '&_=' + Date.now();
  });
}

async function runConnectivity() {
  if (!siteInfoComplete()) return;
  const ssid = activeConnSSID;
  if (!ssid) { showToast('Add at least one SSID on Site Info first'); return; }
  const btn = document.getElementById('runConnBtn');
  const icon = document.getElementById('runConnIcon');
  btn.disabled = true;
  icon.innerHTML = '<span class="spin">&#8635;</span>';
  // Reset display
  const all = SERVICES.flatMap(c => c.items);
  all.forEach(s => setDotDisplay(s.name, 'pending', null));
  document.getElementById('conn-pills').innerHTML = '';
  const prog = document.getElementById('conn-prog');
  prog.style.width = '0%';
  if (!ssidResults[ssid]) ssidResults[ssid] = { speed: {}, conn: {}, connMs: {}, manual: {} };
  ssidResults[ssid].conn   = {};
  ssidResults[ssid].connMs = {};
  let done = 0;
  const BATCH = 8;
  for (let i = 0; i < all.length; i += BATCH) {
    await Promise.all(all.slice(i, i + BATCH).map(async svc => {
      const r = await probe(svc);
      ssidResults[ssid].conn[svc.name]   = r.state;
      ssidResults[ssid].connMs[svc.name] = r.ms;
      setDotDisplay(svc.name, r.state, r.ms);
      done++;
      prog.style.width = Math.round(done / all.length * 100) + '%';
      document.getElementById('conn-meta').textContent = done + ' / ' + all.length;
    }));
  }
  updateConnPillsFrom(ssidResults[ssid].conn);
  lastRunTime = new Date();
  document.getElementById('conn-meta').textContent = 'Done — ' + lastRunTime.toLocaleTimeString();
  renderSSIDSwitcher('conn-ssid-switcher', 'Testing SSID:', ssidList, activeConnSSID, 'setConnSSID', 'conn');
  btn.disabled = false;
  icon.textContent = '▶';
}

function updateConnPills() {
  const r = activeConnSSID && ssidResults[activeConnSSID] ? (ssidResults[activeConnSSID].conn || {}) : connResults;
  updateConnPillsFrom(r);
}

// ═══════════════════════════════════════════════════════════
// SPEED TEST
// ═══════════════════════════════════════════════════════════

function setSp(id, val) { document.getElementById('sp-' + id).textContent = val === null ? '—' : val; }
function setSpStatus(id, t) { document.getElementById('st-' + id).textContent = t; }
function setSpBar(id, pct) { document.getElementById('bar-' + id).style.width = Math.min(100, pct) + '%'; }
function splog(t) { document.getElementById('speed-log').textContent = t; }
const sleep = ms => new Promise(r => setTimeout(r, ms));

async function measureLatency() {
  // Latency is now derived inside measureDownload — this is a no-op placeholder
  // kept so the call order in runSpeedTest doesn't need changing.
  document.getElementById('speed-prog').style.width = '30%';
}

const DL_URLS = [
  'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js',
  'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js',
  'https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.11.1/math.js',
];

async function measureDownload() {
  splog('Measuring download & latency…');
  let totalBytes = 0, totalMs = 0;
  const ttfbSamples = [];

  for (const baseUrl of DL_URLS) {
    const url = baseUrl + '?_=' + Date.now();
    try {
      // Mark before fetch
      const markName = 'dl_start_' + Date.now();
      performance.mark && performance.mark(markName);
      const t0 = performance.now();

      const res = await fetch(url, { cache: 'no-store' });

      // Time to first byte: read first chunk then rest separately
      let firstByteMs = null;
      let totalBodyBytes = 0;

      if (res.body && res.body.getReader) {
        const reader = res.body.getReader();
        let firstChunk = true;
        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          if (firstChunk) {
            firstByteMs = Math.round(performance.now() - t0);
            firstChunk = false;
          }
          totalBodyBytes += value.byteLength;
        }
      } else {
        const buf = await res.arrayBuffer();
        totalBodyBytes = buf.byteLength;
        firstByteMs = null;
      }

      const totalMs_file = performance.now() - t0;

      // Try resource timing API for more accurate TTFB
      if (performance.getEntriesByName) {
        const entries = performance.getEntriesByName(url);
        if (entries && entries.length > 0) {
          const e = entries[entries.length - 1];
          if (e.responseStart > 0 && e.requestStart > 0) {
            const ttfb = Math.round(e.responseStart - e.requestStart);
            if (ttfb > 0 && ttfb < 5000) ttfbSamples.push(ttfb);
          }
        }
      }
      // Fallback: use firstByteMs from streaming read
      if (ttfbSamples.length === 0 && firstByteMs !== null && firstByteMs > 0 && firstByteMs < 5000) {
        ttfbSamples.push(firstByteMs);
      }

      totalBytes += totalBodyBytes;
      totalMs    += totalMs_file;

      const mbps = ((totalBodyBytes * 8) / (totalMs_file / 1000) / 1e6).toFixed(1);
      setSp('dl', mbps);
      setSpBar('dl', Math.min(100, parseFloat(mbps)));
    } catch(e) {}
  }

  // ── Download result ──────────────────────────────────────
  const avg = totalMs > 0 ? ((totalBytes * 8) / (totalMs / 1000) / 1e6).toFixed(1) : null;
  if (avg) {
    setSp('dl', avg); setSpBar('dl', Math.min(100, parseFloat(avg)));
    const f = parseFloat(avg);
    setSpStatus('dl', f > 100 ? 'Gigabit+' : f > 50 ? 'Excellent' : f > 20 ? 'Good' : f > 5 ? 'Fair' : 'Slow');
    speedResults.download = avg;
  } else {
    setSp('dl', null); setSpStatus('dl', 'Error');
  }

  // ── Latency & jitter — dedicated probes ──────────────────
  // Fire 8 small sequential requests and measure wall-clock RTT.
  // Use tiny unique URLs so each gets a fresh TCP+TLS connection where possible.
  // We pick a small JS file so even slow networks get a response quickly.
  splog('Measuring latency & jitter…');

  // Use image beacon timing — same technique as the connectivity check.
  // Tiny favicons (~1KB) mean timing is dominated by RTT, not transfer.
  // Rotate across different domains to avoid persistent connections skewing results.
  const PING_HOSTS = [
    'www.google.com',
    'www.cloudflare.com',
    'www.microsoft.com',
    'www.apple.com',
    'www.amazon.co.uk',
    'www.bbc.co.uk',
    'www.youtube.com',
    'github.com',
  ];

  const rttSamples = [];

  function pingHost(host) {
    return new Promise(resolve => {
      const t0 = performance.now();
      const img = new Image();
      const timer = setTimeout(() => { img.src = ''; resolve(null); }, 3000);
      img.onload = img.onerror = () => {
        clearTimeout(timer);
        const rtt = Math.round(performance.now() - t0);
        resolve(rtt);
      };
      img.src = 'https://www.google.com/s2/favicons?sz=16&domain=' + host + '&_=' + Date.now();
    });
  }

  for (let i = 0; i < PING_HOSTS.length; i++) {
    const rtt = await pingHost(PING_HOSTS[i]);
    if (rtt !== null && rtt > 0 && rtt < 3000) rttSamples.push(rtt);
    await sleep(60);
  }

  if (rttSamples.length >= 2) {
    rttSamples.sort((a, b) => a - b);
    // Trim the single slowest outlier
    const trimmed = rttSamples.length >= 4 ? rttSamples.slice(0, rttSamples.length - 1) : rttSamples;
    const lat = Math.round(trimmed.reduce((a, b) => a + b, 0) / trimmed.length);
    const jit = Math.round(trimmed[trimmed.length - 1] - trimmed[0]);

    setSp('lat', lat); setSpBar('lat', Math.max(0, 100 - lat * 0.8));
    setSpStatus('lat', lat < 30 ? 'Excellent' : lat < 80 ? 'Good' : lat < 200 ? 'Fair' : 'High latency');
    setSp('jit', jit); setSpBar('jit', Math.max(0, 100 - jit * 3));
    setSpStatus('jit', jit < 10 ? 'Stable' : jit < 30 ? 'Moderate' : 'Unstable');
    speedResults.latency = lat;
    speedResults.jitter  = jit;
  } else if (ttfbSamples.length >= 1) {
    ttfbSamples.sort((a, b) => a - b);
    const lat = Math.round(ttfbSamples.reduce((a, b) => a + b, 0) / ttfbSamples.length);
    setSp('lat', lat); setSpBar('lat', Math.max(0, 100 - lat * 0.8));
    setSpStatus('lat', lat < 30 ? 'Excellent' : lat < 80 ? 'Good' : lat < 200 ? 'Fair' : 'High latency');
    setSp('jit', '—'); setSpStatus('jit', 'Insufficient samples');
    speedResults.latency = lat;
    speedResults.jitter  = null;
  } else {
    setSp('lat', '—'); setSpStatus('lat', 'Unavailable');
    setSp('jit', '—'); setSpStatus('jit', 'Unavailable');
    speedResults.latency = null;
    speedResults.jitter  = null;
  }

  document.getElementById('speed-prog').style.width = '65%';
}

async function measureUpload() {
  splog('Measuring upload…');

  // Strategy 1: WebRTC peer connection send-bandwidth estimation
  // Creates a loopback data channel and saturates it, reading stats
  const rtcResult = await tryWebRTCUpload();
  if (rtcResult !== null) {
    const f = parseFloat(rtcResult);
    setSp('ul', rtcResult);
    setSpBar('ul', Math.min(100, f / 50 * 100));
    setSpStatus('ul', f > 50 ? 'Excellent' : f > 20 ? 'Good' : f > 5 ? 'Fair' : 'Slow');
    speedResults.upload = rtcResult;
    return;
  }

  // Strategy 2: Parallel download saturation proxy
  // Measures how quickly we can push data through parallel XHR reads —
  // a reasonable proxy for upload capacity on symmetric links.
  splog('Estimating upload via link saturation…');
  const satResult = await trySaturationUpload();
  if (satResult !== null) {
    const f = parseFloat(satResult);
    setSp('ul', satResult);
    setSpBar('ul', Math.min(100, f / 50 * 100));
    setSpStatus('ul', f > 50 ? 'Excellent' : f > 20 ? 'Good' : f > 5 ? 'Fair' : 'Slow');
    speedResults.upload = satResult;
    return;
  }

  setSp('ul', 'N/A');
  setSpStatus('ul', 'Unavailable on this network');
  speedResults.upload = null;
}

async function tryWebRTCUpload() {
  // Uses a WebRTC loopback peer connection to measure data channel throughput
  if (typeof RTCPeerConnection === 'undefined') return null;
  return new Promise(resolve => {
    const timeout = setTimeout(() => { cleanup(); resolve(null); }, 8000);
    let pc1, pc2, dc, bytesSent = 0, t0;
    const DURATION = 3000; // measure for 3 seconds
    const CHUNK = 16384;   // 16 KB chunks

    function cleanup() {
      clearTimeout(timeout);
      try { dc && dc.close(); pc1 && pc1.close(); pc2 && pc2.close(); } catch(e) {}
    }

    try {
      const cfg = { iceServers: [] };
      pc1 = new RTCPeerConnection(cfg);
      pc2 = new RTCPeerConnection(cfg);

      // Wire ICE candidates between the two local peers
      pc1.onicecandidate = e => { if (e.candidate) pc2.addIceCandidate(e.candidate).catch(()=>{}); };
      pc2.onicecandidate = e => { if (e.candidate) pc1.addIceCandidate(e.candidate).catch(()=>{}); };

      dc = pc1.createDataChannel('upload', { ordered: false, maxRetransmits: 0 });

      dc.onopen = () => {
        t0 = performance.now();
        const chunk = new Uint8Array(CHUNK);
        crypto.getRandomValues(chunk);

        function pump() {
          const elapsed = performance.now() - t0;
          if (elapsed >= DURATION) {
            const mbps = ((bytesSent * 8) / (elapsed / 1000) / 1e6).toFixed(1);
            cleanup();
            resolve(parseFloat(mbps) > 0.1 ? mbps : null);
            return;
          }
          try {
            while (dc.bufferedAmount < CHUNK * 8) {
              dc.send(chunk);
              bytesSent += CHUNK;
            }
          } catch(e) {}
          setTimeout(pump, 10);
        }
        pump();
      };

      dc.onerror = () => { cleanup(); resolve(null); };

      pc2.ondatachannel = e => { e.channel.onmessage = () => {}; };

      pc1.createOffer()
        .then(o => pc1.setLocalDescription(o))
        .then(() => pc2.setRemoteDescription(pc1.localDescription))
        .then(() => pc2.createAnswer())
        .then(a => pc2.setLocalDescription(a))
        .then(() => pc1.setRemoteDescription(pc2.localDescription))
        .catch(() => { cleanup(); resolve(null); });

    } catch(e) { cleanup(); resolve(null); }
  });
}

async function trySaturationUpload() {
  // Saturates the download link with 6 parallel large fetches and uses
  // the achieved throughput as a conservative upload proxy.
  // Only useful as a fallback — labelled as estimated.
  try {
    const url = 'https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.11.1/math.js';
    const t0 = performance.now();
    const fetches = Array.from({length: 4}, () =>
      fetch(url + '?_=' + Math.random(), { cache: 'no-store' }).then(r => r.arrayBuffer())
    );
    const results = await Promise.all(fetches);
    const ms = performance.now() - t0;
    const totalBytes = results.reduce((s, b) => s + b.byteLength, 0);
    const mbps = ((totalBytes * 8) / (ms / 1000) / 1e6).toFixed(1);
    setSpStatus('ul', 'Estimated (no upload endpoint)');
    return parseFloat(mbps) > 0.1 ? mbps : null;
  } catch(e) { return null; }
}

async function runSpeedTest() {
  if (!siteInfoComplete()) return;
  const ssid = activeSpeedSSID;
  if (!ssid) { showToast('Add at least one SSID on Site Info first'); return; }
  const btn = document.getElementById('runSpeedBtn');
  const icon = document.getElementById('runSpeedIcon');
  btn.disabled = true;
  icon.innerHTML = '<span class="spin">&#8635;</span>';
  speedResults = {};
  ['dl','ul','lat','jit'].forEach(id => { setSp(id, null); setSpBar(id, 0); setSpStatus(id, ''); });
  document.getElementById('speed-prog').style.width = '5%';
  document.getElementById('pkg-check').style.display = 'none';
  try {
    await measureDownload();
    await measureLatency();
    await measureUpload();
    document.getElementById('speed-prog').style.width = '100%';
    splog('Complete — ' + new Date().toLocaleTimeString());
    checkPackageTolerance();
    // Save results to this SSID
    if (!ssidResults[ssid]) ssidResults[ssid] = { speed: {}, conn: {}, connMs: {}, manual: {} };
    ssidResults[ssid].speed = {
      download: speedResults.download, upload: speedResults.upload,
      latency: speedResults.latency, jitter: speedResults.jitter,
      dlStatus: document.getElementById('st-dl').textContent,
      ulStatus: document.getElementById('st-ul').textContent,
      latStatus: document.getElementById('st-lat').textContent,
      jitStatus: document.getElementById('st-jit').textContent,
    };
    renderSSIDSwitcher('speed-ssid-switcher', 'Testing SSID:', ssidList, activeSpeedSSID, 'setSpeedSSID', 'speed');
  } catch(e) { splog('Error: ' + e.message); }
  btn.disabled = false;
  icon.textContent = '⚡';
}

function checkPackageTolerance() {
  const pkg = parseFloat(document.getElementById('f-package').value);
  const dl  = parseFloat(speedResults.download);
  if (!pkg || !dl) return;
  const min = pkg * 0.9;
  const ok  = dl >= min;
  const el  = document.getElementById('pkg-check');
  const res = document.getElementById('pkg-result');
  el.style.display = '';
  res.innerHTML = ok
    ? '<strong style="color:var(--ok)">PASS</strong> — ' + dl + ' Mbps achieved (minimum ' + min.toFixed(0) + ' Mbps for ' + pkg + ' Mbps package)'
    : '<strong style="color:var(--fail)">FAIL</strong> — ' + dl + ' Mbps achieved, below minimum ' + min.toFixed(0) + ' Mbps (10% of ' + pkg + ' Mbps package)';
}

// ═══════════════════════════════════════════════════════════
// MANUAL TESTS
// ═══════════════════════════════════════════════════════════

function buildManualTests() {
  const tbody = document.getElementById('manual-tests-body');
  tbody.innerHTML = '';

  // Site-wide tests with section group headers
  let currentSection = '';
  SITE_TESTS.forEach(t => {
    if (t.section && t.section !== currentSection) {
      currentSection = t.section;
      const hdr = document.createElement('tr');
      hdr.className = 'section-hdr-row';
      hdr.innerHTML = '<td colspan="7" class="section-hdr-cell">' + t.section + '</td>';
      tbody.appendChild(hdr);
    }
    appendTestRow(tbody, t.id, t.action, t.device, false);
  });

  // Bespoke tests at the bottom
  if (bespokeTests.length) {
    const bespokeHdr = document.createElement('tr');
    bespokeHdr.className = 'section-hdr-row';
    bespokeHdr.innerHTML = '<td colspan="7" class="section-hdr-cell">Bespoke Tests</td>';
    tbody.appendChild(bespokeHdr);
    bespokeTests.forEach(t => appendTestRow(tbody, t.id, t.action, t.device || '', true));
  }
}

function buildSSIDTests() {
  const tbody = document.getElementById('ssid-tests-body');
  if (!tbody) return;
  tbody.innerHTML = '';
  SSID_TESTS.forEach(t => appendTestRow(tbody, t.id, t.action, t.device, false));
}

function appendTestRow(tbody, id, action, device, isBespoke) {
  const tr = document.createElement('tr');
  if (isBespoke) tr.classList.add('bespoke-row');
  tr.id = 'tr-' + id;
  // Use the correct store — per-SSID for wireless tests, global for infrastructure
  const isWireless = WIRELESS_TEST_IDS.has(Number(id));
  const saved = isWireless
    ? ((activeManualSSID && ssidResults[activeManualSSID] && ssidResults[activeManualSSID].manual[id]) || {})
    : (manualResults[id] || {});
  const pf    = saved.pf    || '';
  const na    = saved.na    || false;
  const notes = saved.notes || '';
  if (na) tr.classList.add('na-row');
  tr.innerHTML =
    '<td class="test-num" data-label="Test">' + (isBespoke ? '<span style="color:var(--accent-dk)">B' + (id - 999) + '</span>' : id) + '</td>' +
    '<td class="test-action" data-label="Action">' + escHtml(action) + (isBespoke ? '<span class="bespoke-badge">bespoke</span>' : '') +
      (device ? '<div class="device">Device: ' + escHtml(device) + '</div>' : '') + '</td>' +
    '<td data-label="Pass / Fail">' +
      '<select class="pf-select ' + (na ? 'na' : pf.toLowerCase()) + '" id="pf-' + id + '" onchange="onPFChange(' + id + ',this)"' + (na ? ' disabled' : '') + '>' +
        '<option value="">—</option>' +
        '<option value="Pass"' + (pf==='Pass'&&!na?' selected':'') + '>Pass</option>' +
        '<option value="Fail"' + (pf==='Fail'&&!na?' selected':'') + '>Fail</option>' +
      '</select>' +
    '</td>' +
    '<td data-label="N/A">' +
      '<div class="na-wrap">' +
        '<input type="checkbox" class="na-cb" id="na-' + id + '" ' + (na ? 'checked' : '') + ' onchange="onNAChange(' + id + ',this)">' +
        '<label class="na-label" for="na-' + id + '">Not applicable</label>' +
      '</div>' +
    '</td>' +
    '<td data-label="Notes"><textarea class="notes-input" id="notes-' + id + '" rows="1" placeholder="Notes…" oninput="onNotesChange(' + id + ',this)">' + escHtml(notes) + '</textarea></td>' +
    '<td data-label="Photos">' +
      '<div class="photo-cell" id="photo-cell-' + id + '">' +
        '<label class="photo-upload-btn" title="Add photos">' +
          '&#128247; Add photo' +
          '<input type="file" class="photo-upload-input" accept="image/*" multiple onchange="onPhotoUpload(' + id + ',this)">' +
        '</label>' +
        '<div class="photo-thumbs" id="photo-thumbs-' + id + '"></div>' +
      '</div>' +
    '</td>' +
    '<td>' + (isBespoke ? '<button class="del-btn" onclick="deleteBespokeTest(' + id + ')" title="Remove">✕</button>' : '') + '</td>';
  tbody.appendChild(tr);
  // Render any already-saved photos
  if (saved.photos && saved.photos.length) renderThumbs(id, saved.photos);
}

function escHtml(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

function addBespokeTest() {
  if (!siteInfoComplete()) return;
  const action = document.getElementById('bespoke-action').value.trim();
  if (!action) { showToast('Please enter a test description'); return; }
  const device = document.getElementById('bespoke-device').value.trim();
  const pf     = document.getElementById('bespoke-pf').value;
  const id = ++bespokeIdCounter;
  bespokeTests.push({ id, action, device });
  if (!manualResults[id]) manualResults[id] = {};
  if (pf) manualResults[id].pf = pf;
  // append row immediately
  const tbody = document.getElementById('manual-tests-body');
  appendTestRow(tbody, id, action, device, true);
  // set select colour if pre-filled
  if (pf) {
    const sel = document.getElementById('pf-' + id);
    if (sel) { sel.value = pf; sel.className = 'pf-select ' + pf.toLowerCase(); }
  }
  // clear inputs
  document.getElementById('bespoke-action').value = '';
  document.getElementById('bespoke-device').value = '';
  document.getElementById('bespoke-pf').value = '';
  updateManualCounts();
  showToast('Bespoke test added');
}

function deleteBespokeTest(id) {
  bespokeTests = bespokeTests.filter(t => t.id !== id);
  delete manualResults[id];
  const row = document.getElementById('tr-' + id);
  if (row) row.remove();
  updateManualCounts();
}

function getResultsStore(id) {
  if (WIRELESS_TEST_IDS.has(Number(id)) && activeManualSSID) {
    if (!ssidResults[activeManualSSID]) ssidResults[activeManualSSID] = { speed:{}, conn:{}, connMs:{}, manual:{} };
    if (!ssidResults[activeManualSSID].manual[id]) ssidResults[activeManualSSID].manual[id] = {};
    return ssidResults[activeManualSSID].manual[id];
  }
  if (!manualResults[id]) manualResults[id] = {};
  return manualResults[id];
}

function onNAChange(id, cb) {
  if (!siteInfoComplete()) { cb.checked = !cb.checked; return; }
  const store = getResultsStore(id);
  store.na = cb.checked;
  const tr  = document.getElementById('tr-' + id);
  const sel = document.getElementById('pf-' + id);
  if (cb.checked) {
    if (tr) tr.classList.add('na-row');
    sel.disabled = true; sel.value = ''; sel.className = 'pf-select na'; store.pf = '';
  } else {
    if (tr) tr.classList.remove('na-row');
    sel.disabled = false; sel.className = 'pf-select';
  }
  updateManualCounts();
}

function onPFChange(id, sel) {
  if (!siteInfoComplete()) { sel.value = ''; return; }
  const store = getResultsStore(id);
  store.pf = sel.value;
  sel.className = 'pf-select ' + sel.value.toLowerCase();
  updateManualCounts();
}

function onNotesChange(id, el) {
  if (!siteInfoComplete()) { el.value = ''; return; }
  const store = getResultsStore(id);
  store.notes = el.value;
}

// ── Photo upload ─────────────────────────────────────────────

function onPhotoUpload(id, input) {
  if (!siteInfoComplete()) { input.value = ''; return; }
  const store = getResultsStore(id);
  if (!store.photos) store.photos = [];
  const files = Array.from(input.files);
  let loaded = 0;
  files.forEach(file => {
    const reader = new FileReader();
    reader.onload = e => {
      store.photos.push(e.target.result);
      loaded++;
      if (loaded === files.length) renderThumbs(id, store.photos);
    };
    reader.readAsDataURL(file);
  });
  input.value = '';
}

function renderThumbs(id, photos) {
  const container = document.getElementById('photo-thumbs-' + id);
  if (!container) return;
  container.innerHTML = '';
  photos.forEach((src, idx) => {
    const wrap = document.createElement('div');
    wrap.className = 'photo-thumb-wrap';
    const img = document.createElement('img');
    img.className = 'photo-thumb';
    img.src = src;
    img.title = 'Click to enlarge';
    img.onclick = () => openLightbox(src);
    const del = document.createElement('div');
    del.className = 'photo-del';
    del.title = 'Remove photo';
    del.textContent = '✕';
    del.onclick = () => removePhoto(id, idx);
    wrap.appendChild(img);
    wrap.appendChild(del);
    container.appendChild(wrap);
  });
}

function removePhoto(id, idx) {
  const store = getResultsStore(id);
  if (!store || !store.photos) return;
  store.photos.splice(idx, 1);
  renderThumbs(id, store.photos);
}

function openLightbox(src) {
  document.getElementById('lightbox-img').src = src;
  document.getElementById('lightbox').classList.add('open');
}

function closeLightbox() {
  document.getElementById('lightbox').classList.remove('open');
  document.getElementById('lightbox-img').src = '';
}

function updateManualCounts() {
  let pass = 0, fail = 0, na = 0;
  // Site tests — global store
  SITE_TESTS.forEach(t => {
    const store = manualResults[t.id] || {};
    if (store.na)           na++;
    else if (store.pf === 'Pass') pass++;
    else if (store.pf === 'Fail') fail++;
  });
  // SSID tests — active SSID store
  const ssidManual = activeManualSSID && ssidResults[activeManualSSID]
    ? (ssidResults[activeManualSSID].manual || {}) : {};
  SSID_TESTS.forEach(t => {
    const store = ssidManual[t.id] || {};
    if (store.na)           na++;
    else if (store.pf === 'Pass') pass++;
    else if (store.pf === 'Fail') fail++;
  });
  // Bespoke — global store
  bespokeTests.forEach(t => {
    const store = manualResults[t.id] || {};
    if (store.na)           na++;
    else if (store.pf === 'Pass') pass++;
    else if (store.pf === 'Fail') fail++;
  });
  document.getElementById('manual-pass-count').textContent = pass;
  document.getElementById('manual-fail-count').textContent = fail;
  document.getElementById('manual-na-count').textContent   = na;
}

// ═══════════════════════════════════════════════════════════
// SUMMARY
// ═══════════════════════════════════════════════════════════

function buildSummary() {
  const pkg = parseFloat(document.getElementById('f-package').value) || null;

  // ── Global infrastructure test counts ────────────────────
  const infraPass = SITE_TESTS.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Pass').length;
  const infraFail = SITE_TESTS.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Fail').length;
  const bespokePass = bespokeTests.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Pass').length;
  const bespokeFail = bespokeTests.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Fail').length;
  const totalPass = infraPass + bespokePass;
  const totalFail = infraFail + bespokeFail;

  // ── Global stats (across all SSIDs combined) ──────────────
  document.getElementById('summary-stats').innerHTML =
    stat('Infrastructure pass', infraPass, infraPass > 0 ? 'ok' : '') +
    stat('Infrastructure fail', infraFail, infraFail > 0 ? 'fail' : '') +
    stat('SSIDs tested', ssidList.length || '—', '') +
    stat('Bespoke pass', bespokePass, bespokePass > 0 ? 'ok' : '') +
    stat('Bespoke fail', bespokeFail, bespokeFail > 0 ? 'fail' : '');

  // ── Per-SSID table ────────────────────────────────────────
  let ssidTableHtml = '';
  if (ssidList.length > 0) {
    const rows = ssidList.map(ssid => {
      const r = ssidResults[ssid] || {};
      const sp = r.speed || {};
      const cn = r.conn  || {};
      const mn = r.manual || {};
      const dl  = parseFloat(sp.download) || null;
      const lat = parseFloat(sp.latency)  || null;
      const jit = parseFloat(sp.jitter)   || null;
      const dlPass = dl !== null && (pkg ? dl >= pkg * 0.9 : true);
      const connTotal = Object.keys(cn).length;
      const connOk    = Object.values(cn).filter(v => v === 'ok').length;
      const connPct   = connTotal > 0 ? Math.round(connOk / connTotal * 100) : null;
      const wPass = SSID_TESTS.filter(t => mn[t.id] && !mn[t.id].na && mn[t.id].pf === 'Pass').length;
      const wFail = SSID_TESTS.filter(t => mn[t.id] && !mn[t.id].na && mn[t.id].pf === 'Fail').length;
      const speedCell = dl !== null
        ? `<span style="color:${dlPass?'var(--ok)':'var(--fail)'};font-weight:700">${dlPass?'✓':'✗'} ${dl} Mbps</span>${lat!==null?'<br><span style="font-size:10px;color:var(--text3)">Lat: '+lat+'ms / Jit: '+(jit||'—')+'ms</span>':''}`
        : '<span style="color:var(--text3)">Not tested</span>';
      const connCell = connPct !== null
        ? `<span style="color:${connPct>=90?'var(--ok)':'var(--fail)'};font-weight:700">${connPct>=90?'✓':'✗'} ${connPct}%</span><br><span style="font-size:10px;color:var(--text3)">${connOk}/${connTotal} reachable</span>`
        : '<span style="color:var(--text3)">Not tested</span>';
      const testCell  = wPass + wFail > 0
        ? `<span style="color:var(--ok);font-weight:600">${wPass} pass</span>${wFail?` &nbsp;<span style="color:var(--fail);font-weight:600">${wFail} fail</span>`:''}`
        : '<span style="color:var(--text3)">Not tested</span>';
      const overallOk = dl !== null && dlPass && (connPct === null || connPct >= 90) && wFail === 0;
      const overallUnknown = dl === null && connPct === null && wPass + wFail === 0;
      const badgeCls = overallUnknown ? 'pending' : overallOk ? 'pass' : 'fail';
      const badgeTxt = overallUnknown ? '○ Pending' : overallOk ? '✓ Pass' : '✗ Fail';
      return `<tr>
        <td class="ssid-name-cell">${escHtml(ssid)}</td>
        <td>${speedCell}</td>
        <td>${connCell}</td>
        <td>${testCell}</td>
        <td><span class="ssid-badge ${badgeCls}">${badgeTxt}</span></td>
      </tr>`;
    }).join('');

    ssidTableHtml = `
      <p style="font-size:11px;font-weight:700;color:var(--text3);letter-spacing:.08em;text-transform:uppercase;margin-bottom:8px">Per-SSID results</p>
      <div class="ssid-summary-wrap">
        <table class="ssid-summary-table">
          <thead><tr><th>SSID</th><th>Speed test</th><th>Connectivity</th><th>Wireless tests</th><th>Result</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      </div>`;
  }

  // ── Failed infrastructure tests ───────────────────────────
  const failedInfra = SITE_TESTS.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Fail');
  const failedBespoke = bespokeTests.filter(t => manualResults[t.id] && !manualResults[t.id].na && manualResults[t.id].pf === 'Fail');
  const failedManualHtml = [...failedInfra, ...failedBespoke].length > 0
    ? '<p style="font-size:11px;font-weight:700;color:var(--text3);letter-spacing:.08em;text-transform:uppercase;margin:1rem 0 6px">Failed infrastructure / bespoke tests</p>' +
      [...failedInfra, ...failedBespoke].map(t =>
        '<div style="font-size:12px;padding:6px 10px;border-left:3px solid var(--fail);background:var(--fail-lt);border-radius:0 var(--r) var(--r) 0;margin-bottom:4px">' +
        '<strong style="color:var(--fail)">' + (t.id >= 1000 ? 'Bespoke ' + (t.id - 999) : 'Test ' + t.id) + '</strong> — ' + t.action + '</div>'
      ).join('')
    : '';

  document.getElementById('summary-detail').innerHTML = ssidTableHtml + failedManualHtml;

  // ── Overall badge ─────────────────────────────────────────
  const anySpeedTested = ssidList.some(s => ssidResults[s] && ssidResults[s].speed && ssidResults[s].speed.download);
  const allSSIDsPass   = ssidList.length > 0 && ssidList.every(ssid => {
    const r = ssidResults[ssid] || {};
    const sp = r.speed || {};
    const cn = r.conn  || {};
    const mn = r.manual || {};
    const dl = parseFloat(sp.download) || null;
    const dlPass = dl !== null && (pkg ? dl >= pkg * 0.9 : true);
    const connTotal = Object.keys(cn).length;
    const connOk    = Object.values(cn).filter(v => v === 'ok').length;
    const connPct   = connTotal > 0 ? Math.round(connOk / connTotal * 100) : null;
    const wFail = SSID_TESTS.filter(t => mn[t.id] && !mn[t.id].na && mn[t.id].pf === 'Fail').length;
    return dl !== null && dlPass && (connPct === null || connPct >= 90) && wFail === 0;
  });
  const badge = document.getElementById('overall-badge');
  if (!anySpeedTested || totalFail > 0 || (ssidList.length > 0 && !allSSIDsPass)) {
    if (!anySpeedTested && totalFail === 0) {
      badge.className = 'overall-badge pending'; badge.textContent = '○ In progress';
    } else {
      badge.className = 'overall-badge fail'; badge.textContent = '✗ Overall FAIL';
    }
  } else {
    badge.className = 'overall-badge pass'; badge.textContent = '✓ Overall PASS';
  }
}

function stat(label, value, cls) {
  return '<div class="summary-stat"><div class="stat-lbl">' + label + '</div><div class="stat-val ' + cls + '">' + value + '</div></div>';
}

function statSpeed(label, value, cls, badge) {
  const badgeCls = cls === 'ok' ? 'color:var(--ok)' : cls === 'fail' ? 'color:var(--fail)' : cls === 'slow' ? 'color:var(--slow)' : 'color:var(--text3)';
  const bg = cls === 'ok' ? 'background:var(--ok-lt);border-color:var(--ok-bd)' : cls === 'fail' ? 'background:var(--fail-lt);border-color:var(--fail-bd)' : cls === 'slow' ? 'background:var(--slow-lt);border-color:var(--slow-bd)' : 'background:var(--surface2);border-color:var(--border)';
  return '<div class="summary-stat" style="' + (cls ? bg : '') + ';border:1px solid var(--border)">' +
    '<div class="stat-lbl">' + label + '</div>' +
    '<div class="stat-val ' + cls + '">' + value + '</div>' +
    '<div style="font-size:10px;font-weight:700;margin-top:6px;' + badgeCls + '">' + badge + '</div>' +
    '</div>';
}

// ═══════════════════════════════════════════════════════════
// EXPORT
// ═══════════════════════════════════════════════════════════

function meta() {
  return {
    tester:  document.getElementById('f-tester').value,
    company: document.getElementById('f-company').value,
    site:    document.getElementById('f-site').value,
    siteId:  document.getElementById('f-siteid').value,
    date:    document.getElementById('f-date').value,
    package: document.getElementById('f-package').value,
    email:   document.getElementById('f-email').value,
    device:  document.getElementById('f-device').value,
    browser: document.getElementById('f-browser').value,
    ssids:   ssidList,
  };
}

function exportCSV() {
  try {
    const m = meta();
  const allTests = [...MANUAL_TESTS, ...bespokeTests.map(t => ({...t, bespoke:true}))];
  const allSvcs  = [
    ...SERVICES.flatMap(cat => cat.items.map(svc => ({category:cat.cat, ...svc}))),
    ...customServices.map(svc => ({category:'Custom', ...svc}))
  ];
  const lines = [
    'Wifinity Go-Live Report',
    'Tester,"' + m.tester + '"', 'Email,"' + m.email + '"', 'Site,"' + m.site + '"', 'Date,"' + m.date + '"',
    'SSIDs Tested,"' + (m.ssids||[]).join('; ') + '"',
    '',
    'SPEED TEST',
    'Download (Mbps),Upload (Mbps),Latency (ms),Jitter (ms)',
    [speedResults.download||'', speedResults.upload||'', speedResults.latency||'', speedResults.jitter||''].join(','),
    '',
    'SERVICE CONNECTIVITY',
    'Category,Service,Host,Status,Response Time (ms)',
    ...allSvcs.map(svc =>
      ['"'+(svc.category||'')+'"', '"'+svc.name+'"', '"'+new URL(svc.url).hostname+'"',
       '"'+(connResults[svc.name]||'not tested')+'"', '"'+(connMs[svc.name]||'')+'"'].join(',')
    ),
    '',
    'MANUAL TESTS',
    '#,Type,Action,Pass/Fail,Notes,Photos',
    ...allTests.map(t =>
      [t.id, t.bespoke?'"Bespoke"':'"Standard"', '"'+t.action+'"',
       '"'+((manualResults[t.id]&&manualResults[t.id].na)?'N/A':(manualResults[t.id]&&manualResults[t.id].pf)||'')+'"',
       '"'+(manualResults[t.id]&&manualResults[t.id].notes||'')+'"',
       '"'+((manualResults[t.id]&&manualResults[t.id].photos&&manualResults[t.id].photos.length)||0)+' photo(s)"'].join(',')
    )
  ];
  download('annex_p_report.csv', lines.join('\n'), 'text/csv');
  showToast('CSV downloaded'); closeExport();
  } catch(e) { showToast('Export failed: ' + e.message); }
}

function exportJSON() {
  const allSvcs = [
    ...SERVICES.flatMap(cat => cat.items.map(svc => ({
      category: cat.cat, service: svc.name, host: new URL(svc.url).hostname,
      status: connResults[svc.name] || 'not tested', ms: connMs[svc.name] || null, custom: false
    }))),
    ...customServices.map(svc => ({
      category: 'Custom', service: svc.name, host: new URL(svc.url).hostname,
      status: connResults[svc.name] || 'not tested', ms: connMs[svc.name] || null, custom: true
    }))
  ];
  const allTests = [
    ...MANUAL_TESTS.map(t => ({ id: t.id, action: t.action, bespoke: false,
      na:     (manualResults[t.id]&&manualResults[t.id].na)||false,
      result: (manualResults[t.id]&&manualResults[t.id].na)?'N/A':((manualResults[t.id]&&manualResults[t.id].pf)||''),
      notes:  (manualResults[t.id]&&manualResults[t.id].notes)||'',
      photoCount: (manualResults[t.id]&&manualResults[t.id].photos&&manualResults[t.id].photos.length)||0 })),
    ...bespokeTests.map(t => ({ id: t.id, action: t.action, device: t.device, bespoke: true,
      na:     (manualResults[t.id]&&manualResults[t.id].na)||false,
      result: (manualResults[t.id]&&manualResults[t.id].na)?'N/A':((manualResults[t.id]&&manualResults[t.id].pf)||''),
      notes:  (manualResults[t.id]&&manualResults[t.id].notes)||'',
      photoCount: (manualResults[t.id]&&manualResults[t.id].photos&&manualResults[t.id].photos.length)||0 }))
  ];
  const out = { generated: new Date().toISOString(), meta: meta(), speed: speedResults, connectivity: allSvcs, manualTests: allTests };
  download('annex_p_report.json', JSON.stringify(out, null, 2), 'application/json');
  showToast('JSON downloaded'); closeExport();
}

function exportText() {
  const m = meta();
  const lines = [
    'WIFINITY GO-LIVE REPORT', '='.repeat(52),
    'Tester   : ' + (m.tester||'—'), 'Email    : ' + (m.email||'—'), 'Site     : ' + (m.site||'—'),
    'Site ID  : ' + (m.siteId||'—'), 'Date     : ' + (m.date||'—'),
    'SSIDs    : ' + ((m.ssids&&m.ssids.length) ? m.ssids.join(', ') : '—'), '',
    'SPEED TEST',
    '  Download : ' + (speedResults.download||'—') + ' Mbps',
    '  Upload   : ' + (speedResults.upload  ||'—') + ' Mbps',
    '  Latency  : ' + (speedResults.latency ||'—') + ' ms',
    '  Jitter   : ' + (speedResults.jitter  ||'—') + ' ms', '',
    'SERVICE CONNECTIVITY',
  ];
  const allSvcCats = [...SERVICES, ...(customServices.length ? [{cat:'Custom', items:customServices}] : [])];
  allSvcCats.forEach(cat => {
    lines.push('\n  ' + cat.cat.toUpperCase());
    cat.items.forEach(svc => {
      const st = connResults[svc.name]||'·';
      const ico = st==='ok'?'✓':st==='slow'?'~':st==='fail'?'✗':'·';
      lines.push('  '+ico+' '+svc.name.padEnd(24)+st+(connMs[svc.name]?' ('+connMs[svc.name]+'ms)':''));
    });
  });
  lines.push('', 'MANUAL TESTS');
  const allTests = [...MANUAL_TESTS, ...bespokeTests.map(t=>({...t, bespoke:true}))];
  allTests.forEach(t => {
    const r = manualResults[t.id] || {};
    const pf = r.na ? 'N/A' : (r.pf || '—');
    const notes = r.notes || '';
    const label = t.bespoke ? 'B'+(t.id-999) : String(t.id).padStart(2);
    lines.push('  '+label+'. ['+pf+'] '+(t.bespoke?'[BESPOKE] ':'')+t.action+(notes?'\n      Notes: '+notes:''));
  });
  navigator.clipboard.writeText(lines.join('\n'))
    .then(() => { showToast('Copied to clipboard'); closeExport(); })
    .catch(() => { download('annex_p_report.txt', lines.join('\n'), 'text/plain'); showToast('Text downloaded'); closeExport(); });
}

function exportHTMLReport() {
  const m = meta();
  const ok   = Object.values(connResults).filter(v=>v==='ok').length;
  const slow = Object.values(connResults).filter(v=>v==='slow').length;
  const fail = Object.values(connResults).filter(v=>v==='fail').length;
  const total = ok+slow+fail;
  const pct = total > 0 ? Math.round(ok/total*100) : '—';
  const mPass = [...MANUAL_TESTS,...bespokeTests].filter(t=>manualResults[t.id]&&!manualResults[t.id].na&&manualResults[t.id].pf==='Pass').length;
  const mFail = [...MANUAL_TESTS,...bespokeTests].filter(t=>manualResults[t.id]&&!manualResults[t.id].na&&manualResults[t.id].pf==='Fail').length;
  const allSvcs = [
    ...SERVICES.flatMap(cat => cat.items.map(svc=>({category:cat.cat,...svc}))),
    ...customServices.map(svc=>({category:'Custom',...svc}))
  ];
  const svcRows = allSvcs.map(svc => {
    const st = connResults[svc.name]||'not tested';
    const c = st==='ok'?'#16a34a':st==='slow'?'#ca8a04':st==='fail'?'#dc2626':'#9ca3af';
    const custBadge = svc.category==='Custom' ? ' <span style="font-size:9px;background:#e0f5f3;color:#007a6e;border:1px solid #a7e8e2;border-radius:3px;padding:1px 4px">custom</span>' : '';
    return `<tr><td>${svc.category}</td><td>${svc.name}${custBadge}</td><td style="color:#6b7280;font-size:11px">${new URL(svc.url).hostname}</td><td style="color:${c};font-weight:600">${st}</td><td>${connMs[svc.name]||'—'}</td></tr>`;
  }).join('');
  const allTests = [...MANUAL_TESTS, ...bespokeTests.map(t=>({...t,bespoke:true}))];
  const manRows = allTests.map(t => {
    const r   = manualResults[t.id] || {};
    const pf  = r.na ? 'N/A' : (r.pf || '—');
    const notes = r.notes || '';
    const c   = pf==='Pass'?'#16a34a':pf==='Fail'?'#dc2626':pf==='N/A'?'#9ca3af':'#9ca3af';
    const label = t.bespoke ? 'B'+(t.id-999) : t.id;
    const badge = t.bespoke ? ' <span style="font-size:9px;background:#e0f5f3;color:#007a6e;border:1px solid #a7e8e2;border-radius:3px;padding:1px 4px">bespoke</span>' : '';
    const photos = (r.photos && r.photos.length)
      ? '<div style="display:flex;flex-wrap:wrap;gap:4px;margin-top:6px">' +
          r.photos.map(src => `<img src="${src}" style="width:64px;height:64px;object-fit:cover;border-radius:4px;border:1px solid #e5e7eb">`).join('') +
        '</div>'
      : '';
    return `<tr><td style="color:#9ca3af">${label}</td><td>${t.action}${badge}<br><small style="color:#9ca3af">${t.device||''}</small></td><td style="color:${c};font-weight:600">${pf}</td><td style="font-size:11px;color:#6b7280">${notes}${photos}</td></tr>`;
  }).join('');
  const html = `<!DOCTYPE html><html><head><meta charset="UTF-8"><title>Wifinity Go-Live Report — ${m.site||'Wifinity'}</title>
<style>body{font-family:system-ui,sans-serif;max-width:960px;margin:2rem auto;padding:0 1rem;color:#111827;font-size:13px}
h1{font-size:22px;color:#00a896;margin-bottom:0.25rem}.meta{color:#6b7280;font-size:12px;margin-bottom:1.5rem}
h2{font-size:11px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#6b7280;margin:1.5rem 0 .5rem;padding-bottom:4px;border-bottom:1px solid #e5e7eb}
table{width:100%;border-collapse:collapse;font-size:12px;margin-bottom:1rem}
th{background:#f3f4f6;text-align:left;padding:6px 10px;font-size:10px;letter-spacing:.08em;text-transform:uppercase;color:#6b7280;border-bottom:1px solid #e5e7eb}
td{padding:6px 10px;border-bottom:1px solid #f3f4f6}
.pills{display:flex;gap:8px;margin-bottom:1rem;flex-wrap:wrap}.pill{font-size:11px;font-weight:600;padding:3px 12px;border-radius:20px}
.ok{background:#f0fdf4;color:#16a34a;border:1px solid #bbf7d0}.slow{background:#fefce8;color:#ca8a04;border:1px solid #fef08a}
.fail{background:#fef2f2;color:#dc2626;border:1px solid #fecaca}
.speed-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:1rem}
.sc{background:#f9fafb;border:1px solid #e5e7eb;border-radius:6px;padding:12px;text-align:center}
.sl{font-size:10px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#9ca3af;margin-bottom:4px}
.sv{font-size:24px;font-weight:600;color:#111827}</style></head>
<body>
<h1>Wifinity Go-Live Report</h1>
<div class="meta">${m.tester?'<strong>Tester:</strong> '+m.tester+' &nbsp;·&nbsp; ':''}${m.email?'<strong>Email:</strong> '+m.email+' &nbsp;·&nbsp; ':''}${m.site?'<strong>Site:</strong> '+m.site+' &nbsp;·&nbsp; ':''}${m.date?'<strong>Date:</strong> '+m.date+' &nbsp;·&nbsp; ':''}${(m.ssids&&m.ssids.length)?'<strong>SSIDs:</strong> '+m.ssids.join(', ')+' &nbsp;·&nbsp; ':''}Generated: ${new Date().toLocaleString()}</div>
<h2>Speed Test</h2>
<div class="speed-grid">
<div class="sc"><div class="sl">Download</div><div class="sv">${speedResults.download||'—'}</div><div style="font-size:10px;color:#6b7280">Mbps</div></div>
<div class="sc"><div class="sl">Upload</div><div class="sv">${speedResults.upload||'—'}</div><div style="font-size:10px;color:#6b7280">Mbps</div></div>
<div class="sc"><div class="sl">Latency</div><div class="sv">${speedResults.latency||'—'}</div><div style="font-size:10px;color:#6b7280">ms</div></div>
<div class="sc"><div class="sl">Jitter</div><div class="sv">${speedResults.jitter||'—'}</div><div style="font-size:10px;color:#6b7280">ms</div></div>
</div>
<h2>Service Connectivity</h2>
<div class="pills"><span class="pill ok">${ok} reachable</span><span class="pill slow">${slow} slow</span><span class="pill fail">${fail} fail</span><span class="pill" style="background:#f3f4f6;color:#6b7280;border:1px solid #e5e7eb">${pct}% reachable</span></div>
<table><tr><th>Category</th><th>Service</th><th>Host</th><th>Status</th><th>Response</th></tr>${svcRows}</table>
<h2>Manual Tests — ${mPass} passed, ${mFail} failed</h2>
<table><tr><th>#</th><th>Test Action</th><th>Result</th><th>Notes</th></tr>${manRows}</table>
</body></html>`;
  download('annex_p_report.html', html, 'text/html');
  showToast('HTML report downloaded'); closeExport();
}

function exportPDF() {
  const m = meta();
  const ok   = Object.values(connResults).filter(v=>v==='ok').length;
  const slow = Object.values(connResults).filter(v=>v==='slow').length;
  const fail = Object.values(connResults).filter(v=>v==='fail').length;
  const total = ok+slow+fail;
  const pct  = total > 0 ? Math.round(ok/total*100) : null;
  const allTests = [...MANUAL_TESTS, ...bespokeTests.map(t=>({...t,bespoke:true}))];
  const allSvcs  = [
    ...SERVICES.flatMap(cat => cat.items.map(svc=>({category:cat.cat,...svc}))),
    ...customServices.map(svc=>({category:'Custom',...svc}))
  ];
  const mPass = allTests.filter(t=>manualResults[t.id]&&!manualResults[t.id].na&&manualResults[t.id].pf==='Pass').length;
  const mFail = allTests.filter(t=>manualResults[t.id]&&!manualResults[t.id].na&&manualResults[t.id].pf==='Fail').length;
  const mNA   = allTests.filter(t=>manualResults[t.id]&&manualResults[t.id].na).length;

  // Speed pass/fail
  const pkg = parseFloat(m.package)||null;
  const dl  = parseFloat(speedResults.download)||null;
  const dlPass = dl !== null && (pkg ? dl >= pkg*0.9 : true);

  const svcRows = allSvcs.map(svc => {
    const st = connResults[svc.name]||'—';
    const dot = st==='ok'?'●':st==='slow'?'◐':'○';
    const c = st==='ok'?'#16a34a':st==='slow'?'#ca8a04':st==='fail'?'#dc2626':'#9ca3af';
    return `<tr><td>${svc.category}</td><td>${svc.name}</td><td style="color:${c};font-weight:600">${dot} ${st}</td><td style="color:#6b7280">${connMs[svc.name]?connMs[svc.name]+'ms':'—'}</td></tr>`;
  }).join('');

  const manRows = allTests.map(t => {
    const r   = manualResults[t.id]||{};
    const pf  = r.na?'N/A':(r.pf||'—');
    const c   = pf==='Pass'?'#16a34a':pf==='Fail'?'#dc2626':pf==='N/A'?'#9ca3af':'#374151';
    const label = t.bespoke?'B'+(t.id-999):t.id;
    const notes = r.notes||'';
    const photos = (r.photos&&r.photos.length)
      ? r.photos.map(src=>`<img src="${src}" class="photo-thumb">`).join('')
      : '';
    return `<tr>
      <td class="num">${label}${t.bespoke?' <span class="badge">B</span>':''}</td>
      <td>${t.action}${t.device?'<div class="dev">'+t.device+'</div>':''}</td>
      <td style="color:${c};font-weight:700;text-align:center">${pf}</td>
      <td>${notes}${photos?'<div class="photos">'+photos+'</div>':''}</td>
    </tr>`;
  }).join('');

  const ssidHtml = (m.ssids&&m.ssids.length)
    ? m.ssids.map(s=>`<span class="chip">${s}</span>`).join('')
    : '—';

  const html = `<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Go-Live Report — ${m.site||'Wifinity'}</title>
<style>
  @page { size: A4; margin: 16mm 14mm 16mm 14mm; }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, -apple-system, sans-serif; font-size: 9pt; color: #111827; line-height: 1.5; }

  /* ── Header ── */
  .report-header { display: flex; justify-content: space-between; align-items: flex-start; padding-bottom: 10px; border-bottom: 2px solid #00a896; margin-bottom: 14px; }
  .logo-text { font-size: 20pt; font-weight: 800; color: #00a896; letter-spacing: -0.5px; }
  .report-title { font-size: 11pt; font-weight: 700; color: #111827; margin-top: 2px; }
  .report-meta { font-size: 8pt; color: #6b7280; text-align: right; line-height: 1.8; }

  /* ── Meta table ── */
  .meta-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 6px 20px; margin-bottom: 14px; background: #f9fafb; border: 1px solid #e5e7eb; border-radius: 6px; padding: 10px 12px; }
  .meta-row { display: flex; gap: 6px; }
  .meta-lbl { font-size: 7.5pt; font-weight: 700; text-transform: uppercase; letter-spacing: .05em; color: #9ca3af; min-width: 80px; }
  .meta-val { font-size: 8.5pt; color: #111827; font-weight: 500; }
  .chip { display: inline-block; background: #e0f5f3; color: #007a6e; border: 1px solid #a7e8e2; border-radius: 10px; font-size: 7.5pt; font-weight: 600; padding: 1px 7px; margin: 1px 2px 1px 0; }

  /* ── Section headings ── */
  h2 { font-size: 8pt; font-weight: 800; letter-spacing: .1em; text-transform: uppercase; color: #374151; margin: 14px 0 6px; padding-bottom: 4px; border-bottom: 1px solid #e5e7eb; display: flex; align-items: center; gap: 6px; }
  h2::before { content: ''; display: inline-block; width: 3px; height: 12px; background: #00a896; border-radius: 2px; }

  /* ── Speed grid ── */
  .speed-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-bottom: 4px; }
  .speed-card { border: 1px solid #e5e7eb; border-radius: 6px; padding: 8px 10px; text-align: center; }
  .speed-card.pass { background: #f0fdf4; border-color: #bbf7d0; }
  .speed-card.fail { background: #fef2f2; border-color: #fecaca; }
  .speed-card.neutral { background: #f9fafb; }
  .speed-lbl { font-size: 7pt; font-weight: 700; text-transform: uppercase; letter-spacing: .08em; color: #9ca3af; margin-bottom: 3px; }
  .speed-val { font-size: 18pt; font-weight: 700; line-height: 1; }
  .speed-val.ok   { color: #16a34a; }
  .speed-val.fail { color: #dc2626; }
  .speed-val.slow { color: #ca8a04; }
  .speed-unit { font-size: 7pt; color: #6b7280; margin-top: 2px; }
  .speed-badge { font-size: 7pt; font-weight: 700; margin-top: 4px; }

  /* ── Tables ── */
  table { width: 100%; border-collapse: collapse; font-size: 8pt; margin-bottom: 4px; }
  th { background: #f3f4f6; text-align: left; padding: 5px 7px; font-size: 7pt; font-weight: 700; letter-spacing: .07em; text-transform: uppercase; color: #6b7280; border-bottom: 1px solid #e5e7eb; }
  td { padding: 5px 7px; border-bottom: 1px solid #f3f4f6; vertical-align: top; }
  tr:last-child td { border-bottom: none; }
  .num { color: #9ca3af; font-variant-numeric: tabular-nums; white-space: nowrap; }
  .dev { font-size: 7pt; color: #9ca3af; margin-top: 2px; }
  .badge { display: inline-block; font-size: 6.5pt; font-weight: 700; background: #e0f5f3; color: #007a6e; border: 1px solid #a7e8e2; border-radius: 2px; padding: 0 3px; vertical-align: middle; }

  /* ── Photos ── */
  .photos { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 5px; }
  .photo-thumb { width: 56px; height: 56px; object-fit: cover; border-radius: 4px; border: 1px solid #e5e7eb; }

  /* ── Summary pills ── */
  .pills { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 10px; }
  .pill { font-size: 8pt; font-weight: 700; padding: 3px 10px; border-radius: 12px; }
  .pill-ok   { background: #f0fdf4; color: #16a34a; border: 1px solid #bbf7d0; }
  .pill-slow { background: #fefce8; color: #ca8a04; border: 1px solid #fef08a; }
  .pill-fail { background: #fef2f2; color: #dc2626; border: 1px solid #fecaca; }
  .pill-na   { background: #f3f4f6; color: #6b7280; border: 1px solid #e5e7eb; }

  /* ── Overall verdict ── */
  .verdict { display: inline-flex; align-items: center; gap: 8px; font-size: 11pt; font-weight: 800; padding: 8px 18px; border-radius: 8px; margin-bottom: 14px; }
  .verdict.pass { background: #f0fdf4; color: #16a34a; border: 2px solid #bbf7d0; }
  .verdict.fail { background: #fef2f2; color: #dc2626; border: 2px solid #fecaca; }
  .verdict.pending { background: #f9fafb; color: #9ca3af; border: 2px solid #e5e7eb; }

  /* ── Page breaks ── */
  .page-break { page-break-before: always; }
  @media print { .no-print { display: none; } }
</style>
</head>
<body>

<!-- Header -->
<div class="report-header">
  <div>
    <div class="logo-text">wifinity</div>
    <div class="report-title">Go-Live Report</div>
  </div>
  <div class="report-meta">
    Generated: ${new Date().toLocaleString('en-GB')}<br>
    ${m.date?'Test date: '+m.date+'<br>':''}
    ${m.siteId?'Ref: '+m.siteId:''}
  </div>
</div>

<!-- Site info -->
<div class="meta-grid">
  <div class="meta-row"><span class="meta-lbl">Tester</span><span class="meta-val">${m.tester||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Email</span><span class="meta-val">${m.email||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Company</span><span class="meta-val">${m.company||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Site</span><span class="meta-val">${m.site||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Site ID</span><span class="meta-val">${m.siteId||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Package</span><span class="meta-val">${m.package?m.package+' Mbps':'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Device</span><span class="meta-val">${m.device||'—'}</span></div>
  <div class="meta-row"><span class="meta-lbl">Browser</span><span class="meta-val">${m.browser||'—'}</span></div>
  ${(m.ssids&&m.ssids.length)?`<div class="meta-row" style="grid-column:1/-1"><span class="meta-lbl">SSIDs</span><span class="meta-val">${ssidHtml}</span></div>`:''}
</div>

<!-- Overall verdict -->
${(()=>{
  const allDone = allTests.every(t=>manualResults[t.id]&&manualResults[t.id].pf);
  const overallPass = dl!==null && (pct===null||pct>=90) && mFail===0 && dlPass;
  if (!dl && total===0) return '<div class="verdict pending">○ Report incomplete</div>';
  if (overallPass && allDone) return '<div class="verdict pass">✓ Overall PASS</div>';
  return '<div class="verdict fail">✗ Overall FAIL</div>';
})()}

<!-- Speed Test -->
<h2>Speed Test</h2>
<div class="speed-grid">
  <div class="speed-card ${dl===null?'neutral':dlPass?'pass':'fail'}">
    <div class="speed-lbl">Download</div>
    <div class="speed-val ${dl===null?'':dlPass?'ok':'fail'}">${speedResults.download||'—'}</div>
    <div class="speed-unit">Mbps</div>
    <div class="speed-badge" style="color:${dl===null?'#9ca3af':dlPass?'#16a34a':'#dc2626'}">${dl===null?'Not tested':dlPass?'✓ Pass':'✗ Fail'}</div>
  </div>
  <div class="speed-card ${speedResults.upload?'pass':'neutral'}">
    <div class="speed-lbl">Upload</div>
    <div class="speed-val ${speedResults.upload?'ok':''}">${speedResults.upload||'—'}</div>
    <div class="speed-unit">Mbps</div>
    <div class="speed-badge" style="color:${speedResults.upload?'#16a34a':'#9ca3af'}">${speedResults.upload?'✓ Measured':'Not tested'}</div>
  </div>
  <div class="speed-card ${speedResults.latency===null?'neutral':speedResults.latency<80?'pass':speedResults.latency<200?'neutral':'fail'}">
    <div class="speed-lbl">Latency</div>
    <div class="speed-val ${speedResults.latency===null?'':speedResults.latency<80?'ok':speedResults.latency<200?'slow':'fail'}">${speedResults.latency||'—'}</div>
    <div class="speed-unit">ms</div>
    <div class="speed-badge" style="color:${speedResults.latency===null?'#9ca3af':speedResults.latency<80?'#16a34a':speedResults.latency<200?'#ca8a04':'#dc2626'}">${speedResults.latency===null?'Not tested':speedResults.latency<30?'✓ Excellent':speedResults.latency<80?'✓ Good':speedResults.latency<200?'⚠ Fair':'✗ High'}</div>
  </div>
  <div class="speed-card ${speedResults.jitter===null?'neutral':speedResults.jitter<30?'pass':speedResults.jitter<80?'neutral':'fail'}">
    <div class="speed-lbl">Jitter</div>
    <div class="speed-val ${speedResults.jitter===null?'':speedResults.jitter<30?'ok':speedResults.jitter<80?'slow':'fail'}">${speedResults.jitter||'—'}</div>
    <div class="speed-unit">ms</div>
    <div class="speed-badge" style="color:${speedResults.jitter===null?'#9ca3af':speedResults.jitter<10?'#16a34a':speedResults.jitter<30?'#16a34a':speedResults.jitter<80?'#ca8a04':'#dc2626'}">${speedResults.jitter===null?'Not tested':speedResults.jitter<10?'✓ Stable':speedResults.jitter<30?'✓ Moderate':speedResults.jitter<80?'⚠ Variable':'✗ Unstable'}</div>
  </div>
</div>

<!-- Connectivity -->
<h2>Service Connectivity</h2>
<div class="pills">
  ${ok?`<span class="pill pill-ok">${ok} reachable</span>`:''}
  ${slow?`<span class="pill pill-slow">${slow} slow</span>`:''}
  ${fail?`<span class="pill pill-fail">${fail} unreachable</span>`:''}
  ${pct!==null?`<span class="pill ${pct>=90?'pill-ok':'pill-fail'}">${pct}% reachable</span>`:''}
</div>
<table>
  <tr><th>Category</th><th>Service</th><th>Status</th><th>Response</th></tr>
  ${svcRows}
</table>

<!-- Manual Tests -->
<div class="page-break"></div>
<h2>Manual Tests</h2>
<div class="pills">
  ${mPass?`<span class="pill pill-ok">${mPass} passed</span>`:''}
  ${mFail?`<span class="pill pill-fail">${mFail} failed</span>`:''}
  ${mNA?`<span class="pill pill-na">${mNA} N/A</span>`:''}
</div>
<table>
  <tr><th style="width:36px">#</th><th>Test Action</th><th style="width:60px;text-align:center">Result</th><th>Notes &amp; Photos</th></tr>
  ${manRows}
</table>
</body>
</html>`;

  // Download as HTML file — user opens it and uses browser Print → Save as PDF
  // (avoids pop-up blocker entirely; works in all environments)
  download('wifinity_go_live_report.html', html, 'text/html');
  showToast('Report downloaded — open the file and use Print → Save as PDF');
  closeExport();
}

function download(filename, content, type) {
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([content], {type}));
  a.download = filename;
  a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 1000);
}

function updateShareUrl() {
  try {
    // Strip photos from ssidResults (too large for URL)
    const ssidResultsNoPhotos = {};
    Object.entries(ssidResults).forEach(([ssid, r]) => {
      ssidResultsNoPhotos[ssid] = {
        speed: r.speed || {},
        conn:  r.conn  || {},
        connMs: r.connMs || {},
        manual: {}
      };
      Object.entries(r.manual || {}).forEach(([id, val]) => {
        ssidResultsNoPhotos[ssid].manual[id] = { pf: val.pf, na: val.na, notes: val.notes };
      });
    });
    // Strip photos from global manualResults too
    const manualNoPhotos = {};
    Object.entries(manualResults).forEach(([id, val]) => {
      manualNoPhotos[id] = { pf: val.pf, na: val.na, notes: val.notes };
    });
    const data = {
      ts: Date.now(),
      meta: meta(),
      ssidResults: ssidResultsNoPhotos,
      manual: manualNoPhotos,
      bespoke: bespokeTests,
      customSvcs: customServices
    };
    const encoded = btoa(encodeURIComponent(JSON.stringify(data)));
    const url = location.href.split('?')[0] + '?r=' + encoded;
    document.getElementById('shareUrl').value = url;
    document.getElementById('share-note').textContent = 'Note: uploaded photos are not included in the share link.';
  } catch(e) {
    document.getElementById('shareUrl').value = '';
    document.getElementById('share-note').textContent = 'Share link could not be generated.';
  }
}

function copyShareUrl() {
  const inp = document.getElementById('shareUrl');
  if (!inp.value) { showToast('No share link available'); return; }
  navigator.clipboard.writeText(inp.value)
    .then(() => showToast('Link copied'))
    .catch(() => { inp.select(); document.execCommand('copy'); showToast('Link copied'); });
}

function openExport() {
  document.getElementById('exportModal').classList.add('open');
  // Generate share URL lazily so it never blocks the modal opening
  setTimeout(updateShareUrl, 50);
}
function closeExport() { document.getElementById('exportModal').classList.remove('open'); }
document.getElementById('exportModal').addEventListener('click', e => { if (e.target.id==='exportModal') closeExport(); });

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2200);
}

// ═══════════════════════════════════════════════════════════
// RESTORE FROM URL
// ═══════════════════════════════════════════════════════════

function restoreFromUrl() {
  const r = new URLSearchParams(location.search).get('r');
  if (!r) return;
  try {
    const data = JSON.parse(decodeURIComponent(atob(r)));
    if (data.meta) {
      Object.entries(data.meta).forEach(([k, v]) => {
        if (k === 'ssids') { (v || []).forEach(s => addSSID(s)); return; }
        const el = document.getElementById('f-' + k);
        if (el) el.value = v;
      });
    }
    // Restore per-SSID results (new format)
    if (data.ssidResults) {
      Object.entries(data.ssidResults).forEach(([ssid, r]) => {
        if (!ssidResults[ssid]) ssidResults[ssid] = { speed:{}, conn:{}, connMs:{}, manual:{} };
        Object.assign(ssidResults[ssid], r);
      });
      // Show first SSID's data
      if (ssidList.length) {
        setSpeedSSID(ssidList[0]);
        setConnSSID(ssidList[0]);
        setManualSSID(ssidList[0]);
      }
    } else {
      // Legacy restore: single-SSID data, load into first SSID or global
      if (data.speed) {
        speedResults = data.speed;
        if (data.speed.download) { setSp('dl', data.speed.download); setSpBar('dl', Math.min(100, parseFloat(data.speed.download))); setSpStatus('dl', 'restored'); }
        if (data.speed.upload)   { setSp('ul', data.speed.upload);   setSpBar('ul', Math.min(100, parseFloat(data.speed.upload)/50*100)); setSpStatus('ul', 'restored'); }
        if (data.speed.latency)  { setSp('lat', data.speed.latency); setSpBar('lat', Math.max(0, 100-data.speed.latency*0.8)); setSpStatus('lat', 'restored'); }
        if (data.speed.jitter)   { setSp('jit', data.speed.jitter);  setSpBar('jit', Math.max(0, 100-data.speed.jitter*3)); setSpStatus('jit', 'restored'); }
        checkPackageTolerance();
        if (ssidList.length) { ssidResults[ssidList[0]].speed = data.speed; }
      }
      if (data.conn) {
        const firstSSID = ssidList[0];
        if (firstSSID) { ssidResults[firstSSID].conn = data.conn; ssidResults[firstSSID].connMs = data.ms || {}; }
        Object.keys(data.conn).forEach(name => setDotDisplay(name, data.conn[name], data.ms&&data.ms[name]));
        updateConnPills();
      }
    }
    // Restore bespoke tests before restoring manual results
    if (data.bespoke && data.bespoke.length) {
      bespokeTests = data.bespoke;
      bespokeIdCounter = Math.max(bespokeIdCounter, ...data.bespoke.map(t => t.id));
    }
    // Restore global (infrastructure) manual results
    if (data.manual) {
      Object.entries(data.manual).forEach(([id, val]) => {
        if (!WIRELESS_TEST_IDS.has(Number(id))) {
          manualResults[id] = val;
        }
      });
    }
    buildManualTests();
    updateManualCounts();
    // Restore custom connectivity services
    if (data.customSvcs && data.customSvcs.length) {
      data.customSvcs.forEach(svc => {
        document.getElementById('cust-svc-name').value = svc.name;
        document.getElementById('cust-svc-url').value  = svc.url;
        addCustomService();
      });
    }
    renderAllSSIDSwitchers();
    switchTab('tab-manual', document.querySelectorAll('.tab')[1], true);
    showToast('Restored shared report');
  } catch(e) { console.error('Restore error:', e); }
}

// ═══════════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════════

setInterval(() => {
  document.getElementById('clock').textContent = new Date().toLocaleTimeString('en-GB');
}, 1000);

// Set today's date
document.getElementById('f-date').value = new Date().toISOString().slice(0,10);

buildSSIDPresets();
buildSvcUI();
buildManualTests();
buildSSIDTests();
restoreFromUrl();
updateLocks();
renderAllSSIDSwitchers();
</script>
</body>
</html>
