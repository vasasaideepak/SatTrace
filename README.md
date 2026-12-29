<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>SatTrace — Hybrid Satellite &amp; AI Feature Extractor</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Leaflet.js via cdnjs (reliable on mobile networks) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>

  <!-- Turf.js via cdnjs -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/Turf.js/6.5.0/turf.min.js"></script>

  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #0b1120;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    #map {
      position: fixed;
      top: 0;
      right: 0;
      bottom: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 1;
      background: #0f172a;
    }

    /* Prevent Tailwind preflight from clipping Leaflet tiles */
    .leaflet-container img,
    .leaflet-tile-pane img {
      max-width: none !important;
      max-height: none !important;
    }

    .glass {
      background: rgba(15, 23, 42, 0.9);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(148, 163, 184, 0.25);
      box-shadow: 0 10px 28px -6px rgba(0, 0, 0, 0.6);
    }

    .leaflet-control-zoom {
      border: none !important;
      margin-right: 12px !important;
      margin-bottom: 112px !important;
      border-radius: 14px !important;
      overflow: hidden;
    }
    .leaflet-control-zoom a {
      background: rgba(15, 23, 42, 0.92) !important;
      color: #f8fafc !important;
      border: 1px solid rgba(148, 163, 184, 0.22) !important;
      width: 38px !important;
      height: 38px !important;
      line-height: 36px !important;
      font-size: 18px !important;
    }

    .leaflet-control-attribution {
      background: rgba(15, 23, 42, 0.75) !important;
      color: #94a3b8 !important;
      font-size: 10px !important;
      border-top-left-radius: 8px;
      padding: 2px 6px !important;
    }
    .leaflet-control-attribution a { color: #38bdf8 !important; }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .vertex-handle {
      width: 14px;
      height: 14px;
      background: #ffffff;
      border: 2.5px solid #0284c7;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.6);
    }
    .midpoint-handle {
      width: 16px;
      height: 16px;
      background: rgba(14, 165, 233, 0.9);
      color: #fff;
      border: 1.5px solid #fff;
      border-radius: 9999px;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      line-height: 1;
    }
  </style>
