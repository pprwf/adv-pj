<script>
  import { onMount } from 'svelte';

  let mounted = false;
  let canvas;

  // Reduced: 80 stars (was 200), no twinkle, batch fillStyle
  function initStars(w, h) {
    return Array.from({ length: 80 }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      r: Math.random() * 1.2 + 0.3,
      speed: Math.random() * 0.25 + 0.05,
      alpha: Math.random() * 0.6 + 0.2,
    }));
  }

  onMount(() => {
    mounted = true;

    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    let w = canvas.width = window.innerWidth;
    let h = canvas.height = window.innerHeight;
    let stars = initStars(w, h);
    let animFrame;
    // Throttle canvas to 30fps to save CPU
    let lastDraw = 0;

    const resize = () => {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
      stars = initStars(w, h);
    };
    window.addEventListener('resize', resize, { passive: true });

    const loop = (ts) => {
      animFrame = requestAnimationFrame(loop);
      if (ts - lastDraw < 33) return; // ~30fps cap
      lastDraw = ts;
      ctx.clearRect(0, 0, w, h);
      // Batch all stars with same style
      ctx.fillStyle = 'rgba(255,255,255,0.55)';
      ctx.beginPath();
      stars.forEach(s => {
        s.y += s.speed * 0.12;
        if (s.y > h) { s.y = 0; s.x = Math.random() * w; }
        ctx.moveTo(s.x + s.r, s.y);
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      });
      ctx.fill();
    };
    animFrame = requestAnimationFrame(loop);

    return () => {
      window.removeEventListener('resize', resize);
      cancelAnimationFrame(animFrame);
    };
  });

  // Mouse parallax — throttled via CSS transition instead of JS
  let mouseX = 0, mouseY = 0;
  let mouseRaf = null;
  function onMouseMove(e) {
    if (mouseRaf) return; // throttle to rAF
    mouseRaf = requestAnimationFrame(() => {
      mouseX = (e.clientX / window.innerWidth  - 0.5) * 20;
      mouseY = (e.clientY / window.innerHeight - 0.5) * 20;
      mouseRaf = null;
    });
  }
</script>

<svelte:head>
  <title>Portfolio — Peerawich & Mathas</title>
</svelte:head>

<svelte:window on:mousemove={onMouseMove} />

