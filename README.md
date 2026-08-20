<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Renda Extra Aprovada — 11 caminhos reais pra ganhar dinheiro além do salário</title>
<meta name="description" content="Guia prático com 11 caminhos reais e passo a passo pra ganhar dinheiro além do salário — sem fórmula mágica, sem pirâmide, sem promessa vazia.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --forest:#16261C;
    --forest-deep:#0E1811;
    --forest-mid:#20342A;
    --forest-line:rgba(240,235,221,.14);
    --gold:#C79A44;
    --gold-light:#E7C87B;
    --cream:#F2ECDE;
    --cream-deep:#E7DFC9;
    --ink:#1D2118;
    --ink-soft:#565A4B;
    --terracotta:#B6552E;
    --terracotta-light:#EADACB;
    --green-note:#2F4A38;
    --shadow-lg:0 40px 80px -30px rgba(14,24,17,.45);
    --shadow-sm:0 14px 30px -18px rgba(14,24,17,.35);
    --radius-lg:18px;
    --radius-md:12px;
    --radius-sm:7px;
    --maxw:1120px;
  }

  *,*::before,*::after{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--cream);
    color:var(--ink);
    font-family:'Lora',Georgia,serif;
    font-size:17px;
    line-height:1.7;
    -webkit-font-smoothing:antialiased;
  }
  img{max-width:100%;display:block;}
  a{color:inherit;}
  h1,h2,h3,h4{
    font-family:'Space Grotesk',sans-serif;
    margin:0;
    color:var(--forest);
    letter-spacing:-.01em;
  }
  p{margin:0;}
  ul{margin:0;padding:0;list-style:none;}
  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 28px;}

  .eyebrow{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    font-size:.76rem;
    letter-spacing:.16em;
    text-transform:uppercase;
    color:var(--gold);
  }
  .eyebrow::before{
    content:"";
    width:18px;height:1px;
    background:var(--gold);
    display:inline-block;
  }
  .section-head{max-width:640px;margin-bottom:44px;}
  .section-head h2{font-size:clamp(1.7rem,3vw + 1rem,2.5rem);margin-top:14px;line-height:1.15;}
  .section-head p{margin-top:16px;color:var(--ink-soft);font-size:1.05rem;}
  .section-head.center{margin-left:auto;margin-right:auto;text-align:center;}

  /* reveal on scroll */
  .reveal{opacity:0;transform:translateY(22px);transition:opacity .7s ease, transform .7s ease;}
  .reveal.is-visible{opacity:1;transform:translateY(0);}
  @media (prefers-reduced-motion:reduce){
    .reveal{opacity:1;transform:none;transition:none;}
    html{scroll-behavior:auto;}
  }

  /* ---------- BUTTONS ---------- */
  .btn{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    gap:10px;
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    font-size:1rem;
    padding:17px 30px;
    border-radius:8px;
    text-decoration:none;
    cursor:pointer;
    border:1px solid transparent;
    transition:transform .18s ease, box-shadow .18s ease, background .18s ease;
    white-space:nowrap;
  }
  .btn:hover{transform:translateY(-2px);}
  .btn-gold{
    background:linear-gradient(180deg,var(--gold-light),var(--gold));
    color:var(--forest-deep);
    box-shadow:0 16px 30px -12px rgba(199,154,68,.55);
  }
  .btn-gold:hover{box-shadow:0 20px 36px -12px rgba(199,154,68,.7);}
  .btn-ghost{
    background:transparent;
    color:var(--cream);
    border-color:var(--forest-line);
  }
  .btn-ghost:hover{border-color:var(--gold);color:var(--gold-light);}
  .btn-block{width:100%;}
  .btn small{display:block;font-family:'Lora',serif;font-weight:400;font-size:.72rem;opacity:.75;}

  /* ---------- STICKY HEADER ---------- */
  .site-header{
    position:fixed;top:0;left:0;right:0;
    z-index:50;
    padding:14px 0;
    background:rgba(14,24,17,0);
    border-bottom:1px solid transparent;
    transform:translateY(-100%);
    transition:transform .35s ease, background .35s ease, border-color .35s ease;
  }
  .site-header.is-visible{
    transform:translateY(0);
    background:rgba(14,24,17,.92);
    -webkit-backdrop-filter:blur(8px);
    backdrop-filter:blur(8px);
    border-color:var(--forest-line);
  }
  .site-header .wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;}
  .site-header .brand{
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    color:var(--cream);
    font-size:.95rem;
    letter-spacing:.02em;
  }
  .site-header .brand span{color:var(--gold-light);}
  .site-header .btn{padding:11px 20px;font-size:.86rem;}

  /* ================= HERO ================= */
  .hero{
    position:relative;
    background:
      radial-gradient(1100px 620px at 82% -10%, rgba(199,154,68,.16), transparent 60%),
      linear-gradient(180deg,var(--forest-deep),var(--forest) 55%,var(--forest-mid));
    color:var(--cream);
    padding:150px 0 90px;
    overflow:hidden;
  }
  .hero::before{
    content:"";
    position:absolute;inset:0;
    background-image:repeating-linear-gradient(180deg, rgba(240,235,221,.035) 0px, rgba(240,235,221,.035) 1px, transparent 1px, transparent 34px);
    pointer-events:none;
  }
  .hero .wrap{
    position:relative;
    display:grid;
    grid-template-columns:1.05fr .95fr;
    gap:56px;
    align-items:center;
  }
  .hero-badge{
    display:inline-flex;align-items:center;gap:10px;
    border:1px solid var(--forest-line);
    padding:8px 16px;border-radius:999px;
    font-family:'Space Grotesk',sans-serif;
    font-size:.74rem;letter-spacing:.14em;text-transform:uppercase;
    color:var(--gold-light);
    margin-bottom:26px;
  }
  .hero-badge b{color:var(--cream);font-weight:600;letter-spacing:0;text-transform:none;}
  .hero h1{
    font-size:clamp(2.3rem,3.6vw + 1rem,3.6rem);
    line-height:1.08;
    color:var(--cream);
    font-weight:700;
  }
  .hero h1 em{
    font-style:normal;
    color:var(--gold-light);
  }
  .hero .sub{
    margin-top:24px;
    font-size:1.14rem;
    color:rgba(242,236,222,.82);
    max-width:520px;
    line-height:1.65;
  }
  .hero .cta-row{
    margin-top:36px;
    display:flex;
    align-items:center;
    gap:20px;
    flex-wrap:wrap;
  }
  .hero .trust{
    margin-top:30px;
    display:flex;
    gap:22px;
    flex-wrap:wrap;
    font-family:'Space Grotesk',sans-serif;
    font-size:.78rem;
    letter-spacing:.02em;
    color:rgba(242,236,222,.6);
  }
  .hero .trust li{display:flex;align-items:center;gap:8px;}
  .hero .trust li::before{content:"";width:5px;height:5px;border-radius:50%;background:var(--gold);}

  /* ---- cover mockup (signature element) ---- */
  .cover-mock{
    position:relative;
    justify-self:center;
    width:100%;
    max-width:340px;
    aspect-ratio:5/7;
    background:linear-gradient(160deg,#1B2C21,#0E1811 78%);
    border-radius:14px;
    border:1px solid rgba(240,235,221,.12);
    box-shadow:var(--shadow-lg), 0 0 0 10px rgba(14,24,17,.35);
    transform:rotate(3.2deg);
    padding:30px 26px;
    display:flex;
    flex-direction:column;
    justify-content:space-between;
  }
  .cover-mock::after{
    content:"";
    position:absolute;
    inset:10px;
    border:1px solid rgba(199,154,68,.18);
    border-radius:8px;
    pointer-events:none;
  }
  .cover-mock .tag{
    font-family:'Space Grotesk',sans-serif;
    font-size:.62rem;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--gold-light);
  }
  .cover-mock .badge{
    position:absolute;
    top:26px;right:20px;
    width:92px;height:92px;
  }
  .cover-mock .badge-center{
    position:absolute;inset:0;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    text-align:center;
  }
  .cover-mock .badge-center b{
    font-family:'Space Grotesk',sans-serif;
    font-size:1.15rem;color:var(--cream);font-weight:700;line-height:1;
  }
  .cover-mock .badge-center span{
    font-family:'Space Grotesk',sans-serif;
    font-size:.42rem;color:var(--gold-light);letter-spacing:.1em;text-transform:uppercase;margin-top:3px;
  }
  .cover-mock h3{
    font-size:2rem;
    color:var(--cream);
    line-height:.98;
    margin-top:30px;
    font-weight:700;
  }
  .cover-mock h3 .accent{color:var(--gold-light);}
  .cover-mock .quote{
    font-family:'Lora',serif;
    font-style:italic;
    font-size:.78rem;
    color:rgba(242,236,222,.72);
    line-height:1.5;
    margin-top:14px;
    padding-left:12px;
    border-left:2px solid var(--gold);
  }
  .cover-mock .footer-row{
    display:flex;justify-content:space-between;align-items:center;
    font-family:'Space Grotesk',sans-serif;
    font-size:.58rem;letter-spacing:.08em;text-transform:uppercase;
    color:rgba(242,236,222,.45);
    border-top:1px solid rgba(240,235,221,.14);
    padding-top:12px;
  }
  .cover-mock .pill-row{display:flex;gap:6px;flex-wrap:wrap;margin-top:10px;}
  .cover-mock .pill{
    font-family:'Space Grotesk',sans-serif;
    font-size:.55rem;letter-spacing:.04em;
    color:var(--forest-deep);
    background:var(--gold-light);
    padding:4px 8px;border-radius:999px;
  }
  @media (max-width:900px){
    .hero .wrap{grid-template-columns:1fr;text-align:left;}
    .cover-mock{margin-top:8px;max-width:280px;transform:rotate(2deg);}
  }

  /* ================= STATS STRIP ================= */
  .stats-strip{
    background:var(--cream-deep);
    border-bottom:1px solid rgba(29,33,24,.08);
  }
  .stats-strip .wrap{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    padding:34px 28px;
  }
  .stat{
    text-align:center;
    padding:0 14px;
    border-left:1px solid rgba(29,33,24,.1);
  }
  .stat:first-child{border-left:none;}
  .stat b{
    display:block;
    font-family:'Space Grotesk',sans-serif;
    font-size:clamp(1.7rem,2vw + 1rem,2.3rem);
    color:var(--forest);
    font-weight:700;
  }
  .stat span{
    display:block;
    margin-top:4px;
    font-size:.82rem;
    color:var(--ink-soft);
    font-family:'Space Grotesk',sans-serif;
    letter-spacing:.01em;
  }
  @media (max-width:640px){
    .stats-strip .wrap{grid-template-columns:1fr;gap:18px;}
    .stat{border-left:none;border-top:1px solid rgba(29,33,24,.1);padding-top:16px;}
    .stat:first-child{border-top:none;padding-top:0;}
  }

  /* ================= GENERIC SECTIONS ================= */
  .section{padding:90px 0;}
  .section-cream{background:var(--cream);}
  .section-deep{background:var(--cream-deep);}
  .section-forest{
    background:linear-gradient(180deg,var(--forest-mid),var(--forest));
    color:var(--cream);
  }
  .section-forest .section-head h2{color:var(--cream);}
  .section-forest .section-head p{color:rgba(242,236,222,.72);}

  /* ---- problem / intro copy block ---- */
  .lede{
    max-width:760px;
  }
  .lede blockquote{
    font-family:'Lora',serif;
    font-style:italic;
    font-size:1.3rem;
    line-height:1.55;
    color:var(--forest);
    border-left:3px solid var(--gold);
    padding-left:22px;
    margin:0 0 30px;
  }
  .lede p{color:var(--ink-soft);font-size:1.06rem;margin-bottom:18px;}
  .lede p strong{color:var(--ink);}

  /* ---- compare table ---- */
  .compare{
    margin-top:44px;
    border-radius:var(--radius-md);
    overflow:hidden;
    box-shadow:var(--shadow-sm);
    border:1px solid rgba(29,33,24,.08);
  }
  .compare table{width:100%;border-collapse:collapse;background:var(--cream);}
  .compare th{
    text-align:left;
    font-family:'Space Grotesk',sans-serif;
    font-size:.78rem;
    letter-spacing:.08em;
    text-transform:uppercase;
    background:var(--forest);
    color:var(--cream);
    padding:16px 22px;
    font-weight:600;
  }
  .compare td{
    padding:15px 22px;
    border-top:1px solid rgba(29,33,24,.08);
    font-size:.98rem;
    vertical-align:top;
  }
  .compare td:first-child{color:var(--forest);font-weight:500;}
  .compare td:last-child{color:var(--ink-soft);}
  .compare tr td:first-child::before{content:"✓  ";color:var(--gold);font-weight:700;}
  .compare tr td:last-child::before{content:"✕  ";color:var(--terracotta);font-weight:700;}
  @media (max-width:640px){
    .compare th:nth-child(1),.compare td:nth-child(1){display:none;}
  }

  /* ---- 11 paths grid ---- */
  .paths-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
  }
  .path-card{
    background:var(--cream);
    border:1px solid rgba(29,33,24,.08);
    border-radius:var(--radius-md);
    padding:26px 24px;
    display:flex;
    flex-direction:column;
    gap:14px;
    transition:transform .2s ease, box-shadow .2s ease, border-color .2s ease;
  }
  .path-card:hover{transform:translateY(-4px);box-shadow:var(--shadow-sm);border-color:rgba(199,154,68,.4);}
  .path-num{
    width:44px;height:44px;
    border-radius:50%;
    background:var(--forest);
    border:1px dashed var(--gold);
    color:var(--gold-light);
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    font-size:.9rem;
    display:flex;align-items:center;justify-content:center;
  }
  .path-card h4{font-size:1.08rem;line-height:1.3;}
  .path-card p{color:var(--ink-soft);font-size:.92rem;line-height:1.55;flex-grow:1;}
  .path-chip{
    align-self:flex-start;
    font-family:'Space Grotesk',sans-serif;
    font-size:.72rem;
    font-weight:600;
    letter-spacing:.02em;
    background:var(--cream-deep);
    color:var(--forest);
    padding:6px 12px;
    border-radius:999px;
  }
  @media (max-width:900px){.paths-grid{grid-template-columns:repeat(2,1fr);}}
  @media (max-width:600px){.paths-grid{grid-template-columns:1fr;}}

  .paths-note{
    margin-top:34px;
    display:flex;
    gap:16px;
    align-items:flex-start;
    background:var(--cream);
    border-left:3px solid var(--gold);
    border-radius:0 var(--radius-sm) var(--radius-sm) 0;
    padding:18px 22px;
    max-width:720px;
  }
  .paths-note p{color:var(--ink-soft);font-size:.94rem;}
  .paths-note strong{color:var(--forest);}

  /* ---- mistakes strip ---- */
  .mistakes-list{
    margin-top:36px;
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:12px 30px;
  }
  .mistakes-list li{
    display:flex;
    align-items:baseline;
    gap:12px;
    padding:12px 0;
    border-bottom:1px solid var(--forest-line);
    font-family:'Space Grotesk',sans-serif;
    font-size:.96rem;
    color:rgba(242,236,222,.88);
  }
  .mistakes-list li b{color:var(--gold-light);font-size:.85rem;min-width:20px;}
  @media (max-width:700px){.mistakes-list{grid-template-columns:1fr;}}

  /* ---- examples grid ---- */
  .examples-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:18px;
  }
  .example-card{
    background:var(--cream);
    border-left:3px solid var(--green-note);
    border-radius:0 var(--radius-md) var(--radius-md) 0;
    padding:22px 24px;
    box-shadow:var(--shadow-sm);
  }
  .example-card .who{
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    font-size:.95rem;
    color:var(--forest);
    margin-bottom:8px;
  }
  .example-card .who span{
    font-weight:400;
    color:var(--ink-soft);
    font-family:'Lora',serif;
    font-size:.85rem;
  }
  .example-card p{font-size:.92rem;color:var(--ink-soft);font-style:italic;line-height:1.6;}
  @media (max-width:900px){.examples-grid{grid-template-columns:1fr 1fr;}}
  @media (max-width:600px){.examples-grid{grid-template-columns:1fr;}}
  .examples-disclaimer{
    margin-top:26px;
    font-size:.84rem;
    color:var(--ink-soft);
    max-width:640px;
  }

  /* ---- fit / not fit ---- */
  .fit-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:22px;
  }
  .fit-card{
    padding:30px 28px;
    border-radius:var(--radius-md);
  }
  .fit-card.yes{background:var(--cream);border:1px solid rgba(47,74,56,.25);}
  .fit-card.no{background:var(--terracotta-light);border:1px solid rgba(182,85,46,.22);}
  .fit-card h4{font-size:1.05rem;margin-bottom:16px;}
  .fit-card li{
    display:flex;gap:10px;align-items:flex-start;
    font-size:.95rem;color:var(--ink-soft);
    padding:8px 0;
  }
  .fit-card.yes li::before{content:"✓";color:var(--green-note);font-weight:700;font-family:'Space Grotesk',sans-serif;}
  .fit-card.no li::before{content:"✕";color:var(--terracotta);font-weight:700;font-family:'Space Grotesk',sans-serif;}
  @media (max-width:700px){.fit-grid{grid-template-columns:1fr;}}

  /* ---- table of contents ---- */
  .toc-list{
    margin-top:10px;
    border-top:1px solid rgba(29,33,24,.1);
  }
  .toc-list li{
    display:flex;
    align-items:baseline;
    gap:16px;
    padding:14px 0;
    border-bottom:1px solid rgba(29,33,24,.1);
  }
  .toc-list .n{
    font-family:'Space Grotesk',sans-serif;
    color:var(--gold);
    font-weight:700;
    font-size:.85rem;
    min-width:26px;
  }
  .toc-list .t{font-family:'Space Grotesk',sans-serif;font-weight:500;color:var(--forest);flex-grow:1;font-size:.98rem;}
  .toc-list .p{font-family:'Space Grotesk',sans-serif;color:var(--ink-soft);font-size:.82rem;}

  /* ---- guarantee ---- */
  .guarantee-box{
    display:grid;
    grid-template-columns:auto 1fr;
    gap:34px;
    align-items:center;
    background:var(--cream);
    border-radius:var(--radius-lg);
    padding:44px;
    box-shadow:var(--shadow-sm);
    border:1px solid rgba(29,33,24,.08);
  }
  .guarantee-num{
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    font-size:4.2rem;
    color:var(--forest);
    line-height:1;
    text-align:center;
  }
  .guarantee-num span{
    display:block;
    font-size:.72rem;
    letter-spacing:.12em;
    text-transform:uppercase;
    color:var(--gold);
    margin-top:6px;
    font-weight:600;
  }
  .guarantee-box h3{font-size:1.3rem;margin-bottom:10px;}
  .guarantee-box p{color:var(--ink-soft);font-size:.98rem;}
  @media (max-width:640px){
    .guarantee-box{grid-template-columns:1fr;text-align:center;padding:34px 26px;}
  }

  /* ---- offer / pricing ---- */
  .offer-wrap{
    display:flex;
    justify-content:center;
  }
  .offer-card{
    width:100%;
    max-width:480px;
    background:linear-gradient(165deg,var(--forest-mid),var(--forest-deep));
    color:var(--cream);
    border-radius:var(--radius-lg);
    padding:44px 40px;
    box-shadow:var(--shadow-lg);
    border:1px solid rgba(199,154,68,.3);
    position:relative;
    overflow:hidden;
  }
  .offer-card::before{
    content:"";
    position:absolute;top:-40%;right:-30%;
    width:60%;height:80%;
    background:radial-gradient(circle,rgba(199,154,68,.22),transparent 70%);
  }
  .offer-card .tag-line{
    font-family:'Space Grotesk',sans-serif;
    font-size:.74rem;letter-spacing:.14em;text-transform:uppercase;
    color:var(--gold-light);
  }
  .offer-card h3{color:var(--cream);font-size:1.5rem;margin-top:10px;}
  .offer-price{display:flex;align-items:baseline;gap:12px;margin-top:22px;}
  .offer-price .old{
    font-family:'Space Grotesk',sans-serif;
    font-size:1.1rem;
    color:rgba(242,236,222,.5);
    text-decoration:line-through;
  }
  .offer-price .new{
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    font-size:2.7rem;
    color:var(--gold-light);
  }
  .offer-price .cents{font-size:1.3rem;}
  .offer-note{font-size:.82rem;color:rgba(242,236,222,.55);margin-top:4px;}
  .offer-list{margin-top:26px;display:flex;flex-direction:column;gap:12px;}
  .offer-list li{
    display:flex;gap:10px;align-items:flex-start;
    font-size:.94rem;color:rgba(242,236,222,.9);
  }
  .offer-list li::before{content:"✓";color:var(--gold-light);font-weight:700;font-family:'Space Grotesk',sans-serif;}
  .offer-card .btn{margin-top:30px;}
  .offer-pay{
    margin-top:16px;
    text-align:center;
    font-family:'Space Grotesk',sans-serif;
    font-size:.76rem;
    letter-spacing:.04em;
    color:rgba(242,236,222,.55);
  }

  /* ---- faq ---- */
  .faq-list{max-width:760px;}
  .faq-item{
    border-bottom:1px solid rgba(29,33,24,.12);
  }
  .faq-item summary{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:20px;
    padding:22px 0;
    cursor:pointer;
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    font-size:1.02rem;
    color:var(--forest);
    list-style:none;
  }
  .faq-item summary::-webkit-details-marker{display:none;}
  .faq-item summary::after{
    content:"+";
    font-size:1.4rem;
    color:var(--gold);
    flex-shrink:0;
    transition:transform .25s ease;
  }
  .faq-item[open] summary::after{transform:rotate(45deg);}
  .faq-item .a{
    padding:0 0 24px;
    color:var(--ink-soft);
    font-size:.98rem;
    max-width:660px;
  }

  /* ---- final cta ---- */
  .final-cta{text-align:center;}
  .final-cta blockquote{
    font-family:'Lora',serif;
    font-style:italic;
    font-size:1.3rem;
    line-height:1.6;
    color:var(--cream);
    max-width:640px;
    margin:0 auto 34px;
  }
  .final-cta h2{color:var(--cream);font-size:clamp(1.7rem,3vw + 1rem,2.5rem);margin-bottom:20px;}

  /* ---- footer ---- */
  .site-footer{
    background:var(--forest-deep);
    color:rgba(242,236,222,.55);
    padding:50px 0 34px;
    font-size:.84rem;
  }
  .site-footer .brand{
    font-family:'Space Grotesk',sans-serif;
    color:var(--cream);
    font-weight:700;
    font-size:1rem;
    margin-bottom:16px;
  }
  .site-footer p{line-height:1.7;max-width:760px;margin-bottom:14px;}
  .site-footer .legal-box{
    border-top:1px solid var(--forest-line);
    margin-top:24px;
    padding-top:20px;
    font-size:.78rem;
    color:rgba(242,236,222,.4);
  }

  @media (max-width:900px){
    .paths-grid,.examples-grid{grid-template-columns:1fr 1fr;}
  }
