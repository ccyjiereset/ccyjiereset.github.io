---
layout: null
---
{::nomarkdown}
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>CCYJIE的笔记本 · AI 产品 创业 未来 教育</title>
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
<style>
:root{--bg:#faf9f6;--surface:#ffffff;--surface-subtle:#f3f1ec;--text:#1c1b18;--text-secondary:#57534e;--text-muted:#78716c;--border:#e7e5e0;--accent:#1d4ed8;--accent-soft:#eff6ff;--tag-bg:#f1f0eb;--tag-text:#44403c;--shadow:0 1px 3px rgba(28,27,24,.05),0 4px 12px rgba(28,27,24,.03);--font-sans:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Microsoft YaHei","Segoe UI",Roboto,sans-serif;--font-serif:"Songti SC","Noto Serif SC","Source Han Serif SC",Georgia,"Times New Roman",serif;--radius:12px}
[data-theme="dark"]{--bg:#121210;--surface:#1b1a17;--surface-subtle:#24221e;--text:#eceae4;--text-secondary:#b5b0a6;--text-muted:#8a857c;--border:#2e2c27;--accent:#60a5fa;--accent-soft:rgba(96,165,250,.12);--tag-bg:#262420;--tag-text:#d6d3cd;--shadow:0 2px 8px rgba(0,0,0,.35)}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:var(--font-sans);line-height:1.75;-webkit-font-smoothing:antialiased;transition:background .2s ease,color .2s ease}
a{color:var(--accent);text-decoration:none}
a:hover{text-decoration:underline}
.site-header{position:sticky;top:0;z-index:30;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(12px);border-bottom:1px solid var(--border)}
.header-inner{max-width:980px;margin:0 auto;padding:14px 20px;display:flex;align-items:center;justify-content:space-between;gap:16px}
.site-brand{display:flex;align-items:baseline;gap:10px;color:var(--text);text-decoration:none}
.site-brand:hover{text-decoration:none}
.brand-title{font-family:var(--font-serif);font-size:1.2rem;font-weight:700;letter-spacing:.02em}
.brand-sub{font-size:.84rem;color:var(--text-muted)}
.header-actions{display:flex;align-items:center;gap:12px}
.nav-link{font-size:.9rem;color:var(--text-secondary)}
.theme-btn{border:1px solid var(--border);background:var(--surface);color:var(--text);border-radius:999px;padding:6px 12px;font-size:.82rem;cursor:pointer}
.theme-btn:hover{border-color:var(--text-muted)}
.container{max-width:960px;margin:0 auto;padding:36px 20px 72px}
.hero{margin-bottom:30px}
.hero h1{font-family:var(--font-serif);font-size:clamp(1.75rem,3vw,2.35rem);line-height:1.3;margin:0 0 10px;font-weight:700}
.hero p{margin:0;color:var(--text-secondary);max-width:680px;font-size:1rem}
.controls{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:18px}
.search-input{flex:1 1 260px;padding:10px 14px;border-radius:10px;border:1px solid var(--border);background:var(--surface);color:var(--text);font-size:.95rem;outline:none}
.search-input:focus{border-color:var(--accent)}
.tag-bar{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:26px}
.tag-pill{border:1px solid var(--border);background:var(--surface);color:var(--text-secondary);border-radius:999px;padding:4px 12px;font-size:.82rem;cursor:pointer}
.tag-pill:hover{border-color:var(--accent);color:var(--accent)}
.tag-pill.active{background:var(--accent);border-color:var(--accent);color:#fff}
.post-list{display:grid;gap:18px}
.post-card{display:block;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:22px 24px;box-shadow:var(--shadow);color:inherit;transition:transform .15s ease,border-color .15s ease}
.post-card:hover{transform:translateY(-2px);border-color:var(--accent);text-decoration:none}
.post-meta-row{display:flex;flex-wrap:wrap;align-items:center;gap:8px 14px;font-size:.82rem;color:var(--text-muted);margin-bottom:8px}
.badge{display:inline-flex;align-items:center;padding:2px 8px;border-radius:999px;font-size:.75rem;font-weight:500;background:var(--accent-soft);color:var(--accent)}
.post-card h2{font-family:var(--font-serif);font-size:1.32rem;line-height:1.4;margin:0 0 6px;color:var(--text)}
.post-orig-title{font-size:.88rem;color:var(--text-muted);margin:0 0 10px}
.post-summary{margin:0 0 14px;color:var(--text-secondary);font-size:.95rem;line-height:1.65}
.post-tags{display:flex;flex-wrap:wrap;gap:6px}
.tag-chip{font-size:.76rem;padding:2px 9px;border-radius:6px;background:var(--tag-bg);color:var(--tag-text)}
.empty-state{text-align:center;padding:48px 20px;color:var(--text-muted);border:1px dashed var(--border);border-radius:var(--radius)}
.article-layout{max-width:1080px;margin:0 auto;padding:32px 20px 80px;display:grid;grid-template-columns:minmax(0,740px) 240px;gap:44px;justify-content:center;align-items:start}
.article-main{min-width:0}
.back-link{display:inline-flex;align-items:center;gap:6px;font-size:.88rem;color:var(--text-secondary);margin-bottom:20px}
.article-header h1{font-family:var(--font-serif);font-size:clamp(1.7rem,3.2vw,2.3rem);line-height:1.32;margin:0 0 8px}
.article-subtitle{font-size:1.02rem;color:var(--text-secondary);margin:0 0 20px}
.provenance-card{background:var(--surface);border:1px solid var(--border);border-left:3px solid var(--accent);border-radius:10px;padding:16px 18px;margin:0 0 30px;font-size:.88rem}
.provenance-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:8px 18px}
.provenance-item{display:flex;flex-direction:column;gap:2px}
.provenance-label{font-size:.75rem;text-transform:uppercase;letter-spacing:.04em;color:var(--text-muted)}
.provenance-value{color:var(--text);word-break:break-word}
.provenance-note{margin-top:12px;padding-top:10px;border-top:1px solid var(--border);color:var(--text-secondary);font-size:.83rem}
.article-body{font-size:1.04rem;line-height:1.88;color:var(--text)}
.article-body p{margin:0 0 1.25em}
.article-body h2{font-family:var(--font-serif);font-size:1.42rem;line-height:1.38;margin:2.2em 0 .75em;padding-bottom:8px;border-bottom:1px solid var(--border);scroll-margin-top:84px}
.article-body h3{font-family:var(--font-serif);font-size:1.18rem;margin:1.6em 0 .6em}
.article-body ul,.article-body ol{margin:0 0 1.3em;padding-left:1.5em}
.article-body li{margin-bottom:.45em}
.article-body blockquote{margin:1.4em 0;padding:12px 18px;background:var(--surface-subtle);border-left:3px solid var(--accent);border-radius:0 8px 8px 0;color:var(--text-secondary)}
.article-body blockquote p:last-child{margin-bottom:0}
.article-body figure,.orig-figure{margin:1.8em 0;padding:12px;background:var(--surface);border:1px solid var(--border);border-radius:10px;text-align:center}
.article-body img{display:block;max-width:100%;height:auto;margin:0 auto;border-radius:6px}
.article-body figcaption{margin-top:10px;font-size:.83rem;color:var(--text-muted);line-height:1.5;text-align:left}
.toc-sidebar{position:sticky;top:82px;max-height:calc(100vh - 104px);overflow-y:auto;padding-left:16px;border-left:1px solid var(--border);font-size:.82rem}
.toc-title{font-weight:600;color:var(--text);margin:0 0 10px;font-size:.84rem}
.toc-list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:6px}
.toc-list a{color:var(--text-muted);line-height:1.45;display:block}
.toc-list a:hover{color:var(--accent);text-decoration:none}
.site-footer{border-top:1px solid var(--border);padding:24px 20px;text-align:center;font-size:.84rem;color:var(--text-muted)}
@media (max-width:980px){.article-layout{grid-template-columns:minmax(0,1fr)}.toc-sidebar{display:none}}
@media (max-width:600px){.header-inner{padding:12px 16px}.brand-sub{display:none}.container,.article-layout{padding:24px 16px 56px}.post-card{padding:18px}}
</style>
</head>
<body>
<header class="site-header">
  <div class="header-inner">
    <a class="site-brand" href="./">
      <span class="brand-title">CCYJIE的笔记本</span>
      <span class="brand-sub">AI 产品 创业 未来 教育</span>
    </a>
    <div class="header-actions">
      <a class="nav-link" id="homeNav" href="./" style="display:none">全部文章</a>
      <button class="theme-btn" id="themeToggle" type="button" aria-label="切换深浅色主题">深色模式</button>
    </div>
  </div>
</header>
<div id="app"></div>
<footer class="site-footer">
  <span>CCYJIE的笔记本 · AI 产品 创业 未来 教育</span>
</footer>
<script>
(function(){
  const root=document.documentElement;
  const toggle=document.getElementById("themeToggle");
  const saved=localStorage.getItem("theme");
  const prefersDark=window.matchMedia("(prefers-color-scheme: dark)").matches;
  function applyTheme(t){
    root.setAttribute("data-theme",t);
    toggle.textContent=t==="dark"?"浅色模式":"深色模式";
    localStorage.setItem("theme",t);
  }
  applyTheme(saved||(prefersDark?"dark":"light"));
  toggle.addEventListener("click",()=>applyTheme(root.getAttribute("data-theme")==="dark"?"light":"dark"));
  function esc(s){return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");}
  const app=document.getElementById("app");
  const homeNav=document.getElementById("homeNav");
  const params=new URLSearchParams(window.location.search);
  const postSlug=params.get("post");
  function renderHome(posts){
    document.title="CCYJIE的笔记本 · AI 产品 创业 未来 教育";
    homeNav.style.display="none";
    app.innerHTML=`<main class="container"><section class="hero"><h1>值得反复回看的内容</h1><p>收录有触动、值得深入学习与沉淀的中外文文章。外文内容译为中文便于精读，图表与配图保留原貌，完整记录作者与出处以便随时溯源。</p></section><div class="controls"><input id="searchInput" class="search-input" type="search" placeholder="搜索标题、作者、关键词或标签…" aria-label="搜索文章" /></div><div class="tag-bar" id="tagBar"></div><section class="post-list" id="postList"></section></main>`;
    let activeTag="全部",query="";
    const tagBar=document.getElementById("tagBar");
    const postList=document.getElementById("postList");
    const searchInput=document.getElementById("searchInput");
    function drawTags(){
      const set=new Set(["全部"]);
      posts.forEach(p=>(p.tags||[]).forEach(t=>set.add(t)));
      tagBar.innerHTML=Array.from(set).map(t=>`<button class="tag-pill ${t===activeTag?"active":""}" data-tag="${esc(t)}" type="button">${esc(t)}</button>`).join("");
      tagBar.querySelectorAll(".tag-pill").forEach(b=>b.addEventListener("click",()=>{activeTag=b.dataset.tag;drawTags();drawPosts();}));
    }
    function drawPosts(){
      const q=query.trim().toLowerCase();
      const list=posts.filter(p=>{
        if(activeTag!=="全部"&&!(p.tags||[]).includes(activeTag))return false;
        if(!q)return true;
        return [p.title,p.original_title,p.author,p.author_handle,p.summary,p.source_platform,...(p.tags||[])].join(" ").toLowerCase().includes(q);
      });
      if(!list.length){postList.innerHTML=`<div class="empty-state">没有找到匹配的文章，试试更换关键词或标签。</div>`;return;}
      postList.innerHTML=list.map(p=>{
        const badge=p.original_language&&p.original_language!=="zh"?`<span class="badge">译自 ${esc(p.original_language.toUpperCase())}</span>`:`<span class="badge">中文原文</span>`;
        const orig=p.original_title&&p.original_title!==p.title?`<p class="post-orig-title">原文：${esc(p.original_title)}</p>`:"";
        const tags=(p.tags||[]).map(t=>`<span class="tag-chip">${esc(t)}</span>`).join("");
        return `<a class="post-card" href="./?post=${encodeURIComponent(p.slug)}"><div class="post-meta-row">${badge}<span>作者：${esc(p.author)}${p.author_handle?" ("+esc(p.author_handle)+")":""}</span><span>原文发布：${esc(p.published_date)}</span><span>来源：${esc(p.source_platform)}</span></div><h2>${esc(p.title)}</h2>${orig}<p class="post-summary">${esc(p.summary)}</p><div class="post-tags">${tags}</div></a>`;
      }).join("");
    }
    searchInput.addEventListener("input",e=>{query=e.target.value;drawPosts();});
    drawTags();
    drawPosts();
  }
  function renderArticle(post){
    document.title=`${post.title} · CCYJIE的笔记本`;
    homeNav.style.display="inline";
    const authorHtml=post.author_url?`<a href="${esc(post.author_url)}" target="_blank" rel="noopener noreferrer">${esc(post.author)}${post.author_handle?" ("+esc(post.author_handle)+")":""}</a>`:`${esc(post.author)}${post.author_handle?" ("+esc(post.author_handle)+")":""}`;
    const mirrorRow=post.mirror_url?`<div class="provenance-item"><span class="provenance-label">官方同步链接</span><span class="provenance-value"><a href="${esc(post.mirror_url)}" target="_blank" rel="noopener noreferrer">${esc(post.mirror_url.replace(/^https?:\/\//,""))}</a></span></div>`:"";
    const noteText=post.original_language&&post.original_language!=="zh"?"本文据原作者外文全文译为中文，供个人学习与复盘使用；文中全部原始图表与配图保留原貌未作翻译，点击图片可在新标签页查看原图。":"本文保留中文原文与原始图表，完整记录作者与出处信息以便后续溯源。";
    app.innerHTML=`<div class="article-layout"><article class="article-main"><a class="back-link" href="./">← 返回文章列表</a><header class="article-header"><h1>${esc(post.title)}</h1>${post.subtitle?`<p class="article-subtitle">${esc(post.subtitle)}</p>`:""}<section class="provenance-card"><div class="provenance-grid"><div class="provenance-item"><span class="provenance-label">原文标题</span><span class="provenance-value">${esc(post.original_title||post.title)}</span></div><div class="provenance-item"><span class="provenance-label">作者</span><span class="provenance-value">${authorHtml}</span></div><div class="provenance-item"><span class="provenance-label">原文发布日期</span><span class="provenance-value">${esc(post.published_date)}</span></div><div class="provenance-item"><span class="provenance-label">收录日期</span><span class="provenance-value">${esc(post.curated_date)}</span></div><div class="provenance-item"><span class="provenance-label">原文来源（${esc(post.source_platform)}）</span><span class="provenance-value"><a href="${esc(post.original_url)}" target="_blank" rel="noopener noreferrer">${esc(post.original_url.replace(/^https?:\/\//,""))}</a></span></div>${mirrorRow}</div><div class="provenance-note"><strong>说明：</strong>${noteText}</div></section></header><div class="article-body" id="articleBody">正在加载文章内容…</div></article><aside class="toc-sidebar" id="tocSidebar" style="display:none"><div class="toc-title">目录</div><ul class="toc-list" id="tocList"></ul></aside></div>`;
    fetch(`./${post.file}`)
      .then(r=>{if(!r.ok)throw new Error("load failed");return r.text();})
      .then(md=>{
        const body=document.getElementById("articleBody");
        body.innerHTML=window.marked?marked.parse(md):`<pre>${esc(md)}</pre>`;
        const h2s=body.querySelectorAll("h2");
        if(h2s.length>=3){
          const tocList=document.getElementById("tocList");
          const tocSidebar=document.getElementById("tocSidebar");
          tocSidebar.style.display="block";
          h2s.forEach((h,i)=>{
            const id=`sec-${i+1}`;
            h.id=id;
            const li=document.createElement("li");
            li.innerHTML=`<a href="#${id}">${esc(h.textContent)}</a>`;
            tocList.appendChild(li);
          });
        }
        body.querySelectorAll("img").forEach(img=>{
          img.loading="lazy";
          if(img.parentElement&&img.parentElement.tagName==="P"&&img.parentElement.childNodes.length===1){
            const fig=document.createElement("figure");
            fig.className="orig-figure";
            const a=document.createElement("a");
            a.href=img.src;a.target="_blank";a.rel="noopener noreferrer";
            const clone=img.cloneNode(true);
            a.appendChild(clone);
            fig.appendChild(a);
            if(img.alt){
              const cap=document.createElement("figcaption");
              cap.textContent=img.alt;
              fig.appendChild(cap);
            }
            img.parentElement.replaceWith(fig);
          }
        });
      })
      .catch(()=>{document.getElementById("articleBody").innerHTML=`<div class="empty-state">文章正文加载失败，请稍后刷新重试。</div>`;});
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
    .catch(()=>{app.innerHTML=`<main class="container"><div class="empty-state">无法加载文章索引（posts.json）。</div></main>`;});
})();
</script>
</body>
</html>
{:/nomarkdown}
