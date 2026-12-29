<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>SatTrace — Hybrid Satellite &amp; AI Feature Extractor</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Leaflet.js -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <!-- Turf.js -->
  <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6/turf.min.js"></script>

  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #0b1120;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    #map {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 1;
      background: #0f172a;
    }

    /* Prevent Tailwind preflight from breaking Leaflet tiles */
    .leaflet-container img,
    .leaflet-tile-pane img {
      max-width: none !important;
      max-height: none !important;
    }

    .glass {
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(148, 163, 184, 0.24);
      box-shadow: 0 10px 28px -6px rgba(0, 0, 0, 0.55);
    }

    .leaflet-control-zoom {
      border: none !important;
      margin-right: 12px !important;
      margin-bottom: 112px !important;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.45) !important;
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
    .leaflet-control-zoom a:hover {
      background: rgba(30, 41, 59, 0.98) !important;
    }

    .leaflet-control-attribution {
      background: rgba(15, 23, 42, 0.72) !important;
      color: #94a3b8 !important;
      font-size: 10px !important;
      border-top-left-radius: 8px;
      padding: 2px 6px !important;
    }
    .leaflet-control-attribution a {
      color: #38bdf8 !important;
    }

    .custom-scroll::-webkit-scrollbar { width: 5px; }
    .custom-scroll::-webkit-scrollbar-track { background: transparent; }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.35);
      border-radius: 9999px;
    }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .vertex-handle {
      width: 14px;
      height: 14px;
      background: #ffffff;
      border: 2.5px solid #0284c7;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.6);
      cursor: grab;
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
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.5);
      cursor: pointer;
    }
  </style>
