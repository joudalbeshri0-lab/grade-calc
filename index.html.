<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>حاسبة الدرجات والمعدل الجامعي (نظام 5.00)</title>  
  <style>  
    :root {  
      --bg: #f4f7fb;  
      --card: #ffffff;  
      --ink: #0f172a;  
      --muted: #64748b;  
      --line: #e2e8f0;  
      --primary: #1d4ed8;  
      --primary-soft: #eff6ff;  
      --ok: #15803d;  
      --ok-soft: #dcfce7;  
      --warn: #b45309;  
      --warn-soft: #fef3c7;  
      --bad: #b91c1c;  
      --bad-soft: #fee2e2;  
      --radius: 14px;  
    }  
    * { box-sizing: border-box; }  
    body {  
      margin: 0;  
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;  
      background: var(--bg);  
      color: var(--ink);  
      line-height: 1.6;  
    }  
    .wrap { max-width: 1140px; margin: 0 auto; padding: 20px 16px 48px; }  
    header {  
      display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center;  
      background: var(--card); border: 1px solid var(--line); border-radius: var(--radius);  
      padding: 16px 20px; margin-bottom: 16px;  
    }  
    header h1 { margin: 0; font-size: 1.25rem; }  
    header p { margin: 2px 0 0; color: var(--muted); font-size: 0.9rem; }  
    .tabs { display: flex; gap: 8px; flex-wrap: wrap; }  
    button, select, input {  
      font-family: inherit; font-size: 0.92rem; border-radius: 10px;  
      border: 1px solid var(--line); padding: 8px 12px; background: #fff; color: var(--ink);  
    }  
    button { cursor: pointer; font-weight: 600; transition: 0.15s; }  
    button.primary { background: var(--primary); color: #fff; border-color: var(--primary); }  
    button.active { background: var(--primary-soft); color: var(--primary); border-color: var(--primary); }  
    button.danger { color: var(--bad); border-color: #fecaca; background: #fff5f5; }  
    .grid { display: grid; gap: 14px; }  
    .kpis { grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); margin-bottom: 16px; }  
    .card {  
      background: var(--card); border: 1px solid var(--line); border-radius: var(--radius); padding: 16px;  
    }  
    .kpi-label { font-size: 0.82rem; color: var(--muted); }  
    .kpi-val { font-size: 1.5rem; font-weight: 800; margin-top: 2px; }  
    .badge {  
      display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 0.8rem; font-weight: 700;  
    }  
    .ok { background: var(--ok-soft); color: var(--ok); }  
    .warn { background: var(--warn-soft); color: var(--warn); }  
    .bad { background: var(--bad-soft); color: var(--bad); }  
    .course-bar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-bottom: 14px; }  
    table { width: 100%; border-collapse: collapse; margin-top: 8px; }  
    th, td { border-bottom: 1px solid var(--line); padding: 8px 6px; text-align: right; font-size: 0.9rem; }  
    th { color: var(--muted); font-weight: 700; background: #f8fafc; }  
    tr.disabled-row { opacity: 0.55; background: #f8fafc; }  
    .row-actions { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }  
    .muted { color: var(--muted); font-size: 0.85rem; }  
    .hidden { display: none; }  
    @media print {  
      header .tabs, .no-print { display: none !important; }  
      body { background: #fff; }  
    }  
  </style>  
</head>  
<body>  
  <div class="wrap">  
    <header>  
      <div>  
        <h1>حاسبة الدرجات والمعدل الجامعي</h1>  
        <p>نظام 5.00 • حد النجاح الصارم: 60 (59 فأقل راسب) • حفظ تلقائي</p>  
      </div>  
      <div class="tabs">  
        <button id="tabCourses" class="active" onclick="switchTab('courses')">المواد والدرجات</button>  
        <button id="tabGpa" onclick="switchTab('gpa')">المعدل الفصلي والتراكمي</button>  
        <button class="no-print" onclick="window.print()">طباعة</button>  
      </div>  
    </header>  
  
    <section id="viewCourses">  
      <div class="card course-bar no-print">  
        <div id="courseTabs" class="row-actions"></div>  
        <button class="primary" onclick="addCourse()">+ مادة جديدة</button>  
        <button class="danger" onclick="deleteCourse()">حذف المادة</button>  
      </div>  
  
      <div class="card" style="margin-bottom:14px;">  
        <div class="row-actions" style="margin-bottom:10px;">  
          <label>اسم المادة: <input id="courseName" type="text" oninput="updateCourseMeta()" /></label>  
          <label>الساعات: <input id="courseHours" type="number" min="1" max="12" style="width:76px" oninput="updateCourseMeta()" /></label>  
          <label>حد النجاح: <input id="passMark" type="number" min="1" max="100" style="width:76px" oninput="updateCourseMeta()" /></label>  
          <span class="muted">قوالب سريعة:</span>  
          <button class="no-print" onclick="applyTemplate('std')">20 تكاليف + 30 نصفي + 50 نهائي</button>  
          <button class="no-print" onclick="applyTemplate('twoMid')">10 تكاليف + 40 نصفيان + 50 نهائي</button>  
        </div>  
  
        <div class="grid kpis" id="courseKpis"></div>  
        <div id="statusAlert" style="margin-top:8px;"></div>  
      </div>  
  
      <div class="card">  
        <div class="row-actions" style="justify-content:space-between; margin-bottom:8px;">  
          <strong>تقسيمة المادة والدرجات</strong>  
          <div class="row-actions no-print">  
            <button onclick="addItem('تكليف', 10, true)">+ تكليف</button>  
            <button onclick="addItem('اختبار نصفي 1', 20, true)">+ نصفي</button>  
            <button onclick="ensureOptionalMid2()">+ نصفي 2 (اختياري)</button>  
            <button onclick="addItem('اختبار نهائي', 50, true)">+ نهائي</button>  
            <button onclick="addItem('مشاركة / عملي', 10, true)">+ قسم إضافي</button>  
            <button onclick="normalizeWeights()">ضبط المفعّل إلى 100%</button>  
          </div>  
        </div>  
        <div style="overflow-x:auto;">  
          <table>  
            <thead>  
              <tr>  
                <th>موجود؟ (نعم/لا)</th>  
                <th>البند</th>  
                <th>الوزن (من 100)</th>  
                <th>درجتك (من وزن البند)</th>  
                <th>نسبة البند</th>  
                <th class="no-print">حذف</th>  
              </tr>  
            </thead>  
            <tbody id="itemsBody"></tbody>  
          </table>  
        </div>  
        <p class="muted" id="weightNote" style="margin-top:10px;"></p>  
      </div>  
    </section>  
  
    <section id="viewGpa" class="hidden">  
      <div class="grid kpis" id="gpaKpis"></div>  
      <div class="card" style="margin-bottom:14px;">  
        <strong>بيانات المعدل السابق (نظام 5.00)</strong>  
        <div class="row-actions" style="margin-top:10px;">  
          <label>الساعات السابقة: <input id="prevHours" type="number" min="0" step="0.5" oninput="saveAndRender()" /></label>  
          <label>المعدل التراكمي السابق: <input id="prevGpa" type="number" min="0" max="5" step="0.01" oninput="saveAndRender()" /></label>  
        </div>  
      </div>  
      <div class="card">  
        <strong>مواد الفصل الحالي</strong>  
        <div style="overflow-x:auto;">  
          <table>  
            <thead>  
              <tr>  
                <th>المادة</th>  
                <th>الساعات</th>  
                <th>الدرجة المتوقعة</th>  
                <th>الحالة</th>  
                <th>التقدير</th>  
                <th>النقاط (5.00)</th>  
              </tr>  
            </thead>  
            <tbody id="gpaBody"></tbody>  
          </table>  
        </div>  
      </div>  
    </section>  
  </div>  
  
  <script>  
    const KEY = 'uni_grade_calc_5_v3';  
    const SCALE_5 = [  
      { min: 95, letter: 'A+', pts: 5.0 },  
      { min: 90, letter: 'A',  pts: 4.75 },  
      { min: 85, letter: 'B+', pts: 4.5 },  
      { min: 80, letter: 'B',  pts: 4.0 },  
      { min: 75, letter: 'C+', pts: 3.5 },  
      { min: 70, letter: 'C',  pts: 3.0 },  
      { min: 65, letter: 'D+', pts: 2.5 },  
      { min: 60, letter: 'D',  pts: 2.0 },  
      { min: 0,  letter: 'F',  pts: 1.0 }  
    ];  
  
    function defaultCourse(name = 'مادة 1') {  
      return {  
        id: crypto.randomUUID ? crypto.randomUUID() : String(Date.now() + Math.random()),  
        name,  
        hours: 3,  
        passMark: 60,  
        items: [  
          { name: 'تكليف 1', weight: 10, score: '', enabled: true },  
          { name: 'تكليف 2 (اختياري)', weight: 10, score: '', enabled: true },  
          { name: 'اختبار نصفي 1', weight: 30, score: '', enabled: true },  
          { name: 'اختبار نصفي 2 (اختياري)', weight: 0, score: '', enabled: false },  
          { name: 'اختبار نهائي', weight: 50, score: '', enabled: true }  
        ]  
      };  
    }  
  
    let state = {  
      activeId: null,  
      prevHours: 0,  
      prevGpa: 0,  
      courses: [defaultCourse('مادة 1')]  
    };  
  
    function load() {  
      try {  
        const raw = localStorage.getItem(KEY);  
        if (raw) state = { ...state, ...JSON.parse(raw) };  
      } catch (_) {}  
      if (!state.courses || !state.courses.length) state.courses = [defaultCourse('مادة 1')];  
      state.courses.forEach(c => {  
        c.items = (c.items || []).map(it => ({ enabled: true, ...it }));  
      });  
      if (!state.activeId || !state.courses.some(c => c.id === state.activeId)) {  
        state.activeId = state.courses[0].id;  
      }  
    }  
  
    function save() {  
      localStorage.setItem(KEY, JSON.stringify(state));  
    }  
  
    function currentCourse() {  
      return state.courses.find(c => c.id === state.activeId) || state.courses[0];  
    }  
  
    function calcCourse(c) {  
      let totalWeight = 0, earned = 0, gradedWeight = 0, remainingWeight = 0;  
      for (const it of c.items) {  
        if (it.enabled === false) continue;  
        const w = Number(it.weight) || 0;  
        totalWeight += w;  
        if (it.score !== '' && it.score !== null && !Number.isNaN(Number(it.score))) {  
          earned += Number(it.score);  
          gradedWeight += w;  
        } else {  
          remainingWeight += w;  
        }  
      }  
      const neededToPass = Math.max(0, c.passMark - earned);  
      const neededForAPlus = Math.max(0, 95 - earned);  
      return { totalWeight, earned, gradedWeight, remainingWeight, neededToPass, neededForAPlus };  
    }  
  
    function gradeFromScore(score, passMark) {  
      if (score < passMark) return { letter: 'F', pts: 1.0, passed: false };  
      for (const g of SCALE_5) {  
        if (score >= g.min) return { ...g, passed: true };  
      }  
      return { letter: 'F', pts: 1.0, passed: false };  
    }  
  
    function switchTab(tab) {  
      document.getElementById('viewCourses').classList.toggle('hidden', tab !== 'courses');  
      document.getElementById('viewGpa').classList.toggle('hidden', tab !== 'gpa');  
      document.getElementById('tabCourses').classList.toggle('active', tab === 'courses');  
      document.getElementById('tabGpa').classList.toggle('active', tab === 'gpa');  
      render();  
    }  
  
    function addCourse() {  
      const c = defaultCourse(`مادة ${state.courses.length + 1}`);  
      state.courses.push(c);  
      state.activeId = c.id;  
      saveAndRender();  
    }  
  
    function deleteCourse() {  
      if (state.courses.length <= 1) return alert('لازم يبقى مادة واحدة على الأقل.');  
      state.courses = state.courses.filter(c => c.id !== state.activeId);  
      state.activeId = state.courses[0].id;  
      saveAndRender();  
    }  
  
    function updateCourseMeta() {  
      const c = currentCourse();  
      c.name = document.getElementById('courseName').value || 'بدون اسم';  
      c.hours = Math.max(1, Number(document.getElementById('courseHours').value) || 1);  
      c.passMark = Math.max(1, Math.min(100, Number(document.getElementById('passMark').value) || 60));  
      saveAndRender();  
    }  
  
    function applyTemplate(type) {  
      const c = currentCourse();  
      if (type === 'std') {  
        c.items = [  
          { name: 'تكاليف', weight: 20, score: '', enabled: true },  
          { name: 'اختبار نصفي', weight: 30, score: '', enabled: true },  
          { name: 'اختبار نصفي 2 (اختياري)', weight: 0, score: '', enabled: false },  
          { name: 'اختبار نهائي', weight: 50, score: '', enabled: true }  
        ];  
      } else {  
        c.items = [  
          { name: 'تكاليف', weight: 10, score: '', enabled: true },  
          { name: 'اختبار نصفي 1', weight: 20, score: '', enabled: true },  
          { name: 'اختبار نصفي 2', weight: 20, score: '', enabled: true },  
          { name: 'اختبار نهائي', weight: 50, score: '', enabled: true }  
        ];  
      }  
      saveAndRender();  
    }  
  
    function addItem(name, weight = 10, enabled = true) {  
      currentCourse().items.push({ name, weight, score: '', enabled });  
      saveAndRender();  
    }  
  
    function ensureOptionalMid2() {  
      const c = currentCourse();  
      const existing = c.items.find(it => it.name.includes('نصفي 2'));  
      if (existing) {  
        existing.enabled = true;  
        if (!existing.weight) existing.weight = 15;  
      } else {  
        c.items.push({ name: 'اختبار نصفي 2 (اختياري)', weight: 15, score: '', enabled: true });  
      }  
      saveAndRender();  
    }  
  
    function toggleItem(idx, enabled) {  
      currentCourse().items[idx].enabled = enabled;  
      saveAndRender();  
    }  
  
    function removeItem(i) {  
      currentCourse().items.splice(i, 1);  
      saveAndRender();  
    }  
  
    function normalizeWeights() {  
      const c = currentCourse();  
      const enabledItems = c.items.filter(it => it.enabled !== false);  
      const sum = enabledItems.reduce((a, b) => a + (Number(b.weight) || 0), 0);  
      if (!sum) return;  
      let acc = 0;  
      enabledItems.forEach((it, idx) => {  
        if (idx === enabledItems.length - 1) it.weight = Math.max(0, +(100 - acc).toFixed(1));  
        else {  
          it.weight = +(((Number(it.weight) || 0) / sum) * 100).toFixed(1);  
          acc += it.weight;  
        }  
      });  
      saveAndRender();  
    }  
  
    function saveAndRender() {  
      state.prevHours = Math.max(0, Number(document.getElementById('prevHours')?.value ?? state.prevHours) || 0);  
      state.prevGpa = Math.max(0, Math.min(5, Number(document.getElementById('prevGpa')?.value ?? state.prevGpa) || 0));  
      save();  
      render();  
    }  
  
    function render() {  
      const c = currentCourse();  
      const stats = calcCourse(c);  
  
      document.getElementById('courseTabs').innerHTML = state.courses.map(x =>  
        `<button class="${x.id === c.id ? 'active' : ''}" onclick="state.activeId='${x.id}';saveAndRender();">${x.name}</button>`  
      ).join('');  
  
      document.getElementById('courseName').value = c.name;  
      document.getElementById('courseHours').value = c.hours;  
      document.getElementById('passMark').value = c.passMark;  
  
      const passPossible = stats.earned + stats.remainingWeight >= c.passMark;  
      const canPassNow = stats.earned >= c.passMark;  
      let alertHtml = '';  
      if (stats.remainingWeight === 0) {  
        alertHtml = canPassNow  
          ? `<span class="badge ok">ناجح وتجاوزت المادة (≥ ${c.passMark})</span>`  
          : `<span class="badge bad">راسب / حمل المادة (≤ ${c.passMark - 1})</span>`;  
      } else if (!passPossible) {  
        alertHtml = `<span class="badge bad">تنبيه: حتى لو جبت الدرجة الكاملة في الباقي لن تصل لحد النجاح (${c.passMark})</span>`;  
      } else if (stats.earned + stats.remainingWeight < c.passMark + 5) {  
        alertHtml = `<span class="badge warn">منطقة خطر: راقب المتبقي بدقة للوصول إلى ${c.passMark}</span>`;  
      } else {  
        alertHtml = `<span class="badge ok">الوضع مطمئن • تحتاج ${stats.neededToPass.toFixed(1)} من ${stats.remainingWeight.toFixed(1)} للنجاح</span>`;  
      }  
      document.getElementById('statusAlert').innerHTML = alertHtml;  
  
      document.getElementById('courseKpis').innerHTML = `  
        <div class="card"><div class="kpi-label">المجموع المحقق حتى الآن</div><div class="kpi-val">${stats.earned.toFixed(1)}</div></div>  
        <div class="card"><div class="kpi-label">الدرجات المتبقية</div><div class="kpi-val">${stats.remainingWeight.toFixed(1)}</div></div>  
        <div class="card"><div class="kpi-label">الباقي للنجاح (${c.passMark})</div><div class="kpi-val">${stats.neededToPass.toFixed(1)}</div></div>  
        <div class="card"><div class="kpi-label">الباقي لـ A+ (95)</div><div class="kpi-val">${stats.neededForAPlus.toFixed(1)}</div></div>  
      `;  
  
      document.getElementById('itemsBody').innerHTML = c.items.map((it, idx) => {  
        const enabled = it.enabled !== false;  
        const w = Number(it.weight) || 0;  
        const pct = (enabled && it.score !== '' && w > 0) ? ((Number(it.score) / w) * 100).toFixed(0) + '%' : '—';  
        return `  
          <tr class="${enabled ? '' : 'disabled-row'}">  
            <td>  
              <select onchange="toggleItem(${idx}, this.value === 'true')">  
                <option value="true" ${enabled ? 'selected' : ''}>نعم</option>  
                <option value="false" ${!enabled ? 'selected' : ''}>لا</option>  
              </select>  
            </td>  
            <td><input type="text" value="${it.name}" onchange="currentCourse().items[${idx}].name=this.value;saveAndRender();" /></td>  
            <td><input type="number" min="0" max="100" step="0.5" style="width:84px" ${enabled ? '' : 'disabled'} value="${it.weight}" onchange="currentCourse().items[${idx}].weight=Number(this.value)||0;saveAndRender();" /></td>  
            <td><input type="number" min="0" max="${w}" step="0.5" style="width:94px" ${enabled ? '' : 'disabled'} placeholder="—" value="${it.score}" onchange="currentCourse().items[${idx}].score=this.value===''?'':Number(this.value);saveAndRender();" /></td>  
            <td>${pct}</td>  
            <td class="no-print"><button class="danger" onclick="removeItem(${idx})">حذف</button></td>  
          </tr>  
        `;  
      }).join('');  
  
      const wDiff = +(stats.totalWeight - 100).toFixed(1);  
      document.getElementById('weightNote').innerHTML =  
        `مجموع أوزان البنود المفعّلة: <strong>${stats.totalWeight}</strong> ` +  
        (wDiff === 0 ? '<span class="badge ok">مضبوط 100%</span>' : `<span class="badge warn">الفرق عن 100: ${wDiff > 0 ? '+' + wDiff : wDiff}</span>`);  
  
      document.getElementById('prevHours').value = state.prevHours;  
      document.getElementById('prevGpa').value = state.prevGpa;  
  
      let semHours = 0, semPts = 0;  
      document.getElementById('gpaBody').innerHTML = state.courses.map(x => {  
        const st = calcCourse(x);  
        const finalScore = st.earned + st.remainingWeight * 0.5;  
        const g = gradeFromScore(st.remainingWeight === 0 ? st.earned : finalScore, x.passMark);  
        const h = Number(x.hours) || 0;  
        semHours += h;  
        semPts += h * g.pts;  
        return `  
          <tr>  
            <td>${x.name}</td>  
            <td>${h}</td>  
            <td>${st.earned.toFixed(1)} <span class="muted">(مع 50% للباقي: ${finalScore.toFixed(1)})</span></td>  
            <td><span class="badge ${g.passed ? 'ok' : 'bad'}">${g.passed ? 'ناجح' : 'راسب'}</span></td>  
            <td>${g.letter}</td>  
            <td>${g.pts.toFixed(2)}</td>  
          </tr>  
        `;  
      }).join('');  
  
      const semGpa = semHours > 0 ? semPts / semHours : 0;  
      const totalHours = state.prevHours + semHours;  
      const cumGpa = totalHours > 0 ? ((state.prevHours * state.prevGpa) + semPts) / totalHours : 0;  
  
      document.getElementById('gpaKpis').innerHTML = `  
        <div class="card"><div class="kpi-label">المعدل الفصلي (5.00)</div><div class="kpi-val">${semGpa.toFixed(2)}</div></div>  
        <div class="card"><div class="kpi-label">المعدل التراكمي (5.00)</div><div class="kpi-val">${cumGpa.toFixed(2)}</div></div>  
        <div class="card"><div class="kpi-label">ساعات الفصل</div><div class="kpi-val">${semHours}</div></div>  
        <div class="card"><div class="kpi-label">إجمالي الساعات</div><div class="kpi-val">${totalHours}</div></div>  
      `;  
    }  
  
    load();  
    render();  
  </script>  
</body>  
</html>  
