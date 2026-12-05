<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Car Maintenance Tracker</title>
<link rel="manifest" href="manifest.webmanifest"><meta name="theme-color" content="#0f766e">
<style>
:root{--bg:#f4f6f7;--card:#fff;--tx:#14201f;--mut:#5d6b6a;--bd:#dbe3e2;--pri:#0f766e;--ok:#15803d;--up:#b45309;--due:#c2410c;--ovr:#b91c1c;--in:#eef2f2;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1514;--card:#17211f;--tx:#e7efee;--mut:#9fb0ae;--bd:#2a3836;--pri:#2dd4bf;--ok:#4ade80;--up:#fbbf24;--due:#fb923c;--ovr:#f87171;--in:#1f2c2a}}
:root[data-theme=dark]{--bg:#0e1514;--card:#17211f;--tx:#e7efee;--mut:#9fb0ae;--bd:#2a3836;--pri:#2dd4bf;--ok:#4ade80;--up:#fbbf24;--due:#fb923c;--ovr:#f87171;--in:#1f2c2a}
html,body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 system-ui,-apple-system,Roboto,sans-serif}
#app{max-width:640px;margin:0 auto;padding:14px 14px 90px}
h1{font-size:22px;margin:4px 0 12px}h2{font-size:15px;margin:18px 0 8px;color:var(--mut);text-transform:uppercase;letter-spacing:.04em}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:14px;margin-bottom:10px}
.row{display:flex;gap:8px;align-items:center;justify-content:space-between;flex-wrap:wrap}
.mut{color:var(--mut);font-size:14px}.big{font-size:28px;font-weight:700}
button,select,input,textarea{font:inherit;color:var(--tx)}
input,select,textarea{width:100%;box-sizing:border-box;background:var(--in);border:1px solid var(--bd);border-radius:10px;padding:10px;margin:3px 0 10px}
label{font-size:13px;color:var(--mut)}
.btn{background:var(--pri);color:#fff;border:0;border-radius:10px;padding:10px 14px;font-weight:600}
@media(prefers-color-scheme:dark){.btn{color:#042f2a}}
.btn.s{background:var(--in);color:var(--tx);border:1px solid var(--bd)}.btn.d{background:var(--ovr);color:#fff}
.tag{font-size:12px;font-weight:700;border-radius:99px;padding:3px 9px;border:1px solid currentColor;white-space:nowrap}
.ok{color:var(--ok)}.up{color:var(--up)}.due{color:var(--due)}.overdue{color:var(--ovr)}.base,.insp{color:var(--mut)}
nav{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-top:1px solid var(--bd);display:flex;padding-bottom:env(safe-area-inset-bottom,0px)}
nav button{flex:1;background:none;border:0;padding:12px 4px;color:var(--mut);font-size:13px}nav button.on{color:var(--pri);font-weight:700}
#modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;align-items:flex-end;justify-content:center;z-index:9}
html[dir=rtl] body{text-align:right}html[dir=rtl] input[type=date],html[dir=rtl] input[type=number]{direction:ltr;text-align:right}#modal .sh{background:var(--bg);width:100%;max-width:640px;max-height:92%;overflow:auto;border-radius:18px 18px 0 0;padding:16px 16px calc(16px + env(safe-area-inset-bottom,0px))}
.err{color:var(--ovr);font-size:14px;margin:0 0 8px}.g2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
</style></head><body>
<div id="app"></div><nav id="nav"></nav><div id="modal"></div>
<script>
const K='cmt.v1',$=s=>document.querySelector(s);
// Update APP_VERSION whenever you publish a new release. Set UPDATE_REPO to owner/repository.
const APP_VERSION='1.1.0', UPDATE_REPO='YOUR_GITHUB_USERNAME/YOUR_REPOSITORY';
let S;try{S=JSON.parse(localStorage.getItem(K))}catch(e){}
S=S||{v:[],t:[],r:[],cur:null,sent:{},set:{notif:false,lead:14,leadKm:500,grace:7,graceKm:500,lang:'en'}};
S.set=S.set||{};S.set.lang=S.set.lang||'en';
const save=()=>{try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}};
const AR={
'Dashboard':'لوحة التحكم','Schedule':'الجدول','History':'السجل','Settings':'الإعدادات','Car Maintenance':'صيانة السيارة','Add your first vehicle to start tracking services and reminders.':'أضف سيارتك الأولى لبدء متابعة الصيانة والتذكيرات.','Add vehicle':'إضافة سيارة','Update odometer':'تحديث عداد المسافة','Reminders are estimates based on the mileage you save here.':'التذكيرات تقديرية وتعتمد على المسافة التي تسجلها هنا.','Overdue':'متأخر','Due / upcoming':'مستحق / قريباً','Next upcoming service':'موعد الصيانة القادم','Nothing scheduled yet.':'لا توجد صيانة مجدولة حالياً.','Record service':'تسجيل صيانة','Add previous maintenance':'إضافة صيانة سابقة','Add task':'إضافة مهمة','Needs attention':'يحتاج إلى متابعة','Maintenance schedule':'جدول الصيانة','Schedule unavailable':'الجدول غير متاح','No verified manufacturer schedule is loaded for this vehicle. Add custom tasks from your owner\'s manual, or load a generic starter list (clearly marked as not manufacturer-confirmed).':'لا يتوفر جدول صيانة معتمد من الشركة لهذه السيارة. أضف مهاماً من دليل المالك أو حمّل قائمة عامة موضّحاً أنها غير معتمدة من الشركة.','Add custom task':'إضافة مهمة مخصصة','Load generic starter':'تحميل قائمة عامة','Add task':'إضافة مهمة','Up to date':'لا توجد صيانة مستحقة','Upcoming':'قريباً','Due':'مستحق','Baseline needed':'يلزم تسجيل آخر صيانة','Inspection / condition-based':'فحص حسب الحالة','Last done:':'آخر صيانة:','Next due:':'الصيانة القادمة:','Priority:':'الأولوية:','Source:':'المصدر:','Mark completed':'تسجيل كمكتمل','Delete':'حذف','Close':'إغلاق','Service history':'سجل الصيانة','Service type':'نوع الصيانة','All':'الكل','From':'من','To':'إلى','No records match.':'لا توجد سجلات مطابقة.','Service record':'سجل الصيانة','No notes':'لا توجد ملاحظات','Reminders':'التذكيرات','Enable notifications':'تفعيل الإشعارات','Lead time (days)':'التنبيه قبل الموعد (أيام)','Lead distance':'التنبيه قبل الموعد (مسافة)','Overdue after (days)':'اعتبار الصيانة متأخرة بعد (أيام)','Overdue after (distance)':'اعتبار الصيانة متأخرة بعد (مسافة)','Date reminders fire even when the app is closed (Android app). Distance reminders are checked whenever you open the app or update the odometer.':'تعمل تذكيرات التاريخ حتى عند إغلاق التطبيق (على أندرويد). ويتم فحص تذكيرات المسافة عند فتح التطبيق أو تحديث العداد.','Vehicles':'السيارات','Edit':'تعديل','Data':'البيانات','All data is stored on this device only.':'يتم حفظ جميع البيانات على هذا الجهاز فقط.','Export backup':'تصدير نسخة احتياطية','Import backup':'استيراد نسخة احتياطية','This is a tracking aid, not a substitute for your owner\'s manual or professional inspection.':'هذا التطبيق أداة للمتابعة، ولا يغني عن دليل المالك أو الفحص لدى متخصص.','Language':'اللغة','English':'الإنجليزية','Arabic':'العربية','Choose a language':'اختر اللغة','Add maintenance task':'إضافة مهمة صيانة','Name *':'الاسم *','Description':'الوصف','Every (distance)':'كل (مسافة)','Every (months)':'كل (شهر)','Leave both empty for inspection / condition-based items.':'اترك الحقلين فارغين للعناصر التي تعتمد على الفحص أو الحالة.','Priority':'الأولوية','normal':'عادي','high':'مرتفع','low':'منخفض','Save':'حفظ','Cancel':'إلغاء','Make *':'الشركة المصنعة *','Model *':'الموديل *','Year *':'سنة الصنع *','Engine / fuel':'المحرك / الوقود','Market / region':'السوق / المنطقة','Unit':'الوحدة','Current odometer *':'قراءة العداد الحالية *','Update odometer':'تحديث عداد المسافة','Current reading':'القراءة الحالية','This is a correction (lower value)':'هذا تصحيح للقراءة (قيمة أقل)','Record previous maintenance':'تسجيل صيانة سابقة','Previous maintenance':'صيانة سابقة','Date *':'التاريخ *','Service date (past or today)':'تاريخ الصيانة (سابق أو اليوم)','Odometer':'عداد المسافة','Cost':'التكلفة','Currency':'العملة','Workshop':'مركز الصيانة','Notes':'ملاحظات','General service':'صيانة عامة','Choose a valid date (not in the future).':'اختر تاريخاً صحيحاً (ليس في المستقبل).','Enter the odometer reading.':'أدخل قراءة عداد المسافة.','Enter a valid number.':'أدخل رقماً صحيحاً.','Make and model are required.':'الشركة المصنعة والموديل مطلوبان.','Enter a valid model year.':'أدخل سنة صنع صحيحة.','Name is required.':'الاسم مطلوب.','Inspection; replace as needed':'افحص واستبدل عند الحاجة','Engine oil and filter':'زيت المحرك والفلتر','Engine air filter':'فلتر هواء المحرك','Cabin filter':'فلتر المقصورة','Brake inspection':'فحص الفرامل','Tire rotation':'تدوير الإطارات','Spark plugs':'شمعات الإشعال','Coolant':'سائل التبريد','Tap again to delete this record':'اضغط مرة أخرى لحذف هذا السجل','Tap again to delete task and its history':'اضغط مرة أخرى لحذف المهمة وسجلها','Tap again to delete vehicle and all its data':'اضغط مرة أخرى لحذف السيارة وجميع بياناتها','That file is not a valid backup.':'هذا الملف ليس نسخة احتياطية صالحة.','OK':'حسناً','is coming up':'موعدها يقترب','is due today':'مستحقة اليوم','Record the service when completed.':'سجّل الصيانة عند الانتهاء.','day(s) left':'يوم متبقٍ','day(s) over':'يوم تأخير','is coming up':'موعدها يقترب','is due today':'مستحقة اليوم','Nothing scheduled yet.':'لا توجد صيانة مجدولة حالياً.','App updates':'تحديثات التطبيق','Installed version':'الإصدار المثبت','Check for updates':'التحقق من وجود تحديثات','Checking for updates…':'جارٍ البحث عن تحديثات…','You are using the latest version.':'أنت تستخدم أحدث إصدار.','Update available':'يتوفر تحديث جديد','Download Android update':'تحميل تحديث أندرويد','Open release page':'فتح صفحة الإصدار','Update check failed. Check your internet connection.':'تعذر التحقق من التحديث. تحقق من اتصال الإنترنت.','Set UPDATE_REPO in index.html to your GitHub owner/repository.':'اضبط UPDATE_REPO في ملف index.html إلى اسم حساب ومستودع GitHub.','Install the downloaded APK and approve the Android installation when prompted.':'ثبّت ملف APK الذي تم تنزيله ووافق على التثبيت عندما يطلب أندرويد ذلك.','PWA updates are applied automatically when a new version is published.':'يتم تطبيق تحديثات نسخة الويب تلقائياً عند نشر إصدار جديد.'
};
function translateText(s){if(S.set.lang!=='ar')return s;let out=s;Object.keys(AR).sort((a,b)=>b.length-a.length).forEach(k=>{out=out.split(k).join(AR[k])});return out}
function applyLanguage(){const ar=S.set.lang==='ar';document.documentElement.lang=ar?'ar':'en';document.documentElement.dir=ar?'rtl':'ltr';document.body.dir=ar?'rtl':'ltr';['#app','#nav','#modal'].forEach(q=>{const e=$(q);if(e)e.dir=ar?'rtl':'ltr'});const root=$('#app');if(root){const w=document.createTreeWalker(root,NodeFilter.SHOW_TEXT);let n;while(n=w.nextNode()){if(n.nodeValue.trim())n.nodeValue=translateText(n.nodeValue)}}const nav=$('#nav');if(nav){const w=document.createTreeWalker(nav,NodeFilter.SHOW_TEXT);let n;while(n=w.nextNode()){if(n.nodeValue.trim())n.nodeValue=translateText(n.nodeValue)}}const m=$('#modal');if(m){const w=document.createTreeWalker(m,NodeFilter.SHOW_TEXT);let n;while(n=w.nextNode()){if(n.nodeValue.trim())n.nodeValue=translateText(n.nodeValue)}}}
const uid=()=>Math.random().toString(36).slice(2,10)+Date.now().toString(36).slice(-4);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const today=()=>new Date().toLocaleDateString('en-CA');
const dd=(a,b)=>Math.round((Date.parse(b)-Date.parse(a))/864e5);
const num=v=>v===''||v==null?null:Number(v);
const fmt=n=>Number(n).toLocaleString();
function addM(iso,n){const[y,m,d]=iso.split('-').map(Number);const t=new Date(Date.UTC(y,m-1+n,1));const dim=new Date(Date.UTC(t.getUTCFullYear(),t.getUTCMonth()+1,0)).getUTCDate();t.setUTCDate(Math.min(d,dim));return t.toISOString().slice(0,10)}
let tab='home',flt={tid:'',from:'',to:''};
const cv=()=>S.v.find(v=>v.id===S.cur)||S.v[0];
const LV={ok:0,upcoming:1,due:2,overdue:3},LBL={ok:'Up to date',upcoming:'Upcoming',due:'Due',overdue:'Overdue',base:'Baseline needed',insp:'Inspection / condition-based'};
function lvl(rem,lead,grace){return rem<=-grace?'overdue':rem<=0?'due':rem<=lead?'upcoming':'ok'}
function calc(t,v){
 const last=S.r.filter(r=>r.tid===t.id).sort((a,b)=>b.date.localeCompare(a.date)||b.odo-a.odo)[0],o={t,last,st:'ok',nd:null,nk:null,msg:''},s=S.set;
 if(!t.km&&!t.mo){o.st='insp';return o}
 if(!last){o.st='base';return o}
 let L='ok',m=[];
 if(t.mo){o.nd=addM(last.date,t.mo);const r=dd(today(),o.nd),l=lvl(r,s.lead,s.grace);if(LV[l]>LV[L])L=l;m.push(r>=0?`${r} day(s) left`:`${-r} day(s) over`)}
 if(t.km){o.nk=last.odo+t.km;const r=o.nk-v.odo,l=lvl(r,s.leadKm,s.graceKm);if(LV[l]>LV[L])L=l;m.push(r>=0?`${fmt(r)} ${v.unit} left`:`${fmt(-r)} ${v.unit} over`)}
 o.st=L;o.msg=m.join(' · ');return o}
const tasksOf=v=>S.t.filter(t=>t.vid===v.id).map(t=>calc(t,v));
const tag=st=>`<span class="tag ${st}">${LBL[st]}</span>`;
function go(t){tab=t;render()}
function render(){
 const v=cv();$('#nav').innerHTML=[['home','Dashboard'],['plan','Schedule'],['hist','History'],['set','Settings']].map(([k,l])=>`<button class="${tab===k?'on':''}" onclick="go('${k}')">${l}</button>`).join('');
 const A=$('#app');
 if(!v&&tab!=='set'){A.innerHTML=`<h1>🚗 Car Maintenance</h1><div class="card"><p>Add your first vehicle to start tracking services and reminders.</p><button class="btn" onclick="vehForm()">Add vehicle</button></div>`;applyLanguage();return}
 A.innerHTML=({home,plan,hist,set})[tab](v);if(v)S.cur=v.id;applyLanguage();if(tab==='set')checkForUpdates()}
function sel(){return `<select onchange="S.cur=this.value;save();render()">${S.v.map(v=>`<option value="${v.id}" ${v.id===cv().id?'selected':''}>${esc(v.make)} ${esc(v.model)} ${esc(v.year)}</option>`).join('')}</select>`}
function home(v){const ts=tasksOf(v),c=k=>ts.filter(x=>x.st===k).length;
 const att=ts.filter(x=>LV[x.st]>=1).sort((a,b)=>LV[b.st]-LV[a.st]);
 const nxt=ts.filter(x=>x.nd||x.nk).sort((a,b)=>(a.nd||'9').localeCompare(b.nd||'9'))[0];
 return `<h1>🚗 Dashboard</h1>${S.v.length>1?sel():''}
 <div class="card"><div class="mut">${esc(v.make)} ${esc(v.model)} · ${esc(v.year)} · ${esc(v.engine||'engine n/a')} · ${esc(v.market||'market n/a')}</div>
 <div class="row"><div class="big">${fmt(v.odo)} ${v.unit}</div><button class="btn s" onclick="odoForm()">Update odometer</button></div>
 <p class="mut" style="margin:8px 0 0">Reminders are estimates based on the mileage you save here.</p></div>
 <div class="g2"><div class="card"><div class="big overdue">${c('overdue')}</div><div class="mut">Overdue</div></div><div class="card"><div class="big due">${c('due')+c('upcoming')}</div><div class="mut">Due / upcoming</div></div></div>
 <div class="card"><div class="mut">Next upcoming service</div>${nxt?`<b>${esc(nxt.t.name)}</b><div class="mut">${nxt.nd?'by '+nxt.nd:''} ${nxt.nk?'at '+fmt(nxt.nk)+' '+v.unit:''}</div>`:'<div class="mut">Nothing scheduled yet.</div>'}</div>
 <div class="row" style="margin-bottom:8px"><button class="btn" onclick="recForm()">Record service</button><button class="btn s" onclick="taskForm()">Add task</button></div>
 ${att.length?'<h2>Needs attention</h2>'+att.map(card).join(''):''}`}
function card(o){return `<div class="card" onclick="taskView('${o.t.id}')"><div class="row"><b>${esc(o.t.name)}</b>${tag(o.st)}</div><div class="mut">${o.msg||(o.st==='base'?'Enter your last service to start tracking':'')}</div></div>`}
function plan(v){const ts=tasksOf(v);const grp=['overdue','due','upcoming','base','ok','insp'];
 let h=`<h1>Maintenance schedule</h1>${S.v.length>1?sel():''}`;
 if(!ts.length)h+=`<div class="card"><b>Schedule unavailable</b><p class="mut">No verified manufacturer schedule is loaded for this vehicle. Add custom tasks from your owner\'s manual, or load a generic starter list (clearly marked as not manufacturer-confirmed).</p><button class="btn" onclick="taskForm()">Add custom task</button> <button class="btn s" onclick="starter()">Load generic starter</button></div>`;
 else{h+=`<button class="btn" onclick="taskForm()" style="margin-bottom:10px">Add task</button>`;grp.forEach(g=>{const l=ts.filter(x=>x.st===g);if(l.length)h+=`<h2>${LBL[g]}</h2>`+l.map(card).join('')})}
 return h}
function taskView(id){const v=cv(),o=calc(S.t.find(t=>t.id===id),v),t=o.t;
 modal(`<h1>${esc(t.name)}</h1>${tag(o.st)}<p class="mut">${esc(t.desc||'')}</p>
 <div class="card"><div>Interval: <b>${t.km?fmt(t.km)+' '+v.unit:'—'}${t.km&&t.mo?' or ':''}${t.mo?t.mo+' months':''}${!t.km&&!t.mo?'inspection / condition-based':''}</b></div>
 ${t.km&&t.mo?'<div class="mut">Due when either threshold is reached first.</div>':''}
 <div>Last done: <b>${o.last?o.last.date+' @ '+fmt(o.last.odo)+' '+v.unit:'no baseline'}</b></div>
 <div>Next due: <b>${o.nd||'—'} ${o.nk?'/ '+fmt(o.nk)+' '+v.unit:''}</b></div><div class="mut">${o.msg}</div>
 <div class="mut">Priority: ${esc(t.prio||'normal')} · Source: ${esc(t.src)}</div></div>
 <div class="row"><button class="btn" onclick="recForm('${id}')">Mark completed</button><button class="btn d" onclick="delTask('${id}')">Delete</button><button class="btn s" onclick="modal()">Close</button></div>`)}
function delTask(id){if(!confirmTwice('dt'+id,'Tap again to delete task and its history'))return;S.t=S.t.filter(t=>t.id!==id);S.r=S.r.filter(r=>r.tid!==id);save();modal();render()}
let armed={};function confirmTwice(k,msg){if(armed[k])return true;armed[k]=1;const e=document.createElement('div');e.className='err';e.textContent=msg;$('#modal .sh').prepend(e);setTimeout(()=>delete armed[k],4000);return false}
function hist(v){const tn=id=>(S.t.find(t=>t.id===id)||{name:'General service'}).name;
 const rs=S.r.filter(r=>r.vid===v.id&&(!flt.tid||r.tid===flt.tid)&&(!flt.from||r.date>=flt.from)&&(!flt.to||r.date<=flt.to)).sort((a,b)=>b.date.localeCompare(a.date)||b.odo-a.odo);
 return `<h1>Service history</h1>${S.v.length>1?sel():''}<div class="card"><label>Service type</label><select onchange="flt.tid=this.value;render()"><option value="">All</option>${S.t.filter(t=>t.vid===v.id).map(t=>`<option value="${t.id}" ${flt.tid===t.id?'selected':''}>${esc(t.name)}</option>`).join('')}</select>
 <div class="g2"><div><label>From</label><input type="date" value="${flt.from}" onchange="flt.from=this.value;render()"></div><div><label>To</label><input type="date" value="${flt.to}" onchange="flt.to=this.value;render()"></div></div></div>
 ${rs.map(r=>`<div class="card" onclick="recView('${r.id}')"><div class="row"><b>${esc(tn(r.tid))}</b><span class="mut">${r.date}</span></div><div class="mut">${fmt(r.odo)} ${v.unit}${r.cost!=null?' · '+fmt(r.cost)+' '+esc(r.cur||''):''}${r.shop?' · '+esc(r.shop):''}</div></div>`).join('')||'<p class="mut">No records match.</p>'}
 <div class="row"><button class="btn" onclick="recForm()">Record service</button><button class="btn s" onclick="recForm(null,true)">Add previous maintenance</button></div>`}
function recView(id){const r=S.r.find(x=>x.id===id);modal(`<h1>Service record</h1><p>${r.date} · ${fmt(r.odo)} ${cv().unit}</p><p>${esc(r.notes||'No notes')}</p><div class="row"><button class="btn d" onclick="delRec('${id}')">Delete</button><button class="btn s" onclick="modal()">Close</button></div>`)}
function delRec(id){if(!confirmTwice('dr'+id,'Tap again to delete this record'))return;S.r=S.r.filter(r=>r.id!==id);save();modal();render()}
function set(){const s=S.set;return `<h1>Settings</h1>
 <div class="card"><b>Language</b><label for="languageSelect">Choose a language</label><select id="languageSelect" onchange="S.set.lang=this.value;save();render()"><option value="en" ${s.lang!=='ar'?'selected':''}>English</option><option value="ar" ${s.lang==='ar'?'selected':''}>العربية</option></select></div>
 <div class="card"><b>App updates</b><p class="mut">Installed version: <b>${APP_VERSION}</b></p><p class="mut">PWA updates are applied automatically when a new version is published. Android APK users can check for a new release here.</p><button class="btn" id="updateCheckBtn" onclick="checkForUpdates()">Check for updates</button><div id="updateStatus" class="mut" role="status" aria-live="polite" style="margin-top:8px"></div></div>
 <div class="card"><b>Reminders</b><div class="row" style="margin:8px 0"><span>Enable notifications</span><input type="checkbox" style="width:auto" ${s.notif?'checked':''} onchange="toggleNotif(this)"></div>
 <div class="g2"><div><label>Lead time (days)</label><input type="number" min="0" value="${s.lead}" onchange="S.set.lead=+this.value;save()"></div><div><label>Lead distance</label><input type="number" min="0" value="${s.leadKm}" onchange="S.set.leadKm=+this.value;save()"></div>
 <div><label>Overdue after (days)</label><input type="number" min="0" value="${s.grace}" onchange="S.set.grace=+this.value;save()"></div><div><label>Overdue after (distance)</label><input type="number" min="0" value="${s.graceKm}" onchange="S.set.graceKm=+this.value;save()"></div></div>
 <p class="mut">Date reminders fire even when the app is closed (Android app). Distance reminders are checked whenever you open the app or update the odometer.</p></div>
 <h2>Vehicles</h2>${S.v.map(v=>`<div class="card row"><span>${esc(v.make)} ${esc(v.model)} ${esc(v.year)}</span><span><button class="btn s" onclick="vehForm('${v.id}')">Edit</button></span></div>`).join('')}
 <button class="btn" onclick="vehForm()">Add vehicle</button>
 <h2>Data</h2><div class="card"><p class="mut">All data is stored on this device only.</p><button class="btn s" onclick="exp()">Export backup</button> <button class="btn s" onclick="$('#imp').click()">Import backup</button><input id="imp" type="file" accept=".json" hidden onchange="imp(this)"></div>
 <p class="mut">This is a tracking aid, not a substitute for your owner\'s manual or professional inspection.</p>`}
function modal(h){const m=$('#modal');if(!h){m.style.display='none';m.innerHTML='';return}m.innerHTML=`<div class="sh">${h}</div>`;m.style.display='flex';applyLanguage()}
$('#modal').addEventListener('click',e=>{if(e.target.id==='modal')modal()});
const val=id=>$('#'+id).value.trim(),er=m=>{$('#er').textContent=m};
function vehForm(id){const v=S.v.find(x=>x.id===id)||{unit:'km',market:'EG',year:new Date().getFullYear()};
 modal(`<h1>${id?'Edit':'Add'} vehicle</h1><div id="er" class="err"></div>
 <div class="g2"><div><label>Make *</label><input id="f1" value="${esc(v.make)}"></div><div><label>Model *</label><input id="f2" value="${esc(v.model)}"></div>
 <div><label>Year *</label><input id="f3" type="number" value="${v.year}"></div><div><label>Engine / fuel</label><input id="f4" value="${esc(v.engine)}"></div>
 <div><label>Market / region</label><input id="f5" value="${esc(v.market)}"></div><div><label>Unit</label><select id="f6"><option ${v.unit==='km'?'selected':''}>km</option><option ${v.unit==='mi'?'selected':''}>mi</option></select></div></div>
 ${id?'':'<label>Current odometer *</label><input id="f7" type="number" min="0" inputmode="numeric">'}
 <div class="row"><button class="btn" onclick="saveVeh('${id||''}')">Save</button>${id?`<button class="btn d" onclick="delVeh('${id}')">Delete</button>`:''}<button class="btn s" onclick="modal()">Cancel</button></div>`)}
function saveVeh(id){const y=+val('f3'),o=id?null:num(val('f7'));
 if(!val('f1')||!val('f2'))return er('Make and model are required.');if(!(y>=1950&&y<=new Date().getFullYear()+1))return er('Enter a valid model year.');if(!id&&(o==null||o<0))return er('Enter the current odometer.');
 const d={make:val('f1'),model:val('f2'),year:y,engine:val('f4'),market:val('f5'),unit:val('f6')};
 if(id)Object.assign(S.v.find(v=>v.id===id),d);else{const n={id:uid(),odo:o,...d};S.v.push(n);S.cur=n.id}
 save();modal();render()}
function delVeh(id){if(!confirmTwice('dv'+id,'Tap again to delete vehicle and all its data'))return;S.v=S.v.filter(v=>v.id!==id);S.t=S.t.filter(t=>t.vid!==id);S.r=S.r.filter(r=>r.vid!==id);S.cur=null;save();modal();render()}
function odoForm(){const v=cv();modal(`<h1>Update odometer</h1><div id="er" class="err"></div><label>Current reading (${v.unit})</label><input id="f1" type="number" inputmode="numeric" value="${v.odo}">
 <div class="row"><span class="mut">This is a correction (lower value)</span><input id="f2" type="checkbox" style="width:auto"></div>
 <div class="row"><button class="btn" onclick="saveOdo()">Save</button><button class="btn s" onclick="modal()">Cancel</button></div>`)}
function saveOdo(){const v=cv(),o=num(val('f1'));if(o==null||o<0)return er('Enter a valid number.');
 if(o<v.odo&&!$('#f2').checked)return er(`That is lower than the saved ${fmt(v.odo)} ${v.unit}. Tick “correction” if the earlier value was wrong.`);
 v.odo=o;save();modal();render();remind()}
function taskForm(){modal(`<h1>Add maintenance task</h1><div id="er" class="err"></div><label>Name *</label><input id="f1"><label>Description</label><input id="f2">
 <div class="g2"><div><label>Every (distance)</label><input id="f3" type="number" min="0" inputmode="numeric"></div><div><label>Every (months)</label><input id="f4" type="number" min="0" inputmode="numeric"></div></div>
 <p class="mut">Leave both empty for inspection / condition-based items.</p><label>Priority</label><select id="f5"><option>normal</option><option>high</option><option>low</option></select>
 <div class="row"><button class="btn" onclick="saveTask()">Save</button><button class="btn s" onclick="modal()">Cancel</button></div>`)}
function saveTask(){if(!val('f1'))return er('Name is required.');S.t.push({id:uid(),vid:cv().id,name:val('f1'),desc:val('f2'),km:num(val('f3'))||null,mo:num(val('f4'))||null,prio:val('f5'),src:'Custom (user-defined)'});save();modal();render()}
function starter(){const v=cv(),L=[['Engine oil and filter','',10000,6],['Engine air filter','Inspect; replace as needed',20000,12],['Cabin filter','',15000,12],['Brake inspection','Condition-based',null,null],['Tire rotation','',10000,null],['Spark plugs','Engine-specific',null,null],['Coolant','Check your manual',null,null]];
 L.forEach(([n,d,k,m])=>S.t.push({id:uid(),vid:v.id,name:n,desc:d,km:k,mo:m,prio:'normal',src:'Generic starter — NOT manufacturer-confirmed. Edit to match your owner’s manual.'}));save();render()}
function recForm(tid,previous=false){const v=cv(),ts=S.t.filter(t=>t.vid===v.id);
 modal(`<h1>${previous?'Record previous maintenance':'Record service'}</h1><div id="er" class="err"></div><label>Service type *</label><select id="f1">${ts.map(t=>`<option value="${t.id}" ${t.id===tid?'selected':''}>${esc(t.name)}</option>`).join('')}<option value="">General service</option></select>
 <div class="g2"><div><label>${previous?'Service date (past or today)':'Date *'}</label><input id="f2" type="date" value="${today()}" max="${today()}"></div><div><label>Odometer (${v.unit}) *</label><input id="f3" type="number" inputmode="numeric" value="${v.odo}"></div>
 <div><label>Cost</label><input id="f4" type="number" step="0.01" inputmode="decimal"></div><div><label>Currency</label><input id="f5" value="EGP"></div></div>
 <label>Workshop</label><input id="f6"><label>Notes</label><textarea id="f7" rows="2"></textarea>
 <div class="row"><button class="btn" onclick="saveRec()">Save</button><button class="btn s" onclick="modal()">Cancel</button></div>`)}
function saveRec(){const v=cv(),o=num(val('f3')),d=val('f2'),tid=val('f1');
 if(!d||d>today())return er('Choose a valid date (not in the future).');if(o==null||o<0)return er('Enter the odometer reading.');
 const prev=S.r.filter(r=>r.vid===v.id&&r.date<d).sort((a,b)=>b.date.localeCompare(a.date)||b.odo-a.odo)[0];
 const next=S.r.filter(r=>r.vid===v.id&&r.date>d).sort((a,b)=>a.date.localeCompare(b.date)||a.odo-b.odo)[0];
 if(prev&&o<prev.odo)return er(`Odometer is lower than an earlier record (${fmt(prev.odo)} ${v.unit}). Please correct it.`);
 if(next&&o>next.odo)return er(`Odometer is higher than a later record (${fmt(next.odo)} ${v.unit}). Please correct it.`);
 if(S.r.some(r=>r.tid===tid&&r.vid===v.id&&r.date===d&&r.odo===o))return er('This service is already recorded.');
 S.r.push({id:uid(),vid:v.id,tid,date:d,odo:o,cost:num(val('f4')),cur:val('f5'),shop:val('f6'),notes:val('f7')});
 if(o>v.odo)v.odo=o;save();modal();render();remind()}
function versionParts(v){return String(v||'0').replace(/^v/i,'').split('.').map(x=>parseInt(x,10)||0)}
function isNewerVersion(remote,local){const a=versionParts(remote),b=versionParts(local);for(let i=0;i<Math.max(a.length,b.length);i++){if((a[i]||0)>(b[i]||0))return true;if((a[i]||0)<(b[i]||0))return false}return false}
async function checkForUpdates(){
 const btn=$('#updateCheckBtn'),status=$('#updateStatus');if(!status)return;
 if(!UPDATE_REPO||UPDATE_REPO.includes('YOUR_GITHUB')){status.textContent=translateText('Set UPDATE_REPO in index.html to your GitHub owner/repository.');return}
 if(btn){btn.disabled=true;btn.textContent=translateText('Checking for updates…')}
 status.textContent='';
 try{
  const response=await fetch(`https://api.github.com/repos/${UPDATE_REPO}/releases/latest`,{headers:{'Accept':'application/vnd.github+json'},cache:'no-store'});
  if(!response.ok)throw new Error(`GitHub returned ${response.status}`);
  const release=await response.json(),tag=String(release.tag_name||'').replace(/^v/i,'');
  if(!tag)throw new Error('Release has no version tag');
  if(isNewerVersion(tag,APP_VERSION)){
   const apk=(release.assets||[]).find(a=>a.name&&a.name.toLowerCase().endsWith('.apk'));
   const url=apk?apk.browser_download_url:release.html_url;
   status.innerHTML=`<b>${esc(translateText('Update available'))}: ${esc(tag)}</b><p><a class="btn" href="${esc(url)}" target="_blank" rel="noopener">${esc(translateText(apk?'Download Android update':'Open release page'))}</a></p><p class="mut">${esc(translateText('Install the downloaded APK and approve the Android installation when prompted.'))}</p>`;
  }else status.textContent=translateText('You are using the latest version.')+` (${APP_VERSION})`;
 }catch(e){status.textContent=translateText('Update check failed. Check your internet connection.');console.error('Update check failed',e)}
 finally{if(btn){btn.disabled=false;btn.textContent=translateText('Check for updates')}}
}
function exp(){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(S)],{type:'application/json'}));a.download='car-maintenance-backup.json';a.click()}
function imp(i){const f=i.files[0];if(!f)return;f.text().then(t=>{try{const d=JSON.parse(t);if(!Array.isArray(d.v)||!Array.isArray(d.t)||!Array.isArray(d.r))throw 0;S=d;save();render()}catch(e){modal('<p class="err">That file is not a valid backup.</p><button class="btn s" onclick="modal()">OK</button>')}})}
const LN=()=>window.Capacitor&&window.Capacitor.Plugins&&window.Capacitor.Plugins.LocalNotifications;
async function toggleNotif(el){if(!el.checked){S.set.notif=false;save();return}
 let ok=false;try{if(LN())ok=(await LN().requestPermissions()).display==='granted';else if('Notification' in window)ok=(await Notification.requestPermission())==='granted'}catch(e){}
 S.set.notif=ok;el.checked=ok;save();if(ok)remind()}