</head>
<body class="text-slate-100">

  <!-- Error Banner -->
  <div id="errorBanner" class="hidden fixed top-0 left-0 right-0 z-[2000] bg-red-600/95 text-white px-4 py-2.5 text-xs sm:text-sm font-medium flex items-center justify-between shadow-lg">
    <span id="errorBannerText" class="pr-3 break-words">An unexpected error occurred.</span>
    <button id="errorBannerClose" class="bg-red-800/80 hover:bg-red-900 rounded-lg px-2.5 py-1 text-xs font-semibold shrink-0">Dismiss</button>
  </div>

  <!-- Full-viewport Map -->
  <div id="map"></div>

  <!-- Top Left: Drawer Toggle -->
  <button id="drawerToggleBtn" class="glass fixed top-3 left-3 z-[500] rounded-2xl px-3.5 py-2.5 text-xs sm:text-sm font-semibold text-slate-100 flex items-center gap-2 active:scale-95 transition">
    <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
    </svg>
    <span>Tools &amp; Features</span>
    <span id="featureCountBadge" class="bg-sky-500 text-white text-[11px] font-bold px-1.5 py-0.5 rounded-full min-w-[20px] text-center">0</span>
  </button>

  <!-- Top Right: Base Layer Switcher -->
  <div id="baseSwitcher" class="glass fixed top-3 right-3 z-[500] rounded-2xl p-1 flex items-center gap-0.5 text-[11px] sm:text-xs font-semibold">
    <button data-base="hybrid" class="base-btn px-2.5 sm:px-3 py-1.5 rounded-xl bg-sky-500 text-white transition">Hybrid</button>
    <button data-base="satellite" class="base-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-slate-300 hover:text-white transition">Satellite</button>
    <button data-base="street" class="base-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-slate-300 hover:text-white transition">Street</button>
  </div>

  <!-- Collapsible Drawer -->
  <aside id="drawer" class="glass fixed top-0 left-0 bottom-0 w-[86vw] max-w-[340px] z-[900] -translate-x-full transition-transform duration-200 ease-out flex flex-col">
    <div class="p-4 border-b border-slate-700/60 flex items-center justify-between">
      <div>
        <h1 class="text-base font-bold text-white tracking-tight">SatTrace</h1>
        <p class="text-[11px] text-slate-400">Hybrid Satellite &amp; AI Feature Extractor</p>
      </div>
      <button id="drawerCloseBtn" class="p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-slate-300 transition" aria-label="Close drawer">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Search -->
    <div class="p-3 border-b border-slate-700/60">
      <form id="searchForm" class="flex gap-1.5">
        <input id="searchInput" type="text" placeholder="Search place or lat, lng..." class="flex-1 bg-slate-900/90 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white placeholder-slate-400 focus:outline-none focus:border-sky-500" />
        <button type="submit" class="bg-sky-500 hover:bg-sky-400 text-white rounded-xl px-3 py-2 text-xs font-semibold transition shrink-0">Go</button>
      </form>
      <div id="searchResults" class="hidden mt-2 max-h-40 overflow-y-auto custom-scroll space-y-1"></div>
    </div>

    <!-- Road Quick Settings -->
    <div class="p-3 border-b border-slate-700/60 space-y-2.5 text-xs">
      <div class="flex items-center justify-between">
        <span class="font-semibold text-slate-300">Road Display</span>
        <div class="flex bg-slate-900/90 rounded-lg p-0.5 border border-slate-700/70">
          <button data-road-mode="centerline" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold transition">Center</button>
          <button data-road-mode="edges" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold transition">Edges</button>
          <button data-road-mode="both" class="road-mode-btn px-2 py-1 rounded-md text-[10px] font-semibold bg-sky-500 text-white transition">Both</button>
        </div>
      </div>
      <div class="flex items-center justify-between">
        <label class="flex items-center gap-2 cursor-pointer text-slate-300">
          <input id="drawerAutoJoinChk" type="checkbox" checked class="accent-sky-500 w-3.5 h-3.5 rounded" />
          <span>Auto-Join &amp; Intersect</span>
        </label>
        <button id="drawerJoinBtn" class="bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg px-2.5 py-1 text-[11px] font-semibold transition">Join &amp; Intersect</button>
      </div>
    </div>

    <!-- Feature Manager -->
    <div class="flex-1 overflow-y-auto custom-scroll p-3 space-y-2">
      <div class="flex items-center justify-between mb-1">
        <span class="text-xs font-semibold text-slate-300">Extracted Features</span>
        <button id="clearAllBtn" class="text-[11px] font-semibold text-rose-400 hover:text-rose-300 transition">Clear All</button>
      </div>
      <div id="featureList" class="space-y-2">
        <div class="text-center text-xs text-slate-500 py-8">No features yet.<br />Tap on the map to trace a building or road.</div>
      </div>
    </div>

    <!-- Exports -->
    <div class="p-3 border-t border-slate-700/60">
      <div class="grid grid-cols-3 gap-1.5">
        <button id="exportGeoJsonBtn" class="bg-sky-600 hover:bg-sky-500 text-white rounded-xl py-2 text-[11px] font-semibold transition">GeoJSON</button>
        <button id="exportKmlBtn" class="bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl py-2 text-[11px] font-semibold transition">KML</button>
        <button id="copyJsonBtn" class="bg-slate-700 hover:bg-slate-600 text-white rounded-xl py-2 text-[11px] font-semibold transition">Copy JSON</button>
      </div>
    </div>
  </aside>

  <!-- Road / Curve Sub-Bar -->
  <div id="roadSubBar" class="hidden glass fixed bottom-[114px] left-1/2 -translate-x-1/2 z-[520] rounded-2xl px-2.5 py-2 flex flex-wrap items-center justify-center gap-2 max-w-[94vw] text-[11px] font-semibold">
    <div class="flex bg-slate-900/90 rounded-xl p-0.5 border border-slate-700/70">
      <button data-road-mode="centerline" class="road-mode-btn px-2 py-1 rounded-lg transition">Centerline</button>
      <button data-road-mode="edges" class="road-mode-btn px-2 py-1 rounded-lg transition">Edges</button>
      <button data-road-mode="both" class="road-mode-btn px-2 py-1 rounded-lg bg-sky-500 text-white transition">Both</button>
    </div>

    <label class="flex items-center gap-1.5 px-1.5 text-slate-200 cursor-pointer">
      <input id="subAutoJoinChk" type="checkbox" checked class="accent-emerald-500 w-3.5 h-3.5 rounded" />
      <span>Auto-Join</span>
    </label>

    <div class="flex items-center bg-slate-900/90 rounded-xl p-0.5 border border-slate-700/70">
      <button id="widthMinusBtn" class="px-2 py-1 text-slate-200 hover:text-white active:scale-95">−1m</button>
      <span id="widthDisplay" class="px-2 text-amber-300 font-bold min-w-[38px] text-center">7m</span>
      <button id="widthPlusBtn" class="px-2 py-1 text-slate-200 hover:text-white active:scale-95">+1m</button>
    </div>

    <div id="curveControls" class="hidden flex items-center gap-1.5">
      <label class="flex items-center gap-1 px-1.5 text-cyan-300 cursor-pointer">
        <input id="curveSmoothChk" type="checkbox" checked class="accent-cyan-400 w-3.5 h-3.5 rounded" />
        <span>Smooth</span>
      </label>
      <button id="curveUndoBtn" class="bg-slate-700 hover:bg-slate-600 text-white px-2.5 py-1 rounded-xl transition">Undo Pt</button>
      <button id="curveFinishBtn" class="bg-emerald-600 hover:bg-emerald-500 text-white px-2.5 py-1 rounded-xl transition">Finish</button>
      <button id="curveCancelBtn" class="bg-rose-600 hover:bg-rose-500 text-white px-2.5 py-1 rounded-xl transition">Cancel</button>
    </div>
  </div>

  <!-- Floating Quick-Edit Bar -->
  <div id="quickEditBar" class="hidden glass fixed bottom-[70px] left-1/2 -translate-x-1/2 z-[530] rounded-2xl px-2 py-1.5 flex items-center gap-1.5 text-[11px] font-semibold">
    <button id="qeMinusBtn" class="px-2.5 py-1 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-200 transition">−1m</button>
    <span id="qeSizeLabel" class="px-1.5 text-sky-300 hidden">7m</span>
    <button id="qePlusBtn" class="px-2.5 py-1 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-200 transition">+1m</button>
    <button id="qeJoinBtn" class="hidden px-2.5 py-1 rounded-xl bg-emerald-600/90 hover:bg-emerald-500 text-white transition">Join &amp; Intersect</button>
    <button id="qeDeleteBtn" class="px-2.5 py-1 rounded-xl bg-rose-600/90 hover:bg-rose-500 text-white transition">Delete</button>
  </div>

  <!-- Bottom Dock -->
  <nav id="bottomDock" class="glass fixed bottom-3 left-1/2 -translate-x-1/2 z-[540] rounded-2xl p-1.5 flex items-center gap-1 max-w-[96vw] overflow-x-auto no-scrollbar text-[11px] sm:text-xs font-semibold">
    <button data-tool="ai_trace" class="tool-btn px-3 py-2 rounded-xl bg-sky-500 text-white whitespace-nowrap transition active:scale-95">✨ AI Trace</button>
    <button data-tool="road" class="tool-btn px-3 py-2 rounded-xl text-slate-300 hover:text-white whitespace-nowrap transition active:scale-95">🛣️ Road</button>
    <button data-tool="curve_draw" class="tool-btn px-3 py-2 rounded-xl text-slate-300 hover:text-white whitespace-nowrap transition active:scale-95">〰️ Curve Draw</button>
    <button data-tool="box" class="tool-btn px-3 py-2 rounded-xl text-slate-300 hover:text-white whitespace-nowrap transition active:scale-95">📐 3-Click Box</button>
    <button data-tool="edit" class="tool-btn px-3 py-2 rounded-xl text-slate-300 hover:text-white whitespace-nowrap transition active:scale-95">✏️ Edit Corners</button>
  </nav>

  <!-- Live Coordinate Pill -->
  <div id="coordPill" class="glass fixed bottom-2 left-2 z-[450] rounded-xl px-2.5 py-1 text-[10px] font-mono text-slate-300 hidden sm:block pointer-events-none">
    17.38241, 78.48380 | Z 18
  </div>

  <!-- Status Toast -->
  <div id="statusToast" class="hidden glass fixed top-16 left-1/2 -translate-x-1/2 z-[800] rounded-full px-4 py-2 text-xs font-medium text-white flex items-center gap-2 pointer-events-none shadow-xl">
    <span id="statusDot" class="w-2 h-2 rounded-full bg-sky-400"></span>
    <span id="statusText">Ready</span>
  </div>

  <script>
  (function () {
    'use strict';

    const DEFAULT_CENTER = [17.38241, 78.4838];
    const DEFAULT_ZOOM = 18;
    const TILE_SIZE = 256;
    const AI_CROP_SIZE = 512;
    const ROAD_SNAP_RADIUS_M = 28;
    const ROAD_ALIGN_ANGLE_DEG = 55;
    const CURVE_SNAP_RADIUS_M = 18;
    const OVERLAP_DEDUP_M = 7.5;
    const GEMINI_MODEL = 'gemini-3-flash-preview';
    const apiKey = '';

    function isFiniteNum(v) {
      return typeof v === 'number' && Number.isFinite(v);
    }

    function isValidLatLngPair(p) {
      return Array.isArray(p) && p.length >= 2 && isFiniteNum(p[0]) && isFiniteNum(p[1]) &&
        p[0] >= -90 && p[0] <= 90 && p[1] >= -180 && p[1] <= 180;
    }

    function sanitizeLatLngArray(arr) {
      if (!Array.isArray(arr)) return [];
      const out = [];
      for (let i = 0; i < arr.length; i++) {
        const p = arr[i];
        if (isValidLatLngPair(p)) out.push([Number(p[0]), Number(p[1])]);
      }
      return out;
    }

    function sanitizeLngLatCoords(arr) {
      if (!Array.isArray(arr)) return [];
      const out = [];
      for (let i = 0; i < arr.length; i++) {
        const c = arr[i];
        if (Array.isArray(c) && c.length >= 2 && isFiniteNum(c[0]) && isFiniteNum(c[1]) &&
          c[1] >= -90 && c[1] <= 90 && c[0] >= -180 && c[0] <= 180) {
          out.push([Number(c[0]), Number(c[1])]);
        }
      }
      return out;
    }

    function latLngsToLngLat(latlngs) {
      return sanitizeLatLngArray(latlngs).map(p => [p[1], p[0]]);
    }

    function lngLatToLatLngs(coords) {
      return sanitizeLngLatCoords(coords).map(c => [c[1], c[0]]);
    }

    function safeDistanceM(a, b) {
      if (!isValidLatLngPair(a) || !isValidLatLngPair(b)) return Infinity;
      try {
        const d = turf.distance(turf.point([a[1], a[0]]), turf.point([b[1], b[0]]), { units: 'meters' });
        return isFiniteNum(d) ? d : Infinity;
      } catch (e) {
        return Infinity;
      }
    }

    function safeBearing(a, b) {
      if (!isValidLatLngPair(a) || !isValidLatLngPair(b)) return 0;
      if (Math.abs(a[0] - b[0]) < 1e-10 && Math.abs(a[1] - b[1]) < 1e-10) return 0;
      try {
        const br = turf.bearing(turf.point([a[1], a[0]]), turf.point([b[1], b[0]]));
        return isFiniteNum(br) ? br : 0;
      } catch (e) {
        return 0;
      }
    }

    function angleDiffDeg(a, b) {
      return Math.abs(((a - b + 540) % 360) - 180);
    }

    function dedupeConsecutiveLatLngs(pts, minMeters = 0.4) {
      const clean = sanitizeLatLngArray(pts);
      if (clean.length < 2) return clean;
      const out = [clean[0]];
      for (let i = 1; i < clean.length; i++) {
        if (safeDistanceM(out[out.length - 1], clean[i]) >= minMeters) {
          out.push(clean[i]);
        }
      }
      return out;
    }

    function latLngToWorldPixel(lat, lng, zoom) {
      const scale = TILE_SIZE * Math.pow(2, zoom);
      const clampedLat = Math.max(-85.05112878, Math.min(85.05112878, lat));
      const sinLat = Math.sin((clampedLat * Math.PI) / 180);
      const x = ((lng + 180) / 360) * scale;
      const y = (0.5 - Math.log((1 + sinLat) / (1 - sinLat)) / (4 * Math.PI)) * scale;
      return { x: isFiniteNum(x) ? x : 0, y: isFiniteNum(y) ? y : 0 };
    }

    function worldPixelToLatLng(x, y, zoom) {
      const scale = TILE_SIZE * Math.pow(2, zoom);
      if (!isFiniteNum(x) || !isFiniteNum(y) || scale <= 0) return [DEFAULT_CENTER[0], DEFAULT_CENTER[1]];
      const lng = (x / scale) * 360 - 180;
      const n = Math.PI - (2 * Math.PI * y) / scale;
      const lat = (180 / Math.PI) * Math.atan(0.5 * (Math.exp(n) - Math.exp(-n)));
      if (!isFiniteNum(lat) || !isFiniteNum(lng)) return [DEFAULT_CENTER[0], DEFAULT_CENTER[1]];
      return [Math.max(-85.05, Math.min(85.05, lat)), Math.max(-180, Math.min(180, lng))];
    }

    const state = {
      map: null,
      baseLayers: {},
      activeBase: 'hybrid',
      activeTool: 'ai_trace',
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
      tileCache: new Map(),
      busy: false,
      nextId: 1
    };

    function showError(msg) {
      const banner = document.getElementById('errorBanner');
      const text = document.getElementById('errorBannerText');
      if (banner && text) {
        text.textContent = String(msg || 'An unexpected error occurred.');
        banner.classList.remove('hidden');
      }
      console.error('[SatTrace]', msg);
    }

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
      if (duration > 0) {
        toastTimer = setTimeout(() => el.classList.add('hidden'), duration);
      }
    }

    function tileUrlFor(provider, z, x, y) {
      if (provider === 'esri') {
        return `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/${z}/${y}/${x}`;
      }
      if (provider === 'esricb') {
        return `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/
