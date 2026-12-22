
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>GALACTIC STRIKE</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#030817;color:white;
 font-family:Arial,sans-serif;text-align:center;
}
.game{max-width:850px;width:96%;margin:15px auto}
h1{color:#48ddff;text-shadow:0 0 15px #008cff}
.hud{
 display:flex;justify-content:space-around;
 background:#14243e;padding:13px;
 border-radius:10px;margin-bottom:10px;
}
canvas{
 width:100%;display:block;
 background:#050b20;border:2px solid #267bb9;
 border-radius:10px;touch-action:none;
}
button{
 background:#164c80;color:white;
 border:1px solid #59bfff;
 padding:12px 20px;margin:7px;
 border-radius:9px;font-size:17px;
 font-weight:bold;cursor:pointer;
}
button:active{background:#268bd2}
#message{color:#52eaff;font-weight:bold}
@media(max-width:500px){
 h1{font-size:22px}.hud{font-size:12px}
 button{padding:12px}
}
</style>
</head>
<body>
<div class="game">
<h1>🚀 GALACTIC STRIKE</h1>

<div class="hud">
<span>SCORE: <b id="score">0</b></span>
<span>HP: <b id="hp">100</b></span>
<span>STAGE: <b id="stage">1</b></span>
</div>

<canvas id="game" width="800" height="700"></canvas>

<div>
<button id="start">▶ START</button>
<button id="pause">Ⅱ PAUSE</button>
</div>

<div>
<button id="left">◀</button>
<button id="fire">🔥 FIRE</button>
<button id="right">▶</button>
<button id="shield">🛡 SHIELD</button>
</div>

<p>PC：← → 移動 / SPACE 攻撃 / SHIFT シールド</p>
<p id="message">STARTを押してゲーム開始！</p>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
const W=800,H=700;
const $=id=>document.getElementById(id);

let player={x:400,y:610,hp:100};
let bullets=[],enemies=[],enemyBullets=[],particles=[];
let stars=[];
let score=0,stage=1,shield=100;
let running=false,paused=false,gameOver=false;
let frame=0,shotTimer=0,boss=null,bossHP=0;
let keys={},touch={};

for(let i=0;i<180;i++){
 stars.push({
  x:Math.random()*W,
  y:Math.random()*H,
  speed:Math.random()*3+1,
  size:Math.random()*2+1
 });
}

function message(t){$("message").textContent=t}

function updateHUD(){
 $("score").textContent=score;
 $("hp").textContent=player.hp;
 $("stage").textContent=stage;
}

function explosion(x,y,color){
 for(let i=0;i<25;i++){
  let a=Math.random()*Math.PI*2;
  let s=Math.random()*5+1;
  particles.push({
   x,y,vx:Math.cos(a)*s,
   vy:Math.sin(a)*s,life:30,color
  });
 }
}

function reset(){
 player={x:400,y:610,hp:100};
 bullets=[];enemies=[];enemyBullets=[];particles=[];
 score=0;stage=1;shield=100;
 boss=null;bossHP=0;frame=0;
 shotTimer=0;gameOver=false;
 paused=false;running=true;
 message("MISSION START!");
 updateHUD();
}

function enemySpawn(){
 enemies.push({
  x:Math.random()*700+50,y:-30,
  hp:Math.random()<.2?3:1,
  speed:2+stage*.25,timer:100
 });
}

function bossSpawn(){
 boss={x:400,y:100,phase:0};
 bossHP=100+stage*30;
 message("⚠ BOSS APPROACH!");
}

function drawShip(x,y,color,enemy=false){
 ctx.save();
 ctx.translate(x,y);
 ctx.fillStyle=color;
 ctx.shadowColor=color;
 ctx.shadowBlur=20;
 ctx.beginPath();
 if(enemy){
  ctx.moveTo(0,25);ctx.lineTo(30,-15);
  ctx.lineTo(0,-8);ctx.lineTo(-30,-15);
 }else{
  ctx.moveTo(0,-30);ctx.lineTo(25,25);
  ctx.lineTo(0,12);ctx.lineTo(-25,25);
 }
 ctx.closePath();ctx.fill();
 ctx.fillStyle="white";
 ctx.fillRect(-5,-7,10,13);
 ctx.restore();
}

function background(){
 let g=ctx.createLinearGradient(0,0,0,H);
 g.addColorStop(0,"#03091d");
 g.addColorStop(1,"#131b39");
 ctx.fillStyle=g;ctx.fillRect(0,0,W,H);

 stars.forEach(s=>{
  s.y+=s.speed;
  if(s.y>H)s.y=0;
  ctx.fillStyle="rgba(170,220,255,.8)";
  ctx.fillRect(s.x,s.y,s.size,s.size);
 });
}

function update(){
 if(!running||paused||gameOver)return;
 frame++;

 if(keys.ArrowLeft||keys.a||touch.left)player.x-=6;
 if(keys.ArrowRight||keys.d||touch.right)player.x+=6;

 player.x=Math.max(30,Math.min(W-30,player.x));

 if(keys[" "]||touch.fire){
  if(shotTimer<=0){
   bullets.push({x:player.x-12,y:player.y,v:12});
   bullets.push({x:player.x+12,y:player.y,v:12});
   shotTimer=9;
  }
 }
 if(shotTimer>0)shotTimer--;

 if(keys.Shift||touch.shield){
  if(shield>0)shield=Math.max(0,shield-.5);
 }else shield=Math.min(100,shield+.1);

 if(!boss&&frame%Math.max(25,80-stage*5)===0)
  enemySpawn();

 if(!boss&&score>=stage*150)bossSpawn();

 bullets.forEach(b=>b.y-=b.v);
 bullets=bullets.filter(b=>b.y>0);

 enemies.forEach(e=>{
  e.y+=e.speed;e.timer--;
  if(e.timer<=0){
   enemyBullets.push({x:e.x,y:e.y,v:5});
   e.timer=130;
  }
 });

 enemyBullets.forEach(b=>b.y+=b.v);

 for(let i=enemies.length-1;i>=0;i--){
  let e=enemies[i];
  if(Math.abs(e.x-player.x)<28&&Math.abs(e.y-player.y)<35){
   explosion(e.x,e.y,"red");
   enemies.splice(i,1);player.hp-=15;
  }else if(e.y>H){
   enemies.splice(i,1);player.hp-=5;
  }
 }

 for(let i=enemyBullets.length-1;i>=0;i--){
  let b=enemyBullets[i];
  if(Math.abs(b.x-player.x)<25&&Math.abs(b.y-player.y)<30){
   enemyBullets.splice(i,1);
   if(shield>0)shield=Math.max(0,shield-15);
   else player.hp-=10;
  }else if(b.y>H)enemyBullets.splice(i,1);
 }

 for(let bi=bullets.length-1;bi>=0;bi--){
  let b=bullets[bi],hit=false;

  for(let i=enemies.length-1;i>=0;i--){
   let e=enemies[i];
   if(Math.abs(b.x-e.x)<30&&Math.abs(b.y-e.y)<25){
    e.hp--;hit=true;
    if(e.hp<=0){
     explosion(e.x,e.y,"orange");
     enemies.splice(i,1);score+=10;
    }
    break;
   }
  }

  if(boss&&!hit&&Math.abs(b.x-boss.x)<130&&Math.abs(b.y-boss.y)<65){
   bossHP--;hit=true;
   if(bossHP<=0){
    explosion(boss.x,boss.y,"orange");
    boss=null;score+=250;stage++;
    player.hp=Math.min(100,player.hp+20);
    shield=100;enemies=[];enemyBullets=[];
    message("BOSS DEFEATED!");
   }
  }
  if(hit)bullets.splice(bi,1);
 }

 if(boss){
  boss.phase+=.03;
  boss.x=400+Math.sin(boss.phase)*220;
  if(frame%35===0){
   enemyBullets.push({x:boss.x,y:boss.y+50,v:6});
  }
 }

 particles.forEach(p=>{
  p.x+=p.vx;p.y+=p.vy;p.life--;
 });
 particles=particles.filter(p=>p.life>0);

 if(player.hp<=0){
  player.hp=0;gameOver=true;
  message("GAME OVER - SCORE: "+score);
 }
 updateHUD();
}

function draw(){
 background();

 bullets.forEach(b=>{
  ctx.shadowBlur=15;ctx.shadowColor="#00ffff";
  ctx.fillStyle="#aaffff";
  ctx.fillRect(b.x-3,b.y-15,6,22);
  ctx.shadowBlur=0;
 });

 enemies.forEach(e=>{
  drawShip(e.x,e.y,"#ff486c",true);
  ctx.fillStyle="#222";
  ctx.fillRect(e.x-20,e.y-30,40,5);
  ctx.fillStyle="#ffca50";
  ctx.fillRect(e.x-20,e.y-30,40*e.hp/3,5);
 });

 enemyBullets.forEach(b=>{
  ctx.fillStyle="#ff5577";
  ctx.beginPath();ctx.arc(b.x,b.y,6,0,Math.PI*2);ctx.fill();
 });

 if(boss){
  drawShip(boss.x,boss.y,"#b82f74",true);
  ctx.fillStyle="red";ctx.fillRect(200,20,400,12);
  ctx.fillStyle="#55ff77";
  ctx.fillRect(200,20,400*bossHP/(100+stage*30),12);
 }

 particles.forEach(p=>{
  ctx.globalAlpha=p.life/30;
  ctx.fillStyle=p.color;
  ctx.fillRect(p.x,p.y,5,5);
  ctx.globalAlpha=1;
 });

 if(!gameOver)drawShip(player.x,player.y,"#36dfff");

 ctx.fillStyle="#2277bb";ctx.fillRect(20,20,140,9);
 ctx.fillStyle="#5affae";ctx.fillRect(20,20,140*player.hp/100,9);
 ctx.fillStyle="#2266cc";ctx.fillRect(20,38,140,9);
 ctx.fillStyle="#4beaff";ctx.fillRect(20,38,140*shield/100,9);

 if(paused||gameOver){
  ctx.fillStyle="rgba(0,0,0,.7)";
  ctx.fillRect(0,0,W,H);
  ctx.textAlign="center";
  ctx.fillStyle="white";ctx.font="bold 48px Arial";
  ctx.fillText(gameOver?"GAME OVER":"PAUSED",400,330);
  ctx.textAlign="left";
 }
}

function loop(){
 update();draw();
 requestAnimationFrame(loop);
}

document.addEventListener("keydown",e=>{
 keys[e.key]=true;
 if([" ","ArrowLeft","ArrowRight"].includes(e.key))e.preventDefault();
});
document.addEventListener("keyup",e=>keys[e.key]=false);

function bind(id,key){
 let el=$(id);
 el.addEventListener("pointerdown",e=>{
  e.preventDefault();touch[key]=true;
  el.setPointerCapture(e.pointerId);
 });
 ["pointerup","pointercancel","lostpointercapture"].forEach(ev=>
  el.addEventListener(ev,()=>touch[key]=false)
 );
}

bind("left","left");
bind("right","right");
bind("fire","fire");
bind("shield","shield");

$("start").onclick=reset;

$("pause").onclick=()=>{
 if(!running||gameOver)return;
 paused=!paused;
 message(paused?"PAUSED":"MISSION RESUMED");
};

loop();
</script>
</body>
</html>