</head>
<body class="text-slate-100">

  <!-- Visible Error Banner -->
  <div id="errorBanner" class="hidden fixed top-0 left-0 right-0 z-[2000] bg-red-600/95 text-white px-4 py-2.5 text-xs font-medium flex items-center justify-between shadow-lg">
    <span id="errorBannerText" class="pr-3 break-words">Error</span>
    <button id="errorBannerClose" type="button" class="bg-red-800 hover:bg-red-900 rounded-lg px-2.5 py-1 text-xs font-semibold shrink-0">Dismiss</button>
  </div>

  <!-- Map Container -->
  <div id="map"></div>

  <!-- Top Left: Drawer Toggle -->
  <button id="drawerToggleBtn" type="button" class="glass fixed top-3 left-3 z-[500] rounded-2xl px-3.5 py-2.5 text-xs font-semibold text-slate-100 flex items-center gap-2 active:scale-95 transition">
    <span>☰ Tools &amp; Features</span>
    <span id="featureCountBadge" class="bg-sky-500 text-white text-[11px] font-bold px-1.5 py-0.5 rounded-full min-w-[20px] text-center">0</span>
  </button>

  <!-- Top Right: Base Layer Switcher -->
  <div id="baseSwitcher" class="glass fixed top-3 right-3 z-[500] rounded-2xl p-1 flex items-center gap-0.5 text-[11px] font-semibold">
    <button type="button" data-base="hybrid" class="base-btn px-2.5 py-1.5 rounded-xl bg-sky-500 text-white">Hybrid</button>
    <button type="button" data-base="satellite" class="base-btn px-2.5 py-1.5 rounded-xl text-slate-300">Satellite</button>
    <button type="button" data-base="street" class="base-btn px-2.5 py-1.5 rounded-xl text-slate-300">Street</button>
  </div>

  <!-- Collapsible Drawer -->
  <aside id="drawer" class="glass fixed top-0 left-0 bottom-0 w-[86vw] max-w-[340px] z-[900] -translate-x-full transition-transform duration-200 flex flex-col">
    <div class="p-4 border-b border-slate-700/60 flex items-center justify-between">
      <div>
        <h1 class="text-base font-bold text-white">SatTrace</h1>
        <p class="text-[11px] text-slate-400">Hybrid Satellite &amp; Feature Extractor</p>
      </div>
      <button id="drawerCloseBtn" type="button" class="px-2.5 py-1.5 rounded-xl bg-slate-800 text-slate-200 text-xs font-bold">✕</button>
    </div>

    <div class="p-3 border-b border-slate-700/60">
      <form id="searchForm" class="flex gap-1.5">
        <input id="searchInput" type="text" placeholder="Search place or lat, lng..." class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white placeholder-slate-400 focus:outline-none focus:border-sky-500" />
        <button type="submit" class="bg-sky-500 text-white rounded-xl px-3 py-2 text-xs font-semibold shrink-0">Go</button>
      </form>
      <div id="searchResults" class="hidden mt-2 max-h-36 overflow-y-auto space-y-1"></div>
    </div>

    <div class="p-3 border-b border-slate-700/60 space-y-2.5 text-xs">
      <div class="flex items-center justify-between">
        <span class="font-semibold text-slate-300">Road Display</span>
        <div class="flex bg-slate-900 rounded-lg p-0.5 border border-slate-700">
          <button type="button" data-road-mode="centerline" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold text-slate-300">Center</button>
          <button type="button" data-road-mode="edges" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold text-slate-300">Edges</button>
          <button type="button" data-road-mode="both" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold bg-sky-500 text-white">Both</button>
        </div>
      </div>
      <div class="flex items-center justify-between">
        <label class="flex items-center gap-2 text-slate-300">
          <input id="drawerAutoJoinChk" type="checkbox" checked class="accent-sky-500 w-3.5 h-3.5" />
          <span>Auto-Join &amp; Intersect</span>
        </label>
        <button id="drawerJoinBtn" type="button" class="bg-emerald-600 text-white rounded-lg px-2.5 py-1 text-[11px] font-semibold">Join &amp; Intersect</button>
      </div>
    </div>

    <div class="flex-1 overflow-y-auto p-3 space-y-2">
      <div class="flex items-center justify-between mb-1">
        <span class="text-xs font-semibold text-slate-300">Extracted Features</span>
        <button id="clearAllBtn" type="button" class="text-[11px] font-semibold text-rose-400">Clear All</button>
      </div>
      <div id="featureList" class="space-y-2">
        <div class="text-center text-xs text-slate-500 py-8">No features yet.<br />Use Curve Draw or 3-Click Box on the map.</div>
      </div>
    </div>

    <div class="p-3 border-t border-slate-700/60">
      <div class="grid grid-cols-3 gap-1.5">
        <button id="exportGeoJsonBtn" type="button" class="bg-sky-600 text-white rounded-xl py-2 text-[11px] font-semibold">GeoJSON</button>
        <button id="exportKmlBtn" type="button" class="bg-indigo-600 text-white rounded-xl py-2 text-[11px] font-semibold">KML</button>
        <button id="copyJsonBtn" type="button" class="bg-slate-700 text-white rounded-xl py-2 text-[11px] font-semibold">Copy JSON</button>
      </div>
    </div>
  </aside>

  <!-- Road / Curve Sub-Bar -->
  <div id="roadSubBar" class="hidden glass fixed bottom-[114px] left-1/2 -translate-x-1/2 z-[520] rounded-2xl px-2.5 py-2 flex flex-wrap items-center justify-center gap-2 max-w-[94vw] text-[11px] font-semibold">
    <div class="flex bg-slate-900 rounded-xl p-0.5 border border-slate-700">
      <button type="button" data-road-mode="centerline" class="road-mode-btn px-2 py-1 rounded-lg text-slate-300">Centerline</button>
      <button type="button" data-road-mode="edges" class="road-mode-btn px-2 py-1 rounded-lg text-slate-300">Edges</button>
      <button type="button" data-road-mode="both" class="road-mode-btn px-2 py-1 rounded-lg bg-sky-500 text-white">Both</button>
    </div>
    <label class="flex items-center gap-1.5 px-1 text-slate-200">
      <input id="subAutoJoinChk" type="checkbox" checked class="accent-emerald-500 w-3.5 h-3.5" />
      <span>Auto-Join</span>
    </label>
    <div class="flex items-center bg-slate-900 rounded-xl p-0.5 border border-slate-700">
      <button id="widthMinusBtn" type="button" class="px-2 py-1 text-slate-200">−1m</button>
      <span id="widthDisplay" class="px-2 text-amber-300 font-bold min-w-[38px] text-center">7m</span>
      <button id="widthPlusBtn" type="button" class="px-2 py-1 text-slate-200">+1m</button>
    </div>
    <div id="curveControls" class="hidden flex items-center gap-1.5">
      <label class="flex items-center gap-1 px-1 text-cyan-300">
        <input id="curveSmoothChk" type="checkbox" checked class="accent-cyan-400 w-3.5 h-3.5" />
        <span>Smooth</span>
      </label>
      <button id="curveUndoBtn" type="button" class="bg-slate-700 text-white px-2.5 py-1 rounded-xl">Undo Pt</button>
      <button id="curveFinishBtn" type="button" class="bg-emerald-600 text-white px-2.5 py-1 rounded-xl">Finish</button>
      <button id="curveCancelBtn" type="button" class="bg-rose-600 text-white px-2.5 py-1 rounded-xl">Cancel</button>
    </div>
  </div>

  <!-- Quick-Edit Floating Bar -->
  <div id="quickEditBar" class="hidden glass fixed bottom-[70px] left-1/2 -translate-x-1/2 z-[530] rounded-2xl px-2 py-1.5 flex items-center gap-1.5 text-[11px] font-semibold">
    <button id="qeMinusBtn" type="button" class="px-2.5 py-1 rounded-xl bg-slate-800 text-slate-200">−1m</button>
    <span id="qeSizeLabel" class="px-1.5 text-sky-300 hidden">7m</span>
    <button id="qePlusBtn" type="button" class="px-2.5 py-1 rounded-xl bg-slate-800 text-slate-200">+1m</button>
    <button id="qeJoinBtn" type="button" class="hidden px-2.5 py-1 rounded-xl bg-emerald-600 text-white">Join &amp; Intersect</button>
    <button id="qeDeleteBtn" type="button" class="px-2.5 py-1 rounded-xl bg-rose-600 text-white">Delete</button>
  </div>

  <!-- Bottom Dock -->
  <nav id="bottomDock" class="glass fixed bottom-3 left-1/2 -translate-x-1/2 z-[540] rounded-2xl p-1.5 flex items-center gap-1 max-w-[96vw] overflow-x-auto no-scrollbar text-[11px] font-semibold">
    <button type="button" data-tool="curve_draw" class="tool-btn px-3 py-2 rounded-xl bg-sky-500 text-white whitespace-nowrap">〰️ Curve Draw</button>
    <button type="button" data-tool="box" class="tool-btn px-3 py-2 rounded-xl text-slate-300 whitespace-nowrap">📐 3-Click Box</button>
    <button type="button" data-tool="edit" class="tool-btn px-3 py-2 rounded-xl text-slate-300 whitespace-nowrap">✏️ Edit Corners</button>
    <button type="button" data-tool="ai_trace" class="tool-btn px-3 py-2 rounded-xl text-slate-300 whitespace-nowrap">✨ AI Trace</button>
    <button type="button" data-tool="road" class="tool-btn px-3 py-2 rounded-xl text-slate-300 whitespace-nowrap">🛣️ Road</button>
  </nav>

  <!-- Status Toast -->
  <div id="statusToast" class="hidden glass fixed top-16 left-1/2 -translate-x-1/2 z-[800] rounded-full px-4 py-2 text-xs font-medium text-white flex items-center gap-2 pointer-events-none">
    <span id="statusDot" class="w-2 h-2 rounded-full bg-sky-400"></span>
    <span id="statusText">Ready</span>
  </div>

  <script>
  (function () {
    'use strict';

    const DEFAULT_CENTER = [17.38241, 78.4838];
    const DEFAULT_ZOOM = 18;
    const CURVE_SNAP_RADIUS_M = 18;
    const ROAD_SNAP_RADIUS_M = 28;
    const ROAD_ALIGN_ANGLE_DEG = 55;
    const OVERLAP_DEDUP_M = 7.5;
    const apiKey = ''; // Optional: add your Gemini API key to enable AI Trace & Road

    const state = {
      map: null,
      baseLayers: {},
      activeBase: 'hybrid',
      activeTool: 'curve_draw',
      roadMode: 'both',
      autoJoin: true,
      defaultRoadWidth: 7,
      curveSmooth: true,
      features: [],
      junctionNodes: [],
      selectedId: null,
      featureLayerGroup: null,
      junctionLayerGroup: null,
      editLayerGroup: null,
      previewLayerGroup: null,
      curvePoints: [],
      boxPoints: [],
      nextId: 1
    };

    function showError(msg) {
      const b = document.getElementById('errorBanner');
      const t = document.getElementById('errorBannerText');
      if (b && t) {
        t.textContent = String(msg || 'Unknown error');
        b.classList.remove('hidden');
      }
      console.error('[SatTrace]', msg);
    }

    window.addEventListener('error', (e) => showError(e.message || 'Script error'));
    window.addEventListener('unhandledrejection', (e) => showError(e.reason?.message || String(e.reason)));

    let toastTimer = null;
    function showToast(msg, color = 'sky', duration = 2600) {
      const el = document.getElementById('statusToast');
      const txt = document.getElementById('statusText');
      const dot = document.getElementById('statusDot');
      if (!el || !txt || !dot) return;
      txt.textContent = msg;
      dot.className = 'w-2 h-2 rounded-full ' + (
        color === 'emerald' ? 'bg-emerald-400' :
        color === 'amber' ? 'bg-amber-400' :
        color === 'rose' ? 'bg-rose-400' : 'bg-sky-400'
      );
      el.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      if (duration > 0) toastTimer = setTimeout(() => el.classList.add('hidden'), duration);
    }

    function isFiniteNum(v) { return typeof v === 'number' && Number.isFinite(v); }
    function isValidLatLng(p) {
      return Array.isArray(p) && p.length >= 2 && isFiniteNum(p[0]) && isFiniteNum(p[1]) &&
        p[0] >= -90 && p[0] <= 90 && p[1] >= -180 && p[1] <= 180;
    }
    function sanitizeLL(arr) { return Array.isArray(arr) ? arr.filter(isValidLatLng).map(p => [Number(p[0]), Number(p[1])]) : []; }
    function llToLngLat(arr) { return sanitizeLL(arr).map(p => [p[1], p[0]]); }
    function lngLatToLL(arr) {
      if (!Array.isArray(arr)) return [];
      const out = [];
      for (const c of arr) {
        if (Array.isArray(c) && c.length >= 2 && isFiniteNum(c[0]) && isFiniteNum(c[1])) out.push([c[1], c[0]]);
      }
      return out;
    }

    function safeDistM(a, b) {
      if (!isValidLatLng(a) || !isValidLatLng(b) || !window.turf) return Infinity;
      try { return turf.distance(turf.point([a[1], a[0]]), turf.point([b[1], b[0]]), { units: 'meters' }); } catch (_) { return Infinity; }
    }
    function safeBearing(a, b) {
      if (!isValidLatLng(a) || !isValidLatLng(b) || !window.turf) return 0;
      if (Math.abs(a[0] - b[0]) < 1e-10 && Math.abs(a[1] - b[1]) < 1e-10) return 0;
      try { return turf.bearing(turf.point([a[1], a[0]]), turf.point([b[1], b[0]])); } catch (_) { return 0; }
    }
    function angleDiff(a, b) { return Math.abs(((a - b + 540) % 360) - 180); }

    function dedupePts(pts, minM = 0.5) {
      const clean = sanitizeLL(pts);
      if (clean.length < 2) return clean;
      const out = [clean[0]];
      for (let i = 1; i < clean.length; i++) {
        if (safeDistM(out[out.length - 1], clean[i]) >= minM) out.push(clean[i]);
      }
      return out;
    }

    function chaikinSmooth(pts, iterations = 2, lockDeg = 35) {
      let cur = dedupePts(pts, 0.5);
      if (cur.length < 3) return cur;
      for (let it = 0; it < iterations; it++) {
        const next = [cur[0]];
        for (let i = 0; i < cur.length - 1; i++) {
          const p0 = cur[i], p1 = cur[i + 1];
          const lock0 = i > 0 && angleDiff(safeBearing(cur[i - 1], p0), safeBearing(p0, p1)) > lockDeg;
          const lock1 = i + 2 < cur.length && angleDiff(safeBearing(p0, p1), safeBearing(p1, cur[i + 2])) > lockDeg;
          next.push(lock0 ? p0 : [0.75 * p0[0] + 0.25 * p1[0], 0.75 * p0[1] + 0.25 * p1[1]]);
          if (!lock1) next.push([0.25 * p0[0] + 0.75 * p1[0], 0.25 * p0[1] + 0.75 * p1[1]]);
        }
        next.push(cur[cur.length - 1]);
        cur = dedupePts(next, 0.4);
      }
      return cur;
    }

    function parallelEdges(pts, widthM) {
      const clean = dedupePts(pts, 0.5);
      if (clean.length < 2 || !window.turf) return { left: [], right: [] };
      const half = Math.max(1.5, Math.min(20, (isFiniteNum(widthM) ? widthM : 7) / 2));
      try {
        const line = turf.lineString(llToLngLat(clean));
        return {
          left: lngLatToLL(turf.lineOffset(line, half, { units: 'meters' })?.geometry?.coordinates || []),
          right: lngLatToLL(turf.lineOffset(line, -half, { units: 'meters' })?.geometry?.coordinates || [])
        };
      } catch (_) { return { left: [], right: [] }; }
    }

    function lengthM(pts) {
      if (!window.turf || pts.length < 2) return 0;
      try { return turf.length(turf.lineString(llToLngLat(pts)), { units: 'meters' }) || 0; } catch (_) { return 0; }
    }
    function areaM2(pts) {
      if (!window.turf || pts.length < 3) return 0;
      try {
        const r = llToLngLat(pts);
        r.push([r[0][0], r[0][1]]);
        return turf.area(turf.polygon([r])) || 0;
      } catch (_) { return 0; }
    }

    function formatLen(m) { return m >= 1000 ? `${(m / 1000).toFixed(2)} km` : `${Math.round(m)} m`; }
    function formatArea(a) { return a >= 10000 ? `${(a / 10000).toFixed(2)} ha` : `${Math.round(a)} m²`; }

    function snapToRoads(pt, radiusM = CURVE_SNAP_RADIUS_M) {
      if (!isValidLatLng(pt) || !window.turf) return pt;
      let bestPt = pt, bestDist = radiusM;
      for (const jn of state.junctionNodes) {
        const d = safeDistM(pt, jn);
        if (d < bestDist) { bestDist = d; bestPt = [jn[0], jn[1]]; }
      }
      for (const f of state.features) {
        if (f.kind !== 'road' || !f.visible || f.latlngs.length < 2) continue;
        try {
          const np = turf.nearestPointOnLine(turf.lineString(llToLngLat(f.latlngs)), turf.point([pt[1], pt[0]]), { units: 'meters' });
          const d = np?.properties?.dist, sc = np?.geometry?.coordinates;
          if (isFiniteNum(d) && d < bestDist && Array.isArray(sc)) {
            bestDist = d; bestPt = [sc[1], sc[0]];
          }
        } catch (_) {}
      }
      return bestPt;
    }

    function insertVertex(pts, pt) {
      if (!window.turf || pts.length < 2 || !isValidLatLng(pt)) return pts;
      for (const p of pts) if (safeDistM(p, pt) <= 1.0) return pts;
      try {
        const np = turf.nearestPointOnLine(turf.lineString(llToLngLat(pts)), turf.point([pt[1], pt[0]]), { units: 'meters' });
        const idx = np?.properties?.index;
        if (isFiniteNum(idx) && idx >= 0 && idx < pts.length - 1) {
          const out = pts.slice();
          out.splice(idx + 1, 0, [pt[0], pt[1]]);
          return out;
        }
      } catch (_) {}
      return pts;
    }

    function joinAndIntersect(silent = false) {
      if (!window.turf) return;
      const roads = state.features.filter(f => f.kind === 'road' && f.latlngs.length >= 2);
      if (roads.length === 0) { state.junctionNodes = []; renderAll(); return; }

      const junctions = [];
      const addJn = (pt) => {
        if (!isValidLatLng(pt)) return;
        for (const e of junctions) if (safeDistM(e, pt) < 2.0) 
