<!DOCTYPE html>
<html lang="ru" data-theme="rainbow">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>s3nd. | personal page</title>
<meta name="description" content="s3nd — personal page. Silence speaks louder.">

<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&family=Manrope:wght@400;500;700&display=swap" rel="stylesheet">

<style>
/* ================= ТЕМЫ ================= */
:root {
  --bg-1: #000;
  --bg-2: #0a1208;
  --bg-3: #0f1a0c;
  --bg-card: #0a1208;
  --text: #eaffea;
  --text-soft: #9ab89a;
  --text-dim: #6a8a6a;
  --accent: #7dff5a;
  --accent-soft: #3fa028;
  --accent-glow: #7dff5a44;
  --line: #ffffff14;
  --grad-1: #7dff5a14;
  --grad-2: #7dff5a08;
  --spark: #7dff5a;
  --spark2: #b6ff9e;
  --border-grad: conic-gradient(from var(--angle, 0deg), #7dff5a00, #b6ff9e, #7dff5a, #7dff5a00, #ffffffcc, #3fa028, #7dff5a00);
  --border-glow: conic-gradient(from var(--angle, 0deg), transparent, #7dff5a33, #3fa02866, transparent, #b6ff9e33, #7dff5a44, transparent);
}

html[data-theme="white"] {
  --bg-1: #000;
  --bg-2: #111;
  --bg-3: #1a1a1a;
  --bg-card: #101010;
  --text: #ffffff;
  --text-soft: #c0c0c0;
  --text-dim: #888;
  --accent: #ffffff;
  --accent-soft: #cccccc;
  --accent-glow: #ffffff33;
  --line: #ffffff22;
  --grad-1: #ffffff14;
  --grad-2: #ffffff0a;
  --spark: #ffffff;
  --spark2: #dddddd;
  --border-grad: conic-gradient(from var(--angle, 0deg), #ffffff00, #ffffffdd, #ffffff00, #ffffffcc, #ffffff00);
  --border-glow: conic-gradient(from var(--angle, 0deg), transparent, #ffffff33, transparent, #ffffff22, transparent);
}

html[data-theme="rainbow"] {
  --bg-1: #050505;
  --bg-2: #14081a;
  --bg-3: #0a1a14;
  --bg-card: #0a0a0f;
  --text: #ffffff;
  --text-soft: #f4e6ee;
  --text-dim: #c8a8b8;
  --accent: #ff4fd8;
  --accent-soft: #7a4fff;
  --accent-glow: #ff4fd855;
  --line: #ffffff22;
  --grad-1: #ff4fd81a;
  --grad-2: #4fffd41a;
  --spark: #ff4fd8;
  --spark2: #4fffd4;
  --border-grad: conic-gradient(from var(--angle, 0deg), #ff4fd8, #ffd84f, #4fff7a, #4fd4ff, #7a4fff, #ff4fd8);
  --border-glow: conic-gradient(from var(--angle, 0deg), #ff4fd855, #ffd84f55, #4fff7a55, #4fd4ff55, #7a4fff55, #ff4fd855);
  background: #7a0018;
}

/* 🌈 ФОН СВЕРХУ КРАСНЫЙ → СНИЗУ БЕЛЫЙ */
html[data-theme="rainbow"] body {
  background: linear-gradient(
    to bottom,
    #7a0018 0%,
    #b3102f 15%,
    #e04258 35%,
    #f08a97 55%,
    #fac8d0 75%,
    #ffffff 100%
  );
  background-attachment: scroll;
  transition: none;
}

html[data-theme="rainbow"] body::before {
  background: none;
  animation: none;
}

html[data-theme="rainbow"] body::after {
  background: none;
}

/* радужный заголовок в hero */
html[data-theme="rainbow"] .hero h1 {
  background: linear-gradient(90deg, #ff4fd8, #ffd84f, #4fff7a, #4fd4ff, #7a4fff, #ff4fd8);
  background-size: 300% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: rainbowText 6s linear infinite;
  text-shadow: none;
  filter: drop-shadow(0 4px 15px rgba(0,0,0,0.65)) drop-shadow(0 0 30px rgba(255,255,255,0.25));
}

@keyframes rainbowText { to { background-position: 300% 0; } }

* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }

@property --angle {
  syntax: '<angle>';
  initial-value: 0deg;
  inherits: false;
}

body {
  background: var(--bg-1);
  color: var(--text);
  font-family: 'Manrope', sans-serif;
  overflow-x: hidden;
  position: relative;
  transition: background .6s, color .6s;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -2;
  background:
    radial-gradient(ellipse at 20% 0%, var(--grad-1), transparent 55%),
    radial-gradient(ellipse at 80% 100%, var(--grad-2), transparent 60%),
    linear-gradient(160deg, var(--bg-1) 0%, var(--bg-2) 35%, var(--bg-3) 55%, var(--bg-2) 75%, var(--bg-1) 100%);
  transition: background .6s;
}

body::after {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background: radial-gradient(ellipse at 50% 40%, transparent 30%, #00000088 100%);
}

#progress {
  position: fixed; top: 0; left: 0;
  height: 2px; width: 0%;
  background: linear-gradient(90deg, var(--spark), var(--accent), var(--spark));
  z-index: 100;
  transition: width .1s linear, background .6s;
}

#petals, #sparks {
  position: fixed; inset: 0;
  pointer-events: none;
  z-index: 5;
}
#sparks { z-index: 6; }

/* ================= ШАПКА ================= */
header {
  position: fixed;
  top: 0; width: 100%;
  padding: 16px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--line);
  z-index: 50;
  background: color-mix(in srgb, var(--bg-1) 85%, transparent);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  transition: background .6s, border-color .6s;
}

html[data-theme="rainbow"] header {
  background: rgba(122, 0, 24, 0.7);
  border-bottom-color: rgba(255,255,255,0.15);
}

.nav { display: flex; gap: 26px; align-items: center; }

.nav a {
  text-decoration: none;
  color: var(--text-soft);
  font-size: 11px;
  letter-spacing: 2px;
  position: relative;
  transition: color .3s;
}

html[data-theme="rainbow"] .nav a {
  color: #ffe8ee;
  text-shadow: 0 1px 6px rgba(0,0,0,0.4);
}

.nav a::after {
  content: "";
  position: absolute;
  left: 0; bottom: -6px;
  width: 0; height: 1px;
  background: var(--accent);
  transition: width .3s;
}

.nav a:hover { color: var(--text); }
.nav a:hover::after { width: 100%; }

/* ================= ПЕРЕКЛЮЧАТЕЛЬ ТЕМ ================= */
.theme-switch { display: flex; gap: 8px; align-items: center; }

.theme-switch button {
  width: 26px; height: 26px;
  border-radius: 50%;
  border: 1px solid var(--line);
  cursor: pointer;
  transition: .3s;
  position: relative;
  background: transparent;
  padding: 0;
  display: grid;
  place-items: center;
}

.theme-switch button::before {
  content: "";
  width: 14px; height: 14px;
  border-radius: 50%;
  transition: .3s;
}

.theme-switch button[data-theme-btn="green"]::before { background: linear-gradient(135deg, #b6ff9e, #3fa028); }
.theme-switch button[data-theme-btn="white"]::before { background: linear-gradient(135deg, #fff, #888); }
.theme-switch button[data-theme-btn="rainbow"]::before {
  background: conic-gradient(from 0deg, #ff4fd8, #ffd84f, #4fff7a, #4fd4ff, #7a4fff, #ff4fd8);
}

.theme-switch button:hover { transform: scale(1.15); border-color: var(--accent); }
.theme-switch button.active { border-color: var(--accent); box-shadow: 0 0 12px var(--accent-glow); }

/* ================= HERO ================= */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 120px 20px 80px;
  overflow: hidden;
}

.hero h1 {
  font: 700 clamp(60px, 15vw, 110px) 'Caveat', cursive;
  color: var(--text);
  text-shadow: 0 0 40px var(--grad-1), 0 0 80px var(--accent-glow);
  animation: show 2s, breathe 4s ease-in-out infinite 2s;
  will-change: transform;
  transition: color .6s, text-shadow .6s;
}

.quote {
  font-size: 10px;
  letter-spacing: 5px;
  color: var(--text-soft);
  transition: color .6s;
}

html[data-theme="rainbow"] .quote,
html[data-theme="rainbow"] .scroll {
  color: #ffffff;
  text-shadow: 0 1px 8px rgba(0,0,0,0.5);
}

.redline {
  height: 1px; width: 65px;
  background: linear-gradient(90deg, transparent, var(--accent), transparent);
  margin: 20px auto;
  transition: background .6s;
}
.scroll {
  margin-top: 60px;
  color: var(--text-soft);
  font-size: 10px;
  letter-spacing: 3px;
  animation: bob 2s infinite;
  transition: color .6s;
}

/* ================= СЕКЦИИ ================= */
section {
  padding: 110px 8%;
  max-width: 950px;
  margin: auto;
  position: relative;
  scroll-margin-top: 90px;
}

.heading {
  font: 600 45px 'Caveat', cursive;
  color: var(--text);
  margin-bottom: 25px;
  transition: color .6s;
  text-shadow: 0 2px 10px rgba(0,0,0,0.65);
}
.heading span { color: var(--accent); transition: color .6s; }

html[data-theme="rainbow"] .heading {
  color: #ffffff;
}
html[data-theme="rainbow"] .heading span {
  color: #ffe066;
}

/* ================= КАРТОЧКИ ================= */
.card {
  position: relative;
  border: none;
  background: var(--bg-card);
  border-radius: 6px;
  padding: 30px;
  box-shadow: 0 15px 50px #000000aa;
  transition: box-shadow .4s, background .6s;
}

.card::before {
  content: "";
  position: absolute; inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: var(--border-grad);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
          mask-composite: exclude;
  animation: borderSpin 6s linear infinite;
  pointer-events: none;
  transition: background .6s;
}

.card::after {
  content: "";
  position: absolute; inset: -1px;
  border-radius: inherit;
  background: var(--border-glow);
  filter: blur(14px);
  opacity: .55;
  z-index: -1;
  animation: borderSpin 6s linear infinite;
  pointer-events: none;
  transition: background .6s;
}

.card:hover { box-shadow: 0 0 35px var(--accent-glow), 0 15px 50px #000; }

@keyframes borderSpin { to { --angle: 360deg; } }

@supports not (background: conic-gradient(from var(--angle), red, blue)) {
  .card { border: 1px solid var(--accent); }
}

.card p { color: var(--text-soft); line-height: 2; font-size: 14px; transition: color .6s; }

.details { margin-top: 22px; }
.details div {
  padding: 13px 0;
  border-bottom: 1px solid var(--line);
  font-size: 13px;
  color: var(--text-soft);
  transition: color .6s, border-color .6s;
}
.details b { color: var(--accent); font-weight: 500; transition: color .6s; }

.socials { display: flex; gap: 12px; margin-top: 25px; flex-wrap: wrap; }
.socials a {
  text-decoration: none;
  color: var(--text);
  font-size: 11px;
  letter-spacing: 1px;
  border: 1px solid var(--accent-soft);
  padding: 11px 17px;
  transition: .3s;
  border-radius: 3px;
  position: relative;
  overflow: hidden;
}
.socials a::before {
  content: "";
  position: absolute;
  top: 0; left: -100%;
  width: 100%; height: 100%;
  background: linear-gradient(90deg, transparent, #ffffff22, transparent);
  transition: left .6s;
}
.socials a:hover::before { left: 100%; }
.socials a:hover {
  background: var(--accent-soft);
  box-shadow: 0 0 15px var(--accent-glow);
  transform: translateY(-3px);
}
.socials a.primary { border-color: var(--spark); color: var(--text); }
.socials a.primary:hover { background: var(--spark); color: #000; box-shadow: 0 0 25px var(--accent-glow); }

/* ================= КОММЕНТАРИИ ================= */
.comment-form { display: flex; flex-direction: column; gap: 10px; margin-bottom: 25px; }
.comment-form input,
.comment-form textarea {
  background: #000;
  border: 1px solid var(--accent-soft);
  color: #ffffff;
  padding: 12px;
  font-family: 'Manrope', sans-serif;
  font-size: 13px;
  border-radius: 4px;
  outline: none;
  transition: .3s;
  resize: vertical;
}
.comment-form textarea { min-height: 80px; }
.comment-form input:focus,
.comment-form textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 12px var(--accent-glow);
}
.comment-form button {
  align-self: flex-start;
  background: transparent;
  border: 1px solid var(--accent-soft);
  color: #ffffff;
  padding: 11px 20px;
  font-size: 11px;
  letter-spacing: 2px;
  cursor: pointer;
  transition: .3s;
  border-radius: 3px;
}
.comment-form button:hover {
  background: var(--accent-soft);
  box-shadow: 0 0 15px var(--accent-glow);
  transform: translateY(-2px);
}

.comment-list { display: flex; flex-direction: column; gap: 12px; margin-top: 10px; }
.comment-item {
  border-left: 2px solid var(--accent);
  padding: 10px 14px;
  background: #000;
  border-radius: 0 4px 4px 0;
  animation: show .5s;
}
.comment-item .c-name { color: var(--accent); font-size: 12px; font-weight: 500; margin-bottom: 4px; }
.comment-item .c-text { color: #dddddd; font-size: 13px; line-height: 1.7; word-break: break-word; }
.comment-item .c-time { color: #777; font-size: 10px; letter-spacing: 1px; margin-top: 6px; }
.comment-empty { color: var(--text-dim); font-size: 12px; font-style: italic; }

/* ================= АТМОСФЕРА ================= */
.atmo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
  margin-top: 10px;
}
.atmo-block {
  position: relative;
  border: none;
  background: var(--bg-card);
  border-radius: 6px;
  padding: 34px 22px;
  min-height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  box-shadow: 0 15px 50px #000000aa;
  transition: transform .4s, box-shadow .4s, background .6s;
}
.atmo-block::before {
  content: "";
  position: absolute; inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: var(--border-grad);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
          mask-composite: exclude;
  animation: borderSpin 6s linear infinite;
  pointer-events: none;
}
.atmo-block:hover { transform: translateY(-4px); box-shadow: 0 0 35px var(--accent-glow), 0 15px 50px #000; }
.atmo-block .num {
  position: absolute; top: 18px; right: 22px;
  font: 700 46px 'Caveat', cursive;
  color: var(--accent); opacity: .55;
  transition: .4s; z-index: 1;
}
.atmo-block:hover .num { opacity: 1; }
.atmo-block h3 { font: 600 26px 'Caveat', cursive; color: var(--text); margin-bottom: 8px; position: relative; z-index: 1; }
.atmo-block p { font-size: 11px; letter-spacing: 2px; color: var(--text-dim); line-height: 1.8; position: relative; z-index: 1; }

/* ================= САКУРА ================= */
.sakura {
  height: 230px;
  position: relative;
  overflow: hidden;
  margin-top: 20px;
  will-change: transform;
  user-select: none;
  transition: filter .3s;
}
.sakura:hover { filter: drop-shadow(0 0 20px var(--accent-glow)); }
.sakura svg { width: 100%; height: 100%; position: absolute; bottom: 0; }

.sakura path { stroke: var(--text-dim); transition: stroke .6s; }
.sakura circle[fill="#aaa"] { fill: var(--text-soft); transition: fill .6s; }
.sakura circle[fill="#79182d"] { fill: var(--accent); transition: fill .6s; }

/* ================= FOOTER ================= */
footer {
  text-align: center;
  padding: 25px;
  border-top: 1px solid var(--line);
  color: var(--text-dim);
  font-size: 10px;
  letter-spacing: 3px;
  transition: color .6s, border-color .6s;
}

html[data-theme="rainbow"] footer {
  color: #333;
  border-top: 1px solid #00000022;
}

/* ================= АНИМАЦИИ ================= */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 1s cubic-bezier(.2,.7,.2,1), transform 1s cubic-bezier(.2,.7,.2,1);
  will-change: opacity, transform;
}
.reveal.visible { opacity: 1; transform: translateY(0); }

.delay-1 { transition-delay: .1s; }
.delay-2 { transition-delay: .25s; }
.delay-3 { transition-delay: .4s; }

@keyframes show { from { opacity: 0; transform: translateY(25px); } to { opacity: 1; transform: translateY(0); } }
@keyframes bob { 50% { transform: translateY(8px); } }
@keyframes breathe {
  0%, 100% { text-shadow: 0 0 40px var(--grad-1), 0 0 80px var(--accent-glow); }
  50% { text-shadow: 0 0 60px var(--grad-1), 0 0 120px var(--accent-glow); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .001ms !important;
    transition-duration: .001ms !important;
  }
  .reveal { opacity: 1; transform: none; }
}

@media (max-width: 700px) {
  .nav { gap: 14px; }
  .nav a { font-size: 9px; letter-spacing: 1px; }
  .theme-switch button { width: 22px; height: 22px; }
  .theme-switch button::before { width: 11px; height: 11px; }
}
@media(max-width:500px) {
  section { padding: 90px 7%; }
  .card { padding: 22px; }
  .heading { font-size: 38px; }
}
</style>
</head>

<body>

<div id="progress"></div>
<canvas id="petals"></canvas>
<canvas id="sparks"></canvas>

<header>
  <nav class="nav">
    <a href="#about">ОБО МНЕ</a>
    <a href="#comments">КОММЕНТАРИИ</a>
    <a href="#atmosphere">АТМОСФЕРА</a>
  </nav>
  <div class="theme-switch">
    <button data-theme-btn="green" title="зелёно-салатовая"></button>
    <button data-theme-btn="white" title="белая"></button>
    <button data-theme-btn="rainbow" class="active" title="радужная"></button>
  </div>
</header>

<main class="hero">
  <h1 id="heroTitle">s3nd</h1>
  <div class="redline"></div>
  <div class="quote">SILENCE SPEAKS LOUDER.</div>
  <div class="scroll">SCROLL DOWN ↓</div>
</main>

<section id="about">
  <h2 class="heading reveal">Обо <span>мне.</span></h2>
  <div class="card reveal delay-1">
    <p>Привет. Это моя маленькая страница в интернете.</p>
    <div class="details">
      <div><b>NAME</b> — s3nd</div>
      <div><b>AGE</b> — 15</div>
      <div><b>LOCATION</b> — Нижегородская область</div>
      <div><b>MOOD</b> — somewhere in silence</div>
    </div>
    <div class="socials">
      <a href="https://t.me/Mesdelete" target="_blank" rel="noopener" class="primary">НАПИСАТЬ МНЕ ↗</a>
      <a href="https://www.tiktok.com/@s3nd_off" target="_blank" rel="noopener">TIKTOK ↗</a>
    </div>
  </div>
</section>

<section id="comments">
  <h2 class="heading reveal">Коммен<span>тарии.</span></h2>
  <div class="card reveal delay-1">
    <form id="commentForm" class="comment-form">
      <input type="text" id="commentName" placeholder="твоё имя" maxlength="30" required>
      <textarea id="commentText" placeholder="твой комментарий..." maxlength="300" required></textarea>
      <button type="submit">ОТПРАВИТЬ ↗</button>
    </form>
    <div id="commentList" class="comment-list"></div>
  </div>
</section>

<section id="atmosphere">
  <h2 class="heading reveal">Атмо<span>сфера.</span></h2>
  <div class="atmo-grid">
    <div class="atmo-block reveal delay-1">
      <span class="num">01</span>
      <h3>Тишина</h3>
      <p>там, где слова заканчиваются</p>
    </div>
    <div class="atmo-block reveal delay-2">
      <span class="num">02</span>
      <h3>Ночь</h3>
      <p>лучшее время для мыслей</p>
    </div>
    <div class="atmo-block reveal delay-3">
      <span class="num">03</span>
      <h3>Пустота</h3>
      <p>не страшно, а спокойно</p>
    </div>
  </div>
</section>

<div class="sakura" id="sakura">
<svg viewBox="0 0 650 230" preserveAspectRatio="xMidYMax meet">
  <g fill="none" stroke="#888" stroke-width="5" stroke-linecap="round">
    <path d="M325 235 Q300 170 325 110 Q280 75 205 35"/>
    <path d="M325 120 Q390 75 445 25"/>
    <path d="M315 155 Q240 130 155 85"/>
    <path d="M340 155 Q415 120 500 75"/>
    <path d="M325 110 L325 10"/>
  </g>
  <g fill="#aaa">
    <circle cx="205" cy="35" r="13"/><circle cx="180" cy="25" r="12"/>
    <circle cx="230" cy="15" r="14"/><circle cx="445" cy="25" r="14"/>
    <circle cx="420" cy="15" r="12"/><circle cx="470" cy="10" r="14"/>
    <circle cx="155" cy="85" r="13"/><circle cx="130" cy="70" r="12"/>
    <circle cx="180" cy="105" r="13"/><circle cx="500" cy="75" r="14"/>
    <circle cx="525" cy="55" r="12"/><circle cx="475" cy="100" r="13"/>
    <circle cx="325" cy="10" r="14"/><circle cx="300" cy="25" r="12"/>
    <circle cx="350" cy="25" r="12"/>
  </g>
  <g fill="#79182d">
    <circle cx="205" cy="35" r="5"/><circle cx="445" cy="25" r="5"/>
    <circle cx="155" cy="85" r="5"/><circle cx="500" cy="75" r="5"/>
    <circle cx="325" cy="10" r="5"/>
  </g>
</svg>
</div>

<footer>
  s3nd © <span id="year"></span> — MADE IN SILENCE
</footer>

<script>
document.getElementById('year').textContent = new Date().getFullYear();

/* ================= ТЕМА ================= */
const themeButtons = document.querySelectorAll('[data-theme-btn]');
const savedTheme = localStorage.getItem('s3nd_theme') || 'rainbow';
document.documentElement.setAttribute('data-theme', savedTheme);
themeButtons.forEach(b => {
  if (b.dataset.themeBtn === savedTheme) b.classList.add('active');
});

themeButtons.forEach(btn => {
  btn.addEventListener('click', () => {
    const theme = btn.dataset.themeBtn;
    document.documentElement.setAttribute('data-theme', theme);
    localStorage.setItem('s3nd_theme', theme);
    themeButtons.forEach(b => b.classList.toggle('active', b === btn));
  });
});

/* ================= КАНВАС ================= */
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

const petalsCanvas = document.getElementById('petals');
const pctx = petalsCanvas.getContext('2d');
let petals = [];

const sparksCanvas = document.getElementById('sparks');
const sctx = sparksCanvas.getContext('2d');
let sparks = [];

function getThemeColors() {
  const style = getComputedStyle(document.documentElement);
  return {
    accent: style.getPropertyValue('--accent').trim() || '#ff4fd8',
    spark: style.getPropertyValue('--spark').trim() || '#ff4fd8',
    spark2: style.getPropertyValue('--spark2').trim() || '#4fffd4'
  };
}
let themeColors = getThemeColors();

const themeObserver = new MutationObserver(() => { themeColors = getThemeColors(); });
themeObserver.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });

function resize() {
  petalsCanvas.width = window.innerWidth;
  petalsCanvas.height = window.innerHeight;
  sparksCanvas.width = window.innerWidth;
  sparksCanvas.height = window.innerHeight;

  petals = Array.from({length: 30}, () => ({
    x: Math.random() * petalsCanvas.width,
    y: Math.random() * petalsCanvas.height,
    size: Math.random() * 4 + 2,
    speed: Math.random() * .8 + .4,
    angle: Math.random() * 6,
    sway: Math.random() * 1.5,
    hue: Math.random() > .5 ? 1 : 2
  }));

  sparks = Array.from({length: 40}, () => ({
    x: Math.random() * sparksCanvas.width,
    y: Math.random() * sparksCanvas.height,
    r: Math.random() * 1.8 + .5,
    vx: (Math.random() - .5) * .3,
    vy: (Math.random() - .5) * .3,
    phase: Math.random() * Math.PI * 2,
    amp: Math.random() * 1.5 + .5
  }));
}

function animatePetals() {
  pctx.clearRect(0, 0, petalsCanvas.width, petalsCanvas.height);
  for (const p of petals) {
    p.y += p.speed;
    p.x += Math.sin(p.angle) * p.sway;
    p.angle += .015;
    if (p.y > petalsCanvas.height + 10) {
      p.y = -10;
      p.x = Math.random() * petalsCanvas.width;
    }
    pctx.save();
    pctx.translate(p.x, p.y);
    pctx.rotate(p.angle);
    pctx.fillStyle = p.hue === 1 ? themeColors.spark : themeColors.accent;
    pctx.globalAlpha = .7;
    pctx.beginPath();
    pctx.ellipse(0, 0, p.size, p.size * .6, 0, 0, Math.PI * 2);
    pctx.fill();
    pctx.restore();
  }
  requestAnimationFrame(animatePetals);
}

function animateSparks() {
  sctx.clearRect(0, 0, sparksCanvas.width, sparksCanvas.height);
  const t = performance.now() * .001;

  for (const s of sparks) {
    s.x += s.vx + Math.sin(t + s.phase) * s.amp * .3;
    s.y += s.vy + Math.cos(t + s.phase) * s.amp * .3;

    if (s.x < -10) s.x = sparksCanvas.width + 10;
    if (s.x > sparksCanvas.width + 10) s.x = -10;
    if (s.y < -10) s.y = sparksCanvas.height + 10;
    if (s.y > sparksCanvas.height + 10) s.y = -10;

    const pulse = (Math.sin(t * 2 + s.phase) + 1) * .5;
    const alpha = .2 + pulse * .7;
    const radius = s.r * (1 + pulse * .6);

    const grd = sctx.createRadialGradient(s.x, s.y, 0, s.x, s.y, radius * 4);
    grd.addColorStop(0, themeColors.spark);
    grd.addColorStop(.4, themeColors.spark2);
    grd.addColorStop(1, 'transparent');

    sctx.save();
    sctx.globalAlpha = alpha;
    sctx.fillStyle = grd;
    sctx.beginPath();
    sctx.arc(s.x, s.y, radius * 4, 0, Math.PI * 2);
    sctx.fill();

    sctx.globalAlpha = alpha * 1.2;
    sctx.fillStyle = themeColors.spark;
    sctx.beginPath();
    sctx.arc(s.x, s.y, radius, 0, Math.PI * 2);
    sctx.fill();
    sctx.restore();
  }
  requestAnimationFrame(animateSparks);
}

window.addEventListener('resize', resize);
resize();
if (!reduceMotion) {
  animatePetals();
  animateSparks();
}

/* ================= ПРОГРЕСС ================= */
const progress = document.getElementById('progress');
window.addEventListener('scroll', () => {
  const h = document.documentElement;
  const scrolled = h.scrollTop / (h.scrollHeight - h.clientHeight) * 100;
  progress.style.width = scrolled + '%';
}, { passive: true });

/* ================= ПОЯВЛЕНИЕ ================= */
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.15, rootMargin: '0px 0px -60px 0px' });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

/* ================= КОММЕНТАРИИ ================= */
const form = document.getElementById('commentForm');
const list = document.getElementById('commentList');
const KEY = 's3nd_comments';

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}

function loadComments() {
  let data = [];
  try { data = JSON.parse(localStorage.getItem(KEY) || '[]'); } catch (e) { data = []; }

  if (!data.length) {
    list.innerHTML = '<div class="comment-empty">пока тихо...</div>';
    return;
  }

  list.innerHTML = data.slice().reverse().map(c => `
    <div class="comment-item">
      <div class="c-name">${escapeHtml(c.name)}</div>
      <div class="c-text">${escapeHtml(c.text)}</div>
      <div class="c-time">${escapeHtml(c.time || '')}</div>
    </div>
  `).join('');
}

form.addEventListener('submit', (e) => {
  e.preventDefault();
  const name = document.getElementById('commentName').value.trim();
  const text = document.getElementById('commentText').value.trim();
  if (!name || !text) return;

  let data = [];
  try { data = JSON.parse(localStorage.getItem(KEY) || '[]'); } catch (e) { data = []; }

  data.push({
    name: name.slice(0, 30),
    text: text.slice(0, 300),
    time: new Date().toLocaleString('ru-RU')
  });
  localStorage.setItem(KEY, JSON.stringify(data));
  form.reset();
  loadComments();
});

loadComments();

/* ================= ПАРАЛЛАКС ================= */
const heroTitle = document.getElementById('heroTitle');
const sakuraEl = document.getElementById('sakura');
let ticking = false;

window.addEventListener('scroll', () => {
  if (!ticking && !reduceMotion) {
    requestAnimationFrame(() => {
      const y = window.scrollY;
      heroTitle.style.transform = `translateY(${y * 0.25}px)`;
      sakuraEl.style.transform = `translateY(${y * -0.05}px)`;
      ticking = false;
    });
    ticking = true;
  }
}, { passive: true });
</script>

</body>
</html>
