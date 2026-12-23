<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
  <title>Тихая мастерская</title>
  <style>
    :root {
      --bg: #ece6dc;
      --panel: #e2dbd0;
      --tile: #d7cfc2;
      --ink: #38332d;
      --muted: #61594f;
      --accent: #6c7a63;
      --line: #b5aa99;
      --board: #3b423a;
      --sand: #dfd3be;
      --overlay: rgba(255, 248, 232, 0);
    }
    body[data-theme="mid"] {
      --bg: #e3dcd0;
      --panel: #d5ccc0;
      --tile: #c6bcb0;
      --ink: #2b2723;
      --muted: #524b43;
      --accent: #596951;
      --line: #9f9484;
      --board: #2f362e;
      --sand: #d4c6ae;
    }
    body[data-theme="graphite"] {
      --bg: #262927;
      --panel: #303431;
      --tile: #3b403c;
      --ink: #ebe6dd;
      --muted: #b8b1a6;
      --accent: #74856a;
      --line: #545b55;
      --board: #1d211e;
      --sand: #5b5449;
    }
    * { box-sizing: border-box; touch-action: none; -webkit-user-select: none; user-select: none; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--ink);
      min-height: 100vh;
    }
    .soft-dim {
      position: fixed;
      inset: 0;
      pointer-events: none;
      background: var(--overlay);
      z-index: 40;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 12px;
      background: var(--panel);
      border-bottom: 1px solid var(--line);
    }
    .nav {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 6px;
      flex: 1 1 560px;
    }
    @media (max-width: 720px) {
      .nav { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }
    button, select, input[type="text"], input[type="password"] {
      border: 1px solid var(--line);
      background: var(--tile);
      color: var(--ink);
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 13px;
      cursor: pointer;
    }
    .nav button {
      height: 38px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      font-weight: 500;
    }
    button.active {
      background: var(--accent);
      color: #f6f4ef;
      border-color: var(--accent);
    }
    .top-actions { display: flex; gap: 6px; align-items: center; }
    main { max-width: 960px; margin: 14px auto 28px; padding: 0 12px; }
    .stage {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 14px;
      min-height: 520px;
    }
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      margin-bottom: 12px;
    }
    .hint { color: var(--muted); font-size: 13px; margin: 0 0 10px; }

    /* Полочки: без карточек, один ряд */
    .shelf {
      display: flex;
      align-items: flex-end;
      justify-content: center;
      gap: 10px;
      height: 86px;
      padding: 0 12px 6px;
      border-bottom: 6px solid #8f7c66;
      margin-bottom: 12px;
      overflow: hidden;
    }
    .tray {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      min-height: 76px;
      padding: 10px;
      border-radius: 12px;
      background: rgba(0, 0, 0, 0.05);
      overflow-x: auto;
    }
    .prop {
      width: 52px;
      height: 52px;
      flex: 0 0 52px;
      cursor: grab;
      transition: transform 0.12s ease;
    }
    .prop.dragging { opacity: 0.55; transform: scale(1.08); }

    /* Парковка */
    .garages {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-bottom: 8px;
    }
    .garage {
      height: 72px;
      border-radius: 12px;
      border: 2px dashed var(--line);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      gap: 4px;
      background: rgba(255, 255, 255, 0.16);
    }
    .queue-box {
      display: flex;
      gap: 10px;
      align-items: center;
      justify-content: center;
      padding: 10px;
      border-radius: 12px;
      background: rgba(0, 0, 0, 0.06);
      margin-top: 8px;
      min-height: 74px;
    }

    /* Соединения */
    .connect-wrap { position: relative; }
    .connect-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 28px 68px;
      position: relative;
      z-index: 2;
      padding: 8px 4px;
    }
    .node {
      height: 74px;
      border-radius: 14px;
      border: 2px solid var(--line);
      background: var(--tile);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }
    .node.matched { border-color: var(--accent); background: rgba(108, 122, 99, 0.18); }
    .node.hint { border-style: dashed; border-color: var(--accent); }
    .shake { animation: springShake 0.22s ease; }
    @keyframes springShake {
      0%, 100% { transform: translateX(0); }
      30% { transform: translateX(-4px); }
      70% { transform: translateX(4px); }
    }
    svg.wires {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 3;
    }

    /* Модалка настроек */
    .backdrop {
      position: fixed;
      inset: 0;
      background: rgba(20, 18, 16, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
    }
    .backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 400px;
      background: var(--bg);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .row { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  </style>
</head>
<body data-theme="cream">
  <div class="soft-dim" id="softDim"></div>

  <header>
    <nav class="nav" id="nav">
      <button data-mode="shelves" class="active">Полочки</button>
      <button data-mode="parking">Парковка</button>
      <button data-mode="connect">Соединения</button>
      <button data-mode="paths">Траектории</button>
      <button data-mode="sand">Песок</button>
      <button data-mode="board">Доска</button>
    </nav>
    <div class="top-actions">
      <button id="rainBtn" aria-pressed="false" title="Шум дождя">🌧 Дождь</button>
      <button id="settingsBtn" title="Удерживайте 2 сек или введите PIN 1234">⚙</button>
    </div>
  </header>

  <main>
    <section class="stage" id="stage"></section>
  </main>

  <div class="backdrop" id="settingsBackdrop">
    <div class="modal">
      <div class="row">
        <strong>Настройки взрослого</strong>
        <button id="closeSettings">Закрыть</button>
      </div>
      <div id="pinGate">
        <p class="hint">Введите PIN (по умолчанию 1234) или удерживайте ⚙ 2 сек.</p>
        <div class="row">
          <input id="pinInput" type="password" inputmode="numeric" placeholder="PIN" style="flex:1" />
          <button id="pinSubmit">Открыть</button>
        </div>
      </div>
      <div id="settingsBody" style="display:none; flex-direction:column; gap:12px;">
        <div class="row">
          <span>Контраст</span>
          <select id="themeSelect">
            <option value="cream">Мягкий крем</option>
            <option value="mid">Средний</option>
            <option value="graphite">Тёмный графит</option>
          </select>
        </div>
        <div class="row">
          <span>Мягкий экран</span>
          <input id="dimRange" type="range" min="0" max="0.35" step="0.05" value="0.1" />
        </div>
        <div class="row">
          <span>Громкость дождя</span>
          <input id="rainRange" type="range" min="0" max="0.35" step="0.05" value="0.15" />
        </div>
        <div class="row">
          <span>Отклик на ошибку</span>
          <select id="errMode">
            <option value="spring">Пружинка</option>
            <option value="fade">Тихое погасание</option>
          </select>
        </div>
        <hr style="width:100%; border:0; border-top:1px solid var(--line);" />
        <strong style="font-size:13px;">Supabase (опционально)</strong>
        <input id="sbUrl" type="text" placeholder="Project URL" />
        <input id="sbKey" type="password" placeholder="Anon / Publishable Key" />
        <div class="row">
          <button id="saveLocal">Сохранить</button>
          <button id="syncSupabase">Синхронизировать</button>
        </div>
        <p class="hint" id="sbStatus"></p>
      </div>
    </div>
  </div>

  <script>
    // --- Аудио (Web Audio API, без музыки) ---
    const AudioEngine = (() => {
      let ctx = null, rainSrc = null, rainGain = null, frictionGain = null, frictionFilter = null, stopTimer = null;
      function ensure() {
        if (!ctx) ctx = new (window.AudioContext || window.webkitAudioContext)();
        if (ctx.state === 'suspended') ctx.resume();
        if (!frictionGain) {
          const buf = ctx.createBuffer(1, ctx.sampleRate * 2, ctx.sampleRate);
          const d = buf.getChannelData(0);
          let last = 0;
          for (let i = 0; i < d.length; i++) {
            const w = Math.random() * 2 - 1;
            d[i] = (last + 0.08 * w) / 1.08;
            last = d[i];
          }
          const src = ctx.createBufferSource();
          src.buffer = buf; src.loop = true;
          frictionFilter = ctx.createBiquadFilter();
          frictionFilter.type = 'bandpass';
          frictionFilter.frequency.value = 1800;
          frictionFilter.Q.value = 0.7;
          frictionGain = ctx.createGain();
          frictionGain.gain.value = 0;
          src.connect(frictionFilter); frictionFilter.connect(frictionGain); frictionGain.connect(ctx.destination);
          src.start();
        }
      }
      function setRain(on, vol = 0.15) {
        const btn = document.getElementById('rainBtn');
        if (!on) {
          if (rainSrc) { rainSrc.stop(); rainSrc = null; rainGain = null; }
          btn.classList.remove('active'); btn.setAttribute('aria-pressed', 'false');
          return;
        }
        ensure();
        if (rainSrc) { setRainVol(vol); return; }
        const buf = ctx.createBuffer(1, ctx.sampleRate * 2, ctx.sampleRate);
        const d = buf.getChannelData(0);
        let last = 0;
        for (let i = 0; i < d.length; i++) {
          const w = Math.random() * 2 - 1;
          d[i] = (last + 0.04 * w) / 1.04;
          last = d[i];
        }
        rainSrc = ctx.createBufferSource();
        rainSrc.buffer = buf; rainSrc.loop = true;
        const lp = ctx.createBiquadFilter(); lp.type = 'lowpass'; lp.frequency.value = 900;
        rainGain = ctx.createGain(); rainGain.gain.value = vol;
        rainSrc.connect(lp); lp.connect(rainGain); rainGain.connect(ctx.destination);
        rainSrc.start();
        btn.classList.add('active'); btn.setAttribute('aria-pressed', 'true');
      }
      function setRainVol(vol) { if (rainGain) rainGain.gain.value = Number(vol); }
      function rub(kind) {
        ensure();
        frictionFilter.frequency.value = kind === 'sand' ? 2800 : 1400;
        frictionGain.gain.setTargetAtTime(kind === 'sand' ? 0.09 : 0.06, ctx.currentTime, 0.02);
        clearTimeout(stopTimer);
        stopTimer = setTimeout(() => frictionGain && frictionGain.gain.setTargetAtTime(0, ctx.currentTime, 0.06), 90);
      }
      function tap(freq = 320) {
        ensure();
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.type = 'sine'; o.frequency.value = freq;
        g.gain.setValueAtTime(0.05, ctx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.14);
        o.connect(g); g.connect(ctx.destination);
        o.start(); o.stop(ctx.currentTime + 0.15);
      }
      return { setRain, setRainVol, rub, tap };
    })();

    // --- Настройки ---
    const state = {
      theme: 'cream',
      dim: 0.1,
      rainOn: false,
      rainVol: 0.15,
      errMode: 'spring',
      sbUrl: '',
      sbKey: ''
    };
    function applyState() {
      document.body.dataset.theme = state.theme;
      document.getElementById('softDim').style.background = `rgba(255, 246, 224, ${state.dim})`;
      document.getElementById('themeSelect').value = state.theme;
      document.getElementById('dimRange').value = state.dim;
      document.getElementById('rainRange').value = state.rainVol;
      document.getElementById('errMode').value = state.errMode;
      document.getElementById('sbUrl').value = state.sbUrl;
      document.getElementById('sbKey').value = state.sbKey;
      AudioEngine.setRain(state.rainOn, state.rainVol);
    }
    try {
      const saved = JSON.parse(localStorage.getItem('qw_state') || 'null');
      if (saved) Object.assign(state, saved);
    } catch (_) {}
    applyState();

    document.getElementById('rainBtn').addEventListener('click', () => {
      state.rainOn = !state.rainOn;
      AudioEngine.setRain(state.rainOn, state.rainVol);
      localStorage.setItem('qw_state', JSON.stringify(state));
    });

    const backdrop = document.getElementById('settingsBackdrop');
    const pinGate = document.getElementById('pinGate');
    const settingsBody = document.getElementById('settingsBody');
    function openSettings(unlocked) {
      backdrop.classList.add('open');
      pinGate.style.display = unlocked ? 'none' : 'block';
      settingsBody.style.display = unlocked ? 'flex' : 'none';
    }
    let holdT = null;
    const sBtn = document.getElementById('settingsBtn');
    sBtn.addEventListener('pointerdown', () => { holdT = setTimeout(() => openSettings(true), 2000); });
    ['pointerup', 'pointerleave', 'pointercancel'].forEach(ev => sBtn.addEventListener(ev, () => clearTimeout(holdT)));
    document.getElementById('pinSubmit').addEventListener('click', () => {
      if (document.getElementById('pinInput').value === '1234') openSettings(true);
    });
    document.getElementById('closeSettings').addEventListener('click', () => backdrop.classList.remove('open'));
    document.getElementById('saveLocal').addEventListener('click', () => {
      state.theme = document.getElementById('themeSelect').value;
      state.dim = Number(document.getElementById('dimRange').value);
      state.rainVol = Number(document.getElementById('rainRange').value);
      state.errMode = document.getElementById('errMode').value;
      state.sbUrl = document.getElementById('sbUrl').value.trim();
      state.sbKey = document.getElementById('sbKey').value.trim();
      localStorage.setItem('qw_state', JSON.stringify(state));
      applyState();
      document.getElementById('sbStatus').textContent = 'Сохранено локально.';
    });
    document.getElementById('syncSupabase').addEventListener('click', async () => {
      const status = document.getElementById('sbStatus');
      if (!state.sbUrl || !state.sbKey) { status.textContent = 'Укажите URL и Key.'; return; }
      try {
        const res = await fetch(`${state.sbUrl}/rest/v1/`, { headers: { apikey: state.sbKey } });
        status.textContent = res.ok ? 'Соединение с Supabase проверено.' : 'Проверьте ключи и RLS.';
      } catch (_) {
        status.textContent = 'Нет сети или неверный URL.';
      }
    });

    // --- Иконки без лиц и животных ---
    const ICONS = {
      cup: '<rect x="12" y="18" width="28" height="26" rx="6" fill="#b56e54"/><path d="M40 23h8a6 6 0 0 1 0 12h-8" fill="none" stroke="#b56e54" stroke-width="5"/>',
      saucer: '<ellipse cx="30" cy="40" rx="22" ry="7" fill="#9c7e63"/><rect x="17" y="20" width="26" height="17" rx="4" fill="#c7a98b"/>',
      spoon: '<ellipse cx="20" cy="24" rx="9" ry="12" fill="#8b949c"/><rect x="18" y="34" width="5" height="20" rx="2" fill="#8b949c"/>',
      bowl: '<path d="M10 24h40c0 14-9 22-20 22S10 38 10 24z" fill="#7c8f73"/>',
      soap: '<rect x="12" y="22" width="36" height="20" rx="9" fill="#9ab0a8"/>',
      dish: '<rect x="8" y="36" width="44" height="10" rx="5" fill="#786d60"/>',
      book: '<rect x="14" y="12" width="32" height="38" rx="4" fill="#6e8599"/><rect x="14" y="12" width="7" height="38" fill="#4e6273"/>',
      bookmark: '<path d="M20 12h20v38l-10-8-10 8z" fill="#b8845c"/>',
      key: '<circle cx="20" cy="30" r="9" fill="#b8985c"/><rect x="28" y="27" width="22" height="6" rx="2" fill="#b8985c"/><rect x="40" y="33" width="4" height="9" fill="#b8985c"/>',
      lock: '<rect x="16" y="26" width="28" height="24" rx="5" fill="#6d665d"/><path d="M22 26v-7a8 8 0 0 1 16 0v7" fill="none" stroke="#6d665d" stroke-width="5"/>',
      umbrella: '<path d="M10 32a20 20 0 0 1 40 0z" fill="#6e8599"/><path d="M30 32v16a5 5 0 0 1-10 0" fill="none" stroke="#5b544c" stroke-width="4"/>',
      drops: '<path d="M20 16c5 8 7 12 7 16a7 7 0 0 1-14 0c0-4 2-8 7-16zm22 10c4 6 5 9 5 12a5 5 0 0 1-10 0c0-3 1-6 5-12z" fill="#7c98ab"/>',
      sock: '<path d="M22 12h12v24l11 5-4 10-19-8z" fill="#b56e54"/>',
      hat: '<path d="M14 40h32l-4-20H18z" fill="#7c8f73"/><rect x="10" y="39" width="40" height="7" rx="3" fill="#63735b"/>',
      scarf: '<rect x="12" y="20" width="36" height="10" rx="5" fill="#b8845c"/><rect x="34" y="26" width="10" height="24" rx="5" fill="#9e6d49"/>',
      pencil: '<path d="M14 44l30-30 6 6-30 30-9 3z" fill="#c79b5b"/>',
      paper: '<rect x="14" y="10" width="32" height="42" rx="3" fill="#f3efe7"/>',
      envelope: '<rect x="10" y="16" width="40" height="28" rx="4" fill="#c7a98b"/><path d="M10 18l20 15 20-15" fill="none" stroke="#7d6956" stroke-width="3"/>',
      stamp: '<rect x="16" y="14" width="28" height="32" rx="3" fill="#7c8f73"/>',
      teapot: '<ellipse cx="30" cy="36" rx="16" ry="12" fill="#8b6f5c"/><path d="M14 34l-7-6 5 12z" fill="#8b6f5c"/>',
      bread: '<rect x="10" y="26" width="40" height="18" rx="7" fill="#b8845c"/>',
      board: '<rect x="8" y="42" width="44" height="8" rx="3" fill="#7d654d"/>',
      tree: '<rect x="26" y="34" width="8" height="18" fill="#7d654d"/><circle cx="30" cy="24" r="14" fill="#6c7a63"/>',
      leaf: '<path d="M16 42C18 22 34 14 46 14c0 14-8 30-30 28z" fill="#7c8f73"/>',
      cloud: '<rect x="12" y="26" width="36" height="16" rx="8" fill="#9aa5ad"/><circle cx="24" cy="24" r="10" fill="#9aa5ad"/>',
      acorn: '<ellipse cx="30" cy="36" rx="11" ry="14" fill="#b8845c"/><rect x="17" y="20" width="26" height="8" rx="4" fill="#7d654d"/>',
      branch: '<path d="M10 42L48 20M28 31l8 12M36 27l4-11" stroke="#7d654d" stroke-width="5" stroke-linecap="round"/>',
      moon: '<path d="M38 14a18 18 0 1 0 0 32 14 14 0 0 1 0-32z" fill="#cbb074"/>',
      star: '<polygon points="30,10 35,24 50,24 38,33 42,48 30,39 18,48 22,33 10,24 25,24" fill="#cbb074"/>',
      hanger: '<path d="M10 40h40L30 24zm20-16a5 5 0 1 1 5-5" fill="none" stroke="#6d665d" stroke-width="4"/>',
      coat: '<path d="M18 14h24l8 36H10z" fill="#6e8599"/>',
      lid: '<rect x="12" y="26" width="36" height="9" rx="4" fill="#8b949c"/><rect x="25" y="20" width="10" height="6" rx="2" fill="#5e656c"/>',
      pot: '<rect x="14" y="24" width="32" height="24" rx="4" fill="#787f85"/>',
      boot: '<path d="M20 12h12v24l14 6-3 10-23-8z" fill="#7d654d"/>',
      watering: '<rect x="18" y="24" width="24" height="22" rx="4" fill="#7c98ab"/><path d="M42 30l12-8v8z" fill="#7c98ab"/>',
      flower: '<circle cx="30" cy="24" r="9" fill="#c79b5b"/><rect x="28" y="33" width="4" height="19" fill="#6c7a63"/>',
      pillow: '<rect x="10" y="20" width="40" height="22" rx="9" fill="#d9cfc0"/>',
      blanket: '<rect x="12" y="16" width="36" height="30" rx="6" fill="#7c8f73"/>',
      brush: '<rect x="24" y="10" width="12" height="16" rx="3" fill="#e8e3da"/><rect x="27" y="26" width="6" height="26" rx="2" fill="#7c98ab"/>',
      jar: '<rect x="16" y="18" width="28" height="30" rx="5" fill="#7c8f73"/><rect x="19" y="12" width="22" height="6" rx="2" fill="#6d665d"/>',
      shovel: '<rect x="27" y="10" width="6" height="24" fill="#7d654d"/><path d="M18 34h24l-5 18H23z" fill="#8b949c"/>',
      bucket: '<path d="M16 18h28l-4 32H20z" fill="#6e8599"/>'
    };
    const svgIcon = (key, cls = 'prop') => `<svg viewBox="0 0 60 60" class="${cls}">${ICONS[key] || '<circle cx="30" cy="30" r="18" fill="#888"/>'}</svg>`;

    const stage = document.getElementById('stage');
    const navBtns = [...document.querySelectorAll('#nav button')];

    // --- 1. Полочки (строго 1 ряд, без карточек, drag-and-drop) ---
    function renderShelves() {
      const types = ['cup', 'jar', 'book'];
      stage.innerHTML = `
        <div class="toolbar"><button id="shReset">Новый набор</button></div>
        <p class="hint">Зажми предмет и перетащи его на полку такого же вида (один ряд).</p>
        <div class="shelf" data-type="cup"></div>
        <div class="shelf" data-type="jar"></div>
        <div class="shelf" data-type="book"></div>
        <div class="tray" id="shelfTray"></div>
      `;
      const tray = document.getElementById('shelfTray');
      const items = [...types, ...types, ...types, ...types].sort(() => Math.random() - 0.5);
      items.forEach((t, i) => {
        const wrap = document.createElement('div');
        wrap.innerHTML = svgIcon(t, 'prop');
        const el = wrap.firstElementChild;
        el.dataset.type = t; el.dataset.id = i;
        tray.appendChild(el);
      });
      let dragged = null;
      stage.addEventListener('pointerdown', e => {
        const el = e.target.closest('.prop');
        if (!el) return;
        dragged = el; el.classList.add('dragging'); el.setPointerCapture(e.pointerId);
        AudioEngine.tap(280);
      });
      stage.addEventListener('pointerup', e => {
        if (!dragged) return;
        dragged.classList.remove('dragging');
        const target = document.elementFromPoint(e.clientX, e.clientY)?.closest('.shelf, .tray');
        if (target) {
          if (target.classList.contains('tray')) {
            target.appendChild(dragged);
          } else if (target.dataset.type === dragged.dataset.type && target.children.length < 7) {
            target.appendChild(dragged);
            AudioEngine.tap(420);
          }
        }
        dragged = null;
      });
      document.getElementById('shReset').onclick = renderShelves;
    }

    // --- 2. Парковка (4 гаража, очередь, ведение по трассе) ---
    function renderParking() {
      const palette = [
        { key: 'terra', name: 'Терракота', hex: '#b56e54' },
        { key: 'sage', name: 'Шалфей', hex: '#7c8f73' },
        { key: 'blue', name: 'Синий', hex: '#6e8599' },
        { key: 'ochre', name: 'Охра', hex: '#c79b5b' }
      ];
      stage.innerHTML = `
        <div class="toolbar"><button id="pkReset">Новые машины</button></div>
        <p class="hint">Зажми первую машинку в очереди и проведи в гараж того же цвета.</p>
        <div class="garages">
          ${palette.map(p => `<div class="garage" data-color="${p.key}" style="border-color:${p.hex}"><span style="width:18px;height:10px;border-radius:3px;background:${p.hex}"></span>${p.name}</div>`).join('')}
        </div>
        <canvas id="roadCanvas" width="900" height="190" style="width:100%;border-radius:12px;background:rgba(0,0,0,0.06);"></canvas>
        <div class="queue-box" id="queueBox"></div>
      `;
      const canvas = document.getElementById('roadCanvas');
      const ctx = canvas.getContext('2d');
      const qBox = document.getElementById('queueBox');
      const queue = [...palette, ...palette].sort(() => Math.random() - 0.5);
      let activeCar = null, pointerPos = null;

      function carSvg(hex) {
        return `<svg viewBox="0 0 80 46" width="76" height="44"><rect x="10" y="18" width="60" height="16" rx="6" fill="${hex}"/><path d="M22 18l8-10h20l8 10z" fill="${hex}"/><circle cx="24" cy="36" r="6" fill="#333"/><circle cx="56" cy="36" r="6" fill="#333"/></svg>`;
      }
      function drawRoad() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.strokeStyle = 'rgba(120,112,102,0.45)';
        ctx.lineWidth = 14; ctx.lineCap = 'round';
        const centers = [112, 337, 562, 787];
        centers.forEach(x => {
          ctx.beginPath(); ctx.moveTo(450, 185); ctx.quadraticCurveTo(x, 105, x, 8); ctx.stroke();
        });
        if (activeCar && pointerPos) {
          ctx.strokeStyle = activeCar.hex; ctx.lineWidth = 6;
          ctx.beginPath(); ctx.moveTo(450, 185); ctx.lineTo(pointerPos.x, pointerPos.y); ctx.stroke();
        }
      }
      function renderQueue() {
        qBox.innerHTML = '';
        queue.forEach((c, idx) => {
          const d = document.createElement('div');
          d.innerHTML = carSvg(c.hex);
          d.style.opacity = idx === 0 ? '1' : '0.55';
          d.style.cursor = idx === 0 ? 'grab' : 'default';
          if (idx === 0) {
            d.addEventListener('pointerdown', e => {
              activeCar = c; d.setPointerCapture(e.pointerId); drawRoad();
            });
            d.addEventListener('pointermove', e => {
              if (!activeCar) return;
              const r = canvas.getBoundingClientRect();
              pointerPos = { x: (e.clientX - r.left) * (canvas.width / r.width), y: (e.clientY - r.top) * (canvas.height / r.height) };
              drawRoad();
            });
            d.addEventListener('pointerup', e => {
              if (!activeCar) return;
              const target = document.elementFromPoint(e.clientX, e.clientY)?.closest('.garage');
              if (target && target.dataset.color === activeCar.key) {
                const badge = document.createElement('div');
                badge.innerHTML = carSvg(activeCar.hex);
                target.appendChild(badge);
                queue.shift();
                AudioEngine.tap(460);
                renderQueue();
              } else {
                AudioEngine.tap(210);
              }
              activeCar = null; pointerPos = null; drawRoad();
            });
          }
          qBox.appendChild(d);
        });
      }
      drawRoad(); renderQueue();
      document.getElementById('pkReset').onclick = renderParking;
    }

    // --- 3. Соединения (6 наборов, иконки, толстая верёвочка) ---
    const PAIR_SETS = [
      { title: 'Утро и дом', pairs: [['cup', 'saucer'], ['spoon', 'bowl'], ['soap', 'dish'], ['book', 'bookmark']] },
      { title: 'На прогулку', pairs: [['key', 'lock'], ['umbrella', 'drops'], ['sock', 'hat'], ['hat', 'scarf']] },
      { title: 'Тихая природа', pairs: [['tree', 'leaf'], ['cloud', 'drops'], ['acorn', 'branch'], ['moon', 'star']] },
      { title: 'За столом', pairs: [['pencil', 'paper'], ['envelope', 'stamp'], ['teapot', 'cup'], ['bread', 'board']] },
      { title: 'Порядок вокруг', pairs: [['hanger', 'coat'], ['lid', 'pot'], ['boot', 'sock'], ['watering', 'flower']] },
      { title: 'Мелочи и быт', pairs: [['pillow', 'blanket'], ['brush', 'jar'], ['jar', 'lid'], ['shovel', 'bucket']] }
    ];
    function renderConnect() {
      let setIdx = 0;
      function drawSet() {
        const set = PAIR_SETS[setIdx];
        const left = set.pairs.map(p => p[0]);
        const right = [...set.pairs.map(p => p[1])].sort(() => Math.random() - 0.5);
        const matched = new Set();
        const fails = {};
        let activeLeft = null;

        stage.innerHTML = `
          <div class="toolbar" id="setBar">
            ${PAIR_SETS.map((s, i) => `<button data-i="${i}" class="${i === setIdx ? 'active' : ''}">${s.title}</button>`).join('')}
          </div>
          <p class="hint">Нажми левую иконку и потяни толстую верёвочку к паре справа.</p>
          <div class="connect-wrap" id="cw">
            <svg class="wires" id="wires"></svg>
            <div class="connect-grid">
              <div style="display:flex;flex-direction:column;gap:14px;">
                ${left.map(k => `<div class="node" data-side="L" data-key="${k}">${svgIcon(k, 'prop')}</div>`).join('')}
              </div>
              <div style="display:flex;flex-direction:column;gap:14px;">
                ${right.map(k => `<div class="node" data-side="R" data-key="${k}">${svgIcon(k, 'prop')}</div>`).join('')}
              </div>
            </div>
          </div>
        `;
        const cw = document.getElementById('cw');
        const wires = document.getElementById('wires');
        const pairMap = Object.fromEntries(set.pairs);

        function centerOf(el) {
          const r = el.getBoundingClientRect(), cr = cw.getBoundingClientRect();
          return { x: r.left + r.width / 2 - cr.left, y: r.top + r.height / 2 - cr.top };
        }
        function redraw(tempEnd = null) {
          const r = cw.getBoundingClientRect();
          wires.setAttribute('viewBox', `0 0 ${r.width} ${r.height}`);
          let html = '';
          matched.forEach(lk => {
            const lEl = cw.querySelector(`.node[data-side="L"][data-key="${lk}"]`);
            const rEl = cw.querySelector(`.node[data-side="R"][data-key="${pairMap[lk]}"]`);
            if (!lEl || !rEl) return;
            const a = centerOf(lEl), b = centerOf(rEl);
            html += `<line x1="${a.x}" y1="${a.y}" x2="${b.x}" y2="${b.y}" stroke="#6c7a63" stroke-width="14" stroke-linecap="round"/>`;
          });
          if (activeLeft && tempEnd) {
            const a = centerOf(activeLeft);
            html += `<line x1="${a.x}" y1="${a.y}" x2="${tempEnd.x}" y2="${tempEnd.y}" stroke="#9a8f7e" stroke-width="14" stroke-linecap="round"/>`;
          }
          wires.innerHTML = html;
        }
        cw.addEventListener('pointerdown', e => {
          const n = e.target.closest('.node[data-side="L"]');
          if (!n || matched.has(n.dataset.key)) return;
          activeLeft = n; n.setPointerCapture(e.pointerId);
        });
        cw.addEventListener('pointermove', e => {
          if (!activeLeft) return;
          const r = cw.getBoundingClientRect();
          redraw({ x: e.clientX - r.left, y: e.clientY - r.top });
        });
        cw.addEventListener('pointerup', e => {
          if (!activeLeft) return;
          const lk = activeLeft.dataset.key;
          const target = document.elementFromPoint(e.clientX, e.clientY)?.closest('.node[data-side="R"]');
          if (target && pairMap[lk] === target.dataset.key) {
            matched.add(lk);
            activeLeft.classList.add('matched');
            target.classList.add('matched');
            AudioEngine.tap(480);
          } else {
            fails[lk] = (fails[lk] || 0) + 1;
            const el = target || activeLeft;
            if (state.errMode === 'spring') { el.classList.add('shake'); setTimeout(() => el.classList.remove('shake'), 240); }
            if (fails[lk] >= 2) {
              const hintR = cw.querySelector(`.node[data-side="R"][data-key="${pairMap[lk]}"]`);
              if (hintR) hintR.classList.add('hint');
            }
            AudioEngine.tap(220);
          }
          activeLeft = null; redraw();
        });
        document.querySelectorAll('#setBar button').forEach(b => b.onclick = () => { setIdx = Number(b.dataset.i); drawSet(); });
        requestAnimationFrame(() => redraw());
      }
      drawSet();
    }

    // --- 4. Траектории (бегунок + постоянный след) ---
    function renderPaths() {
      const shapes = ['line', 'wave', 'zigzag', 'oval', 'spiral', 'dots'];
      const names = { line: 'Прямая', wave: 'Волна', zigzag: 'Зигзаг', oval: 'Овал', spiral: 'Спираль', dots: 'Точки' };
      let shape = 'wave';
      stage.innerHTML = `
        <div class="toolbar" id="pBar">
          ${shapes.map(s => `<button data-s="${s}" class="${s === shape ? 'active' : ''}">${names[s]}</button>`).join('')}
          <button id="pClear">Очистить</button>
        </div>
        <p class="hint">Зажми кружок и веди по линии — след остаётся на экране.</p>
        <canvas id="pCanvas" width="900" height="400" style="width:100%;border-radius:12px;background:var(--board);"></canvas>
      `;
      const c = document.getElementById('pCanvas'), ctx = c.getContext('2d');
      let pts = [], idx = 0, dragging = false;

      function buildPts() {
        pts = [];
        if (shape === 'line') for (let x = 80; x <= 820; x += 14) pts.push({ x, y: 200 });
        if (shape === 'wave') for (let x = 80; x <= 820; x += 14) pts.push({ x, y: 200 + Math.sin(x / 75) * 80 });
        if (shape === 'zigzag') for (let i = 0; i <= 54; i++) { const x = 80 + i * 13.7; pts.push({ x, y: 200 + (i % 12 < 6 ? -55 : 55) }); }
        if (shape === 'oval') for (let a = 0; a <= Math.PI * 2; a += 0.08) pts.push({ x: 450 + Math.cos(a) * 280, y: 200 + Math.sin(a) * 115 });
        if (shape === 'spiral') for (let a = 0; a <= Math.PI * 5; a += 0.1) { const r = 24 + a * 14; pts.push({ x: 450 + Math.cos(a) * r, y: 200 + Math.sin(a) * r }); }
        if (shape === 'dots') [[150, 260], [300, 130], [450, 260], [600, 130], [750, 260]].forEach(([x, y]) => pts.push({ x, y }));
        idx = 0;
      }
      function draw() {
        ctx.clearRect(0, 0, c.width, c.height);
        ctx.strokeStyle = 'rgba(236,230,220,0.25)'; ctx.lineWidth = 18; ctx.lineCap = 'round';
        ctx.beginPath(); pts.forEach((p, i) => i ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)); ctx.stroke();
        if (idx > 0) {
          ctx.strokeStyle = '#dfd8ca'; ctx.lineWidth = 12;
          ctx.beginPath(); pts.slice(0, idx + 1).forEach((p, i) => i ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)); ctx.stroke();
        }
        const cur = pts[idx];
        ctx.fillStyle = '#96a88a'; ctx.beginPath(); ctx.arc(cur.x, cur.y, 18, 0, Math.PI * 2); ctx.fill();
      }
      buildPts(); draw();
      c.addEventListener('pointerdown', e => {
        const r = c.getBoundingClientRect();
        const x = (e.clientX - r.left) * (c.width / r.width), y = (e.clientY - r.top) * (c.height / r.height);
        if (Math.hypot(x - pts[idx].x, y - pts[idx].y) < 46) dragging = true;
      });
      c.addEventListener('pointermove', e => {
        if (!dragging) return;
        const r = c.getBoundingClientRect();
        const x = (e.clientX - r.left) * (c.width / r.width), y = (e.clientY - r.top) * (c.height / r.height);
        let best = idx, bd = Infinity;
        for (let i = idx; i < Math.min(pts.length, idx + 10); i++) {
          const d = Math.hypot(x - pts[i].x, y - pts[i].y);
          if (d < bd) { bd = d; best = i; }
        }
        if (bd < 85 && best !== idx) { idx = best; AudioEngine.rub('chalk'); draw(); }
      });
      ['pointerup', 'pointercancel'].forEach(ev => c.addEventListener(ev, () => dragging = false));
      document.querySelectorAll('#pBar button[data-s]').forEach(b => b.onclick = () => {
        shape = b.dataset.s;
        document.querySelectorAll('#pBar button[data-s]').forEach(x => x.classList.toggle('active', x === b));
        buildPts(); draw();
      });
      document.getElementById('pClear').onclick = () => { idx = 0; draw(); };
    }

    // --- 5. Хрустальный песок ---
    function renderSand() {
      stage.innerHTML = `
        <div class="toolbar"><button id="sandReset">Разровнять</button></div>
        <p class="hint">Проводи пальцем — мелкие песчинки мягко сдвигаются и переливаются.</p>
        <canvas id="sandCanvas" width="900" height="410" style="width:100%;border-radius:12px;"></canvas>
      `;
      const c = document.getElementById('sandCanvas'), ctx = c.getContext('2d');
      const grains = [];
      for (let i = 0; i < 2600; i++) {
        grains.push({
          x: Math.random() * c.width,
          y: Math.random() * c.height,
          r: 0.9 + Math.random() * 1.4,
          tone: Math.random()
        });
      }
      function draw() {
        ctx.fillStyle = getComputedStyle(document.body).getPropertyValue('--sand').trim() || '#dfd3be';
        ctx.fillRect(0, 0, c.width, c.height);
        for (const g of grains) {
          ctx.fillStyle = g.tone > 0.92 ? 'rgba(255,252,242,0.7)' : g.tone > 0.5 ? 'rgba(198,178,148,0.45)' : 'rgba(145,126,100,0.35)';
          ctx.fillRect(g.x, g.y, g.r, g.r);
        }
      }
      draw();
      let down = false;
      c.addEventListener('pointerdown', () => down = true);
      ['pointerup', 'pointercancel', 'pointerleave'].forEach(ev => c.addEventListener(ev, () => down = false));
      c.addEventListener('pointermove', e => {
        if (!down) return;
        const r = c.getBoundingClientRect();
        const x = (e.clientX - r.left) * (c.width / r.width), y = (e.clientY - r.top) * (c.height / r.height);
        for (const g of grains) {
          const dx = g.x - x, dy = g.y - y, d = Math.hypot(dx, dy);
          if (d < 44 && d > 0.1) { g.x += (dx / d) * 3.2; g.y += (dy / d) * 3.2; }
        }
        AudioEngine.rub('sand'); draw();
      });
      document.getElementById('sandReset').onclick = renderSand;
    }

    // --- 6. Меловая доска ---
    function renderBoard() {
      stage.innerHTML = `
        <div class="toolbar"><button id="bClear">Стереть</button></div>
        <p class="hint">Спокойное рисование мелом с тихим шуршанием.</p>
        <canvas id="bCanvas" width="900" height="410" style="width:100%;border-radius:12px;background:var(--board);"></canvas>
      `;
      const c = document.getElementById('bCanvas'), ctx = c.getContext('2d');
      ctx.lineCap = 'round'; ctx.lineWidth = 8; ctx.strokeStyle = '#e6e0d3';
      let down = false, last = null;
      c.addEventListener('pointerdown', e => {
        down = true;
        const r = c.getBoundingClientRect();
        last = { x: (e.clientX - r.left) * (c.width / r.width), y: (e.clientY - r.top) * (c.height / r.height) };
      });
      c.addEventListener('pointermove', e => {
        if (!down || !last) return;
        const r = c.getBoundingClientRect();
        const cur = { x: (e.clientX - r.left) * (c.width / r.width), y: (e.clientY - r.top) * (c.height / r.height) };
        ctx.beginPath(); ctx.moveTo(last.x, last.y); ctx.lineTo(cur.x, cur.y); ctx.stroke();
        last = cur; AudioEngine.rub('chalk');
      });
      ['pointerup', 'pointercancel'].forEach(ev => c.addEventListener(ev, () => { down = false; last = null; }));
      document.getElementById('bClear').onclick = () => ctx.clearRect(0, 0, c.width, c.height);
    }

    const MODES = { shelves: renderShelves, parking: renderParking, connect: renderConnect, paths: renderPaths, sand: renderSand, board: renderBoard };
    navBtns.forEach(b => b.addEventListener('click', () => {
      navBtns.forEach(x => x.classList.toggle('active', x === b));
      MODES[b.dataset.mode]();
    }));
    renderShelves();
  </script>
</body>
</html>
