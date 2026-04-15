<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>VËIL — Modern Clothing</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Raleway:wght@200;300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream: #f4f0e8;
      --charcoal: #1a1a1a;
      --warm-mid: #8a7968;
      --accent: #c9a96e;
      --light-border: rgba(138,121,104,0.2);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--cream);
      color: var(--charcoal);
      font-family: 'Raleway', sans-serif;
      font-weight: 300;
      overflow-x: hidden;
      cursor: none;
    }

    /* Custom cursor */
    .cursor {
      position: fixed; top: 0; left: 0;
      width: 10px; height: 10px;
      background: var(--charcoal);
      border-radius: 50%;
      pointer-events: none;
      z-index: 9999;
      transition: transform 0.15s ease, background 0.2s;
      transform: translate(-50%, -50%);
    }
    .cursor-ring {
      position: fixed; top: 0; left: 0;
      width: 36px; height: 36px;
      border: 1px solid var(--accent);
      border-radius: 50%;
      pointer-events: none;
      z-index: 9998;
      transition: transform 0.35s ease, width 0.3s, height 0.3s, opacity 0.3s;
      transform: translate(-50%, -50%);
    }

    /* Nav */
    nav {
      position: fixed; top: 0; left: 0; right: 0;
      display: flex; justify-content: space-between; align-items: center;
      padding: 28px 60px;
      z-index: 100;
      mix-blend-mode: multiply;
    }
    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 26px; font-weight: 300; letter-spacing: 0.3em;
      color: var(--charcoal); text-decoration: none;
      text-transform: uppercase;
    }
    .nav-links { display: flex; gap: 40px; list-style: none; }
    .nav-links a {
      font-size: 11px; letter-spacing: 0.2em; text-transform: uppercase;
      color: var(--charcoal); text-decoration: none;
      position: relative; padding-bottom: 3px;
    }
    .nav-links a::after {
      content: ''; position: absolute; bottom: 0; left: 0;
      width: 0; height: 1px; background: var(--accent);
      transition: width 0.4s ease;
    }
    .nav-links a:hover::after { width: 100%; }
    .nav-icons { display: flex; gap: 22px; align-items: center; }
    .nav-icons svg { width: 20px; height: 20px; stroke: var(--charcoal); fill: none; stroke-width: 1.5; cursor: none; transition: stroke 0.2s; }
    .nav-icons svg:hover { stroke: var(--accent); }

    /* Hero */
    .hero {
      height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      overflow: hidden;
    }
    .hero-left {
      display: flex; flex-direction: column; justify-content: flex-end;
      padding: 80px 60px;
      background: var(--charcoal);
      position: relative; overflow: hidden;
    }
    .hero-left-bg {
      position: absolute; inset: 0;
      background: linear-gradient(160deg, #2c2520 0%, #1a1a1a 60%);
    }
    .hero-grain {
      position: absolute; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.06'/%3E%3C/svg%3E");
      opacity: 0.4;
    }
    .hero-label {
      position: relative;
      font-size: 10px; letter-spacing: 0.35em; text-transform: uppercase;
      color: var(--accent); margin-bottom: 24px;
      opacity: 0; animation: fadeUp 1s 0.3s forwards;
    }
    .hero-title {
      position: relative;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(64px, 7vw, 96px);
      font-weight: 300; line-height: 1.0;
      color: var(--cream);
      opacity: 0; animation: fadeUp 1s 0.5s forwards;
    }
    .hero-title em { font-style: italic; color: var(--accent); }
    .hero-sub {
      position: relative;
      margin-top: 28px; max-width: 340px;
      font-size: 13px; line-height: 1.9; color: rgba(244,240,232,0.55);
      opacity: 0; animation: fadeUp 1s 0.7s forwards;
    }
    .hero-cta {
      position: relative;
      display: inline-flex; align-items: center; gap: 14px;
      margin-top: 48px;
      font-size: 11px; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--cream); text-decoration: none;
      opacity: 0; animation: fadeUp 1s 0.9s forwards;
    }
    .hero-cta-line {
      width: 48px; height: 1px; background: var(--accent);
      transition: width 0.4s ease;
    }
    .hero-cta:hover .hero-cta-line { width: 80px; }

    .hero-right {
      position: relative; overflow: hidden;
      background: #e8e2d8;
    }
    .hero-img-placeholder {
      position: absolute; inset: 0;
      background: linear-gradient(180deg, #d4cdc0 0%, #b8ae9f 100%);
      display: flex; align-items: center; justify-content: center;
    }
    .hero-mannequin {
      font-family: 'Cormorant Garamond', serif;
      font-size: 200px; color: rgba(255,255,255,0.15);
      font-weight: 300; user-select: none;
      animation: float 6s ease-in-out infinite;
    }
    .hero-tag {
      position: absolute; bottom: 48px; right: 48px;
      display: flex; flex-direction: column; align-items: flex-end; gap: 6px;
    }
    .hero-tag span:first-child {
      font-size: 10px; letter-spacing: 0.3em; text-transform: uppercase; color: var(--warm-mid);
    }
    .hero-tag span:last-child {
      font-family: 'Cormorant Garamond', serif;
      font-size: 22px; font-weight: 400; color: var(--charcoal);
    }
    .hero-number {
      position: absolute; top: 40px; left: 40px;
      font-size: 11px; letter-spacing: 0.2em; color: var(--warm-mid);
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50%       { transform: translateY(-20px); }
    }

    /* Marquee */
    .marquee-wrap {
      background: var(--charcoal);
      padding: 16px 0; overflow: hidden;
      border-top: 1px solid rgba(201,169,110,0.3);
      border-bottom: 1px solid rgba(201,169,110,0.3);
    }
    .marquee-track {
      display: flex; gap: 60px; white-space: nowrap;
      animation: marquee 22s linear infinite;
    }
    .marquee-track span {
      font-size: 10px; letter-spacing: 0.35em; text-transform: uppercase;
      color: rgba(244,240,232,0.6);
    }
    .marquee-track .dot { color: var(--accent); }
    @keyframes marquee {
      from { transform: translateX(0); }
      to   { transform: translateX(-50%); }
    }

    /* Collections */
    .section { padding: 120px 60px; }
    .section-header {
      display: flex; justify-content: space-between; align-items: flex-end;
      margin-bottom: 64px;
    }
    .section-label {
      font-size: 10px; letter-spacing: 0.35em; text-transform: uppercase;
      color: var(--accent); margin-bottom: 14px;
    }
    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(38px, 4vw, 56px); font-weight: 300; line-height: 1.1;
    }
    .section-title em { font-style: italic; }
    .view-all {
      font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--warm-mid); text-decoration: none;
      display: flex; align-items: center; gap: 10px;
      transition: color 0.3s;
    }
    .view-all:hover { color: var(--accent); }
    .view-all-line { width: 30px; height: 1px; background: currentColor; }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 2px;
    }
    .product-card {
      position: relative; overflow: hidden;
      cursor: none;
    }
    .product-img {
      aspect-ratio: 3/4;
      position: relative; overflow: hidden;
    }
    .product-bg {
      position: absolute; inset: 0;
      transition: transform 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    }
    .product-card:hover .product-bg { transform: scale(1.06); }
    .product-bg-1 { background: linear-gradient(160deg, #c8c0b0, #a09080); }
    .product-bg-2 { background: linear-gradient(160deg, #2c2826, #1a1614); }
    .product-bg-3 { background: linear-gradient(160deg, #d4c8b8, #b8a898); }
    .product-bg-4 { background: linear-gradient(160deg, #3a3028, #252018); }

    .product-icon {
      position: absolute; inset: 0;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Cormorant Garamond', serif;
      font-size: 80px; font-weight: 300;
      opacity: 0.2; user-select: none;
      transition: opacity 0.4s;
    }
    .product-card:hover .product-icon { opacity: 0.35; }

    .product-overlay {
      position: absolute; bottom: 0; left: 0; right: 0;
      padding: 24px;
      background: linear-gradient(transparent, rgba(26,26,26,0.7));
      transform: translateY(10px); opacity: 0;
      transition: all 0.4s ease;
    }
    .product-card:hover .product-overlay { transform: translateY(0); opacity: 1; }
    .product-overlay-btn {
      font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--cream); border: 1px solid rgba(244,240,232,0.4);
      padding: 10px 20px; background: transparent; cursor: none;
      transition: all 0.3s;
    }
    .product-overlay-btn:hover {
      background: var(--accent); border-color: var(--accent); color: var(--charcoal);
    }
    .product-info { padding: 20px 0; }
    .product-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 18px; font-weight: 400; margin-bottom: 6px;
    }
    .product-meta {
      display: flex; justify-content: space-between;
      font-size: 11px; color: var(--warm-mid); letter-spacing: 0.1em;
    }
    .product-price { color: var(--charcoal); font-weight: 400; }

    /* Feature strip */
    .feature-strip {
      display: grid; grid-template-columns: repeat(3, 1fr);
      border-top: 1px solid var(--light-border);
      border-bottom: 1px solid var(--light-border);
      margin: 0 60px;
    }
    .feature-item {
      padding: 48px 40px;
      border-right: 1px solid var(--light-border);
      display: flex; align-items: flex-start; gap: 20px;
    }
    .feature-item:last-child { border-right: none; }
    .feature-icon {
      width: 36px; height: 36px; flex-shrink: 0;
      stroke: var(--accent); fill: none; stroke-width: 1.2;
    }
    .feature-name {
      font-size: 11px; letter-spacing: 0.2em; text-transform: uppercase;
      color: var(--charcoal); margin-bottom: 8px;
    }
    .feature-desc { font-size: 12px; color: var(--warm-mid); line-height: 1.8; }

    /* Editorial */
    .editorial {
      display: grid; grid-template-columns: 1fr 1fr;
      min-height: 600px;
    }
    .editorial-visual {
      background: linear-gradient(135deg, #2a2520 0%, #1a1614 100%);
      position: relative; overflow: hidden;
      display: flex; align-items: center; justify-content: center;
    }
    .editorial-visual-text {
      font-family: 'Cormorant Garamond', serif;
      font-size: 180px; font-weight: 300; font-style: italic;
      color: rgba(201,169,110,0.12); user-select: none;
      line-height: 1;
    }
    .editorial-badge {
      position: absolute; top: 48px; left: 48px;
      width: 90px; height: 90px;
      border: 1px solid rgba(201,169,110,0.4);
      border-radius: 50%;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 2px;
    }
    .editorial-badge span:first-child { font-size: 10px; letter-spacing: 0.2em; color: var(--accent); }
    .editorial-badge span:last-child { font-family: 'Cormorant Garamond', serif; font-size: 22px; color: var(--cream); }

    .editorial-content {
      background: var(--charcoal);
      display: flex; flex-direction: column; justify-content: center;
      padding: 80px;
    }
    .editorial-content .section-label { margin-bottom: 20px; }
    .editorial-content .section-title { color: var(--cream); margin-bottom: 28px; }
    .editorial-text {
      font-size: 13px; line-height: 2; color: rgba(244,240,232,0.5);
      max-width: 420px; margin-bottom: 48px;
    }
    .editorial-cta {
      display: inline-flex; align-items: center; gap: 14px;
      font-size: 11px; letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--accent); text-decoration: none;
    }
    .editorial-cta-line { width: 40px; height: 1px; background: var(--accent); transition: width 0.4s; }
    .editorial-cta:hover .editorial-cta-line { width: 70px; }

    /* Newsletter */
    .newsletter { padding: 100px 60px; text-align: center; }
    .newsletter .section-label { display: block; margin-bottom: 18px; }
    .newsletter .section-title { margin-bottom: 18px; }
    .newsletter-sub {
      font-size: 13px; color: var(--warm-mid); max-width: 400px;
      margin: 0 auto 48px; line-height: 1.8;
    }
    .newsletter-form {
      display: flex; max-width: 440px; margin: 0 auto;
      border-bottom: 1px solid var(--charcoal);
    }
    .newsletter-input {
      flex: 1; background: transparent; border: none; outline: none;
      font-family: 'Raleway', sans-serif; font-size: 12px;
      letter-spacing: 0.1em; padding: 14px 0;
      color: var(--charcoal);
    }
    .newsletter-input::placeholder { color: var(--warm-mid); }
    .newsletter-submit {
      background: transparent; border: none; cursor: none;
      font-family: 'Raleway', sans-serif; font-size: 10px;
      letter-spacing: 0.25em; text-transform: uppercase;
      color: var(--accent); padding: 14px 0;
      transition: color 0.3s;
    }
    .newsletter-submit:hover { color: var(--charcoal); }

    /* Footer */
    footer {
      background: var(--charcoal);
      padding: 80px 60px 40px;
    }
    .footer-top {
      display: grid; grid-template-columns: 1.5fr 1fr 1fr 1fr;
      gap: 60px; margin-bottom: 72px;
    }
    .footer-brand-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 36px; font-weight: 300; letter-spacing: 0.2em;
      color: var(--cream); margin-bottom: 18px;
    }
    .footer-brand-desc {
      font-size: 12px; line-height: 1.9; color: rgba(244,240,232,0.4);
      max-width: 260px;
    }
    .footer-col-title {
      font-size: 10px; letter-spacing: 0.3em; text-transform: uppercase;
      color: var(--accent); margin-bottom: 24px;
    }
    .footer-links { list-style: none; display: flex; flex-direction: column; gap: 12px; }
    .footer-links a {
      font-size: 12px; color: rgba(244,240,232,0.45); text-decoration: none;
      transition: color 0.3s; letter-spacing: 0.05em;
    }
    .footer-links a:hover { color: var(--cream); }
    .footer-bottom {
      border-top: 1px solid rgba(244,240,232,0.08);
      padding-top: 32px;
      display: flex; justify-content: space-between; align-items: center;
    }
    .footer-copy { font-size: 11px; color: rgba(244,240,232,0.25); letter-spacing: 0.1em; }
    .footer-socials { display: flex; gap: 20px; }
    .footer-socials a {
      font-size: 10px; letter-spacing: 0.2em; text-transform: uppercase;
      color: rgba(244,240,232,0.35); text-decoration: none; transition: color 0.3s;
    }
    .footer-socials a:hover { color: var(--accent); }

    /* Scroll reveal */
    .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.8s ease, transform 0.8s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
  </style>
</head>
<body>

  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursorRing"></div>

  <!-- Nav -->
  <nav>
    <a href="#" class="nav-logo">Vëil</a>
    <ul class="nav-links">
      <li><a href="#">Women</a></li>
      <li><a href="#">Men</a></li>
      <li><a href="#">New Arrivals</a></li>
      <li><a href="#">Editorial</a></li>
    </ul>
    <div class="nav-icons">
      <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
      <svg viewBox="0 0 24 24"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
      <svg viewBox="0 0 24 24"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero">
    <div class="hero-left">
      <div class="hero-left-bg"></div>
      <div class="hero-grain"></div>
      <p class="hero-label">New Collection — SS 2026</p>
      <h1 class="hero-title">Dressed<br>in <em>Silence</em></h1>
      <p class="hero-sub">Where minimalism meets intention. Garments conceived for those who speak through what they wear — and what they don't.</p>
      <a href="#" class="hero-cta">
        <span class="hero-cta-line"></span>
        Explore Collection
      </a>
    </div>
    <div class="hero-right">
      <div class="hero-img-placeholder">
        <div class="hero-mannequin">✦</div>
      </div>
      <div class="hero-number">01 / 04</div>
      <div class="hero-tag">
        <span>Featured Piece</span>
        <span>Linen Tailored Coat</span>
      </div>
    </div>
  </section>

  <!-- Marquee -->
  <div class="marquee-wrap">
    <div class="marquee-track">
      <span>Timeless Design</span><span class="dot">✦</span>
      <span>Sustainable Fabrics</span><span class="dot">✦</span>
      <span>Artisan Craftsmanship</span><span class="dot">✦</span>
      <span>Free Shipping Over $200</span><span class="dot">✦</span>
      <span>New Arrivals Weekly</span><span class="dot">✦</span>
      <span>Worldwide Delivery</span><span class="dot">✦</span>
      <span>Timeless Design</span><span class="dot">✦</span>
      <span>Sustainable Fabrics</span><span class="dot">✦</span>
      <span>Artisan Craftsmanship</span><span class="dot">✦</span>
      <span>Free Shipping Over $200</span><span class="dot">✦</span>
      <span>New Arrivals Weekly</span><span class="dot">✦</span>
      <span>Worldwide Delivery</span><span class="dot">✦</span>
    </div>
  </div>

  <!-- Collections -->
  <section class="section reveal">
    <div class="section-header">
      <div>
        <p class="section-label">Curated For You</p>
        <h2 class="section-title">The Edit</h2>
      </div>
      <a href="#" class="view-all"><span class="view-all-line"></span>View All</a>
    </div>
    <div class="products-grid">
      <div class="product-card">
        <div class="product-img">
          <div class="product-bg product-bg-1"></div>
          <div class="product-icon">♦</div>
          <div class="product-overlay"><button class="product-overlay-btn">Add to Cart</button></div>
        </div>
        <div class="product-info">
          <div class="product-name">Linen Cocoon Coat</div>
          <div class="product-meta"><span>Oatmeal / Slate</span><span class="product-price">$485</span></div>
        </div>
      </div>
      <div class="product-card">
        <div class="product-img">
          <div class="product-bg product-bg-2"></div>
          <div class="product-icon" style="color:rgba(255,255,255,0.15)">✿</div>
          <div class="product-overlay"><button class="product-overlay-btn">Add to Cart</button></div>
        </div>
        <div class="product-info">
          <div class="product-name">Silk Bias Slip Dress</div>
          <div class="product-meta"><span>Noir / Champagne</span><span class="product-price">$320</span></div>
        </div>
      </div>
      <div class="product-card">
        <div class="product-img">
          <div class="product-bg product-bg-3"></div>
          <div class="product-icon">⬡</div>
          <div class="product-overlay"><button class="product-overlay-btn">Add to Cart</button></div>
        </div>
        <div class="product-info">
        
