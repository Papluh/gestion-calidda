<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#185FA5">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Obra Gas">
<meta name="description" content="Seguimiento de avance de instalaciones de gas - Cálidda">
<title>Seguimiento de Obra — Gas Natural</title>

<!-- PWA Manifest inline -->
<script>
const manifest = {
  name: "Seguimiento de Obra — Gas Natural",
  short_name: "Obra Gas",
  description: "Seguimiento de avance de instalaciones de gas",
  start_url: "./",
  display: "standalone",
  background_color: "#ffffff",
  theme_color: "#185FA5",
  orientation: "portrait",
  icons: [
    { src: "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'><rect width='192' height='192' rx='32' fill='%23185FA5'/><text y='130' x='96' text-anchor='middle' font-size='110' font-family='Arial'>🔥</text></svg>", sizes: "192x192", type: "image/svg+xml" },
    { src: "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'><rect width='512' height='512' rx='80' fill='%23185FA5'/><text y='350' x='256' text-anchor='middle' font-size='300' font-family='Arial'>🔥</text></svg>", sizes: "512x512", type: "image/svg+xml" }
  ]
};
const blob = new Blob([JSON.stringify(manifest)], {type: 'application/json'});
const manifestUrl = URL.createObjectURL(blob);
document.write('<link rel="manifest" href="' + manifestUrl + '">');
</script>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@3.19.0/dist/tabler-icons.min.css">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

<style>
/* ===== RESET & BASE ===== */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { height: 100%; font-size: 16px; }
body {
  height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f0f2f5;
  color: #1a1a2e;
  overscroll-behavior: none;
  -webkit-tap-highlight-color: transparent;
}

/* ===== CSS VARIABLES ===== */
:root {
  --blue: #185FA5;
  --blue-light: #E6F1FB;
  --blue-dark: #0C447C;
  --green: #3B6D11;
  --green-light: #EAF3DE;
  --amber: #BA7517;
  --amber-light: #FAEEDA;
  --red: #A32D2D;
  --red-light: #FCEBEB;
  --gray-bg: #f0f2f5;
  --card-bg: #ffffff;
  --border: rgba(0,0,0,0.1);
  --text: #1a1a2e;
  --text-muted: #666;
  --text-hint: #999;
  --radius: 14px;
  --radius-sm: 8px;
  --nav-h: 68px;
  --topbar-h: 58px;
  --status-h: 28px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --gray-bg: #0f1117;
    --card-bg: #1c1f26;
    --border: rgba(255,255,255,0.1);
    --text: #f0f0f0;
    --text-muted: #aaa;
    --text-hint: #666;
    --blue-light: #0c2040;
    --green-light: #162408;
    --amber-light: #2a1d04;
    --red-light: #2a0a0a;
  }
}

/* ===== APP SHELL ===== */
#app {
  max-width: 480px;
  margin: 0 auto;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--card-bg);
  position: relative;
  overflow: hidden;
  box-shadow: 0 0 40px rgba(0,0,0,0.15);
}

/* ===== STATUS BAR ===== */
.status-bar {
  background: var(--blue);
  color: rgba(255,255,255,0.9);
  padding: 6px 18px;
  font-size: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-shrink: 0;
  height: var(--status-h);
}
.status-icons { display: flex; gap: 6px; align-items: center; }

/* ===== TOP BAR ===== */
.top-bar {
  background: var(--blue);
  color: #fff;
  padding: 0 16px;
  height: var(--topbar-h);
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
.top-bar h1 { font-size: 17px; font-weight: 600; flex: 1; letter-spacing: -0.2px; }
.top-bar-badge {
  background: rgba(255,255,255,0.2);
  border-radius: 20px;
  padding: 4px 12px;
  font-size: 12px;
  font-weight: 500;
}
.top-bar-icon { font-size: 22px; }

/* ===== SCREENS ===== */
.screen {
  display: none;
  flex-direction: column;
  flex: 1;
  overflow: hidden;
}
.screen.active { display: flex; }

.scroll-area {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  background: var(--gray-bg);
}

/* ===== CARDS ===== */
.card {
  background: var(--card-bg);
  border: 0.5px solid var(--border);
  border-radius: var(--radius);
  padding: 14px 16px;
}
.card-sm { padding: 10px 14px; }

/* ===== KPI GRID ===== */
.kpi-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
.kpi-card {
  background: var(--card-bg);
  border: 0.5px solid var(--border);
  border-radius: var(--radius);
  padding: 14px;
}
.kpi-label { font-size: 11px; color: var(--text-muted); margin-bottom: 6px; font-weight: 500; text-transform: uppercase; letter-spacing: 0.4px; }
.kpi-value { font-size: 26px; font-weight: 700; line-height: 1; margin-bottom: 4px; }
.kpi-sub { font-size: 12px; }

/* ===== SECTION TITLE ===== */
.section-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  margin-bottom: 8px;
}

/* ===== OBRA CARDS ===== */
.obra-card {
  background: var(--card-bg);
  border: 0.5px solid var(--border);
  border-radius: var(--radius);
  padding: 14px 16px;
  cursor: pointer;
  active-scale: 0.98;
  transition: transform 0.1s;
}
.obra-card:active { transform: scale(0.98); }
.obra-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 10px; }
.obra-name { font-size: 14px; font-weight: 600; color: var(--text); }
.obra-meta { font-size: 12px; color: var(--text-muted); margin-top: 2px; }

/* ===== STATUS PILLS ===== */
.pill {
  font-size: 11px;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 20px;
  white-space: nowrap;
  flex-shrink: 0;
}
.pill-green { background: var(--green-light); color: var(--green); }
.pill-amber { background: var(--amber-light); color: var(--amber); }
.pill-red { background: var(--red-light); color: var(--red); }
.pill-blue { background: var(--blue-light); color: var(--blue); }

/* ===== PROGRESS BAR ===== */
.progress-row { display: flex; align-items: center; gap: 10px; }
.progress-wrap { flex: 1; height: 6px; background: var(--gray-bg); border-radius: 4px; overflow: hidden; }
.progress-fill { height: 100%; border-radius: 4px; }
.progress-pct { font-size: 13px; font-weight: 600; min-width: 36px; text-align: right; }

