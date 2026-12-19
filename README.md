<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<title>Колесо решений</title>
<meta name="claude:search" content="Мини-приложение для Telegram: колесо решений. Крутишь колесо и получаешь случайный вариант: что опубликовать, какой формат выбрать, чем заняться, да или нет. Можно создать своё колесо со своим списком. Тёмное стекло, синий и кислотно-зелёный акцент, семиконечная звезда. Похоже на рулетку и колесо фортуны.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap">
<style>
/* Раскладка: одна колонка, колесо по центру, главная кнопка внизу. Стиль сайта: тёмное стекло, синий и кислотно-зелёный. */
:root{
  --bg:#0d1119; --card:#161c29; --fg:#eef1f7; --muted:#9aa4b8; --line:#2a3347;
  --accent:#6382ff; --btn:#2b4bb5; --lime:#c6f432; --ink:#10141c;
  --gc:rgba(255,255,255,.06); --gc-line:rgba(255,255,255,.13); --gc-hi:rgba(255,255,255,.16); --gp:rgba(255,255,255,.08);
  --shadow:rgba(0,0,0,.45); --b1:rgba(43,75,181,.55); --b2:rgba(198,244,50,.13); --b3:rgba(99,130,255,.28);
  --font:'Inter',system-ui,-apple-system,'Segoe UI',Roboto,Arial,sans-serif;
  color-scheme:dark;
}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){
  --bg:#ebedf0; --card:#f7f8fa; --fg:#10141c; --muted:#566074; --line:#c9ced6; --accent:#2b4bb5;
  --gc:rgba(255,255,255,.55); --gc-line:rgba(255,255,255,.9); --gc-hi:rgba(255,255,255,.95); --gp:rgba(255,255,255,.65);
  --shadow:rgba(30,40,70,.22); --b1:rgba(43,75,181,.26); --b2:rgba(198,244,50,.5); --b3:rgba(99,130,255,.22); color-scheme:light}}
:root[data-theme="light"]{
  --bg:#ebedf0; --card:#f7f8fa; --fg:#10141c; --muted:#566074; --line:#c9ced6; --accent:#2b4bb5;
  --gc:rgba(255,255,255,.55); --gc-line:rgba(255,255,255,.9); --gc-hi:rgba(255,255,255,.95); --gp:rgba(255,255,255,.65);
  --shadow:rgba(30,40,70,.22); --b1:rgba(43,75,181,.26); --b2:rgba(198,244,50,.5); --b3:rgba(99,130,255,.22); color-scheme:light;
}
*{box-sizing:border-box}
[hidden]{display:none!important}
html,body{margin:0}
body{background:var(--bg);color:var(--fg);font-family:var(--font);-webkit-tap-highlight-color:transparent;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;background:
 radial-gradient(420px 420px at 6% 10%,var(--b1),transparent 70%),
 radial-gradient(380px 380px at 100% 46%,var(--b2),transparent 70%),
 radial-gradient(460px 460px at 12% 94%,var(--b3),transparent 70%)}
button,input,textarea{font:inherit;color:inherit}
.app{max-width:520px;margin:0 auto;min-height:100dvh;display:flex;flex-direction:column;
 padding-block:12px 0;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.top{display:flex;align-items:center;justify-content:space-between;gap:12px}
.brand{display:flex;align-items:center;gap:10px;min-width:0}
.logo{width:38px;height:38px;flex:none;color:var(--lime);animation:spin 40s linear infinite}
.logo svg{display:block;width:100%;height:100%}
.brand b{display:block;font-size:18px;font-weight:800;letter-spacing:-.02em}
.brand i{display:block;font-style:normal;font-size:13px;color:var(--muted)}
.ic-btn{width:44px;height:44px;border-radius:14px;border:1px solid var(--gc-line);background:var(--gc);display:grid;place-items:center;cursor:pointer;flex:none;
 -webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px);box-shadow:inset 0 1px 0 var(--gc-hi)}
