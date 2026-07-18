!DOCTYPE html>
<html lang="si">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>සහතික පත්‍ර ප්‍රදානෝත්සව — සැලසුම් යෝජනාව</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Sinhala:wght@400;500;600;700&family=Noto+Sans+Sinhala:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --paper:#FAF5EA;
    --paper-deep:#F1E7D3;
    --ink:#2A2118;
    --ink-soft:#6E6152;
    --maroon:#7C2030;
    --maroon-deep:#59141F;
    --gold:#AD8A3E;
    --gold-soft:#DBC48C;
    --line:#DECFAE;
    --white:#FFFDF8;
    --shadow: 0 18px 40px -22px rgba(42,33,24,0.35);
  }
 
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Noto Sans Sinhala','Noto Sans',sans-serif;
    line-height:1.85;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3{
    font-family:'Noto Serif Sinhala', serif;
    font-weight:700;
    margin:0;
    color:var(--ink);
  }
  .mono{
    font-family:'JetBrains Mono', monospace;
  }
  a{color:inherit;}
 
  /* progress line */
  #progressLine{
    position:fixed; top:0; left:0; height:3px; width:0%;
    background:linear-gradient(90deg,var(--gold),var(--maroon));
    z-index:50; transition:width .1s linear;
  }
 
  /* ============ HERO ============ */
  .hero{
    position:relative;
    padding:76px 24px 64px;
    background:
      radial-gradient(ellipse at 50% -10%, rgba(173,138,62,0.14), transparent 60%),
      var(--paper);
    border-bottom:1px solid var(--line);
    text-align:center;
    overflow:hidden;
  }
  .hero::before, .hero::after{
    content:"";
    position:absolute; top:0; bottom:0; width:1px;
    background:var(--line);
  }
  .hero-inner{max-width:760px; margin:0 auto;}
 
  .lamp-wrap{width:86px; margin:0 auto 22px;}
  .lamp-wrap svg{width:100%; height:auto; display:block;}
  .flame{
    transform-origin:60px 34px;
    animation:flicker 2.6s ease-in-out infinite;
  }
  @keyframes flicker{
    0%,100%{ transform:scaleY(1) rotate(0deg); opacity:1;}
    25%{ transform:scaleY(1.06) rotate(-1.5deg); opacity:.94;}
    50%{ transform:scaleY(0.94) rotate(1deg); opacity:1;}
    75%{ transform:scaleY(1.03) rotate(-0.5deg); opacity:.96;}
  }
  @media (prefers-reduced-motion:reduce){
    .flame{animation:none;}
  }
 
  .eyebrow{
    font-family:'JetBrains Mono', monospace;
    letter-spacing:.16em;
    text-transform:uppercase;
    font-size:12px;
    color:var(--maroon);
    margin:0 0 18px;
  }
  .hero h1{
    font-size:clamp(28px,5vw,44px);
    line-height:1.5;
    color:var(--maroon-deep);
  }
  .hero-en{
    display:inline-block;
    margin-top:10px;
    font-family:'JetBrains Mono', monospace;
    font-size:14px;
    letter-spacing:.04em;
    color:var(--ink-soft);
    font-weight:500;
  }
 
  .hero-meta{
    display:flex; flex-wrap:wrap; justify-content:center; gap:0;
    margin-top:40px;
    border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);
  }
  .meta-item{
    flex:1 1 200px;
    padding:18px 16px;
    border-left:1px solid var(--line);
  }
  .meta-item:first-child{border-left:none;}
  .meta-label{
    display:block;
    font-family:'JetBrains Mono', monospace;
    font-size:10.5px;
    letter-spacing:.12em;
    text-transform:uppercase;
    color:var(--gold);
    margin-bottom:6px;
  }
  .meta-value{
    display:block;
    font-size:14.5px;
    color:var(--ink);
    font-weight:500;
  }
 
  /* ============ SECTIONS ============ */
  main{max-width:980px; margin:0 auto; padding:0 24px;}
  .section{padding:74px 0;}
  .section + .section{border-top:1px solid var(--line);}
 
  .section-head{
    display:flex; align-items:flex-start; gap:18px;
    margin-bottom:44px;
  }
  .section-num{
    font-family:'JetBrains Mono', monospace;
    font-size:13px; color:var(--gold);
    border:1px solid var(--gold-soft);
    padding:4px 9px; border-radius:100px;
    margin-top:6px;
    flex-shrink:0;
  }
  .section-head h2{
    font-size:clamp(22px,3.4vw,30px);
    color:var(--maroon-deep);
  }
  .section-sub{
    margin:8px 0 0;
    color:var(--ink-soft);
    font-size:14.5px;
    max-width:56ch;
  }
 
  .reveal{
    opacity:0; transform:translateY(14px);
    transition:opacity .6s ease, transform .6s ease;
  }
  .reveal.in{opacity:1; transform:translateY(0);}
  @media (prefers-reduced-motion:reduce){
    .reveal{opacity:1; transform:none; transition:none;}
  }
 
  /* ============ COMMITTEES ============ */
  .committee-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:1px;
    background:var(--line);
    border:1px solid var(--line);
  }
  .committee-card{
    background:var(--white);
    padding:28px 26px 30px;
    display:flex; flex-direction:column; gap:16px;
  }
  .committee-top{display:flex; align-items:center; gap:12px;}
  .committee-icon{
    width:38px; height:38px; flex-shrink:0;
    border:1px solid var(--gold-soft);
    border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    color:var(--maroon);
  }
  .committee-icon svg{width:19px; height:19px;}
  .committee-code{
    font-family:'JetBrains Mono', monospace;
    font-size:11px; color:var(--gold);
    letter-spacing:.08em;
    display:block;
  }
  .committee-card h3{
    font-size:17px; line-height:1.5; color:var(--ink);
    margin-top:2px;
  }
  .committee-card h3 .en{
    display:block;
    font-family:'JetBrains Mono', monospace;
    font-size:11px; font-weight:500;
    color:var(--ink-soft); letter-spacing:.02em;
    margin-top:4px;
  }
  .task-block{font-size:13.8px;}
  .task-block .label{
    font-family:'JetBrains Mono', monospace;
    font-size:10.5px; text-transform:uppercase; letter-spacing:.1em;
    color:var(--maroon); display:block; margin-bottom:6px;
  }
  .task-block ul{margin:0; padding-left:18px;}
  .task-block ul li{margin-bottom:6px; color:var(--ink);}
  .task-block p{margin:0; color:var(--ink);}
 
  /* ============ TIMELINE ============ */
  .timeline-list{position:relative; padding-left:2px;}
  .timeline-list::before{
    content:"";
    position:absolute; left:88px; top:6px; bottom:6px; width:1px;
    background:var(--line);
  }
  @media (max-width:640px){
    .timeline-list::before{left:0;}
  }
  .t-row{
    display:grid;
    grid-template-columns:88px 20px 1fr;
    gap:0 18px;
    padding:16px 0;
    align-items:start;
  }
  @media (max-width:640px){
    .t-row{grid-template-columns:1fr; gap:6px; padding:18px 0 18px 18px; border-left:1px solid var(--line); margin-left:0;}
  }
  .t-time{
    font-family:'JetBrains Mono', monospace;
    font-size:12px; color:var(--ink-soft);
    line-height:1.6; padding-top:2px;
  }
  .t-dot{
    width:9px; height:9px; border-radius:50%;
    background:var(--white); border:2px solid var(--gold);
    margin-top:5px; justify-self:center;
    position:relative; z-index:1;
  }
  @media (max-width:640px){.t-dot{display:none;}}
  .t-row.highlight .t-dot{
    background:var(--maroon); border-color:var(--maroon);
    box-shadow:0 0 0 4px rgba(124,32,48,0.12);
  }
  .t-body{}
  .t-title{font-size:15px; font-weight:600; color:var(--ink);}
  .t-row.highlight .t-title{color:var(--maroon-deep);}
  .t-committee{
    display:inline-block; margin-top:6px;
    font-family:'JetBrains Mono', monospace;
    font-size:11px; color:var(--gold);
    letter-spacing:.04em;
  }
  .t-committee::before{content:"— ";}
  .t-flame{
    display:inline-flex; align-items:center; gap:5px;
    margin-left:8px; font-size:11px; color:var(--maroon);
    font-family:'JetBrains Mono', monospace;
  }
  .t-flame svg{width:11px; height:11px;}
 
  /* ============ CHECKLIST ============ */
  .check-list{list-style:none; margin:0; padding:0;}
  .check-item{
    display:flex; align-items:flex-start; gap:14px;
    padding:18px 4px;
    border-bottom:1px solid var(--line);
    cursor:pointer;
    user-select:none;
  }
  .check-item:first-child{border-top:1px solid var(--line);}
  .box{
    width:20px; height:20px; flex-shrink:0; margin-top:2px;
    border:1.5px solid var(--gold);
    border-radius:4px;
    display:flex; align-items:center; justify-content:center;
    transition:background .18s ease, border-color .18s ease;
  }
  .box svg{width:12px; height:12px; opacity:0; transition:opacity .15s ease; stroke:var(--white);}
  .check-item.done .box{background:var(--maroon); border-color:var(--maroon);}
  .check-item.done .box svg{opacity:1;}
  .check-item.done .check-text{color:var(--ink-soft); text-decoration:line-through; text-decoration-color:var(--line);}
  .check-text{font-size:14.5px; padding-top:1px;}
 
  /* ============ CLOSING ============ */
  .closing{
    padding:70px 0 90px;
    text-align:center;
  }
  .closing-eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size:11px; letter-spacing:.14em; text-transform:uppercase;
    color:var(--gold); margin:0 0 20px;
  }
  .closing-text{
    font-family:'Noto Serif Sinhala', serif;
    font-size:19px; line-height:1.9;
    color:var(--maroon-deep);
    max-width:60ch; margin:0 auto;
    font-style:italic;
  }
  .closing-line{
    width:64px; height:1px; background:var(--gold);
    margin:34px auto 0;
  }
 
  footer{
    text-align:center; padding:30px 24px 50px;
    font-family:'JetBrains Mono', monospace;
    font-size:11px; color:var(--ink-soft);
    letter-spacing:.04em;
  }
