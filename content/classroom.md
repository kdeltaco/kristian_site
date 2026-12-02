<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Quiet Slime</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700;800&display=swap">
<style>
/* Layout: full-frame dithered render surface; HUD is a hard-edged monospace strip beneath; specimen shelf at the base. */
:root{
  --ground:#08090a;
  --bone:#ecebe4;
  --dim:#6d6c66;
  --rule:#2a2a2a;
  --accent:#ff4a1c;   /* rotates per specimen */
  --mono:"JetBrains Mono",ui-monospace,Menlo,Consolas,"Courier New",Verdana,serif;
  color-scheme:dark;
}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--ground);color:var(--bone);font-family:var(--mono);overflow:hidden;-webkit-font-smoothing:antialiased}
#app{height:100%;display:grid;grid-template-rows:1fr auto}
#stage{position:relative;min-height:0;border-bottom:1px solid var(--rule)}
#stage canvas{touch-action:none;position:absolute;inset:0;width:100%;height:100%;display:block;image-rendering:pixelated}
.ro{position:absolute;font-size:11px;line-height:1.5;letter-spacing:.08em;text-transform:uppercase;color:var(--dim);pointer-events:none;white-space:pre;font-variant-numeric:tabular-nums}
#roTL{top:12px;left:16px}
#roBL{bottom:10px;left:16px}
#roBR{bottom:10px;right:16px;text-align:right}
#roTL b{color:var(--bone);font-weight:700}
#tools{position:absolute;top:10px;right:10px;display:flex;gap:0;z-index:5;border:1px solid var(--rule)}
.tool{width:44px;height:40px;border:0;border-left:1px solid var(--rule);background:var(--ground);color:var(--bone);cursor:pointer;display:grid;place-items:center}
.tool:first-child{border-left:0}
.tool:hover{background:var(--bone);color:var(--ground)}
.tool svg{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:square}
button:focus-visible,input:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
#card{position:absolute;left:50%;bottom:9%;transform:translateX(-50%) translateY(8px);text-align:center;pointer-events:none;opacity:0;transition:opacity .35s,transform .35s}
#card.show{opacity:1;transform:translateX(-50%)}
#card .rar{display:inline-block;font-size:clamp(11px,1.4vw,14px);font-weight:700;letter-spacing:.2em;text-transform:uppercase;background:var(--accent);color:var(--ground);padding:3px 10px}
#card .cap{margin-top:8px;font-size:clamp(12px,1.6vw,16px);color:var(--bone);background:var(--ground);display:inline-block;padding:3px 10px;opacity:.85}
#card .nm{margin-top:6px;font-weight:800;font-size:clamp(28px,5.6vw,64px);line-height:1;letter-spacing:-.02em;text-transform:uppercase;background:var(--ground);padding:4px 14px 8px;white-space:nowrap}

#hud{display:grid;grid-template-columns:1fr auto;gap:10px 16px;align-items:end;padding:14px max(16px,3vw) 14px}
#status{grid-column:1/-1;font-weight:800;font-size:clamp(15px,2.3vw,24px);letter-spacing:.02em;text-transform:uppercase;min-height:1.25em;display:flex;gap:.6em;align-items:center}
#status::before{content:"";width:.7em;height:.7em;background:var(--dim);flex:none}
#status.run::before{background:var(--bone)}
#status.hold{color:var(--accent)}
#status.hold::before{background:var(--accent);animation:blink 1s steps(1) infinite}
#status.ready::before{background:var(--accent)}
@keyframes blink{50%{opacity:0}}
.barcol{min-width:0}
#bar{display:grid;grid-template-columns:repeat(40,1fr);gap:3px;height:clamp(26px,4.2vw,44px);padding:4px;border:1px solid var(--bone)}
#bar i{background:#1a1a1a}
#bar i.on{background:var(--bone)}
#bar i.cur{background:var(--bone);opacity:.5}
#bar.hold i.on{background:repeating-linear-gradient(90deg,var(--accent) 0 2px,transparent 2px 4px)}
#bar.full i.on{background:var(--accent)}
#meter{display:grid;grid-template-columns:repeat(40,1fr);gap:3px;height:6px;margin-top:6px;padding:0 4px}
#meter[hidden]{display:none}
#meter i{background:#1a1a1a}
#meter i.on{background:var(--dim)}
#meter i.over{background:var(--accent)}
#meter i.th{box-shadow:inset 2px 0 0 var(--bone)}
.legend{display:flex;justify-content:space-between;font-size:10px;letter-spacing:.14em;color:var(--dim);text-transform:uppercase;margin-top:5px;padding:0 4px}
#reveal{font-family:var(--mono);font-weight:800;font-size:clamp(16px,2.4vw,24px);letter-spacing:.06em;text-transform:uppercase;
  height:clamp(26px,4.2vw,44px);box-sizing:content-box;padding:0 1.2em;border:1px solid var(--bone);background:var(--bone);color:var(--ground);cursor:pointer}