<main class="landing" aria-label="Portfolio landing page">
  <canvas bind:this={canvas} class="stars-canvas" aria-hidden="true"></canvas>

  <!-- Orbs: removed orb--3 and orb--4 to cut GPU load -->
  <div class="orbs" aria-hidden="true" style="--mx:{mouseX}px; --my:{mouseY}px">
    <div class="orb orb--1"></div>
    <div class="orb orb--2"></div>
  </div>

  <header class="site-header" role="banner">
    <div class="site-header__logo">
      <span class="logo-bracket">[</span>
      <span class="logo-text">PORT</span>
      <span class="logo-bracket">]</span>
    </div>
    <nav class="site-header__nav" aria-label="Main navigation">
      <a href="#portals" class="nav-link">Explore</a>
      <a href="frank"    class="nav-link nav-link--frank">Frank</a>
      <a href="armin"    class="nav-link nav-link--armin">Armin</a>
    </nav>
  </header>

  <section class="hero" id="hero" aria-labelledby="hero-title">
    <div class="hero__eyebrow" class:visible={mounted}>
      <span class="eyebrow-dot"></span>
      <span>Programmer Portfolio — 2025</span>
    </div>
    <h1 class="hero__title" id="hero-title" class:visible={mounted}>
      <span class="hero__word hero__word--1">Two</span>
      <span class="hero__word hero__word--2">Developers</span>
      <span class="hero__word hero__word--3">One</span>
      <span class="hero__word hero__word--4">Cosmos</span>
    </h1>
    <p class="hero__sub" class:visible={mounted}>
      Choose your portal. Enter a world built in code.
    </p>
    <a href="#portals" class="hero__cta" aria-label="Scroll to portfolio selection">
      <span>Enter</span>
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
        <path d="M8 2v12M2 8l6 6 6-6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      </svg>
    </a>
  </section>

  <section class="portals" id="portals" aria-labelledby="portals-title">
    <h2 class="sr-only" id="portals-title">Choose a Portfolio</h2>
    <div class="portals__grid">

      <a href="frank" class="portal portal--frank" aria-label="View Frank's portfolio">
        <div class="portal__bg" aria-hidden="true">
          <div class="portal__grid-lines"></div>
          <div class="portal__glow"></div>
        </div>
        <div class="portal__content">
          <div class="portal__tag">01 / BACKEND</div>
          <div class="portal__avatar portal__avatar--frank" role="img" aria-label="Frank's avatar">
            <span class="avatar-initials">PW</span>
            <div class="avatar-ring"></div>
          </div>
          <h2 class="portal__name">
            <span class="portal__name--en">Frank</span>
            <span class="portal__name--th">พีรวิชญ์</span>
          </h2>
          <p class="portal__full-name">Peerawich Pichayathadapong</p>
          <p class="portal__role">Backend Developer &amp; Systems Architect</p>
          <div class="portal__langs" aria-label="Programming languages">
            <span class="lang-chip lang-chip--py">Python</span>
            <span class="lang-chip lang-chip--java">Java</span>
            <span class="lang-chip lang-chip--js">JS</span>
          </div>
          <div class="portal__cta">
            <span>View Portfolio</span>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4 10h12M10 4l6 6-6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
          </div>
        </div>
        <div class="portal__corner portal__corner--tl" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--tr" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--bl" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--br" aria-hidden="true"></div>
      </a>

      <a href="armin" class="portal portal--armin" aria-label="View Armin's portfolio">
        <div class="portal__bg" aria-hidden="true">
          <div class="portal__warm-texture"></div>
          <div class="portal__glow portal__glow--warm"></div>
        </div>
        <div class="portal__content">
          <div class="portal__tag">02 / FRONTEND</div>
          <div class="portal__avatar portal__avatar--armin" role="img" aria-label="Armin's avatar">
            <span class="avatar-initials">MT</span>
            <div class="avatar-ring avatar-ring--warm"></div>
          </div>
          <h2 class="portal__name">
            <span class="portal__name--en">Armin</span>
            <span class="portal__name--th">เมธัส</span>
          </h2>
          <p class="portal__full-name">Mathas Phumphuang</p>
          <p class="portal__role">Frontend Developer &amp; UI/UX Designer</p>
          <div class="portal__langs" aria-label="Programming languages">
            <span class="lang-chip lang-chip--html">HTML</span>
            <span class="lang-chip lang-chip--css">CSS</span>
            <span class="lang-chip lang-chip--js lang-chip--warm">JS</span>
          </div>
          <div class="portal__cta">
            <span>View Portfolio</span>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4 10h12M10 4l6 6-6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
          </div>
        </div>
        <div class="portal__corner portal__corner--tl portal__corner--warm" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--tr portal__corner--warm" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--bl portal__corner--warm" aria-hidden="true"></div>
        <div class="portal__corner portal__corner--br portal__corner--warm" aria-hidden="true"></div>
      </a>

    </div>
  </section>

  <footer class="landing-footer" role="contentinfo">
    <p>Built with <span aria-label="love">♥</span> using Svelte · 2025</p>
  </footer>
</main>

