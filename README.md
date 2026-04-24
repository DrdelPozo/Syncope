# Syncope
TFG síncope Urgencias
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Síncope — Evaluación Clínica Urgencias</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Syne:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#0b1320;--bg2:#111c2e;--bg3:#16243a;--panel:#1a2d46;
  --border:rgba(255,255,255,0.08);--border2:rgba(255,255,255,0.14);
  --text:#e8edf5;--muted:#7a90aa;
  --reflejo:#00c9a7;--reflejo-dim:rgba(0,201,167,0.12);
  --ho:#4ea8de;--ho-dim:rgba(78,168,222,0.12);
  --cardiaco:#f07167;--cardiaco-dim:rgba(240,113,103,0.12);
  --warn:#ffd166;--warn-dim:rgba(255,209,102,0.12);
  --danger:#ef233c;--danger-dim:rgba(239,35,60,0.12);
  --ok:#06d6a0;--radius:10px;
  --font:'Syne',sans-serif;--mono:'JetBrains Mono',monospace;
}
*{box-sizing:border-box;margin:0;padding:0;}
body{background:var(--bg);color:var(--text);font-family:var(--font);min-height:100vh;font-size:15px;line-height:1.5;}
.app{display:flex;min-height:100vh;}
.sidebar{width:280px;min-height:100vh;background:var(--bg2);border-right:1px solid var(--border);position:sticky;top:0;height:100vh;overflow-y:auto;flex-shrink:0;padding:24px 0;}
.main{flex:1;padding:32px 28px;max-width:860px;}
.app-header{padding:0 20px 20px;border-bottom:1px solid var(--border);margin-bottom:20px;}
.app-logo{font-size:11px;letter-spacing:0.15em;color:var(--muted);text-transform:uppercase;font-family:var(--mono);margin-bottom:6px;}
.app-title{font-size:18px;font-weight:700;color:var(--text);}
.nav-item{display:flex;align-items:center;gap:10px;padding:10px 20px;cursor:pointer;font-size:13px;color:var(--muted);border-left:3px solid transparent;transition:all 0.15s;}
.nav-item:hover{color:var(--text);background:rgba(255,255,255,0.04);}
.nav-item.active{color:var(--text);border-left-color:var(--reflejo);background:rgba(0,201,167,0.06);}
.nav-dot{width:8px;height:8px;border-radius:50%;background:var(--border2);flex-shrink:0;transition:background 0.2s;}
.nav-item.done .nav-dot{background:var(--ok);}
.nav-item.active .nav-dot{background:var(--reflejo);}
.nav-num{font-family:var(--mono);font-size:10px;color:var(--muted);margin-left:auto;}
.btn-reset{display:block;width:calc(100% - 40px);margin:0 20px;padding:9px;border-radius:7px;font-family:var(--font);font-size:13px;font-weight:600;cursor:pointer;border:1px solid var(--border2);background:transparent;color:var(--muted);transition:all 0.15s;text-align:center;}
.btn-reset:hover{border-color:var(--danger);color:var(--danger);background:var(--danger-dim);}
.compass-box{margin:20px;background:var(--bg3);border:1px solid var(--border);border-radius:var(--radius);padding:16px;}
.compass-title{font-size:10px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono);margin-bottom:14px;}
.bar-row{display:flex;align-items:center;gap:8px;margin-bottom:8px;}
.bar-label{font-size:12px;width:66px;flex-shrink:0;font-weight:600;}
.bar-label.r{color:var(--reflejo);}
.bar-label.h{color:var(--ho);}
.bar-label.c{color:var(--cardiaco);}
.bar-track{flex:1;height:7px;background:rgba(255,255,255,0.07);border-radius:4px;overflow:hidden;}
.bar-fill{height:100%;border-radius:4px;transition:width 0.4s ease;width:0%;}
.bar-fill.r{background:var(--reflejo);}
.bar-fill.h{background:var(--ho);}
.bar-fill.c{background:var(--cardiaco);}
.bar-pct{font-family:var(--mono);font-size:11px;color:var(--muted);width:28px;text-align:right;}
.orientation-badge{margin-top:14px;padding:8px 12px;border-radius:6px;font-size:12px;font-weight:600;text-align:center;background:var(--bg);border:1px solid var(--border);color:var(--muted);transition:all 0.3s;font-family:var(--mono);}
.risk-box{margin:0 20px 16px;padding:14px;border-radius:var(--radius);background:var(--bg3);border:1px solid var(--border);}
.risk-title{font-size:10px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono);margin-bottom:10px;}
.risk-level{font-size:20px;font-weight:700;text-align:center;padding:10px;border-radius:6px;transition:all 0.3s;letter-spacing:0.05em;}
.risk-low{color:var(--ok);background:rgba(6,214,160,0.1);border:1px solid rgba(6,214,160,0.25);}
.risk-mid{color:var(--warn);background:rgba(255,209,102,0.1);border:1px solid rgba(255,209,102,0.25);}
.risk-high{color:var(--danger);background:rgba(239,35,60,0.1);border:1px solid rgba(239,35,60,0.3);}
.risk-nd{color:var(--muted);background:var(--bg);border:1px solid var(--border);font-size:13px;}
.risk-action{margin-top:8px;font-size:12px;text-align:center;color:var(--muted);line-height:1.4;}
.section{display:none;animation:fadeIn 0.25s ease;}
.section.active{display:block;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}
.section-header{display:flex;align-items:baseline;gap:12px;margin-bottom:24px;padding-bottom:14px;border-bottom:1px solid var(--border);}
.section-num{font-family:var(--mono);font-size:11px;color:var(--reflejo);letter-spacing:0.1em;}
.section-title{font-size:22px;font-weight:700;}
.section-sub{font-size:13px;color:var(--muted);margin-top:4px;}
.card{background:var(--panel);border:1px solid var(--border);border-radius:var(--radius);padding:20px;margin-bottom:16px;}
.card-title{font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono);margin-bottom:14px;}
.vitals-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:12px;}
.vital-input-wrap{display:flex;flex-direction:column;gap:5px;}
.vital-label{font-size:11px;color:var(--muted);font-family:var(--mono);}
.vital-input{background:var(--bg3);border:1px solid var(--border2);border-radius:6px;padding:8px 10px;color:var(--text);font-family:var(--mono);font-size:14px;font-weight:500;width:100%;transition:border-color 0.2s;-moz-appearance:textfield;}
.vital-input::-webkit-outer-spin-button,.vital-input::-webkit-inner-spin-button{-webkit-appearance:none;}
.vital-input:focus{outline:none;border-color:var(--ho);}
.vital-input.alert{border-color:var(--danger);background:var(--danger-dim);}
.vital-input.warn{border-color:var(--warn);background:var(--warn-dim);}
.vital-alert-msg,.vital-warn-msg{font-size:10px;font-family:var(--mono);min-height:14px;}
.vital-alert-msg{color:var(--danger);}
.vital-warn-msg{color:var(--warn);}
/* Ortostatismo */
.orto-protocol{background:var(--bg3);border:1px solid rgba(78,168,222,0.3);border-radius:8px;padding:14px;margin-bottom:14px;font-size:12px;color:var(--muted);line-height:1.7;}
.orto-protocol b{color:var(--ho);}
.orto-protocol .step{display:flex;gap:8px;margin-bottom:4px;}
.orto-protocol .step-num{color:var(--ho);font-family:var(--mono);font-weight:600;flex-shrink:0;width:18px;}
.orto-grid-full{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:10px;}
.orto-result{background:var(--bg3);border:1px solid var(--border);border-radius:6px;padding:10px 14px;font-size:12px;min-height:44px;display:flex;align-items:center;}
.orto-result.positive{border-color:var(--cardiaco);color:var(--cardiaco);background:var(--cardiaco-dim);}
.orto-result.negative{border-color:var(--ok);color:var(--ok);background:rgba(6,214,160,0.08);}
.orto-result.neutral{border-color:var(--ho);color:var(--ho);background:var(--ho-dim);}
.orto-interpretation{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:12px 16px;font-size:13px;min-height:44px;margin-top:8px;line-height:1.5;}
/* Check items */
.check-group{display:flex;flex-direction:column;gap:6px;}
.check-item{display:flex;align-items:flex-start;gap:10px;padding:9px 12px;border-radius:7px;border:1px solid transparent;cursor:pointer;transition:all 0.15s;user-select:none;}
.check-item:hover{background:rgba(255,255,255,0.04);border-color:var(--border);}
.check-item.checked{border-color:var(--border2);}
.check-item.checked.cat-r{background:var(--reflejo-dim);border-color:rgba(0,201,167,0.3);}
.check-item.checked.cat-h{background:var(--ho-dim);border-color:rgba(78,168,222,0.3);}
.check-item.checked.cat-c{background:var(--cardiaco-dim);border-color:rgba(240,113,103,0.3);}
.check-item.checked.cat-rh{background:var(--danger-dim);border-color:rgba(239,35,60,0.3);}
.check-item.checked.cat-rl{background:rgba(6,214,160,0.08);border-color:rgba(6,214,160,0.3);}
.check-box{width:18px;height:18px;border-radius:4px;border:1.5px solid var(--border2);flex-shrink:0;margin-top:1px;display:flex;align-items:center;justify-content:center;transition:all 0.15s;background:var(--bg3);}
.check-item.checked .check-box{background:var(--reflejo);border-color:var(--reflejo);}
.check-item.checked.cat-h .check-box{background:var(--ho);border-color:var(--ho);}
.check-item.checked.cat-c .check-box{background:var(--cardiaco);border-color:var(--cardiaco);}
.check-item.checked.cat-rh .check-box{background:var(--danger);border-color:var(--danger);}
.check-item.checked.cat-rl .check-box{background:var(--ok);border-color:var(--ok);}
.check-tick{display:none;width:10px;height:10px;}
.check-item.checked .check-tick{display:block;}
.check-text{font-size:14px;flex:1;line-height:1.4;}
.check-tag{font-size:10px;font-family:var(--mono);letter-spacing:0.08em;padding:2px 7px;border-radius:3px;align-self:flex-start;flex-shrink:0;}
.tag-r{background:var(--reflejo-dim);color:var(--reflejo);}
.tag-h{background:var(--ho-dim);color:var(--ho);}
.tag-c{background:var(--cardiaco-dim);color:var(--cardiaco);}
.tag-rh{background:var(--danger-dim);color:var(--danger);}
.tag-rl{background:rgba(6,214,160,0.1);color:var(--ok);}
.subsection{font-size:10px;letter-spacing:0.14em;text-transform:uppercase;color:var(--muted);font-family:var(--mono);margin:18px 0 8px;padding-left:2px;}
.subsection:first-child{margin-top:0;}
.note-input{width:100%;background:var(--bg3);border:1px solid var(--border2);border-radius:6px;padding:10px 12px;color:var(--text);font-family:var(--font);font-size:13px;resize:vertical;min-height:60px;margin-top:6px;}
.note-input:focus{outline:none;border-color:var(--ho);}
.note-input::placeholder{color:var(--muted);}
.nav-buttons{display:flex;gap:10px;margin-top:28px;padding-top:20px;border-top:1px solid var(--border);}
.btn{padding:10px 22px;border-radius:7px;font-family:var(--font);font-size:14px;font-weight:600;cursor:pointer;border:none;transition:all 0.15s;}
.btn-primary{background:var(--reflejo);color:#05201a;}
.btn-primary:hover{filter:brightness(1.1);}
.btn-ghost{background:var(--panel);color:var(--muted);border:1px solid var(--border2);}
.btn-ghost:hover{color:var(--text);border-color:var(--border2);background:var(--bg3);}
.alert-banner{display:none;align-items:center;gap:12px;background:var(--danger-dim);border:1px solid rgba(239,35,60,0.4);border-radius:var(--radius);padding:12px 16px;margin-bottom:16px;animation:pulse 2s infinite;}
.alert-banner.active{display:flex;}
.alert-icon{font-size:18px;}
.alert-text{font-size:13px;font-weight:600;color:var(--danger);line-height:1.4;}
@keyframes pulse{0%,100%{border-color:rgba(239,35,60,0.4);}50%{border-color:rgba(239,35,60,0.8);}}
/* MSC */
.msc-result-row{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:10px;}
.msc-badge{padding:8px 12px;border-radius:6px;background:var(--bg3);border:1px solid var(--border);font-size:13px;text-align:center;font-family:var(--mono);}
.msc-badge.positive{border-color:var(--cardiaco);color:var(--cardiaco);background:var(--cardiaco-dim);}
.msc-badge.negative{border-color:var(--ok);color:var(--ok);background:rgba(6,214,160,0.08);}
/* Result */
.result-card{background:var(--bg3);border:1px solid var(--border);border-radius:var(--radius);padding:20px;margin-bottom:16px;}
.result-big{font-size:28px;font-weight:700;margin-bottom:8px;margin-top:4px;}
.result-bullets{list-style:none;padding:0;}
.result-bullets li{padding:6px 0;border-bottom:1px solid var(--border);font-size:13px;color:var(--muted);padding-left:14px;position:relative;}
.result-bullets li:last-child{border-bottom:none;}
.result-bullets li::before{content:'→';position:absolute;left:0;color:var(--reflejo);}
.esc-wheel{display:flex;justify-content:center;margin:8px 0 16px;}
/* Report */
.report-area{width:100%;background:var(--bg3);border:1px solid var(--border2);border-radius:6px;padding:14px;color:var(--text);font-family:var(--mono);font-size:12px;resize:vertical;min-height:160px;line-height:1.8;}
.report-area:focus{outline:none;border-color:var(--ho);}
.btn-copy{padding:8px 16px;border-radius:6px;font-family:var(--font);font-size:13px;font-weight:600;cursor:pointer;border:1px solid var(--border2);background:var(--panel);color:var(--muted);transition:all 0.15s;}
.btn-copy:hover{border-color:var(--reflejo);color:var(--reflejo);}
::-webkit-scrollbar{width:6px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--panel);border-radius:3px;}
@media(max-width:700px){.sidebar{display:none;}.main{padding:20px 16px;}}
.redflag-list{display:flex;flex-direction:column;gap:6px;margin-top:8px;}
.redflag-item{display:flex;align-items:center;gap:8px;font-size:13px;padding:8px 12px;border-radius:6px;border:1px solid var(--border);background:var(--bg3);}
.redflag-dot{width:8px;height:8px;border-radius:50%;background:var(--muted);flex-shrink:0;}
.redflag-item.triggered{border-color:rgba(239,35,60,0.5);background:var(--danger-dim);}
.redflag-item.triggered .redflag-dot{background:var(--danger);box-shadow:0 0 6px var(--danger);}
.ecg-grid{display:grid;grid-template-columns:1fr 1fr;gap:6px;}
</style>
</head>
<body>
<div class="app">

