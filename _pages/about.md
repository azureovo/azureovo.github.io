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
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;500;600;700&display=swap');
html{font-size:15px;background:#f4f2fb;}
.masthead{display:none !important;}
.page__footer{display:none !important;}
body{font-family:'Georgia','Noto Serif SC','Songti SC',SimSun,'Times New Roman',serif !important;font-size:15px !important;background:#f4f2fb !important;min-height:100vh;padding-top:54px !important;padding-bottom:0 !important;}
article.page,.page__inner-wrap,.page__content{background:transparent !important;}
.jm-page{max-width:980px;margin:22px auto 40px;background:#fff;border-radius:18px;box-shadow:0 12px 40px rgba(80,70,140,.10);padding:26px 40px 36px;font-family:inherit;}
/* language visibility: default = English */
body.lang-zh .lang-en{display:none !important;}
body:not(.lang-zh) .lang-zh{display:none !important;}
/* fixed nav */
.jm-nav{position:fixed;top:0;left:0;right:0;z-index:9999;background:rgba(255,255,255,.9);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid #eceef5;}
.jm-nav .inner{max-width:960px;margin:0 auto;display:flex;align-items:center;gap:4px;flex-wrap:wrap;padding:9px 18px;}
.jm-nav a{color:#5b6072;text-decoration:none;padding:6px 12px;border-radius:9px;font-weight:600;font-size:.9rem;transition:.18s;}
.jm-nav a:hover{background:#eef0ff;color:#4f46e5;}
.jm-nav .lang-btn{margin-left:auto;}
/* profile */
.jm-profile{display:flex;gap:34px;align-items:flex-start;margin:44px 0 8px;flex-wrap:wrap;}
.jm-profile .txt{flex:1;min-width:280px;}
.jm-profile h1{font-size:2rem;font-weight:800;margin:0 0 8px;letter-spacing:-.02em;color:#161922;line-height:1.2;display:flex;align-items:flex-end;flex-wrap:wrap;gap:10px;}
.jm-profile h1 .en{font-size:.95rem;font-weight:600;color:#8a90a2;letter-spacing:.05em;padding-bottom:4px;}
.lang-btn{font:inherit;font-size:.74rem;font-weight:700;color:#4f46e5;background:#eef0ff;border:1px solid #d8d9f5;border-radius:999px;padding:3px 12px;cursor:pointer;transition:.18s;line-height:1.4;}
.lang-btn:hover{background:#4f46e5;color:#fff;border-color:#4f46e5;}
.jm-profile h3{font-size:1rem;font-weight:600;color:#4f46e5;margin:0 0 14px;}
.jm-profile .addr{color:#5b6072;line-height:1.75;margin:0 0 14px;font-size:.95rem;}
.jm-profile .addr a{color:#4f46e5;}
.jm-social{display:flex;flex-wrap:wrap;gap:8px;}
.jm-social a{display:inline-flex;align-items:center;gap:5px;padding:4px 11px;border:1px solid #e2e5f0;border-radius:999px;color:#4f46e5;text-decoration:none;font-size:.8rem;font-weight:600;background:#fff;transition:.2s;}
.jm-social a:hover{background:#4f46e5;color:#fff;border-color:#4f46e5;transform:translateY(-1px);box-shadow:0 8px 18px rgba(99,102,241,.22);}
.jm-photo img{width:200px;max-width:42vw;border-radius:16px;box-shadow:0 12px 34px rgba(60,70,120,.2);display:block;}
/* sections */
.jm-sec{margin-top:46px;scroll-margin-top:66px;}
.jm-sec>h2{font-size:1.3rem;font-weight:800;color:#161922;margin:0 0 18px;padding-bottom:9px;border-bottom:2px solid #eef0ff;letter-spacing:-.01em;}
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
/* awards */
.awards{list-style:none;margin:0;padding:0;}
.awards li{display:flex;justify-content:space-between;align-items:baseline;gap:16px;padding:9px 0;border-bottom:1px dashed #eceef5;color:#2b3040;font-size:.96rem;line-height:1.5;}
.awards li:last-child{border-bottom:none;}
.awards .yr{color:#8a90a2;font-weight:700;font-size:.85rem;white-space:nowrap;font-family:'JetBrains Mono',monospace;}
/* publications (flex rows, thumbnail matches text height) */
.jm-pub-item{display:flex;gap:22px;align-items:stretch;padding:20px 0;border-bottom:1px solid #f1f2f8;}
.jm-pub-item:last-child{border-bottom:none;}
.jm-pub-item .pub-thumb{flex:0 0 38%;border-radius:10px;overflow:hidden;background:#f4f5fa;border:1px solid #ecebf5;display:flex;align-items:center;justify-content:center;min-height:150px;}
.jm-pub-item .pub-thumb img{width:100%;height:100%;object-fit:cover;display:block;}
.jm-pub-item .pub-info{flex:1;min-width:0;display:flex;flex-direction:column;justify-content:center;}
.jm-pub-item .ptitle{font-size:1.04rem;font-weight:700;color:#161922;margin:0 0 6px;line-height:1.45;}
.jm-pub-item .ptitle a{color:#161922;text-decoration:none;}
.jm-pub-item .ptitle a:hover{color:#4f46e5;}
.jm-pub-item .pauthors{color:#4b5165;font-size:.9rem;margin:0 0 6px;line-height:1.55;}
.jm-pub-item .pvenue{color:#6b7280;font-size:.9rem;margin:0 0 8px;}
.jm-pub-item .pvenue em{color:#4f46e5;font-style:italic;font-weight:600;}
.pmeta{display:flex;flex-direction:column;align-items:flex-start;gap:8px;margin:0 0 9px;}
.pmeta .pvenue{margin:0 !important;}
.pmeta .plinks{margin:0 !important;display:flex;flex-wrap:wrap;gap:6px;}
.jm-pub-item .ptldr{color:#5b6072;font-size:.88rem;line-height:1.65;margin:0 0 9px;text-align:justify;}
.jm-pub-item .plinks a{display:inline-block;margin:0;font-size:.84rem;color:#4f46e5;text-decoration:none;border:1px solid #e2e5f0;border-radius:7px;padding:3px 11px;transition:.15s;}
.jm-pub-item .plinks a:hover{background:#eef0ff;}
.jm-me{font-weight:800;text-decoration:underline;text-underline-offset:3px;}
/* edu / exp */
.jm-row{display:flex;gap:16px;padding:13px 0;border-bottom:1px dashed #eceef5;align-items:flex-start;}
.jm-row:last-child{border-bottom:none;}
.jm-logo{flex:0 0 50px;width:50px;height:50px;align-self:flex-start;display:flex;align-items:center;justify-content:center;background:#fff;border:1px solid #ecebf5;border-radius:11px;padding:5px;box-sizing:border-box;}
.jm-logo img{width:100%;height:100%;object-fit:contain;}
.jm-row .body{flex:1;min-width:0;}
.jm-row .t1{font-weight:700;color:#161922;font-size:1rem;}
.sch-985{display:inline-block;font-size:.7rem;font-weight:700;color:#fff;background:linear-gradient(135deg,#ef4444,#dc2626);border-radius:5px;padding:0 6px;margin-left:6px;vertical-align:2px;letter-spacing:.02em;}
.jm-row .t2{color:#4f46e5;font-size:.92rem;font-weight:600;}
.jm-row .t3{color:#8a90a2;font-size:.85rem;margin-top:3px;}
.jm-row .right{flex:0 0 auto;color:#8a90a2;font-size:.84rem;font-weight:600;text-align:right;padding-top:2px;white-space:nowrap;}
.jm-attach{margin-top:14px;font-size:.86rem;color:#8a90a2;}
.jm-attach a{color:#4f46e5;text-decoration:none;margin-right:14px;}
.jm-attach a:hover{text-decoration:underline;}
.jm-footer{text-align:center;color:#a5abbd;font-size:.8rem;margin-top:52px;padding-top:18px;border-top:1px solid #f0f1f7;}
@media(max-width:640px){
  .jm-page{padding:18px 16px 26px;margin:14px auto 24px;border-radius:12px;}
  .jm-profile{flex-direction:column-reverse;align-items:center;text-align:center;}
  .jm-social{justify-content:center;}
  .jm-profile h1{font-size:2rem;justify-content:center;}
  .jm-photo img{width:160px;}
  .jm-pub-item{flex-direction:column;gap:12px;}
  .jm-pub-item .pub-thumb{flex:none;width:100%;height:auto;min-height:0;}
  .jm-pub-item .pub-thumb img{height:auto;}
}
</style>

<nav class="jm-nav"><div class="inner">
  <a href="#bio"><span class="lang-en">Biography</span><span class="lang-zh">简介</span></a>
  <a href="#news"><span class="lang-en">News</span><span class="lang-zh">动态</span></a>
  <a href="#pub"><span class="lang-en">Publications</span><span class="lang-zh">论文</span></a>
  <a href="#edu"><span class="lang-en">Education</span><span class="lang-zh">教育</span></a>
  <a href="#exp"><span class="lang-en">Experience</span><span class="lang-zh">经历</span></a>
  <a href="#award"><span class="lang-en">Awards</span><span class="lang-zh">荣誉</span></a>
  <button id="langBtn" class="lang-btn" aria-label="Toggle language">中文</button>
</div></nav>

<div class="jm-page">

  <!-- ===== Profile ===== -->
  <section class="jm-profile">
    <div class="txt">
      <h1>张清安<span class="en">Qing'an Zhang</span></h1>
      <h3 class="lang-en">M.Sc. Student in Computer Technology · Sun Yat-sen University</h3>
      <h3 class="lang-zh">计算机技术 · 硕士研究生 · 中山大学</h3>
      <p class="addr lang-en">
        School of Computer Science, <a href="https://cse.sysu.edu.cn/">Sun Yat-sen University</a> · <a href="https://www.sysu-imsl.com/index.html">IMSL Lab</a><br>
        Advisor: <a href="https://cse.sysu.edu.cn/teacher/GaoChengying">Prof. Chengying Gao</a><br>
        Guangzhou / Shenzhen, China<br>
        Email: <u><code>zhangqan[at]mail2.sysu.edu.cn</code></u>
      </p>
      <p class="addr lang-zh">
        <a href="https://cse.sysu.edu.cn/">中山大学计算机学院</a> · <a href="https://www.sysu-imsl.com/index.html">智能与多媒体科学实验室（IMSL）</a><br>
        导师：<a href="https://cse.sysu.edu.cn/teacher/GaoChengying">高成英</a> 老师<br>
        广州 / 深圳 · 中国<br>
        Email: <u><code>zhangqan[at]mail2.sysu.edu.cn</code></u>
      </p>
      <div class="jm-social">
        <a href="https://github.com/azureovo" target="_blank"><i class="fab fa-github"></i> GitHub</a>
        <a href="/cv/"><i class="fas fa-file-lines"></i> CV</a>
        <a href="tel:18150070267"><i class="fas fa-phone"></i> 18150070267</a>
        <a href="javascript:void(0)" id="wechatBtn" title="微信 / WeChat（点击复制）"><svg viewBox="0 0 576 512" fill="currentColor" aria-hidden="true" style="width:15px;height:auto;"><path d="M385.2 167.6c6.4 0 12.6 .3 18.8 1.1C387.4 90.3 303.3 32 207.7 32 100.5 32 13 104.8 13 197.4c0 53.4 29.3 97.5 77.9 131.6l-19.3 58.6 68-34.1c24.4 4.8 43.8 9.7 68.2 9.7 6.2 0 12.1-.3 18.3-.8-4-12.9-6.2-26.6-6.2-40.8-.1-84.9 72.9-154 165.3-154zM168.6 120.5c14.8 0 24.4 9.7 24.4 24.4 0 14.8-9.7 24.4-24.4 24.4-14.8 0-29.3-9.7-29.3-24.4 0-14.7 14.5-24.4 29.3-24.4zM332.3 169.3c-14.7 0-29.3-9.7-29.3-24.4 0-14.8 14.6-24.4 29.3-24.4 14.6 0 24.4 9.7 24.4 24.4 0 14.7-9.7 24.4-24.4 24.4zM563 319.2c0-77.9-77.8-141-165.3-141-92.7 0-165.3 63.1-165.3 141s72.6 141 165.3 141c19.5 0 39-4.9 58.6-9.7l53.4 29.3-14.6-48.8C539.7 400.4 563 362.9 563 319.2zM288.9 293.9c-9.7 0-19.5-9.7-19.5-19.5 0-9.7 9.8-19.5 19.5-19.5 14.8 0 24.4 9.7 24.4 19.5 0 9.8-9.6 19.5-24.4 19.5zM406.9 293.9c-9.7 0-19.5-9.7-19.5-19.5 0-9.7 9.8-19.5 19.5-19.5 14.8 0 24.4 9.7 24.4 19.5 0 9.8-9.6 19.5-24.4 19.5z"/></svg> <span id="wxText">18150070267</span></a>
      </div>
    </div>
    <div class="jm-photo"><img src="/images/profile.png" alt="张清安"></div>
  </section>

  <!-- ===== Biography ===== -->
  <section class="jm-sec" id="bio">
    <h2><span class="em">👤</span><span class="lang-en">Biography</span><span class="lang-zh">个人简介</span></h2>
    <div class="jm-bio">
      <div class="lang-en">
        <p>I am a final-year M.Sc. student at the <a href="https://cse.sysu.edu.cn/">School of Computer Science, Sun Yat-sen University</a>, working in the <a href="https://www.sysu-imsl.com/index.html">Intelligent and Multimedia Science Lab (IMSL)</a> under the supervision of <a href="https://cse.sysu.edu.cn/teacher/GaoChengying">Prof. Chengying Gao</a>. I received my B.Eng. from the <a href="https://sise.uestc.edu.cn/">School of Information and Software Engineering, UESTC</a>, where I was greatly helped by <a href="https://sise.uestc.edu.cn/info/1036/5685.htm">Prof. Yuanzhe Yao</a>.</p>
        <p>My research focuses on <b>3D reconstruction in uncontrolled and extreme scenes</b> and <b>multimodal hallucination mitigation</b> — broadly, 3D optimization. I also have rich hands-on experience in both product and algorithm roles, and I love turning research into real products 🚀.</p>
        <div class="jm-notice">📌 I will graduate in June 2027 and am actively looking for job opportunities — feel free to reach out!</div>
      </div>
      <div class="lang-zh">
        <p>我是<a href="https://cse.sysu.edu.cn/">中山大学计算机学院</a>2027 届硕士研究生，在<a href="https://www.sysu-imsl.com/index.html">智能与多媒体科学实验室（IMSL）</a>学习，受<a href="https://cse.sysu.edu.cn/teacher/GaoChengying">高成英</a>老师指导；本科毕业于<a href="https://sise.uestc.edu.cn/">电子科技大学信息与软件工程学院</a>，期间受<a href="https://sise.uestc.edu.cn/info/1036/5685.htm">姚远哲</a>老师悉心帮助。</p>
        <p>我的研究兴趣聚焦于 <b>非受控极端场景物体三维重建</b> 与 <b>多模态幻觉缓解</b> 等 3D 优化方向，同时拥有丰富的产品与算法实践经验，热爱把前沿研究落到真实的产品中 🚀。</p>
        <div class="jm-notice">📌 预计 2027 年 6 月毕业，目前正在积极寻找工作机会，欢迎来信交流！</div>
      </div>
    </div>
  </section>

  <!-- ===== News ===== -->
  <section class="jm-sec" id="news">
    <h2><span class="em">📢</span><span class="lang-en">News</span><span class="lang-zh">最新动态</span></h2>
    <ul class="jm-news lang-en">
      <li><span class="jm-date">2026.12</span> Paper <b>LifeGS</b> accepted to <b>AAAI 2027</b> as <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.06</span> Paper <b>HERO</b> accepted to <b>ECCV 2026</b> as <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.04</span> Paper <b>IR-HGP</b> accepted to <b>CVPR 2026</b> as <span class="jm-badge hl">Highlight</span></li>
    </ul>
    <ul class="jm-news lang-zh">
      <li><span class="jm-date">2026.12</span> 论文 <b>LifeGS</b> 被 <b>AAAI 2027</b> 接收为 <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.06</span> 论文 <b>HERO</b> 被 <b>ECCV 2026</b> 接收为 <span class="jm-badge">Poster</span></li>
      <li><span class="jm-date">2026.04</span> 论文 <b>IR-HGP</b> 被 <b>CVPR 2026</b> 接收为 <span class="jm-badge hl">Highlight</span></li>
    </ul>
  </section>

  <!-- ===== Publications ===== -->
  <section class="jm-sec" id="pub">
    <h2><span class="em">📑</span><span class="lang-en">Publications</span><span class="lang-zh">学术论文</span></h2>
    <div class="jm-pubs">

      <div class="jm-pub-item">
        <div class="pub-thumb"><img src="/images/lifegs.png" alt="LifeGS"></div>
        <div class="pub-info">
          <p class="ptitle">LifeGS: Commit-Consistent Verification of Structural Updates for Few-Shot Gaussian Splatting</p>
          <p class="pauthors"><span class="jm-me">Qing'an Zhang</span>, Wensheng Li, Xiongfeng Yang, Chengying Gao</p>
          <div class="pmeta"><span class="pvenue"><em>AAAI 2027</em> · CCF-A · <span class="jm-badge">Poster</span></span></div>
          <p class="ptldr lang-en">LifeGS treats Gaussian birth, perturbation and pruning as verify-before-commit transactions: a structural edit is committed only if it lowers error without hurting any support view. It achieves superior reconstruction quality and a more compact Gaussian representation.</p>
          <p class="ptldr lang-zh">LifeGS 将高斯的生成、扰动与删除视为“先验证后提交”的事务：只有不损害任何支持视角时才提交结构编辑，在标准数据集上取得了优越的重建质量与更紧凑的高斯表示。</p>
        </div>
      </div>

      <div class="jm-pub-item">
        <div class="pub-thumb"><img src="/images/HPC.png" alt="IR-HGP"></div>
        <div class="pub-info">
          <p class="ptitle">IR-HGP: Physically-Aware Gaussian Inverse Rendering for High-Illumination Scenes via Generative Priors</p>
          <p class="pauthors"><span class="jm-me">Qing'an Zhang</span>, Wensheng Li, Chengying Gao</p>
          <div class="pmeta">
            <span class="pvenue"><em>CVPR 2026</em> · CCF-A · <span class="jm-badge hl">Highlight</span></span>
            <span class="plinks"><a href="https://azureovo.github.io/IR-HGP/" target="_blank">Project</a><a href="https://github.com/azureovo/IR-HGP" target="_blank">Code</a><a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_IR-HGP_Physically-Aware_Gaussian_Inverse_Rendering_for_High-Illumination_Scenes_via_Generative_CVPR_2026_paper.pdf">PDF</a></span>
          </div>
          <p class="ptldr lang-en">IR-HGP disentangles material and lighting in high-illumination scenes with three modules: hybrid visibility decomposition, generative illumination priors, and physics-aware radiance correction, reaching SOTA relighting with real-time rendering.</p>
          <p class="ptldr lang-zh">IR-HGP 用混合可见性分解、生成式光照先验与物理感知辐射校正三个模块，在强高光场景下实现稳健的材质-光照解耦，达到 SOTA 重光照并可实时渲染。</p>
        </div>
      </div>

      <div class="jm-pub-item">
        <div class="pub-thumb"><img src="/images/systemmmmmm.png" alt="HERO"></div>
        <div class="pub-info">
          <p class="ptitle">HERO: Enhancing Multimodal Faithfulness via Dynamic Entropy-Aware Reinforcement Learning</p>
          <p class="pauthors">Xiongfeng Yang, <span class="jm-me">Qing'an Zhang</span>, Yuheng Zhang, Kun-Yu Lin, Jian-Fang Hu, Dongmei Jiang, Wei-Shi Zheng</p>
          <div class="pmeta">
            <span class="pvenue"><em>ECCV 2026</em> · CCF-B · <span class="jm-badge">Poster</span></span>
            <span class="plinks"><a href="https://link.springer.com/chapter/10.1007/978-3-032-37624-4_25">PDF</a><a href="https://github.com/400lux-cyber/HERO" target="_blank">Code</a></span>
          </div>
          <p class="ptldr lang-en">HERO targets the “Confidence Trap” in CoT-tuned LVLMs (low-entropy, high-confidence hallucinations) with an on-policy RL objective that up-weights low-entropy errors, cutting hallucinations on POPE, THRONE and AMBER while keeping reasoning ability.</p>
          <p class="ptldr lang-zh">HERO 针对 CoT 微调模型中的“置信度陷阱”（低熵高置信幻觉），用熵感知的在线强化学习惩罚这类错误，在 POPE/THRONE/AMBER 上显著降低幻觉并保持推理能力。</p>
        </div>
      </div>

    </div>
  </section>

  <!-- ===== Education ===== -->
  <section class="jm-sec" id="edu">
    <h2><span class="em">🎓</span><span class="lang-en">Education</span><span class="lang-zh">教育背景</span></h2>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/中山大学-logo-2048px.png" alt="SYSU"></div>
      <div class="body">
        <div class="t1 lang-en">Sun Yat-sen University (SYSU)</div>
        <div class="t1 lang-zh">中山大学 (SYSU)</div>
        <div class="t2 lang-en">M.Sc. in Computer Technology</div>
        <div class="t2 lang-zh">计算机技术 · 硕士研究生</div>
        <div class="t3 lang-en">Admitted via recommendation · B.Eng. GPA top 4% (rank 5/121)</div>
        <div class="t3 lang-zh">保研入学 · 本科综合成绩 91.05，专业排名 5/121</div>
      </div>
      <div class="right">2024.09 – 2027.06</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/电子科技大学-logo-2048px.png" alt="UESTC"></div>
      <div class="body">
        <div class="t1 lang-en">University of Electronic Science and Technology of China (UESTC)</div>
        <div class="t1 lang-zh">电子科技大学 (UESTC)</div>
        <div class="t2 lang-en">B.Eng. in Software Engineering</div>
        <div class="t2 lang-zh">软件工程 · 工学学士</div>
        <div class="t3 lang-en">School of Information and Software Engineering</div>
        <div class="t3 lang-zh">信息与软件工程学院</div>
      </div>
      <div class="right">2019.09 – 2024.06</div>
    </div>
    <div class="jm-attach lang-en">
      📎 <a href="/files/成绩单.pdf" target="_blank">Transcript</a>
      <a href="/files/四六级成绩.pdf" target="_blank">CET-4/6</a>
      <a href="/files/比赛获奖.pdf" target="_blank">Competitions</a>
      <a href="/files/其他获奖及证书.pdf" target="_blank">Honors</a>
    </div>
    <div class="jm-attach lang-zh">
      📎 <a href="/files/成绩单.pdf" target="_blank">成绩单</a>
      <a href="/files/四六级成绩.pdf" target="_blank">四六级</a>
      <a href="/files/比赛获奖.pdf" target="_blank">比赛获奖</a>
      <a href="/files/其他获奖及证书.pdf" target="_blank">部分荣誉</a>
    </div>
  </section>

  <!-- ===== Experience ===== -->
  <section class="jm-sec" id="exp">
    <h2><span class="em">💼</span><span class="lang-en">Experience</span><span class="lang-zh">工作经历</span></h2>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/bytedance.png" alt="ByteDance"></div>
      <div class="body">
        <div class="t1 lang-en">ByteDance · Douyin</div><div class="t1 lang-zh">字节 · 抖音</div>
        <div class="t2 lang-en">AI Product</div><div class="t2 lang-zh">AI 产品</div>
      </div>
      <div class="right">2026.06 – 2026.09</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/tencent.png" alt="Tencent"></div>
      <div class="body">
        <div class="t1 lang-en">Tencent IEG · Tech Middle Platform · Service Expansion</div>
        <div class="t1 lang-zh">腾讯 IEG · 技术中台 · 服务拓展组</div>
        <div class="t2 lang-en">Technical Product</div><div class="t2 lang-zh">技术产品</div>
      </div>
      <div class="right">2026.02 – 2026.04</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/mhylogo.png" alt="miHoYo"></div>
      <div class="body">
        <div class="t1 lang-en">miHoYo · In-development Game · Feature Research</div>
        <div class="t1 lang-zh">米哈游 · 在研游戏 · 功能研究组</div>
        <div class="t2 lang-en">AI Algorithm</div><div class="t2 lang-zh">AI 算法</div>
      </div>
      <div class="right">2025.06 – 2025.12</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/航天科工logo.png" alt="CASIC"></div>
      <div class="body">
        <div class="t1 lang-en">Sichuan Aerospace Technology Institute (CASIC)</div>
        <div class="t1 lang-zh">四川航天技术研究院 (CASIC)</div>
        <div class="t2 lang-en">Application Engineer</div><div class="t2 lang-zh">应用工程师</div>
      </div>
      <div class="right">2023.05 – 2023.09</div>
    </div>
    <div class="jm-row">
      <div class="jm-logo"><img src="/images/天空logo黑色.png" alt="Digital Sky"></div>
      <div class="body">
        <div class="t1 lang-en">Digital Sky</div><div class="t1 lang-zh">数字天空</div>
        <div class="t2 lang-en">Game Product Planning</div><div class="t2 lang-zh">游戏产策</div>
      </div>
      <div class="right">2021.09 – 2021.11</div>
    </div>
  </section>

  <!-- ===== Awards ===== -->
  <section class="jm-sec" id="award">
    <h2><span class="em">🏆</span><span class="lang-en">Awards</span><span class="lang-zh">获奖荣誉</span></h2>
    <ul class="awards lang-en">
      <li><span>First-Class Scholarship, Sun Yat-sen University</span><span class="yr">2026</span></li>
      <li><span>National Encouragement Scholarship</span><span class="yr">2023, 2024</span></li>
      <li><span>Outstanding Graduate of UESTC</span><span class="yr">2024</span></li>
      <li><span>“Sky Guardian” Outstanding Student Enterprise Scholarship</span><span class="yr">2023</span></li>
      <li><span>National Second Prize, China University Computer Design Competition</span><span class="yr">2022</span></li>
      <li><span>China Collegiate Computing Contest · Network Technology Challenge</span><span class="yr">2022</span></li>
    </ul>
    <ul class="awards lang-zh">
      <li><span>中山大学一等奖助金</span><span class="yr">2026</span></li>
      <li><span>国家励志奖学金</span><span class="yr">2023、2024</span></li>
      <li><span>电子科技大学优秀毕业生</span><span class="yr">2024</span></li>
      <li><span>天空安全卫士企业奖学金</span><span class="yr">2023</span></li>
      <li><span>中国大学生计算机设计大赛 · 国家二等奖</span><span class="yr">2022</span></li>
      <li><span>中国高校计算机大赛 · 网络技术挑战赛</span><span class="yr">2022</span></li>
    </ul>
  </section>

  <div class="jm-footer">© 2026 张清安 · 广州 &amp; 深圳</div>
</div>

<!-- ========== Language toggle ========== -->
<script>
(function(){
  var btn = document.getElementById('langBtn');
  if(!btn) return;
  function apply(){ btn.textContent = document.body.classList.contains('lang-zh') ? 'EN' : '中文'; }
  btn.addEventListener('click', function(){ document.body.classList.toggle('lang-zh'); apply(); });
  apply();
})();
</script>

<!-- ========== WeChat copy ========== -->
<script>
(function(){
  var wb = document.getElementById('wechatBtn');
  if(!wb) return;
  wb.addEventListener('click', function(){
    var num = '18150070267';
    var txt = document.getElementById('wxText');
    function done(){ if(txt){ var o = txt.textContent; txt.textContent = '已复制 ✓'; setTimeout(function(){ txt.textContent = o; }, 1200); } }
    if(navigator.clipboard && navigator.clipboard.writeText){ navigator.clipboard.writeText(num).then(done).catch(done); } else { done(); }
  });
})();
</script>

<!-- ========== Back-to-top ========== -->
<button class="back-to-top" id="backToTop" onclick="window.scrollTo({top:0,behavior:'smooth'})">
  <i class="fas fa-arrow-up"></i>
</button>
<script>
const btnTop = document.getElementById('backToTop');
window.addEventListener('scroll', () => { if (btnTop) btnTop.classList.toggle('visible', window.scrollY > 400); });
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

  var ov = document.createElement('div'); ov.className='lb-ov'; document.body.appendChild(ov);
  var pop = document.createElement('div'); pop.className='lb-pop';
  pop.innerHTML = '<button class="lb-x" aria-label="close">&times;</button><img alt="teaser">';
  document.body.appendChild(pop);
  var im = pop.querySelector('img'); var xbtn = pop.querySelector('.lb-x');
  var ar = document.createElement('div'); ar.className='lb-arrow'; document.body.appendChild(ar);

  function open(thumb) {
    var r = thumb.getBoundingClientRect(); if (!r.width) return;
    var vw = window.innerWidth, vh = window.innerHeight;
    var nw = thumb.naturalWidth || 4, nh = thumb.naturalHeight || 3;
    var pad = 8, as = 9;
    var iw = Math.min(vw * 0.62, 520); var ih = iw * nh / nw;
    if (ih > vh * 0.64) { ih = vh * 0.64; iw = ih * nw / nh; }
    var bw = iw + pad * 2, bh = ih + pad * 2;
    im.src = thumb.src; im.style.width = iw + 'px'; im.style.height = ih + 'px';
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