</style>
</head>
<body>

<header class="site-header" id="siteHeader">
  <div class="wrap">
    <div class="brand">Renda Extra <span>Aprovada</span></div>
    <a href="#oferta" class="btn btn-gold">Quero o guia</a>
  </div>
</header>

<!-- ================= HERO ================= -->
<section class="hero">
  <div class="wrap">
    <div>
      <div class="hero-badge">🡒 <b>E-book</b> · dinheiro &amp; renda extra</div>
      <h1>Seu salário não vai aumentar.<br>Mas a sua <em>renda</em>, pode.</h1>
      <p class="sub">Um guia prático com <strong style="color:#F2ECDE">11 caminhos reais</strong>, passo a passo, pra você ganhar dinheiro além do salário — sem fórmula mágica, sem pirâmide disfarçada de oportunidade, sem promessa vazia.</p>
      <div class="cta-row">
        <a href="#oferta" class="btn btn-gold">Quero o guia agora</a>
        <a href="#caminhos" class="btn btn-ghost">Ver os 11 caminhos</a>
      </div>
      <ul class="trust">
        <li>PDF digital · 34 páginas</li>
        <li>1ª edição · 2026</li>
        <li>Acesso imediato</li>
        <li>Garantia de 7 dias</li>
      </ul>
    </div>

    <div class="cover-mock" aria-hidden="true">
      <svg class="badge" viewBox="0 0 100 100">
        <defs>
          <path id="ringPath" d="M 50,50 m -38,0 a 38,38 0 1,1 76,0 a 38,38 0 1,1 -76,0" />
        </defs>
        <circle cx="50" cy="50" r="45" fill="none" stroke="rgba(199,154,68,.5)" stroke-width="1" stroke-dasharray="2 3"/>
        <text font-family="Space Grotesk, sans-serif" font-size="4.6" fill="#E7C87B" letter-spacing="1.5">
          <textPath href="#ringPath" startOffset="0%">MÉTODO TESTADO • PASSO A PASSO • MÉTODO TESTADO • PASSO A PASSO •</textPath>
        </text>
      </svg>
      <div class="badge-center" style="top:26px;right:20px;position:absolute;width:92px;height:92px;">
        <b>11x</b>
        <span>caminhos</span>
      </div>

      <div>
        <span class="tag">e-book · dinheiro &amp; renda extra</span>
        <h3>RENDA<br>EXTRA<br><span class="accent">APROVADA</span></h3>
      </div>

      <div>
        <p class="quote">Guia prático com passo a passo pra ganhar dinheiro além do seu salário.</p>
        <div class="pill-row">
          <span class="pill">11 caminhos reais</span>
          <span class="pill">passo a passo</span>
        </div>
        <div class="footer-row" style="margin-top:20px;">
          <span>1ª edição · 2026</span>
          <span>Guia digital</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= STATS ================= -->
