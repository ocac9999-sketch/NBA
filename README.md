<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>客戶滿意度調查問卷</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
      background-color: #f4f7f6;
      color: #333;
      line-height: 1.6;
      margin: 0;
      padding: 20px;
    }
    .container {
      max-width: 720px;
      margin: 0 auto;
      background: #fff;
      padding: 30px 40px;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }
    h1 {
      text-align: center;
      color: #2c3e50;
      margin-bottom: 10px;
    }
    .intro {
      background-color: #eef5f9;
      padding: 15px 20px;
      border-left: 4px solid #3498db;
      border-radius: 4px;
      margin-bottom: 30px;
      font-size: 0.95em;
    }
    h2 {
      font-size: 1.2em;
      color: #2980b9;
      border-bottom: 2px solid #ecf0f1;
      padding-bottom: 8px;
      margin-top: 30px;
      margin-bottom: 15px;
    }
    .question {
      margin-bottom: 20px;
    }
    .question-title {
      font-weight: bold;
      margin-bottom: 10px;
      display: block;
    }
    .options label {
      display: block;
      margin-bottom: 8px;
      cursor: pointer;
    }
    .options input[type="radio"],
    .options input[type="checkbox"] {
      margin-right: 8px;
      transform: scale(1.1);
    }
    /* 量表表格樣式 */
    .table-wrapper {
      overflow-x: auto;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      min-width: 500px;
    }
    th, td {
      border: 1px solid #e0e0e0;
      padding: 12px 8px;
      text-align: center;
    }
    th {
      background-color: #f8f9fa;
      font-weight: 600;
      font-size: 0.9em;
    }
    td:first-child {
      text-align: left;
      width: 45%;
    }
    /* NPS 0-10 橫向評分 */
    .nps-scale {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 5px;
      margin-top: 10px;
    }
    .nps-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      background: #f8f9fa;
      padding: 8px 10px;
      border-radius: 6px;
      border: 1px solid #ddd;
      cursor: pointer;
      flex: 1;
      min-width: 35px;
    }
    .nps-item:hover {
      background: #e1f0fa;
    }
    .nps-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.85em;
      color: #666;
      margin-top: 5px;
    }
    /* 文字輸入框 */
    textarea {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-family: inherit;
      font-size: 0.95em;
      box-sizing: border-box;
      resize: vertical;
    }
    input[type="text"] {
      padding: 6px 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
      margin-left: 5px;
    }
    /* 送出按鈕 */
    .submit-btn {
      display: block;
      width: 100%;
      background-color: #3498db;
      color: white;
      border: none;
      padding: 14px;
      font-size: 1.1em;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 30px;
      transition: background-color 0.2s;
    }
    .submit-btn:hover {
      background-color: #2980b9;
    }
  </style>
</head>
<body>

