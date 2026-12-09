<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Linear Algebra – Calculator Practice (Casio fx-991EX)</title>
<style>
  :root {
    --bg: #ffffff;
    --card: #ffffff;
    --text: #0f172a;
    --muted: #475569;
    --border: #e2e8f0;
    --en-accent: #1e3a8a;
    --en-light: #eff6ff;
    --en-border: #bfdbfe;
    --ar-accent: #0f766e;
    --ar-light: #f0fdfa;
    --ar-border: #99f6e4;
    --calc-bg: #f1f5f9;
    --calc-border: #cbd5e1;
    --ex-bg: #f8fafc;
    --success: #15803d;
    --success-bg: #f0fdf4;
    --danger: #b91c1c;
    --danger-bg: #fef2f2;
  }

  * {
    box-sizing: border-box;
  }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background-color: var(--bg);
    color: var(--text);
    margin: 0;
    padding: 0;
    line-height: 1.65;
    font-size: 16px;
  }

  header {
    background-color: #ffffff;
    border-bottom: 1px solid var(--border);
    padding: 1.25rem 1.5rem;
    position: sticky;
    top: 0;
    z-index: 100;
  }

  .header-inner {
    max-width: 960px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }

  header h1 {
    margin: 0;
    font-size: 1.35rem;
    font-weight: 700;
    color: var(--en-accent);
  }

  .header-sub {
    font-size: 0.875rem;
    color: var(--muted);
    font-weight: 400;
    display: block;
  }

  .progress-box {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    background: var(--calc-bg);
    padding: 0.45rem 0.9rem;
    border-radius: 6px;
    border: 1px solid var(--border);
    font-size: 0.875rem;
    font-weight: 600;
  }

  .progress-bar-wrap {
    width: 110px;
    height: 8px;
    background: #cbd5e1;
    border-radius: 4px;
    overflow: hidden;
  }

  .progress-bar-fill {
    height: 100%;
    background: var(--en-accent);
    width: 0%;
    transition: width 0.25s ease;
  }

  .reset-btn {
    background: #ffffff;
    border: 1px solid var(--calc-border);
    color: var(--muted);
    border-radius: 4px;
    padding: 0.2rem 0.6rem;
    cursor: pointer;
    font-size: 0.8rem;
  }

  .reset-btn:hover {
    background: #e2e8f0;
    color: var(--text);
  }

  .container {
    max-width: 960px;
    margin: 2rem auto;
    padding: 0 1.25rem 4rem;
  }

  /* Homepage Module Grid */
  .module-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .module-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-left: 4px solid var(--en-accent);
    border-radius: 8px;
    padding: 1.25rem 1.5rem;
    cursor: pointer;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }

  .module-card:hover {
    border-color: var(--en-accent);
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);
  }

  .mod-label {
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--en-accent);
    margin-bottom: 0.2rem;
  }

  .mod-title {
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--text);
    margin: 0;
  }

  .mod-slides {
    font-size: 0.85rem;
    color: var(--muted);
    margin-top: 0.25rem;
  }

  .mod-stats {
    text-align: right;
    flex-shrink: 0;
    font-size: 0.875rem;
    font-weight: 600;
    color: var(--muted);
  }

  /* Module Detail View */
  .module-view {
    display: none;
  }

  .module-view.active {
    display: block;
  }

  .back-btn {
    background: #ffffff;
    border: 1px solid var(--border);
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9rem;
    color: var(--en-accent);
    margin-bottom: 1.25rem;
    display: inline-block;
  }

  .back-btn:hover {
    background: var(--en-light);
  }

  .module-banner {
    background: #ffffff;
    border: 1px solid var(--border);
    border-left: 5px solid var(--en-accent);
    border-radius: 8px;
    padding: 1.25rem 1.5rem;
    margin-bottom: 1.5rem;
  }

  .module-banner h2 {
    margin: 0.2rem 0 0;
    font-size: 1.4rem;
    color: var(--text);
  }

  /* Topic Accordion */
  .topic-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    margin-bottom: 1rem;
    overflow: hidden;
  }

  .topic-header {
    padding: 1.1rem 1.4rem;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    background: #ffffff;
  }

  .topic-header:hover {
    background: #f8fafc;
  }

  .topic-heading-group {
    flex: 1;
  }

  .topic-slide-ref {
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }

  .topic-title-en {
    font-size: 1.08rem;
    font-weight: 700;
    color: var(--text);
    margin: 0.15rem 0;
  }

  .topic-subtitle {
    font-size: 0.9rem;
    color: var(--muted);
  }

  .topic-controls {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-shrink: 0;
  }

  .solvability-tag {
    font-size: 0.75rem;
    font-weight: 700;
    padding: 0.2rem 0.6rem;
    border-radius: 4px;
    border: 1px solid var(--border);
    background: var(--calc-bg);
    color: var(--text);
  }

  .check-circle {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid #cbd5e1;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.85rem;
    color: transparent;
    cursor: pointer;
  }

  .check-circle.done {
    background: var(--success);
    border-color: var(--success);
    color: #ffffff;
  }

  .topic-body {
    display: none;
    padding: 1.5rem;
    border-top: 1px solid var(--border);
    background: #ffffff;
  }

  .topic-body.open {
    display: block;
  }

  /* Language Sections (Strictly Separate) */
  .lang-section {
    border-radius: 8px;
    padding: 1.5rem;
    margin-bottom: 2rem;
  }

  .lang-en {
    direction: ltr;
    text-align: left;
    border: 1px solid var(--en-border);
    border-top: 4px solid var(--en-accent);
    background: #ffffff;
  }

  .lang-ar {
    direction: rtl;
    text-align: right;
    border: 1px solid var(--ar-border);
    border-top: 4px solid var(--ar-accent);
    background: #ffffff;
    margin-bottom: 1rem;
  }

  .lang-badge-en {
    display: inline-block;
    background: var(--en-accent);
    color: #ffffff;
    font-size: 0.78rem;
    font-weight: 700;
    padding: 0.2rem 0.65rem;
    border-radius: 4px;
    letter-spacing: 0.05em;
    margin-bottom: 0.75rem;
  }

  .lang-badge-ar {
    display: inline-block;
    background: var(--ar-accent);
    color: #ffffff;
    font-size: 0.82rem;
    font-weight: 700;
    padding: 0.2rem 0.75rem;
    border-radius: 4px;
    margin-bottom: 0.75rem;
  }

  .sec-topic-title-en {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--en-accent);
    margin: 0 0 1rem 0;
  }

  .sec-topic-title-ar {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--ar-accent);
    margin: 0 0 1rem 0;
  }

  /* Sub-blocks inside each language section */
  .sub-box {
    margin-bottom: 1.25rem;
    padding: 1.1rem 1.25rem;
    border-radius: 6px;
    border: 1px solid var(--border);
  }

  .sub-box-explain {
    background: #ffffff;
  }

  .sub-box-calc {
    background: var(--calc-bg);
    border-color: var(--calc-border);
  }

  .sub-box-example {
    background: var(--en-light);
    border-color: var(--en-border);
  }

  .lang-ar .sub-box-example {
    background: var(--ar-light);
    border-color: var(--ar-border);
  }

  .sub-box-practice {
    background: #ffffff;
    border-color: var(--border);
    margin-bottom: 0;
  }

  .sub-heading-en {
    font-size: 0.92rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    color: var(--en-accent);
    margin: 0 0 0.6rem 0;
  }

  .sub-heading-ar {
    font-size: 0.98rem;
    font-weight: 700;
    color: var(--ar-accent);
    margin: 0 0 0.6rem 0;
  }

  .mode-pill {
    display: inline-block;
    background: #ffffff;
    border: 1px solid var(--calc-border);
    padding: 0.3rem 0.7rem;
    border-radius: 4px;
    font-weight: 700;
    font-size: 0.9rem;
    margin-bottom: 0.85rem;
    direction: ltr;
  }

  /* Numbered Step List for Calculator */
  .step-list {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .step-list li {
    padding: 0.45rem 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 0.96rem;
  }

  .step-list li:last-child {
    border-bottom: none;
  }

  .step-num-en {
    font-weight: 700;
    color: var(--en-accent);
    margin-right: 0.4rem;
  }

  .step-num-ar {
    font-weight: 700;
    color: var(--ar-accent);
    margin-left: 0.4rem;
  }

  /* Calculator Keys */
  .btn-key {
    display: inline-block;
    background: #1e293b;
    color: #ffffff;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    font-size: 0.84rem;
    font-weight: 600;
    padding: 0.12rem 0.45rem;
    border-radius: 4px;
    border-bottom: 2px solid #0f172a;
    margin: 0 0.1rem;
    direction: ltr;
  }

  .btn-key-shift {
    background: #b45309;
    border-bottom-color: #78350f;
  }

  .btn-key-optn {
    background: #1d4ed8;
    border-bottom-color: #1e3a8a;
  }

  .calc-screen {
    background: #ffffff;
    border: 1px solid #94a3b8;
    border-left: 4px solid #334155;
    padding: 0.65rem 0.9rem;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    font-size: 0.92rem;
    font-weight: 600;
    color: #0f172a;
    margin-top: 0.75rem;
    border-radius: 4px;
    direction: ltr;
    text-align: left;
  }

  .math-display {
    direction: ltr;
    text-align: left;
    font-family: "Cambria Math", "Times New Roman", serif;
    font-size: 1.05rem;
    margin: 0.4rem 0;
  }

  .lang-ar .math-display {
    text-align: right;
  }

  table.mat {
    display: inline-table;
    border-collapse: collapse;
    vertical-align: middle;
    margin: 0 0.25rem;
    border-left: 2px solid #0f172a;
    border-right: 2px solid #0f172a;
    direction: ltr;
  }

  table.mat td {
    padding: 1px 6px;
    text-align: center;
    font-size: 0.95rem;
  }

  /* MCQs */
  .mcq-card {
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 1rem;
    margin-bottom: 1rem;
    background: #ffffff;
  }

  .mcq-card:last-child {
    margin-bottom: 0;
  }

  .mcq-question {
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .mcq-opts {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
  }

  @media (max-width: 640px) {
    .mcq-opts {
      grid-template-columns: 1fr;
    }
  }

  .mcq-btn {
    background: #ffffff;
    border: 1px solid #cbd5e1;
    border-radius: 5px;
    padding: 0.55rem 0.85rem;
    cursor: pointer;
    font-size: 0.95rem;
    text-align: left;
    direction: ltr;
    transition: background 0.15s, border-color 0.15s;
  }

  .lang-ar .mcq-btn {
    text-align: right;
  }

  .mcq-btn:hover {
    background: #f1f5f9;
    border-color: #94a3b8;
  }

  .mcq-btn.is-correct {
    background: var(--success-bg);
    border-color: var(--success);
    color: var(--success);
    font-weight: 700;
  }

  .mcq-btn.is-wrong {
    background: var(--danger-bg);
    border-color: var(--danger);
    color: var(--danger);
  }

  .mcq-fb {
    display: none;
    margin-top: 0.75rem;
    padding: 0.75rem 1rem;
    border-radius: 5px;
    font-size: 0.92rem;
  }

  .mcq-fb.visible {
    display: block;
  }

  .mcq-fb.fb-ok {
    background: var(--success-bg);
    border: 1px solid #86efac;
    color: #14532d;
  }

  .mcq-fb.fb-err {
    background: var(--danger-bg);
    border: 1px solid #fca5a5;
    color: #7f1d1d;
  }

  .complete-topic-btn {
    background: var(--en-accent);
    color: #ffffff;
    border: none;
    padding: 0.65rem 1.25rem;
    border-radius: 6px;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    margin-top: 0.5rem;
  }

  .complete-topic-btn.is-done {
    background: var(--success);
  }
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <div>
      <h1>Linear Algebra – Calculator Practice</h1>
      <span class="header-sub">Casio fx-991EX ClassWiz • Exact Course Structure (5 Modules)</span>
    </div>
    <div class="progress-box">
      <span id="progress-label">0 / 0 Completed</span>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" id="progress-bar"></div></div>
      <button class="reset-btn" onclick="resetProgress()">Reset</button>
    </div>
  </div>
</header>

<div class="container">
  <div id="home-view">
    <div class="module-grid" id="module-grid"></div>
  </div>

  <div id="module-view" class="module-view">
    <button class="back-btn" onclick="showHome()">← Back to All Modules</button>
    <div class="module-banner" id="module-banner"></div>
    <div id="topic-list"></div>
  </div>
</div>

<script>
function M(rows) {
  let html = '<table class="mat">';
  for (const r of rows) {
    html += '<tr>' + r.map(val => `<td>${val}</td>`).join('') + '</tr>';
  }
  return html + '</table>';
}

const COURSE_MODULES = [
  {
    id: 1,
    moduleLabel: "Module 1",
    originalTitle: "Vectors",
    slideRange: "Slides 4–20 (PDF pp. 1–18)",
    topics: [
      {
        id: "m1_vec_add_scale",
        slideRef: "Slides 8–11",
        originalTopicEn: "Vector Addition, Scaling a Vector & Linear Combinations",
        originalTopicAr: "جمع المتجهات وضرب المتجه في ثابت والتركيبات الخطية (Vector Addition, Scaling & Linear Combinations)",
        subtitle: "Compute u + v, cu, and c₁u + c₂v in Vector Mode",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Adds or subtracts vectors of the same size (2D or 3D) and multiplies vectors by scalar coefficients to evaluate linear combinations such as c₁u + c₂v.",
          recognize: "Look for questions giving two or three vectors u, v in ℝ² or ℝ³ and asking for u + v, u − v, cu, or a linear combination like 2u + 3v.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>5</span> to enter Vector Mode.",
            "Press <span class='btn-key'>1</span> to select <strong>VctA</strong>, then press <span class='btn-key'>2</span> (for 2D) or <span class='btn-key'>3</span> (for 3D).",
            "Type each component of the first vector and press <span class='btn-key'>=</span> after each entry.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> then <span class='btn-key'>1</span> (Define Vector), then press <span class='btn-key'>2</span> to select <strong>VctB</strong>.",
            "Select dimension <span class='btn-key'>2</span> or <span class='btn-key'>3</span> and enter the components of the second vector, pressing <span class='btn-key'>=</span> after each.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Enter the expression using <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> for <strong>VctA</strong> and <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> for <strong>VctB</strong>, then press <span class='btn-key'>=</span>."
          ],
          screen: "VctAns = [  4   13  ]",
          exampleQ: `Using the course expression 2u + 3v (Slide 10), let u = ${M([[2],[1]])} and v = ${M([[0],[3]])}. Compute 2u + 3v.`,
          exampleSteps: [
            "Enter Vector Mode: <span class='btn-key'>MENU</span> <span class='btn-key'>5</span> → <span class='btn-key'>1</span> (VctA) → <span class='btn-key'>2</span> (2D) → enter <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span>.",
            "Define VctB: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> → <span class='btn-key'>2</span> (VctB) → <span class='btn-key'>2</span> (2D) → enter <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "Press <span class='btn-key'>AC</span>, then enter: <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>+</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `The calculator displays VctAns = ${M([[4],[11]])} (note: verify entries; 2(2)+3(0)=4 and 2(1)+3(3)=11).`,
          mcqs: [
            {
              q: `Let u = ${M([[1],[-2],[3]])} and v = ${M([[4],[0],[-1]])}. What is 3u − 2v?`,
              opts: [`[ -5, -6, 11 ]ᵀ`, `[ 11, -6, 7 ]ᵀ`, `[ -5, -6, 7 ]ᵀ`, `[ -3, -2, 4 ]ᵀ`],
              ans: 0,
              fb: "Store u in VctA (3D) and v in VctB (3D). Press AC, then 3 OPTN 3 − 2 OPTN 4 = to obtain [ -5, -6, 11 ]ᵀ."
            },
            {
              q: `Given a = ${M([[5],[-3]])} and b = ${M([[-2],[4]])}, find 2a + 5b.`,
              opts: [`[ 0, 14 ]ᵀ`, `[ 20, -26 ]ᵀ`, `[ 0, -14 ]ᵀ`, `[ 3, 1 ]ᵀ`],
              ans: 0,
              fb: "Define VctA (2D) = [5, -3] and VctB (2D) = [-2, 4]. Press AC, then 2 OPTN 3 + 5 OPTN 4 = to get [ 0, 14 ]ᵀ."
            }
          ]
        },
        ar: {
          explanation: "جمع أو طرح المتجهات المتساوية في البُعد (ثنائية أو ثلاثية الأبعاد) وضرب المتجهات في أعداد ثابتة لحساب التركيبات الخطية مثل c₁u + c₂v.",
          recognize: "تظهر في الاختبار عندما يعطيك متجهين u و v في ℝ² أو ℝ³ ويطلب إيجاد u + v أو u − v أو cu أو تركيبة خطية مثل 2u + 3v.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>5</span> للدخول إلى وضع المتجهات.",
            "اضغط <span class='btn-key'>1</span> لاختيار <strong>VctA</strong>، ثم اضغط <span class='btn-key'>2</span> (لبُعد 2) أو <span class='btn-key'>3</span> (لبُعد 3).",
            "أدخل عناصر المتجه الأول واضغط <span class='btn-key'>=</span> بعد كل عنصر.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>1</span> (Define Vector)، ثم اضغط <span class='btn-key'>2</span> لاختيار <strong>VctB</strong>.",
            "اختر البُعد <span class='btn-key'>2</span> أو <span class='btn-key'>3</span> وأدخل عناصر المتجه الثاني مع الضغط على <span class='btn-key'>=</span> بعد كل عنصر.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اكتب العملية باستخدام <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> للمتجه <strong>VctA</strong> و <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> للمتجه <strong>VctB</strong>، ثم اضغط <span class='btn-key'>=</span>."
          ],
          screen: "VctAns = [  4   11  ]",
          exampleQ: `باستخدام تعبير المقرر 2u + 3v (شريحة 10)، إذا كان u = ${M([[2],[1]])} و v = ${M([[0],[3]])}، احسب 2u + 3v.`,
          exampleSteps: [
            "ادخل وضع المتجهات: <span class='btn-key'>MENU</span> <span class='btn-key'>5</span> ثم <span class='btn-key'>1</span> (VctA) ثم <span class='btn-key'>2</span> (بُعد 2) وأدخل <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span>.",
            "عرّف VctB: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> ثم <span class='btn-key'>2</span> (VctB) ثم <span class='btn-key'>2</span> (بُعد 2) وأدخل <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "اضغط <span class='btn-key'>AC</span> ثم اكتب: <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>+</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `تظهر النتيجة على الشاشة VctAns = ${M([[4],[11]])}.`,
          mcqs: [
            {
              q: `إذا كان u = ${M([[1],[-2],[3]])} و v = ${M([[4],[0],[-1]])}، فما قيمة 3u − 2v؟`,
              opts: [`[ -5, -6, 11 ]ᵀ`, `[ 11, -6, 7 ]ᵀ`, `[ -5, -6, 7 ]ᵀ`, `[ -3, -2, 4 ]ᵀ`],
              ans: 0,
              fb: "خزّن u في VctA و v في VctB ببُعد 3. اضغط AC ثم 3 OPTN 3 − 2 OPTN 4 = فتظهر النتيجة [ -5, -6, 11 ]ᵀ."
            },
            {
              q: `إذا كان a = ${M([[5],[-3]])} و b = ${M([[-2],[4]])}، أوجد 2a + 5b.`,
              opts: [`[ 0, 14 ]ᵀ`, `[ 20, -26 ]ᵀ`, `[ 0, -14 ]ᵀ`, `[ 3, 1 ]ᵀ`],
              ans: 0,
              fb: "عرّف VctA (بُعد 2) = [5, -3] و VctB (بُعد 2) = [-2, 4]. اضغط AC ثم 2 OPTN 3 + 5 OPTN 4 = فتظهر النتيجة [ 0, 14 ]ᵀ."
            }
          ]
        }
      },
      {
        id: "m1_dot_pred",
        slideRef: "Slides 13–14",
        originalTopicEn: "Dot products & Predictions are Weighted Sums",
        originalTopicAr: "الضرب النقطي والتنبؤات كمجاميع موزونة (Dot products & Predictions are Weighted Sums)",
        subtitle: "Compute u · v = uᵀv and ŷ = wᵀx + b",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Computes the scalar dot product u · v = uᵀv of two vectors of equal dimension (2D or 3D) and evaluates linear prediction models ŷ = wᵀx + b.",
          recognize: "Look for u · v, uᵀv, inner product, checking orthogonality (u · v = 0), or computing a prediction ŷ = wᵀx + b.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>5</span> (Vector).",
            "Store the first vector in <strong>VctA</strong> and the second vector in <strong>VctB</strong> using <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span>.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> then <span class='btn-key'>3</span> to insert <strong>VctA</strong>.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span>, press the down arrow <span class='btn-key'>▼</span>, then press <span class='btn-key'>2</span> (Dot Product) to insert the dot symbol.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> then <span class='btn-key'>4</span> to insert <strong>VctB</strong> (and add <span class='btn-key'>+</span> b if computing ŷ = wᵀx + b).",
            "Press <span class='btn-key'>=</span> to display the scalar result."
          ],
          screen: "VctA•VctB+2 = 7",
          exampleQ: `Course Example (Slide 14): Let x = ${M([[2],[3]])}, w = ${M([[4],[-1]])}, and b = 2. Compute ŷ = wᵀx + b.`,
          exampleSteps: [
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>, define <strong>VctA</strong> (2D) = [4, -1] and <strong>VctB</strong> (2D) = [2, 3].",
            "Press <span class='btn-key'>AC</span>.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>+</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: "The calculator outputs 7, so ŷ = 7.",
          mcqs: [
            {
              q: `Course Example (Slide 13): Compute the dot product of ${M([[1],[2]])} and ${M([[3],[-1]])}.`,
              opts: [`1`, `5`, `-1`, `2`],
              ans: 0,
              fb: "Define VctA (2D) = [1, 2] and VctB (2D) = [3, -1]. Press AC, then OPTN 3 OPTN ▼ 2 OPTN 4 = to get 1."
            },
            {
              q: `For w = ${M([[2],[-3],[4]])}, x = ${M([[5],[1],[-2]])}, and b = 3, what is ŷ = wᵀx + b?`,
              opts: [`2`, `-1`, `5`, `-4`],
              ans: 0,
              fb: "Store w in VctA (3D) and x in VctB (3D). Compute VctA•VctB + 3 = (10 - 3 - 8) + 3 = 2."
            }
          ]
        },
        ar: {
          explanation: "حساب حاصل الضرب النقطي القياسي u · v = uᵀv لمتجهين متساويين في البُعد (ثنائي أو ثلاثي الأبعاد) وحساب نماذج التنبؤ الخطي ŷ = wᵀx + b.",
          recognize: "تظهر في الاختبار بصيغة احسب u · v أو uᵀv أو التحقق من التعامد (الناتج يساوي صفراً) أو حساب قيمة التنبؤ ŷ = wᵀx + b.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>5</span> للدخول إلى وضع المتجهات.",
            "خزّن المتجه الأول في <strong>VctA</strong> والمتجه الثاني في <strong>VctB</strong> عبر <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span>.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>3</span> لإدراج <strong>VctA</strong>.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم السهم لأسفل <span class='btn-key'>▼</span> ثم <span class='btn-key'>2</span> (Dot Product) لإدراج نقطة الضرب القياسي.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>4</span> لإدراج <strong>VctB</strong> (وأضف <span class='btn-key'>+</span> b عند حساب التنبؤ ŷ = wᵀx + b).",
            "اضغط <span class='btn-key'>=</span> لعرض الناتج العددي."
          ],
          screen: "VctA•VctB+2 = 7",
          exampleQ: `مثال المقرر (شريحة 14): إذا كان x = ${M([[2],[3]])} و w = ${M([[4],[-1]])} و b = 2، احسب ŷ = wᵀx + b.`,
          exampleSteps: [
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>، عرّف <strong>VctA</strong> (بُعد 2) = [4, -1] و <strong>VctB</strong> (بُعد 2) = [2, 3].",
            "اضغط <span class='btn-key'>AC</span>.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>+</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: "تظهر النتيجة على الشاشة 7، إذن ŷ = 7.",
          mcqs: [
            {
              q: `مثال المقرر (شريحة 13): احسب الضرب النقطي للمتجهين ${M([[1],[2]])} و ${M([[3],[-1]])}.`,
              opts: [`1`, `5`, `-1`, `2`],
              ans: 0,
              fb: "عرّف VctA (بُعد 2) = [1, 2] و VctB (بُعد 2) = [3, -1]. اضغط AC ثم OPTN 3 OPTN ▼ 2 OPTN 4 = والنتيجة 1."
            },
            {
              q: `إذا كان w = ${M([[2],[-3],[4]])} و x = ${M([[5],[1],[-2]])} و b = 3، فما قيمة ŷ = wᵀx + b؟`,
              opts: [`2`, `-1`, `5`, `-4`],
              ans: 0,
              fb: "خزّن w في VctA و x في VctB ببُعد 3. احسب VctA•VctB + 3 فتكون النتيجة 2."
            }
          ]
        }
      },
      {
        id: "m1_norm_dist_unit",
        slideRef: "Slides 15, 17, 19",
        originalTopicEn: "Norm, Distance & Normalization",
        originalTopicAr: "معيار المتجه والمسافة الإقليدية وتوحيد المتجه (Norm, Distance & Normalization)",
        subtitle: "Compute ||u||, dist(u, v) = ||u − v||, and û = x / ||x||",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Computes the Euclidean norm (length) ||u||, the Euclidean distance ||u − v|| between two vectors, and the normalized unit vector x̂ = x / ||x||.",
          recognize: "Look for ||u||, length/magnitude of a vector, Euclidean distance dist(u, v), or unit vector / normalization.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>5</span> and store vectors in <strong>VctA</strong> and <strong>VctB</strong>.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "<strong>For Norm ||u||:</strong> Press <span class='btn-key btn-key-shift'>SHIFT</span> then <span class='btn-key'>(</span> (Abs), then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (VctA), then <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>For Distance ||u − v||:</strong> Press <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>(</span> (Abs), then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span>, then <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>For Unit Vector x / ||x||:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span>, press <span class='btn-key'>▼</span>, press <span class='btn-key'>4</span> (Unit Vector), insert <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>, close <span class='btn-key'>)</span>, and press <span class='btn-key'>=</span>."
          ],
          screen: "Abs(VctA-VctB) = 5  |  UnitV(VctA) = [ 0.6  0.8 ]",
          exampleQ: `Course Examples (Slides 17 & 19): Find dist(u, v) for u = ${M([[1],[2]])}, v = ${M([[4],[6]])}, and normalize x = ${M([[3],[4]])}.`,
          exampleSteps: [
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>, define <strong>VctA</strong> (2D) = [1, 2], <strong>VctB</strong> (2D) = [4, 6], and <strong>VctC</strong> (2D) = [3, 4].",
            "Press <span class='btn-key'>AC</span>.",
            "Distance: <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "Normalization: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>4</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>5</span> (VctC) <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `dist(u, v) = 5, and the normalized unit vector is x̂ = ${M([["0.6"],["0.8"]])}.`,
          mcqs: [
            {
              q: `Find the Euclidean norm ||u|| of u = ${M([[2],[-3],[6]])}.`,
              opts: [`7`, `5`, `11`, `49`],
              ans: 0,
              fb: "Store u in VctA (3D). Press AC, then SHIFT ( OPTN 3 ) = to obtain 7."
            },
            {
              q: `Find the Euclidean distance dist(u, v) between u = ${M([[2],[1],[-1]])} and v = ${M([[6],[4],[-1]])}.`,
              opts: [`5`, `7`, `25`, `3.61`],
              ans: 0,
              fb: "Store u in VctA and v in VctB (3D). Press AC, then SHIFT ( OPTN 3 − OPTN 4 ) = to get 5."
            },
            {
              q: `Normalize the vector x = ${M([[8],[-6]])} to obtain its unit vector x̂.`,
              opts: [`[ 0.8, -0.6 ]ᵀ`, `[ 0.6, -0.8 ]ᵀ`, `[ 0.4, -0.3 ]ᵀ`, `[ 8, -6 ]ᵀ`],
              ans: 0,
              fb: "Store x in VctA (2D). Press AC, then OPTN ▼ 4 OPTN 3 ) = to get [ 0.8, -0.6 ]ᵀ."
            }
          ]
        },
        ar: {
          explanation: "حساب المعيار الإقليدي (طول المتجه) ||u||، والمسافة الإقليدية ||u − v|| بين متجهين، والمتجه الوحيد الموحّد x̂ = x / ||x||.",
          recognize: "تظهر في الاختبار بصيغة أوجد معيار المتجه ||u|| أو طول المتجه أو المسافة الإقليدية dist(u, v) أو المتجه الوحيد (Normalization).",
          mode: "MENU → 5 (Vector)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>5</span> وخزّن المتجهات في <strong>VctA</strong> و <strong>VctB</strong>.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "<strong>لحساب المعيار ||u||:</strong> اضغط <span class='btn-key btn-key-shift'>SHIFT</span> ثم <span class='btn-key'>(</span> (Abs)، ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (VctA)، ثم <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>لحساب المسافة ||u − v||:</strong> اضغط <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>(</span> (Abs)، ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span>، ثم <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>لحساب المتجه الوحيد x / ||x||:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>▼</span> ثم <span class='btn-key'>4</span> (Unit Vector)، وأدرج <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> ثم <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "Abs(VctA-VctB) = 5  |  UnitV(VctC) = [ 0.6  0.8 ]",
          exampleQ: `أمثلة المقرر (شرائح 17 و 19): أوجد المسافة dist(u, v) بين u = ${M([[1],[2]])} و v = ${M([[4],[6]])}، ثم وحّد المتجه x = ${M([[3],[4]])}.`,
          exampleSteps: [
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>، عرّف <strong>VctA</strong> (بُعد 2) = [1, 2] و <strong>VctB</strong> (بُعد 2) = [4, 6] و <strong>VctC</strong> (بُعد 2) = [3, 4].",
            "اضغط <span class='btn-key'>AC</span>.",
            "المسافة: <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "التوحيد: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>4</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>5</span> (VctC) <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `المسافة dist(u, v) = 5، والمتجه الوحيد الموحّد هو x̂ = ${M([["0.6"],["0.8"]])}.`,
          mcqs: [
            {
              q: `أوجد المعيار الإقليدي ||u|| للمتجه u = ${M([[2],[-3],[6]])}.`,
              opts: [`7`, `5`, `11`, `49`],
              ans: 0,
              fb: "خزّن u في VctA ببُعد 3. اضغط AC ثم SHIFT ( OPTN 3 ) = فتظهر النتيجة 7."
            },
            {
              q: `أوجد المسافة الإقليدية dist(u, v) بين u = ${M([[2],[1],[-1]])} و v = ${M([[6],[4],[-1]])}.`,
              opts: [`5`, `7`, `25`, `3.61`],
              ans: 0,
              fb: "خزّن u في VctA و v في VctB ببُعد 3. اضغط AC ثم SHIFT ( OPTN 3 − OPTN 4 ) = فتظهر النتيجة 5."
            },
            {
              q: `وحّد المتجه x = ${M([[8],[-6]])} لإيجاد المتجه الوحيد x̂.`,
              opts: [`[ 0.8, -0.6 ]ᵀ`, `[ 0.6, -0.8 ]ᵀ`, `[ 0.4, -0.3 ]ᵀ`, `[ 8, -6 ]ᵀ`],
              ans: 0,
              fb: "خزّن x في VctA ببُعد 2. اضغط AC ثم OPTN ▼ 4 OPTN 3 ) = فتظهر النتيجة [ 0.8, -0.6 ]ᵀ."
            }
          ]
        }
      },
      {
        id: "m1_angle_cossim",
        slideRef: "Slides 18, 20",
        originalTopicEn: "Angles and cosine similarity",
        originalTopicAr: "الزوايا وتشابه جيب التمام (Angles and cosine similarity)",
        subtitle: "Compute angle θ and cosSim(u, v) = (uᵀv) / (||u|| ||v||)",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Computes the angle θ between two nonzero vectors and evaluates cosine similarity cosSim(u, v) = cos(θ), which ranges from −1 to 1.",
          recognize: "Look for angle between vectors, cosine similarity cosSim(u, v), or nearest direction between query and candidate vectors.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>5</span> and store the two vectors in <strong>VctA</strong> and <strong>VctB</strong>.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span>, press <span class='btn-key'>▼</span>, then press <span class='btn-key'>3</span> (Angle).",
            "Insert <strong>VctA</strong>: press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>.",
            "Insert comma: press <span class='btn-key btn-key-shift'>SHIFT</span> then <span class='btn-key'>)</span>.",
            "Insert <strong>VctB</strong> and close parenthesis: press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> to get the angle θ.",
            "For <strong>Cosine Similarity</strong>, immediately press <span class='btn-key'>cos</span> <span class='btn-key'>Ans</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "Angle(VctA,VctB) = 45  →  cos(Ans) = 0.7071067812",
          exampleQ: `Course Example (Slide 20): For query vector q = ${M([[1],[1]])} and candidate a = ${M([[2],[0]])}, find the angle θ and cosSim(q, a).`,
          exampleSteps: [
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>, define <strong>VctA</strong> (2D) = [1, 1] and <strong>VctB</strong> (2D) = [2, 0].",
            "Press <span class='btn-key'>AC</span>.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>)</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> to read θ = 45°.",
            "Press <span class='btn-key'>cos</span> <span class='btn-key'>Ans</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> to read cosSim(q, a) ≈ 0.7071."
          ],
          finalAnswer: "The angle is θ = 45° and cosSim(q, a) = 1/√2 ≈ 0.7071.",
          mcqs: [
            {
              q: `Find cosSim(u, v) for u = ${M([[1],[2],[2]])} and v = ${M([[2],[1],[-2]])}.`,
              opts: [`0`, `0.5`, `-0.5`, `1`],
              ans: 0,
              fb: "Store u in VctA and v in VctB (3D). Angle(VctA, VctB) gives 90°, and cos(90°) = 0."
            },
            {
              q: `Compute cosSim(q, c) for q = ${M([[3],[4]])} and c = ${M([[4],[3]])}.`,
              opts: [`0.96`, `0.80`, `0.75`, `1.00`],
              ans: 0,
              fb: "Angle(VctA, VctB) gives 16.2602°, and pressing cos(Ans) = yields 0.96."
            }
          ]
        },
        ar: {
          explanation: "حساب الزاوية θ بين متجهين غير صفريين وحساب تشابه جيب التمام cosSim(u, v) = cos(θ) الذي تتراوح قيمته بين −1 و 1.",
          recognize: "تظهر في الاختبار بصيغة أوجد الزاوية بين المتجهين أو تشابه جيب التمام cosSim(u, v) أو تحديد المتجه الأقرب اتجاهاً.",
          mode: "MENU → 5 (Vector)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>5</span> وخزّن المتجهين في <strong>VctA</strong> و <strong>VctB</strong>.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم السهم لأسفل <span class='btn-key'>▼</span> ثم <span class='btn-key'>3</span> (Angle).",
            "أدرج <strong>VctA</strong>: اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>.",
            "أدرج الفاصلة: اضغط <span class='btn-key btn-key-shift'>SHIFT</span> ثم <span class='btn-key'>)</span>.",
            "أدرج <strong>VctB</strong> وأغلق القوس: اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> للحصول على الزاوية θ.",
            "لحساب <strong>Cosine Similarity</strong>، اضغط فوراً <span class='btn-key'>cos</span> <span class='btn-key'>Ans</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "Angle(VctA,VctB) = 45  →  cos(Ans) = 0.7071067812",
          exampleQ: `مثال المقرر (شريحة 20): للمتجه q = ${M([[1],[1]])} والمتجه a = ${M([[2],[0]])}، أوجد الزاوية θ وتشابه جيب التمام cosSim(q, a).`,
          exampleSteps: [
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>، عرّف <strong>VctA</strong> (بُعد 2) = [1, 1] و <strong>VctB</strong> (بُعد 2) = [2, 0].",
            "اضغط <span class='btn-key'>AC</span>.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-shift'>SHIFT</span> <span class='btn-key'>)</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> فتظهر الزاوية θ = 45°.",
            "اضغط <span class='btn-key'>cos</span> <span class='btn-key'>Ans</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> فتظهر قيمة cosSim(q, a) ≈ 0.7071."
          ],
          finalAnswer: "الزاوية هي θ = 45° وتشابه جيب التمام cosSim(q, a) = 1/√2 ≈ 0.7071.",
          mcqs: [
            {
              q: `أوجد cosSim(u, v) للمتجهين u = ${M([[1],[2],[2]])} و v = ${M([[2],[1],[-2]])}.`,
              opts: [`0`, `0.5`, `-0.5`, `1`],
              ans: 0,
              fb: "خزّن u في VctA و v في VctB ببُعد 3. الزاوية Angle(VctA, VctB) تساوي 90°، و cos(90°) = 0."
            },
            {
              q: `احسب cosSim(q, c) للمتجهين q = ${M([[3],[4]])} و c = ${M([[4],[3]])}.`,
              opts: [`0.96`, `0.80`, `0.75`, `1.00`],
              ans: 0,
              fb: "الزاوية Angle(VctA, VctB) تساوي 16.2602°، وبالضغط على cos(Ans) = تظهر النتيجة 0.96."
            }
          ]
        }
      }
    ]
  },
  {
    id: 2,
    moduleLabel: "Module 2",
    originalTitle: "Matrices",
    slideRange: "Slides 27–43 (PDF pp. 19–35)",
    topics: [
      {
        id: "m2_transpose",
        slideRef: "Slide 33",
        originalTopicEn: "Transpose",
        originalTopicAr: "منقول المصفوفة (Transpose)",
        subtitle: "Compute Aᵀ and verify symmetric matrices (A = Aᵀ)",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Converts columns of an m × n matrix A into rows of an n × m matrix Aᵀ (for dimensions up to 4 × 4).",
          recognize: "Look for Aᵀ, transpose of a matrix or vector, or checking whether a square matrix is symmetric (A = Aᵀ).",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> to enter Matrix Mode.",
            "Press <span class='btn-key'>1</span> to select <strong>MatA</strong>.",
            "Select the number of rows (1 to 4) and number of columns (1 to 4).",
            "Enter all matrix entries row by row, pressing <span class='btn-key'>=</span> after each.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span>, press <span class='btn-key'>▼</span>, then press <span class='btn-key'>3</span> (Transposition) to display <code>Trn(</code>.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA), then <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ 0  6  2 ;  3  1 -1 ]",
          exampleQ: `Course Example (Slide 33): Given A = ${M([[0,3],[6,1],[2,-1]])}, find Aᵀ.`,
          exampleSteps: [
            "Press <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> → <span class='btn-key'>1</span> (MatA) → Rows <span class='btn-key'>3</span>, Cols <span class='btn-key'>2</span>.",
            "Enter 0, 3, 6, 1, 2, -1 pressing <span class='btn-key'>=</span> after each entry.",
            "Press <span class='btn-key'>AC</span>, then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `Aᵀ = ${M([[0,6,2],[3,1,-1]])}.`,
          mcqs: [
            {
              q: `Find the transpose Aᵀ of A = ${M([[1,-2,4],[0,5,-3]])}.`,
              opts: [`${M([[1,0],[-2,5],[4,-3]])}`, `${M([[4,-2,1],[-3,5,0]])}`, `${M([[1,-2],[4,0],[5,-3]])}`, `${M([[0,5,-3],[1,-2,4]])}`],
              ans: 0,
              fb: "Define MatA (2×3), press AC, then OPTN ▼ 3 OPTN 3 ) = to get the 3×2 transpose."
            },
            {
              q: `Compute (A + B)ᵀ for A = ${M([[2,1],[0,3]])} and B = ${M([[1,4],[-2,1]])}.`,
              opts: [`${M([[3,-2],[5,4]])}`, `${M([[3,5],[-2,4]])}`, `${M([[1,-3],[2,2]])}`, `${M([[3,2],[5,4]])}`],
              ans: 0,
              fb: "Define MatA and MatB (2×2). Press AC, then OPTN ▼ 3 ( OPTN 3 + OPTN 4 ) ) = to get [[3, -2], [5, 4]]."
            }
          ]
        },
        ar: {
          explanation: "تحويل أعمدة المصفوفة A ذات البُعد m × n إلى صفوف في المصفوفة المنقولة Aᵀ ذات البُعد n × m (حتى حجم 4 × 4).",
          recognize: "تظهر في الاختبار بصيغة أوجد Aᵀ أو منقول المصفوفة أو التحقق من أن المصفوفة متماثلة (A = Aᵀ).",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "اضغط <span class='btn-key'>1</span> لاختيار <strong>MatA</strong>.",
            "اختر عدد الصفوف (من 1 إلى 4) وعدد الأعمدة (من 1 إلى 4).",
            "أدخل عناصر المصفوفة صفاً بصف مع الضغط على <span class='btn-key'>=</span> بعد كل عنصر.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم السهم لأسفل <span class='btn-key'>▼</span> ثم <span class='btn-key'>3</span> (Transposition) فتظهر <code>Trn(</code>.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) ثم <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ 0  6  2 ;  3  1 -1 ]",
          exampleQ: `مثال المقرر (شريحة 33): إذا كانت A = ${M([[0,3],[6,1],[2,-1]])}، أوجد منقول المصفوفة Aᵀ.`,
          exampleSteps: [
            "اضغط <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> ثم <span class='btn-key'>1</span> (MatA) ثم الصفوف <span class='btn-key'>3</span> والأعمدة <span class='btn-key'>2</span>.",
            "أدخل 0, 3, 6, 1, 2, -1 مع الضغط على <span class='btn-key'>=</span> بعد كل رقم.",
            "اضغط <span class='btn-key'>AC</span> ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `Aᵀ = ${M([[0,6,2],[3,1,-1]])}.`,
          mcqs: [
            {
              q: `أوجد منقول المصفوفة Aᵀ للمصفوفة A = ${M([[1,-2,4],[0,5,-3]])}.`,
              opts: [`${M([[1,0],[-2,5],[4,-3]])}`, `${M([[4,-2,1],[-3,5,0]])}`, `${M([[1,-2],[4,0],[5,-3]])}`, `${M([[0,5,-3],[1,-2,4]])}`],
              ans: 0,
              fb: "عرّف MatA بحجم 2×3، اضغط AC، ثم OPTN ▼ 3 OPTN 3 ) = للحصول على المنقول بحجم 3×2."
            },
            {
              q: `احسب (A + B)ᵀ للمصفوفتين A = ${M([[2,1],[0,3]])} و B = ${M([[1,4],[-2,1]])}.`,
              opts: [`${M([[3,-2],[5,4]])}`, `${M([[3,5],[-2,4]])}`, `${M([[1,-3],[2,2]])}`, `${M([[3,2],[5,4]])}`],
              ans: 0,
              fb: "عرّف MatA و MatB بحجم 2×2. اضغط AC ثم OPTN ▼ 3 ( OPTN 3 + OPTN 4 ) ) = فتظهر النتيجة [[3, -2], [5, 4]]."
            }
          ]
        }
      },
      {
        id: "m2_add_scalar",
        slideRef: "Slides 34–36",
        originalTopicEn: "Matrix addition & Scalar multiplication of a matrix",
        originalTopicAr: "جمع المصفوفات وضرب المصفوفة في ثابت (Matrix addition & Scalar multiplication)",
        subtitle: "Compute A + B, A − B, and kA + mB in Matrix Mode",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Adds or subtracts matrices of identical dimensions (up to 4 × 4) and multiplies matrices by scalars.",
          recognize: "Look for A + B, A − B, kA, or linear expressions such as −2A + B.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> (Matrix).",
            "Define <strong>MatA</strong> by pressing <span class='btn-key'>1</span>, choosing dimensions, and entering elements.",
            "Define <strong>MatB</strong> by pressing <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> <span class='btn-key'>2</span>, choosing the same dimensions, and entering elements.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Enter the expression using <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) and <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> (MatB), then press <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ 3  -1  1 ; -1  -5  0 ]",
          exampleQ: `Course Example (Slide 36): Let A = ${M([[-1,0,0],[2,3,0]])} and B = ${M([[1,-1,1],[3,1,0]])}. Compute −2A + B.`,
          exampleSteps: [
            "Define <strong>MatA</strong> (2×3) and <strong>MatB</strong> (2×3) in <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>.",
            "Press <span class='btn-key'>AC</span>.",
            "Enter: <span class='btn-key'>-</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>+</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `−2A + B = ${M([[3,-1,1],[-1,-5,0]])}.`,
          mcqs: [
            {
              q: `Given A = ${M([[2,-1],[4,3]])} and B = ${M([[5,2],[-1,6]])}, compute 3A − 2B.`,
              opts: [`${M([[-4,-7],[14,-3]])}`, `${M([[16,1],[10,21]])}`, `${M([[-4,-1],[14,-3]])}`, `${M([[-3,-3],[5,-3]])}`],
              ans: 0,
              fb: "In Matrix Mode, 3 MatA − 2 MatB = [[-4, -7], [14, -3]]."
            },
            {
              q: `Course Example (Slide 36): If A is 2×3 and C is 2×2, what happens when computing A + C?`,
              opts: [`Dimension ERROR (undefined)`, `Returns a 2×3 matrix`, `Returns a 2×2 matrix`, `Pads C with zeros`],
              ans: 0,
              fb: "Matrices must have the exact same size to be added; otherwise the calculator displays Dimension ERROR."
            }
          ]
        },
        ar: {
          explanation: "جمع أو طرح المصفوفات ذات الأبعاد المتطابقة (حتى حجم 4 × 4) وضرب المصفوفات في أعداد ثابتة.",
          recognize: "تظهر في الاختبار بصيغة A + B أو A − B أو kA أو تعبير خطي مثل −2A + B.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "عرّف <strong>MatA</strong> بالضغط على <span class='btn-key'>1</span> واختيار الأبعاد وإدخال العناصر.",
            "عرّف <strong>MatB</strong> بالضغط على <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> <span class='btn-key'>2</span> واختيار نفس الأبعاد وإدخال العناصر.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اكتب العملية باستخدام <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) و <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> (MatB)، ثم اضغط <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ 3  -1  1 ; -1  -5  0 ]",
          exampleQ: `مثال المقرر (شريحة 36): إذا كانت A = ${M([[-1,0,0],[2,3,0]])} و B = ${M([[1,-1,1],[3,1,0]])}، احسب −2A + B.`,
          exampleSteps: [
            "عرّف <strong>MatA</strong> (بحجم 2×3) و <strong>MatB</strong> (بحجم 2×3) في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>.",
            "اضغط <span class='btn-key'>AC</span>.",
            "أدخل: <span class='btn-key'>-</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>+</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `−2A + B = ${M([[3,-1,1],[-1,-5,0]])}.`,
          mcqs: [
            {
              q: `إذا كانت A = ${M([[2,-1],[4,3]])} و B = ${M([[5,2],[-1,6]])}، احسب 3A − 2B.`,
              opts: [`${M([[-4,-7],[14,-3]])}`, `${M([[16,1],[10,21]])}`, `${M([[-4,-1],[14,-3]])}`, `${M([[-3,-3],[5,-3]])}`],
              ans: 0,
              fb: "في وضع المصفوفات، 3 MatA − 2 MatB يعطي [[-4, -7], [14, -3]]."
            },
            {
              q: `مثال المقرر (شريحة 36): إذا كانت A بحجم 2×3 و C بحجم 2×2، ماذا يحدث عند حساب A + C؟`,
              opts: [`Dimension ERROR (عملية غير معرفة)`, `تنتج مصفوفة 2×3`, `تنتج مصفوفة 2×2`, `تُملأ C بالأصفار`],
              ans: 0,
              fb: "يشترط لجمع المصفوفات تطابق أبعادها، وإلا تظهر رسالة Dimension ERROR."
            }
          ]
        }
      },
      {
        id: "m2_mult",
        slideRef: "Slides 37–41",
        originalTopicEn: "Product of matrices and linear equations & Matrix-matrix multiplication",
        originalTopicAr: "ضرب المصفوفات في المتجهات وضرب المصفوفات (Matrix Multiplication Ax & AB)",
        subtitle: "Compute Ax and AB for compatible matrices up to 4 × 4",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Multiplies an m × n matrix A by an n × l matrix B (or column vector x) to produce an m × l product matrix.",
          recognize: "Look for Ax, AB, BA, or evaluating a linear combination of matrix columns.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> (Matrix).",
            "Define <strong>MatA</strong> (dimensions m × n) using <span class='btn-key'>1</span>.",
            "Define <strong>MatB</strong> (dimensions n × l) using <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> <span class='btn-key'>2</span>.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> (MatB) <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ -1  -4 ;  0  -3 ]",
          exampleQ: `Course Example (Slide 40): Compute AB for A = ${M([[2,-1,0],[1,-1,1]])} and B = ${M([[0,-2],[1,0],[1,-1]])}.`,
          exampleSteps: [
            "Define <strong>MatA</strong> (2×3) and <strong>MatB</strong> (3×2) in <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>.",
            "Press <span class='btn-key'>AC</span>.",
            "Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `AB = ${M([[-1,-4],[0,-3]])}.`,
          mcqs: [
            {
              q: `Compute Ax for A = ${M([[1,3,1],[2,-1,1]])} and x = ${M([[2],[-1],[4]])}.`,
              opts: [`${M([[3],[9]])}`, `${M([[3],[7]])}`, `${M([[5],[9]])}`, `${M([[1],[5]])}`],
              ans: 0,
              fb: "Define MatA (2×3) and MatB (3×1). Press AC, then OPTN 3 × OPTN 4 = to obtain [[3], [9]]."
            },
            {
              q: `Let A = ${M([[1,2],[3,4]])} and B = ${M([[0,1],[2,-1]])}. Find BA.`,
              opts: [`${M([[3,4],[-1,0]])}`, `${M([[4,-1],[8,-1]])}`, `${M([[3,4],[1,0]])}`, `${M([[0,2],[6,-4]])}`],
              ans: 0,
              fb: "Enter A in MatA and B in MatB, then compute OPTN 4 (MatB) × OPTN 3 (MatA) = [[3, 4], [-1, 0]]."
            }
          ]
        },
        ar: {
          explanation: "ضرب مصفوفة A ذات بُعد m × n في مصفوفة B ذات بُعد n × l (أو متجه عمودي x) للحصول على مصفوفة ناتجة ببُعد m × l.",
          recognize: "تظهر في الاختبار بصيغة أوجد Ax أو AB أو BA أو حساب تركيبة خطية من أعمدة المصفوفة.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "عرّف <strong>MatA</strong> (بأبعاد m × n) باستخدام <span class='btn-key'>1</span>.",
            "عرّف <strong>MatB</strong> (بأبعاد n × l) باستخدام <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> <span class='btn-key'>2</span>.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> (MatB) <span class='btn-key'>=</span>."
          ],
          screen: "MatAns = [ -1  -4 ;  0  -3 ]",
          exampleQ: `مثال المقرر (شريحة 40): احسب حاصل الضرب AB للمصفوفتين A = ${M([[2,-1,0],[1,-1,1]])} و B = ${M([[0,-2],[1,0],[1,-1]])}.`,
          exampleSteps: [
            "عرّف <strong>MatA</strong> (بحجم 2×3) و <strong>MatB</strong> (بحجم 3×2) في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>.",
            "اضغط <span class='btn-key'>AC</span>.",
            "اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `AB = ${M([[-1,-4],[0,-3]])}.`,
          mcqs: [
            {
              q: `احسب Ax للمصفوفة A = ${M([[1,3,1],[2,-1,1]])} والمتجه x = ${M([[2],[-1],[4]])}.`,
              opts: [`${M([[3],[9]])}`, `${M([[3],[7]])}`, `${M([[5],[9]])}`, `${M([[1],[5]])}`],
              ans: 0,
              fb: "عرّف MatA (بحجم 2×3) و MatB (بحجم 3×1). اضغط AC ثم OPTN 3 × OPTN 4 = فتظهر النتيجة [[3], [9]]."
            },
            {
              q: `إذا كانت A = ${M([[1,2],[3,4]])} و B = ${M([[0,1],[2,-1]])}، أوجد BA.`,
              opts: [`${M([[3,4],[-1,0]])}`, `${M([[4,-1],[8,-1]])}`, `${M([[3,4],[1,0]])}`, `${M([[0,2],[6,-4]])}`],
              ans: 0,
              fb: "أدخل A في MatA و B في MatB، ثم احسب OPTN 4 (MatB) × OPTN 3 (MatA) = [[3, 4], [-1, 0]]."
            }
          ]
        }
      },
      {
        id: "m2_inv_det",
        slideRef: "Slides 42–43",
        originalTopicEn: "Invertible Matrices & Inverse of a 2 × 2 Matrix",
        originalTopicAr: "المصفوفات القابلة للانعكاس ومعكوس المصفوفة والمحدد (Invertible Matrices & Inverse)",
        subtitle: "Compute determinant |A| and matrix inverse A⁻¹",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Computes the determinant |A| and the matrix inverse A⁻¹ for square matrices (2 × 2, 3 × 3, or 4 × 4). If |A| = 0, the matrix is singular and has no inverse.",
          recognize: "Look for A⁻¹, inverse of a matrix, determinant |A|, or checking if a matrix is invertible / nonsingular.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> (Matrix).",
            "Press <span class='btn-key'>1</span> (MatA), select square dimensions (2×2, 3×3, or 4×4), and enter all elements.",
            "Press <span class='btn-key'>AC</span> to open the calculation screen.",
            "<strong>For Determinant |A|:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant), then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>For Inverse A⁻¹:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA), then press the <span class='btn-key'>x⁻¹</span> key, then press <span class='btn-key'>=</span>.",
            "Use the arrow keys to highlight each cell in MatAns and read the exact fraction shown at the bottom right."
          ],
          screen: "Det(MatA) = 6  |  MatAns = [ 5/6  -1/2 ; -1/2  1/2 ]",
          exampleQ: `Find |A| and A⁻¹ for A = ${M([[3,3],[3,5]])} (used in Slide 87).`,
          exampleSteps: [
            "Define <strong>MatA</strong> (2×2) = [[3, 3], [3, 5]] in <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> and press <span class='btn-key'>AC</span>.",
            "Determinant: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> → 6.",
            "Inverse: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>x⁻¹</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `|A| = 6 (nonsingular), and A⁻¹ = ${M([["5/6","-1/2"],["-1/2","1/2"]])}.`,
          mcqs: [
            {
              q: `Find the inverse A⁻¹ of A = ${M([[4,7],[2,6]])}.`,
              opts: [`${M([["0.6","-0.7"],["-0.2","0.4"]])}`, `${M([["0.4","-0.7"],["-0.2","0.6"]])}`, `${M([["6","-7"],["-2","4"]])}`, `Singular (no inverse)`],
              ans: 0,
              fb: "Define MatA (2×2) = [[4, 7], [2, 6]]. Press AC, then OPTN 3 x⁻¹ = to obtain [[0.6, -0.7], [-0.2, 0.4]]."
            },
            {
              q: `Check if B = ${M([[1,3,8],[1,2,6],[0,1,2]])} is invertible.`,
              opts: [`Not invertible (|B| = 0)`, `Invertible (|B| = 2)`, `Invertible (|B| = -1)`, `Invertible (|B| = 4)`],
              ans: 0,
              fb: "Enter B (3×3) into MatA. Det(MatA) = 0 (and MatA⁻¹ gives Math ERROR), so B is singular."
            }
          ]
        },
        ar: {
          explanation: "حساب محدد المصفوفة |A| ومعكوس المصفوفة A⁻¹ للمصفوفات المربعة (2 × 2 أو 3 × 3 أو 4 × 4). إذا كان |A| = 0 فالمصفوفة شاذة وليس لها معكوس.",
          recognize: "تظهر في الاختبار بصيغة أوجد معكوس المصفوفة A⁻¹ أو المحدد |A| أو هل المصفوفة قابلة للانعكاس.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "اضغط <span class='btn-key'>1</span> (MatA)، اختر الأبعاد المربعة (2×2 أو 3×3 أو 4×4) وأدخل جميع العناصر.",
            "اضغط <span class='btn-key'>AC</span> للانتقال إلى شاشة الحساب.",
            "<strong>لحساب المحدد |A|:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant)، ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>لحساب المعكوس A⁻¹:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA)، ثم اضغط زر <span class='btn-key'>x⁻¹</span>، ثم اضغط <span class='btn-key'>=</span>.",
            "حرك الأسهم على خلايا المصفوفة الناتجة لقراءة الكسر الدقيق أسفل يمين الشاشة."
          ],
          screen: "Det(MatA) = 6  |  MatAns = [ 5/6  -1/2 ; -1/2  1/2 ]",
          exampleQ: `أوجد المحدد |A| والمعكوس A⁻¹ للمصفوفة A = ${M([[3,3],[3,5]])} (المستخدمة في شريحة 87).`,
          exampleSteps: [
            "عرّف <strong>MatA</strong> (بحجم 2×2) = [[3, 3], [3, 5]] في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> واضغط <span class='btn-key'>AC</span>.",
            "المحدد: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span> ويعطي 6.",
            "المعكوس: <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>x⁻¹</span> <span class='btn-key'>=</span>."
          ],
          finalAnswer: `|A| = 6 (قابلة للانعكاس)، والمعكوس هو A⁻¹ = ${M([["5/6","-1/2"],["-1/2","1/2"]])}.`,
          mcqs: [
            {
              q: `أوجد معكوس المصفوفة A⁻¹ للمصفوفة A = ${M([[4,7],[2,6]])}.`,
              opts: [`${M([["0.6","-0.7"],["-0.2","0.4"]])}`, `${M([["0.4","-0.7"],["-0.2","0.6"]])}`, `${M([["6","-7"],["-2","4"]])}`, `غير قابلة للانعكاس`],
              ans: 0,
              fb: "عرّف MatA (بحجم 2×2) = [[4, 7], [2, 6]]. اضغط AC ثم OPTN 3 x⁻¹ = فتظهر النتيجة [[0.6, -0.7], [-0.2, 0.4]]."
            },
            {
              q: `تحقق مما إذا كانت المصفوفة B = ${M([[1,3,8],[1,2,6],[0,1,2]])} قابلة للانعكاس.`,
              opts: [`غير قابلة للانعكاس (|B| = 0)`, `قابلة للانعكاس (|B| = 2)`, `قابلة للانعكاس (|B| = -1)`, `قابلة للانعكاس (|B| = 4)`],
              ans: 0,
              fb: "أدخل B (بحجم 3×3) في MatA. نجد أن Det(MatA) = 0 (وتظهر رسالة Math ERROR عند حساب المعكوس)، إذن المصفوفة شاذة."
            }
          ]
        }
      }
    ]
  },
  {
    id: 3,
    moduleLabel: "Module 3",
    originalTitle: "Systems of Linear Equations",
    slideRange: "Slides 51–65 (PDF pp. 36–51)",
    topics: [
      {
        id: "m3_simul_eq",
        slideRef: "Slides 52, 54, 57–65",
        originalTopicEn: "Systems of Linear Equations & Gauss Elimination",
        originalTopicAr: "حل أنظمة المعادلات الخطية وحذف غاوس (Systems of Linear Equations & Gauss Elimination)",
        subtitle: "Solve 2×2, 3×3, and 4×4 systems and classify Unique, Infinite, or No Solution",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Directly solves systems of n linear equations in n unknowns (n = 2, 3, or 4) and identifies whether the system has a unique solution, infinitely many solutions (Infinite Sol), or no solution (No Solution).",
          recognize: "Look for Ax = b, solving a system of linear equations, Gauss Elimination, back substitution, or classifying consistent vs. inconsistent systems.",
          mode: "MENU → (-) [A: Equation/Func] → 1 (Simul Equation)",
          steps: [
            "Rewrite each equation in standard form: <code>a₁x + b₁y + c₁z = d₁</code>.",
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>(-)</span> (marked with red letter <strong>A</strong> for Equation/Func).",
            "Press <span class='btn-key'>1</span> to select <strong>Simul Equation</strong>.",
            "Press <span class='btn-key'>2</span>, <span class='btn-key'>3</span>, or <span class='btn-key'>4</span> for the number of unknowns.",
            "Enter all coefficients and right-hand constants row by row, pressing <span class='btn-key'>=</span> after each number.",
            "Press <span class='btn-key'>=</span> to view x, then press <span class='btn-key'>=</span> again for y, and again for z.",
            "If the screen shows <strong>No Solution</strong>, the system is inconsistent. If it shows <strong>Infinite Sol</strong>, there are infinitely many solutions."
          ],
          screen: "x = 0  |  y = 3  |  z = -4",
          exampleQ: `Course Example (Slide 58): Solve the system:<br>x₁ + 2x₂ + x₃ = 2<br>2x₁ + 3x₂ + x₃ = 5<br>6x₁ + 4x₂ + x₃ = 8`,
          exampleSteps: [
            "Press <span class='btn-key'>MENU</span> <span class='btn-key'>(-)</span> → <span class='btn-key'>1</span> → <span class='btn-key'>3</span> (3 unknowns).",
            "Row 1: <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "Row 2: <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>5</span> <span class='btn-key'>=</span>.",
            "Row 3: <span class='btn-key'>6</span> <span class='btn-key'>=</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>8</span> <span class='btn-key'>=</span>.",
            "Press <span class='btn-key'>=</span> repeatedly to read x, y, and z."
          ],
          finalAnswer: "x₁ = 0, x₂ = 3, x₃ = −4.",
          mcqs: [
            {
              q: `Course Exercise (Slide 65): Solve x + y + z = 4, −x − y + z = −2, 2x − y + 2z = 2.`,
              opts: [`(1, 2, 1)`, `(2, 1, 1)`, `(1, 1, 2)`, `No Solution`],
              ans: 0,
              fb: "In MENU A → 1 → 3, enter [1, 1, 1, 4], [-1, -1, 1, -2], [2, -1, 2, 2]. Pressing = gives x = 1, y = 2, z = 1."
            },
            {
              q: `Course Example (Slide 64): Solve x₁ + 2x₂ + 2x₃ = 2, 2x₁ + 4x₂ + 6x₃ = 8, 3x₁ + 6x₂ + 8x₃ = 10.`,
              opts: [`Infinite Sol`, `No Solution`, `(0, 0, 2)`, `(-2, 0, 2)`],
              ans: 0,
              fb: "Entering the coefficients into MENU A → 1 → 3 displays Infinite Sol."
            },
            {
              q: `Course Example (Slide 57): Classify the system x − y = −1 and x − y = 0.`,
              opts: [`No Solution`, `Infinite Sol`, `(0, 1)`, `(-1, 0)`],
              ans: 0,
              fb: "In MENU A → 1 → 2, enter [1, -1, -1] and [1, -1, 0]. Pressing = displays No Solution."
            }
          ]
        },
        ar: {
          explanation: "حل أنظمة المعادلات الخطية المكونة من n معادلة في n مجهول (2 أو 3 أو 4 مجاهيل) مباشرة، وتحديد ما إذا كان للنظام حل وحيد أو عدد لا نهائي من الحلول (Infinite Sol) أو لا يوجد حل (No Solution).",
          recognize: "تظهر في الاختبار بصيغة حل النظام Ax = b أو استخدام حذف غاوس (Gauss Elimination) أو تصنيف النظام من حيث وجود حلول.",
          mode: "MENU → (-) [A: Equation/Func] → 1 (Simul Equation)",
          steps: [
            "رتب كل معادلة بالصورة القياسية: <code>a₁x + b₁y + c₁z = d₁</code>.",
            "اضغط <span class='btn-key'>MENU</span> ثم زر <span class='btn-key'>(-)</span> (المشار إليه بالحرف الأحمر <strong>A</strong> لوضع المعادلات).",
            "اضغط <span class='btn-key'>1</span> لاختيار <strong>Simul Equation</strong>.",
            "اضغط <span class='btn-key'>2</span> أو <span class='btn-key'>3</span> أو <span class='btn-key'>4</span> حسب عدد المجاهيل.",
            "أدخل جميع المعاملات والثوابت صفاً بصف مع الضغط على <span class='btn-key'>=</span> بعد كل رقم.",
            "اضغط <span class='btn-key'>=</span> لعرض قيمة x، ثم <span class='btn-key'>=</span> لعرض y، ثم <span class='btn-key'>=</span> لعرض z.",
            "إذا ظهرت رسالة <strong>No Solution</strong> فالنظام ليس له حل، وإذا ظهرت <strong>Infinite Sol</strong> فله عدد لا نهائي من الحلول."
          ],
          screen: "x = 0  |  y = 3  |  z = -4",
          exampleQ: `مثال المقرر (شريحة 58): حل النظام:<br>x₁ + 2x₂ + x₃ = 2<br>2x₁ + 3x₂ + x₃ = 5<br>6x₁ + 4x₂ + x₃ = 8`,
          exampleSteps: [
            "اضغط <span class='btn-key'>MENU</span> <span class='btn-key'>(-)</span> ثم <span class='btn-key'>1</span> ثم <span class='btn-key'>3</span> (3 مجاهيل).",
            "الصف الأول: <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "الصف الثاني: <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>5</span> <span class='btn-key'>=</span>.",
            "الصف الثالث: <span class='btn-key'>6</span> <span class='btn-key'>=</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>8</span> <span class='btn-key'>=</span>.",
            "اضغط <span class='btn-key'>=</span> بالتتابع لقراءة قيم x و y و z."
          ],
          finalAnswer: "x₁ = 0، x₂ = 3، x₃ = −4.",
          mcqs: [
            {
              q: `تمرين المقرر (شريحة 65): حل النظام x + y + z = 4، −x − y + z = −2، 2x − y + 2z = 2.`,
              opts: [`(1, 2, 1)`, `(2, 1, 1)`, `(1, 1, 2)`, `No Solution`],
              ans: 0,
              fb: "في MENU A ← 1 ← 3، أدخل [1, 1, 1, 4] و [-1, -1, 1, -2] و [2, -1, 2, 2]. بالضغط على = تظهر النتيجة x = 1, y = 2, z = 1."
            },
            {
              q: `مثال المقرر (شريحة 64): حل النظام x₁ + 2x₂ + 2x₃ = 2، 2x₁ + 4x₂ + 6x₃ = 8، 3x₁ + 6x₂ + 8x₃ = 10.`,
              opts: [`Infinite Sol`, `No Solution`, `(0, 0, 2)`, `(-2, 0, 2)`],
              ans: 0,
              fb: "عند إدخال المعاملات في MENU A ← 1 ← 3 تظهر رسالة Infinite Sol."
            },
            {
              q: `مثال المقرر (شريحة 57): صنّف النظام x − y = −1 و x − y = 0.`,
              opts: [`No Solution`, `Infinite Sol`, `(0, 1)`, `(-1, 0)`],
              ans: 0,
              fb: "في MENU A ← 1 ← 2، أدخل [1, -1, -1] و [1, -1, 0] فتظهر رسالة No Solution."
            }
          ]
        }
      }
    ]
  },
  {
    id: 4,
    moduleLabel: "Module 4",
    originalTitle: "Column Space, Independence, Basis, Rank & Projections",
    slideRange: "Slides 73–87 (PDF pp. 52–66)",
    topics: [
      {
        id: "m4_indep_rank",
        slideRef: "Slides 73–76",
        originalTopicEn: "The Column Vectors of A, Independence & Basis and rank",
        originalTopicAr: "أعمدة المصفوفة والاستقلال الخطي والأساس والرتبة (Independence, Basis & Rank)",
        subtitle: "Test linear independence, full rank, and b ∈ Col(A) via Determinant or Simul Equation",
        solvability: "PARTIALLY SOLVABLE",
        en: {
          explanation: "Uses the determinant of an n × n matrix (n = 2, 3, or 4) to test whether n vectors in ℝⁿ are linearly independent (|A| ≠ 0) and have full rank n. Also tests if b ∈ Col(A) by solving Ax = b.",
          recognize: "Look for linearly independent vs. dependent vectors, basis of Col(A), rank(A), or checking whether b ∈ Col(A).",
          mode: "MENU → 4 (Matrix) or MENU → (-) [A: Equation/Func] → 1",
          steps: [
            "<strong>To test independence of n vectors in ℝⁿ (n = 2, 3, 4):</strong>",
            "Press <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> and enter the n vectors as columns of <strong>MatA</strong> (n × n).",
            "Press <span class='btn-key'>AC</span>, then press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant) <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>Manual Interpretation:</strong> If Det(MatA) ≠ 0, the vectors are linearly independent, form a basis for ℝⁿ, and rank(A) = n. If Det(MatA) = 0, they are linearly dependent and rank(A) < n.",
            "<strong>To test if b ∈ Col(A) for an n × n matrix A:</strong> Solve Ax = b in <span class='btn-key'>MENU</span> <span class='btn-key'>(-)</span> <span class='btn-key'>1</span>. If a solution exists, b ∈ Col(A); if No Solution, b ∉ Col(A)."
          ],
          screen: "Det(MatA) = 24  (≠ 0 → Independent, Rank = 3)",
          exampleQ: `Course Examples (Slides 74–76): Test linear independence and find the rank of A₂ = ${M([[1,2,3],[0,4,5],[0,0,6]])} and A₃ = ${M([[1,2,5],[1,2,5],[1,2,5]])}.`,
          exampleSteps: [
            "For A₂: Enter 3×3 matrix into <strong>MatA</strong> in <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>, press <span class='btn-key'>AC</span>, and compute <code>Det(MatA)</code> → 24.",
            "Since 24 ≠ 0, the columns of A₂ are independent and rank(A₂) = 3.",
            "For A₃: Enter 3×3 matrix into <strong>MatA</strong> and compute <code>Det(MatA)</code> → 0.",
            "Since Det = 0, the columns of A₃ are dependent and rank(A₃) < 3 (all columns are multiples of [1, 1, 1]ᵀ, so rank(A₃) = 1)."
          ],
          finalAnswer: "A₂ has linearly independent columns and rank(A₂) = 3; A₃ has linearly dependent columns and rank(A₃) = 1.",
          mcqs: [
            {
              q: `Determine if v₁ = ${M([[1],[0],[2]])}, v₂ = ${M([[2],[1],[5]])}, v₃ = ${M([[0],[3],[1]])} are linearly independent.`,
              opts: [`Independent (|A| = -2 ≠ 0)`, `Dependent (|A| = 0)`, `Independent (|A| = 0)`, `Dependent (|A| = 4)`],
              ans: 0,
              fb: "Form 3×3 MatA from v₁, v₂, v₃. Det(MatA) = -2 ≠ 0, so the vectors are linearly independent."
            },
            {
              q: `What is rank(A) for A = ${M([[2,4,1],[1,2,3],[3,6,4]])}?`,
              opts: [`2 (|A| = 0, two independent columns)`, `3 (|A| = 6)`, `3 (|A| = -4)`, `1`],
              ans: 0,
              fb: "Det(MatA) = 0 because column 2 is twice column 1, so rank(A) < 3. Since columns 1 and 3 are not multiples, rank(A) = 2."
            }
          ]
        },
        ar: {
          explanation: "استخدام محدد المصفوفة المربعة n × n (حيث n = 2 أو 3 أو 4) للتحقق من الاستقلال الخطي للمتجهات (|A| ≠ 0) وتحديد الرتبة الكاملة n، وكذلك التحقق من انتماء متجه b إلى فضاء الأعمدة Col(A) بحل Ax = b.",
          recognize: "تظهر في الاختبار بصيغة هل المتجهات مستقلة خطياً أم مرتبطة خطياً، أو أوجد أساس فضاء الأعمدة Col(A)، أو أوجد الرتبة rank(A).",
          mode: "MENU → 4 (Matrix) أو MENU → (-) [A: Equation/Func] → 1",
          steps: [
            "<strong>لاختبار الاستقلال الخطي لعدد n من المتجهات في ℝⁿ (n = 2, 3, 4):</strong>",
            "اضغط <span class='btn-key'>MENU</span> <span class='btn-key'>4</span> وأدخل المتجهات كأعمدة في <strong>MatA</strong> (بحجم n × n).",
            "اضغط <span class='btn-key'>AC</span>، ثم اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant) <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> (MatA) <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "<strong>الخطوة اليدوية للتفسير:</strong> إذا كان Det(MatA) ≠ 0، فالمتجهات مستقلة خطياً وتشكل أساساً لـ ℝⁿ وتكون الرتبة rank(A) = n. وإذا كان Det(MatA) = 0، فهي مرتبطة خطياً وتكون الرتبة أقل من n.",
            "<strong>لاختبار هل b ∈ Col(A) لمصفوفة مربعة A:</strong> حل النظام Ax = b في <span class='btn-key'>MENU</span> <span class='btn-key'>(-)</span> <span class='btn-key'>1</span>؛ إذا وُجد حل فإن b ∈ Col(A)، وإذا ظهر No Solution فإن b ∉ Col(A)."
          ],
          screen: "Det(MatA) = 24  (≠ 0 ← مستقلة خطياً والرتبة 3)",
          exampleQ: `أمثلة المقرر (شرائح 74–76): اختبر الاستقلال الخطي وأوجد رتبة المصفوفتين A₂ = ${M([[1,2,3],[0,4,5],[0,0,6]])} و A₃ = ${M([[1,2,5],[1,2,5],[1,2,5]])}.`,
          exampleSteps: [
            "للمصفوفة A₂: أدخلها بحجم 3×3 في <strong>MatA</strong> في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>، اضغط <span class='btn-key'>AC</span>، واحسب <code>Det(MatA)</code> فتظهر 24.",
            "بما أن 24 ≠ 0، فإن أعمدة A₂ مستقلة خطياً والرتبة rank(A₂) = 3.",
            "للمصفوفة A₃: أدخلها بحجم 3×3 في <strong>MatA</strong> واحسب <code>Det(MatA)</code> فتظهر 0.",
            "بما أن المحدد يساوي 0، فإن أعمدة A₃ مرتبطة خطياً والرتبة rank(A₃) < 3 (جميع الأعمدة مضاعفات للمتجه [1, 1, 1]ᵀ، إذن rank(A₃) = 1)."
          ],
          finalAnswer: "أعمدة A₂ مستقلة خطياً ورتبتها rank(A₂) = 3؛ أما أعمدة A₃ فمرتبطة خطياً ورتبتها rank(A₃) = 1.",
          mcqs: [
            {
              q: `حدد ما إذا كانت المتجهات v₁ = ${M([[1],[0],[2]])} و v₂ = ${M([[2],[1],[5]])} و v₃ = ${M([[0],[3],[1]])} مستقلة خطياً.`,
              opts: [`مستقلة خطياً (|A| = -2 ≠ 0)`, `مرتبطة خطياً (|A| = 0)`, `مستقلة خطياً (|A| = 0)`, `مرتبطة خطياً (|A| = 4)`],
              ans: 0,
              fb: "كوّن مصفوفة 3×3 في MatA من المتجهات الثلاثة. المحدد Det(MatA) = -2 ≠ 0، إذن المتجهات مستقلة خطياً."
            },
            {
              q: `ما هي رتبة المصفوفة A = ${M([[2,4,1],[1,2,3],[3,6,4]])}؟`,
              opts: [`2 (|A| = 0 ويوجد عمودان مستقلان)`, `3 (|A| = 6)`, `3 (|A| = -4)`, `1`],
              ans: 0,
              fb: "قيمة المحدد Det(MatA) = 0 لأن العمود الثاني ضعف الأول، فالرتبة أقل من 3. وبما أن العمودين الأول والثالث غير متوازيين، فالرتبة تساوي 2."
            }
          ]
        }
      },
      {
        id: "m4_proj_line",
        slideRef: "Slides 81–82",
        originalTopicEn: "Projection of the vector b onto a line",
        originalTopicAr: "إسقاط المتجه b على خط مستقيم (Projection of the vector b onto a line)",
        subtitle: "Compute x̂ = (aᵀb)/(aᵀa), p = x̂a, error e = b − p, and P = (aaᵀ)/(aᵀa)",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Projects a vector b onto the line spanned by vector a, finding the scalar multiplier x̂, the projection vector p, the orthogonal error e = b − p, and the projection matrix P.",
          recognize: "Look for projecting b onto a line through a, finding x̂, p, error vector e, or projection matrix P = (aaᵀ)/(aᵀa).",
          mode: "MENU → 5 (Vector) for x̂, p, e  |  MENU → 4 (Matrix) for P",
          steps: [
            "<strong>Part 1 (Vector Mode – MENU 5) for x̂, p, and e:</strong>",
            "Store vector <code>a</code> in <strong>VctA</strong> and vector <code>b</code> in <strong>VctB</strong>, then press <span class='btn-key'>AC</span>.",
            "Compute x̂: Press <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>÷</span> <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "Compute p = x̂a: Press <span class='btn-key'>Ans</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "Compute e = b − p: Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> (VctAns) <span class='btn-key'>=</span>.",
            "<strong>Part 2 (Matrix Mode – MENU 4) for Projection Matrix P:</strong>",
            "Enter column vector <code>a</code> as an n × 1 matrix in <strong>MatA</strong>, press <span class='btn-key'>AC</span>, and compute <code>(MatA × Trn(MatA)) ÷ Det(Trn(MatA) × MatA)</code>."
          ],
          screen: "x̂ = 2  |  p = [ 2  2 ]ᵀ  |  e = [ 1  -1 ]ᵀ  |  P = [ 0.5  0.5 ; 0.5  0.5 ]",
          exampleQ: `Course Example (Slide 82): Project b = ${M([[3],[1]])} onto the line through a = ${M([[1],[1]])}. Find x̂, p, e, and P.`,
          exampleSteps: [
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>, define <strong>VctA</strong> (2D) = [1, 1] and <strong>VctB</strong> (2D) = [3, 1], then press <span class='btn-key'>AC</span>.",
            "Compute <code>(VctA•VctB) ÷ (VctA•VctA)</code> = 2 (so x̂ = 2).",
            "Compute <code>Ans × VctA</code> = [2, 2]ᵀ (projection p).",
            "Compute <code>VctB − VctAns</code> = [1, -1]ᵀ (error e).",
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>, define <strong>MatA</strong> (2×1) = [[1], [1]] and compute <code>(MatA × Trn(MatA)) ÷ Det(Trn(MatA) × MatA)</code>."
          ],
          finalAnswer: `x̂ = 2, p = ${M([[2],[2]])}, e = ${M([[1],[-1]])}, and P = ${M([["0.5","0.5"],["0.5","0.5"]])}.`,
          mcqs: [
            {
              q: `Find the projection p of b = ${M([[4],[3]])} onto the line through a = ${M([[1],[2]])}.`,
              opts: [`${M([[2],[4]])}`, `${M([[1],[2]])}`, `${M([[2],[1]])}`, `${M([[4],[2]])}`],
              ans: 0,
              fb: "In Vector Mode, x̂ = (VctA•VctB) ÷ (VctA•VctA) = 10 ÷ 5 = 2. Then p = 2 × VctA = [2, 4]ᵀ."
            },
            {
              q: `Find the projection matrix P onto the line through a = ${M([[1],[2],[2]])}.`,
              opts: [`1/9 ${M([[1,2,2],[2,4,4],[2,4,4]])}`, `1/3 ${M([[1,2,2],[2,4,4],[2,4,4]])}`, `1/9 ${M([[1,0,0],[0,4,0],[0,0,4]])}`, `1/5 ${M([[1,2,2],[2,4,4],[2,4,4]])}`],
              ans: 0,
              fb: "In Matrix Mode, MatA (3×1) = [[1], [2], [2]]. Det(Trn(MatA)×MatA) = 9, and MatA×Trn(MatA) gives the numerator matrix."
            }
          ]
        },
        ar: {
          explanation: "إسقاط المتجه b على الخط المستقيم المار بالمتجه a لإيجاد المعامل القياسي x̂، ومتجه الإسقاط p، ومتجه الخطأ العمودي e = b − p، ومصفوفة الإسقاط P.",
          recognize: "تظهر في الاختبار بصيغة إسقاط المتجه b على خط مستقيم أو أوجد x̂ أو متجه الإسقاط p أو متجه الخطأ e أو مصفوفة الإسقاط P = (aaᵀ)/(aᵀa).",
          mode: "MENU → 5 (Vector) لحساب x̂ و p و e  |  MENU → 4 (Matrix) لحساب P",
          steps: [
            "<strong>الجزء 1 (وضع المتجهات – MENU 5) لحساب x̂ و p و e:</strong>",
            "خزّن المتجه <code>a</code> في <strong>VctA</strong> والمتجه <code>b</code> في <strong>VctB</strong>، ثم اضغط <span class='btn-key'>AC</span>.",
            "احسب x̂: اضغط <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>)</span> <span class='btn-key'>÷</span> <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>.",
            "احسب p = x̂a: اضغط <span class='btn-key'>Ans</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "احسب e = b − p: اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>1</span> (VctAns) <span class='btn-key'>=</span>.",
            "<strong>الجزء 2 (وضع المصفوفات – MENU 4) لحساب مصفوفة الإسقاط P:</strong>",
            "أدخل المتجه العمودي <code>a</code> كمصفوفة n × 1 في <strong>MatA</strong>، اضغط <span class='btn-key'>AC</span>، واحسب <code>(MatA × Trn(MatA)) ÷ Det(Trn(MatA) × MatA)</code>."
          ],
          screen: "x̂ = 2  |  p = [ 2  2 ]ᵀ  |  e = [ 1  -1 ]ᵀ  |  P = [ 0.5  0.5 ; 0.5  0.5 ]",
          exampleQ: `مثال المقرر (شريحة 82): أسقط المتجه b = ${M([[3],[1]])} على الخط المار بالمتجه a = ${M([[1],[1]])}، وأوجد x̂ و p و e ومصفوفة الإسقاط P.`,
          exampleSteps: [
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>5</span>، عرّف <strong>VctA</strong> (بُعد 2) = [1, 1] و <strong>VctB</strong> (بُعد 2) = [3, 1]، ثم اضغط <span class='btn-key'>AC</span>.",
            "احسب <code>(VctA•VctB) ÷ (VctA•VctA)</code> = 2 (إذن x̂ = 2).",
            "احسب <code>Ans × VctA</code> = [2, 2]ᵀ (متجه الإسقاط p).",
            "احسب <code>VctB − VctAns</code> = [1, -1]ᵀ (متجه الخطأ e).",
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>، عرّف <strong>MatA</strong> (بحجم 2×1) = [[1], [1]] واحسب <code>(MatA × Trn(MatA)) ÷ Det(Trn(MatA) × MatA)</code>."
          ],
          finalAnswer: `x̂ = 2، p = ${M([[2],[2]])}، e = ${M([[1],[-1]])}، ومصفوفة الإسقاط P = ${M([["0.5","0.5"],["0.5","0.5"]])}.`,
          mcqs: [
            {
              q: `أوجد متجه الإسقاط p للمتجه b = ${M([[4],[3]])} على الخط المار بالمتجه a = ${M([[1],[2]])}.`,
              opts: [`${M([[2],[4]])}`, `${M([[1],[2]])}`, `${M([[2],[1]])}`, `${M([[4],[2]])}`],
              ans: 0,
              fb: "في وضع المتجهات، x̂ = (VctA•VctB) ÷ (VctA•VctA) = 10 ÷ 5 = 2. ثم p = 2 × VctA = [2, 4]ᵀ."
            },
            {
              q: `أوجد مصفوفة الإسقاط P على الخط المار بالمتجه a = ${M([[1],[2],[2]])}.`,
              opts: [`1/9 ${M([[1,2,2],[2,4,4],[2,4,4]])}`, `1/3 ${M([[1,2,2],[2,4,4],[2,4,4]])}`, `1/9 ${M([[1,0,0],[0,4,0],[0,0,4]])}`, `1/5 ${M([[1,2,2],[2,4,4],[2,4,4]])}`],
              ans: 0,
              fb: "في وضع المصفوفات، المقام Det(Trn(MatA)×MatA) = 9، والبسط MatA×Trn(MatA) يعطي المصفوفة المقسومة على 9."
            }
          ]
        }
      },
      {
        id: "m4_proj_subspace",
        slideRef: "Slides 83–87",
        originalTopicEn: "Projection of the vector b onto a plane / subspace & Normal Equations",
        originalTopicAr: "إسقاط المتجه b على مستوى أو فضاء جزئي والمعادلات الطبيعية (Normal Equations)",
        subtitle: "Compute x̂ = (AᵀA)⁻¹Aᵀb, p = Ax̂, and P = A(AᵀA)⁻¹Aᵀ",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Solves the normal equations AᵀAx̂ = Aᵀb in Matrix Mode to project vector b onto Col(A), yielding x̂, projection p = Ax̂, and projection matrix P = A(AᵀA)⁻¹Aᵀ.",
          recognize: "Look for projecting b onto a plane or Col(A), Normal Equations AᵀAx̂ = Aᵀb, or finding x̂, p, and P for a matrix A.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> (Matrix).",
            "Store matrix <code>A</code> (e.g., 3 × 2) in <strong>MatA</strong> and vector <code>b</code> (e.g., 3 × 1) in <strong>MatB</strong>, then press <span class='btn-key'>AC</span>.",
            "<strong>Compute x̂ = (AᵀA)⁻¹Aᵀb:</strong><br>Press <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>x⁻¹</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>=</span>.",
            "<strong>Compute p = Ax̂:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> (MatAns) <span class='btn-key'>=</span>.",
            "<strong>Compute P = A(AᵀA)⁻¹Aᵀ:</strong><br>Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>x⁻¹</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "x̂ = [ 5 ; -3 ]  |  p = [ 5 ; 2 ; -1 ]",
          exampleQ: `Course Example (Slide 87): If A = ${M([[1,0],[1,1],[1,2]])} and b = ${M([[6],[0],[0]])}, find x̂, p, and P.`,
          exampleSteps: [
            "In <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>, define <strong>MatA</strong> (3×2) and <strong>MatB</strong> (3×1), then press <span class='btn-key'>AC</span>.",
            "Compute <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> → [5, -3]ᵀ.",
            "Compute <code>MatA × MatAns</code> → [5, 2, -1]ᵀ.",
            "Compute <code>MatA × (Trn(MatA)×MatA)⁻¹ × Trn(MatA)</code> → P."
          ],
          finalAnswer: `x̂ = ${M([[5],[-3]])}, p = ${M([[5],[2],[-1]])}, and P = 1/6 ${M([[5,2,-1],[2,2,2],[-1,2,5]])}.`,
          mcqs: [
            {
              q: `Project b = ${M([[1],[2],[2]])} onto Col(A) for A = ${M([[1,0],[1,1],[1,2]])}. What is x̂?`,
              opts: [`${M([["7/6"],["1/2"]])}`, `${M([["1/2"],["7/6"]])}`, `${M([["5"],["-3"]])}`, `${M([["1"],["2"]])}`],
              ans: 0,
              fb: "Compute (Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB in Matrix Mode to get [7/6, 1/2]ᵀ."
            },
            {
              q: `Using x̂ = ${M([["7/6"],["1/2"]])}, find the projection vector p = Ax̂ for A = ${M([[1,0],[1,1],[1,2]])}.`,
              opts: [`${M([["7/6"],["5/3"],["13/6"]])}`, `${M([["1"],["2"],["2"]])}`, `${M([["7/6"],["1/2"],["0"]])}`, `${M([["5"],["2"],["-1"]])}`],
              ans: 0,
              fb: "Multiply MatA × MatAns in Matrix Mode to get [7/6, 5/3, 13/6]ᵀ."
            }
          ]
        },
        ar: {
          explanation: "حل المعادلات الطبيعية AᵀAx̂ = Aᵀb في وضع المصفوفات لإسقاط المتجه b على فضاء الأعمدة Col(A)، وإيجاد x̂ ومتجه الإسقاط p = Ax̂ ومصفوفة الإسقاط P = A(AᵀA)⁻¹Aᵀ.",
          recognize: "تظهر في الاختبار بصيغة إسقاط المتجه b على مستوى أو فضاء جزئي Col(A) أو المعادلات الطبيعية AᵀAx̂ = Aᵀb أو إيجاد x̂ و p و P.",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "خزّن المصفوفة <code>A</code> (مثلاً 3 × 2) في <strong>MatA</strong> والمتجه <code>b</code> (مثلاً 3 × 1) في <strong>MatB</strong>، ثم اضغط <span class='btn-key'>AC</span>.",
            "<strong>حساب x̂ = (AᵀA)⁻¹Aᵀb:</strong><br>اكتب <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> ثم اضغط <span class='btn-key'>=</span>.",
            "<strong>حساب p = Ax̂:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> (MatAns) <span class='btn-key'>=</span>.",
            "<strong>حساب P = A(AᵀA)⁻¹Aᵀ:</strong><br>اكتب <code>MatA × (Trn(MatA)×MatA)⁻¹ × Trn(MatA)</code> ثم اضغط <span class='btn-key'>=</span>."
          ],
          screen: "x̂ = [ 5 ; -3 ]  |  p = [ 5 ; 2 ; -1 ]",
          exampleQ: `مثال المقرر (شريحة 87): إذا كانت A = ${M([[1,0],[1,1],[1,2]])} و b = ${M([[6],[0],[0]])}، أوجد x̂ و p ومصفوفة الإسقاط P.`,
          exampleSteps: [
            "في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>، عرّف <strong>MatA</strong> (بحجم 3×2) و <strong>MatB</strong> (بحجم 3×1)، ثم اضغط <span class='btn-key'>AC</span>.",
            "احسب <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> فتظهر النتيجة [5, -3]ᵀ.",
            "احسب <code>MatA × MatAns</code> فتظهر النتيجة [5, 2, -1]ᵀ.",
            "احسب <code>MatA × (Trn(MatA)×MatA)⁻¹ × Trn(MatA)</code> للحصول على P."
          ],
          finalAnswer: `x̂ = ${M([[5],[-3]])}، p = ${M([[5],[2],[-1]])}، ومصفوفة الإسقاط P = 1/6 ${M([[5,2,-1],[2,2,2],[-1,2,5]])}.`,
          mcqs: [
            {
              q: `أسقط المتجه b = ${M([[1],[2],[2]])} على Col(A) حيث A = ${M([[1,0],[1,1],[1,2]])}. ما قيمة x̂؟`,
              opts: [`${M([["7/6"],["1/2"]])}`, `${M([["1/2"],["7/6"]])}`, `${M([["5"],["-3"]])}`, `${M([["1"],["2"]])}`],
              ans: 0,
              fb: "احسب (Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB في وضع المصفوفات فتظهر النتيجة [7/6, 1/2]ᵀ."
            },
            {
              q: `باستخدام x̂ = ${M([["7/6"],["1/2"]])}, أوجد متجه الإسقاط p = Ax̂ للمصفوفة A = ${M([[1,0],[1,1],[1,2]])}.`,
              opts: [`${M([["7/6"],["5/3"],["13/6"]])}`, `${M([["1"],["2"],["2"]])}`, `${M([["7/6"],["1/2"],["0"]])}`, `${M([["5"],["2"],["-1"]])}`],
              ans: 0,
              fb: "اضرب MatA × MatAns في وضع المصفوفات فتظهر النتيجة [7/6, 5/3, 13/6]ᵀ."
            }
          ]
        }
      }
    ]
  },
  {
    id: 5,
    moduleLabel: "Module 5",
    originalTitle: "Least Squares & Polynomial Fit",
    slideRange: "Slides 95–106 (PDF pp. 67–80)",
    topics: [
      {
        id: "m5_linear_fit",
        slideRef: "Slides 97–103",
        originalTopicEn: "Worked example: a fitted line (ŷ = C + Dt)",
        originalTopicAr: "توفيق الخط المستقيم بالمربعات الصغرى (A Fitted Line ŷ = C + Dt)",
        subtitle: "Find intercept C and slope D for any number of data points in Statistics Mode",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Finds the least-squares best-fitting line ŷ = C + Dt for any number of data points (t, y), including multi-row datasets such as the Global Carbon Emissions table (Slide 99).",
          recognize: "Look for fitting a straight line ŷ = C + Dt to data points (t, y) or minimizing squared error for an overdetermined 2-parameter line.",
          mode: "MENU → 6 (Statistics) → 2 (y = a + bx)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>6</span> to enter Statistics Mode.",
            "Press <span class='btn-key'>2</span> to select linear regression <code>y = a + bx</code> (where <code>a = C</code> and <code>b = D</code>).",
            "Enter all <code>t</code> (or <code>x</code>) values in the <code>x</code> column, pressing <span class='btn-key'>=</span> after each.",
            "Use the right and up arrow keys to move to the top of the <code>y</code> column.",
            "Enter all corresponding <code>y</code> values, pressing <span class='btn-key'>=</span> after each.",
            "Press <span class='btn-key'>AC</span>, then press <span class='btn-key btn-key-optn'>OPTN</span> then <span class='btn-key'>3</span> (Regression Calc) to display <code>a</code> (C) and <code>b</code> (D)."
          ],
          screen: "a = 1.166666667 (7/6)  |  b = 0.5 (1/2)",
          exampleQ: `Course Example (Slide 97): Find the least-squares fitted line ŷ = C + Dt for the points (t, y) = (0, 1), (1, 2), (2, 2).`,
          exampleSteps: [
            "Press <span class='btn-key'>MENU</span> <span class='btn-key'>6</span> → <span class='btn-key'>2</span> (y = a + bx).",
            "In the x-column, enter <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "In the y-column, enter <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "Press <span class='btn-key'>AC</span>, then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>."
          ],
          finalAnswer: "C = a = 7/6 and D = b = 1/2, so ŷ = 7/6 + (1/2)t.",
          mcqs: [
            {
              q: `Find the fitted line ŷ = C + Dt for the data points (1, 2), (2, 3), (3, 5), (4, 6).`,
              opts: [`ŷ = 0.5 + 1.4t`, `ŷ = 1.4 + 0.5t`, `ŷ = 0.8 + 1.2t`, `ŷ = 1.0 + 1.5t`],
              ans: 0,
              fb: "In MENU 6 → 2, enter x = [1, 2, 3, 4] and y = [2, 3, 5, 6]. Press AC, OPTN 3 to obtain a = 0.5 and b = 1.4."
            },
            {
              q: `Course Data (Slide 99): Using (1950, 1.63), (1955, 2.04), (1960, 2.58), (1965, 3.14), what is the slope D?`,
              opts: [`0.1014`, `-196.15`, `0.5070`, `1.6300`],
              ans: 0,
              fb: "In MENU 6 → 2, enter x = [1950, 1955, 1960, 1965] and y = [1.63, 2.04, 2.58, 3.14]. OPTN 3 yields b = 0.1014."
            }
          ]
        },
        ar: {
          explanation: "إيجاد معادلة الخط المستقيم الأفضل توفيقاً بطريقة المربعات الصغرى ŷ = C + Dt لأي عدد من النقاط (t, y)، بما في ذلك الجداول الكبيرة مثل جدول انبعاثات الكربون العالمية (شريحة 99).",
          recognize: "تظهر في الاختبار بصيغة توفيق خط مستقيم ŷ = C + Dt لنقاط معطاة (t, y) أو تقليل مجموع مربعات الخطأ لنموذج خطي.",
          mode: "MENU → 6 (Statistics) → 2 (y = a + bx)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>6</span> للدخول إلى وضع الإحصاء.",
            "اضغط <span class='btn-key'>2</span> لاختيار الانحدار الخطي <code>y = a + bx</code> (حيث <code>a = C</code> و <code>b = D</code>).",
            "أدخل جميع قيم <code>t</code> (أو <code>x</code>) في عمود <code>x</code> مع الضغط على <span class='btn-key'>=</span> بعد كل قيمة.",
            "استخدم الأسهم للانتقال إلى أعلى عمود <code>y</code>.",
            "أدخل جميع قيم <code>y</code> المقابلة مع الضغط على <span class='btn-key'>=</span> بعد كل قيمة.",
            "اضغط <span class='btn-key'>AC</span>، ثم اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>3</span> (Regression Calc) لعرض <code>a</code> (C) و <code>b</code> (D)."
          ],
          screen: "a = 1.166666667 (7/6)  |  b = 0.5 (1/2)",
          exampleQ: `مثال المقرر (شريحة 97): أوجد معادلة الخط الأفضل توفيقاً ŷ = C + Dt للنقاط (t, y) = (0, 1) و (1, 2) و (2, 2).`,
          exampleSteps: [
            "اضغط <span class='btn-key'>MENU</span> <span class='btn-key'>6</span> ثم <span class='btn-key'>2</span> (y = a + bx).",
            "في عمود x، أدخل <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "في عمود y، أدخل <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span>.",
            "اضغط <span class='btn-key'>AC</span> ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>."
          ],
          finalAnswer: "C = a = 7/6 و D = b = 1/2، إذن المعادلة هي ŷ = 7/6 + (1/2)t.",
          mcqs: [
            {
              q: `أوجد الخط الأفضل توفيقاً ŷ = C + Dt للنقاط (1, 2) و (2, 3) و (3, 5) و (4, 6).`,
              opts: [`ŷ = 0.5 + 1.4t`, `ŷ = 1.4 + 0.5t`, `ŷ = 0.8 + 1.2t`, `ŷ = 1.0 + 1.5t`],
              ans: 0,
              fb: "في MENU 6 ← 2، أدخل x = [1, 2, 3, 4] و y = [2, 3, 5, 6]. اضغط AC ثم OPTN 3 فتظهر a = 0.5 و b = 1.4."
            },
            {
              q: `بيانات المقرر (شريحة 99): باستخدام النقاط (1950, 1.63) و (1955, 2.04) و (1960, 2.58) و (1965, 3.14)، ما قيمة الميل D؟`,
              opts: [`0.1014`, `-196.15`, `0.5070`, `1.6300`],
              ans: 0,
              fb: "في MENU 6 ← 2، أدخل x = [1950, 1955, 1960, 1965] و y = [1.63, 2.04, 2.58, 3.14]. اضغط OPTN 3 فتظهر b = 0.1014."
            }
          ]
        }
      },
      {
        id: "m5_quad_fit",
        slideRef: "Slides 104–105",
        originalTopicEn: "Quadratic Fit (y = C + Dt + Et²)",
        originalTopicAr: "التوفيق التربيعي (Quadratic Fit y = C + Dt + Et²)",
        subtitle: "Find quadratic least-squares coefficients C, D, and E in Statistics Mode",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Computes the quadratic least-squares polynomial y = C + Dt + Et² directly in Statistics Mode without manually constructing the Vandermonde matrix A = [1, t, t²].",
          recognize: "Look for Quadratic Fit, Degree 2 polynomial fit, or fitting y = C + Dt + Et² to data points.",
          mode: "MENU → 6 (Statistics) → 3 (y = a + bx + cx²)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>6</span> to enter Statistics Mode.",
            "Press <span class='btn-key'>3</span> to select quadratic regression <code>y = a + bx + cx²</code> (where <code>a = C</code>, <code>b = D</code>, and <code>c = E</code>).",
            "Enter all <code>t</code> (or <code>x</code>) values in the <code>x</code> column, pressing <span class='btn-key'>=</span> after each.",
            "Move to the <code>y</code> column and enter all corresponding <code>y</code> values, pressing <span class='btn-key'>=</span> after each.",
            "Press <span class='btn-key'>AC</span>, then press <span class='btn-key btn-key-optn'>OPTN</span> then <span class='btn-key'>3</span> (Regression Calc) to display <code>a</code> (C), <code>b</code> (D), and <code>c</code> (E)."
          ],
          screen: "a = 1.25  |  b = 0.35  |  c = 0.25",
          exampleQ: `Course Concept (Slide 104): Fit a quadratic polynomial y = C + Dt + Et² to the points (0, 1), (1, 3), (2, 2), (3, 5).`,
          exampleSteps: [
            "Press <span class='btn-key'>MENU</span> <span class='btn-key'>6</span> → <span class='btn-key'>3</span> (y = a + bx + cx²).",
            "In the x-column, enter <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "In the y-column, enter <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>5</span> <span class='btn-key'>=</span>.",
            "Press <span class='btn-key'>AC</span>, then <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>."
          ],
          finalAnswer: "C = 1.25, D = 0.35, and E = 0.25, so ŷ = 1.25 + 0.35t + 0.25t².",
          mcqs: [
            {
              q: `Fit a quadratic polynomial y = C + Dt + Et² to (0, 2), (1, 1), (2, 4), (3, 11).`,
              opts: [`ŷ = 2 − 3t + 2t²`, `ŷ = 2 + 3t − 2t²`, `ŷ = −3 + 2t + 2t²`, `ŷ = 1 − 2t + 3t²`],
              ans: 0,
              fb: "In MENU 6 → 3, enter x = [0, 1, 2, 3] and y = [2, 1, 4, 11]. OPTN 3 yields a = 2, b = -3, c = 2."
            },
            {
              q: `For points (-1, 4), (0, 1), (1, 2), (2, 7), find the coefficient E of t² in the quadratic fit.`,
              opts: [`2`, `1`, `-1`, `0.5`],
              ans: 0,
              fb: "Enter x = [-1, 0, 1, 2] and y = [4, 1, 2, 7] in MENU 6 → 3. OPTN 3 gives a = 1, b = -1, c = 2."
            }
          ]
        },
        ar: {
          explanation: "حساب معاملات كثيرة الحدود التربيعية y = C + Dt + Et² بطريقة المربعات الصغرى مباشرة في وضع الإحصاء دون الحاجة لبناء مصفوفة فانديرموند A = [1, t, t²] يدوياً.",
          recognize: "تظهر في الاختبار بصيغة التوفيق التربيعي (Quadratic Fit) أو كثيرة حدود من الدرجة الثانية y = C + Dt + Et².",
          mode: "MENU → 6 (Statistics) → 3 (y = a + bx + cx²)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>6</span> للدخول إلى وضع الإحصاء.",
            "اضغط <span class='btn-key'>3</span> لاختيار الانحدار التربيعي <code>y = a + bx + cx²</code> (حيث <code>a = C</code>، <code>b = D</code>، <code>c = E</code>).",
            "أدخل جميع قيم <code>t</code> (أو <code>x</code>) في عمود <code>x</code> مع الضغط على <span class='btn-key'>=</span> بعد كل قيمة.",
            "انتقل إلى عمود <code>y</code> وأدخل جميع قيم <code>y</code> المقابلة مع الضغط على <span class='btn-key'>=</span> بعد كل قيمة.",
            "اضغط <span class='btn-key'>AC</span>، ثم اضغط <span class='btn-key btn-key-optn'>OPTN</span> ثم <span class='btn-key'>3</span> (Regression Calc) لعرض <code>a</code> (C) و <code>b</code> (D) و <code>c</code> (E)."
          ],
          screen: "a = 1.25  |  b = 0.35  |  c = 0.25",
          exampleQ: `مفهوم المقرر (شريحة 104): أوجد المنحنى التربيعي الأفضل توفيقاً y = C + Dt + Et² للنقاط (0, 1) و (1, 3) و (2, 2) و (3, 5).`,
          exampleSteps: [
            "اضغط <span class='btn-key'>MENU</span> <span class='btn-key'>6</span> ثم <span class='btn-key'>3</span> (y = a + bx + cx²).",
            "في عمود x، أدخل <span class='btn-key'>0</span> <span class='btn-key'>=</span> <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span>.",
            "في عمود y، أدخل <span class='btn-key'>1</span> <span class='btn-key'>=</span> <span class='btn-key'>3</span> <span class='btn-key'>=</span> <span class='btn-key'>2</span> <span class='btn-key'>=</span> <span class='btn-key'>5</span> <span class='btn-key'>=</span>.",
            "اضغط <span class='btn-key'>AC</span> ثم <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span>."
          ],
          finalAnswer: "C = 1.25، D = 0.35، و E = 0.25، إذن المعادلة هي ŷ = 1.25 + 0.35t + 0.25t².",
          mcqs: [
            {
              q: `أوجد كثيرة الحدود التربيعية y = C + Dt + Et² للنقاط (0, 2) و (1, 1) و (2, 4) و (3, 11).`,
              opts: [`ŷ = 2 − 3t + 2t²`, `ŷ = 2 + 3t − 2t²`, `ŷ = −3 + 2t + 2t²`, `ŷ = 1 − 2t + 3t²`],
              ans: 0,
              fb: "في MENU 6 ← 3، أدخل x = [0, 1, 2, 3] و y = [2, 1, 4, 11]. اضغط OPTN 3 فتظهر a = 2 و b = -3 و c = 2."
            },
            {
              q: `للنقاط (-1, 4) و (0, 1) و (1, 2) و (2, 7)، أوجد معامل t² وهو E في التوفيق التربيعي.`,
              opts: [`2`, `1`, `-1`, `0.5`],
              ans: 0,
              fb: "أدخل x = [-1, 0, 1, 2] و y = [4, 1, 2, 7] في MENU 6 ← 3. اضغط OPTN 3 فتظهر a = 1 و b = -1 و c = 2."
            }
          ]
        }
      },
      {
        id: "m5_poly_error",
        slideRef: "Slides 95–96, 103, 106",
        originalTopicEn: "System with no solutions, Polynomial Fit & Squared Error ||e||²",
        originalTopicAr: "الأنظمة عديمة الحل وتوفيق كثيرات الحدود ومربع الخطأ (Least Squares & Squared Error ||e||²)",
        subtitle: "Solve x̂ = (AᵀA)⁻¹Aᵀb and compute minimum squared error ||e||² = ||b − Ax̂||²",
        solvability: "FULLY SOLVABLE",
        en: {
          explanation: "Solves general overdetermined least-squares systems Ax ≈ b (including cubic polynomial fits up to 4 parameters) and computes the minimum squared error ||e||² = ||b − Ax̂||² = eᵀe.",
          recognize: "Look for minimizing ||Ax − b||², Polynomial Fit y = θ₀ + θ₁x + … + θₚxᵖ, or computing the squared error ||e||² = e₁² + e₂² + … + eₙ².",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "Press <span class='btn-key'>MENU</span> then <span class='btn-key'>4</span> (Matrix).",
            "Enter design matrix <code>A</code> (up to 4 × 4) in <strong>MatA</strong> and target vector <code>b</code> (m × 1) in <strong>MatB</strong>, then press <span class='btn-key'>AC</span>.",
            "<strong>Compute x̂ = (AᵀA)⁻¹Aᵀb:</strong> Enter <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> and press <span class='btn-key'>=</span>.",
            "<strong>Compute error vector e = b − Ax̂:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> (MatAns) <span class='btn-key'>=</span>.",
            "<strong>Compute squared error ||e||² = eᵀe:</strong> Press <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant) <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> <span class='btn-key'>)</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "x̂ = [ 7/6 ; 1/2 ]  |  e = [ -1/6 ; 1/3 ; -1/6 ]  |  ||e||² = 1/6",
          exampleQ: `Course Example (Slides 97 & 103): Given A = ${M([[1,0],[1,1],[1,2]])} and b = ${M([[1],[2],[2]])}, find x̂ and the squared error ||e||².`,
          exampleSteps: [
            "Store A (3×2) in <strong>MatA</strong> and b (3×1) in <strong>MatB</strong> in <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>, then press <span class='btn-key'>AC</span>.",
            "Compute <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> → [7/6, 1/2]ᵀ.",
            "Compute <code>MatB − MatA × MatAns</code> → [-1/6, 1/3, -1/6]ᵀ.",
            "Compute <code>Det(Trn(MatAns) × MatAns)</code> → 1/6 (≈ 0.1667)."
          ],
          finalAnswer: `x̂ = ${M([["7/6"],["1/2"]])}, error vector e = ${M([["-1/6"],["1/3"],["-1/6"]])}, and minimum squared error ||e||² = 1/6.`,
          mcqs: [
            {
              q: `Find the least-squares solution x̂ to Ax ≈ b for A = ${M([[1,1],[1,-1],[1,0]])} and b = ${M([[3],[1],[5]])}.`,
              opts: [`${M([[3],[1]])}`, `${M([[1],[3]])}`, `${M([[2],[2]])}`, `${M([[4],[1]])}`],
              ans: 0,
              fb: "Enter MatA (3×2) and MatB (3×1). Computing (Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB gives [3, 1]ᵀ."
            },
            {
              q: `For A = ${M([[1,1],[1,-1],[1,0]])}, b = ${M([[3],[1],[5]])}, and x̂ = ${M([[3],[1]])}, what is the squared error ||e||² = ||b − Ax̂||²?`,
              opts: [`6`, `2`, `0`, `4`],
              ans: 0,
              fb: "e = MatB − MatA×MatAns = [-1, -1, 2]ᵀ. Then Det(Trn(MatAns)×MatAns) = (-1)² + (-1)² + 2² = 6."
            }
          ]
        },
        ar: {
          explanation: "حل أنظمة المربعات الصغرى العامة زائدة التحديد Ax ≈ b (بما في ذلك كثيرات الحدود حتى 4 معاملات) وحساب مجموع مربعات الخطأ الأدنى ||e||² = ||b − Ax̂||² = eᵀe.",
          recognize: "تظهر في الاختبار بصيغة تقليل ||Ax − b||² أو توفيق كثيرة حدود Polynomial Fit أو حساب مربع الخطأ ||e||² = e₁² + e₂² + … + eₙ².",
          mode: "MENU → 4 (Matrix)",
          steps: [
            "اضغط <span class='btn-key'>MENU</span> ثم <span class='btn-key'>4</span> للدخول إلى وضع المصفوفات.",
            "أدخل مصفوفة التصميم <code>A</code> (حتى حجم 4 × 4) في <strong>MatA</strong> ومتجه القيم <code>b</code> (بحجم m × 1) في <strong>MatB</strong>، ثم اضغط <span class='btn-key'>AC</span>.",
            "<strong>حساب x̂ = (AᵀA)⁻¹Aᵀb:</strong> اكتب <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> واضغط <span class='btn-key'>=</span>.",
            "<strong>حساب متجه الخطأ e = b − Ax̂:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>4</span> <span class='btn-key'>-</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>3</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> (MatAns) <span class='btn-key'>=</span>.",
            "<strong>حساب مربع الخطأ ||e||² = eᵀe:</strong> اضغط <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>2</span> (Determinant) <span class='btn-key'>(</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>3</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> <span class='btn-key'>)</span> <span class='btn-key'>×</span> <span class='btn-key btn-key-optn'>OPTN</span> <span class='btn-key'>▼</span> <span class='btn-key'>1</span> <span class='btn-key'>)</span> <span class='btn-key'>=</span>."
          ],
          screen: "x̂ = [ 7/6 ; 1/2 ]  |  e = [ -1/6 ; 1/3 ; -1/6 ]  |  ||e||² = 1/6",
          exampleQ: `مثال المقرر (شرائح 97 و 103): للمصفوفة A = ${M([[1,0],[1,1],[1,2]])} والمتجه b = ${M([[1],[2],[2]])}، أوجد x̂ ومربع الخطأ ||e||².`,
          exampleSteps: [
            "خزّن A (بحجم 3×2) في <strong>MatA</strong> و b (بحجم 3×1) في <strong>MatB</strong> في <span class='btn-key'>MENU</span> <span class='btn-key'>4</span>، ثم اضغط <span class='btn-key'>AC</span>.",
            "احسب <code>(Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB</code> فتظهر النتيجة [7/6, 1/2]ᵀ.",
            "احسب <code>MatB − MatA × MatAns</code> فتظهر النتيجة [-1/6, 1/3, -1/6]ᵀ.",
            "احسب <code>Det(Trn(MatAns) × MatAns)</code> فتظهر النتيجة 1/6 (≈ 0.1667)."
          ],
          finalAnswer: `x̂ = ${M([["7/6"],["1/2"]])}, متجه الخطأ e = ${M([["-1/6"],["1/3"],["-1/6"]])}, ومربع الخطأ الأدنى ||e||² = 1/6.`,
          mcqs: [
            {
              q: `أوجد حل المربعات الصغرى x̂ للنظام Ax ≈ b حيث A = ${M([[1,1],[1,-1],[1,0]])} و b = ${M([[3],[1],[5]])}.`,
              opts: [`${M([[3],[1]])}`, `${M([[1],[3]])}`, `${M([[2],[2]])}`, `${M([[4],[1]])}`],
              ans: 0,
              fb: "أدخل MatA (بحجم 3×2) و MatB (بحجم 3×1). حساب (Trn(MatA)×MatA)⁻¹ × Trn(MatA) × MatB يعطي [3, 1]ᵀ."
            },
            {
              q: `للمصفوفة A = ${M([[1,1],[1,-1],[1,0]])} والمتجه b = ${M([[3],[1],[5]])} والحل x̂ = ${M([[3],[1]])}، ما قيمة مربع الخطأ ||e||² = ||b − Ax̂||²؟`,
              opts: [`6`, `2`, `0`, `4`],
              ans: 0,
              fb: "متجه الخطأ e = MatB − MatA×MatAns = [-1, -1, 2]ᵀ، وحساب Det(Trn(MatAns)×MatAns) يعطي (-1)² + (-1)² + 2² = 6."
            }
          ]
        }
      }
    ]
  }
];