<div class="stats-strip">
  <div class="wrap">
    <div class="stat"><b>11</b><span>caminhos de renda passo a passo</span></div>
    <div class="stat"><b>7</b><span>erros comuns pra você evitar</span></div>
    <div class="stat"><b>30</b><span>dias no seu plano de ação</span></div>
  </div>
</div>

<!-- ================= PROBLEMA ================= -->
<section class="section section-cream reveal">
  <div class="wrap">
    <div class="lede">
      <span class="eyebrow">A realidade</span>
      <blockquote>Salário não é mais suficiente pra quase ninguém — e isso não é fracasso pessoal, é matemática.</blockquote>
      <p>Se você chegou até aqui, provavelmente já sente isso na pele: o salário cai, as contas continuam chegando, e sobra pouco — ou nada — no fim do mês.</p>
      <p><strong>Você não está sozinho.</strong> A diferença entre quem continua travado nessa sensação e quem sai dela não é sorte, nem um golpe de genialidade — é ter um mapa e seguir ele com consistência.</p>
      <p>O <strong>Renda Extra Aprovada</strong> é esse mapa: 11 caminhos reais e testados por milhares de brasileiros pra ganhar dinheiro além do salário — alguns 100% digitais, outros que usam o que você já tem em casa, outros que exigem só o seu tempo livre.</p>
    </div>

    <div class="compare">
      <table>
        <thead>
          <tr><th>O que este guia entrega</th><th>O que ele não promete</th></tr>
        </thead>
        <tbody>
          <tr><td>Passo a passo aplicável ainda esta semana</td><td>Ficar rico da noite pro dia</td></tr>
          <tr><td>Faixas de ganho realistas, com contexto</td><td>Um número garantido de renda mensal</td></tr>
          <tr><td>Caminhos testados por pessoas reais</td><td>Um "segredo" que ninguém mais conhece</td></tr>
          <tr><td>Um capítulo pra te ajudar a escolher por onde começar</td><td>Uma fórmula única que serve pra todo mundo igual</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- ================= OS 11 CAMINHOS ================= -->