const hash=s=>{let h=0;for(const c of s)h=(h*31+c.charCodeAt(0))|0;return Math.abs(h)%2000000000+1};
async function notify(id,title,body){try{if(LN())await LN().schedule({notifications:[{id:hash(id),title,body,schedule:{at:new Date(Date.now()+1500)}}]});else if('Notification' in window&&Notification.permission==='granted')new Notification(title,{body})}catch(e){}}
async function remind(){if(!S.set.notif)return;
 for(const v of S.v)for(const o of tasksOf(v)){if(LV[o.st]<1)continue;const key=`${o.t.id}|${o.last?o.last.id:0}|${o.st}`;if(S.sent[key])continue;S.sent[key]=1;
  await notify(key,translateText(`${v.make} ${v.model}: ${o.t.name}`),translateText(`${LBL[o.st]} — ${o.msg}. Record the service when completed.`))}
 save();
 if(LN()){try{const p=await LN().getPending();if(p.notifications.length)await LN().cancel({notifications:p.notifications});const L=[],s=S.set;
  for(const v of S.v)for(const o of tasksOf(v)){if(!o.nd)continue;[[-s.lead,'is coming up'],[0,'is due today']].forEach(([off,w])=>{const d=new Date(addM(o.nd,0)+'T09:00:00');d.setDate(d.getDate()+off);if(d>new Date())L.push({id:hash(o.t.id+off),title:`${v.make} ${v.model}`,body:`${o.t.name} ${w} (${o.nd}).`,schedule:{at:d}})})}
  if(L.length)await LN().schedule({notifications:L})}catch(e){}}}
render();remind();document.addEventListener('visibilitychange',()=>{if(!document.hidden){render();remind()}});
try{
 if('serviceWorker' in navigator&&location.protocol.startsWith('http')){
  let refreshing=false;
  navigator.serviceWorker.addEventListener('controllerchange',()=>{if(refreshing)return;refreshing=true;location.reload()});
  navigator.serviceWorker.register('./sw.js',{updateViaCache:'none'}).then(reg=>{
   reg.update().catch(()=>{});
   if(reg.waiting)reg.waiting.postMessage({type:'SKIP_WAITING'});
   reg.addEventListener('updatefound',()=>{const worker=reg.installing;if(!worker)return;worker.addEventListener('statechange',()=>{if(worker.state==='installed'&&navigator.serviceWorker.controller)worker.postMessage({type:'SKIP_WAITING'})})});
  }).catch(err=>console.warn('Service worker registration failed',err));
 }
}catch(e){console.warn('Service worker setup failed',e)}
</script></body></html>
