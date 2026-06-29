[hospital_admission_readiness_simulator.html](https://github.com/user-attachments/files/29463327/hospital_admission_readiness_simulator.html)# Day28
Build a Hospital Admission Readiness Simulator
[Uploading hos
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--font-sans);color:var(--text-primary)}
.app{max-width:680px;margin:0 auto;padding:1.5rem 0}
.hdr{display:flex;align-items:center;gap:10px;margin-bottom:1.5rem;padding-bottom:1rem;border-bottom:0.5px solid var(--border)}
.hdr-icon{width:36px;height:36px;background:var(--bg-accent);border-radius:var(--radius);display:flex;align-items:center;justify-content:center}
.hdr-icon i{color:var(--text-accent);font-size:18px}
.hdr h1{font-size:16px;font-weight:500;color:var(--text-primary)}
.hdr p{font-size:12px;color:var(--text-secondary)}
.section{background:var(--surface-2);border:0.5px solid var(--border);border-radius:12px;padding:1.25rem;margin-bottom:1rem}
.sec-title{font-size:13px;font-weight:500;color:var(--text-secondary);text-transform:uppercase;letter-spacing:.05em;margin-bottom:.875rem}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:.75rem}
.form-grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:.75rem}
.form-full{grid-column:1/-1}
label{font-size:12px;color:var(--text-secondary);display:block;margin-bottom:4px}
input,select{width:100%;padding:7px 10px;font-size:13px;background:var(--surface-1);border:0.5px solid var(--border-strong);border-radius:var(--radius);color:var(--text-primary);font-family:var(--font-sans)}
input:focus,select:focus{outline:none;border-color:var(--border-accent)}
.obs-notice{background:var(--bg-warning);border:0.5px solid var(--border-warning);border-radius:var(--radius);padding:.75rem 1rem;font-size:12px;color:var(--text-warning);line-height:1.5;margin-top:.5rem}
.obs-notice i{vertical-align:-2px;margin-right:6px}
.iq-notice{background:var(--bg-accent);border:0.5px solid var(--border-accent);border-radius:var(--radius);padding:.625rem .875rem;font-size:12px;color:var(--text-accent);line-height:1.5;margin-top:.75rem}
.iq-notice i{vertical-align:-2px;margin-right:6px}
.btn-primary{width:100%;padding:10px;font-size:14px;font-weight:500;background:var(--text-primary);color:var(--surface-2);border:none;border-radius:var(--radius);cursor:pointer;margin-top:1rem;font-family:var(--font-sans)}
.btn-primary:hover{opacity:.88}
.btn-secondary{padding:7px 14px;font-size:12px;font-weight:500;background:var(--surface-1);color:var(--text-primary);border:0.5px solid var(--border-strong);border-radius:var(--radius);cursor:pointer;font-family:var(--font-sans);white-space:nowrap}
.btn-secondary:hover{background:var(--surface-0)}
.btn-secondary.active{background:var(--bg-accent);border-color:var(--border-accent);color:var(--text-accent)}
.badge{display:inline-flex;align-items:center;gap:4px;padding:3px 8px;border-radius:20px;font-size:11px;font-weight:500}
.badge-success{background:var(--bg-success);color:var(--text-success)}
.badge-danger{background:var(--bg-danger);color:var(--text-danger)}
.badge-warning{background:var(--bg-warning);color:var(--text-warning)}
.badge-accent{background:var(--bg-accent);color:var(--text-accent)}
.badge-neutral{background:var(--surface-1);color:var(--text-secondary);border:0.5px solid var(--border)}
.score-ring{position:relative;width:90px;height:90px;flex-shrink:0}
.score-ring svg{transform:rotate(-90deg)}
.score-ring .score-val{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.score-val .num{font-size:22px;font-weight:500;line-height:1}
.score-val .pct{font-size:11px;color:var(--text-secondary)}
.score-row{display:flex;align-items:center;gap:1rem}
.score-details{flex:1}
.status-grid{display:grid;grid-template-columns:1fr 1fr;gap:.5rem;margin-top:.75rem}
.status-item{background:var(--surface-1);border:0.5px solid var(--border);border-radius:var(--radius);padding:.625rem .875rem;display:flex;justify-content:space-between;align-items:center}
.status-label{font-size:12px;color:var(--text-secondary)}
.pa-branch{background:var(--surface-1);border:0.5px solid var(--border);border-radius:var(--radius);padding:1rem;margin-top:.75rem}
.pa-branch-title{font-size:13px;font-weight:500;margin-bottom:.5rem}
.pa-actions{display:flex;flex-wrap:wrap;gap:.5rem;margin-top:.625rem}
.progress-bar{height:6px;background:var(--surface-0);border-radius:3px;overflow:hidden;margin-top:.5rem}
.progress-fill{height:100%;border-radius:3px;transition:width .6s ease}
.weight-list{display:flex;flex-direction:column;gap:.375rem;margin-top:.625rem}
.weight-item{display:flex;align-items:center;gap:.625rem}
.weight-label{font-size:12px;color:var(--text-secondary);width:160px;flex-shrink:0}
.weight-bar{flex:1;height:4px;background:var(--surface-0);border-radius:2px;overflow:hidden}
.weight-fill{height:100%;border-radius:2px;background:var(--fill-accent)}
.weight-pct{font-size:11px;color:var(--text-muted);width:30px;text-align:right;flex-shrink:0}
.timeline{display:flex;flex-direction:column;gap:0;margin-top:.75rem}
.tl-item{display:flex;gap:.75rem;align-items:flex-start;padding-bottom:.75rem}
.tl-item:last-child{padding-bottom:0}
.tl-dot{width:20px;height:20px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px}
.tl-dot.done{background:var(--bg-success)}
.tl-dot.active{background:var(--bg-accent)}
.tl-dot.pending{background:var(--surface-0);border:0.5px solid var(--border)}
.tl-dot i{font-size:11px}
.tl-dot.done i{color:var(--text-success)}
.tl-dot.active i{color:var(--text-accent)}
.tl-dot.pending i{color:var(--text-muted)}
.tl-line-wrap{display:flex;flex-direction:column;position:relative}
.tl-connector{width:1px;height:100%;background:var(--border);margin:0 9.5px}
.tl-text{font-size:12px;color:var(--text-secondary);padding-top:2px}
.tl-text strong{color:var(--text-primary);font-weight:500}
.care-grid{display:grid;grid-template-columns:1fr 1fr;gap:.5rem;margin-top:.75rem}
.care-card{background:var(--surface-1);border:0.5px solid var(--border);border-radius:var(--radius);padding:.75rem}
.care-card-hdr{display:flex;align-items:center;gap:.5rem;margin-bottom:.375rem}
.care-card-hdr i{font-size:15px;color:var(--text-accent)}
.care-card-hdr span{font-size:12px;font-weight:500}
.care-card p{font-size:11px;color:var(--text-secondary);line-height:1.5}
.risk-grid{display:grid;grid-template-columns:1fr 1fr;gap:.5rem;margin-top:.75rem}
.risk-card{background:var(--surface-1);border:0.5px solid var(--border);border-radius:var(--radius);padding:.75rem}
.risk-label{font-size:12px;font-weight:500;margin-bottom:.25rem}
.risk-bar-wrap{height:5px;background:var(--surface-0);border-radius:3px;overflow:hidden;margin-bottom:.375rem}
.risk-bar{height:100%;border-radius:3px}
.risk-note{font-size:11px;color:var(--text-secondary);line-height:1.4}
.gov-box{background:var(--bg-accent);border:0.5px solid var(--border-accent);border-radius:var(--radius);padding:.875rem 1rem;margin-top:.75rem}
.gov-box p{font-size:12px;color:var(--text-accent);line-height:1.6}
.final-admit{background:var(--bg-success);border:0.5px solid var(--border-success);border-radius:12px;padding:1.25rem;margin-bottom:1rem}
.final-not-ready{background:var(--bg-warning);border:0.5px solid var(--border-warning);border-radius:12px;padding:1.25rem;margin-bottom:1rem}
.final-title{font-size:15px;font-weight:500;margin-bottom:.5rem;display:flex;align-items:center;gap:.5rem}
.final-item{font-size:12px;padding:.25rem 0;border-bottom:0.5px solid var(--border);line-height:1.5}
.final-item:last-child{border-bottom:none}
.workflow-actions{display:flex;flex-wrap:wrap;gap:.5rem;margin-top:.75rem}
.action-btn{padding:7px 12px;font-size:12px;font-weight:500;background:var(--surface-1);color:var(--text-primary);border:0.5px solid var(--border-strong);border-radius:var(--radius);cursor:pointer;font-family:var(--font-sans);display:flex;align-items:center;gap:.375rem}
.action-btn:hover{background:var(--bg-accent);border-color:var(--border-accent);color:var(--text-accent)}
.action-btn.done{background:var(--bg-success);border-color:var(--border-success);color:var(--text-success)}
.action-btn i{font-size:13px}
.divider{height:0.5px;background:var(--border);margin:1rem 0}
.illus-note{font-size:11px;color:var(--text-muted);font-style:italic;margin-top:.375rem}
</style>

<h2 class="sr-only">Hospital admission readiness simulator — intake and workflow analysis for admission coordinators</h2>

<div class="app">
  <div class="hdr">
    <div class="hdr-icon"><i class="ti ti-building-hospital" aria-hidden="true"></i></div>
    <div>
      <h1>Hospital Admission Readiness Simulator</h1>
      <p>Role: Admission Coordinator — Training Environment</p>
    </div>
  </div>

  <div id="setup-phase">
    <div class="section">
      <div class="sec-title">Provider &amp; Physician</div>
      <div class="form-grid">
        <div>
          <label for="provider">Facility / Provider</label>
          <select id="provider">
            <option value="">Select provider…</option>
            <option>Metro Regional Medical Center (illustrative)</option>
            <option>Lakeside General Hospital (illustrative)</option>
            <option>Valley Health System (illustrative)</option>
            <option>Summit University Hospital (illustrative)</option>
          </select>
        </div>
        <div>
          <label for="physician">Attending Physician</label>
          <select id="physician">
            <option value="">Select physician…</option>
            <option>Dr. A. Patel, MD — Cardiology (illustrative)</option>
            <option>Dr. R. Chen, MD — Hospitalist (illustrative)</option>
            <option>Dr. M. Okafor, MD — Pulmonology (illustrative)</option>
            <option>Dr. S. Williams, MD — Orthopedics (illustrative)</option>
            <option>Dr. J. Rivera, MD — Emergency Medicine (illustrative)</option>
          </select>
        </div>
      </div>
      <div class="illus-note">All provider and payer names shown are illustrative training data only.</div>
    </div>

    <div class="section">
      <div class="sec-title">Clinical Details</div>
      <div class="form-grid">
        <div>
          <label for="diagnosis">Primary Diagnosis</label>
          <select id="diagnosis" onchange="onDiagChange()">
            <option value="">Select diagnosis…</option>
            <option value="ami">Acute MI</option>
            <option value="chf">CHF</option>
            <option value="pneumonia">Pneumonia</option>
            <option value="elective">Elective Surgery</option>
            <option value="hip">Hip Fracture</option>
          </select>
        </div>
        <div>
          <label for="admission-type">Admission Type</label>
          <select id="admission-type" onchange="onAdmTypeChange()">
            <option value="">Select type…</option>
            <option value="inpatient">Inpatient</option>
            <option value="observation">Observation</option>
            <option value="emergency">Emergency</option>
            <option value="icu">ICU</option>
            <option value="sameday">Same-Day Surgery</option>
          </select>
        </div>
      </div>
      <div id="obs-notice" style="display:none" class="obs-notice">
        <i class="ti ti-alert-triangle" aria-hidden="true"></i>
        <strong>Observation status notice:</strong> CMS 2-Midnight Rule applies — different cost-sharing, SNF eligibility, and billing than inpatient. Medicare patients require written MOON notification.
      </div>
      <div id="iq-notice" style="display:none" class="iq-notice">
        <i class="ti ti-clipboard-check" aria-hidden="true"></i>
        <strong>Medical necessity criteria:</strong> InterQual/Milliman thresholds apply — ensure documentation meets medical necessity standards before UR review.
      </div>
    </div>

    <div class="section">
      <div class="sec-title">Authorization &amp; Scheduling</div>
      <div class="form-grid-3">
        <div>
          <label for="payer">Insurance / Payer</label>
          <select id="payer">
            <option value="">Select payer…</option>
            <option>BlueCross Horizon (illustrative)</option>
            <option>MediFirst Advantage (illustrative)</option>
            <option>United Community Plan (illustrative)</option>
            <option>Aetna Premier (illustrative)</option>
            <option>Medicare FFS</option>
            <option>Medicaid State Plan</option>
          </select>
        </div>
        <div>
          <label for="pa-status">PA Status</label>
          <select id="pa-status">
            <option value="">Select status…</option>
            <option value="approved">Approved</option>
            <option value="pending">Pending</option>
            <option value="denied">Denied</option>
          </select>
        </div>
        <div>
          <label for="adm-date">Admission Date</label>
          <input type="date" id="adm-date">
        </div>
      </div>
    </div>

    <button class="btn-primary" onclick="analyzeAdmission()">
      <i class="ti ti-stethoscope" aria-hidden="true"></i> Analyze Admission Readiness
    </button>
  </div>

  <div id="analysis-phase" style="display:none">
    <div id="score-section" class="section">
      <div class="sec-title">Readiness Assessment</div>
      <div class="score-row">
        <div class="score-ring">
          <svg width="90" height="90" viewBox="0 0 90 90">
            <circle cx="45" cy="45" r="38" fill="none" stroke="var(--surface-0)" stroke-width="8"/>
            <circle id="score-arc" cx="45" cy="45" r="38" fill="none" stroke="var(--fill-accent)" stroke-width="8" stroke-linecap="round" stroke-dasharray="238.76" stroke-dashoffset="238.76"/>
          </svg>
          <div class="score-val">
            <span class="num" id="score-num">0%</span>
            <span class="pct">readiness</span>
          </div>
        </div>
        <div class="score-details">
          <div id="score-label" style="font-size:14px;font-weight:500;margin-bottom:.375rem"></div>
          <div id="score-sub" style="font-size:12px;color:var(--text-secondary);line-height:1.5"></div>
          <div class="progress-bar" style="margin-top:.625rem">
            <div id="score-progress" class="progress-fill" style="width:0%;background:var(--fill-accent)"></div>
          </div>
        </div>
      </div>
      <div class="weight-list">
        <div class="weight-item"><span class="weight-label">PA Status</span><div class="weight-bar"><div class="weight-fill" id="w-pa" style="width:0%"></div></div><span class="weight-pct">25%</span></div>
        <div class="weight-item"><span class="weight-label">Clinical Documentation</span><div class="weight-bar"><div class="weight-fill" id="w-doc" style="width:0%"></div></div><span class="weight-pct">20%</span></div>
        <div class="weight-item"><span class="weight-label">Physician Orders</span><div class="weight-bar"><div class="weight-fill" id="w-orders" style="width:0%"></div></div><span class="weight-pct">20%</span></div>
        <div class="weight-item"><span class="weight-label">Insurance Verification</span><div class="weight-bar"><div class="weight-fill" id="w-ins" style="width:0%"></div></div><span class="weight-pct">15%</span></div>
        <div class="weight-item"><span class="weight-label">Consent</span><div class="weight-bar"><div class="weight-fill" id="w-consent" style="width:0%"></div></div><span class="weight-pct">10%</span></div>
        <div class="weight-item"><span class="weight-label">Bed Assignment</span><div class="weight-bar"><div class="weight-fill" id="w-bed" style="width:0%"></div></div><span class="weight-pct">10%</span></div>
      </div>
    </div>

    <div id="status-section" class="section">
      <div class="sec-title">Component Status</div>
      <div class="status-grid" id="status-grid"></div>
    </div>

    <div id="pa-section" class="section">
      <div class="sec-title">Prior Authorization</div>
      <div id="pa-content"></div>
    </div>

    <div id="workflow-section" class="section">
      <div class="sec-title">Workflow Actions</div>
      <div class="workflow-actions" id="workflow-actions"></div>
    </div>

    <div id="timeline-section" class="section">
      <div class="sec-title">Admission Timeline</div>
      <div class="timeline" id="timeline"></div>
    </div>

    <div id="care-section" class="section">
      <div class="sec-title">Care Coordination</div>
      <div class="care-grid" id="care-grid"></div>
    </div>

    <div id="risk-section" class="section">
      <div class="sec-title">Risk Tracking</div>
      <div class="risk-grid" id="risk-grid"></div>
    </div>

    <div id="gov-section" style="display:none" class="section">
      <div class="sec-title">Governance Snapshot</div>
      <div class="gov-box">
        <p><i class="ti ti-chart-bar" aria-hidden="true" style="vertical-align:-2px;margin-right:6px"></i><strong>Industry benchmarks (estimates only):</strong> PA turnaround 3–5 days · Inpatient denial rate ~8–10% (CMS) · PA rework cost ~$11/transaction (CAQH)</p>
      </div>
    </div>

    <div id="final-section"></div>

    <button class="btn-secondary" onclick="resetSim()" style="width:100%;margin-top:.5rem">
      <i class="ti ti-refresh" aria-hidden="true"></i> Start new simulation
    </button>
  </div>
</div>

<script>
var state={
  paStatus:'',diagnosis:'',admType:'',score:0,
  paAppealed:false,
  actions:{bed:false,ins:false,doc:false,consent:false,physician:false,nursing:false,arrival:false},
  denialOverrideViaAppeal:false
};

function onAdmTypeChange(){
  var v=document.getElementById('admission-type').value;
  document.getElementById('obs-notice').style.display=(v==='observation')?'block':'none';
}
function onDiagChange(){
  var v=document.getElementById('diagnosis').value;
  document.getElementById('iq-notice').style.display=(v==='ami'||v==='chf')?'block':'none';
}

function computeScore(){
  var pa=state.paStatus;
  var dx=state.diagnosis;
  var at=state.admType;
  var a=state.actions;
  var appealed=state.denialOverrideViaAppeal;

  var weights={pa:25,doc:20,orders:20,ins:15,consent:10,bed:10};
  var scores={pa:0,doc:0,orders:0,ins:0,consent:0,bed:0};

  if(pa==='approved'||appealed){scores.pa=100;}
  else if(pa==='pending'){scores.pa=40;}
  else if(pa==='denied'){scores.pa=0;}

  scores.doc=a.doc?90:30;
  scores.orders=a.physician?85:25;
  scores.ins=a.ins?100:35;
  scores.consent=a.consent?100:20;
  scores.bed=a.bed?100:30;

  var raw=0;
  for(var k in weights){raw+=scores[k]*weights[k]/100;}

  if(pa==='denied'&&at==='icu'&&!appealed){
    raw=Math.min(raw,65);
  }

  return{total:Math.round(raw),scores:scores};
}

function setWeight(id,pct){
  document.getElementById(id).style.width=Math.min(100,pct)+'%';
}

function renderScore(){
  var r=computeScore();
  state.score=r.total;
  var s=r.scores;

  document.getElementById('score-num').textContent=r.total+'%';
  document.getElementById('score-progress').style.width=r.total+'%';

  var circ=238.76;
  var offset=circ-(circ*r.total/100);
  var arc=document.getElementById('score-arc');
  arc.setAttribute('stroke-dashoffset',offset.toFixed(2));

  var color='var(--fill-accent)';
  if(r.total>=90){color='var(--fill-success)';}
  else if(r.total<50){color='var(--fill-danger)';}
  else if(r.total<70){color='var(--fill-warning)';}
  arc.setAttribute('stroke',color);
  document.getElementById('score-progress').style.background=color;

  var lbl='';var sub='';
  if(r.total<50){lbl='Not ready';sub='Critical gaps require immediate attention before admission can proceed.';}
  else if(r.total<70){lbl='Partially ready';sub='Key items outstanding. Complete workflow actions to advance readiness.';}
  else if(r.total<90){lbl='Approaching readiness';sub='Most components in order. Final steps required for admission clearance.';}
  else{lbl='Ready for admission';sub='All required components satisfied. Admission may proceed.';}

  document.getElementById('score-label').textContent=lbl;
  document.getElementById('score-sub').textContent=sub;

  setWeight('w-pa',s.pa);
  setWeight('w-doc',s.doc);
  setWeight('w-orders',s.orders);
  setWeight('w-ins',s.ins);
  setWeight('w-consent',s.consent);
  setWeight('w-bed',s.bed);

  if(r.total>=75){document.getElementById('gov-section').style.display='block';}
  else{document.getElementById('gov-section').style.display='none';}

  renderFinal(r.total);
}

function badgeHtml(text,type){
  return'<span class="badge badge-'+type+'">'+text+'</span>';
}

function renderStatusGrid(){
  var pa=state.paStatus;var a=state.actions;var ap=state.denialOverrideViaAppeal;
  var items=[
    {label:'Prior Authorization',status:(pa==='approved'||ap)?'Approved':pa==='pending'?'Pending':'Denied',type:(pa==='approved'||ap)?'success':pa==='pending'?'warning':'danger'},
    {label:'Insurance Verification',status:a.ins?'Verified':'Pending',type:a.ins?'success':'warning'},
    {label:'Bed Assignment',status:a.bed?'Assigned':'Unassigned',type:a.bed?'success':'accent'},
    {label:'Clinical Documentation',status:a.doc?'Uploaded':'Incomplete',type:a.doc?'success':'warning'},
    {label:'Physician Orders',status:a.physician?'Confirmed':'Pending',type:a.physician?'success':'warning'},
    {label:'Consent',status:a.consent?'Complete':'Not obtained',type:a.consent?'success':'danger'},
  ];
  var html='';
  items.forEach(function(it){
    html+='<div class="status-item"><span class="status-label">'+it.label+'</span>'+badgeHtml(it.status,it.type)+'</div>';
  });
  document.getElementById('status-grid').innerHTML=html;
}

function renderPA(){
  var pa=state.paStatus;var ap=state.denialOverrideViaAppeal;
  var html='';
  if(pa==='approved'||ap){
    html='<div style="display:flex;align-items:center;gap:.5rem;margin-bottom:.5rem">'+badgeHtml('<i class="ti ti-check"></i> Approved','success')+'<span style="font-size:13px;color:var(--text-secondary)">Prior authorization secured. Proceed with admission workflow.</span></div>';
  } else if(pa==='pending'){
    html='<div style="margin-bottom:.5rem">'+badgeHtml('Pending','warning')+'</div>';
    html+='<p style="font-size:12px;color:var(--text-secondary);margin-bottom:.625rem">Authorization request submitted and under payer review. Complete pending actions to expedite.</p>';
    html+='<div class="pa-actions">';
    html+='<button class="btn-secondary" onclick="paAction(\'followup\')"><i class="ti ti-phone" aria-hidden="true"></i> Follow up with payer</button>';
    html+='<button class="btn-secondary" onclick="paAction(\'uploaddoc\')"><i class="ti ti-upload" aria-hidden="true"></i> Upload supporting docs</button>';
    html+='<button class="btn-secondary" onclick="paAction(\'contactmd\')"><i class="ti ti-user-md" aria-hidden="true"></i> Contact physician</button>';
    html+='</div>';
  } else if(pa==='denied'&&!ap){
    html='<div style="margin-bottom:.5rem">'+badgeHtml('Denied','danger')+'</div>';
    html+='<p style="font-size:12px;color:var(--text-secondary);margin-bottom:.625rem">Authorization request denied by payer. Take action to initiate the appeal process.</p>';
    html+='<div class="pa-actions">';
    html+='<button class="btn-secondary" onclick="paAction(\'reviewreason\')"><i class="ti ti-file-search" aria-hidden="true"></i> Review denial reason</button>';
    html+='<button class="btn-secondary" onclick="paAction(\'contactins\')"><i class="ti ti-headset" aria-hidden="true"></i> Contact insurance</button>';
    html+='<button class="btn-secondary" onclick="paAction(\'appeal\')" id="btn-appeal"><i class="ti ti-gavel" aria-hidden="true"></i> Submit appeal</button>';
    html+='</div>';
  }
  document.getElementById('pa-content').innerHTML=html;
}

function paAction(type){
  var msgs={
    followup:'Payer follow-up initiated. Reference number logged. Expected response: 24–48 hours.',
    uploaddoc:'Clinical documentation uploaded to payer portal. UR team notified.',
    contactmd:'Physician notified via secure message. Addendum request sent.',
    reviewreason:'Denial reason: Insufficient documentation of medical necessity. Code: DN-402.',
    contactins:'Insurance clinical review line contacted. Case escalated to Medical Director.',
    appeal:'Appeal submitted with supporting clinical evidence. Payer has 30 days to respond under ACA. Appeal granted — PA status converted to Approved.'
  };
  if(type==='appeal'){
    state.denialOverrideViaAppeal=true;
    alert(msgs[type]);
    renderPA();
    renderStatusGrid();
    renderScore();
    return;
  }
  alert(msgs[type]);
}

var workflowDefs=[
  {key:'bed',icon:'ti-bed',label:'Assign bed'},
  {key:'ins',icon:'ti-shield-check',label:'Verify insurance'},
  {key:'doc',icon:'ti-file-text',label:'Upload documentation'},
  {key:'consent',icon:'ti-signature',label:'Complete consent'},
  {key:'physician',icon:'ti-user-md',label:'Contact physician'},
  {key:'nursing',icon:'ti-heart-plus',label:'Notify nursing'},
  {key:'arrival',icon:'ti-car-garage',label:'Prepare patient arrival'},
];

function renderWorkflow(){
  var html='';
  workflowDefs.forEach(function(w){
    var done=state.actions[w.key];
    html+='<button class="action-btn'+(done?' done':'')+'" onclick="doAction(\''+w.key+'\')">';
    html+='<i class="ti '+w.icon+'" aria-hidden="true"></i> ';
    html+=done?'<i class="ti ti-check" aria-hidden="true"></i> ':''
    html+=w.label+'</button>';
  });
  document.getElementById('workflow-actions').innerHTML=html;
}

function doAction(key){
  state.actions[key]=true;
  renderWorkflow();
  renderStatusGrid();
  renderScore();
}

var tlSteps=[
  {label:'PA review',sub:'Authorization submitted to payer'},
  {label:'Insurance verification',sub:'Benefits and eligibility confirmed'},
  {label:'Bed assignment',sub:'Unit and room allocated'},
  {label:'Documentation',sub:'Clinical records complete'},
  {label:'Consent',sub:'Patient consent obtained'},
  {label:'Patient arrival',sub:'Transport and registration prepared'},
  {label:'Registration',sub:'Patient identity and insurance confirmed'},
  {label:'Clinical assessment',sub:'Nursing and physician assessment'},
  {label:'Admission complete',sub:'Patient admitted and care plan initiated'},
];

function renderTimeline(){
  var a=state.actions;var pa=state.paStatus;var ap=state.denialOverrideViaAppeal;
  var done=[
    pa==='approved'||ap,
    a.ins,a.bed,a.doc,a.consent,a.arrival,a.arrival&&a.ins,a.physician,
    Object.values(a).every(Boolean)&&(pa==='approved'||ap)
  ];
  var html='';
  tlSteps.forEach(function(s,i){
    var cls=done[i]?'done':(done[i-1]&&!done[i])?'active':'pending';
    var icon=done[i]?'ti-check':cls==='active'?'ti-clock':'ti-point';
    var last=i===tlSteps.length-1;
    html+='<div class="tl-item">';
    html+='<div style="display:flex;flex-direction:column;align-items:center">';
    html+='<div class="tl-dot '+cls+'"><i class="ti '+icon+'" aria-hidden="true"></i></div>';
    if(!last)html+='<div style="width:1px;flex:1;background:var(--border);margin-top:4px;min-height:20px"></div>';
    html+='</div>';
    html+='<div class="tl-text" style="padding-bottom:'+(last?'0':'.75rem')+'"><strong>'+s.label+'</strong><br>'+s.sub+'</div>';
    html+='</div>';
  });
  document.getElementById('timeline').innerHTML=html;
}

function renderCare(){
  var dx=state.diagnosis;
  var cards=[
    {icon:'ti-user-md',title:'Attending physician',body:'Responsible for admission orders, care plan, and clinical documentation. Contact for medical necessity addenda.'},
    {icon:'ti-users',title:'Case manager',body:'Coordinates care transitions, length of stay management, and post-acute planning. Initiates discharge planning on admission.'},
    {icon:'ti-heart-plus',title:'Nursing',body:'Completes initial assessment, care plan activation, and patient/family orientation. Receives notification from coordinator.'},
    {icon:'ti-clipboard-list',title:'Utilization review',body:'Conducts concurrent review using InterQual/Milliman criteria. Identifies denial risk, manages payer communication and documentation.'},
    {icon:'ti-home-move',title:'Discharge planner',body:'Assesses post-acute needs (SNF, home health, rehab). Engages early for complex diagnoses and ICU admissions.'},
  ];
  var html='';
  cards.forEach(function(c){
    html+='<div class="care-card"><div class="care-card-hdr"><i class="ti '+c.icon+'" aria-hidden="true"></i><span>'+c.title+'</span></div><p>'+c.body+'</p></div>';
  });
  document.getElementById('care-grid').innerHTML=html;
}

function renderRisk(){
  var dx=state.diagnosis;var at=state.admType;var pa=state.paStatus;var a=state.actions;var ap=state.denialOverrideViaAppeal;
  var highClinical=(dx==='ami'||dx==='chf'||at==='icu');

  var risks=[
    {label:'Documentation risk',pct:a.doc?15:65,note:'Incomplete clinical documentation increases denial probability.',color:'var(--fill-warning)'},
    {label:'Insurance risk',pct:(a.ins&&(pa==='approved'||ap))?10:(pa==='denied'&&!ap)?90:40,note:'Coverage verification and authorization status drive financial exposure.',color:pa==='denied'&&!ap?'var(--fill-danger)':'var(--fill-warning)'},
    {label:'Bed risk',pct:a.bed?10:45,note:'Unassigned bed may delay patient arrival and clinical assessment.',color:'var(--fill-accent)'},
    {label:'Clinical risk',pct:highClinical?(a.physician?35:80):20,note:highClinical?'Acute MI / CHF / ICU: elevated clinical risk. Physician order confirmation critical.':'Moderate clinical risk. Standard monitoring protocols apply.',color:highClinical&&!a.physician?'var(--fill-danger)':'var(--fill-warning)'},
  ];

  var html='';
  risks.forEach(function(r){
    var lvl=r.pct>=70?'High':r.pct>=40?'Moderate':'Low';
    var badge_type=r.pct>=70?'danger':r.pct>=40?'warning':'success';
    html+='<div class="risk-card">';
    html+='<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:.375rem">';
    html+='<span class="risk-label">'+r.label+'</span>'+badgeHtml(lvl,badge_type);
    html+='</div>';
    html+='<div class="risk-bar-wrap"><div class="risk-bar" style="width:'+r.pct+'%;background:'+r.color+'"></div></div>';
    html+='<p class="risk-note">'+r.note+'</p>';
    html+='</div>';
  });
  document.getElementById('risk-grid').innerHTML=html;
}

function renderFinal(score){
  var el=document.getElementById('final-section');
  if(score>=90){
    var dx={ami:'Acute MI',chf:'CHF',pneumonia:'Pneumonia',elective:'Elective Surgery',hip:'Hip Fracture'}[state.diagnosis]||'—';
    var at={inpatient:'Inpatient',observation:'Observation',emergency:'Emergency',icu:'ICU',sameday:'Same-Day Surgery'}[state.admType]||'—';
    el.innerHTML='<div class="final-admit"><div class="final-title" style="color:var(--text-success)"><i class="ti ti-circle-check" aria-hidden="true"></i> Admit — all clearances satisfied</div>'
      +'<div class="final-item"><strong>Diagnosis:</strong> '+dx+' · <strong>Admission type:</strong> '+at+'</div>'
      +'<div class="final-item"><strong>PA:</strong> Approved (all appeals resolved)</div>'
      +'<div class="final-item"><strong>Insurance:</strong> Verified and benefits confirmed</div>'
      +'<div class="final-item"><strong>Documentation:</strong> Clinical records uploaded and complete</div>'
      +'<div class="final-item"><strong>Physician orders:</strong> Confirmed by attending</div>'
      +'<div class="final-item"><strong>Consent:</strong> Obtained from patient/guardian</div>'
      +'<div class="final-item"><strong>Bed:</strong> Assigned and unit notified</div>'
      +'<div class="final-item"><strong>Next:</strong> Notify nursing of patient arrival ETA. Complete registration at admissions desk.</div>'
      +'</div>';
  } else if(score>=50){
    var missing=[];
    if(state.paStatus==='denied'&&!state.denialOverrideViaAppeal)missing.push('PA appeal required or resubmit authorization');
    if(state.paStatus==='pending')missing.push('PA outcome pending — follow up with payer');
    if(!state.actions.ins)missing.push('Insurance verification not complete');
    if(!state.actions.doc)missing.push('Clinical documentation not uploaded');
    if(!state.actions.consent)missing.push('Patient consent not obtained');
    if(!state.actions.physician)missing.push('Physician orders not confirmed');
    if(!state.actions.bed)missing.push('Bed not yet assigned');
    el.innerHTML='<div class="final-not-ready"><div class="final-title" style="color:var(--text-warning)"><i class="ti ti-alert-triangle" aria-hidden="true"></i> Not ready — '+missing.length+' item(s) outstanding</div>'
      +missing.map(function(m){return'<div class="final-item" style="color:var(--text-warning)"><i class="ti ti-point-filled" aria-hidden="true"></i> '+m+'</div>';}).join('')
      +'</div>';
  } else {
    el.innerHTML='';
  }
}

function analyzeAdmission(){
  var errs=[];
  if(!document.getElementById('provider').value)errs.push('provider');
  if(!document.getElementById('physician').value)errs.push('physician');
  if(!document.getElementById('diagnosis').value)errs.push('diagnosis');
  if(!document.getElementById('admission-type').value)errs.push('admission type');
  if(!document.getElementById('payer').value)errs.push('payer');
  if(!document.getElementById('pa-status').value)errs.push('PA status');
  if(!document.getElementById('adm-date').value)errs.push('admission date');
  if(errs.length){alert('Please complete: '+errs.join(', '));return;}

  state.paStatus=document.getElementById('pa-status').value;
  state.diagnosis=document.getElementById('diagnosis').value;
  state.admType=document.getElementById('admission-type').value;
  state.paAppealed=false;
  state.denialOverrideViaAppeal=false;
  state.actions={bed:false,ins:false,doc:false,consent:false,physician:false,nursing:false,arrival:false};

  document.getElementById('setup-phase').style.display='none';
  document.getElementById('analysis-phase').style.display='block';

  renderStatusGrid();
  renderPA();
  renderWorkflow();
  renderTimeline();
  renderCare();
  renderRisk();

  setTimeout(function(){
    renderScore();
    document.querySelector('#score-section').scrollIntoView({behavior:'smooth',block:'start'});
  },100);
}

function resetSim(){
  state={paStatus:'',diagnosis:'',admType:'',score:0,paAppealed:false,actions:{bed:false,ins:false,doc:false,consent:false,physician:false,nursing:false,arrival:false},denialOverrideViaAppeal:false};
  document.getElementById('setup-phase').style.display='block';
  document.getElementById('analysis-phase').style.display='none';
  document.getElementById('obs-notice').style.display='none';
  document.getElementById('iq-notice').style.display='none';
  document.getElementById('final-section').innerHTML='';
  document.querySelector('.app').scrollIntoView({behavior:'smooth',block:'start'});
}
</script>
pital_admission_readiness_simulator.html…]()
<img width="1572" height="1248" alt="Image 29-06-26 at 4 40 PM" src="https://github.com/user-attachments/assets/dbf779ca-8384-4f7b-847d-17f2af801afb" />
<img width="1514" height="1208" alt="Image 29-06-26 at 4 51 PM" src="https://github.com/user-attachments/assets/c7f838e6-e196-4c75-aea2-5e5336543d60" />
<img width="1460" height="1382" alt="Image 29-06-26 at 4 51 PM (1)" src="https://github.com/user-attachments/assets/643c7330-c2b8-465b-a11d-fed8e86f7256" />
<img width="1420" height="1290" alt="Image 29-06-26 at 4 51 PM (2)" src="https://github.com/user-attachments/assets/e7f51f95-b787-4d1e-a842-8e10807a47b2" />
<img width="2846" height="1470" alt="Image 27-06-26 at 5 22 PM" src="https://github.com/user-attachments/assets/3fac8f5a-0e70-46cf-a612-813f196e150f" />