#reveal:disabled{background:transparent;color:var(--dim);border-color:var(--rule);cursor:not-allowed}
#reveal.ready{background:var(--accent);border-color:var(--accent);animation:glow 1.6s ease-in-out infinite}
@keyframes glow{50%{box-shadow:0 0 0 6px color-mix(in srgb,var(--accent) 35%,transparent)}}
#shelf{display:flex;flex-wrap:wrap;justify-content:center;gap:0;padding:0 16px;border-top:1px solid var(--rule)}
.slot{width:40px;height:40px;border-right:1px solid var(--rule);display:grid;place-items:center;font-size:10px;color:#333;font-weight:700}
.slot:first-child{border-left:1px solid var(--rule)}
.slot canvas{width:38px;height:38px;image-rendering:pixelated}
.slot.new{box-shadow:inset 0 0 0 2px var(--accent)}

#inspect{border:1px solid var(--bone);border-radius:0;padding:0;background:var(--ground);color:var(--bone);width:min(460px,calc(100% - 32px));font-family:var(--mono)}
#inspect::backdrop{background:rgba(0,0,0,.7)}
#inspect .ip{padding:18px;display:grid;gap:12px}
#icv{width:100%;aspect-ratio:1;image-rendering:pixelated;display:block;background:#08090a;cursor:grab;touch-action:none}
#icv:active{cursor:grabbing}
#iRar{display:inline-block;font-size:11px;font-weight:700;letter-spacing:.16em;text-transform:uppercase;padding:3px 8px;background:var(--bone);color:var(--ground);justify-self:start}
#iName{margin:0;font-size:clamp(22px,4vw,32px);font-weight:800;text-transform:uppercase;line-height:1.05}
#iCap{margin:0;font-size:14px}
#iMeta{margin:0;font-size:12px;color:var(--dim);letter-spacing:.06em;font-variant-numeric:tabular-nums}
#index{border:1px solid var(--bone);border-radius:0;padding:0;background:var(--ground);color:var(--bone);width:min(980px,calc(100% - 24px));height:min(760px,calc(100% - 24px));font-family:var(--mono)}
#index[open]{display:grid;grid-template-rows:auto auto 1fr}
#index::backdrop{background:rgba(0,0,0,.7)}
.ix-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;padding:16px 18px 10px;border-bottom:1px solid var(--rule)}
.ix-head h2{margin:0;font-size:13px;letter-spacing:.2em;text-transform:uppercase}
.ix-sum{margin:6px 0 0;font-size:12px;color:var(--dim);letter-spacing:.04em;font-variant-numeric:tabular-nums}
.ix-tabs{display:flex;gap:0;padding:0 18px;border-bottom:1px solid var(--rule);overflow-x:auto}
.ix-tab{font:inherit;font-size:12px;font-weight:700;letter-spacing:.12em;text-transform:uppercase;background:none;border:0;border-bottom:2px solid transparent;color:var(--dim);padding:10px 12px;cursor:pointer;white-space:nowrap}
.ix-tab[aria-selected="true"]{color:var(--bone);border-bottom-color:var(--accent)}
.ix-body{overflow:auto;padding:14px 18px 18px;min-height:0}
.ix-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(112px,1fr));gap:8px}
.ix-card{border:1px solid var(--rule);background:#0d0e11;padding:6px 6px 8px;display:grid;gap:4px;text-align:left;font:inherit;color:inherit;cursor:default;position:relative}
.ix-card.got{cursor:pointer}
.ix-card.got:hover{border-color:var(--bone)}
.ix-card canvas{width:100%;aspect-ratio:1;image-rendering:pixelated;display:block}
.ix-no{font-size:10px;color:var(--dim);letter-spacing:.1em;font-variant-numeric:tabular-nums}
.ix-nm{font-size:12px;font-weight:700;text-transform:uppercase;line-height:1.2;min-height:2.4em}
.ix-tag{position:absolute;top:6px;right:6px;width:8px;height:8px}
.ix-odds{font-size:10px;color:var(--dim)}
.ix-table{border-collapse:collapse;font-size:11px;width:100%}
.ix-table th{font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--dim);padding:4px 6px;text-align:center;position:sticky;top:-14px;background:var(--ground)}
.ix-table th:first-child,.ix-table td:first-child{text-align:left;white-space:nowrap}
.ix-table td{border-top:1px solid var(--rule);padding:2px 4px;text-align:center;height:44px}
.ix-table td canvas{width:40px;height:40px;image-rendering:pixelated;display:block;margin:auto;cursor:pointer}
.ix-dot{display:inline-block;width:6px;height:6px;background:#2a2a2f}
.ix-note{font-size:12px;color:var(--dim);margin:0 0 12px;line-height:1.5;max-width:70ch}
.ix-bar{height:6px;background:#1a1a1a;margin-top:8px;width:min(320px,100%)}
.ix-bar i{display:block;height:100%;background:var(--accent)}
#petBubble{position:absolute;max-width:min(260px,40vw);font-size:clamp(12px,1.5vw,15px);line-height:1.35;background:var(--bone);color:var(--ground);padding:8px 11px;font-weight:700;pointer-events:none;opacity:0;transform:translateY(6px);transition:opacity .3s,transform .3s;z-index:4}
#petBubble.show{opacity:1;transform:none}
#petBubble::after{content:"";position:absolute;left:14px;bottom:-8px;border:8px solid transparent;border-bottom:0;border-top-color:var(--bone)}
#bonus{display:grid;grid-template-columns:auto repeat(4,1fr);gap:4px;align-items:center;margin-top:6px;padding:0 4px}
#bonus[hidden]{display:none}
#bonus .bl{font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--accent);font-weight:700;margin-right:6px}
#bonus i{position:relative;height:18px;border:1px solid var(--rule);font-style:normal;overflow:hidden;--f:0}
#bonus i::before{content:"";position:absolute;inset:0 auto 0 0;width:calc(var(--f)*100%);background:var(--accent);opacity:.45;transition:width .2s linear}
#bonus i.got{border-color:var(--accent)}
#bonus i.got::before{opacity:1}
#bonus i.next{border-color:var(--bone)}
#bonus b{position:relative;display:block;text-align:center;font-size:10px;line-height:16px;letter-spacing:.06em;text-transform:uppercase;color:var(--bone)}
#bonus i.got b{color:var(--ground)}
#settings{border:1px solid var(--bone);border-radius:0;padding:0;background:var(--ground);color:var(--bone);width:min(560px,calc(100% - 32px));max-height:calc(100% - 32px);font-family:var(--mono)}
#settings::backdrop{background:rgba(0,0,0,.75)}
.sp{padding:20px;display:grid;gap:18px}
.sp h2{margin:0;font-size:13px;letter-spacing:.2em;text-transform:uppercase;border-bottom:1px solid var(--rule);padding-bottom:10px}
.row{display:grid;gap:7px}
.lbl,.row label{font-size:12px;font-weight:700;letter-spacing:.12em;text-transform:uppercase}
.hint{font-size:12px;color:var(--dim);margin:0;line-height:1.45}
.inline{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
input[type=number]{font:inherit;font-size:20px;font-weight:700;width:6em;padding:6px 8px;border:1px solid var(--bone);border-radius:0;background:transparent;color:var(--bone)}
input[type=range]{width:100%;accent-color:var(--accent)}
input[type=checkbox]{accent-color:var(--accent)}
.btn{font:inherit;font-size:12px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;border:1px solid var(--bone);border-radius:0;background:transparent;color:var(--bone);padding:8px 12px;cursor:pointer}
.btn:hover,.btn.primary{background:var(--bone);color:var(--ground)}
.btn.warn{border-color:var(--accent);color:var(--accent)}
.btn.warn:hover{background:var(--accent);color:var(--ground)}
#smeter{height:12px;border:1px solid var(--rule);position:relative}
#smeterFill{height:100%;width:0;background:var(--dim)}
#smeterFill.over{background:var(--accent)}
#snotch{position:absolute;top:-4px;bottom:-4px;width:2px;background:var(--bone)}
.readout{font-variant-numeric:tabular-nums;font-size:13px;border:1px solid var(--rule);padding:8px 10px;letter-spacing:.04em}
.keys{font-size:11px;color:var(--dim);letter-spacing:.06em}
kbd{font-family:var(--mono);border:1px solid var(--dim);padding:0 4px;color:var(--bone)}
@media (max-width:640px){#hud{grid-template-columns:1fr}#reveal{width:100%}.ro{display:none}}
@media (max-height:520px){#shelf{display:none}}
@media (prefers-reduced-motion:reduce){#status.run::before,#status.hold::before,#bar i.cur,#reveal.ready{animation:none}}
</style>
</head>
<body>
<div id="app">
  <div id="stage">
    <canvas id="cv" aria-label="A slime with a mystery object inside"></canvas>
    <div class="ro" id="roTL"></div>
    <div class="ro" id="roBL"></div>
    <div class="ro" id="roBR"></div>
    <div id="tools">
      <button class="tool" id="playBtn" title="Start / pause the quiet timer (Space)" aria-label="Start timer"><svg viewBox="0 0 24 24" id="playIcon"></svg></button>
      <button class="tool" id="soundBtn" title="Sound on/off" aria-label="Sound on"><svg viewBox="0 0 24 24" id="soundIcon"></svg></button>
      <button class="tool" id="fsBtn" title="Full screen" aria-label="Full screen"><svg viewBox="0 0 24 24"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></svg></button>
      <button class="tool" id="indexBtn" title="Specimen index (I)" aria-label="Specimen index"><svg viewBox="0 0 24 24"><path d="M5 4h11a3 3 0 0 1 3 3v13H8a3 3 0 0 1-3-3z"/><path d="M5 17a3 3 0 0 1 3-3h11"/><path d="M9 8h6"/></svg></button>
      <button class="tool" id="gearBtn" title="Teacher settings (S)" aria-label="Teacher settings"><svg viewBox="0 0 24 24"><path d="M4 7h10M18 7h2M4 17h2M10 17h10"/><rect x="14" y="5" width="4" height="4"/><rect x="6" y="15" width="4" height="4"/></svg></button>
    </div>
    <div id="petBubble" aria-live="polite" hidden></div>
    <div id="card" aria-live="polite"><div class="rar" id="cardRar"></div><div class="nm" id="cardName"></div><div class="cap" id="cardCap"></div></div>
  </div>
  <div id="hud">
    <div id="status" aria-live="polite"></div>
    <div class="barcol">
      <div id="bar" role="progressbar" aria-label="Quiet progress" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0"></div>
      <div id="meter" hidden title="Noise level"></div>
      <div class="legend"><span>Quiet</span><span id="legendR">Noise limit</span></div>
      <div id="bonus" hidden><span class="bl">Quiet bonus</span><i data-l="1.5×"><b>Uncommon+</b></i><i data-l="2×"><b>Rare+</b></i><i data-l="2.5×"><b>Legendary+</b></i><i data-l="3×"><b>Fusion</b></i></div>
    </div>
    <button id="reveal" disabled>Reveal</button>
  </div>
  </div>

<dialog id="index" aria-labelledby="ixTitle">
  <div class="ix-head"><div><h2 id="ixTitle">Specimen index</h2><p class="ix-sum" id="ixSum"></p><div class="ix-bar"><i id="ixBar"></i></div></div><button type="button" class="btn primary" id="ixClose">Close</button></div>
  <div class="ix-tabs" role="tablist">
    <button class="ix-tab" role="tab" data-tab="base" aria-selected="true">Specimens</button>
    <button class="ix-tab" role="tab" data-tab="var" aria-selected="false">Variants</button>
    <button class="ix-tab" role="tab" data-tab="fus" aria-selected="false">Fusions</button>
    <button class="ix-tab" role="tab" data-tab="odds" aria-selected="false">Odds</button>
  </div>
  <div class="ix-body" id="ixBody" role="tabpanel"></div>
</dialog>
<dialog id="inspect" aria-labelledby="iName">
  <div class="ip">
    <canvas id="icv" width="200" height="200" aria-label="The specimen, rotating. Drag to turn it."></canvas>
    <span id="iRar"></span>
    <h2 id="iName"></h2>
    <p id="iCap"></p>
    <p id="iMeta"></p>
    <div class="inline" style="justify-content:space-between">
      <div class="inline"><button type="button" class="btn" id="iPrev" aria-label="Previous specimen">‹ Prev</button><button type="button" class="btn" id="iNext" aria-label="Next specimen">Next ›</button></div>
      <button type="button" class="btn primary" id="iClose">Close</button>
    </div>
    <div class="inline">
      <button type="button" class="btn" id="iPet">Make this my pet</button>
      <button type="button" class="btn warn" id="iRecycle">Recycle into the slime</button>
    </div>
    <p class="hint" id="iHint" style="margin:0"></p>
  </div>
</dialog>
<dialog id="settings">
  <form method="dialog" class="sp" id="sform">
    <h2>Teacher settings</h2>
    <div class="row">
      <label for="mins">Quiet time needed (minutes)</label>
      <div class="inline"><input type="number" id="mins" min="0.25" max="120" step="0.25" value="5">
        <span class="hint">Changing this keeps the quiet time already earned.</span></div>
    </div>
    <div class="readout" id="readout">Quiet time so far: 0:00 of 5:00</div>
    <div class="row">
      <span class="lbl">Noise pause (microphone)</span>
      <div class="inline"><button type="button" class="btn primary" id="micBtn">Turn on microphone</button><span class="hint" id="micMsg">Off. The bar only pauses when you pause it.</span></div>
      <div id="smeter"><div id="smeterFill"></div><div id="snotch"></div></div>
      <label for="thresh">Loudness limit: <span id="threshVal">55</span></label>
      <input type="range" id="thresh" min="5" max="95" value="55">
      <p class="hint">Talk at a level you'd accept and set the limit just above where the meter sits.</p>
      <label for="grace">Stay paused after noise: <span id="graceVal">2</span> s</label>
      <input type="range" id="grace" min="0" max="10" step="0.5" value="2">
      <label class="inline hint" style="text-transform:none;letter-spacing:0;font-weight:400"><input type="checkbox" id="overtime" checked> Quiet bonus: after the bar fills, every extra half of the set time raises the rarity one step (up to 3×)</label>
      <label class="inline hint" style="text-transform:none;letter-spacing:0;font-weight:400"><input type="checkbox" id="showMeter" checked> Show the noise meter to students</label>
    </div>
    <div class="row">
      <label for="luck">Rare luck: <span id="luckVal">0</span></label>
      <input type="range" id="luck" min="0" max="100" step="5" value="0">
      <p class="hint">Raises the chance of rare, legendary, variant and fusion finds. The index's Odds tab shows the exact numbers.</p>
      <label for="chat">Pet chatter</label>
      <select id="chat" class="btn" style="text-transform:none"><option value="0">Quiet (only reacts to events)</option><option value="1" selected>Sometimes</option><option value="2">Often</option></select>
    </div>
    <div class="row">
      <label for="pix">Pixel size: <span id="pixVal">2</span></label>
      <input type="range" id="pix" min="1" max="6" step="1" value="2">
      <label for="bits">Color depth</label>
      <select id="bits" class="btn" style="text-transform:none"><option value="8">8-bit (RGB332)</option><option value="16">16-bit (RGB565)</option><option value="12">12-bit</option><option value="9">9-bit</option><option value="24">Off (full color)</option></select>
      <label for="fbk">Feedback trails: <span id="fbkVal">30</span>%</label>
      <input type="range" id="fbk" min="0" max="90" step="5" value="30">
      <label for="react">Sound reactivity: <span id="reactVal">70</span></label>
      <input type="range" id="react" min="0" max="100" step="5" value="70">
      <p class="hint">How much the slime and the gallery move with the room's sound. Needs the microphone on.</p>
    </div>
    <div class="inline">
      <button type="button" class="btn" id="resetBtn">Reset bar</button>
      <button type="button" class="btn" id="unlockBtn">Fill bar now</button>
      <button type="button" class="btn warn" id="clearBtn">Clear collection</button>
    </div>
    <p class="keys"><kbd>Space</kbd> start/pause · <kbd>R</kbd> reveal when full · <kbd>N</kbd> next slime · <kbd>S</kbd> settings · <kbd>I</kbd> index</p>
    <div class="inline" style="justify-content:flex-end"><button class="btn primary" value="close">Done</button></div>
  </form>
</dialog>

<script>
(()=>{
"use strict";
const store={get(k,d){try{const v=localStorage.getItem("quietslime:"+k);return v==null?d:JSON.parse(v)}catch(e){return d}},
  set(k,v){try{localStorage.setItem("quietslime:"+k,JSON.stringify(v))}catch(e){}}};

// ---------- tiny low-poly engine ----------
const TAU=Math.PI*2;
function lathe(prof,n){const v=[],f=[];for(const[r,y]of prof)for(let i=0;i<n;i++){const a=i/n*TAU;v.push([Math.cos(a)*r,y,Math.sin(a)*r])}
  for(let j=0;j<prof.length-1;j++)for(let i=0;i<n;i++){const a=j*n+i,b=j*n+(i+1)%n;f.push([a,b,b+n,a+n])}
  if(prof[0][0]>0)f.push([...Array(n).keys()].reverse());const L=prof.length-1;if(prof[L][0]>0)f.push([...Array(n).keys()].map(i=>L*n+i));return{v,f}}
const cyl=(n=8)=>lathe([[1,-.5],[1,.5]],n);
const cone=(n=8)=>lathe([[1,-.5],[0,.5]],n);
function sph(lat=5,lon=8){const p=[];for(let i=0;i<=lat;i++){const t=i/lat*Math.PI;p.push([Math.sin(t),-Math.cos(t)])}return lathe(p,lon)}
function box(){const v=[];for(const x of[-.5,.5])for(const y of[-.5,.5])for(const z of[-.5,.5])v.push([x,y,z]);return{v,f:[[0,1,3,2],[4,6,7,5],[0,4,5,1],[2,3,7,6],[0,2,6,4],[1,5,7,3]]}}
function torus(R,r,n=12,m=5){const v=[],f=[];for(let i=0;i<n;i++){const a=i/n*TAU;for(let j=0;j<m;j++){const b=j/m*TAU,d=R+r*Math.cos(b);v.push([Math.cos(a)*d,Math.sin(a)*d,r*Math.sin(b)])}}
  for(let i=0;i<n;i++)for(let j=0;j<m;j++){const a=i*m+j,b=i*m+(j+1)%m,c=((i+1)%n)*m+(j+1)%m,d=((i+1)%n)*m+j;f.push([a,b,c,d])}return{v,f}}
function extrude(pts,d){const n=pts.length,v=[];for(const z of[-d/2,d/2])for(const[x,y]of pts)v.push([x,y,z]);const f=[[...Array(n).keys()].reverse(),[...Array(n).keys()].map(i=>i+n)];for(let i=0;i<n;i++){const j=(i+1)%n;f.push([i,j,j+n,i+n])}return{v,f}}
function star(k,ro,ri){const p=[];for(let i=0;i<k*2;i++){const a=i/(k*2)*TAU,r=i%2?ri:ro;p.push([Math.cos(a)*r,Math.sin(a)*r])}return p}
const hx=h=>[parseInt(h.slice(1,3),16),parseInt(h.slice(3,5),16),parseInt(h.slice(5,7),16)];
function xf(p,o){let[x,y,z]=p;const s=o.s||[1,1,1],sc=typeof s==="number"?[s,s,s]:s;x*=sc[0];y*=sc[1];z*=sc[2];const r=o.r||[0,0,0];
  let c=Math.cos(r[0]),q=Math.sin(r[0]);[y,z]=[y*c-z*q,y*q+z*c];c=Math.cos(r[1]);q=Math.sin(r[1]);[x,z]=[x*c+z*q,-x*q+z*c];c=Math.cos(r[2]);q=Math.sin(r[2]);[x,y]=[x*c-y*q,x*q+y*c];
  const t=o.t||[0,0,0];return[x+t[0],y+t[1],z+t[2]]}
function mesh(){const m={v:[],f:[]};m.add=(prim,o,col)=>{const b=m.v.length;for(const p of prim.v)m.v.push(xf(p,o));const c=hx(col);for(const f of prim.f)m.f.push({i:f.map(i=>i+b),c});return m};m.rot=r=>{m.v=m.v.map(p=>xf(p,{r}));return m};return m}
function normalize(m){let mn=[1e9,1e9,1e9],mx=[-1e9,-1e9,-1e9];for(const p of m.v)for(let k=0;k<3;k++){mn[k]=Math.min(mn[k],p[k]);mx[k]=Math.max(mx[k],p[k])}
  const c=mn.map((a,k)=>(a+mx[k])/2);let R=0;for(const p of m.v)R=Math.max(R,Math.hypot(p[0]-c[0],p[1]-c[1],p[2]-c[2]));m.v=m.v.map(p=>[(p[0]-c[0])/R,(p[1]-c[1])/R,(p[2]-c[2])/R]);return m}
// palette of an object, weighted by surface area and saturation
function paletteOf(m){const acc=new Map();for(const f of m.f){const p=f.i.map(i=>m.v[i]);let nx=0,ny=0,nz=0;for(let k=0;k<p.length;k++){const a=p[k],b=p[(k+1)%p.length];nx+=(a[1]-b[1])*(a[2]+b[2]);ny+=(a[2]-b[2])*(a[0]+b[0]);nz+=(a[0]-b[0])*(a[1]+b[1])}
  const area=Math.hypot(nx,ny,nz)/2,key=f.c.join(),[r,g,b]=f.c,mx=Math.max(r,g,b),mn=Math.min(r,g,b),sat=mx?(mx-mn)/mx:0,w=area*(.25+sat)*(mx<40?.2:1);acc.set(key,(acc.get(key)||0)+w)}
  const top=[...acc.entries()].sort((a,b)=>b[1]-a[1]).map(e=>e[0].split(",").map(Number));while(top.length<3)top.push(top[top.length-1]||[200,200,200]);return top.slice(0,3)}

const LIGHT=(()=>{const l=[-.45,.75,.55],n=Math.hypot(...l);return l.map(x=>x/n)})();
function render3D(c,m,cx,cy,sc,yaw,pitch,opt={}){
  const cy_=Math.cos(yaw),sy=Math.sin(yaw),cp=Math.cos(pitch),sp=Math.sin(pitch),D=5;
  const V=m.v.map(([x,y,z])=>{const X=x*cy_+z*sy,Z0=-x*sy+z*cy_;const Y=y*cp-Z0*sp,Z=y*sp+Z0*cp;const s=D/(D-Z);return[X,Y,Z,cx+X*s*sc,cy-Y*s*sc]});
  const F=[];for(const f of m.f){const p=f.i.map(i=>V[i]);let nx=0,ny=0,nz=0,z=0;for(let k=0;k<p.length;k++){const a=p[k],b=p[(k+1)%p.length];nx+=(a[1]-b[1])*(a[2]+b[2]);ny+=(a[2]-b[2])*(a[0]+b[0]);nz+=(a[0]-b[0])*(a[1]+b[1]);z+=a[2]}
    const nl=Math.hypot(nx,ny,nz)||1;nx/=nl;ny/=nl;nz/=nl;if(nz<0){nx=-nx;ny=-ny;nz=-nz}F.push({p,z:z/p.length,n:[nx,ny,nz],c:f.c})}
  F.sort((a,b)=>a.z-b.z);c.lineJoin="round";c.lineWidth=opt.lw||1;const sp_=opt.spot;
  if(opt.alpha!=null){c.save();c.globalAlpha=opt.alpha}
  for(const f of F){let col;if(opt.mono)col=opt.mono;else{let sh;
      const spotSh=(L)=>{let fx=0,fy=0,fz=0;for(const q of f.p){fx+=q[3];fy+=q[4];fz+=q[2]*sc}fx/=f.p.length;fy/=f.p.length;fz/=f.p.length;
        let vx=fx-L.x,vy=-(fy-L.y),vz=fz-L.z;const dl=Math.hypot(vx,vy,vz)||1;vx/=dl;vy/=dl;vz/=dl;
        const ca=vx*L.d[0]+vy*L.d[1]+vz*L.d[2];let cone=(ca-L.cosOut)/(L.cosIn-L.cosOut);cone=cone<0?0:cone>1?1:cone*cone*(3-2*cone);
        const diff=Math.max(0,-(f.n[0]*vx+f.n[1]*vy+f.n[2]*vz));return L.amb+L.int*cone*(.25+.95*diff)+.1*Math.max(0,f.n[1])+.06*Math.pow(1-f.n[2],2)};
      if(sp_){sh=spotSh(sp_);if(opt.spot2&&opt.mix>0)sh=sh+(spotSh(opt.spot2)-sh)*opt.mix}
      else{const d=Math.max(0,f.n[0]*LIGHT[0]+f.n[1]*LIGHT[1]+f.n[2]*LIGHT[2]);sh=.34+.7*d+.08*Math.pow(1-f.n[2],2)}
      col=`rgb(${Math.min(255,f.c[0]*sh)|0},${Math.min(255,f.c[1]*sh)|0},${Math.min(255,f.c[2]*sh)|0})`}
    c.fillStyle=c.strokeStyle=col;c.beginPath();c.moveTo(f.p[0][3],f.p[0][4]);for(let k=1;k<f.p.length;k++)c.lineTo(f.p[k][3],f.p[k][4]);c.closePath();c.fill();c.stroke()}
  if(opt.alpha!=null)c.restore();
}

// ---------- the junk drawer (original low-poly objects) ----------
const P2=Math.PI/2;
function duck(body,beak){const m=mesh();m.add(sph(5,8),{s:[.9,.65,1.15],t:[0,-.2,0]},body).add(sph(5,8),{s:.5,t:[0,.55,.45]},body).add(box(),{s:[.38,.12,.4],t:[0,.5,.98]},beak)
  .add(sph(3,5),{s:.07,t:[.24,.7,.86]},"#111111").add(sph(3,5),{s:.07,t:[-.24,.7,.86]},"#111111").add(cone(5),{s:[.25,.5,.25],r:[-1.9,0,0],t:[0,.05,-1.15]},body);return m}
const OBJECTS=[
 {id:"cone",name:"Traffic Cone",r:"common",size:"70 cm",cap:"Was guarding nothing. Still is.",b(){return mesh().add(box(),{s:[1.5,.12,1.5],t:[0,-1,0]},"#262626").add(lathe([[.62,-.94],[.5,-.55]],8),{},"#ff6a13").add(lathe([[.5,-.55],[.4,-.25]],8),{},"#f2f2f2").add(lathe([[.4,-.25],[.1,.9],[0,.92]],8),{},"#ff6a13")}},
 {id:"duck",name:"Rubber Duck",r:"common",size:"9 cm",cap:"Squeaks in a minor key.",b(){return duck("#ffd21f","#ff8a1f")}},
 {id:"pencil",name:"Pencil",r:"common",size:"19 cm",cap:"Sharpened by someone who meant it.",b(){return mesh().add(cyl(6),{s:[.18,1.6,.18]},"#ffcc33").add(lathe([[.18,.8],[0,1.2]],6),{},"#f2c48d").add(lathe([[.065,1.06],[0,1.2]],6),{},"#333340").add(cyl(8),{s:[.19,.16,.19],t:[0,-.87,0]},"#b8c2cc").add(cyl(8),{s:[.18,.2,.18],t:[0,-1.03,0]},"#ff8fab").rot([0,0,.9])}},
 {id:"teacup",name:"Teacup",r:"common",size:"8 cm",cap:"Contains no tea. Contains opinions.",b(){return mesh().add(lathe([[0,-.42],[.34,-.42],[.56,-.15],[.63,.34],[.56,.34],[.5,-.08],[0,-.12]],10),{},"#f4f1ea").add(cyl(10),{s:[.64,.07,.64],t:[0,.26,0]},"#3d7bf2").add(cyl(10),{s:[.5,.02,.5],t:[0,.22,0]},"#8a4b1e").add(torus(.2,.06,8,4),{t:[.72,.03,0]},"#f4f1ea").add(cyl(12),{s:[1,.05,1],t:[-0,-.46,0]},"#f4f1ea")}},
 {id:"mushroom",name:"Mushroom",r:"common",size:"6 cm",cap:"A fun guy, reportedly.",b(){const m=mesh().add(lathe([[.32,-1],[.26,0],[.22,.2],[0,.2]],8),{},"#f6e8cf").add(lathe([[.2,.12],[1,0],[.95,.35],[.7,.7],[.35,.9],[0,.95]],10),{},"#e8343f");for(const t of[[.5,.62,.3],[-.42,.66,-.35],[0,.92,0],[-.25,.55,.62],[.66,.38,-.42],[.15,.45,-.8]])m.add(sph(3,5),{s:.14,t},"#ffffff");return m}},
 {id:"pin",name:"Bowling Pin",r:"common",size:"38 cm",cap:"Has been knocked over 4,000 times. Fine.",b(){return mesh().add(lathe([[0,-1],[.3,-1],[.42,-.6],[.38,-.1],[.18,.35],[.16,.5],[.24,.75],[.2,.95],[0,1.02]],10),{},"#f4f4f0").add(cyl(10),{s:[.18,.06,.18],t:[0,.4,0]},"#d62828").add(cyl(10),{s:[.17,.06,.17],t:[0,.52,0]},"#d62828")}},
 {id:"hotdog",name:"Hot Dog",r:"common",size:"18 cm",cap:"Sandwich? Taco? Nobody knows.",b(){const m=mesh().add(sph(4,8),{s:[.38,.28,1.1],t:[.2,-.05,0]},"#d99a55").add(sph(4,8),{s:[.38,.28,1.1],t:[-.2,-.05,0]},"#d99a55").add(cyl(8),{s:[.2,2.1,.2],r:[P2,0,0],t:[0,.14,0]},"#b5462f").add(sph(3,8),{s:.2,t:[0,.14,1.05]},"#b5462f").add(sph(3,8),{s:.2,t:[0,.14,-1.05]},"#b5462f");for(let i=-4;i<=4;i++)m.add(box(),{s:[.24,.05,.07],r:[0,i%2?.6:-.6,0],t:[0,.35,i*.22]},"#ffd21f");return m}},
 {id:"sushi",name:"Nigiri",r:"common",size:"6 cm",cap:"Do not roll this one.",b(){const m=mesh().add(sph(4,6),{s:[.65,.28,.36],t:[0,-.15,0]},"#f7f5ee").add(box(),{s:[1.4,.14,.72],r:[0,0,.05],t:[0,.16,0]},"#ff8c5a");for(const x of[-.45,-.15,.15,.45])m.add(box(),{s:[.05,.02,.72],r:[0,.4,0],t:[x,.24,0]},"#ffe3d1");return m}},
 {id:"donut",name:"Donut",r:"common",size:"9 cm",cap:"The hole is free.",b(){const m=mesh().add(torus(.6,.32,12,6),{r:[P2,0,0]},"#d99a55").add(torus(.6,.3,12,6),{r:[P2,0,0],s:[1,1,.9],t:[0,.08,0]},"#ff7eb6");const cs=["#ffffff","#ffd34d","#5bc0eb","#7bd389"];for(let i=0;i<16;i++){const a=i*2.4,r=.42+(i%3)*.16;m.add(box(),{s:[.16,.04,.05],r:[0,a*3,0],t:[Math.cos(a)*r,.4,Math.sin(a)*r]},cs[i%4])}return m}},
 {id:"boot",name:"Rain Boot",r:"common",size:"30 cm",cap:"The left one. The right one is still out there.",b(){return mesh().add(cyl(8),{s:[.45,1.3,.45],t:[0,.3,0]},"#3a9d5d").add(box(),{s:[.9,.45,1.35],t:[0,-.55,.32]},"#3a9d5d").add(box(),{s:[.95,.1,1.4],t:[0,-.8,.32]},"#262626").add(cyl(8),{s:[.5,.1,.5],t:[0,.98,0]},"#2b7a46")}},
 {id:"cactus",name:"Potted Cactus",r:"common",size:"30 cm",cap:"Do not hug. We tried.",b(){return mesh().add(lathe([[0,-1],[.45,-1],[.55,-.4],[.62,-.4],[.62,-.28],[0,-.28]],8),{},"#d2693c").add(lathe([[.3,-.35],[.32,.5],[.25,.82],[0,.92]],7),{},"#45a04c").add(cyl(6),{s:[.14,.4,.14],r:[0,0,P2],t:[.42,.05,0]},"#45a04c").add(cyl(6),{s:[.14,.45,.14],t:[.6,.25,0]},"#45a04c").add(sph(3,6),{s:.14,t:[.6,.48,0]},"#45a04c").add(cyl(6),{s:[.13,.35,.13],r:[0,0,P2],t:[-.4,-.1,0]},"#45a04c").add(cyl(6),{s:[.13,.35,.13],t:[-.56,.06,0]},"#45a04c").add(sph(3,6),{s:.12,t:[0,.95,0]},"#ff6fa5")}},
 {id:"toaster",name:"Toaster",r:"uncommon",size:"28 cm",cap:"Holds exactly one grudge.",b(){return mesh().add(box(),{s:[1.6,1,.95]},"#c9d1d8").add(box(),{s:[1.62,.12,.97],t:[0,-.44,0]},"#3a3a46").add(box(),{s:[1,.42,.1],t:[0,.66,.2]},"#d9a35b").add(box(),{s:[1,.36,.1],t:[0,.62,-.2]},"#c48a45").add(box(),{s:[.14,.14,.3],t:[.86,.15,0]},"#262626").add(box(),{s:[.3,.3,.02],t:[-.4,0,.48]},"#e63946")}},
 {id:"hydrant",name:"Fire Hydrant",r:"uncommon",size:"75 cm",cap:"Thirsty, technically.",b(){return mesh().add(lathe([[.55,-1],[.55,-.9],[.42,-.85],[.4,.45],[.5,.5],[.5,.6],[.35,.65],[.25,.95],[.1,1.05],[0,1.05]],8),{},"#d7263d").add(cyl(6),{s:[.18,1.25,.18],r:[0,0,P2],t:[0,.15,0]},"#d7263d").add(cyl(6),{s:[.22,.3,.22],r:[P2,0,0],t:[0,.15,.45]},"#e8e8e8").add(cyl(5),{s:[.06,.15,.06],t:[0,1.12,0]},"#e8e8e8")}},
 {id:"strawberry",name:"Giant Strawberry",r:"uncommon",size:"1.2 m",cap:"Suspiciously large. Do not ask.",b(){const m=mesh().add(lathe([[0,-1],[.35,-.75],[.7,-.2],[.75,.25],[.55,.6],[0,.7]],9),{},"#e0263f").add(extrude(star(6,.55,.2),.06),{r:[P2,0,0],t:[0,.68,0]},"#3f8f3a").add(cyl(5),{s:[.06,.35,.06],t:[0,.85,0]},"#3f8f3a");for(let i=0;i<18;i++){const a=i*2.1,y=-.55+(i%6)*.18,r=y<-.3?.5:.7;m.add(box(),{s:.06,t:[Math.cos(a)*r,y,Math.sin(a)*r]},"#ffe066")}return m}},
 {id:"mailbox",name:"Mailbox",r:"uncommon",size:"1.2 m",cap:"You've got mail. The mail is this.",b(){return mesh().add(box(),{s:[.2,1.2,.2],t:[0,-.7,0]},"#6b4a2a").add(box(),{s:[.7,.5,1.2],t:[0,.1,0]},"#2f5bff").add(cyl(10),{s:[.35,1.2,.35],r:[P2,0,0],t:[0,.35,0]},"#2f5bff").add(box(),{s:[.05,.5,.08],t:[.4,.35,-.3]},"#e63946").add(box(),{s:[.05,.16,.28],t:[.4,.55,-.2]},"#e63946")}},
 {id:"fan",name:"Desk Fan",r:"uncommon",size:"40 cm",cap:"Set permanently to 'medium'.",b(){const m=mesh().add(cyl(10),{s:[.6,.12,.6],t:[0,-1,0]},"#e9e4d8").add(cyl(6),{s:[.08,.95,.08],t:[0,-.5,0]},"#e9e4d8").add(sph(4,8),{s:[.25,.25,.35],t:[0,.1,-.28]},"#e9e4d8").add(sph(3,6),{s:.13,t:[0,.1,.05]},"#e9e4d8").add(torus(.7,.03,16,4),{t:[0,.1,.1]},"#9aa3ad").add(torus(.7,.03,16,4),{t:[0,.1,-.04]},"#9aa3ad");for(let k=0;k<3;k++){const a=k*TAU/3;m.add(box(),{s:[.2,.6,.03],r:[0,.3,-a],t:[Math.sin(a)*.36,.1+Math.cos(a)*.36,.04]},"#7fd1ff")}return m}},
 {id:"cube",name:"Puzzle Cube",r:"uncommon",size:"6 cm",cap:"Unsolved. Will remain unsolved.",b(){const m=mesh(),cs=["#e63946","#ffffff","#ffd21f","#2f5bff","#3a9d5d","#ff8a1f"];for(const x of[-1,0,1])for(const y of[-1,0,1])for(const z of[-1,0,1]){if(!x&&!y&&!z)continue;m.add(box(),{s:.92,t:[x,y,z]},cs[(((x+1)*9+(y+1)*3+(z+1))*5)%6])}return m.rot([.5,.7,0])}},
 {id:"flamingo",name:"Lawn Flamingo",r:"uncommon",size:"80 cm",cap:"Lives in the yard. Pays no rent.",b(){return mesh().add(sph(4,8),{s:[.42,.34,.7],t:[0,.3,0]},"#ff7eb6").add(cyl(5),{s:[.07,.72,.07],r:[-.35,0,0],t:[0,.78,.42]},"#ff7eb6").add(sph(3,6),{s:.16,t:[0,1.12,.55]},"#ff7eb6").add(cone(5),{s:[.06,.26,.06],r:[1.9,0,0],t:[0,1.06,.75]},"#262626").add(cyl(4),{s:[.03,1.2,.03],t:[.1,-.5,0]},"#ff7eb6").add(cyl(4),{s:[.03,1.2,.03],t:[-.1,-.5,0]},"#ff7eb6").add(box(),{s:[.14,.03,.24],t:[.1,-1.08,.08]},"#ff7eb6").add(box(),{s:[.14,.03,.24],t:[-.1,-1.08,.08]},"#ff7eb6")}},
 {id:"snowman",name:"Snowman",r:"uncommon",size:"1.5 m",cap:"Seasonal employee.",b(){return mesh().add(sph(5,8),{s:.55,t:[0,-.6,0]},"#f4f8ff").add(sph(5,8),{s:.42,t:[0,.15,0]},"#f4f8ff").add(sph(5,8),{s:.3,t:[0,.75,0]},"#f4f8ff").add(cone(5),{s:[.07,.38,.07],r:[P2,0,0],t:[0,.75,.42]},"#ff8a1f").add(cyl(8),{s:[.22,.32,.22],t:[0,1.17,0]},"#262626").add(cyl(10),{s:[.36,.04,.36],t:[0,1.01,0]},"#262626").add(torus(.33,.07,10,4),{r:[P2,0,0],t:[0,.46,0]},"#e63946").add(box(),{s:.06,t:[.1,.84,.27]},"#111111").add(box(),{s:.06,t:[-.1,.84,.27]},"#111111")}},
 {id:"anvil",name:"Anvil",r:"rare",size:"60 kg",cap:"Dropped from a great height, allegedly.",b(){return mesh().add(box(),{s:[.9,.25,.6],t:[0,-.8,0]},"#4a4f57").add(box(),{s:[.5,.5,.36],t:[0,-.45,0]},"#4a4f57").add(box(),{s:[1.3,.36,.62],t:[0,-.05,0]},"#5a606a").add(cone(6),{s:[.3,.85,.26],r:[0,0,-P2],t:[1.07,-.05,0]},"#5a606a").add(box(),{s:[.3,.24,.4],t:[-.78,0,0]},"#5a606a")}},
 {id:"cow",name:"Cow",r:"rare",size:"2.1 m",cap:"Moo (translated from the original Moo).",b(){const m=mesh().add(box(),{s:[1.6,.8,.8],t:[0,.2,0]},"#f4f4f0").add(box(),{s:[.45,.36,.02],t:[.2,.32,.41]},"#262626").add(box(),{s:[.5,.3,.02],t:[-.4,.12,-.41]},"#262626").add(box(),{s:[.5,.02,.4],t:[-.25,.61,0]},"#262626").add(box(),{s:[.5,.5,.45],t:[.98,.42,0]},"#f4f4f0").add(box(),{s:[.16,.26,.42],t:[1.28,.32,0]},"#ffb3c1").add(cone(5),{s:[.06,.22,.06],t:[.95,.76,.16]},"#e9e0c9").add(cone(5),{s:[.06,.22,.06],t:[.95,.76,-.16]},"#e9e0c9").add(cyl(4),{s:[.03,.6,.03],r:[0,0,.35],t:[-.86,.1,0]},"#f4f4f0");for(const x of[.6,-.6])for(const z of[.25,-.25])m.add(box(),{s:[.18,.6,.18],t:[x,-.42,z]},"#f4f4f0").add(box(),{s:[.19,.1,.19],t:[x,-.74,z]},"#262626");return m}},
 {id:"lighthouse",name:"Lighthouse",r:"rare",size:"18 m",cap:"Pocket-sized, from far enough away.",b(){const m=mesh().add(sph(3,6),{s:[1,.3,1],t:[0,-1,0]},"#8a96a3");const R=y=>.5-(y+.9)/1.4*.2;for(let k=0;k<4;k++){const y0=-.9+k*.35,y1=y0+.35;m.add(lathe([[R(y0),y0],[R(y1),y1]],8),{},k%2?"#f4f4f0":"#e0343f")}return m.add(cyl(8),{s:[.42,.05,.42],t:[0,.5,0]},"#262626").add(cyl(8),{s:[.25,.3,.25],t:[0,.68,0]},"#ffe57a").add(cone(8),{s:[.32,.28,.32],t:[0,.96,0]},"#e0343f")}},
 {id:"rocket",name:"Toy Rocket",r:"rare",size:"40 m",cap:"'Toy' is doing a lot of work here.",b(){const m=mesh().add(lathe([[.3,-.9],[.4,-.5],[.4,.3],[.33,.5]],10),{},"#f2f5fa").add(lathe([[.33,.5],[.2,.85],[0,1.05]],10),{},"#e64545").add(lathe([[.26,-1.1],[.2,-.9],[0,-.9]],8),{},"#555560").add(cyl(8),{s:[.13,.06,.13],r:[P2,0,0],t:[0,.1,.39]},"#5bc0eb").add(torus(.14,.035,10,4),{t:[0,.1,.4]},"#9aa3ad");for(let k=0;k<3;k++){const a=k*TAU/3+.5;m.add(box(),{s:[.45,.5,.05],r:[0,a,0],t:[Math.cos(a)*.5,-.68,-Math.sin(a)*.5]},"#e64545")}return m}},
 {id:"ferris",name:"Ferris Wheel",r:"legendary",size:"60 m",cap:"Still running. Nobody can get off.",b(){const m=mesh().add(torus(1,.04,20,4),{t:[0,.2,.12]},"#e63946").add(torus(1,.04,20,4),{t:[0,.2,-.12]},"#e63946").add(cyl(8),{s:[.1,.4,.1],r:[P2,0,0],t:[0,.2,0]},"#dddddd").add(box(),{s:[1.6,.08,.7],t:[0,-1.12,0]},"#555560");for(let k=0;k<4;k++)m.add(box(),{s:[.03,2,.03],r:[0,0,k*Math.PI/4],t:[0,.2,0]},"#dddddd");const cs=["#ffd21f","#2f5bff","#3a9d5d","#ff7eb6"];for(let k=0;k<8;k++){const a=k*TAU/8;m.add(box(),{s:[.2,.2,.22],t:[Math.cos(a),.2+Math.sin(a)-.12,0]},cs[k%4])}for(const s of[1,-1])for(const z of[.2,-.2])m.add(box(),{s:[.06,1.45,.06],r:[0,0,-s*.33],t:[s*.24,-.45,z]},"#dddddd");return m}},
 {id:"whale",name:"Whale",r:"legendary",size:"25 m",cap:"Somehow fit.",b(){return mesh().add(sph(6,10),{s:[.6,.5,1.3]},"#3d6db3").add(sph(5,10),{s:[.46,.3,1.1],t:[0,-.22,.05]},"#dbe7f5").add(cyl(6),{s:[.15,.5,.15],r:[P2,0,0],t:[0,.05,-1.25]},"#3d6db3").add(box(),{s:[1,.05,.32],t:[0,.12,-1.48]},"#3d6db3").add(box(),{s:[.5,.04,.2],r:[0,.3,.5],t:[.58,-.18,.3]},"#3d6db3").add(box(),{s:[.5,.04,.2],r:[0,-.3,-.5],t:[-.58,-.18,.3]},"#3d6db3").add(sph(3,5),{s:.06,t:[.47,0,.8]},"#111111").add(sph(3,5),{s:.06,t:[-.47,0,.8]},"#111111").add(sph(3,6),{s:.1,t:[0,.62,.5]},"#bfe3ff").add(sph(3,6),{s:.08,t:[.1,.78,.5]},"#bfe3ff").add(sph(3,6),{s:.07,t:[-.08,.9,.5]},"#bfe3ff").rot([0,-.6,0])}},
 {id:"planet",name:"Ringed Planet",r:"legendary",size:"116,000 km",cap:"Was in the way.",b(){return mesh().add(sph(7,12),{s:.7},"#9b7bff").add(lathe([[.715,-.08],[.715,.08]],12),{},"#c9b6ff").add(torus(1.15,.13,24,3),{s:[1,1,.15],r:[P2+.35,0,.2]},"#ffd98a")}},
 {id:"goldduck",name:"Golden Duck",r:"legendary",size:"9 cm",cap:"Same duck. Different tax bracket.",b(){return duck("#e8b923","#b8860b")}},
];
const RAR={common:{label:"Common",w:50},uncommon:{label:"Uncommon",w:30},rare:{label:"Rare",w:15},legendary:{label:"Legendary",w:5}};
for(const o of OBJECTS){o.mesh=normalize(o.b());o.pal=paletteOf(o.mesh)}


// ---------- color helpers ----------
const mix=(a,b,t)=>a.map((v,i)=>v+(b[i]-v)*t);
const css=(c,a=1)=>`rgba(${c[0]|0},${c[1]|0},${c[2]|0},${a})`;
const lum=c=>(c[0]*.299+c[1]*.587+c[2]*.114)/255;
const WHITE=[255,255,255],BLACK=[0,0,0],GREY=[128,128,128];

// ---------- ordered dither to N-bit color ----------
const B4=Float32Array.from([0,8,2,10,12,4,14,6,3,11,1,9,15,7,13,5],v=>(v+.5)/16);
function quantize(src,dst,w,h,bits,rowShift){
  const s=src.data,d=dst.data;const L=bits===16?[31,63,31]:bits===12?[15,15,15]:bits===9?[7,7,7]:bits===8?[7,7,3]:null;
  for(let y=0;y<h;y++){const sh=rowShift?rowShift[y]:0,by=(y&3)*4;
    for(let x=0;x<w;x++){let sx=x+sh;if(sx<0)sx=0;else if(sx>=w)sx=w-1;const i=(y*w+sx)*4,j=(y*w+x)*4;
      if(!L){d[j]=s[i];d[j+1]=s[i+1];d[j+2]=s[i+2];d[j+3]=255;continue}
      const t=B4[by+(x&3)];
      for(let k=0;k<3;k++){const l=L[k];let q=Math.floor(s[i+k]/255*l+t);if(q>l)q=l;d[j+k]=q*255/l}d[j+3]=255}}
}

// ---------- specimens: base objects, variants, fusions ----------
const VARIANTS=[
 {id:"tiny",name:"Tiny",k:.1,scale:.62,cap:"Fits in a pocket. Please don't.",col:c=>c},
 {id:"giant",name:"Giant",k:25,scale:1.12,cap:"Larger than strictly necessary.",col:c=>c},
 {id:"ghost",name:"Ghost",cap:"See-through on Tuesdays.",alpha:.55,col:c=>mix(c,[225,236,255],.72)},
 {id:"neon",name:"Neon",cap:"Glows faintly. Nobody knows why.",col:c=>{const m=Math.max(...c),n=Math.min(...c);return[255-c[0]*.3,m===n?255:255-c[1]*.6,255-c[2]*.2].map((v,i)=>i===((c[0]+c[1]+c[2])%3)?v*.25:v)}},
 {id:"chrome",name:"Chrome",cap:"Polished to an unreasonable degree.",col:c=>{const l=lum(c)*255;return[l*.9+30,l*.95+30,l+40].map(v=>Math.min(255,v))}},
 {id:"midnight",name:"Midnight",cap:"Only comes out after dark.",col:c=>mix(c,[28,24,72],.6)},
 {id:"gold",name:"Gilded",cap:"Worth exactly the same as before.",col:c=>{const l=.35+lum(c)*.8;return[232*l,185*l,35*l].map(v=>Math.min(255,v))}},
];
const FUSE_CAPS=["Nobody asked for this.","Two things, one problem.","Legally distinct from both.","It happened in the slime.","Please do not separate them.","Science has questions.","Returned to sender. Twice."];
function scaleSize(s,k){const m=s.match(/^([\d,.]+)\s*(\S+)$/);if(!m)return s;let v=parseFloat(m[1].replace(/,/g,""))*k,u=m[2];
  const up={cm:["m",100],m:["km",1000],kg:["t",1000]},dn={m:["cm",100],km:["m",1000],t:["kg",1000]};
  while(up[u]&&v>=up[u][1]){v/=up[u][1];u=up[u][0]}while(dn[u]&&v<1){v*=dn[u][1];u=dn[u][0]}
  const f=v>=100?Math.round(v).toLocaleString("en-US"):v>=10?v.toFixed(0):v>=1?(+v.toFixed(1)).toString():(+v.toFixed(2)).toString();return f+" "+u}
function portmanteau(a,b){const wa=a.name.split(" ").pop(),wb=b.name.split(" ").pop();const pa=wa.slice(0,Math.max(3,Math.ceil(wa.length*.55))),pb=wb.slice(Math.floor(wb.length*.45));return pa+pb.toLowerCase()}
function recolor(m,fn){return{v:m.v,f:m.f.map(f=>({i:f.i,c:fn(f.c).map(v=>Math.max(0,Math.min(255,v)))}))}}
function fuse(a,b,seed){const m={v:[],f:[]};const side=seed%2;
  for(const p of a.mesh.v)m.v.push(p);for(const f of a.mesh.f)m.f.push({i:f.i,c:f.c});
  const off=a.mesh.v.length,s=.62,t=side?[0,.85,0]:[.8,.15,.1],rz=side?0:-.6;
  for(const p of b.mesh.v){let[x,y,z]=p.map(v=>v*s);[x,y]=[x*Math.cos(rz)-y*Math.sin(rz),x*Math.sin(rz)+y*Math.cos(rz)];m.v.push([x+t[0],y+t[1],z+t[2]])}
  for(const f of b.mesh.f)m.f.push({i:f.i.map(i=>i+off),c:f.c});return normalize(m)}
const SPEC_CACHE=new Map();
function spec(key){if(typeof key!=="string"||!key)return null;if(SPEC_CACHE.has(key))return SPEC_CACHE.get(key);
  const[head,fz]=key.split("+"),[bid,vid]=head.split("@"),base=OBJECTS.find(o=>o.id===bid);if(!base)return null;let sp;
  if(fz){const other=OBJECTS.find(o=>o.id===fz);if(!other)return null;const seed=[...key].reduce((a,c)=>a+c.charCodeAt(0),0);const mesh=fuse(base,other,seed);
    sp={key,name:portmanteau(base,other),label:`Fusion · ${base.name} × ${other.name}`,size:base.size,cap:FUSE_CAPS[seed%FUSE_CAPS.length],mesh,pal:paletteOf(mesh),scale:1,tier:"fusion"}}
  else if(vid){const v=VARIANTS.find(x=>x.id===vid);const mesh=recolor(base.mesh,v.col);
    sp={key,name:`${v.name} ${base.name}`,label:`${RAR[base.r].label} · ${v.name} variant`,size:v.k?scaleSize(base.size,v.k):base.size,cap:v.cap,mesh,pal:paletteOf(mesh),scale:v.scale||1,alpha:v.alpha,tier:"variant"}}
  else sp={key,name:base.name,label:RAR[base.r].label,size:base.size,cap:base.cap,mesh:base.mesh,pal:base.pal,scale:1,tier:base.r};
  SPEC_CACHE.set(key,sp);return sp}


// ---------- state ----------
const S={
  mins:store.get("mins",5),elapsed:store.get("elapsed",0),running:false,
  thresh:store.get("thresh",55),grace:store.get("grace",2),showMeter:store.get("showMeter",true),
  pix:store.get("pix3",2),overtime:store.get("overtime",true),bump:store.get("bump",0),luck:store.get("luck",0),chat:store.get("chat",1),pet:store.get("pet",null),fbk:store.get("fbk3",30),bits:store.get("bits8",8),react:store.get("react",70),
  sound:store.get("sound",true),found:store.get("found3",[]).filter(k=>spec(k)),lastNew:null,
  phase:"idle",phaseT:0,prizeKey:store.get("prize4",null),seed:store.get("seed3",Math.random()*1000),
  mic:null,level:0,loudUntil:0,overSince:0,loud:false,holdAmt:0,
};
const $=id=>document.getElementById(id);
const RANK={common:0,uncommon:1,rare:2,variant:2,legendary:3,fusion:4};
function odds(){const L=(S.luck||0)/100;const w={common:50*(1-.6*L),uncommon:30*(1+.1*L),rare:15*(1+1.3*L),legendary:5*(1+3*L)};const tot=w.common+w.uncommon+w.rare+w.legendary;
  for(const k in w)w[k]=w[k]/tot*100;return{w,variant:.23+.1*L,fusion:.07+.08*L}}
function rollOnce(){const O=odds();let roll=Math.random()*100,r="common";for(const k of["legendary","rare","uncommon","common"]){if(roll<O.w[k]){r=k;break}roll-=O.w[k]}
  const pool=OBJECTS.filter(o=>o.r===r),fresh=pool.filter(o=>!S.found.includes(o.id));const arr=fresh.length?fresh:pool;const base=arr[Math.floor(Math.random()*arr.length)];
  const x=Math.random();
  if(x<O.fusion){let o;do{o=OBJECTS[Math.floor(Math.random()*OBJECTS.length)]}while(o===base);return base.id+"+"+o.id}
  if(x<O.fusion+O.variant)return base.id+"@"+VARIANTS[Math.floor(Math.random()*VARIANTS.length)].id;
  return base.id}
function pickPrize(minRank=0){for(let i=0;i<400;i++){const k=rollOnce();if(RANK[spec(k).tier]>=minRank)return k}
  const pool=OBJECTS.filter(o=>RANK[o.r]>=Math.min(3,minRank));const a=pool[Math.floor(Math.random()*pool.length)],b=OBJECTS.find(o=>o!==a);return minRank>=4?a.id+"+"+b.id:a.id}
if(!spec(S.prizeKey)){S.prizeKey=pickPrize();store.set("prize4",S.prizeKey)}
const prize=()=>spec(S.prizeKey);
function applyAccent(){let c=prize().pal[0];if(lum(c)<.45)c=mix(c,WHITE,.45);if(lum(c)>.85)c=prize().pal[1];document.documentElement.style.setProperty("--accent",css(c))}
applyAccent();

const cv=$("cv"),out=cv.getContext("2d");
const lo=document.createElement("canvas"),ctx=lo.getContext("2d",{willReadFrequently:true});
const fb=document.createElement("canvas"),fbx=fb.getContext("2d");
const tiny=document.createElement("canvas");tiny.width=tiny.height=24;const tx=tiny.getContext("2d");
let W=0,H=0,LW=1,LH=1,img=null,rowShift=null;
function resize(){const r=cv.getBoundingClientRect();W=Math.max(1,r.width);H=Math.max(1,r.height);
  LW=Math.max(1,Math.ceil(W/S.pix));LH=Math.max(1,Math.ceil(H/S.pix));
  for(const c of[lo,fb,cv]){c.width=LW;c.height=LH}img=out.createImageData(LW,LH);rowShift=new Int16Array(LH)}
new ResizeObserver(resize).observe(cv);resize();

const need=()=>Math.max(15,S.mins*60);
const progress=()=>Math.min(1,S.elapsed/need());
const full=()=>progress()>=1;
// overtime: past a full bar, every extra half of the set time raises the minimum rarity one step
const OT_MAX=4,OT_LABEL=["","Uncommon or better","Rare or better","Legendary or better","Fusion"];
const otLevel=()=>Math.min(OT_MAX,Math.max(0,Math.floor((S.elapsed/need()-1)/.5+1e-9)));
const otFrac=()=>{const x=(S.elapsed/need()-1)/.5;return otLevel()>=OT_MAX?1:Math.max(0,x-Math.floor(x+1e-9))};
const otActive=()=>S.overtime&&full()&&otLevel()<OT_MAX;

// ---------- sound: soft, low, reverberant; nothing buzzy ----------
let AC=null,BUS=null;
function ac(){if(!AC){try{AC=new (window.AudioContext||window.webkitAudioContext)()}catch(e){}}if(AC&&AC.state==="suspended")AC.resume();if(AC&&!BUS)BUS=makeBus(AC);return AC}
function makeBus(a){// master: gentle low-pass + a small generated room reverb, kept quiet
  const master=a.createGain();master.gain.value=.55;const lp=a.createBiquadFilter();lp.type="lowpass";lp.frequency.value=3200;lp.Q.value=.3;
  const n=a.sampleRate*2.2|0,ir=a.createBuffer(2,n,a.sampleRate);for(let c=0;c<2;c++){const d=ir.getChannelData(c);for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/n,3.2)}
  const rv=a.createConvolver();rv.buffer=ir;const wet=a.createGain();wet.gain.value=.32;const dry=a.createGain();dry.gain.value=.8;
  lp.connect(dry).connect(master);lp.connect(rv).connect(wet).connect(master);master.connect(a.destination);return lp}
// a soft note: sine body + faint octave, slow-ish attack, long natural decay
function tone(f0,f1,dur,type="sine",vol=.1,delay=0,attack=.025){if(!S.sound)return;const a=ac();if(!a)return;const t=a.currentTime+delay;
  for(const[mul,lv]of[[1,1],[2,.18]]){const o=a.createOscillator(),g=a.createGain();o.type="sine";o.frequency.setValueAtTime(f0*mul,t);if(f1!==f0)o.frequency.exponentialRampToValueAtTime(Math.max(20,f1*mul),t+dur*.8);
    g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol*lv,t+attack);g.gain.exponentialRampToValueAtTime(.0005,t+dur);o.connect(g).connect(BUS);o.start(t);o.stop(t+dur+.05)}}
function noise(dur,f0,f1,vol,delay=0,type="bandpass",q=1.2){if(!S.sound)return;const a=ac();if(!a)return;const t=a.currentTime+delay,n=a.sampleRate*dur|0,b=a.createBuffer(1,n,a.sampleRate),d=b.getChannelData(0);
  for(let i=0;i<n;i++){const u=i/n;d[i]=(Math.random()*2-1)*Math.sin(Math.PI*Math.min(1,u*3))*Math.pow(1-u,1.5)}
  const s=a.createBufferSource();s.buffer=b;const f=a.createBiquadFilter();f.type=type;f.Q.value=q;f.frequency.setValueAtTime(f0,t);f.frequency.exponentialRampToValueAtTime(f1,t+dur);const g=a.createGain();g.gain.value=vol;s.connect(f).connect(g).connect(BUS);s.start(t)}
// pentatonic (D major) so anything layered sounds consonant
const PENTA=[293.7,329.6,370,440,493.9,587.3,659.3,740,880,987.8];
const SFX={
  hush(){tone(196,185,1.2,"sine",.05,0,.12)},                                   // gentle low hum, not a buzzer
  full(){[0,2,4].forEach((k,i)=>tone(PENTA[k+3],PENTA[k+3],2.2,"sine",.06,i*.22,.02))},
  squish(){noise(.5,900,180,.12,0,"lowpass",.7);tone(150,90,.6,"sine",.08,0,.01)},
  pop(){tone(440,520,.6,"sine",.05,0,.01)},
  chime(r){const seq={common:[3,5],uncommon:[3,5,7],rare:[2,4,5,7],legendary:[1,3,5,7,9]}[r];seq.forEach((k,i)=>tone(PENTA[k],PENTA[k],2.4,"sine",.065,.18*i+.05,.015))},
  swell(){noise(1.5,300,900,.05,0,"bandpass",.8);tone(220,330,1.6,"sine",.035,0,.9)},
  whoosh(){noise(.9,1400,400,.05,0,"bandpass",1.5)},
  land(){tone(PENTA[7],PENTA[7],1.6,"sine",.05,0,.01);tone(PENTA[9],PENTA[9],1.8,"sine",.035,.12,.01)},
  settle(){tone(196,147,.9,"sine",.05,0,.05)},
  bonus(){[4,6,8].forEach((k,i)=>tone(PENTA[k],PENTA[k],2.4,"sine",.05,i*.25,.02))},
  sink(){tone(392,262,.9,"sine",.05,0,.05)},
  pip(){tone(880,880,.35,"sine",.018,0,.02)},
};
function squelch(){SFX.squish()}
function chime(r){SFX.chime(r)}

// ---------- microphone ----------
let wave=null,db=-90;
async function startMic(){
  const msg=$("micMsg");
  if(S.mic){S.mic.stream.getTracks().forEach(t=>t.stop());S.mic=null;wave=null;S.loud=false;$("micBtn").textContent="Turn on microphone";msg.textContent="Off. The bar only pauses when you pause it.";updateMeterVis();return}
  if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia){msg.textContent="This browser or page can't use the microphone. If it's embedded, the iframe needs allow=\"microphone\".";return}
  try{
    const stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false}});
    const a=ac();const src=a.createMediaStreamSource(stream);const an=a.createAnalyser();an.fftSize=1024;src.connect(an);
    an.smoothingTimeConstant=.6;S.mic={stream,an,buf:new Float32Array(an.fftSize),freq:new Uint8Array(an.frequencyBinCount)};wave=S.mic.buf;$("micBtn").textContent="Turn off microphone";msg.textContent="Listening. Nothing is recorded or sent anywhere.";
  }catch(e){const framed=window.top!==window,canPop=/^(https?|file):$/.test(location.protocol);msg.textContent=framed?(canPop?"This frame doesn't allow the microphone. Open the slime in its own tab to use it.":"This preview can't use the microphone. Download quiet-slime.html and open it directly in Chrome."):"Microphone blocked. Click the icon at the left of the address bar, allow the microphone, and reload.";
    if(framed&&canPop&&!$("popOut")){const a=document.createElement("a");a.id="popOut";a.className="btn";a.href=location.href;a.target="_blank";a.rel="noopener";a.textContent="Open in its own tab";a.style.textDecoration="none";$("micMsg").after(a)}}
  updateMeterVis();
}
// 8 log-spaced bands, normalized against a slowly adapting noise floor
const BANDS=new Float32Array(8),FLOOR=new Float32Array(8).fill(.2);let ENERGY=0;
function readBands(dt){
  if(!S.mic){for(let i=0;i<8;i++)BANDS[i]*=.9;ENERGY*=.9;return}
  const f=S.mic.freq;S.mic.an.getByteFrequencyData(f);let e=0;
  for(let i=0;i<8;i++){const a=Math.floor(2*Math.pow(1.85,i)),b=Math.max(a+1,Math.floor(2*Math.pow(1.85,i+1)));let s=0;for(let k=a;k<b&&k<f.length;k++)s+=f[k];let v=s/(b-a)/255;
    FLOOR[i]+=((v<FLOOR[i]?v:FLOOR[i]+.02)-FLOOR[i])*Math.min(1,dt*.5);v=Math.max(0,(v-FLOOR[i]-.04)/.45);v=Math.min(1,v)*(S.react/100);
    BANDS[i]=v>BANDS[i]?BANDS[i]*.4+v*.6:BANDS[i]*.88+v*.12;e+=BANDS[i]}
  ENERGY=e/8;
}
function readMic(){
  if(!S.mic)return;S.mic.an.getFloatTimeDomainData(S.mic.buf);let s=0;for(const v of S.mic.buf)s+=v*v;const rms=Math.sqrt(s/S.mic.buf.length);
  db=20*Math.log10(rms+1e-8);const lvl=Math.max(0,Math.min(100,(db+62)/52*100));
  S.level=lvl>S.level?S.level*.4+lvl*.6:S.level*.9+lvl*.1;
}

// ---------- logic tick (keeps counting when the tab is in the background) ----------
let lastTick=performance.now();
setInterval(()=>{
  const now=performance.now(),dt=Math.min(2,(now-lastTick)/1000);lastTick=now;
  readMic();
  if(S.mic){
    if(S.level>S.thresh){if(!S.overSince)S.overSince=now;if(now-S.overSince>350)S.loudUntil=now+S.grace*1000}else S.overSince=0;
    const was=S.loud;S.loud=now<S.loudUntil;if(S.loud&&!was&&S.running&&(!full()||otActive()))SFX.hush();
  }else S.loud=false;
  if(S.running&&!S.loud&&S.phase==="idle"&&(!full()||otActive())){const wasFull=full();S.elapsed+=dt;if(!wasFull&&full()){if(!S.overtime)S.elapsed=need();onFull()}
    if(S.overtime&&full()){S.elapsed=Math.min(S.elapsed,need()*(1+.5*OT_MAX));if(otLevel()>=OT_MAX)S.running=false}}
  if(S.overtime&&full()&&S.phase==="idle"&&!S.feed){S.elapsed=Math.min(S.elapsed,need()*(1+.5*OT_MAX));const lv=otLevel();if(lv>S.bump)bumpRarity(lv)}
  if(Math.round(S.elapsed)%5===0)store.set("elapsed",S.elapsed);
  renderHud();
},100);
function onFull(){if(!S.overtime)S.running=false;SFX.full();store.set("elapsed",S.elapsed)}

// ---------- HUD ----------
const NB=40,barEl=$("bar"),meterEl=$("meter");
for(let i=0;i<NB;i++){barEl.append(document.createElement("i"));meterEl.append(document.createElement("i"))}
const fmt=s=>{s=Math.floor(s);return Math.floor(s/60)+":"+String(s%60).padStart(2,"0")};
function renderHud(){
  const p=progress(),ot=S.overtime&&full()&&S.phase==="idle",moving=S.running&&!S.loud&&S.phase==="idle"&&(!full()||otActive()),hold=S.running&&S.loud;
  const n=Math.floor(p*NB+1e-9);[...barEl.children].forEach((c,i)=>{c.className=i<n?"on":(i===n&&moving?"cur":"")});
  barEl.classList.toggle("hold",hold);barEl.classList.toggle("full",full());barEl.setAttribute("aria-valuenow",Math.round(p*100));
  const st=$("status");let t,cl="";
  if(S.phase==="revealed"){t="Specimen recovered";cl="ready"}
  else if(S.phase==="returning"){t="Filing specimen…";cl="run"}
  else if(S.phase==="plop"){t="New slime";cl="run"}
  else if(S.phase!=="idle"){t="Opening…";cl="run"}
  else if(full()&&S.overtime&&otLevel()>=OT_MAX){t="Max rarity locked in. Ready to reveal";cl="ready"}
  else if(full()&&S.overtime&&hold){t="Too loud. Bonus on hold";cl="hold"}
  else if(full()&&S.overtime&&S.running){t=S.bump?"Bonus: "+OT_LABEL[S.bump]+". Stay quiet for more":"Bar full! Stay quiet to boost the rarity";cl="ready"}
  else if(full()){t=S.bump?"Ready to reveal · "+OT_LABEL[S.bump]:"Bar full. Ready to reveal";cl="ready"}
  else if(hold){t="Too loud. Bar on hold";cl="hold"}
  else if(S.running){t="Keep it quiet to fill the bar";cl="run"}
  else if(S.elapsed>0)t="Paused";
  else t="Press start when class is ready";
  st.textContent=t;st.className=cl;
  const r=$("reveal");
  if(S.phase==="revealed"){r.disabled=false;r.textContent="Next slime";r.classList.remove("ready")}
  else{r.textContent="Reveal";r.disabled=!(full()&&S.phase==="idle");r.classList.toggle("ready",full()&&S.phase==="idle")}
  const ob=$("bonus");ob.hidden=!(S.overtime&&full()&&S.phase==="idle");if(!ob.hidden){[...ob.querySelectorAll("i")].forEach((pip,i)=>{const lvl=i+1;pip.className=S.bump>=lvl?"got":(lvl===S.bump+1&&otLevel()<OT_MAX?"next":"");pip.style.setProperty("--f",lvl===S.bump+1?otFrac():S.bump>=lvl?1:0)})}
  const lv=S.mic?S.level:0,on=Math.round(lv/100*NB),th=Math.round(S.thresh/100*NB);
  [...meterEl.children].forEach((c,i)=>{c.className=(i<on?(lv>S.thresh?"over":"on"):"")+(i===th?" th":"")});
  $("smeterFill").style.width=lv+"%";$("smeterFill").classList.toggle("over",lv>S.thresh);$("snotch").style.left=`calc(${S.thresh}% - 1px)`;
  $("readout").textContent=`Quiet time so far: ${fmt(S.elapsed)} of ${fmt(need())}`+(S.elapsed>need()?` · ${(S.elapsed/need()).toFixed(2)}× · bonus ${S.bump}/${OT_MAX}`:"");
  $("playIcon").innerHTML=S.running?'<path d="M8 5v14M16 5v14"/>':'<path d="M7 5l12 7-12 7z"/>';
  $("playBtn").setAttribute("aria-label",S.running?"Pause timer":"Start timer");
  $("roTL").innerHTML=`<b>QUIET/SLIME</b>\nSPECIMENS ${String(new Set(S.found.filter(k=>!/[@+]/.test(k))).size).padStart(2,"0")}/${OBJECTS.length}\nVARIANTS ${S.found.filter(k=>k.includes("@")).length} · FUSIONS ${S.found.filter(k=>k.includes("+")).length}\nSTATE ${hold?"HOLD":moving?"ACCUMULATE":full()?"SATURATED":"IDLE"}`;
  $("roBR").textContent=`INPUT ${S.mic?(db<-89?"--":db.toFixed(1))+" DB":"OFF"}\nLIMIT ${S.thresh}\nCHARGE ${String(Math.round(p*100)).padStart(3,"0")}%`;
  $("roBL").textContent=`${S.bits===24?"FULL COLOR":S.bits===16?"RGB565":S.bits===8?"RGB332":S.bits+"-BIT"} · BAYER 4×4\nPIXEL ${S.pix} · FEEDBACK ${S.fbk}%`;
}
function updateMeterVis(){meterEl.hidden=!(S.mic&&S.showMeter);document.querySelector(".legend").style.visibility=meterEl.hidden?"hidden":"visible"}

// ---------- light ----------
// One cone light hangs above the slime and points down at it. Everything 3D is shaded by it.
function lightRig(cx,cy,R,heat){
  const x=cx,y=-H*.06,z=R*.6,tx_=cx,ty=cy+R*.35;let dx=tx_-x,dy=-(ty-y),dz=-z;const dl=Math.hypot(dx,dy,dz);dx/=dl;dy/=dl;dz/=dl;
  const flick=1+ENERGY*.35;
  return{x,y,z,d:[dx,dy,dz],cosIn:Math.cos(Math.atan(R*(1-.15*heat)/dl)),cosOut:Math.cos(Math.atan(R*(2.1-.5*heat)/dl)),amb:.2-.14*heat,int:(.9+1.1*heat)*flick,heat,floorY:cy+R*.74}
}
function drawLightCone(c,cx,cy,R,L,pal){
  const fy=L.floorY,top=0,beamTop=R*.14,beamBot=R*1.75;
  const g=c.createLinearGradient(0,top,0,fy+R*.2);const tint=mix(mix(WHITE,[255,236,200],L.heat*.6),pal[0],.18-.1*L.heat);
  g.addColorStop(0,css(tint,.18*L.int));g.addColorStop(.6,css(tint,.08*L.int));g.addColorStop(1,css(tint,.05*L.int));
  c.fillStyle=g;c.beginPath();c.moveTo(cx-beamTop,top);c.lineTo(cx+beamTop,top);c.lineTo(cx+beamBot,fy);c.lineTo(cx-beamBot,fy);c.closePath();c.fill();
  // soft edges
  c.fillStyle=css(tint,.06*L.int);c.beginPath();c.moveTo(cx-beamTop*1.4,top);c.lineTo(cx+beamTop*1.4,top);c.lineTo(cx+beamBot*1.25,fy);c.lineTo(cx-beamBot*1.25,fy);c.closePath();c.fill();
  // pool on the floor
  const pg=c.createRadialGradient(cx,fy,0,cx,fy,beamBot*1.1);pg.addColorStop(0,css(WHITE,.32*L.int*L.heat));pg.addColorStop(.25,css(tint,.28*L.int));pg.addColorStop(1,css(tint,0));
  c.save();c.translate(cx,fy);c.scale(1,.2);c.translate(-cx,-fy);c.fillStyle=pg;c.beginPath();c.arc(cx,fy,beamBot*1.1,0,Math.PI*2);c.fill();c.restore();
  // fixture
  c.fillStyle="#17181c";c.beginPath();c.moveTo(cx-R*.08,-2);c.lineTo(cx+R*.08,-2);c.lineTo(cx+R*.16,R*.1);c.lineTo(cx-R*.16,R*.1);c.closePath();c.fill();
  c.fillStyle=css(mix(WHITE,pal[0],.1),.95);c.fillRect(cx-R*.15,R*.1,R*.3,Math.max(2,R*.015));
  const hg=c.createRadialGradient(cx,R*.11,0,cx,R*.11,R*(.25+.35*L.heat));hg.addColorStop(0,css(WHITE,.35+.5*L.heat));hg.addColorStop(1,css(WHITE,0));c.fillStyle=hg;c.fillRect(cx-R*.6,-R*.4,R*1.2,R*1.1);
}

// ---------- WebGL jelly (raymarched, refractive, caustics) ----------
const FRAG=`
precision highp float;
uniform vec3 uLP,uLD;uniform float uFloor,uAir;uniform vec2 uCone;uniform vec2 uRes;uniform float uHeat,uT,uWob,uSq,uProg,uSeed,uZoom,uEnergy;uniform vec3 uC1,uC2,uC3;uniform vec4 uB0,uB1;uniform sampler2D uSil;
float hash(vec3 p){p=fract(p*.3183099+.1);p*=17.;return fract(p.x*p.y*p.z*(p.x+p.y+p.z));}
float noise(vec3 x){vec3 i=floor(x),f=fract(x);f=f*f*(3.-2.*f);
  return mix(mix(mix(hash(i),hash(i+vec3(1,0,0)),f.x),mix(hash(i+vec3(0,1,0)),hash(i+vec3(1,1,0)),f.x),f.y),
             mix(mix(hash(i+vec3(0,0,1)),hash(i+vec3(1,0,1)),f.x),mix(hash(i+vec3(0,1,1)),hash(i+vec3(1,1,1)),f.x),f.y),f.z);}
float fbm(vec3 p){float a=.5,s=0.;for(int i=0;i<4;i++){s+=a*noise(p);p=p*2.03+vec3(1.7,9.2,3.1);a*=.5;}return s;}
float smin(float a,float b,float k){float h=clamp(.5+.5*(b-a)/k,0.,1.);return mix(b,a,h)-k*h*(1.-h);}
float wv(vec3 n,vec3 d,float f,float sp,float ph){return sin(f*dot(n,normalize(d))+uT*sp+ph);}
float sdf(vec3 p){
  p.x/=1.+uSq;p.y/=1.-uSq;p.z/=1.+uSq*.5;
  float r=length(p);vec3 n=p/max(r,1e-4);
  // slow body sway: plane waves over the sphere's directions (no poles, no pinches)
  float d=.018*wv(n,vec3(1.,.3,.2),3.,.6,0.)+.012*wv(n,vec3(-.4,1.,.5),5.,-.8,1.)+.008*wv(n,vec3(.2,-.3,1.),4.,-.4,2.);
  d+=(fbm(p*1.5+vec3(0.,uT*.07,uSeed))-.5)*.09;
  d+=uWob*(.6*wv(n,vec3(1.,.1,.4),7.,14.,0.)+.4*wv(n,vec3(.1,1.,-.3),5.,-11.,1.));
  // sound: each band drives its own travelling ripple
  float s=uB0.x*wv(n,vec3(0.,1.,.2),2.5,1.5,0.)+uB0.y*wv(n,vec3(1.,.2,.3),3.5,2.2,1.3)+uB0.z*wv(n,vec3(-.6,.5,.6),4.5,2.9,2.6)
   +.6*(uB0.w*wv(n,vec3(.3,-.8,.5),6.,3.6,.4)+uB1.x*wv(n,vec3(.9,.6,-.2),8.,4.3,1.9)+uB1.y*wv(n,vec3(-.2,.4,1.),10.,5.,3.1));
  d+=.035*s+.01*(uB1.z+uB1.w)*sin(22.*p.y+uT*18.)*sin(17.*p.x-uT*13.)*sin(15.*p.z+uT*9.);
  float body=r-(1.+d);
  float flat_=-smin(-body,(p.y+.72),.14);
  return mix(flat_,body,uAir)*.72;
}
vec3 nrm(vec3 p){const vec2 k=vec2(1.,-1.)*.004;return normalize(k.xyy*sdf(p+k.xyy)+k.yyx*sdf(p+k.yyx)+k.yxy*sdf(p+k.yxy)+k.xxx*sdf(p+k.xxx));}
vec3 sat(vec3 c,float k){float l=dot(c,vec3(.299,.587,.114));return clamp(mix(vec3(l),c,k),0.,1.);}
float caus(vec3 x){float n1=fbm(x),n2=fbm(x*1.37+vec3(5.2,1.3,uT*.27));float r1=1.-abs(n1*2.-1.),r2=1.-abs(n2*2.-1.);return pow(r1,8.)+.8*pow(r2,10.);}
void main(){
  vec2 uv=(gl_FragCoord.xy/uRes)*2.-1.;
  vec3 ro=vec3(0.,0.,4.2),rd=normalize(vec3(uv*1.6*uZoom,-4.2));
  float t=2.4;bool hit=false;vec3 p;
  for(int i=0;i<70;i++){p=ro+rd*t;float d=sdf(p);if(d<.002){hit=true;break;}t+=d;if(t>6.5)break;}
  if(!hit){
    // light focused through the jelly onto the floor
    if(rd.y<0.){float tp=(-uFloor-ro.y)/rd.y;vec3 fp=ro+rd*tp;float rad=length(fp.xz*vec2(1.,1.6));
      if(rad<2.){float c=caus(vec3(fp.xz*2.4,uT*.35));float fall=smoothstep(2.,.5,rad);float a=clamp((c*fall*.75+fall*.1)*(.7+.7*uHeat)/(1.+3.*uAir),0.,1.);
        vec3 col=mix(uC1,vec3(1.),.45);gl_FragColor=vec4(col*a,a);return;}}
    gl_FragColor=vec4(0.);return;}
  vec3 n=nrm(p),v=-rd;float ndv=clamp(dot(n,v),0.,1.);
  // the actual fixture: a point light above the slime with a cone falloff
  vec3 toL=uLP-p;float dl=length(toL);vec3 L=toL/dl;
  float spot=smoothstep(uCone.y,uCone.x,dot(-L,uLD));float lint=spot*(.8+1.1*uHeat)*(9./(6.+dl*dl));
  float dif=max(dot(n,L),0.)*lint;
  float fres=.04+.96*pow(1.-ndv,5.);
  vec3 rr=refract(rd,n,.75);
  // estimate thickness by marching through the inside
  float tt=.03;for(int i=0;i<14;i++){float d=sdf(p+rr*tt);if(d>0.)break;tt+=max(-d,.05);}
  vec3 q=p+rr*tt*.5;
  float m1=fbm(q*2.1+vec3(uSeed,uT*.14,0.)),m2=fbm(q*3.2-vec3(0.,uT*.1,uSeed));
  vec3 body=mix(uC1,uC3,smoothstep(.46,.64,m1));body=mix(body,uC2,smoothstep(.55,.74,m2)*.75);
  body=sat(body,1.2);vec3 col=body*mix(1.15,.42,clamp(tt/1.9,0.,1.));
  // hidden object, bent by refraction
  vec2 su=vec2(.5)+vec2(1.,-1.)*(p.xy+rr.xy*.45)/1.15;float sil=texture2D(uSil,su).a;
  col=mix(col,col*.18,sil*.7*(1.-fres));
  // caustics from the overhead light swimming through the body
  vec3 tq=uLP-q;float lightIn=smoothstep(-.9,.95,q.y)*smoothstep(uCone.y,uCone.x,dot(-normalize(tq),uLD));float c=caus(vec3(q.xz*2.6+rr.xz*.5,uT*.32))+.5*caus(vec3(q.xy*2.+3.,uT*.26));
  col+=mix(uC1,vec3(1.),.4)*c*lightIn*(.55+.75*uHeat+uEnergy*1.);
  col*=.18+.75*dif+.06;
  col+=uC1*pow(1.-ndv,2.2)*.4;                      // subsurface rim
  col*=mix(.5,1.,smoothstep(-.78,.15,p.y));         // underside in shadow
  // glitter at depth
  vec3 gp=q*13.;vec3 id=floor(gp);float h=hash(id+uSeed);
  if(h>.92){float dd=length(fract(gp)-.5);float tw=.5+.5*sin(uT*(3.+h*8.)+h*40.);col+=mix(vec3(1.),uC2,.3)*smoothstep(.2,0.,dd)*tw*(1.+uB1.w*2.)*(.35+uProg*.65);}
  // reflections of what's really in the room: the fixture (small, very bright), its beam, the floor pool, a dark wall
  vec3 hh=normalize(L+v);float nh=max(dot(n,hh),0.);
  vec3 rf=reflect(rd,n);float rl=dot(rf,L);
  float disk=smoothstep(.9975,.9992,rl)*(2.2+2.*uHeat)*spot;              // mirror image of the lamp
  float glint=pow(nh,220.)*1.6*lint+pow(nh,28.)*.08*lint;                  // tight specular lobe around it
  float beam=smoothstep(.75,.97,rl)*.22*lint;                              // the cone of light, seen in reflection
  vec3 env=vec3(.012,.013,.016);
  if(rf.y<0.){float tp=(-uFloor-p.y)/rf.y;vec2 fp=(p+rf*tp).xz;env+=mix(uC1,vec3(1.),.4)*.25*smoothstep(1.8,.4,length(fp))*(.6+uHeat);}
  float sp=disk+glint;
  col=mix(col,env+vec3(beam),fres*.85)+(sp+beam*.3)*mix(.25,1.,fres+.35);
  col=1.-exp(-col*1.2);
  float al=clamp(.6+tt*.28+fres*.5+min(sp,1.),0.,1.);
  gl_FragColor=vec4(col*al,al);
}`;
const VERT=`attribute vec2 a;void main(){gl_Position=vec4(a,0.,1.);}`;
const GL=(()=>{try{
  const c=document.createElement("canvas");const gl=c.getContext("webgl",{premultipliedAlpha:true,preserveDrawingBuffer:true,antialias:false});if(!gl)return null;
  const sh=(t,s)=>{const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);if(!gl.getShaderParameter(o,gl.COMPILE_STATUS))throw new Error(gl.getShaderInfoLog(o));return o};
  const pr=gl.createProgram();gl.attachShader(pr,sh(gl.VERTEX_SHADER,VERT));gl.attachShader(pr,sh(gl.FRAGMENT_SHADER,FRAG));gl.linkProgram(pr);if(!gl.getProgramParameter(pr,gl.LINK_STATUS))throw new Error(gl.getProgramInfoLog(pr));gl.useProgram(pr);
  const b=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,-1,1,-1,-1,1,1,1]),gl.STATIC_DRAW);const loc=gl.getAttribLocation(pr,"a");gl.enableVertexAttribArray(loc);gl.vertexAttribPointer(loc,2,gl.FLOAT,false,0,0);
  const tex=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,tex);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.LINEAR);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MAG_FILTER,gl.LINEAR);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);
  const U={};for(const n of["uAir","uFloor","uLP","uLD","uCone","uHeat","uRes","uT","uWob","uSq","uProg","uSeed","uZoom","uEnergy","uC1","uC2","uC3","uB0","uB1","uSil"])U[n]=gl.getUniformLocation(pr,n);
  gl.uniform1i(U.uSil,0);gl.clearColor(0,0,0,0);
  let lost=false;c.addEventListener("webglcontextlost",e=>{e.preventDefault();lost=true});
  return{c,gl,U,tex,ok:()=>!lost};
}catch(e){console.warn("WebGL slime unavailable, using 2D:",e);return null}})();
let GL_SIDE=0;
function sizeGL(Rc){if(!GL)return;const s=Math.max(8,Math.ceil(Rc*3.2/S.pix));if(s!==GL_SIDE){GL_SIDE=s;GL.c.width=GL.c.height=s;GL.gl.viewport(0,0,s,s)}}
function drawSlimeGL(c,t,cx,cy,R,Rc,wob,sq,p,pal,cyRest){
  const{gl,U}=GL;sizeGL(Rc);
  const n=v=>v.map(x=>x/255);
  gl.uniform2f(U.uRes,GL_SIDE,GL_SIDE);gl.uniform1f(U.uT,t);gl.uniform1f(U.uWob,wob);gl.uniform1f(U.uSq,sq);gl.uniform1f(U.uProg,p);gl.uniform1f(U.uSeed,S.seed%97);
  gl.uniform1f(U.uZoom,Rc/R);const hAir=Math.max(0,(LCUR.floorY-(cy+R*.72))/R),air=Math.min(1,hAir*4);gl.uniform1f(U.uAir,air);gl.uniform1f(U.uFloor,(LCUR.floorY-cy)/R);{let lx=(LCUR.x-cx)/R,ly=(cy-LCUR.y)/R,lz=LCUR.z/R;const rest=(cyRest-LCUR.y)/R;ly=Math.max(ly,rest*.85);const dd=Math.hypot(lx,ly,lz),mn=rest*.9;if(dd<mn){lx*=mn/dd;ly*=mn/dd;lz*=mn/dd}gl.uniform3f(U.uLP,lx,ly,lz)}gl.uniform3f(U.uLD,LCUR.d[0],LCUR.d[1],LCUR.d[2]);gl.uniform2f(U.uCone,Math.cos(Math.acos(LCUR.cosIn)*.9),LCUR.cosOut);gl.uniform1f(U.uHeat,S.phase==='idle'?p:1);gl.uniform1f(U.uEnergy,ENERGY);
  gl.uniform3fv(U.uC1,n(pal[0]));gl.uniform3fv(U.uC2,n(pal[1]));gl.uniform3fv(U.uC3,n(pal[2]));
  gl.uniform4f(U.uB0,BANDS[0],BANDS[1],BANDS[2],BANDS[3]);gl.uniform4f(U.uB1,BANDS[4],BANDS[5],BANDS[6],BANDS[7]);
  tx.setTransform(1,0,0,1,0,0);tx.clearRect(0,0,24,24);render3D(tx,prize().mesh,12,12,9.4*prize().scale,t*.5,.35,{mono:"#000"});
  gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,GL.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,tiny);
  gl.clear(gl.COLOR_BUFFER_BIT);gl.drawArrays(gl.TRIANGLE_STRIP,0,4);
  const hS=Math.max(0,(LCUR.floorY-(cy+R*.72))/R);c.fillStyle=`rgba(0,0,0,${.5/(1+hS*1.8)})`;c.beginPath();c.ellipse(cx,LCUR.floorY-R*.01,R*.95*(1+sq)*(1+hS*.25),R*.09*(1+hS*.4),0,0,Math.PI*2);c.fill();
  c.drawImage(GL.c,cx-Rc*1.6,cy-Rc*1.6,Rc*3.2,Rc*3.2);
}