</style>
</head>
<body>
 
<div id="progressLine"></div>
 
<header class="hero">
  <div class="hero-inner">
    <div class="lamp-wrap">
      <svg viewBox="0 0 120 130" fill="none">
        <g class="flame">
          <path d="M60 8 C68 20 72 28 66 38 C63 43 55 43 52 38 C47 30 51 20 60 8Z" fill="var(--gold)"/>
          <path d="M60 18 C64 25 65 30 61 35 C59 37 55 37 54 34 C51 29 55 24 60 18Z" fill="var(--maroon)"/>
        </g>
        <path d="M60 44 L60 60" stroke="var(--gold)" stroke-width="2"/>
        <path d="M30 60 C30 50 90 50 90 60 C90 72 78 78 60 78 C42 78 30 72 30 60Z" stroke="var(--maroon-deep)" stroke-width="2.5" fill="var(--paper-deep)"/>
        <ellipse cx="60" cy="60" rx="30" ry="7" stroke="var(--gold)" stroke-width="1.5" fill="none"/>
        <path d="M22 88 L98 88" stroke="var(--maroon-deep)" stroke-width="2.5"/>
        <path d="M32 78 L22 88 L32 96" stroke="var(--maroon-deep)" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M88 78 L98 88 L88 96" stroke="var(--maroon-deep)" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M46 96 L46 112 M74 96 L74 112" stroke="var(--maroon-deep)" stroke-width="2.5" stroke-linecap="round"/>
        <path d="M38 112 L82 112" stroke="var(--maroon-deep)" stroke-width="2.5" stroke-linecap="round"/>
      </svg>
    </div>
    <p class="eyebrow">සංවිධායක මඩුල්ල සඳහා යෝජනාව</p>
    <h1>සහතික පත්‍ර ප්‍රදානෝත්සව<br><span class="hero-en">CERTIFICATE AWARDING CEREMONY 2026</span></h1>
 
    <div class="hero-meta">
      <div class="meta-item">
        <span class="meta-label">දිනය</span>
        <span class="meta-value">2026 අගෝස්තු 04, අඟහරුවාදා</span>
      </div>
      <div class="meta-item">
        <span class="meta-label">ආරම්භය</span>
        <span class="meta-value mono">12.15 PM සිට</span>
      </div>
      <div class="meta-item">
        <span class="meta-label">ස්ථානය</span>
        <span class="meta-value">Auditorium, Post Graduate Medical Centre, NH Kandy</span>
      </div>
      <div class="meta-item">
        <span class="meta-label">සහභාගිත්වය</span>
        <span class="meta-value">සහතිකලාභීන් · ආරාධිත අමුත්තන් · කාර්ය මණ්ඩලය</span>
      </div>
    </div>
  </div>
