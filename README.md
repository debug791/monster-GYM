# monster-GYM
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Monster Gym</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800;900&family=Barlow:wght@400;500;600;700&display=swap">
<style>
:root,:root[data-theme="dark"]{--bg:#0d0826;--bg2:#160c3a;--card:#1d1250;--line:#3a2a85;--text:#f1edff;--mute:#b3a8e6;--violet:#8b3dff;--blue:#2f7bff;--cyan:#4fd1ff;--grad:linear-gradient(120deg,#8b3dff,#2f7bff);--ok:#5be3a8;--err:#ff7a9c}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d0826;--bg2:#160c3a;--card:#1d1250;--line:#3a2a85;--text:#f1edff;--mute:#b3a8e6}}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:70px;scroll-behavior:smooth}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--text);font:400 16px/1.55 "DM Sans",system-ui,sans-serif}
h1,h2,h3{font-family:Anton,Impact,sans-serif;font-weight:400;letter-spacing:.02em;margin:0;line-height:1}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--cyan);outline-offset:2px}
.wrap{max-width:1080px;margin:0 auto;padding:0 20px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
header .wrap{display:flex;align-items:center;justify-content:space-between;height:60px;gap:12px}
.logo{font-family:Anton,Impact,sans-serif;font-size:24px;background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
nav{display:flex;gap:18px;align-items:center}
nav a{color:var(--mute);font-weight:500}nav a:hover{color:var(--text)}
.btn{border:0;border-radius:10px;padding:11px 20px;font-weight:700;cursor:pointer;background:var(--grad);color:#fff;transition:transform .15s,box-shadow .15s}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px #8b3dff55}
.btn.ghost{background:transparent;border:1.5px solid var(--line);color:var(--text)}
.btn.ghost:hover{border-color:var(--cyan);box-shadow:none}
.cartbtn{position:relative;padding:9px 14px}
.cartbtn b{position:absolute;top:-7px;right:-7px;background:var(--cyan);color:#0d0826;border-radius:99px;font-size:12px;min-width:20px;height:20px;display:grid;place-items:center}
.hero{padding:64px 0 56px;background:radial-gradient(60% 70% at 80% 0%,#2f7bff44,transparent),radial-gradient(60% 80% at 0% 100%,#8b3dff44,transparent)}
.hero h1{font-size:clamp(76px,19vw,210px);background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;line-height:.9;animation:rise .8s ease-out both}
@keyframes rise{from{opacity:0;transform:translateY(30px) scale(.97)}}
.hero p{max-width:48ch;color:var(--mute);font-size:19px;margin:18px 0 26px}
.row{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
.rep{margin-top:34px;display:flex;align-items:center;gap:16px;flex-wrap:wrap;color:var(--mute)}
.rep button{border-radius:99px;padding:10px 18px}
.bar{flex:1 1 180px;max-width:300px;height:10px;background:var(--card);border-radius:9px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--grad);transition:width .2s}
section{padding:64px 0}
section h2{font-size:clamp(34px,6vw,54px);margin-bottom:10px}
.sub{color:var(--mute);max-width:56ch;margin:0 0 28px}
.toggle{display:inline-flex;background:var(--card);border-radius:99px;padding:4px;margin-bottom:24px}
.toggle button{border:0;background:transparent;padding:8px 18px;border-radius:99px;cursor:pointer;font-weight:700;color:var(--mute)}
.toggle button.on{background:var(--grad);color:#fff}
.grid{display:grid;gap:18px;grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.plan{background:var(--card);border:1.5px solid var(--line);border-radius:18px;padding:26px;display:flex;flex-direction:column;gap:14px}
.plan.hot{border-color:var(--violet);box-shadow:0 0 0 4px #8b3dff30}
.plan h3{font-size:28px}
.price{font-family:Anton,Impact,sans-serif;font-size:48px}.price small{font:400 15px "DM Sans",sans-serif;color:var(--mute)}
.plan ul{list-style:none;padding:0;margin:0;color:var(--mute);display:grid;gap:8px;flex:1}
.plan li::before{content:"✓ ";color:var(--cyan);font-weight:700}
.tag{align-self:flex-start;background:var(--grad);padding:3px 12px;border-radius:99px;font-size:13px;font-weight:700}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:22px}
.filters button{border:1.5px solid var(--line);background:transparent;border-radius:99px;padding:7px 16px;cursor:pointer;color:var(--mute);font-weight:500}
.filters button.on{background:var(--violet);border-color:var(--violet);color:#fff}
.prod{background:var(--card);border-radius:16px;overflow:hidden;display:flex;flex-direction:column}
.prod .pic{height:130px;display:grid;place-items:center;font-size:56px;background:linear-gradient(135deg,#8b3dff55,#2f7bff55)}
.prod div.b{padding:16px;display:flex;flex-direction:column;gap:6px;flex:1}
.prod h3{font-family:"DM Sans",sans-serif;font-weight:700;font-size:17px;letter-spacing:0}
.prod p{margin:0;color:var(--mute);font-size:14px;flex:1}
.prod .foot{display:flex;justify-content:space-between;align-items:center;margin-top:8px}
.prod .foot strong{font-size:20px}
.prod .btn{padding:8px 14px}
.contact{display:grid;gap:28px;grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.info{display:grid;gap:14px;align-content:start;color:var(--mute)}
.info b{color:var(--text);display:block}
form{display:grid;gap:14px}
label{display:grid;gap:6px;font-weight:500;font-size:14px}
input,select,textarea{background:var(--bg2);border:1.5px solid var(--line);border-radius:10px;padding:11px 12px;width:100%}
input:focus,select:focus,textarea:focus{border-color:var(--cyan);outline:none}
.err{color:var(--err);font-size:13px;min-height:0}
.ok{background:#5be3a822;border:1.5px solid var(--ok);border-radius:12px;padding:16px;color:var(--text)}
footer{border-top:1px solid var(--line);padding:28px 0;color:var(--mute);text-align:center;font-size:14px}
.ov{position:fixed;inset:0;background:#05021ccc;z-index:40;display:none;align-items:center;justify-content:center;padding:16px}
.ov.open{display:flex}
.modal{background:var(--bg2);border:1.5px solid var(--line);border-radius:18px;padding:26px;width:100%;max-width:440px;max-height:90vh;overflow:auto;position:relative}
.modal h3{font-size:28px;margin-bottom:6px}
.x{position:absolute;top:10px;right:12px;background:none;border:0;font-size:26px;cursor:pointer;color:var(--mute)}
.drawer{justify-content:flex-end;padding:0}
.drawer .modal{max-width:400px;height:100%;max-height:100%;border-radius:18px 0 0 18px;display:flex;flex-direction:column;padding-top:env(safe-area-inset-top,0px)}
.item{display:flex;gap:12px;align-items:center;padding:12px 0;border-bottom:1px solid var(--line)}
.item span.e{font-size:30px}.item .t{flex:1}.item small{color:var(--mute)}
.qty{display:flex;align-items:center;gap:8px}
.qty button{width:28px;height:28px;border-radius:8px;border:1.5px solid var(--line);background:transparent;cursor:pointer}
.total{display:flex;justify-content:space-between;font-size:20px;font-weight:700;margin:16px 0}
@media (max-width:640px){nav a.hide{display:none}.hero{padding-top:40px}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
body::before{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;background:radial-gradient(50% 40% at 90% 10%,#2f7bff2e,transparent),radial-gradient(45% 45% at 5% 60%,#8b3dff2e,transparent),linear-gradient(#ffffff08 1px,transparent 1px) 0 0/48px 48px,linear-gradient(90deg,#ffffff08 1px,transparent 1px) 0 0/48px 48px}
.hero{position:relative;overflow:hidden;padding:110px 0 90px;background:linear-gradient(180deg,#120a36,var(--bg));border-bottom:1px solid var(--line)}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,var(--bg) 8%,transparent 70%);pointer-events:none}
.hero .wrap{position:relative;z-index:2}
.scene{position:absolute;inset:0;width:100%;height:100%}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:1px;background:var(--line);border-bottom:1px solid var(--line)}
.stats div{background:var(--bg2);padding:24px 12px;text-align:center;color:var(--mute);font-size:14px}
.stats b{display:block;font:400 40px Anton,Impact,sans-serif;background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.zone{border-radius:18px;overflow:hidden;border:1.5px solid var(--line);background:var(--card)}
.zone .z{height:170px;display:grid;place-items:center;background:radial-gradient(circle at 50% 25%,#5b43c4,#120a35 75%)}
.zone .z svg{width:68%;filter:drop-shadow(0 8px 10px #0008)}
.zone .t{padding:18px}.zone h3{font-size:26px;margin-bottom:6px}.zone p{margin:0;color:var(--mute);font-size:14px}
.plan{background:linear-gradient(160deg,#27177a,#150d3d)}
.prod{border:1px solid var(--line)}
.prod .pic{height:150px;font-size:0;background:radial-gradient(circle at 50% 20%,#5b43c4,#120a35 75%)}
.prod .pic svg{width:78%;height:auto;filter:drop-shadow(0 8px 10px #0008)}
.item span.e{width:64px;height:48px;border-radius:10px;background:radial-gradient(circle at 50% 20%,#5b43c4,#120a35);display:grid;place-items:center}
.item span.e svg{width:54px}
@media (max-width:640px){.hero{padding:70px 0 60px}.scene{opacity:.5}}
body{font-family:Barlow,"Segoe UI",system-ui,sans-serif;font-size:17px}
h1,h2,h3,.logo,.price,.stats b,.btn{font-family:"Big Shoulders Display",Impact,sans-serif}
h1,h2,h3{font-weight:800;text-transform:uppercase;letter-spacing:.015em}
.hero h1{font-weight:900;font-size:clamp(90px,24vw,260px)}
.logo{font-weight:900;font-size:28px;letter-spacing:.04em}
.btn{font-weight:800;font-size:17px;letter-spacing:.06em;text-transform:uppercase;padding:12px 24px}
.price{font-weight:800}.price small{font-family:Barlow,sans-serif;font-weight:500}
.prod h3{font-family:Barlow,sans-serif;font-weight:700;text-transform:none;font-size:18px;letter-spacing:0}
.stats b{font-weight:800;font-size:46px}
.bgfx{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
.bgfx i{position:absolute;border-radius:50%;filter:blur(90px);opacity:.28;animation:drift 28s ease-in-out infinite alternate}
.bgfx i:nth-child(1){width:46vmax;height:46vmax;left:-12vmax;top:-10vmax;background:#8b3dff}
.bgfx i:nth-child(2){width:40vmax;height:40vmax;right:-10vmax;top:20vh;background:#2f7bff;animation-duration:34s;animation-delay:-8s}
.bgfx i:nth-child(3){width:34vmax;height:34vmax;left:30vw;bottom:-16vmax;background:#5b2bd9;animation-duration:40s;animation-delay:-16s}
@keyframes drift{to{transform:translate(12vmax,8vmax) scale(1.15)}}
.beam{transform-box:fill-box;transform-origin:50% 0;animation:sway 7s ease-in-out infinite alternate}
.beam.b2{animation-direction:alternate-reverse;animation-duration:9s}
@keyframes sway{from{transform:rotate(-6deg)}to{transform:rotate(6deg)}}
.prod .pic{height:auto;aspect-ratio:480/312}
.zone .z{height:auto;aspect-ratio:480/312}
.pic img,.z img{width:100%;height:100%;object-fit:contain;filter:drop-shadow(0 12px 14px #000a)}
.item span.e img{width:100%;height:100%;object-fit:contain}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
<linearGradient id="mt" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f4f6ff"/><stop offset=".45" stop-color="#9aa0c8"/><stop offset=".6" stop-color="#e3e6fb"/><stop offset="1" stop-color="#5a6090"/></linearGradient>
<linearGradient id="dk" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#5a5fa0"/><stop offset=".5" stop-color="#262a5c"/><stop offset="1" stop-color="#12132e"/></linearGradient>
<linearGradient id="vi" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#b98aff"/><stop offset="1" stop-color="#5b21d1"/></linearGradient>
<linearGradient id="bl" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#6db0ff"/><stop offset="1" stop-color="#1d46c9"/></linearGradient>
<linearGradient id="bm" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#a98bff" stop-opacity=".5"/><stop offset="1" stop-color="#a98bff" stop-opacity="0"/></linearGradient>
<linearGradient id="bm2" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#5aa5ff" stop-opacity=".5"/><stop offset="1" stop-color="#5aa5ff" stop-opacity="0"/></linearGradient>
</defs></svg>
<div class="bgfx" aria-hidden="true"><i></i><i></i><i></i></div>
<header><div class="wrap">
<a href="#top" class="logo">MONSTER</a>
<nav><a class="hide" href="#plans">Plans</a><a class="hide" href="#shop">Shop</a><a class="hide" href="#contact">Contact</a>
<button class="btn ghost cartbtn" id="cartBtn" aria-label="Open cart">🛒<b id="cnt">0</b></button></nav>
</div></header>

<main id="top">
<div class="hero"><svg class="scene" viewBox="0 0 1200 600" preserveAspectRatio="xMaxYMax slice" aria-hidden="true"><polygon class="beam" points="640,0 710,0 600,600 200,600" fill="url(#bm)"/><polygon class="beam b2" points="980,0 1050,0 1200,600 780,600" fill="url(#bm2)"/><rect y="470" width="1200" height="130" fill="#0a0620" opacity=".85"/><path d="M0 482H1200M0 524H1200M0 574H1200" stroke="#8b3dff" opacity=".3"/><g fill="#1b1158"><rect x="800" y="140" width="16" height="340"/><rect x="1060" y="140" width="16" height="340"/><rect x="800" y="140" width="276" height="12"/><rect x="770" y="470" width="76" height="10"/><rect x="1030" y="470" width="76" height="10"/></g><rect x="680" y="300" width="500" height="9" fill="#aab0d8"/><rect x="700" y="226" width="26" height="158" rx="7" fill="url(#vi)"/><rect x="728" y="246" width="18" height="118" rx="5" fill="url(#dk)"/><rect x="1134" y="226" width="26" height="158" rx="7" fill="url(#vi)"/><rect x="1114" y="246" width="18" height="118" rx="5" fill="url(#dk)"/><rect x="704" y="232" width="4" height="146" fill="#fff" opacity=".25"/><rect x="1138" y="232" width="4" height="146" fill="#fff" opacity=".25"/></svg><div class="wrap">
<h1>MONSTER</h1>
<p>Heavy iron, loud music, coaches who actually watch your form. Train like the version of you that doesn’t skip leg day.</p>
<div class="row"><a class="btn" href="#plans">Join Monster</a><a class="btn ghost" href="#shop">Shop gear</a></div>
<div class="rep"><button class="btn" id="rep">Tap to lift 💪</button><div class="bar"><i id="fill"></i></div><span id="repTxt">0 reps — warm-up time</span></div>
</div></div>

<div class="stats"><div><b>24/7</b>Access on Beast and Monster</div><div><b>60+</b>Classes every week</div><div><b>40</b>Certified coaches</div><div><b>5,000</b>Square meters of floor</div></div>
<section id="zones"><div class="wrap"><h2>Inside Monster</h2><p class="sub">Three training zones, one membership.</p><div class="grid" id="zones"></div></div></section>
<section id="plans"><div class="wrap">
<h2>Pick your plan</h2>
<p class="sub">No sign-up fees. Cancel any time from the front desk or your account.</p>
<div class="toggle" role="group" aria-label="Billing period"><button id="bm" class="on">Monthly</button><button id="by">Yearly · 2 months free</button></div>
<div class="grid" id="plansGrid"></div>
</div></section>

<section id="shop" style="background:color-mix(in srgb,var(--bg2) 72%,transparent)"><div class="wrap">
<h2>Gear shop</h2>
<p class="sub">The same equipment we use on the floor, delivered to your door. Members get 10% off at checkout.</p>
<div class="filters" id="filters"></div>
<div class="grid" id="prods"></div>
</div></section>

<section id="contact"><div class="wrap">
<h2>Talk to us</h2>
<p class="sub">Book a free tour, ask about personal training, or tell us what we can do better.</p>
<div class="contact">
<div class="info">
<div><b>Visit</b>12 Iron Street, Downtown</div>
<div><b>Hours</b>Mon–Fri 5:00–23:00<br>Sat–Sun 7:00–21:00</div>
<div><b>Call</b>+00 000 000 0000</div>
<div><b>Email</b>hello@monstergym.example</div>
</div>
<form id="cform" novalidate>
<label>Name<input id="cn" autocomplete="name"><span class="err" id="cne"></span></label>
<label>Email<input id="ce" type="email" autocomplete="email"><span class="err" id="cee"></span></label>
<label>Topic<select id="ct"><option>Book a free tour</option><option>Personal training</option><option>Membership question</option><option>Other</option></select></label>
<label>Message<textarea id="cm" rows="4"></textarea><span class="err" id="cme"></span></label>
<button class="btn" type="submit">Send message</button>
<div id="cok"></div>
</form>
</div>
</div></section>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<footer>© 2026 Monster Gym. Lift heavy, stay kind.</footer>

<div class="ov" id="joinOv" role="dialog" aria-modal="true" aria-labelledby="jt"><div class="modal">
<button class="x" data-close aria-label="Close">×</button>
<div id="joinBody"></div>
</div></div>

<div class="ov drawer" id="cartOv" role="dialog" aria-modal="true" aria-labelledby="ct2"><div class="modal">
<button class="x" data-close aria-label="Close">×</button>
<h3 id="ct2">Your cart</h3>
<div id="cartBody" style="flex:1;overflow:auto"></div>
</div></div>

<script>
const $=s=>document.querySelector(s);
const money=n=>'$'+n.toFixed(2).replace(/\.00$/,'');
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
let yearly=false;
const PLANS=[
{n:'Rookie',m:29,f:['Gym floor access, 6am–4pm','Free orientation session','Locker room & showers']},
{n:'Beast',m:49,hot:1,f:['24/7 access, all locations','Unlimited group classes','Monthly body scan','1 guest pass a month']},
{n:'Monster',m:89,f:['Everything in Beast','4 personal training sessions','Nutrition plan','Recovery zone & sauna']}];
function renderPlans(){
$('#plansGrid').innerHTML=PLANS.map((p,i)=>{const pr=yearly?Math.round(p.m*10/12):p.m;
return `<div class="plan${p.hot?' hot':''}">${p.hot?'<span class="tag">Most popular</span>':''}<h3>${p.n}</h3>
<div class="price">$${pr}<small> / month${yearly?', billed yearly':''}</small></div>
<ul>${p.f.map(x=>`<li>${x}</li>`).join('')}</ul><button class="btn" data-join="${i}">Join ${p.n}</button></div>`}).join('')}
$('#bm').onclick=()=>{yearly=false;$('#bm').classList.add('on');$('#by').classList.remove('on');renderPlans()};
$('#by').onclick=()=>{yearly=true;$('#by').classList.add('on');$('#bm').classList.remove('on');renderPlans()};
renderPlans();

/* overlays */
let lastFocus=null;
function openOv(id){lastFocus=document.activeElement;$(id).classList.add('open');const f=$(id).querySelector('input,button.btn');f&&f.focus()}
function closeOvs(){document.querySelectorAll('.ov.open').forEach(o=>o.classList.remove('open'));lastFocus&&lastFocus.focus()}
document.querySelectorAll('.ov').forEach(o=>o.addEventListener('mousedown',e=>{if(e.target===o)closeOvs()}));
document.querySelectorAll('[data-close]').forEach(b=>b.onclick=closeOvs);
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeOvs()});

/* join flow */
document.addEventListener('click',e=>{const b=e.target.closest('[data-join]');if(b)openJoin(+b.dataset.join)});
function openJoin(i){
const p=PLANS[i],pr=yearly?Math.round(p.m*10/12):p.m;
$('#joinBody').innerHTML=`<h3 id="jt">Join ${p.n}</h3><p class="sub" style="margin-bottom:16px">$${pr} / month${yearly?', billed yearly ($'+p.m*10+')':''}. Pay at the front desk on your first visit.</p>
<form id="jf" novalidate>
<label>Full name<input id="jn" autocomplete="name"><span class="err" id="jne"></span></label>
<label>Email<input id="je" type="email" autocomplete="email"><span class="err" id="jee"></span></label>
<label>Start date<input id="jd" type="date"><span class="err" id="jde"></span></label>
<button class="btn" type="submit">Confirm membership</button></form>`;
const d=new Date();d.setDate(d.getDate()+1);$('#jd').value=d.toISOString().slice(0,10);$('#jd').min=new Date().toISOString().slice(0,10);
$('#jf').onsubmit=ev=>{ev.preventDefault();
const n=$('#jn').value.trim(),m=$('#je').value.trim(),dt=$('#jd').value;let ok=true;
$('#jne').textContent=n?'':(ok=false,'Enter your name.');
$('#jee').textContent=/^\S+@\S+\.\S+$/.test(m)?'':(ok=false,'Enter a valid email, like you@example.com.');
$('#jde').textContent=dt?'':(ok=false,'Choose a start date.');
if(!ok)return;
$('#joinBody').innerHTML=`<h3>You’re in, ${esc(n.split(' ')[0])}!</h3><div class="ok" style="margin:14px 0">Your ${p.n} membership starts ${esc(dt)}. We sent the details to ${esc(m)}.</div><button class="btn" data-close2>Done</button>`;
$('#joinBody [data-close2]').onclick=closeOvs}
openOv('#joinOv')}

/* shop */
const PRODS=[
{id:1,n:'Adjustable dumbbells',c:'Weights',p:249,e:'🏋️',d:'5–52 lb per hand, one-twist change.'},
{id:2,n:'Olympic barbell',c:'Weights',p:189,e:'🔩',d:'20 kg, knurled grip, 700 lb rated.'},
{id:3,n:'Kettlebell trio',c:'Weights',p:129,e:'🔔',d:'8, 12 and 16 kg cast iron set.'},
{id:4,n:'Resistance bands',c:'Accessories',p:39,e:'🎗️',d:'Five levels with door anchor.'},
{id:5,n:'Lifting straps',c:'Accessories',p:19,e:'🪢',d:'Cotton straps for heavy pulls.'},
{id:6,n:'Monster shaker',c:'Accessories',p:15,e:'🥤',d:'700 ml, leak-proof, purple.'},
{id:7,n:'Monster hoodie',c:'Apparel',p:59,e:'🧥',d:'Heavy fleece in violet and blue.'},
{id:8,n:'Training tee',c:'Apparel',p:29,e:'👕',d:'Sweat-wicking, relaxed fit.'}];
const SH='<ellipse cx="100" cy="118" rx="76" ry="6" fill="#000" opacity=".4"/>',HF='font-family="Big Shoulders Display,Impact,sans-serif"';
const ART={
1:`<rect x="58" y="58" width="84" height="12" rx="5" fill="url(#mt)"/><rect x="38" y="30" width="22" height="68" rx="7" fill="url(#dk)"/><rect x="24" y="42" width="14" height="44" rx="5" fill="url(#dk)"/><rect x="140" y="30" width="22" height="68" rx="7" fill="url(#dk)"/><rect x="162" y="42" width="14" height="44" rx="5" fill="url(#dk)"/><rect x="42" y="34" width="4" height="60" rx="2" fill="#fff" opacity=".25"/><rect x="144" y="34" width="4" height="60" rx="2" fill="#fff" opacity=".25"/>`,
2:`<rect x="6" y="62" width="188" height="7" rx="3" fill="url(#mt)"/><rect x="34" y="16" width="14" height="98" rx="6" fill="url(#vi)"/><rect x="50" y="28" width="10" height="74" rx="4" fill="url(#dk)"/><rect x="152" y="16" width="14" height="98" rx="6" fill="url(#vi)"/><rect x="140" y="28" width="10" height="74" rx="4" fill="url(#dk)"/><rect x="38" y="20" width="3" height="90" fill="#fff" opacity=".3"/><rect x="156" y="20" width="3" height="90" fill="#fff" opacity=".3"/>`,
3:`<path d="M72 62C64 14 136 14 128 62" fill="none" stroke="url(#dk)" stroke-width="13" stroke-linecap="round"/><circle cx="100" cy="82" r="38" fill="url(#dk)"/><ellipse cx="86" cy="66" rx="9" ry="16" fill="#fff" opacity=".2" transform="rotate(25 86 66)"/><text x="100" y="93" text-anchor="middle" ${HF} font-size="26" fill="#b98aff">16</text>`,
4:`<ellipse cx="100" cy="68" rx="70" ry="38" fill="none" stroke="url(#vi)" stroke-width="10"/><ellipse cx="100" cy="68" rx="56" ry="28" fill="none" stroke="url(#bl)" stroke-width="10"/><ellipse cx="100" cy="68" rx="42" ry="18" fill="none" stroke="#4fd1ff" stroke-width="10"/><rect x="24" y="56" width="10" height="24" rx="4" fill="url(#mt)"/><rect x="166" y="56" width="10" height="24" rx="4" fill="url(#mt)"/>`,
5:`<path d="M44 96C40 30 100 20 100 62S160 96 156 30" fill="none" stroke="url(#bl)" stroke-width="14" stroke-linecap="round"/><path d="M44 96C40 30 100 20 100 62S160 96 156 30" fill="none" stroke="#fff" stroke-width="1.5" stroke-dasharray="4 5" opacity=".55"/><ellipse cx="44" cy="102" rx="16" ry="10" fill="none" stroke="url(#mt)" stroke-width="5"/>`,
6:`<rect x="72" y="36" width="56" height="78" rx="12" fill="url(#vi)"/><rect x="68" y="20" width="64" height="18" rx="7" fill="url(#dk)"/><rect x="92" y="10" width="16" height="12" rx="4" fill="url(#dk)"/><rect x="78" y="42" width="6" height="66" rx="3" fill="#fff" opacity=".28"/><text x="104" y="84" text-anchor="middle" ${HF} font-size="30" fill="#fff">M</text>`,
7:`<path d="M70 22L48 34 14 78l20 10 14-14v42h104V74l14 14 20-10-34-44-22-12c-4 14-16 20-30 20S74 36 70 22z" fill="url(#vi)"/><path d="M70 22c4 14 16 20 30 20s26-6 30-20c-6-8-16-12-30-12S76 14 70 22z" fill="url(#dk)" opacity=".7"/><rect x="76" y="84" width="48" height="22" rx="6" fill="#000" opacity=".22"/><path d="M92 44v24M108 44v24" stroke="#fff" stroke-width="2" opacity=".6"/>`,
8:`<path d="M70 20L38 36 22 66l22 12 10-12v50h92V66l10 12 22-12-16-30-32-16c-4 12-16 18-30 18S74 32 70 20z" fill="url(#bl)"/><text x="100" y="88" text-anchor="middle" ${HF} font-size="34" fill="#fff" opacity=".9">M</text>`};
delete ART[5];delete ART[7];delete ART[8];
Object.assign(PRODS[4],{n:'Foam roller',c:'Recovery',p:29,d:'45 cm high-density grid roller.'});
Object.assign(PRODS[6],{n:'Flat–incline bench',c:'Weights',p:219,d:'Seven positions, 500 lb steel frame.'});
Object.assign(PRODS[7],{n:'Medicine ball',c:'Accessories',p:35,d:'8 kg textured rubber, no bounce.'});
const svgArt=id=>ART[id]?`<svg viewBox="0 0 200 130" role="img" aria-label="Product illustration">${SH}${ART[id]}</svg>`:'';
/* 3D studio renders */
const T=window.THREE;let R=null,ENV=null;
const mat=(c,m,r,x)=>new THREE.MeshStandardMaterial(Object.assign({color:c,metalness:m,roughness:r},x||{}));
function studio(){
R=new THREE.WebGLRenderer({antialias:true,alpha:true,preserveDrawingBuffer:true});
R.outputEncoding=THREE.sRGBEncoding;R.toneMapping=THREE.ACESFilmicToneMapping;R.toneMappingExposure=1.15;R.setClearColor(0x000000,0);
const pm=new THREE.PMREMGenerator(R),s=new THREE.Scene();s.background=new THREE.Color(0x120a3a);
[[0xc9a8ff,[-6,4,4]],[0x7ab4ff,[6,3,3]],[0xffffff,[0,8,-3]],[0xffffff,[0,-2,7]]].forEach(a=>{const m=new THREE.Mesh(new THREE.BoxGeometry(5,4,.2),new THREE.MeshBasicMaterial({color:new THREE.Color(a[0]).multiplyScalar(5)}));m.position.set(a[1][0],a[1][1],a[1][2]);m.lookAt(0,0,0);s.add(m)});
ENV=pm.fromScene(s,.03).texture}
function build(id){
const g=new THREE.Group(),C=()=>mat(0xd8dcf0,1,.16),K=()=>mat(0x14141f,.2,.55),V=()=>mat(0x7a35f5,.1,.45),B=()=>mat(0x2f6bff,.1,.45),Z=[0,0,Math.PI/2];
const add=(geo,m,p,r)=>{const o=new THREE.Mesh(geo,m);if(p)o.position.set(p[0],p[1],p[2]);if(r)o.rotation.set(r[0],r[1],r[2]);g.add(o);return o};
const cy=(r,l,s)=>new THREE.CylinderGeometry(r,r,l,s||48);
if(id==1){add(cy(.1,1.7),C(),0,Z);[-1,1].forEach(s=>{add(new THREE.CylinderGeometry(.55,.55,.5,6),K(),[s*1,0,0],Z);add(cy(.58,.06,6),V(),[s*.74,0,0],Z);add(cy(.2,.1),C(),[s*1.3,0,0],Z)})}
else if(id==2){add(cy(.055,6),C(),0,Z);[-1,1].forEach(s=>{add(cy(.95,.18,64),V(),[s*1.7,0,0],Z);add(cy(.3,.22),C(),[s*1.7,0,0],Z);add(cy(.8,.16,64),K(),[s*1.9,0,0],Z);add(cy(.7,.14,64),B(),[s*2.08,0,0],Z);add(cy(.1,.5),C(),[s*2.4,0,0],Z)})}
else if(id==3){const bm=mat(0x1a1a2a,.7,.38),b=add(new THREE.SphereGeometry(.85,64,48),bm);b.scale.set(1,.92,1);add(new THREE.TorusGeometry(.5,.1,24,64),bm,[0,1,0]);add(cy(.5,.12,64),bm,[0,-.78,0]);add(new THREE.CircleGeometry(.3,48),V(),[0,.05,.852])}
else if(id==4){[[.95,0x7a35f5],[.8,0x2f6bff],[.65,0x4fd1ff]].forEach((a,i)=>add(new THREE.TorusGeometry(a[0],.1,20,80),mat(a[1],.05,.5),[0,i*.2,0],[Math.PI/2,0,0]));add(cy(.12,.9,24),K(),[0,.2,1.05],[0,0,Math.PI/2])}
else if(id==5){add(cy(.6,2.2,64),mat(0x2f6bff,0,.85),0,Z);for(let i=-2;i<=2;i++)add(new THREE.TorusGeometry(.605,.03,8,64),mat(0x1b2a70,0,.9),[i*.4,0,0],[0,Math.PI/2,0])}
else if(id==6){add(cy(.58,1.7,64).clone(),new THREE.MeshPhysicalMaterial({color:0x6a2df0,roughness:.25,metalness:0,clearcoat:1,clearcoatRoughness:.1}),0);add(cy(.62,.22,64),K(),[0,.95,0]);add(cy(.6,.05,64),C(),[0,.82,0]);add(cy(.3,.18),K(),[0,1.12,0])}
else if(id==7){add(new THREE.BoxGeometry(2.6,.3,.95),mat(0x6a2df0,0,.55),[0,.9,0]);add(new THREE.BoxGeometry(2.2,.1,.2),K(),[0,.65,0]);[-1,1].forEach(s=>{add(new THREE.BoxGeometry(.16,.16,1.3),K(),[s,-.05,0]);add(new THREE.BoxGeometry(.14,.9,.14),K(),[s,.4,0])})}
else{add(new THREE.SphereGeometry(.8,64,48),B());[[0,0,0],[0,Math.PI/2,0],[Math.PI/2,0,0]].forEach(r=>add(new THREE.TorusGeometry(.8,.035,8,64),K(),null,r))}
return g}
function rig(sc){const k=new THREE.DirectionalLight(0xffffff,1.3);k.position.set(4,6,5);sc.add(k);const p=new THREE.PointLight(0x8b3dff,2,30);p.position.set(-5,2,4);sc.add(p);const q=new THREE.PointLight(0x2f7bff,2,30);q.position.set(5,-1,3);sc.add(q)}
const cache={};
function shot(id){
if(cache[id]!==undefined)return cache[id];
let url=null;
if(T){try{
if(!R)studio();
R.setPixelRatio(1);R.setSize(480,312,false);
const sc=new THREE.Scene();sc.environment=ENV;rig(sc);
const g=build(id);g.rotation.set(.28,-.6,0);sc.add(g);g.updateMatrixWorld(true);
const b=new THREE.Box3().setFromObject(g),c=b.getCenter(new THREE.Vector3()),sz=b.getSize(new THREE.Vector3());
g.position.sub(c);
const d=Math.max(sz.y*1.9,sz.x*1.15)+sz.z*.5,cam=new THREE.PerspectiveCamera(32,480/312,.1,100);
cam.position.set(0,d*.12,d);cam.lookAt(0,0,0);
R.render(sc,cam);url=R.domElement.toDataURL('image/png');
}catch(e){url=null}}
return cache[id]=url}
const art=id=>{const u=shot(id);return u?`<img src="${u}" alt="">`:svgArt(id)};
function heroInit(){
if(!T)return;
try{
if(!R)studio();
const hero=document.querySelector('.hero'),cv=R.domElement;
cv.style.cssText='position:absolute;inset:0;width:100%;height:100%;z-index:1;pointer-events:none';cv.setAttribute('aria-hidden','true');hero.appendChild(cv);
const sc=new THREE.Scene();sc.environment=ENV;rig(sc);
const g=build(2);sc.add(g);const cam=new THREE.PerspectiveCamera(30,2,.1,100);cam.position.set(0,1.2,11);cam.lookAt(0,0,0);
const fit=()=>{const W=hero.clientWidth,H=hero.clientHeight,a=W/H;R.setPixelRatio(Math.min(window.devicePixelRatio||1,2));R.setSize(W,H,false);cam.aspect=a;cam.updateProjectionMatrix();g.scale.setScalar(Math.min(1,a*.9));g.position.x=a>1.15?2.4:0};
let mx=0,my=0,vis=true,t=0;
addEventListener('pointermove',e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5},{passive:true});
new IntersectionObserver(e=>{vis=e[0].isIntersecting}).observe(hero);
const still=matchMedia('(prefers-reduced-motion: reduce)').matches;
const tick=()=>{if(vis){t+=.006;g.rotation.y=still?-.6:t;g.rotation.x=.3+my*.3;g.rotation.z=-.15+mx*.12;g.position.y=still?0:Math.sin(t*2)*.12;R.render(sc,cam)}if(!still)requestAnimationFrame(tick)};
fit();addEventListener('resize',()=>{fit();if(still)tick()});tick();
}catch(e){}}
$('#zones').innerHTML=[[1,'Free weights','Dumbbells up to 60 kg and 40 benches.'],[2,'Strength rack','Platforms, power racks and Olympic bars.'],[3,'Functional floor','Kettlebells, sleds and coached classes.']].map(z=>`<div class="zone"><div class="z">${art(z[0])}</div><div class="t"><h3>${z[1]}</h3><p>${z[2]}</p></div></div>`).join('');
let cat='All';const cart={};
const cats=['All',...new Set(PRODS.map(p=>p.c))];
function renderShop(){
$('#filters').innerHTML=cats.map(c=>`<button class="${c===cat?'on':''}" data-cat="${c}">${c}</button>`).join('');
$('#prods').innerHTML=PRODS.filter(p=>cat==='All'||p.c===cat).map(p=>`<div class="prod"><div class="pic">${art(p.id)}</div><div class="b"><h3>${p.n}</h3><p>${p.d}</p><div class="foot"><strong>${money(p.p)}</strong><button class="btn" data-add="${p.id}">Add to cart</button></div></div></div>`).join('')}
document.addEventListener('click',e=>{
const c=e.target.closest('[data-cat]');if(c){cat=c.dataset.cat;renderShop()}
const a=e.target.closest('[data-add]');if(a){const id=+a.dataset.add;cart[id]=(cart[id]||0)+1;upd();a.textContent='Added ✓';setTimeout(()=>a.textContent='Add to cart',900)}});
renderShop();

/* cart */
const count=()=>Object.values(cart).reduce((a,b)=>a+b,0);
const sub=()=>Object.entries(cart).reduce((s,[id,q])=>s+PRODS.find(p=>p.id==id).p*q,0);
function upd(){$('#cnt').textContent=count()}
$('#cartBtn').onclick=()=>{renderCart();openOv('#cartOv')};
function renderCart(){
const ids=Object.keys(cart);
if(!ids.length){$('#cartBody').innerHTML='<p class="sub">Your cart is empty. Add some iron from the shop.</p><button class="btn" data-close2>Browse the shop</button>';$('#cartBody [data-close2]').onclick=()=>{closeOvs();location.hash='shop'};return}
$('#cartBody').innerHTML=ids.map(id=>{const p=PRODS.find(x=>x.id==id);return `<div class="item"><span class="e">${art(p.id)}</span><div class="t">${p.n}<br><small>${money(p.p)}</small></div><div class="qty"><button data-q="${id}" data-d="-1" aria-label="Remove one">−</button>${cart[id]}<button data-q="${id}" data-d="1" aria-label="Add one">+</button></div></div>`}).join('')+
`<div class="total"><span>Total</span><span>${money(sub())}</span></div>
<form id="chk" novalidate><label>Name<input id="kn" autocomplete="name"></label><label>Delivery address<textarea id="ka" rows="2" autocomplete="street-address"></textarea></label><span class="err" id="ke"></span><button class="btn" type="submit">Place order</button></form>`;
$('#chk').onsubmit=ev=>{ev.preventDefault();const n=$('#kn').value.trim(),a=$('#ka').value.trim();
if(!n||!a){$('#ke').textContent='Enter your name and delivery address.';return}
const t=sub();Object.keys(cart).forEach(k=>delete cart[k]);upd();
$('#cartBody').innerHTML=`<div class="ok" style="margin-top:14px"><b>Order placed, ${esc(n.split(' ')[0])}!</b><br>${money(t)} · delivering to ${esc(a)}. Pay on delivery.</div>`}}
document.addEventListener('click',e=>{const q=e.target.closest('[data-q]');if(!q)return;
const id=q.dataset.q;cart[id]+=+q.dataset.d;if(cart[id]<=0)delete cart[id];upd();renderCart()});

/* contact */
$('#cform').onsubmit=ev=>{ev.preventDefault();let ok=true;
const n=$('#cn').value.trim(),m=$('#ce').value.trim(),msg=$('#cm').value.trim();
$('#cne').textContent=n?'':(ok=false,'Enter your name.');
$('#cee').textContent=/^\S+@\S+\.\S+$/.test(m)?'':(ok=false,'Enter a valid email, like you@example.com.');
$('#cme').textContent=msg?'':(ok=false,'Write a short message.');
if(!ok)return;
$('#cok').innerHTML=`<div class="ok">Message sent. We’ll reply to ${esc(m)} within one working day.</div>`;ev.target.reset()};

/* rep counter */
let reps=0;
$('#rep').onclick=()=>{reps++;$('#fill').style.width=Math.min(100,reps*4)+'%';
$('#repTxt').textContent=reps+(reps===1?' rep':' reps')+' — '+(reps<10?'warm-up time':reps<20?'now we’re talking':reps<25?'almost there':'you’re a Monster')};heroInit();
</script>
</body>
</html>
