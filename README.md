<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>APEX TRADER — Institutional Strategy Engine</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Barlow+Condensed:wght@300;400;600;700;900&family=Barlow:wght@300;400;500&display=swap');

:root{
  --bg:#050508;
  --bg2:#0a0a0f;
  --bg3:#0f0f18;
  --bg4:#141420;
  --panel:#0c0c14;
  --border:rgba(255,255,255,0.06);
  --border2:rgba(255,255,255,0.12);
  --gold:#f5c518;
  --gold2:#e6a800;
  --cyan:#00d4ff;
  --cyan2:#0099cc;
  --up:#00e676;
  --down:#ff3d57;
  --neutral:#f5c518;
  --text:#e8e8f0;
  --text2:#8888a8;
  --text3:#44445a;
  --purple:#7c3aed;
  --orange:#ff6b2b;
  --font-mono:'Share Tech Mono',monospace;
  --font-cond:'Barlow Condensed',sans-serif;
  --font-body:'Barlow',sans-serif;
  --glow-up:0 0 20px rgba(0,230,118,0.3);
  --glow-down:0 0 20px rgba(255,61,87,0.3);
  --glow-gold:0 0 20px rgba(245,197,24,0.3);
  --glow-cyan:0 0 20px rgba(0,212,255,0.3);
}

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg);color:var(--text);
  font-family:var(--font-body);font-size:14px;
  min-height:100vh;overflow-x:hidden;
}
body::before{
  content:'';position:fixed;inset:0;
  background:radial-gradient(ellipse 80% 50% at 50% -20%,rgba(0,212,255,0.04),transparent),
             radial-gradient(ellipse 50% 80% at 100% 50%,rgba(124,58,237,0.03),transparent);
  pointer-events:none;z-index:0;
}

/* SCROLLBAR */
::-webkit-scrollbar{width:4px;height:4px}
::-webkit-scrollbar-track{background:var(--bg)}
::-webkit-scrollbar-thumb{background:var(--border2);border-radius:2px}

/* LAYOUT */
.app{position:relative;z-index:1;padding:0 0 60px}

/* ─── TOP BAR ─── */
.topbar{
  background:rgba(10,10,15,0.95);
  border-bottom:1px solid var(--border);
  backdrop-filter:blur(20px);
  padding:0 24px;height:52px;
  display:flex;align-items:center;justify-content:space-between;
  position:sticky;top:0;z-index:100;
}
.topbar-logo{
  font-family:var(--font-cond);font-size:22px;font-weight:900;
  letter-spacing:3px;color:var(--cyan);
  text-shadow:var(--glow-cyan);
}
.topbar-logo span{color:var(--gold);text-shadow:var(--glow-gold)}
.topbar-center{display:flex;align-items:center;gap:20px;font-family:var(--font-mono);font-size:11px}
.live-dot{width:8px;height:8px;border-radius:50%;background:var(--up);animation:livepulse 1.5s infinite;box-shadow:var(--glow-up)}
@keyframes livepulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:0.4;transform:scale(1.5)}}
.topbar-right{display:flex;align-items:center;gap:12px;font-family:var(--font-mono);font-size:11px;color:var(--text2)}
#lastUpdateTime{color:var(--cyan)}
.refresh-btn{
  background:rgba(0,212,255,0.08);border:1px solid rgba(0,212,255,0.3);
  color:var(--cyan);padding:5px 12px;border-radius:4px;font-size:11px;
  font-family:var(--font-mono);cursor:pointer;transition:all 0.2s;letter-spacing:1px;
}
.refresh-btn:hover{background:rgba(0,212,255,0.15);box-shadow:var(--glow-cyan)}

/* ─── TICKER ─── */
.ticker-strip{
  background:var(--bg2);border-bottom:1px solid var(--border);
  height:36px;overflow:hidden;display:flex;align-items:center;
}
.ticker-track{display:flex;gap:0;animation:ticker 60s linear infinite;white-space:nowrap}
.ticker-track:hover{animation-play-state:paused}
@keyframes ticker{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}
.tick{
  display:inline-flex;align-items:center;gap:8px;
  padding:0 20px;font-family:var(--font-mono);font-size:12px;
  border-right:1px solid var(--border);height:36px;
}
.tick-sym{color:var(--text);font-weight:700;letter-spacing:0.5px}
.tick-p{color:var(--text2)}
.tick-c.up{color:var(--up)}
.tick-c.dn{color:var(--down)}

/* ─── MAIN ─── */
.main{padding:20px 20px 0}

/* ─── VERDICT BANNER ─── */
.verdict-banner{
  border-radius:8px;padding:20px 24px;margin-bottom:20px;
  border:1px solid;position:relative;overflow:hidden;
  display:flex;align-items:center;justify-content:space-between;gap:16px;
  transition:all 0.5s;flex-wrap:wrap;gap:12px;
}
.verdict-banner.bull{
  background:linear-gradient(135deg,rgba(0,230,118,0.08),rgba(0,230,118,0.03));
  border-color:rgba(0,230,118,0.3);box-shadow:var(--glow-up);
}
.verdict-banner.bear{
  background:linear-gradient(135deg,rgba(255,61,87,0.08),rgba(255,61,87,0.03));
  border-color:rgba(255,61,87,0.3);box-shadow:var(--glow-down);
}
.verdict-banner.neutral{
  background:linear-gradient(135deg,rgba(245,197,24,0.06),rgba(245,197,24,0.02));
  border-color:rgba(245,197,24,0.25);box-shadow:var(--glow-gold);
}
.verdict-banner::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:currentColor;opacity:0.5;
}
.verdict-banner.bull::before{background:var(--up)}
.verdict-banner.bear::before{background:var(--down)}
.verdict-banner.neutral::before{background:var(--gold)}
.verdict-left{display:flex;align-items:center;gap:16px}
.verdict-icon{font-size:36px;line-height:1}
.verdict-text .verdict-title{
  font-family:var(--font-cond);font-size:28px;font-weight:900;
  letter-spacing:2px;line-height:1;margin-bottom:4px;
}
.verdict-banner.bull .verdict-title{color:var(--up);text-shadow:var(--glow-up)}
.verdict-banner.bear .verdict-title{color:var(--down);text-shadow:var(--glow-down)}
.verdict-banner.neutral .verdict-title{color:var(--gold);text-shadow:var(--glow-gold)}
.verdict-text .verdict-sub{font-size:13px;color:var(--text2);font-family:var(--font-mono)}
.verdict-right{display:flex;gap:10px;flex-wrap:wrap}
.verdict-pill{
  padding:6px 14px;border-radius:4px;font-family:var(--font-mono);font-size:11px;
  letter-spacing:0.5px;border:1px solid;text-align:center;
}
.vpill-up{background:rgba(0,230,118,0.1);border-color:rgba(0,230,118,0.3);color:var(--up)}
.vpill-dn{background:rgba(255,61,87,0.1);border-color:rgba(255,61,87,0.3);color:var(--down)}
.vpill-neu{background:rgba(245,197,24,0.1);border-color:rgba(245,197,24,0.3);color:var(--gold)}
.vpill-cyan{background:rgba(0,212,255,0.1);border-color:rgba(0,212,255,0.3);color:var(--cyan)}

/* ─── COIN SELECTOR ─── */
.coin-nav{
  display:flex;gap:6px;flex-wrap:wrap;margin-bottom:20px;
  padding:14px 18px;
  background:var(--panel);border:1px solid var(--border);border-radius:8px;
  align-items:center;
}
.coin-nav-label{font-family:var(--font-mono);font-size:10px;color:var(--text3);letter-spacing:1px;margin-right:6px;text-transform:uppercase}
.cbtn{
  background:transparent;border:1px solid var(--border2);border-radius:4px;
  padding:6px 14px;font-size:12px;cursor:pointer;color:var(--text2);
  transition:all 0.15s;font-family:var(--font-mono);letter-spacing:0.5px;
}
.cbtn:hover{border-color:var(--cyan);color:var(--cyan)}
.cbtn.active{background:var(--cyan);border-color:var(--cyan);color:#000;font-weight:700}
.cbtn .cbtn-chg{font-size:10px;display:block;margin-top:1px}
.cbtn .cbtn-chg.up{color:var(--up)}
.cbtn .cbtn-chg.dn{color:var(--down)}
.cbtn.active .cbtn-chg{color:#000}

/* ─── GRID ─── */
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px}
.grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;margin-bottom:16px}
.grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:16px}
.grid-chart{display:grid;grid-template-columns:2fr 1fr;gap:16px;margin-bottom:16px}

/* ─── PANEL ─── */
.panel{
  background:var(--panel);border:1px solid var(--border);
  border-radius:8px;overflow:hidden;
}
.panel-head{
  padding:12px 16px;border-bottom:1px solid var(--border);
  display:flex;align-items:center;justify-content:space-between;
}
.panel-head-title{
  font-family:var(--font-cond);font-size:12px;font-weight:600;
  text-transform:uppercase;letter-spacing:2px;color:var(--text2);
}
.panel-body{padding:16px}
.panel-body-sm{padding:12px}

/* ─── STAT CARDS ─── */
.stat-card{
  background:var(--panel);border:1px solid var(--border);
  border-radius:8px;padding:14px 16px;position:relative;overflow:hidden;
}
.stat-card::after{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:var(--card-accent,var(--cyan));opacity:0.6;
}
.stat-label{font-family:var(--font-mono);font-size:10px;color:var(--text3);letter-spacing:1px;margin-bottom:8px}
.stat-val{font-family:var(--font-cond);font-size:28px;font-weight:700;line-height:1}
.stat-sub{font-family:var(--font-mono);font-size:11px;color:var(--text2);margin-top:5px}
.stat-badge{
  display:inline-block;padding:2px 8px;border-radius:3px;
  font-size:10px;font-family:var(--font-mono);margin-top:6px;
}

/* ─── STRATEGY ROWS ─── */
.strategy-row{
  display:flex;align-items:center;justify-content:space-between;
  padding:10px 0;border-bottom:1px solid var(--border);gap:8px;
  flex-wrap:wrap;
}
.strategy-row:last-child{border-bottom:none}
.strat-name{
  font-family:var(--font-cond);font-size:13px;font-weight:600;
  letter-spacing:0.5px;color:var(--text);flex:1;min-width:120px;
}
.strat-detail{font-family:var(--font-mono);font-size:10px;color:var(--text3);margin-top:2px}
.strat-val{font-family:var(--font-mono);font-size:12px;color:var(--text2);text-align:right;white-space:nowrap}
.sig{
  padding:4px 10px;border-radius:3px;font-family:var(--font-mono);
  font-size:11px;font-weight:700;letter-spacing:1px;white-space:nowrap;
  border:1px solid;min-width:60px;text-align:center;
}
.sig-buy{background:rgba(0,230,118,0.12);border-color:rgba(0,230,118,0.4);color:var(--up)}
.sig-sell{background:rgba(255,61,87,0.12);border-color:rgba(255,61,87,0.4);color:var(--down)}
.sig-hold{background:rgba(245,197,24,0.1);border-color:rgba(245,197,24,0.3);color:var(--gold)}
.sig-watch{background:rgba(0,212,255,0.1);border-color:rgba(0,212,255,0.3);color:var(--cyan)}

/* ─── STRENGTH BARS ─── */
.strength-bar-wrap{display:flex;align-items:center;gap:8px}
.strength-label{font-family:var(--font-mono);font-size:10px;color:var(--text3);width:70px}
.strength-track{flex:1;height:6px;background:var(--bg3);border-radius:3px;overflow:hidden}
.strength-fill{height:100%;border-radius:3px;transition:width 0.6s ease}
.strength-pct{font-family:var(--font-mono);font-size:10px;width:32px;text-align:right}