<!-- ═══ SIDEBAR ═══ -->
<aside class="sidebar">
  <div class="app-header">
    <div class="app-logo">URG · Síncope</div>
    <div class="app-title">Evaluación Clínica</div>
  </div>
  <nav id="nav">
    <div class="nav-item active" onclick="goTo(0)"><span class="nav-dot"></span>Constantes vitales<span class="nav-num">01</span></div>
    <div class="nav-item" onclick="goTo(1)"><span class="nav-dot"></span>Anamnesis — Antes<span class="nav-num">02</span></div>
    <div class="nav-item" onclick="goTo(2)"><span class="nav-dot"></span>Anamnesis — Durante<span class="nav-num">03</span></div>
    <div class="nav-item" onclick="goTo(3)"><span class="nav-dot"></span>Anamnesis — Después<span class="nav-num">04</span></div>
    <div class="nav-item" onclick="goTo(4)"><span class="nav-dot"></span>Exploración física<span class="nav-num">05</span></div>
    <div class="nav-item" onclick="goTo(5)"><span class="nav-dot"></span>ECG<span class="nav-num">06</span></div>
    <div class="nav-item" onclick="goTo(6)"><span class="nav-dot"></span>Pruebas complementarias<span class="nav-num">07</span></div>
    <div class="nav-item" onclick="goTo(7)"><span class="nav-dot"></span>Orientación y destino<span class="nav-num">08</span></div>
  </nav>
  <div style="height:16px"></div>
  <button class="btn-reset" onclick="resetAll()">↺ RESET — nueva evaluación</button>
  <div style="height:16px"></div>
  <div class="compass-box">
    <div class="compass-title">Orientación diagnóstica</div>
    <div class="bar-row"><span class="bar-label r">Reflejo</span><div class="bar-track"><div class="bar-fill r" id="bar-r"></div></div><span class="bar-pct" id="pct-r">0%</span></div>
    <div class="bar-row"><span class="bar-label h">Ortost.</span><div class="bar-track"><div class="bar-fill h" id="bar-h"></div></div><span class="bar-pct" id="pct-h">0%</span></div>
    <div class="bar-row"><span class="bar-label c">Cardiaco</span><div class="bar-track"><div class="bar-fill c" id="bar-c"></div></div><span class="bar-pct" id="pct-c">0%</span></div>
    <div class="orientation-badge" id="orient-badge">Sin datos aún</div>
  </div>
  <div class="risk-box">
    <div class="risk-title">Estratificación de riesgo</div>
    <div class="risk-level risk-nd" id="risk-level">—</div>
    <div class="risk-action" id="risk-action"></div>
  </div>
</aside>

<!-- ═══ MAIN ═══ -->
<main class="main">
<div class="alert-banner" id="global-alert"><span class="alert-icon">⚠</span><div><div class="alert-text" id="global-alert-text"></div></div></div>