// ---------- slime ----------
function blobPath(c,cx,cy,R,t,wob,sq,ph=0){
  const N=120,floor=R*.7;c.beginPath();
  for(let i=0;i<N;i++){const a=i/N*Math.PI*2;
    let snd=0;for(let k=0;k<8;k++)snd+=BANDS[k]*Math.sin((k+2)*a+t*(1.5+k*.7)+k*1.3)*(k<3?1:.6);
    const r=R*(1+.04*Math.sin(3*a+t*1.3+ph)+.028*Math.sin(5*a-t*1.9+ph*2)+.012*Math.sin(11*a+t*3)+wob*(.6*Math.sin(7*a+t*14)+.4*Math.sin(4*a-t*11))+.06*snd);
    const x=cx+Math.cos(a)*r*(1+sq);let y=Math.sin(a)*r*(1-sq);if(y>floor)y=floor+(y-floor)*.2;i?c.lineTo(x,cy+y):c.moveTo(x,cy+y)}
  c.closePath();
}
const SPECKS=Array.from({length:60},(_,i)=>({a:Math.random()*Math.PI*2,r:Math.sqrt(Math.random())*.85,s:.6+Math.random()*1.4,p:Math.random()*6,k:i%3,b:i%8}));
function slimePal(){const sat=c=>{const m=Math.max(...c),n=Math.min(...c);return m?(m-n)/m*(.4+m/255):0};const w=[1,.8,.6],p=prize().pal.map((c,i)=>[c,sat(c)*w[i]]).sort((a,b)=>b[1]-a[1]).map(x=>x[0]);return p.map(c=>mix(c,mix(GREY,c.map(v=>v*.6),.3),S.holdAmt*.75))}

