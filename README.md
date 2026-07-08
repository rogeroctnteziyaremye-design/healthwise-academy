<!DOCTYPE html>
<html lang="en">
<healthwise-academy>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<!-- EDIT HERE: Browser tab title (shows in Google search results too) -->
<title>Welcome to HealthWise Academy | Simple Health Education</title>
<!-- EDIT HERE: Search engine description (shows under your title in Google) -->
<meta name="description" content="Discover HealthWise Academy — your trusted source for simple, reliable health education. Learn practical tips on prevention, wellness, and healthy living.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --navy-900:#0D2A47;
    --navy-700:#163A5E;
    --navy-600:#1E4A73;
    --leaf-500:#4CAF50;
    --leaf-300:#8BC34A;
    --pulse-blue:#2E86C1;
    --paper:#F5F7F8;
    --paper-card:#FFFFFF;
    --ink:#16232E;
    --ink-soft:#4A5A68;
    --hair:#E1E7EB;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Inter', sans-serif;
    background:var(--paper);
    color:var(--ink);
    line-height:1.65;
  }
  h1,h2,h3,.brand-word{font-family:'Space Grotesk', sans-serif;}
  a{color:inherit;}
  img,svg{display:block;}

  /* ---------- NAV ---------- */
  header{
    position:sticky; top:0; z-index:50;
    background:rgba(245,247,248,0.92);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--hair);
  }
  .nav-inner{
    max-width:1100px; margin:0 auto; padding:16px 24px;
    display:flex; align-items:center; justify-content:space-between;
  }
  .logo-mark{display:flex; align-items:center; gap:10px;}
  .logo-mark span{font-weight:700; font-size:18px; color:var(--navy-900); letter-spacing:-0.02em;}
  .logo-mark span em{font-style:normal; color:var(--leaf-500);}
  .tagline-small{font-size:12px; color:var(--ink-soft); display:none;}
  @media(min-width:640px){.tagline-small{display:block;}}

  /* ---------- HERO ---------- */
  .hero{
    max-width:1100px; margin:0 auto; padding:72px 24px 56px;
    display:grid; grid-template-columns:1.1fr 0.9fr; gap:48px; align-items:center;
  }
  @media(max-width:820px){.hero{grid-template-columns:1fr; padding-top:48px;}}
  .eyebrow{
    display:inline-flex; align-items:center; gap:8px;
    font-size:13px; font-weight:600; color:var(--leaf-500);
    text-transform:uppercase; letter-spacing:0.08em; margin-bottom:18px;
  }
  .eyebrow::before{content:''; width:20px; height:1px; background:var(--leaf-500);}
  h1{
    font-size:clamp(32px,5vw,48px);
    font-weight:700;
    color:var(--navy-900);
    line-height:1.12;
    letter-spacing:-0.02em;
    margin-bottom:20px;
  }
  .hero p.lede{font-size:17px; color:var(--ink-soft); max-width:46ch; margin-bottom:28px;}
  .meta-row{display:flex; gap:16px; font-size:13px; color:var(--ink-soft); flex-wrap:wrap;}
  .meta-row span{display:flex; align-items:center; gap:6px;}

  .hero-art{position:relative; display:flex; justify-content:center;}
  .badge-ring{
    width:280px; height:280px; border-radius:50%;
    background:var(--navy-900);
    display:flex; align-items:center; justify-content:center;
    position:relative;
  }
  .badge-ring::before{
    content:''; position:absolute; inset:-8px; border-radius:50%;
    background:conic-gradient(from 180deg, var(--leaf-500), var(--pulse-blue), var(--leaf-300), var(--leaf-500));
    z-index:-1;
  }
  .pulse-svg{width:70%; height:auto;}
  .pulse-line{
    fill:none; stroke:var(--leaf-300); stroke-width:3; stroke-linecap:round; stroke-linejoin:round;
    stroke-dasharray:340; stroke-dashoffset:340;
    animation:draw 2.4s ease-out forwards 0.3s;
  }
  @keyframes draw{to{stroke-dashoffset:0;}}
  @media(prefers-reduced-motion:reduce){.pulse-line{animation:none; stroke-dashoffset:0;}}

  /* ---------- PILLAR JOURNEY ---------- */
  .journey{
    max-width:1100px; margin:0 auto; padding:8px 24px 64px;
  }
  .journey-track{
    display:grid; grid-template-columns:repeat(4,1fr); gap:0;
    position:relative; border-top:2px solid var(--hair); margin-top:36px; padding-top:0;
  }
  @media(max-width:760px){.journey-track{grid-template-columns:1fr; border-top:none;}}
  .journey-step{
    position:relative; padding:28px 20px 0 0;
    border-right:1px solid var(--hair);
  }
  .journey-step:last-child{border-right:none;}
  @media(max-width:760px){
    .journey-step{border-right:none; border-left:2px solid var(--hair); padding:0 0 28px 20px; margin-left:6px;}
  }
  .journey-dot{
    position:absolute; top:-7px; left:0; width:12px; height:12px; border-radius:50%;
    background:var(--leaf-500); border:3px solid var(--paper);
  }
  @media(max-width:760px){.journey-dot{top:0; left:-7px;}}
  .journey-num{font-size:12px; font-weight:600; color:var(--ink-soft); letter-spacing:0.05em;}
  .journey-step h3{font-size:17px; color:var(--navy-900); margin:8px 0 6px;}
  .journey-step p{font-size:14px; color:var(--ink-soft);}

  /* ---------- ARTICLE ---------- */
  article{
    max-width:720px; margin:0 auto; padding:0 24px 32px;
  }
  article h2{
    font-size:24px; color:var(--navy-900); margin:44px 0 14px; letter-spacing:-0.01em;
  }
  article p{font-size:16px; color:var(--ink); margin-bottom:16px;}
  article ul{margin:0 0 16px 20px;}
  article li{margin-bottom:8px; font-size:16px;}
  .callout{
    background:var(--paper-card); border:1px solid var(--hair); border-left:3px solid var(--leaf-500);
    border-radius:8px; padding:20px 24px; margin:28px 0; font-size:16px; color:var(--ink-soft);
  }
  .callout strong{color:var(--navy-900);}

  .pillar-cards{
    display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin:24px 0 8px;
  }
  @media(max-width:640px){.pillar-cards{grid-template-columns:repeat(2,1fr);}}
  .pcard{
    background:var(--paper-card); border:1px solid var(--hair); border-radius:10px; padding:18px 16px;
  }
  .pcard .ic{width:26px; height:26px; margin-bottom:10px;}
  .pcard h4{font-size:14px; color:var(--navy-900); font-weight:600; margin-bottom:4px;}
  .pcard p{font-size:12.5px; color:var(--ink-soft); margin:0;}

  /* ---------- FAQ ---------- */
  .faq{max-width:720px; margin:0 auto; padding:8px 24px 64px;}
  .faq h2{font-size:24px; color:var(--navy-900); margin-bottom:18px;}
  details{
    border-bottom:1px solid var(--hair); padding:16px 0;
  }
  summary{
    cursor:pointer; font-weight:600; font-size:15.5px; color:var(--navy-900);
    list-style:none; display:flex; justify-content:space-between; align-items:center;
  }
  summary::-webkit-details-marker{display:none;}
  summary::after{content:'+'; font-size:20px; color:var(--leaf-500); font-weight:400;}
  details[open] summary::after{content:'−';}
  details p{margin-top:10px; font-size:14.5px; color:var(--ink-soft);}

  /* ---------- CTA ---------- */
  .cta-band{
    background:var(--navy-900); color:#fff; text-align:center; padding:56px 24px;
  }
  .cta-band h2{font-size:26px; margin-bottom:10px; color:#fff;}
  .cta-band p{color:#B9C7D3; font-size:15px; margin-bottom:24px;}
  .cta-btn{
    display:inline-block; background:var(--leaf-500); color:#0D2A47; font-weight:600;
    padding:12px 28px; border-radius:8px; text-decoration:none; font-size:15px;
  }
  .cta-tag{margin-top:20px; font-size:13px; letter-spacing:0.06em; color:var(--leaf-300); text-transform:uppercase;}

  /* ---------- FOOTER ---------- */
  footer{
    padding:28px 24px; text-align:center; font-size:13px; color:var(--ink-soft);
  }
</style>
</head>
<body>

<header>
  <div class="nav-inner">
    <!-- EDIT HERE: Site name in the top nav -->
    <div class="logo-mark">
      <span>HEALTH<em>WISE</em> ACADEMY</span>
    </div>
    <!-- EDIT HERE: Small tagline next to the logo -->
    <div class="tagline-small">Learn &middot; Prevent &middot; Live Well</div>
  </div>
</header>

<section class="hero">
  <div>
    <!-- EDIT HERE: Small label above the big headline -->
    <div class="eyebrow">Health &amp; Wellness</div>
    <!-- EDIT HERE: Main headline (biggest text on the page) -->
    <h1>Simple, reliable health education for your whole family</h1>
    <!-- EDIT HERE: Intro paragraph under the headline -->
    <p class="lede">Health information online is overwhelming and often hard to trust. HealthWise Academy exists to change that — with straightforward lessons on prevention and wellness you can actually use.</p>
    <!-- EDIT HERE: Byline / read time / credit -->
    <div class="meta-row">
      <span>By HealthWise Academy</span>
      <span>&middot;</span>
      <span>3 min read</span>
      <span>&middot;</span>
      <span>Affiliate N. Roger Octave</span>
    </div>
  </div>
  <div class="hero-art">
    <div class="badge-ring">
      <svg class="pulse-svg" viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
        <path class="pulse-line" d="M0,50 L40,50 L55,20 L70,80 L85,50 L110,50 L118,38 L126,50 L200,50" />
      </svg>
    </div>
  </div>
</section>

<!-- EDIT HERE: The 4-step "Learn / Prevent / Wellness / Live well" strip. Each block below is one step — edit the h3 title and p description, keep the div structure the same. -->
<section class="journey">
  <div class="journey-track">
    <div class="journey-step">
      <div class="journey-dot"></div>
      <div class="journey-num">01</div>
      <h3>Learn</h3>
      <p>Health topics explained clearly, without the jargon.</p>
    </div>
    <div class="journey-step">
      <div class="journey-dot"></div>
      <div class="journey-num">02</div>
      <h3>Prevent</h3>
      <p>Spot risks early and build habits that keep you well.</p>
    </div>
    <div class="journey-step">
      <div class="journey-dot"></div>
      <div class="journey-num">03</div>
      <h3>Wellness</h3>
      <p>Support for the full picture — body, mind, and balance.</p>
    </div>
    <div class="journey-step">
      <div class="journey-dot"></div>
      <div class="journey-num">04</div>
      <h3>Live well</h3>
      <p>A lifestyle built for lasting health, day to day.</p>
    </div>
  </div>
</section>

<!-- ============================================= -->
<!-- MAIN BLOG BODY — this is where most of your future editing happens -->
<!-- To add a brand-new section: copy an <h2>...</h2> plus the <p>...</p> after it, paste it below where you want it, and change the text. -->
<!-- ============================================= -->
<article>
  <!-- EDIT HERE: Section 1 heading -->
  <h2>Our mission</h2>
  <!-- EDIT HERE: Section 1 paragraph -->
  <p>At HealthWise Academy, everything we do is built around three simple pillars: <strong>health education</strong>, <strong>prevention</strong>, and <strong>wellness</strong>. We believe that when people have access to clear, trustworthy health information, they're empowered to make better choices — for themselves and for the people they love.</p>

  <!-- EDIT HERE: Highlighted callout box text -->
  <div class="callout">
    <strong>Our promise:</strong> no confusing medical jargon, no contradictory advice — just simple, reliable lessons you can put to use today.
  </div>

  <!-- EDIT HERE: Section 2 heading -->
  <h2>What you'll find here</h2>
  <!-- EDIT HERE: Section 2 paragraph -->
  <p>Our content is organized around four core areas, each designed to meet you wherever you are on your health journey.</p>

  <!-- EDIT HERE: The 4 small icon cards below (Learn / Prevent / Wellness / Live well) — edit each h4 title and p description -->
  <div class="pillar-cards">
    <div class="pcard">
      <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="#4CAF50" stroke-width="1.8"><path d="M4 4h6a3 3 0 0 1 3 3v13a2.5 2.5 0 0 0-2.5-2.5H4V4Z"/><path d="M20 4h-6a3 3 0 0 0-3 3v13a2.5 2.5 0 0 1 2.5-2.5H20V4Z"/></svg>
      <h4>Learn</h4>
      <p>Easy-to-follow lessons on real health topics.</p>
    </div>
    <div class="pcard">
      <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="#4CAF50" stroke-width="1.8"><path d="M12 3l7 3v6c0 4.5-3 8-7 9-4-1-7-4.5-7-9V6l7-3Z"/><path d="M9 12l2 2 4-4"/></svg>
      <h4>Prevent</h4>
      <p>Practical tips to stay ahead of health issues.</p>
    </div>
    <div class="pcard">
      <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="#2E86C1" stroke-width="1.8"><path d="M12 21s-7-4.6-9.5-9C.7 8.4 2.6 4 6.5 4c2 0 3.5 1.2 5.5 3.3C14 5.2 15.5 4 17.5 4c3.9 0 5.8 4.4 4 8-2.5 4.4-9.5 9-9.5 9Z"/></svg>
      <h4>Wellness</h4>
      <p>Resources for a balanced, healthy lifestyle.</p>
    </div>
    <div class="pcard">
      <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="#4CAF50" stroke-width="1.8"><path d="M12 22s7-4 7-11a7 7 0 0 0-14 0c0 7 7 11 7 11Z"/><path d="M12 8v6"/></svg>
      <h4>Live well</h4>
      <p>Habits and inspiration for lasting health.</p>
    </div>
  </div>

  <!-- EDIT HERE: Section 3 heading -->
  <h2>Why HealthWise Academy?</h2>
  <!-- EDIT HERE: Section 3 paragraph (closing thoughts) -->
  <p>Whether you're looking to build better habits, understand a health topic more clearly, or simply live a little healthier every day, we're here to guide you — one lesson at a time. Simple, reliable health lessons to help you and your family live a healthier life.</p>
</article>

<!-- EDIT HERE: FAQ section. Each <details> block is one question. To add a new question, copy a whole <details>...</details> block, paste it below the last one, and change the summary (question) and p (answer). -->
<section class="faq">
  <h2>Frequently asked questions</h2>
  <details open>
    <summary>What is HealthWise Academy?</summary>
    <p>A health education platform offering simple, reliable lessons on prevention and wellness to help individuals and families live healthier lives.</p>
  </details>
  <details>
    <summary>Who is HealthWise Academy for?</summary>
    <p>Anyone looking for trustworthy, easy-to-understand health information — including families who want practical guidance on prevention and everyday wellness.</p>
  </details>
  <details>
    <summary>What topics does HealthWise Academy cover?</summary>
    <p>Content is organized around four areas: health education, disease prevention, overall wellness, and sustainable healthy living.</p>
  </details>
  <!-- To add another question, paste a new block here, e.g.:
  <details>
    <summary>Your new question?</summary>
    <p>Your answer text.</p>
  </details>
  -->
</section>

<!-- EDIT HERE: Bottom call-to-action band (dark navy section) -->
<div class="cta-band">
  <h2>Ready to start your journey?</h2>
  <p>Explore our latest lessons and take the first step toward a healthier you.</p>
  <!-- EDIT HERE: Button text and link. Replace href="#" with a real link/page when you have one, e.g. href="https://yoursite.com/lessons" -->
  <a class="cta-btn" href="#">Start learning</a>
  <div class="cta-tag">Learn &middot; Prevent &middot; Live Well</div>
</div>

<!-- EDIT HERE: Footer credit line at the very bottom of the page -->
<footer>
  HealthWise Academy &middot; Affiliate N. Roger Octave
</footer>

</body>
</html>
