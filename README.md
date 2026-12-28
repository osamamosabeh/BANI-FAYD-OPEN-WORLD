# BANI-FAYD-OPEN-WORLD
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>BANI FAYD OPEN WORLD</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#111;font-family:Arial;touch-action:none}
canvas{display:block}
#title{position:absolute;top:12px;width:100%;text-align:center;color:white;font-weight:bold;pointer-events:none}
#pad{position:absolute;bottom:35px;left:25px;width:130px;height:130px;border-radius:50%;background:#ffffff30;border:2px solid #ffffff80;touch-action:none}
#stick{position:absolute;width:55px;height:55px;left:35px;top:35px;border-radius:50%;background:#ffffffbb}
#run{position:absolute;right:30px;bottom:48px;width:75px;height:75px;border-radius:50%;background:#bd3c30;color:white;border:2px solid white;font-weight:bold}
</style>
</head>
<body>
<div id="title">BANI FAYD - OPEN WORLD</div>
<div id="pad"><div id="stick"></div></div>
<button id="run">RUN</button>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x9bb8c8);
scene.fog=new THREE.Fog(0x9bb8c8,65,190);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,400);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x78664c,2));
const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(30,50,20);
scene.add(sun);

const ground=new THREE.Mesh(
 new THREE.PlaneGeometry(300,300),
 new THREE.MeshStandardMaterial({color:0xb49a70})
);
ground.rotation.x=-Math.PI/2;
scene.add(ground);

function building(x,z,w=8,d=7,h=5){
 const g=new THREE.Group();
 const wall=new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),
  new THREE.MeshStandardMaterial({color:0xd2c2a0})
 );
 wall.position.y=h/2;
 g.add(wall);
 const roof=new THREE.Mesh(
  new THREE.BoxGeometry(w+.4,.5,d+.4),
  new THREE.MeshStandardMaterial({color:0x806c57})
 );
 roof.position.y=h+.25;
 g.add(roof);
 g.position.set(x,0,z);
 scene.add(g);
}

const road=new THREE.Mesh(
 new THREE.BoxGeometry(12,.08,180),
 new THREE.MeshStandardMaterial({color:0x444444})
);
road.position.y=.04;
scene.add(road);

for(let z=-65;z<=65;z+=22){
 building(-18,z);
 building(18,z);
}

// الشخصية
const player=new THREE.Group();
const body=new THREE.Mesh(
 new THREE.CapsuleGeometry(.65,.9,4,8),
 new THREE.MeshStandardMaterial({color:0x244c87})
);
body.position.y=1.25;
player.add(body);
const head=new THREE.Mesh(
 new THREE.SphereGeometry(.38,16,12),
 new THREE.MeshStandardMaterial({color:0xc99b76})
);
head.position.y=2.2;
player.add(head);
player.position.set(0,0,10);
scene.add(player);

let dx=0,dz=0,running=false;
const pad=document.getElementById('pad');
const stick=document.getElementById('stick');
const run=document.getElementById('run');
let active=false;

pad.addEventListener('pointerdown',e=>{
 active=true;
 pad.setPointerCapture(e.pointerId);
 moveStick(e);
});
pad.addEventListener('pointermove',e=>{
 if(active)moveStick(e);
});
function moveStick(e){
 const r=pad.getBoundingClientRect();
 let x=e.clientX-r.left-65;
 let y=e.clientY-r.top-65;
 const len=Math.hypot(x,y);
 if(len>42){x=x/len*42;y=y/len*42}
 stick.style.left=(35+x)+'px';
 stick.style.top=(35+y)+'px';
 dx=x/42;
 dz=y/42;
}
function reset(){
 active=false;dx=0;dz=0;
 stick.style.left='35px';
 stick.style.top='35px';
}
pad.addEventListener('pointerup',reset);
pad.addEventListener('pointercancel',reset);
run.addEventListener('pointerdown',()=>running=true);
run.addEventListener('pointerup',()=>running=false);
run.addEventListener('pointercancel',()=>running=false);

function animate(){
 requestAnimationFrame(animate);
 const speed=running?.22:.11;
 player.position.x+=dx*speed;
 player.position.z+=dz*speed;
 player.position.x=Math.max(-45,Math.min(45,player.position.x));
 player.position.z=Math.max(-80,Math.min(80,player.position.z));

 if(Math.abs(dx)+Math.abs(dz)>.1){
 player.rotation.y=Math.atan2(dx,dz);
 }

 const target=new THREE.Vector3(
 player.position.x,
 7,
 player.position.z+12
 );
 camera.position.lerp(target,.09);
 camera.lookAt(player.position.x,1.4,player.position.z);

 renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
