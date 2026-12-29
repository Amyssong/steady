[벽돌깨기.html](https://github.com/user-attachments/files/36953347/default.html)
# steady<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>벽돌깨기</title>
<meta name="claude:search" content="마우스, 터치, 방향키로 패들을 움직여 공을 튕기며 벽돌을 깨는 브라우저 게임. 짙은 남색 화면에 알록달록한 벽돌이 있는 브레이크아웃(알카노이드) 스타일.">
<style>
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);--bg:#e8ecf7;--fg:#1c2341}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1228;--fg:#e8ecf7}}
:root[data-theme=dark]{--bg:#0e1228;--fg:#e8ecf7}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--fg);font-family:system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px}
#hud{display:flex;justify-content:space-between;width:min(94vw,480px,54vh);font-size:18px;font-weight:700}
canvas{width:min(94vw,480px,54vh);aspect-ratio:3/4;background:#171d3d;border-radius:12px;touch-action:none;cursor:pointer}
p{margin:0;font-size:14px}
</style>
</head>
<body>
<div id="hud"><span id="score"></span><span id="level"></span><span id="lives"></span></div>
<canvas id="c" width="480" height="640" aria-label="벽돌깨기 게임 화면"></canvas>
<p>마우스·터치·← → 로 이동, 클릭·탭·스페이스로 발사</p>
<script>
const cv=document.getElementById('c'),g=cv.getContext('2d');
const $=id=>document.getElementById(id);
const COL=['#ff5d73','#ff9f43','#ffd93d','#4cd97b','#48b8ff','#a77bff'];
let px=240,ball,bricks,score,lives,level,state,keys={},last=0;
function wall(){
  bricks=[];
  const rows=Math.min(3+level,8);
  for(let r=0;r<rows;r++)for(let c=0;c<8;c++)
    bricks.push({x:12+c*57.5,y:50+r*26,w:53,h:20,color:COL[r%6]});
}
function serve(){ball={x:px,y:592,vx:0,vy:0};state='ready'}
function reset(){score=0;lives=3;level=1;wall();serve();hud()}
function hud(){$('score').textContent='점수 '+score;$('level').textContent=level+'단계';$('lives').textContent='목숨 '+lives}
function launch(){
  if(state==='over'){reset();return}
  if(state!=='ready')return;
  const s=360+level*30,a=(Math.random()-.5);
  ball.vx=s*Math.sin(a);ball.vy=-s*Math.cos(a);state='play';
}
function move(x){px=Math.max(48,Math.min(432,x))}
function point(e){const r=cv.getBoundingClientRect();move((e.clientX-r.left)*480/r.width)}
cv.addEventListener('pointermove',point);
cv.addEventListener('pointerdown',e=>point(e));
cv.addEventListener('pointerup',launch);
addEventListener('keydown',e=>{
  if(['ArrowLeft','ArrowRight',' '].includes(e.key))e.preventDefault();
  keys[e.key]=true;if(e.key===' '&&!e.repeat)launch();
});
addEventListener('keyup',e=>keys[e.key]=false);
function step(dt){
  if(keys.ArrowLeft)move(px-500*dt);
  if(keys.ArrowRight)move(px+500*dt);
  const b=ball;
  if(state==='ready'){b.x=px;return}
  if(state!=='play')return;
  b.x+=b.vx*dt;b.y+=b.vy*dt;
  if(b.x<8){b.x=8;b.vx=Math.abs(b.vx)}
  if(b.x>472){b.x=472;b.vx=-Math.abs(b.vx)}
  if(b.y<8){b.y=8;b.vy=Math.abs(b.vy)}
  if(b.vy>0&&b.y>=592&&b.y<=612&&Math.abs(b.x-px)<56){
    const s=Math.hypot(b.vx,b.vy),a=Math.max(-1,Math.min(1,(b.x-px)/52))*1.05;
    b.vx=s*Math.sin(a);b.vy=-s*Math.cos(a);b.y=592;
  }
  const i=bricks.findIndex(k=>b.x+8>k.x&&b.x-8<k.x+k.w&&b.y+8>k.y&&b.y-8<k.y+k.h);
  if(i>=0){
    const k=bricks[i];
    const ox=Math.min(b.x+8-k.x,k.x+k.w-b.x+8),oy=Math.min(b.y+8-k.y,k.y+k.h-b.y+8);
    if(ox<oy)b.vx=-b.vx;else b.vy=-b.vy;
    bricks.splice(i,1);score+=10;
    if(!bricks.length){level++;wall();serve()}
    hud();
  }
  if(b.y>660){lives--;hud();if(lives)serve();else state='over'}
}
function draw(){
  g.clearRect(0,0,480,640);
  for(const k of bricks){g.fillStyle=k.color;g.fillRect(k.x,k.y,k.w,k.h)}
  g.fillStyle='#fff';g.fillRect(px-48,600,96,12);
  g.beginPath();g.arc(ball.x,ball.y,8,0,7);g.fill();
  if(state!=='play'){
    g.textAlign='center';g.font='bold 26px system-ui,sans-serif';
    g.fillText(state==='over'?'게임 오버 · '+score+'점':'눌러서 발사',240,400);
    if(state==='over'){g.font='18px system-ui,sans-serif';g.fillText('눌러서 다시 시작',240,436)}
  }
}
function loop(t){
  const dt=Math.min((t-last)/1000,.03);last=t;
  for(let i=0;i<3;i++)step(dt/3);
  draw();requestAnimationFrame(loop);
}
reset();requestAnimationFrame(loop);
</script>
</body>
</html>
