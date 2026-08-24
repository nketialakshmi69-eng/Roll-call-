# Roll-call
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1">
<title>Roll Call — Attendance &amp; Sales Check-in</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#E8A23D">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Roll Call">
<link rel="apple-touch-icon" href="icon180.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@500;600&display=swap" rel="stylesheet">

<!-- ====================================================================
     FIREBASE SETUP — READ THIS FIRST
     ====================================================================
     This app needs a free Firebase project to store its data (shops,
     check-ins, sales). Without it, nothing will save.

     1. Go to https://console.firebase.google.com and create a project
        (free "Spark" plan is enough).
     2. In your project, go to Build > Firestore Database > Create database.
        Start in "test mode" for now (you can lock it down later).
     3. Go to Project settings (gear icon) > General > scroll to "Your apps"
        > click the "</>" (web) icon > register the app (any nickname).
     4. Firebase will show you a firebaseConfig object. Copy it and paste
        it below, replacing the placeholder values.
     5. In Firestore > Rules, paste the rules from firestore-rules.txt
        (provided alongside this file), then click Publish.
     ==================================================================== -->
<script>
  const firebaseConfig = {
    apiKey: "PASTE_YOUR_API_KEY_HERE",
    authDomain: "PASTE_YOUR_PROJECT.firebaseapp.com",
    projectId: "PASTE_YOUR_PROJECT_ID",
    storageBucket: "PASTE_YOUR_PROJECT.appspot.com",
    messagingSenderId: "PASTE_YOUR_SENDER_ID",
    appId: "PASTE_YOUR_APP_ID"
  };
</script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>

