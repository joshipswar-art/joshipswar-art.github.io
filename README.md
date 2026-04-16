# joshipswar-art.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WL App Implementation Playbook — Deliverect</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --green-deep: #0E2820;
  --green-dark: #1A3C2E;
  --green-mid: #2D6A4F;
  --green-brand: #3A8C61;
  --green-light: #C8EDD8;
  --green-pale: #EEF8F3;
  --lime: #B5E550;
  --white: #FFFFFF;
  --off-white: #F7F8F6;
  --gray-50: #F3F4F2;
  --gray-100: #E6E8E4;
  --gray-200: #CDD0CA;
  --gray-300: #B0B4AC;
  --gray-400: #8D9189;
  --gray-600: #474B45;
  --gray-700: #363A35;
  --gray-800: #1E2120;
  --amber-bg: #FFF8EC;
  --amber-border: #F5C878;
  --amber-text: #7A4F00;
  --red-bg: #FEF2F0;
  --red-border: #F5B8B2;
  --red-text: #7F1D1D;
  --blue-bg: #EFF6FF;
  --blue-border: #BFDBFE;
  --blue-text: #1E40AF;
  --sidebar-w: 272px;
  --header-h: 60px;
  --r: 8px;
  --r-lg: 12px;
  --font: 'DM Sans', sans-serif;
  --mono: 'DM Mono', monospace;
  --sh: 0 1px 3px rgba(0,0,0,0.06), 0 1px 2px rgba(0,0,0,0.04);
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { font-size: 15px; }
body { font-family: var(--font); background: var(--off-white); color: var(--gray-800); line-height: 1.6; }

/* ── LAYOUT ── */
.app { display: flex; min-height: 100vh; }

/* ── SIDEBAR ── */
.sidebar {
  width: var(--sidebar-w); background: var(--green-deep);
  position: fixed; top: 0; left: 0; bottom: 0;
  display: flex; flex-direction: column;
  overflow-y: auto; z-index: 100;
}
.sb-brand {
  padding: 18px 16px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.07);
  display: flex; align-items: center; gap: 10px;
}
.sb-logo {
  width: 30px; height: 30px; background: var(--lime);
  border-radius: 7px; display: flex; align-items: center; justify-content: center;
  font-size: 14px; font-weight: 700; color: var(--green-deep); flex-shrink: 0;
}
.sb-name { font-size: 13px; font-weight: 600; color: var(--white); line-height: 1.2; }
.sb-sub { font-size: 10px; color: rgba(255,255,255,0.35); letter-spacing: 0.03em; }

.sb-section { padding: 14px 8px 4px; }
.sb-section-label {
  font-size: 9.5px; font-weight: 600; color: rgba(255,255,255,0.25);
  letter-spacing: 0.1em; text-transform: uppercase;
  padding: 0 8px; margin-bottom: 3px;
}
.nav-item {
  display: flex; align-items: center; gap: 9px;
  padding: 7px 10px; border-radius: var(--r);
  cursor: pointer; color: rgba(255,255,255,0.55);
  font-size: 13px; transition: all 0.13s;
  margin-bottom: 1px; user-select: none;
}
.nav-item:hover { background: rgba(255,255,255,0.07); color: rgba(255,255,255,0.9); }
.nav-item.active { background: rgba(181,229,80,0.14); color: var(--lime); }
.nav-item.phase-done .nd { background: var(--green-brand); border-color: var(--green-brand); color: white; }
.nav-item.phase-done .nd::after {
  content: ''; display: block; width: 5px; height: 8px;
  border: 1.5px solid white; border-top: none; border-left: none;
  transform: rotate(45deg) translate(-1px,-1px);
}
.nd {
  width: 20px; height: 20px; border-radius: 50%;
  border: 1.5px solid rgba(255,255,255,0.18);
  display: flex; align-items: center; justify-content: center;
  font-size: 10px; font-weight: 600; color: rgba(255,255,255,0.35);
  flex-shrink: 0; font-family: var(--mono);
}
.nav-item.active .nd { border-color: var(--lime); background: var(--lime); color: var(--green-deep); }
.nav-dur { font-size: 10px; color: rgba(255,255,255,0.2); font-family: var(--mono); margin-left: auto; }

