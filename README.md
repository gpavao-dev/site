[onda-fones-bluetooth (1).html](https://github.com/user-attachments/files/31388644/onda-fones-bluetooth.1.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ONDA — Fones de ouvido Bluetooth</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0a0d15;
    --bg-alt: #0f1320;
    --surface: #151a29;
    --surface-2: #1b2233;
    --text: #f3f1ea;
    --muted: #8d93a8;
    --violet: #7c5cff;
    --violet-soft: #b9a8ff;
    --teal: #2fe6c4;
    --line: rgba(243,241,234,0.09);
    --line-strong: rgba(243,241,234,0.16);
    --shadow: 0 20px 60px rgba(0,0,0,0.45);
  }

  *{margin:0;padding:0;box-sizing:border-box;}

  html{scroll-behavior:smooth;}

  body{
    background:
      radial-gradient(ellipse 900px 500px at 15% -5%, rgba(124,92,255,0.16), transparent 60%),
      radial-gradient(ellipse 700px 500px at 90% 10%, rgba(47,230,196,0.10), transparent 60%),
      var(--bg);
    color:var(--text);
    font-family:'Inter', sans-serif;
    line-height:1.5;
    overflow-x:hidden;
  }

  h1,h2,h3,.display{
    font-family:'Space Grotesk', sans-serif;
    letter-spacing:-0.01em;
  }

  .mono{ font-family:'JetBrains Mono', monospace; }

  a{ color:inherit; text-decoration:none; }
  img{ max-width:100%; display:block; }
  button{ font-family:inherit; cursor:pointer; border:none; background:none; color:inherit; }

  ::selection{ background:var(--violet); color:#0a0d15; }

  :focus-visible{
    outline:2px solid var(--teal);
    outline-offset:3px;
    border-radius:4px;
  }

  .wrap{
    max-width:1180px;
    margin:0 auto;
    padding:0 32px;
  }

  /* ---------- EQ signature element ---------- */
  .eq{
    display:inline-flex;
    align-items:flex-end;
    gap:3px;
    height:16px;
  }
  .eq span{
    width:3px;
    background:var(--teal);
    border-radius:2px;
    animation: bounce 1.1s ease-in-out infinite;
  }
  .eq span:nth-child(1){ height:40%; animation-delay:-0.9s; }
  .eq span:nth-child(2){ height:100%; animation-delay:-0.6s; }
  .eq span:nth-child(3){ height:65%; animation-delay:-1.1s; }
  .eq span:nth-child(4){ height:85%; animation-delay:-0.3s; }
  .eq span:nth-child(5){ height:50%; animation-delay:-0.75s; }

  @keyframes bounce{
    0%,100%{ transform:scaleY(0.35); }
    50%{ transform:scaleY(1); }
  }

  @media (prefers-reduced-motion: reduce){
    .eq span{ animation:none; transform:scaleY(0.7); }
    *{ animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; scroll-behavior:auto !important; }
  }

  /* ---------- Nav ---------- */
  header{
    position:sticky;
    top:0;
    z-index:100;
    backdrop-filter:blur(14px);
    background:rgba(10,13,21,0.7);
    border-bottom:1px solid var(--line);
  }
  nav{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:20px 32px;
    max-width:1180px;
    margin:0 auto;
  }
  .logo{
    display:flex;
    align-items:center;
    gap:10px;
    font-size:1.15rem;
    font-weight:700;
  }
  .logo .eq span{ background:var(--violet-soft); }
  .nav-links{
    display:flex;
    gap:36px;
    font-size:0.92rem;
    color:var(--muted);
  }
  .nav-links a{ transition:color 0.25s ease; position:relative; }
  .nav-links a:hover{ color:var(--text); }
  .nav-links a::after{
    content:'';
    position:absolute;
    left:0; bottom:-6px;
    width:0; height:1.5px;
    background:var(--teal);
    transition:width 0.25s ease;
  }
  .nav-links a:hover::after{ width:100%; }
  .nav-cta-wrap{ display:flex; align-items:center; gap:20px; }
  .menu-toggle{ display:none; }

  /* ---------- Buttons (signature interactive element) ---------- */
  .btn{
    position:relative;
    display:inline-flex;
    align-items:center;
    gap:10px;
    padding:14px 26px;
    border-radius:100px;
    font-size:0.92rem;
    font-weight:600;
    isolation:isolate;
    overflow:hidden;
    transition:transform 0.35s cubic-bezier(.2,.8,.2,1), box-shadow 0.35s ease;
  }
  .btn:active{ transform:scale(0.96); }

  .btn-primary{
    background:linear-gradient(135deg, var(--violet), #5a3fe0);
    color:#fff;
    box-shadow:0 8px 24px rgba(124,92,255,0.35);
  }
  .btn-primary:hover{
    transform:translateY(-2px);
    box-shadow:0 14px 34px rgba(124,92,255,0.5);
  }
  .btn-ghost{
    background:transparent;
    border:1px solid var(--line-strong);
    color:var(--text);
  }
  .btn-ghost:hover{
    border-color:var(--teal);
    color:var(--teal);
    transform:translateY(-2px);
  }

  /* EQ bars hidden inside button, reveal on hover */
  .btn .btn-eq{
    display:inline-flex;
    align-items:flex-end;
    gap:2px;
    height:12px;
    width:0;
    overflow:hidden;
    transition:width 0.3s ease;
  }
  .btn:hover .btn-eq{ width:16px; }
  .btn .btn-eq span{
    width:2.5px;
    background:currentColor;
    border-radius:2px;
    animation:bounce 0.9s ease-in-out infinite;
  }
  .btn .btn-eq span:nth-child(1){ height:35%; animation-delay:-0.5s; }
  .btn .btn-eq span:nth-child(2){ height:100%; animation-delay:-0.2s; }
  .btn .btn-eq span:nth-child(3){ height:60%; animation-delay:-0.7s; }

  /* ripple / sonar ring on click */
  .btn .ring{
    position:absolute;
    border-radius:50%;
    border:1.5px solid currentColor;
    opacity:0;
    pointer-events:none;
    left:var(--rx, 50%);
    top:var(--ry, 50%);
    width:8px; height:8px;
    transform:translate(-50%,-50%) scale(1);
  }
  .btn .ring.animate{
    animation:sonar 0.7s ease-out forwards;
  }
  @keyframes sonar{
    0%{ opacity:0.55; transform:translate(-50%,-50%) scale(1); }
    100%{ opacity:0; transform:translate(-50%,-50%) scale(18); }
  }

  /* ---------- Hero ---------- */
  .hero{
    position:relative;
    padding:120px 32px 100px;
    text-align:center;
    overflow:hidden;
  }
  .hero-rings{
    position:absolute;
    top:50%; left:50%;
    width:900px; height:900px;
    transform:translate(-50%,-50%);
    pointer-events:none;
    z-index:0;
  }
  .hero-rings span{
    position:absolute;
    inset:0;
    border-radius:50%;
    border:1px solid rgba(124,92,255,0.18);
    animation:pulse-ring 5s ease-out infinite;
  }
  .hero-rings span:nth-child(2){ animation-delay:1.2s; border-color:rgba(47,230,196,0.16); }
  .hero-rings span:nth-child(3){ animation-delay:2.4s; }
  .hero-rings span:nth-child(4){ animation-delay:3.6s; border-color:rgba(47,230,196,0.16); }
  @keyframes pulse-ring{
    0%{ transform:scale(0.15); opacity:0; }
    15%{ opacity:1; }
    100%{ transform:scale(1); opacity:0; }
  }

  .eyebrow{
    position:relative;
    z-index:1;
    display:inline-flex;
    align-items:center;
    gap:10px;
    padding:8px 16px;
    border:1px solid var(--line-strong);
    border-radius:100px;
    font-size:0.78rem;
    color:var(--muted);
    margin-bottom:28px;
    font-family:'JetBrains Mono', monospace;
    text-transform:uppercase;
    letter-spacing:0.06em;
  }
  .eyebrow .dot{ width:6px; height:6px; border-radius:50%; background:var(--teal); box-shadow:0 0 10px var(--teal); }

  .hero h1{
    position:relative;
    z-index:1;
    font-size:clamp(2.6rem, 6vw, 4.6rem);
    font-weight:700;
    line-height:1.04;
    max-width:820px;
    margin:0 auto 24px;
  }
  .hero h1 em{
    font-style:normal;
    background:linear-gradient(90deg, var(--violet-soft), var(--teal));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .hero p{
    position:relative;
    z-index:1;
    max-width:520px;
    margin:0 auto 40px;
    color:var(--muted);
    font-size:1.05rem;
  }
  .hero-ctas{
    position:relative;
    z-index:1;
    display:flex;
    justify-content:center;
    gap:16px;
    flex-wrap:wrap;
    margin-bottom:64px;
  }

  .hero-image-wrap{
    position:relative;
    z-index:1;
    max-width:620px;
    margin:0 auto 64px;
  }
  .hero-image-glow{
    position:absolute;
    inset:-40px;
    background:
      radial-gradient(circle at 25% 20%, rgba(124,92,255,0.45), transparent 55%),
      radial-gradient(circle at 80% 80%, rgba(47,230,196,0.35), transparent 55%);
    filter:blur(40px);
    z-index:-1;
    animation:glow-shift 8s ease-in-out infinite;
  }
  @keyframes glow-shift{
    0%,100%{ transform:scale(1); opacity:0.85; }
    50%{ transform:scale(1.08); opacity:1; }
  }
  .hero-image{
    border-radius:28px;
    overflow:hidden;
    border:1px solid var(--line-strong);
    box-shadow:var(--shadow);
    aspect-ratio:16/9;
    animation:float-img 6s ease-in-out infinite;
  }
  .hero-image img{
    width:100%;
    height:100%;
    object-fit:cover;
    display:block;
  }
  @keyframes float-img{
    0%,100%{ transform:translateY(0); }
    50%{ transform:translateY(-10px); }
  }

  .hero-stats{
    position:relative;
    z-index:1;
    display:flex;
    justify-content:center;
    gap:56px;
    flex-wrap:wrap;
    padding-top:36px;
    border-top:1px solid var(--line);
    max-width:640px;
    margin:0 auto;
  }
  .hero-stats .stat b{
    display:block;
    font-family:'Space Grotesk', sans-serif;
    font-size:1.6rem;
  }
  .hero-stats .stat span{
    font-size:0.78rem;
    color:var(--muted);
    font-family:'JetBrains Mono', monospace;
  }

  /* ---------- Section shared ---------- */
  section{ padding:100px 0; position:relative; }
  .section-head{
    display:flex;
    justify-content:space-between;
    align-items:flex-end;
    gap:24px;
    margin-bottom:56px;
    flex-wrap:wrap;
  }
  .section-tag{
    font-family:'JetBrains Mono', monospace;
    font-size:0.78rem;
    color:var(--teal);
    text-transform:uppercase;
    letter-spacing:0.08em;
    margin-bottom:14px;
    display:block;
  }
  .section-head h2{
    font-size:clamp(1.8rem, 3.2vw, 2.6rem);
    font-weight:600;
    max-width:560px;
  }
  .section-head p{ color:var(--muted); max-width:360px; font-size:0.95rem; }

  .reveal{
    opacity:0;
    transform:translateY(24px);
    transition:opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.in{ opacity:1; transform:translateY(0); }

  /* ---------- Products ---------- */
  .products-grid{
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:24px;
  }
  .product-card{
    background:linear-gradient(180deg, var(--surface), var(--surface-2));
    border:1px solid var(--line);
    border-radius:20px;
    padding:32px;
    position:relative;
    overflow:hidden;
    isolation:isolate;
    transition:transform 0.4s cubic-bezier(.2,.8,.2,1), border-color 0.4s ease;
  }
  .product-card:hover{
    transform:translateY(-8px);
    border-color:var(--line-strong);
  }
  .product-card .tag{
    font-family:'JetBrains Mono', monospace;
    font-size:0.72rem;
    color:var(--muted);
    text-transform:uppercase;
    letter-spacing:0.05em;
  }
  .product-visual{
    height:190px;
    margin:20px -32px 20px;
    position:relative;
    overflow:hidden;
  }
  .product-visual img{
    width:100%;
    height:100%;
    object-fit:cover;
    display:block;
    transition:transform 0.6s cubic-bezier(.2,.8,.2,1), filter 0.6s ease;
    filter:saturate(0.9) contrast(1.02);
  }
  .product-visual::after{
    content:'';
    position:absolute;
    inset:0;
    background:linear-gradient(180deg, rgba(10,13,21,0) 40%, rgba(10,13,21,0.55) 100%);
    pointer-events:none;
  }
  .product-card:hover .product-visual img{
    transform:scale(1.08);
    filter:saturate(1.05) contrast(1.05);
  }
  .product-card h3{ font-size:1.3rem; margin-bottom:8px; font-weight:600; }
  .product-card .desc{ color:var(--muted); font-size:0.9rem; margin-bottom:20px; min-height:42px; }
  .product-meta{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding-top:20px;
    border-top:1px solid var(--line);
  }
  .price{ font-family:'Space Grotesk', sans-serif; font-size:1.3rem; font-weight:600; }
  .price span{ font-size:0.75rem; color:var(--muted); font-weight:400; display:block; font-family:'Inter'; }
  .link-btn{
    font-size:0.85rem;
    color:var(--teal);
    display:flex;
    align-items:center;
    gap:6px;
    transition:gap 0.25s ease;
  }
  .link-btn:hover{ gap:10px; }

  /* ---------- Specs table ---------- */
  .specs-wrap{
    border:1px solid var(--line);
    border-radius:20px;
    overflow:hidden;
    background:var(--surface);
  }
  table{ width:100%; border-collapse:collapse; font-size:0.9rem; }
  thead th{
    text-align:left;
    padding:18px 24px;
    font-family:'JetBrains Mono', monospace;
    font-size:0.72rem;
    text-transform:uppercase;
    letter-spacing:0.05em;
    color:var(--muted);
    border-bottom:1px solid var(--line-strong);
    background:var(--surface-2);
  }
  tbody td{
    padding:20px 24px;
    border-bottom:1px solid var(--line);
    font-family:'JetBrains Mono', monospace;
    font-size:0.85rem;
  }
  tbody tr:last-child td{ border-bottom:none; }
  tbody td:first-child{ font-family:'Space Grotesk', sans-serif; font-weight:600; font-size:0.95rem; }
  tbody tr{ transition:background 0.25s ease; }
  tbody tr:hover{ background:rgba(124,92,255,0.06); }
  .pill{
    display:inline-block;
    padding:3px 10px;
    border-radius:100px;
    font-size:0.72rem;
    background:rgba(47,230,196,0.12);
    color:var(--teal);
  }

  /* ---------- Features ---------- */
  .features-grid{
    display:grid;
    grid-template-columns:repeat(4, 1fr);
    gap:1px;
    background:var(--line);
    border:1px solid var(--line);
    border-radius:20px;
    overflow:hidden;
  }
  .feature{
    background:var(--bg-alt);
    padding:36px 28px;
    transition:background 0.3s ease;
  }
  .feature:hover{ background:var(--surface); }
  .feature .icon{
    width:38px; height:38px;
    margin-bottom:20px;
    color:var(--violet-soft);
  }
  .feature h3{ font-size:1.02rem; margin-bottom:10px; font-weight:600; }
  .feature p{ font-size:0.86rem; color:var(--muted); }

  /* ---------- CTA / Newsletter ---------- */
  .cta-band{
    border-radius:24px;
    background:
      radial-gradient(ellipse 500px 300px at 20% 0%, rgba(124,92,255,0.35), transparent 60%),
      radial-gradient(ellipse 500px 300px at 90% 100%, rgba(47,230,196,0.25), transparent 60%),
      var(--surface);
    border:1px solid var(--line-strong);
    padding:64px 48px;
    text-align:center;
  }
  .cta-band h2{ font-size:clamp(1.6rem, 3vw, 2.2rem); margin-bottom:14px; font-weight:600; }
  .cta-band p{ color:var(--muted); margin-bottom:32px; }
  .cta-form{
    display:flex;
    justify-content:center;
    gap:10px;
    max-width:420px;
    margin:0 auto;
    flex-wrap:wrap;
  }
  .cta-form input{
    flex:1;
    min-width:200px;
    padding:14px 18px;
    border-radius:100px;
    border:1px solid var(--line-strong);
    background:var(--bg);
    color:var(--text);
    font-size:0.9rem;
  }
  .cta-form input:focus{ outline:2px solid var(--teal); outline-offset:2px; }
  .form-note{ margin-top:14px; font-size:0.78rem; color:var(--muted); min-height:16px; }

  /* ---------- Footer ---------- */
  footer{
    border-top:1px solid var(--line);
    padding:48px 32px 32px;
    margin-top:40px;
  }
  .footer-inner{
    max-width:1180px;
    margin:0 auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
    gap:20px;
  }
  .footer-inner .muted{ color:var(--muted); font-size:0.82rem; }
  .footer-links{ display:flex; gap:24px; font-size:0.85rem; color:var(--muted); }
  .footer-links a:hover{ color:var(--text); }

  @media (max-width: 900px){
    .products-grid{ grid-template-columns:1fr; }
    .features-grid{ grid-template-columns:repeat(2,1fr); }
    .nav-links{ display:none; }
    table{ font-size:0.78rem; }
    thead th, tbody td{ padding:14px 12px; }
  }
  @media (max-width: 560px){
    .features-grid{ grid-template-columns:1fr; }
    .hero{ padding:90px 20px 70px; }
    .wrap{ padding:0 20px; }
    section{ padding:70px 0; }
  }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo">
      <span class="eq"><span></span><span></span><span></span><span></span><span></span></span>
      ONDA
    </div>
    <div class="nav-links">
      <a href="#produtos">Produtos</a>
      <a href="#specs">Especificações</a>
      <a href="#recursos">Recursos</a>
      <a href="#contato">Contato</a>
    </div>
    <div class="nav-cta-wrap">
      <button class="btn btn-primary" data-ripple>
        Comprar agora
        <span class="btn-eq"><span></span><span></span><span></span></span>
      </button>
    </div>
  </nav>
</header>

<section class="hero">
  <div class="hero-rings" aria-hidden="true">
    <span></span><span></span><span></span><span></span>
  </div>
  <span class="eyebrow"><span class="dot"></span> Nova coleção ONDA · Bluetooth 5.4</span>
  <h1>Som que acompanha <em>cada movimento</em>, sem fio nenhum no caminho.</h1>
  <p>Fones bluetooth com cancelamento de ruído adaptativo, bateria de longa duração e um encaixe que você esquece que está usando.</p>
  <div class="hero-ctas">
    <button class="btn btn-primary" data-ripple>
      Explorar a coleção
      <span class="btn-eq"><span></span><span></span><span></span></span>
    </button>
    <button class="btn btn-ghost" data-ripple>Comparar modelos</button>
  </div>
  <div class="hero-image-wrap">
    <div class="hero-image-glow" aria-hidden="true"></div>
    <div class="hero-image">
      <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=1400&q=80" alt="Fone de ouvido ONDA visto de cima, sobre fundo escuro com destaque amarelo">
    </div>
  </div>

  <div class="hero-stats">
    <div class="stat"><b>40h</b><span>BATERIA TOTAL</span></div>
    <div class="stat"><b>-32dB</b><span>CANCEL. DE RUÍDO</span></div>
    <div class="stat"><b>IPX7</b><span>RESIST. À ÁGUA</span></div>
    <div class="stat"><b>4.9★</b><span>AVALIAÇÃO MÉDIA</span></div>
  </div>
</section>

<div class="wrap">

  <section id="produtos">
    <div class="section-head reveal">
      <div>
        <span class="section-tag">Linha 2026</span>
        <h2>Três formatos, uma mesma qualidade de som.</h2>
      </div>
      <p>Escolha o encaixe certo para o seu dia — do estúdio à academia.</p>
    </div>

    <div class="products-grid">

      <article class="product-card reveal">
        <span class="tag">Over-ear · Premium</span>
        <div class="product-visual">
          <img src="https://images.unsplash.com/photo-1583394838336-acd977736f90?auto=format&fit=crop&w=800&q=80" alt="Fone de ouvido ONDA Aria, modelo over-ear, sobre superfície clara">
        </div>
        <h3>ONDA Aria</h3>
        <p class="desc">Circumaural, ANC adaptativo e drivers de 40mm para graves profundos.</p>
        <div class="product-meta">
          <div class="price">R$ 1.299<span>à vista</span></div>
          <a class="link-btn" href="#specs">Ver ficha técnica →</a>
        </div>
      </article>

      <article class="product-card reveal">
        <span class="tag">In-ear · Esportivo</span>
        <div class="product-visual">
          <img src="https://images.unsplash.com/photo-1722448113450-f6860b7fbfe5?auto=format&fit=crop&w=800&q=80" alt="Fone de ouvido ONDA Pulse, modelo in-ear, com case de recarga sobre madeira">
        </div>
        <h3>ONDA Pulse</h3>
        <p class="desc">Trava auricular segura, IPX7 e detecção automática de treino.</p>
        <div class="product-meta">
          <div class="price">R$ 649<span>à vista</span></div>
          <a class="link-btn" href="#specs">Ver ficha técnica →</a>
        </div>
      </article>

      <article class="product-card reveal">
        <span class="tag">On-ear · Compacto</span>
        <div class="product-visual">
          <img src="https://images.unsplash.com/photo-1599855129460-58c62b60e3df?auto=format&fit=crop&w=800&q=80" alt="Fone de ouvido ONDA Drift, modelo on-ear dobrável, sobre superfície escura">
        </div>
        <h3>ONDA Drift</h3>
        <p class="desc">Dobrável, leve e pronto pra viagem — sem abrir mão do grave.</p>
        <div class="product-meta">
          <div class="price">R$ 449<span>à vista</span></div>
          <a class="link-btn" href="#specs">Ver ficha técnica →</a>
        </div>
      </article>

    </div>
  </section>

  <section id="specs">
    <div class="section-head reveal">
      <div>
        <span class="section-tag">Comparativo</span>
        <h2>Qual ONDA combina com você?</h2>
      </div>
      <p>Todos os modelos vêm com Bluetooth 5.4 e case de recarga incluso.</p>
    </div>
    <div class="specs-wrap reveal">
      <table>
        <thead>
          <tr>
            <th>Modelo</th>
            <th>Tipo</th>
            <th>Bateria</th>
            <th>Cancel. de ruído</th>
            <th>Resistência</th>
            <th>Preço</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>ONDA Aria</td>
            <td>Over-ear</td>
            <td>40h (case)</td>
            <td><span class="pill">Adaptativo -32dB</span></td>
            <td>—</td>
            <td>R$ 1.299</td>
          </tr>
          <tr>
            <td>ONDA Pulse</td>
            <td>In-ear</td>
            <td>28h (case)</td>
            <td><span class="pill">Ativo -26dB</span></td>
            <td>IPX7</td>
            <td>R$ 649</td>
          </tr>
          <tr>
            <td>ONDA Drift</td>
            <td>On-ear</td>
            <td>32h (case)</td>
            <td>Passivo</td>
            <td>IPX4</td>
            <td>R$ 449</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <section id="recursos">
    <div class="section-head reveal">
      <div>
        <span class="section-tag">Por que bluetooth ONDA</span>
        <h2>Conexão estável, do primeiro pareamento em diante.</h2>
      </div>
    </div>
    <div class="features-grid reveal">
      <div class="feature">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 2v20M6 6l6-4 6 4M6 18l6 4 6-4M6 6l12 12M18 6L6 18"/></svg>
        <h3>Pareamento multiponto</h3>
        <p>Conecte em até dois aparelhos ao mesmo tempo e alterne sem reconectar.</p>
      </div>
      <div class="feature">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="7" y="2" width="10" height="20" rx="3"/><line x1="10" y1="20" x2="14" y2="20"/></svg>
        <h3>Recarga rápida</h3>
        <p>10 minutos na case rendem até 3 horas de música contínua.</p>
      </div>
      <div class="feature">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><path d="M8 12a4 4 0 0 1 8 0"/></svg>
        <h3>Áudio espacial</h3>
        <p>Som posicional que acompanha o movimento da sua cabeça.</p>
      </div>
      <div class="feature">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 12h4l3-8 4 16 3-8h4"/></svg>
        <h3>Equalização por app</h3>
        <p>Ajuste graves, médios e agudos com perfis salvos por app.</p>
      </div>
    </div>
  </section>

  <section id="contato">
    <div class="cta-band reveal">
      <h2>Seja o primeiro a ouvir as novidades ONDA.</h2>
      <p>Lançamentos, descontos exclusivos e dicas de uso direto no seu e-mail.</p>
      <form class="cta-form" id="newsletter-form">
        <input type="email" required placeholder="seu@email.com" aria-label="Seu e-mail">
        <button class="btn btn-primary" type="submit" data-ripple>
          Quero receber
          <span class="btn-eq"><span></span><span></span><span></span></span>
        </button>
      </form>
      <p class="form-note" id="form-note"></p>
    </div>
  </section>

</div>

<footer>
  <div class="footer-inner">
    <div class="logo">
      <span class="eq"><span></span><span></span><span></span><span></span><span></span></span>
      ONDA
    </div>
    <p class="muted">© 2026 ONDA Áudio. Todos os direitos reservados. Fotos via Unsplash.</p>
    <div class="footer-links">
      <a href="#produtos">Produtos</a>
      <a href="#specs">Especificações</a>
      <a href="#contato">Contato</a>
    </div>
  </div>
</footer>

<script>
  // Sonar ripple effect on interactive buttons
  document.querySelectorAll('[data-ripple]').forEach(btn => {
    btn.style.position = btn.style.position || 'relative';
    btn.addEventListener('click', (e) => {
      const rect = btn.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      const ring = document.createElement('span');
      ring.className = 'ring';
      ring.style.setProperty('--rx', x + 'px');
      ring.style.setProperty('--ry', y + 'px');
      btn.appendChild(ring);
      requestAnimationFrame(() => ring.classList.add('animate'));
      setTimeout(() => ring.remove(), 750);
    });
  });

  // Scroll reveal
  const revealEls = document.querySelectorAll('.reveal');
  if ('IntersectionObserver' in window){
    const io = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting){
          entry.target.classList.add('in');
          io.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15 });
    revealEls.forEach(el => io.observe(el));
  } else {
    revealEls.forEach(el => el.classList.add('in'));
  }

  // Newsletter form (front-end only demo)
  const form = document.getElementById('newsletter-form');
  const note = document.getElementById('form-note');
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    note.textContent = 'Inscrição confirmada. Bem-vindo à ONDA.';
    form.reset();
  });
</script>

</body>
</html>
