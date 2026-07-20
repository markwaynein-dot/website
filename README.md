<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EchoLine BPO | Your Voice, Our Priority</title>
<meta name="description" content="EchoLine BPO — inbound, outbound, non-voice, HR, manpower, background verification and financial accounting outsourcing services from Sri Lanka.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@600;700;800;900&family=Inter:wght@400;500;600;700;800&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --black:#0a0a0a;
    --black-soft:#161513;
    --panel:#1e1c18;
    --panel-2:#242119;
    --line:rgba(255,255,255,0.09);
    --line-strong:rgba(255,255,255,0.16);
    --orange:#EC8A16;
    --orange-deep:#C96A0A;
    --orange-bright:#FF9E2C;
    --yellow:#FFDF05;
    --paper:#F5F3EE;
    --paper-dim:#EBE8E0;
    --paper-card:#FFFFFF;
    --ink:#15130F;
    --ink-soft:#615c50;
    --radius:16px;
    --radius-sm:10px;
    --ease: cubic-bezier(.22,1,.36,1);
    --display: 'Big Shoulders Display', sans-serif;
    --body: 'Inter', sans-serif;
    --mono: 'IBM Plex Mono', monospace;
    --shadow-lg: 0 30px 70px -20px rgba(0,0,0,0.35);
    --shadow-card: 0 20px 45px -22px rgba(20,17,12,0.35);
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:var(--body);
    background:var(--paper);
    color:var(--ink);
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    overflow-x:hidden;
  }
  img{max-width:100%; display:block;}
  a{color:inherit; text-decoration:none;}
  ul{list-style:none;}
  .wrap{max-width:1220px; margin:0 auto; padding:0 32px;}
  section{position:relative;}
  ::selection{ background:var(--orange); color:#161513; }

  .eyebrow{
    font-family:var(--mono);
    font-size:12.5px;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--orange-deep);
    display:flex; align-items:center; gap:10px;
    margin-bottom:20px;
    font-weight:500;
  }
  .eyebrow::before{
    content:"";
    width:26px; height:1px;
    background:linear-gradient(90deg, var(--orange), transparent);
    display:inline-block;
  }
  .eyebrow.on-dark{color:var(--yellow);}
  h1,h2,h3{
    font-family:var(--display);
    font-weight:800;
    line-height:0.98;
    letter-spacing:-0.005em;
    text-transform:uppercase;
  }
  :focus-visible{outline:3px solid var(--orange); outline-offset:3px; border-radius:4px;}

  .reveal{ opacity:0; transform:translateY(28px); transition:opacity .8s var(--ease), transform .8s var(--ease); }
  .reveal.in{ opacity:1; transform:translateY(0); }
  .reveal-stag > *{ opacity:0; transform:translateY(24px); transition:opacity .7s var(--ease), transform .7s var(--ease); }
  .reveal-stag.in > *{ opacity:1; transform:translateY(0); }
  .reveal-stag.in > *:nth-child(1){ transition-delay:.02s; }
  .reveal-stag.in > *:nth-child(2){ transition-delay:.09s; }
  .reveal-stag.in > *:nth-child(3){ transition-delay:.16s; }
  .reveal-stag.in > *:nth-child(4){ transition-delay:.23s; }
  .reveal-stag.in > *:nth-child(5){ transition-delay:.30s; }
  .reveal-stag.in > *:nth-child(6){ transition-delay:.37s; }
  .reveal-stag.in > *:nth-child(7){ transition-delay:.44s; }
  @media (prefers-reduced-motion: reduce){
    .reveal, .reveal-stag > *{ opacity:1 !important; transform:none !important; transition:none !important; }
  }

  .grain{
    position:absolute; inset:0; pointer-events:none; z-index:1;
    opacity:0.5; mix-blend-mode:overlay;
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.35'/%3E%3C/svg%3E");
  }

  header{
    position:fixed; top:0; left:0; right:0; z-index:100;
    background:rgba(10,10,10,0.0);
    border-bottom:1px solid transparent;
    transition:background .4s var(--ease), border-color .4s var(--ease), box-shadow .4s var(--ease);
  }
  header.scrolled{
    background:rgba(10,10,10,0.85);
    backdrop-filter:blur(14px) saturate(140%);
    -webkit-backdrop-filter:blur(14px) saturate(140%);
    border-bottom:1px solid var(--line);
    box-shadow:0 12px 30px -20px rgba(0,0,0,0.6);
  }
  nav{
    display:flex; align-items:center; justify-content:space-between;
    padding:16px 32px;
    max-width:1220px; margin:0 auto;
  }
  .logo-mark img{ height:36px; width:auto; transition:transform .3s var(--ease), filter .3s var(--ease); }
  .logo-mark:hover img{ transform:scale(1.03); }
  .nav-links{display:flex; align-items:center; gap:38px;}
  .nav-links a:not(.btn){
    font-family:var(--mono);
    font-size:12.5px;
    letter-spacing:0.07em;
    text-transform:uppercase;
    color:#EDEBE5;
    opacity:0.78;
    position:relative;
    transition:opacity .2s, color .2s;
    padding-bottom:3px;
  }
  .nav-links a:not(.btn)::after{
    content:""; position:absolute; left:0; bottom:0; width:0; height:1px;
    background:var(--yellow); transition:width .3s var(--ease);
  }
  .nav-links a:not(.btn):hover{ opacity:1; color:var(--yellow); }
  .nav-links a:not(.btn):hover::after{ width:100%; }

  .btn{
    display:inline-flex; align-items:center; justify-content:center; gap:9px;
    font-family:var(--mono);
    font-size:12.5px; letter-spacing:0.06em; text-transform:uppercase;
    padding:14px 26px;
    border-radius:100px;
    border:1px solid transparent;
    cursor:pointer;
    transition:transform .25s var(--ease), background .25s var(--ease), color .25s var(--ease), border-color .25s var(--ease), box-shadow .25s var(--ease);
    white-space:nowrap;
    position:relative;
  }
  .btn:hover{ transform:translateY(-2px); }
  .btn-primary{
    background:linear-gradient(135deg, var(--orange-bright), var(--orange-deep));
    color:#161513; font-weight:600;
    box-shadow:0 12px 26px -10px rgba(236,138,22,0.55);
  }
  .btn-primary:hover{ box-shadow:0 16px 34px -10px rgba(255,223,5,0.55); filter:brightness(1.04); }
  .btn-outline{ border-color:var(--line-strong); color:#F5F3EE; }
  .btn-outline:hover{ border-color:var(--yellow); color:var(--yellow); background:rgba(255,223,5,0.06); }
  .btn-dark{ background:var(--ink); color:var(--paper); }
  .btn-dark:hover{ background:var(--orange-deep); color:#fff; }
  .menu-toggle{ display:none; background:none; border:0; color:#fff; font-size:24px; cursor:pointer; }

  .hero{
    background:
      radial-gradient(ellipse 700px 500px at 78% 30%, rgba(236,138,22,0.16), transparent 60%),
      radial-gradient(ellipse 500px 400px at 60% 70%, rgba(255,223,5,0.07), transparent 60%),
      var(--black);
    color:#fff;
    padding:180px 0 130px;
    position:relative;
    overflow:hidden;
    isolation:isolate;
  }
  .hero-rings{
    position:absolute;
    right:-260px; top:50%; transform:translateY(-50%);
    width:920px; height:920px;
    z-index:0;
    pointer-events:none;
  }
  .hero-rings circle{ fill:none; stroke-width:1.1; }
  @media (prefers-reduced-motion: no-preference){
    .ring-pulse{ animation: pulseRing 5s ease-in-out infinite; transform-origin:center; }
    .ring-pulse.r2{ animation-delay:.7s; }
    .ring-pulse.r3{ animation-delay:1.4s; }
    .ring-pulse.r4{ animation-delay:2.1s; }
  }
  @keyframes pulseRing{
    0%{ opacity:.04; stroke-width:1px; }
    50%{ opacity:.32; stroke-width:1.4px; }
    100%{ opacity:.04; stroke-width:1px; }
  }
  .hero-grid{
    position:relative; z-index:2;
    display:grid; grid-template-columns:1.15fr 0.85fr; gap:64px; align-items:end;
  }
  .hero-tag{
    font-family:var(--mono); font-size:13px; letter-spacing:0.16em; text-transform:uppercase;
    color:var(--yellow); margin-bottom:26px; display:flex; align-items:center; gap:10px;
    opacity:0; animation:fadeUp .8s var(--ease) .1s forwards;
  }
  .hero-tag .dot{ width:7px; height:7px; border-radius:50%; background:var(--orange); box-shadow:0 0 0 5px rgba(236,138,22,0.22); }
  .hero h1{
    font-size:clamp(50px, 7.2vw, 96px);
    color:#F7F5F0;
    opacity:0; animation:fadeUp .9s var(--ease) .22s forwards;
  }
  .hero h1 .accent{
    background:linear-gradient(100deg, var(--yellow), var(--orange-bright) 65%);
    -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent;
    color:var(--orange);
  }
  .hero-sub{
    font-size:18.5px; color:#C9C5BB; max-width:490px; margin:28px 0 40px; font-weight:400;
    opacity:0; animation:fadeUp .9s var(--ease) .36s forwards;
  }
  .hero-cta{ display:flex; gap:16px; flex-wrap:wrap; opacity:0; animation:fadeUp .9s var(--ease) .5s forwards; }
  @keyframes fadeUp{ from{ opacity:0; transform:translateY(18px); } to{ opacity:1; transform:translateY(0); } }

  .hero-side{
    position:relative; z-index:2;
    border-left:1px solid var(--line);
    padding-left:38px;
    opacity:0; animation:fadeUp 1s var(--ease) .6s forwards;
  }
  .hero-side p{ font-size:15.5px; color:#B3AEA2; margin-bottom:22px; }
  .hero-side p strong{ color:#EDEBE5; font-weight:600; }
  .waveform{ display:flex; align-items:flex-end; gap:4px; height:42px; margin-bottom:24px; }
  .waveform span{
    display:block; width:4px; border-radius:2px;
    background:linear-gradient(180deg, var(--yellow), var(--orange));
    box-shadow:0 0 12px rgba(236,138,22,0.35);
  }
  @media (prefers-reduced-motion: no-preference){ .waveform span{ animation: eq 1.3s ease-in-out infinite; } }
  @keyframes eq{ 0%,100%{ transform:scaleY(0.3); } 50%{ transform:scaleY(1); } }

  .scroll-cue{
    position:absolute; bottom:36px; left:50%; transform:translateX(-50%);
    display:flex; flex-direction:column; align-items:center; gap:10px; z-index:3;
    font-family:var(--mono); font-size:11px; letter-spacing:0.14em; text-transform:uppercase;
    color:#7d786c;
  }
  .scroll-cue .line{ width:1px; height:34px; background:linear-gradient(180deg, var(--orange), transparent); }
  @media (prefers-reduced-motion: no-preference){
    .scroll-cue .line{ animation:scrollDown 2s ease-in-out infinite; }
  }
  @keyframes scrollDown{ 0%{ opacity:0; transform:scaleY(0.3); transform-origin:top; } 40%{ opacity:1; transform:scaleY(1); transform-origin:top; } 100%{ opacity:0; transform:scaleY(1); transform-origin:bottom; } }

  .strip{
    background:linear-gradient(90deg, var(--orange-deep), var(--orange) 45%, var(--orange-bright));
    color:var(--ink);
    padding:14px 0;
    overflow:hidden;
    white-space:nowrap;
    position:relative;
  }
  .strip-track{
    display:inline-flex;
    font-family:var(--mono);
    font-size:13px; letter-spacing:0.12em; text-transform:uppercase; font-weight:600;
  }
  .strip-track span{ padding:0 26px; display:inline-flex; align-items:center; gap:26px; }
  .strip-track span::after{ content:"◆"; font-size:9px; opacity:.55; }
  @media (prefers-reduced-motion: no-preference){ .strip-track{ animation:marquee 30s linear infinite; } }
  @keyframes marquee{ 0%{ transform:translateX(0); } 100%{ transform:translateX(-50%); } }

  .process{ background:var(--paper); padding:130px 0 120px; }
  .section-head{ max-width:640px; margin-bottom:68px; }
  .section-head h2{ font-size:clamp(34px, 4.2vw, 56px); color:var(--ink); }
  .section-head p{ font-size:16.5px; color:var(--ink-soft); margin-top:18px; max-width:520px; }

  .process-grid{ display:grid; grid-template-columns:repeat(4,1fr); gap:22px; }
  .process-card{
    background:var(--paper-card);
    border:1px solid var(--paper-dim);
    border-radius:var(--radius);
    padding:36px 28px 32px;
    position:relative;
    box-shadow:var(--shadow-card);
    transition:transform .4s var(--ease), box-shadow .4s var(--ease), border-color .4s var(--ease);
  }
  .process-card:hover{
    transform:translateY(-6px);
    border-color:rgba(236,138,22,0.3);
    box-shadow:0 30px 55px -22px rgba(236,138,22,0.28);
  }
  .process-card::before{
    content:""; position:absolute; top:0; left:28px; right:28px; height:2px;
    background:linear-gradient(90deg, var(--yellow), var(--orange));
    border-radius:2px; transform:scaleX(0); transform-origin:left;
    transition:transform .5s var(--ease);
  }
  .process-card:hover::before{ transform:scaleX(1); }
  .process-icon{
    width:46px; height:46px; border-radius:12px; margin-bottom:26px;
    background:linear-gradient(135deg, rgba(236,138,22,0.14), rgba(255,223,5,0.1));
    display:flex; align-items:center; justify-content:center;
  }
  .process-icon svg{ width:22px; height:22px; stroke:var(--orange-deep); }
  .process-num{ font-family:var(--mono); font-size:12.5px; color:var(--orange-deep); margin-bottom:12px; letter-spacing:0.1em; font-weight:600; }
  .process-card h3{ font-size:25px; color:var(--ink); margin-bottom:12px; }
  .process-card p{ font-size:14.5px; color:var(--ink-soft); }

  .services{
    background:
      radial-gradient(ellipse 600px 400px at 15% 15%, rgba(236,138,22,0.10), transparent 60%),
      var(--black);
    padding:130px 0 120px; color:#fff;
  }
  .services .section-head h2{ color:#F7F5F0; }
  .services .section-head p{ color:#AFA99C; }
  .services-grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:1px; background:var(--line); border:1px solid var(--line); border-radius:var(--radius); overflow:hidden; }
  .service-card{
    background:var(--black-soft);
    padding:38px 32px;
    transition:background .35s var(--ease), transform .35s var(--ease);
    position:relative;
  }
  .service-card:hover{ background:var(--panel-2); }
  .service-card .s-icon{
    width:44px; height:44px; margin-bottom:24px;
    display:flex; align-items:center; justify-content:center;
    border-radius:11px;
    background:rgba(236,138,22,0.13);
    transition:background .35s var(--ease), transform .35s var(--ease);
  }
  .service-card:hover .s-icon{ background:linear-gradient(135deg, var(--orange), var(--yellow)); transform:scale(1.06); }
  .service-card .s-icon svg{ width:22px; height:22px; stroke:var(--orange-bright); transition:stroke .35s var(--ease); }
  .service-card:hover .s-icon svg{ stroke:#15130F; }
  .service-card h3{
    font-family:var(--body); font-weight:600; text-transform:none;
    font-size:18.5px; letter-spacing:0; color:#F7F5F0; margin-bottom:10px;
  }
  .service-card p{ font-size:14px; color:#948E80; line-height:1.6; }

  .security{ background:var(--paper); padding:130px 0; }
  .security-layout{ display:grid; grid-template-columns:0.92fr 1.08fr; gap:74px; align-items:start; }
  .security-list{ display:flex; flex-direction:column; gap:0; }
  .security-item{
    display:flex; gap:22px; padding:24px 4px; border-top:1px solid var(--paper-dim);
    transition:padding-left .35s var(--ease);
  }
  .security-item:hover{ padding-left:12px; }
  .security-item:last-child{ border-bottom:1px solid var(--paper-dim); }
  .security-item .idx{ font-family:var(--mono); font-size:13px; color:var(--orange-deep); padding-top:3px; font-weight:600; }
  .security-item h3{
    font-family:var(--body); font-weight:600; text-transform:none; letter-spacing:0;
    font-size:16.5px; color:var(--ink); margin-bottom:6px;
  }
  .security-item p{ font-size:14px; color:var(--ink-soft); max-width:420px; }
  .security-visual{
    background:linear-gradient(160deg, var(--panel) 0%, var(--ink) 100%);
    border-radius:20px; padding:48px;
    color:var(--paper); position:relative; overflow:hidden; min-height:440px;
    display:flex; flex-direction:column; justify-content:flex-end;
    box-shadow:var(--shadow-lg);
  }
  .security-visual .rings-mini{ position:absolute; top:-70px; right:-70px; width:300px; height:300px; opacity:.55; }
  .security-visual h3{ font-size:29px; color:#F7F5F0; margin-bottom:16px; position:relative; z-index:2; letter-spacing:-0.01em; }
  .security-visual p{ color:#B3AEA2; font-size:15px; position:relative; z-index:2; max-width:340px; }
  .security-badge{
    position:relative; z-index:2; display:inline-flex; align-items:center; gap:8px;
    font-family:var(--mono); font-size:11.5px; letter-spacing:0.1em; text-transform:uppercase;
    color:var(--yellow); margin-bottom:24px; padding:8px 14px; border:1px solid rgba(255,223,5,0.3);
    border-radius:100px; width:fit-content; background:rgba(255,223,5,0.06);
  }

  .stats{
    background:linear-gradient(135deg, var(--orange-deep), var(--orange) 55%, var(--orange-bright));
    padding:100px 0; position:relative; overflow:hidden;
  }
  .stats-grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:0; position:relative; z-index:2; }
  .stat-block{ text-align:left; padding:0 40px; border-left:1px solid rgba(21,19,15,0.18); }
  .stat-block:first-child{ padding-left:0; border-left:none; }
  .stat-num{
    font-family:var(--display); font-weight:900; font-size:clamp(48px,6vw,80px);
    color:var(--ink); line-height:0.9;
  }
  .stat-num .plus{ color:#15130F; opacity:0.45; }
  .stat-label{
    font-family:var(--mono); font-size:13px; letter-spacing:0.1em; text-transform:uppercase;
    color:var(--ink); opacity:.7; margin-top:14px; font-weight:500;
  }

  .cta{
    background:
      radial-gradient(ellipse 650px 450px at 25% 30%, rgba(236,138,22,0.18), transparent 60%),
      radial-gradient(ellipse 550px 400px at 75% 70%, rgba(255,223,5,0.08), transparent 60%),
      var(--black);
    padding:130px 0; color:#fff; text-align:center; position:relative; overflow:hidden;
  }
  .cta h2{ font-size:clamp(34px,5.5vw,66px); color:#F7F5F0; max-width:800px; margin:0 auto 26px; }
  .cta h2 .accent{
    background:linear-gradient(100deg, var(--yellow), var(--orange-bright) 65%);
    -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent;
  }
  .cta p{ color:#B3AEA2; font-size:16.5px; max-width:530px; margin:0 auto 42px; }
  .cta-actions{ display:flex; gap:16px; justify-content:center; flex-wrap:wrap; }

  footer{ background:var(--black-soft); color:#AFA99C; padding:76px 0 32px; border-top:1px solid var(--line); position:relative; }
  footer::before{
    content:""; position:absolute; top:-1px; left:0; right:0; height:1px;
    background:linear-gradient(90deg, transparent, var(--orange), var(--yellow), transparent);
  }
  .footer-grid{
    display:grid; grid-template-columns:1.4fr 0.8fr 1fr 1fr; gap:52px;
    padding-bottom:52px; border-bottom:1px solid var(--line);
  }
  .footer-logo img{ height:32px; margin-bottom:20px; }
  .footer-grid > div > p{ font-size:14px; line-height:1.7; max-width:280px; color:#948E80; }
  .footer-grid h4{
    font-family:var(--mono); font-size:12px; letter-spacing:0.12em; text-transform:uppercase;
    color:#F7F5F0; margin-bottom:22px; font-weight:500;
  }
  .footer-grid ul li{ margin-bottom:13px; font-size:14px; }
  .footer-grid ul li a{ color:#AFA99C; transition:color .25s, padding-left .25s; display:inline-block; }
  .footer-grid ul li a:hover{ color:var(--yellow); padding-left:4px; }
  .footer-grid .placeholder{ color:#5c584d; font-style:italic; }
  .footer-social{ display:flex; gap:12px; margin-top:22px; }
  .footer-social a{
    width:38px; height:38px; border-radius:50%; border:1px solid var(--line-strong);
    display:flex; align-items:center; justify-content:center; transition:border-color .25s, color .25s, transform .25s;
    font-family:var(--mono); font-size:11px;
  }
  .footer-social a:hover{ border-color:var(--yellow); color:var(--yellow); transform:translateY(-3px); }
  .footer-bottom{
    display:flex; justify-content:space-between; align-items:center; padding-top:28px;
    font-size:13px; flex-wrap:wrap; gap:12px; color:#726d61;
  }
  .footer-bottom a{ opacity:.85; }
  .footer-bottom a:hover{ opacity:1; color:var(--yellow); }

  @media (max-width: 900px){
    .hero-grid{ grid-template-columns:1fr; }
    .hero-side{ border-left:0; border-top:1px solid var(--line); padding-left:0; padding-top:32px; }
    .process-grid{ grid-template-columns:repeat(2,1fr); }
    .services-grid{ grid-template-columns:repeat(2,1fr); }
    .security-layout{ grid-template-columns:1fr; }
    .footer-grid{ grid-template-columns:1fr 1fr; }
    .stats-grid{ grid-template-columns:1fr; gap:34px; }
    .stat-block{ border-left:none; padding-left:0; border-top:1px solid rgba(21,19,15,0.18); padding-top:30px; }
    .stat-block:first-child{ border-top:none; padding-top:0; }
  }
  @media (max-width: 640px){
    .nav-links{
      position:fixed; top:70px; left:0; right:0; bottom:0;
      background:var(--black); flex-direction:column; align-items:flex-start;
      padding:34px 32px; gap:24px; transform:translateX(100%); transition:transform .4s var(--ease);
    }
    .nav-links.open{ transform:translateX(0); }
    .menu-toggle{ display:block; }
    .hero{ padding:150px 0 90px; }
    .process-grid{ grid-template-columns:1fr; }
    .services-grid{ grid-template-columns:1fr; }
    .footer-grid{ grid-template-columns:1fr; gap:38px; }
    .wrap{ padding:0 20px; }
    .scroll-cue{ display:none; }
  }
</style>
</head>
<body>

<header id="siteHeader">
  <nav>
    <a href="#top" class="logo-mark"><img src="logo-transparent.png" alt="EchoLine BPO"></a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#process">Process</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#security">Security</a></li>
      <li><a href="#stats">Results</a></li>
      <li><a href="#contact" class="btn btn-primary">Talk to Us</a></li>
    </ul>
    <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">☰</button>
  </nav>
</header>

<section class="hero" id="top">
  <div class="grain"></div>
  <svg class="hero-rings" viewBox="0 0 900 900" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <defs>
      <linearGradient id="ringGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#FFDF05"/>
        <stop offset="100%" stop-color="#EC8A16"/>
      </linearGradient>
    </defs>
    <circle class="ring-pulse r1" cx="450" cy="450" r="140" stroke="url(#ringGrad)"/>
    <circle class="ring-pulse r2" cx="450" cy="450" r="230" stroke="url(#ringGrad)"/>
    <circle class="ring-pulse r3" cx="450" cy="450" r="320" stroke="url(#ringGrad)"/>
    <circle class="ring-pulse r4" cx="450" cy="450" r="410" stroke="url(#ringGrad)"/>
  </svg>
  <div class="wrap hero-grid">
    <div>
      <div class="hero-tag"><span class="dot"></span>Sri Lanka Based &nbsp;·&nbsp; Outsourced Voice &amp; Business Support</div>
      <h1>Your voice.<br>Our <span class="accent">priority.</span></h1>
      <p class="hero-sub">EchoLine runs the inbound calls, outbound campaigns, back-office work and support desks behind growing businesses — so every customer hears a team that sounds like their own.</p>
      <div class="hero-cta">
        <a href="#contact" class="btn btn-primary">Get a Quote</a>
        <a href="#services" class="btn btn-outline">Explore Services</a>
      </div>
    </div>
    <div class="hero-side">
      <div class="waveform" aria-hidden="true">
        <span style="height:14px; animation-delay:0s"></span>
        <span style="height:28px; animation-delay:.1s"></span>
        <span style="height:18px; animation-delay:.2s"></span>
        <span style="height:36px; animation-delay:.3s"></span>
        <span style="height:22px; animation-delay:.4s"></span>
        <span style="height:32px; animation-delay:.5s"></span>
        <span style="height:16px; animation-delay:.6s"></span>
        <span style="height:26px; animation-delay:.7s"></span>
      </div>
      <p><strong>Every call, chat and ticket</strong> is handled by trained agents working as an extension of your team — not a detached vendor reading off a script.</p>
      <p>We build the process around your business, not the other way around.</p>
    </div>
  </div>
  <div class="scroll-cue"><span>Scroll</span><span class="line"></span></div>
</section>

<div class="strip" aria-hidden="true">
  <div class="strip-track">
    <span>Inbound Support</span><span>Outbound Campaigns</span><span>Non-Voice Services</span><span>HR Outsourcing</span><span>Manpower Outsourcing</span><span>Background Verification</span><span>Financial Accounting</span>
    <span>Inbound Support</span><span>Outbound Campaigns</span><span>Non-Voice Services</span><span>HR Outsourcing</span><span>Manpower Outsourcing</span><span>Background Verification</span><span>Financial Accounting</span>
  </div>
</div>

<section class="process" id="process">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow">How an EchoLine call is handled</div>
      <h2>Four steps, every time.</h2>
      <p>Consistency is the product. Whichever channel a customer reaches you on, this is the sequence our teams follow — no shortcuts, no script-reading.</p>
    </div>
    <div class="process-grid reveal-stag">
      <div class="process-card">
        <div class="process-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 18v-6a9 9 0 0 1 18 0v6"/><path d="M21 19a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3zM3 19a2 2 0 0 0 2 2h1a2 2 0 0 0 2-2v-3a2 2 0 0 0-2-2H3z"/></svg></div>
        <div class="process-num">01 / Listen</div>
        <h3>Listen</h3>
        <p>Agents are trained on your product, tone and policies before they take a single live call.</p>
      </div>
      <div class="process-card">
        <div class="process-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M22 2 11 13"/><path d="M22 2 15 22l-4-9-9-4 20-7z"/></svg></div>
        <div class="process-num">02 / Respond</div>
        <h3>Respond</h3>
        <p>Fast, accurate replies across voice, chat and email — measured against real response-time targets.</p>
      </div>
      <div class="process-card">
        <div class="process-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="m9 12 2 2 4-4"/><circle cx="12" cy="12" r="9"/></svg></div>
        <div class="process-num">03 / Resolve</div>
        <h3>Resolve</h3>
        <p>Issues are closed at first contact wherever possible, with clear escalation paths for the rest.</p>
      </div>
      <div class="process-card">
        <div class="process-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 11v2a1 1 0 0 0 1 1h3l4 4V6L7 10H4a1 1 0 0 0-1 1z"/><path d="M17 8a5 5 0 0 1 0 8"/><path d="M20 5a9 9 0 0 1 0 14"/></svg></div>
        <div class="process-num">04 / Amplify</div>
        <h3>Amplify</h3>
        <p>Every interaction feeds reporting back to you — so support becomes a source of insight, not just cost.</p>
      </div>
    </div>
  </div>
</section>

<section class="services" id="services">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow on-dark">What we run for you</div>
      <h2>Solutions at EchoLine</h2>
      <p>From frontline support to the back-office work behind it, we cover the full stack of outsourced operations.</p>
    </div>
    <div class="services-grid reveal-stag">

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 5a2 2 0 0 1 2-2h3l2 5-2.5 1.5a11 11 0 0 0 5 5L14 12l5 2v3a2 2 0 0 1-2 2A16 16 0 0 1 3 5z"/></svg></div>
        <h3>Inbound Services</h3>
        <p>Inquiry handling, order taking, answering services and product information support.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M22 2 11 13"/><path d="M22 2 15 22l-4-9-9-4 20-7z"/></svg></div>
        <h3>Outbound Services</h3>
        <p>Customer retention, telemarketing, outbound recovery, loyalty and appointment setting.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg></div>
        <h3>Non-Voice Services</h3>
        <p>Live chat, email support, social media management, email marketing and e-commerce support.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></div>
        <h3>Manpower Outsourcing</h3>
        <p>Permanent staffing, contract staffing, compliance support and training &amp; development.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/><path d="M9 15h6"/><path d="M9 11h2"/></svg></div>
        <h3>HR Outsourcing</h3>
        <p>Recruitment process outsourcing, payroll processing, HRIS and HR consultation.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="m9 12 2 2 4-4"/><path d="M12 2 3 6v6c0 5 4 8 9 10 5-2 9-5 9-10V6z"/></svg></div>
        <h3>Background Verification</h3>
        <p>Personal, educational and employment history verification plus criminal &amp; legal checks.</p>
      </div>

      <div class="service-card">
        <div class="s-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 10h20"/><path d="M6 15h4"/></svg></div>
        <h3>Financial Accounting</h3>
        <p>Bookkeeping, management accounting, accounts payable/receivable, ledger &amp; reconciliation.</p>
      </div>

    </div>
  </div>
</section>

<section class="security" id="security">
  <div class="wrap security-layout">
    <div class="reveal">
      <div class="section-head" style="margin-bottom:36px;">
        <div class="eyebrow">Built on trust</div>
        <h2>Thorough security, by default.</h2>
      </div>
      <div class="security-list">
        <div class="security-item">
          <span class="idx">01</span>
          <div><h3>Data Encryption</h3><p>Customer and business data is protected both in transit and at rest.</p></div>
        </div>
        <div class="security-item">
          <span class="idx">02</span>
          <div><h3>Secure Networks</h3><p>Firewalls and intrusion detection guard every connection in and out.</p></div>
        </div>
        <div class="security-item">
          <span class="idx">03</span>
          <div><h3>Physical Security</h3><p>Controlled access and surveillance across our operating floors.</p></div>
        </div>
        <div class="security-item">
          <span class="idx">04</span>
          <div><h3>Staff Screening &amp; Training</h3><p>Every agent is background-checked and trained on current security protocol.</p></div>
        </div>
        <div class="security-item">
          <span class="idx">05</span>
          <div><h3>Backup &amp; Recovery</h3><p>Redundant systems keep your operations running through any disruption.</p></div>
        </div>
        <div class="security-item">
          <span class="idx">06</span>
          <div><h3>Compliance</h3><p>Operating to the industry standards your business is held to.</p></div>
        </div>
      </div>
    </div>
    <div class="security-visual reveal">
      <svg class="rings-mini" viewBox="0 0 280 280" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <circle cx="140" cy="140" r="60" fill="none" stroke="#FFDF05" stroke-width="1.5" opacity="0.5"/>
        <circle cx="140" cy="140" r="100" fill="none" stroke="#EC8A16" stroke-width="1.5" opacity="0.4"/>
        <circle cx="140" cy="140" r="140" fill="none" stroke="#FFDF05" stroke-width="1.5" opacity="0.25"/>
      </svg>
      <div class="security-badge">● Always-on protection</div>
      <h3>Your data is your most valuable asset.</h3>
      <p>We treat it that way — with security built into the operation, not bolted on afterward. Focus on your business; we'll handle the safeguards.</p>
    </div>
  </div>
</section>

<section class="stats" id="stats">
  <div class="wrap stats-grid reveal-stag">
    <div class="stat-block">
      <div class="stat-num" data-count="50"><span class="count">0</span><span class="plus">+</span></div>
      <div class="stat-label">Clients Worldwide</div>
    </div>
    <div class="stat-block">
      <div class="stat-num" data-count="200"><span class="count">0</span><span class="plus">+</span></div>
      <div class="stat-label">Employees</div>
    </div>
    <div class="stat-block">
      <div class="stat-num" data-count="5000"><span class="count">0</span><span class="plus">+</span></div>
      <div class="stat-label">Active Calls per Day</div>
    </div>
  </div>
</section>

<section class="cta" id="contact">
  <div class="grain"></div>
  <div class="wrap reveal">
    <div class="eyebrow on-dark" style="justify-content:center;">Let's talk</div>
    <h2>Ready to put a <span class="accent">reliable voice</span> behind your business?</h2>
    <p>Tell us what you need handled — inbound, outbound, back-office, or all of it — and we'll build the team around it.</p>
    <div class="cta-actions">
      <a href="#" class="btn btn-primary">Book a Consultation</a>
      <a href="#" class="btn btn-outline">Calculate Savings</a>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <div class="footer-logo"><img src="logo-transparent.png" alt="EchoLine BPO"></div>
        <p>Outsourced voice and business process support, built around how your business actually runs.</p>
        <div class="footer-social" aria-label="Social links (to be added)">
          <a href="#" aria-label="LinkedIn">in</a>
          <a href="#" aria-label="Instagram">ig</a>
          <a href="#" aria-label="Facebook">fb</a>
        </div>
      </div>
      <div>
        <h4>Company</h4>
        <ul>
          <li><a href="#process">Our Process</a></li>
          <li><a href="#security">Security</a></li>
          <li><a href="#">Careers</a></li>
          <li><a href="#">Blog</a></li>
        </ul>
      </div>
      <div>
        <h4>Services</h4>
        <ul>
          <li><a href="#services">Inbound Services</a></li>
          <li><a href="#services">Outbound Services</a></li>
          <li><a href="#services">Non-Voice Services</a></li>
          <li><a href="#services">HR Outsourcing</a></li>
        </ul>
      </div>
      <div>
        <h4>Contact</h4>
        <ul>
          <li class="placeholder">Phone: [to be added]</li>
          <li class="placeholder">Email: [to be added]</li>
          <li class="placeholder">Address: [to be added]</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 EchoLine BPO. All rights reserved.</span>
      <span><a href="#">Privacy Policy</a></span>
    </div>
  </div>
</footer>

<script>
  const header = document.getElementById('siteHeader');
  window.addEventListener('scroll', () => {
    header.classList.toggle('scrolled', window.scrollY > 20);
  });

  const menuToggle = document.getElementById('menuToggle');
  const navLinks = document.getElementById('navLinks');
  menuToggle.addEventListener('click', () => navLinks.classList.toggle('open'));
  navLinks.querySelectorAll('a').forEach(link => link.addEventListener('click', () => navLinks.classList.remove('open')));

  const counters = document.querySelectorAll('.stat-num');
  const animateCount = (el) => {
    const target = parseInt(el.getAttribute('data-count'), 10);
    const countEl = el.querySelector('.count');
    const duration = 1500;
    const start = performance.now();
    const step = (now) => {
      const progress = Math.min((now - start) / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3);
      countEl.textContent = Math.floor(eased * target).toLocaleString();
      if (progress < 1) requestAnimationFrame(step);
      else countEl.textContent = target.toLocaleString();
    };
    requestAnimationFrame(step);
  };
  const statObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        animateCount(entry.target);
        statObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.5 });
  counters.forEach(c => statObserver.observe(c));

  const revealEls = document.querySelectorAll('.reveal, .reveal-stag');
  const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('in');
        revealObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });
  revealEls.forEach(el => revealObserver.observe(el));
</script>

</body>
</html>