function drawBackdrop(c,t,cx,cy,R,pal){
  const base=mix([6,7,9],pal[0],.05);c.fillStyle=css(base);c.fillRect(0,0,W,H);
  // floor plane
  const fl=c.createLinearGradient(0,cy+R*.6,0,H);fl.addColorStop(0,css(mix(base,pal[1],.12)));fl.addColorStop(1,css(base));c.fillStyle=fl;c.fillRect(0,cy+R*.74,W,H);
  c.fillStyle=css(mix(pal[2],WHITE,.5),.06);const step=28;for(let y=step/2;y<cy+R*.7;y+=step)for(let x=step/2;x<W;x+=step)c.fillRect(x-1,y-1,2,2);
}
function drawDark(c,cx,cy,R,heat){
  const v=c.createRadialGradient(cx,cy,R*.9,cx,cy,Math.hypot(W,H)*.6);v.addColorStop(0,"rgba(0,0,0,0)");v.addColorStop(.35,`rgba(0,0,0,${.25+.45*heat})`);v.addColorStop(1,`rgba(0,0,0,${.45+.5*heat})`);c.fillStyle=v;c.fillRect(0,0,W,H);
}
function drawScope(c,t,pal){
  const y0=H*.92,amp=H*.04;c.strokeStyle=css(mix(pal[1],WHITE,.4),.4);c.lineWidth=1.5;c.beginPath();
  const n=160;for(let i=0;i<=n;i++){let v;if(wave)v=wave[Math.floor(i/n*(wave.length-1))]*4;else v=Math.sin(i*.31+t*3)*.05+Math.sin(i*.06-t*1.1)*.06;v=Math.max(-1,Math.min(1,v));const x=i/n*W,y=y0+v*amp;i?c.lineTo(x,y):c.moveTo(x,y)}c.stroke();
  // spectrum ticks
  const bw=W/48;for(let k=0;k<8;k++){const h=BANDS[k]*H*.08;if(h<1)continue;c.fillStyle=css(mix(pal[k%3],WHITE,.3),.5);c.fillRect(W/2+(k-4)*bw*1.4,y0-h-amp,bw,h)}
}

