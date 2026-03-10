<script>
  import { onMount } from 'svelte';

  // ── TYPING ANIMATION ──
  let typedText = '';
  const lines = [
    'peerawich@dev:~$ ./start_server.sh',
    'peerawich@dev:~$ docker ps',
    'peerawich@dev:~$ git push origin main',
  ];
  let lineIdx = 0;

  onMount(() => {
    let charIdx = 0;
    let deleting = false;
    let pauseFrames = 0;

    const tick = () => {
      const line = lines[lineIdx];
      if (pauseFrames > 0) { pauseFrames--; setTimeout(tick, 60); return; }

      if (!deleting) {
        typedText = line.slice(0, ++charIdx);
        if (charIdx === line.length) { deleting = true; pauseFrames = 40; }
        setTimeout(tick, 55 + Math.random() * 35);
      } else {
        typedText = line.slice(0, --charIdx);
        if (charIdx === 0) {
          deleting = false;
          lineIdx = (lineIdx + 1) % lines.length;
          pauseFrames = 12;
        }
        setTimeout(tick, 28);
      }
    };
    setTimeout(tick, 1000);
  });

  // ── SKILL BARS via IntersectionObserver ──
  let skillsEl;
  let skillsVisible = false;
  onMount(() => {
    const obs = new IntersectionObserver(([e]) => {
      if (e.isIntersecting) { skillsVisible = true; obs.disconnect(); }
    }, { threshold: 0.2 });
    if (skillsEl) obs.observe(skillsEl);
    return () => obs.disconnect();
  });

  // ── PARALLAX (scroll event, no custom scroll interception) ──
  let heroBg, heroContent;
  function onScroll() {
    const y = window.scrollY;
    if (heroBg)      heroBg.style.transform      = `translateY(${y * 0.38}px)`;
    if (heroContent) heroContent.style.transform = `translateY(${y * 0.1}px)`;
  }

  // ── GLITCH on hover ──
  let glitching = false;
  function triggerGlitch() {
    glitching = true;
    setTimeout(() => (glitching = false), 600);
  }

  const skills = [
    { name: 'Python',      pct: 90, color: '#4dabf7', icon: '🐍' },
    { name: 'Java',        pct: 82, color: '#ff8787', icon: '☕' },
    { name: 'JavaScript',  pct: 72, color: '#ffd43b', icon: '⚡' },
    { name: 'HTML & CSS',  pct: 65, color: '#74c0fc', icon: '🎨' },
    { name: 'Docker',      pct: 80, color: '#00d4ff', icon: '🐳' },
    { name: 'PostgreSQL',  pct: 75, color: '#51cf66', icon: '🗄️' },
    { name: 'Redis',       pct: 70, color: '#ff6b6b', icon: '⚡' },
    { name: 'FastAPI',     pct: 85, color: '#009485', icon: '🚀' },
  ];

  const projects = [
    {
      id: '001', name: 'NeuralLink API',
      stack: ['FastAPI', 'Python', 'PostgreSQL', 'Redis'],
      desc: 'High-throughput ML inference REST API. Handles 12k req/s with async pipeline and auto-scaling worker pool.',
      status: 'LIVE', year: '2024', metric: '12k req/s',
    },
    {
      id: '002', name: 'DataStream Engine',
      stack: ['Java', 'Kafka', 'Docker', 'k8s'],
      desc: 'Distributed event streaming platform. Real-time ETL pipeline processing 2M+ events/day across microservices.',
      status: 'LIVE', year: '2024', metric: '2M events/day',
    },
    {
      id: '003', name: 'CryptoVault',
      stack: ['Python', 'AES-256', 'gRPC', 'PostgreSQL'],
      desc: 'Zero-knowledge encrypted file storage. E2E encryption, key rotation, and audit logging built-in.',
      status: 'BETA', year: '2023', metric: 'E2E Encrypted',
    },
    {
      id: '004', name: 'QuantumSort Viz',
      stack: ['Python', 'JavaScript', 'WebSocket'],
      desc: 'Interactive algorithm visualization platform. Step-through debugging for 20+ sorting and graph algorithms.',
      status: 'OSS', year: '2023', metric: '20+ algos',
    },
  ];
</script>

<svelte:head>
  <title>Frank — Backend Developer</title>
</svelte:head>

<svelte:window on:scroll={onScroll} />