/* ─── PRICE LEVELS ─── */
.level-row{
  display:flex;align-items:center;gap:8px;padding:7px 0;
  border-bottom:1px solid var(--border);font-family:var(--font-mono);font-size:12px;
}
.level-row:last-child{border-bottom:none}
.level-tag{
  width:70px;font-size:10px;letter-spacing:0.5px;
  padding:2px 6px;border-radius:2px;text-align:center;flex-shrink:0;
}
.lt-res{background:rgba(255,61,87,0.12);color:var(--down)}
.lt-sup{background:rgba(0,230,118,0.12);color:var(--up)}
.lt-entry{background:rgba(0,212,255,0.12);color:var(--cyan)}
.lt-tp{background:rgba(245,197,24,0.12);color:var(--gold)}
.lt-sl{background:rgba(255,107,43,0.12);color:var(--orange)}
.level-price{flex:1;color:var(--text)}
.level-dist{color:var(--text3);font-size:10px}

/* ─── CANDLE CHART ─── */
.chart-wrap{position:relative;height:300px}
.chart-overlay{
  position:absolute;top:8px;left:8px;
  font-family:var(--font-mono);font-size:11px;
  background:rgba(5,5,8,0.7);padding:4px 8px;border-radius:3px;
  border:1px solid var(--border);
  pointer-events:none;line-height:1.8;
}

/* ─── SCORE GAUGE ─── */
.gauge-wrap{display:flex;flex-direction:column;align-items:center;padding:12px 0}
.gauge-svg{width:160px;height:90px}
.gauge-num{
  font-family:var(--font-cond);font-size:42px;font-weight:900;
  text-align:center;margin-top:-8px;line-height:1;
}
.gauge-label{font-family:var(--font-mono);font-size:11px;color:var(--text2);text-align:center;margin-top:4px;letter-spacing:1px}

/* ─── ORDER BOOK VISUAL ─── */
.ob-bar{display:flex;margin-bottom:2px;border-radius:2px;overflow:hidden;font-family:var(--font-mono);font-size:10px}
.ob-price{width:80px;padding:3px 6px;flex-shrink:0}
.ob-vol{height:20px;display:flex;align-items:center;padding:0 6px;transition:width 0.4s;font-size:10px}
.ob-bid .ob-price{color:var(--up);text-align:right}
.ob-ask .ob-price{color:var(--down)}
.ob-bid .ob-vol{background:rgba(0,230,118,0.15);color:var(--up)}
.ob-ask .ob-vol{background:rgba(255,61,87,0.15);color:var(--down)}

/* ─── MANIPULATION ALERTS ─── */
.alert-row{
  padding:10px 12px;border-radius:4px;margin-bottom:6px;
  border-left:3px solid;display:flex;align-items:flex-start;gap:10px;
}
.alert-row:last-child{margin-bottom:0}
.alert-danger{background:rgba(255,61,87,0.07);border-color:var(--down)}
.alert-warn{background:rgba(245,197,24,0.07);border-color:var(--gold)}
.alert-info{background:rgba(0,212,255,0.07);border-color:var(--cyan)}
.alert-good{background:rgba(0,230,118,0.07);border-color:var(--up)}
.alert-icon{font-size:16px;flex-shrink:0;margin-top:1px}
.alert-text{font-family:var(--font-mono);font-size:11px;line-height:1.6}
.alert-title{font-weight:700;font-size:12px;margin-bottom:2px}
.alert-danger .alert-title{color:var(--down)}
.alert-warn .alert-title{color:var(--gold)}
.alert-info .alert-title{color:var(--cyan)}
.alert-good .alert-title{color:var(--up)}

/* ─── TIMEFRAME TABS ─── */
.tf-tabs{display:flex;gap:4px;margin-bottom:12px}
.tf-btn{
  padding:4px 10px;border-radius:3px;font-family:var(--font-mono);
  font-size:11px;cursor:pointer;border:1px solid var(--border);
  color:var(--text3);background:transparent;transition:all 0.15s;
}
.tf-btn.active{background:var(--bg4);border-color:var(--cyan);color:var(--cyan)}

/* ─── TABLE ─── */
.data-table{width:100%;border-collapse:collapse;font-size:12px}
.data-table th{
  font-family:var(--font-mono);font-size:10px;color:var(--text3);
  padding:8px 10px;border-bottom:1px solid var(--border);
  text-align:left;text-transform:uppercase;letter-spacing:0.8px;font-weight:400;
}
.data-table td{
  padding:9px 10px;border-bottom:1px solid rgba(255,255,255,0.03);
  font-family:var(--font-mono);font-size:11px;
}
.data-table tr:last-child td{border-bottom:none}
.data-table tr:hover td{background:rgba(255,255,255,0.02)}
.td-sym{color:var(--text);font-weight:700;font-size:12px}
.td-sub{color:var(--text3);font-size:10px}

/* ─── TAGS ─── */
.tag{
  display:inline-flex;align-items:center;gap:4px;
  padding:2px 7px;border-radius:2px;font-size:10px;
  font-family:var(--font-mono);letter-spacing:0.3px;
}

/* ─── LOADING ─── */
.loading-overlay{
  position:fixed;inset:0;background:var(--bg);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  z-index:9999;gap:20px;transition:opacity 0.5s;
}
.loading-overlay.hidden{opacity:0;pointer-events:none}
.loading-logo{
  font-family:var(--font-cond);font-size:48px;font-weight:900;
  color:var(--cyan);text-shadow:var(--glow-cyan);letter-spacing:6px;
}
.loading-logo span{color:var(--gold)}
.loading-bar-wrap{width:300px;height:3px;background:var(--bg3);border-radius:2px;overflow:hidden}
.loading-bar{height:100%;background:linear-gradient(90deg,var(--cyan),var(--gold));border-radius:2px;animation:loadprog 2s ease-in-out forwards}
@keyframes loadprog{0%{width:0}100%{width:100%}}
.loading-msg{font-family:var(--font-mono);font-size:12px;color:var(--text2);letter-spacing:1px}

/* ─── ERROR STATE ─── */
.err-row{
  background:rgba(255,61,87,0.06);border:1px solid rgba(255,61,87,0.2);
  border-radius:6px;padding:12px;margin-bottom:8px;
  font-family:var(--font-mono);font-size:11px;color:var(--text2);
}

/* ─── RESPONSIVE ─── */
@media(max-width:900px){
  .grid-4{grid-template-columns:1fr 1fr}
  .grid-3{grid-template-columns:1fr 1fr}
  .grid-chart{grid-template-columns:1fr}
  .grid-2{grid-template-columns:1fr}
}
@media(max-width:580px){
  .grid-4{grid-template-columns:1fr 1fr}
  .grid-3{grid-template-columns:1fr}
  .topbar-center{display:none}
  .main{padding:12px 12px 0}
}

/* ─── MISC ─── */
.up{color:var(--up)}.dn{color:var(--down)}.neu{color:var(--gold)}.cy{color:var(--cyan)}
.mono{font-family:var(--font-mono)}
.cond{font-family:var(--font-cond)}
.divider{height:1px;background:var(--border);margin:12px 0}
.mt8{margin-top:8px}.mt12{margin-top:12px}.mb12{margin-bottom:12px}
.bold{font-weight:700}
.small{font-size:10px;color:var(--text3)}
.flex{display:flex}.flex-between{display:flex;justify-content:space-between;align-items:center}
.gap8{gap:8px}.gap12{gap:12px}
canvas{display:block}
</style>
</head>
<body>

<!-- LOADING -->
<div class="loading-overlay" id="loadingOverlay">
  <div class="loading-logo">APEX<span>TRADER</span></div>
  <div class="loading-bar-wrap"><div class="loading-bar"></div></div>
  <div class="loading-msg" id="loadMsg">CONNECTING TO BINANCE LIVE FEED...</div>
</div>

<!-- TOP BAR -->
<div class="topbar">
  <div class="topbar-logo">APEX<span>TRADER</span></div>
  <div class="topbar-center">
    <div class="live-dot"></div>
    <span style="color:var(--up);letter-spacing:1px">LIVE</span>
    <span style="color:var(--text3)">|</span>
    <span>BINANCE PUBLIC API</span>
    <span style="color:var(--text3)">|</span>
    <span id="connStatus" style="color:var(--text2)">CONNECTING...</span>
  </div>
  <div class="topbar-right">
    <span>UPDATED: <span id="lastUpdateTime">—</span></span>
    <button class="refresh-btn" onclick="manualRefresh()">↻ REFRESH</button>
  </div>
</div>

<!-- TICKER -->
<div class="ticker-strip">
  <div class="ticker-track" id="tickerTrack">
    <span class="tick"><span class="tick-sym">LOADING</span><span class="tick-p">...</span></span>
  </div>
</div>

<!-- MAIN -->
<div class="main" id="mainContent">

  <!-- VERDICT -->
  <div class="verdict-banner neutral" id="verdictBanner">
    <div class="verdict-left">
      <div class="verdict-icon" id="verdictIcon">⏳</div>
      <div class="verdict-text">
        <div class="verdict-title" id="verdictTitle">ANALYSING MARKET...</div>
        <div class="verdict-sub" id="verdictSub">Fetching live data from Binance</div>
      </div>
    </div>
    <div class="verdict-right" id="verdictPills"></div>
  </div>

  <!-- COIN NAV -->
  <div class="coin-nav" id="coinNav">
    <span class="coin-nav-label">SELECT PAIR:</span>
    <button class="cbtn active" data-sym="BTCUSDT" onclick="switchCoin(this)">BTC<span class="cbtn-chg" id="chg-BTCUSDT">...</span></button>
    <button class="cbtn" data-sym="ETHUSDT" onclick="switchCoin(this)">ETH<span class="cbtn-chg" id="chg-ETHUSDT">...</span></button>
    <button class="cbtn" data-sym="BNBUSDT" onclick="switchCoin(this)">BNB<span class="cbtn-chg" id="chg-BNBUSDT">...</span></button>
    <button class="cbtn" data-sym="SOLUSDT" onclick="switchCoin(this)">SOL<span class="cbtn-chg" id="chg-SOLUSDT">...</span></button>
    <button class="cbtn" data-sym="XRPUSDT" onclick="switchCoin(this)">XRP<span class="cbtn-chg" id="chg-XRPUSDT">...</span></button>
    <button class="cbtn" data-sym="ADAUSDT" onclick="switchCoin(this)">ADA<span class="cbtn-chg" id="chg-ADAUSDT">...</span></button>
    <button class="cbtn" data-sym="DOGEUSDT" onclick="switchCoin(this)">DOGE<span class="cbtn-chg" id="chg-DOGEUSDT">...</span></button>
    <button class="cbtn" data-sym="AVAXUSDT" onclick="switchCoin(this)">AVAX<span class="cbtn-chg" id="chg-AVAXUSDT">...</span></button>
  </div>

  <!-- TOP STATS -->
  <div class="grid-4" id="statsRow"></div>

  <!-- CHART + SCORE -->
  <div class="grid-chart">
    <div class="panel">
      <div class="panel-head">
        <span class="panel-head-title">PRICE ACTION — <span id="chartCoinLabel">BTCUSDT</span></span>
        <div class="tf-tabs">
          <button class="tf-btn active" onclick="setTF('5m',this)">5M</button>
          <button class="tf-btn" onclick="setTF('15m',this)">15M</button>
          <button class="tf-btn" onclick="setTF('1h',this)">1H</button>
          <button class="tf-btn" onclick="setTF('4h',this)">4H</button>
          <button class="tf-btn" onclick="setTF('1d',this)">1D</button>
        </div>
      </div>
      <div class="panel-body-sm">
        <div class="chart-wrap">
          <canvas id="priceChart"></canvas>
          <div class="chart-overlay" id="chartOverlay">Loading...</div>
        </div>
      </div>
    </div>

    <div>
      <!-- SCORE -->
      <div class="panel mb12" id="scorePanel"></div>
      <!-- ENTRY PLAN -->
      <div class="panel" id="entryPanel"></div>
    </div>
  </div>

  <!-- STRATEGIES -->
  <div class="grid-2">
    <!-- TECHNICAL STRATEGIES -->
    <div class="panel">
      <div class="panel-head">
        <span class="panel-head-title">TECHNICAL STRATEGIES</span>
        <span class="mono small" id="techCount">—</span>
      </div>
      <div class="panel-body" id="techStrategies"></div>
    </div>

    <!-- INSTITUTIONAL STRATEGIES -->
    <div class="panel">
      <div class="panel-head">
        <span class="panel-head-title">INSTITUTIONAL STRATEGIES</span>
        <span class="mono small" id="instCount">—</span>
      </div>
      <div class="panel-body" id="instStrategies"></div>
    </div>
  </div>

  <!-- PRICE LEVELS + ALERTS -->
  <div class="grid-2">
    <div class="panel">
      <div class="panel-head">
        <span class="panel-head-title">KEY PRICE LEVELS</span>
        <span class="mono small" style="color:var(--cyan)" id="currentPriceLabel">—</span>
      </div>
      <div class="panel-body" id="priceLevels"></div>
    </div>

    <div class="panel">
      <div class="panel-head">
        <span class="panel-head-title">MANIPULATION & RISK ALERTS</span>
        <span class="mono small" id="alertCount">—</span>
      </div>
      <div class="panel-body" id="alertsPanel"></div>
    </div>
  </div>

  <!-- MARKET SCAN TABLE -->
  <div class="panel" style="margin-bottom:16px">
    <div class="panel-head">
      <span class="panel-head-title">FULL MARKET SCAN — TOP 20 PAIRS</span>
      <span class="mono small" id="scanTime">—</span>
    </div>
    <div style="overflow-x:auto">
      <table class="data-table" id="scanTable">
        <thead>
          <tr>
            <th>PAIR</th><th>PRICE</th><th>24H %</th><th>VOLUME $M</th>
            <th>RSI(14)</th><th>TREND</th><th>MOMENTUM</th>
            <th>INST.FLOW</th><th>SETUP</th><th>VERDICT</th>
          </tr>
        </thead>
        <tbody id="scanBody">
          <tr><td colspan="10" style="text-align:center;color:var(--text3);padding:20px">Loading market scan...</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- STRENGTH + DOMINANCE -->
  <div class="grid-3" style="margin-bottom:16px">
    <div class="panel">
      <div class="panel-head"><span class="panel-head-title">BULL/BEAR STRENGTH</span></div>
      <div class="panel-body" id="strengthPanel"></div>
    </div>
    <div class="panel">
      <div class="panel-head"><span class="panel-head-title">VOLUME PROFILE</span></div>
      <div class="panel-body" id="volumePanel"></div>
    </div>
    <div class="panel">
      <div class="panel-head"><span class="panel-head-title">MARKET STRUCTURE</span></div>
      <div class="panel-body" id="structurePanel"></div>
    </div>
  </div>

