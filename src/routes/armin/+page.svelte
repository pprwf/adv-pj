<script>
  import { onMount } from 'svelte';

  // ── PARALLAX (native scroll, no override) ──
  let heroBgEl, heroImgEl;
  function onScroll() {
    const y = window.scrollY;
    if (heroBgEl)  heroBgEl.style.transform  = `translateY(${y * 0.28}px)`;
    if (heroImgEl) heroImgEl.style.transform  = `translateY(${y * 0.45}px) scale(1.05)`;
  }

  // ── SECTION REVEALS ──
  onMount(() => {
    const els = document.querySelectorAll('[data-reveal]');
    const obs = new IntersectionObserver(
      entries => entries.forEach(e => {
        if (e.isIntersecting) { e.target.classList.add('revealed'); obs.unobserve(e.target); }
      }),
      { threshold: 0.1, rootMargin: '0px 0px -50px 0px' }
    );
    els.forEach(el => obs.observe(el));
    return () => obs.disconnect();
  });

  // ── CURSOR BLOB ──
  let blobX = -200, blobY = -200;
  let blobRaf = null;
  function onMouseMove(e) {
    if (blobRaf) return;
    blobRaf = requestAnimationFrame(() => {
      blobX = e.clientX;
      blobY = e.clientY;
      blobRaf = null;
    });
  }

  // ── PROJECTS DRAG SCROLL ──
  let track;
  let dragging = false, startX = 0, sl = 0;
  const ds = e => { dragging=true; startX=(e.pageX??e.touches?.[0]?.pageX)-track.offsetLeft; sl=track.scrollLeft; };
  const dm = e => { if(!dragging)return; e.preventDefault(); const x=(e.pageX??e.touches?.[0]?.pageX)-track.offsetLeft; track.scrollLeft=sl-(x-startX)*1.5; };
  const de = () => { dragging=false; };

  // ── SKILL COUNTER ANIMATION ──
  let skillsEl, skillsRevealed = false;
  onMount(() => {
    const obs = new IntersectionObserver(([e]) => {
      if (e.isIntersecting) { skillsRevealed = true; obs.disconnect(); }
    }, { threshold: 0.2 });
    if (skillsEl) obs.observe(skillsEl);
    return () => obs.disconnect();
  });

  const projects = [
    {
      id: '01', name: 'Bloom UI Kit',
      year: '2025', cat: 'Design System',
      tags: ['HTML', 'CSS', 'JS'],
      desc: '40+ accessible, themeable components. Zero deps, WCAG 2.1 AA, dark/light mode built-in.',
      bg: 'linear-gradient(135deg, #ff6b9d 0%, #ff9a44 100%)',
      text: '#fff',
    },
    {
      id: '02', name: 'Solace Journal',
      year: '2024', cat: 'PWA / Web App',
      tags: ['JavaScript', 'Python', 'CSS'],
      desc: 'Mindfulness journaling with mood tracking, offline-first architecture, and E2E encryption.',
      bg: 'linear-gradient(135deg, #43e97b 0%, #38f9d7 100%)',
      text: '#0d2020',
    },
    {
      id: '03', name: 'Meridian Dash',
      year: '2024', cat: 'Data Visualization',
      tags: ['JavaScript', 'HTML', 'Python'],
      desc: 'Real-time analytics dashboard with custom WebGL charts, responsive grid, WebSocket streams.',
      bg: 'linear-gradient(135deg, #4facfe 0%, #a855f7 100%)',
      text: '#fff',
    },
    {
      id: '04', name: 'Whisper Chat',
      year: '2023', cat: 'Real-time App',
      tags: ['JavaScript', 'Java', 'CSS'],
      desc: 'Minimal chat with custom emoji reactions, thread support, and offline-first messaging.',
      bg: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
      text: '#fff',
    },
    {
      id: '05', name: 'PixelCanvas',
      year: '2023', cat: 'Creative Tool',
      tags: ['JavaScript', 'Canvas API', 'CSS'],
      desc: 'Collaborative pixel art editor. Real-time sync, 50+ color palettes, export to SVG/PNG.',
      bg: 'linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%)',
      text: '#2d1810',
    },
  ];

  const bento = [
    { id:'a', label:'Languages', content: ['Python','Java','HTML','CSS','JS'], type:'langs' },
    { id:'b', label:'Years Exp.', content:'2+', type:'stat', sub:'in frontend' },
    { id:'c', label:'Philosophy', content:'"Good UI is invisible."', type:'quote' },
    { id:'d', label:'Components Built', content:'40+', type:'stat', sub:'open source' },
    { id:'e', label:'Frameworks', content:['Svelte','React','Vue','Astro'], type:'tags' },
    { id:'f', label:'Based in', content:'Bangkok 🇹🇭', type:'location' },
    { id:'g', label:'Specialty', content:'Design Systems & A11y', type:'text' },
    { id:'h', label:'Open to work', content:'Available now', type:'status' },
  ];
</script>

<svelte:head>
  <title>Armin — Frontend Developer & Designer</title>
</svelte:head>

<svelte:window on:scroll={onScroll} on:mousemove={onMouseMove} />

<!-- Cursor blob -->
<div
  class="cursor-blob"
  style="transform: translate({blobX - 200}px, {blobY - 200}px)"
  aria-hidden="true"
></div>