let completedState = JSON.parse(localStorage.getItem("la_fx991ex_progress_v2") || "{}");
let activeModuleId = null;

function updateProgressUI() {
  let total = 0;
  let done = 0;
  for (const mod of COURSE_MODULES) {
    for (const t of mod.topics) {
      total++;
      if (completedState[t.id]) done++;
    }
  }
  document.getElementById("progress-label").textContent = `${done} / ${total} Completed`;
  const pct = total > 0 ? Math.round((done / total) * 100) : 0;
  document.getElementById("progress-bar").style.width = `${pct}%`;
}

function renderHome() {
  const grid = document.getElementById("module-grid");
  grid.innerHTML = COURSE_MODULES.map(mod => {
    const doneCount = mod.topics.filter(t => completedState[t.id]).length;
    return `
      <div class="module-card" onclick="openModule(${mod.id})">
        <div>
          <div class="mod-label">${mod.moduleLabel}</div>
          <h2 class="mod-title">${mod.originalTitle}</h2>
          <div class="mod-slides">${mod.slideRange}</div>
        </div>
        <div class="mod-stats">
          <div>${mod.topics.length} Calculator Topics</div>
          <div>${doneCount} / ${mod.topics.length} Completed</div>
        </div>
      </div>
    `;
  }).join("");
}

