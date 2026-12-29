<!doctype html>
<html lang="ar" dir="rtl"><head><meta charset="utf-8">
<title>ماتش أوف أودز – ODDSPITCH</title>
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{--bg:#04110d;--p:#0a2119;--l:#1c5a43;--g:#2dffa0;--t:#e8fff4;--m:#8fb8a6;--r:#ff6370;--y:#ffd45c;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse 50% 30% at 10% 0,#2dffa033,transparent),radial-gradient(ellipse 50% 30% at 90% 0,#2dffa033,transparent),repeating-linear-gradient(90deg,#ffffff05 0 70px,transparent 70px 140px),var(--bg);color:var(--t);font:15px Cairo,system-ui,sans-serif;min-height:100vh}
main{max-width:1150px;margin:auto;padding:12px}
header{display:flex;gap:10px;align-items:center;flex-wrap:wrap}h1{margin:0;font-size:24px;font-weight:900}h3{margin:4px 0 8px}
.box{background:var(--p);border:1px solid var(--l);border-radius:12px;padding:12px;margin:10px 0}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.grid{display:grid;gap:8px;grid-template-columns:repeat(auto-fill,minmax(175px,1fr))}
.two{display:grid;gap:12px;grid-template-columns:1fr 2fr}@media(max-width:760px){.two{grid-template-columns:1fr}}
button,input,select,textarea{font:inherit;color:var(--t);background:#06170f;border:1px solid var(--l);border-radius:8px;padding:6px 10px;max-width:100%}
button{cursor:pointer}button:hover,:focus-visible{border-color:var(--g);outline:0}
.go{background:var(--g);color:#02150c;font-weight:900}.on{box-shadow:0 0 12px var(--g);border-color:var(--g)}
.card{text-align:center}.card b{display:block}.card i{font-size:32px;font-style:normal}
small{color:var(--m)}.bad{color:var(--r)}.ok{color:var(--g)}
.sp{border-color:var(--y);color:var(--y)}
.scroll{overflow-x:auto}table{border-collapse:collapse;width:100%;white-space:nowrap}td,th{padding:6px 8px;border-bottom:1px solid var(--l);text-align:start}
td input{width:75px}textarea{width:100%;height:110px;direction:ltr}
#toast{position:fixed;bottom:0;inset-inline:0;padding:8px 8px calc(8px + env(safe-area-inset-bottom,0px));text-align:center;background:#000e;border-top:2px solid var(--y);z-index:9}#toast:empty{display:none}
dialog{background:var(--p);color:var(--t);border:1px solid var(--r);border-radius:12px}
</style></head><body><main id="app"></main><div id="toast" role="status"></div>
<dialog id="dlg"><p id="msg"></p><div class="row"><button class="go" id="yes">تأكيد</button><button id="no">إلغاء</button></div></dialog>
<script>
// ====== إعدادات Supabase ======
const SUPABASE_URL = 'https://gdngilxwlveoonblqwed.supabase.co';
const SUPABASE_ANON_KEY = 'sb_publishable_6zSli2oSePu94csR1mgCmQ_AL4unQBV';
const ADMIN_PIN = '1234';
// ==============================

const KEY='oddspitch2',COL=['#2dffa0','#5cd6ff','#ffd45c','#ff9a4d','#ff6370'];
const T=[['KNOW المعرفة',1.1,1.4],['PREDICTION التوقع',1.5,2.2],['BET الرهان',1.8,3],['RISK الريسك',2.5,4.5],['HARDCORE الهاردكور',3.5,10]].map(a=>({name:a[0],min:a[1],max:a[2]}));
const C=[['crowd','🏟️','المدرج Home Crowd',2000,1,1,0,0,0,'تشوف توقعات وكروت اللاعبين قبل ما تختار (يطبقها الأدمن)'],
['yellow','🟨','الإنذار الأصفر',3500,1,1,0,0,1,'الخصم ما يلعبش أعلى من مستوى BET'],
['var','📺','الفار VAR',5000,1,0,0,0,0,'يلغي خسارة الرهان، وتحدي احتياطي يحدده الأدمن'],
['swap','🔁','تبديل الحظ Lucky Swap',6000,1,1,0,0,0,'يبدل توقعك عشوائيًا مع لاعب تاني'],
['offside','🚩','مصيدة التسلل',7000,1,1,0,0,1,'لو الخصم غلط يخسر رهانه مرتين، ولو صح تخسر إنت رهانك زيادة'],
['duel','⚔️','تحدي 1v1',8000,1,1,0,50,1,'الكسبان ياخد نسبة من رصيد الخسران'],
['counter','⚡','الهجمة المرتدة',8500,1,1,0,2,0,'بعد خسارة: أودز ثابت 2.0x'],
['press','🎯','الضغط العالي',9000,1,1,5000,10,1,'الخصم على أقل مستوى، وتسرق 10% من ربحه، وحد رهانك 5000'],
['extra','⏱️','الوقت الإضافي',9500,1,2,0,0,0,'فرصة تانية بنص الرهان، ولو خسرت تخسر الضعف'],
['derby','🏆','قوة الديربي',10000,2,2,0,0,0,'ربحك ×2 وخسارتك ×2']].map(a=>({id:a[0],fx:a[0],icon:a[1],name:a[2],price:a[3],w:a[4],l:a[5],wb:0,lp:0,tiers:'12345',cap:a[6],v:a[7],tg:a[8],desc:a[9],on:true}));
const fresh=()=>({cfg:{start:1000,bonus:200,limit:3,spTier:3,spPct:20,pm:1},ch:[],tiers:T,cards:C,players:[],round:0,open:null,log:[],undo:null});
const num=(v,d=0)=>Number.isFinite(+v)?+v:d,str=v=>String(v??'').slice(0,40),uid=()=>Math.random().toString(36).slice(2,9);
function check(s){if(!s||!s.cfg||!Array.isArray(s.players)||!Array.isArray(s.cards)||!Array.isArray(s.tiers)||s.tiers.length!==5||!Array.isArray(s.log))throw 0;
for(const k in s.cfg)s.cfg[k]=Math.max(0,num(s.cfg[k]));
s.tiers.forEach(t=>{t.name=str(t.name);t.min=Math.max(1,num(t.min,1));t.max=Math.max(t.min,num(t.max,2))});
s.cards.forEach(c=>{c.id=str(c.id).replace(/\W/g,'')||uid();c.icon=str(c.icon);c.name=str(c.name);c.tiers=str(c.tiers);for(const k of['price','w','l','wb','lp','cap'])c[k]=Math.max(0,num(c[k]))});
s.players.forEach(p=>{p.id=str(p.id).replace(/\W/g,'')||uid();p.name=str(p.name);for(const k of['bal','bust','win','loss','used','profit','risk','bets'])p[k]=num(p[k])});
s.round=num(s.round);s.vr=s.vr&&s.vr.q?{q:String(s.vr.q).slice(0,200),m:Math.max(1,num(s.vr.m,1))}:null;s.ch=(s.ch||[]).map(h=>({id:str(h.id).replace(/\W/g,''),q:String(h.q).slice(0,200),t:Math.min(4,Math.max(0,num(h.t))),m:Math.max(1,num(h.m,1))}));s.cards.forEach(c=>{c.fx=str(c.fx);c.desc=String(c.desc||'').slice(0,200);c.v=num(c.v);c.tg=!!c.tg});return s}
const store={load(){try{const r=localStorage.getItem(KEY);return r?check(JSON.parse(r)):fresh()}catch(e){return fresh()}},save(s){try{localStorage.setItem(KEY,JSON.stringify(s))}catch(e){toast('⚠️ تعذر الحفظ على الجهاز، صدّر نسخة JSON')}}};
const $=s=>document.querySelector(s),E=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
let tt;function toast(m){$('#toast').textContent=m;clearTimeout(tt);tt=setTimeout(()=>$('#toast').textContent='',3500)}
function ask(m,fn){$('#msg').textContent=m;$('#yes').onclick=()=>{$('#dlg').close();fn()};$('#dlg').showModal()}
$('#no').onclick=()=>$('#dlg').close();
let S=store.load(),f={p:'',h:'',s:100,c:'',g:''},flt='all',sort='bal';
const out=p=>p.bust>=S.cfg.limit,live=()=>S.players.filter(p=>!out(p));
let ME=localStorage.getItem('oddspitch_uid');if(!ME){ME=uid();localStorage.setItem('oddspitch_uid',ME);}
let EN=[],ADMIN=sessionStorage.getItem('oddspitch_admin')==='1',sb=null,ready=false,last='',queue=Promise.resolve();

const commit=()=>{
  if(!ADMIN)return;
  if(!ready){toast('⏳ استنى تحميل البيانات');return}
  S.log=S.log.slice(0,60);store.save(S);render();
  const json=JSON.stringify({...S,undo:null});last=json;
  if(sb){
    queue=queue.then(async()=>{
      const {error}=await sb.from('game_state').upsert({id:'main',data:{...S,undo:null},updated_at:new Date().toISOString()});
      if(error)toast('⚠️ التغيير موصلش لقاعدة البيانات، جرّب تاني');
    });
  }
};

async function loadEntries(){
  if(!sb)return;
  const {data,error}=await sb.from('entries').select('*');
  if(!error&&data){EN=data.map(r=>({id:r.id,o:r.round_id,p:r.player_id,h:r.ch_id,c:r.card_id,g:r.target_id,s:r.stake,a:r.answer}));render();}
}

async function connect(){
  const hasSb=window.supabase&&SUPABASE_URL&&SUPABASE_ANON_KEY&&!SUPABASE_ANON_KEY.includes('PUT_YOUR_ANON_KEY');
  if(!hasSb){
    ready=true;
    ADMIN=true;
    toast('⚠️ شغال محليًا الآن: أضف SUPABASE_ANON_KEY في الكود للمزامنة');
    return render();
  }
  sb=window.supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY);

  const {data,error}=await sb.from('game_state').select('data').eq('id','main').maybeSingle();
  if(data&&data.data){
    try{const j=JSON.stringify(data.data);last=j;S=check(data.data);store.save(S);}catch(e){}
  }else if(error){
    toast('⚠️ تعذر الاتصال بـ Supabase، راجع الـ URL والـ Key والجدول');
  }
  ready=true;
  if(ADMIN)await loadEntries();
  render();

  sb.channel('oddspitch-room')
    .on('postgres_changes',{event:'*',schema:'public',table:'game_state',filter:'id=eq.main'},payload=>{
      if(!payload.new||!payload.new.data)return;
      const j=JSON.stringify(payload.new.data);
      if(j===last)return;
      try{const u=S.undo;S=check(payload.new.data);if(ADMIN)S.undo=last?null:u;last=j;store.save(S);render();}catch(e){}
    })
    .on('postgres_changes',{event:'*',schema:'public',table:'entries'},()=>{
      if(ADMIN)loadEntries();
    })
    .subscribe();
}

window.send=async()=>{
  const o=S.open,a=String(f.a||'').trim().slice(0,200);
  if(!o)return toast('مفيش جولة مفتوحة');
  if(!f.p||!f.h||!(+f.s>=1))return toast('اختار اسمك والتحدي واكتب الرهان');
  if(!sb)return toast('⚠️ اربط Supabase الأول عشان اللاعبين يبعتوا مشاركاتهم');
  const {error}=await sb.from('entries').upsert({
    id:ME+'_'+o.id,
    round_id:o.id,
    player_id:f.p,
    ch_id:f.h,
    card_id:f.c||'',
    target_id:f.g||'',
    stake:Math.floor(+f.s),
    answer:a
  });
  if(error)toast('⚠️ متبعتش، تأكد من سياسات الجدول (RLS) في Supabase');
  else toast('✅ اتبعت للأدمن');
};

function toggleAdmin(){
  if(ADMIN){
    sessionStorage.removeItem('oddspitch_admin');ADMIN=false;location.hash='play';render();toast('تم الخروج من وضع الأدمن');
  }else{
    const pin=prompt('أدخل رمز الأدمن:');
    if(pin===ADMIN_PIN){sessionStorage.setItem('oddspitch_admin','1');ADMIN=true;loadEntries();render();toast('✅ تم الدخول كأدمن');}
    else if(pin!==null)toast('❌ الرمز غير صحيح');
  }
}

function setBal(p,v){v=Math.max(0,Math.round(v));if(v===0&&p.bal>0)p.bust++;p.bal=v}
function start(special){if(!live().length)return toast('ضيف لاعبين الأول من الإدارة');const before=JSON.stringify(S.players);S.lastRound=S.round;live().forEach(p=>p.bal+=S.cfg.bonus);S.round++;S.open={id:uid(),special,bets:{},before};f.p='';commit()}
const price=c=>Math.round(c.price*S.cfg.pm),limitOf=id=>Object.values(S.open.bets).reduce((m,b)=>b.c&&b.tg===id?Math.min(m,b.c.fx==='yellow'?2:b.c.fx==='press'?0:4):m,4);
function addBet(){const p=live().find(x=>x.id===f.p),h=S.ch.find(x=>x.id===f.h),c=S.cards.find(x=>x.id===f.c&&x.on),s=Math.floor(num(f.s));
if(!p)return toast('اختار لاعب');if(!h)return toast('اختار تحدي (ضيفه من الإدارة)');if(s<1)return toast('أقل رهان 1');
let m=h.m;if(h.t>limitOf(p.id))return toast('اللاعب عليه كارت بيمنعه من المستوى ده');
if(c){if(!c.tiers.includes(h.t+1))return toast('الكارت غير مسموح في المستوى ده');if(c.cap&&s>c.cap)return toast('حد رهان الكارت '+c.cap);
if(c.tg){if(!f.g||f.g===p.id)return toast('اختار الخصم');const o=S.open.bets[f.g];if(o&&((c.fx==='yellow'&&o.t>2)||(c.fx==='press'&&o.t>0)))return toast('الخصم سجّل مستوى أعلى، احذف رهانه الأول')}
if(c.fx==='counter'){const lastR=S.log.flatMap(g=>g.rows).find(r=>r.n===p.name&&r.won!==undefined);if(!lastR||lastR.won)return toast('المرتدة بعد خسارة بس');m=c.v||2}}
const cost=c?price(c):0;if(s+cost>p.bal)return toast(`الرصيد لا يكفي: المطلوب ${s+cost}`);
if(S.open.special){const top=Math.min(S.cfg.spTier-1,limitOf(p.id));if(h.t<top)return toast('التحدي الخاص محتاج مستوى أعلى');const need=Math.min(Math.ceil(p.bal*S.cfg.spPct/100),p.bal-cost,c&&c.cap||Infinity);if(s<need)return toast('أقل رهان '+need)}
S.open.bets[p.id]={t:h.t,m,q:h.q,s,c:c?{...c,price:cost}:null,tg:c&&c.tg?f.g:'',res:''};f.p=f.c=f.g='';commit()}
function settle(){const B=JSON.parse(JSON.stringify(S.open.bets)),ids=Object.keys(B),P=id=>S.players.find(x=>x.id===id);
if(S.open.special&&live().some(p=>p.bal>0&&!B[p.id]))return toast('التحدي الخاص إجباري على الكل');
if(!ids.length)return toast('مفيش رهانات');if(ids.some(i=>!B[i].res))return toast('حدد كل النتايج');
if(S.vr&&ids.some(i=>B[i].res==='l'&&B[i].c&&B[i].c.fx==='var'&&!B[i].br))return toast('حدد نتيجة الرهان الاحتياطي');
if(ids.some(i=>B[i].tg&&!B[B[i].tg]))return toast('الخصم المستهدف لازم يسجل رهان');
const undo=JSON.stringify({...S,undo:null}),d={},note={},win=b=>b.res!=='l';
for(const id of ids)if(B[id].c&&B[id].c.fx==='swap'){const o=ids.filter(x=>x!==id);if(o.length){const j=o[Math.random()*o.length|0];for(const k of['t','m','q','res'])[B[id][k],B[j][k]]=[B[j][k],B[id][k]];note[id]='تبديل مع '+P(j).name}}
for(const id of ids){const b=B[id],c=b.c||{price:0,w:1,l:1};
d[id]=Math.round((b.res==='w'?b.s*(b.m-1)*c.w:b.res==='x'?b.s/2*(b.m-1):-b.s*c.l)-c.price)}
for(const id of ids){const b=B[id];if(b.c&&b.c.fx==='var'&&b.res==='l'&&S.vr&&b.br==='w'){const x=Math.round(b.s*(S.vr.m-1));d[id]+=x;note[id]=(note[id]?note[id]+' | ':'')+'الاحتياطي كسب +'+x}}
for(const id of ids){const b=B[id],c=b.c,g=b.tg;if(!g)continue;const o=B[g];
if(c.fx==='offside'){if(win(o))d[id]-=b.s;else d[g]-=o.s}
if(c.fx==='duel'&&win(b)!==win(o)){const [a,z]=win(b)?[id,g]:[g,id],x=Math.round(P(z).bal*c.v/100);d[a]+=x;d[z]-=x}
if(c.fx==='press'&&win(o)){const x=Math.max(0,Math.round(o.s*(o.m-1)*c.v/100));d[id]+=x;d[g]-=x}}
const rows=ids.map(id=>{const p=P(id),b=B[id],old=p.bal;setBal(p,old+d[id]);const n=p.bal-old;p[win(b)?'win':'loss']++;p.used+=b.c?1:0;p.profit+=n;p.risk+=b.m;p.bets++;
return{n:p.name,won:win(b),c:b.c?b.c.name:'—',t:`${b.q} | ${b.s} @ ${b.m}x | ${b.res==='w'?'كسب':b.res==='x'?'كسب بالإضافي':'خسر'}${b.c?' | كارت −'+b.c.price:''}${note[id]?' | '+note[id]:''}`,d:n,a:old,z:p.bal}});
S.log.unshift({r:S.round,sp:S.open.special,rows});S.open=null;S.undo=undo;commit()}
const shield=`<svg width="54" height="60" viewBox="0 0 54 60" aria-label="ODDSPITCH"><path d="M27 2 51 11v19c0 15-10 23-24 28C13 53 3 45 3 30V11Z" fill="#0a2119" stroke="#2dffa0" stroke-width="3"/><circle cx="27" cy="26" r="12" fill="none" stroke="#e8fff4" stroke-width="2"/><path d="m27 20 6 4-2 7h-8l-2-7Z" fill="#2dffa0"/><text x="27" y="48" text-anchor="middle" font-size="9" fill="#ffd45c" font-weight="900">ODDS</text></svg>`;
const badge=i=>`<svg width="22" height="22" viewBox="0 0 24 24" style="filter:drop-shadow(0 0 5px ${COL[i]});vertical-align:middle"><path d="M12 1 22 7v10l-10 6L2 17V7Z" fill="${COL[i]}"/><text x="12" y="16" text-anchor="middle" font-size="11" font-weight="900" fill="#02150c">${i+1}</text></svg>`;
const opt=(v,l,s)=>`<option value="${v}" ${String(v)===String(s)?'selected':''}>${E(l)}</option>`;
const fx=c=>E(c.desc)||`ربح ×${c.w}${c.wb?' +'+c.wb:''}، خسارة ×${c.l}${c.lp?' +'+c.lp:''}${c.cap?`، حد ${c.cap}`:''}، مستويات ${E(c.tiers)}`;
const table=(h,r)=>`<div class="scroll"><table><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr>${r.join('')}</table></div>`;
const pend=()=>S.open?EN.filter(x=>x.o===S.open.id&&!S.open.bets[x.p]&&live().some(p=>p.id===x.p)):[];
function accept(i){const x=pend()[i];if(!x)return;Object.assign(f,{p:x.p,h:x.h,c:x.c,g:x.g,s:x.s});addBet();const b=S.open.bets[x.p];if(b){b.ans=String(x.a||'').slice(0,200);commit()}}
const inbox=()=>pend().map((x,i)=>{const h=S.ch.find(h=>h.id===x.h),c=S.cards.find(c=>c.id===x.c),g=S.players.find(p=>p.id===x.g);return `<div class="row box sp"><b>${E(S.players.find(p=>p.id===x.p).name)}</b><span>${E(h?h.q:'؟')} | رهان ${num(x.s)}${c?' | '+E(c.icon+c.name):''}${g?' ضد '+E(g.name):''}${x.a?' | إجابته: '+E(x.a):''}</span><button class="go" data-a="accept" data-i="${i}">اقبل</button></div>`}).join('');
const form=o=>`<h3>الجولة ${S.round} شغالة${o.special?' ⭐ تحدي خاص':''}</h3><p><small>اختار كارت من فوق لو عايز.</small></p><div class="row"><select data-f="p">${opt('','اسمك',f.p)}${live().map(p=>opt(p.id,`${p.name} (${p.bal})`,f.p)).join('')}</select><select data-f="h">${opt('','اختار التحدي',f.h)}${S.ch.map(h=>opt(h.id,`${h.q} (${h.m}x)`,f.h)).join('')}</select><select data-f="g">${opt('','الخصم (لكروت الاستهداف)',f.g)}${live().map(p=>opt(p.id,p.name,f.g)).join('')}</select><label>الرهان <input type="number" data-f="s" value="${E(f.s)}" style="width:90px"></label><input data-f="a" placeholder="إجابتك أو توقعك" maxlength="200" value="${E(f.a||'')}"><button class="go" data-a="send">ابعت مشاركتك</button></div>${S.open.bets[f.p]?'<p class="ok">✅ رهانك اتسجل</p>':''}`;
function play(){const o=S.open;return `<div class="two"><section><h3>مستويات الأودز</h3>${S.tiers.map((t,i)=>`<div class="box" style="border-color:${COL[i]}">${badge(i)} <b>${E(t.name)}</b><br><small>${t.min}x – ${t.max}x</small>${S.ch.filter(h=>h.t===i).map(h=>`<div>• ${E(h.q)} <b class="ok">${h.m}x</b></div>`).join('')}</div>`).join('')}</section>
<section><h3>الكروت التكتيكية <small>كارت واحد في الجولة، وتقدر تشتريه تاني</small></h3><div class="grid">${S.cards.filter(c=>c.on).map(c=>`<button class="box card ${f.c===c.id?'on':''}" data-a="card" data-i="${c.id}"><i>${E(c.icon)}</i><b>${E(c.name)}</b><span class="ok">${price(c)} PTS</span><br><small>${fx(c)}</small></button>`).join('')}</div></section></div>
<div class="box ${o&&o.special?'sp':''}">${!ADMIN?(o?form(o):'مستنيين الجولة الجاية'):!o?`<div class="row"><button class="go" data-a="start">ابدأ الجولة ${S.round+1} (+${S.cfg.bonus})</button><button class="sp" data-a="special">⭐ جولة تحدي خاص</button>${S.undo?'<button data-a="undo">تراجع عن آخر تسوية</button>':''}</div>`:`<h3>الجولة ${S.round} ${o.special?`⭐ تحدي إجباري: مستوى ${S.cfg.spTier}+ ورهان ${S.cfg.spPct}% على الأقل`:''}</h3>
${inbox()}<div class="row"><select data-f="p">${opt('','اختار لاعب',f.p)}${live().filter(p=>!o.bets[p.id]).map(p=>opt(p.id,`${p.name} (${p.bal})`,f.p)).join('')}</select><select data-f="h">${opt('','اختار التحدي',f.h)}${S.ch.map(h=>opt(h.id,`${h.q} (${h.m}x)`,f.h)).join('')}</select><select data-f="g">${opt('','الخصم (لكروت الاستهداف)',f.g)}${live().map(p=>opt(p.id,p.name,f.g)).join('')}</select><label>الرهان <input type="number" data-f="s" value="${f.s}" style="width:90px"></label><button class="go" data-a="bet">سجّل الرهان</button></div>
${Object.entries(o.bets).map(([id,b])=>`<div class="row box"><b>${E(S.players.find(p=>p.id===id).name)}</b><small>${E(b.q)} ${b.m}x، رهان ${b.s}${b.ans?' | إجابته: '+E(b.ans):''}${b.c?' '+E(b.c.icon+b.c.name):''}</small><select data-res="${id}">${opt('','النتيجة؟',b.res)}${opt('w','✅ كسب',b.res)}${opt('l','❌ خسر',b.res)}${b.c&&b.c.fx==='extra'?opt('x','⏱️ كسب بالإضافي',b.res):''}</select>${b.c&&b.c.fx==='var'?(S.vr?`<span>📺 ${E(S.vr.q)} <b class="ok">${S.vr.m}x</b></span><select data-br="${id}">${opt('','نتيجة الاحتياطي؟',b.br)}${opt('w','✅ كسب',b.br)}${opt('l','❌ خسر',b.br)}</select>`:'<small class="bad">📺 حدد تحدي الفار من الإدارة</small>'):''}<button data-a="luck" data-i="${id}">🎲 سحب حظ</button><button data-a="unbet" data-i="${id}">حذف</button></div>`).join('')}
<div class="row"><button class="go" data-a="settle">احسب نتائج الجولة</button><button class="a" data-a="cancel">إلغاء الجولة</button></div>`}</div>`}
function board(){const key={bal:p=>p.bal,profit:p=>p.profit,risk:p=>p.bets?p.risk/p.bets:0}[sort];
const l=S.players.filter(p=>flt==='all'||(flt==='out')===out(p)).sort((a,b)=>key(b)-key(a));
return `<div class="box"><div class="row"><select data-v="flt">${opt('all','الكل',flt)}${opt('on','النشطين',flt)}${opt('out','المقصيين',flt)}</select><select data-v="sort">${opt('bal','أعلى رصيد',sort)}${opt('profit','أعلى ربح',sort)}${opt('risk','الأكثر مخاطرة',sort)}</select></div>
${table(['#','اللاعب','الرصيد','مكافأة الجولة','الإفلاس','فوز/خسارة','الكروت','صافي اللعب'],l.map((p,i)=>`<tr><td>${i+1}</td><td>${E(p.name)}</td><td><b>${p.bal}</b></td><td>${out(p)?'—':S.open?'✅ مضافة':'⏳ القادمة'}</td><td>${out(p)?'<span class="bad">مقصى</span> ':''}${p.bust}/${S.cfg.limit}</td><td>${p.win}/${p.loss}</td><td>${p.used}</td><td class="${p.profit<0?'bad':'ok'}" dir="ltr">${p.profit}</td></tr>`))}${l.length?'':'<p>مفيش لاعبين هنا. ضيف من تبويب الإدارة.</p>'}</div>`}
const history=()=>S.log.map(g=>`<div class="box"><h3>الجولة ${g.r}${g.sp?' ⭐':''}</h3>${table(['اللاعب','الكارت','الحسبة','التغيير','قبل ← بعد'],g.rows.map(r=>`<tr><td>${E(r.n)}</td><td>${E(r.c)}</td><td dir="ltr">${E(r.t)}</td><td dir="ltr" class="${r.d<0?'bad':'ok'}">${num(r.d)}</td><td>${num(r.a)} ← ${num(r.z)}</td></tr>`))}</div>`).join('')||'<div class="box">السجل فاضي. ابدأ أول جولة.</div>';
const inp=(k,i,key,v,type='number')=>`<input type="${type}" step="any" data-e="${k}" data-i="${i}" data-k="${key}" value="${E(v)}">`;
function studio(){const c=S.cfg;return `${S.open?'<div class="box sp">التعديل مقفول لحد ما الجولة تخلص أو تتلغي.</div>':''}
<div class="box"><h3>التحديات</h3><div class="row"><input id="q" placeholder="نص التحدي" maxlength="200"><select id="qt">${S.tiers.map((t,i)=>opt(i,t.name,0)).join('')}</select><input id="qm" type="number" step="0.1" placeholder="Odds" style="width:90px"><button class="go" data-a="addch">ضيف التحدي</button></div>${S.ch.map(h=>`<div class="row box"><span>${E(h.q)} — ${E(S.tiers[h.t].name)} <b>${h.m}x</b></span><button data-a="delch" data-i="${h.id}">احذف</button></div>`).join('')}</div>
<div class="box"><h3>📺 تحدي الفار الاحتياطي</h3><div class="row"><input id="vq" placeholder="نص التحدي الاحتياطي" maxlength="200" value="${E(S.vr?S.vr.q:'')}"><input id="vm" type="number" step="0.1" placeholder="Odds" value="${S.vr?S.vr.m:''}" style="width:90px"><button class="go" data-a="addvar">احفظ تحدي الفار</button></div>${S.vr?`<p>الحالي: ${E(S.vr.q)} <b class="ok">${S.vr.m}x</b></p>`:'<p><small>لسه مفيش تحدي للفار</small></p>'}</div>
<div class="box"><h3>الاقتصاد</h3><div class="row">${[['start','رصيد البداية'],['bonus','مكافأة الجولة'],['limit','حد الإفلاس'],['spTier','أقل مستوى للتحدي'],['spPct','أقل رهان للتحدي %'],['pm','معامل أسعار الكروت']].map(a=>`<label>${a[1]} ${inp('cfg',0,a[0],c[a[0]])}</label>`).join('')}</div></div>
<div class="box"><h3>اللاعبين</h3><div class="row"><input id="name" placeholder="اسم اللاعب" maxlength="40"><button class="go" data-a="add">ضيف لاعب</button></div>
${S.players.map(p=>`<div class="row box"><b>${E(p.name)}</b><span>${p.bal} PTS</span><input type="number" id="d${p.id}" placeholder="+/-" style="width:80px"><input id="w${p.id}" placeholder="سبب التعديل"><button data-a="adj" data-i="${p.id}">عدّل الرصيد</button><button data-a="heal" data-i="${p.id}">صفّر الإفلاس</button><button data-a="del" data-i="${p.id}">احذف</button></div>`).join('')}</div>
<div class="box"><h3>المستويات</h3>${table(['الاسم','أقل','أعلى'],S.tiers.map((t,i)=>`<tr><td><input data-e="tiers" data-i="${i}" data-k="name" value="${E(t.name)}" style="width:180px"></td><td>${inp('tiers',i,'min',t.min)}</td><td>${inp('tiers',i,'max',t.max)}</td></tr>`))}</div>
<div class="box"><h3>الكروت</h3>${table(['رمز','اسم','الوصف','سعر','×ربح','×خسارة','حد','قيمة','مستويات','مفعّل',''],S.cards.map((x,i)=>`<tr>${['icon','name','desc','price','w','l','cap','v','tiers'].map(k=>`<td>${inp('cards',i,k,x[k],['icon','name','desc','tiers'].includes(k)?'text':'number')}</td>`).join('')}<td><input type="checkbox" data-e="cards" data-i="${i}" data-k="on" ${x.on?'checked':''}></td><td><button data-a="up" data-i="${i}">⬆</button></td></tr>`))}<button data-a="newcard">ضيف كارت</button></div>
<div class="box"><h3>نسخة احتياطية JSON</h3><textarea id="json" aria-label="JSON"></textarea><div class="row"><button data-a="export">صدّر وانسخ</button><button data-a="import">استورد من المربع</button><button class="bad" data-a="reset">ابدأ ماتش جديد</button></div></div>`}
function render(){const h=location.hash.slice(1),V={play,table:board,log:history,studio},v=V[h]&&(ADMIN||h!=='studio')?h:'play';
$('#app').innerHTML=`<header>${shield}<div><h1>ماتش أوف أودز</h1><small dir="ltr">ODDSPITCH</small></div><button style="margin-inline-start:auto" data-a="admin">${ADMIN?'🔒 خروج الأدمن':'🔑 دخول الأدمن'}</button></header><div class="box row"><span>البداية <b class="ok">${S.cfg.start}</b></span> | <span>كل جولة <b class="ok">+${S.cfg.bonus}</b></span> | <span>الإقصاء بعد <b class="bad">${S.cfg.limit}</b> إفلاسات</span> | <span style="color:var(--y)">⭐ جولات التحدي الخاص إجبارية للجميع</span></div>
<nav class="row">${[['play','الملعب'],['table','الترتيب'],['log','السجل'],['studio','الإدارة']].filter(a=>ADMIN||a[0]!=='studio').map(a=>`<button class="${v===a[0]?'on':''}" data-a="nav" data-i="${a[0]}">${a[1]}</button>`).join('')}</nav>${V[v]()}`}
document.addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b)return;const a=b.dataset.a,i=b.dataset.i,p=S.players.find(x=>x.id===i);
if(a==='nav'){location.hash=i;return}
if(a==='admin'){toggleAdmin();return}
if(a==='card'){f.c=f.c===i?'':i;return render()}
if(a==='send'){window.send&&window.send();return}
if(!ADMIN)return;
if(a==='accept')return accept(+i);
if(S.open&&['add','adj','heal','del','up','newcard','import','reset'].includes(a))return toast('خلّص الجولة الحالية الأول');
if(a==='addch'){const q=$('#q').value.trim(),n=+$('#qt').value,m=num($('#qm').value),t=S.tiers[n];if(!q||m<t.min||m>t.max)return toast(`اكتب التحدي وأودز بين ${t.min} و ${t.max}`);S.ch.push({id:uid(),q,t:n,m});S.undo=null;commit()}
else if(a==='addvar'){const q=$('#vq').value.trim(),m=num($('#vm').value);if(!q||m<1)return toast('اكتب تحدي الفار وأودز 1 أو أكتر');S.vr={q,m};S.undo=null;commit();toast('✅ اتحفظ تحدي الفار')}
else if(a==='delch'){S.ch=S.ch.filter(h=>h.id!==i);S.undo=null;commit()}
else if(a==='card'){f.c=f.c===i?'':i;render()}
else if(a==='start')start(false);else if(a==='special')start(true);
else if(a==='bet')addBet();else if(a==='settle')settle();
else if(a==='unbet'){delete S.open.bets[i];commit()}
else if(a==='luck'){const x=S.open.bets[i];if(x.res)return toast('النتيجة متحددة بالفعل');x.res=Math.random()<.95/x.m?'w':'l';commit()}
else if(a==='cancel')ask('تلغي الجولة وتسحب المكافأة؟',()=>{S.players=JSON.parse(S.open.before);S.round--;S.open=null;commit()});
else if(a==='undo')ask('ترجع للحالة قبل آخر تسوية؟ (أي تعديل بعدها هيتلغي)',()=>{S=JSON.parse(S.undo);commit()});
else if(a==='add'){const n=$('#name').value.trim();if(!n||S.players.some(x=>x.name===n))return toast('اكتب اسم جديد غير مكرر');S.players.push({id:uid(),name:n,bal:S.cfg.start,bust:0,win:0,loss:0,used:0,profit:0,risk:0,bets:0});S.undo=null;commit()}
else if(a==='adj'){const d=Math.round(num($('#d'+i).value)),why=$('#w'+i).value.trim();if(!d||!why)return toast('اكتب القيمة والسبب');const old=p.bal;setBal(p,old+d);S.log.unshift({r:S.round,rows:[{n:p.name,c:'تعديل إداري',t:why,d:p.bal-old,a:old,z:p.bal}]});S.undo=null;commit()}
else if(a==='heal')ask(`تصفّر إفلاسات ${p.name}؟`,()=>{p.bust=0;S.undo=null;commit()});
else if(a==='del')ask(`تحذف ${p.name}؟`,()=>{S.players=S.players.filter(x=>x.id!==i);S.undo=null;commit()});
else if(a==='up'&&+i){const n=+i;[S.cards[n-1],S.cards[n]]=[S.cards[n],S.cards[n-1]];S.undo=null;commit()}
else if(a==='newcard'){S.cards.push({id:uid(),icon:'⭐',name:'كارت جديد',price:100,w:1,l:1,wb:0,lp:0,tiers:'12345',cap:0,on:false});S.undo=null;commit()}
else if(a==='export'){const t=$('#json');t.value=JSON.stringify({...S,undo:null});t.select();(navigator.clipboard?navigator.clipboard.writeText(t.value):Promise.reject()).then(()=>toast('اتنسخ'),()=>toast('انسخ النص من المربع يدويًا'))}
else if(a==='import'){let n;try{n=check(JSON.parse($('#json').value));if(n.open)throw 0;n.undo=null}catch(err){return toast('ملف JSON غير صالح أو فيه جولة مفتوحة')}ask('تستبدل كل البيانات الحالية؟',()=>{S=n;commit()})}
else if(a==='reset')ask('تمسح السجل وترجع أرصدة اللاعبين للبداية؟',()=>{S.players.forEach(x=>Object.assign(x,{bal:S.cfg.start,bust:0,win:0,loss:0,used:0,profit:0,risk:0,bets:0}));S.round=0;S.log=[];S.undo=null;commit()})});
document.addEventListener('change',e=>{const t=e.target,d=t.dataset;
if(d.f){f[d.f]=t.value;return}
if(d.v){d.v==='flt'?flt=t.value:sort=t.value;return render()}
if(!ADMIN)return;
if(d.br){S.open.bets[d.br].br=t.value;return commit()}
if(d.res){S.open.bets[d.res].res=t.value;return commit()}
if(!d.e)return;if(S.open){toast('خلّص الجولة الحالية الأول');return render()}
const o=d.e==='cfg'?S.cfg:S[d.e][+d.i];let v=t.type==='checkbox'?t.checked:t.value;
if(t.type==='number'){if(v===''||+v<0){toast('قيمة غير صالحة');return render()}v=+v}
o[d.k]=v;check(S);S.undo=null;commit()});
document.addEventListener('input',e=>{const k=e.target.dataset.f;if(k)f[k]=e.target.value});
addEventListener('hashchange',render);render();connect();
</script></body></html>