/* ===== CHART WRAP ===== */
.chart-wrap { position: relative; width: 100%; height: 190px; }
.chart-wrap-sm { position: relative; width: 100%; height: 160px; }

/* ===== NAV BAR ===== */
.nav-bar {
  display: flex;
  background: var(--card-bg);
  border-top: 0.5px solid var(--border);
  padding: 6px 0 10px;
  flex-shrink: 0;
  height: var(--nav-h);
}
.nav-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  cursor: pointer;
  padding: 6px 4px;
  color: var(--text-hint);
  font-size: 10px;
  font-weight: 500;
  border: none;
  background: none;
  transition: color 0.15s;
  border-radius: var(--radius-sm);
}
.nav-item.active { color: var(--blue); }
.nav-item i { font-size: 22px; }
.nav-dot {
  position: relative;
}
.nav-dot::after {
  content: '';
  position: absolute;
  top: -2px;
  right: -4px;
  width: 7px;
  height: 7px;
  background: var(--red);
  border-radius: 50%;
  border: 1.5px solid var(--card-bg);
}

/* ===== DETAIL HEADER ===== */
.detail-header {
  background: var(--blue);
  color: #fff;
  padding: 10px 16px 18px;
  flex-shrink: 0;
}
.back-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 14px;
  color: rgba(255,255,255,0.8);
  cursor: pointer;
  border: none;
  background: none;
  padding: 4px 0;
  margin-bottom: 6px;
}
.detail-title { font-size: 17px; font-weight: 600; }
.detail-sub { font-size: 13px; color: rgba(255,255,255,0.7); margin-top: 3px; }

/* ===== ETAPAS ===== */
.etapa-list { display: flex; flex-direction: column; }
.etapa-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 11px 0;
  border-bottom: 0.5px solid var(--border);
}
.etapa-row:last-child { border-bottom: none; }
.etapa-name { font-size: 14px; color: var(--text); font-weight: 500; }
.etapa-det { font-size: 12px; color: var(--text-muted); margin-top: 2px; }

/* ===== FORM ELEMENTS ===== */
.form-group { display: flex; flex-direction: column; gap: 6px; }
.form-label { font-size: 13px; font-weight: 500; color: var(--text-muted); }
.form-control {
  width: 100%;
  padding: 10px 12px;
  border: 0.5px solid var(--border);
  border-radius: var(--radius-sm);
  background: var(--gray-bg);
  color: var(--text);
  font-size: 14px;
  font-family: inherit;
  appearance: none;
}
.form-control:focus { outline: 2px solid var(--blue); outline-offset: 1px; }
textarea.form-control { resize: none; line-height: 1.5; }

input[type=range] {
  width: 100%;
  height: 4px;
  border-radius: 4px;
  accent-color: var(--blue);
  cursor: pointer;
}

/* ===== BUTTONS ===== */
.btn-primary {
  width: 100%;
  padding: 14px;
  background: var(--blue);
  color: #fff;
  border: none;
  border-radius: var(--radius-sm);
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: opacity 0.15s;
}
.btn-primary:active { opacity: 0.85; }
.btn-secondary {
  flex: 1;
  padding: 12px;
  background: var(--card-bg);
  color: var(--blue);
  border: 0.5px solid var(--blue);
  border-radius: var(--radius-sm);
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}
.btn-secondary:active { background: var(--blue-light); }

/* ===== ALERT ITEMS ===== */
.alert-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  background: var(--card-bg);
  border: 0.5px solid var(--border);
  border-radius: var(--radius);
  padding: 13px 14px;
}
.alert-icon { font-size: 20px; margin-top: 1px; flex-shrink: 0; }
.alert-title { font-size: 14px; font-weight: 600; color: var(--text); }
.alert-det { font-size: 12px; color: var(--text-muted); margin-top: 3px; line-height: 1.5; }
.alert-time { font-size: 11px; color: var(--text-hint); margin-top: 4px; }

/* ===== REPORTE ===== */
.legend-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 10px; }
.legend-item { display: flex; align-items: center; gap: 5px; font-size: 12px; color: var(--text-muted); }
.legend-dot { width: 10px; height: 10px; border-radius: 3px; flex-shrink: 0; }

