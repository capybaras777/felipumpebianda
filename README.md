<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Charadas Parce-San</title>
<meta name="claude:search" content="Juego de charadas para jugar en grupo desde el celular. Eliges categorías (Colombia, Japón, Naruto, Anime, Psicología), pones un cronómetro y actúas las palabras sin hablar. Estilo colorido mezclando la bandera de Colombia con carteles japoneses. Similar a Heads Up o Charadas.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Dela+Gothic+One&family=Nunito:wght@600;800&display=swap">
<style>
:root{--bg:#f6f1e4;--ink:#161a33;--y:#ffcf2e;--b:#2146c7;--r:#e63946;--g:#1f9d63;--card:#fff;--mut:#5c6080;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121528;--ink:#f6f1e4;--card:#1d2142;--mut:#a3a8cc}}
*{box-sizing:border-box}html{height:100%}
body{margin:0;min-height:100%;background:var(--bg);color:var(--ink);font-family:Nunito,system-ui,sans-serif;font-weight:600}
h1,h2,.big{font-family:"Dela Gothic One",Impact,sans-serif;font-weight:400;margin:0}
main{max-width:480px;margin:0 auto;padding:20px 18px 28px;min-height:100vh;display:flex;flex-direction:column;gap:16px}
.flag{height:10px;border-radius:5px;background:linear-gradient(90deg,var(--y) 50%,var(--b) 50% 75%,var(--r) 75%)}
h1{font-size:2.3rem;line-height:1.05}
p{margin:0;color:var(--mut)}
.cats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.cat{border:3px solid var(--ink);background:var(--card);color:var(--ink);border-radius:14px;padding:12px;text-align:left;font:inherit;font-weight:800;cursor:pointer;display:flex;flex-direction:column;gap:2px}
.cat small{font-weight:600;color:var(--mut)}
.cat .em{font-size:1.6rem}
.cat[aria-pressed=true]{background:var(--y);color:#161a33;box-shadow:4px 4px 0 var(--ink)}
.cat[aria-pressed=true] small{color:#161a33}
.row{display:flex;gap:8px}
.chip{flex:1;border:3px solid var(--ink);background:var(--card);color:var(--ink);border-radius:12px;padding:10px;font:inherit;font-weight:800;cursor:pointer}
.chip[aria-pressed=true]{background:var(--b);color:#fff}
.btn{border:3px solid var(--ink);background:var(--r);color:#fff;border-radius:16px;padding:16px;font-family:"Dela Gothic One",sans-serif;font-size:1.3rem;cursor:pointer;box-shadow:5px 5px 0 var(--ink)}
.btn:active{transform:translate(3px,3px);box-shadow:2px 2px 0 var(--ink)}
.btn:disabled{opacity:.4}
.sec{background:transparent;color:var(--ink);box-shadow:none;font-size:1rem}
label.t{font-weight:800}
#play{display:none;flex:1}
.top{display:flex;justify-content:space-between;align-items:center}
.time{font-family:"Dela Gothic One",sans-serif;font-size:2.4rem}
.time.low{color:var(--r)}
.bar{height:12px;border-radius:6px;background:var(--card);border:2px solid var(--ink);overflow:hidden}
.bar i{display:block;height:100%;background:var(--y);width:100%;transition:width 1s linear}
.card{flex:1;min-height:240px;border:4px solid var(--ink);border-radius:22px;background:var(--b);color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px;gap:12px;box-shadow:7px 7px 0 var(--ink)}
.card.ok{background:var(--g)}.card.no{background:var(--r)}
.card .tag{background:var(--y);color:#161a33;border-radius:20px;padding:4px 12px;font-weight:800}
.big{font-size:clamp(1.8rem,9vw,2.8rem);line-height:1.1;word-break:break-word}
.act{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.act .btn{background:var(--r)}.act .btn.ok{background:var(--g)}
#end{display:none}
.score{font-size:2.6rem;color:var(--b)}
ul{list-style:none;padding:0;margin:0;display:flex;flex-direction:column;gap:6px}
li{background:var(--card);border:2px solid var(--ink);border-radius:10px;padding:8px 12px;display:flex;justify-content:space-between}
li.ok b{color:var(--g)}li.no b{color:var(--r)}
.hint{font-size:.9rem}
textarea{width:100%;border:3px solid var(--ink);border-radius:12px;padding:10px;font:inherit;background:var(--card);color:var(--ink);resize:vertical;margin-top:6px;-webkit-user-select:text;user-select:text}
#word{flex:1;display:flex;align-items:center;justify-content:center;width:100%}
.side{display:flex;justify-content:space-between;width:100%;margin-top:0;font-weight:800}
.side span{background:rgba(0,0,0,.28);border-radius:12px;padding:6px 12px}
.card{transition:transform .08s linear}
label.sw{display:flex;gap:10px;align-items:center;font-weight:800}
label.sw input{width:24px;height:24px;accent-color:var(--b)}
button:focus-visible{outline:4px solid var(--y);outline-offset:2px}
body{touch-action:manipulation;-webkit-user-select:none;user-select:none}
.side span{font-size:1.1rem;color:#fff}
.side span:first-child{background:var(--r)}
.side span:last-child{background:var(--g)}
@media (prefers-reduced-motion:reduce){.bar i{transition:none}}
@media (orientation:landscape){
 main{max-width:none;padding:8px 16px;gap:8px}
 .flag{height:6px}
 h1{font-size:1.8rem}
 .cats{grid-template-columns:repeat(3,1fr)}
 .cat{padding:8px}
 #play{gap:8px!important}
 .time{font-size:1.6rem}
 .card{min-height:0;padding:10px;box-shadow:5px 5px 0 var(--ink);cursor:pointer}
 .big{font-size:clamp(2rem,13vh,4rem)}
 .act .btn{padding:8px;font-size:1rem;box-shadow:3px 3px 0 var(--ink)}
 .hint{margin:0}
}
</style>
</head>
<body>
<main>
 <div class="flag"></div>

 <section id="menu" style="display:flex;flex-direction:column;gap:16px">
  <h1>Charadas<br>Parce-San</h1>
  <p>Actúa sin hablar y que tu equipo adivine. De Medellín a Konoha.</p>
  <div class="cats" id="cats"></div>
  <div>
   <label class="t">Tiempo por ronda</label>
   <div class="row" id="times" style="margin-top:6px"></div>
  </div>
  
  <div><label class="t">Equipos</label><div class="row" id="teams" style="margin-top:6px"></div></div>
  <label class="sw"><input type="checkbox" id="pen"> Pasar resta 1 punto</label>
  <label class="sw"><input type="checkbox" id="norep" checked> No repetir palabras entre turnos</label>
  <label class="sw"><input type="checkbox" id="tilt"> Modo inclinación (aciertar hacia la derecha, pasar a la izquierda)</label>
  <div><label class="t" for="mw">Mis palabras (una por línea)</label><textarea id="mw" rows="5" placeholder="Mi profe de psicología&#10;Hacer fila en la U&#10;Mi tío bailando"></textarea><p class="hint" style="margin-top:4px">Se guardan en este navegador y aparecen como la categoría «Mis palabras».</p></div>
  <button class="btn" id="go">¡A jugar!</button>
  <p class="hint">Pon el celular acostado (horizontal). Toca el lado derecho de la tarjeta cuando acierten y el lado izquierdo para pasar.</p>
 </section>

 <section id="play" style="flex-direction:column;gap:14px">
  <div class="top"><span class="time" id="tm">60</span><span id="tn" class="big" style="font-size:1.2rem"></span><button class="chip" id="back" style="flex:none;padding:6px 12px">✕ Menú</button><span id="sc" class="big" style="font-size:1.4rem">0 ✓</span></div>
  <div class="bar"><i id="br"></i></div>
  <p class="hint" id="st"></p>
  <div class="card" id="card"><span class="tag" id="tag"></span><div class="big" id="word"></div><div class="side"><span>← Paso</span><span>Acertó →</span></div></div>
  <div class="act">
   <button class="btn" id="skip">Paso</button>
   <button class="btn ok" id="hit">¡Acertó!</button>
  </div>
 </section>

 <section id="end" style="flex-direction:column;gap:14px">
  <h2>Se acabó</h2>
  <div class="score big" id="fin"></div>
  <p id="mk" class="hint"></p>
  <ul id="log"></ul>
  <button class="btn" id="again">Otra ronda</button>
  <button class="btn sec" id="home">Cambiar categorías</button>
 </section>
</main>

<script>
const D={
 col:{n:"Colombia",e:"🇨🇴",w:["Arepa","Bandeja paisa","Empanada","Sancocho","Aguardiente","Café con pandebono","Chiva rumbera","Cumbia","Vallenato","Sombrero vueltiao","Carnaval de Barranquilla","Feria de las Flores","Juan Valdez","Shakira bailando","Metro de Medellín","Transmilenio lleno","Cartagena en coche de caballos","Tinto","Pelar una mazorca","Jugar tejo","Hacer una fila para el bus","Ruana en Bogotá","Vender en el semáforo","Fiesta de diciembre con natilla","Novena de aguinaldos","Echar carreta","Cabalgata","Vender minutos","Ver a la Selección","Montar cicla en ciclovía","Pedir una cerveza en la tienda","Carriel y poncho","Cantar «ay, mamacita»","Hacer un pastel de yuca","Pasar por un trancón","Regatear en la plaza","Tomar aguapanela","Bailar salsa en Cali","Tomar guarapo","Pasar la nevera de icopor"]},
 jap:{n:"Japón",e:"🗾",w:["Sushi","Ramen","Comer con palillos","Hacer una reverencia","Samurái","Ninja","Geisha","Kimono","Monte Fuji","Tren bala","Sumo","Karaoke","Origami","Sakura","Maneki-neko","Tomar sake","Ceremonia del té","Karate","Judo","Tokio apretado en el metro","Pachinko","Tamagotchi","Pikachu","Godzilla","Bonsái","Onigiri","Máquina expendedora","Dar la mano con timidez","Escuchar un terremoto","Pescar con caña","Quitarse los zapatos","Cuarto con tatami","Tocar un taiko","Lanzar un shuriken","Cosplay","Tomar un baño onsen","Comer fideos haciendo ruido","Dormir en el tren","Sorber ramen","Saludar a Kamen Rider"]},
 nar:{n:"Naruto",e:"🍥",w:["Naruto","Sasuke","Sakura","Kakashi","Itachi","Hinata","Rock Lee","Gaara","Jiraiya","Orochimaru","Tsunade","Shikamaru","Choji comiendo","Rasengan","Chidori","Kage Bunshin","Sharingan","Byakugan","Modo sabio","Kyubi","Ichiraku Ramen","Akatsuki","Hokage","Susanoo","Amaterasu","Tsukuyomi","Sellos de mano","Correr como ninja","Kunai","Jutsu del fuego","Jutsu de sapo","Hacer el ninjutsu sexy","Pain","Madara","Obito","Neji","Kiba y Akamaru","Sai dibujando","Konohamaru","Tobi","Maito Gai"]},
 ani:{n:"Anime",e:"⚡",w:["Goku","Vegeta","Kamehameha","Luffy estirándose","Zoro con tres espadas","Sailor Moon","Pikachu","Totoro","Chihiro","Tanjiro","Nezuko con bambú","Eren Jaeger","Levi","Deku","All Might","Light Yagami","L comiendo dulces","Doraemon","Shin-chan","Heidi","Candy Candy","Los Caballeros del Zodiaco","Naruto corriendo","Gon y Killua","Saitama","Mikasa","Hacer una transformación","Gritar un ataque","Llorar a mares estilo anime","Cara de sorpresa exagerada","Girl mágica","Mecha gigante","Poner cara de tsundere","Sonrojarse","Hacer un opening","Cosplay de anime","Pelea de espadas","Chibi","Un fan en una convención","Un villano riéndose"]},
 psi:{n:"Psicología",e:"🧠",w:["Freud con su diván","Terapia en el sofá","Pavlov y el perro","Ansiedad","Tomar apuntes de un paciente","Hipnosis con péndulo","Test de Rorschach","Abrazo terapéutico","Llorar en terapia","Respirar profundo","Meditar","Cara de empatía","Escuchar activamente","Procrastinar","Sueño y pesadilla","Tic nervioso","Miedo a las alturas","Fobia a las arañas","Ira reprimida","Síndrome del impostor","Timidez","Efecto placebo","Dormir mal por estrés","Memoria olvidadiza","Conductismo","Rata en laberinto","Mi mamá regañando","Ego gigante","Persona dividida en dos","Hacer mindfulness","Estar en negación","Burnout","Procesar una pérdida","Apego ansioso","Encuesta psicológica","Psicólogo cruzando las piernas","Terapia de pareja","Cara de «¿y eso cómo te hizo sentir?»","Test de personalidad","Estrés antes de un parcial"]}
};
const $=id=>document.getElementById(id);
const lines=s=>s.split("\n").map(x=>x.trim()).filter(Boolean);
D.op={n:"One Piece",e:"🏴‍☠️",w:["Luffy estirándose","Gomu Gomu no Pistol","Zoro con tres espadas","Sanji enamorado","Sanji fumando","Nami contando berries","Usopp mintiendo","Chopper","Robin cruzando los brazos","Franky haciendo la pose SUPER","Brook: Yohohoho","Jinbe","Ace","Sombrero de paja","Thousand Sunny","Fruta del diablo","Haki del rey","Gear 5 riendo","Barbablanca","Shanks","Mihawk","Buggy el payaso","Crocodile de arena","Trafalgar Law","Comer carne gigante","Marines persiguiendo","Den Den Mushi","Boa Hancock","Rey de los piratas","Cartel de recompensa","Navegar en una tormenta","Ser un pirata","Nadar con fruta del diablo","Gritar «Tengo hambre»"]};
D.fma={n:"Fullmetal Alchemist",e:"⚗️",w:["Edward Elric","Alphonse en armadura","Alquimia con palmadas","Automail","Piedra filosofal","Roy Mustang chasqueando","Riza Hawkeye","Winry con llave inglesa","Hohenheim","Envy","Gluttony","Lust","Greed","Pride","King Bradley","Scar","Mei Chang y Xiao-Mei","Ling Yao","La Puerta de la Verdad","Círculo de transmutación","Intercambio equivalente","Mamá Trisha","Homunculus","Ed enojándose por ser bajito","Armadura vacía","Alquimista estatal","Maes Hughes con fotos de su hija","Izumi Curtis","Ouroboros","Transmutar un objeto"]};
D.sem={n:"Semillero",e:"🌱",w:["Leydi","Bianda","Felipe","Carlos","Sofia","Keren","Daniel","Maria Lucia","Paola","Angel","Natalia","Sara"].map(x=>"Imita a "+x)};
let saved="";try{saved=localStorage.getItem("charadas_mine")||""}catch(e){}
D.mine={n:"Mis palabras",e:"✏️",w:lines(saved)};
const sel=new Set(["col","jap","nar"]);let secs=60;
const cats=$("cats");
for(const k in D){const b=document.createElement("button");b.className="cat";b.setAttribute("aria-pressed",sel.has(k));b.innerHTML=`<span class="em">${D[k].e}</span>${D[k].n}<small>${D[k].w.length} palabras</small>`;
 b.onclick=()=>{sel.has(k)?sel.delete(k):sel.add(k);b.setAttribute("aria-pressed",sel.has(k));$("go").disabled=!sel.size};cats.appendChild(b)}
const mw=$("mw"),mb=cats.lastChild;
function syncMine(save){D.mine.w=lines(mw.value);mb.querySelector("small").textContent=D.mine.w.length+" palabras";
 if(D.mine.w.length&&save&&!sel.has("mine")){sel.add("mine");mb.setAttribute("aria-pressed",true)}
 if(!D.mine.w.length){sel.delete("mine");mb.setAttribute("aria-pressed",false)}
 $("go").disabled=!sel.size;
 if(save)try{localStorage.setItem("charadas_mine",mw.value)}catch(e){}}
mw.value=saved;syncMine(false);if(D.mine.w.length){sel.add("mine");mb.setAttribute("aria-pressed",true)}
mw.oninput=()=>syncMine(true);
const times=$("times");
[30,45,60,90,120].forEach(t=>{const b=document.createElement("button");b.className="chip";b.textContent=t+" s";b.setAttribute("aria-pressed",t==secs);b.onclick=()=>{secs=t;[...times.children].forEach(c=>c.setAttribute("aria-pressed",c===b))};times.appendChild(b)});

let deck=[],cur,left,timer,score,log;
let nTeams=1,turn=0,tot=[0,0],fresh=true;
[1,2].forEach(n=>{const b=document.createElement("button");b.className="chip";b.textContent=n==1?"Todos juntos":"2 equipos";b.setAttribute("aria-pressed",n==1);b.onclick=()=>{nTeams=n;[...$("teams").children].forEach(c=>c.setAttribute("aria-pressed",c===b))};$("teams").appendChild(b)});
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
function show(id){["menu","play","end"].forEach(s=>$(s).style.display=s==id?"flex":"none")}
function build(){deck=[];sel.forEach(k=>D[k].w.forEach(w=>deck.push({w,k})));shuffle(deck)}
function next(){if(!deck.length)build();cur=deck.pop();$("word").textContent=cur.w;$("tag").textContent=D[cur.k].e+" "+D[cur.k].n}
function flash(c){const el=$("card");el.className="card "+c;setTimeout(()=>el.className="card",250)}
function start(){playing=true;armed=false;base=null;lastEv=0;$("st").textContent="";setTimeout(()=>{if(playing&&tiltOn&&!lastEv)$("st").textContent="No detecto el sensor de movimiento. Abre la página en Chrome o usa los botones."},2000);if(fresh||!deck.length||!$("norep").checked)build();fresh=false;$("tn").textContent=nTeams>1?"Equipo "+(turn%nTeams+1):"";score=0;log=[];left=secs;$("sc").textContent="0 ✓";show("play");tick();next();
 clearInterval(timer);timer=setInterval(()=>{left--;tick();if(left<=0)finish()},1000)}
function tick(){$("tm").textContent=left;$("tm").classList.toggle("low",left<=10);$("br").style.width=(left/secs*100)+"%"}
function mark(ok){if(ok)score++;else if($("pen").checked&&score>0)score--;log.push({w:cur.w,ok});$("sc").textContent=score+" ✓";flash(ok?"ok":"no");if(navigator.vibrate)try{navigator.vibrate(ok?40:[20,30,20])}catch(e){}next()}
function finish(){playing=false;$("card").style.transform="";clearInterval(timer);tot[turn%nTeams]+=score;$("fin").textContent=(nTeams>1?"Equipo "+(turn%nTeams+1)+": ":"")+score+(score==1?" punto":" puntos");$("mk").textContent=nTeams>1?"Marcador – Equipo 1: "+tot[0]+" | Equipo 2: "+tot[1]:"";$("again").textContent=nTeams>1?"Turno del Equipo "+((turn+1)%nTeams+1):"Otra ronda";
 $("log").innerHTML=log.map(l=>`<li class="${l.ok?"ok":"no"}"><span>${l.w}</span><b>${l.ok?"✓":"pasó"}</b></li>`).join("");show("end")}
let tiltOn=false,armed=false,playing=false,base=null,lastEv=0;
function onTilt(e){if(!playing||!tiltOn||e.gamma==null)return;lastEv=Date.now();if(base===null)base=e.gamma;const g=e.gamma-base;$("st").textContent="Inclinación: "+Math.round(g)+"°";
 $("card").style.transform=`rotate(${Math.max(-25,Math.min(25,g/3))}deg)`;
 if(!armed){if(Math.abs(g)<18)armed=true;return}
 if(g>30){armed=false;mark(true)}else if(g<-30){armed=false;mark(false)}}
async function begin(){tiltOn=$("tilt").checked&&"DeviceOrientationEvent" in window;
 if(tiltOn&&typeof DeviceOrientationEvent.requestPermission=="function"){try{tiltOn=(await DeviceOrientationEvent.requestPermission())=="granted"}catch(e){tiltOn=false}}
 start()}
async function lockLand(){try{const d=document.documentElement;if(d.requestFullscreen&&document.fullscreenEnabled)await d.requestFullscreen()}catch(e){}try{if(screen.orientation&&screen.orientation.lock)await screen.orientation.lock("landscape")}catch(e){}}
$("go").onclick=()=>{turn=0;tot=[0,0];fresh=true;begin();setTimeout(lockLand,0)};$("again").onclick=()=>{turn++;start()};
let bt;$("back").onclick=()=>{const b=$("back");if(b.dataset.s){clearTimeout(bt);delete b.dataset.s;b.textContent="✕ Menú";playing=false;clearInterval(timer);try{document.exitFullscreen()}catch(e){}show("menu")}else{b.dataset.s=1;b.textContent="¿Salir? Toca otra vez";bt=setTimeout(()=>{delete b.dataset.s;b.textContent="✕ Menú"},3000)}};
$("card").onclick=e=>{const r=e.currentTarget.getBoundingClientRect();mark(e.clientX>r.left+r.width/2)};$("home").onclick=()=>show("menu");
$("hit").onclick=()=>mark(true);$("skip").onclick=()=>mark(false);
document.addEventListener("keydown",e=>{if($("play").style.display!="flex")return;if(e.key=="ArrowRight")mark(true);if(e.key=="ArrowLeft")mark(false)});
window.addEventListener("deviceorientation",onTilt);
</script>
</body>
</html>
