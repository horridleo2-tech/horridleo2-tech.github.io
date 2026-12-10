<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GAME LOBBY // App Store Arcade</title>
  <style>
    :root {
      --bg: #090b10;
      --card: rgba(23, 28, 43, 0.86);
      --border: rgba(255, 255, 255, 0.11);
      --text: #f5f7ff;
      --muted: #98a4bf;
      --blue: #0a84ff;
      --blue-hover: #3399ff;
      --cyan: #38e4ff;
      --green: #30d158;
      --pink: #ff375f;
      --gold: #ffd60a;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', 'Malgun Gothic', 'Segoe UI', sans-serif;
      overflow: hidden;
    }

    #lobby-view {
      position: fixed;
      inset: 0;
      overflow-y: auto;
      padding: 22px 18px 48px;
      background:
        radial-gradient(circle at 14% 10%, rgba(10, 132, 255, 0.22), transparent 40%),
        radial-gradient(circle at 86% 16%, rgba(255, 55, 95, 0.16), transparent 42%),
        radial-gradient(circle at 50% 90%, rgba(48, 209, 88, 0.12), transparent 48%),
        linear-gradient(180deg, #090b10 0%, #0d121d 100%);
    }
    #lobby-view.hidden { display: none; }

    .store-wrap {
      max-width: 1140px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .store-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 14px;
      flex-wrap: wrap;
      padding-bottom: 16px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .store-brand { display: flex; align-items: center; gap: 14px; }
    .store-logo-icon {
      width: 48px; height: 48px;
      border-radius: 13px;
      background: linear-gradient(145deg, #0a84ff, #5e5ce6);
      display: grid; place-items: center;
      box-shadow: 0 10px 26px rgba(10, 132, 255, 0.35);
      flex-shrink: 0;
    }
    .store-kicker {
      font-size: 11px; font-weight: 800; letter-spacing: 1.6px;
      color: var(--cyan); text-transform: uppercase; margin-bottom: 2px;
    }
    .store-title { font-size: clamp(24px, 3.5vw, 34px); font-weight: 900; letter-spacing: -0.6px; line-height: 1.1; }

    .header-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .search-box { position: relative; display: flex; align-items: center; }
    .search-box input {
      width: min(220px, 60vw);
      padding: 9px 14px 9px 34px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.13);
      background: rgba(255, 255, 255, 0.07);
      color: #fff; font-size: 13.5px; outline: none;
    }
    .search-box input:focus { border-color: var(--blue); background: rgba(255, 255, 255, 0.12); }
    .search-box svg { position: absolute; left: 11px; opacity: 0.55; pointer-events: none; }

    .btn-share-open {
      padding: 9px 15px;
      border-radius: 12px;
      border: 1px solid rgba(56, 228, 255, 0.42);
      background: linear-gradient(135deg, rgba(10, 132, 255, 0.25), rgba(56, 228, 255, 0.16));
      color: #e6fbff;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .btn-share-open:hover { filter: brightness(1.15); }

    .live-conn-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 800;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: var(--muted);
    }
    .live-conn-pill.connected {
      background: rgba(48, 209, 88, 0.16);
      border-color: rgba(48, 209, 88, 0.45);
      color: #63e6be;
    }

    .category-bar { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
    .cat-pill {
      padding: 7px 14px; border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.12);
      background: rgba(255, 255, 255, 0.05);
      color: var(--muted); font-size: 13px; font-weight: 700; cursor: pointer;
    }
    .cat-pill:hover { color: #fff; background: rgba(255, 255, 255, 0.1); }
    .cat-pill.active {
      background: var(--blue); border-color: var(--blue); color: #fff;
      box-shadow: 0 4px 16px rgba(10, 132, 255, 0.35);
    }

    .hero-banner {
      border-radius: 24px; padding: 26px 28px;
      background: linear-gradient(125deg, rgba(16, 26, 48, 0.96) 0%, rgba(20, 34, 64, 0.88) 55%, rgba(10, 132, 255, 0.26) 100%);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 22px 50px rgba(0, 0, 0, 0.42);
      display: flex; justify-content: space-between; align-items: center; gap: 24px; flex-wrap: wrap;
    }
    .hero-left { flex: 1 1 360px; }
    .hero-tag {
      display: inline-block; font-size: 11px; font-weight: 800; letter-spacing: 1.3px;
      color: #64d2ff; background: rgba(100, 210, 255, 0.14);
      padding: 4px 10px; border-radius: 999px; margin-bottom: 10px;
    }
    .hero-title { font-size: clamp(24px, 3.2vw, 34px); font-weight: 900; letter-spacing: -0.5px; margin-bottom: 8px; }
    .hero-desc { font-size: 14px; color: #c6d2ea; line-height: 1.55; max-width: 580px; margin-bottom: 16px; }
    .hero-actions { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .hero-squircle { width: 108px; height: 108px; border-radius: 24px; box-shadow: 0 18px 40px rgba(0,0,0,0.45); overflow: hidden; flex-shrink: 0; }
    .hero-dots { display: flex; gap: 6px; margin-top: 14px; flex-wrap: wrap; }
    .hero-dot { width: 24px; height: 5px; border-radius: 999px; background: rgba(255,255,255,0.22); border: none; cursor: pointer; transition: all 0.2s; }
    .hero-dot.active { width: 38px; background: #fff; }

    .btn-primary-pill {
      background: var(--blue); color: #fff; border: none; border-radius: 999px;
      padding: 10px 22px; font-size: 14px; font-weight: 800; cursor: pointer;
      box-shadow: 0 8px 20px rgba(10, 132, 255, 0.35);
    }
    .btn-primary-pill:hover { background: var(--blue-hover); }
    .btn-secondary-pill {
      background: rgba(255,255,255,0.1); color: #fff; border: 1px solid rgba(255,255,255,0.14);
      border-radius: 999px; padding: 10px 18px; font-size: 13.5px; font-weight: 700; cursor: pointer;
    }
    .btn-secondary-pill:hover { background: rgba(255,255,255,0.16); }

    .section-head { display: flex; justify-content: space-between; align-items: baseline; }
    .section-head h2 { font-size: 20px; font-weight: 800; }
    .section-head span { font-size: 13px; color: var(--muted); font-weight: 600; }

    .apps-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 16px; }
    .app-card {
      background: var(--card); backdrop-filter: blur(16px);
      border: 1px solid var(--border); border-radius: 22px; padding: 18px;
      display: flex; flex-direction: column; justify-content: space-between; gap: 14px;
      transition: transform 0.18s, border-color 0.18s;
    }
    .app-card:hover { transform: translateY(-3px); border-color: rgba(255,255,255,0.24); }
    .app-top { display: flex; align-items: center; gap: 14px; }
    .app-icon { width: 68px; height: 68px; border-radius: 17px; overflow: hidden; flex-shrink: 0; box-shadow: 0 8px 20px rgba(0,0,0,0.38); }
    .app-meta { flex: 1; min-width: 0; }
    .app-name { font-size: 17px; font-weight: 800; color: #fff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .app-sub { font-size: 12.5px; color: var(--muted); margin-top: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .app-tags-inline { display: flex; gap: 6px; margin-top: 6px; flex-wrap: wrap; }
    .mini-chip { font-size: 10.5px; font-weight: 700; padding: 2px 7px; border-radius: 6px; background: rgba(255,255,255,0.08); color: #d7e2f8; }
    .mini-chip.ready { background: rgba(48,209,88,0.16); color: #63e6be; }
    .mini-chip.custom { background: rgba(255,214,10,0.16); color: #ffd60a; }

    .btn-get {
      background: rgba(10,132,255,0.16); color: #409cff; border: 1px solid rgba(10,132,255,0.35);
      border-radius: 999px; padding: 7px 18px; font-size: 13px; font-weight: 800; cursor: pointer; flex-shrink: 0;
    }
    .btn-get:hover { background: var(--blue); color: #fff; border-color: var(--blue); }

    .app-metrics {
      display: grid; grid-template-columns: repeat(3, 1fr);
      background: rgba(0,0,0,0.24); border-radius: 14px; padding: 9px 6px; text-align: center;
    }
    .metric-cell { display: flex; flex-direction: column; gap: 2px; border-right: 1px solid rgba(255,255,255,0.08); }
    .metric-cell:last-child { border-right: none; }
    .metric-val { font-size: 13px; font-weight: 800; color: #fff; }
    .metric-lbl { font-size: 10px; font-weight: 700; color: var(--muted); }
    .app-summary { font-size: 13px; color: #c2cde2; line-height: 1.5; }
    .app-footer { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .info-link { background: none; border: none; color: #64d2ff; font-size: 12.5px; font-weight: 700; cursor: pointer; }
    .info-link:hover { text-decoration: underline; }
    .btn-card-mini {
      background: rgba(255,255,255,0.07); border: 1px solid rgba(255,255,255,0.12);
      color: #d6e2fa; border-radius: 8px; padding: 4px 9px; font-size: 11px; font-weight: 700; cursor: pointer;
    }
    .btn-card-mini:hover { background: rgba(255,255,255,0.16); color: #fff; }

    /* Modals */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 70;
      background: rgba(5,7,12,0.8); backdrop-filter: blur(10px);
      display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }

    .modal-sheet {
      width: min(600px, 95vw); max-height: 90vh; overflow-y: auto;
      background: #141926; border: 1px solid rgba(255,255,255,0.14); border-radius: 26px; padding: 24px;
      box-shadow: 0 28px 70px rgba(0,0,0,0.62);
    }
    .detail-head { display: flex; gap: 16px; align-items: center; margin-bottom: 18px; }
    .detail-section { margin-top: 16px; padding-top: 14px; border-top: 1px solid rgba(255,255,255,0.08); }
    .detail-section h4 { font-size: 12.5px; font-weight: 800; color: var(--muted); margin-bottom: 8px; text-transform: uppercase; letter-spacing: 0.8px; }
    .detail-section p, .detail-section li { font-size: 13.5px; color: #d7e0f2; line-height: 1.55; }
    .detail-section ul { padding-left: 18px; display: flex; flex-direction: column; gap: 5px; }

    /* Share / Add Game Modal */
    .share-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin: 14px 0 16px; }
    .share-tab {
      padding: 10px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.12);
      background: rgba(255,255,255,0.05); color: var(--muted); font-size: 13px; font-weight: 800; cursor: pointer;
    }
    .share-tab.active { background: var(--blue); border-color: var(--blue); color: #fff; }
    .share-pane { display: none; flex-direction: column; gap: 12px; }
    .share-pane.active { display: flex; }

    .drop-zone {
      border: 2px dashed rgba(56, 228, 255, 0.45);
      border-radius: 16px;
      padding: 20px 14px;
      text-align: center;
      background: rgba(56, 228, 255, 0.05);
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
    }
    .drop-zone:hover, .drop-zone.over { background: rgba(56, 228, 255, 0.14); border-color: var(--cyan); }

    .field-label { font-size: 12px; font-weight: 800; color: var(--muted); margin-bottom: 4px; display: block; }
    .form-input, .form-select, .form-textarea {
      width: 100%; padding: 10px 12px; border-radius: 11px;
      border: 1px solid rgba(255,255,255,0.14); background: rgba(9,13,22,0.85);
      color: #fff; font-size: 13px; outline: none; font-family: inherit;
    }
    .form-textarea { min-height: 110px; resize: vertical; font-family: monospace; font-size: 12px; }
    .form-row { display: grid; grid-template-columns: 1fr 140px; gap: 10px; }

    .p2p-box {
      background: rgba(9, 13, 22, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 16px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .p2p-code-big {
      font-size: 26px; font-weight: 900; letter-spacing: 5px;
      color: var(--gold); font-family: monospace;
    }
    .p2p-row { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }

    /* Drop Overlay across whole lobby */
    #drop-overlay {
      position: fixed; inset: 0; z-index: 95;
      background: rgba(10, 132, 255, 0.25); backdrop-filter: blur(8px);
      border: 4px dashed var(--cyan);
      display: none; align-items: center; justify-content: center;
      font-size: 22px; font-weight: 900; color: #fff; text-align: center; padding: 20px;
      pointer-events: none;
    }
    #drop-overlay.show { display: flex; }

    /* Player Viewport Shell */
    #player-shell { position: fixed; inset: 0; z-index: 50; display: none; flex-direction: column; background: #000; }
    #player-shell.active { display: flex; }
    .system-bar {
      height: 42px; background: rgba(13,17,27,0.96); border-bottom: 1px solid rgba(255,255,255,0.1);
      padding: 0 12px; display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-shrink: 0;
    }
    .sys-back-btn {
      background: rgba(255,255,255,0.1); color: #fff; border: 1px solid rgba(255,255,255,0.16);
      border-radius: 999px; padding: 5px 13px; font-size: 12px; font-weight: 800; cursor: pointer; flex-shrink: 0;
    }
    .sys-back-btn:hover { background: rgba(10,132,255,0.35); border-color: var(--blue); }
    .sys-title { display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 800; color: #e6eeff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .live-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); box-shadow: 0 0 8px var(--green); flex-shrink: 0; }
    .sys-actions { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .sys-mini-btn {
      background: rgba(255,255,255,0.08); color: #d6e2fa; border: 1px solid rgba(255,255,255,0.12);
      border-radius: 8px; padding: 5px 10px; font-size: 11.5px; font-weight: 700; cursor: pointer;
    }
    .sys-mini-btn:hover { background: rgba(255,255,255,0.18); color: #fff; }
    .sys-mini-btn.accent { background: rgba(10,132,255,0.22); border-color: rgba(56,228,255,0.45); color: #8eeeff; }
    #iframe-host { flex: 1; width: 100%; position: relative; background: #000; }
    .game-frame { position: absolute; inset: 0; width: 100%; height: 100%; border: none; display: block; }

    /* Interactive Toast */
    #store-toast {
      position: fixed; bottom: 22px; left: 50%; transform: translateX(-50%) translateY(18px); z-index: 98;
      background: rgba(16, 22, 36, 0.96); border: 1px solid rgba(56, 228, 255, 0.5); color: #fff;
      padding: 10px 16px; border-radius: 999px; font-size: 13px; font-weight: 700;
      display: flex; align-items: center; gap: 10px;
      opacity: 0; pointer-events: none; transition: opacity 0.22s, transform 0.22s;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.55); max-width: 92vw;
    }
    #store-toast.show { opacity: 1; transform: translateX(-50%) translateY(0); pointer-events: auto; }
    #toast-action {
      display: none; background: var(--blue); color: #fff; border: none; border-radius: 999px;
      padding: 5px 12px; font-size: 12px; font-weight: 800; cursor: pointer; white-space: nowrap;
    }
    #toast-action.visible { display: inline-block; }

    @media (max-width: 640px) {
      #lobby-view { padding: 16px 14px 36px; }
      .hero-banner { padding: 20px 18px; }
      .hero-squircle { width: 82px; height: 82px; border-radius: 20px; }
      .apps-grid { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
    }
  </style>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
</head>
<body>
  <div id="drop-overlay">📥 HTML 게임 파일을 여기에 놓으면<br>앱스토어에 즉시 추가됩니다!</div>

  <!-- 1. APP STORE GAME LOBBY -->
  <div id="lobby-view">
    <div class="store-wrap">
      <header class="store-header">
        <div class="store-brand">
          <div class="store-logo-icon">
            <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="3" width="7" height="7" rx="2"/><rect x="14" y="3" width="7" height="7" rx="2"/>
              <rect x="3" y="14" width="7" height="7" rx="2"/><rect x="14" y="14" width="7" height="7" rx="2"/>
            </svg>
          </div>
          <div>
            <div class="store-kicker">App Store Arcade Launcher</div>
            <h1 class="store-title">GAME LOBBY</h1>
          </div>
        </div>

        <div class="header-right">
          <span class="live-conn-pill" id="lobby-p2p-badge">📡 실시간 전송: 대기</span>
          <div class="search-box">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2">
              <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
            </svg>
            <input type="text" id="store-search" placeholder="게임 이름, 장르 검색..." />
          </div>
          <button type="button" class="btn-share-open" id="btn-open-share">➕ 게임 추가 · 실시간 전송</button>
        </div>
      </header>

      <div class="category-bar" id="category-bar"></div>

      <section class="hero-banner">
        <div class="hero-left">
          <span class="hero-tag" id="hero-tag">TODAY'S PICK</span>
          <h2 class="hero-title" id="hero-title">OVERDRIVE</h2>
          <p class="hero-desc" id="hero-desc"></p>
          <div class="hero-actions">
            <button type="button" class="btn-primary-pill" id="hero-play-btn">▶ 지금 플레이</button>
            <button type="button" class="btn-secondary-pill" id="hero-info-btn">상세 정보</button>
          </div>
          <div class="hero-dots" id="hero-dots"></div>
        </div>
        <div class="hero-squircle" id="hero-icon"></div>
      </section>

      <div class="section-head">
        <h2>등록된 게임</h2>
        <span id="visible-count">총 3개 타이틀</span>
      </div>
      <section class="apps-grid" id="apps-grid"></section>
    </div>
  </div>

  <!-- 2. APP DETAIL MODAL -->
  <div id="detail-modal" class="modal-backdrop">
    <div class="modal-sheet">
      <div class="detail-head">
        <div class="app-icon" id="dt-icon"></div>
        <div style="flex:1; min-width:0;">
          <h3 id="dt-title" style="font-size:21px; font-weight:900;"></h3>
          <p id="dt-sub" style="font-size:13px; color:var(--muted); margin-top:3px;"></p>
          <div style="display:flex; gap:8px; margin-top:10px; flex-wrap:wrap;">
            <button type="button" class="btn-primary-pill" id="dt-play-btn" style="padding:8px 20px; font-size:13px;">▶ 게임 실행</button>
            <button type="button" class="btn-secondary-pill" id="dt-delete-btn" style="padding:8px 14px; font-size:13px; color:#ff6b81; display:none;">🗑 삭제</button>
            <button type="button" class="btn-secondary-pill" id="dt-close-btn" style="padding:8px 16px; font-size:13px;">닫기</button>
          </div>
        </div>
      </div>
      <div class="app-metrics" id="dt-metrics"></div>
      <div class="detail-section"><h4>게임 소개</h4><p id="dt-desc"></p></div>
      <div class="detail-section"><h4>주요 특징</h4><ul id="dt-features"></ul></div>
      <div class="detail-section"><h4>조작 안내</h4><p id="dt-controls"></p></div>
    </div>
  </div>

  <!-- 3. ADD & LIVE SHARE MODAL -->
  <div id="share-modal" class="modal-backdrop">
    <div class="modal-sheet">
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <h3 style="font-size:20px; font-weight:900;">📦 게임 추가 & 실시간 전송</h3>
        <button type="button" class="btn-secondary-pill" id="btn-close-share" style="padding:6px 14px; font-size:12.5px;">닫기</button>
      </div>

      <div class="share-tabs">
        <button type="button" class="share-tab active" data-tab="local">➕ 내 앱스토어에 추가</button>
        <button type="button" class="share-tab" data-tab="p2p">📡 실시간 HTML 주고받기</button>
      </div>

      <!-- Tab 1: Local Add -->
      <div class="share-pane active" id="pane-local">
        <div class="drop-zone" id="share-drop-zone">
          <div style="font-size:15px; font-weight:800; color:#fff; margin-bottom:4px;">📂 여기를 클릭하거나 HTML 파일을 끌어다 놓으세요</div>
          <div style="font-size:12px; color:var(--muted);">아무 HTML 게임이나 넣으면 자동으로 앱스토어 카드가 생성됩니다.</div>
        </div>
        <input type="file" id="custom-file-input" accept=".html,.htm,text/html" multiple hidden />

        <div class="form-row">
          <div>
            <label class="field-label">게임 이름 (비워두면 HTML 제목 자동 추출)</label>
            <input type="text" class="form-input" id="custom-title-input" placeholder="예: SPACE SHOOTER" maxlength="32" />
          </div>
          <div>
            <label class="field-label">카테고리</label>
            <select class="form-select" id="custom-cat-select">
              <option value="custom">커스텀</option>
              <option value="racing">레이싱</option>
              <option value="survivor">액션/서바이버</option>
              <option value="arcade">3D 아케이드</option>
            </select>
          </div>
        </div>
        <div>
          <label class="field-label">또는 HTML 코드 직접 붙여넣기</label>
          <textarea class="form-textarea" id="custom-html-input" placeholder="<!DOCTYPE html> ... 코드를 붙여넣은 뒤 아래 추가 버튼을 누르세요."></textarea>
        </div>
        <button type="button" class="btn-primary-pill" id="btn-add-pasted" style="width:100%;">앱스토어에 추가하기</button>
      </div>

      <!-- Tab 2: Live P2P Send / Receive -->
      <div class="share-pane" id="pane-p2p">
        <div class="p2p-box">
          <div style="font-size:12.5px; color:#c6d2ea;">
            친구와 6자리 코드로 연결하면 <b>게임 플레이 중에도 실시간으로 HTML 게임 파일을 보내</b> 상대방 앱스토어에 바로 추가할 수 있습니다.
          </div>
          <div class="p2p-row" style="justify-content:space-between;">
            <div>
              <span class="field-label">내 방 코드</span>
              <div class="p2p-code-big" id="p2p-my-code">------</div>
            </div>
            <div class="p2p-row">
              <button type="button" class="btn-primary-pill" id="btn-p2p-host" style="padding:8px 14px; font-size:12.5px;">방 만들기</button>
              <button type="button" class="btn-secondary-pill" id="btn-p2p-copy" style="padding:8px 12px; font-size:12.5px;">복사</button>
            </div>
          </div>
          <div class="p2p-row">
            <input type="text" class="form-input" id="p2p-join-code" maxlength="6" inputmode="numeric" placeholder="친구 방 코드 6자리" style="flex:1; letter-spacing:3px; font-weight:800;" />
            <button type="button" class="btn-primary-pill" id="btn-p2p-join" style="padding:9px 18px; font-size:13px;">연결하기</button>
          </div>
          <div id="p2p-status" style="font-size:12.5px; font-weight:700; color:var(--cyan);">상태: 연결 대기 중 (같은 브라우저의 다른 탭과는 자동 공유됩니다)</div>
        </div>

        <div class="p2p-box">
          <span class="field-label">상대방 앱스토어로 게임 HTML 실시간 보내기</span>
          <div class="p2p-row">
            <select class="form-select" id="p2p-send-select" style="flex:1;"></select>
            <button type="button" class="btn-primary-pill" id="btn-p2p-send-selected" style="padding:9px 16px; font-size:12.5px;">📤 전송</button>
          </div>
          <div class="p2p-row">
            <button type="button" class="btn-secondary-pill" id="btn-p2p-send-file" style="width:100%; font-size:12.5px;">📁 내 기기의 .html 파일 선택해서 바로 보내기</button>
            <input type="file" id="p2p-send-file-input" accept=".html,.htm,text/html" hidden />
          </div>
          <div id="p2p-progress" style="font-size:12px; color:#ffd60a; min-height:16px;"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- 4. IN-GAME VIEWPORT SHELL -->
  <div id="player-shell">
    <div class="system-bar">
      <button type="button" class="sys-back-btn" id="btn-back-lobby">‹ GAME LOBBY</button>
      <div class="sys-title"><span class="live-dot"></span><span id="running-game-title">GAME</span></div>
      <div class="sys-actions">
        <button type="button" class="sys-mini-btn accent" id="btn-share-ingame">📤 게임 추가·전송</button>
        <button type="button" class="sys-mini-btn" id="btn-reload-game">↻ 재시작</button>
        <button type="button" class="sys-mini-btn" id="btn-fullscreen">⛶ 전체화면</button>
      </div>
    </div>
    <div id="iframe-host"></div>
  </div>

  <div id="store-toast">
    <span id="toast-text">알림</span>
    <button type="button" id="toast-action">실행</button>
  </div>

  <script>
    window.addEventListener('DOMContentLoaded', function () {
      'use strict';

      const BUILTIN_GAMES = [
        {
          id: 'overdrive',
          category: 'racing',
          tag: "TODAY'S PICK // 3D RACING",
          title: 'OVERDRIVE',
          subtitle: '3D 하이퍼카 레이싱 · 5km 온라인 대전',
          rating: '★ 4.9',
          genre: '레이싱',
          engine: '3D WebGL',
          badges: ['하이퍼카 6종', '4개 코스', 'PeerJS 대전'],
          shortDesc: '페라리, 람보르기니, 부가티 등 6종의 하이퍼카를 타고 네온 도심과 협곡을 무한 질주하세요. 실시간 5km 친구 대전과 튜닝 시스템을 지원합니다.',
          features: [
            '실제 모델 기반 6종 하이퍼카(SF90 XX, Revuelto, 911 GT3 RS, 765LT, Chiron SS, Jesko) 및 도색 커스텀',
            '4개의 다채로운 코스(Neo Tokyo, Amalfi Coast, Alpine Pass, Nevada Canyon)',
            '실시간 엔진/배기음 사운드 합성 및 3인칭·로우·후드 카메라 시점 전환',
            '6자리 초대 코드 기반 온라인 5km 친구 레이싱 & 코인 튜닝 상점'
          ],
          controls: '가속: W / ↑ · 브레이크/후진: S / ↓ · 조향: A D / ← → · 드리프트: Space · 니트로: Shift · 카메라: C',
          iconSvg: '<svg viewBox="0 0 100 100" width="100%" height="100%"><defs><linearGradient id="g1" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#051329"/><stop offset="100%" stop-color="#0b3a66"/></linearGradient><linearGradient id="g1b" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#00f0ff"/><stop offset="100%" stop-color="#ff1e6e"/></linearGradient></defs><rect width="100" height="100" fill="url(#g1)"/><path d="M12 66 L26 46 L52 40 L78 48 L88 64 L82 72 L18 72 Z" fill="url(#g1b)"/><circle cx="30" cy="70" r="10" fill="#0d1322" stroke="#00f0ff" stroke-width="3"/><circle cx="72" cy="70" r="10" fill="#0d1322" stroke="#ff1e6e" stroke-width="3"/><path d="M32 48 L48 43 L64 47 Z" fill="#071124" opacity="0.85"/></svg>'
        },
        {
          id: 'crimson',
          category: 'survivor',
          tag: 'DARK FANTASY // 2D SURVIVOR',
          title: 'CRIMSON SANCTUM',
          subtitle: '2D 중세 다크 판타지 로그라이트 서바이버',
          rating: '★ 4.8',
          genre: '서바이버',
          engine: '2D Pixel',
          badges: ['영웅 3종', '11종 무기 각성', '보스 토벌'],
          shortDesc: '핏빛 달이 뜬 중세 성소에서 몰려오는 언데드와 보스 군단을 물리치고, 무기와 유물을 조합해 신화 각성을 이루세요.',
          features: [
            '성기사 알드릭, 혈마법사 라이라, 사냥꾼 베인 3종의 고유 영웅',
            '11종의 무기 + 6종의 유물 조합으로 완성되는 압도적인 신화 각성 진화',
            '60초마다 등장하는 보스 토벌 및 황금 보물상자 보상',
            '모은 금화로 영구 능력을 강화하는 성소 축복 시스템'
          ],
          controls: '이동: WASD / ↑↓←→ (모바일 터치 조이스틱 지원) · 무적 대시: Space · 레벨업 빠른 선택: 1, 2, 3 · 일시정지: P / Esc',
          iconSvg: '<svg viewBox="0 0 100 100" width="100%" height="100%"><defs><linearGradient id="g2" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#2a0a16"/><stop offset="100%" stop-color="#0f0712"/></linearGradient></defs><rect width="100" height="100" fill="url(#g2)"/><circle cx="50" cy="40" r="24" fill="#c9243b" opacity="0.88"/><path d="M50 18 L55 56 L66 56 L66 63 L54 63 L54 80 L46 80 L46 63 L34 63 L34 56 L45 56 Z" fill="#ffd65a"/></svg>'
        },
        {
          id: 'blox',
          category: 'arcade',
          tag: 'MULTI-GAME HUB // 6 MODES',
          title: 'BLOX ARCADE 3D',
          subtitle: '6종 3D 미니게임 허브 · 스킨 & 온라인 멀티',
          rating: '★ 4.9',
          genre: '3D 아케이드',
          engine: '3D Multi',
          badges: ['6종 미니게임', '스킨 스튜디오', '실시간 멀티'],
          shortDesc: '오비 파쿠르, 아레나 슈터, 신호등 서바이벌, 젬 시뮬레이터, 1대1 총게임 듀얼, 3단계 레이싱까지 6가지 3D 게임을 한 번에 즐기세요.',
          features: [
            '6가지 인기 장르: 블록 런너 오비, 아레나 슈터, 신호등 서바이벌, 젬 시뮬레이터, 1v1 듀얼, 3단계 레이싱',
            '닉네임, 프리셋 스킨 및 부위별 색상 커스터마이징 지원',
            '방 코드 및 Supabase 실시간 동기화 기반 멀티플레이어 지원',
            '좌우/상하 시점 감도 분리 설정 및 터치 버튼 위치 자유 편집'
          ],
          controls: '이동: WASD / 왼쪽 스틱 · 점프(2단): Space · 사격: 클릭 / F / 발사 버튼 · 시점 회전: 화면 드래그',
          iconSvg: '<svg viewBox="0 0 100 100" width="100%" height="100%"><defs><linearGradient id="g3" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0d2547"/><stop offset="100%" stop-color="#1967e8"/></linearGradient></defs><rect width="100" height="100" fill="url(#g3)"/><rect x="28" y="20" width="44" height="30" rx="6" fill="#ffd43b"/><rect x="36" y="31" width="6" height="8" rx="2" fill="#182032"/><rect x="58" y="31" width="6" height="8" rx="2" fill="#182032"/><rect x="24" y="54" width="52" height="30" rx="6" fill="#38d9a9"/></svg>'
        }
      ];

      // IndexedDB for persistent custom/received HTML games
      const DB_NAME = 'GameLobbyAppsDB';
      const DB_STORE = 'customApps';
      let customGames = [];
      let activeCategory = 'all';
      let searchQuery = '';
      let heroIndex = 0;
      let currentRunningId = null;

      function openDB() {
        return new Promise((resolve, reject) => {
          if (!window.indexedDB) { reject(new Error('No IndexedDB')); return; }
          const req = indexedDB.open(DB_NAME, 1);
          req.onupgradeneeded = () => {
            if (!req.result.objectStoreNames.contains(DB_STORE)) req.result.createObjectStore(DB_STORE, { keyPath: 'id' });
          };
          req.onsuccess = () => resolve(req.result);
          req.onerror = () => reject(req.error);
        });
      }

      async function saveCustomApp(appObj) {
        try {
          const db = await openDB();
          await new Promise((res, rej) => {
            const tx = db.transaction(DB_STORE, 'readwrite');
            tx.objectStore(DB_STORE).put(appObj);
            tx.oncomplete = res;
            tx.onerror = () => rej(tx.error);
          });
        } catch (_) {}
      }

      async function deleteCustomApp(id) {
        customGames = customGames.filter(g => g.id !== id);
        try {
          const db = await openDB();
          await new Promise((res) => {
            const tx = db.transaction(DB_STORE, 'readwrite');
            tx.objectStore(DB_STORE).delete(id);
            tx.oncomplete = res;
            tx.onerror = res;
          });
        } catch (_) {}
      }

      async function loadAllCustomApps() {
        try {
          const db = await openDB();
          return await new Promise((res) => {
            const tx = db.transaction(DB_STORE, 'readonly');
            const req = tx.objectStore(DB_STORE).getAll();
            req.onsuccess = () => res(Array.isArray(req.result) ? req.result : []);
            req.onerror = () => res([]);
          });
        } catch (_) { return []; }
      }

      function allGames() {
        return [...BUILTIN_GAMES, ...customGames];
      }

      const lobbyView = document.getElementById('lobby-view');
      const appsGrid = document.getElementById('apps-grid');
      const visibleCount = document.getElementById('visible-count');
      const categoryBar = document.getElementById('category-bar');
      const detailModal = document.getElementById('detail-modal');
      const shareModal = document.getElementById('share-modal');
      const playerShell = document.getElementById('player-shell');
      const iframeHost = document.getElementById('iframe-host');
      const toastEl = document.getElementById('store-toast');
      const toastText = document.getElementById('toast-text');
      const toastAction = document.getElementById('toast-action');

      function showToast(msg, actionLabel, actionCb) {
        toastText.textContent = msg;
        if (actionLabel && actionCb) {
          toastAction.textContent = actionLabel;
          toastAction.classList.add('visible');
          toastAction.onclick = () => {
            toastEl.classList.remove('show');
            actionCb();
          };
        } else {
          toastAction.classList.remove('visible');
          toastAction.onclick = null;
        }
        toastEl.classList.add('show');
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => toastEl.classList.remove('show'), actionLabel ? 5500 : 2500);
      }

      const LS_SHIM = '<scr' + 'ipt>(function(){try{var t="__t";localStorage.setItem(t,"1");localStorage.removeItem(t);}catch(e){var m=(window.parent&&window.parent.__hubMem)||(window.parent.__hubMem={});var s={getItem:function(k){return Object.prototype.hasOwnProperty.call(m,k)?m[k]:null;},setItem:function(k,v){m[k]=String(v);},removeItem:function(k){delete m[k];},clear:function(){for(var k in m)delete m[k];}};try{Object.defineProperty(window,"localStorage",{value:s,configurable:true});}catch(_){}}})();</scr' + 'ipt>';

      function prepareHtml(raw) {
        if (!raw) return null;
        return /<head[^>]*>/i.test(raw) ? raw.replace(/<head[^>]*>/i, (m) => m + LS_SHIM) : (LS_SHIM + raw);
      }

      function getGameHtml(id) {
        const custom = customGames.find(g => g.id === id);
        if (custom && custom.html) return custom.html;
        const el = document.getElementById('src-' + id);
        if (!el) return null;
        const raw = el.textContent.replace(/__CLOSE_SCRIPT__/g, '</' + 'script>').trim();
        return raw || null;
      }

      function makeCustomIcon(title) {
        const palettes = [
          ['#0a84ff', '#5e5ce6'], ['#ff375f', '#ff9f0a'],
          ['#30d158', '#00c7be'], ['#bf5af2', '#5e5ce6']
        ];
        let hash = 0;
        for (let i = 0; i < title.length; i++) hash = (hash * 31 + title.charCodeAt(i)) | 0;
        const [c1, c2] = palettes[Math.abs(hash) % palettes.length];
        const initials = (title.replace(/[^A-Za-z0-9가-힣]/g, '').slice(0, 2) || 'GM').toUpperCase();
        return `<svg viewBox="0 0 100 100" width="100%" height="100%"><defs><linearGradient id="cg${Math.abs(hash)}" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="${c1}"/><stop offset="100%" stop-color="${c2}"/></linearGradient></defs><rect width="100" height="100" fill="url(#cg${Math.abs(hash)})"/><text x="50" y="59" text-anchor="middle" fill="#fff" font-size="34" font-weight="900" font-family="sans-serif">${initials}</text></svg>`;
      }

      function buildAppFromHtml(htmlText, meta = {}) {
        const titleMatch = htmlText.match(/<title[^>]*>([\s\S]*?)<\/title>/i);
        const extracted = titleMatch ? titleMatch[1].trim().slice(0, 34) : '';
        const cleanFile = (meta.fileName || '').replace(/\.(html?|txt)$/i, '');
        const title = (meta.title || extracted || cleanFile || 'NEW HTML GAME').trim();
        const is3D = /three|webgl|gl\.create|perspectivecamera/i.test(htmlText);
        const engine = meta.engine || (is3D ? '3D WebGL' : '2D / HTML5');
        const category = meta.category || 'custom';
        const genreMap = { racing: '레이싱', survivor: '서바이버', arcade: '3D 아케이드', custom: '커스텀' };
        const genre = meta.genre || genreMap[category] || '커스텀';
        const sourceTag = meta.receivedFrom ? '실시간 수신됨' : '커스텀 추가';

        return {
          id: 'custom_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          category,
          tag: meta.receivedFrom ? 'LIVE SHARED // RECEIVED' : 'CUSTOM GAME // HTML5',
          title,
          subtitle: meta.subtitle || `${sourceTag} · HTML5 단일 파일 게임`,
          rating: '★ NEW',
          genre,
          engine,
          badges: [sourceTag, engine],
          shortDesc: meta.shortDesc || `"${title}" HTML 파일이 앱스토어에 등록되었습니다. 실행 버튼을 눌러 바로 플레이할 수 있습니다.`,
          features: ['브라우저 IndexedDB에 영구 저장되어 다음 접속 시에도 유지됩니다.', '실시간 P2P 전송으로 다른 친구의 앱스토어에도 공유할 수 있습니다.'],
          controls: '게임 내 조작 안내를 따르세요.',
          iconSvg: makeCustomIcon(title),
          html: htmlText,
          isCustom: true
        };
      }

      async function registerNewHtmlGame(htmlText, meta = {}, announce = true) {
        if (!htmlText || htmlText.trim().length < 20) {
          showToast('⚠️ 올바른 HTML 게임 파일이 아닙니다.');
          return null;
        }
        const app = buildAppFromHtml(htmlText, meta);
        customGames.push(app);
        await saveCustomApp(app);
        refreshAllViews();
        if (announce) {
          showToast(
            meta.receivedFrom ? `📡 "${app.title}" 게임을 실시간으로 받아 앱스토어에 추가했습니다!` : `✅ "${app.title}" 게임이 앱스토어에 추가되었습니다!`,
            '바로 실행',
            () => launchGame(app.id)
          );
        }
        return app;
      }

      function renderCategories() {
        const list = allGames();
        const cats = [
          { id: 'all', label: `전체 게임 (${list.length})` },
          { id: 'racing', label: '레이싱' },
          { id: 'survivor', label: '액션 / 서바이버' },
          { id: 'arcade', label: '3D 멀티 허브' },
          { id: 'custom', label: `추가된 게임 (${customGames.length})` }
        ];
        categoryBar.innerHTML = '';
        cats.forEach(c => {
          if (c.id === 'custom' && customGames.length === 0) return;
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'cat-pill' + (activeCategory === c.id ? ' active' : '');
          btn.dataset.cat = c.id;
          btn.textContent = c.label;
          categoryBar.appendChild(btn);
        });
      }

      function renderHero() {
        const list = allGames();
        if (heroIndex >= list.length) heroIndex = 0;
        const g = list[heroIndex];
        document.getElementById('hero-tag').textContent = g.tag;
        document.getElementById('hero-title').textContent = g.title;
        document.getElementById('hero-desc').textContent = g.shortDesc;
        document.getElementById('hero-icon').innerHTML = g.iconSvg;

        const dots = document.getElementById('hero-dots');
        dots.innerHTML = '';
        list.forEach((item, idx) => {
          const d = document.createElement('button');
          d.type = 'button';
          d.className = 'hero-dot' + (idx === heroIndex ? ' active' : '');
          d.addEventListener('click', () => { heroIndex = idx; renderHero(); });
          dots.appendChild(d);
        });
      }

      function renderCards() {
        const list = allGames();
        const q = searchQuery.trim().toLowerCase();
        const filtered = list.filter(g => {
          const catOk = activeCategory === 'all' || g.category === activeCategory || (activeCategory === 'custom' && g.isCustom);
          const qOk = !q || g.title.toLowerCase().includes(q) || g.subtitle.toLowerCase().includes(q) || g.genre.toLowerCase().includes(q);
          return catOk && qOk;
        });

        visibleCount.textContent = `총 ${filtered.length}개 타이틀`;
        appsGrid.innerHTML = '';

        if (!filtered.length) {
          appsGrid.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:36px;color:var(--muted);">조건에 맞는 게임이 없습니다.</div>';
          return;
        }

        filtered.forEach(g => {
          const ready = !!getGameHtml(g.id);
          const card = document.createElement('article');
          card.className = 'app-card';
          card.innerHTML = `
            <div class="app-top">
              <div class="app-icon">${g.iconSvg}</div>
              <div class="app-meta">
                <div class="app-name">${g.title}</div>
                <div class="app-sub">${g.subtitle}</div>
                <div class="app-tags-inline">
                  ${g.badges.map(b => `<span class="mini-chip ${g.isCustom ? 'custom' : ''}">${b}</span>`).join('')}
                  <span class="mini-chip ${ready ? 'ready' : ''}">${ready ? '실행 가능 ✓' : 'Part 붙여넣기 대기'}</span>
                </div>
              </div>
              <button type="button" class="btn-get" data-play="${g.id}">실행</button>
            </div>
            <div class="app-metrics">
              <div class="metric-cell"><span class="metric-val">${g.rating}</span><span class="metric-lbl">평점</span></div>
              <div class="metric-cell"><span class="metric-val">${g.genre}</span><span class="metric-lbl">장르</span></div>
              <div class="metric-cell"><span class="metric-val">${g.engine}</span><span class="metric-lbl">엔진</span></div>
            </div>
            <p class="app-summary">${g.shortDesc}</p>
            <div class="app-footer">
              <button type="button" class="info-link" data-info="${g.id}">상세 정보 보기 ›</button>
              <button type="button" class="btn-card-mini" data-send="${g.id}">📤 친구에게 전송</button>
            </div>
          `;
          appsGrid.appendChild(card);
        });
      }

      function renderSendDropdown() {
        const sel = document.getElementById('p2p-send-select');
        sel.innerHTML = '';
        allGames().forEach(g => {
          if (!getGameHtml(g.id)) return;
          const opt = document.createElement('option');
          opt.value = g.id;
          opt.textContent = `${g.title} (${g.genre})`;
          sel.appendChild(opt);
        });
        if (!sel.options.length) {
          const opt = document.createElement('option');
          opt.value = '';
          opt.textContent = '전송 가능한 게임 없음 (먼저 추가/붙여넣기)';
          sel.appendChild(opt);
        }
      }

      function refreshAllViews() {
        renderCategories();
        renderHero();
        renderCards();
        renderSendDropdown();
      }

      function openDetailModal(id) {
        const g = allGames().find(x => x.id === id);
        if (!g) return;
        document.getElementById('dt-icon').innerHTML = g.iconSvg;
        document.getElementById('dt-title').textContent = g.title;
        document.getElementById('dt-sub').textContent = g.subtitle;
        document.getElementById('dt-metrics').innerHTML = `
          <div class="metric-cell"><span class="metric-val">${g.rating}</span><span class="metric-lbl">평점</span></div>
          <div class="metric-cell"><span class="metric-val">${g.genre}</span><span class="metric-lbl">카테고리</span></div>
          <div class="metric-cell"><span class="metric-val">${g.engine}</span><span class="metric-lbl">그래픽</span></div>
        `;
        document.getElementById('dt-desc').textContent = g.shortDesc;
        document.getElementById('dt-features').innerHTML = g.features.map(f => `<li>${f}</li>`).join('');
        document.getElementById('dt-controls').textContent = g.controls;
        document.getElementById('dt-play-btn').onclick = () => { detailModal.classList.remove('open'); launchGame(g.id); };

        const delBtn = document.getElementById('dt-delete-btn');
        delBtn.style.display = g.isCustom ? 'inline-block' : 'none';
        delBtn.onclick = async () => {
          await deleteCustomApp(g.id);
          detailModal.classList.remove('open');
          if (activeCategory === 'custom' && !customGames.length) activeCategory = 'all';
          refreshAllViews();
          showToast(`🗑 "${g.title}" 게임을 삭제했습니다.`);
        };
        detailModal.classList.add('open');
      }

      function destroyRunningFrame() {
        while (iframeHost.firstChild) {
          const el = iframeHost.firstChild;
          if (el.tagName === 'IFRAME') {
            try { el.srcdoc = ''; el.src = 'about:blank'; } catch (_) {}
          }
          iframeHost.removeChild(el);
        }
      }

      function launchGame(id) {
        const g = allGames().find(x => x.id === id);
        if (!g) return;
        const raw = getGameHtml(id);
        if (!raw) {
          showToast(`"${g.title}" 코드(Part)를 아래에 먼저 이어 붙여 주세요!`);
          return;
        }
        destroyRunningFrame();
        currentRunningId = g.id;
        document.getElementById('running-game-title').textContent = `${g.title} — ${g.subtitle}`;

        const frame = document.createElement('iframe');
        frame.className = 'game-frame';
        frame.allow = 'autoplay; fullscreen; gamepad';
        frame.srcdoc = prepareHtml(raw);
        frame.addEventListener('load', () => {
          try { frame.contentWindow && frame.contentWindow.focus(); } catch (_) {}
        });
        iframeHost.appendChild(frame);
        lobbyView.classList.add('hidden');
        playerShell.classList.add('active');
      }

      function exitToLobby() {
        if (document.fullscreenElement) document.exitFullscreen().catch(() => {});
        destroyRunningFrame();
        currentRunningId = null;
        playerShell.classList.remove('active');
        lobbyView.classList.remove('hidden');
      }

      // ==================== REAL-TIME P2P + TAB BROADCAST SYSTEM ====================
      let peer = null;
      let peerConn = null;
      let p2pRoomCode = '';
      const incomingTransfers = new Map();
      const tabChannel = ('BroadcastChannel' in window) ? new BroadcastChannel('game_lobby_live_share_v1') : null;
      const myInstanceId = 'inst_' + Math.random().toString(36).slice(2, 8);

      function updateP2PStatus(msg, connected = false) {
        document.getElementById('p2p-status').textContent = '상태: ' + msg;
        const pill = document.getElementById('lobby-p2p-badge');
        pill.textContent = connected ? '📡 실시간 전송: 연결됨' : '📡 실시간 전송: 대기';
        pill.classList.toggle('connected', connected);
      }

      async function handleIncomingGamePacket(pkt) {
        if (!pkt || pkt.senderId === myInstanceId) return;
        if (pkt.type === 'game-chunk') {
          let buf = incomingTransfers.get(pkt.transferId);
          if (!buf) {
            buf = { chunks: new Array(pkt.total), received: 0, meta: pkt.meta || {} };
            incomingTransfers.set(pkt.transferId, buf);
          }
          if (!buf.chunks[pkt.index]) {
            buf.chunks[pkt.index] = pkt.data;
            buf.received++;
          }
          const pct = Math.round((buf.received / pkt.total) * 100);
          document.getElementById('p2p-progress').textContent = `📥 게임 수신 중... ${pct}%`;

          if (buf.received >= pkt.total) {
            incomingTransfers.delete(pkt.transferId);
            const fullHtml = buf.chunks.join('');
            document.getElementById('p2p-progress').textContent = '✅ 수신 완료! 앱스토어에 추가됨';
            await registerNewHtmlGame(fullHtml, { ...buf.meta, receivedFrom: true }, true);
          }
        }
      }

      if (tabChannel) {
        tabChannel.onmessage = (ev) => handleIncomingGamePacket(ev.data);
      }

      function bindConn(conn) {
        if (peerConn && peerConn.open) peerConn.close();
        peerConn = conn;
        conn.on('open', () => updateP2PStatus('친구와 연결됨! 이제 HTML 게임을 실시간으로 보낼 수 있습니다.', true));
        conn.on('data', (data) => handleIncomingGamePacket(data));
        conn.on('close', () => { peerConn = null; updateP2PStatus('연결이 종료되었습니다.', false); });
        conn.on('error', () => updateP2PStatus('연결 오류가 발생했습니다.', false));
      }

      function initPeer(peerId, onReady) {
        if (!window.Peer) {
          updateP2PStatus('PeerJS 라이브러리를 불러오지 못했습니다. (같은 브라우저 탭 공유만 가능)', false);
          return;
        }
        if (peer) { try { peer.destroy(); } catch (_) {} peer = null; }
        updateP2PStatus('서버에 연결 중...', false);
        peer = new Peer(peerId, { debug: 0 });
        peer.on('open', onReady);
        peer.on('connection', bindConn);
        peer.on('error', (err) => updateP2PStatus('오류: ' + (err.type || err.message), false));
      }

      async function sendHtmlGameRealtime(htmlText, meta = {}) {
        const CHUNK_SIZE = 16000;
        const total = Math.ceil(htmlText.length / CHUNK_SIZE);
        const transferId = 'tx_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6);
        const progEl = document.getElementById('p2p-progress');

        const hasPeer = !!(peerConn && peerConn.open);
        for (let i = 0; i < total; i++) {
          const pkt = {
            type: 'game-chunk',
            senderId: myInstanceId,
            transferId,
            index: i,
            total,
            meta,
            data: htmlText.slice(i * CHUNK_SIZE, (i + 1) * CHUNK_SIZE)
          };
          if (hasPeer) peerConn.send(pkt);
          if (tabChannel) tabChannel.postMessage(pkt);
          progEl.textContent = `📤 전송 중... ${Math.round(((i + 1) / total) * 100)}%`;
          if (i % 4 === 3) await new Promise(r => setTimeout(r, 12));
        }
        progEl.textContent = hasPeer ? '✅ 친구 앱스토어로 전송 완료!' : '✅ 같은 브라우저 다른 탭으로 실시간 전송 완료! (원격 친구에게 보내려면 방 코드로 먼저 연결하세요)';
        showToast('📤 게임 HTML 실시간 전송 완료!');
      }

      function openShareModal(tab = 'local', preselectId = null) {
        renderSendDropdown();
        if (preselectId) document.getElementById('p2p-send-select').value = preselectId;
        document.querySelectorAll('.share-tab').forEach(t => t.classList.toggle('active', t.dataset.tab === tab));
        document.getElementById('pane-local').classList.toggle('active', tab === 'local');
        document.getElementById('pane-p2p').classList.toggle('active', tab === 'p2p');
        shareModal.classList.add('open');
      }

      // Event Bindings
      categoryBar.addEventListener('click', (e) => {
        const btn = e.target.closest('.cat-pill');
        if (!btn) return;
        activeCategory = btn.dataset.cat;
        renderCategories();
        renderCards();
      });

      document.getElementById('store-search').addEventListener('input', (e) => {
        searchQuery = e.target.value;
        renderCards();
      });

      document.getElementById('hero-play-btn').addEventListener('click', () => launchGame(allGames()[heroIndex].id));
      document.getElementById('hero-info-btn').addEventListener('click', () => openDetailModal(allGames()[heroIndex].id));

      appsGrid.addEventListener('click', (e) => {
        const playBtn = e.target.closest('[data-play]');
        if (playBtn) { launchGame(playBtn.dataset.play); return; }
        const infoBtn = e.target.closest('[data-info]');
        if (infoBtn) { openDetailModal(infoBtn.dataset.info); return; }
        const sendBtn = e.target.closest('[data-send]');
        if (sendBtn) { openShareModal('p2p', sendBtn.dataset.send); }
      });

      document.getElementById('dt-close-btn').addEventListener('click', () => detailModal.classList.remove('open'));
      detailModal.addEventListener('click', (e) => { if (e.target === detailModal) detailModal.classList.remove('open'); });

      document.getElementById('btn-open-share').addEventListener('click', () => openShareModal('local'));
      document.getElementById('btn-share-ingame').addEventListener('click', () => openShareModal('p2p', currentRunningId));
      document.getElementById('btn-close-share').addEventListener('click', () => shareModal.classList.remove('open'));
      shareModal.addEventListener('click', (e) => { if (e.target === shareModal) shareModal.classList.remove('open'); });

      document.querySelectorAll('.share-tab').forEach(tabBtn => {
        tabBtn.addEventListener('click', () => openShareModal(tabBtn.dataset.tab));
      });

      // Local File Upload & Paste
      const customFileInput = document.getElementById('custom-file-input');
      const dropZone = document.getElementById('share-drop-zone');
      dropZone.addEventListener('click', () => customFileInput.click());
      dropZone.addEventListener('dragover', (e) => { e.preventDefault(); dropZone.classList.add('over'); });
      dropZone.addEventListener('dragleave', () => dropZone.classList.remove('over'));
      dropZone.addEventListener('drop', async (e) => {
        e.preventDefault();
        dropZone.classList.remove('over');
        const files = Array.from(e.dataTransfer.files || []).filter(f => /\.html?$/i.test(f.name) || f.type === 'text/html');
        for (const f of files) {
          await registerNewHtmlGame(await f.text(), {
            fileName: f.name,
            title: document.getElementById('custom-title-input').value.trim(),
            category: document.getElementById('custom-cat-select').value
          });
        }
        if (files.length) shareModal.classList.remove('open');
      });

      customFileInput.addEventListener('change', async (e) => {
        const files = Array.from(e.target.files || []);
        e.target.value = '';
        for (const f of files) {
          await registerNewHtmlGame(await f.text(), {
            fileName: f.name,
            title: document.getElementById('custom-title-input').value.trim(),
            category: document.getElementById('custom-cat-select').value
          });
        }
        if (files.length) shareModal.classList.remove('open');
      });

      document.getElementById('btn-add-pasted').addEventListener('click', async () => {
        const html = document.getElementById('custom-html-input').value.trim();
        const title = document.getElementById('custom-title-input').value.trim();
        const category = document.getElementById('custom-cat-select').value;
        const added = await registerNewHtmlGame(html, { title, category });
        if (added) {
          document.getElementById('custom-html-input').value = '';
          document.getElementById('custom-title-input').value = '';
          shareModal.classList.remove('open');
        }
      });

      // Global Drag & Drop on Lobby
      const dropOverlay = document.getElementById('drop-overlay');
      window.addEventListener('dragover', (e) => {
        if (playerShell.classList.contains('active')) return;
        e.preventDefault();
        dropOverlay.classList.add('show');
      });
      window.addEventListener('dragleave', (e) => {
        if (e.relatedTarget === null) dropOverlay.classList.remove('show');
      });
      window.addEventListener('drop', async (e) => {
        if (playerShell.classList.contains('active')) return;
        e.preventDefault();
        dropOverlay.classList.remove('show');
        const files = Array.from(e.dataTransfer.files || []).filter(f => /\.html?$/i.test(f.name) || f.type === 'text/html');
        for (const f of files) {
          await registerNewHtmlGame(await f.text(), { fileName: f.name });
        }
      });

      // P2P Events
      document.getElementById('btn-p2p-host').addEventListener('click', () => {
        p2pRoomCode = String(Math.floor(100000 + Math.random() * 900000));
        document.getElementById('p2p-my-code').textContent = p2pRoomCode;
        initPeer('globby-' + p2pRoomCode, () => updateP2PStatus('방 생성 완료! 친구에게 6자리 코드를 알려주세요.', false));
      });
      document.getElementById('btn-p2p-copy').addEventListener('click', async () => {
        if (!p2pRoomCode) { showToast('먼저 방 만들기를 눌러주세요.'); return; }
        try { await navigator.clipboard.writeText(p2pRoomCode); showToast('방 코드 복사 완료: ' + p2pRoomCode); } catch (_) { showToast('방 코드: ' + p2pRoomCode); }
      });
      document.getElementById('btn-p2p-join').addEventListener('click', () => {
        const code = document.getElementById('p2p-join-code').value.replace(/\D/g, '').slice(0, 6);
        if (code.length !== 6) { showToast('6자리 방 코드를 입력하세요.'); return; }
        initPeer(undefined, () => {
          updateP2PStatus('친구 방에 접속 중...', false);
          bindConn(peer.connect('globby-' + code, { reliable: true }));
        });
      });

      document.getElementById('btn-p2p-send-selected').addEventListener('click', async () => {
        const id = document.getElementById('p2p-send-select').value;
        const g = allGames().find(x => x.id === id);
        const html = id ? getGameHtml(id) : null;
        if (!html || !g) { showToast('전송할 게임 코드가 없습니다.'); return; }
        await sendHtmlGameRealtime(html, { title: g.title, category: g.category, genre: g.genre, engine: g.engine });
      });

      document.getElementById('btn-p2p-send-file').addEventListener('click', () => document.getElementById('p2p-send-file-input').click());
      document.getElementById('p2p-send-file-input').addEventListener('change', async (e) => {
        const file = (e.target.files || [])[0];
        e.target.value = '';
        if (!file) return;
        const text = await file.text();
        await sendHtmlGameRealtime(text, { fileName: file.name });
      });

      // Player Shell Controls
      document.getElementById('btn-back-lobby').addEventListener('click', exitToLobby);
      document.getElementById('btn-reload-game').addEventListener('click', () => { if (currentRunningId) launchGame(currentRunningId); });
      document.getElementById('btn-fullscreen').addEventListener('click', () => {
        if (!document.fullscreenElement) playerShell.requestFullscreen().catch(() => showToast('전체화면이 지원되지 않습니다.'));
        else document.exitFullscreen().catch(() => {});
      });

      // Boot
      (async function init() {
        customGames = await loadAllCustomApps();
        refreshAllViews();
      })();
    });
  </script>

  <!-- ▼▼▼ 이 아래 줄에 Part 2, Part 3, Part 4를 순서대로 이어 붙이세요 ▼▼▼ -->

  Part 2 (`OVERDRIVE`) 코드를 복사 버튼이 잘 작동하도록 **단일 코드 블록**으로 깔끔하게 정리해서 다시 보내드립니다. (Part 1 바로 아래에 그대로 이어 붙여 주세요!)

```html
  <script type="text/plain" id="src-overdrive">
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>OVERDRIVE // 3D Hypercar Racing</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    :root { --cyan:#00f0ff; --magenta:#ff1e6e; --amber:#ffb800; --red:#ff2a3c; --border-glow:rgba(0,240,255,0.42); }
    * { box-sizing:border-box; user-select:none; -webkit-user-select:none; }
    html, body {
      margin:0; padding:0; width:100%; height:100%; overflow:hidden;
      background:#070d1f; font-family:'Rajdhani',system-ui,-apple-system,sans-serif; color:#eef6ff;
    }
    #canvas-wrap { position:fixed; inset:0; z-index:1; }
    canvas { display:block; width:100%; height:100%; }
    #nitro-vignette {
      position:fixed; inset:0; z-index:2; pointer-events:none;
      box-shadow:inset 0 0 110px rgba(0,240,255,0.55); opacity:0; transition:opacity 0.14s linear;
    }
    #hud { position:fixed; inset:0; z-index:10; pointer-events:none; display:none; padding:16px 22px; }
    #hud.active { display:block; }
    .panel {
      background:linear-gradient(135deg,rgba(8,12,26,0.84),rgba(14,18,38,0.72));
      border:1px solid var(--border-glow); box-shadow:0 0 16px rgba(0,240,255,0.14);
      clip-path:polygon(12px 0,100% 0,100% calc(100% - 12px),calc(100% - 12px) 100%,0 100%,0 12px);
    }
    .hud-top { display:flex; justify-content:space-between; align-items:flex-start; gap:14px; }
    .score-box { padding:10px 18px; min-width:230px; }
    .label { font-size:11px; letter-spacing:2.3px; text-transform:uppercase; color:rgba(180,220,255,0.78); font-weight:700; }
    .score-val { font-family:'Orbitron',sans-serif; font-size:30px; font-weight:900; color:#fff; text-shadow:0 0 12px rgba(0,240,255,0.5); line-height:1.05; }
    .combo-row { display:flex; align-items:center; gap:10px; margin-top:4px; font-size:14px; font-weight:700; }
    .combo-badge { padding:2px 9px; border-radius:3px; background:linear-gradient(90deg,var(--magenta),#ff6b35); color:#fff; font-family:'Orbitron',sans-serif; font-size:13px; }
    .timer-box { padding:10px 24px; text-align:center; min-width:220px; border-color:rgba(255,184,0,0.5); }
    .timer-val { font-family:'Orbitron',sans-serif; font-size:36px; font-weight:900; color:var(--amber); text-shadow:0 0 14px rgba(255,184,0,0.5); line-height:1; }
    .timer-val.critical { color:var(--red); animation:pulseCrit 0.45s infinite alternate; }
    @keyframes pulseCrit { from { transform:scale(1); } to { transform:scale(1.06); } }
    .sector-info { font-size:13px; font-weight:700; letter-spacing:1.5px; color:var(--cyan); margin-top:3px; }
    .right-top { display:flex; flex-direction:column; align-items:flex-end; gap:8px; }
    .integrity-box { padding:10px 18px; min-width:215px; }
    .bar-track { width:100%; height:10px; background:rgba(255,255,255,0.1); margin-top:6px; overflow:hidden; clip-path:polygon(4px 0,100% 0,calc(100% - 4px) 100%,0 100%); }
    .bar-fill { height:100%; width:100%; transition:width 0.1s linear; }
    #integrity-fill { background:linear-gradient(90deg,#ff2a3c,#ffb800 50%,#00f0ff); }
    .hud-controls-mini { display:flex; gap:8px; pointer-events:auto; }
    .mini-btn { background:rgba(10,16,32,0.85); border:1px solid rgba(0,240,255,0.4); color:#d8f4ff; padding:6px 12px; font-family:'Orbitron',sans-serif; font-size:11px; letter-spacing:1px; cursor:pointer; }
    .mini-btn:hover { background:rgba(0,240,255,0.22); border-color:var(--cyan); }
    #callout-feed { position:fixed; top:19%; left:50%; transform:translateX(-50%); display:flex; flex-direction:column; align-items:center; gap:6px; pointer-events:none; z-index:12; }
    .callout { font-family:'Orbitron',sans-serif; font-weight:900; font-size:19px; letter-spacing:2px; padding:6px 18px; background:rgba(8,12,26,0.86); border-left:4px solid var(--cyan); animation:calloutAnim 1.3s forwards ease-out; }
    @keyframes calloutAnim {
      0% { opacity:0; transform:translateY(16px) scale(0.86); }
      15% { opacity:1; transform:translateY(0) scale(1.04); }
      75% { opacity:1; transform:translateY(-6px) scale(1); }
      100% { opacity:0; transform:translateY(-24px) scale(0.95); }
    }
    .hud-bottom { position:fixed; bottom:18px; left:22px; right:22px; display:flex; justify-content:space-between; align-items:flex-end; }
    .stats-card { padding:11px 18px; min-width:240px; }
    .stat-row { display:flex; justify-content:space-between; gap:16px; font-size:14px; font-weight:600; margin:2px 0; }
    .stat-row span:last-child { font-family:'Orbitron',sans-serif; color:var(--cyan); }
    .speedo-card { padding:12px 22px 14px; min-width:300px; display:flex; flex-direction:column; align-items:flex-end; }
    .speed-row { display:flex; align-items:baseline; gap:12px; }
    .gear-badge { font-family:'Orbitron',sans-serif; font-size:22px; font-weight:900; color:var(--magenta); border:1px solid rgba(255,30,110,0.65); padding:2px 10px; background:rgba(255,30,110,0.16); }
    .gear-badge.rev { color:#fff; border-color:#ffb800; background:rgba(255,184,0,0.25); }
    .speed-num { font-family:'Orbitron',sans-serif; font-size:52px; font-weight:900; line-height:0.95; color:#fff; text-shadow:0 0 18px rgba(0,240,255,0.55); }
    .speed-unit { font-size:14px; font-weight:700; letter-spacing:2px; color:var(--cyan); }
    .rpm-row { width:100%; display:flex; justify-content:space-between; font-size:11px; color:#9fc4ea; margin-top:6px; font-family:'Orbitron',sans-serif; }
    .rpm-track { width:100%; height:8px; background:rgba(255,255,255,0.1); margin-top:3px; overflow:hidden; }
    #rpm-fill { height:100%; width:0%; background:linear-gradient(90deg,#00f0ff 0%,#00ff9d 58%,#ffb800 82%,#ff1e6e 100%); }
    .nitro-row { width:100%; display:flex; align-items:center; gap:10px; margin-top:9px; }
    .nitro-label { font-family:'Orbitron',sans-serif; font-size:11px; font-weight:700; color:var(--cyan); letter-spacing:1.5px; white-space:nowrap; }
    #nitro-fill { background:linear-gradient(90deg,#0077ff,#00f0ff,#fff); }
    #screen-title {
      position:fixed; inset:0; z-index:30; display:flex; flex-direction:column; justify-content:space-between;
      padding:20px 28px; background:linear-gradient(90deg,rgba(4,7,16,0.88) 0%,rgba(4,7,16,0.44) 46%,rgba(4,7,16,0.08) 100%); pointer-events:none;
    }
    #screen-title.hidden { display:none; }
    .title-header { display:flex; justify-content:space-between; align-items:flex-start; pointer-events:auto; }
    .game-logo {
      font-family:'Orbitron',sans-serif; font-size:clamp(30px,4.5vw,52px); font-weight:900; letter-spacing:7px; margin:0;
      background:linear-gradient(90deg,#fff 0%,#00f0ff 48%,#ff1e6e 100%); -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    }
    .subtitle { font-size:13px; letter-spacing:3.5px; text-transform:uppercase; color:rgba(200,230,255,0.82); }
    .garage-body { display:flex; justify-content:space-between; align-items:flex-end; gap:20px; pointer-events:auto; }
    .garage-left {
      width:min(465px,94vw); max-height:82vh; overflow-y:auto; padding:16px 20px;
      background:linear-gradient(155deg,rgba(8,12,26,0.90),rgba(14,19,40,0.82)); border:1px solid rgba(0,240,255,0.42);
      clip-path:polygon(16px 0,100% 0,100% calc(100% - 16px),calc(100% - 16px) 100%,0 100%,0 16px);
    }
    .tab-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:6px; margin-bottom:10px; }
    .course-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:6px; margin-bottom:12px; }
    .sel-tab {
      padding:7px 6px; cursor:pointer; text-align:center; background:rgba(255,255,255,0.05);
      border:1px solid rgba(255,255,255,0.18); color:#b9d5f4; font-family:'Orbitron',sans-serif;
      font-size:10px; font-weight:700; letter-spacing:0.5px; transition:all 0.14s;
    }
    .sel-tab:hover { border-color:var(--cyan); color:#fff; }
    .sel-tab.active { background:rgba(0,240,255,0.22); border-color:var(--cyan); color:#fff; }
    .sel-tab.course-active { background:rgba(255,30,110,0.22); border-color:var(--magenta); color:#fff; }
    .car-title { font-family:'Orbitron',sans-serif; font-size:20px; font-weight:900; color:#fff; }
    .car-origin { font-size:12px; font-weight:700; letter-spacing:1.8px; color:var(--amber); margin-bottom:6px; }
    .car-desc { font-size:13px; color:rgba(210,232,255,0.84); line-height:1.3; margin-bottom:10px; }
    .spec-bars { display:flex; flex-direction:column; gap:5px; margin-bottom:10px; }
    .spec-row { display:flex; align-items:center; gap:10px; font-size:11px; font-weight:700; }
    .spec-name { width:86px; letter-spacing:1px; color:#9fc4ea; }
    .spec-track { flex:1; height:6px; background:rgba(255,255,255,0.1); overflow:hidden; }
    .spec-fill { height:100%; background:linear-gradient(90deg,#00f0ff,#58ffcb); transition:width 0.2s ease; }
    .spec-num { width:54px; text-align:right; font-family:'Orbitron',sans-serif; color:#fff; font-size:11px; }
    .paint-row { display:flex; align-items:center; gap:8px; margin-bottom:12px; }
    .paint-chip { width:30px; height:22px; cursor:pointer; border:2px solid rgba(255,255,255,0.35); }
    .paint-chip.active { border-color:var(--cyan); transform:scale(1.1); }
    .paint-label { font-size:13px; font-weight:700; color:#dceeff; margin-left:6px; }
    .controls-compact {
      display:grid; grid-template-columns:repeat(2,1fr); gap:5px 10px; padding:8px 10px; margin-bottom:12px;
      background:rgba(0,0,0,0.35); border:1px solid rgba(255,255,255,0.08); font-size:12px;
    }
    .key-cap {
      display:inline-block; padding:1px 6px; margin-right:4px; background:rgba(0,240,255,0.14);
      border:1px solid rgba(0,240,255,0.5); font-family:'Orbitron',sans-serif; font-size:10px; color:var(--cyan);
    }
    .cta-btn {
      font-family:'Orbitron',sans-serif; font-size:16px; font-weight:900; letter-spacing:3px; padding:13px 32px;
      cursor:pointer; border:none; color:#040812; width:100%; background:linear-gradient(90deg,#00f0ff,#50ffcb);
      clip-path:polygon(12px 0,100% 0,calc(100% - 12px) 100%,0 100%);
    }
    .cta-btn:hover { filter:brightness(1.12); }
    .cta-btn.secondary { background:linear-gradient(90deg,#ff1e6e,#ff7043); color:#fff; width:auto; margin-left:10px; }
    .showroom-badge {
      padding:9px 14px; background:rgba(8,12,26,0.78); border:1px solid rgba(0,240,255,0.35);
      font-family:'Orbitron',sans-serif; font-size:11px; letter-spacing:1.8px; color:var(--cyan);
    }
    .overlay-screen { position:fixed; inset:0; z-index:40; display:flex; align-items:center; justify-content:center; background:rgba(4,6,14,0.82); }
    .overlay-screen.hidden { display:none; }
    .modal-card {
      width:min(560px,92vw); padding:30px 32px; text-align:center;
      background:linear-gradient(155deg,rgba(10,14,30,0.96),rgba(16,20,44,0.9)); border:1px solid rgba(0,240,255,0.45);
      clip-path:polygon(20px 0,100% 0,100% calc(100% - 20px),calc(100% - 20px) 100%,0 100%,0 20px);
    }
    .results-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:12px; margin:18px 0 22px; text-align:left; }
    .res-item { padding:10px 14px; background:rgba(255,255,255,0.05); border-left:3px solid var(--cyan); }
    .res-val { font-family:'Orbitron',sans-serif; font-size:21px; font-weight:700; color:#fff; }
    .rank-badge { font-family:'Orbitron',sans-serif; font-size:44px; font-weight:900; color:var(--amber); margin:4px 0; }
    @media (max-width:820px) { .showroom-badge { display:none; } #screen-title { padding:12px; } .hud-bottom { flex-direction:column; align-items:stretch; gap:10px; } }
    #speed-lines {
      position:fixed; inset:0; z-index:3; pointer-events:none; opacity:0; transition:opacity .12s linear;
      background:repeating-conic-gradient(from 0deg at 50% 50%,transparent 0deg 5deg,rgba(0,240,255,.20) 5.25deg 5.5deg,transparent 5.8deg 11deg);
      -webkit-mask-image:radial-gradient(ellipse at center,transparent 40%,#000 78%);
      mask-image:radial-gradient(ellipse at center,transparent 40%,#000 78%);
    }
    body.speed-rush #speed-lines { opacity:.78; }
    body.overdrive-fever #speed-lines { opacity:1; }
    #hud-combo { transition:transform .12s ease,box-shadow .12s ease; }
    #touch-controls { display:none; position:fixed; z-index:25; inset:auto 14px 18px; pointer-events:none; justify-content:space-between; align-items:flex-end; gap:10px; }
    .touch-steer,.touch-actions { display:flex; gap:8px; pointer-events:auto; align-items:flex-end; flex-wrap:wrap; }
    .touch-btn {
      min-width:54px; min-height:52px; padding:8px 12px; border:1px solid rgba(0,240,255,.55); border-radius:10px;
      color:#eafaff; background:rgba(5,14,30,.68); backdrop-filter:blur(8px); font:700 11px 'Orbitron',sans-serif; touch-action:none;
    }
    .touch-btn.pressed { background:rgba(0,240,255,.42); transform:scale(.96); }
    .touch-btn.boost { border-color:#ffb800; color:#ffdb70; }
    body.overdrive-fever #hud-combo { box-shadow:0 0 22px rgba(0,240,255,.75),0 0 34px rgba(255,184,0,.35); transform:scale(1.08); }
    body.overdrive-fever #nitro-vignette { box-shadow:inset 0 0 130px rgba(0,240,255,.62),inset 0 0 210px rgba(255,30,110,.28); }
    @media (pointer:coarse),(max-width:820px) {
      #touch-controls { display:flex; } #hud { padding:10px; } .score-box { min-width:0; padding:7px 10px; }
      .timer-box { min-width:0; padding:7px 12px; } .timer-val { font-size:25px; } .score-val { font-size:22px; }
      .integrity-box { min-width:0; padding:7px 10px; } .stats-card { min-width:0; } .speedo-card { min-width:0; }
      .hud-bottom { bottom:94px; left:10px; right:10px; } .touch-actions { max-width:58%; justify-content:flex-end; }
    }
    #boot-error { position:fixed; inset:0; z-index:9999; display:none; place-items:center; padding:24px; background:rgba(3,7,18,.96); color:#eef6ff; font-family:system-ui,sans-serif; }
    #boot-error .boot-card { width:min(680px,100%); padding:26px; border:1px solid rgba(0,240,255,.55); border-radius:14px; background:#0b1428; box-shadow:0 0 40px rgba(0,240,255,.12); }
    #boot-error h2 { margin:0 0 12px; color:#00f0ff; }
    #boot-error p { line-height:1.6; color:#d5e4f7; }
  </style>
  <script>
    window.__overdriveBooted = false;
    window.__showOverdriveBootError = function(message) {
      const panel = document.getElementById('boot-error');
      if (!panel) return;
      panel.style.display = 'grid';
      const detail = document.getElementById('boot-error-detail');
      if (detail) detail.textContent = message || 'Three.js 모듈을 불러오지 못했습니다.';
    };
    window.addEventListener('error', function(e) {
      if (!window.__overdriveBooted) window.__showOverdriveBootError(e.message || '스크립트 로딩 오류');
    });
    window.addEventListener('unhandledrejection', function(e) {
      if (!window.__overdriveBooted) window.__showOverdriveBootError(String(e.reason || '모듈 로딩 오류'));
    });
    window.addEventListener('DOMContentLoaded', function() {
      setTimeout(function() {
        if (!window.__overdriveBooted && window.THREE) {
          window.__showOverdriveBootError('3D 엔진은 불러왔지만 게임 초기화가 끝나지 않았습니다. 새로고침해 주세요.');
        }
      }, 22000);
    });
  __CLOSE_SCRIPT__
  <script>
    window.__threeReady = new Promise((resolve) => {
      const sources = [
        'https://cdnjs.cloudflare.com/ajax/libs/three.js/0.149.0/three.min.js',
        'https://cdn.jsdelivr.net/npm/three@0.149.0/build/three.min.js'
      ];
      let index = 0;
      const loadNext = () => {
        if (window.THREE) { resolve(window.THREE); return; }
        if (index >= sources.length) {
          window.__showOverdriveBootError('3D 엔진 다운로드가 차단되었습니다. cdnjs.cloudflare.com / cdn.jsdelivr.net 접속을 확인해 주세요.');
          resolve(null);
          return;
        }
        const script = document.createElement('script');
        script.src = sources[index++];
        script.async = true;
        script.onload = () => window.THREE ? resolve(window.THREE) : loadNext();
        script.onerror = loadNext;
        document.head.appendChild(script);
      };
      loadNext();
    });
  __CLOSE_SCRIPT__
</head>
<body>
  <div id="boot-error" role="alert">
    <div class="boot-card">
      <h2>OVERDRIVE 시작 오류</h2>
      <p id="boot-error-detail">게임 엔진을 불러오는 중입니다…</p>
    </div>
  </div>
  <div id="canvas-wrap"></div>
  <div id="nitro-vignette"></div>
  <div id="speed-lines"></div>
  <div id="hud">
    <div class="hud-top">
      <div class="panel score-box">
        <div class="label">Score</div>
        <div class="score-val" id="hud-score">0</div>
        <div class="combo-row">
          <span class="combo-badge" id="hud-combo">x1.0</span>
          <span id="hud-zone" style="color:#7ceeff; letter-spacing:1.2px;">NEO TOKYO</span>
        </div>
      </div>
      <div class="panel timer-box">
        <div class="label">ENDLESS DRIVE</div>
        <div class="timer-val" id="hud-timer">∞</div>
        <div class="sector-info" id="hud-checkpoint">CHECKPOINT: 950m</div>
      </div>
      <div class="right-top">
        <div class="panel integrity-box">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <span class="label">Chassis Integrity</span>
            <span id="hud-integrity-txt" style="font-family:'Orbitron'; font-size:13px; color:#00f0ff;">100%</span>
          </div>
          <div class="bar-track"><div class="bar-fill" id="integrity-fill"></div></div>
        </div>
        <div class="hud-controls-mini">
          <button class="mini-btn" id="btn-camera">CAM: CHASE [C]</button>
          <button class="mini-btn" id="btn-mute">AUDIO: ON</button>
          <button class="mini-btn" id="btn-pause">PAUSE [ESC]</button>
        </div>
      </div>
    </div>
    <div id="callout-feed"></div>
    <div class="hud-bottom">
      <div class="panel stats-card">
        <div class="stat-row"><span>HYPERCAR</span><span id="hud-car-name">FERRARI</span></div>
        <div class="stat-row"><span>COURSE</span><span id="hud-course-name">TOKYO</span></div>
        <div class="stat-row"><span>DISTANCE</span><span id="hud-dist">0.00 km</span></div>
        <div class="stat-row"><span>OVERTAKES</span><span id="hud-overtakes">0</span></div>
        <div class="stat-row"><span>DRIFT SCORE</span><span id="hud-drift">0</span></div>
        <div class="stat-row"><span>TOP SPEED</span><span id="hud-topspeed">0 km/h</span></div>
      </div>
      <div class="panel speedo-card">
        <div class="speed-row">
          <span class="gear-badge" id="hud-gear">1</span>
          <span class="speed-num" id="hud-speed">0</span>
          <span class="speed-unit">KM/H</span>
        </div>
        <div class="rpm-row">
          <span id="hud-eng-type">V8 TWIN-TURBO</span>
          <span id="hud-rpm-txt">1100 RPM</span>
        </div>
        <div class="rpm-track"><div id="rpm-fill"></div></div>
        <div class="nitro-row">
          <span class="nitro-label">NITRO [SHIFT]</span>
          <div class="bar-track" style="margin-top:0; flex:1;"><div class="bar-fill" id="nitro-fill" style="width:100%"></div></div>
        </div>
      </div>
    </div>
  </div>
  <div id="screen-title">
    <div class="title-header">
      <div>
        <h1 class="game-logo">OVERDRIVE</h1>
        <div class="subtitle">Real Hypercars // Multi-Course 3D Arcade Racing</div>
        <div style="margin-top:8px;color:#ffb800;font-family:Orbitron,sans-serif;font-size:12px;letter-spacing:2px;text-shadow:0 0 12px rgba(255,184,0,.35);">∞ ENDLESS HIGHWAY MODE</div>
      </div>
      <div class="showroom-badge">LIVE 3D GARAGE // DRAG MOUSE TO ROTATE CAR</div>
    </div>
    <div class="garage-body">
      <div class="garage-left">
        <div class="label" style="margin-bottom:6px;">1. Select Manufacturer & Hypercar</div>
        <div class="tab-grid" id="car-tabs"></div>
        <div class="car-title" id="gar-name">FERRARI SF90 XX STRADALE</div>
        <div class="car-origin" id="gar-origin">MARANELLO, ITALY // 4.0L V8 TWIN-TURBO HYBRID</div>
        <div class="car-desc" id="gar-desc"></div>
        <div class="spec-bars">
          <div class="spec-row"><span class="spec-name">TOP SPEED</span><div class="spec-track"><div class="spec-fill" id="sp-speed"></div></div><span class="spec-num" id="sp-speed-txt">355</span></div>
          <div class="spec-row"><span class="spec-name">ACCEL</span><div class="spec-track"><div class="spec-fill" id="sp-accel"></div></div><span class="spec-num" id="sp-accel-txt">95</span></div>
          <div class="spec-row"><span class="spec-name">HANDLING</span><div class="spec-track"><div class="spec-fill" id="sp-hand"></div></div><span class="spec-num" id="sp-hand-txt">93</span></div>
          <div class="spec-row"><span class="spec-name">NITRO</span><div class="spec-track"><div class="spec-fill" id="sp-nitro"></div></div><span class="spec-num" id="sp-nitro-txt">90</span></div>
        </div>
        <div class="paint-row" id="paint-row"></div>
        <div class="label" style="margin-bottom:6px;">2. Select Course</div>
        <div class="course-grid" id="course-tabs"></div>
        <div class="controls-compact">
          <div><span class="key-cap">W / ↑</span> Accelerate</div>
          <div><span class="key-cap">S / ↓</span> Brake / Reverse</div>
          <div><span class="key-cap">A D / ← →</span> Steer</div>
          <div><span class="key-cap">SPACE</span> Drift (+Nitro)</div>
          <div><span class="key-cap">SHIFT</span> Nitro Boost</div>
          <div><span class="key-cap">C</span> Camera / <span class="key-cap">M</span> Audio</div>
          <div><span class="key-cap">ESC</span> Pause</div>
        </div>
        <button class="cta-btn" id="btn-start">IGNITION // RACE</button>
      </div>
      <div class="showroom-badge" id="course-badge" style="color:#fff; border-color:rgba(255,30,110,0.5);">COURSE: NEO TOKYO EXPRESSWAY</div>
    </div>
  </div>
  <div id="touch-controls" aria-label="Touch driving controls">
    <div class="touch-steer">
      <button class="touch-btn" id="touch-left">◀</button>
      <button class="touch-btn" id="touch-right">▶</button>
    </div>
    <div class="touch-actions">
      <button class="touch-btn" id="touch-brake">BRAKE</button>
      <button class="touch-btn" id="touch-drift">DRIFT</button>
      <button class="touch-btn boost" id="touch-nitro">NITRO</button>
      <button class="touch-btn" id="touch-gas">AUTO GAS</button>
    </div>
  </div>
  <div id="screen-pause" class="overlay-screen hidden">
    <div class="modal-card" style="max-width:440px;">
      <h2 class="game-logo" style="font-size:36px;">PAUSED</h2>
      <p style="color:#a8c8ea; margin:12px 0 22px;">Engine idling at pit lane.</p>
      <div style="display:flex; justify-content:center;">
        <button class="cta-btn" id="btn-resume" style="width:auto;">RESUME</button>
        <button class="cta-btn secondary" id="btn-garage-pause">GARAGE</button>
      </div>
    </div>
  </div>
  <div id="screen-gameover" class="overlay-screen hidden">
    <div class="modal-card">
      <div class="label" id="gameover-reason" style="color:var(--magenta); font-size:14px;">TIME EXPIRED</div>
      <h2 class="game-logo" style="font-size:38px; margin-top:4px;">RUN COMPLETE</h2>
      <div class="rank-badge" id="go-rank">RANK S</div>
      <div class="results-grid">
        <div class="res-item"><div class="label">Final Score</div><div class="res-val" id="go-score">0</div></div>
        <div class="res-item"><div class="label">Distance Driven</div><div class="res-val" id="go-dist">0.00 km</div></div>
        <div class="res-item"><div class="label">Top Speed</div><div class="res-val" id="go-topspeed">0 km/h</div></div>
        <div class="res-item"><div class="label">Close Overtakes</div><div class="res-val" id="go-overtakes">0</div></div>
        <div class="res-item"><div class="label">Best Combo</div><div class="res-val" id="go-best-combo">x1.0</div></div>
        <div class="res-item"><div class="label">Drift Score</div><div class="res-val" id="go-drift-score">0</div></div>
      </div>
      <div style="display:flex; justify-content:center;">
        <button class="cta-btn" id="btn-restart" style="width:auto;">RACE AGAIN</button>
        <button class="cta-btn secondary" id="btn-garage-go">GARAGE</button>
      </div>
    </div>
  </div>
  <style>
    #od-multi { position:fixed; z-index:80; right:18px; top:18px; width:min(340px,calc(100vw - 36px)); padding:15px; background:rgba(5,10,24,.94); border:1px solid rgba(0,240,255,.65); box-shadow:0 0 28px rgba(0,220,255,.18); color:#eef8ff; font-family:Rajdhani,sans-serif; }
    #od-multi h3 { margin:0 0 8px; color:#00f0ff; font:900 17px Orbitron,sans-serif; letter-spacing:1px; }
    #od-multi p { margin:5px 0 10px; font-size:13px; color:#b8cbe0; }
    #od-multi input { width:100%; padding:10px; margin:5px 0; color:#fff; background:#101b31; border:1px solid #35516e; font:700 16px Orbitron,sans-serif; letter-spacing:2px; }
    #od-multi button { padding:9px 10px; margin:4px 3px 4px 0; background:#082c40; color:#eafaff; border:1px solid #00cfe8; font-weight:800; cursor:pointer; }
    #od-multi .od-status { min-height:18px; color:#9fffe7; font-size:13px; }
    #od-multi .od-code { color:#ffcf52; font:900 25px Orbitron,sans-serif; letter-spacing:4px; }
    @media(max-width:700px){#od-multi{top:auto;bottom:12px;right:10px;width:calc(100vw - 20px);padding:10px} #od-multi p{margin:3px 0 6px}}
    #od-race { position:fixed; z-index:79; right:18px; top:250px; width:min(340px,calc(100vw - 36px)); padding:14px; background:rgba(5,10,24,.94); border:1px solid rgba(255,184,0,.62); box-shadow:0 0 25px rgba(255,160,0,.14); color:#eef8ff; font-family:Rajdhani,sans-serif; }
    #od-race h3 { margin:0 0 8px; color:#ffca55; font:900 15px Orbitron,sans-serif; letter-spacing:1px; }
    #od-race .od-race-line { display:flex; justify-content:space-between; gap:8px; margin:5px 0; font-size:14px; }
    #od-race .od-bar { height:9px; background:#18283e; border-radius:8px; overflow:hidden; margin:5px 0 9px; }
    #od-race .od-bar i { display:block; height:100%; width:0%; background:linear-gradient(90deg,#00d9ff,#ffbf36); transition:width .2s; }
    #od-race button { padding:8px 9px; margin:4px 3px 2px 0; background:#30240c; color:#fff4d4; border:1px solid #eebd43; font-weight:800; cursor:pointer; }
    #od-race .od-status { min-height:18px; color:#ffe6a3; font-size:12px; line-height:1.35; }
    #od-race .od-wallet { color:#6fffe2; font:800 13px Orbitron,sans-serif; }
    @media(max-width:700px){#od-race{top:230px;right:10px;width:calc(100vw - 20px);padding:10px}}
  </style>
  <div id="od-multi">
    <h3>ONLINE RACE</h3>
    <p>방을 만들고 친구에게 초대 코드를 보내세요. 두 사람 모두 인터넷 연결이 필요합니다.</p>
    <div id="od-room-code" class="od-code">------</div>
    <button id="od-create">방 만들기</button><button id="od-copy">코드 복사</button>
    <input id="od-join-code" maxlength="6" placeholder="친구 초대 코드 6자리" inputmode="numeric" />
    <button id="od-join">코드로 참가</button><button id="od-hide">접기</button>
    <div id="od-status" class="od-status">온라인 연결 전</div>
  </div>
  <div id="od-race">
    <h3>🏁 FRIEND RACE // 5 KM</h3>
    <div class="od-race-line"><span>나의 진행도</span><b id="od-me-dist">0.00 / 5.00 km</b></div>
    <div class="od-bar"><i id="od-me-bar"></i></div>
    <div class="od-race-line"><span>친구 진행도</span><b id="od-friend-dist">대기 중</b></div>
    <div class="od-bar"><i id="od-friend-bar"></i></div>
    <div class="od-status" id="od-race-status">친구와 연결한 뒤 주행을 시작하세요. 먼저 5km를 달리면 승리!</div>
    <div class="od-race-line"><span>보유 코인</span><b class="od-wallet" id="od-wallet">0</b></div>
    <div class="od-race-line"><span>튜닝 레벨</span><b id="od-tune-level">Lv.0</b></div>
    <div class="od-race-line"><span>네온 스킨</span><b id="od-neon-state">미보유</b></div>
    <button id="od-buy-tune">엔진 튜닝 300 C</button><button id="od-buy-neon">네온 스킨 500 C</button>
  </div>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js">__CLOSE_SCRIPT__
  <script>
    window.__threeReady.then(function(THREE) {
      if (!THREE) return;
    const HYPERCARS = [
      { id:'ferrari', short:'FERRARI', name:'FERRARI SF90 XX STRADALE',
        origin:'MARANELLO, ITALY // 4.0L V8 TWIN-TURBO HYBRID',
        desc:'1,016 HP Maranello track weapon with fixed carbon rear wing, hood S-duct vents, and ferocious flat-plane V8 scream.',
        paints:[
          {name:'Rosso Corsa',hex:0xd9081f,metal:0.55,rough:0.18,caliper:0xffc800,accent:0x15171e},
          {name:'Giallo Modena',hex:0xffc400,metal:0.45,rough:0.18,caliper:0xd9081f,accent:0x15171e},
          {name:'Nero Daytona',hex:0x13161f,metal:0.88,rough:0.22,caliper:0xe60023,accent:0x2b303d}
        ],
        stats:{topSpeedKmh:356,accel:96,handling:94,nitro:91,grip:1.07,driftSlip:1.0},
        engine:{label:'V8 FLAT-PLANE',cyl:8,pitchMult:1.08,idle:1150,redline:8600,turbo:0.55,rasp:0.82} },
      { id:'lambo', short:'LAMBORGHINI', name:'LAMBORGHINI REVUELTO',
        origin:"SANT'AGATA, ITALY // 6.5L NATURALLY ASPIRATED V12",
        desc:'1,001 HP angular V12 flagship with signature Y-LED DRLs, high-exit hexagonal twin exhausts, and spine-tingling 9,500 RPM howl.',
        paints:[
          {name:'Verde Mantis',hex:0x67e815,metal:0.62,rough:0.18,caliper:0x11131a,accent:0x13151c},
          {name:'Arancio Apodis',hex:0xff4800,metal:0.62,rough:0.18,caliper:0xffb800,accent:0x13151c},
          {name:'Grigio Acheso',hex:0x3b4252,metal:0.78,rough:0.22,caliper:0x67e815,accent:0x111318}
        ],
        stats:{topSpeedKmh:362,accel:95,handling:88,nitro:92,grip:1.01,driftSlip:1.08},
        engine:{label:'6.5L V12 NA',cyl:12,pitchMult:1.18,idle:1250,redline:9500,turbo:0.0,rasp:0.96} },
      { id:'porsche', short:'PORSCHE', name:'PORSCHE 911 GT3 RS',
        origin:'STUTTGART, GERMANY // 4.0L FLAT-6 (9,000 RPM)',
        desc:'Pure motorsport downforce machine featuring iconic fastback roof, quad-point LED headlamps, and towering swan-neck DRS wing.',
        paints:[
          {name:'Guards Red',hex:0xdc1424,metal:0.42,rough:0.17,caliper:0xffc800,accent:0x15171e},
          {name:'Shark Blue',hex:0x008cff,metal:0.45,rough:0.17,caliper:0xffc800,accent:0x13161d},
          {name:'GT Silver',hex:0xb6c0ce,metal:0.85,rough:0.20,caliper:0xd9081f,accent:0x15171e}
        ],
        stats:{topSpeedKmh:334,accel:90,handling:99,nitro:87,grip:1.16,driftSlip:0.92},
        engine:{label:'4.0L FLAT-6',cyl:6,pitchMult:1.12,idle:1100,redline:9000,turbo:0.0,rasp:0.86} },
      { id:'mclaren', short:'MCLAREN', name:'MCLAREN 765LT',
        origin:'WOKING, UK // 4.0L TWIN-TURBO V8 LONGTAIL',
        desc:'Ultralight carbon teardrop hyper-coupe with undercut aero doors, top-exit quad titanium exhausts, and explosive turbo punch.',
        paints:[
          {name:'Papaya Spark',hex:0xff6200,metal:0.68,rough:0.18,caliper:0x00d8ff,accent:0x12141c},
          {name:'Lantana Purple',hex:0x6d18a8,metal:0.72,rough:0.18,caliper:0xffb800,accent:0x11131a},
          {name:'MSO Carbon Black',hex:0x151822,metal:0.86,rough:0.20,caliper:0xff6200,accent:0x262b38}
        ],
        stats:{topSpeedKmh:352,accel:96,handling:95,nitro:91,grip:1.09,driftSlip:0.98},
        engine:{label:'4.0L V8 TURBO',cyl:8,pitchMult:0.96,idle:1100,redline:8500,turbo:0.78,rasp:0.70} },
      { id:'bugatti', short:'BUGATTI', name:'BUGATTI CHIRON SUPER SPORT',
        origin:'MOLSHEIM, FRANCE // 8.0L QUAD-TURBO W16',
        desc:'1,578 HP quad-turbo W16 icon built for 400+ km/h dominance. Features signature horseshoe grille and silver C-line sweep.',
        paints:[
          {name:'French Racing Blue',hex:0x0b52ff,metal:0.78,rough:0.16,caliper:0xd9081f,accent:0x090b12},
          {name:'Nocturne Gold',hex:0x11131a,metal:0.90,rough:0.19,caliper:0xffb800,accent:0xc28f2c},
          {name:'Atlantic Crimson',hex:0x9b0820,metal:0.80,rough:0.17,caliper:0xffb800,accent:0x0c0e14}
        ],
        stats:{topSpeedKmh:392,accel:95,handling:84,nitro:99,grip:0.98,driftSlip:1.12},
        engine:{label:'8.0L W16 QUAD',cyl:16,pitchMult:0.74,idle:950,redline:7200,turbo:0.92,rasp:0.62} },
      { id:'koenigsegg', short:'KOENIGSEGG', name:'KOENIGSEGG JESKO ABSOLUT',
        origin:'ÄNGELHOLM, SWEDEN // 5.0L TWIN-TURBO V8',
        desc:'1,600 HP low-drag Swedish megacar with wraparound fighter-jet canopy, twin vertical rear stabilizers, and razor acceleration.',
        paints:[
          {name:'Tang Orange',hex:0xff5214,metal:0.68,rough:0.17,caliper:0x00f0ff,accent:0x13161f},
          {name:'Crystal White',hex:0xe6edf8,metal:0.48,rough:0.15,caliper:0xff4200,accent:0x13161f},
          {name:'Graphite Carbon',hex:0x1f2430,metal:0.88,rough:0.20,caliper:0x52ff9b,accent:0x0d1017}
        ],
        stats:{topSpeedKmh:398,accel:98,handling:90,nitro:96,grip:1.04,driftSlip:1.04},
        engine:{label:'5.0L V8 LST',cyl:8,pitchMult:1.02,idle:1200,redline:8800,turbo:0.86,rasp:0.88} }
    ];
    const COURSES = [
      { id:'tokyo', short:'NEO TOKYO', name:'NEO TOKYO EXPRESSWAY', skyTop:0x050a1e, skyHor:0x162658,
        fogColor:0x0c1430, fogDensity:0.0022, groundColor:0x070b18, roadBg:'#151924', edgeLine:'#00e5ff',
        centerLine:'#ffb800', neonA:0x00f0ff, neonB:0xff1e6e, railColor:0x3b4863,
        bldgColors:['#00f0ff','#ff1e6e','#7e68ff'],
        sequence:['straight','curve_left','hill','s_curve','tunnel','overpass','bridge','hairpin_right','boost_straight'] },
      { id:'amalfi', short:'AMALFI COAST', name:'MONACO & AMALFI COASTAL HIGHWAY', skyTop:0x131a42, skyHor:0xff6a3c,
        fogColor:0x261d3a, fogDensity:0.0018, groundColor:0x08203e, roadBg:'#1c1f29', edgeLine:'#ffffff',
        centerLine:'#ffaa2b', neonA:0xffb800, neonB:0x00d4ff, railColor:0x5b6475,
        bldgColors:['#ffd37a','#ff825c','#98e2ff'],
        sequence:['curve_right','hill','bridge','hairpin_left','tunnel','s_curve','boost_straight','curve_left','overpass'] },
      { id:'alpine', short:'ALPINE PASS', name:'SWISS ALPINE TOUGE PASS', skyTop:0x061028, skyHor:0x294d84,
        fogColor:0x132244, fogDensity:0.0020, groundColor:0x0e182c, roadBg:'#191d28', edgeLine:'#72f2ff',
        centerLine:'#ffdd33', neonA:0x50ffb1, neonB:0x3ba8ff, railColor:0x68768a,
        bldgColors:['#8cf2ff','#a8ffcf','#ffd37a'],
        sequence:['hill','hairpin_left','s_curve','tunnel','hairpin_right','bridge','curve_left','hill','boost_straight'] },
      { id:'nevada', short:'NEVADA CANYON', name:'NEVADA HYPER-CANYON', skyTop:0x0d091c, skyHor:0xb83830,
        fogColor:0x241326, fogDensity:0.0017, groundColor:0x231316, roadBg:'#1b1922', edgeLine:'#ff5522',
        centerLine:'#ffd200', neonA:0xff5a1f, neonB:0xffc800, railColor:0x624d4a,
        bldgColors:['#ff7b3a','#ffd25a','#ff3b6b'],
        sequence:['boost_straight','curve_left','overpass','s_curve','hill','curve_right','tunnel','boost_straight','bridge'] }
    ];
    class RealEngineAudio {
      constructor() {
        this.ctx=null; this.muted=false; this.ready=false; this.master=null;
        this.oscFund=null; this.oscHarm2=null; this.oscSub=null;
        this.engFilter=null; this.engResonance=null; this.engGain=null;
        this.intakeGain=null; this.turboOsc=null; this.turboGain=null;
        this.screechGain=null; this.noiseBuf=null;
        this.currentRpm=1100; this.currentGear=1; this.lastThrottle=0; this.popCooldown=0;
      }
      _makeDistortionCurve(amount=28) {
        const n=256, curve=new Float32Array(n);
        for(let i=0;i<n;i++){
          const x=(i*2)/n-1;
          curve[i]=((3+amount)*x*20*(Math.PI/180))/(Math.PI+amount*Math.abs(x));
        }
        return curve;
      }
      init() {
        if (this.ready) { if (this.ctx.state==='suspended') this.ctx.resume(); return; }
        const AudioCtx = window.AudioContext || window.webkitAudioContext; if (!AudioCtx) return;
        this.ctx = new AudioCtx(); if (this.ctx.state==='suspended') this.ctx.resume().catch(()=>{});
        this.master = this.ctx.createGain(); this.master.gain.value = this.muted?0:0.42; this.master.connect(this.ctx.destination);
        const shaper = this.ctx.createWaveShaper(); shaper.curve = this._makeDistortionCurve(12); shaper.oversample = '2x';
        this.engResonance = this.ctx.createBiquadFilter(); this.engResonance.type='peaking';
        this.engResonance.frequency.value=125; this.engResonance.Q.value=1.35; this.engResonance.gain.value=4.5;
        this.engFilter = this.ctx.createBiquadFilter(); this.engFilter.type='lowpass';
        this.engFilter.frequency.value=520; this.engFilter.Q.value=0.85;
        this.engGain = this.ctx.createGain(); this.engGain.gain.value=0;
        this.oscFund = this.ctx.createOscillator(); this.oscFund.type='sawtooth'; this.oscFund.frequency.value=48;
        this.oscHarm2 = this.ctx.createOscillator(); this.oscHarm2.type='triangle'; this.oscHarm2.frequency.value=96;
        this.oscSub = this.ctx.createOscillator(); this.oscSub.type='triangle'; this.oscSub.frequency.value=24;
        const subGain=this.ctx.createGain(); subGain.gain.value=0.72;
        const harm2Gain=this.ctx.createGain(); harm2Gain.gain.value=0.55;
        this.oscFund.connect(shaper); this.oscHarm2.connect(harm2Gain); harm2Gain.connect(shaper);
        this.oscSub.connect(subGain); subGain.connect(shaper);
        shaper.connect(this.engResonance); this.engResonance.connect(this.engFilter);
        this.engFilter.connect(this.engGain); this.engGain.connect(this.master);
        this.oscFund.start(); this.oscHarm2.start(); this.oscSub.start();
        const bufSize = this.ctx.sampleRate*2; this.noiseBuf = this.ctx.createBuffer(1,bufSize,this.ctx.sampleRate);
        const data=this.noiseBuf.getChannelData(0); for(let i=0;i<bufSize;i++) data[i]=Math.random()*2-1;
        const intakeSrc=this.ctx.createBufferSource(); intakeSrc.buffer=this.noiseBuf; intakeSrc.loop=true;
        const intakeBP=this.ctx.createBiquadFilter(); intakeBP.type='bandpass'; intakeBP.frequency.value=680; intakeBP.Q.value=1.4;
        this.intakeGain=this.ctx.createGain(); this.intakeGain.gain.value=0;
        intakeSrc.connect(intakeBP); intakeBP.connect(this.intakeGain); this.intakeGain.connect(this.master); intakeSrc.start();
        this.turboOsc=this.ctx.createOscillator(); this.turboOsc.type='sine'; this.turboOsc.frequency.value=1800;
        this.turboGain=this.ctx.createGain(); this.turboGain.gain.value=0;
        this.turboOsc.connect(this.turboGain); this.turboGain.connect(this.master); this.turboOsc.start();
        const screechSrc=this.ctx.createBufferSource(); screechSrc.buffer=this.noiseBuf; screechSrc.loop=true;
        const screechBP=this.ctx.createBiquadFilter(); screechBP.type='bandpass'; screechBP.frequency.value=1150; screechBP.Q.value=6.5;
        this.screechGain=this.ctx.createGain(); this.screechGain.gain.value=0;
        screechSrc.connect(screechBP); screechBP.connect(this.screechGain); this.screechGain.connect(this.master); screechSrc.start();
        this.ready=true;
      }
      setMuted(m) { this.muted=m; if (this.master && this.ctx) this.master.gain.setTargetAtTime(m?0:0.42, this.ctx.currentTime, 0.04); }
      playExhaustPop(strength=1) {
        if(!this.ready||this.muted||!this.noiseBuf) return; const t=this.ctx.currentTime;
        const src=this.ctx.createBufferSource(); src.buffer=this.noiseBuf;
        const lp=this.ctx.createBiquadFilter(); lp.type='lowpass';
        lp.frequency.setValueAtTime(650,t); lp.frequency.exponentialRampToValueAtTime(110,t+0.09);
        const g=this.ctx.createGain(); g.gain.setValueAtTime(0.24*strength,t); g.gain.exponentialRampToValueAtTime(0.001,t+0.11);
        src.connect(lp); lp.connect(g); g.connect(this.master); src.start(t); src.stop(t+0.12);
      }
      playImpact(intensity=1) {
        if(!this.ready||this.muted) return; const t=this.ctx.currentTime;
        const osc=this.ctx.createOscillator(), g=this.ctx.createGain();
        osc.type='triangle'; osc.frequency.setValueAtTime(125,t); osc.frequency.exponentialRampToValueAtTime(28,t+0.22);
        g.gain.setValueAtTime(0.55*Math.min(1.2,intensity),t); g.gain.exponentialRampToValueAtTime(0.001,t+0.25);
        osc.connect(g); g.connect(this.master); osc.start(t); osc.stop(t+0.26); this.playExhaustPop(0.9);
      }
      playChime(f1=680,f2=1040) {
        if(!this.ready||this.muted) return; const t=this.ctx.currentTime;
        const osc=this.ctx.createOscillator(), g=this.ctx.createGain();
        osc.type='sine'; osc.frequency.setValueAtTime(f1,t); osc.frequency.exponentialRampToValueAtTime(f2,t+0.14);
        g.gain.setValueAtTime(0.18,t); g.gain.exponentialRampToValueAtTime(0.001,t+0.24);
        osc.connect(g); g.connect(this.master); osc.start(t); osc.stop(t+0.25);
      }
      update(dt,speedMs,maxSpeedMs,isReverse,throttle,driftIntensity,nitroActive,engineSpec,active) {
        if(!this.ready||!this.ctx) return; const t=this.ctx.currentTime;
        if(!active){
          this.engGain.gain.setTargetAtTime(0,t,0.08); this.intakeGain.gain.setTargetAtTime(0,t,0.06);
          this.turboGain.gain.setTargetAtTime(0,t,0.06); this.screechGain.gain.setTargetAtTime(0,t,0.05); return;
        }
        const absSpd=Math.abs(speedMs), speedRatio=THREE.MathUtils.clamp(absSpd/(maxSpeedMs*1.15),0,1);
        const gearRatios=[0,0.16,0.29,0.44,0.60,0.76,0.90,1.08];
        let gear=isReverse?0:1; if(!isReverse){ for(let g=1;g<=7;g++){ gear=g; if(speedRatio<gearRatios[g]) break; } }
        if(!isReverse && gear>this.currentGear && throttle>0) this.playExhaustPop(0.85);
        if(this.lastThrottle>0 && throttle===0 && this.currentRpm>engineSpec.redline*0.62 && this.popCooldown<=0){
          this.playExhaustPop(0.65); this.popCooldown=0.45;
        }
        if(this.popCooldown>0) this.popCooldown-=dt; this.lastThrottle=throttle; this.currentGear=gear;
        const lowR=isReverse?0:gearRatios[gear-1]*0.72, highR=isReverse?0.24:gearRatios[gear];
        const inGearNorm=THREE.MathUtils.clamp((speedRatio-lowR)/Math.max(0.08,highR-lowR),0,1);
        const targetRpm=engineSpec.idle+inGearNorm*(engineSpec.redline-engineSpec.idle)+(throttle&&absSpd<2?1800:0)+(nitroActive?600:0);
        this.currentRpm=THREE.MathUtils.lerp(this.currentRpm,Math.min(engineSpec.redline+300,targetRpm),14*dt);
        const fBase=(this.currentRpm/60)*(engineSpec.cyl/4)*engineSpec.pitchMult;
        const fHarm=fBase*(engineSpec.cyl===12?1.5:2.0), fSub=fBase*0.5;
        this.oscFund.frequency.setTargetAtTime(fBase,t,0.025);
        this.oscHarm2.frequency.setTargetAtTime(fHarm,t,0.025);
        this.oscSub.frequency.setTargetAtTime(fSub,t,0.025);
        const rpmNorm=THREE.MathUtils.clamp((this.currentRpm-engineSpec.idle)/(engineSpec.redline-engineSpec.idle),0,1);
        const cutoff=380+rpmNorm*(1450+engineSpec.rasp*900)+(throttle?620:0)+(nitroActive?420:0);
        this.engFilter.frequency.setTargetAtTime(cutoff,t,0.04);
        this.engResonance.frequency.setTargetAtTime(95+rpmNorm*125,t,0.06);
        this.engGain.gain.setTargetAtTime(0.11+throttle*0.16+rpmNorm*0.10+(nitroActive?0.045:0),t,0.04);
        this.intakeGain.gain.setTargetAtTime((throttle*0.065+(nitroActive?0.075:0))*(0.22+rpmNorm*0.78),t,0.07);
        if(engineSpec.turbo>0){
          this.turboOsc.frequency.setTargetAtTime(1600+rpmNorm*2400+(nitroActive?800:0),t,0.06);
          this.turboGain.gain.setTargetAtTime(engineSpec.turbo*throttle*rpmNorm*0.028,t,0.06);
        } else { this.turboGain.gain.setTargetAtTime(0,t,0.05); }
        this.screechGain.gain.setTargetAtTime(Math.min(0.22,driftIntensity*0.24),t,0.04);
        return { gear:isReverse?'R':gear, rpm:Math.round(this.currentRpm), rpmNorm };
      }
    }
    function disposeObjectTree(root,disposeMaterials=false){
      root.traverse(obj=>{
        if(obj.geometry) obj.geometry.dispose();
        if(disposeMaterials&&obj.material){
          const mats=Array.isArray(obj.material)?obj.material:[obj.material];
          for(const mat of mats) mat.dispose();
        }
      });
    }
    function mergeStaticGeometries(geometries) {
      let totalVerts=0;
      for(const sg of geometries){ const cg=sg.index?sg.toNonIndexed():sg; totalVerts+=cg.attributes.position.count; if(cg!==sg) cg.dispose(); }
      const posArr=new Float32Array(totalVerts*3), normArr=new Float32Array(totalVerts*3), uvArr=new Float32Array(totalVerts*2);
      let o3=0, o2=0;
      for(const sg of geometries){
        const ng=sg.index?sg.toNonIndexed():sg;
        const p=ng.attributes.position.array, n=ng.attributes.normal?ng.attributes.normal.array:null, u=ng.attributes.uv?ng.attributes.uv.array:null;
        posArr.set(p,o3); if(n) normArr.set(n,o3); if(u) uvArr.set(u,o2);
        o3+=p.length; o2+=(p.length/3)*2; if(ng!==sg) ng.dispose(); sg.dispose();
      }
      const merged=new THREE.BufferGeometry();
      merged.setAttribute('position',new THREE.BufferAttribute(posArr,3));
      merged.setAttribute('normal',new THREE.BufferAttribute(normArr,3));
      merged.setAttribute('uv',new THREE.BufferAttribute(uvArr,2));
      return merged;
    }
    function createSkyTexture(topHex,horHex){
      const c=document.createElement('canvas'); c.width=64; c.height=256; const ctx=c.getContext('2d'), g=ctx.createLinearGradient(0,0,0,256);
      const topCss='#'+topHex.toString(16).padStart(6,'0'), horCss='#'+horHex.toString(16).padStart(6,'0');
      g.addColorStop(0.0,topCss); g.addColorStop(0.50,horCss); g.addColorStop(0.56,topCss); g.addColorStop(1.0,'#04060d');
      ctx.fillStyle=g; ctx.fillRect(0,0,64,256); const tex=new THREE.CanvasTexture(c); tex.encoding=THREE.sRGBEncoding; return tex;
    }
    function createEnvTexture(){
      const c=document.createElement('canvas'); c.width=256; c.height=128; const ctx=c.getContext('2d'), g=ctx.createLinearGradient(0,0,0,128);
      g.addColorStop(0,'#0a1638'); g.addColorStop(0.5,'#3b5c9e'); g.addColorStop(0.55,'#12182b'); g.addColorStop(1,'#04060d');
      ctx.fillStyle=g; ctx.fillRect(0,0,256,128); ctx.fillStyle='#ffffff'; ctx.globalAlpha=0.55;
      for(let i=0;i<36;i++) ctx.fillRect(Math.random()*256,48+Math.random()*20,14,3);
      ctx.globalAlpha=1; const tex=new THREE.CanvasTexture(c); tex.mapping=THREE.EquirectangularReflectionMapping; tex.encoding=THREE.sRGBEncoding; return tex;
    }
    function createAsphaltTexture(course){
      const c=document.createElement('canvas'); c.width=1024; c.height=1024; const ctx=c.getContext('2d');
      ctx.fillStyle=course.roadBg; ctx.fillRect(0,0,1024,1024);
      for(let i=0;i<36000;i++){
        const v=17+Math.floor(Math.random()*25); ctx.fillStyle=`rgba(${v},${v+2},${v+5},${0.22+Math.random()*0.38})`;
        ctx.fillRect(Math.random()*1024,Math.random()*1024,1+Math.random()*2,1+Math.random()*3);
      }
      for(let lane=0;lane<6;lane++){
        const cx=(lane+0.5)*(1024/6); ctx.fillStyle='rgba(0,0,0,0.16)'; ctx.fillRect(cx-42,0,84,1024);
        ctx.fillStyle='rgba(115,125,140,0.10)'; ctx.fillRect(cx-23,0,46,1024);
      }
      ctx.fillStyle='rgba(235,245,255,0.88)';
      for(let lane=1;lane<=5;lane++){ const x=Math.round(lane*1024/6); for(let y=0;y<1024;y+=112) ctx.fillRect(x-2,y,4,58); }
      ctx.fillStyle=course.edgeLine; ctx.fillRect(8,0,5,1024); ctx.fillRect(1011,0,5,1024);
      ctx.fillStyle='rgba(255,255,255,0.78)'; ctx.fillRect(24,0,3,1024); ctx.fillRect(997,0,3,1024);
      for(let y=0;y<1024;y+=34){
        ctx.fillStyle=(Math.floor(y/34)%2)?'rgba(255,45,45,0.72)':'rgba(255,255,255,0.78)';
        ctx.fillRect(0,y,17,17); ctx.fillRect(1007,y,17,17);
      }
      const tex=new THREE.CanvasTexture(c); tex.wrapS=THREE.RepeatWrapping; tex.wrapT=THREE.RepeatWrapping; tex.anisotropy=8; tex.encoding=THREE.sRGBEncoding; return tex;
    }
    function createAsphaltRoughnessTexture(){
      const c=document.createElement('canvas'); c.width=1024; c.height=1024; const ctx=c.getContext('2d');
      ctx.fillStyle='#b8b8b8'; ctx.fillRect(0,0,1024,1024);
      for(let i=0;i<24000;i++){ const v=125+Math.floor(Math.random()*100); ctx.fillStyle=`rgb(${v},${v},${v})`; ctx.fillRect(Math.random()*1024,Math.random()*1024,1+Math.random()*2,1+Math.random()*3); }
      for(let lane=0;lane<6;lane++){ const cx=(lane+0.5)*(1024/6); ctx.fillStyle='rgb(78,78,78)'; ctx.fillRect(cx-34,0,68,1024); }
      const tex=new THREE.CanvasTexture(c); tex.wrapS=tex.wrapT=THREE.RepeatWrapping; tex.anisotropy=8; return tex;
    }
    function createBuildingTexture(accentHex){
      const c=document.createElement('canvas'); c.width=128; c.height=256; const ctx=c.getContext('2d');
      ctx.fillStyle='#090d1a'; ctx.fillRect(0,0,128,256); const cols=6, rows=16, cw=128/cols, rh=256/rows;
      for(let r=0;r<rows;r++){
        const lit=Math.random()>0.25;
        for(let col=0;col<cols;col++){
          if(lit&&Math.random()>0.36){
            ctx.fillStyle=Math.random()<0.6?accentHex:'#d8f2ff'; ctx.globalAlpha=0.5+Math.random()*0.5;
            ctx.fillRect(col*cw+3,r*rh+3,cw-6,rh-6);
          }
        }
      }
      ctx.globalAlpha=1; const tex=new THREE.CanvasTexture(c); tex.wrapS=THREE.RepeatWrapping; tex.wrapT=THREE.RepeatWrapping; tex.encoding=THREE.sRGBEncoding; return tex;
    }
    function createHypercarModel(spec, paintIndex=0) {
      const paint=spec.paints[paintIndex]||spec.paints[0], root=new THREE.Group(), chassis=new THREE.Group(); root.add(chassis);
      const bodyMat=new THREE.MeshStandardMaterial({color:paint.hex,metalness:paint.metal,roughness:paint.rough,envMapIntensity:1.35});
      const accentMat=new THREE.MeshStandardMaterial({color:paint.accent,metalness:0.45,roughness:0.34});
      const carbonMat=new THREE.MeshStandardMaterial({color:0x13161f,metalness:0.4,roughness:0.38});
      const glassMat=new THREE.MeshStandardMaterial({color:0x091326,metalness:0.9,roughness:0.08,envMapIntensity:1.6});
      const headlightMat=new THREE.MeshBasicMaterial({color:0xe6fbff});
      const taillightMat=new THREE.MeshStandardMaterial({color:0xff1122,emissive:0xff1122,emissiveIntensity:1.5});
      const reverseMat=new THREE.MeshStandardMaterial({color:0x333333,emissive:0xffffff,emissiveIntensity:0});
      const caliperMat=new THREE.MeshStandardMaterial({color:paint.caliper,metalness:0.45,roughness:0.25});
      const id=spec.id, sideShape=new THREE.Shape();
      if(id==='lambo'){
        sideShape.moveTo(-2.30,0.21); sideShape.lineTo(-2.24,0.36); sideShape.lineTo(-1.02,0.67);
        sideShape.lineTo(-0.32,1.04); sideShape.lineTo(0.45,1.04); sideShape.lineTo(1.22,0.84);
        sideShape.lineTo(2.22,0.78); sideShape.lineTo(2.26,0.38); sideShape.lineTo(2.12,0.21); sideShape.closePath();
      } else if(id==='porsche'){
        sideShape.moveTo(-2.20,0.22); sideShape.lineTo(-2.14,0.42); sideShape.bezierCurveTo(-1.78,0.64,-1.24,0.68,-0.92,0.72);
        sideShape.lineTo(-0.34,1.16); sideShape.bezierCurveTo(0.08,1.24,0.68,1.16,1.32,0.88);
        sideShape.bezierCurveTo(1.68,0.78,1.98,0.74,2.16,0.68); sideShape.lineTo(2.20,0.38); sideShape.lineTo(2.08,0.22); sideShape.closePath();
      } else if(id==='bugatti'){
        sideShape.moveTo(-2.26,0.22); sideShape.lineTo(-2.24,0.46); sideShape.bezierCurveTo(-1.82,0.66,-1.25,0.72,-0.94,0.74);
        sideShape.lineTo(-0.34,1.13); sideShape.bezierCurveTo(0.08,1.21,0.56,1.18,0.96,1.02);
        sideShape.bezierCurveTo(1.42,0.88,1.85,0.84,2.22,0.80); sideShape.lineTo(2.26,0.40); sideShape.lineTo(2.14,0.22); sideShape.closePath();
      } else {
        sideShape.moveTo(-2.26,0.22); sideShape.lineTo(-2.22,0.38); sideShape.bezierCurveTo(-1.85,0.56,-1.28,0.64,-0.95,0.68);
        sideShape.lineTo(-0.35,1.08); sideShape.bezierCurveTo(0.05,1.15,0.48,1.13,0.86,0.95);
        sideShape.bezierCurveTo(1.26,0.81,1.72,0.78,2.18,0.75); sideShape.lineTo(2.24,0.42); sideShape.lineTo(2.12,0.22); sideShape.closePath();
      }
      const centerGeo=new THREE.ExtrudeGeometry(sideShape,{depth:id==='bugatti'?1.56:1.46,bevelEnabled:true,bevelThickness:0.11,bevelSize:0.07,bevelSegments:2,curveSegments:10});
      centerGeo.translate(0,0,-(id==='bugatti'?0.78:0.73)); centerGeo.rotateY(-Math.PI/2); centerGeo.computeVertexNormals();
      chassis.add(new THREE.Mesh(centerGeo,bodyMat));
      const fenderShape=new THREE.Shape();
      fenderShape.moveTo(-2.18,0.24); fenderShape.bezierCurveTo(-1.82,0.68,-1.16,0.74,-0.78,0.62);
      fenderShape.lineTo(-0.30,0.56); fenderShape.bezierCurveTo(0.45,0.62,1.05,0.90,1.56,0.85);
      fenderShape.lineTo(2.18,0.72); fenderShape.lineTo(2.18,0.25); fenderShape.lineTo(-2.18,0.25); fenderShape.closePath();
      for(const side of [-1,1]){
        const fg=new THREE.ExtrudeGeometry(fenderShape,{depth:0.24,bevelEnabled:true,bevelThickness:0.07,bevelSize:0.05,bevelSegments:2,curveSegments:10});
        fg.translate(0,0,-0.12); fg.rotateY(-Math.PI/2); fg.computeVertexNormals();
        const fender=new THREE.Mesh(fg,bodyMat); fender.position.x=side*(id==='bugatti'?0.82:0.78); chassis.add(fender);
        if(id==='bugatti'){
          const cTrim=new THREE.Mesh(new THREE.TorusGeometry(0.46,0.032,8,18,Math.PI*1.12),
            new THREE.MeshStandardMaterial({color:0xd8e0ec,metalness:0.95,roughness:0.14}));
          cTrim.position.set(side*0.99,0.62,0.14); cTrim.rotation.y=side*Math.PI/2;
          cTrim.rotation.z=side>0?-Math.PI*0.55:Math.PI*0.45; chassis.add(cTrim);
        } else {
          const scoop=new THREE.Mesh(new THREE.BoxGeometry(0.14,0.30,0.66),carbonMat);
          scoop.position.set(side*0.91,0.50,0.52); scoop.rotation.y=side*0.14; chassis.add(scoop);
        }
        const skirt=new THREE.Mesh(new THREE.BoxGeometry(0.20,0.06,2.08),carbonMat); skirt.position.set(side*0.95,0.18,0); chassis.add(skirt);
        const mirrorPod=new THREE.Mesh(new THREE.BoxGeometry(0.18,0.075,0.14),bodyMat); mirrorPod.position.set(side*1.01,0.81,-0.42); chassis.add(mirrorPod);
      }
      const canopyShape=new THREE.Shape();
      canopyShape.moveTo(-0.92,0.66); canopyShape.lineTo(-0.34,id==='porsche'?1.15:1.09);
      canopyShape.bezierCurveTo(0.06,id==='porsche'?1.24:1.16,0.52,1.14,0.92,0.94);
      canopyShape.lineTo(1.26,0.78); canopyShape.lineTo(-0.92,0.66);
      const canopyGeo=new THREE.ExtrudeGeometry(canopyShape,{depth:1.16,bevelEnabled:true,bevelThickness:0.08,bevelSize:0.05,bevelSegments:2});
      canopyGeo.translate(0,0,-0.58); canopyGeo.rotateY(-Math.PI/2);
      const canopy=new THREE.Mesh(canopyGeo,glassMat); canopy.position.y=0.02; chassis.add(canopy);
      const splitter=new THREE.Mesh(new THREE.BoxGeometry(2.00,0.05,0.50),carbonMat); splitter.position.set(0,0.18,-2.14); chassis.add(splitter);
      const aeroMat=new THREE.MeshStandardMaterial({color:0x090d15,metalness:0.58,roughness:0.32});
      const grilleMat=new THREE.MeshStandardMaterial({color:0x202936,metalness:0.72,roughness:0.42});
      const lowerGrille=new THREE.Mesh(new THREE.BoxGeometry(id==='bugatti'?0.78:1.18,0.105,0.045),grilleMat);
      lowerGrille.position.set(0,0.31,-2.245); chassis.add(lowerGrille);
      for(const side of [-1,1]){
        const canard=new THREE.Mesh(new THREE.BoxGeometry(0.52,0.035,0.22),aeroMat);
        canard.position.set(side*0.78,0.22,-2.24); canard.rotation.y=side*-0.22; chassis.add(canard);
        const splitterFence=new THREE.Mesh(new THREE.BoxGeometry(0.035,0.12,0.38),aeroMat);
        splitterFence.position.set(side*0.72,0.24,-2.12); chassis.add(splitterFence);
      }
      const ventMat=new THREE.MeshStandardMaterial({color:0x080c13,metalness:0.38,roughness:0.48}), ventCount=id==='bugatti'?2:3;
      for(let v=0;v<ventCount;v++){
        const z=-1.72+v*0.20;
        for(const side of [-1,1]){
          const vent=new THREE.Mesh(new THREE.BoxGeometry(id==='lambo'?0.16:0.12,0.018,0.13),ventMat);
          vent.position.set(side*(id==='bugatti'?0.43:0.48),0.405,z); vent.rotation.x=-0.10; chassis.add(vent);
        }
      }
      const seamMat=new THREE.LineBasicMaterial({color:0x090d14,transparent:true,opacity:0.78});
      for(const side of [-1,1]){
        const sp=[new THREE.Vector3(side*0.965,0.34,-0.55),new THREE.Vector3(side*0.982,0.48,-0.18),
          new THREE.Vector3(side*0.975,0.52,0.42),new THREE.Vector3(side*0.94,0.32,0.88)];
        chassis.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(sp),seamMat));
        const intake=new THREE.Mesh(new THREE.BoxGeometry(0.045,0.23,id==='mclaren'||id==='koenigsegg'?0.64:0.48),ventMat);
        intake.position.set(side*0.985,0.57,0.68); intake.rotation.x=-0.18; chassis.add(intake);
        const ib=new THREE.Mesh(new THREE.BoxGeometry(0.035,0.035,0.42),accentMat); ib.position.set(side*1.005,0.62,0.68); chassis.add(ib);
      }
      if(id==='bugatti'){ const grille=new THREE.Mesh(new THREE.BoxGeometry(0.54,0.24,0.08),accentMat); grille.position.set(0,0.34,-2.28); chassis.add(grille); }
      for(const side of [-1,1]){
        if(id==='lambo'){
          const ys=new THREE.Mesh(new THREE.BoxGeometry(0.32,0.036,0.18),headlightMat); ys.position.set(side*0.68,0.47,-2.06); ys.rotation.y=side*-0.28; chassis.add(ys);
          const yb=new THREE.Mesh(new THREE.BoxGeometry(0.18,0.032,0.14),headlightMat); yb.position.set(side*0.78,0.51,-2.02); yb.rotation.z=side*0.45; chassis.add(yb);
        } else if(id==='porsche'){
          const drl=new THREE.Mesh(new THREE.TorusGeometry(0.09,0.018,8,14),headlightMat); drl.position.set(side*0.68,0.59,-2.06); drl.rotation.x=0.4; chassis.add(drl);
        } else {
          const hl=new THREE.Mesh(new THREE.BoxGeometry(0.34,0.042,0.22),headlightMat); hl.position.set(side*0.68,0.50,-2.05); hl.rotation.x=0.28; hl.rotation.y=side*-0.24; chassis.add(hl);
        }
      }
      const beamGeo=new THREE.PlaneGeometry(3.4,24); beamGeo.rotateX(-Math.PI/2);
      const beam=new THREE.Mesh(beamGeo,new THREE.MeshBasicMaterial({color:0xdff6ff,transparent:true,opacity:0.10,blending:THREE.AdditiveBlending,depthWrite:false}));
      beam.position.set(0,0.08,-14); chassis.add(beam);
      const diffuser=new THREE.Mesh(new THREE.BoxGeometry(1.90,0.20,0.28),carbonMat); diffuser.position.set(0,0.24,2.20); chassis.add(diffuser);
      for(let fin=-2;fin<=2;fin++){ const df=new THREE.Mesh(new THREE.BoxGeometry(0.035,0.18,0.48),carbonMat); df.position.set(fin*0.30,0.22,2.25); df.rotation.x=-0.10; chassis.add(df); }
      const wingHeight=id==='porsche'?1.18:id==='lambo'?1.12:id==='ferrari'?1.04:id==='koenigsegg'?1.10:0.96;
      const wingWidth=id==='porsche'||id==='lambo'?2.04:1.92;
      const wingBlade=new THREE.Mesh(new THREE.BoxGeometry(wingWidth,0.045,0.32),carbonMat); wingBlade.position.set(0,wingHeight,2.10); wingBlade.rotation.x=0.12; chassis.add(wingBlade);
      for(const side of [-1,1]){
        const pylon=new THREE.Mesh(new THREE.BoxGeometry(0.042,wingHeight-0.74,0.18),carbonMat);
        pylon.position.set(side*(id==='porsche'?0.44:0.54),(wingHeight+0.74)*0.5,2.06); pylon.rotation.x=id==='porsche'?0.18:-0.22; chassis.add(pylon);
        const endp=new THREE.Mesh(new THREE.BoxGeometry(0.032,id==='koenigsegg'?0.36:0.16,0.36),bodyMat);
        endp.position.set(side*(wingWidth*0.5),wingHeight-0.01,2.10); chassis.add(endp);
      }
      if(id==='bugatti'||id==='porsche'){ const fb=new THREE.Mesh(new THREE.BoxGeometry(1.76,0.046,0.08),taillightMat); fb.position.set(0,0.64,2.25); chassis.add(fb); }
      else { for(const side of [-1,1]){ const tl=new THREE.Mesh(new THREE.BoxGeometry(0.48,0.048,0.08),taillightMat); tl.position.set(side*0.62,0.66,2.25); chassis.add(tl); } }
      for(const side of [-1,1]){ const rl=new THREE.Mesh(new THREE.BoxGeometry(0.22,0.045,0.08),reverseMat); rl.position.set(side*0.55,0.56,2.25); chassis.add(rl); }
      const exhaustFlames=[], pipeGeo=new THREE.CylinderGeometry(0.055,0.062,0.18,10).rotateX(Math.PI/2);
      const pipeMat=new THREE.MeshStandardMaterial({color:0xc4d0e4,metalness:0.92,roughness:0.16});
      const flameGeo=new THREE.ConeGeometry(0.075,0.72,8).rotateX(Math.PI/2); flameGeo.translate(0,0,0.35);
      const flameMat=new THREE.MeshBasicMaterial({color:0x00f0ff,transparent:true,opacity:0,blending:THREE.AdditiveBlending,depthWrite:false});
      const pipeLayout=id==='mclaren'?[[-0.22,0.72,2.02],[-0.08,0.72,2.02],[0.08,0.72,2.02],[0.22,0.72,2.02]]:
        (id==='porsche'||id==='lambo')?[[-0.12,0.42,2.25],[0.12,0.42,2.25]]:[[-0.28,0.36,2.25],[-0.14,0.36,2.25],[0.14,0.36,2.25],[0.28,0.36,2.25]];
      for(const [px,py,pz] of pipeLayout){
        const pipe=new THREE.Mesh(pipeGeo,pipeMat); pipe.position.set(px,py,pz); chassis.add(pipe);
        const flame=new THREE.Mesh(flameGeo,flameMat); flame.position.set(px,py,pz+0.06); flame.visible=false; chassis.add(flame); exhaustFlames.push(flame);
      }
      const tirePts=[new THREE.Vector2(0.24,-0.15),new THREE.Vector2(0.33,-0.14),new THREE.Vector2(0.355,-0.10),new THREE.Vector2(0.36,0),
        new THREE.Vector2(0.355,0.10),new THREE.Vector2(0.33,0.14),new THREE.Vector2(0.24,0.15)];
      const tireGeo=new THREE.LatheGeometry(tirePts,18).rotateZ(Math.PI/2);
      const tireMat=new THREE.MeshStandardMaterial({color:0x15171e,roughness:0.78,metalness:0.1});
      const rimMat=new THREE.MeshStandardMaterial({color:0xd4dce8,metalness:0.9,roughness:0.18});
      const wheels=[], wheelSpecs=[
        {x:-0.93,y:0.35,z:-1.42,front:true,scaleW:0.92},{x:0.93,y:0.35,z:-1.42,front:true,scaleW:0.92},
        {x:-0.96,y:0.36,z:1.36,front:false,scaleW:1.12},{x:0.96,y:0.36,z:1.36,front:false,scaleW:1.12}
      ];
      for(const ws of wheelSpecs){
        const sp=new THREE.Group(); sp.position.set(ws.x,ws.y,ws.z); root.add(sp);
        const cal=new THREE.Mesh(new THREE.BoxGeometry(0.08,0.18,0.11),caliperMat); cal.position.set(ws.x<0?0.04:-0.04,0.04,0.14); sp.add(cal);
        const sg=new THREE.Group(); sp.add(sg); const tire=new THREE.Mesh(tireGeo,tireMat); tire.scale.x=ws.scaleW; sg.add(tire);
        sg.add(new THREE.Mesh(new THREE.CylinderGeometry(0.245,0.245,0.26*ws.scaleW,16,1,true).rotateZ(Math.PI/2),rimMat));
        const rotor=new THREE.Mesh(new THREE.CylinderGeometry(0.205,0.205,0.035,24),new THREE.MeshStandardMaterial({color:0x7f8998,metalness:0.88,roughness:0.34}));
        rotor.rotation.z=Math.PI/2; rotor.position.x=ws.x<0?0.045:-0.045; sg.add(rotor);
        for(let s=0;s<10;s++){
          const spoke=new THREE.Mesh(new THREE.BoxGeometry(0.022,0.43,0.032),rimMat);
          spoke.position.x=ws.x<0?-0.085:0.085; spoke.rotation.x=(s/10)*Math.PI; spoke.rotation.z=(s%2?0.10:-0.10); sg.add(spoke);
        }
        const hub=new THREE.Mesh(new THREE.CylinderGeometry(0.075,0.075,0.045,16),accentMat);
        hub.rotation.z=Math.PI/2; hub.position.x=ws.x<0?-0.11:0.11; sg.add(hub);
        wheels.push({steerPivot:sp,spinGroup:sg,front:ws.front});
      }
      return { root, chassis, taillightMat, reverseMat, flameMat, exhaustFlames, wheels };
    }
    class TrackWorld {
      constructor(scene){
        this.scene=scene; this.nodes=[]; this.chunks=new Map(); this.boostPads=[]; this.checkpoints=[];
        this.nodeStep=14; this.chunkNodes=6; this.halfWidth=28.0;
        this.headPos=new THREE.Vector3(0,0,0); this.headYaw=0; this.headPitch=0; this.headBank=0; this.headS=0;
        this.sectionQueue=[]; this.seqCursor=0; this.course=COURSES[0];
        this.roadMat=new THREE.MeshStandardMaterial({roughness:0.62,metalness:0.12});
        this.roadMat.roughnessMap=createAsphaltRoughnessTexture();
        this.shoulderMat=new THREE.MeshStandardMaterial({color:0x687080,roughness:0.88,metalness:0.04});
        this.curbRedMat=new THREE.MeshStandardMaterial({color:0xd83b42,roughness:0.72,metalness:0.05});
        this.curbWhiteMat=new THREE.MeshStandardMaterial({color:0xe8edf4,roughness:0.68,metalness:0.04});
        this.railMat=new THREE.MeshStandardMaterial({color:0x3b4863,metalness:0.7,roughness:0.3});
        this.concreteMat=new THREE.MeshStandardMaterial({color:0x1e2538,roughness:0.8,metalness:0.2});
        this.tunnelMat=new THREE.MeshStandardMaterial({color:0x1a243d,emissive:0x0a1329,roughness:0.55,metalness:0.35,side:THREE.DoubleSide});
        this.neonAMat=new THREE.MeshBasicMaterial({color:0x00f0ff});
        this.neonBMat=new THREE.MeshBasicMaterial({color:0xff1e6e});
        this.boostMat=new THREE.MeshBasicMaterial({color:0x00ffaa,transparent:true,opacity:0.82,side:THREE.DoubleSide});
        this.bldgMats=[]; this.applyCourse(COURSES[0]);
      }
      applyCourse(course){
        this.course=course; this.roadMat.map=createAsphaltTexture(course); this.roadMat.needsUpdate=true;
        this.railMat.color.setHex(course.railColor);
        this.shoulderMat.color.setHex(course.id==='alpine'?0x8b98a8:course.id==='nevada'?0x75665c:course.id==='amalfi'?0x85858a:0x687080);
        this.curbRedMat.color.setHex(course.id==='tokyo'?course.neonB:course.id==='nevada'?0xe35b32:0xd83b42);
        this.neonAMat.color.setHex(course.neonA); this.neonBMat.color.setHex(course.neonB);
        this.bldgMats=course.bldgColors.map(col=>new THREE.MeshStandardMaterial({map:createBuildingTexture(col),roughness:0.45,metalness:0.45}));
        this.reset();
      }
      reset(){
        for(const grp of this.chunks.values()){ this.scene.remove(grp); disposeObjectTree(grp,false); }
        this.chunks.clear(); this.nodes=[]; this.boostPads=[];
        this.headPos.set(0,0,0); this.headYaw=0; this.headPitch=0; this.headBank=0; this.headS=0;
        this.sectionQueue=[]; this.seqCursor=0;
        this._queueSection('straight',210); for(let i=0;i<6;i++) this._planMoreSections(); this.ensureAhead(0);
      }
      _queueSection(type,length){
        const count=Math.max(8,Math.round(length/this.nodeStep));
        const names={
          straight:'HIGH-SPEED STRAIGHT', boost_straight:'HYPER BOOST CORRIDOR', curve_left:'BANKED LEFT SWEEPER',
          curve_right:'BANKED RIGHT SWEEPER', s_curve:'RAPID S-CHICANE', hairpin_left:'LEFT HAIRPIN APEX',
          hairpin_right:'RIGHT HAIRPIN APEX', hill:'SUMMIT & DROP', overpass:'ELEVATED OVERPASS',
          tunnel:'ILLUMINATED TUNNEL', bridge:'CABLE SUSPENSION BRIDGE'
        };
        for(let i=0;i<count;i++) this.sectionQueue.push({type,t:i/(count-1),zone:`${this.course.short} // ${names[type]||'HIGHWAY'}`});
      }
      _planMoreSections(){
        const seq=this.course.sequence, pick=seq[this.seqCursor%seq.length]; this.seqCursor++;
        const len=(pick==='boost_straight'||pick==='straight')?260:210+Math.floor(Math.random()*110);
        this._queueSection(pick,len);
      }
      _pushNextNode(){
        if(this.sectionQueue.length<24) this._planMoreSections();
        const seg=this.sectionQueue.shift(), t=seg.t, bell=Math.sin(t*Math.PI);
        let dYaw=0, targetPitch=0, targetBank=0;
        if(seg.type==='curve_left'){ dYaw=0.044*bell; targetBank=0.11*bell; }
        else if(seg.type==='curve_right'){ dYaw=-0.044*bell; targetBank=-0.11*bell; }
        else if(seg.type==='hairpin_left'){ dYaw=0.072*bell; targetBank=0.14*bell; }
        else if(seg.type==='hairpin_right'){ dYaw=-0.072*bell; targetBank=-0.14*bell; }
        else if(seg.type==='s_curve'){ const w=Math.sin(t*Math.PI*2); dYaw=0.056*w; targetBank=0.11*w; }
        else if(seg.type==='hill'){ targetPitch=0.18*Math.sin(t*Math.PI*2); }
        else if(seg.type==='overpass'){ targetPitch=0.14*Math.sin(t*Math.PI*2); }
        else if(seg.type==='bridge'){ targetPitch=0.08*Math.sin(t*Math.PI*2); }
        this.headYaw+=dYaw; this.headPitch=THREE.MathUtils.lerp(this.headPitch,targetPitch,0.28);
        this.headBank=THREE.MathUtils.lerp(this.headBank,targetBank,0.25);
        const cp=Math.cos(this.headPitch);
        const fwd=new THREE.Vector3(-Math.sin(this.headYaw)*cp,Math.sin(this.headPitch),-Math.cos(this.headYaw)*cp).normalize();
        const flatRight=new THREE.Vector3(Math.cos(this.headYaw),0,-Math.sin(this.headYaw)).normalize();
        const right=flatRight.clone().applyAxisAngle(fwd,this.headBank).normalize();
        const up=new THREE.Vector3().crossVectors(right,fwd).normalize();
        this.nodes.push({idx:this.nodes.length,s:this.headS,pos:this.headPos.clone(),fwd,right,up,yaw:this.headYaw,type:seg.type,zone:seg.zone});
        this.headPos.addScaledVector(fwd,this.nodeStep); this.headS+=this.nodeStep;
      }
      ensureAhead(playerS){
        const minNodes=Math.floor((playerS+880)/this.nodeStep);
        while(this.nodes.length<=minNodes) this._pushNextNode();
        const startChunk=Math.max(0,Math.floor((playerS-180)/(this.nodeStep*this.chunkNodes)));
        const endChunk=Math.floor((playerS+780)/(this.nodeStep*this.chunkNodes));
        for(const [cid,grp] of this.chunks.entries()){
          if(cid<startChunk-1||cid>endChunk+1){ this.scene.remove(grp); disposeObjectTree(grp,false); this.chunks.delete(cid); }
        }
        for(let cid=startChunk;cid<=endChunk;cid++){
          if(!this.chunks.has(cid)){ const grp=this._buildChunk(cid); if(grp){this.chunks.set(cid,grp);this.scene.add(grp);} }
        }
      }
      _isClearOfTrack(worldPos,centerIdx,minClearance){
        const iStart=Math.max(0,centerIdx-14), iEnd=Math.min(this.nodes.length-1,centerIdx+14), minSq=minClearance*minClearance;
        for(let i=iStart;i<=iEnd;i++){
          const dx=this.nodes[i].pos.x-worldPos.x, dz=this.nodes[i].pos.z-worldPos.z;
          if(dx*dx+dz*dz<minSq) return false;
        }
        return true;
      }
      _buildChunk(cid){
        const i0=cid*this.chunkNodes, i1=i0+this.chunkNodes; if(i1>=this.nodes.length) return null;
        const grp=new THREE.Group(), hw=this.halfWidth, rPos=[], rUv=[], rIdx=[];
        for(let i=i0;i<=i1;i++){
          const n=this.nodes[i], L=n.pos.clone().addScaledVector(n.right,-hw), R=n.pos.clone().addScaledVector(n.right,hw);
          rPos.push(L.x,L.y,L.z,R.x,R.y,R.z); rUv.push(0,n.s/24,1,n.s/24);
        }
        for(let k=0;k<this.chunkNodes;k++){ const a=k*2,b=a+1,c=(k+1)*2,d=c+1; rIdx.push(a,b,c,b,d,c); }
        const roadGeo=new THREE.BufferGeometry();
        roadGeo.setAttribute('position',new THREE.Float32BufferAttribute(rPos,3));
        roadGeo.setAttribute('uv',new THREE.Float32BufferAttribute(rUv,2));
        roadGeo.setIndex(rIdx); roadGeo.computeVertexNormals();
        const roadMesh=new THREE.Mesh(roadGeo,this.roadMat); roadMesh.receiveShadow=true; grp.add(roadMesh);
        const tPos=[], tIdx=[], archSteps=7; let hasTunnel=false;
        for(let i=i0;i<=i1;i++){
          const n=this.nodes[i]; if(n.type==='tunnel') hasTunnel=true;
          for(let a=0;a<=archSteps;a++){
            const ang=(a/archSteps)*Math.PI;
            const pt=n.pos.clone().addScaledVector(n.right,Math.cos(ang)*(hw+2.2)).addScaledVector(n.up,Math.sin(ang)*10.5-0.5);
            tPos.push(pt.x,pt.y,pt.z);
          }
        }
        if(hasTunnel){
          const stride=archSteps+1;
          for(let k=0;k<this.chunkNodes;k++){
            if(this.nodes[i0+k].type!=='tunnel'&&this.nodes[i0+k+1].type!=='tunnel') continue;
            for(let a=0;a<archSteps;a++){ const p0=k*stride+a,p1=p0+1,p2=(k+1)*stride+a,p3=p2+1; tIdx.push(p0,p2,p1,p1,p2,p3); }
          }
          if(tIdx.length>0){
            const tg=new THREE.BufferGeometry(); tg.setAttribute('position',new THREE.Float32BufferAttribute(tPos,3));
            tg.setIndex(tIdx); tg.computeVertexNormals(); grp.add(new THREE.Mesh(tg,this.tunnelMat));
          }
        }
        const railGeos=[], neonAGeos=[], neonBGeos=[], concGeos=[], shoulderGeos=[], curbRedGeos=[], curbWhiteGeos=[], markerGeos=[];
        const bldgBuckets=this.bldgMats.map(()=>[]), boxUnit=new THREE.BoxGeometry(1,1,1);
        const addBox=(bucket,pos,quat,sx,sy,sz)=>{
          const g=boxUnit.clone(); g.scale(sx,sy,sz);
          g.applyMatrix4(new THREE.Matrix4().compose(pos,quat,new THREE.Vector3(1,1,1))); bucket.push(g);
        };
        for(let i=i0;i<i1;i++){
          const n0=this.nodes[i], n1=this.nodes[i+1], segPos=new THREE.Vector3().lerpVectors(n0.pos,n1.pos,0.5);
          const segFwd=new THREE.Vector3().subVectors(n1.pos,n0.pos), segLen=segFwd.length(); segFwd.normalize();
          const q=new THREE.Quaternion().setFromRotationMatrix(new THREE.Matrix4().makeBasis(n0.right,n0.up,segFwd.clone().negate()));
          for(const side of [-1,1]){
            addBox(shoulderGeos,segPos.clone().addScaledVector(n0.right,side*(hw+1.55)).addScaledVector(n0.up,-0.015),q,2.9,0.16,segLen+0.25);
            if(i%2===0) addBox(markerGeos,segPos.clone().addScaledVector(n0.right,side*(hw-0.34)).addScaledVector(n0.up,0.075),q,0.16,0.045,0.34);
            const tc=n0.type==='curve_left'||n0.type==='curve_right'||n0.type==='hairpin_left'||n0.type==='hairpin_right'||n0.type==='s_curve';
            if(tc&&i%2===0){
              const os=(n0.type==='curve_left'||n0.type==='hairpin_left')?-1:1;
              if(side===os) addBox((Math.floor(i/2)%2)?curbRedGeos:curbWhiteGeos,segPos.clone().addScaledVector(n0.right,side*(hw-0.42)).addScaledVector(n0.up,0.13),q,0.72,0.22,segLen*0.72);
            }
            addBox(railGeos,segPos.clone().addScaledVector(n0.right,side*(hw+0.35)).addScaledVector(n0.up,0.42),q,0.32,0.95,segLen+0.3);
            addBox(side<0?neonAGeos:neonBGeos,segPos.clone().addScaledVector(n0.right,side*(hw+0.14)).addScaledVector(n0.up,0.62),q,0.10,0.12,segLen+0.2);
          }
          if(i%2===0){
            for(const side of [-1,1]){
              addBox(railGeos,n0.pos.clone().addScaledVector(n0.right,side*(hw+0.85)).addScaledVector(n0.up,4.0),q,0.22,8.0,0.22);
              addBox(side<0?neonAGeos:neonBGeos,n0.pos.clone().addScaledVector(n0.right,side*(hw-0.8)).addScaledVector(n0.up,7.9),q,1.5,0.14,0.36);
            }
          }
          if(n0.type==='tunnel') addBox(i%2===0?neonAGeos:neonBGeos,n0.pos.clone().addScaledVector(n0.up,9.6),q,8.5,0.18,1.4);
          if(n0.type==='overpass'&&i%2===0){
            addBox(concGeos,n0.pos.clone().add(new THREE.Vector3(0,-12,0)),new THREE.Quaternion(),2.2,24,2.2);
            if(i===i0+2){
              const cp=n0.pos.clone().add(new THREE.Vector3(0,-10.5,0));
              addBox(concGeos,cp,q,110,0.9,18); addBox(neonAGeos,cp.clone().add(new THREE.Vector3(0,0.6,0)),q,110,0.22,0.6);
            }
          }
          if(n0.type==='bridge'&&i===i0+2){
            for(const side of [-1,1]){
              addBox(concGeos,n0.pos.clone().addScaledVector(n0.right,side*(hw+2.2)).addScaledVector(n0.up,18),q,1.6,46,2.2);
              addBox(neonAGeos,n0.pos.clone().addScaledVector(n0.right,side*(hw+1.3)).addScaledVector(n0.up,18),q,0.28,42,0.28);
            }
            addBox(concGeos,n0.pos.clone().addScaledVector(n0.up,32),q,(hw+2.6)*2,2.0,2.2);
          }
          if(Math.floor(n0.s/950)!==Math.floor(n1.s/950)){
            const gp=n1.pos.clone(), gh=13.5;
            for(const side of [-1,1]){
              const post=gp.clone().addScaledVector(n1.right,side*(hw+0.25)).addScaledVector(n1.up,gh*0.5);
              addBox(concGeos,post,q,0.72,gh,0.9); addBox(side<0?neonAGeos:neonBGeos,post.clone(),q,0.20,gh-0.4,0.24);
            }
            const crown=gp.clone().addScaledVector(n1.up,gh);
            addBox(neonAGeos,crown,q,(hw+0.4)*2,0.42,0.72);
            addBox(neonBGeos,crown.clone().addScaledVector(n1.up,-0.55),q,(hw+0.4)*2,0.10,0.82);
          }
          if(n0.type==='boost_straight'&&i===i0+3){
            const lane=(cid%3-1)*5.2, bp=new THREE.Mesh(new THREE.PlaneGeometry(3.4,9.0).rotateX(-Math.PI/2),this.boostMat);
            bp.position.copy(n0.pos).addScaledVector(n0.right,lane).addScaledVector(n0.up,0.06); bp.quaternion.copy(q);
            grp.add(bp); this.boostPads.push({s:n0.s,lat:lane,hit:false});
          }
          if(i%2===0){
            for(const side of [-1,1]){
              const dist=hw+22+((i*13+cid*7)%28), w=14+((cid+i)%14);
              const h=this.course.id==='tokyo'?(42+((cid*19+i*11)%75)):(26+((cid*11+i*7)%40));
              const pos=n0.pos.clone().addScaledVector(n0.right,side*dist);
              if(this._isClearOfTrack(pos,i,hw+24)){
                pos.y+=h*0.5-24;
                addBox(bldgBuckets[(cid+i+(side>0?1:0))%this.bldgMats.length],pos,q,w,h,w);
                addBox(side<0?neonAGeos:neonBGeos,pos.clone().add(new THREE.Vector3(0,h*0.5+0.35,0)),q,w+0.4,0.7,w+0.4);
              }
            }
          }
        }
        if(shoulderGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(shoulderGeos),this.shoulderMat));
        if(curbRedGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(curbRedGeos),this.curbRedMat));
        if(curbWhiteGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(curbWhiteGeos),this.curbWhiteMat));
        if(markerGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(markerGeos),this.neonAMat));
        if(railGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(railGeos),this.railMat));
        if(neonAGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(neonAGeos),this.neonAMat));
        if(neonBGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(neonBGeos),this.neonBMat));
        if(concGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(concGeos),this.concreteMat));
        bldgBuckets.forEach((list,idx)=>{ if(list.length) grp.add(new THREE.Mesh(mergeStaticGeometries(list),this.bldgMats[idx])); });
        boxUnit.dispose(); return grp;
      }
      sampleAtS(s){
        const cs=Math.max(0,s), idx=Math.max(0,Math.min(this.nodes.length-2,Math.floor(cs/this.nodeStep)));
        const n0=this.nodes[idx], n1=this.nodes[idx+1], t=THREE.MathUtils.clamp((cs-n0.s)/this.nodeStep,0,1);
        return {
          idx, s:cs, pos:new THREE.Vector3().lerpVectors(n0.pos,n1.pos,t),
          fwd:new THREE.Vector3().lerpVectors(n0.fwd,n1.fwd,t).normalize(),
          right:new THREE.Vector3().lerpVectors(n0.right,n1.right,t).normalize(),
          up:new THREE.Vector3().lerpVectors(n0.up,n1.up,t).normalize(),
          yaw:lerpAngle(n0.yaw,n1.yaw,t), zone:n0.zone
        };
      }
      projectWorld(worldPos,hintIdx){
        const start=Math.max(0,hintIdx-5), end=Math.min(this.nodes.length-2,hintIdx+12); let bestS=0, bestDistSq=Infinity;
        for(let i=start;i<=end;i++){
          const n0=this.nodes[i], n1=this.nodes[i+1], sx=n1.pos.x-n0.pos.x, sy=n1.pos.y-n0.pos.y, sz=n1.pos.z-n0.pos.z;
          const lenSq=sx*sx+sy*sy+sz*sz, rx=worldPos.x-n0.pos.x, ry=worldPos.y-n0.pos.y, rz=worldPos.z-n0.pos.z;
          const t=THREE.MathUtils.clamp((rx*sx+ry*sy+rz*sz)/lenSq,0,1);
          const dx=(n0.pos.x+sx*t)-worldPos.x, dy=(n0.pos.y+sy*t)-worldPos.y, dz=(n0.pos.z+sz*t)-worldPos.z;
          const dSq=dx*dx+dy*dy+dz*dz;
          if(dSq<bestDistSq){ bestDistSq=dSq; bestS=n0.s+t*this.nodeStep; }
        }
        const bs=this.sampleAtS(bestS);
        const lat=(worldPos.x-bs.pos.x)*bs.right.x+(worldPos.y-bs.pos.y)*bs.right.y+(worldPos.z-bs.pos.z)*bs.right.z;
        return { ...bs, lat };
      }
    }
    function lerpAngle(a,b,t){ let d=b-a; while(d>Math.PI) d-=Math.PI*2; while(d<-Math.PI) d+=Math.PI*2; return a+d*t; }
    function angleDiff(a,b){ let d=a-b; while(d>Math.PI) d-=Math.PI*2; while(d<-Math.PI) d+=Math.PI*2; return d; }
    class EffectsPool {
      constructor(scene){
        this.skids=[]; this.skidIdx=0;
        const sg=new THREE.PlaneGeometry(0.32,1.35).rotateX(-Math.PI/2);
        const sm=new THREE.MeshBasicMaterial({color:0x05060a,transparent:true,opacity:0.65,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-2});
        for(let i=0;i<200;i++){ const m=new THREE.Mesh(sg,sm); m.visible=false; scene.add(m); this.skids.push(m); }
        this.particles=[]; const smg=new THREE.SphereGeometry(0.36,6,6);
        for(let i=0;i<80;i++){
          const mat=new THREE.MeshBasicMaterial({color:0xc2d0e4,transparent:true,opacity:0,depthWrite:false}), mesh=new THREE.Mesh(smg,mat);
          mesh.visible=false; scene.add(mesh); this.particles.push({mesh,mat,vel:new THREE.Vector3(),life:0,maxLife:1,type:'smoke'});
        }
        const spg=new THREE.BoxGeometry(0.08,0.08,0.40);
        for(let i=0;i<48;i++){
          const mat=new THREE.MeshBasicMaterial({color:0xffb800,transparent:true,opacity:0,blending:THREE.AdditiveBlending}), mesh=new THREE.Mesh(spg,mat);
          mesh.visible=false; scene.add(mesh); this.particles.push({mesh,mat,vel:new THREE.Vector3(),life:0,maxLife:0.5,type:'spark'});
        }
      }
      spawnSkid(pos,quat){ const m=this.skids[this.skidIdx]; this.skidIdx=(this.skidIdx+1)%this.skids.length; m.position.copy(pos); m.quaternion.copy(quat); m.visible=true; }
      spawnSmoke(pos,vel){
        for(const p of this.particles){
          if(p.type==='smoke'&&p.life<=0){
            p.life=p.maxLife=0.42+Math.random()*0.22; p.mesh.position.copy(pos); p.mesh.scale.setScalar(0.65); p.vel.copy(vel);
            p.vel.x+=(Math.random()-0.5)*2; p.vel.y+=1.2+Math.random()*1.2; p.vel.z+=(Math.random()-0.5)*2; p.mesh.visible=true; return;
          }
        }
      }
      spawnSparks(pos,count=12){
        let n=0;
        for(const p of this.particles){
          if(p.type==='spark'&&p.life<=0){
            p.life=p.maxLife=0.25+Math.random()*0.2; p.mesh.position.copy(pos);
            p.vel.set((Math.random()-0.5)*18,4+Math.random()*9,(Math.random()-0.5)*18);
            p.mesh.lookAt(pos.x+p.vel.x,pos.y+p.vel.y,pos.z+p.vel.z); p.mesh.visible=true; if(++n>=count) break;
          }
        }
      }
      update(dt){
        for(const p of this.particles){
          if(p.life<=0) continue; p.life-=dt; if(p.life<=0){ p.mesh.visible=false; continue; }
          const k=p.life/p.maxLife; p.mesh.position.addScaledVector(p.vel,dt);
          if(p.type==='smoke'){ p.mesh.scale.addScalar(dt*2.2); p.mat.opacity=k*0.34; }
          else { p.vel.y-=24*dt; p.mat.opacity=k*0.95; }
        }
      }
      clear(){ for(const s of this.skids) s.visible=false; for(const p of this.particles){p.life=0;p.mesh.visible=false;} }
    }
    function createTrafficCarMesh(colorHex,isTruck=false){
      const g=new THREE.Group(), bm=new THREE.MeshStandardMaterial({color:colorHex,metalness:0.65,roughness:0.28});
      const gm=new THREE.MeshStandardMaterial({color:0x0a1222,metalness:0.3,roughness:0.1});
      const hlMat=new THREE.MeshBasicMaterial({color:0xe6fbff}), tlMat=new THREE.MeshBasicMaterial({color:0xff1e33});
      const wm=new THREE.MeshStandardMaterial({color:0x15171e,roughness:0.8});
      const len=isTruck?5.6:4.3, h=isTruck?1.45:0.72, base=new THREE.Mesh(new THREE.BoxGeometry(1.88,h,len),bm);
      base.position.y=0.28+h*0.5; g.add(base);
      const cab=new THREE.Mesh(new THREE.BoxGeometry(1.58,isTruck?0.65:0.52,isTruck?2.2:2.1),gm);
      cab.position.set(0,0.28+h+0.22,isTruck?-1.1:0.15); g.add(cab);
      for(const side of [-1,1]){
        const hl=new THREE.Mesh(new THREE.BoxGeometry(0.36,0.12,0.08),hlMat); hl.position.set(side*0.62,0.62,-len*0.5-0.02); g.add(hl);
        const tl=new THREE.Mesh(new THREE.BoxGeometry(0.42,0.12,0.08),tlMat); tl.position.set(side*0.62,0.68,len*0.5+0.02); g.add(tl);
      }
      const wGeo=new THREE.CylinderGeometry(0.34,0.34,0.24,12).rotateZ(Math.PI/2);
      for(const [wx,wz] of [[-0.9,-len*0.32],[0.9,-len*0.32],[-0.9,len*0.32],[0.9,len*0.32]]){
        const w=new THREE.Mesh(wGeo,wm); w.position.set(wx,0.34,wz); g.add(w);
      }
      return g;
    }
    class TrafficManager {
      constructor(scene,track){
        this.scene=scene; this.track=track; this.cars=[];
        this.lanes=[-23.0,-13.8,-4.6,4.6,13.8,23.0];
        this.palette=[0x2c4b8e,0x7a8599,0x1e6b52,0x8e2438,0xb87618,0x452b70];
      }
      reset(){
        for(const c of this.cars){ this.scene.remove(c.mesh); disposeObjectTree(c.mesh,true); }
        this.cars=[]; for(let i=0;i<15;i++) this._spawnCar(115+i*54+Math.random()*22,1);
      }
      _spawnCar(s,diff){
        const isTruck=Math.random()<0.22, laneIdx=Math.floor(Math.random()*this.lanes.length);
        const color=this.palette[Math.floor(Math.random()*this.palette.length)], mesh=createTrafficCarMesh(color,isTruck);
        mesh.traverse(obj=>{ if(obj.isMesh){ obj.castShadow=true; obj.receiveShadow=true; } }); this.scene.add(mesh);
        const bs=(isTruck?21:27+Math.random()*19)+Math.min(10,diff*1.3);
        this.cars.push({mesh,s,lat:this.lanes[laneIdx],speed:bs,baseSpeed:bs,halfLen:isTruck?2.8:2.15,passed:false,wobble:0});
      }
      update(dt,playerS,diff){
        const tc=Math.min(24,14+diff*2); while(this.cars.length<tc) this._spawnCar(playerS+260+Math.random()*460,diff);
        for(const c of this.cars){
          let cs=c.baseSpeed;
          for(const o of this.cars){
            if(o===c) continue;
            if(Math.abs(o.lat-c.lat)<2.2){ const ds=o.s-c.s; if(ds>0&&ds<22) cs=Math.min(cs,o.speed*0.92); }
          }
          c.speed=THREE.MathUtils.lerp(c.speed,cs,3*dt); c.s+=c.speed*dt; c.wobble=THREE.MathUtils.lerp(c.wobble,0,5*dt);
          if(c.s<playerS-85){
            c.s=playerS+440+Math.random()*320; c.lat=this.lanes[Math.floor(Math.random()*this.lanes.length)];
            c.passed=false; c.wobble=0;
          }
          const sp=this.track.sampleAtS(c.s); c.mesh.position.copy(sp.pos).addScaledVector(sp.right,c.lat);
          c.mesh.quaternion.setFromRotationMatrix(new THREE.Matrix4().makeBasis(sp.right,sp.up,sp.fwd.clone().negate()));
          c.mesh.rotateY(c.wobble);
        }
      }
    }
    class OverdriveGame {
      constructor(){
        this.audio=new RealEngineAudio(); this.wrap=document.getElementById('canvas-wrap');
        this.renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});
        this.renderer.setSize(window.innerWidth,window.innerHeight);
        this.renderer.setPixelRatio(Math.min(window.devicePixelRatio,1.65));
        this.renderer.shadowMap.enabled=true; this.renderer.shadowMap.type=THREE.PCFSoftShadowMap;
        this.maxAnisotropy=Math.min(12,this.renderer.capabilities.getMaxAnisotropy());
        this.renderer.outputEncoding=THREE.sRGBEncoding;
        this.renderer.toneMapping=THREE.ACESFilmicToneMapping; this.renderer.toneMappingExposure=1.18;
        this.wrap.appendChild(this.renderer.domElement);
        this.scene=new THREE.Scene(); this.scene.environment=createEnvTexture();
        this.scene.fog=new THREE.FogExp2(0x0c1430,0.0022);
        this.camera=new THREE.PerspectiveCamera(62,window.innerWidth/window.innerHeight,0.25,1100);
        this.skyMat=new THREE.MeshBasicMaterial({side:THREE.BackSide,fog:false,depthWrite:false});
        this.skyDome=new THREE.Mesh(new THREE.SphereGeometry(850,16,12),this.skyMat); this.scene.add(this.skyDome);
        this.groundMat=new THREE.MeshBasicMaterial({color:0x070b18});
        this.groundPlane=new THREE.Mesh(new THREE.PlaneGeometry(1800,1800).rotateX(-Math.PI/2),this.groundMat);
        this.groundPlane.position.y=-32; this.scene.add(this.groundPlane);
        this.scene.add(new THREE.HemisphereLight(0x8bcaff,0x101830,1.25));
        const sun=new THREE.DirectionalLight(0xfff4e8,1.9); sun.position.set(45,80,35); sun.castShadow=true;
        sun.shadow.mapSize.set(1792,1792); sun.shadow.camera.near=1; sun.shadow.camera.far=260;
        sun.shadow.camera.left=-90; sun.shadow.camera.right=90; sun.shadow.camera.top=90; sun.shadow.camera.bottom=-90;
        this.scene.add(sun);
        this.track=new TrackWorld(this.scene); this.traffic=new TrafficManager(this.scene,this.track); this.fx=new EffectsPool(this.scene);
        this.selectedCarIdx=0; this.selectedPaintIdx=0; this.selectedCourseIdx=0; this.playerCar=null; this.state='garage';
        this.showroomYaw=0.55; this.cameraMode=0; this.touchAutoGas=false;
        this.cameraModes=['CHASE','LOW ACTION','HOOD']; this.isDragging=false; this.lastMouseX=0;
        this.carPos=new THREE.Vector3(0,0,0); this.carSpeed=0; this.headingYaw=0; this.velYaw=0;
        this.steerAngle=0; this.wheelSpin=0; this.suspPitch=0; this.suspRoll=0;
        this.trackIdx=0; this.playerS=0; this.playerLat=0; this.impactCooldown=0;
        this.camPos=new THREE.Vector3(0,3.2,8.5); this.camLook=new THREE.Vector3(0,1.0,-10); this.camShake=0;
        this.score=0; this.combo=1.0; this.bestCombo=1.0; this.driftScore=0; this.comboChain=0; this.comboTimer=0;
        this.timeLeft=70.0; this.nextCheckpointS=950; this.integrity=100; this.nitro=100;
        this.overtakes=0; this.topSpeedKmh=0; this.difficulty=1; this.playTime=0; this.keys={};
        this._bindEvents(); this._buildTouchControls(); this._buildGarageUI(); this._applyCourseAtmosphere(); this._spawnPlayerCar();
        this.lastTime=performance.now(); this._loop();
      }
      _bindEvents(){
        window.addEventListener('resize',()=>{
          this.camera.aspect=window.innerWidth/window.innerHeight; this.camera.updateProjectionMatrix();
          this.renderer.setSize(window.innerWidth,window.innerHeight);
        });
        window.addEventListener('keydown',(e)=>{
          this.keys[e.code]=true;
          if(e.code==='Escape'){ if(this.state==='playing') this.pauseGame(); else if(this.state==='paused') this.resumeGame(); }
          if(e.code==='KeyC'&&this.state==='playing') this.cycleCamera();
          if(e.code==='KeyM'){
            this.audio.setMuted(!this.audio.muted);
            const mb=document.getElementById('btn-mute'); if(mb) mb.textContent=`AUDIO: ${this.audio.muted?'OFF':'ON'}`;
          }
          if(['Space','ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.code)) e.preventDefault();
        });
        window.addEventListener('keyup',(e)=>{ this.keys[e.code]=false; });
        window.addEventListener('pointerdown',(e)=>{ if(this.state==='garage'&&e.target===this.renderer.domElement){ this.isDragging=true; this.lastMouseX=e.clientX; } });
        window.addEventListener('pointermove',(e)=>{ if(this.isDragging&&this.state==='garage'){ const dx=e.clientX-this.lastMouseX; this.lastMouseX=e.clientX; this.showroomYaw+=dx*0.008; } });
        window.addEventListener('pointerup',()=>{ this.isDragging=false; });
        document.getElementById('btn-start').addEventListener('click',()=>this.startRace());
        document.getElementById('btn-resume').addEventListener('click',()=>this.resumeGame());
        document.getElementById('btn-pause').addEventListener('click',()=>this.pauseGame());
        const cb=document.getElementById('btn-camera'); if(cb) cb.addEventListener('click',()=>this.cycleCamera());
        document.getElementById('btn-restart').addEventListener('click',()=>this.startRace());
        document.getElementById('btn-garage-pause').addEventListener('click',()=>this.returnToGarage());
        document.getElementById('btn-garage-go').addEventListener('click',()=>this.returnToGarage());
        const mb=document.getElementById('btn-mute');
        mb.addEventListener('click',()=>{ this.audio.setMuted(!this.audio.muted); mb.textContent=`AUDIO: ${this.audio.muted?'OFF':'ON'}`; });
      }
      cycleCamera(){
        this.cameraMode=(this.cameraMode+1)%this.cameraModes.length;
        const btn=document.getElementById('btn-camera'); if(btn) btn.textContent=`CAM: ${this.cameraModes[this.cameraMode]}`;
        this.camShake=Math.max(this.camShake,0.08);
      }
      _buildTouchControls(){
        const touch=document.getElementById('touch-controls'); if(!touch) return;
        const bind=(id,code)=>{
          const el=document.getElementById(id); if(!el) return;
          const on=e=>{e.preventDefault();this.keys[code]=true;el.classList.add('pressed');};
          const off=e=>{e.preventDefault();this.keys[code]=false;el.classList.remove('pressed');};
          el.addEventListener('pointerdown',on); ['pointerup','pointercancel','pointerleave'].forEach(ev=>el.addEventListener(ev,off));
        };
        bind('touch-left','ArrowLeft'); bind('touch-right','ArrowRight'); bind('touch-brake','ArrowDown');
        bind('touch-drift','Space'); bind('touch-nitro','ShiftLeft');
        const gas=document.getElementById('touch-gas');
        if(gas) gas.addEventListener('click',()=>{
          this.touchAutoGas=!this.touchAutoGas; gas.classList.toggle('pressed',this.touchAutoGas);
          gas.textContent=this.touchAutoGas?'AUTO GAS: ON':'AUTO GAS';
        });
      }
      _buildGarageUI(){
        const tabsEl=document.getElementById('car-tabs'); tabsEl.innerHTML='';
        HYPERCARS.forEach((car,idx)=>{
          const btn=document.createElement('button'); btn.className='sel-tab'+(idx===this.selectedCarIdx?' active':'');
          btn.textContent=car.short;
          btn.addEventListener('click',()=>{ this.selectedCarIdx=idx; this.selectedPaintIdx=0; this._refreshGarageUI(); this._spawnPlayerCar(); });
          tabsEl.appendChild(btn);
        });
        const courseEl=document.getElementById('course-tabs'); courseEl.innerHTML='';
        COURSES.forEach((course,idx)=>{
          const btn=document.createElement('button'); btn.className='sel-tab'+(idx===this.selectedCourseIdx?' course-active':'');
          btn.textContent=course.short;
          btn.addEventListener('click',()=>{ this.selectedCourseIdx=idx; this._refreshGarageUI(); this._applyCourseAtmosphere(); });
          courseEl.appendChild(btn);
        });
        this._refreshGarageUI();
      }
      _refreshGarageUI(){
        const car=HYPERCARS[this.selectedCarIdx], course=COURSES[this.selectedCourseIdx];
        document.querySelectorAll('#car-tabs .sel-tab').forEach((el,i)=>el.classList.toggle('active',i===this.selectedCarIdx));
        document.querySelectorAll('#course-tabs .sel-tab').forEach((el,i)=>el.classList.toggle('course-active',i===this.selectedCourseIdx));
        document.getElementById('gar-name').textContent=car.name;
        document.getElementById('gar-origin').textContent=car.origin;
        document.getElementById('gar-desc').textContent=car.desc;
        document.getElementById('course-badge').textContent=`COURSE: ${course.name}`;
        document.getElementById('sp-speed').style.width=`${(car.stats.topSpeedKmh/410)*100}%`;
        document.getElementById('sp-speed-txt').textContent=`${car.stats.topSpeedKmh} KM/H`;
        document.getElementById('sp-accel').style.width=`${car.stats.accel}%`; document.getElementById('sp-accel-txt').textContent=car.stats.accel;
        document.getElementById('sp-hand').style.width=`${car.stats.handling}%`; document.getElementById('sp-hand-txt').textContent=car.stats.handling;
        document.getElementById('sp-nitro').style.width=`${car.stats.nitro}%`; document.getElementById('sp-nitro-txt').textContent=car.stats.nitro;
        const paintRow=document.getElementById('paint-row'); paintRow.innerHTML='';
        car.paints.forEach((p,idx)=>{
          const chip=document.createElement('button'); chip.className='paint-chip'+(idx===this.selectedPaintIdx?' active':'');
          chip.style.background='#'+p.hex.toString(16).padStart(6,'0');
          chip.addEventListener('click',()=>{ this.selectedPaintIdx=idx; this._refreshGarageUI(); this._spawnPlayerCar(); });
          paintRow.appendChild(chip);
        });
        const lbl=document.createElement('span'); lbl.className='paint-label'; lbl.textContent=car.paints[this.selectedPaintIdx].name;
        paintRow.appendChild(lbl);
      }
      _applyCourseAtmosphere(){
        const c=COURSES[this.selectedCourseIdx];
        this.skyMat.map=createSkyTexture(c.skyTop,c.skyHor); this.skyMat.needsUpdate=true;
        this.groundMat.color.setHex(c.groundColor); this.scene.fog=new THREE.FogExp2(c.fogColor,c.fogDensity);
        this.track.applyCourse(c);
      }
      _spawnPlayerCar(){
        if(this.playerCar){ this.scene.remove(this.playerCar.root); disposeObjectTree(this.playerCar.root,true); }
        this.playerCar=createHypercarModel(HYPERCARS[this.selectedCarIdx],this.selectedPaintIdx);
        this.playerCar.root.traverse(obj=>{ if(obj.isMesh){ obj.castShadow=true; obj.receiveShadow=true; } });
        this.scene.add(this.playerCar.root); this.playerCar.root.position.set(1.4,0,-14); this.playerCar.root.rotation.set(0,0,0);
      }
      startRace(){
        try{ this.audio.init(); }catch(e){}
        this._applyCourseAtmosphere(); this.traffic.reset(); this.fx.clear(); this._spawnPlayerCar();
        const carSpec=HYPERCARS[this.selectedCarIdx], course=COURSES[this.selectedCourseIdx];
        document.getElementById('hud-car-name').textContent=carSpec.short;
        document.getElementById('hud-course-name').textContent=course.short;
        document.getElementById('hud-eng-type').textContent=carSpec.engine.label;
        this.carPos.set(3.2,0,-16); this.carSpeed=12; this.headingYaw=0; this.velYaw=0; this.steerAngle=0;
        this.wheelSpin=0; this.suspPitch=0; this.suspRoll=0; this.trackIdx=1; this.playerS=16; this.playerLat=3.2; this.impactCooldown=0;
        this.camPos.set(3.2,3.2,-7.5); this.camLook.set(3.2,1.0,-32); this.camShake=0;
        this.score=0; this.combo=1.0; this.bestCombo=1.0; this.driftScore=0; this.comboChain=0; this.comboTimer=0;
        this.timeLeft=70.0; this.nextCheckpointS=950; this.integrity=100; this.nitro=100; this.overtakes=0;
        this.topSpeedKmh=0; this.difficulty=1; this.playTime=0;
        document.getElementById('screen-title').classList.add('hidden');
        document.getElementById('screen-pause').classList.add('hidden');
        document.getElementById('screen-gameover').classList.add('hidden');
        document.getElementById('hud').classList.add('active'); this.state='playing';
        document.getElementById('touch-controls').style.display=(window.matchMedia('(pointer: coarse)').matches||window.innerWidth<=820)?'flex':'none';
        this.callout(`${carSpec.short} // IGNITION!`,'#00f0ff');
      }
      returnToGarage(){
        this.state='garage'; document.getElementById('touch-controls').style.display='none';
        this.audio.update(0.016,0,100,false,0,0,false,HYPERCARS[this.selectedCarIdx].engine,false);
        this.traffic.cars.forEach(c=>this.scene.remove(c.mesh)); this.traffic.cars=[]; this.fx.clear();
        this._applyCourseAtmosphere(); this._spawnPlayerCar();
        document.getElementById('hud').classList.remove('active');
        document.getElementById('screen-pause').classList.add('hidden');
        document.getElementById('screen-gameover').classList.add('hidden');
        document.getElementById('screen-title').classList.remove('hidden');
        document.getElementById('nitro-vignette').style.opacity='0';
        document.body.classList.remove('overdrive-fever','speed-rush');
      }
      pauseGame(){
        this.state='paused'; document.getElementById('touch-controls').style.display='none';
        this.audio.update(0.016,0,100,false,0,0,false,HYPERCARS[this.selectedCarIdx].engine,false);
        document.getElementById('screen-pause').classList.remove('hidden');
      }
      resumeGame(){
        this.state='playing';
        document.getElementById('touch-controls').style.display=(window.matchMedia('(pointer: coarse)').matches||window.innerWidth<=820)?'flex':'none';
        this.lastTime=performance.now(); document.getElementById('screen-pause').classList.add('hidden');
      }
      endGame(reason){
        this.state='gameover'; document.getElementById('touch-controls').style.display='none';
        this.audio.update(0.016,0,100,false,0,0,false,HYPERCARS[this.selectedCarIdx].engine,false);
        document.getElementById('nitro-vignette').style.opacity='0';
        document.body.classList.remove('overdrive-fever','speed-rush');
        document.getElementById('hud').classList.remove('active');
        document.getElementById('screen-gameover').classList.remove('hidden');
        document.getElementById('gameover-reason').textContent=reason;
        document.getElementById('go-score').textContent=Math.floor(this.score).toLocaleString();
        document.getElementById('go-dist').textContent=`${(this.playerS/1000).toFixed(2)} km`;
        document.getElementById('go-topspeed').textContent=`${Math.round(this.topSpeedKmh)} km/h`;
        document.getElementById('go-overtakes').textContent=this.overtakes;
        document.getElementById('go-best-combo').textContent=`x${this.bestCombo.toFixed(1)}`;
        document.getElementById('go-drift-score').textContent=Math.floor(this.driftScore).toLocaleString();
        const s=this.score;
        document.getElementById('go-rank').textContent=s>110000?'RANK S++':s>75000?'RANK S+':s>45000?'RANK S':s>25000?'RANK A':s>12000?'RANK B':'RANK C';
      }
      callout(text,color='#00f0ff'){
        const feed=document.getElementById('callout-feed'), el=document.createElement('div');
        el.className='callout'; el.style.color=color; el.style.borderLeftColor=color;
        el.textContent=text; feed.appendChild(el); setTimeout(()=>el.remove(),1320);
      }
      _updateDriving(dt){
        const carSpec=HYPERCARS[this.selectedCarIdx], stats=carSpec.stats;
        const odTuneLevel=Math.max(0,Math.min(10,Number(localStorage.getItem('odTuneLevel')||0)));
        const maxSpeedMs=(stats.topSpeedKmh/3.6)*(1+odTuneLevel*0.012), maxRevMs=-18.5;
        const accelPower=(24+(stats.accel-80)*0.55)*(1+odTuneLevel*0.018);
        const throttle=(this.keys['KeyW']||this.keys['ArrowUp']||this.touchAutoGas)?1:0;
        const brakeRev=(this.keys['KeyS']||this.keys['ArrowDown'])?1:0;
        const steerIn=((this.keys['KeyA']||this.keys['ArrowLeft'])?1:0)-((this.keys['KeyD']||this.keys['ArrowRight'])?1:0);
        const wantDrift=!!this.keys['Space']&&this.carSpeed>18;
        const wantNitro=!!(this.keys['ShiftLeft']||this.keys['ShiftRight'])&&this.nitro>1.5&&this.carSpeed>8;
        const nitroBoost=wantNitro?1.0+(stats.nitro/100)*0.34:1.0;
        if(wantNitro) this.nitro=Math.max(0,this.nitro-25*dt); else this.nitro=Math.min(100,this.nitro+3.4*dt);
        const effMax=maxSpeedMs*nitroBoost*(this.combo>=5?1.08:1.0);
        if(throttle||wantNitro){
          if(this.carSpeed<0) this.carSpeed+=52*dt;
          else { const r=THREE.MathUtils.clamp(this.carSpeed/effMax,0,1); this.carSpeed+=accelPower*(1.0-0.54*r)*(wantNitro?1.68:1.0)*dt; }
        } else if(brakeRev){
          if(this.carSpeed>0.6) this.carSpeed=Math.max(0,this.carSpeed-52*dt); else this.carSpeed-=22*dt;
        } else {
          if(this.carSpeed>0) this.carSpeed=Math.max(0,this.carSpeed-(3.6+this.carSpeed*0.08)*dt);
          else if(this.carSpeed<0) this.carSpeed=Math.min(0,this.carSpeed+(6.0+Math.abs(this.carSpeed)*0.15)*dt);
        }
        this.carSpeed=THREE.MathUtils.clamp(this.carSpeed,maxRevMs,effMax);
        const isReverse=this.carSpeed<-0.4, absSpd=Math.abs(this.carSpeed), speedNorm=THREE.MathUtils.clamp(absSpd/55,0,1);
        const turnRate=(1.16+(stats.handling-80)*0.022)*(0.48+0.52*speedNorm)*(1.0-0.26*speedNorm);
        const driftMult=wantDrift?1.38*stats.driftSlip:1.0;
        this.steerAngle=THREE.MathUtils.lerp(this.steerAngle,steerIn*0.44,11*dt);
        if(absSpd>0.6) this.headingYaw+=steerIn*(isReverse?-1:1)*turnRate*driftMult*dt;
        this.velYaw=lerpAngle(this.velYaw,this.headingYaw,1-Math.exp(-(wantDrift?1.55:8.0*stats.grip)*dt));
        let slipAngle=angleDiff(this.headingYaw,this.velYaw);
        const maxSlip=wantDrift?THREE.MathUtils.degToRad(32):THREE.MathUtils.degToRad(18);
        if(Math.abs(slipAngle)>maxSlip){ this.velYaw=this.headingYaw-Math.sign(slipAngle)*maxSlip; slipAngle=angleDiff(this.headingYaw,this.velYaw); }
        const driftIntensity=isReverse?0:THREE.MathUtils.clamp(Math.abs(slipAngle)/THREE.MathUtils.degToRad(30),0,1);
        if(driftIntensity>0.18&&wantDrift){
          const dp=driftIntensity*Math.max(0,absSpd)*18*dt; this.driftScore+=dp; this.score+=dp*this.combo;
          this.nitro=Math.min(100,this.nitro+driftIntensity*19*dt);
        }
        const prevProj=this.track.projectWorld(this.carPos,this.trackIdx);
        this.carPos.addScaledVector(new THREE.Vector3(-Math.sin(this.velYaw),0,-Math.cos(this.velYaw)),this.carSpeed*dt);
        const proj=this.track.projectWorld(this.carPos,prevProj.idx);
        this.trackIdx=proj.idx; this.playerS=proj.s; this.playerLat=proj.lat;
        const maxLat=this.track.halfWidth-2.4;
        if(Math.abs(proj.lat)>maxLat){
          const sideSign=Math.sign(proj.lat), clampedPt=proj.pos.clone().addScaledVector(proj.right,sideSign*(maxLat-0.16));
          this.carPos.x=clampedPt.x; this.carPos.z=clampedPt.z; this.carPos.y=clampedPt.y;
          const relYaw=angleDiff(this.headingYaw,proj.yaw);
          if(sideSign*relYaw<0) this.headingYaw=lerpAngle(this.headingYaw,proj.yaw-sideSign*0.025,0.20);
          this.velYaw=lerpAngle(this.velYaw,proj.yaw-sideSign*0.020,0.24);
          if(this.impactCooldown<=0&&absSpd>14){
            this.carSpeed*=0.985; this.camShake=Math.max(this.camShake,0.09); this.audio.playImpact(0.22);
            this.fx.spawnSparks(this.carPos.clone().addScaledVector(proj.right,sideSign*1.0).add(new THREE.Vector3(0,0.5,0)),3);
            this.impactCooldown=0.42;
          }
        } else {
          const sp=proj.pos.clone().addScaledVector(proj.right,proj.lat);
          this.carPos.y=THREE.MathUtils.lerp(this.carPos.y,sp.y,1-Math.exp(-20*dt));
        }
        if(this.impactCooldown>0) this.impactCooldown-=dt;
        for(const pad of this.track.boostPads){
          if(!pad.hit&&Math.abs(this.playerS-pad.s)<5.5&&Math.abs(this.playerLat-pad.lat)<2.5){
            pad.hit=true; this.nitro=Math.min(100,this.nitro+22); this.carSpeed=Math.min(effMax*1.05,this.carSpeed+18);
            this.audio.playChime(820,1280); this.callout('BOOST PAD! +NITRO','#00ffaa');
          }
        }
        this.track.ensureAhead(this.playerS);
        const flatFwd=new THREE.Vector3(-Math.sin(this.headingYaw),0,-Math.cos(this.headingYaw));
        const carFwd=flatFwd.clone().addScaledVector(proj.up,-flatFwd.dot(proj.up)).normalize();
        const carRight=new THREE.Vector3().crossVectors(carFwd,proj.up).normalize();
        const carUp=new THREE.Vector3().crossVectors(carRight,carFwd).normalize();
        const targetQuat=new THREE.Quaternion().setFromRotationMatrix(new THREE.Matrix4().makeBasis(carRight,carUp,carFwd.clone().negate()));
        this.playerCar.root.position.copy(this.carPos); this.playerCar.root.quaternion.slerp(targetQuat,1-Math.exp(-18*dt));
        this.suspPitch=THREE.MathUtils.lerp(this.suspPitch,(brakeRev&&this.carSpeed>0)?-0.042:(wantNitro?0.036:(throttle?0.018:0)),10*dt);
        this.suspRoll=THREE.MathUtils.lerp(this.suspRoll,-steerIn*speedNorm*0.045+slipAngle*0.07,9*dt);
        this.playerCar.chassis.rotation.x=this.suspPitch; this.playerCar.chassis.rotation.z=this.suspRoll;
        this.playerCar.taillightMat.emissiveIntensity=(brakeRev&&this.carSpeed>0.5)?3.5:1.4;
        this.playerCar.reverseMat.emissiveIntensity=isReverse?2.5:0;
        this.wheelSpin-=(this.carSpeed*dt)/0.36;
        for(const w of this.playerCar.wheels){ w.spinGroup.rotation.x=this.wheelSpin; if(w.front) w.steerPivot.rotation.y=this.steerAngle*0.85; }
        const flameActive=wantNitro||(throttle&&this.carSpeed>maxSpeedMs*0.85), odNeonOwned=localStorage.getItem('odNeonOwned')==='1';
        this.playerCar.flameMat.color.setHex((wantNitro||odNeonOwned)?0x00f0ff:0xff7722);
        this.playerCar.flameMat.opacity=wantNitro?(0.75+Math.random()*0.25):(flameActive?0.45:0);
        for(const f of this.playerCar.exhaustFlames){ f.visible=flameActive; if(flameActive) f.scale.set(1,1,(wantNitro?1.35:0.65)+Math.random()*0.55); }
        if(driftIntensity>0.22&&this.carSpeed>14){
          const rc=this.carPos.clone().addScaledVector(carFwd,-1.36).addScaledVector(carUp,0.04);
          const rl=rc.clone().addScaledVector(carRight,-0.94), rr=rc.clone().addScaledVector(carRight,0.94);
          this.fx.spawnSkid(rl,targetQuat); this.fx.spawnSkid(rr,targetQuat);
          if(Math.random()<0.7){
            this.fx.spawnSmoke(rl,carFwd.clone().multiplyScalar(-this.carSpeed*0.16));
            this.fx.spawnSmoke(rr,carFwd.clone().multiplyScalar(-this.carSpeed*0.16));
          }
        }
        this.traffic.update(dt,this.playerS,this.difficulty);
        for(const tc of this.traffic.cars){
          const ds=tc.s-this.playerS, dlat=Math.abs(tc.lat-this.playerLat);
          if(!tc.passed&&ds<-3.2&&ds>-14){
            tc.passed=true;
            if(dlat<3.7&&this.carSpeed>32){
              this.overtakes++; this.comboChain++;
              this.combo=Math.min(10.0,+(this.combo+(this.comboChain>2?0.5:0.25)).toFixed(2));
              this.bestCombo=Math.max(this.bestCombo,this.combo); this.comboTimer=4.5;
              const pts=Math.round(500*this.combo); this.score+=pts; this.nitro=Math.min(100,this.nitro+15);
              this.audio.playChime(740+this.comboChain*55,1180+this.comboChain*75);
              const tag=this.comboChain>=4?'GODLIKE WEAVE':this.comboChain===3?'TRIPLE OVERTAKE':this.comboChain===2?'DOUBLE OVERTAKE':'NEAR MISS';
              this.callout(`${tag}! +${pts}`,'#00f0ff');
            }
          }
          if(Math.abs(ds)<tc.halfLen+2.0&&dlat<1.85&&this.impactCooldown<=0){
            this.impactCooldown=0.45; const ispd=Math.max(0,absSpd-tc.speed);
            this.carSpeed=isReverse?5:Math.max(10,this.carSpeed*0.56);
            this.integrity=Math.max(0,this.integrity-(10+ispd*0.30));
            this.combo=1.0; this.comboChain=0; this.camShake=0.80; this.audio.playImpact(1.1);
            tc.wobble=(this.playerLat<tc.lat?-0.22:0.22); tc.s+=6;
            this.fx.spawnSparks(this.carPos.clone().add(new THREE.Vector3(0,0.7,0)),18);
            this.callout('IMPACT! CHASSIS DAMAGED','#ff2a3c');
            if(this.integrity<=0){ this.integrity=1; this.callout('CRITICAL DAMAGE! REACH NEXT BONUS GATE','#ff2a3c'); }
          }
        }
        this.playTime+=dt; this.difficulty=1+Math.floor(this.playTime/28);
        if(this.playerS>=this.nextCheckpointS){
          this.timeLeft+=22.0; this.integrity=Math.min(100,this.integrity+18);
          this.nitro=Math.min(100,this.nitro+25); this.score+=5000; this.nextCheckpointS+=950;
          this.audio.playChime(520,980); this.callout('DISTANCE BONUS! +5,000  /  REPAIR + NITRO','#ffb800');
        }
        if(this.comboTimer>0){ this.comboTimer-=dt; if(this.comboTimer<=0){ this.combo=Math.max(1.0,+(this.combo-0.5).toFixed(2)); this.comboChain=0; } }
        const kmh=absSpd*3.6; if(!isReverse&&kmh>this.topSpeedKmh) this.topSpeedKmh=kmh;
        if(!isReverse) this.score+=(this.carSpeed*2.2)*this.combo*dt;
        const camYaw=lerpAngle(this.velYaw,this.headingYaw,0.42), camFwd=new THREE.Vector3(-Math.sin(camYaw),0,-Math.cos(camYaw));
        const camDistance=this.cameraMode===1?3.9:this.cameraMode===2?0.85:6.8+speedNorm*2.2+(wantNitro?1.4:0);
        const camHeight=this.cameraMode===1?1.05:this.cameraMode===2?1.22:2.55+speedNorm*0.3;
        const desiredCamPos=this.carPos.clone().addScaledVector(camFwd,this.cameraMode===2?1.45:-camDistance).addScaledVector(proj.up,camHeight);
        desiredCamPos.y=Math.max(desiredCamPos.y,this.track.projectWorld(desiredCamPos,this.trackIdx).pos.y+(this.cameraMode===2?0.72:1.65));
        this.camPos.lerp(desiredCamPos,1-Math.exp(-9.5*dt));
        this.camLook.lerp(this.carPos.clone().addScaledVector(carFwd,this.cameraMode===2?24.0:12.0).addScaledVector(proj.up,this.cameraMode===2?0.45:1.05),1-Math.exp(-14*dt));
        this.camera.position.copy(this.camPos);
        if(this.camShake>0.01){
          this.camera.position.x+=(Math.random()-0.5)*this.camShake;
          this.camera.position.y+=(Math.random()-0.5)*this.camShake*0.8;
          this.camShake=Math.max(0,this.camShake-2.6*dt);
        }
        this.camera.lookAt(this.camLook);
        this.camera.fov=THREE.MathUtils.lerp(this.camera.fov,(this.cameraMode===2?68:61)+speedNorm*18+(wantNitro?12:0),7*dt);
        this.camera.updateProjectionMatrix();
        this.skyDome.position.copy(this.camera.position); this.groundPlane.position.set(this.carPos.x,this.carPos.y-38,this.carPos.z);
        document.getElementById('nitro-vignette').style.opacity=wantNitro?'0.92':(this.combo>=5?'0.62':(kmh>290?'0.35':'0'));
        document.body.classList.toggle('overdrive-fever',this.combo>=5||wantNitro);
        document.body.classList.toggle('speed-rush',kmh>250||wantNitro);
        const engTelemetry=this.audio.update(dt,this.carSpeed,maxSpeedMs,isReverse,throttle||(isReverse&&brakeRev?1:0),driftIntensity,wantNitro,carSpec.engine,true)
          ||{gear:isReverse?'R':1,rpm:carSpec.engine.idle,rpmNorm:0.1};
        const gearEl=document.getElementById('hud-gear'); gearEl.textContent=engTelemetry.gear; gearEl.classList.toggle('rev',isReverse);
        document.getElementById('hud-rpm-txt').textContent=`${engTelemetry.rpm} RPM`;
        document.getElementById('rpm-fill').style.width=`${engTelemetry.rpmNorm*100}%`;
        document.getElementById('hud-score').textContent=Math.floor(this.score).toLocaleString();
        document.getElementById('hud-combo').textContent=`x${this.combo.toFixed(1)}`;
        const dh=document.getElementById('hud-drift'); if(dh) dh.textContent=`DRIFT ${Math.floor(this.driftScore).toLocaleString()}`;
        document.getElementById('hud-zone').textContent=proj.zone;
        const tEl=document.getElementById('hud-timer'); tEl.textContent='∞'; tEl.classList.remove('critical');
        document.getElementById('hud-checkpoint').textContent=`NEXT BONUS: ${Math.max(0,Math.round(this.nextCheckpointS-this.playerS))}m`;
        document.getElementById('integrity-fill').style.width=`${this.integrity}%`;
        document.getElementById('hud-integrity-txt').textContent=`${Math.round(this.integrity)}%`;
        document.getElementById('hud-dist').textContent=`${(this.playerS/1000).toFixed(2)} km`;
        document.getElementById('hud-overtakes').textContent=this.overtakes;
        document.getElementById('hud-topspeed').textContent=`${Math.round(this.topSpeedKmh)} km/h`;
        document.getElementById('hud-speed').textContent=Math.round(kmh);
        document.getElementById('nitro-fill').style.width=`${this.nitro}%`;
      }
      _updateGarage(dt){
        if(!this.isDragging) this.showroomYaw+=dt*0.34;
        if(this.playerCar){ this.playerCar.root.position.set(1.4,0,-14); this.playerCar.root.rotation.set(0,this.showroomYaw,0); }
        this.camera.fov=48; this.camera.updateProjectionMatrix();
        this.camera.position.set(1.2,2.0,-7.2); this.camera.lookAt(0.1,0.72,-14);
        this.skyDome.position.copy(this.camera.position); this.groundPlane.position.set(0,-34,-14);
      }
      _loop(){
        requestAnimationFrame(()=>this._loop());
        const now=performance.now(), dt=Math.min(0.05,(now-this.lastTime)/1000); this.lastTime=now;
        if(this.state==='garage') this._updateGarage(dt);
        else if(this.state==='playing'){ this._updateDriving(dt); this.fx.update(dt); }
        this.renderer.render(this.scene,this.camera);
      }
    }
    function setupOverdriveMultiplayer(game){
      const statusEl=document.getElementById('od-status'), codeEl=document.getElementById('od-room-code'), setStatus=(m)=>{statusEl.textContent=m;};
      const raceStatus=document.getElementById('od-race-status'), meDistEl=document.getElementById('od-me-dist');
      const friendDistEl=document.getElementById('od-friend-dist'), meBar=document.getElementById('od-me-bar');
      const friendBar=document.getElementById('od-friend-bar'), walletEl=document.getElementById('od-wallet');
      const tuneEl=document.getElementById('od-tune-level'), neonEl=document.getElementById('od-neon-state'), GOAL=5000;
      let peer=null, connection=null, roomCode='', remoteCar=null, lastPacketAt=0, remoteProgress=0, localRaceActive=false, rewardPaid=false, lastRaceSend=0;
      const makeRoomCode=()=>String(Math.floor(100000+Math.random()*900000));
      const coins=()=>Math.max(0,Number(localStorage.getItem('odCoins')||0));
      const tuneLevel=()=>Math.max(0,Math.min(10,Number(localStorage.getItem('odTuneLevel')||0)));
      const refreshRewards=()=>{
        walletEl.textContent=coins().toLocaleString()+' C'; tuneEl.textContent='Lv.'+tuneLevel();
        neonEl.textContent=localStorage.getItem('odNeonOwned')==='1'?'보유':'미보유';
      };
      const updateRaceBars=()=>{
        const mine=Math.max(0,game.playerS-(game.__odRaceStartS||16));
        meDistEl.textContent=(mine/1000).toFixed(2)+' / 5.00 km';
        friendDistEl.textContent=lastPacketAt?(remoteProgress/1000).toFixed(2)+' / 5.00 km':'대기 중';
        meBar.style.width=Math.min(100,mine/GOAL*100)+'%'; friendBar.style.width=Math.min(100,remoteProgress/GOAL*100)+'%';
      };
      const rewardRace=(result)=>{
        if(rewardPaid) return; rewardPaid=true;
        const award=result==='win'?1200:result==='draw'?800:500;
        localStorage.setItem('odCoins',String(coins()+award));
        localStorage.setItem('odTuneChips',String(Math.max(0,Number(localStorage.getItem('odTuneChips')||0))+1));
        raceStatus.textContent=(result==='win'?'🏆 승리!':result==='draw'?'🤝 무승부!':'레이스 완료!')+' +'+award.toLocaleString()+' 코인 · 튜닝 칩 +1 지급';
        refreshRewards();
      };
      const removeRemote=()=>{ if(remoteCar){game.scene.remove(remoteCar.root);disposeObjectTree(remoteCar.root,true);remoteCar=null;} };
      const ensureRemote=(ci,pi)=>{
        if(remoteCar&&remoteCar.__carIndex===ci&&remoteCar.__paintIndex===pi) return;
        removeRemote();
        remoteCar=createHypercarModel(HYPERCARS[Math.max(0,Math.min(HYPERCARS.length-1,ci|0))],pi|0);
        remoteCar.root.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true;}});
        remoteCar.root.scale.setScalar(1.015); game.scene.add(remoteCar.root);
        remoteCar.__carIndex=ci; remoteCar.__paintIndex=pi;
      };
      const handlePacket=(data)=>{
        if(!data||typeof data!=='object') return;
        if(data.type==='state'&&Array.isArray(data.pos)&&data.pos.length===3){
          lastPacketAt=performance.now(); ensureRemote(data.car||0,data.paint||0);
          remoteCar.root.position.set(data.pos[0],data.pos[1],data.pos[2]);
          if(Array.isArray(data.quat)&&data.quat.length===4) remoteCar.root.quaternion.set(data.quat[0],data.quat[1],data.quat[2],data.quat[3]);
          if(remoteCar.chassis) remoteCar.chassis.rotation.z=Number(data.roll||0);
          if(remoteCar.taillightMat) remoteCar.taillightMat.emissiveIntensity=data.brake?3.2:1.4;
          if(remoteCar.flameMat){ remoteCar.flameMat.opacity=data.nitro?.8:0; remoteCar.flameMat.color.setHex(0x00f0ff); }
          if(Array.isArray(data.wheels)&&remoteCar.wheels) remoteCar.wheels.forEach((w,i)=>{if(data.wheels[i]!=null)w.spinGroup.rotation.x=data.wheels[i];});
        } else if(data.type==='race-progress'){
          lastPacketAt=performance.now(); remoteProgress=Math.max(0,Number(data.distance)||0); updateRaceBars();
          if(data.finished&&!rewardPaid&&localRaceActive){
            if(game.playerS-(game.__odRaceStartS||16)>=GOAL) rewardRace('draw'); else rewardRace('loss');
          } else if(data.finished&&!localRaceActive){
            raceStatus.textContent='친구가 5km를 완주했습니다! 나도 주행을 시작해 대결하세요.';
          }
        } else if(data.type==='race-result'&&data.result==='win'&&!rewardPaid) rewardRace('loss');
      };
      const bindConnection=(conn)=>{
        if(connection&&connection.open) connection.close(); connection=conn;
        conn.on('open',()=>setStatus('친구와 연결됨! 두 사람 모두 주행을 시작하면 5km 레이스가 열립니다.'));
        conn.on('data',handlePacket);
        conn.on('close',()=>{setStatus('친구 연결이 끊어졌습니다.');removeRemote();connection=null;lastPacketAt=0;});
        conn.on('error',e=>setStatus('연결 오류: '+(e.message||'다시 시도하세요.')));
      };
      const createPeer=(id,onReady)=>{
        if(!window.Peer){setStatus('온라인 라이브러리를 불러오지 못했습니다.');return;}
        if(peer){try{peer.destroy();}catch(e){} peer=null;}
        setStatus('온라인 서버 연결 중...'); peer=new Peer(id,{debug:1});
        peer.on('open',onReady); peer.on('connection',bindConnection);
        peer.on('error',e=>setStatus('접속 실패: '+(e.type==='unavailable-id'?'방 코드가 이미 사용 중입니다.':(e.message||e.type))));
        peer.on('disconnected',()=>setStatus('온라인 신호 서버 연결이 끊겼습니다.'));
      };
      document.getElementById('od-create').onclick=()=>{ roomCode=makeRoomCode(); codeEl.textContent=roomCode; createPeer('od-'+roomCode,()=>setStatus('방 생성 완료! 친구에게 위의 6자리 코드를 보내세요.')); };
      document.getElementById('od-copy').onclick=async()=>{ if(!roomCode){setStatus('먼저 방 만들기를 눌러주세요.');return;} try{await navigator.clipboard.writeText(roomCode);setStatus('초대 코드 복사 완료!');}catch(e){setStatus('코드를 직접 복사하세요: '+roomCode);} };
      document.getElementById('od-join').onclick=()=>{
        const code=document.getElementById('od-join-code').value.replace(/\D/g,'').slice(0,6);
        if(code.length!==6){setStatus('6자리 초대 코드를 입력하세요.');return;}
        roomCode=code; codeEl.textContent=code;
        createPeer(undefined,()=>{setStatus('친구 방에 접속 중...');bindConnection(peer.connect('od-'+code,{reliable:true}));});
      };
      document.getElementById('od-hide').onclick=()=>{
        const p=document.getElementById('od-multi'), h=p.dataset.hidden==='1';
        p.dataset.hidden=h?'0':'1'; p.style.transform=h?'':'translateX(calc(100% + 22px))';
      };
      document.getElementById('od-buy-tune').onclick=()=>{
        if(tuneLevel()>=10){raceStatus.textContent='튜닝은 최대 레벨입니다.';return;}
        if(coins()<300){raceStatus.textContent='코인이 부족합니다.';return;}
        localStorage.setItem('odCoins',String(coins()-300)); localStorage.setItem('odTuneLevel',String(tuneLevel()+1));
        raceStatus.textContent='엔진 튜닝 완료!'; refreshRewards();
      };
      document.getElementById('od-buy-neon').onclick=()=>{
        if(localStorage.getItem('odNeonOwned')==='1'){raceStatus.textContent='이미 보유 중입니다.';return;}
        if(coins()<500){raceStatus.textContent='코인이 부족합니다.';return;}
        localStorage.setItem('odCoins',String(coins()-500)); localStorage.setItem('odNeonOwned','1');
        raceStatus.textContent='네온 스킨 해금!'; refreshRewards();
      };
      const origStart=game.startRace.bind(game);
      game.startRace=function(){
        origStart(); this.__odRaceStartS=this.playerS; localRaceActive=true; rewardPaid=false; remoteProgress=0;
        raceStatus.textContent=connection&&connection.open?'레이스 시작! 먼저 5km를 달리세요!':'무한주행 시작! 친구와 연결하면 5km 대결을 할 수 있습니다.';
        updateRaceBars();
      };
      const origLoop=game._loop.bind(game);
      game._loop=function(){
        if(connection&&connection.open&&this.playerCar&&this.state==='playing'){
          const now=performance.now();
          if(now-(this.__odLastSend||0)>50){
            this.__odLastSend=now; const p=this.playerCar.root.position, q=this.playerCar.root.quaternion;
            try{connection.send({type:'state',pos:[p.x,p.y,p.z],quat:[q.x,q.y,q.z,q.w],car:this.selectedCarIdx,paint:this.selectedPaintIdx,roll:this.suspRoll,brake:this.carSpeed<0,nitro:this.nitro>0&&this.carSpeed>30,wheels:this.playerCar.wheels.map(w=>w.spinGroup.rotation.x)});}catch(e){}
          }
          if(now-lastRaceSend>250){
            lastRaceSend=now; const d=Math.max(0,this.playerS-(this.__odRaceStartS||16));
            try{connection.send({type:'race-progress',distance:d,finished:d>=GOAL});}catch(e){}
          }
          if(remoteCar&&lastPacketAt&&now-lastPacketAt>5000){ removeRemote(); lastPacketAt=0; }
        }
        if(this.state==='playing'&&localRaceActive){
          const d=Math.max(0,this.playerS-(this.__odRaceStartS||16)); updateRaceBars();
          if(d>=GOAL&&!rewardPaid){
            if(connection&&connection.open){ try{connection.send({type:'race-result',result:'win'});}catch(e){} rewardRace(remoteProgress>=GOAL?'draw':'win'); }
            else { raceStatus.textContent='5km 달성! 친구와 연결된 레이스에서 승리 보상을 받을 수 있습니다.'; }
          }
        }
        origLoop();
      };
      refreshRewards();
      window.overdriveMultiplayer={
        getRoomCode:()=>roomCode,
        disconnect:()=>{if(connection)connection.close();if(peer)peer.destroy();removeRemote();setStatus('연결 종료');}
      };
    }
    try {
      window.overdriveGame=new OverdriveGame(); setupOverdriveMultiplayer(window.overdriveGame); window.__overdriveBooted=true;
      const bp=document.getElementById('boot-error'); if(bp) bp.style.display='none';
    } catch(error){
      console.error('OVERDRIVE initialization failed:',error);
      window.__showOverdriveBootError(error&&error.stack?error.stack:String(error));
    }
    });
  __CLOSE_SCRIPT__
</body>
</html>
  </script>
```


<script type="text/plain" id="src-crimson">
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>CRIMSON SANCTUM // 2D 중세 서바이버</title>
  <style>
    :root {
      --bg: #0c0910;
      --panel: rgba(20, 14, 24, 0.92);
      --gold: #e6b84c;
      --gold-dim: #8a6924;
      --crimson: #c9243b;
      --crimson-bright: #ff3b5c;
      --bone: #e9dfd1;
      --muted: #9b8c82;
      --mint: #52e09d;
      --cyan: #5fd6ff;
    }

    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden; background: var(--bg); color: var(--bone);
      font-family: 'Courier New', 'Noto Sans Mono', monospace;
    }

    canvas { display: block; width: 100%; height: 100%; touch-action: none; image-rendering: pixelated; }
    .ui-sans { font-family: 'Segoe UI', system-ui, sans-serif; }

    #hud {
      position: fixed; inset: 0; pointer-events: none; z-index: 10;
      display: none; flex-direction: column; justify-content: space-between;
    }
    #hud.active { display: flex; }

    #xp-bar-wrap {
      width: 100%; height: 14px; background: #140d18;
      border-bottom: 2px solid var(--gold-dim); position: relative;
      box-shadow: 0 4px 16px rgba(0,0,0,0.7);
    }
    #xp-fill {
      height: 100%; width: 0%;
      background: linear-gradient(90deg, #1b65a6, #43b4ff, #b3ecff);
      box-shadow: 0 0 12px rgba(70, 190, 255, 0.8);
      transition: width 0.1s linear;
    }
    #xp-level {
      position: absolute; right: 14px; top: 50%; transform: translateY(-50%);
      font-size: 11px; font-weight: 900; color: #fff; text-shadow: 0 1px 3px #000;
      font-family: 'Segoe UI', sans-serif; letter-spacing: 1px;
    }

    .hud-top-row {
      display: flex; justify-content: space-between; align-items: flex-start;
      padding: 10px 16px; gap: 12px;
    }

    .slots-wrap { display: flex; flex-direction: column; gap: 4px; }
    .slot-row { display: flex; gap: 4px; }
    .slot-box {
      width: 34px; height: 34px; border-radius: 5px;
      background: rgba(16, 11, 20, 0.85); border: 1px solid #4e3b28;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      font-size: 15px; position: relative;
    }
    .slot-box.evolved { border-color: var(--crimson-bright); box-shadow: 0 0 10px rgba(255, 59, 92, 0.6); }
    .slot-lv {
      position: absolute; bottom: 1px; right: 2px;
      font-size: 9px; font-weight: 800; color: var(--gold);
      font-family: 'Segoe UI', sans-serif; text-shadow: 0 1px 2px #000;
    }

    .hud-center-stats { text-align: center; text-shadow: 0 2px 6px rgba(0,0,0,0.95); }
    #hud-timer { font-size: 26px; font-weight: 900; color: var(--bone); letter-spacing: 2px; font-variant-numeric: tabular-nums; }
    #hud-substats {
      display: flex; gap: 14px; justify-content: center; font-size: 12px;
      font-family: 'Segoe UI', sans-serif; font-weight: 700; color: var(--gold); margin-top: 2px;
    }

    .hud-actions { display: flex; gap: 6px; pointer-events: auto; }
    .gothic-btn-sm {
      background: rgba(24, 17, 29, 0.88); color: var(--bone);
      border: 1px solid var(--gold-dim); border-radius: 6px;
      padding: 6px 10px; font-size: 11px; font-weight: 800; cursor: pointer;
      font-family: 'Segoe UI', sans-serif;
    }
    .gothic-btn-sm:hover { border-color: var(--gold); background: rgba(60, 42, 24, 0.8); }

    #boss-bar-wrap {
      align-self: center; width: min(460px, 86vw);
      background: rgba(18, 9, 14, 0.9); border: 2px solid var(--crimson);
      border-radius: 8px; padding: 6px 10px; display: none;
      box-shadow: 0 6px 24px rgba(201, 36, 59, 0.45);
    }
    #boss-bar-wrap.show { display: block; }
    #boss-name { font-size: 12px; font-weight: 900; color: #ff8ca0; letter-spacing: 1.5px; text-align: center; margin-bottom: 4px; }
    .boss-track { width: 100%; height: 10px; background: #1e0b12; border-radius: 5px; overflow: hidden; }
    #boss-fill { width: 100%; height: 100%; background: linear-gradient(90deg, #990f28, #ff3b5c); }

    .hud-bottom-row { display: flex; justify-content: space-between; align-items: flex-end; padding: 14px 18px; }
    #dash-pill {
      background: rgba(20, 14, 24, 0.86); border: 1px solid var(--gold-dim);
      border-radius: 8px; padding: 7px 12px; min-width: 138px;
      font-family: 'Segoe UI', sans-serif;
    }
    .dash-top { display: flex; justify-content: space-between; font-size: 10px; font-weight: 800; color: var(--gold); margin-bottom: 4px; }
    .dash-track { width: 100%; height: 6px; background: #261b2a; border-radius: 4px; overflow: hidden; }
    #dash-fill { width: 100%; height: 100%; background: linear-gradient(90deg, #c98f24, #ffe078); }

    #touch-dash-btn {
      pointer-events: auto; display: none;
      width: 72px; height: 72px; border-radius: 50%;
      background: rgba(34, 20, 26, 0.85); border: 2px solid var(--gold);
      color: var(--gold); font-family: 'Segoe UI', sans-serif;
      font-weight: 900; font-size: 12px; align-items: center; justify-content: center;
      box-shadow: 0 4px 18px rgba(0,0,0,0.65);
    }
    #touch-dash-btn:active { transform: scale(0.92); background: rgba(230, 184, 76, 0.28); }
    @media (pointer:coarse), (max-width:860px) {
      #touch-dash-btn { display: flex; }
    }

    #banner {
      position: fixed; top: 22%; left: 50%; transform: translate(-50%, -8px);
      z-index: 15; pointer-events: none; opacity: 0;
      font-size: clamp(20px, 3vw, 32px); font-weight: 900; letter-spacing: 2px;
      color: var(--gold); text-shadow: 0 0 18px rgba(230, 184, 76, 0.75), 0 3px 10px #000;
      transition: opacity 0.2s, transform 0.2s; white-space: nowrap;
    }
    #banner.show { opacity: 1; transform: translate(-50%, 0); }

    .overlay {
      position: fixed; inset: 0; z-index: 30;
      background: radial-gradient(circle at 50% 35%, rgba(44, 14, 24, 0.45), rgba(8, 5, 10, 0.88));
      display: flex; align-items: center; justify-content: center; padding: 16px;
    }
    .overlay.hidden { display: none; }

    .gothic-modal {
      width: min(920px, 100%); max-height: 92vh; overflow-y: auto;
      background: var(--panel);
      border: 2px solid var(--gold-dim);
      border-radius: 3px; padding: 24px 26px; image-rendering: pixelated;
      box-shadow: 0 24px 70px rgba(0,0,0,0.88), inset 0 0 40px rgba(201, 36, 59, 0.08);
    }

    .game-kicker { font-size: 11px; letter-spacing: 3px; color: var(--crimson-bright); font-weight: 800; text-transform: uppercase; font-family: 'Segoe UI', sans-serif; }
    .game-title {
      margin: 4px 0 6px; font-size: clamp(28px, 4.5vw, 44px); font-weight: 900;
      color: var(--gold); text-shadow: 0 3px 14px rgba(201, 36, 59, 0.55); letter-spacing: 1.5px;
    }
    .game-desc { font-size: 13px; color: #c4b5a7; margin-bottom: 16px; line-height: 1.5; }

    .sec-title {
      font-size: 12px; font-weight: 800; letter-spacing: 1.5px; color: var(--gold);
      border-bottom: 1px solid rgba(230, 184, 76, 0.25); padding-bottom: 5px; margin: 14px 0 10px;
      font-family: 'Segoe UI', sans-serif; text-transform: uppercase;
    }

    .card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 10px; }
    .card {
      background: rgba(34, 23, 38, 0.72); border: 1px solid #4e3b2c;
      border-radius: 2px; padding: 13px 14px; text-align: left; color: inherit;
      cursor: pointer; transition: transform 0.14s, border-color 0.14s, background 0.14s;
    }
    .card:hover { transform: translateY(-2px); border-color: var(--gold); background: rgba(54, 34, 48, 0.85); }
    .card.selected { border: 2px solid var(--gold); background: rgba(68, 36, 44, 0.9); box-shadow: 0 0 20px rgba(230, 184, 76, 0.22); }
    .card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
    .card-name { font-size: 16px; font-weight: 900; color: #fff; }
    .card-badge { font-size: 10px; font-weight: 800; padding: 2px 7px; border-radius: 4px; background: rgba(230,184,76,0.18); color: var(--gold); font-family: 'Segoe UI', sans-serif; }
    .card-text { font-size: 12px; color: #c7b8aa; line-height: 1.45; font-family: 'Segoe UI', sans-serif; }

    .shrine-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 8px; }
    .shrine-btn {
      background: rgba(26, 18, 30, 0.85); border: 1px solid #4a392c; border-radius: 8px;
      padding: 10px 12px; color: var(--bone); text-align: left; cursor: pointer;
      font-family: 'Segoe UI', sans-serif; display: flex; justify-content: space-between; align-items: center; gap: 8px;
    }
    .shrine-btn:hover { border-color: var(--gold); }
    .shrine-cost { font-size: 11px; font-weight: 900; color: var(--gold); white-space: nowrap; }

    .btn-medieval {
      background: linear-gradient(135deg, #9e1b30, #d62d47);
      color: #fff6e6; border: 2px solid var(--gold); border-radius: 9px;
      padding: 13px 30px; font-size: 15px; font-weight: 900; letter-spacing: 1.5px;
      cursor: pointer; box-shadow: 0 0 24px rgba(201, 36, 59, 0.45);
      font-family: 'Segoe UI', sans-serif;
    }
    .btn-medieval:hover { filter: brightness(1.12); transform: translateY(-1px); }
    .btn-ghost {
      background: rgba(255,255,255,0.06); color: var(--bone);
      border: 1px solid #6b5442; border-radius: 9px;
      padding: 12px 22px; font-size: 14px; font-weight: 800; cursor: pointer;
      font-family: 'Segoe UI', sans-serif;
    }

    .lv-card {
      background: linear-gradient(180deg, rgba(44, 26, 40, 0.95), rgba(20, 13, 24, 0.96));
      border: 2px solid #6b5234; border-radius: 2px; padding: 16px;
      cursor: pointer; text-align: left; color: inherit; position: relative;
      transition: transform 0.14s, border-color 0.14s, box-shadow 0.14s;
    }
    .lv-card:hover { transform: translateY(-3px); border-color: var(--gold); box-shadow: 0 8px 28px rgba(230, 184, 76, 0.28); }
    .lv-card.evo { border-color: var(--crimson-bright); box-shadow: 0 0 24px rgba(255, 59, 92, 0.35); }
    .lv-key {
      position: absolute; top: 10px; right: 10px; width: 22px; height: 22px; border-radius: 5px;
      background: rgba(230, 184, 76, 0.2); border: 1px solid var(--gold);
      display: flex; align-items: center; justify-content: center;
      font-size: 11px; font-weight: 900; color: var(--gold); font-family: 'Segoe UI', sans-serif;
    }
    .lv-tag { font-size: 10px; font-weight: 900; font-family: 'Segoe UI', sans-serif; color: var(--mint); letter-spacing: 1px; margin-bottom: 4px; }
    .lv-tag.evo { color: var(--crimson-bright); }
    .lv-syn { margin-top: 8px; font-size: 11px; color: var(--gold); font-family: 'Segoe UI', sans-serif; }

    .controls-bar {
      margin-top: 12px; padding: 9px 12px; border-radius: 8px;
      background: rgba(0,0,0,0.32); border: 1px solid rgba(255,255,255,0.08);
      font-size: 11.5px; color: #bfb0a2; font-family: 'Segoe UI', sans-serif;
      display: flex; flex-wrap: wrap; gap: 8px 16px;
    }
    kbd {
      background: rgba(230, 184, 76, 0.18); border: 1px solid rgba(230, 184, 76, 0.45);
      border-radius: 4px; padding: 1px 6px; font-size: 11px; font-weight: 800; color: #fff;
    }
    .pixel-tag { font-family: 'Courier New', monospace; letter-spacing: 1px; text-shadow: 2px 2px #000; }
    .js-blocked-box {
      padding: 14px; border-radius: 8px; border: 1px solid #ff3b5c;
      background: rgba(120, 18, 36, 0.35); color: #ffd4dc; font-size: 13px;
      line-height: 1.6; font-family: 'Segoe UI', sans-serif;
    }
  </style>
</head>
<body>
  <canvas id="game"></canvas>

  <div id="hud">
    <div>
      <div id="xp-bar-wrap">
        <div id="xp-fill"></div>
        <span id="xp-level">LV. 1</span>
      </div>
      <div class="hud-top-row">
        <div class="slots-wrap">
          <div class="slot-row" id="slots-weapons"></div>
          <div class="slot-row" id="slots-relics"></div>
        </div>
        <div class="hud-center-stats">
          <div id="hud-timer">00:00</div>
          <div id="hud-substats">
            <span id="hud-kills">💀 0</span>
            <span id="hud-gold">🪙 0</span>
            <span id="hud-hp">❤️ 120/120</span>
          </div>
        </div>
        <div class="hud-actions">
          <button type="button" class="gothic-btn-sm" id="btn-mute">🔊 [M]</button>
          <button type="button" class="gothic-btn-sm" id="btn-pause">⏸ [P]</button>
        </div>
      </div>
      <div id="boss-bar-wrap">
        <div id="boss-name">BLOOD GARGOYLE LORD</div>
        <div class="boss-track"><div id="boss-fill"></div></div>
      </div>
    </div>
    <div class="hud-bottom-row">
      <div id="dash-pill">
        <div class="dash-top"><span>DASH [SPACE]</span><span id="dash-state">READY</span></div>
        <div class="dash-track"><div id="dash-fill"></div></div>
      </div>
      <button type="button" id="touch-dash-btn">DASH</button>
    </div>
  </div>

  <div id="banner"></div>

  <div class="overlay" id="screen-title">
    <div class="gothic-modal">
      <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap;">
        <div>
          <div class="game-kicker pixel-tag">8-BIT DARK FANTASY ROGUELITE</div>
          <h1 class="game-title">CRIMSON SANCTUM</h1>
        </div>
        <div style="text-align:right;font-family:'Segoe UI',sans-serif;">
          <div style="font-size:11px;color:#9b8c82;font-weight:800;">보유 금화</div>
          <div id="meta-gold" style="font-size:22px;font-weight:900;color:var(--gold);">🪙 0</div>
        </div>
      </div>
      <p class="game-desc">
        핏빛 달이 뜬 중세 성소에서 몰려오는 언데드와 악마 군단을 처치하고, 무기와 성스러운 유물을 조합해 신화 각성을 이루세요!
      </p>
      <div class="sec-title">1. 영웅 선택</div>
      <div class="card-grid" id="class-grid"></div>
      <div class="sec-title">2. 성소 영구 강화 (금화 사용)</div>
      <div class="shrine-grid" id="shrine-grid"></div>
      <div class="controls-bar">
        <span><kbd>W A S D</kbd> / <kbd>↑ ↓ ← →</kbd> 이동 (터치 드래그 지원)</span>
        <span><kbd>Space</kbd> 무적 대시</span>
        <span><kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> 레벨업 빠른 선택</span>
        <span><kbd>P</kbd> / <kbd>Esc</kbd> 일시정지</span>
        <span><kbd>M</kbd> 소리 켜기/끄기</span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-top:16px;flex-wrap:wrap;gap:10px;">
        <span id="meta-best" class="ui-sans" style="font-size:13px;font-weight:800;color:var(--gold);">최고 생존 시간: 00:00</span>
        <button type="button" class="btn-medieval" id="btn-start">출정하기 // ENTER SANCTUM</button>
      </div>
    </div>
  </div>

  <div class="overlay hidden" id="screen-levelup">
    <div class="gothic-modal" style="max-width:780px;">
      <div class="game-kicker">Level Up // Blessing of the Sanctum</div>
      <h2 class="game-title" style="font-size:30px;margin-bottom:12px;">축복을 선택하세요</h2>
      <div class="card-grid" id="levelup-cards"></div>
    </div>
  </div>

  <div class="overlay hidden" id="screen-chest">
    <div class="gothic-modal" style="max-width:520px;text-align:center;">
      <div class="game-kicker">Boss Defeated // Ancient Reliquary</div>
      <h2 class="game-title" style="font-size:32px;">황금 보물상자</h2>
      <div id="chest-items" style="display:flex;flex-direction:column;gap:10px;margin:16px 0;"></div>
      <button type="button" class="btn-medieval" id="btn-chest-ok">수령하고 계속하기</button>
    </div>
  </div>

  <div class="overlay hidden" id="screen-pause">
    <div class="gothic-modal" style="max-width:420px;text-align:center;">
      <div class="game-kicker">Sanctum Paused</div>
      <h2 class="game-title" style="font-size:32px;margin-bottom:18px;">일시 정지</h2>
      <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;">
        <button type="button" class="btn-medieval" id="btn-resume">계속 싸우기</button>
        <button type="button" class="btn-ghost" id="btn-quit">성소로 귀환</button>
      </div>
    </div>
  </div>

  <div class="overlay hidden" id="screen-gameover">
    <div class="gothic-modal" style="max-width:560px;text-align:center;">
      <div class="game-kicker" id="go-kicker">Fallen in the Bloodmoon</div>
      <h2 class="game-title" style="font-size:34px;margin-bottom:14px;" id="go-title">전투 기록</h2>
      <div id="go-stats" class="card-grid" style="grid-template-columns:repeat(2,1fr);margin-bottom:18px;"></div>
      <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;">
        <button type="button" class="btn-ghost" id="btn-go-title">성소(메뉴)로</button>
        <button type="button" class="btn-medieval" id="btn-go-retry">다시 도전</button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      const safeStorage = {
        get(k, fb) { try { const v = localStorage.getItem(k); return v === null ? fb : v; } catch { return fb; } },
        set(k, v) { try { localStorage.setItem(k, String(v)); } catch {} }
      };

      const CLASSES = [
        {
          id: 'paladin', name: '성기사 알드릭', badge: '근접 / 방어',
          weapon: 'sword', color: '#e6b84c', cloak: '#8c1d2e',
          hp: 125, speed: 165, might: 0.95, armor: 1, cd: 1.08, crit: 0.06,
          desc: '시작 무기: 성검 참격\n넓은 전후방 검기와 튼튼한 판금 갑옷으로 전선을 돌파합니다.'
        },
        {
          id: 'mage', name: '혈마법사 라이라', badge: '추적 / 쿨감',
          weapon: 'bolt', color: '#ff4268', cloak: '#321445',
          hp: 95, speed: 180, might: 0.90, armor: 0, cd: 0.98, crit: 0.08,
          desc: '시작 무기: 진홍빛 마탄\n가장 가까운 적을 추적하는 혈마탄과 빠른 시전 속도를 지녔습니다.'
        },
        {
          id: 'hunter', name: '사냥꾼 베인', badge: '연사 / 치명타',
          weapon: 'crossbow', color: '#7ee6ff', cloak: '#1b3536',
          hp: 105, speed: 185, might: 0.92, armor: 0, cd: 1.05, crit: 0.16,
          desc: '시작 무기: 은빛 석궁\n고속 은화살과 높은 치명타 확률로 적을 꿰뚫습니다.'
        }
      ];

      const WEAPONS = {
        sword: {
          id: 'sword', name: '성검 참격', icon: '⚔️', maxLv: 5,
          syn: 'ruby', synName: '루비 반지', evoName: '천벌의 대검', evoIcon: '🌟',
          desc: ['바라보는 방향으로 황금 검기를 가릅니다.', '검기 크기 +25%, 양방향 참격', '피해량 +35%, 쿨타임 감소', '검기 파동이 더욱 넓고 강해집니다.', '성스러운 대검의 극의 도달']
        },
        bolt: {
          id: 'bolt', name: '진홍빛 마탄', icon: '🩸', maxLv: 5,
          syn: 'hourglass', synName: '마력의 모래시계', evoName: '혈월의 사신구', evoIcon: '🌑',
          desc: ['가장 가까운 적에게 추적 혈마탄 발사', '탄환 +1발 추가 발사', '관통 +1, 피해량 +30%', '탄환 +1발, 발사 속도 향상', '적 처치 시 혈마력 폭발']
        },
        crossbow: {
          id: 'crossbow', name: '은빛 석궁', icon: '🏹', maxLv: 5,
          syn: 'boots', synName: '신속의 장화', evoName: '만개의 은화살', evoIcon: '💠',
          desc: ['전방으로 고속 관통 은화살을 쏩니다.', '화살 +1발, 치명타 확률 증가', '피해량 +30%, 관통력 강화', '화살 +1발, 연사 속도 향상', '은빛 폭풍 사격']
        },
        book: {
          id: 'book', name: '수호 성서', icon: '📖', maxLv: 5,
          syn: 'tome', synName: '현자의 서', evoName: '영원의 성서', evoIcon: '✨',
          desc: ['주위를 회전하는 성서가 적을 쳐냅니다.', '성서 +1권 추가', '회전 속도 및 범위 +25%', '성서 +1권, 피해량 +35%', '성서 +1권, 절대 수호진']
        },
        water: {
          id: 'water', name: '성수병', icon: '🧪', maxLv: 5,
          syn: 'chalice', synName: '자석 성배', evoName: '심판의 성화', evoIcon: '🔥',
          desc: ['적 주위에 성수를 던져 지속 피해 장판 생성', '성수병 +1개, 범위 +20%', '장판 지속시간 및 피해량 증가', '성수병 +1개 투척', '푸른 정화의 불꽃']
        },
        axe: {
          id: 'axe', name: '전투 도끼', icon: '🪓', maxLv: 5,
          syn: 'armor', synName: '강철 갑옷', evoName: '피의 도륙자', evoIcon: '🩸',
          desc: ['높은 피해의 회전 도끼를 포물선으로 투척', '도끼 +1자루, 관통력 증가', '도끼 크기 +25%, 피해 +40%', '도끼 +1자루 추가', '거대 도끼 폭풍']
        },
        lightning: {
          id: 'lightning', name: '천둥 지팡이', icon: '⚡', maxLv: 5,
          syn: 'tome', synName: '현자의 서', evoName: '심판의 뇌전', evoIcon: '🌩️',
          desc: ['무작위 적의 머리 위에 벼락을 내립니다.', '낙뢰 +1회 추가', '번개 범위 및 피해 +35%', '낙뢰 +1회, 쿨타임 감소', '하늘의 징벌']
        },
        flame: {
          id: 'flame', name: '픽셀 화염구', icon: '🔥', maxLv: 5,
          syn: 'ruby', synName: '루비 반지', evoName: '8비트 용암폭풍', evoIcon: '🌋',
          desc: ['불타는 구체를 가장 가까운 적에게 발사합니다.', '화염구 +1발', '폭발 범위와 피해 증가', '화염구 +1발, 연사 강화', '적중 시 불꽃 파편 폭발']
        },
        frost: {
          id: 'frost', name: '빙결 수정창', icon: '❄️', maxLv: 5,
          syn: 'hourglass', synName: '마력의 모래시계', evoName: '영구동토 레이저', evoIcon: '🧊',
          desc: ['푸른 수정창으로 적을 관통합니다.', '수정창 +1발', '피해 및 관통 증가', '발사 속도 증가', '적을 느리게 만드는 빙결탄']
        },
        poison: {
          id: 'poison', name: '독성 포자', icon: '☠️', maxLv: 5,
          syn: 'chalice', synName: '자석 성배', evoName: '역병의 정원', evoIcon: '☣️',
          desc: ['독구름 장판을 생성해 지속 피해를 줍니다.', '독구름 +1개', '독 범위와 지속시간 증가', '독구름 +1개, 피해 증가', '초록 독성 폭발']
        },
        meteor: {
          id: 'meteor', name: '별똥별 폭격', icon: '☄️', maxLv: 5,
          syn: 'armor', synName: '강철 갑옷', evoName: '종말의 메테오', evoIcon: '💥',
          desc: ['무작위 적 주변에 운석을 떨어뜨립니다.', '운석 +1개', '폭발 범위 및 피해 증가', '운석 +1개, 쿨타임 감소', '거대한 운석 연쇄 폭발']
        }
      };

      const RELICS = {
        ruby: { id: 'ruby', name: '루비 반지', icon: '💍', maxLv: 5, desc: '모든 무기 공격력 +15% / Lv' },
        boots: { id: 'boots', name: '신속의 장화', icon: '🥾', maxLv: 5, desc: '이동 속도 +10% / Lv' },
        hourglass: { id: 'hourglass', name: '마력의 모래시계', icon: '⏳', maxLv: 5, desc: '공격 쿨타임 -8% / Lv' },
        armor: { id: 'armor', name: '강철 갑옷', icon: '🛡️', maxLv: 5, desc: '최대 체력 +25, 방어력 +1 / Lv' },
        chalice: { id: 'chalice', name: '자석 성배', icon: '🏆', maxLv: 5, desc: '경험치 자석 범위 +35% / Lv' },
        tome: { id: 'tome', name: '현자의 서', icon: '📜', maxLv: 5, desc: '경험치 획득 +14%, 범위 +10% / Lv' }
      };

      const SHRINE_UPGRADES = [
        { id: 'might', name: '파괴의 축복', desc: '공격력 +8%', max: 5, baseCost: 40 },
        { id: 'vital', name: '성혈의 축복', desc: '최대 체력 +15', max: 5, baseCost: 35 },
        { id: 'haste', name: '바람의 축복', desc: '이동속도 +6%', max: 5, baseCost: 35 },
        { id: 'greed', name: '황금의 축복', desc: '금화/경험치 +10%', max: 5, baseCost: 45 }
      ];

      const clamp = (v, a, b) => Math.max(a, Math.min(b, v));

      class SoundFX {
        constructor() { this.ctx = null; this.muted = false; }
        unlock() {
          if (this.ctx) { if (this.ctx.state === 'suspended') this.ctx.resume(); return; }
          const AC = window.AudioContext || window.webkitAudioContext;
          if (!AC) return;
          try {
            this.ctx = new AC();
            this.master = this.ctx.createGain();
            this.master.gain.value = this.muted ? 0 : 0.22;
            this.master.connect(this.ctx.destination);
          } catch {}
        }
        toggleMute() {
          this.muted = !this.muted;
          if (this.master && this.ctx) this.master.gain.setTargetAtTime(this.muted ? 0 : 0.22, this.ctx.currentTime, 0.03);
          return this.muted;
        }
        tone(freq, endFreq, dur, type = 'triangle', vol = 0.25) {
          if (!this.ctx || this.muted) return;
          const now = this.ctx.currentTime;
          const o = this.ctx.createOscillator(), g = this.ctx.createGain();
          o.type = type;
          o.frequency.setValueAtTime(freq, now);
          o.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + dur);
          g.gain.setValueAtTime(vol, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + dur);
          o.connect(g); g.connect(this.master);
          o.start(now); o.stop(now + dur + 0.01);
        }
        hit() { this.tone(180 + Math.random() * 60, 70, 0.06, 'square', 0.11); }
        gem() { this.tone(660 + Math.random() * 140, 990, 0.07, 'sine', 0.12); }
        slash() { this.tone(360, 120, 0.11, 'sawtooth', 0.13); }
        dash() { this.tone(280, 520, 0.14, 'triangle', 0.16); }
        hurt() { this.tone(130, 48, 0.18, 'sawtooth', 0.28); }
        lightning() { this.tone(920, 140, 0.18, 'sawtooth', 0.16); }
        levelUp() {
          [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
            setTimeout(() => this.tone(f, f * 1.02, 0.24, 'triangle', 0.2), i * 70);
          });
        }
        bossHorn() {
          this.tone(110, 98, 0.65, 'sawtooth', 0.3);
          setTimeout(() => this.tone(146.8, 130, 0.7, 'sawtooth', 0.28), 180);
        }
      }

      class CrimsonSanctum {
        constructor() {
          this.canvas = document.getElementById('game');
          this.ctx = this.canvas.getContext('2d');
          this.sfx = new SoundFX();

          let parsedShrine = { might: 0, vital: 0, haste: 0, greed: 0 };
          try {
            const raw = safeStorage.get('cs_shrine', '');
            if (raw) parsedShrine = Object.assign(parsedShrine, JSON.parse(raw));
          } catch {}

          this.meta = {
            gold: Number(safeStorage.get('cs_gold', '0')) || 0,
            bestTime: Number(safeStorage.get('cs_best', '0')) || 0,
            shrine: parsedShrine
          };
          this.selectedClassIdx = 0;
          this.state = 'title';
          this.keys = {};
          this.touchJoy = { active: false, id: null, sx: 0, sy: 0, cx: 0, cy: 0, dx: 0, dy: 0 };
          this.bgEmbers = Array.from({ length: 36 }, () => ({
            x: Math.random(), y: Math.random(), r: 1.5 + Math.random() * 2.5, s: 0.04 + Math.random() * 0.08
          }));

          this.resize();
          window.addEventListener('resize', () => this.resize());
          this._initTitleUI();
          this._bindInputs();

          this.lastTime = performance.now();
          requestAnimationFrame((t) => this._loop(t));
        }

        resize() {
          const dpr = Math.min(window.devicePixelRatio || 1, 2);
          this.w = Math.max(320, window.innerWidth);
          this.h = Math.max(240, window.innerHeight);
          this.canvas.width = Math.floor(this.w * dpr);
          this.canvas.height = Math.floor(this.h * dpr);
          this.ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        _saveMeta() {
          safeStorage.set('cs_gold', this.meta.gold);
          safeStorage.set('cs_best', this.meta.bestTime);
          safeStorage.set('cs_shrine', JSON.stringify(this.meta.shrine));
        }

        _initTitleUI() {
          const grid = document.getElementById('class-grid');
          grid.innerHTML = '';
          CLASSES.forEach((cls, idx) => {
            const card = document.createElement('button');
            card.type = 'button';
            card.className = 'card' + (idx === this.selectedClassIdx ? ' selected' : '');
            card.innerHTML = `
              <div class="card-top">
                <span class="card-name" style="color:${cls.color}">${cls.name}</span>
                <span class="card-badge">${cls.badge}</span>
              </div>
              <div class="card-text">${cls.desc.replace('\n', '<br>')}</div>
            `;
            card.addEventListener('click', () => {
              this.sfx.unlock();
              this.selectedClassIdx = idx;
              [...grid.children].forEach((c, i) => c.classList.toggle('selected', i === idx));
            });
            grid.appendChild(card);
          });
          this._renderShrineUI();
          this._refreshMetaLabels();

          document.getElementById('btn-start').addEventListener('click', () => {
            try { this.sfx.unlock(); this.startRun(); }
            catch (err) { alert('게임 시작 오류: ' + (err && err.message ? err.message : err)); }
          });
          document.getElementById('btn-pause').addEventListener('click', () => this.togglePause());
          document.getElementById('btn-mute').addEventListener('click', () => this.toggleMute());
          document.getElementById('btn-resume').addEventListener('click', () => this.togglePause());
          document.getElementById('btn-quit').addEventListener('click', () => this.backToTitle());
          document.getElementById('btn-go-title').addEventListener('click', () => this.backToTitle());
          document.getElementById('btn-go-retry').addEventListener('click', () => this.startRun());
          document.getElementById('btn-chest-ok').addEventListener('click', () => {
            document.getElementById('screen-chest').classList.add('hidden');
            this.state = 'playing';
            this.lastTime = performance.now();
          });
        }

        _renderShrineUI() {
          const grid = document.getElementById('shrine-grid');
          grid.innerHTML = '';
          SHRINE_UPGRADES.forEach(up => {
            const lv = this.meta.shrine[up.id] || 0;
            const maxed = lv >= up.max;
            const cost = up.baseCost * (lv + 1);
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'shrine-btn';
            btn.innerHTML = `
              <div>
                <div style="font-size:13px;font-weight:800;color:#fff;">${up.name} <span style="color:var(--gold)">Lv.${lv}/${up.max}</span></div>
                <div style="font-size:11px;color:#a8988a;">${up.desc}</div>
              </div>
              <div class="shrine-cost">${maxed ? 'MAX' : '🪙 ' + cost}</div>
            `;
            btn.addEventListener('click', () => {
              this.sfx.unlock();
              if (!maxed && this.meta.gold >= cost) {
                this.meta.gold -= cost;
                this.meta.shrine[up.id] = lv + 1;
                this._saveMeta();
                this.sfx.gem();
                this._renderShrineUI();
                this._refreshMetaLabels();
              }
            });
            grid.appendChild(btn);
          });
        }

        _refreshMetaLabels() {
          document.getElementById('meta-gold').textContent = `🪙 ${this.meta.gold.toLocaleString()}`;
          const m = String(Math.floor(this.meta.bestTime / 60)).padStart(2, '0');
          const s = String(Math.floor(this.meta.bestTime % 60)).padStart(2, '0');
          document.getElementById('meta-best').textContent = `최고 생존 시간: ${m}:${s}`;
        }

        _bindInputs() {
          window.addEventListener('keydown', (e) => {
            this.sfx.unlock();
            this.keys[e.code] = true;
            if (this.state === 'playing' && ['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code)) {
              e.preventDefault();
            }
            if (e.code === 'Space' && this.state === 'playing') this.triggerDash();
            if ((e.code === 'KeyP' || e.code === 'Escape') && (this.state === 'playing' || this.state === 'paused')) this.togglePause();
            if (e.code === 'KeyM') this.toggleMute();
            if (this.state === 'levelup' && ['Digit1','Digit2','Digit3'].includes(e.code)) {
              const idx = Number(e.code.slice(-1)) - 1;
              const btns = document.getElementById('levelup-cards').children;
              if (btns[idx]) btns[idx].click();
            }
          });
          window.addEventListener('keyup', (e) => { this.keys[e.code] = false; });
          window.addEventListener('blur', () => { this.keys = {}; });

          this.canvas.addEventListener('pointerdown', (e) => {
            this.sfx.unlock();
            if (this.state !== 'playing') return;
            if (!this.touchJoy.active && e.clientX < this.w * 0.72) {
              this.touchJoy = { active: true, id: e.pointerId, sx: e.clientX, sy: e.clientY, cx: e.clientX, cy: e.clientY, dx: 0, dy: 0 };
            }
          });
          window.addEventListener('pointermove', (e) => {
            if (!this.touchJoy.active || e.pointerId !== this.touchJoy.id) return;
            const vx = e.clientX - this.touchJoy.sx;
            const vy = e.clientY - this.touchJoy.sy;
            const dist = Math.hypot(vx, vy);
            const maxR = 54;
            if (dist > 4) {
              this.touchJoy.dx = vx / Math.max(dist, maxR);
              this.touchJoy.dy = vy / Math.max(dist, maxR);
              const clampD = Math.min(dist, maxR);
              this.touchJoy.cx = this.touchJoy.sx + (vx / dist) * clampD;
              this.touchJoy.cy = this.touchJoy.sy + (vy / dist) * clampD;
            } else {
              this.touchJoy.dx = 0; this.touchJoy.dy = 0;
              this.touchJoy.cx = this.touchJoy.sx; this.touchJoy.cy = this.touchJoy.sy;
            }
          });
          const endTouch = (e) => {
            if (this.touchJoy.active && e.pointerId === this.touchJoy.id) {
              this.touchJoy.active = false; this.touchJoy.dx = 0; this.touchJoy.dy = 0;
            }
          };
          window.addEventListener('pointerup', endTouch);
          window.addEventListener('pointercancel', endTouch);

          document.getElementById('touch-dash-btn').addEventListener('pointerdown', (e) => {
            e.preventDefault(); e.stopPropagation();
            this.sfx.unlock();
            if (this.state === 'playing') this.triggerDash();
          });
        }

        toggleMute() {
          const m = this.sfx.toggleMute();
          document.getElementById('btn-mute').textContent = m ? '🔇 [M]' : '🔊 [M]';
        }

        togglePause() {
          if (this.state === 'playing') {
            this.state = 'paused';
            this.keys = {};
            document.getElementById('screen-pause').classList.remove('hidden');
          } else if (this.state === 'paused') {
            this.state = 'playing';
            this.lastTime = performance.now();
            document.getElementById('screen-pause').classList.add('hidden');
          }
        }

        backToTitle() {
          this.state = 'title';
          this.player = null;
          this.keys = {};
          document.getElementById('hud').classList.remove('active');
          document.getElementById('screen-pause').classList.add('hidden');
          document.getElementById('screen-gameover').classList.add('hidden');
          document.getElementById('screen-levelup').classList.add('hidden');
          document.getElementById('screen-chest').classList.add('hidden');
          document.getElementById('screen-title').classList.remove('hidden');
          this._renderShrineUI();
          this._refreshMetaLabels();
        }

        showBanner(txt) {
          const el = document.getElementById('banner');
          el.textContent = txt;
          el.classList.add('show');
          clearTimeout(this._bannerT);
          this._bannerT = setTimeout(() => el.classList.remove('show'), 2100);
        }

        startRun() {
          window.focus();
          const cls = CLASSES[this.selectedClassIdx];
          const sh = this.meta.shrine;
          const maxHp = cls.hp + (sh.vital || 0) * 15;

          this.player = {
            cls, x: 0, y: 0, facingX: 1, facingY: 0,
            hp: maxHp, maxHp,
            baseSpeed: cls.speed * (1 + (sh.haste || 0) * 0.06),
            baseMight: cls.might * (1 + (sh.might || 0) * 0.08),
            armor: cls.armor, baseCd: cls.cd, crit: cls.crit,
            greedMult: 1 + (sh.greed || 0) * 0.10,
            level: 1, xp: 0, nextXp: 12,
            invuln: 0, dashCd: 0, dashMaxCd: 2.2, dashActive: 0, dashDx: 1, dashDy: 0,
            walkPhase: 0, weapons: {}, relics: {}, afterimages: []
          };
          this.player.weapons[cls.weapon] = { lv: 1, evolved: false, timer: 0.1 };

          this.time = 0;
          this.screenFlash = 0; this.levelBurst = 0;
          this.kills = 0;
          this.runGold = 0;
          this.spawnTimer = 0.25;
          this.bossIndex = 0;
          this.nextBossTime = 60;
          this.camShake = 0;

          this.enemies = [];
          this.projectiles = [];
          this.slashes = [];
          this.pools = [];
          this.bolts = [];
          this.pickups = [];
          this.particles = [];
          this.dmgNums = [];
          this.props = [];

          for (let i = 0; i < 24; i++) {
            const ang = Math.random() * Math.PI * 2;
            const dist = 240 + Math.random() * 900;
            this._spawnProp(Math.cos(ang) * dist, Math.sin(ang) * dist);
          }

          for (let i = 0; i < 4; i++) this._spawnEnemy(0);

          document.getElementById('screen-title').classList.add('hidden');
          document.getElementById('screen-gameover').classList.add('hidden');
          document.getElementById('hud').classList.add('active');
          this.state = 'playing';
          this.lastTime = performance.now();
          this._refreshSlotsHUD();
          this.showBanner(`블러드문 성소 — ${cls.name} 출정!`);
        }

        _spawnProp(x, y) {
          this.props.push({ x, y, hp: 18, kind: Math.random() < 0.72 ? 'torch' : 'urn' });
        }

        triggerDash() {
          const p = this.player;
          if (p.dashCd > 0 || p.dashActive > 0) return;
          p.dashCd = p.dashMaxCd;
          p.dashActive = 0.22;
          p.invuln = Math.max(p.invuln, 0.26);
          p.dashDx = p.facingX;
          p.dashDy = p.facingY;
          this.sfx.dash();
        }

        _getStats() {
          const p = this.player, r = p.relics;
          return {
            might: p.baseMight * (1 + (r.ruby || 0) * 0.15),
            speed: p.baseSpeed * (1 + (r.boots || 0) * 0.10),
            cdMult: p.baseCd * Math.pow(0.92, r.hourglass || 0),
            area: 1 + (r.tome || 0) * 0.10,
            pickupR: 72 * (1 + (r.chalice || 0) * 0.35),
            xpMult: p.greedMult * (1 + (r.tome || 0) * 0.14),
            armor: p.armor + (r.armor || 0)
          };
        }

        _updateWeapons(dt, stats) {
          const p = this.player;
          for (const [id, st] of Object.entries(p.weapons)) {
            if (id === 'book') continue;
            st.timer -= dt;
            if (st.timer <= 0) this._fireWeapon(id, st, stats);
          }
          if (p.weapons.book) {
            const st = p.weapons.book;
            const count = st.evolved ? 6 : Math.min(5, st.lv + 1);
            const radius = (st.evolved ? 112 : 76 + st.lv * 7) * stats.area;
            const rotSpeed = st.evolved ? 4.8 : 2.9 + st.lv * 0.3;
            const baseAng = this.time * rotSpeed;
            for (let i = 0; i < count; i++) {
              const a = baseAng + (i * Math.PI * 2) / count;
              const bx = p.x + Math.cos(a) * radius, by = p.y + Math.sin(a) * radius;
              for (const e of this.enemies) {
                if (e.bookCd > 0) continue;
                if (Math.hypot(e.x - bx, e.y - by) < e.r + 18) {
                  e.bookCd = st.evolved ? 0.22 : 0.35;
                  this._damageEnemy(e, (st.evolved ? 38 : 14 + st.lv * 6) * stats.might, Math.cos(a) * 140, Math.sin(a) * 140);
                }
              }
            }
          }
        }

        _fireWeapon(id, st, stats) {
          const p = this.player, lv = st.lv, evo = st.evolved;

          if (id === 'sword') {
            st.timer = (evo ? 0.62 : Math.max(0.72, 1.18 - lv * 0.09)) * stats.cdMult;
            const range = (evo ? 165 : 95 + lv * 12) * stats.area;
            const dmg = (evo ? 85 : 24 + lv * 10) * stats.might;
            const baseAng = Math.atan2(p.facingY, p.facingX);
            const dirs = evo || lv >= 2 ? [baseAng, baseAng + Math.PI] : [baseAng];
            this.sfx.slash();
            for (const ang of dirs) {
              this.slashes.push({ x: p.x, y: p.y, ang, range, life: 0.22, maxLife: 0.22, color: evo ? '#ffd95e' : '#ffe38f', evo });
              for (const e of this.enemies) {
                const dx = e.x - p.x, dy = e.y - p.y;
                if (Math.hypot(dx, dy) <= range + e.r) {
                  let diff = Math.atan2(dy, dx) - ang;
                  while (diff > Math.PI) diff -= Math.PI * 2;
                  while (diff < -Math.PI) diff += Math.PI * 2;
                  if (Math.abs(diff) < 1.05) this._damageEnemy(e, dmg, Math.cos(ang) * 210, Math.sin(ang) * 210);
                }
              }
              this._hitPropsInArc(p.x, p.y, range);
            }
          } else if (id === 'bolt') {
            st.timer = (evo ? 0.45 : Math.max(0.58, 1.05 - lv * 0.09)) * stats.cdMult;
            const count = evo ? 5 : 1 + Math.floor(lv / 2) + (lv >= 4 ? 1 : 0);
            const dmg = (evo ? 52 : 18 + lv * 7) * stats.might;
            const pierce = evo ? 4 : (lv >= 3 ? 2 : 1);
            const sorted = this._nearestEnemies(p.x, p.y, count);
            for (let i = 0; i < count; i++) {
              const target = sorted[i % Math.max(1, sorted.length)];
              const ang = target ? Math.atan2(target.y - p.y, target.x - p.x) : Math.atan2(p.facingY, p.facingX) + (i - 0.5) * 0.25;
              const spd = evo ? 460 : 350;
              this.projectiles.push({
                kind: 'bolt', x: p.x, y: p.y, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd,
                r: evo ? 10 : 7, dmg, pierce, hitSet: new Set(), life: 1.5, color: evo ? '#ff3b78' : '#ff4d6d',
                homing: true, explode: evo || lv >= 5
              });
            }
          } else if (id === 'crossbow') {
            st.timer = (evo ? 0.34 : Math.max(0.5, 0.92 - lv * 0.08)) * stats.cdMult;
            const count = evo ? 5 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1);
            const dmg = (evo ? 44 : 16 + lv * 6) * stats.might;
            const baseAng = Math.atan2(p.facingY, p.facingX);
            for (let i = 0; i < count; i++) {
              const ang = baseAng + (i - (count - 1) / 2) * 0.14;
              const spd = evo ? 620 : 500;
              this.projectiles.push({
                kind: 'arrow', x: p.x, y: p.y, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd,
                r: 6, dmg, pierce: evo ? 5 : 2 + Math.floor(lv / 2), hitSet: new Set(), life: 1.2,
                color: evo ? '#80f5ff' : '#d6f7ff', ang
              });
            }
          } else if (id === 'water') {
            st.timer = (evo ? 1.5 : 2.3 - lv * 0.14) * stats.cdMult;
            const count = evo ? 4 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1);
            const radius = (evo ? 84 : 48 + lv * 7) * stats.area;
            const dmg = (evo ? 26 : 9 + lv * 4) * stats.might;
            for (let i = 0; i < count; i++) {
              const e = this.enemies.length ? this.enemies[Math.floor(Math.random() * this.enemies.length)] : null;
              const tx = e ? e.x + (Math.random() - 0.5) * 60 : p.x + (Math.random() - 0.5) * 220;
              const ty = e ? e.y + (Math.random() - 0.5) * 60 : p.y + (Math.random() - 0.5) * 220;
              this.pools.push({ x: tx, y: ty, r: radius, dmg, life: evo ? 3.8 : 2.4 + lv * 0.25, tick: 0, evo });
            }
          } else if (id === 'axe') {
            st.timer = (evo ? 1.1 : 1.75 - lv * 0.1) * stats.cdMult;
            const count = evo ? 4 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1);
            const dmg = (evo ? 92 : 30 + lv * 13) * stats.might;
            for (let i = 0; i < count; i++) {
              this.projectiles.push({
                kind: 'axe', x: p.x, y: p.y, vx: (Math.random() - 0.5) * 190 + p.facingX * 90, vy: -260 - Math.random() * 80,
                grav: 440, r: evo ? 22 : 14 + lv * 1.5, dmg, pierce: evo ? 99 : 4 + lv,
                hitSet: new Set(), life: 2.2, rot: 0, color: evo ? '#ff4262' : '#d2dce6', evo
              });
            }
          } else if (id === 'lightning') {
            st.timer = (evo ? 0.9 : 1.65 - lv * 0.12) * stats.cdMult;
            const count = evo ? 5 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1);
            const dmg = (evo ? 96 : 32 + lv * 12) * stats.might;
            const rad = (evo ? 85 : 52 + lv * 5) * stats.area;
            if (this.enemies.length) this.sfx.lightning();
            for (let i = 0; i < count; i++) {
              const visible = this.enemies.filter(e => Math.abs(e.x - p.x) < this.w * 0.55 && Math.abs(e.y - p.y) < this.h * 0.55);
              const target = visible.length ? visible[Math.floor(Math.random() * visible.length)] : null;
              if (!target) continue;
              this.bolts.push({ x: target.x, y: target.y, r: rad, life: 0.22, evo });
              for (const e of this.enemies) {
                if (Math.hypot(e.x - target.x, e.y - target.y) <= rad + e.r) this._damageEnemy(e, dmg, 0, 0);
              }
            }
          } else if (id === 'flame') {
            st.timer = (evo ? 0.52 : Math.max(0.72, 1.35 - lv * 0.12)) * stats.cdMult;
            const count = evo ? 5 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1);
            const targets = this._nearestEnemies(p.x, p.y, count);
            for (let i = 0; i < count; i++) {
              const t = targets[i % Math.max(1, targets.length)];
              const a = t ? Math.atan2(t.y-p.y,t.x-p.x) : Math.atan2(p.facingY,p.facingX);
              const spd = 300;
              this.projectiles.push({kind:'flame',x:p.x,y:p.y,vx:Math.cos(a)*spd,vy:Math.sin(a)*spd,r:evo?13:9,dmg:(evo?68:22+lv*9)*stats.might,pierce:evo?4:1+Math.floor(lv/3),hitSet:new Set(),life:1.8,color:'#ff8a32',explode:true});
            }
          } else if (id === 'frost') {
            st.timer = (evo ? 0.58 : Math.max(0.78,1.42-lv*0.12))*stats.cdMult;
            const count = evo ? 5 : (lv >= 4 ? 3 : lv >= 2 ? 2 : 1), targets=this._nearestEnemies(p.x,p.y,count);
            for(let i=0;i<count;i++) {
              const t=targets[i%Math.max(1,targets.length)], a=t?Math.atan2(t.y-p.y,t.x-p.x):Math.atan2(p.facingY,p.facingX);
              this.projectiles.push({kind:'frost',x:p.x,y:p.y,vx:Math.cos(a)*430,vy:Math.sin(a)*430,r:8,dmg:(evo?55:18+lv*8)*stats.might,pierce:evo?7:2+Math.floor(lv/2),hitSet:new Set(),life:1.6,color:'#8beaff',slow:true});
            }
          } else if (id === 'poison') {
            st.timer = (evo ? 1.05 : Math.max(1.45,2.35-lv*0.16))*stats.cdMult;
            const count=evo?4:(lv>=4?3:lv>=2?2:1), radius=(evo?110:58+lv*9)*stats.area;
            for(let i=0;i<count;i++){
              const t=this.enemies.length?this.enemies[Math.floor(Math.random()*this.enemies.length)]:null;
              this.pools.push({x:t?t.x:p.x+(Math.random()-.5)*260,y:t?t.y:p.y+(Math.random()-.5)*260,r:radius,dmg:(evo?24:8+lv*4)*stats.might,life:evo?5:3+lv*.35,tick:0,evo,poison:true});
            }
          } else if (id === 'meteor') {
            st.timer = (evo ? 1.05 : Math.max(1.45,2.25-lv*.13))*stats.cdMult;
            const count=evo?5:(lv>=4?3:lv>=2?2:1), rad=(evo?105:58+lv*8)*stats.area;
            for(let i=0;i<count;i++){
              const t=this.enemies.length?this.enemies[Math.floor(Math.random()*this.enemies.length)]:null;
              if(!t)continue;
              this.bolts.push({x:t.x,y:t.y,r:rad,life:.34,evo:true,meteor:true});
              for(const e of this.enemies)if(Math.hypot(e.x-t.x,e.y-t.y)<=rad+e.r)this._damageEnemy(e,(evo?115:38+lv*13)*stats.might,0,0);
              this._spawnParticles(t.x,t.y,'#ff9b42',18);
              this.camShake=Math.max(this.camShake,evo?15:8);
            }
          }
        }

        _nearestEnemies(x, y, limit) {
          return this.enemies.map(e => ({ e, d: (e.x - x) ** 2 + (e.y - y) ** 2 })).sort((a, b) => a.d - b.d).slice(0, limit).map(o => o.e);
        }

        _hitPropsInArc(x, y, range) {
          for (let i = this.props.length - 1; i >= 0; i--) {
            const pr = this.props[i];
            if (Math.hypot(pr.x - x, pr.y - y) < range + 20) {
              pr.hp -= 20;
              if (pr.hp <= 0) this._breakProp(i);
            }
          }
        }

        _breakProp(idx) {
          const pr = this.props[idx];
          this.props.splice(idx, 1);
          this._spawnParticles(pr.x, pr.y, '#ffaa44', 8);
          const roll = Math.random();
          if (roll < 0.26) this.pickups.push({ kind: 'meat', x: pr.x, y: pr.y, val: 30 });
          else if (roll < 0.36) this.pickups.push({ kind: 'magnet', x: pr.x, y: pr.y, val: 1 });
          else if (roll < 0.43) this.pickups.push({ kind: 'bomb', x: pr.x, y: pr.y, val: 1 });
          else this.pickups.push({ kind: 'gold', x: pr.x, y: pr.y, val: 8 + Math.floor(Math.random() * 10) });
        }

        _spawnWave(dt) {
          const mins = this.time / 60;
          if (this.time >= this.nextBossTime) { this.nextBossTime += 60; this._spawnBoss(); }
          this.spawnTimer -= dt;
          if (this.spawnTimer <= 0 && this.enemies.length < 240) {
            this.spawnTimer = clamp(0.85 - mins * 0.11, 0.14, 0.85);
            const batch = 1 + Math.floor(mins * 0.9);
            for (let i = 0; i < batch; i++) {
              if (this.enemies.length >= 240) break;
              this._spawnEnemy(mins);
            }
          }
        }

        _spawnEnemy(mins) {
          const ang = Math.random() * Math.PI * 2;
          const rad = Math.max(this.w, this.h) * 0.56 + 35;
          const x = this.player.x + Math.cos(ang) * rad;
          const y = this.player.y + Math.sin(ang) * rad;

          let kind = 'skeleton';
          const r = Math.random();
          if (mins < 0.7) kind = r < 0.6 ? 'skeleton' : 'bat';
          else if (mins < 1.8) kind = r < 0.35 ? 'skeleton' : r < 0.65 ? 'bat' : 'ghoul';
          else if (mins < 3.2) kind = r < 0.22 ? 'ghoul' : r < 0.45 ? 'bat' : r < 0.68 ? 'knight' : r < 0.82 ? 'necro' : 'slime';
          else kind = r < 0.18 ? 'knight' : r < 0.36 ? 'necro' : r < 0.56 ? 'werewolf' : r < 0.70 ? 'slime' : r < 0.78 ? 'imp' : r < 0.90 ? 'spider' : 'golem';

          const hpScale = 1 + mins * 0.65 + (mins > 3 ? (mins - 3) * 0.5 : 0);
          const defs = {
            bat:      { r: 12, hp: 14,  spd: 122, dmg: 8,  xp: 2,  col: '#963858' },
            skeleton: { r: 14, hp: 26,  spd: 82,  dmg: 11, xp: 3,  col: '#d9d0c1' },
            ghoul:    { r: 15, hp: 42,  spd: 94,  dmg: 14, xp: 4,  col: '#679468' },
            knight:   { r: 18, hp: 85,  spd: 72,  dmg: 19, xp: 8,  col: '#4f556e' },
            necro:    { r: 16, hp: 55,  spd: 68,  dmg: 14, xp: 9,  col: '#8a3ec9' },
            werewolf: { r: 18, hp: 105, spd: 136, dmg: 22, xp: 11, col: '#804538' },
            slime:    { r: 17, hp: 62,  spd: 58,  dmg: 16, xp: 6,  col: '#55d66b' },
            imp:      { r: 14, hp: 48,  spd: 112, dmg: 17, xp: 7,  col: '#e45a36' },
            golem:    { r: 23, hp: 190, spd: 43,  dmg: 28, xp: 15, col: '#8a8793' },
            spider:   { r: 13, hp: 38,  spd: 148, dmg: 13, xp: 5,  col: '#b58a48' }
          };
          const d = defs[kind];
          this.enemies.push({
            kind, x, y, r: d.r, hp: d.hp * hpScale, maxHp: d.hp * hpScale,
            spd: d.spd, dmg: d.dmg, xp: d.xp, col: d.col,
            flash: 0, kx: 0, ky: 0, bookCd: 0, shootCd: 2 + Math.random() * 2, seed: Math.random() * 10
          });
        }

        _spawnBoss() {
          const names = ['가고일 군주 바알', '네크로맨서 리치 말코르', '블러드 뱀파이어 로드'];
          const name = names[this.bossIndex % names.length];
          this.bossIndex++;
          const ang = Math.random() * Math.PI * 2;
          const rad = Math.max(this.w, this.h) * 0.52;
          const hp = 680 * (1 + (this.bossIndex - 1) * 0.95);
          this.enemies.push({
            kind: 'boss', name, x: this.player.x + Math.cos(ang) * rad, y: this.player.y + Math.sin(ang) * rad,
            r: 34, hp, maxHp: hp, spd: 96 + this.bossIndex * 6, dmg: 28, xp: 40,
            col: '#d12645', flash: 0, kx: 0, ky: 0, bookCd: 0, shootCd: 2.2, seed: 0
          });
          this.sfx.bossHorn();
          this.showBanner(`⚠️ 보스 출현: ${name}!`);
        }

        _damageEnemy(e, rawDmg, knockX, knockY) {
          const isCrit = Math.random() < this.player.crit;
          const dmg = Math.max(1, Math.round(rawDmg * 0.78 * (isCrit ? 1.65 : 1)));
          e.hp -= dmg;
          e.flash = 0.16;
          this.camShake = Math.max(this.camShake, isCrit ? 7 : 2.5);
          if (isCrit) this._spawnParticles(e.x,e.y,'#ffe16b',7);
          const kFactor = e.kind === 'boss' ? 0.12 : 1.0;
          e.kx += knockX * kFactor; e.ky += knockY * kFactor;
          this.sfx.hit();

          if (this.dmgNums.length < 65) {
            this.dmgNums.push({ x: e.x + (Math.random() - 0.5) * 16, y: e.y - e.r, val: dmg, crit: isCrit, life: 0.55 });
          }

          if (e.hp <= 0) {
            this.kills++;
            this._spawnParticles(e.x, e.y, e.kind === 'boss' ? '#ffd95e' : e.col, e.kind === 'boss' ? 42 : 15);
            this._spawnParticles(e.x, e.y, '#ffffff', e.kind === 'boss' ? 18 : 5);
            this.camShake = Math.max(this.camShake, e.kind === 'boss' ? 24 : 9);
            if (e.kind === 'boss') {
              this.pickups.push({ kind: 'chest', x: e.x, y: e.y, val: 1 });
              this.showBanner('보스 토벌! 황금 보물상자 드랍!');
            } else {
              const gemKind = e.xp >= 8 ? 'gem_red' : e.xp >= 4 ? 'gem_green' : 'gem_blue';
              this.pickups.push({ kind: gemKind, x: e.x, y: e.y, val: e.xp });
              if (Math.random() < 0.04) this.pickups.push({ kind: 'gold', x: e.x + 8, y: e.y, val: 5 });
            }
          }
        }

        _spawnParticles(x, y, col, count) {
          for (let i = 0; i < count; i++) {
            if (this.particles.length >= 240) break;
            const a = Math.random() * Math.PI * 2, s = 40 + Math.random() * 140;
            this.particles.push({ x: Math.round(x/4)*4, y: Math.round(y/4)*4, vx: Math.cos(a) * s, vy: Math.sin(a) * s, r: 3 + Math.floor(Math.random() * 3), col, life: 0.35 + Math.random() * 0.25, maxLife: 0.6, pixel: true });
          }
        }

        _gainXp(amt) {
          const p = this.player, stats = this._getStats();
          p.xp += amt * stats.xpMult;
          if (p.xp >= p.nextXp) {
            p.xp -= p.nextXp; p.level++;
            p.nextXp = Math.round(12 + p.level * 9 + Math.pow(p.level, 1.38) * 3);
            this.sfx.levelUp();
            this.screenFlash = 0.85; this.levelBurst = 1.2; this.camShake = 13;
            this._spawnParticles(p.x,p.y,'#ffd95e',42); this._spawnParticles(p.x,p.y,'#ffffff',20);
            this.showBanner(`✦ LEVEL UP! LV.${p.level} ✦`);
            this._openLevelUp();
          }
        }

        _buildUpgradePool() {
          const p = this.player, wCount = Object.keys(p.weapons).length, rCount = Object.keys(p.relics).length, pool = [];
          for (const [wid, st] of Object.entries(p.weapons)) {
            const def = WEAPONS[wid];
            if (!st.evolved && st.lv >= def.maxLv && (p.relics[def.syn] || 0) >= 1) pool.push({ type: 'evo', id: wid, weight: 99 });
          }
          for (const def of Object.values(WEAPONS)) {
            const st = p.weapons[def.id];
            if (st) { if (st.lv < def.maxLv) pool.push({ type: 'weapon', id: def.id, nextLv: st.lv + 1, weight: 2 }); }
            else if (wCount < 6) pool.push({ type: 'weapon', id: def.id, nextLv: 1, weight: 1 });
          }
          for (const def of Object.values(RELICS)) {
            const lv = p.relics[def.id] || 0;
            if (lv > 0) { if (lv < def.maxLv) pool.push({ type: 'relic', id: def.id, nextLv: lv + 1, weight: 2 }); }
            else if (rCount < 6) pool.push({ type: 'relic', id: def.id, nextLv: 1, weight: 1 });
          }
          return pool;
        }

        _applyUpgradeChoice(opt) {
          const p = this.player;
          if (opt.type === 'evo') {
            p.weapons[opt.id].evolved = true;
            this.showBanner(`🔥 신화 각성: ${WEAPONS[opt.id].evoName}!`);
          } else if (opt.type === 'weapon') {
            if (!p.weapons[opt.id]) p.weapons[opt.id] = { lv: 1, evolved: false, timer: 0.1 };
            else p.weapons[opt.id].lv++;
          } else if (opt.type === 'relic') {
            p.relics[opt.id] = (p.relics[opt.id] || 0) + 1;
            if (opt.id === 'armor') { p.maxHp += 25; p.hp = Math.min(p.maxHp, p.hp + 25); }
          } else if (opt.type === 'heal') p.hp = Math.min(p.maxHp, p.hp + 35);
          else if (opt.type === 'gold') this.runGold += 25;
          this._refreshSlotsHUD();
        }

        _openLevelUp() {
          this.state = 'levelup'; this.keys = {};
          const pool = this._buildUpgradePool();
          for (let i = pool.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [pool[i], pool[j]] = [pool[j], pool[i]];
          }
          pool.sort((a, b) => (b.weight || 1) - (a.weight || 1));
          const choices = pool.slice(0, 3);
          while (choices.length < 3) choices.push(choices.length % 2 === 0 ? { type: 'heal' } : { type: 'gold' });

          const wrap = document.getElementById('levelup-cards');
          wrap.innerHTML = '';
          choices.forEach((opt, idx) => {
            const card = document.createElement('button');
            card.type = 'button';
            card.className = 'lv-card' + (opt.type === 'evo' ? ' evo' : '');

            if (opt.type === 'evo') {
              const def = WEAPONS[opt.id];
              card.innerHTML = `<span class="lv-key">${idx + 1}</span><div class="lv-tag evo">★ 신화 각성 (EVOLUTION)</div><div class="card-name" style="margin-bottom:6px;">${def.evoIcon} ${def.evoName}</div><div class="card-text">${def.name} + ${def.synName} 공명이 완성되어 압도적인 각성 무기로 진화합니다!</div>`;
            } else if (opt.type === 'weapon') {
              const def = WEAPONS[opt.id];
              card.innerHTML = `<span class="lv-key">${idx + 1}</span><div class="lv-tag">${opt.nextLv === 1 ? 'NEW 무기' : '무기 강화 Lv.' + opt.nextLv}</div><div class="card-name" style="margin-bottom:6px;">${def.icon} ${def.name}</div><div class="card-text">${def.desc[opt.nextLv - 1]}</div><div class="lv-syn">각성 조합: ${def.synName}</div>`;
            } else if (opt.type === 'relic') {
              const def = RELICS[opt.id];
              card.innerHTML = `<span class="lv-key">${idx + 1}</span><div class="lv-tag" style="color:var(--cyan);">${opt.nextLv === 1 ? 'NEW 유물' : '유물 강화 Lv.' + opt.nextLv}</div><div class="card-name" style="margin-bottom:6px;">${def.icon} ${def.name}</div><div class="card-text">${def.desc}</div>`;
            } else if (opt.type === 'heal') {
              card.innerHTML = `<span class="lv-key">${idx + 1}</span><div class="lv-tag">긴급 보급</div><div class="card-name" style="margin-bottom:6px;">🍖 구운 성찬 고기</div><div class="card-text">즉시 체력을 35 회복합니다.</div>`;
            } else {
              card.innerHTML = `<span class="lv-key">${idx + 1}</span><div class="lv-tag">보상</div><div class="card-name" style="margin-bottom:6px;">🪙 고대 금화 주머니</div><div class="card-text">성소 영구 강화에 쓰이는 금화 25개를 획득합니다.</div>`;
            }

            card.addEventListener('click', () => {
              this._applyUpgradeChoice(opt);
              document.getElementById('screen-levelup').classList.add('hidden');
              this.state = 'playing';
              this.lastTime = performance.now();
            });
            wrap.appendChild(card);
          });
          document.getElementById('screen-levelup').classList.remove('hidden');
        }

        _openChest() {
          this.state = 'chest'; this.keys = {}; this.sfx.levelUp();
          const pool = this._buildUpgradePool(), rewards = [];
          const count = Math.random() < 0.35 ? 2 : 1;
          for (let i = 0; i < count; i++) {
            const evo = pool.find(x => x.type === 'evo');
            const pick = evo || pool[Math.floor(Math.random() * pool.length)];
            if (pick) { this._applyUpgradeChoice(pick); rewards.push(pick); }
          }
          const goldBonus = 30 + Math.floor(Math.random() * 25);
          this.runGold += goldBonus;
          const box = document.getElementById('chest-items'); box.innerHTML = '';
          rewards.forEach(r => {
            const d = document.createElement('div'); d.className = 'card';
            if (r.type === 'evo') d.innerHTML = `<b style="color:var(--crimson-bright)">★ 신화 각성! ${WEAPONS[r.id].evoIcon} ${WEAPONS[r.id].evoName}</b>`;
            else if (r.type === 'weapon') d.innerHTML = `<b>${WEAPONS[r.id].icon} ${WEAPONS[r.id].name} Lv.${r.nextLv}</b>`;
            else if (r.type === 'relic') d.innerHTML = `<b>${RELICS[r.id].icon} ${RELICS[r.id].name} Lv.${r.nextLv}</b>`;
            box.appendChild(d);
          });
          const gDiv = document.createElement('div'); gDiv.className = 'card';
          gDiv.innerHTML = `<b style="color:var(--gold)">🪙 보너스 금화 +${goldBonus}</b>`;
          box.appendChild(gDiv);
          document.getElementById('screen-chest').classList.remove('hidden');
        }

        _refreshSlotsHUD() {
          const wWrap = document.getElementById('slots-weapons'), rWrap = document.getElementById('slots-relics');
          wWrap.innerHTML = ''; rWrap.innerHTML = '';
          const wEntries = Object.entries(this.player.weapons);
          for (let i = 0; i < 6; i++) {
            const box = document.createElement('div');
            if (wEntries[i]) {
              const [id, st] = wEntries[i], def = WEAPONS[id];
              box.className = 'slot-box' + (st.evolved ? ' evolved' : '');
              box.innerHTML = `${st.evolved ? def.evoIcon : def.icon}<span class="slot-lv">${st.evolved ? '★' : st.lv}</span>`;
            } else box.className = 'slot-box';
            wWrap.appendChild(box);
          }
          const rEntries = Object.entries(this.player.relics);
          for (let i = 0; i < 6; i++) {
            const box = document.createElement('div');
            if (rEntries[i]) {
              const [id, lv] = rEntries[i];
              box.className = 'slot-box';
              box.innerHTML = `${RELICS[id].icon}<span class="slot-lv">${lv}</span>`;
            } else box.className = 'slot-box';
            rWrap.appendChild(box);
          }
        }

        _endRun() {
          this.state = 'gameover'; this.keys = {};
          this.meta.gold += this.runGold;
          if (this.time > this.meta.bestTime) this.meta.bestTime = this.time;
          this._saveMeta();
          const m = String(Math.floor(this.time / 60)).padStart(2, '0');
          const s = String(Math.floor(this.time % 60)).padStart(2, '0');
          document.getElementById('go-stats').innerHTML = `
            <div class="card"><div class="card-text">생존 시간</div><div class="card-name" style="color:var(--gold)">${m}:${s}</div></div>
            <div class="card"><div class="card-text">처치한 적</div><div class="card-name">💀 ${this.kills.toLocaleString()}</div></div>
            <div class="card"><div class="card-text">도달 레벨</div><div class="card-name">LV. ${this.player.level}</div></div>
            <div class="card"><div class="card-text">획득 금화</div><div class="card-name" style="color:var(--gold)">🪙 +${this.runGold}</div></div>
          `;
          document.getElementById('screen-gameover').classList.remove('hidden');
        }

        _update(dt) {
          this.time += dt;
          const p = this.player, stats = this._getStats();
          if (p.invuln > 0) p.invuln -= dt;
          if (p.dashCd > 0) p.dashCd = Math.max(0, p.dashCd - dt);
          if (this.camShake > 0) this.camShake = Math.max(0, this.camShake - dt * 20);
          if (this.screenFlash > 0) this.screenFlash = Math.max(0,this.screenFlash-dt*2.8);
          if (this.levelBurst > 0) this.levelBurst = Math.max(0,this.levelBurst-dt);

          let mx = ((this.keys.KeyD || this.keys.ArrowRight) ? 1 : 0) - ((this.keys.KeyA || this.keys.ArrowLeft) ? 1 : 0);
          let my = ((this.keys.KeyS || this.keys.ArrowDown) ? 1 : 0) - ((this.keys.KeyW || this.keys.ArrowUp) ? 1 : 0);
          if (this.touchJoy.active && (Math.abs(this.touchJoy.dx) > 0.08 || Math.abs(this.touchJoy.dy) > 0.08)) {
            mx = this.touchJoy.dx; my = this.touchJoy.dy;
          }
          const mag = Math.hypot(mx, my);
          if (mag > 0.01) {
            mx /= Math.max(1, mag); my /= Math.max(1, mag);
            const norm = Math.hypot(mx, my);
            p.facingX = mx / norm; p.facingY = my / norm; p.walkPhase += dt * 13;
          }

          if (p.dashActive > 0) {
            p.dashActive -= dt;
            p.x += p.dashDx * stats.speed * 2.9 * dt;
            p.y += p.dashDy * stats.speed * 2.9 * dt;
            p.afterimages.push({ x: p.x, y: p.y, life: 0.18 });
          } else {
            p.x += mx * stats.speed * dt;
            p.y += my * stats.speed * dt;
          }

          for (let i = p.afterimages.length - 1; i >= 0; i--) {
            p.afterimages[i].life -= dt;
            if (p.afterimages[i].life <= 0) p.afterimages.splice(i, 1);
          }

          for (let i = this.props.length - 1; i >= 0; i--) {
            if (Math.hypot(this.props[i].x - p.x, this.props[i].y - p.y) > 1300) this.props.splice(i, 1);
          }
          while (this.props.length < 22) {
            const ang = Math.random() * Math.PI * 2, d = 480 + Math.random() * 680;
            this._spawnProp(p.x + Math.cos(ang) * d, p.y + Math.sin(ang) * d);
          }

          this._spawnWave(dt);
          this._updateWeapons(dt, stats);

          for (let i = this.projectiles.length - 1; i >= 0; i--) {
            const pr = this.projectiles[i];
            pr.life -= dt;
            if (pr.life <= 0) { this.projectiles.splice(i, 1); continue; }

            if (pr.homing && this.enemies.length) {
              let best = null, bd = 280 * 280;
              for (const e of this.enemies) {
                if (pr.hitSet.has(e)) continue;
                const d2 = (e.x - pr.x) ** 2 + (e.y - pr.y) ** 2;
                if (d2 < bd) { bd = d2; best = e; }
              }
              if (best) {
                const ta = Math.atan2(best.y - pr.y, best.x - pr.x), ca = Math.atan2(pr.vy, pr.vx), spd = Math.hypot(pr.vx, pr.vy);
                let diff = ta - ca;
                while (diff > Math.PI) diff -= Math.PI * 2;
                while (diff < -Math.PI) diff += Math.PI * 2;
                const na = ca + clamp(diff, -5.5 * dt, 5.5 * dt);
                pr.vx = Math.cos(na) * spd; pr.vy = Math.sin(na) * spd;
              }
            }
            if (pr.grav) { pr.vy += pr.grav * dt; pr.rot += dt * 11; }
            pr.x += pr.vx * dt; pr.y += pr.vy * dt;

            if (pr.kind !== 'enemy_orb') {
              for (const e of this.enemies) {
                if (pr.hitSet.has(e)) continue;
                if (Math.hypot(e.x - pr.x, e.y - pr.y) <= e.r + pr.r) {
                  pr.hitSet.add(e);
                  const spd = Math.max(1, Math.hypot(pr.vx, pr.vy));
                  this._damageEnemy(e, pr.dmg, (pr.vx / spd) * 110, (pr.vy / spd) * 110);
                  if (pr.slow) { e.slowTimer = 1.35; e.slowFactor = .48; }
                  if (pr.explode) this._spawnParticles(pr.x, pr.y, '#ff9b42', 12);
                  pr.pierce--;
                  if (pr.pierce <= 0) { pr.life = 0; break; }
                }
              }
              for (let pi = this.props.length - 1; pi >= 0; pi--) {
                const prop = this.props[pi];
                if (Math.hypot(prop.x - pr.x, prop.y - pr.y) < pr.r + 16) {
                  prop.hp -= pr.dmg;
                  if (prop.hp <= 0) this._breakProp(pi);
                }
              }
            }
          }

          for (let i = this.pools.length - 1; i >= 0; i--) {
            const pl = this.pools[i]; pl.life -= dt;
            if (pl.life <= 0) { this.pools.splice(i, 1); continue; }
            pl.tick -= dt;
            if (pl.tick <= 0) {
              pl.tick = pl.poison ? 0.42 : 0.35;
              for (const e of this.enemies) {
                if (Math.hypot(e.x - pl.x, e.y - pl.y) <= pl.r + e.r) this._damageEnemy(e, pl.dmg, 0, 0);
              }
            }
          }

          for (let i = this.slashes.length - 1; i >= 0; i--) { this.slashes[i].life -= dt; if (this.slashes[i].life <= 0) this.slashes.splice(i, 1); }
          for (let i = this.bolts.length - 1; i >= 0; i--) { this.bolts[i].life -= dt; if (this.bolts[i].life <= 0) this.bolts.splice(i, 1); }

          let activeBoss = null;
          for (let i = this.enemies.length - 1; i >= 0; i--) {
            const e = this.enemies[i];
            if (e.hp <= 0) { this.enemies.splice(i, 1); continue; }
            if (e.flash > 0) e.flash -= dt;
            if (e.slowTimer > 0) e.slowTimer -= dt;
            if (e.bookCd > 0) e.bookCd -= dt;

            const dx = p.x - e.x, dy = p.y - e.y, dist = Math.hypot(dx, dy);
            if (e.kind !== 'boss' && dist > 1050) {
              const ang = Math.random() * Math.PI * 2;
              e.x = p.x + Math.cos(ang) * 620; e.y = p.y + Math.sin(ang) * 620; continue;
            }
            if (e.kind === 'boss') activeBoss = e;

            if (dist > 1) {
              let moveSpd = e.spd * (e.slowTimer > 0 ? (e.slowFactor || .5) : 1);
              if ((e.kind === 'necro' && dist < 240) || (e.kind === 'imp' && dist < 310)) {
                moveSpd = 0; e.shootCd -= dt;
                if (e.shootCd <= 0) {
                  e.shootCd = e.kind === 'imp' ? 1.8 : 2.6;
                  const a = Math.atan2(dy, dx);
                  this.projectiles.push({ kind: 'enemy_orb', x: e.x, y: e.y, vx: Math.cos(a) * 210, vy: Math.sin(a) * 210, r: 7, dmg: 14, pierce: 1, hitSet: new Set(), life: 2.5, color: e.kind === 'imp' ? '#ff7438' : '#b84dff' });
                }
              }
              e.x += (dx / dist) * moveSpd * dt + e.kx * dt;
              e.y += (dy / dist) * moveSpd * dt + e.ky * dt;
            }
            e.kx *= Math.exp(-9 * dt); e.ky *= Math.exp(-9 * dt);

            if (dist < e.r + 14 && p.invuln <= 0) {
              p.hp -= Math.max(2, e.dmg - stats.armor);
              p.invuln = 0.42; this.camShake = 7; this.sfx.hurt();
              this._spawnParticles(p.x, p.y, '#ff2644', 10);
              if (p.hp <= 0) { p.hp = 0; this._endRun(); return; }
            }
          }

          for (let i = this.projectiles.length - 1; i >= 0; i--) {
            const pr = this.projectiles[i];
            if (pr.kind !== 'enemy_orb') continue;
            if (Math.hypot(pr.x - p.x, pr.y - p.y) < pr.r + 13 && p.invuln <= 0) {
              p.hp -= Math.max(2, pr.dmg - stats.armor);
              p.invuln = 0.4; this.camShake = 6; this.sfx.hurt();
              this.projectiles.splice(i, 1);
              if (p.hp <= 0) { p.hp = 0; this._endRun(); return; }
            }
          }

          for (let i = this.pickups.length - 1; i >= 0; i--) {
            const it = this.pickups[i], dx = p.x - it.x, dy = p.y - it.y, d = Math.hypot(dx, dy);
            if (it.magnetized || (it.kind !== 'chest' && d < stats.pickupR)) {
              it.magnetized = true;
              const pull = 440 * dt;
              if (d > 1) { it.x += (dx / d) * pull; it.y += (dy / d) * pull; }
            }
            if (d < 24) {
              this.pickups.splice(i, 1);
              if (it.kind.startsWith('gem')) { this.sfx.gem(); this._gainXp(it.val); }
              else if (it.kind === 'gold') { this.sfx.gem(); this.runGold += Math.round(it.val * p.greedMult); }
              else if (it.kind === 'meat') { this.sfx.gem(); p.hp = Math.min(p.maxHp, p.hp + it.val); this.showBanner('체력 회복 +30'); }
              else if (it.kind === 'magnet') { this.sfx.levelUp(); for (const g of this.pickups) { if (g.kind.startsWith('gem')) g.magnetized = true; } this.showBanner('성스러운 자석 발동!'); }
              else if (it.kind === 'bomb') {
                this.sfx.lightning(); this.camShake = 12;
                for (const e of this.enemies) { if (e.kind !== 'boss' && Math.hypot(e.x - p.x, e.y - p.y) < 520) this._damageEnemy(e, 9999, 0, 0); }
                this.showBanner('성스러운 정화의 빛!');
              } else if (it.kind === 'chest') { this._openChest(); return; }
            }
          }

          for (let i = this.particles.length - 1; i >= 0; i--) {
            const pt = this.particles[i]; pt.life -= dt;
            if (pt.life <= 0) { this.particles.splice(i, 1); continue; }
            pt.x += pt.vx * dt; pt.y += pt.vy * dt;
          }
          for (let i = this.dmgNums.length - 1; i >= 0; i--) {
            const dn = this.dmgNums[i]; dn.life -= dt; dn.y -= 28 * dt;
            if (dn.life <= 0) this.dmgNums.splice(i, 1);
          }

          document.getElementById('xp-fill').style.width = `${clamp((p.xp / p.nextXp) * 100, 0, 100)}%`;
          document.getElementById('xp-level').textContent = `LV. ${p.level}`;
          const m = String(Math.floor(this.time / 60)).padStart(2, '0');
          const s = String(Math.floor(this.time % 60)).padStart(2, '0');
          document.getElementById('hud-timer').textContent = `${m}:${s}`;
          document.getElementById('hud-kills').textContent = `💀 ${this.kills}`;
          document.getElementById('hud-gold').textContent = `🪙 ${this.runGold}`;
          document.getElementById('hud-hp').textContent = `❤️ ${Math.ceil(p.hp)}/${p.maxHp}`;

          const dashPct = clamp((1 - p.dashCd / p.dashMaxCd) * 100, 0, 100);
          document.getElementById('dash-fill').style.width = `${dashPct}%`;
          document.getElementById('dash-state').textContent = p.dashCd <= 0 ? 'READY' : p.dashCd.toFixed(1) + 's';

          const bossWrap = document.getElementById('boss-bar-wrap');
          if (activeBoss) {
            bossWrap.classList.add('show');
            document.getElementById('boss-name').textContent = activeBoss.name;
            document.getElementById('boss-fill').style.width = `${clamp((activeBoss.hp / activeBoss.maxHp) * 100, 0, 100)}%`;
          } else bossWrap.classList.remove('show');
        }

        _draw(dt) {
          const ctx = this.ctx;
          ctx.imageSmoothingEnabled = false;
          ctx.fillStyle = '#0d0a12';
          ctx.fillRect(0, 0, this.w, this.h);

          if (!this.player) {
            this._drawTitleBg(ctx, dt);
            return;
          }

          const p = this.player;
          const sx = (Math.random() - 0.5) * this.camShake, sy = (Math.random() - 0.5) * this.camShake;
          const camX = p.x - this.w * 0.5 + sx, camY = p.y - this.h * 0.5 + sy;

          ctx.save();
          ctx.translate(-camX, -camY);

          const tile = 64;
          const x0 = Math.floor(camX / tile) * tile - tile, y0 = Math.floor(camY / tile) * tile - tile;
          const x1 = camX + this.w + tile, y1 = camY + this.h + tile;

          for (let ty = y0; ty <= y1; ty += tile) {
            for (let tx = x0; tx <= x1; tx += tile) {
              const h = Math.abs(Math.sin(tx * 12.9898 + ty * 78.233) * 43758.5453) % 1;
              ctx.fillStyle = h < 0.35 ? '#16111c' : h < 0.7 ? '#191321' : '#130e19';
              ctx.fillRect(tx, ty, tile - 2, tile - 2);
              ctx.strokeStyle = '#0a070d'; ctx.lineWidth = 2; ctx.strokeRect(tx, ty, tile, tile);
              if (h > 0.93) {
                ctx.strokeStyle = 'rgba(180, 50, 75, 0.22)';
                ctx.beginPath(); ctx.arc(tx + tile * 0.5, ty + tile * 0.5, 16, 0, Math.PI * 2); ctx.stroke();
              }
            }
          }

          for (const pl of this.pools) {
            const g = ctx.createRadialGradient(pl.x, pl.y, 4, pl.x, pl.y, pl.r);
            g.addColorStop(0, pl.poison ? 'rgba(95,235,80,0.48)' : pl.evo ? 'rgba(110, 230, 255, 0.45)' : 'rgba(60, 175, 255, 0.36)');
            g.addColorStop(1, pl.poison ? 'rgba(25,130,35,0)' : 'rgba(30, 90, 200, 0)');
            ctx.fillStyle = g; ctx.beginPath(); ctx.arc(pl.x, pl.y, pl.r, 0, Math.PI * 2); ctx.fill();
            ctx.strokeStyle = pl.poison ? 'rgba(145,255,100,0.8)' : pl.evo ? 'rgba(140, 245, 255, 0.7)' : 'rgba(80, 195, 255, 0.45)';
            ctx.lineWidth = 2; ctx.stroke();
          }

          for (const pr of this.props) {
            if (pr.kind === 'torch') {
              const flick = 48 + Math.sin(this.time * 16 + pr.x) * 8;
              const g = ctx.createRadialGradient(pr.x, pr.y - 12, 2, pr.x, pr.y - 12, flick);
              g.addColorStop(0, 'rgba(255, 185, 70, 0.35)'); g.addColorStop(1, 'rgba(255, 90, 20, 0)');
              ctx.fillStyle = g; ctx.beginPath(); ctx.arc(pr.x, pr.y - 12, flick, 0, Math.PI * 2); ctx.fill();
              ctx.fillStyle = '#4a3d33'; ctx.fillRect(pr.x - 4, pr.y - 10, 8, 22);
              ctx.fillStyle = '#ff9824'; ctx.beginPath(); ctx.arc(pr.x, pr.y - 14, 6 + Math.sin(this.time * 22) * 1.5, 0, Math.PI * 2); ctx.fill();
              ctx.fillStyle = '#fff0a6'; ctx.beginPath(); ctx.arc(pr.x, pr.y - 13, 3, 0, Math.PI * 2); ctx.fill();
            } else {
              ctx.fillStyle = '#5c4b3f'; ctx.beginPath(); ctx.arc(pr.x, pr.y, 10, 0, Math.PI * 2); ctx.fill();
              ctx.strokeStyle = '#d4a64a'; ctx.lineWidth = 2; ctx.stroke();
            }
          }

          for (const it of this.pickups) {
            const bob = Math.sin(this.time * 5 + it.x) * 2;
            if (it.kind.startsWith('gem')) {
              ctx.fillStyle = it.kind === 'gem_red' ? '#ff3b5c' : it.kind === 'gem_green' ? '#52e09d' : '#4ec9ff';
              ctx.beginPath();
              ctx.moveTo(it.x, it.y - 7 + bob); ctx.lineTo(it.x + 5, it.y + bob);
              ctx.lineTo(it.x, it.y + 7 + bob); ctx.lineTo(it.x - 5, it.y + bob);
              ctx.closePath(); ctx.fill();
              ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 1; ctx.stroke();
            } else if (it.kind === 'chest') {
              ctx.fillStyle = '#854c1e'; ctx.fillRect(it.x - 14, it.y - 10 + bob, 28, 20);
              ctx.strokeStyle = '#ffd95e'; ctx.lineWidth = 3; ctx.strokeRect(it.x - 14, it.y - 10 + bob, 28, 20);
              ctx.fillStyle = '#ffd95e'; ctx.fillRect(it.x - 3, it.y - 3 + bob, 6, 6);
            } else {
              ctx.font = '18px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
              const icon = it.kind === 'meat' ? '🍖' : it.kind === 'magnet' ? '🧲' : it.kind === 'bomb' ? '💥' : '🪙';
              ctx.fillText(icon, it.x, it.y + bob);
            }
          }

          for (const e of this.enemies) this._drawEnemy(ctx, e);

          for (const ai of p.afterimages) {
            ctx.fillStyle = `rgba(230, 184, 76, ${ai.life * 2})`;
            ctx.beginPath(); ctx.arc(ai.x, ai.y, 13, 0, Math.PI * 2); ctx.fill();
          }
          this._drawPlayer(ctx, p);

          if (p.weapons.book) {
            const st = p.weapons.book, stats = this._getStats();
            const count = st.evolved ? 6 : Math.min(5, st.lv + 1);
            const radius = (st.evolved ? 112 : 76 + st.lv * 7) * stats.area;
            const rotSpeed = st.evolved ? 4.8 : 2.9 + st.lv * 0.3;
            const baseAng = this.time * rotSpeed;
            for (let i = 0; i < count; i++) {
              const a = baseAng + (i * Math.PI * 2) / count;
              const bx = p.x + Math.cos(a) * radius, by = p.y + Math.sin(a) * radius;
              ctx.save(); ctx.translate(bx, by); ctx.rotate(a + Math.PI / 2);
              ctx.fillStyle = st.evolved ? '#ffd95e' : '#5fd6ff';
              ctx.fillRect(-8, -11, 16, 22);
              ctx.strokeStyle = '#fff'; ctx.lineWidth = 2; ctx.strokeRect(-8, -11, 16, 22);
              ctx.restore();
            }
          }

          for (const s of this.slashes) {
            ctx.save(); ctx.translate(s.x, s.y); ctx.rotate(s.ang);
            ctx.strokeStyle = s.color; ctx.globalAlpha = s.life / s.maxLife;
            ctx.lineWidth = s.evo ? 18 : 12;
            ctx.beginPath(); ctx.arc(0, 0, s.range * 0.78, -0.95, 0.95); ctx.stroke();
            ctx.restore();
          }

          for (const pr of this.projectiles) {
            if (pr.kind === 'axe') {
              ctx.save(); ctx.translate(pr.x, pr.y); ctx.rotate(pr.rot);
              ctx.fillStyle = pr.color; ctx.fillRect(-3, -pr.r, 6, pr.r * 2);
              ctx.beginPath(); ctx.arc(8, -pr.r * 0.4, pr.r * 0.65, -1.2, 1.2); ctx.fill();
              ctx.restore();
            } else if (pr.kind === 'arrow') {
              ctx.save(); ctx.translate(pr.x, pr.y); ctx.rotate(pr.ang);
              ctx.fillStyle = pr.color; ctx.fillRect(-12, -2, 24, 4);
              ctx.restore();
            } else {
              ctx.fillStyle = pr.color; ctx.fillRect(Math.round(pr.x/3)*3-pr.r,Math.round(pr.y/3)*3-pr.r,pr.r*2,pr.r*2);
              ctx.fillStyle = '#fff'; ctx.fillRect(Math.round(pr.x/3)*3-3,Math.round(pr.y/3)*3-3,6,6);
            }
          }

          for (const b of this.bolts) {
            const a = b.life / 0.22;
            ctx.strokeStyle = b.evo ? `rgba(255, 220, 90, ${a})` : `rgba(120, 225, 255, ${a})`;
            ctx.lineWidth = b.evo ? 5 : 3;
            ctx.beginPath();
            ctx.moveTo(b.x + (Math.random() - 0.5) * 20, b.y - 260);
            ctx.lineTo(b.x + (Math.random() - 0.5) * 32, b.y - 130);
            ctx.lineTo(b.x, b.y); ctx.stroke();
            ctx.fillStyle = `rgba(140, 230, 255, ${a * 0.3})`;
            ctx.beginPath(); ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2); ctx.fill();
          }

          for (const pt of this.particles) {
            ctx.globalAlpha = clamp(pt.life / pt.maxLife, 0, 1);
            ctx.fillStyle = pt.col;
            if (pt.pixel) ctx.fillRect(Math.round(pt.x/3)*3,Math.round(pt.y/3)*3,pt.r*2,pt.r*2);
            else { ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2); ctx.fill(); }
          }
          ctx.globalAlpha = 1;

          ctx.textAlign = 'center';
          for (const dn of this.dmgNums) {
            ctx.font = dn.crit ? '900 22px "Courier New", monospace' : '700 14px "Courier New", monospace';
            ctx.fillStyle = dn.crit ? '#ffd95e' : '#ffffff';
            ctx.strokeStyle = '#000'; ctx.lineWidth = 3;
            ctx.strokeText(dn.val, dn.x, dn.y);
            ctx.fillText(dn.val, dn.x, dn.y);
          }

          ctx.restore();

          const vig = ctx.createRadialGradient(this.w * 0.5, this.h * 0.5, this.h * 0.3, this.w * 0.5, this.h * 0.5, Math.max(this.w, this.h) * 0.72);
          vig.addColorStop(0, 'rgba(0,0,0,0)'); vig.addColorStop(1, 'rgba(30, 4, 12, 0.55)');
          ctx.fillStyle = vig; ctx.fillRect(0, 0, this.w, this.h);

          if (this.screenFlash > 0) { ctx.fillStyle=`rgba(255,235,160,${this.screenFlash*.42})`;ctx.fillRect(0,0,this.w,this.h); }
          if (this.levelBurst > 0) { ctx.save();ctx.globalAlpha=this.levelBurst/1.2;ctx.strokeStyle='#ffe16b';ctx.lineWidth=5;ctx.strokeRect(12,12,this.w-24,this.h-24);ctx.restore(); }
          if (this.touchJoy.active) {
            ctx.strokeStyle = 'rgba(230, 184, 76, 0.45)'; ctx.lineWidth = 2;
            ctx.beginPath(); ctx.arc(this.touchJoy.sx, this.touchJoy.sy, 54, 0, Math.PI * 2); ctx.stroke();
            ctx.fillStyle = 'rgba(230, 184, 76, 0.65)';
            ctx.beginPath(); ctx.arc(this.touchJoy.cx, this.touchJoy.cy, 22, 0, Math.PI * 2); ctx.fill();
          }
        }

        _drawPlayer(ctx, p) {
          const bob = Math.floor(Math.sin(p.walkPhase) * 2);
          ctx.save(); ctx.translate(Math.round(p.x/3)*3, Math.round(p.y/3)*3);
          if (p.invuln > 0 && Math.floor(this.time * 24) % 2 === 0) ctx.globalAlpha = 0.48;
          ctx.fillStyle = '#08060b'; ctx.fillRect(-12,12,24,5);
          ctx.fillStyle = p.cls.cloak; ctx.fillRect(-10,-2+bob,20,17); ctx.fillRect(-13,5+bob,26,7);
          ctx.fillStyle = '#17101a'; ctx.fillRect(-9,-13+bob,18,13);
          ctx.fillStyle = p.cls.color; ctx.fillRect(-8,-15+bob,16,13); ctx.fillRect(-5,-19+bob,10,5);
          ctx.fillStyle = '#fff4b0'; const ex=p.facingX>=0?3:-5; ctx.fillRect(ex,-11+bob,3,3); ctx.fillRect(ex+5,-11+bob,3,3);
          ctx.fillStyle = '#1d0d14'; ctx.fillRect(-18,22,36,5); ctx.fillStyle = '#e0314b'; ctx.fillRect(-18,22,36*clamp(p.hp/p.maxHp,0,1),5); ctx.strokeStyle='#000';ctx.lineWidth=2;ctx.strokeRect(-18,22,36,5);
          ctx.globalAlpha=1;ctx.restore();
        }

        _drawEnemy(ctx, e) {
          const bob = Math.floor(Math.sin(this.time * 9 + e.seed) * 2), col=e.flash>0?'#ffffff':e.col;
          ctx.save(); ctx.translate(Math.round(e.x/3)*3,Math.round(e.y/3)*3+bob);
          ctx.fillStyle='rgba(0,0,0,.45)';ctx.fillRect(-e.r*.75,e.r*.65,e.r*1.5,5);
          if(e.kind==='bat'){
            const wing=Math.floor(Math.sin(this.time*22+e.seed)*5);ctx.fillStyle=col;ctx.fillRect(-5,-5,10,11);ctx.fillRect(-15,-7+wing,10,6);ctx.fillRect(5,-7+wing,10,6);ctx.fillRect(-12,0+wing,7,5);ctx.fillRect(5,wing,7,5);ctx.fillStyle='#ff405d';ctx.fillRect(-3,-2,3,3);ctx.fillRect(2,-2,3,3);
          } else if(e.kind==='boss'){
            ctx.fillStyle=col;ctx.fillRect(-25,-25,50,47);ctx.fillRect(-32,-15,7,27);ctx.fillRect(25,-15,7,27);ctx.fillStyle='#32101b';ctx.fillRect(-21,-33,9,13);ctx.fillRect(12,-33,9,13);ctx.fillRect(-17,-42,5,12);ctx.fillRect(12,-42,5,12);ctx.fillStyle='#ffe066';ctx.fillRect(-14,-10,9,7);ctx.fillRect(7,-10,9,7);ctx.fillStyle='#fff';ctx.fillRect(-12,-9,3,3);ctx.fillRect(9,-9,3,3);ctx.strokeStyle='#ffd95e';ctx.lineWidth=3;ctx.strokeRect(-25,-25,50,47);
          } else if(e.kind==='slime'){
            ctx.fillStyle=col;ctx.fillRect(-13,-8,26,16);ctx.fillRect(-9,-13,18,5);ctx.fillRect(-17,0,5,7);ctx.fillRect(12,0,5,7);ctx.fillStyle='#163d22';ctx.fillRect(-7,-2,4,4);ctx.fillRect(4,-2,4,4);ctx.fillStyle='#c5ff9d';ctx.fillRect(-9,-10,5,3);
          } else if(e.kind==='imp'){
            ctx.fillStyle=col;ctx.fillRect(-10,-10,20,22);ctx.fillRect(-15,-3,5,12);ctx.fillRect(10,-3,5,12);ctx.fillStyle='#4b1420';ctx.fillRect(-9,-17,5,9);ctx.fillRect(4,-17,5,9);ctx.fillRect(-13,-21,6,6);ctx.fillRect(7,-21,6,6);ctx.fillStyle='#ffe46b';ctx.fillRect(-6,-5,4,4);ctx.fillRect(3,-5,4,4);
          } else if(e.kind==='golem'){
            ctx.fillStyle=col;ctx.fillRect(-17,-18,34,34);ctx.fillRect(-23,-12,7,23);ctx.fillRect(16,-12,7,23);ctx.fillRect(-12,-24,24,7);ctx.fillStyle='#4b4b5b';ctx.fillRect(-12,3,9,7);ctx.fillRect(4,-8,10,8);ctx.fillStyle='#ffb44a';ctx.fillRect(-9,-9,5,5);ctx.fillRect(5,-9,5,5);
          } else {
            ctx.fillStyle=col;ctx.fillRect(-e.r*.65,-e.r*.65,e.r*1.3,e.r*1.3);ctx.fillRect(-e.r*.8,-5,e.r*1.6,10);ctx.fillStyle='#17101a';ctx.fillRect(-6,-4,4,4);ctx.fillRect(3,-4,4,4);
            if(e.kind==='knight'){ctx.fillStyle='#a042ff';ctx.fillRect(-7,-12,14,5);ctx.fillStyle='#c7d5e8';ctx.fillRect(-13,-17,26,5);}
            if(e.kind==='necro'){ctx.fillStyle='#d16bff';ctx.fillRect(9,-16,7,7);ctx.fillStyle='#25102e';ctx.fillRect(-5,-13,10,4);}
            if(e.kind==='werewolf'){ctx.fillStyle='#ff3b3b';ctx.fillRect(-8,-9,5,4);ctx.fillRect(4,-9,5,4);ctx.fillStyle=col;ctx.fillRect(-14,-20,6,9);ctx.fillRect(8,-20,6,9);}
          }
          ctx.restore();
        }

        _drawTitleBg(ctx, dt) {
          const g = ctx.createRadialGradient(this.w * 0.5, this.h * 0.35, 30, this.w * 0.5, this.h * 0.5, Math.max(this.w, this.h) * 0.7);
          g.addColorStop(0, '#36101d'); g.addColorStop(1, '#09060d');
          ctx.fillStyle = g; ctx.fillRect(0, 0, this.w, this.h);

          for (const em of this.bgEmbers) {
            em.y -= em.s * dt;
            if (em.y < -0.05) { em.y = 1.05; em.x = Math.random(); }
            ctx.fillStyle = 'rgba(255, 140, 60, 0.55)';
            ctx.beginPath();
            ctx.arc(em.x * this.w, em.y * this.h, em.r, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        _loop(now) {
          const dt = Math.min(0.05, (now - this.lastTime) / 1000);
          this.lastTime = now;
          if (this.state === 'playing') this._update(dt);
          this._draw(dt);
          requestAnimationFrame((t) => this._loop(t));
        }
      }

      new CrimsonSanctum();
    })();
  __CLOSE_SCRIPT__
</body>
</html>
  </script>


**그냥 바로 연결해서 붙여넣으시면 됩니다!**  
파트와 파트 사이에 빈 줄이 몇 줄 있든, 엔터 한 번으로 바로 붙어 있든 HTML에서는 완전히 똑같이 정상 작동합니다. (단, `<script ...>` 태그 안쪽이 아닌 **Part 끝부분의 `</script>` 바로 다음 줄**에 다음 Part를 붙이시면 됩니다.)

편하시라고 마지막 **Part 4 (`BLOX ARCADE 3D` + 파일 마무리 `</body></html>`)**도 바로 함께 보내드립니다! 이것까지 맨 아래에 붙이시면 통합 파일이 **100% 완성**됩니다.

---

### 📦 Part 4 / 4 — BLOX ARCADE 3D + 마무리 (Part 3 바로 아래에 이어 붙이세요)

```html
  <script type="text/plain" id="src-blox">
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>BLOX ARCADE 3D — Multi-Game Hub</title>
  <style>
    * { box-sizing:border-box; margin:0; padding:0; user-select:none; -webkit-user-select:none; -webkit-touch-callout:none; }
    html, body { width:100%; height:100%; overflow:hidden; background:#0d1526; font-family:'Segoe UI','Apple SD Gothic Neo','Malgun Gothic',sans-serif; touch-action:none; }
    #game-canvas { display:block; width:100%; height:100%; touch-action:none; cursor:grab; }
    #game-canvas:active { cursor:grabbing; }
    #lobby-screen {
      position:fixed; inset:0; z-index:40; color:#fff; display:flex; flex-direction:column;
      justify-content:space-between; padding:20px 22px 24px; overflow-y:auto; touch-action:pan-y;
      background:radial-gradient(circle at 18% 18%,rgba(66,153,255,0.28),transparent 45%),
        radial-gradient(circle at 82% 24%,rgba(255,92,124,0.22),transparent 45%),
        radial-gradient(circle at 50% 88%,rgba(56,217,169,0.2),transparent 50%),
        linear-gradient(160deg,#0b1220 0%,#132038 55%,#0c1424 100%);
    }
    #lobby-screen.hidden { display:none; }
    .lobby-top { display:flex; justify-content:space-between; align-items:center; gap:12px; flex-wrap:wrap; max-width:1120px; width:100%; margin:0 auto; }
    .brand-title { display:flex; align-items:center; gap:12px; }
    .brand-badge { width:44px; height:44px; border-radius:13px; background:linear-gradient(135deg,#3898ff,#1967e8); display:grid; place-items:center; font-size:22px; box-shadow:0 10px 24px rgba(25,103,232,0.4); }
    .brand-title h1 { font-size:21px; font-weight:900; letter-spacing:-0.3px; }
    .brand-title p { font-size:12px; color:#9fb2cf; margin-top:2px; }
    .lobby-actions { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
    .chip-btn { background:rgba(255,255,255,0.1); color:#eef5ff; border:1px solid rgba(255,255,255,0.16); padding:9px 14px; border-radius:12px; font-size:12.5px; font-weight:700; cursor:pointer; backdrop-filter:blur(8px); }
    .chip-btn:hover { background:rgba(255,255,255,0.18); }
    .multi-badge { display:inline-flex; align-items:center; gap:6px; background:rgba(32,201,151,0.16); border:1px solid rgba(56,217,169,0.45); color:#63e6be; padding:6px 11px; border-radius:999px; font-size:12px; font-weight:800; }
    .invite-bar { max-width:1120px; width:100%; margin:0 auto 6px; background:rgba(17,27,46,0.82); border:1px solid rgba(255,255,255,0.14); border-radius:16px; padding:12px 15px; display:flex; justify-content:space-between; align-items:center; gap:10px; flex-wrap:wrap; }
    .invite-info { display:flex; flex-direction:column; gap:3px; }
    .invite-title { font-size:13px; font-weight:800; color:#fff; }
    .invite-sub { font-size:11.5px; color:#9fb2cf; }
    .invite-controls { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
    .room-code-pill { background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.14); color:#69e2ff; padding:7px 11px; border-radius:10px; font-size:12px; font-weight:800; letter-spacing:0.4px; }
    .invite-btn { background:linear-gradient(135deg,#20c997,#0ca678); color:#fff; border:none; padding:8px 13px; border-radius:10px; font-size:12px; font-weight:800; cursor:pointer; }
    .invite-btn.secondary { background:rgba(255,255,255,0.14); color:#eef5ff; border:1px solid rgba(255,255,255,0.18); }
    .room-join-input { background:rgba(10,17,30,0.72); border:1px solid rgba(255,255,255,0.22); color:#fff; padding:7px 10px; border-radius:10px; font-size:12px; font-weight:700; width:124px; text-transform:uppercase; user-select:text; -webkit-user-select:text; }
    #profile-modal { position:fixed; inset:0; background:rgba(8,14,24,0.76); backdrop-filter:blur(8px); display:none; align-items:center; justify-content:center; z-index:50; padding:16px; }
    #profile-modal.open { display:flex; }
    .studio-card { background:#132038; color:#fff; border:1px solid rgba(255,255,255,0.16); width:min(94vw,540px); max-height:88vh; overflow-y:auto; border-radius:22px; padding:22px; box-shadow:0 24px 60px rgba(0,0,0,0.48); }
    .studio-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:14px; }
    .studio-header h2 { font-size:19px; font-weight:900; }
    .studio-section { margin-bottom:16px; }
    .studio-label { display:block; font-size:12.5px; font-weight:800; color:#b4c5de; margin-bottom:8px; }
    .nick-row { display:flex; gap:8px; }
    .nick-input { flex:1; background:rgba(10,17,30,0.78); border:1px solid rgba(255,255,255,0.2); color:#fff; padding:10px 12px; border-radius:12px; font-size:13.5px; font-weight:700; user-select:text; -webkit-user-select:text; }
    .skin-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }
    .skin-btn { background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.14); color:#fff; border-radius:12px; padding:9px 8px; font-size:12px; font-weight:800; cursor:pointer; display:flex; align-items:center; gap:7px; justify-content:center; }
    .skin-btn.active { background:rgba(56,152,255,0.28); border-color:#69e2ff; }
    .skin-dot { width:14px; height:14px; border-radius:50%; border:1px solid rgba(255,255,255,0.5); flex-shrink:0; }
    .color-row { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; }
    .color-box { background:rgba(10,17,30,0.55); border:1px solid rgba(255,255,255,0.12); border-radius:12px; padding:8px 10px; display:flex; align-items:center; justify-content:space-between; font-size:12px; font-weight:700; }
    .color-box input[type="color"] { width:30px; height:24px; border:none; background:transparent; cursor:pointer; }
    .lobby-grid { max-width:1120px; width:100%; margin:18px auto; display:grid; grid-template-columns:repeat(auto-fit,minmax(245px,1fr)); gap:14px; }
    .game-card { background:rgba(22,34,58,0.78); border:1px solid rgba(255,255,255,0.12); border-radius:20px; padding:18px; display:flex; flex-direction:column; justify-content:space-between; gap:14px; box-shadow:0 16px 34px rgba(0,0,0,0.28); transition:transform 0.16s ease,border-color 0.16s ease; }
    .game-card:hover { transform:translateY(-3px); border-color:rgba(105,226,255,0.55); }
    .card-top { display:flex; justify-content:space-between; align-items:center; }
    .card-icon { width:48px; height:48px; border-radius:15px; display:grid; place-items:center; font-size:24px; background:rgba(255,255,255,0.08); }
    .card-tag { font-size:11px; font-weight:800; padding:4px 10px; border-radius:999px; background:rgba(105,226,255,0.14); color:#69e2ff; }
    .game-card h2 { font-size:17px; font-weight:800; margin-bottom:5px; }
    .game-card p { font-size:12.5px; color:#b4c5de; line-height:1.45; }
    .card-meta { font-size:11.5px; color:#8ea4c4; background:rgba(10,17,30,0.45); padding:8px 10px; border-radius:10px; }
    .play-card-btn { width:100%; padding:11px; border:none; border-radius:13px; background:linear-gradient(135deg,#3898ff,#1967e8); color:#fff; font-size:13.5px; font-weight:800; cursor:pointer; box-shadow:0 8px 20px rgba(25,103,232,0.35); }
    .play-card-btn.shooter { background:linear-gradient(135deg,#ff5e7e,#e02d53); box-shadow:0 8px 20px rgba(224,45,83,0.35); }
    .play-card-btn.survival { background:linear-gradient(135deg,#ff9f1c,#e86f00); box-shadow:0 8px 20px rgba(232,111,0,0.35); }
    .play-card-btn.sim { background:linear-gradient(135deg,#20c997,#0ca678); box-shadow:0 8px 20px rgba(12,166,120,0.35); }
    .lobby-footer { max-width:1120px; width:100%; margin:0 auto; display:flex; justify-content:space-between; align-items:center; font-size:12px; color:#8da2c2; gap:10px; flex-wrap:wrap; }
    .hud-top { position:fixed; top:12px; left:12px; right:12px; display:none; justify-content:space-between; align-items:flex-start; pointer-events:none; z-index:15; gap:8px; flex-wrap:wrap; }
    .hud-top.active { display:flex; }
    .stat-group { display:flex; gap:7px; flex-wrap:wrap; }
    .pill { background:rgba(16,24,38,0.76); backdrop-filter:blur(8px); color:#fff; padding:8px 13px; border-radius:13px; border:1px solid rgba(255,255,255,0.15); box-shadow:0 8px 20px rgba(0,0,0,0.2); font-size:12.5px; font-weight:700; display:flex; align-items:center; gap:6px; }
    .pill span.val { color:#69e2ff; font-weight:800; }
    .btn-group { display:flex; gap:7px; pointer-events:auto; flex-wrap:wrap; }
    button.hud-btn { background:rgba(255,255,255,0.94); color:#152238; border:none; padding:8px 12px; border-radius:11px; font-size:12.5px; font-weight:800; cursor:pointer; box-shadow:0 6px 16px rgba(0,0,0,0.18); }
    button.hud-btn:active { transform:scale(0.96); }
    #crosshair { position:fixed; left:50%; top:50%; width:24px; height:24px; transform:translate(-50%,-50%); pointer-events:none; z-index:12; display:none; }
    #crosshair.active { display:block; }
    #crosshair::before, #crosshair::after { content:''; position:absolute; background:rgba(255,255,255,0.92); box-shadow:0 0 6px rgba(0,0,0,0.55); }
    #crosshair::before { left:50%; top:2px; width:2px; height:20px; transform:translateX(-50%); }
    #crosshair::after { top:50%; left:2px; height:2px; width:20px; transform:translateY(-50%); }
    #settings-panel { position:fixed; top:60px; right:12px; width:270px; background:rgba(16,24,38,0.92); backdrop-filter:blur(10px); color:#fff; padding:14px 16px; border-radius:16px; border:1px solid rgba(255,255,255,0.18); box-shadow:0 14px 32px rgba(0,0,0,0.34); z-index:35; display:none; }
    #settings-panel.open { display:block; }
    .setting-block { margin-bottom:12px; }
    .setting-block:last-child { margin-bottom:0; }
    .setting-label { display:flex; justify-content:space-between; font-size:12.5px; font-weight:700; margin-bottom:6px; }
    .setting-label span.accent { color:#69e2ff; }
    .preset-row { display:grid; grid-template-columns:repeat(3,1fr); gap:6px; margin-top:6px; }
    .preset-btn { background:rgba(255,255,255,0.12); color:#fff; border:1px solid rgba(255,255,255,0.16); border-radius:8px; padding:6px 4px; font-size:11.5px; font-weight:700; cursor:pointer; }
    .preset-btn.active { background:#2d8cff; border-color:#69e2ff; }
    .touch-controls { position:fixed; left:0; right:0; bottom:24px; padding:0 22px; display:none; justify-content:space-between; align-items:flex-end; pointer-events:none; z-index:16; }
    .touch-controls.active { display:flex; }
    #joystick-zone { width:132px; height:132px; border-radius:50%; background:rgba(16,24,38,0.38); border:2px solid rgba(255,255,255,0.28); backdrop-filter:blur(6px); position:relative; pointer-events:auto; touch-action:none; }
    #joystick-knob { width:54px; height:54px; border-radius:50%; background:rgba(255,255,255,0.9); box-shadow:0 6px 16px rgba(0,0,0,0.25); position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); pointer-events:none; }
    .action-pad { display:flex; gap:10px; align-items:center; pointer-events:auto; }
    .pad-btn { width:74px; height:74px; border-radius:50%; border:2px solid rgba(255,255,255,0.42); color:#fff; font-size:13px; font-weight:800; box-shadow:0 10px 22px rgba(0,0,0,0.28); cursor:pointer; touch-action:none; }
    .pad-btn:active { transform:scale(0.94); }
    #fire-btn { background:linear-gradient(135deg,rgba(255,82,118,0.95),rgba(214,34,72,0.95)); display:none; }
    #fire-btn.active { display:inline-block; }
    #jump-btn { background:linear-gradient(135deg,rgba(56,152,255,0.95),rgba(25,103,232,0.95)); }
    .hud-bottom { position:fixed; bottom:6px; left:50%; transform:translateX(-50%); background:rgba(16,24,38,0.68); backdrop-filter:blur(8px); color:#eef6ff; padding:5px 13px; border-radius:999px; border:1px solid rgba(255,255,255,0.14); font-size:11px; z-index:14; white-space:nowrap; pointer-events:none; display:none; }
    .hud-bottom.active { display:block; }
    #toast { position:fixed; top:70px; left:50%; transform:translateX(-50%) translateY(-10px); background:rgba(18,28,46,0.9); color:#fff; padding:9px 18px; border-radius:13px; font-size:13.5px; font-weight:700; opacity:0; pointer-events:none; transition:opacity 0.22s ease,transform 0.22s ease; z-index:25; box-shadow:0 10px 24px rgba(0,0,0,0.25); }
    #toast.show { opacity:1; transform:translateX(-50%) translateY(0); }
    #end-modal { position:fixed; inset:0; background:rgba(8,14,24,0.68); backdrop-filter:blur(6px); display:none; align-items:center; justify-content:center; z-index:35; }
    #end-modal.active { display:flex; }
    .modal-card { background:#fff; color:#142034; width:min(92vw,420px); padding:26px 22px; border-radius:22px; text-align:center; box-shadow:0 24px 60px rgba(0,0,0,0.35); }
    .modal-card h2 { font-size:24px; margin-bottom:8px; }
    .modal-card p { color:#52647d; font-size:13.5px; margin-bottom:18px; line-height:1.5; }
    .modal-stats { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:18px; }
    .modal-stat-box { background:#f1f6fc; padding:12px; border-radius:14px; }
    .modal-stat-box .label { font-size:11.5px; color:#687a93; margin-bottom:4px; }
    .modal-stat-box .value { font-size:17px; font-weight:800; color:#152238; }
    .modal-btns { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
    .modal-btn { padding:12px; border:none; border-radius:13px; font-size:14px; font-weight:800; cursor:pointer; }
    .modal-btn.primary { background:linear-gradient(135deg,#3898ff,#1967e8); color:#fff; }
    .modal-btn.secondary { background:#e6eef8; color:#162338; }
    .pad-btn.layout-editing, #joystick-zone.layout-editing { outline:2px dashed #69e2ff; box-shadow:0 0 0 4px rgba(105,226,255,0.25); cursor:move; }
    .selectable-copy-text { user-select:text !important; -webkit-user-select:text !important; -webkit-touch-callout:default !important; cursor:text; background:rgba(9,15,26,0.85); border:1px solid rgba(105,226,255,0.35); color:#69e2ff; padding:5px 9px; border-radius:8px; font-size:11.5px; font-weight:700; display:inline-block; max-width:100%; overflow-x:auto; white-space:nowrap; }
  </style>
</head>
<body>
  <canvas id="game-canvas"></canvas>
  <div id="lobby-screen">
    <div class="lobby-top">
      <div class="brand-title">
        <div class="brand-badge">🎮</div>
        <div>
          <h1>BLOX ARCADE 3D</h1>
          <p>로블록스 인기 장르 기반 미니게임 허브 · 패드 스와이프 & 감도 조절 지원</p>
        </div>
      </div>
      <div class="lobby-actions">
        <span class="multi-badge" id="lobby-player-badge">👥 접속 인원: 1명</span>
        <button class="chip-btn" id="lobby-profile-btn">🧑 내 ID · 캐릭터 스킨</button>
        <button class="chip-btn" id="lobby-settings-btn">🎯 시점 감도 / 최적화</button>
      </div>
    </div>
    <div class="invite-bar">
      <div class="invite-info" style="width:100%;">
        <div class="invite-title">🌐 온라인 멀티플레이 초대 링크 (로컬 탭 + Supabase 실시간 동기화)</div>
        <div class="invite-sub" id="invite-status-text">초대 링크를 친구에게 보내면 같은 방에서 실시간 위치를 공유하며 함께 플레이할 수 있어요.</div>
      </div>
      <div class="invite-controls" style="width:100%;">
        <input class="room-join-input" id="supabase-url-input" placeholder="Supabase URL (선택)" style="width:210px;text-transform:none;" />
        <span class="selectable-copy-text" id="drag-sb-url-text">https://udxrdaczdvippxxzjwlo.supabase.co</span>
        <input class="room-join-input" id="supabase-key-input" placeholder="Supabase Publishable/Anon Key (선택)" style="width:230px;text-transform:none;" />
        <span class="selectable-copy-text" id="drag-sb-key-text">sb_publishable_yzzYqPH_0lEF507aJRdIFA_5EL9hdvA</span>
        <button type="button" class="invite-btn secondary" id="connect-supabase-btn">📡 실시간 서버 연결</button>
        <span class="room-code-pill" id="supabase-sync-status">동기화: 같은 기기 탭</span>
      </div>
      <div class="invite-controls" style="width:100%;">
        <span class="room-code-pill" id="room-code-display">방 코드: 로딩중...</span>
        <span class="selectable-copy-text" id="drag-invite-link-text">초대 링크 생성 중...</span>
        <input class="room-join-input" id="room-join-input" placeholder="방 코드 입력" maxlength="16" />
        <button type="button" class="invite-btn secondary" id="join-room-btn">🚪 방 입장</button>
        <button type="button" class="invite-btn secondary" id="new-room-btn">🔄 새 방 만들기</button>
      </div>
    </div>
    <div class="lobby-grid">
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">🏃</div><span class="card-tag">OBBY · 5 STAGES</span></div>
          <h2 style="margin-top:12px;">블록 런너 오비 (Obby)</h2>
          <p>움직이는 발판, 용암 블록, 체크포인트, 2단 점프로 5개 스테이지 결승선에 도달하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 스틱/WASD 이동 · 점프(2단) · 화면 밀기 시점</div>
          <button class="play-card-btn" data-game="obby" style="margin-top:10px;">오비 시작하기</button>
        </div>
      </div>
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">🔫</div><span class="card-tag">FPS / ARENA</span></div>
          <h2 style="margin-top:12px;">블록스 아레나 슈터 (Arsenal/PF 스타일)</h2>
          <p>엄폐물 사이를 누비며 다가오는 타겟 봇들을 처치하고 콤보 점수와 웨이브를 돌파하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 화면 밀기 조준 · 발사 버튼/클릭 사격 · 스틱 이동</div>
          <button class="play-card-btn shooter" data-game="shooter" style="margin-top:10px;">슈터 시작하기</button>
        </div>
      </div>
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">🚦</div><span class="card-tag">SURVIVAL</span></div>
          <h2 style="margin-top:12px;">신호등 서바이벌 (Red Light, Green Light)</h2>
          <p>초록불에 앞으로 질주하고, 빨간불이 켜지면 즉시 멈춰서 결승선까지 살아남으세요!</p>
        </div>
        <div>
          <div class="card-meta">조작: 초록불에 스틱/WASD 전진 · 빨간불엔 완전 정지</div>
          <button class="play-card-btn survival" data-game="survival" style="margin-top:10px;">서바이벌 시작하기</button>
        </div>
      </div>
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">💎</div><span class="card-tag">SIMULATOR · 3 ZONES</span></div>
          <h2 style="margin-top:12px;">젬 & 코인 시뮬레이터 (3단계 구역)</h2>
          <p>초원·크리스탈·골드 3개 구역을 이동하며 젬을 모으고 자석 오라 범위와 이동속도를 업그레이드하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 스틱/WASD 이동 · 점프 버튼 자석 업그레이드</div>
          <button class="play-card-btn sim" data-game="simulator" style="margin-top:10px;">시뮬레이터 시작하기</button>
        </div>
      </div>
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">⚔️</div><span class="card-tag">1V1 DUEL · 5 PTS</span></div>
          <h2 style="margin-top:12px;">1대1 총게임 듀얼 (5점 내기)</h2>
          <p>밴달/오퍼레이터/스펙터/셰리프 4종 무기와 경갑·중갑을 선택하고 엄폐물 맵에서 먼저 5점을 내세요!</p>
        </div>
        <div>
          <div class="card-meta">무기/갑옷 전환 키: [1~4] 총기 · [G] 갑옷 · [발사] 사격</div>
          <button class="play-card-btn shooter" data-game="duel1v1" style="margin-top:10px;">1대1 총게임 시작하기</button>
        </div>
      </div>
      <div class="game-card">
        <div>
          <div class="card-top"><div class="card-icon">🏎️</div><span class="card-tag">RACING · 3 STAGES</span></div>
          <h2 style="margin-top:12px;">블록 레이싱 타임어택 (3단계 코스)</h2>
          <p>부스터 패드와 점프 램프, 허들을 돌파하며 3단계 트랙을 빠르게 완주하는 3D 레이싱 모드입니다.</p>
        </div>
        <div>
          <div class="card-meta">조작: 스틱/WASD 주행 · 점프(2단/허들) · 부스터 패드 가속</div>
          <button class="play-card-btn" data-game="racing" style="margin-top:10px;">레이싱 시작하기</button>
        </div>
      </div>
    </div>
    <div class="lobby-footer">
      <span>💡 팁: 렉이 느껴지면 설정에서 <b>저사양 모드(DPR 1.0)</b>를 켜면 프레임이 더 부드러워집니다.</span>
      <span id="best-record-summary">최고 기록이 자동으로 저장됩니다.</span>
    </div>
  </div>
  <div class="hud-top" id="game-hud">
    <div style="display:flex;flex-direction:column;gap:6px;">
      <div class="stat-group" id="stat-pills"></div>
      <div id="duel-loadout-bar" style="display:none;pointer-events:auto;gap:6px;flex-wrap:wrap;background:rgba(16,24,38,0.82);padding:6px 10px;border-radius:12px;border:1px solid rgba(255,255,255,0.16);">
        <button type="button" class="preset-btn duel-wep-btn active" data-wep="vandal">🔫 밴달(AR)</button>
        <button type="button" class="preset-btn duel-wep-btn" data-wep="operator">🎯 오퍼레이터(SR)</button>
        <button type="button" class="preset-btn duel-wep-btn" data-wep="spectre">⚡ 스펙터(SMG)</button>
        <button type="button" class="preset-btn duel-wep-btn" data-wep="sheriff">🤠 셰리프(HG)</button>
        <button type="button" class="preset-btn" id="duel-armor-btn">🛡️ 중갑(50)</button>
      </div>
    </div>
    <div class="btn-group">
      <button class="hud-btn" id="cam-view-btn">👁️ 3인칭</button>
      <button class="hud-btn" id="ingame-profile-btn">🧑 ID·스킨</button>
      <button class="hud-btn" id="ingame-invite-btn">🔗 초대·입장</button>
      <button type="button" class="hud-btn" id="layout-edit-btn">🎛️ 배치 편집</button>
      <button type="button" class="hud-btn" id="layout-reset-btn" style="display:none;">↩️ 기본 위치</button>
      <button class="hud-btn" id="ingame-settings-btn">🎯 감도</button>
      <button class="hud-btn" id="ingame-reset-btn">🔁 다시</button>
      <button class="hud-btn" id="back-lobby-btn">🏠 로비</button>
    </div>
  </div>
  <div id="settings-panel" style="width:300px;">
    <div class="setting-block">
      <div class="setting-label"><span>↔️ 양옆(좌우) 시점 감도</span><span class="accent" id="yaw-sens-label">1.0x</span></div>
      <input type="range" id="yaw-sens-slider" min="0.2" max="2.5" step="0.1" value="1.0" style="width:100%;accent-color:#3898ff;cursor:pointer;" />
      <div class="preset-row">
        <button class="preset-btn" id="invert-x-btn">좌우 반전: OFF</button>
        <button class="preset-btn yaw-preset" data-val="0.7">0.7x</button>
        <button class="preset-btn yaw-preset" data-val="1.6">1.6x</button>
      </div>
    </div>
    <div class="setting-block">
      <div class="setting-label"><span>↕️ 위아래(상하) 시점 감도</span><span class="accent" id="pitch-sens-label">1.0x</span></div>
      <input type="range" id="pitch-sens-slider" min="0.2" max="2.5" step="0.1" value="1.0" style="width:100%;accent-color:#3898ff;cursor:pointer;" />
      <div class="preset-row">
        <button class="preset-btn" id="invert-y-btn">상하 반전: OFF</button>
        <button class="preset-btn pitch-preset" data-val="0.7">0.7x</button>
        <button class="preset-btn pitch-preset" data-val="1.6">1.6x</button>
      </div>
    </div>
    <div class="setting-block">
      <div class="setting-label"><span>⚡ 프레임 최적화(해상도 스케일)</span><span class="accent" id="perf-label">자동</span></div>
      <div class="preset-row">
        <button class="preset-btn perf-preset active" data-mode="auto">자동</button>
        <button class="preset-btn perf-preset" data-mode="high">고화질</button>
        <button class="preset-btn perf-preset" data-mode="eco">저사양(빠름)</button>
      </div>
    </div>
  </div>
  <div id="crosshair"></div>
  <div id="toast">알림</div>
  <div class="touch-controls" id="touch-controls">
    <div id="joystick-zone"><div id="joystick-knob"></div></div>
    <div class="action-pad">
      <button class="pad-btn" id="fire-btn">발사<br />🔫</button>
      <button class="pad-btn" id="jump-btn">점프<br />2단</button>
    </div>
  </div>
  <div class="hud-bottom" id="hud-guide"></div>
  <div id="end-modal">
    <div class="modal-card">
      <h2 id="end-title">게임 종료</h2>
      <p id="end-desc">결과를 확인해 보세요.</p>
      <div class="modal-stats">
        <div class="modal-stat-box"><div class="label" id="stat1-label">기록</div><div class="value" id="stat1-val">0</div></div>
        <div class="modal-stat-box"><div class="label" id="stat2-label">점수</div><div class="value" id="stat2-val">0</div></div>
      </div>
      <div class="modal-btns">
        <button class="modal-btn secondary" id="modal-lobby-btn">로비로</button>
        <button class="modal-btn primary" id="modal-retry-btn">다시 하기</button>
      </div>
    </div>
  </div>
  <div id="profile-modal">
    <div class="studio-card">
      <div class="studio-header"><h2>🧑 내 아이디 & 캐릭터 스킨</h2><button class="chip-btn" id="close-profile-btn">✕ 닫기</button></div>
      <div class="studio-section">
        <label class="studio-label" for="player-nick-input">아이디 / 닉네임 (다른 플레이어 머리 위에 표시)</label>
        <div class="nick-row">
          <input class="nick-input" id="player-nick-input" type="text" maxlength="14" placeholder="닉네임 입력" />
          <button class="invite-btn" id="save-nick-btn">저장</button>
        </div>
      </div>
      <div class="studio-section">
        <span class="studio-label">프리셋 스킨 선택</span>
        <div class="skin-grid" id="skin-preset-grid"></div>
      </div>
      <div class="studio-section">
        <span class="studio-label">커스텀 외형 색상 직접 만들기</span>
        <div class="color-row">
          <label class="color-box"><span>머리</span><input type="color" id="custom-head-color" value="#ffd43b" /></label>
          <label class="color-box"><span>상의</span><input type="color" id="custom-body-color" value="#2b7de9" /></label>
          <label class="color-box"><span>하의</span><input type="color" id="custom-pants-color" value="#47b357" /></label>
        </div>
      </div>
      <div class="studio-section" style="margin-bottom:0;">
        <span class="studio-label">방 코드로 바로 초대/참여하기</span>
        <div class="nick-row">
          <input class="nick-input" id="modal-room-input" type="text" maxlength="16" placeholder="예: BLX-A1B2" style="text-transform:uppercase;" />
          <button class="invite-btn secondary" id="modal-join-room-btn">입장</button>
          <button class="invite-btn" id="modal-copy-link-btn">초대 링크 복사</button>
        </div>
      </div>
    </div>
  </div>
  <script>
    window.__hubBooted = false;
    window.addEventListener('error', function(ev) {
      if (window.__hubBooted) return;
      var msg = (ev && ev.message) ? ev.message : '스크립트 초기화 오류';
      var b = document.getElementById('room-code-display');
      if (b && b.textContent.indexOf('로딩중') !== -1) b.textContent = '방 코드: BLX-READY';
      var s = document.getElementById('invite-status-text');
      if (s) s.textContent = '⚠️ 일부 스크립트 로딩 오류(' + msg + ')가 감지되어 기본 버튼 모드로 전환했습니다.';
    });
    document.addEventListener('DOMContentLoaded', function() {
      setTimeout(function() {
        if (window.__hubBooted) return;
        var codeEl = document.getElementById('room-code-display'), curRoom = 'BLX-READY';
        if (codeEl) {
          var m = codeEl.textContent.match(/BLX-[A-Z0-9_-]+/i);
          if (m) curRoom = m[0].toUpperCase();
          else { curRoom = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase(); codeEl.textContent = '방 코드: ' + curRoom; }
        }
        var linkEl = document.getElementById('drag-invite-link-text');
        if (linkEl) { var base = window.location.href.split('#')[0].split('?')[0]; linkEl.textContent = base + '?room=' + curRoom + '#room=' + curRoom; }
        var profBtn = document.getElementById('lobby-profile-btn'), profModal = document.getElementById('profile-modal'), closeProf = document.getElementById('close-profile-btn');
        if (profBtn && profModal) profBtn.onclick = function() { var ni = document.getElementById('player-nick-input'); if (ni && !ni.value) ni.value = localStorage.getItem('blox_hub_nick') || '플레이어'; profModal.classList.add('open'); };
        if (closeProf && profModal) closeProf.onclick = function() { profModal.classList.remove('open'); };
        var saveNickBtn = document.getElementById('save-nick-btn');
        if (saveNickBtn) saveNickBtn.onclick = function() { var ni = document.getElementById('player-nick-input'); if (ni && ni.value.trim()) { localStorage.setItem('blox_hub_nick', ni.value.trim().slice(0, 14)); alert('닉네임이 저장되었습니다: ' + ni.value.trim().slice(0, 14)); } };
        var setBtn = document.getElementById('lobby-settings-btn'), setPanel = document.getElementById('settings-panel');
        if (setBtn && setPanel) setBtn.onclick = function(e) { e.stopPropagation(); setPanel.classList.toggle('open'); };
        document.querySelectorAll('.play-card-btn').forEach(function(btn) {
          btn.onclick = function() { alert('Three.js 모듈(jsdelivr)을 불러오지 못해 3D 화면이 시작되지 않았습니다. 새로고침해 주세요.'); };
        });
      }, 1800);
    });
  __CLOSE_SCRIPT__
  <script type="importmap">
    { "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js" } }
  __CLOSE_SCRIPT__
  <script>
    (function() {
      var testLink = document.createElement('link');
      testLink.rel = 'modulepreload';
      testLink.href = 'https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js';
      document.head.appendChild(testLink);
    })();
  __CLOSE_SCRIPT__
  <script type="module">
    import * as THREE from 'three';

    const canvas = document.getElementById('game-canvas');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#7cc7ff');
    scene.fog = new THREE.FogExp2('#7cc7ff', 0.006);

    const camera = new THREE.PerspectiveCamera(64, window.innerWidth / window.innerHeight, 0.1, 320);
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.05;

    const hemiLight = new THREE.HemisphereLight('#ffffff', '#4a6b8c', 0.95);
    hemiLight.position.set(0, 50, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight('#fff8e7', 1.4);
    dirLight.position.set(24, 42, 20);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 4;
    dirLight.shadow.camera.far = 140;
    const shadowExtent = 48;
    dirLight.shadow.camera.left = -shadowExtent;
    dirLight.shadow.camera.right = shadowExtent;
    dirLight.shadow.camera.top = shadowExtent;
    dirLight.shadow.camera.bottom = -shadowExtent;
    dirLight.shadow.bias = -0.0006;
    scene.add(dirLight);

    const modeGroup = new THREE.Group();
    scene.add(modeGroup);

    const sharedGeo = {
      box: new THREE.BoxGeometry(1, 1, 1),
      cylinder: new THREE.CylinderGeometry(0.65, 0.65, 0.18, 14),
      octa: new THREE.OctahedronGeometry(0.55, 0),
      bullet: new THREE.SphereGeometry(0.18, 8, 8)
    };
    sharedGeo.cylinder.rotateZ(Math.PI / 2);

    const SKIN_PRESETS = [
      { id: 'classic', name: '클래식 블루', head: '#ffd43b', body: '#2b7de9', pants: '#47b357', style: 'none' },
      { id: 'cyber', name: '사이버 네온', head: '#e3fafc', body: '#15aabf', pants: '#1864ab', style: 'visor' },
      { id: 'crimson', name: '크림슨 닌자', head: '#ffe8cc', body: '#e03131', pants: '#212529', style: 'crown' },
      { id: 'emerald', name: '에메랄드 가디언', head: '#ffd43b', body: '#0ca678', pants: '#2b8a3e', style: 'cape' },
      { id: 'galaxy', name: '갤럭시 퍼플', head: '#f3d9fa', body: '#7950f2', pants: '#3b28cc', style: 'visor' },
      { id: 'gold', name: '골드 챔피언', head: '#fff3bf', body: '#f59f00', pants: '#d9480f', style: 'crown' }
    ];

    function createCharacterMesh(bodyColor = '#2b7de9', pantsColor = '#47b357', headColor = '#ffd43b', skinStyle = 'none') {
      const root = new THREE.Group();
      const torsoMat = new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.45 });
      const pantsMat = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.5 });
      const headMat = new THREE.MeshStandardMaterial({ color: headColor, roughness: 0.35 });
      const faceMat = new THREE.MeshStandardMaterial({ color: '#171e29', roughness: 0.2 });

      const torso = new THREE.Mesh(sharedGeo.box, torsoMat);
      torso.scale.set(1.1, 1.2, 0.6); torso.position.y = 1.65; torso.castShadow = true; root.add(torso);
      const head = new THREE.Mesh(sharedGeo.box, headMat);
      head.scale.set(0.95, 0.95, 0.95); head.position.y = 2.75; head.castShadow = true; root.add(head);

      const eyeL = new THREE.Mesh(sharedGeo.box, faceMat); eyeL.scale.set(0.12, 0.18, 0.06); eyeL.position.set(-0.2, 2.82, 0.48);
      const eyeR = new THREE.Mesh(sharedGeo.box, faceMat); eyeR.scale.set(0.12, 0.18, 0.06); eyeR.position.set(0.2, 2.82, 0.48);
      const mouth = new THREE.Mesh(sharedGeo.box, faceMat); mouth.scale.set(0.44, 0.09, 0.06); mouth.position.set(0, 2.56, 0.48);
      root.add(eyeL, eyeR, mouth);

      const armLPivot = new THREE.Group(); armLPivot.position.set(-0.82, 2.15, 0);
      const armL = new THREE.Mesh(sharedGeo.box, torsoMat); armL.scale.set(0.48, 1.15, 0.52); armL.position.y = -0.48; armL.castShadow = true; armLPivot.add(armL);
      const armRPivot = new THREE.Group(); armRPivot.position.set(0.82, 2.15, 0);
      const armR = new THREE.Mesh(sharedGeo.box, torsoMat); armR.scale.set(0.48, 1.15, 0.52); armR.position.y = -0.48; armR.castShadow = true; armRPivot.add(armR);
      const legLPivot = new THREE.Group(); legLPivot.position.set(-0.28, 1.05, 0);
      const legL = new THREE.Mesh(sharedGeo.box, pantsMat); legL.scale.set(0.5, 1.05, 0.56); legL.position.y = -0.52; legL.castShadow = true; legLPivot.add(legL);
      const legRPivot = new THREE.Group(); legRPivot.position.set(0.28, 1.05, 0);
      const legR = new THREE.Mesh(sharedGeo.box, pantsMat); legR.scale.set(0.5, 1.05, 0.56); legR.position.y = -0.52; legR.castShadow = true; legRPivot.add(legR);

      if (skinStyle === 'visor') {
        const visor = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#22b8cf', emissive: '#1098ad', emissiveIntensity: 0.4, roughness: 0.2 }));
        visor.scale.set(0.98, 0.24, 0.16); visor.position.set(0, 2.82, 0.46); root.add(visor);
      } else if (skinStyle === 'crown') {
        const crown = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#ffd43b', emissive: '#fab005', emissiveIntensity: 0.3, roughness: 0.25 }));
        crown.scale.set(0.76, 0.28, 0.76); crown.position.set(0, 3.36, 0); root.add(crown);
      } else if (skinStyle === 'cape') {
        const cape = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#ff6b6b', roughness: 0.55 }));
        cape.scale.set(0.96, 1.15, 0.12); cape.position.set(0, 1.65, -0.36); root.add(cape);
      }
      root.add(armLPivot, armRPivot, legLPivot, legRPivot);
      return { root, armLPivot, armRPivot, legLPivot, legRPivot };
    }

    function animateCharacterLimbs(charRig, isGrounded, speed, elapsed, dt) {
      if (!isGrounded) {
        charRig.armLPivot.rotation.x = THREE.MathUtils.lerp(charRig.armLPivot.rotation.x, -0.8, 12 * dt);
        charRig.armRPivot.rotation.x = THREE.MathUtils.lerp(charRig.armRPivot.rotation.x, -0.8, 12 * dt);
        charRig.legLPivot.rotation.x = THREE.MathUtils.lerp(charRig.legLPivot.rotation.x, 0.45, 12 * dt);
        charRig.legRPivot.rotation.x = THREE.MathUtils.lerp(charRig.legRPivot.rotation.x, -0.35, 12 * dt);
      } else if (speed > 0.6) {
        const swing = Math.sin(elapsed * 14) * 0.72;
        charRig.legLPivot.rotation.x = swing; charRig.legRPivot.rotation.x = -swing;
        charRig.armLPivot.rotation.x = -swing * 0.75; charRig.armRPivot.rotation.x = swing * 0.75;
      } else {
        charRig.legLPivot.rotation.x = THREE.MathUtils.lerp(charRig.legLPivot.rotation.x, 0, 12 * dt);
        charRig.legRPivot.rotation.x = THREE.MathUtils.lerp(charRig.legRPivot.rotation.x, 0, 12 * dt);
        charRig.armLPivot.rotation.x = THREE.MathUtils.lerp(charRig.armLPivot.rotation.x, 0, 12 * dt);
        charRig.armRPivot.rotation.x = THREE.MathUtils.lerp(charRig.armRPivot.rotation.x, 0, 12 * dt);
      }
    }

    const lobbyScreen = document.getElementById('lobby-screen');
    const gameHud = document.getElementById('game-hud');
    const statPills = document.getElementById('stat-pills');
    const touchControls = document.getElementById('touch-controls');
    const hudGuide = document.getElementById('hud-guide');
    const crosshair = document.getElementById('crosshair');
    const fireBtn = document.getElementById('fire-btn');
    const jumpBtn = document.getElementById('jump-btn');
    const toastEl = document.getElementById('toast');
    const endModal = document.getElementById('end-modal');
    const settingsPanel = document.getElementById('settings-panel');
    const perfLabel = document.getElementById('perf-label');
    const yawSensSlider = document.getElementById('yaw-sens-slider');
    const pitchSensSlider = document.getElementById('pitch-sens-slider');
    const yawSensLabel = document.getElementById('yaw-sens-label');
    const pitchSensLabel = document.getElementById('pitch-sens-label');
    const invertXBtn = document.getElementById('invert-x-btn');
    const invertYBtn = document.getElementById('invert-y-btn');

    let yawSensitivity = THREE.MathUtils.clamp(parseFloat(localStorage.getItem('blox_hub_yaw_sens') || localStorage.getItem('blox_hub_sens') || '1.0'), 0.2, 2.5);
    let pitchSensitivity = THREE.MathUtils.clamp(parseFloat(localStorage.getItem('blox_hub_pitch_sens') || localStorage.getItem('blox_hub_sens') || '1.0'), 0.2, 2.5);
    let invertX = localStorage.getItem('blox_hub_inv_x') === '1';
    let invertY = localStorage.getItem('blox_hub_inv_y') === '1';
    let perfMode = localStorage.getItem('blox_hub_perf') || 'auto';

    function applyYawSensitivity(val) {
      yawSensitivity = THREE.MathUtils.clamp(Number(val), 0.2, 2.5);
      yawSensSlider.value = yawSensitivity.toFixed(1);
      yawSensLabel.textContent = `${yawSensitivity.toFixed(1)}x`;
      localStorage.setItem('blox_hub_yaw_sens', yawSensitivity.toFixed(1));
    }
    function applyPitchSensitivity(val) {
      pitchSensitivity = THREE.MathUtils.clamp(Number(val), 0.2, 2.5);
      pitchSensSlider.value = pitchSensitivity.toFixed(1);
      pitchSensLabel.textContent = `${pitchSensitivity.toFixed(1)}x`;
      localStorage.setItem('blox_hub_pitch_sens', pitchSensitivity.toFixed(1));
    }
    function applyInvertButtons() {
      invertXBtn.textContent = `좌우 반전: ${invertX ? 'ON' : 'OFF'}`;
      invertXBtn.classList.toggle('active', invertX);
      invertYBtn.textContent = `상하 반전: ${invertY ? 'ON' : 'OFF'}`;
      invertYBtn.classList.toggle('active', invertY);
      localStorage.setItem('blox_hub_inv_x', invertX ? '1' : '0');
      localStorage.setItem('blox_hub_inv_y', invertY ? '1' : '0');
    }
    function applyPerformanceMode(mode) {
      perfMode = ['auto', 'high', 'eco'].includes(mode) ? mode : 'auto';
      localStorage.setItem('blox_hub_perf', perfMode);
      const labelMap = { auto: '자동', high: '고화질', eco: '저사양(빠름)' };
      perfLabel.textContent = labelMap[perfMode];
      if (perfMode === 'eco') { renderer.setPixelRatio(1); renderer.shadowMap.enabled = false; }
      else if (perfMode === 'high') { renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); renderer.shadowMap.enabled = true; }
      else { renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); renderer.shadowMap.enabled = true; }
      renderer.shadowMap.needsUpdate = true;
      document.querySelectorAll('.perf-preset').forEach(b => b.classList.toggle('active', b.dataset.mode === perfMode));
    }
    applyYawSensitivity(yawSensitivity); applyPitchSensitivity(pitchSensitivity); applyInvertButtons(); applyPerformanceMode(perfMode);

    let toastTimer = null;
    function showToast(msg) {
      toastEl.textContent = msg; toastEl.classList.add('show');
      clearTimeout(toastTimer); toastTimer = setTimeout(() => toastEl.classList.remove('show'), 1600);
    }
    function openEndModal(title, desc, s1Label, s1Val, s2Label, s2Val) {
      document.getElementById('end-title').textContent = title;
      document.getElementById('end-desc').textContent = desc;
      document.getElementById('stat1-label').textContent = s1Label;
      document.getElementById('stat1-val').textContent = s1Val;
      document.getElementById('stat2-label').textContent = s2Label;
      document.getElementById('stat2-val').textContent = s2Val;
      endModal.classList.add('active');
    }

    let activeGame = null, isGameEnded = false, isFirstPerson = false;
    const camViewBtn = document.getElementById('cam-view-btn');
    function updateCamViewButton() { if (camViewBtn) camViewBtn.textContent = isFirstPerson ? '👁️ 1인칭' : '👁️ 3인칭'; }
    function toggleCameraPerspective() {
      isFirstPerson = !isFirstPerson; updateCamViewButton();
      if (activeGame === 'obby' && obby.char) obby.char.root.visible = !isFirstPerson;
      else if (activeGame === 'survival' && survival.char) survival.char.root.visible = !isFirstPerson;
      else if (activeGame === 'simulator' && sim.char) sim.char.root.visible = !isFirstPerson;
      showToast(isFirstPerson ? '👁️ 1인칭 시점으로 전환했습니다' : '👁️ 3인칭 시점으로 전환했습니다');
    }
    camViewBtn.addEventListener('click', (e) => { e.stopPropagation(); toggleCameraPerspective(); });

    const peerId = 'P-' + Math.random().toString(36).substring(2, 6).toUpperCase();
    let playerProfile = {
      nick: localStorage.getItem('blox_hub_nick') || ('플레이어_' + peerId.slice(-4)),
      skinId: localStorage.getItem('blox_hub_skin_id') || 'classic',
      head: localStorage.getItem('blox_hub_head') || '#ffd43b',
      body: localStorage.getItem('blox_hub_body') || '#2b7de9',
      pants: localStorage.getItem('blox_hub_pants') || '#47b357',
      style: localStorage.getItem('blox_hub_style') || 'none'
    };
    function getMyCharColors() { return { body: playerProfile.body, pants: playerProfile.pants, head: playerProfile.head, style: playerProfile.style }; }
    function rebuildLocalCharacters() {
      const c = getMyCharColors();
      const swapChar = (obj) => {
        if (!obj || !obj.char) return;
        const prevPos = obj.char.root.position.clone(), prevYaw = obj.char.root.rotation.y;
        modeGroup.remove(obj.char.root);
        obj.char = createCharacterMesh(c.body, c.pants, c.head, c.style);
        obj.char.root.position.copy(prevPos); obj.char.root.rotation.y = prevYaw;
        obj.char.root.visible = !isFirstPerson; modeGroup.add(obj.char.root);
      };
      if (activeGame === 'obby') swapChar(obby);
      else if (activeGame === 'survival') swapChar(survival);
      else if (activeGame === 'simulator') swapChar(sim);
    }

    function getOrCreateRoomCode() {
      const sp = new URLSearchParams(window.location.search || ''), qRoom = sp.get('room');
      if (qRoom && /^[A-Za-z0-9_-]{3,16}$/.test(qRoom)) return qRoom.toUpperCase();
      const match = (window.location.hash || '').match(/room=([A-Za-z0-9_-]{3,16})/);
      if (match && match[1]) return match[1].toUpperCase();
      const generated = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase();
      try { history.replaceState(null, '', '?room=' + generated + '#room=' + generated); } catch (_) {}
      return generated;
    }

    let roomCode = getOrCreateRoomCode(), netChannel = null;
    const remotePlayers = new Map();

    function makeNameSprite(labelText) {
      const c = document.createElement('canvas'); c.width = 256; c.height = 64;
      const g = c.getContext('2d');
      g.fillStyle = 'rgba(15, 23, 42, 0.78)'; g.beginPath(); g.roundRect(12, 10, 232, 44, 14); g.fill();
      g.strokeStyle = 'rgba(105, 226, 255, 0.65)'; g.lineWidth = 3; g.stroke();
      g.fillStyle = '#ffffff'; g.font = 'bold 22px sans-serif'; g.textAlign = 'center'; g.textBaseline = 'middle';
      g.fillText(labelText, 128, 33);
      const tex = new THREE.CanvasTexture(c);
      const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false }));
      sprite.scale.set(2.8, 0.7, 1); sprite.position.set(0, 3.65, 0); return sprite;
    }

    function ensureRemoteRig(id, nick, appearance = {}) {
      const body = appearance.body || '#ff922b', pants = appearance.pants || '#20c997', head = appearance.head || '#ffe066', style = appearance.style || 'none';
      const appKey = `${nick || id}|${body}|${pants}|${head}|${style}`;
      let entry = remotePlayers.get(id);
      if (!entry) {
        const rig = createCharacterMesh(body, pants, head, style), tag = makeNameSprite(nick || id);
        rig.root.add(tag); if (activeGame) modeGroup.add(rig.root);
        entry = { rig, tag, nick: nick || id, appKey, pos: new THREE.Vector3(0,0,0), yaw: 0, mode: activeGame || 'obby', lastSeen: performance.now(), speed: 0, grounded: true };
        remotePlayers.set(id, entry);
      } else {
        if (entry.appKey !== appKey) {
          const prevPos = entry.rig.root.position.clone(), prevYaw = entry.rig.root.rotation.y;
          if (entry.rig.root.parent) entry.rig.root.parent.remove(entry.rig.root);
          const rig = createCharacterMesh(body, pants, head, style), tag = makeNameSprite(nick || id);
          rig.root.add(tag); rig.root.position.copy(prevPos); rig.root.rotation.y = prevYaw;
          if (activeGame) modeGroup.add(rig.root);
          entry.rig = rig; entry.tag = tag; entry.nick = nick || id; entry.appKey = appKey;
        } else if (!entry.rig.root.parent && activeGame) modeGroup.add(entry.rig.root);
      }
      entry.lastSeen = performance.now(); return entry;
    }

    function clearRemoteRigsFromModeGroup() {
      for (const entry of remotePlayers.values()) if (entry.rig.root.parent === modeGroup) modeGroup.remove(entry.rig.root);
    }

    function refreshRoomUI() {
      const codeEl = document.getElementById('room-code-display'), badgeEl = document.getElementById('lobby-player-badge'), statusEl = document.getElementById('invite-status-text');
      const now = performance.now(); let activeCount = 1;
      for (const [id, p] of remotePlayers.entries()) {
        if (now - p.lastSeen > 5000) { if (p.rig.root.parent) p.rig.root.parent.remove(p.rig.root); remotePlayers.delete(id); }
        else if (p.mode === (activeGame || p.mode)) activeCount++;
      }
      if (codeEl) codeEl.textContent = `방 코드: ${roomCode}`;
      if (badgeEl) badgeEl.textContent = `👥 접속 인원: ${activeCount}명`;
      if (statusEl) statusEl.textContent = activeCount > 1
        ? `현재 ${activeCount}명이 ${roomCode} 방에서 함께 접속 중입니다!`
        : `초대 링크를 친구에게 보내면 같은 방(${roomCode})에서 실시간 위치를 공유하며 함께 플레이할 수 있어요.`;
    }

    let sbSocket = null, sbJoined = false, sbHeartbeatTimer = null;
    function normalizeSupabaseUrl(raw) {
      let u = String(raw || '').trim(); if (!u) return '';
      if (/^[a-z0-9-]{12,40}$/i.test(u)) u = 'https://' + u + '.supabase.co';
      else if (!/^https?:\/\//i.test(u)) u = 'https://' + u;
      return u.replace(/^http:\/\//i, 'https://').replace(/\/+$/, '');
    }
    function sendRealtimePayload(payload) {
      if (netChannel) { try { netChannel.postMessage(payload); } catch (_) {} }
      if (sbSocket && sbSocket.readyState === WebSocket.OPEN && sbJoined) {
        try { sbSocket.send(JSON.stringify({ topic: 'realtime:room-' + roomCode, event: 'broadcast', payload: { type: 'player_sync', event: payload.type, payload }, ref: String(Date.now()) })); } catch (_) {}
      }
    }
    function handleIncomingPeerPayload(msg) {
      if (!msg || msg.peerId === peerId || msg.roomCode !== roomCode) return;
      if (msg.type === 'state') {
        const entry = ensureRemoteRig(msg.peerId, msg.nick, msg.appearance);
        const prevX = entry.pos.x, prevZ = entry.pos.z;
        entry.pos.set(msg.x, msg.y, msg.z); entry.yaw = msg.yaw; entry.mode = msg.mode;
        entry.grounded = msg.grounded !== false; entry.speed = Math.hypot(entry.pos.x - prevX, entry.pos.z - prevZ) * 18;
        refreshRoomUI();
      } else if (msg.type === 'bye') {
        const ex = remotePlayers.get(msg.peerId);
        if (ex && ex.rig.root.parent) ex.rig.root.parent.remove(ex.rig.root);
        remotePlayers.delete(msg.peerId); refreshRoomUI();
      }
    }
    function connectSupabaseRoom(isUserClick = false) {
      if (sbHeartbeatTimer) { clearInterval(sbHeartbeatTimer); sbHeartbeatTimer = null; }
      if (sbSocket) { try { sbSocket.close(); } catch (_) {} sbSocket = null; }
      sbJoined = false;
      const urlEl = document.getElementById('supabase-url-input'), keyEl = document.getElementById('supabase-key-input'), statusBadge = document.getElementById('supabase-sync-status');
      const cleanUrl = normalizeSupabaseUrl(urlEl ? urlEl.value : ''), cleanKey = (keyEl ? keyEl.value : '').trim();
      if (!cleanUrl || !cleanKey) {
        if (statusBadge) statusBadge.textContent = '동기화: 같은 기기 탭';
        if (isUserClick) showToast('⚠️ Supabase URL과 Key를 입력해 주세요');
        return;
      }
      const wsBase = cleanUrl.replace(/^https:\/\//, 'wss://') + '/realtime/v1/websocket?apikey=' + encodeURIComponent(cleanKey) + '&vsn=1.0.0';
      if (statusBadge) statusBadge.textContent = '동기화: 서버 연결중...';
      try {
        let hbCount = 1; sbSocket = new WebSocket(wsBase);
        sbSocket.onopen = () => {
          sbJoined = true;
          sbSocket.send(JSON.stringify({ topic: 'realtime:room-' + roomCode, event: 'phx_join', payload: { config: { broadcast: { self: false, ack: false } } }, ref: 'join-' + roomCode }));
          sbHeartbeatTimer = setInterval(() => {
            if (sbSocket && sbSocket.readyState === WebSocket.OPEN) sbSocket.send(JSON.stringify({ topic: 'phoenix', event: 'heartbeat', payload: {}, ref: 'hb-' + (hbCount++) }));
          }, 25000);
          if (statusBadge) { statusBadge.textContent = '동기화: 🌐 원격 실시간 ON'; statusBadge.style.color = '#63e6be'; }
          broadcastPlayerState(); if (isUserClick) showToast('🌐 실시간 서버에 연결되었습니다!');
        };
        sbSocket.onmessage = (ev) => {
          try { const data = JSON.parse(ev.data); if (data && data.event === 'broadcast' && data.payload) handleIncomingPeerPayload(data.payload.payload || data.payload); } catch (_) {}
        };
        sbSocket.onclose = () => { sbJoined = false; if (statusBadge) { statusBadge.textContent = '동기화: 같은 기기 탭'; statusBadge.style.color = '#69e2ff'; } };
        sbSocket.onerror = () => { sbJoined = false; if (statusBadge) { statusBadge.textContent = '동기화: 연결 실패(로컬만)'; statusBadge.style.color = '#69e2ff'; } if (isUserClick) showToast('⚠️ 실시간 서버 연결에 실패했습니다'); };
      } catch (_) { sbJoined = false; if (statusBadge) { statusBadge.textContent = '동기화: 같은 기기 탭'; statusBadge.style.color = '#69e2ff'; } }
    }
    function connectRoomChannel() {
      if (netChannel) { try { netChannel.close(); } catch (_) {} }
      remotePlayers.clear();
      if ('BroadcastChannel' in window) { netChannel = new BroadcastChannel('blox_arcade_room_' + roomCode); netChannel.onmessage = (ev) => handleIncomingPeerPayload(ev.data); }
      connectSupabaseRoom(false); refreshRoomUI();
    }
    function getCurrentPlayerPose() {
      if (activeGame === 'obby') return { pos: obby.pos, yaw: obby.yaw, grounded: obby.grounded };
      if (activeGame === 'shooter') return { pos: new THREE.Vector3(shooter.pos.x, shooter.pos.y - 2.2, shooter.pos.z), yaw: camYaw, grounded: shooter.grounded };
      if (activeGame === 'survival') return { pos: survival.pos, yaw: survival.yaw, grounded: true };
      if (activeGame === 'simulator') return { pos: sim.pos, yaw: sim.yaw, grounded: true };
      if (activeGame === 'duel1v1') return { pos: new THREE.Vector3(duel.pos.x, duel.pos.y - 2.2, duel.pos.z), yaw: camYaw, grounded: duel.grounded };
      if (activeGame === 'racing') return { pos: racing.pos, yaw: racing.yaw, grounded: racing.grounded };
      return { pos: new THREE.Vector3(0,0,0), yaw: 0, grounded: true };
    }
    function broadcastPlayerState() {
      const pose = getCurrentPlayerPose();
      sendRealtimePayload({ type: 'state', roomCode, peerId, nick: playerProfile.nick, appearance: getMyCharColors(), mode: activeGame || 'lobby', x: pose.pos.x, y: pose.pos.y, z: pose.pos.z, yaw: pose.yaw, grounded: pose.grounded });
    }
    function updateRemotePlayers(dt, elapsed) {
      if (!activeGame) return;
      const now = performance.now();
      for (const [id, entry] of remotePlayers.entries()) {
        if (now - entry.lastSeen > 5000) { if (entry.rig.root.parent) entry.rig.root.parent.remove(entry.rig.root); remotePlayers.delete(id); continue; }
        const sameMode = entry.mode === activeGame; entry.rig.root.visible = sameMode; if (!sameMode) continue;
        if (!entry.rig.root.parent) modeGroup.add(entry.rig.root);
        entry.rig.root.position.lerp(entry.pos, Math.min(1, 14 * dt)); entry.rig.root.rotation.y = entry.yaw;
        animateCharacterLimbs(entry.rig, entry.grounded, entry.speed, elapsed, dt);
        entry.speed = THREE.MathUtils.lerp(entry.speed, 0, Math.min(1, 8 * dt));
      }
    }
    function applyCameraPerspective(targetVec, thirdPersonDist, firstPersonEyeY) {
      if (isFirstPerson) {
        const eyePos = new THREE.Vector3(targetVec.x, firstPersonEyeY, targetVec.z);
        camera.position.copy(eyePos);
        const lookDir = new THREE.Vector3(-Math.sin(camYaw) * Math.cos(camPitch), Math.sin(camPitch), -Math.cos(camYaw) * Math.cos(camPitch));
        camera.lookAt(eyePos.clone().add(lookDir));
      } else {
        const hDist = Math.cos(camPitch) * thirdPersonDist, vDist = Math.sin(camPitch) * thirdPersonDist;
        camera.position.lerp(new THREE.Vector3(targetVec.x + Math.sin(camYaw) * hDist, targetVec.y + vDist, targetVec.z + Math.cos(camYaw) * hDist), 0.22);
        camera.lookAt(targetVec);
      }
    }
    function joinSpecificRoom(codeInput) {
      const clean = String(codeInput || '').trim().toUpperCase().replace(/[^A-Z0-9_-]/g, '');
      if (clean.length < 3) { showToast('⚠️ 3자 이상의 방 코드를 입력해 주세요'); return; }
      if (netChannel) { try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {} }
      roomCode = clean.slice(0, 16);
      try { history.replaceState(null, '', `?room=${roomCode}#room=${roomCode}`); } catch (_) {}
      connectRoomChannel(); broadcastPlayerState(); showToast(`🚪 ${roomCode} 방에 입장했습니다`);
    }

    const sbUrlInput = document.getElementById('supabase-url-input'), sbKeyInput = document.getElementById('supabase-key-input');
    const sbSyncStatus = document.getElementById('supabase-sync-status'), connectSbBtn = document.getElementById('connect-supabase-btn');
    const DEFAULT_SB_URL = 'https://udxrdaczdvippxxzjwlo.supabase.co', DEFAULT_SB_KEY = 'sb_publishable_yzzYqPH_0lEF507aJRdIFA_5EL9hdvA';
    if (sbUrlInput && sbKeyInput) {
      sbUrlInput.value = localStorage.getItem('blox_sb_url') || DEFAULT_SB_URL;
      sbKeyInput.value = localStorage.getItem('blox_sb_key') || DEFAULT_SB_KEY;
      if (sbUrlInput.value.trim() && sbKeyInput.value.trim() && sbSyncStatus) sbSyncStatus.textContent = '동기화: Supabase 설정됨';
    }
    function showManualCopyModal(textToCopy, label) {
      let modal = document.getElementById('manual-copy-modal');
      if (!modal) {
        modal = document.createElement('div'); modal.id = 'manual-copy-modal';
        modal.style.cssText = 'position:fixed;inset:0;background:rgba(8,14,24,0.78);backdrop-filter:blur(6px);display:flex;align-items:center;justify-content:center;z-index:80;padding:16px;';
        modal.innerHTML = `<div style="background:#132038;color:#fff;border:1px solid rgba(255,255,255,0.2);border-radius:18px;padding:20px;width:min(92vw,440px);box-shadow:0 20px 50px rgba(0,0,0,0.45);"><div style="font-size:15px;font-weight:900;margin-bottom:8px;" id="manual-copy-title">📋 값 복사하기</div><div style="font-size:12px;color:#b4c5de;margin-bottom:10px;">브라우저 보안 정책으로 자동 복사가 막힌 경우 아래 칸을 길게 눌러 복사해 주세요.</div><input id="manual-copy-input" type="text" readonly style="width:100%;background:#0b1220;color:#69e2ff;border:1px solid rgba(105,226,255,0.5);border-radius:10px;padding:10px 12px;font-size:13px;font-weight:700;user-select:text;-webkit-user-select:text;margin-bottom:12px;" /><div style="display:flex;gap:8px;justify-content:flex-end;"><button type="button" id="manual-copy-select-btn" class="invite-btn secondary">전체 선택</button><button type="button" id="manual-copy-close-btn" class="invite-btn">닫기</button></div></div>`;
        document.body.appendChild(modal);
        document.getElementById('manual-copy-select-btn').addEventListener('click', () => {
          const inp = document.getElementById('manual-copy-input'); inp.focus(); inp.select(); inp.setSelectionRange(0, inp.value.length);
          try { document.execCommand('copy'); showToast('📋 선택 및 복사 시도 완료'); } catch (_) {}
        });
        document.getElementById('manual-copy-close-btn').addEventListener('click', () => { modal.style.display = 'none'; });
      }
      document.getElementById('manual-copy-title').textContent = `📋 ${label} 복사하기`;
      const inp = document.getElementById('manual-copy-input'); inp.value = textToCopy; modal.style.display = 'flex';
      setTimeout(() => { inp.focus(); inp.select(); inp.setSelectionRange(0, inp.value.length); }, 40);
    }
    async function copyTextHelper(textToCopy, label) {
      let copied = false;
      try { if (navigator.clipboard && navigator.clipboard.writeText && window.isSecureContext) { await navigator.clipboard.writeText(textToCopy); copied = true; } } catch (_) { copied = false; }
      if (!copied) {
        try {
          const ta = document.createElement('textarea'); ta.value = textToCopy; ta.setAttribute('readonly', '');
          ta.style.position = 'fixed'; ta.style.top = '0'; ta.style.left = '0'; ta.style.opacity = '0.01';
          document.body.appendChild(ta); ta.focus(); ta.select(); ta.setSelectionRange(0, ta.value.length);
          copied = document.execCommand('copy'); document.body.removeChild(ta);
        } catch (_) { copied = false; }
      }
      if (copied) showToast(`📋 ${label} 복사 완료!`);
      else { showToast(`⚠️ 자동 복사가 차단되어 복사 창을 열었습니다`); showManualCopyModal(textToCopy, label); }
    }
    if (connectSbBtn) {
      connectSbBtn.addEventListener('click', (e) => {
        e.preventDefault(); e.stopPropagation();
        const u = normalizeSupabaseUrl(sbUrlInput ? sbUrlInput.value : ''), k = (sbKeyInput ? sbKeyInput.value : '').trim();
        if (sbUrlInput && u) sbUrlInput.value = u;
        localStorage.setItem('blox_sb_url', u); localStorage.setItem('blox_sb_key', k); connectSupabaseRoom(true);
      });
    }
    async function copyInviteLink() {
      const shareUrl = `${window.location.origin}${window.location.pathname}?room=${roomCode}#room=${roomCode}`;
      await copyTextHelper(shareUrl, `초대 링크(${roomCode})`);
    }
    function createNewRoom() {
      if (netChannel) { try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {} }
      roomCode = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase();
      try { history.replaceState(null, '', `?room=${roomCode}#room=${roomCode}`); } catch (_) {}
      connectRoomChannel(); broadcastPlayerState(); showToast(`🔄 새 멀티플레이 방 생성됨 (${roomCode})`);
    }

    const profileModal = document.getElementById('profile-modal'), nickInputEl = document.getElementById('player-nick-input');
    const headColorEl = document.getElementById('custom-head-color'), bodyColorEl = document.getElementById('custom-body-color');
    const pantsColorEl = document.getElementById('custom-pants-color'), skinPresetGrid = document.getElementById('skin-preset-grid');
    function syncProfileUI() {
      nickInputEl.value = playerProfile.nick; headColorEl.value = playerProfile.head; bodyColorEl.value = playerProfile.body; pantsColorEl.value = playerProfile.pants;
      document.getElementById('room-join-input').value = roomCode; document.getElementById('modal-room-input').value = roomCode;
      skinPresetGrid.innerHTML = '';
      for (const sk of SKIN_PRESETS) {
        const btn = document.createElement('button'); btn.type = 'button';
        btn.className = 'skin-btn' + (playerProfile.skinId === sk.id ? ' active' : '');
        btn.innerHTML = `<span class="skin-dot" style="background:${sk.body};"></span><span>${sk.name}</span>`;
        btn.addEventListener('click', () => {
          playerProfile.skinId = sk.id; playerProfile.head = sk.head; playerProfile.body = sk.body; playerProfile.pants = sk.pants; playerProfile.style = sk.style;
          localStorage.setItem('blox_hub_skin_id', sk.id); localStorage.setItem('blox_hub_head', sk.head); localStorage.setItem('blox_hub_body', sk.body);
          localStorage.setItem('blox_hub_pants', sk.pants); localStorage.setItem('blox_hub_style', sk.style);
          syncProfileUI(); rebuildLocalCharacters(); broadcastPlayerState(); showToast(`🎨 ${sk.name} 스킨 적용됨`);
        });
        skinPresetGrid.appendChild(btn);
      }
    }
    function openProfileModal(e) { if (e) e.stopPropagation(); settingsPanel.classList.remove('open'); syncProfileUI(); profileModal.classList.add('open'); }
    document.getElementById('lobby-profile-btn').addEventListener('click', openProfileModal);
    document.getElementById('ingame-profile-btn').addEventListener('click', openProfileModal);
    document.getElementById('close-profile-btn').addEventListener('click', () => profileModal.classList.remove('open'));
    document.getElementById('save-nick-btn').addEventListener('click', () => {
      const cleaned = nickInputEl.value.trim().slice(0, 14);
      if (!cleaned) { showToast('⚠️ 닉네임을 입력해 주세요'); return; }
      playerProfile.nick = cleaned; localStorage.setItem('blox_hub_nick', cleaned);
      broadcastPlayerState(); showToast(`✅ 아이디가 "${cleaned}"(으)로 변경되었습니다`);
    });
    const onCustomColorChange = () => {
      playerProfile.skinId = 'custom'; playerProfile.head = headColorEl.value; playerProfile.body = bodyColorEl.value; playerProfile.pants = pantsColorEl.value; playerProfile.style = 'none';
      localStorage.setItem('blox_hub_skin_id', 'custom'); localStorage.setItem('blox_hub_head', playerProfile.head);
      localStorage.setItem('blox_hub_body', playerProfile.body); localStorage.setItem('blox_hub_pants', playerProfile.pants); localStorage.setItem('blox_hub_style', 'none');
      syncProfileUI(); rebuildLocalCharacters(); broadcastPlayerState();
    };
    headColorEl.addEventListener('input', onCustomColorChange); bodyColorEl.addEventListener('input', onCustomColorChange); pantsColorEl.addEventListener('input', onCustomColorChange);
    document.getElementById('join-room-btn').addEventListener('click', () => joinSpecificRoom(document.getElementById('room-join-input').value));
    document.getElementById('modal-join-room-btn').addEventListener('click', () => joinSpecificRoom(document.getElementById('modal-room-input').value));
    document.getElementById('modal-copy-link-btn').addEventListener('click', copyInviteLink);
    window.addEventListener('hashchange', () => { const nextCode = getOrCreateRoomCode(); if (nextCode !== roomCode) { roomCode = nextCode; connectRoomChannel(); showToast(`👥 초대 방(${roomCode})에 접속했습니다`); } });
    window.addEventListener('beforeunload', () => { if (netChannel) { try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {} } });

    let camYaw = 0, camPitch = 0.34, lookPointerId = null, prevLookPointer = { x: 0, y: 0 }, lookMovedDist = 0;
    let joyPointerId = null, joyVec = { x: 0, y: 0 };
    const keys = {}, joystickZone = document.getElementById('joystick-zone'), joystickKnob = document.getElementById('joystick-knob');

    function updateJoystick(clientX, clientY) {
      const rect = joystickZone.getBoundingClientRect(), cx = rect.left + rect.width * 0.5, cy = rect.top + rect.height * 0.5, maxR = rect.width * 0.36;
      let dx = clientX - cx, dy = clientY - cy; const d = Math.hypot(dx, dy);
      if (d > maxR) { dx = (dx / d) * maxR; dy = (dy / d) * maxR; }
      joystickKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
      joyVec.x = dx / maxR; joyVec.y = dy / maxR;
    }
    function resetJoystick() { joyPointerId = null; joyVec.x = 0; joyVec.y = 0; joystickKnob.style.transform = 'translate(-50%, -50%)'; }
    joystickZone.addEventListener('pointerdown', (e) => { e.stopPropagation(); joyPointerId = e.pointerId; try { joystickZone.setPointerCapture(e.pointerId); } catch (_) {} updateJoystick(e.clientX, e.clientY); });
    joystickZone.addEventListener('pointermove', (e) => { e.stopPropagation(); if (e.pointerId === joyPointerId) updateJoystick(e.clientX, e.clientY); });
    joystickZone.addEventListener('pointerup', (e) => { e.stopPropagation(); if (e.pointerId === joyPointerId) resetJoystick(); });
    joystickZone.addEventListener('pointercancel', (e) => { e.stopPropagation(); if (e.pointerId === joyPointerId) resetJoystick(); });

    canvas.addEventListener('pointerdown', (e) => {
      settingsPanel.classList.remove('open');
      if (!activeGame || isGameEnded || lookPointerId !== null) return;
      lookPointerId = e.pointerId; prevLookPointer = { x: e.clientX, y: e.clientY }; lookMovedDist = 0;
      try { canvas.setPointerCapture(e.pointerId); } catch (_) {}
    });
    canvas.addEventListener('pointermove', (e) => {
      if (e.pointerId !== lookPointerId) return;
      const dx = e.clientX - prevLookPointer.x, dy = e.clientY - prevLookPointer.y;
      prevLookPointer = { x: e.clientX, y: e.clientY }; lookMovedDist += Math.hypot(dx, dy);
      camYaw += dx * 0.0068 * yawSensitivity * (invertX ? 1 : -1);
      const pitchMin = (activeGame === 'shooter' || activeGame === 'duel1v1' || isFirstPerson) ? -0.75 : 0.08;
      const pitchMax = (activeGame === 'shooter' || activeGame === 'duel1v1' || isFirstPerson) ? 0.85 : 1.15;
      camPitch = THREE.MathUtils.clamp(camPitch + dy * 0.0062 * pitchSensitivity * (invertY ? 1 : -1), pitchMin, pitchMax);
    });
    canvas.addEventListener('pointerup', (e) => {
      if (e.pointerId === lookPointerId) {
        if ((activeGame === 'shooter' || activeGame === 'duel1v1') && lookMovedDist < 10 && !isGameEnded) shootBullet();
        lookPointerId = null;
      }
    });
    canvas.addEventListener('pointercancel', (e) => { if (e.pointerId === lookPointerId) lookPointerId = null; });

    window.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      if (!activeGame || isGameEnded) return;
      if (e.code === 'Space') { e.preventDefault(); handleJumpAction(); }
      if (e.code === 'KeyF' && (activeGame === 'shooter' || activeGame === 'duel1v1')) shootBullet();
      if (activeGame === 'duel1v1' && !isGameEnded) {
        if (e.code === 'Digit1') { duel.weapon = 'vandal'; syncDuelLoadoutUI(); showToast('🔫 밴달(AR) 장착'); }
        if (e.code === 'Digit2') { duel.weapon = 'operator'; syncDuelLoadoutUI(); showToast('🎯 오퍼레이터(SR) 장착'); }
        if (e.code === 'Digit3') { duel.weapon = 'spectre'; syncDuelLoadoutUI(); showToast('⚡ 스펙터(SMG) 장착'); }
        if (e.code === 'Digit4') { duel.weapon = 'sheriff'; syncDuelLoadoutUI(); showToast('🤠 셰리프(HG) 장착'); }
        if (e.code === 'KeyG') applyDuelArmor(duel.armorTier === 'heavy' ? 'light' : 'heavy');
      }
    });
    window.addEventListener('keyup', (e) => { keys[e.code] = false; });

    const LAYOUT_STORAGE_KEY = 'blox_hub_control_layout_v1';
    const DEFAULT_LAYOUT = { joystick: { leftPct: 6, topPct: 70 }, fire: { leftPct: 73, topPct: 76 }, jump: { leftPct: 86, topPct: 76 } };
    let controlLayout = loadControlLayout(), isLayoutEditing = false, dragTargetKey = null, dragPointerId = null, dragOffset = { x: 0, y: 0 };

    function loadControlLayout() {
      try {
        const raw = localStorage.getItem(LAYOUT_STORAGE_KEY);
        if (!raw) return { joystick: { ...DEFAULT_LAYOUT.joystick }, fire: { ...DEFAULT_LAYOUT.fire }, jump: { ...DEFAULT_LAYOUT.jump } };
        const p = JSON.parse(raw);
        return { joystick: p.joystick || { ...DEFAULT_LAYOUT.joystick }, fire: p.fire || { ...DEFAULT_LAYOUT.fire }, jump: p.jump || { ...DEFAULT_LAYOUT.jump } };
      } catch (_) { return { joystick: { ...DEFAULT_LAYOUT.joystick }, fire: { ...DEFAULT_LAYOUT.fire }, jump: { ...DEFAULT_LAYOUT.jump } }; }
    }
    function saveControlLayout() { try { localStorage.setItem(LAYOUT_STORAGE_KEY, JSON.stringify(controlLayout)); } catch (_) {} }
    function getControlElement(key) { return key === 'joystick' ? joystickZone : key === 'fire' ? fireBtn : key === 'jump' ? jumpBtn : null; }
    function applyControlPositions() {
      const vw = window.innerWidth, vh = window.innerHeight;
      for (const key of ['joystick', 'fire', 'jump']) {
        const el = getControlElement(key), pos = controlLayout[key]; if (!el || !pos) continue;
        el.style.position = 'fixed'; el.style.right = 'auto'; el.style.bottom = 'auto';
        const rect = el.getBoundingClientRect(), w = rect.width || (key === 'joystick' ? 132 : 74), h = rect.height || (key === 'joystick' ? 132 : 74);
        el.style.left = `${THREE.MathUtils.clamp((pos.leftPct / 100) * vw, 8, Math.max(8, vw - w - 8))}px`;
        el.style.top = `${THREE.MathUtils.clamp((pos.topPct / 100) * vh, 8, Math.max(8, vh - h - 8))}px`;
        el.classList.toggle('layout-editing', isLayoutEditing);
      }
    }
    function setLayoutEditMode(enabled) {
      isLayoutEditing = Boolean(enabled); dragTargetKey = null; dragPointerId = null; resetJoystick();
      const editBtn = document.getElementById('layout-edit-btn'), resetBtn = document.getElementById('layout-reset-btn');
      if (editBtn) editBtn.textContent = isLayoutEditing ? '✅ 배치 완료' : '🎛️ 배치 편집';
      if (resetBtn) resetBtn.style.display = isLayoutEditing ? 'inline-block' : 'none';
      applyControlPositions();
      if (isLayoutEditing) showToast('🎛️ 조이스틱과 버튼을 끌어서 원하는 위치에 놓아보세요!');
      else { saveControlLayout(); showToast('✅ 버튼 배치가 저장되었습니다'); }
    }
    function bindDraggableControl(key) {
      const el = getControlElement(key); if (!el) return;
      el.addEventListener('pointerdown', (e) => {
        if (!isLayoutEditing) return; e.stopPropagation(); e.preventDefault();
        dragTargetKey = key; dragPointerId = e.pointerId;
        const rect = el.getBoundingClientRect(); dragOffset.x = e.clientX - rect.left; dragOffset.y = e.clientY - rect.top;
        try { el.setPointerCapture(e.pointerId); } catch (_) {}
      }, true);
      el.addEventListener('pointermove', (e) => {
        if (!isLayoutEditing || dragTargetKey !== key || e.pointerId !== dragPointerId) return;
        e.stopPropagation(); e.preventDefault();
        const vw = window.innerWidth, vh = window.innerHeight, rect = el.getBoundingClientRect();
        const leftPx = THREE.MathUtils.clamp(e.clientX - dragOffset.x, 8, Math.max(8, vw - rect.width - 8));
        const topPx = THREE.MathUtils.clamp(e.clientY - dragOffset.y, 8, Math.max(8, vh - rect.height - 8));
        el.style.left = `${leftPx}px`; el.style.top = `${topPx}px`;
        controlLayout[key] = { leftPct: (leftPx / vw) * 100, topPct: (topPx / vh) * 100 };
      }, true);
      const finishDrag = (e) => {
        if (!isLayoutEditing || dragTargetKey !== key || e.pointerId !== dragPointerId) return;
        e.stopPropagation(); e.preventDefault(); dragTargetKey = null; dragPointerId = null; saveControlLayout();
      };
      el.addEventListener('pointerup', finishDrag, true); el.addEventListener('pointercancel', finishDrag, true);
    }
    bindDraggableControl('joystick'); bindDraggableControl('fire'); bindDraggableControl('jump');
    document.getElementById('layout-edit-btn')?.addEventListener('click', (e) => { e.stopPropagation(); setLayoutEditMode(!isLayoutEditing); });
    document.getElementById('layout-reset-btn')?.addEventListener('click', (e) => {
      e.stopPropagation();
      controlLayout = { joystick: { ...DEFAULT_LAYOUT.joystick }, fire: { ...DEFAULT_LAYOUT.fire }, jump: { ...DEFAULT_LAYOUT.jump } };
      saveControlLayout(); applyControlPositions(); showToast('↩️ 기본 버튼 위치로 초기화했습니다');
    });
    window.addEventListener('resize', applyControlPositions);
    joystickZone.addEventListener('pointerdown', (e) => { if (isLayoutEditing) e.stopImmediatePropagation(); }, true);
    jumpBtn.addEventListener('pointerdown', (e) => { if (isLayoutEditing) return; e.stopPropagation(); e.preventDefault(); handleJumpAction(); });
    fireBtn.addEventListener('pointerdown', (e) => { if (isLayoutEditing) return; e.stopPropagation(); e.preventDefault(); shootBullet(); });

    function clearSceneMode() { while (modeGroup.children.length > 0) modeGroup.remove(modeGroup.children[0]); }

    // 1. OBBY
    let obby = { platforms: [], checkpoints: [], coins: [], goal: null, char: null, spawn: new THREE.Vector3(0,0.7,0), pos: new THREE.Vector3(0,0.7,0), vel: new THREE.Vector3(), yaw: 0, grounded: false, jumps: 2, stage: 1, coinsCount: 0, time: 0 };
    function initObby() {
      clearSceneMode(); scene.background = new THREE.Color('#7cc7ff'); scene.fog = new THREE.FogExp2('#7cc7ff', 0.0065);
      isGameEnded = false; camYaw = 0; camPitch = 0.34;
      obby.platforms = []; obby.checkpoints = []; obby.coins = []; obby.goal = null;
      obby.spawn.set(0, 0.7, 0); obby.pos.copy(obby.spawn); obby.vel.set(0,0,0);
      obby.yaw = 0; obby.grounded = false; obby.jumps = 2; obby.stage = 1; obby.coinsCount = 0; obby.time = 0;
      const grid = new THREE.GridHelper(240, 120, 0xffffff, 0xffffff); grid.position.set(0, -14, -45); grid.material.transparent = true; grid.material.opacity = 0.2; modeGroup.add(grid);
      const oc = getMyCharColors(); obby.char = createCharacterMesh(oc.body, oc.pants, oc.head, oc.style); modeGroup.add(obby.char.root);
      const addPlat = (x,y,z,w,h,d,color,type='normal',range=0,speed=2,phase=0,stage=1) => {
        const mat = new THREE.MeshStandardMaterial({ color, roughness: type==='lava'?0.25:0.5, emissive: type==='lava'?'#ff2a00':(type==='goal'?'#ffd43b':'#000'), emissiveIntensity: type==='lava'?0.35:(type==='goal'?0.22:0) });
        const mesh = new THREE.Mesh(sharedGeo.box, mat); mesh.scale.set(w,h,d); mesh.position.set(x,y,z); mesh.castShadow = true; mesh.receiveShadow = true; modeGroup.add(mesh);
        obby.platforms.push({ mesh, bx:x, by:y, bz:z, px:x, py:y, pz:z, w, h, d, type, range, speed, phase, stage });
        if (type === 'checkpoint') {
          const flagMat = new THREE.MeshStandardMaterial({ color: '#ff6b6b', roughness: 0.4 }), flag = new THREE.Mesh(sharedGeo.box, flagMat);
          flag.scale.set(1.1, 0.65, 0.14); flag.position.set(0, h*0.5+1.8, 0); mesh.add(flag);
          obby.checkpoints.push({ stage, x, y: y+h*0.5, z, flagMat, done: false });
        }
        if (type === 'goal') obby.goal = { x, y: y+h*0.5, z, mesh };
      };
      const addCoin = (x,y,z) => {
        const m = new THREE.Mesh(sharedGeo.cylinder, new THREE.MeshStandardMaterial({ color:'#ffd43b', roughness:0.25, emissive:'#ff9900', emissiveIntensity:0.22 }));
        m.position.set(x,y,z); m.castShadow = true; modeGroup.add(m);
        obby.coins.push({ mesh: m, baseY: y, taken: false, phase: Math.random()*6.28 });
      };
      addPlat(0,0,0,9,1.4,9,'#58cc02','normal',0,0,0,1); addPlat(0,0.6,-9,5,1.2,5,'#4dabf7','normal',0,0,0,1); addCoin(0,2.2,-9);
      addPlat(0,1.4,-17.5,5,1.2,5,'#4dabf7','normal',0,0,0,1); addCoin(0,3.0,-17.5); addPlat(0,2.0,-26.5,7,1.4,7,'#ff922b','checkpoint',0,0,0,2);
      addPlat(-6,2.4,-34,4.5,1.1,4.5,'#fa5252','lava',0,0,0,2); addPlat(0,2.6,-36,4.6,1.1,4.6,'#845ef7','moveX',5.2,2.1,0,2); addCoin(0,4.4,-36);
      addPlat(0,3.2,-46,4.6,1.1,4.6,'#845ef7','moveX',5.2,2.1,1.6,2); addCoin(0,5.0,-46); addPlat(0,3.6,-55.5,7,1.4,7,'#ff922b','checkpoint',0,0,0,3);
      addPlat(-3.5,4.5,-63.5,3.6,1.0,5.5,'#38d9a9','normal',0,0,0,3); addPlat(3.5,5.4,-70.5,3.6,1.0,5.5,'#38d9a9','normal',0,0,0,3); addCoin(3.5,7.1,-70.5);
      addPlat(0,6.3,-78,4.2,1.0,4.2,'#fa5252','lava',0,0,0,3); addPlat(0,6.6,-85.5,7,1.4,7,'#ff922b','checkpoint',0,0,0,4);
      addPlat(0,7.2,-94,4.8,1.1,4.8,'#339af0','moveZ',3.5,2.3,0,4); addCoin(0,9.0,-94);
      addPlat(0,8.0,-105,4.8,1.1,4.8,'#339af0','moveZ',3.5,2.3,2.1,4); addCoin(0,9.8,-105); addPlat(0,8.6,-115,7,1.4,7,'#ff922b','checkpoint',0,0,0,5);
      addPlat(-4.5,9.5,-123,4.2,1.0,4.2,'#f06595','normal',0,0,0,5); addCoin(-4.5,11.2,-123);
      addPlat(4.5,10.5,-130.5,4.2,1.0,4.2,'#f06595','normal',0,0,0,5); addCoin(4.5,12.2,-130.5);
      addPlat(0,11.4,-140.5,10,1.6,10,'#ffd43b','goal',0,0,0,5);
    }
    function updateObby(dt, elapsed) {
      if (!isGameEnded) obby.time += dt;
      for (const p of obby.platforms) {
        p.px = p.mesh.position.x; p.py = p.mesh.position.y; p.pz = p.mesh.position.z;
        if (p.type === 'moveX') p.mesh.position.x = p.bx + Math.sin(elapsed * p.speed + p.phase) * p.range;
        if (p.type === 'moveZ') p.mesh.position.z = p.bz + Math.sin(elapsed * p.speed + p.phase) * p.range;
      }
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn), mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.0001) dir.normalize();
      const targetSpd = 10.5 * (mag > 0.15 ? mag : 0), acc = obby.grounded ? 18 : 9;
      obby.vel.x = THREE.MathUtils.lerp(obby.vel.x, dir.x * targetSpd, Math.min(1, acc * dt));
      obby.vel.z = THREE.MathUtils.lerp(obby.vel.z, dir.z * targetSpd, Math.min(1, acc * dt));
      obby.vel.y -= 29 * dt;
      const prevY = obby.pos.y; obby.pos.x += obby.vel.x * dt; obby.pos.y += obby.vel.y * dt; obby.pos.z += obby.vel.z * dt; obby.grounded = false;
      let standPlat = null;
      for (const p of obby.platforms) {
        const px = p.mesh.position.x, py = p.mesh.position.y, pz = p.mesh.position.z, topY = py + p.h * 0.5, prevTopY = p.py + p.h * 0.5;
        if (Math.abs(obby.pos.x - px) <= p.w * 0.5 + 0.38 && Math.abs(obby.pos.z - pz) <= p.d * 0.5 + 0.38 && obby.vel.y <= 0 && prevY >= prevTopY - 0.35 && obby.pos.y <= topY + 0.08) {
          if (p.type === 'lava') { obby.pos.copy(obby.spawn); obby.vel.set(0,0,0); obby.jumps = 2; showToast('🔥 용암에 닿았어요! 체크포인트 복귀'); return; }
          obby.pos.y = topY; obby.vel.y = 0; obby.grounded = true; obby.jumps = 2; standPlat = p; break;
        }
      }
      if (standPlat) { obby.pos.x += standPlat.mesh.position.x - standPlat.px; obby.pos.z += standPlat.mesh.position.z - standPlat.pz; }
      if (dir.lengthSq() > 0.01 && mag > 0.15) {
        let diff = Math.atan2(dir.x, dir.z) - obby.yaw;
        while (diff > Math.PI) diff -= Math.PI * 2; while (diff < -Math.PI) diff += Math.PI * 2;
        obby.yaw += diff * Math.min(1, 14 * dt);
      }
      obby.char.root.position.copy(obby.pos); obby.char.root.rotation.y = obby.yaw;
      animateCharacterLimbs(obby.char, obby.grounded, Math.hypot(obby.vel.x, obby.vel.z), elapsed, dt);
      for (const cp of obby.checkpoints) {
        if (!cp.done && Math.hypot(obby.pos.x - cp.x, obby.pos.z - cp.z) < 3.4 && Math.abs(obby.pos.y - cp.y) < 3.0) {
          cp.done = true; cp.flagMat.color.set('#40c057'); obby.spawn.set(cp.x, cp.y + 0.2, cp.z);
          obby.stage = Math.max(obby.stage, cp.stage); showToast(`🚩 체크포인트 저장! (스테이지 ${obby.stage})`);
        }
      }
      for (const c of obby.coins) {
        if (!c.taken) {
          c.mesh.rotation.y = elapsed * 3.2 + c.phase; c.mesh.position.y = c.baseY + Math.sin(elapsed * 3.5 + c.phase) * 0.16;
          if (obby.pos.distanceToSquared(c.mesh.position) < 3.2) { c.taken = true; c.mesh.visible = false; obby.coinsCount++; showToast('🪙 코인 +1'); }
        }
      }
      if (!isGameEnded && obby.goal && Math.hypot(obby.pos.x - obby.goal.x, obby.pos.z - obby.goal.z) < 3.0 && Math.abs(obby.pos.y - obby.goal.y) < 3.5) {
        isGameEnded = true; saveBest('obby_time', obby.time, true);
        openEndModal('🎉 오비 코스 완주!', '5개 스테이지를 모두 클리어했어요!', '완주 시간', `${obby.time.toFixed(1)}s`, '획득 코인', `${obby.coinsCount}개`);
      }
      if (obby.pos.y < -12) { obby.pos.copy(obby.spawn); obby.vel.set(0,0,0); obby.jumps = 2; showToast('💨 떨어졌어요! 체크포인트 복귀'); }
      if (obby.char) obby.char.root.visible = !isFirstPerson;
      applyCameraPerspective(new THREE.Vector3(obby.pos.x, obby.pos.y + 2.3, obby.pos.z), 10.5, obby.pos.y + 2.75);
      statPills.innerHTML = `<div class="pill">🏁 스테이지 <span class="val">${obby.stage} / 5</span></div><div class="pill">🪙 코인 <span class="val">${obby.coinsCount}</span></div><div class="pill">⏱️ 시간 <span class="val">${obby.time.toFixed(1)}s</span></div>`;
    }

    // 2. SHOOTER
    let shooter = { pos: new THREE.Vector3(0,2.2,18), vel: new THREE.Vector3(), grounded: true, hp: 100, score: 0, kills: 0, wave: 1, fireCooldown: 0, enemies: [], bullets: [], coverBoxes: [] };
    function spawnEnemyBot() {
      const bot = createCharacterMesh('#ff4d6d', '#2b2d42', '#ffb703'), angle = (Math.random() - 0.5) * Math.PI * 1.1, dist = 20 + Math.random() * 14;
      bot.root.position.set(Math.sin(angle) * dist, 0, -Math.cos(angle) * dist); modeGroup.add(bot.root);
      shooter.enemies.push({ rig: bot, hp: 40 + (shooter.wave - 1) * 15, speed: 4.4 + Math.min(3.5, shooter.wave * 0.35), phase: Math.random() * 6.28 });
    }
    function initShooter() {
      clearSceneMode(); scene.background = new THREE.Color('#1a2639'); scene.fog = new THREE.FogExp2('#1a2639', 0.009);
      isGameEnded = false; camYaw = 0; camPitch = 0.08;
      shooter.pos.set(0,2.2,18); shooter.vel.set(0,0,0); shooter.grounded = true; shooter.hp = 100;
      shooter.score = 0; shooter.kills = 0; shooter.wave = 1; shooter.fireCooldown = 0; shooter.enemies = []; shooter.bullets = []; shooter.coverBoxes = [];
      const floor = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#2b3a55', roughness: 0.7 }));
      floor.scale.set(56, 1, 56); floor.position.set(0, -0.5, -4); floor.receiveShadow = true; modeGroup.add(floor);
      const grid = new THREE.GridHelper(56, 28, 0x69e2ff, 0x3b5278); grid.position.set(0, 0.01, -4); modeGroup.add(grid);
      const coverMat = new THREE.MeshStandardMaterial({ color: '#4c6ef5', roughness: 0.45 });
      for (const [x,y,z,w,h,d] of [[-6,1.2,6,4,2.4,1.5],[6,1.2,6,4,2.4,1.5],[0,1.6,-4,5.5,3.2,1.6],[-10,1.4,-12,4.5,2.8,1.5],[10,1.4,-12,4.5,2.8,1.5]]) {
        const m = new THREE.Mesh(sharedGeo.box, coverMat); m.scale.set(w,h,d); m.position.set(x,y,z); m.castShadow = true; m.receiveShadow = true; modeGroup.add(m);
        shooter.coverBoxes.push({ x, y, z, w, h, d });
      }
      for (let i = 0; i < 4; i++) spawnEnemyBot();
    }
    function shootBullet() {
      if (activeGame === 'duel1v1') { shootDuelWeapon(); return; }
      if (activeGame !== 'shooter' || isGameEnded || shooter.fireCooldown > 0) return;
      shooter.fireCooldown = 0.16;
      const dir = new THREE.Vector3(); camera.getWorldDirection(dir);
      const bMesh = new THREE.Mesh(sharedGeo.bullet, new THREE.MeshBasicMaterial({ color: '#ffe066' }));
      bMesh.position.copy(camera.position).addScaledVector(dir, 1.1); modeGroup.add(bMesh);
      shooter.bullets.push({ mesh: bMesh, vel: dir.multiplyScalar(58), life: 1.2 });
    }
    function updateShooter(dt, elapsed) {
      if (shooter.fireCooldown > 0) shooter.fireCooldown -= dt;
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const move = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      if (move.lengthSq() > 0.001) move.normalize();
      shooter.vel.x = THREE.MathUtils.lerp(shooter.vel.x, move.x * 11.5, Math.min(1, 16 * dt));
      shooter.vel.z = THREE.MathUtils.lerp(shooter.vel.z, move.z * 11.5, Math.min(1, 16 * dt));
      shooter.vel.y -= 26 * dt;
      shooter.pos.x = THREE.MathUtils.clamp(shooter.pos.x + shooter.vel.x * dt, -25, 25);
      shooter.pos.z = THREE.MathUtils.clamp(shooter.pos.z + shooter.vel.z * dt, -29, 22);
      shooter.pos.y += shooter.vel.y * dt;
      if (shooter.pos.y <= 2.2) { shooter.pos.y = 2.2; shooter.vel.y = 0; shooter.grounded = true; }
      camera.position.copy(shooter.pos);
      camera.lookAt(camera.position.clone().add(new THREE.Vector3(-Math.sin(camYaw)*Math.cos(camPitch), Math.sin(camPitch), -Math.cos(camYaw)*Math.cos(camPitch))));
      for (let i = shooter.bullets.length - 1; i >= 0; i--) {
        const b = shooter.bullets[i]; b.life -= dt; b.mesh.position.addScaledVector(b.vel, dt);
        let hit = false;
        for (let j = shooter.enemies.length - 1; j >= 0; j--) {
          const e = shooter.enemies[j], botCenter = e.rig.root.position.clone().add(new THREE.Vector3(0, 1.8, 0));
          if (b.mesh.position.distanceToSquared(botCenter) < 2.2) {
            e.hp -= 25; hit = true;
            if (e.hp <= 0) { modeGroup.remove(e.rig.root); shooter.enemies.splice(j, 1); shooter.kills++; shooter.score += 100 * shooter.wave; showToast(`🎯 봇 처치! (+${100 * shooter.wave})`); }
            break;
          }
        }
        if (hit || b.life <= 0) { modeGroup.remove(b.mesh); shooter.bullets.splice(i, 1); }
      }
      for (const e of shooter.enemies) {
        const toP = new THREE.Vector3(shooter.pos.x - e.rig.root.position.x, 0, shooter.pos.z - e.rig.root.position.z), dist = toP.length();
        if (dist > 0.1) { toP.divideScalar(dist); e.rig.root.position.addScaledVector(toP, e.speed * dt); e.rig.root.rotation.y = Math.atan2(toP.x, toP.z); }
        animateCharacterLimbs(e.rig, true, e.speed, elapsed + e.phase, dt);
        if (dist < 2.3 && !isGameEnded) {
          shooter.hp -= 24 * dt;
          if (shooter.hp <= 0) { shooter.hp = 0; isGameEnded = true; saveBest('shooter_score', shooter.score, false); openEndModal('💥 전장에서 쓰러졌어요!', `웨이브 ${shooter.wave}까지 버텼습니다.`, '최종 점수', `${shooter.score}점`, '처치 수', `${shooter.kills}킬`); return; }
        }
      }
      if (shooter.enemies.length === 0 && !isGameEnded) {
        shooter.wave++; const spawnCount = Math.min(9, 4 + shooter.wave);
        for (let k = 0; k < spawnCount; k++) spawnEnemyBot();
        shooter.hp = Math.min(100, shooter.hp + 25); showToast(`🔥 웨이브 ${shooter.wave} 시작! (체력 +25)`);
      }
      statPills.innerHTML = `<div class="pill">❤️ 체력 <span class="val">${Math.ceil(shooter.hp)}</span></div><div class="pill">🏆 점수 <span class="val">${shooter.score}</span></div><div class="pill">🌊 웨이브 <span class="val">${shooter.wave}</span></div>`;
    }

    // 3. SURVIVAL
    let survival = { char: null, pos: new THREE.Vector3(0,0,28), yaw: 0, isGreen: true, lightTimer: 2.8, lampMat: null, time: 0 };
    function setTrafficLight(green) {
      survival.isGreen = green;
      if (survival.lampMat) { survival.lampMat.color.set(green ? '#2ecc71' : '#ff3b30'); survival.lampMat.emissive.set(green ? '#2ecc71' : '#ff3b30'); }
      showToast(green ? '🟢 초록불! 앞으로 이동하세요!' : '🔴 빨간불! 움직이면 탈락!');
    }
    function initSurvival() {
      clearSceneMode(); scene.background = new THREE.Color('#84caff'); scene.fog = new THREE.FogExp2('#84caff', 0.006);
      isGameEnded = false; camYaw = 0; camPitch = 0.36;
      survival.pos.set(0,0,28); survival.yaw = 0; survival.time = 0; survival.lightTimer = 2.6;
      const track = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#e9ecef', roughness:0.6 })); track.scale.set(16,1,72); track.position.set(0,-0.5,-2); track.receiveShadow=true; modeGroup.add(track);
      const finishLine = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#ffd43b', emissive:'#ffaa00', emissiveIntensity:0.25 })); finishLine.scale.set(16,0.2,3); finishLine.position.set(0,0.06,-32); modeGroup.add(finishLine);
      const pole = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#343a40', roughness:0.4 })); pole.scale.set(0.7,9,0.7); pole.position.set(0,4.5,-35); modeGroup.add(pole);
      survival.lampMat = new THREE.MeshStandardMaterial({ color:'#2ecc71', emissive:'#2ecc71', emissiveIntensity:0.5 });
      const lamp = new THREE.Mesh(sharedGeo.box, survival.lampMat); lamp.scale.set(2.4,2.4,1.4); lamp.position.set(0,9.5,-35); modeGroup.add(lamp);
      const sc = getMyCharColors(); survival.char = createCharacterMesh(sc.body, sc.pants, sc.head, sc.style); survival.char.root.position.copy(survival.pos); modeGroup.add(survival.char.root);
      setTrafficLight(true);
    }
    function updateSurvival(dt, elapsed) {
      if (isGameEnded) return; survival.time += dt; survival.lightTimer -= dt;
      if (survival.lightTimer <= 0) { const ng = !survival.isGreen; setTrafficLight(ng); survival.lightTimer = ng ? (1.8 + Math.random() * 1.7) : (1.5 + Math.random() * 1.4); }
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn), mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();
      const moveDist = (mag > 0.15 ? 9.5 * mag : 0) * dt;
      if (!survival.isGreen && moveDist > 0.012) { isGameEnded = true; openEndModal('🔴 빨간불에 움직였어요!', '신호등 규칙을 지켜 다시 도전해 보세요!', '도달 거리', `${Math.max(0, Math.round(28 - survival.pos.z))}m`, '생존 시간', `${survival.time.toFixed(1)}s`); return; }
      survival.pos.x = THREE.MathUtils.clamp(survival.pos.x + dir.x * moveDist, -7.2, 7.2);
      survival.pos.z = THREE.MathUtils.clamp(survival.pos.z + dir.z * moveDist, -35, 32);
      if (mag > 0.15) survival.yaw = Math.atan2(dir.x, dir.z);
      survival.char.root.position.copy(survival.pos); survival.char.root.rotation.y = survival.yaw;
      animateCharacterLimbs(survival.char, true, moveDist / Math.max(dt, 0.001), elapsed, dt);
      if (survival.pos.z <= -31.5) { isGameEnded = true; saveBest('survival_time', survival.time, true); openEndModal('🏆 서바이벌 생존 성공!', '빨간불을 피해서 결승선을 통과했어요!', '클리어 시간', `${survival.time.toFixed(1)}s`, '상태', '생존 완료'); return; }
      if (survival.char) survival.char.root.visible = !isFirstPerson;
      applyCameraPerspective(new THREE.Vector3(survival.pos.x, survival.pos.y + 2.2, survival.pos.z), 10.0, survival.pos.y + 2.75);
      statPills.innerHTML = `<div class="pill">🚦 신호 <span class="val">${survival.isGreen ? '초록불' : '빨간불'}</span></div><div class="pill">📏 남은거리 <span class="val">${Math.max(0, Math.round(survival.pos.z + 32))}m</span></div><div class="pill">⏱️ 시간 <span class="val">${survival.time.toFixed(1)}s</span></div>`;
    }

    // 4. SIMULATOR
    let sim = { char: null, pos: new THREE.Vector3(0,0,0), yaw: 0, gems: 0, magnetRadius: 4.5, upgradeCost: 15, timeLeft: 60.0, items: [] };
    function spawnSimItem() {
      const isGem = Math.random() < 0.35;
      const m = new THREE.Mesh(isGem ? sharedGeo.octa : sharedGeo.cylinder, new THREE.MeshStandardMaterial({ color: isGem?'#38d9a9':'#ffd43b', emissive: isGem?'#0ca678':'#ff9900', emissiveIntensity: 0.25, roughness: 0.25 }));
      m.position.set((Math.random() - 0.5) * 38, 1.0, (Math.random() - 0.5) * 38); m.castShadow = true; modeGroup.add(m);
      sim.items.push({ mesh: m, value: isGem ? 5 : 1, phase: Math.random() * 6.28 });
    }
    function initSimulator() {
      clearSceneMode(); scene.background = new THREE.Color('#63b3ed'); scene.fog = new THREE.FogExp2('#63b3ed', 0.0055);
      isGameEnded = false; camYaw = 0; camPitch = 0.42;
      sim.pos.set(0,0,0); sim.yaw = 0; sim.gems = 0; sim.magnetRadius = 4.5; sim.upgradeCost = 15; sim.timeLeft = 60.0; sim.items = [];
      const ground = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#51cf66', roughness:0.65 })); ground.scale.set(44,1,44); ground.position.set(0,-0.5,0); ground.receiveShadow = true; modeGroup.add(ground);
      const mc = getMyCharColors(); sim.char = createCharacterMesh(mc.body, mc.pants, mc.head, mc.style); modeGroup.add(sim.char.root);
      for (let i = 0; i < 28; i++) spawnSimItem();
    }
    function buyMagnetUpgrade() {
      if (activeGame !== 'simulator' || isGameEnded) return;
      if (sim.gems >= sim.upgradeCost) { sim.gems -= sim.upgradeCost; sim.magnetRadius += 2.2; sim.upgradeCost = Math.round(sim.upgradeCost * 1.5); showToast(`🧲 자석 범위 업그레이드! (반경 ${sim.magnetRadius.toFixed(1)}m)`); }
      else showToast(`💎 젬이 ${sim.upgradeCost - sim.gems}개 더 필요해요!`);
    }
    function updateSimulator(dt, elapsed) {
      if (isGameEnded) return; sim.timeLeft -= dt;
      if (sim.timeLeft <= 0) { sim.timeLeft = 0; isGameEnded = true; saveBest('sim_gems', sim.gems, false); openEndModal('💎 60초 시뮬레이션 종료!', '제한 시간 동안 모은 젬 기록이에요!', '보유 젬', `${sim.gems}개`, '자석 반경', `${sim.magnetRadius.toFixed(1)}m`); return; }
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn), mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();
      const spd = 11.5 * (mag > 0.15 ? mag : 0);
      sim.pos.x = THREE.MathUtils.clamp(sim.pos.x + dir.x * spd * dt, -20.5, 20.5); sim.pos.z = THREE.MathUtils.clamp(sim.pos.z + dir.z * spd * dt, -20.5, 20.5);
      if (mag > 0.15) sim.yaw = Math.atan2(dir.x, dir.z);
      sim.char.root.position.copy(sim.pos); sim.char.root.rotation.y = sim.yaw; animateCharacterLimbs(sim.char, true, spd, elapsed, dt);
      const pc = new THREE.Vector3(sim.pos.x, 1.0, sim.pos.z);
      for (let i = sim.items.length - 1; i >= 0; i--) {
        const it = sim.items[i]; it.mesh.rotation.y = elapsed * 3.0 + it.phase; const dist = it.mesh.position.distanceTo(pc);
        if (dist < sim.magnetRadius) it.mesh.position.addScaledVector(pc.clone().sub(it.mesh.position).normalize(), 16 * dt);
        if (dist < 1.35) { sim.gems += it.value; modeGroup.remove(it.mesh); sim.items.splice(i, 1); spawnSimItem(); }
      }
      if (sim.char) sim.char.root.visible = !isFirstPerson;
      applyCameraPerspective(new THREE.Vector3(sim.pos.x, 2.2, sim.pos.z), 12.0, sim.pos.y + 2.75);
      statPills.innerHTML = `<div class="pill">💎 젬 <span class="val">${sim.gems}</span></div><div class="pill">⏳ 남은시간 <span class="val">${sim.timeLeft.toFixed(1)}s</span></div><div class="pill">🧲 강화비용 <span class="val">${sim.upgradeCost}</span></div>`;
    }

    // 5. 1V1 DUEL
    const DUEL_WEAPONS = {
      vandal: { name: '밴달(AR)', dmg: 34, cooldown: 0.14, speed: 74, color: '#69e2ff' },
      operator: { name: '오퍼레이터(SR)', dmg: 95, cooldown: 0.72, speed: 110, color: '#ff6b6b' },
      spectre: { name: '스펙터(SMG)', dmg: 18, cooldown: 0.08, speed: 66, color: '#63e6be' },
      sheriff: { name: '셰리프(HG)', dmg: 52, cooldown: 0.34, speed: 82, color: '#ffd43b' }
    };
    let duel = { pos: new THREE.Vector3(0,2.2,20), vel: new THREE.Vector3(), grounded: true, hp: 100, armor: 50, armorTier: 'heavy', weapon: 'vandal', myScore: 0, oppScore: 0, targetScore: 5, fireCooldown: 0, bullets: [], obstacles: [], rivalRig: null, rivalPos: new THREE.Vector3(0,0,-20), rivalVel: new THREE.Vector3(0,0,2.2), rivalHp: 100, rivalArmor: 50 };
    function syncDuelLoadoutUI() {
      document.querySelectorAll('.duel-wep-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.wep === duel.weapon));
      const ab = document.getElementById('duel-armor-btn'); if (ab) ab.textContent = duel.armorTier === 'heavy' ? '🛡️ 중갑(50)' : '🦺 경갑(25)';
    }
    function applyDuelArmor(tier) {
      duel.armorTier = tier === 'light' ? 'light' : 'heavy'; duel.armor = duel.armorTier === 'heavy' ? 50 : 25; syncDuelLoadoutUI();
      showToast(duel.armorTier === 'heavy' ? '🛡️ 중갑(50) 장착!' : '🦺 경갑(25) 장착!');
    }
    const DUEL_SPAWN_A = new THREE.Vector3(0, 2.2, 24), DUEL_SPAWN_B = new THREE.Vector3(0, 0, -24);
    function damageDuelTarget(isRival, rawDmg) {
      if (isGameEnded) return; const armorVal = duel.armorTier === 'heavy' ? 50 : 25;
      if (isRival) {
        let rem = rawDmg; if (duel.rivalArmor > 0) { const ab = Math.min(duel.rivalArmor, rem * 0.65); duel.rivalArmor -= ab; rem -= ab; }
        duel.rivalHp = Math.max(0, duel.rivalHp - rem);
        if (duel.rivalHp <= 0) {
          duel.myScore++; showToast(`🎯 상대 처치! 점수 ${duel.myScore} : ${duel.oppScore}`);
          if (duel.myScore >= duel.targetScore) { isGameEnded = true; saveBest('duel_wins', duel.myScore, false); openEndModal('🏆 1대1 총게임 승리!', `${duel.targetScore}점을 먼저 달성해 승리했습니다!`, '내 점수', `${duel.myScore}점`, '상대 점수', `${duel.oppScore}점`); return; }
          duel.rivalHp = 100; duel.rivalArmor = armorVal; duel.rivalPos.copy(DUEL_SPAWN_B); if (duel.rivalRig) duel.rivalRig.root.position.copy(duel.rivalPos);
        }
      } else {
        let rem = rawDmg; if (duel.armor > 0) { const ab = Math.min(duel.armor, rem * 0.65); duel.armor -= ab; rem -= ab; }
        duel.hp = Math.max(0, duel.hp - rem);
        if (duel.hp <= 0) {
          duel.oppScore++; showToast(`💥 피격! 점수 ${duel.myScore} : ${duel.oppScore}`);
          if (duel.oppScore >= duel.targetScore) { isGameEnded = true; openEndModal('😵 5점 내기 패배...', '상대가 먼저 5점에 도달했습니다.', '내 점수', `${duel.myScore}점`, '상대 점수', `${duel.oppScore}점`); return; }
          duel.hp = 100; duel.armor = armorVal; duel.pos.copy(DUEL_SPAWN_A); duel.vel.set(0, 0, 0);
        }
      }
    }
    function initDuel1v1() {
      clearSceneMode(); scene.background = new THREE.Color('#131b2e'); scene.fog = new THREE.FogExp2('#131b2e', 0.008);
      isGameEnded = false; camYaw = 0; camPitch = 0.06;
      duel.pos.copy(DUEL_SPAWN_A); duel.vel.set(0,0,0); duel.grounded = true; duel.hp = 100; duel.armorTier = 'heavy'; duel.armor = 50;
      duel.weapon = 'vandal'; duel.myScore = 0; duel.oppScore = 0; duel.fireCooldown = 0; duel.bullets = []; duel.obstacles = [];
      duel.rivalHp = 100; duel.rivalArmor = 50; duel.rivalPos.copy(DUEL_SPAWN_B); duel.rivalVel.set(3.6, 0, 0); syncDuelLoadoutUI();
      const af = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#24344d', roughness:0.65 })); af.scale.set(54,1,64); af.position.set(0,-0.5,0); af.receiveShadow=true; modeGroup.add(af);
      const grid = new THREE.GridHelper(54, 27, 0x3898ff, 0x334766); grid.position.set(0, 0.01, 0); modeGroup.add(grid);
      const padA = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#3898ff', emissive:'#1967e8', emissiveIntensity:0.35 })); padA.scale.set(7,0.16,5); padA.position.set(0,0.08,24); modeGroup.add(padA);
      const padB = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#ff4d6d', emissive:'#e02d53', emissiveIntensity:0.35 })); padB.scale.set(7,0.16,5); padB.position.set(0,0.08,-24); modeGroup.add(padB);
      const obsMat = new THREE.MeshStandardMaterial({ color:'#3b82f6', roughness:0.42 }), hiMat = new THREE.MeshStandardMaterial({ color:'#f59f00', roughness:0.42 });
      for (const [x,y,z,w,h,d,mat] of [[0,1.5,0,7,3,2.2,obsMat],[-10,1.3,8,4.5,2.6,2,obsMat],[10,1.3,8,4.5,2.6,2,obsMat],[-10,1.3,-8,4.5,2.6,2,obsMat],[10,1.3,-8,4.5,2.6,2,obsMat],[0,1.1,13,3.6,2.2,1.5,hiMat],[0,1.1,-13,3.6,2.2,1.5,hiMat]]) {
        const m = new THREE.Mesh(sharedGeo.box, mat); m.scale.set(w,h,d); m.position.set(x,y,z); m.castShadow = true; m.receiveShadow = true; modeGroup.add(m);
        duel.obstacles.push({ x, y, z, w, h, d });
      }
      duel.rivalRig = createCharacterMesh('#ff4d6d', '#1f2937', '#ffd43b', 'visor'); duel.rivalRig.root.position.copy(duel.rivalPos); modeGroup.add(duel.rivalRig.root);
    }
    function shootDuelWeapon() {
      if (activeGame !== 'duel1v1' || isGameEnded || duel.fireCooldown > 0) return;
      const spec = DUEL_WEAPONS[duel.weapon] || DUEL_WEAPONS.vandal; duel.fireCooldown = spec.cooldown;
      const dir = new THREE.Vector3(); camera.getWorldDirection(dir);
      const bMesh = new THREE.Mesh(sharedGeo.bullet, new THREE.MeshBasicMaterial({ color: spec.color }));
      bMesh.position.copy(camera.position).addScaledVector(dir, 1.2); modeGroup.add(bMesh);
      duel.bullets.push({ mesh: bMesh, vel: dir.multiplyScalar(spec.speed), dmg: spec.dmg, life: 1.35 });
    }
    function updateDuel1v1(dt, elapsed) {
      if (duel.fireCooldown > 0) duel.fireCooldown -= dt;
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const move = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      if (move.lengthSq() > 0.001) move.normalize();
      duel.vel.x = THREE.MathUtils.lerp(duel.vel.x, move.x * 12.2, Math.min(1, 16 * dt));
      duel.vel.z = THREE.MathUtils.lerp(duel.vel.z, move.z * 12.2, Math.min(1, 16 * dt));
      duel.vel.y -= 26 * dt;
      const nextX = THREE.MathUtils.clamp(duel.pos.x + duel.vel.x * dt, -24, 24), nextZ = THREE.MathUtils.clamp(duel.pos.z + duel.vel.z * dt, -28, 28);
      let bX = false, bZ = false;
      for (const ob of duel.obstacles) {
        if (Math.abs(nextX - ob.x) < ob.w * 0.5 + 0.55 && Math.abs(duel.pos.z - ob.z) < ob.d * 0.5 + 0.55 && duel.pos.y - 2.2 < ob.h) bX = true;
        if (Math.abs(duel.pos.x - ob.x) < ob.w * 0.5 + 0.55 && Math.abs(nextZ - ob.z) < ob.d * 0.5 + 0.55 && duel.pos.y - 2.2 < ob.h) bZ = true;
      }
      if (!bX) duel.pos.x = nextX; if (!bZ) duel.pos.z = nextZ; duel.pos.y += duel.vel.y * dt;
      if (duel.pos.y <= 2.2) { duel.pos.y = 2.2; duel.vel.y = 0; duel.grounded = true; }
      camera.position.copy(duel.pos);
      camera.lookAt(camera.position.clone().add(new THREE.Vector3(-Math.sin(camYaw)*Math.cos(camPitch), Math.sin(camPitch), -Math.cos(camYaw)*Math.cos(camPitch))));
      const nowMs = performance.now(), remoteEntries = Array.from(remotePlayers.values()).filter(r => r.mode === 'duel1v1' && (nowMs - r.lastSeen < 5000));
      if (remoteEntries.length > 0) {
        const peer = remoteEntries[0]; duel.rivalPos.lerp(peer.pos, Math.min(1, 14 * dt));
        duel.rivalRig.root.position.copy(duel.rivalPos); duel.rivalRig.root.rotation.y = peer.yaw;
        animateCharacterLimbs(duel.rivalRig, peer.grounded, peer.speed, elapsed, dt);
      } else if (!isGameEnded) {
        duel.rivalPos.x = THREE.MathUtils.clamp(duel.rivalPos.x + duel.rivalVel.x * dt, -20, 20);
        if (Math.abs(duel.rivalPos.x) >= 20) duel.rivalVel.x *= -1;
        const toP = new THREE.Vector3(duel.pos.x - duel.rivalPos.x, 0, duel.pos.z - duel.rivalPos.z), dist = toP.length();
        if (dist > 4.0) { toP.divideScalar(dist); duel.rivalPos.z = THREE.MathUtils.clamp(duel.rivalPos.z + toP.z * 2.6 * dt, -26, 26); duel.rivalRig.root.rotation.y = Math.atan2(toP.x, toP.z); }
        duel.rivalRig.root.position.copy(duel.rivalPos); animateCharacterLimbs(duel.rivalRig, true, 4.0, elapsed, dt);
        if (dist < 28 && Math.sin(elapsed * 2.2) > 0.93) damageDuelTarget(false, 8 * dt);
      }
      for (let i = duel.bullets.length - 1; i >= 0; i--) {
        const b = duel.bullets[i]; b.life -= dt; b.mesh.position.addScaledVector(b.vel, dt);
        let hitObs = false;
        for (const ob of duel.obstacles) { if (Math.abs(b.mesh.position.x - ob.x) <= ob.w * 0.5 && Math.abs(b.mesh.position.y - ob.y) <= ob.h * 0.5 && Math.abs(b.mesh.position.z - ob.z) <= ob.d * 0.5) { hitObs = true; break; } }
        if (!hitObs && b.mesh.position.distanceToSquared(duel.rivalPos.clone().add(new THREE.Vector3(0, 1.8, 0))) < 2.8) {
          damageDuelTarget(true, b.dmg); modeGroup.remove(b.mesh); duel.bullets.splice(i, 1); continue;
        }
        if (hitObs || b.life <= 0) { modeGroup.remove(b.mesh); duel.bullets.splice(i, 1); }
      }
      const wSpec = DUEL_WEAPONS[duel.weapon] || DUEL_WEAPONS.vandal;
      statPills.innerHTML = `<div class="pill">⚔️ 스코어 <span class="val">${duel.myScore} : ${duel.oppScore} (목표 ${duel.targetScore})</span></div><div class="pill">❤️ 체력 <span class="val">${Math.ceil(duel.hp)}</span></div><div class="pill">🛡️ 갑옷 <span class="val">${Math.ceil(duel.armor)}</span></div><div class="pill">🔫 무기 <span class="val">${wSpec.name}</span></div>`;
    }

    // 6. RACING
    let racing = { char: null, pos: new THREE.Vector3(0,0.7,0), vel: new THREE.Vector3(), yaw: 0, grounded: false, jumps: 2, stage: 1, time: 0, pads: [], hurdles: [], stageGoals: [] };
    function initRacing() {
      clearSceneMode(); scene.background = new THREE.Color('#4dabf7'); scene.fog = new THREE.FogExp2('#4dabf7', 0.005);
      isGameEnded = false; camYaw = 0; camPitch = 0.34;
      racing.pos.set(0,0.7,0); racing.vel.set(0,0,0); racing.yaw = 0; racing.grounded = false; racing.jumps = 2; racing.stage = 1; racing.time = 0;
      racing.pads = []; racing.hurdles = []; racing.stageGoals = [];
      const rc = getMyCharColors(); racing.char = createCharacterMesh(rc.body, rc.pants, rc.head, rc.style); modeGroup.add(racing.char.root);
      const addTrack = (x,y,z,w,h,d,color) => { const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color, roughness:0.5 })); m.scale.set(w,h,d); m.position.set(x,y,z); m.castShadow=true; m.receiveShadow=true; modeGroup.add(m); };
      const addBoost = (x,y,z) => { const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#20c997', emissive:'#12b886', emissiveIntensity:0.45 })); m.scale.set(3.2,0.25,4); m.position.set(x,y+0.15,z); modeGroup.add(m); racing.pads.push({ x, y, z, r: 2.5 }); };
      const addHurdle = (x,y,z,w=5.5) => { const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#ff5252', emissive:'#e03131', emissiveIntensity:0.25 })); m.scale.set(w,1.1,0.8); m.position.set(x,y+0.55,z); m.castShadow=true; modeGroup.add(m); racing.hurdles.push({ x, y, z, w }); };
      addTrack(0,0,-22,12,1.2,46,'#334155'); addBoost(0,0.6,-16); addHurdle(0,0.6,-30,7); racing.stageGoals.push({ stage:1, z:-44, nextSpawn:new THREE.Vector3(0,1.2,-48) });
      addTrack(0,0.6,-68,13,1.2,46,'#1e3a8a'); addBoost(-3.2,1.2,-58); addHurdle(2,1.2,-72,6.5); addBoost(3.2,1.2,-84); racing.stageGoals.push({ stage:2, z:-90, nextSpawn:new THREE.Vector3(0,1.8,-94) });
      addTrack(0,1.2,-114,14,1.2,48,'#312e81'); addBoost(0,1.8,-104); addHurdle(-2.5,1.8,-116,6); addHurdle(2.5,1.8,-126,6);
      const gb = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color:'#ffd43b', emissive:'#fab005', emissiveIntensity:0.4 })); gb.scale.set(14,0.4,3.2); gb.position.set(0,1.9,-136); modeGroup.add(gb);
      racing.stageGoals.push({ stage:3, z:-136, isFinal:true });
    }
    function updateRacing(dt, elapsed) {
      if (!isGameEnded) racing.time += dt;
      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);
      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw)), right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn), mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();
      const spd = 14.5 * (mag > 0.15 ? mag : 0);
      racing.vel.x = THREE.MathUtils.lerp(racing.vel.x, dir.x * spd, Math.min(1, 16 * dt));
      racing.vel.z = THREE.MathUtils.lerp(racing.vel.z, dir.z * spd, Math.min(1, 16 * dt));
      racing.vel.y -= 28 * dt;
      racing.pos.x = THREE.MathUtils.clamp(racing.pos.x + racing.vel.x * dt, -6.2, 6.2); racing.pos.y += racing.vel.y * dt; racing.pos.z += racing.vel.z * dt;
      const expectedFloorY = racing.stage === 1 ? 0.6 : (racing.stage === 2 ? 1.2 : 1.8);
      if (racing.pos.y <= expectedFloorY) { racing.pos.y = expectedFloorY; racing.vel.y = 0; racing.grounded = true; racing.jumps = 2; }
      for (const pad of racing.pads) if (Math.hypot(racing.pos.x - pad.x, racing.pos.z - pad.z) < pad.r) { racing.pos.z -= 18 * dt; showToast('⚡ 터보 부스터 가속!'); }
      for (const h of racing.hurdles) if (Math.abs(racing.pos.x - h.x) < h.w * 0.5 && Math.abs(racing.pos.z - h.z) < 0.7 && racing.pos.y - expectedFloorY < 1.0) { racing.pos.z += 3.2; showToast('🚧 허들에 걸렸어요! 점프로 뛰어넘으세요'); }
      for (const sg of racing.stageGoals) {
        if (sg.stage === racing.stage && racing.pos.z <= sg.z) {
          if (sg.isFinal && !isGameEnded) { isGameEnded = true; saveBest('racing_time', racing.time, true); openEndModal('🏁 3단계 레이싱 완주!', '모든 트랙과 허들을 돌파했습니다!', '완주 기록', `${racing.time.toFixed(1)}s`, '단계', '3 / 3 클리어'); return; }
          else if (!sg.isFinal) { racing.stage = sg.stage + 1; racing.pos.copy(sg.nextSpawn); showToast(`🏎️ 스테이지 ${racing.stage} 트랙 진입!`); }
        }
      }
      if (mag > 0.15) racing.yaw = Math.atan2(dir.x, dir.z);
      racing.char.root.position.copy(racing.pos); racing.char.root.rotation.y = racing.yaw; racing.char.root.visible = !isFirstPerson;
      animateCharacterLimbs(racing.char, racing.grounded, Math.hypot(racing.vel.x, racing.vel.z), elapsed, dt);
      applyCameraPerspective(new THREE.Vector3(racing.pos.x, racing.pos.y + 2.3, racing.pos.z), 10.5, racing.pos.y + 2.75);
      statPills.innerHTML = `<div class="pill">🏎️ 코스 <span class="val">${racing.stage} / 3</span></div><div class="pill">⏱️ 기록 <span class="val">${racing.time.toFixed(1)}s</span></div><div class="pill">📏 남은거리 <span class="val">${Math.max(0, Math.round(racing.pos.z + 136))}m</span></div>`;
    }

    function handleJumpAction() {
      if (activeGame === 'obby' && !isGameEnded && obby.jumps > 0) { obby.vel.y = obby.jumps === 2 ? 12.8 : 11.4; obby.jumps--; obby.grounded = false; }
      else if (activeGame === 'racing' && !isGameEnded && racing.jumps > 0) { racing.vel.y = racing.jumps === 2 ? 13.0 : 11.5; racing.jumps--; racing.grounded = false; }
      else if ((activeGame === 'shooter' || activeGame === 'duel1v1') && !isGameEnded) {
        if (activeGame === 'shooter' && shooter.grounded) { shooter.vel.y = 11.5; shooter.grounded = false; }
        else if (activeGame === 'duel1v1' && duel.grounded) { duel.vel.y = 11.5; duel.grounded = false; }
      } else if (activeGame === 'simulator' && !isGameEnded) buyMagnetUpgrade();
    }

    function startGameMode(mode) {
      activeGame = mode; isFirstPerson = (mode === 'shooter' || mode === 'duel1v1'); updateCamViewButton();
      endModal.classList.remove('active'); lobbyScreen.classList.add('hidden'); gameHud.classList.add('active');
      touchControls.classList.add('active'); hudGuide.classList.add('active'); resetJoystick();
      const isAimMode = (mode === 'shooter' || mode === 'duel1v1');
      crosshair.classList.toggle('active', isAimMode); fireBtn.classList.toggle('active', isAimMode);
      const duelBar = document.getElementById('duel-loadout-bar'); if (duelBar) duelBar.style.display = (mode === 'duel1v1') ? 'flex' : 'none';
      setTimeout(applyControlPositions, 0);
      if (mode === 'obby') { jumpBtn.innerHTML = '점프<br />2단'; hudGuide.textContent = '화면 밀기 시점 · 왼쪽 스틱 이동 · 점프(2단 점프)'; initObby(); }
      else if (mode === 'shooter') { jumpBtn.innerHTML = '점프<br />↑'; hudGuide.textContent = '화면 밀기 조준 · 발사/화면탭 사격 · 스틱 이동'; initShooter(); }
      else if (mode === 'survival') { jumpBtn.innerHTML = '정지<br />주의'; hudGuide.textContent = '초록불에 스틱 전진 · 빨간불이 켜지면 멈추세요!'; initSurvival(); }
      else if (mode === 'simulator') { jumpBtn.innerHTML = '자석<br />강화'; hudGuide.textContent = '화면 밀기 시점 · 스틱으로 젬 수집 · 우측 버튼으로 자석 강화'; initSimulator(); }
      else if (mode === 'duel1v1') { jumpBtn.innerHTML = '점프<br />↑'; hudGuide.textContent = '1대1 5점 내기 · [1~4] 총기 · [G] 경갑/중갑 · 엄폐물 활용'; initDuel1v1(); }
      else if (mode === 'racing') { jumpBtn.innerHTML = '점프<br />2단'; hudGuide.textContent = '3단계 레이싱 · 부스터 패드 가속 · 허들 점프 돌파'; initRacing(); }
    }

    function returnToLobby() {
      if (isLayoutEditing) setLayoutEditMode(false);
      activeGame = null; isGameEnded = false; clearRemoteRigsFromModeGroup(); clearSceneMode();
      endModal.classList.remove('active'); settingsPanel.classList.remove('open'); gameHud.classList.remove('active');
      touchControls.classList.remove('active'); hudGuide.classList.remove('active'); crosshair.classList.remove('active'); fireBtn.classList.remove('active');
      const duelBar = document.getElementById('duel-loadout-bar'); if (duelBar) duelBar.style.display = 'none';
      lobbyScreen.classList.remove('hidden'); renderBestSummary();
    }

    function saveBest(key, value, lowerBetter) {
      const prev = parseFloat(localStorage.getItem(key) || '');
      if (!Number.isFinite(prev) || (lowerBetter ? value < prev : value > prev)) localStorage.setItem(key, String(value));
    }
    function renderBestSummary() {
      const obbyT = localStorage.getItem('obby_time'), shootS = localStorage.getItem('shooter_score'), simG = localStorage.getItem('sim_gems'), parts = [];
      if (obbyT) parts.push(`오비 ${Number(obbyT).toFixed(1)}s`);
      if (shootS) parts.push(`슈터 ${shootS}점`);
      if (simG) parts.push(`젬 ${simG}개`);
      document.getElementById('best-record-summary').textContent = parts.length ? `최고 기록: ${parts.join(' · ')}` : '최고 기록이 자동으로 저장됩니다.';
    }

    document.querySelectorAll('.play-card-btn').forEach(btn => btn.addEventListener('click', () => startGameMode(btn.dataset.game)));
    document.getElementById('back-lobby-btn').addEventListener('click', returnToLobby);
    document.getElementById('modal-lobby-btn').addEventListener('click', returnToLobby);
    document.getElementById('ingame-reset-btn').addEventListener('click', () => { if (activeGame) startGameMode(activeGame); });
    document.getElementById('modal-retry-btn').addEventListener('click', () => { if (activeGame) startGameMode(activeGame); });
    document.getElementById('ingame-invite-btn').addEventListener('click', copyInviteLink);
    document.getElementById('new-room-btn').addEventListener('click', createNewRoom);

    const toggleSettings = (e) => { e.stopPropagation(); settingsPanel.classList.toggle('open'); };
    document.getElementById('lobby-settings-btn').addEventListener('click', toggleSettings);
    document.getElementById('ingame-settings-btn').addEventListener('click', toggleSettings);
    yawSensSlider.addEventListener('input', (e) => applyYawSensitivity(e.target.value));
    pitchSensSlider.addEventListener('input', (e) => applyPitchSensitivity(e.target.value));
    document.querySelectorAll('.yaw-preset').forEach(btn => btn.addEventListener('click', () => applyYawSensitivity(btn.dataset.val)));
    document.querySelectorAll('.pitch-preset').forEach(btn => btn.addEventListener('click', () => applyPitchSensitivity(btn.dataset.val)));
    invertXBtn.addEventListener('click', (e) => { e.stopPropagation(); invertX = !invertX; applyInvertButtons(); });
    invertYBtn.addEventListener('click', (e) => { e.stopPropagation(); invertY = !invertY; applyInvertButtons(); });
    document.querySelectorAll('.duel-wep-btn').forEach(btn => btn.addEventListener('click', (e) => { e.stopPropagation(); duel.weapon = btn.dataset.wep; syncDuelLoadoutUI(); showToast(`${(DUEL_WEAPONS[duel.weapon]||{}).name||duel.weapon} 장착`); }));
    document.getElementById('duel-armor-btn')?.addEventListener('click', (e) => { e.stopPropagation(); applyDuelArmor(duel.armorTier === 'heavy' ? 'light' : 'heavy'); });
    document.querySelectorAll('.perf-preset').forEach(btn => btn.addEventListener('click', () => applyPerformanceMode(btn.dataset.mode)));
    window.addEventListener('resize', () => { camera.aspect = window.innerWidth / window.innerHeight; camera.updateProjectionMatrix(); renderer.setSize(window.innerWidth, window.innerHeight); });

    const clock = new THREE.Clock(); let netSyncAccum = 0;
    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05), elapsed = clock.elapsedTime; netSyncAccum += dt;
      if (activeGame === 'obby') updateObby(dt, elapsed);
      else if (activeGame === 'shooter') updateShooter(dt, elapsed);
      else if (activeGame === 'survival') updateSurvival(dt, elapsed);
      else if (activeGame === 'simulator') updateSimulator(dt, elapsed);
      else if (activeGame === 'duel1v1') updateDuel1v1(dt, elapsed);
      else if (activeGame === 'racing') updateRacing(dt, elapsed);
      if (activeGame) { updateRemotePlayers(dt, elapsed); renderer.render(scene, camera); }
      if (netSyncAccum >= 0.08) { netSyncAccum = 0; broadcastPlayerState(); refreshRoomUI(); }
    }
    window.__hubBooted = true;
    connectRoomChannel(); renderBestSummary(); animate();
  __CLOSE_SCRIPT__
  <script>
    (function() {
      var DEFAULT_SB_URL = 'https://udxrdaczdvippxxzjwlo.supabase.co';
      var DEFAULT_SB_KEY = 'sb_publishable_yzzYqPH_0lEF507aJRdIFA_5EL9hdvA';
      function refreshSelectableTexts() {
        var uIn = document.getElementById('supabase-url-input'), kIn = document.getElementById('supabase-key-input');
        var uTxt = document.getElementById('drag-sb-url-text'), kTxt = document.getElementById('drag-sb-key-text');
        var linkTxt = document.getElementById('drag-invite-link-text'), codeEl = document.getElementById('room-code-display');
        if (uTxt) uTxt.textContent = (uIn && uIn.value.trim()) ? uIn.value.trim() : DEFAULT_SB_URL;
        if (kTxt) kTxt.textContent = (kIn && kIn.value.trim()) ? kIn.value.trim() : DEFAULT_SB_KEY;
        var rawCode = codeEl ? codeEl.textContent : '', m = rawCode.match(/BLX-[A-Z0-9_-]+/i);
        var room = m ? m[0].toUpperCase() : 'BLX-ROOM', base = window.location.href.split('#')[0].split('?')[0];
        if (linkTxt) linkTxt.textContent = base + '?room=' + room + '#room=' + room;
      }
      document.addEventListener('DOMContentLoaded', refreshSelectableTexts);
      document.addEventListener('input', refreshSelectableTexts);
      setInterval(refreshSelectableTexts, 600);
    })();
  __CLOSE_SCRIPT__
</body>
</html>
  </script>
</body>
</html>
```

---

  