<div class="page">

  <!-- ── NAV ── -->
  <nav class="nav" role="navigation" aria-label="Site navigation">
    <a href="/" class="nav__back" aria-label="Back to home">
      <svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M11 3L5 9l6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      HOME
    </a>
    <div class="nav__links">
      <a href="#about"    class="nav__link">About</a>
      <a href="#skills"   class="nav__link">Skills</a>
      <a href="#projects" class="nav__link">Projects</a>
      <a href="#contact"  class="nav__link">Contact</a>
    </div>
    <div class="nav__badge" aria-label="Available for hire">
      <span class="badge-dot"></span>AVAILABLE
    </div>
  </nav>

  <!-- ── HERO ── -->
  <section class="hero" aria-label="Hero">
    <div class="hero__bg" bind:this={heroBg} aria-hidden="true">
      <div class="hero__grid"></div>
      <div class="hero__glow"></div>
    </div>

    <div class="hero__content" bind:this={heroContent}>
      <!-- Terminal window -->
      <div class="terminal" role="region" aria-label="Terminal">
        <div class="terminal__bar" aria-hidden="true">
          <span class="tbar-dot tbar-dot--r"></span>
          <span class="tbar-dot tbar-dot--y"></span>
          <span class="tbar-dot tbar-dot--g"></span>
          <span class="tbar-title">bash — peerawich@dev</span>
        </div>
        <div class="terminal__body">
          <span class="t-prompt">$</span>
          <span class="t-text">{typedText}</span>
          <span class="t-cursor" aria-hidden="true">▋</span>
        </div>
      </div>

      <!-- Name + title -->
      <!-- svelte-ignore a11y-no-static-element-interactions -->
      <h1
        class="hero__name"
        class:glitch={glitching}
        data-text="FRANK"
        on:mouseenter={triggerGlitch}
        title="Peerawich Pichayathadapong"
      >FRANK</h1>

      <div class="hero__role">
        <span class="role-tag">Backend Engineer</span>
        <span class="role-sep">//</span>
        <span class="role-tag">Systems Architect</span>
      </div>

      <p class="hero__bio">
        I build the invisible infrastructure that makes products scale.<br>
        APIs, pipelines, distributed systems — the stuff nobody sees, until it breaks.
      </p>

      <div class="hero__stack" aria-label="Core technologies">
        {#each ['Python','Java','FastAPI','Kafka','Docker','PostgreSQL'] as t}
          <span class="stack-pill">{t}</span>
        {/each}
      </div>

      <div class="hero__actions">
        <a href="#projects" class="btn btn--primary">View Projects</a>
        <a href="#contact"  class="btn btn--ghost">Get in Touch</a>
      </div>
    </div>

    <!-- Floating metric cards -->
    <div class="hero__metrics" aria-hidden="true">
      <div class="metric-card">
        <span class="metric-val">99.9<span class="metric-unit">%</span></span>
        <span class="metric-label">Uptime SLA</span>
      </div>
      <div class="metric-card metric-card--2">
        <span class="metric-val">12k<span class="metric-unit">rps</span></span>
        <span class="metric-label">Peak throughput</span>
      </div>
      <div class="metric-card metric-card--3">
        <span class="metric-val">&lt;50<span class="metric-unit">ms</span></span>
        <span class="metric-label">p99 latency</span>
      </div>
    </div>

    <a href="#about" class="hero__scroll-hint" aria-label="Scroll down">
      <div class="scroll-arrow"></div>
    </a>
  </section>

  <!-- ── ABOUT ── -->
  <section class="about section" id="about" aria-labelledby="about-h">
    <div class="section__inner">
      <div class="section__label" aria-hidden="true">// 01 — ABOUT</div>

      <div class="about__grid">
        <div class="about__photo-col">
          <!--
            MOCKUP — replace this block with:
            <img src="/images/frank.jpg" alt="Peerawich Pichayathadapong" class="about__photo" />
          -->
          <div class="about__photo" role="img" aria-label="Profile photo placeholder">
            <div class="photo__scan" aria-hidden="true"></div>
            <div class="photo__initials" aria-hidden="true">PW</div>
            <div class="photo__frame" aria-hidden="true">
              <span class="pf-corner pf-tl"></span>
              <span class="pf-corner pf-tr"></span>
              <span class="pf-corner pf-bl"></span>
              <span class="pf-corner pf-br"></span>
            </div>
          </div>
          <div class="about__id-card">
            <div class="id-row"><span>NAME</span><span>Peerawich P.</span></div>
            <div class="id-row"><span>ALIAS</span><span>Frank</span></div>
            <div class="id-row"><span>ROLE</span><span>Backend Dev</span></div>
            <div class="id-row"><span>BASE</span><span>Bangkok 🇹🇭</span></div>
            <div class="id-row id-row--status"><span>STATUS</span><span class="id-status"><span class="badge-dot"></span>OPEN</span></div>
          </div>
        </div>

        <div class="about__text-col">
          <h2 class="section__title" id="about-h">Who I Am</h2>
          <p class="about__lead">
            Computer Science student obsessed with building systems that don't collapse at 3am.
            I specialize in backend architecture — the kind of work where performance isn't optional.
          </p>
          <p class="about__body">
            My approach: understand the bottleneck first, then engineer the solution. 
            Whether it's shaving 200ms off a database query or designing a zero-downtime 
            deployment pipeline, I care deeply about the craft behind the curtain.
          </p>
          <p class="about__body">
            Outside of code, I do competitive programming and read OS internals for fun. 
            Yes, really.
          </p>

          <div class="about__highlights">
            <div class="highlight">
              <span class="hl-num">4+</span>
              <span class="hl-text">Backend Projects</span>
            </div>
            <div class="highlight">
              <span class="hl-num">2+</span>
              <span class="hl-text">Years Experience</span>
            </div>
            <div class="highlight">
              <span class="hl-num">∞</span>
              <span class="hl-text">Stack Overflows Read</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ── SKILLS ── -->
  <section class="skills section" id="skills" aria-labelledby="skills-h" bind:this={skillsEl}>
    <div class="section__inner">
      <div class="section__label" aria-hidden="true">// 02 — SKILLS</div>
      <h2 class="section__title" id="skills-h">Tech Stack</h2>

      <div class="skills__grid">
        {#each skills as s, i}
          <div class="skill" style="--delay:{i * 0.07}s">
            <div class="skill__header">
              <span class="skill__icon" aria-hidden="true">{s.icon}</span>
              <span class="skill__name">{s.name}</span>
              <span class="skill__pct" style="color:{s.color}">{s.pct}%</span>
            </div>
            <div class="skill__track" role="progressbar" aria-valuenow={s.pct} aria-valuemin="0" aria-valuemax="100" aria-label="{s.name}: {s.pct}%">
              <div
                class="skill__fill"
                class:go={skillsVisible}
                style="--w:{s.pct}%; --c:{s.color}; transition-delay:{i * 0.07}s"
              ></div>
            </div>
          </div>
        {/each}
      </div>

      <!-- Architecture diagram hint -->
      <div class="arch-strip" aria-label="Typical architecture stack">
        {#each ['Client', '→', 'API Gateway', '→', 'FastAPI', '→', 'Kafka', '→', 'Workers', '→', 'PostgreSQL'] as node}
          <span class="arch-node" class:arch-arrow={node === '→'}>{node}</span>
        {/each}
      </div>
    </div>
  </section>

  <!-- ── PROJECTS ── -->
  <section class="projects section" id="projects" aria-labelledby="proj-h">
    <div class="section__inner">
      <div class="section__label" aria-hidden="true">// 03 — PROJECTS</div>
      <h2 class="section__title" id="proj-h">Selected Work</h2>

      <div class="projects__list">
        {#each projects as p}
          <article class="proj-item">
            <div class="proj-item__left">
              <span class="proj-id" aria-hidden="true">{p.id}</span>
              <div class="proj-metric">{p.metric}</div>
            </div>
            <div class="proj-item__body">
              <div class="proj-item__header">
                <h3 class="proj-name">{p.name}</h3>
                <span class="proj-status proj-status--{p.status.toLowerCase()}">{p.status}</span>
              </div>
              <p class="proj-desc">{p.desc}</p>
              <div class="proj-stack" aria-label="Technologies">
                {#each p.stack as t}
                  <span class="proj-tag">{t}</span>
                {/each}
              </div>
            </div>
            <div class="proj-item__right">
              <span class="proj-year">{p.year}</span>
              <a href="https://github.com" class="proj-link" target="_blank" rel="noopener noreferrer" aria-label="View {p.name} on GitHub">
                <svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                  <path d="M2 14L14 2M14 2H6M14 2v8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                </svg>
              </a>
            </div>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <!-- ── CONTACT ── -->
  <section class="contact section" id="contact" aria-labelledby="contact-h">
    <div class="section__inner">
      <div class="section__label" aria-hidden="true">// 04 — CONTACT</div>
      <div class="contact__grid">
        <div>
          <h2 class="section__title contact__heading" id="contact-h">
            Let's build<br>
            <em class="contact__em">something real.</em>
          </h2>
          <p class="contact__sub">
            Open to backend roles, system design consulting, and interesting side projects.
          </p>
        </div>
        <div class="contact__links" role="list">
          {#each [
            { icon: '✉', label: 'Email', val: 'frank@dev.io',         href: 'mailto:frank@dev.io' },
            { icon: '⌥', label: 'GitHub',   val: 'github.com/frank',  href: 'https://github.com' },
            { icon: 'in', label: 'LinkedIn', val: 'linkedin/frank',    href: 'https://linkedin.com' },
          ] as c}
            <a href={c.href} class="contact__item" role="listitem" target="_blank" rel="noopener noreferrer" aria-label="{c.label}: {c.val}">
              <span class="ci-icon">{c.icon}</span>
              <div class="ci-body">
                <span class="ci-label">{c.label}</span>
                <span class="ci-val">{c.val}</span>
              </div>
              <svg class="ci-arrow" width="14" height="14" viewBox="0 0 14 14" fill="none" aria-hidden="true">
                <path d="M2 12L12 2M12 2H5M12 2v7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
            </a>
          {/each}
        </div>
      </div>
    </div>
  </section>

  <!-- ── FOOTER ── -->
  <footer class="footer" role="contentinfo">
    <a href="/" class="footer__back">← Home</a>
    <span class="footer__copy">© 2025 Peerawich Pichayathadapong</span>
    <a href="/armin" class="footer__next">Armin's Portfolio →</a>
  </footer>

</div><!-- .page -->

<style>
/* ════════════════════════════════════
   BASE
════════════════════════════════════ */
.page {
  background: #04080f;
  color: #c8d0e0;
  font-family: 'JetBrains Mono', monospace;
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── NAV ── */
.nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 200;
  display: flex; align-items: center; justify-content: space-between;
  padding: 1rem 2.5rem;
  background: rgba(4,8,15,0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(0,255,136,0.08);
}
.nav__back {
  display: flex; align-items: center; gap: 0.4rem;
  color: rgba(200,208,224,0.5); text-decoration: none;
  font-size: 0.68rem; letter-spacing: 0.15em;
  transition: color 0.25s;
}
.nav__back:hover { color: #00ff88; }
.nav__links { display: flex; gap: 2rem; }
.nav__link {
  color: rgba(200,208,224,0.45); text-decoration: none;
  font-size: 0.68rem; letter-spacing: 0.12em;
  transition: color 0.25s;
  position: relative;
}
.nav__link::after {
  content: ''; position: absolute; bottom: -2px; left: 0; right: 0;
  height: 1px; background: #00ff88;
  transform: scaleX(0); transform-origin: left; transition: transform 0.3s;
}
.nav__link:hover { color: #00ff88; }
.nav__link:hover::after { transform: scaleX(1); }
.nav__badge {
  display: flex; align-items: center; gap: 0.5rem;
  font-size: 0.65rem; letter-spacing: 0.15em; color: rgba(0,255,136,0.7);
}
.badge-dot {
  width: 7px; height: 7px; border-radius: 50%; background: #00ff88;
  animation: blink 2s ease-in-out infinite;
}
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.2} }

/* ── HERO ── */
.hero {
  position: relative; min-height: 100vh;
  display: flex; align-items: center;
  padding: 7rem 2.5rem 4rem;
  overflow: hidden;
}
.hero__bg {
  position: absolute; inset: 0; z-index: 0; will-change: transform;
}
.hero__grid {
  position: absolute; inset: -10%;
  background-image:
    linear-gradient(rgba(0,255,136,0.035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,255,136,0.035) 1px, transparent 1px);
  background-size: 56px 56px;
}
.hero__glow {
  position: absolute; inset: 0;
  background: radial-gradient(ellipse 80% 60% at 30% 50%, rgba(0,255,136,0.06) 0%, transparent 70%);
}

.hero__content {
  position: relative; z-index: 10;
  max-width: 680px; will-change: transform;
  animation: hero-in 0.9s cubic-bezier(0.16,1,0.3,1) both;
}
@keyframes hero-in {
  from { opacity:0; transform:translateY(30px); }
  to   { opacity:1; transform:translateY(0); }
}

/* Terminal */
.terminal {
  display: inline-flex; flex-direction: column;
  background: rgba(0,0,0,0.6); border: 1px solid rgba(0,255,136,0.15);
  border-radius: 8px; overflow: hidden; margin-bottom: 2rem;
  min-width: 360px;
}
.terminal__bar {
  display: flex; align-items: center; gap: 0.4rem;
  padding: 0.55rem 1rem;
  background: rgba(255,255,255,0.04); border-bottom: 1px solid rgba(0,255,136,0.08);
}
.tbar-dot {
  width: 10px; height: 10px; border-radius: 50%;
}
.tbar-dot--r { background: #ff5f57; }
.tbar-dot--y { background: #febc2e; }
.tbar-dot--g { background: #28c840; }
.tbar-title {
  margin-left: 0.5rem; font-size: 0.65rem;
  color: rgba(200,208,224,0.4); letter-spacing: 0.06em;
}
.terminal__body {
  padding: 0.75rem 1rem; display: flex; align-items: center; gap: 0.5rem;
  font-size: 0.8rem; color: #00ff88; min-height: 2.4rem;
}
.t-prompt { color: rgba(0,255,136,0.5); flex-shrink: 0; }
.t-text { color: #e8eaf0; }
.t-cursor { animation: cur-blink 1s step-end infinite; color: #00ff88; }
@keyframes cur-blink { 0%,100%{opacity:1} 50%{opacity:0} }

/* Hero name */
.hero__name {
  font-family: 'Bebas Neue', cursive;
  font-size: clamp(5.5rem, 18vw, 12rem);
  line-height: 0.85; letter-spacing: 0.03em;
  color: #e8eaf0; cursor: default; user-select: none;
  position: relative; margin-bottom: 1rem;
}
.hero__name::before {
  content: attr(data-text);
  position: absolute; left: 3px; top: 0;
  color: #00ff88; opacity: 0;
  clip-path: polygon(0 30%,100% 30%,100% 50%,0 50%);
}
.hero__name.glitch { animation: glitch-body 0.5s steps(2); }
.hero__name.glitch::before { animation: glitch-layer 0.5s steps(2); }
@keyframes glitch-body {
  0%  { transform: translate(0); }
  20% { transform: translate(-3px, 1px); }
  40% { transform: translate(3px,-1px); }
  60% { transform: translate(-2px, 2px); }
  80% { transform: translate(2px,-2px); }
  100%{ transform: translate(0); }
}
@keyframes glitch-layer {
  0%  { opacity:0.7; transform:translate(-4px,0); }
  50% { opacity:0.5; transform:translate(4px,0); }
  100%{ opacity:0; transform:translate(0); }
}

.hero__role {
  display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem;
  font-size: 0.75rem; letter-spacing: 0.1em; margin-bottom: 1.5rem;
}
.role-tag { color: rgba(0,255,136,0.75); }
.role-sep  { color: rgba(200,208,224,0.2); }

.hero__bio {
  font-size: 0.9rem; line-height: 1.8; font-weight: 300;
  color: rgba(200,208,224,0.6); margin-bottom: 1.75rem;
  max-width: 520px;
}

.hero__stack { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 2rem; }
.stack-pill {
  font-size: 0.65rem; letter-spacing: 0.1em;
  padding: 0.3em 0.8em;
  border: 1px solid rgba(0,255,136,0.2);
  color: rgba(0,255,136,0.65); background: rgba(0,255,136,0.05);
  border-radius: 3px; transition: all 0.25s;
}
.stack-pill:hover { border-color: rgba(0,255,136,0.5); color: #00ff88; background: rgba(0,255,136,0.1); }

.hero__actions { display: flex; gap: 1rem; flex-wrap: wrap; }
.btn {
  display: inline-flex; align-items: center; gap: 0.5rem;
  padding: 0.75rem 1.75rem; font-family: 'JetBrains Mono', monospace;
  font-size: 0.72rem; letter-spacing: 0.12em; text-transform: uppercase;
  text-decoration: none; border-radius: 4px;
  transition: all 0.25s; cursor: pointer;
}
.btn--primary {
  background: #00ff88; color: #04080f; font-weight: 700;
  border: 1px solid #00ff88;
}
.btn--primary:hover { background: #00e07a; transform: translateY(-1px); box-shadow: 0 4px 16px rgba(0,255,136,0.3); }
.btn--ghost {
  background: transparent; color: rgba(200,208,224,0.7);
  border: 1px solid rgba(200,208,224,0.2);
}
.btn--ghost:hover { border-color: rgba(0,255,136,0.4); color: #00ff88; }

/* Metric cards */
.hero__metrics {
  position: absolute; right: 3rem; top: 50%; transform: translateY(-50%);
  display: flex; flex-direction: column; gap: 1rem; z-index: 10;
}
.metric-card {
  background: rgba(0,0,0,0.5); border: 1px solid rgba(0,255,136,0.15);
  border-radius: 10px; padding: 1rem 1.25rem;
  display: flex; flex-direction: column; gap: 0.25rem; min-width: 130px;
  animation: card-float 6s ease-in-out infinite;
  backdrop-filter: blur(8px);
}
.metric-card--2 { animation-delay: 2s; }
.metric-card--3 { animation-delay: 4s; }
@keyframes card-float {
  0%,100%{transform:translateY(0)} 50%{transform:translateY(-6px)}
}
.metric-val {
  font-family: 'Bebas Neue', cursive; font-size: 2.2rem;
  line-height: 1; color: #00ff88; letter-spacing: 0.05em;
}
.metric-unit { font-size: 1rem; color: rgba(0,255,136,0.5); margin-left: 0.1em; }
.metric-label { font-size: 0.6rem; letter-spacing: 0.1em; color: rgba(200,208,224,0.4); }

/* Scroll hint */
.hero__scroll-hint {
  position: absolute; bottom: 2rem; left: 50%;
  transform: translateX(-50%); text-decoration: none;
}
.scroll-arrow {
  width: 22px; height: 22px;
  border-right: 2px solid rgba(0,255,136,0.4);
  border-bottom: 2px solid rgba(0,255,136,0.4);
  transform: rotate(45deg);
  animation: arrow-bounce 2s ease-in-out infinite;
}
@keyframes arrow-bounce { 0%,100%{transform:rotate(45deg) translateY(0)} 50%{transform:rotate(45deg) translateY(5px)} }

/* ── SECTIONS COMMON ── */
.section { padding: 6rem 0; border-top: 1px solid rgba(255,255,255,0.04); }
.section__inner { max-width: 1100px; margin: 0 auto; padding: 0 2.5rem; }
.section__label {
  font-size: 0.62rem; letter-spacing: 0.2em; text-transform: uppercase;
  color: rgba(0,255,136,0.4); margin-bottom: 1rem;
}
.section__title {
  font-family: 'Bebas Neue', cursive;
  font-size: clamp(2.5rem,6vw,4.5rem);
  letter-spacing: 0.05em; line-height: 1; color: #e8eaf0;
  margin-bottom: 3rem;
}

/* ── ABOUT ── */
.about__grid {
  display: grid; grid-template-columns: 260px 1fr;
  gap: 5rem; align-items: start;
}
.about__photo {
  width: 100%; aspect-ratio: 3/4;
  background: linear-gradient(160deg,#071510,#003520);
  border: 1px solid rgba(0,255,136,0.15);
  position: relative; display: flex; align-items: center; justify-content: center;
  overflow: hidden;
  /* MOCKUP: swap with <img src="..." alt="..." /> */
}
.photo__scan {
  position: absolute; inset: 0;
  background: repeating-linear-gradient(
    0deg, transparent, transparent 3px,
    rgba(0,255,136,0.025) 3px, rgba(0,255,136,0.025) 4px
  );
  animation: scan-drift 8s linear infinite;
}
@keyframes scan-drift { from{background-position:0 0} to{background-position:0 200px} }
.photo__initials {
  font-family: 'Bebas Neue', cursive; font-size: 4.5rem; letter-spacing: 0.1em;
  color: rgba(0,255,136,0.25); position: relative; z-index: 2;
}
.photo__frame { position: absolute; inset: 8px; }
.pf-corner { position: absolute; width: 14px; height: 14px; border-color: rgba(0,255,136,0.4); border-style: solid; }
.pf-tl { top:0;    left:0;  border-width: 1px 0 0 1px; }
.pf-tr { top:0;    right:0; border-width: 1px 1px 0 0; }
.pf-bl { bottom:0; left:0;  border-width: 0 0 1px 1px; }
.pf-br { bottom:0; right:0; border-width: 0 1px 1px 0; }

.about__id-card {
  margin-top: 1rem; border: 1px solid rgba(0,255,136,0.1);
  background: rgba(0,0,0,0.3);
}
.id-row {
  display: flex; justify-content: space-between;
  padding: 0.5rem 0.8rem; font-size: 0.65rem; letter-spacing: 0.08em;
  border-bottom: 1px solid rgba(255,255,255,0.04);
}
.id-row:last-child { border-bottom: none; }
.id-row span:first-child { color: rgba(200,208,224,0.35); }
.id-row span:last-child  { color: rgba(200,208,224,0.75); }
.id-row--status .id-status { display: flex; align-items: center; gap: 0.4rem; color: #00ff88; }

.about__text-col { padding-top: 2.5rem; }
.about__lead {
  font-size: 1.05rem; line-height: 1.8; color: rgba(200,208,224,0.8);
  margin-bottom: 1.25rem; font-weight: 400;
}
.about__body {
  font-size: 0.85rem; line-height: 1.85; color: rgba(200,208,224,0.55);
  margin-bottom: 1rem; font-weight: 300;
}
.about__highlights {
  display: flex; gap: 2.5rem; margin-top: 2.5rem;
  padding-top: 2rem; border-top: 1px solid rgba(255,255,255,0.05);
}
.highlight { display: flex; flex-direction: column; gap: 0.3rem; }
.hl-num {
  font-family: 'Bebas Neue', cursive; font-size: 2.8rem;
  color: #00ff88; line-height: 1; letter-spacing: 0.05em;
}
.hl-text { font-size: 0.62rem; letter-spacing: 0.12em; color: rgba(200,208,224,0.4); }

/* ── SKILLS ── */
.skills { background: rgba(0,255,136,0.015); }
.skills__grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(260px,1fr));
  gap: 1.25rem; margin-bottom: 3rem;
}
.skill { display: flex; flex-direction: column; gap: 0.5rem; }
.skill__header { display: flex; align-items: center; gap: 0.5rem; }
.skill__icon { font-size: 0.9rem; }
.skill__name { font-size: 0.78rem; letter-spacing: 0.06em; flex: 1; color: rgba(200,208,224,0.75); }
.skill__pct  { font-size: 0.7rem; letter-spacing: 0.05em; font-weight: 700; }
.skill__track {
  height: 3px; background: rgba(255,255,255,0.07);
  border-radius: 2px; overflow: hidden;
}
.skill__fill {
  height: 100%; width: 0; border-radius: 2px;
  background: var(--c); box-shadow: 0 0 6px var(--c);
  transition: width 1.1s cubic-bezier(0.16,1,0.3,1);
}
.skill__fill.go { width: var(--w); }

.arch-strip {
  display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem;
  padding: 1.25rem 1.5rem;
  background: rgba(0,0,0,0.4); border: 1px solid rgba(0,255,136,0.1);
  border-radius: 6px; margin-top: 1rem;
}
.arch-node {
  font-size: 0.68rem; letter-spacing: 0.08em;
  padding: 0.25em 0.7em; border-radius: 3px;
  background: rgba(0,255,136,0.08); border: 1px solid rgba(0,255,136,0.15);
  color: rgba(0,255,136,0.75);
}
.arch-arrow { background: none; border: none; color: rgba(200,208,224,0.3); padding: 0; }

/* ── PROJECTS ── */
.projects__list { display: flex; flex-direction: column; gap: 0; }
.proj-item {
  display: grid; grid-template-columns: 100px 1fr 80px;
  align-items: center; gap: 2rem;
  padding: 2rem 0; border-bottom: 1px solid rgba(255,255,255,0.05);
  transition: background 0.25s;
}
.proj-item:first-child { border-top: 1px solid rgba(255,255,255,0.05); }
.proj-item:hover { background: rgba(0,255,136,0.025); }

.proj-item__left { display: flex; flex-direction: column; gap: 0.5rem; align-items: flex-start; }
.proj-id {
  font-size: 0.6rem; letter-spacing: 0.15em; color: rgba(0,255,136,0.35);
}
.proj-metric {
  font-family: 'Bebas Neue', cursive; font-size: 1.1rem;
  color: #00ff88; letter-spacing: 0.08em; line-height: 1;
}
.proj-item__header { display: flex; align-items: center; gap: 1rem; margin-bottom: 0.6rem; }
.proj-name {
  font-family: 'Bebas Neue', cursive; font-size: 1.8rem;
  letter-spacing: 0.05em; color: #e8eaf0; line-height: 1;
}
.proj-status {
  font-size: 0.58rem; letter-spacing: 0.15em;
  padding: 0.2em 0.6em; border-radius: 2px; border: 1px solid;
}
.proj-status--live { color: #00ff88; border-color: rgba(0,255,136,0.4); }
.proj-status--beta { color: #ffd43b; border-color: rgba(255,212,59,0.4); }
.proj-status--oss  { color: #74c0fc; border-color: rgba(116,192,252,0.4); }

.proj-desc { font-size: 0.8rem; line-height: 1.75; color: rgba(200,208,224,0.5); margin-bottom: 0.75rem; }
.proj-stack { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.proj-tag {
  font-size: 0.6rem; letter-spacing: 0.08em;
  padding: 0.2em 0.55em; border-radius: 3px;
  background: rgba(255,255,255,0.05); color: rgba(200,208,224,0.5);
  border: 1px solid rgba(255,255,255,0.06);
}
.proj-item__right {
  display: flex; flex-direction: column;
  align-items: center; gap: 1rem;
}
.proj-year { font-size: 0.62rem; color: rgba(200,208,224,0.25); }
.proj-link {
  color: rgba(0,255,136,0.5); text-decoration: none;
  transition: color 0.25s, transform 0.25s;
}
.proj-link:hover { color: #00ff88; transform: translate(2px,-2px); }

/* ── CONTACT ── */
.contact__grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: start;
}
.contact__heading { margin-bottom: 1rem; }
.contact__em { font-style: normal; color: #00ff88; display: block; }
.contact__sub { font-size: 0.82rem; line-height: 1.7; color: rgba(200,208,224,0.45); font-weight: 300; }
.contact__links { display: flex; flex-direction: column; gap: 0.75rem; padding-top: 3.5rem; }
.contact__item {
  display: flex; align-items: center; gap: 1rem;
  padding: 1rem 1.25rem;
  background: rgba(255,255,255,0.02); border: 1px solid rgba(255,255,255,0.06);
  color: rgba(200,208,224,0.7); text-decoration: none;
  transition: all 0.25s; border-radius: 6px;
}
.contact__item:hover {
  border-color: rgba(0,255,136,0.3); color: #e8eaf0;
  background: rgba(0,255,136,0.04); transform: translateX(4px);
}
.ci-icon {
  width: 30px; height: 30px; display: flex; align-items: center; justify-content: center;
  border: 1px solid rgba(0,255,136,0.2); font-size: 0.85rem; border-radius: 4px;
}
.ci-body { display: flex; flex-direction: column; gap: 0.1rem; flex: 1; }
.ci-label { font-size: 0.58rem; letter-spacing: 0.12em; color: rgba(200,208,224,0.3); }
.ci-val   { font-size: 0.8rem; }
.ci-arrow { opacity: 0.3; transition: transform 0.25s, opacity 0.25s; }
.contact__item:hover .ci-arrow { transform: translate(3px,-3px); opacity: 0.7; }

/* ── FOOTER ── */
.footer {
  display: flex; justify-content: space-between; align-items: center;
  padding: 1.5rem 2.5rem;
  border-top: 1px solid rgba(255,255,255,0.05);
  font-size: 0.68rem; letter-spacing: 0.08em;
}
.footer__back, .footer__next { color: rgba(0,255,136,0.5); text-decoration: none; transition: color 0.25s; }
.footer__back:hover, .footer__next:hover { color: #00ff88; }
.footer__copy { color: rgba(200,208,224,0.2); }

/* ── RESPONSIVE ── */
@media (max-width:1000px) {
  .hero__metrics { display: none; }
  .about__grid   { grid-template-columns: 1fr; gap: 2.5rem; }
  .about__photo  { max-width: 240px; }
  .contact__grid { grid-template-columns: 1fr; gap: 3rem; }
  .contact__links { padding-top: 0; }
}
@media (max-width:700px) {
  .nav { padding: 1rem 1.25rem; }
  .nav__links { display: none; }
  .hero { padding: 6rem 1.25rem 3rem; }
  .section__inner { padding: 0 1.25rem; }
  .proj-item { grid-template-columns: 1fr; gap: 0.75rem; }
  .proj-item__left { flex-direction: row; align-items: center; gap: 1rem; }
  .proj-item__right { flex-direction: row; justify-content: space-between; }
  .footer { flex-direction: column; gap: 0.75rem; text-align: center; }
  .about__highlights { gap: 1.5rem; }
  .terminal { min-width: 0; width: 100%; }
}

/* scrollbar */
:global(::-webkit-scrollbar)       { width: 4px; }
:global(::-webkit-scrollbar-track) { background: transparent; }
:global(::-webkit-scrollbar-thumb) { background: rgba(0,255,136,0.25); border-radius: 4px; }
</style>
