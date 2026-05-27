# P-gina-invercars
Venta de productos  para vehucilo
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>INVERCARS C&Y – Repuestos para Buses y Busetas</title>
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800;900&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --red: #CC0000;
      --red-bright: #FF1A1A;
      --red-dark: #8B0000;
      --black: #0d0d0d;
      --dark: #141414;
      --gray: #1e1e1e;
      --gray-mid: #2e2e2e;
      --white: #f5f5f5;
      --text-muted: #999;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Barlow', sans-serif;
      overflow-x: hidden;
    }

    /* ── NOISE TEXTURE OVERLAY ── */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 0;
      opacity: 0.4;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; width: 100%; z-index: 100;
      background: rgba(13,13,13,0.95);
      backdrop-filter: blur(10px);
      border-bottom: 2px solid var(--red);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 48px; height: 70px;
    }

    .nav-logo {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900; font-size: 1.6rem; letter-spacing: 1px;
      text-decoration: none; color: var(--white);
    }
    .nav-logo span { color: var(--red); }

    .nav-links { display: flex; gap: 32px; list-style: none; }
    .nav-links a {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1rem; font-weight: 600; letter-spacing: 1.5px;
      text-transform: uppercase; color: var(--text-muted);
      text-decoration: none; transition: color .2s;
    }
    .nav-links a:hover { color: var(--red); }

    .nav-cta {
      background: var(--red);
      color: #fff !important;
      padding: 8px 20px;
      border-radius: 4px;
      transition: background .2s !important;
    }
    .nav-cta:hover { background: var(--red-bright) !important; color: #fff !important; }

    /* ── HERO ── */
    .hero {
      position: relative; min-height: 100vh;
      display: flex; align-items: center;
      padding: 120px 48px 80px;
      overflow: hidden;
    }

    .hero-bg {
      position: absolute; inset: 0;
      background: 
        radial-gradient(ellipse 60% 80% at 70% 50%, rgba(204,0,0,0.18) 0%, transparent 70%),
        radial-gradient(ellipse 40% 60% at 10% 90%, rgba(139,0,0,0.12) 0%, transparent 60%),
        linear-gradient(135deg, #0d0d0d 0%, #141414 100%);
      z-index: -1;
    }

    /* diagonal stripe */
    .hero-bg::after {
      content: '';
      position: absolute; inset: 0;
      background: repeating-linear-gradient(
        -55deg,
        transparent, transparent 40px,
        rgba(255,255,255,0.012) 40px, rgba(255,255,255,0.012) 41px
      );
    }

    .hero-content { max-width: 620px; position: relative; z-index: 1; }

    .hero-badge {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(204,0,0,0.15);
      border: 1px solid rgba(204,0,0,0.4);
      padding: 6px 16px; border-radius: 100px;
      font-size: 0.75rem; font-weight: 600; letter-spacing: 2px;
      text-transform: uppercase; color: #ff6666;
      margin-bottom: 28px;
      animation: fadeUp 0.6s ease both;
    }
    .hero-badge::before { content: '●'; font-size: 0.5rem; color: var(--red); animation: blink 1.5s infinite; }
    @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

    .hero h1 {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900; font-size: clamp(3.5rem, 8vw, 6.5rem);
      line-height: 0.92; letter-spacing: -1px; text-transform: uppercase;
      animation: fadeUp 0.7s 0.1s ease both;
    }
    .hero h1 em { font-style: normal; color: var(--red); display: block; }

    .hero-tagline {
      margin-top: 24px;
      font-size: 1.15rem; font-weight: 400; color: #bbb;
      line-height: 1.6; max-width: 480px;
      animation: fadeUp 0.7s 0.2s ease both;
    }
    .hero-tagline strong { color: var(--white); font-weight: 600; }

    .hero-actions {
      display: flex; gap: 16px; margin-top: 44px; flex-wrap: wrap;
      animation: fadeUp 0.7s 0.3s ease both;
    }

    .btn-primary {
      display: inline-flex; align-items: center; gap: 10px;
      background: var(--red); color: #fff;
      padding: 14px 30px; border-radius: 6px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.05rem; font-weight: 700; letter-spacing: 1.5px;
      text-transform: uppercase; text-decoration: none;
      transition: all .25s; border: 2px solid var(--red);
      box-shadow: 0 0 30px rgba(204,0,0,0.25);
    }
    .btn-primary:hover {
      background: var(--red-bright); border-color: var(--red-bright);
      box-shadow: 0 0 45px rgba(255,26,26,0.4); transform: translateY(-2px);
    }

    .btn-outline {
      display: inline-flex; align-items: center; gap: 10px;
      background: transparent; color: var(--white);
      padding: 14px 30px; border-radius: 6px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.05rem; font-weight: 700; letter-spacing: 1.5px;
      text-transform: uppercase; text-decoration: none;
      border: 2px solid rgba(255,255,255,0.2);
      transition: all .25s;
    }
    .btn-outline:hover {
      border-color: rgba(255,255,255,0.5); background: rgba(255,255,255,0.05);
      transform: translateY(-2px);
    }

    .hero-stats {
      display: flex; gap: 40px; margin-top: 64px;
      border-top: 1px solid rgba(255,255,255,0.08);
      padding-top: 40px;
      animation: fadeUp 0.7s 0.4s ease both;
    }
    .stat-num {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 2.4rem; font-weight: 900; color: var(--red); line-height: 1;
    }
    .stat-label { font-size: 0.78rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1.5px; margin-top: 4px; }

    /* hero graphic */
    .hero-graphic {
      position: absolute; right: 0; top: 50%; transform: translateY(-50%);
      width: 50%; display: flex; align-items: center; justify-content: center;
      pointer-events: none; animation: fadeUp 0.9s 0.2s ease both;
    }
    .hero-gear-wrap { position: relative; width: 480px; height: 480px; }
    .gear-svg { width: 100%; height: 100%; opacity: 0.06; animation: spin 30s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .hero-bus-icon {
      position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%);
      font-size: 9rem; opacity: 0.18; filter: drop-shadow(0 0 60px rgba(204,0,0,0.4));
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ── SECTION COMMONS ── */
    section { position: relative; z-index: 1; }
    .section-inner { max-width: 1200px; margin: 0 auto; padding: 0 48px; }
    .section-label {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 0.75rem; font-weight: 700; letter-spacing: 3px;
      text-transform: uppercase; color: var(--red); margin-bottom: 14px;
    }
    .section-title {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900; font-size: clamp(2.2rem, 5vw, 3.6rem);
      line-height: 1; text-transform: uppercase; margin-bottom: 20px;
    }
    .section-sub { color: #999; font-size: 1rem; line-height: 1.7; max-width: 540px; }

    /* ── VALUES ── */
    .values { padding: 100px 0; background: var(--dark); }
    .values-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 2px; margin-top: 60px;
      border: 1px solid rgba(255,255,255,0.06);
    }
    .value-card {
      background: var(--gray);
      padding: 44px 36px;
      transition: background .25s;
      position: relative; overflow: hidden;
    }
    .value-card:hover { background: #252525; }
    .value-card::before {
      content: ''; position: absolute; bottom: 0; left: 0;
      width: 100%; height: 3px;
      background: var(--red);
      transform: scaleX(0); transform-origin: left;
      transition: transform .35s ease;
    }
    .value-card:hover::before { transform: scaleX(1); }
    .value-icon {
      width: 56px; height: 56px; border-radius: 12px;
      background: rgba(204,0,0,0.12);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.6rem; margin-bottom: 24px;
      border: 1px solid rgba(204,0,0,0.2);
    }
    .value-card h3 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.25rem; font-weight: 800; letter-spacing: 0.5px;
      text-transform: uppercase; margin-bottom: 12px;
    }
    .value-card p { color: #888; font-size: 0.92rem; line-height: 1.65; }

    /* ── PRODUCTS ── */
    .products { padding: 100px 0; }
    .products-header {
      display: flex; justify-content: space-between; align-items: flex-end;
      margin-bottom: 56px; gap: 32px; flex-wrap: wrap;
    }
    .products-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }
    .product-card {
      background: var(--gray);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 8px; overflow: hidden;
      transition: transform .25s, box-shadow .25s;
      position: relative;
    }
    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 60px rgba(0,0,0,0.5), 0 0 0 1px rgba(204,0,0,0.2);
    }
    .product-img {
      height: 180px;
      display: flex; align-items: center; justify-content: center;
      font-size: 4rem;
      position: relative; overflow: hidden;
    }
    .product-img::after {
      content: ''; position: absolute; inset: 0;
      background: linear-gradient(to bottom, transparent 60%, rgba(13,13,13,0.9));
    }
    .product-tag {
      position: absolute; top: 14px; right: 14px; z-index: 2;
      background: var(--red); color: #fff;
      font-size: 0.65rem; font-weight: 700; letter-spacing: 1.5px;
      text-transform: uppercase; padding: 4px 10px; border-radius: 4px;
    }
    .product-body { padding: 24px; }
    .product-body h3 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.3rem; font-weight: 800; text-transform: uppercase;
      margin-bottom: 8px;
    }
    .product-body p { color: #888; font-size: 0.88rem; line-height: 1.6; }
    .product-footer {
      display: flex; justify-content: space-between; align-items: center;
      padding: 16px 24px;
      border-top: 1px solid rgba(255,255,255,0.06);
    }
    .product-tipo { font-size: 0.75rem; color: var(--red); font-weight: 600; letter-spacing: 1px; text-transform: uppercase; }

    .pi-1 { background: linear-gradient(135deg, #1a0000, #2a0000); }
    .pi-2 { background: linear-gradient(135deg, #0d1a00, #1a2a00); }
    .pi-3 { background: linear-gradient(135deg, #00001a, #00002a); }
    .pi-4 { background: linear-gradient(135deg, #1a1000, #2a1a00); }
    .pi-5 { background: linear-gradient(135deg, #1a001a, #2a002a); }
    .pi-6 { background: linear-gradient(135deg, #001a1a, #002a2a); }

    /* ── WHY US ── */
    .why { padding: 100px 0; background: var(--dark); }
    .why-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
    .why-visual {
      position: relative; display: flex; align-items: center; justify-content: center;
    }
    .why-ring {
      width: 360px; height: 360px; border-radius: 50%;
      border: 1px solid rgba(204,0,0,0.15);
      display: flex; align-items: center; justify-content: center;
      position: relative;
    }
    .why-ring::before {
      content: ''; position: absolute; inset: 20px; border-radius: 50%;
      border: 1px dashed rgba(204,0,0,0.1);
    }
    .why-center {
      width: 200px; height: 200px; border-radius: 50%;
      background: radial-gradient(circle, rgba(204,0,0,0.2), rgba(204,0,0,0.04));
      border: 2px solid rgba(204,0,0,0.3);
      display: flex; align-items: center; justify-content: center;
      font-size: 5rem;
    }
    .floating-badge {
      position: absolute; background: var(--gray-mid);
      border: 1px solid rgba(255,255,255,0.1);
      padding: 12px 18px; border-radius: 10px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 0.85rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
      white-space: nowrap;
    }
    .fb1 { top: 20px; right: -10px; }
    .fb2 { bottom: 40px; right: -30px; color: var(--red); }
    .fb3 { bottom: 40px; left: -30px; }

    .why-items { display: flex; flex-direction: column; gap: 28px; margin-top: 40px; }
    .why-item { display: flex; gap: 20px; align-items: flex-start; }
    .why-num {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 2.5rem; font-weight: 900; color: rgba(204,0,0,0.2); line-height: 1;
      min-width: 50px;
    }
    .why-item h4 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.1rem; font-weight: 800; text-transform: uppercase; margin-bottom: 6px;
    }
    .why-item p { color: #888; font-size: 0.9rem; line-height: 1.6; }

    /* ── CONTACT ── */
    .contact { padding: 100px 0; }
    .contact-box {
      background: var(--gray);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 16px; overflow: hidden;
      display: grid; grid-template-columns: 1fr 1fr;
    }
    .contact-left {
      padding: 64px;
      background: linear-gradient(135deg, rgba(204,0,0,0.12), rgba(139,0,0,0.04));
      border-right: 1px solid rgba(255,255,255,0.07);
    }
    .contact-right { padding: 64px; }
    .contact-left h2 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 2.6rem; font-weight: 900; text-transform: uppercase;
      line-height: 1.05; margin-bottom: 20px;
    }
    .contact-left h2 em { font-style: normal; color: var(--red); }
    .contact-left p { color: #999; font-size: 0.95rem; line-height: 1.7; margin-bottom: 36px; }

    .contact-item {
      display: flex; align-items: center; gap: 16px;
      padding: 18px 0; border-bottom: 1px solid rgba(255,255,255,0.06);
    }
    .contact-item:last-child { border: none; }
    .contact-ico {
      width: 44px; height: 44px; border-radius: 10px;
      background: rgba(204,0,0,0.1); border: 1px solid rgba(204,0,0,0.2);
      display: flex; align-items: center; justify-content: center; font-size: 1.1rem;
      flex-shrink: 0;
    }
    .contact-detail { flex: 1; }
    .contact-detail span { display: block; font-size: 0.7rem; color: #666; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 3px; }
    .contact-detail a, .contact-detail strong {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.2rem; font-weight: 700; color: var(--white); text-decoration: none;
    }
    .contact-detail a:hover { color: var(--red); }

    .wa-btn {
      display: flex; align-items: center; justify-content: center; gap: 12px;
      width: 100%; padding: 18px 24px;
      background: #25D366; color: #fff;
      border-radius: 10px; border: none; cursor: pointer;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.2rem; font-weight: 800; letter-spacing: 1px; text-transform: uppercase;
      text-decoration: none; margin-top: 20px;
      transition: all .25s;
      box-shadow: 0 0 30px rgba(37,211,102,0.25);
    }
    .wa-btn:hover {
      background: #1ebe5a;
      box-shadow: 0 0 50px rgba(37,211,102,0.4); transform: translateY(-2px);
    }
    .wa-btn svg { width: 24px; height: 24px; fill: #fff; }

    /* ── DIVIDER ── */
    .red-strip {
      background: var(--red);
      padding: 28px 48px;
      display: flex; align-items: center; justify-content: center;
      gap: 32px; flex-wrap: wrap;
    }
    .strip-item {
      display: flex; align-items: center; gap: 10px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.1rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
      color: #fff; opacity: 0.9;
    }

    /* ── FOOTER ── */
    footer {
      background: #080808;
      border-top: 1px solid rgba(255,255,255,0.05);
      padding: 40px 48px;
      display: flex; justify-content: space-between; align-items: center;
      flex-wrap: wrap; gap: 20px;
    }
    .footer-logo {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.4rem; font-weight: 900; letter-spacing: 1px;
    }
    .footer-logo span { color: var(--red); }
    footer p { color: #555; font-size: 0.8rem; }

    /* ── FLOATING WHATSAPP ── */
    .float-wa {
      position: fixed; bottom: 30px; right: 30px; z-index: 999;
      width: 62px; height: 62px; border-radius: 50%;
      background: #25D366;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 25px rgba(37,211,102,0.5);
      text-decoration: none;
      animation: pulse-wa 2.5s infinite;
      transition: transform .2s;
    }
    .float-wa:hover { transform: scale(1.1); }
    .float-wa svg { width: 32px; height: 32px; fill: #fff; }
    @keyframes pulse-wa {
      0%,100% { box-shadow: 0 4px 25px rgba(37,211,102,0.5); }
      50% { box-shadow: 0 4px 50px rgba(37,211,102,0.8); }
    }

    /* ── MOBILE ── */
    @media (max-width: 768px) {
      nav { padding: 0 20px; }
      .nav-links { display: none; }
      .hero { padding: 100px 24px 60px; }
      .hero-graphic { display: none; }
      .section-inner { padding: 0 24px; }
      .why-grid { grid-template-columns: 1fr; }
      .why-visual { display: none; }
      .contact-box { grid-template-columns: 1fr; }
      .contact-left { padding: 40px 28px; }
      .contact-right { padding: 40px 28px; }
      .hero-stats { gap: 24px; flex-wrap: wrap; }
      footer { padding: 30px 24px; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">INVER<span>CARS</span> C&Y</a>
  <ul class="nav-links">
    <li><a href="#productos">Productos</a></li>
    <li><a href="#nosotros">Nosotros</a></li>
    <li><a href="#contacto">Contacto</a></li>
    <li><a href="https://wa.me/573104742768" target="_blank" class="nav-cta">WhatsApp</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-badge">Repuestos para Buses y Busetas</div>
    <h1>INVER<em>CARS</em> C&Y</h1>
    <p class="hero-tagline">
      <strong>Repuestos que mueven tu camino.</strong><br/>
      Somos especialistas en repuestos de <strong>segunda y nuevos</strong> de alta calidad para buses y busetas. Calidad garantizada, experiencia y compromiso en cada pieza.
    </p>
    <div class="hero-actions">
      <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20consultar%20un%20repuesto" target="_blank" class="btn-primary">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.124.553 4.122 1.522 5.861L0 24l6.299-1.5A11.95 11.95 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.869 0-3.632-.487-5.168-1.337l-.371-.218-3.745.894.926-3.655-.242-.385A9.963 9.963 0 012 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        Cotizar ahora
      </a>
      <a href="#productos" class="btn-outline">Ver catálogo →</a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="stat-num">+500</div>
        <div class="stat-label">Referencias</div>
      </div>
      <div>
        <div class="stat-num">2da &</div>
        <div class="stat-label">Nuevos</div>
      </div>
      <div>
        <div class="stat-num">100%</div>
        <div class="stat-label">Calidad</div>
      </div>
    </div>
  </div>
  <div class="hero-graphic">
    <div class="hero-gear-wrap">
      <svg class="gear-svg" viewBox="0 0 200 200" fill="white">
        <path d="M100 30a70 70 0 1 0 70 70A70 70 0 0 0 100 30Zm0 120a50 50 0 1 1 50-50 50 50 0 0 1-50 50Z"/>
        <path d="M96 10h8v20h-8zm0 160h8v20h-8zM10 96v8h20v-8zm160 0v8h20v-8z"/>
        <path d="M34.1 20.7l5.7 5.7-14.1 14.1-5.7-5.7zm140.2 140.2 5.7 5.7-14.1 14.1-5.7-5.7zM20.7 165.9l14.1-14.1 5.7 5.7-14.1 14.1zm140.2-140.2 14.1-14.1 5.7 5.7-14.1 14.1z"/>
      </svg>
      <div class="hero-bus-icon">🚌</div>
    </div>
  </div>
</section>

<!-- RED STRIP -->
<div class="red-strip">
  <div class="strip-item">✅ Calidad Garantizada</div>
  <div class="strip-item">🔧 Experiencia y Confianza</div>
  <div class="strip-item">🛡️ Compromiso con el Cliente</div>
  <div class="strip-item">🚌 Buses & Busetas</div>
</div>

<!-- VALUES -->
<section class="values" id="nosotros">
  <div class="section-inner">
    <div class="section-label">Por qué elegirnos</div>
    <div class="section-title">Nuestra Promesa</div>
    <p class="section-sub">Llevamos años siendo el aliado confiable del transporte. Cada repuesto que ofrecemos ha pasado por nuestro control de calidad.</p>
    <div class="values-grid">
      <div class="value-card">
        <div class="value-icon">✅</div>
        <h3>Calidad Garantizada</h3>
        <p>Todos nuestros repuestos, tanto nuevos como de segunda, son inspeccionados rigurosamente para asegurar su funcionamiento óptimo y durabilidad.</p>
      </div>
      <div class="value-card">
        <div class="value-icon">🤝</div>
        <h3>Experiencia y Confianza</h3>
        <p>Años de trayectoria en el mercado de repuestos para el sector transporte nos respaldan. Conocemos cada pieza y cada necesidad del sector.</p>
      </div>
      <div class="value-card">
        <div class="value-icon">🛡️</div>
        <h3>Compromiso con el Cliente</h3>
        <p>Tu satisfacción es nuestra prioridad. Asesoramos, orientamos y buscamos siempre la mejor solución técnica para tu vehículo.</p>
      </div>
      <div class="value-card">
        <div class="value-icon">⚡</div>
        <h3>Entrega Rápida</h3>
        <p>Sabemos que el tiempo es dinero en el transporte. Gestionamos tu pedido con la rapidez que tu operación necesita.</p>
      </div>
      <div class="value-card">
        <div class="value-icon">💰</div>
        <h3>Precios Competitivos</h3>
        <p>Ofrecemos precios justos tanto en repuestos nuevos como de segunda, para que puedas mantener tu flota operando sin descapitalizarte.</p>
      </div>
      <div class="value-card">
        <div class="value-icon">🔩</div>
        <h3>Amplio Catálogo</h3>
        <p>Contamos con una gran variedad de referencias para diferentes marcas y modelos de buses y busetas del mercado colombiano.</p>
      </div>
    </div>
  </div>
</section>

<!-- PRODUCTS -->
<section class="products" id="productos">
  <div class="section-inner">
    <div class="products-header">
      <div>
        <div class="section-label">Nuestro Catálogo</div>
        <div class="section-title">Repuestos Disponibles</div>
      </div>
      <p class="section-sub">Repuestos nuevos y de segunda para buses y busetas. Contáctanos para consultar disponibilidad y precio.</p>
    </div>
    <div class="products-grid">

      <div class="product-card">
        <div class="product-img pi-1"><span>⚙️</span></div>
        <div class="product-tag">Nuevos & Usados</div>
        <div class="product-body">
          <h3>Motor y Transmisión</h3>
          <p>Motores, cajas de cambio, embragues, clutch y accesorios para el sistema de propulsión de tu vehículo.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Alta demanda</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20repuestos%20de%20motor" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

      <div class="product-card">
        <div class="product-img pi-2"><span>🛞</span></div>
        <div class="product-tag">Nuevos & Usados</div>
        <div class="product-body">
          <h3>Sistema de Frenos</h3>
          <p>Tambores, pastillas, discos, zapatas, cilindros de freno y válvulas para el sistema de frenado completo.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Seguridad vial</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20frenos" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

      <div class="product-card">
        <div class="product-img pi-3"><span>🔌</span></div>
        <div class="product-tag">Nuevos</div>
        <div class="product-body">
          <h3>Sistema Eléctrico</h3>
          <p>Alternadores, arranques, baterías, luces, fusibles y componentes eléctricos para toda la flota.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Disponible</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20eléctricos" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

      <div class="product-card">
        <div class="product-img pi-4"><span>🌡️</span></div>
        <div class="product-tag">Nuevos & Usados</div>
        <div class="product-body">
          <h3>Suspensión y Dirección</h3>
          <p>Amortiguadores, muelles, rotulas, terminales, cremalleras y componentes de dirección hidráulica.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Confort & control</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20suspensión" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

      <div class="product-card">
        <div class="product-img pi-5"><span>💧</span></div>
        <div class="product-tag">Nuevos</div>
        <div class="product-body">
          <h3>Sistema de Refrigeración</h3>
          <p>Radiadores, termostatos, bombas de agua, mangueras y accesorios para el sistema de enfriamiento.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Motor sano</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20refrigeración" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

      <div class="product-card">
        <div class="product-img pi-6"><span>🚪</span></div>
        <div class="product-tag">Usados</div>
        <div class="product-body">
          <h3>Carrocería y Accesorios</h3>
          <p>Puertas, vidrios, asientos, parabrisas, espejos y piezas de carrocería para buses y busetas.</p>
        </div>
        <div class="product-footer">
          <span class="product-tipo">Buen estado</span>
          <a href="https://wa.me/573104742768?text=Hola%2C%20quiero%20preguntar%20por%20carrocería" target="_blank" style="color:var(--red);font-size:0.85rem;font-weight:600;text-decoration:none;">Consultar →</a>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- WHY -->
<section class="why">
  <div class="section-inner">
    <div class="why-grid">
      <div>
        <div class="section-label">Nuestra Historia</div>
        <div class="section-title">El Aliado del Transporte</div>
        <p class="section-sub">En INVERCARS C&Y contribuimos al crecimiento del sector transporte ofreciendo repuestos de segunda y nuevos de alta calidad para buses y busetas.</p>
        <div class="why-items">
          <div class="why-item">
            <div class="why-num">01</div>
            <div>
              <h4>Selección rigurosa</h4>
              <p>Cada repuesto de segunda pasa por una inspección técnica para garantizar que cumple con los estándares mínimos de calidad y seguridad.</p>
            </div>
          </div>
          <div class="why-item">
            <div class="why-num">02</div>
            <div>
              <h4>Asesoría personalizada</h4>
              <p>Nuestro equipo te guía para encontrar exactamente la pieza que necesitas, ya sea por referencia, marca o descripción del problema.</p>
            </div>
          </div>
          <div class="why-item">
            <div class="why-num">03</div>
            <div>
              <h4>Atención directa</h4>
              <p>Sin intermediarios. Habla directamente con nosotros por WhatsApp y obtén respuesta inmediata sobre disponibilidad y precios.</p>
            </div>
          </div>
        </div>
      </div>
      <div class="why-visual">
        <div class="why-ring">
          <div class="why-center">🚌</div>
          <div class="floating-badge fb1">+500 Referencias</div>
          <div class="floating-badge fb2">✅ Calidad</div>
          <div class="floating-badge fb3">🔧 Expertos</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contacto">
  <div class="section-inner">
    <div class="contact-box">
      <div class="contact-left">
        <div class="section-label">Contáctanos</div>
        <h2>¡Estamos para <em>servirte!</em></h2>
        <p>Envíanos un mensaje y te asesoramos sobre el repuesto que necesitas. Respondemos rápido.</p>
        <div class="contact-item">
          <div class="contact-ico">📱</div>
          <div class="contact-detail">
            <span>WhatsApp / Llamadas</span>
            <a href="tel:+573104742768">310 474 2768</a>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-ico">🚌</div>
          <div class="contact-detail">
            <span>Especialidad</span>
            <strong>Buses y Busetas</strong>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-ico">📦</div>
          <div class="contact-detail">
            <span>Tipo de repuestos</span>
            <strong>Segunda y Nuevos</strong>
          </div>
        </div>
      </div>
      <div class="contact-right">
        <div class="section-label" style="margin-bottom:20px;">Escríbenos ahora</div>
        <p style="color:#888;font-size:0.9rem;line-height:1.7;margin-bottom:28px;">
          Cuéntanos qué repuesto necesitas: la marca del vehículo, el modelo, el año y la pieza que buscas. Te damos precio al instante.
        </p>
        <a href="https://wa.me/573104742768?text=Hola%20INVERCARS%20C%26Y%2C%20necesito%20un%20repuesto%20para%20mi%20veh%C3%ADculo" target="_blank" class="wa-btn">
          <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.124.553 4.122 1.522 5.861L0 24l6.299-1.5A11.95 11.95 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.869 0-3.632-.487-5.168-1.337l-.371-.218-3.745.894.926-3.655-.242-.385A9.963 9.963 0 012 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
          Chatear por WhatsApp
        </a>
        <div style="margin-top:20px;padding:20px;background:rgba(204,0,0,0.06);border:1px solid rgba(204,0,0,0.15);border-radius:10px;">
          <p style="font-family:'Barlow Condensed',sans-serif;font-size:1rem;font-weight:700;color:#ccc;letter-spacing:0.5px;">
            📍 Síguenos en Facebook
          </p>
          <a href="https://www.facebook.com/share/1EH3Kn6szE/" target="_blank"
             style="display:block;margin-top:8px;color:var(--red);font-size:0.9rem;font-weight:600;text-decoration:none;">
            facebook.com → INVERCARS C&Y →
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div>
    <div class="footer-logo">INVER<span>CARS</span> C&Y</div>
    <p style="margin-top:6px;">Repuestos que mueven tu camino</p>
  </div>
  <p>© 2025 INVERCARS C&Y — Repuestos para Buses y Busetas</p>
  <a href="https://wa.me/573104742768" target="_blank" style="color:var(--text-muted);font-size:0.85rem;text-decoration:none;">📱 310 474 2768</a>
</footer>

<!-- FLOATING WHATSAPP -->
<a href="https://wa.me/573104742768?text=Hola%20INVERCARS%2C%20necesito%20información" target="_blank" class="float-wa" title="Escríbenos por WhatsApp">
  <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.124.553 4.122 1.522 5.861L0 24l6.299-1.5A11.95 11.95 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.869 0-3.632-.487-5.168-1.337l-.371-.218-3.745.894.926-3.655-.242-.385A9.963 9.963 0 012 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
</a>

</body>
</html>