<div class="container">
  <h1>客戶滿意度調查問卷</h1>
  <div class="intro">
    您好！感謝您撥冗填寫這份問卷。您的寶貴意見是我們持續進步的最大動力，本問卷採匿名方式進行，約需 2 分鐘即可完成。
  </div>

  <form id="surveyForm" onsubmit="handleSubmit(event)">
    
    <!-- 一、整體滿意度 -->
    <h2>一、整體滿意度</h2>
    <div class="question">
      <span class="question-title">1. 請問您對本次整體的體驗感到滿意嗎？ *</span>
      <div class="options">
        <label><input type="radio" name="overall" value="5" required> 非常滿意</label>
        <label><input type="radio" name="overall" value="4"> 滿意</label>
        <label><input type="radio" name="overall" value="3"> 普通</label>
        <label><input type="radio" name="overall" value="2"> 不滿意</label>
        <label><input type="radio" name="overall" value="1"> 非常不滿意</label>
      </div>
    </div>

    <!-- 二、各項指標評估 -->
    <h2>二、各項指標評估</h2>
    <div class="question">
      <span class="question-title">請針對以下項目，勾選最符合您感受的程度（1 為非常不滿意，5 為非常滿意）： *</span>
      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>評估項目</th>
              <th>1<br>(非常不滿意)</th>
              <th>2</th>
              <th>3<br>(普通)</th>
              <th>4</th>
              <th>5<br>(非常滿意)</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>產品／服務品質</strong>：符合我的期待與需求</td>
              <td><input type="radio" name="quality" value="1" required></td>
              <td><input type="radio" name="quality" value="2"></td>
              <td><input type="radio" name="quality" value="3"></td>
              <td><input type="radio" name="quality" value="4"></td>
              <td><input type="radio" name="quality" value="5"></td>
            </tr>
            <tr>
              <td><strong>價格合理性</strong>：整體性價比（CP值）合理</td>
              <td><input type="radio" name="price" value="1" required></td>
              <td><input type="radio" name="price" value="2"></td>
              <td><input type="radio" name="price" value="3"></td>
              <td><input type="radio" name="price" value="4"></td>
              <td><input type="radio" name="price" value="5"></td>
            </tr>
            <tr>
              <td><strong>服務人員態度</strong>：親切、專業且能有效解決問題</td>
              <td><input type="radio" name="staff" value="1" required></td>
              <td><input type="radio" name="staff" value="2"></td>
              <td><input type="radio" name="staff" value="3"></td>
              <td><input type="radio" name="staff" value="4"></td>
              <td><input type="radio" name="staff" value="5"></td>
            </tr>
            <tr>
              <td><strong>流程與效率</strong>：購買、預約或處理過程順暢無阻</td>
              <td><input type="radio" name="process" value="1" required></td>
              <td><input type="radio" name="process" value="2"></td>
              <td><input type="radio" name="process" value="3"></td>
              <td><input type="radio" name="process" value="4"></td>
              <td><input type="radio" name="process" value="5"></td>
            </tr>
            <tr>
              <td><strong>環境／介面體驗</strong>：實體環境舒適（或網站/App 操作直覺）</td>
              <td><input type="radio" name="environment" value="1" required></td>
              <td><input type="radio" name="environment" value="2"></td>
              <td><input type="radio" name="environment" value="3"></td>
              <td><input type="radio" name="environment" value="4"></td>
              <td><input type="radio" name="environment" value="5"></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 三、推薦意願與未來動向 -->
    <h2>三、推薦意願與未來動向</h2>
    <div class="question">
      <span class="question-title">2. 您有多大的意願將我們推薦給親朋好友？ *</span>
      <div class="nps-scale">
        <label class="nps-item"><span>0</span><input type="radio" name="nps" value="0" required></label>
        <label class="nps-item"><span>1</span><input type="radio" name="nps" value="1"></label>
        <label class="nps-item"><span>2</span><input type="radio" name="nps" value="2"></label>
        <label class="nps-item"><span>3</span><input type="radio" name="nps" value="3"></label>
        <label class="nps-item"><span>4</span><input type="radio" name="nps" value="4"></label>
        <label class="nps-item"><span>5</span><input type="radio" name="nps" value="5"></label>
        <label class="nps-item"><span>6</span><input type="radio" name="nps" value="6"></label>
        <label class="nps-item"><span>7</span><input type="radio" name="nps" value="7"></label>
        <label class="nps-item"><span>8</span><input type="radio" name="nps" value="8"></label>
        <label class="nps-item"><span>9</span><input type="radio" name="nps" value="9"></label>
        <label class="nps-item"><span>10</span><input type="radio" name="nps" value="10"></label>
      </div>
      <div class="nps-labels">
        <span>0 = 完全不願意</span>
        <span>10 = 非常願意</span>
      </div>
    </div>

    <div class="question">
      <span class="question-title">3. 未來若有機會，您是否會再次選擇我們的產品或服務？ *</span>
      <div class="options">
        <label><input type="radio" name="repurchase" value="definitely" required> 一定會</label>
        <label><input type="radio" name="repurchase" value="probably"> 可能會</label>
        <label><input type="radio" name="repurchase" value="not_sure"> 不一定</label>
        <label><input type="radio" name="repurchase" value="no"> 不會</label>
      </div>
    </div>

    <!-- 四、開放式建議 -->
    <h2>四、開放式建議（選填）</h2>
    <div class="question">
      <label class="question-title" for="positive_feedback">4. 本次體驗中，哪個部分讓您印象最深刻或最滿意？</label>
      <textarea id="positive_feedback" name="positive_feedback" rows="3" placeholder="請在此輸入您的想法..."></textarea>
    </div>

    <div class="question">
      <label class="question-title" for="improvement_feedback">5. 您認為我們有哪些地方可以做得更好？歡迎留下任何建議：</label>
      <textarea id="improvement_feedback" name="improvement_feedback" rows="3" placeholder="請在此輸入您的建議..."></textarea>
    </div>

    <!-- 五、基本資料 -->
    <h2>五、基本資料</h2>
    <div class="question">
      <span class="question-title">6. 請問您是如何得知我們的？（可複選）</span>
      <div class="options">
        <label><input type="checkbox" name="source" value="friend"> 親友推薦</label>
        <label><input type="checkbox" name="source" value="social"> 社群媒體（Facebook / Instagram / Threads 等）</label>
        <label><input type="checkbox" name="source" value="search"> 網路搜尋（Google）</label>
        <label><input type="checkbox" name="source" value="walk_in"> 實體店面路過</label>
        <label>
          <input type="checkbox" name="source" value="other"> 其他：
          <input type="text" name="source_other_text" placeholder="請說明">
        </label>
      </div>
    </div>

    <button type="submit" class="submit-btn">提交問卷</button>
  </form>
</div>

<script>
  function handleSubmit(event) {
    event.preventDefault(); // 防止頁面重新整理
    alert('感謝您的填寫！問卷已成功送出。');
    // 若要串接後端 API 或 Google Apps Script，可在此處加入 fetch() 程式碼
  }
</script>

</body>
</html>

