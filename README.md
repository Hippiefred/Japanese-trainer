<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sakura Nihongo Quest 🌸</title>
  <style>
    /* =====================================================================
       1. DESIGN TOKENS & BASE STYLES (Zero external dependencies!)
    ===================================================================== */
    :root {
      --bg-grad: linear-gradient(135deg, #fff1f5 0%, #fde8f4 35%, #e8eeff 75%, #fff7e6 100%);
      --card-bg: rgba(255, 255, 255, 0.86);
      --card-border: rgba(253, 164, 184, 0.55);
      --card-shadow: 0 10px 28px -10px rgba(244, 63, 107, 0.18), 0 4px 0 rgba(253, 164, 184, 0.35);
      --text-main: #2d1b36;
      --text-muted: #6e5270;
      --sakura: #f43f6b;
      --sakura-soft: #ffe4ec;
      --sakura-mid: #fb7192;
      --purple: #8b5cf6;
      --purple-soft: #f3e8ff;
      --amber: #f59e0b;
      --amber-soft: #fef3c7;
      --emerald: #10b981;
      --emerald-soft: #d1fae5;
      --sky: #0ea5e9;
      --sky-soft: #e0f2fe;
      --radius-lg: 24px;
      --radius-md: 16px;
      --radius-sm: 12px;
      --font-sans: "Hiragino Maru Gothic ProN", "Yu Gothic", "Meiryo", "Rounded Mplus 1c", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: var(--font-sans);
      background: var(--bg-grad);
      background-attachment: fixed;
      color: var(--text-main);
      min-height: 100vh;
      overflow-x: hidden;
      line-height: 1.45;
    }

    /* Floating Sakura Canvas */
    #sakura-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    .app-wrap {
      position: relative;
      z-index: 1;
      max-width: 1120px;
      margin: 0 auto;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    /* Cards */
    .card {
      background: var(--card-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 2px solid var(--card-border);
      border-radius: var(--radius-lg);
      box-shadow: var(--card-shadow);
      padding: 18px;
    }

    /* Buttons */
    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      background: none;
      color: inherit;
      transition: transform 0.12s ease, filter 0.15s ease, background 0.2s ease, border-color 0.2s ease;
    }
    button:active {
      transform: scale(0.95);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 16px;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.9rem;
      min-height: 42px;
    }
    .btn-primary {
      background: linear-gradient(135deg, #f43f6b, #a855f7);
      color: #fff;
      box-shadow: 0 4px 12px rgba(244, 63, 107, 0.3);
    }
    .btn-primary:hover { filter: brightness(1.08); }
    .btn-soft {
      background: var(--sakura-soft);
      color: var(--sakura);
      border: 2px solid rgba(244, 63, 107, 0.22);
    }
    .btn-soft:hover { background: #ffd1df; }
    .btn-emerald {
      background: var(--emerald);
      color: #fff;
      box-shadow: 0 4px 10px rgba(16, 185, 129, 0.28);
    }
    .btn-amber {
      background: linear-gradient(135deg, #fbbf24, #f97316);
      color: #fff;
      box-shadow: 0 4px 10px rgba(245, 158, 11, 0.3);
    }
    .btn-ghost {
      background: rgba(255, 255, 255, 0.75);
      border: 2px solid rgba(253, 164, 184, 0.45);
      color: var(--text-main);
    }
    .btn-danger {
      background: #fee2e2;
      color: #dc2626;
      border: 2px solid #fca5a5;
    }

    /* =====================================================================
       2. HEADER / DASHBOARD
    ===================================================================== */
    .header-card {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .mascot-area {
      display: flex;
      align-items: center;
      gap: 14px;
      flex: 1 1 300px;
      min-width: 0;
    }
    .mascot-box {
      position: relative;
      width: 78px;
      height: 78px;
      border-radius: 20px;
      background: linear-gradient(135deg, #ffc2d4, #ffe4ec, #fef3c7);
      border: 3px solid #fff;
      box-shadow: 0 6px 14px rgba(244, 63, 107, 0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      cursor: pointer;
    }
    .level-badge {
      position: absolute;
      bottom: -8px;
      right: -8px;
      background: linear-gradient(135deg, #fbbf24, #f97316);
      color: #fff;
      font-weight: 800;
      font-size: 0.72rem;
      padding: 2px 8px;
      border-radius: 999px;
      border: 2px solid #fff;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
    }
    .title-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    .app-title {
      font-size: 1.45rem;
      font-weight: 900;
      background: linear-gradient(90deg, #e11d52, #9333ea, #f59e0b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .rank-pill {
      font-size: 0.72rem;
      font-weight: 800;
      padding: 3px 10px;
      border-radius: 999px;
      background: var(--sakura-soft);
      color: var(--sakura);
      border: 1.5px solid rgba(244, 63, 107, 0.3);
    }
    .xp-wrap {
      margin-top: 6px;
      max-width: 320px;
    }
    .xp-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.74rem;
      font-weight: 800;
      color: var(--text-muted);
      margin-bottom: 3px;
    }
    .xp-track {
      width: 100%;
      height: 12px;
      background: #ffe4ec;
      border-radius: 999px;
      padding: 2px;
      border: 1.5px solid #fda4b8;
      overflow: hidden;
    }
    .xp-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, #fb7192, #a855f7, #fbbf24);
      transition: width 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      position: relative;
      overflow: hidden;
    }
    .xp-fill::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.6), transparent);
      transform: translateX(-100%);
      animation: shimmer 2.2s infinite;
    }
    @keyframes shimmer {
      100% { transform: translateX(100%); }
    }
    .mascot-speech {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-style: italic;
      font-weight: 600;
      margin-top: 4px;
    }

    .stats-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    .stat-pill {
      display: flex;
      align-items: center;
      gap: 7px;
      padding: 8px 12px;
      border-radius: 16px;
      border: 2px solid transparent;
      font-weight: 800;
      font-size: 0.82rem;
    }
    .stat-streak { background: #fff7ed; border-color: #fed7aa; color: #ea580c; }
    .stat-master { background: #ecfdf5; border-color: #a7f3d0; color: #059669; }
    .stat-trophy { background: #fefce8; border-color: #fde68a; color: #ca8a04; cursor: pointer; }
    .stat-label { font-size: 0.62rem; text-transform: uppercase; display: block; opacity: 0.8; line-height: 1; }
    .icon-btn {
      width: 42px;
      height: 42px;
      border-radius: 14px;
      background: rgba(255,255,255,0.85);
      border: 2px solid rgba(253, 164, 184, 0.5);
      font-size: 1.15rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Mascot Animations */
    .mascot-idle { animation: mascotIdle 3.2s ease-in-out infinite; }
    .mascot-cheer { animation: mascotCheer 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) 2; }
    .mascot-oops { animation: mascotShake 0.45s ease; }
    @keyframes mascotIdle {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-5px); }
    }
    @keyframes mascotCheer {
      0%, 100% { transform: translateY(0) scale(1) rotate(0deg); }
      40% { transform: translateY(-13px) scale(1.1) rotate(-7deg); }
      75% { transform: translateY(-8px) scale(1.06) rotate(7deg); }
    }
    @keyframes mascotShake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px) rotate(-5deg); }
      75% { transform: translateX(6px) rotate(5deg); }
    }

    /* =====================================================================
       3. TABS NAV
    ===================================================================== */
    .tabs-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }
    .tab-btn {
      padding: 12px 10px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.7);
      border: 2px solid rgba(253, 164, 184, 0.45);
      font-weight: 800;
      font-size: 0.92rem;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .tab-btn.active {
      background: linear-gradient(135deg, #f43f6b, #a855f7);
      color: #fff;
      border-color: transparent;
      box-shadow: 0 6px 16px rgba(244, 63, 107, 0.28);
    }

    .tab-panel { display: none; animation: fadeUp 0.25s ease; }
    .tab-panel.active { display: block; }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* =====================================================================
       4. KANA TRAINER
    ===================================================================== */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 16px;
    }
    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    .filter-pill {
      padding: 7px 14px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.82rem;
      background: rgba(255, 255, 255, 0.85);
      border: 2px solid rgba(253, 164, 184, 0.45);
      color: var(--text-muted);
    }
    .filter-pill.active {
      background: var(--sakura);
      color: #fff;
      border-color: var(--sakura);
    }

    .kana-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(92px, 1fr));
      gap: 10px;
    }
    .kana-card {
      position: relative;
      background: #fff;
      border: 2px solid #fecdd9;
      border-radius: 18px;
      padding: 12px 6px 10px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.14s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .kana-card:hover {
      transform: translateY(-3px);
      border-color: var(--sakura-mid);
      box-shadow: 0 8px 16px rgba(244, 63, 107, 0.14);
    }
    .kana-card.mastered {
      background: linear-gradient(135deg, #ecfdf5, #ffffff);
      border-color: #6ee7b7;
    }
    .kana-char {
      font-size: 2rem;
      font-weight: 800;
      color: var(--text-main);
      line-height: 1.15;
    }
    .kana-romaji {
      font-size: 0.82rem;
      font-weight: 800;
      color: var(--sakura);
      margin-top: 2px;
    }
    .kana-badge {
      position: absolute;
      top: 5px;
      right: 6px;
      font-size: 0.72rem;
    }
    .kana-type-tag {
      position: absolute;
      top: 6px;
      left: 7px;
      font-size: 0.6rem;
      font-weight: 800;
      color: #9ca3af;
    }

    /* Quick Quiz Box */
    .quiz-box {
      max-width: 560px;
      margin: 0 auto;
      text-align: center;
      padding: 18px;
      background: rgba(255, 255, 255, 0.92);
      border: 2px solid #fecdd9;
      border-radius: 22px;
    }
    .quiz-prompt-char {
      font-size: 4.5rem;
      font-weight: 900;
      color: var(--text-main);
      margin: 10px 0;
      line-height: 1.1;
    }
    .quiz-options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-top: 14px;
    }
    .quiz-opt {
      padding: 16px 12px;
      border-radius: 16px;
      background: #fff;
      border: 2.5px solid #fecdd9;
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--text-main);
    }
    .quiz-opt:hover { border-color: var(--sakura-mid); background: #fff5f8; }
    .quiz-opt.correct { background: #d1fae5; border-color: #10b981; color: #065f46; }
    .quiz-opt.wrong { background: #fee2e2; border-color: #ef4444; color: #991b1b; }
    .combo-badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      background: #fef3c7;
      color: #d97706;
      font-weight: 800;
      font-size: 0.78rem;
      border: 1.5px solid #fcd34d;
    }

    /* =====================================================================
       5. VOCAB FLASHCARDS (3D Flip)
    ===================================================================== */
    .flashcard-stage {
      perspective: 1200px;
      max-width: 500px;
      margin: 12px auto 16px;
    }
    .flashcard {
      position: relative;
      width: 100%;
      min-height: 270px;
      transform-style: preserve-3d;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
      cursor: pointer;
    }
    .flashcard.flipped { transform: rotateY(180deg); }
    .fc-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      border-radius: 26px;
      background: #fff;
      border: 3px solid #fda4b8;
      box-shadow: 0 12px 28px rgba(244, 63, 107, 0.16);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      text-align: center;
      gap: 8px;
    }
    .fc-back {
      transform: rotateY(180deg);
      background: linear-gradient(135deg, #fff5f8, #f5f3ff);
      border-color: #c4b5fd;
    }
    .fc-jp {
      font-size: 2.8rem;
      font-weight: 900;
      color: var(--text-main);
      line-height: 1.2;
    }
    .fc-furigana {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--purple);
    }
    .fc-romaji {
      font-size: 1rem;
      font-weight: 700;
      color: var(--sakura);
    }
    .fc-en {
      font-size: 1.8rem;
      font-weight: 900;
      color: #4c1d95;
    }
    .fc-cat {
      font-size: 0.72rem;
      font-weight: 800;
      padding: 3px 10px;
      border-radius: 999px;
      background: var(--sakura-soft);
      color: var(--sakura);
    }
    .fc-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin-bottom: 16px;
    }

    .custom-form {
      margin-top: 18px;
      padding-top: 16px;
      border-top: 2px dashed #fecdd9;
    }
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 8px;
      margin-top: 8px;
    }
    input, select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 12px;
      border: 2px solid #fecdd9;
      background: #fff;
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 700;
      color: var(--text-main);
      outline: none;
    }
    input:focus, select:focus {
      border-color: var(--sakura);
    }

    /* =====================================================================
       6. BOSS BATTLE (Kanji Slime)
    ===================================================================== */
    .boss-arena {
      max-width: 600px;
      margin: 0 auto;
      text-align: center;
    }
    .boss-hp-track {
      width: 100%;
      height: 18px;
      background: #fee2e2;
      border: 2px solid #fca5a5;
      border-radius: 999px;
      overflow: hidden;
      margin: 8px 0 4px;
    }
    .boss-hp-fill {
      height: 100%;
      background: linear-gradient(90deg, #ef4444, #f97316);
      transition: width 0.35s ease;
    }
    .slime-wrap {
      display: inline-block;
      margin: 8px 0;
      animation: slimeBounce 2.2s ease-in-out infinite;
    }
    .slime-hit {
      animation: slimeHit 0.4s ease !important;
    }
    @keyframes slimeBounce {
      0%, 100% { transform: scale(1, 1) translateY(0); }
      50% { transform: scale(1.06, 0.92) translateY(4px); }
    }
    @keyframes slimeHit {
      0% { transform: translateX(0) scale(1); filter: brightness(1); }
      25% { transform: translateX(-14px) scale(0.88); filter: brightness(2); }
      60% { transform: translateX(12px) scale(0.95); filter: hue-rotate(30deg); }
      100% { transform: translateX(0) scale(1); filter: brightness(1); }
    }

    /* =====================================================================
       7. COMIC POPUPS, BURST PARTICLES & MODALS
    ===================================================================== */
    .comic-popup {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      font-weight: 900;
      font-size: 1.5rem;
      color: #fde047;
      text-shadow: 2px 2px 0 #1e1b4b, -1px -1px 0 #1e1b4b, 1px -1px 0 #1e1b4b, -1px 1px 0 #1e1b4b, 0 4px 10px rgba(0,0,0,0.28);
      animation: comicFloat 1.05s cubic-bezier(0.22, 1, 0.36, 1) forwards;
      white-space: nowrap;
    }
    @keyframes comicFloat {
      0% { opacity: 0; transform: translate(-50%, 0) scale(0.5) rotate(-8deg); }
      20% { opacity: 1; transform: translate(-50%, -22px) scale(1.22) rotate(5deg); }
      50% { transform: translate(-50%, -44px) scale(1) rotate(-3deg); }
      100% { opacity: 0; transform: translate(-50%, -86px) scale(0.95) rotate(2deg); }
    }
    .burst-particle {
      position: fixed;
      pointer-events: none;
      z-index: 9998;
      font-size: 1.15rem;
      animation: burstMove 0.78s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    @keyframes burstMove {
      0% { opacity: 1; transform: translate(-50%, -50%) scale(0.6) rotate(0deg); }
      100% { opacity: 0; transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.25) rotate(var(--rot)); }
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(29, 14, 43, 0.55);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal-box {
      width: 100%;
      max-width: 440px;
      background: #fff;
      border-radius: 26px;
      border: 3px solid #fda4b8;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.25);
      padding: 22px;
      text-align: center;
      animation: modalPop 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    @keyframes modalPop {
      from { opacity: 0; transform: scale(0.8); }
      to { opacity: 1; transform: scale(1); }
    }
    .trophy-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin: 14px 0;
      text-align: center;
    }
    .trophy-item {
      padding: 12px 8px;
      border-radius: 16px;
      border: 2px solid #e5e7eb;
      background: #f9fafb;
      opacity: 0.5;
      filter: grayscale(1);
    }
    .trophy-item.unlocked {
      opacity: 1;
      filter: none;
      background: linear-gradient(135deg, #fefce8, #fff1f5);
      border-color: #fbbf24;
    }

    @media (max-width: 600px) {
      .tabs-bar { grid-template-columns: 1fr; }
      .quiz-options { grid-template-columns: 1fr; }
      .kana-char { font-size: 1.75rem; }
      .fc-jp { font-size: 2.2rem; }
    }
  </style>
</head>
<body>
  <canvas id="sakura-canvas"></canvas>

  <div class="app-wrap">
    <!-- DASHBOARD / PROGRESS HEADER -->
    <header class="card header-card">
      <div class="mascot-area">
        <div class="mascot-box mascot-idle" id="mascot-box" title="Click me for motivation!">
          <svg viewBox="0 0 100 100" width="66" height="66" aria-label="Kitsune-chan mascot">
            <path d="M22 44 L15 15 L40 30 Z" fill="#ffb6c9" stroke="#4c1d45" stroke-width="3" stroke-linejoin="round"/>
            <path d="M22 36 L19 21 L34 30 Z" fill="#fff0f5"/>
            <path d="M78 44 L85 15 L60 30 Z" fill="#ffb6c9" stroke="#4c1d45" stroke-width="3" stroke-linejoin="round"/>
            <path d="M78 36 L81 21 L66 30 Z" fill="#fff0f5"/>
            <circle cx="50" cy="56" r="32" fill="#fff7fa" stroke="#4c1d45" stroke-width="3"/>
            <path d="M35 30 Q50 18 65 30 Q50 38 35 30 Z" fill="#fb7192"/>
            <circle cx="50" cy="36" r="4" fill="#fbbf24" stroke="#4c1d45" stroke-width="1.5"/>
            <ellipse cx="29" cy="64" rx="6" ry="3.5" fill="#fda4b8" opacity="0.8"/>
            <ellipse cx="71" cy="64" rx="6" ry="3.5" fill="#fda4b8" opacity="0.8"/>
            <g id="mascot-eyes">
              <circle cx="36" cy="55" r="4.8" fill="#4c1d45"/>
              <circle cx="34.5" cy="53" r="1.8" fill="#fff"/>
              <circle cx="64" cy="55" r="4.8" fill="#4c1d45"/>
              <circle cx="62.5" cy="53" r="1.8" fill="#fff"/>
            </g>
            <path id="mascot-mouth" d="M44 65 Q50 71 56 65" fill="none" stroke="#4c1d45" stroke-width="3" stroke-linecap="round"/>
          </svg>
          <span class="level-badge" id="level-badge">LV.1</span>
        </div>

        <div style="min-width:0; flex:1;">
          <div class="title-row">
            <h1 class="app-title">Sakura Nihongo Quest</h1>
            <span class="rank-pill" id="rank-pill">Kana Sprout</span>
          </div>
          <div class="xp-wrap">
            <div class="xp-labels">
              <span>XP Progress</span>
              <span id="xp-text" style="color:var(--sakura);">0 / 100 XP</span>
            </div>
            <div class="xp-track">
              <div class="xp-fill" id="xp-fill"></div>
            </div>
          </div>
          <p class="mascot-speech" id="mascot-speech">"Ganbatte! Let's learn Japanese together!"</p>
        </div>
      </div>

      <div class="stats-row">
        <div class="stat-pill stat-streak">
          <span style="font-size:1.2rem;">🔥</span>
          <div>
            <span class="stat-label">Streak</span>
            <span id="streak-text">0 days</span>
          </div>
        </div>
        <div class="stat-pill stat-master">
          <span style="font-size:1.2rem;">🌸</span>
          <div>
            <span class="stat-label">Mastered</span>
            <span id="mastered-text">0</span>
          </div>
        </div>
        <button class="stat-pill stat-trophy" id="open-trophies-btn">
          <span style="font-size:1.2rem;">🏆</span>
          <div>
            <span class="stat-label">Trophies</span>
            <span id="trophy-text">0 / 6</span>
          </div>
        </button>
        <button class="icon-btn" id="sound-toggle-btn" title="Mute / Unmute audio">🔔</button>
        <button class="icon-btn" id="reset-open-btn" title="Reset progress">🗑️</button>
      </div>
    </header>

    <!-- NAVIGATION TABS -->
    <nav class="tabs-bar">
      <button class="tab-btn active" data-tab="kana">あ Kana Trainer</button>
      <button class="tab-btn" data-tab="vocab">🃏 Vocab Flashcards</button>
      <button class="tab-btn" data-tab="boss">⚔️ Kanji Slime Boss</button>
    </nav>

    <!-- TAB 1: KANA TRAINER -->
    <section class="card tab-panel active" id="panel-kana">
      <div class="toolbar">
        <div class="pill-group" id="kana-script-filters">
          <button class="filter-pill active" data-script="hiragana">Hiragana</button>
          <button class="filter-pill" data-script="katakana">Katakana</button>
          <button class="filter-pill" data-script="both">Both</button>
        </div>
        <div class="pill-group">
          <button class="btn btn-soft" id="toggle-kana-romaji">Romaji: ON</button>
          <button class="btn btn-primary" id="toggle-kana-quiz">⚡ Quick Quiz</button>
        </div>
      </div>

      <!-- Browse Grid -->
      <div id="kana-browse-view">
        <div class="kana-grid" id="kana-grid"></div>
      </div>

      <!-- Quick Quiz View -->
      <div id="kana-quiz-view" style="display:none;">
        <div class="quiz-box">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
            <span class="combo-badge" id="kana-combo-badge">Combo x1</span>
            <button class="filter-pill" id="kana-quiz-dir-btn">Kana → Romaji</button>
          </div>
          <p style="font-size:0.85rem; color:var(--text-muted); font-weight:700;" id="kana-quiz-subtitle">
            Pick the matching sound!
          </p>
          <div class="quiz-prompt-char" id="kana-quiz-prompt">あ</div>
          <button class="btn btn-soft" id="kana-quiz-speak-btn" style="padding:6px 12px; min-height:34px; font-size:0.82rem;">🔊 Hear Sound</button>
          <div class="quiz-options" id="kana-quiz-options"></div>
          <p id="kana-quiz-feedback" style="margin-top:12px; font-weight:800; min-height:22px; color:var(--sakura);"></p>
        </div>
      </div>
    </section>

    <!-- TAB 2: VOCAB & PHRASES FLASHCARDS -->
    <section class="card tab-panel" id="panel-vocab">
      <div class="toolbar">
        <div class="pill-group" id="vocab-cat-filters">
          <button class="filter-pill active" data-cat="All">All</button>
          <button class="filter-pill" data-cat="Greetings">Greetings</button>
          <button class="filter-pill" data-cat="Daily Life">Daily Life</button>
          <button class="filter-pill" data-cat="Anime & Fun">Anime & Fun</button>
          <button class="filter-pill" data-cat="Travel & Food">Travel & Food</button>
        </div>
        <div class="pill-group">
          <button class="btn btn-soft" id="toggle-furigana">Furigana: ON</button>
          <button class="btn btn-soft" id="toggle-vocab-romaji">Romaji: ON</button>
        </div>
      </div>

      <div style="text-align:center; font-size:0.82rem; font-weight:800; color:var(--text-muted);" id="fc-counter">
        Card 1 / 12 • Click card to flip
      </div>

      <div class="flashcard-stage">
        <div class="flashcard" id="flashcard">
          <div class="fc-face fc-front">
            <span class="fc-cat" id="fc-cat">Greetings</span>
            <div class="fc-furigana" id="fc-furigana">こんにちは</div>
            <div class="fc-jp" id="fc-jp">こんにちは</div>
            <div class="fc-romaji" id="fc-romaji">Konnichiwa</div>
            <span id="fc-mastered-tag" style="font-size:0.78rem; font-weight:800; color:var(--emerald);"></span>
          </div>
          <div class="fc-face fc-back">
            <span class="fc-cat">Meaning</span>
            <div class="fc-en" id="fc-en">Hello / Good afternoon</div>
            <div class="fc-romaji" id="fc-back-romaji">Konnichiwa</div>
            <div style="font-size:0.82rem; color:var(--text-muted); font-weight:700;" id="fc-note">Tap to flip back</div>
          </div>
        </div>
      </div>

      <div class="fc-actions">
        <button class="btn btn-ghost" id="fc-prev-btn">◀ Prev</button>
        <button class="btn btn-soft" id="fc-speak-btn">🔊 Speak</button>
        <button class="btn btn-amber" id="fc-learning-btn">🤔 Still Learning</button>
        <button class="btn btn-emerald" id="fc-gotit-btn">✨ Got It! (+20 XP)</button>
        <button class="btn btn-ghost" id="fc-next-btn">Next ▶</button>
      </div>

      <!-- Add Custom Flashcard -->
      <div class="custom-form">
        <h3 style="font-size:0.95rem; font-weight:800; color:var(--text-main);">➕ Add Custom Flashcard</h3>
        <form id="add-card-form" class="form-grid">
          <input id="c-jp" type="text" placeholder="Japanese (e.g., 猫)" required />
          <input id="c-furi" type="text" placeholder="Furigana (e.g., ねこ)" />
          <input id="c-romaji" type="text" placeholder="Romaji (e.g., Neko)" required />
          <input id="c-en" type="text" placeholder="English meaning (e.g., Cat)" required />
          <select id="c-cat">
            <option value="Greetings">Greetings</option>
            <option value="Daily Life">Daily Life</option>
            <option value="Anime & Fun">Anime & Fun</option>
            <option value="Travel & Food">Travel & Food</option>
          </select>
          <button type="submit" class="btn btn-primary">Save Card</button>
        </form>
      </div>
    </section>

    <!-- TAB 3: BOSS BATTLE -->
    <section class="card tab-panel" id="panel-boss">
      <div class="boss-arena">
        <h2 style="font-size:1.4rem; font-weight:900; color:#e11d52;">⚔️ Boss Battle: Kanji Slime</h2>
        <p style="font-size:0.86rem; color:var(--text-muted); font-weight:700;" id="boss-status-text">
          Answer 5 rapid-fire questions to defeat the slime and earn +150 bonus XP!
        </p>

        <div class="boss-hp-track">
          <div class="boss-hp-fill" id="boss-hp-fill" style="width:100%;"></div>
        </div>
        <div style="font-size:0.8rem; font-weight:800; color:#dc2626;" id="boss-hp-text">HP: 100 / 100</div>

        <!-- Cute SVG Kanji Slime Boss -->
        <div class="slime-wrap" id="boss-slime">
          <svg viewBox="0 0 180 140" width="160" height="125" aria-label="Kanji Slime Boss">
            <path d="M25 110 Q15 55 90 25 Q165 55 155 110 Q150 130 90 130 Q30 130 25 110 Z" fill="#a78bfa" stroke="#4c1d95" stroke-width="5"/>
            <ellipse cx="62" cy="52" rx="16" ry="8" fill="#ddd6fe" transform="rotate(-20 62 52)"/>
            <text x="90" y="65" text-anchor="middle" font-size="22" font-weight="900" fill="#fef08a" stroke="#4c1d95" stroke-width="1">漢</text>
            <circle cx="62" cy="88" r="7" fill="#1e1b4b"/>
            <circle cx="60" cy="85" r="2.5" fill="#fff"/>
            <circle cx="118" cy="88" r="7" fill="#1e1b4b"/>
            <circle cx="116" cy="85" r="2.5" fill="#fff"/>
            <ellipse cx="45" cy="96" rx="9" ry="5" fill="#f9a8d4" opacity="0.8"/>
            <ellipse cx="135" cy="96" rx="9" ry="5" fill="#f9a8d4" opacity="0.8"/>
            <path d="M78 99 Q90 109 102 99" fill="none" stroke="#1e1b4b" stroke-width="4" stroke-linecap="round"/>
          </svg>
        </div>

        <div id="boss-start-area">
          <button class="btn btn-primary" id="start-boss-btn" style="font-size:1.05rem; padding:14px 28px;">
            🔥 Start 5-Question Battle
          </button>
        </div>

        <div id="boss-quiz-area" style="display:none; text-align:center;">
          <div class="quiz-box" style="margin-top:8px;">
            <div style="font-size:0.78rem; font-weight:800; color:var(--purple);" id="boss-q-num">Question 1 / 5</div>
            <div style="font-size:0.85rem; font-weight:700; color:var(--text-muted); margin-top:4px;" id="boss-q-label">What does this mean?</div>
            <div class="quiz-prompt-char" id="boss-q-prompt" style="font-size:2.8rem;">あ</div>
            <div class="quiz-options" id="boss-q-options"></div>
            <p id="boss-feedback" style="margin-top:10px; font-weight:800; min-height:22px; color:var(--sakura);"></p>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- KANA DETAIL MODAL (Mnemonic + Stroke Hint + Pronunciation) -->
  <div class="modal-backdrop" id="kana-modal">
    <div class="modal-box">
      <div style="font-size:0.75rem; font-weight:800; color:var(--purple); text-transform:uppercase;" id="km-script">Hiragana</div>
      <div style="font-size:4.6rem; font-weight:900; line-height:1.1; margin:6px 0;" id="km-char">あ</div>
      <div style="font-size:1.4rem; font-weight:900; color:var(--sakura); margin-bottom:10px;" id="km-romaji">a</div>
      <div style="background:#fff5f8; border:2px solid #fecdd9; border-radius:16px; padding:12px; text-align:left; font-size:0.88rem; margin-bottom:14px;">
        <div><strong>✏️ Stroke hint:</strong> <span id="km-stroke"></span></div>
        <div style="margin-top:6px;"><strong>💡 Mnemonic:</strong> <span id="km-mnemonic"></span></div>
      </div>
      <div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center;">
        <button class="btn btn-soft" id="km-speak-btn">🔊 Pronounce</button>
        <button class="btn btn-emerald" id="km-master-btn">✓ Mark Mastered</button>
        <button class="btn btn-ghost" id="km-close-btn">Close</button>
      </div>
    </div>
  </div>

  <!-- TROPHIES MODAL -->
  <div class="modal-backdrop" id="trophies-modal">
    <div class="modal-box">
      <h3 style="font-size:1.35rem; font-weight:900;">🏆 Trophy Showcase</h3>
      <div class="trophy-grid" id="trophy-grid"></div>
      <button class="btn btn-primary" id="trophies-close-btn" style="width:100%;">Close</button>
    </div>
  </div>

  <!-- LEVEL UP MODAL -->
  <div class="modal-backdrop" id="levelup-modal">
    <div class="modal-box" style="border-color:#fbbf24;">
      <div style="display:inline-block; background:linear-gradient(135deg,#fbbf24,#f97316); color:#fff; font-weight:900; font-size:0.75rem; padding:4px 12px; border-radius:999px;">★ LEVEL UP! ★</div>
      <div style="font-size:3.5rem; margin:8px 0;">🎉</div>
      <h2 style="font-size:1.9rem; font-weight:900;" id="lu-title">Level 2!</h2>
      <p style="font-size:0.9rem; font-weight:700; color:var(--text-muted); margin:6px 0 14px;">
        New Rank: <strong id="lu-rank" style="color:var(--sakura);">Kana Explorer</strong>
      </p>
      <button class="btn btn-amber" id="lu-close-btn" style="width:100%;">YATTA! Keep Going 🚀</button>
    </div>
  </div>

  <!-- RESET CONFIRM MODAL (Never use confirm()!) -->
  <div class="modal-backdrop" id="reset-modal">
    <div class="modal-box">
      <h3 style="font-size:1.25rem; font-weight:900; color:#dc2626;">Reset all progress?</h3>
      <p style="font-size:0.88rem; color:var(--text-muted); margin:10px 0 18px;">
        This will clear your XP, level, streak, mastered kana/vocab, trophies, and custom flashcards.
      </p>
      <div style="display:flex; gap:10px; justify-content:center;">
        <button class="btn btn-ghost" id="reset-cancel-btn">Cancel</button>
        <button class="btn btn-danger" id="reset-confirm-btn">Yes, Reset</button>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. DATA: KANA, VOCAB STARTER DECK, RANKS, TROPHIES
    ========================================================================= */
    const STORAGE_KEY = 'sakura_nihongo_quest_v1';

    const HIRAGANA = [
      { ch: 'あ', ro: 'a', st: '3 strokes: horizontal, curved down, loop around.', mn: 'Looks like an apple with a leaf.' },
      { ch: 'い', ro: 'i', st: '2 strokes: left hook down, shorter right stroke.', mn: 'Two eels swimming side by side.' },
      { ch: 'う', ro: 'u', st: '2 strokes: top dash, big curved hook.', mn: 'Looks like a sideways "U".' },
      { ch: 'え', ro: 'e', st: '2 strokes: top dash, Z-like swoop.', mn: 'An exotic bird running fast.' },
      { ch: 'お', ro: 'o', st: '3 strokes: dash, loop down, small dot on right.', mn: 'A golfer swinging around a ball.' },
      { ch: 'か', ro: 'ka', st: '3 strokes: hook, diagonal cut, side tick.', mn: 'A sharp blade cutting a stick.' },
      { ch: 'き', ro: 'ki', st: '4 strokes: two bars, diagonal, curved base.', mn: 'Looks just like an old skeleton key.' },
      { ch: 'く', ro: 'ku', st: '1 stroke: sharp angle pointing left.', mn: 'A cuckoo bird beak.' },
      { ch: 'け', ro: 'ke', st: '3 strokes: left line, cross bar, curved right.', mn: 'A wooden keg standing upright.' },
      { ch: 'こ', ro: 'ko', st: '2 strokes: top curved line, bottom curved line.', mn: 'Two koi fish swimming.' },
      { ch: 'さ', ro: 'sa', st: '3 strokes: bar, diagonal, curved bottom.', mn: 'A friendly smile with a hat.' },
      { ch: 'し', ro: 'shi', st: '1 stroke: straight down then curve right.', mn: 'A hook for catching a "shi"-mp.' },
      { ch: 'す', ro: 'su', st: '2 strokes: top bar, vertical loop down.', mn: 'A gymnast doing a loop-de-loop.' },
      { ch: 'せ', ro: 'se', st: '3 strokes: horizontal, right tick, L-curve.', mn: 'Saying something from a mouth.' },
      { ch: 'そ', ro: 'so', st: '1 stroke: zig-zag top into a smooth C.', mn: 'A needle sewing a zigzag stitch.' },
      { ch: 'た', ro: 'ta', st: '4 strokes: cross bar, vertical, two small curves.', mn: 'Looks literally like the letters "ta".' },
      { ch: 'ち', ro: 'chi', st: '2 strokes: top bar, down into a wide curve.', mn: 'Looks like the number 5 (cheer!).' },
      { ch: 'つ', ro: 'tsu', st: '1 stroke: sweeping arc to the right.', mn: 'A giant tsunami wave.' },
      { ch: 'て', ro: 'te', st: '1 stroke: flat top then swoop into a C.', mn: 'A dog tail wagging.' },
      { ch: 'と', ro: 'to', st: '2 strokes: short diagonal, curved loop.', mn: 'A toe with a little thorn in it.' },
      { ch: 'な', ro: 'na', st: '4 strokes: cross, tick, curved loop.', mn: 'A nun praying with a cross.' },
      { ch: 'に', ro: 'ni', st: '3 strokes: left line, two small curves.', mn: 'A knee seen from the side.' },
      { ch: 'ぬ', ro: 'nu', st: '2 strokes: diagonal, big looping swirl.', mn: 'Tangled noodles on chopsticks.' },
      { ch: 'ね', ro: 'ne', st: '2 strokes: vertical line, zig-zag loop.', mn: 'A cat (neko) curling its tail.' },
      { ch: 'の', ro: 'no', st: '1 stroke: smooth spiral circle.', mn: 'Looks like a "No" sign.' }
    ];

    const KATAKANA = [
      { ch: 'ア', ro: 'a', st: '2 strokes: top hook right, curved drop.', mn: 'Looks like a capital axe or "A".' },
      { ch: 'イ', ro: 'i', st: '2 strokes: slanted stroke, vertical down.', mn: 'An easel standing up.' },
      { ch: 'ウ', ro: 'u', st: '3 strokes: top tick, left line, angled box.', mn: 'Angular version of Hiragana う.' },
      { ch: 'エ', ro: 'e', st: '3 strokes: top bar, center post, bottom bar.', mn: 'Looks like an elevator girder / "I".' },
      { ch: 'オ', ro: 'o', st: '3 strokes: cross, curved diagonal.', mn: 'An opera singer waving.' },
      { ch: 'カ', ro: 'ka', st: '2 strokes: sharp hook, diagonal cut.', mn: 'Sharper version of Hiragana か.' },
      { ch: 'キ', ro: 'ki', st: '3 strokes: two bars, slanted line.', mn: 'A simplified key.' },
      { ch: 'ク', ro: 'ku', st: '2 strokes: short slant, curved tail.', mn: 'A chef hat in profile.' },
      { ch: 'ケ', ro: 'ke', st: '3 strokes: slanted left, bar, curved drop.', mn: 'Looks like a tilted "K".' },
      { ch: 'コ', ro: 'ko', st: '2 strokes: top-right corner, bottom bar.', mn: 'Two corners of a box.' },
      { ch: 'サ', ro: 'sa', st: '3 strokes: cross bar, left tick, curved right.', mn: 'A wooden fence in the sand.' },
      { ch: 'シ', ro: 'shi', st: '3 strokes: two horizontal ticks, upward sweep.', mn: 'A winking smiley face (she!).' },
      { ch: 'ス', ro: 'su', st: '2 strokes: hook down-left, kicking leg right.', mn: 'A skier zooming down a slope.' },
      { ch: 'セ', ro: 'se', st: '2 strokes: angled hook, L-curve.', mn: 'Sharp version of Hiragana せ.' },
      { ch: 'ソ', ro: 'so', st: '2 strokes: top tick, steep drop left.', mn: 'One needle dropping down.' }
    ];

    const STARTER_VOCAB = [
      { id: 'v1', jp: 'こんにちは', furi: 'こんにちは', ro: 'Konnichiwa', en: 'Hello / Good afternoon', cat: 'Greetings' },
      { id: 'v2', jp: 'ありがとう', furi: 'ありがとう', ro: 'Arigatou', en: 'Thank you', cat: 'Greetings' },
      { id: 'v3', jp: 'おはよう', furi: 'おはよう', ro: 'Ohayou', en: 'Good morning', cat: 'Greetings' },
      { id: 'v4', jp: 'じゃあね', furi: 'じゃあね', ro: 'Jaa ne', en: 'See ya!', cat: 'Greetings' },
      { id: 'v5', jp: '水', furi: 'みず', ro: 'Mizu', en: 'Water', cat: 'Daily Life' },
      { id: 'v6', jp: '毎日', furi: 'まいにち', ro: 'Mainichi', en: 'Every day', cat: 'Daily Life' },
      { id: 'v7', jp: '勉強', furi: 'べんきょう', ro: 'Benkyou', en: 'Study', cat: 'Daily Life' },
      { id: 'v8', jp: 'すごい！', furi: 'すごい！', ro: 'Sugoi!', en: 'Amazing! / Awesome!', cat: 'Anime & Fun' },
      { id: 'v9', jp: '頑張って', furi: 'がんばって', ro: 'Ganbatte', en: 'Do your best!', cat: 'Anime & Fun' },
      { id: 'v10', jp: '可愛い', furi: 'かわいい', ro: 'Kawaii', en: 'Cute', cat: 'Anime & Fun' },
      { id: 'v11', jp: '美味しい', furi: 'おいしい', ro: 'Oishii', en: 'Delicious', cat: 'Travel & Food' },
      { id: 'v12', jp: '駅', furi: 'えき', ro: 'Eki', en: 'Train station', cat: 'Travel & Food' }
    ];

    const RANKS = [
      { level: 1, title: 'Kana Sprout' },
      { level: 2, title: 'Kana Explorer' },
      { level: 4, title: 'Sakura Scholar' },
      { level: 7, title: 'Shibuya Polyglot' },
      { level: 10, title: 'Nihongo Sensei' }
    ];

    const TROPHIES = [
      { id: 'first_xp', icon: '🌟', name: 'First Spark', desc: 'Earn your first XP' },
      { id: 'kana_5', icon: 'あ', name: 'Kana Learner', desc: 'Master 5 kana characters' },
      { id: 'vocab_5', icon: '🃏', name: 'Word Collector', desc: 'Master 5 vocab cards' },
      { id: 'boss_slayer', icon: '⚔️', name: 'Slime Slayer', desc: 'Defeat the Kanji Slime boss' },
      { id: 'combo_3', icon: '🔥', name: 'Combo Hero', desc: 'Reach a 3x quiz combo' },
      { id: 'level_3', icon: '👑', name: 'Rising Star', desc: 'Reach Level 3' }
    ];

    const POPUPS = ['SUGOI!', 'PERFECT!', 'YATTA!', 'SUBARASHII!', 'NICE!'];

    /* =========================================================================
       2. STATE & PERSISTENCE
    ========================================================================= */
    let state = {
      xp: 0,
      level: 1,
      streak: 0,
      lastActiveDate: null,
      soundOn: true,
      masteredKana: [],
      masteredVocab: [],
      customVocab: [],
      trophies: []
    };

    function saveState() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) state = { ...state, ...JSON.parse(raw) };
      } catch (e) {}
    }

    function touchStreak() {
      const today = new Date().toISOString().slice(0, 10);
      if (state.lastActiveDate === today) return;
      if (state.lastActiveDate) {
        const prev = new Date(state.lastActiveDate + 'T00:00:00');
        const curr = new Date(today + 'T00:00:00');
        const diff = Math.round((curr - prev) / (1000 * 60 * 60 * 24));
        state.streak = diff === 1 ? state.streak + 1 : 1;
      } else {
        state.streak = 1;
      }
      state.lastActiveDate = today;
    }

    function getAllVocab() {
      return [...STARTER_VOCAB, ...state.customVocab];
    }

    function xpNeeded(lvl) { return 100 + (lvl - 1) * 50; }
    function getRank(lvl) {
      let r = RANKS[0].title;
      for (const item of RANKS) if (lvl >= item.level) r = item.title;
      return r;
    }

    /* =========================================================================
       3. AUDIO (Web Audio API chimes & Web Speech API ja-JP)
    ========================================================================= */
    let audioCtx = null;
    function getCtx() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      return audioCtx;
    }

    function playChime() {
      if (!state.soundOn) return;
      const ctx = getCtx();
      if (!ctx) return;
      try {
        if (ctx.state === 'suspended') ctx.resume();
        const now = ctx.currentTime;
        [587.33, 880, 1174.66].forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, now + i * 0.05);
          gain.gain.setValueAtTime(0.08, now + i * 0.05);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.05 + 0.24);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + i * 0.05);
          osc.stop(now + i * 0.05 + 0.25);
        });
      } catch (e) {}
    }

    function playErrorTone() {
      if (!state.soundOn) return;
      const ctx = getCtx();
      if (!ctx) return;
      try {
        if (ctx.state === 'suspended') ctx.resume();
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.linearRampToValueAtTime(160, now + 0.2);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.25);
      } catch (e) {}
    }

    function playLevelUpFanfare() {
      if (!state.soundOn) return;
      const ctx = getCtx();
      if (!ctx) return;
      try {
        if (ctx.state === 'suspended') ctx.resume();
        const now = ctx.currentTime;
        [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, now + i * 0.085);
          gain.gain.setValueAtTime(0.11, now + i * 0.085);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.085 + 0.42);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + i * 0.085);
          osc.stop(now + i * 0.085 + 0.45);
        });
      } catch (e) {}
    }

    function speakJapanese(text) {
      if (!state.soundOn) return;
      try {
        if ('speechSynthesis' in window) {
          window.speechSynthesis.cancel();
          const u = new SpeechSynthesisUtterance(text);
          u.lang = 'ja-JP';
          u.rate = 0.88;
          window.speechSynthesis.speak(u);
        }
      } catch (e) {}
    }

    /* =========================================================================
       4. VISUAL REWARDS (Bursts, Comic Popups, Mascot Reactions)
    ========================================================================= */
    function spawnBurst(x, y) {
      const syms = ['✨', '🌸', '⭐', '💖', '✦'];
      for (let i = 0; i < 14; i++) {
        const el = document.createElement('span');
        el.className = 'burst-particle';
        el.textContent = syms[Math.floor(Math.random() * syms.length)];
        const angle = (Math.PI * 2 * i) / 14 + (Math.random() - 0.5) * 0.3;
        const dist = 42 + Math.random() * 64;
        el.style.left = x + 'px';
        el.style.top = y + 'px';
        el.style.setProperty('--dx', Math.cos(angle) * dist + 'px');
        el.style.setProperty('--dy', Math.sin(angle) * dist + 'px');
        el.style.setProperty('--rot', (Math.random() - 0.5) * 240 + 'deg');
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 800);
      }
    }

    function spawnPopup(x, y, text) {
      const el = document.createElement('div');
      el.className = 'comic-popup';
      el.style.left = x + 'px';
      el.style.top = (y - 14) + 'px';
      el.textContent = text;
      document.body.appendChild(el);
      setTimeout(() => el.remove(), 1100);
    }

    function reactMascot(type, msg) {
      const box = document.getElementById('mascot-box');
      const eyes = document.getElementById('mascot-eyes');
      const mouth = document.getElementById('mascot-mouth');
      document.getElementById('mascot-speech').textContent = `"${msg}"`;
      box.classList.remove('mascot-idle', 'mascot-cheer', 'mascot-oops');
      void box.offsetWidth;

      if (type === 'happy') {
        box.classList.add('mascot-cheer');
        eyes.innerHTML = `<path d="M30 56 Q36 49 42 56" fill="none" stroke="#4c1d45" stroke-width="3.2" stroke-linecap="round"/><path d="M58 56 Q64 49 70 56" fill="none" stroke="#4c1d45" stroke-width="3.2" stroke-linecap="round"/>`;
        mouth.setAttribute('d', 'M42 64 Q50 74 58 64');
      } else {
        box.classList.add('mascot-oops');
        eyes.innerHTML = `<path d="M31 51 L41 59 M41 51 L31 59" stroke="#4c1d45" stroke-width="3" stroke-linecap="round"/><path d="M59 51 L69 59 M69 51 L59 59" stroke="#4c1d45" stroke-width="3" stroke-linecap="round"/>`;
        mouth.setAttribute('d', 'M44 69 Q50 63 56 69');
      }

      setTimeout(() => {
        box.classList.remove('mascot-cheer', 'mascot-oops');
        box.classList.add('mascot-idle');
        eyes.innerHTML = `<circle cx="36" cy="55" r="4.8" fill="#4c1d45"/><circle cx="34.5" cy="53" r="1.8" fill="#fff"/><circle cx="64" cy="55" r="4.8" fill="#4c1d45"/><circle cx="62.5" cy="53" r="1.8" fill="#fff"/>`;
        mouth.setAttribute('d', 'M44 65 Q50 71 56 65');
      }, 1300);
    }

    function unlockTrophy(id) {
      if (!state.trophies.includes(id)) {
        state.trophies.push(id);
        reactMascot('happy', 'WHOA! You unlocked a new trophy!');
      }
    }

    function grantXP(amount, x, y, customLabel) {
      touchStreak();
      state.xp += amount;
      unlockTrophy('first_xp');
      if (state.masteredKana.length >= 5) unlockTrophy('kana_5');
      if (state.masteredVocab.length >= 5) unlockTrophy('vocab_5');

      let leveledUp = false;
      while (state.xp >= xpNeeded(state.level)) {
        state.xp -= xpNeeded(state.level);
        state.level += 1;
        leveledUp = true;
      }
      if (state.level >= 3) unlockTrophy('level_3');

      if (x != null && y != null) {
        spawnBurst(x, y);
        const phrase = customLabel || POPUPS[Math.floor(Math.random() * POPUPS.length)];
        spawnPopup(x, y, `${phrase} +${amount} XP`);
      }

      saveState();
      renderHeader();

      if (leveledUp) {
        playLevelUpFanfare();
        document.getElementById('lu-title').textContent = `Level ${state.level}!`;
        document.getElementById('lu-rank').textContent = getRank(state.level);
        document.getElementById('levelup-modal').classList.add('open');
      }
    }

    /* =========================================================================
       5. RENDER HEADER & TROPHIES
    ========================================================================= */
    function renderHeader() {
      const need = xpNeeded(state.level);
      const pct = Math.min(100, Math.round((state.xp / need) * 100));
      document.getElementById('level-badge').textContent = `LV.${state.level}`;
      document.getElementById('rank-pill').textContent = getRank(state.level);
      document.getElementById('xp-text').textContent = `${state.xp} / ${need} XP`;
      document.getElementById('xp-fill').style.width = `${pct}%`;
      document.getElementById('streak-text').textContent = `${state.streak} day${state.streak === 1 ? '' : 's'}`;
      document.getElementById('mastered-text').textContent = state.masteredKana.length + state.masteredVocab.length;
      document.getElementById('trophy-text').textContent = `${state.trophies.length} / ${TROPHIES.length}`;
      document.getElementById('sound-toggle-btn').textContent = state.soundOn ? '🔔' : '🔕';
    }

    function renderTrophies() {
      const grid = document.getElementById('trophy-grid');
      grid.innerHTML = '';
      TROPHIES.forEach(t => {
        const div = document.createElement('div');
        div.className = 'trophy-item' + (state.trophies.includes(t.id) ? ' unlocked' : '');
        div.innerHTML = `<div style="font-size:1.8rem;">${t.icon}</div><div style="font-weight:900;font-size:0.84rem;">${t.name}</div><div style="font-size:0.72rem;color:#6b7280;">${t.desc}</div>`;
        grid.appendChild(div);
      });
    }

    /* =========================================================================
       6. KANA TRAINER + QUIZ
    ========================================================================= */
    let kanaScript = 'hiragana';
    let showKanaRomaji = true;
    let kanaQuizMode = false;
    let kanaQuizDir = 'k2r'; // k2r or r2k
    let kanaCombo = 1;
    let currentKanaItem = null;
    let activeModalKana = null;

    function getActiveKanaList() {
      if (kanaScript === 'hiragana') return HIRAGANA.map(k => ({ ...k, type: 'H' }));
      if (kanaScript === 'katakana') return KATAKANA.map(k => ({ ...k, type: 'K' }));
      return [...HIRAGANA.map(k => ({ ...k, type: 'H' })), ...KATAKANA.map(k => ({ ...k, type: 'K' }))];
    }

    function renderKanaGrid() {
      const grid = document.getElementById('kana-grid');
      grid.innerHTML = '';
      getActiveKanaList().forEach(item => {
        const isMastered = state.masteredKana.includes(item.ch);
        const card = document.createElement('div');
        card.className = 'kana-card' + (isMastered ? ' mastered' : '');
        card.innerHTML = `
          <span class="kana-type-tag">${item.type}</span>
          ${isMastered ? '<span class="kana-badge">⭐</span>' : ''}
          <div class="kana-char">${item.ch}</div>
          ${showKanaRomaji ? `<div class="kana-romaji">${item.ro}</div>` : ''}
        `;
        card.onclick = () => openKanaModal(item);
        grid.appendChild(card);
      });
    }

    function openKanaModal(item) {
      activeModalKana = item;
      document.getElementById('km-script').textContent = item.type === 'H' ? 'Hiragana' : 'Katakana';
      document.getElementById('km-char').textContent = item.ch;
      document.getElementById('km-romaji').textContent = item.ro;
      document.getElementById('km-stroke').textContent = item.st;
      document.getElementById('km-mnemonic').textContent = item.mn;
      const isMastered = state.masteredKana.includes(item.ch);
      document.getElementById('km-master-btn').textContent = isMastered ? '★ Mastered!' : '✓ Mark Mastered (+15 XP)';
      document.getElementById('kana-modal').classList.add('open');
      speakJapanese(item.ch);
    }

    function loadKanaQuizQuestion() {
      const list = getActiveKanaList();
      currentKanaItem = list[Math.floor(Math.random() * list.length)];
      const distractors = [];
      while (distractors.length < 3) {
        const pick = list[Math.floor(Math.random() * list.length)];
        if (pick.ch !== currentKanaItem.ch && !distractors.some(d => d.ro === pick.ro)) {
          distractors.push(pick);
        }
      }
      const opts = [currentKanaItem, ...distractors].sort(() => Math.random() - 0.5);

      document.getElementById('kana-combo-badge').textContent = `Combo x${kanaCombo}`;
      document.getElementById('kana-quiz-feedback').textContent = '';
      document.getElementById('kana-quiz-prompt').textContent = kanaQuizDir === 'k2r' ? currentKanaItem.ch : currentKanaItem.ro;
      document.getElementById('kana-quiz-subtitle').textContent = kanaQuizDir === 'k2r' ? 'Pick the matching Romaji!' : 'Pick the matching Kana!';

      const optWrap = document.getElementById('kana-quiz-options');
      optWrap.innerHTML = '';
      opts.forEach(opt => {
        const btn = document.createElement('button');
        btn.className = 'quiz-opt';
        btn.textContent = kanaQuizDir === 'k2r' ? opt.ro : opt.ch;
        btn.onclick = (e) => {
          const allBtns = optWrap.querySelectorAll('button');
          allBtns.forEach(b => b.disabled = true);
          const rect = btn.getBoundingClientRect();
          if (opt.ch === currentKanaItem.ch) {
            btn.classList.add('correct');
            playChime();
            const xp = 10 * kanaCombo;
            if (kanaCombo >= 3) unlockTrophy('combo_3');
            kanaCombo = Math.min(5, kanaCombo + 1);
            grantXP(xp, rect.left + rect.width / 2, rect.top + rect.height / 2);
            reactMascot('happy', 'SUGOI! You nailed it!');
            document.getElementById('kana-quiz-feedback').textContent = `Correct! ${currentKanaItem.ch} = ${currentKanaItem.ro}`;
            setTimeout(loadKanaQuizQuestion, 900);
          } else {
            btn.classList.add('wrong');
            playErrorTone();
            kanaCombo = 1;
            reactMascot('oops', `Oops! ${currentKanaItem.ch} is "${currentKanaItem.ro}".`);
            document.getElementById('kana-quiz-feedback').textContent = `Close! ${currentKanaItem.ch} = ${currentKanaItem.ro}`;
            setTimeout(loadKanaQuizQuestion, 1300);
          }
        };
        optWrap.appendChild(btn);
      });
    }

    /* =========================================================================
       7. VOCAB FLASHCARDS
    ========================================================================= */
    let vocabCat = 'All';
    let vocabIndex = 0;
    let showFuri = true;
    let showVocabRomaji = true;

    function getFilteredVocab() {
      const all = getAllVocab();
      return vocabCat === 'All' ? all : all.filter(v => v.cat === vocabCat);
    }

    function renderFlashcard() {
      const list = getFilteredVocab();
      if (list.length === 0) return;
      if (vocabIndex >= list.length) vocabIndex = 0;
      if (vocabIndex < 0) vocabIndex = list.length - 1;
      const card = list[vocabIndex];
      const mastered = state.masteredVocab.includes(card.id);

      document.getElementById('flashcard').classList.remove('flipped');
      document.getElementById('fc-counter').textContent = `Card ${vocabIndex + 1} / ${list.length} • Click card to flip`;
      document.getElementById('fc-cat').textContent = card.cat;
      document.getElementById('fc-jp').textContent = card.jp;
      document.getElementById('fc-furigana').textContent = showFuri && card.furi && card.furi !== card.jp ? card.furi : '';
      document.getElementById('fc-romaji').textContent = showVocabRomaji ? card.ro : '';
      document.getElementById('fc-en').textContent = card.en;
      document.getElementById('fc-back-romaji').textContent = showVocabRomaji ? card.ro : '';
      document.getElementById('fc-mastered-tag').textContent = mastered ? '★ Mastered!' : '';
    }

    /* =========================================================================
       8. BOSS BATTLE (5-Question Rapid Fire vs Kanji Slime)
    ========================================================================= */
    let bossHP = 100;
    let bossQIdx = 0;
    let bossCorrect = 0;
    let bossQuestions = [];

    function startBossBattle() {
      bossHP = 100;
      bossQIdx = 0;
      bossCorrect = 0;
      updateBossUI();

      // Build 5 mixed questions (Kana + Vocab)
      const allV = getAllVocab();
      const pool = [
        ...HIRAGANA.slice(0, 12).map(k => ({
          label: 'What sound is this Hiragana?',
          prompt: k.ch,
          answer: k.ro,
          choices: HIRAGANA.slice(0, 12).map(x => x.ro)
        })),
        ...allV.map(v => ({
          label: 'What does this word mean?',
          prompt: v.jp,
          answer: v.en,
          choices: allV.map(x => x.en)
        }))
      ];

      bossQuestions = pool.sort(() => Math.random() - 0.5).slice(0, 5);
      document.getElementById('boss-start-area').style.display = 'none';
      document.getElementById('boss-quiz-area').style.display = 'block';
      document.getElementById('boss-status-text').textContent = 'Strike the Kanji Slime with correct answers!';
      loadBossQuestion();
    }

    function updateBossUI() {
      document.getElementById('boss-hp-fill').style.width = `${Math.max(0, bossHP)}%`;
      document.getElementById('boss-hp-text').textContent = `HP: ${Math.max(0, bossHP)} / 100`;
    }

    function loadBossQuestion() {
      if (bossQIdx >= 5) {
        finishBossBattle();
        return;
      }
      const q = bossQuestions[bossQIdx];
      document.getElementById('boss-q-num').textContent = `Question ${bossQIdx + 1} / 5`;
      document.getElementById('boss-q-label').textContent = q.label;
      document.getElementById('boss-q-prompt').textContent = q.prompt;
      document.getElementById('boss-feedback').textContent = '';

      const opts = [q.answer];
      const pool = q.choices.filter(c => c !== q.answer).sort(() => Math.random() - 0.5);
      for (const c of pool) {
        if (opts.length >= 4) break;
        if (!opts.includes(c)) opts.push(c);
      }
      opts.sort(() => Math.random() - 0.5);

      const wrap = document.getElementById('boss-q-options');
      wrap.innerHTML = '';
      opts.forEach(opt => {
        const btn = document.createElement('button');
        btn.className = 'quiz-opt';
        btn.style.fontSize = '1rem';
        btn.textContent = opt;
        btn.onclick = () => {
          wrap.querySelectorAll('button').forEach(b => b.disabled = true);
          const rect = btn.getBoundingClientRect();
          if (opt === q.answer) {
            btn.classList.add('correct');
            bossCorrect += 1;
            bossHP = Math.max(0, bossHP - 20);
            updateBossUI();
            const slime = document.getElementById('boss-slime');
            slime.classList.remove('slime-hit');
            void slime.offsetWidth;
            slime.classList.add('slime-hit');
            playChime();
            grantXP(20, rect.left + rect.width / 2, rect.top, 'CRITICAL HIT!');
            reactMascot('happy', 'BAM! Direct hit on the Kanji Slime!');
            document.getElementById('boss-feedback').textContent = 'Direct Hit! -20 Boss HP!';
          } else {
            btn.classList.add('wrong');
            playErrorTone();
            reactMascot('oops', `Blocked! Correct answer: ${q.answer}`);
            document.getElementById('boss-feedback').textContent = `Missed! Answer: ${q.answer}`;
          }
          bossQIdx += 1;
          setTimeout(loadBossQuestion, 1000);
        };
        wrap.appendChild(btn);
      });
    }

    function finishBossBattle() {
      document.getElementById('boss-quiz-area').style.display = 'none';
      document.getElementById('boss-start-area').style.display = 'block';
      document.getElementById('start-boss-btn').textContent = '🔁 Battle Again';

      if (bossHP === 0) {
        unlockTrophy('boss_slayer');
        playLevelUpFanfare();
        const rect = document.getElementById('boss-slime').getBoundingClientRect();
        grantXP(150, rect.left + rect.width / 2, rect.top + 40, 'BOSS DEFEATED!');
        document.getElementById('boss-status-text').textContent = '🎉 VICTORY! You defeated the Kanji Slime and earned +150 bonus XP!';
      } else {
        document.getElementById('boss-status-text').textContent = `Battle finished! You got ${bossCorrect}/5 right. Try again to defeat the slime!`;
      }
    }

    /* =========================================================================
       9. SAKURA PETALS CANVAS
    ========================================================================= */
    function initSakura() {
      const canvas = document.getElementById('sakura-canvas');
      const ctx = canvas.getContext('2d');
      let w = canvas.width = window.innerWidth;
      let h = canvas.height = window.innerHeight;
      window.addEventListener('resize', () => {
        w = canvas.width = window.innerWidth;
        h = canvas.height = window.innerHeight;
      });
      const petals = Array.from({ length: 22 }, () => ({
        x: Math.random() * w,
        y: Math.random() * h,
        r: 4 + Math.random() * 5,
        vx: -0.4 - Math.random() * 0.5,
        vy: 0.7 + Math.random() * 0.9,
        rot: Math.random() * Math.PI * 2,
        vr: (Math.random() - 0.5) * 0.03
      }));
      function loop() {
        ctx.clearRect(0, 0, w, h);
        petals.forEach(p => {
          p.x += p.vx + Math.sin(p.y * 0.01) * 0.35;
          p.y += p.vy;
          p.rot += p.vr;
          if (p.y > h + 12) { p.y = -12; p.x = Math.random() * w; }
          if (p.x < -12) p.x = w + 12;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.globalAlpha = 0.45;
          ctx.fillStyle = '#fb7192';
          ctx.beginPath();
          ctx.ellipse(0, 0, p.r, p.r * 0.58, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        });
        requestAnimationFrame(loop);
      }
      loop();
    }

    /* =========================================================================
       10. EVENT BINDING & BOOT
    ========================================================================= */
    function bindEvents() {
      // Tabs
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.onclick = () => {
          document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
          document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
          btn.classList.add('active');
          document.getElementById('panel-' + btn.dataset.tab).classList.add('active');
        };
      });

      // Header controls
      document.getElementById('mascot-box').onclick = () => {
        const lines = ['Yatta! You are doing great!', 'Every kana brings you closer to fluency!', 'Try the Boss Battle when ready!'];
        reactMascot('happy', lines[Math.floor(Math.random() * lines.length)]);
      };
      document.getElementById('sound-toggle-btn').onclick = () => {
        state.soundOn = !state.soundOn;
        saveState();
        renderHeader();
      };
      document.getElementById('open-trophies-btn').onclick = () => {
        renderTrophies();
        document.getElementById('trophies-modal').classList.add('open');
      };
      document.getElementById('trophies-close-btn').onclick = () => document.getElementById('trophies-modal').classList.remove('open');
      document.getElementById('lu-close-btn').onclick = () => document.getElementById('levelup-modal').classList.remove('open');
      document.getElementById('reset-open-btn').onclick = () => document.getElementById('reset-modal').classList.add('open');
      document.getElementById('reset-cancel-btn').onclick = () => document.getElementById('reset-modal').classList.remove('open');
      document.getElementById('reset-confirm-btn').onclick = () => {
        localStorage.removeItem(STORAGE_KEY);
        location.reload();
      };

      // Kana Controls
      document.querySelectorAll('#kana-script-filters .filter-pill').forEach(btn => {
        btn.onclick = () => {
          document.querySelectorAll('#kana-script-filters .filter-pill').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          kanaScript = btn.dataset.script;
          if (kanaQuizMode) loadKanaQuizQuestion();
          else renderKanaGrid();
        };
      });
      document.getElementById('toggle-kana-romaji').onclick = (e) => {
        showKanaRomaji = !showKanaRomaji;
        e.target.textContent = `Romaji: ${showKanaRomaji ? 'ON' : 'OFF'}`;
        renderKanaGrid();
      };
      document.getElementById('toggle-kana-quiz').onclick = (e) => {
        kanaQuizMode = !kanaQuizMode;
        document.getElementById('kana-browse-view').style.display = kanaQuizMode ? 'none' : 'block';
        document.getElementById('kana-quiz-view').style.display = kanaQuizMode ? 'block' : 'none';
        e.target.textContent = kanaQuizMode ? '← Back to Grid' : '⚡ Quick Quiz';
        if (kanaQuizMode) loadKanaQuizQuestion();
        else renderKanaGrid();
      };
      document.getElementById('kana-quiz-dir-btn').onclick = (e) => {
        kanaQuizDir = kanaQuizDir === 'k2r' ? 'r2k' : 'k2r';
        e.target.textContent = kanaQuizDir === 'k2r' ? 'Kana → Romaji' : 'Romaji → Kana';
        loadKanaQuizQuestion();
      };
      document.getElementById('kana-quiz-speak-btn').onclick = () => {
        if (currentKanaItem) speakJapanese(currentKanaItem.ch);
      };

      // Kana Modal
      document.getElementById('km-speak-btn').onclick = () => { if (activeModalKana) speakJapanese(activeModalKana.ch); };
      document.getElementById('km-close-btn').onclick = () => document.getElementById('kana-modal').classList.remove('open');
      document.getElementById('km-master-btn').onclick = (e) => {
        if (!activeModalKana) return;
        const ch = activeModalKana.ch;
        const rect = e.target.getBoundingClientRect();
        if (!state.masteredKana.includes(ch)) {
          state.masteredKana.push(ch);
          playChime();
          grantXP(15, rect.left + rect.width / 2, rect.top, 'MASTERED!');
          e.target.textContent = '★ Mastered!';
        } else {
          state.masteredKana = state.masteredKana.filter(c => c !== ch);
          saveState();
          renderHeader();
          e.target.textContent = '✓ Mark Mastered (+15 XP)';
        }
        renderKanaGrid();
      };

      // Vocab Controls
      document.querySelectorAll('#vocab-cat-filters .filter-pill').forEach(btn => {
        btn.onclick = () => {
          document.querySelectorAll('#vocab-cat-filters .filter-pill').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          vocabCat = btn.dataset.cat;
          vocabIndex = 0;
          renderFlashcard();
        };
      });
      document.getElementById('toggle-furigana').onclick = (e) => {
        showFuri = !showFuri;
        e.target.textContent = `Furigana: ${showFuri ? 'ON' : 'OFF'}`;
        renderFlashcard();
      };
      document.getElementById('toggle-vocab-romaji').onclick = (e) => {
        showVocabRomaji = !showVocabRomaji;
        e.target.textContent = `Romaji: ${showVocabRomaji ? 'ON' : 'OFF'}`;
        renderFlashcard();
      };
      document.getElementById('flashcard').onclick = () => document.getElementById('flashcard').classList.toggle('flipped');
      document.getElementById('fc-prev-btn').onclick = () => { vocabIndex--; renderFlashcard(); };
      document.getElementById('fc-next-btn').onclick = () => { vocabIndex++; renderFlashcard(); };
      document.getElementById('fc-speak-btn').onclick = () => {
        const list = getFilteredVocab();
        if (list[vocabIndex]) speakJapanese(list[vocabIndex].jp);
      };
      document.getElementById('fc-learning-btn').onclick = () => {
        vocabIndex++;
        reactMascot('happy', 'No worries! Review makes it stick!');
        renderFlashcard();
      };
      document.getElementById('fc-gotit-btn').onclick = (e) => {
        const list = getFilteredVocab();
        const card = list[vocabIndex];
        if (!card) return;
        const rect = e.target.getBoundingClientRect();
        playChime();
        if (!state.masteredVocab.includes(card.id)) state.masteredVocab.push(card.id);
        grantXP(20, rect.left + rect.width / 2, rect.top, 'GOT IT!');
        reactMascot('happy', 'Awesome memory! On to the next card!');
        vocabIndex++;
        renderFlashcard();
      };
      document.getElementById('add-card-form').onsubmit = (e) => {
        e.preventDefault();
        const jp = document.getElementById('c-jp').value.trim();
        const furi = document.getElementById('c-furi').value.trim();
        const ro = document.getElementById('c-romaji').value.trim();
        const en = document.getElementById('c-en').value.trim();
        const cat = document.getElementById('c-cat').value;
        if (!jp || !ro || !en) return;
        state.customVocab.push({ id: 'cv_' + Date.now(), jp, furi, ro, en, cat });
        saveState();
        e.target.reset();
        reactMascot('happy', 'New custom flashcard added!');
        renderFlashcard();
      };

      // Boss Battle
      document.getElementById('start-boss-btn').onclick = startBossBattle;
    }

    window.onload = function () {
      loadState();
      bindEvents();
      renderHeader();
      renderKanaGrid();
      renderFlashcard();
      initSakura();
    };
  </script>
</body>
</html>