function drawSlime(c,t,cx,cy,R,wob,sq,p,pal){
  const[c1,c2,c3]=pal;
  c.fillStyle="rgba(0,0,0,.5)";c.beginPath();c.ellipse(cx,cy+R*.73,R*.95*(1+sq),R*.09,0,0,Math.PI*2);c.fill();
  blobPath(c,cx,cy,R,t,wob,sq);
  const gr=c.createRadialGradient(cx,cy-R*.85,R*.05,cx,cy-R*.1,R*1.55);
  gr.addColorStop(0,css(mix(c1,WHITE,.6)));gr.addColorStop(.3,css(c1));gr.addColorStop(.68,css(mix(c1,c2,.55)));gr.addColorStop(1,css(mix(c2,BLACK,.6)));
  c.fillStyle=gr;c.fill();
  c.save();blobPath(c,cx,cy,R,t,wob,sq);c.clip();
  c.lineCap="round";
  for(let k=0;k<5;k++){const col=k%2?c2:c3;c.strokeStyle=css(mix(col,WHITE,.15),.3);c.lineWidth=R*(.09+.05*(k%3));c.beginPath();const amp=.18+ENERGY*.25;
    for(let i=0;i<=40;i++){const u=i/40,x=cx-R*1.1+u*R*2.2,y=cy+R*(-.6+k*.3)+Math.sin(u*5+t*(.6+ENERGY)+k*1.7+S.seed)*R*amp+Math.sin(u*11-t*.4+k)*R*.05;i?c.lineTo(x,y):c.moveTo(x,y)}c.stroke()}
  tx.setTransform(1,0,0,1,0,0);tx.clearRect(0,0,24,24);render3D(tx,prize().mesh,12,12,9.4*prize().scale,t*.5,.35,{mono:css(mix(c2,BLACK,.7))});
  c.save();c.globalAlpha=.42;c.imageSmoothingEnabled=true;c.imageSmoothingQuality="high";const z=R*1.05;c.drawImage(tiny,cx-z/2,cy-z/2+R*.04,z,z);c.restore();
  // underside falls into shadow (light is above)
  const sh=c.createLinearGradient(0,cy-R*.2,0,cy+R*.75);sh.addColorStop(0,"rgba(0,0,0,0)");sh.addColorStop(1,"rgba(0,0,0,.45)");c.fillStyle=sh;c.fillRect(cx-R*1.3,cy-R*.2,R*2.6,R);
  const gc=[WHITE,mix(c2,WHITE,.5),mix(c3,WHITE,.4)];
  for(const s of SPECKS){const tw=Math.min(1,(.5+.5*Math.sin(t*s.s*2+s.p))*(1+BANDS[s.b]*2));const x=cx+Math.cos(s.a+t*.04)*s.r*R,y=cy+Math.sin(s.a+t*.04)*s.r*R;
    c.fillStyle=css(gc[s.k],tw*(.35+.5*p));const zz=Math.max(1,R*.016*(.6+tw));c.fillRect(x-zz,y-zz*.35,zz*2,zz*.7);c.fillRect(x-zz*.35,y-zz,zz*.7,zz*2)}
  c.restore();
  blobPath(c,cx,cy,R,t,wob,sq);c.lineWidth=Math.max(2,R*.02);c.strokeStyle=css(mix(c2,BLACK,.45),.8);c.stroke();
  // top-lit speculars
  c.fillStyle="rgba(255,255,255,.88)";c.beginPath();c.ellipse(cx,cy-R*.8,R*.26,R*.06,0,0,Math.PI*2);c.fill();
  c.fillStyle="rgba(255,255,255,.5)";c.beginPath();c.ellipse(cx+R*.36,cy-R*.66,R*.07,R*.03,.5,0,Math.PI*2);c.fill();
}