<!-- ── 01 CONSTANTES ── -->
<div class="section active" id="sec-0">
  <div class="section-header"><span class="section-num">01 /</span><div><div class="section-title">Constantes vitales</div><div class="section-sub">Introduce los valores al llegar el paciente. Las alertas se actualizan en tiempo real. Los campos opcionales pueden dejarse vacíos.</div></div></div>

  <div class="card">
    <div class="card-title">CONSTANTES VITALES EN TRIAJE</div>
    <div class="vitals-grid">
      <div class="vital-input-wrap"><label class="vital-label">TAS (mmHg) *</label><input class="vital-input" id="v-tas" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-tas"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">TAD (mmHg)</label><input class="vital-input" id="v-tad" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-tad"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">FC (lpm) *</label><input class="vital-input" id="v-fc" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-fc"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">FR (rpm)</label><input class="vital-input" id="v-fr" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-fr"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">SatO₂ (%)</label><input class="vital-input" id="v-sat" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-sat"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">Tª (°C)</label><input class="vital-input" id="v-temp" type="number" placeholder="—" step="0.1" oninput="checkVitals()"><span class="vital-warn-msg" id="a-temp"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">Glucemia (mg/dL)</label><input class="vital-input" id="v-glu" type="number" placeholder="— (opcional)" oninput="checkVitals()"><span class="vital-alert-msg" id="a-glu"></span></div>
      <div class="vital-input-wrap"><label class="vital-label">Edad (años)</label><input class="vital-input" id="v-edad" type="number" placeholder="—" oninput="checkVitals()"><span class="vital-alert-msg" id="a-edad"></span></div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Test de ortostatismo — protocolo completo</div>
    <div class="orto-protocol">
      <div class="step"><span class="step-num">①</span><span><b>Decúbito supino ≥ 5 minutos</b> antes de medir — no medir recién llegado al triaje. Si ha estado de pie, esperar. Registrar TAS y TAD basales.</span></div>
      <div class="step"><span class="step-num">②</span><span><b>Incorporación activa</b> del paciente (no lo subas tú — el esfuerzo muscular forma parte del test). Mide TA y FC exactamente al <b>minuto 1</b>.</span></div>
      <div class="step"><span class="step-num">③</span><span>Sin sentarse ni apoyarse, mide de nuevo a los <b>3 minutos</b>. Si hay síntomas antes, mide en ese momento.</span></div>
      <div class="step"><span class="step-num">⚠</span><span><b>Positivo:</b> caída TAS ≥ 20 mmHg <i>o</i> TAD ≥ 10 mmHg, especialmente con reproducción de síntomas. Anotar si sube FC &lt;10 lpm (fallo autonómico) o &gt;30 lpm sin caída TA (POTS).</span></div>
    </div>

    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:6px;">
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAS tras 5' DECÚBITO</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAS bipedest. 1'</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAS bipedest. 3'</div>
    </div>
    <div class="orto-grid-full">
      <input class="vital-input" id="o-tas-dec" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-tas-1" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-tas-3" type="number" placeholder="—" oninput="checkOrto()">
    </div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:6px;margin-top:8px;">
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAD tras 5' DECÚBITO</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAD bipedest. 1'</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">TAD bipedest. 3'</div>
    </div>
    <div class="orto-grid-full">
      <input class="vital-input" id="o-tad-dec" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-tad-1" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-tad-3" type="number" placeholder="—" oninput="checkOrto()">
    </div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:6px;margin-top:8px;">
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">FC DECÚBITO (lpm)</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">FC bipedest. 1'</div>
      <div style="font-size:10px;color:var(--muted);font-family:var(--mono);text-align:center;padding-bottom:4px;border-bottom:1px solid var(--border)">FC bipedest. 3'</div>
    </div>
    <div class="orto-grid-full">
      <input class="vital-input" id="o-fc-dec" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-fc-1" type="number" placeholder="—" oninput="checkOrto()">
      <input class="vital-input" id="o-fc-3" type="number" placeholder="—" oninput="checkOrto()">
    </div>
    <div class="orto-interpretation" id="orto-interp" style="color:var(--muted)">Introduce los valores para ver la interpretación automática</div>
  </div>

  <div class="nav-buttons"><button class="btn btn-primary" onclick="goTo(1)">Siguiente → Anamnesis</button></div>
</div>

<!-- ── 02 ANTES ── -->
<div class="section" id="sec-1">
  <div class="section-header"><span class="section-num">02 /</span><div><div class="section-title">Anamnesis — ANTES del síncope</div><div class="section-sub">Situación, desencadenante, pródromos y antecedentes. Marca todo lo que refiera el paciente.</div></div></div>
  <div class="card">
    <div class="card-title">Situación y desencadenante</div>
    <div class="check-group">
      <div class="check-item cat-r" onclick="toggle(this)" data-r="3"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Bipedestación prolongada (>10 min, cola, ceremonia...)</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-h" onclick="toggle(this)" data-h="3"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Al levantarse de la cama / incorporarse</span><span class="check-tag tag-h">HO</span></div>
      <div class="check-item cat-r" onclick="toggle(this)" data-r="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Ambiente caluroso o abarrotado</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-r" onclick="toggle(this)" data-r="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Tras sensación desagradable / miedo / dolor / visión de sangre</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-r" onclick="toggle(this)" data-r="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Situacional: al miccionar, defecar, toser, estornudar, tragar</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-r" onclick="toggle(this)" data-r="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Durante la comida o postprandial</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-h" onclick="toggle(this)" data-h="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Tras ejercicio físico (HO post-ejercicio)</span><span class="check-tag tag-h">HO</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Durante el ejercicio (en pleno esfuerzo, no después)</span><span class="check-tag tag-c">cardiaco ⚠</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">En decúbito supino (acostado)</span><span class="check-tag tag-c">cardiaco ⚠</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="1" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Estando sentado</span><span class="check-tag tag-c">cardiaco (m)</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Pródromos (justo antes de caer)</div>
    <div class="check-group">
      <div class="check-item cat-r" onclick="toggle(this)" data-r="3"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Pródromos típicos: mareo, sensación de calor, sudoración, palidez, náuseas</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-h" onclick="toggle(this)" data-h="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Mareo al levantarse (inicio en segundos, cede en 40 seg)</span><span class="check-tag tag-h">HO</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Palpitaciones de instauración brusca justo antes</span><span class="check-tag tag-c">cardiaco ⚠</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Sin pródromos — caída brusca sin aviso</span><span class="check-tag tag-c">cardiaco (m)</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Dolor torácico, disnea o cefalea de nueva aparición</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Antecedentes personales y familiares</div>
    <div class="check-group">
      <div class="check-item cat-r" onclick="toggle(this)" data-r="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Síncopes de repetición previos similares, largo tiempo, sin cardiopatía</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-r" onclick="toggle(this)" data-r="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Debut &lt;35 años (perfil reflejo más probable)</span><span class="check-tag tag-r">reflejo</span></div>
      <div class="check-item cat-h" onclick="toggle(this)" data-h="3"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Fármacos sincopantes: vasodilatadores, diuréticos, antidepresivos, antihipertensivos</span><span class="check-tag tag-h">HO</span></div>
      <div class="check-item cat-h" onclick="toggle(this)" data-h="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Parkinsonismo, diabetes, amiloidosis, lesión medular (fallo autonómico)</span><span class="check-tag tag-h">HO</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Cardiopatía estructural conocida (IC, IAM previo, valvulopatía, miocardiopatía)</span><span class="check-tag tag-c">cardiaco ⚠</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Antecedentes familiares de muerte súbita cardiaca &lt;60 años</span><span class="check-tag tag-c">cardiaco (m)</span></div>
      <div class="check-item cat-rl" onclick="toggle(this)" data-rl="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Sin cardiopatía estructural conocida</span><span class="check-tag tag-rl">bajo riesgo</span></div>
    </div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(0)">← Atrás</button><button class="btn btn-primary" onclick="goTo(2)">Siguiente → Durante</button></div>
</div>

<!-- ── 03 DURANTE ── -->
<div class="section" id="sec-2">
  <div class="section-header"><span class="section-num">03 /</span><div><div class="section-title">Anamnesis — DURANTE el síncope</div><div class="section-sub">Información de testigos. Diagnóstico diferencial con epilepsia.</div></div></div>
  <div class="card">
    <div class="card-title">Lo que observaron los testigos</div>
    <div class="check-group">
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Caída con pérdida del tono postural (se desplomó)</span></div>
      <div class="check-item" onclick="toggle(this)" data-rl="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Duración corta: 10-30 segundos (típico síncope)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Palidez / sudoración durante el episodio</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Ojos abiertos (frecuente en síncope)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Mioclonías breves (&lt;10, irregulares, asimétricas, DESPUÉS de caer) — compatibles con síncope</span></div>
    </div>
    <div class="subsection">Signos que orientan a epilepsia (descartar)</div>
    <div class="check-group">
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Duración &gt;2 minutos (sugiere epilepsia o psicógeno)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Convulsiones tónico-clónicas &gt;20, sincrónicas, simétricas, DURANTE la pérdida</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Cianosis facial durante el episodio</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Mordedura de lengua LATERAL (en síncope es rara y en punta)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Incontinencia urinaria (no infrecuente en síncope, frecuente en epilepsia)</span></div>
    </div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(1)">← Atrás</button><button class="btn btn-primary" onclick="goTo(3)">Siguiente → Después</button></div>
