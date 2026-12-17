index.html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NBA 球迷觀賽習慣與喜好調查問卷</title>
  <style>
    :root {
      --nba-blue: #1D428A;
      --nba-red: #C8102E;
      --court-orange: #F58426;
      --bg-light: #F4F6F9;
      --text-dark: #1E293B;
      --text-muted: #64748B;
      --card-bg: #FFFFFF;
      --border-color: #CBD5E1;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
    }

    body {
      background-color: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.6;
      padding: 20px 15px 60px;
    }

    .container {
      max-width: 720px;
      margin: 0 auto;
    }

    header {
      background: linear-gradient(135deg, var(--nba-blue) 0%, #0F2557 100%);
      color: #FFFFFF;
      padding: 36px 28px;
      border-radius: 12px 12px 0 0;
      border-bottom: 5px solid var(--nba-red);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    header h1 {
      font-size: 1.75rem;
      margin-bottom: 10px;
      letter-spacing: 0.5px;
    }

    header p {
      font-size: 0.95rem;
      color: #E2E8F0;
    }

    .form-card {
      background: var(--card-bg);
      padding: 32px 28px;
      border-radius: 0 0 12px 12px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
    }

    .question-group {
      margin-bottom: 28px;
      padding-bottom: 24px;
      border-bottom: 1px solid #E2E8F0;
    }

    .question-group:last-of-type {
      border-bottom: none;
      margin-bottom: 16px;
    }

    .question-title {
      display: block;
      font-weight: 700;
      font-size: 1.05rem;
      margin-bottom: 12px;
      color: var(--nba-blue);
    }

    .required {
      color: var(--nba-red);
      margin-left: 4px;
    }

    input[type="text"],
    select,
    textarea {
      width: 100%;
      padding: 12px 14px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      font-size: 1rem;
      color: var(--text-dark);
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    input[type="text"]:focus,
    select:focus,
    textarea:focus {
      outline: none;
      border-color: var(--nba-blue);
      box-shadow: 0 0 0 3px rgba(29, 66, 138, 0.15);
    }

    .options-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 10px;
    }

    .option-label {
      display: flex;
      align-items: center;
      padding: 10px 14px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.2s;
      font-size: 0.95rem;
    }

    .option-label:hover {
      background-color: #F8FAFC;
      border-color: var(--nba-blue);
    }

    .option-label input {
      margin-right: 10px;
      accent-color: var(--nba-blue);
      width: 17px;
      height: 17px;
    }

    .action-area {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 24px;
    }

    .btn {
      flex: 1;
      min-width: 200px;
      padding: 14px 20px;
      font-size: 1rem;
      font-weight: 700;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: transform 0.1s, background-color 0.2s;
      text-align: center;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background-color: var(--nba-blue);
      color: #FFFFFF;
    }

    .btn-primary:hover {
      background-color: #15326B;
    }

    .btn-secondary {
      background-color: #E2E8F0;
      color: var(--text-dark);
      flex: 0 1 auto;
      min-width: 120px;
    }

    .btn-secondary:hover {
      background-color: #CBD5E1;
    }

    #previewBox {
      display: none;
      margin-top: 24px;
      padding: 18px;
      background-color: #F8FAFC;
      border: 1px dashed var(--nba-blue);
      border-radius: 8px;
    }

    #previewBox h3 {
      font-size: 0.95rem;
      color: var(--nba-blue);
      margin-bottom: 8px;
    }

    #previewText {
      white-space: pre-wrap;
      font-size: 0.9rem;
      color: var(--text-dark);
      background: #FFFFFF;
      padding: 12px;
      border-radius: 6px;
      border: 1px solid #E2E8F0;
    }

    /* 提示訊息 Toast */
    #toast {
      visibility: hidden;
      min-width: 260px;
      background-color: #10B981;
      color: #FFFFFF;
      text-align: center;
      border-radius: 8px;
      padding: 14px 20px;
      position: fixed;
      z-index: 1000;
      left: 50%;
      bottom: 30px;
      transform: translateX(-50%);
      font-weight: 600;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.18);
      opacity: 0;
      transition: opacity 0.3s, bottom 0.3s;
    }

    #toast.show {
      visibility: visible;
      opacity: 1;
      bottom: 40px;
    }

    footer {
      text-align: center;
      margin-top: 24px;
      font-size: 0.85rem;
      color: var(--text-muted);
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <h1>🏀 NBA 球迷觀賽習慣與喜好調查</h1>
      <p>感謝撥冗填寫！本問卷旨在了解球迷的看球習慣與最支持的球隊球星，填寫完成後請點擊下方按鈕複製結果回傳。</p>
    </header>

    <form id="nbaSurveyForm" class="form-card">
      
      <!-- 題目 1 -->
      <div class="question-group">
        <label class="question-title" for="nickname">1. 您的稱呼 / 暱稱 <span class="required">*</span></label>
        <input type="text" id="nickname" placeholder="請輸入您的暱稱" required>
      </div>

      <!-- 題目 2 -->
      <div class="question-group">
        <label class="question-title" for="watchYears">2. 您關注 NBA 多久了？ <span class="required">*</span></label>
        <select id="watchYears" required>
          <option value="" disabled selected>請選擇年資區間</option>
          <option value="1 年以下（剛入坑的新球迷）">1 年以下（剛入坑的新球迷）</option>
          <option value="1 - 3 年">1 - 3 年</option>
          <option value="4 - 10 年">4 - 10 年</option>
          <option value="10 年以上（資深老球迷）">10 年以上（資深老球迷）</option>
        </select>
      </div>

      <!-- 題目 3 -->
      <div class="question-group">
        <label class="question-title" for="favTeam">3. 您最支持的 NBA 球隊是哪一隊？ <span class="required">*</span></label>
        <input type="text" id="favTeam" placeholder="例如：洛杉磯湖人、金州勇士、波士頓塞爾提克..." required>
      </div>

      <!-- 題目 4 -->
      <div class="question-group">
        <label class="question-title" for="favPlayer">4. 您最喜歡的現役或退役球星？</label>
        <input type="text" id="favPlayer" placeholder="例如：LeBron James、Stephen Curry、Nikola Jokić...">
      </div>

      <!-- 題目 5 -->
      <div class="question-group">
        <span class="question-title">5. 您平常透過哪些管道關注 NBA？（可複選）</span>
        <div class="options-grid">
          <label class="option-label"><input type="checkbox" name="channel" value="電視直播（緯來、愛爾達等）"> 電視直播（緯來、愛爾達等）</label>
          <label class="option-label"><input type="checkbox" name="channel" value="NBA League Pass"> NBA League Pass</label>
          <label class="option-label"><input type="checkbox" name="channel" value="YouTube 精華剪輯"> YouTube 精華剪輯</label>
          <label class="option-label"><input type="checkbox" name="channel" value="社群媒體（IG / Threads / PTT）"> 社群媒體（IG / Threads / PTT）</label>
          <label class="option-label"><input type="checkbox" name="channel" value="運動新聞與數據網站"> 運動新聞與數據網站</label>
        </div>
      </div>

      <!-- 題目 6 -->
      <div class="question-group">
        <span class="question-title">6. 您最喜歡觀看哪個階段的比賽？</span>
        <div class="options-grid">
          <label class="option-label"><input type="radio" name="stage" value="例行賽" checked> 例行賽</label>
          <label class="option-label"><input type="radio" name="stage" value="NBA 盃（季中錦標賽）"> NBA 盃（季中錦標賽）</label>
          <label class="option-label"><input type="radio" name="stage" value="全明星週末"> 全明星週末</label>
          <label class="option-label"><input type="radio" name="stage" value="季後賽與總冠軍賽"> 季後賽與總冠軍賽</label>
        </div>
      </div>

      <!-- 題目 7 -->
      <div class="question-group">
        <label class="question-title" for="prediction">7. 您看好哪支球隊奪下本季總冠軍？原因為何？</label>
        <textarea id="prediction" rows="3" placeholder="寫下您的冠軍預測與簡短分析..."></textarea>
      </div>

      <!-- 按鈕區 -->
      <div class="action-area">
        <button type="button" class="btn btn-primary" onclick="copySurveyResult()">📋 整理並複製問卷內容</button>
        <button type="reset" class="btn btn-secondary" onclick="hidePreview()">清除重填</button>
      </div>

      <!-- 結果預覽區 -->
      <div id="previewBox">
        <h3>已整理的問卷內容（已自動複製到剪貼簿）：</h3>
        <div id="previewText"></div>
      </div>

    </form>

    <footer>
      NBA 球迷調查問卷 &copy; 2026 | Hosted on GitHub Pages
    </footer>
  </div>

  <!-- 操作成功浮動提示 -->
  <div id="toast">✅ 操作成功！問卷內容已複製到剪貼簿</div>

  <script>
    function copySurveyResult() {
      const nickname = document.getElementById('nickname').value.trim();
      const watchYears = document.getElementById('watchYears').value;
      const favTeam = document.getElementById('favTeam').value.trim();
      const favPlayer = document.getElementById('favPlayer').value.trim() || '未填寫';
      const prediction = document.getElementById('prediction').value.trim() || '未填寫';

      // 必填檢查
      if (!nickname || !watchYears || !favTeam) {
        alert('請先填寫標示 * 號的必填欄位（稱呼、關注年資、支持球隊）！');
        return;
      }

      // 取得複選管道
      const channelNodes = document.querySelectorAll('input[name="channel"]:checked');
      const channels = Array.from(channelNodes).map(cb => cb.value);
      const channelText = channels.length > 0 ? channels.join('、') : '未選擇';

      // 取得單選階段
      const stageNode = document.querySelector('input[name="stage"]:checked');
      const stageText = stageNode ? stageNode.value : '未選擇';

      // 組合純文字報告
      const summary = [
        '【🏀 NBA 球迷調查問卷回覆】',
        '------------------------------',
        `1. 填答者稱呼：${nickname}`,
        `2. 關注 NBA 年資：${watchYears}`,
        `3. 最支持的球隊：${favTeam}`,
