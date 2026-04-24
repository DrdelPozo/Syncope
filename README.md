# Syncope
TFG síncope Urgencias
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
