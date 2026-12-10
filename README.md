<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>LeadPilot — Customer Follow-up</title>
<style>
:root{--bg:#f4f7fb;--panel:#fff;--ink:#152238;--muted:#65738a;--line:#e5ebf3;--blue:#2859d6;--blue2:#eaf0ff;--green:#16845b;--red:#bd4651;--shadow:0 8px 28px rgba(22,40,70,.07)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 Inter,system-ui,-apple-system,Segoe UI,sans-serif}
button,input,select,textarea{font:inherit}button{cursor:pointer;border:0;border-radius:10px;padding:10px 14px;font-weight:650}
.primary{background:var(--blue);color:white}.secondary{background:var(--blue2);color:var(--blue)}.ghost{background:#f2f5f9;color:var(--ink)}.danger{background:#fff0f1;color:var(--red)}
.app{display:grid;grid-template-columns:235px 1fr;min-height:100vh}.side{background:#111e35;color:white;padding:25px 16px;display:flex;flex-direction:column;gap:26px}.brand{font-size:21px;font-weight:800;letter-spacing:-.6px;padding:0 10px}.brand span{color:#8eafff}.tag{font-size:11px;color:#aab8ce;padding:0 10px;margin-top:-23px}.nav{display:grid;gap:7px}.nav button{background:transparent;color:#c6d1e2;text-align:left;padding:12px}.nav button.active,.nav button:hover{background:#263957;color:white}.sidefoot{margin-top:auto;color:#9aabc4;font-size:12px;padding:8px 10px}
main{padding:30px;max-width:1250px;width:100%;margin:auto}.top{display:flex;align-items:center;justify-content:space-between;gap:15px;margin-bottom:25px}.eyebrow{font-size:12px;text-transform:uppercase;letter-spacing:1.1px;color:var(--muted);font-weight:750}.top h1{font-size:27px;margin:3px 0 0;letter-spacing:-.7px}.sub{color:var(--muted);margin-top:5px}.actions{display:flex;gap:8px;flex-wrap:wrap}
.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:20px 0}.card,.panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:18px;box-shadow:var(--shadow)}.metric{font-size:30px;font-weight:800;margin-top:8px}.metriclabel{color:var(--muted);font-size:13px}.panel h2{font-size:17px;margin:0 0 14px}.split{display:grid;grid-template-columns:1.3fr 1fr;gap:15px}.empty{color:var(--muted);padding:20px 0}.tablewrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:620px}th,td{text-align:left;padding:12px 10px;border-bottom:1px solid var(--line);font-size:13px}th{color:var(--muted);font-weight:700}.pill{display:inline-block;border-radius:99px;padding:4px 9px;background:#eef2f8;color:#4a5b73;font-size:11px;font-weight:750}.pill.New{background:#eaf0ff;color:#2859d6}.pill.Contacted{background:#fff4df;color:#9b6500}.pill.Converted{background:#e6f7ef;color:#16845b}.pill.Overdue{background:#fff0f1;color:#bd4651}
.field{display:grid;gap:6px;margin-bottom:13px}.field label{font-size:12px;font-weight:750;color:#526178}.field input,.field select,.field textarea{width:100%;border:1px solid #dbe3ee;border-radius:9px;padding:11px;background:white;color:var(--ink)}textarea{min-height:100px;resize:vertical}.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.hidden{display:none!important}.rowbetween{display:flex;justify-content:space-between;align-items:center;gap:10px}.leadname{font-weight:750}.muted{color:var(--muted);font-size:12px}.feature{padding:12px 0;border-bottom:1px solid var(--line)}.feature:last-child{border:0}.toast{position:fixed;bottom:20px;right:20px;background:#152238;color:white;padding:12px 16px;border-radius:10px;box-shadow:var(--shadow);display:none}.planGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.price{font-size:29px;font-weight:850;margin:8px 0}.small{font-size:12px;color:var(--muted)}
@media(max-width:850px){.app{grid-template-columns:1fr}.side{padding:14px;gap:10px}.brand{padding:0 5px}.tag{margin:0;padding:0 5px}.nav{grid-template-columns:repeat(4,1fr)}.nav button{text-align:center;padding:9px 4px;font-size:12px}.sidefoot{display:none}main{padding:18px}.cards{grid-template-columns:repeat(2,1fr)}.split{grid-template-columns:1fr}.planGrid{grid-template-columns:1fr}}
@media(max-width:440px){.top{align-items:flex-start;flex-direction:column}.formgrid{grid-template-columns:1fr}.cards{gap:9px}.card{padding:14px}.metric{font-size:25px}}
</style>
</head>
<body>
<div class="app">
<aside class="side">
  <div class="brand">✦ Lead<span>Pilot</span></div>
  <div class="tag">CUSTOMER FOLLOW-UP</div>
  <nav class="nav">
    <button class="active" data-page="dashboard">▦ Dashboard</button>
    <button data-page="leads">♧ Customers</button>
    <button data-page="add">＋ Add customer</button>
    <button data-page="writer">✎ AI message writer</button>
    <button data-page="plans">◇ Plans</button>
  </nav>
  <div class="sidefoot">Starter prototype · Demo data stays in this browser</div>
</aside>
<main>
  <section id="dashboard" class="page">
    <div class="top"><div><div class="eyebrow">Overview</div><h1>Your business at a glance</h1><div class="sub">Keep every potential customer moving forward.</div></div><button class="primary" onclick="show('add')">＋ Add customer</button></div>
    <div class="cards">
      <div class="card"><div class="metriclabel">Total customers</div><div class="metric" id="mTotal">0</div></div>
      <div class="card"><div class="metriclabel">New inquiries</div><div class="metric" id="mNew">0</div></div>
      <div class="card"><div class="metriclabel">Contacted</div><div class="metric" id="mContacted">0</div></div>
      <div class="card"><div class="metriclabel">Follow-ups due</div><div class="metric" id="mDue">0</div></div>
    </div>
    <div class="split">
      <div class="panel"><div class="rowbetween"><h2>Follow-ups to handle</h2><button class="secondary" onclick="show('leads')">View all</button></div><div id="dueList"></div></div>
      <div class="panel"><h2>How LeadPilot helps</h2><div class="feature"><b>Stay organized</b><div class="muted">Keep inquiries and customer notes in one place.</div></div><div class="feature"><b>Follow up on time</b><div class="muted">See who needs a reply and when.</div></div><div class="feature"><b>Write faster</b><div class="muted">Draft helpful customer messages in seconds.</div></div></div>
    </div>
  </section>
  <section id="leads" class="page hidden">
    <div class="top"><div><div class="eyebrow">Customer list</div><h1>Customers & inquiries</h1><div class="sub">Track each opportunity from first contact to conversion.</div></div><button class="primary" onclick="show('add')">＋ Add customer</button></div>
    <div class="panel">
      <div class="rowbetween" style="margin-bottom:12px"><input id="search" placeholder="Search names or businesses..." oninput="renderLeads()" style="max-width:310px;border:1px solid #dbe3ee;border-radius:9px;padding:10px"><select id="filter" onchange="renderLeads()" style="border:1px solid #dbe3ee;border-radius:9px;padding:10px"><option value="All">All statuses</option><option>New</option><option>Contacted</option><option>Converted</option></select></div>
      <div class="tablewrap"><table><thead><tr><th>Customer</th><th>Business</th><th>Status</th><th>Follow-up</th><th>Actions</th></tr></thead><tbody id="leadRows"></tbody></table></div>
      <div class="small" style="margin-top:10px">Use fictional information while testing. Do not enter sensitive customer data in this prototype.</div>
    </div>
  </section>
  <section id="add" class="page hidden">
    <div class="top"><div><div class="eyebrow">Customer management</div><h1 id="formTitle">Add a customer</h1><div class="sub">Save the details you need to remember and follow up.</div></div></div>
    <div class="panel" style="max-width:720px">
      <form id="leadForm">
        <input type="hidden" id="editId">
        <div class="formgrid">
          <div class="field"><label>Customer name *</label><input id="name" required placeholder="e.g. Jordan Smith"></div>
          <div class="field"><label>Business name</label><input id="business" placeholder="e.g. Smith Cleaning"></div>
          <div class="field"><label>Contact (email or phone)</label><input id="contact" placeholder="Customer contact"></div>
          <div class="field"><label>Where did they find you?</label><select id="source"><option>Website</option><option>Referral</option><option>Social media</option><option>Phone call</option><option>Other</option></select></div>
          <div class="field"><label>Status</label><select id="status"><option>New</option><option>Contacted</option><option>Converted</option></select></div>
          <div class="field"><label>Follow-up date</label><input id="follow" type="date"></div>
        </div>
        <div class="field"><label>Notes</label><textarea id="notes" placeholder="What service did they ask about? Any details to remember?"></textarea></div>
        <div class="actions"><button class="primary" type="submit">Save customer</button><button class="ghost" type="button" onclick="resetForm();show('leads')">Cancel</button></div>
      </form>
    </div>
  </section>
  <section id="writer" class="page hidden">
    <div class="top"><div><div class="eyebrow">Message helper</div><h1>Follow-up message writer</h1><div class="sub">Create a friendly, professional message to send to a potential customer.</div></div></div>
    <div class="panel" style="max-width:760px">
      <div class="field"><label>Customer name</label><input id="wName" placeholder="e.g. Jordan"></div>
      <div class="field"><label>Business name</label><input id="wBusiness" placeholder="e.g. Smith Cleaning"></div>
      <div class="field"><label>What are you following up about?</label><select id="wReason"><option value="quote">A quote they requested</option><option value="service">A service inquiry</option><option value="booking">A possible booking</option><option value="noresponse">They haven't replied</option></select></div>
      <div class="field"><label>Tone</label><select id="wTone"><option value="friendly">Friendly and professional</option><option value="short">Short and direct</option></select></div>
      <button class="primary" onclick="writeMessage()">Create message</button>
      <div class="field" style="margin-top:18px"><label>Draft message</label><textarea id="message" placeholder="Your message will appear here..."></textarea></div>
      <button class="secondary" onclick="copyMessage()">Copy message</button>
      <p class="small">Prototype note: this uses editable message templates, not a live AI model yet. Review every message before sending.</p>
    </div>
  </section>
  <section id="plans" class="page hidden">
    <div class="top"><div><div class="eyebrow">Possible subscriptions</div><h1>Simple plans that can grow</h1><div class="sub">Proposed pricing for testing with business owners — not active subscriptions.</div></div></div>
    <div class="planGrid">
      <div class="panel"><div class="eyebrow">Starter</div><div class="price">$19<span class="small"> / month</span></div><p class="muted">For solo business owners.</p><div class="feature">Customer tracker</div><div class="feature">Follow-up list</div><div class="feature">Message templates</div></div>
      <div class="panel" style="border:2px solid #9bb5ff"><div class="eyebrow">Pro</div><div class="price">$30<span class="small"> / month</span></div><p class="muted">For growing businesses.</p><div class="feature">Everything in Starter</div><div class="feature">More workflow tools</div><div class="feature">Team features planned</div></div>
      <div class="panel"><div class="eyebrow">Premium</div><div class="price">$49<span class="small"> / month</span></div><p class="muted">For small teams.</p><div class="feature">Everything in Pro</div><div class="feature">Advanced reporting planned</div><div class="feature">More team tools planned</div></div>
    </div>
    <p class="small" style="margin-top:14px">These are pricing ideas only. No payments, accounts, or paid features are connected.</p>
  </section>
</main>
</div>
<div class="toast" id="toast"></div>
<script>
const KEY='leadpilot_demo_v1';
let leads=JSON.parse(localStorage.getItem(KEY)||'null')||[
{id:1,name:'Jordan Smith',business:'Smith Cleaning',contact:'jordan@example.test',source:'Website',status:'New',follow:dateOffset(1),notes:'Asked about a cleaning quote.'},
{id:2,name:'Alex Brown',business:'Brown Landscaping',contact:'alex@example.test',source:'Referral',status:'Contacted',follow:dateOffset(0),notes:'Sent an introduction. Waiting for reply.'},
{id:3,name:'Taylor Jones',business:'Jones Fitness',contact:'taylor@example.test',source:'Social media',status:'Converted',follow:'',notes:'Example of a converted customer.'}
];
function dateOffset(n){let d=new Date();d.setDate(d.getDate()+n);return d.toISOString().slice(0,10)}
function save(){localStorage.setItem(KEY,JSON.stringify(leads));render()}
function show(page){document.querySelectorAll('.page').forEach(x=>x.classList.add('hidden'));document.getElementById(page).classList.remove('hidden');document.querySelectorAll('.nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===page));if(page==='leads')renderLeads();if(page==='dashboard')render()}
document.querySelectorAll('.nav button').forEach(b=>b.addEventListener('click',()=>show(b.dataset.page)));
function render(){let due=leads.filter(l=>l.follow&&l.follow<=dateOffset(0)&&l.status!=='Converted');document.getElementById('mTotal').textContent=leads.length;document.getElementById('mNew').textContent=leads.filter(l=>l.status==='New').length;document.getElementById('mContacted').textContent=leads.filter(l=>l.status==='Contacted').length;document.getElementById('mDue').textContent=due.length;document.getElementById('dueList').innerHTML=due.length?due.map(l=>`<div class="feature rowbetween"><div><b>${esc(l.name)}</b><div class="muted">${esc(l.business||'No business')} · ${l.follow<dateOffset(0)?'Overdue':'Due today'}</div></div><button class="secondary" onclick="editLead(${l.id})">Open</button></div>`).join(''):'<div class="empty">You are all caught up. Add a customer to get started.</div>'}
function renderLeads(){let q=(document.getElementById('search')?.value||'').toLowerCase(),f=document.getElementById('filter')?.value||'All';let arr=leads.filter(l=>(f==='All'||l.status===f)&&[l.name,l.business,l.contact].join(' ').toLowerCase().includes(q));document.getElementById('leadRows').innerHTML=arr.length?arr.map(l=>`<tr><td><div class="leadname">${esc(l.name)}</div><div class="muted">${esc(l.contact||'')}</div></td><td>${esc(l.business||'—')}</td><td><select aria-label="Status for ${esc(l.name)}" onchange="changeStatus(${l.id},this.value)" style="border:0;background:transparent"><option ${l.status==='New'?'selected':''}>New</option><option ${l.status==='Contacted'?'selected':''}>Contacted</option><option ${l.status==='Converted'?'selected':''}>Converted</option></select></td><td>${l.follow||'—'} ${l.follow&&l.follow<dateOffset(0)&&l.status!=='Converted'?'<span class="pill Overdue">Overdue</span>':''}</td><td><button class="secondary" onclick="editLead(${l.id})">Edit</button> <button class="danger" onclick="deleteLead(${l.id})">Delete</button></td></tr>`).join(''):'<tr><td colspan="5" class="empty">No customers found.</td></tr>'}
function resetForm(){document.getElementById('leadForm').reset();document.getElementById('editId').value='';document.getElementById('formTitle').textContent='Add a customer'}
function editLead(id){let l=leads.find(x=>x.id===id);if(!l)return;show('add');document.getElementById('formTitle').textContent='Edit customer';document.getElementById('editId').value=l.id;['name','business','contact','source','status','follow','notes'].forEach(k=>document.getElementById(k).value=l[k]||'')}
document.getElementById('leadForm').addEventListener('submit',e=>{e.preventDefault();let id=Number(document.getElementById('editId').value);let item={id:id||Date.now(),name:v('name'),business:v('business'),contact:v('contact'),source:v('source'),status:v('status'),follow:v('follow'),notes:v('notes')};if(id)leads=leads.map(l=>l.id===id?item:l);else leads.unshift(item);save();resetForm();show('leads');toast('Customer saved')});
function v(id){return document.getElementById(id).value.trim()}
function changeStatus(id,status){leads=leads.map(l=>l.id===id?{...l,status}:l);save()}
function deleteLead(id){if(confirm('Delete this customer from this browser?')){leads=leads.filter(l=>l.id!==id);save()}}
function writeMessage(){let n=document.getElementById('wName').value.trim()||'there',b=document.getElementById('wBusiness').value.trim()||'our team',r=document.getElementById('wReason').value,t=document.getElementById('wTone').value;let topic={quote:'the quote you requested',service:'your interest in our services',booking:'a possible booking',noresponse:'my previous message'}[r];let msg=t==='short'?`Hi ${n}, just following up about ${topic}. Are you still interested? Let me know if you have any questions. — ${b}`:`Hi ${n}, I hope you're doing well! I wanted to follow up about ${topic}. We'd be happy to answer any questions or help you figure out the next step. If you're still interested, just reply here and we'll be glad to help. Thanks! — ${b}`;document.getElementById('message').value=msg}
async function copyMessage(){let m=document.getElementById('message').value;if(!m){toast('Create a message first');return}try{await navigator.clipboard.writeText(m);toast('Message copied')}catch(e){document.getElementById('message').select();toast('Select and copy the message')}}
function esc(s){return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function toast(s){let t=document.getElementById('toast');t.textContent=s;t.style.display='block';setTimeout(()=>t.style.display='none',2200)}
render();
</script>
</body></html>
