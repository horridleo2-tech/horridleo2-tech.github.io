아래에 **3개의 게임(OVERDRIVE, CRIMSON SANCTUM, BLOX ARCADE 3D)**을 하나로 통합한 **앱스토어 스타일의 GAME LOBBY** 단일 HTML 코드를 작성했습니다.

### 주요 구현 구조
1. **앱스토어 스타일 GAME LOBBY UI**
   - 상단 검색창 및 카테고리 필터(`전체`, `레이싱`, `액션/서바이버`, `3D 멀티`)
   - **TODAY'S PICK** 추천 배너 및 앱스토어 카드 그리드(스퀘어클 앱 아이콘, 평점, 장르/엔진 정보, `실행` 버튼, `상세 정보` 모달)
2. **안전한 격리 실행 & 리소스 정리 (`iframe` 동적 마운트)**
   - 각 게임이 서로 다른 Three.js 버전(`0.149.0 UMD` vs `0.169.0 ES Module`)과 동일한 DOM ID(`#hud`, `#screen-title` 등), 전역 CSS/이벤트를 사용하므로, 게임을 실행할 때 전용 `<iframe>`에 마운트하여 충돌 없이 원본 그대로 100% 동작하도록 구성했습니다.
   - 상단 **`‹ GAME LOBBY`** 바(재시작 / 전체화면 버튼 포함)를 통해 로비로 돌아오면 기존 게임 `<iframe>`을 완전히 해제하여 WebGL, 오디오, 멀티플레이 소켓이 깔끔하게 종료됩니다.

