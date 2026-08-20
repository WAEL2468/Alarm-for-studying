[study_planner.html](https://github.com/user-attachments/files/31260365/study_planner.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>جدول المذاكرة والرياضة</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;900&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --desk: #1c2a33;
    --desk-2: #22333d;
    --paper: #f6f1e6;
    --paper-line: #e4dcc8;
    --brass: #cf9f3f;
    --brass-light: #e8c877;
    --prog: #3fa796;
    --prog-dark: #2c7d70;
    --eng: #e8637a;
    --eng-dark: #b8425a;
    --sport: #f2994a;
    --sport-dark: #c9702a;
    --ink: #232323;
    --ink-soft: #6b6355;
    --ok: #4caf7d;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family:'Tajawal', sans-serif;
    background:
      radial-gradient(circle at 15% 10%, rgba(255,255,255,0.04), transparent 40%),
      repeating-linear-gradient(45deg, rgba(255,255,255,0.015) 0 2px, transparent 2px 6px),
      linear-gradient(160deg, var(--desk) 0%, var(--desk-2) 100%);
    color:var(--ink);
    min-height:100vh;
    padding:24px 16px 60px;
  }
  .wrap{max-width:980px;margin:0 auto;}

  /* ---------- HERO CLOCK ---------- */
  .hero{
    background:linear-gradient(180deg, #fffdf8, var(--paper));
    border-radius:22px;
    padding:28px;
    display:flex;
    align-items:center;
    gap:28px;
    box-shadow:0 20px 40px -12px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(0,0,0,0.04);
    position:relative;
    overflow:hidden;
    flex-wrap:wrap;
  }
  .hero::before{
    content:"";
    position:absolute;inset:0;
    background-image:repeating-linear-gradient(0deg, var(--paper-line) 0 1px, transparent 1px 28px);
    opacity:0.5;
    pointer-events:none;
  }
  .clock-shell{
    position:relative;width:150px;height:150px;flex:0 0 auto;z-index:1;
  }
  .clock-face{
    width:150px;height:150px;border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #ffffff, #f0ece0 70%);
    border:6px solid var(--brass);
    box-shadow:0 8px 18px rgba(0,0,0,0.25), inset 0 0 12px rgba(0,0,0,0.08);
    position:relative;
  }
  .tick{position:absolute;background:var(--ink-soft);width:2px;height:8px;top:4px;left:50%;transform-origin:1px 71px;}
  .hand{position:absolute;background:var(--ink);border-radius:3px;left:50%;bottom:50%;transform-origin:50% 100%;}
  .hand.hour{width:5px;height:38px;margin-left:-2.5px;background:var(--desk);}
  .hand.min{width:3px;height:54px;margin-left:-1.5px;background:var(--desk);}
  .hand.sec{width:1.5px;height:58px;margin-left:-0.75px;background:var(--eng);}
  .pin{position:absolute;width:10px;height:10px;border-radius:50%;background:var(--brass);left:50%;top:50%;transform:translate(-50%,-50%);}
  .bell{
    position:absolute;top:-14px;right:12px;font-size:22px;
    filter:drop-shadow(0 2px 2px rgba(0,0,0,0.3));
    transform-origin:50% 0%;
  }
  .bell.ring{animation:ring 0.4s ease-in-out infinite;}
  @keyframes ring{0%,100%{transform:rotate(0deg);}25%{transform:rotate(18deg);}75%{transform:rotate(-18deg);}}

  .hero-info{flex:1;min-width:230px;z-index:1;}
  .eyebrow{
    font-family:'JetBrains Mono',monospace;
    font-size:12px;letter-spacing:2px;color:var(--ink-soft);
    text-transform:uppercase;
  }
  .now-time{
    font-family:'JetBrains Mono',monospace;
    font-size:42px;font-weight:700;color:var(--desk);line-height:1;margin:6px 0 10px;
  }
  .next-alarm{
    display:inline-flex;align-items:center;gap:8px;
    background:#fff;border-radius:12px;padding:8px 14px;
    font-weight:700;font-size:14px;
    box-shadow:inset 0 0 0 1px rgba(0,0,0,0.06);
  }
  .dot{width:10px;height:10px;border-radius:50%;flex:0 0 auto;}
  .streak-row{display:flex;gap:14px;margin-top:14px;flex-wrap:wrap;}
  .streak{
    background:#fff;border-radius:12px;padding:8px 12px;text-align:center;min-width:70px;
    box-shadow:inset 0 0 0 1px rgba(0,0,0,0.06);
  }
  .streak b{display:block;font-family:'JetBrains Mono',monospace;font-size:20px;}
  .streak span{font-size:11px;color:var(--ink-soft);}

  /* ---------- CONTROLS ---------- */
  .controls{
    display:flex;gap:10px;margin-top:18px;flex-wrap:wrap;
  }
  .btn{
    font-family:'Tajawal',sans-serif;font-weight:700;font-size:14px;
    border:none;border-radius:10px;padding:10px 16px;cursor:pointer;
    background:var(--brass);color:#2a1f05;
    box-shadow:0 4px 10px rgba(0,0,0,0.25);
    transition:transform .15s ease;
  }
  .btn:active{transform:scale(0.96);}
  .btn.ghost{background:#2c3d47;color:#f0ece0;box-shadow:inset 0 0 0 1px rgba(255,255,255,0.1);}
  .btn.small{padding:6px 12px;font-size:12px;border-radius:8px;}
  .btn.danger{background:var(--eng-dark);color:#fff;}

  /* ---------- SECTION LABEL ---------- */
  .section-title{
    color:#f0ece0;font-weight:900;font-size:18px;margin:34px 0 14px;
    display:flex;align-items:center;gap:10px;
  }
  .section-title .line{flex:1;height:1px;background:rgba(255,255,255,0.15);}

  /* ---------- LEGEND ---------- */
  .legend{display:flex;gap:16px;flex-wrap:wrap;margin-bottom:16px;}
  .legend-item{display:flex;align-items:center;gap:6px;font-size:13px;color:#cfd6d9;}
  .legend-item .dot{width:12px;height:12px;border-radius:4px;}

  /* ---------- WEEK GRID ---------- */
  .week{
    display:grid;
    grid-template-columns:repeat(7,1fr);
    gap:10px;
  }
  @media(max-width:780px){.week{grid-template-columns:repeat(2,1fr);}}
  .day-card{
    background:linear-gradient(180deg,#fffdf8,var(--paper));
    border-radius:16px;padding:12px;
    box-shadow:0 10px 20px -8px rgba(0,0,0,0.4), inset 0 0 0 1px rgba(0,0,0,0.05);
    min-height:210px;
    display:flex;flex-direction:column;gap:8px;
  }
  .day-name{
    font-weight:900;font-size:14px;text-align:center;
    padding-bottom:8px;border-bottom:1px dashed var(--paper-line);
    color:var(--desk);
  }
  .slot{
    border-radius:10px;padding:7px 8px;font-size:12px;
    display:flex;flex-direction:column;gap:3px;
    cursor:pointer;position:relative;
    border:1px solid transparent;
  }
  .slot.done{opacity:0.55;}
  .slot .row1{display:flex;justify-content:space-between;align-items:center;font-weight:700;}
  .slot .time{font-family:'JetBrains Mono',monospace;font-size:11px;}
  .slot.prog{background:rgba(63,167,150,0.16);border-color:rgba(63,167,150,0.4);color:var(--prog-dark);}
  .slot.eng{background:rgba(232,99,122,0.14);border-color:rgba(232,99,122,0.4);color:var(--eng-dark);}
  .slot.sport{background:rgba(242,153,74,0.16);border-color:rgba(242,153,74,0.4);color:var(--sport-dark);}
  .slot .check{
    width:16px;height:16px;border-radius:5px;border:2px solid currentColor;
    display:flex;align-items:center;justify-content:center;font-size:11px;flex:0 0 auto;
  }
  .add-btn{
    margin-top:auto;background:none;border:1.5px dashed var(--ink-soft);
    color:var(--ink-soft);border-radius:10px;padding:6px;font-size:12px;
    cursor:pointer;font-family:'Tajawal',sans-serif;font-weight:700;
  }
  .empty-hint{color:var(--ink-soft);font-size:11px;text-align:center;margin-top:10px;}

  /* ---------- MODAL ---------- */
  .overlay{
    position:fixed;inset:0;background:rgba(10,14,17,0.6);
    display:none;align-items:center;justify-content:center;z-index:50;padding:16px;
  }
  .overlay.show{display:flex;}
  .modal{
    background:var(--paper);border-radius:18px;padding:22px;width:100%;max-width:360px;
    box-shadow:0 20px 50px rgba(0,0,0,0.5);
  }
  .modal h3{margin:0 0 14px;color:var(--desk);}
  .field{margin-bottom:12px;}
  .field label{display:block;font-size:12px;font-weight:700;color:var(--ink-soft);margin-bottom:5px;}
  .field select, .field input[type=time]{
    width:100%;padding:9px 10px;border-radius:9px;border:1px solid var(--paper-line);
    font-family:'Tajawal',sans-serif;font-size:14px;background:#fff;color:var(--ink);
  }
  .type-picker{display:flex;gap:8px;}
  .type-opt{
    flex:1;text-align:center;padding:10px 4px;border-radius:10px;cursor:pointer;
    font-weight:700;font-size:12px;border:2px solid transparent;
  }
  .type-opt.prog{background:rgba(63,167,150,0.16);color:var(--prog-dark);}
  .type-opt.eng{background:rgba(232,99,122,0.14);color:var(--eng-dark);}
  .type-opt.sport{background:rgba(242,153,74,0.16);color:var(--sport-dark);}
  .type-opt.active{border-color:currentColor;}
  .modal-actions{display:flex;gap:8px;margin-top:16px;justify-content:flex-end;}

  /* ---------- TOAST ---------- */
  .toast{
    position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(120%);
    background:var(--desk);color:#f0ece0;padding:14px 20px;border-radius:14px;
    font-weight:700;box-shadow:0 10px 30px rgba(0,0,0,0.4);
    display:flex;align-items:center;gap:10px;z-index:100;
    transition:transform .35s cubic-bezier(.2,.9,.3,1.3);
    max-width:90vw;
  }
  .toast.show{transform:translateX(-50%) translateY(0);}
  .toast .icon{font-size:22px;}
  footer.note{text-align:center;color:#8b9499;font-size:12px;margin-top:30px;line-height:1.8;}
</style>
</head>
<body>
<div class="wrap">

  <!-- HERO -->
  <div class="hero">
    <div class="clock-shell">
      <div class="bell" id="bell">🔔</div>
      <div class="clock-face" id="clockFace">
        <div class="hand hour" id="hourHand"></div>
        <div class="hand min" id="minHand"></div>
        <div class="hand sec" id="secHand"></div>
        <div class="pin"></div>
      </div>
    </div>
    <div class="hero-info">
      <div class="eyebrow">الوقت الآن</div>
      <div class="now-time" id="digitalTime">--:--</div>
      <div class="next-alarm" id="nextAlarm"><span class="dot" style="background:var(--brass)"></span> جارٍ التحميل…</div>
      <div class="streak-row">
        <div class="streak"><b id="streakProg">0</b><span>أيام برمجة</span></div>
        <div class="streak"><b id="streakEng">0</b><span>أيام إنجليزي</span></div>
        <div class="streak"><b id="streakSport">0</b><span>ساعات رياضة</span></div>
      </div>
      <div class="controls">
        <button class="btn" id="enableNotif">🔔 تفعيل تنبيهات المتصفح</button>
        <button class="btn ghost" id="toggleSound">🔈 الصوت: تشغيل</button>
      </div>
    </div>
  </div>

  <!-- LEGEND -->
  <div class="section-title">جدول الأسبوع <div class="line"></div></div>
  <div class="legend">
    <div class="legend-item"><span class="dot" style="background:var(--prog)"></span> برمجة</div>
    <div class="legend-item"><span class="dot" style="background:var(--eng)"></span> إنجليزي</div>
    <div class="legend-item"><span class="dot" style="background:var(--sport)"></span> رياضة</div>
    <div style="flex:1"></div>
    <button class="btn small ghost" id="resetWeek">↺ جدول افتراضي</button>
  </div>

  <div class="week" id="weekGrid"></div>

  <footer class="note">
    اضغط على أي يوم لإضافة موعد، واضغط على الموعد لتعديله أو تحديد إنجازه. سيظهر تنبيه صوتي وإشعار في وقت كل موعد أثناء فتح الصفحة.
  </footer>
</div>

<!-- MODAL -->
<div class="overlay" id="overlay">
  <div class="modal">
    <h3 id="modalTitle">إضافة موعد</h3>
    <div class="field">
      <label>النوع</label>
      <div class="type-picker">
        <div class="type-opt prog" data-type="prog">💻 برمجة</div>
        <div class="type-opt eng" data-type="eng">🗣 إنجليزي</div>
        <div class="type-opt sport" data-type="sport">🏃 رياضة</div>
      </div>
    </div>
    <div class="field">
      <label>الوقت</label>
      <input type="time" id="slotTime" value="18:00">
    </div>
    <div class="field">
      <label>المدة</label>
      <select id="slotDuration">
        <option value="30">30 دقيقة</option>
        <option value="45">45 دقيقة</option>
        <option value="60" selected>ساعة</option>
        <option value="90">ساعة ونصف</option>
      </select>
    </div>
    <div class="modal-actions">
      <button class="btn danger small" id="deleteSlot" style="display:none;">حذف</button>
      <button class="btn ghost small" id="cancelModal">إلغاء</button>
      <button class="btn small" id="saveSlot">حفظ</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"><span class="icon">🔔</span><span id="toastText">تذكير!</span></div>

<script>
const DAYS = ["السبت","الأحد","الاثنين","الثلاثاء","الأربعاء","الخميس","الجمعة"];
const DAY_KEYS = ["sat","sun","mon","tue","wed","thu","fri"];
const TYPE_META = {
  prog:{label:"برمجة", icon:"💻", cls:"prog"},
  eng:{label:"إنجليزي", icon:"🗣", cls:"eng"},
  sport:{label:"رياضة", icon:"🏃", cls:"sport"}
};

let schedule = {};      // { dayKey: [ {id,type,time,duration,done} ] }
let soundOn = true;
let editing = {dayKey:null, id:null};
let firedToday = {};    // key "dayKey_id_dateStr" -> true, prevents repeat firing within same minute-day

const DEFAULT_SCHEDULE = {
  sat:  [{id:1,type:"prog",time:"17:00",duration:60,done:false}, {id:2,type:"sport",time:"19:00",duration:60,done:false}],
  sun:  [{id:1,type:"eng",time:"18:00",duration:45,done:false}],
  mon:  [{id:1,type:"prog",time:"17:00",duration:60,done:false}, {id:2,type:"sport",time:"19:00",duration:60,done:false}],
  tue:  [{id:1,type:"eng",time:"18:00",duration:45,done:false}],
  wed:  [{id:1,type:"prog",time:"17:00",duration:60,done:false}, {id:2,type:"sport",time:"19:00",duration:60,done:false}],
  thu:  [{id:1,type:"eng",time:"18:00",duration:45,done:false}],
  fri:  [{id:1,type:"prog",time:"11:00",duration:60,done:false}]
};

async function loadData(){
  try{
    const res = await window.storage.get('schedule');
    schedule = res ? JSON.parse(res.value) : JSON.parse(JSON.stringify(DEFAULT_SCHEDULE));
  }catch(e){
    schedule = JSON.parse(JSON.stringify(DEFAULT_SCHEDULE));
  }
  try{
    const s = await window.storage.get('soundOn');
    soundOn = s ? JSON.parse(s.value) : true;
  }catch(e){ soundOn = true; }
  renderWeek();
  updateSoundBtn();
}

async function saveSchedule(){
  try{ await window.storage.set('schedule', JSON.stringify(schedule)); }catch(e){}
}
async function saveSound(){
  try{ await window.storage.set('soundOn', JSON.stringify(soundOn)); }catch(e){}
}

function todayKey(){
  // JS getDay(): 0=Sun...6=Sat -> map to our DAY_KEYS order (sat..fri)
  const map = ["sun","mon","tue","wed","thu","fri","sat"];
  const jsDay = new Date().getDay();
  return map[jsDay];
}

function renderWeek(){
  const grid = document.getElementById('weekGrid');
  grid.innerHTML = "";
  const tKey = todayKey();
  DAY_KEYS.forEach((key, idx) => {
    const card = document.createElement('div');
    card.className = 'day-card';
    if(key === tKey) card.style.boxShadow = '0 0 0 3px var(--brass), 0 10px 20px -8px rgba(0,0,0,0.4)';
    const nameEl = document.createElement('div');
    nameEl.className = 'day-name';
    nameEl.textContent = DAYS[idx] + (key===tKey ? ' • اليوم' : '');
    card.appendChild(nameEl);

    const slots = (schedule[key] || []).slice().sort((a,b)=>a.time.localeCompare(b.time));
    if(slots.length === 0){
      const hint = document.createElement('div');
      hint.className = 'empty-hint';
      hint.textContent = 'لا مواعيد';
      card.appendChild(hint);
    }
    slots.forEach(slot => {
      const meta = TYPE_META[slot.type];
      const s = document.createElement('div');
      s.className = 'slot ' + meta.cls + (slot.done ? ' done':'');
      s.innerHTML = `
        <div class="row1">
          <span>${meta.icon} ${meta.label}</span>
          <span class="check">${slot.done ? '✓':''}</span>
        </div>
        <div class="time">${slot.time} · ${slot.duration} د</div>
      `;
      s.addEventListener('click', (e)=>{
        openModal(key, slot.id);
      });
      card.appendChild(s);
    });

    const addBtn = document.createElement('button');
    addBtn.className = 'add-btn';
    addBtn.textContent = '+ إضافة';
    addBtn.addEventListener('click', ()=> openModal(key, null));
    card.appendChild(addBtn);

    grid.appendChild(card);
  });
  updateStreaks();
  updateNextAlarm();
}

function updateStreaks(){
  let prog=0, eng=0, sportMinutes=0;
  Object.values(schedule).forEach(daySlots=>{
    (daySlots||[]).forEach(sl=>{
      if(sl.done){
        if(sl.type==='prog') prog++;
        if(sl.type==='eng') eng++;
        if(sl.type==='sport') sportMinutes += sl.duration;
      }
    });
  });
  document.getElementById('streakProg').textContent = prog;
  document.getElementById('streakEng').textContent = eng;
  document.getElementById('streakSport').textContent = (sportMinutes/60).toFixed(1).replace('.0','');
}

// ---------- MODAL ----------
const overlay = document.getElementById('overlay');
const typeOpts = document.querySelectorAll('.type-opt');
let selectedType = 'prog';

function openModal(dayKey, id){
  editing = {dayKey, id};
  document.getElementById('modalTitle').textContent = id ? 'تعديل الموعد' : ('إضافة موعد - ' + DAYS[DAY_KEYS.indexOf(dayKey)]);
  document.getElementById('deleteSlot').style.display = id ? 'inline-block':'none';
  let slot = null;
  if(id){
    slot = (schedule[dayKey]||[]).find(s=>s.id===id);
  }
  selectedType = slot ? slot.type : 'prog';
  typeOpts.forEach(o=> o.classList.toggle('active', o.dataset.type===selectedType));
  document.getElementById('slotTime').value = slot ? slot.time : '18:00';
  document.getElementById('slotDuration').value = slot ? String(slot.duration) : '60';
  overlay.classList.add('show');
}
function closeModal(){ overlay.classList.remove('show'); }

typeOpts.forEach(o=>{
  o.addEventListener('click', ()=>{
    selectedType = o.dataset.type;
    typeOpts.forEach(x=>x.classList.toggle('active', x===o));
  });
});

document.getElementById('cancelModal').addEventListener('click', closeModal);
overlay.addEventListener('click', (e)=>{ if(e.target===overlay) closeModal(); });

document.getElementById('saveSlot').addEventListener('click', async ()=>{
  const { dayKey, id } = editing;
  const time = document.getElementById('slotTime').value;
  const duration = parseInt(document.getElementById('slotDuration').value, 10);
  if(!schedule[dayKey]) schedule[dayKey] = [];
  if(id){
    const slot = schedule[dayKey].find(s=>s.id===id);
    if(slot){ slot.type=selectedType; slot.time=time; slot.duration=duration; }
  } else {
    const newId = Date.now();
    schedule[dayKey].push({id:newId, type:selectedType, time, duration, done:false});
  }
  await saveSchedule();
  renderWeek();
  closeModal();
});

document.getElementById('deleteSlot').addEventListener('click', async ()=>{
  const { dayKey, id } = editing;
  schedule[dayKey] = (schedule[dayKey]||[]).filter(s=>s.id!==id);
  await saveSchedule();
  renderWeek();
  closeModal();
});

// clicking a slot toggles done via long design: single click opens modal;
// we add a quick "mark done" by clicking the check circle specifically
document.getElementById('weekGrid').addEventListener('click', (e)=>{
  const checkEl = e.target.closest('.check');
  if(checkEl){
    e.stopPropagation();
  }
});

// Better: allow toggling done with a double-click on the slot
document.addEventListener('dblclick', async (e)=>{
  const slotEl = e.target.closest('.slot');
  if(!slotEl) return;
});

document.getElementById('resetWeek').addEventListener('click', async ()=>{
  schedule = JSON.parse(JSON.stringify(DEFAULT_SCHEDULE));
  await saveSchedule();
  renderWeek();
  showToast('تمت إعادة الجدول للوضع الافتراضي', '↺');
});

// ---------- CLOCK ----------
function tickClock(){
  const now = new Date();
  const h = now.getHours()%12, m = now.getMinutes(), s = now.getSeconds();
  document.getElementById('hourHand').style.transform = `rotate(${h*30 + m*0.5}deg)`;
  document.getElementById('minHand').style.transform = `rotate(${m*6}deg)`;
  document.getElementById('secHand').style.transform = `rotate(${s*6}deg)`;
  document.getElementById('digitalTime').textContent =
    now.toLocaleTimeString('ar-EG', {hour:'2-digit', minute:'2-digit', hour12:true});
  checkAlarms(now);
}
setInterval(tickClock, 1000);

function updateNextAlarm(){
  const now = new Date();
  const tKey = todayKey();
  const nowMin = now.getHours()*60 + now.getMinutes();
  let best = null;
  // check today's remaining slots first, ordered by day starting today
  const orderedKeys = [];
  const idx0 = DAY_KEYS.indexOf(tKey);
  for(let i=0;i<7;i++) orderedKeys.push(DAY_KEYS[(idx0+i)%7]);

  orderedKeys.forEach((key, offset)=>{
    (schedule[key]||[]).forEach(sl=>{
      const [hh,mm] = sl.time.split(':').map(Number);
      const slotMin = hh*60+mm;
      let dayOffset = offset;
      if(offset===0 && slotMin <= nowMin) return; // already passed today
      if(!best || dayOffset < best.dayOffset || (dayOffset===best.dayOffset && slotMin < best.slotMin)){
        best = {dayOffset, slotMin, slot:sl, dayName: DAYS[DAY_KEYS.indexOf(key)], key};
      }
    });
  });

  const el = document.getElementById('nextAlarm');
  if(!best){
    el.innerHTML = `<span class="dot" style="background:var(--brass)"></span> لا مواعيد قادمة — أضف موعدًا جديدًا`;
    return;
  }
  const meta = TYPE_META[best.slot.type];
  const color = `var(--${meta.cls==='prog'?'prog':meta.cls==='eng'?'eng':'sport'})`;
  const when = best.dayOffset===0 ? 'اليوم' : (best.dayOffset===1 ? 'غدًا' : best.dayName);
  el.innerHTML = `<span class="dot" style="background:${color}"></span> القادم: ${meta.icon} ${meta.label} — ${when} الساعة ${best.slot.time}`;
}

// ---------- ALARM CHECK ----------
function checkAlarms(now){
  const tKey = todayKey();
  const hh = String(now.getHours()).padStart(2,'0');
  const mm = String(now.getMinutes()).padStart(2,'0');
  const nowTime = `${hh}:${mm}`;
  const dateStr = now.toDateString();
  (schedule[tKey]||[]).forEach(sl=>{
    if(sl.time === nowTime && now.getSeconds() < 3){
      const fireKey = `${tKey}_${sl.id}_${dateStr}`;
      if(!firedToday[fireKey]){
        firedToday[fireKey] = true;
        triggerAlarm(sl);
      }
    }
  });
  // refresh "next alarm" line every ~30s roughly (cheap: every tick, minor cost)
  if(now.getSeconds()%15===0) updateNextAlarm();
}

function triggerAlarm(slot){
  const meta = TYPE_META[slot.type];
  showToast(`حان وقت ${meta.label}! (${slot.duration} دقيقة)`, meta.icon);
  ringBell();
  if(soundOn) playBeep();
  if(window.Notification && Notification.permission === 'granted'){
    try{
      new Notification('تذكير: ' + meta.label, { body: `حان وقت ${meta.label} الآن — استمتع بالوقت المخصص!`});
    }catch(e){}
  }
}

function ringBell(){
  const bell = document.getElementById('bell');
  bell.classList.add('ring');
  setTimeout(()=> bell.classList.remove('ring'), 2000);
}

let audioCtx = null;
function playBeep(){
  try{
    if(!audioCtx) audioCtx = new (window.AudioContext||window.webkitAudioContext)();
    const notes = [880, 1046, 880];
    notes.forEach((freq, i)=>{
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0.0001, audioCtx.currentTime + i*0.28);
      gain.gain.exponentialRampToValueAtTime(0.25, audioCtx.currentTime + i*0.28 + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + i*0.28 + 0.25);
      osc.connect(gain); gain.connect(audioCtx.destination);
      osc.start(audioCtx.currentTime + i*0.28);
      osc.stop(audioCtx.currentTime + i*0.28 + 0.26);
    });
  }catch(e){}
}

function showToast(text, icon){
  const t = document.getElementById('toast');
  document.getElementById('toastText').textContent = text;
  t.querySelector('.icon').textContent = icon || '🔔';
  t.classList.add('show');
  clearTimeout(showToast._timer);
  showToast._timer = setTimeout(()=> t.classList.remove('show'), 4500);
}

// ---------- BUTTONS ----------
document.getElementById('enableNotif').addEventListener('click', async ()=>{
  if(!window.Notification){ showToast('المتصفح لا يدعم الإشعارات', '⚠️'); return; }
  const perm = await Notification.requestPermission();
  if(perm === 'granted') showToast('تم تفعيل الإشعارات بنجاح', '✅');
  else showToast('لم يتم منح إذن الإشعارات', '⚠️');
});

document.getElementById('toggleSound').addEventListener('click', async ()=>{
  soundOn = !soundOn;
  updateSoundBtn();
  await saveSound();
});
function updateSoundBtn(){
  document.getElementById('toggleSound').textContent = soundOn ? '🔈 الصوت: تشغيل' : '🔇 الصوت: إيقاف';
}

// allow marking done: click the small check circle area precisely via delegated dblclick alt approach
// Simplify: single click on slot opens modal; add explicit "done" toggle inside modal isn't present,
// so instead: clicking directly on the check icon toggles done without opening modal.
document.getElementById('weekGrid').addEventListener('click', async (e)=>{
  const checkEl = e.target.closest('.check');
  if(!checkEl) return;
  e.stopPropagation();
  const slotEl = checkEl.closest('.slot');
  const card = checkEl.closest('.day-card');
  const dayIdx = Array.from(document.querySelectorAll('.day-card')).indexOf(card);
  const dayKey = DAY_KEYS[dayIdx];
  const time = slotEl.querySelector('.time').textContent.split(' ·')[0];
  const slotObj = (schedule[dayKey]||[]).find(s=>s.time===time);
  if(slotObj){
    slotObj.done = !slotObj.done;
    await saveSchedule();
    renderWeek();
  }
}, true);

loadData();
tickClock();
</script>
</body>
</html>
