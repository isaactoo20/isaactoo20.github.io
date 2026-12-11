<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Ruso 500">
<meta name="theme-color" content="#0f172a">
<title>Ruso 500 — Tarjetas & Quiz</title>
<style>
  :root {
    --bg: #0f172a;
    --surface: #1e293b;
    --surface-2: #334155;
    --border: rgba(255,255,255,0.09);
    --text: #f8fafc;
    --muted: #94a3b8;
    --accent: #38bdf8;
    --accent-soft: rgba(56, 189, 248, 0.16);
    --green: #22c55e;
    --green-soft: rgba(34, 197, 94, 0.18);
    --amber: #f59e0b;
    --amber-soft: rgba(245, 158, 11, 0.18);
    --red: #ef4444;
    --red-soft: rgba(239, 68, 68, 0.18);
    --safe-top: env(safe-area-inset-top, 16px);
    --safe-bottom: env(safe-area-inset-bottom, 20px);
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }

  body {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    overflow-x: hidden;
  }

  header {
    padding: calc(var(--safe-top) + 10px) 16px 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--border);
    background: rgba(15, 23, 42, 0.92);
    backdrop-filter: blur(12px);
    position: sticky;
    top: 0;
    z-index: 20;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .brand-badge {
    width: 34px;
    height: 34px;
    border-radius: 10px;
    background: linear-gradient(135deg, #0284c7, #38bdf8);
    display: grid;
    place-items: center;
    font-weight: 800;
    font-size: 16px;
    color: #0f172a;
  }

  .brand h1 {
    font-size: 17px;
    margin: 0;
    font-weight: 700;
    letter-spacing: -0.02em;
  }

  .brand span {
    font-size: 12px;
    color: var(--muted);
    display: block;
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .pill {
    font-size: 12px;
    font-weight: 600;
    padding: 5px 9px;
    border-radius: 999px;
    background: var(--surface);
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .pill.mastered { color: var(--green); }
  .pill.review { color: var(--amber); }

  .icon-btn {
    background: var(--surface);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 999px;
    width: 32px;
    height: 32px;
    display: grid;
    place-items: center;
    font-size: 14px;
    cursor: pointer;
  }

  .icon-btn:active {
    background: var(--surface-2);
    transform: scale(0.94);
  }

  .controls-bar {
    padding: 10px 16px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    background: rgba(30, 41, 59, 0.45);
    border-bottom: 1px solid var(--border);
  }

  .study-type-switch {
    grid-column: 1 / -1;
    display: grid;
    grid-template-columns: 1fr 1fr;
    background: #0b1120;
    padding: 3px;
    border-radius: 11px;
    border: 1px solid var(--border);
  }

  .type-btn {
    background: transparent;
    border: none;
    color: var(--muted);
    font-size: 13px;
    font-weight: 700;
    padding: 8px 6px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .type-btn.active {
    background: linear-gradient(135deg, #0284c7, #38bdf8);
    color: #0f172a;
  }

  select {
    width: 100%;
    background: var(--surface);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 9px 12px;
    font-size: 13px;
    font-weight: 500;
    appearance: none;
    outline: none;
  }

  .select-wrap {
    position: relative;
  }

  .select-wrap::after {
    content: "▾";
    position: absolute;
    right: 11px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--muted);
    pointer-events: none;
    font-size: 12px;
  }

  .mode-tabs {
    grid-column: 1 / -1;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    background: var(--surface);
    padding: 3px;
    border-radius: 10px;
    border: 1px solid var(--border);
  }

  .mode-tab {
    background: transparent;
    border: none;
    color: var(--muted);
    font-size: 12px;
    font-weight: 600;
    padding: 7px 6px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .mode-tab.active {
    background: var(--surface-2);
    color: var(--text);
    box-shadow: 0 1px 3px rgba(0,0,0,0.3);
  }

  main {
    flex: 1;
    padding: 14px 16px calc(var(--safe-bottom) + 16px);
    display: flex;
    flex-direction: column;
    max-width: 540px;
    width: 100%;
    margin: 0 auto;
    gap: 12px;
  }

  .progress-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 12px;
    color: var(--muted);
  }

  .progress-track {
    flex: 1;
    height: 6px;
    background: var(--surface);
    border-radius: 999px;
    margin: 0 10px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #0284c7, #38bdf8);
    width: 0%;
    transition: width 0.25s ease;
  }

  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 22px;
    padding: 20px 18px;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    box-shadow: 0 14px 34px rgba(0, 0, 0, 0.35);
    min-height: 360px;
    position: relative;
  }

  .card-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
  }

  .cat-tag {
    font-size: 11px;
    font-weight: 600;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 4px 10px;
    border-radius: 999px;
  }

  .status-badge {
    font-size: 11px;
    font-weight: 600;
    padding: 4px 9px;
    border-radius: 999px;
    color: var(--muted);
    background: rgba(255,255,255,0.05);
  }

  .status-badge.is-mastered {
    color: var(--green);
    background: var(--green-soft);
  }

  .status-badge.is-review {
    color: var(--amber);
    background: var(--amber-soft);
  }

  .card-center {
    text-align: center;
    margin: auto 0;
    padding: 14px 0;
  }

  .prompt-label {
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    margin-bottom: 8px;
  }

  .main-word {
    font-size: 34px;
    font-weight: 800;
    line-height: 1.2;
    letter-spacing: -0.02em;
    margin-bottom: 6px;
    word-break: break-word;
  }

  .sub-word {
    font-size: 20px;
    font-weight: 600;
    color: var(--accent);
    margin-top: 6px;
  }

  .audio-row {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }

  .audio-btn {
    background: var(--surface-2);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 9px 14px;
    font-size: 13px;
    font-weight: 600;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    transition: transform 0.1s ease, background 0.15s ease;
  }

  .audio-btn:active {
    transform: scale(0.96);
    background: #475569;
  }

  /* Quiz Options */
  .quiz-options {
    display: flex;
    flex-direction: column;
    gap: 9px;
    margin-top: 16px;
    text-align: left;
  }

  .quiz-opt {
    width: 100%;
    background: rgba(15, 23, 42, 0.65);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 13px 15px;
    font-size: 16px;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .quiz-opt:active:not(:disabled) {
    transform: scale(0.98);
    background: var(--surface-2);
  }

  .quiz-opt.correct {
    background: var(--green-soft);
    border-color: var(--green);
    color: #bbf7d0;
  }

  .quiz-opt.wrong {
    background: var(--red-soft);
    border-color: var(--red);
    color: #fecaca;
  }

  .quiz-opt:disabled {
    cursor: default;
  }

  .quiz-score-bar {
    display: flex;
    justify-content: center;
    gap: 14px;
    font-size: 12px;
    font-weight: 600;
    color: var(--muted);
    margin-top: 4px;
  }

  .examples-box {
    margin-top: 16px;
    text-align: left;
    background: rgba(15, 23, 42, 0.55);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 13px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .example-item {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
  }

  .example-item + .example-item {
    padding-top: 10px;
    border-top: 1px solid var(--border);
  }

  .ex-ru {
    font-size: 15px;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 2px;
  }

  .ex-en {
    font-size: 13px;
    color: var(--muted);
  }

  .mini-play {
    background: var(--accent-soft);
    color: var(--accent);
    border: none;
    border-radius: 9px;
    width: 32px;
    height: 32px;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    font-size: 13px;
    cursor: pointer;
  }

  .mini-play:active {
    transform: scale(0.92);
  }

  .actions-area {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 10px;
  }

  .btn-primary {
    width: 100%;
    background: linear-gradient(135deg, #0284c7, #38bdf8);
    color: #0f172a;
    border: none;
    border-radius: 14px;
    padding: 15px;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(56, 189, 248, 0.25);
  }

  .btn-primary:active {
    transform: scale(0.98);
  }

  .decision-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .btn-review {
    background: var(--amber-soft);
    color: var(--amber);
    border: 1px solid rgba(245, 158, 11, 0.35);
    border-radius: 14px;
    padding: 14px 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
  }

  .btn-gotit {
    background: var(--green-soft);
    color: var(--green);
    border: 1px solid rgba(34, 197, 94, 0.35);
    border-radius: 14px;
    padding: 14px 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
  }

  .btn-review:active, .btn-gotit:active {
    transform: scale(0.97);
  }

  .nav-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
  }

  .nav-btn {
    background: var(--surface);
    color: var(--muted);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 9px 14px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }

  .nav-btn:active {
    color: var(--text);
    background: var(--surface-2);
  }

  .hidden { display: none !important; }

  .empty-state {
    text-align: center;
    padding: 40px 20px;
    color: var(--muted);
  }

  .empty-state h2 {
    color: var(--text);
    font-size: 20px;
    margin-bottom: 8px;
  }

  /* Backup Modal */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(2, 6, 23, 0.8);
    backdrop-filter: blur(6px);
    display: grid;
    place-items: center;
    padding: 20px;
    z-index: 60;
  }

  .modal-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 20px;
    width: 100%;
    max-width: 420px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .modal-card h3 {
    margin: 0;
    font-size: 18px;
  }

  .modal-card p {
    margin: 0;
    font-size: 13px;
    color: var(--muted);
    line-height: 1.45;
  }

  textarea {
    width: 100%;
    height: 96px;
    background: #0f172a;
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 10px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 11px;
    resize: none;
    user-select: text;
  }

  .modal-actions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .btn-danger {
    background: var(--red-soft);
    color: #fca5a5;
    border: 1px solid rgba(239, 68, 68, 0.35);
    border-radius: 12px;
    padding: 10px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }

  .toast {
    position: fixed;
    bottom: calc(var(--safe-bottom) + 75px);
    left: 50%;
    transform: translateX(-50%) translateY(20px);
    background: #0284c7;
    color: #fff;
    padding: 8px 16px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 600;
    opacity: 0;
    pointer-events: none;
    transition: all 0.2s ease;
    z-index: 70;
  }

  .toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
</style>
</head>
<body>

<header>
  <div class="brand">
    <div class="brand-badge">РУ</div>
    <div>
      <h1>Ruso 500</h1>
      <span id="subtitleText">Todas las tarjetas</span>
    </div>
  </div>
  <div class="header-right">
    <div class="pill review" title="Por repasar">★ <span id="reviewCount">0</span></div>
    <div class="pill mastered" title="Dominadas">✓ <span id="masteredCount">0</span></div>
    <button class="icon-btn" id="openBackupBtn" title="Respaldar o restaurar progreso">⚙️</button>
  </div>
</header>

<section class="controls-bar">
  <div class="study-type-switch">
    <button class="type-btn active" data-appmode="FLASHCARD">🗂️ Tarjetas</button>
    <button class="type-btn" data-appmode="QUIZ">🎯 Quiz (4 opciones)</button>
  </div>
  <div class="select-wrap">
    <select id="categorySelect" aria-label="Categoría">
      <option value="ALL">Todas (500)</option>
    </select>
  </div>
  <div class="select-wrap">
    <select id="directionSelect" aria-label="Dirección">
      <option value="EN_RU">Inglés → Ruso</option>
      <option value="RU_EN">Ruso → Inglés</option>
    </select>
  </div>
  <div class="mode-tabs">
    <button class="mode-tab active" data-filter="ALL">Todas</button>
    <button class="mode-tab" data-filter="REVIEW">Por repasar</button>
    <button class="mode-tab" data-filter="UNSEEN">Nuevas</button>
  </div>
</section>

<main>
  <div class="progress-row">
    <span id="cardCounter">1 / 500</span>
    <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>
    <span id="cardIdLabel">#1</span>
  </div>

  <div class="quiz-score-bar hidden" id="quizScoreBar">
    <span style="color: var(--green);">✓ Aciertos: <strong id="quizHits">0</strong></span>
    <span style="color: var(--red);">✕ Fallos: <strong id="quizMisses">0</strong></span>
  </div>

  <div class="card" id="flashcard">
    <div class="card-top">
      <span class="cat-tag" id="cardCategory">The Essentials</span>
      <span class="status-badge" id="cardStatusBadge">Nueva</span>
    </div>

    <div class="card-center">
      <div class="prompt-label" id="promptLabel">¿Cómo se dice en ruso?</div>
      <div class="main-word" id="frontText">I</div>
      <div class="sub-word hidden" id="backText">я</div>

      <div class="audio-row" id="audioControls">
        <button class="audio-btn" id="speakWordBtn">🔊 Palabra</button>
        <button class="audio-btn hidden" id="speakAllBtn">🔁 Palabra + Frase</button>
      </div>

      <!-- Opciones de Quiz -->
      <div class="quiz-options hidden" id="quizOptionsBox"></div>

      <!-- Ejemplos -->
      <div class="examples-box hidden" id="examplesBox">
        <div class="example-item">
          <div>
            <div class="ex-ru" id="ex1Ru">Я из Фра́нции.</div>
            <div class="ex-en" id="ex1En">I'm from France.</div>
          </div>
          <button class="mini-play" id="playEx1Btn" title="Escuchar frase 1">▶</button>
        </div>
        <div class="example-item">
          <div>
            <div class="ex-ru" id="ex2Ru">Мне о́чень хо́лодно.</div>
            <div class="ex-en" id="ex2En">I'm very cold.</div>
          </div>
          <button class="mini-play" id="playEx2Btn" title="Escuchar frase 2">▶</button>
        </div>
      </div>
    </div>

    <div class="actions-area">
      <!-- Fase 1 (Tarjetas): Ver respuesta -->
      <button class="btn-primary" id="showAnswerBtn">Ver respuesta</button>

      <!-- Fase 2 (Tarjetas y Quiz respondido): Revisar y repetir audio antes de dar OK -->
      <div class="decision-grid hidden" id="reviewPhaseRow">
        <button class="audio-btn" style="justify-content:center; padding:14px;" id="replayAnswerBtn">🔁 Repetir audio</button>
        <button class="btn-primary" style="padding:14px;" id="okProceedBtn">OK</button>
      </div>

      <!-- Fase 3: Calificar (Got it / Review later) -->
      <div class="decision-grid hidden" id="gradePhaseRow">
        <button class="btn-review" id="reviewLaterBtn">★ Repasar luego</button>
        <button class="btn-gotit" id="gotItBtn">✓ Ya me la sé</button>
      </div>
    </div>
  </div>

  <div class="card empty-state hidden" id="emptyState">
    <h2>¡No hay tarjetas en este filtro!</h2>
    <p>Cambia de pestaña arriba (por ejemplo a "Todas") o selecciona otra categoría para seguir practicando.</p>
  </div>

  <div class="nav-row">
    <button class="nav-btn" id="prevBtn">← Anterior</button>
    <button class="nav-btn" id="randomBtn">🎲 Aleatoria</button>
    <button class="nav-btn" id="nextBtn">Siguiente →</button>
  </div>
</main>

<!-- Modal Exportar / Importar Progreso -->
<div class="modal-backdrop hidden" id="backupModal">
  <div class="modal-card">
    <h3>Progreso y Respaldo (JSON)</h3>
    <p>Copia este código para guardar tu avance o pega un respaldo previo para restaurarlo en tu iPhone.</p>
    <textarea id="backupTextarea" placeholder='{"1":"mastered","5":"review"}'></textarea>
    <div class="modal-actions">
      <button class="audio-btn" style="justify-content:center;" id="copyBackupBtn">📋 Copiar JSON</button>
      <button class="btn-primary" style="padding:10px; font-size:13px;" id="importBackupBtn">📥 Restaurar JSON</button>
    </div>
    <div class="modal-actions">
      <button class="btn-danger" id="resetProgressBtn">🗑️ Reiniciar todo</button>
      <button class="nav-btn" id="closeBackupBtn">Cerrar</button>
    </div>
  </div>
</div>

<div class="toast" id="toast">Guardado</div>

<script>
const DATA = {"categories":["Body & Health","City, Travel & Transport","Describing Words","Everyday Verbs","Feelings & States","Food & Drink","Home & Everyday Things","Nature, Weather & Animals","Numbers","People & Family","Question Words","Shopping & Money","The Essentials","Time & Calendar","Useful Little Words","Work, Study & Communication"],"words":[[1,"я","I","Я из Фра́нции.","I'm from France.","Мне о́чень хо́лодно.","I'm very cold.",12],[2,"ты","you (informal)","Ты где сейча́с?","Where are you now?","Я тебя́ не слы́шу.","I can't hear you.",12],[3,"вы","you (formal / plural)","Вы говори́те по-англи́йски?","Do you speak English?","Рад вас ви́деть!","Glad to see you!",12],[4,"он","he","Он мой брат.","He's my brother.","Я его́ давно́ зна́ю.","I've known him for a long time.",12],[5,"она́","she","Она́ рабо́тает до́ма.","She works from home.","Позвони́ ей за́втра.","Call her tomorrow.",12],[6,"мы","we","Мы немно́го опа́здываем!","We're running a bit late!","Подожди́ нас, пожа́луйста.","Wait for us, please.",12],[7,"они́","they","Они́ уже́ здесь.","They're already here.","Я их не ви́жу.","I don't see them.",12],[8,"э́то","this / it is","Э́то мой дом.","This is my house.","Что э́то тако́е?","What is this?",12],[9,"вот","here is","Вот мой па́спорт.","Here's my passport.","Вот и всё!","And that's it!",12],[10,"да","yes","Да, я гото́в.","Yes, I'm ready.","Да, с удово́льствием!","Yes, with pleasure!",12],[11,"нет","no / there is no","Нет, спаси́бо, не на́до.","No thanks, no need.","У меня́ нет вре́мени.","I don't have time.",12],[12,"не","not","Я не понима́ю.","I don't understand.","Не волну́йся, всё хорошо́.","Don't worry, it's all good.",12],[13,"спаси́бо","thank you","Спаси́бо за по́мощь!","Thanks for the help!","Большо́е вам спаси́бо!","Thank you very much!",12],[14,"пожа́луйста","please / you're welcome","Ко́фе с молоко́м, пожа́луйста.","A coffee with milk, please.","Повтори́те, пожа́луйста, ме́дленнее.","Please say it again, more slowly.",12],[15,"приве́т","hi","Приве́т, как дела́?","Hi, how are you?","Переда́й приве́т ма́ме.","Say hi to your mom.",12],[16,"здра́вствуйте","hello (formal)","Здра́вствуйте, мо́жно войти́?","Hello, may I come in?","Здра́вствуйте, меня́ зову́т А́нна.","Hello, my name is Anna.",12],[17,"пока́","bye","Ну всё, пока́!","Okay, bye!","Пока́, до за́втра!","Bye, see you tomorrow!",12],[18,"извини́те","excuse me / sorry","Извини́те, где метро́?","Excuse me, where's the metro?","Извини́, я опозда́л.","Sorry, I'm late.",12],[19,"хорошо́","good / okay","Всё хорошо́, спаси́бо.","All good, thanks.","Хорошо́, я согла́сен.","Okay, I agree.",12],[20,"пло́хо","badly / bad","Я пло́хо спал.","I slept badly.","Мне пло́хо, помоги́те.","I feel bad, help me.",12],[21,"мо́жно","may I / can","Мо́жно счёт, пожа́луйста?","Can I have the bill, please?","Здесь мо́жно кури́ть?","Is smoking allowed here?",12],[22,"ну́жно","need to","Мне ну́жно идти́.","I need to go.","Что ну́жно купи́ть?","What do we need to buy?",12],[23,"на́до","must / have to","На́до купи́ть хлеб.","We have to buy bread.","Не на́до, спаси́бо.","No need, thanks.",12],[24,"всё","everything","Всё в поря́дке.","Everything's fine.","Спаси́бо за всё!","Thanks for everything!",12],[25,"все","everyone","Все за стол!","Everyone to the table!","Все уже́ здесь.","Everyone's already here.",12],[26,"како́й","what / which (kind)","Како́й краси́вый го́род!","What a beautiful city!","Каку́ю му́зыку ты лю́бишь?","What music do you like?",12],[27,"мой","my","Э́то мой друг.","This is my friend.","Где моя́ су́мка?","Where's my bag?",12],[28,"твой","your (informal)","Э́то твой телефо́н?","Is this your phone?","Мне нра́вится твоя́ ку́ртка.","I like your jacket.",12],[29,"наш","our","Наш по́езд опа́здывает.","Our train is late.","Э́то на́ша кварти́ра.","This is our apartment.",12],[30,"ваш","your (formal / plural)","Вот ваш ко́фе.","Here's your coffee.","Како́й ваш а́дрес?","What's your address?",12],[31,"кто́-то","someone","Кто́-то звони́т в дверь.","Someone's ringing the doorbell.","Тут кто́-нибудь есть?","Is anyone here?",12],[32,"что́-то","something","Я что́-то слы́шал.","I heard something.","Тут что́-то не так.","Something's wrong here.",12],[33,"ничего́","nothing","Я ничего́ не понима́ю.","I don't understand anything.","Ничего́, всё норма́льно.","Never mind, it's all fine.",12],[34,"никто́","nobody","Никто́ не зна́ет.","Nobody knows.","Я никого́ не ви́дел.","I didn't see anyone.",12],[35,"мно́го","a lot / many","У меня́ мно́го рабо́ты.","I have a lot of work.","Ты мно́го рабо́таешь.","You work a lot.",12],[36,"ма́ло","little / few","У нас ма́ло вре́мени.","We have little time.","Мне э́того ма́ло.","That's not enough for me.",12],[37,"немно́го","a little","Я говорю́ немно́го по-ру́сски.","I speak a little Russian.","Подожди́те немно́го, пожа́луйста.","Wait a little, please.",12],[38,"о́чень","very","Мне о́чень прия́тно.","Very nice to meet you.","Я о́чень уста́л.","I'm very tired.",12],[39,"что","what","Что ты де́лаешь?","What are you doing?","О чём ты ду́маешь?","What are you thinking about?",10],[40,"кто","who","Кто э́то на фо́то?","Who's that in the photo?","Кого́ ты ждёшь?","Who are you waiting for?",10],[41,"где","where","Где здесь туале́т?","Where's the restroom here?","Где ты живёшь?","Where do you live?",10],[42,"куда́","where (to)","Куда́ ты идёшь?","Where are you going?","Куда́ поста́вить су́мку?","Where should I put the bag?",10],[43,"отку́да","where from","Отку́да вы прие́хали?","Where have you come from?","Отку́да ты э́то зна́ешь?","How do you know that?",10],[44,"когда́","when","Когда́ начина́ется фильм?","When does the movie start?","Позвони́, когда́ придёшь.","Call when you get there.",10],[45,"почему́","why","Почему́ ты молчи́шь?","Why are you so quiet?","Почему́ так до́рого?","Why is it so expensive?",10],[46,"заче́м","what for","Заче́м тебе́ э́то?","What do you need that for?","Заче́м ты пришёл?","Why did you come?",10],[47,"как","how","Как тебя́ зову́т?","What's your name?","Как э́то сказа́ть по-ру́сски?","How do you say this in Russian?",10],[48,"ско́лько","how much / how many","Ско́лько э́то сто́ит?","How much does this cost?","Ско́лько тебе́ лет?","How old are you?",10],[49,"чей","whose","Чей э́то телефо́н?","Whose phone is this?","Чья э́то су́мка?","Whose bag is this?",10],[50,"оди́н","one","У меня́ оди́н брат.","I have one brother.","Я живу́ одна́.","I live alone. (said by a woman)",8],[51,"два","two","Два ко́фе, пожа́луйста.","Two coffees, please.","Я жду уже́ два часа́.","I've been waiting for two hours.",8],[52,"три","three","У нас три ко́шки.","We have three cats.","Встре́тимся в три часа́.","Let's meet at three.",8],[53,"четы́ре","four","Нас четы́ре челове́ка.","There are four of us.","Мне четы́ре биле́та, пожа́луйста.","Four tickets, please.",8],[54,"пять","five","Да́йте пять мину́т.","Give me five minutes.","Ещё пять мину́т, ма́ма!","Five more minutes, Mom!",8],[55,"де́сять","ten","Я бу́ду че́рез де́сять мину́т.","I'll be there in ten minutes.","Э́то сто́ит де́сять е́вро.","It costs ten euros.",8],[56,"два́дцать","twenty","Мне два́дцать лет.","I'm twenty years old.","Ждём уже́ два́дцать мину́т.","We've been waiting twenty minutes.",8],[57,"сто","a hundred","Э́то сто рубле́й.","That's a hundred rubles.","Сто лет не ви́делись!","Haven't seen you in ages!",8],[58,"ты́сяча","a thousand","Э́то сто́ит ты́сячу рубле́й.","It costs a thousand rubles.","У меня́ ты́сяча вопро́сов!","I have a thousand questions!",8],[59,"полови́на","half","Сейча́с полови́на пя́того.","It's half past four.","Я съел полови́ну то́рта.","I ate half the cake.",8],[60,"раз","time (occurrence)","Ещё раз, пожа́луйста.","One more time, please.","Я был там два ра́за.","I've been there twice.",8],[61,"челове́к","person","Он хоро́ший челове́к.","He's a good person.","Нас пять челове́к.","There are five of us.",9],[62,"лю́ди","people","Здесь мно́го люде́й.","There are a lot of people here.","Лю́ди тут о́чень до́брые.","People here are very kind.",9],[63,"мужчи́на","man","Э́тот мужчи́на — мой оте́ц.","This man is my father.","Спроси́ у того́ мужчи́ны.","Ask that man.",9],[64,"же́нщина","woman","Кто э́та же́нщина?","Who's that woman?","Я ви́дел же́нщину с соба́кой.","I saw a woman with a dog.",9],[65,"ребёнок","child","У нас оди́н ребёнок.","We have one child.","Ребёнок уже́ спит.","The child is already asleep.",9],[66,"де́ти","children","У вас есть де́ти?","Do you have children?","Я гуля́ю с детьми́.","I'm out walking with the kids.",9],[67,"ма́ма","mom","Ма́ма, я до́ма!","Mom, I'm home!","Я звоню́ ма́ме ка́ждый день.","I call my mom every day.",9],[68,"па́па","dad","Па́па на рабо́те.","Dad is at work.","Спроси́ у па́пы.","Ask Dad.",9],[69,"роди́тели","parents","Мои́ роди́тели живу́т в Москве́.","My parents live in Moscow.","Я е́ду к роди́телям.","I'm going to my parents' place.",9],[70,"сын","son","Э́то мой сын.","This is my son.","У меня́ два сы́на.","I have two sons.",9],[71,"дочь","daughter","Моя́ дочь у́чится в шко́ле.","My daughter is at school.","Я жду дочь с рабо́ты.","I'm waiting for my daughter to get back from work.",9],[72,"брат","brother","Мой брат живёт в Ло́ндоне.","My brother lives in London.","У меня́ нет бра́та.","I don't have a brother.",9],[73,"сестра́","sister","Моя́ сестра́ — врач.","My sister is a doctor.","Я иду́ к сестре́.","I'm going to my sister's.",9],[74,"муж","husband","Мой муж гото́вит у́жин.","My husband is cooking dinner.","Я ду́маю о му́же.","I'm thinking about my husband.",9],[75,"жена́","wife","Э́то моя́ жена́, А́нна.","This is my wife, Anna.","Я купи́л жене́ цветы́.","I bought my wife flowers.",9],[76,"ба́бушка","grandmother","Ба́бушка печёт пироги́.","Grandma is baking pies.","Мы е́дем к ба́бушке.","We're going to Grandma's.",9],[77,"де́душка","grandfather","Мой де́душка лю́бит рыба́лку.","My grandpa loves fishing.","Я ча́сто звоню́ де́душке.","I often call my grandpa.",9],[78,"семья́","family","У меня́ больша́я семья́.","I have a big family.","Я скуча́ю по семье́.","I miss my family.",9],[79,"друг","friend (male)","Он мой лу́чший друг.","He's my best friend.","Я иду́ к дру́гу.","I'm going to my friend's.",9],[80,"подру́га","friend (female)","Э́то моя́ подру́га Ма́ша.","This is my friend Masha.","Я жду подру́гу.","I'm waiting for my friend.",9],[81,"сосе́д","neighbor","Наш сосе́д о́чень шу́мный.","Our neighbor is very noisy.","Спроси́ у сосе́да.","Ask the neighbor.",9],[82,"де́вушка","young woman / girlfriend","У тебя́ есть де́вушка?","Do you have a girlfriend?","Де́вушка, мо́жно вопро́с?","Excuse me, miss, can I ask something?",9],[83,"па́рень","guy / boyfriend","Э́то мой па́рень.","This is my boyfriend.","Како́й симпати́чный па́рень!","What a cute guy!",9],[84,"ма́льчик","boy","Ма́льчик игра́ет в па́рке.","The boy is playing in the park.","У них роди́лся ма́льчик.","They had a baby boy.",9],[85,"де́вочка","girl (child)","Де́вочка лю́бит рисова́ть.","The little girl loves drawing.","Я ви́жу де́вочку с ша́риком.","I see a little girl with a balloon.",9],[86,"гость","guest","У нас сего́дня го́сти.","We have guests today.","Приходи́ к нам в го́сти!","Come visit us!",9],[87,"колле́га","colleague","Мой колле́га заболе́л.","My colleague got sick.","Я обе́даю с колле́гами.","I have lunch with my colleagues.",9],[88,"нача́льник","boss","Нача́льник сего́дня злой.","The boss is angry today.","Я говори́л с нача́льником.","I talked to the boss.",9],[89,"врач","doctor","Мне ну́жен врач.","I need a doctor.","Я иду́ к врачу́.","I'm going to the doctor.",9],[90,"учи́тель","teacher","Мой учи́тель о́чень терпели́вый.","My teacher is very patient.","Спроси́ об э́том учи́теля.","Ask the teacher about it.",9],[91,"дом","house / home","Мой дом ря́дом.","My house is nearby.","Я сейча́с до́ма.","I'm at home now.",6],[92,"кварти́ра","apartment","У нас ма́ленькая кварти́ра.","We have a small apartment.","Мы и́щем кварти́ру.","We're looking for an apartment.",6],[93,"ко́мната","room","Э́то моя́ ко́мната.","This is my room.","Кто в ко́мнате?","Who's in the room?",6],[94,"ку́хня","kitchen","Ма́ма на ку́хне.","Mom is in the kitchen.","Пойдём на ку́хню, попьём ча́ю.","Let's go to the kitchen for some tea.",6],[95,"спа́льня","bedroom","Спа́льня спра́ва от ку́хни.","The bedroom is to the right of the kitchen.","Телефо́н в спа́льне.","The phone is in the bedroom.",6],[96,"ва́нная","bathroom","Скажи́те, где ва́нная?","Could you tell me where the bathroom is?","Она́ ещё в ва́нной.","She's still in the bathroom.",6],[97,"туале́т","restroom / toilet","Где здесь туале́т?","Where's the restroom here?","Мо́жно в туале́т?","Can I use the restroom?",6],[98,"дверь","door","Закро́й дверь, пожа́луйста.","Close the door, please.","Кто́-то стои́т за две́рью.","Someone is behind the door.",6],[99,"окно́","window","Откро́й окно́, тут ду́шно.","Open the window, it's stuffy.","Ко́шка сиди́т на окне́.","The cat is sitting on the windowsill.",6],[100,"стол","table","Где ключи́? — На столе́.","Where are the keys? On the table.","Ко́шка под столо́м.","The cat is under the table.",6],[101,"стул","chair","Возьми́ себе́ стул.","Grab yourself a chair.","Су́мка на сту́ле.","The bag is on the chair.",6],[102,"крова́ть","bed","Я ещё в крова́ти.","I'm still in bed.","Ко́шка спит на крова́ти.","The cat is sleeping on the bed.",6],[103,"дива́н","sofa","Сади́сь на дива́н.","Have a seat on the sofa.","Он спит на дива́не.","He's sleeping on the sofa.",6],[104,"шкаф","wardrobe / cupboard","Положи́ э́то в шкаф.","Put it in the cupboard.","Ку́ртка в шкафу́.","The jacket is in the wardrobe.",6],[105,"холоди́льник","fridge","Молоко́ в холоди́льнике.","The milk is in the fridge.","Наш холоди́льник пусто́й.","Our fridge is empty.",6],[106,"ключ","key","Где мой ключ?","Where's my key?","Я потеря́л ключи́!","I lost my keys!",6],[107,"телефо́н","phone","Мой телефо́н разряди́лся.","My phone died.","Я говорю́ по телефо́ну.","I'm on the phone.",6],[108,"компью́тер","computer","Мой компью́тер не рабо́тает.","My computer isn't working.","Я весь день за компью́тером.","I'm at the computer all day.",6],[109,"телеви́зор","TV","Вы́ключи, пожа́луйста, телеви́зор.","Turn off the TV, please.","Что по телеви́зору?","What's on TV?",6],[110,"свет","light","Включи́ свет, пожа́луйста.","Turn on the light, please.","Опя́ть нет све́та!","The power's out again!",6],[111,"стена́","wall","Карти́на на стене́.","The picture is on the wall.","Тут то́нкие сте́ны.","The walls are thin here.",6],[112,"пол","floor","Не сиди́ на полу́!","Don't sit on the floor!","Пол о́чень холо́дный.","The floor is very cold.",6],[113,"эта́ж","floor / story","Я живу́ на пя́том этаже́.","I live on the fifth floor.","На како́й эта́ж вам?","Which floor are you going to?",6],[114,"лифт","elevator","Лифт не рабо́тает.","The elevator is broken.","Пое́дем на ли́фте.","Let's take the elevator.",6],[115,"ле́стница","stairs","Иди́те по ле́стнице.","Take the stairs.","Ле́стница там, спра́ва.","The stairs are over there, on the right.",6],[116,"су́мка","bag","Где моя́ су́мка?","Where's my bag?","Положи́ в су́мку.","Put it in the bag.",6],[117,"кни́га","book","Кака́я интере́сная кни́га!","What an interesting book!","Я чита́ю кни́гу.","I'm reading a book.",6],[118,"ру́чка","pen","У тебя́ есть ру́чка?","Do you have a pen?","Пиши́ ру́чкой, не карандашо́м.","Write with a pen, not a pencil.",6],[119,"бума́га","paper","Мне нужна́ бума́га.","I need some paper.","Дай мне лист бума́ги.","Give me a sheet of paper.",6],[120,"часы́","clock / watch","Мои́ часы́ спеша́т.","My watch is fast.","Посмотри́ на часы́!","Look at the clock!",6],[121,"оде́жда","clothes","Где моя́ оде́жда?","Where are my clothes?","Мне нужна́ тёплая оде́жда.","I need warm clothes.",6],[122,"ку́ртка","jacket","Возьми́ ку́ртку, хо́лодно.","Take a jacket, it's cold.","Ключи́ в ку́ртке.","The keys are in my jacket.",6],[123,"о́бувь","shoes / footwear","Сними́те о́бувь, пожа́луйста.","Please take off your shoes.","Мне нужна́ но́вая о́бувь.","I need new shoes.",6],[124,"руба́шка","shirt","Кака́я краси́вая руба́шка!","What a nice shirt!","Мне нра́вится твоя́ руба́шка.","I like your shirt.",6],[125,"пла́тье","dress","Э́то но́вое пла́тье?","Is that a new dress?","Она́ в кра́сном пла́тье.","She's in a red dress.",6],[126,"ша́пка","hat (winter)","Наде́нь ша́пку, хо́лодно!","Put on a hat, it's cold!","Где моя́ ша́пка?","Where's my hat?",6],[127,"очки́","glasses","Где мои́ очки́?","Where are my glasses?","Я без очко́в не ви́жу.","I can't see without my glasses.",6],[128,"зо́нтик","umbrella","Возьми́ зо́нтик, бу́дет дождь.","Take an umbrella, it's going to rain.","Я забы́л зо́нтик в кафе́.","I left my umbrella at the café.",6],[129,"пода́рок","gift","Э́то пода́рок для тебя́.","This is a gift for you.","Спаси́бо за пода́рок!","Thanks for the gift!",6],[130,"фо́то","photo","Мо́жно сде́лать фо́то?","Can I take a photo?","Покажи́ мне фо́то!","Show me the photo!",6],[131,"еда́","food","Кака́я вку́сная еда́!","What delicious food!","Я не ду́маю о еде́.","I'm not thinking about food.",5],[132,"вода́","water","Мо́жно стака́н воды́?","Can I have a glass of water?","Вода́ без га́за, пожа́луйста.","Still water, please.",5],[133,"хлеб","bread","Купи́ хлеб, пожа́луйста.","Buy some bread, please.","У нас нет хле́ба.","We're out of bread.",5],[134,"молоко́","milk","Ко́фе с молоко́м, пожа́луйста.","Coffee with milk, please.","Молоко́ в холоди́льнике.","The milk is in the fridge.",5],[135,"чай","tea","Чай и́ли ко́фе?","Tea or coffee?","Хо́чешь ещё ча́ю?","Do you want some more tea?",5],[136,"ко́фе","coffee","Я пью ко́фе без са́хара.","I drink coffee without sugar.","Пойдём вы́пьем ко́фе.","Let's go grab a coffee.",5],[137,"сок","juice","Мне апельси́новый сок.","Orange juice for me.","Я не пью сок.","I don't drink juice.",5],[138,"вино́","wine","Бока́л кра́сного вина́, пожа́луйста.","A glass of red wine, please.","Ты лю́бишь вино́?","Do you like wine?",5],[139,"пи́во","beer","Два пи́ва, пожа́луйста.","Two beers, please.","Я не пью пи́во.","I don't drink beer.",5],[140,"мя́со","meat","Я не ем мя́со.","I don't eat meat.","Суп с мя́сом?","Is the soup made with meat?",5],[141,"ры́ба","fish","Сего́дня на у́жин ры́ба.","We're having fish for dinner tonight.","Я люблю́ ры́бу.","I love fish.",5],[142,"ку́рица","chicken","Ку́рица о́чень вку́сная.","The chicken is really good.","Сала́т с ку́рицей, пожа́луйста.","A chicken salad, please.",5],[143,"яйцо́","egg","На за́втрак я́йца.","We're having eggs for breakfast.","Купи́ деся́ток яи́ц.","Buy a dozen eggs. (lit. ten eggs)",5],[144,"сыр","cheese","Я обожа́ю сыр!","I love cheese!","Бутербро́д с сы́ром.","A cheese sandwich.",5],[145,"ма́сло","butter / oil","Переда́й ма́сло, пожа́луйста.","Pass the butter, please.","Хлеб с ма́слом.","Bread and butter.",5],[146,"сала́т","salad","Я возьму́ сала́т.","I'll have the salad.","В сала́те есть лук?","Is there onion in the salad?",5],[147,"суп","soup","Суп уже́ гото́в.","The soup is ready.","Я свари́ла вку́сный суп.","I made a delicious soup.",5],[148,"карто́шка","potatoes","Я люблю́ жа́реную карто́шку.","I love fried potatoes.","Карто́шка уже́ свари́лась.","The potatoes are cooked.",5],[149,"рис","rice","Ку́рица с ри́сом.","Chicken with rice.","Я свари́л рис.","I cooked some rice.",5],[150,"макаро́ны","pasta","На у́жин макаро́ны.","We're having pasta for dinner.","Я не хочу́ макаро́н.","I don't want pasta.",5],[151,"о́вощи","vegetables","Я ем мно́го овоще́й.","I eat a lot of vegetables.","Купи́ све́жие о́вощи.","Buy some fresh vegetables.",5],[152,"фру́кты","fruit","Я люблю́ фру́кты.","I love fruit.","Вот ва́за с фру́ктами.","Here's a bowl of fruit.",5],[153,"я́блоко","apple","Хо́чешь зелёное я́блоко?","Do you want a green apple?","Я съел два я́блока.","I ate two apples.",5],[154,"помидо́р","tomato","Сала́т из помидо́ров.","A tomato salad.","Купи́ килогра́мм помидо́ров.","Buy a kilo of tomatoes.",5],[155,"огуре́ц","cucumber","Э́то све́жий огуре́ц?","Is that a fresh cucumber?","Сала́т из огурцо́в.","A cucumber salad.",5],[156,"лук","onion","Без лу́ка, пожа́луйста.","No onion, please.","Я ре́жу лук и пла́чу.","I'm cutting onions and crying.",5],[157,"са́хар","sugar","Чай без са́хара, пожа́луйста.","Tea without sugar, please.","А где са́хар?","And where's the sugar?",5],[158,"соль","salt","Переда́й соль, пожа́луйста.","Pass the salt, please.","Тут ма́ло со́ли.","It needs more salt.",5],[159,"торт","cake","Како́й вку́сный торт!","What a delicious cake!","Я испекла́ торт.","I baked a cake.",5],[160,"шокола́д","chocolate","Я обожа́ю шокола́д.","I love chocolate.","Хо́чешь кусо́чек шокола́да?","Do you want a piece of chocolate?",5],[161,"конфе́та","candy / chocolate","Возьми́ ещё конфе́ту!","Have another candy!","Чай с конфе́тами.","Tea with some chocolates.",5],[162,"моро́женое","ice cream","Я хочу́ моро́женое!","I want ice cream!","Ты лю́бишь моро́женое?","Do you like ice cream?",5],[163,"за́втрак","breakfast","Ма́ма, за́втрак гото́в!","Mom, breakfast is ready!","Что у нас на за́втрак?","What's for breakfast?",5],[164,"обе́д","lunch","Пойдём на обе́д.","Let's go to lunch.","По́сле обе́да я рабо́таю.","I work after lunch.",5],[165,"у́жин","dinner","Что на у́жин?","What's for dinner?","У́жин на столе́!","Dinner's on the table!",5],[166,"меню́","menu","Мо́жно меню́, пожа́луйста?","Can I have the menu, please?","Э́того нет в меню́.","That's not on the menu.",5],[167,"счёт","bill / check","Принеси́те счёт, пожа́луйста!","Bring the check, please!","Мо́жно счёт, пожа́луйста?","Can we have the check, please?",5],[168,"таре́лка","plate","Дай мне таре́лку.","Give me a plate.","Твоя́ таре́лка уже́ пуста́я!","Your plate is already empty!",5],[169,"ча́шка","cup","Ча́шка ча́я, пожа́луйста.","A cup of tea, please.","Хо́чешь ча́шку ко́фе?","Do you want a cup of coffee?",5],[170,"стака́н","glass","Стака́н воды́, пожа́луйста.","A glass of water, please.","Я разби́л стака́н.","I broke a glass.",5],[171,"ло́жка","spoon","Дай мне ло́жку.","Give me a spoon.","Суп едя́т ло́жкой.","You eat soup with a spoon.",5],[172,"ви́лка","fork","У меня́ нет ви́лки.","I don't have a fork.","Где ви́лки и ножи́?","Where are the forks and knives?",5],[173,"нож","knife","Осторо́жно, нож о́стрый!","Careful, the knife is sharp!","Режь ножо́м, не рука́ми.","Cut it with a knife, not your hands.",5],[174,"бутербро́д","sandwich","Я сде́лал бутербро́д.","I made a sandwich.","Хо́чешь бутербро́д с сы́ром?","Do you want a cheese sandwich?",5],[175,"ка́ша","porridge","На за́втрак ка́ша.","We're having porridge for breakfast.","Я люблю́ гре́чневую ка́шу.","I love buckwheat porridge.",5],[176,"го́род","city / town","Како́й краси́вый го́род!","What a beautiful city!","Я живу́ в го́роде.","I live in the city.",1],[177,"у́лица","street","На ка́кой у́лице ты живёшь?","What street do you live on?","У́лица о́чень шу́мная.","The street is very noisy.",1],[178,"пло́щадь","square","Встре́тимся на пло́щади.","Let's meet in the square.","Кра́сная пло́щадь — э́то где?","Where's Red Square?",1],[179,"центр","center / downtown","Как дое́хать до це́нтра?","How do I get downtown?","Я живу́ в це́нтре.","I live downtown.",1],[180,"магази́н","store / shop","Магази́н ещё откры́т?","Is the store still open?","Я иду́ в магази́н.","I'm going to the store.",1],[181,"рестора́н","restaurant","Пойдём в рестора́н!","Let's go to a restaurant!","Мы у́жинали в рестора́не.","We had dinner at a restaurant.",1],[182,"кафе́","café","Встре́тимся в кафе́.","Let's meet at the café.","Тут ря́дом есть кафе́?","Is there a café nearby?",1],[183,"апте́ка","pharmacy","Где ближа́йшая апте́ка?","Where's the nearest pharmacy?","Я зайду́ в апте́ку.","I'll stop by the pharmacy.",1],[184,"больни́ца","hospital","Он в больни́це.","He's in the hospital.","Где ближа́йшая больни́ца?","Where's the nearest hospital?",1],[185,"банк","bank","Банк закры́т сего́дня.","The bank is closed today.","Мне ну́жно в банк.","I need to go to the bank.",1],[186,"по́чта","post office","Где здесь по́чта?","Where's the post office here?","Я иду́ на по́чту.","I'm going to the post office.",1],[187,"гости́ница","hotel","Где на́ша гости́ница?","Where's our hotel?","Мы живём в гости́нице.","We're staying at a hotel.",1],[188,"музе́й","museum","Музе́й откры́т до шести́.","The museum is open until six.","Пойдём в музе́й!","Let's go to the museum!",1],[189,"теа́тр","theater","Мы идём в теа́тр.","We're going to the theater.","Я был в Большо́м теа́тре.","I've been to the Bolshoi Theater.",1],[190,"кино́","movies / cinema","Пойдём в кино́?","Shall we go to the movies?","Я давно́ не был в кино́.","I haven't been to the movies in a while.",1],[191,"парк","park","Пойдём гуля́ть в парк.","Let's go for a walk in the park.","Де́ти игра́ют в па́рке.","The kids are playing in the park.",1],[192,"шко́ла","school","Где твоя́ шко́ла?","Where's your school?","Де́ти ещё в шко́ле.","The kids are still at school.",1],[193,"университе́т","university","Я учу́сь в университе́те.","I study at university.","Университе́т ря́дом с до́мом.","The university is near home.",1],[194,"метро́","metro / subway","Где ста́нция метро́?","Where's the metro station?","Я е́ду на метро́.","I'm taking the metro.",1],[195,"авто́бус","bus","Где авто́бус но́мер пять?","Where's bus number five?","Я опозда́л на авто́бус.","I missed the bus.",1],[196,"по́езд","train","Когда́ по́езд в Москву́?","When is the train to Moscow?","Я люблю́ е́здить на по́езде.","I love traveling by train.",1],[197,"маши́на","car","У тебя́ есть маши́на?","Do you have a car?","Пое́дем на маши́не.","Let's go by car.",1],[198,"такси́","taxi","Я вы́зову такси́.","I'll call a taxi.","Такси́ уже́ ждёт.","The taxi is already waiting.",1],[199,"самолёт","plane","Наш самолёт опа́здывает.","Our plane is delayed.","Я бою́сь лета́ть на самолёте.","I'm afraid of flying.",1],[200,"аэропо́рт","airport","Как дое́хать до аэропо́рта?","How do I get to the airport?","Я уже́ в аэропорту́.","I'm already at the airport.",1],[201,"вокза́л","train station","Встре́тимся на вокза́ле.","Let's meet at the train station.","Мне ну́жно на вокза́л.","I need to get to the train station.",1],[202,"остано́вка","(bus) stop","Где остано́вка авто́буса?","Where's the bus stop?","Вам на сле́дующей остано́вке.","Your stop is the next one.",1],[203,"биле́т","ticket","Оди́н биле́т до Москвы́.","One ticket to Moscow.","Я забы́л биле́ты до́ма!","I left the tickets at home!",1],[204,"доро́га","road / way","Доро́га занима́ет час.","The trip takes an hour.","Я уже́ в доро́ге.","I'm already on my way.",1],[205,"мост","bridge","Иди́те че́рез мост.","Walk across the bridge.","Встре́тимся у моста́.","Let's meet by the bridge.",1],[206,"страна́","country","Кака́я краси́вая страна́!","What a beautiful country!","Из како́й ты страны́?","What country are you from?",1],[207,"па́спорт","passport","Ваш па́спорт, пожа́луйста.","Your passport, please.","Я потеря́л па́спорт!","I lost my passport!",1],[208,"чемода́н","suitcase","Мой чемода́н не пришёл.","My suitcase didn't arrive.","Я ещё не собра́л чемода́н.","I haven't packed my suitcase yet.",1],[209,"ка́рта","map / card","Покажи́ на ка́рте.","Show me on the map.","Мо́жно заплати́ть ка́ртой?","Can I pay by card?",1],[210,"ме́сто","place / seat","Э́то ме́сто свобо́дно?","Is this seat free?","Како́е краси́вое ме́сто!","What a beautiful place!",1],[211,"про́бка","traffic jam","Я стою́ в про́бке.","I'm stuck in traffic.","Сего́дня ужа́сные про́бки.","The traffic is terrible today.",1],[212,"ры́нок","market","Пойдём на ры́нок.","Let's go to the market.","Я купи́л э́то на ры́нке.","I bought this at the market.",1],[213,"а́дрес","address","Како́й у вас а́дрес?","What's your address?","Напиши́ мне а́дрес.","Write down the address for me.",1],[214,"путеше́ствие","trip / journey","Как прошло́ путеше́ствие?","How was the trip?","Я мечта́ю о путеше́ствии.","I'm dreaming of a trip.",1],[215,"о́тпуск","vacation","Я в о́тпуске!","I'm on vacation!","Когда́ у тебя́ о́тпуск?","When is your vacation?",1],[216,"вре́мя","time","У меня́ нет вре́мени.","I don't have time.","Ско́лько сейча́с вре́мени?","What time is it now?",13],[217,"час","hour / o'clock","Сейча́с два часа́.","It's two o'clock.","Я ждал це́лый час!","I waited a whole hour!",13],[218,"мину́та","minute","Подожди́ одну́ мину́ту!","Wait a minute!","Я бу́ду че́рез пять мину́т.","I'll be there in five minutes.",13],[219,"секу́нда","second","Одну́ секу́нду, пожа́луйста.","One second, please.","Э́то займёт секу́нду.","It'll only take a second.",13],[220,"день","day","Хоро́шего тебе́ дня!","Have a nice day!","Како́й сего́дня день?","What day is it today?",13],[221,"ночь","night","Споко́йной но́чи, ма́ма!","Good night, Mom!","Я не спал всю ночь.","I didn't sleep all night.",13],[222,"у́тро","morning","До́брое у́тро, со́лнце!","Good morning, sunshine!","Я бе́гаю по утра́м.","I go running in the mornings.",13],[223,"ве́чер","evening","До́брый ве́чер, друзья́!","Good evening, friends!","Что ты де́лаешь ве́чером?","What are you doing this evening?",13],[224,"неде́ля","week","Уви́димся на сле́дующей неде́ле.","See you next week.","Я рабо́таю всю неде́лю.","I work all week.",13],[225,"ме́сяц","month","Я здесь уже́ ме́сяц.","I've been here for a month already.","Уви́димся че́рез ме́сяц.","See you in a month.",13],[226,"год","year","С Но́вым го́дом!","Happy New Year!","Я учу́ ру́сский уже́ год.","I've been learning Russian for a year now.",13],[227,"сего́дня","today","Что ты де́лаешь сего́дня?","What are you doing today?","Сего́дня о́чень жа́рко.","It's very hot today.",13],[228,"вчера́","yesterday","Вчера́ я был до́ма.","Yesterday I was at home.","Где ты был вчера́?","Where were you yesterday?",13],[229,"за́втра","tomorrow","Ну всё, до за́втра!","Okay, see you tomorrow!","Что ты де́лаешь за́втра?","What are you doing tomorrow?",13],[230,"сейча́с","now / right away","Я сейча́с прие́ду.","I'll be there right away.","Где ты сейча́с?","Where are you now?",13],[231,"пото́м","later / then","Я сде́лаю э́то пото́м.","I'll do it later.","Снача́ла рабо́та, пото́м о́тдых.","Work first, then rest.",13],[232,"ра́но","early","Я встаю́ ра́но.","I get up early.","Ещё ра́но, спи!","It's still early, go back to sleep!",13],[233,"по́здно","late","Уже́ по́здно, пора́ спать.","It's late, time for bed.","Лу́чше по́здно, чем никогда́.","Better late than never.",13],[234,"всегда́","always","Я всегда́ пью ко́фе у́тром.","I always have coffee in the morning.","Ты всегда́ опа́здываешь!","You're always late!",13],[235,"никогда́","never","Я никогда́ не был в Москве́.","I've never been to Moscow.","Никогда́ не сдава́йся!","Never give up!",13],[236,"иногда́","sometimes","Иногда́ я гото́влю борщ.","Sometimes I cook borscht.","Я иногда́ забыва́ю слова́.","I sometimes forget words.",13],[237,"ча́сто","often","Я ча́сто быва́ю здесь.","I come here often.","Как ча́сто ты занима́ешься?","How often do you study?",13],[238,"ре́дко","rarely","Я ре́дко смотрю́ телеви́зор.","I rarely watch TV.","Мы ре́дко ви́димся.","We rarely see each other.",13],[239,"уже́","already","Я уже́ до́ма.","I'm already home.","Ты уже́ пообе́дал?","Have you had lunch yet?",13],[240,"ещё","still / more / yet","Я ещё на рабо́те.","I'm still at work.","Ещё ча́ю, пожа́луйста.","More tea, please.",13],[241,"ско́ро","soon","Я ско́ро бу́ду.","I'll be there soon.","Ско́ро Но́вый год!","New Year is coming soon!",13],[242,"давно́","for a long time / long ago","Мы давно́ не ви́делись!","Long time no see!","Я давно́ хоте́л спроси́ть.","I've been meaning to ask for a while.",13],[243,"понеде́льник","Monday","Уви́димся в понеде́льник.","See you on Monday.","Я не люблю́ понеде́льники.","I don't like Mondays.",13],[244,"пя́тница","Friday","Ура́, наконе́ц пя́тница!","Hooray, it's finally Friday!","Что ты де́лаешь в пя́тницу?","What are you doing on Friday?",13],[245,"суббо́та","Saturday","В суббо́ту я отдыха́ю.","I rest on Saturday.","Суббо́та — мой люби́мый день.","Saturday is my favorite day.",13],[246,"воскресе́нье","Sunday","В воскресе́нье мы е́дем к ба́бушке.","On Sunday we're going to Grandma's.","Воскресе́нье — день о́тдыха.","Sunday is a day of rest.",13],[247,"выходны́е","weekend","Как прошли́ выходны́е?","How was your weekend?","Что ты де́лаешь на выходны́х?","What are you doing this weekend?",13],[248,"ле́то","summer","Я люблю́ ле́то.","I love summer.","Ле́том мы е́дем на мо́ре.","In summer we go to the seaside.",13],[249,"зима́","winter","В Росси́и холо́дная зима́.","Winter in Russia is cold.","Зимо́й я ката́юсь на лы́жах.","In winter I go skiing.",13],[250,"весна́","spring","Наконе́ц пришла́ весна́!","Spring is finally here!","Весно́й всё цветёт.","In spring everything blooms.",13],[251,"о́сень","autumn / fall","Я люблю́ золоту́ю о́сень.","I love golden autumn.","О́сенью ча́сто идёт дождь.","It often rains in autumn.",13],[252,"пра́здник","holiday / celebration","С пра́здником вас, друзья́!","Happy holidays, friends!","Како́й сего́дня пра́здник?","What's the holiday today?",13],[253,"день рожде́ния","birthday","С днём рожде́ния!","Happy birthday!","Когда́ у тебя́ день рожде́ния?","When's your birthday?",13],[254,"пого́да","weather","Кака́я сего́дня пого́да?","What's the weather like today?","Сего́дня отли́чная пого́да!","The weather is great today!",7],[255,"со́лнце","sun","Сего́дня све́тит со́лнце.","The sun is shining today.","Я сижу́ на со́лнце.","I'm sitting in the sun.",7],[256,"дождь","rain","На у́лице идёт дождь.","It's raining outside.","Я попа́л под дождь.","I got caught in the rain.",7],[257,"снег","snow","Смотри́, идёт снег!","Look, it's snowing!","Ско́лько сне́га вы́пало!","So much snow has fallen!",7],[258,"ве́тер","wind","Сего́дня си́льный ве́тер.","It's very windy today.","Окно́ откры́лось от ве́тра.","The wind blew the window open.",7],[259,"жа́рко","hot","Мне о́чень жа́рко.","I'm really hot.","Сего́дня о́чень жа́рко.","It's very hot today.",7],[260,"хо́лодно","cold","Закро́й окно́, хо́лодно!","Close the window, it's cold!","На у́лице хо́лодно.","It's cold outside.",7],[261,"тепло́","warm","Сего́дня на у́лице тепло́.","It's warm outside today.","Оде́нься тепло́, там ве́тер!","Dress warmly, it's windy out there!",7],[262,"не́бо","sky","Како́е голубо́е не́бо!","What a blue sky!","Смотри́ на не́бо!","Look at the sky!",7],[263,"мо́ре","sea","Я хочу́ на мо́ре.","I want to go to the seaside.","Мы отдыха́ли на мо́ре.","We vacationed by the sea.",7],[264,"река́","river","Пойдём гуля́ть к реке́.","Let's go for a walk by the river.","Река́ ещё холо́дная.","The river is still cold.",7],[265,"лес","forest","Мы гуля́ем в лесу́.","We're walking in the forest.","Пое́дем в лес за гриба́ми.","Let's go to the forest to pick mushrooms.",7],[266,"гора́","mountain","Мы бы́ли в гора́х.","We were in the mountains.","Кака́я высо́кая гора́!","What a tall mountain!",7],[267,"де́рево","tree","Ко́шка на де́реве!","The cat is up in the tree!","Како́е ста́рое де́рево!","What an old tree!",7],[268,"цвето́к","flower","Я купи́л тебе́ цветы́.","I bought you flowers.","Како́й краси́вый цвето́к!","What a beautiful flower!",7],[269,"приро́да","nature","Я люблю́ приро́ду.","I love nature.","Здесь така́я приро́да!","The nature here is amazing!",7],[270,"соба́ка","dog","У меня́ есть соба́ка.","I have a dog.","Я гуля́ю с соба́кой.","I'm walking the dog.",7],[271,"ко́шка","cat","Ко́шка спит на дива́не.","The cat is sleeping on the sofa.","Покорми́ ко́шку, пожа́луйста.","Feed the cat, please.",7],[272,"голова́","head","У меня́ боли́т голова́.","I have a headache.","У меня́ голова́ кру́жится.","I feel dizzy.",0],[273,"глаз","eye","У неё краси́вые глаза́.","She has beautiful eyes.","Закро́й глаза́ и слу́шай.","Close your eyes and listen.",0],[274,"рука́","hand / arm","Дай мне ру́ку.","Give me your hand.","Помо́й ру́ки пе́ред едо́й!","Wash your hands before eating!",0],[275,"нога́","leg / foot","У меня́ боли́т нога́.","My leg hurts.","Я весь день на нога́х.","I've been on my feet all day.",0],[276,"живо́т","stomach","У меня́ боли́т живо́т.","I have a stomachache.","У меня́ живо́т урчи́т.","My stomach is growling.",0],[277,"спина́","back","У меня́ боли́т спина́.","My back hurts.","Держи́ спи́ну пря́мо!","Keep your back straight!",0],[278,"зуб","tooth","У меня́ боли́т зуб.","I have a toothache.","Не забу́дь почи́стить зу́бы!","Don't forget to brush your teeth!",0],[279,"у́хо","ear","У меня́ боли́т у́хо.","My ear hurts.","Я пло́хо слы́шу э́тим у́хом.","I can't hear well in this ear.",0],[280,"нос","nose","У меня́ зало́жен нос.","My nose is stuffed up.","Не суй нос в чужи́е дела́!","Don't stick your nose in other people's business!",0],[281,"лицо́","face","У тебя́ на лице́ шокола́д.","You have chocolate on your face.","Умо́й лицо́ холо́дной водо́й.","Wash your face with cold water.",0],[282,"во́лосы","hair","У неё дли́нные во́лосы.","She has long hair.","Мне на́до подстри́чь во́лосы.","I need a haircut.",0],[283,"се́рдце","heart","У него́ до́брое се́рдце.","He has a kind heart.","Я люблю́ тебя́ всем се́рдцем.","I love you with all my heart.",0],[284,"здоро́вье","health","Как здоро́вье ма́мы?","How's your mom's health?","За ва́ше здоро́вье!","To your health!",0],[285,"лека́рство","medicine","Ты при́нял лека́рство?","Did you take your medicine?","Мне ну́жно лека́рство от ка́шля.","I need some cough medicine.",0],[286,"температу́ра","temperature / fever","У меня́ температу́ра.","I have a fever.","Кака́я сего́дня температу́ра?","What's the temperature today?",0],[287,"больно́й","sick","Я бо́лен, оста́нусь до́ма.","I'm sick, I'll stay home.","У меня́ больно́й зуб.","I have a bad tooth.",0],[288,"боле́ть","to hurt / to be ill","Что у вас боли́т?","What hurts?","Я боле́ю уже́ неде́лю.","I've been sick for a week.",0],[289,"спорт","sport / exercise","Я занима́юсь спо́ртом.","I work out.","Ты лю́бишь спорт?","Do you like sports?",0],[290,"душ","shower","Я в ду́ше!","I'm in the shower!","Я приму́ душ.","I'll take a shower.",0],[291,"рабо́та","work / job","Я иду́ на рабо́ту.","I'm going to work.","Я ещё на рабо́те.","I'm still at work.",15],[292,"о́фис","office","Я сего́дня в о́фисе.","I'm at the office today.","Наш о́фис в це́нтре.","Our office is downtown.",15],[293,"встре́ча","meeting","У меня́ встре́ча в три.","I have a meeting at three.","Я опа́здываю на встре́чу!","I'm late for a meeting!",15],[294,"вопро́с","question","Мо́жно оди́н вопро́с?","Can I ask one question?","У меня́ есть вопро́с.","I have a question.",15],[295,"отве́т","answer","Я жду отве́та.","I'm waiting for an answer.","Э́то пра́вильный отве́т!","That's the right answer!",15],[296,"сло́во","word","Я не зна́ю э́того сло́ва.","I don't know this word.","Что зна́чит э́то сло́во?","What does this word mean?",15],[297,"язы́к","language / tongue","Ру́сский язы́к — краси́вый.","Russian is a beautiful language.","Я учу́ ру́сский язы́к.","I'm learning Russian.",15],[298,"уро́к","lesson","У меня́ уро́к в пять.","I have a lesson at five.","Я опозда́л на уро́к.","I was late for the lesson.",15],[299,"дома́шнее зада́ние","homework","Ты сде́лал дома́шнее зада́ние?","Did you do your homework?","У меня́ мно́го дома́шнего зада́ния.","I have a lot of homework.",15],[300,"пробле́ма","problem","Да, без пробле́м!","Yes, no problem!","У нас пробле́ма.","We have a problem.",15],[301,"де́ло","matter / business","Приве́т, как дела́?","Hi, how are you?","В чём де́ло?","What's the matter?",15],[302,"письмо́","letter / email","Я написа́л письмо́.","I wrote a letter.","Ты получи́л моё письмо́?","Did you get my email?",15],[303,"сообще́ние","message","Я отпра́вил тебе́ сообще́ние.","I sent you a message.","Прочита́й моё сообще́ние!","Read my message!",15],[304,"и́мя","name","Како́е краси́вое и́мя!","What a beautiful name!","Как ва́ше и́мя?","What's your name?",15],[305,"но́мер","number","Дай мне свой но́мер.","Give me your number.","Како́й но́мер ко́мнаты?","What's the room number?",15],[306,"пра́вда","truth / really","Неуже́ли э́то пра́вда?","Is that really true?","Скажи́ мне пра́вду.","Tell me the truth.",15],[307,"иде́я","idea","Э́то хоро́шая иде́я!","That's a good idea!","У меня́ есть иде́я.","I have an idea.",15],[308,"по́мощь","help","Мне нужна́ по́мощь.","I need help.","Спаси́бо за по́мощь!","Thanks for the help!",15],[309,"оши́бка","mistake","Я сде́лал оши́бку.","I made a mistake.","Тут, ка́жется, оши́бка.","I think there's a mistake here.",15],[310,"исто́рия","story / history","Кака́я смешна́я исто́рия!","What a funny story!","Я люблю́ исто́рию Росси́и.","I love Russian history.",15],[311,"фильм","movie","Како́й хоро́ший фильм!","What a good movie!","Пойдём на фильм?","Shall we go see a movie?",15],[312,"му́зыка","music","Я люблю́ ру́сскую му́зыку.","I love Russian music.","Кака́я гро́мкая му́зыка!","What loud music!",15],[313,"пе́сня","song","Кака́я краси́вая пе́сня!","What a beautiful song!","Я зна́ю э́ту пе́сню!","I know this song!",15],[314,"игра́","game","Э́то про́сто игра́.","It's just a game.","Дава́й сыгра́ем в игру́!","Let's play a game!",15],[315,"профе́ссия","profession","Кто вы по профе́ссии?","What do you do for a living?","Кака́я у тебя́ профе́ссия?","What's your profession?",15],[316,"студе́нт","student","Я студе́нт, учу́ ру́сский.","I'm a student, learning Russian.","Мы бы́ли студе́нтами вме́сте.","We were students together.",15],[317,"экза́мен","exam","У меня́ за́втра экза́мен!","I have an exam tomorrow!","Я сдал экза́мен!","I passed the exam!",15],[318,"интерне́т","internet","Тут есть интерне́т?","Is there internet here?","Я нашёл э́то в интерне́те.","I found it on the internet.",15],[319,"де́ньги","money","У меня́ нет де́нег.","I don't have any money.","Де́ньги не пробле́ма.","Money isn't a problem.",11],[320,"цена́","price","Кака́я цена́ у э́той ку́ртки?","What's the price of this jacket?","Э́то хоро́шая цена́!","That's a good price!",11],[321,"рубль","ruble","Э́то сто́ит сто рубле́й.","It costs a hundred rubles.","У меня́ то́лько оди́н рубль.","I only have one ruble.",11],[322,"сда́ча","change (money)","Вот ва́ша сда́ча.","Here's your change.","Сда́чи не на́до, спаси́бо.","Keep the change, thanks.",11],[323,"ски́дка","discount","У вас есть ски́дка?","Do you have a discount?","Я купи́л э́то со ски́дкой.","I got it on sale.",11],[324,"паке́т","(plastic) bag","Вам ну́жен паке́т?","Do you need a bag?","Да, оди́н паке́т, пожа́луйста.","Yes, one bag, please.",11],[325,"ка́сса","checkout / cash desk","Скажи́те, где ка́сса?","Excuse me, where's the checkout?","Плати́те в ка́ссу.","Pay at the cash desk.",11],[326,"разме́р","size","Како́й у вас разме́р?","What size are you?","Есть друго́й разме́р?","Do you have another size?",11],[327,"нали́чные","cash","Мо́жно заплати́ть нали́чными?","Can I pay in cash?","У меня́ нет нали́чных.","I don't have any cash.",11],[328,"проду́кты","groceries","Я купи́л проду́кты.","I bought groceries.","Ну́жно купи́ть проду́кты.","We need to buy groceries.",11],[329,"чек","receipt","Вам ну́жен чек?","Do you need the receipt?","Сохрани́ чек, пожа́луйста.","Keep the receipt, please.",11],[330,"до́рого","expensive (it's ...)","Э́то сли́шком до́рого.","That's too expensive.","Здесь всё до́рого.","Everything is expensive here.",11],[331,"дёшево","cheap (it's ...)","Тут дёшево и вку́сно.","It's cheap and tasty here.","Я купи́л э́то дёшево.","I got it cheap.",11],[332,"любо́вь","love","Э́то любо́вь с пе́рвого взгля́да!","It's love at first sight!","Я ве́рю в любо́вь.","I believe in love.",4],[333,"рад","glad","Я рад тебя́ ви́деть!","I'm glad to see you!","О́чень ра́да познако́миться!","Very nice to meet you! (said by a woman)",4],[334,"уста́лый","tired","Я так уста́л!","I'm so tired!","У тебя́ уста́лый вид.","You look tired.",4],[335,"голо́дный","hungry","Я о́чень голо́дный!","I'm really hungry!","Ты не голо́дная?","Aren't you hungry? (to a woman)",4],[336,"гото́в","ready","Всё, я гото́в!","Okay, I'm ready!","Иди́ есть, у́жин гото́в!","Come eat, dinner's ready!",4],[337,"согла́сен","agree","Я согла́сен с тобо́й.","I agree with you.","Ты со мной согла́сна?","Do you agree with me? (to a woman)",4],[338,"за́нят","busy","Я сейча́с за́нят.","I'm busy right now.","Ты занята́ за́втра?","Are you busy tomorrow? (to a woman)",4],[339,"до́лжен","must / have to","Я до́лжен идти́.","I have to go.","Ты должна́ мне помо́чь!","You have to help me! (to a woman)",4],[340,"ску́чно","boring / bored","Мне здесь ску́чно.","I'm bored here.","Тут так ску́чно!","It's so boring here!",4],[341,"интере́сно","interesting","Как э́то интере́сно!","How interesting!","Мне интере́сно, что он ска́жет.","I wonder what he'll say.",4],[342,"стра́шно","scary / scared","Мне немно́го стра́шно.","I'm a little scared.","Не бо́йся, э́то не стра́шно.","Don't be afraid, it's not scary.",4],[343,"жаль","a pity / sorry","Как жаль, что ты уезжа́ешь!","What a pity you're leaving!","Мне о́чень жаль.","I'm very sorry.",4],[344,"настрое́ние","mood","У меня́ хоро́шее настрое́ние.","I'm in a good mood.","Как настрое́ние сего́дня?","How are you feeling today?",4],[345,"счастли́вый","happy","Я о́чень счастли́в!","I'm very happy!","Счастли́вого тебе́ пути́!","Have a safe trip!",4],[346,"гру́стно","sad","Мне сего́дня гру́стно.","I feel sad today.","Почему́ тебе́ гру́стно?","Why are you sad?",4],[347,"быть","to be","Я бу́ду до́ма ве́чером.","I'll be home in the evening.","Где ты был вчера́?","Where were you yesterday?",3],[348,"есть","to eat","Я хочу́ есть!","I'm hungry! (lit. I want to eat)","Что ты ешь?","What are you eating?",3],[349,"пить","to drink","Что ты пьёшь?","What are you drinking?","Я не пью ко́фе.","I don't drink coffee.",3],[350,"идти́","to go (on foot, now)","Куда́ ты идёшь?","Where are you going?","На у́лице идёт снег.","It's snowing outside.",3],[351,"ходи́ть","to go (on foot, regularly)","Я хожу́ в спортза́л.","I go to the gym.","Ты ходи́л в магази́н?","Did you go to the store?",3],[352,"е́хать","to go (by vehicle, now)","Я е́ду домо́й.","I'm heading home.","Куда́ мы е́дем?","Where are we going?",3],[353,"е́здить","to go (by vehicle, regularly)","Я е́зжу на рабо́ту на метро́.","I take the metro to work.","Ты е́здил в Росси́ю?","Have you been to Russia?",3],[354,"де́лать","to do / to make","Что ты де́лаешь?","What are you doing?","Что мне де́лать?","What should I do?",3],[355,"сде́лать","to do / make (and finish)","Я всё сде́лал.","I've done everything.","Сде́лай э́то, пожа́луйста.","Please do it.",3],[356,"говори́ть","to speak / to say","Вы говори́те по-англи́йски?","Do you speak English?","Говори́ ме́дленнее, пожа́луйста.","Speak more slowly, please.",3],[357,"сказа́ть","to say / to tell","Как сказа́ть по-ру́сски «hello»?","How do you say \"hello\" in Russian?","Что он сказа́л?","What did he say?",3],[358,"знать","to know","Я не зна́ю.","I don't know.","Ты зна́ешь, где он?","Do you know where he is?",3],[359,"понима́ть","to understand","Я не понима́ю.","I don't understand.","Вы меня́ понима́ете?","Do you understand me?",3],[360,"поня́ть","to understand (get it)","А, тепе́рь я по́нял!","Oh, now I get it!","Ты всё поняла́?","Did you understand everything? (to a woman)",3],[361,"ду́мать","to think","Я ду́маю, да.","I think so.","О чём ты ду́маешь?","What are you thinking about?",3],[362,"хоте́ть","to want","Я хочу́ ко́фе.","I want a coffee.","Что ты хо́чешь?","What do you want?",3],[363,"мочь","can / to be able","Я не могу́.","I can't.","Мо́жешь мне помо́чь?","Can you help me?",3],[364,"люби́ть","to love / to like","Я люблю́ тебя́.","I love you.","Что ты лю́бишь де́лать?","What do you like to do?",3],[365,"нра́виться","to like (to be pleasing)","Мне нра́вится э́тот го́род.","I like this city.","Тебе́ понра́вился фильм?","Did you like the movie?",3],[366,"жить","to live","Где ты живёшь?","Where do you live?","Я живу́ в Пари́же.","I live in Paris.",3],[367,"рабо́тать","to work","Где ты рабо́таешь?","Where do you work?","Банкома́т не рабо́тает.","The ATM isn't working.",3],[368,"учи́ть","to learn / to study","Я учу́ ру́сский.","I'm learning Russian.","Учи́ но́вые слова́!","Learn the new words!",3],[369,"учи́ться","to study (at a school)","Я учу́сь в университе́те.","I study at university.","Где ты у́чишься?","Where do you study?",3],[370,"чита́ть","to read","Что ты чита́ешь?","What are you reading?","Я люблю́ чита́ть.","I love reading.",3],[371,"писа́ть","to write","Пиши́ мне ча́ще!","Write to me more often!","Я пишу́ письмо́.","I'm writing a letter.",3],[372,"слу́шать","to listen","Слу́шай меня́ внима́тельно!","Listen to me carefully!","Я слу́шаю му́зыку.","I'm listening to music.",3],[373,"слы́шать","to hear","Я тебя́ не слы́шу.","I can't hear you.","Ты слы́шал но́вость?","Did you hear the news?",3],[374,"смотре́ть","to watch / to look","Смотри́, како́й снег!","Look at all that snow!","Я смотрю́ фильм.","I'm watching a movie.",3],[375,"ви́деть","to see","Я тебя́ ви́жу!","I see you!","Ты ви́дел мои́ ключи́?","Have you seen my keys?",3],[376,"спать","to sleep","Я хочу́ спать.","I'm sleepy. (lit. I want to sleep)","Ты уже́ спишь?","Are you asleep already?",3],[377,"встава́ть","to get up","Я встаю́ в семь.","I get up at seven.","Встава́й, уже́ по́здно!","Get up, it's late!",3],[378,"сиде́ть","to sit","Сиди́, я сам.","Stay seated, I'll do it.","Я сижу́ в кафе́.","I'm sitting in a café.",3],[379,"стоя́ть","to stand","Почему́ ты стои́шь? Сади́сь!","Why are you standing? Sit down!","Маши́на стои́т у до́ма.","The car is parked by the house.",3],[380,"лежа́ть","to lie (be lying)","Ключи́ лежа́т на столе́.","The keys are on the table.","Я лежу́ на дива́не.","I'm lying on the sofa.",3],[381,"положи́ть","to put (lay down)","Положи́ ключи́ на стол.","Put the keys on the table.","Куда́ ты положи́л па́спорт?","Where did you put the passport?",3],[382,"брать","to take","Я всегда́ беру́ зо́нтик.","I always take an umbrella.","Не бери́ мою́ ру́чку!","Don't take my pen!",3],[383,"взять","to take (once)","Я возьму́ сала́т.","I'll have the salad.","Возьми́ ку́ртку, хо́лодно!","Take a jacket, it's cold!",3],[384,"дать","to give","Да́йте, пожа́луйста, меню́.","The menu, please.","Я дам тебе́ кни́гу.","I'll give you the book.",3],[385,"купи́ть","to buy","Что тебе́ купи́ть?","What should I get you?","Я купи́л хлеб.","I bought bread.",3],[386,"плати́ть","to pay","Сего́дня я плачу́!","Tonight it's on me!","Где мо́жно плати́ть?","Where can I pay?",3],[387,"сто́ить","to cost","Ско́лько э́то сто́ит?","How much is this?","Э́то сто́ит сто рубле́й.","It costs a hundred rubles.",3],[388,"ждать","to wait","Я жду тебя́!","I'm waiting for you!","Подожди́ мину́тку, я сейча́с!","Wait a sec, I'll be right there!",3],[389,"помо́чь","to help","Помоги́те, пожа́луйста, с су́мкой!","Could you help me with the bag, please?","Мо́жно вам помо́чь?","Can I help you?",3],[390,"звони́ть","to call","Я тебе́ позвоню́.","I'll call you.","Кто тебе́ звони́т?","Who's calling you?",3],[391,"спроси́ть","to ask","Мо́жно вас спроси́ть?","May I ask you something?","Спроси́ у ма́мы.","Ask Mom.",3],[392,"отве́тить","to answer","Отве́ть на вопро́с.","Answer the question.","Он не отвеча́ет.","He's not answering.",3],[393,"иска́ть","to look for","Что ты и́щешь?","What are you looking for?","Я ищу́ ключи́.","I'm looking for my keys.",3],[394,"найти́","to find","Я нашёл ключи́!","I found the keys!","Где найти́ такси́?","Where can I find a taxi?",3],[395,"потеря́ть","to lose","Я потеря́л телефо́н!","I lost my phone!","Не потеря́й биле́т!","Don't lose the ticket!",3],[396,"откры́ть","to open","Откро́й окно́, пожа́луйста.","Open the window, please.","Магази́н ещё откры́т?","Is the store still open?",3],[397,"закры́ть","to close","Закро́й дверь, пожа́луйста!","Close the door, please!","Во ско́лько закрыва́ется музе́й?","What time does the museum close?",3],[398,"начина́ть","to begin","Когда́ начина́ется фильм?","When does the movie start?","Ну что, начнём уро́к?","So, shall we start the lesson?",3],[399,"зако́нчить","to finish","Я зако́нчил рабо́ту.","I've finished work.","Когда́ ты зако́нчишь?","When will you be done?",3],[400,"прийти́","to come / to arrive","Когда́ ты придёшь?","When are you coming?","Он уже́ пришёл.","He's already here.",3],[401,"уйти́","to leave","Не уходи́, пожа́луйста!","Please don't go!","Он уже́ ушёл.","He's already left.",3],[402,"верну́ться","to come back","Я верну́сь в пять.","I'll be back at five.","Когда́ ты вернёшься?","When will you be back?",3],[403,"игра́ть","to play","Де́ти игра́ют в па́рке.","The kids are playing in the park.","Ты игра́ешь на гита́ре?","Do you play the guitar?",3],[404,"гото́вить","to cook / to prepare","Что ты гото́вишь?","What are you cooking?","Я пригото́влю у́жин.","I'll make dinner.",3],[405,"отдыха́ть","to rest / to relax","Не меша́й, я отдыха́ю.","Don't bother me, I'm resting.","Где вы отдыха́ли?","Where did you go on vacation?",3],[406,"гуля́ть","to go for a walk","Пойдём гуля́ть в парк!","Let's go for a walk in the park!","Я гуля́ю с соба́кой.","I'm walking the dog.",3],[407,"встре́титься","to meet (up)","Дава́й встре́тимся за́втра.","Let's meet tomorrow.","Где мы встреча́емся?","Where are we meeting?",3],[408,"по́мнить","to remember","Я тебя́ по́мню!","I remember you!","Ты по́мнишь моё и́мя?","Do you remember my name?",3],[409,"забы́ть","to forget","Я забы́л ключи́!","I forgot my keys!","Не забу́дь позвони́ть!","Don't forget to call!",3],[410,"показа́ть","to show","Покажи́ мне, как э́то де́лать.","Show me how to do it.","Я покажу́ тебе́ го́род.","I'll show you the city.",3],[411,"объясни́ть","to explain","Объясни́те, пожа́луйста, ещё раз.","Please explain once more.","Я не могу́ объясни́ть.","I can't explain it.",3],[412,"повтори́ть","to repeat","Повтори́те, пожа́луйста, ме́дленно.","Please repeat that slowly.","Я повторя́ю слова́ ка́ждый день.","I review words every day.",3],[413,"попро́бовать","to try / to taste","Попро́буй мой борщ!","Try my borscht!","Хорошо́, я попро́бую.","Okay, I'll try.",3],[414,"боя́ться","to be afraid","Не бо́йся, соба́ка до́брая!","Don't be scared, the dog is friendly!","Я бою́сь соба́к.","I'm afraid of dogs.",3],[415,"волнова́ться","to worry","Не волну́йся, всё бу́дет хорошо́!","Don't worry, everything will be fine!","Я о́чень волну́юсь.","I'm really nervous.",3],[416,"смея́ться","to laugh","Почему́ ты смеёшься?","Why are you laughing?","Мы смея́лись весь ве́чер.","We laughed all evening.",3],[417,"петь","to sing","Ты поёшь в карао́ке?","Do you sing karaoke?","Она́ краси́во поёт.","She sings beautifully.",3],[418,"танцева́ть","to dance","Пойдём танцева́ть сего́дня!","Let's go dancing tonight!","Я не уме́ю танцева́ть.","I can't dance.",3],[419,"ве́рить","to believe","Я тебе́ ве́рю.","I believe you.","Не ве́рю, э́то шу́тка!","I don't believe it, it's a joke!",3],[420,"опа́здывать","to be late","Извини́, я опа́здываю!","Sorry, I'm running late!","Не опа́здывай за́втра!","Don't be late tomorrow!",3],[421,"успе́ть","to make it (in time)","Мы успе́ем на по́езд?","Will we make the train?","Я не успе́л на по́езд.","I missed the train.",3],[422,"торопи́ться","to hurry","Извини́, я тороплю́сь!","Sorry, I'm in a hurry!","Не торопи́сь, у нас есть вре́мя.","Take your time, we have time.",3],[423,"путеше́ствовать","to travel","Я люблю́ путеше́ствовать.","I love traveling.","Мы путеше́ствуем по Росси́и.","We're traveling around Russia.",3],[424,"уме́ть","can / know how to","Ты уме́ешь пла́вать?","Can you swim?","Я не уме́ю гото́вить.","I don't know how to cook.",3],[425,"звать","to call (by name)","Как тебя́ зову́т?","What's your name?","Меня́ зову́т Поли́на.","My name is Polina.",3],[426,"сади́ться","to sit down","Сади́тесь, пожа́луйста, за стол.","Please, sit down at the table.","Ся́дем у окна́?","Shall we sit by the window?",3],[427,"ложи́ться","to lie down / to go to bed","Я ложу́сь спать.","I'm going to bed.","Во ско́лько ты ложи́шься?","What time do you go to bed?",3],[428,"просну́ться","to wake up","Я то́лько просну́лся.","I just woke up.","Просыпа́йся, уже́ де́сять!","Wake up, it's already ten!",3],[429,"одева́ться","to get dressed","Я одева́юсь, подожди́!","I'm getting dressed, wait!","Оде́нься потепле́е, там хо́лодно!","Dress warmer, it's cold out there!",3],[430,"убира́ть","to tidy up / to clean","Я убира́ю кварти́ру.","I'm cleaning the apartment.","Убери́ в ко́мнате!","Tidy up your room!",3],[431,"носи́ть","to wear / to carry","Я ношу́ очки́.","I wear glasses.","Она́ всегда́ но́сит пла́тья.","She always wears dresses.",3],[432,"принести́","to bring","Принеси́ мне воды́.","Bring me some water.","Что тебе́ принести́?","What can I bring you?",3],[433,"получи́ть","to get / to receive","Я получи́л твоё письмо́.","I got your letter.","Ты получи́л посы́лку?","Did you get the package?",3],[434,"отпра́вить","to send","Я отпра́вил тебе́ фо́то.","I sent you a photo.","Отпра́вь мне а́дрес.","Send me the address.",3],[435,"пригласи́ть","to invite","Я приглаша́ю тебя́ в кино́.","I'm inviting you to the movies.","Спаси́бо, что пригласи́л!","Thanks for inviting me!",3],[436,"реши́ть","to decide / to solve","Я реши́л оста́ться.","I decided to stay.","Реши́ сам, что лу́чше.","Decide for yourself what's best.",3],[437,"вы́брать","to choose","Вы уже́ вы́брали?","Have you decided? (when ordering)","Я не могу́ вы́брать.","I can't choose.",3],[438,"оста́ться","to stay","Я оста́нусь до́ма.","I'll stay home.","Оста́нься ещё немно́го!","Stay a little longer!",3],[439,"мыть","to wash","Я мо́ю посу́ду.","I'm doing the dishes.","Помо́й ру́ки пе́ред едо́й!","Wash your hands before eating!",3],[440,"хоро́ший","good","Хоро́шего вам дня!","Have a nice day!","Он хоро́ший друг.","He's a good friend.",2],[441,"плохо́й","bad","У меня́ плохо́й день.","I'm having a bad day.","Э́то не плоха́я иде́я.","That's not a bad idea.",2],[442,"большо́й","big","У них большо́й дом.","They have a big house.","Большо́е вам спаси́бо!","Thank you very much!",2],[443,"ма́ленький","small","У меня́ ма́ленькая кварти́ра.","I have a small apartment.","Когда́ я был ма́леньким...","When I was little...",2],[444,"но́вый","new","Э́то но́вый телефо́н?","Is that a new phone?","С Но́вым го́дом!","Happy New Year!",2],[445,"ста́рый","old","Э́то мой ста́рый друг.","This is an old friend of mine.","Мы живём в ста́ром до́ме.","We live in an old building.",2],[446,"молодо́й","young","Он ещё молодо́й.","He's still young.","Кака́я молода́я ма́ма!","What a young mom!",2],[447,"краси́вый","beautiful","Кака́я краси́вая у́лица!","What a beautiful street!","Ты сего́дня о́чень краси́вая.","You look beautiful today.",2],[448,"вку́сный","tasty / delicious","Како́й вку́сный суп!","What a delicious soup!","Спаси́бо, бы́ло о́чень вку́сно!","Thanks, it was delicious!",2],[449,"бы́стрый","fast","Э́то са́мый бы́стрый по́езд.","This is the fastest train.","Он о́чень бы́стро говори́т.","He speaks very fast.",2],[450,"ме́дленный","slow","Како́й ме́дленный интерне́т!","What slow internet!","Говори́те ме́дленнее, пожа́луйста.","Please speak more slowly.",2],[451,"лёгкий","easy / light","Э́то лёгкий вопро́с.","That's an easy question.","Су́мка совсе́м лёгкая.","The bag is really light.",2],[452,"тру́дный","difficult","Ру́сский — тру́дный язы́к?","Is Russian a difficult language?","У меня́ был тру́дный день.","I had a hard day.",2],[453,"интере́сный","interesting","Э́то интере́сная кни́га.","This is an interesting book.","Како́й интере́сный челове́к!","What an interesting person!",2],[454,"горя́чий","hot (to the touch)","Осторо́жно, чай горя́чий!","Careful, the tea is hot!","Хочу́ горя́чего ча́я.","I want some hot tea.",2],[455,"холо́дный","cold","У вас пи́во холо́дное?","Is your beer cold?","Да́йте холо́дной воды́.","Some cold water, please.",2],[456,"тёплый","warm","Сего́дня тёплый день.","It's a warm day today.","Возьми́ тёплую ку́ртку.","Take a warm jacket.",2],[457,"чи́стый","clean","Тут о́чень чи́сто.","It's very clean here.","Дай мне чи́стую таре́лку.","Give me a clean plate.",2],[458,"пусто́й","empty","Наш холоди́льник пусто́й.","Our fridge is empty.","Но́чью у́лицы пусты́е.","At night the streets are empty.",2],[459,"свобо́дный","free (available)","Э́то ме́сто свобо́дно?","Is this seat free?","У тебя́ есть свобо́дное вре́мя?","Do you have any free time?",2],[460,"ва́жный","important","Э́то о́чень ва́жно.","This is very important.","У меня́ ва́жная встре́ча.","I have an important meeting.",2],[461,"люби́мый","favorite / beloved","Э́то моя́ люби́мая пе́сня.","This is my favorite song.","Како́й твой люби́мый фильм?","What's your favorite movie?",2],[462,"ру́сский","Russian","Я учу́ ру́сский язы́к.","I'm learning Russian.","Я люблю́ ру́сскую ку́хню.","I love Russian food.",2],[463,"англи́йский","English","Вы говори́те по-англи́йски?","Do you speak English?","Есть меню́ на англи́йском?","Is there a menu in English?",2],[464,"высо́кий","tall / high","Он о́чень высо́кий.","He's very tall.","Кака́я высо́кая гора́!","What a high mountain!",2],[465,"дли́нный","long","Како́й дли́нный день!","What a long day!","У неё дли́нные во́лосы.","She has long hair.",2],[466,"коро́ткий","short","Э́то коро́ткий фильм.","It's a short film.","У меня́ коро́ткий вопро́с.","I have a quick question.",2],[467,"тяжёлый","heavy / hard","Чемода́н о́чень тяжёлый.","The suitcase is very heavy.","У меня́ была́ тяжёлая неде́ля.","I had a rough week.",2],[468,"до́брый","kind","До́брое у́тро, ма́ма!","Good morning, Mom!","Она́ о́чень до́брая.","She's very kind.",2],[469,"у́мный","smart","Ты тако́й у́мный!","You're so smart!","Кака́я у́мная соба́ка!","What a smart dog!",2],[470,"весёлый","cheerful / fun","Он о́чень весёлый.","He's a lot of fun.","Бы́ло о́чень ве́село!","It was a lot of fun!",2],[471,"после́дний","last","Э́то после́дний авто́бус?","Is this the last bus?","В после́дний раз!","For the last time!",2],[472,"пе́рвый","first","Э́то мой пе́рвый раз.","It's my first time.","Мы живём на пе́рвом этаже́.","We live on the first floor.",2],[473,"сле́дующий","next","Вы сле́дующий в о́череди?","Are you next in line?","Уви́димся на сле́дующей неде́ле.","See you next week.",2],[474,"ка́ждый","every / each","Я бе́гаю ка́ждый день.","I go running every day.","Ка́ждое у́тро я пью ко́фе.","Every morning I drink coffee.",2],[475,"друго́й","other / another","Да́йте друго́й разме́р.","Give me another size.","Э́то друга́я исто́рия.","That's a different story.",2],[476,"бе́лый","white","Мне бе́лое вино́.","White wine for me.","Она́ в бе́лом пла́тье.","She's in a white dress.",2],[477,"чёрный","black","Мне чёрный ко́фе.","Black coffee for me.","Где моя́ чёрная ку́ртка?","Where's my black jacket?",2],[478,"кра́сный","red","Мне кра́сное вино́.","Red wine for me.","Она́ в кра́сном пла́тье.","She's in a red dress.",2],[479,"здесь","here","Ма́ма, я здесь!","Mom, I'm over here!","Мо́жно здесь сесть?","Can I sit here?",14],[480,"там","there","Кто там стучи́т?","Who's knocking?","Я там никогда́ не был.","I've never been there.",14],[481,"далеко́","far","Э́то далеко́ отсю́да?","Is it far from here?","Я живу́ далеко́ от це́нтра.","I live far from downtown.",14],[482,"бли́зко","close / near","Э́то бли́зко, мо́жно пешко́м.","It's close, you can walk.","Метро́ совсе́м бли́зко.","The metro is really close.",14],[483,"ря́дом","next to / nearby","Сади́сь ря́дом со мной!","Sit next to me!","Апте́ка ря́дом с до́мом.","The pharmacy is next to the house.",14],[484,"вме́сте","together","Пойдём туда́ вме́сте!","Let's go there together!","Мы рабо́таем вме́сте.","We work together.",14],[485,"то́же","too / also","Я то́же тебя́ люблю́!","I love you too!","Я то́же так ду́маю.","I think so too.",14],[486,"то́лько","only / just","Я то́лько что пришёл.","I just got here.","То́лько не сего́дня!","Just not today!",14],[487,"почти́","almost","Я почти́ гото́в.","I'm almost ready.","Мы почти́ пришли́.","We're almost there.",14],[488,"наве́рное","probably","Наве́рное, ты прав.","You're probably right.","Он, наве́рное, уже́ спит.","He's probably asleep already.",14],[489,"коне́чно","of course","Коне́чно, я помогу́!","Of course I'll help!","Ну коне́чно, приходи́!","Of course, come over!",14],[490,"обы́чно","usually","Я обы́чно встаю́ ра́но.","I usually get up early.","Что ты обы́чно ешь на за́втрак?","What do you usually have for breakfast?",14],[491,"сно́ва","again","Ты сно́ва опозда́л!","You're late again!","Рад сно́ва тебя́ ви́деть.","Glad to see you again.",14],[492,"пря́мо","straight (ahead)","Иди́те пря́мо до све́тофора.","Go straight ahead to the traffic light.","Метро́ пря́мо и напра́во.","The metro is straight ahead and to the right.",14],[493,"нале́во","to the left","Здесь поверни́те нале́во.","Turn left here.","Туале́т нале́во по коридо́ру.","The restroom is down the hall on the left.",14],[494,"напра́во","to the right","По́сле мо́ста напра́во.","After the bridge, turn right.","Магази́н напра́во от вас.","The store is on your right.",14],[495,"гро́мко","loudly","Не говори́ так гро́мко!","Don't talk so loud!","Му́зыка игра́ет гро́мко.","The music is loud.",14],[496,"ти́хо","quietly / quiet","Ти́хо, ребёнок спит!","Shh, the baby's sleeping!","Здесь так ти́хо.","It's so quiet here.",14],[497,"пра́вильно","correctly / right","Да, всё пра́вильно!","Yes, that's all correct!","Я пра́вильно говорю́?","Am I saying it correctly?",14],[498,"дава́й","let's / come on","Дава́й пойдём в кино́!","Let's go to the movies!","Дава́йте начнём уро́к!","Let's start the lesson!",14],[499,"ла́дно","okay / fine","Ла́дно, я согла́сен.","Okay, I agree.","Ну ла́дно, пока́!","Alright then, bye!",14],[500,"по́сле","after","Уви́димся по́сле рабо́ты.","See you after work.","По́сле обе́да я сплю.","I nap after lunch.",14]]};

const STORAGE_KEY = 'ruso500_progress_v1';
let progress = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');

let state = {
  appMode: 'FLASHCARD', // FLASHCARD or QUIZ
  category: 'ALL',
  direction: 'EN_RU',   // EN_RU or RU_EN
  filter: 'ALL',        // ALL, REVIEW, UNSEEN
  deck: [],
  index: 0,
  step: 'FRONT',        // FRONT -> STUDY -> GRADE
  quizOptions: [],
  quizAnswered: false,
  quizSelectedId: null,
  quizHits: 0,
  quizMisses: 0
};

// Elements
const categorySelect = document.getElementById('categorySelect');
const directionSelect = document.getElementById('directionSelect');
const typeBtns = document.querySelectorAll('.type-btn');
const modeTabs = document.querySelectorAll('.mode-tab');
const reviewCountEl = document.getElementById('reviewCount');
const masteredCountEl = document.getElementById('masteredCount');
const subtitleText = document.getElementById('subtitleText');
const cardCounter = document.getElementById('cardCounter');
const progressFill = document.getElementById('progressFill');
const cardIdLabel = document.getElementById('cardIdLabel');
const quizScoreBar = document.getElementById('quizScoreBar');
const quizHitsEl = document.getElementById('quizHits');
const quizMissesEl = document.getElementById('quizMisses');

const flashcard = document.getElementById('flashcard');
const emptyState = document.getElementById('emptyState');
const cardCategory = document.getElementById('cardCategory');
const cardStatusBadge = document.getElementById('cardStatusBadge');
const promptLabel = document.getElementById('promptLabel');
const frontText = document.getElementById('frontText');
const backText = document.getElementById('backText');
const speakWordBtn = document.getElementById('speakWordBtn');
const speakAllBtn = document.getElementById('speakAllBtn');
const quizOptionsBox = document.getElementById('quizOptionsBox');
const examplesBox = document.getElementById('examplesBox');
const ex1Ru = document.getElementById('ex1Ru');
const ex1En = document.getElementById('ex1En');
const ex2Ru = document.getElementById('ex2Ru');
const ex2En = document.getElementById('ex2En');

const showAnswerBtn = document.getElementById('showAnswerBtn');
const reviewPhaseRow = document.getElementById('reviewPhaseRow');
const gradePhaseRow = document.getElementById('gradePhaseRow');

// Populate categories
DATA.categories.forEach((cat, idx) => {
  const count = DATA.words.filter(w => w[7] === idx).length;
  const opt = document.createElement('option');
  opt.value = String(idx);
  opt.textContent = `${cat} (${count})`;
  categorySelect.appendChild(opt);
});

function cleanStress(text) {
  return text.replace(/\u0301/g, '');
}

function speakRussian(texts, rate = 0.88) {
  if (!('speechSynthesis' in window)) return;
  window.speechSynthesis.cancel();
  const list = Array.isArray(texts) ? texts : [texts];
  list.forEach((t, i) => {
    const utter = new SpeechSynthesisUtterance(cleanStress(t));
    utter.lang = 'ru-RU';
    utter.rate = i === 0 ? 0.85 : rate;
    window.speechSynthesis.speak(utter);
  });
}

function showToast(msg) {
  const toast = document.getElementById('toast');
  toast.textContent = msg;
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 1500);
}

function updateStats() {
  let mastered = 0;
  let review = 0;
  Object.values(progress).forEach(v => {
    if (v === 'mastered') mastered++;
    if (v === 'review') review++;
  });
  masteredCountEl.textContent = mastered;
  reviewCountEl.textContent = review;
  quizHitsEl.textContent = state.quizHits;
  quizMissesEl.textContent = state.quizMisses;
}

function shuffleArray(arr) {
  const copy = [...arr];
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [copy[i], copy[j]] = [copy[j], copy[i]];
  }
  return copy;
}

function generateQuizOptions(targetWord) {
  // Prefer distractors from the same category first, fallback to any word
  const sameCat = DATA.words.filter(w => w[0] !== targetWord[0] && w[7] === targetWord[7]);
  const others = DATA.words.filter(w => w[0] !== targetWord[0] && w[7] !== targetWord[7]);
  const pool = [...shuffleArray(sameCat), ...shuffleArray(others)];

  const chosen = [targetWord];
  const seenLabels = new Set([state.direction === 'EN_RU' ? targetWord[1] : targetWord[2]]);

  for (const candidate of pool) {
    if (chosen.length >= 4) break;
    const label = state.direction === 'EN_RU' ? candidate[1] : candidate[2];
    if (!seenLabels.has(label)) {
      seenLabels.add(label);
      chosen.push(candidate);
    }
  }
  return shuffleArray(chosen);
}

function prepareCardState() {
  state.step = 'FRONT';
  state.quizAnswered = false;
  state.quizSelectedId = null;
  if (state.appMode === 'QUIZ' && state.deck.length > 0) {
    state.quizOptions = generateQuizOptions(state.deck[state.index]);
  }
}

function rebuildDeck(keepCurrentId = null) {
  let filtered = DATA.words.filter(w => {
    const id = w[0];
    const catIdx = w[7];
    if (state.category !== 'ALL' && String(catIdx) !== state.category) return false;
    const status = progress[id];
    if (state.filter === 'REVIEW' && status !== 'review') return false;
    if (state.filter === 'UNSEEN' && status) return false;
    return true;
  });

  if (state.appMode === 'QUIZ') {
    filtered = shuffleArray(filtered);
  }

  state.deck = filtered;

  if (keepCurrentId !== null) {
    const foundIdx = state.deck.findIndex(w => w[0] === keepCurrentId);
    state.index = foundIdx >= 0 ? foundIdx : 0;
  } else {
    state.index = 0;
  }
  prepareCardState();
  renderCard();
}

function renderQuizOptions(currentWord) {
  quizOptionsBox.innerHTML = '';
  state.quizOptions.forEach(optWord => {
    const btn = document.createElement('button');
    btn.className = 'quiz-opt';
    const label = state.direction === 'EN_RU' ? optWord[1] : optWord[2];
    const spanText = document.createElement('span');
    spanText.textContent = label;
    btn.appendChild(spanText);

    if (state.quizAnswered) {
      btn.disabled = true;
      const badge = document.createElement('span');
      if (optWord[0] === currentWord[0]) {
        btn.classList.add('correct');
        badge.textContent = '✓';
        btn.appendChild(badge);
      } else if (optWord[0] === state.quizSelectedId) {
        btn.classList.add('wrong');
        badge.textContent = '✕';
        btn.appendChild(badge);
      }
    } else {
      btn.addEventListener('click', () => handleQuizChoice(optWord, currentWord));
    }

    quizOptionsBox.appendChild(btn);
  });
}

function handleQuizChoice(chosenWord, currentWord) {
  if (state.quizAnswered) return;
  state.quizAnswered = true;
  state.quizSelectedId = chosenWord[0];
  const isCorrect = chosenWord[0] === currentWord[0];

  if (isCorrect) {
    state.quizHits++;
    showToast('✓ ¡Correcto!');
  } else {
    state.quizMisses++;
    // Automatically flag missed words for review
    progress[currentWord[0]] = 'review';
    localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
    showToast('✕ Marcada para repasar');
  }

  state.step = 'STUDY';
  renderCard();
  speakRussian([currentWord[1], currentWord[3]]);
}

function renderCard() {
  updateStats();
  quizScoreBar.classList.toggle('hidden', state.appMode !== 'QUIZ');

  if (state.deck.length === 0) {
    flashcard.classList.add('hidden');
    emptyState.classList.remove('hidden');
    cardCounter.textContent = '0 / 0';
    progressFill.style.width = '0%';
    cardIdLabel.textContent = '-';
    return;
  }

  flashcard.classList.remove('hidden');
  emptyState.classList.add('hidden');

  if (state.index >= state.deck.length) state.index = 0;
  if (state.index < 0) state.index = state.deck.length - 1;

  const w = state.deck[state.index];
  const [id, ru, en, p1, p1_en, p2, p2_en, catIdx] = w;
  const catName = DATA.categories[catIdx];
  const status = progress[id];

  cardCounter.textContent = `${state.index + 1} / ${state.deck.length}`;
  progressFill.style.width = `${((state.index + 1) / state.deck.length) * 100}%`;
  cardIdLabel.textContent = `#${id}`;
  cardCategory.textContent = catName;

  cardStatusBadge.className = 'status-badge';
  if (status === 'mastered') {
    cardStatusBadge.textContent = '✓ Dominada';
    cardStatusBadge.classList.add('is-mastered');
  } else if (status === 'review') {
    cardStatusBadge.textContent = '★ Repasar';
    cardStatusBadge.classList.add('is-review');
  } else {
    cardStatusBadge.textContent = 'Nueva';
  }

  if (state.direction === 'EN_RU') {
    promptLabel.textContent = state.appMode === 'QUIZ' ? 'Selecciona la traducción en ruso' : '¿Cómo se dice en ruso?';
    frontText.textContent = en;
    backText.textContent = ru;
  } else {
    promptLabel.textContent = state.appMode === 'QUIZ' ? 'Selecciona el significado correcto' : '¿Qué significa esta palabra?';
    frontText.textContent = ru;
    backText.textContent = en;
  }

  ex1Ru.textContent = p1;
  ex1En.textContent = p1_en;
  ex2Ru.textContent = p2;
  ex2En.textContent = p2_en;

  // Quiz vs Flashcard rendering
  if (state.appMode === 'QUIZ') {
    quizOptionsBox.classList.remove('hidden');
    renderQuizOptions(w);
    showAnswerBtn.classList.add('hidden');

    if (state.step === 'FRONT') {
      backText.classList.add('hidden');
      examplesBox.classList.add('hidden');
      speakAllBtn.classList.add('hidden');
      speakWordBtn.classList.toggle('hidden', state.direction !== 'RU_EN');
      reviewPhaseRow.classList.add('hidden');
      gradePhaseRow.classList.add('hidden');
    } else if (state.step === 'STUDY') {
      backText.classList.remove('hidden');
      examplesBox.classList.remove('hidden');
      speakWordBtn.classList.remove('hidden');
      speakAllBtn.classList.remove('hidden');
      reviewPhaseRow.classList.remove('hidden');
      gradePhaseRow.classList.add('hidden');
    } else if (state.step === 'GRADE') {
      backText.classList.remove('hidden');
      examplesBox.classList.remove('hidden');
      speakWordBtn.classList.remove('hidden');
      speakAllBtn.classList.remove('hidden');
      reviewPhaseRow.classList.add('hidden');
      gradePhaseRow.classList.remove('hidden');
    }
  } else {
    quizOptionsBox.classList.add('hidden');
    if (state.step === 'FRONT') {
      backText.classList.add('hidden');
      examplesBox.classList.add('hidden');
      speakAllBtn.classList.add('hidden');
      speakWordBtn.classList.toggle('hidden', state.direction !== 'RU_EN');
      showAnswerBtn.classList.remove('hidden');
      reviewPhaseRow.classList.add('hidden');
      gradePhaseRow.classList.add('hidden');
    } else if (state.step === 'STUDY') {
      backText.classList.remove('hidden');
      examplesBox.classList.remove('hidden');
      speakWordBtn.classList.remove('hidden');
      speakAllBtn.classList.remove('hidden');
      showAnswerBtn.classList.add('hidden');
      reviewPhaseRow.classList.remove('hidden');
      gradePhaseRow.classList.add('hidden');
    } else if (state.step === 'GRADE') {
      backText.classList.remove('hidden');
      examplesBox.classList.remove('hidden');
      speakWordBtn.classList.remove('hidden');
      speakAllBtn.classList.remove('hidden');
      showAnswerBtn.classList.add('hidden');
      reviewPhaseRow.classList.add('hidden');
      gradePhaseRow.classList.remove('hidden');
    }
  }
}

function getCurrentWord() {
  return state.deck[state.index];
}

// Event Listeners
showAnswerBtn.addEventListener('click', () => {
  state.step = 'STUDY';
  renderCard();
  const w = getCurrentWord();
  if (w) speakRussian([w[1], w[3]]);
});

document.getElementById('replayAnswerBtn').addEventListener('click', () => {
  const w = getCurrentWord();
  if (w) speakRussian([w[1], w[3]]);
});

document.getElementById('okProceedBtn').addEventListener('click', () => {
  state.step = 'GRADE';
  renderCard();
});

speakWordBtn.addEventListener('click', () => {
  const w = getCurrentWord();
  if (w) speakRussian(w[1]);
});

speakAllBtn.addEventListener('click', () => {
  const w = getCurrentWord();
  if (w) speakRussian([w[1], w[3]]);
});

document.getElementById('playEx1Btn').addEventListener('click', () => {
  const w = getCurrentWord();
  if (w) speakRussian(w[3], 0.9);
});

document.getElementById('playEx2Btn').addEventListener('click', () => {
  const w = getCurrentWord();
  if (w) speakRussian(w[5], 0.9);
});

function saveAndAdvance(status) {
  const w = getCurrentWord();
  if (!w) return;
  progress[w[0]] = status;
  localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
  showToast(status === 'mastered' ? '✓ Marcada como dominada' : '★ Guardada para repasar');

  if (state.filter !== 'ALL') {
    rebuildDeck();
  } else {
    state.index = (state.index + 1) % state.deck.length;
    prepareCardState();
    renderCard();
  }
}

document.getElementById('gotItBtn').addEventListener('click', () => saveAndAdvance('mastered'));
document.getElementById('reviewLaterBtn').addEventListener('click', () => saveAndAdvance('review'));

document.getElementById('prevBtn').addEventListener('click', () => {
  if (state.deck.length === 0) return;
  state.index = (state.index - 1 + state.deck.length) % state.deck.length;
  prepareCardState();
  renderCard();
});

document.getElementById('nextBtn').addEventListener('click', () => {
  if (state.deck.length === 0) return;
  state.index = (state.index + 1) % state.deck.length;
  prepareCardState();
  renderCard();
});

document.getElementById('randomBtn').addEventListener('click', () => {
  if (state.deck.length <= 1) return;
  let nextIdx = state.index;
  while (nextIdx === state.index) {
    nextIdx = Math.floor(Math.random() * state.deck.length);
  }
  state.index = nextIdx;
  prepareCardState();
  renderCard();
});

typeBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    typeBtns.forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    state.appMode = btn.dataset.appmode;
    rebuildDeck(getCurrentWord() ? getCurrentWord()[0] : null);
  });
});

