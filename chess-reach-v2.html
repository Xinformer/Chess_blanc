<!DOCTYPE html>
<html lang="hi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>मोहरा पहुँच विश्लेषक</title>
<style>
:root{--bg:#faf9f6;--fg:#1f1f1f;--muted:#666;--card:#fff;--lt:#f0d9b5;--dk:#b58863;--bd:#ddd;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17171a;--fg:#eee;--muted:#aaa;--card:#222226;--bd:#38383d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#17171a;--fg:#eee;--muted:#aaa;--card:#222226;--bd:#38383d;color-scheme:dark}
html,body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif}
main{max-width:500px;margin:0 auto;padding:12px}
h1{font-size:1.2rem;margin:4px 0 10px}
#board{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));width:100%;box-sizing:border-box;border:2px solid var(--bd);touch-action:manipulation}
.c{position:relative;display:flex;align-items:center;justify-content:center;aspect-ratio:1/1;min-width:0;overflow:hidden;font-size:min(8.5vw,40px);cursor:pointer;user-select:none}
.c.l{background:var(--lt)}.c.d{background:var(--dk)}
.ov{position:absolute;inset:0}
.pc{position:relative;z-index:2;line-height:1}
.pc.w{color:#fff;text-shadow:0 0 2px #000,0 0 2px #000,0 0 1px #000}
.pc.b{color:#111;text-shadow:0 0 1px #fff}
.n{position:absolute;right:2px;bottom:0;font-size:.7rem;font-weight:700;z-index:3;color:#111}
#board.fl{transform:rotate(180deg)}#board.fl .c>:not(.dot){transform:rotate(180deg)}
.dot{position:absolute;left:50%;top:50%;width:26%;height:26%;transform:translate(-50%,-50%);border-radius:50%;background:#fff;border:2px solid #111;box-sizing:border-box;z-index:4}
.cap{box-shadow:inset 0 0 0 3px #e11d48;z-index:1}
.sel{box-shadow:inset 0 0 0 4px #facc15}
.card{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:10px;margin-top:10px;font-size:.9rem}
.row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
input[type=range]{flex:1;min-width:120px}
.sw{display:inline-block;width:18px;height:18px;border-radius:4px;text-align:center;font-size:.7rem;line-height:18px;color:#111;font-weight:700}
input[type=text]{width:100%;box-sizing:border-box;padding:6px;border:1px solid var(--bd);border-radius:6px;background:var(--bg);color:var(--fg);font-size:.8rem}
button{padding:6px 10px;border:1px solid var(--bd);border-radius:6px;background:var(--bg);color:var(--fg);cursor:pointer}
.m{color:var(--muted)}
</style></head><body><main>
<h1>♟ मोहरा पहुँच विश्लेषक</h1>
<div id="board"></div>
<div class="card">
<div class="row"><b>चालें: <span id="nv">4</span></b><input id="rg" type="range" min="2" max="7" value="4"></div>
<div id="leg" class="row" style="margin-top:6px"></div>
</div>
<div class="row" style="margin-top:10px"><select id="sd" style="flex:1.3;padding:6px"><option value="1">⚪ सफ़ेद मोहरे</option><option value="0">⚫ काले मोहरे</option></select><button id="un" style="flex:1">↩ पहले</button><button id="re" style="flex:1">↪ बाद में</button><button id="rs" style="flex:1">🔄 रीस्टार्ट</button></div>
<div class="card" id="pr" style="display:none"></div>
<div class="card row"><label><input type="checkbox" id="vs" checked> कंप्यूटर के साथ खेलें</label><select id="lv"><option value="0" selected>बहुत आसान</option><option value="1">आसान</option><option value="2">मध्यम</option><option value="3">कठिन</option></select><label><input type="checkbox" id="sn" checked> 🔊 आव़ाज़</label></div>
<div class="card" id="st"></div>
<div class="card" id="info"><span class="m">किसी भी मोहरे पर टैप करें।</span></div>
<div class="card" id="th"></div>
<div class="card" id="mv"></div>
<div class="card">
<div class="m" style="margin-bottom:4px">स्थिति (FEN) बदलें:</div>
<input id="fen" type="text">
<div class="row" style="margin-top:6px"><button id="ap">लागू करें</button></div>
</div>
</main>
<script>
const START="rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR";
const G={k:"♚\uFE0E",q:"♛\uFE0E",r:"♜\uFE0E",b:"♝\uFE0E",n:"♞\uFE0E",p:"♟\uFE0E"};
const NAME={k:"राजा",q:"वज़ीर",r:"हाथी",b:"ऊँट",n:"घोड़ा",p:"प्यादा"};
let B=[],sel=-1,N=4,turn=true,msg="",ptgt=-1,M=[],R=[],tm=0,AC=null,pend=null;
function showPromo(){const e=document.getElementById("pr");e.style.display="block";e.innerHTML="<b>प्यादा किस मोहरे में बदलें?</b><div class='row' style='margin-top:6px'>"+["q","r","b","n"].map(t=>`<button data-p="${t}" style="font-size:1.6rem">${G[t]}<div style="font-size:.7rem">${NAME[t]}</div></button>`).join("")+"</div>"}
document.getElementById("pr").addEventListener("click",e=>{const b=e.target.closest("button");if(!b||!pend)return;const x=pend;pend=null;document.getElementById("pr").style.display="none";doMove(x.f,x.t,true,b.dataset.p)});
const VAL={p:100,n:320,b:330,r:500,q:900,k:0};
const vsOn=()=>document.getElementById("vs").checked;
const mine=()=>document.getElementById("sd").value==="1";
function snd(k){if(!document.getElementById("sn").checked)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain(),n=AC.currentTime,f={m:300,c:200,k:700,e:150,u:400}[k]||300;o.type=(k==="c"||k==="e")?"sawtooth":"triangle";o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(f/2,n+.12);g.gain.setValueAtTime(.2,n);g.gain.exponentialRampToValueAtTime(.001,n+(k==="e"?.5:.14));o.connect(g);g.connect(AC.destination);o.start(n);o.stop(n+.55)}catch(e){}}
function apply(b,f,t){const nb=b.slice(),p=nb[f];nb[t]=(p.t==="p"&&(t<8||t>55))?{t:"q",w:p.w}:p;nb[f]=null;return nb}
function gen(b,w){const o=[];for(let i=0;i<64;i++){const p=b[i];if(p&&p.w===w)for(const t of targets(i,p,b))if(!chk(apply(b,i,t),w))o.push([i,t])}return o}
function ev(b){let s=0;for(let i=0;i<64;i++){const p=b[i];if(!p)continue;const r=Math.floor(i/8),c=i%8;let v=VAL[p.t]+(p.t==="p"?(p.w?6-r:r-1)*8:0)+((p.t!=="k"&&p.t!=="r")?(7-Math.abs(3.5-c)-Math.abs(3.5-r))*3:0);s+=p.w?v:-v}return s}
function srch(b,d,a,be,w,ply){if(d===0)return ev(b);const m=gen(b,w);if(!m.length)return chk(b,w)?(w?-99999+ply:99999-ply):0;
m.sort((x,y)=>(b[y[1]]?VAL[b[y[1]].t]:0)-(b[x[1]]?VAL[b[x[1]].t]:0));
if(w){let v=-1e9;for(const x of m){v=Math.max(v,srch(apply(b,x[0],x[1]),d-1,a,be,false,ply+1));a=Math.max(a,v);if(a>=be)break}return v}
let v=1e9;for(const x of m){v=Math.min(v,srch(apply(b,x[0],x[1]),d-1,a,be,true,ply+1));be=Math.min(be,v);if(a>=be)break}return v}
function cpu(){if(turn===mine()||!vsOn())return;const lv=+document.getElementById("lv").value,m=gen(B,!mine());if(!m.length)return;
if(lv===0){const x=m[Math.floor(Math.random()*m.length)];doMove(x[0],x[1],false);return}
m.sort((x,y)=>(B[y[1]]?VAL[B[y[1]].t]:0)-(B[x[1]]?VAL[B[x[1]].t]:0));
let best=m[0],bv=-1e9;const cw=!mine();for(const x of m){const v=srch(apply(B,x[0],x[1]),lv-1,-1e9,1e9,!cw,1),sc=(cw?v:-v)+Math.random()*(lv===1?150:3);if(sc>bv){bv=sc;best=x}}
doMove(best[0],best[1],false)}
function doMove(f,t,k,pr){const p=B[f],cap=!!B[t],mt=G[p.t]+sq(f)+(cap?"×":"→")+sq(t);H.push({b:B.slice(),t:turn});B[t]=p;B[f]=null;if(p.t==="p"&&(t<8||t>55))B[t]={t:pr||"q",w:p.w};M.push({w:p.w,s:mt+(chk(B,!p.w)?"+":"")});R.length=0;turn=!turn;sel=k?t:-1;ptgt=-1;
const s=status(),end=/चेकमेट|स्टेलमेट/.test(s);snd(end?"e":chk(B,turn)?"k":cap?"c":"m");
const go=vsOn()&&turn!==mine()&&!end;if(go)msg="कंप्यूटर सोच रहा है…";render();if(go)tm=setTimeout(cpu,80)}
function threats(w){const o=[];for(let i=0;i<64;i++){const p=B[i];if(p&&p.w!==w)for(const t of targets(i,p,B))if(B[t]&&B[t].w===w)o.push({from:i,to:t})}return o}
function atk(b,t,w){const r=Math.floor(t/8),c=t%8;for(let i=0;i<64;i++){const p=b[i];if(!p||p.w!==w)continue;
if(p.t==="p"){const d=w?-1:1,pr=Math.floor(i/8),pc=i%8;if(pr+d===r&&Math.abs(pc-c)===1)return true}
else if(targets(i,p,b).includes(t))return true}return false}
function chk(b,w){const k=b.findIndex(p=>p&&p.t==="k"&&p.w===w);return k>=0&&atk(b,k,!w)}
function legal(from){const p=B[from];return targets(from,p,B).filter(t=>{const b=B.slice();b[t]=p;b[from]=null;return !chk(b,p.w)})}
function status(){let any=false;for(let i=0;i<64;i++)if(B[i]&&B[i].w===turn&&legal(i).length){any=true;break}
const c=chk(B,turn);
if(!any)return c?`♚ चेकमेट! ${turn?"काला":"सफ़ेद"} जीता।`:"स्टेलमेट: बराबरी।";
return (c?"⚠ चेक! ":"")+(turn?"सफ़ेद":"काले")+" की बारी"}
const sq=i=>"abcdefgh"[i%8]+(8-Math.floor(i/8));
function parse(f){const rows=f.trim().split(" ")[0].split("/");if(rows.length!==8)return false;const nb=[];
for(const r of rows){let c=0;for(const ch of r){if(/\d/.test(ch)){for(let j=0;j<+ch;j++)nb.push(null);c+=+ch}else if(/[kqrbnpKQRBNP]/.test(ch)){nb.push({t:ch.toLowerCase(),w:ch<"a"});c++}else return false}if(c!==8)return false}
B=nb;turn=f.trim().split(/\s+/)[1]!=="b";return true}
function targets(s,p,o){const r=Math.floor(s/8),c=s%8,out=[];
const add=(rr,cc)=>{if(rr<0||rr>7||cc<0||cc>7)return 0;const t=rr*8+cc,x=o[t];if(x&&x.w===p.w)return 0;out.push(t);return x?0:1};
if(p.t==="n"){[[1,2],[2,1],[-1,2],[-2,1],[1,-2],[2,-1],[-1,-2],[-2,-1]].forEach(d=>add(r+d[0],c+d[1]))}
else if(p.t==="k"){for(let a=-1;a<=1;a++)for(let b=-1;b<=1;b++)if(a||b)add(r+a,c+b)}
else if(p.t==="p"){const d=p.w?-1:1,st=p.w?6:1,f=(r+d)*8+c;
if(r+d>=0&&r+d<=7){if(!o[f]){out.push(f);if(r===st&&!o[f+d*8])out.push(f+d*8)}
[-1,1].forEach(e=>{const cc=c+e;if(cc>=0&&cc<8){const t=(r+d)*8+cc;if(o[t]&&o[t].w!==p.w)out.push(t)}})}}
else{const D=[];if(p.t!=="b")D.push([1,0],[-1,0],[0,1],[0,-1]);if(p.t!=="r")D.push([1,1],[1,-1],[-1,1],[-1,-1]);
for(const d of D){let a=r+d[0],b=c+d[1];while(add(a,b)){a+=d[0];b+=d[1]}}}
return out}
function analyze(from){const p=B[from],o=B.slice();o[from]=null;const dist=new Map([[from,0]]);const par=new Map();let fr=[from];const caps=[];
for(let k=1;k<=N;k++){const nx=[];for(const s of fr)for(const t of targets(s,p,o).filter(t=>{const b=o.slice();b[t]=p;return !chk(b,p.w)}))if(!dist.has(t)){dist.set(t,k);par.set(t,s);nx.push(t);if(o[t])caps.push({t,k})}fr=nx}
return{dist,caps,par}}
const hue=k=>130+(k-1)*21;
function render(){document.getElementById("st").innerHTML=`<b>${status()}</b>`+(msg?`<div class="m">${msg}</div>`:"");msg="";{let n=1;const mv=M.map((m,i)=>{const s=m.w?`${n}. ${m.s}`:(i===0?`${n}… ${m.s}`:m.s);if(!m.w)n++;return s}).join("  ");document.getElementById("mv").innerHTML=`<b>चालों की सूची (${M.length})</b><div style="max-height:110px;overflow:auto;margin-top:4px">${mv||"<span class='m'>अभी कोई चाल नहीं।</span>"}</div>`}const bd=document.getElementById("board");let res=sel>=0?analyze(sel):null;let h="";
let pth=new Set();if(res&&ptgt>=0&&res.dist.has(ptgt)){let x=ptgt;while(x!==sel){pth.add(x);x=res.par.get(x)}}
const me=sel>=0?B[sel].w:turn,th=threats(me),tset=new Set(th.map(x=>x.to));
document.getElementById("th").innerHTML=`<b>${me?"सफ़ेद":"काले"} मोहरों पर दुश्मन का ख़तरा</b><div class="m"><span style="color:#dc2626">लाल</span> = हमले में, <span style="color:#16a34a">हरा</span> = सुरक्षित</div>`+(th.length?"<ul style='margin:6px 0 0;padding-left:18px'>"+th.map(x=>`<li>दुश्मन ${NAME[B[x.from].t]} (${sq(x.from)}) → आपका ${NAME[B[x.to].t]} (${sq(x.to)}) मार सकता है</li>`).join("")+"</ul>":"<div>कोई मोहरा हमले में नहीं।</div>");
for(let i=0;i<64;i++){const r=Math.floor(i/8),c=i%8,p=B[i];let ov="",num="",cls="c "+((r+c)%2?"d":"l");
if(res&&res.dist.has(i)&&i!==sel){const k=res.dist.get(i);ov=`<div class="ov" style="background:hsla(${hue(k)},70%,50%,.6)"></div>`;num=`<span class="n">${k}</span>`+(pth.has(i)?`<span class="dot"></span>`:"");if(p)ov+=`<div class="ov cap"></div>`}
if(p&&p.w===me)ov+=`<div class="ov" style="${tset.has(i)?"background:rgba(220,38,38,.4);box-shadow:inset 0 0 0 3px #dc2626":"box-shadow:inset 0 0 0 2px #16a34a"}"></div>`;
if(i===sel)ov+=`<div class="ov sel"></div>`;
h+=`<div class="${cls}" data-i="${i}">${ov}${p?`<span class="pc ${p.w?"w":"b"}">${G[p.t]}</span>`:""}${num}</div>`}
bd.innerHTML=h;bd.classList.toggle("fl",vsOn()&&!mine());
const lg=document.getElementById("leg");let l="";for(let k=1;k<=N;k++)l+=`<span class="sw" style="background:hsl(${hue(k)},70%,50%)">${k}</span>`;
lg.innerHTML=l+`<span class="m">= न्यूनतम चालें</span>`;
const inf=document.getElementById("info");
if(!res){inf.innerHTML='<span class="m">किसी भी मोहरे पर टैप करें।</span>';return}
const p=B[sel];let t=`<b>${p.w?"सफ़ेद":"काला"} ${NAME[p.t]} (${sq(sel)})</b><br>${N} चालों में <b>${res.dist.size-1}</b> खानों तक पहुँच, <b>${res.caps.length}</b> दुश्मन मोहरे मारे जा सकते हैं।`;
if(res.caps.length){t+="<ul style='margin:6px 0 0;padding-left:18px'>"+res.caps.map(x=>`<li>${NAME[B[x.t].t]} (${sq(x.t)}): ${x.k} चाल में</li>`).join("")+"</ul>"}
t+=`<div class="m" style="margin-top:6px">मोहरा चलाने के लिए नंबर 1 वाले खाने पर टैप करें। रास्ता देखने के लिए नंबर 2 या उससे ज़्यादा वाले खाने पर टैप करें (सफ़ेद बिंदु = सबसे छोटा रास्ता)। विश्लेषण में मोहरा अकेला चलता है, पर राजा की सुरक्षा (check) गिनी गई है।</div>`;
inf.innerHTML=t}
const H=[];
document.getElementById("board").addEventListener("click",e=>{const c=e.target.closest(".c");if(!c)return;const i=+c.dataset.i;pend=null;document.getElementById("pr").style.display="none";
if(sel>=0&&i!==sel&&analyze(sel).dist.get(i)===1){const p=B[sel];
if(vsOn()&&p.w!==mine()){msg="यह कंप्यूटर का मोहरा है, वह खुद चलेगा।";render();return}
if(p.w!==turn){msg="अभी "+(turn?"सफ़ेद":"काले")+" की बारी है।";render();return}
if(!legal(sel).includes(i)){msg="यह चाल नहीं चल सकती: राजा खतरे में पड़ेगा।";render();return}
if(p.t==="p"&&(i<8||i>55)){pend={f:sel,t:i};showPromo();return}doMove(sel,i,true);return}
if(sel>=0&&i!==sel){const d=analyze(sel).dist.get(i);if(d>=2&&ptgt!==i){ptgt=i;render();return}}
sel=(B[i]&&i!==sel)?i:-1;ptgt=-1;render()});
document.getElementById("un").onclick=()=>{clearTimeout(tm);const k=vsOn()&&turn===mine()?2:1;for(let j=0;j<k&&H.length;j++){const h=H.pop();R.push({b:B,t:turn,m:M.pop()});B=h.b;turn=h.t}sel=-1;ptgt=-1;snd("u");if(vsOn()&&turn!==mine()){msg="कंप्यूटर सोच रहा है…";render();tm=setTimeout(cpu,80)}else render()};
document.getElementById("re").onclick=()=>{const k=vsOn()&&R.length>1?2:1;for(let j=0;j<k&&R.length;j++){const e=R.pop();H.push({b:B,t:turn});B=e.b;turn=e.t;M.push(e.m)}sel=-1;ptgt=-1;snd("u");render()};
document.getElementById("rg").addEventListener("input",e=>{N=+e.target.value;document.getElementById("nv").textContent=N;render()});
const fe=document.getElementById("fen");
document.getElementById("ap").onclick=()=>{if(parse(fe.value)){H.length=R.length=M.length=0;sel=-1;render()}else fe.value="गलत FEN"};
document.getElementById("rs").onclick=()=>{H.length=R.length=M.length=0;clearTimeout(tm);fe.value=START;parse(START);sel=-1;ptgt=-1;pend=null;document.getElementById("pr").style.display="none";if(vsOn()&&turn!==mine()){msg="कंप्यूटर सोच रहा है…";render();tm=setTimeout(cpu,80)}else render()};
document.getElementById("sd").onchange=()=>document.getElementById("rs").click();
fe.value=START;parse(START);render();
</script></body></html>
