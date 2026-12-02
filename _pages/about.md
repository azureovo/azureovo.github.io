---
permalink: /
title: "Qing'an Zhang | 张清安"
excerpt: "About Me"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<style>
.masthead{display:none !important;}
.jm-page{max-width:960px;margin:0 auto;padding:0 18px 40px;font-family:'Inter','Noto Sans SC',system-ui,sans-serif;}
/* nav */
.jm-nav{position:sticky;top:0;z-index:60;background:rgba(255,255,255,.88);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid #eceef5;}
.jm-nav .inner{max-width:960px;margin:0 auto;display:flex;gap:4px;flex-wrap:wrap;padding:9px 18px;}
.jm-nav a{color:#5b6072;text-decoration:none;padding:6px 12px;border-radius:9px;font-weight:600;font-size:.9rem;transition:.18s;}
.jm-nav a:hover{background:#eef0ff;color:#4f46e5;}
/* profile */
.jm-profile{display:flex;gap:34px;align-items:flex-start;margin:44px 0 8px;flex-wrap:wrap;}
.jm-profile .txt{flex:1;min-width:280px;}
.jm-profile h1{font-size:2.4rem;font-weight:800;margin:0 0 6px;letter-spacing:-.02em;color:#161922;line-height:1.1;}
.jm-profile h1 .en{font-size:.95rem;font-weight:600;color:#8a90a2;letter-spacing:.06em;margin-left:10px;}
.jm-profile h3{font-size:1.06rem;font-weight:600;color:#4f46e5;margin:0 0 14px;}
.jm-profile .addr{color:#5b6072;line-height:1.75;margin:0 0 14px;font-size:.95rem;}
.jm-profile .addr a{color:#4f46e5;}
.jm-social{display:flex;flex-wrap:wrap;gap:8px;}
.jm-social a{display:inline-flex;align-items:center;gap:6px;padding:6px 14px;border:1px solid #e2e5f0;border-radius:999px;color:#4f46e5;text-decoration:none;font-size:.88rem;font-weight:600;background:#fff;transition:.2s;}
.jm-social a:hover{background:#4f46e5;color:#fff;border-color:#4f46e5;transform:translateY(-1px);box-shadow:0 8px 18px rgba(99,102,241,.22);}
.jm-photo img{width:200px;max-width:42vw;border-radius:16px;box-shadow:0 12px 34px rgba(60,70,120,.2);display:block;}
/* sections */
.jm-sec{margin-top:46px;scroll-margin-top:64px;}
.jm-sec>h2{font-size:1.42rem;font-weight:800;color:#161922;margin:0 0 18px;padding-bottom:9px;border-bottom:2px solid #eef0ff;letter-spacing:-.01em;}
.jm-sec>h2 .em{font-size:1.08em;margin-right:5px;}
/* bio */
.jm-bio p{line-height:1.85;color:#2b3040;margin:0 0 13px;text-align:justify;}
.jm-bio a{color:#4f46e5;}
.jm-notice{background:linear-gradient(135deg,#f5f3ff,#eef2ff);border-left:4px solid #6366f1;border-radius:10px;padding:14px 18px;margin-top:16px;color:#4338ca;font-weight:600;box-shadow:0 2px 10px rgba(99,102,241,.08);}
/* news */
.jm-news{list-style:none;margin:0;padding:0;}
.jm-news li{padding:10px 0;border-bottom:1px dashed #eceef5;line-height:1.6;color:#2b3040;font-size:.96rem;}
.jm-news li:last-child{border-bottom:none;}
.jm-date{display:inline-block;min-width:66px;color:#8a90a2;font-weight:700;font-size:.84rem;font-family:'JetBrains Mono',monospace;}
.jm-badge{display:inline-block;padding:1px 9px;border-radius:999px;font-size:.76rem;font-weight:700;color:#fff;background:linear-gradient(135deg,#8b5cf6,#6d28d9);vertical-align:middle;margin-left:2px;}
.jm-badge.hl{background:linear-gradient(135deg,#f59e0b,#d97706);}
/* publications */
.jm-pub{width:100%;border-collapse:collapse;}
.jm-pub td{padding:16px 0;border-bottom:1px solid #f1f2f8;vertical-align:top;}
.jm-pub tr:last-child td{border-bottom:none;}
.jm-pub td.thumb{width:26%;padding-right:22px;}
.jm-pub .pub-thumb{background:#f6f7fb;border:1px solid #ecebf5;border-radius:10px;overflow:hidden;}
.jm-pub .pub-thumb img{width:100%;display:block;}
.jm-pub td.info{width:74%;}
.jm-pub .ptitle{font-size:1.04rem;font-weight:700;color:#161922;margin:0 0 6px;line-height:1.45;}
.jm-pub .ptitle a{color:#161922;text-decoration:none;}
.jm-pub .ptitle a:hover{color:#4f46e5;}
.jm-pub .pauthors{color:#4b5165;font-size:.9rem;margin:0 0 6px;line-height:1.55;}
.jm-pub .pvenue{color:#6b7280;font-size:.9rem;margin:0 0 9px;}
.jm-pub .pvenue em{color:#4f46e5;font-style:italic;font-weight:600;}
.jm-pub .plinks a{display:inline-block;margin:0 6px 4px 0;font-size:.84rem;color:#4f46e5;text-decoration:none;border:1px solid #e2e5f0;border-radius:7px;padding:3px 11px;transition:.15s;}
.jm-pub .plinks a:hover{background:#eef0ff;}
.jm-me{font-weight:800;text-decoration:underline;text-underline-offset:3px;}
/* edu / exp */
.jm-row{display:flex;gap:16px;padding:13px 0;border-bottom:1px dashed #eceef5;align-items:flex-start;}
.jm-row:last-child{border-bottom:none;}
.jm-logo{flex:0 0 52px;width:52px;height:52px;display:flex;align-items:center;justify-content:center;background:#fff;border:1px solid #ecebf5;border-radius:11px;}
.jm-logo img{max-width:38px;max-height:38px;object-fit:contain;}
.jm-row .body{flex:1;min-width:0;}
.jm-row .t1{font-weight:700;color:#161922;font-size:1rem;}
.jm-row .t2{color:#4f46e5;font-size:.92rem;font-weight:600;}
.jm-row .t3{color:#8a90a2;font-size:.85rem;margin-top:3px;}
.jm-row .right{flex:0 0 auto;color:#8a90a2;font-size:.84rem;font-weight:600;text-align:right;padding-top:2px;}
.jm-attach{margin-top:14px;font-size:.86rem;color:#8a90a2;}
.jm-attach a{color:#4f46e5;text-decoration:none;margin-right:14px;}
.jm-attach a:hover{text-decoration:underline;}
/* footer */
.jm-footer{text-align:center;color:#a5abbd;font-size:.8rem;margin-top:52px;padding-top:18px;border-top:1px solid #f0f1f7;}
@media(max-width:640px){
  .jm-profile{flex-direction:column-reverse;align-items:center;text-align:center;}
  .jm-social{justify-content:center;}
  .jm-profile h1{font-size:2rem;}
  .jm-photo img{width:160px;}
  .jm-pub td.thumb{width:34%;padding-right:14px;}
  .jm-pub td.info{width:66%;}
}
</style>

<nav class="jm-nav"><div class="inner">
  <a href="#bio">Biography</a>
  <a href="#news">News</a>
  <a href="#pub">Publications</a>
  <a href="#edu">Education</a>
  <a href="#exp">Experience</a>
</div></nav>

<div class="jm-page">

  <!-- ===== Profile ===== -->
  <section class="jm-profile">
    <div class="txt">
      <h1>张清安<span class="en">Qing'an Zhang</span></h1>
      <h3>计算机技术 · 硕士研究生 @ 中山大学</h3>
      <p class="addr">
        中山大学计算机学院 · <a href="https://www.sysu-imsl.com/index.html">智能与多媒体科学实验室（IMSL）</a><br>
        导师：<a href="https://cse.sysu.edu.cn/teacher/GaoChengying">高成英</a> 老师<br>
        广州 / 深圳 · 中国<br>
        Email: <u><code>zhangqan[at]mail2.sysu.edu.cn</code></u>
      </p>
      <div class="jm-social">
        <a href="mailto:zhangqan@mail2.sysu.edu.cn"><i class="fas fa-envelope"></i> Email</a>
        <a href="https://github.com/azureovo" target="_blank"><i class="fab fa-github"></i> GitHub</a>
        <a href="/cv/"><i class="fas fa-file-lines"></i> CV</a>
        <a href="/3dscene/"><span style="font-size:1.05em;">🎮</span> 3DGS</a>
      </div>
    </div>
    <div class="jm-photo"><img src="/images/profile.png" alt="张清安"></div>
  </section>

  <!-- ===== Biography ===== -->
  <section class="jm-sec" id="bio">
    <h2><span class="em">👤</span>Biography</h2>
    <div class="jm-bio">
      <p>我是<a href="https://cse.sysu.edu.cn/">中山大学计算机学院</a>2027 届硕士研究生，在<a href="https://www.sysu-imsl.com/index.html">智能与多媒体科学实验室</a>学习，受<a href="https://cse.sysu.edu.cn/teacher/GaoChengying">高成英</a>老师指导；本科毕业于<a href="https://sise.uestc.edu.cn/">电子科技大学信息与软件工程学院</a>，期间受<a href="https://sise.uestc.edu.cn/info/1036/5685.htm">姚远哲</a>老师悉心帮助。</p>
      <p>我的研究兴趣聚焦于 <b>非受控极端场景物体三维重建</b> 与 <b>多模态幻觉缓解</b> 等 3D 优化方向，同时拥有丰富的产品与算法实践经验，热爱把前沿研究落到真实的产品中 🚀。</p>
      <div class="jm-notice">📌 预计 2027 年 6 月毕业，目前正在积极寻找工作机会，欢迎来信交流！</div>
    </div>
  </section>

  <!-- ===== News ===== -->
  <section class="jm-sec" id="news">
    <h2><span class="em">📢</span>News</h2>
    <ul class="jm-news">
      <li><span class="jm-date">2026.12</span> 论文 <b>LifeGS</b> 被 <b>AAAI 2027</b> 接收为 <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.06</span> 论文 <b>HERO</b> 被 <b>ECCV 2026</b> 接收为 <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.04</span> 论文 <b>IR-HGP</b> 被 <b>CVPR 2026</b> 接收为 <span class="jm-badge hl">Highlight</span></li>
    </ul>
  </section>

  <!-- ===== Publications ===== -->
  <section class="jm-sec" id="pub">
    <h2><span class="em">📑</span>Publications</h2>
    <table class="jm-pub">
      <tr>
        <td class="thumb"><div class="pub-thumb"><img src="/images/lifegs.png" alt="LifeGS"></div></td>
        <td class="info">
          <p class="ptitle">LifeGS: Commit-Consistent Verification of Structural Updates for Few-Shot Gaussian Splatting</p>
          <p class="pauthors"><span class="jm-me">Qing'an Zhang</span>, Wensheng Li, Xiongfeng Yang, Chengying Gao</p>
          <p class="pvenue"><em>AAAI 2027</em> · CCF-A · <span class="jm-badge">Poster</span></p>
        </td>
      </tr>
      <tr>
        <td class="thumb"><div class="pub-thumb"><img src="/images/HPC.png" alt="IR-HGP"></div></td>
        <td class="info">
          <p class="ptitle"><a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_IR-HGP_Physically-Aware_Gaussian_Inverse_Rendering_for_High-Illumination_Scenes_via_Generative_CVPR_2026_paper.pdf">IR-HGP: Physically-Aware Gaussian Inverse Rendering for High-Illumination Scenes via Generative Priors</a></p>
          <p class="pauthors"><span class="jm-me">Qing'an Zhang</span>, Wensheng Li, Chengying Gao</p>
          <p class="pvenue"><em>CVPR 2026</em> · CCF-A · <span class="jm-badge hl">Highlight</span></p>
          <p class="plinks"><a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_IR-HGP_Physically-Aware_Gaussian_Inverse_Rendering_for_High-Illumination_Scenes_via_Generative_CVPR_2026_paper.pdf">PDF</a></p>
        </td>
      </tr>
      <tr>
        <td class="thumb"><div class="pub-thumb"><img src="/images/systemmmmmm.png" alt="HERO"></div></td>
        <td class="info">
          <p class="ptitle"><a href="https://link.springer.com/chapter/10.1007/978-3-032-37624-4_25">HERO: Enhancing Multimodal Faithfulness via Dynamic Entropy-Aware Reinforcement Learning</a></p>
          <p class="pauthors">Xiongfeng Yang, <span class="jm-me">Qing'an Zhang</span>, Yuheng Zhang, Kun-Yu Lin, Jian-Fang Hu, Dongmei Jiang, Wei-Shi Zheng</p>
          <p class="pvenue"><em>ECCV 2026</em> · CCF-B · <span class="jm-badge">Poster</span></p>
          <p class="plinks"><a href="https://link.springer.com/chapter/10.1007/978-3-032-37624-4_25">PDF</a></p>
        </td>
      </tr>
    </table>
  </section>

  <!-- ===== Education ===== -->
  <section class="jm-sec" id="edu">
    <h2><span class="em">🎓</span>Education</h2>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/中山大学-logo-2048px.png" alt="中山大学"></div>
      <div class="body">
        <div class="t1">中山大学 (SYSU)</div>
        <div class="t2">计算机技术 · 硕士研究生</div>
        <div class="t3">保研入学 · 本科成绩 91.05，专业排名 5/121</div>
      </div>
      <div class="right">2024 – 2027</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/电子科技大学-logo-2048px.png" alt="电子科技大学"></div>
      <div class="body">
        <div class="t1">电子科技大学 (UESTC)</div>
        <div class="t2">软件工程 · 工学学士</div>
        <div class="t3">信息与软件工程学院</div>
      </div>
      <div class="right">2019 – 2024</div>
    </div>
    <div class="jm-attach">
      📎 <a href="/files/成绩单.pdf" target="_blank">成绩单</a>
      <a href="/files/四六级成绩.pdf" target="_blank">四六级</a>
      <a href="/files/比赛获奖.pdf" target="_blank">比赛获奖</a>
      <a href="/files/其他获奖及证书.pdf" target="_blank">部分荣誉</a>
    </div>
  </section>

  <!-- ===== Experience ===== -->
  <section class="jm-sec" id="exp">
    <h2><span class="em">💼</span>Experience</h2>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/bytedance.png" alt="字节跳动"></div>
      <div class="body"><div class="t1">字节 · 抖音</div><div class="t2">AI 产品</div></div>
      <div class="right">2026.06 – 2026.09</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/tencent.png" alt="腾讯"></div>
      <div class="body"><div class="t1">腾讯 IEG · 技术中台 · 服务拓展组</div><div class="t2">技术产品</div></div>
      <div class="right">2026.02 – 2026.04</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/mhylogo.png" alt="米哈游"></div>
      <div class="body"><div class="t1">米哈游 · 在研游戏 · 功能研究组</div><div class="t2">AI 算法</div></div>
      <div class="right">2025.06 – 2025.12</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/航天科工logo.png" alt="四川航天技术研究院"></div>
      <div class="body"><div class="t1">四川航天技术研究院 (CASIC)</div><div class="t2">应用工程师</div></div>
      <div class="right">2023.05 – 2023.07</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/天空logo黑色.png" alt="数字天空"></div>
      <div class="body"><div class="t1">数字天空 (Digital Sky)</div><div class="t2">游戏产策</div></div>
      <div class="right">2021.09 – 2021.11</div>
    </div>
  </section>

  <div class="jm-footer">© 2026 张清安 · 广州 &amp; 深圳 · Made with ❤️</div>
</div>

<!-- ========== Back-to-top ========== -->
<button class="back-to-top" id="backToTop" onclick="window.scrollTo({top:0,behavior:'smooth'})">
  <i class="fas fa-arrow-up"></i>
</button>
<script>
const btn = document.getElementById('backToTop');
window.addEventListener('scroll', () => { if (btn) btn.classList.toggle('visible', window.scrollY > 400); });
</script>

<!-- ========== Publication Image Lightbox — bubble popover (JS-injected) ========== -->
<script>
document.addEventListener('DOMContentLoaded', function () {
  var css = document.createElement('style');
  css.textContent = [
    '.pub-thumb img{cursor:zoom-in;}',
    '.lb-ov{display:none;position:fixed;inset:0;z-index:2147483000;}',
    '.lb-ov.show{display:block;}',
    '.lb-pop{position:fixed;z-index:2147483001;box-sizing:border-box;padding:8px;',
    'background:#fff;border:1px solid rgba(0,0,0,0.06);border-radius:14px;',
    'box-shadow:0 12px 40px rgba(15,20,40,0.22);pointer-events:none;',
    'opacity:0;transform:scale(0.9);transform-origin:center center;',
    'transition:opacity .16s ease,transform .2s cubic-bezier(.34,1.56,.64,1);}',
    '.lb-pop.show{opacity:1;transform:scale(1);pointer-events:auto;}',
    '.lb-pop img{display:block;border-radius:8px;}',
    '.lb-arrow{position:fixed;z-index:2147483001;width:0;height:0;pointer-events:none;opacity:0;transition:opacity .16s;}',
    '.lb-arrow.show{opacity:1;}',
    '.lb-arrow.up{border-left:9px solid transparent;border-right:9px solid transparent;border-bottom:9px solid #fff;}',
    '.lb-arrow.down{border-left:9px solid transparent;border-right:9px solid transparent;border-top:9px solid #fff;}',
    '.lb-x{position:absolute;top:-10px;right:-10px;width:26px;height:26px;border-radius:50%;',
    'background:#313164;color:#fff;border:none;cursor:pointer;font-size:16px;line-height:1;',
    'display:flex;align-items:center;justify-content:center;box-shadow:0 2px 8px rgba(0,0,0,0.25);}',
    '.lb-x:hover{background:#4b4b8a;}'
  ].join('');
  document.head.appendChild(css);

  var ov = document.createElement('div');
  ov.className = 'lb-ov';
  document.body.appendChild(ov);
  var pop = document.createElement('div');
  pop.className = 'lb-pop';
  pop.innerHTML = '<button class="lb-x" aria-label="\u5173\u95ed">&times;</button><img alt="\u8bba\u6587\u5c01\u9762\u653e\u5927\u56fe">';
  document.body.appendChild(pop);
  var im = pop.querySelector('img');
  var xbtn = pop.querySelector('.lb-x');
  var ar = document.createElement('div');
  ar.className = 'lb-arrow';
  document.body.appendChild(ar);

  function open(thumb) {
    var r = thumb.getBoundingClientRect();
    if (!r.width) return;
    var vw = window.innerWidth, vh = window.innerHeight;
    var nw = thumb.naturalWidth || 4, nh = thumb.naturalHeight || 3;
    var pad = 8, as = 9;
    var iw = Math.min(vw * 0.62, 520);
    var ih = iw * nh / nw;
    if (ih > vh * 0.64) { ih = vh * 0.64; iw = ih * nw / nh; }
    var bw = iw + pad * 2, bh = ih + pad * 2;
    im.src = thumb.src;
    im.style.width = iw + 'px'; im.style.height = ih + 'px';
    pop.style.width = bw + 'px';
    var cx = r.left + r.width / 2;
    var left = Math.max(8, Math.min(cx - bw / 2, vw - bw - 8));
    var above = (r.top - bh - as) >= 8;
    var top = above ? (r.top - bh - as) : (r.bottom + as);
    if (top + bh > vh - 8) top = Math.max(8, vh - bh - 8);
    var ax = Math.max(left + 14, Math.min(cx, left + bw - 14));
    ar.className = 'lb-arrow show ' + (above ? 'down' : 'up');
    ar.style.left = (ax - 9) + 'px';
    ar.style.top = (above ? (top + bh - 1) : (top - as + 1)) + 'px';
    pop.style.left = left + 'px'; pop.style.top = top + 'px';
    ov.classList.add('show'); pop.classList.add('show');
  }
  function close() { ov.classList.remove('show'); pop.classList.remove('show'); ar.classList.remove('show'); }

  document.querySelectorAll('.pub-thumb img').forEach(function (thumb) {
    thumb.addEventListener('click', function (e) { e.preventDefault(); e.stopPropagation(); open(thumb); }, true);
  });
  ov.addEventListener('click', close);
  xbtn.addEventListener('click', function (e) { e.stopPropagation(); close(); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') close(); });
  window.addEventListener('resize', close);
});
</script>