<style>
  :root{
    --bg:#1E2126; --surface:#282C33; --surface-2:#31363E;
    --line: rgba(237,235,227,0.10); --line-strong: rgba(237,235,227,0.18);
    --paper:#EDEBE3; --paper-dim:#A8A69C; --paper-faint:#75746D;
    --amber:#E8A23D; --amber-ink:#402C0C;
    --green:#4C9A6A; --green-deep:#1C3A28;
    --red:#C1503F; --red-deep:#3E1912;
    --flag:#B27FD1; --flag-deep:#2E2338;
    --blue:#5B93B2; --blue-deep:#1C2F3A;
    --radius:10px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{background:var(--bg); color:var(--paper); font-family:'IBM Plex Sans', sans-serif; min-height:100vh; -webkit-font-smoothing:antialiased;}
  .wrap{max-width:640px;margin:0 auto;padding:0 0 80px;}
  header.top{padding:28px 20px 18px; border-bottom:1px solid var(--line); position:relative;}
  header.top::before{content:""; position:absolute; left:0; top:0; bottom:0; width:5px; background:repeating-linear-gradient(45deg, var(--amber), var(--amber) 6px, transparent 6px, transparent 12px);}
  .brand-row{display:flex; align-items:baseline; justify-content:space-between; gap:12px; flex-wrap:wrap;}
  h1{font-family:'Barlow Condensed', sans-serif; font-weight:700; letter-spacing:0.04em; text-transform:uppercase; font-size:30px; margin:0;}
  .biz-name{background:none;border:none;color:var(--paper); font-family:'Barlow Condensed', sans-serif; font-weight:600; letter-spacing:0.03em; text-transform:uppercase; font-size:13px; color:var(--paper-dim); padding:2px 0; border-bottom:1px dashed transparent; max-width:220px;}
  .biz-name:focus{outline:none; border-bottom:1px dashed var(--amber); color:var(--paper);}
  .today-date{font-family:'IBM Plex Mono', monospace; font-size:13px; color:var(--paper-dim); margin-top:6px;}
  nav.tabs{display:flex; gap:0; margin-top:20px; border:1px solid var(--line-strong); border-radius:var(--radius); overflow:hidden; flex-wrap:wrap;}
  nav.tabs button{flex:1; min-width:70px; padding:11px 4px; background:var(--surface); color:var(--paper-dim); border:none; font-family:'Barlow Condensed', sans-serif; font-size:13px; font-weight:600; letter-spacing:0.02em; text-transform:uppercase; cursor:pointer; border-right:1px solid var(--line-strong);}
  nav.tabs button:last-child{border-right:none;}
  nav.tabs button.active{background:var(--amber); color:var(--amber-ink);}
  main{padding:20px;}
  .view{display:none;}
  .view.active{display:block;}
  .notice{background:var(--surface); border:1px solid var(--line-strong); border-left:3px solid var(--amber); border-radius:var(--radius); padding:12px 14px; font-size:13px; color:var(--paper-dim); margin-bottom:18px; line-height:1.5;}
  .notice.error{border-left-color:var(--red); color:var(--red);}
  .field-label{font-size:12px; color:var(--paper-faint); margin-bottom:6px; display:block; text-transform:uppercase; letter-spacing:0.05em; font-family:'Barlow Condensed', sans-serif;}
  .field{margin-bottom:16px;}
  .field input, .field select, .field textarea{width:100%; background:var(--surface); border:1px solid var(--line-strong); border-radius:var(--radius); padding:12px; color:var(--paper); font-family:'IBM Plex Sans', sans-serif; font-size:15px;}
  .field input:focus, .field select:focus, .field textarea:focus{outline:none; border-color:var(--amber);}
  .field select{appearance:none; -webkit-appearance:none; background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='16' height='16' fill='%23A8A69C'><path d='M4 6l4 4 4-4' stroke='%23A8A69C' stroke-width='1.5' fill='none'/></svg>"); background-repeat:no-repeat; background-position:right 12px center;}
  .field-row{display:flex; gap:10px;}
  .field-row .field{flex:1;}
  .btn{background:var(--amber); color:var(--amber-ink); border:none; border-radius:var(--radius); padding:12px 18px; font-family:'Barlow Condensed', sans-serif; font-weight:700; font-size:14px; text-transform:uppercase; letter-spacing:0.03em; cursor:pointer; white-space:nowrap;}
  .btn:disabled{opacity:0.4; cursor:not-allowed;}
  .btn.ghost{background:transparent; color:var(--paper-dim); border:1px solid var(--line-strong);}
  .btn.small{padding:7px 12px; font-size:12px; border-radius:7px;}
  .btn.danger-ghost{color:var(--red); border-color:var(--red);}
  .btn.full{width:100%;}
  .photo-preview{width:100%; aspect-ratio:4/3; background:var(--surface); border:1px dashed var(--line-strong); border-radius:var(--radius); display:flex; align-items:center; justify-content:center; overflow:hidden; margin-bottom:12px; color:var(--paper-faint); font-size:13px; text-align:center;}
  .photo-preview img{width:100%; height:100%; object-fit:cover;}
  .status-line{display:flex; align-items:flex-start; gap:8px; padding:11px 12px; border-radius:8px; font-size:13px; margin-bottom:12px; border:1px solid var(--line-strong); line-height:1.5;}
  .status-line.ok{border-color:var(--green); color:var(--green); background:var(--green-deep);}
  .status-line.warn{border-color:var(--flag); color:var(--flag); background:var(--flag-deep);}
  .status-line.wait{color:var(--paper-faint);}
  .consent-note{font-size:12px; color:var(--paper-faint); margin:-6px 0 12px; line-height:1.5;}
  .card{background:var(--surface); border:1px solid var(--line); border-radius:var(--radius); padding:16px; margin-bottom:14px;}
  .section-label{font-family:'Barlow Condensed', sans-serif; text-transform:uppercase; letter-spacing:0.08em; font-size:13px; color:var(--paper-faint); margin:22px 0 10px; display:flex; align-items:center; gap:8px;}
  .section-label::after{content:""; flex:1; height:1px; background:var(--line);}
  .shop-item{display:flex; align-items:center; justify-content:space-between; gap:10px; background:var(--surface); border:1px solid var(--line); border-radius:var(--radius); padding:12px 14px; margin-bottom:8px;}
  .shop-item .n{font-size:15px; font-weight:500;}
  .shop-item .coords{font-family:'IBM Plex Mono', monospace; font-size:12px; color:var(--paper-faint); margin-top:2px;}
  .empty{text-align:center; padding:40px 16px; color:var(--paper-faint); font-size:14px; border:1px dashed var(--line-strong); border-radius:var(--radius);}
  .empty .big{font-family:'Barlow Condensed', sans-serif; font-size:20px; color:var(--paper-dim); text-transform:uppercase; margin-bottom:6px;}
  .stat-row{display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-bottom:20px;}
  .stat{background:var(--surface); border-radius:var(--radius); padding:12px 6px; text-align:center; border:1px solid var(--line);}
  .stat .n{font-family:'Barlow Condensed', sans-serif; font-size:26px; font-weight:700; line-height:1;}
  .stat .l{font-size:10px; letter-spacing:0.06em; text-transform:uppercase; color:var(--paper-faint); margin-top:5px;}
  .stat.ok .n{color:var(--green);} .stat.flag .n{color:var(--flag);} .stat.blue .n{color:var(--blue);}
  .hist-controls{display:flex; align-items:center; gap:8px; margin-bottom:16px; flex-wrap:wrap;}
  .hist-controls input[type=date], .hist-controls select{flex:1; min-width:130px; background:var(--surface); border:1px solid var(--line-strong); border-radius:var(--radius); padding:10px 12px; color:var(--paper); font-family:'IBM Plex Mono', monospace; font-size:13px; color-scheme: dark;}
  .row-between{display:flex; align-items:center; justify-content:space-between; gap:10px;}
  a.export-link{color:var(--amber); text-decoration:none; font-size:12px;}
  .checkin-row{display:flex; align-items:center; gap:12px; background:var(--surface); border:1px solid var(--line); border-radius:var(--radius); padding:12px 14px; margin-bottom:8px;}
  .checkin-row .avatar{width:44px; height:44px; border-radius:50%; overflow:hidden; flex-shrink:0; background:var(--surface-2);}
  .checkin-row .avatar img{width:100%; height:100%; object-fit:cover;}
  .checkin-row .info{flex:1; min-width:0;}
  .checkin-row .name{font-size:15px; font-weight:500;}
  .checkin-row .sub{font-size:12px; color:var(--paper-faint); margin-top:2px; font-family:'IBM Plex Mono', monospace;}
  .stamp-tag{display:inline-flex; align-items:center; gap:5px; font-family:'IBM Plex Mono', monospace; font-size:11px; font-weight:600; letter-spacing:0.03em; text-transform:uppercase; padding:3px 8px; border-radius:4px; border:1.5px solid; flex-shrink:0;}
  .stamp-tag.ok{color:var(--green); border-color:var(--green); background:var(--green-deep);}
  .stamp-tag.flag{color:var(--flag); border-color:var(--flag); background:var(--flag-deep);}
  .toast{position:fixed; bottom:20px; left:50%; transform:translateX(-50%) translateY(8px); background:var(--surface-2); border:1px solid var(--line-strong); color:var(--paper); padding:10px 16px; border-radius:8px; font-size:13px; opacity:0; pointer-events:none; transition:opacity .2s ease, transform .2s ease; z-index:50; max-width:80%; text-align:center;}
  .toast.show{opacity:1; transform:translateX(-50%) translateY(0);}
  .loading{text-align:center; padding:60px 20px; color:var(--paper-faint); font-size:14px;}
  .geo-status{font-size:12px; color:var(--paper-faint); margin-top:8px; font-family:'IBM Plex Mono', monospace;}
  .admin-bar{display:flex; align-items:center; justify-content:flex-end; margin-bottom:12px;}
  .lock-btn{background:none; border:none; color:var(--paper-faint); font-size:12px; cursor:pointer; display:flex; align-items:center; gap:5px; font-family:'IBM Plex Mono', monospace;}
  .modal-overlay{position:fixed; inset:0; background:rgba(10,11,13,0.75); display:none; align-items:flex-end; justify-content:center; z-index:100;}
  .modal-overlay.show{display:flex;}
  .modal{background:var(--bg); border-top:1px solid var(--line-strong); border-radius:16px 16px 0 0; padding:22px 20px 28px; width:100%; max-width:640px; position:relative;}
  .modal h2{font-family:'Barlow Condensed', sans-serif; text-transform:uppercase; font-size:20px; margin:0 0 4px;}
  .modal .sub{font-size:13px; color:var(--paper-faint); margin-bottom:18px; line-height:1.5;}
  .modal-actions{display:flex; gap:10px; margin-top:16px;}
  .modal-actions .btn{flex:1;}
  .pin-error{font-size:12px; color:var(--red); margin-top:-8px; margin-bottom:14px; display:none;}
  .pin-error.show{display:block;}
  .approve-btn{background:transparent; border:1.5px solid var(--green); color:var(--green); border-radius:6px; padding:5px 9px; font-size:11px; font-family:'Barlow Condensed', sans-serif; font-weight:700; text-transform:uppercase; cursor:pointer; flex-shrink:0;}
  .tag-approved{color:var(--green); border-color:var(--green); background:var(--green-deep);}
  .sale-row{display:flex; align-items:center; gap:12px; background:var(--surface); border:1px solid var(--line); border-radius:var(--radius); padding:12px 14px; margin-bottom:8px;}
  .sale-row .units{font-family:'Barlow Condensed', sans-serif; font-size:22px; font-weight:700; color:var(--blue); min-width:44px; text-align:center;}
  .sale-row .info{flex:1; min-width:0;}
  .sale-row .name{font-size:15px; font-weight:500;}
  .sale-row .sub{font-size:12px; color:var(--paper-faint); margin-top:2px; font-family:'IBM Plex Mono', monospace;}
  .config-warning{background:var(--red-deep); border:1px solid var(--red); color:var(--paper); border-radius:var(--radius); padding:16px; margin:20px; font-size:14px; line-height:1.6;}
  .config-warning code{background:rgba(0,0,0,0.3); padding:2px 6px; border-radius:4px; font-family:'IBM Plex Mono', monospace; font-size:12px;}
</style>
</head>
<body>
<div class="wrap">
  <div id="configWarning"></div>
  <header class="top">
    <div class="brand-row">
      <h1>Roll Call</h1>
      <input class="biz-name" id="bizName" placeholder="Your business name" maxlength="40">
    </div>
    <div class="today-date" id="todayDate"></div>
    <nav class="tabs">
      <button class="active" data-view="checkin">Check in</button>
      <button data-view="sales">Sales</button>
      <button data-view="shops">Shops</button>
      <button data-view="dashboard">Dashboard</button>
    </nav>
  </header>

  <main>
    <div id="loading" class="loading">Loading…</div>

    <section class="view active" id="view-checkin">
      <div class="notice">This link is shared — admins can see every name, photo, and location submitted here. Your location is only requested when you tap "Share my location" below, and only used to confirm you're at the shop.</div>

      <div class="field">
        <span class="field-label">Your name</span>
        <input type="text" id="ciName" placeholder="Full name" maxlength="50">
      </div>

      <div class="field">
        <span class="field-label">Shop you're working at</span>
        <select id="ciShopSelect"></select>
      </div>

      <div class="field">
        <span class="field-label">Shift</span>
        <select id="ciShift">
          <option value="Morning">Morning</option>
          <option value="Afternoon">Afternoon</option>
          <option value="Evening">Evening</option>
          <option value="Night">Night</option>
        </select>
      </div>

      <span class="field-label">Live photo</span>
      <div class="photo-preview" id="photoPreview"><span>No photo yet</span></div>
      <input type="file" accept="image/*" capture="user" id="photoInput" style="display:none;">
      <button class="btn ghost full" id="takePhotoBtn" style="margin-bottom:16px;">Take live photo</button>

      <span class="field-label">Location</span>
      <div id="geoLine" class="status-line wait">Not shared yet.</div>
      <div class="consent-note">Tapping the button below will ask your phone for permission to share your live location, just this once. It's used only to confirm you're within range of the shop.</div>
      <button class="btn ghost full" id="shareLocBtn" style="margin-bottom:16px;">Share my location</button>

      <button class="btn full" id="submitCheckinBtn" disabled>Check in</button>
    </section>

    <section class="view" id="view-sales">
      <div class="notice">Log units sold during your shift. You can add more than one entry per day.</div>
      <div class="field">
        <span class="field-label">Your name</span>
        <input type="text" id="saleName" placeholder="Full name" maxlength="50">
      </div>
      <div class="field">
        <span class="field-label">Shop</span>
        <select id="saleShopSelect"></select>
      </div>
      <div class="field-row">
        <div class="field">
          <span class="field-label">Units sold</span>
          <input type="number" id="saleUnits" min="1" step="1" placeholder="e.g. 12">
        </div>
        <div class="field">
          <span class="field-label">Item / note (optional)</span>
          <input type="text" id="saleNote" placeholder="e.g. sachet water" maxlength="60">
        </div>
      </div>
      <button class="btn full" id="submitSaleBtn">Add sale</button>

      <div class="section-label">Today's entries</div>
      <div id="saleTodayList"></div>
    </section>

    <section class="view" id="view-shops">
      <div class="admin-bar"><button class="lock-btn" id="lockBtnShops">&#128274; Lock</button></div>
      <div class="section-label">Add a shop</div>
      <div class="card">
        <div class="field">
          <span class="field-label">Shop name</span>
          <input type="text" id="shopName" placeholder="e.g. Osu branch">
        </div>
        <div class="field-row">
          <div class="field">
            <span class="field-label">Latitude</span>
            <input type="text" id="shopLat" placeholder="5.6037" inputmode="decimal">
          </div>
          <div class="field">
            <span class="field-label">Longitude</span>
            <input type="text" id="shopLng" placeholder="-0.1870" inputmode="decimal">
          </div>
        </div>
        <div class="field">
          <span class="field-label">Check-in radius (meters)</span>
          <input type="number" id="shopRadius" value="100" min="10" step="10">
        </div>
        <div id="shopGeoStatus" class="geo-status"></div>
        <div style="display:flex; gap:10px; margin-top:14px;">
          <button class="btn ghost" id="useCurrentLocBtn" style="flex:1;">Use my location</button>
          <button class="btn" id="saveShopBtn" style="flex:1;">Add shop</button>
        </div>
      </div>
      <div class="section-label">Your shops</div>
      <div id="shopList"></div>
      <div class="section-label">Admin PIN</div>
      <div class="card row-between">
        <div style="font-size:13px; color:var(--paper-dim);" id="pinStatusText">Loading…</div>
        <button class="btn small ghost" id="changePinBtn">Change PIN</button>
      </div>
    </section>

    <section class="view" id="view-dashboard">
      <div class="admin-bar"><button class="lock-btn" id="lockBtnDash">&#128274; Lock</button></div>
      <div class="hist-controls">
        <input type="date" id="dashDate">
        <select id="dashShopFilter"></select>
      </div>
      <div id="dashResult"></div>
    </section>
  </main>
</div>
<div class="toast" id="toast"></div>

<div class="modal-overlay" id="pinOverlay">
  <div class="modal">
    <h2 id="pinModalTitle">Enter admin PIN</h2>
    <div class="sub" id="pinModalSub">This section is for admins only.</div>
    <div class="field">
      <input type="password" inputmode="numeric" id="pinInput1" placeholder="PIN" maxlength="8">
    </div>
    <div class="field" id="pinConfirmWrap" style="display:none;">
      <input type="password" inputmode="numeric" id="pinInput2" placeholder="Confirm PIN" maxlength="8">
    </div>
    <div class="pin-error" id="pinError">That PIN doesn't match. Try again.</div>
    <div class="modal-actions">
      <button class="btn ghost" id="pinCancelBtn">Cancel</button>
      <button class="btn" id="pinSubmitBtn">Continue</button>
    </div>
  </div>
</div>

<script>
// ---- Firebase init & storage shim (mirrors window.storage.get/set/list shape) ----
let fbReady = false;
let db = null;
try{
  if(firebaseConfig.apiKey && firebaseConfig.apiKey.indexOf('PASTE_') === -1){
    firebase.initializeApp(firebaseConfig);
    db = firebase.firestore();
    fbReady = true;
  }
}catch(e){ console.error('Firebase init failed', e); fbReady = false; }

if(!fbReady){
  document.getElementById('configWarning').innerHTML = `
    <div class="config-warning">
      <strong>Firebase isn't configured yet.</strong><br><br>
      Open this file in a text editor and replace the placeholder values in
      <code>firebaseConfig</code> near the top with your real Firebase project
      keys. See the setup instructions in the comment above that block.
      Nothing will save until this is done.
    </div>`;
}

const store = {
  async get(collection, id){
    if(!fbReady) return null;
    const doc = await db.collection(collection).doc(id).get();
    return doc.exists ? doc.data() : null;
  },
  async set(collection, id, data){
    if(!fbReady) return false;
    await db.collection(collection).doc(id).set(data);
    return true;
  },
  async queryByDate(collection, dateKey, shopId){
    if(!fbReady) return [];
    let q = db.collection(collection).where('date', '==', dateKey);
    const snap = await q.get();
    let results = [];
    snap.forEach(doc => results.push({ id: doc.id, ...doc.data() }));
    if(shopId && shopId !== 'all') results = results.filter(r => r.shopId === shopId);
    return results;
  }
};

let shops = [];
let checkinsCache = {};
let salesCache = {};
let ciPhoto = null, ciLat = null, ciLng = null;
let adminPin = null;
let pinUnlocked = false;
let pinPendingView = null;
let pinMode = 'enter';

function todayKey(d = new Date()){
  const y = d.getFullYear(), m = String(d.getMonth()+1).padStart(2,'0'), day = String(d.getDate()).padStart(2,'0');
  return `${y}-${m}-${day}`;
}
function fmtDateLong(key){
  const [y,m,d] = key.split('-').map(Number);
  return new Date(y, m-1, d).toLocaleDateString(undefined, { weekday:'long', year:'numeric', month:'long', day:'numeric' });
}
function escapeHtml(s){ const d = document.createElement('div'); d.textContent = s; return d.innerHTML; }
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  clearTimeout(showToast._t);
  showToast._t = setTimeout(()=>t.classList.remove('show'), 2200);
}
function haversine(lat1,lng1,lat2,lng2){
  const R = 6371000, toRad = x => x * Math.PI/180;
  const dLat = toRad(lat2-lat1), dLng = toRad(lng2-lng1);
  const a = Math.sin(dLat/2)**2 + Math.cos(toRad(lat1))*Math.cos(toRad(lat2))*Math.sin(dLng/2)**2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
}
function compressImage(file){
  return new Promise((resolve, reject)=>{
    const img = new Image();
    const reader = new FileReader();
    reader.onload = ev=>{
      img.onload = ()=>{
        const maxW = 480;
        const scale = Math.min(1, maxW / img.width);
        const canvas = document.createElement('canvas');
        canvas.width = img.width * scale;
        canvas.height = img.height * scale;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        resolve(canvas.toDataURL('image/jpeg', 0.6));
      };
      img.onerror = reject;
      img.src = ev.target.result;
    };
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}
function requestLiveLocation(onResult){
  if(!navigator.geolocation){ onResult('unsupported', null); return; }
  navigator.geolocation.getCurrentPosition(
    pos => onResult(null, { lat: pos.coords.latitude, lng: pos.coords.longitude, accuracy: pos.coords.accuracy }),
    err => onResult(err && err.code ? err.code : 'unknown', null),
    { enableHighAccuracy:true, timeout:20000, maximumAge:0 }
  );
}
function geoErrorMessage(code){
  if(code === 1) return "Location permission was denied. Check your browser's site settings and allow location for this page, then try again.";
  if(code === 2) return "Your device couldn't determine a location right now. Try moving somewhere with a clearer GPS or Wi-Fi signal.";
  if(code === 3) return "Getting your location timed out. Try again — it sometimes takes a couple of tries indoors.";
  if(code === 'unsupported') return 'Location is not available on this browser or device.';
  return "Couldn't get your location. Try again.";
}

async function loadAll(){
  if(fbReady){
    try{ const meta = await store.get('meta', 'config'); if(meta){ document.getElementById('bizName').value = meta.bizName || ''; adminPin = meta.adminPin || null; } }catch(e){}
    try{
      const snap = await db.collection('shops').get();
      shops = [];
      snap.forEach(doc => shops.push({ id: doc.id, ...doc.data() }));
    }catch(e){ shops = []; }
  }
  document.getElementById('todayDate').textContent = fmtDateLong(todayKey());
  document.getElementById('loading').style.display = 'none';
  renderShopSelects();
  renderShopList();
  renderPinStatus();
  renderSaleTodayList();
}

async function saveMeta(){
  const bizName = document.getElementById('bizName').value.trim();
  await store.set('meta', 'config', { bizName, adminPin });
}
function renderPinStatus(){
  document.getElementById('pinStatusText').textContent = adminPin ? 'An admin PIN is set.' : 'No admin PIN set yet — anyone can open Shops and Dashboard.';
}

async function loadCheckinsFor(dateKey){
  if(checkinsCache[dateKey]) return checkinsCache[dateKey];
  checkinsCache[dateKey] = await store.queryByDate('checkins', dateKey);
  return checkinsCache[dateKey];
}
async function loadSalesFor(dateKey){
  if(salesCache[dateKey]) return salesCache[dateKey];
  salesCache[dateKey] = await store.queryByDate('sales', dateKey);
  return salesCache[dateKey];
}

document.getElementById('bizName').addEventListener('change', saveMeta);

function activateView(view){
  document.querySelectorAll('nav.tabs button').forEach(b=>b.classList.toggle('active', b.dataset.view===view));
  document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
  document.getElementById('view-'+view).classList.add('active');
  if(view === 'dashboard') renderDashboard();
  if(view === 'sales') renderSaleTodayList();
}
document.querySelectorAll('nav.tabs button').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    const view = btn.dataset.view;
    if((view === 'shops' || view === 'dashboard') && !pinUnlocked){
      openPinModal(adminPin ? 'enter' : 'setup', view);
      return;
    }
    activateView(view);
  });
});

