
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GALAXY SHOOTER</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050816;color:white;
 font-family:Arial,sans-serif;text-align:center;
 overflow:hidden;
}
h1{margin:12px 0;color:#54eaff;text-shadow:0 0 15px #00cfff}
#info{display:flex;justify-content:center;gap:22px;font-size:17px;margin:8px}
canvas{
 display:block;margin:0 auto;background:#080d24;
 border:2px solid #29dfff;border-radius:10px;
 width:min(94vw,800px);height:auto;
 touch-action:none;
}
#controls{margin:10px;display:flex;justify-content:center;gap:12px}
button{
 background:#123b65;color:white;border:1px solid #42dcff;
 padding:12px 22px;border-radius:9px;font-size:16px;
 cursor:pointer;
}
button:hover{background:#17669b}
#message{font-size:15px;color:#b9eaff;margin:8px}
</style>
</head>
<body>
<h1>GALAXY SHOOTER</h1>
<div id="info">
 <span> SCORE: <b id="score">0</b></span>
 <span> HP: <b id="hp">3</b></span>
 <span> STAGE: <b id="stage">1</b></span>
</div>
<canvas id="game" width="800" height="600"></canvas>
<div id="controls">
 <button id="left">◀</button>
 <button id="fire">FIRE</button>
 <button id="right">▶</button>
 <button id="pause">PAUSE</button>
</div>
<div id="message">矢印キーで移動・スペースキーで攻撃！スマホはボタン操作</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
const W=800,H=600;

let player,bullets,enemies,enemyBullets,stars;
let score=0,stage=1,hp=3;
let running=false,paused=false,gameOver=false;
let boss=null,frame=0;
let keys={};

function reset(){
 player={x:400,y:520,w:38,h:42,speed:6,cool:0,inv:0};
 bullets=[];enemies=[];enemyBullets=[];
 stars=Array.from({length:100},()=>({
  x:Math.random()*W,y:Math.random()*H,
  speed:Math.random()*2+0.5,size:Math.random()*2+1
 }));
 score=0;stage=1;hp=3;frame=0;
 boss=null;gameOver=false;paused=false;running=true;
 updateInfo();
}

function updateInfo(){
 document.getElementById("score").textContent=score;
 document.getElementById("hp").textContent=hp;
 document.getElementById("stage").textContent=stage;
}

function drawPlayer(){
 ctx.save();
 ctx.translate(player.x,player.y);
 ctx.shadowBlur=20;ctx.shadowColor="#00eaff";
 ctx.fillStyle="#38dfff";
 ctx.beginPath();
 ctx.moveTo(0,-25);ctx.lineTo(22,20);
 ctx.lineTo(0,11);ctx.lineTo(-22,20);
 ctx.closePath();ctx.fill();
 ctx.fillStyle="#fff";
 ctx.fillRect(-5,-4,10,15);
 ctx.fillStyle="#ff9d31";
 ctx.beginPath();ctx.moveTo(-7,18);ctx.lineTo(0,32+Math.random()*8);
 ctx.lineTo(7,18);ctx.fill();
 ctx.restore();
}

function drawStars(){
 ctx.fillStyle="white";
 for(let s of stars){
  s.y+=s.speed;
  if(s.y>H){s.y=0;s.x=Math.random()*W}
  ctx.globalAlpha=0.4+s.speed/4;
  ctx.fillRect(s.x,s.y,s.size,s.size);
 }
 ctx.globalAlpha=1;
}

function shoot(){
 if(player.cool<=0){
  bullets.push({x:player.x,y:player.y-25,speed:10});
  player.cool=12;
 }
}

function spawnEnemy(){
 let strong=Math.random()<0.2;
 enemies.push({
  x:40+Math.random()*(W-80),y:-30,
  w:strong?42:30,h:strong?38:28,
  hp:strong?3:1,speed:stage*0.5+1.5,
  shoot:Math.random()*100
 });
}

function drawEnemy(e){
 ctx.save();ctx.translate(e.x,e.y);
 ctx.shadowBlur=12;ctx.shadowColor="#ff315f";
 ctx.fillStyle=e.hp>1?"#ff9d35":"#ed315e";
 ctx.beginPath();
 ctx.moveTo(0,22);ctx.lineTo(-e.w/2,-15);
 ctx.lineTo(0,-7);ctx.lineTo(e.w/2,-15);
 ctx.closePath();ctx.fill();
 ctx.fillStyle="#fff";
 ctx.fillRect(-4,-3,8,5);
 ctx.restore();
}

function spawnBoss(){
 boss={x:400,y:95,hp:30+stage*10,max:30+stage*10,
  dir:2,shoot:0};
}

function drawBoss(){
 if(!boss)return;
 ctx.save();
 ctx.translate(boss.x,boss.y);
 ctx.shadowBlur=25;ctx.shadowColor="#ff1744";
 ctx.fillStyle="#a30038";
 ctx.beginPath();
 ctx.moveTo(-75,-25);ctx.lineTo(-40,-50);
 ctx.lineTo(40,-50);ctx.lineTo(75,-25);
 ctx.lineTo(65,30);ctx.lineTo(0,50);
 ctx.lineTo(-65,30);ctx.closePath();ctx.fill();
 ctx.fillStyle="#ff436b";
 ctx.fillRect(-40,-15,80,12);
 ctx.fillStyle="white";
 ctx.fillRect(-25,-12,12,6);ctx.fillRect(13,-12,12,6);
 ctx.restore();
 ctx.fillStyle="#333";ctx.fillRect(220,25,360,12);
 ctx.fillStyle="#ff315f";ctx.fillRect(220,25,360*boss.hp/boss.max,12);
 ctx.strokeStyle="white";ctx.strokeRect(220,25,360,12);
}

function hit(a,b){
 return Math.abs(a.x-b.x)<(a.w+b.w)/2 &&
        Math.abs(a.y-b.y)<(a.h+b.h)/2;
}

function update(){
 if(!running||paused||gameOver)return;
 frame++;

 if(keys.ArrowLeft||keys.a)player.x-=player.speed;
 if(keys.ArrowRight||keys.d)player.x+=player.speed;
 if(keys.ArrowUp||keys.w)player.y-=player.speed;
 if(keys.ArrowDown||keys.s)player.y+=player.speed;
 player.x=Math.max(25,Math.min(W-25,player.x));
 player.y=Math.max(40,Math.min(H-30,player.y));

 if(keys[" "]||keys.f)shoot();
 if(player.cool>0)player.cool--;
 if(player.inv>0)player.inv--;

 if(frame%Math.max(18,55-stage*3)===0&&!boss)spawnEnemy();

 for(let b of bullets)b.y-=b.speed;
 bullets=bullets.filter(b=>b.y>-20);

 for(let e of enemies){
  e.y+=e.speed;
  e.shoot++;
  if(e.shoot>100){
   enemyBullets.push({x:e.x,y:e.y+15,speed:4+stage*.3});
   e.shoot=0;
  }
  if(e.y>H+30){e.remove=true}
 }
 enemies=enemies.filter(e=>!e.remove);

 for(let b of enemyBullets)b.y+=b.speed;
 enemyBullets=enemyBullets.filter(b=>b.y<H+20);

 for(let b of bullets){
  for(let e of enemies){
   if(!e.remove&&Math.abs(b.x-e.x)<25&&Math.abs(b.y-e.y)<25){
    e.hp--;b.remove=true;
    if(e.hp<=0){e.remove=true;score+=10;updateInfo()}
    break;
   }
  }
  if(boss&&!b.remove&&Math.abs(b.x-boss.x)<75&&Math.abs(b.y-boss.y)<50){
   boss.hp--;b.remove=true;
   if(boss.hp<=0){
    boss=null;score+=100;stage++;updateInfo();
   }
  }
 }
 bullets=bullets.filter(b=>!b.remove);

 for(let e of enemies){
  if(hit({x:player.x,y:player.y,w:player.w,h:player.h},e)){
   e.remove=true;damage();
  }
 }
 enemies=enemies.filter(e=>!e.remove);

 for(let b of enemyBullets){
  if(Math.abs(b.x-player.x)<18&&Math.abs(b.y-player.y)<22){
   b.remove=true;damage();
  }
 }
 enemyBullets=enemyBullets.filter(b=>!b.remove);

 if(boss){
  boss.x+=boss.dir;
  if(boss.x>700||boss.x<100)boss.dir*=-1;
  boss.shoot++;
  if(boss.shoot>40){
   enemyBullets.push({x:boss.x-25,y:boss.y+25,speed:5});
   enemyBullets.push({x:boss.x+25,y:boss.y+25,speed:5});
   boss.shoot=0;
  }
 }else if(score>=stage*150){
  spawnBoss();
 }
 updateInfo();
}

function damage(){
 if(player.inv>0)return;
 hp--;player.inv=80;updateInfo();
 if(hp<=0){gameOver=true;running=false}
}

function draw(){
 ctx.clearRect(0,0,W,H);
 drawStars();

 if(running||paused||gameOver){
  for(let b of bullets){
   ctx.fillStyle="#8ffaff";ctx.shadowBlur=12;ctx.shadowColor="#00eaff";
   ctx.fillRect(b.x-3,b.y-12,6,18);
  }
  ctx.shadowBlur=0;

  for(let e of enemies)drawEnemy(e);
  for(let b of enemyBullets){
   ctx.fillStyle="#ff426f";
   ctx.beginPath();ctx.arc(b.x,b.y,6,0,Math.PI*2);ctx.fill();
  }
  drawBoss();
  if(player.inv%10<5)drawPlayer();
 }

 if(!running&&!paused){
  overlay(gameOver?"GAME OVER":"GALAXY SHOOTER",
   gameOver?"スコア："+score+"  /  STAGE："+stage:"STARTを押してゲーム開始");
 }
 if(paused)overlay("PAUSED","PAUSEボタンで再開");
}

function overlay(title,sub){
 ctx.fillStyle="rgba(0,0,15,.78)";
 ctx.fillRect(0,0,W,H);
 ctx.textAlign="center";
 ctx.fillStyle="#55eaff";
 ctx.font="bold 48px Arial";
 ctx.fillText(title,W/2,260);
 ctx.fillStyle="white";ctx.font="22px Arial";
 ctx.fillText(sub,W/2,310);
}

function loop(){
 update();draw();requestAnimationFrame(loop);
}

function start(){
 reset();
}

document.addEventListener("keydown",e=>{
 keys[e.key]=true;
 if(["ArrowLeft","ArrowRight","ArrowUp","ArrowDown"," "].includes(e.key))e.preventDefault();
 if(e.key==="Enter"&&(!running||gameOver))start();
});
document.addEventListener("keyup",e=>keys[e.key]=false);

function holdButton(id,key){
 const el=document.getElementById(id);
 el.addEventListener("pointerdown",e=>{e.preventDefault();keys[key]=true});
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
  el.addEventListener(ev,()=>keys[key]=false));
}
holdButton("left","ArrowLeft");
holdButton("right","ArrowRight");
holdButton("fire"," ");

document.getElementById("pause").onclick=()=>{
 if(!running&&!paused&&!gameOver){start();return}
 paused=!paused;
 if(paused)running=false;
 else running=true;
};
document.getElementById("pause").textContent="START / PAUSE";

reset();
running=false;
loop();
</script>
</body>
</html>