<div class="page">

  <!-- ── NAV ── -->
  <nav class="nav" role="navigation" aria-label="Site navigation">
    <a href="/" class="nav__back" aria-label="Back to home">
      <svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M11 3L5 9l6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      Home
    </a>
    <div class="nav__pill" aria-label="Current page">
      <span class="nav__dot"></span>
      Armin — Frontend Dev
    </div>
    <div class="nav__links">
      <a href="#work"    class="nav__link">Work</a>
      <a href="#about"   class="nav__link">About</a>
      <a href="#contact" class="nav__link">Contact</a>
    </div>
  </nav>

  <!-- ══════════════════════════════
       HERO
  ══════════════════════════════ -->
  <section class="hero" aria-label="Hero section">

    <div class="hero__bg" bind:this={heroBgEl} aria-hidden="true">
      <div class="hero__mesh"></div>
      <div class="hero__orb hero__orb--1"></div>
      <div class="hero__orb hero__orb--2"></div>
      <div class="hero__orb hero__orb--3"></div>
    </div>

    <!-- Big decorative number -->
    <div class="hero__deco-num" aria-hidden="true">01</div>

    <div class="hero__content">
      <div class="hero__eyebrow" data-reveal>
        <span class="eyebrow__tag">Frontend Developer</span>
        <span class="eyebrow__tag eyebrow__tag--outline">UI/UX Designer</span>
        <span class="eyebrow__tag">Open to Work ✦</span>
      </div>

      <h1 class="hero__name" data-reveal>
        <span class="hero__name-line hero__name-line--big">Armin</span>
        <span class="hero__name-line hero__name-line--stroke">เมธัส</span>
      </h1>

      <p class="hero__sub" data-reveal>
        I turn ideas into interfaces people <em>actually love</em>.<br>
        Semantic HTML. Pixel-perfect CSS. JavaScript that doesn't suck.
      </p>

      <div class="hero__badges" data-reveal aria-label="Core skills">
        {#each ['HTML','CSS','JavaScript','Python','Java','Svelte','Figma'] as b}
          <span class="badge">{b}</span>
        {/each}
      </div>

      <div class="hero__actions" data-reveal>
        <a href="#work"    class="cta cta--fill">See My Work</a>
        <a href="#contact" class="cta cta--ring">Let's Talk</a>
      </div>
    </div>

    <!-- Photo + floating UI cards -->
    <div class="hero__visual" aria-hidden="true">
      <!--
        MOCKUP — swap .hero__photo with:
        <img src="/images/armin.jpg" alt="Mathas Phumphuang"
             class="hero__photo" bind:this={heroImgEl} />
      -->
      <div class="hero__photo" bind:this={heroImgEl}>
        <div class="hp-inner">
          <div class="hp-initials">MT</div>
          <div class="hp-ring hp-ring--1"></div>
          <div class="hp-ring hp-ring--2"></div>
        </div>
      </div>

      <!-- Floating cards -->
      <div class="float-card float-card--a">
        <div class="fc-dot" style="background:#43e97b"></div>
        <span>CSS Grid mastery</span>
      </div>
      <div class="float-card float-card--b">
        <span class="fc-emoji">🎨</span>
        <span>Design Systems</span>
      </div>
      <div class="float-card float-card--c">
        <div class="fc-bar">
          <div class="fc-fill" style="width:95%"></div>
        </div>
        <span>Accessibility 95%</span>
      </div>
      <div class="float-card float-card--d">
        <span style="font-size:1.4rem;line-height:1">✦</span>
        <span>40+ components</span>
      </div>
    </div>

    <a href="#work" class="hero__scroll" aria-label="Scroll to work">
      <div class="hs-line"></div>
      <span>scroll</span>
    </a>
  </section>

  <!-- ══════════════════════════════
       MARQUEE
  ══════════════════════════════ -->
  <div class="marquee" aria-hidden="true">
    <div class="marquee__track">
      {#each Array(3) as _}
        <span>HTML & CSS</span><span class="mx">✦</span>
        <span>JavaScript</span><span class="mx">✦</span>
        <span>Python</span><span class="mx">✦</span>
        <span>Java</span><span class="mx">✦</span>
        <span>UI Design</span><span class="mx">✦</span>
        <span>Svelte</span><span class="mx">✦</span>
        <span>Accessibility</span><span class="mx">✦</span>
        <span>Design Systems</span><span class="mx">✦</span>
      {/each}
    </div>
  </div>

  <!-- ══════════════════════════════
       PROJECTS
  ══════════════════════════════ -->
  <section class="work" id="work" aria-labelledby="work-h">
    <div class="work__header" data-reveal>
      <div class="section-label">Selected Work</div>
      <h2 class="section-title" id="work-h">
        Things I've<br><em>built &amp; shipped.</em>
      </h2>
      <p class="work__hint">drag → explore</p>
    </div>

    <!-- svelte-ignore a11y-no-noninteractive-element-interactions -->
    <div
      class="work__track"
      bind:this={track}
      role="list"
      aria-label="Portfolio projects"
      on:mousedown={ds} on:mousemove={dm} on:mouseup={de} on:mouseleave={de}
      on:touchstart={ds} on:touchmove={dm} on:touchend={de}
    >
      {#each projects as p}
        <article class="proj" style="--bg:{p.bg}; --tx:{p.text}" role="listitem">
          <div class="proj__img" aria-hidden="true">
            <!--
              MOCKUP — replace .proj__img-ph with:
              <img src="/images/proj-{p.id}.jpg" alt="{p.name}" class="proj__img-real" />
            -->
            <div class="proj__img-ph">
              <span class="ph-n">{p.id}</span>
              <span class="ph-cat">{p.cat}</span>
            </div>
            <div class="proj__img-grad"></div>
          </div>

          <div class="proj__body">
            <div class="proj__meta">
              <span class="proj__year">{p.year}</span>
              <div class="proj__tags">
                {#each p.tags as t}
                  <span class="proj__tag">{t}</span>
                {/each}
              </div>
            </div>
            <h3 class="proj__name">{p.name}</h3>
            <p class="proj__desc">{p.desc}</p>
            <a href="https://github.com" class="proj__link" target="_blank" rel="noopener noreferrer" aria-label="View {p.name}">
              View Project
              <svg width="13" height="13" viewBox="0 0 13 13" fill="none" aria-hidden="true">
                <path d="M1.5 11.5l10-10M11.5 1.5H4.5M11.5 1.5v7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
            </a>
          </div>
        </article>
      {/each}
    </div>
  </section>

  <!-- ══════════════════════════════
       ABOUT / BENTO GRID
  ══════════════════════════════ -->
  <section class="about" id="about" aria-labelledby="about-h">
    <div class="about__inner">
      <div class="about__header" data-reveal>
        <div class="section-label">About Me</div>
        <h2 class="section-title" id="about-h">
          The dev behind<br><em>the pixels.</em>
        </h2>
      </div>

      <div class="bento" data-reveal>

        <!-- Large bio card -->
        <div class="bento-card bento-card--bio">
          <!--
            MOCKUP — add <img src="/images/armin-portrait.jpg" alt="Mathas Phumphuang" class="bio-photo" />
            above .bio-text
          -->
          <div class="bio-photo-ph" role="img" aria-label="Profile photo placeholder">
            <span>MT</span>
          </div>
          <div class="bio-text">
            <h3 class="bio-name">Mathas "Armin" Phumphuang</h3>
            <p class="bio-th">เมธัส พุ่มพวง</p>
            <p class="bio-body">
              CS student obsessed with the craft of frontend. I care about every pixel,
              every transition, every contrast ratio. When I'm not coding, I'm in Figma.
            </p>
          </div>
        </div>

        <!-- Languages bento -->
        <div class="bento-card bento-card--langs">
          <div class="bento-label">Languages</div>
          <div class="langs-grid">
            {#each [
              {name:'HTML',  color:'#e34f26', pct:95},
              {name:'CSS',   color:'#264de4', pct:93},
              {name:'JS',    color:'#f0db4f', pct:90},
              {name:'Python',color:'#4a90d9', pct:65},
              {name:'Java',  color:'#e8764a', pct:68},
            ] as l}
              <div class="lang-item">
                <div class="lang-bar-wrap" role="progressbar" aria-valuenow={l.pct} aria-valuemin="0" aria-valuemax="100" aria-label="{l.name}: {l.pct}%">
                  <div class="lang-bar-fill" class:go={skillsRevealed} style="height:{l.pct}%; background:{l.color}"></div>
                </div>
                <span class="lang-name">{l.name}</span>
              </div>
            {/each}
          </div>
        </div>

        <!-- Stat: Years -->
        <div class="bento-card bento-card--stat bento-card--pink">
          <div class="bento-label">Experience</div>
          <div class="stat-num">2+</div>
          <div class="stat-sub">Years in frontend</div>
        </div>

        <!-- Quote -->
        <div class="bento-card bento-card--quote">
          <div class="quote-mark">"</div>
          <p class="quote-text">
            Good UI is<br>
            <strong>invisible.</strong>
          </p>
        </div>

        <!-- Status -->
        <div class="bento-card bento-card--status">
          <div class="status-dot-wrap" aria-hidden="true">
            <div class="sdot"></div>
            <div class="sdot-ring"></div>
          </div>
          <div class="status-text">
            <span class="status-tag">Available</span>
            <span class="status-sub">Open to full-time & freelance</span>
          </div>
        </div>

        <!-- Components stat -->
        <div class="bento-card bento-card--stat bento-card--cyan">
          <div class="bento-label">Open Source</div>
          <div class="stat-num">40+</div>
          <div class="stat-sub">Components built</div>
        </div>

        <!-- Location -->
        <div class="bento-card bento-card--location">
          <div class="bento-label">Based in</div>
          <div class="location-flag">🇹🇭</div>
          <div class="location-name">Bangkok</div>
        </div>

        <!-- Stack tags -->
        <div class="bento-card bento-card--stack">
          <div class="bento-label">Toolbox</div>
          <div class="stack-tags">
            {#each ['Svelte','React','Figma','Vite','WCAG','CSS Grid','Flexbox','Canvas API','WebSocket','PWA'] as t}
              <span class="stack-tag">{t}</span>
            {/each}
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ══════════════════════════════
       SKILLS — VISUAL
  ══════════════════════════════ -->
  <section class="skills" id="skills" aria-labelledby="skills-h" bind:this={skillsEl}>
    <div class="skills__inner">
      <div class="section-label" data-reveal>Craft</div>
      <h2 class="section-title" id="skills-h" data-reveal>What I do<br><em>really well.</em></h2>

      <div class="craft-grid" data-reveal>
        {#each [
          { icon:'🎨', title:'UI Design',        color:'#ff6b9d', desc:'From wireframe to pixel-perfect mockup. Figma, design tokens, component libraries.' },
          { icon:'⚡', title:'Performance',       color:'#43e97b', desc:'Lazy loading, code splitting, critical CSS, Core Web Vitals optimization.' },
          { icon:'♿', title:'Accessibility',     color:'#4facfe', desc:'WCAG 2.1 AA compliance, ARIA, keyboard navigation, screen reader testing.' },
          { icon:'📐', title:'CSS Architecture', color:'#f093fb', desc:'BEM, CSS variables, container queries, responsive design from 320px up.' },
          { icon:'🔗', title:'Interactivity',    color:'#ffd93d', desc:'Micro-animations, scroll effects, drag interfaces, smooth state transitions.' },
          { icon:'🛠️', title:'Build & Ship',      color:'#ff9a44', desc:'Vite, SvelteKit, CI/CD pipelines, automated testing, semantic versioning.' },
        ] as c}
          <div class="craft-card" style="--cc:{c.color}">
            <div class="craft-icon" aria-hidden="true">{c.icon}</div>
            <h3 class="craft-title">{c.title}</h3>
            <p class="craft-desc">{c.desc}</p>
            <div class="craft-glow" aria-hidden="true"></div>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- ══════════════════════════════
       CONTACT
  ══════════════════════════════ -->
  <section class="contact" id="contact" aria-labelledby="contact-h">
    <div class="contact__inner" data-reveal>
      <div class="contact__text">
        <div class="section-label">Let's Connect</div>
        <h2 class="section-title" id="contact-h">
          Got a project?<br>
          <em>Let's make it beautiful.</em>
        </h2>
        <p class="contact__body">
          Available for frontend roles, UI consulting, and side projects with cool people.
          I reply fast — usually same day.
        </p>
        <a href="mailto:armin@dev.io" class="contact__cta">
          Say hello ✉
        </a>
      </div>

      <div class="contact__links" role="list">
        {#each [
          { emoji:'✉',  label:'Email',    val:'armin@dev.io',         href:'mailto:armin@dev.io',       color:'#ff6b9d' },
          { emoji:'⌥',  label:'GitHub',   val:'github.com/armin',     href:'https://github.com',        color:'#43e97b' },
          { emoji:'◉',  label:'Dribbble', val:'dribbble.com/armin',   href:'https://dribbble.com',      color:'#4facfe' },
          { emoji:'in', label:'LinkedIn', val:'linkedin.com/in/armin', href:'https://linkedin.com',     color:'#f093fb' },
        ] as c}
          <a href={c.href} class="cl-item" style="--ic:{c.color}" role="listitem" target="_blank" rel="noopener noreferrer" aria-label="{c.label}: {c.val}">
            <span class="cl-emoji">{c.emoji}</span>
            <div class="cl-body">
              <span class="cl-label">{c.label}</span>
              <span class="cl-val">{c.val}</span>
            </div>
            <svg class="cl-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="M3 13L13 3M13 3H6M13 3v7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
          </a>
        {/each}
      </div>
    </div>
  </section>

  <!-- ── FOOTER ── -->
  <footer class="footer" role="contentinfo">
    <a href="/" class="footer__link">← Home</a>
    <div class="footer__center">
      <div class="footer__logo">Armin ✦ 2025</div>
      <span>Designed &amp; Built by Mathas Phumphuang</span>
    </div>
    <a href="/frank" class="footer__link">Frank's Portfolio →</a>
  </footer>

</div>

<style>
/* ════════════════════════════════
   CSS VARIABLES + RESET
════════════════════════════════ */
:root {
  --pink:    #ff6b9d;
  --orange:  #ff9a44;
  --green:   #43e97b;
  --cyan:    #4facfe;
  --purple:  #a855f7;
  --yellow:  #ffd93d;
  --magenta: #f093fb;

  --bg:      #0d0d14;
  --surface: #13131f;
  --surface2:#1a1a2e;
  --border:  rgba(255,255,255,0.07);
  --text:    #e8eaf6;
  --muted:   rgba(232,234,246,0.5);
}

/* ── CURSOR BLOB ── */
.cursor-blob {
  position: fixed;
  width: 400px; height: 400px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255,107,157,0.12) 0%, rgba(79,172,254,0.06) 50%, transparent 70%);
  pointer-events: none;
  z-index: 0;
  will-change: transform;
  transition: transform 0.6s cubic-bezier(0.25,0.46,0.45,0.94);
  filter: blur(20px);
}