function slime(c,t,cx,cy,R,Rc,wob,sq,p,pal){if(GL&&GL.ok())drawSlimeGL(c,t,cx,cy,R,Rc,wob,sq,p,pal,H*.5);else{tx.clearRect(0,0,24,24);drawSlime(c,t,cx,cy,R,wob,sq,p,pal)}}

// ---------- gallery (found specimens on shelves behind the slime) ----------
const TIERC={uncommon:[127,209,255],rare:[255,211,77],legendary:[255,106,213],variant:[180,140,255]};
function tierColor(tier,t,k=0){if(tier==="fusion"){const h=(((t*60+(k||0)*40)%360)+360)%360/60,x=1-Math.abs(h%2-1),i=Math.min(5,Math.max(0,Math.floor(h)||0));const v=[[1,x,0],[x,1,0],[0,1,x],[0,x,1],[x,0,1],[1,0,x]][i];return v.map(q=>80+q*175)}return TIERC[tier]||null}
const SPARKS={variant:2,rare:3,legendary:5,fusion:5};
function galleryLayout(cx,cy,R){
  const list=S.found.filter(k=>k!==S.pendingKey),n=list.length;if(!n)return{items:[]};
  const rowsY=[H*.2,H*.47,cy+R*.62];let inner=R*1.3,zoneW=Math.max(0,cx-inner-16);let split=true;
  if(zoneW<70){split=false;zoneW=W-32}
  const zones=split?2:1,cap=n/(zones*rowsY.length);let slot=Math.min(H*.17,zoneW/Math.max(1,Math.ceil(cap)));slot=Math.max(22,slot);
  const perRow=Math.max(1,Math.floor(zoneW/slot+1e-6)),out=[];
  // stable slots: oldest sits nearest the slime, new finds go on the outside, nothing ever swaps sides
  for(let i=0;i<n;i++){const key=list[i];
    const z=split?i%2:0,j=split?Math.floor(i/2):i,row=j%rowsY.length,col=Math.floor(j/rowsY.length);if(col>=perRow)break;
    const x=split?(z===0?cx-inner-slot*(col+.5):cx+inner+slot*(col+.5)):16+slot*(col+.5);out.push({key,x,y:rowsY[row],s:slot,row,idx:i})}
  return{items:out,rowsY,slot,split,inner,zoneW}
}
// every shelf item eases toward its slot, so the wall reflows instead of snapping
const GA=new Map();let GSHELF=null,GHIT=[];
function stepGallery(cx,cy,R,dt){
  const G=galleryLayout(cx,cy,R),k=Math.min(1,dt*3),seen=new Set();
  for(const it of G.items){let st=GA.get(it.key);if(!st){st={x:it.x,y:it.y,s:it.s,a:0};GA.set(it.key,st)}
    st.x+=(it.x-st.x)*k;st.y+=(it.y-st.y)*k;st.s+=(it.s-st.s)*k;st.a=Math.min(1,st.a+dt*2.5);st.idx=it.idx;st.key=it.key;seen.add(it.key)}
  for(const key of[...GA.keys()])if(!seen.has(key))GA.delete(key);
  if(!GSHELF&&G.slot)GSHELF={slot:G.slot,inner:G.inner,zoneW:G.zoneW,rowsY:[...G.rowsY]};
  if(GSHELF&&G.slot){GSHELF.slot+=(G.slot-GSHELF.slot)*k;GSHELF.inner+=(G.inner-GSHELF.inner)*k;GSHELF.zoneW+=(G.zoneW-GSHELF.zoneW)*k;GSHELF.rowsY=GSHELF.rowsY.map((y,i)=>y+(G.rowsY[i]-y)*k);GSHELF.split=G.split}
  return G;
}
const shelfYaw=(idx,t)=>t*(.25+(idx%5)*.04)+idx*1.7;
// user spin: each specimen keeps its own extra yaw/pitch, with momentum after you let go
const SPIN=new Map();const spinOf=k=>{let s=SPIN.get(k);if(!s){s={y:0,p:0,v:0,vp:0};SPIN.set(k,s)}return s};
function stepSpin(dt){for(const[k,s]of SPIN){if(DRAG&&DRAG.key===k)continue;s.y+=s.v*dt;s.p+=s.vp*dt;const f=Math.pow(.12,dt);s.v*=f;s.vp*=f;s.p*=Math.pow(.5,dt)}}
function miniSpot(x,y,s){const v=[0,-1,-.25],n=Math.hypot(...v);return{x,y:y-s*.62,z:s*.25,d:v.map(q=>q/n),cosIn:Math.cos(.28),cosOut:Math.cos(.55),amb:.12,int:1.15}}
function sparkle(c,x,y,z,col,a){c.fillStyle=css(col,a);c.beginPath();c.moveTo(x,y-z*2);c.quadraticCurveTo(x,y,x+z*2,y);c.quadraticCurveTo(x,y,x,y+z*2);c.quadraticCurveTo(x,y,x-z*2,y);c.quadraticCurveTo(x,y,x,y-z*2);c.fill()}
function drawGallery(c,t,cx,cy,R,L,pal,hideKey){
  GHIT=[];if(!GSHELF||!GA.size)return;const G=GSHELF;
  c.fillStyle=css(mix([30,31,36],pal[0],.1));const th=Math.max(2,G.slot*.04);
  for(const y of G.rowsY){const py=y+G.slot*.42;if(G.split){c.fillRect(cx-G.inner-G.zoneW,py,G.zoneW,th);c.fillRect(cx+G.inner,py,G.zoneW,th)}else c.fillRect(16,py,G.zoneW,th)}
  const warm=[255,226,184];
  for(const st of GA.values()){const sp=spec(st.key);if(!sp)continue;
    if(st.key===hideKey){continue}
    GHIT.push(st);
    const b=BANDS[st.idx%8],s_=st.s,age=S.landT!=null&&st.key===S.lastNew?(t-S.landT)/.8:9,land=age<1?1-age:0;
    const tc=tierColor(sp.tier,t,st.idx),lightC=tc?mix(warm,tc,.55):warm;
    const fx=st.x,fy=st.y-s_*.62,shelfY=st.y+s_*.42;c.save();c.globalAlpha=st.a;
    const bg=c.createLinearGradient(0,fy,0,shelfY);bg.addColorStop(0,css(lightC,.22));bg.addColorStop(1,css(lightC,.04));c.fillStyle=bg;
    c.beginPath();c.moveTo(fx-s_*.05,fy);c.lineTo(fx+s_*.05,fy);c.lineTo(fx+s_*.38,shelfY);c.lineTo(fx-s_*.38,shelfY);c.closePath();c.fill();
    const pg=c.createRadialGradient(fx,shelfY,0,fx,shelfY,s_*.45);pg.addColorStop(0,css(lightC,.35));pg.addColorStop(1,css(lightC,0));
    c.save();c.translate(fx,shelfY);c.scale(1,.22);c.fillStyle=pg;c.beginPath();c.arc(0,0,s_*.45,0,Math.PI*2);c.fill();c.restore();
    c.fillStyle="#1b1c21";c.fillRect(fx-s_*.09,fy-s_*.05,s_*.18,s_*.05);c.fillStyle=css(lightC,.95);c.fillRect(fx-s_*.07,fy,s_*.14,Math.max(1,s_*.015));
    if(sp.tier==="legendary"||sp.tier==="fusion"){const hg=c.createRadialGradient(st.x,st.y,0,st.x,st.y,s_*.55);hg.addColorStop(0,css(tc,.22+.08*Math.sin(t*2+st.idx)));hg.addColorStop(1,css(tc,0));c.fillStyle=hg;c.fillRect(st.x-s_*.6,st.y-s_*.6,s_*1.2,s_*1.2)}
    const mini=miniSpot(fx,st.y,s_);const flare=land>0?Math.sin((1-land)*Math.PI):0;mini.int+=flare*1.4;
    if(flare>0){const hg=c.createRadialGradient(st.x,st.y,0,st.x,st.y,s_*.6);hg.addColorStop(0,css(WHITE,.35*flare));hg.addColorStop(1,css(WHITE,0));c.fillStyle=hg;c.fillRect(st.x-s_*.6,st.y-s_*.6,s_*1.2,s_*1.2)}
    c.fillStyle="rgba(0,0,0,.45)";c.beginPath();c.ellipse(st.x,shelfY,s_*.26,s_*.045,0,0,Math.PI*2);c.fill();
    const bounce=land>0?Math.sin((1-land)*Math.PI*3)*land:0,hover=st===HOVER?1:0;
    render3D(c,sp.mesh,st.x,st.y-b*s_*.12-Math.max(0,bounce)*s_*.2-hover*s_*.05,s_*.36*sp.scale*(1+b*.12+bounce*.15+hover*.1),shelfYaw(st.idx,t)+spinOf(st.key).y,.3+spinOf(st.key).p,{lw:.8,spot:mini,alpha:sp.alpha!=null?sp.alpha:1});
    if(tc){c.fillStyle=css(tc,.95);c.fillRect(st.x-s_*.14,shelfY+th*.5,s_*.28,Math.max(2,s_*.035))}
    const n=SPARKS[sp.tier]||0;for(let i=0;i<n;i++){const a=t*(.9+i*.13)+i*2.4+st.idx,rr=s_*(.3+.08*Math.sin(t*1.7+i)),tw=Math.max(0,Math.sin(t*3.1+i*1.9+st.idx));if(tw<.05)continue;sparkle(c,st.x+Math.cos(a)*rr,st.y+Math.sin(a)*rr*.75,Math.max(1,s_*.025)*(.5+tw),tierColor(sp.tier,t,i)||WHITE,.9*tw)}
    if(st.key===S.lastNew){c.strokeStyle=css(mix(pal[0],WHITE,.4),.6+.4*Math.sin(t*4));c.lineWidth=1.5;c.beginPath();c.ellipse(st.x,shelfY,s_*.36,s_*.07,0,0,Math.PI*2);c.stroke()}
    if(hover){c.strokeStyle=css(WHITE,.8);c.lineWidth=1.5;c.strokeRect(st.x-s_*.45,st.y-s_*.5,s_*.9,s_*.98)}
    c.restore();
  }
}
let HOVER=null;
function hitGallery(x,y){for(const st of GHIT){if(Math.abs(x-st.x)<st.s*.45&&y>st.y-st.s*.5&&y<st.y+st.s*.48)return st}return null}

// ---------- particles ----------
let drops=[],splats=[],debris=[],rings=[],shake=0,bloom=0;
function burst(cx,cy,R,pal){
  drops=[];for(let i=0;i<70;i++){const a=Math.random()*Math.PI*2,sp=R*(3+Math.random()*8);drops.push({x:cx+Math.cos(a)*R*.6,y:cy+Math.sin(a)*R*.5,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp-R*(3+Math.random()*4),r:R*(.03+Math.random()*.1),c:mix(pal[i%3],WHITE,Math.random()*.3),floor:cy+R*.72+Math.random()*R*.45})}
  debris=[];for(let i=0;i<90;i++){const a=-Math.PI/2+(Math.random()-.5)*2.6,sp=R*(4+Math.random()*8);debris.push({x:cx,y:cy,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,s:2+Math.random()*4,c:i%4?pal[i%3]:WHITE,rot:Math.random()*6,vr:(Math.random()-.5)*10,life:2.5+Math.random()*2})}
  rings=[0,.14,.3].map(d=>({t:-d}));shake=.6;bloom=1;
}
const easeOutElastic=x=>x===0?0:x===1?1:Math.pow(2,-9*x)*Math.sin((x*10-.75)*2*Math.PI/3)+1;
const reduce=matchMedia("(prefers-reduced-motion: reduce)").matches;
const CHIME_TIER={common:"common",uncommon:"uncommon",rare:"rare",legendary:"legendary",variant:"rare",fusion:"legendary"};