function openPinModal(mode, pendingView){
  pinMode = mode;
  pinPendingView = pendingView;
  document.getElementById('pinInput1').value = '';
  document.getElementById('pinInput2').value = '';
  document.getElementById('pinError').classList.remove('show');
  if(mode === 'setup'){
    document.getElementById('pinModalTitle').textContent = 'Set an admin PIN';
    document.getElementById('pinModalSub').textContent = "Create a PIN to protect Shops and Dashboard. Treat this as a deterrent, not a lock.";
    document.getElementById('pinConfirmWrap').style.display = 'block';
  } else {
    document.getElementById('pinModalTitle').textContent = 'Enter admin PIN';
    document.getElementById('pinModalSub').textContent = 'This section is for admins only.';
    document.getElementById('pinConfirmWrap').style.display = 'none';
  }
  document.getElementById('pinOverlay').classList.add('show');
  setTimeout(()=> document.getElementById('pinInput1').focus(), 50);
}
function closePinModal(){ document.getElementById('pinOverlay').classList.remove('show'); }
document.getElementById('pinCancelBtn').addEventListener('click', closePinModal);
document.getElementById('pinSubmitBtn').addEventListener('click', async ()=>{
  const v1 = document.getElementById('pinInput1').value.trim();
  const err = document.getElementById('pinError');
  err.classList.remove('show');
  if(!v1){ err.textContent = 'Enter a PIN.'; err.classList.add('show'); return; }
  if(pinMode === 'setup'){
    const v2 = document.getElementById('pinInput2').value.trim();
    if(v1 !== v2){ err.textContent = "That PIN doesn't match. Try again."; err.classList.add('show'); return; }
    adminPin = v1;
    await saveMeta();
    renderPinStatus();
    pinUnlocked = true;
    closePinModal();
    if(pinPendingView) activateView(pinPendingView);
    showToast('Admin PIN set');
  } else {
    if(v1 !== adminPin){ err.textContent = 'Wrong PIN. Try again.'; err.classList.add('show'); return; }
    pinUnlocked = true;
    closePinModal();
    if(pinPendingView) activateView(pinPendingView);
  }
});
function relock(){ pinUnlocked = false; activateView('checkin'); showToast('Locked'); }
document.getElementById('lockBtnShops').addEventListener('click', relock);
document.getElementById('lockBtnDash').addEventListener('click', relock);
document.getElementById('changePinBtn').addEventListener('click', ()=> openPinModal('setup', null));

