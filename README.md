#tokdalang 
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>DIKEJAR TODALANG - Game 3D</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial,sans-serif;background:#000;color:#fff;overflow:hidden;user-select:none;-webkit-user-select:none}
#game{position:fixed;inset:0;width:100%;height:100%;display:block}
.screen{position:fixed;inset:0;background:rgba(0,0,0,.85);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;z-index:50;text-align:center;padding:20px}
.hidden{display:none!important}
h1{color:#ff2b1e;font-size:42px;letter-spacing:4px;text-shadow:0 0 20px red}
p{color:#ccc;line-height:1.5;max-width:520px;font-size:14px}
button{background:#222;border:2px solid #ff4a30;color:#fff;padding:12px 28px;border-radius:10px;font-size:16px;cursor:pointer;font-weight:bold}
button:hover{background:#ff4a30}
.row{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
.skin{width:55px;height:55px;border-radius:10px;border:3px solid #555;cursor:pointer}
.skin.sel{border-color:yellow;transform:scale(1.1)}
#hud{position:fixed;inset:0;z-index:20;pointer-events:none}
#top{position:absolute;top:10px;left:10px;background:rgba(0,0,0,.6);padding:8px 12px;border-radius:8px;font-size:14px}
#prompt{position:absolute;bottom:140px;left:50%;transform:translateX(-50%);background:#ffd24a;color:#000;padding:8px 14px;border-radius:8px;font-weight:bold;display:none}
#joy{position:fixed;left:20px;bottom:20px;width:110px;height:110px;border-radius:50%;background:rgba(255,255,255,.12);border:2px solid #fff;z-index:30;display:none}
#knob{position:absolute;left:50%;top:50%;width:48px;height:48px;margin:-24px 0 0 -24px;border-radius:50%;background:rgba(255,255,255,.6)}
#joy2{position:fixed;right:20px;bottom:20px;width:110px;height:110px;border-radius:50%;background:rgba(255,255,255,.12);border:2px solid #00c8ff;z-index:30;display:none}
#knob2{position:absolute;left:50%;top:50%;width:48px;height:48px;margin:-24px 0 0 -24px;border-radius:50%;background:rgba(0,200,255,.7)}
.tbtn{position:fixed;z-index:30;width:75px;height:75px;border-radius:50%;border:2px solid #fff;background:rgba(0,0,0,.6);color:#fff;font-weight:bold;display:none}
#btnAct{right:25px;bottom:145px}
#btnRun{right:110px;bottom:25px}
#btnAct2{left:25px;bottom:145px}
#btnRun2{left:110px;bottom:25px}
#jumpscare{position:fixed;inset:0;background:#300;z-index:99;display:none;align-items:center;justify-content:center;font-size:60px;text-align:center}
#msg{position:fixed;top:45%;left:50%;transform:translate(-50%,-50%);background:rgba(0,0,0,.85);padding:14px 20px;border-radius:10px;z-index:40;display:none;text-align:center}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud"><div id="top">Kunci: <span id="kCount">0/3</span> | Nyawa: <span id="hp">❤️❤️</span> | <span id="timer">00:00</span></div><div id="prompt">TEKAN E / AMBIL</div></div>
<div id="joy"><div id="knob"></div></div>
<div id="joy2"><div id="knob2"></div></div>
<button class="tbtn" id="btnAct">AMBIL</button>
<button class="tbtn" id="btnRun">LARI</button>
<button class="tbtn" id="btnAct2">AMBIL 2</button>
<button class="tbtn" id="btnRun2">LARI 2</button>
<div id="jumpscare">😱<br>TODALANG<br>MENANGKAPMU!</div>
<div id="msg"></div>

<div id="menu" class="screen">
<h1>DIKEJAR TODALANG</h1>
<p>Cari <b>3 kunci</b> di dalam rumah, buka pintu KELUAR. Hati-hati, Todalang mengejarmu! Jangan lari kalau dia dekat, dia dengar langkahmu.</p>
<p><b>Pilih Skin:</b></p>
<div class="row" id="skins"></div>
<p><b>Kesulitan:</b> <span id="diffTxt">NORMAL</span></p>
<div class="row">
<button onclick="setDiff('mudah')">MUDAH</button>
<button onclick="setDiff('normal')">NORMAL</button>
<button onclick="setDiff('sulit')">SULIT</button>
</div>
<div class="row">
<button onclick="startGame(1)">▶ MAIN SOLO</button>
<button onclick="startGame(2)">👥 MABAR 2 PEMAIN</button>
</div>
<p style="font-size:12px">PC: WASD + Mouse + E + Shift | P2: Panah + Enter + Shift Kanan<br>HP: Joystick kiri + geser layar + tombol AMBIL / LARI</p>
</div>

<div id="endScreen" class="screen hidden">
<h1 id="endTitle">MENANG!</h1>
<p id="endText"></p>
<button onclick="location.reload()">MAIN LAGI</button>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
let skins=[{n:'Merah',c:0xff2222},{n:'Biru',c:0x2222ff},{n:'Hijau',c:0x22cc22},{n:'Emas',c:0xffcc00},{n:'Ungu',c:0xaa22ff},{n:'Pink',c:0xff66aa},{n:'Putih',c:0xffffff},{n:'Hitam',c:0x222222}];
let skinIdx=0, diff='normal', mode=1;
let skinDiv=document.getElementById('skins');
skins.forEach((s,i)=>{
  let d=document.createElement('div'); d.className='skin'+(i==0?' sel':''); d.style.background='#'+s.c.toString(16).padStart(6,'0'); d.title=s.n;
  d.onclick=()=>{skinIdx=i; document.querySelectorAll('.skin').forEach((e,j)=>e.classList.toggle('sel',j==i))};
  skinDiv.appendChild(d);
});
function setDiff(d){diff=d; document.getElementById('diffTxt').innerText=d.toUpperCase();}

// THREE SETUP
let canvas=document.getElementById('game');
let renderer=new THREE.WebGLRenderer({canvas});
renderer.setSize(innerWidth,innerHeight);
let scene=new THREE.Scene(); scene.background=new THREE.Color(0x050505); scene.fog=new THREE.Fog(0x050505,2,18);
let camera=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,0.1,100);
let light=new THREE.PointLight(0xffe0a0,1.2,18); scene.add(light);
let amb=new THREE.AmbientLight(0x333344,0.8); scene.add(amb);

// LANTAI & DINDING RUMAH
let floorMat=new THREE.MeshLambertMaterial({color:0x4a3520});
let floor=new THREE.Mesh(new THREE.PlaneGeometry(30,30),floorMat); floor.rotation.x=-Math.PI/2; scene.add(floor);
let wallMat=new THREE.MeshLambertMaterial({color:0x6b5a4a});
function wall(x,z,w,h){let m=new THREE.Mesh(new THREE.BoxGeometry(w,3,h),wallMat); m.position.set(x,1.5,z); scene.add(m); return m;}
wall(0,-10,30,0.5); wall(0,10,30,0.5); wall(-10,0,0.5,30); wall(10,0,0.5,30);
wall(-3,-3,8,0.5); wall(4,3,8,0.5); wall(-4,4,0.5,8);
// PINTU KELUAR
let doorMat=new THREE.MeshLambertMaterial({color:0x8b0000});
let door=new THREE.Mesh(new THREE.BoxGeometry(2,2.6,0.3),doorMat); door.position.set(0,-0, -9.7); scene.add(door);
let doorTxt=document.createElement('div'); // label via canvas tidak perlu, pakai box kuning
let doorFrame=new THREE.Mesh(new THREE.BoxGeometry(2.4,2.8,0.2),new THREE.MeshLambertMaterial({color:0xffcc00})); doorFrame.position.set(0,1.4,-9.8); scene.add(doorFrame); doorFrame.position.z=-9.85; door.position.z=-9.7;
// KUNCI
let keys=[]; let keySpots=[[-7,-7],[7,-7],[-7,7],[7,7],[-2,0],[5,-5],[-5,5],[0,5]];
let keyMat=new THREE.MeshLambertMaterial({color:0xffd700,emissive:0xaa8800});
function spawnKeys(){
  let spots=[...keySpots].sort(()=>Math.random()-0.5).slice(0,3);
  spots.forEach(p=>{
    let k=new THREE.Mesh(new THREE.BoxGeometry(0.3,0.5,0.1),keyMat); k.position.set(p[0],0.8,p[1]); scene.add(k); keys.push(k);
  });
}
// TODALANG
let tod=new THREE.Group();
let tBody=new THREE.Mesh(new THREE.BoxGeometry(0.9,1.8,0.5),new THREE.MeshLambertMaterial({color:0xeeeeee}));
tBody.position.y=1; tod.add(tBody);
let tHead=new THREE.Mesh(new THREE.BoxGeometry(0.6,0.6,0.5),new THREE.MeshLambertMaterial({color:0xdddddd})); tHead.position.y=2.2; tod.add(tHead);
let eyeMat=new THREE.MeshBasicMaterial({color:0xff0000});
let e1=new THREE.Mesh(new THREE.SphereGeometry(0.08,8,8),eyeMat); e1.position.set(-0.15,2.25,0.3); tod.add(e1);
let e2=e1.clone(); e2.position.x=0.15; tod.add(e2);
tod.position.set(5,0,5); scene.add(tod);

// PEMAIN
let players=[];
function makePlayer(x,z,color){
  return {pos:new THREE.Vector3(x,1.6,z), yaw:0, pitch:0, keys:0, hp:2, speed:3, run:false, alive:true, color, lastCaught:0, hand:null}
}
let keysDown={};
addEventListener('keydown',e=>{keysDown[e.code]=true; if(e.code=='KeyE') tryInteract(0); if(e.code=='Enter') tryInteract(1); if(e.code=='Escape') alert('Game dijeda - klik OK untuk lanjut');});
addEventListener('keyup',e=>keysDown[e.code]=false);

// MOUSE LOOK P1
let locked=false;
canvas.addEventListener('click',()=>{canvas.requestPointerLock&&canvas.requestPointerLock();});
document.addEventListener('pointerlockchange',()=>locked=document.pointerLockElement==canvas);
document.addEventListener('mousemove',e=>{if(!locked||!players[0])return; players[0].yaw-=e.movementX*0.003; players[0].pitch=Math.max(-1,Math.min(1,players[0].pitch-e.movementY*0.003));});

// JOYSTICK
let joy={x:0,y:0,active:false}, joy2={x:0,y:0,active:false};
function bindJoy(el,knob,obj){
  let startX=0,startY=0;
  el.addEventListener('touchstart',e=>{let t=e.touches[0]; startX=t.clientX; startY=t.clientY; obj.active=true; e.preventDefault();},{passive:false});
  el.addEventListener('touchmove',e=>{let t=e.touches[0]; let dx=(t.clientX-startX)/40, dy=(t.clientY-startY)/40; dx=Math.max(-1,Math.min(1,dx)); dy=Math.max(-1,Math.min(1,dy)); obj.x=dx; obj.y=dy; knob.style.transform=`translate(${dx*30}px,${dy*30}px)`; e.preventDefault();},{passive:false});
  el.addEventListener('touchend',()=>{obj.x=0;obj.y=0;obj.active=false; knob.style.transform='translate(0,0)';});
}
// geser layar untuk kamera
let lastTouch=null;
canvas.addEventListener('touchstart',e=>{if(e.touches.length==1) lastTouch=e.touches[0];},{passive:true});
canvas.addEventListener('touchmove',e=>{if(!lastTouch||!players[0])return; let t=e.touches[0]; let dx=t.clientX-lastTouch.clientX; let dy=t.clientY-lastTouch.clientY; players[0].yaw-=dx*0.005; players[0].pitch=Math.max(-1,Math.min(1,players[0].pitch-dy*0.005)); lastTouch=t;},{passive:true});

let gameStarted=false, startTime=0, todSpeed=1.6, doorOpen=false, won=false;
function showMsg(t){let m=document.getElementById('msg'); m.innerText=t; m.style.display='block'; setTimeout(()=>m.style.display='none',2000);}
function startGame(m){
  mode=m; document.getElementById('menu').classList.add('hidden');
  document.getElementById('joy').style.display='block';
  document.getElementById('btnAct').style.display='block';
  document.getElementById('btnRun').style.display='block';
  if(m==2){ document.getElementById('joy2').style.display='block'; document.getElementById('btnAct2').style.display='block'; document.getElementById('btnRun2').style.display='block'; }
  bindJoy(document.getElementById('joy'),document.getElementById('knob'),joy);
  bindJoy(document.getElementById('joy2'),document.getElementById('knob2'),joy2);
  players=[makePlayer(-8,8,skins[skinIdx].c)];
  if(m==2) players.push(makePlayer(8,8,skins[3].c));
  spawnKeys();
  if(diff=='mudah') todSpeed=1.2; if(diff=='normal') todSpeed=1.7; if(diff=='sulit') todSpeed=2.4;
  gameStarted=true; startTime=Date.now();
  showMsg('Cari 3 kunci! Todalang sudah bangun...');
  document.getElementById('btnAct').onclick=()=>tryInteract(0);
  document.getElementById('btnAct2').onclick=()=>tryInteract(1);
  let runHold=(btn,idx)=>{btn.addEventListener('touchstart',()=>players[idx].run=true); btn.addEventListener('touchend',()=>players[idx].run=false);};
  runHold(document.getElementById('btnRun'),0); if(m==2) runHold(document.getElementById('btnRun2'),1);
  animate();
}
function tryInteract(idx){
  if(!players[idx])return; let p=players[idx];
  // kunci
  for(let i=keys.length-1;i>=0;i--){
    let k=keys[i]; if(p.pos.distanceTo(new THREE.Vector3(k.position.x,1.6,k.position.z))<1.4){
      scene.remove(k); keys.splice(i,1); p.keys++; showMsg('Dapat Kunci! Total: '+p.keys+'/3'); document.getElementById('kCount').innerText=p.keys+'/3'; return;
    }
  }
  // pintu
  if(p.pos.distanceTo(new THREE.Vector3(0,1.6,-9))<2){
    if(p.keys>=3){ doorOpen=true; door.visible=false; showMsg('PINTU TERBUKA! LARI KELUAR!'); todSpeed+=1.2; }
    else showMsg('Butuh 3 kunci! Kamu punya '+p.keys);
  }
}
function jumpscare(p){
  let j=document.getElementById('jumpscare'); j.style.display='flex';
  setTimeout(()=>j.style.display='none',1200);
  p.hp--; document.getElementById('hp').innerText='❤️'.repeat(Math.max(0,p.hp));
  p.pos.set(-8,1.6,8); p.lastCaught=Date.now();
  if(p.hp<=0){ endGame(false); }
}
function endGame(win){
  if(won) return; won=true; gameStarted=false;
  let s=document.getElementById('endScreen'); s.classList.remove('hidden');
  document.getElementById('endTitle').innerText=win?'KAMU BERHASIL KABUR! 🎉':'TODALANG MENANGKAPMU...';
  document.getElementById('endText').innerText=win?'Kamu berhasil keluar dari rumah Todalang! Hebat!':'Nyawamu habis. Coba lagi, jangan sampai ketangkap!';
  document.getElementById('joy').style.display='none'; document.getElementById('joy2').style.display='none';
}
let clock=new THREE.Clock();
function animate(){
  if(!gameStarted) return; requestAnimationFrame(animate);
  let dt=Math.min(0.05, clock.getDelta());
  let t=(Date.now()-startTime)/1000; let mm=String(Math.floor(t/60)).padStart(2,'0'); let ss=String(Math.floor(t%60)).padStart(2,'0'); document.getElementById('timer').innerText=mm+':'+ss;
  // GERAK P1
  let p=players[0];
  let mx=0,mz=0;
  if(keysDown['KeyW']) mz=-1; if(keysDown['KeyS']) mz=1; if(keysDown['KeyA']) mx=-1; if(keysDown['KeyD']) mx=1;
  mx+=joy.x; mz+=joy.y;
  p.run=keysDown['ShiftLeft']||p.run;
  let sp=p.run?5:3;
  let sin=Math.sin(p.yaw), cos=Math.cos(p.yaw);
  p.pos.x+=(mx*cos - mz*sin)*sp*dt; p.pos.z+=(mx*sin + mz*cos)*sp*dt;
  p.pos.x=Math.max(-9.5,Math.min(9.5,p.pos.x)); p.pos.z=Math.max(-9.5,Math.min(9.5,p.pos.z));
  // GERAK P2
  if(players[1]){
    let p2=players[1]; let m2x=0,m2z=0;
    if(keysDown['ArrowUp']) m2z=-1; if(keysDown['ArrowDown']) m2z=1; if(keysDown['ArrowLeft']) p2.yaw+=0.05; if(keysDown['ArrowRight']) p2.yaw-=0.05;
    m2x+=joy2.x; m2z+=joy2.y;
    if(keysDown['ShiftRight']) p2.run=true; else if(!joy2.active) p2.run=false;
    let sp2=p2.run?5:3; let s2=Math.sin(p2.yaw), c2=Math.cos(p2.yaw);
    p2.pos.x+=(m2x*c2 - m2z*s2)*sp2*dt; p2.pos.z+=(m2x*s2 + m2z*c2)*sp2*dt;
    p2.pos.x=Math.max(-9.5,Math.min(9.5,p2.pos.x)); p2.pos.z=Math.max(-9.5,Math.min(9.5,p2.pos.z));
  }
  // KAMERA P1 (atau split kalau mabar - pakai kamera P1 utama biar simpel)
  camera.position.copy(p.pos); camera.rotation.set(p.pitch,p.yaw,0,'YXZ');
  light.position.set(p.pos.x,p.pos.y+1,p.pos.z);
  // TODALANG AI - kejar pemain terdekat
  let target=players[0]; if(players[1] && players[1].pos.distanceTo(tod.position)<target.pos.distanceTo(tod.position)) target=players[1];
  let dir=new THREE.Vector3(target.pos.x-tod.position.x,0,target.pos.z-tod.position.z); let dist=dir.length(); dir.normalize();
  // kalau pemain lari, todalang lebih cepat dengar
  let hear = target.run ? 12 : 6;
  if(dist<hear || dist<2.5){ tod.position.addScaledVector(dir,todSpeed*dt); tod.lookAt(target.pos.x,0,target.pos.z); }
  else { // patroli acak
    tod.position.x+=Math.sin(Date.now()*0.0003)*0.01; tod.position.z+=Math.cos(Date.now()*0.0003)*0.01;
  }
  // kunci berputar
  keys.forEach(k=>k.rotation.y+=dt*2);
  // prompt
  let nearKey=keys.some(k=>p.pos.distanceTo(new THREE.Vector3(k.position.x,1.6,k.position.z))<1.4);
  let nearDoor=p.pos.distanceTo(new THREE.Vector3(0,1.6,-9))<2;
  document.getElementById('prompt').style.display=(nearKey||nearDoor)?'block':'none';
  document.getElementById('btnAct').style.background=(nearKey||nearDoor)?'#ffd24a':'rgba(0,0,0,.6)';
  // tangkap?
  if(dist<1.1 && Date.now()-target.lastCaught>2000){ jumpscare(target); }
  // menang? keluar lewat pintu
  if(doorOpen && p.pos.z<-9){ endGame(true); return; }
  if(mode==1){ renderer.setViewport(0,0,innerWidth,innerHeight); renderer.setScissorTest(false); renderer.render(scene,camera); }
  else {
    // split screen
    renderer.setScissorTest(true);
    renderer.setViewport(0,0,innerWidth/2,innerHeight); renderer.setScissor(0,0,innerWidth/2,innerHeight);
    camera.position.copy(players[0].pos); camera.rotation.set(players[0].pitch,players[0].yaw,0,'YXZ'); renderer.render(scene,camera);
    renderer.setViewport(innerWidth/2,0,innerWidth/2,innerHeight); renderer.setScissor(innerWidth/2,0,innerWidth/2,innerHeight);
    camera.position.copy(players[1].pos); camera.rotation.set(players[1].pitch,players[1].yaw,0,'YXZ'); renderer.render(scene,camera);
  }
}
addEventListener('resize',()=>{renderer.setSize(innerWidth,innerHeight); camera.aspect=innerWidth/innerHeight; camera.updateProjectionMatrix();});
renderer.render(scene,camera);
</script>
</body>
</html>