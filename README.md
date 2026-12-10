<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>BLOX ARCADE 3D — Multi-Game Hub</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #0d1526;
      font-family: 'Segoe UI', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
      touch-action: none;
    }

    #game-canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
      cursor: grab;
    }

    #game-canvas:active {
      cursor: grabbing;
    }

    /* --- 허브 로비 화면 --- */
    #lobby-screen {
      position: fixed;
      inset: 0;
      z-index: 40;
      background:
        radial-gradient(circle at 18% 18%, rgba(66, 153, 255, 0.28), transparent 45%),
        radial-gradient(circle at 82% 24%, rgba(255, 92, 124, 0.22), transparent 45%),
        radial-gradient(circle at 50% 88%, rgba(56, 217, 169, 0.2), transparent 50%),
        linear-gradient(160deg, #0b1220 0%, #132038 55%, #0c1424 100%);
      color: #ffffff;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 20px 22px 24px;
      overflow-y: auto;
      touch-action: pan-y;
    }

    #lobby-screen.hidden {
      display: none;
    }

    .lobby-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      max-width: 1120px;
      width: 100%;
      margin: 0 auto;
    }

    .brand-title {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 44px;
      height: 44px;
      border-radius: 13px;
      background: linear-gradient(135deg, #3898ff, #1967e8);
      display: grid;
      place-items: center;
      font-size: 22px;
      box-shadow: 0 10px 24px rgba(25, 103, 232, 0.4);
    }

    .brand-title h1 {
      font-size: 21px;
      font-weight: 900;
      letter-spacing: -0.3px;
    }

    .brand-title p {
      font-size: 12px;
      color: #9fb2cf;
      margin-top: 2px;
    }

    .lobby-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .chip-btn {
      background: rgba(255, 255, 255, 0.1);
      color: #eef5ff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      padding: 9px 14px;
      border-radius: 12px;
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      backdrop-filter: blur(8px);
    }

    .chip-btn:hover {
      background: rgba(255, 255, 255, 0.18);
    }

    .multi-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(32, 201, 151, 0.16);
      border: 1px solid rgba(56, 217, 169, 0.45);
      color: #63e6be;
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 800;
    }

    .invite-bar {
      max-width: 1120px;
      width: 100%;
      margin: 0 auto 6px;
      background: rgba(17, 27, 46, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 16px;
      padding: 12px 15px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .invite-info {
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .invite-title {
      font-size: 13px;
      font-weight: 800;
      color: #ffffff;
    }

    .invite-sub {
      font-size: 11.5px;
      color: #9fb2cf;
    }

    .invite-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .room-code-pill {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #69e2ff;
      padding: 7px 11px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.4px;
    }

    .invite-btn {
      background: linear-gradient(135deg, #20c997, #0ca678);
      color: #ffffff;
      border: none;
      padding: 8px 13px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    .invite-btn.secondary {
      background: rgba(255, 255, 255, 0.14);
      color: #eef5ff;
      border: 1px solid rgba(255, 255, 255, 0.18);
    }

    .room-join-input {
      background: rgba(10, 17, 30, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #ffffff;
      padding: 7px 10px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 700;
      width: 124px;
      text-transform: uppercase;
      user-select: text;
      -webkit-user-select: text;
    }

    #profile-modal {
      position: fixed;
      inset: 0;
      background: rgba(8, 14, 24, 0.76);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
    }

    #profile-modal.open {
      display: flex;
    }

    .studio-card {
      background: #132038;
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      width: min(94vw, 540px);
      max-height: 88vh;
      overflow-y: auto;
      border-radius: 22px;
      padding: 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.48);
    }

    .studio-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .studio-header h2 {
      font-size: 19px;
      font-weight: 900;
    }

    .studio-section {
      margin-bottom: 16px;
    }

    .studio-label {
      display: block;
      font-size: 12.5px;
      font-weight: 800;
      color: #b4c5de;
      margin-bottom: 8px;
    }

    .nick-row {
      display: flex;
      gap: 8px;
    }

    .nick-input {
      flex: 1;
      background: rgba(10, 17, 30, 0.78);
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: #ffffff;
      padding: 10px 12px;
      border-radius: 12px;
      font-size: 13.5px;
      font-weight: 700;
      user-select: text;
      -webkit-user-select: text;
    }

    .skin-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .skin-btn {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #ffffff;
      border-radius: 12px;
      padding: 9px 8px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 7px;
      justify-content: center;
    }

    .skin-btn.active {
      background: rgba(56, 152, 255, 0.28);
      border-color: #69e2ff;
    }

    .skin-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.5);
      flex-shrink: 0;
    }

    .color-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .color-box {
      background: rgba(10, 17, 30, 0.55);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 12px;
      padding: 8px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      font-weight: 700;
    }

    .color-box input[type="color"] {
      width: 30px;
      height: 24px;
      border: none;
      background: transparent;
      cursor: pointer;
    }

    .lobby-grid {
      max-width: 1120px;
      width: 100%;
      margin: 18px auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(245px, 1fr));
      gap: 14px;
    }

    .game-card {
      background: rgba(22, 34, 58, 0.78);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 20px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
      box-shadow: 0 16px 34px rgba(0, 0, 0, 0.28);
      transition: transform 0.16s ease, border-color 0.16s ease;
    }

    .game-card:hover {
      transform: translateY(-3px);
      border-color: rgba(105, 226, 255, 0.55);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .card-icon {
      width: 48px;
      height: 48px;
      border-radius: 15px;
      display: grid;
      place-items: center;
      font-size: 24px;
      background: rgba(255, 255, 255, 0.08);
    }

    .card-tag {
      font-size: 11px;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(105, 226, 255, 0.14);
      color: #69e2ff;
    }

    .game-card h2 {
      font-size: 17px;
      font-weight: 800;
      margin-bottom: 5px;
    }

    .game-card p {
      font-size: 12.5px;
      color: #b4c5de;
      line-height: 1.45;
    }

    .card-meta {
      font-size: 11.5px;
      color: #8ea4c4;
      background: rgba(10, 17, 30, 0.45);
      padding: 8px 10px;
      border-radius: 10px;
    }

    .play-card-btn {
      width: 100%;
      padding: 11px;
      border: none;
      border-radius: 13px;
      background: linear-gradient(135deg, #3898ff, #1967e8);
      color: #fff;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(25, 103, 232, 0.35);
    }

    .play-card-btn.shooter {
      background: linear-gradient(135deg, #ff5e7e, #e02d53);
      box-shadow: 0 8px 20px rgba(224, 45, 83, 0.35);
    }

    .play-card-btn.survival {
      background: linear-gradient(135deg, #ff9f1c, #e86f00);
      box-shadow: 0 8px 20px rgba(232, 111, 0, 0.35);
    }

    .play-card-btn.sim {
      background: linear-gradient(135deg, #20c997, #0ca678);
      box-shadow: 0 8px 20px rgba(12, 166, 120, 0.35);
    }

    .lobby-footer {
      max-width: 1120px;
      width: 100%;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      color: #8da2c2;
      gap: 10px;
      flex-wrap: wrap;
    }

    /* --- 인게임 HUD --- */
    .hud-top {
      position: fixed;
      top: 12px;
      left: 12px;
      right: 12px;
      display: none;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 15;
      gap: 8px;
      flex-wrap: wrap;
    }

    .hud-top.active {
      display: flex;
    }

    .stat-group {
      display: flex;
      gap: 7px;
      flex-wrap: wrap;
    }

    .pill {
      background: rgba(16, 24, 38, 0.76);
      backdrop-filter: blur(8px);
      color: #ffffff;
      padding: 8px 13px;
      border-radius: 13px;
      border: 1px solid rgba(255, 255, 255, 0.15);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
      font-size: 12.5px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .pill span.val {
      color: #69e2ff;
      font-weight: 800;
    }

    .btn-group {
      display: flex;
      gap: 7px;
      pointer-events: auto;
      flex-wrap: wrap;
    }

    button.hud-btn {
      background: rgba(255, 255, 255, 0.94);
      color: #152238;
      border: none;
      padding: 8px 12px;
      border-radius: 11px;
      font-size: 12.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.18);
    }

    button.hud-btn:active {
      transform: scale(0.96);
    }

    /* 슈터 조준점 */
    #crosshair {
      position: fixed;
      left: 50%;
      top: 50%;
      width: 24px;
      height: 24px;
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 12;
      display: none;
    }

    #crosshair.active {
      display: block;
    }

    #crosshair::before,
    #crosshair::after {
      content: '';
      position: absolute;
      background: rgba(255, 255, 255, 0.92);
      box-shadow: 0 0 6px rgba(0, 0, 0, 0.55);
    }

    #crosshair::before {
      left: 50%;
      top: 2px;
      width: 2px;
      height: 20px;
      transform: translateX(-50%);
    }

    #crosshair::after {
      top: 50%;
      left: 2px;
      height: 2px;
      width: 20px;
      transform: translateY(-50%);
    }

    /* 감도 & 그래픽 설정 패널 */
    #settings-panel {
      position: fixed;
      top: 60px;
      right: 12px;
      width: 270px;
      background: rgba(16, 24, 38, 0.92);
      backdrop-filter: blur(10px);
      color: #ffffff;
      padding: 14px 16px;
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.34);
      z-index: 35;
      display: none;
    }

    #settings-panel.open {
      display: block;
    }

    .setting-block {
      margin-bottom: 12px;
    }

    .setting-block:last-child {
      margin-bottom: 0;
    }

    .setting-label {
      display: flex;
      justify-content: space-between;
      font-size: 12.5px;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .setting-label span.accent {
      color: #69e2ff;
    }

    #sens-slider {
      width: 100%;
      accent-color: #3898ff;
      cursor: pointer;
    }

    .preset-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      margin-top: 6px;
    }

    .preset-btn {
      background: rgba(255, 255, 255, 0.12);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 8px;
      padding: 6px 4px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }

    .preset-btn.active {
      background: #2d8cff;
      border-color: #69e2ff;
    }

    /* 패드/터치 컨트롤 */
    .touch-controls {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 24px;
      padding: 0 22px;
      display: none;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
      z-index: 16;
    }

    .touch-controls.active {
      display: flex;
    }

    #joystick-zone {
      width: 132px;
      height: 132px;
      border-radius: 50%;
      background: rgba(16, 24, 38, 0.38);
      border: 2px solid rgba(255, 255, 255, 0.28);
      backdrop-filter: blur(6px);
      position: relative;
      pointer-events: auto;
      touch-action: none;
    }

    #joystick-knob {
      width: 54px;
      height: 54px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.9);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.25);
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
    }

    .action-pad {
      display: flex;
      gap: 10px;
      align-items: center;
      pointer-events: auto;
    }

    .pad-btn {
      width: 74px;
      height: 74px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.42);
      color: #ffffff;
      font-size: 13px;
      font-weight: 800;
      box-shadow: 0 10px 22px rgba(0, 0, 0, 0.28);
      cursor: pointer;
      touch-action: none;
    }

    .pad-btn:active {
      transform: scale(0.94);
    }

    #fire-btn {
      background: linear-gradient(135deg, rgba(255, 82, 118, 0.95), rgba(214, 34, 72, 0.95));
      display: none;
    }

    #fire-btn.active {
      display: inline-block;
    }

    #jump-btn {
      background: linear-gradient(135deg, rgba(56, 152, 255, 0.95), rgba(25, 103, 232, 0.95));
    }

    .hud-bottom {
      position: fixed;
      bottom: 6px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(16, 24, 38, 0.68);
      backdrop-filter: blur(8px);
      color: #eef6ff;
      padding: 5px 13px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      font-size: 11px;
      z-index: 14;
      white-space: nowrap;
      pointer-events: none;
      display: none;
    }

    .hud-bottom.active {
      display: block;
    }

    #toast {
      position: fixed;
      top: 70px;
      left: 50%;
      transform: translateX(-50%) translateY(-10px);
      background: rgba(18, 28, 46, 0.9);
      color: #fff;
      padding: 9px 18px;
      border-radius: 13px;
      font-size: 13.5px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.22s ease, transform 0.22s ease;
      z-index: 25;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.25);
    }

    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 결과/종료 모달 */
    #end-modal {
      position: fixed;
      inset: 0;
      background: rgba(8, 14, 24, 0.68);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 35;
    }

    #end-modal.active {
      display: flex;
    }

    .modal-card {
      background: #ffffff;
      color: #142034;
      width: min(92vw, 420px);
      padding: 26px 22px;
      border-radius: 22px;
      text-align: center;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.35);
    }

    .modal-card h2 {
      font-size: 24px;
      margin-bottom: 8px;
    }

    .modal-card p {
      color: #52647d;
      font-size: 13.5px;
      margin-bottom: 18px;
      line-height: 1.5;
    }

    .modal-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }

    .modal-stat-box {
      background: #f1f6fc;
      padding: 12px;
      border-radius: 14px;
    }

    .modal-stat-box .label {
      font-size: 11.5px;
      color: #687a93;
      margin-bottom: 4px;
    }

    .modal-stat-box .value {
      font-size: 17px;
      font-weight: 800;
      color: #152238;
    }

    .modal-btns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .modal-btn {
      padding: 12px;
      border: none;
      border-radius: 13px;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
    }

    .modal-btn.primary {
      background: linear-gradient(135deg, #3898ff, #1967e8);
      color: #fff;
    }

    .modal-btn.secondary {
      background: #e6eef8;
      color: #162338;
    }
    .pad-btn.layout-editing,
    #joystick-zone.layout-editing {
      outline: 2px dashed #69e2ff;
      box-shadow: 0 0 0 4px rgba(105, 226, 255, 0.25);
      cursor: move;
    }

  
    .selectable-copy-text {
      user-select: text !important;
      -webkit-user-select: text !important;
      -webkit-touch-callout: default !important;
      cursor: text;
      background: rgba(9, 15, 26, 0.85);
      border: 1px solid rgba(105, 226, 255, 0.35);
      color: #69e2ff;
      padding: 5px 9px;
      border-radius: 8px;
      font-size: 11.5px;
      font-weight: 700;
      display: inline-block;
      max-width: 100%;
      overflow-x: auto;
      white-space: nowrap;
    }

  </style>
