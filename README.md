<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Portfolio Dashboard</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;background:#0f1117;color:#e8eaf0}
.header{background:#16182a;color:white;padding:13px 24px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:100;border-bottom:1px solid #2a2d45}
.header h1{font-size:16px;font-weight:600}
.hright{display:flex;align-items:center;gap:8px}
.note{font-size:11px;color:rgba(255,255,255,.6);background:rgba(255,255,255,.08);padding:3px 10px;border-radius:12px}
.status{font-size:12px;padding:4px 12px;border-radius:20px;background:#1D9E75;color:white}
.pbtn{background:#378ADD;border:none;color:white;padding:6px 14px;border-radius:6px;cursor:pointer;font-size:12px;font-weight:600}
.pbtn:hover{background:#2567b0}
.container{max-width:1400px;margin:0 auto;padding:16px}
.section-label{font-size:10px;font-weight:700;color:#6b7194;text-transform:uppercase;letter-spacing:.7px;margin:10px 0 4px;padding-left:2px}
.metrics{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-bottom:3px}
.metric{border-radius:8px;padding:7px 12px;display:flex;flex-direction:column;gap:1px}
.metric.total{background:#1e2240;border-left:3px solid #6070d0}
.metric.sbi{background:#162033;border-left:3px solid #378ADD}
.metric.dhan{background:#0f231a;border-left:3px solid #1D9E75}
.metric.large{background:#131f0b;border-left:3px solid #5a9e1a}
.metric.mid{background:#101928;border-left:3px solid #2d7fd4}
.metric.small{background:#220f18;border-left:3px solid #c04570}
.metric.etf{background:#201a08;border-left:3px solid #F9A825}
.mlabel{font-size:9px;color:#8b90a8;text-transform:uppercase;letter-spacing:.5px;font-weight:600}
.mval{font-size:15px;font-weight:700;line-height:1.2;color:#e8eaf0}
.msub{font-size:9px;color:#6b7194}
.mrow{display:flex;align-items:baseline;gap:5px}
.mbadge{font-size:9px;font-weight:700;padding:1px 5px;border-radius:3px;background:rgba(255,255,255,.08)!important;color:#aab0cc!important;opacity:1}
.green{color:#1D9E75}.red{color:#E24B4A}
.divider{height:1px;background:#2a2d45;margin:8px 0}
.sig-row{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:4px}
.sigcard{border-radius:10px;padding:13px 16px;display:flex;align-items:center;gap:12px}
.signum{font-size:32px;font-weight:800;line-height:1}
.siglabel{font-size:12px;font-weight:700;margin-bottom:2px}
.sigdesc{font-size:10px;opacity:.75}
.tabs{display:flex;gap:4px;margin:14px 0;flex-wrap:wrap;background:#1a1d2e;padding:6px;border-radius:10px;border:1px solid #2a2d45}
.tab{padding:7px 14px;border:none;border-radius:7px;font-size:12px;cursor:pointer;background:transparent;color:#8b90a8;font-family:inherit;font-weight:500}
.tab:hover{background:#23273d}
.tab.active{background:#378ADD;color:white}
.card{background:#1a1d2e;border-radius:10px;padding:15px 18px;margin-bottom:10px;border:1px solid #2a2d45}
.ctitle{font-size:11px;font-weight:700;color:#6b7194;margin-bottom:11px;text-transform:uppercase;letter-spacing:.6px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:10px}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:10px}
.cc{border-radius:10px;padding:14px}
table{width:100%;border-collapse:collapse;font-size:12px}
th{text-align:left;padding:6px 8px;color:#6b7194;font-weight:700;border-bottom:1px solid #2a2d45;font-size:10px;text-transform:uppercase;white-space:nowrap}
td{padding:5px 8px;border-bottom:1px solid #1f2235;white-space:nowrap;color:#d0d4e8}
tr:last-child td{border-bottom:none}
tr:hover td{background:#20243a}
.badge{display:inline-block;padding:2px 7px;border-radius:4px;font-size:10px;font-weight:700}
.bg{background:#1a2e10;color:#7aba35}.bl{background:#2e1010;color:#e57373}
.bw{background:#0e1e33;color:#5ba3e8}.bet{background:#261d04;color:#F9A825}
.legend{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px;font-size:11px;color:#8b90a8}
.ldot{width:10px;height:10px;border-radius:2px;display:inline-block;margin-right:3px;vertical-align:middle}
.tc{display:none}.tc.active{display:block}
.br{display:flex;align-items:center;gap:6px;margin-bottom:5px;font-size:11px}
.bl2{width:130px;text-align:right;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;flex-shrink:0;font-weight:500;color:#c8ccde}
.bt{flex:1;height:18px;background:#23263a;border-radius:4px;overflow:hidden}
.bf{height:100%;border-radius:4px;display:flex;align-items:center;padding:0 7px;font-size:9px;font-weight:700;color:#fff;white-space:nowrap}
.ba{width:110px;font-size:10px;text-align:right;font-weight:600;flex-shrink:0;color:#c8ccde}
.empty{font-size:12px;color:#4a4f6a;padding:8px 0}
.seg-tabs{display:flex;gap:6px;margin-bottom:10px}
.stab{padding:4px 14px;border:1.5px solid #2a2d45;border-radius:20px;font-size:11px;cursor:pointer;background:transparent;color:#8b90a8;font-family:inherit;font-weight:500}
.stab.active{border-color:#378ADD;background:#378ADD;color:white}
@media print{
  body{background:white;font-size:10px}
  .header{position:relative;background:#1a1a2e!important;-webkit-print-color-adjust:exact;print-color-adjust:exact;padding:8px 16px}
  .pbtn,.tabs,.seg-tabs,.no-print{display:none!important}
  .container{padding:6px;max-width:100%}
  .tc{display:block!important}
  .metrics{gap:6px;margin-bottom:4px}
  .metric{padding:8px 10px;box-shadow:none;border-top:none;border-right:none;border-bottom:none;page-break-inside:avoid}
  .mval{font-size:14px}
  .card{box-shadow:none;border:1px solid #eee;padding:9px 11px;margin-bottom:6px;page-break-inside:avoid}
  .grid2,.grid3,.grid4{gap:6px}
  canvas{max-height:160px!important}
  table{font-size:9px}
  th,td{padding:3px 5px}
  .sig-row{gap:6px}
  .sigcard{padding:8px 10px}
  .signum{font-size:20px}
  .print-date{display:block!important}
  .print-title{font-size:13px;font-weight:700;color:#1a1a2e;margin:8px 0 4px;border-bottom:2px solid #1a1a2e;padding-bottom:3px}
  @page{size:A4;margin:9mm 8mm}
}
.print-date{display:none}
</style>
</head>
<body>
<div class="header">
  <h1>&#128202; My Portfolio Dashboard</h1>
  <div class="hright">
    <span id="fetchStatus" class="note">Loading...</span>
    <span class="status">&#10003; 201 holdings</span>
    <button class="pbtn" onclick="loadData()" style="background:#2a7a4f">&#128260; Refresh</button><button class="pbtn" onclick="printDashboard()">&#128424; Print / PDF</button>
  </div>
</div>
<div class="container">
  <div class="print-date" id="printDate"></div>
  <div class="tabs no-print">
    <button class="tab active" onclick="showTab('ov')">&#128200; Overview</button>
    <button class="tab" onclick="showTab('gl')">&#127942; Gainers &amp; Losers</button>
    <button class="tab" onclick="showTab('sec')">&#127970; Sector</button>
    <button class="tab" onclick="showTab('cap')">&#128176; Market Cap</button>
    <button class="tab" onclick="showTab('plt')">&#127974; SBI vs Dhan</button>
    <button class="tab" onclick="showTab('wl')">&#128065; Watchlist</button>
    <button class="tab" onclick="showTab('charts')">&#128202; Charts</button>
  </div>

  <!-- OVERVIEW -->
  <div id="tab-ov" class="tc active">
    <div class="print-title">Portfolio Summary — 10 Jan 2026</div>
    <div class="section-label">&#128181; Total Portfolio</div>
    <div class="metrics" id="met-total"></div>
    <div class="divider"></div>
    <div class="section-label">&#127974; By Platform</div>
    <div class="metrics" id="met-sbi"></div>
    <div class="metrics" id="met-dhan"></div>
    <div class="divider"></div>
    <div class="section-label">&#128176; By Market Cap &nbsp;<span style="font-weight:400;font-size:10px;color:#4a4f6a">Large &ge;&#8377;20,000Cr &nbsp;|&nbsp; Mid &#8377;5,000–20,000Cr &nbsp;|&nbsp; Small &lt;&#8377;5,000Cr &nbsp;|&nbsp; ETF separate</span></div>
    <div class="metrics" id="met-large"></div>
    <div class="metrics" id="met-mid"></div>
    <div class="metrics" id="met-small"></div>
    <div class="metrics" id="met-etf"></div>
    <div class="divider"></div>
    <div class="section-label">&#127942; Top 10 Gainers &amp; Losers — Overall</div>
    <div class="seg-tabs no-print">
      <button class="stab active" onclick="switchOvGL('abs',event)">By &#8377; Amount</button>
      <button class="stab" onclick="switchOvGL('pct',event)">By % Return</button>
    </div>
    <div id="ov-gl-abs">
      <div class="grid2" style="margin-bottom:10px">
        <div class="card"><div class="ctitle">&#127823; Top 10 gainers — &#8377; amount</div><div id="ov-gain-abs"></div></div>
        <div class="card"><div class="ctitle">&#128308; Top 10 losers — &#8377; amount</div><div id="ov-loss-abs"></div></div>
      </div>
    </div>
    <div id="ov-gl-pct" style="display:none">
      <div class="grid2" style="margin-bottom:10px">
        <div class="card"><div class="ctitle">&#127823; Top 10 gainers — % return</div><div id="ov-gain-pct"></div></div>
        <div class="card"><div class="ctitle">&#128308; Top 10 losers — % return</div><div id="ov-loss-pct"></div></div>
      </div>
    </div>
    <div class="section-label">&#9201; Today's Top 10 — vs Previous Close</div>
    <div class="seg-tabs no-print">
      <button class="stab active" onclick="switchTodayGL('abs',event)">By &#8377; Change</button>
      <button class="stab" onclick="switchTodayGL('pct',event)">By % Change</button>
    </div>
    <div id="today-gl-abs">
      <div class="grid2" style="margin-bottom:10px">
        <div class="card"><div class="ctitle">&#127822; Today top 10 gainers — &#8377; change</div><div id="today-gain-abs"></div></div>
        <div class="card"><div class="ctitle">&#128308; Today top 10 losers — &#8377; change</div><div id="today-loss-abs"></div></div>
      </div>
    </div>
    <div id="today-gl-pct" style="display:none">
      <div class="grid2" style="margin-bottom:10px">
        <div class="card"><div class="ctitle">&#127822; Today top 10 gainers — % change</div><div id="today-gain-pct"></div></div>
        <div class="card"><div class="ctitle">&#128308; Today top 10 losers — % change</div><div id="today-loss-pct"></div></div>
      </div>
    </div>
    <div class="section-label">&#128184; Top 10 by Realized Profit (Booked)</div>
    <div class="card"><div id="real-profit-tbl"></div></div>
    <div class="divider"></div>
    <div class="section-label">&#127947; Signals &amp; Watchlist</div>
    <div class="sig-row" id="sig-cards"></div>
    <div class="section-label" style="margin-top:12px">&#128308; Sell Signal Stocks</div>
    <div class="card"><div id="ov-sell-tbl"></div></div>
    <div class="section-label">&#128994; Buy Signal Stocks</div>
    <div class="card"><div id="ov-buy-tbl"></div></div>
    <div class="section-label">&#128065; Watchlist — Planned Buys</div>
    <div class="card"><div id="ov-watch-tbl"></div></div>
  </div>

  <!-- GAINERS & LOSERS -->
  <div id="tab-gl" class="tc">
    <div class="print-title">Gainers &amp; Losers</div>
    <div class="seg-tabs no-print">
      <button class="stab active" onclick="switchGL('abs',event)">By &#8377; Amount</button>
      <button class="stab" onclick="switchGL('pct',event)">By % Return</button>
    </div>
    <div id="gl-abs">
      <div class="grid2">
        <div class="card"><div class="ctitle">&#127823; Top 10 gainers — &#8377; amount</div><div id="gb-abs"></div></div>
        <div class="card"><div class="ctitle">&#128308; Bottom 10 losers — &#8377; amount</div><div id="lb-abs"></div></div>
      </div>
    </div>
    <div id="gl-pct" style="display:none">
      <div class="grid2">
        <div class="card"><div class="ctitle">&#127823; Top 10 gainers — % return</div><div id="gb-pct"></div></div>
        <div class="card"><div class="ctitle">&#128308; Bottom 10 losers — % return</div><div id="lb-pct"></div></div>
      </div>
    </div>
    <div class="card"><div class="ctitle">All holdings — sorted by P&amp;L %</div>
      <div style="overflow-x:auto"><table><thead><tr><th>#</th><th>Company</th><th>Plt</th><th>Sector</th><th>Cap</th><th>Qty</th><th>Avg &#8377;</th><th>LTP &#8377;</th><th>Prev Close</th><th>Today &#8377;</th><th>Today %</th><th>Invested</th><th>Value</th><th>P&amp;L &#8377;</th><th>P&amp;L %</th></tr></thead><tbody id="atbl"></tbody></table></div>
    </div>
  </div>

  <!-- SECTOR -->
  <div id="tab-sec" class="tc">
    <div class="print-title">Sector Analysis</div>
    <div class="card"><div class="ctitle">Sector breakdown</div><div id="stbl"></div></div>
  </div>

  <!-- MARKET CAP -->
  <div id="tab-cap" class="tc">
    <div class="print-title">Market Cap Analysis</div>
    <div class="section-label">&#128176; Summary by Category</div>
    <div class="grid4" id="ccards"></div>
    <div class="section-label">&#129756; Gold &amp; Silver ETF — Axis Gold &amp; Axis Silver</div>
    <div class="card"><div id="etf-detail"></div></div>
    <div class="section-label">&#128200; Large Cap Holdings &nbsp;<span style="font-size:10px;font-weight:400;color:#4a4f6a">&ge;&#8377;20,000 Cr</span></div>
    <div class="card"><div id="captbl-large"></div></div>
    <div class="section-label">&#128177; Mid Cap Holdings &nbsp;<span style="font-size:10px;font-weight:400;color:#4a4f6a">&#8377;5,000–20,000 Cr</span></div>
    <div class="card"><div id="captbl-mid"></div></div>
    <div class="section-label">&#128178; Small Cap Holdings &nbsp;<span style="font-size:10px;font-weight:400;color:#4a4f6a">&lt;&#8377;5,000 Cr</span></div>
    <div class="card"><div id="captbl-small"></div></div>
  </div>

  <!-- PLATFORM -->
  <div id="tab-plt" class="tc">
    <div class="print-title">SBI vs Dhan</div>
    <div class="grid2" id="pcards" style="margin-bottom:10px"></div>
    <div class="grid2">
      <div class="card"><div class="ctitle">SBI Securities</div><table><thead><tr><th>Company</th><th>Sector</th><th>Cap</th><th>Invested</th><th>Value</th><th>P&amp;L &#8377;</th><th>%</th></tr></thead><tbody id="stbl2"></tbody></table></div>
      <div class="card"><div class="ctitle">Dhan</div><table><thead><tr><th>Company</th><th>Sector</th><th>Cap</th><th>Invested</th><th>Value</th><th>P&amp;L &#8377;</th><th>%</th></tr></thead><tbody id="dtbl"></tbody></table></div>
    </div>
  </div>

  <!-- WATCHLIST -->
  <div id="tab-wl" class="tc">
    <div class="print-title">Watchlist &amp; Signals</div>
    <div class="grid3" id="wlsum" style="margin-bottom:10px"></div>
    <div class="card"><div class="ctitle">&#128308; Sell signals</div><div id="wls"></div></div>
    <div class="card"><div class="ctitle">&#128994; Buy signals</div><div id="wlb"></div></div>
    <div class="card"><div class="ctitle">&#128065; Watch — planned buys</div><div id="wlw"></div></div>
    <div class="card"><div class="ctitle">&#10133; Accumulate</div><div id="wla"></div></div>
  </div>

  <!-- CHARTS -->
  <div id="tab-charts" class="tc">
    <div class="print-title">Charts &amp; Visuals</div>
    <div class="grid2">
      <div class="card"><div class="ctitle">Allocation by value</div><div id="leg1" class="legend"></div><div style="position:relative;height:280px"><canvas id="c1"></canvas></div></div>
      <div class="card"><div class="ctitle">P&amp;L by sector</div><div style="position:relative;height:300px"><canvas id="c2"></canvas></div></div>
    </div>
    <div class="grid2">
      <div class="card"><div class="ctitle">Invested vs value by sector</div><div style="position:relative;height:420px"><canvas id="c3"></canvas></div></div>
      <div style="display:flex;flex-direction:column;gap:10px">
        <div class="card"><div class="ctitle">Investment split by cap</div><div style="position:relative;height:190px"><canvas id="c4"></canvas></div></div>
        <div class="card"><div class="ctitle">P&amp;L by cap</div><div style="position:relative;height:190px"><canvas id="c5"></canvas></div></div>
      </div>
    </div>
    <div class="card"><div class="ctitle">SBI vs Dhan</div><div style="position:relative;height:220px"><canvas id="c6"></canvas></div></div>
  </div>
</div>

<script>

var SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vRZxQNoCSMwIfdE6h8fODDBrnFCWJVpWGv8Q9bHs3P6TnGLiSH82nyXf6E0EEEgV3JMdl1gHzbbb73j/pub?gid=0&single=true&output=csv";

function showStatus(msg, color){
  var el = document.getElementById('fetchStatus');
  if(el){ el.textContent = msg; el.style.color = color||'#8b90a8'; }
}

function parseCSV(text){
  var rows = [], cur = '', inQ = false, cols = [];
  for(var i=0;i<text.length;i++){
    var c=text[i];
    if(c==='"'){ inQ=!inQ; }
    else if(c===','&&!inQ){ cols.push(cur); cur=''; }
    else if((c==='\n'||c==='\r')&&!inQ){
      if(cur||cols.length){ cols.push(cur); rows.push(cols); cur=''; cols=[]; }
    } else { cur+=c; }
  }
  if(cur||cols.length){ cols.push(cur); rows.push(cols); }
  return rows;
}

function pn(v){ return parseFloat(String(v||"").replace(/,/g,"").replace(/"/g,""))||0; }

function buildData(rows){
  var data=[];
  for(var i=1;i<rows.length;i++){
    var c=rows[i];
    if(!c||c.length<13) continue;
    var company=(c[3]||"").trim();
    if(!company||company==='COMPANY') continue;
    var mc=pn(c[6]);
    var cap;
    if(company==='AXIS GOLD'||company==='AXIS SILVER') cap='ETF';
    else cap=mc>=20000?'Large Cap':mc>=5000?'Mid Cap':'Small Cap';
    var ltp=pn(c[11]), prev=pn(c[15]), qty=pn(c[7]);
    data.push({
      company:company, platform:(c[2]||"").trim(),
      sector:(c[5]||"").trim(), mktcap:mc, cap:cap,
      qty:qty, avg:pn(c[8]), inv:pn(c[9]),
      ltp:ltp, value:pn(c[12]), pl:pn(c[13]), pl_pct:pn(c[14]),
      prev_close:prev,
      today_change_rs:(prev>0&&qty>0)?(ltp-prev)*qty:0,
      today_change_pct:prev>0?((ltp-prev)/prev*100):0,
      extra_qty:pn(c[17]), real_profit:pn(c[18]),
      sell_target:(c[19]||"").trim(), sell_signal:(c[20]||"").trim(),
      buy_target:(c[21]||"").trim(), buy_signal:(c[22]||"").trim()
    });
  }
  return data;
}

function loadData(){
  showStatus('⟳ Fetching latest data...','#F9A825');
  var ts = '?t='+Date.now();
  var directUrl = SHEET_URL + ts;

  // Parallel proxies — first successful response wins
  var proxies = [
    'https://corsproxy.io/?' + encodeURIComponent(directUrl),
    'https://api.allorigins.win/raw?url=' + encodeURIComponent(directUrl),
    'https://api.codetabs.com/v1/proxy?quest=' + encodeURIComponent(directUrl)
  ];

  function fetchAndValidate(url){
    return fetch(url, {cache:'no-store'}).then(function(r){
      if(!r.ok) throw new Error('HTTP '+r.status);
      return r.text();
    }).then(function(text){
      if(!text || text.length < 100) throw new Error('Empty response');
      var rows = parseCSV(text);
      var data = buildData(rows);
      if(!data || data.length < 5) throw new Error('Too few rows: '+( data?data.length:0));
      return data;
    });
  }

  function onSuccess(data, sourceLabel){
    try{
      localStorage.setItem('portfolio_data', JSON.stringify(data));
      localStorage.setItem('portfolio_ts', new Date().toLocaleTimeString('en-IN'));
      localStorage.setItem('portfolio_ts_full', new Date().toISOString());
    }catch(e){}
    showStatus('✓ Live — '+new Date().toLocaleTimeString('en-IN')+(sourceLabel?' ('+sourceLabel+')':''),'#1D9E75');
    renderAll(data);
  }

  function showCacheOrError(reason){
    try{
      var cached = localStorage.getItem('portfolio_data');
      var ts = localStorage.getItem('portfolio_ts');
      if(cached){
        var data = JSON.parse(cached);
        showStatus('⚠ Using cached data from '+ts+' ('+reason+')','#F9A825');
        renderAll(data);
        return;
      }
    }catch(e){}
    var hint = (location.protocol==='file:')
      ? ' — host this file (GitHub Pages / Netlify Drop) instead of opening as file://'
      : ' — check internet & that the Sheet is still published';
    showStatus('⚠ Cannot fetch'+hint,'#E24B4A');
  }

  // 1) Try direct first (Google's published CSV does support CORS)
  fetchAndValidate(directUrl).then(function(data){
    onSuccess(data, null);
  }).catch(function(directErr){
    console.warn('Direct fetch failed:', directErr.message);

    // 2) Race all proxies in parallel — first to succeed wins
    var attempts = proxies.map(function(p){
      return fetchAndValidate(p).then(function(data){ return {data:data, url:p}; });
    });

    // Promise.any picks the first fulfilled; if not available, polyfill with a small reducer
    var any = (typeof Promise.any==='function')
      ? Promise.any(attempts)
      : new Promise(function(resolve,reject){
          var errs=[], done=0;
          attempts.forEach(function(pr){
            pr.then(resolve).catch(function(e){
              errs.push(e); done++;
              if(done===attempts.length) reject(new Error('All proxies failed'));
            });
          });
        });

    any.then(function(res){
      var label = res.url.indexOf('corsproxy.io')>-1 ? 'corsproxy'
                : res.url.indexOf('allorigins')>-1   ? 'allorigins'
                : res.url.indexOf('codetabs')>-1     ? 'codetabs' : 'proxy';
      onSuccess(res.data, 'via '+label);
    }).catch(function(proxyErr){
      console.warn('All proxies failed:', proxyErr);
      var reason = (location.protocol==='file:') ? 'file:// origin blocked' : 'network/CORS blocked';
      showCacheOrError(reason);
    });
  });
};
var COLORS=["#378ADD","#1D9E75","#D85A30","#BA7517","#D4537E","#639922","#7F77DD","#888780","#E24B4A","#0F6E56","#854F0B","#993556","#185FA5","#3B6D11","#A32D2D","#533AB7","#D85A30","#1D9E75","#BA7517","#7F77DD"];
var CH={};
function fi(v){return "\u20b9"+(Math.abs(v)/100000).toFixed(1)+"L";}
function fpl(v){return (v>=0?"+":"-")+"\u20b9"+Math.abs(v).toLocaleString("en-IN",{maximumFractionDigits:0});}
function fc(v){return "\u20b9"+Math.abs(v).toLocaleString("en-IN",{maximumFractionDigits:0});}
function fp(v){return (v>=0?"+":"")+parseFloat(v).toFixed(1)+"%";}
function pn(v){return parseFloat(String(v||"").replace(/,/g,""))||0;}
function dc(id){if(CH[id]){CH[id].destroy();delete CH[id];}}

function statsFor(rows){
  var inv=rows.reduce(function(s,r){return s+r.inv;},0);
  var val=rows.reduce(function(s,r){return s+r.value;},0);
  var pl=rows.reduce(function(s,r){return s+r.pl;},0);
  return{inv:inv,val:val,pl:pl,ret:inv>0?pl/inv*100:0};
}
function metricRow(id,items,cls){
  var el=document.getElementById(id);if(!el)return;el.innerHTML="";
  items.forEach(function(x){
    var sub=x[3]?"<span class='mbadge' style='background:rgba(0,0,0,.07);color:#666'>"+x[3]+"</span>":"";
    el.innerHTML+="<div class='metric "+(cls||"")+"'><div class='mrow'><div class='mlabel'>"+x[0]+"</div>"+sub+"</div><div class='mval "+(x[2]||"")+"'>"+x[1]+"</div></div>";
  });
}
function barRows(items,barValFn,barColorPos,barColorNeg,barLabelFn,rightLabelFn){
  if(!items.length)return "<p class='empty'>None</p>";
  var max=Math.max.apply(null,items.map(function(r){return Math.abs(barValFn(r));}));
  return items.map(function(r){
    var v=barValFn(r);var pos=v>=0;var w=Math.max(5,Math.round(Math.abs(v)/max*100));
    return "<div class='br'><div class='bl2'>"+r.company+"</div><div class='bt'><div class='bf' style='width:"+w+"%;background:"+(pos?barColorPos:barColorNeg)+"'>"+barLabelFn(r)+"</div></div><div class='ba "+(pos?"green":"red")+"'>"+rightLabelFn(r)+"</div></div>";
  }).join("");
}
function sigTbl(rows,type){
  if(!rows.length)return "<p class='empty'>None at this time</p>";
  return "<div style='overflow-x:auto'><table><thead><tr><th>Company</th><th>Plt</th><th>Sector</th><th>Qty</th><th>Avg &#8377;</th><th>LTP &#8377;</th><th>Invested</th><th>Value</th><th>P&amp;L &#8377;</th><th>P&amp;L %</th>"+(type==="sell"?"<th>Sell Target &#8377;</th>":type==="accum"?"<th>Add Qty</th>":"<th>Buy Target &#8377;</th>")+"</tr></thead><tbody>"+
  rows.map(function(r){
    var pos=r.pl_pct>=0;
    var tval=type==="sell"?fc(pn(r.sell_target)):type==="accum"?r.extra_qty+" shares":fc(pn(r.buy_target));
    var tcol=type==="sell"?"#E24B4A":"#1D9E75";
    return "<tr><td style='font-weight:700'>"+r.company+"</td><td><span class='badge bw'>"+(r.platform==="S"?"SBI":"Dhan")+"</span></td><td style='font-size:10px;color:#999'>"+r.sector+"</td><td>"+r.qty+"</td><td>"+r.avg.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td style='font-weight:600'>"+r.ltp.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td>"+fi(r.inv)+"</td><td>"+fi(r.value)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fpl(r.pl)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fp(r.pl_pct)+"</td><td style='font-weight:700;color:"+tcol+"'>"+tval+"</td></tr>";
  }).join("")+"</tbody></table></div>";
}
function capTable(rows){
  if(!rows.length)return "<p class='empty'>No holdings</p>";
  return "<div style='overflow-x:auto'><table><thead><tr><th>Company</th><th>Platform</th><th>Sector</th><th>Qty</th><th>Avg &#8377;</th><th>LTP &#8377;</th><th>Invested</th><th>Value</th><th>P&amp;L &#8377;</th><th>%</th></tr></thead><tbody>"+
  rows.map(function(r){var pos=r.pl>=0;
    return "<tr><td style='font-weight:600'>"+r.company+"</td><td><span class='badge bw'>"+(r.platform==="S"?"SBI":"Dhan")+"</span></td><td style='font-size:10px;color:#888'>"+r.sector+"</td><td>"+r.qty+"</td><td>"+r.avg.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td>"+r.ltp.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td>"+fi(r.inv)+"</td><td>"+fi(r.value)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fpl(r.pl)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fp(r.pl_pct)+"</td></tr>";
  }).join("")+"</tbody></table></div>";
}

var currentTab="ov";
function printDashboard(){
  document.querySelectorAll(".tc").forEach(function(el){el.style.display="block";});
  ["gl-pct","ov-gl-pct","today-gl-pct"].forEach(function(id){document.getElementById(id).style.display="block";});
  var d=document.getElementById("printDate");
  d.style.cssText="display:block;background:#1a1a2e;color:white;padding:6px 16px;font-size:11px;margin-bottom:10px;border-radius:6px;";
  d.innerHTML="Printed: "+new Date().toLocaleDateString("en-IN",{weekday:"long",year:"numeric",month:"long",day:"numeric"})+" at "+new Date().toLocaleTimeString("en-IN");
  setTimeout(function(){
    window.print();
    setTimeout(function(){
      d.style.display="none";
      ["gl-pct","ov-gl-pct","today-gl-pct"].forEach(function(id){document.getElementById(id).style.display="none";});
      showTab(currentTab);
    },1000);
  },300);
}
function showTab(t){
  currentTab=t;
  var names=["ov","gl","sec","cap","plt","wl","charts"];
  document.querySelectorAll(".tc").forEach(function(el){el.style.display="none";el.classList.remove("active");});
  document.querySelectorAll(".tab").forEach(function(el){el.classList.remove("active");});
  var el=document.getElementById("tab-"+t);el.style.display="block";el.classList.add("active");
  document.querySelectorAll(".tab")[names.indexOf(t)].classList.add("active");
}
function switchOvGL(mode,evt){
  document.getElementById("ov-gl-abs").style.display=mode==="abs"?"block":"none";
  document.getElementById("ov-gl-pct").style.display=mode==="pct"?"block":"none";
  evt.target.parentNode.querySelectorAll(".stab").forEach(function(el){el.classList.remove("active");});evt.target.classList.add("active");
}
function switchTodayGL(mode,evt){
  document.getElementById("today-gl-abs").style.display=mode==="abs"?"block":"none";
  document.getElementById("today-gl-pct").style.display=mode==="pct"?"block":"none";
  evt.target.parentNode.querySelectorAll(".stab").forEach(function(el){el.classList.remove("active");});evt.target.classList.add("active");
}
function switchGL(mode,evt){
  document.getElementById("gl-abs").style.display=mode==="abs"?"block":"none";
  document.getElementById("gl-pct").style.display=mode==="pct"?"block":"none";
  evt.target.parentNode.querySelectorAll(".stab").forEach(function(el){el.classList.remove("active");});evt.target.classList.add("active");
}

function renderAll(all){
  var active=all.filter(function(r){return r.qty>0&&r.inv>0&&r.value>0;});
  // Exclude ETFs from market cap active for some calculations but include in total
  var nonEtf=active.filter(function(r){return r.cap!=="ETF";});

  // ── METRICS ──
  var tot=statsFor(active);
  metricRow("met-total",[["Total Invested",fi(tot.inv),"",""+active.length+" holdings"],["Current Value",fi(tot.val),"",""],["P&L",fpl(tot.pl),tot.pl>=0?"green":"red",""],["Overall Return",fp(tot.ret),tot.ret>=0?"green":"red",""]],"total");
  var sbi=active.filter(function(r){return r.platform==="S";});
  var dhan=active.filter(function(r){return r.platform==="D";});
  var sS=statsFor(sbi),dS=statsFor(dhan);
  metricRow("met-sbi",[["SBI Securities",fi(sS.inv),"",""+sbi.length+" holdings"],["Current Value",fi(sS.val),"",""],["P&L",fpl(sS.pl),sS.pl>=0?"green":"red",""],["Return",fp(sS.ret),sS.ret>=0?"green":"red",""]],"sbi");
  metricRow("met-dhan",[["Dhan",fi(dS.inv),"",""+dhan.length+" holdings"],["Current Value",fi(dS.val),"",""],["P&L",fpl(dS.pl),dS.pl>=0?"green":"red",""],["Return",fp(dS.ret),dS.ret>=0?"green":"red",""]],"dhan");
  var lrg=active.filter(function(r){return r.cap==="Large Cap";});
  var mid=active.filter(function(r){return r.cap==="Mid Cap";});
  var sml=active.filter(function(r){return r.cap==="Small Cap";});
  var etf=active.filter(function(r){return r.cap==="ETF";});
  var lS=statsFor(lrg),mS=statsFor(mid),smS=statsFor(sml),eS=statsFor(etf);
  metricRow("met-large",[["Large Cap (≥20,000Cr)",fi(lS.inv),"",""+lrg.length+" stocks"],["Current Value",fi(lS.val),"",""],["P&L",fpl(lS.pl),lS.pl>=0?"green":"red",""],["Return",fp(lS.ret),lS.ret>=0?"green":"red",""]],"large");
  metricRow("met-mid",[["Mid Cap (5k–20kCr)",fi(mS.inv),"",""+mid.length+" stocks"],["Current Value",fi(mS.val),"",""],["P&L",fpl(mS.pl),mS.pl>=0?"green":"red",""],["Return",fp(mS.ret),mS.ret>=0?"green":"red",""]],"mid");
  metricRow("met-small",[["Small Cap (<5,000Cr)",fi(smS.inv),"",""+sml.length+" stocks"],["Current Value",fi(smS.val),"",""],["P&L",fpl(smS.pl),smS.pl>=0?"green":"red",""],["Return",fp(smS.ret),smS.ret>=0?"green":"red",""]],"small");
  metricRow("met-etf",[["Gold & Silver ETF",fi(eS.inv),"",""+etf.length+" ETFs"],["Current Value",fi(eS.val),"",""],["P&L",fpl(eS.pl),eS.pl>=0?"green":"red",""],["Return",fp(eS.ret),eS.ret>=0?"green":"red",""]],"etf");

  // ── GAINERS/LOSERS (exclude ETFs from these rankings) ──
  var byAmt=nonEtf.slice().sort(function(a,b){return b.pl-a.pl;});
  var byPct=nonEtf.slice().sort(function(a,b){return b.pl_pct-a.pl_pct;});
  document.getElementById("ov-gain-abs").innerHTML=barRows(byAmt.slice(0,10),function(r){return r.pl;},"#1D9E75","#E24B4A",function(r){return fpl(r.pl);},function(r){return fp(r.pl_pct);});
  document.getElementById("ov-loss-abs").innerHTML=barRows(byAmt.slice(-10).reverse(),function(r){return Math.abs(r.pl);},"#E24B4A","#E24B4A",function(r){return fpl(r.pl);},function(r){return fp(r.pl_pct);});
  document.getElementById("ov-gain-pct").innerHTML=barRows(byPct.slice(0,10),function(r){return r.pl_pct;},"#1D9E75","#E24B4A",function(r){return fp(r.pl_pct);},function(r){return fpl(r.pl);});
  document.getElementById("ov-loss-pct").innerHTML=barRows(byPct.slice(-10).reverse(),function(r){return Math.abs(r.pl_pct);},"#E24B4A","#E24B4A",function(r){return fp(r.pl_pct);},function(r){return fpl(r.pl);});
  document.getElementById("gb-abs").innerHTML=barRows(byAmt.slice(0,10),function(r){return r.pl;},"#1D9E75","#E24B4A",function(r){return fpl(r.pl);},function(r){return fp(r.pl_pct);});
  document.getElementById("lb-abs").innerHTML=barRows(byAmt.slice(-10).reverse(),function(r){return Math.abs(r.pl);},"#E24B4A","#E24B4A",function(r){return fpl(r.pl);},function(r){return fp(r.pl_pct);});
  document.getElementById("gb-pct").innerHTML=barRows(byPct.slice(0,10),function(r){return r.pl_pct;},"#1D9E75","#E24B4A",function(r){return fp(r.pl_pct);},function(r){return fpl(r.pl);});
  document.getElementById("lb-pct").innerHTML=barRows(byPct.slice(-10).reverse(),function(r){return Math.abs(r.pl_pct);},"#E24B4A","#E24B4A",function(r){return fp(r.pl_pct);},function(r){return fpl(r.pl);});

  // Today's gainers/losers
  var todayActive=nonEtf.filter(function(r){return r.prev_close>0;});
  var byTdAmt=todayActive.slice().sort(function(a,b){return b.today_change_rs-a.today_change_rs;});
  var byTdPct=todayActive.slice().sort(function(a,b){return b.today_change_pct-a.today_change_pct;});
  document.getElementById("today-gain-abs").innerHTML=barRows(byTdAmt.slice(0,10),function(r){return r.today_change_rs;},"#0F6E56","#E24B4A",function(r){return fpl(r.today_change_rs);},function(r){return fp(r.today_change_pct);});
  document.getElementById("today-loss-abs").innerHTML=barRows(byTdAmt.slice(-10).reverse(),function(r){return Math.abs(r.today_change_rs);},"#E24B4A","#E24B4A",function(r){return fpl(r.today_change_rs);},function(r){return fp(r.today_change_pct);});
  document.getElementById("today-gain-pct").innerHTML=barRows(byTdPct.slice(0,10),function(r){return r.today_change_pct;},"#0F6E56","#E24B4A",function(r){return fp(r.today_change_pct);},function(r){return fpl(r.today_change_rs);});
  document.getElementById("today-loss-pct").innerHTML=barRows(byTdPct.slice(-10).reverse(),function(r){return Math.abs(r.today_change_pct);},"#E24B4A","#E24B4A",function(r){return fp(r.today_change_pct);},function(r){return fpl(r.today_change_rs);});

  // Realized profit
  var byReal=all.filter(function(r){return r.real_profit>0;}).sort(function(a,b){return b.real_profit-a.real_profit;}).slice(0,10);
  document.getElementById("real-profit-tbl").innerHTML=
    "<table><thead><tr><th>#</th><th>Company</th><th>Platform</th><th>Sector</th><th>Cap</th><th>Current Qty</th><th>LTP &#8377;</th><th>Realized Profit &#8377;</th></tr></thead><tbody>"+
    byReal.map(function(r,i){
      var capBadge=r.cap==="ETF"?"bet":r.cap==="Large Cap"?"bg":r.cap==="Mid Cap"?"bw":"bl";
      return "<tr><td style='color:#4a4f6a;font-weight:600'>"+(i+1)+"</td><td style='font-weight:700'>"+r.company+"</td><td><span class='badge bw'>"+(r.platform==="S"?"SBI":"Dhan")+"</span></td><td style='font-size:10px;color:#999'>"+r.sector+"</td><td><span class='badge "+capBadge+"'>"+r.cap+"</span></td><td>"+r.qty+"</td><td>"+r.ltp.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td class='green' style='font-weight:700'>+&#8377;"+r.real_profit.toLocaleString("en-IN",{maximumFractionDigits:0})+"</td></tr>";
    }).join("")+"</tbody></table>";

  // Signals
  var sellSig=all.filter(function(r){return r.sell_signal.toUpperCase()==="SELL";});
  var buySig=all.filter(function(r){return r.buy_signal.toUpperCase()==="BUY";});
  var watch=all.filter(function(r){return(!r.qty||r.qty===0)&&r.buy_target&&pn(r.buy_target)>0;});
  var accum=all.filter(function(r){return r.qty>0&&r.extra_qty>0;});
  document.getElementById("sig-cards").innerHTML=[
    ["&#128308; Sell Signals",sellSig.length,"#FCEBEB","#A32D2D","Stocks at sell target"],
    ["&#128994; Buy Signals",buySig.length,"#152409","#3B6D11","Stocks at buy target"],
    ["&#128065; Watchlist",watch.length,"#0d1c2e","#185FA5","Planned buys (zero qty)"]
  ].map(function(x){return "<div class='sigcard' style='background:"+x[2]+";border:1px solid "+x[3]+"22'><div class='signum' style='color:"+x[3]+"'>"+x[1]+"</div><div><div class='siglabel' style='color:"+x[3]+"'>"+x[0]+"</div><div class='sigdesc' style='color:"+x[3]+"'>"+x[4]+"</div></div></div>";}).join("");
  document.getElementById("ov-sell-tbl").innerHTML=sigTbl(sellSig,"sell");
  document.getElementById("ov-buy-tbl").innerHTML=sigTbl(buySig,"buy");
  document.getElementById("ov-watch-tbl").innerHTML=sigTbl(watch,"watch");

  // All holdings table
  var atbl=document.getElementById("atbl");atbl.innerHTML="";
  byPct.forEach(function(r,i){var pos=r.pl>=0;var tpos=r.today_change_rs>=0;
    atbl.innerHTML+="<tr><td style='color:#ccc'>"+(i+1)+"</td><td style='font-weight:600'>"+r.company+"</td><td><span class='badge bw'>"+(r.platform==="S"?"SBI":"Dhan")+"</span></td><td style='color:#999;font-size:10px'>"+r.sector+"</td><td style='font-size:10px;color:#888'>"+r.cap+"</td><td>"+r.qty+"</td><td>"+r.avg.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td>"+r.ltp.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td style='color:#888'>"+r.prev_close.toLocaleString("en-IN",{maximumFractionDigits:2})+"</td><td class='"+(tpos?"green":"red")+"'>"+fpl(r.today_change_rs)+"</td><td class='"+(tpos?"green":"red")+"'>"+fp(r.today_change_pct)+"</td><td>"+fi(r.inv)+"</td><td>"+fi(r.value)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fpl(r.pl)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fp(r.pl_pct)+"</td></tr>";});

  // ── SECTOR ──
  var sMap={};
  active.forEach(function(r){var s=r.sector||"Other";if(!sMap[s])sMap[s]={inv:0,val:0,pl:0,n:0};sMap[s].inv+=r.inv;sMap[s].val+=r.value;sMap[s].pl+=r.pl;sMap[s].n++;});
  var sectors=Object.entries(sMap).sort(function(a,b){return b[1].val-a[1].val;});
  document.getElementById("stbl").innerHTML="<table><thead><tr><th>Sector</th><th>Stocks</th><th>Invested</th><th>Value</th><th>P&L &#8377;</th><th>Return %</th></tr></thead><tbody>"+
    sectors.map(function(x){var s=x[0],v=x[1];var ret=v.pl/v.inv*100;
      return "<tr><td style='font-weight:600'>"+s+"</td><td>"+v.n+"</td><td>"+fi(v.inv)+"</td><td>"+fi(v.val)+"</td><td class='"+(v.pl>=0?"green":"red")+"' style='font-weight:700'>"+fpl(v.pl)+"</td><td class='"+(v.pl>=0?"green":"red")+"' style='font-weight:700'>"+ret.toFixed(1)+"%</td></tr>";
    }).join("")+"</tbody></table>";

  // ── MARKET CAP PAGE ──
  var caps=["Large Cap","Mid Cap","Small Cap","ETF"];
  var cBg={"Large Cap":"#152409","Mid Cap":"#0d1c2e","Small Cap":"#220d17","ETF":"#1e1703"};
  var cFg={"Large Cap":"#3B6D11","Mid Cap":"#185FA5","Small Cap":"#993556","ETF":"#F57F17"};
  var cC=["#1D9E75","#378ADD","#D4537E","#F9A825"];
  var cSt=caps.map(function(cap){var r=active.filter(function(x){return x.cap===cap;});
    return{cap:cap,n:r.length,inv:r.reduce(function(s,x){return s+x.inv;},0),val:r.reduce(function(s,x){return s+x.value;},0),pl:r.reduce(function(s,x){return s+x.pl;},0),rows:r};});

  // Summary cards — 4 across including ETF
  document.getElementById("ccards").innerHTML=cSt.map(function(c){var ret=c.pl/c.inv*100;
    var sub=c.cap==="ETF"?"Axis Gold &amp; Axis Silver":c.n+" stocks";
    return "<div class='cc' style='background:"+cBg[c.cap]+";border:1px solid "+cFg[c.cap]+"33'><div style='font-size:12px;color:"+cFg[c.cap]+";font-weight:700;margin-bottom:7px'>"+c.cap+(c.cap==="ETF"?" &#129756;":"")+"</div><div style='font-size:11px;color:"+cFg[c.cap]+";margin-bottom:5px'>"+sub+"</div><div style='font-size:20px;font-weight:800;color:"+cFg[c.cap]+"'>"+fi(c.val)+"</div><div style='font-size:11px;color:"+cFg[c.cap]+"'>Invested: "+fi(c.inv)+"</div><div style='font-size:13px;font-weight:700;color:"+(c.pl>=0?"#1D9E75":"#E24B4A")+";margin-top:7px'>"+fpl(c.pl)+" ("+ret.toFixed(1)+"%)</div></div>";}).join("");

  // ETF detail table
  document.getElementById("etf-detail").innerHTML=capTable(etf.slice().sort(function(a,b){return b.value-a.value;}));

  // Cap tables separately
  document.getElementById("captbl-large").innerHTML=capTable(lrg.slice().sort(function(a,b){return b.value-a.value;}));
  document.getElementById("captbl-mid").innerHTML=capTable(mid.slice().sort(function(a,b){return b.value-a.value;}));
  document.getElementById("captbl-small").innerHTML=capTable(sml.slice().sort(function(a,b){return b.value-a.value;}));

  // ── PLATFORM ──
  document.getElementById("pcards").innerHTML="";
  [["S","SBI Securities","#0d1c2e","#185FA5"],["D","Dhan","#152409","#3B6D11"]].forEach(function(x){
    var r=active.filter(function(a){return a.platform===x[0];});var s=statsFor(r);
    document.getElementById("pcards").innerHTML+="<div class='cc' style='background:"+x[2]+";border:1px solid "+x[3]+"33'><div style='font-size:12px;font-weight:700;color:"+x[3]+";margin-bottom:7px'>"+x[1]+" — "+r.length+" holdings</div><div style='font-size:20px;font-weight:800;color:"+x[3]+"'>"+fi(s.val)+"</div><div style='font-size:11px;color:"+x[3]+"'>Invested: "+fi(s.inv)+"</div><div style='font-size:13px;font-weight:700;color:"+(s.pl>=0?"#1D9E75":"#E24B4A")+";margin-top:7px'>"+fpl(s.pl)+" ("+s.ret.toFixed(1)+"%)</div></div>";});
  ["S","D"].forEach(function(pid){var tb=document.getElementById(pid==="S"?"stbl2":"dtbl");tb.innerHTML="";
    active.filter(function(r){return r.platform===pid;}).sort(function(a,b){return b.value-a.value;}).forEach(function(r){var pos=r.pl>=0;
      tb.innerHTML+="<tr><td style='font-weight:600'>"+r.company+"</td><td style='font-size:10px;color:#999'>"+r.sector+"</td><td style='font-size:10px;color:#888'>"+r.cap+"</td><td>"+fi(r.inv)+"</td><td>"+fi(r.value)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fpl(r.pl)+"</td><td class='"+(pos?"green":"red")+"' style='font-weight:700'>"+fp(r.pl_pct)+"</td></tr>";});});

  // ── WATCHLIST ──
  document.getElementById("wlsum").innerHTML=[["&#128308; Sell Signals",sellSig.length,"#FCEBEB","#A32D2D"],["&#128994; Buy Signals",buySig.length,"#152409","#3B6D11"],["&#128065; Watchlist",watch.length,"#0d1c2e","#185FA5"]].map(function(x){
    return "<div class='cc' style='background:"+x[2]+";border:1px solid "+x[3]+"33'><div style='font-size:12px;color:"+x[3]+";font-weight:700;margin-bottom:4px'>"+x[0]+"</div><div style='font-size:32px;font-weight:800;color:"+x[3]+"'>"+x[1]+"</div><div style='font-size:11px;color:"+x[3]+"'>stocks</div></div>";}).join("");
  document.getElementById("wls").innerHTML=sigTbl(sellSig,"sell");
  document.getElementById("wlb").innerHTML=sigTbl(buySig,"buy");
  document.getElementById("wlw").innerHTML=sigTbl(watch,"watch");
  document.getElementById("wla").innerHTML=sigTbl(accum,"accum");

  // ── CHARTS ──
  document.getElementById("leg1").innerHTML=sectors.map(function(s,i){return "<span><span class='ldot' style='background:"+COLORS[i%COLORS.length]+"'></span>"+s[0]+"</span>";}).join("");
  dc("c1");CH["c1"]=new Chart(document.getElementById("c1"),{type:"doughnut",data:{labels:sectors.map(function(s){return s[0];}),datasets:[{data:sectors.map(function(s){return Math.round(s[1].val);}),backgroundColor:COLORS,borderWidth:2,borderColor:"#fff"}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false},tooltip:{callbacks:{label:function(ctx){return " \u20b9"+ctx.raw.toLocaleString("en-IN");}}}}}});
  dc("c2");CH["c2"]=new Chart(document.getElementById("c2"),{type:"bar",data:{labels:sectors.map(function(s){return s[0];}),datasets:[{data:sectors.map(function(s){return Math.round(s[1].pl);}),backgroundColor:sectors.map(function(s){return s[1].pl>=0?"#1D9E75":"#E24B4A";}),borderRadius:4}]},options:{indexAxis:"y",responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{callback:function(v){return "\u20b9"+(v/1000).toFixed(0)+"K";}}}}}});
  dc("c3");CH["c3"]=new Chart(document.getElementById("c3"),{type:"bar",data:{labels:sectors.map(function(s){return s[0];}),datasets:[{label:"Invested",data:sectors.map(function(s){return Math.round(s[1].inv);}),backgroundColor:"#B5D4F4",borderRadius:3},{label:"Value",data:sectors.map(function(s){return Math.round(s[1].val);}),backgroundColor:"#378ADD",borderRadius:3}]},options:{indexAxis:"y",responsive:true,maintainAspectRatio:false,plugins:{legend:{display:true,position:"top"}},scales:{x:{ticks:{callback:function(v){return "\u20b9"+(v/100000).toFixed(1)+"L";}}}}}});
  dc("c4");CH["c4"]=new Chart(document.getElementById("c4"),{type:"doughnut",data:{labels:cSt.map(function(c){return c.cap;}),datasets:[{data:cSt.map(function(c){return Math.round(c.inv);}),backgroundColor:cC,borderWidth:2,borderColor:"#fff"}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:"bottom"}}}});
  dc("c5");CH["c5"]=new Chart(document.getElementById("c5"),{type:"bar",data:{labels:cSt.map(function(c){return c.cap;}),datasets:[{data:cSt.map(function(c){return Math.round(c.pl);}),backgroundColor:cSt.map(function(c){return c.pl>=0?"#1D9E75":"#E24B4A";}),borderRadius:6}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{y:{ticks:{callback:function(v){return "\u20b9"+(v/1000).toFixed(0)+"K";}}}}}});
  dc("c6");CH["c6"]=new Chart(document.getElementById("c6"),{type:"bar",data:{labels:["Invested","Current Value"],datasets:[{label:"SBI",data:[Math.round(sbi.reduce(function(s,r){return s+r.inv;},0)),Math.round(sbi.reduce(function(s,r){return s+r.value;},0))],backgroundColor:"#378ADD",borderRadius:4},{label:"Dhan",data:[Math.round(dhan.reduce(function(s,r){return s+r.inv;},0)),Math.round(dhan.reduce(function(s,r){return s+r.value;},0))],backgroundColor:"#1D9E75",borderRadius:4}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:"top"}},scales:{y:{ticks:{callback:function(v){return "\u20b9"+(v/100000).toFixed(1)+"L";}}}}}});
}

document.querySelectorAll(".tc").forEach(function(el){el.style.display="none";});
document.getElementById("tab-ov").style.display="block";
loadData();
</script>
</body>
</html>
