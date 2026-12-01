<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>F9F-8B Cougar 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#edf2f7;color:#26384b;font-family:Arial,sans-serif}
header{padding:20px;background:white;border-bottom:1px solid #dce4ed}
header h1{font-size:21px;margin:0}
header p{font-size:13px;color:#718096}
main{max-width:1100px;margin:auto;padding:15px}
.panel{background:white;border:1px solid #dce4ed;border-radius:14px;padding:15px;margin-bottom:15px}
.toolbar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
button{padding:10px 13px;border:1px solid #d5dee8;background:#f4f7fa;border-radius:8px;color:#26384b}
button.active{background:#e0ebf7;border-color:#7795b6}
#visor{height:460px;width:100%;overflow:hidden;border-radius:10px;background:linear-gradient(#f9fcff,#dce8f4)}
#visor canvas{width:100%;height:100%;display:block;touch-action:none}
input{width:100%;padding:12px;border:1px solid #d5dee8;border-radius:8px;margin:10px 0;font-size:15px}
#lista{display:flex;gap:7px;flex-wrap:wrap}
#lista button{font-size:12px}
#nombre{font-size:20px}
#descripcion{color:#536579;line-height:1.6}
.etiqueta{font-size:11px;color:#7189a4;text-transform:uppercase;letter-spacing:1px}
.ayuda{font-size:12px;color:#718096}
@media(max-width:600px){#visor{height:370px}header h1{font-size:19px}}
</style>
</head>
<body>

<header>
<h1>Grumman F9F-8B Cougar | Explorador 3D</h1>
<p>Exploración interactiva de las alas y la cola horizontal</p>
</header>

<main>

<section class="panel">
<div class="toolbar">
<button id="btn3d" class="active">Vista 3D</button>
<button id="btnarriba">Vista superior</button>
<button id="btnlado">Vista lateral</button>
<button id="reiniciar">Restablecer</button>
</div>
<div id="visor"></div>
<p class="ayuda">Arrastra para girar. Usa dos dedos para acercar o alejar. Toca las piezas de las alas o la cola horizontal para seleccionarlas.</p>
</section>

<section class="panel">
<strong>Buscar componentes de las alas y cola</strong>
<input id="buscador" placeholder="Buscar ala, flap, alerón, elevador...">
<div id="lista"></div>
</section>

<section class="panel">
<div class="etiqueta">Componente seleccionado</div>
<h2 id="nombre">Ala completa</h2>
<p id="descripcion">Superficie sustentadora principal del Cougar, con configuración en flecha.</p>
</section>

<section class="panel">
<div class="etiqueta">Datos de la aeronave</div>
<p><strong>Modelo:</strong> Grumman F9F-8B Cougar</p>
<p><strong>Fabricante:</strong> Grumman Aircraft Engineering Corporation</p>
<p><strong>País de origen:</strong> Estados Unidos</p>
<p><strong>Ciudad de fabricación:</strong> Bethpage, Nueva York</p>
<p><strong>Época de fabricación:</strong> Década de 1950</p>
<p><strong>Tipo:</strong> Caza embarcado de reacción y ataque</p>
<p><strong>Configuración:</strong> Ala en flecha de aproximadamente 35°</p>
<p class="ayuda">Modelo educativo aproximado, no es un plano CAD.</p>
</section>

</main>

<script type="module">
import * as THREE from "https://esm.sh/three@0.160.0";
import {OrbitControls} from "https://esm.sh/three@0.160.0/examples/jsm/controls/OrbitControls.js";

/* ESCENA */

const visor=document.getElementById("visor");
const escena=new THREE.Scene();
escena.background=new THREE.Color("#dce8f4");

const camara=new THREE.PerspectiveCamera(
40,visor.clientWidth/visor.clientHeight,.1,150
);
camara.position.set(10,7,12);

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.setSize(visor.clientWidth,visor.clientHeight);
renderer.outputColorSpace=THREE.SRGBColorSpace;
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
visor.appendChild(renderer.domElement);

const controles=new OrbitControls(camara,renderer.domElement);
controles.enableDamping=true;
controles.dampingFactor=.06;
controles.minDistance=5;
controles.maxDistance=28;
controles.target.set(0,0,0);

/* LUCES */

escena.add(new THREE.HemisphereLight(0xffffff,0x63788a,2));

const luz=new THREE.DirectionalLight(0xffffff,2.8);
luz.position.set(8,12,10);
luz.castShadow=true;
escena.add(luz);

const relleno=new THREE.DirectionalLight(0xc6d9eb,1.2);
relleno.position.set(-8,5,-7);
escena.add(relleno);

/* MATERIALES */

function mat(color,metalness=.45,roughness=.35){
 return new THREE.MeshStandardMaterial({
  color,metalness,roughness,side:THREE.DoubleSide
 });
}

const metal=mat(0x89969e,.65,.32);
const metalClaro=mat(0xb4bec5,.65,.3);
const metalOscuro=mat(0x526574,.55,.38);
const oscuro=mat(0x202b34,.3,.55);

const cristal=new THREE.MeshPhysicalMaterial({
 color:0x153d57,
 metalness:.5,
 roughness:.12,
 transparent:true,
 opacity:.92,
 clearcoat:1
});

const goma=mat(0x171a1e,.1,.9);

const amarillo=new THREE.MeshStandardMaterial({
 color:0xffdf35,
 emissive:0x9b7200,
 emissiveIntensity:.5,
 side:THREE.DoubleSide
});

const avion=new THREE.Group();
escena.add(avion);

const seleccionables=[];
let seleccionada=null;

/* FUNCIONES GENERALES */

function agregar(geo,material,pos=[0,0,0],rot=[0,0,0]){
 const m=new THREE.Mesh(geo,material);
 m.position.set(...pos);
 m.rotation.set(...rot);
 m.castShadow=true;
 m.receiveShadow=true;
 avion.add(m);
 return m;
}

function seleccionarPieza(mesh,nombre,descripcion){
 mesh.userData.nombre=nombre;
 mesh.userData.descripcion=descripcion;
 mesh.userData.original=mesh.material;
 seleccionables.push(mesh);
 return mesh;
}

/* FUSELAJE AERODINÁMICO */

const perfil=[
 [0,-6.4],[.10,-6.1],[.24,-5.5],
 [.34,-4.7],[.39,-3.5],[.43,-2],
 [.46,0],[.47,1.6],[.44,2.8],
 [.39,3.8],[.30,4.8],[.19,5.7],
 [.08,6.25],[0,6.4]
];

const puntos=perfil.map(p=>new THREE.Vector2(p[0],p[1]));
const fusGeo=new THREE.LatheGeometry(puntos,64);
fusGeo.rotateZ(-Math.PI/2);
agregar(fusGeo,metal);

/* NARIZ */

const nariz=agregar(
 new THREE.SphereGeometry(1,40,24),
 metalClaro,[6.25,0,0]
);
nariz.scale.set(.23,.16,.16);

/* CABINA */

const canopy=agregar(
 new THREE.SphereGeometry(1,40,28),
 cristal,[3.55,.31,0]
);
canopy.scale.set(.85,.27,.34);

/* PERFIL AERODINÁMICO DEL ALA
   Se utiliza una sección curva, no una placa cuadrada.
*/

function grosor(c){
 const x=Math.max(.001,Math.min(.999,c));
 return 5*.12*(.2969*Math.sqrt(x)-.1260*x
 -.3516*x*x+.2843*x*x*x-.1015*x*x*x*x);
}

function alaX(z,c){
 const leading=1.45-.68*z;
 const chord=3.25-.365*z;
 return leading-chord*c;
}

function alaY(z,c){
 const chord=3.25-.365*z;
 return grosor(c)*chord;
}

/* GEOMETRÍA 3D DEL ALA */

function crearSuperficieAla(lado){

 const ns=48,nc=30;
 const vertices=[];
 const indices=[];

 for(let i=0;i<=ns;i++){
  const z=5.05*i/ns;

  for(let j=0;j<=nc;j++){
   const c=j/nc;
   const x=alaX(z,c);
   const y=alaY(z,c);

   vertices.push(x,y+.035,z*lado);
  }
 }

 for(let i=0;i<ns;i++){
  for(let j=0;j<nc;j++){
   const a=i*(nc+1)+j;
   const b=a+nc+1;
   indices.push(a,b,a+1,b,b+1,a+1);
  }
 }

 const geo=new THREE.BufferGeometry();
 geo.setAttribute("position",new THREE.Float32BufferAttribute(vertices,3));
 geo.setIndex(indices);
 geo.computeVertexNormals();

 const mesh=agregar(geo,metal);
 mesh.material.side=THREE.DoubleSide;

 return mesh;
}

/* PANEL SELECCIONABLE SOBRE EL ALA */

function crearPanel(
 lado,
 cInicio,cFinal,
 zInicio,zFinal,
 nombre,descripcion,
 material
){

 const ns=18,nc=8;
 const vertices=[];
 const indices=[];

 for(let i=0;i<=ns;i++){
  const z=zInicio+(zFinal-zInicio)*i/ns;

  for(let j=0;j<=nc;j++){
   const c=cInicio+(cFinal-cInicio)*j/nc;

   vertices.push(
    alaX(z,c),
    alaY(z,c)+.055,
    z*lado
   );
  }
 }

 for(let i=0;i<ns;i++){
  for(let j=0;j<nc;j++){
   const a=i*(nc+1)+j;
   const b=a+nc+1;
   indices.push(a,b,a+1,b,b+1,a+1);
  }
 }

 const geo=new THREE.BufferGeometry();
 geo.setAttribute("position",new THREE.Float32BufferAttribute(vertices,3));
 geo.setIndex(indices);
 geo.computeVertexNormals();

 const mesh=agregar(geo,material);
 mesh.material.side=THREE.DoubleSide;

 return seleccionarPieza(mesh,nombre,descripcion);
}

/* ALAS */

for(const lado of [-1,1]){

 const nombreLado=lado>0?"derecha":"izquierda";

 const ala=crearSuperficieAla(lado);

 seleccionarPieza(
  ala,
  "Ala completa - semiala "+nombreLado,
  "Superficie sustentadora principal del Cougar. Su configuración en flecha de aproximadamente 35 grados mejora sus características aerodinámicas a altas velocidades."
 );

 /* BORDE DE ATAQUE */

 crearPanel(
  lado,0,.085,.25,4.95,
  "Borde de ataque "+nombreLado,
  "Borde delantero del ala. Su forma y curvatura influyen en el flujo de aire y la sustentación.",
  metalOscuro
 );

 /* FLAPS */

 crearPanel(
  lado,.72,.98,.55,2.55,
  "Flaps "+nombreLado,
  "Superficies móviles del borde posterior interior. Al desplegarse aumentan la curvatura del ala y la sustentación a baja velocidad.",
  metalClaro
 );

 /* ALERONES */

 crearPanel(
  lado,.72,.98,2.85,4.65,
  "Alerones "+nombreLado,
  "Superficies de control situadas hacia el extremo del ala. Su movimiento permite controlar el balanceo.",
  metalOscuro
 );

 /* SPOILERS */

 crearPanel(
  lado,.36,.55,.85,2.35,
  "Spoilers "+nombreLado,
  "Paneles de la superficie superior del ala que, al levantarse, alteran el flujo de aire y reducen la sustentación.",
  metalClaro
 );

}

/* BORDE DE SALIDA Y PUNTAS REDONDEADAS */

for(const lado of [-1,1]){
 const punta=agregar(
  new THREE.SphereGeometry(.11,20,12),
  metal,
  [-2.0,.02,lado*4.95]
 );
 punta.scale.set(1,.35,1.3);
}

/* COLA HORIZONTAL CON PERFIL CURVO */

function crearCola(lado){

 const zMax=1.65;
 const n=28;
 const cN=16;
 const vertices=[];
 const indices=[];

 for(let i=0;i<=n;i++){
  const z=zMax*i/n;
  const chord=1.45-.25*z;
  const leading=-4.15-.10*z;

  for(let j=0;j<=cN;j++){
   const c=j/cN;
   const x=leading-chord*c;
   const y=.12*grosor(c)*chord;

   vertices.push(x,y+.13,z*lado);
  }
 }

 for(let i=0;i<n;i++){
  for(let j=0;j<cN;j++){
   const a=i*(cN+1)+j;
   const b=a+cN+1;
   indices.push(a,b,a+1,b,b+1,a+1);
  }
 }

 const geo=new THREE.BufferGeometry();
 geo.setAttribute("position",new THREE.Float32BufferAttribute(vertices,3));
 geo.setIndex(indices);
 geo.computeVertexNormals();

 const mesh=agregar(geo,metal);
 return mesh;
}

function panelCola(lado,c0,c1,z0,z1,nombre,descripcion){

 const vertices=[];
 const indices=[];
 const ns=12,nc=6;

 for(let i=0;i<=ns;i++){
  const z=z0+(z1-z0)*i/ns;
  const chord=1.45-.25*z;
  const leading=-4.15-.10*z;

  for(let j=0;j<=nc;j++){
   const c=c0+(c1-c0)*j/nc;
   vertices.push(
    leading-chord*c,
    .13+.12*grosor(c)*chord+.04,
    z*lado
   );
  }
 }

 for(let i=0;i<ns;i++){
  for(let j=0;j<nc;j++){
   const a=i*(nc+1)+j,b=a+nc+1;
   indices.push(a,b,a+1,b,b+1,a+1);
  }
 }

 const geo=new THREE.BufferGeometry();
 geo.setAttribute("position",new THREE.Float32BufferAttribute(vertices,3));
 geo.setIndex(indices);
 geo.computeVertexNormals();

 return seleccionarPieza(
  agregar(geo,metalClaro),
  nombre,descripcion
 );
}

for(const lado of [-1,1]){

 const nombre=lado>0?"derecho":"izquierdo";

 const est=crearCola(lado);

 seleccionarPieza(
  est,
  "Estabilizador horizontal "+nombre,
  "Superficie fija de la cola que proporciona estabilidad longitudinal."
 );

 panelCola(
  lado,.70,.99,.12,1.62,
  "Elevador "+nombre,
  "Superficie móvil posterior del estabilizador horizontal. Controla el cabeceo de la aeronave."
 );

}

/* DERIVA VERTICAL */

const formaDeriva=new THREE.Shape();
formaDeriva.moveTo(-3.6,0);
formaDeriva.lineTo(-5.65,.05);
formaDeriva.lineTo(-5.15,1.45);
formaDeriva.lineTo(-4.65,1.8);
formaDeriva.lineTo(-4.1,1.65);
formaDeriva.closePath();

const geoDeriva=new THREE.ExtrudeGeometry(formaDeriva,{
 depth:.16,bevelEnabled:true,bevelSegments:3,
 bevelSize:.035,bevelThickness:.025
});

agregar(geoDeriva,metalOscuro,[0,-.04,-.08]);

/* TOBERA */

agregar(
 new THREE.CylinderGeometry(.30,.37,.65,40),
 oscuro,[-5.75,0,0],[0,0,Math.PI/2]
);

agregar(
 new THREE.CylinderGeometry(.24,.30,.18,40),
 metalClaro,[-6.12,0,0],[0,0,Math.PI/2]
);

/* TOMAS DE AIRE LATERALES */

for(const lado of [-1,1]){
 const toma=agregar(
  new THREE.SphereGeometry(1,24,16),
  oscuro,[.9,-.02,lado*.40]
 );
 toma.scale.set(.85,.19,.12);
}

/* TREN DE ATERRIZAJE */

function rueda(x,y,z,r){
 agregar(
  new THREE.CylinderGeometry(r,r,.13,24),
  goma,[x,y,z],[Math.PI/2,0,0]
 );
 agregar(
  new THREE.CylinderGeometry(r*.4,r*.4,.145,20),
  metalClaro,[x,y,z],[Math.PI/2,0,0]
 );
}

for(const lado of [-1,1]){
 agregar(
  new THREE.CylinderGeometry(.045,.065,.52,16),
  metalOscuro,[.15,-.42,lado*.8]
 );
 rueda(.15,-.70,lado*.8,.17);
}

agregar(
 new THREE.CylinderGeometry(.05,.07,.45,16),
 metalOscuro,[3.7,-.35,0]
);
rueda(3.7,-.62,0,.13);

/* SELECCIÓN */

function seleccionar(obj){

 if(seleccionada){
  seleccionada.material=seleccionada.userData.original;
 }

 seleccionada=obj;

 if(obj){
  obj.material=amarillo;
  document.getElementById("nombre").textContent=obj.userData.nombre;
  document.getElementById("descripcion").textContent=obj.userData.descripcion;
 }

 actualizarLista();
}

/* TOQUES Y CLICS */

const raycaster=new THREE.Raycaster();
const puntero=new THREE.Vector2();
let inicioX=0,inicioY=0;

renderer.domElement.addEventListener("pointerdown",e=>{
 inicioX=e.clientX;
 inicioY=e.clientY;
});

renderer.domElement.addEventListener("pointerup",e=>{

 if(Math.hypot(e.clientX-inicioX,e.clientY-inicioY)>6)return;

 const rect=renderer.domElement.getBoundingClientRect();

 puntero.x=((e.clientX-rect.left)/rect.width)*2-1;
 puntero.y=-((e.clientY-rect.top)/rect.height)*2+1;

 raycaster.setFromCamera(puntero,camara);

 const impactos=raycaster.intersectObjects(seleccionables,false);

 if(impactos.length)seleccionar(impactos[0].object);

});

/* BUSCADOR */

const lista=document.getElementById("lista");

function crearLista(filtro=""){

 lista.innerHTML="";

 seleccionables
 .filter(p=>p.userData.nombre.toLowerCase().includes(filtro.toLowerCase()))
 .forEach(p=>{
  const b=document.createElement("button");
  b.textContent=p.userData.nombre;
  b.onclick=()=>seleccionar(p);
  lista.appendChild(b);
 });

 actualizarLista();
}

function actualizarLista(){
 lista.querySelectorAll("button").forEach(b=>{
  b.classList.toggle(
   "active",
   !!seleccionada&&b.textContent===seleccionada.userData.nombre
  );
 });
}

crearLista();

document.getElementById("buscador").addEventListener("input",e=>{
 crearLista(e.target.value);
});

/* VISTAS */

function cambiarVista(x,y,z,boton){

 camara.position.set(x,y,z);
 controles.target.set(0,0,0);
 controles.update();

 document.querySelectorAll(".toolbar button")
 .forEach(b=>b.classList.remove("active"));

 document.getElementById(boton).classList.add("active");
}

document.getElementById("btn3d").onclick=()=>{
 cambiarVista(10,7,12,"btn3d");
};

document.getElementById("btnarriba").onclick=()=>{
 cambiarVista(0,17,.01,"btnarriba");
};

document.getElementById("btnlado").onclick=()=>{
 cambiarVista(0,1,19,"btnlado");
};

/* RESTABLECER */

document.getElementById("reiniciar").onclick=()=>{

 if(seleccionada){
  seleccionada.material=seleccionada.userData.original;
 }

 seleccionada=null;

 document.getElementById("nombre").textContent="Ala completa";
 document.getElementById("descripcion").textContent=
 "Superficie sustentadora principal del Cougar, con configuración en flecha.";

 cambiarVista(10,7,12,"btn3d");
 actualizarLista();
};

/* ANIMACIÓN */

function animar(){
 requestAnimationFrame(animar);
 controles.update();
 renderer.render(escena,camara);
}
animar();

/* RESPONSIVE */

new ResizeObserver(()=>{
 const w=visor.clientWidth;
 const h=visor.clientHeight;
 if(!w||!h)return;
 camara.aspect=w/h;
 camara.updateProjectionMatrix();
 renderer.setSize(w,h);
}).observe(visor);

</script>
</body>
</html>