// ---------- render ----------
let lastF=performance.now(),T=0;
function frame(now){
  const dt=Math.min(.05,(now-lastF)/1000);lastF=now;T+=dt;S.phaseT+=dt;
  readBands(dt);stepSpin(dt);if(S.phase!=="revealed"&&S.phase!=="burst")STAGEOBJ=null;
  const p=progress(),hold=S.running&&S.loud;S.holdAmt+=((hold?1:0)-S.holdAmt)*Math.min(1,dt*4);
  // two cascaded low-pass filters = an S-shaped ease with no sudden start, for everything that changes between slimes
  const kS=Math.min(1,dt*5),palT=slimePal();if(!S.palA){S.palA=palT.map(c=>c.slice());S.palS=palT.map(c=>c.slice())}
  S.palA=S.palA.map((c,i)=>mix(c,palT[i],kS));S.palS=S.palS.map((c,i)=>mix(c,S.palA[i],kS));const pal=S.palS;
  const Rb=Math.min(W*.24,H*.3),Rc=Rb*1.16,Rt=Rb*(.86+.14*p+(S.phase==='idle'?.025*S.bump:0));if(S.Ra==null){S.Ra=Rt;S.Rs=Rt}S.Ra+=(Rt-S.Ra)*kS;S.Rs+=(S.Ra-S.Rs)*kS;const R=S.Rs,cx=W/2,cy=H*.5;
  const heatT=S.phase==='idle'||S.phase==='plop'?p:S.phase==='returning'?Math.max(0,1-S.phaseT/FLY):1;if(S.heatA==null){S.heatA=heatT;S.heatS=heatT}S.heatA+=(heatT-S.heatA)*kS;S.heatS+=(S.heatA-S.heatS)*kS;const heat=S.heatS,L=lightRig(cx,cy,R,heat);LCUR=L;
  stepGallery(cx,cy,R,dt);const hideKey=(S.phase==="burst"||S.phase==="revealed"||S.phase==="returning")?S.prizeKey:S.feed?S.feed.key:null;petTick(p,hold);
  ctx.setTransform(1/S.pix,0,0,1/S.pix,0,0);ctx.globalAlpha=1;ctx.globalCompositeOperation="source-over";
  let sx=0,sy=0;if(shake>0){sx=(Math.random()-.5)*shake*R*.1;sy=(Math.random()-.5)*shake*R*.1;shake=Math.max(0,shake-dt*2)}
  ctx.translate(sx,sy);
  drawBackdrop(ctx,T,cx,cy,R,pal);
  drawDark(ctx,cx,cy,R,heat);
  drawGallery(ctx,T,cx,cy,R,L,pal,hideKey);
  drawLightCone(ctx,cx,cy,R,L,pal);
  drawScope(ctx,T,pal);
  const fbT=reduce||S.phase==="plop"?0:Math.min(.9,S.fbk/100+(S.phase==="burst"?.1:0));S.fbS=S.fbS==null?fbT:S.fbS+(fbT-S.fbS)*Math.min(1,dt*(fbT<S.fbS?5:2));const fbAmt=S.fbS;
  if(fbAmt>.01){ctx.save();ctx.setTransform(1,0,0,1,0,0);ctx.globalCompositeOperation="lighten";ctx.globalAlpha=fbAmt;const z=S.phase==="idle"?1.006:1.015;ctx.drawImage(fb,(LW-LW*z)/2,(LH-LH*z)/2,LW*z,LH*z);ctx.restore()}

  if(S.phase==="idle"){
    const breathe=reduce?0:.01*Math.sin(T*1.6)*(S.running&&!hold?1:.4)+BANDS[0]*.03;
    S.gulp=Math.max(0,(S.gulp||0)-dt*1.2);const gq=S.gulp>0?.22*S.gulp*Math.sin((1-S.gulp)*20):0;
    slime(ctx,T,cx,cy,R,Rc,(hold?.005:0)+(full()?.003*Math.sin(T*4):0)+S.gulp*.02,breathe+gq,p,pal);
    drawFeed(ctx,cx,cy,R,dt,pal);
  }else if(S.phase==="charging"){
    const k=Math.min(1,S.phaseT/1.5),sq=Math.sin(S.phaseT*(8+k*28))*.11*k-.05*k;
    slime(ctx,T,cx,cy-R*.08*k,R*(1+.12*k),Rc,.012+.05*k,sq,1,pal);
    if(S.phaseT>=1.5){S.phase="burst";S.phaseT=0;burst(cx,cy,R,pal);squelch();setTimeout(()=>{SFX.pop();chime(CHIME_TIER[prize().tier])},250)}
  }
  for(const s of splats){s.a-=dt*(S.phase==='plop'?.7:.12);ctx.fillStyle=css(s.c,Math.max(0,s.a));ctx.beginPath();ctx.ellipse(s.x,s.y,s.rx,s.ry,0,0,Math.PI*2);ctx.fill()}
  splats=splats.filter(s=>s.a>0);
  if(S.phase==="plop"){
    // new slime drops in from above, squashes on impact, settles
    const k=S.phaseT,fall=.7;let x=cx,y,sq;
    if(k<fall){const u=k/fall,yu=u*u*(3-2*u)*.35+u*u*.65;// eased start, gravity finish
      y=cy-(1-yu)*(cy+R*1.4);x=cx+R*.9*Math.pow(1-u,1.3)*Math.cos(2*Math.PI*u*.75+Math.PI);sq=-.14*u}
    else{const q=k-fall;y=cy;sq=.28*Math.exp(-q*5.5)*Math.cos(q*15);
      if(!S.plopped){S.plopped=true;squelch();shake=.35;for(let i=0;i<18;i++){const a=Math.PI+Math.random()*Math.PI,sp=R*(2+Math.random()*4);drops.push({x:cx+Math.cos(a)*R*.8,y:cy+R*.6,vx:Math.cos(a)*sp*1.4,vy:-Math.abs(Math.sin(a))*sp,r:R*(.02+Math.random()*.05),c:mix(pal[i%3],WHITE,.2),floor:cy+R*.72+Math.random()*R*.3})}}}
    slime(ctx,T,x,y,R,Rc,0,sq,p,pal);
    if(k>1.8){S.phase="idle";S.phaseT=0}
  }
  if(S.phase==="returning"){
    const obj=spec(S.flyKey),st=GA.get(S.flyKey),P0=S.pose||{y:cy,sc:R*.95*obj.scale,yaw:T*.6,pitch:.32};
    const u=Math.min(1,S.phaseT/FLY),e=u<.5?4*u*u*u:1-Math.pow(-2*u+2,3)/2;
    const tx_=st?st.x:cx,ty_=st?st.y:-R,ts=st?st.s*.36*obj.scale:R*.2,idx=st?st.idx:0;
    const x=cx+(tx_-cx)*e,y=P0.y+(ty_-P0.y)*e-Math.sin(Math.PI*e)*R*.6,sc=P0.sc+(ts-P0.sc)*e;
    const yaw0=P0.yaw+spinOf(S.flyKey).y+(T-S.flyT0)*.6+e*Math.PI*4,yaw1=shelfYaw(idx,T)+spinOf(S.flyKey).y,yaw=yaw0+(yaw1-yaw0)*e,pitch=P0.pitch+(.3+spinOf(S.flyKey).p-P0.pitch)*e;
    const ra=1-e;
    if(ra>.01){ctx.save();ctx.translate(cx,cy);ctx.rotate(T*.2);for(let i=0;i<10;i++){const a0=i*2*Math.PI/10;const g=ctx.createRadialGradient(0,0,R*.3,0,0,Math.max(W,H)*.8);g.addColorStop(0,css(mix(pal[i%2],WHITE,.4),.26*ra));g.addColorStop(1,css(pal[i%2],0));ctx.fillStyle=g;ctx.beginPath();ctx.moveTo(0,0);ctx.arc(0,0,Math.max(W,H),a0,a0+Math.PI/10*.55);ctx.closePath();ctx.fill()}ctx.restore()}
    if(u<.95&&Math.random()<.8)debris.push({x,y,vx:(Math.random()-.5)*R*.6,vy:(Math.random()-.5)*R*.6,s:1.5+Math.random()*2.5,c:Math.random()<.5?WHITE:pal[Math.floor(Math.random()*3)],rot:Math.random()*6,vr:(Math.random()-.5)*10,life:.7});
    S.flyPose=[x,y,sc,yaw];render3D(ctx,obj.mesh,x,y,sc,yaw,pitch,{lw:1+(.8-1)*e,spot:L,spot2:miniSpot(x,y,st?st.s:R),mix:e,alpha:obj.alpha});
    if(u>=1){S.landT=T;SFX.land();if(st)for(let i=0;i<14;i++){const a=Math.random()*Math.PI*2,sp=st.s*(1+Math.random()*2);debris.push({x:st.x,y:st.y,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,s:1.5+Math.random()*2,c:WHITE,rot:0,vr:5,life:.6})}
      S.flyKey=null;newSlime();S.phase="plop";S.phaseT=0;S.plopped=false;SFX.settle()}
  }
  if(S.phase==="burst"||S.phase==="revealed"){
    const k=S.phaseT,obj=prize(),ra=Math.min(1,k*2),big=obj.tier==="legendary"||obj.tier==="fusion";
    ctx.save();ctx.translate(cx,cy);ctx.rotate(T*.2);const nr=big?20:obj.tier==="rare"||obj.tier==="variant"?14:10;
    for(let i=0;i<nr;i++){const a0=i*2*Math.PI/nr;const g=ctx.createRadialGradient(0,0,R*.3,0,0,Math.max(W,H)*.8);g.addColorStop(0,css(mix(pal[i%2],WHITE,.4),.26*ra));g.addColorStop(1,css(pal[i%2],0));ctx.fillStyle=g;ctx.beginPath();ctx.moveTo(0,0);ctx.arc(0,0,Math.max(W,H),a0,a0+Math.PI/nr*.55);ctx.closePath();ctx.fill()}ctx.restore();
    for(const rg of rings){rg.t+=dt;if(rg.t>0&&rg.t<1.4){ctx.strokeStyle=css(mix(pal[2],WHITE,.5),1-rg.t/1.4);ctx.lineWidth=Math.max(1,3*(1.4-rg.t));ctx.beginPath();ctx.arc(cx,cy,R*(.3+rg.t*2.1),0,Math.PI*2);ctx.stroke()}}
    const sc=(reduce?1:easeOutElastic(Math.min(1,k/1.1)))*obj.scale*(1+BANDS[1]*.08),bob=Math.sin(T*2)*R*.04-BANDS[0]*R*.08,yaw=(reduce?0:(1-Math.min(1,k/1))*Math.PI*4)+T*.6,pitch=.32+Math.sin(T*.9)*.08;
    ctx.fillStyle="rgba(0,0,0,.5)";ctx.beginPath();ctx.ellipse(cx,cy+R*.95,R*.6*sc,R*.08*sc,0,0,Math.PI*2);ctx.fill();
    const us=spinOf(S.prizeKey),yawU=yaw+us.y,pitchU=pitch+us.p;render3D(ctx,obj.mesh,cx,cy+bob,R*.95*sc,yawU,pitchU,{lw:1,spot:L,alpha:obj.alpha});S.pose={y:cy+bob,sc:R*.95*sc,yaw:yawU-us.y,pitch:pitchU-us.p};STAGEOBJ={x:cx,y:cy+bob,r:R*.95*sc};
    if(S.phase==="burst"&&k>.6){S.phase="revealed";showCard(obj);petReveal(obj)}
  }
  for(const d of drops){d.vy+=R*14*dt;d.x+=d.vx*dt;d.y+=d.vy*dt;d.vx*=.99;
    if(d.y>d.floor&&d.vy>0){splats.push({x:d.x,y:d.floor,rx:d.r*2.4,ry:d.r*.6,c:mix(d.c,BLACK,.2),a:.95});d.dead=true;continue}
    const sp=Math.hypot(d.vx,d.vy),st=Math.min(2.4,1+sp/(R*10));ctx.save();ctx.translate(d.x,d.y);ctx.rotate(Math.atan2(d.vy,d.vx));
    const g=ctx.createRadialGradient(-d.r*.3,-d.r*.3,0,0,0,d.r*st);g.addColorStop(0,css(mix(d.c,WHITE,.5)));g.addColorStop(1,css(d.c));ctx.fillStyle=g;ctx.beginPath();ctx.ellipse(0,0,d.r*st,d.r/Math.sqrt(st),0,0,Math.PI*2);ctx.fill();ctx.restore()}
  drops=drops.filter(d=>!d.dead&&d.x>-50&&d.x<W+50);
  for(const b of debris){b.vy+=R*5*dt;b.vx*=.985;b.vy*=.985;b.x+=b.vx*dt;b.y+=b.vy*dt;b.rot+=b.vr*dt;b.life-=dt;ctx.save();ctx.translate(b.x,b.y);ctx.rotate(b.rot);ctx.scale(1,Math.cos(b.rot*1.7));ctx.fillStyle=css(b.c,Math.min(1,b.life));ctx.fillRect(-b.s,-b.s*.5,b.s*2,b.s);ctx.restore()}
  debris=debris.filter(b=>b.life>0&&b.y<H+40);
  if(bloom>0){ctx.fillStyle=`rgba(255,255,255,${bloom*.55})`;ctx.fillRect(-20,-20,W+40,H+40);bloom=Math.max(0,bloom-dt*3.5)}

  drawPet(ctx,T,pal);
  drawInspect(T,dt);
  fbx.globalCompositeOperation="copy";fbx.drawImage(lo,0,0);
  rowShift.fill(0);
  const gl=reduce?0:(S.phase==="charging"?Math.min(1,S.phaseT/1.5)*.25:0)+shake*.35;
  if(gl>.02){let y=0;while(y<LH){const h=1+(Math.random()*5|0);if(Math.random()<gl*.3){const s=((Math.random()-.5)*gl*LW*.05)|0;for(let k=y;k<Math.min(LH,y+h);k++)rowShift[k]=s}y+=h}}
  quantize(ctx.getImageData(0,0,LW,LH),img,LW,LH,S.bits,rowShift);
  out.putImageData(img,0,0);
  if(window.__trace){const f=GA.get(window.__traceKey);window.__trace.push({ph:S.phase,t:+T.toFixed(3),R:+R.toFixed(2),heat:+heat.toFixed(3),fb:+fbAmt.toFixed(3),pal:pal[0].map(v=>v|0).join(','),it:f?[+f.x.toFixed(1),+f.y.toFixed(1),+f.s.toFixed(1)]:null,pose:S.pose?+S.pose.sc.toFixed(1):null,fly:S.phase==='returning'&&S.flyPose?S.flyPose.map(v=>+v.toFixed(2)):null,shelf:f?[+f.x.toFixed(1),+f.y.toFixed(1),+(f.s*.36*spec(window.__traceKey).scale).toFixed(2),+shelfYaw(f.idx,T).toFixed(2)]:null})}
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);

function showCard(sp){
  const base=OBJECTS.find(o=>o.id===sp.key.split(/[@+]/)[0]),idx=OBJECTS.indexOf(base)+1;
  $("cardRar").textContent=`No. ${String(idx).padStart(2,"0")}${sp.tier==="variant"?"v":sp.tier==="fusion"?"×":""} · ${sp.label} · ${sp.size}`;$("cardName").textContent=sp.name;$("cardCap").textContent=sp.cap+(S.bump?` · Quiet bonus: ${OT_LABEL[S.bump]}`:"");const tc=tierColor(sp.tier,T);$("cardRar").style.background=tc?css(tc):"";$("card").classList.add("show");
  if(!S.found.includes(sp.key)){S.found.push(sp.key);store.set("found3",S.found);FOUNDAT[sp.key]=Date.now();store.set("foundAt",FOUNDAT);S.pendingKey=sp.key}S.lastNew=sp.key;
}
function doReveal(){
  if(S.phase==="revealed"){nextSlime();return}
  if(!(full()&&S.phase==="idle"))return;
  ac();S.phase="charging";S.phaseT=0;SFX.swell();
}
const FLY=1.1;let LCUR=null;const FOUNDAT=store.get("foundAt",{});
function newSlime(){S.elapsed=0;S.bump=0;store.set("bump",0);S.prizeKey=pickPrize();S.seed=Math.random()*1000;store.set("prize4",S.prizeKey);store.set("seed3",S.seed);applyAccent();store.set("elapsed",0)}
function nextSlime(instant){
  $("card").classList.remove("show");rings=[];if(instant)S.pendingKey=null;
  if(!instant&&S.phase==="revealed"&&!reduce){S.flyKey=S.prizeKey;S.flyT0=T;S.pendingKey=null;S.phase="returning";S.phaseT=0;SFX.whoosh();renderHud();return}
  if(S.phase==="returning"||S.phase==="plop"){S.flyKey=null;S.pendingKey=null;if(S.phase==="returning")newSlime();S.phase="idle";S.phaseT=0;renderHud();return}
  S.phase="idle";S.phaseT=0;S.flyKey=null;drops=[];debris=[];newSlime();renderHud();
}

// ---------- inspect a shelf specimen ----------
const IN={key:null,drag:0,yaw:0,pitch:.3,vx:0};const icv=$("icv"),ix=icv.getContext("2d",{willReadFrequently:true});
function openInspect(key){IN.key=key;IN.yaw=0;IN.pitch=.3;fillInspect();if(!$("inspect").open)$("inspect").showModal()}
function fillInspect(){const sp=spec(IN.key);if(!sp)return;fillInspectActions(sp);const base=OBJECTS.find(o=>o.id===IN.key.split(/[@+]/)[0]),idx=OBJECTS.indexOf(base)+1;
  $("iRar").textContent=sp.label;const tc=tierColor(sp.tier,T);$("iRar").style.background=tc?css(tc):"";
  $("iName").textContent=sp.name;$("iCap").textContent=sp.cap;const at=FOUNDAT[IN.key];
  $("iMeta").textContent=`No. ${String(idx).padStart(2,"0")} · ${sp.size} · ${at?"Found "+new Date(at).toLocaleDateString(undefined,{month:"short",day:"numeric",year:"numeric"}):"Found earlier"} · ${S.found.indexOf(IN.key)+1} of ${S.found.length}`}
function stepInspect(d){const i=S.found.indexOf(IN.key);if(i<0)return;IN.key=S.found[(i+d+S.found.length)%S.found.length];fillInspect()}
function drawInspect(t,dt){if(!$("inspect").open||!IN.key)return;const sp=spec(IN.key);if(!sp)return;const N=icv.width;
  if(!IN.drag){IN.yaw+=dt*.6+IN.vx;IN.vx*=.92}
  ix.setTransform(1,0,0,1,0,0);const g=ix.createRadialGradient(N/2,N*.35,0,N/2,N/2,N*.75);g.addColorStop(0,"#23252c");g.addColorStop(1,"#08090a");ix.fillStyle=g;ix.fillRect(0,0,N,N);
  const tc=tierColor(sp.tier,t);if(tc){const h=ix.createRadialGradient(N/2,N/2,0,N/2,N/2,N*.45);h.addColorStop(0,css(tc,.25));h.addColorStop(1,css(tc,0));ix.fillStyle=h;ix.fillRect(0,0,N,N)}
  ix.fillStyle="rgba(0,0,0,.5)";ix.beginPath();ix.ellipse(N/2,N*.86,N*.28,N*.04,0,0,Math.PI*2);ix.fill();
  const sp_={x:N/2,y:-N*.1,z:N*.3,d:(()=>{const v=[0,-1,-.3],n=Math.hypot(...v);return v.map(q=>q/n)})(),cosIn:Math.cos(.35),cosOut:Math.cos(.75),amb:.22,int:1.1};
  render3D(ix,sp.mesh,N/2,N/2,N*.36*sp.scale,IN.yaw,IN.pitch,{lw:1,spot:sp_,alpha:sp.alpha});
  const n=SPARKS[sp.tier]||0;for(let i=0;i<n*2;i++){const a=t*(.6+i*.09)+i*1.3,rr=N*(.38+.04*Math.sin(t*1.5+i)),tw=Math.max(0,Math.sin(t*2.7+i*1.7));if(tw>.05)sparkle(ix,N/2+Math.cos(a)*rr,N/2+Math.sin(a)*rr*.8,N*.008*(.5+tw),tierColor(sp.tier,t,i)||WHITE,.9*tw)}
  const im=ix.createImageData(N,N);quantize(ix.getImageData(0,0,N,N),im,N,N,S.bits);ix.putImageData(im,0,0);
}
icv.addEventListener("pointerdown",e=>{IN.drag=1;IN.px=e.clientX;IN.py=e.clientY;IN.vx=0;icv.setPointerCapture(e.pointerId)});
icv.addEventListener("pointermove",e=>{if(!IN.drag)return;const dx=e.clientX-IN.px,dy=e.clientY-IN.py;IN.px=e.clientX;IN.py=e.clientY;IN.yaw+=dx*.012;IN.vx=dx*.004;IN.pitch=Math.max(-.6,Math.min(1.2,IN.pitch+dy*.01))});
icv.addEventListener("pointerup",()=>{IN.drag=0});icv.addEventListener("pointercancel",()=>{IN.drag=0});
bindInspectActions();
$("iPrev").onclick=()=>stepInspect(-1);$("iNext").onclick=()=>stepInspect(1);$("iClose").onclick=()=>$("inspect").close();
$("inspect").addEventListener("keydown",e=>{if(e.key==="ArrowLeft")stepInspect(-1);else if(e.key==="ArrowRight")stepInspect(1)});
const stageXY=e=>{const r=cv.getBoundingClientRect();return[e.clientX-r.left,e.clientY-r.top]};
let DRAG=null,STAGEOBJ=null;
function grabAt(x,y){if(PETPOS&&S.pet&&Math.hypot(x-PETPOS.x,y-PETPOS.y)<PETPOS.r)return{key:S.pet,stage:true,pet:true};if(STAGEOBJ&&Math.hypot(x-STAGEOBJ.x,y-STAGEOBJ.y)<STAGEOBJ.r*.9)return{key:S.prizeKey,stage:true};const st=hitGallery(x,y);return st?{key:st.key,stage:false,st}:null}
cv.addEventListener("pointerdown",e=>{const[x,y]=stageXY(e);const g=grabAt(x,y);if(!g)return;DRAG={...g,x0:x,y0:y,px:x,py:y,pt:performance.now(),moved:0};const s=spinOf(g.key);s.v=0;s.vp=0;cv.setPointerCapture(e.pointerId);cv.style.cursor="grabbing"});
cv.addEventListener("pointermove",e=>{const[x,y]=stageXY(e);
  if(DRAG){const dx=x-DRAG.px,dy=y-DRAG.py,now=performance.now(),dtm=Math.max(.008,(now-DRAG.pt)/1000);DRAG.px=x;DRAG.py=y;DRAG.pt=now;DRAG.moved+=Math.abs(dx)+Math.abs(dy);
    const k=DRAG.stage?.011:.03,s=spinOf(DRAG.key);s.y+=dx*k;s.p=Math.max(-.7,Math.min(.9,s.p+dy*k*.6));s.v=s.v*.5+(dx*k/dtm)*.5;s.vp=0;return}
  HOVER=hitGallery(x,y);cv.style.cursor=grabAt(x,y)?"grab":""});
const endDrag=e=>{if(!DRAG)return;const d=DRAG;DRAG=null;cv.style.cursor="";if(performance.now()-d.pt>90)spinOf(d.key).v=0;if(d.moved<5&&d.pet)petSay(pick(PET.poke),true);else if(d.moved<5&&!d.stage)openInspect(d.key)};
cv.addEventListener("pointerup",endDrag);cv.addEventListener("pointercancel",endDrag);
cv.addEventListener("pointerleave",()=>{if(!DRAG){HOVER=null;cv.style.cursor=""}});


// ---------- specimen index ----------
const THUMB=new Map();
function thumb(key,N,silhouette){const ck=key+"|"+N+"|"+S.bits+"|"+(silhouette?1:0);if(THUMB.has(ck))return THUMB.get(ck);
  const sp=spec(key);const c=document.createElement("canvas");c.width=c.height=N;const x=c.getContext("2d",{willReadFrequently:true});
  x.fillStyle="#0d0e11";x.fillRect(0,0,N,N);
  if(silhouette)render3D(x,sp.mesh,N/2,N/2,N*.36*sp.scale,.7,.3,{lw:.6,mono:"#26272d"});
  else{const tc=tierColor(sp.tier,1.3);if(tc){const h=x.createRadialGradient(N/2,N/2,0,N/2,N/2,N*.5);h.addColorStop(0,css(tc,.22));h.addColorStop(1,css(tc,0));x.fillStyle=h;x.fillRect(0,0,N,N)}
    render3D(x,sp.mesh,N/2,N/2,N*.36*sp.scale,.7,.3,{lw:.6,alpha:sp.alpha})}
  const im=x.createImageData(N,N);quantize(x.getImageData(0,0,N,N),im,N,N,S.bits);x.putImageData(im,0,0);
  const url=c;THUMB.set(ck,url);return url}
