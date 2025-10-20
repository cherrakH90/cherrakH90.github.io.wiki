:root{
  --bg1:#010916; --bg2:#071827; --card:#072233; --accent:#00e0ff; --muted:#9fbcd6; --danger:#ff8b8b;
}
*{box-sizing:border-box}
body{
  margin:0; font-family: "Cairo", "Segoe UI", Roboto, Arial, sans-serif;
  background: linear-gradient(180deg,var(--bg1),var(--bg2));
  color:#eaf6ff; min-height:100vh; display:flex; align-items:center; justify-content:center; padding:20px;
}
.wrap{width:100%;max-width:980px;background:linear-gradient(180deg,rgba(255,255,255,0.01),rgba(255,255,255,0.005));
      border-radius:12px;padding:18px;border:1px solid rgba(255,255,255,0.03); box-shadow:0 12px 40px rgba(2,6,10,0.6)}
.header{display:flex;align-items:center;gap:14px}
.logo{width:64px;height:64px;border-radius:12px;background:radial-gradient(circle,#042a3a,#02111a);display:flex;align-items:center;justify-content:center;font-size:28px;color:var(--accent)}
.hdr-text h1{margin:0;font-size:20px;color:#bfefff}
.muted{color:var(--muted);font-size:13px}
.clock{margin-left:auto;font-size:13px;color:var(--muted)}

.panel{margin-top:14px;padding:14px;border-radius:10px;background:linear-gradient(180deg,rgba(0,0,0,0.18),rgba(255,255,255,0.01));border:1px solid rgba(255,255,255,0.03)}
.center{text-align:center}
.btn-row{display:flex;gap:10px;justify-content:center;margin-top:12px}
.btn{background:var(--accent);color:#001;padding:8px 12px;border-radius:10px;border:none;cursor:pointer;font-weight:700}
.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--accent);padding:8px 12px;border-radius:10px;cursor:pointer}
.danger{background:linear-gradient(90deg,#ff7c7c,#ff9b9b);color:#001;padding:8px 12px;border-radius:10px;border:none;cursor:pointer}
.panel-info{margin-top:10px;color:var(--muted);font-size:13px}
.small{font-size:13px}
.danger{color:var(--danger)}

.hidden{display:none}
.vault-head{display:flex;justify-content:space-between;align-items:center;gap:12px}
.vault-actions .ghost{margin-left:8px}
.apps-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin-top:12px}
.app-card{background:rgba(255,255,255,0.02);padding:12px;border-radius:10px;display:flex;gap:10px;align-items:center}
.thumb{width:56px;height:56px;border-radius:10px;background:#00161c;display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--accent)}
.app-meta{flex:1;text-align:right}
.app-meta strong{display:block;color:#dff8ff}
.app-meta .url{font-size:12px;color:var(--muted);word-break:break-all}
.app-actions button{margin-left:6px;padding:6px 8px;border-radius:8px;border:none;cursor:pointer}
.log-block{margin-top:12px}
pre{background:#021219;padding:10px;border-radius:8px;color:#cfe9ff;max-height:220px;overflow:auto}
.owner-panel{margin-top:12px;background:linear-gradient(180deg,rgba(0,0,0,0.06),transparent);padding:10px;border-radius:8px}
.owner-row{display:flex;gap:8px;margin-top:8px}
.owner-row input{flex:1;padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
.row{display:flex;gap:8px;align-items:center}
.footer{text-align:center;margin-top:12px;color:var(--muted);font-size:13px}