</div>

<!-- ── 04 DESPUÉS ── -->
<div class="section" id="sec-3">
  <div class="section-header"><span class="section-num">04 /</span><div><div class="section-title">Anamnesis — DESPUÉS del síncope</div><div class="section-sub">Recuperación, estado postcrítico y lesiones.</div></div></div>
  <div class="card">
    <div class="card-title">Recuperación</div>
    <div class="check-group">
      <div class="check-item cat-rl" onclick="toggle(this)" data-rl="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Recuperación completa y espontánea en &lt;1 minuto (típico síncope)</span><span class="check-tag tag-rl">bajo riesgo</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Confusión breve &lt;10 segundos al recuperar (compatible con síncope)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Cansancio/astenia posterior (frecuente en síncope)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Estado postcrítico prolongado &gt;5 min, confusión, amnesia → sugiere epilepsia</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Amnesia del episodio (esperable en síncope)</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">No recuperación completa — persiste alteración nivel de consciencia</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Déficit neurológico focal persistente (fuerza, habla, visión)</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Lesión traumática grave (TCE, fractura)</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
    </div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(2)">← Atrás</button><button class="btn btn-primary" onclick="goTo(4)">Siguiente → Exploración</button></div>
</div>

<!-- ── 05 EXPLORACIÓN ── -->
<div class="section" id="sec-4">
  <div class="section-header"><span class="section-num">05 /</span><div><div class="section-title">Exploración física</div><div class="section-sub">Marca los hallazgos encontrados.</div></div></div>
  <div class="card">
    <div class="card-title">Estado general</div>
    <div class="check-group">
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Consciente y orientado al llegar (recuperación completa)</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Palidez / diaforesis al explorar</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Signos de sangrado activo (melenas, hematoquecia, hematemesis)</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Cardiovascular</div>
    <div class="check-group">
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Bradicardia &lt;40 lpm persistente o intermitente</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Soplo sistólico no estudiado previamente (pensar estenosis aórtica)</span><span class="check-tag tag-c">cardiaco ⚠</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Pulsos periféricos ×4 normales y simétricos</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Asimetría de pulsos o TA en brazos (descartar disección aórtica)</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">PVY elevada, edemas, crepitantes (signos de ICC)</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Neurológico</div>
    <div class="check-group">
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Déficit de pares craneales, asimetría facial</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Signos meníngeos (rigidez nuca) — descartar hemorragia subaracnoidea</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-rh" onclick="toggle(this)" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Ataxia, vértigo, diplopía, disartria, disfagia (AIT vertebrobasilar)</span><span class="check-tag tag-rh">RED FLAG ⚠</span></div>
      <div class="check-item cat-rl" onclick="toggle(this)" data-rl="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Exploración neurológica normal</span><span class="check-tag tag-rl">bajo riesgo</span></div>
    </div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(3)">← Atrás</button><button class="btn btn-primary" onclick="goTo(5)">Siguiente → ECG</button></div>
</div>

<!-- ── 06 ECG ── -->
<div class="section" id="sec-5">
  <div class="section-header"><span class="section-num">06 /</span><div><div class="section-title">ECG — Lectura sistemática</div><div class="section-sub">El ECG es la prueba más importante en el síncope.</div></div></div>
  <div class="card">
    <div class="card-title">ECG normal</div>
    <div class="check-group">
      <div class="check-item cat-rl" onclick="toggle(this)" data-rl="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">ECG completamente normal — bajo riesgo de etiología cardiaca</span><span class="check-tag tag-rl">bajo riesgo</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Alteraciones ECG — MAYORES (alto riesgo)</div>
    <div class="check-group ecg-grid">
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Elevación ST / isquemia aguda</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">TVNS</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Bradicardia sinusal inapropiada o FA lenta &lt;50 lpm</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="2" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">BRI, BRD + hemib., ondas Q isquemia/miocardiopatía</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="2" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">TSV o FA paroxística con FC alta</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Sd. de Brugada (cualquier patrón sugestivo en V1-V3)</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="3" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">QTc &gt;480 ms → QT largo</span><span class="check-tag tag-rh">⚠</span></div>
      <div class="check-item cat-c cat-rh" onclick="toggle(this)" data-c="2" data-rh="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Disfunción de dispositivo cardiaco implantable</span><span class="check-tag tag-rh">⚠</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Alteraciones ECG — MENORES (alto riesgo solo si historia arrítmica)</div>
    <div class="check-group ecg-grid">
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">BAV 2º grado tipo I o BAV 1º PR muy largo</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Preexcitación (WPW)</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">QTc &lt;340 ms (QT corto)</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="2"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">T neg. precordiales derechas, ondas épsilon (DAVD)</span></div>
      <div class="check-item cat-c" onclick="toggle(this)" data-c="1"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Repolarización precoz</span></div>
    </div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(4)">← Atrás</button><button class="btn btn-primary" onclick="goTo(6)">Siguiente → Pruebas</button></div>
</div>

<!-- ── 07 PRUEBAS ── -->
<div class="section" id="sec-6">
  <div class="section-header"><span class="section-num">07 /</span><div><div class="section-title">Pruebas complementarias</div><div class="section-sub">ECG siempre. El resto, según sospecha clínica.</div></div></div>
  <div class="card">
    <div class="card-title">Siempre (obligatorio)</div>
    <div class="check-group">
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">ECG de 12 derivaciones ✓</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Test de ortostatismo (ver sección 01) ✓</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Analítica — según sospecha</div>
    <div class="check-group">
      <div class="check-item cat-rh" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Hemograma — si sospecha hemorragia / sangrado</span><span class="check-tag tag-rh">sangrado</span></div>
      <div class="check-item cat-c" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Troponina hs — si dolor torácico, ECG anormal o síncope de esfuerzo</span><span class="check-tag tag-c">isquemia</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Dímero-D — si disnea, taquicardia, sospecha TEP</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">GSV / gasometría — si SatO₂ baja o disnea importante</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Test de embarazo — en mujeres en edad fértil</span></div>
      <div class="check-item" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">BQ completa, coagulación — según sospecha clínica</span></div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Imagen y monitorización — según sospecha</div>
    <div class="check-group">
      <div class="check-item cat-c" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Ecocardiograma urgente — si cardiopatía estructural conocida o sospechada</span><span class="check-tag tag-c">cardiaco</span></div>
      <div class="check-item cat-c" onclick="toggle(this)"><div class="check-box"><svg class="check-tick" viewBox="0 0 10 10" fill="none"><path d="M2 5l2.5 2.5L8 3" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div><span class="check-text">Monitorización ECG continua — si sospecha arrítmica o alto riesgo</span><span class="check-tag tag-c">cardiaco</span></div>
    </div>
  </div>

  <!-- MASAJE SENO CAROTÍDEO -->
  <div class="card" style="border-color:rgba(78,168,222,0.3)">
    <div class="card-title" style="color:var(--ho)">Masaje del seno carotídeo (MSC)</div>
    <div class="orto-protocol" style="border-color:rgba(78,168,222,0.2)">
      <div style="font-size:11px;color:var(--ho);font-family:var(--mono);margin-bottom:8px;letter-spacing:0.1em">INDICACIÓN: Pacientes &gt;40 años con síncope de perfil reflejo no filiado</div>
      <div class="step"><span class="step-num" style="color:var(--danger)">✗</span><span><b style="color:var(--danger)">Contraindicado</b> si: AIT/ictus previo en últimos 3 meses · Soplo carotídeo · TV/FV previa · FA activa</span></div>
      <div class="step"><span class="step-num">①</span><span><b>Preparación:</b> ECG continuo y monitorización de TA. Vía periférica. Material de reanimación disponible. Paciente en decúbito supino.</span></div>
      <div class="step"><span class="step-num">②</span><span><b>Localización:</b> punta del triángulo formado por el músculo ECM, la mandíbula y el cartílago cricoides. Palpar la bifurcación carotídea.</span></div>
      <div class="step"><span class="step-num">③</span><span><b>Técnica:</b> Presión firme y rotatoria durante <b>5-10 segundos</b>. Primero lado derecho; si negativo, esperar 1 minuto y repetir lado izquierdo. <b>Nunca ambos lados a la vez.</b></span></div>
      <div class="step"><span class="step-num">④</span><span><b>Positivo (diagnóstico de SSC):</b> pausa &gt;3 segundos <i>o</i> caída TA &gt;50 mmHg, <b>con reproducción de síntomas.</b> Prevalencia SSC en &gt;40 años con perfil reflejo: ~9%.</span></div>
      <div class="step"><span class="step-num">⚠</span><span><b>Complicación:</b> AIT/ictus 0.24%. Riesgo reducido con técnica correcta y sin contraindicaciones.</span></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-bottom:10px">
      <div class="vital-input-wrap"><label class="vital-label">Pausa MSC dcho (seg)</label><input class="vital-input" id="msc-pausa-d" type="number" placeholder="—" step="0.5" oninput="checkMSC()"></div>
      <div class="vital-input-wrap"><label class="vital-label">Caída TA MSC dcho (mmHg)</label><input class="vital-input" id="msc-ta-d" type="number" placeholder="—" oninput="checkMSC()"></div>
      <div class="vital-input-wrap"><label class="vital-label">¿Reproducción síntomas?</label>
        <select class="vital-input" id="msc-sint-d" onchange="checkMSC()" style="cursor:pointer">
          <option value="">—</option><option value="si">Sí</option><option value="no">No</option>
        </select>
      </div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-bottom:10px">
      <div class="vital-input-wrap"><label class="vital-label">Pausa MSC izdo (seg)</label><input class="vital-input" id="msc-pausa-i" type="number" placeholder="—" step="0.5" oninput="checkMSC()"></div>
      <div class="vital-input-wrap"><label class="vital-label">Caída TA MSC izdo (mmHg)</label><input class="vital-input" id="msc-ta-i" type="number" placeholder="—" oninput="checkMSC()"></div>
      <div class="vital-input-wrap"><label class="vital-label">¿Reproducción síntomas?</label>
        <select class="vital-input" id="msc-sint-i" onchange="checkMSC()" style="cursor:pointer">
          <option value="">—</option><option value="si">Sí</option><option value="no">No</option>
        </select>
      </div>
    </div>
    <div class="orto-interpretation" id="msc-result" style="color:var(--muted)">Introduce los valores del masaje para ver el resultado</div>
  </div>

  <div class="card" style="border-color:rgba(239,35,60,0.25);background:var(--danger-dim)">
    <div class="card-title" style="color:var(--danger)">❌ No pedir de rutina</div>
    <div style="font-size:13px;color:var(--muted);line-height:1.6"><b style="color:var(--text)">TAC craneal:</b> casi nunca útil si exploración neurológica normal y constantes normales.<br><b style="color:var(--text)">Rx de tórax:</b> rentabilidad muy baja si auscultación y constantes normales.<br><b style="color:var(--text)">EEG:</b> no de rutina salvo sospecha firme de epilepsia.</div>
  </div>
  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(5)">← Atrás</button><button class="btn btn-primary" onclick="goTo(7)">Ver resultado →</button></div>