/* ===== TOAST ===== */
.toast {
  position: fixed;
  bottom: calc(var(--nav-h) + 16px);
  left: 50%;
  transform: translateX(-50%) translateY(10px);
  background: #1a1a2e;
  color: #fff;
  padding: 10px 20px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  opacity: 0;
  transition: opacity 0.25s, transform 0.25s;
  pointer-events: none;
  z-index: 9999;
  white-space: nowrap;
  max-width: 90%;
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

/* ===== MODAL ===== */
.modal-backdrop {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  z-index: 1000;
  align-items: flex-end;
}
.modal-backdrop.open { display: flex; }
.modal-sheet {
  width: 100%;
  max-width: 480px;
  margin: 0 auto;
  background: var(--card-bg);
  border-radius: 20px 20px 0 0;
  padding: 20px 16px 32px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.modal-handle {
  width: 36px; height: 4px;
  background: var(--border);
  border-radius: 4px;
  margin: 0 auto 4px;
}
.modal-title { font-size: 17px; font-weight: 600; color: var(--text); text-align: center; }

/* ===== INSTALL BANNER ===== */
.install-banner {
  background: var(--blue-light);
  border: 0.5px solid rgba(24,95,165,0.3);
  border-radius: var(--radius);
  padding: 12px 14px;
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}
.install-banner i { font-size: 20px; color: var(--blue); flex-shrink: 0; }
.install-title { font-size: 13px; font-weight: 600; color: var(--blue); }
.install-sub { font-size: 12px; color: var(--blue-dark); margin-top: 1px; }
.install-close { margin-left: auto; font-size: 18px; color: var(--blue); cursor: pointer; flex-shrink: 0; }
</style>
</head>
<body>

<div id="app">

  <!-- STATUS BAR -->
  <div class="status-bar">
    <span id="clock">09:41</span>
    <span style="font-weight:600; font-size:11px;">Cálidda · Gas Natural</span>
    <div class="status-icons">
      <i class="ti ti-wifi" style="font-size:14px"></i>
      <i class="ti ti-battery-2" style="font-size:14px"></i>
    </div>
  </div>

  <!-- ════════════════════════════════ -->
  <!-- SCREEN: HOME                    -->
  <!-- ════════════════════════════════ -->
  <div id="screen-home" class="screen active">
    <div class="top-bar">
      <i class="ti ti-flame top-bar-icon" aria-hidden="true"></i>
      <h1>Avance de Obra</h1>
      <span class="top-bar-badge" id="home-fecha">Jun 2026</span>
    </div>
    <div class="scroll-area">

      <!-- Banner instalación PWA -->
      <div class="install-banner" id="install-banner" onclick="promptInstall()">
        <i class="ti ti-download" aria-hidden="true"></i>
        <div>
          <div class="install-title">Instalar como app</div>
          <div class="install-sub">Agregar a pantalla de inicio para uso offline</div>
        </div>
        <i class="ti ti-x install-close" onclick="dismissInstall(event)" aria-label="Cerrar"></i>
      </div>

      <!-- KPIs -->
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">Obras activas</div>
          <div class="kpi-value" style="color:var(--blue)">12</div>
          <div class="kpi-sub" style="color:var(--amber)">3 por vencer</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Avance global</div>
          <div class="kpi-value" style="color:var(--green)">68%</div>
          <div class="kpi-sub" style="color:var(--green)">↑ +5% este mes</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Conexiones nuevas</div>
          <div class="kpi-value" style="color:var(--amber)">247</div>
          <div class="kpi-sub" style="color:var(--text-muted)">Meta: 300</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Incidencias</div>
          <div class="kpi-value" style="color:var(--red)">4</div>
          <div class="kpi-sub" style="color:var(--red)">2 críticas</div>
        </div>
      </div>

      <!-- Gráfico avance mensual -->
      <div>
        <div class="section-title">Tendencia mensual</div>
        <div class="card card-sm">
          <div class="chart-wrap">
            <canvas id="chart-mensual" role="img" aria-label="Avance mensual en porcentaje de enero a junio">Ene 42%, Feb 51%, Mar 55%, Abr 60%, May 63%, Jun 68%.</canvas>
          </div>
        </div>
      </div>

      <!-- Buscador -->
      <div style="position:relative;">
        <i class="ti ti-search" style="position:absolute; left:12px; top:50%; transform:translateY(-50%); font-size:17px; color:var(--text-muted);" aria-hidden="true"></i>
        <input type="text" class="form-control" placeholder="Buscar obra, código, distrito..." style="padding-left:38px;" id="buscador" oninput="filtrarObras(this.value)">
      </div>

      <!-- Lista obras -->
      <div>
        <div class="section-title">Obras activas</div>
        <div id="obras-list" style="display:flex; flex-direction:column; gap:10px;"></div>
      </div>

      <div style="height: 8px;"></div>
    </div>
  </div>

  <!-- ════════════════════════════════ -->
  <!-- SCREEN: DETALLE OBRA            -->
  <!-- ════════════════════════════════ -->
  <div id="screen-detail" class="screen">
    <div class="detail-header">
      <button class="back-btn" onclick="goBack()"><i class="ti ti-arrow-left" style="font-size:17px"></i> Inicio</button>
      <div class="detail-title" id="det-nombre">—</div>
      <div class="detail-sub" id="det-meta">—</div>
    </div>
    <div class="scroll-area">

      <!-- KPIs obra -->
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">Avance total</div>
          <div class="kpi-value" id="det-pct" style="color:var(--blue)">—</div>
          <div class="kpi-sub" style="color:var(--text-muted)">completado</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Estado actual</div>
          <div id="det-status-wrap" style="margin-top:6px;"></div>
        </div>
      </div>

      <!-- Etapas -->
      <div>
        <div class="section-title">Etapas de instalación</div>
        <div class="card">
          <div class="etapa-list" id="etapas-list"></div>
        </div>
      </div>

      <!-- Observación -->
      <div>
        <div class="section-title">Observación de campo</div>
        <div class="card">
          <p id="det-obs" style="font-size:14px; color:var(--text); line-height:1.6;">—</p>
        </div>
      </div>

      <!-- Cronograma -->
      <div>
        <div class="section-title">Cronograma</div>
        <div class="card" style="display:flex; flex-direction:column; gap:8px;">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <span style="font-size:13px; color:var(--text-muted);">Inicio planificado</span>
            <span style="font-size:13px; font-weight:600;" id="det-inicio">—</span>
          </div>
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <span style="font-size:13px; color:var(--text-muted);">Fin planificado</span>
            <span style="font-size:13px; font-weight:600;" id="det-fin">—</span>
          </div>
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <span style="font-size:13px; color:var(--text-muted);">Inspector ACI</span>
            <span style="font-size:13px; font-weight:600;" id="det-aci">—</span>
          </div>
        </div>
      </div>

      <!-- Historial registros -->
      <div>
        <div class="section-title">Últimos registros</div>
        <div class="card">
          <div id="det-historial" style="display:flex; flex-direction:column; gap:10px;"></div>
        </div>
      </div>

      <!-- Botones acción -->
      <div style="display:flex; gap:10px;">
        <button class="btn-secondary" onclick="showRegistro()"><i class="ti ti-edit" style="font-size:16px" aria-hidden="true"></i> Registrar</button>
        <button class="btn-secondary" onclick="showToast('Reporte PDF generado')"><i class="ti ti-file-export" style="font-size:16px" aria-hidden="true"></i> Exportar</button>
      </div>
      <div style="height: 8px;"></div>
    </div>
  </div>

  <!-- ════════════════════════════════ -->
  <!-- SCREEN: REGISTRO                -->
  <!-- ════════════════════════════════ -->
  <div id="screen-registro" class="screen">
    <div class="detail-header">
      <button class="back-btn" onclick="goBackToDetail()"><i class="ti ti-arrow-left" style="font-size:17px"></i> Detalle</button>
      <div class="detail-title">Registrar avance</div>
      <div class="detail-sub" id="reg-obra-nombre">—</div>
    </div>
    <div class="scroll-area">

      <div class="card" style="display:flex; flex-direction:column; gap:16px;">

        <div class="form-group">
          <label class="form-label">Etapa actual</label>
          <select class="form-control" id="reg-etapa">
            <option>Pre-construcción</option>
            <option>Zanjeado</option>
            <option>Tendido de tubería</option>
            <option>Instalación interna</option>
            <option>Inspección ACI</option>
            <option>Habilitación / Entrega</option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">Avance de etapa: <span id="reg-pct-label" style="font-weight:700; color:var(--blue);">60%</span></label>
          <input type="range" min="0" max="100" value="60" step="1" id="reg-slider"
            oninput="document.getElementById('reg-pct-label').textContent = this.value + '%'">
        </div>

        <div class="form-group">
          <label class="form-label">Estado de obra</label>
          <select class="form-control" id="reg-estado">
            <option>En ejecución</option>
            <option>Observada</option>
            <option>Paralizada</option>
            <option>Completada</option>
            <option>Por iniciar</option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">Conexiones nuevas completadas</label>
          <input type="number" class="form-control" id="reg-conexiones" min="0" value="0" placeholder="0">
        </div>

        <div class="form-group">
          <label class="form-label">Observaciones de campo</label>
          <textarea class="form-control" id="reg-obs" rows="3" placeholder="Ej: Dificultad en cruce de pista, requiere romper calzada sección km 2+350..."></textarea>
        </div>

      </div>

      <!-- Evidencias -->
      <div>
        <div class="section-title">Evidencia</div>
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div class="card" style="display:flex; flex-direction:column; align-items:center; gap:8px; padding:18px; cursor:pointer;" onclick="capturePhoto()">
            <i class="ti ti-camera" style="font-size:30px; color:var(--blue)" aria-hidden="true"></i>
            <span style="font-size:13px; color:var(--text-muted); text-align:center;">Foto<br>evidencia</span>
          </div>
          <div class="card" style="display:flex; flex-direction:column; align-items:center; gap:8px; padding:18px; cursor:pointer;" onclick="captureGPS()">
            <i class="ti ti-map-pin" style="font-size:30px; color:var(--blue)" aria-hidden="true"></i>
            <span id="gps-label" style="font-size:13px; color:var(--text-muted); text-align:center;">Capturar<br>GPS</span>
          </div>
        </div>
      </div>

      <button class="btn-primary" onclick="guardarRegistro()">
        <i class="ti ti-check" style="font-size:18px" aria-hidden="true"></i>
        Guardar registro
      </button>
      <div style="height:8px;"></div>
    </div>
  </div>

  <!-- ════════════════════════════════ -->
  <!-- SCREEN: ALERTAS                 -->
  <!-- ════════════════════════════════ -->
  <div id="screen-alertas" class="screen">
    <div class="top-bar">
      <i class="ti ti-bell top-bar-icon" aria-hidden="true"></i>
      <h1>Alertas y pendientes</h1>
    </div>
    <div class="scroll-area">

      <div>
        <div class="section-title">🔴 Críticas</div>
        <div style="display:flex; flex-direction:column; gap:10px;">
          <div class="alert-item" style="border-left:3px solid var(--red);">
            <i class="ti ti-alert-triangle alert-icon" style="color:var(--red)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2371 · Torre Lima paralizada</div>
              <div class="alert-det">Falla en terreno — roca encontrada en zanjeado km 1+200. Requiere equipo de roca. Resolución inmediata.</div>
              <div class="alert-time">Hace 2 horas · Lince</div>
            </div>
          </div>
          <div class="alert-item" style="border-left:3px solid var(--red);">
            <i class="ti ti-calendar-x alert-icon" style="color:var(--red)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2402 · Cronograma vencido</div>
              <div class="alert-det">Plazo superado en 8 días hábiles. Actualizar fecha de entrega con ACI y cliente.</div>
              <div class="alert-time">Ayer · San Isidro</div>
            </div>
          </div>
        </div>
      </div>

      <div>
        <div class="section-title">🟡 Pendientes</div>
        <div style="display:flex; flex-direction:column; gap:10px;">
          <div class="alert-item" style="border-left:3px solid var(--amber);">
            <i class="ti ti-file-check alert-icon" style="color:var(--amber)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2389 · Revisión ACI pendiente</div>
              <div class="alert-det">Inspección programada para el 14 jun 2026. Confirmar asistencia con inspector Ruiz.</div>
              <div class="alert-time">Programado · Miraflores</div>
            </div>
          </div>
          <div class="alert-item" style="border-left:3px solid var(--amber);">
            <i class="ti ti-package alert-icon" style="color:var(--amber)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2391 · Materiales por confirmar</div>
              <div class="alert-det">Tubería PE 100 SDR11 — solicitar a almacén antes del 12 jun. Stock: 0 unidades.</div>
              <div class="alert-time">Urgente · Almacén central</div>
            </div>
          </div>
          <div class="alert-item" style="border-left:3px solid var(--amber);">
            <i class="ti ti-user-check alert-icon" style="color:var(--amber)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2415 · Asignar ingeniero de campo</div>
              <div class="alert-det">Residencial Alameda por iniciar. Falta asignación de responsable de obra.</div>
              <div class="alert-time">Esta semana · La Molina</div>
            </div>
          </div>
        </div>
      </div>

      <div>
        <div class="section-title">✅ Completadas hoy</div>
        <div style="display:flex; flex-direction:column; gap:10px; opacity:0.7;">
          <div class="alert-item" style="border-left:3px solid var(--green);">
            <i class="ti ti-circle-check alert-icon" style="color:var(--green)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2398 · 12 conexiones habilitadas</div>
              <div class="alert-det">Reporte enviado al cliente. Acta de entrega firmada con ACI.</div>
              <div class="alert-time">Hoy 10:15 AM · San Borja</div>
            </div>
          </div>
          <div class="alert-item" style="border-left:3px solid var(--green);">
            <i class="ti ti-circle-check alert-icon" style="color:var(--green)" aria-hidden="true"></i>
            <div>
              <div class="alert-title">OB-2405 · Zanjeado completado</div>
              <div class="alert-det">800 ml de red completados. Pase a etapa de tendido de tubería.</div>
              <div class="alert-time">Hoy 08:30 AM · Chorrillos</div>
            </div>
          </div>
        </div>
      </div>

      <div style="height:8px;"></div>
    </div>
  </div>

  <!-- ════════════════════════════════ -->
  <!-- SCREEN: REPORTE                 -->
  <!-- ════════════════════════════════ -->
  <div id="screen-reporte" class="screen">
    <div class="top-bar">
      <i class="ti ti-chart-bar top-bar-icon" aria-hidden="true"></i>
      <h1>Reporte semanal</h1>
    </div>
    <div class="scroll-area">

      <!-- KPIs semanales -->
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">Registros esta semana</div>
          <div class="kpi-value" style="color:var(--blue)">34</div>
          <div class="kpi-sub" style="color:var(--text-muted)">en 12 obras</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Avance neto</div>
          <div class="kpi-value" style="color:var(--green)">+5%</div>
          <div class="kpi-sub" style="color:var(--green)">vs semana anterior</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Conexiones semana</div>
          <div class="kpi-value" style="color:var(--amber)">47</div>
          <div class="kpi-sub" style="color:var(--text-muted)">Meta: 50</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Eficiencia</div>
          <div class="kpi-value" style="color:var(--blue)">94%</div>
          <div class="kpi-sub" style="color:var(--green)">↑ Óptimo</div>
        </div>
      </div>

      <!-- Gráfico segmentos -->
      <div>
        <div class="section-title">Conexiones por segmento</div>
        <div class="card card-sm">
          <div class="chart-wrap">
            <canvas id="chart-segmento" role="img" aria-label="Conexiones nuevas por segmento de negocio">Inmobiliarias 147, Comercios KAM 68, Industrias 32.</canvas>
          </div>
          <div class="legend-row">
            <div class="legend-item"><div class="legend-dot" style="background:#185FA5"></div>Inmobiliarias (147)</div>
            <div class="legend-item"><div class="legend-dot" style="background:#3B6D11"></div>Comercios KAM (68)</div>
            <div class="legend-item"><div class="legend-dot" style="background:#BA7517"></div>Industrias (32)</div>
          </div>
        </div>
      </div>

      <!-- Gráfico estado obras -->
      <div>
        <div class="section-title">Estado de obras activas</div>
        <div class="card card-sm">
          <div class="chart-wrap-sm">
            <canvas id="chart-estado" role="img" aria-label="Distribución de estados de obras activas">En ejecución 6, Observadas 3, Por iniciar 2, Paralizadas 1.</canvas>
          </div>
          <div class="legend-row" style="justify-content:center;">
            <div class="legend-item"><div class="legend-dot" style="background:#185FA5"></div>Ejecución (6)</div>
            <div class="legend-item"><div class="legend-dot" style="background:#BA7517"></div>Observadas (3)</div>
            <div class="legend-item"><div class="legend-dot" style="background:#3B6D11"></div>Por iniciar (2)</div>
            <div class="legend-item"><div class="legend-dot" style="background:#A32D2D"></div>Paralizadas (1)</div>
          </div>
        </div>
      </div>

      <!-- Resumen ingeniero -->
      <div>
        <div class="section-title">Rendimiento por ingeniero</div>
        <div class="card" style="display:flex; flex-direction:column; gap:0;">
          <div class="etapa-row">
            <div><div class="etapa-name">Ing. García Romero</div><div class="etapa-det">4 obras · San Borja, Miraflores</div></div>
            <span class="pill pill-green">92%</span>
          </div>
          <div class="etapa-row">
            <div><div class="etapa-name">Ing. Quispe Salinas</div><div class="etapa-det">3 obras · Lince, San Isidro</div></div>
            <span class="pill pill-amber">67%</span>
          </div>
          <div class="etapa-row">
            <div><div class="etapa-name">Ing. Torres Huanca</div><div class="etapa-det">3 obras · La Molina, Surco</div></div>
            <span class="pill pill-blue">35%</span>
          </div>
          <div class="etapa-row" style="border:none;">
            <div><div class="etapa-name">Ing. Mamani Cruz</div><div class="etapa-det">2 obras · Chorrillos</div></div>
            <span class="pill pill-green">88%</span>
          </div>
        </div>
      </div>

      <button class="btn-primary" onclick="exportarReporte()">
        <i class="ti ti-download" style="font-size:18px" aria-hidden="true"></i>
        Exportar reporte PDF
      </button>
      <div style="height:8px;"></div>
    </div>
  </div>

  <!-- ═══════════════════ NAV BAR ═══ -->
  <nav class="nav-bar" role="navigation" aria-label="Navegación principal">
    <button class="nav-item active" id="nav-home" onclick="switchNav('home')" aria-label="Inicio">
      <i class="ti ti-home" aria-hidden="true"></i>Inicio
    </button>
    <button class="nav-item" id="nav-alertas" onclick="switchNav('alertas')" aria-label="Alertas, 4 pendientes">
      <span class="nav-dot"><i class="ti ti-bell" aria-hidden="true"></i></span>Alertas
    </button>
    <button class="nav-item" id="nav-reporte" onclick="switchNav('reporte')" aria-label="Reporte">
      <i class="ti ti-chart-bar" aria-hidden="true"></i>Reporte
    </button>
  </nav>

</div><!-- /app -->

<!-- Toast -->
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<!-- Modal foto -->
<div class="modal-backdrop" id="modal-foto" onclick="closeModal('modal-foto')">
  <div class="modal-sheet" onclick="event.stopPropagation()">
    <div class="modal-handle"></div>
    <div class="modal-title">Agregar foto</div>
    <input type="file" accept="image/*" capture="environment" id="foto-input" style="display:none" onchange="fotoSeleccionada(this)">
    <button class="btn-primary" onclick="document.getElementById('foto-input').click()">
      <i class="ti ti-camera" style="font-size:18px" aria-hidden="true"></i> Tomar foto
    </button>
    <button class="btn-secondary" onclick="document.getElementById('foto-input').click()" style="width:100%; justify-content:center;">
      <i class="ti ti-photo" style="font-size:16px" aria-hidden="true"></i> Elegir de galería
    </button>
  </div>
</div>

<script>
/* ═══════════════════════════════════════
   DATA: Obras
═══════════════════════════════════════ */
const obras = [
  {
    id: 'OB-2401', nombre: 'Urb. Los Jardines', distrito: 'San Borja',
    segmento: 'Inmobiliarias', estado: 'En ejecución', pct: 82,
    etapaActual: 'Tendido de tubería', obs: 'Avance normal. Terreno sin dificultades. Cruce de pista completado.',
    inicio: '15 Mar 2026', fin: '20 Jun 2026', aci: 'Ing. Ruiz Medina',
    historial: [
      { fecha: 'Hoy 09:00', usuario: 'J. García', nota: 'Zanjeado completado al 100%. Inicio tendido.', pct: 82 },
      { fecha: '09 Jun', usuario: 'J. García', nota: 'Zanjeado 80% completado, sin incidencias.', pct: 75 },
    ]
  },
  {
    id: 'OB-2389', nombre: 'Conj. Hab. El Mirador', distrito: 'Miraflores',
    segmento: 'Inmobiliarias', estado: 'Observada', pct: 45,
    etapaActual: 'Instalación interna', obs: 'Revisión ACI pendiente por observación de medidor en piso 3. Reprogramar visita.',
    inicio: '01 Feb 2026', fin: '30 Jun 2026', aci: 'Ing. Flores Castro',
    historial: [
      { fecha: '08 Jun', usuario: 'M. Quispe', nota: 'ACI observó instalación de medidor. Requiere corrección.', pct: 45 },
      { fecha: '05 Jun', usuario: 'M. Quispe', nota: 'Instalación interna 40% avance.', pct: 40 },
    ]
  },
  {
    id: 'OB-2371', nombre: 'Edif. Comercial Torre Lima', distrito: 'Lince',
    segmento: 'Comercios KAM', estado: 'Paralizada', pct: 28,
    etapaActual: 'Zanjeado', obs: 'PARALIZADA: Roca encontrada en zanjeado km 1+200. Requiere equipo especializado. Espera autorización gerencia.',
    inicio: '10 Ene 2026', fin: '15 May 2026', aci: 'Ing. Vargas López',
    historial: [
      { fecha: '07 Jun', usuario: 'R. Torres', nota: 'Trabajo detenido por obstáculo de roca. Se informó a supervisor.', pct: 28 },
      { fecha: '05 Jun', usuario: 'R. Torres', nota: 'Zanjeado avanza con dificultad, terreno rocoso.', pct: 22 },
    ]
  },
  {
    id: 'OB-2415', nombre: 'Residencial Alameda', distrito: 'La Molina',
    segmento: 'Inmobiliarias', estado: 'Por iniciar', pct: 5,
    etapaActual: 'Pre-construcción', obs: 'Permisos municipales aprobados. Pendiente asignación de ingeniero de campo y coordinación ACI.',
    inicio: '15 Jun 2026', fin: '30 Sep 2026', aci: 'Por asignar',
    historial: [
      { fecha: '06 Jun', usuario: 'Admin', nota: 'Expediente aprobado por Municipalidad de La Molina.', pct: 5 },
    ]
  },
  {
    id: 'OB-2398', nombre: 'Urb. Santa Rosa', distrito: 'San Borja',
    segmento: 'Inmobiliarias', estado: 'Completada', pct: 100,
    etapaActual: 'Habilitación / Entrega', obs: 'Obra completada. 12 conexiones habilitadas. Acta firmada.',
    inicio: '01 Feb 2026', fin: '10 Jun 2026', aci: 'Ing. Ruiz Medina',
    historial: [
      { fecha: 'Hoy 10:15', usuario: 'J. García', nota: '12 puntos habilitados. Entrega firmada con cliente.', pct: 100 },
    ]
  },
  {
    id: 'OB-2405', nombre: 'Urb. Las Palmas', distrito: 'Chorrillos',
    segmento: 'Inmobiliarias', estado: 'En ejecución', pct: 55,
    etapaActual: 'Tendido de tubería', obs: 'Zanjeado completado. Inicio de tendido de tubería PE 100.',
    inicio: '01 Abr 2026', fin: '31 Jul 2026', aci: 'Ing. Mamani Cruz',
    historial: [
      { fecha: 'Hoy 08:30', usuario: 'L. Mamani', nota: 'Zanjeado 800ml completado. Inicio tendido.', pct: 55 },
    ]
  },
];

/* ═══════════════════════════════════════
   STATE
═══════════════════════════════════════ */
let currentScreen = 'home';
let currentObra = null;
let deferredPrompt = null;
let gpsCoords = null;

/* ═══════════════════════════════════════
   NAVIGATION
═══════════════════════════════════════ */
function switchNav(tab) {
  ['home','alertas','reporte'].forEach(t => {
    document.getElementById('screen-' + t).classList.remove('active');
    document.getElementById('nav-' + t).classList.remove('active');
  });
  document.getElementById('screen-detail').classList.remove('active');
  document.getElementById('screen-registro').classList.remove('active');
  document.getElementById('screen-' + tab).classList.add('active');
  document.getElementById('nav-' + tab).classList.add('active');
  currentScreen = tab;
}

function showDetail(obraId) {
  currentObra = obras.find(o => o.id === obraId);
  if (!currentObra) return;
  renderDetail(currentObra);
  ['home','alertas','reporte','registro'].forEach(s => {
    const el = document.getElementById('screen-' + s);
    if (el) el.classList.remove('active');
  });
  document.getElementById('screen-detail').classList.add('active');
  currentScreen = 'detail';
}

function goBack() {
  document.getElementById('screen-detail').classList.remove('active');
  document.getElementById('screen-home').classList.add('active');
  document.getElementById('nav-home').classList.add('active');
  currentScreen = 'home';
}

function showRegistro() {
  if (!currentObra) return;
  document.getElementById('reg-obra-nombre').textContent = currentObra.id + ' · ' + currentObra.nombre;
  document.getElementById('screen-detail').classList.remove('active');
  document.getElementById('screen-registro').classList.add('active');
  currentScreen = 'registro';
}

function goBackToDetail() {
  document.getElementById('screen-registro').classList.remove('active');
  document.getElementById('screen-detail').classList.add('active');
  currentScreen = 'detail';
}

/* ═══════════════════════════════════════
   RENDER OBRAS LIST
═══════════════════════════════════════ */
function pillClass(estado) {
  if (estado === 'En ejecución' || estado === 'Completada') return 'pill-green';
  if (estado === 'Observada') return 'pill-amber';
  if (estado === 'Paralizada') return 'pill-red';
  return 'pill-blue';
}
function progressColor(estado) {
  if (estado === 'En ejecución' || estado === 'Completada') return 'var(--green)';
  if (estado === 'Observada') return 'var(--amber)';
  if (estado === 'Paralizada') return 'var(--red)';
  return 'var(--blue)';
}

function renderObras(lista) {
  const container = document.getElementById('obras-list');
  container.innerHTML = lista.map(o => `
    <div class="obra-card" onclick="showDetail('${o.id}')" role="button" aria-label="Ver detalle de ${o.nombre}">
      <div class="obra-header">
        <div>
          <div class="obra-name">${o.nombre}</div>
          <div class="obra-meta">${o.id} · ${o.distrito} · ${o.segmento}</div>
        </div>
        <span class="pill ${pillClass(o.estado)}">${o.estado}</span>
      </div>
      <div class="progress-row">
        <div class="progress-wrap">
          <div class="progress-fill" style="width:${o.pct}%; background:${progressColor(o.estado)};"></div>
        </div>
        <span class="progress-pct" style="color:${progressColor(o.estado)}">${o.pct}%</span>
      </div>
    </div>
  `).join('');
}

function filtrarObras(q) {
  const filtradas = obras.filter(o =>
    o.nombre.toLowerCase().includes(q.toLowerCase()) ||
    o.id.toLowerCase().includes(q.toLowerCase()) ||
    o.distrito.toLowerCase().includes(q.toLowerCase())
  );
  renderObras(filtradas);
}

/* ═══════════════════════════════════════
   RENDER DETAIL
═══════════════════════════════════════ */
function etapaEstado(etapaActual, etapa) {
  const orden = ['Pre-construcción','Zanjeado','Tendido de tubería','Instalación interna','Inspección ACI','Habilitación / Entrega'];
  const iActual = orden.indexOf(etapaActual);
  const iEtapa = orden.indexOf(etapa);
  if (iEtapa < iActual) return ['pill-green','Completo'];
  if (iEtapa === iActual) return ['pill-blue','En curso'];
  return ['pill','Pendiente'];
}

function renderDetail(o) {
  document.getElementById('det-nombre').textContent = o.nombre;
  document.getElementById('det-meta').textContent = o.id + ' · ' + o.distrito + ' · ' + o.segmento;
  document.getElementById('det-pct').textContent = o.pct + '%';
  document.getElementById('det-status-wrap').innerHTML = `<span class="pill ${pillClass(o.estado)}">${o.estado}</span>`;
  document.getElementById('det-obs').textContent = o.obs;
  document.getElementById('det-inicio').textContent = o.inicio;
  document.getElementById('det-fin').textContent = o.fin;
  document.getElementById('det-aci').textContent = o.aci;

  const etapas = ['Pre-construcción','Zanjeado','Tendido de tubería','Instalación interna','Inspección ACI','Habilitación / Entrega'];
  const etapasDesc = {
    'Pre-construcción': 'Permisos y levantamiento',
    'Zanjeado': 'Excavación de red',
    'Tendido de tubería': 'Instalación PE/AC',
    'Instalación interna': 'Gasodomésticos, medidor',
    'Inspección ACI': 'Revisión y habilitación',
    'Habilitación / Entrega': 'Entrega al cliente',
  };
  document.getElementById('etapas-list').innerHTML = etapas.map(et => {
    const [cls, lbl] = etapaEstado(o.etapaActual, et);
    return `<div class="etapa-row">
      <div><div class="etapa-name">${et}</div><div class="etapa-det">${etapasDesc[et]}</div></div>
      <span class="pill ${cls}">${lbl}</span>
    </div>`;
  }).join('');

  document.getElementById('det-historial').innerHTML = o.historial.map(h => `
    <div style="border-left:3px solid var(--blue); padding-left:12px;">
      <div style="font-size:12px; color:var(--text-muted); margin-bottom:2px;">${h.fecha} · ${h.usuario} · <strong style="color:var(--blue)">${h.pct}%</strong></div>
      <div style="font-size:13px; color:var(--text); line-height:1.5;">${h.nota}</div>
    </div>
  `).join('');
}

/* ═══════════════════════════════════════
   GUARDAR REGISTRO
═══════════════════════════════════════ */
function guardarRegistro() {
  if (!currentObra) return;
  const etapa = document.getElementById('reg-etapa').value;
  const pct = parseInt(document.getElementById('reg-slider').value);
  const estado = document.getElementById('reg-estado').value;
  const obs = document.getElementById('reg-obs').value || 'Sin observaciones.';
  const conexiones = parseInt(document.getElementById('reg-conexiones').value) || 0;

  // Actualizar obra en memoria
  currentObra.pct = pct;
  currentObra.estado = estado;
  currentObra.etapaActual = etapa;
  currentObra.obs = obs;

  const now = new Date();
  const hora = now.toLocaleTimeString('es-PE', { hour: '2-digit', minute: '2-digit' });
  currentObra.historial.unshift({
    fecha: 'Hoy ' + hora,
    usuario: 'Tú',
    nota: `[${etapa}] ${obs}${conexiones > 0 ? ' · ' + conexiones + ' conexiones nuevas.' : ''}`,
    pct
  });

  // Limpiar form
  document.getElementById('reg-obs').value = '';
  document.getElementById('reg-conexiones').value = '0';
  document.getElementById('reg-slider').value = '60';
  document.getElementById('reg-pct-label').textContent = '60%';

  renderObras(obras);
  showToast('✓ Registro guardado correctamente');
  setTimeout(() => {
    goBackToDetail();
    renderDetail(currentObra);
  }, 600);
}

/* ═══════════════════════════════════════
   GPS
═══════════════════════════════════════ */
function captureGPS() {
  if (!navigator.geolocation) { showToast('GPS no disponible en este dispositivo'); return; }
  showToast('Obteniendo ubicación GPS...');
  navigator.geolocation.getCurrentPosition(pos => {
    gpsCoords = { lat: pos.coords.latitude.toFixed(5), lng: pos.coords.longitude.toFixed(5) };
    document.getElementById('gps-label').textContent = gpsCoords.lat + ', ' + gpsCoords.lng;
    showToast('Ubicación capturada: ' + gpsCoords.lat + ', ' + gpsCoords.lng);
  }, () => {
    showToast('No se pudo obtener GPS. Activa la ubicación.');
  });
}

/* ═══════════════════════════════════════
   FOTO
═══════════════════════════════════════ */
function capturePhoto() {
  document.getElementById('modal-foto').classList.add('open');
}
function fotoSeleccionada(input) {
  if (input.files && input.files[0]) {
    showToast('Foto adjuntada correctamente');
    closeModal('modal-foto');
  }
}
function closeModal(id) { document.getElementById(id).classList.remove('open'); }

/* ═══════════════════════════════════════
   EXPORTAR REPORTE
═══════════════════════════════════════ */
function exportarReporte() {
  const lines = obras.map(o => `${o.id} | ${o.nombre} | ${o.distrito} | ${o.estado} | ${o.pct}%`).join('\n');
  const content = `REPORTE DE AVANCE DE OBRA\nCálidda — Gas Natural de Lima y Callao\nFecha: ${new Date().toLocaleDateString('es-PE')}\n\n${'='.repeat(60)}\n\n${lines}\n\n${'='.repeat(60)}\nGenerado por App Seguimiento de Obra`;
  const blob = new Blob([content], { type: 'text/plain' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'reporte_obra_' + new Date().toISOString().slice(0,10) + '.txt';
  a.click();
  URL.revokeObjectURL(url);
  showToast('Reporte exportado');
}

/* ═══════════════════════════════════════
   TOAST
═══════════════════════════════════════ */
let toastTimer;
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2500);
}

/* ═══════════════════════════════════════
   PWA INSTALL
═══════════════════════════════════════ */
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredPrompt = e;
  document.getElementById('install-banner').style.display = 'flex';
});
window.addEventListener('appinstalled', () => {
  document.getElementById('install-banner').style.display = 'none';
  showToast('¡App instalada correctamente!');
});