/* ── BASE ── */
.page {
  background: var(--bg);
  color: var(--text);
  font-family: 'Karla', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
  position: relative;
}

/* ── NAV ── */
.nav {
  position: fixed; top:0; left:0; right:0; z-index:300;
  display: flex; align-items: center; justify-content: space-between;
  padding: 1rem 2.5rem;
  background: rgba(13,13,20,0.8);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border);
}
.nav__back {
  display: flex; align-items: center; gap: 0.4rem;
  color: var(--muted); text-decoration: none;
  font-size: 0.82rem; font-weight: 600; letter-spacing: 0.04em;
  transition: color 0.25s;
}
.nav__back:hover { color: var(--pink); }
.nav__pill {
  display: flex; align-items: center; gap: 0.5rem;
  padding: 0.35em 1em; border-radius: 999px;
  background: rgba(255,107,157,0.1); border: 1px solid rgba(255,107,157,0.25);
  font-size: 0.75rem; font-weight: 600; color: var(--pink); letter-spacing: 0.06em;
}
.nav__dot {
  width: 7px; height: 7px; border-radius: 50%; background: var(--pink);
  animation: nav-blink 2s ease-in-out infinite;
}
@keyframes nav-blink { 0%,100%{opacity:1} 50%{opacity:0.2} }
.nav__links { display: flex; gap: 1.75rem; }
.nav__link {
  font-size: 0.82rem; font-weight: 600;
  color: var(--muted); text-decoration: none; transition: color 0.25s;
  letter-spacing: 0.04em;
}
.nav__link:hover { color: var(--text); }