</div><!-- /main -->

<script>
/* ═══════════════════════════════════════════════════════
   APEX TRADER — Pure Algorithmic Strategy Engine
   Uses Binance Public API only (no auth required)
   All signals are computed from price/volume data
═══════════════════════════════════════════════════════ */

const BASE = 'https://api.binance.com';
const SCAN_PAIRS = ['BTCUSDT','ETHUSDT','BNBUSDT','SOLUSDT','XRPUSDT','ADAUSDT','DOGEUSDT','AVAXUSDT','MATICUSDT','LINKUSDT','DOTUSDT','LTCUSDT','UNIUSDT','ATOMUSDT','TRXUSDT','NEARUSDT','APTUSDT','ARBUSDT','OPUSDT','INJUSDT'];

let state = {
  coin: 'BTCUSDT',
  tf: '5m',
  klines: [],
  tickers: {},
  orderBook: null,
  loading: true,
};
let priceChart = null;
let refreshTimer = null;

/* ─── FETCH UTILITIES ─── */
async function fetchJSON(url, retries=3) {
  for (let i=0; i<retries; i++) {
    try {
      const ctrl = new AbortController();
      const tid = setTimeout(()=>ctrl.abort(), 8000);
      const r = await fetch(url, {signal: ctrl.signal});
      clearTimeout(tid);
      if (!r.ok) throw new Error(`HTTP ${r.status}`);
      return await r.json();
    } catch(e) {
      if (i === retries-1) throw e;
      await sleep(800*(i+1));
    }
  }
}
const sleep = ms => new Promise(r=>setTimeout(r,ms));

/* ─── MATH HELPERS ─── */
function avg(arr){ return arr.reduce((a,b)=>a+b,0)/arr.length }
function std(arr){ const m=avg(arr); return Math.sqrt(avg(arr.map(x=>(x-m)**2))) }
function clamp(v,a,b){ return Math.max(a,Math.min(b,v)) }
function pct(a,b){ return ((b-a)/a)*100 }

/* ─── INDICATOR LIBRARY ─── */
function calcRSI(closes, period=14) {
  if (closes.length < period+1) return 50;
  let gains=0, losses=0;
  for (let i=1;i<=period;i++) {
    const d = closes[i]-closes[i-1];
    if(d>0) gains+=d; else losses-=d;
  }
  let avgG=gains/period, avgL=losses/period;
  for (let i=period+1;i<closes.length;i++) {
    const d=closes[i]-closes[i-1];
    avgG=((avgG*(period-1))+(d>0?d:0))/period;
    avgL=((avgL*(period-1))+(d<0?-d:0))/period;
  }
  if (avgL===0) return 100;
  const rs=avgG/avgL;
  return clamp(100-(100/(1+rs)), 0, 100);
}

function calcEMA(arr, period) {
  const k=2/(period+1);
  let ema=arr.slice(0,period).reduce((a,b)=>a+b,0)/period;
  for (let i=period;i<arr.length;i++) ema=arr[i]*k+ema*(1-k);
  return ema;
}

function calcMACD(closes) {
  if (closes.length < 26) return {macd:0,signal:0,hist:0};
  const macdLine=[], signalLine=[];
  for (let i=26;i<=closes.length;i++) {
    const sl=closes.slice(0,i);
    macdLine.push(calcEMA(sl,12)-calcEMA(sl,26));
  }
  const sig = macdLine.length>=9 ? calcEMA(macdLine,9) : macdLine[macdLine.length-1]||0;
  const hist = macdLine[macdLine.length-1]-sig;
  return {macd:macdLine[macdLine.length-1]||0, signal:sig, hist};
}

function calcBB(closes, period=20, mult=2) {
  if (closes.length < period) {
    const c=closes[closes.length-1]||0;
    return {upper:c*1.02, mid:c, lower:c*0.98};
  }
  const slice=closes.slice(-period);
  const mid=avg(slice), s=std(slice);
  return {upper:mid+mult*s, mid, lower:mid-mult*s, bandwidth:(mult*2*s)/mid*100};
}

function calcATR(highs, lows, closes, period=14) {
  if (highs.length < period) return closes[closes.length-1]*0.01;
  const trs=[];
  for (let i=1;i<highs.length;i++) {
    trs.push(Math.max(highs[i]-lows[i], Math.abs(highs[i]-closes[i-1]), Math.abs(lows[i]-closes[i-1])));
  }
  return avg(trs.slice(-period));
}

function calcStoch(highs, lows, closes, k=14, d=3) {
  if (closes.length < k) return {k:50,d:50};
  const sl=closes.slice(-k), hl=highs.slice(-k), ll=lows.slice(-k);
  const hh=Math.max(...hl), ll2=Math.min(...ll);
  const kval = hh===ll2 ? 50 : ((closes[closes.length-1]-ll2)/(hh-ll2))*100;
  return {k:clamp(kval,0,100), d:kval};
}

function calcADX(highs, lows, closes, period=14) {
  if (highs.length < period*2) return {adx:25, plusDI:25, minusDI:25};
  const trArr=[], plusDM=[], minusDM=[];
  for (let i=1;i<highs.length;i++) {
    const tr=Math.max(highs[i]-lows[i],Math.abs(highs[i]-closes[i-1]),Math.abs(lows[i]-closes[i-1]));
    const pDM=highs[i]-highs[i-1], mDM=lows[i-1]-lows[i];
    trArr.push(tr);
    plusDM.push(pDM>mDM&&pDM>0?pDM:0);
    minusDM.push(mDM>pDM&&mDM>0?mDM:0);
  }
  const atr=avg(trArr.slice(-period));
  const pdi=(avg(plusDM.slice(-period))/atr)*100;
  const mdi=(avg(minusDM.slice(-period))/atr)*100;
  const dx=Math.abs(pdi-mdi)/(pdi+mdi+0.001)*100;
  return {adx:clamp(dx,0,100), plusDI:clamp(pdi,0,100), minusDI:clamp(mdi,0,100)};
}

function calcVWAP(klines) {
  if (!klines.length) return 0;
  const day=klines.slice(-48);
  let cumTP=0, cumVol=0;
  day.forEach(k=>{
    const tp=(k.h+k.l+k.c)/3;
    cumTP+=tp*k.v; cumVol+=k.v;
  });
  return cumVol>0 ? cumTP/cumVol : klines[klines.length-1].c;
}

function calcPivots(highs, lows, closes) {
  const h=Math.max(...highs.slice(-10)||[0]);
  const l=Math.min(...lows.slice(-10)||[0]);
  const c=closes[closes.length-1]||0;
  const p=(h+l+c)/3;
  return {
    r3:p+(h-l), r2:p+(h-l)*0.618, r1:p*2-l,
    pivot:p,
    s1:p*2-h, s2:p-(h-l)*0.618, s3:p-(h-l)
  };
}

function calcFib(highs, lows) {
  const h=Math.max(...highs.slice(-50)||[0]);
  const l=Math.min(...lows.slice(-50)||[0]);
  const diff=h-l;
  return {h, l, f382:h-diff*0.382, f500:h-diff*0.5, f618:h-diff*0.618, f786:h-diff*0.786};
}

function detectCandlePattern(klines) {
  if (klines.length < 3) return 'NONE';
  const k=klines.slice(-3);
  const [a,b,c]=k;
  const bodyA=Math.abs(a.c-a.o), bodyB=Math.abs(b.c-b.o), bodyC=Math.abs(c.c-c.o);
  const rangeC=c.h-c.l;
  // Doji
  if (bodyC < rangeC*0.1) return 'DOJI';
  // Engulfing Bull
  if (c.o<b.c && c.c>b.o && c.c>c.o && bodyC>bodyB*1.5) return 'BULL_ENGULF';
  // Engulfing Bear
  if (c.o>b.c && c.c<b.o && c.c<c.o && bodyC>bodyB*1.5) return 'BEAR_ENGULF';
  // Hammer
  const lwick=Math.min(c.o,c.c)-c.l;
  const uwick=c.h-Math.max(c.o,c.c);
  if (lwick>bodyC*2 && uwick<bodyC*0.5 && bodyC>0) return 'HAMMER';
  // Shooting Star
  if (uwick>bodyC*2 && lwick<bodyC*0.5 && bodyC>0) return 'SHOOT_STAR';
  // Three Soldiers
  if (a.c>a.o && b.c>b.o && c.c>c.o && b.c>a.c && c.c>b.c) return 'THREE_SOLDIERS';
  // Three Crows
  if (a.c<a.o && b.c<b.o && c.c<c.o && b.c<a.c && c.c<b.c) return 'THREE_CROWS';
  return 'NONE';
}

function detectDivergence(closes, rsiArr) {
  if (closes.length < 20 || rsiArr.length < 20) return 'NONE';
  const n=10;
  const priceSlope=closes[closes.length-1]-closes[closes.length-n];
  const rsiSlope=rsiArr[rsiArr.length-1]-rsiArr[rsiArr.length-n];
  if (priceSlope>0 && rsiSlope<0) return 'BEARISH_DIV';
  if (priceSlope<0 && rsiSlope>0) return 'BULLISH_DIV';
  return 'NONE';
}

