<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<title>Дом с Салатами</title>
<style>
html,body{margin:0;height:100%;background:#111;overflow:hidden;font-family:system-ui,sans-serif;color:#fff;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{display:block;width:100%;height:100%}
#cross{position:fixed;left:50%;top:50%;width:8px;height:8px;margin:-4px;border-radius:50%;background:#fff8;pointer-events:none}
#joy{position:fixed;left:calc(24px + env(safe-area-inset-left,0px));bottom:calc(28px + env(safe-area-inset-bottom,0px));width:130px;height:130px;border-radius:50%;background:#ffffff22;border:2px solid #fff5;touch-action:none}
#knob{position:absolute;left:35px;top:35px;width:60px;height:60px;border-radius:50%;background:#fffc;pointer-events:none}
#act{position:fixed;right:calc(24px + env(safe-area-inset-right,0px));bottom:calc(40px + env(safe-area-inset-bottom,0px));min-width:110px;max-width:42vw;padding:18px 14px;border-radius:40px;border:2px solid #fff8;background:#3a7bd5cc;color:#fff;font-size:16px;font-weight:600;touch-action:manipulation}
#act.off{opacity:.35}
#jump{position:fixed;right:calc(40px + env(safe-area-inset-right,0px));bottom:calc(130px + env(safe-area-inset-bottom,0px));width:64px;height:64px;border-radius:50%;border:2px solid #fff8;background:#2fa36bcc;color:#fff;font-size:32px;font-weight:600;touch-action:manipulation}
.top{z-index:20;position:fixed;top:calc(10px + env(safe-area-inset-top,0px));padding:9px 14px;border-radius:20px;border:2px solid #fff6;background:#000a;color:#fff;font-size:14px;font-weight:600;touch-action:manipulation}
#restart{left:calc(10px + env(safe-area-inset-left,0px))}
#fxb{right:calc(10px + env(safe-area-inset-right,0px))}
#inv{z-index:20;position:fixed;top:calc(56px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);display:flex;gap:6px;max-width:96vw}
.it{cursor:pointer;touch-action:manipulation;width:46px;height:46px;border-radius:12px;background:#0008;border:2px solid #fff4;display:flex;align-items:center;justify-content:center;font-size:26px}
#toast{position:fixed;left:50%;top:30%;transform:translateX(-50%);background:#000b;padding:10px 18px;border-radius:14px;font-size:16px;text-align:center;max-width:80vw;opacity:0;transition:opacity .3s;pointer-events:none}
#modal{z-index:10;position:fixed;inset:0;background:#000a;display:none;align-items:center;justify-content:center}
#box{background:#222;border-radius:18px;padding:18px;width:min(88vw,380px);text-align:center;position:relative;max-height:92vh;overflow:auto}
#box h3{margin:0 0 6px}#box p{margin:0 0 12px;font-size:13px;opacity:.7}
.row{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin:8px 0}
.btn{width:64px;height:64px;border-radius:14px;border:2px solid #fff5;background:#333;font-size:34px;color:#fff;touch-action:manipulation}
.slot{width:70px;height:70px;border-radius:14px;border:2px dashed #fff6;display:flex;align-items:center;justify-content:center;font-size:36px}
.go{padding:12px 26px;border-radius:24px;border:0;background:#e8913a;color:#fff;font-size:16px;font-weight:700;margin-top:6px}
.go:disabled{opacity:.4}
#x{position:absolute;right:10px;top:6px;background:none;border:0;color:#fff;font-size:26px}
#menu{position:fixed;inset:0;display:none;flex-direction:column;justify-content:flex-end;align-items:center;z-index:30;pointer-events:none}
#mp{pointer-events:auto;background:#000c;border-radius:22px 22px 0 0;padding:14px 16px calc(16px + env(safe-area-inset-bottom,0px));width:min(100vw,440px);box-sizing:border-box;text-align:center;max-height:68vh;overflow:auto;touch-action:pan-y}
.fp{width:30px;height:30px;border-radius:6px;border:3px solid transparent;touch-action:manipulation}.fp.on{border-color:#fff}
#fpal{display:flex;gap:6px;justify-content:center;margin:8px 0;flex-wrap:wrap}.sm{background:#555;padding:8px 16px;font-size:14px;margin:4px}
#mp h2{margin:0 0 8px;font-size:22px}
#mp input{width:100%;box-sizing:border-box;padding:12px;border-radius:12px;border:2px solid #fff4;background:#222;color:#fff;font-size:17px;text-align:center;margin:5px 0;user-select:text;-webkit-user-select:text;touch-action:manipulation}
#sw{display:flex;gap:8px;justify-content:center;margin:8px 0;flex-wrap:wrap}
.sw{width:34px;height:34px;border-radius:50%;border:3px solid transparent;touch-action:manipulation}
.sw.on{border-color:#fff}
#cr{display:flex;gap:8px;align-items:center}
#rnd{padding:10px 14px;border-radius:12px;border:2px solid #fff4;background:#333;color:#fff;font-size:20px;touch-action:manipulation}
#mmsg{min-height:20px;font-size:13px;color:#ffd27a;margin:4px 0}
.hint{font-size:12px;opacity:.65;margin:2px 0 6px}
.bd{display:grid;grid-template-columns:repeat(8,1fr);width:min(76vw,320px);margin:8px auto;border:2px solid #000}
.cl{display:flex;align-items:center;justify-content:center;aspect-ratio:1;font-size:min(7.5vw,30px);cursor:pointer;line-height:1}
.pcs{width:42px;font-size:26px;background:#8a6a3a;border-radius:6px}
.ctr{min-height:44px;width:100%}
.l{background:#e8d4a8}.d{background:#6b4a2b}.s{box-shadow:inset 0 0 0 3px #3a9bff}
.w{color:#fff;text-shadow:0 0 2px #000,0 0 2px #000}.b{color:#111;text-shadow:0 0 1px #fff}
</style></head><body>
<div id="cross"></div><div id="inv"></div>
<div id="toast"></div>
<div id="joy"><div id="knob"></div></div>
<button id="act" class="off">—</button>
<button id="jump">↑</button>
<button id="restart" class="top">☰ Меню</button>
<button id="fxb" class="top">✨ Эффекты</button>
<div id="menu"><div id="mp"><h2>Дом с Салатами</h2>
<input id="nick" maxlength="14" placeholder="Никнейм" value="Игрок" autocomplete="off">
<div id="sw"></div>
<label class="hint">Свой цвет: <input id="ccol" type="color" value="#3a7bd5" style="width:56px;height:32px;padding:0;margin:0 0 0 6px;vertical-align:middle"></label>
<button id="fbtn" class="go sm">🎨 Нарисовать лицо</button>
<div id="fed" style="display:none"><canvas id="fcv" width="192" height="192" style="touch-action:none;border:2px solid #fff4;image-rendering:pixelated"></canvas><div id="fpal"></div><button id="ffl" class="go sm">🪣 Залить всё цветом</button><button id="frs" class="go sm">😊 Сбросить на улыбку</button></div>
<div id="cr"><input id="code" inputmode="numeric" maxlength="5" placeholder="Код комнаты (5 цифр)" autocomplete="off"><button id="rnd" title="Случайный код">🎲</button></div>
<div class="hint">Пусто — игра в одиночку. Второй игрок вводит тот же код и попадает к тебе.</div>
<div id="mmsg"></div><button id="play" class="go">▶ Играть</button></div></div>
<div id="modal"><div id="box"><button id="x">×</button><div id="mc"></div></div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
var MP={room:null,app:false,rg:null,key:'',last:0,had:false,t:0,code:''};
const FR={apple:{n:'Яблоко',e:'🍎',c:0xe02424},carrot:{n:'Морковка',e:'🥕',c:0xff7a1a},grape:{n:'Виноград',e:'🍇',c:0x8e3be0},banana:{n:'Банан',e:'🍌',c:0xffe135},lime:{n:'Лайм',e:'🍈',c:0x7ae620}};
const RC={'grape,grape':{n:'Салат уменьшения',e:'🥗',fx:'shrink'},'lime,lime':{n:'Салат увеличения',e:'🥗',fx:'grow'},'apple,carrot':{n:'Обычный салат',e:'🥗',fx:'reset'},'banana,banana':{n:'Салат скорости',e:'🥗',fx:'fast'},'banana,carrot':{n:'Салат замедления',e:'🥗',fx:'slow'},'apple,banana':{n:'Ключевой салат',e:'🥗',fx:'key'},'apple,lime':{n:'Салат прыжка',e:'🥗',fx:'jump'},'apple,grape':{n:'Салат тяжести',e:'🥗',fx:'heavy'},'grape,lime':{n:'Салат обычного роста',e:'🥗',fx:'norm'},'carrot,carrot':{n:'Салат дальнозоркости',e:'🥗',fx:'far'},'carrot,lime':{n:'Салат широкого обзора',e:'🥗',fx:'wide'},'carrot,grape':{n:'Салат тоннельного зрения',e:'🥗',fx:'tunnel'},'banana,lime':{n:'Салат двойного прыжка',e:'🥗',fx:'dj'},'banana,grape':{n:'Салат призрака',e:'🥗',fx:'ghost'},'apple,apple':{n:'Антигравитация',e:'🥗',fx:'anti'},};
const ORD={'carrot,banana':{n:'Салат наоборот',e:'🥗',fx:'rev'},'lime,banana':{n:'Великанский шаг',e:'🥗',fx:'step'},'grape,banana':{n:'Салат липкости',e:'🥗',fx:'sticky'},'lime,apple':{n:'Радужный салат',e:'🥗',fx:'rainbow'},'grape,apple':{n:'Салат тьмы',e:'🥗',fx:'dark'}};
const DESC={shrink:'размер ÷2',grow:'размер ×2 (до ×8)',reset:'сброс эффектов',fast:'скорость ×2',slow:'скорость ×0,5',key:'можно взять ключ',jump:'прыжок выше ×2',heavy:'прыжок ниже, падение быстрее',norm:'обычный рост',far:'дальность ×2',wide:'широкий обзор',tunnel:'узкий обзор',dj:'двойной прыжок',ghost:'сквозь мебель',anti:'ходьба по потолку',rev:'управление наоборот',step:'шаг на мебель',sticky:'нельзя прыгать',rainbow:'цвета меняются',dark:'свет гаснет'};
const MUSH={n:'Непонятное месиво',e:'🥣',fx:'none'};
const DC={shrink:0x8e3be0,grow:0x7ae620,fast:0xffe135,slow:0x4aa3ff,key:0xffd700};
const H=4.2,TZ=1.3,BX=-.25,BY=.79,CX=.5,UB=.71;
const scene=new THREE.Scene();scene.background=new THREE.Color(0x1a1a22);
const cam=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,0.05,60);cam.rotation.order='YXZ';
const ren=new THREE.WebGLRenderer({antialias:true});ren.setPixelRatio(Math.min(devicePixelRatio,2));ren.setSize(innerWidth,innerHeight);document.body.prepend(ren.domElement);
const hemi=new THREE.HemisphereLight(0xffffff,0x665544,0.75);scene.add(hemi);
const pl=new THREE.PointLight(0xfff0d0,0.9,30);pl.position.set(0,H-.4,0);scene.add(pl);
const pl2=new THREE.PointLight(0xffe08a,0.8,12);pl2.position.set(-4.5,H-.4,0);scene.add(pl2);
function box(w,h,d,col,x,y,z,p){const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),new THREE.MeshStandardMaterial({color:col,roughness:.8}));m.position.set(x,y,z);(p||scene).add(m);return m}
// пол и потолок
box(6,.1,8,0x9a7650,0,-.05,0);box(3,.1,4,0x6f5a40,-4.5,-.05,0);
const ceilA=box(6,.1,8,0xeeeeee,0,H+.05,0),ceilB=box(3,.1,4,0xeeeeee,-4.5,H+.05,0);
box(3.2,.02,3.2,0x6a8fb0,0,.01,2.3);
// стены (высота меняется вместе с потолком)
const walls=[];function wall(x,z,w,d){walls.push(box(w,1,d,0xd8cfc0,x,.5,z))}
wall(0,-4,6,.1);wall(0,4,6,.1);wall(3,0,.1,8);wall(-3,-2.275,.1,3.45);wall(-3,2.275,.1,3.45);wall(-6,0,.1,4);wall(-4.5,-2,3,.1);wall(-4.5,2,3,.1);
const lintel=box(.1,1,1.1,0xd8cfc0,-3,.5,0);
const act=[];
// стол
const tb=new THREE.Group();scene.add(tb);box(1.8,.08,1,0x7a4a24,0,.75,TZ,tb);
[[-.8,-.4],[.8,-.4],[-.8,.4],[.8,.4]].forEach(([a,b])=>box(.08,.75,.08,0x5a3418,a,.375,TZ+b,tb));
// диван (смотрит на стол и кухню)
const sofa=new THREE.Group();scene.add(sofa);sofa.userData.type='sofa';
box(2.4,.45,.9,0x3b5b8c,0,.25,3.2,sofa);box(2.4,.7,.25,0x34507c,0,.7,3.6,sofa);box(.25,.6,.9,0x34507c,-1.1,.5,3.2,sofa);box(.25,.6,.9,0x34507c,1.1,.5,3.2,sofa);act.push(sofa);
// кухня на северной стене напротив стола
const fr=new THREE.Group();scene.add(fr);fr.userData.type='fridge';
box(1,2,.8,0xf2f2f2,-2,1,-3.6,fr);box(.05,.8,.05,0x888888,-1.6,1.3,-3.17,fr);box(.9,.02,.02,0x999999,-2,1.45,-3.19,fr);act.push(fr);
box(3,.9,.7,0xb08a5a,0,.45,-3.65);box(3.1,.06,.76,0x444444,0,.93,-3.65);
const ov=new THREE.Group();scene.add(ov);ov.userData.type='oven';
box(.9,.6,.05,0x222222,0,.5,-3.28,ov);box(.6,.35,.03,0xff9040,0,.5,-3.25,ov);box(.7,.04,.05,0xaaaaaa,0,.82,-3.26,ov);act.push(ov);
// дверь
const dr=new THREE.Group();scene.add(dr);dr.userData.type='door';
box(.1,2.2,1.1,0x6b3f1d,-3,1.1,0,dr);box(.08,.08,.14,0xd4af37,-2.92,1.1,.4,dr);act.push(dr);
// золотой холодильник в маленькой комнате
const gf=new THREE.Group();scene.add(gf);gf.userData.type='gold';
box(.8,2,1,0xe6b422,-5.45,1,0,gf);box(.05,.8,.05,0xfff0a0,-5.02,1.3,.35,gf);box(.02,.02,.9,0xb08810,-5.04,1.45,0,gf);
gf.children.forEach(m=>{m.material.metalness=.7;m.material.roughness=.35});act.push(gf);
// ключ под столом
const kg=new THREE.Group();kg.userData.type='key';kg.position.set(0,.67,TZ);scene.add(kg);
{const km=new THREE.MeshStandardMaterial({color:0xffd700,emissive:0xffb300,emissiveIntensity:.6});
const rg=new THREE.Mesh(new THREE.TorusGeometry(.03,.009,8,16),km);rg.rotation.x=Math.PI/2;rg.position.x=-.06;kg.add(rg);
const sh=new THREE.Mesh(new THREE.BoxGeometry(.12,.012,.012),km);kg.add(sh);const tt=new THREE.Mesh(new THREE.BoxGeometry(.012,.012,.03),km);tt.position.set(.05,0,.012);kg.add(tt);
kg.add(new THREE.Mesh(new THREE.BoxGeometry(.3,.12,.3),new THREE.MeshBasicMaterial({visible:false})));act.push(kg)}
const kl=new THREE.PointLight(0xffd54a,0,3);kl.position.copy(kg.position);scene.add(kl);
const crystals=[];Object.values(FR).forEach((f,i)=>{const m=new THREE.Mesh(new THREE.IcosahedronGeometry(.07,0),new THREE.MeshStandardMaterial({color:f.c,emissive:f.c,emissiveIntensity:.35,flatShading:true,transparent:true,opacity:.85}));m.position.set([-1.2,-.9,.9,1.2,1.45][i],1.03,-3.65);scene.add(m);crystals.push(m)});
// меню салатов над духовкой
{const c=document.createElement('canvas');c.width=1024;c.height=720;const g=c.getContext('2d');g.fillStyle='#2b2118';g.fillRect(0,0,1024,720);g.strokeStyle='#d4af37';g.lineWidth=8;g.strokeRect(6,6,1012,708);g.fillStyle='#ffd700';g.font='bold 40px sans-serif';g.textAlign='center';g.fillText('Меню салатов',512,58);g.textAlign='left';g.fillStyle='#fff';g.font='19px sans-serif';
Object.entries(RC).map(([k,r])=>[r,k.split(',').map(x=>FR[x].e).join(' + ')]).concat(Object.entries(ORD).map(([k,r])=>[r,k.split(',').map(x=>FR[x].e).join(' → ')])).forEach(([r,rc],i)=>{const x=24+(i>=10?512:0),y=104+(i%10)*60;g.fillStyle='#fff';g.font='19px sans-serif';g.fillText('🥗 '+r.n+' — '+DESC[r.fx],x,y);g.fillStyle='#ffd700';g.font='24px sans-serif';g.fillText(rc,x+30,y+28)});
const mn=new THREE.Mesh(new THREE.PlaneGeometry(2.8,1.97),new THREE.MeshBasicMaterial({map:new THREE.CanvasTexture(c)}));mn.position.set(0,2.75,-3.94);scene.add(mn)}
// шахматы
const chess=new THREE.Group();scene.add(chess);chess.userData.type='chess';act.push(chess);
const CH={b:[],c:[],sel:null},CHOB=[];
{const cv2=document.createElement('canvas');cv2.width=cv2.height=8;const g=cv2.getContext('2d');for(let r=0;r<8;r++)for(let c=0;c<8;c++){g.fillStyle=(r+c)%2?'#6b4a2b':'#e8d4a8';g.fillRect(c,r,1,1)}
const tex=new THREE.CanvasTexture(cv2);tex.magFilter=THREE.NearestFilter;const sm=new THREE.MeshStandardMaterial({color:0x4a2f18});
const bm=new THREE.Mesh(new THREE.BoxGeometry(.8,.02,.8),[sm,sm,new THREE.MeshStandardMaterial({map:tex}),sm,sm,sm]);bm.position.set(BX,BY+.01,TZ);chess.add(bm);
const cc=0x8a6a3a;box(.3,.02,.3,cc,CX,BY+.01,TZ,chess);box(.3,.08,.02,cc,CX,BY+.04,TZ+.14,chess);box(.3,.08,.02,cc,CX,BY+.04,TZ-.14,chess);box(.02,.08,.3,cc,CX+.14,BY+.04,TZ,chess);box(.02,.08,.3,cc,CX-.14,BY+.04,TZ,chess)}
const pcs=new THREE.Group();pcs.position.y=BY+.02;chess.add(pcs);
const PH={P:.06,R:.08,N:.09,B:.1,Q:.12,K:.14};
function mkPiece(code){const t=code[1],m=new THREE.MeshStandardMaterial({color:code[0]==='w'?0xf0e8d8:0x2a2a2a,roughness:.5}),h=PH[t],g=new THREE.Group();
const b=new THREE.Mesh(new THREE.CylinderGeometry(.025,.035,h,10),m);b.position.y=h/2;g.add(b);
const tp=new THREE.Mesh(t==='N'?new THREE.BoxGeometry(.04,.04,.06):t==='R'?new THREE.BoxGeometry(.06,.03,.06):new THREE.SphereGeometry(t==='P'?.03:.035,10,8),m);tp.position.y=h+.01;g.add(tp);return g}
function chSync(){if(MP.room&&!MP.app)chPush();while(pcs.children.length)pcs.remove(pcs.children[0]);CHOB.length=0;
CH.b.forEach((p,i)=>{if(!p)return;const x=BX+((i&7)-3.5)*.1,z=TZ+((i>>3)-3.5)*.1,m=mkPiece(p);m.position.set(x,0,z-TZ+TZ);pcs.add(m);CHOB.push([x,z,.035,.035,BY+.02+PH[p[1]]+.04,UB])})}
function chInit(){const bk=['R','N','B','Q','K','B','N','R'];CH.b=Array(64).fill('');for(let c=0;c<8;c++){CH.b[c]='b'+bk[c];CH.b[8+c]='bP';CH.b[48+c]='wP';CH.b[56+c]='w'+bk[c]}CH.c=[];CH.sel=null;chSync()}
chInit();
// хитбоксы: cx,cz,hw,hd,верх,[низ — под чем можно пройти]
const BIG=1e9,DOOROB=[-3,0,.05,.55,BIG];
const OB=[[0,TZ,.9,.5,.79,UB],[BX,TZ,.4,.4,BY+.02,UB],[CX,TZ,.15,.15,BY+.08,UB],
[0,3.2,1.2,.45,.475],[0,3.6,1.2,.125,1.05],[-1.1,3.2,.125,.45,.8],[1.1,3.2,.125,.45,.8],
[-2,-3.6,.5,.4,2],[0,-3.65,1.5,.35,.96],[-5.45,0,.4,.5,2],
[0,-4,3.05,.05,BIG],[0,4,3.05,.05,BIG],[3,0,.05,4.05,BIG],[-3,-2.275,.05,1.725,BIG],[-3,2.275,.05,1.725,BIG],[-6,0,.05,2.05,BIG],[-4.5,-2,1.55,.05,BIG],[-4.5,2,1.55,.05,BIG],
[-3,0,.05,.55,BIG,2.2],DOOROB];
const allOB=()=>OB.concat(CHOB);
function ground(){let g=0;if(E.ghost)return 0;allOB().forEach(([cx,cz,hw,hd,tp])=>{if(tp<BIG&&Math.abs(P.x-cx)<hw+.15*P.sc&&Math.abs(P.z-cz)<hd+.15*P.sc&&P.y>=tp-STP()&&tp>g)g=tp});return g}
function underTable(){return Math.abs(P.x)<.9&&Math.abs(P.z-TZ)<.5&&P.y+1.7*P.sc<UB}
const START={x:-2.2,z:0,yaw:-Math.PI/2,pitch:0,sc:1,tsc:1,spd:1,y:0,vy:0,sit:false,keyfx:false,roll:0,jc:0};
const P=Object.assign({inv:[],oven:[]},START),S={door:false,key:false};
const mkE=()=>({jumpH:1,grav:1,reach:1,fov:70,dj:false,ghost:false,anti:false,rev:false,step:false,sticky:false,rainbow:false,dark:false});let E=mkE(),Hcur=H,rbOn=false;
const STP=()=>(E.step?1.3:.2)*P.sc;
const NEW={jump:()=>{E.jumpH=Math.min(4,E.jumpH*2);return 'Прыжки стали выше!'},heavy:()=>{E.jumpH=Math.max(.25,E.jumpH/2);E.grav=Math.min(3,E.grav*1.5);return 'Ты стал тяжёлым: прыжки ниже, падаешь быстрее'},far:()=>{E.reach=Math.min(4,E.reach*2);return 'Ты дотягиваешься в 2 раза дальше!'},wide:()=>{E.fov=100;return 'Угол обзора стал шире'},tunnel:()=>{E.fov=40;return 'Обзор сузился...'},dj:()=>{E.dj=true;return 'Теперь можно прыгнуть ещё раз в воздухе!'},ghost:()=>{E.ghost=true;return 'Ты проходишь сквозь мебель, но не сквозь стены'},anti:()=>{E.anti=true;P.sit=false;return 'Тебя тянет вверх!'},rev:()=>{E.rev=true;return 'Управление теперь наоборот'},step:()=>{E.step=true;return 'Великанский шаг: можно шагать на мебель'},sticky:()=>{E.sticky=true;return 'Ты липкий: прыгать нельзя'},rainbow:()=>{E.rainbow=true;return 'Цвета комнаты меняются!'},dark:()=>{E.dark=true;return 'Свет погас... кристаллы и ключ светятся'}};
let jx=0,jy=0,modal=null;
const $=id=>document.getElementById(id);
function toast(t){const e=$('toast');e.textContent=t;e.style.opacity=1;clearTimeout(toast.t);toast.t=setTimeout(()=>e.style.opacity=0,2400)}
function renderInv(){$('inv').innerHTML='';P.inv.forEach((it,i)=>{const d=document.createElement('div');d.className='it';d.textContent=it.e;if(it.c)d.style.boxShadow='0 0 10px #'+it.c.toString(16).padStart(6,'0');d.onclick=()=>useItem(i);$('inv').appendChild(d)})}
function useItem(i){const it=P.inv[i];
 if(modal==='oven'){if(it.kind!=='fruit'||P.oven.length>=2)return;P.oven.push(P.inv.splice(i,1)[0]);renderInv();openOven();return}
 if(modal)return;
 if(it.kind==='key'){toast('Этим ключом можно открыть дверь');return}
 if(it.fx==='shrink'){P.tsc/=2;toast('Ты стал в 2 раза меньше!')}
 else if(it.fx==='grow'){if(P.tsc*2>8.01){toast('Ты достиг предела роста! Больше расти нельзя');return}P.tsc*=2;toast('Ты стал в 2 раза больше! Потолок поднимается')}
 else if(it.fx==='fast'){P.spd=Math.min(4,P.spd*2);toast('Ты стал быстрее!')}
 else if(it.fx==='slow'){P.spd=Math.max(.25,P.spd/2);toast('Ты стал медленнее...')}
 else if(it.fx==='key'){P.keyfx=true;toast('Ты почувствовал силу ключа! Теперь можно взять ключ')}
 else if(it.fx==='reset'){P.tsc=1;P.spd=1;P.keyfx=false;E=mkE();toast('Все эффекты сброшены!')}
 else if(it.fx==='norm'){P.tsc=1;toast('Твой рост стал обычным!')}
 else if(NEW[it.fx])toast(NEW[it.fx]())
 else toast(it.kind==='dish'?'Съедено. Ничего не произошло':'Вкусно, но ничего не произошло');
 P.inv.splice(i,1);renderInv()}
function closeModal(){if(modal==='oven'){P.inv.push(...P.oven);P.oven=[];renderInv()}modal=null;$('modal').style.display='none'}
$('x').onclick=closeModal;
function openFridge(){modal='fridge';$('modal').style.display='flex';$('mc').innerHTML='<h3>Холодильник</h3><p>Возьми кристальные фрукты</p><div class="row" id="fl"></div>';
 Object.keys(FR).forEach(k=>{const b=document.createElement('button');b.className='btn';b.textContent=FR[k].e;b.style.boxShadow='0 0 12px #'+FR[k].c.toString(16).padStart(6,'0');b.title=FR[k].n;b.onclick=()=>{if(P.inv.length>=7){toast('Руки заняты!');return}P.inv.push({kind:'fruit',id:k,e:FR[k].e,c:FR[k].c});renderInv();toast('Взял: '+FR[k].n)};$('fl').appendChild(b)})}
function openOven(){modal='oven';$('modal').style.display='flex';
 $('mc').innerHTML='<h3>Духовка</h3><p>Выбери 2 фрукта сверху (из рюкзака) и готовь. Рецептов нет — угадывай!</p><div class="row" id="os"></div><button class="go" id="cook">Готовить</button>';
 for(let i=0;i<2;i++){const s=document.createElement('div');s.className='slot';const it=P.oven[i];if(it){s.textContent=it.e;s.onclick=()=>{P.inv.push(P.oven.splice(i,1)[0]);renderInv();openOven()}}$('os').appendChild(s)}
 $('cook').disabled=P.oven.length<2;
 $('cook').onclick=()=>{const ids=P.oven.map(f=>f.id),r=ORD[ids.join(',')]||RC[ids.slice().sort().join(',')]||MUSH;P.oven=[];P.inv.push({kind:'dish',e:r.e,fx:r.fx,c:DC[r.fx]||0xff7a1a});renderInv();closeModal();toast('Готово: '+r.n+'! Нажми на блюдо в рюкзаке, чтобы съесть')}}
// эффекты
const fmt=n=>+n.toFixed(3);
function openFx(){modal='fx';$('modal').style.display='flex';const l=[];
 if(P.tsc!==1)l.push('📏 Размер: ×'+fmt(P.tsc));if(P.spd!==1)l.push('💨 Скорость: ×'+fmt(P.spd));if(P.keyfx)l.push('🗝️ Ключевой: можно взять ключ');
 if(E.jumpH!==1)l.push('🦘 Высота прыжка: ×'+fmt(E.jumpH));if(E.grav!==1)l.push('🌍 Гравитация: ×'+fmt(E.grav));if(E.reach!==1)l.push('🤏 Дальность: ×'+fmt(E.reach));if(E.fov!==70)l.push(E.fov>70?'👁️ Широкий обзор':'🕳️ Тоннельное зрение');
 [['dj','⏫ Двойной прыжок'],['ghost','👻 Призрак: сквозь мебель'],['anti','🙃 Антигравитация'],['rev','🔄 Управление наоборот'],['step','🦶 Великанский шаг'],['sticky','🍯 Липкость: нет прыжков'],['rainbow','🌈 Радужные стены'],['dark','🌑 Тьма']].forEach(([k,t])=>{if(E[k])l.push(t)});
 $('mc').innerHTML='<h3>Эффекты</h3>'+(l.length?l.map(x=>'<p style="font-size:16px;opacity:1">'+x+'</p>').join(''):'<p>Сейчас нет действующих эффектов</p>')}
$('fxb').onclick=()=>{if(modal==='fx'){closeModal();return}if(modal)return;openFx()};
// шахматы UI
const GL={K:'\u265a',Q:'\u265b',R:'\u265c',B:'\u265d',N:'\u265e',P:'\u265f\uFE0E'};
function openChess(){modal='chess';$('modal').style.display='flex';renderChess()}
function renderChess(){const s=CH.sel;let h='<h3>Шахматы</h3><p>Выбери фигуру, затем пустую клетку. Фигуру можно убрать в контейнер и потом вернуть.</p><div class="bd">';
for(let i=0;i<64;i++){const p=CH.b[i],r=i>>3,c=i&7;h+='<div class="cl '+((r+c)%2?'d':'l')+(s&&s.f==='b'&&s.i===i?' s':'')+'" data-i="'+i+'">'+(p?'<span class="'+p[0]+'">'+GL[p[1]]+'</span>':'')+'</div>'}
h+='</div><p style="margin:6px 0 2px">Контейнер:</p><div class="row ctr">';
CH.c.forEach((p,k)=>{h+='<div class="cl pcs'+(s&&s.f==='c'&&s.i===k?' s':'')+'" data-k="'+k+'"><span class="'+p[0]+'">'+GL[p[1]]+'</span></div>'});
h+='</div><div class="row"><button class="go" id="toC"'+(s&&s.f==='b'?'':' disabled')+'>В контейнер</button><button class="go" id="rs" style="background:#555">Расставить заново</button></div>';
$('mc').innerHTML=h;
$('mc').querySelectorAll('[data-i]').forEach(e=>e.onclick=()=>chCell(+e.dataset.i));
$('mc').querySelectorAll('[data-k]').forEach(e=>e.onclick=()=>{const k=+e.dataset.k;CH.sel=s&&s.f==='c'&&s.i===k?null:{f:'c',i:k};renderChess()});
$('toC').onclick=()=>{if(s&&s.f==='b'){CH.c.push(CH.b[s.i]);CH.b[s.i]='';CH.sel=null;chSync();renderChess()}};
$('rs').onclick=()=>{chInit();renderChess()}}
function chCell(i){const s=CH.sel;if(CH.b[i]){CH.sel=s&&s.f==='b'&&s.i===i?null:{f:'b',i}}else if(s){if(s.f==='b'){CH.b[i]=CH.b[s.i];CH.b[s.i]=''}else CH.b[i]=CH.c.splice(s.i,1)[0];CH.sel=null;chSync()}renderChess()}
// взаимодействие
const rc=new THREE.Raycaster();let cur=null;
function look(){if(P.sit){cur='stand';return}
 rc.setFromCamera({x:0,y:0},cam);rc.far=Math.max(3.2*P.sc,2.4)*E.reach;const h=rc.intersectObjects(act,true)[0];cur=null;
 if(h){let o=h.object;while(o&&!o.userData.type)o=o.parent;cur=o&&o.userData.type}}
const LB={sofa:'Сесть',fridge:'Открыть холодильник',oven:'Духовка',door:'Открыть дверь',stand:'Встать',chess:'Играть в шахматы',key:'Взять ключ',gold:'Золотой холодильник'};
function interact(){if(modal||!cur)return;
 if(cur==='fridge')openFridge();else if(cur==='oven')openOven();else if(cur==='chess')openChess();
 else if(cur==='gold')toast('Золотой холодильник... Его пока никак не открыть ✨');
 else if(cur==='key'){if(!underTable())toast('Ключ можно взять, только находясь под столом');else if(!P.keyfx)toast('Ты не можешь взять ключ... Нужен особый салат');else{S.key=true;kg.visible=false;act.splice(act.indexOf(kg),1);P.inv.push({kind:'key',e:'🗝️',c:0xffd700});renderInv();toast('Ты взял ключ от двери!')}}
 else if(cur==='door'){const k=P.inv.findIndex(i=>i.kind==='key');if(k<0)toast('Дверь заперта. Нужен ключ 🔒');else{P.inv.splice(k,1);renderInv();S.door=true;dr.visible=false;act.splice(act.indexOf(dr),1);OB.splice(OB.indexOf(DOOROB),1);toast('Дверь открыта!')}}
 else if(cur==='stand'){P.sit=false;P.z=2.4}
 else if(cur==='sofa'){if(P.sc<.49){toast('Ты слишком маленький, чтобы залезть на диван');return}P.sit=true;P.y=0;P.vy=0;P.x=0;P.z=3.15;P.yaw=0;P.pitch=-.1}}
$('act').addEventListener('click',interact);
function grounded(){return E.anti?P.y>=Hcur-.01:P.y<=ground()+.01}
function jv(){return Math.sqrt(2*20*P.sc*E.grav*.9*P.sc*E.jumpH)}
function jump(){const up=E.anti?-1:1;if(P.sit||modal||E.sticky||P.vy*up>0||!grounded())return;P.vy=up*jv();P.jc=1}
function airJump(){if(P.sit||modal||E.sticky||E.anti||!E.dj||P.jc>=2||grounded())return;P.vy=jv();P.jc=2}
function restart(){Object.assign(P,START,{inv:[],oven:[]});E=mkE();
 if(S.door){act.push(dr);OB.push(DOOROB)}S.door=false;dr.visible=true;
 if(S.key){act.push(kg)}S.key=false;kg.visible=true;
 modal=null;$('modal').style.display='none';renderInv();CH.v=0;chInit();jx=jy=0;jh=false}
$('restart').addEventListener('click',goToMenu);
let jh=false,jp=false;const jb=$('jump');
jb.addEventListener('pointerdown',e=>{e.preventDefault();jh=true;jp=true;jb.setPointerCapture(e.pointerId)});
['pointerup','pointercancel','lostpointercapture'].forEach(n=>jb.addEventListener(n,()=>jh=false));
// джойстик
const joy=$('joy'),kn=$('knob');let jid=null;
function jm(e){const r=joy.getBoundingClientRect();let dx=e.clientX-(r.left+65),dy=e.clientY-(r.top+65);const l=Math.hypot(dx,dy),m=50;if(l>m){dx*=m/l;dy*=m/l}kn.style.left=35+dx+'px';kn.style.top=35+dy+'px';jx=dx/m;jy=-dy/m}
joy.addEventListener('pointerdown',e=>{jid=e.pointerId;joy.setPointerCapture(jid);jm(e)});
joy.addEventListener('pointermove',e=>{if(e.pointerId===jid)jm(e)});
const je=e=>{if(e.pointerId===jid){jid=null;jx=jy=0;kn.style.left=kn.style.top='35px'}};
joy.addEventListener('pointerup',je);joy.addEventListener('pointercancel',je);joy.addEventListener('lostpointercapture',je);
// камера
let lid=null,lx=0,ly=0;const cv=ren.domElement;
cv.addEventListener('pointerdown',e=>{lid=e.pointerId;try{cv.setPointerCapture(lid)}catch(_){}lx=e.clientX;ly=e.clientY});
cv.addEventListener('pointermove',e=>{if(e.pointerId!==lid)return;const sg=P.roll>1.57?-1:1;P.yaw-=(e.clientX-lx)*.005*sg;P.pitch=Math.max(-1.4,Math.min(1.4,P.pitch-(e.clientY-ly)*.005*sg));lx=e.clientX;ly=e.clientY});
const le=e=>{if(e.pointerId===lid)lid=null};cv.addEventListener('pointerup',le);cv.addEventListener('pointercancel',le);cv.addEventListener('lostpointercapture',le);
const K={};addEventListener('keydown',e=>{if(inMenu)return;K[e.code]=1;if(e.code==='KeyE')interact();if(e.code==='Space'){e.preventDefault();if(!e.repeat)jp=true}});addEventListener('keyup',e=>K[e.code]=0);
addEventListener('resize',()=>{cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();ren.setSize(innerWidth,innerHeight)});
// коллизии
function collide(){const r=.3*P.sc;P.x=Math.max(-6+r,Math.min(3-r,P.x));let zl=-4+r,zh=4-r;if(P.x<-3){zl=-2+r;zh=2-r}P.z=Math.max(zl,Math.min(Math.max(zl,zh),P.z));
 allOB().forEach(([cx,cz,hw,hd,tp,ub])=>{if(tp<BIG&&(E.ghost||E.anti))return;if(P.y>=tp-STP()||(ub&&P.y+1.7*P.sc<ub))return;
  const qx=Math.max(cx-hw,Math.min(cx+hw,P.x)),qz=Math.max(cz-hd,Math.min(cz+hd,P.z));let dx=P.x-qx,dz=P.z-qz,d=Math.hypot(dx,dz);
  if(d<r){if(d<1e-4){dx=0;dz=1;d=1}P.x=qx+dx/d*r;P.z=qz+dz/d*r}})}
// цикл
let t0=performance.now();
function loop(t){requestAnimationFrame(loop);const dt=Math.min((t-t0)/1000,.05);t0=t;if(inMenu){menuFrame(t);return}
 P.sc+=(P.tsc-P.sc)*Math.min(1,dt*4);
 const Hc=Math.max(H,Math.max(P.sc,MP.rsc||0)*2.2);Hcur=Hc;walls.forEach(w=>{w.scale.y=Hc;w.position.y=Hc/2});lintel.scale.y=Hc-2.2;lintel.position.y=2.2+(Hc-2.2)/2;
 ceilA.position.y=ceilB.position.y=Hc+.05;pl.position.y=pl2.position.y=Hc-.4;
 const dk=E.dark;hemi.intensity=dk?.03:.75;pl.intensity=dk?0:.9;pl2.intensity=dk?0:.8;scene.background.setHex(dk?0:0x1a1a22);kl.intensity=dk&&kg.visible?1.2:0;crystals.forEach(c=>c.material.emissiveIntensity=dk?1.6:.35);
 if(E.rainbow){const c=new THREE.Color().setHSL((t/9000)%1,.55,.62);walls.forEach(w=>w.material.color.copy(c));lintel.material.color.copy(c);ceilA.material.color.copy(c);ceilB.material.color.copy(c);rbOn=true}else if(rbOn){walls.forEach(w=>w.material.color.setHex(0xd8cfc0));lintel.material.color.setHex(0xd8cfc0);ceilA.material.color.setHex(0xeeeeee);ceilB.material.color.setHex(0xeeeeee);rbOn=false}
 let fx=jx+((K.KeyD?1:0)-(K.KeyA?1:0)),fy=jy+((K.KeyW?1:0)-(K.KeyS?1:0));
 if(E.rev){fx=-fx;fy=-fy}if(P.roll>1.57)fx=-fx;
 const l=Math.hypot(fx,fy);if(l>1){fx/=l;fy/=l}const m=Math.min(1,l);
 if(P.sit&&m>.3){P.sit=false;P.z=2.4}
 if(!P.sit&&!modal&&m>.05){const s=3*P.sc*P.spd*dt,sn=Math.sin(P.yaw),cs=Math.cos(P.yaw),n=Math.min(30,Math.ceil(s*m/(.15*P.sc))),dx=(-sn*fy+cs*fx)*s/n,dz=(-cs*fy-sn*fx)*s/n;
  for(let k=0;k<n;k++){P.x+=dx;P.z+=dz;collide()}}
 if(!P.sit)collide();
 if(jp){jp=false;if(grounded())jump();else airJump()}
 if(jh||K.Space)jump();
 const gg=20*P.sc*E.grav;
 if(E.anti){P.vy+=gg*dt;P.y+=P.vy*dt;if(P.y>=Hc){P.y=Hc;if(P.vy>0)P.vy=0}if(P.y<0){P.y=0;P.vy=0}P.jc=0}
 else{const g0=ground();if(P.y<g0&&P.vy<=0){P.y=g0;P.vy=0}
  if(P.y>g0||P.vy>0){P.vy-=gg*dt;P.y+=P.vy*dt;if(P.y<=g0&&P.vy<=0){P.y=g0;P.vy=0}}
  if(P.y<=g0+.01)P.jc=0;else if(P.jc===0)P.jc=1;
  const mx=Hc-.1*P.sc-(P.sit?1.1:1.6)*P.sc;if(P.y>mx){P.y=mx;if(P.vy>0)P.vy=0}}
 P.roll+=((E.anti?Math.PI:0)-P.roll)*Math.min(1,dt*4);const eh=(P.sit?1.1:1.6)*P.sc*Math.cos(P.roll);
 cam.position.set(P.x,P.y+eh,P.z);cam.rotation.set(P.pitch,P.yaw,P.roll);cam.fov+=(E.fov-cam.fov)*Math.min(1,dt*5);cam.near=.05*P.sc;cam.updateProjectionMatrix();
 selfPose(dt);mpTick(t,dt);look();const b=$('act');b.textContent=cur?LB[cur]:'—';b.classList.toggle('off',!cur||!!modal);
 mirrorPass();ren.render(scene,cam)}

// ===== персонаж, меню и мультиплеер =====
const FPAL=['#f1c9a0','#111111','#d63a3a','#3a64d6','#ffffff','#7a4a24','#2f9e44','#ff9ec4','#00ff00','#ffd700','#ff8c1a','#9b59d6','#00e5ff','#888888','#7a1020','#ffe0c2'];
const DEFAULT_FACE=(()=>{const a=Array(256).fill(0);[[4,5],[5,5],[4,6],[5,6],[10,5],[11,5],[10,6],[11,6],[3,9],[12,9],[4,10],[11,10],[5,11],[10,11],[6,12],[7,12],[8,12],[9,12]].forEach(([x,y])=>a[y*16+x]=1);return a.join('')})();
function drawFace(cv,str){const g=cv.getContext('2d');for(let i=0;i<256;i++){g.fillStyle=FPAL[parseInt(str[i],16)]||FPAL[0];g.fillRect(i%16,(i/16)|0,1,1)}}
const ME={nick:'Игрок',col:0x3a7bd5,face:DEFAULT_FACE};let inMenu=true,selfChar=null,selfSt={};
function saveProf(){try{localStorage.setItem('crystalhouse.profile',JSON.stringify({nick:ME.nick,col:ME.col,face:ME.face}))}catch(e){}}
try{const q=JSON.parse(localStorage.getItem('crystalhouse.profile')||'{}');if(typeof q.nick==='string')ME.nick=q.nick.slice(0,14);if(Number.isInteger(q.col)&&q.col>=0&&q.col<=0xffffff)ME.col=q.col;if(/^[0-9a-f]{256}$/.test(q.face||''))ME.face=q.face}catch(e){}
const COLS=[0x00ff00,0x3a7bd5,0xe24b4b,0x3fb76a,0xf0b429,0x9b59d6,0xff7eb6,0x2ec4c4,0xf5f5f5,0x111111,0xff8c1a,0xffd700,0x00e5ff,0xff00ff,0x7a1020,0x888888];
const HUD=['cross','inv','joy','act','jump','restart','fxb'];
function mkChar(col,face){const g=new THREE.Group(),m=new THREE.MeshStandardMaterial({color:col,roughness:.6}),dk=new THREE.MeshStandardMaterial({color:0x2a2f45});
 const mk=(geo,mat)=>new THREE.Mesh(geo,mat);
 const body=mk(new THREE.BoxGeometry(.5,.6,.28),m);body.position.y=1.1;g.add(body);
 const limb=(w,h,d,mat,x,y)=>{const pv=new THREE.Group();pv.position.set(x,y,0);const l=mk(new THREE.BoxGeometry(w,h,d),mat);l.position.y=-h/2;pv.add(l);g.add(pv);return pv};
 const legL=limb(.2,.8,.22,dk,-.13,.8),legR=limb(.2,.8,.22,dk,.13,.8),armL=limb(.14,.6,.16,m,-.33,1.4),armR=limb(.14,.6,.16,m,.33,1.4);
 const head=new THREE.Group();head.position.y=1.42;g.add(head);
 const fc=document.createElement('canvas');fc.width=fc.height=16;drawFace(fc,face||DEFAULT_FACE);
 const ftex=new THREE.CanvasTexture(fc);ftex.magFilter=THREE.NearestFilter;ftex.minFilter=THREE.NearestFilter;
 const hm=new THREE.MeshStandardMaterial({color:0xf1c9a0}),fm=new THREE.MeshStandardMaterial({map:ftex});
 const hd=mk(new THREE.BoxGeometry(.32,.32,.3),[hm,hm,hm,hm,fm,hm]);hd.position.y=.16;head.add(hd);
 g.userData={mat:m,fc,ftex,legL,legR,armL,armR,head,ph:0};return g}
const angW=d=>((d+Math.PI)%(2*Math.PI)+2*Math.PI)%(2*Math.PI)-Math.PI;
const angLerp=(a,b,k)=>a+angW(b-a)*k;
function poseChar(g,st,x,y,z,vyaw,pitch,sc,sit,dt){const u=g.userData;
 if(!st.init){st.init=1;st.lx=x;st.lz=z;st.by=vyaw}
 const dx=x-st.lx,dz=z-st.lz,v=dt>0?Math.min(Math.hypot(dx,dz)/dt,40*sc):0;st.lx=x;st.lz=z;
 if(v>.2*sc)st.by=angLerp(st.by,Math.atan2(-dx,-dz),Math.min(1,dt*8));
 if(Math.abs(angW(vyaw-st.by))>1.1)st.by=angLerp(st.by,vyaw,Math.min(1,dt*6));
 const hy=Math.max(-1.3,Math.min(1.3,angW(vyaw-st.by))),sn=Math.min(3,v/(3*sc));
 u.ph+=dt*sn*10;const a=Math.sin(u.ph)*Math.min(1,sn*1.2)*.8;
 u.legL.rotation.x=sit?-1.4:a;u.legR.rotation.x=sit?-1.4:-a;u.armL.rotation.x=sit?-.3:-a;u.armR.rotation.x=sit?-.3:a;
 u.head.rotation.y=hy;u.head.rotation.x=-Math.max(-1.2,Math.min(1.2,pitch));
 g.position.set(x,y-(sit?.3*sc:0),z);g.rotation.y=st.by+Math.PI;g.scale.setScalar(sc)}
function mkNick(txt){const c=document.createElement('canvas');c.width=256;c.height=64;const g=c.getContext('2d');g.fillStyle='rgba(0,0,0,.65)';g.fillRect(0,8,256,48);g.fillStyle='#fff';g.font='bold 30px sans-serif';g.textAlign='center';g.fillText(txt,128,43);
 const s=new THREE.Sprite(new THREE.SpriteMaterial({map:new THREE.CanvasTexture(c),depthTest:false}));s.scale.set(.9,.225,1);s.position.y=2.05;s.renderOrder=10;return s}
// сцена предпросмотра в меню
const pScene=new THREE.Scene();pScene.background=new THREE.Color(0x20232e);pScene.add(new THREE.HemisphereLight(0xffffff,0x555566,1));
const dl=new THREE.DirectionalLight(0xffffff,.8);dl.position.set(2,3,4);pScene.add(dl);
const pch=mkChar(ME.col);pScene.add(pch);
const ped=new THREE.Mesh(new THREE.CylinderGeometry(.7,.8,.1,32),new THREE.MeshStandardMaterial({color:0x333847}));ped.position.y=-.05;pScene.add(ped);
const pcam=new THREE.PerspectiveCamera(40,1,.1,30);pcam.position.set(0,1.1,5.2);pcam.lookAt(0,.45,0);
function menuFrame(t){pch.rotation.y=t/1500;pcam.aspect=innerWidth/innerHeight;pcam.updateProjectionMatrix();ren.render(pScene,pcam)}
const mmsg=m=>{$('mmsg').textContent=m};
COLS.forEach((c,i)=>{const b=document.createElement('button');b.className='sw'+(c===ME.col?' on':'');b.style.background='#'+c.toString(16).padStart(6,'0');
 b.onclick=()=>{ME.col=c;pch.userData.mat.color.setHex(c);document.querySelectorAll('.sw').forEach(x=>x.classList.remove('on'));b.classList.add('on');$('ccol').value='#'+c.toString(16).padStart(6,'0');saveProf()};$('sw').appendChild(b)});
$('code').addEventListener('input',e=>{e.target.value=e.target.value.replace(/\D/g,'').slice(0,5)});
$('rnd').onclick=()=>{$('code').value=String(Math.floor(Math.random()*90000)+10000)};
function showMenu(){inMenu=true;$('menu').style.display='flex';HUD.forEach(id=>$(id).style.display='none');$('play').disabled=false;mmsg('')}
function startGame(){MP.app=true;restart();MP.app=false;if(selfChar)scene.remove(selfChar);selfChar=mkChar(ME.col,ME.face);selfChar.visible=false;scene.add(selfChar);selfSt={};inMenu=false;$('menu').style.display='none';HUD.forEach(id=>$(id).style.display='');
 MP.had=false;MP.last=0;toast(MP.room?'Комната '+MP.code+'. Ждём второго игрока...':'Одиночная игра')}

// ===== сеть: PeerJS (WebRTC) =====
// Первый игрок с кодом становится хостом (id = domsalat-КОД), второй подключается к нему.
const ICE={iceServers:[{urls:'stun:stun.l.google.com:19302'},{urls:'stun:stun1.l.google.com:19302'},{urls:'stun:global.stun.twilio.com:3478'}]};
function connectRoom(code){return new Promise((resolve,reject)=>{
 if(typeof Peer==='undefined')return reject(new Error('Не загрузилась библиотека мультиплеера (PeerJS). Проверь интернет.'));
 const id='domsalat-'+code,me={sameTab:true,kind:'viewer',peer:'me',presence:{}},ot={sameTab:false,kind:'viewer',peer:'other',presence:{}};
 let peer=null,conn=null,has=false,done=false,timer=null;
 const room={presence:async patch=>{Object.assign(me.presence,patch);if(conn&&conn.open)conn.send({t:'p',patch})},
  peers:()=>has?[me,ot]:[me],
  leave:async()=>{try{conn&&conn.close()}catch(e){}try{peer&&peer.destroy()}catch(e){}has=false;conn=null}};
 const fail=m=>{if(done)return;done=true;clearTimeout(timer);try{peer&&peer.destroy()}catch(e){}reject(new Error(m))};
 const ok=()=>{if(done)return;done=true;clearTimeout(timer);resolve(room)};
 const attach=c=>{conn=c;
  c.on('data',d=>{if(d&&d.t==='p'&&d.patch&&typeof d.patch==='object'){Object.assign(ot.presence,d.patch);has=true}});
  c.on('close',()=>{if(conn===c){has=false;ot.presence={};conn=null}});c.on('error',()=>{});
  const start=()=>{try{c.send({t:'p',patch:me.presence})}catch(e){}};if(c.open)start();else c.on('open',start)};
 timer=setTimeout(()=>fail('Нет ответа от сервера. Проверь интернет и попробуй ещё раз.'),12000);
 const p1=new Peer(id,{config:ICE});peer=p1;
 p1.on('open',()=>{if(peer!==p1||done)return;
  p1.on('connection',c=>{
   if(conn&&conn.open){c.on('open',()=>{c.send({t:'full'});setTimeout(()=>{try{c.close()}catch(e){}},500)});return}
   attach(c);c.on('open',()=>c.send({t:'hi'}))});
  ok()});
 p1.on('error',e=>{if(peer!==p1||done)return;
  if(e.type==='unavailable-id')startGuest();else fail('Не удалось подключиться к серверу PeerJS. Попробуй позже.')});
 function startGuest(){try{p1.destroy()}catch(e){}
  const p2=new Peer(undefined,{config:ICE});peer=p2;
  p2.on('error',e=>{if(peer===p2&&!done)fail(e.type==='peer-unavailable'?'Комната не найдена. Попробуй ещё раз.':'Не удалось подключиться к комнате.')});
  p2.on('open',()=>{if(peer!==p2||done)return;const c=p2.connect(id,{reliable:true});attach(c);
   c.on('data',d=>{if(d&&d.t==='hi')ok();else if(d&&d.t==='full')fail('Комната заполнена (максимум 2 игрока).')})})}
})}
async function joinRoom(code){mmsg('Подключение...');let rm=null;
 try{rm=await connectRoom(code)}catch(e){mmsg((e&&e.message)||'Не удалось войти в комнату. Попробуй ещё раз.');return false}
 MP.t=Date.now();try{await rm.presence({nick:ME.nick,col:ME.col,face:ME.face,t:MP.t})}catch(e){}
 await new Promise(r=>setTimeout(r,1200));
 const vs=rm.peers().filter(p=>p.kind==='viewer').sort((a,b)=>(a.presence.t||0)-(b.presence.t||0)||(a.peer<b.peer?-1:1));
 if(vs.findIndex(p=>p.sameTab)>=2){try{await rm.leave()}catch(e){}mmsg('Комната заполнена (максимум 2 игрока).');return false}
 MP.room=rm;MP.code=code;return true}
$('play').onclick=async()=>{ME.nick=($('nick').value.trim()||'Игрок').slice(0,14);saveProf();const code=$('code').value.trim();
 if(code&&!/^\d{5}$/.test(code)){mmsg('Код должен состоять из 5 цифр');return}
 $('play').disabled=true;if(code){const ok=await joinRoom(code);if(!ok){$('play').disabled=false;return}}
 startGame()};
function removeRemote(){if(MP.rg){scene.remove(MP.rg);MP.rg=null;MP.key=''}MP.rsc=0;MP.rst={}}
async function goToMenu(){if(MP.room){const r=MP.room;MP.room=null;try{await r.leave()}catch(e){}}
 removeRemote();MP.app=true;restart();MP.app=false;showMenu()}
const r3=v=>Math.round(v*1000)/1000;
function chPush(){CH.v=(CH.v||0)+1;const enc=a=>a.map(p=>p||'--').join('');MP.room.presence({ch:{v:CH.v,b:enc(CH.b),c:CH.c.join('')}}).catch(()=>{})}
const okP=s=>/^[wb][KQRBNP]$/.test(s);
function selfPose(dt){if(selfChar&&!inMenu)poseChar(selfChar,selfSt,P.x,P.y,P.z,P.yaw,P.pitch,P.sc,P.sit,dt)}
function mpTick(t,dt){const rm=MP.room;if(!rm){removeRemote();return}
 if(t-MP.last>66){MP.last=t;rm.presence({x:r3(P.x),y:r3(P.y),z:r3(P.z),yaw:r3(P.yaw),pt:r3(P.pitch),sc:r3(P.sc),sit:P.sit?1:0}).catch(()=>{})}
 const o=rm.peers().find(p=>!p.sameTab&&p.kind==='viewer');
 if(!o){removeRemote();if(MP.had){MP.had=false;toast('Второй игрок вышел')}return}
 const pr=o.presence,face=/^[0-9a-f]{256}$/.test(pr.face||'')?pr.face:DEFAULT_FACE,key=(pr.nick||'')+'|'+pr.col+'|'+face;
 if(!MP.rg||MP.key!==key){removeRemote();const g=mkChar(+pr.col||0x888888,face);g.add(mkNick(String(pr.nick||'Игрок').slice(0,14)));scene.add(g);MP.rg=g;MP.key=key;MP.rst={};MP.rp={x:+pr.x||0,y:+pr.y||0,z:+pr.z||0,yaw:+pr.yaw||0}}
 if(!MP.had){MP.had=true;toast(String(pr.nick||'Игрок').slice(0,14)+' в комнате!')}
 const rp=MP.rp,k=Math.min(1,dt*12),sc=+pr.sc||1;MP.rsc=sc;
 rp.x+=((+pr.x||0)-rp.x)*k;rp.y+=((+pr.y||0)-rp.y)*k;rp.z+=((+pr.z||0)-rp.z)*k;rp.yaw=angLerp(rp.yaw,+pr.yaw||0,k);
 poseChar(MP.rg,MP.rst,rp.x,rp.y,rp.z,rp.yaw,+pr.pt||0,sc,!!pr.sit,dt);
 const c=pr.ch;if(c&&typeof c.b==='string'&&c.b.length===128&&c.v>(CH.v||0)){
  const b=c.b.match(/../g).map(x=>x==='--'?'':x),cc=typeof c.c==='string'&&c.c?c.c.match(/../g):[];
  if(b.every(x=>!x||okP(x))&&cc.every(okP)){CH.v=c.v;CH.b=b;CH.c=cc;CH.sel=null;MP.app=true;chSync();MP.app=false;if(modal==='chess')renderChess()}}}
// зеркало на восточной стене напротив двери
const MX=2.905,rsz=()=>[Math.max(256,innerWidth>>1),Math.max(256,innerHeight>>1)];
const rt=new THREE.WebGLRenderTarget(...rsz()),rcam=new THREE.PerspectiveCamera(70,1,.05,60),MV={d:new THREE.Vector3(),u:new THREE.Vector3(),res:new THREE.Vector2(1,1)};
const mirMesh=new THREE.Mesh(new THREE.PlaneGeometry(2,2.2),new THREE.ShaderMaterial({uniforms:{t:{value:rt.texture},res:{value:MV.res}},
 vertexShader:'void main(){gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0);}',
 fragmentShader:'uniform sampler2D t;uniform vec2 res;void main(){vec2 uv=gl_FragCoord.xy/res;uv.x=1.0-uv.x;gl_FragColor=texture2D(t,uv);}'}));
mirMesh.position.set(MX,1.5,0);mirMesh.rotation.y=-Math.PI/2;scene.add(mirMesh);
const mirFrame=box(.04,2.4,2.2,0x6b4a2b,2.93,1.5,0);
addEventListener('resize',()=>rt.setSize(...rsz()));
function mirrorPass(){if(inMenu||!selfChar)return;
 const cp=cam.position,tx=MX-cp.x,ty=1.5-cp.y,tz=-cp.z;cam.getWorldDirection(MV.d);
 if(cp.x>=MX-.05||MV.d.x*tx+MV.d.y*ty+MV.d.z*tz<=0)return;
 ren.getDrawingBufferSize(MV.res);
 MV.u.set(0,1,0).applyQuaternion(cam.quaternion);
 rcam.position.set(2*MX-cp.x,cp.y,cp.z);rcam.up.set(-MV.u.x,MV.u.y,MV.u.z);
 rcam.lookAt(rcam.position.x-MV.d.x,rcam.position.y+MV.d.y,rcam.position.z+MV.d.z);
 rcam.fov=cam.fov;rcam.aspect=cam.aspect;rcam.near=cam.near;rcam.far=cam.far;rcam.updateProjectionMatrix();
 walls[2].visible=mirMesh.visible=mirFrame.visible=false;selfChar.visible=true;
 ren.setRenderTarget(rt);ren.render(scene,rcam);ren.setRenderTarget(null);
 walls[2].visible=mirMesh.visible=mirFrame.visible=true;selfChar.visible=false}
// редактор лица
let pen=1,painting=false;const fcv=$('fcv');
function drawEd(){const g=fcv.getContext('2d');for(let i=0;i<256;i++){g.fillStyle=FPAL[parseInt(ME.face[i],16)]||FPAL[0];g.fillRect((i%16)*12,((i/16)|0)*12,12,12)}}
function facePrev(){drawFace(pch.userData.fc,ME.face);pch.userData.ftex.needsUpdate=true;drawEd();saveProf()}
FPAL.forEach((c,i)=>{const b=document.createElement('button');b.className='fp'+(i===1?' on':'');b.style.background=c;b.onclick=()=>{pen=i;document.querySelectorAll('.fp').forEach(x=>x.classList.remove('on'));b.classList.add('on')};$('fpal').appendChild(b)});
function paint(e){const r=fcv.getBoundingClientRect(),x=Math.floor((e.clientX-r.left)/r.width*16),y=Math.floor((e.clientY-r.top)/r.height*16);
 if(x<0||y<0||x>15||y>15)return;const a=ME.face.split('');if(a[y*16+x]===pen.toString(16))return;a[y*16+x]=pen.toString(16);ME.face=a.join('');facePrev()}
fcv.addEventListener('pointerdown',e=>{painting=true;try{fcv.setPointerCapture(e.pointerId)}catch(_){}paint(e)});
fcv.addEventListener('pointermove',e=>{if(painting)paint(e)});
['pointerup','pointercancel','lostpointercapture'].forEach(n=>fcv.addEventListener(n,()=>painting=false));
$('frs').onclick=()=>{ME.face=DEFAULT_FACE;facePrev()};
$('ffl').onclick=()=>{ME.face=pen.toString(16).repeat(256);facePrev()};
$('fbtn').onclick=()=>{const f=$('fed');f.style.display=f.style.display==='none'?'block':'none';drawEd()};
$('nick').value=ME.nick;$('nick').addEventListener('input',()=>{ME.nick=$('nick').value.slice(0,14);saveProf()});
$('ccol').value='#'+ME.col.toString(16).padStart(6,'0');
$('ccol').addEventListener('input',e=>{ME.col=parseInt(e.target.value.slice(1),16);pch.userData.mat.color.setHex(ME.col);document.querySelectorAll('.sw').forEach(x=>x.classList.remove('on'));saveProf()});
facePrev();
showMenu();
renderInv();requestAnimationFrame(loop);
</script></body></html>