/* ════════════════════════════════
   HERO
════════════════════════════════ */
.hero {
  position: relative; min-height: 100vh;
  display: grid; grid-template-columns: 1fr 1fr;
  align-items: center; gap: 4rem;
  padding: 9rem 2.5rem 5rem 4rem;
  overflow: hidden;
}

/* BG layers */
.hero__bg {
  position: absolute; inset:0; z-index:0; will-change:transform;
  pointer-events:none;
}
.hero__mesh {
  position: absolute; inset:0;
  background-image:
    linear-gradient(rgba(255,107,157,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(79,172,254,0.04) 1px, transparent 1px);
  background-size: 60px 60px;
}
.hero__orb {
  position: absolute; border-radius: 50%;
  filter: blur(80px); pointer-events: none;
}
.hero__orb--1 {
  width:500px; height:500px;
  background: radial-gradient(circle, rgba(255,107,157,0.18) 0%, transparent 65%);
  top:-100px; right:-50px;
  animation: orb-drift 16s ease-in-out infinite;
}
.hero__orb--2 {
  width:400px; height:400px;
  background: radial-gradient(circle, rgba(79,172,254,0.14) 0%, transparent 65%);
  bottom:-50px; left:5%;
  animation: orb-drift 22s ease-in-out infinite 3s reverse;
}
.hero__orb--3 {
  width:300px; height:300px;
  background: radial-gradient(circle, rgba(168,85,247,0.12) 0%, transparent 65%);
  top:40%; left:40%;
  animation: orb-drift 18s ease-in-out infinite 8s;
}
@keyframes orb-drift {
  0%,100%{transform:translate(0,0)}
  33%{transform:translate(40px,-30px)}
  66%{transform:translate(-25px,40px)}
}

/* Big deco number */
.hero__deco-num {
  position: absolute; bottom: -0.1em; right: 2rem;
  font-family: 'Syne', sans-serif; font-weight:800; font-size:28vw;
  line-height:1; color:rgba(255,255,255,0.015);
  pointer-events:none; user-select:none; z-index:1;
  letter-spacing:-0.05em;
}

/* Text side */
.hero__content { position:relative; z-index:10; }

.hero__eyebrow {
  display: flex; flex-wrap: wrap; gap: 0.5rem;
  margin-bottom: 2rem;
  opacity:0; transform:translateY(20px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.hero__eyebrow.revealed { opacity:1; transform:translateY(0); }

.eyebrow__tag {
  padding: 0.35em 0.9em; border-radius: 999px;
  font-size: 0.72rem; font-weight: 700; letter-spacing: 0.08em;
  background: linear-gradient(135deg, var(--pink), var(--orange));
  color: #fff;
}
.eyebrow__tag--outline {
  background: transparent;
  border: 1.5px solid var(--cyan);
  color: var(--cyan);
}
.eyebrow__tag:last-child {
  background: linear-gradient(135deg, var(--purple), var(--cyan));
}

.hero__name {
  font-family: 'Syne', sans-serif; font-weight:800;
  line-height: 0.88; margin-bottom: 1.75rem;
  display: flex; flex-direction: column;
  opacity:0; transform:translateY(30px);
  transition: opacity 0.8s ease 0.1s, transform 0.8s ease 0.1s;
}
.hero__name.revealed { opacity:1; transform:translateY(0); }
.hero__name-line--big {
  font-size: clamp(5rem, 10vw, 9rem);
  background: linear-gradient(135deg, #fff 30%, var(--pink) 70%, var(--orange) 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
}
.hero__name-line--stroke {
  font-size: clamp(2rem, 4vw, 3.5rem);
  -webkit-text-fill-color: transparent;
  -webkit-text-stroke: 1.5px rgba(255,255,255,0.25);
  letter-spacing: 0.08em;
}

.hero__sub {
  font-size: clamp(0.95rem, 1.8vw, 1.2rem);
  line-height: 1.7; color: var(--muted); margin-bottom: 2rem;
  opacity:0; transform:translateY(20px);
  transition: opacity 0.7s ease 0.2s, transform 0.7s ease 0.2s;
}
.hero__sub.revealed { opacity:1; transform:translateY(0); }
.hero__sub em { color: var(--pink); font-style: normal; font-weight: 700; }

.hero__badges {
  display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 2.25rem;
  opacity:0; transform:translateY(15px);
  transition: opacity 0.7s ease 0.3s, transform 0.7s ease 0.3s;
}
.hero__badges.revealed { opacity:1; transform:translateY(0); }
.badge {
  padding: 0.32em 0.85em; border-radius: 6px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.68rem; font-weight:400; letter-spacing:0.06em;
  background: var(--surface2); border: 1px solid var(--border);
  color: var(--muted); transition: all 0.25s;
}
.badge:hover { border-color: var(--pink); color: var(--pink); background: rgba(255,107,157,0.08); }

.hero__actions {
  display: flex; gap: 0.75rem; flex-wrap: wrap;
  opacity:0; transform:translateY(15px);
  transition: opacity 0.7s ease 0.4s, transform 0.7s ease 0.4s;
}
.hero__actions.revealed { opacity:1; transform:translateY(0); }

.cta {
  display: inline-flex; align-items: center; gap: 0.5rem;
  padding: 0.8rem 2rem; border-radius: 8px;
  font-weight: 700; font-size: 0.88rem; letter-spacing: 0.04em;
  text-decoration: none; transition: all 0.3s cubic-bezier(0.16,1,0.3,1);
}
.cta--fill {
  background: linear-gradient(135deg, var(--pink), var(--orange));
  color: #fff; border: 1px solid transparent;
  box-shadow: 0 4px 20px rgba(255,107,157,0.3);
}
.cta--fill:hover { transform:translateY(-2px); box-shadow:0 8px 30px rgba(255,107,157,0.45); }
.cta--ring {
  background: transparent; color: var(--text);
  border: 1.5px solid var(--border);
}
.cta--ring:hover { border-color: var(--cyan); color: var(--cyan); background: rgba(79,172,254,0.06); }

/* Visual side */
.hero__visual {
  position:relative; z-index:10;
  display:flex; align-items:center; justify-content:center;
  padding: 2rem;
}

.hero__photo {
  width: 320px; height: 400px;
  background: linear-gradient(150deg, var(--surface2) 0%, #0d0d20 100%);
  border: 1px solid var(--border);
  border-radius: 20px;
  display:flex; align-items:center; justify-content:center;
  position:relative; overflow:hidden;
  box-shadow: 0 30px 80px rgba(255,107,157,0.12), 0 8px 24px rgba(0,0,0,0.4);
  will-change: transform;
  /* MOCKUP: replace this div with <img> — keep class="hero__photo" */
}
.hero__photo::before {
  content:''; position:absolute; inset:0;
  background: radial-gradient(ellipse at 50% 0%, rgba(255,107,157,0.12) 0%, transparent 60%);
}
.hp-inner { position:relative; z-index:2; display:flex; align-items:center; justify-content:center; }
.hp-initials {
  font-family:'Syne',sans-serif; font-weight:800; font-size:5rem;
  background: linear-gradient(135deg, var(--pink), var(--orange));
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  letter-spacing:0.1em;
}
.hp-ring {
  position:absolute; border-radius:50%; border:1px solid;
  animation: hp-spin 10s linear infinite;
}
.hp-ring--1 { inset:-40px; border-color:rgba(255,107,157,0.2); }
.hp-ring--2 { inset:-70px; border-color:rgba(79,172,254,0.12); animation-direction:reverse; animation-duration:16s; }
@keyframes hp-spin { to{transform:rotate(360deg)} }

/* Floating cards */
.float-card {
  position: absolute;
  display: flex; align-items: center; gap: 0.6rem;
  padding: 0.7rem 1rem; border-radius: 10px;
  background: rgba(19,19,31,0.85); backdrop-filter:blur(12px);
  border: 1px solid var(--border);
  font-size: 0.75rem; font-weight: 600; color: var(--text);
  box-shadow: 0 8px 24px rgba(0,0,0,0.3);
  white-space: nowrap;
}
.float-card--a { top:5%; left:-30px; animation:fc-float 7s ease-in-out infinite; }
.float-card--b { top:30%; right:-40px; animation:fc-float 9s ease-in-out infinite 2s; }
.float-card--c { bottom:30%; left:-50px; animation:fc-float 8s ease-in-out infinite 4s; }
.float-card--d { bottom:8%; right:-20px; animation:fc-float 6s ease-in-out infinite 1s; }
@keyframes fc-float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }
.fc-dot { width:10px; height:10px; border-radius:50%; flex-shrink:0; }
.fc-emoji { font-size:1rem; }
.fc-bar {
  width:60px; height:4px; border-radius:2px;
  background:rgba(255,255,255,0.1); overflow:hidden;
}
.fc-fill { height:100%; background:linear-gradient(90deg,var(--cyan),var(--purple)); border-radius:2px; }

/* Scroll hint */
.hero__scroll {
  position:absolute; bottom:2.5rem; left:50%; transform:translateX(-50%);
  display:flex; flex-direction:column; align-items:center; gap:0.4rem;
  text-decoration:none; color:var(--muted);
  font-size:0.62rem; letter-spacing:0.18em; text-transform:uppercase;
  animation:hs-float 3s ease-in-out infinite; z-index:10;
}
@keyframes hs-float { 0%,100%{transform:translateX(-50%) translateY(0)} 50%{transform:translateX(-50%) translateY(6px)} }
.hs-line {
  width:1px; height:36px;
  background:linear-gradient(to bottom, var(--pink), transparent);
}

/* ════════════════════════════════
   MARQUEE
════════════════════════════════ */
.marquee {
  width:100%; overflow:hidden;
  background: linear-gradient(135deg, var(--pink), var(--orange), var(--yellow), var(--green), var(--cyan), var(--purple), var(--magenta));
  padding: 0.9rem 0;
}
.marquee__track {
  display: flex; gap: 2rem; width: max-content;
  animation: marquee-run 30s linear infinite;
  font-family:'Syne',sans-serif; font-weight:700;
  font-size:0.85rem; letter-spacing:0.1em; text-transform:uppercase;
  color: rgba(13,13,20,0.85);
}
.marquee:hover .marquee__track { animation-play-state:paused; }
@keyframes marquee-run { from{transform:translateX(0)} to{transform:translateX(-50%)} }
.mx { color:rgba(13,13,20,0.5); }

/* ════════════════════════════════
   PROJECTS
════════════════════════════════ */
.work {
  padding: 6rem 0;
  border-top: 1px solid var(--border);
}
.work__header {
  display: flex; align-items: baseline; gap: 2rem; flex-wrap: wrap;
  padding: 0 2.5rem; margin-bottom: 3rem;
  opacity:0; transform:translateY(20px);
  transition:opacity 0.7s, transform 0.7s;
}
.work__header.revealed { opacity:1; transform:translateY(0); }
.work__hint {
  margin-left:auto; font-style:italic; font-size:0.82rem; color:var(--muted);
}

.work__track {
  display: flex; gap: 1.5rem;
  overflow-x: auto; overflow-y: visible;
  padding: 0.5rem 2.5rem 3rem;
  cursor: grab; user-select: none;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: thin;
  scrollbar-color: rgba(255,107,157,0.3) transparent;
}
.work__track::-webkit-scrollbar { height:3px; }
.work__track::-webkit-scrollbar-thumb { background:rgba(255,107,157,0.4); border-radius:2px; }
.work__track:active { cursor:grabbing; }

.proj {
  flex:0 0 360px; border-radius:16px; overflow:hidden;
  scroll-snap-align:start;
  background: var(--surface);
  border: 1px solid var(--border);
  box-shadow: 0 4px 24px rgba(0,0,0,0.3);
  transition: transform 0.35s cubic-bezier(0.16,1,0.3,1), box-shadow 0.35s;
  will-change:transform;
}
.proj:hover { transform:translateY(-8px) scale(1.01); box-shadow:0 20px 50px rgba(0,0,0,0.4); }

.proj__img { height:200px; position:relative; overflow:hidden; }
.proj__img-ph {
  width:100%; height:100%;
  background: var(--bg);
  display:flex; align-items:flex-end; justify-content:space-between;
  padding:1.25rem; position:relative; overflow:hidden;
  /* MOCKUP: replace with <img src="..." class="proj__img-real" style="width:100%;height:100%;object-fit:cover" /> */
}
.proj__img-ph::before {
  content:''; position:absolute; inset:0;
  background: var(--bg);
  opacity:0.7;
  z-index:0;
}
.proj__img-ph::after {
  content:''; position:absolute; inset:0;
  background: var(--bg);
  opacity:0;
  z-index:1;
}
/* Colored gradient fill */
.proj { --bg: var(--surface); }
.proj__img-ph {
  background: var(--bg2, linear-gradient(135deg, #1a1a2e, #0d0d20));
}

/* Override per-card bg using nth-child */
.proj:nth-child(1) .proj__img-ph { background: linear-gradient(135deg, #2d0a1a, #1a0a05); }
.proj:nth-child(2) .proj__img-ph { background: linear-gradient(135deg, #0a2d1a, #051a20); }
.proj:nth-child(3) .proj__img-ph { background: linear-gradient(135deg, #0a1520, #150a2d); }
.proj:nth-child(4) .proj__img-ph { background: linear-gradient(135deg, #2d0a2d, #1a050d); }
.proj:nth-child(5) .proj__img-ph { background: linear-gradient(135deg, #2d1a05, #1a0a05); }

.ph-n {
  font-family:'Syne',sans-serif; font-weight:800;
  font-size:5rem; line-height:1; color:rgba(255,255,255,0.06); position:relative; z-index:2;
}
.ph-cat {
  font-size:0.62rem; letter-spacing:0.12em; text-transform:uppercase;
  font-weight:700; color:#fff;
  padding:0.3em 0.8em; border-radius:6px; position:relative; z-index:2;
  background: var(--bg); /* Each card overrides this */
}
.proj:nth-child(1) .ph-cat { background:var(--pink); }
.proj:nth-child(2) .ph-cat { background:var(--green); color:#0d2020; }
.proj:nth-child(3) .ph-cat { background:var(--cyan); color:#051020; }
.proj:nth-child(4) .ph-cat { background:var(--magenta); color:#fff; }
.proj:nth-child(5) .ph-cat { background:var(--orange); color:#1a0a00; }

.proj__img-grad {
  position:absolute; bottom:0; left:0; right:0; height:80px;
  background:linear-gradient(to bottom, transparent, var(--surface));
  pointer-events:none;
}

.proj__body { padding:1.5rem; }
.proj__meta { display:flex; justify-content:space-between; align-items:center; margin-bottom:0.75rem; }
.proj__year { font-family:'JetBrains Mono',monospace; font-size:0.65rem; color:var(--muted); letter-spacing:0.1em; }
.proj__tags { display:flex; gap:0.35rem; }
.proj__tag {
  font-family:'JetBrains Mono',monospace; font-size:0.58rem; letter-spacing:0.06em;
  padding:0.2em 0.55em; border-radius:4px;
  background:var(--surface2); color:var(--muted); border:1px solid var(--border);
}
.proj__name {
  font-family:'Syne',sans-serif; font-weight:700;
  font-size:1.6rem; color:var(--text); line-height:1.05; margin-bottom:0.65rem;
}
.proj__desc { font-size:0.82rem; line-height:1.7; color:var(--muted); margin-bottom:1.1rem; }
.proj__link {
  display:inline-flex; align-items:center; gap:0.4rem;
  font-size:0.78rem; font-weight:700; text-decoration:none;
  transition:gap 0.25s;
}
.proj:nth-child(1) .proj__link { color:var(--pink); }
.proj:nth-child(2) .proj__link { color:var(--green); }
.proj:nth-child(3) .proj__link { color:var(--cyan); }
.proj:nth-child(4) .proj__link { color:var(--magenta); }
.proj:nth-child(5) .proj__link { color:var(--orange); }
.proj__link:hover { gap:0.7rem; }

/* ════════════════════════════════
   ABOUT / BENTO
════════════════════════════════ */
.about {
  padding: 6rem 0;
  border-top: 1px solid var(--border);
  background: var(--surface);
}
.about__inner { max-width:1300px; margin:0 auto; padding:0 2.5rem; }
.about__header { margin-bottom:3rem; }

/* Section common */
.section-label {
  font-size:0.72rem; font-weight:700; letter-spacing:0.15em; text-transform:uppercase;
  color:var(--pink); margin-bottom:0.75rem;
}
.section-title {
  font-family:'Syne',sans-serif; font-weight:800;
  font-size:clamp(2.2rem,5vw,3.8rem); line-height:1.05;
  color:var(--text);
}
.section-title em {
  font-style:normal;
  background:linear-gradient(135deg, var(--pink), var(--orange));
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
}

/* reveal */
[data-reveal] {
  opacity:0; transform:translateY(24px);
  transition:opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1);
}
[data-reveal].revealed { opacity:1; transform:translateY(0); }

/* BENTO GRID */
.bento {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  grid-template-rows: auto;
  gap: 1rem;
}

.bento-card {
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 16px; padding: 1.5rem;
  transition: transform 0.3s, box-shadow 0.3s;
}
.bento-card:hover { transform:translateY(-3px); box-shadow:0 12px 32px rgba(0,0,0,0.3); }

.bento-label {
  font-size:0.62rem; font-weight:700; letter-spacing:0.14em; text-transform:uppercase;
  color:var(--muted); margin-bottom:1rem;
}

/* Bio card — spans 4 cols */
.bento-card--bio {
  grid-column: span 4;
  display: flex; gap: 1.5rem; align-items: flex-start;
  background: linear-gradient(135deg, var(--surface) 0%, rgba(255,107,157,0.05) 100%);
  border-color: rgba(255,107,157,0.15);
}
.bio-photo-ph {
  width:80px; height:80px; flex-shrink:0; border-radius:50%;
  background:linear-gradient(135deg, var(--pink), var(--orange));
  display:flex; align-items:center; justify-content:center;
  font-family:'Syne',sans-serif; font-weight:800; font-size:1.4rem; color:#fff;
  /* MOCKUP: replace with <img src="..." class="bio-photo" style="width:80px;height:80px;border-radius:50%;object-fit:cover" /> */
}
.bio-name {
  font-family:'Syne',sans-serif; font-weight:700; font-size:1.1rem;
  color:var(--text); margin-bottom:0.25rem;
}
.bio-th { font-size:0.8rem; color:var(--muted); margin-bottom:0.75rem; }
.bio-body { font-size:0.85rem; line-height:1.7; color:var(--muted); }

/* Languages — spans 2 cols */
.bento-card--langs {
  grid-column: span 2;
  background: linear-gradient(160deg, var(--surface2) 0%, rgba(79,172,254,0.05) 100%);
  border-color: rgba(79,172,254,0.15);
}
.langs-grid {
  display: flex; align-items: flex-end; gap: 0.75rem;
  height: 120px;
}
.lang-item { display:flex; flex-direction:column; align-items:center; gap:0.4rem; flex:1; }
.lang-bar-wrap {
  flex:1; width:100%; display:flex; align-items:flex-end;
  background:rgba(255,255,255,0.05); border-radius:4px; overflow:hidden;
}
.lang-bar-fill {
  width:100%; height:0; border-radius:4px;
  transition:height 1.2s cubic-bezier(0.16,1,0.3,1);
}
.lang-bar-fill.go { /* height set inline */ }
.lang-name { font-family:'JetBrains Mono',monospace; font-size:0.55rem; color:var(--muted); letter-spacing:0.06em; }

/* Stat cards */
.bento-card--stat {
  grid-column: span 1;
  display:flex; flex-direction:column; justify-content:space-between;
}
.bento-card--pink { background:linear-gradient(135deg, rgba(255,107,157,0.15) 0%, rgba(255,154,68,0.1) 100%); border-color:rgba(255,107,157,0.25); }
.bento-card--cyan { background:linear-gradient(135deg, rgba(79,172,254,0.12) 0%, rgba(168,85,247,0.1) 100%); border-color:rgba(79,172,254,0.25); }
.stat-num {
  font-family:'Syne',sans-serif; font-weight:800;
  font-size:3.5rem; line-height:1; color:var(--text);
  background:linear-gradient(135deg, var(--pink), var(--orange));
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
}
.bento-card--cyan .stat-num {
  background:linear-gradient(135deg, var(--cyan), var(--purple));
  -webkit-background-clip:text; background-clip:text;
}
.stat-sub { font-size:0.7rem; color:var(--muted); margin-top:0.5rem; }

/* Quote card */
.bento-card--quote {
  grid-column: span 2;
  background: linear-gradient(135deg, rgba(168,85,247,0.1) 0%, rgba(240,147,251,0.07) 100%);
  border-color: rgba(168,85,247,0.25);
  display:flex; flex-direction:column; justify-content:flex-end;
  min-height:140px;
}
.quote-mark {
  font-family:'Cormorant Garamond',serif; font-size:5rem; line-height:0.8;
  background:linear-gradient(135deg, var(--purple), var(--magenta));
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
}
.quote-text {
  font-family:'Syne',sans-serif; font-size:1.3rem; line-height:1.3;
  color:var(--muted);
}
.quote-text strong { color:var(--text); }

/* Status card */
.bento-card--status {
  grid-column: span 2;
  display:flex; align-items:center; gap:1.25rem;
  background: linear-gradient(135deg, rgba(67,233,123,0.1) 0%, rgba(56,249,215,0.06) 100%);
  border-color:rgba(67,233,123,0.25);
}
.status-dot-wrap { position:relative; width:20px; height:20px; flex-shrink:0; }
.sdot {
  position:absolute; inset:0; margin:auto;
  width:12px; height:12px; border-radius:50%; background:var(--green);
  animation: sdot-pulse 2s ease-in-out infinite;
}
.sdot-ring {
  position:absolute; inset:-4px;
  border-radius:50%; border:1.5px solid var(--green); opacity:0.3;
  animation: sdot-ring 2s ease-in-out infinite;
}
@keyframes sdot-pulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.15)} }
@keyframes sdot-ring  { 0%,100%{transform:scale(1);opacity:0.3} 50%{transform:scale(1.5);opacity:0} }
.status-tag { font-family:'Syne',sans-serif; font-weight:700; font-size:1.1rem; color:var(--green); display:block; }
.status-sub { font-size:0.72rem; color:var(--muted); margin-top:0.2rem; }

/* Location */
.bento-card--location {
  grid-column: span 1;
  display:flex; flex-direction:column; align-items:center; justify-content:center;
  gap:0.5rem; text-align:center;
  background: linear-gradient(135deg, rgba(255,217,61,0.1) 0%, rgba(255,154,68,0.07) 100%);
  border-color:rgba(255,217,61,0.25);
}
.location-flag { font-size:2.5rem; line-height:1; }
.location-name { font-family:'Syne',sans-serif; font-weight:700; font-size:0.95rem; color:var(--text); }

/* Stack tags */
.bento-card--stack {
  grid-column: span 3;
  background:linear-gradient(135deg, var(--surface2) 0%, rgba(240,147,251,0.05) 100%);
  border-color:rgba(240,147,251,0.15);
}
.stack-tags { display:flex; flex-wrap:wrap; gap:0.5rem; }
.stack-tag {
  padding:0.35em 0.8em; border-radius:999px;
  font-size:0.7rem; font-weight:600;
  background:var(--surface); border:1px solid var(--border);
  color:var(--muted); transition:all 0.25s;
}
.stack-tag:hover { border-color:var(--magenta); color:var(--magenta); background:rgba(240,147,251,0.08); }

/* ════════════════════════════════
   SKILLS / CRAFT
════════════════════════════════ */
.skills {
  padding: 6rem 0;
  border-top: 1px solid var(--border);
}
.skills__inner { max-width:1300px; margin:0 auto; padding:0 2.5rem; }

.craft-grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.25rem; margin-top: 3rem;
}
.craft-card {
  position:relative; padding:2rem;
  background:var(--surface); border:1px solid var(--border);
  border-radius:16px; overflow:hidden;
  transition:transform 0.3s, border-color 0.3s, box-shadow 0.3s;
}
.craft-card:hover {
  transform:translateY(-4px);
  border-color:var(--cc);
  box-shadow:0 0 0 1px var(--cc), 0 16px 40px rgba(0,0,0,0.3);
}
.craft-glow {
  position:absolute; inset:-50%;
  background:radial-gradient(circle, var(--cc) 0%, transparent 65%);
  opacity:0; transition:opacity 0.4s;
  pointer-events:none; z-index:0;
  filter:blur(30px);
}
.craft-card:hover .craft-glow { opacity:0.08; }
.craft-icon {
  font-size:2.2rem; margin-bottom:1rem; display:block;
  position:relative; z-index:1;
}
.craft-title {
  font-family:'Syne',sans-serif; font-weight:700; font-size:1.2rem;
  color:var(--text); margin-bottom:0.65rem; position:relative; z-index:1;
}
.craft-desc { font-size:0.82rem; line-height:1.7; color:var(--muted); position:relative; z-index:1; }

/* ════════════════════════════════
   CONTACT
════════════════════════════════ */
.contact {
  padding: 6rem 0;
  border-top: 1px solid var(--border);
  background: var(--surface);
  position:relative; overflow:hidden;
}
.contact::before {
  content:''; position:absolute; inset:0;
  background: radial-gradient(ellipse 60% 60% at 0% 100%, rgba(255,107,157,0.1) 0%, transparent 65%);
  pointer-events:none;
}
.contact__inner {
  max-width:1200px; margin:0 auto; padding:0 2.5rem;
  display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:start;
  position:relative; z-index:1;
}
.contact__body { font-size:1rem; line-height:1.8; color:var(--muted); margin:1rem 0 2rem; }
.contact__cta {
  display:inline-flex; align-items:center; gap:0.6rem;
  padding:1rem 2.5rem; border-radius:10px;
  background:linear-gradient(135deg, var(--pink), var(--orange));
  color:#fff; font-family:'Syne',sans-serif; font-weight:700; font-size:0.95rem;
  text-decoration:none; letter-spacing:0.04em;
  box-shadow:0 6px 24px rgba(255,107,157,0.35);
  transition:all 0.3s;
}
.contact__cta:hover { transform:translateY(-2px); box-shadow:0 10px 32px rgba(255,107,157,0.5); }

.contact__links { display:flex; flex-direction:column; gap:0.75rem; padding-top:5rem; }
.cl-item {
  display:flex; align-items:center; gap:1rem;
  padding:1rem 1.25rem; border-radius:12px;
  background:var(--bg); border:1px solid var(--border);
  text-decoration:none; color:var(--text);
  transition:all 0.3s cubic-bezier(0.16,1,0.3,1);
}
.cl-item:hover {
  transform:translateX(6px);
  border-color:var(--ic);
  box-shadow:0 0 0 1px var(--ic), 4px 4px 20px rgba(0,0,0,0.3);
  background:rgba(255,255,255,0.02);
}
.cl-emoji {
  width:36px; height:36px; flex-shrink:0; border-radius:8px;
  display:flex; align-items:center; justify-content:center;
  background:var(--ic); color:#fff; font-size:0.9rem; font-weight:700;
  opacity:0.85;
}
.cl-body { flex:1; display:flex; flex-direction:column; gap:0.1rem; }
.cl-label { font-size:0.6rem; letter-spacing:0.12em; text-transform:uppercase; color:var(--muted); }
.cl-val   { font-size:0.85rem; font-weight:600; }
.cl-arrow { opacity:0.25; transition:transform 0.25s, opacity 0.25s; }
.cl-item:hover .cl-arrow { transform:translate(3px,-3px); opacity:0.7; }

/* ── FOOTER ── */
.footer {
  display:flex; justify-content:space-between; align-items:center;
  padding:1.5rem 2.5rem;
  border-top:1px solid var(--border);
  font-size:0.78rem; color:var(--muted);
  background:var(--bg);
}
.footer__link { text-decoration:none; color:var(--pink); font-weight:600; transition:opacity 0.25s; }
.footer__link:hover { opacity:0.7; }
.footer__center { display:flex; flex-direction:column; align-items:center; gap:0.25rem; }
.footer__logo {
  font-family:'Syne',sans-serif; font-weight:700;
  background:linear-gradient(135deg,var(--pink),var(--cyan));
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
  font-size:0.95rem;
}

/* ── RESPONSIVE ── */
@media (max-width:1100px) {
  .hero { grid-template-columns:1fr; padding:8rem 2.5rem 4rem; }
  .hero__visual { order:-1; padding:2rem 0; }
  .hero__photo { width:260px; height:320px; }
  .float-card--a,.float-card--b { display:none; }
  .bento { grid-template-columns:repeat(4,1fr); }
  .bento-card--bio { grid-column:span 4; }
  .bento-card--langs { grid-column:span 2; }
  .contact__inner { grid-template-columns:1fr; gap:3rem; }
  .contact__links { padding-top:0; }
}
@media (max-width:768px) {
  .nav { padding:1rem 1.25rem; }
  .nav__links { display:none; }
  .hero { padding:7rem 1.25rem 4rem; }
  .hero__deco-num { display:none; }
  .bento { grid-template-columns:repeat(2,1fr); }
  .bento-card--bio { grid-column:span 2; flex-direction:column; }
  .bento-card--langs { grid-column:span 2; }
  .bento-card--stat { grid-column:span 1; }
  .bento-card--quote { grid-column:span 2; }
  .bento-card--status { grid-column:span 2; }
  .bento-card--stack { grid-column:span 2; }
  .proj { flex:0 0 300px; }
  .footer { flex-direction:column; gap:0.75rem; text-align:center; }
  .work__track { padding:0.5rem 1.25rem 2rem; }
}
@media (max-width:480px) {
  .hero__name-line--big { font-size:clamp(3.5rem,18vw,5rem); }
}

/* scrollbar */
:global(::-webkit-scrollbar)       { width:4px; }
:global(::-webkit-scrollbar-track) { background:transparent; }
:global(::-webkit-scrollbar-thumb) { background:rgba(255,107,157,0.35); border-radius:4px; }
</style>