const cloneThumb=src=>{const c=document.createElement("canvas");c.width=src.width;c.height=src.height;c.getContext("2d").drawImage(src,0,0);return c};
const VAR_TOTAL=OBJECTS.length*VARIANTS.length,FUS_TOTAL=OBJECTS.length*(OBJECTS.length-1);
const rarityOdds=o=>{const O=odds();return O.w[o.r]/OBJECTS.filter(x=>x.r===o.r).length*(1-O.variant-O.fusion)};// plain form
let IXTAB="base";
function openIndex(){renderIndex();if(!$("index").open)$("index").showModal()}
function renderIndex(){
  const got=new Set(S.found),nb=OBJECTS.filter(o=>got.has(o.id)).length,nv=S.found.filter(k=>k.includes("@")).length,nf=S.found.filter(k=>k.includes("+")).length;
  $("ixSum").textContent=`${nb}/${OBJECTS.length} specimens · ${nv}/${VAR_TOTAL} variants · ${nf}/${FUS_TOTAL} fusions`;
  $("ixBar").style.width=(100*(nb+nv+nf)/(OBJECTS.length+VAR_TOTAL+FUS_TOTAL)).toFixed(2)+"%";
  document.querySelectorAll(".ix-tab").forEach(b=>b.setAttribute("aria-selected",String(b.dataset.tab===IXTAB)));
  const body=$("ixBody");body.textContent="";body.scrollTop=0;
  const card=(key,no,name,sub,found,tier)=>{const b=document.createElement(found?"button":"div");b.className="ix-card"+(found?" got":"");if(found){b.type="button";b.onclick=()=>openInspect(key);b.setAttribute("aria-label","Review "+name)}
    b.append(cloneThumb(thumb(key,64,!found)));const tc=tierColor(tier,1.3);if(tc){const tg=document.createElement("span");tg.className="ix-tag";tg.style.background=css(tc);b.append(tg)}
    const n1=document.createElement("span");n1.className="ix-no";n1.textContent=no;const n2=document.createElement("span");n2.className="ix-nm";n2.textContent=found?name:"???";const n3=document.createElement("span");n3.className="ix-odds";n3.textContent=sub;b.append(n1,n2,n3);return b};
  if(IXTAB==="base"){const g=document.createElement("div");g.className="ix-grid";
    OBJECTS.forEach((o,i)=>g.append(card(o.id,`No. ${String(i+1).padStart(2,"0")} · ${RAR[o.r].label}`,o.name,got.has(o.id)?o.size:`${rarityOdds(o).toFixed(1)}% per slime`,got.has(o.id),o.r)));body.append(g)}
  else if(IXTAB==="var"){const p=document.createElement("p");p.className="ix-note";p.textContent=`Each specimen comes in ${VARIANTS.length} variants. About 23% of slimes hold a variant instead of the plain version. Click a found variant to review it.`;body.append(p);
    const tb=document.createElement("table");tb.className="ix-table";const hr=document.createElement("tr");const h0=document.createElement("th");h0.textContent="Specimen";hr.append(h0);
    for(const v of VARIANTS){const h=document.createElement("th");h.textContent=v.name;hr.append(h)}const th=document.createElement("thead");th.append(hr);tb.append(th);const tbody=document.createElement("tbody");
    OBJECTS.forEach((o,i)=>{const tr=document.createElement("tr");const td0=document.createElement("td");td0.textContent=`${String(i+1).padStart(2,"0")} ${got.has(o.id)||S.found.some(k=>k.startsWith(o.id+"@"))?o.name:"???"}`;tr.append(td0);
      for(const v of VARIANTS){const k=o.id+"@"+v.id,td=document.createElement("td");if(got.has(k)){const c=cloneThumb(thumb(k,40,false));c.title=spec(k).name;c.onclick=()=>openInspect(k);td.append(c)}else{const d=document.createElement("span");d.className="ix-dot";d.title="Not found yet";td.append(d)}tr.append(td)}tbody.append(tr)});
    tb.append(tbody);const wrap=document.createElement("div");wrap.style.overflowX="auto";wrap.append(tb);body.append(wrap)}
  else if(IXTAB==="fus"){const p=document.createElement("p");p.className="ix-note";p.textContent=`Any two specimens can fuse, and order matters: the first one is the base and the second gets stuck on. That's ${FUS_TOTAL.toLocaleString()} possible fusions. About 7% of slimes hold one.`;body.append(p);
    const fs=S.found.filter(k=>k.includes("+"));const g=document.createElement("div");g.className="ix-grid";
    fs.forEach(k=>{const sp=spec(k);g.append(card(k,sp.label.replace("Fusion · ",""),sp.name,sp.cap,true,"fusion"))});
    const left=Math.min(12,FUS_TOTAL-fs.length);for(let i=0;i<left;i++){const d=document.createElement("div");d.className="ix-card";const q=document.createElement("div");q.style.cssText="aspect-ratio:1;display:grid;place-items:center;font-size:40px;font-weight:800;color:#26272d;background:#0d0e11";q.textContent="?";d.append(q);const n=document.createElement("span");n.className="ix-nm";n.textContent="??? × ???";d.append(n);g.append(d)}
    body.append(g);if(!fs.length){const q=document.createElement("p");q.className="ix-note";q.style.marginTop="12px";q.textContent="No fusions yet.";body.append(q)}}
  else{const p=document.createElement("p");p.className="ix-note";p.innerHTML="";const O=odds(),pc=v=>(v*100).toFixed(0)+"%";const lines=[["Rare luck",S.luck?S.luck+" / 100 (set in teacher settings)":"Off (set in teacher settings)"],["",""],["Rarity of the base specimen",""],...Object.entries(RAR).map(([k,v])=>[v.label,`${O.w[k].toFixed(1)}% · ${OBJECTS.filter(o=>o.r===k).length} specimens`]),["",""],["Plain specimen",pc(1-O.variant-O.fusion)],["Variant (one of "+VARIANTS.length+")",pc(O.variant)],["Fusion",pc(O.fusion)],["",""],["Repeats","A slime prefers specimens you haven't found yet in its rarity tier."],["Recycling","Feeding a trophy to the slime re-rolls it to at least one tier above that trophy."]];
    const tb=document.createElement("table");tb.className="ix-table";tb.style.maxWidth="560px";for(const[a,b]of lines){const tr=document.createElement("tr");const x=document.createElement("td");x.textContent=a;const y=document.createElement("td");y.style.textAlign="left";y.textContent=b;if(!a&&!b){x.style.borderTop="0";y.style.borderTop="0";x.innerHTML="&nbsp;"}tr.append(x,y);tb.append(tr)}body.append(tb)}
}
document.querySelectorAll(".ix-tab").forEach(b=>b.onclick=()=>{IXTAB=b.dataset.tab;renderIndex()});
$("indexBtn").onclick=openIndex;$("ixClose").onclick=()=>$("index").close();
$("inspect").addEventListener("close",()=>{if($("index").open)renderIndex()});

// ---------- overtime bonus ----------
function bumpRarity(lv){S.bump=lv;store.set("bump",lv);const cur=spec(S.prizeKey);
  if(RANK[cur.tier]<lv){S.prizeKey=pickPrize(lv);store.set("prize4",S.prizeKey);applyAccent();S.gulp=1;squelch()}
  SFX.bonus();
  petSay(lv>=OT_MAX?"Maximum rarity! It's a Fusion in there now.":"Rarity up! Now "+OT_LABEL[lv]+".",true)}

// ---------- recycling ----------
function canRecycle(){return S.phase==="idle"&&!S.feed&&S.found.length>0}
function recycle(key){const st=GA.get(key),sp=spec(key);if(!sp||!canRecycle())return false;
  S.feed={key,t:0,from:st?{x:st.x,y:st.y,s:st.s*.36*sp.scale}:{x:W*.1,y:H*.3,s:30},yaw:st?shelfYaw(st.idx,T)+spinOf(key).y:0};
  SFX.sink();return true}
function drawFeed(c,cx,cy,R,dt,pal){if(!S.feed)return;const f=S.feed,sp=spec(f.key);f.t+=dt;const u=Math.min(1,f.t/.9),e=u*u*(3-2*u);
  const x=f.from.x+(cx-f.from.x)*e,y=f.from.y+(cy-f.from.y)*e-Math.sin(Math.PI*e)*R*.5,sc=f.from.s*(1-e*.85);
  if(Math.random()<.7)debris.push({x,y,vx:(Math.random()-.5)*R*.5,vy:(Math.random()-.5)*R*.5,s:1.5+Math.random()*2,c:pal[Math.floor(Math.random()*3)],rot:0,vr:6,life:.5});
  render3D(c,sp.mesh,x,y,sc,f.yaw+e*Math.PI*6,.3,{lw:.8,alpha:sp.alpha});if(u>=1)finishFeed()}
function finishFeed(){const f=S.feed;S.feed=null;const sp=spec(f.key),min=Math.min(4,RANK[sp.tier]+1);
  S.found=S.found.filter(k=>k!==f.key);store.set("found3",S.found);delete FOUNDAT[f.key];store.set("foundAt",FOUNDAT);if(S.pet===f.key){S.pet=null;store.set("pet",null);$("petBubble").hidden=true}
  S.prizeKey=pickPrize(min);S.seed=Math.random()*1000;store.set("prize4",S.prizeKey);store.set("seed3",S.seed);applyAccent();
  S.gulp=1;squelch();setTimeout(()=>chime(CHIME_TIER[spec(S.prizeKey).tier]),200);
  petSay(pick(PET.recycle).replace("{item}",sp.name),true);renderHud()}

// ---------- pet ----------
const PET={idle:["{name} is watching the bar. No pressure. Some pressure.","Every quiet minute makes the slime glow brighter.","Deep breath. Back to the work.","{name} has seen many slimes. This one looks promising.","Quiet hands, busy brains.","Stuck? Reread the question. {name} does that too.","The slime can hear you thinking. It likes it.","One problem at a time. That's how {name} got on this shelf.","Focus mode: on. Snacks: later.","Something good is in there. Probably.","Nice work so far. Keep the streak going.","{name} is not judging. {name} is cheering, quietly.","Finish this part, then check it once.","The wall has room for more trophies.","Your future self says thanks for focusing.","Big ideas need quiet rooms.","{name} believes in you. {name} also believes in naps, but later.","Eyes on your own work. {name} is keeping watch.","Halfway through a hard part is still progress.","Done early? Check your work. {name} would."],
  loud:["Shh. The slime is shy.","Too loud! {name} is hiding.","Indoor voices. The bar stopped.","The slime paused. Let's get it moving again.","{name} can't hear itself think."],
  q25:["A quarter of the way there."],q50:["Halfway. {name} is impressed."],q75:["Almost there. Stay with it."],full:["Bar's full. Your teacher has the button.","You did it. Now we wait for the big reveal."],
  reveal:["Ooh. A {item}.","{item}! {name} approves.","A {item}. Did not see that coming."],rare:["A {tier} find! {name} is a little jealous.","{tier}! That's going on the good shelf."],
  recycle:["{item} went into the slime. Bold move.","Goodbye, {item}. You will become something better.","{name} watched that. Respect."],poke:["Hi.","{name} is busy being encouraging.","Back to work, please.","{name} says: you've got this."]};
const pick=a=>a[Math.floor(Math.random()*a.length)];
let petNext=0,petHideAt=0,petLast=0,petMilestone=-1,petHold=0,PETPOS=null;
function petSay(line,force){if(!S.pet||!spec(S.pet))return;const now=performance.now();if(!force&&now-petLast<6000)return;petLast=now;
  const b=$("petBubble");b.textContent=line.replace(/\{name\}/g,spec(S.pet).name);b.hidden=false;requestAnimationFrame(()=>b.classList.add("show"));petHideAt=now+5500;
  SFX.pip()}
function petReveal(obj){const big=RANK[obj.tier]>=2;const tier=obj.tier==="fusion"?"Fusion":obj.tier==="variant"?"Variant":RAR[obj.tier].label;
  setTimeout(()=>petSay(pick(big?PET.rare:PET.reveal).replace("{item}",obj.name).replace("{tier}",tier),true),900)}
function petTick(p,hold){if(!S.pet)return;const now=performance.now(),b=$("petBubble");
  if(petHideAt&&now>petHideAt){b.classList.remove("show");petHideAt=0;setTimeout(()=>{if(!petHideAt)b.hidden=true},350)}
  if(S.phase==="idle"&&p===0)petMilestone=0;
  if(S.phase==="idle"&&S.running){const m=p>=1?4:p>=.75?3:p>=.5?2:p>=.25?1:0;if(m>petMilestone){if(petMilestone>=0)petSay(pick(PET[["","q25","q50","q75","full"][m]]),true);petMilestone=m}}
  if(S.phase==="idle"&&full()&&petMilestone<4){petSay(pick(PET.full),true);petMilestone=4}
  if(hold&&!petHold){petHold=1;petSay(pick(PET.loud))}if(!hold)petHold=0;
  if(S.chat>0&&S.running&&!hold&&S.phase==="idle"){if(!petNext)petNext=now+(S.chat===2?20000:45000)*(.6+Math.random()*.8);if(now>petNext){petNext=0;petSay(pick(PET.idle))}}}
function drawPet(c,t,pal){if(!S.pet)return;const sp=spec(S.pet);if(!sp){S.pet=null;return}
  const sz=Math.min(H*.12,96),x=Math.max(sz*.9,W*.075),base=H*.79,y=base-Math.abs(Math.sin(t*2.2))*sz*.08-ENERGY*sz*.1;PETPOS={x,y,r:sz*.6};
  c.save();c.fillStyle="rgba(0,0,0,.45)";c.beginPath();c.ellipse(x,base+sz*.42,sz*.4,sz*.07,0,0,Math.PI*2);c.fill();c.restore();
  const g=c.createRadialGradient(x,y,0,x,y,sz*.8);g.addColorStop(0,css(mix(pal[0],WHITE,.5),.18));g.addColorStop(1,css(pal[0],0));c.fillStyle=g;c.fillRect(x-sz,y-sz,sz*2,sz*2);
  render3D(c,sp.mesh,x,y,sz*.42*sp.scale,t*.7+spinOf(S.pet).y+Math.sin(t*1.3)*.3,.3+spinOf(S.pet).p,{lw:.8,alpha:sp.alpha});
  const b=$("petBubble");if(!b.hidden){b.style.left=(x-14)+"px";b.style.bottom=(H-y+sz*.55)+"px"}}
const UPG=["Uncommon or better","Rare or better","Legendary or better","a Fusion","a Fusion"];
function fillInspectActions(sp){$("iPet").textContent=S.pet===IN.key?"Remove as pet":"Make this my pet";$("iRecycle").textContent="Recycle into the slime";$("iRecycle").disabled=!canRecycle();
  $("iHint").textContent=canRecycle()?"Recycling removes it from your collection and upgrades what's inside the current slime to "+UPG[RANK[sp.tier]]+".":"Recycling works while a slime is waiting to be filled."}
function bindInspectActions(){
  $("iPet").onclick=()=>{if(S.pet===IN.key){S.pet=null;$("petBubble").hidden=true}else{S.pet=IN.key;petMilestone=-1;setTimeout(()=>petSay("Hi. I'm {name}. Let's focus.",true),300)}store.set("pet",S.pet);fillInspect()};
  let recArm=0;$("iRecycle").onclick=()=>{if(Date.now()-recArm>3000){recArm=Date.now();$("iRecycle").textContent="Click again to recycle";return}recArm=0;if(recycle(IN.key))$("inspect").close()}}

// click the dimmed area outside a panel to close it
for(const id of["settings","inspect","index"]){const d=$(id);d.addEventListener("click",e=>{if(e.target!==d)return;const r=d.getBoundingClientRect();if(e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom)d.close()})}

// ---------- controls ----------
function togglePlay(){if(S.phase!=="idle"||full())return;S.running=!S.running;ac();renderHud()}
$("playBtn").onclick=togglePlay;$("reveal").onclick=doReveal;$("gearBtn").onclick=()=>$("settings").showModal();
$("fsBtn").onclick=()=>{try{const r=document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen();r&&r.catch&&r.catch(()=>{})}catch(e){}};
function setSoundIcon(){$("soundIcon").innerHTML=S.sound?'<path d="M4 10v4h4l5 4V6L8 10z"/><path d="M16 9a4 4 0 0 1 0 6"/>':'<path d="M4 10v4h4l5 4V6L8 10z"/><path d="M16 9l5 6M21 9l-5 6"/>';$("soundBtn").setAttribute("aria-label",S.sound?"Sound on":"Sound off")}
$("soundBtn").onclick=()=>{S.sound=!S.sound;store.set("sound",S.sound);setSoundIcon()};setSoundIcon();
$("mins").value=S.mins;$("mins").oninput=e=>{const v=parseFloat(e.target.value);if(v>0){S.mins=v;store.set("mins",v);if(full()&&S.phase==="idle")S.elapsed=need();renderHud()}};
const bindRange=(id,key,sk,lab,after)=>{$(id).value=S[key];$(lab).textContent=S[key];$(id).oninput=e=>{S[key]=+e.target.value;$(lab).textContent=S[key];store.set(sk,S[key]);after&&after()}};
bindRange("thresh","thresh","thresh","threshVal");bindRange("grace","grace","grace","graceVal");bindRange("pix","pix","pix3","pixVal",resize);bindRange("fbk","fbk","fbk3","fbkVal");bindRange("react","react","react","reactVal");bindRange("luck","luck","luck","luckVal",()=>{if($("index").open)renderIndex()});$("chat").value=String(S.chat);$("chat").onchange=e=>{S.chat=+e.target.value;store.set("chat",S.chat);petNext=0};
$("bits").value=String(S.bits);$("bits").onchange=e=>{S.bits=+e.target.value;store.set("bits8",S.bits)};
$("overtime").checked=S.overtime;$("overtime").onchange=e=>{S.overtime=e.target.checked;store.set("overtime",S.overtime);if(!S.overtime&&full()){S.elapsed=Math.min(S.elapsed,need());S.running=false}renderHud()};
$("showMeter").checked=S.showMeter;$("showMeter").onchange=e=>{S.showMeter=e.target.checked;store.set("showMeter",S.showMeter);updateMeterVis()};
$("micBtn").onclick=startMic;
$("resetBtn").onclick=()=>{S.elapsed=0;S.running=false;if(S.phase!=="idle")nextSlime(true);store.set("elapsed",0);renderHud()};
$("unlockBtn").onclick=()=>{if(S.phase!=="idle")nextSlime(true);S.elapsed=need();onFull();renderHud()};
let clearArmed=0;$("clearBtn").onclick=e=>{if(Date.now()-clearArmed<3000){S.found=[];S.lastNew=null;store.set("found3",[]);e.target.textContent="Collection cleared";clearArmed=0}else{clearArmed=Date.now();e.target.textContent="Click again to clear"}setTimeout(()=>{e.target.textContent="Clear collection"},3000)};
addEventListener("keydown",e=>{if($("settings").open||$("inspect").open||$("index").open||e.target.closest("input,button,select"))return;
  if(e.code==="Space"){e.preventDefault();togglePlay()}else if(e.key==="r"||e.key==="R"){if(S.phase==="idle")doReveal()}else if(e.key==="n"||e.key==="N"){if(S.phase==="revealed")nextSlime()}else if(e.key==="s"||e.key==="S")$("settings").showModal();else if(e.key==="i"||e.key==="I")openIndex()});
if(full())S.elapsed=need();
renderHud();updateMeterVis();
window.__qs=S;window.SFX_TEST=k=>{if(k==="chime")SFX.chime("rare");else SFX[k]()};window.__objs=OBJECTS;window.__r3=render3D;window.__spec=spec;window.__gal=()=>GHIT.map(s=>[s.key,s.x,s.y]);
})();

</script>
</body>
</html>
