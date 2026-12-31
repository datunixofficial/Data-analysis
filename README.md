# Data-analysis-
 <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>DATUNIX Business Analytics</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600&family=Figtree:wght@400;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
:root{color-scheme:light;--bg:#f6f0e4;--card:#fffdf8;--beige:#eadcc2;--ink:#3b2418;--mute:#7b6557;--side:#3b2418;--sidetext:#f6f0e4;--leaf:#5e7a3a;--red:#a23b2a}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#1d130e;--card:#2a1c14;--beige:#453023;--ink:#f4e9d8;--mute:#c2ad99;--side:#120b08;--leaf:#a9c47c;--red:#f09a88}}
*{box-sizing:border-box;margin:0}
body{font:15px/1.5 Figtree,system-ui,sans-serif;background:var(--bg);color:var(--ink);display:flex;min-height:100vh}
h1,h2,h3,.kpi b,.brand{font-family:Fraunces,Georgia,serif}
aside{width:220px;flex:none;background:var(--side);color:var(--sidetext);padding:24px 14px;position:sticky;top:0;height:100vh;overflow:auto}
.brand{font-size:26px;padding:0 10px 20px}
nav button{display:block;width:100%;text-align:left;background:none;border:0;color:inherit;padding:11px 12px;border-radius:10px;white-space:nowrap}
nav button.on{background:#eadcc2;color:#3b2418;font-weight:600}
main{flex:1;min-width:0;padding:24px}
button,input,select{font:inherit}
button{cursor:pointer;border:1px solid var(--ink);background:var(--ink);color:var(--bg);border-radius:9px;padding:7px 13px}
button.alt{background:transparent;color:var(--ink);border-color:var(--beige)}
.danger{background:var(--red);border-color:var(--red)}
:focus-visible{outline:3px solid var(--leaf)}
input,select{width:100%;padding:8px;border:1px solid var(--beige);border-radius:9px;background:var(--card);color:var(--ink)}
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:end;margin-bottom:16px}
.bar h1{flex:1;min-width:200px}
.bar label{font-size:13px}
.note{background:var(--beige);padding:9px 13px;border-radius:10px;margin-bottom:16px;font-size:13px}
.grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(min(330px,100%),1fr));margin-bottom:16px}
.kpis{grid-template-columns:repeat(auto-fit,minmax(150px,1fr))}
.card{background:var(--card);border:1px solid var(--beige);border-radius:16px;padding:18px;box-shadow:0 3px 14px #3b241810;min-width:0;margin-bottom:16px}
.grid .card{margin:0}
.kpi b{display:block;font-size:27px}
.kpi span,.mute{color:var(--mute);font-size:13px}
.kpis .card:first-child{background:var(--side);color:#f6f0e4}.kpis .card:first-child span{color:#eadcc2}
h2{font-size:18px;margin-bottom:10px}
.chart{position:relative;height:250px}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:13.5px}
th,td{text-align:left;padding:9px 8px;border-bottom:1px solid var(--beige);white-space:nowrap}
.empty{padding:24px;text-align:center;color:var(--mute)}
dialog{margin:auto;width:min(520px,94vw);max-height:90vh;border:1px solid var(--beige);border-radius:16px;padding:20px;background:var(--card);color:var(--ink)}
dialog::backdrop{background:#1d130e99}
.fields{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px;margin:10px 0}
.err{color:var(--red);min-height:1.4em}
.row{display:flex;gap:8px;flex-wrap:wrap}
@media(max-width:760px){body{display:block}aside{width:100%;height:auto;padding:10px;z-index:5}.brand{padding:0 6px 6px;font-size:21px}nav{display:flex;overflow-x:auto}nav button{width:auto}main{padding:14px}}
</style>
</head>
<body>
<aside><div class="brand">DATUNIX</div><nav id="nav"></nav></aside>
<main>
<div class="bar"><h1 id="title"></h1>
<label>From<input type="date" id="from"></label><label>To<input type="date" id="to"></label>
<button class="alt" id="clear">Clear dates</button><button data-add="orders">Add order</button></div>
<div class="note" id="note"></div>
<div id="view"></div>
</main>
<dialog id="dlg"></dialog>
<script>
"use strict";
const KEY='datunix_v2',PAGES=['Overview','Orders & Sales','Customers','Traffic Sources','Products','Reports','Data & Backup'];
const SRC=['Instagram','WhatsApp','Google','Direct','Other'],STATUS=['Pending','Confirmed','Shipped','Delivered','Cancelled'],PAY=['Unpaid','Paid','COD Collected','Refunded'];
const COLORS=['#8a5a3b','#5e7a3a','#c79a55','#b8a48a','#6d4c5f'];
/* field: [key, label, type or options] */
const F={
orders:[['id','Order ID','text'],['customerName','Customer name','text'],['customerId','Customer ID','text'],['date','Order date','date'],['product','Product','product'],['qty','Quantity','int'],['price','Price per unit (₹)','money'],['status','Order status',STATUS],['payment','Payment status',PAY],['source','Order source',SRC]],
customers:[['id','Customer ID','text'],['name','Customer name','text'],['firstSeen','First seen','date'],['lastActive','Last active','date'],['source','Acquisition source',SRC]],
visits:[['date','Visit date','date'],['source','Source',SRC],['count','Number of visits','int']],
products:[['name','Product name','text'],['price','Selling price (₹)','money']]};
const NAMES={orders:'order',customers:'customer',visits:'visit entry',products:'product'};
const blank=()=>({orders:[],customers:[],visits:[],products:[{name:'Neem Datun Pack',price:40}]});
let S=blank(),page=0,charts=[],saveMsg='',locked=false;
/* keep only real records from the earlier version; drop its assumed, unused prices */
function fromOld(p){const d=p.live;if(d&&Array.isArray(d.products)&&Array.isArray(d.orders))d.products=d.products.filter(x=>!(((x.name==='Trial Pack'&&x.price===20)||(x.name==='Family Pack'&&x.price===180))&&!d.orders.some(o=>o.product===x.name)));return d;}
try{const raw=localStorage.getItem(KEY),old=localStorage.getItem('datunix_v1');
 if(raw||old){const p=raw?JSON.parse(raw):fromOld(JSON.parse(old));check(p);S=p;}}
catch(e){locked=true;saveMsg='Saved data could not be loaded. Nothing will be overwritten; changes last only until you close this page.';}
function save(){if(locked)return;try{localStorage.setItem(KEY,JSON.stringify(S));}catch(e){saveMsg='This browser is blocking storage. Download a JSON backup to keep your changes.';}}

const $=id=>document.getElementById(id),db=()=>S;
const esc=v=>String(v).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const money=n=>'₹'+n.toLocaleString('en-IN',{maximumFractionDigits:2});
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const amount=o=>o.qty*o.price,sum=(a,f)=>a.reduce((t,x)=>t+f(x),0);
const received=o=>o.status==='Delivered'&&(o.payment==='Paid'||o.payment==='COD Collected');
const counted=o=>o.status!=='Cancelled'&&o.payment!=='Refunded';
const inRange=r=>(!$('from').value||r.date>=$('from').value)&&(!$('to').value||r.date<=$('to').value);
const orders=()=>db().orders.filter(inRange).sort((a,b)=>b.date.localeCompare(a.date)||b.id.localeCompare(a.id));
const visits=()=>db().visits.filter(inRange);
const asOf=()=>$('to').value||iso(new Date());
function activeCustomers(){const end=asOf(),s=new Date(end+'T12:00');s.setDate(s.getDate()-29);const start=iso(s),ok=d=>d>=start&&d<=end;
 return db().customers.filter(c=>ok(c.firstSeen)||ok(c.lastActive)||db().orders.some(o=>o.customerId===c.id&&ok(o.date)));}
const conversion=(o,v)=>v?(o/v*100).toFixed(2)+'%':o?'—':'0%';
function monthly(){const o=orders();if(!o.length)return[];
 let [y,m]=o.at(-1).date.split('-').map(Number);const last=o[0].date.slice(0,7),out=[];let prev=null;
 for(;;){const k=y+'-'+String(m).padStart(2,'0'),rows=o.filter(x=>x.date.startsWith(k)),rev=sum(rows.filter(received),amount);
  out.push({k,rev,n:rows.length,g:prev?((rev-prev)/prev*100).toFixed(1)+'%':'—'});prev=rev;if(k>=last)return out;if(++m>12){m=1;y++;}}}
const products=()=>{const o=orders().filter(received);return [...new Set([...db().products.map(p=>p.name),...o.map(x=>x.product)])].map(n=>{const r=o.filter(x=>x.product===n);return{n,units:sum(r,x=>x.qty),rev:sum(r,amount)}}).sort((a,b)=>b.units-a.units);};

const card=(t,body)=>`<section class="card"><h2>${t}</h2>${body}</section>`;
const table=(head,rows,empty)=>rows.length?`<div class="scroll"><table><thead><tr>${head.map(h=>`<th>${h}</th>`).join('')}</tr></thead><tbody>${rows.map(r=>`<tr>${r.map(c=>`<td>${c}</td>`).join('')}</tr>`).join('')}</tbody></table></div>`:`<div class="empty">${empty}</div>`;
const actions=(type,r)=>{const i=db()[type].indexOf(r);return `<button class="alt" data-edit="${type}" data-i="${i}">Edit</button> <button class="alt" data-del="${type}" data-i="${i}">Delete</button>`;};
const orderTable=(list,edit)=>table(['Order','Date','Customer','Product','Qty','Price','Amount','Status','Payment','Source',...(edit?['Actions']:[])],
 list.map(o=>[esc(o.id),o.date,esc(o.customerName)+' ('+esc(o.customerId)+')',esc(o.product),o.qty,money(o.price),money(amount(o)),o.status,o.payment,o.source,...(edit?[actions('orders',o)]:[])]),'No orders in this period. Use “Add order” or clear the date filter.');
const chartBox=(id,t)=>card(t,`<div class="chart"><canvas id="${id}" role="img" aria-label="${t}"></canvas></div>`);
function draw(id,type,labels,data,label){const el=$(id);if(!el)return;
 const none=!data.some(x=>x);if(none||!window.Chart){el.parentNode.innerHTML=`<div class="empty">${none?'No data for this period yet.':'Charts need an internet connection to load Chart.js.'}</div>`;return;}
 const ink=getComputedStyle(document.body).color;Chart.defaults.color=ink;
 charts.push(new Chart(el,{type,data:{labels,datasets:[{label,data,backgroundColor:type==='line'?'#c79a5540':type==='doughnut'?COLORS:'#8a5a3b',borderColor:type==='doughnut'?'transparent':'#8a5a3b',fill:true}]},options:{animation:false,maintainAspectRatio:false,plugins:{legend:{display:type==='doughnut',position:'bottom'}},scales:type==='doughnut'?{}:{y:{beginAtZero:true}}}}));}
const kpis=list=>`<div class="grid kpis">${list.map(([t,v,s])=>`<div class="card kpi"><span>${t}</span><b>${v}</b><span>${s}</span></div>`).join('')}</div>`;
const statusCards=()=>card('Order status',table(['Status','Orders','Order value'],STATUS.map(s=>{const r=orders().filter(o=>o.status===s);return[s,r.length,money(sum(r,amount))]}),''));
const productTable=()=>table(['Product','Units sold','Revenue'],products().map(p=>[esc(p.n),p.units,money(p.rev)]),'No products yet.');
const srcVisits=s=>sum(visits().filter(v=>v.source===s),v=>v.count);

function render(){
 charts.forEach(c=>c.destroy());charts=[];
 const o=orders(),sold=o.filter(received),v=sum(visits(),x=>x.count),n=o.filter(counted).length;
 $('title').textContent=PAGES[page];
 $('nav').innerHTML=PAGES.map((p,i)=>`<button data-page="${i}" class="${i===page?'on':''}">${p}</button>`).join('');
 $('note').innerHTML='Local prototype: not connected to WhatsApp, couriers, payment gateways or a cloud database. No live tracking. Do not enter phone numbers, addresses or payment details.'+(saveMsg?`<div class="err">${saveMsg}</div>`:'');
 let h='';
 if(page===0)h=kpis([['Total revenue',money(sum(sold,amount)),'Delivered and payment received'],['Active customers',activeCustomers().length,'30 days to '+asOf()],['Conversion rate',conversion(n,v),n+' orders / '+v+' visits'],['Total units sold',sum(sold,x=>x.qty),'Packs from received sales']])
  +`<div class="grid">${chartBox('cSales','Monthly sales growth')}${chartBox('cSrc','Traffic sources')}${chartBox('cProd','Top products by units sold')}${statusCards()}</div>`+card('Recent transactions',orderTable(o.slice(0,6)));
 if(page===1)h=statusCards()+card('All orders',orderTable(o,true)+'<p class="mute">Revenue counts only Delivered orders marked Paid or COD Collected.</p><button data-csv>Export CSV</button>');
 if(page===2)h=card('Customer database',`<p><button data-add="customers">Add customer</button></p><p class="mute">${activeCustomers().length} active in the 30 days to ${asOf()}. The date filter does not hide customers.</p>`+table(['ID','Name','First seen','Last active','Source','Orders','Actions'],db().customers.map(c=>[esc(c.id),esc(c.name),c.firstSeen,c.lastActive,c.source,db().orders.filter(x=>x.customerId===c.id).length,actions('customers',c)]),'No customers yet. Add one, or add an order to create one.'));
 if(page===3)h=`<div class="grid">${chartBox('cSrc','Visits by source')}${chartBox('cOrd','Orders by source')}</div>`+card('Source performance',table(['Source','Visits','Orders','Conversion'],SRC.map(s=>{const x=o.filter(r=>r.source===s&&counted(r)).length;return[s,srcVisits(s),x,conversion(x,srcVisits(s))]}),'')+'<p class="mute">Orders exclude cancelled and refunded. Visits are entered by hand.</p>')
  +card('Recorded visits',`<p><button data-add="visits">Record visits</button></p>`+table(['Date','Source','Visits','Actions'],visits().sort((a,b)=>b.date.localeCompare(a.date)).map(x=>[x.date,x.source,x.count,actions('visits',x)]),'No visits recorded for this period.'));
 if(page===4)h=chartBox('cProd','Units sold')+card('Product performance',productTable())+card('Product catalogue',`<p><button data-add="products">Add product</button></p>`+table(['Name','Price','Actions'],db().products.map(p=>[esc(p.name),money(p.price),actions('products',p)]),'No products. Add one before creating orders.'));
 if(page===5)h=chartBox('cSales','Monthly revenue')+card('Monthly revenue and growth',table(['Month','Orders','Revenue','Growth on previous month'],monthly().map(m=>[m.k,m.n,money(m.rev),m.g]),'No orders in this period.'))+`<div class="grid">${statusCards()}${card('Product performance',productTable())}</div>`+card('Transaction history',orderTable(o)+'<p><button data-csv>Export CSV</button></p>');
 if(page===6)h=card('Backup and restore',`<p class="mute">Data stays in this browser. A backup holds all your records.</p><div class="row"><button data-backup>Download JSON backup</button><button class="alt" data-csv>Export orders CSV</button></div><p><label>Restore from JSON backup<input type="file" id="file" accept=".json,application/json"></label></p>`);
 if(page===6)h+=card('Delete all data',`<p class="mute">Removes every order, customer, visit and added product from this browser. This cannot be undone, so download a backup first.</p><button class="danger" data-wipe>Delete all data</button>`);
 $('view').innerHTML=h;
 const m=monthly();draw('cSales','line',m.map(x=>x.k),m.map(x=>x.rev),'Revenue (₹)');
 draw('cSrc','doughnut',SRC,SRC.map(srcVisits),'Visits');
 const p=products().slice(0,6);draw('cProd','bar',p.map(x=>x.n),p.map(x=>x.units),'Units');
 draw('cOrd','bar',SRC,SRC.map(s=>o.filter(r=>r.source===s&&counted(r)).length),'Orders');
}

/* validation, shared by forms and restore */
function invalid(type,r){
 for(const [k,label,t] of F[type]){const x=r[k];
  if(x===undefined||x===null||String(x).trim()==='')return label+' is required.';
  if(t==='int'&&!(Number.isInteger(x)&&x>0&&x<=1e6))return label+' must be a whole number from 1 to 1,000,000.';
  if(t==='money'&&!(typeof x==='number'&&x>0&&x<=1e7))return label+' must be greater than 0.';
  if(t==='date'&&!/^\d{4}-\d{2}-\d{2}$/.test(x))return label+' needs a valid date.';
  if(Array.isArray(t)&&!t.includes(x))return label+' has an unknown value.';
  if((t==='text'||t==='product')&&(typeof x!=='string'||/@|\d{8,}|(\d[\s-]?){10}/.test(x)))return label+': do not enter phone numbers, emails or payment details.';
 }
 if(type==='customers'&&r.lastActive<r.firstSeen)return 'Last active cannot be before first seen.';
 return '';
}
function check(data){for(const t in F){const a=data?.[t];if(!Array.isArray(a)||a.some(r=>!r||invalid(t,r)))throw Error('Invalid '+t);}}

function openForm(type,i){
 const list=db()[type],old=list[i],d=$('dlg');
 if(type==='orders'&&!old&&!db().products.length){ask('Add a product in Products before creating an order.');return;}
 const base=old||(type==='orders'?{id:'',date:asOf(),product:db().products[0].name,price:db().products[0].price}:type==='customers'?{firstSeen:asOf(),lastActive:asOf()}:type==='visits'?{date:asOf()}:{});
 const names=[...new Set([...db().products.map(p=>p.name),base.product].filter(Boolean))];
 d.innerHTML=`<form novalidate><h2>${old?'Edit':'Add'} ${NAMES[type]}</h2><div class="fields">${F[type].map(([k,l,t])=>{const val=base[k]??'',opts=t==='product'?names:Array.isArray(t)?t:null;
  return `<label>${l}${opts?`<select name="${k}">${opts.map(x=>`<option ${x===val?'selected':''}>${esc(x)}</option>`).join('')}</select>`:`<input name="${k}" type="${t==='int'||t==='money'?'number':t}" step="${t==='money'?'0.01':'1'}" value="${esc(val)}" ${type==='customers'&&k==='id'&&old?'readonly':''}>`}</label>`}).join('')}</div><p id="total"></p><p class="err" role="alert"></p><div class="row"><button>Save ${NAMES[type]}</button><button type="button" class="alt" data-close>Cancel</button></div></form>`;
 const form=d.querySelector('form'),el=form.elements;
 const total=()=>{if(type==='orders')$('total').textContent='Order amount: '+money((+el.qty.value||0)*(+el.price.value||0));};
 form.oninput=e=>{if(e.target.name==='product')el.price.value=db().products.find(p=>p.name===el.product.value)?.price??el.price.value;
  if(e.target.name==='customerId'){const c=db().customers.find(c=>c.id===el.customerId.value.trim());if(c)el.customerName.value=c.name;}total();};
 total();
 form.onsubmit=e=>{e.preventDefault();const r={};
  for(const [k,,t] of F[type]){const x=el[k].value.trim();r[k]=(t==='int'||t==='money')&&x!==''?Number(x):x;}
  let msg=invalid(type,r);
  const key=type==='products'?'name':type==='visits'?null:'id';
  if(!msg&&key&&list.some((x,j)=>j!==i&&x[key].toLowerCase()===r[key].toLowerCase()))msg='That '+(key==='id'?'ID':'name')+' already exists.';
  const c=type==='orders'&&db().customers.find(c=>c.id===r.customerId);
  if(!msg&&c&&c.name!==r.customerName)msg='Customer ID '+r.customerId+' belongs to '+c.name+'.';
  if(msg){d.querySelector('.err').textContent=msg;return;}
  if(old)list[i]=r;else list.push(r);
  if(type==='orders'){if(c){if(r.date>c.lastActive)c.lastActive=r.date;if(r.date<c.firstSeen)c.firstSeen=r.date;}else db().customers.push({id:r.customerId,name:r.customerName,firstSeen:r.date,lastActive:r.date,source:r.source});}
  if(type==='customers'&&old)db().orders.forEach(x=>{if(x.customerId===r.id)x.customerName=r.name;});
  save();d.close();render();};
 d.showModal();
}
function ask(text,yes){const d=$('dlg');d.innerHTML=`<p>${esc(text)}</p><br><div class="row">${yes?'<button id="yes">Confirm</button>':''}<button class="alt" data-close>${yes?'Cancel':'Close'}</button></div>`;if(yes)$('yes').onclick=()=>{d.close();yes();save();render();};d.showModal();}
function download(name,text,type){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([text],{type}));a.download=name;document.body.append(a);a.click();a.remove();}
function csv(){const o=orders();if(!o.length)return ask('There are no orders to export for this period.');
 const q=x=>{let s=String(x);if(/^[=+\-@]/.test(s))s="'"+s;return '"'+s.replace(/"/g,'""')+'"';};
 const rows=[[...F.orders.map(f=>f[1]),'Amount','Received revenue'],...o.map(r=>[...F.orders.map(f=>r[f[0]]),amount(r),received(r)?amount(r):0])];
 download('datunix-orders.csv','\ufeff'+rows.map(r=>r.map(q).join(',')).join('\r\n'),'text/csv');}

document.addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const a=b.dataset;
 if(a.page!==undefined){page=+a.page;render();scrollTo(0,0);}
 else if(a.add)openForm(a.add);
 else if(a.edit)openForm(a.edit,+a.i);
 else if(a.del){const list=db()[a.del],r=list[+a.i];
  if(a.del==='customers'&&db().orders.some(o=>o.customerId===r.id))ask('This customer has orders. Delete or reassign those orders first.');
  else ask('Delete this '+NAMES[a.del]+'? This cannot be undone.',()=>list.splice(+a.i,1));}
 else if('close' in a)$('dlg').close();
 else if('csv' in a)csv();
 else if('backup' in a)download('datunix-backup-'+iso(new Date())+'.json',JSON.stringify(S,null,2),'application/json');
 else if('wipe' in a)ask('Delete ALL data? Every order, customer, visit and added product will be permanently removed.',()=>{S=blank();locked=false;saveMsg='';$('from').value=$('to').value='';try{localStorage.removeItem('datunix_v1');}catch(e){}});
 else if(b.id==='clear'){$('from').value=$('to').value='';render();}
});
document.addEventListener('change',e=>{const t=e.target;
 if(t.id==='from'||t.id==='to'){if($('from').value&&$('to').value&&$('from').value>$('to').value){t.value='';ask('“From” date must be on or before “To” date.');}render();}
 if(t.id==='file'&&t.files[0])t.files[0].text().then(text=>{let data=JSON.parse(text);if(data.live)data=fromOld(data);check(data);
   ask('Restore this backup? It replaces all records in this browser.',()=>{S={orders:data.orders,customers:data.customers,visits:data.visits,products:data.products};locked=false;saveMsg='';});})
  .catch(()=>ask('That file is not a valid DATUNIX backup. Nothing was changed.')).finally(()=>t.value='');
});
render();
</script>
</body>
</html>