function calcIchimoku(klines) {
  if (klines.length<52) return null;
  const tenkan9=klines.slice(-9), kijun26=klines.slice(-26);
  const tn=(Math.max(...tenkan9.map(k=>k.h))+Math.min(...tenkan9.map(k=>k.l)))/2;
  const kj=(Math.max(...kijun26.map(k=>k.h))+Math.min(...kijun26.map(k=>k.l)))/2;
  const spanA=(tn+kj)/2;
  const past52=klines.slice(-52);
  const spanB=(Math.max(...past52.map(k=>k.h))+Math.min(...past52.map(k=>k.l)))/2;
  return {tenkan:tn, kijun:kj, spanA, spanB};
}

function calcMFI(klines, period=14) {
  if (klines.length<period) return 50;
  const slice=klines.slice(-period-1);
  let posFlow=0, negFlow=0;
  for (let i=1;i<slice.length;i++) {
    const tp=(slice[i].h+slice[i].l+slice[i].c)/3;
    const prevTp=(slice[i-1].h+slice[i-1].l+slice[i-1].c)/3;
    const rawMF=tp*slice[i].v;
    if (tp>prevTp) posFlow+=rawMF; else negFlow+=rawMF;
  }
  if (negFlow===0) return 100;
  return clamp(100-(100/(1+posFlow/negFlow)),0,100);
}

function detectSMC(closes, highs, lows, klines) {
  const n=closes.length;
  if (n<20) return {bos:false, choch:false, fvg:false, orderBlock:null, imbalance:false};

  // Break of Structure
  const recentHigh=Math.max(...highs.slice(-20));
  const recentLow=Math.min(...lows.slice(-20));
  const prevHigh=Math.max(...highs.slice(-40,-20));
  const prevLow=Math.min(...lows.slice(-40,-20));
  const bos=closes[n-1]>recentHigh || closes[n-1]<recentLow;
  const choch=(closes[n-1]>prevHigh && closes[n-10]<prevLow) || (closes[n-1]<prevLow && closes[n-10]>prevHigh);

  // Fair Value Gap (3-candle imbalance)
  let fvg=false;
  if (klines.length>=3) {
    const [k1,k2,k3]=klines.slice(-3);
    if (k3.l>k1.h) fvg='BULL_FVG';
    if (k3.h<k1.l) fvg='BEAR_FVG';
  }

  // Order Block (last strong candle before big move)
  let orderBlock=null;
  for (let i=n-5;i>=n-15&&i>=0;i--) {
    if (!klines[i]) continue;
    const body=Math.abs(klines[i].c-klines[i].o);
    const range=klines[i].h-klines[i].l;
    if (body>range*0.7 && body>avg(klines.slice(Math.max(0,i-5),i).map(k=>Math.abs(k.c-k.o)))*1.5) {
      orderBlock={price:(klines[i].h+klines[i].l)/2, type:klines[i].c>klines[i].o?'BULL_OB':'BEAR_OB'};
      break;
    }
  }

  // Imbalance / Gap
  const imbalance=fvg!==false;
  return {bos,choch,fvg,orderBlock,imbalance};
}

function detectLiquiditySweep(highs, lows, closes) {
  const n=closes.length;
  if (n<30) return {sweep:false, type:null};
  const prevHigh=Math.max(...highs.slice(-30,-1));
  const prevLow=Math.min(...lows.slice(-30,-1));
  const cur=closes[n-1];
  const prevH=highs[n-1];
  const prevL=lows[n-1];
  // Swept highs then rejected (liquidity grab above)
  if (prevH>prevHigh*1.002 && cur<prevHigh*0.999) return {sweep:true, type:'HIGH_SWEEP_REJECT'};
  // Swept lows then rejected
  if (prevL<prevLow*0.998 && cur>prevLow*1.001) return {sweep:true, type:'LOW_SWEEP_REJECT'};
  return {sweep:false, type:null};
}

function detectWyckoff(closes, volumes) {
  if (closes.length<50) return 'UNKNOWN';
  const recent=closes.slice(-20);
  const older=closes.slice(-50,-20);
  const recentVol=avg(volumes.slice(-10));
  const olderVol=avg(volumes.slice(-30,-10));
  const recentRange=Math.max(...recent)-Math.min(...recent);
  const olderRange=Math.max(...older)-Math.min(...older);
  const trend=avg(recent)-avg(older);
  if (trend>0 && recentVol>olderVol*1.3 && recentRange>olderRange) return 'MARKUP';
  if (trend<0 && recentVol>olderVol*1.3 && recentRange>olderRange) return 'MARKDOWN';
  if (Math.abs(trend)<avg(older)*0.02 && recentVol<olderVol*0.8) return 'ACCUMULATION';
  if (Math.abs(trend)<avg(older)*0.02 && recentVol>olderVol*1.2) return 'DISTRIBUTION';
  return 'CONSOLIDATION';
}

function detectManipulation(highs, lows, closes, volumes) {
  const alerts=[];
  if (closes.length<20) return alerts;
  const n=closes.length;
  const avgVol=avg(volumes.slice(-20));
  const lastVol=volumes[n-1]||0;
  const lastChg=Math.abs(pct(closes[n-2]||closes[n-1],closes[n-1]));
  // Stop Hunt
  if (lastVol>avgVol*3 && lastChg>3) alerts.push({type:'danger',title:'STOP HUNT DETECTED',msg:`Volume spike ${(lastVol/avgVol).toFixed(1)}x avg. Price moved ${lastChg.toFixed(1)}% — likely stop hunting liquidity.`});
  // Wash Trading (huge volume, tiny price move)
  if (lastVol>avgVol*5 && lastChg<0.5) alerts.push({type:'warn',title:'WASH TRADE ALERT',msg:`Massive volume (${(lastVol/avgVol).toFixed(1)}x) with <0.5% price move. Possible wash trading or distribution.`});
  // Fake Breakout
  const high20=Math.max(...highs.slice(-20));
  if (highs[n-1]>high20 && closes[n-1]<high20) alerts.push({type:'warn',title:'FAKE BREAKOUT',msg:`Wick above 20-period high then closed below. Bull trap — wait for confirmed re-break.`});
  // Low sweep fake
  const low20=Math.min(...lows.slice(-20));
  if (lows[n-1]<low20 && closes[n-1]>low20) alerts.push({type:'info',title:'LIQUIDITY SWEEP (POTENTIAL BUY)',msg:`Wick below 20-period low, closed above. Stop hunters grabbed liquidity — watch for reversal.`});
  return alerts;
}

/* ─── MAIN ANALYSIS ENGINE ─── */
function analyseKlines(klines, ticker) {
  if (!klines||klines.length<30) return null;
  const closes=klines.map(k=>k.c);
  const highs=klines.map(k=>k.h);
  const lows=klines.map(k=>k.l);
  const volumes=klines.map(k=>k.v);
  const price=closes[closes.length-1];

  // Core indicators
  const rsi=calcRSI(closes);
  const rsi5=calcRSI(closes,5);
  const macd=calcMACD(closes);
  const bb=calcBB(closes);
  const atr=calcATR(highs,lows,closes);
  const stoch=calcStoch(highs,lows,closes);
  const adx=calcADX(highs,lows,closes);
  const vwap=calcVWAP(klines);
  const pivots=calcPivots(highs,lows,closes);
  const fib=calcFib(highs,lows);
  const ichimoku=calcIchimoku(klines);
  const mfi=calcMFI(klines);
  const ema8=calcEMA(closes,8);
  const ema21=calcEMA(closes,21);
  const ema50=calcEMA(closes,50);
  const ema200=calcEMA(closes,200);

  // Advanced patterns
  const candle=detectCandlePattern(klines);
  const wyckoff=detectWyckoff(closes,volumes);

  // Build RSI array for divergence
  const rsiArr=[]; for(let i=14;i<closes.length;i++) rsiArr.push(calcRSI(closes.slice(0,i+1)));
  const divergence=detectDivergence(closes,rsiArr);

  // SMC
  const smc=detectSMC(closes,highs,lows,klines);
  const liqSweep=detectLiquiditySweep(highs,lows,closes);
  const manipulation=detectManipulation(highs,lows,closes,volumes);

  // Volume analysis
  const avgVol=avg(volumes.slice(-20));
  const curVol=volumes[volumes.length-1]||0;
  const volRatio=curVol/(avgVol||1);
  const volTrend=avg(volumes.slice(-5))>avg(volumes.slice(-20))?'INCREASING':'DECREASING';

  // Price position
  const priceVsVWAP=price>vwap?'ABOVE':'BELOW';
  const priceVsEMA200=price>ema200?'ABOVE':'BELOW';
  const emaCrossShort=ema8>ema21;
  const emaCrossLong=ema21>ema50;
  const goldenCross=ema50>ema200;

  // Score each strategy (0-100 bullish)
  const scores={};

  // 1. RSI
  scores.rsi=rsi<30?85:rsi<40?65:rsi<50?50:rsi<60?45:rsi<70?30:15;
  // 2. MACD
  scores.macd=macd.hist>0&&macd.macd>macd.signal?75:macd.hist>0?55:macd.hist<0&&macd.macd<macd.signal?25:45;
  // 3. Bollinger Bands
  scores.bb=price<bb.lower?80:price<bb.mid?55:price>bb.upper?20:price>bb.mid?45:50;
  // 4. EMA trend
  scores.ema=emaCrossShort&&emaCrossLong&&goldenCross?85:emaCrossShort&&emaCrossLong?70:emaCrossShort?55:!emaCrossShort&&!emaCrossLong?25:40;
  // 5. Stochastic
  scores.stoch=stoch.k<20?80:stoch.k<35?62:stoch.k>80?18:stoch.k>65?32:50;
  // 6. ADX trend strength
  scores.adx=adx.adx>40&&adx.plusDI>adx.minusDI?80:adx.adx>25&&adx.plusDI>adx.minusDI?65:adx.adx>40&&adx.plusDI<adx.minusDI?20:adx.adx>25&&adx.plusDI<adx.minusDI?35:50;
  // 7. VWAP
  scores.vwap=priceVsVWAP==='ABOVE'?65:35;
  // 8. Candle pattern
  scores.candle=candle==='BULL_ENGULF'||candle==='THREE_SOLDIERS'||candle==='HAMMER'?82:candle==='BEAR_ENGULF'||candle==='THREE_CROWS'||candle==='SHOOT_STAR'?18:candle==='DOJI'?50:50;
  // 9. Ichimoku
  if (ichimoku) {
    const aboveCloud=price>Math.max(ichimoku.spanA,ichimoku.spanB);
    const belowCloud=price<Math.min(ichimoku.spanA,ichimoku.spanB);
    scores.ichimoku=aboveCloud&&ichimoku.tenkan>ichimoku.kijun?80:belowCloud&&ichimoku.tenkan<ichimoku.kijun?20:50;
  } else scores.ichimoku=50;
  // 10. Wyckoff
  scores.wyckoff=wyckoff==='MARKUP'?78:wyckoff==='ACCUMULATION'?70:wyckoff==='DISTRIBUTION'?25:wyckoff==='MARKDOWN'?18:50;
  // 11. Volume
  scores.volume=volTrend==='INCREASING'&&priceVsVWAP==='ABOVE'?70:volTrend==='INCREASING'&&priceVsVWAP==='BELOW'?30:50;
  // 12. MFI
  scores.mfi=mfi<20?80:mfi<40?60:mfi>80?20:mfi>60?35:50;
  // 13. SMC - Order Blocks
  scores.smc_ob=smc.orderBlock?.type==='BULL_OB'&&price<smc.orderBlock.price*1.01?75:smc.orderBlock?.type==='BEAR_OB'&&price>smc.orderBlock.price*0.99?25:50;
  // 14. SMC - BOS/CHoCH
  scores.smc_bos=smc.bos&&closes[closes.length-1]>closes[closes.length-2]?70:smc.bos?30:50;
  // 15. Liquidity sweep
  scores.liq=liqSweep.type==='LOW_SWEEP_REJECT'?78:liqSweep.type==='HIGH_SWEEP_REJECT'?22:50;
  // 16. Divergence
  scores.div=divergence==='BULLISH_DIV'?78:divergence==='BEARISH_DIV'?22:50;
  // 17. Fibonacci
  const fibDist=Math.abs(price-fib.f618)/atr;
  scores.fib=fibDist<1&&price>fib.f618?65:fibDist<1&&price<fib.f618?45:50;
  // 18. Price vs EMA200
  scores.trend200=priceVsEMA200==='ABOVE'?65:35;
  // 19. Pivot points
  scores.pivot=price>pivots.r1?25:price>pivots.pivot?60:price>pivots.s1?45:price>pivots.s2?55:70;
  // 20. RSI short
  scores.rsi5=rsi5<25?85:rsi5<40?65:rsi5>75?15:rsi5>60?35:50;

  const allScores=Object.values(scores);
  const overallScore=clamp(Math.round(avg(allScores)),0,100);
  const bullCount=allScores.filter(s=>s>=60).length;
  const bearCount=allScores.filter(s=>s<=40).length;

  // FINAL VERDICT
  let verdict, verdictClass, verdictIcon, verdictSub;
  if (overallScore>=70){verdict='STRONG BUY';verdictClass='bull';verdictIcon='🚀';verdictSub=`${bullCount}/${allScores.length} strategies bullish — High conviction long setup`}
  else if(overallScore>=58){verdict='BUY';verdictClass='bull';verdictIcon='📈';verdictSub=`${bullCount}/${allScores.length} strategies bullish — Moderate long bias`}
  else if(overallScore>=52){verdict='WEAK BUY';verdictClass='bull';verdictIcon='↗';verdictSub=`Slight bullish edge — Wait for confirmation`}
  else if(overallScore>=48){verdict='NEUTRAL';verdictClass='neutral';verdictIcon='⚖';verdictSub=`Market indecisive — No clear edge. Stand aside or scalp both sides`}
  else if(overallScore>=42){verdict='WEAK SELL';verdictClass='bear';verdictIcon='↘';verdictSub=`Slight bearish edge — Wait for confirmation`}
  else if(overallScore>=30){verdict='SELL';verdictClass='bear';verdictIcon='📉';verdictSub=`${bearCount}/${allScores.length} strategies bearish — Moderate short bias`}
  else{verdict='STRONG SELL';verdictClass='bear';verdictIcon='🔻';verdictSub=`${bearCount}/${allScores.length} strategies bearish — High conviction short`}

  // Entry plan
  const risk=atr*1.5;
  const entry=price;
  let tp1,tp2,sl;
  if(verdictClass==='bull'){
    tp1=entry+atr*2; tp2=entry+atr*4; sl=entry-risk;
  } else if(verdictClass==='bear'){
    tp1=entry-atr*2; tp2=entry-atr*4; sl=entry+risk;
  } else {
    tp1=entry+atr*1.5; tp2=entry+atr*3; sl=entry-atr;
  }

  return {
    price, rsi, rsi5, macd, bb, atr, stoch, adx, vwap, pivots, fib,
    ichimoku, mfi, ema8, ema21, ema50, ema200, candle, wyckoff, divergence,
    smc, liqSweep, manipulation, scores, overallScore, verdict, verdictClass,
    verdictIcon, verdictSub, bullCount, bearCount, allScores,
    volRatio, volTrend, emaCrossShort, emaCrossLong, goldenCross,
    priceVsVWAP, priceVsEMA200,
    entry, tp1, tp2, sl, risk, closes, highs, lows, volumes
  };
}

