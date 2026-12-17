<!doctype html>
<html lang="fr" dir="ltr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#172554">
<title>GESTION PRO</title>
<style>
:root{--navy:#172554;--blue:#2563eb;--bg:#f3f6fb;--card:#fff;--text:#172033;--muted:#64748b;--line:#e2e8f0;--green:#15803d;--red:#b91c1c}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,Arial,sans-serif}
header{background:var(--navy);color:white;padding:18px max(16px,calc((100% - 1100px)/2));display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
.brand{font-size:22px;font-weight:800;letter-spacing:.4px}.sub{font-size:12px;color:#cbd5e1}
button,input,select,textarea{font:inherit}button{border:0;border-radius:9px;padding:10px 14px;cursor:pointer;font-weight:650}
.lang{background:#fff;color:var(--navy)}.wrap{max-width:1100px;margin:22px auto;padding:0 16px}
nav{display:flex;gap:8px;overflow:auto;margin-bottom:18px}nav button{background:#e2e8f0;color:#334155;white-space:nowrap}nav button.active{background:var(--blue);color:white}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-bottom:18px}
.card,.panel{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:0 2px 8px #0f172a08}
.metric{font-size:26px;font-weight:800;margin-top:5px}.muted{color:var(--muted);font-size:13px}
.panel h2{font-size:18px;margin:0 0 14px}.toolbar{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap;margin-bottom:14px}
.primary{background:var(--blue);color:white}.secondary{background:#e2e8f0;color:#1e293b}.danger{background:#fee2e2;color:var(--red)}
table{width:100%;border-collapse:collapse;min-width:560px}th,td{text-align:start;padding:11px 9px;border-bottom:1px solid var(--line);vertical-align:top}th{font-size:13px;color:var(--muted);font-weight:700}
.table-wrap{overflow-x:auto}.empty{text-align:center;color:var(--muted);padding:25px}
.formgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
label{display:block;font-size:13px;font-weight:700;margin-bottom:5px}input,select,textarea{width:100%;padding:10px 11px;border:1px solid #cbd5e1;border-radius:9px;background:white;color:var(--text)}textarea{min-height:75px;resize:vertical}
.field.full{grid-column:1/-1}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.hidden{display:none!important}.pill{display:inline-block;border-radius:99px;background:#dbeafe;color:#1d4ed8;padding:3px 9px;font-size:12px}
footer{color:var(--muted);font-size:12px;text-align:center;padding:24px}
[dir=rtl] body,[dir=rtl] input,[dir=rtl] textarea{text-align:right}
@media(max-width:720px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.formgrid{grid-template-columns:1fr}.field.full{grid-column:auto}.wrap{margin:14px auto}.metric{font-size:22px}}
@media(max-width:380px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
 <div><div class="brand">GESTION PRO</div><div class="sub" id="tagline">Gestion simple de votre activité</div></div>
 <button class="lang" id="langBtn" type="button">العربية</button>
</header>
<main class="wrap">
 <nav id="tabs">
  <button class="active" data-tab="dashboard">Tableau de bord</button>
  <button data-tab="projects">Projets</button>
  <button data-tab="clients">Clients</button>
  <button data-tab="stock">Stock</button>
 </nav>
 <section id="dashboard" class="view">
  <div class="grid">
   <div class="card"><div class="muted" data-i18n="projects">Projets</div><div class="metric" id="mProjects">0</div></div>
   <div class="card"><div class="muted" data-i18n="clients">Clients</div><div class="metric" id="mClients">0</div></div>
   <div class="card"><div class="muted" data-i18n="items">Articles en stock</div><div class="metric" id="mStock">0</div></div>
   <div class="card"><div class="muted" data-i18n="revenue">Total ventes prévues</div><div class="metric" id="mRevenue">0</div></div>
  </div>
  <div class="panel"><h2 data-i18n="welcome">Bienvenue dans GESTION PRO</h2><p class="muted" data-i18n="welcomeText">Ajoutez vos clients, suivez vos projets et gérez votre stock depuis un seul endroit. Les données restent enregistrées dans le navigateur de cet appareil.</p>
   <div class="actions"><button class="primary" data-go="projects" data-i18n="addProject">+ Nouveau projet</button><button class="secondary" data-go="clients" data-i18n="addClient">+ Nouveau client</button></div>
  </div>
 </section>
 <section id="projects" class="view hidden">
  <div class="panel">
   <div class="toolbar"><h2 data-i18n="projects">Projets</h2><button class="primary" id="newProject" data-i18n="addProject">+ Nouveau projet</button></div>
   <div id="projectForm" class="hidden">
    <div class="formgrid">
     <div class="field"><label data-i18n="projectName">Nom du projet *</label><input id="pName" required></div>
     <div class="field"><label data-i18n="client">Client</label><input id="pClient"></div>
     <div class="field"><label data-i18n="phone">Téléphone</label><input id="pPhone" inputmode="tel"></div>
     <div class="field"><label data-i18n="startDate">Date de début</label><input id="pDate" type="date"></div>
     <div class="field"><label data-i18n="cost">Coût (TND)</label><input id="pCost" type="number" min="0" step="0.001"></div>
     <div class="field"><label data-i18n="price">Prix de vente (TND)</label><input id="pPrice" type="number" min="0" step="0.001"></div>
     <div class="field full"><label data-i18n="notes">Notes</label><textarea id="pNotes"></textarea></div>
    </div>
    <div class="actions"><button class="primary" id="saveProject" data-i18n="save">Enregistrer</button><button class="secondary" id="cancelProject" data-i18n="cancel">Annuler</button></div>
   </div>
   <div class="table-wrap"><table><thead><tr><th data-i18n="projectName">Projet</th><th data-i18n="client">Client</th><th data-i18n="startDate">Date</th><th data-i18n="price">Vente</th><th data-i18n="profit">Marge</th><th></th></tr></thead><tbody id="projectRows"></tbody></table></div>
  </div>
 </section>
 <section id="clients" class="view hidden">
  <div class="panel">
   <div class="toolbar"><h2 data-i18n="clients">Clients</h2><button class="primary" id="newClient" data-i18n="addClient">+ Nouveau client</button></div>
   <div id="clientForm" class="hidden"><div class="formgrid">
    <div class="field"><label data-i18n="clientName">Nom du client *</label><input id="cName"></div>
    <div class="field"><label data-i18n="phone">Téléphone</label><input id="cPhone" inputmode="tel"></div>
    <div class="field full"><label data-i18n="notes">Notes</label><textarea id="cNotes"></textarea></div>
   </div><div class="actions"><button class="primary" id="saveClient" data-i18n="save">Enregistrer</button><button class="secondary" id="cancelClient" data-i18n="cancel">Annuler</button></div></div>
   <div class="table-wrap"><table><thead><tr><th data-i18n="clientName">Nom</th><th data-i18n="phone">Téléphone</th><th data-i18n="notes">Notes</th><th></th></tr></thead><tbody id="clientRows"></tbody></table></div>
  </div>
 </section>
 <section id="stock" class="view hidden">
  <div class="panel">
   <div class="toolbar"><h2 data-i18n="stock">Stock</h2><button class="primary" id="newStock" data-i18n="addStock">+ Ajouter un article</button></div>
   <div id="stockForm" class="hidden"><div class="formgrid">
    <div class="field"><label data-i18n="itemName">Article *</label><input id="sName"></div>
    <div class="field"><label data-i18n="quantity">Quantité</label><input id="sQty" type="number" min="0" step="0.01"></div>
    <div class="field"><label data-i18n="unit">Unité</label><input id="sUnit" placeholder="barres, kg, pièces..."></div>
    <div class="field"><label data-i18n="type">Type / référence</label><input id="sType"></div>
   </div><div class="actions"><button class="primary" id="saveStock" data-i18n="save">Enregistrer</button><button class="secondary" id="cancelStock" data-i18n="cancel">Annuler</button></div></div>
   <div class="table-wrap"><table><thead><tr><th data-i18n="itemName">Article</th><th data-i18n="quantity">Quantité</th><th data-i18n="unit">Unité</th><th data-i18n="type">Type</th><th></th></tr></thead><tbody id="stockRows"></tbody></table></div>
  </div>
 </section>
 <div class="panel" style="margin-top:14px">
  <div class="toolbar"><div><strong data-i18n="backup">Sauvegarde des données</strong><div class="muted" data-i18n="backupText">Exportez une copie JSON ou restaurez une sauvegarde sur cet appareil.</div></div><div class="actions" style="margin:0"><button class="secondary" id="exportBtn" data-i18n="export">Exporter</button><label class="secondary" style="padding:10px 14px;border-radius:9px;cursor:pointer"><span data-i18n="import">Importer</span><input id="importFile" type="file" accept="application/json" hidden></label></div></div>
 </div>
</main>
<footer>GESTION PRO · <span data-i18n="local">Stockage local sur cet appareil</span></footer>
<script>
const translations={
 fr:{tagline:"Gestion simple de votre activité",dashboard:"Tableau de bord",projects:"Projets",clients:"Clients",stock:"Stock",items:"Articles en stock",revenue:"Total ventes prévues",welcome:"Bienvenue dans GESTION PRO",welcomeText:"Ajoutez vos clients, suivez vos projets et gérez votre stock depuis un seul endroit. Les données restent enregistrées dans le navigateur de cet appareil.",addProject:"+ Nouveau projet",addClient:"+ Nouveau client",addStock:"+ Ajouter un article",projectName:"Nom du projet *",client:"Client",phone:"Téléphone",startDate:"Date de début",cost:"Coût (TND)",price:"Prix de vente (TND)",notes:"Notes",save:"Enregistrer",cancel:"Annuler",profit:"Marge",clientName:"Nom du client *",itemName:"Article *",quantity:"Quantité",unit:"Unité",type:"Type / référence",backup:"Sauvegarde des données",backupText:"Exportez une copie JSON ou restaurez une sauvegarde sur cet appareil.",export:"Exporter",import:"Importer",local:"Stockage local sur cet appareil",empty:"Aucun élément pour le moment",confirmDelete:"Supprimer cet élément ?",badFile:"Fichier de sauvegarde invalide.",saved:"Enregistré.",deleted:"Supprimé."},
 ar:{tagline:"إدارة سهلة لنشاطك",dashboard:"لوحة التحكم",projects:"المشاريع",clients:"الحرفاء",stock:"المخزون",items:"مواد المخزون",revenue:"مجموع المبيعات المتوقعة",welcome:"مرحباً بك في GESTION PRO",welcomeText:"أضف حرفاءك وتابع مشاريعك وأدر مخزونك من مكان واحد. تُحفظ البيانات في متصفح هذا الجهاز.",addProject:"+ مشروع جديد",addClient:"+ حريف جديد",addStock:"+ إضافة مادة",projectName:"اسم المشروع *",client:"الحريف",phone:"الهاتف",startDate:"تاريخ البداية",cost:"التكلفة (د.ت)",price:"سعر البيع (د.ت)",notes:"ملاحظات",save:"حفظ",cancel:"إلغاء",profit:"الهامش",clientName:"اسم الحريف *",itemName:"المادة *",quantity:"الكمية",unit:"الوحدة",type:"النوع / المرجع",backup:"نسخ احتياطي للبيانات",backupText:"صدّر نسخة JSON أو استرجع نسخة محفوظة على هذا الجهاز.",export:"تصدير",import:"استيراد",local:"تخزين محلي على هذا الجهاز",empty:"لا توجد عناصر حالياً",confirmDelete:"هل تريد حذف هذا العنصر؟",badFile:"ملف النسخة الاحتياطية غير صالح.",saved:"تم الحفظ.",deleted:"تم الحذف."}
};
let lang=localStorage.getItem("gp_lang")||"fr";
let data={projects:[],clients:[],stock:[]};
try{const stored=JSON.parse(localStorage.getItem("gestion_pro_data")||"{}");data={...data,...stored}}catch(e){}
const t=k=>translations[lang][k]||k;
const money=n=>(Number(n)||0).toLocaleString(lang==="ar"?"ar-TN":"fr-TN",{minimumFractionDigits:0,maximumFractionDigits:3})+" TND";
function persist(){localStorage.setItem("gestion_pro_data",JSON.stringify(data));render()}
function setLang(){document.documentElement.lang=lang;document.documentElement.dir=lang==="ar"?"rtl":"ltr";document.getElementById("langBtn").textContent=lang==="ar"?"Français":"العربية";document.querySelectorAll("[data-i18n]").forEach(el=>el.textContent=t(el.dataset.i18n));document.getElementById("tagline").textContent=t("tagline");document.querySelectorAll("#tabs button").forEach(b=>b.textContent=t(b.dataset.tab));render()}
function go(tab){document.querySelectorAll(".view").forEach(v=>v.classList.toggle("hidden",v.id!==tab));document.querySelectorAll("#tabs button").forEach(b=>b.classList.toggle("active",b.dataset.tab===tab))}
document.getElementById("langBtn").onclick=()=>{lang=lang==="fr"?"ar":"fr";localStorage.setItem("gp_lang",lang);setLang()};
document.querySelectorAll("#tabs button").forEach(b=>b.onclick=()=>go(b.dataset.tab));
document.querySelectorAll("[data-go]").forEach(b=>b.onclick=()=>go(b.dataset.go));
function rows(id,arr,cols,kind){const body=document.getElementById(id);body.innerHTML="";if(!arr.length){body.innerHTML=`<tr><td class="empty" colspan="${cols.length+1}">${t("empty")}</td></tr>`;return}
arr.forEach((x,i)=>{const tr=document.createElement("tr");cols.forEach(c=>{const td=document.createElement("td");td.textContent=c(x);tr.appendChild(td)});const td=document.createElement("td");const del=document.createElement("button");del.className="danger";del.textContent="×";del.title="Delete";del.onclick=()=>{if(confirm(t("confirmDelete"))){data[kind].splice(i,1);persist()}};td.appendChild(del);tr.appendChild(td);body.appendChild(tr)})}
function render(){rows("projectRows",data.projects,[x=>x.name,x=>x.client||"—",x=>x.date||"—",x=>money(x.price),x=>money((+x.price||0)-(+x.cost||0))],"projects");rows("clientRows",data.clients,[x=>x.name,x=>x.phone||"—",x=>x.notes||"—"],"clients");rows("stockRows",data.stock,[x=>x.name,x=>x.qty??0,x=>x.unit||"—",x=>x.type||"—"],"stock");document.getElementById("mProjects").textContent=data.projects.length;document.getElementById("mClients").textContent=data.clients.length;document.getElementById("mStock").textContent=data.stock.reduce((s,x)=>s+(+x.qty||0),0);document.getElementById("mRevenue").textContent=money(data.projects.reduce((s,x)=>s+(+x.price||0),0))}
function toggleForm(id,on){document.getElementById(id).classList.toggle("hidden",!on)}
document.getElementById("newProject").onclick=()=>toggleForm("projectForm",true);document.getElementById("cancelProject").onclick=()=>toggleForm("projectForm",false);
document.getElementById("saveProject").onclick=()=>{let name=pName.value.trim();if(!name){pName.focus();return}data.projects.push({name,client:pClient.value.trim(),phone:pPhone.value.trim(),date:pDate.value,cost:pCost.value,price:pPrice.value,notes:pNotes.value.trim()});["pName","pClient","pPhone","pDate","pCost","pPrice","pNotes"].forEach(id=>document.getElementById(id).value="");toggleForm("projectForm",false);persist()};
document.getElementById("newClient").onclick=()=>toggleForm("clientForm",true);document.getElementById("cancelClient").onclick=()=>toggleForm("clientForm",false);
document.getElementById("saveClient").onclick=()=>{let name=cName.value.trim();if(!name){cName.focus();return}data.clients.push({name,phone:cPhone.value.trim(),notes:cNotes.value.trim()});["cName","cPhone","cNotes"].forEach(id=>document.getElementById(id).value="");toggleForm("clientForm",false);persist()};
document.getElementById("newStock").onclick=()=>toggleForm("stockForm",true);document.getElementById("cancelStock").onclick=()=>toggleForm("stockForm",false);
document.getElementById("saveStock").onclick=()=>{let name=sName.value.trim();if(!name){sName.focus();return}data.stock.push({name,qty:sQty.value,unit:sUnit.value.trim(),type:sType.value.trim()});["sName","sQty","sUnit","sType"].forEach(id=>document.getElementById(id).value="");toggleForm("stockForm",false);persist()};
document.getElementById("exportBtn").onclick=()=>{const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="gestion-pro-backup.json";a.click();URL.revokeObjectURL(a.href)};
document.getElementById("importFile").onchange=async e=>{const f=e.target.files[0];if(!f)return;try{const v=JSON.parse(await f.text());if(!v||!Array.isArray(v.projects)||!Array.isArray(v.clients)||!Array.isArray(v.stock))throw Error();data=v;persist()}catch(err){alert(t("badFile"))}e.target.value=""};
setLang();go("dashboard");
</script>
</body></html>
# GESTION-PRO
Application professionnelle de gestion des projets, clients, devis, stocks et fabrication. Disponible en arabe et en français.
