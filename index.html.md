<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1">  
<meta name="theme-color" content="#190006">  
<title>حكاية لنهاية العمر ❤️</title>  
<style>  
:root {  
 --black:#150005;  
 --dark:#260008;  
 --wine:#41000c;  
 --red:#780017;  
 --bright:#ad102b;  
 --gold:#eac18c;  
 --cream:#fff0e9;  
}  
* {box-sizing:border-box}  
html {scroll-behavior:smooth}  
body {  
 margin:0;  
 min-height:100vh;  
 overflow-x:hidden;  
 color:var(--cream);  
 font-family:Tahoma,Arial,sans-serif;  
 background:  
 radial-gradient(ellipse at 50% 15%,#680014 0%,#360009 42%,#150005 100%);  
}  
button {font-family:inherit}  
#stars {  
 position:fixed;  
 inset:0;  
 width:100%;  
 height:100%;  
 pointer-events:none;  
 z-index:0;  
}  
.glow {  
 position:fixed;  
 width:300px;  
 height:300px;  
 border-radius:50%;  
 background:#8b001b;  
 filter:blur(120px);  
 opacity:.22;  
 pointer-events:none;  
}  
.glow.one {top:5%;right:-150px}  
.glow.two {bottom:5%;left:-150px}  
main {  
 position:relative;  
 z-index:1;  
 width:min(760px,100%);  
 margin:auto;  
 padding:35px 17px 70px;  
 text-align:center;  
}  
h1 {  
 font-size:clamp(27px,6vw,43px);  
 line-height:1.5;  
 color:#ffe0d6;  
 text-shadow:0 0 22px #d62b4a77;  
}  
h2 {color:#850018}  
p {line-height:2}  
.small-title {  
 color:var(--gold);  
 letter-spacing:5px;  
 font-size:20px;  
}  
.subtitle {  
 color:#e9b8bd;  
 font-size:15px;  
 line-height:2;  
}  
.hidden {display:none!important}  
.fade {  
 animation:fadeIn 1s ease both;  
}  
@keyframes fadeIn {  
 from {opacity:0;transform:translateY(20px)}  
 to {opacity:1;transform:translateY(0)}  
}  
/* الظرف */  
.envelope-area {  
 height:340px;  
 display:grid;  
 place-items:center;  
 perspective:1000px;  
}  
.envelope {  
 position:relative;  
 width:min(330px,85vw);  
 height:215px;  
 border:0;  
 padding:0;  
 background:transparent;  
 cursor:pointer;  
 filter:drop-shadow(0 20px 28px #0009);  
}  
.env-back {  
 position:absolute;  
 inset:0;  
 background:linear-gradient(140deg,#a00024,#48000e);  
 border-radius:9px;  
}  
.paper {  
 position:absolute;  
 z-index:2;  
 bottom:10px;  
 left:7%;  
 width:86%;  
 height:180px;  
 border-radius:6px;  
 background:linear-gradient(140deg,#fff5ed,#e9c1bd);  
 color:#690017;  
 display:flex;  
 flex-direction:column;  
 align-items:center;  
 justify-content:center;  
 transition:transform 1s cubic-bezier(.2,.8,.2,1);  
 box-shadow:0 0 15px #0004;  
}  
.paper-art {  
 font-size:56px;  
 color:#8d001c;  
 font-family:Georgia,serif;  
}  
.paper-text {  
 font-size:13px;  
 margin-top:8px;  
}  
.flap {  
 position:absolute;  
 top:0;  
 left:0;  
 width:0;  
 height:0;  
 border-left:165px solid transparent;  
 border-right:165px solid transparent;  
 border-top:125px solid #b20c31;  
 transform-origin:top;  
 transition:transform .8s;  
 z-index:4;  
}  
.pocket {  
 position:absolute;  
 inset:0;  
 z-index:3;  
 border-radius:9px;  
 background:linear-gradient(145deg,#8e001e,#50000f);  
 clip-path:polygon(0 0,50% 59%,100% 0,100% 100%,0 100%);  
}  
.seal {  
 position:absolute;  
 z-index:5;  
 left:50%;  
 top:54%;  
 transform:translate(-50%,-50%);  
 width:49px;  
 height:49px;  
 border-radius:50%;  
 background:radial-gradient(circle at 35% 30%,#ed6179,#8a001e);  
 border:2px solid var(--gold);  
 display:grid;  
 place-items:center;  
 font-size:23px;  
 transition:opacity .3s;  
}  
.envelope.open .flap {  
 transform:rotateX(180deg);  
 z-index:1;  
}  
.envelope.open .paper {  
 transform:translateY(-125px);  
}  
.envelope.open .seal {opacity:0}  
.tap {  
 color:#f0bdc4;  
 animation:pulse 1.8s infinite;  
 font-size:14px;  
}  
@keyframes pulse {  
 50% {opacity:.5}  
}  
/* الأزرار والبطاقات */  
.action {  
 border:1px solid var(--gold);  
 border-radius:35px;  
 padding:13px 25px;  
 margin:10px;  
 color:white;  
 background:linear-gradient(135deg,#ad092b,#48000e);  
 font-size:15px;  
 cursor:pointer;  
 box-shadow:0 7px 20px #0005;  
 transition:.25s;  
}  
.action:hover {  
 transform:translateY(-3px);  
 box-shadow:0 8px 25px #d0003655;  
}  
.card {  
 background:linear-gradient(145deg,#fff2ea,#e8c6bd);  
 color:#4e0010;  
 border:1px solid #d5a08f;  
 border-radius:20px;  
 padding:25px 18px;  
 margin:24px auto;  
 line-height:2;  
 box-shadow:0 15px 40px #0007;  
}  
.card h2 {color:#790018}  
.memory-grid {  
 display:grid;  
 grid-template-columns:repeat(2,minmax(0,1fr));  
 gap:10px;  
}  
.memory-button {  
 padding:17px 7px;  
 border:1px solid #b65a68;  
 border-radius:14px;  
 background:linear-gradient(145deg,#760018,#380008);  
 color:white;  
 cursor:pointer;  
 font-size:14px;  
}  
.memory-result {  
 min-height:75px;  
 color:#700017;  
 font-weight:bold;  
 margin:15px 0;  
}  
/* الحروف والنجوم */  
#skyScene {  
 min-height:350px;  
 display:flex;  
 align-items:center;  
 justify-content:center;  
 flex-direction:column;  
}  
#lettersCanvas {  
 width:100%;  
 max-width:550px;  
 height:260px;  
}  
.sky-caption {  
 color:#ffe0d6;  
 font-size:18px;  
 line-height:2;  
}  
/* الموسيقى */  
.music-box {  
 background:#350008;  
 border:1px solid #a14a59;  
 border-radius:18px;  
 padding:20px 12px;  
 margin:25px auto;  
}  
#player {  
 width:100%;  
 max-width:500px;  
 margin:15px auto 0;  
}  
#player iframe {  
 width:100%;  
 height:220px;  
 border:0;  
 border-radius:12px;  
}  
/* الرسالة */  
.final-message {  
 white-space:pre-line;  
 line-height:2.4;  
 font-size:17px;  
 color:#560012;  
 text-align:center;  
}  
.heart-float {  
 position:fixed;  
 bottom:-30px;  
 color:#dc3655;  
 pointer-events:none;  
 animation:floatUp 7s linear forwards;  
 z-index:10;  
}  
@keyframes floatUp {  
 from {transform:translateY(0) rotate(0deg);opacity:0}  
 15% {opacity:.8}  
 to {transform:translateY(-110vh) rotate(45deg);opacity:0}  
}  
footer {  
 color:#dba9af;  
 font-size:12px;  
 margin-top:40px;  
}  
@media(max-width:380px) {  
 .flap {  
  border-left:150px solid transparent;  
  border-right:150px solid transparent;  
 }  
 .memory-grid {grid-template-columns:1fr 1fr}  
}  
</style>  
</head>  
<body>  
<canvas id="stars"></canvas>  
<div class="glow one"></div>  
<div class="glow two"></div>  
<main>  
 <div class="small-title">✦ ♡ ✦</div>  
 <h1>رحلة إلى حكاية لنهاية العمر</h1>  
 <p class="subtitle">  
 في حكايات بتبدأ من غير ترتيب…<br>  
 وبتبقى أجمل صدفة في العمر.  
 </p>  
 <!-- شاشة الظرف -->  
 <section id="opening">  
  <div class="envelope-area">  
   <button class="envelope" id="envelope" aria-label="افتحي الظرف">  
    <div class="env-back"></div>  
    <div class="paper">  
     <div class="paper-art">A ♥ N</div>  
     <div class="paper-text">رسالة صغيرة من قلبي ليكي</div>  
    </div>  
    <div class="flap"></div>  
    <div class="pocket"></div>  
    <div class="seal">♥</div>  
   </button>  
  </div>  
  <div class="tap" id="tapText">  
   اضغطي على الظرف وافتحي رسالتك ❤️  
  </div>  
 </section>  
 <!-- بداية الحكاية -->  
 <section id="welcome" class="hidden fade">  
  <div class="card">  
   <div style="font-size:45px">💌</div>  
   <h2>يا عثلتي… ❤️</h2>  
   <p>  
   يمكن الكلام مش هيقدر يوصف كل اللي جوايا،  
   بس حبيت أعملك حاجة تفضل تفكرك إنك أجمل صدفة في عمري.  
   </p>  
   <p>  
   حرفين.. حكاية واحدة، ونفسي نفضل نكتبها سوا لنهاية العمر.  
   </p>  
   <button class="action" id="begin">  
    ندخل حكايتنا ❤️  
   </button>  
  </div>  
 </section>  
 <!-- النجوم والحروف -->  
 <section id="skySceneSection" class="hidden fade">  
  <div class="card" style="background:#260008;color:white;border-color:#8d263a">  
   <h2 style="color:#f1c18e">حرفين.. حكاية واحدة</h2>  
   <canvas id="lettersCanvas" width="550" height="260"></canvas>  
   <p class="sky-caption">  
   حرفين.. حكاية واحدة، ونفسي نفضل نكتبها سوا لنهاية العمر.  
   </p>  
   <button class="action" id="toMemories">  
    نفتكر حكايتنا ❤️  
   </button>  
  </div>  
 </section>  
 <!-- الذكريات -->  
 <section id="memories" class="hidden fade">  
  <div class="card">  
   <h2>تفاصيل صغيرة.. بس غالية عندي</h2>  
   <p>كل ذكرى فيهم ليها مكان خاص في قلبي.</p>  
   <div class="memory-grid">  
    <button class="memory-button"  
     data-message="17/11/2026… أول خناقة بينا. يمكن وقتها مكنّاش نعرف إن اليوم ده هيبقى بداية لحكاية مختلفة ومميزة.">  
     أول خناقة ❤️  
    </button>  
    <button class="memory-button"  
     data-message="20/12/2026… يوم الاعتراف اللي بدأ وسط كلام وخناقة، وانتهى باعترافنا لبعض إننا بنحب بعض.">  
     يوم الاعتراف 💌  
    </button>  
    <button class="memory-button"  
     data-message="بحب ضحكتنا وهزارنا، وكل مرة بنلاقي نفسنا بنضحك من قلبنا.">  
     ضحكتنا 😂  
    </button>  
    <button class="memory-button"  
     data-message="أنا بحب كل حاجة فيكي، طريقتك وكلامك وشخصيتك، وكل يوم بتأكدلي إنك مختلفة عن أي حد.">  
     كل حاجة فيكي ✨  
    </button>  
   </div>  
   <p id="memoryResult" class="memory-result">  
    اختاري ذكرى عشان تفتكريها معايا ❤️  
   </p>  
   <button class="action" id="toFuture">  
    نشوف اللي جاي ❤️  
   </button>  
  </div>  
 </section>  
 <!-- المستقبل -->  
 <section id="future" class="hidden fade">  
  <div class="card">  
   <div style="font-size:40px">🌙</div>  
   <h2>واللي جاي أحلى إن شاء الله</h2>  
   <p>  
   مش عارفين الأيام مخبية لينا إيه،  
   بس نفسي ربنا يكتب لنا الخير ويجمعنا في الوقت الصح.  
   </p>  
   <p>  
   ونفضل نختار بعض كل يوم،  
   ونبني حكاية نكون فخورين بيها.  
   </p>  
   <button class="action" id="toMusic">  
    اسمعي أغنيتنا 🎵  
   </button>  
  </div>  
 </section>  
 <!-- الأغنية -->  
 <section id="musicSection" class="hidden fade">  
  <div class="music-box">  
   <h2 style="color:#f0c18d">أغنيتنا ❤️</h2>  
   <p>أهواك – عبد الحليم حافظ</p>  
   <button class="action" id="playMusic">  
    شغّلي الأغنية 🎵  
   </button>  
   <div id="player" class="hidden">  
    <iframe  
     id="youtubeFrame"  
     title="أهواك - عبد الحليم حافظ"  
     allow="autoplay; encrypted-media; picture-in-picture"  
     allowfullscreen>  
    </iframe>  
   </div>  
   <p style="font-size:13px">  
    لو المشغل مش متاح، تقدري تفتحي الأغنية مباشرة.  
   </p>  
   <a style="color:#f2c78d"  
      href="https://youtu.be/Od6LJhVvNOI?si=JeYZccZmmpI2-7gV"  
      target="_blank" rel="noopener">  
      فتح الأغنية على YouTube  
   </a>  
   <br>  
   <button class="action" id="toFinal">  
    آخر حاجة عايز أقولها ليكي ❤️  
   </button>  
  </div>  
 </section>  
 <!-- النهاية -->  
 <section id="finalSection" class="hidden fade">  
  <div class="card">  
   <div style="font-size:45px">❤️</div>  
   <h2>إلى عثلتي..</h2>  
   <div id="finalText" class="final-message"></div>  
   <div style="font-size:45px;margin-top:20px;color:#a00022">  
    ♥  
   </div>  
   <p style="color:#820018">  
    A ♡ N  
   </p>  
  </div>  
 </section>  
 <footer>  
  حكاية نفسي تفضل مكملة لنهاية العمر ❤️  
 </footer>  
</main>  
<script>  
/* النجوم في خلفية الصفحة */  
const starCanvas=document.getElementById("stars");  
const starCtx=starCanvas.getContext("2d");  
let stars=[];  
function resizeStars(){  
 starCanvas.width=window.innerWidth;  
 starCanvas.height=window.innerHeight;  
 stars=[];  
 for(let i=0;i<120;i++){  
  stars.push({  
   x:Math.random()*starCanvas.width,  
   y:Math.random()*starCanvas.height,  
   size:Math.random()*1.8+.3,  
   alpha:Math.random(),  
   speed:Math.random()*.015+.003  
  });  
 }  
}  
function drawStars(){  
 starCtx.clearRect(0,0,starCanvas.width,starCanvas.height);  
 stars.forEach(s=>{  
  s.alpha+=s.speed;  
  if(s.alpha>1||s.alpha<.15) s.speed*=-1;  
  starCtx.beginPath();  
  starCtx.arc(s.x,s.y,s.size,0,Math.PI*2);  
  starCtx.fillStyle=`rgba(255,220,210,${s.alpha})`;  
  starCtx.shadowBlur=8;  
  starCtx.shadowColor="#ff4968";  
  starCtx.fill();  
 });  
 requestAnimationFrame(drawStars);  
}  
window.addEventListener("resize",resizeStars);  
resizeStars();  
drawStars();  
  
/* أدوات التنقل */  
const $=id=>document.getElementById(id);  
function show(id){  
 $(id).classList.remove("hidden");  
 $(id).scrollIntoView({  
  behavior:"smooth",  
  block:"center"  
 });  
}  
  
/* تشغيل الأغنية تلقائياً مع دعم التفاعل الأول */  
let musicStarted = false;  
const ytUrl = "https://www.youtube-nocookie.com/embed/Od6LJhVvNOI?autoplay=1&playsinline=1&controls=1&rel=0";  
  
function startMusicAuto(){  
 const frame = $("youtubeFrame");  
 if(!frame.src){  
  frame.src = ytUrl;  
 }  
 $("player").classList.remove("hidden");  
 $("playMusic").textContent = "مشغل الأغنية ❤️";  
 musicStarted = true;  
}  
  
window.addEventListener("load", () => {  
 startMusicAuto();  
});  
  
function handleFirstInteraction(){  
 if(!musicStarted){  
  startMusicAuto();  
 }  
}  
document.addEventListener("pointerdown", handleFirstInteraction, { once: true });  
document.addEventListener("keydown", handleFirstInteraction, { once: true });  
  
/* فتح الظرف */  
$("envelope").addEventListener("click",()=>{  
 startMusicAuto();  
 const env=$("envelope");  
 if(env.classList.contains("open"))return;  
 env.classList.add("open");  
 $("tapText").textContent="رسالتك بتظهر... ❤️";  
 setTimeout(()=>{  
  $("opening").classList.add("hidden");  
  show("welcome");  
 },1200);  
});  
  
/* بداية الرحلة */  
$("begin").addEventListener("click",()=>{  
 show("skySceneSection");  
 startLettersAnimation();  
});  
  
/* رسم الحروف بالنجوم */  
let animationStarted=false;  
function startLettersAnimation(){  
 if(animationStarted)return;  
 animationStarted=true;  
 const canvas=$("lettersCanvas");  
 const ctx=canvas.getContext("2d");  
 const W=canvas.width;  
 const H=canvas.height;  
 const points=[];  
 function addTextPoints(text,x,y,size){  
  const temp=document.createElement("canvas");  
  temp.width=W;  
  temp.height=H;  
  const t=temp.getContext("2d");  
  t.fillStyle="white";  
  t.font=`bold ${size}px Georgia`;  
  t.textAlign="center";  
  t.textBaseline="middle";  
  t.fillText(text,x,y);  
  const data=t.getImageData(0,0,W,H).data;  
  for(let py=0;py<H;py+=5){  
   for(let px=0;px<W;px+=5){  
    if(data[(py*W+px)*4+3]>100){  
     points.push({x:px,y:py});  
    }  
   }  
  }  
 }  
 addTextPoints("A",145,120,145);  
 addTextPoints("N",405,120,145);  
 let particles=points.map(p=>({  
  x:Math.random()*W,  
  y:Math.random()*H,  
  tx:p.x,  
  ty:p.y,  
  size:Math.random()*1.5+1  
 }));  
 const start=performance.now();  
 function animate(now){  
  const elapsed=now-start;  
  ctx.clearRect(0,0,W,H);  
  let progress=Math.min(elapsed/2600,1);  
  progress=1-Math.pow(1-progress,3);  
  particles.forEach(p=>{  
   p.x+=(p.tx-p.x)*.045;  
   p.y+=(p.ty-p.y)*.045;  
   ctx.beginPath();  
   ctx.arc(p.x,p.y,p.size,0,Math.PI*2);  
   ctx.fillStyle=`rgba(255,220,190,${.5+Math.random()*.5})`;  
   ctx.shadowBlur=12;  
   ctx.shadowColor="#ff3156";  
   ctx.fill();  
  });  
  if(progress<1){  
   requestAnimationFrame(animate);  
  }else{  
   drawCenterHeart(ctx,W,H);  
  }  
 }  
 requestAnimationFrame(animate);  
}  
function drawCenterHeart(ctx,W,H){  
 let t=0;  
 function pulse(){  
  ctx.clearRect(245,65,60,130);  
  let scale=1+Math.sin(t)*.09;  
  t+=.09;  
  ctx.save();  
  ctx.translate(W/2,H/2);  
  ctx.scale(scale,scale);  
  ctx.fillStyle="#ff4261";  
  ctx.shadowBlur=20;  
  ctx.shadowColor="#ff1747";  
  ctx.font="38px Arial";  
  ctx.textAlign="center";  
  ctx.fillText("♥",0,12);  
  ctx.restore();  
  requestAnimationFrame(pulse);  
 }  
 pulse();  
}  
  
/* الذكريات */  
$("toMemories").addEventListener("click",()=>{  
 show("memories");  
});  
document.querySelectorAll("[data-message]").forEach(button=>{  
 button.addEventListener("click",()=>{  
  $("memoryResult").textContent=button.dataset.message;  
 });  
});  
  
/* المستقبل */  
$("toFuture").addEventListener("click",()=>{  
 show("future");  
});  
$("toMusic").addEventListener("click",()=>{  
 show("musicSection");  
});  
  
/* الموسيقى */  
$("playMusic").addEventListener("click",()=>{  
 startMusicAuto();  
});  
  
/* الرسالة النهائية */  
const message=  
"بحبك ي عثلتي ي اجمل حاجه واحلى صدفه ف عمري وبحب وجودك معايا خليكي دايما معايا ومتسيبينيش ابدا ويارب تكون سنه سعيده عليكي ي عمري وكل حياتي وتحققي كل اللي نفسك فيه ونكون مع بعض ف اقرب وقت ان شاءالله وربنا يقدرني واخليكي دايما مبسوطه ي اغلى من عمري، وان شاءالله نكون مع بعض لنهاية عمرنا\nبحبك.";  
$("toFinal").addEventListener("click",()=>{  
 show("finalSection");  
 const output=$("finalText");  
 output.textContent="";  
 let i=0;  
 function typeText(){  
  if(i<message.length){  
   output.textContent+=message.charAt(i);  
   i++;  
   setTimeout(typeText,38);  
  }  
 }  
 typeText();  
});  
  
/* قلوب متحركة */  
setInterval(()=>{  
 const heart=document.createElement("div");  
 heart.className="heart-float";  
 heart.textContent=Math.random()>.5?"♥":"♡";  
 heart.style.left=Math.random()*100+"%";  
 heart.style.fontSize=(15+Math.random()*20)+"px";  
 document.body.appendChild(heart);  
 setTimeout(()=>heart.remove(),7200);  
},900);  
</script>  
</body>  
</html>  