function renderShopSelects(){
  const ciSel = document.getElementById('ciShopSelect');
  const saleSel = document.getElementById('saleShopSelect');
  const dashSel = document.getElementById('dashShopFilter');
  const opts = shops.length === 0
    ? `<option value="">No shops set up yet</option>`
    : shops.map(s=>`<option value="${s.id}">${escapeHtml(s.name)}</option>`).join('');
  ciSel.innerHTML = opts;
  saleSel.innerHTML = opts;
  dashSel.innerHTML = `<option value="all">All shops</option>` + shops.map(s=>`<option value="${s.id}">${escapeHtml(s.name)}</option>`).join('');
  updateSubmitState();
}

function renderShopList(){
  const list = document.getElementById('shopList');
  if(shops.length === 0){
    list.innerHTML = `<div class="empty"><div class="big">No shops yet</div>Add one above so check-ins can be verified against its location.</div>`;
    return;
  }
  list.innerHTML = shops.map(s=>`
    <div class="shop-item">
      <div><div class="n">${escapeHtml(s.name)}</div><div class="coords">${s.lat.toFixed(5)}, ${s.lng.toFixed(5)} · ${s.radius}m radius</div></div>
      <button class="btn small danger-ghost" data-id="${s.id}">Remove</button>
    </div>
  `).join('');
  list.querySelectorAll('button[data-id]').forEach(btn=>{
    btn.addEventListener('click', async ()=>{
      const s = shops.find(x=>x.id===btn.dataset.id);
      if(!confirm(`Remove "${s.name}"? Past records at this shop are kept.`)) return;
      await db.collection('shops').doc(s.id).delete();
      shops = shops.filter(x=>x.id!==btn.dataset.id);
      renderShopList(); renderShopSelects();
    });
  });
}

