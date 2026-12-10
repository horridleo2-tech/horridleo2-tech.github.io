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

    /* ==================== APP STORE LOBBY ==================== */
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
      gap: 22px;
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
      font-size: clamp(24px, 3.5vw, 34px);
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
      width: min(230px, 65vw);
      padding: 9px 14px 9px 34px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.13);
      background: rgba(255, 255, 255, 0.07);
      color: #fff;
      font-size: 13.5px;
      outline: none;
    }
    .search-box input:focus {
      border-color: var(--blue);
      background: rgba(255, 255, 255, 0.12);
    }
    .search-box svg {
      position: absolute;
      left: 11px;
      opacity: 0.55;
      pointer-events: none;
    }

    .btn-import-all {
      padding: 9px 14px;
      border-radius: 12px;
      border: 1px solid rgba(56, 228, 255, 0.35);
      background: rgba(56, 228, 255, 0.12);
      color: #7eeeff;
      font-size: 12.5px;
      font-weight: 800;
      cursor: pointer;
    }
    .btn-import-all:hover { background: rgba(56, 228, 255, 0.22); }

    /* Category Bar */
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
      transition: all 0.15s;
    }
    .cat-pill:hover { color: #fff; background: rgba(255, 255, 255, 0.1); }
    .cat-pill.active {
      background: var(--blue);
      border-color: var(--blue);
      color: #fff;
      box-shadow: 0 4px 16px rgba(10, 132, 255, 0.35);
    }

    /* Hero Spotlight */
    .hero-banner {
      position: relative;
      border-radius: 24px;
      padding: 26px 28px;
      background: linear-gradient(125deg, rgba(16, 26, 48, 0.96) 0%, rgba(20, 34, 64, 0.88) 55%, rgba(10, 132, 255, 0.26) 100%);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 22px 50px rgba(0, 0, 0, 0.42);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
      flex-wrap: wrap;
    }

    .hero-left { flex: 1 1 360px; }
    .hero-tag {
      display: inline-block;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.3px;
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
    }
    .btn-primary-pill:hover { background: var(--blue-hover); }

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

    /* Section Header */
    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }
    .section-head h2 { font-size: 20px; font-weight: 800; }
    .section-head span { font-size: 13px; color: var(--muted); font-weight: 600; }

    /* App Cards */
    .apps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 16px;
    }

    .app-card {
      background: var(--card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
      transition: transform 0.18s, border-color 0.18s;
    }
    .app-card:hover {
      transform: translateY(-3px);
      border-color: rgba(255, 255, 255, 0.24);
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

    .app-meta { flex: 1; min-width: 0; }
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
    .mini-chip.ready {
      background: rgba(48, 209, 88, 0.16);
      color: #63e6be;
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
      flex-shrink: 0;
    }
    .btn-get:hover {
      background: var(--blue);
      color: #fff;
      border-color: var(--blue);
    }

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
      padding-top: 2px;
    }
    .info-link {
      background: none;
      border: none;
      color: #64d2ff;
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .info-link:hover { text-decoration: underline; }

    .btn-link-file {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #cbd5e1;
      border-radius: 8px;
      padding: 5px 10px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-link-file:hover { background: rgba(255, 255, 255, 0.14); color: #fff; }

    /* ==================== DETAIL MODAL ==================== */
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
      font-size: 12.5px;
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

    /* ==================== PLAYER VIEWPORT SHELL ==================== */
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
      width: 8px; height: 8px;
      border-radius: 50%;
      background: var(--green);
      box-shadow: 0 0 8px var(--green);
      flex-shrink: 0;
    }

    .sys-actions { display: flex; align-items: center; gap: 6px; }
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

    #store-toast {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%) translateY(14px);
      z-index: 90;
      background: rgba(20, 26, 40, 0.94);
      border: 1px solid rgba(56, 228, 255, 0.45);
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s, transform 0.2s;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
    }
    #store-toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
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

  <!-- 1. APP STORE GAME LOBBY -->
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
            <div class="store-kicker">App Store Arcade Launcher</div>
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
          <button type="button" class="btn-import-all" id="btn-import-all">📂 게임 HTML 연결</button>
        </div>
      </header>

      <div class="category-bar" id="category-bar">
        <button type="button" class="cat-pill active" data-cat="all">전체 게임 (3)</button>
        <button type="button" class="cat-pill" data-cat="racing">레이싱</button>
        <button type="button" class="cat-pill" data-cat="survivor">액션 / 서바이버</button>
        <button type="button" class="cat-pill" data-cat="arcade">3D 멀티 허브</button>
      </div>

      <!-- Featured Hero -->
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
  <div id="detail-modal">
    <div class="detail-sheet">
      <div class="detail-head">
        <div class="app-icon" id="dt-icon"></div>
        <div style="flex:1; min-width:0;">
          <h3 id="dt-title" style="font-size:21px; font-weight:900;"></h3>
          <p id="dt-sub" style="font-size:13px; color:var(--muted); margin-top:3px;"></p>
          <div style="display:flex; gap:8px; margin-top:10px; flex-wrap:wrap;">
            <button type="button" class="btn-primary-pill" id="dt-play-btn" style="padding:8px 20px; font-size:13px;">▶ 게임 실행</button>
            <button type="button" class="btn-secondary-pill" id="dt-close-btn" style="padding:8px 16px; font-size:13px;">닫기</button>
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

  <!-- 3. IN-GAME VIEWPORT SHELL -->
  <div id="player-shell">
    <div class="system-bar">
      <button type="button" class="sys-back-btn" id="btn-back-lobby">‹ GAME LOBBY</button>
      <div class="sys-title">
        <span class="live-dot"></span>
        <span id="running-game-title">GAME</span>
      </div>
      <div class="sys-actions">
        <button type="button" class="sys-mini-btn" id="btn-reload-game">↻ 재시작</button>
        <button type="button" class="sys-mini-btn" id="btn-fullscreen">⛶ 전체화면</button>
      </div>
    </div>
    <div id="iframe-host"></div>
  </div>

  <input type="file" id="file-input-multi" accept=".html,.htm,text/html" multiple hidden />
  <input type="file" id="file-input-single" accept=".html,.htm,text/html" hidden />
  <div id="store-toast">알림</div>

  <script>
    (function () {
      'use strict';

      // 로컬 스토리지/파일 안전 저장용 (IndexedDB)
      const DB_NAME = 'GameLobbyStoreDB';
      const STORE_NAME = 'games';

      function openStoreDB() {
        return new Promise((resolve, reject) => {
          if (!window.indexedDB) { reject(new Error('IndexedDB 미지원')); return; }
          const req = indexedDB.open(DB_NAME, 1);
          req.onupgradeneeded = () => {
            const db = req.result;
            if (!db.objectStoreNames.contains(STORE_NAME)) db.createObjectStore(STORE_NAME);
          };
          req.onsuccess = () => resolve(req.result);
          req.onerror = () => reject(req.error);
        });
      }

      async function saveGameSource(id, htmlText) {
        const db = await openStoreDB();
        return new Promise((resolve, reject) => {
          const tx = db.transaction(STORE_NAME, 'readwrite');
          tx.objectStore(STORE_NAME).put(htmlText, id);
          tx.oncomplete = () => resolve();
          tx.onerror = () => reject(tx.error);
        });
      }

      async function loadGameSource(id) {
        try {
          const db = await openStoreDB();
          return await new Promise((resolve) => {
            const tx = db.transaction(STORE_NAME, 'readonly');
            const req = tx.objectStore(STORE_NAME).get(id);
            req.onsuccess = () => resolve(req.result || null);
            req.onerror = () => resolve(null);
          });
        } catch (_) {
          return null;
        }
      }

      // 3개 게임 카탈로그 정의
      const GAMES = [
        {
          id: 'overdrive',
          fileName: 'overdrive.html',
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
          fileName: 'crimson.html',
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
          fileName: 'blox.html',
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

      // State
      const savedMap = {};
      let activeCategory = 'all';
      let searchQuery = '';
      let heroIndex = 0;
      let currentRunningId = null;
      let pendingSingleId = null;

      const lobbyView = document.getElementById('lobby-view');
      const appsGrid = document.getElementById('apps-grid');
      const visibleCount = document.getElementById('visible-count');
      const detailModal = document.getElementById('detail-modal');
      const playerShell = document.getElementById('player-shell');
      const iframeHost = document.getElementById('iframe-host');
      const toastEl = document.getElementById('store-toast');

      function showToast(msg) {
        toastEl.textContent = msg;
        toastEl.classList.add('show');
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => toastEl.classList.remove('show'), 2200);
      }

      // localStorage fallback shim for file:// srcdoc iframes
      const LS_SHIM = '<scr' + 'ipt>(function(){try{var t="__t";localStorage.setItem(t,"1");localStorage.removeItem(t);}catch(e){var m=(window.parent&&window.parent.__hubMem)||(window.parent.__hubMem={});var s={getItem:function(k){return Object.prototype.hasOwnProperty.call(m,k)?m[k]:null;},setItem:function(k,v){m[k]=String(v);},removeItem:function(k){delete m[k];},clear:function(){for(var k in m)delete m[k];}};try{Object.defineProperty(window,"localStorage",{value:s,configurable:true});}catch(_){}}})();</scr' + 'ipt>';

      function injectShim(html) {
        if (/<head[^>]*>/i.test(html)) {
          return html.replace(/<head[^>]*>/i, (m) => m + LS_SHIM);
        }
        return LS_SHIM + html;
      }

      function renderHero() {
        const g = GAMES[heroIndex];
        document.getElementById('hero-tag').textContent = g.tag;
        document.getElementById('hero-title').textContent = g.title;
        document.getElementById('hero-desc').textContent = g.shortDesc;
        document.getElementById('hero-icon').innerHTML = g.iconSvg;

        const dots = document.getElementById('hero-dots');
        dots.innerHTML = '';
        GAMES.forEach((item, idx) => {
          const d = document.createElement('button');
          d.type = 'button';
          d.className = 'hero-dot' + (idx === heroIndex ? ' active' : '');
          d.setAttribute('aria-label', item.title);
          d.addEventListener('click', () => {
            heroIndex = idx;
            renderHero();
          });
          dots.appendChild(d);
        });
      }

      function renderCards() {
        const q = searchQuery.trim().toLowerCase();
        const filtered = GAMES.filter(g => {
          const catOk = activeCategory === 'all' || g.category === activeCategory;
          const qOk = !q || g.title.toLowerCase().includes(q) || g.subtitle.toLowerCase().includes(q) || g.genre.toLowerCase().includes(q) || g.badges.some(b => b.toLowerCase().includes(q));
          return catOk && qOk;
        });

        visibleCount.textContent = `총 ${filtered.length}개 타이틀`;
        appsGrid.innerHTML = '';

        if (filtered.length === 0) {
          appsGrid.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:36px;color:var(--muted);">검색 조건에 맞는 게임이 없습니다.</div>';
          return;
        }

        filtered.forEach(g => {
          const isLinked = !!savedMap[g.id];
          const card = document.createElement('article');
          card.className = 'app-card';
          card.innerHTML = `
            <div class="app-top">
              <div class="app-icon">${g.iconSvg}</div>
              <div class="app-meta">
                <div class="app-name">${g.title}</div>
                <div class="app-sub">${g.subtitle}</div>
                <div class="app-tags-inline">
                  ${g.badges.map(b => `<span class="mini-chip">${b}</span>`).join('')}
                  ${isLinked ? '<span class="mini-chip ready">내장 연결됨 ✓</span>' : ''}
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
              <button type="button" class="btn-link-file" data-link="${g.id}">${isLinked ? '파일 변경' : g.fileName + ' 연결'}</button>
            </div>
          `;
          appsGrid.appendChild(card);
        });
      }

      function openDetailModal(id) {
        const g = GAMES.find(x => x.id === id);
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
        document.getElementById('dt-play-btn').onclick = () => {
          detailModal.classList.remove('open');
          launchGame(g.id);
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

      async function launchGame(id) {
        const g = GAMES.find(x => x.id === id);
        if (!g) return;

        let html = savedMap[id] || await loadGameSource(id);

        // If on http(s):// and not stored in IndexedDB, check whether the sibling .html exists
        if (!html && location.protocol.startsWith('http')) {
          try {
            const res = await fetch(g.fileName);
            if (res.ok) html = await res.text();
          } catch (_) {}
        }

        // If on file:// and not in IndexedDB, load sibling file via iframe src directly
        if (!html && location.protocol === 'file:') {
          mountIframe({ src: g.fileName }, g);
          showToast(`"${g.fileName}" 실행 중 (안 열리면 상단 '게임 HTML 연결'을 사용하세요)`);
          return;
        }

        if (!html) {
          showToast(`"${g.title}" HTML 파일을 먼저 연결해 주세요!`);
          pendingSingleId = g.id;
          document.getElementById('file-input-single').click();
          return;
        }

        mountIframe({ srcdoc: injectShim(html) }, g);
      }

      function mountIframe(sourceOpts, gameMeta) {
        destroyRunningFrame();
        currentRunningId = gameMeta.id;
        document.getElementById('running-game-title').textContent = `${gameMeta.title} — ${gameMeta.subtitle}`;

        const frame = document.createElement('iframe');
        frame.className = 'game-frame';
        frame.allow = 'autoplay; fullscreen; gamepad';
        if (sourceOpts.srcdoc !== undefined) {
          frame.srcdoc = sourceOpts.srcdoc;
        } else {
          frame.src = sourceOpts.src;
        }
        frame.addEventListener('load', () => {
          try { frame.contentWindow && frame.contentWindow.focus(); } catch (_) {}
        });

        iframeHost.appendChild(frame);
        lobbyView.classList.add('hidden');
        playerShell.classList.add('active');
      }

      function exitToLobby() {
        if (document.fullscreenElement) {
          document.exitFullscreen().catch(() => {});
        }
        destroyRunningFrame();
        currentRunningId = null;
        playerShell.classList.remove('active');
        lobbyView.classList.remove('hidden');
      }

      function detectGameId(htmlText, fileName) {
        const lowerName = (fileName || '').toLowerCase();
        if (htmlText.includes('OVERDRIVE // 3D Hypercar Racing') || htmlText.includes('OverdriveGame')) return 'overdrive';
        if (htmlText.includes('CRIMSON SANCTUM') || htmlText.includes('CrimsonSanctum')) return 'crimson';
        if (htmlText.includes('BLOX ARCADE 3D') || htmlText.includes('duel1v1')) return 'blox';
        if (lowerName.includes('overdrive')) return 'overdrive';
        if (lowerName.includes('crimson')) return 'crimson';
        if (lowerName.includes('blox')) return 'blox';
        return null;
      }

      // Event Bindings
      document.getElementById('category-bar').addEventListener('click', (e) => {
        const btn = e.target.closest('.cat-pill');
        if (!btn) return;
        activeCategory = btn.dataset.cat;
        document.querySelectorAll('#category-bar .cat-pill').forEach(b => b.classList.toggle('active', b === btn));
        renderCards();
      });

      document.getElementById('store-search').addEventListener('input', (e) => {
        searchQuery = e.target.value;
        renderCards();
      });

      document.getElementById('hero-play-btn').addEventListener('click', () => launchGame(GAMES[heroIndex].id));
      document.getElementById('hero-info-btn').addEventListener('click', () => openDetailModal(GAMES[heroIndex].id));

      appsGrid.addEventListener('click', (e) => {
        const playBtn = e.target.closest('[data-play]');
        if (playBtn) { launchGame(playBtn.dataset.play); return; }

        const infoBtn = e.target.closest('[data-info]');
        if (infoBtn) { openDetailModal(infoBtn.dataset.info); return; }

        const linkBtn = e.target.closest('[data-link]');
        if (linkBtn) {
          pendingSingleId = linkBtn.dataset.link;
          document.getElementById('file-input-single').click();
        }
      });

      document.getElementById('dt-close-btn').addEventListener('click', () => detailModal.classList.remove('open'));
      detailModal.addEventListener('click', (e) => {
        if (e.target === detailModal) detailModal.classList.remove('open');
      });

      document.getElementById('btn-back-lobby').addEventListener('click', exitToLobby);
      document.getElementById('btn-reload-game').addEventListener('click', () => {
        if (currentRunningId) launchGame(currentRunningId);
      });
      document.getElementById('btn-fullscreen').addEventListener('click', () => {
        if (!document.fullscreenElement) {
          playerShell.requestFullscreen().catch(() => showToast('전체화면이 지원되지 않는 환경입니다.'));
        } else {
          document.exitFullscreen().catch(() => {});
        }
      });

      document.getElementById('btn-import-all').addEventListener('click', () => {
        document.getElementById('file-input-multi').click();
      });

      document.getElementById('file-input-multi').addEventListener('change', async (e) => {
        const files = Array.from(e.target.files || []);
        e.target.value = '';
        if (!files.length) return;
        let linkedCount = 0;
        for (const f of files) {
          const text = await f.text();
          const detected = detectGameId(text, f.name);
          if (detected) {
            savedMap[detected] = text;
            try { await saveGameSource(detected, text); } catch (_) {}
            linkedCount++;
          }
        }
        renderCards();
        showToast(linkedCount > 0 ? `✅ ${linkedCount}개 게임이 로비에 연결되었습니다!` : '⚠️ 인식할 수 있는 게임 HTML이 없습니다.');
      });

      document.getElementById('file-input-single').addEventListener('change', async (e) => {
        const file = (e.target.files || [])[0];
        e.target.value = '';
        if (!file || !pendingSingleId) return;
        const text = await file.text();
        savedMap[pendingSingleId] = text;
        try { await saveGameSource(pendingSingleId, text); } catch (_) {}
        const g = GAMES.find(x => x.id === pendingSingleId);
        pendingSingleId = null;
        renderCards();
        showToast(`✅ ${g ? g.title : '게임'} 연결 완료!`);
      });

      // Boot
      (async function init() {
        for (const g of GAMES) {
          const cached = await loadGameSource(g.id);
          if (cached) savedMap[g.id] = cached;
        }
        renderHero();
        renderCards();
      })();
    })();
  </script>
</body>
</html>
