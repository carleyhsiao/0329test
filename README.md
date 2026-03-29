[index-2.html](https://github.com/user-attachments/files/26331447/index-2.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>客戶表單頁</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #f3f6fb;
      color: #1f2937;
    }
    .container {
      max-width: 980px;
      margin: 36px auto;
      padding: 20px;
    }
    .header, .card {
      background: #ffffff;
      border-radius: 20px;
      box-shadow: 0 10px 28px rgba(0,0,0,0.08);
      padding: 24px;
      margin-bottom: 20px;
    }
    h1, h2 {
      margin-top: 0;
      color: #111827;
    }
    .subtitle {
      color: #6b7280;
      line-height: 1.7;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 16px;
    }
    .full {
      grid-column: 1 / -1;
    }
    label {
      display: block;
      font-size: 14px;
      font-weight: 700;
      margin-bottom: 8px;
      color: #374151;
    }
    input, select, textarea {
      width: 100%;
      padding: 12px 14px;
      border: 1px solid #d1d5db;
      border-radius: 12px;
      font-size: 15px;
      background: #fff;
    }
    textarea {
      min-height: 110px;
      resize: vertical;
    }
    .actions {
      margin-top: 18px;
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }
    button {
      border: 0;
      border-radius: 12px;
      padding: 14px 18px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }
    .primary {
      background: #2563eb;
      color: white;
    }
    .secondary {
      background: #e5e7eb;
      color: #111827;
    }
    .success {
      background: #ecfdf5;
      color: #065f46;
      border-left: 5px solid #10b981;
      padding: 14px;
      border-radius: 12px;
      margin-top: 16px;
      display: none;
    }
    .preview {
      background: #f9fafb;
      border: 1px dashed #cbd5e1;
      border-radius: 16px;
      padding: 18px;
      line-height: 1.8;
      white-space: pre-line;
    }
    .hint {
      font-size: 13px;
      color: #6b7280;
      margin-top: 6px;
    }
    @media (max-width: 640px) {
      .container { margin: 20px auto; padding: 14px; }
      .header, .card { padding: 18px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>客戶表單頁 📝</h1>
      <p class="subtitle">這是一個可直接修改使用的客戶資料收集頁。適合用於保險諮詢、需求訪談、初步名單蒐集或財務規劃前置表單。</p>
    </div>

    <div class="card">
      <h2>基本資料</h2>
      <div class="grid">
        <div>
          <label for="name">姓名</label>
          <input id="name" type="text" placeholder="請輸入姓名" />
        </div>
        <div>
          <label for="gender">性別</label>
          <select id="gender">
            <option value="">請選擇</option>
            <option>女</option>
            <option>男</option>
            <option>其他</option>
          </select>
        </div>
        <div>
          <label for="age">年齡</label>
          <input id="age" type="number" placeholder="例如 35" />
        </div>
        <div>
          <label for="phone">聯絡電話</label>
          <input id="phone" type="tel" placeholder="例如 0912-345-678" />
        </div>
        <div>
          <label for="line">LINE ID</label>
          <input id="line" type="text" placeholder="請輸入 LINE ID" />
        </div>
        <div>
          <label for="job">職業</label>
          <input id="job" type="text" placeholder="請輸入職業" />
        </div>
      </div>
    </div>

    <div class="card">
      <h2>需求與現況</h2>
      <div class="grid">
        <div>
          <label for="marital">婚姻狀況</label>
          <select id="marital">
            <option value="">請選擇</option>
            <option>未婚</option>
            <option>已婚</option>
            <option>離婚</option>
            <option>其他</option>
          </select>
        </div>
        <div>
          <label for="children">是否有小孩</label>
          <select id="children">
            <option value="">請選擇</option>
            <option>有</option>
            <option>無</option>
          </select>
        </div>
        <div>
          <label for="income">月收入</label>
          <input id="income" type="number" placeholder="例如 50000" />
        </div>
        <div>
          <label for="budget">預算範圍</label>
          <input id="budget" type="text" placeholder="例如 每月 3000~5000" />
        </div>
        <div>
          <label for="goal">主要需求</label>
          <select id="goal">
            <option value="">請選擇</option>
            <option>醫療保障</option>
            <option>重大疾病</option>
            <option>壽險責任</option>
            <option>退休規劃</option>
            <option>子女教育金</option>
            <option>資產傳承</option>
          </select>
        </div>
        <div>
          <label for="insured">目前是否已有保險</label>
          <select id="insured">
            <option value="">請選擇</option>
            <option>有</option>
            <option>無</option>
            <option>不確定</option>
          </select>
        </div>
        <div class="full">
          <label for="notes">補充說明</label>
          <textarea id="notes" placeholder="例如：希望先補醫療缺口、已有公司團保、近期想做家庭責任規劃等"></textarea>
          <div class="hint">這裡可填寫你的重點需求、目前保障缺口或希望進一步討論的內容。</div>
        </div>
      </div>

      <div class="actions">
        <button class="primary" onclick="submitForm()">送出表單</button>
        <button class="secondary" onclick="clearForm()">清除重填</button>
      </div>
      <div id="successBox" class="success">表單已完成，下面已自動整理成客戶摘要。</div>
    </div>

    <div class="card">
      <h2>客戶摘要預覽</h2>
      <div id="preview" class="preview">尚未送出表單</div>
    </div>
  </div>

  <script>
    function getValue(id) {
      return document.getElementById(id).value.trim();
    }

    function submitForm() {
      const data = {
        name: getValue('name'),
        gender: getValue('gender'),
        age: getValue('age'),
        phone: getValue('phone'),
        line: getValue('line'),
        job: getValue('job'),
        marital: getValue('marital'),
        children: getValue('children'),
        income: getValue('income'),
        budget: getValue('budget'),
        goal: getValue('goal'),
        insured: getValue('insured'),
        notes: getValue('notes')
      };

      if (!data.name || !data.phone || !data.goal) {
        alert('請至少填寫：姓名、聯絡電話、主要需求');
        return;
      }

      const preview = `
客戶姓名：${data.name}
性別：${data.gender || '未填寫'}
年齡：${data.age || '未填寫'}
聯絡電話：${data.phone}
LINE ID：${data.line || '未填寫'}
職業：${data.job || '未填寫'}
婚姻狀況：${data.marital || '未填寫'}
是否有小孩：${data.children || '未填寫'}
月收入：${data.income ? 'NT$ ' + Number(data.income).toLocaleString() : '未填寫'}
預算範圍：${data.budget || '未填寫'}
主要需求：${data.goal}
目前是否已有保險：${data.insured || '未填寫'}
補充說明：${data.notes || '無'}
      `;

      document.getElementById('preview').textContent = preview.trim();
      document.getElementById('successBox').style.display = 'block';
    }

    function clearForm() {
      ['name','gender','age','phone','line','job','marital','children','income','budget','goal','insured','notes'].forEach(id => {
        document.getElementById(id).value = '';
      });
      document.getElementById('preview').textContent = '尚未送出表單';
      document.getElementById('successBox').style.display = 'none';
    }
  </script>
</body>
</html>
