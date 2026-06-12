<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ferrencya Audina Rudianissa — Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600&family=Cormorant+Garamond:ital,wght@0,300;0,600;1,300&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --black: #0a0a0a;
    --dark: #111111;
    --card: #161616;
    --border: rgba(255,255,255,0.08);
    --white: #f5f0eb;
    --muted: rgba(245,240,235,0.45);
    --accent: #c8a97e;
    --accent2: #7ecac8;
    --red: #c87e7e;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--white);
    font-family: 'Inter', sans-serif;
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── CURSOR ── */
  .cursor {
    position: fixed;
    width: 8px; height: 8px;
    background: var(--accent);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.15s ease;
    transform: translate(-50%, -50%);
  }
  .cursor-ring {
    position: fixed;
    width: 32px; height: 32px;
    border: 1px solid rgba(200,169,126,0.5);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transition: transform 0.4s ease, width 0.3s, height 0.3s;
    transform: translate(-50%, -50%);
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; justify-content: space-between; align-items: center;
    padding: 1.5rem 3rem;
    transition: background 0.4s, backdrop-filter 0.4s;
  }
  nav.scrolled {
    background: rgba(10,10,10,0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    letter-spacing: 0.1em;
    color: var(--white);
    text-decoration: none;
  }
  .nav-logo span { color: var(--accent); }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    text-decoration: none;
    color: var(--muted);
    font-size: 0.78rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--accent); }
  .nav-menu { display: none; background: none; border: none; cursor: pointer; padding: 4px; }
  .nav-menu span {
    display: block; width: 24px; height: 1px;
    background: var(--white); margin: 5px 0;
    transition: all 0.3s;
  }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: flex-end;
    padding: 0 3rem 5rem;
    position: relative;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      linear-gradient(to bottom, transparent 30%, rgba(10,10,10,0.7) 70%, var(--black) 100%),
      linear-gradient(135deg, #0d1117 0%, #1a1008 40%, #0d1117 100%);
  }
  .hero-grain {
    position: absolute; inset: 0; opacity: 0.03;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='1'/%3E%3C/svg%3E");
  }
  .hero-eyebrow {
    position: relative;
    font-size: 0.72rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 1.2rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.3s forwards;
  }
  .hero-name {
    position: relative;
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(4rem, 12vw, 11rem);
    line-height: 0.9;
    letter-spacing: 0.02em;
    opacity: 0;
    animation: fadeUp 0.9s 0.5s forwards;
  }
  .hero-name em {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-weight: 300;
    color: var(--accent);
  }
  .hero-sub {
    position: relative;
    margin-top: 1.5rem;
    display: flex; align-items: center; gap: 2rem;
    opacity: 0;
    animation: fadeUp 0.9s 0.7s forwards;
  }
  .hero-sub p {
    font-size: 0.9rem;
    color: var(--muted);
    max-width: 340px;
  }
  .hero-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 1rem; }
  .tag {
    font-size: 0.68rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    border: 1px solid var(--border);
    padding: 0.3rem 0.8rem;
    border-radius: 100px;
    color: var(--muted);
  }
  .hero-scroll {
    position: absolute; bottom: 2rem; right: 3rem;
    display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
    opacity: 0; animation: fadeIn 1s 1.2s forwards;
  }
  .hero-scroll span {
    font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--muted);
    writing-mode: vertical-rl;
  }
  .scroll-line {
    width: 1px; height: 60px;
    background: linear-gradient(to bottom, var(--accent), transparent);
    animation: scrollPulse 2s infinite;
  }

  /* ── SECTIONS ── */
  section { padding: 8rem 3rem; }
  .section-label {
    font-size: 0.68rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 0.75rem;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 7vw, 6rem);
    line-height: 1;
    letter-spacing: 0.02em;
  }
  .divider {
    width: 3rem; height: 1px;
    background: var(--accent);
    margin: 2rem 0;
  }

  /* ── ABOUT ── */
  #about { background: var(--dark); }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    margin-top: 4rem;
    align-items: center;
  }
  .about-text p {
    color: var(--muted);
    font-size: 1rem;
    margin-bottom: 1.2rem;
  }
  .about-text p strong { color: var(--white); font-weight: 500; }
  .about-img-wrap {
    position: relative;
  }
  .about-img-frame {
    width: 100%; aspect-ratio: 3/4;
    background: var(--card);
    border: 1px solid var(--border);
    overflow: hidden;
    position: relative;
  }
  .about-img-frame::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(200,169,126,0.1), transparent);
    z-index: 1;
  }
  .img-placeholder {
    width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1rem;
    color: var(--muted);
    flex-direction: column; gap: 0.5rem;
  }
  .img-placeholder svg { opacity: 0.3; }
  .about-accent {
    position: absolute;
    top: -1.5rem; right: -1.5rem;
    width: 60%;
    aspect-ratio: 1;
    border: 1px solid rgba(200,169,126,0.2);
    z-index: -1;
  }
  .stats-row {
    display: flex; gap: 3rem; margin-top: 2.5rem;
  }
  .stat-item {}
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.5rem;
    color: var(--accent);
    letter-spacing: 0.05em;
    line-height: 1;
  }
  .stat-label {
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
    margin-top: 0.25rem;
  }

  /* ── EXPERIENCE ── */
  #experience { background: var(--black); }
  .exp-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5px;
    margin-top: 4rem;
    background: var(--border);
    border: 1px solid var(--border);
  }
  .exp-card {
    background: var(--black);
    padding: 2.5rem;
    position: relative;
    overflow: hidden;
    transition: background 0.3s;
    cursor: default;
  }
  .exp-card::before {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0; height: 2px;
    background: var(--accent);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s ease;
  }
  .exp-card:hover { background: var(--card); }
  .exp-card:hover::before { transform: scaleX(1); }
  .exp-icon {
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
    display: block;
  }
  .exp-card h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.8rem;
    letter-spacing: 0.05em;
    margin-bottom: 0.5rem;
    line-height: 1.1;
  }
  .exp-year {
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 1rem;
  }
  .exp-card p {
    font-size: 0.88rem;
    color: var(--muted);
    line-height: 1.7;
  }

  /* ── GALLERY ── */
  #gallery { background: var(--dark); }
  .gallery-intro {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 3rem;
  }
  .gallery-masonry {
    columns: 3;
    column-gap: 1.5px;
    background: var(--border);
    border: 1px solid var(--border);
  }
  .gallery-item {
    break-inside: avoid;
    margin-bottom: 1.5px;
    background: var(--card);
    aspect-ratio: var(--ratio, 1);
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
    position: relative;
    transition: opacity 0.3s;
  }
  .gallery-item:hover { opacity: 0.8; }
  .gallery-item:nth-child(2) { --ratio: 3/4; }
  .gallery-item:nth-child(3) { --ratio: 4/3; }
  .gallery-item:nth-child(5) { --ratio: 2/3; }
  .gallery-item:nth-child(7) { --ratio: 3/2; }
  .gallery-label {
    position: absolute; bottom: 0; left: 0; right: 0;
    padding: 1.5rem 1rem 0.8rem;
    background: linear-gradient(to top, rgba(0,0,0,0.7), transparent);
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--white);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .gallery-item:hover .gallery-label { opacity: 1; }
  .gallery-ph {
    width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.72rem; color: var(--muted);
    letter-spacing: 0.1em;
  }

  /* ── CONTACT ── */
  #contact {
    background: var(--black);
    min-height: 70vh;
    display: flex; flex-direction: column; justify-content: center;
    text-align: center;
  }
  .contact-inner { max-width: 700px; margin: 0 auto; }
  .contact-big {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3.5rem, 9vw, 8rem);
    line-height: 0.95;
    letter-spacing: 0.02em;
    margin-bottom: 2rem;
  }
  .contact-big em {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    color: var(--accent);
  }
  .contact-links {
    display: flex; justify-content: center; gap: 2rem;
    flex-wrap: wrap; margin-top: 2.5rem;
  }
  .contact-link {
    display: inline-flex; align-items: center; gap: 0.5rem;
    font-size: 0.78rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0.25rem;
    transition: color 0.3s, border-color 0.3s;
  }
  .contact-link:hover { color: var(--accent); border-color: var(--accent); }

  /* ── FOOTER ── */
  footer {
    padding: 2rem 3rem;
    border-top: 1px solid var(--border);
    display: flex; justify-content: space-between; align-items: center;
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    color: var(--muted);
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; } to { opacity: 1; }
  }
  @keyframes scrollPulse {
    0%, 100% { opacity: 1; } 50% { opacity: 0.3; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  /* ── MOBILE MENU ── */
  .mobile-menu {
    display: none;
    position: fixed; inset: 0;
    background: rgba(10,10,10,0.97);
    z-index: 200;
    flex-direction: column; justify-content: center; align-items: center; gap: 2.5rem;
  }
  .mobile-menu.open { display: flex; }
  .mobile-menu a {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3rem;
    letter-spacing: 0.1em;
    text-decoration: none;
    color: var(--white);
    transition: color 0.3s;
  }
  .mobile-menu a:hover { color: var(--accent); }
  .menu-close {
    position: absolute; top: 1.5rem; right: 3rem;
    background: none; border: none; cursor: pointer;
    color: var(--white); font-size: 2rem; line-height: 1;
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    nav { padding: 1.25rem 1.5rem; }
    .nav-links { display: none; }
    .nav-menu { display: block; }
    #hero { padding: 0 1.5rem 4rem; }
    section { padding: 5rem 1.5rem; }
    .about-grid { grid-template-columns: 1fr; gap: 3rem; }
    .about-img-wrap { max-width: 340px; }
    .gallery-masonry { columns: 2; }
    footer { flex-direction: column; gap: 0.75rem; text-align: center; }
    .gallery-intro { flex-direction: column; align-items: flex-start; gap: 1rem; }
    .hero-scroll { display: none; }
    .stats-row { gap: 2rem; }
  }
  @media (max-width: 560px) {
    .gallery-masonry { columns: 1; }
    .exp-grid { grid-template-columns: 1fr; }
    .hero-name { font-size: clamp(3rem, 16vw, 5rem); }
    .contact-links { flex-direction: column; align-items: center; }
  }
</style>
</head>
<body>

<!-- CURSOR -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursor-ring"></div>

<!-- NAV -->
<nav id="navbar">
  <a href="#hero" class="nav-logo">F<span>.</span>AR</a>
  <ul class="nav-links">
    <li><a href="#about">Tentang</a></li>
    <li><a href="#experience">Pengalaman</a></li>
    <li><a href="#gallery">Galeri</a></li>
    <li><a href="#contact">Kontak</a></li>
  </ul>
  <button class="nav-menu" id="menuBtn" aria-label="Buka menu">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <button class="menu-close" id="menuClose">✕</button>
  <a href="#about" onclick="closeMobileMenu()">Tentang</a>
  <a href="#experience" onclick="closeMobileMenu()">Pengalaman</a>
  <a href="#gallery" onclick="closeMobileMenu()">Galeri</a>
  <a href="#contact" onclick="closeMobileMenu()">Kontak</a>
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grain"></div>
  <p class="hero-eyebrow">Portofolio · 2025–2026</p>
  <h1 class="hero-name">
    Ferrencya<br><em>Audina</em><br>Rudianissa
  </h1>
  <div class="hero-sub">
    <div>
      <p>Mahasiswi FILKOM UB — aktif di dunia performance, e-sport, modeling, & organisasi kampus.</p>
      <div class="hero-tags">
        <span class="tag">Idol Performance</span>
        <span class="tag">Model & Cosplay</span>
        <span class="tag">E-Sport</span>
        <span class="tag">BEM FILKOM</span>
        <span class="tag">Brand Ambassador</span>
      </div>
    </div>
  </div>
  <div class="hero-scroll">
    <span>Scroll</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div class="about-text">
      <p class="section-label reveal">Tentang Saya</p>
      <h2 class="section-title reveal reveal-delay-1">Halo, Aku <em style="font-family:'Cormorant Garamond',serif;font-style:italic;color:var(--accent)">Ferren</em></h2>
      <div class="divider reveal reveal-delay-2"></div>
      <p class="reveal reveal-delay-2">
        Pribadi yang <strong>aktif, kreatif, dan senang mencoba hal baru</strong> melalui berbagai kegiatan organisasi maupun komunitas.
      </p>
      <p class="reveal reveal-delay-3">
        Pengalaman di bidang e-sport, paskibra, BEM FILKOM, modeling, cosplay, dan idol performance membantu aku berkembang dalam <strong>kerja sama tim, komunikasi, disiplin, serta rasa percaya diri</strong>.
      </p>
      <p class="reveal reveal-delay-4">
        Aku percaya bahwa setiap pengalaman membentuk karakter. Melalui berbagai peran yang aku jalani, aku belajar beradaptasi, bekerja profesional, dan berkontribusi positif di setiap lingkungan.
      </p>
      <div class="stats-row reveal reveal-delay-4">
        <div class="stat-item">
          <div class="stat-num">3+</div>
          <div class="stat-label">Tahun Aktif</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">5+</div>
          <div class="stat-label">Bidang Kegiatan</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">2025</div>
          <div class="stat-label">Brand Ambassador</div>
        </div>
      </div>
    </div>
    <div class="about-img-wrap reveal reveal-delay-2">
      <div class="about-img-frame">
        <div class="img-placeholder">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
            <circle cx="12" cy="8" r="4"/><path d="M4 20c0-4 3.6-7 8-7s8 3 8 7"/>
          </svg>
          <span>Ferrencya Audina R.</span>
        </div>
      </div>
      <div class="about-accent"></div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <p class="section-label reveal">Perjalanan</p>
  <h2 class="section-title reveal reveal-delay-1">Pengalaman</h2>
  <div class="divider reveal reveal-delay-2"></div>

  <div class="exp-grid">
    <div class="exp-card reveal">
      <span class="exp-icon">🎤</span>
      <h3>Idol Performance</h3>
      <p class="exp-year">Aminus Malang · 2023–Sekarang</p>
      <p>Aktif sebagai member idol community Aminus Malang. Terlibat dalam berbagai kegiatan performance dan event komunitas kreatif. Meningkatkan kepercayaan diri dan kemampuan tampil di depan publik.</p>
    </div>
    <div class="exp-card reveal reveal-delay-1">
      <span class="exp-icon">🏛️</span>
      <h3>SGE FILKOM UB</h3>
      <p class="exp-year">BEM FILKOM UB · 2026</p>
      <p>Staf 2026 dari BEM FILKOM, terlibat dalam berbagai kegiatan organisasi dan kepanitiaan. Mengembangkan kemampuan kerja sama tim, komunikasi, dan kepemimpinan di lingkungan kampus.</p>
    </div>
    <div class="exp-card reveal reveal-delay-2">
      <span class="exp-icon">🎭</span>
      <h3>Model & Cosplay</h3>
      <p class="exp-year">2023–Sekarang</p>
      <p>Model dan cosplayer sejak duduk di bangku SMA tahun 2023. Mengembangkan kemampuan berpenampilan profesional, ekspresi diri, dan kolaborasi kreatif bersama komunitas.</p>
    </div>
    <div class="exp-card reveal reveal-delay-3">
      <span class="exp-icon">🎮</span>
      <h3>E-Sport</h3>
      <p class="exp-year">ESI Kota Kediri · 2023–Sekarang</p>
      <p>Panitia tournament e-sport divisi Mobile Legend sebagai koordinator lapangan. Kini berada di pengurus inti ESI Kota Kediri, sekaligus aktif sebagai peserta tournament.</p>
    </div>
    <div class="exp-card reveal reveal-delay-1">
      <span class="exp-icon">⭐</span>
      <h3>Brand Ambassador</h3>
      <p class="exp-year">Artropolis FILKOM UB · Oktober 2025</p>
      <p>Brand Ambassador pada acara Artropolis 2025 dengan tema "Reimagining Creativity: The Symbiosis of Art and Digital Innovation" oleh BEM FILKOM Universitas Brawijaya.</p>
    </div>
    <div class="exp-card reveal reveal-delay-2">
      <span class="exp-icon">🚩</span>
      <h3>Paskibra</h3>
      <p class="exp-year">2022–2023</p>
      <p>Anggota aktif Paskibra yang membentuk kedisiplinan tinggi, ketahanan fisik, rasa nasionalisme, serta kemampuan bekerja dalam tim dengan penuh tanggung jawab dan dedikasi.</p>
    </div>
  </div>
</section>

<!-- GALLERY -->
<section id="gallery">
  <div class="gallery-intro">
    <div>
      <p class="section-label reveal">Momen</p>
      <h2 class="section-title reveal reveal-delay-1">Galeri</h2>
    </div>
    <p class="reveal" style="color:var(--muted);font-size:0.85rem;max-width:250px;text-align:right;">
      Setiap gambar menyimpan cerita dan pengalaman berharga
    </p>
  </div>

  <div class="gallery-masonry reveal">
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #1a1010, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">IDOL PERFORMANCE</span>
      </div>
      <div class="gallery-label">Idol Performance</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #101a10, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">MODELING</span>
      </div>
      <div class="gallery-label">Modeling Session</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #10101a, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">SGE FILKOM</span>
      </div>
      <div class="gallery-label">SGE FILKOM UB</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #1a100d, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">COSPLAY</span>
      </div>
      <div class="gallery-label">Cosplay</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #0d1a15, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">E-SPORT</span>
      </div>
      <div class="gallery-label">E-Sport Tournament</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #1a0d15, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">BRAND AMBASSADOR</span>
      </div>
      <div class="gallery-label">Brand Ambassador</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #101510, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">PASKIBRA</span>
      </div>
      <div class="gallery-label">Paskibra</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #150d10, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">ARTROPOLIS</span>
      </div>
      <div class="gallery-label">Artropolis 2025</div>
    </div>
    <div class="gallery-item">
      <div class="gallery-ph" style="background: linear-gradient(135deg, #0d1015, #0d0d0d);">
        <span style="font-size:0.68rem;letter-spacing:0.15em;color:var(--muted)">KOMUNITAS</span>
      </div>
      <div class="gallery-label">Kegiatan Komunitas</div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <p class="section-label reveal">Hubungi Aku</p>
    <h2 class="contact-big reveal reveal-delay-1">
      Let's<br><em>Connect</em>
    </h2>
    <p class="reveal reveal-delay-2" style="color:var(--muted);font-size:0.95rem;max-width:420px;margin:0 auto;">
      Terbuka untuk kolaborasi, project kreatif, atau sekadar ngobrol tentang dunia performance dan komunitas.
    </p>
    <div class="contact-links reveal reveal-delay-3">
      <a class="contact-link" href="https://instagram.com/aiichiroryuuren" target="_blank">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="0.5" fill="currentColor"/></svg>
        @aiichiroryuuren
      </a>
      <a class="contact-link" href="https://tiktok.com/@aiixian" target="_blank">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M19.59 6.69a4.83 4.83 0 01-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 01-2.88 2.5 2.89 2.89 0 01-2.89-2.89 2.89 2.89 0 012.89-2.89c.28 0 .54.04.79.1V9.01a6.33 6.33 0 00-.79-.05 6.34 6.34 0 00-6.34 6.34 6.34 6.34 0 006.34 6.34 6.34 6.34 0 006.33-6.34V8.69a8.14 8.14 0 004.77 1.53V6.77a4.85 4.85 0 01-1-.08z"/></svg>
        @aiixian
      </a>
      <a class="contact-link" href="mailto:ferrencya@example.com">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 4l10 9 10-9"/></svg>
        Email Aku
      </a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>© 2026 Ferrencya Audina Rudianissa</span>
  <span style="letter-spacing:0.2em;">FILKOM · UNIVERSITAS BRAWIJAYA</span>
</footer>

<script>
  // Cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursor-ring');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    cursor.style.left = mx + 'px';
    cursor.style.top = my + 'px';
  });
  function animateRing() {
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    ring.style.left = rx + 'px';
    ring.style.top = ry + 'px';
    requestAnimationFrame(animateRing);
  }
  animateRing();
  document.querySelectorAll('a, button, .exp-card').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.transform = 'translate(-50%, -50%) scale(2.5)';
      ring.style.width = '48px'; ring.style.height = '48px';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.transform = 'translate(-50%, -50%) scale(1)';
      ring.style.width = '32px'; ring.style.height = '32px';
    });
  });

  // Nav scroll
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 50);
  });

  // Mobile menu
  document.getElementById('menuBtn').addEventListener('click', () => {
    document.getElementById('mobileMenu').classList.add('open');
  });
  document.getElementById('menuClose').addEventListener('click', () => {
    document.getElementById('mobileMenu').classList.remove('open');
  });
  function closeMobileMenu() {
    document.getElementById('mobileMenu').classList.remove('open');
  }

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) { e.target.classList.add('visible'); }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -60px 0px' });
  reveals.forEach(el => observer.observe(el));

  // Smooth scroll for nav links
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const target = document.querySelector(a.getAttribute('href'));
      if (target) { e.preventDefault(); target.scrollIntoView({ behavior: 'smooth' }); }
    });
  });
</script>
</body>
</html>
