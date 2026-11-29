<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>创业定位自测表</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif; background: #f5f7fa; color: #333; line-height: 1.6; }
.container { max-width: 680px; margin: 0 auto; padding: 20px 16px; min-height: 100vh; }
.card { background: #fff; border-radius: 16px; padding: 28px 24px; box-shadow: 0 2px 12px rgba(0,0,0,0.08); margin-bottom: 20px; }
h1 { font-size: 22px; color: #1a1a1a; margin-bottom: 8px; text-align: center; }
.subtitle { text-align: center; color: #888; font-size: 14px; margin-bottom: 24px; }
.progress-bar { width: 100%; height: 8px; background: #e8ecf1; border-radius: 4px; margin-bottom: 20px; overflow: hidden; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #4f7cff, #6ea0ff); border-radius: 4px; transition: width 0.4s ease; }
.progress-text { text-align: center; font-size: 13px; color: #999; margin-bottom: 16px; }
.question-title { font-size: 17px; font-weight: 600; color: #222; margin-bottom: 18px; line-height: 1.5; }
.option { display: block; width: 100%; padding: 14px 16px; margin-bottom: 10px; border: 2px solid #e8ecf1; border-radius: 10px; background: #fafbfc; cursor: pointer; transition: all 0.2s; font-size: 15px; text-align: left; color: #444; }
.option:hover { border-color: #4f7cff; background: #f0f4ff; }
.option.selected { border-color: #4f7cff; background: #e8f0ff; color: #1a3fa8; font-weight: 500; }
.option-score { float: right; font-size: 12px; color: #aaa; }
.option.selected .option-score { color: #4f7cff; }
.btn { display: block; width: 100%; padding: 14px; background: #4f7cff; color: #fff; border: none; border-radius: 10px; font-size: 16px; font-weight: 600; cursor: pointer; margin-top: 20px; transition: background 0.2s; }
.btn:hover { background: #3a66e0; }
.btn:disabled { background: #ccc; cursor: not-allowed; }
.btn-secondary { background: #fff; color: #4f7cff; border: 2px solid #4f7cff; margin-top: 12px; }
.btn-secondary:hover { background: #f0f4ff; }
.result-section { margin-bottom: 24px; }
.result-section h3 { font-size: 16px; color: #222; margin-bottom: 10px; padding-left: 10px; border-left: 4px solid #4f7cff; }
.result-section p, .result-section li { font-size: 14px; color: #555; margin-bottom: 6px; }
.result-section ul { padding-left: 20px; }
.score-badge { display: inline-block; padding: 4px 14px; border-radius: 20px; font-size: 28px; font-weight: 700; color: #fff; margin: 10px 0; }
.score-high { background: linear-gradient(135deg, #34c759, #2db84a); }
.score-mid { background: linear-gradient(135deg, #ff9f0a, #ff8500); }
.score-low { background: linear-gradient(135deg, #ff3b30, #e02a20); }
.red-flag { background: #fff3f3; border: 2px solid #ff3b30; border-radius: 10px; padding: 14px 16px; margin-bottom: 16px; }
.red-flag-title { color: #ff3b30; font-weight: 600; font-size: 15px; margin-bottom: 8px; }
.red-flag-item { color: #d63030; font-size: 14px; margin-bottom: 4px; }
.type-card { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: #fff; border-radius: 12px; padding: 20px; margin-bottom: 16px; }
.type-card h3 { color: #fff; border: none; padding: 0; margin-bottom: 8px; font-size: 18px; }
.type-card p { color: rgba(255,255,255,0.9); font-size: 14px; }
.path-item { border: 2px solid #e8ecf1; border-radius: 10px; padding: 14px; margin-bottom: 10px; }
.path-item h4 { font-size: 15px; color: #222; margin-bottom: 6px; }
.path-item p { font-size: 13px; color: #666; }
.path-rank { display: inline-block; width: 22px; height: 22px; line-height: 22px; text-align: center; border-radius: 50%; background: #4f7cff; color: #fff; font-size: 12px; font-weight: 600; margin-right: 6px; }
.action-week { background: #f8f9fb; border-radius: 10px; padding: 14px; margin-bottom: 10px; }
.action-week h4 { font-size: 14px; color: #222; margin-bottom: 8px; }
.action-week li { font-size: 13px; color: #555; margin-bottom: 4px; }
canvas { max-width: 100%; margin: 10px auto; display: block; }
.hidden { display: none; }
.welcome-icon { font-size: 48px; text-align: center; margin-bottom: 16px; }
.info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 16px; }
.info-item { display: flex; flex-direction: column; }
.info-item.full-width { grid-column: span 2; }
.info-item label { font-size: 13px; color: #666; margin-bottom: 4px; font-weight: 500; }
.info-item input, .info-item select, .info-item textarea { padding: 10px 12px; border: 2px solid #e8ecf1; border-radius: 8px; font-size: 14px; background: #fafbfc; color: #333; transition: border-color 0.2s; }
.info-item input:focus, .info-item select:focus, .info-item textarea:focus { outline: none; border-color: #4f7cff; background: #fff; }
.info-item textarea { resize: vertical; min-height: 60px; }
@media (max-width: 480px) { .card { padding: 20px 16px; } h1 { font-size: 20px; } .info-grid { grid-template-columns: 1fr; } .info-item.full-width { grid-column: span 1; } }
</style>
</head>
<body>
<div class="container">
  <div class="card" id="welcome-card">
    <div class="welcome-icon">🚀</div>
    <h1>创业定位自测表</h1>
    <p class="subtitle">30道题 · 6个维度 · 测完即知你的创业准备度</p>
    <p style="font-size:14px;color:#555;margin-bottom:20px;">这个自测表会帮你从动机、能力、市场、资源、模式、风险六个维度，评估你的创业准备度，并给出定位类型和行动建议。</p>
    <button class="btn" onclick="startTest()">开始测试</button>
    <button class="btn btn-secondary" onclick="showDemo()">先看示例结果</button>
  </div>

  <!-- 基础信息收集 -->
  <div class="card hidden" id="basic-info-card">
    <h1>基础信息</h1>
    <p class="subtitle">这些信息将帮助更准确地解读你的测试结果</p>
    <div class="info-grid">
      <div class="info-item">
        <label>姓名/昵称</label>
        <input type="text" id="info-name" placeholder="选填">
      </div>
      <div class="info-item">
        <label>年龄</label>
        <select id="info-age">
          <option value="">选填</option>
          <option>18-22岁</option>
          <option>23-27岁</option>
          <option>28-32岁</option>
          <option>33-37岁</option>
          <option>38-45岁</option>
          <option>45岁以上</option>
        </select>
      </div>
      <div class="info-item">
        <label>当前状态</label>
        <select id="info-status">
          <option value="">请选择</option>
          <option>在校学生</option>
          <option>全职上班族</option>
          <option>自由职业者</option>
          <option>已离职准备创业</option>
          <option>已在创业中</option>
          <option>多次创业者</option>
        </select>
      </div>
      <div class="info-item">
        <label>所在城市</label>
        <select id="info-city">
          <option value="">选填</option>
          <option>一线城市（北上广深）</option>
          <option>新一线城市</option>
          <option>二线城市</option>
          <option>三线及以下</option>
          <option>海外</option>
        </select>
      </div>
      <div class="info-item full-width">
        <label>你目前最想做的创业方向</label>
        <input type="text" id="info-direction" placeholder="比如：AI工具、餐饮、电商、咨询...（选填）">
      </div>
      <div class="info-item full-width">
        <label>你目前拥有的核心资源/技能</label>
        <textarea id="info-resource" placeholder="比如：编程能力、行业人脉、资金储备、运营经验...（选填）"></textarea>
      </div>
      <div class="info-item">
        <label>预计启动资金</label>
        <select id="info-budget">
          <option value="">选填</option>
          <option>1万以内</option>
          <option>1-5万</option>
          <option>5-20万</option>
          <option>20-50万</option>
          <option>50万以上</option>
        </select>
      </div>
      <div class="info-item">
        <label>可投入时间</label>
        <select id="info-time">
          <option value="">选填</option>
          <option>兼职（每天2h内）</option>
          <option>半职（每天2-5h）</option>
          <option>全职（每天8h+）</option>
          <option>已有团队可分担</option>
        </select>
      </div>
    </div>
    <button class="btn" onclick="startQuestions()">进入答题</button>
  </div>

  <div class="card hidden" id="question-card">
    <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
    <div class="progress-text" id="progress-text">第 1 / 30 题</div>
    <div class="question-title" id="question-title"></div>
    <div id="options-container"></div>
    <button class="btn" id="next-btn" onclick="nextQuestion()" disabled>下一题</button>
  </div>

  <div class="card hidden" id="result-card">
    <h1>你的创业定位报告</h1>
    <div id="result-content"></div>
    <button class="btn" onclick="window.print()">保存 / 打印报告</button>
    <button class="btn btn-secondary" onclick="location.reload()">重新测试</button>
  </div>
</div>

<script>
const questions = [
  // 动机维度 (1-5)
  { dimension: 'motivation', text: '你为什么想创业？', options: [{text:'想赚大钱，实现财务自由',score:6},{text:'对某个领域有热情，想做成事业',score:8},{text:'不想给别人打工，追求自由',score:5},{text:'暂时没方向，觉得创业很酷',score:3}] },
  { dimension: 'motivation', text: '当创业连续3个月没有收入，你会？', options: [{text:'立刻止损，回去找工作',score:3},{text:'焦虑但再撑一撑，最多再给3个月',score:6},{text:'调整方向继续干，能撑多久撑多久',score:8},{text:'早就做好了1年没收入的准备',score:10}] },
  { dimension: 'motivation', text: '你每天能接受的工作时长？', options: [{text:'8小时以内，要生活平衡',score:4},{text:'8-10小时，偶尔加班可以',score:6},{text:'10-12小时，创业嘛正常',score:8},{text:'随时待命，睡梦里都在想',score:10}] },
  { dimension: 'motivation', text: '创业失败对你的打击主要是？', options: [{text:'经济压力，欠债就完了',score:3},{text:'面子问题，怕被人笑话',score:4},{text:'自我怀疑，觉得自己不行',score:5},{text:'就当交学费，下次再来',score:9}] },
  { dimension: 'motivation', text: '你身边有多少人在创业或创过业？', options: [{text:'几乎没有，我是第一个',score:3},{text:'1-2个，偶尔聊聊',score:5},{text:'3-5个，经常交流经验',score:7},{text:'很多，圈子就是创业者',score:9}] },
  // 能力维度 (6-10)
  { dimension: 'ability', text: '你亲手能交付的核心技能是什么？', options: [{text:'没有特别突出的技能',score:2},{text:'有一技之长，但不够深',score:5},{text:'在某个领域有3年以上经验',score:7},{text:'行业专家级别，别人愿意付费请我',score:10}] },
  { dimension: 'ability', text: '你觉得自己最强的商业能力是？', options: [{text:'好像都不太行',score:2},{text:'执行落地，把事情做出来',score:6},{text:'销售沟通，能说服别人',score:7},{text:'战略规划，看方向很准',score:8}] },
  { dimension: 'ability', text: '面对一个全新领域，你通常？', options: [{text:'等别人教，自己不太会摸索',score:2},{text:'网上搜搜教程，边学边做',score:6},{text:'快速找到关键人请教，加速学习',score:8},{text:'直接下场干，在实战中学会',score:9}] },
  { dimension: 'ability', text: '你过去独立负责并完成过的最复杂项目是？', options: [{text:'没怎么独立负责过项目',score:2},{text:'小型项目，1-2周能完成',score:5},{text:'中型项目，需要协调几个人',score:7},{text:'大型项目，跨部门/长期推进',score:10}] },
  { dimension: 'ability', text: '别人对你的评价中最常出现的是？', options: [{text:'人不错，但没什么存在感',score:3},{text:'靠谱，交代的事能做好',score:6},{text:'有想法，脑子活',score:7},{text:'行动力强，说干就干',score:9}] },
  // 市场维度 (11-15)
  { dimension: 'market', text: '你想做的方向，目前有多少人愿意真金白银付费？', options: [{text:'不确定，觉得应该有',score:2},{text:'有少量，但都是熟人捧场',score:4},{text:'有明确的目标客户群在付费',score:7},{text:'市场已经被验证，有成熟需求',score:9}] },
  { dimension: 'market', text: '你了解目标客户的痛点有多深？', options: [{text:'只知道大概，没深入聊过',score:2},{text:'聊过几个人，有些感觉',score:5},{text:'深度访谈过10+人，很清晰',score:8},{text:'我就是目标客户，痛点刻骨铭心',score:10}] },
  { dimension: 'market', text: '你的目标客户目前怎么解决这个痛点？', options: [{text:'不知道他们怎么解决的',score:1},{text:'有替代方案，但体验不好',score:6},{text:'现有方案很贵或很难用',score:8},{text:'没人解决，这是个空白市场',score:7}] },
  { dimension: 'market', text: '这个市场的竞争格局是？', options: [{text:'没研究过竞争对手',score:1},{text:'有几家在做，但做得一般',score:6},{text:'有头部玩家，但服务不到位',score:7},{text:'蓝海，几乎没有直接竞争',score:5}] },
  { dimension: 'market', text: '你有没有做过任何形式的市场验证？', options: [{text:'没有，全是想法阶段',score:1},{text:'发过朋友圈/群，有人感兴趣',score:4},{text:'做过小范围预售/调研',score:7},{text:'已经有付费客户了',score:10}] },
  // 资源维度 (16-20)
  { dimension: 'resource', text: '你的创业启动资金能支撑多久？', options: [{text:'不到3个月',score:2},{text:'3-6个月',score:4},{text:'6-12个月',score:7},{text:'1年以上',score:10}] },
  { dimension: 'resource', text: '你手头能调动的人脉资源？', options: [{text:'基本没有商业人脉',score:2},{text:'有几个行业内的朋友',score:5},{text:'有导师/前辈可以指导',score:7},{text:'有合伙人级别的人选',score:9}] },
  { dimension: 'resource', text: '你的家庭/伴侣对你创业的态度？', options: [{text:'强烈反对，压力很大',score:2},{text:'不太支持但也不阻拦',score:4},{text:'中立，看结果说话',score:6},{text:'全力支持，愿意兜底',score:9}] },
  { dimension: 'resource', text: '你现有的工作/生活能否为创业导流？', options: [{text:'完全无关，从零开始',score:2},{text:'有一点关联，可以借力',score:6},{text:'高度相关，客户/资源可复用',score:9},{text:'本身就是行业资源方',score:10}] },
  { dimension: 'resource', text: '你有没有可以低成本使用的工具/渠道？', options: [{text:'什么都要新学新买',score:2},{text:'会用一些基础工具',score:5},{text:'有现成的渠道/账号/平台',score:8},{text:'有成熟的供应链/技术栈',score:10}] },
  // 模式维度 (21-25)
  { dimension: 'model', text: '你的商业模式主要是？', options: [{text:'还没想清楚怎么赚钱',score:1},{text:'卖产品/服务，一次性收入',score:5},{text:'订阅/会员，持续收入',score:8},{text:'平台/中介，抽成模式',score:7}] },
  { dimension: 'model', text: '你的获客方式主要是？', options: [{text:'不知道客户从哪来',score:1},{text:'靠内容/社交媒体引流',score:6},{text:'靠人脉/转介绍',score:7},{text:'有成熟的投放/渠道体系',score:9}] },
  { dimension: 'model', text: '你的产品/服务交付成本？', options: [{text:'很高，需要大量人力',score:3},{text:'中等，半自动化',score:6},{text:'很低，边际成本趋零',score:9},{text:'一次性投入，后续几乎零成本',score:10}] },
  { dimension: 'model', text: '你计划多久实现正向现金流？', options: [{text:'没想过/不确定',score:1},{text:'6个月以上',score:4},{text:'3-6个月',score:7},{text:'1-3个月内',score:9}] },
  { dimension: 'model', text: '你的定价策略是？', options: [{text:'拍脑袋定的',score:2},{text:'参考竞争对手定价',score:5},{text:'按价值定价，有溢价空间',score:8},{text:'有分层定价，覆盖不同客群',score:9}] },
  // 风险维度 (26-30)
  { dimension: 'risk', text: '你能接受的最大亏损金额是？', options: [{text:'不能亏，必须稳赚',score:2},{text:'亏1-3个月生活费',score:5},{text:'亏掉半年到1年的积蓄',score:7},{text:'亏光也认了，大不了重来',score:9}] },
  { dimension: 'risk', text: '如果创业失败，你的退路是？', options: [{text:'没有退路，失败就完了',score:2},{text:'回去找份普通工作',score:5},{text:'行业经验还在，能找到好工作',score:7},{text:'本来就有多个收入来源',score:9}] },
  { dimension: 'risk', text: '你对行业政策/趋势变化的敏感度？', options: [{text:'不太关注，后知后觉',score:2},{text:'偶尔看看新闻',score:5},{text:'持续跟踪，能预判变化',score:8},{text:'本身就是趋势引领者',score:10}] },
  { dimension: 'risk', text: '你有没有为创业做过任何准备动作？', options: [{text:'完全没有，纯想法',score:1},{text:'看过一些书/课程',score:3},{text:'已经开始行动了（注册/调研等）',score:7},{text:'已经小范围跑通了',score:10}] },
  { dimension: 'risk', text: '你给自己设定的"止损线"是？', options: [{text:'没有止损线，干到死',score:2},{text:'亏到某个金额就停',score:6},{text:'到了某个时间点没起色就停',score:7},{text:'有明确的多维度止损标准',score:9}] }
];

const dimensionNames = { motivation:'动机', ability:'能力', market:'市场', resource:'资源', model:'模式', risk:'风险' };
const dimensionWeights = { motivation:0.15, ability:0.20, market:0.25, resource:0.15, model:0.15, risk:0.10 };
const pathNames = ['能力变现','痛点解决','渠道整合','产品化'];

let currentQuestion = 0;
let answers = [];
let basicInfo = {};

function startTest() {
  document.getElementById('welcome-card').classList.add('hidden');
  document.getElementById('basic-info-card').classList.remove('hidden');
}

function startQuestions() {
  document.getElementById('basic-info-card').classList.add('hidden');
  document.getElementById('question-card').classList.remove('hidden');
  basicInfo = {
    name: document.getElementById('info-name').value || '匿名',
    age: document.getElementById('info-age').value || '未填',
    status: document.getElementById('info-status').value || '未填',
    city: document.getElementById('info-city').value || '未填',
    direction: document.getElementById('info-direction').value || '未填',
    resource: document.getElementById('info-resource').value || '未填',
    budget: document.getElementById('info-budget').value || '未填',
    time: document.getElementById('info-time').value || '未填'
  };
  showQuestion();
}

function showQuestion() {
  const q = questions[currentQuestion];
  document.getElementById('question-title').textContent = `Q${currentQuestion+1}. ${q.text}`;
  document.getElementById('progress-text').textContent = `第 ${currentQuestion+1} / ${questions.length} 题 · ${dimensionNames[q.dimension]}`;
  document.getElementById('progress-fill').style.width = `${((currentQuestion+1)/questions.length)*100}%`;
  const container = document.getElementById('options-container');
  container.innerHTML = '';
  q.options.forEach((opt, idx) => {
    const btn = document.createElement('button');
    btn.className = 'option';
    btn.innerHTML = `${opt.text}<span class="option-score">${opt.score}分</span>`;
    btn.onclick = () => selectOption(btn, idx);
    container.appendChild(btn);
  });
  document.getElementById('next-btn').disabled = true;
  document.getElementById('next-btn').textContent = currentQuestion === questions.length - 1 ? '查看结果' : '下一题';
}

function selectOption(btn, idx) {
  document.querySelectorAll('.option').forEach(o => o.classList.remove('selected'));
  btn.classList.add('selected');
  answers[currentQuestion] = idx;
  document.getElementById('next-btn').disabled = false;
}

function nextQuestion() {
  if (currentQuestion < questions.length - 1) { currentQuestion++; showQuestion(); }
  else { showResult(); }
}

function showResult() {
  document.getElementById('question-card').classList.add('hidden');
  document.getElementById('result-card').classList.remove('hidden');
  const scores = {};
  Object.keys(dimensionNames).forEach(d => scores[d] = []);
  answers.forEach((ansIdx, qIdx) => { const q = questions[qIdx]; scores[q.dimension].push(q.options[ansIdx].score); });
  const avgScores = {};
  Object.keys(scores).forEach(d => avgScores[d] = scores[d].reduce((a,b)=>a+b,0) / scores[d].length * 10);
  let totalScore = 0;
  Object.keys(avgScores).forEach(d => totalScore += avgScores[d] * dimensionWeights[d]);
  const minScore = Math.min(...Object.values(avgScores));
  if (minScore < 40) totalScore *= 0.85;
  const redFlags = [];
  if (answers[15] !== undefined && questions[15].options[answers[15]].score < 4) redFlags.push('现金流跑道不足6个月');
  if (answers[14] !== undefined && questions[14].options[answers[14]].score < 4) redFlags.push('需求未经验证（没有付费客户或预售数据）');
  if (answers[1] !== undefined && questions[1].options[answers[1]].score < 5) redFlags.push('心理耐力偏低（困难期容易放弃）');
  const strongest = Object.keys(avgScores).reduce((a,b) => avgScores[a] > avgScores[b] ? a : b);
  const weakest = Object.keys(avgScores).reduce((a,b) => avgScores[a] < avgScores[b] ? a : b);
  let typeName, typeDesc;
  if (strongest === 'market' || strongest === 'model') { typeName = '机会捕手型'; typeDesc = '你对市场机会敏感，擅长发现需求和设计模式。建议先抓需求验证，再补资源和能力短板。'; }
  else if (strongest === 'ability') { typeName = '手艺人型'; typeDesc = '你有扎实的交付能力，这是最硬的底气。建议用技能先换现金流，暂缓规模化，等产品/服务被验证再扩张。'; }
  else if (strongest === 'resource') { typeName = '渠道整合型'; typeDesc = '你手里有资源或人脉，擅长借力打力。建议做轻交付、重连接的生意，别把自己变成执行者。'; }
  else { typeName = '孤注一掷型'; typeDesc = '你的动机极强但其他维度可能不均衡。建议先小范围验证，不要all in，给自己留退路。'; }
  const pathScores = [ avgScores.ability*0.3+avgScores.market*0.2+avgScores.model*0.2, avgScores.market*0.4+avgScores.ability*0.2, avgScores.resource*0.4+avgScores.model*0.2, avgScores.model*0.3+avgScores.ability*0.2+avgScores.resource*0.2 ];
  const sortedPaths = pathNames.map((n,i) => ({name:n, score:pathScores[i]})).sort((a,b)=>b.score-a.score);
  let html = '';
  if (redFlags.length > 0) { html += `<div class="red-flag"><div class="red-flag-title">⚠️ 红旗警示（请务必重视）</div>${redFlags.map(f=>`<div class="red-flag-item">• ${f}</div>`).join('')}</div>`; }
  html += `<div style="text-align:center;margin-bottom:20px;"><div style="font-size:14px;color:#666;">创业准备度总分</div><div class="score-badge ${totalScore>=75?'score-high':totalScore>=55?'score-mid':'score-low'}">${Math.round(totalScore)}</div><div style="font-size:13px;color:#999;">满分100 · ${totalScore>=75?'准备充分':totalScore>=55?'基本就绪':'建议再沉淀'}</div></div>`;
  html += `<div class="type-card"><h3>${typeName}</h3><p>${typeDesc}</p></div>`;
  html += `<div class="result-section"><h3>六维能力雷达</h3><canvas id="radarChart" width="300" height="300"></canvas></div>`;
  html += `<div class="result-section"><h3>📋 你的基础信息</h3><ul><li><strong>姓名：</strong>${basicInfo.name}</li><li><strong>年龄：</strong>${basicInfo.age}</li><li><strong>状态：</strong>${basicInfo.status}</li><li><strong>城市：</strong>${basicInfo.city}</li><li><strong>创业方向：</strong>${basicInfo.direction}</li><li><strong>核心资源：</strong>${basicInfo.resource}</li><li><strong>启动资金：</strong>${basicInfo.budget}</li><li><strong>可投入时间：</strong>${basicInfo.time}</li></ul></div>`;
  html += `<div class="result-section"><h3>🎯 推荐路径（按匹配度排序）</h3>${sortedPaths.map((p,i)=>`<div class="path-item"><span class="path-rank">${i+1}</span><strong>${p.name}</strong><p style="margin-top:4px;">${i===0?'最匹配你的现状，建议优先尝试':i===1?'备选方案，可作为第二曲线':'可作为长期目标，当前条件尚不成熟'}</p></div>`).join('')}</div>`;
  html += `<div class="result-section"><h3>📅 3周行动计划</h3>`;
  html += `<div class="action-week"><h4>第1周：验证核心假设</h4><ul><li>找5个目标客户深度聊，确认痛点真实存在</li><li>做出最简版本的产品/服务描述</li><li>测试是否有人愿意付钱（哪怕9.9元）</li></ul></div>`;
  html += `<div class="action-week"><h4>第2周：补齐最弱项「${dimensionNames[weakest]}」</h4><ul><li>找到该领域做得好的人，学习/请教</li><li>制定具体的提升计划（可量化）</li><li>开始执行，每天投入至少1小时</li></ul></div>`;
  html += `<div class="action-week"><h4>第3周：放大最强项「${dimensionNames[strongest]}」</h4><ul><li>用你的优势产出第一个可交付成果</li><li>发布/展示出去，获取第一批真实反馈</li><li>根据反馈快速迭代</li></ul></div></div>`;
  html += `<div class="result-section"><h3>💡 给你的特别提醒</h3><p>${minScore < 40 ? `你的「${dimensionNames[weakest]}」维度得分偏低（${Math.round(avgScores[weakest])}分），这是你当前最大的短板。木桶效应会拖累整体表现，建议优先补强这一块。` : '你的各项维度比较均衡，没有明显短板，这是很好的基础。'} ${redFlags.length > 0 ? '红旗项已触发，请先解决警示中的问题再启动。' : '没有触发红旗警示，可以比较放心地推进。'}</p></div>`;
  document.getElementById('result-content').innerHTML = html;
  setTimeout(() => {
    new Chart(document.getElementById('radarChart'), { type:'radar', data:{ labels:Object.values(dimensionNames), datasets:[{ label:'你的得分', data:Object.keys(dimensionNames).map(d=>Math.round(avgScores[d])), backgroundColor:'rgba(79,124,255,0.2)', borderColor:'rgba(79,124,255,0.8)', borderWidth:2, pointBackgroundColor:'#4f7cff'}]}, options:{ scales:{ r:{ beginAtZero:true, max:100, ticks:{ stepSize:20 }}}, plugins:{ legend:{ display:false }}}});
  }, 100);
}

function showDemo() {
  answers = Array(30).fill(2);
  basicInfo = { name:'示例用户', age:'28-32岁', status:'全职上班族', city:'新一线城市', direction:'AI效率工具', resource:'3年产品经理经验，懂用户调研', budget:'5-20万', time:'兼职（每天2h内）' };
  document.getElementById('welcome-card').classList.add('hidden');
  showResult();
}
</script>
</body>
</html>

    
