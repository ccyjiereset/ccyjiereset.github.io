---
layout: null
---
{::nomarkdown}
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>CCYJIE的笔记本 — AI 产品 创业 未来 教育</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Noto+Sans+SC:wght@400;500;600;700&family=Noto+Serif+SC:wght@600;700;900&display=swap" rel="stylesheet" />
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
<style>
:root{--bg:#f6f7f9;--surface:#ffffff;--surface-alt:#eef1f6;--ink:#0f172a;--ink-2:#334155;--ink-3:#64748b;--rule:#dbe2ec;--rule-strong:#0f172a;--cobalt:#1e40af;--cobalt-soft:#e8eefc;--teal:#0f766e;--teal-soft:#e6f6f4;--font-display:"Noto Serif SC","Songti SC","Source Han Serif SC",Georgia,serif;--font-body:"Inter","Noto Sans SC",-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB",sans-serif;--font-mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace;--body-size:1.05rem}
[data-theme="dark"]{--bg:#0b1120;--surface:#111a2e;--surface-alt:#17223a;--ink:#e2e8f0;--ink-2:#cbd5e1;--ink-3:#94a3b8;--rule:#22304a;--rule-strong:#e2e8f0;--cobalt:#60a5fa;--cobalt-soft:rgba(96,165,250,.14);--teal:#2dd4bf;--teal-soft:rgba(45,212,191,.12)}
[data-font="large"]{--body-size:1.18rem}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--font-body);line-height:1.75;-webkit-font-smoothing:antialiased;transition:background .2s ease,color .2s ease}
a{color:var(--cobalt);text-decoration:none}
a:hover{text-decoration:underline}
button{font-family:inherit}
:focus-visible{outline:2px solid var(--cobalt);outline-offset:2px}
/* Top reading progress bar */
.progress-track{position:fixed;top:0;left:0;right:0;height:3px;z-index:60;background:transparent;pointer-events:none}
.progress-fill{height:100%;width:0%;background:linear-gradient(90deg,var(--cobalt),var(--teal));transition:width .08s linear}
/* Top utility bar */
.topbar{position:sticky;top:0;z-index:40;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(14px);border-bottom:1px solid var(--rule)}
.topbar-inner{max-width:1120px;margin:0 auto;padding:12px 24px;display:flex;align-items:center;justify-content:space-between;gap:16px}
.brand-link{display:flex;align-items:center;gap:12px;color:var(--ink);text-decoration:none}
.brand-link:hover{text-decoration:none}
.brand-mark{width:28px;height:28px;border-radius:6px;background:var(--ink);color:var(--bg);display:grid;place-items:center;font-family:var(--font-mono);font-size:.76rem;font-weight:700;letter-spacing:-.02em;flex-shrink:0}
.brand-name{font-family:var(--font-display);font-size:1.08rem;font-weight:700;letter-spacing:.02em}
.topbar-actions{display:flex;align-items:center;gap:8px}
.util-btn{border:1px solid var(--rule);background:var(--surface);color:var(--ink-2);border-radius:6px;padding:6px 11px;font-size:.82rem;font-weight:500;cursor:pointer;transition:border-color .15s,color .15s}
.util-btn:hover{border-color:var(--cobalt);color:var(--cobalt)}
.util-link{font-size:.86rem;font-weight:500;color:var(--ink-2);padding:6px 10px}
.util-link:hover{color:var(--cobalt);text-decoration:none}
/* Homepage Masthead */
.page-wrap{max-width:1120px;margin:0 auto;padding:42px 24px 88px}
.masthead{display:grid;grid-template-columns:minmax(0,1fr) 290px;gap:36px;align-items:end;padding-bottom:28px;border-bottom:2px solid var(--rule-strong)}
.masthead-title{font-family:var(--font-display);font-size:clamp(2.2rem,4.6vw,3.4rem);font-weight:900;line-height:1.12;letter-spacing:-.01em;margin:0 0 14px;color:var(--ink)}
.masthead-sub{display:flex;flex-wrap:wrap;gap:8px 18px;font-size:1.02rem;font-weight:500;color:var(--ink-2);margin:0 0 14px}
.masthead-sub span{position:relative}
.masthead-sub span:not(:last-child)::after{content:"/";margin-left:18px;color:var(--rule);font-weight:400}
.masthead-desc{margin:0;color:var(--ink-3);font-size:.94rem;max-width:580px;line-height:1.7}
.ledger{border-left:1px solid var(--rule);padding-left:24px;display:flex;flex-direction:column;gap:14px}
.ledger-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.ledger-stat{display:flex;flex-direction:column;gap:2px}
.ledger-num{font-family:var(--font-mono);font-size:1.55rem;font-weight:600;color:var(--ink);line-height:1.1}
.ledger-label{font-size:.78rem;color:var(--ink-3)}
.ledger-updated{font-family:var(--font-mono);font-size:.78rem;color:var(--ink-3);padding-top:10px;border-top:1px solid var(--rule)}
/* Filter toolbar */
.filter-bar{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:14px;padding:18px 0;border-bottom:1px solid var(--rule);margin-bottom:34px}
.pillar-tabs{display:flex;flex-wrap:wrap;gap:6px}
.pillar-btn{border:1px solid transparent;background:transparent;color:var(--ink-2);padding:6px 13px;border-radius:6px;font-size:.9rem;font-weight:500;cursor:pointer;transition:all .15s}
.pillar-btn:hover{background:var(--surface-alt);color:var(--ink)}
.pillar-btn.active{background:var(--ink);color:var(--bg)}
.search-box{position:relative;flex:0 1 280px;width:100%}
.search-input{width:100%;padding:8px 12px;border:1px solid var(--rule);border-radius:6px;background:var(--surface);color:var(--ink);font-size:.88rem;outline:none}
.search-input:focus{border-color:var(--cobalt)}
/* Featured Lead Article */
.lead-article{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr);gap:32px;align-items:stretch;background:var(--surface);border:1px solid var(--rule);border-radius:8px;overflow:hidden;margin-bottom:36px;color:inherit;text-decoration:none;transition:border-color .18s ease}
.lead-article:hover{border-color:var(--cobalt);text-decoration:none}
.lead-content{padding:30px 32px;display:flex;flex-direction:column;justify-content:space-between;gap:18px}
.lead-top-meta{display:flex;flex-wrap:wrap;align-items:center;gap:10px;font-size:.8rem;color:var(--ink-3);font-family:var(--font-mono)}
.pill-badge{display:inline-flex;align-items:center;padding:3px 9px;border-radius:4px;font-family:var(--font-body);font-size:.75rem;font-weight:600;background:var(--cobalt-soft);color:var(--cobalt)}
.pill-badge.teal{background:var(--teal-soft);color:var(--teal)}
.lead-title{font-family:var(--font-display);font-size:clamp(1.55rem,2.5vw,2.05rem);font-weight:700;line-height:1.3;margin:0;color:var(--ink)}
.lead-orig{font-size:.88rem;color:var(--ink-3);margin:6px 0 0;font-family:var(--font-mono)}
.lead-summary{margin:0;color:var(--ink-2);font-size:.96rem;line-height:1.75}
.lead-footer{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px;padding-top:14px;border-top:1px solid var(--rule);font-size:.83rem;color:var(--ink-3)}
.lead-visual{background:var(--surface-alt);border-left:1px solid var(--rule);padding:20px;display:flex;flex-direction:column;justify-content:center;gap:10px}
.lead-visual img{width:100%;height:auto;max-height:290px;object-fit:contain;border-radius:4px;background:#fff;border:1px solid var(--rule)}
.lead-visual-cap{font-size:.76rem;color:var(--ink-3);font-family:var(--font-mono)}
/* Archive Index Rows (for 2nd+ articles) */
.archive-list{display:flex;flex-direction:column}
.archive-row{display:grid;grid-template-columns:140px minmax(0,1fr);gap:24px;padding:24px 0;border-bottom:1px solid var(--rule);color:inherit;text-decoration:none;transition:background .15s}
.archive-row:hover{text-decoration:none}
.archive-row:hover .row-title{color:var(--cobalt)}
.row-left{font-family:var(--font-mono);font-size:.82rem;color:var(--ink-3);display:flex;flex-direction:column;gap:6px;padding-top:4px}
.row-title{font-family:var(--font-display);font-size:1.3rem;font-weight:700;line-height:1.38;margin:0 0 6px;color:var(--ink);transition:color .15s}
.row-summary{margin:0 0 12px;font-size:.94rem;color:var(--ink-2);line-height:1.68}
.tag-row{display:flex;flex-wrap:wrap;gap:6px}
.tag-chip{font-size:.76rem;padding:2px 8px;border-radius:4px;background:var(--surface-alt);color:var(--ink-2)}
.empty-box{padding:52px 24px;text-align:center;border:1px dashed var(--rule);border-radius:8px;color:var(--ink-3)}
/* Article View */
.article-shell{max-width:1120px;margin:0 auto;padding:34px 24px 96px;display:grid;grid-template-columns:minmax(0,730px) 250px;gap:56px;justify-content:center;align-items:start}
.article-col{min-width:0}
.crumb-row{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:22px;font-size:.86rem}
.crumb-back{color:var(--ink-3);font-weight:500}
.crumb-back:hover{color:var(--cobalt);text-decoration:none}
.article-h1{font-family:var(--font-display);font-size:clamp(1.85rem,3.4vw,2.55rem);font-weight:900;line-height:1.25;margin:0 0 12px;color:var(--ink)}
.article-sub{font-size:1.06rem;color:var(--ink-2);margin:0 0 26px;line-height:1.6}
/* Provenance Dossier */
.dossier{background:var(--surface);border:1px solid var(--rule);border-top:3px solid var(--cobalt);border-radius:6px;margin-bottom:36px;overflow:hidden}
.dossier-head{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;padding:11px 18px;background:var(--surface-alt);border-bottom:1px solid var(--rule);font-size:.82rem;font-weight:600;color:var(--ink-2)}
.dossier-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px 22px;padding:16px 18px;font-size:.87rem}
.dossier-field{display:flex;flex-direction:column;gap:2px}
.dossier-k{font-size:.74rem;color:var(--ink-3);font-family:var(--font-mono)}
.dossier-v{color:var(--ink);word-break:break-word}
.dossier-note{padding:11px 18px;border-top:1px solid var(--rule);font-size:.82rem;color:var(--ink-3);background:var(--surface)}
/* Article Prose */
.prose{font-size:var(--body-size);line-height:1.9;color:var(--ink)}
.prose p{margin:0 0 1.32em}
.prose h2{font-family:var(--font-display);font-size:1.48rem;font-weight:700;line-height:1.38;margin:2.35em 0 .8em;padding-bottom:10px;border-bottom:1px solid var(--rule);scroll-margin-top:86px;color:var(--ink)}
.prose h3{font-family:var(--font-display);font-size:1.18rem;font-weight:700;margin:1.7em 0 .6em}
.prose ul,.prose ol{margin:0 0 1.35em;padding-left:1.5em}
.prose li{margin-bottom:.5em}
.prose strong{color:var(--ink);font-weight:600}
.prose blockquote{margin:1.6em 0;padding:14px 20px;background:var(--surface);border-left:3px solid var(--cobalt);border-radius:0 6px 6px 0;color:var(--ink-2);font-style:normal}
.prose blockquote p:last-child{margin-bottom:0}
/* Original Figures */
.orig-fig{margin:2em 0;background:var(--surface);border:1px solid var(--rule);border-radius:8px;overflow:hidden}
.orig-fig-stage{padding:14px;background:#fff;text-align:center;cursor:zoom-in}
[data-theme="dark"] .orig-fig-stage{background:#f8fafc}
.orig-fig-stage img{display:block;max-width:100%;height:auto;margin:0 auto;border-radius:4px}
.orig-fig-bar{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:10px 16px;border-top:1px solid var(--rule);background:var(--surface);font-size:.82rem;color:var(--ink-3)}
.orig-fig-bar a{font-family:var(--font-mono);font-size:.76rem;white-space:nowrap}
/* Sticky TOC */
.toc-col{position:sticky;top:76px;max-height:calc(100vh - 100px);overflow-y:auto;padding-left:18px;border-left:1px solid var(--rule)}
.toc-head{font-family:var(--font-mono);font-size:.76rem;font-weight:600;color:var(--ink-3);margin:0 0 12px}
.toc-list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:5px}
.toc-list a{display:block;padding:3px 0 3px 10px;margin-left:-19px;border-left:2px solid transparent;font-size:.82rem;line-height:1.45;color:var(--ink-3);transition:color .12s,border-color .12s}
.toc-list a:hover{color:var(--ink);text-decoration:none}
.toc-list a.active{color:var(--cobalt);border-left-color:var(--cobalt);font-weight:600}
/* Mobile TOC */
.mobile-toc{display:none;margin-bottom:24px;border:1px solid var(--rule);border-radius:6px;background:var(--surface)}
.mobile-toc summary{padding:10px 16px;font-size:.88rem;font-weight:600;cursor:pointer;color:var(--ink-2)}
.mobile-toc ul{list-style:none;margin:0;padding:0 16px 14px;display:flex;flex-direction:column;gap:6px;font-size:.85rem}
/* Lightbox */
.lightbox{position:fixed;inset:0;z-index:100;background:rgba(11,17,32,.9);display:none;flex-direction:column;align-items:center;justify-content:center;padding:24px;gap:14px}
.lightbox.open{display:flex}
.lightbox img{max-width:94vw;max-height:82vh;object-fit:contain;border-radius:6px;background:#fff;box-shadow:0 20px 60px rgba(0,0,0,.5)}
.lightbox-bar{display:flex;align-items:center;gap:18px;color:#e2e8f0;font-size:.86rem;max-width:90vw}
.lightbox-bar a{color:#93c5fd;white-space:nowrap}
.lightbox-close{position:fixed;top:18px;right:22px;border:1px solid rgba(255,255,255,.25);background:rgba(15,23,42,.75);color:#fff;border-radius:6px;padding:6px 12px;cursor:pointer;font-size:.85rem}
.site-footer{border-top:1px solid var(--rule);padding:26px 24px;text-align:center;font-size:.83rem;color:var(--ink-3)}
@media (max-width:980px){
  .masthead{grid-template-columns:1fr;gap:20px}
  .ledger{border-left:none;border-top:1px solid var(--rule);padding-left:0;padding-top:16px}
  .lead-article{grid-template-columns:1fr}
  .lead-visual{border-left:none;border-top:1px solid var(--rule)}
  .article-shell{grid-template-columns:minmax(0,1fr);gap:24px}
  .toc-col{display:none}
  .mobile-toc{display:block}
}
@media (max-width:640px){
  .topbar-inner,.page-wrap,.article-shell{padding-left:16px;padding-right:16px}
  .dossier-grid{grid-template-columns:1fr}
  .archive-row{grid-template-columns:1fr;gap:8px}
  .lead-content{padding:22px 20px}
}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}
</style>
</head>
<body>
<div class="progress-track" aria-hidden="true"><div class="progress-fill" id="progressFill"></div></div>
<header class="topbar">
  <div class="topbar-inner">
    <a class="brand-link" href="./">
      <span class="brand-mark">CC</span>
      <span class="brand-name">CCYJIE的笔记本</span>
    </a>
    <div class="topbar-actions">
      <a class="util-link" id="homeLink" href="./" style="display:none">全部笔记</a>
      <button class="util-btn" id="fontToggle" type="button" style="display:none">字号：标准</button>
      <button class="util-btn" id="themeToggle" type="button">深色</button>
    </div>
  </div>
</header>
<div id="app"></div>
<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="原图预览">
  <button class="lightbox-close" id="lightboxClose" type="button">关闭 (ESC)</button>
  <img id="lightboxImg" src="" alt="" referrerpolicy="no-referrer" />
  <div class="lightbox-bar">
    <span id="lightboxCap"></span>
    <a id="lightboxRaw" href="#" target="_blank" rel="noopener noreferrer">新标签页查看原图</a>
  </div>
</div>
<footer class="site-footer">
  <span>CCYJIE的笔记本 — AI / 产品 / 创业 / 未来 / 教育</span>
</footer>
<script>
(function(){
  const root=document.documentElement;
  const themeBtn=document.getElementById("themeToggle");
  const fontBtn=document.getElementById("fontToggle");
  const homeLink=document.getElementById("homeLink");
  const progressFill=document.getElementById("progressFill");
  const app=document.getElementById("app");
  const lb=document.getElementById("lightbox");
  const lbImg=document.getElementById("lightboxImg");
  const lbCap=document.getElementById("lightboxCap");
  const lbRaw=document.getElementById("lightboxRaw");
  function applyTheme(t){
    root.setAttribute("data-theme",t);
    themeBtn.textContent=t==="dark"?"浅色":"深色";
    localStorage.setItem("ccyjie_theme",t);
  }
  const savedTheme=localStorage.getItem("ccyjie_theme")||(window.matchMedia("(prefers-color-scheme: dark)").matches?"dark":"light");
  applyTheme(savedTheme);
  themeBtn.addEventListener("click",()=>applyTheme(root.getAttribute("data-theme")==="dark"?"light":"dark"));
  function applyFont(f){
    root.setAttribute("data-font",f);
    fontBtn.textContent=f==="large"?"字号：大字":"字号：标准";
    localStorage.setItem("ccyjie_font",f);
  }
  applyFont(localStorage.getItem("ccyjie_font")||"normal");
  fontBtn.addEventListener("click",()=>applyFont(root.getAttribute("data-font")==="large"?"normal":"large"));
  function openLightbox(src,cap){
    lbImg.src=src;lbImg.alt=cap||"";lbCap.textContent=cap||"";lbRaw.href=src;lb.classList.add("open");
  }
  function closeLightbox(){lb.classList.remove("open");}
  document.getElementById("lightboxClose").addEventListener("click",closeLightbox);
  lb.addEventListener("click",e=>{if(e.target===lb)closeLightbox();});
  document.addEventListener("keydown",e=>{if(e.key==="Escape")closeLightbox();});
  function esc(s){return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");}
  const params=new URLSearchParams(window.location.search);
  const postSlug=params.get("post");
  const PILLARS=["全部","AI","产品","创业","未来","教育"];
  function renderHome(posts){
    document.title="CCYJIE的笔记本 — AI 产品 创业 未来 教育";
    homeLink.style.display="none";
    fontBtn.style.display="none";
    progressFill.style.width="0%";
    const totalCharts=posts.reduce((n,p)=>n+(Number(p.image_count)||0),0);
    const latestDate=posts.length?(posts[0].curated_date||posts[0].published_date||"—"):"—";
    app.innerHTML=`<main class="page-wrap"><section class="masthead"><div><h1 class="masthead-title">CCYJIE的笔记本</h1><div class="masthead-sub"><span>AI</span><span>产品</span><span>创业</span><span>未来</span><span>教育</span></div><p class="masthead-desc">收录有触动、值得反复精读与沉淀的中外文长文。外文全文精译为中文，所有原始图表与配图保持原貌，完整保留作者与出处以便随时溯源。</p></div><aside class="ledger"><div class="ledger-grid"><div class="ledger-stat"><span class="ledger-num">${String(posts.length).padStart(2,"0")}</span><span class="ledger-label">收录文章</span></div><div class="ledger-stat"><span class="ledger-num">${String(totalCharts).padStart(2,"0")}</span><span class="ledger-label">保留原图</span></div></div><div class="ledger-updated">最近更新：${esc(latestDate)}</div></aside></section><div class="filter-bar"><div class="pillar-tabs" id="pillarTabs"></div><div class="search-box"><input id="searchInput" class="search-input" type="search" placeholder="搜索标题、作者或关键词…" aria-label="搜索文章" /></div></div><div id="feedArea"></div></main>`;
    let activePillar="全部",query="";
    const pillarTabs=document.getElementById("pillarTabs");
    const feedArea=document.getElementById("feedArea");
    const searchInput=document.getElementById("searchInput");
    function drawPillars(){
      pillarTabs.innerHTML=PILLARS.map(p=>`<button class="pillar-btn ${p===activePillar?"active":""}" data-pillar="${esc(p)}" type="button">${esc(p)}</button>`).join("");
      pillarTabs.querySelectorAll(".pillar-btn").forEach(b=>b.addEventListener("click",()=>{activePillar=b.dataset.pillar;drawPillars();drawFeed();}));
    }
    function drawFeed(){
      const q=query.trim().toLowerCase();
      const filtered=posts.filter(p=>{
        if(activePillar!=="全部"){
          const ps=p.pillars||[];
          const ts=p.tags||[];
          if(!ps.includes(activePillar)&&!ts.some(t=>t.includes(activePillar)))return false;
        }
        if(!q)return true;
        return [p.title,p.original_title,p.author,p.author_handle,p.summary,p.source_platform,...(p.tags||[]),...(p.pillars||[])].join(" ").toLowerCase().includes(q);
      });
      if(!filtered.length){
        feedArea.innerHTML=`<div class="empty-box">该分类下暂无收录文章，试试切换到「全部」或更换搜索词。</div>`;
        return;
      }
      const [lead,...rest]=filtered;
      const leadBadge=lead.original_language&&lead.original_language!=="zh"?`<span class="pill-badge">译自 ${esc(lead.original_language.toUpperCase())}</span>`:`<span class="pill-badge">中文原文</span>`;
      const chartBadge=lead.image_count?`<span class="pill-badge teal">保留 ${esc(lead.image_count)} 张原图</span>`:"";
      const leadVisual=lead.cover_image?`<div class="lead-visual"><img src="${esc(lead.cover_image)}" alt="${esc(lead.title)}" referrerpolicy="no-referrer" /><span class="lead-visual-cap">原文配图预览 · 点击进入阅读全文</span></div>`:"";
      const leadHtml=`<a class="lead-article" href="./?post=${encodeURIComponent(lead.slug)}"><div class="lead-content"><div><div class="lead-top-meta">${leadBadge}${chartBadge}<span>${esc(lead.published_date)}</span><span>${esc(lead.source_platform)}</span></div><h2 class="lead-title" style="margin-top:14px">${esc(lead.title)}</h2>${lead.original_title?`<p class="lead-orig">${esc(lead.original_title)}</p>`:""}<p class="lead-summary" style="margin-top:14px">${esc(lead.summary)}</p></div><div class="lead-footer"><span>作者：${esc(lead.author)}${lead.author_handle?" ("+esc(lead.author_handle)+")":""}</span><div class="tag-row">${(lead.tags||[]).map(t=>`<span class="tag-chip">${esc(t)}</span>`).join("")}</div></div></div>${leadVisual}</a>`;
      const restHtml=rest.length?`<section class="archive-list">${rest.map(p=>`<a class="archive-row" href="./?post=${encodeURIComponent(p.slug)}"><div class="row-left"><span>${esc(p.published_date)}</span><span>${esc(p.source_platform)}</span>${p.image_count?`<span>${esc(p.image_count)} 张原图</span>`:""}</div><div><h3 class="row-title">${esc(p.title)}</h3><p class="row-summary">${esc(p.summary)}</p><div class="tag-row"><span class="tag-chip">作者：${esc(p.author)}</span>${(p.tags||[]).map(t=>`<span class="tag-chip">${esc(t)}</span>`).join("")}</div></div></a>`).join("")}</section>`:"";
      feedArea.innerHTML=leadHtml+restHtml;
    }
    searchInput.addEventListener("input",e=>{query=e.target.value;drawFeed();});
    drawPillars();
    drawFeed();
  }
  function renderArticle(post){
    document.title=`${post.title} — CCYJIE的笔记本`;
    homeLink.style.display="inline";
    fontBtn.style.display="inline-block";
    const authorHtml=post.author_url?`<a href="${esc(post.author_url)}" target="_blank" rel="noopener noreferrer">${esc(post.author)}${post.author_handle?" ("+esc(post.author_handle)+")":""}</a>`:`${esc(post.author)}${post.author_handle?" ("+esc(post.author_handle)+")":""}`;
    const mirrorHtml=post.mirror_url?`<div class="dossier-field"><span class="dossier-k">官方同步版</span><span class="dossier-v"><a href="${esc(post.mirror_url)}" target="_blank" rel="noopener noreferrer">${esc(post.mirror_url.replace(/^https?:\/\//,""))}</a></span></div>`:"";
    const chartCountText=post.image_count?`已保留全部 ${esc(post.image_count)} 张原文图表`:"保留原文配图";
    app.innerHTML=`<div class="article-shell"><article class="article-col"><div class="crumb-row"><a class="crumb-back" href="./">← 返回 CCYJIE的笔记本</a><span class="pill-badge teal">${chartCountText}</span></div><header><h1 class="article-h1">${esc(post.title)}</h1>${post.subtitle?`<p class="article-sub">${esc(post.subtitle)}</p>`:""}<section class="dossier"><div class="dossier-head"><span>文章出处与溯源档案</span><span>${esc(post.source_platform)}</span></div><div class="dossier-grid"><div class="dossier-field"><span class="dossier-k">原文标题</span><span class="dossier-v">${esc(post.original_title||post.title)}</span></div><div class="dossier-field"><span class="dossier-k">作者</span><span class="dossier-v">${authorHtml}</span></div><div class="dossier-field"><span class="dossier-k">原文发布日期</span><span class="dossier-v">${esc(post.published_date)}</span></div><div class="dossier-field"><span class="dossier-k">收录日期</span><span class="dossier-v">${esc(post.curated_date)}</span></div><div class="dossier-field"><span class="dossier-k">原文链接</span><span class="dossier-v"><a href="${esc(post.original_url)}" target="_blank" rel="noopener noreferrer">${esc(post.original_url.replace(/^https?:\/\//,""))}</a></span></div>${mirrorHtml}</div><div class="dossier-note">正文译为中文便于学习与复盘；所有图表与配图保留原貌未作翻译，点击任意图片可放大查看高清原图。</div></section></header><details class="mobile-toc" id="mobileToc" style="display:none"><summary>文章目录</summary><ul id="mobileTocList"></ul></details><div class="prose" id="articleBody">正在加载正文…</div></article><aside class="toc-col" id="tocCol" style="display:none"><div class="toc-head">文章目录</div><ul class="toc-list" id="tocList"></ul></aside></div>`;
    fetch(`./${post.file}`)
      .then(r=>{if(!r.ok)throw new Error("load failed");return r.text();})
      .then(md=>{
        const body=document.getElementById("articleBody");
        body.innerHTML=window.marked?marked.parse(md):`<pre>${esc(md)}</pre>`;
        body.querySelectorAll("img").forEach(img=>{
          img.loading="lazy";
          img.referrerPolicy="no-referrer";
          const src=img.getAttribute("src");
          const alt=img.getAttribute("alt")||"原文图表";
          const fig=document.createElement("figure");
          fig.className="orig-fig";
          const stage=document.createElement("div");
          stage.className="orig-fig-stage";
          const clone=img.cloneNode(true);
          clone.referrerPolicy="no-referrer";
          stage.appendChild(clone);
          stage.addEventListener("click",()=>openLightbox(src,alt));
          const bar=document.createElement("figcaption");
          bar.className="orig-fig-bar";
          bar.innerHTML=`<span>${esc(alt)}</span><a href="${esc(src)}" target="_blank" rel="noopener noreferrer">查看原图 ↗</a>`;
          fig.appendChild(stage);
          fig.appendChild(bar);
          if(img.parentElement&&img.parentElement.tagName==="P"&&img.parentElement.childNodes.length===1){
            img.parentElement.replaceWith(fig);
          }else{
            img.replaceWith(fig);
          }
        });
        const h2s=Array.from(body.querySelectorAll("h2"));
        if(h2s.length>=3){
          const tocCol=document.getElementById("tocCol");
          const tocList=document.getElementById("tocList");
          const mToc=document.getElementById("mobileToc");
          const mList=document.getElementById("mobileTocList");
          tocCol.style.display="block";
          mToc.style.display="";
          const links=[];
          h2s.forEach((h,i)=>{
            const id=`sec-${i+1}`;
            h.id=id;
            const li=document.createElement("li");
            const a=document.createElement("a");
            a.href=`#${id}`;a.textContent=h.textContent;
            li.appendChild(a);tocList.appendChild(li);links.push(a);
            const mli=document.createElement("li");
            mli.innerHTML=`<a href="#${id}">${esc(h.textContent)}</a>`;
            mList.appendChild(mli);
          });
          function onScroll(){
            const docH=document.documentElement.scrollHeight-window.innerHeight;
            progressFill.style.width=docH>0?Math.min(100,Math.max(0,(window.scrollY/docH)*100))+"%":"0%";
            let cur=0;
            for(let i=0;i<h2s.length;i++){
              if(h2s[i].getBoundingClientRect().top<=130)cur=i;
            }
            links.forEach((a,i)=>a.classList.toggle("active",i===cur));
          }
          window.addEventListener("scroll",onScroll,{passive:true});
          onScroll();
        }
      })
      .catch(()=>{document.getElementById("articleBody").innerHTML=`<div class="empty-box">正文加载失败，请稍后刷新重试。</div>`;});
  }
  fetch("./posts.json")
    .then(r=>r.json())
    .then(posts=>{
      const list=Array.isArray(posts)?posts:[];
      if(postSlug){
        const found=list.find(p=>p.slug===postSlug);
        if(found){renderArticle(found);return;}
      }
      renderHome(list);
    })
    .catch(()=>{app.innerHTML=`<main class="page-wrap"><div class="empty-box">无法加载文章索引（posts.json）。</div></main>`;});
})();
</script>
</body>
</html>
{:/nomarkdown}