</header>
 
<main>
 
  <!-- COMMITTEES -->
  <section class="section" id="committees">
    <div class="section-head reveal">
      <span class="section-num">01</span>
      <div>
        <h2>උප-කමිටු සහ වගකීම් බෙදා හැරීම</h2>
        <p class="section-sub">සංවිධායක මඩුල්ලේ සාමාජිකයින් උප-කමිටු 5කට බෙදා වගකීම් පැවරීම යෝජනා කෙරේ.</p>
      </div>
    </div>
 
    <div class="committee-grid">
 
      <div class="committee-card reveal">
        <div class="committee-top">
          <div class="committee-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="1.5"/><path d="M3 6.5L12 13L21 6.5"/></svg>
          </div>
          <div>
            <span class="committee-code">2.1</span>
          </div>
        </div>
        <h3>ආරාධනා සහ පිළිගැනීමේ කමිටුව<span class="en">INVITATIONS &amp; RECEPTION</span></h3>
        <div class="task-block">
          <span class="label">පූර්ව උත්සව කාර්යයන්</span>
          <p>ප්‍රධාන අමුත්තන්, දේශකයන් සහ සහතිකලාභීන් සඳහා ආරාධනා පත්‍ර යැවීම සහ සහභාගීත්වය ස්ථිර කරගැනීම.</p>
        </div>
        <div class="task-block">
          <span class="label">උත්සව දිනයේ කාර්යයන්</span>
          <ul>
            <li>පැමිණෙන අමුත්තන් පිළිගැනීම සහ පැමිණීමේ ලේඛන සටහන් කිරීම.</li>
            <li>ප්‍රධාන අමුත්තන් (VIPs) විශේෂ අමුත්තන්ගේ කාමරය වෙත කැඳවාගෙන යාම.</li>
            <li>සම්ප්‍රදායික පිළිගැනීමේ මල් කළඹ/ලාංඡන (Badges) පැළඳවීම.</li>
          </ul>
        </div>
      </div>
 
      <div class="committee-card reveal">
        <div class="committee-top">
          <div class="committee-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4L4 20M20 4L20 20M4 4C7 6 17 6 20 4M4 20C7 18 17 18 20 20"/><rect x="9" y="10" width="6" height="5"/></svg>
          </div>
          <span class="committee-code">2.2</span>
        </div>
        <h3>ශාලා සහ වේදිකා අලංකරණ කමිටුව<span class="en">HALL &amp; STAGE MANAGEMENT</span></h3>
        <div class="task-block">
          <span class="label">පූර්ව උත්සව කාර්යයන්</span>
          <p>ශාලාව වෙන්කර ගැනීම, ශබ්ද විකාශන (Sound System) සහ ආලෝකකරණ (Lighting) පද්ධති පරීක්ෂා කිරීම.</p>
        </div>
        <div class="task-block">
          <span class="label">උත්සව දිනයේ කාර්යයන්</span>
          <ul>
            <li>වේදිකාව සැරසීම සහ පොල්තෙල් පහන සූදානම් කිරීම.</li>
            <li>ආසන පැනවීම — ප්‍රධාන අමුත්තන්, සහතිකලාභීන් සහ දෙමාපියන් සඳහා වෙන් වෙන් වශයෙන්.</li>
            <li>තිර රෙදි සහ වේදිකා පසුබිම් දර්ශන (Backdrop/LED Screen) පාලනය.</li>
          </ul>
        </div>
      </div>
 
      <div class="committee-card reveal">
        <div class="committee-top">
          <div class="committee-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="5"/><path d="M8.5 12.5L6 21L12 18L18 21L15.5 12.5"/></svg>
          </div>
          <span class="committee-code">2.3</span>
        </div>
        <h3>සහතික පත්‍ර සහ සම්මාන කමිටුව<span class="en">CERTIFICATES &amp; AWARDS</span></h3>
        <div class="task-block">
          <span class="label">පූර්ව උත්සව කාර්යයන්</span>
          <p>සියලුම සහතිකලාභීන්ගේ නම්වල අක්ෂර වින්‍යාසය පරීක්ෂා කර සහතික පත්‍ර මුද්‍රණය කිරීම.</p>
        </div>
        <div class="task-block">
          <span class="label">උත්සව දිනයේ කාර්යයන්</span>
          <ul>
            <li>නිවේදකයාගේ නාම ලේඛනයට අනුව සහතික පත්‍ර අනුපිළිවෙලට වේදිකාව අසල සකසා තැබීම.</li>
            <li>ප්‍රධාන අමුත්තන් සහතික පිරිනමන අවස්ථාවේදී ඔවුන් අතට සහතික පත්‍ර පිළිවෙලින් ලබාදීම.</li>
          </ul>
        </div>
      </div>
 
      <div class="committee-card reveal">
        <div class="committee-top">
          <div class="committee-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V6l10-2v12"/><circle cx="6" cy="18" r="3"/><circle cx="16" cy="16" r="3"/></svg>
          </div>
          <span class="committee-code">2.4</span>
        </div>
        <h3>වැඩසටහන් සහ සංස්කෘතික කමිටුව<span class="en">AGENDA &amp; ENTERTAINMENT</span></h3>
        <div class="task-block">
          <span class="label">පූර්ව උත්සව කාර්යයන්</span>
          <p>නිවේදකයන් (Emcees) තෝරාගැනීම, කතා පවත්වන අය දැනුවත් කිරීම, සංස්කෘතිකාංග පුහුණු කිරීම.</p>
        </div>
        <div class="task-block">
          <span class="label">උත්සව දිනයේ කාර්යයන්</span>
          <ul>
            <li>නිවැරදි වේලාවට න්‍යාය පත්‍රය (Agenda) අනුව වැඩසටහන ගලායන බව සහතික කිරීම.</li>
            <li>පසුබිම් සංගීතය සහ ජාතික ගීය වාදනය කිරීම සම්බන්ධීකරණය.</li>
          </ul>
        </div>
      </div>
 
      <div class="committee-card reveal">
        <div class="committee-top">
          <div class="committee-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="7" width="18" height="13" rx="2"/><path d="M8 7L9.5 4.5H14.5L16 7"/><circle cx="12" cy="13.5" r="3.5"/></svg>
          </div>
          <span class="committee-code">2.5</span>
        </div>
        <h3>මාධ්‍ය, ඡායාරූප සහ සංග්‍රහ කමිටුව<span class="en">MEDIA, PHOTOGRAPHY &amp; REFRESHMENTS</span></h3>
        <div class="task-block">
          <span class="label">උත්සව දිනයේ කාර්යයන්</span>
          <ul>
            <li>නිල ඡායාරූප සහ වීඩියෝ ශිල්පීන් මෙහෙයවීම — විශේෂයෙන් සහතික ගන්නා මොහොතේ.</li>
            <li>උත්සවය අවසානයේ තේ පැන්/සංග්‍රහ කටයුතු සංවිධානය කිරීම.</li>
          </ul>
        </div>
      </div>
 
    </div>
  </section>
 
  <!-- TIMELINE -->
  <section class="section" id="timeline">
    <div class="section-head reveal">
      <span class="section-num">02</span>
      <div>
        <h2>උත්සව දින කාලසටහන</h2>
        <p class="section-sub">සංවිධායක මඩුල්ලේ අවධානය සඳහා යෝජිත කාල රාමුව.</p>
      </div>
    </div>
 
    <div class="timeline-list reveal">
 
      <div class="t-row">
        <div class="t-time">12:15 – 12:45<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">අමුත්තන් සහ සහතිකලාභීන් පැමිණීම සහ ආසනගත වීම</div>
          <span class="t-committee">පිළිගැනීමේ සහ ශාලා කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row highlight">
        <div class="t-time">12:45 – 1:15<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">ප්‍රධාන අමුත්තන් පැමිණීම, පොල්තෙල් පහන දැල්වීම සහ ජාතික ගීය
            <span class="t-flame">
              <svg viewBox="0 0 24 24" fill="var(--maroon)"><path d="M12 2c2 4 4 6 2 9-1 1.5-4 1.5-5 0-2-3 1-6 3-9z"/></svg>
              පහන් දැල්වීම
            </span>
          </div>
          <span class="t-committee">සියලුම කමිටු</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">1:15 – 1:30<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">පිළිගැනීමේ කතාව සහ ආරම්භක දේශනය</div>
          <span class="t-committee">වැඩසටහන් කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">1:30 – 1:45<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">ප්‍රධාන ආරාධිත අමුත්තාගේ දේශනය (Keynote Speech)</div>
          <span class="t-committee">වැඩසටහන් කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">1:45 – 2:30<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">සහතික පත්‍ර ප්‍රදානය — I අදියර</div>
          <span class="t-committee">සහතික කමිටුව &amp; නිවේදක</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">2:30 – 2:45<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">කෙටි සංස්කෘතික අංගය / විනෝදාස්වාද අංගය</div>
          <span class="t-committee">වැඩසටහන් කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">2:45 – 3:30<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">සහතික පත්‍ර සහ විශේෂ සම්මාන ප්‍රදානය — II අදියර</div>
          <span class="t-committee">සහතික කමිටුව &amp; නිවේදක</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">3:30 – 3:45<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">සහතිකලාභීන් වෙනුවෙන් ශිෂ්‍ය අදහස් දැක්වීම</div>
          <span class="t-committee">වැඩසටහන් කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">3:45 – 4:00<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">ස්තූති කතාව (Vote of Thanks)</div>
          <span class="t-committee">වැඩසටහන් කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">4:00 – 4:30<br>PM</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">සමූහ ඡායාරූපය සහ උත්සවයේ නිල නිමාව</div>
          <span class="t-committee">මාධ්‍ය කමිටුව</span>
        </div>
      </div>
 
      <div class="t-row">
        <div class="t-time">4:30 PM<br>සිට</div>
        <div class="t-dot"></div>
        <div class="t-body">
          <div class="t-title">තේ පැන් සංග්‍රහය</div>
          <span class="t-committee">සංග්‍රහ කමිටුව</span>
        </div>
      </div>
 
    </div>
  </section>
 
  <!-- CHECKLIST -->
  <section class="section" id="checklist">
    <div class="section-head reveal">
      <span class="section-num">03</span>
      <div>
        <h2>සංවිධායක මඩුල්ල සඳහා විශේෂ පිරික්සුම් ලැයිස්තුව</h2>
        <p class="section-sub">රැස්වීමේදී එකින් එක සලකුණු කර ගැනීමට — item එකක් ක්ලික් කරන්න.</p>
      </div>
    </div>
 
    <ul class="check-list reveal">
      <li class="check-item">
        <span class="box"><svg viewBox="0 0 24 24" fill="none" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></span>
        <span class="check-text">සියලුම සහතික පත්‍රවල නම් සහ අත්සන් නිවැරදිදැයි දෙවරක් පරීක්ෂා කිරීම.</span>
      </li>
      <li class="check-item">
        <span class="box"><svg viewBox="0 0 24 24" fill="none" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></span>
        <span class="check-text">ප්‍රධාන අමුත්තන් සඳහා සිහිවටන තෑගි (Souvenirs/Plaques) සූදානම් කිරීම.</span>
      </li>
      <li class="check-item">
        <span class="box"><svg viewBox="0 0 24 24" fill="none" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></span>
        <span class="check-text">ශබ්ද විකාශන යන්ත්‍ර (Mics) සහ ප්‍රක්ෂේපණ යන්ත්‍ර (Projector/LED) පෙරදින පරීක්ෂා කිරීම (Dry Run/Rehearsal).</span>
      </li>
      <li class="check-item">
        <span class="box"><svg viewBox="0 0 24 24" fill="none" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></span>
        <span class="check-text">හදිසි විදුලි බිඳවැටීමකදී ක්‍රියාත්මක වීමට විදුලි ජනක යන්ත්‍රයක් (Generator) සූදානම් කර තිබීම.</span>
      </li>
    </ul>
  </section>
 
  <!-- CLOSING -->
  <section class="closing reveal">
    <p class="closing-eyebrow">සංවිධායක මඩුල්ලේ අනුමැතිය සඳහා</p>
    <p class="closing-text">මෙම සැලසුම සාකච්ඡා කර, අවශ්‍ය සංශෝධන සිදුකර උප-කමිටු සඳහා සාමාජිකයන් නම් කිරීමට මඩුල්ලේ අවධානය යොමු කරවන්න.</p>
    <div class="closing-line"></div>
  </section>
 
</main>
 
<footer>CERTIFICATE AWARDING CEREMONY 2026 · POST GRADUATE MEDICAL CENTRE, KANDY</footer>
 
<script>
  // scroll progress
  const bar = document.getElementById('progressLine');
  window.addEventListener('scroll', () => {
    const h = document.documentElement;
    const pct = (h.scrollTop) / (h.scrollHeight - h.clientHeight) * 100;
    bar.style.width = pct + '%';
  });
 
  // reveal on scroll
  const items = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('in'); });
  }, { threshold: 0.12 });
  items.forEach(i => io.observe(i));
 
  // checklist toggle
  document.querySelectorAll('.check-item').forEach(item => {
    item.addEventListener('click', () => item.classList.toggle('done'));
  });
</script>
 
</body>
</html>
 