</div>

<!-- ── 08 RESULTADO ── -->
<div class="section" id="sec-7">
  <div class="section-header"><span class="section-num">08 /</span><div><div class="section-title">Orientación y destino del paciente</div><div class="section-sub">Resumen de la evaluación. Revisa, ajusta y decide.</div></div></div>

  <!-- ESC WHEEL — Reflejo arriba, Cardiaco derecha, HO abajo-izda -->
  <div class="card">
    <div class="card-title">Esquema ESC 2018 — Causas del síncope</div>
    <div class="esc-wheel">
      <svg width="340" height="340" viewBox="0 0 340 340">
        <defs>
          <marker id="wa" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
            <path d="M2 1L8 5L2 9" fill="none" stroke="white" stroke-width="1.5"/>
          </marker>
        </defs>

        <!-- ══ OUTER SECTORS r=140 ══
             Reflejo: top  (210° → 330°, centered 270°)
             Cardiaco: right (330° → 90°, centered 30°)
             HO: bottom-left (90° → 210°, centered 150°)
             Key coords at r=140:
               210°: (170−121,170−70)=(49,100)
               330°: (170+121,170−70)=(291,100)
               90°:  (170, 310) -->
        <path d="M170 170 L49 100 A140 140 0 0 1 291 100 Z" fill="rgba(0,201,167,0.13)" stroke="rgba(0,201,167,0.4)" stroke-width="0.8"/>
        <path d="M170 170 L291 100 A140 140 0 0 1 170 310 Z" fill="rgba(240,113,103,0.13)" stroke="rgba(240,113,103,0.4)" stroke-width="0.8"/>
        <path d="M170 170 L170 310 A140 140 0 0 1 49 100 Z" fill="rgba(78,168,222,0.13)" stroke="rgba(78,168,222,0.4)" stroke-width="0.8"/>

        <!-- ══ MIDDLE RING r=52→90, split vertically ══
             RIGHT half = ↓ Gasto cardiaco → afecta CARDIACO (rojo) y reflejo cardioinhibitorio (verde)
             LEFT  half = ↓ Resist. periféricas → afecta HO (azul) y reflejo vasodepresor (verde)
             r=90: top=(170,80) bottom=(170,260)
             r=52: top=(170,118) bottom=(170,222) -->
        <!-- Right half (Gasto cardiaco, reddish) — M top-r90 arc-clockwise bot-r90, line to bot-r52, arc-CCW top-r52 -->
        <path d="M170 80 A90 90 0 0 1 170 260 L170 222 A52 52 0 0 0 170 118 Z" fill="rgba(240,113,103,0.2)" stroke="rgba(240,113,103,0.3)" stroke-width="0.5"/>
        <!-- Left half (Resistencias, bluish) — M top-r90 arc-CCW bot-r90, line to bot-r52, arc-CW top-r52 -->
        <path d="M170 80 A90 90 0 0 0 170 260 L170 222 A52 52 0 0 1 170 118 Z" fill="rgba(78,168,222,0.2)" stroke="rgba(78,168,222,0.3)" stroke-width="0.5"/>
        <!-- Vertical dividing line -->
        <line x1="170" y1="80" x2="170" y2="260" stroke="rgba(255,255,255,0.15)" stroke-width="1.2"/>

        <!-- Middle ring labels (inside ring, font 7px bold) -->
        <text x="232" y="162" text-anchor="middle" font-family="Syne,sans-serif" font-size="7" font-weight="700" fill="rgba(240,113,103,0.95)">↓ Gasto</text>
        <text x="232" y="173" text-anchor="middle" font-family="Syne,sans-serif" font-size="7" font-weight="700" fill="rgba(240,113,103,0.95)">cardiaco</text>
        <text x="108" y="162" text-anchor="middle" font-family="Syne,sans-serif" font-size="7" font-weight="700" fill="rgba(78,168,222,0.95)">↓ Resist.</text>
        <text x="108" y="173" text-anchor="middle" font-family="Syne,sans-serif" font-size="7" font-weight="700" fill="rgba(78,168,222,0.95)">periféricas</text>

        <!-- ══ CENTER CIRCLE r=50 ══ -->
        <circle cx="170" cy="170" r="50" fill="var(--panel)" stroke="var(--border)" stroke-width="0.8"/>
        <text x="170" y="161" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" fill="var(--muted)">PA baja /</text>
        <text x="170" y="172" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" fill="var(--muted)">hipoperfusión</text>
        <text x="170" y="183" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" fill="var(--muted)">cerebral</text>

        <!-- ══ OUTER RING SUBLABELS (r≈116, between r=90 and r=140) — todos font-weight 700 ══ -->
        <!-- REFLEJO: Vasovagal (top, 270°), Seno carotídeo (upper-left, 235°), Situacional (upper-right, 305°) -->
        <text x="170" y="57" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--reflejo)">Vasovagal</text>
        <text x="106" y="78" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--reflejo)">Seno carotídeo</text>
        <text x="234" y="78" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--reflejo)">Situacional</text>

        <!-- CARDIACO: Arritmia (350°,r=116), Estructural (28°,r=116), Otros (62°,r=116) -->
        <text x="282" y="152" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--cardiaco)">Arritmia</text>
        <text x="272" y="224" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--cardiaco)">Estructural</text>
        <text x="226" y="272" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--cardiaco)">Otros</text>

        <!-- HO: Fármacos (118°,r=116), Disautonomía (152°,r=116), Hipovolemia (178°,r=116) -->
        <text x="116" y="272" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--ho)">Fármacos</text>
        <text x="70" y="226" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--ho)">Disautonomía</text>
        <text x="70" y="237" text-anchor="middle" font-family="Syne,sans-serif" font-size="7" font-weight="700" fill="var(--ho)">(Parkinson)</text>
        <text x="55" y="178" text-anchor="middle" font-family="Syne,sans-serif" font-size="8" font-weight="700" fill="var(--ho)">Hipovolemia</text>

        <!-- ══ OUTSIDE LABELS (beyond r=140) — font 13px bold ══ -->
        <text x="170" y="13" text-anchor="middle" font-family="Syne,sans-serif" font-size="13" font-weight="700" fill="var(--reflejo)">REFLEJO</text>
        <text x="311" y="220" text-anchor="middle" font-family="Syne,sans-serif" font-size="12" font-weight="700" fill="var(--cardiaco)">CARDIO</text>
        <text x="32" y="252" text-anchor="middle" font-family="Syne,sans-serif" font-size="12" font-weight="700" fill="var(--ho)">HO</text>

        <!-- ══ DYNAMIC ORIENTATION ARROW ══ -->
        <circle cx="170" cy="170" r="5" fill="var(--text)" id="wheel-center"/>
        <line id="wheel-arrow" x1="170" y1="170" x2="170" y2="85" stroke="var(--text)" stroke-width="2.5" stroke-linecap="round" marker-end="url(#wa)"/>
      </svg>
    </div>
  </div>

  <!-- Orientation result -->
  <div class="result-card">
    <div style="font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono)">Orientación diagnóstica</div>
    <div class="result-big" id="result-orient">—</div>
    <ul class="result-bullets" id="result-bullets"></ul>
  </div>

  <!-- Risk result -->
  <div class="result-card" id="result-risk-card">
    <div style="font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono)">Estratificación de riesgo</div>
    <div class="result-big" id="result-risk-text" style="font-size:24px">—</div>
    <div id="result-risk-detail" style="font-size:14px;color:var(--muted);line-height:1.6;margin-top:8px"></div>
  </div>

  <!-- Red flags -->
  <div class="result-card" id="redflag-card" style="display:none">
    <div style="font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--danger);font-family:var(--mono);margin-bottom:10px">⚠ Señales de alarma — Avisa al adjunto</div>
    <div class="redflag-list" id="redflag-list"></div>
  </div>

  <!-- INFORME -->
  <div class="result-card">
    <div style="font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);font-family:var(--mono);margin-bottom:10px">Texto para informe clínico</div>
    <textarea class="report-area" id="report-text" readonly placeholder="Se generará automáticamente al llegar aquí..."></textarea>
    <div style="display:flex;gap:10px;margin-top:10px;align-items:center">
      <button class="btn-copy" onclick="copyReport()">Copiar texto</button>
      <span id="copy-msg" style="font-size:12px;color:var(--ok);opacity:0;transition:opacity 0.3s"></span>
    </div>
    <div style="font-size:11px;color:var(--muted);margin-top:8px;font-family:var(--mono)">* Si los datos son contradictorios o insuficientes se indicará expresamente en el texto.</div>
  </div>

  <div class="nav-buttons"><button class="btn btn-ghost" onclick="goTo(6)">← Atrás</button><button class="btn btn-primary" onclick="resetAll()">↺ Nueva evaluación</button></div>
