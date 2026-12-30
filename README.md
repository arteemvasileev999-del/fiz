<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Онлайн-тренажёр задач ФИПИ по физике для подготовки к ЕГЭ">
<title>Физика ЕГЭ — Онлайн-тренажёр ФИПИ</title>
<style>
  :root {
    --bg:#f8fafc;
    --fg:#1e293b;
    --accent:#2563eb;
    --accent-hover:#1d4ed8;
    --card:#ffffff;
    --border:#e2e8f0;
    --success:#16a34a;
    --danger:#dc2626;
    --warning:#f59e0b;
    --muted:#64748b;
    --shadow:0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.1);
    --shadow-lg:0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1);
  }
  [data-theme="dark"] { --bg:#0f172a; --fg:#f1f5f9; --card:#1e293b; --border:#334155; --accent:#60a5fa; --accent-hover:#3b82f6; --muted:#94a3b8; }
  [data-theme="green"] { --bg:#dcfce7; --fg:#14532d; --card:#ffffff; --border:#86efac; --accent:#16a34a; --accent-hover:#15803d; }
  [data-theme="pink"]  { --bg:#fce7f3; --fg:#831843; --card:#ffffff; --border:#f9a8d4; --accent:#db2777; --accent-hover:#be185d; }
  [data-theme="red"]   { --bg:#fee2e2; --fg:#7f1d1d; --card:#ffffff; --border:#fca5a5; --accent:#dc2626; --accent-hover:#b91c1c; }
  
  * { box-sizing:border-box; margin:0; padding:0; }
  
  body {
    font-family:-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
    background:var(--bg);
    color:var(--fg);
    min-height:100vh;
    transition:background .3s,color .3s;
    line-height:1.6;
    font-size:16px;
  }
  
  /* ===== ЛОГИН ===== */
  #loginScreen { display:flex; align-items:center; justify-content:center; min-height:100vh; padding:20px; background:linear-gradient(135deg, var(--accent) 0%, var(--accent-hover) 100%); }
  .login-box { background:var(--card); padding:40px; border-radius:16px; box-shadow:var(--shadow-lg); width:100%; max-width:400px; }
  .login-box h1 { margin-bottom:8px; text-align:center; font-size:28px; }
  .login-box .sub { text-align:center; color:var(--muted); margin-bottom:24px; font-size:14px; }
  .login-box label { display:block; margin-top:12px; margin-bottom:4px; font-weight:600; font-size:14px; }
  .login-box input { width:100%; padding:12px 14px; border:1px solid var(--border); border-radius:8px; background:var(--bg); color:var(--fg); font-size:16px; transition:border-color .2s; }
  .login-box input:focus { outline:none; border-color:var(--accent); box-shadow:0 0 0 3px rgba(37,99,235,0.1); }
  .login-box button { width:100%; padding:14px; margin-top:20px; background:var(--accent); color:white; border:none; border-radius:8px; font-size:16px; font-weight:600; cursor:pointer; transition:background .2s; }
  .login-box button:hover { background:var(--accent-hover); }
  .login-error { color:var(--danger); margin-top:12px; text-align:center; min-height:20px; font-weight:600; font-size:14px; }
  
  /* ===== ШАПКА ===== */
  #app { display:none; min-height:100vh; flex-direction:column; }
  header {
    background:var(--card);
    border-bottom:1px solid var(--border);
    padding:14px 20px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:12px;
    position:sticky;
    top:0;
    z-index:10;
    box-shadow:var(--shadow);
  }
  .header-left { display:flex; align-items:center; gap:12px; flex-wrap:wrap; }
  .header-left strong { font-size:18px; }
  .header-left .user-info { display:flex; align-items:center; gap:8px; }
  #userName { color:var(--muted); font-size:14px; }
  #adminBadge { background:var(--warning); color:white; padding:3px 10px; border-radius:12px; font-size:11px; font-weight:700; letter-spacing:0.5px; }
  
  .timer-group { display:flex; align-items:center; gap:10px; }
  .timer {
    font-family:'SF Mono', Monaco, 'Consolas', monospace;
    font-size:22px;
    font-weight:700;
    padding:8px 14px;
    background:var(--bg);
    border-radius:8px;
    border:1px solid var(--border);
    min-width:110px;
    text-align:center;
  }
  .timer.paused { opacity:.5; text-decoration:line-through; color:var(--muted); }
  .timer-btn {
    padding:8px 16px;
    font-size:16px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    background:var(--success);
    color:white;
    font-weight:700;
    min-width:50px;
    transition:all .2s;
  }
  .timer-btn:hover:not(:disabled) { transform:translateY(-1px); box-shadow:var(--shadow); }
  .timer-btn.paused { background:var(--danger); }
  .timer-btn:disabled { opacity:0.5; cursor:not-allowed; }
  
  header button {
    padding:8px 14px;
    background:var(--accent);
    color:white;
    border:none;
    border-radius:8px;
    cursor:pointer;
    font-size:14px;
    font-weight:500;
    transition:all .2s;
    position:relative;
  }
  header button:hover { background:var(--accent-hover); transform:translateY(-1px); }
  header button.secondary { background:var(--card); color:var(--fg); border:1px solid var(--border); }
  header button.secondary:hover { background:var(--bg); }
  
  .notification-badge {
    position:absolute;
    top:-6px;
    right:-6px;
    background:var(--danger);
    color:white;
    border-radius:50%;
    width:22px;
    height:22px;
    font-size:11px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:700;
    border:2px solid var(--card);
  }
  
  /* ===== ОСНОВНОЙ КОНТЕНТ ===== */
  main { padding:24px 20px; max-width:1200px; margin:0 auto; flex:1; }
  
  h2 { font-size:24px; margin-bottom:20px; font-weight:700; }
  h3 { font-size:18px; font-weight:600; }
  
  .section-list { display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:16px; margin-bottom:24px; }
  .section-card {
    background:var(--card);
    padding:20px;
    border-radius:12px;
    border:1px solid var(--border);
    cursor:pointer;
    transition:all .2s;
    box-shadow:var(--shadow);
  }
  .section-card:hover { transform:translateY(-3px); box-shadow:var(--shadow-lg); border-color:var(--accent); }
  .section-card h3 { margin-bottom:8px; }
  .section-card .count { font-size:13px; color:var(--muted); }
  
  .task-card {
    background:var(--card);
    padding:24px;
    border-radius:12px;
    border:1px solid var(--border);
    margin-bottom:16px;
    cursor:pointer;
    transition:all .2s;
    box-shadow:var(--shadow);
  }
  .task-card:hover { border-color:var(--accent); box-shadow:var(--shadow-lg); }
  .task-card .meta { font-size:13px; color:var(--muted); margin-bottom:12px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px; }
  .task-card .question { font-size:16px; line-height:1.7; margin-bottom:16px; white-space:pre-wrap; }
  .task-image { max-width:100%; border-radius:10px; margin:16px 0; border:1px solid var(--border); display:block; }
  
  .options { display:flex; flex-direction:column; gap:10px; }
  .option {
    padding:14px 16px;
    background:var(--bg);
    border:2px solid var(--border);
    border-radius:10px;
    cursor:pointer;
    transition:all .2s;
    font-size:15px;
    line-height:1.5;
  }
  .option:hover:not(.disabled) { border-color:var(--accent); transform:translateX(4px); }
  .option.selected { border-color:var(--accent); background:rgba(37,99,235,0.08); }
  .option.correct { border-color:var(--success); background:rgba(22,163,74,0.1); }
  .option.wrong { border-color:var(--danger); background:rgba(220,38,38,0.1); }
  .option.disabled { pointer-events:none; }
  
  .task-actions { display:flex; gap:10px; margin-top:20px; flex-wrap:wrap; }
  .task-actions button { padding:12px 20px; border:none; border-radius:8px; cursor:pointer; font-size:14px; font-weight:600; transition:all .2s; }
  .task-actions button:hover:not(:disabled) { transform:translateY(-1px); box-shadow:var(--shadow); }
  .btn-primary { background:var(--accent); color:white; }
  .btn-primary:hover:not(:disabled) { background:var(--accent-hover); }
  .btn-secondary { background:var(--card); color:var(--fg); border:1px solid var(--border) !important; }
  .btn-secondary:hover:not(:disabled) { background:var(--bg); }
  .btn-danger { background:var(--danger); color:white; }
  .btn-danger:hover:not(:disabled) { background:#b91c1c; }
  
  .solution-box {
    margin-top:20px;
    padding:20px;
    background:var(--bg);
    border-left:4px solid var(--accent);
    border-radius:10px;
    font-size:15px;
    line-height:1.7;
    white-space:pre-wrap;
    max-height:500px;
    overflow-y:auto;
  }
  
  /* ===== УВЕДОМЛЕНИЯ ===== */
  .toast {
    position:fixed;
    bottom:24px;
    left:50%;
    transform:translateX(-50%);
    background:var(--card);
    border:1px solid var(--border);
    padding:14px 24px;
    border-radius:10px;
    box-shadow:var(--shadow-lg);
    z-index:100;
    display:none;
    max-width:90%;
    text-align:center;
    font-weight:500;
  }
  .toast.show { display:block; animation:slideUp .3s; }
  @keyframes slideUp { from{opacity:0;transform:translate(-50%,20px);} to{opacity:1;transform:translate(-50%,0);} }
  
  /* ===== МОДАЛЬНЫЕ ОКНА ===== */
  .modal { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.5); z-index:50; align-items:center; justify-content:center; padding:20px; backdrop-filter:blur(4px); }
  .modal.show { display:flex; }
  .modal-content {
    background:var(--card);
    padding:28px;
    border-radius:14px;
    max-width:420px;
    width:100%;
    max-height:90vh;
    overflow-y:auto;
    box-shadow:var(--shadow-lg);
  }
  .modal-content.wide { max-width:900px; }
  .modal-content h2 { margin-bottom:20px; font-size:22px; }
  
  .theme-options { display:flex; gap:12px; flex-wrap:wrap; margin:16px 0; }
  .theme-btn { width:56px; height:56px; border-radius:50%; border:3px solid var(--border); cursor:pointer; transition:transform .2s; }
  .theme-btn:hover { transform:scale(1.1); }
  .theme-btn.active { border-color:var(--accent); transform:scale(1.15); box-shadow:var(--shadow); }
  .theme-btn[data-t="light"] { background:#fff; }
  .theme-btn[data-t="dark"] { background:#0f172a; }
  .theme-btn[data-t="green"] { background:#dcfce7; }
  .theme-btn[data-t="pink"] { background:#fce7f3; }
  .theme-btn[data-t="red"] { background:#fee2e2; }
  
  .pause-modal-content { text-align:center; padding:32px; }
  .pause-modal-content .icon { font-size:72px; margin-bottom:16px; }
  .pause-modal-content h2 { font-size:26px; margin-bottom:12px; }
  .pause-modal-content .away-time { font-size:18px; color:var(--muted); margin-bottom:28px; line-height:1.6; }
  .pause-modal-content .resume-btn { padding:14px 36px; font-size:18px; background:var(--success); color:white; border:none; border-radius:10px; cursor:pointer; font-weight:700; transition:all .2s; }
  .pause-modal-content .resume-btn:hover { transform:scale(1.05); box-shadow:var(--shadow); }
  .pause-modal-content .skip-btn { display:block; margin:16px auto 0; padding:10px 20px; background:transparent; color:var(--fg); border:1px solid var(--border); border-radius:8px; cursor:pointer; font-size:14px; }
  .pause-modal-content .skip-btn:hover { background:var(--bg); }
  
  /* ===== АДМИН ===== */
  .admin-user-card {
    background:var(--card);
    padding:20px;
    border-radius:12px;
    border:1px solid var(--border);
    margin-bottom:16px;
    box-shadow:var(--shadow);
  }
  .admin-user-card h3 { margin-bottom:12px; color:var(--accent); font-size:18px; }
  .admin-user-card .stats { display:flex; gap:24px; margin:14px 0; flex-wrap:wrap; }
  .admin-user-card .stat { font-size:14px; }
  .admin-user-card .stat strong { color:var(--accent); font-weight:700; }
  .admin-actions { display:flex; gap:10px; flex-wrap:wrap; margin-top:16px; padding-top:16px; border-top:1px solid var(--border); }
  
  /* ===== ЧАТ ===== */
  .chat-container {
    max-height:420px;
    overflow-y:auto;
    margin:16px 0;
    padding:16px;
    background:var(--bg);
    border-radius:10px;
    border:1px solid var(--border);
  }
  .chat-message { margin-bottom:14px; padding:12px 14px; border-radius:12px; max-width:80%; line-height:1.5; }
  .chat-message.admin { background:var(--accent); color:white; margin-left:auto; border-bottom-right-radius:4px; }
  .chat-message.student { background:var(--card); border:1px solid var(--border); border-bottom-left-radius:4px; }
  .chat-message .meta { font-size:11px; opacity:0.7; margin-bottom:6px; }
  .chat-input-group { display:flex; gap:10px; margin-top:14px; }
  .chat-input-group input { flex:1; padding:12px; border:1px solid var(--border); border-radius:8px; background:var(--bg); color:var(--fg); font-size:15px; }
  .chat-input-group input:focus { outline:none; border-color:var(--accent); }
  
  /* ===== ПРОБНИК ===== */
  .exam-timer {
    font-size:26px;
    font-weight:700;
    color:var(--danger);
    padding:14px;
    background:rgba(220,38,38,0.08);
    border-radius:10px;
    text-align:center;
    margin:16px 0;
    border:1px solid rgba(220,38,38,0.2);
  }
  .exam-layout { display:flex; gap:20px; }
  .exam-panel { width:240px; flex-shrink:0; }
  .exam-panel h3 { margin-bottom:14px; font-size:16px; padding-bottom:10px; border-bottom:2px solid var(--border); }
  .task-grid { display:grid; grid-template-columns:repeat(5, 1fr); gap:8px; }
  .task-num-btn {
    padding:10px 4px;
    border:2px solid var(--border);
    border-radius:8px;
    background:var(--bg);
    color:var(--fg);
    cursor:pointer;
    font-size:14px;
    font-weight:700;
    text-align:center;
    transition:all .2s;
  }
  .task-num-btn:hover { border-color:var(--accent); transform:translateY(-1px); }
  .task-num-btn.current { border-color:var(--accent); background:var(--accent); color:white; }
  .task-num-btn.answered { border-color:var(--success); background:rgba(22,163,74,0.15); color:var(--success); }
  .task-num-btn.answered.current { background:var(--accent); color:white; border-color:var(--accent); }
  .task-num-btn.essay-answered { border-color:var(--warning); background:rgba(245,158,11,0.15); color:var(--warning); }
  .task-num-btn.skipped { border-color:var(--danger); background:rgba(220,38,38,0.15); color:var(--danger); }
  .task-num-btn.correct-answer { border-color:var(--success); background:rgba(22,163,74,0.2); color:var(--success); }
  .exam-content { flex:1; min-width:0; }
  .exam-nav-hint {
    font-size:12px;
    color:var(--muted);
    margin-top:16px;
    padding:12px;
    background:var(--bg);
    border-radius:8px;
    border:1px solid var(--border);
    line-height:1.8;
  }
  .exam-nav-hint kbd {
    background:var(--card);
    padding:3px 8px;
    border-radius:5px;
    border:1px solid var(--border);
    font-family:monospace;
    font-size:11px;
    font-weight:600;
  }
  
  .answer-input {
    width:100%;
    padding:14px;
    border:2px solid var(--border);
    border-radius:10px;
    background:var(--bg);
    color:var(--fg);
    font-size:17px;
    margin:14px 0;
    font-family:inherit;
  }
  .answer-input:focus { border-color:var(--accent); outline:none; box-shadow:0 0 0 3px rgba(37,99,235,0.1); }
  
  .essay-input {
    width:100%;
    padding:14px;
    border:2px solid var(--border);
    border-radius:10px;
    background:var(--bg);
    color:var(--fg);
    font-size:15px;
    margin:14px 0;
    resize:vertical;
    min-height:180px;
    font-family:inherit;
    line-height:1.6;
  }
  .essay-input:focus { border-color:var(--accent); outline:none; box-shadow:0 0 0 3px rgba(37,99,235,0.1); }
  
  /* ===== СТАТИСТИКА ===== */
  .stats-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:14px; margin-bottom:24px; }
  .stat-card {
    background:var(--card);
    padding:20px;
    border-radius:12px;
    border:1px solid var(--border);
    text-align:center;
    box-shadow:var(--shadow);
  }
  .stat-card .value { font-size:32px; font-weight:700; color:var(--accent); }
  .stat-card .label { font-size:13px; color:var(--muted); margin-top:6px; }
  
  table { width:100%; border-collapse:collapse; background:var(--card); border-radius:10px; overflow:hidden; font-size:14px; box-shadow:var(--shadow); }
  th, td { padding:12px; text-align:left; border-bottom:1px solid var(--border); }
  th { background:var(--bg); font-weight:700; font-size:13px; text-transform:uppercase; letter-spacing:0.5px; color:var(--muted); }
  tr:hover { background:var(--bg); }
  
  .export-btns { display:flex; gap:12px; flex-wrap:wrap; margin-bottom:20px; }
  
  /* ===== ПРОСМОТР ПРОБНИКА АДМИНОМ ===== */
  .exam-review-task {
    background:var(--bg);
    padding:20px;
    border-radius:10px;
    border:1px solid var(--border);
    margin-bottom:16px;
  }
  .exam-review-task .task-header {
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:12px;
    padding-bottom:10px;
    border-bottom:2px solid var(--border);
  }
  .exam-review-task .task-number {
    font-weight:700;
    font-size:16px;
    color:var(--accent);
  }
  .exam-review-task .task-type {
    font-size:12px;
    padding:4px 10px;
    border-radius:12px;
    background:var(--card);
    border:1px solid var(--border);
  }
  .exam-review-task .correct-answer-box {
    margin-top:14px;
    padding:14px;
    background:rgba(22,163,74,0.08);
    border-left:4px solid var(--success);
    border-radius:8px;
    font-size:15px;
    line-height:1.6;
  }
  .exam-review-task .correct-answer-box strong { color:var(--success); }
  .exam-review-task .student-answer-box {
    margin-top:10px;
    padding:14px;
    background:var(--card);
    border:1px solid var(--border);
    border-radius:8px;
    font-size:14px;
    line-height:1.6;
  }
  .exam-review-task .student-answer-box strong { color:var(--accent); }
  
  /* ===== ФУТЕР ===== */
  footer {
    background:var(--card);
    border-top:1px solid var(--border);
    padding:20px;
    text-align:center;
    color:var(--muted);
    font-size:13px;
    margin-top:40px;
  }
  footer a { color:var(--accent); text-decoration:none; }
  footer a:hover { text-decoration:underline; }
  
  /* ===== АДАПТИВНОСТЬ ===== */
  @media(max-width:768px){
    header { padding:12px; }
    .header-left strong { font-size:16px; }
    .timer { font-size:18px; padding:6px 10px; min-width:90px; }
    header button { padding:6px 10px; font-size:13px; }
    main { padding:16px 12px; }
    h2 { font-size:20px; }
    .task-card { padding:18px; }
    .exam-layout { flex-direction:column; }
    .exam-panel { width:100%; }
    .task-grid { grid-template-columns:repeat(7, 1fr); }
    .login-box { padding:28px 20px; }
    .modal-content { padding:20px; }
  }
  
  @media(max-width:480px){
    .task-grid { grid-template-columns:repeat(5, 1fr); }
    .stats-grid { grid-template-columns:repeat(2, 1fr); }
  }
</style>
</head>
<body>

<div id="loginScreen">
  <div class="login-box">
    <h1>🎓 Физика ЕГЭ</h1>
    <div class="sub">Онлайн-тренажёр задач ФИПИ</div>
    <label for="loginInput">Логин</label>
    <input type="text" id="loginInput" placeholder="Введите логин" autocomplete="username">
    <label for="passwordInput">Пароль</label>
    <input type="password" id="passwordInput" placeholder="Введите пароль" autocomplete="current-password">
    <button onclick="tryLogin()">Войти в систему</button>
    <div class="login-error" id="loginError"></div>
  </div>
</div>

<div id="app">
  <header>
    <div class="header-left">
      <strong>⚛ Физика ЕГЭ</strong>
      <div class="user-info">
        <span id="userName"></span>
        <span id="adminBadge" style="display:none;">АДМИН</span>
      </div>
    </div>
    <div class="timer-group">
      <button id="timerToggle" class="timer-btn paused" onclick="toggleTimer()" title="Запустить / остановить таймер">▶</button>
      <div id="timer" class="timer paused">00:00:00</div>
    </div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;">
      <button class="secondary" onclick="showStats()">📊 Статистика</button>
      <button class="secondary" id="msgBtn" onclick="showMessages()" style="position:relative;">
        💬
        <span id="msgBadge" class="notification-badge" style="display:none;">0</span>
      </button>
      <button class="secondary" id="adminBtn" style="display:none;" onclick="showAdminPanel()">👑 Админ</button>
      <button class="secondary" onclick="showSettings()">⚙️</button>
      <button class="secondary" onclick="logout()">Выйти</button>
    </div>
  </header>
  <main id="mainContent"></main>
  <footer>
    <div>© 2026 Физика ЕГЭ — Тренажёр задач ФИПИ</div>
    <div style="margin-top:6px;">Подготовка к единому государственному экзамену по физике</div>
  </footer>
</div>

<div class="modal" id="settingsModal">
  <div class="modal-content">
    <h2>⚙️ Настройки</h2>
    <p style="margin-bottom:8px; font-weight:600;">Цветовая тема:</p>
    <div class="theme-options">
      <button class="theme-btn" data-t="light" title="Белый"></button>
      <button class="theme-btn" data-t="dark" title="Тёмный"></button>
      <button class="theme-btn" data-t="green" title="Зелёный"></button>
      <button class="theme-btn" data-t="pink" title="Розовый"></button>
      <button class="theme-btn" data-t="red" title="Красный"></button>
    </div>
    <button class="btn-primary" style="width:100%;margin-top:20px;" onclick="closeSettings()">Закрыть</button>
  </div>
</div>

<div class="modal" id="pauseModal">
  <div class="modal-content pause-modal-content">
    <div class="icon">⏸️</div>
    <h2>Таймер на паузе</h2>
    <div class="away-time" id="awayTimeText">Ты отсутствовал некоторое время</div>
    <button class="resume-btn" onclick="resumeFromPause()">▶ Продолжить занятие</button>
    <button class="skip-btn" onclick="closePauseModal()">Остаться на паузе</button>
  </div>
</div>

<div class="modal" id="messagesModal">
  <div class="modal-content wide">
    <h2>💬 Диалог с администратором</h2>
    <div id="messagesList" class="chat-container"></div>
    <div class="chat-input-group">
      <input type="text" id="chatInput" placeholder="Написать сообщение...">
      <button class="btn-primary" onclick="sendChatMessage()">Отправить</button>
    </div>
    <button class="btn-secondary" style="width:100%;margin-top:16px;" onclick="closeMessages()">Закрыть</button>
  </div>
</div>

<div class="modal" id="adminModal">
  <div class="modal-content wide">
    <h2>👑 Панель администратора</h2>
    <div id="adminContent"></div>
    <button class="btn-secondary" style="width:100%;margin-top:16px;" onclick="closeAdmin()">Закрыть</button>
  </div>
</div>

<div class="modal" id="chatModal">
  <div class="modal-content wide">
    <h2>💬 Чат с <span id="chatRecipient"></span></h2>
    <div id="adminChatList" class="chat-container"></div>
    <div class="chat-input-group">
      <input type="text" id="adminChatInput" placeholder="Написать сообщение...">
      <button class="btn-primary" onclick="sendAdminChatMessage()">Отправить</button>
    </div>
    <button class="btn-secondary" style="width:100%;margin-top:16px;" onclick="closeAdminChat()">Закрыть</button>
  </div>
</div>

<div class="modal" id="examReviewModal">
  <div class="modal-content wide">
    <h2 id="examReviewTitle">📋 Пробник с ответами</h2>
    <div id="examReviewContent" style="max-height:70vh;overflow-y:auto;"></div>
    <button class="btn-secondary" style="width:100%;margin-top:16px;" onclick="closeExamReview()">Закрыть</button>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const TASKS = [
  {"id":"474F4B","section":"МКТ и термодинамика","sub":"МКТ",
   "q":"При исследовании зависимости давления в газе от температуры ученик измерял температуру в сосуде с газом с помощью термометра. Погрешность измерений температуры равна цене деления шкалы термометра. Чему равна температура газа по результатам этих измерений?\n\nОтвет: (______ ± ______) °C",
   "image":"474F4B.jpg",
   "options":["(44 ± 1) °C","(45 ± 1) °C","(46 ± 1) °C","(45 ± 2) °C"],
   "answer":1,
   "exp":"Решение задания 474F4B\n\nОтвет: (45 ± 1) °C\n\nОпределим цену одного малого деления c. Между подписанными отметками a=40 °C и b=50 °C расположено n=10 равных интервалов.\nФормула: c=(b−a)/n = (50−40)/10 = 1 °C.\n\nОт отметки 40 °C до указателя отсчитываем 5 малых интервалов.\nt₀ = 40 °C + 5·1 °C = 45 °C.\n\nПогрешность равна цене деления: Δt = 1 °C.\nОтвет: (45 ± 1) °C."},

  {"id":1,"section":"Механика","sub":"Кинематика","q":"Тело движется равноускоренно. За 4 с скорость изменилась от 2 м/с до 10 м/с. Ускорение?","options":["2 м/с²","3 м/с²","2,5 м/с²","4 м/с²"],"answer":0,"exp":"a = (v − v₀)/t = (10 − 2)/4 = 2 м/с²"},
  {"id":2,"section":"Механика","sub":"Кинематика","q":"Камень брошен вертикально вверх со скоростью 20 м/с. Время до макс. высоты? (g=10)","options":["1 с","2 с","3 с","4 с"],"answer":1,"exp":"t = v₀/g = 20/10 = 2 с"},
  {"id":3,"section":"Механика","sub":"Кинематика","q":"Автомобиль движется по окружности R=50 м со скоростью 10 м/с. Центростремительное ускорение?","options":["0,2 м/с²","2 м/с²","5 м/с²","20 м/с²"],"answer":1,"exp":"a = v²/R = 100/50 = 2 м/с²"},
  {"id":4,"section":"Механика","sub":"Динамика","q":"На тело массой 5 кг действует сила 20 Н. Ускорение?","options":["2 м/с²","4 м/с²","100 м/с²","0,25 м/с²"],"answer":1,"exp":"a = F/m = 20/5 = 4 м/с²"},
  {"id":5,"section":"Механика","sub":"Динамика","q":"Два тела 2 кг и 3 кг связаны нитью. Сила 10 Н. Ускорение системы?","options":["2 м/с²","3,3 м/с²","5 м/с²","1 м/с²"],"answer":0,"exp":"a = F/(m₁+m₂) = 10/5 = 2 м/с²"},
  {"id":6,"section":"Механика","sub":"Законы сохранения","q":"Тело 2 кг движется со скоростью 3 м/с. Кинетическая энергия?","options":["6 Дж","9 Дж","18 Дж","3 Дж"],"answer":1,"exp":"Eₖ = mv²/2 = 2·9/2 = 9 Дж"},
  {"id":7,"section":"Механика","sub":"Законы сохранения","q":"Тело 1 кг подняли на 2 м. Работа силы тяжести?","options":["20 Дж","−20 Дж","2 Дж","−2 Дж"],"answer":1,"exp":"A = −mgh = −1·10·2 = −20 Дж"},
  {"id":8,"section":"МКТ и термодинамика","sub":"МКТ","q":"Абсолютная температура 27 °C?","options":["27 К","246 К","300 К","327 К"],"answer":2,"exp":"T = t + 273 = 300 К"},
  {"id":9,"section":"МКТ и термодинамика","sub":"МКТ","q":"Идеальный газ нагрели от 300 К до 600 К при постоянном давлении. Объём?","options":["Не изменился","Увеличился в 2 раза","Уменьшился в 2 раза","Увеличился в 4 раза"],"answer":1,"exp":"V₁/T₁ = V₂/T₂ → V₂ = 2V₁"},
  {"id":10,"section":"МКТ и термодинамика","sub":"Термодинамика","q":"Газ получил 500 Дж теплоты и совершил работу 200 Дж. ΔU?","options":["300 Дж","700 Дж","200 Дж","500 Дж"],"answer":0,"exp":"ΔU = Q − A = 300 Дж"},
  {"id":11,"section":"Электродинамика","sub":"Электростатика","q":"Заряды 2 мкКл и 3 мкКл на расстоянии 30 см. Сила взаимодействия? (k=9·10⁹)","options":["0,6 Н","0,2 Н","6 Н","2 Н"],"answer":0,"exp":"F = kq₁q₂/r² = 0,6 Н"},
  {"id":12,"section":"Электродинамика","sub":"Электростатика","q":"E поля на расстоянии 2 м = 100 В/м. Чему равно на 4 м?","options":["50 В/м","25 В/м","200 В/м","400 В/м"],"answer":1,"exp":"E ~ 1/r² → 100/4 = 25 В/м"},
  {"id":13,"section":"Электродинамика","sub":"Постоянный ток","q":"ЭДС 12 В, r=1 Ом, R=5 Ом. Сила тока?","options":["2 А","2,4 А","3 А","12 А"],"answer":0,"exp":"I = ℰ/(R+r) = 12/6 = 2 А"},
  {"id":14,"section":"Электродинамика","sub":"Постоянный ток","q":"Резисторы 4 Ом и 6 Ом параллельно. Общее сопротивление?","options":["2,4 Ом","10 Ом","5 Ом","24 Ом"],"answer":0,"exp":"1/R = 1/4 + 1/6 = 5/12 → R = 2,4 Ом"},
  {"id":15,"section":"Электродинамика","sub":"Магнетизм","q":"Проводник 0,5 м, I=2 А, B=0,4 Тл. Сила Ампера (⊥)?","options":["0,4 Н","0,8 Н","4 Н","8 Н"],"answer":0,"exp":"F = BIL = 0,4 Н"},
  {"id":16,"section":"Оптика","sub":"Геометрическая оптика","q":"Предмет на 30 см от линзы (F=20 см). Расстояние до изображения?","options":["60 см","12 см","50 см","10 см"],"answer":0,"exp":"1/F = 1/d + 1/f → f = 60 см"},
  {"id":17,"section":"Оптика","sub":"Волновая оптика","q":"λ₀ = 600 нм, n=1,5. Длина волны в среде?","options":["400 нм","900 нм","600 нм","300 нм"],"answer":0,"exp":"λ = λ₀/n = 400 нм"},
  {"id":18,"section":"Квантовая физика","sub":"Фотоны и атом","q":"E фотона = 3,3·10⁻¹⁹ Дж. Частота? (h=6,6·10⁻³⁴)","options":["5·10¹⁴ Гц","2·10¹⁵ Гц","5·10¹⁵ Гц","2·10¹⁴ Гц"],"answer":0,"exp":"ν = E/h = 5·10¹⁴ Гц"},
  {"id":19,"section":"Квантовая физика","sub":"Фотоны и атом","q":"Aвых = 2 эВ, Eфотона = 5 эВ. Максимальная Eₖ фотоэлектронов?","options":["3 эВ","7 эВ","2,5 эВ","10 эВ"],"answer":0,"exp":"Eₖ = hν − A = 3 эВ"},
  {"id":20,"section":"Квантовая физика","sub":"Ядерная физика","q":"Протонов и нейтронов в ядре ¹⁴₆C?","options":["6 прот., 8 нейт.","8 прот., 6 нейт.","14 прот., 6 нейт.","6 прот., 14 нейт."],"answer":0,"exp":"Z=6, N=A−Z=8"},
  {"id":21,"section":"Квантовая физика","sub":"Ядерная физика","q":"T₁/₂ = 10 дней. Доля распавшихся за 30 дней?","options":["1/8","7/8","1/4","3/4"],"answer":1,"exp":"30 дн = 3 периода. Осталось 1/8, распалось 7/8"},
  {"id":22,"section":"СТО","sub":"Основы СТО","q":"Корабль v=0,6c. Во сколько раз замедляется время?","options":["1,25","1,67","0,8","0,6"],"answer":0,"exp":"γ = 1/√(1−0,36) = 1,25"},
  {"id":23,"section":"Астрофизика","sub":"Солнечная система","q":"Самая большая планета Солнечной системы?","options":["Сатурн","Юпитер","Нептун","Уран"],"answer":1,"exp":"Юпитер"},
  {"id":24,"section":"Астрофизика","sub":"Звёзды","q":"Температура поверхности Солнца?","options":["~3000 К","~6000 К","~10000 К","~100000 К"],"answer":1,"exp":"≈ 5800 К ≈ 6000 К"},
  {"id":25,"section":"Астрофизика","sub":"Космология","q":"Красное смещение в спектрах галактик — это...","options":["Расширение Вселенной","Сжатие Вселенной","Атмосферный эффект","Ошибка приборов"],"answer":0,"exp":"Доказательство расширения Вселенной (закон Хаббла)"}
];

const EXAM_TASKS = [
  {"id":1,"q":"Материальная точка движется по окружности радиусом R с постоянной по модулю скоростью v. Во сколько раз уменьшится скорость точки, если центростремительное ускорение уменьшить в 2 раза, а радиус окружности в 8 раз увеличить?","answer":"4","type":"short"},
  {"id":2,"q":"Два маленьких шарика массой m каждый находятся на расстоянии r друг от друга и притягиваются друг к другу с силой 8 нН. Каков модуль сил гравитационного притяжения друг к другу двух других шариков, если масса каждого из них равна 2m, а расстояние между ними равно r/2?","answer":"128","type":"short"},
  {"id":3,"q":"Тело массой 2 кг, брошенное вертикально вверх, достигло максимальной высоты 10 м. Какой кинетической энергией обладало тело сразу после броска? Сопротивлением воздуха пренебречь.","answer":"200","type":"short"},
  {"id":4,"q":"Коромысло весов, к которому подвешены на нитях два груза, находится в равновесии. Массу второго груза уменьшили в 4 раза. Во сколько раз нужно увеличить плечо d₂, чтобы равновесие сохранилось? (Коромысло и нити считать невесомыми.)","answer":"4","type":"short"},
  {"id":5,"q":"Мальчик поднимает вверх гирю массой 10 кг, действуя на неё постоянной силой 120 Н, направленной вертикально вверх. Из приведённого ниже списка выберите все верные утверждения.\n1) Равнодействующая сил, действующих на гирю, равна 20 Н и направлена вертикально вверх.\n2) Сила, с которой гиря действует на мальчика, равна 100 Н и направлена вертикально вниз.\n3) Гиря действует на руку мальчика с силой 120 Н, направленной вертикально вниз.\n4) Если мальчик приложит к гире силу 102 Н, направленную вертикально вверх, он не сможет её поднять.\n5) Ускорение гири равно 8 м/с².","answer":"135","type":"short"},
  {"id":6,"q":"Груз изображённого на рисунке пружинного маятника совершает гармонические колебания между точками 1 и 3. Как меняются модуль скорости груза и потенциальная энергия пружины маятника при движении груза от точки 2 к точке 1?\nДля каждой величины определите соответствующий характер изменения: 1) увеличилась 2) уменьшилась 3) не изменилась","answer":"21","type":"short"},
  {"id":7,"q":"Давление разреженного газа в сосуде увеличили вдвое, при этом абсолютная температура газа была уменьшена в 4 раза. Во сколько раз при этом увеличили концентрацию молекул газа?","answer":"8","type":"short"},
  {"id":8,"q":"Рабочее тело тепловой машины за один цикл отдаёт холодильнику количество теплоты 60 Дж и совершает работу 30 Дж. Какое количество теплоты получает рабочее тело от нагревателя за два цикла?","answer":"180","type":"short"},
  {"id":9,"q":"На рисунке показаны два процесса, проведённых с одним и тем же количеством газообразного неона. Из приведённого ниже списка выберите все верные утверждения.\n1) В процессе 2 абсолютная температура неона изобарно увеличилась в 2 раза.\n2) В процессе 1 плотность неона увеличилась в 5 раз.\n3) Работа, совершённая неоном, в обоих процессах одинакова.\n4) В процессе 1 объём неона изобарно увеличился в 4 раза.\n5) В процессе 2 концентрация молекул неона увеличилась в 2 раза.","answer":"14","type":"short"},
  {"id":10,"q":"В сосуде неизменного объёма находилась при комнатной температуре смесь двух идеальных газов, по 2 моль каждого. Половину содержимого сосуда выпустили, а затем добавили в сосуд 1 моль второго газа. Температура в сосуде поддерживалась неизменной. Как изменились парциальное давление второго газа и суммарное давление смеси газов?\n1) увеличивается 2) уменьшается 3) не изменяется","answer":"32","type":"short"},
  {"id":11,"q":"Во сколько раз изменится сила взаимодействия двух точечных электрических зарядов, если величину одного из зарядов уменьшить в 2 раза, а расстояние между зарядами увеличить в 4 раза.","answer":"32","type":"short"},
  {"id":12,"q":"Ток какой силы должен протекать через катушку индуктивностью 0,5 Гн, чтобы энергия магнитного поля в катушке была равна 40 мДж?","answer":"0.4","type":"short"},
  {"id":13,"q":"В идеальном колебательном контуре напряжение между обкладками конденсатора меняется по закону Uс = U₀ cos ωt, где U₀ = 2,5 В, ω = 400π с⁻¹. Определите период колебаний напряжения на конденсаторе.","answer":"0.005","type":"short"},
  {"id":14,"q":"От деревянного кольца №1 отодвигают южный полюс полосового магнита, а от медного кольца №2 – северный полюс такого же магнита. Из приведённого ниже списка выберите все правильные утверждения.\n1) В кольце №2 возникает индукционный ток.\n2) В кольце №1 индукционный ток не возникает.\n3) Кольцо №2 отталкивается от магнита.\n4) Кольцо №1 не взаимодействует с магнитом.\n5) В результате движения магнита вблизи кольца №1 возникает явление электростатической индукции.","answer":"124","type":"short"},
  {"id":15,"q":"Плоская световая волна переходит из воздуха в глицерин. Что происходит при этом переходе с периодом электромагнитных колебаний в световой волне и с длиной волны?\n1) увеличится 2) уменьшится 3) не изменится","answer":"32","type":"short"},
  {"id":16,"q":"Период полураспада изотопа магния ²⁸₁₂Mg составляет 21 ч. За сколько часов первоначальное большое число атомов этого изотопа уменьшится в 4 раза?","answer":"42","type":"short"},
  {"id":17,"q":"При исследовании зависимости кинетической энергии фотоэлектронов от длины волны падающего света фотоэлемент поочерёдно освещался через разные светофильтры. В первой серии опытов использовался светофильтр, пропускающий только оранжевый свет, а во второй – пропускающий только синий. Как изменились длина волны, соответствующая «красной границе» фотоэффекта, и модуль запирающего напряжения при переходе от первой серии опытов ко второй?\n1) увеличится; 2) уменьшится; 3) не изменится.","answer":"32","type":"short"},
  {"id":18,"q":"Выберите все верные утверждения о физических явлениях, величинах и закономерностях.\n1) Импульсом тела называется величина, равная произведению массы тела на его ускорение.\n2) Теплопередача путём теплопроводности происходит за счёт переноса вещества в струях и потоках.\n3) Модуль сил взаимодействия двух неподвижных точечных заряженных тел в вакууме прямо пропорционален квадрату расстояния между ними.\n4) Электромагнитные колебания в контуре являются гармоническими, если заряд конденсатора с течением времени меняется по закону синуса или косинуса.\n5) β-излучение представляет собой поток электронов или позитронов, возникающих при распаде ядер.","answer":"45","type":"short"},
  {"id":19,"q":"При помощи динамометра измеряют силу тяжести, действующую на пластину. Динамометр проградуирован в ньютонах. Абсолютная погрешность прямого измерения силы динамометром равна цене деления. Какова сила тяжести, действующая на пластину, по показаниям динамометра?","answer":"1.6±0.1","type":"short"},
  {"id":20,"q":"Ученику необходимо на опыте обнаружить зависимость объёма газа от массы газа. У него имеется пять различных сосудов с манометрами. Какие два сосуда необходимо взять ученику, чтобы провести данное исследование?","answer":"23","type":"short"},
  {"id":21,"q":"Между двумя металлическими близко расположенными вертикальными пластинами подвесили на длинной шёлковой нити лёгкую металлическую незаряженную гильзу. Когда к пластинам приложили постоянное высокое напряжение, гильза пришла в движение. Опираясь на законы электростатики и механики, опишите движение гильзы и объясните его.","answer":"Гильза начнёт двигаться влево, после касания пластины станет двигаться вправо, затем — опять влево. Начнутся колебания гильзы между пластинами.","type":"essay"},
  {"id":22,"q":"Тележка массой 30 кг движется со скоростью 2 м/с по гладкой горизонтальной дороге. Мальчик массой 50 кг догоняет тележку и запрыгивает на неё. С какой горизонтальной скоростью относительно дороги должен бежать мальчик, если после взаимодействия тележка станет двигаться со скоростью 3 м/с?","answer":"3,6 м/с","type":"essay"},
  {"id":23,"q":"Действительное изображение предмета, полученное с помощью тонкой собирающей линзы, находится на расстоянии 12 см от линзы. Определите оптическую силу линзы. Расстояние от линзы до предмета 0,05 м.","answer":"28,33 дптр","type":"essay"},
  {"id":24,"q":"В горизонтальном цилиндрическом сосуде под поршнем массой 20 кг и площадью 100 см² находится идеальный газ. Расстояние от поршня до дна сосуда 55 см. На какое расстояние и в какую сторону переместится поршень, если цилиндр начать двигать с ускорением 5 м/с². Атмосферное давление 100 кПа. Температура газа не изменяется.","answer":"5,5 см","type":"essay"},
  {"id":25,"q":"Какая тепловая мощность выделяется на лампе 4 в цепи? Сопротивление каждой из ламп 1 и 2 равно R₁ = 20 Ом, сопротивление каждой из ламп 3 и 4 равно R₂ = 10 Ом. Внутреннее сопротивление источника r = 5 Ом, его ЭДС 100 В.","answer":"62,5 Вт","type":"essay"},
  {"id":26,"q":"Два небольших шара массами m₁= 0,2 кг и m₂= 0,3 кг закреплены на концах невесомого стержня AB, расположенного горизонтально на опорах C и D. Расстояние между опорами l= 0,6 м, а расстояние AC равно 0,2 м. Чему равна длина стержня L, если сила давления стержня на опору D в 2 раза больше, чем на опору C?","answer":"1 м","type":"essay"}
];

const SECTIONS = [
  {"name":"Механика","subs":["Кинематика","Динамика","Законы сохранения","Статика","Механические колебания и волны"]},
  {"name":"МКТ и термодинамика","subs":["МКТ","Термодинамика"]},
  {"name":"Электродинамика","subs":["Электростатика","Постоянный ток","Магнетизм","Электромагнитная индукция","ЭМ колебания и волны"]},
  {"name":"Оптика","subs":["Геометрическая оптика","Волновая оптика"]},
  {"name":"Квантовая физика","subs":["Фотоны и атом","Ядерная физика"]},
  {"name":"СТО","subs":["Основы СТО"]},
  {"name":"Астрофизика","subs":["Солнечная система","Звёзды","Космология"]}
];

const USERS = {
  "Матвей": { password: "123", role: "student" },
  "Худя": { password: "2", role: "student" },
  "Серега": { password: "3", role: "student" },
  "Админ": { password: "1", role: "admin" }
};

let currentUser = null, userRole = "student", userTheme = "light";
let timerSeconds = 0, timerRunning = false;
let lastActivity = Date.now(), pauseStart = null, timerInterval = null;
let currentTask = null, taskStartTime = null, selectedOption = null;
let currentRecipient = null;
let examTimer = null, examTimeLeft = 0, examRunning = false;
let currentExamId = null, currentExamTaskNum = 1;
let examAnswers = {};

function tryLogin() {
  const login = document.getElementById('loginInput').value.trim();
  const pass = document.getElementById('passwordInput').value;
  const err = document.getElementById('loginError');
  if (!login || !pass) { err.textContent='⚠ Заполни оба поля!'; return; }
  if (USERS[login] && USERS[login].password === pass) {
    currentUser = login;
    userRole = USERS[login].role;
    loadUserData();
    err.textContent = '';
    document.getElementById('loginScreen').style.display = 'none';
    document.getElementById('app').style.display = 'flex';
    document.getElementById('userName').textContent = '👤 ' + currentUser;
    if (userRole === 'admin') {
      document.getElementById('adminBadge').style.display = 'inline';
      document.getElementById('adminBtn').style.display = 'block';
      document.getElementById('msgBtn').style.display = 'none';
    } else {
      document.getElementById('adminBadge').style.display = 'none';
      document.getElementById('adminBtn').style.display = 'none';
      document.getElementById('msgBtn').style.display = 'block';
    }
    showSections();
    startTimer();
    timerRunning = false;
    updateTimerDisplay();
    checkUnreadMessages();
    toast('👋 Привет, ' + currentUser + '!');
  } else {
    err.textContent = '❌ Неверный логин или пароль!';
  }
}

function logout() {
  saveUserData();
  currentUser = null;
  userRole = 'student';
  timerRunning = false;
  clearInterval(timerInterval);
  timerInterval = null;
  document.getElementById('app').style.display = 'none';
  document.getElementById('loginScreen').style.display = 'flex';
  document.getElementById('loginInput').value = '';
  document.getElementById('passwordInput').value = '';
  document.getElementById('loginError').textContent = '';
  document.getElementById('adminBadge').style.display = 'none';
  document.getElementById('adminBtn').style.display = 'none';
  document.getElementById('msgBtn').style.display = 'block';
}

function loadUserData() {
  const data = JSON.parse(localStorage.getItem('physics_' + currentUser) || '{}');
  timerSeconds = data.timer || 0;
  userTheme = data.theme || 'light';
  applyTheme(userTheme);
  updateTimerDisplay();
}

function saveUserData() {
  if (currentUser) {
    const data = JSON.parse(localStorage.getItem('physics_' + currentUser) || '{}');
    data.timer = timerSeconds;
    data.theme = userTheme;
    localStorage.setItem('physics_' + currentUser, JSON.stringify(data));
  }
}

function getResults() { return JSON.parse(localStorage.getItem('results_' + currentUser) || '[]'); }
function saveResult(result) {
  const results = getResults();
  results.push(result);
  localStorage.setItem('results_' + currentUser, JSON.stringify(results));
}

function startTimer() {
  if (timerInterval) return;
  timerInterval = setInterval(() => {
    const now = Date.now();
    if (timerRunning && !examRunning && (now - lastActivity) > 10*60*1000) {
      timerRunning = false; pauseStart = now; updateTimerDisplay(); saveUserData();
      showPauseModal('10 минут бездействия');
    }
    if (timerRunning && !examRunning) { timerSeconds++; updateTimerDisplay(); if (timerSeconds % 10 === 0) saveUserData(); }
  }, 1000);
}

function toggleTimer() {
  if (examRunning) { toast('⚠ Нельзя остановить таймер во время пробника!'); return; }
  if (timerRunning) {
    timerRunning = false; pauseStart = Date.now(); updateTimerDisplay(); saveUserData();
    toast('⏸ Таймер остановлен.');
  } else {
    timerRunning = true; lastActivity = Date.now(); pauseStart = null; updateTimerDisplay();
    toast('▶ Таймер запущен!');
  }
}

function resumeFromPause() {
  timerRunning = true;
  lastActivity = Date.now();
  pauseStart = null;
  updateTimerDisplay();
  closePauseModal();
  toast('▶ Таймер запущен! Удачи в решении!');
}

function closePauseModal() { document.getElementById('pauseModal').classList.remove('show'); }

function showPauseModal(awayText) {
  document.getElementById('awayTimeText').textContent = 'Ты отсутствовал: ' + awayText + '. Таймер поставлен на паузу.';
  document.getElementById('pauseModal').classList.add('show');
}

function updateTimerDisplay() {
  const h = String(Math.floor(timerSeconds/3600)).padStart(2,'0');
  const m = String(Math.floor((timerSeconds%3600)/60)).padStart(2,'0');
  const s = String(timerSeconds%60).padStart(2,'0');
  const timerEl = document.getElementById('timer');
  timerEl.textContent = h + ':' + m + ':' + s;
  timerEl.classList.toggle('paused', !timerRunning && !examRunning);
  const btn = document.getElementById('timerToggle');
  btn.textContent = timerRunning ? '⏸' : '▶';
  btn.classList.toggle('paused', !timerRunning);
  btn.disabled = examRunning;
}

function registerActivity() { lastActivity = Date.now(); }
['mousemove','keydown','click','touchstart','scroll'].forEach(ev => window.addEventListener(ev, registerActivity, {passive:true}));

document.addEventListener('visibilitychange', () => {
  if (document.hidden && timerRunning && !examRunning) {
    timerRunning = false; pauseStart = Date.now(); updateTimerDisplay(); saveUserData();
  } else if (!document.hidden && pauseStart && !examRunning) {
    const awaySec = Math.floor((Date.now() - pauseStart)/1000);
    const awayMin = Math.floor(awaySec/60);
    const awayHours = Math.floor(awayMin/60);
    let awayText = '';
    if (awayHours > 0) awayText = awayHours + ' ч ' + (awayMin%60) + ' мин';
    else if (awayMin > 0) awayText = awayMin + ' мин ' + (awaySec%60) + ' с';
    else awayText = awaySec + ' с';
    showPauseModal(awayText);
  }
});

function showSections() {
  const main = document.getElementById('mainContent');
  let html = '<h2>📚 Выбери раздел</h2><div class="section-list">';
  SECTIONS.forEach(s => {
    const count = TASKS.filter(t => t.section === s.name).length;
    html += '<div class="section-card" onclick="showSection(\'' + s.name + '\')"><h3>' + s.name + '</h3><div class="count">📝 ' + count + ' задач в базе</div></div>';
  });
  html += '<div class="section-card" onclick="showExamList()" style="background:linear-gradient(135deg, var(--warning), #f97316); color:white;"><h3>📝 Пробники</h3><div class="count" style="color:white;">Доступные пробники</div></div>';
  html += '</div>';
  main.innerHTML = html;
}

function showSection(name) {
  if (!timerRunning && !examRunning) { toast('⚠ Сначала запусти таймер!'); return; }
  const tasks = TASKS.filter(t => t.section === name);
  const main = document.getElementById('mainContent');
  let html = '<h2>' + name + ' <button class="btn-secondary" onclick="showSections()" style="float:right;">← Назад</button></h2>';
  tasks.forEach(t => {
    html += '<div class="task-card" onclick="showTask(\'' + t.id + '\')"><div class="meta"><span>#' + t.id + ' · ' + t.sub + '</span></div><div class="question">' + t.q + '</div></div>';
  });
  main.innerHTML = html;
}

function showTask(id) {
  if (!timerRunning && !examRunning) { toast('⚠ Сначала запусти таймер!'); return; }
  const task = TASKS.find(t => String(t.id) === String(id));
  if (!task) return;
  currentTask = task; taskStartTime = Date.now(); selectedOption = null;
  const main = document.getElementById('mainContent');
  let html = '<div class="task-card" style="cursor:default;"><div class="meta"><span>' + task.section + ' · #' + task.id + '</span><button class="btn-secondary" onclick="showSection(\'' + task.section + '\')" style="padding:6px 12px;font-size:13px;">← Назад</button></div><div class="question">' + task.q + '</div>';
  if (task.image) html += '<img src="' + task.image + '" class="task-image" onerror="this.style.display=\'none\'">';
  html += '<div class="options" id="options">';
  task.options.forEach((opt, i) => { html += '<div class="option" data-i="' + i + '" onclick="selectOption(' + i + ')">' + String.fromCharCode(1040+i) + ') ' + opt + '</div>'; });
  html += '</div><div class="task-actions"><button class="btn-primary" onclick="checkAnswer()">✓ Проверить</button><button class="btn-secondary" onclick="nextTask()">Следующая →</button></div><div id="feedback" style="margin-top:20px;"></div></div>';
  main.innerHTML = html;
}

function selectOption(i) {
  if (document.querySelector('.option.correct')) return;
  selectedOption = i;
  document.querySelectorAll('.option').forEach((el, idx) => el.classList.toggle('selected', idx === i));
}

function checkAnswer() {
  if (selectedOption === null) { toast('⚠ Выбери вариант'); return; }
  const correct = selectedOption === currentTask.answer;
  document.querySelectorAll('.option').forEach((el, idx) => {
    el.classList.add('disabled');
    if (idx === currentTask.answer) el.classList.add('correct');
    else if (idx === selectedOption) el.classList.add('wrong');
  });
  const time = Math.floor((Date.now() - taskStartTime)/1000);
  saveResult({ date: new Date().toLocaleString('ru-RU'), taskId: currentTask.id, section: currentTask.section, sub: currentTask.sub, question: currentTask.q, userAnswer: currentTask.options[selectedOption], correctAnswer: currentTask.options[currentTask.answer], correct: correct, time: time, user: currentUser });
  const fb = document.getElementById('feedback');
  let feedbackHtml = correct ? '<div style="padding:16px;background:rgba(22,163,74,0.1);border-left:4px solid var(--success);border-radius:8px;"><b>✅ Верно!</b></div>' : '<div style="padding:16px;background:rgba(220,38,38,0.1);border-left:4px solid var(--danger);border-radius:8px;"><b>❌ Неверно.</b> Правильный ответ: <b>' + currentTask.options[currentTask.answer] + '</b></div>';
  if (currentTask.exp) feedbackHtml += '<div class="solution-box"><b>📖 Решение:</b><br><br>' + currentTask.exp + '</div>';
  fb.innerHTML = feedbackHtml;
}

function nextTask() {
  const idx = TASKS.findIndex(t => String(t.id) === String(currentTask.id));
  selectedOption = null; showTask(TASKS[(idx+1) % TASKS.length].id);
}

function showStats() {
  const results = getResults(); const main = document.getElementById('mainContent');
  const total = results.length, correct = results.filter(r => r.correct).length;
  const accuracy = total ? Math.round(correct/total*100) : 0;
  let html = '<h2>📊 Статистика <button class="btn-secondary" onclick="showSections()" style="float:right;">← Назад</button></h2><div class="stats-grid"><div class="stat-card"><div class="value">' + total + '</div><div class="label">Решено задач</div></div><div class="stat-card"><div class="value">' + correct + '</div><div class="label">Правильных</div></div><div class="stat-card"><div class="value">' + accuracy + '%</div><div class="label">Точность</div></div><div class="stat-card"><div class="value">' + (Math.floor(timerSeconds/60) + ' мин') + '</div><div class="label">Всего времени</div></div></div>';
  html += '<div class="export-btns"><button class="btn-primary" onclick="exportCSV()">📥 Выгрузить CSV</button><button class="btn-secondary" onclick="clearResults()">🗑 Очистить историю</button></div>';
  if (results.length > 0) {
    html += '<div style="overflow-x:auto;"><table><thead><tr><th>Дата</th><th>Задача</th><th>Твой ответ</th><th>Результат</th><th>Время</th></tr></thead><tbody>';
    results.slice().reverse().forEach(r => { html += '<tr><td>' + r.date + '</td><td>#' + r.taskId + '</td><td>' + r.userAnswer + '</td><td>' + (r.correct?'✅ Верно':'❌ Неверно') + '</td><td>' + r.time + ' с</td></tr>'; });
    html += '</tbody></table></div>';
  } else {
    html += '<p style="text-align:center;padding:40px;color:var(--muted);">Пока нет решённых задач. Начни тренировку! 🚀</p>';
  }
  main.innerHTML = html;
}

function exportCSV() {
  const results = getResults();
  let csv = '\ufeffДата;Задача;Твой ответ;Правильный;Результат;Время (с)\n';
  results.forEach(r => { csv += r.date + ';#' + r.taskId + ';' + r.userAnswer + ';' + r.correctAnswer + ';' + (r.correct?'Верно':'Неверно') + ';' + r.time + '\n'; });
  const blob = new Blob([csv], {type:'text/csv;charset=utf-8'});
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = 'физика_' + currentUser + '.csv'; a.click();
  toast('📥 CSV скачан!');
}

function clearResults() { if (confirm('Удалить всю историю?')) { localStorage.removeItem('results_' + currentUser); showStats(); } }
function showSettings() { document.getElementById('settingsModal').classList.add('show'); }
function closeSettings() { document.getElementById('settingsModal').classList.remove('show'); }

function applyTheme(theme) {
  userTheme = theme;
  if (theme === 'light') document.documentElement.removeAttribute('data-theme');
  else document.documentElement.setAttribute('data-theme', theme);
  document.querySelectorAll('.theme-btn').forEach(x => x.classList.remove('active'));
  const active = document.querySelector('.theme-btn[data-t="' + theme + '"]');
  if (active) active.classList.add('active');
  saveUserData();
}
document.querySelectorAll('.theme-btn').forEach(b => { b.onclick = () => applyTheme(b.dataset.t); });

// ===== ПРОБНИКИ =====
function showExamList() {
  const main = document.getElementById('mainContent');
  const assignedExams = JSON.parse(localStorage.getItem('assigned_exams') || '{}');
  const userExams = assignedExams[currentUser] || [];
  const completedExams = JSON.parse(localStorage.getItem('completed_exams_' + currentUser) || '[]');
  
  let html = '<h2>📝 Пробники <button class="btn-secondary" onclick="showSections()" style="float:right;">← Назад</button></h2>';
  
  if (userExams.length === 0) {
    html += '<div class="task-card" style="text-align:center;padding:40px;"><p style="color:var(--muted);font-size:16px;">У тебя пока нет доступных пробников.<br>Администратор должен выдать тебе пробник.</p></div>';
  } else {
    userExams.forEach(examId => {
      const completed = completedExams.includes(examId);
      html += '<div class="task-card" style="' + (completed ? 'opacity:0.6;' : '') + '" onclick="' + (completed ? '' : 'startExam(\'' + examId + '\')') + '">' +
        '<div class="meta"><span>📝 Пробник №' + examId + '</span>' +
        (completed ? '<span style="color:var(--success);font-weight:600;">✅ Пройден</span>' : '<span style="color:var(--accent);font-weight:600;">▶ Начать</span>') +
        '</div>' +
        '<div class="question">26 задач · 3 часа 55 минут' + (completed ? ' · Результат сохранён' : '') + '</div>' +
      '</div>';
    });
  }
  main.innerHTML = html;
}

function startExam(examId) {
  if (!timerRunning) { toast('⚠ Сначала запусти таймер!'); return; }
  if (confirm('Начать пробник №' + examId + '?\n\n⏱ У тебя будет 3 часа 55 минут.\n⚠ Таймер нельзя поставить на паузу.\n🎯 У тебя только одна попытка.')) {
    currentExamId = examId;
    currentExamTaskNum = 1;
    examTimeLeft = 3*3600 + 55*60;
    examRunning = true;
    timerRunning = false;
    examAnswers = {};
    updateTimerDisplay();
    showExamTask(1);
    startExamTimer();
  }
}

function startExamTimer() {
  if (examTimer) clearInterval(examTimer);
  examTimer = setInterval(() => {
    examTimeLeft--;
    const h = Math.floor(examTimeLeft/3600);
    const m = Math.floor((examTimeLeft%3600)/60);
    const s = examTimeLeft%60;
    document.getElementById('timer').textContent = h + ':' + String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0');
    document.getElementById('timer').classList.remove('paused');
    if (examTimeLeft <= 0) {
      finishExam(currentExamId);
    }
  }, 1000);
}

function saveCurrentExamAnswer() {
  if (!currentExamId) return;
  const task = EXAM_TASKS.find(t => t.id === currentExamTaskNum);
  if (!task) return;
  if (task.type === 'short') {
    const input = document.getElementById('examAnswer');
    if (input) {
      const val = input.value.trim();
      if (val) examAnswers[currentExamTaskNum] = { answer: val, type: 'short' };
      else if (!examAnswers[currentExamTaskNum]) examAnswers[currentExamTaskNum] = { answer: '', type: 'short', skipped: true };
    }
  } else {
    const textarea = document.getElementById('examEssay');
    if (textarea) {
      const val = textarea.value.trim();
      if (val) examAnswers[currentExamTaskNum] = { answer: val, type: 'essay' };
      else if (!examAnswers[currentExamTaskNum]) examAnswers[currentExamTaskNum] = { answer: '', type: 'essay', skipped: true };
    }
  }
}

function showExamTask(taskNum) {
  saveCurrentExamAnswer();
  currentExamTaskNum = taskNum;
  const task = EXAM_TASKS.find(t => t.id === taskNum);
  if (!task) return;
  currentTask = task;
  const main = document.getElementById('mainContent');
  
  const h = Math.floor(examTimeLeft/3600);
  const m = Math.floor((examTimeLeft%3600)/60);
  const s = examTimeLeft%60;
  const timeStr = h + ':' + String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0');
  
  let html = '<div class="exam-timer">⏱ Осталось: ' + timeStr + '</div>';
  html += '<div class="exam-layout">';
  html += '<div class="exam-panel"><h3>📋 Задания</h3><div class="task-grid">';
  for (let i = 1; i <= 26; i++) {
    let cls = 'task-num-btn';
    if (i === taskNum) cls += ' current';
    else if (examAnswers[i]) {
      if (examAnswers[i].skipped) cls += ' skipped';
      else cls += (examAnswers[i].type === 'essay' ? ' essay-answered' : ' answered');
    }
    html += '<div class="' + cls + '" onclick="showExamTask(' + i + ')">' + i + '</div>';
  }
  html += '</div>';
  html += '<div class="exam-nav-hint"><kbd>Ctrl+Z</kbd> — предыдущая задача<br><kbd>Enter</kbd> — ответить / далее</div>';
  html += '</div>';
  html += '<div class="exam-content">';
  html += '<div class="task-card" style="cursor:default;">';
  html += '<div class="meta"><span>Пробник №' + currentExamId + ' · Задача ' + taskNum + ' из 26</span></div>';
  html += '<div class="question">' + task.q + '</div>';
  
  if (task.type === 'short') {
    const savedAnswer = examAnswers[taskNum] ? examAnswers[taskNum].answer : '';
    html += '<input type="text" class="answer-input" id="examAnswer" placeholder="Введи ответ (число или последовательность цифр)" value="' + savedAnswer.replace(/"/g,'&quot;') + '">';
    html += '<div class="task-actions"><button class="btn-primary" onclick="submitExamAnswer()">✓ Ответить (Enter)</button>';
    if (taskNum > 1) html += '<button class="btn-secondary" onclick="showExamTask(' + (taskNum-1) + ')">← Предыдущая</button>';
    if (taskNum < 26) html += '<button class="btn-secondary" onclick="showExamTask(' + (taskNum+1) + ')">Следующая →</button>';
    html += '<button class="btn-danger" onclick="finishExam(\'' + currentExamId + '\')">🏁 Завершить</button></div>';
  } else {
    const savedAnswer = examAnswers[taskNum] ? examAnswers[taskNum].answer : '';
    html += '<textarea class="essay-input" id="examEssay" placeholder="Напиши развёрнутое решение задачи...">' + savedAnswer.replace(/</g,'&lt;') + '</textarea>';
    html += '<div class="task-actions"><button class="btn-primary" onclick="submitExamEssay()">✓ Ответить (Enter)</button>';
    if (taskNum > 1) html += '<button class="btn-secondary" onclick="showExamTask(' + (taskNum-1) + ')">← Предыдущая</button>';
    if (taskNum < 26) html += '<button class="btn-secondary" onclick="showExamTask(' + (taskNum+1) + ')">Следующая →</button>';
    html += '<button class="btn-danger" onclick="finishExam(\'' + currentExamId + '\')">🏁 Завершить</button></div>';
  }
  html += '</div></div></div>';
  main.innerHTML = html;
  
  setTimeout(() => {
    if (task.type === 'short') {
      const input = document.getElementById('examAnswer');
      if (input) input.focus();
    } else {
      const textarea = document.getElementById('examEssay');
      if (textarea) textarea.focus();
    }
  }, 50);
}

function submitExamAnswer() {
  const input = document.getElementById('examAnswer');
  if (!input) return;
  const answer = input.value.trim();
  if (!answer) { toast('⚠ Введи ответ!'); return; }
  const task = EXAM_TASKS.find(t => t.id === currentExamTaskNum);
  const correct = answer.toLowerCase().replace(/\s/g,'').replace(',','.') === task.answer.toLowerCase().replace(/\s/g,'').replace(',','.');
  examAnswers[currentExamTaskNum] = { answer: answer, type: 'short', correct: correct };
  toast(correct ? '✅ Верно!' : '❌ Неверно. Правильный: ' + task.answer);
  if (currentExamTaskNum < 26) showExamTask(currentExamTaskNum + 1);
  else toast('🏁 Все задачи пройдены! Можешь завершить пробник.');
}

function submitExamEssay() {
  const textarea = document.getElementById('examEssay');
  if (!textarea) return;
  const essay = textarea.value.trim();
  if (!essay) { toast('⚠ Напиши решение!'); return; }
  examAnswers[currentExamTaskNum] = { answer: essay, type: 'essay' };
  toast('✅ Ответ сохранён!');
  if (currentExamTaskNum < 26) showExamTask(currentExamTaskNum + 1);
  else toast('🏁 Все задачи пройдены! Можешь завершить пробник.');
}

function finishExam(examId) {
  saveCurrentExamAnswer();
  if (examTimer) clearInterval(examTimer);
  examRunning = false;
  timerRunning = true;
  lastActivity = Date.now();
  updateTimerDisplay();
  
  const results = [];
  for (const taskNum in examAnswers) {
    const task = EXAM_TASKS.find(t => t.id === parseInt(taskNum));
    results.push({
      taskNum: parseInt(taskNum),
      answer: examAnswers[taskNum].answer,
      correct: examAnswers[taskNum].correct || null,
      type: examAnswers[taskNum].type,
      skipped: examAnswers[taskNum].skipped || false,
      date: new Date().toLocaleString('ru-RU')
    });
  }
  const allResults = JSON.parse(localStorage.getItem('exam_results_' + currentUser) || '{}');
  allResults[examId] = results;
  localStorage.setItem('exam_results_' + currentUser, JSON.stringify(allResults));
  
  const completed = JSON.parse(localStorage.getItem('completed_exams_' + currentUser) || '[]');
  if (!completed.includes(examId)) {
    completed.push(examId);
    localStorage.setItem('completed_exams_' + currentUser, JSON.stringify(completed));
  }
  
  toast('🏁 Пробник завершён! Результаты сохранены.');
  showExamList();
}

// ===== ГОРЯЧИЕ КЛАВИШИ =====
document.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && examRunning && document.activeElement.tagName !== 'BUTTON') {
    const task = EXAM_TASKS.find(t => t.id === currentExamTaskNum);
    if (task) {
      if (task.type === 'short') submitExamAnswer();
      else submitExamEssay();
    }
    return;
  }
  if ((e.ctrlKey || e.metaKey) && e.key === 'z' && examRunning) {
    e.preventDefault();
    if (currentExamTaskNum > 1) showExamTask(currentExamTaskNum - 1);
    else toast('⚠ Это первая задача');
    return;
  }
  if (e.key === 'Enter' && document.activeElement && document.activeElement.id === 'chatInput') { sendChatMessage(); return; }
  if (e.key === 'Enter' && document.activeElement && document.activeElement.id === 'adminChatInput') { sendAdminChatMessage(); return; }
});

// ===== СООБЩЕНИЯ =====
function getMessages() { return JSON.parse(localStorage.getItem('messages_' + currentUser) || '[]'); }
function markMessagesRead() {
  const messages = getMessages();
  messages.forEach(m => m.read = true);
  localStorage.setItem('messages_' + currentUser, JSON.stringify(messages));
  updateMessageBadge();
}

function checkUnreadMessages() {
  const messages = getMessages();
  const unread = messages.filter(m => !m.read).length;
  updateMessageBadge();
  if (unread > 0 && userRole !== 'admin') {
    setTimeout(() => { toast('💬 У тебя ' + unread + ' новое сообщение от админа!'); }, 1000);
  }
}

function updateMessageBadge() {
  const messages = getMessages();
  const unread = messages.filter(m => !m.read).length;
  const badge = document.getElementById('msgBadge');
  if (unread > 0) { badge.textContent = unread; badge.style.display = 'flex'; }
  else { badge.style.display = 'none'; }
}

function showMessages() {
  markMessagesRead();
  const messages = getMessages();
  const list = document.getElementById('messagesList');
  if (messages.length === 0) {
    list.innerHTML = '<p style="text-align:center;color:var(--muted);padding:20px;">Сообщений пока нет</p>';
  } else {
    list.innerHTML = messages.map(m => {
      const isAdmin = m.from === 'Админ';
      return '<div class="chat-message ' + (isAdmin ? 'admin' : 'student') + '">' +
        '<div class="meta">' + m.from + ' · ' + m.date + '</div>' +
        '<div>' + m.text + '</div>' +
      '</div>';
    }).join('');
  }
  list.scrollTop = list.scrollHeight;
  document.getElementById('messagesModal').classList.add('show');
}

function sendChatMessage() {
  const text = document.getElementById('chatInput').value.trim();
  if (!text) return;
  const msg = { from: currentUser, to: 'Админ', text: text, date: new Date().toLocaleString('ru-RU'), read: false };
  const userMessages = getMessages();
  userMessages.push(msg);
  localStorage.setItem('messages_' + currentUser, JSON.stringify(userMessages));
  const adminMessages = JSON.parse(localStorage.getItem('messages_Админ') || '[]');
  adminMessages.push(msg);
  localStorage.setItem('messages_Админ', JSON.stringify(adminMessages));
  document.getElementById('chatInput').value = '';
  showMessages();
}

function closeMessages() { document.getElementById('messagesModal').classList.remove('show'); }

// ===== АДМИН-ПАНЕЛЬ =====
function showAdminPanel() {
  if (userRole !== 'admin') return;
  const content = document.getElementById('adminContent');
  let html = '<h3 style="margin-bottom:16px;">👥 Все пользователи</h3>';
  
  for (const username in USERS) {
    if (username === 'Админ') continue;
    const userData = JSON.parse(localStorage.getItem('physics_' + username) || '{}');
    const userResults = JSON.parse(localStorage.getItem('results_' + username) || '[]');
    const examResults = JSON.parse(localStorage.getItem('exam_results_' + username) || '{}');
    const timer = userData.timer || 0;
    const total = userResults.length;
    const correct = userResults.filter(r => r.correct).length;
    const accuracy = total ? Math.round(correct/total*100) : 0;
    const lastActive = userResults.length > 0 ? userResults[userResults.length-1].date : 'Неактивен';
    const completedExams = Object.keys(examResults).length;
    
    html += '<div class="admin-user-card">' +
      '<h3>👤 ' + username + '</h3>' +
      '<div class="stats">' +
        '<div class="stat">⏱ Время: <strong>' + Math.floor(timer/60) + ' мин</strong></div>' +
        '<div class="stat">📝 Решено: <strong>' + total + '</strong></div>' +
        '<div class="stat">✅ Точность: <strong>' + accuracy + '%</strong></div>' +
        '<div class="stat">🏁 Пробников: <strong>' + completedExams + '</strong></div>' +
        '<div class="stat">🕐 Активность: <strong>' + lastActive + '</strong></div>' +
      '</div>' +
      '<div class="admin-actions">' +
        '<button class="btn-primary" onclick="openChat(\'' + username + '\')">💬 Чат</button>' +
        '<button class="btn-secondary" onclick="assignExam(\'' + username + '\')">📝 Выдать пробник</button>' +
        '<button class="btn-secondary" onclick="viewExamResults(\'' + username + '\')">📊 Результаты</button>' +
        '<button class="btn-secondary" onclick="showExamReview(\'' + username + '\')">📋 Пробник с ответами</button>' +
      '</div>' +
    '</div>';
  }
  
  content.innerHTML = html;
  document.getElementById('adminModal').classList.add('show');
}

function closeAdmin() { document.getElementById('adminModal').classList.remove('show'); }

function openChat(username) {
  currentRecipient = username;
  document.getElementById('chatRecipient').textContent = username;
  closeAdmin();
  showAdminChat(username);
  document.getElementById('chatModal').classList.add('show');
}

function showAdminChat(username) {
  const userMessages = JSON.parse(localStorage.getItem('messages_' + username) || '[]');
  const adminMessages = JSON.parse(localStorage.getItem('messages_Админ') || '[]');
  const allMessages = [...userMessages.filter(m => m.from === username || m.to === username), ...adminMessages.filter(m => m.to === username || m.from === username)]
    .filter((m, i, arr) => arr.findIndex(x => x.from === m.from && x.text === m.text && x.date === m.date) === i)
    .sort((a,b) => new Date(a.date) - new Date(b.date));
  const list = document.getElementById('adminChatList');
  if (allMessages.length === 0) {
    list.innerHTML = '<p style="text-align:center;color:var(--muted);padding:20px;">Сообщений пока нет</p>';
  } else {
    list.innerHTML = allMessages.map(m => {
      const isAdmin = m.from === 'Админ';
      return '<div class="chat-message ' + (isAdmin ? 'admin' : 'student') + '">' +
        '<div class="meta">' + m.from + ' · ' + m.date + '</div>' +
        '<div>' + m.text + '</div>' +
      '</div>';
    }).join('');
  }
  list.scrollTop = list.scrollHeight;
}

function sendAdminChatMessage() {
  const text = document.getElementById('adminChatInput').value.trim();
  if (!text || !currentRecipient) return;
  const msg = { from: 'Админ', to: currentRecipient, text: text, date: new Date().toLocaleString('ru-RU'), read: false };
  const userMessages = JSON.parse(localStorage.getItem('messages_' + currentRecipient) || '[]');
  userMessages.push(msg);
  localStorage.setItem('messages_' + currentRecipient, JSON.stringify(userMessages));
  const adminMessages = JSON.parse(localStorage.getItem('messages_Админ') || '[]');
  adminMessages.push(msg);
  localStorage.setItem('messages_Админ', JSON.stringify(adminMessages));
  document.getElementById('adminChatInput').value = '';
  showAdminChat(currentRecipient);
  toast('✅ Сообщение отправлено!');
}

function closeAdminChat() {
  document.getElementById('chatModal').classList.remove('show');
  currentRecipient = null;
}

function assignExam(username) {
  const examId = prompt('Введи номер пробника (например: 1):');
  if (!examId) return;
  const assigned = JSON.parse(localStorage.getItem('assigned_exams') || '{}');
  if (!assigned[username]) assigned[username] = [];
  if (assigned[username].includes(examId)) { toast('⚠ Этот пробник уже выдан!'); return; }
  assigned[username].push(examId);
  localStorage.setItem('assigned_exams', JSON.stringify(assigned));
  toast('✅ Пробник №' + examId + ' выдан пользователю ' + username + '!');
}

function viewExamResults(username) {
  const examResults = JSON.parse(localStorage.getItem('exam_results_' + username) || '{}');
  const content = document.getElementById('adminContent');
  let html = '<h3 style="margin-bottom:16px;">📊 Результаты пробников: ' + username + ' <button class="btn-secondary" onclick="showAdminPanel()" style="float:right;">← Назад</button></h3>';
  
  if (Object.keys(examResults).length === 0) {
    html += '<div class="task-card" style="text-align:center;padding:40px;"><p style="color:var(--muted);">Пользователь ещё не проходил пробники.</p></div>';
  } else {
    for (const examId in examResults) {
      const results = examResults[examId];
      const shortCorrect = results.filter(r => r.type === 'short' && r.correct).length;
      const shortTotal = results.filter(r => r.type === 'short').length;
      const essayCount = results.filter(r => r.type === 'essay').length;
      const skipped = results.filter(r => r.skipped).length;
      html += '<div class="admin-user-card">' +
        '<h3>📝 Пробник №' + examId + '</h3>' +
        '<div class="stats">' +
          '<div class="stat">Краткие: <strong>' + shortCorrect + '/' + shortTotal + '</strong></div>' +
          '<div class="stat">Развёрнутые: <strong>' + essayCount + '</strong></div>' +
          '<div class="stat">Пропущено: <strong style="color:var(--danger);">' + skipped + '</strong></div>' +
        '</div>' +
        '<div style="max-height:300px;overflow-y:auto;margin-top:12px;">';
      results.forEach(r => {
        const status = r.type === 'short' ? (r.correct ? '✅' : (r.skipped ? '⚪' : '❌')) : '📝';
        html += '<div style="padding:10px;background:var(--bg);border-radius:8px;margin-bottom:8px;border-left:3px solid ' + (r.correct ? 'var(--success)' : (r.skipped ? 'var(--border)' : 'var(--danger)')) + ';">' +
          '<strong>Задача ' + r.taskNum + ':</strong> ' + status + '<br>' +
          '<em style="color:var(--muted);">Ответ:</em> ' + (r.answer || '—') +
        '</div>';
      });
      html += '</div></div>';
    }
  }
  content.innerHTML = html;
}

// ===== ПРОСМОТР ПРОБНИКА С ОТВЕТАМИ (АДМИН) =====
function showExamReview(username) {
  document.getElementById('examReviewTitle').textContent = '📋 Пробник №1 — все задачи с ответами';
  const content = document.getElementById('examReviewContent');
  let html = '<p style="margin-bottom:16px;color:var(--muted);font-size:14px;">Просмотр пробника для пользователя: <strong>' + username + '</strong>. Правильные ответы выделены зелёным.</p>';
  
  EXAM_TASKS.forEach(task => {
    const isEssay = task.type === 'essay';
    html += '<div class="exam-review-task">';
    html += '<div class="task-header">';
    html += '<span class="task-number">Задача №' + task.id + '</span>';
    html += '<span class="task-type">' + (isEssay ? '📝 Развёрнутый ответ' : '🔢 Краткий ответ') + '</span>';
    html += '</div>';
    html += '<div class="question" style="line-height:1.7;margin-bottom:12px;">' + task.q + '</div>';
    html += '<div class="correct-answer-box">';
    html += '<strong>✅ Правильный ответ:</strong> ' + task.answer;
    html += '</div>';
    
    // Показать ответ ученика, если есть
    const examResults = JSON.parse(localStorage.getItem('exam_results_' + username) || '{}');
    for (const examId in examResults) {
      const userAnswer = examResults[examId].find(r => r.taskNum === task.id);
      if (userAnswer) {
        html += '<div class="student-answer-box">';
        html += '<strong>👤 Ответ ' + username + ':</strong> ' + (userAnswer.answer || '—');
        if (userAnswer.type === 'short') {
          html += ' <span style="color:' + (userAnswer.correct ? 'var(--success)' : 'var(--danger)') + ';font-weight:700;">' + (userAnswer.correct ? '✅' : '❌') + '</span>';
        }
        html += '</div>';
        break;
      }
    }
    
    html += '</div>';
  });
  
  content.innerHTML = html;
  document.getElementById('examReviewModal').classList.add('show');
}

function closeExamReview() {
  document.getElementById('examReviewModal').classList.remove('show');
}

let toastTimeout;
function toast(msg) {
  const el = document.getElementById('toast'); el.textContent = msg; el.classList.add('show');
  clearTimeout(toastTimeout); toastTimeout = setTimeout(() => el.classList.remove('show'), 3000);
}

document.getElementById('passwordInput').addEventListener('keydown', e => { if (e.key==='Enter') tryLogin(); });
</script>
</body>
</html>
