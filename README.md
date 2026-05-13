<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#070d1a">
<meta http-equiv="Content-Security-Policy" content="default-src * 'unsafe-inline' 'unsafe-eval' data: blob:;">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Cuban Boxing">
<title>Cuban Boxing App</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800;900&family=Barlow:wght@400;600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{background:#070d1a;color:#fff;font-family:'Barlow Condensed',Impact,sans-serif;min-height:100vh;overflow-x:hidden}
#root{max-width:480px;margin:0 auto}
input,select,textarea{font-family:'Barlow',sans-serif;font-size:14px}
button{cursor:pointer;font-family:'Barlow Condensed',sans-serif}
button:active{opacity:.75;transform:scale(.97)}
.page{display:none;padding:14px 14px 90px}
.page.on{display:block;animation:fi .25s}
@keyframes fi{from{opacity:0;transform:translateY(6px)}to{opacity:1}}
#hdr{background:linear-gradient(135deg,#0a1628,#0f1e35);border-bottom:2px solid #D4A017;padding:11px 16px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:50}
#nav{position:fixed;bottom:0;left:0;right:0;background:#0a1628;border-top:2px solid #D4A017;display:flex;z-index:50;max-width:480px;margin:0 auto}
.nb{flex:1;background:none;border:none;color:#4a6a8a;padding:10px 2px 6px;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:8px;font-weight:700;letter-spacing:.5px}
.nb.on{color:#D4A017}.nb .ic{font-size:18px;line-height:1}.nb .bar{width:20px;height:2px;background:#D4A017;border-radius:1px;margin-top:2px}
.card{background:#0f1e35;border-radius:12px;padding:14px;margin-bottom:10px;border:1px solid #1e3050}
.btn{width:100%;border:none;border-radius:10px;padding:13px;font-weight:800;font-size:15px;letter-spacing:1px;cursor:pointer;font-family:'Barlow Condensed',sans-serif}
.bg{background:#D4A017;color:#070d1a}.bd{background:#1e3050;color:#D4A017}.bgr{background:#1a6b3c;color:#fff}.br{background:#8b1a1a;color:#fff}.bp{background:#5b2c8d;color:#fff}
.inp{width:100%;background:#0f1e35;border:1px solid #1e3050;border-radius:8px;padding:10px 12px;color:#fff;font-size:14px;outline:none}
.inp:focus{border-color:#D4A017}
.lbl{font-size:11px;color:#7a9ab5;display:block;margin-bottom:4px;font-family:Barlow;letter-spacing:.5px}
.sh{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.sh .si{font-size:14px}.sh .st{font-size:12px;color:#D4A017;font-weight:800;letter-spacing:2px}.sh .sl{flex:1;height:1px;background:#1e3050}
.mbg{position:fixed;inset:0;background:rgba(0,0,0,.9);z-index:100;display:flex;align-items:flex-end}
.mbox{background:#0a1628;border-radius:20px 20px 0 0;padding:20px 16px;width:100%;max-height:92vh;overflow-y:auto;border:1px solid #1e3050}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}
.prog{background:#1e3050;border-radius:4px;height:6px;overflow:hidden}
.progf{height:100%;background:#D4A017;border-radius:4px}
.pin-box{display:flex;justify-content:center;gap:10px;margin:16px 0}
.pin-d{width:16px;height:16px;border-radius:50%;background:#1e3050;border:2px solid #D4A017}
.pin-d.on{background:#D4A017}
.pin-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;max-width:280px;margin:0 auto}
.pin-btn{background:#0f1e35;border:1px solid #1e3050;border-radius:12px;padding:16px;font-size:22px;font-weight:800;color:#fff;cursor:pointer}
.pin-btn:active{background:#D4A017;color:#070d1a}
.nota{width:100%;background:#0a1628;border:1px solid #1e3050;border-radius:8px;padding:10px;color:#fff;resize:none;font-family:Barlow,sans-serif;font-size:13px;margin-top:6px}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-thumb{background:#D4A017;border-radius:2px}
</style>
</head>
<body>
<div id="root">
<div id="app"></div>
<div id="shell" style="display:none">
  <div id="hdr">
    <div style="display:flex;align-items:center;gap:10px">
      <div id="hdr-logo" style="width:40px;height:40px;flex-shrink:0"></div>
      <div><div style="font-weight:900;font-size:15px;letter-spacing:1.5px;line-height:1.1">CUBAN BOXING APP</div>
      <div style="font-size:9px;color:#D4A017;letter-spacing:1px;font-family:Barlow;font-weight:600">OSVIMER COACH</div></div>
    </div>
    <div style="display:flex;align-items:center;gap:6px">
      <div style="text-align:right">
        <div id="hdr-dt" style="font-size:10px;color:#7a9ab5;font-family:Barlow"></div>
        <div id="hdr-usr" style="font-size:9px;color:#D4A017;font-family:Barlow"></div>
      </div>
      <button onclick="tLang()" id="lang-btn" style="background:linear-gradient(135deg,#D4A017,#f0c040);border:none;color:#070d1a;border-radius:8px;padding:7px 9px;font-weight:900;font-size:12px;letter-spacing:1px">EN</button>
    </div>
  </div>
  <div id="pages">
    <div id="pg-home" class="page on"></div>
    <div id="pg-athletes" class="page"></div>
    <div id="pg-training" class="page"></div>
    <div id="pg-fights" class="page"></div>
    <div id="pg-tactics" class="page"></div>
    <div id="pg-academy" class="page"></div>
  </div>
  <nav id="nav"></nav>
</div>
<div id="modal-wrap"></div>
</div>
<script>
window.onerror=function(m,s,l){document.body.innerHTML='<div style="background:#070d1a;color:#fff;padding:20px;font-family:sans-serif"><div style="color:#D4A017;font-size:20px;font-weight:bold;margin-bottom:12px">ERROR</div><div style="color:#ff6b6b;font-size:13px">'+m+'</div><div style="color:#7a9ab5;font-size:11px;margin-top:8px">Line: '+l+'</div><div style="color:#4a6a8a;font-size:10px;margin-top:12px">Screenshot and send to Coach</div></div>';return true;};
var PHYS_ES={
  "1-1":[["Shadow c/ mancuernas","3x3min/60seg","2kg H / 0.5kg M"],["Plancha frontal","3x20seg/60seg","Cuerpo recto"],["Cuclillas c/ mancuernas","3x12rep/45seg","Rodillas no pasan punta"],["Abdominal basico","3x15rep/45seg","Espalda baja al suelo"],["Plancha lateral","3x15seg/60seg","Cada lado"],["Respiracion diafragmatica","2x10rep/30seg","Inhala nariz exhala boca"]],
  "1-2":[["Shadow c/ mancuernas","4x3min/60seg","2kg H / 0.5kg M"],["Plancha frontal","4x30seg/60seg","Cuerpo recto"],["Cuclillas c/ mancuernas","4x15rep/45seg","Profundidad completa"],["Abdominal basico","4x18rep/45seg","Controlado"],["Plancha lateral","4x25seg/60seg","Cada lado"],["Puente de gluteos","3x15rep/45seg","Contraccion arriba"],["Respiracion diafragmatica","2x10rep/30seg","Inhala nariz exhala boca"]],
  "1-3":[["Shadow c/ mancuernas","4x3min/60seg","Sistema completo activo"],["Plancha frontal","5x35seg/60seg","Cuerpo recto"],["Cuclillas c/ mancuernas","4x18rep/45seg","Profundidad completa"],["Abdominal basico","5x20rep/45seg","Controlado"],["Plancha lateral","4x30seg/60seg","Cada lado"],["Puente de gluteos","4x18rep/45seg","Explosivo"],["Estocada c/ mancuernas","3x12rep/45seg","Cada pierna"],["Respiracion diafragmatica","2x10rep/30seg","Inhala nariz exhala boca"]],
  "1-4":[["Shadow c/ mancuernas","5x3min/60seg","Sistema sin instruccion"],["Plancha frontal","5x40seg/60seg","Cuerpo recto"],["Cuclillas c/ mancuernas","5x20rep/45seg","Profundidad completa"],["Abdominal con rotacion","5x22rep/45seg","Rotacion completa"],["Plancha lateral","5x35seg/60seg","Cada lado"],["Puente explosivo","4x20rep/45seg","Maxima contraccion"],["Estocada con salto","3x10rep/60seg","Cada pierna explosivo"],["Respiracion diafragmatica","2x10rep/30seg","Inhala nariz exhala boca"]],
  "2-1":[["Shadow c/ mancuernas","5x3min/60seg","Bajo presion"],["Plancha dinamica","5x45seg/60seg","Con movimiento de brazos"],["Sentadilla con salto","4x15rep/60seg","Aterrizaje suave"],["Abdominal con rotacion","5x20rep/45seg","Rotacion completa"],["Plancha lateral dinamica","4x35seg/60seg","Cada lado"],["Puente explosivo","4x20rep/45seg","Maxima contraccion"],["Burpee boxeador","3x10rep/60seg","Sin salto al inicio"]],
  "2-2":[["Shadow c/ mancuernas","5x3min/60seg","Sistema completo"],["Plancha dinamica","5x50seg/60seg","Movimiento de brazos"],["Sentadilla con salto","5x18rep/60seg","Explosivo"],["Abdominal con rotacion","5x25rep/45seg","Rotacion completa"],["Plancha lateral dinamica","5x40seg/60seg","Cada lado"],["Puente explosivo","5x22rep/45seg","Maxima contraccion"],["Burpee boxeador","4x12rep/60seg","Ritmo constante"]],
  "2-3":[["Shadow c/ mancuernas","5x3min/60seg","Maxima intensidad"],["Plancha dinamica","6x50seg/45seg","Movimiento de brazos"],["Sentadilla con salto","5x20rep/60seg","Maxima explosion"],["Abdominal avanzado","6x25rep/45seg","Rotacion+extension"],["Plancha lateral","5x45seg/60seg","Cada lado"],["Puente explosivo","5x25rep/45seg","Maxima contraccion"],["Burpee boxeador","5x12rep/60seg","Ritmo constante"]],
  "3-1":[["Shadow c/ mancuernas","5x3min/45seg","Sistema sin instruccion"],["Plancha dinamica avanzada","6x50seg/45seg","Toque de hombros"],["Sentadilla salto+giro","5x18rep/60seg","180 grados en el aire"],["Abdominal bicicleta","5x30rep/45seg","Codo-rodilla"],["Plancha lateral con elevacion","5x40seg/60seg","Cada lado"],["Puente monopodal","4x15rep/45seg","Cada pierna"],["Burpee boxeador","5x15rep/60seg","Ritmo constante"]],
  "3-2":[["Shadow c/ mancuernas","5x3min/45seg","Sistema automatico"],["Plancha dinamica avanzada","6x55seg/45seg","Toque de hombros"],["Sentadilla salto+giro","5x20rep/60seg","180 grados en el aire"],["Abdominal bicicleta","6x30rep/45seg","Codo-rodilla"],["Plancha lateral con elevacion","5x45seg/60seg","Cada lado"],["Puente monopodal","5x18rep/45seg","Cada pierna"],["Burpee boxeador","5x18rep/60seg","Maxima intensidad"]],
  "4-1":[["Shadow c/ mancuernas","5x3min/60seg","Plan de pelea activo"],["Sentadilla con salto","3x15rep/60seg","Explosivo"],["Plancha frontal","3x40seg/60seg","Estatico"],["Abdominal con rotacion","3x20rep/45seg","Controlado"]],
  "4-2":[["Shadow c/ mancuernas","4x3min/60seg","70 pct plan fijo"],["Sentadilla suave","3x12rep/60seg","Sin salto"],["Plancha frontal","3x35seg/60seg","Estatico"],["Estiramiento profundo","10min total","Recuperacion"]],
  "4-3":[["Shadow c/ mancuernas","3x3min/90seg","Suave plan en mente"],["Movilidad articular","10min","Completa"],["Estiramiento profundo","15min","Recuperacion total"]],
  "4-4":[["Activacion dinamica","10min","Suave sin cansancio"],["Shadow suave","5min","Plan de pelea"],["Estiramiento","5min","Listo para pelear"]],
};
var PHYS_EN={
  "1-1":[["Shadow w/ dumbbells","3x3min/60sec","2kg M / 0.5kg F"],["Front plank","3x20sec/60sec","Straight body"],["Squats w/ dumbbells","3x12reps/45sec","Knees behind toes"],["Basic abs","3x15reps/45sec","Lower back flat"],["Side plank","3x15sec/60sec","Each side"],["Diaphragmatic breathing","2x10reps/30sec","Inhale nose exhale mouth"]],
  "1-2":[["Shadow w/ dumbbells","4x3min/60sec","2kg M / 0.5kg F"],["Front plank","4x30sec/60sec","Straight body"],["Squats w/ dumbbells","4x15reps/45sec","Full depth"],["Basic abs","4x18reps/45sec","Controlled"],["Side plank","4x25sec/60sec","Each side"],["Glute bridge","3x15reps/45sec","Contract at top"],["Diaphragmatic breathing","2x10reps/30sec","Inhale nose exhale mouth"]],
  "1-3":[["Shadow w/ dumbbells","4x3min/60sec","Full system active"],["Front plank","5x35sec/60sec","Straight body"],["Squats w/ dumbbells","4x18reps/45sec","Full depth"],["Basic abs","5x20reps/45sec","Controlled"],["Side plank","4x30sec/60sec","Each side"],["Glute bridge","4x18reps/45sec","Explosive"],["Lunge w/ dumbbells","3x12reps/45sec","Each leg"],["Diaphragmatic breathing","2x10reps/30sec","Inhale nose exhale mouth"]],
  "1-4":[["Shadow w/ dumbbells","5x3min/60sec","Full system no instruction"],["Front plank","5x40sec/60sec","Straight body"],["Squats w/ dumbbells","5x20reps/45sec","Full depth"],["Abs with rotation","5x22reps/45sec","Full rotation"],["Side plank","5x35sec/60sec","Each side"],["Explosive bridge","4x20reps/45sec","Max contraction"],["Jump lunge","3x10reps/60sec","Each leg explosive"],["Diaphragmatic breathing","2x10reps/30sec","Inhale nose exhale mouth"]],
  "2-1":[["Shadow w/ dumbbells","5x3min/60sec","Under pressure"],["Dynamic plank","5x45sec/60sec","With arm movement"],["Jump squat","4x15reps/60sec","Soft landing"],["Rotation abs","5x20reps/45sec","Full rotation"],["Dynamic side plank","4x35sec/60sec","Each side"],["Explosive bridge","4x20reps/45sec","Max contraction"],["Boxer burpee","3x10reps/60sec","No jump at start"]],
  "2-2":[["Shadow w/ dumbbells","5x3min/60sec","Full system"],["Dynamic plank","5x50sec/60sec","With arm movement"],["Jump squat","5x18reps/60sec","Explosive"],["Rotation abs","5x25reps/45sec","Full rotation"],["Dynamic side plank","5x40sec/60sec","Each side"],["Explosive bridge","5x22reps/45sec","Max contraction"],["Boxer burpee","4x12reps/60sec","Steady pace"]],
  "2-3":[["Shadow w/ dumbbells","5x3min/60sec","Max intensity"],["Dynamic plank","6x50sec/45sec","With arm movement"],["Jump squat","5x20reps/60sec","Max power"],["Advanced abs","6x25reps/45sec","Rotation+extension"],["Side plank","5x45sec/60sec","Each side"],["Explosive bridge","5x25reps/45sec","Max contraction"],["Boxer burpee","5x12reps/60sec","Steady pace"]],
  "3-1":[["Shadow w/ dumbbells","5x3min/45sec","No instruction"],["Advanced dynamic plank","6x50sec/45sec","Shoulder taps"],["Squat jump+twist","5x18reps/60sec","180 degrees in air"],["Bicycle abs","5x30reps/45sec","Elbow-knee"],["Side plank w/ raise","5x40sec/60sec","Each side"],["Single leg bridge","4x15reps/45sec","Each leg"],["Boxer burpee","5x15reps/60sec","Steady pace"]],
  "3-2":[["Shadow w/ dumbbells","5x3min/45sec","Automatic system"],["Advanced dynamic plank","6x55sec/45sec","Shoulder taps"],["Squat jump+twist","5x20reps/60sec","180 degrees in air"],["Bicycle abs","6x30reps/45sec","Elbow-knee"],["Side plank w/ raise","5x45sec/60sec","Each side"],["Single leg bridge","5x18reps/45sec","Each leg"],["Boxer burpee","5x18reps/60sec","Max intensity"]],
  "4-1":[["Shadow w/ dumbbells","5x3min/60sec","Fight plan active"],["Jump squat","3x15reps/60sec","Explosive"],["Front plank","3x40sec/60sec","Static"],["Rotation abs","3x20reps/45sec","Controlled"]],
  "4-2":[["Shadow w/ dumbbells","4x3min/60sec","70pct fixed plan"],["Easy squat","3x12reps/60sec","No jump"],["Front plank","3x35sec/60sec","Static"],["Deep stretching","10min total","Recovery"]],
  "4-3":[["Shadow w/ dumbbells","3x3min/90sec","Easy plan in mind"],["Joint mobility","10min","Full body"],["Deep stretching","15min","Full recovery"]],
  "4-4":[["Dynamic activation","10min","Easy no fatigue"],["Easy shadow","5min","Fight plan"],["Stretching","5min","Ready to fight"]],
};
function getPhys(ph,wk){var p=parseInt(ph),w=parseInt(wk),k;
  if(p===1)k=w<=3?"1-1":w<=6?"1-2":w<=9?"1-3":"1-4";
  else if(p===2)k=w<=3?"2-1":w<=7?"2-2":"2-3";
  else if(p===3)k=w<=4?"3-1":"3-2";
  else if(p===4)k="4-"+Math.min(w,4);
  else k="1-1";
  var d=ST.lang==="es"?PHYS_ES:PHYS_EN;return d[k]||d["1-1"];
}
// ═══ STATE ═══════════════════════════════════════════════════════════════
var ST={lang:"es",tab:"home",athletes:[],fights:[],user:null,isCoach:false,
  openPhase:null,openWeek:null,openDay:null,openStyle:null,
  trainPick:null,trainDay:null};
var unlocked=[];
var PC={1:"#1a4a7a",2:"#1a6b3c",3:"#5b2c8d",4:"#8b1a1a",5:"#4a4a1a"};
var AVC=["#1a4a7a","#1a6b3c","#5b2c8d","#8b1a1a","#4a3a1a"];

// ═══ DEFAULT DATA ═════════════════════════════════════════════════════════
var DA=[
  {id:"a1",name:"Gabriel Rodriguez",dob:"2009-04-04",weight:132,category:"Youth (15-16)",group:"Mayores 16",phase:2,week:1,status:"Activo",notes:"Cortar a 132 lb",wins:1,losses:1,draws:0,pin:"0404"},
  {id:"a2",name:"Marisol Mendoza",dob:"",weight:132,category:"Elite Amateur",group:"Mayores 16",phase:2,week:1,status:"Activo",notes:"Trabajar el jab constante",wins:0,losses:0,draws:0,pin:"0202"},
  {id:"a3",name:"Naomy Lozano",dob:"",weight:114,category:"Elite Amateur",group:"Mayores 16",phase:1,week:1,status:"Activo",notes:"",wins:0,losses:0,draws:0,pin:"0303"},
  {id:"a4",name:"Israel Jackson",dob:"",weight:132,category:"Youth (15-16)",group:"Mayores 16",phase:1,week:1,status:"Activo",notes:"",wins:0,losses:0,draws:0,pin:"0404"},
  {id:"a5",name:"Izze",dob:"2013-05-06",weight:95,category:"Intermediate (13-14)",group:"Grupo C (13-14)",phase:1,week:7,status:"Activo",notes:"CAMPEONA 1 Mayo 2026",wins:1,losses:0,draws:0,pin:"0506"},
  {id:"a6",name:"Fernando",dob:"",weight:300,category:"Elite Amateur",group:"Mayores 18",phase:1,week:1,status:"Activo",notes:"Dolor lumbar sin saco cuclillas sin peso",wins:0,losses:0,draws:0,pin:"0606"}
];
var DF=[
  {id:"f1",athleteId:"a1",opponent:"Por confirmar",date:"2026-07-25",result:"Proxima",wc:"132 lbs",event:"Mike Tyson Invitational 2",notes:""},
  {id:"f2",athleteId:"a2",opponent:"Por confirmar",date:"2026-07-25",result:"Proxima",wc:"132 lbs",event:"Mike Tyson Invitational 2",notes:""},
  {id:"f3",athleteId:"a3",opponent:"Por confirmar",date:"2026-07-25",result:"Proxima",wc:"114 lbs",event:"Mike Tyson Invitational 2",notes:""},
  {id:"f4",athleteId:"a4",opponent:"Por confirmar",date:"2026-07-25",result:"Proxima",wc:"132 lbs",event:"Mike Tyson Invitational 2",notes:""},
  {id:"f5",athleteId:"a1",opponent:"Rival desconocido",date:"2026-05-01",result:"Derrota",wc:"145 lbs",event:"Nemea Fight Night",notes:"Decision injusta"},
  {id:"f6",athleteId:"a5",opponent:"Rival Intermediate",date:"2026-05-01",result:"Victoria",wc:"Intermediate",event:"Nemea Fight Night",notes:"Primera victoria CAMPEONA"}
];

// ═══ TRANSLATIONS ══════════════════════════════════════════════════════════
var T={
es:{pf:["","Preparacion General","Preparacion Especifica","Automatismo","Pre-Competencia","Mantenimiento"],
  pn:function(p){return "Fase "+p;},wn:function(w){return "Sem "+w;},yrs:"anos",
  sts:["Activo","Lesionado","Recuperacion","Fuera de temporada"],
  sc:{"Activo":"#1a8f4c","Lesionado":"#c0392b","Recuperacion":"#D4A017","Fuera de temporada":"#4a6a8a"},
  cats:["Youth (15-16)","Junior (17-18)","Elite Amateur","Intermediate (13-14)","Bantam (11-12)"],
  grps:["Grupo B (11-12)","Grupo C (13-14)","Mayores 16","Mayores 18"],
  days:["LUN","MAR","MIE","JUE","VIE","SAB","DOM"],
  nav:["INICIO","ATLETAS","ENTRENO","PELEAS","TACTICAS","ACADEMIA"],
  wins:"Victorias",losses:"Derrotas",draws:"Empates",vs:"vs",
  fisico:"FISICO DEL DIA",fwts:"Mancuernas: 2kg H / 0.5kg M / 1kg Sub-16",
  rival:"Rival:",intensity:"Intensidad:",week:"Semana",of:"de",done:"completado",
  today:"HOY",tomorrow:"MANANA",noActive:"Sin atletas activos.",
  addFight:"+ Registrar Pelea",noFights:"Sin peleas.",upLbl:"Proxima",
  cMode:"MODO COACH",aMode:"MODO ATLETA",enterPin:"Ingresa tu PIN:",
  selAth:"Selecciona tu nombre:",cPin:"PIN del Coach:",wrongPin:"PIN incorrecto",
  saveBtn:"GUARDAR",logoutBtn:"CERRAR SESION",
  planA:"PLAN A",planB:"PLAN B",pts3:"LOS 3 PUNTOS",rxr:"ASALTO X ASALTO",
  danger:"PELIGRO",tell:"SENAL",advance:"AVANZAR",
  myNotes:"Mis notas del dia",myQ:"Pregunta al Coach",sendQ:"ENVIAR POR WHATSAPP",
  saveNote:"GUARDAR NOTA",noNotes:"Sin notas todavia.",
  codeTitle:"CODIGO DE ACCESO",enterCode:"Ingresa el codigo:",apply:"APLICAR",
  wrongCode:"Codigo incorrecto. Contacta al Coach.",unlocked:"Desbloqueado:",
  acaTitle:"ACADEMIA DE COACHES",acaSub:"Certificacion Metodologia Sagarra",
  soon:"PROXIMO",priceSingle:"por modulo",priceAll:"completo",
  phase:"Fase",phases:"SISTEMA DE FASES",styles:"7 ESTILOS DE COMBATE",
  wLabel:"S",editBtn:"EDITAR",replySend:"ENVIAR RESPUESTA",replyPH:"Responder..."
},
en:{pf:["","General Prep","Specific Prep","Automatism","Pre-Competition","Maintenance"],
  pn:function(p){return "Phase "+p;},wn:function(w){return "Wk "+w;},yrs:"yrs",
  sts:["Active","Injured","Recovery","Off Season"],
  sc:{"Active":"#1a8f4c","Activo":"#1a8f4c","Injured":"#c0392b","Lesionado":"#c0392b",
      "Recovery":"#D4A017","Recuperacion":"#D4A017","Off Season":"#4a6a8a","Fuera de temporada":"#4a6a8a"},
  cats:["Youth (15-16)","Junior (17-18)","Elite Amateur","Intermediate (13-14)","Bantam (11-12)"],
  grps:["Group B (11-12)","Group C (13-14)","Over 16","Over 18"],
  days:["MON","TUE","WED","THU","FRI","SAT","SUN"],
  nav:["HOME","ATHLETES","TRAINING","FIGHTS","TACTICS","ACADEMY"],
  wins:"Wins",losses:"Losses",draws:"Draws",vs:"vs",
  fisico:"TODAY'S PHYSICAL",fwts:"Dumbbells: 2kg Men / 0.5kg Women / 1kg U16",
  rival:"Opponent:",intensity:"Intensity:",week:"Week",of:"of",done:"completed",
  today:"TODAY",tomorrow:"TOMORROW",noActive:"No active athletes.",
  addFight:"+ Log Fight",noFights:"No fights.",upLbl:"Upcoming",
  cMode:"COACH MODE",aMode:"ATHLETE MODE",enterPin:"Enter your PIN:",
  selAth:"Select your name:",cPin:"Coach PIN:",wrongPin:"Wrong PIN",
  saveBtn:"SAVE",logoutBtn:"LOG OUT",
  planA:"PLAN A",planB:"PLAN B",pts3:"THE 3 POINTS",rxr:"ROUND BY ROUND",
  danger:"DANGER",tell:"TELL",advance:"ADVANCE",
  myNotes:"Today's notes",myQ:"Ask the Coach",sendQ:"SEND VIA WHATSAPP",
  saveNote:"SAVE NOTE",noNotes:"No notes yet.",
  codeTitle:"ACCESS CODE",enterCode:"Enter the code:",apply:"APPLY",
  wrongCode:"Wrong code. Contact the Coach.",unlocked:"Unlocked:",
  acaTitle:"COACH ACADEMY",acaSub:"Sagarra Methodology Certification",
  soon:"COMING SOON",priceSingle:"per module",priceAll:"complete",
  phase:"Phase",phases:"PHASE SYSTEM",styles:"7 FIGHTING STYLES",
  wLabel:"W",editBtn:"EDIT",replySend:"SEND REPLY",replyPH:"Reply..."
}};

// ═══ WEEKLY PLAN ══════════════════════════════════════════════════════════
var WP={
1:{1:{es:"Guardia + pasos + jab",en:"Guard + footwork + jab",re:"Rival estatico",rn:"Static opponent",p:65},
   2:{es:"Jab + retorno + guardia",en:"Jab + return + guard",re:"Rival retrocede",rn:"Retreating",p:67},
   3:{es:"1-2 jab + directo",en:"1-2 jab + straight",re:"Rival retrocede",rn:"Retreating",p:70},
   4:{es:"1-2 + salida lateral",en:"1-2 + lateral exit",re:"Rival responde",rn:"Responding",p:72},
   5:{es:"Gancho",en:"Hook",re:"Baja guardia",rn:"Drops guard",p:74},
   6:{es:"Cruzado",en:"Cross",re:"Zurdo basico",rn:"Basic southpaw",p:76},
   7:{es:"Combinaciones 3 golpes",en:"3-punch combos",re:"Rival activo",rn:"Active",p:78},
   8:{es:"Angulo zurdo",en:"Southpaw angle",re:"Zurdo activo",rn:"Active southpaw",p:80},
   9:{es:"Acortar distancia",en:"Closing distance",re:"Rival alto",rn:"Tall",p:82},
   10:{es:"Falsa entrada + lectura",en:"False attack + reading",re:"Contragolpeador",rn:"Counter-puncher",p:84},
   11:{es:"Sistema completo",en:"Full system",re:"Impredecible",rn:"Unpredictable",p:86},
   12:{es:"EVALUACION FINAL",en:"FINAL EVAL",re:"Libre",rn:"Free",p:88}},
2:{1:{es:"Jab de sondeo vs presionador",en:"Probing jab vs pressure",re:"Presionador frontal",rn:"Frontal pressure",p:80},
   2:{es:"Proteccion cuerpo + contragolpe arriba",en:"Body protection + upstairs counter",re:"Buscador del cuerpo",rn:"Body puncher",p:82},
   3:{es:"Angulo zurdo + respuesta",en:"Southpaw angle + response",re:"Zurdo activo",rn:"Active southpaw",p:83},
   4:{es:"Falsa entrada + 3 respuestas",en:"False attack + 3 responses",re:"Contragolpeador",rn:"Counter-puncher",p:84},
   5:{es:"Acortar + combinacion adentro",en:"Close + inside combo",re:"Rival alto",rn:"Tall",p:85},
   6:{es:"Presion constante + control ring",en:"Pressure + ring control",re:"Rival retrocede",rn:"Retreating",p:86},
   7:{es:"Adaptacion cambios de estilo",en:"Adapting style changes",re:"Cambia estilo",rn:"Style changer",p:87},
   8:{es:"Sistema completo bajo presion",en:"Full system under pressure",re:"Todos los estilos",rn:"All styles",p:89},
   9:{es:"Evaluacion completa sistema",en:"Full system evaluation",re:"Todos los estilos",rn:"All styles",p:90},
   10:{es:"EVALUACION FINAL F2",en:"PHASE 2 FINAL EVAL",re:"Libre",rn:"Free",p:91}},
3:{1:{es:"Sistema completo vs presionador",en:"Full system vs pressure",re:"Presionador frontal",rn:"Frontal pressure",p:88},
   2:{es:"Defensa cuerpo + angulo zurdo",en:"Body defense + southpaw angle",re:"Doble amenaza",rn:"Double threat",p:89},
   3:{es:"Presionador zurdo sistema completo",en:"Southpaw pressure full system",re:"Presionador zurdo",rn:"Southpaw pressure",p:90},
   4:{es:"Falsa entrada avanzada elite",en:"Advanced false attack elite",re:"Contragolpeador avanzado",rn:"Advanced counter",p:91},
   5:{es:"Lectura de ritmo + acortar exacto",en:"Rhythm reading + precise close",re:"Alto con cambio ritmo",rn:"Tall rhythm changer",p:92},
   6:{es:"Adaptacion tactica total",en:"Full tactical adaptation",re:"Todos los estilos",rn:"All styles",p:93},
   7:{es:"EVALUACION PREVIA",en:"PRE-EVALUATION",re:"Libre",rn:"Free",p:95},
   8:{es:"EVALUACION FINAL F3",en:"PHASE 3 FINAL EVAL",re:"Libre",rn:"Free",p:95}},
4:{1:{es:"ULTIMA CARGA plan de pelea activo",en:"PEAK LOAD active fight plan",re:"Rival de la pelea",rn:"Fight opponent",p:88},
   2:{es:"REDUCCION plan fijo definitivo",en:"TAPER final fixed plan",re:"Rival de la pelea",rn:"Fight opponent",p:80},
   3:{es:"AFILADO sesiones cortas",en:"SHARPENING short sessions",re:"Plan fijo",rn:"Fixed plan",p:70},
   4:{es:"ACTIVACION DIA DE PELEA",en:"ACTIVATION FIGHT DAY",re:"Combate real",rn:"Real fight",p:65}}
};

// ═══ HELPERS ══════════════════════════════════════════════════════════════
function ld(k,d){try{var r=localStorage.getItem(k);return r?JSON.parse(r):d;}catch(e2){return d;}}
function sv(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e2){}}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2);}
function age(d){if(!d)return"--";var b=new Date(d),t=new Date(),a=t.getFullYear()-b.getFullYear();if(t<new Date(t.getFullYear(),b.getMonth(),b.getDate()))a--;return a;}
function fD(d){if(!d)return"--";try{return new Date(d).toLocaleDateString(ST.lang==="es"?"es-ES":"en-US",{day:"2-digit",month:"short",year:"numeric"});}catch(e2){return d;}}
function ini(n){return n.split(" ").slice(0,2).map(function(x){return x[0]||"";}).join("").toUpperCase();}
function xe(s){return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");}
function avC(n){return AVC[n.charCodeAt(0)%AVC.length];}
function tl(){return T[ST.lang];}
function L(es,en){return ST.lang==="es"?es:en;}
function B(n,d,tm){return{n:n,d:d,t:tm};}
function avH(name,sz){
  var c=avC(name),r=Math.round(sz/4);
  return '<div style="width:'+sz+'px;height:'+sz+'px;border-radius:'+r+'px;background:'+c+';display:flex;align-items:center;justify-content:center;font-weight:900;font-size:'+Math.round(sz*.35)+'px;color:#fff;flex-shrink:0">'+xe(ini(name))+'</div>';
}
function bdg(ph,wk,sm){
  var c=PC[ph]||PC[1],p=tl().pn(ph),w=tl().wn(wk);
  var pad=sm?"2px 8px":"4px 10px",fs=sm?11:13;
  return '<div style="display:inline-flex;align-items:center;gap:4px;background:'+c+';border-radius:6px;padding:'+pad+'"><span style="font-size:'+fs+'px;color:#fff">'+xe(p)+'</span><span style="font-size:'+(sm?10:12)+'px;color:rgba(255,255,255,.7)"> '+xe(w)+'</span></div>';
}
function sdot(st){
  var c=tl().sc[st]||"#7a9ab5";
  return '<span style="display:inline-flex;align-items:center;gap:4px"><span style="width:6px;height:6px;border-radius:50%;background:'+c+';display:inline-block"></span><span style="font-size:10px;color:'+c+';font-family:Barlow;font-weight:600">'+xe(st||"").toUpperCase()+'</span></span>';
}
function SH(title,icon){
  return '<div class="sh"><span class="si">'+icon+'</span><span class="st">'+xe(title).toUpperCase()+'</span><div class="sl"></div></div>';
}
function EC(msg){return '<div class="card" style="text-align:center;color:#4a6a8a;font-family:Barlow;font-size:13px">'+xe(msg)+'</div>';}
function MW(c){
  return '<div class="mbg" onclick="closeMBG(event)"><div class="mbox" onclick="event.stopPropagation()"><div style="display:flex;justify-content:flex-end;margin-bottom:12px"><button onclick="closeM()" class="btn bd" style="width:auto;padding:6px 14px;font-size:13px">x '+L("CERRAR","CLOSE")+'</button></div>'+c+'</div></div>';
}

// ═══ SESSION BUILDERS (PDF VERIFIED) ══════════════════════════════════════
function p1S(week,dow,is90){
  var di=dow===0?6:dow-1;
  if(di>=5)return null;
  var wk=WP[1][week]||WP[1][1];
  var el=L(wk.es,wk.en),ri=L(wk.re,wk.rn),pct=wk.p,pc=PC[1],hm=week>=7;
  var isMon=(di===0),isWed=(di===2),isThu=(di===3),isFri=(di===4);
  var hasSp=hm&&isThu;
  if(isMon||isWed){
    var tecT=is90?(hm?"18 min":"20 min"):"10 min";
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"15 min":"10 min"),
      B(L("Cuerda imaginaria","Shadow rope"),"15 min -- "+ri+" -- "+pct+"%",is90?"15 min":"12 min"),
      B("Shadow Sagarra",L("Sistema completo -- ","Full system -- ")+ri+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Tecnica dirigida","Directed technique"),(isMon?L("Construccion: ","Build: "):L("Aplicacion: ","Apply: "))+el,tecT),
      B(L("Saco tactico","Tactical bag"),is90?L("3 asaltos x 3min / 1min = 11min","3 rounds x 3min / 1min = 11min"):L("3 asaltos x 2min / 1min = 8min","3 rounds x 2min / 1min = 8min"),is90?"11 min":"8 min")
    ];
    if(hm)blk.push(B(L("Mascota","Pad work"),is90?L("2 asaltos x 3min / 1min = 7min","2 rounds x 3min / 1min = 7min"):L("2 asaltos x 2min / 1min = 5min","2 rounds x 2min / 1min = 5min"),is90?"7 min":"5 min"));
    blk.push(B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min"));
    return{title:isMon?L("Cuerda + Construccion","Rope + Build"):L("Cuerda + Aplicacion","Rope + Apply"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"lx"};
  }
  if(di===1||di===3){
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"15 min":"10 min"),
      B(L("Carrera continua","Continuous run"),is90?L("20min suave conversacional","20min easy conversational"):L("15min suave","15min easy"),is90?"20 min":"15 min"),
      B("Shadow Sagarra",L("Plan activo -- ","Active plan -- ")+ri+" -- "+pct+"%",is90?"10 min":"7 min"),
      B(L("Escuela de combate","Combat school"),L("Correccion del punto debil -- ","Weak point -- ")+el,is90?(hasSp?"15 min":"20 min"):"10 min"),
      B(L("Saco tecnico","Technical bag"),is90?L("2 asaltos x 3min / 1min = 7min","2 rounds x 3min / 1min = 7min"):L("2 asaltos x 2min / 1min = 5min","2 rounds x 2min / 1min = 5min"),is90?"7 min":"5 min")
    ];
    if(hasSp)blk.push(B(L("Sparring condicionado","Conditioned sparring"),is90?L("2 asaltos x 3min / 1min = 7min","2 rounds x 3min / 1min = 7min"):L("2 asaltos x 2min / 1min = 5min","2 rounds x 2min / 1min = 5min"),is90?"7 min":"5 min"));
    else blk.push(B(L("Shadow recuperacion","Recovery shadow"),L("Suave manos arriba","Easy hands up"),"8 min"));
    blk.push(B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min"));
    return{title:isThu?L("Carrera + Sparring","Run + Sparring"):L("Carrera + Escuela","Run + Drills"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"mj"};
  }
  var blk=[
    B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"15 min":"10 min"),
    B(L("Tramos","Sprints"),is90?L("4 tramos x 50m -- 80-88%","4 x 50m -- 80-88%"):L("4 tramos x 50m -- 80%","4 x 50m -- 80%"),is90?"10 min":"8 min"),
    B(L("Shadow libre evaluado","Free evaluated shadow"),L("Entrenador registra sin intervenir","Coach records without intervening"),is90?"15 min":"12 min"),
    B(L("Saco evaluacion","Evaluation bag"),is90?L("3 asaltos x 3min / 1min = 11min","3 rounds x 3min / 1min = 11min"):L("3 asaltos x 2min / 1min = 8min","3 rounds x 2min / 1min = 8min"),is90?"11 min":"8 min")
  ];
  if(hm)blk.push(B(L("Mascota evaluada","Evaluated pad work"),is90?L("2 asaltos x 3min / 1min = 7min","2 rounds x 3min / 1min = 7min"):L("2 asaltos x 2min / 1min = 5min","2 rounds x 2min / 1min = 5min"),is90?"7 min":"5 min"));
  blk.push(B(L("Evaluacion semanal","Weekly eval"),L("2 positivos + 1 a mejorar","2 positives + 1 to improve"),is90?(hm?"12 min":"9 min"):"7 min"));
  blk.push(B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min"));
  return{title:L("Tramos + Evaluacion","Sprints + Eval"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"v"};
}

function p2S(week,dow,is90){
  var di=dow===0?6:dow-1;
  if(di>=5)return null;
  var wk=WP[2][week]||WP[2][1];
  var el=L(wk.es,wk.en),ri=L(wk.re,wk.rn),pct=wk.p,pc=PC[2],b1=week<=3;
  var sparStr=is90?(b1?L("5 asaltos x 2min/1min = 14min -- solo rectos","5 rounds x 2min/1min = 14min -- straights only"):L("5 asaltos x 3min/1min = 19min","5 rounds x 3min/1min = 19min")):(b1?L("4 asaltos x 2min/1min = 11min","4 rounds x 2min/1min = 11min"):L("4 asaltos x 3min/1min = 15min","4 rounds x 3min/1min = 15min"));
  var sparT=is90?(b1?"14 min":"19 min"):(b1?"11 min":"15 min");
  var mascStr=is90?L("5 asaltos x 3min/1.5min = 21min","5 rounds x 3min/1.5min = 21min"):L("4 asaltos x 3min/1.5min = 17min","4 rounds x 3min/1.5min = 17min");
  var mascT=is90?"21 min":"17 min";
  var sacoStr=is90?L("4 asaltos x 2min/1min = 11min","4 rounds x 2min/1min = 11min"):L("3 asaltos x 2min/1min = 8min","3 rounds x 2min/1min = 8min");
  var sacoT=is90?"11 min":"8 min";
  if(di===0||di===2){
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Cuerda imaginaria","Shadow rope"),(is90?"20 min":"18 min")+" -- "+ri+" -- "+pct+"%",is90?"20 min":"18 min"),
      B(L("4 tramos x 50m","4 x 50m sprints"),pct+"% / "+L("trote de regreso","jog back"),"7 min"),
      B("Shadow Sagarra",ri+" -- "+L("plan activo","active plan")+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Mascota educativa","Educational pad work"),mascStr,mascT),
      B(L("Saco tecnico","Technical bag"),sacoStr,sacoT),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ];
    return{title:L("Cuerda + Mascota + Saco","Rope + Pads + Bag"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"lx"};
  }
  if(di===1||di===3){
    var isThu=(di===3);
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Carrera continua","Continuous run"),is90?L("22min conversacional","22min conversational"):L("20min conversacional","20min conversational"),is90?"22 min":"20 min"),
      B("Shadow Sagarra",ri+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Escuela de combate","Combat school"),L("Correccion individual -- ","Individual correction -- ")+el,is90?(b1?"15 min":"12 min"):"10 min"),
      B(L("Sparring condicionado","Conditioned sparring"),sparStr,sparT),
      B(L("Shadow recuperacion","Recovery shadow"),L("Ritmo suave -- manos ARRIBA","Easy rhythm -- hands UP"),is90?(b1?"10 min":"8 min"):"8 min"),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ];
    return{title:isThu?L("Carrera + Sparring + Analisis","Run + Sparring + Analysis"):L("Carrera + Escuela + Sparring","Run + Drills + Sparring"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"mj"};
  }
  var sacoVStr=is90?L("5 asaltos x 3min/1.5min = 21min","5 rounds x 3min/1.5min = 21min"):L("4 asaltos x 3min/1.5min = 17min","4 rounds x 3min/1.5min = 17min");
  var blk=[
    B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
    B(L("6 tramos x 50m + 2 x 100m","6 x 50m + 2 x 100m sprints"),L((is90?"83":"80")+"% / trote de regreso",(is90?"83":"80")+"% / jog back"),"14 min"),
    B(L("Shadow libre evaluado","Free evaluated shadow"),L("Entrenador evalua sin intervenir","Coach evaluates without intervening"),is90?"18 min":"15 min"),
    B(L("Saco tactico","Tactical bag"),sacoVStr,is90?"21 min":"17 min"),
    B(L("Evaluacion individual","Individual eval"),L("2 positivos + 1 a mejorar","2 positives + 1 to improve"),is90?"15 min":"11 min"),
    B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
  ];
  return{title:L("Tramos + Shadow + Evaluacion","Sprints + Shadow + Eval"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"v"};
}

function p3S(week,dow,is90){
  var di=dow===0?6:dow-1;
  if(di>=5)return null;
  var wk=WP[3][week]||WP[3][1];
  var el=L(wk.es,wk.en),ri=L(wk.re,wk.rn),pct=wk.p,pc=PC[3];
  var mStr=is90?L("5 asaltos x 3min/1min = 19min","5 rounds x 3min/1min = 19min"):L("4 asaltos x 3min/1min = 15min","4 rounds x 3min/1min = 15min");
  var mT=is90?"19 min":"15 min";
  var sStr=is90?L("4 asaltos x 3min/1min = 15min","4 rounds x 3min/1min = 15min"):L("3 asaltos x 3min/1min = 11min","3 rounds x 3min/1min = 11min");
  var sT=is90?"15 min":"11 min";
  if(di===0||di===2){
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Cuerda imaginaria","Shadow rope"),(is90?"20 min":"18 min")+" -- "+ri+" -- "+pct+"%",is90?"20 min":"18 min"),
      B(L("4 tramos x 50m","4 x 50m sprints"),pct+"% / "+L("trote de regreso","jog back"),"7 min"),
      B("Shadow Sagarra",ri+" -- "+L("sin instruccion","no instruction")+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Mascota de asfixia","Intensive pad work"),mStr,mT),
      B(L("Saco tactico","Tactical bag"),sStr,sT),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ];
    return{title:L("Cuerda + Mascota Asfixia","Rope + Intensive Pads"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"lx"};
  }
  if(di===1||di===3){
    var blk=[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Carrera continua","Continuous run"),is90?L("22min conversacional","22min conversational"):L("20min conversacional","20min conversational"),is90?"22 min":"20 min"),
      B("Shadow Sagarra",ri+" -- "+L("sistema completo","full system")+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Escuela de combate","Combat school"),L("Correccion automatica -- ","Auto correction -- ")+el,is90?"12 min":"10 min"),
      B(L("Sparring condicionado","Conditioned sparring"),mStr,mT),
      B(L("Shadow recuperacion","Recovery shadow"),L("Suave manos ARRIBA","Easy hands UP"),is90?"8 min":"7 min"),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ];
    return{title:(di===3)?L("Carrera + Sparring + Analisis","Run + Sparring + Analysis"):L("Carrera + Escuela + Sparring","Run + Drills + Sparring"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"mj"};
  }
  var seStr=is90?L("5 asaltos x 3min/1.5min = 21min","5 rounds x 3min/1.5min = 21min"):L("4 asaltos x 3min/1.5min = 17min","4 rounds x 3min/1.5min = 17min");
  var blk=[
    B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
    B(L("6 tramos x 50m + 2 x 100m","6 x 50m + 2 x 100m"),pct+"%","14 min"),
    B(L("Shadow libre evaluado","Free evaluated shadow"),L("Entrenador evalua","Coach evaluates"),is90?"18 min":"15 min"),
    B(L("Saco evaluacion","Evaluation bag"),seStr,is90?"21 min":"17 min"),
    B(L("Evaluacion individual","Individual eval"),L("2 positivos + 1 a mejorar","2 positives + 1 to improve"),is90?"13 min":"10 min"),
    B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
  ];
  return{title:L("Shadow Evaluado + Saco","Evaluated Shadow + Bag"),blk:blk,el:el,ri:ri,pct:pct,pc:pc,type:"v"};
}

function p4S(week,dow,is90){
  var di=dow===0?6:dow-1;
  if(di>=5)return null;
  var wk=WP[4][week]||WP[4][1];
  var el=L(wk.es,wk.en),ri=L(wk.re,wk.rn),pct=wk.p,pc=PC[4];
  if(week===1){
    var m4=is90?L("5 asaltos x 4min/1min = 24min -- 90%","5 rounds x 4min/1min = 24min -- 90%"):L("4 asaltos x 4min/1min = 19min","4 rounds x 4min/1min = 19min");
    var s3=is90?L("4 asaltos x 3min/1min = 15min","4 rounds x 3min/1min = 15min"):L("3 asaltos x 3min/1min = 11min","3 rounds x 3min/1min = 11min");
    if(di===0||di===2)return{title:L("ULTIMA CARGA -- Mascota","PEAK LOAD -- Pads"),blk:[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Cuerda imaginaria","Shadow rope"),is90?"20 min":"18 min",is90?"20 min":"18 min"),
      B(L("4 tramos x 50m","4 x 50m"),pct+"%","7 min"),
      B("Shadow Sagarra",ri+" -- "+L("plan de pelea activo","active fight plan")+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Mascota de asfixia","Intensive pad work"),m4,is90?"24 min":"19 min"),
      B(L("Saco tactico","Tactical bag"),s3,is90?"15 min":"11 min"),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ],el:el,ri:ri,pct:pct,pc:pc,type:"lx"};
    if(di===1||di===3)return{title:L("ULTIMA CARGA -- Sparring","PEAK LOAD -- Sparring"),blk:[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("Carrera continua","Continuous run"),is90?L("22min conversacional","22min conversational"):L("20min","20min"),is90?"22 min":"20 min"),
      B("Shadow Sagarra",ri+" -- "+L("plan de pelea activo","active fight plan")+" -- "+pct+"%",is90?"10 min":"8 min"),
      B(L("Tecnica especifica","Specific technique"),L("Correccion final plan de pelea","Final fight plan correction"),is90?"10 min":"8 min"),
      B(L("Sparring condicionado","Conditioned sparring"),m4,is90?"24 min":"19 min"),
      B(L("Shadow recuperacion","Recovery shadow"),L("Suave manos arriba","Easy hands up"),is90?"5 min":"5 min"),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ],el:el,ri:ri,pct:pct,pc:pc,type:"mj"};
    return{title:L("ULTIMA CARGA -- Evaluacion","PEAK LOAD -- Evaluation"),blk:[
      B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad completa","Full mobility"),is90?"12 min":"10 min"),
      B(L("6 tramos x 50m + 2 x 100m","6 x 50m + 2 x 100m"),pct+"%","14 min"),
      B(L("Shadow libre evaluado","Free evaluated shadow"),L("Entrenador evalua","Coach evaluates"),is90?"18 min":"15 min"),
      B(L("Saco evaluacion","Evaluation bag"),is90?L("5 asaltos x 3min/1min = 19min","5 rounds x 3min/1min = 19min"):L("4 asaltos x 3min/1min = 15min","4 rounds x 3min/1min = 15min"),is90?"19 min":"15 min"),
      B(L("Evaluacion final semana 1","Week 1 final evaluation"),L("Analisis plan de pelea","Fight plan analysis"),is90?"15 min":"15 min"),
      B(L("Estiramiento","Stretching"),L("Completo","Full"),"5 min")
    ],el:el,ri:ri,pct:pct,pc:pc,type:"v"};
  }
  var lightBlk=[
    B(L("Calentamiento dinamico","Dynamic warm-up"),L("Movilidad suave sin cansancio","Light mobility no fatigue"),"15 min"),
    B(L("Shadow suave","Light shadow"),L("Solo plan de pelea sin potencia","Fight plan only no power"),"15 min"),
    B(L("Movilidad y visualizacion","Mobility and visualization"),L("Plan en voz alta -- los 3 puntos","Plan aloud -- the 3 points"),"20 min"),
    B(L("Estiramiento profundo","Deep stretching"),L("Recuperacion total","Full recovery"),"20 min")
  ];
  return{title:week===2?L("REDUCCION","TAPER"):week===3?L("AFILADO","SHARPENING"):L("ACTIVACION + PELEA","ACTIVATION + FIGHT"),blk:lightBlk,el:el,ri:ri,pct:pct,pc:pc,type:week===4?"fight":"lx"};
}

function getSess(phase,week,dow,group){
  var di=dow===0?6:dow-1;
  if(di>=5)return{title:L("Descanso Completo","Full Rest"),blk:[],el:"",ri:"",pct:0,pc:"#1e3050",type:"rest",dur:0};
  var isC=group&&(group.indexOf("C")>=0||group.indexOf("13")>=0);
  var isB=group&&(group.indexOf("Grupo B")>=0||group.indexOf("Group B")>=0||group.indexOf("11")>=0);
  var is90=!isC&&!isB;
  var r=null;
  if(phase===1)r=p1S(week,dow,is90);
  else if(phase===2)r=p2S(week,dow,is90);
  else if(phase===3)r=p3S(week,dow,is90);
  else if(phase===4)r=p4S(week,dow,is90);
  if(!r)return{title:L("Descanso Activo","Active Rest"),blk:[],el:L("Mantenimiento","Maintenance"),ri:"",pct:70,pc:PC[5]||"#4a4a1a",type:"rest",dur:0};
  r.dur=r.blk.reduce(function(s,b){return s+(parseInt(b.t)||0);},0);
  return r;
}

// ═══ SESSION CARD ══════════════════════════════════════════════════════════
function sCard(s,phase,week,id,open){
  var isR=(s.type==="rest"||s.type==="fight"),dur=s.dur||0;
  var phys=isR?null:getPhys(phase,week);
  var h='<div class="card" style="padding:0;overflow:hidden;margin-bottom:10px;'+(open?'border-color:'+s.pc:'')+'">';
  h+='<div onclick="togSC(\''+id+'\')" style="padding:12px 14px;display:flex;justify-content:space-between;align-items:center;cursor:pointer">';
  h+='<div style="flex:1"><div style="font-weight:800;font-size:16px;color:#fff">'+xe(s.title)+'</div>';
  if(s.el&&!isR)h+='<div style="font-size:11px;color:#D4A017;font-family:Barlow;font-weight:600;margin-top:2px">'+xe(s.el)+'</div>';
  h+='</div><div style="display:flex;align-items:center;gap:8px">';
  h+='<div style="background:'+(isR?'#1e3050':s.pc)+';border-radius:6px;padding:4px 10px;font-weight:700;font-size:13px;color:#fff">'+(isR?L("Descanso","Rest"):dur+" min")+'</div>';
  h+='<span id="arr-'+id+'" style="color:#D4A017;font-size:14px">'+(open?'&#9650;':'&#9660;')+'</span></div></div>';
  h+='<div id="bd-'+id+'" style="'+(open?'':'display:none')+'">';
  if(!isR&&s.blk.length>0){
    h+='<div style="padding:8px 14px;background:#0a1628;display:flex;gap:16px;flex-wrap:wrap">';
    h+='<div><span style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+tl().rival+' </span><span style="font-size:10px;color:#fff;font-family:Barlow;font-weight:600">'+xe(s.ri)+'</span></div>';
    h+='<div><span style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+tl().intensity+' </span><span style="font-size:10px;color:#D4A017;font-family:Barlow;font-weight:600">'+s.pct+'%</span></div></div>';
    s.blk.forEach(function(b,i){
      h+='<div style="display:flex;align-items:flex-start;gap:10px;padding:7px 14px;border-top:1px solid #0f1e35;background:'+(i%2===0?'#0a1420':'transparent')+'">';
      h+='<div style="width:44px;text-align:right;font-size:12px;color:#D4A017;font-weight:700;flex-shrink:0;padding-top:2px">'+xe(b.t)+'</div>';
      h+='<div style="flex:1"><div style="font-weight:700;font-size:13px;color:#fff">'+xe(b.n)+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow;line-height:1.3">'+xe(b.d)+'</div></div></div>';
    });
    h+='<div style="padding:8px 14px;background:linear-gradient(135deg,#1a2744,#0f1e35);display:flex;justify-content:space-between"><span style="font-size:13px;color:#7a9ab5;font-weight:700">TOTAL</span><span style="font-size:15px;color:#D4A017;font-weight:800">'+dur+' min</span></div>';
    if(phys&&phys.length>0){
      h+='<div style="background:#0a1628;border-top:2px solid #D4A017;padding:12px 14px">';
      h+='<div style="font-size:11px;color:#D4A017;font-weight:800;letter-spacing:2px;margin-bottom:2px">&#128170; '+tl().fisico+'</div>';
      h+='<div style="font-size:10px;color:#4a6a8a;font-family:Barlow;margin-bottom:8px">'+xe(tl().fwts)+'</div>';
      phys.forEach(function(ex,i){
        h+='<div style="display:flex;align-items:flex-start;gap:8px;padding:6px 0;border-bottom:1px solid #0a1020">';
        h+='<span style="background:#D4A017;color:#070d1a;border-radius:4px;padding:2px 6px;font-size:11px;font-weight:800;flex-shrink:0;margin-top:1px">'+(i+1)+'</span>';
        h+='<div style="flex:1"><div style="font-size:12px;color:#fff;font-family:Barlow;font-weight:600">'+xe(ex[0])+'</div>';
        h+='<div style="display:flex;gap:8px;margin-top:1px"><span style="font-size:11px;color:#D4A017;font-family:Barlow">'+xe(ex[1])+'</span>';
        h+='<span style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+xe(ex[2])+'</span></div></div></div>';
      });
      h+='</div>';
    }
  }
  h+='</div></div>';
  return h;
}
function togSC(id){
  var bd=document.getElementById('bd-'+id),ar=document.getElementById('arr-'+id);
  if(!bd)return;
  var vis=bd.style.display!=='none';
  bd.style.display=vis?'none':'block';
  if(ar)ar.innerHTML=vis?'&#9660;':'&#9650;';
}

// ═══ 7 STYLES ═════════════════════════════════════════════════════════════
var STYLES=[
{c:"#5b2c8d",es:{n:"Presionador Frontal",d:"Avanza constantemente -- esquinas -- quita la distancia",prob:"Si retrocedes en linea recta te acorrala",tell:"Hombros hundiendose -- rodillas flexionan antes de avanzar",pA:"Jab control + retroceso lateral + pivote 45 grados + contragolpe + salida",pB:"Cerrar distancia + rafaga corta 4-6 golpes adentro + salida lateral",pts:["Jab constante -- yo controlo la distancia","Cuando avanza -- retroceso lateral + pivote -- NUNCA en linea recta","Despues del pivote -- contragolpe + salida"],r1:"Usar jab para medir -- ver como avanza -- identificar la senal",r2:"Plan A confirmado -- ejecutar con confianza -- retroceso lateral automatico",r3:"Si cansado -- contrapresion -- si no -- mantener Plan A"},en:{n:"Frontal Pressure Fighter",d:"Constantly advances -- corners you -- takes away distance",prob:"If you retreat straight back they corner you",tell:"Shoulders hunching -- knees bending before advancing",pA:"Jab control + lateral retreat + 45 pivot + counter when they pass + exit",pB:"Close distance + short 4-6 punch burst inside + lateral exit",pts:["Constant jab -- I control the distance","When they advance -- lateral retreat + pivot -- NEVER straight back","After pivot -- counter + exit -- don't stay to grapple"],r1:"Use jab to measure -- see how they advance -- identify the tell",r2:"Plan A confirmed -- execute with confidence -- automatic lateral retreat",r3:"If tired -- counter-pressure -- if not -- maintain Plan A"}},
{c:"#8b1a1a",es:{n:"Buscador del Cuerpo",d:"Entra agachado -- golpea al higado y plexo -- exige proteccion baja",prob:"Los golpes al cuerpo se acumulan -- si llegan muchos el cuerpo se cierra",tell:"Ojos bajando hacia el cuerpo -- rodillas flexionan mas de lo normal",pA:"Jab desde arriba + rotacion de cadera + gancho arriba cuando baja la cabeza + salida lateral",pB:"Cerrar distancia + clinch defensivo + salida -- no dejarlo plantarse",pts:["Cuando la cabeza baja -- gancho desde arriba -- la cabeza esta en rango","Rotacion activa de cadera -- cintura en el impacto","Salida lateral siempre"],r1:"Identificar senal cuando va al cuerpo -- preparar gancho arriba",r2:"Gancho desde arriba cuando baja la cabeza -- si funciona -- repetir siempre",r3:"Si lastimamos arriba -- va menos al cuerpo -- mas espacio para dominar"},en:{n:"Body Puncher",d:"Comes in crouching -- targets body -- demands low protection",prob:"Body shots accumulate -- if too many land the body shuts down",tell:"Eyes drop toward body -- knees bend more than normal",pA:"Jab from above + hip rotation + upstairs hook when head drops + lateral exit",pB:"Close distance + defensive clinch + exit -- don't let them get set",pts:["When head drops -- hook from above -- the head is in range","Active hip rotation -- waist on impact","Lateral exit always"],r1:"Identify tell when going to body -- prepare upstairs hook",r2:"Hook from above when head drops -- if working -- repeat every time",r3:"If we hurt upstairs -- they go to body less -- more space to dominate"}},
{c:"#1a4a7a",es:{n:"Contragolpeador",d:"Espera el ataque para responder -- paciente -- pega en la entrada",prob:"Si atacas en linea recta tiene tu contragolpe esperando",tell:"Peso en pie de atras -- guardia alta cerrada -- ojos fijos",pA:"Falsa entrada + esperar reaccion + entrar DESPUES de que lance el contragolpe",pB:"Jab constante para romper concentracion + cambio de ritmo + entrada rapida",pts:["Falsa entrada primero -- ver como reacciona -- leer el plan","Entrar DESPUES de que lance -- nunca al mismo tiempo","Cambiar el ritmo -- rapido y lento"],r1:"Testear con falsas entradas -- ver su respuesta preferida",r2:"Usar su respuesta preferida para predecirla y contrarrestarla",r3:"Mas presion -- si cansado -- el contragolpeador pierde velocidad de reaccion"},en:{n:"Counter-Puncher",d:"Waits for your attack -- patient -- lands on entry",prob:"If you attack straight they have your counter ready",tell:"Weight on back foot -- high closed guard -- eyes fixed",pA:"False attack + wait for reaction + enter AFTER they throw their counter",pB:"Constant jab to break concentration + rhythm change + quick entry",pts:["False attack first -- see how they react -- read the plan","Enter AFTER they throw -- never at the same time","Change the rhythm -- fast and slow"],r1:"Test with false attacks -- see their preferred response",r2:"Use their preferred response to predict and counter it",r3:"More pressure -- if tired -- counter-puncher loses reaction speed"}},
{c:"#2c5f7a",es:{n:"Rival Zurdo",d:"El cruzado zurdo llega desde un angulo inesperado -- desorienta",prob:"El cruzado zurdo llega exactamente donde no esperas -- desde la derecha",tell:"Hombro derecho sube ligeramente antes de tirar el cruzado",pA:"Jab + paso a la DERECHA del rival + el cruzado pasa por afuera + combinacion desde el angulo + salida",pB:"Cerrar distancia + trabajo adentro -- el cruzado pierde potencia de cerca",pts:["Paso a la derecha SIEMPRE -- el cruzado zurdo pasa por afuera","Combinacion desde el angulo derecho -- no puede responder bien","NUNCA en linea recta -- el angulo siempre"],r1:"Confirmar el paso a la derecha -- ver que el cruzado pasa por afuera",r2:"Combinar desde el angulo -- se desorienta cuando el cruzado falla",r3:"Si dominamos desde el angulo -- mas confianza -- si no -- cerrar distancia"},en:{n:"Southpaw",d:"The southpaw cross comes from an unexpected angle -- disorients",prob:"The southpaw cross arrives exactly where you don't expect -- from the right",tell:"Right shoulder rises before throwing the cross",pA:"Jab + step to the RIGHT of opponent + cross passes outside + combination from angle + exit",pB:"Close distance + inside work -- cross loses power at close range",pts:["Step to the right ALWAYS -- the southpaw cross passes outside","Combination from right angle -- they can't respond well there","NEVER straight -- the angle always"],r1:"Confirm the right step -- see that the cross passes outside",r2:"Combine from the angle -- they get disoriented when cross fails",r3:"If we dominate from angle -- more confidence -- if not -- close distance"}},
{c:"#1a6b3c",es:{n:"Alto con Jab Largo",d:"Controla la distancia con jab largo -- previene la entrada",prob:"Si respetas su distancia dominan toda la pelea sin que puedas alcanzarlos",tell:"El peso se mueve hacia atras antes de tirar el jab",pA:"Esquivar el jab (cabeza afuera) + cerrar distancia en el mismo movimiento + combinacion adentro + salida lateral",pB:"Propio jab para medir + falsa entrada + cerrar cuando reacciona",pts:["No respetar su distancia -- cerrar activamente -- adentro desaparece la ventaja","Esquivar el jab -- cabeza afuera -- nunca absorber recto","Salida lateral despues de la combinacion"],r1:"Medir el jab -- ver velocidad y timing -- preparar el esquive",r2:"Esquivar + cerrar -- si funciona -- pierde su arma principal",r3:"Si cerramos bien -- se frustra -- mas presion adentro"},en:{n:"Tall Opponent with Long Jab",d:"Controls distance with long jab -- prevents entry",prob:"If you respect their distance they dominate without you reaching them",tell:"Weight moves back before throwing the jab",pA:"Slip the jab (head outside) + close in same motion + combination inside + lateral exit",pB:"Own jab to measure + false attack + close when they react",pts:["Don't respect their distance -- close actively -- inside advantage disappears","Slip the jab -- head outside -- never absorb straight","Lateral exit after combination"],r1:"Measure the jab -- see speed and timing -- prepare the slip",r2:"Slip + close -- if working -- they lose their main weapon",r3:"If we've closed well -- they're frustrated -- more inside pressure"}},
{c:"#5a3a1a",es:{n:"Buscador de Combinaciones",d:"Lanza combinaciones largas de 4-8 golpes -- intenta abrumar con volumen",prob:"Si no te mueves las combinaciones acumulan dano",tell:"Respiracion corta antes de la combinacion -- peso centra para estabilidad",pA:"Movimiento lateral constante + desviar primer golpe + entrar DURANTE la combinacion despues del 3-4 golpe + contragolpe + salida",pB:"Esperar el final de la combinacion + contragolpe en el punto ciego + salida",pts:["Movimiento lateral constante -- nunca quieto","Entrar cuando la combinacion lleva 3-4 golpes -- ese es su punto mas debil","Salida lateral siempre"],r1:"Ver cuantos golpes tiene su combinacion favorita -- identificar el punto debil",r2:"Contragolpe en el punto debil -- los sorprende",r3:"Si acostumbrado a contrarrestar ahi -- empiezan a dudar antes de combinar"},en:{n:"Combination Puncher",d:"Throws long 4-8 punch combinations -- tries to overwhelm with volume",prob:"If you don't move the combinations accumulate damage",tell:"Short breath before combination -- weight centers for stability",pA:"Constant lateral movement + deflect first punch + enter DURING combination after 3-4 punches + counter + exit",pB:"Wait for end of combination + counter in blind spot + exit",pts:["Constant lateral movement -- never still","Enter when 3-4 punches in -- that is their weakest point","Lateral exit always"],r1:"See how many punches in their favorite combo -- identify weak point",r2:"Counter at the weak point -- it surprises them",r3:"If used to countering there -- they start doubting before combining"}},
{c:"#2a4a6a",es:{n:"Defensivo / Evasivo",d:"Siempre en movimiento -- dificil de pegar -- espera tu error",prob:"Si lo persigues sin plan gastas energia sin pegarle",tell:"Siempre en las puntas de los pies -- listo para moverse",pA:"Cortar el ring en angulos + presion con jab + forzar la esquina + combinacion cuando no tiene salida + salida",pB:"Jab constante para marcar + seguir sin perseguir + combinacion cuando se detiene",pts:["Cortar el ring -- angulos -- no perseguir en linea recta","Jab constante para obligarlo a parar -- sin jab no hay presion","Combinacion cuando para o llega a la esquina"],r1:"Aprender su movimiento -- que lado se mueve mas -- cortar ese lado",r2:"Forzar la esquina -- una vez cortado -- la pelea cambia completamente",r3:"Si cansado -- la evasion baja -- presion final"},en:{n:"Defensive / Evasive Fighter",d:"Always moving -- hard to hit -- waits for your mistake",prob:"If you chase without a plan you waste energy without hitting",tell:"Always on balls of feet -- ready to move",pA:"Cut ring at angles + jab pressure + force corner + combination when no exit + exit",pB:"Constant jab to mark + follow without chasing + combination when they stop",pts:["Cut the ring -- angles -- don't chase straight","Constant jab to force them to stop -- without jab no pressure","Combination when they stop or reach corner"],r1:"Learn their movement -- which way most -- cut that side",r2:"Force the corner -- once cut -- the fight changes completely",r3:"If tired -- evasion drops -- final pressure"}}
];

// ═══ ACADEMY MODULES ══════════════════════════════════════════════════════
var ACADEMY=[
  {id:"m1",icon:"&#128123;",price:"$199",color:"#1a4a7a",
   es:{n:"Modulo 1 -- Fundamentos",d:"Metodologia Sagarra, fisiologia, sistemas energeticos, pedagogia",
       content:"Introduccion a la Metodologia Sagarra -- Fisiologia aplicada al boxeo -- Sistemas energeticos ATP-PC Glucolitico Oxidativo -- Periodizacion -- Planificacion del entrenamiento -- Evaluacion fisica inicial"},
   en:{n:"Module 1 -- Fundamentals",d:"Sagarra Methodology, physiology, energy systems, pedagogy",
       content:"Introduction to Sagarra Methodology -- Applied boxing physiology -- Energy systems ATP-PC Glycolytic Oxidative -- Periodization -- Training planning -- Initial physical evaluation"}},
  {id:"m2",icon:"&#9889;",price:"$199",color:"#1a6b3c",
   es:{n:"Modulo 2 -- Tecnica",d:"Biomecanica del golpeo, guardias, metatarso cubano, cadena cinetica",
       content:"Biomecanica del golpeo cubano -- Guardia y pasos pendulo -- Metatarso cubano -- Cadena cinetica completa -- Los 9 golpes fundamentales -- Defensa y esquivas"},
   en:{n:"Module 2 -- Technique",d:"Boxing biomechanics, guards, Cuban metatarsus, kinetic chain",
       content:"Cuban boxing biomechanics -- Guard and pendulum steps -- Cuban metatarsus -- Complete kinetic chain -- The 9 fundamental punches -- Defense and slips"}},
  {id:"m3",icon:"&#128202;",price:"$249",color:"#5b2c8d",
   es:{n:"Modulo 3 -- Fases de Entrenamiento",d:"Periodizacion completa Fases 1-5 con tests de evaluacion",
       content:"Fase 1 Preparacion General -- Fase 2 Preparacion Especifica -- Fase 3 Automatismo -- Fase 4 Pre-Competencia -- Fase 5 Mantenimiento -- Protocolo fisico por fase -- Tests de evaluacion"},
   en:{n:"Module 3 -- Training Phases",d:"Complete periodization Phases 1-5 with evaluation tests",
       content:"Phase 1 General Prep -- Phase 2 Specific Prep -- Phase 3 Automatism -- Phase 4 Pre-Competition -- Phase 5 Maintenance -- Physical protocol per phase -- Evaluation tests"}},
  {id:"m4",icon:"&#127919;",price:"$199",color:"#8b1a1a",
   es:{n:"Modulo 4 -- Tactica de Combate",d:"Los 7 estilos, analisis del rival, plan de pelea asalto x asalto",
       content:"Los 7 estilos de combate -- Plan A y Plan B -- Los 3 puntos del plan -- Analisis del rival -- Checklist de observacion -- Tactica asalto x asalto -- Ficha pre-pelea -- Ficha post-pelea"},
   en:{n:"Module 4 -- Combat Tactics",d:"7 fighting styles, opponent analysis, round-by-round fight plan",
       content:"The 7 fighting styles -- Plan A and Plan B -- The 3 points system -- Opponent analysis -- Observation checklist -- Round-by-round tactics -- Pre-fight sheet -- Post-fight sheet"}},
  {id:"m5",icon:"&#128101;",price:"$199",color:"#4a3a1a",
   es:{n:"Modulo 5 -- Categorias",d:"Escolares, juveniles y mayores -- diferencias metodologicas",
       content:"Categoria escolar 9-12 anos -- Categoria juvenil 13-16 anos -- Mayores 17+ -- Diferencias fisiologicas -- Adaptacion del entrenamiento por edad -- Manejo psicologico -- Trabajo con padres"},
   en:{n:"Module 5 -- Categories",d:"Youth, junior, senior -- methodological differences",
       content:"Youth category 9-12 yrs -- Junior category 13-16 yrs -- Senior 17+ -- Physiological differences -- Age-adapted training -- Psychological management -- Working with parents"}},
  {id:"m6",icon:"&#127942;",price:"$149",color:"#D4A017",
   es:{n:"Modulo 6 -- Certificacion Final",d:"Examen final, proyecto practico y diploma oficial",
       content:"Examen teorico 60 preguntas -- Proyecto practico -- Revision por Coach Osvimer -- Diploma oficial Metodologia Sagarra -- Registro como Coach Certificado -- Codigo personalizado de acceso"},
   en:{n:"Module 6 -- Final Certification",d:"Final exam, practical project and official diploma",
       content:"60-question theory exam -- Practical project -- Review by Coach Osvimer -- Official Sagarra Methodology Diploma -- Registration as Certified Coach -- Personalized access code"}}
];

// ═══ NAVIGATION ═══════════════════════════════════════════════════════════
function goTab(tab){
  ST.tab=tab;
  document.querySelectorAll('.page').forEach(function(p){p.classList.remove('on');});
  var pg=document.getElementById('pg-'+tab);
  if(pg)pg.classList.add('on');
  renderTab(tab);
  var nav=document.getElementById('nav');
  if(nav)nav.innerHTML=navHTML();
}
function navHTML(){
  var icons=['&#127968;','&#129354;','&#128203;','&#127942;','&#127919;','&#127891;'];
  var tabs=['home','athletes','training','fights','tactics','academy'];
  return tabs.map(function(id,i){
    var on=ST.tab===id?' on':'';
    return '<button class="nb'+on+'" onclick="goTab(\''+id+'\')"><span class="ic">'+icons[i]+'</span><span>'+tl().nav[i]+'</span>'+(ST.tab===id?'<div class="bar"></div>':'')+'</button>';
  }).join('');
}
function renderTab(tab){
  var el=document.getElementById('pg-'+tab);
  if(!el)return;
  var fns={home:rHome,athletes:rAthletes,training:rTraining,fights:rFights,tactics:rTactics,academy:rAcademy};
  if(fns[tab])el.innerHTML=fns[tab]();
  updHdr();
}
function updHdr(){
  var d=document.getElementById('hdr-dt'),u=document.getElementById('hdr-usr'),lb=document.getElementById('lang-btn');
  if(d)d.textContent=new Date().toLocaleDateString(ST.lang==='es'?'es-ES':'en-US',{weekday:'short',day:'2-digit',month:'short'}).toUpperCase();
  if(u)u.textContent=ST.isCoach?'COACH OSVIMER':(ST.user?ST.user.name.split(' ')[0].toUpperCase():'');
  if(lb)lb.textContent=ST.lang==='es'?'EN':'ES';
  var nav=document.getElementById('nav');
  if(nav)nav.innerHTML=navHTML();
}
function tLang(){ST.lang=ST.lang==='es'?'en':'es';sv('cba_lang',ST.lang);updHdr();renderTab(ST.tab);}

// ═══ HOME ══════════════════════════════════════════════════════════════════
function rHome(){
  var l=tl();
  var aths=ST.isCoach?ST.athletes:ST.athletes.filter(function(a){return a.id===ST.user.id;});
  var active=ST.isCoach?ST.athletes.filter(function(a){return a.status==='Activo'||a.status==='Active';}):aths;
  var upF=ST.fights.filter(function(f){return f.date&&new Date(f.date)>=new Date();}).sort(function(a,b){return new Date(a.date)-new Date(b.date);});
  var recF=[].concat(ST.fights).filter(function(f){return ST.isCoach||f.athleteId===ST.user.id;}).sort(function(a,b){return new Date(b.date||0)-new Date(a.date||0);}).slice(0,3);
  var h='';
  if(ST.isCoach){
    h+='<div class="g3" style="margin-bottom:16px">';
    [{v:ST.athletes.length,c:'#1a4a7a',l:L('Atletas','Athletes')},{v:active.length,c:'#1a6b3c',l:L('Activos','Active')},{v:ST.fights.length,c:'#8b1a1a',l:L('Peleas','Fights')}].forEach(function(s){
      h+='<div style="background:'+s.c+';border-radius:10px;padding:12px 8px;text-align:center"><div style="font-size:30px;font-weight:900;color:#fff;line-height:1">'+s.v+'</div><div style="font-size:10px;color:rgba(255,255,255,.75);letter-spacing:1px">'+s.l.toUpperCase()+'</div></div>';
    });
    h+='</div>';
  }
  h+=SH(l.today,'&#128203;');
  if(active.length===0){h+=EC(l.noActive);}
  else{
    h+='<div style="display:flex;flex-direction:column;gap:8px;margin-bottom:16px">';
    active.slice(0,ST.isCoach?6:1).forEach(function(a){
      var s=getSess(a.phase,a.week,new Date().getDay(),a.group||'Mayores 16');
      h+='<div class="card" style="display:flex;align-items:center;gap:12px;border-left:3px solid '+(s.type==='rest'?'#4a6a8a':s.pc)+';cursor:pointer;padding:12px 14px" onclick="'+(ST.isCoach?'openAth("'+a.id+'")':'goTab("training")')+'">';
      h+=avH(a.name,40);
      h+='<div style="flex:1;min-width:0"><div style="font-weight:700;font-size:15px;color:#fff;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">'+xe(a.name)+'</div>';
      h+='<div style="font-size:11px;color:#D4A017;font-family:Barlow;font-weight:600">'+xe(s.title)+'</div>';
      if(s.type!=='rest'&&s.el)h+='<div style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+xe(s.el)+'</div>';
      h+='</div><div style="text-align:right">'+bdg(a.phase,a.week,true)+'<div style="font-size:10px;color:#7a9ab5;margin-top:2px">'+s.pct+'%</div></div></div>';
    });
    h+='</div>';
  }
  if(upF.filter(function(f){return ST.isCoach||f.athleteId===ST.user.id;}).length>0){
    h+=SH(L('Proximas Peleas','Upcoming Fights'),'&#129354;');
    h+='<div style="display:flex;flex-direction:column;gap:8px;margin-bottom:16px">';
    upF.filter(function(f){return ST.isCoach||f.athleteId===ST.user.id;}).slice(0,3).forEach(function(f){
      var a=ST.athletes.find(function(x){return x.id===f.athleteId;});
      var days=Math.ceil((new Date(f.date)-new Date())/86400000);
      h+='<div style="background:linear-gradient(135deg,#1a1a2e,#0f1e35);border-radius:10px;padding:12px 14px;border-left:3px solid #D4A017;display:flex;justify-content:space-between;align-items:center">';
      h+='<div><div style="font-weight:700;font-size:15px;color:#fff">'+xe(a?a.name:'--')+' '+l.vs+' '+xe(f.opponent)+'</div>';
      h+='<div style="font-size:11px;color:#D4A017;font-family:Barlow">'+xe(f.event||'')+' -- '+fD(f.date)+'</div></div>';
      h+='<div style="background:#D4A017;color:#070d1a;border-radius:8px;padding:4px 10px;font-weight:800;font-size:20px">'+days+'d</div></div>';
    });
    h+='</div>';
  }
  if(recF.length>0){
    h+=SH(L('Ultimas Peleas','Recent Fights'),'&#127942;');
    h+='<div style="display:flex;flex-direction:column;gap:6px;margin-bottom:16px">';
    recF.forEach(function(f){
      var a=ST.athletes.find(function(x){return x.id===f.athleteId;});
      var iW=f.result==='Victoria'||f.result==='Win';var iL=f.result==='Derrota'||f.result==='Loss';
      var c=iW?'#1a8f4c':iL?'#c0392b':'#7a9ab5';
      h+='<div class="card" style="display:flex;align-items:center;gap:10px;padding:10px 14px"><div style="width:8px;height:8px;border-radius:50%;background:'+c+';flex-shrink:0"></div><div style="flex:1;font-size:14px"><span style="color:#fff">'+xe(a?a.name:'--')+'</span><span style="color:#7a9ab5"> vs '+xe(f.opponent)+'</span></div><div style="font-weight:700;font-size:13px;color:'+c+'">'+xe(f.result||'--').toUpperCase()+'</div></div>';
    });
    h+='</div>';
  }
  if(ST.isCoach){
    h+=SH(L('Acciones Rapidas','Quick Actions'),'&#9889;');
    h+='<div class="g2">';
    [{l:L('Agregar Atleta','Add Athlete'),i:'&#10133;',c:'#1a4a7a',a:'openM("addAthlete")'},{l:L('Registrar Pelea','Log Fight'),i:'&#129354;',c:'#8b1a1a',a:'openM("addFight")'},{l:L('Ver Atletas','Athletes'),i:'&#128101;',c:'#1a6b3c',a:'goTab("athletes")'},{l:L('Academia','Academy'),i:'&#127891;',c:'#5b2c8d',a:'goTab("academy")'}].forEach(function(x){
      h+='<button onclick="'+x.a+'" style="background:'+x.c+';border:none;color:#fff;border-radius:10px;padding:14px 10px;font-weight:700;font-size:12px;letter-spacing:1px;display:flex;align-items:center;gap:8px"><span style="font-size:16px">'+x.i+'</span>'+x.l.toUpperCase()+'</button>';
    });
    h+='</div>';
  } else {
    h+='<div style="display:flex;flex-direction:column;gap:8px">';
    h+='<button onclick="goTab(\'training\')" class="btn bg">'+L('VER MI ENTRENAMIENTO','VIEW MY TRAINING')+' &#128203;</button>';
    h+='<button onclick="openNotes()" class="btn bd">'+L('MIS NOTAS Y PREGUNTAS','MY NOTES & QUESTIONS')+' &#128172;</button>';
    h+='</div>';
  }
  return h;
}

// ═══ ATHLETES ══════════════════════════════════════════════════════════════
function rAthletes(){
  if(!ST.isCoach)return '<div style="padding:40px;text-align:center;color:#7a9ab5;font-family:Barlow">'+L('Solo para el Coach','Coach access only')+'</div>';
  var q=(document.getElementById('ath-srch')||{}).value||'';
  var list=ST.athletes.filter(function(a){return a.name.toLowerCase().indexOf(q.toLowerCase())>=0;});
  var h='<div style="display:flex;gap:8px;margin-bottom:12px"><input id="ath-srch" class="inp" placeholder="'+xe(L('Buscar...','Search...'))+'" value="'+xe(q)+'" oninput="renderTab(\'athletes\')" style="flex:1"><button onclick="openM(\'addAthlete\')" style="background:#D4A017;border:none;color:#070d1a;border-radius:8px;padding:10px 16px;font-weight:900;font-size:20px;cursor:pointer">+</button></div>';
  h+='<div style="display:flex;flex-direction:column;gap:10px">';
  list.forEach(function(a){
    var msgs=ld('cba_m_'+a.id,[]);
    var unread=msgs.filter(function(m){return m.type==='question'&&!m.read;}).length;
    h+='<div class="card" style="display:flex;gap:12px;align-items:center;cursor:pointer" onclick="openAth(\''+a.id+'\')">';
    h+=avH(a.name,52);
    h+='<div style="flex:1;min-width:0"><div style="font-weight:800;font-size:17px;color:#fff">'+xe(a.name)+'</div>';
    h+='<div style="display:flex;align-items:center;gap:6px;margin-top:2px;flex-wrap:wrap"><span style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+age(a.dob)+' '+tl().yrs+'</span><span style="color:#1e3050">-</span><span style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+(a.weight||'--')+' lb</span><span style="color:#1e3050">-</span>'+sdot(a.status||tl().sts[0])+'</div>';
    h+='<div style="margin-top:6px;display:flex;align-items:center;gap:8px">'+bdg(a.phase,a.week,true)+(unread>0?'<span style="background:#c0392b;color:#fff;border-radius:10px;padding:1px 7px;font-size:10px;font-weight:700">'+unread+' msg</span>':'')+'</div></div>';
    h+='<div style="text-align:right"><div style="font-size:11px;color:#D4A017;font-weight:700">'+(a.category||'--')+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow;margin-top:2px">'+(a.group||'--')+'</div><div style="font-size:12px;color:#fff;margin-top:4px"><span style="color:#1a8f4c">'+(a.wins||0)+'W</span> <span style="color:#c0392b">'+(a.losses||0)+'L</span> <span style="color:#7a9ab5">'+(a.draws||0)+'D</span></div></div></div>';
  });
  h+='</div>';
  return h;
}

// ═══ TRAINING ══════════════════════════════════════════════════════════════
function rTraining(){
  var l=tl();
  var active=ST.athletes.filter(function(a){return a.status==='Activo'||a.status==='Active';});
  var athId=ST.isCoach?(ST.trainPick||(active[0]&&active[0].id)):ST.user&&ST.user.id;
  var ath=ST.athletes.find(function(a){return a.id===athId;})||active[0];
  if(!ath)return EC(l.noActive);
  var day=ST.trainDay!==null&&ST.trainDay!==undefined?ST.trainDay:new Date().getDay();
  var grp=ath.group||'Mayores 16';
  var s=getSess(ath.phase,ath.week,day,grp);
  var tm=getSess(ath.phase,ath.week,(day+1)%7,grp);
  var maxW=WP[ath.phase]?Object.keys(WP[ath.phase]).length:4;
  var prog=Math.round((ath.week/maxW)*100);
  var dl=[1,2,3,4,5,6,0].map(function(d){var i=d===0?6:d-1;return l.days[i];});
  var h='';
  if(ST.isCoach){
    h+='<select class="inp" onchange="ST.trainPick=this.value;renderTab(\'training\')" style="margin-bottom:12px;border-color:#D4A017">';
    active.forEach(function(a){h+='<option value="'+a.id+'"'+(a.id===ath.id?' selected':'')+'>'+xe(a.name)+'</option>';});
    h+='</select>';
  }
  h+='<div class="card" style="margin-bottom:12px"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"><div><div style="font-weight:800;font-size:18px;color:#fff">'+l.pn(ath.phase)+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(l.pf[ath.phase])+'</div></div><div style="background:'+(PC[ath.phase]||PC[1])+';border-radius:8px;padding:6px 12px;font-weight:800;font-size:16px;color:#fff">'+l.wn(ath.week)+'</div></div>';
  h+='<div class="prog"><div class="progf" style="width:'+prog+'%"></div></div>';
  h+='<div style="display:flex;justify-content:space-between;margin-top:4px"><span style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+l.week+' '+ath.week+' '+l.of+' '+maxW+'</span><span style="font-size:10px;color:#D4A017;font-family:Barlow;font-weight:600">'+prog+'% '+l.done+'</span></div></div>';
  h+='<div style="display:flex;gap:4px;margin-bottom:12px">';
  [1,2,3,4,5,6,0].forEach(function(d,i){var on=day===d;h+='<button onclick="ST.trainDay='+d+';renderTab(\'training\')" style="flex:1;background:'+(on?'#D4A017':'#0f1e35')+';color:'+(on?'#070d1a':'#7a9ab5')+';border:none;border-radius:6px;padding:8px 2px;font-weight:700;font-size:10px;cursor:pointer">'+dl[i]+'</button>';});
  h+='</div>';
  h+=SH(l.today,'&#128203;');
  h+=sCard(s,ath.phase,ath.week,'s-today',true);
  h+=SH(l.tomorrow,'&#128302;');
  h+=sCard(tm,ath.phase,ath.week,'s-tom',false);
  if(ST.isCoach)h+='<button onclick="advAth(\''+ath.id+'\')" class="btn bgr" style="margin-top:8px">'+l.advance+' &#9654;</button>';
  return h;
}

// ═══ FIGHTS ════════════════════════════════════════════════════════════════
function rFights(){
  var l=tl();
  var fights=ST.isCoach?ST.fights:ST.fights.filter(function(f){return f.athleteId===ST.user.id;});
  var w=fights.filter(function(f){return f.result==='Victoria'||f.result==='Win';}).length;
  var lo=fights.filter(function(f){return f.result==='Derrota'||f.result==='Loss';}).length;
  var d=fights.filter(function(f){return f.result==='Empate'||f.result==='Draw';}).length;
  var sorted=[].concat(fights).sort(function(a,b){return new Date(b.date||0)-new Date(a.date||0);});
  var h='<div class="card" style="border-color:#D4A017;text-align:center;margin-bottom:16px;background:linear-gradient(135deg,#0a1628,#162540)">';
  h+='<div style="display:flex;justify-content:center;gap:20px">';
  [[w,l.wins,'#1a8f4c'],[lo,l.losses,'#c0392b'],[d,l.draws,'#7a9ab5']].forEach(function(x){h+='<div><div style="font-size:42px;font-weight:900;color:'+x[2]+';line-height:1">'+x[0]+'</div><div style="font-size:10px;color:#7a9ab5;letter-spacing:1px">'+xe(x[1]).toUpperCase()+'</div></div>';});
  h+='</div></div>';
  if(ST.isCoach)h+='<button class="btn bg" onclick="openM(\'addFight\')" style="margin-bottom:16px">'+l.addFight.toUpperCase()+'</button>';
  if(sorted.length===0){h+=EC(l.noFights);}
  else{
    h+='<div style="display:flex;flex-direction:column;gap:10px">';
    sorted.forEach(function(f){
      var a=ST.athletes.find(function(x){return x.id===f.athleteId;});
      var iW=f.result==='Victoria'||f.result==='Win';var iL=f.result==='Derrota'||f.result==='Loss';
      var c=iW?'#1a8f4c':iL?'#c0392b':'#7a9ab5';
      var up=f.date&&new Date(f.date)>=new Date();
      h+='<div class="card" style="border-left:4px solid '+(up?'#D4A017':c)+'">';
      h+='<div style="display:flex;justify-content:space-between;align-items:flex-start"><div style="flex:1"><div style="font-weight:800;font-size:17px;color:#fff">'+xe(a?a.name:'--')+'</div>';
      h+='<div style="font-size:13px;color:#7a9ab5;font-family:Barlow">vs <span style="color:#fff">'+xe(f.opponent)+'</span></div>';
      h+='<div style="display:flex;gap:8px;margin-top:4px;flex-wrap:wrap"><span style="font-size:11px;color:#D4A017;font-family:Barlow">'+fD(f.date)+'</span>'+(f.wc?'<span style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(f.wc)+'</span>':'')+(f.event?'<span style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(f.event)+'</span>':'')+'</div></div>';
      h+='<div style="background:'+(up?'#1a3a0a':c)+';border-radius:8px;padding:6px 12px;font-weight:800;font-size:12px;color:#fff">'+(up?l.upLbl.toUpperCase():xe(f.result||'--').toUpperCase())+'</div></div>';
      if(f.notes)h+='<div style="font-size:11px;color:#7a9ab5;font-family:Barlow;margin-top:8px;border-top:1px solid #1e3050;padding-top:8px">'+xe(f.notes)+'</div>';
      h+='</div>';
    });
    h+='</div>';
  }
  return h;
}

// ═══ TACTICS ═══════════════════════════════════════════════════════════════
function rTactics(){
  var l=tl();
  var h=SH(l.phases,'&#128202;');
  [1,2,3,4,5].forEach(function(p){
    var pc=PC[p],isO=ST.openPhase===p;
    var weeks=WP[p]?Object.keys(WP[p]).map(Number):[];
    h+='<div style="margin-bottom:10px">';
    h+='<button onclick="ST.openPhase=ST.openPhase==='+p+'?null:'+p+';ST.openWeek=null;ST.openDay=null;renderTab(\'tactics\')" style="width:100%;background:'+pc+';border:none;border-radius:'+(isO?'12px 12px 0 0':'12px')+';padding:14px 16px;display:flex;justify-content:space-between;align-items:center;cursor:pointer">';
    h+='<div style="text-align:left"><div style="font-weight:800;font-size:18px;color:#fff">'+l.pn(p)+'</div>';
    h+='<div style="font-size:12px;color:rgba(255,255,255,.7);font-family:Barlow">'+xe(l.pf[p])+(p!==5?' -- '+[0,12,10,8,4,0][p]+' '+L('semanas','weeks'):'')+'</div></div>';
    h+='<span style="color:#fff;font-size:20px">'+(isO?'&#9650;':'&#9660;')+'</span></button>';
    if(isO){
      h+='<div style="background:#0a1628;border-radius:0 0 12px 12px;border:1px solid '+pc+';border-top:none">';
      if(weeks.length===0){h+='<div style="padding:14px;color:#7a9ab5;font-size:12px;font-family:Barlow">'+L('Mantenimiento indefinido -- 3 dias/semana','Indefinite maintenance -- 3 days/week')+'</div>';}
      else weeks.forEach(function(w){
        var wd=WP[p][w],wk=p+'-'+w,isOW=ST.openWeek===wk;
        h+='<div style="border-bottom:1px solid #0f1e35">';
        h+='<button onclick="ST.openWeek=ST.openWeek===\''+wk+'\'?null:\''+wk+'\';ST.openDay=null;renderTab(\'tactics\')" style="width:100%;background:none;border:none;padding:11px 14px;display:flex;justify-content:space-between;align-items:center;text-align:left;cursor:pointer">';
        h+='<div style="display:flex;align-items:center;gap:10px"><div style="background:'+pc+';border-radius:4px;padding:2px 8px;font-weight:700;font-size:13px;color:#fff;flex-shrink:0">'+l.wLabel+w+'</div>';
        h+='<div><div style="font-size:12px;color:#fff;font-family:Barlow;font-weight:600">'+xe(L(wd.es,wd.en))+'</div>';
        h+='<div style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(L(wd.re,wd.rn))+' -- '+wd.p+'%</div></div></div>';
        h+='<span style="color:#D4A017;font-size:12px">'+(isOW?'&#9650;':'&#9660;')+'</span></button>';
        if(isOW){
          h+='<div style="background:#070d1a;padding:8px 14px 12px">';
          [1,2,3,4,5].forEach(function(d){
            var dk=p+'-'+w+'-'+d,isOD=ST.openDay===dk;
            var s=getSess(p,w,d,'Mayores 16'),di=d-1;
            h+='<div style="margin-bottom:6px">';
            h+='<button onclick="ST.openDay=ST.openDay===\''+dk+'\'?null:\''+dk+'\';renderTab(\'tactics\')" style="width:100%;background:#0f1e35;border:1px solid '+(isOD?s.pc:'#1e3050')+';border-radius:'+(isOD?'8px 8px 0 0':'8px')+';padding:8px 12px;display:flex;justify-content:space-between;align-items:center;text-align:left;cursor:pointer">';
            h+='<div style="display:flex;align-items:center;gap:10px"><div style="background:'+s.pc+';border-radius:4px;padding:2px 8px;font-weight:700;font-size:12px;color:#fff;flex-shrink:0">'+l.days[di]+'</div>';
            h+='<div><div style="font-size:12px;color:#fff;font-family:Barlow;font-weight:600">'+xe(s.title)+'</div>';
            if(s.type!=='rest'&&s.el)h+='<div style="font-size:10px;color:#D4A017;font-family:Barlow">'+xe(s.el)+'</div>';
            h+='</div></div>';
            h+='<div style="display:flex;align-items:center;gap:6px">'+(s.type!=='rest'?'<span style="font-size:10px;color:#7a9ab5;font-family:Barlow">'+s.dur+' min</span>':'')+'<span style="color:#D4A017;font-size:12px">'+(isOD?'&#9650;':'&#9660;')+'</span></div></button>';
            if(isOD&&s.type!=='rest'&&s.blk.length>0){
              h+='<div style="background:#060c18;border:1px solid '+s.pc+';border-top:none;border-radius:0 0 8px 8px">';
              s.blk.forEach(function(b,i){
                h+='<div style="display:flex;align-items:flex-start;gap:10px;padding:7px 12px;'+(i>0?'border-top:1px solid #0a1020':'')+';background:'+(i%2===0?'#080e1e':'transparent')+'">';
                h+='<div style="width:42px;text-align:right;font-size:12px;color:#D4A017;font-weight:700;flex-shrink:0;padding-top:2px">'+xe(b.t)+'</div>';
                h+='<div style="flex:1"><div style="font-weight:700;font-size:12px;color:#fff">'+xe(b.n)+'</div><div style="font-size:10px;color:#7a9ab5;font-family:Barlow;line-height:1.3">'+xe(b.d)+'</div></div></div>';
              });
              var ph=getPhys(p,w);
              if(ph&&ph.length>0){
                h+='<div style="padding:10px 12px;background:#0a1628;border-top:1px solid #D4A017">';
                h+='<div style="font-size:10px;color:#D4A017;font-weight:800;letter-spacing:1px;margin-bottom:6px">&#128170; '+l.fisico+'</div>';
                ph.forEach(function(ex,i){h+='<div style="display:flex;align-items:flex-start;gap:6px;padding:4px 0;border-bottom:1px solid #0a1020"><span style="background:#D4A017;color:#070d1a;border-radius:3px;padding:1px 5px;font-size:10px;font-weight:800;flex-shrink:0">'+(i+1)+'</span><div><div style="font-size:11px;color:#fff;font-family:Barlow;font-weight:600">'+xe(ex[0])+'</div><div style="font-size:10px;color:#D4A017;font-family:Barlow">'+xe(ex[1])+'</div></div></div>';});
                h+='</div>';
              }
              h+='<div style="padding:6px 12px;background:#0f1e35;display:flex;justify-content:space-between"><span style="font-size:12px;color:#7a9ab5;font-weight:700">TOTAL</span><span style="font-size:14px;color:#D4A017;font-weight:800">'+s.dur+' min</span></div>';
              h+='</div>';
            }
            h+='</div>';
          });
          h+='</div>';
        }
        h+='</div>';
      });
      h+='</div>';
    }
    h+='</div>';
  });
  h+=SH(l.styles,'&#129354;');
  STYLES.forEach(function(st,i){
    var sd=st[ST.lang==='es'?'es':'en'],isO=ST.openStyle===i;
    h+='<div style="background:#0f1e35;border-left:4px solid '+st.c+';border-radius:10px;margin-bottom:8px;overflow:hidden">';
    h+='<div onclick="ST.openStyle=ST.openStyle==='+i+'?null:'+i+';renderTab(\'tactics\')" style="padding:12px 14px;display:flex;justify-content:space-between;align-items:center;cursor:pointer">';
    h+='<div style="flex:1"><div style="font-weight:800;font-size:15px;color:#fff">'+xe(sd.n)+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(sd.d)+'</div></div>';
    h+='<span style="color:#D4A017;font-size:14px">'+(isO?'&#9650;':'&#9660;')+'</span></div>';
    if(isO){
      h+='<div style="padding:0 14px 14px">';
      h+='<div style="background:#0a1628;border-radius:8px;padding:10px;margin-bottom:8px"><div style="font-size:10px;color:#c0392b;font-weight:700;margin-bottom:4px">&#9888; '+l.danger+'</div><div style="font-size:12px;color:#fff;font-family:Barlow">'+xe(sd.prob)+'</div></div>';
      h+='<div style="background:#0a1628;border-radius:8px;padding:10px;margin-bottom:8px"><div style="font-size:10px;color:#D4A017;font-weight:700;margin-bottom:4px">&#128065; '+l.tell+'</div><div style="font-size:12px;color:#fff;font-family:Barlow">'+xe(sd.tell)+'</div></div>';
      h+='<div class="g2" style="margin-bottom:8px">';
      h+='<div style="background:#0f2e1a;border:1px solid #1a6b3c;border-radius:8px;padding:10px"><div style="font-size:10px;color:#1a8f4c;font-weight:700;margin-bottom:4px">'+l.planA+'</div><div style="font-size:11px;color:#fff;font-family:Barlow;line-height:1.4">'+xe(sd.pA)+'</div></div>';
      h+='<div style="background:#2e0f0f;border:1px solid #8b1a1a;border-radius:8px;padding:10px"><div style="font-size:10px;color:#c0392b;font-weight:700;margin-bottom:4px">'+l.planB+'</div><div style="font-size:11px;color:#fff;font-family:Barlow;line-height:1.4">'+xe(sd.pB)+'</div></div>';
      h+='</div>';
      h+='<div style="background:#0a1628;border-radius:8px;padding:10px;margin-bottom:8px"><div style="font-size:10px;color:#D4A017;font-weight:700;margin-bottom:8px">&#127919; '+l.pts3+'</div>';
      sd.pts.forEach(function(p,j){h+='<div style="display:flex;align-items:flex-start;gap:8px;margin-bottom:6px"><div style="background:'+st.c+';color:#fff;border-radius:50%;width:18px;height:18px;display:flex;align-items:center;justify-content:center;font-size:10px;font-weight:800;flex-shrink:0;margin-top:1px">'+(j+1)+'</div><div style="font-size:11px;color:#fff;font-family:Barlow;line-height:1.4">'+xe(p)+'</div></div>';});
      h+='</div>';
      h+='<div style="background:#0a1628;border-radius:8px;padding:10px"><div style="font-size:10px;color:#7a9ab5;font-weight:700;margin-bottom:8px">&#9201; '+l.rxr+'</div>';
      [[L('Asalto 1','Round 1'),sd.r1],[L('Asalto 2','Round 2'),sd.r2],[L('Asalto 3','Round 3'),sd.r3]].forEach(function(x){h+='<div style="margin-bottom:8px"><div style="font-size:10px;color:#D4A017;font-weight:700">'+xe(x[0])+'</div><div style="font-size:11px;color:#fff;font-family:Barlow">'+xe(x[1])+'</div></div>';});
      h+='</div></div>';
    }
    h+='</div>';
  });
  return h;
}

// ═══ ACADEMY ═══════════════════════════════════════════════════════════════
function rAcademy(){
  var l=tl();
  var h='<div class="card" style="border-color:#D4A017;background:linear-gradient(135deg,#0a1628,#162540);margin-bottom:16px">';
  h+='<div style="font-size:11px;color:#D4A017;letter-spacing:2px;margin-bottom:12px;text-align:center">'+L('CUBAN BOXING -- PLATAFORMA DE ALTO RENDIMIENTO','CUBAN BOXING -- HIGH PERFORMANCE PLATFORM')+'</div>';
  var plans=[
    {badge:L('ATLETA','ATHLETE'),price:L('Gratis para atletas Nemea','Free for Nemea athletes'),color:'#1a4a7a',
     features:[L('Entreno diario personalizado','Daily personalized training'),L('Protocolo fisico por fase','Physical protocol per phase'),L('Notas y comunicacion con Coach','Notes and Coach communication')]},
    {badge:'PRO',price:'$19.99-$39.99 / '+L('fase','phase'),color:'#1a6b3c',soon:true,
     features:[L('Acceso por fase -- paga solo lo que usas','Access by phase -- pay only what you use'),L('Fisico detallado dia a dia','Detailed daily physical'),L('Plan tactico completo','Complete tactical plan')]},
    {badge:L('CERTIFICACION COACH','COACH CERTIFICATION'),price:'$699 '+L('completo','complete')+' / $149/'+L('mes','mo'),color:'#5b2c8d',soon:true,
     features:[L('6 modulos con evaluaciones','6 modules with evaluations'),L('Diploma oficial Sagarra','Official Sagarra diploma'),L('Acceso con codigo personalizado','Access with personalized code')]}
  ];
  plans.forEach(function(p){
    h+='<div style="background:'+p.color+';border-radius:10px;padding:12px;margin-bottom:8px;position:relative">';
    if(p.soon)h+='<div style="position:absolute;top:-8px;right:10px;background:#D4A017;color:#070d1a;border-radius:10px;padding:2px 10px;font-size:10px;font-weight:800">'+l.soon+'</div>';
    h+='<div style="display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:8px"><div style="font-weight:900;font-size:16px;color:#fff">'+xe(p.badge)+'</div><div style="font-size:11px;color:rgba(255,255,255,.8);font-family:Barlow;text-align:right">'+xe(p.price)+'</div></div>';
    p.features.forEach(function(f){h+='<div style="display:flex;align-items:center;gap:6px;margin-bottom:4px"><span style="color:#fff;font-size:11px">&#10003;</span><span style="font-size:11px;color:rgba(255,255,255,.85);font-family:Barlow">'+xe(f)+'</span></div>';});
    h+='</div>';
  });
  h+='</div>';
  h+=SH(l.codeTitle,'&#128273;');
  h+='<div class="card" style="margin-bottom:16px">';
  h+='<div style="font-size:12px;color:#7a9ab5;font-family:Barlow;margin-bottom:10px">'+xe(l.enterCode)+'</div>';
  h+='<div style="display:flex;gap:8px"><input id="code-inp" class="inp" placeholder="FASE1-CBA" style="flex:1;text-transform:uppercase"><button onclick="tryCode()" class="btn bp" style="width:auto;padding:10px 16px;font-size:13px">'+l.apply+'</button></div>';
  h+='<div id="code-msg" style="font-size:12px;margin-top:8px;font-family:Barlow;min-height:16px"></div>';
  if(unlocked.length>0)h+='<div style="margin-top:8px;font-size:11px;color:#1a8f4c;font-family:Barlow">'+l.unlocked+' '+unlocked.join(', ')+'</div>';
  h+='</div>';
  h+=SH(l.acaTitle,'&#127891;');
  h+='<div style="background:#0a1628;border:1px solid #5b2c8d;border-radius:12px;padding:14px;margin-bottom:12px">';
  h+='<div style="font-size:12px;color:#D4A017;font-weight:700;margin-bottom:4px">'+l.acaSub+'</div>';
  h+='<div style="font-size:11px;color:#7a9ab5;font-family:Barlow;margin-bottom:8px">'+L('Conviertete en coach profesional certificado -- espanol e ingles','Become a certified professional coach -- Spanish and English')+'</div>';
  h+='<div style="font-size:11px;color:#fff;font-family:Barlow">'+L('Total: $699 unico o $149/mes x 5 meses','Total: $699 one-time or $149/mo x 5 months')+'</div></div>';
  ACADEMY.forEach(function(mod){
    var sd=mod[ST.lang==='es'?'es':'en'];
    var isU=unlocked.indexOf(mod.id)>=0||ST.isCoach;
    h+='<div class="card" style="border-left:4px solid '+mod.color+';margin-bottom:8px;position:relative">';
    if(!isU)h+='<div style="position:absolute;top:10px;right:14px;font-size:20px">&#128274;</div>';
    h+='<div style="display:flex;align-items:flex-start;gap:12px">';
    h+='<div style="font-size:28px;flex-shrink:0">'+mod.icon+'</div>';
    h+='<div style="flex:1"><div style="font-weight:800;font-size:15px;color:#fff;margin-bottom:2px">'+xe(sd.n)+'</div>';
    h+='<div style="font-size:11px;color:#7a9ab5;font-family:Barlow;margin-bottom:6px">'+xe(sd.d)+'</div>';
    h+='<div style="font-size:12px;color:#D4A017;font-weight:700">'+(mod.id==='m6'?L('Incluye examen + diploma oficial','Includes exam + official diploma'):mod.price+' / '+l.priceSingle)+'</div>';
    if(isU)h+='<div style="background:#0a1628;border-radius:6px;padding:8px;margin-top:8px"><div style="font-size:11px;color:#fff;font-family:Barlow;line-height:1.5">'+xe(sd.content)+'</div></div>';
    else h+='<div style="margin-top:6px;font-size:11px;color:#4a6a8a;font-family:Barlow">'+l.wrongCode.split('.')[1].trim()+'</div>';
    h+='</div></div></div>';
  });
  return h;
}
function tryCode(){
  var inp=document.getElementById('code-inp'),msg=document.getElementById('code-msg');
  if(!inp||!msg)return;
  var code=(inp.value||'').toUpperCase().trim();
  var map={'FASE1-CBA':['m1'],'FASE2-CBA':['m2'],'FASE3-CBA':['m3'],'FASE4-CBA':['m4'],'TACTICS-CBA':['m4'],'COACH-CBA':['m1','m2','m3','m4','m5'],'PRO-CBA':['m1','m2','m3','m4','m5','m6'],'ACADEMY-CBA':['m1','m2','m3','m4','m5','m6']};
  if(map[code]){
    map[code].forEach(function(id){if(unlocked.indexOf(id)<0)unlocked.push(id);});
    sv('cba_unlocked',unlocked);
    msg.style.color='#1a8f4c';msg.textContent=L('Acceso desbloqueado!','Access unlocked!');
    renderTab('academy');
  } else {msg.style.color='#c0392b';msg.textContent=tl().wrongCode;}
}

// ═══ NOTES ═════════════════════════════════════════════════════════════════
function openNotes(){
  if(!ST.user)return;
  var msgs=ld('cba_m_'+ST.user.id,[]);
  var today=new Date().toISOString().split('T')[0];
  var todayNote=msgs.find(function(m){return m.type==='note'&&m.date===today;});
  var l=tl();
  var h='<div style="font-size:18px;font-weight:800;color:#D4A017;margin-bottom:16px">'+l.myNotes+'</div>';
  if(todayNote)h+='<div class="card" style="margin-bottom:10px"><div style="font-size:13px;color:#fff;font-family:Barlow;white-space:pre-wrap">'+xe(todayNote.text)+'</div></div>';
  h+='<textarea id="note-txt" class="nota" rows="4" placeholder="'+xe(l.noNotes)+'">'+(todayNote?xe(todayNote.text):'')+'</textarea>';
  h+='<button onclick="saveNote()" class="btn bg" style="margin-top:8px">'+l.saveNote+'</button>';
  h+='<div style="font-size:14px;font-weight:800;color:#D4A017;margin:16px 0 8px">'+l.myQ+'</div>';
  h+='<textarea id="q-txt" class="nota" rows="3" placeholder="'+xe(L('Escribe tu pregunta para el Coach...','Write your question for the Coach...'))+'"></textarea>';
  h+='<button onclick="sendQ()" style="background:#1a4a7a;margin-top:8px;color:#fff;border:none;border-radius:10px;padding:13px;font-weight:800;font-size:14px;letter-spacing:1px;width:100%;cursor:pointer;font-family:Barlow Condensed,sans-serif">'+l.sendQ+'</button>';
  var replies=msgs.filter(function(m){return m.type==='reply';});
  if(replies.length>0){
    h+='<div style="font-size:13px;color:#D4A017;font-weight:700;margin:12px 0 8px">'+L('Respuesta del Coach','Coach Reply')+'</div>';
    replies.slice(-3).reverse().forEach(function(m){h+='<div style="background:#1a3a0a;border-radius:8px;padding:10px;margin-bottom:6px"><div style="font-size:12px;color:#fff;font-family:Barlow">'+xe(m.text)+'</div><div style="font-size:10px;color:#7a9ab5;margin-top:4px">'+fD(m.date)+'</div></div>';});
  }
  document.getElementById('modal-wrap').innerHTML=MW(h);
}
function saveNote(){
  if(!ST.user)return;
  var txt=document.getElementById('note-txt');
  if(!txt||!txt.value.trim())return;
  var msgs=ld('cba_m_'+ST.user.id,[]);
  var today=new Date().toISOString().split('T')[0];
  msgs=msgs.filter(function(m){return!(m.type==='note'&&m.date===today);});
  msgs.push({type:'note',text:txt.value,date:today});
  sv('cba_m_'+ST.user.id,msgs);closeM();
}
function sendQ(){
  if(!ST.user)return;
  var txt=document.getElementById('q-txt');
  if(!txt||!txt.value.trim())return;
  var msgs=ld('cba_m_'+ST.user.id,[]);
  msgs.push({type:'question',text:txt.value,date:new Date().toISOString().split('T')[0],read:false});
  sv('cba_m_'+ST.user.id,msgs);
  window.open('https://wa.me/17027234009?text='+encodeURIComponent('Hola Coach Osvimer, soy '+ST.user.name+': '+txt.value),'_blank');
  closeM();
}

// ═══ ATHLETE DETAIL ════════════════════════════════════════════════════════
function openAth(id){
  var a=ST.athletes.find(function(x){return x.id===id;});
  if(!a)return;
  var maxW=WP[a.phase]?Object.keys(WP[a.phase]).length:4;
  var prog=Math.round((a.week/maxW)*100),l=tl();
  var grp=a.group||'Mayores 16';
  var tS=getSess(a.phase,a.week,new Date().getDay(),grp);
  var tmS=getSess(a.phase,a.week,(new Date().getDay()+1)%7,grp);
  var msgs=ld('cba_m_'+a.id,[]);
  var h='<div style="display:flex;gap:14px;align-items:center;margin-bottom:16px">'+avH(a.name,64);
  h+='<div style="flex:1"><div style="font-weight:900;font-size:22px;color:#fff">'+xe(a.name)+'</div>';
  h+='<div style="font-size:12px;color:#7a9ab5;font-family:Barlow">'+age(a.dob)+' '+l.yrs+' -- '+(a.weight||'--')+' lb</div>'+sdot(a.status||l.sts[0])+'</div>';
  h+='<button onclick="openM(\'editAth\',\''+a.id+'\')" style="background:#1e3050;border:none;color:#D4A017;border-radius:8px;padding:8px 12px;font-weight:700;font-size:12px;cursor:pointer">'+l.editBtn+'</button></div>';
  h+='<div class="g3" style="margin-bottom:14px">';
  [[a.wins||0,'#1a8f4c',l.wins],[a.losses||0,'#c0392b',l.losses],[a.draws||0,'#7a9ab5',l.draws]].forEach(function(x){h+='<div class="card" style="text-align:center"><div style="font-size:28px;font-weight:900;color:'+x[1]+'">'+x[0]+'</div><div style="font-size:9px;color:#7a9ab5;letter-spacing:1px">'+xe(x[2]).toUpperCase()+'</div></div>';});
  h+='</div>';
  h+='<div class="card" style="margin-bottom:12px"><div style="font-size:12px;color:#D4A017;letter-spacing:1px;margin-bottom:8px">INFO</div>';
  [['Nacimiento',fD(a.dob)],['Categoria',a.category||'--'],['Grupo',a.group||'--'],['Peso',(a.weight||'--')+' lb'],['Status',a.status||'--'],['PIN',a.pin||'--'],['Notas',a.notes||'--']].forEach(function(x){h+='<div style="display:flex;justify-content:space-between;border-bottom:1px solid #1e3050;padding:5px 0"><span style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(x[0])+'</span><span style="font-size:11px;color:#fff;font-family:Barlow;text-align:right;max-width:60%">'+xe(x[1])+'</span></div>';});
  h+='</div>';
  h+='<div class="card" style="margin-bottom:12px"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"><div style="font-size:12px;color:#D4A017;letter-spacing:1px">'+L('FASE ACTUAL','CURRENT PHASE')+'</div><button onclick="advAth(\''+a.id+'\')" class="btn bgr" style="width:auto;padding:4px 10px;font-size:11px">'+l.advance+' &#9654;</button></div>';
  h+=bdg(a.phase,a.week,false);
  h+='<div class="prog" style="margin-top:8px"><div class="progf" style="width:'+prog+'%"></div></div>';
  h+='<div style="font-size:10px;color:#7a9ab5;margin-top:4px;font-family:Barlow">'+l.week+' '+a.week+' '+l.of+' '+maxW+' -- '+prog+'%</div></div>';
  h+='<div style="font-size:12px;color:#D4A017;letter-spacing:1px;margin-bottom:6px">'+l.today.toUpperCase()+' -- '+xe(tS.title).toUpperCase()+'</div>';
  h+='<div class="card" style="margin-bottom:8px"><div style="font-size:12px;color:#fff;font-family:Barlow;font-weight:600">'+xe(tS.el||tS.title)+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(tS.ri)+'</div></div>';
  h+='<div style="font-size:12px;color:#7a9ab5;letter-spacing:1px;margin-bottom:6px">'+l.tomorrow.toUpperCase()+'</div>';
  h+='<div class="card" style="margin-bottom:12px"><div style="font-size:12px;color:#fff;font-family:Barlow;font-weight:600">'+xe(tmS.el||tmS.title)+'</div><div style="font-size:11px;color:#7a9ab5;font-family:Barlow">'+xe(tmS.title)+'</div></div>';
  var qs=msgs.filter(function(m){return m.type==='question';});
  var notes=msgs.filter(function(m){return m.type==='note';});
  if(qs.length>0||notes.length>0){
    h+='<div style="font-size:12px;color:#D4A017;letter-spacing:1px;margin-bottom:8px">&#128172; '+L('MENSAJES','MESSAGES')+'</div>';
    if(notes.length>0)h+='<div class="card" style="margin-bottom:8px"><div style="font-size:10px;color:#7a9ab5;font-family:Barlow;margin-bottom:4px">'+L('Nota de hoy:','Today note:')+'</div><div style="font-size:12px;color:#fff;font-family:Barlow;white-space:pre-wrap">'+xe(notes[notes.length-1].text)+'</div></div>';
    if(qs.length>0){
      h+='<div class="card" style="margin-bottom:8px"><div style="font-size:10px;color:#c0392b;fo