</div>

</main>
</div>

<script>
// ── STATE ──
const scores = {r:0,h:0,c:0};
let highRiskCount=0, lowRiskCount=0, redFlags=[], currentSec=0;

// ── NAVIGATION ──
function goTo(n){
  document.querySelectorAll('.section').forEach((s,i)=>s.classList.toggle('active',i===n));
  document.querySelectorAll('.nav-item').forEach((el,i)=>{el.classList.toggle('active',i===n);if(i<n)el.classList.add('done');});
  currentSec=n;
  if(n===7)updateResult();
  window.scrollTo(0,0);
}

// ── CHECKBOXES ──
function toggle(el){
  el.classList.toggle('checked');
  const mul=el.classList.contains('checked')?1:-1;
  scores.r+=(+el.dataset.r||0)*mul;
  scores.h+=(+el.dataset.h||0)*mul;
  scores.c+=(+el.dataset.c||0)*mul;
  highRiskCount+=(+(el.dataset.rh||0))*mul;
  lowRiskCount+=(+(el.dataset.rl||0))*mul;
  if(el.dataset.rh){
    const txt=el.querySelector('.check-text').textContent.trim();
    if(el.classList.contains('checked')){if(!redFlags.includes(txt))redFlags.push(txt);}
    else redFlags=redFlags.filter(f=>f!==txt);
  }
  updateCompass(); updateRisk(); updateGlobalAlert();
}

// ── COMPASS ──
function updateCompass(){
  const total=scores.r+scores.h+scores.c;
  const pR=total>0?Math.round(scores.r/total*100):0;
  const pH=total>0?Math.round(scores.h/total*100):0;
  const pC=total>0?Math.round(scores.c/total*100):0;
  document.getElementById('bar-r').style.width=pR+'%';
  document.getElementById('bar-h').style.width=pH+'%';
  document.getElementById('bar-c').style.width=pC+'%';
  document.getElementById('pct-r').textContent=pR+'%';
  document.getElementById('pct-h').textContent=pH+'%';
  document.getElementById('pct-c').textContent=pC+'%';
  const badge=document.getElementById('orient-badge');
  if(total===0){badge.textContent='Sin datos aún';badge.style.color='var(--muted)';badge.style.borderColor='var(--border)';}
  else{
    const max=Math.max(scores.r,scores.h,scores.c);
    if(max===scores.r){badge.textContent='Probable reflejo';badge.style.color='var(--reflejo)';badge.style.borderColor='rgba(0,201,167,0.4)';}
    else if(max===scores.h){badge.textContent='Probable ortostática';badge.style.color='var(--ho)';badge.style.borderColor='rgba(78,168,222,0.4)';}
    else{badge.textContent='Probable cardiaco';badge.style.color='var(--cardiaco)';badge.style.borderColor='rgba(240,113,103,0.4)';}
  }
  updateWheelArrow();
}

function updateWheelArrow(){
  const arrow=document.getElementById('wheel-arrow');
  if(!arrow)return;
  const total=scores.r+scores.h+scores.c;
  if(total===0)return;
  // New layout: Reflejo top (-90°), Cardiaco right (30°), HO bottom-left (150°)
  const aR=-Math.PI/2, aH=5*Math.PI/6, aC=Math.PI/6;
  const wR=scores.r/total, wH=scores.h/total, wC=scores.c/total;
  const sx=wR*Math.cos(aR)+wH*Math.cos(aH)+wC*Math.cos(aC);
  const sy=wR*Math.sin(aR)+wH*Math.sin(aH)+wC*Math.sin(aC);
  const angle=Math.atan2(sy,sx);
  const len=83;
  arrow.setAttribute('x2',(170+len*Math.cos(angle)).toFixed(1));
  arrow.setAttribute('y2',(170+len*Math.sin(angle)).toFixed(1));
}

// ── RISK ──
function updateRisk(){
  const rl=document.getElementById('risk-level'), ra=document.getElementById('risk-action');
  const tas=parseFloat(document.getElementById('v-tas').value);
  const fc=parseFloat(document.getElementById('v-fc').value);
  const autoHigh=(!isNaN(tas)&&tas<90)||(!isNaN(fc)&&fc<40);
  if(highRiskCount>0||autoHigh){rl.className='risk-level risk-high';rl.textContent='ALTO RIESGO';ra.textContent='Ingreso urgente. Avisa al adjunto.';}
  else if(lowRiskCount>=3){rl.className='risk-level risk-low';rl.textContent='BAJO RIESGO';ra.textContent='Alta domiciliaria segura. Si recidiva → unidad síncope.';}
  else if(lowRiskCount>0||scores.r+scores.h+scores.c>0){rl.className='risk-level risk-mid';rl.textContent='INTERMEDIO';ra.textContent='Observación 6-24h con monitorización ECG.';}
  else{rl.className='risk-level risk-nd';rl.textContent='—';ra.textContent='';}
}

// ── GLOBAL ALERT ──
function updateGlobalAlert(){
  const banner=document.getElementById('global-alert'), txt=document.getElementById('global-alert-text');
  const tas=parseFloat(document.getElementById('v-tas').value);
  const fc=parseFloat(document.getElementById('v-fc').value);
  const msgs=[...redFlags];
  if(!isNaN(tas)&&tas<90)msgs.push('TA sistólica <90 mmHg');
  if(!isNaN(fc)&&fc<40)msgs.push('FC <40 lpm');
  if(msgs.length>0){banner.classList.add('active');txt.innerHTML='⚠ '+msgs.join(' · ');}
  else banner.classList.remove('active');
}