/* ─── FORMAT ─── */
function fp(n){
  const v=parseFloat(n);
  if(v>=1000) return v.toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
  if(v>=1) return v.toFixed(4);
  return v.toFixed(6);
}
function fc(v){ return v>=0?`<span class="up">+${v.toFixed(2)}%</span>`:`<span class="dn">${v.toFixed(2)}%</span>` }
function nowStr(){ return new Date().toLocaleTimeString([],{hour:'2-digit',minute:'2-digit',second:'2-digit'}) }
function sigClass(s){ return s==='BUY'||s==='STRONG BUY'?'sig-buy':s==='SELL'||s==='STRONG SELL'?'sig-sell':s==='WATCH'?'sig-watch':'sig-hold' }

/* ─── RENDER VERDICT ─── */
function renderVerdict(a){
  const b=document.getElementById('verdictBanner');
  b.className=`verdict-banner ${a.verdictClass}`;
  document.getElementById('verdictIcon').textContent=a.verdictIcon;
  document.getElementById('verdictTitle').textContent=a.verdict;
  document.getElementById('verdictSub').textContent=`${state.coin} · Score: ${a.overallScore}/100 · ${a.verdictSub}`;
  const pills=[
    {label:`RSI ${a.rsi.toFixed(0)}`,cls:a.rsi<30||a.rsi<40?'vpill-up':a.rsi>70||a.rsi>60?'vpill-dn':'vpill-neu'},
    {label:`MACD ${a.macd.hist>0?'▲':'▼'}`,cls:a.macd.hist>0?'vpill-up':'vpill-dn'},
    {label:`ADX ${a.adx.adx.toFixed(0)}`,cls:'vpill-cyan'},
    {label:a.wyckoff,cls:a.wyckoff==='MARKUP'||a.wyckoff==='ACCUMULATION'?'vpill-up':a.wyckoff==='MARKDOWN'||a.wyckoff==='DISTRIBUTION'?'vpill-dn':'vpill-neu'},
    {label:a.candle!=='NONE'?a.candle.replace('_',' '):'NO PATTERN',cls:'vpill-cyan'},
    {label:a.priceVsVWAP+' VWAP',cls:a.priceVsVWAP==='ABOVE'?'vpill-up':'vpill-dn'},
  ];
  document.getElementById('verdictPills').innerHTML=pills.map(p=>`<div class="verdict-pill ${p.cls}">${p.label}</div>`).join('');
}

/* ─── RENDER STATS ─── */
function renderStats(a, ticker){
  const chg=parseFloat(ticker?.priceChangePercent||0);
  const vol=parseFloat(ticker?.quoteVolume||0);
  const html=`
  <div class="stat-card" style="--card-accent:${a.verdictClass==='bull'?'var(--up)':a.verdictClass==='bear'?'var(--down)':'var(--gold)'}">
    <div class="stat-label">CURRENT PRICE</div>
    <div class="stat-val" style="color:${a.verdictClass==='bull'?'var(--up)':a.verdictClass==='bear'?'var(--down)':'var(--text)'}">${fp(a.price)}</div>
    <div class="stat-sub">${fc(chg)} 24h change</div>
  </div>
  <div class="stat-card" style="--card-accent:var(--cyan)">
    <div class="stat-label">STRATEGY SCORE</div>
    <div class="stat-val cy">${a.overallScore}<span style="font-size:16px;color:var(--text2)">/100</span></div>
    <div class="stat-sub">${a.bullCount} bull · ${a.bearCount} bear of ${a.allScores.length} signals</div>
  </div>
  <div class="stat-card" style="--card-accent:var(--purple)">
    <div class="stat-label">VOLATILITY (ATR)</div>
    <div class="stat-val" style="color:#a78bfa">${fp(a.atr)}</div>
    <div class="stat-sub">${((a.atr/a.price)*100).toFixed(2)}% of price · ${a.adx.adx>40?'HIGH':'a.adx.adx>25'?'MED':'LOW'} ADX</div>
  </div>
  <div class="stat-card" style="--card-accent:var(--orange)">
    <div class="stat-label">24H VOLUME</div>
    <div class="stat-val" style="color:var(--orange)">$${(vol/1e6).toFixed(0)}M</div>
    <div class="stat-sub">${a.volTrend} · ${a.volRatio.toFixed(1)}x avg · MFI ${a.mfi.toFixed(0)}</div>
  </div>`;
  document.getElementById('statsRow').innerHTML=html;
}

/* ─── RENDER SCORE PANEL ─── */
function renderScore(a){
  const color=a.overallScore>=60?'var(--up)':a.overallScore<=40?'var(--down)':'var(--gold)';
  const arc=a.overallScore/100;
  const circumference=2*Math.PI*50;
  const dash=arc*circumference*0.75;
  document.getElementById('scorePanel').innerHTML=`
  <div class="panel-head"><span class="panel-head-title">COMPOSITE SCORE</span></div>
  <div class="panel-body">
    <div class="gauge-wrap">
      <svg class="gauge-svg" viewBox="0 0 120 80">
        <circle cx="60" cy="70" r="50" fill="none" stroke="var(--bg3)" stroke-width="10" stroke-dasharray="${circumference*0.75} ${circumference*0.25}" stroke-dashoffset="${circumference*0.125}" stroke-linecap="round" transform="rotate(135 60 70)"/>
        <circle cx="60" cy="70" r="50" fill="none" stroke="${color}" stroke-width="10" stroke-dasharray="${dash} ${circumference}" stroke-dashoffset="${circumference*0.125}" stroke-linecap="round" transform="rotate(135 60 70)" style="filter:drop-shadow(0 0 6px ${color})"/>
      </svg>
      <div class="gauge-num" style="color:${color}">${a.overallScore}</div>
      <div class="gauge-label">${a.verdict}</div>
    </div>
    <div style="margin-top:8px">
      ${['rsi','macd','ema','bb','ichimoku','wyckoff','smc_ob','liq'].map(k=>`
      <div class="strength-bar-wrap" style="margin-bottom:6px">
        <div class="strength-label">${k.toUpperCase().replace('_',' ')}</div>
        <div class="strength-track"><div class="strength-fill" style="width:${a.scores[k]}%;background:${a.scores[k]>=60?'var(--up)':a.scores[k]<=40?'var(--down)':'var(--gold)'}"></div></div>
        <div class="strength-pct" style="color:${a.scores[k]>=60?'var(--up)':a.scores[k]<=40?'var(--down)':'var(--gold)'}">${a.scores[k]}</div>
      </div>`).join('')}
    </div>
  </div>`;
}

/* ─── RENDER ENTRY PANEL ─── */
function renderEntry(a){
  const isLong=a.verdictClass==='bull';
  const rr=Math.abs(a.tp1-a.entry)/Math.abs(a.entry-a.sl);
  document.getElementById('entryPanel').innerHTML=`
  <div class="panel-head"><span class="panel-head-title">TRADE SETUP</span><span class="mono small cy">${isLong?'LONG':'SHORT'} · R:R ${rr.toFixed(1)}x</span></div>
  <div class="panel-body" style="font-size:12px">
    <div class="level-row"><span class="level-tag lt-entry">ENTRY</span><span class="level-price mono">${fp(a.entry)}</span><span class="level-dist">Current</span></div>
    <div class="level-row"><span class="level-tag lt-tp">TP1</span><span class="level-price mono up">${fp(a.tp1)}</span><span class="level-dist up">${isLong?'+':'-'}${Math.abs(pct(a.entry,a.tp1)).toFixed(1)}%</span></div>
    <div class="level-row"><span class="level-tag lt-tp">TP2</span><span class="level-price mono up">${fp(a.tp2)}</span><span class="level-dist up">${isLong?'+':'-'}${Math.abs(pct(a.entry,a.tp2)).toFixed(1)}%</span></div>
    <div class="level-row"><span class="level-tag lt-sl">STOP</span><span class="level-price mono dn">${fp(a.sl)}</span><span class="level-dist dn">${isLong?'-':'+'}${Math.abs(pct(a.entry,a.sl)).toFixed(1)}%</span></div>
    <div class="divider"></div>
    <div class="mono" style="font-size:10px;color:var(--text3);line-height:1.8">
      ATR: ${fp(a.atr)} · VWAP: ${fp(a.vwap)}<br>
      EMA8: ${fp(a.ema8)} · EMA21: ${fp(a.ema21)}<br>
      EMA50: ${fp(a.ema50)} · EMA200: ${fp(a.ema200)}
    </div>
  </div>`;
}

