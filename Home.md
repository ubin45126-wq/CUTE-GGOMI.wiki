<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>강아지 똥 피하기 v3</title>
<style>
body{
  margin:0;
  background:#111;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}
canvas{
  border:4px solid white;
  image-rendering:pixelated;
}
</style>
</head>
<body>

<canvas id="game" width="240" height="320"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const player = {
  x:112,
  y:280,
  w:16,
  h:16,
  speed:3
};

let poops = [];
let bones = [];

let score = 0;
let lives = 3;

let highScore = localStorage.getItem("dog_poop_high") || 0;

let gameOver = false;

let left=false,right=false;
let dash=false;
let dashCool=0;

let spawnDelay = 40;
let baseSpeed = 2;
let timer = 0;

let invincible=false;
let invTime=0;

document.addEventListener("keydown",e=>{
  if(e.key==="ArrowLeft") left=true;
  if(e.key==="ArrowRight") right=true;
  if(e.key===" ") dash=true;
});

document.addEventListener("keyup",e=>{
  if(e.key==="ArrowLeft") left=false;
  if(e.key==="ArrowRight") right=false;
  if(e.key===" ") dash=false;
});

// 강아지
function drawDog(x,y){
  ctx.fillStyle = invincible ? "#ffff00" : "#c68642";

  ctx.fillRect(x+4,y+6,8,8);
  ctx.fillRect(x+4,y,8,6);
  ctx.fillRect(x+2,y+1,2,4);
  ctx.fillRect(x+12,y+1,2,4);

  ctx.fillStyle="#000";
  ctx.fillRect(x+6,y+2,1,1);
  ctx.fillRect(x+9,y+2,1,1);
}

function drawPoop(p){
  ctx.fillStyle="#8b4513";
  ctx.fillRect(p.x,p.y,16,16);
}

function drawBone(b){
  ctx.fillStyle="#fff";
  ctx.fillRect(b.x+2,b.y+6,12,4);
  ctx.fillRect(b.x+5,b.y+3,6,10);
}

function spawnPoop(){
  poops.push({
    x:Math.floor(Math.random()*15)*16,
    y:-16,
    w:16,h:16,
    speed:baseSpeed+Math.random()*1.5
  });
}

function spawnBone(){
  bones.push({
    x:Math.floor(Math.random()*15)*16,
    y:-16,
    w:16,h:16,
    speed:1.5
  });
}

function hit(a,b){
  return a.x < b.x + b.w &&
         a.x + a.w > b.x &&
         a.y < b.y + b.h &&
         a.y + a.h > b.y;
}

function loseLife(){
  lives--;
  invincible=true;
  invTime=60; // 잠깐 무적

  player.x = 112;

  if(lives<=0){
    gameOver=true;

    if(score > highScore){
      highScore = score;
      localStorage.setItem("dog_poop_high", highScore);
    }
  }
}

function update(){
  if(gameOver) return;

  let moveSpeed = player.speed;

  if(dash && dashCool<=0){
    moveSpeed = 7;
    dashCool = 40;
  }

  if(left) player.x -= moveSpeed;
  if(right) player.x += moveSpeed;

  if(dashCool>0) dashCool--;

  if(player.x<0) player.x=0;
  if(player.x>canvas.width-player.w)
    player.x=canvas.width-player.w;

  // 똥
  for(let i=poops.length-1;i>=0;i--){
    poops[i].y += poops[i].speed;

    if(hit(player,poops[i]) && !invincible){
      poops.splice(i,1);
      loseLife();
      break;
    }

    if(poops[i].y>canvas.height){
      poops.splice(i,1);
      score++;
    }
  }

  // 뼈다귀
  for(let i=bones.length-1;i>=0;i--){
    bones[i].y += bones[i].speed;

    if(hit(player,bones[i])){
      bones.splice(i,1);
      invincible=true;
      invTime=180;
    }

    if(bones[i].y>canvas.height){
      bones.splice(i,1);
    }
  }

  if(invincible){
    invTime--;
    if(invTime<=0) invincible=false;
  }

  if(score>0 && score%5===0){
    baseSpeed = 2 + score*0.05;
    spawnDelay = Math.max(18,40-score);
  }
}

function drawHearts(){
  for(let i=0;i<lives;i++){
    ctx.fillStyle="red";
    ctx.fillRect(10+i*10,20,8,8);
  }
}

function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  drawDog(player.x,player.y);
  poops.forEach(drawPoop);
  bones.forEach(drawBone);

  ctx.fillStyle="white";
  ctx.font="12px monospace";
  ctx.fillText("SCORE : "+score,10,12);
  ctx.fillText("BEST : "+highScore,150,12);

  drawHearts();

  if(invincible){
    ctx.fillText("INV!",200,28);
  }

  if(gameOver){
    ctx.fillStyle="red";
    ctx.font="18px monospace";
    ctx.fillText("GAME OVER",60,140);
    ctx.font="12px monospace";
    ctx.fillText("새로고침해서 다시!",55,160);
  }
}

function loop(){
  timer++;

  if(timer % spawnDelay===0 && !gameOver){
    spawnPoop();
  }

  if(timer % 300===0 && !gameOver){
    spawnBone();
  }

  update();
  draw();

  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