// ── VITALS ──
function checkVitals(){
  const tas=parseFloat(document.getElementById('v-tas').value);
  const fc=parseFloat(document.getElementById('v-fc').value);
  const sat=parseFloat(document.getElementById('v-sat').value);
  const glu=parseFloat(document.getElementById('v-glu').value);
  const temp=parseFloat(document.getElementById('v-temp').value);
  setAlert('v-tas','a-tas',!isNaN(tas)&&tas<90,'⚠ TAS <90 mmHg — RED FLAG');
  setAlert('v-fc','a-fc',!isNaN(fc)&&fc<40,'⚠ FC <40 lpm — RED FLAG',!isNaN(fc)&&fc>150,'⚠ FC >150 lpm — valorar taquiarritmia');
  setAlert('v-sat','a-sat',!isNaN(sat)&&sat<90,'⚠ SatO₂ <90% — hipoxemia grave');
  setAlert('v-glu','a-glu',!isNaN(glu)&&glu<60,'⚠ Glucemia <60 — descartar hipoglucemia');
  if(!isNaN(temp)&&temp>38.5){document.getElementById('v-temp').classList.add('warn');document.getElementById('a-temp').textContent='Fiebre — considerar causa infecciosa';}
  else{document.getElementById('v-temp').classList.remove('warn');document.getElementById('a-temp').textContent='';}
  updateRisk(); updateGlobalAlert();
}

function setAlert(inputId,msgId,isAlert,alertMsg,isWarn,warnMsg){
  const input=document.getElementById(inputId), msg=document.getElementById(msgId);
  if(isAlert){input.classList.add('alert');input.classList.remove('warn');msg.textContent=alertMsg;msg.style.color='var(--danger)';}
  else if(isWarn){input.classList.remove('alert');input.classList.add('warn');msg.textContent=warnMsg;msg.style.color='var(--warn)';}
  else{input.classList.remove('alert','warn');msg.textContent='';}
}

// ── ORTOSTATISMO (con TAD y FC) ──
function checkOrto(){
  const tasDec=parseFloat(document.getElementById('o-tas-dec').value);
  const tas1=parseFloat(document.getElementById('o-tas-1').value);
  const tas3=parseFloat(document.getElementById('o-tas-3').value);
  const tadDec=parseFloat(document.getElementById('o-tad-dec').value);
  const tad1=parseFloat(document.getElementById('o-tad-1').value);
  const tad3=parseFloat(document.getElementById('o-tad-3').value);
  const fcDec=parseFloat(document.getElementById('o-fc-dec').value);
  const fc1=parseFloat(document.getElementById('o-fc-1').value);
  const fc3=parseFloat(document.getElementById('o-fc-3').value);

  const hasTAS=!isNaN(tasDec);
  const hasTAD=!isNaN(tadDec);
  const hasFC=!isNaN(fcDec);

  if(!hasTAS&&!hasTAD){document.getElementById('orto-interp').textContent='Introduce los valores para ver la interpretación';document.getElementById('orto-interp').style.color='var(--muted)';return;}

  let results=[];
  let hoDetected=false, potsDetected=false;

  // TAS drops
  const dropTAS1=hasTAS&&!isNaN(tas1)?tasDec-tas1:null;
  const dropTAS3=hasTAS&&!isNaN(tas3)?tasDec-tas3:null;
  const dropTAD1=hasTAD&&!isNaN(tad1)?tadDec-tad1:null;
  const dropTAD3=hasTAD&&!isNaN(tad3)?tadDec-tad3:null;
  const deltaFC1=hasFC&&!isNaN(fc1)?fc1-fcDec:null;
  const deltaFC3=hasFC&&!isNaN(fc3)?fc3-fcDec:null;

  // Check positivity
  const pos1=(dropTAS1!==null&&dropTAS1>=20)||(dropTAD1!==null&&dropTAD1>=10);
  const pos3=(dropTAS3!==null&&dropTAS3>=20)||(dropTAD3!==null&&dropTAD3>=10);

  // HO inicial: drop >40 TAS at 1' (early and large)
  if(dropTAS1!==null&&dropTAS1>=40){
    results.push('⚡ HO INICIAL — caída precoz y marcada al min 1 (TAS ↓'+dropTAS1+' mmHg). Frecuente en jóvenes, autolimitada.');
    hoDetected=true;
  } else if(pos1){
    results.push('✓ POSITIVO al min 1 — TAS ↓'+(dropTAS1!==null?dropTAS1+'mmHg':'—')+(dropTAD1!==null?', TAD ↓'+dropTAD1+'mmHg':''));
    results.push('Subtipo: HO clásica precoz o HO inicial. Confirmar si hay síntomas reproducidos.');
    hoDetected=true;
  }
  if(pos3&&!pos1){
    results.push('✓ POSITIVO al min 3 — TAS ↓'+(dropTAS3!==null?dropTAS3:'—')+'mmHg'+(dropTAD3!==null?', TAD ↓'+dropTAD3+'mmHg':''));
    results.push('Subtipo: HO CLÁSICA (caída en primeros 3 min).');
    hoDetected=true;
  } else if(pos3&&pos1){
    results.push('Persiste al min 3 — HO clásica sostenida. TAS ↓'+dropTAS3+'mmHg.');
    hoDetected=true;
  }

  // No drop detected
  if(!pos1&&!pos3&&(dropTAS1!==null||dropTAS3!==null)){
    results.push('✓ NEGATIVO — caída TAS <20 mmHg y TAD <10 mmHg.');
    results.push('Nota: si síntomas tras >3 min de pie, considerar HO RETRASADA → valorar tilt-test prolongado.');
  }

  // FC analysis
  if(deltaFC1!==null||deltaFC3!==null){
    const maxDeltaFC=Math.max(deltaFC1||0,deltaFC3||0);
    if(maxDeltaFC>=30&&!hoDetected){
      results.push('↑ FC +'+maxDeltaFC+' lpm sin caída de TA → POTS (síndrome taquicardia postural ortostática). Más frecuente en mujeres jóvenes.');
      potsDetected=true;
    } else if(hoDetected&&maxDeltaFC<10){
      results.push('⚠ Δ FC <10 lpm — respuesta cronotrópica insuficiente → sugiere FALLO AUTONÓMICO (disautonomía pura).');
    } else if(deltaFC1!==null){
      results.push('FC: Δ+'+(deltaFC1||0)+' lpm al min 1 — respuesta compensadora '+(deltaFC1<10?'INSUFICIENTE (pensar fallo autonómico)':'adecuada')+'.');
    }
  }

  if(hoDetected){scores.h=Math.max(scores.h,3);updateCompass();}

  const interp=document.getElementById('orto-interp');
  interp.innerHTML=results.join('<br>');
  interp.style.color=hoDetected?'var(--ho)':potsDetected?'var(--warn)':'var(--ok)';
}

// ── MSC ──
function checkMSC(){
  const pausaD=parseFloat(document.getElementById('msc-pausa-d').value);
  const taD=parseFloat(document.getElementById('msc-ta-d').value);
  const sintD=document.getElementById('msc-sint-d').value;
  const pausaI=parseFloat(document.getElementById('msc-pausa-i').value);
  const taI=parseFloat(document.getElementById('msc-ta-i').value);
  const sintI=document.getElementById('msc-sint-i').value;

  const res=document.getElementById('msc-result');
  let lines=[];

  const evalSide=(pausa,ta,sint,lado)=>{
    if(isNaN(pausa)&&isNaN(ta))return;
    const positivoPausa=!isNaN(pausa)&&pausa>3;
    const positivoTA=!isNaN(ta)&&ta>50;
    const conSint=sint==='si';
    if((positivoPausa||positivoTA)&&conSint){
      lines.push('✓ POSITIVO lado '+lado+': '+(positivoPausa?'pausa '+pausa+' seg':'')+' '+(positivoTA?'/ caída TA '+ta+' mmHg':'')+'. → Diagnóstico SÍNDROME SENO CAROTÍDEO (cardioinhibitorio'+(positivoTA?' + vasodepresor':'')+').');
      if(!redFlags.includes('MSC positivo — SSC')) redFlags.push('MSC positivo — SSC');
      scores.r=Math.max(scores.r,4); updateCompass();
    } else if(positivoPausa||positivoTA){
      lines.push('⚡ HIPERSENSIBILIDAD del seno carotídeo lado '+lado+' sin reproducción de síntomas. No diagnóstico de SSC (prevalencia >40% en ancianos asintomáticos).');
    } else {
      lines.push('✗ NEGATIVO lado '+lado+'.');
    }
  };

  evalSide(pausaD,taD,sintD,'dcho');
  evalSide(pausaI,taI,sintI,'izdo');
  if(lines.length===0){res.textContent='Introduce los valores del masaje para ver el resultado';res.style.color='var(--muted)';}
  else{res.innerHTML=lines.join('<br>');res.style.color='var(--reflejo)';}
}