---

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GAME LOBBY // App Store Arcade Hub</title>
  <style>
    :root {
      --bg: #090b10;
      --bg-elevated: #121622;
      --card: rgba(24, 29, 44, 0.82);
      --card-border: rgba(255, 255, 255, 0.1);
      --text: #f5f7ff;
      --muted: #9aa6c1;
      --blue: #0a84ff;
      --blue-hover: #3399ff;
      --cyan: #38e4ff;
      --pink: #ff375f;
      --gold: #ffd60a;
      --green: #30d158;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', 'Malgun Gothic', 'Segoe UI', sans-serif;
      overflow: hidden;
    }

    /* ==================== APP STORE LOBBY ==================== */
    #lobby-view {
      position: fixed;
      inset: 0;
      overflow-y: auto;
      padding: 24px 20px 48px;
      background:
        radial-gradient(circle at 12% 10%, rgba(10, 132, 255, 0.2), transparent 40%),
        radial-gradient(circle at 88% 15%, rgba(255, 55, 95, 0.16), transparent 42%),
        radial-gradient(circle at 50% 90%, rgba(48, 209, 88, 0.12), transparent 48%),
        linear-gradient(180deg, #090b10 0%, #0d121d 100%);
    }
    #lobby-view.hidden { display: none; }

    .store-wrap {
      max-width: 1140px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    /* Top Header */
    .store-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 16px;
      flex-wrap: wrap;
      padding-bottom: 16px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .store-brand {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .store-logo-icon {
      width: 48px;
      height: 48px;
      border-radius: 13px;
      background: linear-gradient(145deg, #0a84ff, #5e5ce6);
      display: grid;
      place-items: center;
      box-shadow: 0 10px 26px rgba(10, 132, 255, 0.35);
      flex-shrink: 0;
    }

    .store-kicker {
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.6px;
      color: var(--cyan);
      text-transform: uppercase;
      margin-bottom: 2px;
    }

    .store-title {
      font-size: clamp(24px, 3.6vw, 34px);
      font-weight: 900;
      letter-spacing: -0.6px;
      line-height: 1.1;
    }

    .store-controls {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .search-box {
      position: relative;
      display: flex;
      align-items: center;
    }

    .search-box input {
      width: min(240px, 68vw);
      padding: 9px 14px 9px 34px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.12);
      background: rgba(255, 255, 255, 0.07);
      color: #fff;
      font-size: 13.5px;
      outline: none;
      transition: border-color 0.15s, background 0.15s;
    }
    .search-box input:focus {
      border-color: var(--blue);
      background: rgba(255, 255, 255, 0.11);
    }
    .search-box svg {
      position: absolute;
      left: 11px;
      opacity: 0.55;
      pointer-events: none;
    }

    /* Filter Chips */
    .category-bar {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }

    .cat-pill {
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.12);
      background: rgba(255, 255, 255, 0.05);
      color: var(--muted);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .cat-pill:hover { color: #fff; background: rgba(255, 255, 255, 0.1); }
    .cat-pill.active {
      background: var(--blue);
      border-color: var(--blue);
      color: #fff;
      box-shadow: 0 4px 16px rgba(10, 132, 255, 0.35);
    }

    /* Featured Hero Banner (Today Tab Style) */
    .hero-banner {
      position: relative;
      border-radius: 24px;
      padding: 26px 28px;
      background:
        linear-gradient(125deg, rgba(16, 26, 48, 0.96) 0%, rgba(20, 34, 64, 0.88) 55%, rgba(9, 132, 255, 0.25) 100%);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 22px 50px rgba(0, 0, 0, 0.42);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
      flex-wrap: wrap;
      overflow: hidden;
    }

    .hero-left {
      flex: 1 1 380px;
      z-index: 2;
    }

    .hero-tag {
      display: inline-block;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.4px;
      color: #64d2ff;
      background: rgba(100, 210, 255, 0.14);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero-title {
      font-size: clamp(24px, 3.2vw, 34px);
      font-weight: 900;
      letter-spacing: -0.5px;
      margin-bottom: 8px;
    }

    .hero-desc {
      font-size: 14px;
      color: #c6d2ea;
      line-height: 1.55;
      max-width: 580px;
      margin-bottom: 16px;
    }

    .hero-actions {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .hero-right {
      display: flex;
      align-items: center;
      gap: 14px;
      z-index: 2;
    }

    .hero-squircle {
      width: 108px;
      height: 108px;
      border-radius: 24px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
      overflow: hidden;
      flex-shrink: 0;
    }

    .hero-dots {
      display: flex;
      gap: 6px;
      margin-top: 14px;
    }
    .hero-dot {
      width: 24px;
      height: 5px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.22);
      border: none;
      cursor: pointer;
      transition: all 0.2s;
    }
    .hero-dot.active {
      width: 38px;
      background: #fff;
    }

    /* Section Header */
    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }
    .section-head h2 {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: -0.3px;
    }
    .section-head span {
      font-size: 13px;
      color: var(--muted);
      font-weight: 600;
    }

    /* App Store Cards Grid */
    .apps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 16px;
    }

    .app-card {
      background: var(--card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--card-border);
      border-radius: 22px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
      transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
    }
    .app-card:hover {
      transform: translateY(-4px);
      border-color: rgba(255, 255, 255, 0.24);
      box-shadow: 0 18px 36px rgba(0, 0, 0, 0.36);
    }

    .app-top {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .app-icon {
      width: 68px;
      height: 68px;
      border-radius: 17px;
      overflow: hidden;
      flex-shrink: 0;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.38);
    }

    .app-meta {
      flex: 1;
      min-width: 0;
    }

    .app-name {
      font-size: 17px;
      font-weight: 800;
      color: #fff;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .app-sub {
      font-size: 12.5px;
      color: var(--muted);
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .app-tags-inline {
      display: flex;
      gap: 6px;
      margin-top: 6px;
      flex-wrap: wrap;
    }
    .mini-chip {
      font-size: 10.5px;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 6px;
      background: rgba(255, 255, 255, 0.08);
      color: #d7e2f8;
    }

    .btn-get {
      background: rgba(10, 132, 255, 0.16);
      color: #409cff;
      border: 1px solid rgba(10, 132, 255, 0.35);
      border-radius: 999px;
      padding: 7px 18px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.15s;
      flex-shrink: 0;
    }
    .btn-get:hover {
      background: var(--blue);
      color: #fff;
      border-color: var(--blue);
    }

    .btn-primary-pill {
      background: var(--blue);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 10px 22px;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(10, 132, 255, 0.35);
      transition: background 0.15s, transform 0.15s;
    }
    .btn-primary-pill:hover { background: var(--blue-hover); transform: translateY(-1px); }

    .btn-secondary-pill {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 999px;
      padding: 10px 18px;
      font-size: 13.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-secondary-pill:hover { background: rgba(255, 255, 255, 0.16); }

    /* App Store Metrics Strip */
    .app-metrics {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background: rgba(0, 0, 0, 0.24);
      border-radius: 14px;
      padding: 9px 6px;
      text-align: center;
    }
    .metric-cell {
      display: flex;
      flex-direction: column;
      gap: 2px;
      border-right: 1px solid rgba(255, 255, 255, 0.08);
    }
    .metric-cell:last-child { border-right: none; }
    .metric-val { font-size: 13px; font-weight: 800; color: #fff; }
    .metric-lbl { font-size: 10px; font-weight: 700; color: var(--muted); }

    .app-summary {
      font-size: 13px;
      color: #c2cde2;
      line-height: 1.5;
    }

    .app-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding-top: 4px;
    }
    .info-link {
      background: none;
      border: none;
      color: #64d2ff;
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      padding: 4px 0;
    }
    .info-link:hover { text-decoration: underline; }

    /* ==================== APP DETAIL MODAL ==================== */
    #detail-modal {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(5, 7, 12, 0.78);
      backdrop-filter: blur(10px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    #detail-modal.open { display: flex; }

    .detail-sheet {
      width: min(560px, 95vw);
      max-height: 88vh;
      overflow-y: auto;
      background: #141926;
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 26px;
      padding: 24px;
      box-shadow: 0 28px 70px rgba(0, 0, 0, 0.6);
    }

    .detail-head {
      display: flex;
      gap: 16px;
      align-items: center;
      margin-bottom: 18px;
    }

    .detail-section {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
    }
    .detail-section h4 {
      font-size: 13px;
      font-weight: 800;
      color: var(--muted);
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
    }
    .detail-section p, .detail-section li {
      font-size: 13.5px;
      color: #d7e0f2;
      line-height: 1.55;
    }
    .detail-section ul {
      padding-left: 18px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    /* ==================== GAME VIEWPORT SHELL ==================== */
    #player-shell {
      position: fixed;
      inset: 0;
      z-index: 50;
      display: none;
      flex-direction: column;
      background: #000;
    }
    #player-shell.active { display: flex; }

    .system-bar {
      height: 40px;
      background: rgba(13, 17, 27, 0.96);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      padding: 0 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
      z-index: 2;
    }

    .sys-back-btn {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 999px;
      padding: 5px 13px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }
    .sys-back-btn:hover { background: rgba(10, 132, 255, 0.35); border-color: var(--blue); }

    .sys-title {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 13px;
      font-weight: 800;
      color: #e6eeff;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--green);
      box-shadow: 0 0 8px var(--green);
      flex-shrink: 0;
    }

    .sys-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .sys-mini-btn {
      background: rgba(255, 255, 255, 0.08);
      color: #d6e2fa;
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 8px;
      padding: 4px 10px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .sys-mini-btn:hover { background: rgba(255, 255, 255, 0.18); color: #fff; }

    #iframe-host {
      flex: 1;
      width: 100%;
      position: relative;
      background: #000;
    }

    .game-frame {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: block;
    }

    @media (max-width: 640px) {
      #lobby-view { padding: 16px 14px 36px; }
      .hero-banner { padding: 20px 18px; }
      .hero-squircle { width: 82px; height: 82px; border-radius: 20px; }
      .apps-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- ==================== 1. APP STORE GAME LOBBY ==================== -->
  <div id="lobby-view">
    <div class="store-wrap">
      <header class="store-header">
        <div class="store-brand">
          <div class="store-logo-icon">
            <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="3" width="7" height="7" rx="2"/>
              <rect x="14" y="3" width="7" height="7" rx="2"/>
              <rect x="3" y="14" width="7" height="7" rx="2"/>
              <rect x="14" y="14" width="7" height="7" rx="2"/>
            </svg>
          </div>
          <div>
            <div class="store-kicker">Unified Arcade Store</div>
            <h1 class="store-title">GAME LOBBY</h1>
          </div>
        </div>

        <div class="store-controls">
          <div class="search-box">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2">
              <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
            </svg>
            <input type="text" id="store-search" placeholder="게임 이름, 장르 검색..." />
          </div>
        </div>
      </header>

      <div class="category-bar" id="category-bar">
        <button class="cat-pill active" data-cat="all">전체 게임 (3)</button>
        <button class="cat-pill" data-cat="racing">레이싱</button>
        <button class="cat-pill" data-cat="survivor">액션 / 서바이버</button>
        <button class="cat-pill" data-cat="arcade">3D 멀티 허브</button>
      </div>

      <!-- Featured Hero -->
      <section class="hero-banner" id="hero-banner">
        <div class="hero-left">
          <span class="hero-tag" id="hero-tag">TODAY'S PICK // 3D RACING</span>
          <h2 class="hero-title" id="hero-title">OVERDRIVE</h2>
          <p class="hero-desc" id="hero-desc"></p>
          <div class="hero-actions">
            <button class="btn-primary-pill" id="hero-play-btn">▶ 지금 플레이</button>
            <button class="btn-secondary-pill" id="hero-info-btn">상세 정보</button>
          </div>
          <div class="hero-dots" id="hero-dots"></div>
        </div>
        <div class="hero-right">
          <div class="hero-squircle" id="hero-icon"></div>
        </div>
      </section>

      <!-- Games List -->
      <div class="section-head">
        <h2>등록된 게임</h2>
        <span id="visible-count">총 3개 타이틀</span>
      </div>

      <section class="apps-grid" id="apps-grid"></section>
    </div>
  </div>

  <!-- ==================== 2. APP DETAIL MODAL ==================== -->
  <div id="detail-modal">
    <div class="detail-sheet">
      <div class="detail-head">
        <div class="app-icon" id="dt-icon"></div>
        <div style="flex:1; min-width:0;">
          <h3 id="dt-title" style="font-size:21px; font-weight:900;"></h3>
          <p id="dt-sub" style="font-size:13px; color:var(--muted); margin-top:3px;"></p>
          <div style="display:flex; gap:8px; margin-top:10px; flex-wrap:wrap;">
            <button class="btn-primary-pill" id="dt-play-btn" style="padding:8px 20px; font-size:13px;">▶ 게임 실행</button>
            <button class="btn-secondary-pill" id="dt-close-btn" style="padding:8px 16px; font-size:13px;">닫기</button>
          </div>
        </div>
      </div>

      <div class="app-metrics" id="dt-metrics"></div>

      <div class="detail-section">
        <h4>게임 소개</h4>
        <p id="dt-desc"></p>
      </div>

      <div class="detail-section">
        <h4>주요 특징</h4>
        <ul id="dt-features"></ul>
      </div>

      <div class="detail-section">
        <h4>조작 안내</h4>
        <p id="dt-controls"></p>
      </div>
    </div>
  </div>

  <!-- ==================== 3. IN-GAME VIEWPORT SHELL ==================== -->
  <div id="player-shell">
    <div class="system-bar">
      <button class="sys-back-btn" id="btn-back-lobby">‹ GAME LOBBY</button>
      <div class="sys-title">
        <span class="live-dot"></span>
        <span id="running-game-title">GAME</span>
      </div>
      <div class="sys-actions">
        <button class="sys-mini-btn" id="btn-reload-game">↻ 재시작</button>
        <button class="sys-mini-btn" id="btn-fullscreen">⛶ 전체화면</button>
      </div>
    </div>
    <div id="iframe-host"></div>
  </div>

  <!-- ======================================================================= -->
  <!-- EMBEDDED GAME 1: OVERDRIVE // 3D Hypercar Racing                        -->
  <!-- ======================================================================= -->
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
    :root {
      --cyan: #00f0ff;
      --magenta: #ff1e6e;
      --amber: #ffb800;
      --red: #ff2a3c;
      --border-glow: rgba(0, 240, 255, 0.42);
    }

    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden; background: #070d1f;
      font-family: 'Rajdhani', system-ui, -apple-system, sans-serif;
      color: #eef6ff;
    }

    #canvas-wrap { position: fixed; inset: 0; z-index: 1; }
    canvas { display: block; width: 100%; height: 100%; }

    #nitro-vignette {
      position: fixed; inset: 0; z-index: 2; pointer-events: none;
      box-shadow: inset 0 0 110px rgba(0, 240, 255, 0.55);
      opacity: 0; transition: opacity 0.14s linear;
    }

    #hud {
      position: fixed; inset: 0; z-index: 10; pointer-events: none;
      display: none; padding: 16px 22px;
    }
    #hud.active { display: block; }

    .panel {
      background: linear-gradient(135deg, rgba(8, 12, 26, 0.84), rgba(14, 18, 38, 0.72));
      border: 1px solid var(--border-glow);
      box-shadow: 0 0 16px rgba(0, 240, 255, 0.14);
      clip-path: polygon(12px 0, 100% 0, 100% calc(100% - 12px), calc(100% - 12px) 100%, 0 100%, 0 12px);
    }

    .hud-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 14px; }
    .score-box { padding: 10px 18px; min-width: 230px; }
    .label {
      font-size: 11px; letter-spacing: 2.3px; text-transform: uppercase;
      color: rgba(180, 220, 255, 0.78); font-weight: 700;
    }
    .score-val {
      font-family: 'Orbitron', sans-serif; font-size: 30px; font-weight: 900;
      color: #fff; text-shadow: 0 0 12px rgba(0, 240, 255, 0.5); line-height: 1.05;
    }
    .combo-row { display: flex; align-items: center; gap: 10px; margin-top: 4px; font-size: 14px; font-weight: 700; }
    .combo-badge {
      padding: 2px 9px; border-radius: 3px;
      background: linear-gradient(90deg, var(--magenta), #ff6b35);
      color: #fff; font-family: 'Orbitron', sans-serif; font-size: 13px;
    }

    .timer-box { padding: 10px 24px; text-align: center; min-width: 220px; border-color: rgba(255, 184, 0, 0.5); }
    .timer-val {
      font-family: 'Orbitron', sans-serif; font-size: 36px; font-weight: 900;
      color: var(--amber); text-shadow: 0 0 14px rgba(255, 184, 0, 0.5); line-height: 1;
    }
    .timer-val.critical { color: var(--red); animation: pulseCrit 0.45s infinite alternate; }
    @keyframes pulseCrit { from { transform: scale(1); } to { transform: scale(1.06); } }
    .sector-info { font-size: 13px; font-weight: 700; letter-spacing: 1.5px; color: var(--cyan); margin-top: 3px; }

    .right-top { display: flex; flex-direction: column; align-items: flex-end; gap: 8px; }
    .integrity-box { padding: 10px 18px; min-width: 215px; }
    .bar-track {
      width: 100%; height: 10px; background: rgba(255,255,255,0.1);
      margin-top: 6px; overflow: hidden;
      clip-path: polygon(4px 0, 100% 0, calc(100% - 4px) 100%, 0 100%);
    }
    .bar-fill { height: 100%; width: 100%; transition: width 0.1s linear; }
    #integrity-fill { background: linear-gradient(90deg, #ff2a3c, #ffb800 50%, #00f0ff); }
    .hud-controls-mini { display: flex; gap: 8px; pointer-events: auto; }
    .mini-btn {
      background: rgba(10, 16, 32, 0.85); border: 1px solid rgba(0, 240, 255, 0.4);
      color: #d8f4ff; padding: 6px 12px; font-family: 'Orbitron', sans-serif;
      font-size: 11px; letter-spacing: 1px; cursor: pointer;
    }
    .mini-btn:hover { background: rgba(0, 240, 255, 0.22); border-color: var(--cyan); }

    #callout-feed {
      position: fixed; top: 19%; left: 50%; transform: translateX(-50%);
      display: flex; flex-direction: column; align-items: center; gap: 6px;
      pointer-events: none; z-index: 12;
    }
    .callout {
      font-family: 'Orbitron', sans-serif; font-weight: 900; font-size: 19px;
      letter-spacing: 2px; padding: 6px 18px;
      background: rgba(8, 12, 26, 0.86); border-left: 4px solid var(--cyan);
      animation: calloutAnim 1.3s forwards ease-out;
    }
    @keyframes calloutAnim {
      0% { opacity: 0; transform: translateY(16px) scale(0.86); }
      15% { opacity: 1; transform: translateY(0) scale(1.04); }
      75% { opacity: 1; transform: translateY(-6px) scale(1); }
      100% { opacity: 0; transform: translateY(-24px) scale(0.95); }
    }

    .hud-bottom {
      position: fixed; bottom: 18px; left: 22px; right: 22px;
      display: flex; justify-content: space-between; align-items: flex-end;
    }
    .stats-card { padding: 11px 18px; min-width: 240px; }
    .stat-row { display: flex; justify-content: space-between; gap: 16px; font-size: 14px; font-weight: 600; margin: 2px 0; }
    .stat-row span:last-child { font-family: 'Orbitron', sans-serif; color: var(--cyan); }

    .speedo-card { padding: 12px 22px 14px; min-width: 300px; display: flex; flex-direction: column; align-items: flex-end; }
    .speed-row { display: flex; align-items: baseline; gap: 12px; }
    .gear-badge {
      font-family: 'Orbitron', sans-serif; font-size: 22px; font-weight: 900;
      color: var(--magenta); border: 1px solid rgba(255, 30, 110, 0.65);
      padding: 2px 10px; background: rgba(255, 30, 110, 0.16);
    }
    .gear-badge.rev { color: #ffffff; border-color: #ffb800; background: rgba(255, 184, 0, 0.25); }
    .speed-num {
      font-family: 'Orbitron', sans-serif; font-size: 52px; font-weight: 900;
      line-height: 0.95; color: #fff; text-shadow: 0 0 18px rgba(0, 240, 255, 0.55);
    }
    .speed-unit { font-size: 14px; font-weight: 700; letter-spacing: 2px; color: var(--cyan); }
    .rpm-row { width: 100%; display: flex; justify-content: space-between; font-size: 11px; color: #9fc4ea; margin-top: 6px; font-family: 'Orbitron', sans-serif; }
    .rpm-track { width: 100%; height: 8px; background: rgba(255,255,255,0.1); margin-top: 3px; overflow: hidden; }
    #rpm-fill {
      height: 100%; width: 0%;
      background: linear-gradient(90deg, #00f0ff 0%, #00ff9d 58%, #ffb800 82%, #ff1e6e 100%);
    }
    .nitro-row { width: 100%; display: flex; align-items: center; gap: 10px; margin-top: 9px; }
    .nitro-label {
      font-family: 'Orbitron', sans-serif; font-size: 11px; font-weight: 700;
      color: var(--cyan); letter-spacing: 1.5px; white-space: nowrap;
    }
    #nitro-fill { background: linear-gradient(90deg, #0077ff, #00f0ff, #ffffff); }

    #screen-title {
      position: fixed; inset: 0; z-index: 30;
      display: flex; flex-direction: column; justify-content: space-between;
      padding: 20px 28px;
      background: linear-gradient(90deg, rgba(4, 7, 16, 0.88) 0%, rgba(4, 7, 16, 0.44) 46%, rgba(4, 7, 16, 0.08) 100%);
      pointer-events: none;
    }
    #screen-title.hidden { display: none; }

    .title-header { display: flex; justify-content: space-between; align-items: flex-start; pointer-events: auto; }
    .game-logo {
      font-family: 'Orbitron', sans-serif; font-size: clamp(30px, 4.5vw, 52px);
      font-weight: 900; letter-spacing: 7px; margin: 0;
      background: linear-gradient(90deg, #ffffff 0%, #00f0ff 48%, #ff1e6e 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    .subtitle { font-size: 13px; letter-spacing: 3.5px; text-transform: uppercase; color: rgba(200, 230, 255, 0.82); }

    .garage-body { display: flex; justify-content: space-between; align-items: flex-end; gap: 20px; pointer-events: auto; }

    .garage-left {
      width: min(465px, 94vw);
      max-height: 82vh; overflow-y: auto;
      padding: 16px 20px;
      background: linear-gradient(155deg, rgba(8, 12, 26, 0.90), rgba(14, 19, 40, 0.82));
      border: 1px solid rgba(0, 240, 255, 0.42);
      clip-path: polygon(16px 0, 100% 0, 100% calc(100% - 16px), calc(100% - 16px) 100%, 0 100%, 0 16px);
    }

    .tab-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-bottom: 10px; }
    .course-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; margin-bottom: 12px; }
    .sel-tab {
      padding: 7px 6px; cursor: pointer; text-align: center;
      background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.18);
      color: #b9d5f4; font-family: 'Orbitron', sans-serif; font-size: 10px; font-weight: 700;
      letter-spacing: 0.5px; transition: all 0.14s;
    }
    .sel-tab:hover { border-color: var(--cyan); color: #fff; }
    .sel-tab.active { background: rgba(0, 240, 255, 0.22); border-color: var(--cyan); color: #fff; }
    .sel-tab.course-active { background: rgba(255, 30, 110, 0.22); border-color: var(--magenta); color: #fff; }

    .car-title { font-family: 'Orbitron', sans-serif; font-size: 20px; font-weight: 900; color: #fff; }
    .car-origin { font-size: 12px; font-weight: 700; letter-spacing: 1.8px; color: var(--amber); margin-bottom: 6px; }
    .car-desc { font-size: 13px; color: rgba(210, 232, 255, 0.84); line-height: 1.3; margin-bottom: 10px; }

    .spec-bars { display: flex; flex-direction: column; gap: 5px; margin-bottom: 10px; }
    .spec-row { display: flex; align-items: center; gap: 10px; font-size: 11px; font-weight: 700; }
    .spec-name { width: 86px; letter-spacing: 1px; color: #9fc4ea; }
    .spec-track { flex: 1; height: 6px; background: rgba(255,255,255,0.1); overflow: hidden; }
    .spec-fill { height: 100%; background: linear-gradient(90deg, #00f0ff, #58ffcb); transition: width 0.2s ease; }
    .spec-num { width: 54px; text-align: right; font-family: 'Orbitron', sans-serif; color: #fff; font-size: 11px; }

    .paint-row { display: flex; align-items: center; gap: 8px; margin-bottom: 12px; }
    .paint-chip { width: 30px; height: 22px; cursor: pointer; border: 2px solid rgba(255,255,255,0.35); }
    .paint-chip.active { border-color: var(--cyan); transform: scale(1.1); }
    .paint-label { font-size: 13px; font-weight: 700; color: #dceeff; margin-left: 6px; }

    .controls-compact {
      display: grid; grid-template-columns: repeat(2, 1fr); gap: 5px 10px;
      padding: 8px 10px; margin-bottom: 12px;
      background: rgba(0,0,0,0.35); border: 1px solid rgba(255,255,255,0.08);
      font-size: 12px;
    }
    .key-cap {
      display: inline-block; padding: 1px 6px; margin-right: 4px;
      background: rgba(0, 240, 255, 0.14); border: 1px solid rgba(0, 240, 255, 0.5);
      font-family: 'Orbitron', sans-serif; font-size: 10px; color: var(--cyan);
    }

    .cta-btn {
      font-family: 'Orbitron', sans-serif; font-size: 16px; font-weight: 900;
      letter-spacing: 3px; padding: 13px 32px; cursor: pointer; border: none;
      color: #040812; width: 100%;
      background: linear-gradient(90deg, #00f0ff, #50ffcb);
      clip-path: polygon(12px 0, 100% 0, calc(100% - 12px) 100%, 0 100%);
    }
    .cta-btn:hover { filter: brightness(1.12); }
    .cta-btn.secondary { background: linear-gradient(90deg, #ff1e6e, #ff7043); color: #fff; width: auto; margin-left: 10px; }

    .showroom-badge {
      padding: 9px 14px; background: rgba(8, 12, 26, 0.78);
      border: 1px solid rgba(0, 240, 255, 0.35);
      font-family: 'Orbitron', sans-serif; font-size: 11px; letter-spacing: 1.8px; color: var(--cyan);
    }

    .overlay-screen {
      position: fixed; inset: 0; z-index: 40;
      display: flex; align-items: center; justify-content: center;
      background: rgba(4, 6, 14, 0.82);
    }
    .overlay-screen.hidden { display: none; }
    .modal-card {
      width: min(560px, 92vw); padding: 30px 32px; text-align: center;
      background: linear-gradient(155deg, rgba(10, 14, 30, 0.96), rgba(16, 20, 44, 0.9));
      border: 1px solid rgba(0, 240, 255, 0.45);
      clip-path: polygon(20px 0, 100% 0, 100% calc(100% - 20px), calc(100% - 20px) 100%, 0 100%, 0 20px);
    }
    .results-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin: 18px 0 22px; text-align: left; }
    .res-item { padding: 10px 14px; background: rgba(255,255,255,0.05); border-left: 3px solid var(--cyan); }
    .res-val { font-family: 'Orbitron', sans-serif; font-size: 21px; font-weight: 700; color: #fff; }
    .rank-badge { font-family: 'Orbitron', sans-serif; font-size: 44px; font-weight: 900; color: var(--amber); margin: 4px 0; }

    @media (max-width: 820px) {
      .showroom-badge { display: none; }
      #screen-title { padding: 12px; }
      .hud-bottom { flex-direction: column; align-items: stretch; gap: 10px; }
    }

    #speed-lines { position:fixed; inset:0; z-index:3; pointer-events:none; opacity:0; transition:opacity .12s linear; background:repeating-conic-gradient(from 0deg at 50% 50%, transparent 0deg 5deg, rgba(0,240,255,.20) 5.25deg 5.5deg, transparent 5.8deg 11deg); -webkit-mask-image:radial-gradient(ellipse at center, transparent 40%, #000 78%); mask-image:radial-gradient(ellipse at center, transparent 40%, #000 78%); }
    body.speed-rush #speed-lines { opacity:.78; }
    body.overdrive-fever #speed-lines { opacity:1; }
    #hud-combo { transition:transform .12s ease, box-shadow .12s ease; }
    #touch-controls { display:none; position:fixed; z-index:25; inset:auto 14px 18px; pointer-events:none; justify-content:space-between; align-items:flex-end; gap:10px; }
    .touch-steer,.touch-actions { display:flex; gap:8px; pointer-events:auto; align-items:flex-end; flex-wrap:wrap; }
    .touch-btn { min-width:54px; min-height:52px; padding:8px 12px; border:1px solid rgba(0,240,255,.55); border-radius:10px; color:#eafaff; background:rgba(5,14,30,.68); backdrop-filter:blur(8px); font:700 11px 'Orbitron',sans-serif; touch-action:none; }
    .touch-btn.pressed { background:rgba(0,240,255,.42); transform:scale(.96); }
    .touch-btn.boost { border-color:#ffb800; color:#ffdb70; }
    body.overdrive-fever #hud-combo { box-shadow:0 0 22px rgba(0,240,255,.75),0 0 34px rgba(255,184,0,.35); transform:scale(1.08); }
    body.overdrive-fever #nitro-vignette { box-shadow:inset 0 0 130px rgba(0,240,255,.62),inset 0 0 210px rgba(255,30,110,.28); }
    @media (pointer:coarse), (max-width:820px) {
      #touch-controls { display:flex; }
      #hud { padding:10px; }
      .score-box { min-width:0; padding:7px 10px; }
      .timer-box { min-width:0; padding:7px 12px; }
      .timer-val { font-size:25px; }
      .score-val { font-size:22px; }
      .integrity-box { min-width:0; padding:7px 10px; }
      .stats-card { min-width:0; }
      .speedo-card { min-width:0; }
      .hud-bottom { bottom:94px; left:10px; right:10px; }
      .touch-actions { max-width:58%; justify-content:flex-end; }
    }
    #boot-error { position:fixed; inset:0; z-index:9999; display:none; place-items:center; padding:24px; background:rgba(3,7,18,.96); color:#eef6ff; font-family:system-ui,sans-serif; }
    #boot-error .boot-card { width:min(680px,100%); padding:26px; border:1px solid rgba(0,240,255,.55); border-radius:14px; background:#0b1428; box-shadow:0 0 40px rgba(0,240,255,.12); }
    #boot-error h2 { margin:0 0 12px; color:#00f0ff; }
    #boot-error p, #boot-error li { line-height:1.6; color:#d5e4f7; }
    #boot-error code { color:#ffcf70; overflow-wrap:anywhere; }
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
        if (!window.__overdriveBooted && window.THREE) window.__showOverdriveBootError('3D 엔진은 불러왔지만 게임 초기화가 끝나지 않았습니다. 브라우저를 새로고침하고 오류 내용을 확인해 주세요.');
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
          window.__showOverdriveBootError('3D 엔진 다운로드가 차단되었습니다. 학교 네트워크에서 cdnjs.cloudflare.com 및 cdn.jsdelivr.net 접속을 허용해야 원래 3D 게임을 실행할 수 있습니다. 인터넷 연결을 확인한 뒤 새로고침해 주세요.');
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
      <p>이 파일은 HTML을 직접 열어도 실행되도록 일반 스크립트 방식으로 3D 엔진을 불러옵니다.</p>
      <p>학교 네트워크가 두 엔진 배포 사이트를 모두 차단하면 원래 3D 그래픽을 유지한 채 실행할 수 없습니다. 오류 내용에 표시된 사이트의 접속 허용이 필요합니다.</p>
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
          <button class="mini-btn" id="btn-camera">CAM: CHASE [C]</button><button class="mini-btn" id="btn-mute">AUDIO: ON</button>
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
        <div class="rpm-row"><span id="hud-eng-type">V8 TWIN-TURBO</span><span id="hud-rpm-txt">1100 RPM</span></div>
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

      <div class="showroom-badge" id="course-badge" style="color:#fff; border-color:rgba(255,30,110,0.5);">
        COURSE: NEO TOKYO EXPRESSWAY
      </div>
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

  <style>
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
    <button id="od-buy-tune">엔진 튜닝 300 C</button>
    <button id="od-buy-neon">네온 스킨 500 C</button>
  </div>

  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js">__CLOSE_SCRIPT__
  <script>
    window.__threeReady.then(function(THREE) {
      if (!THREE) return;

    const HYPERCARS = [
      {
        id: 'ferrari',
        short: 'FERRARI',
        name: 'FERRARI SF90 XX STRADALE',
        origin: 'MARANELLO, ITALY // 4.0L V8 TWIN-TURBO HYBRID',
        desc: '1,016 HP Maranello track weapon with fixed carbon rear wing, hood S-duct vents, and ferocious flat-plane V8 scream.',
        paints: [
          { name: 'Rosso Corsa', hex: 0xd9081f, metal: 0.55, rough: 0.18, caliper: 0xffc800, accent: 0x15171e },
          { name: 'Giallo Modena', hex: 0xffc400, metal: 0.45, rough: 0.18, caliper: 0xd9081f, accent: 0x15171e },
          { name: 'Nero Daytona', hex: 0x13161f, metal: 0.88, rough: 0.22, caliper: 0xe60023, accent: 0x2b303d }
        ],
        stats: { topSpeedKmh: 356, accel: 96, handling: 94, nitro: 91, grip: 1.07, driftSlip: 1.0 },
        engine: { label: 'V8 FLAT-PLANE', cyl: 8, pitchMult: 1.08, idle: 1150, redline: 8600, turbo: 0.55, rasp: 0.82 }
      },
      {
        id: 'lambo',
        short: 'LAMBORGHINI',
        name: 'LAMBORGHINI REVUELTO',
        origin: "SANT'AGATA, ITALY // 6.5L NATURALLY ASPIRATED V12",
        desc: '1,001 HP angular V12 flagship with signature Y-LED DRLs, high-exit hexagonal twin exhausts, and spine-tingling 9,500 RPM howl.',
        paints: [
          { name: 'Verde Mantis', hex: 0x67e815, metal: 0.62, rough: 0.18, caliper: 0x11131a, accent: 0x13151c },
          { name: 'Arancio Apodis', hex: 0xff4800, metal: 0.62, rough: 0.18, caliper: 0xffb800, accent: 0x13151c },
          { name: 'Grigio Acheso', hex: 0x3b4252, metal: 0.78, rough: 0.22, caliper: 0x67e815, accent: 0x111318 }
        ],
        stats: { topSpeedKmh: 362, accel: 95, handling: 88, nitro: 92, grip: 1.01, driftSlip: 1.08 },
        engine: { label: '6.5L V12 NA', cyl: 12, pitchMult: 1.18, idle: 1250, redline: 9500, turbo: 0.0, rasp: 0.96 }
      },
      {
        id: 'porsche',
        short: 'PORSCHE',
        name: 'PORSCHE 911 GT3 RS',
        origin: 'STUTTGART, GERMANY // 4.0L FLAT-6 (9,000 RPM)',
        desc: 'Pure motorsport downforce machine featuring iconic fastback roof, quad-point LED headlamps, and towering swan-neck DRS wing.',
        paints: [
          { name: 'Guards Red', hex: 0xdc1424, metal: 0.42, rough: 0.17, caliper: 0xffc800, accent: 0x15171e },
          { name: 'Shark Blue', hex: 0x008cff, metal: 0.45, rough: 0.17, caliper: 0xffc800, accent: 0x13161d },
          { name: 'GT Silver', hex: 0xb6c0ce, metal: 0.85, rough: 0.20, caliper: 0xd9081f, accent: 0x15171e }
        ],
        stats: { topSpeedKmh: 334, accel: 90, handling: 99, nitro: 87, grip: 1.16, driftSlip: 0.92 },
        engine: { label: '4.0L FLAT-6', cyl: 6, pitchMult: 1.12, idle: 1100, redline: 9000, turbo: 0.0, rasp: 0.86 }
      },
      {
        id: 'mclaren',
        short: 'MCLAREN',
        name: 'MCLAREN 765LT',
        origin: 'WOKING, UK // 4.0L TWIN-TURBO V8 LONGTAIL',
        desc: 'Ultralight carbon teardrop hyper-coupe with undercut aero doors, top-exit quad titanium exhausts, and explosive turbo punch.',
        paints: [
          { name: 'Papaya Spark', hex: 0xff6200, metal: 0.68, rough: 0.18, caliper: 0x00d8ff, accent: 0x12141c },
          { name: 'Lantana Purple', hex: 0x6d18a8, metal: 0.72, rough: 0.18, caliper: 0xffb800, accent: 0x11131a },
          { name: 'MSO Carbon Black', hex: 0x151822, metal: 0.86, rough: 0.20, caliper: 0xff6200, accent: 0x262b38 }
        ],
        stats: { topSpeedKmh: 352, accel: 96, handling: 95, nitro: 91, grip: 1.09, driftSlip: 0.98 },
        engine: { label: '4.0L V8 TURBO', cyl: 8, pitchMult: 0.96, idle: 1100, redline: 8500, turbo: 0.78, rasp: 0.70 }
      },
      {
        id: 'bugatti',
        short: 'BUGATTI',
        name: 'BUGATTI CHIRON SUPER SPORT',
        origin: 'MOLSHEIM, FRANCE // 8.0L QUAD-TURBO W16',
        desc: '1,578 HP quad-turbo W16 icon built for 400+ km/h dominance. Features signature horseshoe grille and silver C-line sweep.',
        paints: [
          { name: 'French Racing Blue', hex: 0x0b52ff, metal: 0.78, rough: 0.16, caliper: 0xd9081f, accent: 0x090b12 },
          { name: 'Nocturne Gold', hex: 0x11131a, metal: 0.90, rough: 0.19, caliper: 0xffb800, accent: 0xc28f2c },
          { name: 'Atlantic Crimson', hex: 0x9b0820, metal: 0.80, rough: 0.17, caliper: 0xffb800, accent: 0x0c0e14 }
        ],
        stats: { topSpeedKmh: 392, accel: 95, handling: 84, nitro: 99, grip: 0.98, driftSlip: 1.12 },
        engine: { label: '8.0L W16 QUAD', cyl: 16, pitchMult: 0.74, idle: 950, redline: 7200, turbo: 0.92, rasp: 0.62 }
      },
      {
        id: 'koenigsegg',
        short: 'KOENIGSEGG',
        name: 'KOENIGSEGG JESKO ABSOLUT',
        origin: 'ÄNGELHOLM, SWEDEN // 5.0L TWIN-TURBO V8',
        desc: '1,600 HP low-drag Swedish megacar with wraparound fighter-jet canopy, twin vertical rear stabilizers, and razor acceleration.',
        paints: [
          { name: 'Tang Orange', hex: 0xff5214, metal: 0.68, rough: 0.17, caliper: 0x00f0ff, accent: 0x13161f },
          { name: 'Crystal White', hex: 0xe6edf8, metal: 0.48, rough: 0.15, caliper: 0xff4200, accent: 0x13161f },
          { name: 'Graphite Carbon', hex: 0x1f2430, metal: 0.88, rough: 0.20, caliper: 0x52ff9b, accent: 0x0d1017 }
        ],
        stats: { topSpeedKmh: 398, accel: 98, handling: 90, nitro: 96, grip: 1.04, driftSlip: 1.04 },
        engine: { label: '5.0L V8 LST', cyl: 8, pitchMult: 1.02, idle: 1200, redline: 8800, turbo: 0.86, rasp: 0.88 }
      }
    ];

    const COURSES = [
      {
        id: 'tokyo',
        short: 'NEO TOKYO',
        name: 'NEO TOKYO EXPRESSWAY',
        skyTop: 0x050a1e, skyHor: 0x162658, fogColor: 0x0c1430, fogDensity: 0.0022,
        groundColor: 0x070b18, roadBg: '#151924', edgeLine: '#00e5ff', centerLine: '#ffb800',
        neonA: 0x00f0ff, neonB: 0xff1e6e, railColor: 0x3b4863,
        bldgColors: ['#00f0ff', '#ff1e6e', '#7e68ff'],
        sequence: ['straight', 'curve_left', 'hill', 's_curve', 'tunnel', 'overpass', 'bridge', 'hairpin_right', 'boost_straight']
      },
      {
        id: 'amalfi',
        short: 'AMALFI COAST',
        name: 'MONACO & AMALFI COASTAL HIGHWAY',
        skyTop: 0x131a42, skyHor: 0xff6a3c, fogColor: 0x261d3a, fogDensity: 0.0018,
        groundColor: 0x08203e, roadBg: '#1c1f29', edgeLine: '#ffffff', centerLine: '#ffaa2b',
        neonA: 0xffb800, neonB: 0x00d4ff, railColor: 0x5b6475,
        bldgColors: ['#ffd37a', '#ff825c', '#98e2ff'],
        sequence: ['curve_right', 'hill', 'bridge', 'hairpin_left', 'tunnel', 's_curve', 'boost_straight', 'curve_left', 'overpass']
      },
      {
        id: 'alpine',
        short: 'ALPINE PASS',
        name: 'SWISS ALPINE TOUGE PASS',
        skyTop: 0x061028, skyHor: 0x294d84, fogColor: 0x132244, fogDensity: 0.0020,
        groundColor: 0x0e182c, roadBg: '#191d28', edgeLine: '#72f2ff', centerLine: '#ffdd33',
        neonA: 0x50ffb1, neonB: 0x3ba8ff, railColor: 0x68768a,
        bldgColors: ['#8cf2ff', '#a8ffcf', '#ffd37a'],
        sequence: ['hill', 'hairpin_left', 's_curve', 'tunnel', 'hairpin_right', 'bridge', 'curve_left', 'hill', 'boost_straight']
      },
      {
        id: 'nevada',
        short: 'NEVADA CANYON',
        name: 'NEVADA HYPER-CANYON',
        skyTop: 0x0d091c, skyHor: 0xb83830, fogColor: 0x241326, fogDensity: 0.0017,
        groundColor: 0x231316, roadBg: '#1b1922', edgeLine: '#ff5522', centerLine: '#ffd200',
        neonA: 0xff5a1f, neonB: 0xffc800, railColor: 0x624d4a,
        bldgColors: ['#ff7b3a', '#ffd25a', '#ff3b6b'],
        sequence: ['boost_straight', 'curve_left', 'overpass', 's_curve', 'hill', 'curve_right', 'tunnel', 'boost_straight', 'bridge']
      }
    ];

    class RealEngineAudio {
      constructor() {
        this.ctx = null;
        this.muted = false;
        this.ready = false;
        this.master = null;
        this.oscFund = null;
        this.oscHarm2 = null;
        this.oscSub = null;
        this.engFilter = null;
        this.engResonance = null;
        this.engGain = null;
        this.intakeGain = null;
        this.turboOsc = null;
        this.turboGain = null;
        this.screechGain = null;
        this.noiseBuf = null;

        this.currentRpm = 1100;
        this.currentGear = 1;
        this.lastThrottle = 0;
        this.popCooldown = 0;
      }

      _makeDistortionCurve(amount = 28) {
        const n = 256;
        const curve = new Float32Array(n);
        for (let i = 0; i < n; i++) {
          const x = (i * 2) / n - 1;
          curve[i] = ((3 + amount) * x * 20 * (Math.PI / 180)) / (Math.PI + amount * Math.abs(x));
        }
        return curve;
      }

      init() {
        if (this.ready) {
          if (this.ctx.state === 'suspended') this.ctx.resume();
          return;
        }
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        this.ctx = new AudioCtx();
        if (this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
        this.master = this.ctx.createGain();
        this.master.gain.value = this.muted ? 0 : 0.42;
        this.master.connect(this.ctx.destination);

        const shaper = this.ctx.createWaveShaper();
        shaper.curve = this._makeDistortionCurve(12);
        shaper.oversample = '2x';

        this.engResonance = this.ctx.createBiquadFilter();
        this.engResonance.type = 'peaking';
        this.engResonance.frequency.value = 125;
        this.engResonance.Q.value = 1.35;
        this.engResonance.gain.value = 4.5;

        this.engFilter = this.ctx.createBiquadFilter();
        this.engFilter.type = 'lowpass';
        this.engFilter.frequency.value = 520;
        this.engFilter.Q.value = 0.85;

        this.engGain = this.ctx.createGain();
        this.engGain.gain.value = 0;

        this.oscFund = this.ctx.createOscillator();
        this.oscFund.type = 'sawtooth';
        this.oscFund.frequency.value = 48;

        this.oscHarm2 = this.ctx.createOscillator();
        this.oscHarm2.type = 'triangle';
        this.oscHarm2.frequency.value = 96;

        this.oscSub = this.ctx.createOscillator();
        this.oscSub.type = 'triangle';
        this.oscSub.frequency.value = 24;

        const subGain = this.ctx.createGain();
        subGain.gain.value = 0.72;
        const harm2Gain = this.ctx.createGain();
        harm2Gain.gain.value = 0.55;

        this.oscFund.connect(shaper);
        this.oscHarm2.connect(harm2Gain);
        harm2Gain.connect(shaper);
        this.oscSub.connect(subGain);
        subGain.connect(shaper);

        shaper.connect(this.engResonance);
        this.engResonance.connect(this.engFilter);
        this.engFilter.connect(this.engGain);
        this.engGain.connect(this.master);

        this.oscFund.start();
        this.oscHarm2.start();
        this.oscSub.start();

        const bufSize = this.ctx.sampleRate * 2;
        this.noiseBuf = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
        const data = this.noiseBuf.getChannelData(0);
        for (let i = 0; i < bufSize; i++) data[i] = Math.random() * 2 - 1;

        const intakeSrc = this.ctx.createBufferSource();
        intakeSrc.buffer = this.noiseBuf;
        intakeSrc.loop = true;
        const intakeBP = this.ctx.createBiquadFilter();
        intakeBP.type = 'bandpass';
        intakeBP.frequency.value = 680;
        intakeBP.Q.value = 1.4;
        this.intakeGain = this.ctx.createGain();
        this.intakeGain.gain.value = 0;
        intakeSrc.connect(intakeBP);
        intakeBP.connect(this.intakeGain);
        this.intakeGain.connect(this.master);
        intakeSrc.start();

        this.turboOsc = this.ctx.createOscillator();
        this.turboOsc.type = 'sine';
        this.turboOsc.frequency.value = 1800;
        this.turboGain = this.ctx.createGain();
        this.turboGain.gain.value = 0;
        this.turboOsc.connect(this.turboGain);
        this.turboGain.connect(this.master);
        this.turboOsc.start();

        const screechSrc = this.ctx.createBufferSource();
        screechSrc.buffer = this.noiseBuf;
        screechSrc.loop = true;
        const screechBP = this.ctx.createBiquadFilter();
        screechBP.type = 'bandpass';
        screechBP.frequency.value = 1150;
        screechBP.Q.value = 6.5;
        this.screechGain = this.ctx.createGain();
        this.screechGain.gain.value = 0;
        screechSrc.connect(screechBP);
        screechBP.connect(this.screechGain);
        this.screechGain.connect(this.master);
        screechSrc.start();

        this.ready = true;
      }

      setMuted(m) {
        this.muted = m;
        if (this.master && this.ctx) {
          this.master.gain.setTargetAtTime(m ? 0 : 0.42, this.ctx.currentTime, 0.04);
        }
      }

      playExhaustPop(strength = 1) {
        if (!this.ready || this.muted || !this.noiseBuf) return;
        const t = this.ctx.currentTime;
        const src = this.ctx.createBufferSource();
        src.buffer = this.noiseBuf;
        const lp = this.ctx.createBiquadFilter();
        lp.type = 'lowpass';
        lp.frequency.setValueAtTime(650, t);
        lp.frequency.exponentialRampToValueAtTime(110, t + 0.09);
        const g = this.ctx.createGain();
        g.gain.setValueAtTime(0.24 * strength, t);
        g.gain.exponentialRampToValueAtTime(0.001, t + 0.11);
        src.connect(lp); lp.connect(g); g.connect(this.master);
        src.start(t); src.stop(t + 0.12);
      }

      playImpact(intensity = 1) {
        if (!this.ready || this.muted) return;
        const t = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(125, t);
        osc.frequency.exponentialRampToValueAtTime(28, t + 0.22);
        g.gain.setValueAtTime(0.55 * Math.min(1.2, intensity), t);
        g.gain.exponentialRampToValueAtTime(0.001, t + 0.25);
        osc.connect(g); g.connect(this.master);
        osc.start(t); osc.stop(t + 0.26);
        this.playExhaustPop(0.9);
      }

      playChime(f1 = 680, f2 = 1040) {
        if (!this.ready || this.muted) return;
        const t = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(f1, t);
        osc.frequency.exponentialRampToValueAtTime(f2, t + 0.14);
        g.gain.setValueAtTime(0.18, t);
        g.gain.exponentialRampToValueAtTime(0.001, t + 0.24);
        osc.connect(g); g.connect(this.master);
        osc.start(t); osc.stop(t + 0.25);
      }

      update(dt, speedMs, maxSpeedMs, isReverse, throttle, driftIntensity, nitroActive, engineSpec, active) {
        if (!this.ready || !this.ctx) return;
        const t = this.ctx.currentTime;
        if (!active) {
          this.engGain.gain.setTargetAtTime(0, t, 0.08);
          this.intakeGain.gain.setTargetAtTime(0, t, 0.06);
          this.turboGain.gain.setTargetAtTime(0, t, 0.06);
          this.screechGain.gain.setTargetAtTime(0, t, 0.05);
          return;
        }

        const absSpd = Math.abs(speedMs);
        const speedRatio = THREE.MathUtils.clamp(absSpd / (maxSpeedMs * 1.15), 0, 1);
        const gearRatios = [0, 0.16, 0.29, 0.44, 0.60, 0.76, 0.90, 1.08];

        let gear = isReverse ? 0 : 1;
        if (!isReverse) {
          for (let g = 1; g <= 7; g++) {
            gear = g;
            if (speedRatio < gearRatios[g]) break;
          }
        }

        if (!isReverse && gear > this.currentGear && throttle > 0) {
          this.playExhaustPop(0.85);
        }
        if (this.lastThrottle > 0 && throttle === 0 && this.currentRpm > engineSpec.redline * 0.62 && this.popCooldown <= 0) {
          this.playExhaustPop(0.65);
          this.popCooldown = 0.45;
        }
        if (this.popCooldown > 0) this.popCooldown -= dt;
        this.lastThrottle = throttle;
        this.currentGear = gear;

        const lowR = isReverse ? 0 : gearRatios[gear - 1] * 0.72;
        const highR = isReverse ? 0.24 : gearRatios[gear];
        const inGearNorm = THREE.MathUtils.clamp((speedRatio - lowR) / Math.max(0.08, highR - lowR), 0, 1);
        const targetRpm = engineSpec.idle + inGearNorm * (engineSpec.redline - engineSpec.idle) + (throttle && absSpd < 2 ? 1800 : 0) + (nitroActive ? 600 : 0);
        this.currentRpm = THREE.MathUtils.lerp(this.currentRpm, Math.min(engineSpec.redline + 300, targetRpm), 14 * dt);

        const fBase = (this.currentRpm / 60) * (engineSpec.cyl / 4) * engineSpec.pitchMult;
        const fHarm = fBase * (engineSpec.cyl === 12 ? 1.5 : 2.0);
        const fSub = fBase * 0.5;

        this.oscFund.frequency.setTargetAtTime(fBase, t, 0.025);
        this.oscHarm2.frequency.setTargetAtTime(fHarm, t, 0.025);
        this.oscSub.frequency.setTargetAtTime(fSub, t, 0.025);

        const rpmNorm = THREE.MathUtils.clamp((this.currentRpm - engineSpec.idle) / (engineSpec.redline - engineSpec.idle), 0, 1);
        const cutoff = 380 + rpmNorm * (1450 + engineSpec.rasp * 900) + (throttle ? 620 : 0) + (nitroActive ? 420 : 0);
        this.engFilter.frequency.setTargetAtTime(cutoff, t, 0.04);
        this.engResonance.frequency.setTargetAtTime(95 + rpmNorm * 125, t, 0.06);

        const loadGain = 0.11 + throttle * 0.16 + rpmNorm * 0.10 + (nitroActive ? 0.045 : 0);
        this.engGain.gain.setTargetAtTime(loadGain, t, 0.04);
        this.intakeGain.gain.setTargetAtTime((throttle * 0.065 + (nitroActive ? 0.075 : 0)) * (0.22 + rpmNorm * 0.78), t, 0.07);

        if (engineSpec.turbo > 0) {
          this.turboOsc.frequency.setTargetAtTime(1600 + rpmNorm * 2400 + (nitroActive ? 800 : 0), t, 0.06);
          this.turboGain.gain.setTargetAtTime(engineSpec.turbo * throttle * rpmNorm * 0.028, t, 0.06);
        } else {
          this.turboGain.gain.setTargetAtTime(0, t, 0.05);
        }

        this.screechGain.gain.setTargetAtTime(Math.min(0.22, driftIntensity * 0.24), t, 0.04);

        return { gear: isReverse ? 'R' : gear, rpm: Math.round(this.currentRpm), rpmNorm };
      }
    }

    function disposeObjectTree(root, disposeMaterials = false) {
      root.traverse(obj => {
        if (obj.geometry) obj.geometry.dispose();
        if (disposeMaterials && obj.material) {
          const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
          for (const mat of mats) mat.dispose();
        }
      });
    }

    function mergeStaticGeometries(geometries) {
      let totalVerts = 0;
      for (const sourceGeometry of geometries) {
        const countGeometry = sourceGeometry.index ? sourceGeometry.toNonIndexed() : sourceGeometry;
        totalVerts += countGeometry.attributes.position.count;
        if (countGeometry !== sourceGeometry) countGeometry.dispose();
      }
      const posArr = new Float32Array(totalVerts * 3);
      const normArr = new Float32Array(totalVerts * 3);
      const uvArr = new Float32Array(totalVerts * 2);

      let offset3 = 0, offset2 = 0;
      for (const sourceGeometry of geometries) {
        const ng = sourceGeometry.index ? sourceGeometry.toNonIndexed() : sourceGeometry;
        const p = ng.attributes.position.array;
        const n = ng.attributes.normal ? ng.attributes.normal.array : null;
        const u = ng.attributes.uv ? ng.attributes.uv.array : null;
        posArr.set(p, offset3);
        if (n) normArr.set(n, offset3);
        if (u) uvArr.set(u, offset2);
        offset3 += p.length;
        offset2 += (p.length / 3) * 2;
        if (ng !== sourceGeometry) ng.dispose();
        sourceGeometry.dispose();
      }
      const merged = new THREE.BufferGeometry();
      merged.setAttribute('position', new THREE.BufferAttribute(posArr, 3));
      merged.setAttribute('normal', new THREE.BufferAttribute(normArr, 3));
      merged.setAttribute('uv', new THREE.BufferAttribute(uvArr, 2));
      return merged;
    }

    function createSkyTexture(topHex, horHex) {
      const c = document.createElement('canvas');
      c.width = 64; c.height = 256;
      const ctx = c.getContext('2d');
      const g = ctx.createLinearGradient(0, 0, 0, 256);
      const topCss = '#' + topHex.toString(16).padStart(6, '0');
      const horCss = '#' + horHex.toString(16).padStart(6, '0');
      g.addColorStop(0.0, topCss);
      g.addColorStop(0.50, horCss);
      g.addColorStop(0.56, topCss);
      g.addColorStop(1.0, '#04060d');
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, 64, 256);
      const tex = new THREE.CanvasTexture(c);
      tex.encoding = THREE.sRGBEncoding;
      return tex;
    }

    function createEnvTexture() {
      const c = document.createElement('canvas');
      c.width = 256; c.height = 128;
      const ctx = c.getContext('2d');
      const g = ctx.createLinearGradient(0, 0, 0, 128);
      g.addColorStop(0, '#0a1638');
      g.addColorStop(0.5, '#3b5c9e');
      g.addColorStop(0.55, '#12182b');
      g.addColorStop(1, '#04060d');
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, 256, 128);
      ctx.fillStyle = '#ffffff';
      ctx.globalAlpha = 0.55;
      for (let i = 0; i < 36; i++) {
        ctx.fillRect(Math.random() * 256, 48 + Math.random() * 20, 14, 3);
      }
      ctx.globalAlpha = 1;
      const tex = new THREE.CanvasTexture(c);
      tex.mapping = THREE.EquirectangularReflectionMapping;
      tex.encoding = THREE.sRGBEncoding;
      return tex;
    }

    function createAsphaltTexture(course) {
      const c = document.createElement('canvas');
      c.width = 1024; c.height = 1024;
      const ctx = c.getContext('2d');
      ctx.fillStyle = course.roadBg;
      ctx.fillRect(0, 0, 1024, 1024);

      for (let i = 0; i < 36000; i++) {
        const v = 17 + Math.floor(Math.random() * 25);
        ctx.fillStyle = `rgba(${v},${v + 2},${v + 5},${0.22 + Math.random() * 0.38})`;
        const x = Math.random() * 1024, y = Math.random() * 1024;
        ctx.fillRect(x, y, 1 + Math.random() * 2, 1 + Math.random() * 3);
      }
      for (let lane = 0; lane < 6; lane++) {
        const cx = (lane + 0.5) * (1024 / 6);
        ctx.fillStyle = 'rgba(0,0,0,0.16)';
        ctx.fillRect(cx - 42, 0, 84, 1024);
        ctx.fillStyle = 'rgba(115,125,140,0.10)';
        ctx.fillRect(cx - 23, 0, 46, 1024);
      }

      ctx.fillStyle = 'rgba(235,245,255,0.88)';
      for (let lane = 1; lane <= 5; lane++) {
        const x = Math.round(lane * 1024 / 6);
        for (let y = 0; y < 1024; y += 112) ctx.fillRect(x - 2, y, 4, 58);
      }
      ctx.fillStyle = course.edgeLine;
      ctx.fillRect(8, 0, 5, 1024);
      ctx.fillRect(1011, 0, 5, 1024);
      ctx.fillStyle = 'rgba(255,255,255,0.78)';
      ctx.fillRect(24, 0, 3, 1024);
      ctx.fillRect(997, 0, 3, 1024);
      for (let y = 0; y < 1024; y += 34) {
        ctx.fillStyle = (Math.floor(y / 34) % 2) ? 'rgba(255,45,45,0.72)' : 'rgba(255,255,255,0.78)';
        ctx.fillRect(0, y, 17, 17);
        ctx.fillRect(1007, y, 17, 17);
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.anisotropy = 8;
      tex.encoding = THREE.sRGBEncoding;
      return tex;
    }

    function createAsphaltRoughnessTexture() {
      const c = document.createElement('canvas');
      c.width = 1024; c.height = 1024;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#b8b8b8';
      ctx.fillRect(0, 0, 1024, 1024);
      for (let i = 0; i < 24000; i++) {
        const v = 125 + Math.floor(Math.random() * 100);
        ctx.fillStyle = `rgb(${v},${v},${v})`;
        ctx.fillRect(Math.random() * 1024, Math.random() * 1024, 1 + Math.random() * 2, 1 + Math.random() * 3);
      }
      for (let lane = 0; lane < 6; lane++) {
        const cx = (lane + 0.5) * (1024 / 6);
        ctx.fillStyle = 'rgb(78,78,78)';
        ctx.fillRect(cx - 34, 0, 68, 1024);
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.anisotropy = 8;
      return tex;
    }

    function createBuildingTexture(accentHex) {
      const c = document.createElement('canvas');
      c.width = 128; c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#090d1a';
      ctx.fillRect(0, 0, 128, 256);
      const cols = 6, rows = 16, cw = 128 / cols, rh = 256 / rows;
      for (let r = 0; r < rows; r++) {
        const lit = Math.random() > 0.25;
        for (let col = 0; col < cols; col++) {
          if (lit && Math.random() > 0.36) {
            ctx.fillStyle = Math.random() < 0.6 ? accentHex : '#d8f2ff';
            ctx.globalAlpha = 0.5 + Math.random() * 0.5;
            ctx.fillRect(col * cw + 3, r * rh + 3, cw - 6, rh - 6);
          }
        }
      }
      ctx.globalAlpha = 1;
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.encoding = THREE.sRGBEncoding;
      return tex;
    }

    function createHypercarModel(spec, paintIndex = 0) {
      const paint = spec.paints[paintIndex] || spec.paints[0];
      const root = new THREE.Group();
      const chassis = new THREE.Group();
      root.add(chassis);

      const bodyMat = new THREE.MeshStandardMaterial({
        color: paint.hex, metalness: paint.metal, roughness: paint.rough, envMapIntensity: 1.35
      });
      const accentMat = new THREE.MeshStandardMaterial({
        color: paint.accent, metalness: 0.45, roughness: 0.34
      });
      const carbonMat = new THREE.MeshStandardMaterial({
        color: 0x13161f, metalness: 0.4, roughness: 0.38
      });
      const glassMat = new THREE.MeshStandardMaterial({
        color: 0x091326, metalness: 0.9, roughness: 0.08, envMapIntensity: 1.6
      });
      const headlightMat = new THREE.MeshBasicMaterial({ color: 0xe6fbff });
      const taillightMat = new THREE.MeshStandardMaterial({
        color: 0xff1122, emissive: 0xff1122, emissiveIntensity: 1.5
      });
      const reverseMat = new THREE.MeshStandardMaterial({
        color: 0x333333, emissive: 0xffffff, emissiveIntensity: 0
      });
      const caliperMat = new THREE.MeshStandardMaterial({
        color: paint.caliper, metalness: 0.45, roughness: 0.25
      });

      const id = spec.id;
      const sideShape = new THREE.Shape();
      if (id === 'lambo') {
        sideShape.moveTo(-2.30, 0.21); sideShape.lineTo(-2.24, 0.36);
        sideShape.lineTo(-1.02, 0.67); sideShape.lineTo(-0.32, 1.04);
        sideShape.lineTo(0.45, 1.04); sideShape.lineTo(1.22, 0.84);
        sideShape.lineTo(2.22, 0.78); sideShape.lineTo(2.26, 0.38);
        sideShape.lineTo(2.12, 0.21); sideShape.closePath();
      } else if (id === 'porsche') {
        sideShape.moveTo(-2.20, 0.22); sideShape.lineTo(-2.14, 0.42);
        sideShape.bezierCurveTo(-1.78, 0.64, -1.24, 0.68, -0.92, 0.72);
        sideShape.lineTo(-0.34, 1.16);
        sideShape.bezierCurveTo(0.08, 1.24, 0.68, 1.16, 1.32, 0.88);
        sideShape.bezierCurveTo(1.68, 0.78, 1.98, 0.74, 2.16, 0.68);
        sideShape.lineTo(2.20, 0.38); sideShape.lineTo(2.08, 0.22); sideShape.closePath();
      } else if (id === 'bugatti') {
        sideShape.moveTo(-2.26, 0.22); sideShape.lineTo(-2.24, 0.46);
        sideShape.bezierCurveTo(-1.82, 0.66, -1.25, 0.72, -0.94, 0.74);
        sideShape.lineTo(-0.34, 1.13);
        sideShape.bezierCurveTo(0.08, 1.21, 0.56, 1.18, 0.96, 1.02);
        sideShape.bezierCurveTo(1.42, 0.88, 1.85, 0.84, 2.22, 0.80);
        sideShape.lineTo(2.26, 0.40); sideShape.lineTo(2.14, 0.22); sideShape.closePath();
      } else {
        sideShape.moveTo(-2.26, 0.22); sideShape.lineTo(-2.22, 0.38);
        sideShape.bezierCurveTo(-1.85, 0.56, -1.28, 0.64, -0.95, 0.68);
        sideShape.lineTo(-0.35, 1.08);
        sideShape.bezierCurveTo(0.05, 1.15, 0.48, 1.13, 0.86, 0.95);
        sideShape.bezierCurveTo(1.26, 0.81, 1.72, 0.78, 2.18, 0.75);
        sideShape.lineTo(2.24, 0.42); sideShape.lineTo(2.12, 0.22); sideShape.closePath();
      }

      const centerGeo = new THREE.ExtrudeGeometry(sideShape, {
        depth: id === 'bugatti' ? 1.56 : 1.46,
        bevelEnabled: true, bevelThickness: 0.11, bevelSize: 0.07, bevelSegments: 2, curveSegments: 10
      });
      centerGeo.translate(0, 0, -(id === 'bugatti' ? 0.78 : 0.73));
      centerGeo.rotateY(-Math.PI / 2);
      centerGeo.computeVertexNormals();
      chassis.add(new THREE.Mesh(centerGeo, bodyMat));

      const fenderShape = new THREE.Shape();
      fenderShape.moveTo(-2.18, 0.24);
      fenderShape.bezierCurveTo(-1.82, 0.68, -1.16, 0.74, -0.78, 0.62);
      fenderShape.lineTo(-0.30, 0.56);
      fenderShape.bezierCurveTo(0.45, 0.62, 1.05, 0.90, 1.56, 0.85);
      fenderShape.lineTo(2.18, 0.72); fenderShape.lineTo(2.18, 0.25); fenderShape.lineTo(-2.18, 0.25);
      fenderShape.closePath();

      for (const side of [-1, 1]) {
        const fg = new THREE.ExtrudeGeometry(fenderShape, {
          depth: 0.24, bevelEnabled: true, bevelThickness: 0.07, bevelSize: 0.05, bevelSegments: 2, curveSegments: 10
        });
        fg.translate(0, 0, -0.12);
        fg.rotateY(-Math.PI / 2);
        fg.computeVertexNormals();
        const fender = new THREE.Mesh(fg, bodyMat);
        fender.position.x = side * (id === 'bugatti' ? 0.82 : 0.78);
        chassis.add(fender);

        if (id === 'bugatti') {
          const cTrim = new THREE.Mesh(new THREE.TorusGeometry(0.46, 0.032, 8, 18, Math.PI * 1.12),
            new THREE.MeshStandardMaterial({ color: 0xd8e0ec, metalness: 0.95, roughness: 0.14 }));
          cTrim.position.set(side * 0.99, 0.62, 0.14);
          cTrim.rotation.y = side * Math.PI / 2;
          cTrim.rotation.z = side > 0 ? -Math.PI * 0.55 : Math.PI * 0.45;
          chassis.add(cTrim);
        } else {
          const scoop = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.30, 0.66), carbonMat);
          scoop.position.set(side * 0.91, 0.50, 0.52);
          scoop.rotation.y = side * 0.14;
          chassis.add(scoop);
        }

        const skirt = new THREE.Mesh(new THREE.BoxGeometry(0.20, 0.06, 2.08), carbonMat);
        skirt.position.set(side * 0.95, 0.18, 0.0);
        chassis.add(skirt);

        const mirrorPod = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.075, 0.14), bodyMat);
        mirrorPod.position.set(side * 1.01, 0.81, -0.42);
        chassis.add(mirrorPod);
      }

      const canopyShape = new THREE.Shape();
      canopyShape.moveTo(-0.92, 0.66);
      canopyShape.lineTo(-0.34, id === 'porsche' ? 1.15 : 1.09);
      canopyShape.bezierCurveTo(0.06, id === 'porsche' ? 1.24 : 1.16, 0.52, 1.14, 0.92, 0.94);
      canopyShape.lineTo(1.26, 0.78); canopyShape.lineTo(-0.92, 0.66);

      const canopyGeo = new THREE.ExtrudeGeometry(canopyShape, {
        depth: 1.16, bevelEnabled: true, bevelThickness: 0.08, bevelSize: 0.05, bevelSegments: 2
      });
      canopyGeo.translate(0, 0, -0.58);
      canopyGeo.rotateY(-Math.PI / 2);
      const canopy = new THREE.Mesh(canopyGeo, glassMat);
      canopy.position.y = 0.02;
      chassis.add(canopy);

      const splitter = new THREE.Mesh(new THREE.BoxGeometry(2.00, 0.05, 0.50), carbonMat);
      splitter.position.set(0, 0.18, -2.14);
      chassis.add(splitter);

      const aeroMat = new THREE.MeshStandardMaterial({ color: 0x090d15, metalness: 0.58, roughness: 0.32 });
      const grilleMat = new THREE.MeshStandardMaterial({ color: 0x202936, metalness: 0.72, roughness: 0.42 });
      const lowerGrille = new THREE.Mesh(new THREE.BoxGeometry(id === 'bugatti' ? 0.78 : 1.18, 0.105, 0.045), grilleMat);
      lowerGrille.position.set(0, 0.31, -2.245);
      chassis.add(lowerGrille);
      for (const side of [-1, 1]) {
        const canard = new THREE.Mesh(new THREE.BoxGeometry(0.52, 0.035, 0.22), aeroMat);
        canard.position.set(side * 0.78, 0.22, -2.24);
        canard.rotation.y = side * -0.22;
        chassis.add(canard);
        const splitterFence = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.12, 0.38), aeroMat);
        splitterFence.position.set(side * 0.72, 0.24, -2.12);
        chassis.add(splitterFence);
      }

      const ventMat = new THREE.MeshStandardMaterial({ color: 0x080c13, metalness: 0.38, roughness: 0.48 });
      const ventCount = id === 'bugatti' ? 2 : 3;
      for (let v = 0; v < ventCount; v++) {
        const z = -1.72 + v * 0.20;
        for (const side of [-1, 1]) {
          const vent = new THREE.Mesh(new THREE.BoxGeometry(id === 'lambo' ? 0.16 : 0.12, 0.018, 0.13), ventMat);
          vent.position.set(side * (id === 'bugatti' ? 0.43 : 0.48), 0.405, z);
          vent.rotation.x = -0.10;
          chassis.add(vent);
        }
      }
      const seamMat = new THREE.LineBasicMaterial({ color: 0x090d14, transparent: true, opacity: 0.78 });
      for (const side of [-1, 1]) {
        const seamPoints = [
          new THREE.Vector3(side * 0.965, 0.34, -0.55),
          new THREE.Vector3(side * 0.982, 0.48, -0.18),
          new THREE.Vector3(side * 0.975, 0.52, 0.42),
          new THREE.Vector3(side * 0.94, 0.32, 0.88)
        ];
        chassis.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(seamPoints), seamMat));
        const intake = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.23, id === 'mclaren' || id === 'koenigsegg' ? 0.64 : 0.48), ventMat);
        intake.position.set(side * 0.985, 0.57, 0.68);
        intake.rotation.x = -0.18;
        chassis.add(intake);
        const intakeBlade = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.035, 0.42), accentMat);
        intakeBlade.position.set(side * 1.005, 0.62, 0.68);
        chassis.add(intakeBlade);
      }

      if (id === 'bugatti') {
        const grille = new THREE.Mesh(new THREE.BoxGeometry(0.54, 0.24, 0.08), accentMat);
        grille.position.set(0, 0.34, -2.28);
        chassis.add(grille);
      }

      for (const side of [-1, 1]) {
        if (id === 'lambo') {
          const yStem = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.036, 0.18), headlightMat);
          yStem.position.set(side * 0.68, 0.47, -2.06);
          yStem.rotation.y = side * -0.28;
          chassis.add(yStem);
          const yBranch = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.032, 0.14), headlightMat);
          yBranch.position.set(side * 0.78, 0.51, -2.02);
          yBranch.rotation.z = side * 0.45;
          chassis.add(yBranch);
        } else if (id === 'porsche') {
          const drlRing = new THREE.Mesh(new THREE.TorusGeometry(0.09, 0.018, 8, 14), headlightMat);
          drlRing.position.set(side * 0.68, 0.59, -2.06);
          drlRing.rotation.x = 0.4;
          chassis.add(drlRing);
        } else {
          const hlBlade = new THREE.Mesh(new THREE.BoxGeometry(0.34, 0.042, 0.22), headlightMat);
          hlBlade.position.set(side * 0.68, 0.50, -2.05);
          hlBlade.rotation.x = 0.28;
          hlBlade.rotation.y = side * -0.24;
          chassis.add(hlBlade);
        }
      }

      const beamGeo = new THREE.PlaneGeometry(3.4, 24);
      beamGeo.rotateX(-Math.PI / 2);
      const beamMat = new THREE.MeshBasicMaterial({
        color: 0xdff6ff, transparent: true, opacity: 0.10, blending: THREE.AdditiveBlending, depthWrite: false
      });
      const beam = new THREE.Mesh(beamGeo, beamMat);
      beam.position.set(0, 0.08, -14);
      chassis.add(beam);

      const diffuser = new THREE.Mesh(new THREE.BoxGeometry(1.90, 0.20, 0.28), carbonMat);
      diffuser.position.set(0, 0.24, 2.20);
      chassis.add(diffuser);
      for (let fin = -2; fin <= 2; fin++) {
        const diffuserFin = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.18, 0.48), carbonMat);
        diffuserFin.position.set(fin * 0.30, 0.22, 2.25);
        diffuserFin.rotation.x = -0.10;
        chassis.add(diffuserFin);
      }

      const wingHeight = id === 'porsche' ? 1.18 : id === 'lambo' ? 1.12 : id === 'ferrari' ? 1.04 : id === 'koenigsegg' ? 1.10 : 0.96;
      const wingWidth = id === 'porsche' || id === 'lambo' ? 2.04 : 1.92;
      const wingBlade = new THREE.Mesh(new THREE.BoxGeometry(wingWidth, 0.045, 0.32), carbonMat);
      wingBlade.position.set(0, wingHeight, 2.10);
      wingBlade.rotation.x = 0.12;
      chassis.add(wingBlade);

      for (const side of [-1, 1]) {
        const pylon = new THREE.Mesh(new THREE.BoxGeometry(0.042, wingHeight - 0.74, 0.18), carbonMat);
        pylon.position.set(side * (id === 'porsche' ? 0.44 : 0.54), (wingHeight + 0.74) * 0.5, 2.06);
        pylon.rotation.x = id === 'porsche' ? 0.18 : -0.22;
        chassis.add(pylon);
        const endp = new THREE.Mesh(new THREE.BoxGeometry(0.032, id === 'koenigsegg' ? 0.36 : 0.16, 0.36), bodyMat);
        endp.position.set(side * (wingWidth * 0.5), wingHeight - 0.01, 2.10);
        chassis.add(endp);
      }

      if (id === 'bugatti' || id === 'porsche') {
        const fullBar = new THREE.Mesh(new THREE.BoxGeometry(1.76, 0.046, 0.08), taillightMat);
        fullBar.position.set(0, 0.64, 2.25);
        chassis.add(fullBar);
      } else {
        for (const side of [-1, 1]) {
          const tl1 = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.048, 0.08), taillightMat);
          tl1.position.set(side * 0.62, 0.66, 2.25);
          chassis.add(tl1);
        }
      }
      for (const side of [-1, 1]) {
        const revLamp = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.045, 0.08), reverseMat);
        revLamp.position.set(side * 0.55, 0.56, 2.25);
        chassis.add(revLamp);
      }

      const exhaustFlames = [];
      const pipeGeo = new THREE.CylinderGeometry(0.055, 0.062, 0.18, 10).rotateX(Math.PI / 2);
      const pipeMat = new THREE.MeshStandardMaterial({ color: 0xc4d0e4, metalness: 0.92, roughness: 0.16 });
      const flameGeo = new THREE.ConeGeometry(0.075, 0.72, 8).rotateX(Math.PI / 2);
      flameGeo.translate(0, 0, 0.35);
      const flameMat = new THREE.MeshBasicMaterial({
        color: 0x00f0ff, transparent: true, opacity: 0, blending: THREE.AdditiveBlending, depthWrite: false
      });

      const pipeLayout = id === 'mclaren'
        ? [[-0.22, 0.72, 2.02], [-0.08, 0.72, 2.02], [0.08, 0.72, 2.02], [0.22, 0.72, 2.02]]
        : id === 'porsche' || id === 'lambo'
          ? [[-0.12, 0.42, 2.25], [0.12, 0.42, 2.25]]
          : [[-0.28, 0.36, 2.25], [-0.14, 0.36, 2.25], [0.14, 0.36, 2.25], [0.28, 0.36, 2.25]];

      for (const [px, py, pz] of pipeLayout) {
        const pipe = new THREE.Mesh(pipeGeo, pipeMat);
        pipe.position.set(px, py, pz);
        chassis.add(pipe);
        const flame = new THREE.Mesh(flameGeo, flameMat);
        flame.position.set(px, py, pz + 0.06);
        flame.visible = false;
        chassis.add(flame);
        exhaustFlames.push(flame);
      }

      const tirePts = [
        new THREE.Vector2(0.24, -0.15), new THREE.Vector2(0.33, -0.14),
        new THREE.Vector2(0.355, -0.10), new THREE.Vector2(0.36, 0.0),
        new THREE.Vector2(0.355, 0.10), new THREE.Vector2(0.33, 0.14),
        new THREE.Vector2(0.24, 0.15)
      ];
      const tireGeo = new THREE.LatheGeometry(tirePts, 18).rotateZ(Math.PI / 2);
      const tireMat = new THREE.MeshStandardMaterial({ color: 0x15171e, roughness: 0.78, metalness: 0.1 });
      const rimMat = new THREE.MeshStandardMaterial({ color: 0xd4dce8, metalness: 0.9, roughness: 0.18 });

      const wheels = [];
      const wheelSpecs = [
        { x: -0.93, y: 0.35, z: -1.42, front: true, scaleW: 0.92 },
        { x:  0.93, y: 0.35, z: -1.42, front: true, scaleW: 0.92 },
        { x: -0.96, y: 0.36, z:  1.36, front: false, scaleW: 1.12 },
        { x:  0.96, y: 0.36, z:  1.36, front: false, scaleW: 1.12 }
      ];
      for (const ws of wheelSpecs) {
        const steerPivot = new THREE.Group();
        steerPivot.position.set(ws.x, ws.y, ws.z);
        root.add(steerPivot);

        const caliper = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.18, 0.11), caliperMat);
        caliper.position.set(ws.x < 0 ? 0.04 : -0.04, 0.04, 0.14);
        steerPivot.add(caliper);

        const spinGroup = new THREE.Group();
        steerPivot.add(spinGroup);
        const tire = new THREE.Mesh(tireGeo, tireMat);
        tire.scale.x = ws.scaleW;
        spinGroup.add(tire);

        const barrel = new THREE.Mesh(
          new THREE.CylinderGeometry(0.245, 0.245, 0.26 * ws.scaleW, 16, 1, true).rotateZ(Math.PI / 2),
          rimMat
        );
        spinGroup.add(barrel);

        const rotorMat = new THREE.MeshStandardMaterial({ color: 0x7f8998, metalness: 0.88, roughness: 0.34 });
        const rotor = new THREE.Mesh(new THREE.CylinderGeometry(0.205, 0.205, 0.035, 24), rotorMat);
        rotor.rotation.z = Math.PI / 2;
        rotor.position.x = ws.x < 0 ? 0.045 : -0.045;
        spinGroup.add(rotor);
        for (let s = 0; s < 10; s++) {
          const ang = (s / 10) * Math.PI;
          const spoke = new THREE.Mesh(new THREE.BoxGeometry(0.022, 0.43, 0.032), rimMat);
          spoke.position.x = ws.x < 0 ? -0.085 : 0.085;
          spoke.rotation.x = ang;
          spoke.rotation.z = (s % 2 ? 0.10 : -0.10);
          spinGroup.add(spoke);
        }
        const hub = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.075, 0.045, 16), accentMat);
        hub.rotation.z = Math.PI / 2;
        hub.position.x = ws.x < 0 ? -0.11 : 0.11;
        spinGroup.add(hub);
        wheels.push({ steerPivot, spinGroup, front: ws.front });
      }

      return { root, chassis, taillightMat, reverseMat, flameMat, exhaustFlames, wheels };
    }

    class TrackWorld {
      constructor(scene) {
        this.scene = scene;
        this.nodes = [];
        this.chunks = new Map();
        this.boostPads = [];
        this.checkpoints = [];
        this.nodeStep = 14;
        this.chunkNodes = 6;
        this.halfWidth = 28.0;

        this.headPos = new THREE.Vector3(0, 0, 0);
        this.headYaw = 0;
        this.headPitch = 0;
        this.headBank = 0;
        this.headS = 0;
        this.sectionQueue = [];
        this.seqCursor = 0;

        this.course = COURSES[0];
        this.roadMat = new THREE.MeshStandardMaterial({ roughness: 0.62, metalness: 0.12 });
        this.roadMat.roughnessMap = createAsphaltRoughnessTexture();
        this.shoulderMat = new THREE.MeshStandardMaterial({ color: 0x687080, roughness: 0.88, metalness: 0.04 });
        this.curbRedMat = new THREE.MeshStandardMaterial({ color: 0xd83b42, roughness: 0.72, metalness: 0.05 });
        this.curbWhiteMat = new THREE.MeshStandardMaterial({ color: 0xe8edf4, roughness: 0.68, metalness: 0.04 });
        this.railMat = new THREE.MeshStandardMaterial({ color: 0x3b4863, metalness: 0.7, roughness: 0.3 });
        this.concreteMat = new THREE.MeshStandardMaterial({ color: 0x1e2538, roughness: 0.8, metalness: 0.2 });
        this.tunnelMat = new THREE.MeshStandardMaterial({
          color: 0x1a243d, emissive: 0x0a1329, roughness: 0.55, metalness: 0.35, side: THREE.DoubleSide
        });
        this.neonAMat = new THREE.MeshBasicMaterial({ color: 0x00f0ff });
        this.neonBMat = new THREE.MeshBasicMaterial({ color: 0xff1e6e });
        this.boostMat = new THREE.MeshBasicMaterial({ color: 0x00ffaa, transparent: true, opacity: 0.82, side: THREE.DoubleSide });
        this.bldgMats = [];

        this.applyCourse(COURSES[0]);
      }

      applyCourse(course) {
        this.course = course;
        this.roadMat.map = createAsphaltTexture(course);
        this.roadMat.needsUpdate = true;
        this.railMat.color.setHex(course.railColor);
        this.shoulderMat.color.setHex(course.id === 'alpine' ? 0x8b98a8 : course.id === 'nevada' ? 0x75665c : course.id === 'amalfi' ? 0x85858a : 0x687080);
        this.curbRedMat.color.setHex(course.id === 'tokyo' ? course.neonB : course.id === 'nevada' ? 0xe35b32 : 0xd83b42);
        this.neonAMat.color.setHex(course.neonA);
        this.neonBMat.color.setHex(course.neonB);
        this.bldgMats = course.bldgColors.map(col =>
          new THREE.MeshStandardMaterial({ map: createBuildingTexture(col), roughness: 0.45, metalness: 0.45 })
        );
        this.reset();
      }

      reset() {
        for (const grp of this.chunks.values()) {
          this.scene.remove(grp);
          disposeObjectTree(grp, false);
        }
        this.chunks.clear();
        this.nodes = [];
        this.boostPads = [];
        this.headPos.set(0, 0, 0);
        this.headYaw = 0;
        this.headPitch = 0;
        this.headBank = 0;
        this.headS = 0;
        this.sectionQueue = [];
        this.seqCursor = 0;

        this._queueSection('straight', 210);
        for (let i = 0; i < 6; i++) this._planMoreSections();
        this.ensureAhead(0);
      }

      _queueSection(type, length) {
        const count = Math.max(8, Math.round(length / this.nodeStep));
        const names = {
          straight: 'HIGH-SPEED STRAIGHT',
          boost_straight: 'HYPER BOOST CORRIDOR',
          curve_left: 'BANKED LEFT SWEEPER',
          curve_right: 'BANKED RIGHT SWEEPER',
          s_curve: 'RAPID S-CHICANE',
          hairpin_left: 'LEFT HAIRPIN APEX',
          hairpin_right: 'RIGHT HAIRPIN APEX',
          hill: 'SUMMIT & DROP',
          overpass: 'ELEVATED OVERPASS',
          tunnel: 'ILLUMINATED TUNNEL',
          bridge: 'CABLE SUSPENSION BRIDGE'
        };
        for (let i = 0; i < count; i++) {
          this.sectionQueue.push({
            type,
            t: i / (count - 1),
            zone: `${this.course.short} // ${names[type] || 'HIGHWAY'}`
          });
        }
      }

      _planMoreSections() {
        const seq = this.course.sequence;
        const pick = seq[this.seqCursor % seq.length];
        this.seqCursor++;
        const len = (pick === 'boost_straight' || pick === 'straight') ? 260 : 210 + Math.floor(Math.random() * 110);
        this._queueSection(pick, len);
      }

      _pushNextNode() {
        if (this.sectionQueue.length < 24) this._planMoreSections();
        const seg = this.sectionQueue.shift();
        const t = seg.t;
        const bell = Math.sin(t * Math.PI);

        let dYaw = 0, targetPitch = 0, targetBank = 0;
        if (seg.type === 'curve_left') {
          dYaw = 0.044 * bell; targetBank = 0.11 * bell;
        } else if (seg.type === 'curve_right') {
          dYaw = -0.044 * bell; targetBank = -0.11 * bell;
        } else if (seg.type === 'hairpin_left') {
          dYaw = 0.072 * bell; targetBank = 0.14 * bell;
        } else if (seg.type === 'hairpin_right') {
          dYaw = -0.072 * bell; targetBank = -0.14 * bell;
        } else if (seg.type === 's_curve') {
          const w = Math.sin(t * Math.PI * 2);
          dYaw = 0.056 * w; targetBank = 0.11 * w;
        } else if (seg.type === 'hill') {
          targetPitch = 0.18 * Math.sin(t * Math.PI * 2);
        } else if (seg.type === 'overpass') {
          targetPitch = 0.14 * Math.sin(t * Math.PI * 2);
        } else if (seg.type === 'bridge') {
          targetPitch = 0.08 * Math.sin(t * Math.PI * 2);
        }

        this.headYaw += dYaw;
        this.headPitch = THREE.MathUtils.lerp(this.headPitch, targetPitch, 0.28);
        this.headBank = THREE.MathUtils.lerp(this.headBank, targetBank, 0.25);

        const cp = Math.cos(this.headPitch);
        const fwd = new THREE.Vector3(
          -Math.sin(this.headYaw) * cp,
          Math.sin(this.headPitch),
          -Math.cos(this.headYaw) * cp
        ).normalize();

        const flatRight = new THREE.Vector3(Math.cos(this.headYaw), 0, -Math.sin(this.headYaw)).normalize();
        const right = flatRight.clone().applyAxisAngle(fwd, this.headBank).normalize();
        const up = new THREE.Vector3().crossVectors(right, fwd).normalize();

        this.nodes.push({
          idx: this.nodes.length, s: this.headS,
          pos: this.headPos.clone(), fwd, right, up,
          yaw: this.headYaw, type: seg.type, zone: seg.zone
        });

        this.headPos.addScaledVector(fwd, this.nodeStep);
        this.headS += this.nodeStep;
      }

      ensureAhead(playerS) {
        const minNodes = Math.floor((playerS + 880) / this.nodeStep);
        while (this.nodes.length <= minNodes) this._pushNextNode();

        const startChunk = Math.max(0, Math.floor((playerS - 180) / (this.nodeStep * this.chunkNodes)));
        const endChunk = Math.floor((playerS + 780) / (this.nodeStep * this.chunkNodes));

        for (const [cid, grp] of this.chunks.entries()) {
          if (cid < startChunk - 1 || cid > endChunk + 1) {
            this.scene.remove(grp);
            disposeObjectTree(grp, false);
            this.chunks.delete(cid);
          }
        }
        for (let cid = startChunk; cid <= endChunk; cid++) {
          if (!this.chunks.has(cid)) {
            const grp = this._buildChunk(cid);
            if (grp) {
              this.chunks.set(cid, grp);
              this.scene.add(grp);
            }
          }
        }
      }

      _isClearOfTrack(worldPos, centerIdx, minClearance) {
        const iStart = Math.max(0, centerIdx - 14);
        const iEnd = Math.min(this.nodes.length - 1, centerIdx + 14);
        const minSq = minClearance * minClearance;
        for (let i = iStart; i <= iEnd; i++) {
          const dx = this.nodes[i].pos.x - worldPos.x;
          const dz = this.nodes[i].pos.z - worldPos.z;
          if (dx * dx + dz * dz < minSq) return false;
        }
        return true;
      }

      _buildChunk(cid) {
        const i0 = cid * this.chunkNodes;
        const i1 = i0 + this.chunkNodes;
        if (i1 >= this.nodes.length) return null;

        const grp = new THREE.Group();
        const hw = this.halfWidth;

        const rPos = [], rUv = [], rIdx = [];
        for (let i = i0; i <= i1; i++) {
          const n = this.nodes[i];
          const L = n.pos.clone().addScaledVector(n.right, -hw);
          const R = n.pos.clone().addScaledVector(n.right, hw);
          rPos.push(L.x, L.y, L.z, R.x, R.y, R.z);
          rUv.push(0, n.s / 24, 1, n.s / 24);
        }
        for (let k = 0; k < this.chunkNodes; k++) {
          const a = k * 2, b = k * 2 + 1, c = (k + 1) * 2, d = (k + 1) * 2 + 1;
          rIdx.push(a, b, c, b, d, c);
        }
        const roadGeo = new THREE.BufferGeometry();
        roadGeo.setAttribute('position', new THREE.Float32BufferAttribute(rPos, 3));
        roadGeo.setAttribute('uv', new THREE.Float32BufferAttribute(rUv, 2));
        roadGeo.setIndex(rIdx);
        roadGeo.computeVertexNormals();
        const roadMesh = new THREE.Mesh(roadGeo, this.roadMat);
        roadMesh.receiveShadow = true;
        grp.add(roadMesh);

        const tPos = [], tIdx = [];
        let hasTunnel = false;
        const archSteps = 7;
        for (let i = i0; i <= i1; i++) {
          const n = this.nodes[i];
          if (n.type === 'tunnel') hasTunnel = true;
          for (let a = 0; a <= archSteps; a++) {
            const ang = (a / archSteps) * Math.PI;
            const ax = Math.cos(ang) * (hw + 2.2);
            const ay = Math.sin(ang) * 10.5 - 0.5;
            const pt = n.pos.clone().addScaledVector(n.right, ax).addScaledVector(n.up, ay);
            tPos.push(pt.x, pt.y, pt.z);
          }
        }
        if (hasTunnel) {
          const stride = archSteps + 1;
          for (let k = 0; k < this.chunkNodes; k++) {
            if (this.nodes[i0 + k].type !== 'tunnel' && this.nodes[i0 + k + 1].type !== 'tunnel') continue;
            for (let a = 0; a < archSteps; a++) {
              const p0 = k * stride + a, p1 = p0 + 1;
              const p2 = (k + 1) * stride + a, p3 = p2 + 1;
              tIdx.push(p0, p2, p1, p1, p2, p3);
            }
          }
          if (tIdx.length > 0) {
            const tg = new THREE.BufferGeometry();
            tg.setAttribute('position', new THREE.Float32BufferAttribute(tPos, 3));
            tg.setIndex(tIdx);
            tg.computeVertexNormals();
            grp.add(new THREE.Mesh(tg, this.tunnelMat));
          }
        }

        const railGeos = [], neonAGeos = [], neonBGeos = [], concGeos = [];
        const shoulderGeos = [], curbRedGeos = [], curbWhiteGeos = [], markerGeos = [];
        const bldgBuckets = this.bldgMats.map(() => []);

        const boxUnit = new THREE.BoxGeometry(1, 1, 1);
        const addBox = (bucket, pos, quat, sx, sy, sz) => {
          const g = boxUnit.clone();
          g.scale(sx, sy, sz);
          const m = new THREE.Matrix4().compose(pos, quat, new THREE.Vector3(1, 1, 1));
          g.applyMatrix4(m);
          bucket.push(g);
        };

        for (let i = i0; i < i1; i++) {
          const n0 = this.nodes[i];
          const n1 = this.nodes[i + 1];
          const segPos = new THREE.Vector3().lerpVectors(n0.pos, n1.pos, 0.5);
          const segFwd = new THREE.Vector3().subVectors(n1.pos, n0.pos);
          const segLen = segFwd.length();
          segFwd.normalize();
          const bMat = new THREE.Matrix4().makeBasis(n0.right, n0.up, segFwd.clone().negate());
          const q = new THREE.Quaternion().setFromRotationMatrix(bMat);

          for (const side of [-1, 1]) {
            const shoulderCenter = segPos.clone().addScaledVector(n0.right, side * (hw + 1.55)).addScaledVector(n0.up, -0.015);
            addBox(shoulderGeos, shoulderCenter, q, 2.9, 0.16, segLen + 0.25);
            const studPos = segPos.clone().addScaledVector(n0.right, side * (hw - 0.34)).addScaledVector(n0.up, 0.075);
            if (i % 2 === 0) addBox(markerGeos, studPos, q, 0.16, 0.045, 0.34);

            const technicalCorner = n0.type === 'curve_left' || n0.type === 'curve_right' || n0.type === 'hairpin_left' || n0.type === 'hairpin_right' || n0.type === 's_curve';
            if (technicalCorner && i % 2 === 0) {
              const outsideSide = (n0.type === 'curve_left' || n0.type === 'hairpin_left') ? -1 : 1;
              if (side === outsideSide) {
                const curbPos = segPos.clone().addScaledVector(n0.right, side * (hw - 0.42)).addScaledVector(n0.up, 0.13);
                addBox((Math.floor(i / 2) % 2) ? curbRedGeos : curbWhiteGeos, curbPos, q, 0.72, 0.22, segLen * 0.72);
              }
            }
          }

          for (const side of [-1, 1]) {
            const rCenter = segPos.clone().addScaledVector(n0.right, side * (hw + 0.35)).addScaledVector(n0.up, 0.42);
            addBox(railGeos, rCenter, q, 0.32, 0.95, segLen + 0.3);

            const nCenter = segPos.clone().addScaledVector(n0.right, side * (hw + 0.14)).addScaledVector(n0.up, 0.62);
            addBox(side < 0 ? neonAGeos : neonBGeos, nCenter, q, 0.10, 0.12, segLen + 0.2);
          }

          if (i % 2 === 0) {
            for (const side of [-1, 1]) {
              const mastPos = n0.pos.clone().addScaledVector(n0.right, side * (hw + 0.85)).addScaledVector(n0.up, 4.0);
              addBox(railGeos, mastPos, q, 0.22, 8.0, 0.22);
              const lampPos = n0.pos.clone().addScaledVector(n0.right, side * (hw - 0.8)).addScaledVector(n0.up, 7.9);
              addBox(side < 0 ? neonAGeos : neonBGeos, lampPos, q, 1.5, 0.14, 0.36);
            }
          }

          if (n0.type === 'tunnel') {
            const ceilPos = n0.pos.clone().addScaledVector(n0.up, 9.6);
            addBox(i % 2 === 0 ? neonAGeos : neonBGeos, ceilPos, q, 8.5, 0.18, 1.4);
          }

          if (n0.type === 'overpass' && i % 2 === 0) {
            const pierPos = n0.pos.clone().add(new THREE.Vector3(0, -12, 0));
            addBox(concGeos, pierPos, new THREE.Quaternion(), 2.2, 24, 2.2);
            if (i === i0 + 2) {
              const crossPos = n0.pos.clone().add(new THREE.Vector3(0, -10.5, 0));
              addBox(concGeos, crossPos, q, 110, 0.9, 18);
              addBox(neonAGeos, crossPos.clone().add(new THREE.Vector3(0, 0.6, 0)), q, 110, 0.22, 0.6);
            }
          }

          if (n0.type === 'bridge' && i === i0 + 2) {
            for (const side of [-1, 1]) {
              addBox(concGeos, n0.pos.clone().addScaledVector(n0.right, side * (hw + 2.2)).addScaledVector(n0.up, 18), q, 1.6, 46, 2.2);
              addBox(neonAGeos, n0.pos.clone().addScaledVector(n0.right, side * (hw + 1.3)).addScaledVector(n0.up, 18), q, 0.28, 42, 0.28);
            }
            addBox(concGeos, n0.pos.clone().addScaledVector(n0.up, 32), q, (hw + 2.6) * 2, 2.0, 2.2);
          }

          if (Math.floor(n0.s / 950) !== Math.floor(n1.s / 950)) {
            const gatePos = n1.pos.clone();
            const gateHeight = 13.5;
            for (const side of [-1, 1]) {
              const post = gatePos.clone().addScaledVector(n1.right, side * (hw + 0.25)).addScaledVector(n1.up, gateHeight * 0.5);
              addBox(concGeos, post, q, 0.72, gateHeight, 0.9);
              const postGlow = post.clone();
              addBox(side < 0 ? neonAGeos : neonBGeos, postGlow, q, 0.20, gateHeight - 0.4, 0.24);
            }
            const crown = gatePos.clone().addScaledVector(n1.up, gateHeight);
            addBox(neonAGeos, crown, q, (hw + 0.4) * 2, 0.42, 0.72);
            addBox(neonBGeos, crown.clone().addScaledVector(n1.up, -0.55), q, (hw + 0.4) * 2, 0.10, 0.82);
          }

          if (n0.type === 'boost_straight' && i === i0 + 3) {
            const lane = (cid % 3 - 1) * 5.2;
            const bp = new THREE.Mesh(new THREE.PlaneGeometry(3.4, 9.0).rotateX(-Math.PI / 2), this.boostMat);
            bp.position.copy(n0.pos).addScaledVector(n0.right, lane).addScaledVector(n0.up, 0.06);
            bp.quaternion.copy(q);
            grp.add(bp);
            this.boostPads.push({ s: n0.s, lat: lane, hit: false });
          }

          if (i % 2 === 0) {
            for (const side of [-1, 1]) {
              const dist = hw + 22 + ((i * 13 + cid * 7) % 28);
              const w = 14 + ((cid + i) % 14);
              const h = this.course.id === 'tokyo' ? (42 + ((cid * 19 + i * 11) % 75)) : (26 + ((cid * 11 + i * 7) % 40));
              const pos = n0.pos.clone().addScaledVector(n0.right, side * dist);
              if (this._isClearOfTrack(pos, i, hw + 24)) {
                pos.y += h * 0.5 - 24;
                const bIdx = (cid + i + (side > 0 ? 1 : 0)) % this.bldgMats.length;
                addBox(bldgBuckets[bIdx], pos, q, w, h, w);
                const crownPos = pos.clone().add(new THREE.Vector3(0, h * 0.5 + 0.35, 0));
                addBox(side < 0 ? neonAGeos : neonBGeos, crownPos, q, w + 0.4, 0.7, w + 0.4);
              }
            }
          }
        }

        if (shoulderGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(shoulderGeos), this.shoulderMat));
        if (curbRedGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(curbRedGeos), this.curbRedMat));
        if (curbWhiteGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(curbWhiteGeos), this.curbWhiteMat));
        if (markerGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(markerGeos), this.neonAMat));
        if (railGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(railGeos), this.railMat));
        if (neonAGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(neonAGeos), this.neonAMat));
        if (neonBGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(neonBGeos), this.neonBMat));
        if (concGeos.length) grp.add(new THREE.Mesh(mergeStaticGeometries(concGeos), this.concreteMat));
        bldgBuckets.forEach((list, idx) => {
          if (list.length) grp.add(new THREE.Mesh(mergeStaticGeometries(list), this.bldgMats[idx]));
        });
        boxUnit.dispose();

        return grp;
      }

      sampleAtS(s) {
        const clampedS = Math.max(0, s);
        const idx = Math.max(0, Math.min(this.nodes.length - 2, Math.floor(clampedS / this.nodeStep)));
        const n0 = this.nodes[idx];
        const n1 = this.nodes[idx + 1];
        const t = THREE.MathUtils.clamp((clampedS - n0.s) / this.nodeStep, 0, 1);
        return {
          idx, s: clampedS,
          pos: new THREE.Vector3().lerpVectors(n0.pos, n1.pos, t),
          fwd: new THREE.Vector3().lerpVectors(n0.fwd, n1.fwd, t).normalize(),
          right: new THREE.Vector3().lerpVectors(n0.right, n1.right, t).normalize(),
          up: new THREE.Vector3().lerpVectors(n0.up, n1.up, t).normalize(),
          yaw: lerpAngle(n0.yaw, n1.yaw, t),
          zone: n0.zone
        };
      }

      projectWorld(worldPos, hintIdx) {
        const start = Math.max(0, hintIdx - 5);
        const end = Math.min(this.nodes.length - 2, hintIdx + 12);
        let bestS = 0, bestDistSq = Infinity;

        for (let i = start; i <= end; i++) {
          const n0 = this.nodes[i], n1 = this.nodes[i + 1];
          const sx = n1.pos.x - n0.pos.x, sy = n1.pos.y - n0.pos.y, sz = n1.pos.z - n0.pos.z;
          const lenSq = sx * sx + sy * sy + sz * sz;
          const rx = worldPos.x - n0.pos.x, ry = worldPos.y - n0.pos.y, rz = worldPos.z - n0.pos.z;
          const t = THREE.MathUtils.clamp((rx * sx + ry * sy + rz * sz) / lenSq, 0, 1);
          const dx = (n0.pos.x + sx * t) - worldPos.x;
          const dy = (n0.pos.y + sy * t) - worldPos.y;
          const dz = (n0.pos.z + sz * t) - worldPos.z;
          const dSq = dx * dx + dy * dy + dz * dz;
          if (dSq < bestDistSq) {
            bestDistSq = dSq;
            bestS = n0.s + t * this.nodeStep;
          }
        }
        const bestSample = this.sampleAtS(bestS);
        const lat = (worldPos.x - bestSample.pos.x) * bestSample.right.x
                  + (worldPos.y - bestSample.pos.y) * bestSample.right.y
                  + (worldPos.z - bestSample.pos.z) * bestSample.right.z;
        return { ...bestSample, lat };
      }
    }

    function lerpAngle(a, b, t) {
      let d = b - a;
      while (d > Math.PI) d -= Math.PI * 2;
      while (d < -Math.PI) d += Math.PI * 2;
      return a + d * t;
    }

    function angleDiff(a, b) {
      let d = a - b;
      while (d > Math.PI) d -= Math.PI * 2;
      while (d < -Math.PI) d += Math.PI * 2;
      return d;
    }

    class EffectsPool {
      constructor(scene) {
        this.skids = [];
        this.skidIdx = 0;
        const skidGeo = new THREE.PlaneGeometry(0.32, 1.35).rotateX(-Math.PI / 2);
        const skidMat = new THREE.MeshBasicMaterial({
          color: 0x05060a, transparent: true, opacity: 0.65, depthWrite: false, polygonOffset: true, polygonOffsetFactor: -2
        });
        for (let i = 0; i < 200; i++) {
          const m = new THREE.Mesh(skidGeo, skidMat);
          m.visible = false;
          scene.add(m);
          this.skids.push(m);
        }

        this.particles = [];
        const smokeGeo = new THREE.SphereGeometry(0.36, 6, 6);
        for (let i = 0; i < 80; i++) {
          const mat = new THREE.MeshBasicMaterial({ color: 0xc2d0e4, transparent: true, opacity: 0, depthWrite: false });
          const mesh = new THREE.Mesh(smokeGeo, mat);
          mesh.visible = false;
          scene.add(mesh);
          this.particles.push({ mesh, mat, vel: new THREE.Vector3(), life: 0, maxLife: 1, type: 'smoke' });
        }
        const sparkGeo = new THREE.BoxGeometry(0.08, 0.08, 0.40);
        for (let i = 0; i < 48; i++) {
          const mat = new THREE.MeshBasicMaterial({ color: 0xffb800, transparent: true, opacity: 0, blending: THREE.AdditiveBlending });
          const mesh = new THREE.Mesh(sparkGeo, mat);
          mesh.visible = false;
          scene.add(mesh);
          this.particles.push({ mesh, mat, vel: new THREE.Vector3(), life: 0, maxLife: 0.5, type: 'spark' });
        }
      }

      spawnSkid(pos, quat) {
        const m = this.skids[this.skidIdx];
        this.skidIdx = (this.skidIdx + 1) % this.skids.length;
        m.position.copy(pos);
        m.quaternion.copy(quat);
        m.visible = true;
      }

      spawnSmoke(pos, vel) {
        for (const p of this.particles) {
          if (p.type === 'smoke' && p.life <= 0) {
            p.life = p.maxLife = 0.42 + Math.random() * 0.22;
            p.mesh.position.copy(pos);
            p.mesh.scale.setScalar(0.65);
            p.vel.copy(vel);
            p.vel.x += (Math.random() - 0.5) * 2.0;
            p.vel.y += 1.2 + Math.random() * 1.2;
            p.vel.z += (Math.random() - 0.5) * 2.0;
            p.mesh.visible = true;
            return;
          }
        }
      }

      spawnSparks(pos, count = 12) {
        let n = 0;
        for (const p of this.particles) {
          if (p.type === 'spark' && p.life <= 0) {
            p.life = p.maxLife = 0.25 + Math.random() * 0.2;
            p.mesh.position.copy(pos);
            p.vel.set((Math.random() - 0.5) * 18, 4 + Math.random() * 9, (Math.random() - 0.5) * 18);
            p.mesh.lookAt(pos.x + p.vel.x, pos.y + p.vel.y, pos.z + p.vel.z);
            p.mesh.visible = true;
            if (++n >= count) break;
          }
        }
      }

      update(dt) {
        for (const p of this.particles) {
          if (p.life <= 0) continue;
          p.life -= dt;
          if (p.life <= 0) { p.mesh.visible = false; continue; }
          const k = p.life / p.maxLife;
          p.mesh.position.addScaledVector(p.vel, dt);
          if (p.type === 'smoke') {
            p.mesh.scale.addScalar(dt * 2.2);
            p.mat.opacity = k * 0.34;
          } else {
            p.vel.y -= 24 * dt;
            p.mat.opacity = k * 0.95;
          }
        }
      }

      clear() {
        for (const s of this.skids) s.visible = false;
        for (const p of this.particles) { p.life = 0; p.mesh.visible = false; }
      }
    }

    function createTrafficCarMesh(colorHex, isTruck = false) {
      const g = new THREE.Group();
      const bodyMat = new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.65, roughness: 0.28 });
      const glassMat = new THREE.MeshStandardMaterial({ color: 0x0a1222, metalness: 0.3, roughness: 0.1 });
      const hlMat = new THREE.MeshBasicMaterial({ color: 0xe6fbff });
      const tlMat = new THREE.MeshBasicMaterial({ color: 0xff1e33 });
      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x15171e, roughness: 0.8 });

      const len = isTruck ? 5.6 : 4.3;
      const h = isTruck ? 1.45 : 0.72;
      const base = new THREE.Mesh(new THREE.BoxGeometry(1.88, h, len), bodyMat);
      base.position.y = 0.28 + h * 0.5;
      g.add(base);

      const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.58, isTruck ? 0.65 : 0.52, isTruck ? 2.2 : 2.1), glassMat);
      cabin.position.set(0, 0.28 + h + 0.22, isTruck ? -1.1 : 0.15);
      g.add(cabin);

      for (const side of [-1, 1]) {
        const hl = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.12, 0.08), hlMat);
        hl.position.set(side * 0.62, 0.62, -len * 0.5 - 0.02);
        g.add(hl);
        const tl = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.12, 0.08), tlMat);
        tl.position.set(side * 0.62, 0.68, len * 0.5 + 0.02);
        g.add(tl);
      }

      const wGeo = new THREE.CylinderGeometry(0.34, 0.34, 0.24, 12).rotateZ(Math.PI / 2);
      for (const [wx, wz] of [[-0.9, -len * 0.32], [0.9, -len * 0.32], [-0.9, len * 0.32], [0.9, len * 0.32]]) {
        const w = new THREE.Mesh(wGeo, wheelMat);
        w.position.set(wx, 0.34, wz);
        g.add(w);
      }
      return g;
    }

    class TrafficManager {
      constructor(scene, track) {
        this.scene = scene;
        this.track = track;
        this.cars = [];
        this.lanes = [-23.0, -13.8, -4.6, 4.6, 13.8, 23.0];
        this.palette = [0x2c4b8e, 0x7a8599, 0x1e6b52, 0x8e2438, 0xb87618, 0x452b70];
      }

      reset() {
        for (const c of this.cars) {
          this.scene.remove(c.mesh);
          disposeObjectTree(c.mesh, true);
        }
        this.cars = [];
        for (let i = 0; i < 15; i++) {
          this._spawnCar(115 + i * 54 + Math.random() * 22, 1);
        }
      }

      _spawnCar(s, difficulty) {
        const isTruck = Math.random() < 0.22;
        const laneIdx = Math.floor(Math.random() * this.lanes.length);
        const color = this.palette[Math.floor(Math.random() * this.palette.length)];
        const mesh = createTrafficCarMesh(color, isTruck);
        mesh.traverse(obj => { if (obj.isMesh) { obj.castShadow = true; obj.receiveShadow = true; } });
        this.scene.add(mesh);

        const baseSpeed = (isTruck ? 21 : 27 + Math.random() * 19) + Math.min(10, difficulty * 1.3);
        this.cars.push({
          mesh, s, lat: this.lanes[laneIdx], speed: baseSpeed, baseSpeed,
          halfLen: isTruck ? 2.8 : 2.15, passed: false, wobble: 0
        });
      }

      update(dt, playerS, difficulty) {
        const targetCount = Math.min(24, 14 + difficulty * 2);
        while (this.cars.length < targetCount) {
          this._spawnCar(playerS + 260 + Math.random() * 460, difficulty);
        }

        for (const c of this.cars) {
          let clearSpeed = c.baseSpeed;
          for (const other of this.cars) {
            if (other === c) continue;
            if (Math.abs(other.lat - c.lat) < 2.2) {
              const ds = other.s - c.s;
              if (ds > 0 && ds < 22) clearSpeed = Math.min(clearSpeed, other.speed * 0.92);
            }
          }
          c.speed = THREE.MathUtils.lerp(c.speed, clearSpeed, 3 * dt);
          c.s += c.speed * dt;
          c.wobble = THREE.MathUtils.lerp(c.wobble, 0, 5 * dt);

          if (c.s < playerS - 85) {
            c.s = playerS + 440 + Math.random() * 320;
            c.lat = this.lanes[Math.floor(Math.random() * this.lanes.length)];
            c.passed = false;
            c.wobble = 0;
          }

          const sample = this.track.sampleAtS(c.s);
          c.mesh.position.copy(sample.pos).addScaledVector(sample.right, c.lat);
          const basis = new THREE.Matrix4().makeBasis(sample.right, sample.up, sample.fwd.clone().negate());
          c.mesh.quaternion.setFromRotationMatrix(basis);
          c.mesh.rotateY(c.wobble);
        }
      }
    }

    class OverdriveGame {
      constructor() {
        this.audio = new RealEngineAudio();
        this.wrap = document.getElementById('canvas-wrap');

        this.renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
        this.renderer.setSize(window.innerWidth, window.innerHeight);
        this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.65));
        this.renderer.shadowMap.enabled = true;
        this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        this.maxAnisotropy = Math.min(12, this.renderer.capabilities.getMaxAnisotropy());
        this.renderer.outputEncoding = THREE.sRGBEncoding;
        this.renderer.toneMapping = THREE.ACESFilmicToneMapping;
        this.renderer.toneMappingExposure = 1.18;
        this.wrap.appendChild(this.renderer.domElement);

        this.scene = new THREE.Scene();
        this.scene.environment = createEnvTexture();
        this.scene.fog = new THREE.FogExp2(0x0c1430, 0.0022);

        this.camera = new THREE.PerspectiveCamera(62, window.innerWidth / window.innerHeight, 0.25, 1100);

        this.skyMat = new THREE.MeshBasicMaterial({ side: THREE.BackSide, fog: false, depthWrite: false });
        this.skyDome = new THREE.Mesh(new THREE.SphereGeometry(850, 16, 12), this.skyMat);
        this.scene.add(this.skyDome);

        this.groundMat = new THREE.MeshBasicMaterial({ color: 0x070b18 });
        this.groundPlane = new THREE.Mesh(new THREE.PlaneGeometry(1800, 1800).rotateX(-Math.PI / 2), this.groundMat);
        this.groundPlane.position.y = -32;
        this.scene.add(this.groundPlane);

        this.scene.add(new THREE.HemisphereLight(0x8bcaff, 0x101830, 1.25));
        const sun = new THREE.DirectionalLight(0xfff4e8, 1.9);
        sun.position.set(45, 80, 35);
        sun.castShadow = true;
        sun.shadow.mapSize.set(1792, 1792);
        sun.shadow.camera.near = 1;
        sun.shadow.camera.far = 260;
        sun.shadow.camera.left = -90;
        sun.shadow.camera.right = 90;
        sun.shadow.camera.top = 90;
        sun.shadow.camera.bottom = -90;
        this.scene.add(sun);

        this.track = new TrackWorld(this.scene);
        this.traffic = new TrafficManager(this.scene, this.track);
        this.fx = new EffectsPool(this.scene);

        this.selectedCarIdx = 0;
        this.selectedPaintIdx = 0;
        this.selectedCourseIdx = 0;
        this.playerCar = null;
        this.state = 'garage';

        this.showroomYaw = 0.55;
        this.cameraMode = 0;
        this.touchAutoGas = false;
        this.cameraModes = ['CHASE', 'LOW ACTION', 'HOOD'];
        this.isDragging = false;
        this.lastMouseX = 0;

        this.carPos = new THREE.Vector3(0, 0, 0);
        this.carSpeed = 0;
        this.headingYaw = 0;
        this.velYaw = 0;
        this.steerAngle = 0;
        this.wheelSpin = 0;
        this.suspPitch = 0;
        this.suspRoll = 0;
        this.trackIdx = 0;
        this.playerS = 0;
        this.playerLat = 0;
        this.impactCooldown = 0;

        this.camPos = new THREE.Vector3(0, 3.2, 8.5);
        this.camLook = new THREE.Vector3(0, 1.0, -10);
        this.camShake = 0;

        this.score = 0;
        this.combo = 1.0;
        this.bestCombo = 1.0;
        this.driftScore = 0;
        this.comboChain = 0;
        this.comboTimer = 0;
        this.timeLeft = 70.0;
        this.nextCheckpointS = 950;
        this.integrity = 100;
        this.nitro = 100;
        this.overtakes = 0;
        this.topSpeedKmh = 0;
        this.difficulty = 1;
        this.playTime = 0;

        this.keys = {};
        this._bindEvents();
        this._buildTouchControls();
        this._buildGarageUI();
        this._applyCourseAtmosphere();
        this._spawnPlayerCar();

        this.lastTime = performance.now();
        this._loop();
      }

      _bindEvents() {
        window.addEventListener('resize', () => {
          this.camera.aspect = window.innerWidth / window.innerHeight;
          this.camera.updateProjectionMatrix();
          this.renderer.setSize(window.innerWidth, window.innerHeight);
        });

        window.addEventListener('keydown', (e) => {
          this.keys[e.code] = true;
          if (e.code === 'Escape') {
            if (this.state === 'playing') this.pauseGame();
            else if (this.state === 'paused') this.resumeGame();
          }
          if (e.code === 'KeyC' && this.state === 'playing') this.cycleCamera();
          if (e.code === 'KeyM') {
            this.audio.setMuted(!this.audio.muted);
            const mb = document.getElementById('btn-mute');
            if (mb) mb.textContent = `AUDIO: ${this.audio.muted ? 'OFF' : 'ON'}`;
          }
          if (['Space', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.code)) {
            e.preventDefault();
          }
        });
        window.addEventListener('keyup', (e) => { this.keys[e.code] = false; });

        window.addEventListener('pointerdown', (e) => {
          if (this.state === 'garage' && e.target === this.renderer.domElement) {
            this.isDragging = true;
            this.lastMouseX = e.clientX;
          }
        });
        window.addEventListener('pointermove', (e) => {
          if (this.isDragging && this.state === 'garage') {
            const dx = e.clientX - this.lastMouseX;
            this.lastMouseX = e.clientX;
            this.showroomYaw += dx * 0.008;
          }
        });
        window.addEventListener('pointerup', () => { this.isDragging = false; });

        document.getElementById('btn-start').addEventListener('click', () => this.startRace());
        document.getElementById('btn-resume').addEventListener('click', () => this.resumeGame());
        document.getElementById('btn-pause').addEventListener('click', () => this.pauseGame());
        const cameraBtn = document.getElementById('btn-camera');
        if (cameraBtn) cameraBtn.addEventListener('click', () => this.cycleCamera());
        document.getElementById('btn-restart').addEventListener('click', () => this.startRace());
        document.getElementById('btn-garage-pause').addEventListener('click', () => this.returnToGarage());
        document.getElementById('btn-garage-go').addEventListener('click', () => this.returnToGarage());

        const muteBtn = document.getElementById('btn-mute');
        muteBtn.addEventListener('click', () => {
          this.audio.setMuted(!this.audio.muted);
          muteBtn.textContent = `AUDIO: ${this.audio.muted ? 'OFF' : 'ON'}`;
        });
      }

      cycleCamera() {
        this.cameraMode = (this.cameraMode + 1) % this.cameraModes.length;
        const btn = document.getElementById('btn-camera');
        if (btn) btn.textContent = `CAM: ${this.cameraModes[this.cameraMode]}`;
        this.camShake = Math.max(this.camShake, 0.08);
      }

      _buildTouchControls() {
        const touch = document.getElementById('touch-controls');
        if (!touch) return;
        const bind = (id, code) => {
          const el = document.getElementById(id);
          if (!el) return;
          const on = e => { e.preventDefault(); this.keys[code] = true; el.classList.add('pressed'); };
          const off = e => { e.preventDefault(); this.keys[code] = false; el.classList.remove('pressed'); };
          el.addEventListener('pointerdown', on);
          ['pointerup','pointercancel','pointerleave'].forEach(ev => el.addEventListener(ev, off));
        };
        bind('touch-left', 'ArrowLeft');
        bind('touch-right', 'ArrowRight');
        bind('touch-brake', 'ArrowDown');
        bind('touch-drift', 'Space');
        bind('touch-nitro', 'ShiftLeft');
        const gas = document.getElementById('touch-gas');
        if (gas) gas.addEventListener('click', () => {
          this.touchAutoGas = !this.touchAutoGas;
          gas.classList.toggle('pressed', this.touchAutoGas);
          gas.textContent = this.touchAutoGas ? 'AUTO GAS: ON' : 'AUTO GAS';
        });
      }

      _buildGarageUI() {
        const tabsEl = document.getElementById('car-tabs');
        tabsEl.innerHTML = '';
        HYPERCARS.forEach((car, idx) => {
          const btn = document.createElement('button');
          btn.className = 'sel-tab' + (idx === this.selectedCarIdx ? ' active' : '');
          btn.textContent = car.short;
          btn.addEventListener('click', () => {
            this.selectedCarIdx = idx;
            this.selectedPaintIdx = 0;
            this._refreshGarageUI();
            this._spawnPlayerCar();
          });
          tabsEl.appendChild(btn);
        });

        const courseEl = document.getElementById('course-tabs');
        courseEl.innerHTML = '';
        COURSES.forEach((course, idx) => {
          const btn = document.createElement('button');
          btn.className = 'sel-tab' + (idx === this.selectedCourseIdx ? ' course-active' : '');
          btn.textContent = course.short;
          btn.addEventListener('click', () => {
            this.selectedCourseIdx = idx;
            this._refreshGarageUI();
            this._applyCourseAtmosphere();
          });
          courseEl.appendChild(btn);
        });

        this._refreshGarageUI();
      }

      _refreshGarageUI() {
        const car = HYPERCARS[this.selectedCarIdx];
        const course = COURSES[this.selectedCourseIdx];

        document.querySelectorAll('#car-tabs .sel-tab').forEach((el, i) => {
          el.classList.toggle('active', i === this.selectedCarIdx);
        });
        document.querySelectorAll('#course-tabs .sel-tab').forEach((el, i) => {
          el.classList.toggle('course-active', i === this.selectedCourseIdx);
        });

        document.getElementById('gar-name').textContent = car.name;
        document.getElementById('gar-origin').textContent = car.origin;
        document.getElementById('gar-desc').textContent = car.desc;
        document.getElementById('course-badge').textContent = `COURSE: ${course.name}`;

        document.getElementById('sp-speed').style.width = `${(car.stats.topSpeedKmh / 410) * 100}%`;
        document.getElementById('sp-speed-txt').textContent = `${car.stats.topSpeedKmh} KM/H`;
        document.getElementById('sp-accel').style.width = `${car.stats.accel}%`;
        document.getElementById('sp-accel-txt').textContent = car.stats.accel;
        document.getElementById('sp-hand').style.width = `${car.stats.handling}%`;
        document.getElementById('sp-hand-txt').textContent = car.stats.handling;
        document.getElementById('sp-nitro').style.width = `${car.stats.nitro}%`;
        document.getElementById('sp-nitro-txt').textContent = car.stats.nitro;

        const paintRow = document.getElementById('paint-row');
        paintRow.innerHTML = '';
        car.paints.forEach((p, idx) => {
          const chip = document.createElement('button');
          chip.className = 'paint-chip' + (idx === this.selectedPaintIdx ? ' active' : '');
          chip.style.background = '#' + p.hex.toString(16).padStart(6, '0');
          chip.addEventListener('click', () => {
            this.selectedPaintIdx = idx;
            this._refreshGarageUI();
            this._spawnPlayerCar();
          });
          paintRow.appendChild(chip);
        });
        const lbl = document.createElement('span');
        lbl.className = 'paint-label';
        lbl.textContent = car.paints[this.selectedPaintIdx].name;
        paintRow.appendChild(lbl);
      }

      _applyCourseAtmosphere() {
        const course = COURSES[this.selectedCourseIdx];
        this.skyMat.map = createSkyTexture(course.skyTop, course.skyHor);
        this.skyMat.needsUpdate = true;
        this.groundMat.color.setHex(course.groundColor);
        this.scene.fog = new THREE.FogExp2(course.fogColor, course.fogDensity);
        this.track.applyCourse(course);
      }

      _spawnPlayerCar() {
        if (this.playerCar) {
          this.scene.remove(this.playerCar.root);
          disposeObjectTree(this.playerCar.root, true);
        }
        const spec = HYPERCARS[this.selectedCarIdx];
        this.playerCar = createHypercarModel(spec, this.selectedPaintIdx);
        this.playerCar.root.traverse(obj => { if (obj.isMesh) { obj.castShadow = true; obj.receiveShadow = true; } });
        this.scene.add(this.playerCar.root);
        this.playerCar.root.position.set(1.4, 0, -14);
        this.playerCar.root.rotation.set(0, 0, 0);
      }

      startRace() {
        try { this.audio.init(); }
        catch (audioError) { console.warn('OVERDRIVE audio unavailable; continuing without sound:', audioError); }
        this._applyCourseAtmosphere();
        this.traffic.reset();
        this.fx.clear();
        this._spawnPlayerCar();

        const carSpec = HYPERCARS[this.selectedCarIdx];
        const course = COURSES[this.selectedCourseIdx];
        document.getElementById('hud-car-name').textContent = carSpec.short;
        document.getElementById('hud-course-name').textContent = course.short;
        document.getElementById('hud-eng-type').textContent = carSpec.engine.label;

        this.carPos.set(3.2, 0, -16);
        this.carSpeed = 12;
        this.headingYaw = 0;
        this.velYaw = 0;
        this.steerAngle = 0;
        this.wheelSpin = 0;
        this.suspPitch = 0;
        this.suspRoll = 0;
        this.trackIdx = 1;
        this.playerS = 16;
        this.playerLat = 3.2;
        this.impactCooldown = 0;

        this.camPos.set(3.2, 3.2, -7.5);
        this.camLook.set(3.2, 1.0, -32);
        this.camShake = 0;

        this.score = 0;
        this.combo = 1.0;
        this.bestCombo = 1.0;
        this.driftScore = 0;
        this.comboChain = 0;
        this.comboTimer = 0;
        this.timeLeft = 70.0;
        this.nextCheckpointS = 950;
        this.integrity = 100;
        this.nitro = 100;
        this.overtakes = 0;
        this.topSpeedKmh = 0;
        this.difficulty = 1;
        this.playTime = 0;

        document.getElementById('screen-title').classList.add('hidden');
        document.getElementById('screen-pause').classList.add('hidden');
        document.getElementById('screen-gameover').classList.add('hidden');
        document.getElementById('hud').classList.add('active');
        this.state = 'playing';
        document.getElementById('touch-controls').style.display =
          (window.matchMedia('(pointer: coarse)').matches || window.innerWidth <= 820) ? 'flex' : 'none';
        this.callout(`${carSpec.short} // IGNITION!`, '#00f0ff');
      }

      returnToGarage() {
        this.state = 'garage';
        document.getElementById('touch-controls').style.display = 'none';
        this.audio.update(0.016, 0, 100, false, 0, 0, false, HYPERCARS[this.selectedCarIdx].engine, false);
        this.traffic.cars.forEach(c => this.scene.remove(c.mesh));
        this.traffic.cars = [];
        this.fx.clear();
        this._applyCourseAtmosphere();
        this._spawnPlayerCar();
        document.getElementById('hud').classList.remove('active');
        document.getElementById('screen-pause').classList.add('hidden');
        document.getElementById('screen-gameover').classList.add('hidden');
        document.getElementById('screen-title').classList.remove('hidden');
        document.getElementById('nitro-vignette').style.opacity = '0';
        document.body.classList.remove('overdrive-fever', 'speed-rush');
      }

      pauseGame() {
        this.state = 'paused';
        document.getElementById('touch-controls').style.display = 'none';
        this.audio.update(0.016, 0, 100, false, 0, 0, false, HYPERCARS[this.selectedCarIdx].engine, false);
        document.getElementById('screen-pause').classList.remove('hidden');
      }

      resumeGame() {
        this.state = 'playing';
        document.getElementById('touch-controls').style.display =
          (window.matchMedia('(pointer: coarse)').matches || window.innerWidth <= 820) ? 'flex' : 'none';
        this.lastTime = performance.now();
        document.getElementById('screen-pause').classList.add('hidden');
      }

      endGame(reason) {
        this.state = 'gameover';
        document.getElementById('touch-controls').style.display = 'none';
        this.audio.update(0.016, 0, 100, false, 0, 0, false, HYPERCARS[this.selectedCarIdx].engine, false);
        document.getElementById('nitro-vignette').style.opacity = '0';
        document.body.classList.remove('overdrive-fever', 'speed-rush');
        document.getElementById('hud').classList.remove('active');
        document.getElementById('screen-gameover').classList.remove('hidden');

        document.getElementById('gameover-reason').textContent = reason;
        document.getElementById('go-score').textContent = Math.floor(this.score).toLocaleString();
        document.getElementById('go-dist').textContent = `${(this.playerS / 1000).toFixed(2)} km`;
        document.getElementById('go-topspeed').textContent = `${Math.round(this.topSpeedKmh)} km/h`;
        document.getElementById('go-overtakes').textContent = this.overtakes;
        document.getElementById('go-best-combo').textContent = `x${this.bestCombo.toFixed(1)}`;
        document.getElementById('go-drift-score').textContent = Math.floor(this.driftScore).toLocaleString();

        const s = this.score;
        const rank = s > 110000 ? 'RANK S++' : s > 75000 ? 'RANK S+' : s > 45000 ? 'RANK S' : s > 25000 ? 'RANK A' : s > 12000 ? 'RANK B' : 'RANK C';
        document.getElementById('go-rank').textContent = rank;
      }

      callout(text, color = '#00f0ff') {
        const feed = document.getElementById('callout-feed');
        const el = document.createElement('div');
        el.className = 'callout';
        el.style.color = color;
        el.style.borderLeftColor = color;
        el.textContent = text;
        feed.appendChild(el);
        setTimeout(() => el.remove(), 1320);
      }

      _updateDriving(dt) {
        const carSpec = HYPERCARS[this.selectedCarIdx];
        const stats = carSpec.stats;
        const odTuneLevel = Math.max(0, Math.min(10, Number(localStorage.getItem('odTuneLevel') || 0)));
        const maxSpeedMs = (stats.topSpeedKmh / 3.6) * (1 + odTuneLevel * 0.012);
        const maxRevMs = -18.5;
        const accelPower = (24 + (stats.accel - 80) * 0.55) * (1 + odTuneLevel * 0.018);

        const throttle = (this.keys['KeyW'] || this.keys['ArrowUp'] || this.touchAutoGas) ? 1 : 0;
        const brakeRev = (this.keys['KeyS'] || this.keys['ArrowDown']) ? 1 : 0;
        const steerL = (this.keys['KeyA'] || this.keys['ArrowLeft']) ? 1 : 0;
        const steerR = (this.keys['KeyD'] || this.keys['ArrowRight']) ? 1 : 0;
        const steerIn = steerL - steerR;
        const wantDrift = !!this.keys['Space'] && this.carSpeed > 18;
        const wantNitro = !!(this.keys['ShiftLeft'] || this.keys['ShiftRight']) && this.nitro > 1.5 && this.carSpeed > 8;

        const nitroBoost = wantNitro ? 1.0 + (stats.nitro / 100) * 0.34 : 1.0;
        if (wantNitro) this.nitro = Math.max(0, this.nitro - 25 * dt);
        else this.nitro = Math.min(100, this.nitro + 3.4 * dt);

        const effMax = maxSpeedMs * nitroBoost * (this.combo >= 5 ? 1.08 : 1.0);

        if (throttle || wantNitro) {
          if (this.carSpeed < 0) {
            this.carSpeed += 52 * dt;
          } else {
            const ratio = THREE.MathUtils.clamp(this.carSpeed / effMax, 0, 1);
            const push = accelPower * (1.0 - 0.54 * ratio) * (wantNitro ? 1.68 : 1.0);
            this.carSpeed += push * dt;
          }
        } else if (brakeRev) {
          if (this.carSpeed > 0.6) {
            this.carSpeed = Math.max(0, this.carSpeed - 52 * dt);
          } else {
            this.carSpeed -= 22 * dt;
          }
        } else {
          if (this.carSpeed > 0) this.carSpeed = Math.max(0, this.carSpeed - (3.6 + this.carSpeed * 0.08) * dt);
          else if (this.carSpeed < 0) this.carSpeed = Math.min(0, this.carSpeed + (6.0 + Math.abs(this.carSpeed) * 0.15) * dt);
        }
        this.carSpeed = THREE.MathUtils.clamp(this.carSpeed, maxRevMs, effMax);
        const isReverse = this.carSpeed < -0.4;

        const absSpd = Math.abs(this.carSpeed);
        const speedNorm = THREE.MathUtils.clamp(absSpd / 55, 0, 1);
        const turnRate = (1.16 + (stats.handling - 80) * 0.022) * (0.48 + 0.52 * speedNorm) * (1.0 - 0.26 * speedNorm);
        const driftMult = wantDrift ? 1.38 * stats.driftSlip : 1.0;

        this.steerAngle = THREE.MathUtils.lerp(this.steerAngle, steerIn * 0.44, 11 * dt);
        if (absSpd > 0.6) {
          const steerSign = isReverse ? -1 : 1;
          this.headingYaw += steerIn * steerSign * turnRate * driftMult * dt;
        }

        const gripRate = wantDrift ? 1.55 : (8.0 * stats.grip);
        this.velYaw = lerpAngle(this.velYaw, this.headingYaw, 1 - Math.exp(-gripRate * dt));

        let slipAngle = angleDiff(this.headingYaw, this.velYaw);
        const maxSlip = wantDrift ? THREE.MathUtils.degToRad(32) : THREE.MathUtils.degToRad(18);
        if (Math.abs(slipAngle) > maxSlip) {
          this.velYaw = this.headingYaw - Math.sign(slipAngle) * maxSlip;
          slipAngle = angleDiff(this.headingYaw, this.velYaw);
        }
        const driftIntensity = isReverse ? 0 : THREE.MathUtils.clamp(Math.abs(slipAngle) / THREE.MathUtils.degToRad(30), 0, 1);

        if (driftIntensity > 0.18 && wantDrift) {
          const driftPoints = driftIntensity * Math.max(0, absSpd) * 18 * dt;
          this.driftScore += driftPoints;
          this.score += driftPoints * this.combo;
          this.nitro = Math.min(100, this.nitro + driftIntensity * 19 * dt);
        }

        const prevProj = this.track.projectWorld(this.carPos, this.trackIdx);
        const moveDir = new THREE.Vector3(-Math.sin(this.velYaw), 0, -Math.cos(this.velYaw));
        this.carPos.addScaledVector(moveDir, this.carSpeed * dt);

        const proj = this.track.projectWorld(this.carPos, prevProj.idx);
        this.trackIdx = proj.idx;
        this.playerS = proj.s;
        this.playerLat = proj.lat;

        const maxLat = this.track.halfWidth - 2.4;
        if (Math.abs(proj.lat) > maxLat) {
          const sideSign = Math.sign(proj.lat);
          const safeLat = sideSign * (maxLat - 0.16);
          const clampedPt = proj.pos.clone().addScaledVector(proj.right, safeLat);
          this.carPos.x = clampedPt.x;
          this.carPos.z = clampedPt.z;
          this.carPos.y = clampedPt.y;

          const relYaw = angleDiff(this.headingYaw, proj.yaw);
          if (sideSign * relYaw < 0) {
            this.headingYaw = lerpAngle(this.headingYaw, proj.yaw - sideSign * 0.025, 0.20);
          }
          this.velYaw = lerpAngle(this.velYaw, proj.yaw - sideSign * 0.020, 0.24);

          if (this.impactCooldown <= 0 && absSpd > 14) {
            this.carSpeed *= 0.985;
            this.camShake = Math.max(this.camShake, 0.09);
            this.audio.playImpact(0.22);
            this.fx.spawnSparks(this.carPos.clone().addScaledVector(proj.right, sideSign * 1.0).add(new THREE.Vector3(0, 0.5, 0)), 3);
            this.impactCooldown = 0.42;
          }
        } else {
          const surfacePt = proj.pos.clone().addScaledVector(proj.right, proj.lat);
          this.carPos.y = THREE.MathUtils.lerp(this.carPos.y, surfacePt.y, 1 - Math.exp(-20 * dt));
        }

        if (this.impactCooldown > 0) this.impactCooldown -= dt;

        for (const pad of this.track.boostPads) {
          if (!pad.hit && Math.abs(this.playerS - pad.s) < 5.5 && Math.abs(this.playerLat - pad.lat) < 2.5) {
            pad.hit = true;
            this.nitro = Math.min(100, this.nitro + 22);
            this.carSpeed = Math.min(effMax * 1.05, this.carSpeed + 18);
            this.audio.playChime(820, 1280);
            this.callout('BOOST PAD! +NITRO', '#00ffaa');
          }
        }

        this.track.ensureAhead(this.playerS);

        const flatFwd = new THREE.Vector3(-Math.sin(this.headingYaw), 0, -Math.cos(this.headingYaw));
        const carFwd = flatFwd.clone().addScaledVector(proj.up, -flatFwd.dot(proj.up)).normalize();
        const carRight = new THREE.Vector3().crossVectors(carFwd, proj.up).normalize();
        const carUp = new THREE.Vector3().crossVectors(carRight, carFwd).normalize();
        const rotMat = new THREE.Matrix4().makeBasis(carRight, carUp, carFwd.clone().negate());
        const targetQuat = new THREE.Quaternion().setFromRotationMatrix(rotMat);

        this.playerCar.root.position.copy(this.carPos);
        this.playerCar.root.quaternion.slerp(targetQuat, 1 - Math.exp(-18 * dt));

        const targetPitch = (brakeRev && this.carSpeed > 0) ? -0.042 : (wantNitro ? 0.036 : (throttle ? 0.018 : 0));
        const targetRoll = -steerIn * speedNorm * 0.045 + slipAngle * 0.07;
        this.suspPitch = THREE.MathUtils.lerp(this.suspPitch, targetPitch, 10 * dt);
        this.suspRoll = THREE.MathUtils.lerp(this.suspRoll, targetRoll, 9 * dt);
        this.playerCar.chassis.rotation.x = this.suspPitch;
        this.playerCar.chassis.rotation.z = this.suspRoll;

        this.playerCar.taillightMat.emissiveIntensity = (brakeRev && this.carSpeed > 0.5) ? 3.5 : 1.4;
        this.playerCar.reverseMat.emissiveIntensity = isReverse ? 2.5 : 0;

        this.wheelSpin -= (this.carSpeed * dt) / 0.36;
        for (const w of this.playerCar.wheels) {
          w.spinGroup.rotation.x = this.wheelSpin;
          if (w.front) w.steerPivot.rotation.y = this.steerAngle * 0.85;
        }

        const flameActive = wantNitro || (throttle && this.carSpeed > maxSpeedMs * 0.85);
        const odNeonOwned = localStorage.getItem('odNeonOwned') === '1';
        this.playerCar.flameMat.color.setHex((wantNitro || odNeonOwned) ? 0x00f0ff : 0xff7722);
        this.playerCar.flameMat.opacity = wantNitro ? (0.75 + Math.random() * 0.25) : (flameActive ? 0.45 : 0);
        for (const f of this.playerCar.exhaustFlames) {
          f.visible = flameActive;
          if (flameActive) f.scale.set(1, 1, (wantNitro ? 1.35 : 0.65) + Math.random() * 0.55);
        }

        if (driftIntensity > 0.22 && this.carSpeed > 14) {
          const rearCenter = this.carPos.clone().addScaledVector(carFwd, -1.36).addScaledVector(carUp, 0.04);
          const rl = rearCenter.clone().addScaledVector(carRight, -0.94);
          const rr = rearCenter.clone().addScaledVector(carRight, 0.94);
          this.fx.spawnSkid(rl, targetQuat);
          this.fx.spawnSkid(rr, targetQuat);
          if (Math.random() < 0.7) {
            this.fx.spawnSmoke(rl, carFwd.clone().multiplyScalar(-this.carSpeed * 0.16));
            this.fx.spawnSmoke(rr, carFwd.clone().multiplyScalar(-this.carSpeed * 0.16));
          }
        }

        this.traffic.update(dt, this.playerS, this.difficulty);
        for (const tc of this.traffic.cars) {
          const ds = tc.s - this.playerS;
          const dlat = Math.abs(tc.lat - this.playerLat);

          if (!tc.passed && ds < -3.2 && ds > -14) {
            tc.passed = true;
            if (dlat < 3.7 && this.carSpeed > 32) {
              this.overtakes++;
              this.comboChain++;
              this.combo = Math.min(10.0, +(this.combo + (this.comboChain > 2 ? 0.5 : 0.25)).toFixed(2));
              this.bestCombo = Math.max(this.bestCombo, this.combo);
              this.comboTimer = 4.5;
              const pts = Math.round(500 * this.combo);
              this.score += pts;
              this.nitro = Math.min(100, this.nitro + 15);
              this.audio.playChime(740 + this.comboChain * 55, 1180 + this.comboChain * 75);
              this.callout(`${this.comboChain >= 4 ? 'GODLIKE WEAVE' : this.comboChain === 3 ? 'TRIPLE OVERTAKE' : this.comboChain === 2 ? 'DOUBLE OVERTAKE' : 'NEAR MISS'}! +${pts}`, '#00f0ff');
            }
          }

          if (Math.abs(ds) < tc.halfLen + 2.0 && dlat < 1.85 && this.impactCooldown <= 0) {
            this.impactCooldown = 0.45;
            const impactSpeed = Math.max(0, absSpd - tc.speed);
            this.carSpeed = isReverse ? 5 : Math.max(10, this.carSpeed * 0.56);
            this.integrity = Math.max(0, this.integrity - (10 + impactSpeed * 0.30));
            this.combo = 1.0;
            this.comboChain = 0;
            this.camShake = 0.80;
            this.audio.playImpact(1.1);
            tc.wobble = (this.playerLat < tc.lat ? -0.22 : 0.22);
            tc.s += 6;
            this.fx.spawnSparks(this.carPos.clone().add(new THREE.Vector3(0, 0.7, 0)), 18);
            this.callout('IMPACT! CHASSIS DAMAGED', '#ff2a3c');
            if (this.integrity <= 0) { this.integrity = 1; this.callout('CRITICAL DAMAGE! REACH NEXT BONUS GATE', '#ff2a3c'); }
          }
        }

        this.playTime += dt;
        this.difficulty = 1 + Math.floor(this.playTime / 28);
        if (this.playerS >= this.nextCheckpointS) {
          this.timeLeft += 22.0;
          this.integrity = Math.min(100, this.integrity + 18);
          this.nitro = Math.min(100, this.nitro + 25);
          this.score += 5000;
          this.nextCheckpointS += 950;
          this.audio.playChime(520, 980);
          this.callout('DISTANCE BONUS! +5,000  /  REPAIR + NITRO', '#ffb800');
        }

        if (this.comboTimer > 0) {
          this.comboTimer -= dt;
          if (this.comboTimer <= 0) {
            this.combo = Math.max(1.0, +(this.combo - 0.5).toFixed(2));
            this.comboChain = 0;
          }
        }

        const kmh = absSpd * 3.6;
        if (!isReverse && kmh > this.topSpeedKmh) this.topSpeedKmh = kmh;
        if (!isReverse) this.score += (this.carSpeed * 2.2) * this.combo * dt;

        const camYaw = lerpAngle(this.velYaw, this.headingYaw, 0.42);
        const camFwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
        const speedPullback = speedNorm * 2.2 + (wantNitro ? 1.4 : 0);
        const camDistance = this.cameraMode === 1 ? 3.9 : this.cameraMode === 2 ? 0.85 : 6.8 + speedPullback;
        const camHeight = this.cameraMode === 1 ? 1.05 : this.cameraMode === 2 ? 1.22 : 2.55 + speedNorm * 0.3;
        const camOffset = this.cameraMode === 2 ? 1.45 : -camDistance;
        const desiredCamPos = this.carPos.clone()
          .addScaledVector(camFwd, camOffset)
          .addScaledVector(proj.up, camHeight);

        const camRoadSample = this.track.projectWorld(desiredCamPos, this.trackIdx);
        const minCameraClearance = this.cameraMode === 2 ? 0.72 : 1.65;
        desiredCamPos.y = Math.max(desiredCamPos.y, camRoadSample.pos.y + minCameraClearance);

        this.camPos.lerp(desiredCamPos, 1 - Math.exp(-9.5 * dt));

        const desiredLook = this.carPos.clone()
          .addScaledVector(carFwd, this.cameraMode === 2 ? 24.0 : 12.0)
          .addScaledVector(proj.up, this.cameraMode === 2 ? 0.45 : 1.05);
        this.camLook.lerp(desiredLook, 1 - Math.exp(-14 * dt));

        this.camera.position.copy(this.camPos);
        if (this.camShake > 0.01) {
          this.camera.position.x += (Math.random() - 0.5) * this.camShake;
          this.camera.position.y += (Math.random() - 0.5) * this.camShake * 0.8;
          this.camShake = Math.max(0, this.camShake - 2.6 * dt);
        }
        this.camera.lookAt(this.camLook);

        const targetFov = (this.cameraMode === 2 ? 68 : 61) + speedNorm * 18 + (wantNitro ? 12 : 0);
        this.camera.fov = THREE.MathUtils.lerp(this.camera.fov, targetFov, 7 * dt);
        this.camera.updateProjectionMatrix();

        this.skyDome.position.copy(this.camera.position);
        this.groundPlane.position.set(this.carPos.x, this.carPos.y - 38, this.carPos.z);

        document.getElementById('nitro-vignette').style.opacity = wantNitro ? '0.92' : (this.combo >= 5 ? '0.62' : (kmh > 290 ? '0.35' : '0'));
        document.body.classList.toggle('overdrive-fever', this.combo >= 5 || wantNitro);
        document.body.classList.toggle('speed-rush', kmh > 250 || wantNitro);
        const engTelemetry = this.audio.update(dt, this.carSpeed, maxSpeedMs, isReverse, throttle || (isReverse && brakeRev ? 1 : 0), driftIntensity, wantNitro, carSpec.engine, true)
          || { gear