</head>
<body>
  <canvas id="game-canvas"></canvas>

  <!-- 로비 화면 -->
  <div id="lobby-screen">
    <div class="lobby-top">
      <div class="brand-title">
        <div class="brand-badge">🎮</div>
        <div>
          <h1>BLOX ARCADE 3D</h1>
          <p>로블록스 인기 장르 기반 4종 미니게임 허브 · 패드 스와이프 & 감도 조절 지원</p>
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
      <!-- 1. 오비 파쿠르 -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">🏃</div>
            <span class="card-tag">OBBY · 5 STAGES</span>
          </div>
          <h2 style="margin-top:12px;">블록 런너 오비 (Obby)</h2>
          <p>움직이는 발판, 용암 블록, 체크포인트, 2단 점프로 5개 스테이지 결승선에 도달하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 스틱/WASD 이동 · 점프(2단) · 화면 밀기 시점</div>
          <button class="play-card-btn" data-game="obby" style="margin-top:10px;">오비 시작하기</button>
        </div>
      </div>

      <!-- 2. 아레나 슈터 -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">🔫</div>
            <span class="card-tag">FPS / ARENA</span>
          </div>
          <h2 style="margin-top:12px;">블록스 아레나 슈터 (Arsenal/PF 스타일)</h2>
          <p>엄폐물 사이를 누비며 다가오는 타겟 봇들을 처치하고 콤보 점수와 웨이브를 돌파하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 화면 밀기 조준 · 발사 버튼/클릭 사격 · 스틱 이동</div>
          <button class="play-card-btn shooter" data-game="shooter" style="margin-top:10px;">슈터 시작하기</button>
        </div>
      </div>

      <!-- 3. 레드 라이트 / 서바이벌 -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">🚦</div>
            <span class="card-tag">SURVIVAL</span>
          </div>
          <h2 style="margin-top:12px;">신호등 서바이벌 (Red Light, Green Light)</h2>
          <p>초록불에 앞으로 질주하고, 빨간불이 켜지면 즉시 멈춰서 결승선까지 살아남으세요!</p>
        </div>
        <div>
          <div class="card-meta">조작: 초록불에 스틱/WASD 전진 · 빨간불엔 완전 정지</div>
          <button class="play-card-btn survival" data-game="survival" style="margin-top:10px;">서바이벌 시작하기</button>
        </div>
      </div>

      <!-- 4. 코인 러시 시뮬레이터 -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">💎</div>
            <span class="card-tag">SIMULATOR · 3 ZONES</span>
          </div>
          <h2 style="margin-top:12px;">젬 & 코인 시뮬레이터 (3단계 구역)</h2>
          <p>초원·크리스탈·골드 3개 구역을 이동하며 젬을 모으고 자석 오라 범위와 이동속도를 업그레이드하세요.</p>
        </div>
        <div>
          <div class="card-meta">조작: 스틱/WASD 이동 · 점프 버튼 자석 업그레이드</div>
          <button class="play-card-btn sim" data-game="simulator" style="margin-top:10px;">시뮬레이터 시작하기</button>
        </div>
      </div>

      <!-- 5. 1대1 총게임 (발로란트 스타일 무기 & 갑옷 · 5점 내기) -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">⚔️</div>
            <span class="card-tag">1V1 DUEL · 5 PTS</span>
          </div>
          <h2 style="margin-top:12px;">1대1 총게임 듀얼 (5점 내기)</h2>
          <p>밴달/오퍼레이터/스펙터/셰리프 4종 무기와 경갑·중갑을 선택하고 엄폐물 맵에서 먼저 5점을 내세요!</p>
        </div>
        <div>
          <div class="card-meta">무기/갑옷 전환 키: [1~4] 총기 · [G] 갑옷 · [발사] 사격</div>
          <button class="play-card-btn shooter" data-game="duel1v1" style="margin-top:10px;">1대1 총게임 시작하기</button>
        </div>
      </div>

      <!-- 6. 블록 레이싱 타임어택 (3 스테이지 고퀄리티 트랙) -->
      <div class="game-card">
        <div>
          <div class="card-top">
            <div class="card-icon">🏎️</div>
            <span class="card-tag">RACING · 3 STAGES</span>
          </div>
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

  <!-- 인게임 상단 HUD -->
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

  <!-- 감도 & 성능 최적화 설정 패널 -->
  <div id="settings-panel" style="width:300px;">
    <div class="setting-block">
      <div class="setting-label">
        <span>↔️ 양옆(좌우) 시점 감도</span>
        <span class="accent" id="yaw-sens-label">1.0x</span>
      </div>
      <input type="range" id="yaw-sens-slider" min="0.2" max="2.5" step="0.1" value="1.0" style="width:100%;accent-color:#3898ff;cursor:pointer;" />
      <div class="preset-row">
        <button class="preset-btn" id="invert-x-btn">좌우 반전: OFF</button>
        <button class="preset-btn yaw-preset" data-val="0.7">0.7x</button>
        <button class="preset-btn yaw-preset" data-val="1.6">1.6x</button>
      </div>
    </div>

    <div class="setting-block">
      <div class="setting-label">
        <span>↕️ 위아래(상하) 시점 감도</span>
        <span class="accent" id="pitch-sens-label">1.0x</span>
      </div>
      <input type="range" id="pitch-sens-slider" min="0.2" max="2.5" step="0.1" value="1.0" style="width:100%;accent-color:#3898ff;cursor:pointer;" />
      <div class="preset-row">
        <button class="preset-btn" id="invert-y-btn">상하 반전: OFF</button>
        <button class="preset-btn pitch-preset" data-val="0.7">0.7x</button>
        <button class="preset-btn pitch-preset" data-val="1.6">1.6x</button>
      </div>
    </div>

    <div class="setting-block">
      <div class="setting-label">
        <span>⚡ 프레임 최적화(해상도 스케일)</span>
        <span class="accent" id="perf-label">자동</span>
      </div>
      <div class="preset-row">
        <button class="preset-btn perf-preset active" data-mode="auto">자동</button>
        <button class="preset-btn perf-preset" data-mode="high">고화질</button>
        <button class="preset-btn perf-preset" data-mode="eco">저사양(빠름)</button>
      </div>
    </div>
  </div>

  <div id="crosshair"></div>
  <div id="toast">알림</div>

  <!-- 패드/터치 조이스틱 & 액션 버튼 -->
  <div class="touch-controls" id="touch-controls">
    <div id="joystick-zone">
      <div id="joystick-knob"></div>
    </div>
    <div class="action-pad">
      <button class="pad-btn" id="fire-btn">발사<br />🔫</button>
      <button class="pad-btn" id="jump-btn">점프<br />2단</button>
    </div>
  </div>

  <div class="hud-bottom" id="hud-guide"></div>

  <!-- 게임 종료/클리어 모달 -->
  <div id="end-modal">
    <div class="modal-card">
      <h2 id="end-title">게임 종료</h2>
      <p id="end-desc">결과를 확인해 보세요.</p>
      <div class="modal-stats">
        <div class="modal-stat-box">
          <div class="label" id="stat1-label">기록</div>
          <div class="value" id="stat1-val">0</div>
        </div>
        <div class="modal-stat-box">
          <div class="label" id="stat2-label">점수</div>
          <div class="value" id="stat2-val">0</div>
        </div>
      </div>
      <div class="modal-btns">
        <button class="modal-btn secondary" id="modal-lobby-btn">로비로</button>
        <button class="modal-btn primary" id="modal-retry-btn">다시 하기</button>
      </div>
    </div>
  </div>

  <!-- 내 아이디 & 캐릭터 외형/스킨 스튜디오 모달 -->
  <div id="profile-modal">
    <div class="studio-card">
      <div class="studio-header">
        <h2>🧑 내 아이디 & 캐릭터 스킨</h2>
        <button class="chip-btn" id="close-profile-btn">✕ 닫기</button>
      </div>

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
          <label class="color-box">
            <span>머리</span>
            <input type="color" id="custom-head-color" value="#ffd43b" />
          </label>
          <label class="color-box">
            <span>상의</span>
            <input type="color" id="custom-body-color" value="#2b7de9" />
          </label>
          <label class="color-box">
            <span>하의</span>
            <input type="color" id="custom-pants-color" value="#47b357" />
          </label>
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
      if (b && b.textContent.indexOf('로딩중') !== -1) {
        b.textContent = '방 코드: BLX-READY';
      }
      var s = document.getElementById('invite-status-text');
      if (s) {
        s.textContent = '⚠️ 일부 스크립트 로딩 오류(' + msg + ')가 감지되어 기본 버튼 모드로 전환했습니다.';
      }
    });

    document.addEventListener('DOMContentLoaded', function() {
      // 1.5초 후에도 모듈 스크립트가 실행되지 않은 환경(예: 일부 오프라인/차단 브라우저)을 위한 안전 버튼 바인딩
      setTimeout(function() {
        if (window.__hubBooted) return;
        var codeEl = document.getElementById('room-code-display');
        var curRoom = 'BLX-READY';
        if (codeEl) {
          var m = codeEl.textContent.match(/BLX-[A-Z0-9_-]+/i);
          if (m) curRoom = m[0].toUpperCase();
          else {
            curRoom = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase();
            codeEl.textContent = '방 코드: ' + curRoom;
          }
        }
        var linkEl = document.getElementById('drag-invite-link-text');
        if (linkEl) {
          var base = window.location.href.split('#')[0].split('?')[0];
          linkEl.textContent = base + '?room=' + curRoom + '#room=' + curRoom;
        }
        var profBtn = document.getElementById('lobby-profile-btn');
        var profModal = document.getElementById('profile-modal');
        var closeProf = document.getElementById('close-profile-btn');
        if (profBtn && profModal) {
          profBtn.onclick = function() {
            var ni = document.getElementById('player-nick-input');
            if (ni && !ni.value) ni.value = localStorage.getItem('blox_hub_nick') || '플레이어';
            profModal.classList.add('open');
          };
        }
        if (closeProf && profModal) {
          closeProf.onclick = function() { profModal.classList.remove('open'); };
        }
        var saveNickBtn = document.getElementById('save-nick-btn');
        if (saveNickBtn) {
          saveNickBtn.onclick = function() {
            var ni = document.getElementById('player-nick-input');
            if (ni && ni.value.trim()) {
              localStorage.setItem('blox_hub_nick', ni.value.trim().slice(0, 14));
              alert('닉네임이 저장되었습니다: ' + ni.value.trim().slice(0, 14));
            }
          };
        }
        var setBtn = document.getElementById('lobby-settings-btn');
        var setPanel = document.getElementById('settings-panel');
        if (setBtn && setPanel) {
          setBtn.onclick = function(e) {
            e.stopPropagation();
            setPanel.classList.toggle('open');
          };
        }
        var playBtns = document.querySelectorAll('.play-card-btn');
        playBtns.forEach(function(btn) {
          btn.onclick = function() {
            var sub = document.getElementById('invite-status-text');
            if (sub) {
              sub.textContent = '⚠️ Three.js 모듈(jsdelivr) 응답이 지연되거나 차단되었습니다. 새로고침(↻)을 누르거나 광고/스크립트 차단기 예외를 확인해 주세요.';
            }
            alert('Three.js 모듈(jsdelivr)을 불러오지 못해 3D 화면이 시작되지 않았습니다.\n새로고침(↻)을 눌러 다시 시도해 주세요.');
          };
        });
      }, 1800);
    });
  </script>

  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js"
      }
    }
  </script>

    <script>
    (function() {
      var testLink = document.createElement('link');
      testLink.rel = 'modulepreload';
      testLink.href = 'https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js';
      document.head.appendChild(testLink);
    })();
  </script>
  <script type="module">
    import * as THREE from 'three';

    // --- 공용 Three.js 씬 및 렌더러 (재사용으로 메모리/렉 방지) ---
    const canvas = document.getElementById('game-canvas');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#7cc7ff');
    scene.fog = new THREE.FogExp2('#7cc7ff', 0.006);

    const camera = new THREE.PerspectiveCamera(64, window.innerWidth / window.innerHeight, 0.1, 320);

    const renderer = new THREE.WebGLRenderer({
      canvas,
      antialias: true,
      powerPreference: 'high-performance'
    });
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

    // --- 공유 지오메트리/머티리얼 캐시 (드로우콜 & GC 부하 감소) ---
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

    // --- 로블록스 스타일 캐릭터 빌더 (스킨 악세서리 포함) ---
    function createCharacterMesh(bodyColor = '#2b7de9', pantsColor = '#47b357', headColor = '#ffd43b', skinStyle = 'none') {
      const root = new THREE.Group();
      const torsoMat = new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.45 });
      const pantsMat = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.5 });
      const headMat = new THREE.MeshStandardMaterial({ color: headColor, roughness: 0.35 });
      const faceMat = new THREE.MeshStandardMaterial({ color: '#171e29', roughness: 0.2 });

      const torso = new THREE.Mesh(sharedGeo.box, torsoMat);
      torso.scale.set(1.1, 1.2, 0.6);
      torso.position.y = 1.65;
      torso.castShadow = true;
      root.add(torso);

      const head = new THREE.Mesh(sharedGeo.box, headMat);
      head.scale.set(0.95, 0.95, 0.95);
      head.position.y = 2.75;
      head.castShadow = true;
      root.add(head);

      const eyeL = new THREE.Mesh(sharedGeo.box, faceMat);
      eyeL.scale.set(0.12, 0.18, 0.06);
      eyeL.position.set(-0.2, 2.82, 0.48);
      const eyeR = new THREE.Mesh(sharedGeo.box, faceMat);
      eyeR.scale.set(0.12, 0.18, 0.06);
      eyeR.position.set(0.2, 2.82, 0.48);
      const mouth = new THREE.Mesh(sharedGeo.box, faceMat);
      mouth.scale.set(0.44, 0.09, 0.06);
      mouth.position.set(0, 2.56, 0.48);
      root.add(eyeL, eyeR, mouth);

      const armLPivot = new THREE.Group();
      armLPivot.position.set(-0.82, 2.15, 0);
      const armL = new THREE.Mesh(sharedGeo.box, torsoMat);
      armL.scale.set(0.48, 1.15, 0.52);
      armL.position.y = -0.48;
      armL.castShadow = true;
      armLPivot.add(armL);

      const armRPivot = new THREE.Group();
      armRPivot.position.set(0.82, 2.15, 0);
      const armR = new THREE.Mesh(sharedGeo.box, torsoMat);
      armR.scale.set(0.48, 1.15, 0.52);
      armR.position.y = -0.48;
      armR.castShadow = true;
      armRPivot.add(armR);

      const legLPivot = new THREE.Group();
      legLPivot.position.set(-0.28, 1.05, 0);
      const legL = new THREE.Mesh(sharedGeo.box, pantsMat);
      legL.scale.set(0.5, 1.05, 0.56);
      legL.position.y = -0.52;
      legL.castShadow = true;
      legLPivot.add(legL);

      const legRPivot = new THREE.Group();
      legRPivot.position.set(0.28, 1.05, 0);
      const legR = new THREE.Mesh(sharedGeo.box, pantsMat);
      legR.scale.set(0.5, 1.05, 0.56);
      legR.position.y = -0.52;
      legR.castShadow = true;
      legRPivot.add(legR);

      if (skinStyle === 'visor') {
        const visorMat = new THREE.MeshStandardMaterial({ color: '#22b8cf', emissive: '#1098ad', emissiveIntensity: 0.4, roughness: 0.2 });
        const visor = new THREE.Mesh(sharedGeo.box, visorMat);
        visor.scale.set(0.98, 0.24, 0.16);
        visor.position.set(0, 2.82, 0.46);
        root.add(visor);
      } else if (skinStyle === 'crown') {
        const crownMat = new THREE.MeshStandardMaterial({ color: '#ffd43b', emissive: '#fab005', emissiveIntensity: 0.3, roughness: 0.25 });
        const crown = new THREE.Mesh(sharedGeo.box, crownMat);
        crown.scale.set(0.76, 0.28, 0.76);
        crown.position.set(0, 3.36, 0);
        root.add(crown);
      } else if (skinStyle === 'cape') {
        const capeMat = new THREE.MeshStandardMaterial({ color: '#ff6b6b', roughness: 0.55 });
        const cape = new THREE.Mesh(sharedGeo.box, capeMat);
        cape.scale.set(0.96, 1.15, 0.12);
        cape.position.set(0, 1.65, -0.36);
        root.add(cape);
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
        charRig.legLPivot.rotation.x = swing;
        charRig.legRPivot.rotation.x = -swing;
        charRig.armLPivot.rotation.x = -swing * 0.75;
        charRig.armRPivot.rotation.x = swing * 0.75;
      } else {
        charRig.legLPivot.rotation.x = THREE.MathUtils.lerp(charRig.legLPivot.rotation.x, 0, 12 * dt);
        charRig.legRPivot.rotation.x = THREE.MathUtils.lerp(charRig.legRPivot.rotation.x, 0, 12 * dt);
        charRig.armLPivot.rotation.x = THREE.MathUtils.lerp(charRig.armLPivot.rotation.x, 0, 12 * dt);
        charRig.armRPivot.rotation.x = THREE.MathUtils.lerp(charRig.armRPivot.rotation.x, 0, 12 * dt);
      }
    }

    // --- UI 엘리먼트 참조 ---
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
    const sensSlider = document.getElementById('sens-slider');
    const sensLabel = document.getElementById('sens-label');
    const perfLabel = document.getElementById('perf-label');

    // --- 감도(양옆/위아래/반전) 및 성능 설정 ---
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

      if (perfMode === 'eco') {
        renderer.setPixelRatio(1);
        renderer.shadowMap.enabled = false;
      } else if (perfMode === 'high') {
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.shadowMap.enabled = true;
      } else {
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
        renderer.shadowMap.enabled = true;
      }
      renderer.shadowMap.needsUpdate = true;

      document.querySelectorAll('.perf-preset').forEach(b => {
        b.classList.toggle('active', b.dataset.mode === perfMode);
      });
    }

    applyYawSensitivity(yawSensitivity);
    applyPitchSensitivity(pitchSensitivity);
    applyInvertButtons();
    applyPerformanceMode(perfMode);

    let toastTimer = null;
    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove('show'), 1600);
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

    // --- 공용 입력 상태 (조이스틱 + 키보드 + 화면 밀기 카메라 + 1인칭/3인칭 + 온라인 멀티) ---
    let activeGame = null;
    let isGameEnded = false;
    let isFirstPerson = false;

    const camViewBtn = document.getElementById('cam-view-btn');
    function updateCamViewButton() {
      if (!camViewBtn) return;
      camViewBtn.textContent = isFirstPerson ? '👁️ 1인칭' : '👁️ 3인칭';
    }
    function toggleCameraPerspective() {
      isFirstPerson = !isFirstPerson;
      updateCamViewButton();
      if (activeGame === 'obby' && obby.char) {
        obby.char.root.visible = !isFirstPerson;
      } else if (activeGame === 'survival' && survival.char) {
        survival.char.root.visible = !isFirstPerson;
      } else if (activeGame === 'simulator' && sim.char) {
        sim.char.root.visible = !isFirstPerson;
      }
      showToast(isFirstPerson ? '👁️ 1인칭 시점으로 전환했습니다' : '👁️ 3인칭 시점으로 전환했습니다');
    }
    camViewBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      toggleCameraPerspective();
    });

    // 플레이어 프로필(아이디 & 캐릭터 스킨/색상) 상태
    const peerId = 'P-' + Math.random().toString(36).substring(2, 6).toUpperCase();
    let playerProfile = {
      nick: localStorage.getItem('blox_hub_nick') || ('플레이어_' + peerId.slice(-4)),
      skinId: localStorage.getItem('blox_hub_skin_id') || 'classic',
      head: localStorage.getItem('blox_hub_head') || '#ffd43b',
      body: localStorage.getItem('blox_hub_body') || '#2b7de9',
      pants: localStorage.getItem('blox_hub_pants') || '#47b357',
      style: localStorage.getItem('blox_hub_style') || 'none'
    };

    function getMyCharColors() {
      return {
        body: playerProfile.body,
        pants: playerProfile.pants,
        head: playerProfile.head,
        style: playerProfile.style
      };
    }

    function rebuildLocalCharacters() {
      const c = getMyCharColors();
      if (activeGame === 'obby' && obby.char) {
        const prevPos = obby.char.root.position.clone();
        const prevYaw = obby.char.root.rotation.y;
        modeGroup.remove(obby.char.root);
        obby.char = createCharacterMesh(c.body, c.pants, c.head, c.style);
        obby.char.root.position.copy(prevPos);
        obby.char.root.rotation.y = prevYaw;
        obby.char.root.visible = !isFirstPerson;
        modeGroup.add(obby.char.root);
      } else if (activeGame === 'survival' && survival.char) {
        const prevPos = survival.char.root.position.clone();
        const prevYaw = survival.char.root.rotation.y;
        modeGroup.remove(survival.char.root);
        survival.char = createCharacterMesh(c.body, c.pants, c.head, c.style);
        survival.char.root.position.copy(prevPos);
        survival.char.root.rotation.y = prevYaw;
        survival.char.root.visible = !isFirstPerson;
        modeGroup.add(survival.char.root);
      } else if (activeGame === 'simulator' && sim.char) {
        const prevPos = sim.char.root.position.clone();
        const prevYaw = sim.char.root.rotation.y;
        modeGroup.remove(sim.char.root);
        sim.char = createCharacterMesh(c.body, c.pants, c.head, c.style);
        sim.char.root.position.copy(prevPos);
        sim.char.root.rotation.y = prevYaw;
        sim.char.root.visible = !isFirstPerson;
        modeGroup.add(sim.char.root);
      }
    }

    // 온라인 멀티플레이 (같은 기기 탭/창 BroadcastChannel + 같은 방 코드 공유/초대)
    function getOrCreateRoomCode() {
      const searchParams = new URLSearchParams(window.location.search || '');
      const qRoom = searchParams.get('room');
      if (qRoom && /^[A-Za-z0-9_-]{3,16}$/.test(qRoom)) {
        return qRoom.toUpperCase();
      }
      const hash = window.location.hash || '';
      const match = hash.match(/room=([A-Za-z0-9_-]{3,16})/);
      if (match && match[1]) return match[1].toUpperCase();
      const generated = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase();
      try { history.replaceState(null, '', '?room=' + generated + '#room=' + generated); } catch (_) {}
      return generated;
    }

    let roomCode = getOrCreateRoomCode();
    let netChannel = null;
    const remotePlayers = new Map(); // peerId -> { rig, nameTag, nick, appearanceKey, pos, yaw, mode, lastSeen, speed, grounded }

    function makeNameSprite(labelText) {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 64;
      const g = c.getContext('2d');
      g.fillStyle = 'rgba(15, 23, 42, 0.78)';
      g.beginPath();
      g.roundRect(12, 10, 232, 44, 14);
      g.fill();
      g.strokeStyle = 'rgba(105, 226, 255, 0.65)';
      g.lineWidth = 3;
      g.stroke();
      g.fillStyle = '#ffffff';
      g.font = 'bold 22px sans-serif';
      g.textAlign = 'center';
      g.textBaseline = 'middle';
      g.fillText(labelText, 128, 33);

      const tex = new THREE.CanvasTexture(c);
      const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false });
      const sprite = new THREE.Sprite(mat);
      sprite.scale.set(2.8, 0.7, 1);
      sprite.position.set(0, 3.65, 0);
      return sprite;
    }

    function ensureRemoteRig(id, nick, appearance = {}) {
      const body = appearance.body || '#ff922b';
      const pants = appearance.pants || '#20c997';
      const head = appearance.head || '#ffe066';
      const style = appearance.style || 'none';
      const appKey = `${nick || id}|${body}|${pants}|${head}|${style}`;

      let entry = remotePlayers.get(id);
      if (!entry) {
        const rig = createCharacterMesh(body, pants, head, style);
        const tag = makeNameSprite(nick || id);
        rig.root.add(tag);
        if (activeGame) modeGroup.add(rig.root);
        entry = {
          rig,
          tag,
          nick: nick || id,
          appKey,
          pos: new THREE.Vector3(0, 0, 0),
          yaw: 0,
          mode: activeGame || 'obby',
          lastSeen: performance.now(),
          speed: 0,
          grounded: true
        };
        remotePlayers.set(id, entry);
      } else {
        if (entry.appKey !== appKey) {
          const prevPos = entry.rig.root.position.clone();
          const prevYaw = entry.rig.root.rotation.y;
          if (entry.rig.root.parent) entry.rig.root.parent.remove(entry.rig.root);
          const rig = createCharacterMesh(body, pants, head, style);
          const tag = makeNameSprite(nick || id);
          rig.root.add(tag);
          rig.root.position.copy(prevPos);
          rig.root.rotation.y = prevYaw;
          if (activeGame) modeGroup.add(rig.root);
          entry.rig = rig;
          entry.tag = tag;
          entry.nick = nick || id;
          entry.appKey = appKey;
        } else if (!entry.rig.root.parent && activeGame) {
          modeGroup.add(entry.rig.root);
        }
      }
      entry.lastSeen = performance.now();
      return entry;
    }

    function clearRemoteRigsFromModeGroup() {
      for (const entry of remotePlayers.values()) {
        if (entry.rig.root.parent === modeGroup) {
          modeGroup.remove(entry.rig.root);
        }
      }
    }

    function refreshRoomUI() {
      const codeEl = document.getElementById('room-code-display');
      const badgeEl = document.getElementById('lobby-player-badge');
      const statusEl = document.getElementById('invite-status-text');
      const now = performance.now();
      let activeCount = 1;
      for (const [id, p] of remotePlayers.entries()) {
        if (now - p.lastSeen > 5000) {
          if (p.rig.root.parent) p.rig.root.parent.remove(p.rig.root);
          remotePlayers.delete(id);
        } else if (p.mode === (activeGame || p.mode)) {
          activeCount++;
        }
      }
      if (codeEl) codeEl.textContent = `방 코드: ${roomCode}`;
      if (badgeEl) badgeEl.textContent = `👥 접속 인원: ${activeCount}명`;
      if (statusEl) {
        statusEl.textContent = activeCount > 1
          ? `현재 ${activeCount}명이 ${roomCode} 방에서 함께 접속 중입니다!`
          : `초대 링크를 친구에게 보내면 같은 방(${roomCode})에서 실시간 위치를 공유하며 함께 플레이할 수 있어요.`;
      }
    }

    let sbSocket = null;
    let sbJoined = false;
    let sbHeartbeatTimer = null;

    function normalizeSupabaseUrl(raw) {
      let u = String(raw || '').trim();
      if (!u) return '';
      if (/^[a-z0-9-]{12,40}$/i.test(u)) {
        u = 'https://' + u + '.supabase.co';
      } else if (!/^https?:\/\//i.test(u)) {
        u = 'https://' + u;
      }
      return u.replace(/^http:\/\//i, 'https://').replace(/\/+$/, '');
    }

    function sendRealtimePayload(payload) {
      if (netChannel) {
        try { netChannel.postMessage(payload); } catch (_) {}
      }
      if (sbSocket && sbSocket.readyState === WebSocket.OPEN && sbJoined) {
        try {
          sbSocket.send(JSON.stringify({
            topic: 'realtime:room-' + roomCode,
            event: 'broadcast',
            payload: {
              type: 'player_sync',
              event: payload.type,
              payload: payload
            },
            ref: String(Date.now())
          }));
        } catch (_) {}
      }
    }

    function handleIncomingPeerPayload(msg) {
      if (!msg || msg.peerId === peerId || msg.roomCode !== roomCode) return;
      if (msg.type === 'state') {
        const entry = ensureRemoteRig(msg.peerId, msg.nick, msg.appearance);
        const prevX = entry.pos.x;
        const prevZ = entry.pos.z;
        entry.pos.set(msg.x, msg.y, msg.z);
        entry.yaw = msg.yaw;
        entry.mode = msg.mode;
        entry.grounded = msg.grounded !== false;
        entry.speed = Math.hypot(entry.pos.x - prevX, entry.pos.z - prevZ) * 18;
        refreshRoomUI();
      } else if (msg.type === 'bye') {
        const existing = remotePlayers.get(msg.peerId);
        if (existing && existing.rig.root.parent) existing.rig.root.parent.remove(existing.rig.root);
        remotePlayers.delete(msg.peerId);
        refreshRoomUI();
      }
    }

    function connectSupabaseRoom(isUserClick = false) {
      if (sbHeartbeatTimer) {
        clearInterval(sbHeartbeatTimer);
        sbHeartbeatTimer = null;
      }
      if (sbSocket) {
        try { sbSocket.close(); } catch (_) {}
        sbSocket = null;
      }
      sbJoined = false;

      const urlEl = document.getElementById('supabase-url-input');
      const keyEl = document.getElementById('supabase-key-input');
      const statusBadge = document.getElementById('supabase-sync-status');

      const cleanUrl = normalizeSupabaseUrl(urlEl ? urlEl.value : '');
      const cleanKey = (keyEl ? keyEl.value : '').trim();

      if (!cleanUrl || !cleanKey) {
        if (statusBadge) statusBadge.textContent = '동기화: 같은 기기 탭';
        if (isUserClick) showToast('⚠️ Supabase URL과 Key를 입력해 주세요');
        return;
      }

      const wsBase = cleanUrl.replace(/^https:\/\//, 'wss://') + '/realtime/v1/websocket?apikey=' + encodeURIComponent(cleanKey) + '&vsn=1.0.0';
      if (statusBadge) statusBadge.textContent = '동기화: 서버 연결중...';

      try {
        let hbCount = 1;
        sbSocket = new WebSocket(wsBase);
        sbSocket.onopen = () => {
          sbJoined = true;
          sbSocket.send(JSON.stringify({
            topic: 'realtime:room-' + roomCode,
            event: 'phx_join',
            payload: { config: { broadcast: { self: false, ack: false } } },
            ref: 'join-' + roomCode
          }));
          sbHeartbeatTimer = setInterval(() => {
            if (sbSocket && sbSocket.readyState === WebSocket.OPEN) {
              sbSocket.send(JSON.stringify({
                topic: 'phoenix',
                event: 'heartbeat',
                payload: {},
                ref: 'hb-' + (hbCount++)
              }));
            }
          }, 25000);
          if (statusBadge) {
            statusBadge.textContent = '동기화: 🌐 원격 실시간 ON';
            statusBadge.style.color = '#63e6be';
          }
          broadcastPlayerState();
          if (isUserClick) showToast('🌐 실시간 서버에 연결되었습니다!');
        };
        sbSocket.onmessage = (ev) => {
          try {
            const data = JSON.parse(ev.data);
            if (data && data.event === 'broadcast' && data.payload) {
              handleIncomingPeerPayload(data.payload.payload || data.payload);
            }
          } catch (_) {}
        };
        sbSocket.onclose = () => {
          sbJoined = false;
          if (statusBadge) {
            statusBadge.textContent = '동기화: 같은 기기 탭';
            statusBadge.style.color = '#69e2ff';
          }
        };
        sbSocket.onerror = () => {
          sbJoined = false;
          if (statusBadge) {
            statusBadge.textContent = '동기화: 연결 실패(로컬만)';
            statusBadge.style.color = '#69e2ff';
          }
          if (isUserClick) showToast('⚠️ 실시간 서버 연결에 실패했습니다');
        };
      } catch (_) {
        sbJoined = false;
        if (statusBadge) {
          statusBadge.textContent = '동기화: 같은 기기 탭';
          statusBadge.style.color = '#69e2ff';
        }
      }
    }

    function connectRoomChannel() {
      if (netChannel) {
        try { netChannel.close(); } catch (_) {}
      }
      remotePlayers.clear();
      if ('BroadcastChannel' in window) {
        netChannel = new BroadcastChannel('blox_arcade_room_' + roomCode);
        netChannel.onmessage = (ev) => {
          handleIncomingPeerPayload(ev.data);
        };
      }
      connectSupabaseRoom(false);
      refreshRoomUI();
    }

    function getCurrentPlayerPose() {
      if (activeGame === 'obby') return { pos: obby.pos, yaw: obby.yaw, grounded: obby.grounded };
      if (activeGame === 'shooter') return { pos: new THREE.Vector3(shooter.pos.x, shooter.pos.y - 2.2, shooter.pos.z), yaw: camYaw, grounded: shooter.grounded };
      if (activeGame === 'survival') return { pos: survival.pos, yaw: survival.yaw, grounded: true };
      if (activeGame === 'simulator') return { pos: sim.pos, yaw: sim.yaw, grounded: true };
      return { pos: new THREE.Vector3(0, 0, 0), yaw: 0, grounded: true };
    }

    function broadcastPlayerState() {
      const pose = getCurrentPlayerPose();
      sendRealtimePayload({
        type: 'state',
        roomCode,
        peerId,
        nick: playerProfile.nick,
        appearance: getMyCharColors(),
        mode: activeGame || 'lobby',
        x: pose.pos.x,
        y: pose.pos.y,
        z: pose.pos.z,
        yaw: pose.yaw,
        grounded: pose.grounded
      });
    }

    function updateRemotePlayers(dt, elapsed) {
      if (!activeGame) return;
      const now = performance.now();
      for (const [id, entry] of remotePlayers.entries()) {
        if (now - entry.lastSeen > 5000) {
          if (entry.rig.root.parent) entry.rig.root.parent.remove(entry.rig.root);
          remotePlayers.delete(id);
          continue;
        }
        const sameMode = entry.mode === activeGame;
        entry.rig.root.visible = sameMode;
        if (!sameMode) continue;
        if (!entry.rig.root.parent) modeGroup.add(entry.rig.root);
        entry.rig.root.position.lerp(entry.pos, Math.min(1, 14 * dt));
        entry.rig.root.rotation.y = entry.yaw;
        animateCharacterLimbs(entry.rig, entry.grounded, entry.speed, elapsed, dt);
        entry.speed = THREE.MathUtils.lerp(entry.speed, 0, Math.min(1, 8 * dt));
      }
    }

    function applyCameraPerspective(targetVec, thirdPersonDist, firstPersonEyeY) {
      if (isFirstPerson) {
        const eyePos = new THREE.Vector3(targetVec.x, firstPersonEyeY, targetVec.z);
        camera.position.copy(eyePos);
        const lookDir = new THREE.Vector3(
          -Math.sin(camYaw) * Math.cos(camPitch),
          Math.sin(camPitch),
          -Math.cos(camYaw) * Math.cos(camPitch)
        );
        camera.lookAt(eyePos.clone().add(lookDir));
      } else {
        const hDist = Math.cos(camPitch) * thirdPersonDist;
        const vDist = Math.sin(camPitch) * thirdPersonDist;
        camera.position.lerp(
          new THREE.Vector3(
            targetVec.x + Math.sin(camYaw) * hDist,
            targetVec.y + vDist,
            targetVec.z + Math.cos(camYaw) * hDist
          ),
          0.22
        );
        camera.lookAt(targetVec);
      }
    }

    function joinSpecificRoom(codeInput) {
      const clean = String(codeInput || '').trim().toUpperCase().replace(/[^A-Z0-9_-]/g, '');
      if (clean.length < 3) {
        showToast('⚠️ 3자 이상의 방 코드를 입력해 주세요');
        return;
      }
      if (netChannel) {
        try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {}
      }
      roomCode = clean.slice(0, 16);
      try { history.replaceState(null, '', `?room=${roomCode}#room=${roomCode}`); } catch (_) {}
      connectRoomChannel();
      broadcastPlayerState();
      showToast(`🚪 ${roomCode} 방에 입장했습니다`);
    }

    // Supabase URL & Key 저장 및 실시간 연결 상태 갱신
    const sbUrlInput = document.getElementById('supabase-url-input');
    const sbKeyInput = document.getElementById('supabase-key-input');
    const sbSyncStatus = document.getElementById('supabase-sync-status');
    const connectSbBtn = document.getElementById('connect-supabase-btn');

    const DEFAULT_SB_URL = 'https://udxrdaczdvippxxzjwlo.supabase.co';
    const DEFAULT_SB_KEY = 'sb_publishable_yzzYqPH_0lEF507aJRdIFA_5EL9hdvA';

    if (sbUrlInput && sbKeyInput) {
      sbUrlInput.value = localStorage.getItem('blox_sb_url') || DEFAULT_SB_URL;
      sbKeyInput.value = localStorage.getItem('blox_sb_key') || DEFAULT_SB_KEY;
      if (sbUrlInput.value.trim() && sbKeyInput.value.trim() && sbSyncStatus) {
        sbSyncStatus.textContent = '동기화: Supabase 설정됨';
      }
    }

    function showManualCopyModal(textToCopy, label) {
      let modal = document.getElementById('manual-copy-modal');
      if (!modal) {
        modal = document.createElement('div');
        modal.id = 'manual-copy-modal';
        modal.style.cssText = 'position:fixed;inset:0;background:rgba(8,14,24,0.78);backdrop-filter:blur(6px);display:flex;align-items:center;justify-content:center;z-index:80;padding:16px;';
        modal.innerHTML = `
          <div style="background:#132038;color:#fff;border:1px solid rgba(255,255,255,0.2);border-radius:18px;padding:20px;width:min(92vw,440px);box-shadow:0 20px 50px rgba(0,0,0,0.45);">
            <div style="font-size:15px;font-weight:900;margin-bottom:8px;" id="manual-copy-title">📋 값 복사하기</div>
            <div style="font-size:12px;color:#b4c5de;margin-bottom:10px;">브라우저 보안 정책으로 자동 복사가 막힌 경우 아래 칸을 길게 눌러 복사해 주세요.</div>
            <input id="manual-copy-input" type="text" readonly style="width:100%;background:#0b1220;color:#69e2ff;border:1px solid rgba(105,226,255,0.5);border-radius:10px;padding:10px 12px;font-size:13px;font-weight:700;user-select:text;-webkit-user-select:text;margin-bottom:12px;" />
            <div style="display:flex;gap:8px;justify-content:flex-end;">
              <button type="button" id="manual-copy-select-btn" class="invite-btn secondary">전체 선택</button>
              <button type="button" id="manual-copy-close-btn" class="invite-btn">닫기</button>
            </div>
          </div>
        `;
        document.body.appendChild(modal);
        document.getElementById('manual-copy-select-btn').addEventListener('click', () => {
          const inp = document.getElementById('manual-copy-input');
          inp.focus();
          inp.select();
          inp.setSelectionRange(0, inp.value.length);
          try { document.execCommand('copy'); showToast('📋 선택 및 복사 시도 완료'); } catch (_) {}
        });
        document.getElementById('manual-copy-close-btn').addEventListener('click', () => {
          modal.style.display = 'none';
        });
      }
      document.getElementById('manual-copy-title').textContent = `📋 ${label} 복사하기`;
      const inp = document.getElementById('manual-copy-input');
      inp.value = textToCopy;
      modal.style.display = 'flex';
      setTimeout(() => {
        inp.focus();
        inp.select();
        inp.setSelectionRange(0, inp.value.length);
      }, 40);
    }

    async function copyTextHelper(textToCopy, label) {
      let copied = false;
      try {
        if (navigator.clipboard && navigator.clipboard.writeText && window.isSecureContext) {
          await navigator.clipboard.writeText(textToCopy);
          copied = true;
        }
      } catch (_) {
        copied = false;
      }

      if (!copied) {
        try {
          const ta = document.createElement('textarea');
          ta.value = textToCopy;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.top = '0';
          ta.style.left = '0';
          ta.style.opacity = '0.01';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          ta.setSelectionRange(0, ta.value.length);
          copied = document.execCommand('copy');
          document.body.removeChild(ta);
        } catch (_) {
          copied = false;
        }
      }

      if (copied) {
        showToast(`📋 ${label} 복사 완료!`);
      } else {
        showToast(`⚠️ 자동 복사가 차단되어 복사 창을 열었습니다`);
        showManualCopyModal(textToCopy, label);
      }
    }

    const copySbUrlBtn = document.getElementById('copy-sb-url-btn');
    if (copySbUrlBtn) {
      copySbUrlBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        const val = (sbUrlInput && sbUrlInput.value.trim()) ? sbUrlInput.value.trim() : DEFAULT_SB_URL;
        if (sbUrlInput) sbUrlInput.value = val;
        copyTextHelper(val, 'Supabase URL');
      });
    }

    const copySbKeyBtn = document.getElementById('copy-sb-key-btn');
    if (copySbKeyBtn) {
      copySbKeyBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        const val = (sbKeyInput && sbKeyInput.value.trim()) ? sbKeyInput.value.trim() : DEFAULT_SB_KEY;
        if (sbKeyInput) sbKeyInput.value = val;
        copyTextHelper(val, 'Publishable(Anon) Key');
      });
    }
    if (connectSbBtn) {
      connectSbBtn.addEventListener('click', (e) => {
        e.preventDefault();
        e.stopPropagation();
        const u = normalizeSupabaseUrl(sbUrlInput ? sbUrlInput.value : '');
        const k = (sbKeyInput ? sbKeyInput.value : '').trim();
        if (sbUrlInput && u) sbUrlInput.value = u;
        localStorage.setItem('blox_sb_url', u);
        localStorage.setItem('blox_sb_key', k);
        connectSupabaseRoom(true);
      });
    }

    async function copyInviteLink() {
      const shareUrl = `${window.location.origin}${window.location.pathname}?room=${roomCode}#room=${roomCode}`;
      await copyTextHelper(shareUrl, `초대 링크(${roomCode})`);
    }

    function createNewRoom() {
      if (netChannel) {
        try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {}
      }
      roomCode = 'BLX-' + Math.random().toString(36).substring(2, 6).toUpperCase();
      try { history.replaceState(null, '', `?room=${roomCode}#room=${roomCode}`); } catch (_) {}
      connectRoomChannel();
      broadcastPlayerState();
      showToast(`🔄 새 멀티플레이 방 생성됨 (${roomCode})`);
    }

    // 프로필 & 캐릭터 스킨 UI 초기화 및 이벤트
    const profileModal = document.getElementById('profile-modal');
    const nickInputEl = document.getElementById('player-nick-input');
    const headColorEl = document.getElementById('custom-head-color');
    const bodyColorEl = document.getElementById('custom-body-color');
    const pantsColorEl = document.getElementById('custom-pants-color');
    const skinPresetGrid = document.getElementById('skin-preset-grid');

    function syncProfileUI() {
      nickInputEl.value = playerProfile.nick;
      headColorEl.value = playerProfile.head;
      bodyColorEl.value = playerProfile.body;
      pantsColorEl.value = playerProfile.pants;
      document.getElementById('room-join-input').value = roomCode;
      document.getElementById('modal-room-input').value = roomCode;

      skinPresetGrid.innerHTML = '';
      for (const sk of SKIN_PRESETS) {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'skin-btn' + (playerProfile.skinId === sk.id ? ' active' : '');
        btn.innerHTML = `<span class="skin-dot" style="background:${sk.body};"></span><span>${sk.name}</span>`;
        btn.addEventListener('click', () => {
          playerProfile.skinId = sk.id;
          playerProfile.head = sk.head;
          playerProfile.body = sk.body;
          playerProfile.pants = sk.pants;
          playerProfile.style = sk.style;
          localStorage.setItem('blox_hub_skin_id', sk.id);
          localStorage.setItem('blox_hub_head', sk.head);
          localStorage.setItem('blox_hub_body', sk.body);
          localStorage.setItem('blox_hub_pants', sk.pants);
          localStorage.setItem('blox_hub_style', sk.style);
          syncProfileUI();
          rebuildLocalCharacters();
          broadcastPlayerState();
          showToast(`🎨 ${sk.name} 스킨 적용됨`);
        });
        skinPresetGrid.appendChild(btn);
      }
    }

    function openProfileModal(e) {
      if (e) e.stopPropagation();
      settingsPanel.classList.remove('open');
      syncProfileUI();
      profileModal.classList.add('open');
    }

    document.getElementById('lobby-profile-btn').addEventListener('click', openProfileModal);
    document.getElementById('ingame-profile-btn').addEventListener('click', openProfileModal);
    document.getElementById('close-profile-btn').addEventListener('click', () => {
      profileModal.classList.remove('open');
    });

    document.getElementById('save-nick-btn').addEventListener('click', () => {
      const cleaned = nickInputEl.value.trim().slice(0, 14);
      if (!cleaned) {
        showToast('⚠️ 닉네임을 입력해 주세요');
        return;
      }
      playerProfile.nick = cleaned;
      localStorage.setItem('blox_hub_nick', cleaned);
      broadcastPlayerState();
      showToast(`✅ 아이디가 "${cleaned}"(으)로 변경되었습니다`);
    });

    const onCustomColorChange = () => {
      playerProfile.skinId = 'custom';
      playerProfile.head = headColorEl.value;
      playerProfile.body = bodyColorEl.value;
      playerProfile.pants = pantsColorEl.value;
      playerProfile.style = 'none';
      localStorage.setItem('blox_hub_skin_id', 'custom');
      localStorage.setItem('blox_hub_head', playerProfile.head);
      localStorage.setItem('blox_hub_body', playerProfile.body);
      localStorage.setItem('blox_hub_pants', playerProfile.pants);
      localStorage.setItem('blox_hub_style', 'none');
      syncProfileUI();
      rebuildLocalCharacters();
      broadcastPlayerState();
    };
    headColorEl.addEventListener('input', onCustomColorChange);
    bodyColorEl.addEventListener('input', onCustomColorChange);
    pantsColorEl.addEventListener('input', onCustomColorChange);

    document.getElementById('join-room-btn').addEventListener('click', () => {
      joinSpecificRoom(document.getElementById('room-join-input').value);
    });
    document.getElementById('modal-join-room-btn').addEventListener('click', () => {
      joinSpecificRoom(document.getElementById('modal-room-input').value);
    });
    document.getElementById('modal-copy-link-btn').addEventListener('click', copyInviteLink);

    window.addEventListener('hashchange', () => {
      const nextCode = getOrCreateRoomCode();
      if (nextCode !== roomCode) {
        roomCode = nextCode;
        connectRoomChannel();
        showToast(`👥 초대 방(${roomCode})에 접속했습니다`);
      }
    });

    window.addEventListener('beforeunload', () => {
      if (netChannel) {
        try { netChannel.postMessage({ type: 'bye', roomCode, peerId }); } catch (_) {}
      }
    });

    let camYaw = 0;
    let camPitch = 0.34;
    let lookPointerId = null;
    let prevLookPointer = { x: 0, y: 0 };
    let lookMovedDist = 0;

    let joyPointerId = null;
    let joyVec = { x: 0, y: 0 };
    const keys = {};

    const joystickZone = document.getElementById('joystick-zone');
    const joystickKnob = document.getElementById('joystick-knob');

    function updateJoystick(clientX, clientY) {
      const rect = joystickZone.getBoundingClientRect();
      const cx = rect.left + rect.width * 0.5;
      const cy = rect.top + rect.height * 0.5;
      const maxR = rect.width * 0.36;
      let dx = clientX - cx;
      let dy = clientY - cy;
      const d = Math.hypot(dx, dy);
      if (d > maxR) {
        dx = (dx / d) * maxR;
        dy = (dy / d) * maxR;
      }
      joystickKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
      joyVec.x = dx / maxR;
      joyVec.y = dy / maxR;
    }

    function resetJoystick() {
      joyPointerId = null;
      joyVec.x = 0;
      joyVec.y = 0;
      joystickKnob.style.transform = 'translate(-50%, -50%)';
    }

    joystickZone.addEventListener('pointerdown', (e) => {
      e.stopPropagation();
      joyPointerId = e.pointerId;
      try { joystickZone.setPointerCapture(e.pointerId); } catch (_) {}
      updateJoystick(e.clientX, e.clientY);
    });
    joystickZone.addEventListener('pointermove', (e) => {
      e.stopPropagation();
      if (e.pointerId === joyPointerId) updateJoystick(e.clientX, e.clientY);
    });
    joystickZone.addEventListener('pointerup', (e) => {
      e.stopPropagation();
      if (e.pointerId === joyPointerId) resetJoystick();
    });
    joystickZone.addEventListener('pointercancel', (e) => {
      e.stopPropagation();
      if (e.pointerId === joyPointerId) resetJoystick();
    });

    canvas.addEventListener('pointerdown', (e) => {
      settingsPanel.classList.remove('open');
      if (!activeGame || isGameEnded || lookPointerId !== null) return;
      lookPointerId = e.pointerId;
      prevLookPointer = { x: e.clientX, y: e.clientY };
      lookMovedDist = 0;
      try { canvas.setPointerCapture(e.pointerId); } catch (_) {}
    });

    canvas.addEventListener('pointermove', (e) => {
      if (e.pointerId !== lookPointerId) return;
      const dx = e.clientX - prevLookPointer.x;
      const dy = e.clientY - prevLookPointer.y;
      prevLookPointer = { x: e.clientX, y: e.clientY };
      lookMovedDist += Math.hypot(dx, dy);

      const yawStep = 0.0068 * yawSensitivity * (invertX ? 1 : -1);
      const pitchStep = 0.0062 * pitchSensitivity * (invertY ? 1 : -1);
      camYaw += dx * yawStep;
      const pitchMin = (activeGame === 'shooter' || activeGame === 'duel1v1' || isFirstPerson) ? -0.75 : 0.08;
      const pitchMax = (activeGame === 'shooter' || activeGame === 'duel1v1' || isFirstPerson) ? 0.85 : 1.15;
      camPitch = THREE.MathUtils.clamp(camPitch + dy * pitchStep, pitchMin, pitchMax);
    });

    canvas.addEventListener('pointerup', (e) => {
      if (e.pointerId === lookPointerId) {
        if ((activeGame === 'shooter' || activeGame === 'duel1v1') && lookMovedDist < 10 && !isGameEnded) {
          shootBullet();
        }
        lookPointerId = null;
      }
    });

    canvas.addEventListener('pointercancel', (e) => {
      if (e.pointerId === lookPointerId) lookPointerId = null;
    });

    window.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      if (!activeGame || isGameEnded) return;
      if (e.code === 'Space') {
        e.preventDefault();
        handleJumpAction();
      }
      if (e.code === 'KeyF' && (activeGame === 'shooter' || activeGame === 'duel1v1')) { shootBullet(); }
      if (activeGame === 'duel1v1' && !isGameEnded) {
        if (e.code === 'Digit1') { duel.weapon = 'vandal'; syncDuelLoadoutUI(); showToast('🔫 밴달(AR) 장착'); }
        if (e.code === 'Digit2') { duel.weapon = 'operator'; syncDuelLoadoutUI(); showToast('🎯 오퍼레이터(SR) 장착'); }
        if (e.code === 'Digit3') { duel.weapon = 'spectre'; syncDuelLoadoutUI(); showToast('⚡ 스펙터(SMG) 장착'); }
        if (e.code === 'Digit4') { duel.weapon = 'sheriff'; syncDuelLoadoutUI(); showToast('🤠 셰리프(HG) 장착'); }
        if (e.code === 'KeyG') { applyDuelArmor(duel.armorTier === 'heavy' ? 'light' : 'heavy'); }
      }
    });

    window.addEventListener('keyup', (e) => {
      keys[e.code] = false;
    });

    const LAYOUT_STORAGE_KEY = 'blox_hub_control_layout_v1';
    const DEFAULT_LAYOUT = {
      joystick: { leftPct: 6, topPct: 70 },
      fire:     { leftPct: 73, topPct: 76 },
      jump:     { leftPct: 86, topPct: 76 }
    };

    let controlLayout = loadControlLayout();
    let isLayoutEditing = false;
    let dragTargetKey = null;
    let dragPointerId = null;
    let dragOffset = { x: 0, y: 0 };

    function loadControlLayout() {
      try {
        const raw = localStorage.getItem(LAYOUT_STORAGE_KEY);
        if (!raw) {
          return {
            joystick: { ...DEFAULT_LAYOUT.joystick },
            fire:     { ...DEFAULT_LAYOUT.fire },
            jump:     { ...DEFAULT_LAYOUT.jump }
          };
        }
        const parsed = JSON.parse(raw);
        return {
          joystick: parsed.joystick || { ...DEFAULT_LAYOUT.joystick },
          fire:     parsed.fire     || { ...DEFAULT_LAYOUT.fire },
          jump:     parsed.jump     || { ...DEFAULT_LAYOUT.jump }
        };
      } catch (_) {
        return {
          joystick: { ...DEFAULT_LAYOUT.joystick },
          fire:     { ...DEFAULT_LAYOUT.fire },
          jump:     { ...DEFAULT_LAYOUT.jump }
        };
      }
    }

    function saveControlLayout() {
      try {
        localStorage.setItem(LAYOUT_STORAGE_KEY, JSON.stringify(controlLayout));
      } catch (_) {}
    }

    function getControlElement(key) {
      if (key === 'joystick') return joystickZone;
      if (key === 'fire') return fireBtn;
      if (key === 'jump') return jumpBtn;
      return null;
    }

    function applyControlPositions() {
      const vw = window.innerWidth;
      const vh = window.innerHeight;

      for (const key of ['joystick', 'fire', 'jump']) {
        const el = getControlElement(key);
        const pos = controlLayout[key];
        if (!el || !pos) continue;

        el.style.position = 'fixed';
        el.style.right = 'auto';
        el.style.bottom = 'auto';

        const rect = el.getBoundingClientRect();
        const w = rect.width || (key === 'joystick' ? 132 : 74);
        const h = rect.height || (key === 'joystick' ? 132 : 74);

        const maxLeft = Math.max(8, vw - w - 8);
        const maxTop = Math.max(8, vh - h - 8);

        const leftPx = THREE.MathUtils.clamp((pos.leftPct / 100) * vw, 8, maxLeft);
        const topPx = THREE.MathUtils.clamp((pos.topPct / 100) * vh, 8, maxTop);

        el.style.left = `${leftPx}px`;
        el.style.top = `${topPx}px`;
        el.classList.toggle('layout-editing', isLayoutEditing);
      }
    }

    function setLayoutEditMode(enabled) {
      isLayoutEditing = Boolean(enabled);
      dragTargetKey = null;
      dragPointerId = null;
      resetJoystick();

      const editBtn = document.getElementById('layout-edit-btn');
      const resetBtn = document.getElementById('layout-reset-btn');
      if (editBtn) editBtn.textContent = isLayoutEditing ? '✅ 배치 완료' : '🎛️ 배치 편집';
      if (resetBtn) resetBtn.style.display = isLayoutEditing ? 'inline-block' : 'none';

      applyControlPositions();
      if (isLayoutEditing) {
        showToast('🎛️ 조이스틱과 버튼을 끌어서 원하는 위치에 놓아보세요!');
      } else {
        saveControlLayout();
        showToast('✅ 버튼 배치가 저장되었습니다');
      }
    }

    function bindDraggableControl(key) {
      const el = getControlElement(key);
      if (!el) return;

      el.addEventListener('pointerdown', (e) => {
        if (!isLayoutEditing) return;
        e.stopPropagation();
        e.preventDefault();
        dragTargetKey = key;
        dragPointerId = e.pointerId;
        const rect = el.getBoundingClientRect();
        dragOffset.x = e.clientX - rect.left;
        dragOffset.y = e.clientY - rect.top;
        try { el.setPointerCapture(e.pointerId); } catch (_) {}
      }, true);

      el.addEventListener('pointermove', (e) => {
        if (!isLayoutEditing || dragTargetKey !== key || e.pointerId !== dragPointerId) return;
        e.stopPropagation();
        e.preventDefault();

        const vw = window.innerWidth;
        const vh = window.innerHeight;
        const rect = el.getBoundingClientRect();
        const maxLeft = Math.max(8, vw - rect.width - 8);
        const maxTop = Math.max(8, vh - rect.height - 8);

        const leftPx = THREE.MathUtils.clamp(e.clientX - dragOffset.x, 8, maxLeft);
        const topPx = THREE.MathUtils.clamp(e.clientY - dragOffset.y, 8, maxTop);

        el.style.left = `${leftPx}px`;
        el.style.top = `${topPx}px`;

        controlLayout[key] = {
          leftPct: (leftPx / vw) * 100,
          topPct: (topPx / vh) * 100
        };
      }, true);

      const finishDrag = (e) => {
        if (!isLayoutEditing || dragTargetKey !== key || e.pointerId !== dragPointerId) return;
        e.stopPropagation();
        e.preventDefault();
        dragTargetKey = null;
        dragPointerId = null;
        saveControlLayout();
      };

      el.addEventListener('pointerup', finishDrag, true);
      el.addEventListener('pointercancel', finishDrag, true);
    }

    bindDraggableControl('joystick');
    bindDraggableControl('fire');
    bindDraggableControl('jump');

    const layoutEditBtn = document.getElementById('layout-edit-btn');
    if (layoutEditBtn) {
      layoutEditBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        setLayoutEditMode(!isLayoutEditing);
      });
    }

    const layoutResetBtn = document.getElementById('layout-reset-btn');
    if (layoutResetBtn) {
      layoutResetBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        controlLayout = {
          joystick: { ...DEFAULT_LAYOUT.joystick },
          fire:     { ...DEFAULT_LAYOUT.fire },
          jump:     { ...DEFAULT_LAYOUT.jump }
        };
        saveControlLayout();
        applyControlPositions();
        showToast('↩️ 기본 버튼 위치로 초기화했습니다');
      });
    }

    window.addEventListener('resize', applyControlPositions);

    const origJoystickDown = joystickZone.onpointerdown;
    joystickZone.addEventListener('pointerdown', (e) => {
      if (isLayoutEditing) {
        e.stopImmediatePropagation();
      }
    }, true);

    jumpBtn.addEventListener('pointerdown', (e) => {
      if (isLayoutEditing) return;
      e.stopPropagation();
      e.preventDefault();
      handleJumpAction();
    });

    fireBtn.addEventListener('pointerdown', (e) => {
      if (isLayoutEditing) return;
      e.stopPropagation();
      e.preventDefault();
      shootBullet();
    });

    function clearSceneMode() {
      while (modeGroup.children.length > 0) {
        modeGroup.remove(modeGroup.children[0]);
      }
    }

    // =========================================================
    // 1. OBBY (블록 런너 오비)
    // =========================================================
    let obby = {
      platforms: [],
      checkpoints: [],
      coins: [],
      goal: null,
      char: null,
      spawn: new THREE.Vector3(0, 0.7, 0),
      pos: new THREE.Vector3(0, 0.7, 0),
      vel: new THREE.Vector3(),
      yaw: 0,
      grounded: false,
      jumps: 2,
      stage: 1,
      coinsCount: 0,
      time: 0
    };

    function initObby() {
      clearSceneMode();
      scene.background = new THREE.Color('#7cc7ff');
      scene.fog = new THREE.FogExp2('#7cc7ff', 0.0065);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.34;

      obby.platforms = [];
      obby.checkpoints = [];
      obby.coins = [];
      obby.goal = null;
      obby.spawn.set(0, 0.7, 0);
      obby.pos.copy(obby.spawn);
      obby.vel.set(0, 0, 0);
      obby.yaw = 0;
      obby.grounded = false;
      obby.jumps = 2;
      obby.stage = 1;
      obby.coinsCount = 0;
      obby.time = 0;

      const grid = new THREE.GridHelper(240, 120, 0xffffff, 0xffffff);
      grid.position.set(0, -14, -45);
      grid.material.transparent = true;
      grid.material.opacity = 0.2;
      modeGroup.add(grid);

      const oc = getMyCharColors(); obby.char = createCharacterMesh(oc.body, oc.pants, oc.head, oc.style);
      modeGroup.add(obby.char.root);

      const addPlat = (x, y, z, w, h, d, color, type = 'normal', range = 0, speed = 2, phase = 0, stage = 1) => {
        const mat = new THREE.MeshStandardMaterial({
          color,
          roughness: type === 'lava' ? 0.25 : 0.5,
          emissive: type === 'lava' ? '#ff2a00' : (type === 'goal' ? '#ffd43b' : '#000000'),
          emissiveIntensity: type === 'lava' ? 0.35 : (type === 'goal' ? 0.22 : 0)
        });
        const mesh = new THREE.Mesh(sharedGeo.box, mat);
        mesh.scale.set(w, h, d);
        mesh.position.set(x, y, z);
        mesh.castShadow = true;
        mesh.receiveShadow = true;
        modeGroup.add(mesh);

        const p = { mesh, bx: x, by: y, bz: z, px: x, py: y, pz: z, w, h, d, type, range, speed, phase, stage };
        obby.platforms.push(p);

        if (type === 'checkpoint') {
          const flagMat = new THREE.MeshStandardMaterial({ color: '#ff6b6b', roughness: 0.4 });
          const flag = new THREE.Mesh(sharedGeo.box, flagMat);
          flag.scale.set(1.1, 0.65, 0.14);
          flag.position.set(0, h * 0.5 + 1.8, 0);
          mesh.add(flag);
          obby.checkpoints.push({ stage, x, y: y + h * 0.5, z, flagMat, done: false });
        }
        if (type === 'goal') {
          obby.goal = { x, y: y + h * 0.5, z, mesh };
        }
      };

      const addCoin = (x, y, z) => {
        const mat = new THREE.MeshStandardMaterial({ color: '#ffd43b', roughness: 0.25, emissive: '#ff9900', emissiveIntensity: 0.22 });
        const m = new THREE.Mesh(sharedGeo.cylinder, mat);
        m.position.set(x, y, z);
        m.castShadow = true;
        modeGroup.add(m);
        obby.coins.push({ mesh: m, baseY: y, taken: false, phase: Math.random() * 6.28 });
      };

      addPlat(0, 0, 0, 9, 1.4, 9, '#58cc02', 'normal', 0, 0, 0, 1);
      addPlat(0, 0.6, -9, 5, 1.2, 5, '#4dabf7', 'normal', 0, 0, 0, 1);
      addCoin(0, 2.2, -9);
      addPlat(0, 1.4, -17.5, 5, 1.2, 5, '#4dabf7', 'normal', 0, 0, 0, 1);
      addCoin(0, 3.0, -17.5);
      addPlat(0, 2.0, -26.5, 7, 1.4, 7, '#ff922b', 'checkpoint', 0, 0, 0, 2);

      addPlat(-6, 2.4, -34, 4.5, 1.1, 4.5, '#fa5252', 'lava', 0, 0, 0, 2);
      addPlat(0, 2.6, -36, 4.6, 1.1, 4.6, '#845ef7', 'moveX', 5.2, 2.1, 0, 2);
      addCoin(0, 4.4, -36);
      addPlat(0, 3.2, -46, 4.6, 1.1, 4.6, '#845ef7', 'moveX', 5.2, 2.1, 1.6, 2);
      addCoin(0, 5.0, -46);
      addPlat(0, 3.6, -55.5, 7, 1.4, 7, '#ff922b', 'checkpoint', 0, 0, 0, 3);

      addPlat(-3.5, 4.5, -63.5, 3.6, 1.0, 5.5, '#38d9a9', 'normal', 0, 0, 0, 3);
      addPlat(3.5, 5.4, -70.5, 3.6, 1.0, 5.5, '#38d9a9', 'normal', 0, 0, 0, 3);
      addCoin(3.5, 7.1, -70.5);
      addPlat(0, 6.3, -78, 4.2, 1.0, 4.2, '#fa5252', 'lava', 0, 0, 0, 3);
      addPlat(0, 6.6, -85.5, 7, 1.4, 7, '#ff922b', 'checkpoint', 0, 0, 0, 4);

      addPlat(0, 7.2, -94, 4.8, 1.1, 4.8, '#339af0', 'moveZ', 3.5, 2.3, 0, 4);
      addCoin(0, 9.0, -94);
      addPlat(0, 8.0, -105, 4.8, 1.1, 4.8, '#339af0', 'moveZ', 3.5, 2.3, 2.1, 4);
      addCoin(0, 9.8, -105);
      addPlat(0, 8.6, -115, 7, 1.4, 7, '#ff922b', 'checkpoint', 0, 0, 0, 5);

      addPlat(-4.5, 9.5, -123, 4.2, 1.0, 4.2, '#f06595', 'normal', 0, 0, 0, 5);
      addCoin(-4.5, 11.2, -123);
      addPlat(4.5, 10.5, -130.5, 4.2, 1.0, 4.2, '#f06595', 'normal', 0, 0, 0, 5);
      addCoin(4.5, 12.2, -130.5);
      addPlat(0, 11.4, -140.5, 10, 1.6, 10, '#ffd43b', 'goal', 0, 0, 0, 5);
    }

    function updateObby(dt, elapsed) {
      if (!isGameEnded) obby.time += dt;

      for (const p of obby.platforms) {
        p.px = p.mesh.position.x;
        p.py = p.mesh.position.y;
        p.pz = p.mesh.position.z;
        if (p.type === 'moveX') p.mesh.position.x = p.bx + Math.sin(elapsed * p.speed + p.phase) * p.range;
        if (p.type === 'moveZ') p.mesh.position.z = p.bz + Math.sin(elapsed * p.speed + p.phase) * p.range;
      }

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      const mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.0001) dir.normalize();

      const targetSpd = 10.5 * (mag > 0.15 ? mag : 0);
      const acc = obby.grounded ? 18 : 9;
      obby.vel.x = THREE.MathUtils.lerp(obby.vel.x, dir.x * targetSpd, Math.min(1, acc * dt));
      obby.vel.z = THREE.MathUtils.lerp(obby.vel.z, dir.z * targetSpd, Math.min(1, acc * dt));
      obby.vel.y -= 29 * dt;

      const prevY = obby.pos.y;
      obby.pos.x += obby.vel.x * dt;
      obby.pos.y += obby.vel.y * dt;
      obby.pos.z += obby.vel.z * dt;
      obby.grounded = false;

      let standPlat = null;
      for (const p of obby.platforms) {
        const px = p.mesh.position.x;
        const py = p.mesh.position.y;
        const pz = p.mesh.position.z;
        const topY = py + p.h * 0.5;
        const prevTopY = p.py + p.h * 0.5;
        if (Math.abs(obby.pos.x - px) <= p.w * 0.5 + 0.38 &&
            Math.abs(obby.pos.z - pz) <= p.d * 0.5 + 0.38 &&
            obby.vel.y <= 0 && prevY >= prevTopY - 0.35 && obby.pos.y <= topY + 0.08) {
          if (p.type === 'lava') {
            obby.pos.copy(obby.spawn);
            obby.vel.set(0, 0, 0);
            obby.jumps = 2;
            showToast('🔥 용암에 닿았어요! 체크포인트 복귀');
            return;
          }
          obby.pos.y = topY;
          obby.vel.y = 0;
          obby.grounded = true;
          obby.jumps = 2;
          standPlat = p;
          break;
        }
      }

      if (standPlat) {
        obby.pos.x += standPlat.mesh.position.x - standPlat.px;
        obby.pos.z += standPlat.mesh.position.z - standPlat.pz;
      }

      if (dir.lengthSq() > 0.01 && mag > 0.15) {
        const targetYaw = Math.atan2(dir.x, dir.z);
        let diff = targetYaw - obby.yaw;
        while (diff > Math.PI) diff -= Math.PI * 2;
        while (diff < -Math.PI) diff += Math.PI * 2;
        obby.yaw += diff * Math.min(1, 14 * dt);
      }

      obby.char.root.position.copy(obby.pos);
      obby.char.root.rotation.y = obby.yaw;
      animateCharacterLimbs(obby.char, obby.grounded, Math.hypot(obby.vel.x, obby.vel.z), elapsed, dt);

      for (const cp of obby.checkpoints) {
        if (!cp.done && Math.hypot(obby.pos.x - cp.x, obby.pos.z - cp.z) < 3.4 && Math.abs(obby.pos.y - cp.y) < 3.0) {
          cp.done = true;
          cp.flagMat.color.set('#40c057');
          obby.spawn.set(cp.x, cp.y + 0.2, cp.z);
          obby.stage = Math.max(obby.stage, cp.stage);
          showToast(`🚩 체크포인트 저장! (스테이지 ${obby.stage})`);
        }
      }

      for (const c of obby.coins) {
        if (!c.taken) {
          c.mesh.rotation.y = elapsed * 3.2 + c.phase;
          c.mesh.position.y = c.baseY + Math.sin(elapsed * 3.5 + c.phase) * 0.16;
          if (obby.pos.distanceToSquared(c.mesh.position) < 3.2) {
            c.taken = true;
            c.mesh.visible = false;
            obby.coinsCount++;
            showToast('🪙 코인 +1');
          }
        }
      }

      if (!isGameEnded && obby.goal) {
        if (Math.hypot(obby.pos.x - obby.goal.x, obby.pos.z - obby.goal.z) < 3.0 && Math.abs(obby.pos.y - obby.goal.y) < 3.5) {
          isGameEnded = true;
          saveBest('obby_time', obby.time, true);
          openEndModal('🎉 오비 코스 완주!', '5개 스테이지를 모두 클리어했어요!', '완주 시간', `${obby.time.toFixed(1)}s`, '획득 코인', `${obby.coinsCount}개`);
        }
      }

      if (obby.pos.y < -12) {
        obby.pos.copy(obby.spawn);
        obby.vel.set(0, 0, 0);
        obby.jumps = 2;
        showToast('💨 떨어졌어요! 체크포인트 복귀');
      }

      if (obby.char) obby.char.root.visible = !isFirstPerson;
      const target = new THREE.Vector3(obby.pos.x, obby.pos.y + 2.3, obby.pos.z);
      applyCameraPerspective(target, 10.5, obby.pos.y + 2.75);

      statPills.innerHTML = `
        <div class="pill">🏁 스테이지 <span class="val">${obby.stage} / 5</span></div>
        <div class="pill">🪙 코인 <span class="val">${obby.coinsCount}</span></div>
        <div class="pill">⏱️ 시간 <span class="val">${obby.time.toFixed(1)}s</span></div>
      `;
    }

    // =========================================================
    // 2. SHOOTER (블록스 아레나 슈터)
    // =========================================================
    let shooter = {
      pos: new THREE.Vector3(0, 2.2, 18),
      vel: new THREE.Vector3(),
      grounded: true,
      hp: 100,
      score: 0,
      kills: 0,
      wave: 1,
      fireCooldown: 0,
      enemies: [],
      bullets: [],
      coverBoxes: []
    };

    function spawnEnemyBot() {
      const bot = createCharacterMesh('#ff4d6d', '#2b2d42', '#ffb703');
      const angle = (Math.random() - 0.5) * Math.PI * 1.1;
      const dist = 20 + Math.random() * 14;
      bot.root.position.set(Math.sin(angle) * dist, 0, -Math.cos(angle) * dist);
      modeGroup.add(bot.root);
      shooter.enemies.push({
        rig: bot,
        hp: 40 + (shooter.wave - 1) * 15,
        speed: 4.4 + Math.min(3.5, shooter.wave * 0.35),
        phase: Math.random() * 6.28
      });
    }

    function initShooter() {
      clearSceneMode();
      scene.background = new THREE.Color('#1a2639');
      scene.fog = new THREE.FogExp2('#1a2639', 0.009);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.08;

      shooter.pos.set(0, 2.2, 18);
      shooter.vel.set(0, 0, 0);
      shooter.grounded = true;
      shooter.hp = 100;
      shooter.score = 0;
      shooter.kills = 0;
      shooter.wave = 1;
      shooter.fireCooldown = 0;
      shooter.enemies = [];
      shooter.bullets = [];
      shooter.coverBoxes = [];

      const floorMat = new THREE.MeshStandardMaterial({ color: '#2b3a55', roughness: 0.7 });
      const floor = new THREE.Mesh(sharedGeo.box, floorMat);
      floor.scale.set(56, 1, 56);
      floor.position.set(0, -0.5, -4);
      floor.receiveShadow = true;
      modeGroup.add(floor);

      const grid = new THREE.GridHelper(56, 28, 0x69e2ff, 0x3b5278);
      grid.position.set(0, 0.01, -4);
      modeGroup.add(grid);

      const coverMat = new THREE.MeshStandardMaterial({ color: '#4c6ef5', roughness: 0.45 });
      const coords = [
        [-6, 1.2, 6, 4, 2.4, 1.5],
        [6, 1.2, 6, 4, 2.4, 1.5],
        [0, 1.6, -4, 5.5, 3.2, 1.6],
        [-10, 1.4, -12, 4.5, 2.8, 1.5],
        [10, 1.4, -12, 4.5, 2.8, 1.5]
      ];
      for (const [x, y, z, w, h, d] of coords) {
        const m = new THREE.Mesh(sharedGeo.box, coverMat);
        m.scale.set(w, h, d);
        m.position.set(x, y, z);
        m.castShadow = true;
        m.receiveShadow = true;
        modeGroup.add(m);
        shooter.coverBoxes.push({ x, y, z, w, h, d });
      }

      for (let i = 0; i < 4; i++) spawnEnemyBot();
    }

    function shootBullet() {
      if (activeGame === 'duel1v1') { shootDuelWeapon(); return; }
      if (activeGame !== 'shooter' || isGameEnded || shooter.fireCooldown > 0) return;
      shooter.fireCooldown = 0.16;

      const dir = new THREE.Vector3();
      camera.getWorldDirection(dir);

      const mat = new THREE.MeshBasicMaterial({ color: '#ffe066' });
      const bMesh = new THREE.Mesh(sharedGeo.bullet, mat);
      bMesh.position.copy(camera.position).addScaledVector(dir, 1.1);
      modeGroup.add(bMesh);

      shooter.bullets.push({
        mesh: bMesh,
        vel: dir.multiplyScalar(58),
        life: 1.2
      });
    }

    function updateShooter(dt, elapsed) {
      if (shooter.fireCooldown > 0) shooter.fireCooldown -= dt;

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const move = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      if (move.lengthSq() > 0.001) move.normalize();

      shooter.vel.x = THREE.MathUtils.lerp(shooter.vel.x, move.x * 11.5, Math.min(1, 16 * dt));
      shooter.vel.z = THREE.MathUtils.lerp(shooter.vel.z, move.z * 11.5, Math.min(1, 16 * dt));
      shooter.vel.y -= 26 * dt;

      shooter.pos.x = THREE.MathUtils.clamp(shooter.pos.x + shooter.vel.x * dt, -25, 25);
      shooter.pos.z = THREE.MathUtils.clamp(shooter.pos.z + shooter.vel.z * dt, -29, 22);
      shooter.pos.y += shooter.vel.y * dt;

      if (shooter.pos.y <= 2.2) {
        shooter.pos.y = 2.2;
        shooter.vel.y = 0;
        shooter.grounded = true;
      }

      camera.position.copy(shooter.pos);
      const lookDir = new THREE.Vector3(
        -Math.sin(camYaw) * Math.cos(camPitch),
        Math.sin(camPitch),
        -Math.cos(camYaw) * Math.cos(camPitch)
      );
      camera.lookAt(camera.position.clone().add(lookDir));

      for (let i = shooter.bullets.length - 1; i >= 0; i--) {
        const b = shooter.bullets[i];
        b.life -= dt;
        b.mesh.position.addScaledVector(b.vel, dt);

        let hit = false;
        for (let j = shooter.enemies.length - 1; j >= 0; j--) {
          const e = shooter.enemies[j];
          const botCenter = e.rig.root.position.clone().add(new THREE.Vector3(0, 1.8, 0));
          if (b.mesh.position.distanceToSquared(botCenter) < 2.2) {
            e.hp -= 25;
            hit = true;
            if (e.hp <= 0) {
              modeGroup.remove(e.rig.root);
              shooter.enemies.splice(j, 1);
              shooter.kills++;
              shooter.score += 100 * shooter.wave;
              showToast(`🎯 봇 처치! (+${100 * shooter.wave})`);
            }
            break;
          }
        }

        if (hit || b.life <= 0) {
          modeGroup.remove(b.mesh);
          shooter.bullets.splice(i, 1);
        }
      }

      for (const e of shooter.enemies) {
        const toPlayer = new THREE.Vector3(shooter.pos.x - e.rig.root.position.x, 0, shooter.pos.z - e.rig.root.position.z);
        const dist = toPlayer.length();
        if (dist > 0.1) {
          toPlayer.divideScalar(dist);
          e.rig.root.position.addScaledVector(toPlayer, e.speed * dt);
          e.rig.root.rotation.y = Math.atan2(toPlayer.x, toPlayer.z);
        }
        animateCharacterLimbs(e.rig, true, e.speed, elapsed + e.phase, dt);

        if (dist < 2.3 && !isGameEnded) {
          shooter.hp -= 24 * dt;
          if (shooter.hp <= 0) {
            shooter.hp = 0;
            isGameEnded = true;
            saveBest('shooter_score', shooter.score, false);
            openEndModal('💥 전장에서 쓰러졌어요!', `웨이브 ${shooter.wave}까지 버텼습니다.`, '최종 점수', `${shooter.score}점`, '처치 수', `${shooter.kills}킬`);
            return;
          }
        }
      }

      if (shooter.enemies.length === 0 && !isGameEnded) {
        shooter.wave++;
        const spawnCount = Math.min(9, 4 + shooter.wave);
        for (let k = 0; k < spawnCount; k++) spawnEnemyBot();
        shooter.hp = Math.min(100, shooter.hp + 25);
        showToast(`🔥 웨이브 ${shooter.wave} 시작! (체력 +25)`);
      }

      statPills.innerHTML = `
        <div class="pill">❤️ 체력 <span class="val">${Math.ceil(shooter.hp)}</span></div>
        <div class="pill">🏆 점수 <span class="val">${shooter.score}</span></div>
        <div class="pill">🌊 웨이브 <span class="val">${shooter.wave}</span></div>
      `;
    }

    // =========================================================
    // 3. SURVIVAL (신호등 서바이벌)
    // =========================================================
    let survival = {
      char: null,
      pos: new THREE.Vector3(0, 0, 28),
      yaw: 0,
      isGreen: true,
      lightTimer: 2.8,
      lampMat: null,
      time: 0
    };

    function setTrafficLight(green) {
      survival.isGreen = green;
      if (survival.lampMat) {
        survival.lampMat.color.set(green ? '#2ecc71' : '#ff3b30');
        survival.lampMat.emissive.set(green ? '#2ecc71' : '#ff3b30');
      }
      showToast(green ? '🟢 초록불! 앞으로 이동하세요!' : '🔴 빨간불! 움직이면 탈락!');
    }

    function initSurvival() {
      clearSceneMode();
      scene.background = new THREE.Color('#84caff');
      scene.fog = new THREE.FogExp2('#84caff', 0.006);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.36;

      survival.pos.set(0, 0, 28);
      survival.yaw = 0;
      survival.time = 0;
      survival.lightTimer = 2.6;

      const trackMat = new THREE.MeshStandardMaterial({ color: '#e9ecef', roughness: 0.6 });
      const track = new THREE.Mesh(sharedGeo.box, trackMat);
      track.scale.set(16, 1, 72);
      track.position.set(0, -0.5, -2);
      track.receiveShadow = true;
      modeGroup.add(track);

      const finishMat = new THREE.MeshStandardMaterial({ color: '#ffd43b', emissive: '#ffaa00', emissiveIntensity: 0.25 });
      const finishLine = new THREE.Mesh(sharedGeo.box, finishMat);
      finishLine.scale.set(16, 0.2, 3);
      finishLine.position.set(0, 0.06, -32);
      modeGroup.add(finishLine);

      const poleMat = new THREE.MeshStandardMaterial({ color: '#343a40', roughness: 0.4 });
      const pole = new THREE.Mesh(sharedGeo.box, poleMat);
      pole.scale.set(0.7, 9, 0.7);
      pole.position.set(0, 4.5, -35);
      modeGroup.add(pole);

      survival.lampMat = new THREE.MeshStandardMaterial({ color: '#2ecc71', emissive: '#2ecc71', emissiveIntensity: 0.5 });
      const lamp = new THREE.Mesh(sharedGeo.box, survival.lampMat);
      lamp.scale.set(2.4, 2.4, 1.4);
      lamp.position.set(0, 9.5, -35);
      modeGroup.add(lamp);

      const sc = getMyCharColors(); survival.char = createCharacterMesh(sc.body, sc.pants, sc.head, sc.style);
      survival.char.root.position.copy(survival.pos);
      modeGroup.add(survival.char.root);
      setTrafficLight(true);
    }

    function updateSurvival(dt, elapsed) {
      if (isGameEnded) return;
      survival.time += dt;
      survival.lightTimer -= dt;

      if (survival.lightTimer <= 0) {
        const nextGreen = !survival.isGreen;
        setTrafficLight(nextGreen);
        survival.lightTimer = nextGreen ? (1.8 + Math.random() * 1.7) : (1.5 + Math.random() * 1.4);
      }

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      const mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();

      const moveDist = (mag > 0.15 ? 9.5 * mag : 0) * dt;
      if (!survival.isGreen && moveDist > 0.012) {
        isGameEnded = true;
        openEndModal('🔴 빨간불에 움직였어요!', '신호등 규칙을 지켜 다시 도전해 보세요!', '도달 거리', `${Math.max(0, Math.round(28 - survival.pos.z))}m`, '생존 시간', `${survival.time.toFixed(1)}s`);
        return;
      }

      survival.pos.x = THREE.MathUtils.clamp(survival.pos.x + dir.x * moveDist, -7.2, 7.2);
      survival.pos.z = THREE.MathUtils.clamp(survival.pos.z + dir.z * moveDist, -35, 32);

      if (mag > 0.15) {
        survival.yaw = Math.atan2(dir.x, dir.z);
      }
      survival.char.root.position.copy(survival.pos);
      survival.char.root.rotation.y = survival.yaw;
      animateCharacterLimbs(survival.char, true, moveDist / Math.max(dt, 0.001), elapsed, dt);

      if (survival.pos.z <= -31.5) {
        isGameEnded = true;
        saveBest('survival_time', survival.time, true);
        openEndModal('🏆 서바이벌 생존 성공!', '빨간불을 피해서 결승선을 통과했어요!', '클리어 시간', `${survival.time.toFixed(1)}s`, '상태', '생존 완료');
        return;
      }

      if (survival.char) survival.char.root.visible = !isFirstPerson;
      const target = new THREE.Vector3(survival.pos.x, survival.pos.y + 2.2, survival.pos.z);
      applyCameraPerspective(target, 10.0, survival.pos.y + 2.75);

      statPills.innerHTML = `
        <div class="pill">🚦 신호 <span class="val">${survival.isGreen ? '초록불' : '빨간불'}</span></div>
        <div class="pill">📏 남은거리 <span class="val">${Math.max(0, Math.round(survival.pos.z + 32))}m</span></div>
        <div class="pill">⏱️ 시간 <span class="val">${survival.time.toFixed(1)}s</span></div>
      `;
    }

    // =========================================================
    // 4. SIMULATOR (젬 & 코인 시뮬레이터)
    // =========================================================
    let sim = {
      char: null,
      pos: new THREE.Vector3(0, 0, 0),
      yaw: 0,
      gems: 0,
      magnetRadius: 4.5,
      upgradeCost: 15,
      timeLeft: 60.0,
      items: []
    };

    function spawnSimItem() {
      const isGem = Math.random() < 0.35;
      const mat = new THREE.MeshStandardMaterial({
        color: isGem ? '#38d9a9' : '#ffd43b',
        emissive: isGem ? '#0ca678' : '#ff9900',
        emissiveIntensity: 0.25,
        roughness: 0.25
      });
      const m = new THREE.Mesh(isGem ? sharedGeo.octa : sharedGeo.cylinder, mat);
      m.position.set((Math.random() - 0.5) * 38, 1.0, (Math.random() - 0.5) * 38);
      m.castShadow = true;
      modeGroup.add(m);
      sim.items.push({ mesh: m, value: isGem ? 5 : 1, phase: Math.random() * 6.28 });
    }

    function initSimulator() {
      clearSceneMode();
      scene.background = new THREE.Color('#63b3ed');
      scene.fog = new THREE.FogExp2('#63b3ed', 0.0055);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.42;

      sim.pos.set(0, 0, 0);
      sim.yaw = 0;
      sim.gems = 0;
      sim.magnetRadius = 4.5;
      sim.upgradeCost = 15;
      sim.timeLeft = 60.0;
      sim.items = [];

      const groundMat = new THREE.MeshStandardMaterial({ color: '#51cf66', roughness: 0.65 });
      const ground = new THREE.Mesh(sharedGeo.box, groundMat);
      ground.scale.set(44, 1, 44);
      ground.position.set(0, -0.5, 0);
      ground.receiveShadow = true;
      modeGroup.add(ground);

      const mc = getMyCharColors(); sim.char = createCharacterMesh(mc.body, mc.pants, mc.head, mc.style);
      modeGroup.add(sim.char.root);

      for (let i = 0; i < 28; i++) spawnSimItem();
    }

    function buyMagnetUpgrade() {
      if (activeGame !== 'simulator' || isGameEnded) return;
      if (sim.gems >= sim.upgradeCost) {
        sim.gems -= sim.upgradeCost;
        sim.magnetRadius += 2.2;
        sim.upgradeCost = Math.round(sim.upgradeCost * 1.5);
        showToast(`🧲 자석 범위 업그레이드! (반경 ${sim.magnetRadius.toFixed(1)}m)`);
      } else {
        showToast(`💎 젬이 ${sim.upgradeCost - sim.gems}개 더 필요해요!`);
      }
    }

    function updateSimulator(dt, elapsed) {
      if (isGameEnded) return;
      sim.timeLeft -= dt;
      if (sim.timeLeft <= 0) {
        sim.timeLeft = 0;
        isGameEnded = true;
        saveBest('sim_gems', sim.gems, false);
        openEndModal('💎 60초 시뮬레이션 종료!', '제한 시간 동안 모은 젬 기록이에요!', '보유 젬', `${sim.gems}개`, '자석 반경', `${sim.magnetRadius.toFixed(1)}m`);
        return;
      }

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      const mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();

      const spd = 11.5 * (mag > 0.15 ? mag : 0);
      sim.pos.x = THREE.MathUtils.clamp(sim.pos.x + dir.x * spd * dt, -20.5, 20.5);
      sim.pos.z = THREE.MathUtils.clamp(sim.pos.z + dir.z * spd * dt, -20.5, 20.5);

      if (mag > 0.15) sim.yaw = Math.atan2(dir.x, dir.z);
      sim.char.root.position.copy(sim.pos);
      sim.char.root.rotation.y = sim.yaw;
      animateCharacterLimbs(sim.char, true, spd, elapsed, dt);

      const playerCenter = new THREE.Vector3(sim.pos.x, 1.0, sim.pos.z);
      for (let i = sim.items.length - 1; i >= 0; i--) {
        const it = sim.items[i];
        it.mesh.rotation.y = elapsed * 3.0 + it.phase;
        const dist = it.mesh.position.distanceTo(playerCenter);

        if (dist < sim.magnetRadius) {
          const pull = playerCenter.clone().sub(it.mesh.position).normalize();
          it.mesh.position.addScaledVector(pull, 16 * dt);
        }
        if (dist < 1.35) {
          sim.gems += it.value;
          modeGroup.remove(it.mesh);
          sim.items.splice(i, 1);
          spawnSimItem();
        }
      }

      if (sim.char) sim.char.root.visible = !isFirstPerson;
      const target = new THREE.Vector3(sim.pos.x, 2.2, sim.pos.z);
      applyCameraPerspective(target, 12.0, sim.pos.y + 2.75);

      statPills.innerHTML = `
        <div class="pill">💎 젬 <span class="val">${sim.gems}</span></div>
        <div class="pill">⏳ 남은시간 <span class="val">${sim.timeLeft.toFixed(1)}s</span></div>
        <div class="pill">🧲 강화비용 <span class="val">${sim.upgradeCost}</span></div>
      `;
    }


    // =========================================================
    // 5. 1V1 총게임 듀얼 (발로란트 참고 무기 4종 + 경갑/중갑 + 5점 내기)
    // =========================================================
    const DUEL_WEAPONS = {
      vandal: { name: '밴달(AR)', dmg: 34, cooldown: 0.14, speed: 74, color: '#69e2ff' },
      operator: { name: '오퍼레이터(SR)', dmg: 95, cooldown: 0.72, speed: 110, color: '#ff6b6b' },
      spectre: { name: '스펙터(SMG)', dmg: 18, cooldown: 0.08, speed: 66, color: '#63e6be' },
      sheriff: { name: '셰리프(HG)', dmg: 52, cooldown: 0.34, speed: 82, color: '#ffd43b' }
    };

    let duel = {
      pos: new THREE.Vector3(0, 2.2, 20),
      vel: new THREE.Vector3(),
      grounded: true,
      hp: 100,
      armor: 50,
      armorTier: 'heavy', // 'light' (25) or 'heavy' (50)
      weapon: 'vandal',
      myScore: 0,
      oppScore: 0,
      targetScore: 5,
      fireCooldown: 0,
      bullets: [],
      obstacles: [],
      rivalRig: null,
      rivalPos: new THREE.Vector3(0, 0, -20),
      rivalVel: new THREE.Vector3(0, 0, 2.2),
      rivalHp: 100,
      rivalArmor: 50,
      rivalRespawnTimer: 0
    };

    function syncDuelLoadoutUI() {
      document.querySelectorAll('.duel-wep-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.wep === duel.weapon);
      });
      const armorBtn = document.getElementById('duel-armor-btn');
      if (armorBtn) {
        armorBtn.textContent = duel.armorTier === 'heavy' ? '🛡️ 중갑(50)' : '🦺 경갑(25)';
      }
    }

    function applyDuelArmor(tier) {
      duel.armorTier = tier === 'light' ? 'light' : 'heavy';
      duel.armor = duel.armorTier === 'heavy' ? 50 : 25;
      syncDuelLoadoutUI();
      showToast(duel.armorTier === 'heavy' ? '🛡️ 중갑(50) 장착!' : '🦺 경갑(25) 장착!');
    }

    const DUEL_SPAWN_A = new THREE.Vector3(0, 2.2, 24);
    const DUEL_SPAWN_B = new THREE.Vector3(0, 0, -24);

    function resetDuelRoundPositions(isHostSide = true) {
      const armorVal = duel.armorTier === 'heavy' ? 50 : 25;
      duel.hp = 100;
      duel.armor = armorVal;
      duel.rivalHp = 100;
      duel.rivalArmor = armorVal;
      duel.vel.set(0, 0, 0);
      duel.grounded = true;

      if (isHostSide) {
        duel.pos.copy(DUEL_SPAWN_A);
        duel.rivalPos.copy(DUEL_SPAWN_B);
        camYaw = 0;
        camPitch = 0.06;
      } else {
        duel.pos.set(0, 2.2, -24);
        duel.rivalPos.set(0, 0, 24);
        camYaw = Math.PI;
        camPitch = 0.06;
      }
      if (duel.rivalRig) {
        duel.rivalRig.root.position.copy(duel.rivalPos);
        duel.rivalRig.root.rotation.y = isHostSide ? 0 : Math.PI;
      }
    }

    function damageDuelTarget(isRival, rawDmg) {
      if (isGameEnded) return;
      const armorVal = duel.armorTier === 'heavy' ? 50 : 25;
      if (isRival) {
        let rem = rawDmg;
        if (duel.rivalArmor > 0) {
          const absorbed = Math.min(duel.rivalArmor, rem * 0.65);
          duel.rivalArmor -= absorbed;
          rem -= absorbed;
        }
        duel.rivalHp = Math.max(0, duel.rivalHp - rem);
        if (duel.rivalHp <= 0) {
          duel.myScore++;
          showToast(`🎯 상대 처치! 점수 ${duel.myScore} : ${duel.oppScore}`);
          if (duel.myScore >= duel.targetScore) {
            isGameEnded = true;
            saveBest('duel_wins', duel.myScore, false);
            openEndModal('🏆 1대1 총게임 승리!', `${duel.targetScore}점을 먼저 달성해 승리했습니다!`, '내 점수', `${duel.myScore}점`, '상대 점수', `${duel.oppScore}점`);
            return;
          }
          duel.rivalHp = 100;
          duel.rivalArmor = armorVal;
          duel.rivalPos.copy(DUEL_SPAWN_B);
          if (duel.rivalRig) duel.rivalRig.root.position.copy(duel.rivalPos);
        }
      } else {
        let rem = rawDmg;
        if (duel.armor > 0) {
          const absorbed = Math.min(duel.armor, rem * 0.65);
          duel.armor -= absorbed;
          rem -= absorbed;
        }
        duel.hp = Math.max(0, duel.hp - rem);
        if (duel.hp <= 0) {
          duel.oppScore++;
          showToast(`💥 피격! 점수 ${duel.myScore} : ${duel.oppScore}`);
          if (duel.oppScore >= duel.targetScore) {
            isGameEnded = true;
            openEndModal('😵 5점 내기 패배...', '상대가 먼저 5점에 도달했습니다. 무기·갑옷을 바꿔 재도전해 보세요!', '내 점수', `${duel.myScore}점`, '상대 점수', `${duel.oppScore}점`);
            return;
          }
          duel.hp = 100;
          duel.armor = armorVal;
          duel.pos.copy(DUEL_SPAWN_A);
          duel.vel.set(0, 0, 0);
        }
      }
    }

    function initDuel1v1() {
      clearSceneMode();
      scene.background = new THREE.Color('#131b2e');
      scene.fog = new THREE.FogExp2('#131b2e', 0.008);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.06;

      duel.pos.copy(DUEL_SPAWN_A);
      duel.vel.set(0, 0, 0);
      duel.grounded = true;
      duel.hp = 100;
      duel.armorTier = 'heavy';
      duel.armor = 50;
      duel.weapon = 'vandal';
      duel.myScore = 0;
      duel.oppScore = 0;
      duel.fireCooldown = 0;
      duel.bullets = [];
      duel.obstacles = [];
      duel.rivalHp = 100;
      duel.rivalArmor = 50;
      duel.rivalPos.copy(DUEL_SPAWN_B);
      duel.rivalVel.set(3.6, 0, 0);
      syncDuelLoadoutUI();

      const arenaFloor = new THREE.Mesh(
        sharedGeo.box,
        new THREE.MeshStandardMaterial({ color: '#24344d', roughness: 0.65 })
      );
      arenaFloor.scale.set(54, 1, 64);
      arenaFloor.position.set(0, -0.5, 0);
      arenaFloor.receiveShadow = true;
      modeGroup.add(arenaFloor);

      const grid = new THREE.GridHelper(54, 27, 0x3898ff, 0x334766);
      grid.position.set(0, 0.01, 0);
      modeGroup.add(grid);

      // 양끝 스폰 구역 마커 (남쪽 Z=+24 / 북쪽 Z=-24)
      const spawnMatA = new THREE.MeshStandardMaterial({ color: '#3898ff', emissive: '#1967e8', emissiveIntensity: 0.35 });
      const padA = new THREE.Mesh(sharedGeo.box, spawnMatA);
      padA.scale.set(7, 0.16, 5);
      padA.position.set(0, 0.08, 24);
      modeGroup.add(padA);

      const spawnMatB = new THREE.MeshStandardMaterial({ color: '#ff4d6d', emissive: '#e02d53', emissiveIntensity: 0.35 });
      const padB = new THREE.Mesh(sharedGeo.box, spawnMatB);
      padB.scale.set(7, 0.16, 5);
      padB.position.set(0, 0.08, -24);
      modeGroup.add(padB);

      // 맵 장애물(발로란트 스타일 엄폐물 배치)
      const obsMat = new THREE.MeshStandardMaterial({ color: '#3b82f6', roughness: 0.42 });
      const hiMat = new THREE.MeshStandardMaterial({ color: '#f59f00', roughness: 0.42 });
      const blocks = [
        [0, 1.5, 0, 7, 3.0, 2.2, obsMat],
        [-10, 1.3, 8, 4.5, 2.6, 2.0, obsMat],
        [10, 1.3, 8, 4.5, 2.6, 2.0, obsMat],
        [-10, 1.3, -8, 4.5, 2.6, 2.0, obsMat],
        [10, 1.3, -8, 4.5, 2.6, 2.0, obsMat],
        [0, 1.1, 13, 3.6, 2.2, 1.5, hiMat],
        [0, 1.1, -13, 3.6, 2.2, 1.5, hiMat]
      ];
      for (const [x, y, z, w, h, d, mat] of blocks) {
        const m = new THREE.Mesh(sharedGeo.box, mat);
        m.scale.set(w, h, d);
        m.position.set(x, y, z);
        m.castShadow = true;
        m.receiveShadow = true;
        modeGroup.add(m);
        duel.obstacles.push({ x, y, z, w, h, d });
      }

      duel.rivalRig = createCharacterMesh('#ff4d6d', '#1f2937', '#ffd43b', 'visor');
      duel.rivalRig.root.position.copy(duel.rivalPos);
      modeGroup.add(duel.rivalRig.root);
    }

    function shootDuelWeapon() {
      if (activeGame !== 'duel1v1' || isGameEnded || duel.fireCooldown > 0) return;
      const spec = DUEL_WEAPONS[duel.weapon] || DUEL_WEAPONS.vandal;
      duel.fireCooldown = spec.cooldown;

      const dir = new THREE.Vector3();
      camera.getWorldDirection(dir);
      const bMesh = new THREE.Mesh(sharedGeo.bullet, new THREE.MeshBasicMaterial({ color: spec.color }));
      bMesh.position.copy(camera.position).addScaledVector(dir, 1.2);
      modeGroup.add(bMesh);

      duel.bullets.push({
        mesh: bMesh,
        vel: dir.multiplyScalar(spec.speed),
        dmg: spec.dmg,
        life: 1.35
      });
    }

    function updateDuel1v1(dt, elapsed) {
      if (duel.fireCooldown > 0) duel.fireCooldown -= dt;

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const move = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      if (move.lengthSq() > 0.001) move.normalize();

      duel.vel.x = THREE.MathUtils.lerp(duel.vel.x, move.x * 12.2, Math.min(1, 16 * dt));
      duel.vel.z = THREE.MathUtils.lerp(duel.vel.z, move.z * 12.2, Math.min(1, 16 * dt));
      duel.vel.y -= 26 * dt;

      const nextX = THREE.MathUtils.clamp(duel.pos.x + duel.vel.x * dt, -24, 24);
      const nextZ = THREE.MathUtils.clamp(duel.pos.z + duel.vel.z * dt, -28, 28);

      // 장애물 측면 충돌 방지
      let blockedX = false;
      let blockedZ = false;
      for (const ob of duel.obstacles) {
        if (Math.abs(nextX - ob.x) < ob.w * 0.5 + 0.55 && Math.abs(duel.pos.z - ob.z) < ob.d * 0.5 + 0.55 && duel.pos.y - 2.2 < ob.h) {
          blockedX = true;
        }
        if (Math.abs(duel.pos.x - ob.x) < ob.w * 0.5 + 0.55 && Math.abs(nextZ - ob.z) < ob.d * 0.5 + 0.55 && duel.pos.y - 2.2 < ob.h) {
          blockedZ = true;
        }
      }
      if (!blockedX) duel.pos.x = nextX;
      if (!blockedZ) duel.pos.z = nextZ;

      duel.pos.y += duel.vel.y * dt;
      if (duel.pos.y <= 2.2) {
        duel.pos.y = 2.2;
        duel.vel.y = 0;
        duel.grounded = true;
      }

      camera.position.copy(duel.pos);
      const lookDir = new THREE.Vector3(
        -Math.sin(camYaw) * Math.cos(camPitch),
        Math.sin(camPitch),
        -Math.cos(camYaw) * Math.cos(camPitch)
      );
      camera.lookAt(camera.position.clone().add(lookDir));

      // 상대(실시간 연결된 친구가 있으면 그 위치 사용, 없으면 맵 양끝 구역 기반 스파링 봇 이동/사격)
      const nowMs = performance.now();
      const remoteEntries = Array.from(remotePlayers.values()).filter(r => r.mode === 'duel1v1' && (nowMs - r.lastSeen < 5000));
      if (remoteEntries.length > 0) {
        const peer = remoteEntries[0];
        duel.rivalPos.lerp(peer.pos, Math.min(1, 14 * dt));
        duel.rivalRig.root.position.copy(duel.rivalPos);
        duel.rivalRig.root.rotation.y = peer.yaw;
        animateCharacterLimbs(duel.rivalRig, peer.grounded, peer.speed, elapsed, dt);
      } else if (!isGameEnded) {
        duel.rivalPos.x = THREE.MathUtils.clamp(duel.rivalPos.x + duel.rivalVel.x * dt, -20, 20);
        if (Math.abs(duel.rivalPos.x) >= 20) duel.rivalVel.x *= -1;
        const toPlayer = new THREE.Vector3(duel.pos.x - duel.rivalPos.x, 0, duel.pos.z - duel.rivalPos.z);
        const dist = toPlayer.length();
        if (dist > 4.0) {
          toPlayer.divideScalar(dist);
          duel.rivalPos.z = THREE.MathUtils.clamp(duel.rivalPos.z + toPlayer.z * 2.6 * dt, -26, 26);
          duel.rivalRig.root.rotation.y = Math.atan2(toPlayer.x, toPlayer.z);
        }
        duel.rivalRig.root.position.copy(duel.rivalPos);
        animateCharacterLimbs(duel.rivalRig, true, 4.0, elapsed, dt);

        if (dist < 28 && Math.sin(elapsed * 2.2) > 0.93) {
          damageDuelTarget(false, 8 * dt);
        }
      }

      for (let i = duel.bullets.length - 1; i >= 0; i--) {
        const b = duel.bullets[i];
        b.life -= dt;
        b.mesh.position.addScaledVector(b.vel, dt);

        let hitObs = false;
        for (const ob of duel.obstacles) {
          if (Math.abs(b.mesh.position.x - ob.x) <= ob.w * 0.5 &&
              Math.abs(b.mesh.position.y - ob.y) <= ob.h * 0.5 &&
              Math.abs(b.mesh.position.z - ob.z) <= ob.d * 0.5) {
            hitObs = true;
            break;
          }
        }

        const rivalCenter = duel.rivalPos.clone().add(new THREE.Vector3(0, 1.8, 0));
        if (!hitObs && b.mesh.position.distanceToSquared(rivalCenter) < 2.8) {
          damageDuelTarget(true, b.dmg);
          modeGroup.remove(b.mesh);
          duel.bullets.splice(i, 1);
          continue;
        }

        if (hitObs || b.life <= 0) {
          modeGroup.remove(b.mesh);
          duel.bullets.splice(i, 1);
        }
      }

      const wSpec = DUEL_WEAPONS[duel.weapon] || DUEL_WEAPONS.vandal;
      statPills.innerHTML = `
        <div class="pill">⚔️ 스코어 <span class="val">${duel.myScore} : ${duel.oppScore} (목표 ${duel.targetScore})</span></div>
        <div class="pill">❤️ 체력 <span class="val">${Math.ceil(duel.hp)}</span></div>
        <div class="pill">🛡️ 갑옷 <span class="val">${Math.ceil(duel.armor)}</span></div>
        <div class="pill">🔫 무기 <span class="val">${wSpec.name}</span></div>
      `;
    }

    // =========================================================
    // 6. 블록 레이싱 타임어택 (3 스테이지/코스 고퀄리티 트랙)
    // =========================================================
    let racing = {
      char: null,
      pos: new THREE.Vector3(0, 0.7, 0),
      vel: new THREE.Vector3(),
      yaw: 0,
      grounded: false,
      jumps: 2,
      stage: 1,
      time: 0,
      pads: [],
      hurdles: [],
      stageGoals: []
    };

    function initRacing() {
      clearSceneMode();
      scene.background = new THREE.Color('#4dabf7');
      scene.fog = new THREE.FogExp2('#4dabf7', 0.005);
      isGameEnded = false;
      camYaw = 0;
      camPitch = 0.34;

      racing.pos.set(0, 0.7, 0);
      racing.vel.set(0, 0, 0);
      racing.yaw = 0;
      racing.grounded = false;
      racing.jumps = 2;
      racing.stage = 1;
      racing.time = 0;
      racing.pads = [];
      racing.hurdles = [];
      racing.stageGoals = [];

      const rc = getMyCharColors();
      racing.char = createCharacterMesh(rc.body, rc.pants, rc.head, rc.style);
      modeGroup.add(racing.char.root);

      const addTrack = (x, y, z, w, h, d, color) => {
        const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color, roughness: 0.5 }));
        m.scale.set(w, h, d);
        m.position.set(x, y, z);
        m.castShadow = true;
        m.receiveShadow = true;
        modeGroup.add(m);
      };

      const addBoost = (x, y, z) => {
        const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#20c997', emissive: '#12b886', emissiveIntensity: 0.45 }));
        m.scale.set(3.2, 0.25, 4.0);
        m.position.set(x, y + 0.15, z);
        modeGroup.add(m);
        racing.pads.push({ x, y, z, r: 2.5 });
      };

      const addHurdle = (x, y, z, w = 5.5) => {
        const m = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#ff5252', emissive: '#e03131', emissiveIntensity: 0.25 }));
        m.scale.set(w, 1.1, 0.8);
        m.position.set(x, y + 0.55, z);
        m.castShadow = true;
        modeGroup.add(m);
        racing.hurdles.push({ x, y, z, w });
      };

      // 스테이지 1: 네온 스타트 직선 코스
      addTrack(0, 0, -22, 12, 1.2, 46, '#334155');
      addBoost(0, 0.6, -16);
      addHurdle(0, 0.6, -30, 7.0);
      racing.stageGoals.push({ stage: 1, z: -44, nextSpawn: new THREE.Vector3(0, 1.2, -48) });

      // 스테이지 2: 스카이 점프 & 지그재그 부스트 코스
      addTrack(0, 0.6, -68, 13, 1.2, 46, '#1e3a8a');
      addBoost(-3.2, 1.2, -58);
      addHurdle(2.0, 1.2, -72, 6.5);
      addBoost(3.2, 1.2, -84);
      racing.stageGoals.push({ stage: 2, z: -90, nextSpawn: new THREE.Vector3(0, 1.8, -94) });

      // 스테이지 3: 터보 파이널 결승 트랙
      addTrack(0, 1.2, -114, 14, 1.2, 48, '#312e81');
      addBoost(0, 1.8, -104);
      addHurdle(-2.5, 1.8, -116, 6.0);
      addHurdle(2.5, 1.8, -126, 6.0);
      const goalBanner = new THREE.Mesh(sharedGeo.box, new THREE.MeshStandardMaterial({ color: '#ffd43b', emissive: '#fab005', emissiveIntensity: 0.4 }));
      goalBanner.scale.set(14, 0.4, 3.2);
      goalBanner.position.set(0, 1.9, -136);
      modeGroup.add(goalBanner);
      racing.stageGoals.push({ stage: 3, z: -136, isFinal: true });
    }

    function updateRacing(dt, elapsed) {
      if (!isGameEnded) racing.time += dt;

      let fIn = -joyVec.y + ((keys['KeyW'] || keys['ArrowUp']) ? 1 : 0) - ((keys['KeyS'] || keys['ArrowDown']) ? 1 : 0);
      let rIn = joyVec.x + ((keys['KeyD'] || keys['ArrowRight']) ? 1 : 0) - ((keys['KeyA'] || keys['ArrowLeft']) ? 1 : 0);

      const fwd = new THREE.Vector3(-Math.sin(camYaw), 0, -Math.cos(camYaw));
      const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
      const dir = new THREE.Vector3().addScaledVector(fwd, fIn).addScaledVector(right, rIn);
      const mag = Math.min(1, dir.length());
      if (dir.lengthSq() > 0.001) dir.normalize();

      const spd = 14.5 * (mag > 0.15 ? mag : 0);
      racing.vel.x = THREE.MathUtils.lerp(racing.vel.x, dir.x * spd, Math.min(1, 16 * dt));
      racing.vel.z = THREE.MathUtils.lerp(racing.vel.z, dir.z * spd, Math.min(1, 16 * dt));
      racing.vel.y -= 28 * dt;

      racing.pos.x = THREE.MathUtils.clamp(racing.pos.x + racing.vel.x * dt, -6.2, 6.2);
      racing.pos.y += racing.vel.y * dt;
      racing.pos.z += racing.vel.z * dt;

      const expectedFloorY = racing.stage === 1 ? 0.6 : (racing.stage === 2 ? 1.2 : 1.8);
      if (racing.pos.y <= expectedFloorY) {
        racing.pos.y = expectedFloorY;
        racing.vel.y = 0;
        racing.grounded = true;
        racing.jumps = 2;
      }

      for (const pad of racing.pads) {
        if (Math.hypot(racing.pos.x - pad.x, racing.pos.z - pad.z) < pad.r) {
          racing.pos.z -= 18 * dt;
          showToast('⚡ 터보 부스터 가속!');
        }
      }

      for (const h of racing.hurdles) {
        if (Math.abs(racing.pos.x - h.x) < h.w * 0.5 && Math.abs(racing.pos.z - h.z) < 0.7 && racing.pos.y - expectedFloorY < 1.0) {
          racing.pos.z += 3.2;
          showToast('🚧 허들에 걸렸어요! 점프로 뛰어넘으세요');
        }
      }

      for (const sg of racing.stageGoals) {
        if (sg.stage === racing.stage && racing.pos.z <= sg.z) {
          if (sg.isFinal && !isGameEnded) {
            isGameEnded = true;
            saveBest('racing_time', racing.time, true);
            openEndModal('🏁 3단계 레이싱 완주!', '모든 트랙과 허들을 돌파했습니다!', '완주 기록', `${racing.time.toFixed(1)}s`, '단계', '3 / 3 클리어');
            return;
          } else if (!sg.isFinal) {
            racing.stage = sg.stage + 1;
            racing.pos.copy(sg.nextSpawn);
            showToast(`🏎️ 스테이지 ${racing.stage} 트랙 진입!`);
          }
        }
      }

      if (mag > 0.15) racing.yaw = Math.atan2(dir.x, dir.z);
      racing.char.root.position.copy(racing.pos);
      racing.char.root.rotation.y = racing.yaw;
      racing.char.root.visible = !isFirstPerson;
      animateCharacterLimbs(racing.char, racing.grounded, Math.hypot(racing.vel.x, racing.vel.z), elapsed, dt);

      const target = new THREE.Vector3(racing.pos.x, racing.pos.y + 2.3, racing.pos.z);
      applyCameraPerspective(target, 10.5, racing.pos.y + 2.75);

      statPills.innerHTML = `
        <div class="pill">🏎️ 코스 <span class="val">${racing.stage} / 3</span></div>
        <div class="pill">⏱️ 기록 <span class="val">${racing.time.toFixed(1)}s</span></div>
        <div class="pill">📏 남은거리 <span class="val">${Math.max(0, Math.round(racing.pos.z + 136))}m</span></div>
      `;
    }

    function handleJumpAction() {
      if (activeGame === 'obby' && !isGameEnded && obby.jumps > 0) {
        obby.vel.y = obby.jumps === 2 ? 12.8 : 11.4;
        obby.jumps--;
        obby.grounded = false;
      } else if (activeGame === 'racing' && !isGameEnded && racing.jumps > 0) {
        racing.vel.y = racing.jumps === 2 ? 13.0 : 11.5;
        racing.jumps--;
        racing.grounded = false;
      } else if ((activeGame === 'shooter' || activeGame === 'duel1v1') && !isGameEnded) {
        if (activeGame === 'shooter' && shooter.grounded) {
          shooter.vel.y = 11.5;
          shooter.grounded = false;
        } else if (activeGame === 'duel1v1' && duel.grounded) {
          duel.vel.y = 11.5;
          duel.grounded = false;
        }
      } else if (activeGame === 'simulator' && !isGameEnded) {
        buyMagnetUpgrade();
      }
    }

    function startGameMode(mode) {
      activeGame = mode;
      isFirstPerson = (mode === 'shooter' || mode === 'duel1v1');
      updateCamViewButton();
      endModal.classList.remove('active');
      lobbyScreen.classList.add('hidden');
      gameHud.classList.add('active');
      touchControls.classList.add('active');
      hudGuide.classList.add('active');
      resetJoystick();

      const isAimMode = (mode === 'shooter' || mode === 'duel1v1');
      crosshair.classList.toggle('active', isAimMode);
      fireBtn.classList.toggle('active', isAimMode);
      const duelBar = document.getElementById('duel-loadout-bar');
      if (duelBar) duelBar.style.display = (mode === 'duel1v1') ? 'flex' : 'none';
      setTimeout(applyControlPositions, 0);

      if (mode === 'obby') {
        jumpBtn.innerHTML = '점프<br />2단';
        hudGuide.textContent = '화면 밀기 시점 · 왼쪽 스틱 이동 · 점프(2단 점프)';
        initObby();
      } else if (mode === 'shooter') {
        jumpBtn.innerHTML = '점프<br />↑';
        hudGuide.textContent = '화면 밀기 조준 · 발사/화면탭 사격 · 스틱 이동';
        initShooter();
      } else if (mode === 'survival') {
        jumpBtn.innerHTML = '정지<br />주의';
        hudGuide.textContent = '초록불에 스틱 전진 · 빨간불이 켜지면 멈추세요!';
        initSurvival();
      } else if (mode === 'simulator') {
        jumpBtn.innerHTML = '자석<br />강화';
        hudGuide.textContent = '화면 밀기 시점 · 스틱으로 젬 수집 · 우측 버튼으로 자석 강화';
        initSimulator();
      } else if (mode === 'duel1v1') {
        jumpBtn.innerHTML = '점프<br />↑';
        hudGuide.textContent = '1대1 5점 내기 · [1~4] 총기 · [G] 경갑/중갑 · 엄폐물 활용';
        initDuel1v1();
      } else if (mode === 'racing') {
        jumpBtn.innerHTML = '점프<br />2단';
        hudGuide.textContent = '3단계 레이싱 · 부스터 패드 가속 · 허들 점프 돌파';
        initRacing();
      }
    }

    function returnToLobby() {
      if (isLayoutEditing) setLayoutEditMode(false);
      activeGame = null;
      isGameEnded = false;
      clearRemoteRigsFromModeGroup();
      clearSceneMode();
      endModal.classList.remove('active');
      settingsPanel.classList.remove('open');
      gameHud.classList.remove('active');
      touchControls.classList.remove('active');
      hudGuide.classList.remove('active');
      crosshair.classList.remove('active');
      fireBtn.classList.remove('active');
      const duelBar = document.getElementById('duel-loadout-bar');
      if (duelBar) duelBar.style.display = 'none';
      lobbyScreen.classList.remove('hidden');
      renderBestSummary();
    }

    function saveBest(key, value, lowerBetter) {
      const prev = parseFloat(localStorage.getItem(key) || '');
      if (!Number.isFinite(prev) || (lowerBetter ? value < prev : value > prev)) {
        localStorage.setItem(key, String(value));
      }
    }

    function renderBestSummary() {
      const obbyT = localStorage.getItem('obby_time');
      const shootS = localStorage.getItem('shooter_score');
      const simG = localStorage.getItem('sim_gems');
      const parts = [];
      if (obbyT) parts.push(`오비 ${Number(obbyT).toFixed(1)}s`);
      if (shootS) parts.push(`슈터 ${shootS}점`);
      if (simG) parts.push(`젬 ${simG}개`);
      document.getElementById('best-record-summary').textContent =
        parts.length ? `최고 기록: ${parts.join(' · ')}` : '최고 기록이 자동으로 저장됩니다.';
    }

    document.querySelectorAll('.play-card-btn').forEach(btn => {
      btn.addEventListener('click', () => startGameMode(btn.dataset.game));
    });

    document.getElementById('back-lobby-btn').addEventListener('click', returnToLobby);
    document.getElementById('modal-lobby-btn').addEventListener('click', returnToLobby);
    document.getElementById('ingame-reset-btn').addEventListener('click', () => {
      if (activeGame) startGameMode(activeGame);
    });
    document.getElementById('modal-retry-btn').addEventListener('click', () => {
      if (activeGame) startGameMode(activeGame);
    });

    const copyInviteBtn = document.getElementById('copy-invite-btn');
    if (copyInviteBtn) copyInviteBtn.addEventListener('click', copyInviteLink);
    document.getElementById('ingame-invite-btn').addEventListener('click', copyInviteLink);
    document.getElementById('new-room-btn').addEventListener('click', createNewRoom);

    const toggleSettings = (e) => {
      e.stopPropagation();
      settingsPanel.classList.toggle('open');
    };
    document.getElementById('lobby-settings-btn').addEventListener('click', toggleSettings);
    document.getElementById('ingame-settings-btn').addEventListener('click', toggleSettings);

    yawSensSlider.addEventListener('input', (e) => applyYawSensitivity(e.target.value));
    pitchSensSlider.addEventListener('input', (e) => applyPitchSensitivity(e.target.value));
    document.querySelectorAll('.yaw-preset').forEach(btn => {
      btn.addEventListener('click', () => applyYawSensitivity(btn.dataset.val));
    });
    document.querySelectorAll('.pitch-preset').forEach(btn => {
      btn.addEventListener('click', () => applyPitchSensitivity(btn.dataset.val));
    });
    invertXBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      invertX = !invertX;
      applyInvertButtons();
    });
    invertYBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      invertY = !invertY;
      applyInvertButtons();
    });
    document.querySelectorAll('.duel-wep-btn').forEach(btn => {
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        duel.weapon = btn.dataset.wep;
        syncDuelLoadoutUI();
        showToast(`${(DUEL_WEAPONS[duel.weapon] || {}).name || duel.weapon} 장착`);
      });
    });
    const duelArmorBtn = document.getElementById('duel-armor-btn');
    if (duelArmorBtn) {
      duelArmorBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        applyDuelArmor(duel.armorTier === 'heavy' ? 'light' : 'heavy');
      });
    }
    document.querySelectorAll('.perf-preset').forEach(btn => {
      btn.addEventListener('click', () => applyPerformanceMode(btn.dataset.mode));
    });

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    const clock = new THREE.Clock();
    let netSyncAccum = 0;
    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;
      netSyncAccum += dt;

      if (activeGame === 'obby') updateObby(dt, elapsed);
      else if (activeGame === 'shooter') updateShooter(dt, elapsed);
      else if (activeGame === 'survival') updateSurvival(dt, elapsed);
      else if (activeGame === 'simulator') updateSimulator(dt, elapsed);
      else if (activeGame === 'duel1v1') updateDuel1v1(dt, elapsed);
      else if (activeGame === 'racing') updateRacing(dt, elapsed);

      if (activeGame) {
        updateRemotePlayers(dt, elapsed);
        renderer.render(scene, camera);
      }

      if (netSyncAccum >= 0.08) {
        netSyncAccum = 0;
        broadcastPlayerState();
        refreshRoomUI();
      }
    }

    window.__hubBooted = true;
    connectRoomChannel();
    renderBestSummary();
    animate();
  </script>
  <script>
    (function() {
      var DEFAULT_SB_URL = 'https://udxrdaczdvippxxzjwlo.supabase.co';
      var DEFAULT_SB_KEY = 'sb_publishable_yzzYqPH_0lEF507aJRdIFA_5EL9hdvA';
      function refreshSelectableTexts() {
        var uIn = document.getElementById('supabase-url-input');
        var kIn = document.getElementById('supabase-key-input');
        var uTxt = document.getElementById('drag-sb-url-text');
        var kTxt = document.getElementById('drag-sb-key-text');
        var linkTxt = document.getElementById('drag-invite-link-text');
        var codeEl = document.getElementById('room-code-display');

        var uVal = (uIn && uIn.value.trim()) ? uIn.value.trim() : DEFAULT_SB_URL;
        var kVal = (kIn && kIn.value.trim()) ? kIn.value.trim() : DEFAULT_SB_KEY;
        if (uTxt) uTxt.textContent = uVal;
        if (kTxt) kTxt.textContent = kVal;

        var rawCode = codeEl ? codeEl.textContent : '';
        var m = rawCode.match(/BLX-[A-Z0-9_-]+/i);
        var room = m ? m[0].toUpperCase() : 'BLX-ROOM';
        var base = window.location.href.split('#')[0].split('?')[0];
        if (linkTxt) {
          linkTxt.textContent = base + '?room=' + room + '#room=' + room;
        }
      }
      document.addEventListener('DOMContentLoaded', refreshSelectableTexts);
      document.addEventListener('input', refreshSelectableTexts);
      setInterval(refreshSelectableTexts, 600);
    })();
  </script>
</body>
</html>