// ── RESULT PAGE ──
function updateResult(){
  updateCompass(); updateRisk();
  const total=scores.r+scores.h+scores.c;
  const ro=document.getElementById('result-orient'), rb=document.getElementById('result-bullets');
  rb.innerHTML='';
  if(total===0){ro.textContent='Sin datos suficientes';ro.style.color='var(--muted)';}
  else{
    const max=Math.max(scores.r,scores.h,scores.c);
    let bullets=[];
    if(max===scores.r){ro.textContent='Síncope reflejo / neuromediado';ro.style.color='var(--reflejo)';bullets=['Causa más frecuente (45% de los síncopes)','Mecanismo: vasodepresión y/o cardioinhibición','Tratamiento: educación, evitar triggers, hidratación, maniobras de contrapresión','Pronóstico benigno en ausencia de cardiopatía'];}
    else if(max===scores.h){ro.textContent='Síncope por hipotensión ortostática';ro.style.color='var(--ho)';bullets=['Confirmar con test de ortostatismo (caída TAS >20 mmHg o TAD >10 mmHg)','Revisar medicación: suspender o reducir hipotensores/diuréticos','Tratamiento: hidratación, sal, medias compresión, incorporación gradual','Si persiste: midodrina o fludrocortisona'];}
    else{ro.textContent='Síncope cardiaco — alto riesgo';ro.style.color='var(--cardiaco)';bullets=['↑ Riesgo de muerte súbita ×2-4','Ingreso para monitorización y estudio urgente','Valorar ecocardiograma, Holter, EEF según etiología','Contacta con cardiología'];}
    bullets.forEach(b=>{const li=document.createElement('li');li.textContent=b;rb.appendChild(li);});
  }
  const tas=parseFloat(document.getElementById('v-tas').value);
  const fc=parseFloat(document.getElementById('v-fc').value);
  const autoHigh=(!isNaN(tas)&&tas<90)||(!isNaN(fc)&&fc<40);
  const riskText=document.getElementById('result-risk-text'), riskDetail=document.getElementById('result-risk-detail'), riskCard=document.getElementById('result-risk-card');
  if(highRiskCount>0||autoHigh){riskText.style.color='var(--danger)';riskText.textContent='⚠ ALTO RIESGO';riskDetail.innerHTML='Ingreso para estudio y eventual tratamiento urgente.<br>Monitorización continua · Avisa al adjunto · No alta sin valoración especializada.';riskCard.style.borderColor='rgba(239,35,60,0.3)';}
  else if(lowRiskCount>=3){riskText.style.color='var(--ok)';riskText.textContent='✓ BAJO RIESGO';riskDetail.innerHTML='Alta domiciliaria segura con instrucciones al paciente.<br>Seguimiento en unidad de síncope si hay recidivas.';riskCard.style.borderColor='rgba(6,214,160,0.3)';}
  else{riskText.style.color='var(--warn)';riskText.textContent='◎ RIESGO INTERMEDIO';riskDetail.innerHTML='Observación 6-24h con monitorización ECG.<br>Evitar ingreso hospitalario si la observación es normal.<br>Remitir a unidad ambulatoria de síncope si no hay diagnóstico.';riskCard.style.borderColor='rgba(255,209,102,0.3)';}

  const rfCard=document.getElementById('redflag-card'), rfList=document.getElementById('redflag-list');
  const allFlags=[...redFlags];
  if(!isNaN(tas)&&tas<90)allFlags.push('TA sistólica <90 mmHg');
  if(!isNaN(fc)&&fc<40)allFlags.push('FC <40 lpm');
  if(allFlags.length>0){rfCard.style.display='block';rfList.innerHTML='';allFlags.forEach(f=>{const item=document.createElement('div');item.className='redflag-item triggered';item.innerHTML=`<div class="redflag-dot"></div><span>${f}</span>`;rfList.appendChild(item);});}
  else rfCard.style.display='none';

  generateReport();
}

// ── INFORME ──
function generateReport(){
  const now=new Date();
  const fecha=now.toLocaleDateString('es-ES')+' '+now.getHours().toString().padStart(2,'0')+':'+now.getMinutes().toString().padStart(2,'0');
  const get=id=>document.getElementById(id).value||'—';
  const tas=get('v-tas'), tad=get('v-tad'), fc=get('v-fc'), fr=get('v-fr');
  const sat=get('v-sat'), temp=get('v-temp'), glu=get('v-glu');

  const total=scores.r+scores.h+scores.c;
  let orientTxt='indeterminada (datos insuficientes)';
  let contradiccion='';
  if(total>0){
    const max=Math.max(scores.r,scores.h,scores.c);
    const pR=Math.round(scores.r/total*100), pH=Math.round(scores.h/total*100), pC=Math.round(scores.c/total*100);
    if(max===scores.r)orientTxt=`reflejo/neuromediado (peso clínico: reflejo ${pR}%, ortostática ${pH}%, cardiaco ${pC}%)`;
    else if(max===scores.h)orientTxt=`hipotensión ortostática (peso clínico: HO ${pH}%, reflejo ${pR}%, cardiaco ${pC}%)`;
    else orientTxt=`cardiogénico (peso clínico: cardiaco ${pC}%, reflejo ${pR}%, HO ${pH}%)`;
    // Detección de contradicción
    const sorted=[scores.r,scores.h,scores.c].sort((a,b)=>b-a);
    if(sorted[0]>0&&sorted[1]>0&&(sorted[1]/sorted[0])>0.6){
      contradiccion=` NOTA: Los datos clínicos presentan distribución no concluyente entre dos etiologías. Se recomienda completar estudio ambulatorio.`;
    }
  }

  const tasVital=parseFloat(get('v-tas')), fcVital=parseFloat(get('v-fc')), satVital=parseFloat(get('v-sat'));
  const autoHigh=(!isNaN(tasVital)&&tasVital<90)||(!isNaN(fcVital)&&fcVital<40);
  let riskTxt=highRiskCount>0||autoHigh?'ALTO':'';
  if(!riskTxt)riskTxt=lowRiskCount>=3?'BAJO':'INTERMEDIO';

  const destino=riskTxt==='ALTO'?'Se indica ingreso para monitorización y tratamiento urgente.':riskTxt==='BAJO'?'Alta domiciliaria con instrucciones. Si recurrencia, derivar a unidad de síncope.':'Observación 6-24 horas con monitorización ECG continua.';

  const ortoInterpEl=document.getElementById('orto-interp');
  const ortoTxt=ortoInterpEl&&!ortoInterpEl.textContent.includes('Introduce')?ortoInterpEl.textContent:'No realizado o sin datos.';
  const mscTxt=document.getElementById('msc-result').textContent.includes('Introduce')?'No realizado.':document.getElementById('msc-result').textContent;
  const flagsTxt=redFlags.length>0?'Señales de alarma presentes: '+redFlags.join(', ')+'.':'Sin señales de alarma identificadas.';

  const txt=`EVALUACIÓN DE SÍNCOPE EN URGENCIAS
Fecha: ${new Date().toLocaleString('es-ES')}

CONSTANTES VITALES: TAS ${tas} mmHg / TAD ${tad} mmHg · FC ${fc} lpm · FR ${fr} rpm · SatO₂ ${sat}% · Tª ${temp}°C · Glucemia ${glu} mg/dL.

ORIENTACIÓN CLÍNICA: Los datos recogidos orientan a síncope de probable etiología ${orientTxt}.${contradiccion}

TEST DE ORTOSTATISMO: ${ortoTxt.replace(/<br>/g,' ')}

MASAJE SENO CAROTÍDEO: ${mscTxt.replace(/<br>/g,' ')}

${flagsTxt}

ESTRATIFICACIÓN DE RIESGO (ESC 2018 / SEMES 2019): ${riskTxt}.
${destino}`;

  document.getElementById('report-text').value=txt;
}

function copyReport(){
  const ta=document.getElementById('report-text');
  ta.select();
  document.execCommand('copy');
  const msg=document.getElementById('copy-msg');
  msg.textContent='✓ Copiado';msg.style.opacity='1';
  setTimeout(()=>msg.style.opacity='0',2000);
}

// ── RESET ──
function resetAll(){
  scores.r=0;scores.h=0;scores.c=0;
  highRiskCount=0;lowRiskCount=0;redFlags=[];
  document.querySelectorAll('.check-item').forEach(el=>el.classList.remove('checked'));
  document.querySelectorAll('.vital-input').forEach(el=>{el.value='';el.classList.remove('alert','warn');});
  document.querySelectorAll('.vital-alert-msg,.vital-warn-msg').forEach(el=>el.textContent='');
  ['o-tas-dec','o-tas-1','o-tas-3','o-tad-dec','o-tad-1','o-tad-3','o-fc-dec','o-fc-1','o-fc-3',
   'msc-pausa-d','msc-ta-d','msc-pausa-i','msc-ta-i'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  ['msc-sint-d','msc-sint-i'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  document.getElementById('orto-interp').textContent='Introduce los valores para ver la interpretación automática';
  document.getElementById('orto-interp').style.color='var(--muted)';
  document.getElementById('msc-result').textContent='Introduce los valores del masaje para ver el resultado';
  document.getElementById('msc-result').style.color='var(--muted)';
  document.getElementById('report-text').value='';
  document.querySelectorAll('.nav-item').forEach(el=>el.classList.remove('done'));
  updateCompass();updateRisk();updateGlobalAlert();
  goTo(0);
}
</script>
</body>
</html>
