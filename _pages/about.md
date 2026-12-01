---
permalink: /
title: "hello，我是Z7A"
excerpt: "About Me"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<!-- ========== HERO PROFILE CARD ========== -->
<div class="hero-profile">
  
  <div class="hero-avatar">
    <img src="/images/profile.png" alt="张清安">
  </div>

  <div class="hero-info">
    <h1 class="hero-name">
      张清安
      <span class="hero-name-en">Qing'an Zhang</span>
    </h1>
    
    <p class="hero-tagline"></p>

    <div class="hero-meta">
      {% comment %}
      <a href="/gallery/" class="hero-meta-item" title="快速浏览我">
        <i class="fas fa-map-marker-alt"></i> 广州 & 深圳
      </a>
      <a href="/books/" class="hero-meta-item"><span class="tag-icon" style="margin-right:4px;">📖</span>阅读</a>
      <a href="/town/" class="hero-meta-item"><span class="tag-icon" style="margin-right:4px;">🏝️</span>小岛</a>
      {% endcomment %}
      <a href="mailto:zhangqan@mail2.sysu.edu.cn" class="hero-meta-item hero-meta-icon" title="Email">
        <i class="fas fa-envelope"></i>
      </a>
      <a href="https://github.com/azureovo" class="hero-meta-item hero-meta-icon" target="_blank" title="GitHub">
        <i class="fab fa-github"></i>
      </a>
    </div>

    <div class="hero-bio">
      <p>
        我是<a href="https://cse.sysu.edu.cn/">中山大学计算机学院</a>2027应届硕士生。我在<a href="https://sise.uestc.edu.cn/">电子科技大学信软学院</a>完成了本科学业。<br><span class="hero-bio-label">算法：</span>我的研究兴趣主要集中在非受控极端场景物体三维重建、多模态幻觉缓解等方向。<br><span class="hero-bio-label">产品：</span>我同时有丰富的产品从事经验且热爱产品岗职，目前正在寻找AI产品相关岗位。
      </p>
    </div>

  </div>
</div>

<!-- ========== NEWS ========== -->
<div class="section-heading" id="news">
  <span class="icon">🔥</span> 最新动态
</div>

<ul class="news-timeline">
  <li>
    <span class="news-date">2026.12</span>
    🎉 论文 <strong>LifeGS</strong> 被 <strong>AAAI 2027</strong> 接收为 <span style="background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;padding:2px 8px;border-radius:4px;font-weight:700;font-size:0.85em;">Poster</span> ！
  </li>
  <li>
    <span class="news-date">2026.06</span>
    🎉 论文 <strong>HERO</strong> 被 <strong>ECCV 2026</strong> 接收为 <span style="background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;padding:2px 8px;border-radius:4px;font-weight:700;font-size:0.85em;">Poster</span> ！
  </li>
  <li>
    <span class="news-date">2026.06</span>
    预计进入<a href="https://www.bytedance.com/zh/">字节抖音</a>！
  </li>
  <li>
    <span class="news-date">2026.04</span>
    🎉 论文 <strong>IR-HGP</strong> 被 <strong>CVPR 2026</strong> 接收为 <span style="background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;padding:2px 8px;border-radius:4px;font-weight:700;font-size:0.85em;">Highlight</span> ！
  </li>
  <li>
    <span class="news-date">2026.02</span>
    进入<a href="https://ieg.tencent.com/2023/index.html">腾讯IEG</a>，开始技术产品工作！
  </li>
  <li>
    <span class="news-date">2025.12</span>
    给<a href="https://www.yuanshen.com/#/">米哈游</a>外包AI算法半年了！
  </li>
</ul>

<div class="section-separator"></div>

<!-- ========== PUBLICATIONS ========== -->
<div class="section-heading" id="publications">
  <span class="icon">📝</span> 学术论文
</div>

{% for post in site.publications reversed %}
  {% include archive-publication.html %}
{% endfor %}

<div style="clear:both;"></div>

<div class="section-separator"></div>

<!-- ========== EDUCATION ========== -->
<div class="section-heading" id="education">
  <span class="icon">🎓</span> 教育背景
</div>

{% include education-item.html
   logo="/images/中山大学-logo-2048px.png"
   institution="中山大学 (SYSU)"
   title="计算机技术 · 硕士"
   date="预计2027年毕业"
%}

