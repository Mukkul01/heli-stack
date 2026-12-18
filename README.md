<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Heli Stack – Pixel Helicopter Stacking Game</title>
<meta name="claude:search" content="Heli Stack is a retro pixel-art arcade game. A helicopter flies left and right by itself carrying random cargo on a swinging rope. Tap at the right moment to drop it and build a balanced tower. It has a looping pixel landscape, wind and physics, a start menu and a top 10 score board.">
<meta name="description" content="Pixel-art helicopter stacking game with physics, wind and a high score board.">
<meta name="theme-color" content="#2b6fd0">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
:root{--bg:#10152a;--gold:#ffd45e;color-scheme:dark}
*{box-sizing:border-box}
html,body{margin:0;height:100%;background:var(--bg);overflow:hidden;touch-action:none;-webkit-user-select:none;user-select:none;font-family:"Press Start 2P",ui-monospace,Menlo,Consolas,monospace}
canvas{display:block;width:100%;height:100%}
#ui{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;padding:max(12px,env(safe-area-inset-top)) 12px max(12px,env(safe-area-inset-bottom));pointer-events:none}
#ui.hide{display:none}
.panel{pointer-events:auto;touch-action:pan-y;width:min(94vw,440px);max-height:100%;overflow:auto;background:rgba(14,18,44,.92);border:4px solid var(--gold);box-shadow:0 0 0 4px #000,8px 8px 0 4px rgba(0,0,0,.4);padding:clamp(12px,3vw,20px);text-align:center;color:#fff;font-size:clamp(9px,2.6vw,12px);line-height:1.7}
h1{margin:4px 0 6px;font-size:clamp(20px,7vw,34px);line-height:1.2;color:var(--gold);text-shadow:3px 3px 0 #c0392b;font-weight:400}
h2{font-size:clamp(10px,3vw,13px);color:#7ff0a0;margin:16px 0 8px;font-weight:400}
.sub{color:#9fd0ff;margin:0 0 14px}
input{font:inherit;width:100%;padding:11px;background:#0a0d22;color:#fff;border:3px solid #5a6bd0;text-align:center;margin-bottom:12px;outline:none;border-radius:0;-webkit-user-select:text;user-select:text}
input:focus{border-color:var(--gold)}
.btn{font:inherit;font-size:clamp(12px,3.6vw,16px);color:#fff;background:#e8453c;border:0;padding:14px 26px;cursor:pointer;box-shadow:inset -4px -4px #a3281f,inset 4px 4px #ff7a6e,0 0 0 3px #000}
.btn:active{transform:translateY(2px)}
.how{color:#c8d3ff;margin:14px 0 0}
ol{list-style:none;margin:0;padding:0;text-align:left}
li{display:grid;grid-template-columns:2.8em 1fr auto;gap:6px;padding:6px;border-bottom:2px dashed rgba(255,255,255,.12)}
li span:nth-child(2){overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
li:nth-child(1){color:var(--gold)}li:nth-child(2){color:#d6dde8}li:nth-child(3){color:#e0a064}
li.me{background:rgba(127,240,160,.2)}
li.e{display:block;text-align:center;color:#8a93b8;border:0}
.note{color:#ff9a8a;min-height:1.7em;margin:6px 0 0}
#snd{position:fixed;top:max(8px,env(safe-area-inset-top));right:8px;z-index:5;font:inherit;font-size:14px;width:40px;height:40px;background:rgba(14,18,44,.85);color:#fff;border:3px solid var(--gold);cursor:pointer}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="ui"><div class="panel">
<h1 id="ttl">HELI STACK</h1>
<p class="sub" id="sub">Stack the cargo. Keep it balanced!</p>
<input id="nm" maxlength="12" placeholder="YOUR NAME" autocomplete="off" spellcheck="false" aria-label="Your name">
<button class="btn" id="go">PLAY</button>
<p class="how">TAP · CLICK · SPACE<br>to drop the cargo</p>
<h2 id="lbt">TOP SCORES</h2>
<ol id="lb"></ol>
<p class="note" id="note"></p>
</div></div>
<button id="snd" aria-label="Toggle sound">♪</button>
<script>
const $=id=>document.getElementById(id);
const cv=$('c'),ctx=cv.getContext('2d');
let W,H,S,GY,PX,skyG=null,DPR=1;
function resize(){PX=Math.max(2,Math.round(Math.min(innerWidth,innerHeight)/240));DPR=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=Math.round(W*DPR);cv.height=Math.round(H*DPR);ctx.setTransform(DPR,0,0,DPR,0,0);S=Math.min(W/480,H/700);GY=Math.round(H*.86);skyG=null}
addEventListener('resize',resize);resize();
try{document.fonts&&document.fonts.load('12px "Press Start 2P"')}catch(e){}
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));

/* ---------- Pixel-art background (drawn by code, tiles loop seamlessly) ---------- */
const TW=256,T=2*Math.PI/TW;let seed=11;const rnd=()=>((seed=(seed*16807)%2147483647)/2147483647);
const mk=(h,fn)=>{const c=document.createElement('canvas');c.width=TW;c.height=h;fn(c.getContext('2d'),h);return c};
const rect=(g,x,y,w,h,c)=>{g.fillStyle=c;g.fillRect(Math.round(x),Math.round(y),w,h)};
function disc(g,cx,cy,r,c){g.fillStyle=c;for(let y=-r;y<=r;y++){const w=Math.floor(Math.sqrt(r*r-y*y));g.fillRect(cx-w,cy+y,w*2+1,1)}}
const wrap=(x,fn)=>{fn(x);fn(x-TW);fn(x+TW)};
const FAR='#6f82bd',MID='#3f8a80',NEAR='#2f8040';
const fh=x=>50+22*Math.sin(T*2*x+1)+12*Math.sin(T*5*x+2)+4*Math.sin(T*11*x);
const far=mk(110,(g,h)=>{for(let x=0;x<TW;x++){const v=Math.round(fh(x)),top=h-v,sl=fh(x+1)-fh(x);
  rect(g,x,top,1,v,sl<0?'#7d92cc':FAR);if(v>66){rect(g,x,top,1,4,'#f2f6ff');rect(g,x,top+4,1,1,(x%2)?'#f2f6ff':'#c9d6f5')}
  if((x%7)<2)rect(g,x,top+12,1,3,'#8aa0d8')}});
const mh=x=>34+12*Math.sin(T*3*x+.5)+6*Math.sin(T*7*x+1);
const mid=mk(80,(g,h)=>{for(let x=0;x<TW;x++){const v=Math.round(mh(x));rect(g,x,h-v,1,v,(mh(x+1)>mh(x))?MID:'#4b988d')}
  for(let i=0;i<20;i++){const x=i*13+Math.floor(rnd()*8),y=h-Math.round(mh(x))+2;
   wrap(x,xx=>{for(let r=0;r<11;r++){const w=Math.floor(r/2)+1;rect(g,xx-w,y-13+r,w*2+1,1,r%3?'#25604f':'#2f7562')}rect(g,xx,y,1,2,'#3a2a1e')})}});
const nh=x=>22+8*Math.sin(T*4*x+2)+4*Math.sin(T*9*x);
const near=mk(60,(g,h)=>{for(let x=0;x<TW;x++){const v=Math.round(nh(x));rect(g,x,h-v,1,v,(nh(x+1)>nh(x))?NEAR:'#3a9a4c')}
  for(let i=0;i<13;i++){const x=i*20+Math.floor(rnd()*12),y=h-Math.round(nh(x))+2;
   wrap(x,xx=>{rect(g,xx,y-9,2,10,'#5a3a22');disc(g,xx,y-14,7,'#25703a');disc(g,xx-2,y-16,4,'#34903f');rect(g,xx+2,y-12,1,1,'#ff6b6b')})}
  for(let i=0;i<14;i++){const x=Math.floor(rnd()*TW),y=h-Math.round(nh(x))+3;wrap(x,xx=>disc(g,xx,y,3,'#2a7a38'))}
  for(let i=0;i<30;i++){const x=Math.floor(rnd()*TW),y=h-Math.round(nh(x))+4+Math.floor(rnd()*6);rect(g,x,y,1,1,rnd()<.5?'#ffd45e':'#ff8fa3')}});
const clouds=mk(70,(g,h)=>{for(const x of[24,118,196]){wrap(x,xx=>{const y=20+(x%3)*10;
  disc(g,xx,y,6,'#fff');disc(g,xx+9,y-4,8,'#fff');disc(g,xx+19,y,6,'#fff');rect(g,xx-5,y,30,6,'#fff');rect(g,xx-5,y+5,30,2,'#cfe0f5')})}});
const ground=mk(28,(g,h)=>{rect(g,0,0,TW,28,'#7a5232');rect(g,0,0,TW,3,'#6fd36f');rect(g,0,3,TW,3,'#4fb05a');rect(g,0,6,TW,3,'#3a8f48');
  for(let x=0;x<TW;x++){if(rnd()<.35)rect(g,x,0,1,1+Math.floor(rnd()*2),'#9bf08a');}
  for(let i=0;i<120;i++)rect(g,Math.floor(rnd()*TW),10+Math.floor(rnd()*18),2,1,rnd()<.5?'#5e3d22':'#8e6340')});
const sunImg=(()=>{const c=document.createElement('canvas');c.width=c.height=40;const g=c.getContext('2d');disc(g,20,20,18,'rgba(255,240,160,.22)');disc(g,20,20,13,'rgba(255,240,160,.35)');disc(g,20,20,9,'#fff3b0');disc(g,20,20,6,'#fffbe0');return c})();
const sc={c:0,f:0,m:0,n:0};
const birds=Array.from({length:4},(_,i)=>({x:Math.random()*600,y:.2+i*.06,v:.25+Math.random()*.2,p:Math.random()*9}));
let wind=0,time=0,cam=0;
/* pixel-art tiles are drawn at whole-pixel scale (PX) with no smoothing, positioned in screen pixels => crisp pixels, smooth motion */
function layer(img,base,scroll,fill){
  const sw=TW*PX,h=img.height*PX,y=Math.round(base-h);
  if(fill){ctx.fillStyle=fill;ctx.fillRect(0,Math.round(base),W,H)}
  let x=Math.round(-((((scroll*PX)%sw)+sw)%sw));
  for(;x<W;x+=sw)ctx.drawImage(img,x,y,sw,h);
}
function drawBG(){
  ctx.imageSmoothingEnabled=false;
  if(!skyG){skyG=ctx.createLinearGradient(0,0,0,GY);['#2b6fd0','#4f98e6','#84c0f4','#bfe2fb','#f3f9e8'].forEach((c,i,a)=>skyG.addColorStop(i/(a.length-1),c))}
  ctx.fillStyle=skyG;ctx.fillRect(0,0,W,GY+2);
  ctx.drawImage(sunImg,Math.round(W*.76-20*PX),Math.round(GY*.3-20*PX),40*PX,40*PX);
  sc.c+=(.12+wind*.05)*DT;sc.f+=.05*DT;sc.m+=.16*DT;sc.n+=.38*DT;const cs=cam*S;
  layer(clouds,GY*.5+cs*.04,sc.c);
  layer(far,GY-4*PX+cs*.08,sc.f,FAR);layer(mid,GY-2*PX+cs*.18,sc.m,MID);
  for(const b of birds){b.x+=b.v*PX*.3*DT;if(b.x>W+6*PX)b.x=-6*PX;
    const f=((time*.12+b.p)|0)%2,x=Math.round(b.x),y=Math.round(H*b.y+Math.sin(time*.03+b.p)*3*PX);
    ctx.fillStyle='#1a1a2e';ctx.fillRect(x,y+f*PX,2*PX,PX);ctx.fillRect(x+2*PX,y+(1-f)*PX,PX,PX);ctx.fillRect(x+3*PX,y+f*PX,2*PX,PX)}
  layer(near,GY+2*PX+cs*.3,sc.n,NEAR);
  const gy=Math.round(GY+cam*S);
  if(gy<H){ctx.fillStyle='#6a4627';ctx.fillRect(0,gy+28*PX,W,H);const sw=TW*PX;for(let x=0;x<W;x+=sw)ctx.drawImage(ground,x,gy,sw,28*PX)}
}

/* ---------- Audio ---------- */
let AC,muted=false;
function tone(f,d=.12,type='sine',v=.12){if(muted)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();if(AC.state==='suspended')AC.resume();const o=AC.createOscillator(),g=AC.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(v,AC.currentTime);g.gain.exponentialRampToValueAtTime(.001,AC.currentTime+d);o.connect(g);g.connect(AC.destination);o.start();o.stop(AC.currentTime+d)}catch(e){}}
$('snd').onclick=e=>{muted=!muted;e.target.textContent=muted?'×':'♪'};

/* ---------- Leaderboard (world board if db is available, else this device) ---------- */
const LB={rows:[],world:false,note:''};let db=null,me=null;
const loc=()=>{try{return JSON.parse(localStorage.getItem('heli-lb'))||[]}catch(e){return[]}};
const getName=()=>{const n=($('nm').value||'').trim().slice(0,12)||'PLAYER';try{localStorage.setItem('heli-name',n)}catch(e){}return n};
try{$('nm').value=localStorage.getItem('heli-name')||''}catch(e){}
function renderLB(){
  const rows=LB.world?LB.rows:loc();$('lbt').textContent=LB.world?'WORLD TOP 10':'TOP SCORES · THIS DEVICE';
  const ol=$('lb');ol.textContent='';
  if(!rows.length){const li=document.createElement('li');li.className='e';li.textContent='No scores yet. Be the first!';ol.appendChild(li)}
  rows.slice(0,10).forEach((r,i)=>{const li=document.createElement('li');if(r.me)li.className='me';
    const a=document.createElement('span'),b=document.createElement('span'),c=document.createElement('span');
    a.textContent=(i+1)+'.';b.textContent=r.name;c.textContent=r.best;li.append(a,b,c);ol.appendChild(li)});
  $('note').textContent=LB.note;
}
/* ===== WORLD LEADERBOARD (Supabase) — fill these two values, see supabase-setup.sql ===== */
const SB={url:'',key:''};   // e.g. url:'https://xxxx.supabase.co', key:'<anon public key>'
const sbH=()=>({apikey:SB.key,Authorization:'Bearer '+SB.key,'Content-Type':'application/json'});
function sbPid(){let p;try{p=localStorage.getItem('heli-pid');if(!p){p=(crypto.randomUUID?crypto.randomUUID():String(Math.random()).slice(2)+Date.now());localStorage.setItem('heli-pid',p)}}catch(e){p='anon'}return p}
async function sbLoad(){try{const r=await fetch(SB.url+'/rest/v1/scores?select=pid,name,best&order=best.desc&limit=10',{headers:sbH()});if(!r.ok)throw 0;const pid=sbPid();
  LB.rows=(await r.json()).map(x=>({name:x.name,best:x.best,me:x.pid===pid}));LB.world=true;LB.note=''}catch(e){LB.note='World scores unavailable'}renderLB()}
if(SB.url){sbLoad();setInterval(sbLoad,15000)}
(async()=>{try{
  if(SB.url||!window.claude||!claude.use)return;
  const[d,u]=await Promise.all([claude.use('db'),claude.use('user')]);if(!d||!u)return;
  db=d;me=await u.id();
  const t=setTimeout(()=>{LB.note='Connecting to world scores…';renderLB()},10000);
  db.collection('scores').orderBy('best','desc').limit(10).onSnapshot(s=>{clearTimeout(t);
    LB.rows=s.docs.map(x=>({...x.data(),me:x.id===me}));LB.world=true;LB.note='';renderLB()},
   ()=>{clearTimeout(t);LB.note='World scores unavailable';renderLB()});
}catch(e){}})();
async function submit(sc){
  if(!sc)return;const name=getName(),l=loc(),ex=l.find(r=>r.name===name);
  if(ex){if(sc>ex.best)ex.best=sc}else l.push({name,best:sc});
  l.sort((a,b)=>b.best-a.best);try{localStorage.setItem('heli-lb',JSON.stringify(l.slice(0,10)))}catch(e){}
  if(SB.url&&sc>=best){try{await fetch(SB.url+'/rest/v1/scores?on_conflict=pid',{method:'POST',headers:{...sbH(),Prefer:'resolution=merge-duplicates,return=minimal'},body:JSON.stringify({pid:sbPid(),name,best:sc})});await sbLoad()}catch(e){LB.note='Could not post score'}}
  if(db&&me){try{const ref=db.doc('scores/'+me),s=await ref.get();
    if(!s.exists||sc>((s.data()||{}).best||0))await ref.set({name,best:sc,ts:Date.now()})}
   catch(e){LB.note='Could not post to the world board (needs access)'}}
  renderLB();
}
renderLB();

/* ---------- Game ---------- */
const TYPES=[
{n:'crate',w:80,h:62,c:['#b5803f','#8a5a22']},{n:'barrel',w:58,h:74,c:['#3b7dd8','#24509a']},
{n:'fridge',w:56,h:104,c:['#e8eef2','#aab6bf']},{n:'tv',w:92,h:58,c:['#2b2f3a','#14161d']},
{n:'tire',w:84,h:36,c:['#262626','#0e0e0e']},{n:'safe',w:70,h:70,c:['#707b87','#474f58']},
{n:'sofa',w:110,h:50,c:['#c44a5a','#8f2f3d']}];
let state='menu',tower=[],pay=null,fall=[],debris=[],parts=[],pops=[],hx=0,hvx=0,hy=300,tx=0,ph=0,th=0,tw=0,lives=3,score=0,best=0,shake=0,impact=0,margin=1,respawn=0,rot=0,shown=0,topple=null,leanA=0,leanT=0,paused=false,DT=1;
const L=120;
try{best=+localStorage.getItem('heli-best')||0}catch(e){}
const topY=()=>tower.reduce((s,b)=>s+b.h,0);
const yOf=i=>{let s=0;for(let j=0;j<i;j++)s+=tower[j].h;return s};
function reset(){tower=[{t:{n:'base',c:['#9aa1a8','#6b727a']},x:0,w:280,h:26}];fall=[];debris=[];parts=[];pops=[];pay=null;th=0;tw=0;lives=3;score=0;shown=0;cam=0;margin=1;impact=0;respawn=20;topple=null;leanA=0;leanT=0;paused=false;state='play'}
function newPay(){const t=TYPES[Math.random()*TYPES.length|0];pay={t,w:t.w,h:t.h,s:0};th=0;tw=0}
function payPos(){const hk=hy-26,ex=hx+L*Math.sin(th),ey=hk-L*Math.cos(th);return{hk,ex,ey,cx:ex+Math.sin(th)*pay.h/2,cy:ey-Math.cos(th)*pay.h/2}}
function release(){
  if(state!=='play'||topple||!pay||pay.s<.95)return;
  const p=payPos();
  fall.push({t:pay.t,w:pay.w,h:pay.h,x:p.cx,y:p.cy,vx:hvx+tw*L*Math.cos(th),vy:tw*L*Math.sin(th),ang:-th,av:-tw});
  pay=null;respawn=45;tone(300,.08,'triangle',.08);
}
function lose(f){lives--;shake=8;tone(120,.3,'sawtooth',.14);debris.push(f);pops.push({t:1,txt:'MISS!'});if(lives<=0)end()}
function end(){
  state='over';if(score>best){best=score;try{localStorage.setItem('heli-best',best)}catch(e){}}
  submit(score);setTimeout(()=>{if(state==='over')showUI(true)},1000);
}
function stability(){
  margin=1;let ls=1;
  for(let i=0;i<tower.length-1;i++){
    let m=0,mx=0;
    for(let j=i+1;j<tower.length;j++){const b=tower[j],mm=b.w*b.h;m+=mm;mx+=mm*b.x}
    const hs=tower[i].w/2,mg=(hs-Math.abs(mx/m-tower[i].x))/hs;
    if(mg<0)return i;
    if(mg<margin){margin=mg;ls=Math.sign(mx/m-tower[i].x)||1}
  }
  leanT=ls*clamp((.45-margin)*.09,0,.035);   /* tower leans slowly towards its heavy side */
  return -1;
}
/* An unstable tower does not vanish: everything above the failing level tips like an inverted pendulum
   around the edge of that level, then breaks into rigid blocks that keep the rotation (momentum). */
function collapse(i){
  let m=0,mx=0;for(let j=i+1;j<tower.length;j++){const b=tower[j],mm=b.w*b.h;m+=mm;mx+=mm*b.x}
  const dir=(mx/m>=tower[i].x)?1:-1;
  topple={i,dir,th:0,w:0,px:tower[i].x+dir*tower[i].w/2,py:yOf(i)+tower[i].h};
  tone(140,.5,'sawtooth',.1);pops.push({t:1.4,txt:'TIPPING!'});
}
function finishTopple(){
  const t=topple,c=Math.cos(t.th),sn=Math.sin(t.th);
  for(let j=t.i+1;j<tower.length;j++){const b=tower[j],rx=b.x-t.px,ry=yOf(j)+b.h/2-t.py;
    const x=rx*c+ry*sn,y=-rx*sn+ry*c;
    debris.push({t:b.t,w:b.w,h:b.h,x:t.px+x,y:t.py+y,vx:t.w*y,vy:-t.w*x,ang:t.th,av:t.w})}
  tower.length=t.i+1;topple=null;shake=10;tone(90,.6,'sawtooth',.2);pops.push({t:1.4,txt:'COLLAPSED!'});end();
}
function phys(f,dt){f.vy-=.45*dt;f.x+=f.vx*dt;f.y+=f.vy*dt;f.ang+=f.av*dt;f.age=(f.age||0)+dt;
  if(f.y-f.h/2<0){f.y=f.h/2;f.vy*=-.25;f.vx*=.7;f.av*=.6}}

function step(dt){
  time+=dt;rot+=dt*.9;
  const tp=topY();
  if(topple){const t=topple;t.w+=t.dir*.0015*Math.sin(Math.abs(t.th)+.06)*dt;t.th+=t.w*dt;if(Math.abs(t.th)>.8)finishTopple()}
  wind=Math.sin(time*.0017)*Math.sin(time*.0005+2)*Math.min(.5+score*.05,2.2);
  ph+=dt*.017;tx=Math.sin(ph)*195;            /* constant-speed autopilot: no jumps */
  const ax=(tx-hx)*.012-hvx*.075+wind*.004;
  hvx+=ax*dt;hx+=hvx*dt;if(Math.abs(hx)>210){hx=Math.sign(hx)*210;hvx=0}
  hy+=(tp+300-hy)*.035*dt;
  cam+=(Math.max(0,tp-210)-cam)*.05*dt;
  if(pay){
    const acc=ax-wind*.05,al=-(.5/L)*Math.sin(th)-.012*tw-(acc/L)*Math.cos(th);
    tw+=al*dt;th=clamp(th+tw*dt,-1.3,1.3);pay.s=Math.min(1,pay.s+.05*dt);
  }else if(state==='play'&&!topple&&(respawn-=dt)<=0)newPay();
  const tb=tower[tower.length-1];
  for(const f of fall){
    const prev=f.y-f.h/2;phys(f,dt);const bot=f.y-f.h/2;
    if(f.vy<0&&prev>=tp-1&&bot<=tp&&!f.done&&state==='play'&&!topple){
      const ov=Math.min(f.x+f.w/2,tb.x+tb.w/2)-Math.max(f.x-f.w/2,tb.x-tb.w/2);
      f.done=true;
      if(ov>0&&Math.abs(f.x-tb.x)<=tb.w/2){
        const perfect=Math.abs(f.x-tb.x)<5;
        tower.push({t:f.t,w:f.w,h:f.h,x:perfect?tb.x:f.x});
        score+=perfect?3:1;impact=clamp(-f.vy*.6,2,9);shake=impact*.6;tone(perfect?660:260,.15,'triangle',.14);
        if(perfect)pops.push({t:1,txt:'PERFECT +3'});
        for(let k=0;k<14;k++)parts.push({x:f.x+(Math.random()-.5)*f.w,y:tp,vx:(Math.random()-.5)*4,vy:Math.random()*3,life:1});
        const c=stability();if(c>=0)collapse(c);
      }else{
        if(ov>0){f.av=(f.x>tb.x?1:-1)*.07;f.vx=(f.x>tb.x?1:-1)*1.6}
        lose(f);
      }
    }
  }
  fall=fall.filter(f=>!f.done);
  debris.forEach(f=>phys(f,dt));debris=debris.filter(f=>f.age<260);
  parts.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy-=.15*dt;p.life-=.03*dt});parts=parts.filter(p=>p.life>0);
  pops.forEach(p=>p.t-=.012*dt);pops=pops.filter(p=>p.t>0);
  shake*=Math.pow(.9,dt);impact*=Math.pow(.985,dt);
  if(shown<score&&time%3<1)shown++;
}

const sx=x=>W/2+x*S,sy=y=>GY-(y-cam)*S;
function rr(x,y,w,h,r){ctx.beginPath();ctx.roundRect?ctx.roundRect(x,y,w,h,r):ctx.rect(x,y,w,h)}
function drawObj(t,w,h){
  const[c0,c1]=t.c;ctx.fillStyle=c0;ctx.strokeStyle=c1;ctx.lineWidth=3;const x=-w/2,y=-h/2;
  switch(t.n){
    case'barrel':rr(x,y,w,h,16);ctx.fill();ctx.stroke();ctx.fillStyle=c1;ctx.fillRect(x,y+h*.2,w,5);ctx.fillRect(x,y+h*.7,w,5);break;
    case'fridge':rr(x,y,w,h,6);ctx.fill();ctx.stroke();ctx.beginPath();ctx.moveTo(x,y+h*.35);ctx.lineTo(x+w,y+h*.35);ctx.stroke();ctx.fillStyle=c1;ctx.fillRect(x+w-12,y+10,4,18);ctx.fillRect(x+w-12,y+h*.35+10,4,30);break;
    case'tv':rr(x,y,w,h,5);ctx.fill();ctx.fillStyle='#4d8fd6';ctx.fillRect(x+6,y+6,w-12,h-14);ctx.fillStyle='rgba(255,255,255,.25)';ctx.fillRect(x+6,y+6,(w-12)*.4,h-14);break;
    case'tire':rr(x,y,w,h,16);ctx.fill();ctx.stroke();ctx.strokeStyle='#555';ctx.lineWidth=2;for(let i=-3;i<=3;i++){ctx.beginPath();ctx.moveTo(i*11,y+4);ctx.lineTo(i*11,y+h-4);ctx.stroke()}break;
    case'safe':rr(x,y,w,h,5);ctx.fill();ctx.stroke();ctx.beginPath();ctx.arc(0,0,16,0,7);ctx.fillStyle=c1;ctx.fill();ctx.fillStyle='#d8dde2';ctx.fillRect(-2,-14,4,14);break;
    case'sofa':rr(x,y,w,h*.55,8);ctx.fill();rr(x,y+h*.35,w,h*.65,8);ctx.fill();ctx.fillStyle=c1;ctx.fillRect(x+w*.5-1,y+h*.4,2,h*.4);rr(x-4,y+h*.3,16,h*.7,6);ctx.fill();rr(x+w-12,y+h*.3,16,h*.7,6);ctx.fill();break;
    case'base':ctx.fillRect(x,y,w,h);ctx.fillStyle=c1;for(let i=0;i<w;i+=28)ctx.fillRect(x+i,y+h-6,14,6);break;
    default:ctx.fillRect(x,y,w,h);ctx.strokeRect(x+2,y+2,w-4,h-4);ctx.beginPath();ctx.moveTo(x,y);ctx.lineTo(x+w,y+h);ctx.moveTo(x+w,y);ctx.lineTo(x,y+h);ctx.stroke();
  }
  ctx.fillStyle='rgba(255,255,255,.18)';ctx.fillRect(x+3,y+3,w-6,3);
}
function drawAt(t,w,h,x,y,ang,sc=1){ctx.save();ctx.translate(sx(x),sy(y));ctx.scale(S*sc,S*sc);ctx.rotate(ang);drawObj(t,w,h);ctx.restore()}
function drawHeli(){
  const tilt=clamp(hvx*.035,-.3,.3);
  ctx.save();ctx.translate(sx(hx),sy(hy));ctx.scale(S,S);ctx.rotate(tilt);
  ctx.fillStyle='#cf3a32';ctx.fillRect(-74,-6,48,8);ctx.beginPath();ctx.moveTo(-74,-6);ctx.lineTo(-86,-24);ctx.lineTo(-76,-24);ctx.lineTo(-66,-6);ctx.fill();
  ctx.fillStyle='#ee4a40';ctx.beginPath();ctx.ellipse(0,0,36,21,0,0,7);ctx.fill();
  ctx.fillStyle='rgba(170,222,255,.95)';ctx.beginPath();ctx.ellipse(15,-4,15,11,0,0,7);ctx.fill();
  ctx.fillStyle='#333';ctx.fillRect(-3,-28,6,9);
  ctx.fillStyle='rgba(50,50,60,.3)';ctx.beginPath();ctx.ellipse(0,-28,84,3,0,0,7);ctx.fill();
  ctx.strokeStyle='#222';ctx.lineWidth=5;ctx.beginPath();const bw=84*Math.cos(rot*2.1);ctx.moveTo(-bw,-28);ctx.lineTo(bw,-28);ctx.stroke();
  ctx.beginPath();ctx.ellipse(-82,-14,3,9*Math.abs(Math.sin(rot*3)),0,0,7);ctx.fillStyle='rgba(40,40,40,.7)';ctx.fill();
  ctx.strokeStyle='#333';ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(-30,26);ctx.lineTo(32,26);ctx.moveTo(-16,16);ctx.lineTo(-20,26);ctx.moveTo(16,16);ctx.lineTo(20,26);ctx.stroke();
  ctx.restore();
}
function txt(s,x,y,sz,col='#fff',al='center'){
  ctx.font=`${Math.max(9,Math.round(sz*S))}px "Press Start 2P",monospace`;ctx.textAlign=al;
  ctx.fillStyle='#10152a';ctx.fillText(s,x+2,y+2);ctx.fillStyle=col;ctx.fillText(s,x,y)}
const HEART=['0110110','1111111','1111111','0111110','0011100','0001000'];
function drawHUD(){
  if(state==='menu')return;
  txt(String(shown),W/2,H*.11,44,'#fff');
  txt('BEST '+best+'  '+Math.round((topY()-26)/20)+'M',W/2,H*.11+Math.max(10,16*S),14,'#ffe9a8');
  ctx.fillStyle='#ff4d6d';
  const k=Math.max(2,Math.round(3*S));for(let i=0;i<Math.max(lives,0);i++)HEART.forEach((r,y)=>[...r].forEach((c,x)=>{if(c==='1')ctx.fillRect(10+i*8*k+x*k,10+y*k,k,k)}));
  const w=Math.round(Math.abs(wind)*2)+1;txt('WIND '+(wind<0?'<'.repeat(w):'>'.repeat(w)),W-10,72,10,'#cfe8ff','right');
  const top=(LB.world?LB.rows:loc())[0];if(top)txt('#1 '+top.name+' '+top.best,10,10+6*k+24,10,'#ffd45e','left');
}
let lastT=0;
function frame(now){
  DT=paused?0:(lastT?clamp((now-lastT)/16.667,.2,3):1);lastT=now;if(!paused)step(DT);
  drawBG();
  ctx.save();if(shake>.3)ctx.translate(Math.round((Math.random()-.5)*shake*S),Math.round((Math.random()-.5)*shake*S));
  leanA+=(leanT-leanA)*.04*DT;
  const bs=tower[0],pvx=bs?bs.x:0,pvy=bs?bs.h:0;
  const swA=topple?0:leanA+Math.sin(time*.07)*(impact*.0012+(1-Math.min(1,margin*3))*.004);
  tower.forEach((b,i)=>{ctx.save();
    if(i>0){
      if(topple&&i>topple.i){ctx.translate(sx(topple.px),sy(topple.py));ctx.rotate(topple.th);ctx.translate(-sx(topple.px),-sy(topple.py))}
      ctx.translate(sx(pvx),sy(pvy));ctx.rotate(swA);ctx.translate(-sx(pvx),-sy(pvy));   /* whole tower leans as one rigid body */
    }
    drawAt(b.t,b.w,b.h,b.x,yOf(i)+b.h/2,0);ctx.restore()});
  debris.forEach(f=>{ctx.globalAlpha=clamp(1-(f.age-200)/60,0,1);drawAt(f.t,f.w,f.h,f.x,f.y,f.ang);ctx.globalAlpha=1});
  fall.forEach(f=>drawAt(f.t,f.w,f.h,f.x,f.y,f.ang));
  if(pay){const p=payPos();ctx.strokeStyle='#222';ctx.lineWidth=Math.max(1.5,2*S);ctx.beginPath();ctx.moveTo(sx(hx),sy(p.hk));ctx.lineTo(sx(p.ex),sy(p.ey));ctx.stroke();
    drawAt(pay.t,pay.w,pay.h,p.cx,p.cy,-th,pay.s)}
  drawHeli();
  parts.forEach(p=>{ctx.globalAlpha=p.life;ctx.fillStyle='#ffe9a8';ctx.fillRect(sx(p.x),sy(p.y),3*S+1,3*S+1)});ctx.globalAlpha=1;
  ctx.restore();
  drawHUD();
  if(paused){txt('PAUSED',W/2,H*.45,40,'#fff');txt('TAP OR PRESS ESC TO RESUME',W/2,H*.45+44,11,'#ffe9a8')}
  pops.forEach(p=>{ctx.globalAlpha=clamp(p.t,0,1);txt(p.txt,W/2,H*.3-(1-p.t)*40,22,'#fff3a0')});ctx.globalAlpha=1;
  requestAnimationFrame(frame);
}

/* ---------- Menu / input ---------- */
function showUI(over){
  $('ttl').textContent=over?'GAME OVER':'HELI STACK';
  $('sub').textContent=over?('SCORE '+score+'  ·  BEST '+best):'Stack the cargo. Keep it balanced!';
  $('go').textContent=over?'PLAY AGAIN':'PLAY';renderLB();$('ui').classList.remove('hide');
}
function start(){getName();reset();$('ui').classList.add('hide');tone(440,.1,'triangle',.1)}
$('go').onclick=start;
$('nm').addEventListener('keydown',e=>{e.stopPropagation();if(e.key==='Enter')start()});
addEventListener('pointerdown',e=>{if(state==='play'&&!e.target.closest('#snd')){e.preventDefault();if(paused)paused=false;else release()}});
addEventListener('keydown',e=>{if(state!=='play')return;if(e.code==='Space'){e.preventDefault();if(paused)paused=false;else release()}else if(e.code==='Escape'||e.code==='KeyP')paused=!paused});
document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='play')paused=true});
showUI(false);
requestAnimationFrame(frame);
</script>
</body>
</html>
