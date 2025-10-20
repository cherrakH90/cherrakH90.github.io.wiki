 cherrakH90.github.io wiki!
index.html:

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cherrak Infinity ♾️ — Vault Gate</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="wrap">
    <header class="header">
      <div class="logo">♾️</div>
      <div>
        <h1>Cherrak Infinity — بوابة الخزنة</h1>
        <p class="muted">افتح الخزنة بكلمة المرور. سيتم قفل الباب تلقائياً عند الخروج أو عدم النشاط.</p>
      </div>
      <div class="clock" id="clock"></div>
    </header>

    <!-- GATE -->
    <section id="gatePanel" class="panel center">
      <h2>🔐 افتح الخزنة</h2>
      <p class="small">أدخل كلمة المرور للمستخدم أو للمالك</p>
      <div class="row">
        <input id="password" placeholder="كلمة المرور — Bismillah أو Cherrak Houari">
        <button id="unlockBtn" class="btn primary">افتح</button>
      </div>
      <div class="row small" style="margin-top:8px">
        <label><input type="checkbox" id="rememberMe"> تذكرني (محليًا)</label>
      </div>
      <p id="gateMsg" class="danger"></p>
      <div class="note small">خدمات: يُمنع المحتوى الإباحي، يمنع من هم دون 12 سنة، والساعات المسموح بها: 08:00 - 22:00</div>
    </section>

    <!-- VAULT -->
    <section id="vaultPanel" class="panel hidden">
      <div class="vault-header">
        <div>
          <h2>🔓 الخزنة — محتويات Cherrak</h2>
          <div class="small">مصفاة وآمنة — اضف أو افتح روابط التطبيقات والمواقع.</div>
        </div>
        <div class="actions">
          <button id="ownerBtn" class="btn ghost">لوحة المالك</button>
          <button id="lockBtn" class="btn ghost">قفل</button>
          <button id="logoutBtn" class="btn danger">خروج</button>
        </div>
      </div>

      <hr>

      <div class="tools">
        <div class="add-local">
          <input id="appTitle" placeholder="اسم التطبيق/الموقع">
          <input id="appUrl" placeholder="https://example.com">
          <button id="addAppBtn" class="btn">أضف إلى الخزنة</button>
        </div>

        <div class="search-row">
          <input id="searchQ" placeholder="ابحث عن موقع/تطبيق (مثال: twitter)">
          <button id="searchBtn" class="btn">ابحث</button>
        </div>
      </div>

      <div id="appsList" class="apps"></div>

      <hr>

      <div>
        <strong>📜 السجل المحلي (Audit Log)</strong>
        <pre id="logArea" class="log-area">السجل فارغ</pre>
      </div>
    </section>

    <!-- OWNER PANEL (modal-like) -->
    <div id="ownerPanel" class="modal hidden">
      <div class="modal-card">
        <h3>🔑 لوحة المالك — إدارة المنصة</h3>
        <p class="small">الوصول للمالك فقط. كلمة المالك: <strong>Cherrak Houari</strong></p>
        <div class="row">
          <input id="globalTitle" placeholder="اسم رابط عام (مثال: Google)">
          <input id="globalUrl" placeholder="https://www.google.com">
          <button id="addGlobalBtn" class="btn">أضف رابط عام</button>
        </div>
        <div style="margin-top:10px" class="row">
          <button id="closeOwner" class="btn ghost">إغلاق</button>
          <button id="clearAll" class="btn danger">مسح كل الروابط المحلية</button>
        </div>
        <p class="small muted">روابط عامة تُعرض في أعلى قائمة الروابط للمستخدمين.</p>
      </div>
    </div>

    <footer class="footer small">© Cherrak Infinity — Local-first • Privacy-focused</footer>
  </div>

  <script src="script.js"></script>
</body>
</html>