<section class="section section-deep reveal" id="caminhos">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">Dentro do guia</span>
      <h2>11 caminhos. Um passo a passo pra cada um.</h2>
      <p>Você não precisa aplicar todos ao mesmo tempo. O Capítulo 1 existe pra te ajudar a escolher, com base no seu tempo, sua habilidade e seu capital disponível, por onde vale a pena começar.</p>
    </div>

    <div class="paths-grid">
      <div class="path-card"><div class="path-num">01</div><h4>Descubra seu ponto de partida</h4><p>O filtro de 3 perguntas pra você escolher por onde começar, sem se perder tentando tudo ao mesmo tempo.</p><span class="path-chip">Ponto de partida</span></div>
      <div class="path-card"><div class="path-num">02</div><h4>Freelancer: venda suas habilidades online</h4><p>Transforme uma habilidade que você já tem em serviço — redação, design, edição, tradução — sem sair de casa.</p><span class="path-chip">R$ 300 – R$ 2.000+/mês</span></div>
      <div class="path-card"><div class="path-num">03</div><h4>Marketplaces e brechó digital</h4><p>Comece pelo que já está parado na sua casa. É o jeito mais rápido de colocar dinheiro no bolso ainda essa semana.</p><span class="path-chip">R$ 150 – R$ 1.200/mês</span></div>
      <div class="path-card"><div class="path-num">04</div><h4>Redes sociais: transforme audiência em renda</h4><p>Fundo de criador, parcerias com marcas e produto próprio — mesmo com audiência pequena e engajada.</p><span class="path-chip">Muito variável</span></div>
      <div class="path-card"><div class="path-num">05</div><h4>Marketing de afiliados</h4><p>Indique produtos que você confia e receba comissão por venda — com transparência, sem virar pirâmide.</p><span class="path-chip">R$ 100 – R$ 1.500+/mês</span></div>
      <div class="path-card"><div class="path-num">06</div><h4>Infoprodutos: crie seu próprio produto digital</h4><p>E-books, planilhas, templates e minicursos — empacote o que você já sabe num produto que vende sem você presente.</p><span class="path-chip">Depende da audiência</span></div>
      <div class="path-card"><div class="path-num">07</div><h4>Apps de renda extra</h4><p>Delivery, transporte e microtarefas. O caminho mais imediato: cadastro, aprovação e você já começa hoje.</p><span class="path-chip">R$ 400 – R$ 2.500/mês</span></div>
      <div class="path-card"><div class="path-num">08</div><h4>Aulas e consultorias</h4><p>Venda atenção individual pelo que você já sabe fazer bem — sem precisar de diploma de professor.</p><span class="path-chip">R$ 40 – R$ 150/hora</span></div>
      <div class="path-card"><div class="path-num">09</div><h4>Serviços locais</h4><p>Limpeza, passeio com pets, pequenos reparos, marmitas. Seu primeiro cliente pode morar na rua ao lado.</p><span class="path-chip">R$ 300 – R$ 1.800/mês</span></div>
      <div class="path-card"><div class="path-num">10</div><h4>Alugue o que você já tem</h4><p>Quarto vago, ferramenta parada, vaga de garagem — tudo isso é capital parado esperando pra render.</p><span class="path-chip">Varia por item</span></div>
      <div class="path-card"><div class="path-num">11</div><h4>Organize e multiplique o dinheiro extra</h4><p>A parte que ninguém ensina: separar, proteger e fazer esse dinheiro extra render de verdade.</p><span class="path-chip">Ferramenta financeira</span></div>
    </div>

    <div class="paths-note">
      <p><strong>Combinado:</strong> escolha 1 caminho pra testar nos próximos 14 dias antes de partir pro próximo. Renda extra se constrói em camadas, não em surtos de motivação que duram três dias.</p>
    </div>
  </div>
