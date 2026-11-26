# -2[index.html](https://github.com/user-attachments/files/35481428/index.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>方塊礦坑密室｜小學數學逃脫</title>
<link href="https://fonts.googleapis.com/css2?family=DotGothic16&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--gold:#fcee4b;--dia:#4ee0d6}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:inherit}
body{margin:0;background:#1a1a1d;color:#fff;font-family:'DotGothic16','Noto Sans TC',sans-serif;text-align:center;min-height:100vh}
h1{font-size:clamp(26px,6vw,44px);margin:18px 0 6px;color:var(--gold);text-shadow:4px 4px #5a4b00}
.btn{background:#8b8b8b;color:#fff;border:0;padding:10px 16px;margin:4px;font:inherit;font-size:19px;cursor:pointer;box-shadow:inset -4px -4px #555,inset 4px 4px #c6c6c6,0 0 0 3px #000;text-shadow:2px 2px #3f3f3f}
.btn:hover,.btn:focus-visible{background:#6f87d9;outline:none}
.btn:disabled{opacity:.5;cursor:default}
#start p{max-width:520px;margin:8px auto;padding:0 12px;line-height:1.7}
#grades{display:grid;grid-template-columns:repeat(3,1fr);max-width:420px;margin:12px auto}
#hud{display:flex;justify-content:space-between;max-width:900px;width:96vw;margin:8px auto 0;font-size:20px}
#scene{position:relative;width:min(96vw,900px);aspect-ratio:16/10;margin:8px auto;box-shadow:0 0 0 4px #000;overflow:hidden;background:#6b6b6b}
.wall{position:absolute;inset:0 0 40% 0;background-color:var(--w,#707070);background-image:linear-gradient(#0003 4px,transparent 4px),linear-gradient(90deg,#0003 4px,transparent 4px);background-size:64px 32px}
.floor{position:absolute;inset:60% 0 0 0;background-color:#9c7a4a;background-image:repeating-linear-gradient(90deg,#0005 0 4px,transparent 4px 72px),repeating-linear-gradient(#0003 0 4px,transparent 4px 40px);border-top:6px solid #4a3a22}
.hs{position:absolute;background:none;border:0;cursor:pointer;font:inherit;color:#fff;font-size:clamp(34px,9vw,70px);line-height:1;padding:0;filter:drop-shadow(4px 4px 0 #0009);transition:transform .1s}
.hs:hover,.hs:focus-visible{transform:scale(1.15);outline:none}
.hs small{display:block;font-size:clamp(11px,2.4vw,16px);background:#000a;padding:2px 6px;margin-top:4px}
.hs.done{opacity:.55}
.hs.done::after{content:"✅";position:absolute;right:-6px;top:-6px;font-size:.4em}
#door{font-size:clamp(60px,15vw,120px)}
#modal,#win{position:fixed;inset:0;background:#000b;display:none;align-items:center;justify-content:center;z-index:5;padding:12px}
.panel{background:#c6c6c6;color:#222;padding:20px;max-width:480px;width:100%;box-shadow:inset -5px -5px #8b8b8b,inset 5px 5px #fff,0 0 0 4px #000}
#q{font-size:clamp(19px,4.6vw,26px);line-height:1.6;margin:8px 0 14px}
#ans{font:inherit;font-size:26px;width:60%;padding:8px;text-align:center;background:#222;color:var(--gold);border:0;box-shadow:inset 3px 3px #000,0 0 0 3px #8b8b8b}
#hint{min-height:28px;color:#7a1d12;margin:10px 0;line-height:1.5}
#toast{position:fixed;left:50%;bottom:calc(24px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:#000d;padding:10px 18px;display:none;z-index:9;box-shadow:0 0 0 3px #8b8b8b}
.shake{animation:sh .3s}
@keyframes sh{25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
@media (prefers-reduced-motion:reduce){.shake{animation:none}.hs{transition:none}}
#rooms .btn{display:block;width:min(92vw,440px);margin:14px auto;font-size:22px;padding:16px}
</style>
</head>
<body>
<div id="start">
  <h1>⛏️ 方塊礦坑密室</h1>
  <p>礦坑裡有 6 個密室，每個密室對應一個數學單元。解開 4 個機關、集滿 4 塊鑰匙碎片💎，就能打開鐵門前往下一間！</p>
  <p>請選擇你的年級：</p>
  <div id="grades"></div>
</div>

<div id="map" style="display:none"><h1 id="mh"></h1><div id="rooms"></div><button class="btn" onclick="home()">換年級</button></div>

<div id="game" style="display:none">
  <div id="hud"><span id="hs">⭐ 0</span><span id="hk">🗝️ 0/4</span><span id="ht">⏱ 0:00</span></div>
  <div id="scene">
    <div class="wall"></div><div class="floor"></div>
  </div>
  <button class="btn" onclick="openMap()">🗺️ 回地圖</button>
</div>

<div id="modal"><div class="panel">
  <div id="mt" style="font-size:18px;color:#444"></div>
  <div id="q"></div>
  <input id="ans" type="text" inputmode="decimal" autocomplete="off" aria-label="答案">
  <div id="hint"></div>
  <button class="btn" onclick="submit()">確認</button>
  <button class="btn" id="hb" onclick="hint()">💡 提示</button>
  <button class="btn" onclick="closeM()">離開</button>
</div></div>

<div id="win"><div class="panel">
  <h1 style="color:#2a7a2a;text-shadow:none">🎉 逃脫成功！</h1>
  <p id="wt" style="font-size:22px;line-height:1.7"></p>
  <button class="btn" onclick="openMap()">回地圖</button>
  <button class="btn" onclick="home()">換年級</button>
</div></div>
<div id="toast"></div>

<script>
const R=(a,b)=>Math.floor(Math.random()*(b-a+1))+a,P=a=>a[R(0,a.length-1)];
const gcd=(a,b)=>b?gcd(b,a%b):a,lcm=(a,b)=>a*b/gcd(a,b);
const SH=a=>a.map(x=>[Math.random(),x]).sort((p,q)=>p[0]-q[0]).map(x=>x[1]);
const GEN={
1:[()=>{let a=R(3,12),b=R(2,20-a);return[`⛏️ 礦工挖到 ${a} 顆石頭，又挖到 ${b} 顆，共幾顆？`,a+b,'把兩堆合起來，用加法。',`從 ${a} 往後數 ${b} 個。`]},
()=>{let a=R(10,20),b=R(2,9);return[`🍎 有 ${a} 顆蘋果，吃掉 ${b} 顆，剩幾顆？`,a-b,'吃掉了，用減法。',`${a} − ${b} = ？`]},
()=>{let a=R(1,9);return[`🔑 密碼：${a} + ？ = 10`,10-a,'想想：幾加幾等於 10？',`從 ${a} 數到 10。`]},
()=>{let s=R(1,5),d=R(1,3);return[`🔢 數列：${s}、${s+d}、${s+2*d}、？、${s+4*d}`,s+3*d,'看看每次增加多少。',`每次加 ${d}。`]},
()=>{let a=R(1,6),b=R(1,6),c=R(1,6);return[`🧱 左邊 ${a} 塊，中間 ${b} 塊，右邊 ${c} 塊，共幾塊？`,a+b+c,'三堆全部加起來。',`先算 ${a}+${b}，再加 ${c}。`]},
()=>{let a=R(2,19),b=R(2,19);if(a==b)b++;return[`${a} 和 ${b}，哪個數比較大？（輸入那個數）`,Math.max(a,b),'比比看，哪一個數比較多？','從 0 數起，比較晚數到的比較大。']}],
2:[()=>{let a=R(2,9),b=R(2,9);return[`💎 每個箱子有 ${a} 顆鑽石，${b} 個箱子共幾顆？`,a*b,'幾個幾，用乘法。',`${a} × ${b} = ？（背九九乘法）`]},
()=>{let a=R(20,60),b=R(11,39);return[`${a} + ${b} = ？`,a+b,'先加個位，再加十位。',`${a} + ${b - b%10} 再加 ${b%10}。`]},
()=>{let a=R(50,99),b=R(11,49);return[`${a} − ${b} = ？`,a-b,'先減十位，再減個位。',`${a} − ${b - b%10} 再減 ${b%10}。`]},
()=>{let a=R(2,9),b=R(2,9);return[`？ × ${a} = ${a*b}`,b,`想：${a} 的乘法表，哪個答案是 ${a*b}？`,`${a*b} ÷ ${a} = ？`]},
()=>{let a=R(2,6),b=R(2,6),c=R(1,9);return[`${a} × ${b} + ${c} = ？`,a*b+c,'先乘後加。',`先算 ${a} × ${b} = ${a*b}。`]},
()=>{let n=R(2,9);return[`📅 一星期有 7 天，${n} 個星期共幾天？`,7*n,'幾個幾，用乘法。',`7 × ${n} = ？`]}],
3:[()=>{let a=R(12,49),b=R(2,9);return[`⛏️ ${a} × ${b} = ？`,a*b,'把十位和個位分開乘。',`${a-a%10} × ${b} 加 ${a%10} × ${b}。`]},
()=>{let b=R(2,9),q=R(11,60);return[`${b*q} ÷ ${b} = ？`,q,'除法是乘法的反運算。',`${b} × ？ = ${b*q}`]},
()=>{let d=P([2,3,4,5]),n=d*R(2,8);return[`🐑 ${n} 隻羊，其中 1/${d} 是黑羊，黑羊幾隻？`,n/d,`1/${d} 就是平分成 ${d} 份取 1 份。`,`${n} ÷ ${d} = ？`]},
()=>{let l=R(4,15),w=R(2,l-1);return[`長 ${l} 公分、寬 ${w} 公分的長方形，周長幾公分？`,2*(l+w),'周長是四條邊加起來。',`(${l} + ${w}) × 2`]},
()=>{let m=R(2,9);return[`${m} 公尺 = ？公分`,m*100,'1 公尺 = 100 公分。',`${m} × 100`]},
()=>{let m=R(2,9);return[`${m} 公斤 = ？公克`,m*1000,'1 公斤 = 1000 公克。',`${m} × 1000`]}],
4:[()=>{let l=R(5,20),w=R(3,12);return[`🟩 長 ${l}、寬 ${w} 的草地，面積是多少平方公尺？`,l*w,'長方形面積 = 長 × 寬。',`${l} × ${w}`]},
()=>{let a=R(2,9),b=R(2,9),c=R(2,9);return[`${a} + ${b} × ${c} = ？`,a+b*c,'先乘除，後加減。',`先算 ${b} × ${c} = ${b*c}。`]},
()=>{let d=R(5,12),a=R(1,d-3),b=R(1,d-a-1);return[`${a}/${d} + ${b}/${d} = ？/${d}（填分子）`,a+b,'分母相同，分子直接相加。',`${a} + ${b}`]},
()=>{let a=R(12,49),b=R(11,29);return[`${a} × ${b} = ？`,a*b,`拆成 ${a} × ${b-b%10} 加 ${a} × ${b%10}。`,`${a*(b-b%10)} + ${a*(b%10)}`]},
()=>{let x=R(30,80),y=R(30,80);return[`三角形兩個角是 ${x}°、${y}°，第三個角幾度？`,180-x-y,'三角形內角和是 180°。',`180 − ${x} − ${y}`]},
()=>{let s=R(3,15);return[`正方形邊長 ${s} 公分，面積是多少平方公分？`,s*s,'正方形面積 = 邊長 × 邊長。',`${s} × ${s}`]}],
5:[()=>{let a=R(12,89),b=R(12,89);return[`🧪 ${a/10} + ${b/10} = ？`,(a+b)/10,'小數點對齊再相加。',`先算 ${a} + ${b}，再除以 10。`]},
()=>{let b=2*R(2,8),h=R(3,12);return[`三角形底 ${b}、高 ${h}，面積是多少？`,b*h/2,'三角形面積 = 底 × 高 ÷ 2。',`${b} × ${h} ÷ 2`]},
()=>{let m=R(60,95),x=R(1,9),y=R(1,9);return[`三次考試：${m+x}、${m+y}、${m-x-y}，平均幾分？`,m,'平均 = 總和 ÷ 次數。',`三個數加起來再 ÷ 3。`]},
()=>{let a=R(11,99),b=R(2,9);return[`${a/10} × ${b} = ？`,a*b/10,'先當整數乘，再補小數點。',`${a} × ${b} = ${a*b}，再 ÷ 10。`]},
()=>{let p=P([[4,6],[6,8],[3,5],[4,10],[6,9],[8,12]]);return[`${p[0]} 和 ${p[1]} 的最小公倍數是多少？`,lcm(...p),'找兩個數都能整除的最小數。',`依序列出 ${p[1]} 的倍數來試。`]},
()=>{let a=R(2,9),b=R(2,9),c=R(2,9);return[`長方體長 ${a}、寬 ${b}、高 ${c}，體積是多少？`,a*b*c,'體積 = 長 × 寬 × 高。',`${a} × ${b} = ${a*b}，再 × ${c}`]}],
6:[()=>{let p=P([10,20,25,50,75]),n=P([40,80,120,200]);return[`${n} 的 ${p}% 是多少？`,n*p/100,`${p}% = ${p}/100。`,`${n} × ${p} ÷ 100`]},
()=>{let r=R(2,10);return[`圓半徑 ${r}，面積是多少？（π＝3.14）`,Math.round(3.14*r*r*100)/100,'圓面積 = 半徑 × 半徑 × 3.14。',`${r} × ${r} × 3.14`]},
()=>{let v=R(40,90),t=R(2,5);return[`🚂 礦車時速 ${v} 公里，開 ${t} 小時，共幾公里？`,v*t,'距離 = 速率 × 時間。',`${v} × ${t}`]},
()=>{let a=R(2,5),b=R(a+1,8),k=R(2,6);return[`${a}：${b} = ${a*k}：？`,b*k,`前項乘了 ${k} 倍。`,`後項也要乘 ${k}：${b} × ${k}`]},
()=>{let t=R(1,6),d=t+R(2,9);return[`❄️ 溫度 ${t}°C，下降 ${d}°C 後是幾度？（可輸入負數）`,t-d,'比 0 更低就是負數。',`${t} − ${d}`]},
()=>{let p=P([200,300,500,800]),z=P([5,6,7,8]);return[`🛒 原價 ${p} 元的鑽石鎬打 ${z} 折，要付多少元？`,p*z/10,`${z} 折 = ${z}/10。`,`${p} × ${z} ÷ 10`]}]
};
const POS=[[8,20],[80,20],[12,62],[72,62],[32,66],[54,62]];
const GEN2={
1:[()=>{let a=R(5,15),b=R(2,20-a);return[`🎒 背包原有 ${a} 個，又放進幾個後變成 ${a+b} 個？`,b,'求缺少的部分，用減法。',`${a+b} − ${a} = ？`]},
()=>{let a=R(10,20),b=R(2,9);return[`🐔 跑走 ${b} 隻雞後剩 ${a-b} 隻，原來有幾隻？`,a,'原來的 = 剩下的 + 跑走的。',`${a-b} + ${b} = ？`]},
()=>{let a=R(11,19);return[`🔑 密碼：${a} + ？ = 20`,20-a,'想想：幾加幾等於 20？',`從 ${a} 數到 20。`]},
()=>{let s=R(15,20),d=R(1,3);return[`🔢 倒數：${s}、${s-d}、${s-2*d}、？`,s-3*d,'這次是越來越小。',`每次減 ${d}。`]},
()=>{let a=R(8,15),b=R(1,5),c=R(1,6);return[`${a} + ${b} − ${c} = ？`,a+b-c,'由左到右依序算。',`先算 ${a} + ${b}。`]},
()=>{let a=R(2,19),b=R(2,19);if(a==b)b++;return[`${a} 和 ${b}，哪個數比較小？（輸入那個數）`,Math.min(a,b),'比比看，哪一個數比較少？','從 0 數起，先數到的比較小。']}],
2:[()=>{let a=R(2,9),b=R(2,9);return[`🍪 ${a*b} 塊餅乾平分給 ${a} 人，每人幾塊？`,b,'平分用除法，想乘法口訣。',`${a} × ？ = ${a*b}`]},
()=>{let a=R(10,40),b=R(10,30),c=R(10,25);return[`${a} + ${b} + ${c} = ？`,a+b+c,'一次加兩個數，不要急。',`先算 ${a} + ${b} = ${a+b}。`]},
()=>{let a=R(50,99),b=R(11,49);return[`💰 有 ${a} 元，買 ${b} 元的東西，找回幾元？`,a-b,'找回的錢 = 有的錢 − 花掉的錢。',`${a} − ${b}`]},
()=>{let a=R(10,50),b=R(10,40);return[`？ − ${a} = ${b}`,a+b,'被減數 = 差 + 減數。',`${b} + ${a} = ？`]},
()=>{let a=R(3,9),b=R(3,9),c=R(1,9);return[`${a} × ${b} − ${c} = ？`,a*b-c,'先乘後減。',`先算 ${a} × ${b} = ${a*b}。`]},
()=>{let n=R(2,6),d=R(1,6);return[`📅 ${n} 個星期又 ${d} 天，共幾天？`,7*n+d,'先算幾個星期有幾天。',`7 × ${n} = ${7*n}，再加 ${d}。`]}],
3:[()=>{let a=R(21,48),b=R(3,9);return[`🚂 每節車廂載 ${a} 人，${b} 節共幾人？`,a*b,'幾個幾，用乘法。',`${a} × ${b}`]},
()=>{let b=R(3,9),q=R(5,15),r=R(1,b-1);return[`${b*q+r} ÷ ${b} 的餘數是多少？`,r,'除不盡剩下的就是餘數。',`${b} × ${q} = ${b*q}，剩下多少？`]},
()=>{let d=P([3,4,5]),a=R(2,d-1),n=d*R(2,6);return[`💎 ${n} 顆寶石的 ${a}/${d} 是幾顆？`,n/d*a,`先算 1/${d} 是幾顆。`,`${n} ÷ ${d} × ${a}`]},
()=>{let s=R(3,20);return[`正方形邊長 ${s} 公分，周長是幾公分？`,4*s,'正方形四條邊一樣長。',`${s} × 4`]},
()=>{let m=R(1,5),c=R(10,90);return[`${m} 公尺 ${c} 公分 = ？公分`,m*100+c,'先把公尺換成公分。',`${m} × 100 + ${c}`]},
()=>{let a=R(1,5),b=R(1,9)*100;return[`${a} 公斤 ${b} 公克 = ？公克`,a*1000+b,'先把公斤換成公克。',`${a} × 1000 + ${b}`]}],
4:[()=>{let l=R(4,15),w=R(3,12);return[`長方形面積 ${l*w}，長 ${l}，寬是多少？`,w,'寬 = 面積 ÷ 長。',`${l*w} ÷ ${l}`]},
()=>{let a=R(2,9),b=R(2,9),c=R(2,9);return[`(${a} + ${b}) × ${c} = ？`,(a+b)*c,'先算括號裡面。',`${a} + ${b} = ${a+b}，再 × ${c}`]},
()=>{let d=R(6,12),a=R(3,d-1),b=R(1,a-1);return[`${a}/${d} − ${b}/${d} = ？/${d}（填分子）`,a-b,'分母相同，分子直接相減。',`${a} − ${b}`]},
()=>{let b=R(3,9),q=R(120,400);return[`${b*q} ÷ ${b} = ？`,q,'用直式除法，一位一位除。',`${b} × ？ = ${b*q}`]},
()=>{let x=R(40,140);return[`一直線上，一個角是 ${x}°，另一個角幾度？`,180-x,'一直線的角是 180°。',`180 − ${x}`]},
()=>{let s=R(3,12);return[`正方形周長 ${4*s} 公分，面積是多少平方公分？`,s*s,'先用周長 ÷ 4 求邊長。',`邊長 ${s}，面積 ${s} × ${s}`]}],
5:[()=>{let a=R(30,99),b=R(11,a-5);return[`🧪 ${a/10} − ${b/10} = ？`,(a-b)/10,'小數點對齊再相減。',`先算 ${a} − ${b}，再除以 10。`]},
()=>{let b=2*R(2,8),h=R(3,12);return[`三角形面積 ${b*h/2}，底 ${b}，高是多少？`,h,'高 = 面積 × 2 ÷ 底。',`${b*h/2} × 2 ÷ ${b}`]},
()=>{let n=P([3,4,5]),m=R(10,30);return[`${n} 個數的平均是 ${m}，總和是多少？`,n*m,'總和 = 平均 × 個數。',`${m} × ${n}`]},
()=>{let a=R(2,9),b=R(2,9);return[`0.${a} × 0.${b} = ？`,Math.round(a*b)/100,'先當整數乘，再數小數位數。',`${a} × ${b} = ${a*b}，兩個小數位，所以 ÷ 100。`]},
()=>{let p=P([[12,18],[8,12],[16,24],[9,15],[20,30],[14,21]]);return[`${p[0]} 和 ${p[1]} 的最大公因數是多少？`,gcd(...p),'找兩個數都能整除的最大數。',`列出 ${p[0]} 的因數來試。`]},
()=>{let s=R(2,9);return[`邊長 ${s} 的正方體，體積是多少？`,s*s*s,'正方體體積 = 邊長 × 邊長 × 邊長。',`${s} × ${s} × ${s}`]}],
6:[()=>{let n=P([20,40,50,80,200]),p=P([10,25,50,20]);return[`班上 ${n} 人，其中 ${n*p/100} 人戴眼鏡，占百分之幾？`,p,'百分率 = 部分 ÷ 全部 × 100。',`${n*p/100} ÷ ${n} × 100`]},
()=>{let d=R(2,20);return[`圓的直徑是 ${d}，圓周多長？（π＝3.14）`,Math.round(3.14*d*100)/100,'圓周 = 直徑 × 3.14。',`${d} × 3.14`]},
()=>{let v=R(40,90),t=R(2,6);return[`🚂 距離 ${v*t} 公里，時速 ${v}，需要幾小時？`,t,'時間 = 距離 ÷ 速率。',`${v*t} ÷ ${v}`]},
()=>{let a=R(2,5),b=R(a+1,8),k=R(2,6);return[`🍎 甲乙分蘋果比 ${a}：${b}，共 ${(a+b)*k} 顆，甲有幾顆？`,a*k,`總共分成 ${a+b} 份。`,`${(a+b)*k} ÷ ${a+b} × ${a}`]},
()=>{let a=R(2,9),b=R(1,15);return[`❄️ 溫度 −${a}°C，上升 ${b}°C 後是幾度？`,b-a,'往上升，數字變大。',`${b} − ${a}`]},
()=>{let p=P([200,300,500,800]),z=P([5,6,7,8]);return[`🛒 原價 ${p} 元打 ${z} 折，省了多少元？`,p*(10-z)/10,`省下的是 ${10-z} 折。`,`${p} × ${10-z} ÷ 10`]}]
};
const HARD={
1:[()=>{let a=R(3,8),b=R(2,5);return[`🎒 小明有 ${a} 個，小華比小明多 ${b} 個，兩人共幾個？`,2*a+b,`先算小華有幾個：${a} + ${b}。`,`小明 ${a} 個，加上小華的個數。`]},
()=>{let a=R(10,15),b=R(2,6),c=R(2,6);return[`🍎 原有 ${a} 顆，吃掉 ${b} 顆，又買 ${c} 顆，現在幾顆？`,a-b+c,'一步一步依序算。',`先算 ${a} − ${b}，再加 ${c}。`]},
()=>{let a=R(3,8),c=R(3,8);return[`🔑 ${a} + ？ + ${c} = 20`,20-a-c,'先算已知兩數的和。',`${a} + ${c} = ${a+c}，20 減掉它。`]},
()=>{let s=R(1,4),d=R(1,2);return[`🔢 ${s}、${s+d}、${s+2*d+1}、${s+3*d+3}、？`,s+4*d+6,'看看每次加的數有什麼變化。',`相鄰兩數的差一次比一次多 1。`]},
()=>{let a=R(10,15),b=R(2,5),c=R(2,6),d=R(2,5);return[`${a} + ${b} − ${c} + ${d} = ？`,a+b-c+d,'由左到右一個一個算。',`先算 ${a} + ${b} = ${a+b}。`]},
()=>{let a=R(1,20),b,c;do{b=R(1,20)}while(b==a);do{c=R(1,20)}while(c==a||c==b);return[`${a}、${b}、${c}，最大的數和最小的數差多少？`,Math.max(a,b,c)-Math.min(a,b,c),'先找出最大和最小。','大的數 − 小的數。']}],
2:[()=>{let a=R(3,9),b=R(3,9),c=R(1,9);return[`🥚 每盒 ${a} 顆，買 ${b} 盒，吃掉 ${c} 顆，剩幾顆？`,a*b-c,'先算全部有幾顆。',`${a} × ${b} = ${a*b}，再減 ${c}。`]},
()=>{let a=R(30,69),b=R(30,69),c=R(30,69);return[`📚 三個班分別有 ${a}、${b}、${c} 本書，共幾本？`,a+b+c,'兩個兩個加，注意進位。',`先算 ${a} + ${b} = ${a+b}。`]},
()=>{let a=R(80,99),b=R(11,35),c=R(11,35);return[`💰 有 ${a} 元，買 ${b} 元和 ${c} 元的東西，剩幾元？`,a-b-c,'先算花了多少錢。',`${b} + ${c} = ${b+c}，再用 ${a} 減。`]},
()=>{let a=R(5,20),b=R(2,6),c=R(2,6);return[`？ − ${a} = ${b} × ${c}`,a+b*c,'先算右邊。',`${b} × ${c} = ${b*c}，再加 ${a}。`]},
()=>{let a=R(2,9),b=R(2,9),c=R(2,9),d=R(2,9);return[`${a} × ${b} + ${c} × ${d} = ？`,a*b+c*d,'先算兩個乘法。',`${a*b} + ${c*d}`]},
()=>{let n=R(2,5),d=R(1,6),e=R(1,9);return[`🗓️ 過了 ${n} 個星期又 ${d} 天，再過 ${e} 天，一共過了幾天？`,7*n+d+e,'先把星期換成天。',`7 × ${n} + ${d} + ${e}`]}],
3:[()=>{let a=R(2,6),b=R(2,6),c=R(11,25);return[`🚛 每箱 ${c} 個，每車 ${a} 箱，${b} 車共運幾個？`,a*b*c,'先算一車有幾個。',`${c} × ${a} × ${b}`]},
()=>{let b=R(3,9),q=R(5,15),r=R(1,b-1);return[`${b*q+r} ÷ ${b}，商加餘數是多少？`,q+r,'先求商和餘數。',`${b} × ${q} = ${b*q}，餘 ${r}。`]},
()=>{let d=P([2,3,4,5]),n=d*R(2,8);return[`🎀 緞帶長 ${n} 公尺，用去 1/${d}，剩幾公尺？`,n-n/d,`先算用去的：${n} ÷ ${d}。`,`${n} − ${n/d}`]},
()=>{let l=R(5,15),w=R(2,l-1);return[`長方形周長 ${2*(l+w)} 公分，長 ${l} 公分，寬幾公分？`,w,'周長的一半是長加寬。',`${l+w} − ${l}`]},
()=>{let a=R(1,4),b=R(20,80),c=R(30,90);return[`${a} 公尺 ${b} 公分 + ${c} 公分 = ？公分`,a*100+b+c,'全部換成公分再加。',`${a*100} + ${b} + ${c}`]},
()=>{let a=R(2,5),b=R(1,9)*100;return[`${a} 公斤 − ${b} 公克 = ？公克`,a*1000-b,'先把公斤換成公克。',`${a*1000} − ${b}`]}],
4:[()=>{let l=R(10,20),w=R(8,12),s=R(2,5);return[`🟩 草地長 ${l}、寬 ${w}，中間有 ${s}×${s} 的池塘，草地面積多少？`,l*w-s*s,'整塊面積減池塘面積。',`${l} × ${w} − ${s} × ${s}`]},
()=>{let a=R(5,20),b=R(2,9),c=R(2,9),d=R(1,9);return[`${a} + ${b} × ${c} − ${d} = ？`,a+b*c-d,'先乘除，後加減。',`先算 ${b} × ${c} = ${b*c}。`]},
()=>{let d=R(6,12),a=R(1,d-1);return[`🍕 吃了 ${a}/${d} 個披薩，還剩 ？/${d} 個（填分子）`,d-a,`整個披薩是 ${d}/${d}。`,`${d} − ${a}`]},
()=>{let c=R(2,6),a=c*R(2,6),b=R(11,30);return[`🧃 每箱 ${a} 瓶，${b} 箱，平分給 ${c} 人，每人幾瓶？`,a*b/c,'先算總共幾瓶。',`${a} × ${b} ÷ ${c}`]},
()=>{let t=2*R(10,50);return[`等腰三角形頂角 ${t}°，底角各幾度？`,(180-t)/2,'三角形內角和 180°，兩個底角一樣大。',`(180 − ${t}) ÷ 2`]},
()=>{let s=R(5,12),l=R(3,2*s-1);return[`正方形邊長 ${s}，長方形長 ${l}，兩者周長相同，長方形寬多少？`,2*s-l,'先算正方形周長。',`${4*s} ÷ 2 − ${l}`]}],
5:[()=>{let a=R(20,90),b=R(20,90),c=R(11,a);return[`🧪 ${a/10} + ${b/10} − ${c/10} = ？`,(a+b-c)/10,'由左到右，小數點對齊。',`先算 ${a} + ${b} − ${c}，再 ÷ 10。`]},
()=>{let u=R(3,8),d=R(9,15),h=2*R(2,6);return[`梯形上底 ${u}、下底 ${d}、高 ${h}，面積是多少？`,(u+d)*h/2,'梯形面積 = (上底 + 下底) × 高 ÷ 2。',`(${u} + ${d}) × ${h} ÷ 2`]},
()=>{let x=R(70,95),y=R(70,95),z=R(70,95),l=R(60,100);while((x+y+z+l)%4)l++;return[`四次考試平均 ${(x+y+z+l)/4} 分，前三次是 ${x}、${y}、${z}，第四次幾分？`,l,'總分 = 平均 × 4。',`${(x+y+z+l)/4} × 4 − ${x} − ${y} − ${z}`]},
()=>{let l=R(12,50),w=R(12,50);return[`長方形長 ${l/10}、寬 ${w/10}，面積是多少？`,Math.round(l*w)/100,'面積 = 長 × 寬。',`${l} × ${w} = ${l*w}，÷ 100。`]},
()=>{let p=P([[2,3,4],[3,4,6],[2,5,10],[4,6,8],[3,5,15],[2,6,9]]);return[`${p.join('、')} 的最小公倍數是多少？`,lcm(lcm(p[0],p[1]),p[2]),'先求兩個數的最小公倍數。',`再和第三個數求最小公倍數。`]},
()=>{let a=R(2,8),b=R(2,8),c=R(2,8);return[`長 ${a}、寬 ${b}、高 ${c} 的長方體，表面積是多少？`,2*(a*b+b*c+a*c),'共有 6 個面，兩兩相同。',`2 × (${a*b} + ${b*c} + ${a*c})`]}],
6:[()=>{let n=P([200,400,500,800]),p=P([10,20,25,50]);return[`🛒 原價 ${n} 元，漲價 ${p}% 後是多少元？`,n*(100+p)/100,`漲價後 = 原價的 ${100+p}%。`,`${n} × ${100+p} ÷ 100`]},
()=>{let a=R(5,10),r=R(2,a-1);return[`圓環外圓半徑 ${a}、內圓半徑 ${r}，面積多少？（π＝3.14）`,Math.round(3.14*(a*a-r*r)*100)/100,'大圓面積減小圓面積。',`3.14 × (${a*a} − ${r*r})`]},
()=>{let v=R(30,60),w=R(30,60),t=R(2,5);return[`🚂 兩車相距 ${(v+w)*t} 公里，時速 ${v}、${w}，相向而行，幾小時相遇？`,t,'兩車每小時共靠近多少公里？',`${(v+w)*t} ÷ (${v} + ${w})`]},
()=>{let a=R(1,5),b=R(1,5),c=R(1,5),k=R(2,6);return[`💎 紅、藍、黃寶石比是 ${a}：${b}：${c}，共 ${(a+b+c)*k} 顆，藍寶石幾顆？`,b*k,`先算總共分成幾份。`,`${(a+b+c)*k} ÷ ${a+b+c} × ${b}`]},
()=>{let a=R(2,9),b=R(5,15),c=R(2,12);return[`❄️ 溫度 −${a}°C，先升 ${b}°C，再降 ${c}°C，現在幾度？（可輸入負數）`,-a+b-c,'上升加，下降減。',`−${a} + ${b} − ${c}`]},
()=>{let p=P([200,300,500,800]),z=P([5,6,7,8]);return[`🛍️ 原價 ${p} 元的商品買 2 件，打 ${z} 折，共付多少元？`,2*p*z/10,'先算 2 件原價。',`${2*p} × ${z} ÷ 10`]}]
};
const GEN3={
1:[()=>{let a=R(2,10),b=R(2,20-a);return[`${a} + ${b} = ？`,a+b,'把兩個數合起來。',`從 ${a} 往後數 ${b} 個。`]},
()=>{let a=R(10,20),b=R(2,9);return[`${a} − ${b} = ？`,a-b,'從 '+a+' 往回數。',`往回數 ${b} 個。`]},
()=>{let a=R(1,4),b=R(1,4);return[`🔑 ${a} + ${b} + ？ = 10`,10-a-b,'先算前面兩個數的和。',`${a} + ${b} = ${a+b}，還差多少到 10？`]},
()=>{let s=R(1,5),d=R(1,3);return[`🔢 ${s}、？、${s+2*d}、${s+3*d}`,s+d,'看看後面每次增加多少。',`每次加 ${d}。`]},
()=>{let a=R(1,5),b=R(1,5),c=R(1,5),d=R(1,5);return[`${a} + ${b} + ${c} + ${d} = ？`,a+b+c+d,'兩個兩個加。',`${a} + ${b} = ${a+b}，${c} + ${d} = ${c+d}。`]},
()=>{let a=R(1,20),b,c;do{b=R(1,20)}while(b==a);do{c=R(1,20)}while(c==a||c==b);return[`${a}、${b}、${c}，哪個數最大？（輸入那個數）`,Math.max(a,b,c),'一個一個比較。','先比兩個，再和第三個比。']}],
2:[()=>{let a=R(2,9),b=R(2,9);return[`${a} × ${b} = ？`,a*b,`背 ${a} 的乘法口訣。`,`${a} 個 ${b} 相加。`]},
()=>{let a=R(20,59),b=R(15,39);return[`🛒 買了 ${a} 元和 ${b} 元的文具，共花多少元？`,a+b,'合起來用加法。',`${a} + ${b}`]},
()=>{let a,b;do{a=R(41,95);b=R(11,a-10)}while(a%10>=b%10);return[`${a} − ${b} = ？（要借位喔）`,a-b,'個位不夠減，向十位借 1。',`${a} 拆成 ${a-a%10-10} 和 ${a%10+10}。`]},
()=>{let a=R(10,50),b=R(10,40);return[`？ + ${a} = ${a+b}`,b,'求缺少的加數，用減法。',`${a+b} − ${a}`]},
()=>{let a=R(3,9),b=R(3,9),c=R(1,9);return[`🍬 ${a} 袋糖，每袋 ${b} 顆，再多 ${c} 顆，共幾顆？`,a*b+c,'先算袋子裡的糖。',`${a} × ${b} + ${c}`]},
()=>{let n=R(2,9);return[`📅 ${n*7} 天是幾個星期？`,n,'1 個星期 7 天。',`${n*7} ÷ 7`]}],
3:[()=>{let a=R(12,40),b=R(2,9);return[`？ × ${b} = ${a*b}`,a,'求缺少的因數，用除法。',`${a*b} ÷ ${b}`]},
()=>{let b=R(2,9),q=R(11,40);return[`🥚 ${b*q} 顆蛋，每盒裝 ${b} 顆，要幾盒？`,q,'每盒裝幾顆，用除法。',`${b*q} ÷ ${b}`]},
()=>{let d=R(4,10),a=R(1,d-1);return[`🍫 巧克力平分成 ${d} 份，吃了 ${a} 份，剩下 ？/${d}（填分子）`,d-a,`全部是 ${d}/${d}。`,`${d} − ${a}`]},
()=>{let a=R(3,15),b=R(3,15),c=R(3,15);return[`三角形三邊是 ${a}、${b}、${c} 公分，周長是幾公分？`,a+b+c,'周長是三條邊加起來。',`${a} + ${b} + ${c}`]},
()=>{let m=R(2,5),c=R(10,50),d=R(60,99);return[`${m} 公尺 ${c} 公分 − ${d} 公分 = ？公分`,m*100+c-d,'先換成公分再減。',`${m*100+c} − ${d}`]},
()=>{let a=R(2,9),b=P([2,4,5,8,10]);return[`🍚 ${a} 公斤的米分成 ${b} 包，每包幾公克？`,a*1000/b,'先把公斤換成公克。',`${a*1000} ÷ ${b}`]}],
4:[()=>{let l=R(5,15),w=R(3,10),l2=R(3,10),w2=R(3,10);return[`兩塊長方形地，${l}×${w} 和 ${l2}×${w2}，面積總共多少？`,l*w+l2*w2,'分別算兩塊的面積。',`${l*w} + ${l2*w2}`]},
()=>{let c=R(2,9),b=c*R(2,9),a=R(2,9);return[`${a} × ${b} ÷ ${c} = ？`,a*b/c,'由左到右依序算。',`先算 ${a} × ${b} = ${a*b}。`]},
()=>{let w=R(1,4),d=R(3,9),a=R(1,d-1);return[`${w}又${a}/${d} = ？/${d}（化成假分數，填分子）`,w*d+a,`${w} 等於 ${w*d}/${d}。`,`${w*d} + ${a}`]},
()=>{let a=R(120,450),b=R(2,9);return[`${a} × ${b} = ？`,a*b,'從個位、十位、百位依序乘。',`${a-a%100} × ${b} 加 ${a%100} × ${b}。`]},
()=>{let x=R(20,70);return[`直角三角形的一個銳角是 ${x}°，另一個銳角幾度？`,90-x,'直角是 90°，三個角和 180°。',`90 − ${x}`]},
()=>{let s=R(3,15);return[`正方形面積 ${s*s} 平方公分，邊長是幾公分？`,s,'邊長 × 邊長 = 面積。',`想想：幾乘幾等於 ${s*s}？`]}],
5:[()=>{let a=R(105,498),b=R(105,498);return[`🧪 ${a/100} + ${b/100} = ？`,(a+b)/100,'小數點對齊再相加。',`${a} + ${b} = ${a+b}，÷ 100。`]},
()=>{let b=R(4,15),h=R(3,12);return[`平行四邊形底 ${b}、高 ${h}，面積是多少？`,b*h,'平行四邊形面積 = 底 × 高。',`${b} × ${h}`]},
()=>{let m=R(20,60),d1=R(-5,5),d2=R(-5,5),d3=R(-5,5);return[`${m+d1}、${m+d2}、${m+d3}、${m-d1-d2-d3} 的平均數是多少？`,m,'平均 = 總和 ÷ 4。',`四個數加起來再 ÷ 4。`]},
()=>{let a=R(12,45),b=R(2,9);return[`🥛 每瓶 ${a/10} 公升，${b} 瓶共幾公升？`,a*b/10,'每份 × 份數。',`${a/10} × ${b}`]},
()=>{let a=R(7,19);return[`${a} 的倍數中，最小的三位數是多少？`,Math.ceil(100/a)*a,`100 ÷ ${a} 大約是多少？`,`試試 ${Math.ceil(100/a)} 個 ${a}。`]},
()=>{let a=R(2,9),b=R(2,9),c=R(2,9);return[`長方體體積 ${a*b*c}，長 ${a}、寬 ${b}，高是多少？`,c,'高 = 體積 ÷ (長 × 寬)。',`${a*b*c} ÷ ${a*b}`]}],
6:[()=>{let p=R(1,99);return[`${p}% 寫成小數是多少？`,p/100,'百分之幾 = 幾 ÷ 100。',`${p} ÷ 100`]},
()=>{let r=R(2,10);return[`圓半徑 ${r}，圓周多長？（π＝3.14）`,Math.round(2*3.14*r*100)/100,'圓周 = 半徑 × 2 × 3.14。',`${r} × 2 × 3.14`]},
()=>{let v=R(40,90),t=R(2,6);return[`🚂 ${t} 小時開 ${v*t} 公里，時速幾公里？`,v,'速率 = 距離 ÷ 時間。',`${v*t} ÷ ${t}`]},
()=>{let a,b,k=R(2,6);do{a=R(1,6);b=R(1,9)}while(a==b||gcd(a,b)>1);return[`${a*k}：${b*k} 化成最簡整數比，前項是多少？`,a,'前後項同除以最大公因數。',`同除以 ${k}。`]},
()=>{let a=R(1,9),b=R(1,9);return[`−${a} + (−${b}) = ？（可輸入負數）`,-(a+b),'兩個負數相加，越來越小。',`−(${a} + ${b})`]},
()=>{let p=P([200,300,500,800]),z=P([5,6,7,8]);return[`🛒 打 ${z} 折後是 ${p*z/10} 元，原價多少元？`,p,`${z} 折 = 原價的 ${z}/10。`,`${p*z/10} ÷ ${z} × 10`]}]
};
const POOL=[['📚','書架'],['🔥','熔爐'],['📦','寶箱'],['🪧','告示牌'],['⚗️','釀造台'],['🛏️','床'],['🧰','工作台'],['🕯️','火把'],['🗺️','地圖'],['🪞','鏡子'],['🧲','機關'],['🔔','鐘']];
const HID=[['🐉','龍'],['👑','王冠'],['💀','骷髏'],['🧿','魔眼'],['🏺','古甕'],['⚔️','劍']];
const IC=(r,i)=>r==6?HID[i]:POOL[(r*3+i)%12];
const COL=['#707070','#a58f5c','#7a3b3b','#4f7a5a','#5b6fa0','#7a5b8f','#2b1d3d'];
const UN={1:[['加法礦道',0],['減法洞穴',1],['湊十寶庫',2],['規律迷宮',3],['連加工坊',4],['比大小競技場',5]],2:[['九九乘法',0],['兩位數加法',1],['兩位數減法',2],['未知數洞穴',3],['乘加工坊',4],['日曆小屋',5]],3:[['乘法礦道',0],['除法熔爐',1],['分數牧場',2],['周長圍欄',3],['長度倉庫',4],['重量倉庫',5]],4:[['長方形農場',0],['四則熔爐',1],['同分母分數',2],['大數礦道',3],['角度山丘',4],['正方形廣場',5]],5:[['小數實驗室',0],['三角形帳篷',1],['平均市集',2],['小數乘法坊',3],['倍數迷宮',4],['方塊體積館',5]],6:[['百分比商店',0],['圓形競技場',1],['礦車軌道',2],['比例工坊',3],['冰原溫度計',4],['折扣市集',5]]};
let G0=1,Q=[],done=[],cur=-1,stars=0,hu=0,wr=0,t0=0,tm,room=0,cl=[],rs=[];
const $=id=>document.getElementById(id);
$('grades').innerHTML=['一','二','三','四','五','六'].map((n,i)=>`<button class="btn" onclick="start(${i+1})">小${n}</button>`).join('');
function beep(f,d=.12,ty='square'){try{const c=beep.c||(beep.c=new AudioContext()),o=c.createOscillator(),g=c.createGain();o.type=ty;o.frequency.value=f;g.gain.value=.06;o.connect(g);g.connect(c.destination);o.start();o.stop(c.currentTime+d)}catch(e){}}
function toast(s){const t=$('toast');t.textContent=s;t.style.display='block';clearTimeout(toast.h);toast.h=setTimeout(()=>t.style.display='none',1800)}
function show(id){['start','map','game'].forEach(x=>$(x).style.display=x==id?'block':'none');$('win').style.display='none'}
function start(g){G0=g;cl=[0,0,0,0,0,0,0];rs=[0,0,0,0,0,0,0];t0=Date.now();openMap()}
function openMap(){
  clearInterval(tm);show('map');const six=cl.slice(0,6).every(x=>x),all=cl[6];
  $('mh').textContent='小'+'一二三四五六'[G0-1]+'・礦坑地圖'+(all?' 🏆':'');
  $('rooms').innerHTML=UN[G0].map((u,r)=>{const lock=r>0&&!cl[r-1];return `<button class="btn" ${lock?'disabled':''} onclick="enter(${r})">${lock?'🔒':cl[r]?'✅':IC(r,0)[0]} 房間${r+1}：${u[0]}${cl[r]?'　⭐'+rs[r]+'/12':''}</button>`}).join('')+`<button class="btn" ${six?'':'disabled'} onclick="enter(6)">${all?'✅':six?'🐉':'🔒'} 隱藏關卡：${six?'終界 Boss 室':'？？？'}${all?'　⭐'+rs[6]+'/18':''}</button>`+(all?'<p>🎉 全部通關！你是礦坑大師！</p>':'<p>依序解開 6 間密室，就能挑戰隱藏關卡。</p>');
}
function enter(r){
  room=r;const N=r==6?6:4,tp=SH([0,1,2,R(0,2)]),ord=SH([0,1,2,3,4,5]);Q=[];for(let k=0;Q.length<N;k++){const i=Q.length,q=(r==6?HARD:[GEN,GEN2,GEN3][tp[i]])[G0][r==6?ord[i]:UN[G0][r][1]]();if(k>60||!Q.some(x=>x[0]==q[0]))Q.push(q)}done=Array(N).fill(0);stars=0;show('game');
  const sc=$('scene');sc.style.setProperty('--w',COL[r]);sc.querySelectorAll('.hs').forEach(e=>e.remove());
  POS.slice(0,N).forEach((p,i)=>{const b=document.createElement('button'),c=IC(r,i);b.className='hs';b.id='s'+i;b.style.left=p[0]+'%';b.style.top=p[1]+'%';b.innerHTML=c[0]+'<small>'+c[1]+'</small>';b.onclick=()=>openQ(i);sc.appendChild(b)});
  const d=document.createElement('button');d.className='hs';d.id='door';d.style.left='42%';d.style.top='6%';d.innerHTML='🚪<small>鐵門</small>';d.onclick=tryDoor;sc.appendChild(d);
  upd();clearInterval(tm);tm=setInterval(tick,1000);tick();toast(r==6?'隱藏關卡：終界 Boss 室':'房間'+(r+1)+'：'+UN[G0][r][0]);
}
function tick(){const s=Math.floor((Date.now()-t0)/1000);$('ht').textContent='⏱ '+Math.floor(s/60)+':'+String(s%60).padStart(2,'0')}
function upd(){$('hs').textContent='⭐ '+stars;$('hk').textContent='🗝️ '+done.filter(x=>x).length+'/'+done.length;done.forEach((x,i)=>$('s'+i).classList.toggle('done',!!x))}
function openQ(i){
  if(done[i]){toast('這個機關已經解開了！');return}
  cur=i;hu=0;wr=0;$('mt').textContent=IC(room,i)[0]+' '+IC(room,i)[1]+'：'+(room==6?'終界 Boss 室':UN[G0][room][0]);
  $('q').textContent=Q[i][0];$('ans').value='';$('hint').textContent='';$('hb').disabled=false;$('hb').textContent='💡 提示';
  $('modal').style.display='flex';setTimeout(()=>$('ans').focus(),50);beep(440);
}
function closeM(){$('modal').style.display='none'}
function hint(){if(hu>=2)return;$('hint').textContent='💡 '+Q[cur][2+hu];hu++;if(hu>=2){$('hb').disabled=true;$('hb').textContent='沒有提示了'}beep(660)}
function submit(){
  const v=parseFloat($('ans').value.replace('−','-'));
  if(!isNaN(v)&&Math.abs(v-Q[cur][1])<0.005){
    const s=Math.max(1,3-hu-wr);stars+=s;done[cur]=s;closeM();upd();beep(880,.2);setTimeout(()=>beep(1175,.25),150);
    toast('💎 得到鑰匙碎片！'+'⭐'.repeat(s));
  }else{wr++;beep(150,.25,'sawtooth');const p=document.querySelector('.panel');p.classList.remove('shake');void p.offsetWidth;p.classList.add('shake');$('hint').textContent='❌ 不對喔，再想想看！可以按「提示」。'}
}
$('ans').addEventListener('keydown',e=>{if(e.key==='Enter')submit()});
function tryDoor(){
  const n=done.filter(x=>x).length,N=done.length;
  if(n<N){toast('🔒 門還鎖著，還缺 '+(N-n)+' 塊鑰匙碎片');beep(180,.2);return}
  cl[room]=1;rs[room]=stars;[523,659,784,1047].forEach((f,i)=>setTimeout(()=>beep(f,.25),i*160));
  if(room==6){
    clearInterval(tm);const s=Math.floor((Date.now()-t0)/1000);
    $('wt').innerHTML='小'+'一二三四五六'[G0-1]+'・隱藏關卡通關！<br>🏆 礦坑大師證書<br>⭐ '+rs.reduce((a,b)=>a+b)+' / 90 顆星<br>⏱ 用時 '+Math.floor(s/60)+' 分 '+s%60+' 秒';
    $('win').style.display='flex';
  }else{toast(room==5?'🔓 隱藏關卡出現了！':'🚪 逃出房間 '+(room+1)+'！');openMap()}
}
function home(){clearInterval(tm);show('start')}
</script>
</body>
</html>