.ic-btn svg{width:22px;height:22px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.tabs{display:flex;gap:8px;overflow-x:auto;scrollbar-width:none;margin:16px -16px 0;padding:2px 16px 6px;scroll-snap-type:x proximity;-webkit-overflow-scrolling:touch}
.tabs::-webkit-scrollbar{display:none}
.tab{flex:none;scroll-snap-align:start;min-height:44px;padding:10px 18px;border-radius:999px;border:0;background:var(--gp);box-shadow:inset 0 0 0 1px var(--gc-line);font-weight:700;font-size:15px;white-space:nowrap;cursor:pointer}
.tab[aria-selected="true"]{background:var(--btn);color:#fff;box-shadow:none}
main{flex:1;display:flex;flex-direction:column;min-height:0}
.screen{flex:1;display:flex;flex-direction:column}
.stage{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding-block:14px}
.wheel{position:relative;width:min(100%,344px);aspect-ratio:1}
.wheel canvas{display:block;width:100%;height:100%;filter:drop-shadow(0 18px 28px var(--shadow))}
.ptr{position:absolute;left:50%;top:-10px;width:40px;height:46px;transform:translateX(-50%);z-index:2;filter:drop-shadow(0 4px 6px var(--shadow))}
.hint{margin:0;text-align:center;color:var(--muted);font-size:16px;min-height:24px;max-width:30em}
.row{display:flex;align-items:center;justify-content:space-between;gap:12px;width:100%;flex-wrap:wrap}
.glass{background:var(--gc);border:1px solid var(--gc-line);border-radius:20px;-webkit-backdrop-filter:blur(14px) saturate(160%);backdrop-filter:blur(14px) saturate(160%);box-shadow:inset 0 1px 0 var(--gc-hi),0 12px 30px -20px var(--shadow)}
.opt{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:12px 16px;width:100%}
.opt b{display:block;font-size:16px;font-weight:700}
.opt span{display:block;font-size:13px;color:var(--muted)}
.sw{position:relative;width:52px;height:32px;flex:none}
.sw input{position:absolute;inset:0;opacity:0;margin:0;cursor:pointer;z-index:1}
.sw i{position:absolute;inset:0;border-radius:999px;background:var(--gp);box-shadow:inset 0 0 0 1px var(--gc-line);transition:background .2s}
.sw i::after{content:"";position:absolute;left:4px;top:4px;width:24px;height:24px;border-radius:50%;background:var(--fg);transition:transform .2s,background .2s}
.sw input:checked+i{background:var(--btn)}
.sw input:checked+i::after{transform:translateX(20px);background:var(--lime)}
.sw input:focus-visible+i{outline:3px solid var(--accent);outline-offset:3px}
.link{background:none;border:0;padding:8px 0;color:var(--accent);font-weight:700;font-size:15px;cursor:pointer;min-height:44px}
.dock{position:sticky;bottom:0;padding:14px 0 calc(14px + env(safe-area-inset-bottom,0px));display:grid;gap:10px}
.btn{min-height:60px;border-radius:18px;border:0;background:var(--btn);color:#fff;font-weight:800;font-size:20px;letter-spacing:.01em;cursor:pointer;box-shadow:0 14px 28px -14px var(--btn);transition:transform .12s,opacity .2s}
.btn:active{transform:scale(.98)}
.btn:disabled{opacity:.45;cursor:default}
.btn.ghost{background:var(--gc);color:var(--fg);box-shadow:inset 0 0 0 1px var(--gc-line);font-size:17px;min-height:52px}
.btn.lime{background:var(--lime);color:var(--ink);box-shadow:0 14px 28px -16px var(--lime)}
.btn.small{min-height:44px;font-size:15px;padding:0 16px;border-radius:14px}
h2{margin:18px 0 4px;font-size:28px;letter-spacing:-.03em;font-weight:800}
.lead{margin:0 0 16px;color:var(--muted);font-size:15px}
.list{display:grid;gap:12px;margin-bottom:16px}
.wcard{padding:16px;display:grid;gap:12px}
.wcard h3{margin:0;font-size:19px;font-weight:800;letter-spacing:-.01em;overflow-wrap:anywhere}
.wcard p{margin:0;color:var(--muted);font-size:14px;overflow-wrap:anywhere}
.wcard .acts{display:flex;flex-wrap:wrap;gap:8px}
.empty{padding:22px;text-align:center;display:grid;gap:8px;justify-items:center}
.empty .logo{animation:none;width:56px;height:56px}
.empty p{margin:0;color:var(--muted)}
label.f{display:block;margin:16px 0 8px;font-size:13px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
.inp{width:100%;border-radius:16px;border:1px solid var(--gc-line);background:var(--gp);padding:14px 16px;font-size:17px;outline:none}
.inp:focus{border-color:var(--accent);box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 30%,transparent)}
textarea.inp{min-height:190px;resize:vertical;line-height:1.5}
.note{margin:8px 0 0;font-size:14px;color:var(--muted)}
.note.err{color:#ff8a8a}
:root[data-theme="light"] .note.err{color:#c0392b}
.foot{margin:6px 0 10px;text-align:center;font-size:13px;color:var(--muted)}
.foot a{color:var(--accent);font-weight:700;text-decoration:none}
.sheet{position:fixed;inset:0;z-index:20;display:flex;align-items:flex-end;justify-content:center;background:rgba(5,8,14,.55);-webkit-backdrop-filter:blur(8px);backdrop-filter:blur(8px)}
.sheet[hidden]{display:none}
.panel{position:relative;overflow:hidden;width:min(100%,520px);margin:0 auto;border-radius:28px 28px 0 0;padding:28px max(20px,env(safe-area-inset-left,0px)) calc(20px + env(safe-area-inset-bottom,0px));background:var(--card);border:1px solid var(--gc-line);border-bottom:0;display:grid;gap:14px;text-align:center;animation:up .28s ease both}
.panel .star{position:absolute;right:-28px;top:-36px;width:100px;height:100px;color:var(--lime);opacity:.9;animation:spin 50s linear infinite;pointer-events:none}
.panel .star svg{display:block;width:100%;height:100%}
.panel>*:not(.star){position:relative}
.panel small{color:var(--muted);font-size:14px}
.res{margin:0;font-size:clamp(30px,9vw,44px);line-height:1.08;font-weight:800;letter-spacing:-.03em;overflow-wrap:anywhere;text-wrap:balance}
.pbtns{display:grid;gap:10px;margin-top:6px}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes up{from{transform:translateY(40px);opacity:0}to{transform:none;opacity:1}}
@media (prefers-reduced-motion:reduce){.logo,.panel .star{animation:none}.panel{animation:none}}
</style>
</head>
<body>
<div class="app" id="app">
  <header class="top">
    <div class="brand"><span class="logo" id="logo"></span><span><b>Колесо решений</b><i>для SMM и не только</i></span></div>
    <button class="ic-btn" id="themeBtn" type="button" aria-label="Сменить тему"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z"/></svg></button>
  </header>
  <nav class="tabs" id="tabs" role="tablist" aria-label="Колёса"></nav>
  <main>
    <section class="screen" id="sWheel">
      <div class="stage">
        <div class="wheel" id="wheelBox">
          <svg class="ptr" viewBox="0 0 40 46" aria-hidden="true"><path d="M20 44C18 44 16 42 14 38L4 14C2 8 6 3 12 3H28C34 3 38 8 36 14L26 38C24 42 22 44 20 44Z" fill="#c6f432" stroke="#10141c" stroke-width="3" stroke-linejoin="round"/></svg>
          <canvas id="cv" role="img" aria-label="Колесо"></canvas>
        </div>
        <p class="hint" id="hint" aria-live="polite"></p>
        <div class="opt glass" id="optBox">
          <div><b>Убирать выпавшее</b><span>Выпавший вариант исчезает с колеса</span></div>
          <span class="sw"><input type="checkbox" id="rm" aria-label="Убирать выпавшее"><i></i></span>
        </div>
        <div class="row"><button class="link" id="editCopy" type="button">Изменить варианты</button><span id="poolInfo" class="foot" style="margin:0"></span></div>
      </div>
      <div class="dock"><button class="btn" id="spin" type="button">Крутить</button><p class="foot">Сделала Марина Холина · <a href="https://t.me/mandarinkz_smm" target="_blank" rel="noopener">@mandarinkz_smm</a></p></div>
    </section>

    <section class="screen" id="sList" hidden>
      <h2>Мои колёса</h2>
      <p class="lead">Свои списки вариантов. Они сохраняются на этом устройстве.</p>
      <div class="list" id="list"></div>
      <div class="dock"><button class="btn" id="newWheel" type="button">Новое колесо</button></div>
    </section>

    <section class="screen" id="sEdit" hidden>
      <h2 id="editTitle">Новое колесо</h2>
      <label class="f" for="wname">Название</label>
      <input class="inp" id="wname" type="text" maxlength="40" placeholder="Например, «Куда пойти вечером»" autocomplete="off">
      <label class="f" for="wopts">Варианты, каждый с новой строки</label>
      <textarea class="inp" id="wopts" placeholder="Первый вариант&#10;Второй вариант&#10;Третий вариант" spellcheck="false"></textarea>
      <p class="note" id="cnt">Строка это сектор колеса. От 2 до 24 вариантов, можно вставить список целиком.</p>
      <div class="dock"><button class="btn" id="save" type="button" disabled>Сохранить и крутить</button><button class="btn ghost" id="cancel" type="button">Назад</button></div>
    </section>
  </main>
</div>

<div class="sheet" id="sheet" hidden>
  <div class="panel" role="dialog" aria-modal="true" aria-labelledby="resT">
    <span class="star" id="pstar"></span>
    <small id="resT">Колесо выбрало</small>
    <p class="res" id="res" aria-live="assertive"></p>
    <div class="pbtns">
      <button class="btn" id="again" type="button">Ещё раз</button>
      <button class="btn ghost" id="share" type="button">Поделиться</button>
      <button class="link" id="close" type="button">Закрыть</button>
    </div>
  </div>
</div>
<script>
(function(){
'use strict';
var $=function(s){return document.querySelector(s)};
var tg=null;
function initTg(){try{if(window.Telegram&&Telegram.WebApp&&!tg){tg=Telegram.WebApp;tg.ready();tg.expand();
  if(!stored.theme&&tg.colorScheme){document.documentElement.setAttribute('data-theme',tg.colorScheme)}
  syncTgColors();}}catch(e){}}
function syncTgColors(){try{if(!tg)return;var bg=getComputedStyle(document.documentElement).getPropertyValue('--bg').trim();if(tg.setHeaderColor)tg.setHeaderColor(bg);if(tg.setBackgroundColor)tg.setBackgroundColor(bg);if(tg.setBottomBarColor)tg.setBottomBarColor(bg)}catch(e){}}
function hap(kind,v){try{if(!tg||!tg.HapticFeedback)return;if(kind==='tick')tg.HapticFeedback.selectionChanged();else if(kind==='ok')tg.HapticFeedback.notificationOccurred('success');else tg.HapticFeedback.impactOccurred(v||'light')}catch(e){}}

/* хранилище */
var KEY='koleso:v1',stored={wheels:[],remove:false,theme:''};
try{var raw=localStorage.getItem(KEY);if(raw){var p=JSON.parse(raw);if(p&&typeof p==='object'){stored.wheels=Array.isArray(p.wheels)?p.wheels:[];stored.remove=!!p.remove;stored.theme=p.theme||''}}}catch(e){}
function save(){try{localStorage.setItem(KEY,JSON.stringify(stored))}catch(e){}}

/* звезда с тупыми лучами */
function starSvg(fill){var n=7,R=40,r=27,pts=[];for(var i=0;i<2*n;i++){var a=-Math.PI/2+i*Math.PI/n,rad=i%2?r:R;pts.push((50+rad*Math.cos(a)).toFixed(1)+','+(50+rad*Math.sin(a)).toFixed(1))}
 return '<svg viewBox="0 0 100 100" aria-hidden="true" focusable="false"><polygon points="'+pts.join(' ')+'" fill="currentColor" stroke="currentColor" stroke-width="9" stroke-linejoin="round"/></svg>'}
$('#logo').innerHTML=starSvg();$('#pstar').innerHTML=starSvg();

/* готовые колёса */
var PRESETS=[
 {id:'post',tab:'Что опубликовать',name:'Что опубликовать',hint:'Крутите, чтобы выбрать тему поста',items:['Польза и разбор','Личная история','Мини-кейс','Опрос для аудитории','Подборка','Закулисье работы','Разбор ошибки','Миф и правда']},
 {id:'format',tab:'Формат',name:'Формат',hint:'В каком формате выпустить контент',items:['Карусель','Reels или клип','Сторис','Текстовый пост','Опрос','Прямой эфир','Чек-лист','Инфографика']},
 {id:'task',tab:'Чем заняться',name:'Чем заняться',hint:'Какую задачу взять прямо сейчас',items:['Написать пост','Снять клип','Ответить на комментарии','Посмотреть статистику','Обновить контент-план','Сделать пин','Разобрать аккаунт','Отдохнуть 15 минут']},
 {id:'yesno',tab:'Да / нет',name:'Да / нет',hint:'Загадай вопрос и крути колесо',items:['Да','Нет','Скорее да','Скорее нет','Спроси завтра','Делай сегодня']},
 {id:'mine',tab:'Мои колёса'}
];
var PAL=[['#2B4BB5','#fff'],['#C6F432','#10141c'],['#6382FF','#fff'],['#1B2A5C','#fff'],['#DDE3F5','#10141c'],['#3D5FD0','#fff']];

var S={tab:'post',wheelId:null,name:'',hint:'',items:[],pool:[],rot:-Math.PI/2,spinning:false,last:'',editId:null};
var reduce=window.matchMedia&&matchMedia('(prefers-reduced-motion:reduce)').matches;

/* вкладки */
var tabsEl=$('#tabs');
function renderTabs(){tabsEl.innerHTML='';PRESETS.forEach(function(p){var b=document.createElement('button');b.type='button';b.className='tab';b.setAttribute('role','tab');b.textContent=p.tab;b.setAttribute('aria-selected',String(p.id===S.tab));b.addEventListener('click',function(){if(S.spinning)return;go(p.id)});tabsEl.appendChild(b)});var sel=tabsEl.querySelector('[aria-selected="true"]');try{if(sel)tabsEl.scrollTo({left:sel.offsetLeft-16,behavior:'auto'})}catch(e){}}
function show(id){['sWheel','sList','sEdit'].forEach(function(s){$('#'+s).hidden=(s!==id)});
 try{if(tg&&tg.BackButton){if(id==='sEdit'){tg.BackButton.show()}else{tg.BackButton.hide()}}}catch(e){}
 window.scrollTo(0,0)}
function go(id){S.tab=id;S.wheelId=null;renderTabs();
 if(id==='mine'){renderList();show('sList');return}
 var p=PRESETS.filter(function(x){return x.id===id})[0];setWheel(p.name,p.items,p.hint);show('sWheel')}
function setWheel(name,items,hint){S.name=name;S.items=items.slice();S.pool=items.slice();S.hint=hint||'Крутите колесо и получите вариант';S.rot=-Math.PI/2;S.last='';$('#hint').textContent=S.hint;
 $('#rm').checked=stored.remove;draw();updateUi()}
function updateUi(){var n=S.pool.length;$('#spin').textContent=n<2?'Вернуть варианты':'Крутить';
 $('#poolInfo').textContent=(stored.remove&&n<S.items.length)?('Осталось '+n+' из '+S.items.length):'';
 $('#editCopy').textContent=S.wheelId?'Изменить колесо':'Сделать своё из этого';
 $('#cv').setAttribute('aria-label','Колесо «'+S.name+'»: '+S.pool.join(', '))}

/* рисование */
var cv=$('#cv'),ctx=cv.getContext('2d');
function css(n){return getComputedStyle(document.documentElement).getPropertyValue(n).trim()}
function fit(){var box=$('#wheelBox'),w=box.clientWidth||320,d=window.devicePixelRatio||1;cv.width=Math.round(w*d);cv.height=Math.round(w*d);draw()}
function draw(){var d=cv.width;if(!d)return;var n=S.pool.length,c=d/2,R=c-d*.03,a=2*Math.PI/Math.max(n,1),sep=css('--bg')||'#0d1119';
 ctx.clearRect(0,0,d,d);
 if(n<1){ctx.fillStyle='rgba(120,130,160,.3)';ctx.beginPath();ctx.arc(c,c,R,0,7);ctx.fill();return}
 var fs=Math.max(d*.03,Math.min(d*.042,(R*.62*a)*.45));ctx.font='700 '+fs+'px Inter,system-ui,sans-serif';ctx.textBaseline='middle';
 for(var i=0;i<n;i++){var ci=i%PAL.length;if(n>1&&i===n-1&&ci===0)ci=2;var col=PAL[ci];
  ctx.beginPath();ctx.moveTo(c,c);ctx.arc(c,c,R,S.rot+i*a,S.rot+(i+1)*a);ctx.closePath();ctx.fillStyle=col[0];ctx.fill();
  ctx.lineWidth=d*.006;ctx.strokeStyle=sep;ctx.stroke();
  var mid=S.rot+(i+.5)*a,flip=Math.cos(mid)<0,maxw=R*.7,lines=wrap(S.pool[i],maxw,n<=12&&R*.7*a>fs*2.4);
  ctx.save();ctx.translate(c,c);ctx.rotate(flip?mid+Math.PI:mid);ctx.fillStyle=col[1];
  var lh=fs*1.08,y0=-(lines.length-1)*lh/2;
  lines.forEach(function(L,li){var y=y0+li*lh;if(flip){ctx.textAlign='left';ctx.fillText(L,-(R-d*.045),y)}else{ctx.textAlign='right';ctx.fillText(L,R-d*.045,y)}});
  ctx.restore()}
 ctx.beginPath();ctx.arc(c,c,R,0,Math.PI*2);ctx.lineWidth=d*.018;ctx.strokeStyle='rgba(255,255,255,.55)';ctx.stroke();
 ctx.beginPath();ctx.arc(c,c,R+d*.012,0,Math.PI*2);ctx.lineWidth=d*.004;ctx.strokeStyle='rgba(16,20,28,.35)';ctx.stroke();
 /* ступица: звезда */
 var hr=d*.085,pts=[];for(var k=0;k<14;k++){var an=-Math.PI/2+k*Math.PI/7,rad=k%2?hr*.68:hr;pts.push([c+rad*Math.cos(an),c+rad*Math.sin(an)])}
 ctx.beginPath();pts.forEach(function(p,j){j?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1])});ctx.closePath();ctx.fillStyle='#C6F432';ctx.strokeStyle='#C6F432';ctx.lineWidth=d*.018;ctx.lineJoin='round';ctx.fill();ctx.stroke();
 ctx.beginPath();ctx.arc(c,c,d*.02,0,7);ctx.fillStyle='#10141c';ctx.fill()}
function cut(t,w){while(ctx.measureText(t).width>w&&t.length>3){t=t.slice(0,-2).replace(/\s+$/,'')+'…'}return t}
function wrap(t,w,two){if(ctx.measureText(t).width<=w)return[t];
 if(two&&t.indexOf(' ')>0){var ws=t.split(' '),best=null,bd=1e9;for(var k=1;k<ws.length;k++){var A=ws.slice(0,k).join(' '),B=ws.slice(k).join(' '),m=Math.max(ctx.measureText(A).width,ctx.measureText(B).width);if(m<bd){bd=m;best=[A,B]}}
  if(best)return[cut(best[0],w),cut(best[1],w)]}
 return[cut(t,w)]}
function idxAt(rot,n){var a=2*Math.PI/n,x=((-Math.PI/2-rot)%(2*Math.PI)+2*Math.PI)%(2*Math.PI);return Math.floor(x/a)%n}

/* вращение */
function spin(){if(S.spinning)return;var n=S.pool.length;
 if(n<2){S.pool=S.items.slice();$('#hint').textContent=S.hint;draw();updateUi();hap('impact','medium');return}
 closeSheet(true);S.spinning=true;setBusy(true);hap('impact','medium');
 var a=2*Math.PI/n,idx=Math.floor(Math.random()*n),jit=(Math.random()-.5)*a*.7,target=-Math.PI/2-(idx+.5)*a+jit;
 var start=S.rot,delta=((target-start)%(2*Math.PI)+2*Math.PI)%(2*Math.PI),turns=reduce?1:5+Math.floor(Math.random()*3);
 var end=start+delta+turns*2*Math.PI,dur=reduce?900:4600+Math.random()*900,t0=null,lastIdx=idxAt(start,n),lastTick=0;
 $('#hint').textContent='Крутится…';
 function step(ts){if(t0===null)t0=ts;var t=Math.min(1,(ts-t0)/dur),e=1-Math.pow(1-t,4);S.rot=start+(end-start)*e;draw();
  var cur=idxAt(S.rot,n);if(cur!==lastIdx&&ts-lastTick>70){hap('tick');lastTick=ts}lastIdx=cur;
  if(t<1){requestAnimationFrame(step)}else{S.rot=end%(2*Math.PI);S.spinning=false;setBusy(false);done(idx)}}
 requestAnimationFrame(step)}
function setBusy(b){$('#spin').disabled=b;$('#rm').disabled=b;tabsEl.style.pointerEvents=b?'none':''}
function done(idx){var val=S.pool[idx];S.last=val;hap('ok');
 if(stored.remove){S.pool.splice(idx,1);S.rot=-Math.PI/2;}
 draw();updateUi();
 $('#hint').textContent=stored.remove&&S.pool.length<2?'Все варианты выпали. Нажмите «Вернуть варианты».':'Выпало: '+val;
 $('#res').textContent=val;$('#sheet').hidden=false;$('#again').focus&&$('#again').focus()}
function closeSheet(quiet){$('#sheet').hidden=true}
$('#spin').addEventListener('click',spin);
$('#again').addEventListener('click',function(){closeSheet();spin()});
$('#close').addEventListener('click',function(){closeSheet()});
$('#sheet').addEventListener('click',function(e){if(e.target===this)closeSheet()});
document.addEventListener('keydown',function(e){if(e.key==='Escape')closeSheet()});
$('#rm').addEventListener('change',function(){stored.remove=this.checked;save();if(!stored.remove){S.pool=S.items.slice();draw()}updateUi()});
$('#share').addEventListener('click',function(){var text='Колесо решений выбрало: '+S.last+(S.name?' ('+S.name+')':''),url='https://t.me/mandarinkz_smm';
 try{if(tg&&tg.openTelegramLink){tg.openTelegramLink('https://t.me/share/url?url='+encodeURIComponent(url)+'&text='+encodeURIComponent(text));return}}catch(e){}
 var b=this,old=b.textContent;function ok(){b.textContent='Скопировано';setTimeout(function(){b.textContent=old},1600)}
 try{navigator.clipboard.writeText(text+'\n'+url).then(ok,function(){b.textContent='Выделите и скопируйте: '+text;setTimeout(function(){b.textContent=old},3500)})}catch(e){b.textContent=old}});

/* мои колёса */
function renderList(){var box=$('#list');box.innerHTML='';
 if(!stored.wheels.length){var em=document.createElement('div');em.className='empty glass';
  em.innerHTML='<span class="logo" style="color:var(--lime)">'+starSvg()+'</span><b>Пока пусто</b><p>Создайте колесо со своим списком: «Куда пойти вечером», «Кого позвать на эфир».</p>';box.appendChild(em);return}
 stored.wheels.forEach(function(w){var card=document.createElement('div');card.className='wcard glass';
  var h=document.createElement('h3');h.textContent=w.name;var pp=document.createElement('p');pp.textContent=w.items.length+' '+plural(w.items.length)+': '+w.items.slice(0,4).join(', ')+(w.items.length>4?'…':'');
  var acts=document.createElement('div');acts.className='acts';
  var o=btn('Крутить','btn small',function(){openMine(w.id)}),e=btn('Изменить','btn small ghost',function(){openEdit(w.id)}),d=btn('Удалить','btn small ghost',function(){
   if(d.dataset.sure){stored.wheels=stored.wheels.filter(function(x){return x.id!==w.id});save();renderList()}else{d.dataset.sure='1';d.textContent='Точно удалить?';setTimeout(function(){if(d.isConnected){delete d.dataset.sure;d.textContent='Удалить'}},3000)}});
  acts.appendChild(o);acts.appendChild(e);acts.appendChild(d);card.appendChild(h);card.appendChild(pp);card.appendChild(acts);box.appendChild(card)})}
function btn(t,c,f){var b=document.createElement('button');b.type='button';b.className=c;b.textContent=t;b.addEventListener('click',f);return b}
function plural(n){var m=n%10,h=n%100;return(m===1&&h!==11)?'вариант':(m>=2&&m<=4&&(h<12||h>14))?'варианта':'вариантов'}
function openMine(id){var w=stored.wheels.filter(function(x){return x.id===id})[0];if(!w)return;S.tab='mine';renderTabs();setWheel(w.name,w.items,'Крутите колесо «'+w.name+'»');S.wheelId=id;updateUi();show('sWheel')}

/* редактор */
var wn=$('#wname'),wo=$('#wopts'),cnt=$('#cnt'),sv=$('#save');
function parse(){return wo.value.split(/\r?\n/).map(function(s){return s.trim()}).filter(Boolean)}
function check(){var it=parse(),n=it.length,long=it.some(function(s){return s.length>40});
 var ok=n>=2&&n<=24&&!long;cnt.className='note'+((n>24||long)?' err':'');
 cnt.textContent=n>24?'Слишком много: '+n+'. Нужно не больше 24.':long?'Один из вариантов длиннее 40 символов. Сократите его.':n<2?'Строка это сектор колеса. От 2 до 24 вариантов, можно вставить список целиком.':'Секторов: '+n+' из 24';
 sv.disabled=!ok;return ok}
wo.addEventListener('input',check);
function openEdit(id,copyFrom){S.editId=id||null;var w=id?stored.wheels.filter(function(x){return x.id===id})[0]:null;
 $('#editTitle').textContent=w?'Изменить колесо':'Новое колесо';wn.value=w?w.name:(copyFrom?copyFrom.name+' (копия)':'');wo.value=w?w.items.join('\n'):(copyFrom?copyFrom.items.join('\n'):'');check();show('sEdit')}
$('#newWheel').addEventListener('click',function(){openEdit(null)});
$('#editCopy').addEventListener('click',function(){if(S.spinning)return;if(S.wheelId){openEdit(S.wheelId)}else{openEdit(null,{name:S.name,items:S.items})}});
function back(){go(S.wheelId||S.tab==='mine'?'mine':S.tab)}
$('#cancel').addEventListener('click',function(){S.tab==='mine'||S.editId?go('mine'):go(S.tab)});
sv.addEventListener('click',function(){if(!check())return;var items=parse(),name=wn.value.trim()||'Моё колесо',id=S.editId;
 if(id){var w=stored.wheels.filter(function(x){return x.id===id})[0];if(w){w.name=name;w.items=items}}else{id='w'+Date.now().toString(36);stored.wheels.unshift({id:id,name:name,items:items});}
 save();openMine(id);hap('ok')});
try{if(window.Telegram&&Telegram.WebApp&&Telegram.WebApp.BackButton)Telegram.WebApp.BackButton.onClick(function(){$('#cancel').click()})}catch(e){}

/* тема */
function applyTheme(t){if(t)document.documentElement.setAttribute('data-theme',t);syncTgColors();draw()}
$('#themeBtn').addEventListener('click',function(){var cur=document.documentElement.getAttribute('data-theme')||((window.matchMedia&&matchMedia('(prefers-color-scheme:light)').matches)?'light':'dark');
 var next=cur==='dark'?'light':'dark';stored.theme=next;save();applyTheme(next)});
if(stored.theme)document.documentElement.setAttribute('data-theme',stored.theme);

/* запуск */
renderTabs();go('post');
if(window.ResizeObserver){new ResizeObserver(fit).observe($('#wheelBox'))}else{window.addEventListener('resize',fit)}
fit();
initTg();window.addEventListener('load',initTg);
if(document.fonts&&document.fonts.ready)document.fonts.ready.then(draw);
})();
</script>
</body>
</html>