</section>

<!-- ================= 7 ERROS ================= -->
<section class="section section-forest reveal">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">Antes de aplicar qualquer método</span>
      <h2>7 erros que atrasam sua renda extra</h2>
      <p>Depois de acompanhar os onze caminhos, alguns tropeços se repetem — não importa qual método a pessoa escolheu. O guia mostra como evitar cada um deles.</p>
    </div>
    <ul class="mistakes-list">
      <li><b>01</b> Tentar todos os métodos ao mesmo tempo</li>
      <li><b>02</b> Cobrar barato demais e nunca reajustar</li>
      <li><b>03</b> Misturar a renda extra com a conta principal</li>
      <li><b>04</b> Desistir antes da quarta ou quinta tentativa</li>
      <li><b>05</b> Focar só na venda e esquecer da experiência do cliente</li>
      <li><b>06</b> Cair em promessa de dinheiro fácil</li>
      <li><b>07</b> Não guardar nada do que ganha</li>
    </ul>
  </div>
</section>

<!-- ================= PRÉVIA / EXEMPLOS ================= -->
<section class="section section-cream reveal">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">O que você encontra dentro</span>
      <h2>Exemplos práticos, do jeito que estão no e-book</h2>
      <p>Cada capítulo termina com um exemplo prático mostrando o caminho funcionando na vida real — do primeiro passo ao resultado depois de alguns meses.</p>
    </div>

    <div class="examples-grid">
      <div class="example-card"><div class="who">Marina <span>· professora, Capítulo 1</span></div><p>"4 horas livres por semana e nenhum capital sobrando. Escolheu começar pelo Capítulo 4 por já ter um perfil ativo no Instagram — e só depois partiu pro Capítulo 6."</p></div>
      <div class="example-card"><div class="who">Diego <span>· freelancer, Capítulo 2</span></div><p>"Começou oferecendo edição de vídeo por R$40 no 99Freelas. Depois de 12 entregas bem avaliadas, hoje cobra R$120 — e tem lista de espera."</p></div>
      <div class="example-card"><div class="who">Bruna <span>· desapego, Capítulo 3</span></div><p>"Separou 30 peças de roupa que não usava mais e vendeu tudo em 3 semanas no Enjoei — R$680 que viraram capital pra começar a revender."</p></div>
      <div class="example-card"><div class="who">Anderson <span>· apps, Capítulo 7</span></div><p>"Roda Uber e 99 só nos horários de almoço e depois do trabalho — dois períodos que já garantem uma renda extra fixa todo mês."</p></div>
      <div class="example-card"><div class="who">Letícia <span>· aulas, Capítulo 8</span></div><p>"Começou dando aula de inglês pro vizinho por R$30 a hora. Seis meses depois, com agenda cheia por indicação, já cobra R$70."</p></div>
      <div class="example-card"><div class="who">Vinícius <span>· organização, Capítulo 11</span></div><p>"Separou 10% de cada renda extra recebida numa conta digital apartada, sem exceção. Em oito meses, formou a primeira reserva de emergência da vida."</p></div>
    </div>
    <p class="examples-disclaimer">Estes são exemplos ilustrativos usados dentro do e-book pra mostrar cada caminho na prática — não são depoimentos de compradores. Resultados dependem de esforço, tempo disponível, mercado local e outros fatores fora do nosso controle.</p>
  </div>
