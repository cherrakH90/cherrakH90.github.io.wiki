USER_PASS = 'Bismillah';                // كلمة مرور المستخدم
const OWNER_PASS = 'Cherrak Houari';          // كلمة مرور المالك (خاص)
const MIN_AGE = 12;                           // الحد الأدنى للعمر للمستخدمين
const OPEN_HOUR = 8;                          // يفتح عند 08:00
const CLOSE_HOUR = 22;                        // يغلق عند 22:00
const AUTO_LOCK_MS = 2 * 60 * 1000;           // قفل تلقائي بعد 2 دقيقة خمول
const STORAGE_KEYS = { APPS:'ch_apps_v1', LOG:'ch_log_v1', STATE:'ch_state_v1' };

/* ====== Block lists (يمكن تعديلها) ====== */
const BLOCKED_KEYWORDS = ['porn','sex','xxx','erotic','adult','escort','camgirl','pornhub','xvideos','xnxx','adultsc']; 
const BLOCKED_EXT = ['.jpg','.jpeg','.png','.gif','.bmp','.webp','.mp4','.mov','.avi','.mkv'];

/* ====== Initial apps (prepopulated) ====== */
const DEFAULT_APPS = [
  { id:1, title:'Google', url:'https://www.google.com' },
  { id:2, title:'X (Twitter)', url:'https://x.com' },
  { id:3, title:'YouTube', url:'https://www.youtube.com' },
  { id:4, title:'YouTube Kids', url:'https://www.youtubekids.com' },
  { id:5, title:'PayPal', url:'https://www.paypal.com' },
  { id:6, title:'Instagram', url:'https://www.instagram.com' },
  { id:7, title:'TikTok', url:'https://www.tiktok.com' },
  { id:8, title:'WhatsApp Web', url:'https://web.whatsapp.com' },
  { id:9, title:'Wikipedia', url:'https://www.wikipedia.org' },
  { id:10, title:'Stack Overflow', url:'https://stackoverflow.com' }
];

/* ====== Helpers: storage & logging ====== */
function log(type, detail=''){ 
  try{
    const arr = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOG) || '[]');
    arr.push({ t:Date.now(), time:new Date().toLocaleString(), type, detail });
    localStorage.setItem(STORAGE_KEYS.LOG, JSON.stringify(arr));
    renderLog();
  }catch(e){ console.warn('log error', e); }
}
function getApps(){ return JSON.parse(localStorage.getItem(STORAGE_KEYS.APPS) || 'null') || DEFAULT_APPS.slice(); }
function setApps(a){ localStorage.setItem(STORAGE_KEYS.APPS, JSON.stringify(a)); renderApps(); }
function setState(s){ localStorage.setItem(STORAGE_KEYS.STATE, JSON.stringify(s)); }
function getState(){ return JSON.parse(localStorage.getItem(STORAGE_KEYS.STATE) || '{}'); }

/* ====== UI references ====== */
const clockEl = document.getElementById('clock');
const gatePanel = document.getElementById('gatePanel');
const vaultPanel = document.getElementById('vaultPanel');
const appsGrid = document.getElementById('appsGrid');
const gateMsg = document.getElementById('gateMsg');
const userOpenBtn = document.getElementById('userOpenBtn');
const ownerOpenBtn = document.getElementById('ownerOpenBtn');
const lockBtn = document.getElementById('lockBtn');
const logoutBtn = document.getElementById('logoutBtn');
const ownerPanel = document.getElementById('ownerPanel');
const ownerAddApp = document.getElementById('ownerAddApp');
const ownerAppTitle = document.getElementById('ownerAppTitle');
const ownerAppUrl = document.getElementById('ownerAppUrl');
const logArea = document.getElementById('logArea');
const clearLogBtn = document.getElementById('clearLog');
const exportLogBtn = document.getElementById('exportLog');

let inactivityTimer = null;
let currentRole = null; // 'user' or 'owner' when open

/* ====== Clock update ====== */
function updateClock(){ clockEl.textContent = new Date().toLocaleTimeString(); }
setInterval(updateClock,1000); updateClock();

/* ====== Auto-lock logic ====== */
function resetInactivityTimer(){ clearInactivityTimer(); inactivityTimer = setTimeout(()=>{ doAutoLock('inactivity'); }, AUTO_LOCK_MS); }
function clearInactivityTimer(){ if(inactivityTimer){ clearTimeout(inactivityTimer); inactivityTimer = null; } }
['mousemove','keydown','touchstart'].forEach(ev => document.addEventListener(ev, ()=>{ if(getState().open) resetInactivityTimer(); }));