/* ── MAIN ── */
.main { margin-left: var(--sidebar-w); flex: 1; display: flex; flex-direction: column; }
.topbar {
  background: var(--white); border-bottom: 1px solid var(--gray-100);
  height: var(--header-h); display: flex; align-items: center;
  padding: 0 40px; position: sticky; top: 0; z-index: 50; gap: 8px;
}
.tb-crumb { font-size: 12px; color: var(--gray-400); display: flex; align-items: center; gap: 6px; }
.tb-crumb .cur { color: var(--gray-700); font-weight: 500; }
.tb-right { margin-left: auto; display: flex; align-items: center; gap: 10px; }
.badge {
  font-size: 11px; font-family: var(--mono);
  padding: 3px 8px; border-radius: 20px;
}
.badge-gray { background: var(--gray-50); border: 1px solid var(--gray-100); color: var(--gray-400); }
.badge-orange { background: #FFF0E8; border: 1px solid #FECBA7; color: #C2410C; font-family: var(--font); font-weight: 500; }

.content { flex: 1; padding: 40px 48px 100px; max-width: 840px; }

/* ── PAGE HEADER ── */
.phase-eyebrow {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: 11px; font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase;
  color: var(--green-brand); margin-bottom: 7px;
}
.pe-num {
  width: 18px; height: 18px; background: var(--green-brand);
  border-radius: 50%; display: inline-flex; align-items: center; justify-content: center;
  font-size: 9px; color: white; font-weight: 700;
}
h1.ph { font-size: 27px; font-weight: 600; color: var(--gray-800); line-height: 1.2; margin-bottom: 10px; }
.phase-meta { display: flex; align-items: center; gap: 10px; margin-bottom: 24px; flex-wrap: wrap; }
.chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: 12px; font-weight: 500; padding: 4px 10px;
  border-radius: 20px; border: 1px solid;
}
.chip-us { background: var(--green-pale); border-color: var(--green-light); color: var(--green-mid); }
.chip-them { background: #EDFAF3; border-color: #A3D9BB; color: #1A6640; }
.chip-both { background: var(--amber-bg); border-color: var(--amber-border); color: var(--amber-text); }
.chip-dur { background: var(--gray-50); border-color: var(--gray-100); color: var(--gray-400); font-family: var(--mono); font-size: 11px; }

.phase-lead {
  font-size: 15px; color: var(--gray-600); line-height: 1.75;
  border-left: 3px solid var(--green-light); padding-left: 16px;
  margin-bottom: 32px;
}

/* ── CARDS ── */
.card {
  background: var(--white); border: 1px solid var(--gray-100);
  border-radius: var(--r-lg); padding: 20px 24px;
  margin-bottom: 16px; box-shadow: var(--sh);
}
.card + .card-title-standalone { margin-top: 8px; }
.card-label {
  font-size: 11px; font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase;
  color: var(--gray-400); margin-bottom: 14px;
}

/* ── FIND OUT ROWS ── */
.find-row {
  padding: 13px 0; border-top: 1px solid var(--gray-50);
  display: flex; flex-direction: column; gap: 4px;
}
.find-row:first-child { border-top: none; padding-top: 0; }
.find-q { font-size: 14px; font-weight: 500; color: var(--gray-800); }
.find-note { font-size: 12px; color: var(--gray-400); line-height: 1.5; font-style: italic; }
.find-why {
  font-size: 13px; color: var(--gray-600); line-height: 1.55;
  background: var(--gray-50); border-radius: 5px;
  padding: 6px 10px; margin-top: 2px;
}
.find-why::before { content: '→ '; color: var(--gray-300); font-size: 11px; }

/* ── PATH SPLIT ── */
.path-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.path-card {
  border-radius: var(--r-lg); padding: 16px 18px;
  border: 1.5px solid var(--gray-100);
}
.path-card.pa { border-color: var(--green-light); background: var(--green-pale); }
.path-card.pb { border-color: var(--blue-border); background: var(--blue-bg); }
.path-pill {
  font-size: 10px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase;
  margin-bottom: 4px;
}
.pa .path-pill { color: var(--green-brand); }
.pb .path-pill { color: var(--blue-text); }
.path-title { font-size: 13px; font-weight: 600; color: var(--gray-800); margin-bottom: 10px; }
.path-li { font-size: 13px; color: var(--gray-600); padding: 3px 0 3px 14px; position: relative; line-height: 1.5; }
.path-li::before { content: '–'; position: absolute; left: 0; color: var(--gray-300); }
.path-li.hi { color: #1A6640; font-weight: 500; }
.path-li.hi-b { color: var(--blue-text); font-weight: 500; }

/* ── EMAIL TEMPLATE ── */
.email-wrap { margin-top: 6px; }
.email-tog {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: 12.5px; font-weight: 500; color: var(--green-brand);
  cursor: pointer; background: none; border: none;
  font-family: var(--font); padding: 5px 0; line-height: 1;
}
.email-tog:hover { color: var(--green-mid); }
.email-panel { display: none; margin-top: 8px; border-radius: var(--r); overflow: hidden; border: 1px solid var(--gray-100); }
.email-panel.open { display: block; }
.ep-head {
  background: var(--green-deep); padding: 9px 16px;
  display: flex; align-items: center; gap: 10px;
}
.ep-subject { font-size: 11.5px; color: rgba(255,255,255,0.65); font-family: var(--mono); flex: 1; }
.ep-copy {
  font-size: 11px; color: rgba(255,255,255,0.4); background: rgba(255,255,255,0.1);
  border: none; border-radius: 4px; padding: 3px 8px;
  cursor: pointer; font-family: var(--font);
}
.ep-copy:hover { background: rgba(255,255,255,0.2); color: white; }
.ep-body {
  font-size: 12.5px; font-family: var(--mono); color: var(--gray-600);
  line-height: 1.75; padding: 14px 16px; white-space: pre-wrap;
  background: var(--gray-50); max-height: 340px; overflow-y: auto;
}

/* ── CUSTOMER TASK TABLE ── */
.task-table { width: 100%; border-collapse: collapse; }
.task-table th {
  font-size: 11px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase;
  color: var(--gray-400); text-align: left; padding: 0 14px 10px;
  border-bottom: 1px solid var(--gray-100);
}
.task-table tr { border-bottom: 1px solid var(--gray-50); }
.task-table tr:last-child { border-bottom: none; }
.task-table td { padding: 12px 14px; vertical-align: top; }
.task-name { font-size: 14px; font-weight: 500; color: var(--gray-800); }
.task-steps { margin-top: 6px; display: flex; flex-direction: column; gap: 3px; }
.task-step { font-size: 12.5px; color: var(--gray-600); padding-left: 14px; position: relative; line-height: 1.5; }
.task-step::before { content: '→'; position: absolute; left: 0; color: var(--gray-300); font-size: 11px; top: 1px; }
.task-dur {
  font-size: 12px; font-family: var(--mono); color: var(--gray-400);
  white-space: nowrap; padding-top: 2px;
}
.task-dur.crit { color: var(--red-text); font-weight: 500; }
.task-warn { margin-top: 7px; }

/* ── ALERTS ── */
.alert {
  border-radius: var(--r); padding: 10px 14px;
  font-size: 13px; line-height: 1.6; display: flex; gap: 9px;
}
.ai { flex-shrink: 0; font-size: 13px; margin-top: 1px; }
.a-warn { background: var(--amber-bg); border: 1px solid var(--amber-border); color: var(--amber-text); }
.a-crit { background: var(--red-bg); border: 1px solid var(--red-border); color: var(--red-text); }
.a-info { background: var(--blue-bg); border: 1px solid var(--blue-border); color: var(--blue-text); }
.a-tip { background: var(--green-pale); border: 1px solid var(--green-light); color: var(--green-mid); }

/* ── STEPS (for our tasks) ── */
.our-steps { display: flex; flex-direction: column; gap: 0; }
.our-step { display: flex; gap: 14px; padding: 12px 0; border-top: 1px solid var(--gray-50); }
.our-step:first-child { border-top: none; padding-top: 0; }
.os-num {
  width: 22px; height: 22px; border-radius: 50%;
  background: var(--gray-50); border: 1.5px solid var(--gray-200);
  display: flex; align-items: center; justify-content: center;
  font-size: 10px; font-weight: 600; color: var(--gray-400);
  flex-shrink: 0; margin-top: 2px; font-family: var(--mono);
}
.os-body { flex: 1; }
.os-action { font-size: 14px; font-weight: 500; color: var(--gray-800); line-height: 1.5; }
.os-note { font-size: 13px; color: var(--gray-400); margin-top: 3px; line-height: 1.55; }

/* ── ACCESS TABLE ── */
.access-table { width: 100%; border-collapse: collapse; }
.access-table th {
  font-size: 11px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase;
  color: var(--gray-400); text-align: left; padding: 0 14px 10px;
  border-bottom: 1px solid var(--gray-100);
}
.access-table tr { border-bottom: 1px solid var(--gray-50); }
.access-table tr:last-child { border-bottom: none; }
.access-table td { padding: 9px 14px; font-size: 13px; vertical-align: middle; }
.access-table td:first-child { font-weight: 500; color: var(--gray-800); }
.mono-sm { font-family: var(--mono); font-size: 12px; color: var(--gray-600); }
.role-pill {
  display: inline-block; font-size: 11px; font-weight: 500; padding: 2px 7px;
  border-radius: 4px; background: var(--amber-bg); border: 1px solid var(--amber-border); color: var(--amber-text);
}
.role-pill.crit { background: var(--red-bg); border-color: var(--red-border); color: var(--red-text); }

/* ── CHECKLIST ── */
.cl-prog-wrap { margin-bottom: 18px; }
.cl-prog-label { font-size: 12px; color: var(--gray-400); font-family: var(--mono); margin-bottom: 5px; }
.cl-bar-bg { height: 5px; background: var(--gray-100); border-radius: 3px; overflow: hidden; }
.cl-bar-fill { height: 100%; background: var(--green-brand); border-radius: 3px; transition: width 0.3s ease; }
.cl-group { margin-bottom: 22px; }
.cl-group-label {
  font-size: 11px; font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase;
  color: var(--gray-400); padding-bottom: 7px; margin-bottom: 2px;
  border-bottom: 1px solid var(--gray-100);
}
.cl-item { display: flex; align-items: flex-start; gap: 10px; padding: 7px 4px; cursor: pointer; border-radius: 6px; transition: background 0.1s; }
.cl-item:hover { background: var(--gray-50); }
.cl-box {
  width: 16px; height: 16px; flex-shrink: 0;
  border: 1.5px solid var(--gray-200); border-radius: 4px;
  margin-top: 2px; background: white; transition: all 0.15s;
  display: flex; align-items: center; justify-content: center;
}
.cl-box.chk { background: var(--green-brand); border-color: var(--green-brand); }
.cl-box.chk::after {
  content: ''; width: 4px; height: 7px;
  border: 1.5px solid white; border-top: none; border-left: none;
  transform: rotate(45deg) translate(-1px,-1px); display: block;
}
.cl-label { font-size: 13.5px; color: var(--gray-700); line-height: 1.5; flex: 1; }
.cl-item.done .cl-label { color: var(--gray-300); text-decoration: line-through; }

/* ── OBJECTIONS ── */
.obj-item { border-bottom: 1px solid var(--gray-50); }
.obj-item:last-child { border-bottom: none; }
.obj-q {
  display: flex; justify-content: space-between; align-items: flex-start; gap: 12px;
  padding: 13px 0; cursor: pointer;
  font-size: 14px; font-weight: 500; color: var(--gray-700); line-height: 1.4;
}
.obj-q:hover { color: var(--gray-800); }
.obj-caret {
  width: 18px; height: 18px; flex-shrink: 0; border-radius: 50%;
  background: var(--gray-50); border: 1px solid var(--gray-100);
  display: flex; align-items: center; justify-content: center;
  font-size: 9px; color: var(--gray-400); transition: all 0.2s; margin-top: 2px;
}
.obj-caret.open { background: var(--green-pale); border-color: var(--green-light); color: var(--green-brand); transform: rotate(90deg); }
.obj-a {
  display: none; font-size: 13.5px; color: var(--gray-600); line-height: 1.7;
  padding: 0 0 14px 18px; border-left: 2px solid var(--green-light); margin-left: 2px;
}
.obj-a.open { display: block; }

/* ── SUBMISSIONS ── */
.sub-item {
  background: var(--white); border: 1px solid var(--gray-100);
  border-radius: var(--r-lg); margin-bottom: 12px;
  box-shadow: var(--sh); overflow: hidden;
}
.sub-head {
  display: flex; align-items: center; gap: 14px;
  padding: 14px 20px; cursor: pointer; transition: background 0.1s;
}
.sub-head:hover { background: var(--gray-50); }
.sub-avatar {
  width: 36px; height: 36px; border-radius: 8px; background: var(--green-deep);
  display: flex; align-items: center; justify-content: center;
  font-size: 13px; font-weight: 700; color: var(--lime); flex-shrink: 0;
}
.sub-name { font-size: 14px; font-weight: 600; color: var(--gray-800); }
.sub-meta { font-size: 12px; color: var(--gray-400); margin-top: 1px; }
.sub-right { margin-left: auto; display: flex; align-items: center; gap: 10px; }
.mini-track { display: flex; gap: 3px; }
.mini-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--gray-100); }
.mini-dot.done { background: var(--green-brand); }
.mini-dot.cur { background: var(--lime); }
.status-pill {
  font-size: 11px; font-weight: 600; padding: 3px 9px;
  border-radius: 20px;
}
.sp-setup { background: #FFF8E8; color: #B45309; border: 1px solid #FDE68A; }
.sp-access { background: var(--blue-bg); color: #1D4ED8; border: 1px solid var(--blue-border); }
.sp-build { background: #F3E8FF; color: #6B21A8; border: 1px solid #D8B4FE; }
.sp-review { background: var(--green-pale); color: var(--green-mid); border: 1px solid var(--green-light); }
.sp-live { background: var(--green-dark); color: var(--lime); border: 1px solid var(--green-dark); }
.sub-expand { display: none; padding: 0 20px 16px; border-top: 1px solid var(--gray-50); }
.sub-expand.open { display: block; }
.sub-phase-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 7px; margin-top: 12px; }
.sph {
  border: 1px solid var(--gray-100); border-radius: var(--r);
  padding: 9px 12px; font-size: 12px; cursor: pointer;
  transition: all 0.13s; display: flex; align-items: center; gap: 8px; color: var(--gray-600);
}
.sph:hover { border-color: var(--green-brand); background: var(--green-pale); color: var(--green-mid); }
.sph.complete { background: var(--green-pale); border-color: var(--green-light); color: var(--green-mid); }
.sph-chk {
  width: 15px; height: 15px; border-radius: 50%;
  border: 1.5px solid var(--gray-200); flex-shrink: 0; transition: all 0.13s;
  display: flex; align-items: center; justify-content: center;
}
.sph.complete .sph-chk { background: var(--green-brand); border-color: var(--green-brand); }
.sph.complete .sph-chk::after {
  content: ''; width: 3px; height: 6px;
  border: 1.5px solid white; border-top: none; border-left: none;
  transform: rotate(45deg) translate(-1px,-1px); display: block;
}
.sub-actions { display: flex; gap: 8px; margin-top: 12px; }

/* ── BUTTONS ── */
.btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 8px 16px; border-radius: var(--r);
  font-size: 13.5px; font-weight: 500; cursor: pointer;
  font-family: var(--font); transition: all 0.13s; border: 1px solid;
  text-decoration: none;
}
.btn-ghost { background: var(--white); border-color: var(--gray-200); color: var(--gray-600); }
.btn-ghost:hover { background: var(--gray-50); border-color: var(--gray-300); color: var(--gray-800); }
.btn-ghost:disabled { opacity: 0.4; cursor: default; }
.btn-primary { background: var(--green-dark); border-color: var(--green-dark); color: white; }
.btn-primary:hover { background: var(--green-deep); }
.btn-done { background: var(--green-pale); border-color: var(--green-light); color: var(--green-mid); }
.btn-done:hover { background: var(--green-light); }
.btn-done.marked { background: var(--green-brand); border-color: var(--green-brand); color: white; }
.btn-sm { padding: 5px 12px; font-size: 12px; }
.btn-danger { background: white; border-color: var(--red-border); color: var(--red-text); }
.btn-danger:hover { background: var(--red-bg); }

.add-btn {
  width: 100%; padding: 13px;
  border: 2px dashed var(--gray-200); border-radius: var(--r-lg);
  background: transparent; cursor: pointer;
  font-size: 13px; font-weight: 500; color: var(--gray-400);
  font-family: var(--font); transition: all 0.13s;
  display: flex; align-items: center; justify-content: center; gap: 6px;
}
.add-btn:hover { border-color: var(--green-brand); color: var(--green-brand); background: var(--green-pale); }

/* ── PHASE NAV ── */
.phase-nav {
  display: flex; align-items: center; gap: 10px;
  margin-top: 40px; padding-top: 24px;
  border-top: 1px solid var(--gray-100);
}

/* ── MODAL ── */
.overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.4);
  display: none; align-items: center; justify-content: center; z-index: 999;
}
.overlay.open { display: flex; }
.modal {
  background: white; border-radius: var(--r-lg);
  padding: 24px 28px; width: 420px; max-width: 92vw;
  box-shadow: 0 20px 50px rgba(0,0,0,0.15);
}
.modal h3 { font-size: 16px; font-weight: 600; margin-bottom: 16px; }
.fg { margin-bottom: 14px; }
.fg label { display: block; font-size: 12px; font-weight: 500; color: var(--gray-600); margin-bottom: 5px; }
.finput {
  width: 100%; padding: 8px 12px;
  border: 1px solid var(--gray-200); border-radius: var(--r);
  font-size: 13.5px; font-family: var(--font); color: var(--gray-800); outline: none;
}
.finput:focus { border-color: var(--green-brand); box-shadow: 0 0 0 3px rgba(58,140,97,0.1); }
.fselect { background: white url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='%238D9189'/%3E%3C/svg%3E") no-repeat right 12px center; appearance: none; }
.modal-acts { display: flex; gap: 8px; justify-content: flex-end; margin-top: 20px; }

/* ── SECTIONS ── */
.ps { display: none; }
.ps.active { display: block; }

/* ── DIVIDER ── */
.section-gap { height: 24px; }

/* ── TIMELINE TABLE ── */
.tl-table { width: 100%; border-collapse: collapse; }
.tl-table th {
  font-size: 11px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase;
  color: var(--gray-400); text-align: left; padding: 0 12px 10px;
  border-bottom: 1px solid var(--gray-100);
}
.tl-table td { padding: 10px 12px; font-size: 13px; color: var(--gray-600); border-bottom: 1px solid var(--gray-50); vertical-align: top; }
.tl-table tr:last-child td { border-bottom: none; }
.tl-table td:first-child { font-weight: 500; color: var(--gray-800); }
.tl-n {
  display: inline-flex; align-items: center; justify-content: center;
  width: 20px; height: 20px; background: var(--green-pale); border-radius: 50%;
  font-size: 10px; font-weight: 700; color: var(--green-brand);
  font-family: var(--mono); margin-right: 6px; vertical-align: middle;
}

@media (max-width: 900px) {
  :root { --sidebar-w: 240px; }
  .content { padding: 28px 24px 80px; }
  .path-grid { grid-template-columns: 1fr; }
}
@media (max-width: 640px) {
  .sidebar { display: none; }
  .main { margin-left: 0; }
  .content { padding: 20px 16px 80px; }
}
</style>
</head>
<body>
<div class="app">

<!-- ════════ SIDEBAR ════════ -->
<nav class="sidebar">
  <div class="sb-brand">
    <div class="sb-logo">D</div>
    <div>
      <div class="sb-name">Deliverect</div>
      <div class="sb-sub">WL App Playbook</div>
    </div>
  </div>

  <div class="sb-section">
    <div class="sb-section-label">Start here</div>
    <div class="nav-item active" onclick="go('overview',this)" data-p="overview">
      <div class="nd">◈</div>
      <span>Overview</span>
    </div>
    <div class="nav-item" onclick="go('subs',this)" data-p="subs">
      <div class="nd">⊞</div>
      <span>Active submissions</span>
    </div>
  </div>

  <div class="sb-section">
    <div class="sb-section-label">Phases</div>
    <div class="nav-item" onclick="go('p1',this)" data-p="p1">
      <div class="nd">1</div>
      <span>Initial inquiry</span>
      <span class="nav-dur">Day 0</span>
    </div>
    <div class="nav-item" onclick="go('p2',this)" data-p="p2">
      <div class="nd">2</div>
      <span>Customer setup</span>
      <span class="nav-dur">~1–2wk</span>
    </div>
    <div class="nav-item" onclick="go('p3',this)" data-p="p3">
      <div class="nd">3</div>
      <span>Access grant</span>
      <span class="nav-dur">1d</span>
    </div>
    <div class="nav-item" onclick="go('p4',this)" data-p="p4">
      <div class="nd">4</div>
      <span>Info + menu live ⚠</span>
      <span class="nav-dur">3–5d</span>
    </div>
    <div class="nav-item" onclick="go('p5',this)" data-p="p5">
      <div class="nd">5</div>
      <span>Build + submit</span>
      <span class="nav-dur">1–2wk</span>
    </div>
    <div class="nav-item" onclick="go('p6',this)" data-p="p6">
      <div class="nd">6</div>
      <span>Review + go-live</span>
      <span class="nav-dur">~2wk</span>
    </div>
  </div>

  <div class="sb-section">
    <div class="sb-section-label">Reference</div>
    <div class="nav-item" onclick="go('checklist',this)" data-p="checklist">
      <div class="nd">✓</div>
      <span>Pre-submit checklist</span>
    </div>
    <div class="nav-item" onclick="go('objections',this)" data-p="objections">
      <div class="nd">?</div>
      <span>Objection handling</span>
    </div>
  </div>
</nav>

<!-- ════════ MAIN ════════ -->
<div class="main">
<header class="topbar">
  <div class="tb-crumb">
    <span>Playbooks</span>
    <span style="color:var(--gray-200)">›</span>
    <span class="cur" id="tb-title">Overview</span>
  </div>
  <div class="tb-right">
    <span class="badge badge-gray">v1.0 · Apr 2026</span>
    <span class="badge badge-orange">Internal only</span>
  </div>
</header>

<div class="content">


<!-- ══════════════════════════════════════════
     OVERVIEW
══════════════════════════════════════════ -->
<div id="ps-overview" class="ps active">
  <div class="phase-eyebrow">Playbook</div>
  <h1 class="ph">WL App Implementation Playbook</h1>
  <div class="phase-meta">
    <span class="chip chip-us">Owner: Swar Joshi</span>
    <span class="chip chip-dur">8–10 weeks contract → live</span>
  </div>
  <p class="phase-lead">Takes a customer from signed contract to live app on the App Store and Google Play. A new implementation person should be able to run the full process without escalating to Swar or Kavoos for routine steps. Developer work is roughly 1–2 days — the rest is Apple/Google review cycles and waiting on the customer.</p>

  <div class="card">
    <div class="card-label">Timeline at a glance</div>
    <table class="tl-table">
      <thead><tr><th>Phase</th><th>Who waits</th><th>Duration</th></tr></thead>
      <tbody>
        <tr><td><span class="tl-n">1</span>Initial inquiry</td><td>Us</td><td>Day 0</td></tr>
        <tr><td><span class="tl-n">2</span>Customer setup</td><td>Customer</td><td style="color:var(--red-text);font-weight:500">5–7d DUNS + ~3d accounts ⚠ critical path</td></tr>
        <tr><td><span class="tl-n">3</span>Access grant</td><td>Customer</td><td>1 day</td></tr>
        <tr><td><span class="tl-n">4</span>Info collection + menu live</td><td>Customer + Us</td><td style="color:var(--red-text);font-weight:500">3–5 days ⚠ blocks submission</td></tr>
        <tr><td><span class="tl-n">5</span>Build + submission</td><td>Developer</td><td>1–2 weeks elapsed</td></tr>
        <tr><td><span class="tl-n">6</span>Review + go-live</td><td>Apple / Google</td><td>~2 wks Apple · 1–3 days Google</td></tr>
      </tbody>
    </table>
  </div>

  <div class="card">
    <div class="card-label">Key roles</div>
    <table class="tl-table">
      <thead><tr><th>Role</th><th>Responsibility in this process</th></tr></thead>
      <tbody>
        <tr><td>Implementation Lead</td><td>Customer comms, coordination, timeline, objection handling — runs this playbook</td></tr>
        <tr><td>Developer (Kavoos)</td><td>App build, Firebase, App Store Connect API, TestFlight, store submission</td></tr>
        <tr><td>Customer contact</td><td>Account setup, access grants, menu publishing, app name decision, agreements</td></tr>
      </tbody>
    </table>
  </div>

  <div class="phase-nav">
    <button class="btn btn-primary" onclick="go('p1')">Start with Phase 1 →</button>
    <button class="btn btn-ghost" onclick="go('subs')">Active submissions</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     ACTIVE SUBMISSIONS
══════════════════════════════════════════ -->
<div id="ps-subs" class="ps">
  <div class="phase-eyebrow">Dashboard</div>
  <h1 class="ph">Active submissions</h1>
  <div class="phase-meta">
    <span class="chip chip-dur">Track multiple customers in parallel</span>
  </div>
  <p class="phase-lead">Each customer tracks independently through the same 6 phases. Use this to see where everyone is at a glance and jump directly to the relevant phase content.</p>
  <div id="subs-list"></div>
  <button class="add-btn" onclick="openModal()">+ Add new customer</button>
  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('overview')">← Overview</button>
    <button class="btn btn-primary" onclick="go('p1')">Phase 1 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 1 — INITIAL INQUIRY
══════════════════════════════════════════ -->
<div id="ps-p1" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">1</span> Phase</div>
  <h1 class="ph">Initial inquiry</h1>
  <div class="phase-meta">
    <span class="chip chip-us">Us — Impl Lead</span>
    <span class="chip chip-dur">Day 0</span>
  </div>
  <p class="phase-lead">Before anything else, we need to understand the customer's existing setup. This determines which path they're on and which email to send. Nothing technical happens in this phase — it's about asking the right questions.</p>

  <div class="card">
    <div class="card-label">What to find out</div>
    <div class="find-row">
      <div class="find-q">Do they have an existing iOS app in the App Store?</div>
      <div class="find-note">Check: ask for their App Store listing URL or Apple Developer account email</div>
      <div class="find-why">If yes — skip DUNS + Apple account creation. Determines Path A or B.</div>
    </div>
    <div class="find-row">
      <div class="find-q">Do they have an existing Android app in Google Play?</div>
      <div class="find-note">Check: ask for their Play Store listing URL or Google Play Console email</div>
      <div class="find-why">If yes — skip DUNS + Google account creation. May still need Firebase setup.</div>
    </div>
    <div class="find-row">
      <div class="find-q">Who is the Apple Developer Account Holder?</div>
      <div class="find-note">Not just any admin — the Account Holder is the only person who can accept Apple agreements and request API access</div>
      <div class="find-why">Critical for phases 2–3. Must be flagged early — it's often not the day-to-day tech contact.</div>
    </div>
    <div class="find-row">
      <div class="find-q">What Google account is registered to their Play Console?</div>
      <div class="find-note">Firebase must be created with the same Google account as Play Console</div>
      <div class="find-why">Avoids the most common Firebase access issue later.</div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Path determination</div>
    <div class="path-grid">
      <div class="path-card pa">
        <div class="path-pill">Path A</div>
        <div class="path-title">No existing app</div>
        <div class="path-li">Full setup required</div>
        <div class="path-li">Start DUNS number on Day 1 — 5–7 business days</div>
        <div class="path-li">Create Apple + Google developer accounts</div>
        <div class="path-li">Firebase setup from scratch</div>
        <div class="path-li hi">Send Email A below</div>
      </div>
      <div class="path-card pb">
        <div class="path-pill">Path B</div>
        <div class="path-title">Has existing app (e.g. Flipdish)</div>
        <div class="path-li">Skip DUNS + developer account creation</div>
        <div class="path-li">Firebase may still need setup</div>
        <div class="path-li">Deliverect access must be added to existing accounts</div>
        <div class="path-li">Both Apple agreements still required</div>
        <div class="path-li hi-b">Send Email B below</div>
      </div>
    </div>
    <div class="alert a-info" style="margin-top:14px">
      <span class="ai">💬</span>
      <span><strong>Path B — common concern:</strong> "Will our existing app be replaced?" No. Both apps exist under the same developer account with separate bundle IDs. The brand fully controls when customers learn about the new app.</span>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Email A — customer has no existing app</div>
    <button class="email-tog" onclick="tog('ea')">▸ View / copy email</button>
    <div class="email-panel" id="ea">
      <div class="ep-head">
        <span class="ep-subject">Subject: [Brand] x Deliverect — Your Mobile App: Getting Started</span>
        <button class="ep-copy" onclick="copyTxt('ea-body')">Copy</button>
      </div>
      <div class="ep-body" id="ea-body">Hi [Name],

Excited to get started on your mobile app. I'll be your main point of contact throughout the build and launch process.

Before we can begin, there are a few things we need you to set up. I've laid them out below in the order they need to happen — the first step (D-U-N-S number) is time-sensitive, so if you can kick that off today, that keeps us on track.

─── STEP 1: Get a D-U-N-S Number ────────────────────────────────────────────
Apple and Google require this to verify your business as a legal entity before they'll allow you to create a developer account.

• Request at: https://www.dnb.com (select your country and business type)
• Use your official registered business name exactly as it appears on your incorporation documents
• It's free — takes approximately 5–7 business days
• Start this today: it's the only item on this list with a multi-day wait

─── STEP 2: Create Your Developer Accounts (once D-U-N-S arrives) ──────────

Apple Developer Program (iOS)
• Enroll at: https://developer.apple.com/enroll/
• Entity type: Organisation (not Individual)
• Cost: $99/year
• Important: the person who registers becomes the Account Holder — make sure it's someone senior who can sign off on agreements

Google Play Console (Android)
• Sign up at: https://play.google.com/console
• Entity type: Organisation
• Cost: $25 one-time fee
• Verify your phone number in account settings once registered (required before we can submit)

─── What happens after that? ─────────────────────────────────────────────────
Once accounts are set up, I'll send the next steps — which cover granting our team access and a quick Firebase configuration. Our developer does the heavy lifting from there.

Let me know if anything's unclear.

[Your name]</div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Email B — customer has an existing app</div>
    <button class="email-tog" onclick="tog('eb')">▸ View / copy email</button>
    <div class="email-panel" id="eb">
      <div class="ep-head">
        <span class="ep-subject">Subject: [Brand] x Deliverect — Your Mobile App: What We Need to Get Started</span>
        <button class="ep-copy" onclick="copyTxt('eb-body')">Copy</button>
      </div>
      <div class="ep-body" id="eb-body">Hi [Name],

Great to meet you. Since you already have developer accounts set up, we can move faster than usual.

Here's what we need to get started:

─── 1. Add our team to your existing accounts ───────────────────────────────

Apple Developer account:
• Add kavoos.boloorchi@deliverect.com as Admin

App Store Connect:
• Add mobile@deliverect.com as Admin
• Under Users and Access > People, make sure these are enabled for them:
  - Access to Reports
  - Access to Certificates, Identifiers & Profiles
  - Create Apps
  - Generate Individual API Keys

App Store Connect API (this requires your Account Holder — not just any admin):
• Go to: appstoreconnect.apple.com/access/integrations/api
• Account Holder clicks "Request Access"

Google Play Console:
• Add mobile@deliverect.com as Admin

─── 2. Apple agreements (Account Holder only) ───────────────────────────────
Even if these have been accepted before, Apple sometimes requires re-acceptance. Please check both:

• Apple Developer Program License Agreement
  → developer.apple.com/account

• Paid Applications Agreement
  → App Store Connect > Business > Agreements
  Note: this is required for all apps — even free ones. Apple won't allow us to create the app without it.

─── 3. Firebase (if not already set up) ─────────────────────────────────────
If you don't have a Firebase project yet, we'll need one for Android distribution. 

Important: create it using the same Google account as your Play Console account.
• Go to: https://firebase.google.com/
• Create a new project, name it after your brand (e.g. "your-brand-app")
• In Project Settings > Users and Permissions, add mobile@deliverect.com as Editor
• In Google Cloud Console (console.cloud.google.com > IAM & Admin > IAM), also add mobile@deliverect.com as Service Account Admin — this is a separate step from Firebase

Once these are in place, we're ready to build. Let me know if you have questions.

[Your name]</div>
    </div>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('overview')">← Overview</button>
    <button class="btn btn-done" id="done-p1" onclick="done('p1','p2')">Mark phase done</button>
    <button class="btn btn-primary" onclick="go('p2')">Phase 2 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 2 — CUSTOMER SETUP
══════════════════════════════════════════ -->
<div id="ps-p2" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">2</span> Phase</div>
  <h1 class="ph">Customer setup</h1>
  <div class="phase-meta">
    <span class="chip chip-them">Customer — to do</span>
    <span class="chip chip-dur">~1–2 weeks</span>
  </div>
  <p class="phase-lead">Everything in this phase is on the customer. Our job is to have sent the right email in Phase 1 and to follow up if they go quiet. The DUNS number is the only thing with a meaningful wait — everything else can be done in 1–2 days once it arrives.</p>

  <div class="alert a-crit" style="margin-bottom: 20px;">
    <span class="ai">⚠</span>
    <span><strong>Critical path:</strong> The DUNS number (5–7 business days) gates everything else. If the customer didn't start it on Day 1, the whole timeline shifts by a week. Chase them immediately if no confirmation within 24 hours of your email.</span>
  </div>

  <div class="card">
    <div class="card-label">What the customer needs to complete — Path A (no existing app)</div>
    <table class="task-table">
      <thead><tr><th style="width:34%">Task</th><th>Steps</th><th style="width:18%">Timeline</th></tr></thead>
      <tbody>
        <tr>
          <td>
            <div class="task-name">D-U-N-S number</div>
          </td>
          <td>
            <div class="task-steps">
              <div class="task-step">Go to dnb.com, select country + business type</div>
              <div class="task-step">Use official registered business name exactly</div>
              <div class="task-step">Confirm receipt email from D&amp;B</div>
            </div>
          </td>
          <td><div class="task-dur crit">5–7 business days ⚠</div></td>
        </tr>
        <tr>
          <td>
            <div class="task-name">Apple Developer Program</div>
          </td>
          <td>
            <div class="task-steps">
              <div class="task-step">Enroll at developer.apple.com/enroll</div>
              <div class="task-step">Entity type: Organisation (not Individual)</div>
              <div class="task-step">Use a business email, not personal</div>
              <div class="task-step">Cost: $99/year</div>
            </div>
            <div class="task-warn">
              <div class="alert a-warn">
                <span class="ai">⚠</span>
                The person who registers becomes the <strong>Account Holder</strong>. This must be someone authorised to sign agreements — not a junior team member. Account Holder is the only person who can accept Apple agreements and request API access.
              </div>
            </div>
          </td>
          <td><div class="task-dur">1–2 days<br>after DUNS</div></td>
        </tr>
        <tr>
          <td>
            <div class="task-name">Google Play Console</div>
          </td>
          <td>
            <div class="task-steps">
              <div class="task-step">Sign up at play.google.com/console</div>
              <div class="task-step">Entity type: Organisation</div>
              <div class="task-step">Cost: $25 one-time</div>
              <div class="task-step">Verify phone number in account settings (required for submission)</div>
            </div>
          </td>
          <td><div class="task-dur">1 day<br>after DUNS</div></td>
        </tr>
        <tr>
          <td>
            <div class="task-name">Apple agreements <span style="color:var(--red-text);font-size:11px;font-weight:600">(Account Holder only)</span></div>
          </td>
          <td>
            <div class="task-steps">
              <div class="task-step">Accept Apple Developer Program License Agreement at developer.apple.com/account</div>
              <div class="task-step">Accept Paid Applications Agreement at App Store Connect &gt; Business &gt; Agreements</div>
            </div>
            <div class="task-warn">
              <div class="alert a-crit">
                <span class="ai">⚠</span>
                <strong>Pre-empt this objection:</strong> every customer says "our app is free, we don't need the Paid Applications Agreement." Wrong. Apple requires it for <em>all</em> new apps regardless of pricing. Non-acceptance blocks the build entirely. Also note: "Pending User Info" status may show even after acceptance — that's fine, ignore it.
              </div>
            </div>
          </td>
          <td><div class="task-dur">1 day<br>once enrolled</div></td>
        </tr>
        <tr>
          <td>
            <div class="task-name">Firebase project</div>
          </td>
          <td>
            <div class="task-steps">
              <div class="task-step">Go to firebase.google.com — sign in with the <strong>same Google account as Play Console</strong></div>
              <div class="task-step">Create new project, name it after the brand (e.g. "breka-app")</div>
              <div class="task-step">Project Settings &gt; Users and Permissions — add mobile@deliverect.com as <strong>Editor</strong></div>
              <div class="task-step">In Google Cloud Console (console.cloud.google.com) &gt; IAM &amp; Admin &gt; IAM — add mobile@deliverect.com as <strong>Service Account Admin</strong></div>
            </div>
            <div class="task-warn">
              <div class="alert a-warn">
                <span class="ai">⚠</span>
                The Google Cloud IAM step is separate from Firebase console and commonly missed. Both are required. The developer has a video walkthrough — attach it when following up.
              </div>
            </div>
          </td>
          <td><div class="task-dur">1 day</div></td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="card">
    <div class="card-label">Path B — what's different</div>
    <p style="font-size:13.5px;color:var(--gray-600);line-height:1.7;margin-bottom:12px">For customers with an existing app, skip DUNS and developer account creation. The remaining tasks are the same:</p>
    <div class="our-steps">
      <div class="our-step">
        <div class="os-num">B1</div>
        <div class="os-body">
          <div class="os-action">Apple agreements must still be accepted by the Account Holder</div>
          <div class="os-note">Same two agreements as Path A. Pre-empt the "our app is free" objection.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">B2</div>
        <div class="os-body">
          <div class="os-action">Firebase setup still required if not already done</div>
          <div class="os-note">Same steps as Path A. Must use same Google account as Play Console.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">B3</div>
        <div class="os-body">
          <div class="os-action">Deliverect access must be added to all existing accounts</div>
          <div class="os-note">Covered in detail in Phase 3.</div>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Our task this phase</div>
    <div class="alert a-tip">
      <span class="ai">💡</span>
      <span>We're waiting on the customer. Our only action is a follow-up if they go quiet for more than 48 hours. If no DUNS confirmation within 24 hours of the Phase 1 email, send a short nudge: <em>"Just checking in — any chance you've had a moment to kick off the D-U-N-S request? That one needs 5–7 days so it's worth starting today."</em></span>
    </div>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p1')">← Phase 1</button>
    <button class="btn btn-done" id="done-p2" onclick="done('p2','p3')">Mark phase done</button>
    <button class="btn btn-primary" onclick="go('p3')">Phase 3 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 3 — ACCESS GRANT
══════════════════════════════════════════ -->
<div id="ps-p3" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">3</span> Phase</div>
  <h1 class="ph">Access grant to Deliverect</h1>
  <div class="phase-meta">
    <span class="chip chip-them">Customer — to do</span>
    <span class="chip chip-us">Us — verify</span>
    <span class="chip chip-dur">1 day</span>
  </div>
  <p class="phase-lead">Customer adds our team to every platform we need to build and submit the app. Verify each item before asking the developer to start — a single missing permission will block the build.</p>

  <div class="card">
    <div class="card-label">Access required</div>
    <table class="access-table">
      <thead><tr><th>Platform</th><th>Email to add</th><th>Required role</th></tr></thead>
      <tbody>
        <tr>
          <td>Apple Developer account</td>
          <td><span class="mono-sm">kavoos.boloorchi@deliverect.com</span></td>
          <td><span class="role-pill">Admin</span></td>
        </tr>
        <tr>
          <td>App Store Connect</td>
          <td><span class="mono-sm">mobile@deliverect.com</span></td>
          <td><span class="role-pill">Admin</span></td>
        </tr>
        <tr>
          <td>App Store Connect — Additional Resources</td>
          <td>Both users above</td>
          <td><span class="role-pill">Enable all four checkboxes</span><div style="font-size:11.5px;color:var(--gray-400);margin-top:3px">Reports · Certificates · Create Apps · Generate Individual API Keys</div></td>
        </tr>
        <tr>
          <td>App Store Connect API<br><span style="font-size:11.5px;color:var(--gray-400)">Account Holder only</span></td>
          <td>—</td>
          <td>
            <span class="role-pill crit">Account Holder clicks "Request Access"</span>
            <div style="font-size:11.5px;color:var(--gray-400);margin-top:3px">appstoreconnect.apple.com/access/integrations/api</div>
          </td>
        </tr>
        <tr>
          <td>Google Play Console</td>
          <td><span class="mono-sm">mobile@deliverect.com</span></td>
          <td><span class="role-pill">Admin</span> <span style="font-size:11.5px;color:var(--red-text)">+ phone verified</span></td>
        </tr>
        <tr>
          <td>Firebase console</td>
          <td><span class="mono-sm">mobile@deliverect.com</span></td>
          <td><span class="role-pill">Editor</span> <span style="font-size:11.5px;color:var(--gray-400)">(not Viewer)</span></td>
        </tr>
        <tr>
          <td>Google Cloud IAM</td>
          <td><span class="mono-sm">mobile@deliverect.com</span></td>
          <td><span class="role-pill crit">Service Account Admin</span></td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="alert a-warn" style="margin-bottom:16px">
    <span class="ai">⚠</span>
    <span>Google Play phone verification is often overlooked. Without it, Android submission is blocked. Ask customer to check "Finish setting up your developer account" on their Play Console home screen.</span>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p2')">← Phase 2</button>
    <button class="btn btn-done" id="done-p3" onclick="done('p3','p4')">Mark phase done</button>
    <button class="btn btn-primary" onclick="go('p4')">Phase 4 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 4 — INFO + MENU LIVE
══════════════════════════════════════════ -->
<div id="ps-p4" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">4</span> Phase — Critical gate</div>
  <h1 class="ph">Info collection + menu live</h1>
  <div class="phase-meta">
    <span class="chip chip-both">Customer + Us</span>
    <span class="chip chip-dur">3–5 days</span>
  </div>
  <p class="phase-lead">Two things happen in parallel: we collect the final app details from the customer, and we get at least one location live on production. The live menu is a hard blocker — Apple and Google reviewers must be able to walk through the ordering flow during their review. A blank or broken flow means rejection.</p>

  <div class="card">
    <div class="card-label">Info to collect from customer</div>
    <table class="task-table">
      <thead><tr><th style="width:30%">Item</th><th>Notes</th></tr></thead>
      <tbody>
        <tr>
          <td><div class="task-name">App name</div></td>
          <td>
            Shown in App Store listing and on the phone home screen.
            <div class="alert a-warn" style="margin-top:8px">
              <span class="ai">⚠</span>
              Long names truncate on home screens. Recommend short names (e.g. "Breka Bakery" not "Breka Bakery &amp; Café Inc."). Offer 2–3 options for the customer to choose.
            </div>
          </td>
        </tr>
        <tr>
          <td><div class="task-name">Play Store developer name</div></td>
          <td>Shown as "Developer: [name]" in the Play Store. Usually the legal entity name.</td>
        </tr>
        <tr>
          <td><div class="task-name">Privacy policy</div></td>
          <td>URL or text. Both stores require one. If the customer doesn't have a policy, provide the standard Deliverect paragraph and confirm it covers their use case.</td>
        </tr>
        <tr>
          <td><div class="task-name">Pilot location</div></td>
          <td>Which location to launch first. Recommend starting with one — it doesn't slow down submission. Validate before rolling out to all locations.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="card">
    <div class="card-label">Menu live on production — what's needed</div>
    <div class="alert a-crit" style="margin-bottom:14px">
      <span class="ai">⚠</span>
      <span>This is the most commonly misunderstood step. The live menu is <strong>for app reviewers only</strong>, not customer-facing. A blank or broken flow causes rejection — no exceptions.</span>
    </div>
    <div class="our-steps">
      <div class="our-step">
        <div class="os-num">4.1</div>
        <div class="os-body">
          <div class="os-action">At least one location must have an active live menu on both the Mobile App Link channel AND the Online Ordering channel</div>
          <div class="os-note">Both channels. Not just one.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">4.2</div>
        <div class="os-body">
          <div class="os-action">Branding configured: app icon, cover image, colors. Menu has items and images. Location status is "active" on production.</div>
          <div class="os-note">Does not need to be marketed or distributed to end customers.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">4.3</div>
        <div class="os-body">
          <div class="os-action">Send the customer the "live menu" email — reassure them about real orders</div>
          <button class="email-tog" onclick="tog('e4')">▸ View email template</button>
          <div class="email-panel" id="e4">
            <div class="ep-head">
              <span class="ep-subject">Subject: [Brand] x Deliverect — One thing before we submit</span>
              <button class="ep-copy" onclick="copyTxt('e4-body')">Copy</button>
            </div>
            <div class="ep-body" id="e4-body">Hi [Name],

We're almost ready to submit. Before we can, Apple and Google require that at least one location has a live menu they can browse through as part of their app review process.

I know "going live" sounds like a big deal — here's what it actually means:

• It's only visible to the app reviewers, not to your customers
• No customer-facing listing appears anywhere
• Your regular ordering channels are completely unaffected
• Real customer orders through this are essentially impossible during the review period — but if anything did come through, we'd alert you immediately

Could you confirm which location you'd like us to use? We'll take care of setting it up on our end.

[Your name]</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p3')">← Phase 3</button>
    <button class="btn btn-done" id="done-p4" onclick="done('p4','p5')">Mark phase done</button>
    <button class="btn btn-primary" onclick="go('p5')">Phase 5 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 5 — BUILD + SUBMIT
══════════════════════════════════════════ -->
<div id="ps-p5" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">5</span> Phase</div>
  <h1 class="ph">App build + submission</h1>
  <div class="phase-meta">
    <span class="chip chip-us">Developer (Kavoos)</span>
    <span class="chip chip-dur">1–2 weeks elapsed</span>
  </div>
  <p class="phase-lead">This phase is developer-led. Our role is to confirm the pre-submission checklist is complete before tagging in Kavoos, then manage the customer communication once builds are submitted.</p>

  <div class="card">
    <div class="card-label">Before handing to developer</div>
    <div class="alert a-info" style="margin-bottom:0">
      <span class="ai">📋</span>
      <span>Run through the <strong><span style="cursor:pointer;text-decoration:underline" onclick="go('checklist')">Pre-submission checklist</span></strong> before handing off. Missing one item — even something seemingly small like Service Account Admin on Firebase — will block the build. Don't skip this.</span>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Developer steps</div>
    <div class="our-steps">
      <div class="our-step">
        <div class="os-num">5.1</div>
        <div class="os-body">
          <div class="os-action">Generate iOS and Android builds — apply branding, app name, config</div>
          <div class="os-note">Core dev work is ~1 day. Elapsed time is longer due to build pipeline configuration.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">5.2</div>
        <div class="os-body">
          <div class="os-action">Upload iOS build to TestFlight — send invite to customer contact</div>
          <div class="os-note">Customer tests on their own device while waiting for Apple review. Catches branding and flow issues early before the review outcome comes back.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">5.3</div>
        <div class="os-body">
          <div class="os-action">Submit iOS to App Store Review and Android to Google Play simultaneously</div>
          <div class="os-note">Google Play: 1–3 days. Apple: ~2 weeks. Cannot be expedited.</div>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Our task — customer communication after submission</div>
    <button class="email-tog" onclick="tog('e5')">▸ View submission email template</button>
    <div class="email-panel" id="e5">
      <div class="ep-head">
        <span class="ep-subject">Subject: [Brand] x Deliverect — App submitted — what happens next</span>
        <button class="ep-copy" onclick="copyTxt('e5-body')">Copy</button>
      </div>
      <div class="ep-body" id="e5-body">Hi [Name],

Both iOS and Android builds are submitted and in review.

Timeline from here:
• Google Play review: typically 1–3 days
• Apple App Store review: approximately 2 weeks (can vary — we can't influence this)
• Once both are approved, we confirm a go-live date with you

Realistic estimate: 3–4 weeks from today.

TestFlight:
We've sent you a TestFlight invite to [email]. Accept it and test the iOS app on your own device while the review is running — it's the same build that's been submitted. If you spot anything, flag it to us now.

One recommendation on timing:
Please don't notify your customers about the new app or cancel your existing platform until both apps are approved and you've tested them. We want to avoid any gap where customers can't place orders.

Any questions, I'm here.

[Your name]</div>
    </div>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p4')">← Phase 4</button>
    <button class="btn btn-done" id="done-p5" onclick="done('p5','p6')">Mark phase done</button>
    <button class="btn btn-primary" onclick="go('p6')">Phase 6 →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     PHASE 6 — REVIEW + GO-LIVE
══════════════════════════════════════════ -->
<div id="ps-p6" class="ps">
  <div class="phase-eyebrow"><span class="pe-num">6</span> Phase</div>
  <h1 class="ph">Review + go-live</h1>
  <div class="phase-meta">
    <span class="chip chip-both">Apple / Google + Both</span>
    <span class="chip chip-dur">~2 weeks (Apple)</span>
  </div>
  <p class="phase-lead">We're mostly waiting. Apple is the bottleneck — plan for 2–3 weeks conservatively. While the review runs, the customer tests via TestFlight. Once both stores approve, the customer controls when they go live. Don't let them rush the transition.</p>

  <div class="card">
    <div class="card-label">Review phases</div>
    <div class="our-steps">
      <div class="our-step">
        <div class="os-num">6.1</div>
        <div class="os-body">
          <div class="os-action">Apple App Store Review — ~2 weeks</div>
          <div class="os-note">Cannot be expedited. Variable. Apple is the bottleneck. No action from us while in review.</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">6.2</div>
        <div class="os-body">
          <div class="os-action">Google Play Review — 1–3 days (runs in parallel)</div>
        </div>
      </div>
      <div class="our-step">
        <div class="os-num">6.3</div>
        <div class="os-body">
          <div class="os-action">Once both approved — confirm go-live date and transition plan with customer</div>
          <div class="alert a-warn" style="margin-top:8px">
            <span class="ai">⚠</span>
            <span>Do not let the customer cancel their existing platform or notify end customers until both apps are approved <em>and</em> they've tested via TestFlight. Avoid any window where customers can't order.</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p5')">← Phase 5</button>
    <button class="btn btn-done marked" id="done-p6" onclick="done('p6',null)">Mark as live 🎉</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     CHECKLIST
══════════════════════════════════════════ -->
<div id="ps-checklist" class="ps">
  <div class="phase-eyebrow">Reference</div>
  <h1 class="ph">Pre-submission checklist</h1>
  <div class="phase-meta">
    <span class="chip chip-us">Impl Lead — run before Phase 5</span>
  </div>
  <p class="phase-lead">Complete every item before handing off to the developer. Do not start the build until this is fully checked — a single missing permission blocks the whole thing.</p>
  <div class="card">
    <div class="cl-prog-wrap">
      <div class="cl-prog-label" id="cl-label">0 / 21 complete</div>
      <div class="cl-bar-bg"><div class="cl-bar-fill" id="cl-fill" style="width:0%"></div></div>
    </div>
    <div class="cl-group">
      <div class="cl-group-label">Customer setup</div>
      <div id="clg0"></div>
    </div>
    <div class="cl-group">
      <div class="cl-group-label">Access granted to Deliverect</div>
      <div id="clg1"></div>
    </div>
    <div class="cl-group">
      <div class="cl-group-label">Content &amp; configuration</div>
      <div id="clg2"></div>
    </div>
  </div>
  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('p4')">← Phase 4</button>
    <button class="btn btn-primary" onclick="go('p5')">Phase 5: Build →</button>
  </div>
</div>


<!-- ══════════════════════════════════════════
     OBJECTIONS
══════════════════════════════════════════ -->
<div id="ps-objections" class="ps">
  <div class="phase-eyebrow">Reference</div>
  <h1 class="ph">Objection handling</h1>
  <div class="phase-meta">
    <span class="chip chip-us">Impl Lead</span>
    <span class="chip chip-dur">Quick reference</span>
  </div>
  <p class="phase-lead">Every customer raises the same objections. These are the five that come up in nearly every implementation — know them before you're on a call.</p>
  <div class="card">
    <div id="obj-list"></div>
  </div>
  <div class="phase-nav">
    <button class="btn btn-ghost" onclick="go('overview')">← Overview</button>
  </div>
</div>


</div><!-- /content -->
</div><!-- /main -->
</div><!-- /app -->

<!-- ════════ ADD MODAL ════════ -->
<div class="overlay" id="overlay">
  <div class="modal">
    <h3>Add new customer</h3>
    <div class="fg">
      <label>Customer / brand name</label>
      <input type="text" class="finput" id="m-brand" placeholder="e.g. Breka Bakery">
    </div>
    <div class="fg">
      <label>Contact name</label>
      <input type="text" class="finput" id="m-contact" placeholder="e.g. Sarah Chen">
    </div>
    <div class="fg">
      <label>Current phase</label>
      <select class="finput fselect" id="m-phase">
        <option value="0">Phase 1 — Initial inquiry</option>
        <option value="1">Phase 2 — Customer setup</option>
        <option value="2">Phase 3 — Access grant</option>
        <option value="3">Phase 4 — Info + menu live</option>
        <option value="4">Phase 5 — Build + submit</option>
        <option value="5">Phase 6 — Review + go-live</option>
      </select>
    </div>
    <div class="fg">
      <label>Path</label>
      <select class="finput fselect" id="m-path">
        <option value="A">Path A — No existing app</option>
        <option value="B">Path B — Existing app</option>
      </select>
    </div>
    <div class="modal-acts">
      <button class="btn btn-ghost" onclick="closeModal()">Cancel</button>
      <button class="btn btn-primary" onclick="addSub()">Add</button>
    </div>
  </div>
</div>

<script>
const PHASES = ['P1: Inquiry','P2: Setup','P3: Access','P4: Info+Menu','P5: Build','P6: Review'];
const STATUS = [
  {l:'Inquiry',c:'sp-setup'},{l:'Setup',c:'sp-setup'},{l:'Access',c:'sp-access'},
  {l:'Info + Menu',c:'sp-access'},{l:'Build',c:'sp-build'},{l:'Review',c:'sp-review'}
];
const PAGE_TITLES = {
  overview:'Overview', subs:'Active submissions',
  p1:'Phase 1 — Initial inquiry', p2:'Phase 2 — Customer setup',
  p3:'Phase 3 — Access grant', p4:'Phase 4 — Info + menu live',
  p5:'Phase 5 — Build + submit', p6:'Phase 6 — Review + go-live',
  checklist:'Pre-submission checklist', objections:'Objection handling'
};

const CL = {
  0: [
    'DUNS number obtained and confirmed',
    'Apple Developer Program enrolled (Organisation, $99/yr)',
    'Google Play Console created (Organisation, $25)',
    'Apple Developer Program License Agreement accepted by Account Holder',
    'Paid Applications Agreement accepted by Account Holder (free apps too)',
    'Google Play Console — phone number verified'
  ],
  1: [
    'kavoos.boloorchi@deliverect.com added as Admin in Apple Developer',
    'mobile@deliverect.com added as Admin in App Store Connect',
    'All four Additional Resources enabled for both users in App Store Connect',
    'App Store Connect API: Account Holder clicked "Request Access"',
    'mobile@deliverect.com added as Admin in Google Play Console',
    'Firebase project created with same Google account as Play Console',
    'mobile@deliverect.com added as Editor in Firebase console',
    'mobile@deliverect.com added as Service Account Admin in Google Cloud IAM'
  ],
  2: [
    'App name confirmed (short, no truncation)',
    'Play Store developer account name confirmed',
    'Privacy policy URL or standard paragraph approved',
    'Pilot location confirmed',
    'Active menu published on Mobile App Link channel',
    'Active menu published on Online Ordering channel',
    'Branding configured: icon, cover image, colors, fonts'
  ]
};

const OBJECTIONS = [
  { q: '"Will our existing app (Flipdish / Olo / etc.) disappear?"', a: 'No. The two apps are completely independent, with separate bundle IDs under the same developer account. Your existing app stays live and unchanged. Customers will only discover the new app when your brand chooses to communicate it — the chance of a customer stumbling onto an undistributed app by searching is very low. You control the transition entirely. Recommendation: wait until the new app is approved and tested before notifying customers or cancelling the old platform.' },
  { q: '"Our app is free — we don\'t need the Paid Applications Agreement."', a: 'This is wrong, and it comes up in every single implementation. Apple requires the Paid Applications Agreement for all new app submissions — paid or free. It\'s an Apple platform requirement, not a Deliverect one. If this isn\'t accepted by the Account Holder, the developer can\'t create the app in App Store Connect. Note: "Pending User Info" status sometimes persists after acceptance — that can be ignored.' },
  { q: '"If we publish the menu for review, will real customers be able to order?"', a: 'No. Publishing on the Mobile App Link channel makes the ordering flow accessible to Apple and Google reviewers during their internal review process — it doesn\'t appear in any customer-facing listing. If an order somehow came through (very unlikely), we\'d flag it to you immediately. Your existing ordering channels are completely unaffected.' },
  { q: '"We want to launch at all locations at once."', a: 'You can, but it\'s not what we recommend. Starting with one location lets you validate the full ordering flow, confirm menu display, and catch any integration issues before rolling out. Adding locations afterwards is quick on our end and doesn\'t require a new app submission.' },
  { q: '"The setup feels like a lot — can you simplify it?"', a: 'The DUNS step is the only one with a meaningful wait (5–7 days). Everything else is 1–2 days of work. Frame it as: "Start the DUNS today, we\'ll guide you through the rest once it arrives." Once accounts are created, we handle the technical heavy lifting — the customer\'s total active time is probably 2–3 hours across the whole process.' }
];

let clState = {};
let objOpen = {};
let subs = [
  { id:1, brand:'Breka Bakery', contact:'James Park', phase:2, path:'A', phases:[true,true,false,false,false,false] },
  { id:2, brand:'Burgertory', contact:'Mei Santos', phase:4, path:'B', phases:[true,true,true,true,false,false] }
];
let nextId = 3;
let expanded = {};

function go(id, el) {
  document.querySelectorAll('.ps').forEach(s => s.classList.remove('active'));
  document.getElementById('ps-' + id).classList.add('active');
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  if (el) el.classList.add('active');
  else { const t = document.querySelector('[data-p="'+id+'"]'); if(t) t.classList.add('active'); }
  document.getElementById('tb-title').textContent = PAGE_TITLES[id] || id;
  if (id === 'checklist') renderCL();
  if (id === 'subs') renderSubs();
  if (id === 'objections') renderObj();
  window.scrollTo({top:0, behavior:'smooth'});
}

function tog(id) {
  const p = document.getElementById(id);
  const b = p.previousElementSibling;
  p.classList.toggle('open');
  const isOpen = p.classList.contains('open');
  b.textContent = (isOpen ? b.textContent.replace('▸','▾').replace('View','Hide') : b.textContent.replace('▾','▸').replace('Hide','View'));
}

function copyTxt(id) {
  const el = document.getElementById(id);
  navigator.clipboard.writeText(el.innerText).then(() => {
    const btn = el.closest('.email-panel').querySelector('.ep-copy');
    if (btn) { const orig = btn.textContent; btn.textContent = 'Copied!'; setTimeout(()=>btn.textContent=orig, 2000); }
  });
}

function done(phaseId, next) {
  const btn = document.getElementById('done-'+phaseId);
  if (btn) { btn.classList.add('marked'); btn.textContent = 'Done ✓'; }
  const dot = document.querySelector('[data-p="'+phaseId+'"]');
  if (dot) dot.classList.add('phase-done');
  if (next) setTimeout(()=>go(next), 380);
}

function renderCL() {
  const all = Object.values(CL).flat();
  const total = all.length;
  const doneCount = Object.values(clState).filter(Boolean).length;
  document.getElementById('cl-label').textContent = doneCount + ' / ' + total + ' complete';
  document.getElementById('cl-fill').style.width = (total ? Math.round(doneCount/total*100) : 0) + '%';
  [0,1,2].forEach(g => {
    const el = document.getElementById('clg'+g);
    if (!el) return;
    el.innerHTML = CL[g].map((item,i) => {
      const k = g+'-'+i; const chk = !!clState[k];
      return `<div class="cl-item${chk?' done':''}" onclick="toggleCL('${k}')">
        <div class="cl-box${chk?' chk':''}"></div>
        <span class="cl-label">${item}</span>
      </div>`;
    }).join('');
  });
}

function toggleCL(k) { clState[k] = !clState[k]; renderCL(); }

function renderObj() {
  const el = document.getElementById('obj-list');
  if (!el) return;
  el.innerHTML = OBJECTIONS.map((o,i) => `
    <div class="obj-item">
      <div class="obj-q" onclick="toggleObj(${i})">
        <span>${o.q}</span>
        <span class="obj-caret${objOpen[i]?' open':''}" id="oc${i}">▶</span>
      </div>
      <div class="obj-a${objOpen[i]?' open':''}">${o.a}</div>
    </div>`).join('');
}
function toggleObj(i) { objOpen[i]=!objOpen[i]; renderObj(); }

function renderSubs() {
  const el = document.getElementById('subs-list');
  if (!el) return;
  if (!subs.length) { el.innerHTML = '<p style="font-size:13px;color:var(--gray-400);text-align:center;padding:28px 0">No active submissions yet.</p>'; return; }
  el.innerHTML = subs.map(s => {
    const st = STATUS[s.phase] || {l:'Live',c:'sp-live'};
    const init = s.brand.split(' ').map(w=>w[0]).join('').slice(0,2).toUpperCase();
    const exp = !!expanded[s.id];
    return `<div class="sub-item">
      <div class="sub-head" onclick="toggleSub(${s.id})">
        <div class="sub-avatar">${init}</div>
        <div>
          <div class="sub-name">${s.brand}</div>
          <div class="sub-meta">${s.contact} · Path ${s.path}</div>
        </div>
        <div class="sub-right">
          <div class="mini-track">
            ${s.phases.map((d,i)=>`<div class="mini-dot${d?' done':(i===s.phase?' cur':'')}"></div>`).join('')}
          </div>
          <span class="status-pill ${st.c}">${st.l}</span>
        </div>
      </div>
      <div class="sub-expand${exp?' open':''}" id="se${s.id}">
        <div style="font-size:12px;color:var(--gray-400);padding-top:12px;margin-bottom:4px">Click a phase to navigate to it</div>
        <div class="sub-phase-grid">
          ${PHASES.map((name,i)=>{
            const pKey = 'p'+(i+1);
            return `<div class="sph${s.phases[i]?' complete':''}" onclick="go('${pKey}')">
              <div class="sph-chk"></div>
              <span>${name}</span>
            </div>`;
          }).join('')}
        </div>
        <div class="sub-actions">
          <button class="btn btn-ghost btn-sm" onclick="advSub(${s.id},event)">Advance phase</button>
          <button class="btn btn-danger btn-sm" onclick="remSub(${s.id},event)">Remove</button>
        </div>
      </div>
    </div>`;
  }).join('');
}

function toggleSub(id) { expanded[id]=!expanded[id]; renderSubs(); }
function advSub(id,e) { e.stopPropagation(); const s=subs.find(x=>x.id===id); if(s&&s.phase<5){s.phases[s.phase]=true;s.phase++;renderSubs();} }
function remSub(id,e) { e.stopPropagation(); subs=subs.filter(x=>x.id!==id); renderSubs(); }

function openModal() { document.getElementById('overlay').classList.add('open'); }
function closeModal() { document.getElementById('overlay').classList.remove('open'); }
function addSub() {
  const brand = document.getElementById('m-brand').value.trim();
  const contact = document.getElementById('m-contact').value.trim();
  const phase = parseInt(document.getElementById('m-phase').value);
  const path = document.getElementById('m-path').value;
  if (!brand) return;
  subs.push({ id:nextId++, brand, contact:contact||'—', phase, path, phases:Array(6).fill(false).map((_,i)=>i<phase) });
  closeModal();
  document.getElementById('m-brand').value='';
  document.getElementById('m-contact').value='';
  renderSubs();
}
document.getElementById('overlay').addEventListener('click', e => { if(e.target===document.getElementById('overlay')) closeModal(); });

renderCL(); renderObj(); renderSubs();
</script>
</body>
</html>
