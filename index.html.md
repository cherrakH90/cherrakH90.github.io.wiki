html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cherrak Infinity ♾️ — بوابة الخزنة</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="wrap">
    <header class="header">
      <div class="logo">♾️</div>
      <div class="hdr-text">
        <h1>Cherrak Infinity — بوابة الخزنة</h1>
        <p class="muted">افتح الخزنة بكلمة المرور ثم استمتع بالمحتوى الداخلي — سيتم القفل تلقائيًا عند الخروج.</p>
      </div>
      <div class="clock" id="clock">--:--:--</div>
    </header>

    <!-- GATE -->
    <section id="gatePanel" class="panel center">
      <h2>🔐 افتح الخزنة</h2>
      <p class="muted small">اختر نوع الوصول — للمستخدمين أو للمالك</p>

      <div class="btn-row">
        <button id="userOpenBtn" class="btn">دخول المستخدم</button>
        <button id="ownerOpenBtn" class="btn ghost">دخول المالك</button>
      </div>

      <div id="gateHelp" class="panel-info">
        <p>مستخدم: كلمة المرور <strong>Bismillah</strong> + العمر ≥ 12 + الوقت بين <strong>08:00 — 22:00</strong>.</p>
        <p>مالك: كلمة المرور <strong>Cherrak Houari</strong> (يمكنه الدخول في أي وقت).</p>
      </div>

      <div id="gateMsg" class="danger"></div>
    </section>

    <!-- VAULT -->
    <section id="vaultPanel" class="panel hidden">
      <div class="vault-head">
        <div>
          <strong>🔓 الخزنة مفتوحة</strong>
          <div class="muted small">محتويات آمنة ومصفاة حسب السياسات — سيتم القفل عند الخروج أو الخمول.</div>
        </div>
        <div class="vault-actions">
          <button id="lockBtn" class="ghost">قفل</button>
          <button id="logoutBtn" class="btn danger">خروج</button>
        </div>
      </div>

      <hr>

      <!-- Apps Grid -->
      <div id="appsGrid" class="apps-grid"></div>

      <hr>

      <!-- Owner Panel (hidden unless owner) -->
      <div id="ownerPanel" class="owner-panel hidden">
        <h3>🔑 لوحة المالك</h3>
        <p class="small muted">أدوات المالك: إضافة/حذف تطبيقات، عرض السجل، فتح/غلق الخزنة يدوياً.</p>
        <div class="owner-row">
          <input id="ownerAppTitle" placeholder="اسم التطبيق (مثال: Google)">
          <input id="ownerAppUrl" placeholder="رابط (https://...)">
          <button id="ownerAddApp" class="btn">أضف تطبيق</button>
        </div>
      </div>

      <!-- Audit Log -->
      <div class="log-block">
        <h4>📜 السجل المحلي (Audit Log)</h4>
        <pre id="logArea">السجل فارغ</pre>
        <div class="row" style="justify-content:center;margin-top:8px">
          <button id="clearLog" class="ghost">مسح السجل</button>
          <button id="exportLog" class="btn">تنزيل السجل</button>
        </div>
      </div>

    </section>

    <footer class="footer">© Cherrak Infinity — Local-first • Privacy-focused</footer>
  </div>

  <script src="script.js"></script>
</body>
</html>