document.getElementById('useCurrentLocBtn').addEventListener('click', ()=>{
  const status = document.getElementById('shopGeoStatus');
  const btn = document.getElementById('useCurrentLocBtn');
  status.textContent = 'Getting your current location…';
  btn.disabled = true;
  requestLiveLocation((err, loc)=>{
    btn.disabled = false;
    if(err){ status.textContent = geoErrorMessage(err); return; }
    document.getElementById('shopLat').value = loc.lat.toFixed(6);
    document.getElementById('shopLng').value = loc.lng.toFixed(6);
    status.textContent = `Location captured (±${Math.round(loc.accuracy)}m accuracy).`;
  });
});

document.getElementById('saveShopBtn').addEventListener('click', async ()=>{
  const name = document.getElementById('shopName').value.trim();
  const lat = parseFloat(document.getElementById('shopLat').value);
  const lng = parseFloat(document.getElementById('shopLng').value);
  const radius = parseInt(document.getElementById('shopRadius').value, 10) || 100;
  if(!name){ showToast('Enter a shop name'); return; }
  if(isNaN(lat) || isNaN(lng)){ showToast('Enter a valid latitude and longitude, or use "Use my location"'); return; }
  const id = 's_'+Date.now()+'_'+Math.random().toString(36).slice(2,6);
  const shop = { id, name, lat, lng, radius };
  await db.collection('shops').doc(id).set({ name, lat, lng, radius });
  shops.push(shop);
  document.getElementById('shopName').value = '';
  document.getElementById('shopLat').value = '';
  document.getElementById('shopLng').value = '';
  document.getElementById('shopRadius').value = 100;
  document.getElementById('shopGeoStatus').textContent = '';
  renderShopList(); renderShopSelects();
  showToast('Shop added');
});

