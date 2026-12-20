<!DOCTYPE html>
<html lang="sk">
<head>
<meta charset="utf-8">
<title>CFT – Častkovský florbalový turnaj</title>
<meta name="claude:search" content="Webstránka florbalového turnaja CFT (Častkovský florbalový turnaj) na modrom pozadí s otáčajúcou sa 3D loptičkou. Tímy v skupinách, pravidlá, tabuľky skupín a play-off pavúk so semifinále a finále.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800&family=Barlow:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#0A2158;--band:#0D2B70;--surf:#13357F;--ink:#F4F7FF;--muted:#A9BBE3;--line:#2C4C9A;--orange:#FF7A1A;--tint:#1D449E;--red:#FF5A5A;--green:#3DDC84;color-scheme:dark;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:64px}
body{margin:0;background:var(--bg);color:var(--ink);font:400 18px/1.55 Barlow,system-ui,sans-serif}
h1,h2,h3{font-family:"Barlow Condensed","Arial Narrow",sans-serif;font-weight:800;line-height:1.02;margin:0}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
nav{position:sticky;top:env(safe-area-inset-top,0px);background:rgba(10,33,88,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--line);z-index:5}
nav .wrap{display:flex;gap:6px;align-items:center;overflow-x:auto}
nav b{font:800 26px "Barlow Condensed",sans-serif;color:var(--orange);margin-right:14px}
nav a{color:var(--ink);text-decoration:none;font-weight:600;padding:17px 12px;white-space:nowrap;border-bottom:3px solid transparent}
nav a:hover{border-bottom-color:var(--orange)}
.hero{position:relative;overflow:hidden;background:radial-gradient(circle at 78% 45%,#2358C9 0,rgba(35,88,201,0) 55%),var(--bg);border-bottom:6px solid var(--orange)}
.rink{position:absolute;inset:0;width:100%;height:100%;opacity:.11}
.hero .wrap{position:relative;display:grid;grid-template-columns:1.2fr 1fr;align-items:center;gap:20px;padding-top:50px;padding-bottom:44px}
.hero small{display:block;font:800 36px "Barlow Condensed",sans-serif;color:var(--orange);margin-bottom:10px}
h1{font-size:clamp(56px,11vw,132px);text-transform:uppercase;line-height:.92;letter-spacing:-.01em;text-shadow:0 5px 0 rgba(0,0,0,.28)}
.tag{font:700 clamp(24px,3.6vw,36px)/1.1 "Barlow Condensed",sans-serif;margin:18px 0 0}
.cta{display:flex;flex-wrap:wrap;gap:12px;margin-top:24px}
.cta a{font:700 22px "Barlow Condensed",sans-serif;text-decoration:none;padding:12px 26px;border-radius:8px;border:3px solid var(--orange)}
.b1{background:var(--orange);color:#1A0E00}
.b2{color:var(--ink)}
.cta a:hover{background:#fff;border-color:#fff;color:#0A2158}
.ball{width:100%;max-width:400px;justify-self:center;cursor:grab;touch-action:none;user-select:none;filter:drop-shadow(0 0 36px rgba(120,170,255,.45))}
.ball:active{cursor:grabbing}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:30px}
.stats div{background:rgba(255,255,255,.08);border:1px solid var(--line);border-radius:10px;padding:12px 14px}
.stats strong{display:block;font:800 58px/1 "Barlow Condensed",sans-serif}
.stats span{color:var(--muted);font-size:15px}
section{padding:60px 0 54px}
section:nth-of-type(even){background:var(--band)}
h2{font-size:clamp(52px,10vw,92px);text-transform:uppercase;margin-bottom:8px}
h2::after{content:"";display:block;width:96px;height:7px;background:var(--orange);margin-top:12px;border-radius:2px}
.lead{margin-top:16px}
.lead{color:var(--muted);margin:0 0 28px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:18px}
.card{position:relative;overflow:hidden;background:var(--surf);border:1px solid var(--line);border-radius:12px;padding:22px;box-shadow:0 12px 30px rgba(0,0,0,.28)}
.card[data-l]::after{content:attr(data-l);position:absolute;right:16px;top:-24px;font:800 170px/1 "Barlow Condensed",sans-serif;color:#fff;opacity:.07;pointer-events:none}
.card h3{font-size:30px;margin-bottom:12px;color:#fff}
.teams{list-style:none;margin:0;padding:0;display:grid;gap:10px}
.teams li{display:flex;align-items:center;gap:12px;font-weight:600;font-size:20px}
.mono{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;font:800 21px "Barlow Condensed",sans-serif;color:#fff;border:2px solid rgba(255,255,255,.35)}
.big{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:14px;margin-bottom:20px}
.big div{border-left:5px solid var(--orange);background:var(--surf);padding:14px 18px;border-radius:0 10px 10px 0}
.big strong{display:block;font:800 56px/1 "Barlow Condensed",sans-serif}
.big small{color:var(--muted);font-size:16px}
.rules ul{margin:0;padding-left:20px}
.rules li{margin:7px 0}
.rules li::marker{color:var(--orange)}
.tw{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
th,td{padding:10px 6px;text-align:center;border-bottom:1px solid var(--line)}
th{color:var(--muted);font-weight:600;font-size:14px}
td:nth-child(2),th:nth-child(2){text-align:left;width:100%;font-weight:600}
td:first-child{white-space:nowrap;color:var(--muted)}
td:last-child{font:800 26px "Barlow Condensed",sans-serif;color:var(--orange)}
tr.up{background:var(--tint)}
tr.first td{color:var(--green)}
tr.last td{color:var(--red)}
tr.up td:first-child{box-shadow:inset 4px 0 0 var(--green)}
tr:not(.up) td:first-child{box-shadow:inset 4px 0 0 var(--red)}
.note{color:var(--muted);font-size:16px;margin:16px 0 0}
.ar{font-style:normal;font-weight:700}
.g{color:var(--green)}.r{color:var(--red)}
#playoff .in{border:3px solid var(--red);border-radius:12px;padding:28px 24px 12px;box-shadow:0 0 0 6px rgba(255,90,90,.15)}
.bracket{display:grid;grid-template-columns:minmax(0,1fr) 56px minmax(0,1fr);grid-template-rows:auto auto;align-items:center}
.s1{grid-column:1;grid-row:1;padding:11px 0}
.s2{grid-column:1;grid-row:2;padding:11px 0}
.fin{grid-column:3;grid-row:1/3}
.bracket .m,.bronze .m{margin:0}
.mh{display:block;padding:8px 14px;background:rgba(255,255,255,.07);font:700 20px "Barlow Condensed",sans-serif;color:var(--muted)}
.fin .m{border:3px solid var(--orange);box-shadow:0 0 30px rgba(255,122,26,.25)}
.fin .mh{color:var(--orange);font-size:26px}
.fin .m div{padding:18px 14px;font-size:20px}
.bronze{margin-top:26px;max-width:420px}
.sd{color:var(--muted);font-weight:400;font-size:14px;margin-left:8px}
.col h3{font-size:24px;color:var(--muted);margin:0 0 10px}
.col h3 span{font-size:20px}
.conn{grid-column:2;grid-row:1/3;align-self:stretch;position:relative;background:linear-gradient(var(--muted),var(--muted)) 100% 50%/50% 3px no-repeat}
.conn::before,.conn::after{content:"";position:absolute;left:0;width:50%;height:25%;border-right:3px solid var(--muted)}
.conn::before{top:25%;border-top:3px solid var(--muted)}
.conn::after{top:50%;border-bottom:3px solid var(--muted)}
@media (max-width:760px){.s1,.s2,.fin{grid-column:1;grid-row:auto}.fin{margin-top:14px}}
.m{background:var(--surf);border:1px solid var(--line);border-radius:10px;overflow:hidden;margin-bottom:18px}
.m div{display:flex;justify-content:space-between;padding:12px 14px;font-weight:600;gap:10px}
.m div+div{border-top:1px solid var(--line)}
.m div.w{background:var(--tint)}
.m span:last-child{font:800 24px "Barlow Condensed",sans-serif}
.match{background:var(--surf);border:1px solid var(--line);border-radius:12px;padding:18px 20px;display:grid;gap:6px}
.match.next{border-color:var(--orange);box-shadow:0 0 0 3px rgba(255,122,26,.28)}
.match .when{font:700 22px "Barlow Condensed",sans-serif;color:var(--orange)}
.match .vs{font:800 32px/1.1 "Barlow Condensed",sans-serif}
.match .vs i{font-style:normal;color:var(--muted);font-size:20px;padding:0 8px}
.match .ph{color:var(--muted);font-size:16px}
.badge{justify-self:start;background:var(--orange);color:#1A0E00;font-weight:700;font-size:14px;padding:2px 10px;border-radius:99px}
.mvp{grid-column:1/-1;display:flex;flex-wrap:wrap;align-items:center;gap:20px 40px;border-left:6px solid var(--orange);background:var(--tint)}
.mvp small{color:var(--muted);font-size:16px}
.mvp h3{font-size:44px;margin:4px 0}
.mv{text-align:center}
.mv strong{display:block;font:800 52px/1 "Barlow Condensed",sans-serif;color:var(--orange)}
.mv span{color:var(--muted);font-size:15px}
.lb{list-style:none;margin:0;padding:0}
.lb li{display:grid;grid-template-columns:26px 1fr auto;gap:10px;align-items:center;padding:9px 0;border-bottom:1px solid var(--line)}
.lb li>span:first-child{color:var(--muted)}
.lb small{color:var(--muted);font-size:15px}
.lb .v{font:800 28px "Barlow Condensed",sans-serif}
.lb li:first-child>span{color:var(--green)}
.lb li:last-child>span{color:var(--red)}
.mv strong.g{color:var(--green)}
footer{background:#071847;padding:30px 0 40px;color:var(--muted);font-size:16px}
:focus-visible{outline:3px solid var(--orange);outline-offset:2px}
@media (max-width:760px){.hero .wrap{grid-template-columns:1fr}.ball{max-width:230px;order:-1}.stats{grid-template-columns:repeat(2,1fr)}.bracket{grid-template-columns:1fr}.conn{display:none}}
</style>
</head>
<body>
<nav><div class="wrap"><b>CFT</b><a href="#timy">Tímy</a><a href="#pravidla">Pravidlá</a><a href="#zapasy">Zápasy</a><a href="#tabulka">Tabuľka</a><a href="#statistiky">Štatistiky</a><a href="#playoff">Play-off</a></div></nav>
<header class="hero">
<svg class="rink" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g fill="none" stroke="#fff" stroke-width="3"><rect x="40" y="40" width="920" height="420" rx="70"/><line x1="500" y1="40" x2="500" y2="460"/><circle cx="500" cy="250" r="70"/><rect x="40" y="170" width="90" height="160"/><rect x="870" y="170" width="90" height="160"/><circle cx="250" cy="150" r="6"/><circle cx="250" cy="350" r="6"/><circle cx="750" cy="150" r="6"/><circle cx="750" cy="350" r="6"/></g></svg>
<div class="wrap">
<div><small>CFT</small><h1>Častkovský florbalový turnaj</h1>
<p class="tag">Šesť tímov. Dve skupiny. Jeden víťaz.</p>
<div class="cta"><a class="b1" href="#zapasy">Najbližší zápas</a><a class="b2" href="#tabulka">Tabuľka</a></div>
<div class="stats"><div><strong id="s1"></strong><span>tímov</span></div><div><strong>2</strong><span>skupiny</span></div><div><strong>8 min</strong><span>tretina</span></div><div><strong>2 + 1</strong><span>formát hry</span></div></div></div>
<svg class="ball" id="ball" viewBox="-110 -100 220 240" role="img" aria-label="Florbalová loptička, otočíš ju ťahaním"></svg>
</div></header>
<section id="timy"><div class="wrap"><h2>Tímy</h2><p class="lead">V každej skupine hrajú traja. Do play-off idú dvaja najlepší.</p><div class="grid" id="teams"></div></div></section>
<section id="pravidla"><div class="wrap"><h2>Pravidlá</h2><p class="lead">Všetko, čo treba vedieť pred prvým buly.</p>
<div class="big"><div><strong>8 min</strong><small>jedna tretina</small></div><div><strong>2 min</strong><small>prestávka</small></div><div><strong>30 s</strong><small>time-out na tím</small></div><div><strong>2 + 1</strong><small>formát hry</small></div></div>
<div class="grid rules" id="rules"></div></div></section>
<section id="zapasy"><div class="wrap"><h2>Zápasy</h2><p class="lead">Najbližšie zápasy v poradí, v akom sa hrajú. Časy sú zatiaľ ukážkové.</p><div class="grid" id="matches"></div></div></section>
<section id="tabulka"><div class="wrap"><h2>Tabuľka</h2><p class="lead">Výhra dáva 2 body, prehra po predĺžení alebo nájazdoch 1 bod.</p><div class="grid" id="tables"></div>
<p class="note"><b class="ar g">▲</b> znamená postup do play-off, <b class="ar r">▼</b> koniec v skupine. Zelený riadok je 1. miesto, červený posledné. V skore je zelené číslo dané góly a červené inkasované. Výsledky sú zatiaľ ukážkové.</p></div></section>
<section id="statistiky"><div class="wrap"><h2>Štatistiky</h2><p class="lead">Kanadské body sú góly plus asistencie. Mená a čísla sú zatiaľ ukážkové.</p><div class="grid" id="stats"></div></div></section>
<section id="playoff"><div class="wrap"><div class="in"><h2>Play-off</h2>
<p class="lead">Víťazi semifinále hrajú o titul <b class="ar g">▲</b>, porazení o 3. miesto <b class="ar r">▼</b>.</p>
<div class="bracket"><div class="s1" id="sf1"></div><div class="s2" id="sf2"></div><div class="conn" aria-hidden="true"></div><div class="fin" id="fin"></div></div>
<div class="bronze" id="bronze"></div></div></div></section>
<footer><div class="wrap">Častkovský florbalový turnaj</div></footer>
<script>
// ÚDAJE: tu prepíš tímy, výsledky a pravidlá
const groups={
 "Skupina A":[{n:"Vlci",v:2,pp:0,p:0,gf:9,ga:3},{n:"Sokoli",v:1,pp:0,p:1,gf:6,ga:5},{n:"Medvede",v:0,pp:0,p:2,gf:2,ga:9}],
 "Skupina B":[{n:"Orly",v:1,pp:1,p:0,gf:7,ga:5},{n:"Žraloky",v:1,pp:0,p:1,gf:6,ga:6},{n:"Býky",v:1,pp:0,p:1,gf:5,ga:7}]
};
// skóre play-off: [domáci, hostia] alebo null
const score={sf1:null,sf2:null,final:null,bronze:null};
// najbližšie zápasy v poradí
const zapasy=[
 {kedy:"Sobota 14:00",faza:"Semifinále 1",a:"Vlci",b:"Žraloky"},
 {kedy:"Sobota 15:00",faza:"Semifinále 2",a:"Orly",b:"Sokoli"},
 {kedy:"Nedeľa 12:00",faza:"O 3. miesto",a:"Porazený SF1",b:"Porazený SF2"},
 {kedy:"Nedeľa 13:00",faza:"Finále",a:"Víťaz SF1",b:"Víťaz SF2"}
];
// hráči: g = góly, a = asistencie, m = trestné minúty
const players=[
 {n:"Matej Kováč",t:"Vlci",g:5,a:3,m:4},{n:"Peter Hudák",t:"Vlci",g:2,a:4,m:2},
 {n:"Samuel Novák",t:"Sokoli",g:4,a:2,m:6},{n:"Jakub Tóth",t:"Sokoli",g:1,a:3,m:0},
 {n:"Adam Varga",t:"Medvede",g:1,a:1,m:8},
 {n:"Filip Marek",t:"Orly",g:4,a:5,m:2},{n:"Tomáš Lukáč",t:"Orly",g:3,a:1,m:4},
 {n:"Dávid Baláž",t:"Žraloky",g:3,a:3,m:10},
 {n:"Michal Horváth",t:"Býky",g:2,a:2,m:6},{n:"Lukáš Sivák",t:"Býky",g:0,a:1,m:12}
];
const rules=[
 ["Hrací čas a prestávky",["Tretina trvá 8 minút","Prestávka trvá 2 minúty","Každý tím má nárok na 30-sekundový time-out","Formát hry: 2 + 1"]],
 ["Bodovanie a remíza",["Výhra v riadnom hracom čase: 2 body","Remíza: 2-minútové predĺženie a potom samostatné nájazdy","Víťaz predĺženia alebo nájazdov získava 2 body, zdolaný 1 bod"]],
 ["Tresty a vylúčenia",["Menší trest: 1 minúta","Väčší trest: 3 minúty","Trest za krv: 2 minúty","Fauly sa pískajú podobne ako v hokeji","Akýkoľvek zákrok voči súperovi sa posudzuje ako faul"]],
 ["Súboje, hokejka a loptička",["Hra do tela je povolená","Loptičku možno chytiť do ruky, ale treba ju hneď položiť na zem","Zakázané uvoľnenie platí, ak loptička prejde cez všetky čiary","Vysoká hokejka je vedená nad pásom","Získanie loptičky nadvihnutím súperovej hokejky je povolené, seknutie alebo klepnutie po nej je faul","Ak pri zdvihnutí hokejky nikomu neublížiš, nejde o vylúčenie, ale nasleduje buly vo tvojom obrannom pásme","Ak loptička skončí na sieti, vhadzuje sa buly z miesta, odkiaľ bola vystrelená"]]
];
const $=id=>document.getElementById(id);
const calc=t=>({...t,z:t.v+t.pp+t.p,b:t.v*2+t.pp});
const sorted=Object.fromEntries(Object.entries(groups).map(([g,ts])=>[g,ts.map(calc).sort((a,b)=>b.b-a.b||(b.gf-b.ga)-(a.gf-a.ga)||b.gf-a.gf)]));
$("s1").textContent=Object.values(groups).flat().length;
$("teams").innerHTML=Object.entries(groups).map(([g,ts])=>`<div class="card" data-l="${g.slice(-1)}"><h3>${g}</h3><ul class="teams">${ts.map(t=>`<li><span class="mono" style="background:hsl(${(t.n.charCodeAt(0)*47)%360} 60% 42%)">${t.n[0]}</span>${t.n}</li>`).join("")}</ul></div>`).join("");
$("rules").innerHTML=rules.map(([h,l])=>`<div class="card"><h3>${h}</h3><ul>${l.map(x=>`<li>${x}</li>`).join("")}</ul></div>`).join("");
$("tables").innerHTML=Object.entries(sorted).map(([g,ts])=>`<div class="card" data-l="${g.slice(-1)}"><h3>${g}</h3><div class="tw"><table><thead><tr><th>#</th><th>Tím</th><th>Z</th><th>V</th><th>PP</th><th>P</th><th>Skóre</th><th>B</th></tr></thead><tbody>${ts.map((t,i)=>`<tr class="${i<2?"up":""}${i===0?" first":""}${i===ts.length-1?" last":""}"><td>${i<2?'<b class="ar g">▲</b>':'<b class="ar r">▼</b>'} ${i+1}</td><td>${t.n}</td><td>${t.z}</td><td>${t.v}</td><td>${t.pp}</td><td>${t.p}</td><td><span class="g">${t.gf}</span>:<span class="r">${t.ga}</span></td><td>${t.b}</td></tr>`).join("")}</tbody></table></div></div>`).join("");
const [gA,gB]=Object.values(sorted);
const match=(a,b,s,lab,sd=[])=>{const w=s?(s[0]>s[1]?0:s[1]>s[0]?1:-1):-1;const row=(n,i)=>`<div class="${w===i?"w":""}"><span>${w<0?"":w===i?'<b class="ar g">▲</b> ':'<b class="ar r">▼</b> '}${n}${sd[i]?`<small class="sd">${sd[i]}</small>`:""}</span><span>${s?s[i]:"–"}</span></div>`;return `<div class="m"><span class="mh">${lab}</span>${row(a,0)}${row(b,1)}</div>`};
const sf=[[gA[0].n,gB[1].n],[gB[0].n,gA[1].n]];
const pick=(k,i)=>{const s=score[k];return s?sf[k==="sf1"?0:1][(s[0]>s[1])===(i===0)?0:1]:null};
$("sf1").innerHTML=match(...sf[0],score.sf1,"Semifinále 1",["1. v skupine A","2. v skupine B"]);
$("sf2").innerHTML=match(...sf[1],score.sf2,"Semifinále 2",["1. v skupine B","2. v skupine A"]);
$("fin").innerHTML=match(pick("sf1",0)||"Víťaz SF1",pick("sf2",0)||"Víťaz SF2",score.final,"Finále");
$("bronze").innerHTML=match(pick("sf1",1)||"Porazený SF1",pick("sf2",1)||"Porazený SF2",score.bronze,"O 3. miesto");
$("matches").innerHTML=zapasy.map((z,i)=>`<div class="match${i?"":" next"}">${i?"":'<span class="badge">Najbližší zápas</span>'}<span class="when">${z.kedy}</span><span class="vs">${z.a}<i>vs</i>${z.b}</span><span class="ph">${z.faza}</span></div>`).join("");
players.forEach(p=>p.kb=p.g+p.a);
const by=k=>[...players].sort((x,y)=>y[k]-x[k]||y.g-x.g);
const lb=(title,k,unit,n)=>`<div class="card"><h3>${title}</h3><ol class="lb">${by(k).slice(0,n).map((p,i)=>`<li><span>${i+1}.</span><span>${p.n}<br><small>${p.t}${k==="kb"?", "+p.g+" G + "+p.a+" A":""}</small></span><span class="v">${p[k]}${unit}</span></li>`).join("")}</ol></div>`;
const best=by("kb")[0];
$("stats").innerHTML=`<div class="card mvp"><div><small>Najlepší hráč turnaja podľa kanadských bodov</small><h3>${best.n}</h3><span>${best.t}</span></div><div class="mv"><strong class="g">${best.g}</strong><span>gólov</span></div><div class="mv"><strong>${best.a}</strong><span>asistencií</span></div><div class="mv"><strong>${best.kb}</strong><span>kanadských bodov</span></div></div>`+lb("Kanadské body","kb","",players.length)+lb("Najviac gólov","g","",players.length)+lb("Najviac asistencií","a","",players.length)+lb("Najviac trestných minút","m"," min",players.length);
// 3D florbalová loptička s 26 dierami
(()=>{const svg=$("ball"),R=90,hr=.2,P=[];
for(let x=-1;x<2;x++)for(let y=-1;y<2;y++)for(let z=-1;z<2;z++)if(x||y||z){const l=Math.hypot(x,y,z);P.push([x/l,y/l,z/l])}
svg.innerHTML=`<defs><radialGradient id="bg" cx=".35" cy=".3" r=".85"><stop offset="0" stop-color="#FFFFFF"/><stop offset=".45" stop-color="#EEF2F9"/><stop offset="1" stop-color="#A9B7D3"/></radialGradient><radialGradient id="hl" cx=".3" cy=".22" r=".35"><stop offset="0" stop-color="#fff" stop-opacity=".75"/><stop offset="1" stop-color="#fff" stop-opacity="0"/></radialGradient><radialGradient id="hole" cx=".5" cy=".4" r=".6"><stop offset="0" stop-color="#1B2A55"/><stop offset="1" stop-color="#3F5086"/></radialGradient><filter id="bl"><feGaussianBlur stdDeviation="5"/></filter></defs><ellipse cx="0" cy="112" rx="62" ry="8" fill="#000" opacity=".4" filter="url(#bl)"/><circle r="${R}" fill="url(#bg)"/><g id="holes"></g><circle r="${R}" fill="url(#hl)"/>`;
const g=svg.querySelector("#holes");let a=.5,t=.35,drag=null;const rm=matchMedia("(prefers-reduced-motion:reduce)").matches;
function draw(){const ca=Math.cos(a),sa=Math.sin(a),ct=Math.cos(t),st=Math.sin(t);
g.innerHTML=P.map(([x,y,z])=>{const x1=x*ca+z*sa,z1=-x*sa+z*ca,y2=y*ct-z1*st,z2=y*st+z1*ct;if(z2<.08)return"";
const px=(x1*R*.995).toFixed(1),py=(y2*R*.995).toFixed(1),ang=(Math.atan2(y2,x1)*180/Math.PI).toFixed(1),rx=(hr*R*z2).toFixed(1),ry=(hr*R).toFixed(1);
return `<g transform="translate(${px} ${py}) rotate(${ang})"><ellipse rx="${rx}" ry="${ry}" fill="url(#hole)" stroke="#8E9DBF" stroke-width="1.6"/><ellipse rx="${(rx*.7).toFixed(1)}" ry="${(ry*.7).toFixed(1)}" fill="#0F1A3C"/></g>`}).join("")}
svg.addEventListener("pointerdown",e=>{drag=[e.clientX,e.clientY];svg.setPointerCapture(e.pointerId)});
svg.addEventListener("pointermove",e=>{if(!drag)return;a+=(e.clientX-drag[0])*.012;t=Math.max(-1,Math.min(1,t+(e.clientY-drag[1])*.008));drag=[e.clientX,e.clientY];if(rm)draw()});
const end=()=>{drag=null};svg.addEventListener("pointerup",end);svg.addEventListener("pointercancel",end);
function tick(){if(!drag)a+=.008;draw();requestAnimationFrame(tick)}
rm?draw():tick()})();
</script>
</body>
</html>