</section>

<!-- ================= PRA QUEM É ================= -->
<section class="section section-deep reveal">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">Antes de decidir</span>
      <h2>Esse guia é pra você?</h2>
    </div>
    <div class="fit-grid">
      <div class="fit-card yes">
        <h4>É pra você se:</h4>
        <ul>
          <li>Tem pouco tempo, mas quer algo que realmente funcione</li>
          <li>Prefere passo a passo real a "dicas soltas" de rede social</li>
          <li>Já cansou de esperar aumento e quer agir agora</li>
          <li>Topa testar 1 caminho por 14 dias antes de decidir se funciona</li>
        </ul>
      </div>
      <div class="fit-card no">
        <h4>Não é pra você se:</h4>
        <ul>
          <li>Procura fórmula de ficar rico da noite pro dia</li>
          <li>Não pretende aplicar nada do que ler</li>
          <li>Está atrás de esquema de pirâmide disfarçado de oportunidade</li>
          <li>Espera um número garantido de renda mensal</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ================= SUMÁRIO ================= -->
<section class="section section-cream reveal">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">Transparência total</span>
      <h2>Veja tudo que está incluso</h2>
      <p>Sumário completo do e-book — sem letras miúdas escondidas.</p>
    </div>
    <ul class="toc-list">
      <li><span class="n">00</span><span class="t">Introdução — Por que a renda extra muda o jogo</span><span class="p">pág. 4</span></li>
      <li><span class="n">01</span><span class="t">Antes de começar: descubra seu ponto de partida</span><span class="p">pág. 6</span></li>
      <li><span class="n">02</span><span class="t">Freelancer: venda suas habilidades online</span><span class="p">pág. 8</span></li>
      <li><span class="n">03</span><span class="t">Marketplaces e brechó digital</span><span class="p">pág. 10</span></li>
      <li><span class="n">04</span><span class="t">Redes sociais: transforme audiência em renda</span><span class="p">pág. 12</span></li>
      <li><span class="n">05</span><span class="t">Marketing de afiliados</span><span class="p">pág. 14</span></li>
      <li><span class="n">06</span><span class="t">Infoprodutos: crie o seu próprio produto digital</span><span class="p">pág. 16</span></li>
      <li><span class="n">07</span><span class="t">Apps de renda extra: delivery, transporte e microtarefas</span><span class="p">pág. 18</span></li>
      <li><span class="n">08</span><span class="t">Aulas e consultorias: venda o que você sabe</span><span class="p">pág. 20</span></li>
      <li><span class="n">09</span><span class="t">Serviços locais: sua habilidade no dia a dia</span><span class="p">pág. 22</span></li>
      <li><span class="n">10</span><span class="t">Alugue o que você já tem</span><span class="p">pág. 24</span></li>
      <li><span class="n">11</span><span class="t">Organize e multiplique o dinheiro extra</span><span class="p">pág. 26</span></li>
      <li><span class="n">+</span><span class="t">7 erros que atrasam sua renda extra</span><span class="p">pág. 27</span></li>
      <li><span class="n">+</span><span class="t">Referência rápida de plataformas citadas</span><span class="p">pág. 28</span></li>
      <li><span class="n">+</span><span class="t">Perguntas frequentes</span><span class="p">pág. 30</span></li>
      <li><span class="n">+</span><span class="t">Conclusão — seu plano de ação de 30 dias</span><span class="p">pág. 32</span></li>
    </ul>
  </div>