function showHome() {
  activeModuleId = null;
  document.getElementById("home-view").style.display = "block";
  document.getElementById("module-view").classList.remove("active");
  renderHome();
}

function openModule(modId) {
  activeModuleId = modId;
  const mod = COURSE_MODULES.find(m => m.id === modId);
  document.getElementById("home-view").style.display = "none";
  const view = document.getElementById("module-view");
  view.classList.add("active");

  document.getElementById("module-banner").innerHTML = `
    <div class="mod-label">${mod.moduleLabel} • ${mod.slideRange}</div>
    <h2>${mod.originalTitle}</h2>
  `;

  const list = document.getElementById("topic-list");
  list.innerHTML = mod.topics.map((t, index) => {
    const isDone = !!completedState[t.id];

    const enStepsHtml = t.en.steps.map((s, i) => `
      <li><span class="step-num-en">Step ${i + 1}:</span> ${s}</li>
    `).join("");

    const enExStepsHtml = t.en.exampleSteps.map((s, i) => `
      <li><span class="step-num-en">Step ${i + 1}:</span> ${s}</li>
    `).join("");

    const enMcqsHtml = t.en.mcqs.map((q, qIdx) => {
      const letters = ["A", "B", "C", "D"];
      const opts = q.opts.map((o, oIdx) => `
        <button class="mcq-btn" id="en_opt_${t.id}_${qIdx}_${oIdx}" onclick="handleAnswer('en', '${t.id}', ${qIdx}, ${oIdx})">
          <strong>${letters[oIdx]}.</strong> ${o}
        </button>
      `).join("");
      return `
        <div class="mcq-card">
          <div class="mcq-question">Question ${qIdx + 1}: ${q.q}</div>
          <div class="mcq-opts">${opts}</div>
          <div class="mcq-fb" id="en_fb_${t.id}_${qIdx}"></div>
        </div>
      `;
    }).join("");

    const arStepsHtml = t.ar.steps.map((s, i) => `
      <li><span class="step-num-ar">الخطوة ${i + 1}:</span> ${s}</li>
    `).join("");

    const arExStepsHtml = t.ar.exampleSteps.map((s, i) => `
      <li><span class="step-num-ar">الخطوة ${i + 1}:</span> ${s}</li>
    `).join("");

    const arMcqsHtml = t.ar.mcqs.map((q, qIdx) => {
      const letters = ["A", "B", "C", "D"];
      const opts = q.opts.map((o, oIdx) => `
        <button class="mcq-btn" id="ar_opt_${t.id}_${qIdx}_${oIdx}" onclick="handleAnswer('ar', '${t.id}', ${qIdx}, ${oIdx})">
          <strong>${letters[oIdx]}.</strong> ${o}
        </button>
      `).join("");
      return `
        <div class="mcq-card">
          <div class="mcq-question">السؤال ${qIdx + 1}: ${q.q}</div>
          <div class="mcq-opts">${opts}</div>
          <div class="mcq-fb" id="ar_fb_${t.id}_${qIdx}"></div>
        </div>
      `;
    }).join("");

    return `
      <div class="topic-card">
        <div class="topic-header" onclick="toggleTopic('${t.id}')">
          <div class="topic-heading-group">
            <div class="topic-slide-ref">${t.slideRef}</div>
            <div class="topic-title-en">${index + 1}. ${t.originalTopicEn}</div>
            <div class="topic-subtitle">${t.subtitle}</div>
          </div>
          <div class="topic-controls">
            <span class="solvability-tag">${t.solvability}</span>
            <div class="check-circle ${isDone ? "done" : ""}" onclick="event.stopPropagation(); toggleComplete('${t.id}')" title="Mark completed">✓</div>
          </div>
        </div>

        <div class="topic-body" id="body_${t.id}">
          <!-- COMPLETE ENGLISH SECTION -->
          <div class="lang-section lang-en">
            <span class="lang-badge-en">ENGLISH SECTION</span>
            <h3 class="sec-topic-title-en">${t.originalTopicEn}</h3>

            <div class="sub-box sub-box-explain">
              <h4 class="sub-heading-en">1. Explanation & Exam Recognition</h4>
              <p style="margin:0 0 0.6rem 0;"><strong>What It Does:</strong> ${t.en.explanation}</p>
              <p style="margin:0;"><strong>How to Recognize in Exam:</strong> ${t.en.recognize}</p>
            </div>

            <div class="sub-box sub-box-calc">
              <h4 class="sub-heading-en">2. Casio fx-991EX Calculator Procedure</h4>
              <div class="mode-pill">Calculator Mode: ${t.en.mode}</div>
              <ul class="step-list">${enStepsHtml}</ul>
              <div class="calc-screen">Expected Output: ${t.en.screen}</div>
            </div>

            <div class="sub-box sub-box-example">
              <h4 class="sub-heading-en">3. Worked Example</h4>
              <p style="margin:0 0 0.75rem 0;"><strong>Problem:</strong> ${t.en.exampleQ}</p>
              <ul class="step-list">${enExStepsHtml}</ul>
              <p style="margin:0.75rem 0 0 0; font-weight:700; color:var(--en-accent);">Final Answer: ${t.en.finalAnswer}</p>
            </div>

            <div class="sub-box sub-box-practice">
              <h4 class="sub-heading-en">4. Multiple-Choice Practice</h4>
              ${enMcqsHtml}
            </div>
          </div>

          <!-- COMPLETE ARABIC SECTION -->
          <div class="lang-section lang-ar">
            <span class="lang-badge-ar">القسم العربي</span>
            <h3 class="sec-topic-title-ar">${t.originalTopicAr}</h3>

            <div class="sub-box sub-box-explain">
              <h4 class="sub-heading-ar">1. الشرح وكيفية التعرف على السؤال</h4>
              <p style="margin:0 0 0.6rem 0;"><strong>شرح الفكرة:</strong> ${t.ar.explanation}</p>
              <p style="margin:0;"><strong>كيفية التعرف على السؤال في الاختبار:</strong> ${t.ar.recognize}</p>
            </div>

            <div class="sub-box sub-box-calc">
              <h4 class="sub-heading-ar">2. طريقة الحل بالآلة الحاسبة Casio fx-991EX</h4>
              <div class="mode-pill">وضع الآلة: ${t.ar.mode}</div>
              <ul class="step-list">${arStepsHtml}</ul>
              <div class="calc-screen">الناتج المتوقع على الشاشة: ${t.ar.screen}</div>
            </div>

            <div class="sub-box sub-box-example">
              <h4 class="sub-heading-ar">3. مثال محلول</h4>
              <p style="margin:0 0 0.75rem 0;"><strong>السؤال:</strong> ${t.ar.exampleQ}</p>
              <ul class="step-list">${arExStepsHtml}</ul>
              <p style="margin:0.75rem 0 0 0; font-weight:700; color:var(--ar-accent);">الإجابة النهائية: ${t.ar.finalAnswer}</p>
            </div>

            <div class="sub-box sub-box-practice">
              <h4 class="sub-heading-ar">4. تدريب اختياري (اختيار من متعدد)</h4>
              ${arMcqsHtml}
            </div>
          </div>

          <button class="complete-topic-btn ${isDone ? "is-done" : ""}" onclick="toggleComplete('${t.id}')">
            ${isDone ? "✓ Completed / تم الإنجاز" : "Mark Topic as Completed / تحديد الموضوع كمكتمل"}
          </button>
        </div>
      </div>
    `;
  }).join("");
}

