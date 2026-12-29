<!doctype html>
<html lang="en" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="dark light">
<link rel="icon" href="data:,">
<title>Saeed Ullah | Data &amp; BI Analyst, Riyadh</title>
<meta name="description" content="Data, reporting and BI analyst in Riyadh. SQL, Power BI, DAX, Excel and Python. 17 GitHub projects, 9 Power BI business projects, 8 certificates, including a Business Intelligence internship at Kaizen Hive.">
<meta property="og:title" content="Saeed Ullah | Data &amp; BI Analyst, Riyadh">
<meta property="og:description" content="SQL, Power BI, DAX, Excel and Python. Dashboards, KPI reporting and data analysis, with every project on GitHub.">
<meta property="og:url" content="https://saeedullah-tech.github.io/Portfolio/">
<meta property="og:image" content="https://saeedullah-tech.github.io/Portfolio/images/oil.jpg">
<meta name="twitter:card" content="summary_large_image">
<meta property="og:type" content="website">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Person","name":"Saeed Ullah","jobTitle":"Data and BI Analyst","address":{"@type":"PostalAddress","addressLocality":"Riyadh","addressCountry":"SA"},"alumniOf":"University of Malakand","knowsAbout":["SQL","Power BI","DAX","Excel","Python","Tableau","KPI reporting","Data cleaning"],"sameAs":["https://www.linkedin.com/in/saeedullah-tech","https://github.com/saeedullah-tech"]}</script>
<style>
:root{
  --bg:#060d18;--bg2:#0a1626;--panel:#0d1b2e;--panel2:#10233c;--ink:#eef4fb;--soft:#b7c6d8;--faint:#8ba0b7;
  --line:rgba(148,184,220,.18);--line2:rgba(148,184,220,.32);
  --teal:#2dd4bf;--teal2:#0ea88f;--cyan:#38bdf8;--amber:#f5b84c;--violet:#a78bfa;
  --nav:rgba(6,13,24,.78);--shadow:0 24px 60px rgba(0,0,0,.45);--card-shadow:0 14px 36px rgba(0,0,0,.32);
  --btn-ink:#04211b;--chip:rgba(45,212,191,.10);--input:#0a1829;
  --head:ui-rounded,"SF Pro Rounded","Segoe UI",system-ui,-apple-system,Arial,sans-serif;
  --body:system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  --mono:ui-monospace,"SF Mono","Cascadia Mono",Consolas,monospace;
}
html[data-theme="light"]{
  --bg:#eef3f8;--bg2:#e2ebf4;--panel:#ffffff;--panel2:#f4f8fc;--ink:#0c2138;--soft:#3f546d;--faint:#64798f;
  --line:rgba(20,60,100,.14);--line2:rgba(20,60,100,.28);
  --teal:#0b8a72;--teal2:#0b6b50;--cyan:#0277bd;--amber:#b7791f;--violet:#6d4fc2;
  --nav:rgba(238,243,248,.85);--shadow:0 24px 55px rgba(18,52,86,.16);--card-shadow:0 12px 30px rgba(18,52,86,.10);
  --btn-ink:#ffffff;--chip:rgba(11,138,114,.09);--input:#ffffff;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:84px}
body{background:var(--bg);color:var(--ink);font:17px/1.62 var(--body);-webkit-font-smoothing:antialiased;overflow-x:hidden;
  padding-bottom:max(env(safe-area-inset-bottom,0px),var(--bottom-padding,0px));transition:background .35s,color .35s}
::selection{background:var(--teal);color:#04211b}
a{color:inherit}
:focus-visible{outline:3px solid var(--amber);outline-offset:3px;border-radius:6px}
button,input{font:inherit}
button,[role="button"],summary{min-height:2.25rem}
.wrap{max-width:1160px;margin:0 auto;padding:0 24px}
.skip{position:absolute;left:16px;top:12px;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap;background:var(--amber);color:#1a1200;font-weight:700;z-index:50;border-radius:10px}
.skip:focus{width:auto;height:auto;clip-path:none;padding:12px 18px}
/* ---------- nav ---------- */
nav{position:sticky;top:0;z-index:20;background:var(--nav);backdrop-filter:blur(16px) saturate(1.4);-webkit-backdrop-filter:blur(16px) saturate(1.4);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;gap:18px;min-height:64px}
.logo{display:flex;align-items:center;gap:11px;text-decoration:none;font:700 17px var(--head);letter-spacing:-.01em;white-space:nowrap}
.logo .mark{width:36px;height:36px;border-radius:10px;display:grid;place-items:center;font:700 14px var(--mono);color:#04211b;
  background:linear-gradient(135deg,var(--teal),var(--cyan));box-shadow:0 6px 18px rgba(45,212,191,.35)}
.links{display:flex;gap:4px;margin-left:auto;align-items:center}
.links a{text-decoration:none;color:var(--soft);font-size:15px;font-weight:600;padding:9px 12px;border-radius:9px}
.links a:hover{color:var(--ink);background:var(--chip)}
.links a.hire{background:linear-gradient(135deg,var(--teal),var(--teal2));color:var(--btn-ink);padding:9px 18px;margin-left:6px}
.links a.hire:hover{filter:brightness(1.1);color:var(--btn-ink)}
#themeBtn{margin-left:8px;width:42px;height:42px;border-radius:11px;border:1px solid var(--line2);background:var(--panel);color:var(--ink);cursor:pointer;font-size:18px;line-height:1;display:grid;place-items:center}
#themeBtn:hover{border-color:var(--teal)}
@media(max-width:860px){.links a:not(.hire){display:none}.links a.hire{padding:9px 14px}}
/* ---------- hero ---------- */
header{position:relative;padding:76px 0 64px;overflow:hidden}
header::before{content:"";position:absolute;inset:-40% -10% auto;height:130%;pointer-events:none;
  background:
    radial-gradient(560px 380px at 12% 8%,rgba(45,212,191,.22),transparent 65%),
    radial-gradient(640px 420px at 88% 0%,rgba(56,189,248,.20),transparent 65%),
    radial-gradient(480px 340px at 55% 55%,rgba(167,139,250,.14),transparent 65%);
  animation:drift 16s ease-in-out infinite alternate}
@keyframes drift{from{transform:translate3d(-2%,0,0) scale(1)}to{transform:translate3d(2%,3%,0) scale(1.06)}}
header .wrap{position:relative}
.hero-grid{display:grid;grid-template-columns:1.05fr .95fr;gap:52px;align-items:center}
.status{display:inline-flex;align-items:center;gap:9px;font:600 13.5px var(--mono);color:var(--teal);
  border:1px solid var(--line2);background:var(--chip);padding:7px 14px;border-radius:999px;margin-bottom:24px}
.status .dot{width:8px;height:8px;border-radius:50%;background:var(--teal);box-shadow:0 0 0 0 rgba(45,212,191,.55);animation:pulse 2.2s infinite}
@keyframes pulse{70%{box-shadow:0 0 0 9px rgba(45,212,191,0)}100%{box-shadow:0 0 0 0 rgba(45,212,191,0)}}
h1{font:800 clamp(40px,5.6vw,66px)/1.04 var(--head);letter-spacing:-.025em}
h1 .grad{background:linear-gradient(92deg,var(--teal),var(--cyan) 55%,var(--violet));-webkit-background-clip:text;background-clip:text;color:transparent}
.lede{margin-top:22px;font-size:19.5px;color:var(--soft);max-width:34em}
.lede b{color:var(--ink);font-weight:650}
.cta{margin-top:30px;display:flex;flex-wrap:wrap;gap:12px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:12px 22px;border:1px solid var(--line2);border-radius:12px;
  text-decoration:none;font-weight:650;font-size:16px;background:var(--panel);transition:transform .18s,border-color .18s,box-shadow .18s}
.btn:hover{border-color:var(--teal);transform:translateY(-2px);box-shadow:var(--card-shadow)}
.btn.main{background:linear-gradient(135deg,var(--teal),var(--teal2));border-color:transparent;color:var(--btn-ink);box-shadow:0 12px 28px rgba(20,184,166,.32)}
/* dashboard visual */
.dash{background:linear-gradient(160deg,var(--panel2),var(--panel));border:1px solid var(--line2);border-radius:20px;
  box-shadow:var(--shadow);padding:20px;position:relative}
.dash-head{display:flex;align-items:center;gap:8px;margin-bottom:16px}
.dash-head .d{width:11px;height:11px;border-radius:50%}
.dash-head .t{margin-left:8px;font:600 13px var(--mono);color:var(--faint);letter-spacing:.02em}
.dash-head .live{margin-left:auto;font:700 11.5px var(--mono);color:var(--teal);border:1px solid var(--line2);padding:3px 9px;border-radius:999px}
.dash-kpis{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:14px}
.dk{background:var(--bg2);border:1px solid var(--line);border-radius:14px;padding:13px 14px}
.dk .n{font:800 27px/1 var(--head);letter-spacing:-.02em}
.dk .n small{font-size:16px;color:var(--teal)}
.dk .l{font-size:12.5px;color:var(--faint);margin-top:5px;line-height:1.35}
.dk .delta{font:700 12px var(--mono);color:var(--teal)}
.dash-panels{display:grid;grid-template-columns:1.35fr 1fr;gap:12px}
.dp{background:var(--bg2);border:1px solid var(--line);border-radius:14px;padding:14px}
.dp h3{font:650 13px var(--body);color:var(--soft);margin-bottom:12px}
.bars{display:flex;align-items:flex-end;gap:10px;height:104px;padding-top:6px}
.bar{flex:1;display:flex;flex-direction:column;align-items:center;gap:7px;height:100%;justify-content:flex-end}
.bar i{display:block;width:100%;max-width:34px;border-radius:7px 7px 3px 3px;transform-origin:bottom;animation:grow 1.1s cubic-bezier(.2,.8,.25,1) both}
.bar span{font:600 11px var(--mono);color:var(--faint)}
.bar b{font:700 12.5px var(--mono);color:var(--ink)}
@keyframes grow{from{transform:scaleY(0)}to{transform:scaleY(1)}}
.legend{list-style:none;display:grid;gap:9px;font-size:13.5px;color:var(--soft)}
.legend li{display:flex;align-items:center;gap:9px}
.legend i{width:11px;height:11px;border-radius:3.5px;flex:none}
.legend b{margin-left:auto;font-family:var(--mono);color:var(--ink)}
.dash-tools{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.dash-tools span{font:600 12.5px var(--mono);color:var(--soft);border:1px solid var(--line);background:var(--bg2);padding:5px 11px;border-radius:999px}
/* KPI strip */
.kpis{margin-top:56px;display:grid;grid-template-columns:repeat(5,1fr);border:1px solid var(--line);border-radius:18px;
  background:var(--panel);box-shadow:var(--card-shadow);overflow:hidden}
.kpi{padding:22px 20px;text-align:left}
.kpi+.kpi{border-left:1px solid var(--line)}
.kpi .num{font:800 clamp(28px,3.4vw,40px)/1 var(--head);letter-spacing:-.02em;
  background:linear-gradient(92deg,var(--teal),var(--cyan));-webkit-background-clip:text;background-clip:text;color:transparent}
.kpi .lab{margin-top:7px;font-size:14px;color:var(--faint);line-height:1.4}
@media(max-width:980px){.hero-grid{grid-template-columns:1fr;gap:40px}.kpis{grid-template-columns:repeat(2,1fr)}.kpi+.kpi{border-left:none}.kpi{border-top:1px solid var(--line)}.kpi:nth-child(-n+2){border-top:none}.kpi:nth-child(even){border-left:1px solid var(--line)}.kpi:last-child{grid-column:1/-1}}
/* ---------- sections ---------- */
section{padding:72px 0;border-top:1px solid var(--line);position:relative}
.sec-head{display:flex;align-items:baseline;gap:16px;flex-wrap:wrap;margin-bottom:10px}
h2{font:800 clamp(28px,3.6vw,38px)/1.12 var(--head);letter-spacing:-.02em}
.sec-head .rule{flex:1;height:1px;background:linear-gradient(90deg,var(--line2),transparent);min-width:60px}
.sub{color:var(--soft);margin-bottom:36px;max-width:44em}
.reveal{transform:translateY(16px);transition:transform .65s ease}
.reveal.in{opacity:1;transform:none}
/* about */
.about-grid{display:grid;grid-template-columns:1.25fr .85fr;gap:44px;align-items:start}
.about p{color:var(--soft);margin-bottom:15px;font-size:17.5px}
.about p b{color:var(--ink)}
.snap{background:var(--panel);border:1px solid var(--line);border-radius:18px;box-shadow:var(--card-shadow);overflow:hidden}
.snap div{padding:17px 22px}
.snap div+div{border-top:1px solid var(--line)}
.snap dt{font:650 12.5px var(--mono);letter-spacing:.06em;text-transform:uppercase;color:var(--teal);margin-bottom:4px}
.snap dd{font-weight:600;font-size:16px;line-height:1.5}
@media(max-width:900px){.about-grid{grid-template-columns:1fr}}
/* experience */
.timeline{position:relative;margin-left:8px;padding-left:34px}
.timeline::before{content:"";position:absolute;left:7px;top:8px;bottom:8px;width:2px;
  background:linear-gradient(180deg,var(--teal),var(--cyan),var(--violet),var(--line2));border-radius:2px}
.job{position:relative;padding:6px 0 30px}
.job:last-child{padding-bottom:4px}
.job::before{content:"";position:absolute;left:-34px;top:12px;width:16px;height:16px;border-radius:50%;
  background:var(--bg);border:3.5px solid var(--teal);box-shadow:0 0 0 5px var(--chip)}
.job-card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:22px 26px;box-shadow:var(--card-shadow);transition:border-color .2s,transform .2s}
.job-card:hover{border-color:var(--line2);transform:translateY(-2px)}
.job-top{display:flex;flex-wrap:wrap;align-items:baseline;gap:6px 16px}
.job h3{font:750 21px var(--head);letter-spacing:-.01em}
.when{margin-left:auto;font:650 13px var(--mono);color:var(--amber);border:1px solid var(--line2);padding:4px 11px;border-radius:999px;white-space:nowrap}
.org{color:var(--teal);font-weight:700;margin:3px 0 12px}
ul.pts{padding-left:20px;color:var(--soft)}
ul.pts li{margin-bottom:6px}
ul.pts li::marker{color:var(--teal)}
.big{font-weight:650;color:var(--ink)}
/* projects */
.controls{position:sticky;top:64px;z-index:10;background:var(--nav);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  border:1px solid var(--line);border-radius:16px;padding:14px;margin-bottom:14px;box-shadow:var(--card-shadow)}
.search-row{display:flex;gap:10px;flex-wrap:wrap}
.search-box{flex:1;min-width:220px;display:flex;align-items:center;gap:10px;background:var(--input);border:1px solid var(--line2);border-radius:12px;padding:0 14px}
.search-box svg{flex:none;color:var(--faint)}
#search{flex:1;min-width:0;background:none;border:none;color:var(--ink);padding:12px 0;font-size:16px;outline:none}
#search::placeholder{color:var(--faint)}
.ghost-btn{border:1px solid var(--line2);background:var(--panel);color:var(--soft);border-radius:12px;padding:0 16px;font-weight:650;cursor:pointer;min-height:46px}
.ghost-btn:hover{color:var(--ink);border-color:var(--teal)}
.filters{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.fbtn{border:1px solid var(--line2);background:transparent;color:var(--soft);border-radius:999px;padding:8px 16px;font-weight:650;font-size:14.5px;cursor:pointer;min-height:40px;transition:all .18s}
.fbtn:hover{color:var(--ink);border-color:var(--teal)}
.fbtn[aria-pressed="true"]{background:linear-gradient(135deg,var(--teal),var(--teal2));border-color:transparent;color:var(--btn-ink)}
.count-line{color:var(--faint);font-size:14.5px;margin:4px 2px 22px;font-family:var(--mono)}
.group{margin-top:40px}
.group:first-of-type{margin-top:6px}
.group>h3{font:750 23px var(--head);display:flex;flex-wrap:wrap;align-items:baseline;gap:6px 14px;margin-bottom:16px;letter-spacing:-.01em}
.group>h3 span{font:600 14px var(--mono);color:var(--faint)}
.group>h3 .tag{font:700 12px var(--mono);padding:4px 10px;border-radius:999px;border:1px solid var(--line2);color:var(--teal);background:var(--chip)}
.pgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px;align-items:start}
@media(max-width:860px){.pgrid{grid-template-columns:1fr}.controls{top:60px}}
details.proj{background:var(--panel);border:1px solid var(--line);border-radius:16px;box-shadow:var(--card-shadow);overflow:hidden;transition:border-color .2s}
details.proj:hover{border-color:var(--line2)}
details.proj[open]{border-color:var(--teal)}
details.proj summary{list-style:none;cursor:pointer;padding:20px 22px;display:grid;grid-template-columns:1fr auto;gap:5px 14px;align-items:start}
details.proj summary::-webkit-details-marker{display:none}
details.proj summary::after{content:"+";grid-column:2;grid-row:1/4;width:34px;height:34px;border-radius:10px;display:grid;place-items:center;
  font:600 21px/1 var(--head);color:var(--teal);border:1px solid var(--line2);background:var(--chip);transition:transform .25s}
details.proj[open] summary::after{content:"\2212"}
.pt{font:750 18.5px/1.3 var(--head);letter-spacing:-.01em}
.res{color:var(--soft);font-size:15.5px;grid-column:1}
.tools{grid-column:1;display:flex;flex-wrap:wrap;gap:6px;margin-top:5px}
.tools i{font:600 12px var(--mono);font-style:normal;color:var(--cyan);border:1px solid var(--line);background:var(--bg2);padding:3px 9px;border-radius:999px}
.pbody{padding:0 22px 20px;border-top:1px dashed var(--line);padding-top:16px}
.gh-link{display:inline-flex;align-items:center;gap:7px;margin-top:14px;color:var(--teal);font-weight:700;text-decoration:none;font-size:15px;padding:8px 0}
.gh-link:hover{text-decoration:underline}
.chips{display:flex;flex-wrap:wrap;gap:12px}
.chip-card{display:flex;align-items:center;gap:12px;background:var(--panel);border:1px solid var(--line);border-radius:16px;
  padding:18px 22px;text-decoration:none;font-weight:700;box-shadow:var(--card-shadow)}
.chip-card:hover{border-color:var(--teal)}
.chip-card small{display:block;font-weight:600;color:var(--faint);font-size:13.5px}
.chip-card .arr{margin-left:8px;color:var(--teal);font-size:20px}
.empty{display:none;text-align:center;padding:48px 20px;border:1.5px dashed var(--line2);border-radius:16px;color:var(--soft)}
.empty.show{display:block}
[hidden]{display:none!important}
/* skills */
.skills{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.skill-card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:26px;box-shadow:var(--card-shadow)}
.skill-card .ic{width:46px;height:46px;border-radius:13px;display:grid;place-items:center;margin-bottom:16px}
.skill-card h3{font:750 19px var(--head);margin-bottom:14px}
.skill-card ul{list-style:none}
.skill-card li{color:var(--soft);padding:7px 0;border-top:1px solid var(--line);font-size:15.5px}
.skill-card li:first-child{border-top:none;padding-top:0}
@media(max-width:900px){.skills{grid-template-columns:1fr}}
/* education */
.edu-card{display:flex;gap:18px;align-items:center;background:linear-gradient(120deg,var(--panel2),var(--panel));
  border:1px solid var(--line2);border-radius:18px;padding:24px 28px;margin-bottom:26px;box-shadow:var(--card-shadow)}
.edu-card .ic{width:54px;height:54px;flex:none;border-radius:15px;display:grid;place-items:center;
  background:linear-gradient(135deg,var(--amber),#e08a2e);color:#2a1800}
.edu-card h3{font:750 20px var(--head)}
.edu-card p{color:var(--soft)}
.certs{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;list-style:none}
.certs li{display:flex;gap:12px;align-items:flex-start;background:var(--panel);border:1px solid var(--line);
  border-radius:13px;padding:15px 18px;color:var(--soft);font-size:15.5px}
.certs li .ck{flex:none;width:23px;height:23px;border-radius:50%;display:grid;place-items:center;margin-top:1px;
  background:var(--chip);color:var(--teal);font-size:13px;font-weight:800;border:1px solid var(--line2)}
.certs li.new{color:var(--ink);font-weight:700;border-color:var(--teal)}
.certs li.new .ck{background:linear-gradient(135deg,var(--teal),var(--teal2));color:var(--btn-ink);border:none}
@media(max-width:760px){.certs{grid-template-columns:1fr}.edu-card{flex-direction:column;align-items:flex-start}}
/* contact */
.contact{border-top:none;padding-bottom:0}
.contact-panel{position:relative;overflow:hidden;border-radius:26px;padding:56px clamp(24px,5vw,60px);
  background:linear-gradient(130deg,#07332b,#0a2a44 55%,#241a4d);color:#fff;box-shadow:var(--shadow)}
.contact-panel::before{content:"";position:absolute;inset:0;pointer-events:none;
  background:radial-gradient(520px 300px at 90% 0%,rgba(45,212,191,.35),transparent 65%),
             radial-gradient(460px 280px at 0% 110%,rgba(56,189,248,.30),transparent 65%)}
.contact-panel>*{position:relative}
.contact h2{color:#fff;max-width:20em}
.contact p{color:#c9d9ea;max-width:46em;margin:18px 0 30px;font-size:17.5px}
.contact .btn{background:rgba(255,255,255,.08);border-color:rgba(255,255,255,.35);color:#fff}
.contact .btn.main{background:#fff;color:#0a2a44;border-color:#fff;box-shadow:none}
.contact .btn:hover{border-color:var(--teal)}
footer{padding:34px 0 40px;color:var(--faint);font-size:14.5px}
footer .wrap{display:flex;flex-wrap:wrap;gap:8px 22px;justify-content:space-between}
footer a{color:var(--soft);text-decoration:none;font-weight:600;padding:6px 0}
footer a:hover{color:var(--teal)}
@media(max-width:560px){
  header{padding:52px 0 48px}section{padding:54px 0}
  .dash-panels{grid-template-columns:1fr}.dash-kpis{grid-template-columns:repeat(3,1fr);gap:8px}
  .dk .n{font-size:21px}.when{margin-left:0}
  .timeline{padding-left:26px}.job::before{left:-26px}
  .job-card{padding:20px}
}
@media(prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  *,*::before,*::after{animation-duration:.001s!important;animation-iteration-count:1!important;transition-duration:.001s!important}
  .reveal{opacity:1;transform:none}
}
@media print{
  nav,.controls,.cta,#themeBtn,.status{display:none!important}
  body{background:#fff;color:#111;font-size:12.5pt}
  header,section{padding:26px 0}
  .dash,.kpis,.snap,.job-card,details.proj,.skill-card,.certs li,.edu-card{box-shadow:none;border-color:#bbb;background:#fff}
  .contact-panel{background:#fff;color:#111;border:1px solid #bbb}
  .contact h2,.contact p{color:#111}
  .reveal{opacity:1;transform:none}
  details.proj{break-inside:avoid}
  a{text-decoration:none}
}
.hero-shot img{display:block;width:100%;border-radius:16px;border:1px solid var(--line2);box-shadow:var(--shadow)}
.hero-shot figcaption{margin-top:10px;font-size:14px;color:var(--faint)}
.shot{grid-column:1/-1;width:100%;aspect-ratio:16/9;object-fit:cover;object-position:top;border-radius:10px;border:1px solid var(--line);margin-top:10px;background:#fff}
.case{display:grid;grid-template-columns:1.1fr 1fr;gap:32px;align-items:center;margin-top:36px}
.case img{width:100%;border-radius:14px;border:1px solid var(--line2)}
.case h3{font:750 23px var(--head);margin-bottom:12px}
.case p{color:var(--soft);margin-bottom:8px}.case p b{color:var(--ink)}
@media(max-width:860px){.case{grid-template-columns:1fr;gap:16px}html{scroll-padding-top:120px}
nav .wrap{flex-wrap:wrap;gap:0;padding-top:8px}.links{width:100%;margin:0;overflow-x:auto;padding:6px 0}
.links a:not(.hire){display:block;white-space:nowrap;padding:8px;font-size:14px}.links a.hire{margin:0}#themeBtn{flex:none}.controls{position:static}}
</style>
</head>
<body>
<a class="skip" href="#main">Skip to content</a>
<nav aria-label="Main navigation"><div class="wrap">
<a class="logo" href="#top"><span class="mark" aria-hidden="true">SU</span>Saeed Ullah</a>
<div class="links">
<a href="#about">About</a><a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#skills">Skills</a><a href="#education">Education</a>
<a href="#contact" class="hire">Contact</a>
<button id="themeBtn" type="button" aria-label="Switch to light theme" title="Toggle dark / light theme">☀️</button>
</div></div></nav>

<header id="top"><div class="wrap">
<div class="hero-grid">
<div>
<p class="status"><span class="dot" aria-hidden="true"></span>Open to data &amp; BI roles · Riyadh, Saudi Arabia</p>
<h1>Saeed Ullah, <span class="grad">data and BI analyst</span> in Riyadh</h1>
<p class="lede">I turn messy tables into dashboards and reports that managers can act on. I work in <b>SQL, Power BI, DAX, Excel and Python</b>, and I already handle stock and data for 400+ locations at Noon. I recently completed a <b>Business Intelligence internship at Kaizen Hive</b> with 9 Power BI business projects.</p>
<div class="cta">
<a class="btn main" href="CV.pdf" download="Saeed-Ullah-CV.pdf">⬇ Download CV</a>
<a class="btn" href="#projects">See my projects</a>
<a class="btn" href="mailto:Saeedtech990@gmail.com">Email me</a>
</div>
</div>

<figure class="hero-shot"><img src="images/oil.jpg" alt="Oil and gas executive dashboard built in Power BI"><figcaption>Oil &amp; Gas Executive Dashboard, one of my Power BI projects</figcaption></figure>
</div>

<dl class="kpis" aria-label="Key numbers">
<div class="kpi"><div class="num"><span data-count="17">17</span></div><div class="lab">GitHub projects, each with its own write-up</div></div>
<div class="kpi"><div class="num"><span data-count="9">9</span></div><div class="lab">Power BI business projects at Kaizen Hive</div></div>
<div class="kpi"><div class="num"><span data-count="8">8</span></div><div class="lab">Certificates, including a BI internship</div></div>
<div class="kpi"><div class="num"><span data-count="400">400</span>+</div><div class="lab">Stock locations handled at Noon</div></div>
<div class="kpi"><div class="num"><span data-count="20000">20,000</span>+</div><div class="lab">Items counted across those locations</div></div>
</dl>
</div></header>

<main id="main">
<section id="featured"><div class="wrap">
<div class="sec-head reveal"><h2>Featured work</h2><span class="rule" aria-hidden="true"></span></div>
<article class="case reveal"><img src="https://github.com/saeedullah-tech/Portfolio-Images/blob/28e4cab1c4d7bc04fb44ef50166e73f518da52f2/Jobs%20Market.png" alt="Saudi Job Market Analysis screenshot" loading="lazy"><div><h3>Saudi Job Market Analysis</h3><p><b>Problem:</b> Where are the jobs in Saudi Arabia, and at what level?</p><p><b>What I did:</b> Cleaned and analyzed 3,519 Bayt.com postings in PostgreSQL.</p><p><b>Finding:</b> Riyadh had 41% of postings, and mid-career was the most requested level.</p><p><b>Recommendation:</b> Graduates should target Riyadh and prepare for strong competition.</p><a class="gh-link" href="https://github.com/saeedullah-tech/Saudi-Job-Market-Analysis-Bayt.com-Dataset" target="_blank" rel="noopener">View on GitHub ↗</a></div></article>
<article class="case reveal"><img src="" alt="HR Attrition Analysis screenshot" loading="lazy"><div><h3>HR Attrition Analysis</h3><p><b>Problem:</b> Who is leaving the company, and where should HR act?</p><p><b>What I did:</b> Built a Power BI dashboard with DAX, Power Query and a star schema.</p><p><b>Finding:</b> About 69% of the 237 leavers earned up to 5K, and 60% were entry-level.</p><p><b>Recommendation:</b> Review entry-level pay and follow up with staff in their first two years.</p><a class="gh-link" href="https://github.com/saeedullah-tech/HR-Attrition-Analysis-Dashboard" target="_blank" rel="noopener">View on GitHub ↗</a></div></article>
<article class="case reveal"><img src="images/regional.jpg" alt="Regional Sales Performance screenshot" loading="lazy"><div><h3>Regional Sales Performance</h3><p><b>Problem:</b> Which regions are growing and which are falling behind?</p><p><b>What I did:</b> Modeled about 10,000 sample orders and wrote year-over-year DAX measures.</p><p><b>Finding:</b> South made $71K against Central’s $471K and fell 31% year over year.</p><p><b>Recommendation:</b> Check South’s products and states before adding budget.</p><a class="gh-link" href="https://github.com/saeedullah-tech/Sales-Analysis" target="_blank" rel="noopener">View on GitHub ↗</a></div></article>
</div></section>

<section id="about"><div class="wrap">
<div class="sec-head reveal"><h2>About</h2><span class="rule" aria-hidden="true"></span></div>
<div class="about-grid">
<div class="about reveal">
<p>I hold a Bachelor’s degree in <b>Computer Science</b> from the University of Malakand, Pakistan. I enjoy the full path from raw data to a decision: cleaning it, writing the queries, modeling it, and presenting it in a dashboard people actually use.</p>
<p>Alongside my day job I have built 17 projects across sales, HR, finance, retail, oil and gas, and inventory, using public datasets, plus 9 business projects in Power BI during my Business Intelligence internship at Kaizen Hive (November 2026). The GitHub projects each have their own write-up.</p>
<p>My work experience is in Saudi warehouses, inventory, operations and construction, so I understand the data behind stock, attendance, and case tracking, not only the tools.</p>
</div>
<dl class="snap reveal" aria-label="Snapshot">
<div><dt>Looking for</dt><dd>Any data, reporting, or analytics role where I can use SQL, Power BI, Excel, and Python</dd></div>
<div><dt>Based in</dt><dd>Riyadh, Saudi Arabia (transferable Iqama)</dd></div>
<div><dt>Languages</dt><dd>English (fluent), Arabic (intermediate), Urdu (native)</dd></div>
<div><dt>Proof of work</dt><dd>17 GitHub projects, 9 Power BI business projects, 8 certificates</dd></div>
</dl>
</div>
</div></section>

<section id="experience"><div class="wrap">
<div class="sec-head reveal"><h2>Experience</h2><span class="rule" aria-hidden="true"></span></div>
<p class="sub reveal">Operations and data roles where accuracy and reporting were part of the daily job.</p>
<div class="timeline">
<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Inventory Associate</h3><span class="when">Oct 2026 – present</span></div>
<div class="org">Noon, Riyadh</div>
<ul class="pts">
<li class="big">Count stock across 400+ locations covering 20,000+ items, about 300 locations per shift.</li>
<li>Lead a team of 15 to 20 people every week and have trained 10+ new staff.</li>
<li>Check incoming deliveries and delivery notes, and handle returns, damaged goods and expiry date checks.</li>
<li>Investigate differences between system and physical stock and flag mismatches for correction.</li>
<li>Check stock across multiple storage locations to keep availability records reliable.</li>
</ul></div></article>

<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Business Intelligence Intern</h3><span class="when">Nov 2026</span></div>
<div class="org">Kaizen Hive, online</div>
<ul class="pts">
<li>Completed 9 business projects in Power BI.</li>
<li>Wrote DAX measures for revenue, totals, year-to-date, monthly, daily and regional views.</li>
</ul></div></article>

<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Data Clerk</h3><span class="when">Aug 2026 – Sep 2026</span></div>
<div class="org">Keemart, Riyadh</div>
<ul class="pts">
<li>Handled 200+ records, invoices and requests a day.</li>
<li>Maintained attendance records and goods updates so warehouse data stayed current and consistent.</li>
<li>Prepared and organized goods-related documentation for warehouse operations.</li>
</ul></div></article>

<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Data &amp; Operations Associate</h3><span class="when">Mar 2026 – Aug 2026 · Part-time</span></div>
<div class="org">Travel &amp; Visa Services Agency, Riyadh</div>
<ul class="pts">
<li>Maintained trackers for visa applications, client bookings, and case status, handling 10+ requests a day.</li>
<li>Consolidated data from several intake sources into recurring management reports.</li>
<li>Standardized Excel reporting templates, cutting the time spent building weekly updates.</li>
</ul></div></article>

<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Foreman</h3><span class="when">Mar 2026 – Aug 2026</span></div>
<div class="org">Construction company, Riyadh</div>
<ul class="pts">
<li>Led a crew of about 20 workers, assigning daily tasks to meet work targets.</li>
<li>Changed the Excel formulas for daily oil and vehicle records, saving around 40 minutes a day.</li>
<li>Looked after site safety and prepared reports.</li>
</ul></div></article>

<article class="job reveal"><div class="job-card">
<div class="job-top"><h3>Document Controller</h3><span class="when">Mar 2024 – Sep 2025</span></div>
<div class="org">C&amp;W, Pakistan</div>
<ul class="pts">
<li>Organized project documents, records, and correspondence to company and client standards.</li>
<li>Tracked submission, review, and approval cycles across departments.</li>
<li>Set up a filing and version-control system that improved retrieval and reduced duplicate errors.</li>
<li>Kept logs and registers that supported audit readiness and reporting.</li>
</ul></div></article>
</div>
</div></section>

<section id="projects"><div class="wrap">
<div class="sec-head reveal"><h2>Projects</h2><span class="rule" aria-hidden="true"></span></div>
<p class="sub reveal">Search by tool or keyword, filter by category, and select a project to see what I built and what it showed. Most projects have a repository on GitHub.</p>

<div class="controls reveal">
<div class="search-row">
<label class="search-box">
<svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.8-3.8"/></svg>
<span class="sr-only" style="position:absolute;left:-9999px">Search projects</span>
<input id="search" type="search" placeholder="Search projects — try “DAX”, “fraud”, “SQL”…" autocomplete="off" aria-label="Search projects">
</label>
<button class="ghost-btn" id="expandBtn" type="button">Expand all</button>
</div>
<div class="filters" role="group" aria-label="Filter projects by category">
<button class="fbtn" type="button" data-filter="all" aria-pressed="true">All projects</button>
<button class="fbtn" type="button" data-filter="bi" aria-pressed="false">Internship</button>
<button class="fbtn" type="button" data-filter="dashboards" aria-pressed="false">Dashboards</button>
<button class="fbtn" type="button" data-filter="sql-python" aria-pressed="false">SQL &amp; Python</button>
<button class="fbtn" type="button" data-filter="excel" aria-pressed="false">Excel</button>
<button class="fbtn" type="button" data-filter="also" aria-pressed="false">Also on GitHub</button>
</div>
</div>
<p class="count-line" id="countLine" role="status" aria-live="polite"></p>

<div class="group" data-group="bi">
<h3>Business Intelligence internship <span class="tag">Kaizen Hive · November 2026</span></h3>
<div class="pgrid">
<details class="proj" open data-cat="bi">
<summary><span class="pt">9 Business Projects in Power BI</span>
<span class="res">Nine business reports, each built around DAX measures that answer the questions managers ask about sales and performance.</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>KPI reporting</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Wrote DAX measures for totals, subtotals, revenue, row counts, and averages.</li>
<li>Built time-based measures for year-to-date, monthly, and daily views.</li>
<li>Broke results down by region to show where performance is strong or weak.</li>
<li>Completed during my Business Intelligence internship at Kaizen Hive.</li>
</ul></div></details>
</div></div>

<div class="group" data-group="dashboards">
<h3>Power BI and Tableau dashboards <span>7 projects</span></h3>
<div class="pgrid">
<details class="proj" data-cat="dashboards">
<summary><span class="pt">HR Attrition Analysis Dashboard</span>
<span class="res">Employees earning up to 5K made up about 69% of the 237 who left.</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>Power Query</i><i>Star schema</i></span><img class="shot" src="images/hr.jpg" alt="Screenshot: HR Attrition Analysis Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Built KPIs and slicers (gender, department, job level) so HR can see who is leaving and why.</li>
<li>Found that 60.34% of leavers are entry-level, most leave within two years, and ages 26 to 35 are the largest group (116 people).</li>
<li>Added an executive summary page naming the highest-risk salary band, roles, and tenure period.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/HR-Attrition-Analysis-Dashboard" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">Oil &amp; Gas Executive Dashboard</span>
<span class="res">Three linked dashboards covering finance, production, safety, and emissions.</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>Power Query</i><i>Excel</i></span><img class="shot" <img src="https://raw.githubusercontent.com/saeedullah-tech/REAL-ESTATE-dashboard/478561926d32a2a1eca5c53b12d2e515036d76b3/Power%20BI%20Desktop%2003_04_2026%2012_33_32.png" 
     alt="Real Estate Power BI Dashboard" 
     width="100%"> alt="Screenshot: Oil &amp; Gas Executive Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Modeled the data as a star schema with Operations, Maintenance, and Monthly KPI fact tables.</li>
<li>Wrote DAX for revenue, maintenance cost, production, YoY and MoM trends, and target versus actual.</li>
<li>Added slicers, drill-through, and cross-filtering so executives can compare countries and site types.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Oil-Gas-Dashboard-Power-BI" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">European Real Estate Pricing Dashboard</span>
<span class="res">5,000+ listings across 10 cities, with a pricing risk model.</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>Data modeling</i><i>Maps</i></span><img class="shot" ![Real Estate Dashboard](https://raw.githubusercontent.com/saeedullah-tech/REAL-ESTATE-dashboard/478561926d32a2a1eca5c53b12d2e515036d76b3/Power%20BI%20Desktop%2003_04_2026%2012_33_32.png) alt="Screenshot: European Real Estate Pricing Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Wrote DAX measures for price growth %, price per m², days on market, and an amenities score.</li>
<li>Classified listings as Overpriced, Below District Average, or Normal to show pricing risk by owner and property type.</li>
<li>Added map visuals of price growth by city and country to support location decisions.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/REAL-ESTATE-dashboard" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">Regional Sales Performance Dashboard</span>
<span class="res">South made $71K against Central’s $471K, and its sales fell 31% year over year.</span>
<span class="tools"><i>Power BI</i><i>DAX time intelligence</i><i>Star schema</i></span><img class="shot" src="images/regional.jpg" alt="Screenshot: Regional Sales Performance Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Modeled about 10,000 US orders (2022 to 2024) with Date, Geography, Product, and Customer dimensions.</li>
<li>Wrote current-year, prior-year, YoY growth, and profit margin measures using SAMEPERIODLASTYEAR.</li>
<li>Added a state map, ranked bars, monthly trend lines against the prior year, and region filters.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Sales-Analysis" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">Mobile Sales Performance Dashboard</span>
<span class="res">4,000+ transactions in one reporting view.</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>Data modeling</i></span><img class="shot" src="images/mobile.jpg" alt="Screenshot: Mobile Sales Performance Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Wrote DAX for month-to-date sales, average price, and quantity.</li>
<li>Mapped top cities (Delhi, Mumbai, Bangalore) and compared Apple, Samsung, OnePlus, and Vivo.</li>
<li>Linked customer ratings and payment methods to buying behavior.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Mobile-Sales-Dashboard" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">Tableau HR Analytics Dashboard</span>
<span class="res">237 of 1,470 employees left (16%), most of them in R&amp;D.</span>
<span class="tools"><i>Tableau</i><i>Dashboard design</i></span><img class="shot" ![Real Estate DAshboard](https://github.com/saeedullah-tech/Portfolio-Images/blob/78a56b15dfbb995811ea1fc49cb66b61cc400b48/TableauHR_Dashboard.png" alt="Screenshot: Tableau HR Analytics Dashboard) loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Built a one-page HR dashboard with KPI cards for employee count, attrition count, attrition rate, active employees, and average age, plus an education filter.</li>
<li>Broke attrition down by department (R&amp;D 133, Sales 92, HR 12), education field, and gender (150 male, 87 female).</li>
<li>Compared attrition by gender across five age groups.</li>
<li>Added a job satisfaction heatmap by job role to show where low ratings are concentrated.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/HR-Analytics-Dashboard-Tableau-" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="dashboards">
<summary><span class="pt">Credit Card Fraud Risk Dashboard</span>
<span class="res">Identity theft was the largest fraud type at 24%, and December had the most cases (34).</span>
<span class="tools"><i>Power BI</i><i>DAX</i><i>Data visualization</i></span><img class="shot" src="images/fraud.jpg" alt="Screenshot: Credit Card Fraud Risk Dashboard" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Built KPI cards for fraud rate (28.6%) and fraud cases (286), with filters for fraud type, state, and merchant.</li>
<li>Compared transaction amounts across five fraud types and six categories, showing card-not-present fraud with the highest amounts and e-commerce and transportation as frequent targets.</li>
<li>Charted fraud by state (Maharashtra 36, Karnataka 34) and by month, plus a donut chart of amounts by risk level.</li>
<li>Wrote DAX measures for fraud rate %, fraud count, and total transaction amount.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Credit-Card-Fraud-Risk-Analysis" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>
</div></div>

<div class="group" data-group="sql-python">
<h3>SQL and Python analysis <span>6 projects</span></h3>
<div class="pgrid">
<details class="proj" data-cat="sql-python">
<summary><span class="pt">Retail Sales Data Analysis</span>
<span class="res">Transaction data cleaned and analyzed by category, customer, and time of day.</span>
<span class="tools"><i>PostgreSQL</i><i>SQL</i><i>CTEs</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Checked key columns for nulls, then answered seven business questions with aggregations and GROUP BY.</li>
<li>Ranked the top 5 customers by spend and compared sales across product categories.</li>
<li>Used a CTE to split sales into morning, afternoon, and evening shifts.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/SQL_Retail_Sales_P1" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="sql-python">
<summary><span class="pt">Netflix Content Analysis</span>
<span class="res">14 business questions answered across the full catalog.</span>
<span class="tools"><i>PostgreSQL</i><i>SQL</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Used window functions, array unnesting, and date parsing to break content down by country, genre, director, and cast.</li>
<li>Found the top 5 countries by content volume and ranked India’s release years by output.</li>
<li>Documented every query in the repository so results can be reproduced.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/netflixSQL-project" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="sql-python">
<summary><span class="pt">Saudi Job Market Analysis</span>
<span class="res">3,519 Bayt.com job postings analyzed in SQL: Riyadh had 41% of them.</span>
<span class="tools"><i>PostgreSQL</i><i>SQL</i><i>Bayt.com data</i></span><img class="shot" src="images/saudi.jpg" alt="Screenshot: Saudi Job Market Analysis" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Cleaned the data in PostgreSQL, handling blank values and removing duplicate postings.</li>
<li>Compared postings by city, industry, career level and company.</li>
<li>Riyadh had 1,443 postings, and mid-career was the most requested level.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Saudi-Job-Market-Analysis-Bayt.com-Dataset" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="sql-python">
<summary><span class="pt">Diwali Sales Analysis</span>
<span class="res">11,239 clean records and women driving 70% of revenue.</span>
<span class="tools"><i>Python</i><i>Pandas</i><i>NumPy</i><i>Seaborn</i></span><img class="shot" src="images/diwali.jpg" alt="Screenshot: Diwali Sales Analysis" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Fixed missing values and data types in 11,000+ festive-season transactions.</li>
<li>Segmented by demographics and region with Pandas, finding top states, occupations, and product categories.</li>
<li>Used Seaborn charts to describe the target customer profile.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Sales_Analysis" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="sql-python">
<summary><span class="pt">Pizza Sales Analysis</span>
<span class="res">817.86K revenue from 21,350 orders and 49,574 pizzas, with an average order of 38.31.</span>
<span class="tools"><i>PostgreSQL</i><i>SQL</i><i>Power BI</i></span><img class="shot" src="images/pizza.jpg" alt="Screenshot: Pizza Sales Analysis" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Used SQL to calculate revenue, average order value, pizzas per order, and each category and size’s share of sales, then trends by day, month, and quarter.</li>
<li>Built a two-page Power BI report: a sales overview and a best-and-worst sellers page ranked by revenue, quantity, and orders.</li>
<li>Found that sales peak in July and on Friday and Saturday evenings, the Classic category earns the most, and Large pizzas dominate revenue.</li>
<li>Thai Chicken Pizza earned the most revenue, while Classic Deluxe led in quantity and orders.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Pizza-Sales-Analysis" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="sql-python">
<summary><span class="pt">Library Management System</span>
<span class="res">A six-table PostgreSQL database with 16 queries, from data entry to branch performance reports.</span>
<span class="tools"><i>PostgreSQL</i><i>pgAdmin</i><i>SQL</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Designed the schema for branches, employees, books, members, issued books, and returns, with primary and foreign keys.</li>
<li>Wrote queries covering inserts, updates, deletes, joins, subqueries, GROUP BY, and HAVING.</li>
<li>Used CREATE TABLE AS to build summary tables for book issue counts, active members, and a branch performance report.</li>
<li>Built an overdue report that lists books not returned after 30 days, with member details and days overdue.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Library-Management-System-" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>
</div></div>

<div class="group" data-group="excel">
<h3>Excel solutions <span>3 projects</span></h3>
<div class="pgrid">
<details class="proj" data-cat="excel">
<summary><span class="pt">Inventory Management System</span>
<span class="res">A full stock tracker with automatic low-stock alerts, built in Excel with no add-ins.</span>
<span class="tools"><i>Excel</i><i>Pivot tables</i><i>Pivot charts</i><i>Formulas</i></span><img class="shot" src="https://github.com/saeedullah-tech/Inventory-Management-System-Excel-Template-/blob/6895be750e5b25a1b1a18100e462779f290e0b4f/Inevntory%20Managment.png" alt="Screenshot: Inventory Management System" loading="lazy"></summary>
<div class="pbody"><ul class="pts">
<li>Two entry sheets (purchases and sales) drive the inventory ledger, dashboard, charts, and pivots automatically.</li>
<li>Flags items that fall below their sales rate in red and shows the vendor’s phone number for re-ordering.</li>
<li>Dashboard KPIs cover stock value, purchases, sales, and profit or loss, with top 5 product and customer rankings.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Inventory-Management-System-Excel-Template-" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="excel">
<summary><span class="pt">Operations Data Quality Monitoring</span>
<span class="res">Tracks every missing record from flagged to corrected.</span>
<span class="tools"><i>Excel</i><i>Pivot tables</i><i>Conditional formatting</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Flagged blank cells as REVIEW and marked validated fixes as OK to keep an audit trail.</li>
<li>Summarized pending versus completed corrections by employee and by category with pivot charts.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/Excel-Based-Data-Quality-and-Monitoring-Dashboard" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>

<details class="proj" data-cat="excel">
<summary><span class="pt">Excel Pivot Sales Dashboard</span>
<span class="res">Sales trends, order status, and customer segments in one filterable view.</span>
<span class="tools"><i>Excel</i><i>Pivot tables</i><i>Pivot charts</i><i>Slicers</i></span></summary>
<div class="pbody"><ul class="pts">
<li>Tracked monthly sales to show seasonality and the strongest and weakest periods.</li>
<li>Broke orders down by Delivered, Cancelled, Returned, and Refunded to expose fulfillment problems.</li>
<li>Segmented customers by gender, age group, and state, with slicers so managers can filter without help.</li>
</ul><a class="gh-link" href="https://github.com/saeedullah-tech/excel-pivot-dashboard-project" target="_blank" rel="noopener">View on GitHub ↗</a></div></details>
</div></div>

<div class="group" data-group="also">
<h3>Also on GitHub</h3>
<div class="chips">
<a class="chip-card proj-item" data-cat="also" data-search="power bi car sales dashboard github" href="https://github.com/saeedullah-tech/powerbi-car-sales-dashboard" target="_blank" rel="noopener">
<span>Power BI Car Sales Dashboard<small>github.com/saeedullah-tech/powerbi-car-sales-dashboard</small></span><span class="arr" aria-hidden="true">↗</span></a>
</div></div>

<div class="empty" id="emptyState">
<p><strong>No projects match that search.</strong></p>
<p>Try a tool name like “Power BI”, “SQL” or “Excel”, or clear the filter.</p>
</div>
</div></section>

<section id="skills"><div class="wrap">
<div class="sec-head reveal"><h2>Skills and tools</h2><span class="rule" aria-hidden="true"></span></div>
<p class="sub reveal">The tools I use in my projects, grouped by what I use them for.</p>
<div class="skills">
<div class="skill-card reveal">
<div class="ic" style="background:rgba(56,189,248,.14);color:var(--cyan)" aria-hidden="true">
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><ellipse cx="12" cy="5.5" rx="7.5" ry="3"/><path d="M4.5 5.5v13c0 1.7 3.4 3 7.5 3s7.5-1.3 7.5-3v-13"/><path d="M4.5 12c0 1.7 3.4 3 7.5 3s7.5-1.3 7.5-3"/></svg></div>
<h3>Query and model</h3>
<ul><li>SQL (PostgreSQL, MySQL)</li><li>pgAdmin 4</li><li>Data modeling and star schemas</li><li>Database management</li></ul>
</div>
<div class="skill-card reveal">
<div class="ic" style="background:rgba(45,212,191,.14);color:var(--teal)" aria-hidden="true">
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 20V10M10 20V4M16 20v-8M22 20H2"/></svg></div>
<h3>Visualize and report</h3>
<ul><li>Power BI (DAX measures, time intelligence, Power Query)</li><li>Excel (pivot tables, VLOOKUP, advanced formulas)</li><li>Google Sheets</li><li>Tableau</li><li>KPI and performance reporting</li></ul>
</div>
<div class="skill-card reveal">
<div class="ic" style="background:rgba(167,139,250,.16);color:var(--violet)" aria-hidden="true">
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m8 6-5 6 5 6M16 6l5 6-5 6"/></svg></div>
<h3>Analyze and clean</h3>
<ul><li>Python (Pandas, NumPy, Matplotlib, Seaborn)</li><li>R and RStudio, Jupyter</li><li>Data cleaning and ETL concepts</li><li>Exploratory, statistical, and trend analysis</li></ul>
</div>
</div>
</div></section>

<section id="education"><div class="wrap">
<div class="sec-head reveal"><h2>Education and certifications</h2><span class="rule" aria-hidden="true"></span></div>
<p class="sub reveal">Degree first, then the certifications behind the projects above.</p>
<div class="edu-card reveal">
<div class="ic" aria-hidden="true">
<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 9 12 4 2 9l10 5 10-5Z"/><path d="M6 11.5V16c0 1.7 2.7 3 6 3s6-1.3 6-3v-4.5"/><path d="M22 9v5"/></svg></div>
<div><h3>Bachelor of Science in Computer Science</h3><p>University of Malakand, Pakistan · 2019–2023</p><p>Final-year project: online hotel reservation website, leading 4 teammates.</p></div>
</div>
<ul class="certs reveal">
<li><span class="ck" aria-hidden="true">✓</span>Business Intelligence Internship, Kaizen Hive (December 2026)</li>
<li><span class="ck" aria-hidden="true">✓</span>Data Analytics and Business Intelligence, DigiSkills (2025)</li>
<li><span class="ck" aria-hidden="true">✓</span>Power BI for Beginners, Simplilearn (2026)</li>
<li><span class="ck" aria-hidden="true">✓</span>Introduction to SQL, Simplilearn (2026)</li>
<li><span class="ck" aria-hidden="true">✓</span>Introduction to MS Excel, Simplilearn (2026)</li>
<li><span class="ck" aria-hidden="true">✓</span>Introduction to Finance and Accounting, Simplilearn (2026)</li>
<li><span class="ck" aria-hidden="true">✓</span>Web Designing and WordPress, WisdomX Academy (2024)</li>
<li><span class="ck" aria-hidden="true">✓</span>Soft Skills Training, OEC and ICMPD (2025)</li>
</ul>
</div></section>

<section id="contact" class="contact"><div class="wrap">
<div class="contact-panel reveal">
<h2>Open to data, reporting, and analytics roles in Saudi Arabia</h2>
<p>Data and BI analyst, reporting and MIS, business and operations analyst, supply chain and inventory analytics, or data coordination and master data: if the job runs on data and reports, I can contribute. I am in Riyadh with a transferable Iqama and can interview in English, with Arabic at an intermediate level. Send me a role and I will reply with relevant projects.</p>
<div class="cta">
<a class="btn main" href="mailto:Saeedtech990@gmail.com">Saeedtech990@gmail.com</a>
<a class="btn" href="https://wa.me/966569883507" target="_blank" rel="noopener">WhatsApp ↗</a>
<a class="btn" href="https://www.linkedin.com/in/saeedullah-tech" target="_blank" rel="noopener">LinkedIn ↗</a>
<a class="btn" href="https://github.com/saeedullah-tech" target="_blank" rel="noopener">GitHub ↗</a>
<a class="btn" href="CV.pdf" download="Saeed-Ullah-CV.pdf">⬇ Download CV</a>
</div>
</div>
</div></section>
</main>

<footer><div class="wrap">
<span>© 2026 Saeed Ullah, Riyadh, Saudi Arabia</span>
<span><a href="https://github.com/saeedullah-tech" target="_blank" rel="noopener">GitHub</a> · <a href="https://www.linkedin.com/in/saeedullah-tech" target="_blank" rel="noopener">LinkedIn</a> · <a href="mailto:Saeedtech990@gmail.com">Email</a></span>
</div></footer>

<script>
(function(){
  "use strict";
  var reduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  /* Theme toggle (dark default) */
  var root = document.documentElement, btn = document.getElementById("themeBtn");
  function setTheme(t){
    root.setAttribute("data-theme", t);
    var dark = t === "dark";
    btn.textContent = dark ? "☀️" : "🌙";
    btn.setAttribute("aria-label", dark ? "Switch to light theme" : "Switch to dark theme");
  }
  setTheme("dark");
  btn.addEventListener("click", function(){
    setTheme(root.getAttribute("data-theme") === "dark" ? "light" : "dark");
  });

  /* Animated KPI counters */
  function animateCount(el){
    var target = parseInt(el.getAttribute("data-count"), 10) || 0;
    if (reduced){ el.textContent = target.toLocaleString("en-US"); return; }
    var start = null, dur = 800;
    function step(ts){
      if (!start) start = ts;
      var p = Math.min((ts - start) / dur, 1);
      var eased = 1 - Math.pow(1 - p, 3);
      el.textContent = Math.round(target * eased).toLocaleString("en-US");
      if (p < 1) requestAnimationFrame(step);
    }
    requestAnimationFrame(step);
  }
  var counters = document.querySelectorAll("[data-count]");
  if ("IntersectionObserver" in window && !reduced){
    var cio = new IntersectionObserver(function(entries){
      entries.forEach(function(e){
        if (e.isIntersecting){ animateCount(e.target); cio.unobserve(e.target); }
      });
    }, {threshold: .4});
    counters.forEach(function(c){ cio.observe(c); });
  } else {
    counters.forEach(animateCount);
  }

  /* Scroll reveal */
  var reveals = document.querySelectorAll(".reveal");
  if ("IntersectionObserver" in window && !reduced){
    var rio = new IntersectionObserver(function(entries){
      entries.forEach(function(e){
        if (e.isIntersecting){ e.target.classList.add("in"); rio.unobserve(e.target); }
      });
    }, {threshold: .08, rootMargin: "0px 0px -30px 0px"});
    reveals.forEach(function(r){ rio.observe(r); });
  } else {
    reveals.forEach(function(r){ r.classList.add("in"); });
  }

  /* Project search + category filters */
  var search = document.getElementById("search");
  var fbtns = Array.prototype.slice.call(document.querySelectorAll(".fbtn"));
  var groups = Array.prototype.slice.call(document.querySelectorAll(".group"));
  var items = Array.prototype.slice.call(document.querySelectorAll("details.proj, .proj-item"));
  var countLine = document.getElementById("countLine");
  var empty = document.getElementById("emptyState");
  var activeFilter = "all";

  items.forEach(function(it){
    if (!it.getAttribute("data-search")){
      it.setAttribute("data-search", it.textContent.toLowerCase().replace(/\s+/g, " "));
    }
  });

  function applyFilter(){
    var q = (search.value || "").trim().toLowerCase();
    var terms = q ? q.split(/\s+/) : [];
    var visible = 0;
    items.forEach(function(it){
      var catOk = activeFilter === "all" || it.getAttribute("data-cat") === activeFilter;
      var hay = it.getAttribute("data-search");
      var qOk = terms.every(function(t){ return hay.indexOf(t) !== -1; });
      var show = catOk && qOk;
      it.hidden = !show;
      if (show) visible++;
    });
    groups.forEach(function(g){
      var any = g.querySelectorAll("details.proj:not([hidden]), .proj-item:not([hidden])").length > 0;
      g.hidden = !any;
    });
    empty.classList.toggle("show", visible === 0);
    countLine.textContent = "Showing " + visible + " of " + items.length + " entries (17 GitHub projects + Kaizen Hive internship)" +
      (q ? " for \u201C" + search.value.trim() + "\u201D" : "");
  }
  fbtns.forEach(function(b){
    b.addEventListener("click", function(){
      activeFilter = b.getAttribute("data-filter");
      fbtns.forEach(function(x){ x.setAttribute("aria-pressed", x === b ? "true" : "false"); });
      applyFilter();
    });
  });
  search.addEventListener("input", applyFilter);
  applyFilter();

  /* Expand / collapse all visible projects */
  var expandBtn = document.getElementById("expandBtn");
  var expanded = false;
  expandBtn.addEventListener("click", function(){
    expanded = !expanded;
    document.querySelectorAll("details.proj:not([hidden])").forEach(function(d){ d.open = expanded; });
    expandBtn.textContent = expanded ? "Collapse all" : "Expand all";
  });

  /* Print: open every project so nothing is hidden on paper */
  window.addEventListener("beforeprint", function(){
    document.querySelectorAll("details.proj").forEach(function(d){ d.open = true; });
  });
})();
</script>
</body>
</html>
