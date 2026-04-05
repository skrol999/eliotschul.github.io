# eliotschul.github.io
Landing page for my company Nine Live Music 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Eliot Schul — Nine Live Music</title>
  <meta name="description" content="Independent A&R and Music Strategy Consultant. Release strategy, writing camps, artist development." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Cormorant+Garamond:ital,wght@0,300;1,300&family=DM+Mono:wght@300;400&display=swap" rel="stylesheet" />
  <style>
    /* =====================================================
       EASY EDIT ZONE
       ===================================================== */
    :root {
      --red:      #c0170f;   /* main accent colour */
      --red-dk:   #8c0f09;   /* hover red */
      --black:    #0a0a0a;   /* page background */
      --white:    #f2ede8;   /* text / surfaces */
      --gray:     #181818;   /* card hover background */
      --muted:    #555555;   /* secondary text */
      --border:   rgba(242,237,232,0.1);
    }

    /* =====================================================
       BASE
       ===================================================== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Cormorant Garamond', serif;
      font-weight: 300;
      overflow-x: hidden;
    }
    a { color: inherit; text-decoration: none; }

    /* =====================================================
       NAV
       ===================================================== */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; justify-content: space-between; align-items: center;
      padding: 1.2rem 3rem;
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(14px);
      background: rgba(10,10,10,0.8);
    }
    .nav-logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1rem; letter-spacing: 0.2em;
    }
    /* LOGO: swap the span above for: <img src="logo.svg" alt="Nine Live Music" style="height:24px;"> */
    .nav-links { display: flex; gap: 2.5rem; list-style: none; }
    .nav-links a {
      font-family: 'DM Mono', monospace;
      font-size: 0.58rem; letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--muted); transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--white); }
    .nav-cta {
      font-family: 'DM Mono', monospace;
      font-size: 0.58rem; letter-spacing: 0.12em; text-transform: uppercase;
      background: var(--red); color: var(--white);
      padding: 0.45rem 1.2rem; transition: background 0.2s;
    }
    .nav-cta:hover { background: var(--red-dk); }

    /* =====================================================
       HERO
       ===================================================== */
    .hero {
      min-height: 100vh;
      display: grid; grid-template-columns: 1fr 1fr;
      position: relative;
    }
    .hero-line {
      position: absolute; top: 0; bottom: 0; left: 50%;
      width: 1px;
      background: linear-gradient(to bottom, transparent 8%, var(--red) 38%, var(--red) 62%, transparent 92%);
      opacity: 0.3;
    }
    .hero-left {
      display: flex; flex-direction: column; justify-content: flex-end;
      padding: 9rem 4rem 5rem;
    }
    .hero-eyebrow {
      font-family: 'DM Mono', monospace;
      font-size: 0.56rem; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--red); margin-bottom: 1.5rem;
      opacity: 0; animation: fadeUp 0.9s 0.2s forwards;
    }
    .hero-name {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(4.5rem, 9vw, 8rem);
      line-height: 0.88; letter-spacing: 0.02em;
      opacity: 0; animation: fadeUp 0.9s 0.38s forwards;
    }
    .hero-name .sur { color: var(--red); display: block; }
    .hero-right {
      display: flex; flex-direction: column; justify-content: flex-end;
      padding: 9rem 4rem 5rem;
      opacity: 0; animation: fadeUp 0.9s 0.56s forwards;
    }
    /* EDIT: hero description */
    .hero-desc {
      font-size: clamp(1rem, 1.55vw, 1.25rem);
      font-style: italic; line-height: 1.85;
      color: rgba(242,237,232,0.68); margin-bottom: 3rem;
    }
    /* EDIT: hero stats */
    .hero-stats {
      display: grid; grid-template-columns: repeat(3,1fr);
      border: 1px solid var(--border);
    }
    .h-stat {
      padding: 1.2rem 1rem;
      border-right: 1px solid var(--border);
      text-align: center;
    }
    .h-stat:last-child { border-right: none; }
    .h-stat-n {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2.3rem; color: var(--red);
      display: block; line-height: 1;
    }
    .h-stat-l {
      font-family: 'DM Mono', monospace;
      font-size: 0.5rem; letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--muted); margin-top: 0.3rem; display: block;
    }
    .scroll-hint {
      position: absolute; bottom: 2.5rem; left: 50%;
      transform: translateX(-50%);
      font-family: 'DM Mono', monospace;
      font-size: 0.52rem; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--muted);
      display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
    }
    .scroll-hint::after {
      content: ''; width: 1px; height: 36px;
      background: var(--red);
      animation: blink 1.7s infinite;
    }

    /* =====================================================
       SECTION SHARED
       ===================================================== */
    section { padding: 7rem 3rem; border-top: 1px solid var(--border); }
    .sec-head { display: flex; align-items: baseline; gap: 1.2rem; margin-bottom: 4rem; }
    .sec-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 3.5rem; color: var(--red); opacity: 0.18; line-height: 1;
    }
    .sec-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(2rem, 4.5vw, 3.6rem);
      letter-spacing: 0.04em; line-height: 1;
    }

    /* =====================================================
       SERVICES
       ===================================================== */
    .svc-grid {
      display: grid; grid-template-columns: repeat(3,1fr);
      border: 1px solid var(--border);
    }
    .svc-card {
      padding: 2.5rem 2rem;
      border-right: 1px solid var(--border);
      transition: background 0.3s; position: relative;
    }
    .svc-card:last-child { border-right: none; }
    .svc-card:hover { background: var(--gray); }
    .svc-card::before {
      content: ''; display: block;
      width: 1.6rem; height: 2px;
      background: var(--red); margin-bottom: 1.5rem;
    }
    .svc-n {
      font-family: 'DM Mono', monospace;
      font-size: 0.52rem; letter-spacing: 0.18em;
      color: var(--muted); margin-bottom: 0.85rem;
    }
    /* EDIT: service titles */
    .svc-t {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.3rem; letter-spacing: 0.06em;
      margin-bottom: 1rem; line-height: 1.15;
    }
    /* EDIT: service descriptions */
    .svc-b {
      font-size: 0.9rem; font-style: italic;
      line-height: 1.8; color: rgba(242,237,232,0.58);
    }

    /* =====================================================
       CREDENTIALS
       ===================================================== */
    .cred-grid {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 1px; background: var(--border);
    }
    .cred-item {
      background: var(--black);
      padding: 2.5rem;
      position: relative; overflow: hidden;
      transition: background 0.3s;
    }
    .cred-item:hover { background: var(--gray); }
    .cred-item::before {
      content: '';
      position: absolute; left: 0; top: 0; bottom: 0; width: 3px;
      background: var(--red);
      transform: scaleY(0); transform-origin: bottom;
      transition: transform 0.35s ease;
    }
    .cred-item:hover::before { transform: scaleY(1); }
    /* EDIT: credential company names */
    .cred-co {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.2rem; letter-spacing: 0.08em; margin-bottom: 0.3rem;
    }
    /* EDIT: roles */
    .cred-role {
      font-family: 'DM Mono', monospace;
      font-size: 0.55rem; letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--red); margin-bottom: 1rem;
    }
    /* EDIT: credential body text */
    .cred-b {
      font-size: 0.87rem; font-style: italic;
      line-height: 1.75; color: rgba(242,237,232,0.52);
    }

    /* =====================================================
       NETWORK
       ===================================================== */
    .net-inner {
      display: grid; grid-template-columns: 1fr 2fr;
      gap: 6rem; align-items: start;
    }
    /* EDIT: network text */
    .net-intro {
      font-size: clamp(0.95rem, 1.35vw, 1.2rem);
      font-style: italic; line-height: 1.9;
      color: rgba(242,237,232,0.62);
    }
    .cities { display: flex; flex-wrap: wrap; gap: 0.6rem; }
    /* EDIT: add/remove city tags */
    .city {
      font-family: 'DM Mono', monospace;
      font-size: 0.62rem; letter-spacing: 0.15em; text-transform: uppercase;
      border: 1px solid var(--border);
      padding: 0.45rem 1.15rem; color: var(--muted);
      transition: border-color 0.25s, color 0.25s; cursor: default;
    }
    .city:hover { border-color: var(--red); color: var(--white); }

    /* =====================================================
       CONTACT
       ===================================================== */
    #contact {
      background: var(--red);
      border-top: none;
      text-align: center; padding: 8rem 3rem;
    }
    .ct-eye {
      font-family: 'DM Mono', monospace;
      font-size: 0.58rem; letter-spacing: 0.25em; text-transform: uppercase;
      color: rgba(242,237,232,0.5); margin-bottom: 1.5rem;
    }
    /* EDIT: contact headline */
    .ct-head {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(3.5rem, 8vw, 7rem);
      letter-spacing: 0.03em; line-height: 0.9;
      color: var(--white); margin-bottom: 2rem;
    }
    /* EDIT: contact sub-text */
    .ct-sub {
      font-size: 1rem; font-style: italic;
      color: rgba(242,237,232,0.68);
      margin: 0 auto 3rem; max-width: 460px; line-height: 1.8;
    }
    /* EDIT: email address */
    .ct-email {
      display: inline-block;
      font-family: 'DM Mono', monospace;
      font-size: clamp(0.7rem, 1.3vw, 0.9rem); letter-spacing: 0.1em;
      color: var(--white);
      border-bottom: 1px solid rgba(242,237,232,0.4); padding-bottom: 0.2rem;
      transition: opacity 0.2s, border-color 0.2s;
    }
    .ct-email:hover { opacity: 0.7; border-color: var(--white); }
    .ct-links { display: flex; justify-content: center; gap: 2.5rem; margin-top: 2.5rem; }
    /* EDIT: social links */
    .ct-link {
      font-family: 'DM Mono', monospace;
      font-size: 0.58rem; letter-spacing: 0.15em; text-transform: uppercase;
      color: rgba(242,237,232,0.45); transition: color 0.2s;
    }
    .ct-link:hover { color: var(--white); }

    /* =====================================================
       FOOTER — EDIT: year + location
       ===================================================== */
    footer {
      padding: 1.2rem 3rem;
      border-top: 1px solid var(--border);
      display: flex; justify-content: space-between; align-items: center;
    }
    .ft {
      font-family: 'DM Mono', monospace;
      font-size: 0.56rem; letter-spacing: 0.12em; text-transform: uppercase;
      color: var(--muted);
    }

    /* =====================================================
       ANIMATIONS
       ===================================================== */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes blink {
      0%,100% { opacity: 0.25; } 50% { opacity: 1; }
    }
    .reveal {
      opacity: 0; transform: translateY(26px);
      transition: opacity 0.75s ease, transform 0.75s ease;
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    /* =====================================================
       RESPONSIVE
       ===================================================== */
    @media (max-width: 860px) {
      nav { padding: 1rem 1.5rem; }
      .nav-links { display: none; }
      .hero { grid-template-columns: 1fr; }
      .hero-line { display: none; }
      .hero-left { padding: 8rem 1.5rem 2rem; }
      .hero-right { padding: 2rem 1.5rem 5rem; }
      section { padding: 4.5rem 1.5rem; }
      .svc-grid { grid-template-columns: 1fr; }
      .svc-card { border-right: none; border-bottom: 1px solid var(--border); }
      .svc-card:last-child { border-bottom: none; }
      .cred-grid { grid-template-columns: 1fr; }
      .net-inner { grid-template-columns: 1fr; gap: 2.5rem; }
      footer { flex-direction: column; gap: 0.4rem; text-align: center; }
    }
  </style>
</head>
<body>

  <!-- ======================== NAV ======================== -->
  <nav>
    <!-- LOGO: replace with <img src="logo.svg" alt="Nine Live Music" style="height:24px;"> once ready -->
    <span class="nav-logo">Nine Live Music</span>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#credentials">Work</a></li>
      <li><a href="#network">Network</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <!-- EDIT: mailto link -->
    <a href="mailto:pro.eliots@gmail.com" class="nav-cta">Get in touch</a>
  </nav>

  <!-- ======================== HERO ======================== -->
  <section class="hero" id="home">
    <div class="hero-line"></div>

    <div class="hero-left">
      <!-- EDIT: eyebrow -->
      <p class="hero-eyebrow">Independent A&amp;R &amp; Music Strategy</p>
      <!-- EDIT: your name -->
      <h1 class="hero-name">Eliot<span class="sur">Schul</span></h1>
    </div>

    <div class="hero-right">
      <!-- EDIT: hero description -->
      <p class="hero-desc">
        I help labels, publishers, and management companies build smarter release strategies,
        run high-output creative camps, and develop artists with the operational rigour to back it up.
        Cross-disciplinary. International. No overhead.
      </p>
      <!-- EDIT: stats -->
      <div class="hero-stats">
        <div class="h-stat">
          <span class="h-stat-n">50+</span>
          <span class="h-stat-l">Camp participants</span>
        </div>
        <div class="h-stat">
          <span class="h-stat-n">85+</span>
          <span class="h-stat-l">Shows managed</span>
        </div>
        <div class="h-stat">
          <span class="h-stat-n">8</span>
          <span class="h-stat-l">Showcases produced</span>
        </div>
      </div>
    </div>

    <div class="scroll-hint">Scroll</div>
  </section>

  <!-- ======================== SERVICES ======================== -->
  <section id="services">
    <div class="sec-head reveal">
      <span class="sec-num">01</span>
      <h2 class="sec-title">What I Do</h2>
    </div>
    <div class="svc-grid reveal">
      <!-- EDIT: service 1 -->
      <div class="svc-card">
        <p class="svc-n">01 / 03</p>
        <h3 class="svc-t">Release Strategy &amp; Campaign Narrative</h3>
        <p class="svc-b">Full rollout architecture — timeline, narrative, activations, and cross-platform strategy built to maximise impact from day one.</p>
      </div>
      <!-- EDIT: service 2 -->
      <div class="svc-card">
        <p class="svc-n">02 / 03</p>
        <h3 class="svc-t">Writing Camp Production &amp; A&amp;R Direction</h3>
        <p class="svc-b">End-to-end camp logistics with A&amp;R creative curation — room pairing, session flow, and quality control. Internationally sourced talent.</p>
      </div>
      <!-- EDIT: service 3 -->
      <div class="svc-card">
        <p class="svc-n">03 / 03</p>
        <h3 class="svc-t">Artist Development &amp; Fractional Operations</h3>
        <p class="svc-b">Embedded strategic support for labels or managers who need a part-time head of A&amp;R or artist development without the full-time overhead.</p>
      </div>
    </div>
  </section>

  <!-- ======================== CREDENTIALS ======================== -->
  <section id="credentials">
    <div class="sec-head reveal">
      <span class="sec-num">02</span>
      <h2 class="sec-title">Track Record</h2>
    </div>
    <div class="cred-grid reveal">
      <!-- EDIT: credential blocks -->
      <div class="cred-item">
        <p class="cred-co">31 East / Universal Music Canada</p>
        <p class="cred-role">Head of Publishing &amp; Label Manager</p>
        <p class="cred-b">Led A&amp;R, label operations, marketing strategy, talent scouting, and international creative partnerships for a UMC co-signed independent across Canada, the US, and Europe.</p>
      </div>
      <div class="cred-item">
        <p class="cred-co">Five Oh — Brussels</p>
        <p class="cred-role">PR &amp; Release Strategy</p>
        <p class="cred-b">Campaigns for Angèle, Folamour, Lous &amp; the Yakuza, Gazo, Polo &amp; Pan, The Blaze, YellowStraps, and Clara Luciani at one of Europe's most respected independent agencies.</p>
      </div>
      <div class="cred-item">
        <p class="cred-co">RTOPIA</p>
        <p class="cred-role">Founder &amp; Director</p>
        <p class="cred-b">Built a Montreal-based industry showcase movement — 8 events directly connecting emerging artists with label executives, publishers, and managers.</p>
      </div>
      <div class="cred-item">
        <p class="cred-co">L'Équipe Spectra</p>
        <p class="cred-role">Logistics Manager</p>
        <p class="cred-b">Artist and backstage logistics for festivals with 2M+ annual attendees — Jazz de Montréal, Les Francos, Just for Laughs. 350+ shows across 20+ sites per edition.</p>
      </div>
    </div>
  </section>

  <!-- ======================== NETWORK ======================== -->
  <section id="network">
    <div class="sec-head reveal">
      <span class="sec-num">03</span>
      <h2 class="sec-title">Network</h2>
    </div>
    <div class="net-inner reveal">
      <!-- EDIT: network paragraph -->
      <p class="net-intro">
        An international network of creatives and executives — writers, producers,
        A&amp;Rs, and operators across seven cities and three continents.
        Project-based or retainer, remote or on the ground.
      </p>
      <!-- EDIT: add/remove cities -->
      <div class="cities">
        <span class="city">Toronto</span>
        <span class="city">Montreal</span>
        <span class="city">London</span>
        <span class="city">Paris</span>
        <span class="city">Stockholm</span>
        <span class="city">Lagos</span>
        <span class="city">Brussels</span>
        <span class="city">New York</span>
        <span class="city">Los Angeles</span>
      </div>
    </div>
  </section>

  <!-- ======================== CONTACT ======================== -->
  <section id="contact">
    <p class="ct-eye">Let's work together</p>
    <!-- EDIT: contact headline -->
    <h2 class="ct-head">Got a project<br>in mind?</h2>
    <!-- EDIT: contact sub -->
    <p class="ct-sub">I work with a select number of labels, publishers, and management companies. Project-based or retainer — reach out and let's talk.</p>
    <!-- EDIT: email -->
    <a href="mailto:pro.eliots@gmail.com" class="ct-email">pro.eliots@gmail.com</a>
    <!-- EDIT: links -->
    <div class="ct-links">
      <a href="https://eliotmusic.com" class="ct-link" target="_blank">eliotmusic.com</a>
      <a href="https://instagram.com/eliot.s_" class="ct-link" target="_blank">@eliot.s_</a>
    </div>
  </section>

  <!-- ======================== FOOTER ======================== -->
  <!-- EDIT: year + location -->
  <footer>
    <span class="ft">© 2025 Eliot Schul — Nine Live Music</span>
    <span class="ft">Toronto, Canada &nbsp;·&nbsp; Available internationally</span>
  </footer>

  <script>
    // Scroll reveal — no edits needed
    const els = document.querySelectorAll('.reveal');
    const obs = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
    }, { threshold: 0.08 });
    els.forEach(el => obs.observe(el));
  </script>

</body>
</html>
