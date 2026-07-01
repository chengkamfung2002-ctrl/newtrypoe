<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>第24章 成本分類遊戲 / Chapter 24 Cost Classification Game</title>
<style>
  *{box-sizing:border-box;}
  body{font-family:"Noto Sans TC",Arial,sans-serif;background:#f4f7fb;margin:0;padding:0;color:#222;}
  header{background:#2b6cb0;color:#fff;padding:16px;text-align:center;position:relative;}
  #langToggle{position:absolute;top:12px;left:12px;background:#fff;color:#2b6cb0;border:none;
    padding:8px 12px;border-radius:20px;cursor:pointer;font-weight:bold;font-size:13px;}
  header h1{font-size:20px;margin:8px 0;}
  header p{font-size:14px;margin:4px 0;}
  nav{display:flex;flex-wrap:wrap;justify-content:center;background:#1a4e8a;}
  nav button{background:none;border:none;color:#fff;padding:12px 14px;cursor:pointer;font-size:14px;flex:1 1 auto;min-width:110px;}
  nav button.active{background:#2b6cb0;font-weight:bold;}
  section{display:none;max-width:900px;margin:16px auto;padding:16px;background:#fff;border-radius:10px;
    box-shadow:0 2px 8px rgba(0,0,0,0.08);}
  section.active{display:block;}
  h2{color:#2b6cb0;font-size:18px;}
  .flashcard{background:#ebf8ff;border:1px solid #90cdf4;border-radius:10px;padding:18px;margin:10px 0;
    cursor:pointer;min-height:50px;display:flex;align-items:center;justify-content:center;
    text-align:center;transition:0.3s;font-size:14px;}
  .flashcard:hover{background:#bee3f8;}
  .quiz-q{margin-bottom:10px;font-weight:bold;font-size:15px;}
  .quiz-opt{display:block;width:100%;text-align:left;padding:10px;margin:5px 0;border:1px solid #ccc;
    border-radius:6px;background:#fafafa;cursor:pointer;font-size:14px;}
  .quiz-opt:hover{background:#edf2f7;}
  .quiz-opt.correct{background:#c6f6d5;border-color:#38a169;}
  .quiz-opt.wrong{background:#fed7d7;border-color:#e53e3e;}
  #score{font-weight:bold;color:#fff;background:#1a4e8a;padding:4px 10px;border-radius:12px;}
  input[type=number]{padding:8px;width:130px;border-radius:6px;border:1px solid #ccc;font-size:14px;}
  .btn{background:#2b6cb0;color:#fff;border:none;padding:10px 16px;border-radius:6px;cursor:pointer;
    margin-top:10px;font-size:14px;}
  .btn:hover{background:#1a4e8a;}
  .btn:disabled{background:#aaa;cursor:not-allowed;}
  .feedback{margin-top:10px;font-weight:bold;}
  .table-wrap{overflow-x:auto;}
  table{border-collapse:collapse;width:100%;margin-top:10px;min-width:340px;}
  td,th{border:1px solid #ddd;padding:8px;text-align:center;font-size:13px;}
  th{background:#edf2f7;}
  label{display:inline-block;margin:6px 0;font-size:14px;}
  .instructions{font-size:14px;color:#444;}

  /* ---- Tree diagram (pure CSS org chart) ---- */
  .tree{text-align:center;overflow-x:auto;margin:20px 0;}
  .tree ul{padding-top:20px;position:relative;display:flex;justify-content:center;padding-left:0;margin:0;}
  .tree li{display:inline-block;list-style-type:none;position:relative;padding:20px 8px 0 8px;}
  .tree li::before,.tree li::after{
    content:'';position:absolute;top:0;right:50%;border-top:2px solid #b8c7d9;width:50%;height:20px;}
  .tree li::after{right:auto;left:50%;border-left:2px solid #b8c7d9;}
  .tree li:only-child::after,.tree li:only-child::before{display:none;}
  .tree li:only-child{padding-top:0;}
  .tree li:first-child::before,.tree li:last-child::after{border:0 none;}
  .tree li:last-child::before{border-right:2px solid #b8c7d9;border-radius:0 5px 0 0;}
  .tree li:first-child::after{border-radius:5px 0 0 0;}
  .tree ul ul::before{content:'';position:absolute;top:0;left:50%;border-left:2px solid #b8c7d9;width:0;height:20px;}
  .tree .box{border:2px solid #2b6cb0;padding:8px 10px;text-decoration:none;color:#1a4e8a;
    font-size:12px;display:inline-block;border-radius:8px;background:#ebf8ff;font-weight:bold;white-space:nowrap;}
  .tree .box.root{background:#2b6cb0;color:#fff;}
  .tree-caption{font-size:12px;color:#c05621;margin-top:6px;}

  .tree-quiz-box{background:#fffaf0;border:1px solid #f6c453;border-radius:10px;padding:16px;margin-top:16px;}
  .tree-item-text{font-size:16px;font-weight:bold;margin-bottom:12px;text-align:center;color:#333;}
  .stage-btns{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;}
  .stage-btn{flex:1;min-width:130px;padding:12px;border-radius:8px;border:2px solid #2b6cb0;
    background:#fff;color:#2b6cb0;font-weight:bold;cursor:pointer;font-size:14px;}
  .stage-btn:hover{background:#ebf8ff;}
  .stage-btn.correct{background:#c6f6d5;border-color:#38a169;color:#22543d;}
  .stage-btn.wrong{background:#fed7d7;border-color:#e53e3e;color:#742a2a;}
  .stage-btn:disabled{cursor:not-allowed;opacity:0.6;}
  .stage2-wrap{margin-top:14px;}
  .progress-label{text-align:center;font-size:13px;color:#666;margin-bottom:8px;}

  /* ---- Cost Behaviour Table Exercise ---- */
  .behaviour-row{border:1px solid #e2e8f0;border-radius:10px;padding:12px;margin-top:14px;background:#fafcff;}
  .behaviour-row-title{font-weight:bold;font-size:15px;margin-bottom:8px;color:#1a4e8a;}
  .behaviour-btns{display:flex;gap:6px;flex-wrap:wrap;}
  .behaviour-btn{flex:1 1 21%;min-width:80px;padding:10px 6px;border-radius:8px;border:2px solid #2b6cb0;
    background:#fff;color:#2b6cb0;font-weight:bold;cursor:pointer;font-size:12.5px;}
  .behaviour-btn:hover{background:#ebf8ff;}
  .behaviour-btn.correct{background:#c6f6d5;border-color:#38a169;color:#22543d;}
  .behaviour-btn.wrong{background:#fed7d7;border-color:#e53e3e;color:#742a2a;}
  .behaviour-btn:disabled{cursor:not-allowed;opacity:0.6;}
  .behaviour-explain{margin-top:8px;font-size:13px;color:#555;background:#fff8e1;padding:8px 10px;
    border-radius:6px;display:none;}

  @media (max-width:600px){
    header h1{font-size:17px;}
    nav button{font-size:12px;padding:10px 6px;min-width:80px;}
    section{margin:10px 6px;padding:12px;}
    .tree .box{font-size:10px;padding:6px 6px;}
    .behaviour-btn{font-size:11px;min-width:70px;flex:1 1 45%;}
  }
</style>
</head>
<body>

<header>
  <button id="langToggle" onclick="toggleLang()">EN / 中文</button>
  <h1 data-i18n="pageTitle">📊 第24章：成本分類、概念及專門用語</h1>
  <p data-i18n="pageSubtitle">BAFS 互動練習網站</p>
  <p><span data-i18n="scoreLabel">總分：</span><span id="score">0</span></p>
</header>

<nav>
  <button class="tab-btn active" onclick="showTab('tree', this)" data-i18n="navTree">🌳 LABUBU成本樹</button>
  <button class="tab-btn" onclick="showTab('behaviour', this)" data-i18n="navBehaviour">🔍 成本習性判斷</button>
  <button class="tab-btn" onclick="showTab('highlow', this)" data-i18n="navHighlow">📈 高低法練習</button>
  <button class="tab-btn" onclick="showTab('cards', this)" data-i18n="navCards">🃏 概念卡</button>
  <button class="tab-btn" onclick="showTab('dse', this)" data-i18n="navDse">🎯 DSE 測驗站</button>
</nav>

<!-- 1. TREE DIAGRAM GAME -->
<section id="tree" class="active">
  <h2 data-i18n="treeTitle">🧸 LABUBU工廠成本樹狀圖挑戰</h2>
  <p class="instructions" data-i18n="treeInstr">
    Pop Mart 生產 LABUBU 公仔涉及好多唔同成本。參考下面嘅樹狀圖，然後為每項成本分類：先判斷屬於「製造成本」定「非製造成本」，如果係製造成本，再判斷係「直接」定「間接」。
  </p>

  <div class="tree">
    <ul>
      <li>
        <span class="box root" data-i18n="treeCost">成本</span>
        <ul>
          <li>
            <span class="box" data-i18n="treeMfg">製造成本</span>
            <ul>
              <li><span class="box" data-i18n="treeDirectMfg">直接製造成本<br>(主要成本)</span></li>
              <li><span class="box" data-i18n="treeIndirectMfg">間接製造成本</span></li>
            </ul>
          </li>
          <li>
            <span class="box" data-i18n="treeNonMfg">非製造成本</span>
            <ul>
              <li><span class="box" data-i18n="treeAdmin">行政費用</span></li>
              <li><span class="box" data-i18n="treeSelling">銷售及分銷費用</span></li>
              <li><span class="box" data-i18n="treeRD">研究及開發費用</span></li>
              <li><span class="box" data-i18n="treeFinance">融資成本</span></li>
            </ul>
          </li>
        </ul>
      </li>
    </ul>
  </div>
  <p class="tree-caption" data-i18n="treeCaption1">👉 直接製造成本 + 間接製造成本 = 產品成本</p>
  <p class="tree-caption" data-i18n="treeCaption2">👉 行政 + 銷售及分銷 + 研發 + 融資 = 期間成本</p>

  <div class="tree-quiz-box">
    <p class="progress-label" id="tree-progress"></p>
    <p class="tree-item-text" id="tree-item-text"></p>

    <div class="stage-btns" id="stage1-btns">
      <button class="stage-btn" onclick="chooseStage1('mfg')" data-i18n="stage1Mfg">製造成本</button>
      <button class="stage-btn" onclick="chooseStage1('nonmfg')" data-i18n="stage1NonMfg">非製造成本</button>
    </div>

    <div class="stage2-wrap" id="stage2-wrap" style="display:none;">
      <p style="text-align:center;font-weight:bold;margin-bottom:8px;" data-i18n="stage2Prompt">屬於製造成本！請再判斷：</p>
      <div class="stage-btns" id="stage2-btns">
        <button class="stage-btn" onclick="chooseStage2('direct')" data-i18n="stage2Direct">直接製造成本</button>
        <button class="stage-btn" onclick="chooseStage2('indirect')" data-i18n="stage2Indirect">間接製造成本</button>
      </div>
    </div>

    <p class="feedback" id="tree-feedback"></p>
    <button class="btn" id="tree-next-btn" style="display:none;" onclick="nextTreeQ()" data-i18n="nextBtn">下一題 ➜</button>
  </div>
</section>

<!-- 2. COST BEHAVIOUR TABLE EXERCISE -->
<section id="behaviour">
  <h2 data-i18n="behaviourTitle">🔍 成本習性判斷：固定 / 梯級 / 變動 / 混合成本</h2>
  <p class="instructions" data-i18n="behaviourInstr">
    新尼公司於 2019 年推出一款新產品，過去四季的成本資料如下。請根據數據判斷每項成本屬於「固定成本」、「梯級成本」、「變動成本」定「混合成本」。
  </p>

  <div class="table-wrap">
    <table id="behaviourTable"></table>
  </div>

  <div id="behaviour-rows"></div>

  <button class="btn" onclick="resetBehaviour()" data-i18n="resetBtn">🔄 重新開始</button>
</section>

<!-- 3. HIGH-LOW METHOD -->
<section id="highlow">
  <h2 data-i18n="highlowTitle">高低法（High-Low Method）練習</h2>
  <p class="instructions" data-i18n="highlowInstr">
    下表列出了多個月份的作業水平與成本資料。請自行找出最高及最低作業水平，計算單位變動成本及總固定成本。
  </p>
  <div class="table-wrap">
    <table id="hlTable"></table>
  </div>
  <br>
  <label><span data-i18n="hlVarLabel">單位變動成本 $</span> <input type="number" id="ansVar" step="0.01"></label><br>
  <label><span data-i18n="hlFixedLabel">總固定成本 $</span> <input type="number" id="ansFixed"></label><br>
  <button class="btn" onclick="checkHighLow()" data-i18n="checkBtn">✅ 檢查答案</button>
  <p class="feedback" id="highlow-feedback"></p>
  <button class="btn" onclick="randomHighLow()" data-i18n="newQBtn">🎲 產生新題目</button>
</section>

<!-- 4. FLASHCARDS -->
<section id="cards">
  <h2 data-i18n="cardsTitle">概念卡：點擊卡片查看定義</h2>
  <div id="flashcard-container"></div>
  <button class="btn" onclick="renderCards()" data-i18n="shuffleBtn">🔀 重新洗牌</button>
</section>

<!-- 5. DSE QUIZ -->
<section id="dse">
  <h2 data-i18n="dseTitle">DSE 概念 MC 測驗</h2>
  <div id="dse-quiz"></div>
  <button class="btn" onclick="nextDseQ()" data-i18n="nextBtn">下一題 ➜</button>
</section>

<script>
/* ========================= LANGUAGE ========================= */
let lang = 'zh';
const UI = {
  zh:{
    pageTitle:"📊 第24章：成本分類、概念及專門用語",
    pageSubtitle:"BAFS 互動練習網站",
    scoreLabel:"總分：",
    navTree:"🌳 LABUBU成本樹", navBehaviour:"🔍 成本習性判斷", navHighlow:"📈 高低法練習",
    navCards:"🃏 概念卡", navDse:"🎯 DSE 測驗站",
    nextBtn:"下一題 ➜", resetBtn:"🔄 重新開始",
    highlowTitle:"高低法（High-Low Method）練習",
    highlowInstr:"下表列出了多個月份的作業水平與成本資料。請自行找出最高及最低作業水平，計算單位變動成本及總固定成本。",
    hlVarLabel:"單位變動成本 $", hlFixedLabel:"總固定成本 $",
    checkBtn:"✅ 檢查答案", newQBtn:"🎲 產生新題目",
    treeTitle:"🧸 LABUBU工廠成本樹狀圖挑戰",
    treeInstr:"Pop Mart 生產 LABUBU 公仔涉及好多唔同成本。參考下面嘅樹狀圖，然後為每項成本分類：先判斷屬於「製造成本」定「非製造成本」，如果係製造成本，再判斷係「直接」定「間接」。",
    treeCost:"成本", treeMfg:"製造成本", treeDirectMfg:"直接製造成本<br>(主要成本)",
    treeIndirectMfg:"間接製造成本", treeNonMfg:"非製造成本", treeAdmin:"行政費用",
    treeSelling:"銷售及分銷費用", treeRD:"研究及開發費用", treeFinance:"融資成本",
    treeCaption1:"👉 直接製造成本 + 間接製造成本 = 產品成本",
    treeCaption2:"👉 行政 + 銷售及分銷 + 研發 + 融資 = 期間成本",
    stage1Mfg:"製造成本", stage1NonMfg:"非製造成本",
    stage2Prompt:"屬於製造成本！請再判斷：",
    stage2Direct:"直接製造成本", stage2Indirect:"間接製造成本",
    dseTitle:"DSE 概念 MC 測驗",
    cardsTitle:"概念卡：點擊卡片查看定義",
    shuffleBtn:"🔀 重新洗牌",
    behaviourTitle:"🔍 成本習性判斷：固定 / 梯級 / 變動 / 混合成本",
    behaviourInstr:"新尼公司於 2019 年推出一款新產品，過去四季的成本資料如下。請根據數據判斷每項成本屬於「固定成本」、「梯級成本」、「變動成本」定「混合成本」。",
    quarterLabel:"季度", activityLevelLabel:"作業水平（件）",
    btnFixed:"固定成本", btnStep:"梯級成本", btnVariable:"變動成本", btnMixed:"混合成本",
    hlCorrect:"✅ 完全正確！",
    hlWrongPrefix:"正確答案：單位變動成本 $",
    hlWrongMid:"，總固定成本 $",
    month:"月份", activity:"作業水平", cost:"成本 ($)",
    treeCorrectFull:"✅ 完全正確！",
    treeWrongStage1Prefix:"❌ 唔啱！正確分類係：",
    treeWrongStage2Prefix:"❌ 第一步啱，但第二步錯咗！正確係：",
    labelMfg:"製造成本", labelNonMfg:"非製造成本", labelDirect:"直接製造成本", labelIndirect:"間接製造成本",
    progressLabel:"題目 ",
    correctMsg:"✅ 答對了！", wrongMsg:"❌ 答錯了，睇下面解釋！"
  },
  en:{
    pageTitle:"📊 Chapter 24: Cost Classification, Concepts & Terminology",
    pageSubtitle:"BAFS Interactive Practice Website",
    scoreLabel:"Score: ",
    navTree:"🌳 LABUBU Cost Tree", navBehaviour:"🔍 Cost Behaviour", navHighlow:"📈 High-Low Practice",
    navCards:"🃏 Concept Cards", navDse:"🎯 DSE Quiz Zone",
    nextBtn:"Next ➜", resetBtn:"🔄 Reset",
    highlowTitle:"High-Low Method Practice",
    highlowInstr:"The table below shows activity levels and costs for several months. Identify the highest and lowest activity levels yourself, then calculate the variable cost per unit and total fixed cost.",
    hlVarLabel:"Variable cost per unit $", hlFixedLabel:"Total fixed cost $",
    checkBtn:"✅ Check Answer", newQBtn:"🎲 New Question",
    treeTitle:"🧸 LABUBU Factory Cost Tree Challenge",
    treeInstr:"Making Pop Mart LABUBU dolls involves many kinds of costs. Refer to the tree diagram below, then classify each cost: first decide if it's a Manufacturing Cost or Non-manufacturing Cost, then (if manufacturing) whether it's Direct or Indirect.",
    treeCost:"Cost", treeMfg:"Manufacturing Cost", treeDirectMfg:"Direct Mfg Cost<br>(Prime Cost)",
    treeIndirectMfg:"Indirect Mfg Cost", treeNonMfg:"Non-manufacturing Cost", treeAdmin:"Admin Expenses",
    treeSelling:"Selling & Distribution", treeRD:"R&D Expenses", treeFinance:"Finance Costs",
    treeCaption1:"👉 Direct + Indirect Mfg Cost = Product Cost",
    treeCaption2:"👉 Admin + Selling + R&D + Finance = Period Cost",
    stage1Mfg:"Manufacturing Cost", stage1NonMfg:"Non-manufacturing Cost",
    stage2Prompt:"It's a manufacturing cost! Now decide:",
    stage2Direct:"Direct Mfg Cost", stage2Indirect:"Indirect Mfg Cost",
    dseTitle:"DSE Concept MC Quiz",
    cardsTitle:"Concept Cards: Tap a card to reveal its definition",
    shuffleBtn:"🔀 Shuffle",
    behaviourTitle:"🔍 Cost Behaviour: Fixed / Step / Variable / Mixed",
    behaviourInstr:"Sunny Company launched a new product in 2019. The cost data for the past 4 quarters is shown below. Classify each cost item as Fixed, Step, Variable, or Mixed cost based on the data.",
    quarterLabel:"Quarter", activityLevelLabel:"Activity Level (units)",
    btnFixed:"Fixed Cost", btnStep:"Step Cost", btnVariable:"Variable Cost", btnMixed:"Mixed Cost",
    hlCorrect:"✅ Perfectly correct!",
    hlWrongPrefix:"Correct answer: Variable cost/unit $",
    hlWrongMid:", Total fixed cost $",
    month:"Month", activity:"Activity Level", cost:"Cost ($)",
    treeCorrectFull:"✅ Fully correct!",
    treeWrongStage1Prefix:"❌ Wrong! Correct classification: ",
    treeWrongStage2Prefix:"❌ Step 1 correct, but Step 2 wrong! Correct: ",
    labelMfg:"Manufacturing Cost", labelNonMfg:"Non-manufacturing Cost", labelDirect:"Direct Mfg Cost", labelIndirect:"Indirect Mfg Cost",
    progressLabel:"Question ",
    correctMsg:"✅ Correct!", wrongMsg:"❌ Wrong, see explanation below!"
  }
};
function t(key){ return UI[lang][key]; }
function applyStaticText(){
  document.querySelectorAll('[data-i18n]').forEach(el=>{
    const key = el.getAttribute('data-i18n');
    el.innerHTML = t(key);
  });
}
function toggleLang(){
  lang = (lang==='zh') ? 'en' : 'zh';
  applyStaticText();
  renderCards();
  renderDseQ();
  renderHighLowTable();
  renderTreeQ();
  renderBehaviourTable();
  renderBehaviourRows();
}

let score = 0;
function addScore(n){score += n; document.getElementById('score').innerText = score;}

function showTab(id, btn){
  document.querySelectorAll('section').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  btn.classList.add('active');
}
function shuffle(arr){return arr.slice().sort(()=>Math.random()-0.5);}

/* ============ 1. LABUBU COST TREE GAME ============ */
const treeBank = [
  {zh:"製作LABUBU公仔的毛絨布料", en:"Plush fabric used to make LABUBU dolls", category:"direct"},
  {zh:"縫製LABUBU公仔工人的工資", en:"Wages of workers sewing LABUBU dolls", category:"direct"},
  {zh:"LABUBU設計師的版權費（每件公仔計算）", en:"Royalty fee paid to the LABUBU designer (per unit)", category:"direct"},
  {zh:"運送布料到工廠的運費（原材料運費）", en:"Freight cost of transporting fabric to the factory", category:"direct"},
  {zh:"工廠管工的薪金", en:"Factory supervisor's salary", category:"indirect"},
  {zh:"生產機器使用的潤滑油", en:"Lubricant oil for production machines", category:"indirect"},
  {zh:"生產機器的折舊", en:"Depreciation of production machines", category:"indirect"},
  {zh:"廠房租金", en:"Factory rent", category:"indirect"},
  {zh:"儲存原材料倉庫的租金", en:"Rent of warehouse for storing raw materials", category:"indirect"},
  {zh:"銷售人員的佣金", en:"Salesperson's commission", category:"non"},
  {zh:"商業登記費", en:"Business registration fee", category:"non"},
  {zh:"運送LABUBU成品到門市的貨車折舊", en:"Depreciation of trucks delivering finished LABUBU dolls to stores", category:"non"},
  {zh:"儲存LABUBU成品倉庫的租金", en:"Rent of warehouse for storing finished LABUBU dolls", category:"non"},
  {zh:"LABUBU廣告費", en:"LABUBU advertising expense", category:"non"},
];
let treeOrder = [];
let treeIdx = 0;

function initTreeOrder(){
  treeOrder = shuffle(treeBank.map((_,i)=>i));
  treeIdx = 0;
}
function currentTreeItem(){
  return treeBank[treeOrder[treeIdx]];
}
function renderTreeQ(){
  if(treeOrder.length === 0) initTreeOrder();
  const item = currentTreeItem();
  document.getElementById('tree-progress').innerText = `${t('progressLabel')}${treeIdx+1} / ${treeOrder.length}`;
  document.getElementById('tree-item-text').innerText = item[lang];
  document.getElementById('tree-feedback').innerText = '';
  document.getElementById('tree-next-btn').style.display = 'none';
  document.getElementById('stage2-wrap').style.display = 'none';
  document.querySelectorAll('#stage1-btns .stage-btn').forEach(b=>{
    b.disabled = false; b.classList.remove('correct','wrong');
  });
  document.querySelectorAll('#stage2-btns .stage-btn').forEach(b=>{
    b.disabled = false; b.classList.remove('correct','wrong');
  });
}
function chooseStage1(choice){
  const item = currentTreeItem();
  const correctStage1 = (item.category === 'non') ? 'nonmfg' : 'mfg';
  document.querySelectorAll('#stage1-btns .stage-btn').forEach(b=>b.disabled=true);
  const btns = document.querySelectorAll('#stage1-btns .stage-btn');
  const chosenBtn = choice === 'mfg' ? btns[0] : btns[1];

  if(choice === correctStage1){
    chosenBtn.classList.add('correct');
    if(choice === 'mfg'){
      document.getElementById('stage2-wrap').style.display = 'block';
    } else {
      addScore(2);
      document.getElementById('tree-feedback').innerText = t('treeCorrectFull');
      document.getElementById('tree-next-btn').style.display = 'inline-block';
    }
  } else {
    chosenBtn.classList.add('wrong');
    const correctBtn = correctStage1 === 'mfg' ? btns[0] : btns[1];
    correctBtn.classList.add('correct');
    const correctLabel = correctStage1 === 'mfg' ? t('labelMfg') : t('labelNonMfg');
    document.getElementById('tree-feedback').innerText = t('treeWrongStage1Prefix') + correctLabel;
    document.getElementById('tree-next-btn').style.display = 'inline-block';
  }
}
function chooseStage2(choice){
  const item = currentTreeItem();
  document.querySelectorAll('#stage2-btns .stage-btn').forEach(b=>b.disabled=true);
  const btns = document.querySelectorAll('#stage2-btns .stage-btn');
  const chosenBtn = choice === 'direct' ? btns[0] : btns[1];

  if(choice === item.category){
    chosenBtn.classList.add('correct');
    addScore(2);
    document.getElementById('tree-feedback').innerText = t('treeCorrectFull');
  } else {
    chosenBtn.classList.add('wrong');
    const correctBtn = item.category === 'direct' ? btns[0] : btns[1];
    correctBtn.classList.add('correct');
    const correctLabel = item.category === 'direct' ? t('labelDirect') : t('labelIndirect');
    document.getElementById('tree-feedback').innerText = t('treeWrongStage2Prefix') + correctLabel;
  }
  document.getElementById('tree-next-btn').style.display = 'inline-block';
}
function nextTreeQ(){
  treeIdx++;
  if(treeIdx >= treeOrder.length){
    initTreeOrder();
  }
  renderTreeQ();
}
initTreeOrder();
renderTreeQ();

/* ============ 2. COST BEHAVIOUR TABLE EXERCISE ============ */
const behaviourActivity = [3000, 6000, 12000, 11000];
const behaviourItems = [
  {
    zh:"直接原料", en:"Direct materials",
    data:[3600,7200,14400,13200],
    correct:"variable",
    explain:{
      zh:"每單位成本固定為 $1.2（3,600÷3,000 = 7,200÷6,000 = 14,400÷12,000 = 13,200÷11,000 = $1.2），總成本隨產量成正比變動，屬於變動成本。",
      en:"Cost per unit is constant at $1.2 (e.g. 3,600÷3,000 = 13,200÷11,000 = $1.2). Total cost changes in proportion to activity level, so it's a variable cost."
    }
  },
  {
    zh:"直接人工", en:"Direct labour",
    data:[6000,12000,24000,22000],
    correct:"variable",
    explain:{
      zh:"每單位成本固定為 $2（6,000÷3,000 = 12,000÷6,000 = 24,000÷12,000 = 22,000÷11,000 = $2），總成本隨產量成正比變動，屬於變動成本。",
      en:"Cost per unit is constant at $2 (e.g. 6,000÷3,000 = 22,000÷11,000 = $2). Total cost changes in proportion to activity level, so it's a variable cost."
    }
  },
  {
    zh:"機器折舊", en:"Machine depreciation",
    data:[3000,3000,3000,3000],
    correct:"fixed",
    explain:{
      zh:"不論產量多少，總成本一直維持在 $3,000，喺任何作業水平下都完全不變，屬於典型的固定成本。",
      en:"Regardless of the activity level, the total cost always stays at $3,000 — it never changes at any level, so it's a typical fixed cost."
    }
  },
  {
    zh:"租金費用", en:"Rent expense",
    data:[7000,7000,10000,10000],
    correct:"step",
    explain:{
      zh:"租金在較低產量（3,000及6,000件）時維持$7,000，但當產量上升至12,000件時，租金跳升至$10,000（可能因為需要租用更大廠房），之後在11,000件時亦維持$10,000。呢種「喺某範圍內不變，但超出範圍就會跳升」的模式，正正係梯級成本嘅特徵，與機器折舊嗰種「完全唔變」的固定成本唔同。",
      en:"Rent stays at $7,000 for lower activity levels (3,000 & 6,000 units), then jumps to $10,000 once activity reaches 12,000 units (perhaps needing a larger factory), staying at $10,000 for 11,000 units too. This 'constant within a range, then jumps' pattern is the defining feature of a step cost — different from machine depreciation, which never changes at all."
    }
  },
  {
    zh:"電費", en:"Electricity",
    data:[2600,4700,9800,10000],
    correct:"mixed",
    explain:{
      zh:"電費隨產量增加而上升，但增幅並不成正比（每單位成本並不固定），也不是完全不變，所以屬於混合成本（半變動成本）。要拆分固定與變動部分，可用高低法計算。",
      en:"Electricity increases with activity level, but not in exact proportion (cost per unit isn't constant), and it's not fully fixed either. So it's a mixed (semi-variable) cost — the high-low method can be used to split it into fixed and variable parts."
    }
  }
];

function renderBehaviourTable(){
  const table = document.getElementById('behaviourTable');
  let html = `<tr><th>${t('quarterLabel')}</th><th>Q1</th><th>Q2</th><th>Q3</th><th>Q4</th></tr>`;
  html += `<tr><th>${t('activityLevelLabel')}</th>`;
  behaviourActivity.forEach(a=> html += `<td>${a.toLocaleString()}</td>`);
  html += `</tr>`;
  behaviourItems.forEach(item=>{
    html += `<tr><th>${item[lang]}</th>`;
    item.data.forEach(v=> html += `<td>$${v.toLocaleString()}</td>`);
    html += `</tr>`;
  });
  table.innerHTML = html;
}

function renderBehaviourRows(){
  const container = document.getElementById('behaviour-rows');
  container.innerHTML = '';
  behaviourItems.forEach((item, idx)=>{
    const row = document.createElement('div');
    row.className = 'behaviour-row';
    row.innerHTML = `
      <div class="behaviour-row-title">${item[lang]}</div>
      <div class="behaviour-btns" id="behaviour-btns-${idx}">
        <button class="behaviour-btn" onclick="chooseBehaviour(${idx},'fixed')">${t('btnFixed')}</button>
        <button class="behaviour-btn" onclick="chooseBehaviour(${idx},'step')">${t('btnStep')}</button>
        <button class="behaviour-btn" onclick="chooseBehaviour(${idx},'variable')">${t('btnVariable')}</button>
        <button class="behaviour-btn" onclick="chooseBehaviour(${idx},'mixed')">${t('btnMixed')}</button>
      </div>
      <div class="behaviour-explain" id="behaviour-explain-${idx}"></div>
    `;
    container.appendChild(row);
  });
}

function chooseBehaviour(idx, choice){
  const item = behaviourItems[idx];
  const btnGroup = document.getElementById('behaviour-btns-'+idx);
  const btns = btnGroup.querySelectorAll('.behaviour-btn');
  const order = ['fixed','step','variable','mixed'];
  btns.forEach(b=>b.disabled = true);
  const chosenBtn = btns[order.indexOf(choice)];
  const correctBtn = btns[order.indexOf(item.correct)];

  if(choice === item.correct){
    chosenBtn.classList.add('correct');
    addScore(2);
  } else {
    chosenBtn.classList.add('wrong');
    correctBtn.classList.add('correct');
  }
  const explainBox = document.getElementById('behaviour-explain-'+idx);
  explainBox.style.display = 'block';
  explainBox.innerText = (choice === item.correct ? t('correctMsg') : t('wrongMsg')) + ' ' + item.explain[lang];
}

function resetBehaviour(){
  renderBehaviourRows();
}
renderBehaviourTable();
renderBehaviourRows();

/* ============ 3. HIGH-LOW METHOD PRACTICE (nice numbers) ============ */
let hlData = [];
function generateHighLowData(){
  const varCostOptions = [2, 3, 4, 5, 6, 8, 10];
  const varCost = varCostOptions[Math.floor(Math.random()*varCostOptions.length)];
  const fixed = (Math.floor(Math.random()*26) + 5) * 1000;
  const baseOptions = [200, 500, 1000, 1500, 2000];
  const base = baseOptions[Math.floor(Math.random()*baseOptions.length)];
  const stepOptions = [100, 200, 500, 1000];
  const step = stepOptions[Math.floor(Math.random()*stepOptions.length)];
  let acts = [];
  for(let i=0;i<6;i++){ acts.push(base + step*i); }
  acts = shuffle(acts);
  hlData = acts.map(a=>({activity:a, cost: fixed + varCost*a}));
  window._hlAnswer = {varCost, fixed};
}
function renderHighLowTable(){
  const table = document.getElementById('hlTable');
  let html = `<tr><th>${t('month')}</th>`;
  hlData.forEach((_,i)=> html += `<th>${i+1}</th>`);
  html += `</tr><tr><th>${t('activity')}</th>`;
  hlData.forEach(r=> html += `<td>${r.activity.toLocaleString()}</td>`);
  html += `</tr><tr><th>${t('cost')}</th>`;
  hlData.forEach(r=> html += `<td>${r.cost.toLocaleString()}</td>`);
  html += `</tr>`;
  table.innerHTML = html;
}
function randomHighLow(){
  generateHighLowData();
  renderHighLowTable();
  document.getElementById('ansVar').value='';
  document.getElementById('ansFixed').value='';
  document.getElementById('highlow-feedback').innerText='';
}
function checkHighLow(){
  const maxRow = hlData.reduce((a,b)=>a.activity>b.activity?a:b);
  const minRow = hlData.reduce((a,b)=>a.activity<b.activity?a:b);
  const correctVar = (maxRow.cost - minRow.cost)/(maxRow.activity - minRow.activity);
  const correctFixed = maxRow.cost - correctVar*maxRow.activity;
  const userVar = +document.getElementById('ansVar').value;
  const userFixed = +document.getElementById('ansFixed').value;
  const okVar = Math.abs(userVar-correctVar) < 0.05;
  const okFixed = Math.abs(userFixed-correctFixed) < 1;
  document.getElementById('highlow-feedback').innerText =
    (okVar && okFixed) ? t('hlCorrect') :
    `${t('hlWrongPrefix')}${correctVar.toFixed(2)}${t('hlWrongMid')}${correctFixed.toFixed(0)}`;
  if(okVar && okFixed) addScore(3);
}
randomHighLow();

/* ============ 4. FLASHCARDS ============ */
const cardData = [
  {term:{zh:"直接成本",en:"Direct Cost"}, def:{zh:"可以輕易追溯歸屬到某一個成本對象的成本。",en:"A cost that can be easily traced to a specific cost object."}},
  {term:{zh:"間接成本",en:"Indirect Cost"}, def:{zh:"較難追溯到某一個成本對象，或不容易準確量度的成本。",en:"A cost that is difficult to trace to a specific cost object."}},
  {term:{zh:"固定成本",en:"Fixed Cost"}, def:{zh:"在某段期間內，不論產量或業務量多少，總額大致維持不變的成本。",en:"A cost that remains constant in total regardless of the level of activity, within a relevant range."}},
  {term:{zh:"變動成本",en:"Variable Cost"}, def:{zh:"會隨著產量或業務量改變而改變的成本。",en:"A cost that changes in total in proportion to changes in activity level."}},
  {term:{zh:"混合成本",en:"Mixed Cost"}, def:{zh:"同時包含固定部分和變動部分的成本，亦稱半變動成本。",en:"A cost containing both fixed and variable elements, also called a semi-variable cost."}},
  {term:{zh:"製造成本",en:"Manufacturing Cost"}, def:{zh:"生產產品過程中發生的成本，與製造貨品有關。",en:"Costs incurred in the process of producing goods."}},
  {term:{zh:"非製造成本",en:"Non-manufacturing Cost"}, def:{zh:"與產品生產無直接關係，通常與銷售、行政及管理有關的成本。",en:"Costs not directly related to production, usually related to selling, admin and management."}},
  {term:{zh:"主要成本",en:"Prime Cost"}, def:{zh:"直接製造成本的總額（直接材料+直接人工+直接費用）。",en:"The total of direct materials, direct labour and direct expenses."}},
  {term:{zh:"加工成本",en:"Conversion Cost"}, def:{zh:"生產成本減去直接材料成本，即直接人工+直接費用+間接製造成本。",en:"Production cost minus direct materials, i.e. direct labour + direct expenses + manufacturing overheads."}},
  {term:{zh:"梯級成本",en:"Step Cost"}, def:{zh:"在某個作業水平範圍內維持不變，但超出該範圍後會跳升至新水平的成本。",en:"A cost that stays constant within a relevant range but jumps to a new level once that range is exceeded."}},
];
function renderCards(){
  const container = document.getElementById('flashcard-container');
  container.innerHTML='';
  shuffle(cardData).forEach(c=>{
    const card = document.createElement('div');
    card.className='flashcard';
    card.innerText = c.term[lang];
    let flipped=false;
    card.onclick=()=>{
      flipped=!flipped;
      card.innerText = flipped? c.def[lang] : c.term[lang];
    };
    container.appendChild(card);
  });
}
renderCards();

/* ============ 5. DSE MC QUIZ ============ */
const dseBank = [
  {zh:{q:"下列哪一項屬於間接成本？", opts:["生產產品所用木材","裁縫縫製衣服的工資","廠房水電費","某產品的特別設計費"]},
   en:{q:"Which of the following is an indirect cost?", opts:["Wood used to make products","Wages of a tailor sewing clothes","Factory utilities","Special design fee for a product"]}, ans:2},
  {zh:{q:"下列哪一項最可能屬於變動成本？", opts:["工廠主管月薪","廠房保險費","直接原料","辦公室租金"]},
   en:{q:"Which is most likely a variable cost?", opts:["Factory supervisor's monthly salary","Factory insurance","Direct materials","Office rent"]}, ans:2},
  {zh:{q:"電話費包含基本月費加額外通話費，這種成本應分類為：", opts:["固定成本","變動成本","混合成本","沉沒成本"]},
   en:{q:"A phone bill with a fixed monthly fee plus extra call charges should be classified as:", opts:["Fixed cost","Variable cost","Mixed cost","Sunk cost"]}, ans:2},
  {zh:{q:"在高低法中，「作業水平」是指：", opts:["每件產品的售價","企業的淨利潤","企業的活動量或生產量","每月固定成本總額"]},
   en:{q:'In the high-low method, "activity level" refers to:', opts:["Selling price per unit","Net profit","The volume of activity or production","Total monthly fixed cost"]}, ans:2},
  {zh:{q:"在利用高低法計算成本時，應選擇哪兩個作業水平作計算？", opts:["最高成本與最低成本","最高作業水平與最低作業水平","最高利潤與最低利潤","第一季與第四季"]},
   en:{q:"When using the high-low method, which two activity levels should be used?", opts:["Highest cost and lowest cost","Highest and lowest activity level","Highest and lowest profit","1st quarter and 4th quarter"]}, ans:1},
  {zh:{q:"下列哪一項屬於非製造成本？", opts:["生產設備折舊","直接人工","工廠電費","銷售人員佣金"]},
   en:{q:"Which of the following is a non-manufacturing cost?", opts:["Depreciation of production equipment","Direct labour","Factory electricity","Salesperson's commission"]}, ans:3},
];
let dseIdx=0;
function renderDseQ(){
  const q = dseBank[dseIdx][lang];
  const box = document.getElementById('dse-quiz');
  box.innerHTML = `<div class="quiz-q">Q${dseIdx+1}. ${q.q}</div>`;
  q.opts.forEach((opt,i)=>{
    const b=document.createElement('button');
    b.className='quiz-opt';
    b.innerText=String.fromCharCode(65+i)+". "+opt;
    b.onclick=()=>{
      document.querySelectorAll('#dse-quiz .quiz-opt').forEach(el=>el.disabled=true);
      if(i===dseBank[dseIdx].ans){b.classList.add('correct'); addScore(2);}
      else{b.classList.add('wrong'); document.querySelectorAll('#dse-quiz .quiz-opt')[dseBank[dseIdx].ans].classList.add('correct');}
    };
    box.appendChild(b);
  });
}
function nextDseQ(){
  dseIdx=(dseIdx+1)%dseBank.length;
  renderDseQ();
}
renderDseQ();
applyStaticText();
</script>
</body>
</html>