categorySelect.addEventListener('change', (e) => {
  state.category = e.target.value;
  subtitleText.textContent = state.category === 'ALL' ? 'Todas las tarjetas' : DATA.categories[Number(state.category)];
  rebuildDeck();
});

directionSelect.addEventListener('change', (e) => {
  state.direction = e.target.value;
  prepareCardState();
  renderCard();
});

modeTabs.forEach(tab => {
  tab.addEventListener('click', () => {
    modeTabs.forEach(t => t.classList.remove('active'));
    tab.classList.add('active');
    state.filter = tab.dataset.filter;
    rebuildDeck();
  });
});

// Backup / Restore Modal
const backupModal = document.getElementById('backupModal');
const backupTextarea = document.getElementById('backupTextarea');

document.getElementById('openBackupBtn').addEventListener('click', () => {
  backupTextarea.value = JSON.stringify(progress);
  backupModal.classList.remove('hidden');
});

document.getElementById('closeBackupBtn').addEventListener('click', () => {
  backupModal.classList.add('hidden');
});

document.getElementById('copyBackupBtn').addEventListener('click', async () => {
  backupTextarea.select();
  try {
    await navigator.clipboard.writeText(backupTextarea.value);
    showToast('📋 Progreso copiado');
  } catch {
    document.execCommand('copy');
    showToast('📋 Progreso copiado');
  }
});

document.getElementById('importBackupBtn').addEventListener('click', () => {
  try {
    const parsed = JSON.parse(backupTextarea.value.trim());
    if (typeof parsed !== 'object' || parsed === null || Array.isArray(parsed)) {
      throw new Error('Formato inválido');
    }
    progress = parsed;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
    backupModal.classList.add('hidden');
    rebuildDeck();
    showToast('📥 Progreso restaurado');
  } catch {
    showToast('⚠️ JSON inválido');
  }
});

document.getElementById('resetProgressBtn').addEventListener('click', () => {
  if (!confirm('¿Seguro que deseas borrar todo tu progreso guardado?')) return;
  progress = {};
  localStorage.removeItem(STORAGE_KEY);
  backupTextarea.value = '{}';
  backupModal.classList.add('hidden');
  rebuildDeck();
  showToast('🗑️ Progreso reiniciado');
});

// Initialize
rebuildDeck();
</script>
</body>
</html>