document.addEventListener('visibilitychange', ()=>{ if(document.hidden && getState().open) doAutoLock('tab_hidden'); });

function doAutoLock(reason){
  // close vault
  vaultPanel.classList.add('hidden');
  gatePanel.classList.remove('hidden');
  ownerPanel.classList.add('hidden');
  setState({ open:false });
  currentRole = null;
  clearInactivityTimer();
  log('auto_lock', reason);
  gateMsg.textContent = 'تم قفل الخزنة — ' + (reason==='inactivity'?'انتهاء فترة الخمول':'مغادرة الصفحة أو التبويب');
}

/* ====== Rendering apps & log ====== */
function renderApps(){
  const apps = getApps();
  appsGrid.innerHTML = '';
  apps.forEach(a=>{
    const card = document.createElement('div'); card.className='app-card';
    const thumb = document.createElement('div'); thumb.className='thumb'; thumb.textContent = (a.title||'').slice(0,2).toUpperCase();
    const meta = document.createElement('div'); meta.className='app-meta';
    meta.innerHTML = `<strong>${escapeHtml(a.title)}</strong><div class="url">${escapeHtml(a.url)}</div>`;
    const actions = document.createElement('div'); actions.className='app-actions';
    const openBtn = document.createElement('button'); openBtn.textContent = 'فتح'; openBtn.className='btn';
    openBtn.onclick = ()=> openApp(a);
    actions.appendChild(openBtn);
    // owner delete if owner open
    if(currentRole === 'owner'){
      const del = document.createElement('button'); del.textContent='حذف'; del.className='ghost';
      del.onclick = ()=> { if(confirm('حذف التطبيق؟')) { removeApp(a.id); } };
      actions.appendChild(del);
    }
    card.appendChild(thumb);
    card.appendChild(meta);
    card.appendChild(actions);
    appsGrid.appendChild(card);
  });
}

function renderLog(){
  const arr = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOG) || '[]');
  if(arr.length===0) { logArea.textContent = 'السجل فارغ'; return; }
  logArea.textContent = arr.slice().reverse().map(i=>`[${i.time}] ${i.type} — ${i.detail||''}`).join('\n');
}

/* ====== Safety checks before opening a site ====== */
function isBlockedUrl(url){
  const u = (url||'').toLowerCase();
  try{
    // block by keyword
    for(const k of BLOCKED_KEYWORDS) if(u.includes(k)) return { blocked:true, reason:'blocked_keyword', value:k };
    // block by extension (images/videos)
    for(const ext of BLOCKED_EXT) if(u.indexOf(ext) !== -1) return { blocked:true, reason:'blocked_ext', value:ext };
    return { blocked:false };
  }catch(e){ return { blocked:true, reason:'error' }; }
}

/* ====== Open app (attempt embed, fallback new tab) ====== */
function openApp(app){
  const chk = isBlockedUrl(app.url);
  if(chk.blocked){ alert('هذا المحتوى محظور لأسباب أمنية أو غير مناسبة: ' + chk.value); log('open_blocked', app.url + ' | ' + (chk.value||chk.reason)); return; }
  log('open_site', app.url);
  // try to embed in new window with iframe (some sites block embedding)
  const w = window.open('', '_blank', 'width=1000,height=700');
  try{
    w.document.write(`<title>${escapeHtml(app.title)}</title>`);
    w.document.write(`<style>body,html{margin:0;height:100%}iframe{border:none;width:100%;height:100vh}</style>`);
    w.document.write(`<iframe src="${app.url}"></iframe>`);
    w.document.close();
  }catch(e){
    // fallback
    window.open(app.url, '_blank');
  }
}