function promptInstall() {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then(result => {
      if (result.outcome === 'accepted') showToast('¡Instalando app...');
      deferredPrompt = null;
    });
  } else {
    showToast('Usa el menú del navegador → "Agregar a pantalla de inicio"');
  }
}
function dismissInstall(e) {
  e.stopPropagation();
  document.getElementById('install-banner').style.display = 'none';
}

// Ocultar banner si ya está instalado
if (window.matchMedia('(display-mode: standalone)').matches) {
  document.getElementById('install-banner').style.display = 'none';
}

/* ═══════════════════════════════════════
   RELOJ
═══════════════════════════════════════ */
function updateClock() {
  const now = new Date();
  document.getElementById('clock').textContent = now.toLocaleTimeString('es-PE', { hour: '2-digit', minute: '2-digit' });
}
updateClock();
setInterval(updateClock, 30000);

/* ═══════════════════════════════════════
   CHARTS
═══════════════════════════════════════ */
const isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
const gridColor = isDark ? 'rgba(255,255,255,0.07)' : 'rgba(0,0,0,0.06)';
const textColor = isDark ? '#888' : '#999';

// Chart mensual
new Chart(document.getElementById('chart-mensual'), {
  type: 'line',
  data: {
    labels: ['Ene','Feb','Mar','Abr','May','Jun'],
    datasets: [{
      label: 'Avance %',
      data: [42,51,55,60,63,68],
      borderColor: '#185FA5',
      backgroundColor: 'rgba(24,95,165,0.08)',
      fill: true,
      tension: 0.4,
      pointRadius: 5,
      pointBackgroundColor: '#185FA5',
      pointBorderColor: '#fff',
      pointBorderWidth: 2,
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    scales: {
      x: { grid: { color: gridColor }, ticks: { color: textColor, font: { size: 11 } } },
      y: {
        grid: { color: gridColor }, ticks: { color: textColor, font: { size: 11 }, callback: v => v + '%' },
        min: 30, max: 80
      }
    }
  }
});

// Chart segmentos
new Chart(document.getElementById('chart-segmento'), {
  type: 'bar',
  data: {
    labels: ['Inmobiliarias','Comercios KAM','Industrias'],
    datasets: [{
      label: 'Conexiones',
      data: [147, 68, 32],
      backgroundColor: ['#185FA5','#3B6D11','#BA7517'],
      borderRadius: 6,
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    scales: {
      x: { grid: { color: gridColor }, ticks: { color: textColor, font: { size: 11 }, autoSkip: false } },
      y: { grid: { color: gridColor }, ticks: { color: textColor, font: { size: 11 } } }
    }
  }
});

// Chart estado
new Chart(document.getElementById('chart-estado'), {
  type: 'doughnut',
  data: {
    labels: ['En ejecución','Observadas','Por iniciar','Paralizadas'],
    datasets: [{
      data: [6,3,2,1],
      backgroundColor: ['#185FA5','#BA7517','#3B6D11','#A32D2D'],
      borderWidth: 3,
      borderColor: isDark ? '#1c1f26' : '#ffffff',
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    cutout: '62%'
  }
});

/* ═══════════════════════════════════════
   SERVICE WORKER (PWA offline)
═══════════════════════════════════════ */
if ('serviceWorker' in navigator) {
  const swCode = `
    const CACHE = 'obra-gas-v1';
    const ASSETS = ['/'];
    self.addEventListener('install', e => e.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS))));
    self.addEventListener('fetch', e => e.respondWith(
      caches.match(e.request).then(r => r || fetch(e.request).catch(() => caches.match('/')))
    ));
  `;
  const swBlob = new Blob([swCode], { type: 'application/javascript' });
  const swUrl = URL.createObjectURL(swBlob);
  navigator.serviceWorker.register(swUrl).catch(() => {});
}

/* ═══════════════════════════════════════
   INIT
═══════════════════════════════════════ */
renderObras(obras);
</script>
</body>
</html>