/* ─── RENDER TECH STRATEGIES ─── */
function renderTechStrategies(a){
  const strats=[
    {name:'RSI (14)',detail:`Oversold <30 · Overbought >70`,val:`RSI: ${a.rsi.toFixed(1)}`,sig:a.rsi<30?'BUY':a.rsi<40?'BUY':a.rsi>70?'SELL':a.rsi>60?'SELL':'HOLD'},
    {name:'RSI (5) — Fast',detail:'Short-term momentum oscillator',val:`RSI5: ${a.rsi5.toFixed(1)}`,sig:a.rsi5<25?'BUY':a.rsi5>75?'SELL':'HOLD'},
    {name:'MACD (12/26/9)',detail:'Trend + momentum crossover',val:`Hist: ${a.macd.hist.toFixed(4)}`,sig:a.macd.hist>0&&a.macd.macd>a.macd.signal?'BUY':a.macd.hist<0&&a.macd.macd<a.macd.signal?'SELL':'HOLD'},
    {name:'Bollinger Bands (20,2)',detail:'Price vs upper/lower bands',val:`BW: ${a.bb.bandwidth?.toFixed(2)||'—'}%`,sig:a.price<a.bb.lower?'BUY':a.price>a.bb.upper?'SELL':a.price<a.bb.mid?'HOLD':'HOLD'},
    {name:'EMA Cross (8/21/50)',detail:'Triple EMA alignment',val:`${a.emaCrossShort?'8>21':'8<21'} · ${a.emaCrossLong?'21>50':'21<50'}`,sig:a.emaCrossShort&&a.emaCrossLong?'BUY':!a.emaCrossShort&&!a.emaCrossLong?'SELL':'HOLD'},
    {name:'EMA 200 — Macro Trend',detail:'Price above/below long-term EMA',val:`Price ${a.priceVsEMA200} EMA200`,sig:a.priceVsEMA200==='ABOVE'?'BUY':'SELL'},
    {name:'Stochastic (14,3)',detail:'Momentum oscillator',val:`K: ${a.stoch.k.toFixed(1)}`,sig:a.stoch.k<20?'BUY':a.stoch.k>80?'SELL':'HOLD'},
    {name:'ADX (14)',detail:'Trend strength + direction',val:`ADX: ${a.adx.adx.toFixed(1)} +DI:${a.adx.plusDI.toFixed(0)} -DI:${a.adx.minusDI.toFixed(0)}`,sig:a.adx.adx>25&&a.adx.plusDI>a.adx.minusDI?'BUY':a.adx.adx>25&&a.adx.plusDI<a.adx.minusDI?'SELL':'HOLD'},
    {name:'Ichimoku Cloud',detail:'Support/resistance cloud system',val:`${a.ichimoku?`TK:${a.ichimoku.tenkan>a.ichimoku.kijun?'BUL':'BEA'}`:'N/A (need 52 bars)'}`,sig:a.ichimoku?(a.price>Math.max(a.ichimoku.spanA,a.ichimoku.spanB)?'BUY':a.price<Math.min(a.ichimoku.spanA,a.ichimoku.spanB)?'SELL':'HOLD'):'HOLD'},
    {name:'RSI Divergence',detail:'Price/RSI divergence detection',val:a.divergence,sig:a.divergence==='BULLISH_DIV'?'BUY':a.divergence==='BEARISH_DIV'?'SELL':'HOLD'},
    {name:'Candlestick Pattern',detail:'Multi-candle pattern recognition',val:a.candle.replace(/_/g,' '),sig:['BULL_ENGULF','THREE_SOLDIERS','HAMMER'].includes(a.candle)?'BUY':['BEAR_ENGULF','THREE_CROWS','SHOOT_STAR'].includes(a.candle)?'SELL':a.candle==='DOJI'?'WATCH':'HOLD'},
    {name:'VWAP Position',detail:'Volume weighted average price',val:`${fp(a.vwap)} (${a.priceVsVWAP})`,sig:a.priceVsVWAP==='ABOVE'?'BUY':'SELL'},
  ];
  const bullS=strats.filter(s=>s.sig==='BUY').length;
  const bearS=strats.filter(s=>s.sig==='SELL').length;
  document.getElementById('techCount').textContent=`${bullS}↑ ${bearS}↓ ${strats.length-bullS-bearS}—`;
  document.getElementById('techStrategies').innerHTML=strats.map(s=>`
    <div class="strategy-row">
      <div><div class="strat-name">${s.name}</div><div class="strat-detail">${s.detail}</div></div>
      <div class="strat-val">${s.val}</div>
      <div class="sig ${sigClass(s.sig)}">${s.sig}</div>
    </div>`).join('');
}

/* ─── RENDER INSTITUTIONAL STRATEGIES ─── */
function renderInstStrategies(a){
  const pivotSig=a.price>a.pivots.r1?'SELL':a.price>a.pivots.pivot?'HOLD':a.price>a.pivots.s1?'HOLD':'BUY';
  const fibSig=Math.abs(a.price-a.fib.f618)<a.atr?'BUY':Math.abs(a.price-a.fib.f382)<a.atr?'HOLD':'HOLD';
  const strats=[
    {name:'Wyckoff Method',detail:'Accumulation/Distribution/Markup cycle',val:a.wyckoff,sig:a.wyckoff==='MARKUP'||a.wyckoff==='ACCUMULATION'?'BUY':a.wyckoff==='MARKDOWN'||a.wyckoff==='DISTRIBUTION'?'SELL':'HOLD'},
    {name:'Smart Money Concept — OB',detail:'Institutional order block detection',val:a.smc.orderBlock?`${a.smc.orderBlock.type} @ ${fp(a.smc.orderBlock.price)}`:'NO ORDER BLOCK',sig:a.scores.smc_ob>=65?'BUY':a.scores.smc_ob<=35?'SELL':'HOLD'},
    {name:'Break of Structure',detail:'SMC market structure shift',val:a.smc.bos?'BOS DETECTED':'STRUCTURE INTACT',sig:a.smc.bos&&a.closes&&a.price>a.closes[a.closes.length-5]?'BUY':a.smc.bos?'SELL':'HOLD'},
    {name:'Change of Character',detail:'CHoCH — trend reversal signal',val:a.smc.choch?'CHoCH ACTIVE':'NO CHoCH',sig:a.smc.choch?'WATCH':'HOLD'},
    {name:'Fair Value Gap',detail:'3-candle price imbalance zone',val:a.smc.fvg||'NO FVG',sig:a.smc.fvg==='BULL_FVG'?'BUY':a.smc.fvg==='BEAR_FVG'?'SELL':'HOLD'},
    {name:'Liquidity Sweep',detail:'Stop hunt & liquidity grab',val:a.liqSweep.type||'NO SWEEP',sig:a.liqSweep.type==='LOW_SWEEP_REJECT'?'BUY':a.liqSweep.type==='HIGH_SWEEP_REJECT'?'SELL':'HOLD'},
    {name:'Fibonacci Retracement',detail:'61.8% golden ratio confluence',val:`0.618: ${fp(a.fib.f618)} · 0.5: ${fp(a.fib.f500)}`,sig:fibSig},
    {name:'Pivot Points (CPR)',detail:'Classical pivot support/resistance',val:`P: ${fp(a.pivots.pivot)} R1: ${fp(a.pivots.r1)} S1: ${fp(a.pivots.s1)}`,sig:pivotSig},
    {name:'Money Flow Index',detail:'Volume-weighted RSI (institutional)',val:`MFI: ${a.mfi.toFixed(1)}`,sig:a.mfi<20?'BUY':a.mfi>80?'SELL':'HOLD'},
    {name:'Volume Trend Analysis',detail:'Institutional accumulation/distribution',val:`${a.volTrend} · ${a.volRatio.toFixed(1)}x avg`,sig:a.volTrend==='INCREASING'&&a.priceVsVWAP==='ABOVE'?'BUY':a.volTrend==='INCREASING'&&a.priceVsVWAP==='BELOW'?'SELL':'HOLD'},
    {name:'Golden/Death Cross',detail:'50/200 EMA macro crossover',val:a.goldenCross?'GOLDEN CROSS':'DEATH CROSS',sig:a.goldenCross?'BUY':'SELL'},
    {name:'Market Maker Model',detail:'Inducement & displacement zones',val:a.smc.imbalance?'IMBALANCE PRESENT':'BALANCED',sig:a.smc.imbalance?'WATCH':'HOLD'},
  ];
  const bullS=strats.filter(s=>s.sig==='BUY').length;
  const bearS=strats.filter(s=>s.sig==='SELL').length;
  document.getElementById('instCount').textContent=`${bullS}↑ ${bearS}↓ ${strats.length-bullS-bearS}—`;
  document.getElementById('instStrategies').innerHTML=strats.map(s=>`
    <div class="strategy-row">
      <div><div class="strat-name">${s.name}</div><div class="strat-detail">${s.detail}</div></div>
      <div class="strat-val">${s.val}</div>
      <div class="sig ${sigClass(s.sig)}">${s.sig}</div>
    </div>`).join('');
}

/* ─── RENDER PRICE LEVELS ─── */
function renderPriceLevels(a){
  const p=a.price;
  document.getElementById('currentPriceLabel').textContent='NOW: '+fp(p);
  const levels=[
    {tag:'lt-res','label':'R3',price:a.pivots.r3,dist:pct(p,a.pivots.r3)},
    {tag:'lt-res','label':'FIB 0.236',price:a.fib.h-(a.fib.h-a.fib.l)*0.236,dist:pct(p,a.fib.h-(a.fib.h-a.fib.l)*0.236)},
    {tag:'lt-res','label':'R2',price:a.pivots.r2,dist:pct(p,a.pivots.r2)},
    {tag:'lt-res','label':'R1',price:a.pivots.r1,dist:pct(p,a.pivots.r1)},
    {tag:'lt-tp','label':'TP1 (ATR×2)',price:a.tp1,dist:pct(p,a.tp1)},
    {tag:'lt-entry','label':'PIVOT',price:a.pivots.pivot,dist:pct(p,a.pivots.pivot)},
    {tag:'lt-entry','label':'VWAP',price:a.vwap,dist:pct(p,a.vwap)},
    {tag:'lt-entry','label':'EMA 50',price:a.ema50,dist:pct(p,a.ema50)},
    {tag:'lt-sup','label':'FIB 0.382',price:a.fib.f382,dist:pct(p,a.fib.f382)},
    {tag:'lt-sup','label':'S1',price:a.pivots.s1,dist:pct(p,a.pivots.s1)},
    {tag:'lt-sup','label':'FIB 0.618',price:a.fib.f618,dist:pct(p,a.fib.f618)},
    {tag:'lt-sup','label':'FIB 0.786',price:a.fib.f786,dist:pct(p,a.fib.f786)},
    {tag:'lt-sl','label':'STOP LOSS',price:a.sl,dist:pct(p,a.sl)},
    {tag:'lt-sup','label':'S2',price:a.pivots.s2,dist:pct(p,a.pivots.s2)},
    {tag:'lt-sup','label':'EMA 200',price:a.ema200,dist:pct(p,a.ema200)},
  ].filter(l=>l.price>0).sort((a,b)=>b.price-a.price);
  document.getElementById('priceLevels').innerHTML=levels.map(l=>`
    <div class="level-row">
      <span class="level-tag ${l.tag}">${l.label}</span>
      <span class="level-price">${fp(l.price)}</span>
      <span class="level-dist ${l.dist>0?'up':'dn'}">${l.dist>0?'+':''}${l.dist.toFixed(2)}%</span>
    </div>`).join('');
}