{% include education-item.html
   logo="/images/电子科技大学-logo-2048px.png"
   institution="电子科技大学 (UESTC)"
   title="软件工程 · 学士"
   date="2024年毕业"
%}

<div class="section-separator"></div>

<!-- ========== EXPERIENCE ========== -->
<div class="section-heading" id="experience">
  <span class="icon">💼</span> 工作经历
</div>



{% include experience-item.html
   logo="/images/bytedance.png"
   role="AI产品"
   company="字节 · 抖音"
   date="2026.06 - 至今"
%}

{% include experience-item.html
   logo="/images/tencent.png"
   role="技术产品"
   company="腾讯IEG · 技术中台 · 服务拓展组"
   date="2026.02 - 2026.04"
%}

{% include experience-item.html
   logo="/images/mhylogo.png"
   role="AI算法"
   company="米哈游 · 在研游戏 · 功能研究组"
   date="2025.06 - 2025.12"
%}

{% include experience-item.html
   logo="/images/航天科工logo.png"
   role="应用研究工程师"
   company="四川航天技术研究院 (CASIC)"
   date="2023.05 - 2023.07"
%}

{% include experience-item.html
   logo="/images/天空logo黑色.png"
   role="游戏产策"
   company="数字天空 (Digital Sky)"
   date="2021.09 - 2021.11"
%}

<div class="section-separator"></div>

<!-- ========== UNIVERSITY LIFE ========== -->
<div class="section-heading">
  <span class="icon">📸</span> 大学时光
</div>

<div class="life-description">
  我在电子科技大学信软学院读的软件工程专业，最终保研成绩为 <span class="highlight">91.05</span> 分，专业排名 <span class="highlight">5/121</span>。详情见下述按钮。
</div>

<div class="life-buttons">
  <a href="/life/" class="life-btn secondary">
    ✨ 生活
  </a>
  <a href="/files/成绩单.pdf" target="_blank" class="life-btn secondary">
    📄 成绩
  </a>
  <a href="/files/四六级成绩.pdf" target="_blank" class="life-btn secondary">
    ✏️ 四六级
  </a>
  <a href="/files/比赛获奖.pdf" target="_blank" class="life-btn secondary">
    🏆 比赛
  </a>
  <a href="/files/其他获奖及证书.pdf" target="_blank" class="life-btn secondary">
    📜 部分荣誉
  </a>
</div>

<!-- ========== Sparkle FX Visual Effects ========== -->
<script src="{{ base_path }}/assets/js/sparkle-fx.js"></script>

<!-- ========== Back-to-top + Scroll Animation Script ========== -->
<button class="back-to-top" id="backToTop" onclick="window.scrollTo({top:0,behavior:'smooth'})">
  <i class="fas fa-arrow-up"></i>
</button>

<script>
// Back to top
const btn = document.getElementById('backToTop');
window.addEventListener('scroll', () => {
  btn.classList.toggle('visible', window.scrollY > 400);
});

// Scroll animations
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('.animate-on-scroll').forEach(el => observer.observe(el));

// Navbar scroll effect
const masthead = document.querySelector('.masthead');
window.addEventListener('scroll', () => {
  if (masthead) masthead.classList.toggle('scrolled', window.scrollY > 20);
});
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
  pop.innerHTML = '<button class="lb-x" aria-label="\u5173\u95ed">&times;</button>' +
                  '<img alt="\u8bba\u6587\u5c01\u9762\u653e\u5927\u56fe">';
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
    im.style.width = iw + 'px';
    im.style.height = ih + 'px';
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

    pop.style.left = left + 'px';
    pop.style.top = top + 'px';
    ov.classList.add('show');
    pop.classList.add('show');
  }

  function close() {
    ov.classList.remove('show');
    pop.classList.remove('show');
    ar.classList.remove('show');
  }

  document.querySelectorAll('.pub-thumb img').forEach(function (thumb) {
    thumb.addEventListener('click', function (e) {
      e.preventDefault();
      e.stopPropagation();
      open(thumb);
    }, true);
  });

  ov.addEventListener('click', close);
  xbtn.addEventListener('click', function (e) { e.stopPropagation(); close(); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') close(); });
  window.addEventListener('resize', close);
});
</script>