document.getElementById('ciName').addEventListener('input', updateSubmitState);
document.getElementById('ciShopSelect').addEventListener('change', updateSubmitState);
document.getElementById('takePhotoBtn').addEventListener('click', ()=> document.getElementById('photoInput').click());
document.getElementById('photoInput').addEventListener('change', async e=>{
  const file = e.target.files[0];
  if(!file) return;
  try{
    ciPhoto = await compressImage(file);
    document.getElementById('photoPreview').innerHTML = `<img src="${ciPhoto}" alt="">`;
    updateSubmitState();
  }catch(err){ showToast("Couldn't process that photo"); }
});

document.getElementById('shareLocBtn').addEventListener('click', ()=>{
  const line = document.getElementById('geoLine');
  const btn = document.getElementById('shareLocBtn');
  line.className = 'status-line wait';
  line.textContent = 'Getting your location — your browser may ask for permission…';
  btn.disabled = true;
  requestLiveLocation((err, loc)=>{
    btn.disabled = false;
    if(err){
      line.className = 'status-line warn';
      line.textContent = geoErrorMessage(err) + ' You can still check in with a photo, but the entry will be flagged for review.';
      btn.textContent = 'Try again';
      updateSubmitState();
      return;
    }
    ciLat = loc.lat; ciLng = loc.lng;
    btn.textContent = 'Update location';
    const shop = shops.find(s=>s.id === document.getElementById('ciShopSelect').value);
    if(shop){
      const dist = haversine(shop.lat, shop.lng, ciLat, ciLng);
      if(dist <= shop.radius){
        line.className = 'status-line ok';
        line.textContent = `Within range — ${Math.round(dist)}m from ${shop.name} (±${Math.round(loc.accuracy)}m accuracy).`;
      } else {
        line.className = 'status-line warn';
        line.textContent = `${Math.round(dist)}m from ${shop.name} — outside the ${shop.radius}m radius. This will be flagged for review.`;
      }
    } else {
      line.className = 'status-line ok';
      line.textContent = `Location captured (±${Math.round(loc.accuracy)}m accuracy).`;
    }
    updateSubmitState();
  });
});