/* ─── RENDER ALERTS ─── */
function renderAlerts(a){
  const alerts=[...a.manipulation];
  if(a.adx.adx<20) alerts.push({type:'warn',title:'WEAK TREND / CHOPPY',msg:'ADX below 20 — market is ranging. Avoid trend-following strategies. Use mean reversion or wait for breakout.'});
  if(a.bb.bandwidth<2) alerts.push({type:'info',title:'BOLLINGER SQUEEZE',msg:'Very low volatility. Bollinger Bands squeezing — big move imminent. Watch for breakout direction.'});
  if(a.divergence==='BEARISH_DIV') alerts.push({type:'danger',title:'BEARISH DIVERGENCE',msg:'Price making higher highs but RSI declining. Classic reversal warning — reduce long exposure.'});
  if(a.divergence==='BULLISH_DIV') alerts.push({type:'good',title:'BULLISH DIVERGENCE',msg:'Price making lower lows but RSI rising. Classic reversal signal — watch for long entry.'});
  if(a.smc.choch) alerts.push({type:'warn',title:'CHANGE OF CHARACTER (CHoCH)',msg:'Market structure shifted. Institutions may be reversing positions. Re-evaluate trend direction.'});
  if(a.liqSweep.sweep) alerts.push({type:'info',title:`LIQUIDITY SWEEP — ${a.liqSweep.type}`,msg:'Smart money swept retail stop losses. This often precedes a reversal. High-probability entry zone.'});
  if(a.volRatio>4) alerts.push({type:'warn',title:'ABNORMAL VOLUME SPIKE',msg:`Volume ${a.volRatio.toFixed(1)}x average. Possible news event, whale activity, or exchange listing.`});
  if(Math.abs(pct(a.price,a.vwap))>3) alerts.push({type:'info',title:'EXTENDED FROM VWAP',msg:`Price ${Math.abs(pct(a.price,a.vwap)).toFixed(1)}% from VWAP. Mean reversion likely. Institutions often defend VWAP levels.`});
  if(!alerts.length) alerts.push({type:'good',title:'NO MAJOR ALERTS',msg:'Market conditions appear normal. No manipulation signals or structural warnings detected.'});
  document.getElementById('alertCount').textContent=`${alerts.length} ALERT${alerts.length!==1?'S':''}`;
  document.getElementById('alertsPanel').innerHTML=alerts.map(al=>`
    <div class="alert-row alert-${al.type}">
      <div class="alert-icon">${al.type==='danger'?'🚨':al.type==='warn'?'⚠️':al.type==='good'?'✅':'ℹ️'}</div>
      <div class="alert-text"><div class="alert-title">${al.title}</div>${al.msg}</div>
    </div>`).join('');
}

/* ─── RENDER STRENGTH PANEL ─── */
function renderStrength(a){
  const total=a.allScores.length;
  const bullPct=Math.round((a.bullCount/total)*100);
  const bearPct=Math.round((a.bearCount/total)*100);
  const neuPct=100-bullPct-bearPct;
  document.getElementById('strengthPanel').innerHTML=`
  <div style="margin-bottom:12px">
    <div class="strength-bar-wrap mb12"><div class="strength-label" style="width:80px">BULL SIGNALS</div><div class="strength-track"><div class="strength-fill" style="width:${bullPct}%;background:var(--up)"></div></div><div class="strength-pct up">${bullPct}%</div></div>
    <div class="strength-bar-wrap mb12"><div class="strength-label" style="width:80px">BEAR SIGNALS</div><div class="strength-track"><div class="strength-fill" style="width:${bearPct}%;background:var(--down)"></div></div><div class="strength-pct dn">${bearPct}%</div></div>
    <div class="strength-bar-wrap"><div class="strength-label" style="width:80px">NEUTRAL</div><div class="strength-track"><div class="strength-fill" style="width:${neuPct}%;background:var(--gold)"></div></div><div class="strength-pct neu">${neuPct}%</div></div>
  </div>
  <div class="divider"></div>
  <div style="margin-top:10px">
    ${['rsi','macd','ema','bb','stoch','adx','vwap','mfi','volume','smc_ob','smc_bos','liq','div','fib','wyckoff','ichimoku','candle','pivot','trend200','rsi5'].map(k=>`
    <div class="strength-bar-wrap" style="margin-bottom:4px">
      <div class="strength-label" style="width:65px;font-size:9px">${k.replace('_',' ').toUpperCase().slice(0,8)}</div>
      <div class="strength-track" style="height:4px"><div class="strength-fill" style="height:4px;width:${a.scores[k]||50}%;background:${(a.scores[k]||50)>=60?'var(--up)':(a.scores[k]||50)<=40?'var(--down)':'var(--gold)'}"></div></div>
      <div class="strength-pct" style="font-size:9px;color:${(a.scores[k]||50)>=60?'var(--up)':(a.scores[k]||50)<=40?'var(--down)':'var(--gold)'}">${a.scores[k]||50}</div>
    </div>`).join('')}
  </div>`;
}

/* ─── RENDER VOLUME PANEL ─── */
function renderVolume(a,klines){
  const vols=klines.slice(-20).map(k=>k.v);
  const maxV=Math.max(...vols);
  document.getElementById('volumePanel').innerHTML=`
  <div class="mono" style="font-size:10px;color:var(--text3);margin-bottom:8px">LAST 20 BARS</div>
  ${vols.map((v,i)=>{
    const bk=klines[klines.length-20+i];
    const isBull=bk&&bk.c>=bk.o;
    const w=maxV>0?Math.round((v/maxV)*100):0;
    return `<div style="display:flex;align-items:center;gap:4px;margin-bottom:3px">
      <div style="width:8px;height:8px;border-radius:50%;background:${isBull?'var(--up)':'var(--down)'};flex-shrink:0"></div>
      <div style="flex:1;height:10px;background:var(--bg3);border-radius:2px;overflow:hidden">
        <div style="width:${w}%;height:100%;background:${isBull?'rgba(0,230,118,0.5)':'rgba(255,61,87,0.5)'}"></div>
      </div>
      <div style="width:50px;font-size:9px;color:var(--text3);text-align:right">${(v/1e6).toFixed(1)}M</div>
    </div>`;
  }).join('')}
  <div class="divider"></div>
  <div class="mono" style="font-size:10px;color:var(--text2);margin-top:8px;line-height:1.8">
    Avg Vol: ${(avg(vols)/1e6).toFixed(1)}M<br>
    Cur/Avg: <span class="${a.volRatio>1.5?'up':a.volRatio<0.7?'dn':''}">${a.volRatio.toFixed(2)}x</span><br>
    MFI: <span class="${a.mfi>60?'up':a.mfi<40?'dn':'neu'}">${a.mfi.toFixed(1)}</span><br>
    Flow: <span class="${a.volTrend==='INCREASING'?'up':'dn'}">${a.volTrend}</span>
  </div>`;
}

/* ─── RENDER STRUCTURE ─── */
function renderStructure(a){
  const items=[
    {label:'Wyckoff Phase',val:a.wyckoff,cls:a.wyckoff==='MARKUP'||a.wyckoff==='ACCUMULATION'?'up':a.wyckoff==='MARKDOWN'||a.wyckoff==='DISTRIBUTION'?'dn':'neu'},
    {label:'Market Structure',val:a.smc.bos?'BREAK OF STRUCT':a.smc.choch?'CH OF CHAR':'INTACT',cls:a.smc.bos||a.smc.choch?'neu':'cy'},
    {label:'FVG',val:a.smc.fvg||'NONE',cls:a.smc.fvg==='BULL_FVG'?'up':a.smc.fvg==='BEAR_FVG'?'dn':''},
    {label:'Order Block',val:a.smc.orderBlock?`${a.smc.orderBlock.type.replace('_',' ')}`:'NONE',cls:a.smc.orderBlock?.type==='BULL_OB'?'up':a.smc.orderBlock?.type==='BEAR_OB'?'dn':''},
    {label:'Liquidity',val:a.liqSweep.type||'NO SWEEP',cls:a.liqSweep.sweep?'cy':''},
    {label:'Divergence',val:a.divergence,cls:a.divergence==='BULLISH_DIV'?'up':a.divergence==='BEARISH_DIV'?'dn':''},
    {label:'Candle Pattern',val:a.candle.replace(/_/g,' '),cls:['BULL_ENGULF','HAMMER','THREE_SOLDIERS'].includes(a.candle)?'up':['BEAR_ENGULF','SHOOT_STAR','THREE_CROWS'].includes(a.candle)?'dn':''},
    {label:'Golden Cross',val:a.goldenCross?'YES':'NO',cls:a.goldenCross?'up':'dn'},
    {label:'EMA Alignment',val:a.emaCrossShort&&a.emaCrossLong?'BULLISH':!a.emaCrossShort&&!a.emaCrossLong?'BEARISH':'MIXED',cls:a.emaCrossShort&&a.emaCrossLong?'up':!a.emaCrossShort&&!a.emaCrossLong?'dn':'neu'},
    {label:'Price vs EMA200',val:a.priceVsEMA200,cls:a.priceVsEMA200==='ABOVE'?'up':'dn'},
    {label:'Price vs VWAP',val:a.priceVsVWAP,cls:a.priceVsVWAP==='ABOVE'?'up':'dn'},
    {label:'Volatility',val:a.adx.adx>40?'HIGH':a.adx.adx>25?'MEDIUM':'LOW',cls:a.adx.adx>40?'dn':a.adx.adx>25?'cy':'neu'},
  ];
  document.getElementById('structurePanel').innerHTML=items.map(it=>`
    <div class="flex-between" style="padding:5px 0;border-bottom:1px solid var(--border)">
      <span class="mono" style="font-size:10px;color:var(--text3)">${it.label}</span>
      <span class="mono ${it.cls}" style="font-size:11px;font-weight:700">${it.val}</span>
    </div>`).join('');
}

/* ─── RENDER CHART ─── */
function renderChart(klines){
  const labels=klines.map(k=>{ const d=new Date(k.t); return `${d.getHours()}:${String(d.getMinutes()).padStart(2,'0')}` });
  const closes=klines.map(k=>k.c);
  const first=closes[0], last=closes[closes.length-1];
  const isUp=last>=first;
  const color=isUp?'#00e676':'#ff3d57';
  const fill=isUp?'rgba(0,230,118,0.05)':'rgba(255,61,87,0.05)';

  // EMA overlays
  const ema8=closes.map((_,i)=>calcEMA(closes.slice(0,i+1),8));
  const ema21=closes.map((_,i)=>i>=20?calcEMA(closes.slice(0,i+1),21):null);

  const ctx=document.getElementById('priceChart').getContext('2d');
  if(priceChart) priceChart.destroy();
  priceChart=new Chart(ctx,{
    type:'line',
    data:{
      labels,
      datasets:[
        {data:closes,borderColor:color,borderWidth:1.5,fill:true,backgroundColor:fill,tension:0.2,pointRadius:0,pointHoverRadius:4,pointHoverBackgroundColor:color,order:3},
        {data:ema8,borderColor:'rgba(0,212,255,0.7)',borderWidth:1,fill:false,tension:0.3,pointRadius:0,borderDash:[],order:2},
        {data:ema21,borderColor:'rgba(245,197,24,0.6)',borderWidth:1,fill:false,tension:0.3,pointRadius:0,order:1},
      ]
    },
    options:{
      responsive:true,maintainAspectRatio:false,
      interaction:{mode:'index',intersect:false},
      plugins:{
        legend:{display:false},
        tooltip:{
          backgroundColor:'rgba(12,12,20,0.95)',
          borderColor:'rgba(255,255,255,0.1)',borderWidth:1,
          titleColor:'#8888a8',bodyColor:'#e8e8f0',
          callbacks:{label:ctx=>{const l=ctx.datasetIndex===0?'Price':ctx.datasetIndex===1?'EMA8':'EMA21'; return ` ${l}: ${fp(ctx.parsed.y)}`}}
        }
      },
      scales:{
        x:{ticks:{maxTicksLimit:10,font:{size:9,family:'Share Tech Mono'},color:'#44445a'},grid:{color:'rgba(255,255,255,0.03)'},border:{color:'rgba(255,255,255,0.05)'}},
        y:{ticks:{font:{size:9,family:'Share Tech Mono'},color:'#44445a',callback:v=>fp(v)},grid:{color:'rgba(255,255,255,0.04)'},border:{color:'rgba(255,255,255,0.05)',display:false},position:'right'}
      }
    }
  });
  // Chart overlay info
  const c=closes[closes.length-1], o=closes[0];
  document.getElementById('chartOverlay').innerHTML=`${state.coin} [${state.tf}]<br>O: ${fp(o)} C: ${fp(c)}<br><span class="${c>=o?'up':'dn'}">${c>=o?'▲':'▼'} ${Math.abs(pct(o,c)).toFixed(2)}%</span> — <span class="cy">EMA8</span> <span class="neu">EMA21</span>`;
  document.getElementById('chartCoinLabel').textContent=`${state.coin} [${state.tf}]`;
}