/* ====== Add / Remove apps (owner only) ====== */
function addApp(title,url){
  if(!title || !url) return alert('املأ الحقول أولاً');
  if(!/^https?:\/\//i.test(url)) url = 'https://' + url;
  const blocked = isBlockedUrl(url);
  if(blocked.blocked){ alert('لا يسمح بإضافة هذا الرابط: ' + blocked.value); return; }
  const arr = getApps();
  arr.unshift({ id: Date.now(), title:title, url:url });
  setApps(arr);
  log('app_added', title + ' | ' + url);
}
function removeApp(id){
  const arr = getApps().filter(a=>a.id !== id);
  setApps(arr);
  log('app_removed', id);
}

/* ====== Unlock flows ====== */
function promptUserOpen(){
  const pass = prompt('أدخل كلمة مرور المستخدم (Password):','');
  if(pass === null) return;
  if(pass.trim() !== USER_PASS){ gateMsg.textContent = '❌ كلمة مرور المستخدم خاطئة'; log('unlock_failed','wrong_user_pass'); return; }
  // check time
  const h = new Date().getHours();
  if(h < OPEN_HOUR || h >= CLOSE_HOUR){ gateMsg.textContent = `🚫 الخزنة تعمل فقط من ${OPEN_HOUR}:00 إلى ${CLOSE_HOUR}:00`; log('unlock_failed','outside_hours'); return; }
  // check age
  const ageStr = prompt('أدخل عمرك (سنة):','');
  const age = Number(ageStr);
  if(isNaN(age) || age < MIN_AGE){ gateMsg.textContent = `🚫 ممنوع — العمر أقل من ${MIN_AGE}`; log('unlock_failed','age_'+ageStr); return; }
  // success
  gateMsg.textContent = '';
  openVaultAs('user');
}

function promptOwnerOpen(){
  const pass = prompt('أدخل كلمة مرور المالك (Owner password):','');
  if(pass === null) return;
  if(pass.trim() !== OWNER_PASS){ gateMsg.textContent = '❌ كلمة مرور المالك خاطئة'; log('owner_failed','wrong_owner_pass'); return; }
  gateMsg.textContent = '';
  openVaultAs('owner');
}

function openVaultAs(role){
  currentRole = role;
  gatePanel.classList.add('hidden');
  vaultPanel.classList.remove('hidden');
  // show owner panel only if owner
  if(role === 'owner') ownerPanel.classList.remove('hidden'); else ownerPanel.classList.add('hidden');
  setState({ open:true, role:role, openedAt:Date.now() });
  log(role === 'owner' ? 'owner_unlock' : 'unlock_success', 'role:' + role);
  renderApps();
  renderLog();
  resetInactivityTimer();
}

/* ====== Lock & Logout ====== */
lockBtn.addEventListener('click', ()=>{ doAutoLock('manual_lock'); });
logoutBtn.addEventListener('click', ()=>{ doAutoLock('user_logout'); });

/* ====== Owner add app handler ====== */
ownerAddApp && ownerAddApp.addEventListener('click', ()=>{
  const t = ownerAppTitle.value.trim(); const u = ownerAppUrl.value.trim();
  if(!t || !u) return alert('املأ الاسم والرابط');
  addApp(t,u);
  ownerAppTitle.value = ''; ownerAppUrl.value = '';
});

/* ====== clear/export logs ====== */
clearLogBtn.addEventListener('click', ()=>{
  if(!confirm('تأكيد مسح السجل؟')) return;
  localStorage.removeItem(STORAGE_KEYS.LOG);
  renderLog();
  log('log_cleared','by_user');
});
exportLogBtn.addEventListener('click', ()=>{
  const arr = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOG) || '[]');
  const blob = new Blob([JSON.stringify(arr, null, 2)], { type:'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a'); a.href = url; a.download = 'cherrak_audit_log.json'; a.click(); URL.revokeObjectURL(url);
});

/* ====== Utilities ====== */
function escapeHtml(s){ return (s+'').replace(/[&<>"']/g, (m)=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m])); }

/* ====== Init on load ====== */
(function init(){
  // ensure apps saved (first time)
  if(!localStorage.getItem(STORAGE_KEYS.APPS)) localStorage.setItem(STORAGE_KEYS.APPS, JSON.stringify(DEFAULT_APPS));
  renderApps();
  renderLog();
  // restore state => keep locked on reload for security
  setState({ open:false });
  // attach buttons
  userOpenBtn.addEventListener('click', promptUserOpen);
  ownerOpenBtn.addEventListener('click', promptOwnerOpen);
  // protection: prevent adding media types by drag/drop etc.
  window.addEventListener('dragover', e=>e.preventDefault());
  window.addEventListener('drop', e=>{ e.preventDefault(); alert('لا يمكن سحب/إسقاط ملفات هنا.'); });
})();