function updateSubmitState(){
  const name = document.getElementById('ciName').value.trim();
  const shopId = document.getElementById('ciShopSelect').value;
  document.getElementById('submitCheckinBtn').disabled = !(name && shopId && ciPhoto);
}

document.getElementById('submitCheckinBtn').addEventListener('click', async ()=>{
  const name = document.getElementById('ciName').value.trim();
  const shopId = document.getElementById('ciShopSelect').value;
  const shift = document.getElementById('ciShift').value;
  const shop = shops.find(s=>s.id===shopId);
  if(!name || !shop || !ciPhoto) return;

  let status = 'flag', distance = null;
  if(ciLat !== null && ciLng !== null){
    distance = haversine(shop.lat, shop.lng, ciLat, ciLng);
    status = distance <= shop.radius ? 'ok' : 'flag';
  }

  const key = todayKey();
  const id = 'c_'+Date.now()+'_'+Math.random().toString(36).slice(2,6);
  const record = {
    date: key, name, shopId, shopName: shop.name, shift,
    time: new Date().toLocaleTimeString(undefined,{hour:'2-digit',minute:'2-digit'}),
    photo: ciPhoto, lat: ciLat, lng: ciLng, distance, status, approved: false
  };
  await db.collection('checkins').doc(id).set(record);
  if(checkinsCache[key]) checkinsCache[key].push({ id, ...record });

  document.getElementById('ciName').value = '';
  document.getElementById('photoPreview').innerHTML = '<span>No photo yet</span>';
  document.getElementById('geoLine').className = 'status-line wait';
  document.getElementById('geoLine').textContent = 'Not shared yet.';
  document.getElementById('shareLocBtn').textContent = 'Share my location';
  ciPhoto = null; ciLat = null; ciLng = null;
  updateSubmitState();
  showToast(status === 'ok' ? 'Checked in' : 'Checked in — flagged for review');
});

document.getElementById('submitSaleBtn').addEventListener('click', async ()=>{
  const name = document.getElementById('saleName').value.trim();
  const shopId = document.getElementById('saleShopSelect').value;
  const shop = shops.find(s=>s.id===shopId);
  const units = parseInt(document.getElementById('saleUnits').value, 10);
  const note = document.getElementById('saleNote').value.trim();
  if(!name){ showToast('Enter your name'); return; }
  if(!shop){ showToast('Select a shop'); return; }
  if(!units || units < 1){ showToast('Enter how many units were sold'); return; }

  const key = todayKey();
  const id = 'sl_'+Date.now()+'_'+Math.random().toString(36).slice(2,6);
  const record = { date: key, name, shopId, shopName: shop.name, units, note, time: new Date().toLocaleTimeString(undefined,{hour:'2-digit',minute:'2-digit'}) };
  await db.collection('sales').doc(id).set(record);
  if(salesCache[key]) salesCache[key].push({ id, ...record });

  document.getElementById('saleUnits').value = '';
  document.getElementById('saleNote').value = '';
  renderSaleTodayList();
  showToast('Sale added');
});

async function renderSaleTodayList(){
  const key = todayKey();
  const list = await loadSalesFor(key);
  const el = document.getElementById('saleTodayList');
  if(list.length === 0){
    el.innerHTML = `<div class="empty"><div class="big">No sales logged yet</div>Entries you add today will show up here.</div>`;
    return;
  }
  const sorted = [...list].sort((a,b)=> b.time.localeCompare(a.time));
  el.innerHTML = sorted.map(s=>`
    <div class="sale-row">
      <div class="units">${s.units}</div>
      <div class="info">
        <div class="name">${escapeHtml(s.name)}</div>
        <div class="sub">${escapeHtml(s.shopName)}${s.note ? ' · '+escapeHtml(s.note) : ''} · ${s.time}</div>
      </div>
    </div>
  `).join('');
}

const dashDate = document.getElementById('dashDate');
dashDate.value = todayKey();
dashDate.max = todayKey();
dashDate.addEventListener('change', renderDashboard);
document.getElementById('dashShopFilter').addEventListener('change', renderDashboard);