/* ─── MARKET SCAN ─── */
async function runMarketScan(){
  document.getElementById('scanTime').textContent='SCANNING...';
  const data=[];
  // Batch fetch all tickers at once
  try {
    const tickers=await fetchJSON(`${BASE}/api/v3/ticker/24hr`);
    const map={};
    tickers.forEach(t=>map[t.symbol]=t);

    for(const sym of SCAN_PAIRS){
      const t=map[sym];
      if(!t) continue;
      try {
        const kl=await fetchJSON(`${BASE}/api/v3/klines?symbol=${sym}&interval=1h&limit=50`);
        const klines=kl.map(k=>({t:k[0],o:parseFloat(k[1]),h:parseFloat(k[2]),l:parseFloat(k[3]),c:parseFloat(k[4]),v:parseFloat(k[5])}));
        const closes=klines.map(k=>k.c);
        const highs=klines.map(k=>k.h);
        const lows=klines.map(k=>k.l);
        const volumes=klines.map(k=>k.v);
        const rsi=calcRSI(closes);
        const macd=calcMACD(closes);
        const ema8=calcEMA(closes,8);
        const ema21=calcEMA(closes,21);
        const ema50=calcEMA(closes,50);
        const vwap=calcVWAP(klines);
        const price=parseFloat(t.lastPrice);
        const chg=parseFloat(t.priceChangePercent);
        const vol=parseFloat(t.quoteVolume);
        const avgVol=avg(volumes.slice(-20));
        const curVol=volumes[volumes.length-1]||0;
        const adx=calcADX(highs,lows,closes);
        const mfi=calcMFI(klines);
        const smc=detectSMC(closes,highs,lows,klines);

        // Trend
        const trend=ema8>ema21&&ema21>ema50?'UPTREND':ema8<ema21&&ema21<ema50?'DOWNTREND':'SIDEWAYS';
        // Momentum
        const mom=rsi>60&&macd.hist>0?'STRONG BULL':rsi<40&&macd.hist<0?'STRONG BEAR':macd.hist>0?'BULL':'BEAR';
        // Inst flow
        const instFlow=mfi>60&&curVol>avgVol*1.2?'BUYING':mfi<40&&curVol>avgVol*1.2?'SELLING':'NEUTRAL';

        // Score
        let s=50;
        if(rsi<35) s+=15; if(rsi>65) s-=15;
        if(macd.hist>0) s+=10; else s-=10;
        if(trend==='UPTREND') s+=12; if(trend==='DOWNTREND') s-=12;
        if(price>vwap) s+=8; else s-=8;
        if(instFlow==='BUYING') s+=10; if(instFlow==='SELLING') s-=10;
        if(smc.orderBlock?.type==='BULL_OB') s+=5; if(smc.orderBlock?.type==='BEAR_OB') s-=5;
        s=clamp(Math.round(s),0,100);
        const verdict=s>=70?'STRONG BUY':s>=58?'BUY':s>=52?'WEAK BUY':s>=48?'NEUTRAL':s>=42?'WEAK SELL':s>=30?'SELL':'STRONG SELL';
        data.push({sym,price,chg,vol,rsi,trend,mom,instFlow,verdict,s});
      } catch(e){ /* skip this pair */ }
    }

    const tbody=document.getElementById('scanBody');
    tbody.innerHTML=data.length?data.sort((a,b)=>b.s-a.s).map(d=>`
      <tr>
        <td><span class="td-sym">${d.sym.replace('USDT','')}</span><span class="td-sub">/USDT</span></td>
        <td class="mono">${fp(d.price)}</td>
        <td class="${d.chg>=0?'up':'dn'} bold mono">${d.chg>=0?'+':''}${d.chg.toFixed(2)}%</td>
        <td class="mono" style="color:var(--text2)">$${(d.vol/1e6).toFixed(0)}M</td>
        <td class="mono ${d.rsi<35?'up':d.rsi>65?'dn':'neu'}">${d.rsi.toFixed(0)}</td>
        <td><span class="tag ${d.trend==='UPTREND'?'up':d.trend==='DOWNTREND'?'dn':'neu'}" style="background:${d.trend==='UPTREND'?'rgba(0,230,118,0.1)':d.trend==='DOWNTREND'?'rgba(255,61,87,0.1)':'rgba(245,197,24,0.1)'};border:1px solid ${d.trend==='UPTREND'?'rgba(0,230,118,0.3)':d.trend==='DOWNTREND'?'rgba(255,61,87,0.3)':'rgba(245,197,24,0.3)'}">${d.trend}</span></td>
        <td class="mono ${d.mom.includes('BULL')?'up':'dn'}" style="font-size:10px">${d.mom}</td>
        <td class="mono ${d.instFlow==='BUYING'?'up':d.instFlow==='SELLING'?'dn':'cy'}" style="font-size:10px">${d.instFlow}</td>
        <td><span class="sig ${sigClass(d.verdict)}">${d.verdict.replace(' BUY','').replace(' SELL','')}</span></td>
        <td><span class="sig ${sigClass(d.verdict)}">${d.verdict}</span></td>
      </tr>`).join('')
    :'<tr><td colspan="10" style="text-align:center;color:var(--text3);padding:20px">No data loaded</td></tr>';
    document.getElementById('scanTime').textContent=`UPDATED ${nowStr()}`;
  } catch(e) {
    document.getElementById('scanBody').innerHTML=`<tr><td colspan="10"><div class="err-row">Scan error: ${e.message}. Retrying...</div></td></tr>`;
    document.getElementById('scanTime').textContent='ERROR';
  }
}

/* ─── TICKER BAR ─── */
async function loadTicker(){
  try {
    const tickers=await fetchJSON(`${BASE}/api/v3/ticker/24hr`);
    const filter=['BTCUSDT','ETHUSDT','BNBUSDT','SOLUSDT','XRPUSDT','ADAUSDT','DOGEUSDT','AVAXUSDT','MATICUSDT','LINKUSDT','DOTUSDT','LTCUSDT'];
    const filtered=tickers.filter(t=>filter.includes(t.symbol));
    state.tickers={};
    filtered.forEach(t=>{ state.tickers[t.symbol]=t; });
    // Update coin buttons with live changes
    filter.forEach(sym=>{
      const el=document.getElementById('chg-'+sym);
      if(el&&state.tickers[sym]){
        const c=parseFloat(state.tickers[sym].priceChangePercent);
        el.textContent=(c>=0?'+':'')+c.toFixed(1)+'%';
        el.className='cbtn-chg '+(c>=0?'up':'dn');
      }
    });
    const doubled=[...filtered,...filtered];
    const html=doubled.map(t=>{
      const c=parseFloat(t.priceChangePercent);
      return `<span class="tick"><span class="tick-sym">${t.symbol.replace('USDT','')}</span><span class="tick-p">$${fp(t.lastPrice)}</span><span class="tick-c ${c>=0?'up':'dn'}">${c>=0?'+':''}${c.toFixed(2)}%</span></span>`;
    }).join('');
    document.getElementById('tickerTrack').innerHTML=html;
  } catch(e){ console.warn('Ticker failed:',e.message) }
}

/* ─── LOAD KLINES ─── */
async function loadKlines(){
  const limit={
    '5m':96,'15m':96,'1h':72,'4h':60,'1d':60
  }[state.tf]||72;
  try {
    const kl=await fetchJSON(`${BASE}/api/v3/klines?symbol=${state.coin}&interval=${state.tf}&limit=${limit}`);
    state.klines=kl.map(k=>({t:k[0],o:parseFloat(k[1]),h:parseFloat(k[2]),l:parseFloat(k[3]),c:parseFloat(k[4]),v:parseFloat(k[5])}));
    return true;
  } catch(e){
    console.error('Klines error:',e.message);
    return false;
  }
}

/* ─── FULL REFRESH ─── */
async function fullRefresh(){
  try {
    document.getElementById('connStatus').textContent='UPDATING...';
    document.getElementById('connStatus').style.color='var(--gold)';
    await Promise.all([loadTicker(), loadKlines()]);
    const ticker=state.tickers[state.coin]||{};
    const analysis=analyseKlines(state.klines, ticker);
    if(analysis){
      renderVerdict(analysis);
      renderStats(analysis, ticker);
      renderScore(analysis);
      renderEntry(analysis);
      renderTechStrategies(analysis);
      renderInstStrategies(analysis);
      renderPriceLevels(analysis);
      renderAlerts(analysis);
      renderChart(state.klines);
      renderStrength(analysis);
      renderVolume(analysis, state.klines);
      renderStructure(analysis);
    }
    document.getElementById('lastUpdateTime').textContent=nowStr();
    document.getElementById('connStatus').textContent='CONNECTED';
    document.getElementById('connStatus').style.color='var(--up)';
  } catch(e){
    console.error('Refresh error:',e);
    document.getElementById('connStatus').textContent='ERROR — RETRYING';
    document.getElementById('connStatus').style.color='var(--down)';
  }
}

function manualRefresh(){
  clearTimeout(refreshTimer);
  fullRefresh().then(scheduleNext);
}

function scheduleNext(){
  refreshTimer=setTimeout(()=>{ fullRefresh().then(scheduleNext); }, 20000);
}

function setTF(tf, btn){
  state.tf=tf;
  document.querySelectorAll('.tf-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  manualRefresh();
}

function switchCoin(btn){
  state.coin=btn.dataset.sym;
  document.querySelectorAll('.cbtn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  manualRefresh();
}

/* ─── BOOT ─── */
async function boot(){
  setMsg('LOADING BINANCE MARKET DATA...');
  await loadTicker();
  setMsg('COMPUTING INDICATORS...');
  await loadKlines();
  setMsg('RUNNING STRATEGY ENGINE...');
  const ticker=state.tickers[state.coin]||{};
  const analysis=analyseKlines(state.klines, ticker);
  if(analysis){
    renderVerdict(analysis); renderStats(analysis,ticker);
    renderScore(analysis); renderEntry(analysis);
    renderTechStrategies(analysis); renderInstStrategies(analysis);
    renderPriceLevels(analysis); renderAlerts(analysis);
    renderChart(state.klines);
    renderStrength(analysis); renderVolume(analysis,state.klines); renderStructure(analysis);
  }
  document.getElementById('lastUpdateTime').textContent=nowStr();
  document.getElementById('connStatus').textContent='CONNECTED';
  document.getElementById('connStatus').style.color='var(--up)';
  setMsg('RUNNING FULL MARKET SCAN...');
  runMarketScan();
  setTimeout(()=>{
    document.getElementById('loadingOverlay').classList.add('hidden');
    scheduleNext();
    // Schedule market scan every 5 minutes
    setInterval(runMarketScan, 300000);
  }, 500);
}

function setMsg(m){ document.getElementById('loadMsg').textContent=m }
boot();
</script>
</body>
</html>