</section>

<!-- ================= GARANTIA ================= -->
<section class="section section-deep reveal">
  <div class="wrap">
    <div class="guarantee-box">
      <div class="guarantee-num">7<span>dias</span></div>
      <div>
        <h3>Garantia incondicional — porque é lei, não favor</h3>
        <p>Toda compra feita fora de loja física, o que inclui compras digitais, tem direito ao <strong>direito de arrependimento</strong> previsto no Artigo 49 do Código de Defesa do Consumidor. Você tem até 7 dias corridos após a compra pra desistir, por qualquer motivo, e recebe o valor de volta integralmente. Sem letra miúda, sem pergunta.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= OFERTA ================= -->
<section class="section section-cream reveal" id="oferta">
  <div class="wrap">
    <div class="section-head center" style="margin-left:auto;margin-right:auto;">
      <span class="eyebrow">Acesso imediato</span>
      <h2>Comece a construir sua renda extra ainda hoje</h2>
      <p>Pagamento único. Sem mensalidade. Leia no computador, tablet ou celular assim que a compra for confirmada.</p>
    </div>

    <div class="offer-wrap">
      <div class="offer-card">
        <span class="tag-line">Renda extra aprovada</span>
        <h3>E-book completo · 34 páginas</h3>

        <div class="offer-price">
          <span class="old">De R$ 47,00</span>
          <span class="new">R$ 19<span class="cents">,90</span></span>
        </div>
        <p class="offer-note">Preço de lançamento · pagamento único</p>

        <ul class="offer-list">
          <li>E-book digital em PDF, 34 páginas</li>
          <li>11 caminhos de renda extra, cada um com passo a passo</li>
          <li>Faixas reais de quanto dá pra ganhar em cada caminho</li>
          <li>Tabela de referência rápida de plataformas</li>
          <li>Plano de ação de 30 dias pra sair do zero</li>
          <li>Acesso imediato após a confirmação do pagamento</li>
          <li>Garantia de 7 dias — direito de arrependimento</li>
        </ul>

        <a href="#" class="btn btn-gold btn-block">Quero começar agora</a>
        <p class="offer-pay">Pix · Cartão de crédito · Boleto</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= FAQ ================= -->