async function renderDashboard(){
  const key = dashDate.value || todayKey();
  const shopFilter = document.getElementById('dashShopFilter').value || 'all';
  const result = document.getElementById('dashResult');
  result.innerHTML = `<div class="loading">Loading…</div>`;

  let checkins = await loadCheckinsFor(key);
  let sales = await loadSalesFor(key);
  if(shopFilter !== 'all'){
    checkins = checkins.filter(c=>c.shopId===shopFilter);
    sales = sales.filter(s=>s.shopId===shopFilter);
  }
  checkins = [...checkins].sort((a,b)=> a.time.localeCompare(b.time));
  sales = [...sales].sort((a,b)=> b.time.localeCompare(a.time));

  const flagged = checkins.filter(c=>c.status==='flag' && !c.approved).length;
  const totalUnits = sales.reduce((sum,s)=> sum + s.units, 0);

  let html = `
    <div class="stat-row">
      <div class="stat"><div class="n">${checkins.length}</div><div class="l">Check-ins</div></div>
      <div class="stat flag"><div class="n">${flagged}</div><div class="l">Flagged</div></div>
      <div class="stat blue"><div class="n">${totalUnits}</div><div class="l">Units sold</div></div>
    </div>
    <div class="row-between">
      <div class="section-label" style="margin-top:0; flex:1;">${fmtDateLong(key)} · Check-ins</div>
      <a href="#" class="export-link" id="exportCheckinsCsv">Export CSV ↓</a>
    </div>
  `;

  if(checkins.length === 0){
    html += `<div class="empty"><div class="big">No check-ins</div>Nobody has checked in for this date${shopFilter!=='all' ? ' at this shop' : ''}.</div>`;
  } else {
    html += checkins.map(c=>`
      <div class="checkin-row">
        <div class="avatar"><img src="${c.photo}" alt=""></div>
        <div class="info">
          <div class="name">${escapeHtml(c.name)}</div>
          <div class="sub">${escapeHtml(c.shopName)} · ${c.shift} shift · ${c.time}${typeof c.distance==='number' ? ' · '+Math.round(c.distance)+'m away' : ' · no location'}${c.approved ? ' · approved by admin' : ''}</div>
        </div>
        ${c.status==='ok' ? `<span class="stamp-tag ok">In range</span>`
          : c.approved ? `<span class="stamp-tag ok tag-approved">Approved</span>`
          : `<button class="approve-btn" data-id="${c.id}">Approve</button>`}
      </div>
    `).join('');
  }

  html += `
    <div class="row-between">
      <div class="section-label" style="margin-top:22px; flex:1;">Sales</div>
      <a href="#" class="export-link" id="exportSalesCsv">Export CSV ↓</a>
    </div>
  `;
  if(sales.length === 0){
    html += `<div class="empty"><div class="big">No sales logged</div>Nothing recorded for this date${shopFilter!=='all' ? ' at this shop' : ''}.</div>`;
  } else {
    html += sales.map(s=>`
      <div class="sale-row">
        <div class="units">${s.units}</div>
        <div class="info">
          <div class="name">${escapeHtml(s.name)}</div>
          <div class="sub">${escapeHtml(s.shopName)}${s.note ? ' · '+escapeHtml(s.note) : ''} · ${s.time}</div>
        </div>
      </div>
    `).join('');
  }

  result.innerHTML = html;

  const exC = document.getElementById('exportCheckinsCsv');
  if(exC) exC.addEventListener('click', e=>{ e.preventDefault(); exportCheckinsCsv(key, checkins); });
  const exS = document.getElementById('exportSalesCsv');
  if(exS) exS.addEventListener('click', e=>{ e.preventDefault(); exportSalesCsv(key, sales); });

  result.querySelectorAll('.approve-btn').forEach(btn=>{
    btn.addEventListener('click', async ()=>{
      const item = checkinsCache[key].find(c=>c.id===btn.dataset.id);
      if(!item) return;
      item.approved = true;
      await db.collection('checkins').doc(item.id).update({ approved: true });
      renderDashboard();
      showToast(`${item.name} approved`);
    });
  });
}

function exportCheckinsCsv(dateKey, list){
  let csv = 'Name,Shop,Shift,Time,Status,Distance from shop (m),Latitude,Longitude\n';
  list.forEach(c=>{
    const statusLabel = c.status==='ok' ? 'In range' : (c.approved ? 'Flagged, approved' : 'Flagged, pending review');
    csv += `"${c.name.replace(/"/g,'""')}","${c.shopName.replace(/"/g,'""')}",${c.shift},${c.time},${statusLabel},${typeof c.distance==='number'?Math.round(c.distance):''},${c.lat?c.lat.toFixed(6):''},${c.lng?c.lng.toFixed(6):''}\n`;
  });
  downloadCsv(csv, `checkins-${dateKey}.csv`);
}
function exportSalesCsv(dateKey, list){
  let csv = 'Name,Shop,Units,Note,Time\n';
  list.forEach(s=>{
    csv += `"${s.name.replace(/"/g,'""')}","${s.shopName.replace(/"/g,'""')}",${s.units},"${(s.note||'').replace(/"/g,'""')}",${s.time}\n`;
  });
  downloadCsv(csv, `sales-${dateKey}.csv`);
}
function downloadCsv(csv, filename){
  const blob = new Blob([csv], {type:'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename;
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
  URL.revokeObjectURL(url);
}

loadAll();
</script>
</body>
</html>
{
  "name": "Roll Call - Attendance & Sales",
  "short_name": "Roll Call",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#1E2126",
  "theme_color": "#E8A23D",
  "icons": [
    { "src": "icon192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icon512.png", "sizes": "512x512", "type": "image/png" }
  ]
}rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}