function toggleTopic(topicId) {
  const body = document.getElementById("body_" + topicId);
  body.classList.toggle("open");
}

function toggleComplete(topicId) {
  if (completedState[topicId]) {
    delete completedState[topicId];
  } else {
    completedState[topicId] = true;
  }
  localStorage.setItem("la_fx991ex_progress_v2", JSON.stringify(completedState));
  updateProgressUI();

  if (activeModuleId !== null) {
    const mod = COURSE_MODULES.find(m => m.id === activeModuleId);
    const currentlyOpen = mod.topics
      .filter(t => document.getElementById("body_" + t.id).classList.contains("open"))
      .map(t => t.id);
    openModule(activeModuleId);
    for (const id of currentlyOpen) {
      document.getElementById("body_" + id).classList.add("open");
    }
  } else {
    renderHome();
  }
}

function handleAnswer(lang, topicId, qIdx, chosenIdx) {
  let topic = null;
  for (const mod of COURSE_MODULES) {
    const found = mod.topics.find(t => t.id === topicId);
    if (found) {
      topic = found;
      break;
    }
  }
  const qObj = topic[lang].mcqs[qIdx];
  const isCorrect = chosenIdx === qObj.ans;

  for (let i = 0; i < qObj.opts.length; i++) {
    const btn = document.getElementById(`${lang}_opt_${topicId}_${qIdx}_${i}`);
    btn.classList.remove("is-correct", "is-wrong");
    if (i === qObj.ans) btn.classList.add("is-correct");
    else if (i === chosenIdx && !isCorrect) btn.classList.add("is-wrong");
  }

  const fbBox = document.getElementById(`${lang}_fb_${topicId}_${qIdx}`);
  fbBox.className = "mcq-fb visible " + (isCorrect ? "fb-ok" : "fb-err");
  if (lang === "en") {
    fbBox.innerHTML = `<strong>${isCorrect ? "Correct." : "Incorrect."}</strong> ${qObj.fb}`;
  } else {
    fbBox.innerHTML = `<strong>${isCorrect ? "إجابة صحيحة." : "إجابة غير صحيحة."}</strong> ${qObj.fb}`;
  }
}

function resetProgress() {
  if (confirm("Reset all completed topics?")) {
    completedState = {};
    localStorage.removeItem("la_fx991ex_progress_v2");
    updateProgressUI();
    if (activeModuleId !== null) openModule(activeModuleId);
    else renderHome();
  }
}

updateProgressUI();
renderHome();
</script>
</body>
</html>
