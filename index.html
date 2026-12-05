<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Notes</title>
<style>
  :root {
    --bg: #0f172a;
    --header: #1e293b;
    --node-bg: #182236;
    --node-header: #21304a;
    --accent: #38bdf8;
    --accent-dim: rgba(56, 189, 248, 0.55);
    --text: #e2e8f0;
    --text-dim: #94a3b8;
    --done-bg: #0b2e1b; 
    --done-header: #0f4024;
    --border: rgba(255,255,255,0.07);
    --selected-border: #38bdf8;
    --code-bg: #0d1117;
    --node-width: 260px;
    --grid-size: 24px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    height: 100%;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: var(--text);
    background-color: var(--bg);
    overflow: hidden;
  }

  /* Фоновая сетка */
  #bg-grid {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
    background-image:
      linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: var(--grid-size) var(--grid-size);
    transform-origin: 0 0;
    /* Огромный размер, чтобы не было видно краев */
    width: 50000px;
    height: 50000px;
    left: -25000px;
    top: -25000px;
  }

  /* Шапка сайта */
  header {
    position: fixed;
    top: 0; left: 0; right: 0;
    height: 52px;
    background: var(--header);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    padding: 0 18px;
    gap: 12px;
    z-index: 1000;
  }

  .logo {
    font-weight: 600;
    font-size: 17px;
    letter-spacing: 0.3px;
    margin-right: 4px;
  }

  .add-wrap { position: relative; }

  .icon-btn {
    width: 34px; height: 34px;
    border-radius: 8px;
    border: none;
    background: transparent;
    color: var(--text);
    font-size: 22px;
    line-height: 1;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: background 0.15s;
  }
  .icon-btn:hover { background: rgba(255,255,255,0.08); }

  .spacer { flex: 1; }

  #settings-header { cursor: pointer; }

  /* Выпадающее меню создания */
  .dropdown {
    position: absolute;
    top: 42px; left: 0;
    background: var(--node-header);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 6px;
    min-width: 200px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.45);
    display: none;
    z-index: 1001;
    max-height: 80vh;
    overflow-y: auto;
  }
  .dropdown.open { display: block; }
  .dropdown button {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    text-align: left;
    padding: 9px 12px;
    background: transparent;
    border: none;
    color: var(--text);
    font-size: 14px;
    border-radius: 7px;
    cursor: pointer;
  }
  .dropdown button:hover { background: rgba(56,189,248,0.15); }

  /* Сцена */
  #canvas {
    position: fixed;
    inset: 52px 0 0 0;
    overflow: hidden;
    z-index: 1;
    cursor: grab;
  }
  #canvas.panning { cursor: grabbing; }

  #world {
    position: absolute;
    top: 0; left: 0;
    width: 100%;
    height: 100%;
    transform-origin: 0 0;
    pointer-events: none;
  }

  #edges {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    overflow: visible;
  }

  #edges path {
    fill: none;
    stroke: var(--accent-dim);
    stroke-width: 2;
  }

  /* Ноды */
  .node {
    position: absolute;
    width: var(--node-width);
    background: var(--node-bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    box-shadow: 0 6px 22px rgba(0,0,0,0.35);
    display: flex;
    flex-direction: column;
    user-select: none;
    transition: background 0.2s, border-color 0.2s, box-shadow 0.2s, width 0.2s;
    pointer-events: auto;
    min-height: 60px;
  }

  .node.selected {
    border-color: var(--selected-border);
    box-shadow: 0 0 0 2px var(--selected-border), 0 6px 22px rgba(0,0,0,0.5);
  }

  .node.done {
    background: var(--done-bg);
    border-color: rgba(34,197,94,0.25);
  }
  .node.done .node-header { background: var(--done-header); }

  .node.dragging { box-shadow: 0 14px 40px rgba(0,0,0,0.6); }

  .node-header {
    background: var(--node-header);
    border-radius: 12px 12px 0 0;
    padding: 10px 12px;
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: grab;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }
  .node-header:active { cursor: grabbing; }

  .node-title-input {
    flex: 1;
    min-width: 0;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text);
    font-size: 14px;
    font-weight: 600;
    padding: 0 2px;
    border-radius: 5px;
  }
  .node-title-input:focus { background: rgba(0,0,0,0.25); }
  .node-title-input::placeholder { color: var(--text-dim); font-weight: 500; }

  .node-header .icon-btn {
    width: 24px; height: 24px;
    font-size: 16px;
    border-radius: 6px;
    flex-shrink: 0;
  }
  
  .node-header .icon-btn.done-btn {
    color: var(--text-dim);
  }
  .node-header .icon-btn.done-btn.checked {
    color: #4ade80;
    background: rgba(74, 222, 128, 0.15);
  }

  .node-body { 
    padding: 10px 12px 12px; 
    overflow: hidden; 
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .node-desc {
    width: 100%;
    flex: 1;
    min-height: 50px;
    resize: none;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text-dim);
    font-size: 13px;
    line-height: 1.45;
    font-family: inherit;
  }
  .node-desc::placeholder { color: rgba(148,163,184,0.5); }

  /* Код и Комментарии */
  .node-code textarea {
    background: var(--code-bg);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 6px;
    padding: 8px;
    font-family: 'Courier New', Courier, monospace;
    font-size: 13px;
    color: #a5d6ff;
  }
  .node-comment .node-desc { color: var(--text); }

  /* Изображения */
  .node-image .node-body {
    padding: 0;
    overflow: hidden;
    border-radius: 0 0 12px 12px;
    position: relative;
  }
  .node-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    pointer-events: none;
  }
  .node-image .img-placeholder {
    width: 100%;
    height: 100%;
    min-height: 150px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-dim);
    font-size: 13px;
    cursor: pointer;
    background: rgba(0,0,0,0.2);
  }

  /* Задачи */
  .tasks { display: flex; flex-direction: column; gap: 7px; }
  .task { display: flex; align-items: flex-start; gap: 8px; }

  .task-del {
    flex-shrink: 0;
    width: 16px; height: 16px;
    margin-top: 1px;
    background: transparent;
    border: none;
    color: var(--text-dim);
    font-size: 16px;
    line-height: 1;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    opacity: 0.4;
    transition: opacity 0.15s, color 0.15s;
  }
  .task:hover .task-del { opacity: 1; }
  .task-del:hover { color: #ef4444; }

  .task-check {
    flex-shrink: 0;
    width: 16px; height: 16px;
    margin-top: 1px;
    border-radius: 50%;
    border: 1.5px solid var(--accent);
    background: transparent;
    cursor: pointer;
    transition: background 0.15s;
  }
  .task-check.checked { background: var(--accent); }

  .task-text {
    flex: 1;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text);
    font-size: 13px;
    line-height: 1.4;
    font-family: inherit;
    padding: 0;
    resize: none;
    overflow: hidden;
    min-height: 18px;
  }
  .task-text.done { text-decoration: line-through; color: var(--text-dim); }

  /* Прогресс */
  .progress-bar {
    width: 100%;
    height: 10px;
    background: rgba(0,0,0,0.3);
    border-radius: 5px;
    overflow: hidden;
    margin: 10px 0;
    border: 1px solid var(--border);
  }
  .progress-fill {
    height: 100%;
    background: var(--accent);
    width: 0%;
    transition: width 0.3s, background 0.3s;
  }
  .progress-fill.complete { background: #4ade80; }
  .progress-text {
    text-align: right;
    font-size: 12px;
    color: var(--text-dim);
    margin-bottom: 8px;
  }
  .progress-connect-btn {
    width: 100%;
    padding: 8px;
    background: rgba(255,255,255,0.05);
    border: 1px solid var(--border);
    border-radius: 6px;
    color: var(--text);
    font-size: 13px;
    cursor: pointer;
  }
  .progress-connect-btn:hover { background: rgba(56,189,248,0.15); }

  /* Ссылки */
  .link-input-wrap { display: flex; gap: 6px; align-items: center; }
  .link-input {
    flex: 1;
    background: var(--code-bg);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 6px;
    padding: 8px;
    color: var(--text);
    font-size: 13px;
    outline: none;
  }
  .link-input:focus { border-color: var(--accent); }
  .link-go-btn {
    background: rgba(56,189,248,0.1);
    border: 1px solid var(--border);
    color: var(--accent);
    border-radius: 6px;
    width: 32px; height: 32px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    font-size: 16px;
    flex-shrink: 0;
  }
  .link-go-btn:hover { background: rgba(56,189,248,0.25); }
  .link-toggle-btn {
    background: transparent;
    border: none;
    color: var(--text-dim);
    cursor: pointer;
    font-size: 16px;
    padding: 4px;
    transform: rotate(0deg);
    transition: transform 0.2s;
    flex-shrink: 0;
  }
  .link-toggle-btn.collapsed { transform: rotate(-90deg); }
  
  .link-preview {
    margin-top: 10px;
    border-radius: 8px;
    overflow: hidden;
    background: rgba(0,0,0,0.2);
    border: 1px solid var(--border);
    display: none;
    cursor: pointer;
  }
  .link-preview.open { display: block; }
  .link-preview:hover { border-color: var(--accent); }
  .link-preview img { width: 100%; height: auto; display: block; }
  .link-preview-info { padding: 8px; }
  .link-preview-title { font-size: 13px; font-weight: 600; color: var(--text); margin-bottom: 4px; }
  .link-preview-desc { font-size: 11px; color: var(--text-dim); }

  /* Таблица */
  .node-table .node-body { padding: 0; overflow: hidden; display: flex; flex-direction: column; }
  .table-wrap { flex: 1; overflow: hidden; position: relative; }
  .node-table table {
    width: 100%;
    height: 100%;
    border-collapse: collapse;
    font-size: 12px;
    table-layout: fixed;
  }
  .node-table td {
    border: 1px solid var(--border);
    padding: 0;
    position: relative;
  }
  .node-table input {
    width: 100%;
    height: 100%;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text);
    padding: 6px;
    font-family: inherit;
  }
  .node-table input:focus { background: rgba(0,0,0,0.2); }
  
  .table-actions {
    display: flex;
    gap: 8px;
    margin-top: 8px;
    flex-shrink: 0;
  }
  .table-actions button {
    flex: 1;
    background: rgba(255,255,255,0.05);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 4px;
    color: var(--text);
    font-size: 11px;
    cursor: pointer;
  }
  .table-actions button:hover { background: rgba(56,189,248,0.15); }

  /* Ресайз столбцов/строк таблицы */
  .col-resizer {
    position: absolute;
    top: 0; right: -3px;
    width: 6px; height: 100%;
    cursor: col-resize;
    z-index: 5;
  }
  .row-resizer {
    position: absolute;
    bottom: -3px; left: 0;
    width: 100%; height: 6px;
    cursor: row-resize;
    z-index: 5;
  }

  /* Уголок ресайза для всех нодов */
  .resizer {
    position: absolute;
    right: 2px; bottom: 2px;
    width: 14px; height: 14px;
    cursor: nwse-resize;
    background: linear-gradient(135deg, transparent 50%, var(--accent-dim) 50%);
    border-radius: 0 0 10px 0;
    z-index: 10;
  }

  /* Контекстное меню */
  .context-menu {
    position: absolute;
    background: var(--node-header);
    border: 1px solid var(--border);
    border-radius: 9px;
    padding: 5px;
    min-width: 160px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    display: none;
    z-index: 2000;
    pointer-events: auto;
    max-height: 300px;
    overflow-y: auto;
  }
  .context-menu.open { display: block; }
  .context-menu button {
    display: block;
    width: 100%;
    text-align: left;
    padding: 8px 10px;
    background: transparent;
    border: none;
    color: var(--text);
    font-size: 13px;
    border-radius: 6px;
    cursor: pointer;
  }
  .context-menu button:hover { background: rgba(56,189,248,0.15); }
  .context-menu button.danger:hover { background: rgba(239,68,68,0.25); }
  .context-menu .menu-label {
    padding: 4px 10px;
    font-size: 11px;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  /* Настройки */
  .settings-panel {
    position: fixed;
    top: 60px; right: 18px;
    background: var(--node-header);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    width: 240px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    z-index: 1001;
    display: none;
    flex-direction: column;
    gap: 12px;
  }
  .settings-panel.open { display: flex; }
  
  .settings-title { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 4px; }

  .settings-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

  .settings-grid button {
    background: var(--node-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    height: 40px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.15s;
    color: var(--text);
    font-size: 13px;
  }
  .settings-grid button:hover { background: rgba(56,189,248,0.1); }
  .settings-grid button.active {
    border-color: var(--accent);
    background: rgba(56,189,248,0.15);
    box-shadow: 0 0 0 1px var(--accent);
  }

  .style-icon { width: 30px; height: 4px; background: var(--accent-dim); border-radius: 2px; }
  .style-icon.dashed { background: repeating-linear-gradient(90deg, var(--accent-dim) 0 6px, transparent 6px 10px); }
  .style-icon.dashdot { background: repeating-linear-gradient(90deg, var(--accent-dim) 0 6px, transparent 6px 8px, var(--accent-dim) 8px 10px, transparent 10px 14px); }
  .style-icon.wavy { background: none; border-bottom: 2px dashed var(--accent-dim); height: 6px; border-radius: 0; transform: rotate(-15deg) scaleY(0.5); }

  .settings-btn-row { display: flex; gap: 8px; }
  .settings-btn-row button {
    flex: 1;
    background: var(--node-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 8px;
    color: var(--text);
    font-size: 13px;
    cursor: pointer;
    transition: all 0.15s;
  }
  .settings-btn-row button:hover { background: rgba(56,189,248,0.1); }
  .settings-btn-row button.active {
    border-color: var(--accent);
    background: rgba(56,189,248,0.15);
  }

  /* Точки */
  .anchor-dot {
    position: absolute;
    width: 14px; height: 14px;
    background: var(--node-header);
    border: 2px solid var(--accent);
    border-radius: 50%;
    transform: translate(-50%, -50%);
    cursor: crosshair;
    z-index: 100;
    box-shadow: 0 2px 6px rgba(0,0,0,0.4);
    transition: all 0.15s;
  }
  .anchor-dot:hover, .anchor-dot.active {
    background: var(--accent);
    box-shadow: 0 0 10px var(--accent);
    transform: translate(-50%, -50%) scale(1.2);
  }
</style>
</head>
<body>

<div id="bg-grid"></div>

<header>
  <span class="logo">Notes</span>
  <div class="add-wrap">
    <button class="icon-btn" id="addBtn" title="Создать нод">+</button>
    <div class="dropdown" id="addDropdown">
      <button data-type="heading">📝 Заголовок</button>
      <button data-type="task">✅ Задача</button>
      <button data-type="image">🖼️ Изображение</button>
      <button data-type="code">💻 Код</button>
      <button data-type="comment">💬 Комментарий</button>
      <button data-type="progress">📊 Прогресс</button>
      <button data-type="link">🔗 Ссылка</button>
      <button data-type="table">📋 Таблица</button>
    </div>
  </div>
  <div class="spacer"></div>
  <button class="icon-btn" id="settings-header" title="Настройки">⚙</button>
</header>

<div class="settings-panel" id="settingsPanel">
  <div class="settings-title">Стиль линий</div>
  <div class="settings-grid">
    <button data-style="solid" title="Обычная"><div class="style-icon"></div></button>
    <button data-style="dashed" title="Пунктир"><div class="style-icon dashed"></div></button>
    <button data-style="dashdot" title="Пунктир с точкой"><div class="style-icon dashdot"></div></button>
    <button data-style="wavy" title="Волнистая"><div class="style-icon wavy"></div></button>
  </div>
  
  <div class="settings-title">Форма линии</div>
  <div class="settings-btn-row">
    <button data-shape="straight">Прямая</button>
    <button data-shape="curved">Изгибистая</button>
  </div>

  <div class="settings-title">Размер сетки</div>
  <div class="settings-grid">
    <button data-grid="huge">Огромная</button>
    <button data-grid="large">Большая</button>
    <button data-grid="medium">Средняя</button>
    <button data-grid="small">Маленькая</button>
  </div>

  <div class="settings-title">Размер нодов</div>
  <div class="settings-btn-row">
    <button data-nodesize="normal">Обычный</button>
    <button data-nodesize="large">Большой</button>
  </div>
</div>

<div id="canvas">
  <div id="world">
    <svg id="edges"></svg>
  </div>
</div>

<script>
(() => {
  "use strict";

  const STORAGE_KEY = "notes-app-v8";
  const MAX_TASKS = 30;

  const canvas = document.getElementById("canvas");
  const world = document.getElementById("world");
  const edgesSvg = document.getElementById("edges");
  const bgGrid = document.getElementById("bg-grid");
  const addBtn = document.getElementById("addBtn");
  const addDropdown = document.getElementById("addDropdown");
  
  const settingsHeader = document.getElementById("settings-header");
  const settingsPanel = document.getElementById("settingsPanel");

  let settings = { 
    style: "solid", 
    shape: "straight", 
    grid: "medium",
    nodeSize: "normal"
  };
  
  const gridMap = { huge: 64, large: 48, medium: 24, small: 12 };
  const nodeSizeMap = { normal: 260, large: 520 };

  let state = { nodes: [], edges: [] };
  const selectedIds = new Set();
  let clipboard = [];
  let history = [];
  let historyIndex = -1;

  let camX = 0, camY = 0, camZoom = 1;

  // ---------- Хранилище ----------
  function load() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const parsed = JSON.parse(raw);
        if (parsed && Array.isArray(parsed.nodes) && Array.isArray(parsed.edges)) {
          state = parsed;
          if (parsed.settings) settings = { ...settings, ...parsed.settings };
        }
      }
    } catch (e) { console.warn("Не удалось загрузить", e); }
    pushHistory();
  }

  function save() {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify({ ...state, settings })); }
    catch (e) { console.warn("Не удалось сохранить", e); }
    pushHistory();
  }

  function pushHistory() {
    if (historyIndex < history.length - 1) history = history.slice(0, historyIndex + 1);
    if (history.length > 50) history.shift();
    else historyIndex++;
    history[historyIndex] = JSON.stringify({ ...state, settings });
  }

  function undo() {
    if (historyIndex > 0) {
      historyIndex--;
      const prev = JSON.parse(history[historyIndex]);
      state = prev;
      if (prev.settings) settings = prev.settings;
      
      world.querySelectorAll('.node').forEach(el => el.remove());
      state.nodes.forEach(renderNode);
      renderEdges();
      applyGridSize();
      applyNodeSize();
      updateSettingsUI();
      updateProgressNodes();
    }
  }

  function uid() {
    return "n" + Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
  }

  // ---------- Настройки UI ----------
  function applyGridSize() {
    const size = gridMap[settings.grid] || 24;
    document.documentElement.style.setProperty('--grid-size', size + 'px');
  }

  function applyNodeSize() {
    const w = nodeSizeMap[settings.nodeSize] || 260;
    document.documentElement.style.setProperty('--node-width', w + 'px');
    canvas.querySelectorAll('.node').forEach(el => {
      requestAnimationFrame(() => updateAnchorPositions(el));
    });
    setTimeout(renderEdges, 250);
  }

  function updateSettingsUI() {
    settingsPanel.querySelectorAll('[data-style]').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.style === settings.style);
    });
    settingsPanel.querySelectorAll('[data-shape]').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.shape === settings.shape);
    });
    settingsPanel.querySelectorAll('[data-grid]').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.grid === settings.grid);
    });
    settingsPanel.querySelectorAll('[data-nodesize]').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.nodesize === settings.nodeSize);
    });
  }

  settingsHeader.addEventListener("click", (e) => {
    e.stopPropagation();
    settingsPanel.classList.toggle("open");
  });

  settingsPanel.addEventListener("click", (e) => {
    e.stopPropagation();
    const styleBtn = e.target.closest('[data-style]');
    const shapeBtn = e.target.closest('[data-shape]');
    const gridBtn = e.target.closest('[data-grid]');
    const nodeSizeBtn = e.target.closest('[data-nodesize]');

    if (styleBtn) {
      settings.style = styleBtn.dataset.style;
      updateSettingsUI();
      save();
      renderEdges();
    } else if (shapeBtn) {
      settings.shape = shapeBtn.dataset.shape;
      updateSettingsUI();
      save();
      renderEdges();
    } else if (gridBtn) {
      settings.grid = gridBtn.dataset.grid;
      updateSettingsUI();
      applyGridSize();
      save();
    } else if (nodeSizeBtn) {
      settings.nodeSize = nodeSizeBtn.dataset.nodesize;
      updateSettingsUI();
      applyNodeSize();
      save();
    }
  });

  document.addEventListener("click", (e) => {
    if (!e.target.closest('#settingsPanel') && !e.target.closest('#settings-header')) {
      settingsPanel.classList.remove("open");
    }
  });

  // ---------- Камера ----------
  function updateCamera() {
    world.style.transform = `translate(${camX}px, ${camY}px) scale(${camZoom})`;
    bgGrid.style.transform = `translate(${camX}px, ${camY}px) scale(${camZoom})`;
  }

  canvas.addEventListener("wheel", (e) => {
    if (e.target.closest("input, textarea")) return; 
    e.preventDefault();
    
    const rect = canvas.getBoundingClientRect();
    const mouseX = e.clientX - rect.left;
    const mouseY = e.clientY - rect.top;

    const worldX = (mouseX - camX) / camZoom;
    const worldY = (mouseY - camY) / camZoom;

    const zoomFactor = 1.1;
    let newZoom = e.deltaY < 0 ? camZoom * zoomFactor : camZoom / zoomFactor;
    newZoom = Math.max(0.2, Math.min(newZoom, 3));

    camX = mouseX - worldX * newZoom;
    camY = mouseY - worldY * newZoom;
    camZoom = newZoom;

    updateCamera();
  }, { passive: false });

  // Панорамирование
  let isPanning = false;
  let panStartX = 0, panStartY = 0;
  let panOriginX = 0, panOriginY = 0;

  canvas.addEventListener("pointerdown", (e) => {
    if (e.button !== 0) return;
    if (e.target.closest(".node") || e.target.closest(".context-menu")) return;

    isPanning = true;
    canvas.classList.add("panning");
    panStartX = e.clientX;
    panStartY = e.clientY;
    panOriginX = camX;
    panOriginY = camY;
    
    clearSelection();
    cancelPending();
    canvas.setPointerCapture(e.pointerId);
  });

  canvas.addEventListener("pointermove", (e) => {
    if (!isPanning) return;
    camX = panOriginX + (e.clientX - panStartX);
    camY = panOriginY + (e.clientY - panStartY);
    updateCamera();
  });

  canvas.addEventListener("pointerup", (e) => {
    if (!isPanning) return;
    isPanning = false;
    canvas.classList.remove("panning");
  });

  // ---------- Выделение ----------
  function clearSelection() {
    selectedIds.clear();
    canvas.querySelectorAll(".node.selected").forEach(el => el.classList.remove("selected"));
  }

  function toggleSelect(id, el) {
    if (selectedIds.has(id)) {
      selectedIds.delete(id);
      el.classList.remove("selected");
    } else {
      selectedIds.add(id);
      el.classList.add("selected");
    }
  }

  canvas.addEventListener("click", (e) => {
    const nodeEl = e.target.closest(".node");
    if (nodeEl && (e.ctrlKey || e.metaKey) && !e.target.closest(".anchor-dot")) {
      toggleSelect(nodeEl.dataset.id, nodeEl);
    }
  });

  // Горячие клавиши
  document.addEventListener("keydown", (e) => {
    if (e.target.matches('input, textarea')) return;

    if ((e.ctrlKey || e.metaKey) && e.key === 'c') {
      e.preventDefault();
      clipboard = [];
      selectedIds.forEach(id => {
        const n = state.nodes.find(n => n.id === id);
        if (n) clipboard.push(JSON.parse(JSON.stringify(n)));
      });
    }
    
    if ((e.ctrlKey || e.metaKey) && e.key === 'v') {
      e.preventDefault();
      if (clipboard.length > 0) {
        clipboard.forEach(n => {
          const newN = JSON.parse(JSON.stringify(n));
          newN.id = uid();
          newN.x += 20;
          newN.y += 20;
          state.nodes.push(newN);
          renderNode(newN);
        });
        save();
        renderEdges();
        clipboard = [];
      }
    }

    if ((e.ctrlKey || e.metaKey) && e.key === 'z') {
      e.preventDefault();
      undo();
    }
  });

  // ---------- Меню создания ----------
  addBtn.addEventListener("click", (e) => {
    e.stopPropagation();
    addDropdown.classList.toggle("open");
  });

  addDropdown.querySelectorAll("button").forEach(btn => {
    btn.addEventListener("click", () => {
      const type = btn.dataset.type;
      addDropdown.classList.remove("open");
      createNode(type);
    });
  });

  document.addEventListener("click", () => {
    addDropdown.classList.remove("open");
    closeAllContextMenus();
  });

  function createNode(type) {
    const id = uid();
    const rect = canvas.getBoundingClientRect();
    const screenCenterX = rect.width / 2;
    const screenCenterY = rect.height / 2;
    
    const currentWidth = nodeSizeMap[settings.nodeSize] || 260;
    const worldX = (screenCenterX - camX) / camZoom - currentWidth / 2;
    const worldY = (screenCenterY - camY) / camZoom - 60;

    const node = { id, type, x: worldX, y: worldY, isDone: false, data: {} };

    if (type === "heading") node.data = { title: "", desc: "", w: currentWidth };
    else if (type === "task") node.data = { title: "", tasks: [{ text: "", done: false }], w: currentWidth };
    else if (type === "image") node.data = { title: "", src: "", width: currentWidth, height: 180 };
    else if (type === "code") node.data = { title: "", code: "", w: currentWidth };
    else if (type === "comment") node.data = { title: "", text: "", w: currentWidth };
    else if (type === "progress") node.data = { title: "", links: [], w: currentWidth };
    else if (type === "link") node.data = { title: "", url: "", isCollapsed: false, meta: null, w: currentWidth };
    else if (type === "table") node.data = { title: "", width: currentWidth, rows: 3, cols: 3, colWidths: [80,80,80], rowHeights: [30,30,30], cells: Array(9).fill("") };

    state.nodes.push(node);
    save();
    renderNode(node);
    renderEdges();
  }

  // ---------- Рендер нода ----------
  function renderNode(node) {
    const el = document.createElement("div");
    el.className = "node";
    el.dataset.id = node.id;
    el.classList.add(`node-${node.type}`);
    el.style.left = node.x + "px";
    el.style.top = node.y + "px";

    // Ширина
    if (node.data.width && (node.type === "image" || node.type === "table")) {
      el.style.width = node.data.width + "px";
    } else if (node.data.w) {
      el.style.width = node.data.w + "px";
    } else {
      el.style.width = "var(--node-width)"; 
    }

    // Высота для таблиц
    if (node.data.height && node.type === "table") {
      el.style.height = node.data.height + "px";
    }

    if (selectedIds.has(node.id)) el.classList.add("selected");
    if (node.isDone) el.classList.add("done");

    // Точки
    const dotTop = document.createElement("div");
    dotTop.className = "anchor-dot";
    dotTop.dataset.anchor = "top";
    dotTop.addEventListener("pointerdown", (e) => {
      e.stopPropagation();
      if (e.button === 0) startLink(node.id, "top");
    });

    const dotBottom = document.createElement("div");
    dotBottom.className = "anchor-dot";
    dotBottom.dataset.anchor = "bottom";
    dotBottom.addEventListener("pointerdown", (e) => {
      e.stopPropagation();
      if (e.button === 0) startLink(node.id, "bottom");
    });

    el.appendChild(dotTop);
    el.appendChild(dotBottom);

    const header = document.createElement("div");
    header.className = "node-header";
    
    header.addEventListener("contextmenu", (e) => {
      e.preventDefault();
      e.stopPropagation();
      openNodeMenu(node, e.clientX, e.clientY);
    });

    const titleInput = document.createElement("input");
    titleInput.className = "node-title-input";
    titleInput.value = node.data.title || "";
    
    if (node.type === "heading") titleInput.placeholder = "Заголовок";
    else if (node.type === "task") titleInput.placeholder = "Подзаголовок";
    else if (node.type === "image") titleInput.placeholder = "Название картинки";
    else if (node.type === "code") titleInput.placeholder = "Заголовок кода";
    else if (node.type === "comment") titleInput.placeholder = "Заголовок";
    else if (node.type === "progress") titleInput.placeholder = "Название прогресса";
    else if (node.type === "link") titleInput.placeholder = "Заголовок ссылки";
    else if (node.type === "table") titleInput.placeholder = "Заголовок таблицы";

    titleInput.addEventListener("input", () => {
      node.data.title = titleInput.value;
      save();
    });
    titleInput.addEventListener("click", (e) => e.stopPropagation());
    titleInput.addEventListener("pointerdown", (e) => e.stopPropagation());

    header.appendChild(titleInput);

    if (node.type === "task") {
      const addTaskBtn = document.createElement("button");
      addTaskBtn.className = "icon-btn";
      addTaskBtn.textContent = "+";
      addTaskBtn.title = "Добавить задачу";
      addTaskBtn.addEventListener("pointerdown", (e) => e.stopPropagation());
      addTaskBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        if (node.data.tasks.length >= MAX_TASKS) return;
        node.data.tasks.push({ text: "", done: false });
        save();
        rerenderBody(el, node);
        updateDoneState(el, node);
      });
      header.appendChild(addTaskBtn);
    }
    
    // Кнопка завершения (кроме прогресса)
    if (node.type !== "progress") {
      const doneBtn = document.createElement("button");
      doneBtn.className = "icon-btn done-btn" + (node.isDone ? " checked" : "");
      doneBtn.innerHTML = node.isDone ? "✓" : "○";
      doneBtn.title = "Отметить как завершённый";
      doneBtn.addEventListener("pointerdown", (e) => e.stopPropagation());
      doneBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        node.isDone = !node.isDone;
        doneBtn.classList.toggle("checked", node.isDone);
        doneBtn.innerHTML = node.isDone ? "✓" : "○";
        el.classList.toggle("done", node.isDone);
        save();
        updateProgressNodes();
      });
      header.appendChild(doneBtn);
    }

    el.appendChild(header);

    const body = document.createElement("div");
    body.className = "node-body";
    el.appendChild(body);
    
    body.addEventListener("contextmenu", (e) => {
      if (e.target.tagName !== 'INPUT' && e.target.tagName !== 'TEXTAREA') {
        e.preventDefault();
        e.stopPropagation();
        openNodeMenu(node, e.clientX, e.clientY);
      }
    });

    buildBody(body, node, el);

    makeDraggable(el, node, header);

    // Добавляем уголок ресайза для всех нодов (кроме таблиц, у них свой)
    if (node.type !== "table" && node.type !== "image") {
      const resizer = document.createElement("div");
      resizer.className = "resizer";
      resizer.addEventListener("pointerdown", (e) => {
        e.stopPropagation();
        e.preventDefault();
        const startX = e.clientX;
        const startY = e.clientY;
        const startW = el.offsetWidth;
        const startH = el.offsetHeight;
        
        function onMove(ev) {
          const dx = (ev.clientX - startX) / camZoom;
          const dy = (ev.clientY - startY) / camZoom;
          node.data.w = Math.max(150, startW + dx);
          node.data.h = Math.max(50, startH + dy);
          el.style.width = node.data.w + "px";
          el.style.height = node.data.h + "px";
          updateAnchorPositions(el);
          renderEdges();
        }
        function onUp() {
          document.removeEventListener("pointermove", onMove);
          document.removeEventListener("pointerup", onUp);
          save();
        }
        document.addEventListener("pointermove", onMove);
        document.addEventListener("pointerup", onUp);
      });
      el.appendChild(resizer);
    }

    world.appendChild(el);
    updateDoneState(el, node);
    
    requestAnimationFrame(() => updateAnchorPositions(el));
  }

  function updateAnchorPositions(el) {
    const w = el.offsetWidth;
    const h = el.offsetHeight;
    const dotTop = el.querySelector('.anchor-dot[data-anchor="top"]');
    const dotBottom = el.querySelector('.anchor-dot[data-anchor="bottom"]');
    if (dotTop) { dotTop.style.left = (w / 2) + "px"; dotTop.style.top = "0px"; }
    if (dotBottom) { dotBottom.style.left = (w / 2) + "px"; dotBottom.style.top = h + "px"; }
  }

  function rerenderBody(nodeEl, node) {
    const body = nodeEl.querySelector(".node-body");
    body.innerHTML = "";
    buildBody(body, node, nodeEl);
    requestAnimationFrame(() => updateAnchorPositions(nodeEl));
  }

  function buildBody(body, node, nodeEl) {
    if (node.type === "heading") {
      const desc = document.createElement("textarea");
      desc.className = "node-desc";
      desc.placeholder = "Описание...";
      desc.value = node.data.desc || "";
      desc.addEventListener("pointerdown", (e) => e.stopPropagation());
      desc.addEventListener("input", () => {
        node.data.desc = desc.value;
        save();
      });
      body.appendChild(desc);
    } 
    else if (node.type === "code") {
      const codeArea = document.createElement("textarea");
      codeArea.className = "node-desc";
      codeArea.placeholder = "// Введите код...";
      codeArea.value = node.data.code || "";
      codeArea.style.minHeight = "100px";
      codeArea.addEventListener("pointerdown", (e) => e.stopPropagation());
      codeArea.addEventListener("input", () => {
        node.data.code = codeArea.value;
        save();
      });
      body.appendChild(codeArea);
    }
    else if (node.type === "comment") {
      const commArea = document.createElement("textarea");
      commArea.className = "node-desc";
      commArea.placeholder = "Текст комментария...";
      commArea.value = node.data.text || "";
      commArea.style.minHeight = "60px";
      commArea.addEventListener("pointerdown", (e) => e.stopPropagation());
      commArea.addEventListener("input", () => {
        node.data.text = commArea.value;
        save();
      });
      body.appendChild(commArea);
    }
    else if (node.type === "image") {
      body.style.padding = "0";
      if (node.data.src) {
        const img = document.createElement("img");
        img.src = node.data.src;
        body.appendChild(img);
        
        const resizer = document.createElement("div");
        resizer.className = "resizer";
        resizer.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          e.preventDefault();
          const startX = e.clientX;
          const startW = node.data.width;
          const startH = node.data.height;
          const ratio = startW / startH;

          function onMove(ev) {
            const dx = (ev.clientX - startX) / camZoom;
            let newW = Math.max(100, startW + dx);
            let newH = newW / ratio;
            
            node.data.width = newW;
            node.data.height = newH;
            nodeEl.style.width = newW + "px";
            img.style.height = newH + "px";
            img.style.width = newW + "px";
            body.style.height = newH + "px";
            
            updateAnchorPositions(nodeEl);
            renderEdges();
          }
          function onUp() {
            document.removeEventListener("pointermove", onMove);
            document.removeEventListener("pointerup", onUp);
            save();
          }
          document.addEventListener("pointermove", onMove);
          document.addEventListener("pointerup", onUp);
        });
        body.appendChild(resizer);
        
        img.style.width = node.data.width + "px";
        img.style.height = node.data.height + "px";
        body.style.height = node.data.height + "px";
      } else {
        const placeholder = document.createElement("div");
        placeholder.className = "img-placeholder";
        placeholder.textContent = "Нажмите, чтобы загрузить";
        placeholder.addEventListener("click", (e) => {
          e.stopPropagation();
          const fileInput = document.createElement("input");
          fileInput.type = "file";
          fileInput.accept = "image/*";
          fileInput.addEventListener("change", (ev) => {
            const file = ev.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (re) => {
              node.data.src = re.target.result;
              const tempImg = new Image();
              tempImg.onload = () => {
                const w = nodeEl.offsetWidth || 260;
                node.data.width = w;
                node.data.height = (w / tempImg.width) * tempImg.height;
                save();
                rerenderBody(nodeEl, node);
                renderEdges();
              };
              tempImg.src = re.target.result;
            };
            reader.readAsDataURL(file);
          });
          fileInput.click();
        });
        body.appendChild(placeholder);
      }
    }
    else if (node.type === "task") {
      const tasksWrap = document.createElement("div");
      tasksWrap.className = "tasks";

      node.data.tasks.forEach((task, idx) => {
        const row = document.createElement("div");
        row.className = "task";

        const delBtn = document.createElement("button");
        delBtn.className = "task-del";
        delBtn.innerHTML = "×";
        delBtn.title = "Удалить задачу";
        delBtn.addEventListener("pointerdown", (e) => e.stopPropagation());
        delBtn.addEventListener("click", (e) => {
          e.stopPropagation();
          if (node.data.tasks.length <= 1) return;
          node.data.tasks.splice(idx, 1);
          save();
          rerenderBody(nodeEl, node);
          updateDoneState(nodeEl, node);
        });

        const check = document.createElement("button");
        check.className = "task-check" + (task.done ? " checked" : "");
        check.title = "Отметить выполненной";
        check.addEventListener("pointerdown", (e) => e.stopPropagation());
        check.addEventListener("click", (e) => {
          e.stopPropagation();
          task.done = !task.done;
          check.classList.toggle("checked", task.done);
          txt.classList.toggle("done", task.done);
          save();
          updateDoneState(nodeEl, node);
        });

        const txt = document.createElement("textarea");
        txt.className = "task-text" + (task.done ? " done" : "");
        txt.placeholder = "Задача...";
        txt.value = task.text;
        txt.rows = 1;
        txt.addEventListener("pointerdown", (e) => e.stopPropagation());
        txt.addEventListener("input", () => {
          task.text = txt.value;
          save();
          autoGrow(txt);
        });

        row.appendChild(delBtn);
        row.appendChild(check);
        row.appendChild(txt);
        tasksWrap.appendChild(row);

        requestAnimationFrame(() => autoGrow(txt));
      });

      body.appendChild(tasksWrap);
    }
    else if (node.type === "progress") {
      const progressBarWrap = document.createElement("div");
      progressBarWrap.className = "progress-bar";
      const progressFill = document.createElement("div");
      progressFill.className = "progress-fill";
      progressBarWrap.appendChild(progressFill);

      const progressText = document.createElement("div");
      progressText.className = "progress-text";
      progressText.textContent = "0%";

      const connectBtn = document.createElement("button");
      connectBtn.className = "progress-connect-btn";
      connectBtn.textContent = "Подключить нод";
      connectBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        openProgressSelectMenu(node, e.clientX, e.clientY, nodeEl);
      });

      body.appendChild(progressBarWrap);
      body.appendChild(progressText);
      body.appendChild(connectBtn);
      
      nodeEl._updateProgress = () => {
        const total = node.data.links.length;
        if (total === 0) {
          progressFill.style.width = "0%";
          progressFill.classList.remove("complete");
          progressText.textContent = "0% (0/0)";
          return;
        }
        let doneCount = 0;
        node.data.links.forEach(linkedId => {
          const target = state.nodes.find(n => n.id === linkedId);
          if (target && target.isDone) doneCount++;
        });
        
        const pct = Math.round((doneCount / total) * 100);
        progressFill.style.width = pct + "%";
        progressText.textContent = `${pct}% (${doneCount}/${total})`;
        if (pct === 100) progressFill.classList.add("complete");
        else progressFill.classList.remove("complete");
      };
      
      requestAnimationFrame(() => nodeEl._updateProgress());
    }
    else if (node.type === "link") {
      const inputWrap = document.createElement("div");
      inputWrap.className = "link-input-wrap";

      const input = document.createElement("input");
      input.className = "link-input";
      input.placeholder = "https://...";
      input.value = node.data.url || "";
      
      const goBtn = document.createElement("button");
      goBtn.className = "link-go-btn";
      goBtn.innerHTML = "↗";
      goBtn.title = "Перейти по ссылке";
      goBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        if (node.data.url) {
          let url = node.data.url;
          if (!url.startsWith('http')) url = 'https://' + url;
          window.open(url, '_blank');
        }
      });

      const toggleBtn = document.createElement("button");
      toggleBtn.className = "link-toggle-btn" + (node.data.isCollapsed ? " collapsed" : "");
      toggleBtn.textContent = "▼";
      toggleBtn.title = "Свернуть/развернуть предпросмотр";

      input.addEventListener("input", () => {
        node.data.url = input.value;
        node.data.meta = null;
        save();
      });
      
      input.addEventListener("blur", () => {
        if (node.data.url && !node.data.meta) {
          fetchLinkPreview(node.data.url, node, () => rerenderBody(nodeEl, node));
        }
      });
      
      input.addEventListener("keydown", (e) => {
        if (e.key === 'Enter' && node.data.url) {
          fetchLinkPreview(node.data.url, node, () => rerenderBody(nodeEl, node));
        }
      });

      toggleBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        node.data.isCollapsed = !node.data.isCollapsed;
        toggleBtn.classList.toggle("collapsed", node.data.isCollapsed);
        save();
        rerenderBody(nodeEl, node);
      });

      inputWrap.appendChild(input);
      inputWrap.appendChild(goBtn);
      inputWrap.appendChild(toggleBtn);
      body.appendChild(inputWrap);

      if (node.data.meta && !node.data.isCollapsed) {
        const preview = document.createElement("div");
        preview.className = "link-preview open";
        
        preview.addEventListener("click", () => {
          if (node.data.url) {
            let url = node.data.url;
            if (!url.startsWith('http')) url = 'https://' + url;
            window.open(url, '_blank');
          }
        });
        
        if (node.data.meta.thumbnail_url) {
          const img = document.createElement("img");
          img.src = node.data.meta.thumbnail_url;
          preview.appendChild(img);
        }
        
        const info = document.createElement("div");
        info.className = "link-preview-info";
        
        const title = document.createElement("div");
        title.className = "link-preview-title";
        title.textContent = node.data.meta.title || "Без названия";
        
        const desc = document.createElement("div");
        desc.className = "link-preview-desc";
        desc.textContent = node.data.meta.description || "";
        
        info.appendChild(title);
        if (node.data.meta.description) info.appendChild(desc);
        preview.appendChild(info);
        
        body.appendChild(preview);
      }
    }
    else if (node.type === "table") {
      const tableWrap = document.createElement("div");
      tableWrap.className = "table-wrap";
      
      const table = document.createElement("table");
      table.className = "node-table";
      
      const colgroup = document.createElement("colgroup");
      node.data.colWidths.forEach(w => {
        const col = document.createElement("col");
        col.style.width = w + "px";
        colgroup.appendChild(col);
      });
      table.appendChild(colgroup);
      
      let cellIdx = 0;
      for (let r = 0; r < node.data.rows; r++) {
        const tr = document.createElement("tr");
        tr.style.height = node.data.rowHeights[r] + "px";
        
        for (let c = 0; c < node.data.cols; c++) {
          const td = document.createElement("td");
          
          const input = document.createElement("input");
          input.value = node.data.cells[cellIdx] || "";
          input.placeholder = "...";
          input.addEventListener("input", () => {
            node.data.cells[cellIdx] = input.value;
            save();
          });
          td.appendChild(input);
          
          if (c === node.data.cols - 1) {
            const colRes = document.createElement("div");
            colRes.className = "col-resizer";
            colRes.addEventListener("pointerdown", (e) => {
              e.stopPropagation();
              e.preventDefault();
              const startX = e.clientX;
              const startW = node.data.colWidths[c];
              
              function onMove(ev) {
                const dx = (ev.clientX - startX) / camZoom;
                node.data.colWidths[c] = Math.max(30, startW + dx);
                colgroup.children[c].style.width = node.data.colWidths[c] + "px";
              }
              function onUp() {
                document.removeEventListener("pointermove", onMove);
                document.removeEventListener("pointerup", onUp);
                save();
                renderEdges();
              }
              document.addEventListener("pointermove", onMove);
              document.addEventListener("pointerup", onUp);
            });
            td.appendChild(colRes);
          }
          
          if (r === node.data.rows - 1) {
            const rowRes = document.createElement("div");
            rowRes.className = "row-resizer";
            rowRes.addEventListener("pointerdown", (e) => {
              e.stopPropagation();
              e.preventDefault();
              const startY = e.clientY;
              const startH = node.data.rowHeights[r];
              
              function onMove(ev) {
                const dy = (ev.clientY - startY) / camZoom;
                node.data.rowHeights[r] = Math.max(20, startH + dy);
                tr.style.height = node.data.rowHeights[r] + "px";
              }
              function onUp() {
                document.removeEventListener("pointermove", onMove);
                document.removeEventListener("pointerup", onUp);
                save();
                renderEdges();
              }
              document.addEventListener("pointermove", onMove);
              document.addEventListener("pointerup", onUp);
            });
            td.appendChild(rowRes);
          }
          
          tr.appendChild(td);
          cellIdx++;
        }
        table.appendChild(tr);
      }
      
      const actions = document.createElement("div");
      actions.className = "table-actions";
      
      const addRowBtn = document.createElement("button");
      addRowBtn.textContent = "+ Строка";
      addRowBtn.onclick = (e) => {
        e.stopPropagation();
        node.data.rows++;
        node.data.rowHeights.push(30);
        for (let c = 0; c < node.data.cols; c++) node.data.cells.push("");
        save();
        rerenderBody(nodeEl, node);
      };

      const delRowBtn = document.createElement("button");
      delRowBtn.textContent = "- Строка";
      delRowBtn.onclick = (e) => {
        e.stopPropagation();
        if (node.data.rows <= 1) return;
        const lastRowStart = (node.data.rows - 1) * node.data.cols;
        node.data.cells.splice(lastRowStart, node.data.cols);
        node.data.rowHeights.pop();
        node.data.rows--;
        save();
        rerenderBody(nodeEl, node);
      };

      const addColBtn = document.createElement("button");
      addColBtn.textContent = "+ Столбец";
      addColBtn.onclick = (e) => {
        e.stopPropagation();
        node.data.cols++;
        node.data.colWidths.push(80);
        
        const newCells = [];
        for (let r = 0; r < node.data.rows; r++) {
          for (let c = 0; c < node.data.cols; c++) {
            if (c === node.data.cols - 1) newCells.push("");
            else newCells.push(node.data.cells[r * (node.data.cols - 1) + c]);
          }
        }
        node.data.cells = newCells;
        save();
        rerenderBody(nodeEl, node);
      };

      const delColBtn = document.createElement("button");
      delColBtn.textContent = "- Столбец";
      delColBtn.onclick = (e) => {
        e.stopPropagation();
        if (node.data.cols <= 1) return;
        
        const newCells = [];
        for (let r = 0; r < node.data.rows; r++) {
          for (let c = 0; c < node.data.cols - 1; c++) {
            newCells.push(node.data.cells[r * node.data.cols + c]);
          }
        }
        node.data.cells = newCells;
        node.data.colWidths.pop();
        node.data.cols--;
        save();
        rerenderBody(nodeEl, node);
      };

      actions.appendChild(addRowBtn);
      actions.appendChild(delRowBtn);
      actions.appendChild(addColBtn);
      actions.appendChild(delColBtn);
      
      tableWrap.appendChild(table);
      body.appendChild(tableWrap);
      body.appendChild(actions);
      
      const resizer = document.createElement("div");
      resizer.className = "resizer";
      resizer.addEventListener("pointerdown", (e) => {
        e.stopPropagation();
        e.preventDefault();
        const startX = e.clientX;
        const startY = e.clientY;
        const startW = node.data.width || 260;
        const startH = nodeEl.offsetHeight;
        
        function onMove(ev) {
          const dx = (ev.clientX - startX) / camZoom;
          const dy = (ev.clientY - startY) / camZoom;
          node.data.width = Math.max(150, startW + dx);
          node.data.height = Math.max(100, startH + dy);
          nodeEl.style.width = node.data.width + "px";
          nodeEl.style.height = node.data.height + "px";
          updateAnchorPositions(nodeEl);
          renderEdges();
        }
        function onUp() {
          document.removeEventListener("pointermove", onMove);
          document.removeEventListener("pointerup", onUp);
          save();
        }
        document.addEventListener("pointermove", onMove);
        document.addEventListener("pointerup", onUp);
      });
      nodeEl.appendChild(resizer);
    }
  }
  
  function fetchLinkPreview(url, node, callback) {
    if (!url.startsWith('http')) url = 'https://' + url;
    fetch(`https://noembed.com/embed?url=${encodeURIComponent(url)}`)
      .then(res => res.json())
      .then(data => {
        if (data && data.title) {
          node.data.meta = {
            title: data.title,
            thumbnail_url: data.thumbnail_url,
            description: data.description || data.author_name
          };
          save();
          if (callback) callback();
        } else {
          node.data.meta = { title: new URL(url).hostname, thumbnail_url: null, description: "Внешняя ссылка" };
          save();
          if (callback) callback();
        }
      })
      .catch(() => {
        node.data.meta = { title: url, thumbnail_url: null, description: "Не удалось загрузить" };
        save();
        if (callback) callback();
      });
  }

  function autoGrow(el) {
    if (!el.isConnected) return;
    el.style.height = "auto";
    el.style.height = el.scrollHeight + "px";
  }

  function updateDoneState(nodeEl, node) {
    if (!nodeEl) return;
    if (node.type !== "task") return;
    const all = node.data.tasks.length > 0 && node.data.tasks.every(t => t.done);
    nodeEl.classList.toggle("done", all);
    if (all !== node.isDone) {
      node.isDone = all;
      save();
      updateProgressNodes();
    }
  }
  
  function updateProgressNodes() {
    canvas.querySelectorAll('.node-progress').forEach(el => {
      if (el._updateProgress) el._updateProgress();
    });
  }

  // ---------- Drag ----------
  function makeDraggable(nodeEl, node, handle) {
    let dragging = false;
    let startX = 0, startY = 0;
    let origX = 0, origY = 0;
    let hasMoved = false;

    handle.addEventListener("pointerdown", (e) => {
      if (e.button !== 0) return;
      if (e.target.closest("input, button, textarea, .resizer, .anchor-dot")) return;

      dragging = true;
      hasMoved = false;
      startX = e.clientX;
      startY = e.clientY;
      origX = node.x;
      origY = node.y;

      nodeEl.classList.add("dragging");
      nodeEl.style.zIndex = String(++window.__zTop || (window.__zTop = 10));

      handle.setPointerCapture(e.pointerId);
      e.preventDefault();
    });

    handle.addEventListener("pointermove", (e) => {
      if (!dragging) return;
      hasMoved = true;
      
      const dx = (e.clientX - startX) / camZoom;
      const dy = (e.clientY - startY) / camZoom;
      
      node.x = origX + dx;
      node.y = origY + dy;
      nodeEl.style.left = node.x + "px";
      nodeEl.style.top = node.y + "px";
      renderEdges();
    });

    handle.addEventListener("pointerup", (e) => {
      if (!dragging) return;
      dragging = false;
      nodeEl.classList.remove("dragging");
      if (hasMoved) save();
    });

    handle.addEventListener("pointercancel", () => {
      if (!dragging) return;
      dragging = false;
      nodeEl.classList.remove("dragging");
    });
  }

  // ---------- Контекстные меню ----------
  let openMenuEl = null;

  function closeAllContextMenus() {
    if (openMenuEl) {
      openMenuEl.remove();
      openMenuEl = null;
    }
  }

  function createMenuButton(text, isDanger, onClick) {
    const btn = document.createElement("button");
    btn.textContent = text;
    if (isDanger) btn.className = "danger";
    btn.addEventListener("click", (e) => {
      e.stopPropagation();
      closeAllContextMenus();
      onClick();
    });
    return btn;
  }

  function openNodeMenu(node, clientX, clientY) {
    closeAllContextMenus();

    const menu = document.createElement("div");
    menu.className = "context-menu open";
    
    menu.appendChild(createMenuButton("Дублировать", false, () => duplicateNode(node.id)));
    menu.appendChild(createMenuButton("Удалить", true, () => deleteNodes([node.id])));
    
    menu.appendChild(document.createElement("hr")).style.cssText = "border:0; border-top:1px solid var(--border); margin:4px 0;";

    const types = [
      { id: "heading", name: "Заголовок" },
      { id: "task", name: "Задача" },
      { id: "code", name: "Код" },
      { id: "comment", name: "Комментарий" },
      { id: "progress", name: "Прогресс" },
      { id: "link", name: "Ссылка" },
      { id: "table", name: "Таблица" }
    ];
    
    types.forEach(t => {
      if (node.type !== t.id) {
        menu.appendChild(createMenuButton(`Сделать: ${t.name}`, false, () => changeType([node.id], t.id)));
      }
    });

    const rect = canvas.getBoundingClientRect();
    menu.style.left = (clientX - rect.left) + "px";
    menu.style.top = (clientY - rect.top) + "px";

    canvas.appendChild(menu);
    openMenuEl = menu;
  }
  
  function duplicateNode(id) {
    const node = state.nodes.find(n => n.id === id);
    if (!node) return;
    const newN = JSON.parse(JSON.stringify(node));
    newN.id = uid();
    newN.x += 40;
    newN.y += 40;
    state.nodes.push(newN);
    save();
    renderNode(newN);
    renderEdges();
  }

  function openProgressSelectMenu(progressNode, clientX, clientY, progressEl) {
    closeAllContextMenus();
    const menu = document.createElement("div");
    menu.className = "context-menu open";
    
    const label = document.createElement("div");
    label.className = "menu-label";
    label.textContent = "Выберите ноды:";
    menu.appendChild(label);

    const otherNodes = state.nodes.filter(n => n.id !== progressNode.id);
    if (otherNodes.length === 0) {
      menu.appendChild(createMenuButton("Нет других нодов", false, () => {}));
    }

    otherNodes.forEach(n => {
      const isChecked = progressNode.data.links.includes(n.id);
      const title = n.data.title || "Без названия";
      const btn = document.createElement("button");
      btn.textContent = (isChecked ? "✓ " : "○ ") + title;
      if (isChecked) btn.style.color = "var(--accent)";
      
      btn.addEventListener("click", (e) => {
        e.stopPropagation();
        if (isChecked) {
          progressNode.data.links = progressNode.data.links.filter(id => id !== n.id);
        } else {
          progressNode.data.links.push(n.id);
        }
        save();
        if (progressEl._updateProgress) progressEl._updateProgress();
        openProgressSelectMenu(progressNode, clientX, clientY, progressEl);
      });
      menu.appendChild(btn);
    });

    const rect = canvas.getBoundingClientRect();
    menu.style.left = (clientX - rect.left) + "px";
    menu.style.top = (clientY - rect.top) + "px";
    canvas.appendChild(menu);
    openMenuEl = menu;
  }

  function openSelectionMenu(clientX, clientY) {
    closeAllContextMenus();

    const menu = document.createElement("div");
    menu.className = "context-menu open";
    
    const label = document.createElement("div");
    label.className = "menu-label";
    label.textContent = `Выделено: ${selectedIds.size}`;
    menu.appendChild(label);

    menu.appendChild(createMenuButton("Сделать Заголовками", false, () => changeType(Array.from(selectedIds), "heading")));
    menu.appendChild(createMenuButton("Сделать Задачами", false, () => changeType(Array.from(selectedIds), "task")));
    menu.appendChild(createMenuButton("Сделать Кодом", false, () => changeType(Array.from(selectedIds), "code")));
    menu.appendChild(createMenuButton("Сделать Комментариями", false, () => changeType(Array.from(selectedIds), "comment")));

    menu.appendChild(document.createElement("hr")).style.cssText = "border:0; border-top:1px solid var(--border); margin:4px 0;";
    menu.appendChild(createMenuButton("Удалить выделенные", true, () => deleteNodes(Array.from(selectedIds))));

    const rect = canvas.getBoundingClientRect();
    menu.style.left = (clientX - rect.left) + "px";
    menu.style.top = (clientY - rect.top) + "px";

    canvas.appendChild(menu);
    openMenuEl = menu;
  }

  function deleteNodes(ids) {
    state.nodes = state.nodes.filter(n => !ids.includes(n.id));
    state.edges = state.edges.filter(e => !ids.includes(e.from) && !ids.includes(e.to));
    
    ids.forEach(id => {
      const el = canvas.querySelector(`.node[data-id="${id}"]`);
      if (el) el.remove();
    });
    
    state.nodes.forEach(n => {
      if (n.type === "progress") {
        n.data.links = n.data.links.filter(lid => !ids.includes(lid));
      }
    });

    clearSelection();
    save();
    renderEdges();
    updateProgressNodes();
  }

  function changeType(ids, newType) {
    ids.forEach(id => {
      const node = state.nodes.find(n => n.id === id);
      if (!node) return;

      const oldTitle = node.data.title || "";
      node.type = newType;
      node.isDone = false;

      if (newType === "heading") node.data = { title: oldTitle, desc: "" };
      else if (newType === "task") node.data = { title: oldTitle, tasks: [{ text: "", done: false }] };
      else if (newType === "code") node.data = { title: oldTitle, code: "" };
      else if (newType === "comment") node.data = { title: oldTitle, text: "" };
      else if (newType === "progress") node.data = { title: oldTitle, links: [] };
      else if (newType === "link") node.data = { title: oldTitle, url: "", isCollapsed: false, meta: null };
      else if (newType === "table") node.data = { title: oldTitle, width: 260, rows: 3, cols: 3, colWidths: [80,80,80], rowHeights: [30,30,30], cells: Array(9).fill("") };
      else if (newType === "image") node.data = { title: oldTitle, src: "", width: 260, height: 180 };

      const el = canvas.querySelector(`.node[data-id="${id}"]`);
      if (el) el.remove();
      renderNode(node);
    });
    save();
    renderEdges();
    updateProgressNodes();
  }

  // ---------- Связи ----------
  let pending = null; 

  function startLink(fromId, anchor) {
    if (pending) {
      if (pending.fromId === fromId) {
        cancelPending();
        return;
      }
      finishPending(fromId, anchor);
      return;
    }

    const fromEl = world.querySelector(`.node[data-id="${fromId}"]`);
    if (!fromEl) return;

    const dot = fromEl.querySelector(`.anchor-dot[data-anchor="${anchor}"]`);
    if (dot) dot.classList.add("active");

    const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
    path.setAttribute("stroke-dasharray", "6 5");
    edgesSvg.appendChild(path);

    pending = { fromId, startFromTop: anchor === "top", pathEl: path, dotEl: dot };
    
    const start = anchor === "top" ? getTopCenter(fromEl) : getBottomCenter(fromEl);
    path.setAttribute("d", `M ${start.x} ${start.y} L ${start.x} ${start.y}`);
    applyStyle(path);
  }

  document.addEventListener("mousemove", (e) => {
    if (!pending) return;
    const rect = canvas.getBoundingClientRect();
    const endX = (e.clientX - rect.left - camX) / camZoom;
    const endY = (e.clientY - rect.top - camY) / camZoom;
    
    const fromEl = world.querySelector(`.node[data-id="${pending.fromId}"]`);
    if (!fromEl) return;
    const start = pending.startFromTop ? getTopCenter(fromEl) : getBottomCenter(fromEl);
    
    pending.pathEl.setAttribute("d", getPathD(start, { x: endX, y: endY }));
  });

  document.addEventListener("pointerdown", (e) => {
    if (!pending) return;
    if (e.button !== 0) return;
    if (!e.target.closest(".anchor-dot")) {
      cancelPending();
    }
  });

  function cancelPending() {
    if (!pending) return;
    pending.pathEl.remove();
    if (pending.dotEl) pending.dotEl.classList.remove("active");
    pending = null;
  }

  function finishPending(toId, anchor) {
    if (!pending) return;
    const { fromId, startFromTop } = pending;
    
    if (fromId === toId) {
      cancelPending();
      return;
    }

    const existingIdx = state.edges.findIndex(
      e => (e.from === fromId && e.to === toId) ||
           (e.from === toId && e.to === fromId)
    );

    if (pending.dotEl) pending.dotEl.classList.remove('active');
    const toEl = world.querySelector(`.node[data-id="${toId}"]`);
    const toDot = toEl ? toEl.querySelector(`.anchor-dot[data-anchor="${anchor}"]`) : null;
    if (toDot) {
      toDot.classList.add("active");
      setTimeout(() => toDot.classList.remove("active"), 800);
    }

    pending.pathEl.remove();
    pending = null;

    if (existingIdx !== -1) {
      state.edges.splice(existingIdx, 1);
    } else {
      state.edges.push({ 
        from: fromId, 
        to: toId, 
        startFromTop, 
        endAtTop: anchor === "top" 
      });
    }

    save();
    renderEdges();
  }

  // ---------- Отрисовка связей ----------
  function getTopCenter(nodeEl) {
    return { x: nodeEl.offsetLeft + nodeEl.offsetWidth / 2, y: nodeEl.offsetTop };
  }

  function getBottomCenter(nodeEl) {
    return { x: nodeEl.offsetLeft + nodeEl.offsetWidth / 2, y: nodeEl.offsetTop + nodeEl.offsetHeight };
  }

  function getPathD(start, end) {
    if (settings.shape === "straight") {
      return `M ${start.x} ${start.y} L ${end.x} ${end.y}`;
    } else {
      const dy = Math.max(40, Math.abs(end.y - start.y) * 0.5);
      const c1 = { x: start.x, y: start.y + (end.y > start.y ? dy : -dy) };
      const c2 = { x: end.x, y: end.y - (end.y > start.y ? dy : -dy) };
      return `M ${start.x} ${start.y} C ${c1.x} ${c1.y}, ${c2.x} ${c2.y}, ${end.x} ${end.y}`;
    }
  }

  function applyStyle(pathEl) {
    if (settings.style === "solid") pathEl.removeAttribute("stroke-dasharray");
    else if (settings.style === "dashed") pathEl.setAttribute("stroke-dasharray", "8 6");
    else if (settings.style === "dashdot") pathEl.setAttribute("stroke-dasharray", "10 5 2 5");
    else if (settings.style === "wavy") pathEl.setAttribute("stroke-dasharray", "2 4");
  }

  function renderEdges() {
    Array.from(edgesSvg.querySelectorAll("path")).forEach(p => {
      if (!pending || p !== pending.pathEl) p.remove();
    });

    state.edges.forEach(edge => {
      const fromEl = world.querySelector(`.node[data-id="${edge.from}"]`);
      const toEl = world.querySelector(`.node[data-id="${edge.to}"]`);
      if (!fromEl || !toEl) return;

      const start = edge.startFromTop ? getTopCenter(fromEl) : getBottomCenter(fromEl);
      const end = edge.endAtTop ? getTopCenter(toEl) : getBottomCenter(toEl);

      const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
      path.setAttribute("d", getPathD(start, end));
      applyStyle(path);
      edgesSvg.appendChild(path);
    });
  }

  // ---------- Инициализация ----------
  function boot() {
    load();
    updateSettingsUI();
    applyGridSize();
    applyNodeSize();
    
    const rect = canvas.getBoundingClientRect();
    camX = rect.width / 2 - 500;
    camY = rect.height / 2 - 300;
    updateCamera();

    state.nodes.forEach(renderNode);
    renderEdges();
    
    setTimeout(updateProgressNodes, 100);

    window.addEventListener("resize", renderEdges);
  }

  boot();

  window.__notes = { getState: () => state, save };
})();
</script>
</body>
</html>