<style>
  .landing {
    min-height: 100vh;
    background: #050810;
    color: #e8eaf0;
    font-family: 'Syne', sans-serif;
    position: relative;
    overflow: hidden;
  }

  .stars-canvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 0;
    /* GPU layer so canvas doesn't trigger layout */
    will-change: transform;
  }

  /* ── ORBS: only 2, reduced blur, CSS-only animation ── */
  .orbs {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 1;
  }
  .orb {
    position: absolute;
    border-radius: 50%;
    /* lower blur = much cheaper GPU */
    filter: blur(60px);
    opacity: 0.18;
    will-change: transform;
    /* transition handles mouse parallax smoothly without JS loop */
    transition: transform 1.2s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }
  .orb--1 {
    width: 500px; height: 500px;
    background: radial-gradient(circle, #3b5bdb 0%, transparent 70%);
    top: -150px; left: -80px;
    transform: translate(var(--mx), var(--my));
    animation: orb-float-1 20s ease-in-out infinite;
  }
  .orb--2 {
    width: 400px; height: 400px;
    background: radial-gradient(circle, #7048e8 0%, transparent 70%);
    bottom: -80px; right: -80px;
    transform: translate(calc(var(--mx) * -0.5), calc(var(--my) * -0.5));
    animation: orb-float-2 26s ease-in-out infinite;
  }
  @keyframes orb-float-1 {
    0%,100% { margin-top: 0; }
    50%      { margin-top: 40px; }
  }
  @keyframes orb-float-2 {
    0%,100% { margin-bottom: 0; }
    50%      { margin-bottom: 30px; }
  }

  /* ── HEADER ── */
  .site-header {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.5rem 2.5rem;
    background: linear-gradient(to bottom, rgba(5,8,16,0.9) 0%, transparent 100%);
  }
  .site-header__logo {
    font-family: 'Space Mono', monospace;
    font-size: 0.9rem;
    letter-spacing: 0.1em;
  }
  .logo-bracket { color: #4dabf7; }
  .logo-text    { margin: 0 0.25em; }

  .site-header__nav { display: flex; gap: 2rem; align-items: center; }
  .nav-link {
    font-family: 'Space Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(232,234,240,0.6);
    text-decoration: none;
    transition: color 0.3s;
    position: relative;
  }
  .nav-link::after {
    content: '';
    position: absolute;
    bottom: -3px; left: 0; right: 0;
    height: 1px;
    background: currentColor;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }
  .nav-link:hover             { color: #e8eaf0; }
  .nav-link:hover::after      { transform: scaleX(1); }
  .nav-link--frank:hover      { color: #00ff88; }
  .nav-link--armin:hover      { color: #c9a336; }

  /* ── HERO ── */
  .hero {
    position: relative;
    z-index: 10;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 6rem 2rem 4rem;
  }

  .hero__eyebrow {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(232,234,240,0.5);
    margin-bottom: 2rem;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.8s ease 0.2s, transform 0.8s ease 0.2s;
  }
  .hero__eyebrow.visible { opacity: 1; transform: translateY(0); }

  .eyebrow-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: #4dabf7;
    animation: dot-pulse 2s ease-in-out infinite;
  }
  @keyframes dot-pulse {
    0%,100% { opacity: 1; transform: scale(1); }
    50%      { opacity: 0.4; transform: scale(0.7); }
  }

  .hero__title {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(3.5rem, 12vw, 9rem);
    line-height: 0.95;
    letter-spacing: -0.02em;
    margin-bottom: 2rem;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.15em;
  }
  .hero__word {
    display: inline-block;
    opacity: 0;
    transform: translateY(50px);
    transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1);
  }
  .hero__title.visible .hero__word--1 { opacity:1; transform:none; transition-delay:0.3s; }
  .hero__title.visible .hero__word--2 {
    opacity:1; transform:none; transition-delay:0.45s;
    background: linear-gradient(135deg,#4dabf7,#7048e8);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  }
  .hero__title.visible .hero__word--3 { opacity:1; transform:none; transition-delay:0.6s; }
  .hero__title.visible .hero__word--4 {
    opacity:1; transform:none; transition-delay:0.75s;
    background: linear-gradient(135deg,#e64980,#c92a2a);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  }

  .hero__sub {
    font-family: 'Karla', sans-serif;
    font-size: clamp(1rem, 2vw, 1.2rem);
    color: rgba(232,234,240,0.5);
    margin-bottom: 3rem;
    opacity: 0;
    transform: translateY(15px);
    transition: opacity 0.8s ease 0.9s, transform 0.8s ease 0.9s;
  }
  .hero__sub.visible { opacity:1; transform:translateY(0); }

  .hero__cta {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.8rem 2rem;
    border: 1px solid rgba(77,171,247,0.4);
    border-radius: 999px;
    color: rgba(232,234,240,0.7);
    text-decoration: none;
    font-family: 'Space Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: border-color 0.3s, color 0.3s, background 0.3s, transform 0.3s;
    opacity: 0;
    animation: fade-up 0.8s ease 1.1s forwards;
  }
  .hero__cta:hover {
    border-color: #4dabf7;
    color: #4dabf7;
    background: rgba(77,171,247,0.08);
    transform: translateY(-2px);
  }
  @keyframes fade-up {
    from { opacity:0; transform:translateY(15px); }
    to   { opacity:1; transform:translateY(0); }
  }

  /* ── PORTALS ── */
  .portals {
    position: relative;
    z-index: 10;
    padding: 4rem 2rem 6rem;
  }
  .portals__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 2rem;
    max-width: 1000px;
    margin: 0 auto;
  }

  .portal {
    position: relative;
    display: block;
    border-radius: 16px;
    overflow: hidden;
    text-decoration: none;
    color: inherit;
    min-height: 500px;
    /* Use transform only (cheap) */
    transition: transform 0.4s cubic-bezier(0.16,1,0.3,1);
    border: 1px solid rgba(255,255,255,0.06);
    /* Promote to own layer */
    will-change: transform;
  }
  .portal:hover       { transform: translateY(-6px) scale(1.01); }
  .portal:focus-visible { outline: 2px solid #4dabf7; outline-offset: 4px; }

  .portal--frank { background: #070d14; }
  .portal--frank .portal__bg  { position:absolute; inset:0; }
  .portal--frank .portal__grid-lines {
    position:absolute; inset:0;
    background-image:
      linear-gradient(rgba(0,255,136,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,255,136,0.04) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  .portal--frank .portal__glow {
    position:absolute; inset:-50%;
    background: radial-gradient(circle at 50% 0%, rgba(0,255,136,0.1) 0%, transparent 55%);
    transition: background 0.4s;
  }
  .portal--frank:hover .portal__glow {
    background: radial-gradient(circle at 50% 0%, rgba(0,255,136,0.18) 0%, transparent 55%);
  }

  .portal--armin { background: #0e0a05; }
  .portal--armin .portal__bg { position:absolute; inset:0; }
  .portal--armin .portal__warm-texture {
    position:absolute; inset:0;
    background-image: repeating-linear-gradient(
      45deg, transparent, transparent 20px,
      rgba(201,163,54,0.03) 20px, rgba(201,163,54,0.03) 21px
    );
  }
  .portal--armin .portal__glow--warm {
    position:absolute; inset:-50%;
    background: radial-gradient(circle at 50% 0%, rgba(201,163,54,0.1) 0%, transparent 55%);
    transition: background 0.4s;
  }
  .portal--armin:hover .portal__glow--warm {
    background: radial-gradient(circle at 50% 0%, rgba(201,163,54,0.2) 0%, transparent 55%);
  }

  .portal__content {
    position: relative;
    z-index: 2;
    padding: 2.5rem;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.75rem;
    height: 100%;
  }
  .portal__tag {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(232,234,240,0.35);
    margin-bottom: 0.5rem;
  }

  .portal__avatar {
    position: relative;
    width: 80px; height: 80px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 0.5rem;
  }
  .portal__avatar--frank { background: linear-gradient(135deg,#003320,#00ff88 300%); }
  .portal__avatar--armin { background: linear-gradient(135deg,#3a2500,#c9a336 300%); }
  .avatar-initials {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1.4rem;
    color: #fff;
    position: relative;
    z-index: 2;
  }
  /* One ring only per avatar */
  .avatar-ring {
    position:absolute; inset:-6px;
    border-radius:50%;
    border: 1px solid rgba(0,255,136,0.35);
    animation: ring-rotate 10s linear infinite;
  }
  .avatar-ring--warm { border-color: rgba(201,163,54,0.35); }
  @keyframes ring-rotate { to { transform:rotate(360deg); } }

  .portal__name {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    line-height: 1;
    display: flex;
    flex-direction: column;
    gap: 0.1em;
  }
  .portal__name--en { font-size: 3rem; }
  .portal--frank .portal__name--en {
    background: linear-gradient(135deg,#00ff88,#4dabf7);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  }
  .portal--armin .portal__name--en {
    background: linear-gradient(135deg,#c9a336,#e8895a);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  }
  .portal__name--th {
    font-size: 1.1rem;
    font-weight: 600;
    color: rgba(232,234,240,0.45);
    -webkit-text-fill-color: rgba(232,234,240,0.45);
  }
  .portal__full-name {
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    color: rgba(232,234,240,0.4);
  }
  .portal__role {
    font-family: 'Karla', sans-serif;
    font-size: 0.9rem;
    color: rgba(232,234,240,0.6);
    max-width: 220px;
  }
  .portal__langs { display:flex; flex-wrap:wrap; gap:0.4rem; margin-top:0.5rem; }
  .lang-chip {
    font-family: 'Space Mono', monospace;
    font-size: 0.62rem;
    letter-spacing: 0.1em;
    padding: 0.3em 0.7em;
    border-radius: 999px;
    border: 1px solid;
  }
  .lang-chip--py   { color:#4dabf7; border-color:rgba(77,171,247,0.3);  background:rgba(77,171,247,0.07); }
  .lang-chip--java { color:#ff8787; border-color:rgba(255,135,135,0.3); background:rgba(255,135,135,0.07); }
  .lang-chip--js   { color:#ffd43b; border-color:rgba(255,212,59,0.3);  background:rgba(255,212,59,0.07); }
  .lang-chip--html { color:#ff8c42; border-color:rgba(255,140,66,0.3);  background:rgba(255,140,66,0.07); }
  .lang-chip--css  { color:#74c0fc; border-color:rgba(116,192,252,0.3); background:rgba(116,192,252,0.07); }
  .lang-chip--warm { color:#f5c842; border-color:rgba(245,200,66,0.3);  background:rgba(245,200,66,0.07); }

  .portal__cta {
    margin-top: auto;
    padding-top: 1rem;
    display: flex;
    align-items: center;
    gap: 0.6rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: gap 0.3s;
  }
  .portal--frank .portal__cta { color: rgba(0,255,136,0.7); }
  .portal--armin .portal__cta { color: rgba(201,163,54,0.8); }
  .portal:hover .portal__cta  { gap: 1rem; }

  .portal__corner {
    position:absolute;
    width:16px; height:16px;
    border-color:rgba(0,255,136,0.4);
    border-style:solid;
    transition: width 0.4s, height 0.4s;
  }
  .portal__corner--warm  { border-color:rgba(201,163,54,0.4); }
  .portal__corner--tl { top:12px;    left:12px;  border-width:1px 0 0 1px; }
  .portal__corner--tr { top:12px;    right:12px; border-width:1px 1px 0 0; }
  .portal__corner--bl { bottom:12px; left:12px;  border-width:0 0 1px 1px; }
  .portal__corner--br { bottom:12px; right:12px; border-width:0 1px 1px 0; }
  .portal:hover .portal__corner { width:22px; height:22px; }

  .landing-footer {
    position:relative; z-index:10;
    text-align:center; padding:2rem;
    font-family:'Space Mono',monospace;
    font-size:0.7rem;
    color:rgba(232,234,240,0.25);
  }

  /* ── RESPONSIVE ── */
  @media (max-width:768px) {
    .site-header { padding:1rem 1.25rem; }
    .site-header__nav { gap:1rem; }
    .portals { padding:2rem 1.25rem 4rem; }
    .portals__grid { grid-template-columns:1fr; }
    .portal { min-height:400px; }
  }
  @media (max-width:480px) {
    .portal__content { padding:1.75rem; }
    .portal__name--en { font-size:2.5rem; }
  }

  /* accessibility */
  .sr-only {
    position:absolute; width:1px; height:1px; padding:0;
    margin:-1px; overflow:hidden; clip:rect(0,0,0,0);
    white-space:nowrap; border:0;
  }
  :global(::-webkit-scrollbar)       { width:6px; }
  :global(::-webkit-scrollbar-track) { background:transparent; }
  :global(::-webkit-scrollbar-thumb) { background:rgba(77,171,247,0.3); border-radius:999px; }
</style>