<section class="section section-deep reveal">
  <div class="wrap">
    <div class="section-head">
      <span class="eyebrow">Perguntas frequentes</span>
      <h2>Antes de você perguntar</h2>
    </div>

    <div class="faq-list">
      <details class="faq-item" open>
        <summary>Preciso abrir empresa (CNPJ) pra começar?</summary>
        <div class="a">Não, pra maioria dos caminhos deste guia. Você pode testar e validar a ideia primeiro como pessoa física; formalizar — geralmente como MEI — passa a fazer sentido quando a renda já é recorrente e você precisa emitir nota ou abrir conta PJ.</div>
      </details>
      <details class="faq-item">
        <summary>Quanto tempo leva pra ver o primeiro resultado?</summary>
        <div class="a">Varia por caminho, mas a maioria dos métodos deste guia leva de 2 a 8 semanas pra gerar a primeira venda ou o primeiro pagamento real. Desconfie de qualquer promessa de resultado em 24 ou 48 horas.</div>
      </details>
      <details class="faq-item">
        <summary>Posso combinar mais de um caminho ao mesmo tempo?</summary>
        <div class="a">Sim, e com o tempo é até recomendado — mas comece por um só. Dividir atenção entre vários métodos logo no início costuma atrasar o primeiro resultado de todos eles.</div>
      </details>
      <details class="faq-item">
        <summary>Preciso investir dinheiro pra começar?</summary>
        <div class="a">A maioria dos caminhos deste guia pode começar com R$0. Alguns, como revenda ou aluguel, se beneficiam de um pequeno investimento — mas nenhum deles exige isso só pra testar a ideia.</div>
      </details>
      <details class="faq-item">
        <summary>Como declaro essa renda extra no Imposto de Renda?</summary>
        <div class="a">Depende do valor e da regularidade, e as regras de isenção e obrigatoriedade mudam de ano a ano. Consulte a Receita Federal ou um contador pra confirmar a sua situação específica.</div>
      </details>
      <details class="faq-item">
        <summary>E se eu não tiver nenhuma habilidade especial?</summary>
        <div class="a">Você tem mais do que imagina. O Capítulo 1 existe justamente pra te ajudar a enxergar isso — de organizar uma planilha a passear com cachorro, quase tudo é uma habilidade que alguém paga pra não precisar fazer.</div>
      </details>
      <details class="faq-item">
        <summary>Qual desses caminhos rende mais rápido?</summary>
        <div class="a">Apps de entrega e transporte (Capítulo 7) costumam gerar o primeiro dinheiro mais rápido, já que o pagamento cai no mesmo dia ou na mesma semana. Caminhos como infoprodutos e redes sociais rendem mais devagar no início, mas crescem sem depender do seu tempo presente.</div>
      </details>
      <details class="faq-item">
        <summary>Preciso ter muitos seguidores pra monetizar redes sociais?</summary>
        <div class="a">Não necessariamente. Parcerias locais e afiliação costumam funcionar bem com audiências pequenas e engajadas — o que mais importa pra marca é a proximidade e a confiança que você tem com quem te segue, não só o número total.</div>
      </details>
      <details class="faq-item">
        <summary>Posso aplicar esses caminhos morando em cidade pequena?</summary>
        <div class="a">Sim. Os caminhos digitais (Capítulos 2, 4, 5 e 6) não dependem de localização. Os caminhos locais (Capítulos 9 e 10) até se beneficiam de cidades menores, onde a concorrência costuma ser mais baixa.</div>
      </details>
      <details class="faq-item">
        <summary>Preciso escolher só um caminho pra sempre?</summary>
        <div class="a">Não. É comum trocar ou combinar caminhos conforme sua rotina muda. O importante é dar tempo suficiente pra cada tentativa antes de decidir se ela funciona ou não pra você.</div>
      </details>
    </div>
  </div>
</section>

<!-- ================= CTA FINAL ================= -->
<section class="section section-forest reveal final-cta">
  <div class="wrap">
    <blockquote>"Nenhum dos onze caminhos deste guia é sobre sorte. São sobre escolher um, aplicar o passo a passo, ajustar com o resultado real, e repetir — semana após semana — até virar hábito."</blockquote>
    <h2>Um caminho de cada vez. Um passo de cada vez.</h2>
    <a href="#oferta" class="btn btn-gold">Quero o Renda Extra Aprovada</a>
  </div>
</section>

<!-- ================= FOOTER ================= -->
<footer class="site-footer">
  <div class="wrap">
    <div class="brand">Renda Extra Aprovada</div>
    <p>Este e-book tem caráter educativo e informativo. As estratégias apresentadas refletem práticas comuns do mercado brasileiro de renda extra, mas não constituem consultoria financeira, contábil, jurídica ou de investimentos personalizada. Resultados dependem de esforço, tempo disponível, mercado local, concorrência e outros fatores fora do nosso controle — nenhum valor de ganho é garantido.</p>
    <p>Antes de tomar decisões financeiras importantes — principalmente sobre investimentos, empréstimos ou abertura de empresa — procure um profissional qualificado.</p>
    <div class="legal-box">© 2026 Renda Extra Aprovada. Todos os direitos reservados. Uso pessoal; redistribuição não autorizada não é permitida.</div>
  </div>
</footer>

<script>
  // sticky header reveal
  var header = document.getElementById('siteHeader');
  var heroH = document.querySelector('.hero').offsetHeight;
  window.addEventListener('scroll', function(){
    if(window.scrollY > heroH * 0.6){ header.classList.add('is-visible'); }
    else{ header.classList.remove('is-visible'); }
  });

  // scroll reveal
  var revealEls = document.querySelectorAll('.reveal');
  if('IntersectionObserver' in window){
    var io = new IntersectionObserver(function(entries){
      entries.forEach(function(entry){
        if(entry.isIntersecting){
          entry.target.classList.add('is-visible');
          io.unobserve(entry.target);
        }
      });
    }, {threshold:.12});
    revealEls.forEach(function(el){ io.observe(el); });
  } else {
    revealEls.forEach(function(el){ el.classList.add('is-visible'); });
  }
</script>

</body>
</html>
