<!DOCTYPE html>
<html lang="zh-Hant-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>年度專案成果與意見回饋報告</title>
  <style>
    /* 商務簡約風：深藍與金色配色 */
    :root {
      --primary-navy: #0F2537;
      --secondary-navy: #1B3B5A;
      --accent-gold: #C59B27;
      --accent-gold-hover: #A8821B;
      --bg-light: #F8F9FA;
      --text-dark: #2C3E50;
      --text-muted: #6C757D;
      --white: #FFFFFF;
      --border-color: #E2E8F0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "PingFang TC", "Microsoft JhengHei", "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.7;
    }

    /* 頂部章節導覽列 */
    header {
      position: sticky;
      top: 0;
      z-index: 1000;
      background-color: var(--primary-navy);
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
    }

    .nav-container {
      max-width: 1000px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }

    .logo {
      color: var(--white);
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: 1px;
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .logo span {
      color: var(--accent-gold);
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.5rem;
    }

    nav a {
      color: var(--white);
      text-decoration: none;
      font-size: 0.95rem;
      font-weight: 500;
      transition: color 0.3s;
    }

    nav a:hover {
      color: var(--accent-gold);
    }

    /* 頁首主視覺橫幅 */
    .hero {
      background: linear-gradient(135deg, var(--primary-navy) 0%, var(--secondary-navy) 100%);
      color: var(--white);
      padding: 4.5rem 1.5rem;
      text-align: center;
      border-bottom: 4px solid var(--accent-gold);
    }

    .hero h1 {
      font-size: 2.2rem;
      margin-bottom: 1rem;
      letter-spacing: 1px;
    }

    .hero p {
      max-width: 650px;
      margin: 0 auto;
      color: #CBD5E1;
      font-size: 1.05rem;
    }

    /* 主要內容區塊 */
    main {
      max-width: 900px;
      margin: 3rem auto;
      padding: 0 1.5rem;
    }

    section {
      background: var(--white);
      border-radius: 8px;
      padding: 2.5rem;
      margin-bottom: 2.5rem;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.04);
      border-top: 3px solid var(--primary-navy);
      scroll-margin-top: 80px;
    }

    h2 {
      color: var(--primary-navy);
      font-size: 1.5rem;
      margin-bottom: 1.25rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      gap: 0.6rem;
    }

    h2::before {
      content: "";
      display: inline-block;
      width: 6px;
      height: 22px;
      background-color: var(--accent-gold);
      border-radius: 2px;
    }

    p {
      margin-bottom: 1rem;
    }

    /* 重點引言區塊 */
    blockquote {
      background-color: #F4F6F9;
      border-left: 4px solid var(--accent-gold);
      padding: 1.25rem 1.5rem;
      margin: 1.5rem 0;
      font-style: italic;
      color: var(--secondary-navy);
      border-radius: 0 6px 6px 0;
    }

    blockquote footer {
      margin-top: 0.5rem;
      font-style: normal;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-muted);
    }

    /* 活動紀錄清單 */
    .timeline {
      list-style: none;
      border-left: 2px solid var(--accent-gold);
      margin-left: 0.75rem;
      padding-left: 1.5rem;
    }

    .timeline li {
      position: relative;
      margin-bottom: 1.5rem;
    }

    .timeline li:last-child {
      margin-bottom: 0;
    }

    .timeline li::before {
      content: "";
      position: absolute;
      left: -1.95rem;
      top: 0.35rem;
      width: 12px;
      height: 12px;
      background-color: var(--primary-navy);
      border: 2px solid var(--accent-gold);
      border-radius: 50%;
    }

    .timeline-date {
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--accent-gold);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .timeline-title {
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--primary-navy);
      margin: 0.2rem 0;
    }

    /* 意見問卷表單 */
    .form-group {
      margin-bottom: 1.25rem;
    }

    label {
      display: block;
      font-weight: 600;
      margin-bottom: 0.4rem;
      color: var(--primary-navy);
    }

    input[type="text"],
    select,
    textarea {
      width: 100%;
      padding: 0.75rem;
      border: 1px solid #CBD5E1;
      border-radius: 6px;
      font-size: 1rem;
      font-family: inherit;
      transition: border-color 0.3s;
    }

    input[type="text"]:focus,
    select:focus,
    textarea:focus {
      outline: none;
      border-color: var(--accent-gold);
    }

    textarea {
      resize: vertical;
      min-height: 110px;
    }

    .btn-primary {
      background-color: var(--primary-navy);
      color: var(--white);
      border: 2px solid var(--primary-navy);
      padding: 0.85rem 1.75rem;
      font-size: 1rem;
      font-weight: 600;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.3s;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn-primary:hover {
      background-color: var(--accent-gold);
      border-color: var(--accent-gold);
      color: var(--primary-navy);
    }

    /* 複製結果預覽區 */
    .preview-box {
      margin-top: 1.5rem;
      padding: 1rem;
      background-color: #F8FAFC;
      border: 1px dashed #94A3B8;
      border-radius: 6px;
      font-size: 0.9rem;
      color: var(--text-muted);
      white-space: pre-wrap;
      display: none;
    }

    /* 操作成功提示框 (Toast) */
    #toast {
      visibility: hidden;
      min-width: 260px;
      background-color: var(--primary-navy);
      color: var(--white);
      text-align: center;
      border-radius: 6px;
      padding: 1rem 1.5rem;
      position: fixed;
      z-index: 2000;
      left: 50%;
      bottom: 30px;
      transform: translateX(-50%);
      border-bottom: 4px solid var(--accent-gold);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
      font-weight: 600;
      opacity: 0;
      transition: opacity 0.3s, bottom 0.3s;
    }

    #toast.show {
      visibility: visible;
      opacity: 1;
      bottom: 45px;
    }

    /* 回到頂部按鈕 */
    #backToTop {
      position: fixed;
      bottom: 30px;
      right: 30px;
      z-index: 1500;
      background-color: var(--accent-gold);
      color: var(--primary-navy);
      border: none;
      width: 45px;
      height: 45px;
      border-radius: 50%;
      font-size: 1.25rem;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
      display: none;
      align-items: center;
      justify-content: center;
      transition: background-color 0.3s, transform 0.2s;
    }

    #backToTop:hover {
      background-color: var(--accent-gold-hover);
      transform: translateY(-3px);
    }

    /* 頁尾 */
    .site-footer {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--text-muted);
      font-size: 0.9rem;
      border-top: 1px solid var(--border-color);
    }

    @media (max-width: 600px) {
      .nav-container {
        flex-direction: column;
        gap: 0.75rem;
      }
      nav ul {
        gap: 1rem;
        font-size: 0.9rem;
      }
      section {
        padding: 1.5rem;
      }
    }
  </style>
