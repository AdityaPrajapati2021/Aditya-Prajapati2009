<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>PassGuard — Password Strength Checker</title>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@300;400;500;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --navy:  #0A0E1A;
      --navy2: #111827;
      --navy3: #1C2333;
      --cyan:  #00F5FF;
      --white: #E8F4F8;
      --muted: #6B8499;
      --amber: #FFB800;
      --red:   #FF3366;
      --green: #00E676;
      --border: rgba(0,245,255,0.12);
    }
    body {
      background: var(--navy);
      color: var(--white);
      font-family: 'Space Grotesk', sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      overflow-x: hidden;
    }
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(0,245,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,245,255,0.03) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
      z-index: 0;
    }
    header {
      width: 100%;
      max-width: 760px;
      padding: 48px 24px 0;
      position: relative;
      z-index: 1;
    }
    .logo {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 48px;
    }
    .logo-icon {
      width: 36px;
      height: 36px;
      background: var(--cyan);
      border-radius: 8px;
      display: grid;
      place-items: center;
    }
    .logo-text { font-size: 18px; font-weight: 700; letter-spacing: 0.04em; }
    .logo-text span { color: var(--cyan); }
    .eyebrow {
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.15em;
      color: var(--cyan);
      text-transform: uppercase;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .eyebrow::before { content:''; display:block; width:24px; height:1px; background:var(--cyan); }
    h1 {
      font-size: clamp(32px, 5vw, 52px);
      font-weight: 700;
      line-height: 1.1;
      letter-spacing: -0.02em;
      margin-bottom: 16px;
    }
    h1 em { font-style: normal; color: var(--cyan); }
    .subtitle { font-size: 16px; color: var(--muted); line-height: 1.6; max-width: 480px; margin-bottom: 40px; }
    main {
      width: 100%;
      max-width: 760px;
      padding: 0 24px 80px;
      position: relative;
      z-index: 1;
    }
    .card {
      background: var(--navy2);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 32px;
      margin-bottom: 20px;
    }
    .input-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.12em;
      color: var(--muted);
      text-transform: uppercase;
      display: block;
      margin-bottom: 10px;
    }
    .input-row { display: flex; gap: 10px; margin-bottom: 28px; }
    #password-input {
      flex: 1;
      background: var(--navy3);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 14px 18px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 16px;
      color: var(--white);
      outline: none;
      transition: border-color 0.2s;
      letter-spacing: 0.08em;
    }
    #password-input::placeholder { color: var(--muted); letter-spacing: 0.04em; }
    #password-input:focus { border-color: var(--cyan); box-shadow: 0 0 0 3px rgba(0,245,255,0.08); }
    .toggle-btn {
      background: var(--navy3);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      width: 50px;
      cursor: pointer;
      color: var(--muted);
      display: grid;
      place-items: center;
      transition: color 0.2s, border-color 0.2s;
    }
    .toggle-btn:hover { color: var(--cyan); border-color: var(--cyan); }
    .strength-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 10px;
    }
    .strength-label-text {
      font-size: 13px;
      color: var(--muted);
      font-family: 'JetBrains Mono', monospace;
      letter-spacing: 0.06em;
    }
    #strength-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--muted);
      transition: color 0.4s;
    }
    .meter-track {
      height: 8px;
      background: var(--navy3);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 10px;
    }
    #meter-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      transition: width 0.5s cubic-bezier(0.4,0,0.2,1), background 0.4s;
      background: var(--cyan);
    }
    .segments { display: flex; gap: 5px; margin-bottom: 28px; }
    .seg {
      flex: 1;
      height: 4px;
      border-radius: 999px;
      background: var(--navy3);
      transition: background 0.4s;
    }
    .stats { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 28px; }
    .stat-box {
      background: var(--navy3);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px 18px;
    }
    .stat-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      letter-spacing: 0.12em;
      color: var(--muted);
      text-transform: uppercase;
      margin-bottom: 6px;
    }
    .stat-value {
      font-family: 'JetBrains Mono', monospace;
      font-size: 20px;
      font-weight: 700;
      color: var(--cyan);
      transition: color 0.4s;
    }
    .stat-unit { font-size: 12px; color: var(--muted); margin-left: 4px; }
    .checks-title {
      font-size: 12px;
      font-family: 'JetBrains Mono', monospace;
      letter-spacing: 0.1em;
      color: var(--muted);
      text-transform: uppercase;
      margin-bottom: 14px;
    }
    .checks-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .check-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      background: var(--navy3);
      border-radius: 8px;
      font-size: 13px;
      transition: opacity 0.3s;
      opacity: 0.4;
    }
    .check-item.pass { opacity: 1; }
    .check-dot {
      width: 8px; height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
      background: var(--muted);
      transition: background 0.3s;
    }
    .check-item.pass .check-dot { background: var(--green); }
    .feedback-section { margin-top: 20px; }
    #feedback-list { display: flex; flex-direction: column; gap: 8px; }
    .msg {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 12px 16px;
      border-radius: 8px;
      font-size: 13px;
      line-height: 1.5;
    }
    .msg.warning {
      background: rgba(255,51,102,0.08);
      border: 1px solid rgba(255,51,102,0.2);
      color: #FF8FAB;
    }
    .msg.tip {
      background: rgba(0,230,118,0.07);
      border: 1px solid rgba(0,230,118,0.15);
      color: #80FFB8;
    }
    .msg-icon { flex-shrink: 0; margin-top: 1px; }
    footer {
      position: relative;
      z-index: 1;
      text-align: center;
      font-size: 12px;
      font-family: 'JetBrains Mono', monospace;
      color: var(--muted);
      padding-bottom: 32px;
    }
    footer span { color: var(--cyan); }
    @keyframes scanLine {
      0% { transform: translateY(-100%); opacity: 0.6; }
      100% { transform: translateY(100vh); opacity: 0; }
    }
    .scanline {
      position: fixed; top: 0; left: 0; right: 0; height: 2px;
      background: linear-gradient(90deg, transparent, var(--cyan), transparent);
      animation: scanLine 1.8s ease-in-out forwards;
      z-index: 999; pointer-events: none;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    header { animation: fadeUp 0.6s ease both; }
    main   { animation: fadeUp 0.6s 0.15s ease both; }
    @media (max-width: 520px) {
      .checks-grid { grid-template-columns: 1fr; }
      .card { padding: 20px; }
    }
  </style>
</head>
<body>

<div class="scanline"></div>

<header>
  <div class="logo">
    <div class="logo-icon">
      <svg width="20" height="20" fill="none" viewBox="0 0 24 24" stroke="#0A0E1A" stroke-width="2.5">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
      </svg>
    </div>
    <div class="logo-text">Pass<span>Guard</span></div>
  </div>
  <div class="eyebrow">Cybersecurity Tool</div>
  <h1>How strong is<br/>your <em>password?</em></h1>
  <p class="subtitle">Real-time strength analysis — entropy, attack resistance, and pattern detection. Nothing you type leaves your device.</p>
</header>

<main>
  <div class="card">

    <span class="input-label">// enter password to analyze</span>
    <div class="input-row">
      <input type="password" id="password-input" placeholder="Type your password here…" autocomplete="off" spellcheck="false"/>
      <button class="toggle-btn" id="toggle-vis" title="Show/hide password">
        <svg id="eye-icon" width="20" height="20" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
          <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
        </svg>
      </button>
    </div>

    <div class="strength-header">
      <span class="strength-label-text">STRENGTH</span>
      <span id="strength-label">—</span>
    </div>
    <div class="meter-track"><div id="meter-fill"></div></div>
    <div class="segments">
      <div class="seg" id="s0"></div>
      <div class="seg" id="s1"></div>
      <div class="seg" id="s2"></div>
      <div class="seg" id="s3"></div>
      <div class="seg" id="s4"></div>
    </div>

    <div class="stats">
      <div class="stat-box">
        <div class="stat-label">Entropy</div>
        <div class="stat-value" id="stat-entropy">—<span class="stat-unit">bits</span></div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Est. Crack Time</div>
        <div class="stat-value" id="stat-crack" style="font-size:15px; padding-top:4px;">—</div>
      </div>
    </div>

    <div class="checks-title">// security checklist</div>
    <div class="checks-grid">
      <div class="check-item" id="chk-len8">   <div class="check-dot"></div><span>8+ characters</span></div>
      <div class="check-item" id="chk-len12">  <div class="check-dot"></div><span>12+ characters</span></div>
      <div class="check-item" id="chk-lower">  <div class="check-dot"></div><span>Lowercase letters</span></div>
      <div class="check-item" id="chk-upper">  <div class="check-dot"></div><span>Uppercase letters</span></div>
      <div class="check-item" id="chk-digit">  <div class="check-dot"></div><span>Numbers</span></div>
      <div class="check-item" id="chk-symbol"> <div class="check-dot"></div><span>Special symbols</span></div>
      <div class="check-item" id="chk-repeat"> <div class="check-dot"></div><span>No repeated chars</span></div>
      <div class="check-item" id="chk-common"> <div class="check-dot"></div><span>No common words</span></div>
    </div>

    <div class="feedback-section">
      <div id="feedback-list"></div>
    </div>
  </div>

  <footer>
    PassGuard · <span>Cybersecurity Project</span> · 100% local — no data is sent anywhere
  </footer>
</main>

<script>
  const inp    = document.getElementById('password-input');
  const toggle = document.getElementById('toggle-vis');
  const eyeIcon= document.getElementById('eye-icon');
  const lbl    = document.getElementById('strength-label');
  const fill   = document.getElementById('meter-fill');
  const segs   = [0,1,2,3,4].map(i => document.getElementById('s'+i));
  const entropy= document.getElementById('stat-entropy');
  const crack  = document.getElementById('stat-crack');
  const fbList = document.getElementById('feedback-list');

  const COLORS = {
    'very-weak': '#FF3366',
    'weak':      '#FF7043',
    'fair':      '#FFB800',
    'strong':    '#69F0AE',
    'very-strong':'#00F5FF'
  };

  // Show/hide password
  toggle.addEventListener('click', () => {
    const hidden = inp.type === 'password';
    inp.type = hidden ? 'text' : 'password';
    eyeIcon.innerHTML = hidden
      ? `<path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21"/>`
      : `<path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>`;
  });

  // ── Core analysis (all logic in JS, no server needed) ──
  function calcEntropy(pw) {
    let cs = 0;
    if (/[a-z]/.test(pw)) cs += 26;
    if (/[A-Z]/.test(pw)) cs += 26;
    if (/\d/.test(pw))    cs += 10;
    if (/[^a-zA-Z0-9]/.test(pw)) cs += 32;
    return cs === 0 ? 0 : pw.length * Math.log2(cs);
  }

  function crackTime(bits) {
    const gps = 1e10; // 10 billion guesses/sec
    const sec = (Math.pow(2, bits) / gps) / 2;
    if (sec < 1)         return 'instantly';
    if (sec < 60)        return Math.round(sec) + ' seconds';
    if (sec < 3600)      return Math.round(sec/60) + ' minutes';
    if (sec < 86400)     return Math.round(sec/3600) + ' hours';
    if (sec < 31536000)  return Math.round(sec/86400) + ' days';
    if (sec < 3.15e9)    return Math.round(sec/31536000) + ' years';
    return 'centuries';
  }

  function analyze(pw) {
    if (!pw) { reset(); return; }

    const len       = pw.length;
    const hasLower  = /[a-z]/.test(pw);
    const hasUpper  = /[A-Z]/.test(pw);
    const hasDigit  = /\d/.test(pw);
    const hasSymbol = /[^a-zA-Z0-9]/.test(pw);
    const noRepeat  = !/(.)\1{2,}/.test(pw);
    const lower     = pw.toLowerCase();
    const commonWords = ['password','admin','login','welcome','monkey','dragon',
                         'master','sunshine','princess','football','iloveyou',
                         'letmein','shadow','superman','baseball','qwerty','abc123'];
    const noCommon  = !commonWords.some(w => lower.includes(w));
    const noSeq     = !/012|123|234|345|456|567|678|789|890|abc|bcd|cde|def/.test(lower);

    // Score
    let score = 0;
    if (len >= 16) score += 30;
    else if (len >= 12) score += 20;
    else if (len >= 8)  score += 10;

    score += [hasLower, hasUpper, hasDigit, hasSymbol].filter(Boolean).length * 12;

    const bits = calcEntropy(pw);
    if (bits >= 80) score += 20;
    else if (bits >= 50) score += 10;

    if (!noRepeat) score -= 10;
    if (!noSeq)    score -= 8;
    if (!noCommon) score -= 15;

    score = Math.max(0, Math.min(100, score));

    // Label & color
    let label, colorKey;
    if (score < 20)      { label = 'Very Weak';   colorKey = 'very-weak';   }
    else if (score < 40) { label = 'Weak';         colorKey = 'weak';        }
    else if (score < 60) { label = 'Fair';         colorKey = 'fair';        }
    else if (score < 80) { label = 'Strong';       colorKey = 'strong';      }
    else                 { label = 'Very Strong';  colorKey = 'very-strong'; }

    const color = COLORS[colorKey];

    // Update meter
    fill.style.width      = score + '%';
    fill.style.background = color;

    // Update label
    lbl.textContent = label;
    lbl.style.color = color;

    // Update segments (0-4 lit)
    const lit = score < 20 ? 0 : score < 40 ? 1 : score < 60 ? 2 : score < 80 ? 3 : 4;
    segs.forEach((s, i) => {
      s.style.background = i < lit ? color : '';
    });

    // Stats
    entropy.innerHTML = Math.round(bits) + '<span class="stat-unit">bits</span>';
    entropy.style.color = color;
    crack.textContent = crackTime(bits);
    crack.style.color = color;

    // Checks
    setCheck('chk-len8',   len >= 8);
    setCheck('chk-len12',  len >= 12);
    setCheck('chk-lower',  hasLower);
    setCheck('chk-upper',  hasUpper);
    setCheck('chk-digit',  hasDigit);
    setCheck('chk-symbol', hasSymbol);
    setCheck('chk-repeat', noRepeat);
    setCheck('chk-common', noCommon);

    // Feedback
    const warnings = [], tips = [];
    if (len < 8)    warnings.push('Too short — use at least 8 characters.');
    if (!hasLower)  warnings.push('Add some lowercase letters (a–z).');
    if (!hasUpper)  warnings.push('Add some uppercase letters (A–Z).');
    if (!hasDigit)  warnings.push('Add some numbers (0–9).');
    if (!hasSymbol) tips.push('Adding symbols like @, #, ! makes it much stronger.');
    if (!noRepeat)  warnings.push("Avoid repeated characters like 'aaa'.");
    if (!noSeq)     warnings.push('Avoid sequences like 123 or abc.');
    if (!noCommon)  warnings.push('Contains a common word — avoid easy guesses.');
    if (score >= 80) tips.push('Excellent! This password is very difficult to crack.');
    else if (score >= 60) tips.push('Good password — try making it longer for extra security.');

    fbList.innerHTML = [
      ...warnings.map(w => `<div class="msg warning">
        <svg class="msg-icon" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
        </svg>${w}</div>`),
      ...tips.map(t => `<div class="msg tip">
        <svg class="msg-icon" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
        </svg>${t}</div>`)
    ].join('');
  }

  function setCheck(id, pass) {
    const el = document.getElementById(id);
    el.className = 'check-item' + (pass ? ' pass' : '');
  }

  function reset() {
    lbl.textContent = '—'; lbl.style.color = '';
    fill.style.width = '0%'; fill.style.background = '';
    segs.forEach(s => s.style.background = '');
    entropy.innerHTML = '—<span class="stat-unit">bits</span>'; entropy.style.color = '';
    crack.textContent = '—'; crack.style.color = '';
    ['chk-len8','chk-len12','chk-lower','chk-upper','chk-digit','chk-symbol','chk-repeat','chk-common']
      .forEach(id => setCheck(id, false));
    fbList.innerHTML = '';
  }

  // Debounced input
  let timer;
  inp.addEventListener('input', () => {
    clearTimeout(timer);
    timer = setTimeout(() => analyze(inp.value), 80);
  });
</script>
</body>
</html>