</head>
<body>

  <!-- 頂部章節導覽列 -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">PROJECT <span>REPORT</span></a>
      <nav>
        <ul>
          <li><a href="#chapter1">核心摘要</a></li>
          <li><a href="#chapter2">重點引言</a></li>
          <li><a href="#chapter3">活動紀錄</a></li>
          <li><a href="#chapter4">意見回饋</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- 頁首橫幅 -->
  <div class="hero">
    <h1>2026 專案執行成果與未來展望報告</h1>
    <p>彙整階段性關鍵數據、核心團隊洞察與活動歷程，並誠摯邀請您提供寶貴建議。</p>
  </div>

  <!-- 主要內容區 -->
  <main>
    <!-- 第一章 -->
    <section id="chapter1">
      <h2>第一章：核心摘要與執行現況</h2>
      <p>本報告旨在呈現本年度專案的整體推進情況。透過跨部門協作與流程優化，我們在第一階段順利達成了既定的關鍵績效指標（KPI），並為後續的規模化奠定了穩固基礎。</p>
      <p>接下來的工作重點將聚焦於使用者體驗的深度打磨，以及根據第一線回饋進行產品功能的快速迭代。</p>
    </section>

    <!-- 第二章 -->
    <section id="chapter2">
      <h2>第二章：關鍵洞察與重點引言</h2>
      <p>在專案推進過程中，來自核心成員與外部顧問的回饋為我們指明了方向：</p>
      <blockquote>
        「真正的效率提升並非來自於增加工時，而是透過建立標準化且透明的溝通機制，讓每一次決策都能精準對齊核心目標。」
        <footer>— 專案總監，2026 年度策略會議</footer>
      </blockquote>
      <blockquote>
        「傾聽第一線使用者的真實痛點，往往能讓我們省去一半以上不必要的開發成本。」
        <footer>— 產品研發負責人</footer>
      </blockquote>
    </section>

    <!-- 第三章 -->
    <section id="chapter3">
      <h2>第三章：重要活動紀錄清單</h2>
      <ul class="timeline">
        <li>
          <div class="timeline-date">2026 年 01 月 15 日</div>
          <div class="timeline-title">專案啟動大會與目標對齊工作坊</div>
          <p>確立年度三大核心里程碑，完成各小組資源配置與時程規劃。</p>
        </li>
        <li>
          <div class="timeline-date">2026 年 03 月 22 日</div>
          <div class="timeline-title">第一階段原型測試與焦點團體訪談</div>
          <p>邀請 30 位種子用戶參與實測，收集超過 80 則具體操作建議並完成首輪優化。</p>
        </li>
        <li>
          <div class="timeline-date">2026 年 06 月 10 日</div>
          <div class="timeline-title">期中成果發表會</div>
          <p>正式發布 V1.0 穩定版本，系統運行效率較舊版提升 40%。</p>
        </li>
      </ul>
    </section>

    <!-- 第四章：意見問卷 -->
    <section id="chapter4">
      <h2>第四章：意見回饋問卷</h2>
      <p>請填寫以下欄位，完成後點擊下方按鈕，系統將自動為您整理格式並複製到剪貼簿，方便您直接貼上回傳給負責人。</p>
      
      <form id="feedbackForm">
        <div class="form-group">
          <label for="userName">您的姓名 / 部門</label>
          <input type="text" id="userName" placeholder="例如：王小明（企劃部）" required>
        </div>


