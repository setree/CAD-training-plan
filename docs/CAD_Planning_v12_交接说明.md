# CAD Planning v12 交接说明

> 基线：`cad_planning (11).html`（387,920 B / 2026-12-03 21:20）
> 输出：`cad_planning (12).html`（新文件，原文件不要动）
> 依据：v11 审阅与 Debug 报告（`CAD_Planning_v11_审阅与Debug报告.md`）+ 三项目拆解（Apex / Domestique / intervals-icu-planner）
> 说明：本文只列**还没做完**和**没做好**的项；v11 已实现且验证通过的（M1–M5、M8、M9、审计 12 项、执行分、Pmax 封顶）不要重写。

---

## 0. 给执行者（Gemini）的总指令

```
你在维护一个单文件骑行训练排课系统（纯前端 HTML，无后端、无 npm 依赖）。
基线 cad_planning (11).html，输出 cad_planning (12).html。

硬约束：
1. 不引入外部依赖、不建后端、不改数据源（仍用 Intervals.icu）。
2. 不删除/不重命名现有函数；只在函数内部改或新增函数。
3. 每完成一个批次：控制台跑 runSelfTest()，必须 pass:true；再跑第 8 节的验收用例并汇报。
4. 不改 WORKOUT_CATALOG 的课程内容；不改现有 12 项审计的 id。
5. 新增 UI 文案用中文，风格与现有页面一致。
```

执行顺序：**批次 0（修 v11 残留）→ 1（负荷目标）→ 2（日历契约）→ 3（选课质量）→ 4（解释与补给）**。批次 0 必须最先做，它是 v11 的回归修复。

---

## 1. 基线核对：v11 已经有什么（避免重复实现）

先读一遍，别把已存在的功能再写一遍：

| 已有 | 位置（v11） | 状态 |
|---|---|---|
| 中位数/SD 准备度（含 steps、基线分离、弃权） | `computeProductiveState` ~1120–1200 | ✅ |
| G1–G4 护栏（单调性 / 48h Z5+ / 极化 / ACWR） | 同上 ~1160–1195 | ✅ G4 只有展示 + W1 联动 |
| Pmax 短冲刺封顶 | `applyPmaxCapacityCap` 921，接在 `getEffectiveSegments` | ✅ |
| 0–100 执行分 | `computeExecutionScore` ~2672 | ✅（bandMap 已补） |
| 12 项独立审计 | `auditPlanInvariants` 2787 | ✅ |
| 非静默提案（缺课/降载/CTL 漂移） | `buildPlanProposals` 2912 | ✅（createdAt 已过滤） |
| 能力底线 Cfloor（90d PDC） | `computeCapacityFloorFtp` ~2960 | ✅ |
| **ramp 反解 + ctl_floor** | `buildWeekPlan` 1556–1624 | ⚠️ 已实现但**未达标**，见批次 1 |

`buildWeekPlan` 里已有的反解：

```js
const CTL_INV_K = 1 / (1 - Math.exp(-7 / 42));      // ≈ 6.52
const invWkTss = Math.round(7 * (refCtl + CTL_INV_K * rampGoal * (0.75 + blockPos * 0.25)));
const ctlFloorTss = Math.round(refCtl * 7 * 1.04);  // maintain 档
```

**实测（v11，真实 fixture，12 周 / 5 练）**：

| 档位 | 周均 TSS | 12 周净 CTL |
|---|---|---|
| maintain | 372 | **−1.8** |
| build | 394 | **+1.3** |
| breakthrough | 407 | **+2.8** |

三档已经分开了（+22 / +13 TSS），但都低于目标（maintain 应 ≥0、build +3~+5、breakthrough +6~+8）。**根因不是公式，是选课容量与上限**：`capMax`/`wkTssMax` 把目标压住，且 `wkScale` 只作用 W1。所以批次 1 做“校准 + 补量”，不是重写公式。

---

## 2. 改动总表

| 批次 | 编号 | 改什么 | 来源 | 工作量 |
|---|---|---|---|---|
| 0 | 0-1 | 离线 Chart 守卫 + 本地兜底 | v11 P1-4 | 0.3 天 |
| 0 | 0-2 | G4 作用 W1–W2 | v11 P2-6 | 0.1 天 |
| 0 | 0-3 | 周中生成从今天起 | v11 P3-4 | 0.3 天 |
| 0 | 0-4 | Treff PI 公式 | v11 P3-5 | 0.1 天 |
| 0 | 0-5 | hard_share 0.65→0.60 | v11 P2 | 0.1 天 |
| 1 | 1-1 | 三档净 CTL 校准（补量策略） | Domestique/ICU | 1 天 |
| 1 | 1-2 | ctl_floor 生效校验 + 展示 | ICU-Planner | 0.3 天 |
| 2 | 2-1 | 只填空白天 / 已完成 / HOLIDAY | ICU-Planner | 0.5 天 |
| 2 | 2-2 | 部分周与假期占位 | ICU-Planner | 0.3 天 |
| 3 | 3-1 | role → 允许内容（禁止轻松槽塞硬课） | ICU-Planner | 0.5 天 |
| 3 | 3-2 | 优先级阶梯（漏练/短周砍课顺序） | ICU-Planner | 0.5 天 |
| 4 | 4-1 | 证据卡 8 条（无 LLM） | Apex | 0.5 天 |
| 4 | 4-2 | 补给 note（按当天课算 g/h） | ICU-Planner | 0.3 天 |

---

## 批次 0：v11 残留修复

### 0-1 离线 Chart 守卫 + 本地兜底（P1）

**现状**：Chart.js 只有一条 CDN 引用；断网时 `switchTab('analytics')` 抛 `Chart is not defined`，点复盘记录抛 `Chart is not a constructor`。

**改法 1（引用）**：在 `<head>` 里把 script 改成"本地优先 + CDN 兜底"：

```html
<script src="chart.umd.min.js"
        onerror="this.onerror=null;this.src='https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js'"></script>
```

（把 `chart.umd.min.js` 放在 HTML 同目录；没有该文件时自动回退 CDN。若要单文件自包含，可把这 200KB 内联，但会明显增大体积。）

**改法 2（守卫）**：新增 helper，并在 4 处 `new Chart` 前判断：

```js
function chartReady(canvasId, msg = '图表库未加载（离线），以下数据仍可用') {
  if (typeof Chart !== 'undefined') return true;
  const c = document.getElementById(canvasId);
  if (c && c.parentElement) c.parentElement.innerHTML = `<div class="text-xs text-amber-300 p-3">${msg}</div>`;
  return false;
}
```

替换点（v11 行号）：

- `renderAnalyticsTab`（3132）内：`chartPmc`(3207)、`chartPdc`(3229)；
- `renderHistoryDetail`（3067）内：`chartRevP`(3094)、`chartRevM`(3572)。

写法：

```js
if (chartReady('chart-pmc')) chartPmc = new Chart(...);
```

**验收**：控制台 `window.Chart = undefined; switchTab('analytics')` 不抛错、出现降级提示；`renderHistoryDetail(act)` 同样不抛错；恢复 Chart 后图表正常。

---

### 0-2 G4 只作用 W1 → 改到 W1–W2（P2）

**现状**：`applyLiveState` 默认 `wNum === 1`（1519 行），`g4Active` 依赖它，所以 W2 不受 G4 影响（实测 elevated 时 W1 260、W2 仍 396）。

**改法**：

```js
const applyLiveState = (contextOpts.applyLiveState !== undefined)
  ? contextOpts.applyLiveState
  : (wNum <= 2);          // 原为 wNum === 1
```

**验收**：构造 ACWR 1.6，生成 12 周，W1 与 W2 都出现 `hiPref−1`、目标 ×0.85；W3 起恢复正常。注意 W1/W2 的 `wkScale` 也会连续生效，W1→W2 不应再出现 >8% 的跳变。

---

### 0-3 周中生成不排"过去的课"（P3）

**现状**：`defaultState()` 把 `startDate` 固定为本周一（761–764 行），`buildWeekPlan` 用 `cfg.startDate + (wNum-1)*7` 排周（1672 行）；周三生成时 11-30、12-01 仍是计划内的课。

**先说清楚约束**：整套周骨架假设 **dayIdx 0 = 周一**、每周 7 天。**不要**简单把 `startDate` 改成"今天"，否则周三会变成"周一"，角色分配、长骑日、HI 间隔全部错位。正确做法是**保留周一锚点，把已过去的天标记掉并折算目标**。

**改法**：在 `generateFullPlan` 生成完 `weeks` 之后（`STATE.plan = {...}` 之前）：

```js
const todayStr = localDateStr(new Date());
const w1 = weeks[0];
if (w1 && w1.startDate < todayStr) {
  let remain = 0;
  for (const d of w1.days) {
    if (d.date < todayStr) { d.skipped = true; d.past = true; }
    else remain++;
  }
  w1.partial = true;
  w1.targetWkTss = Math.max(60, Math.round(w1.targetWkTss * remain / 7));
}
```

渲染（`renderWorkoutsTab`）：`d.past` 的卡片显示灰色"已过去"，不计入"本周总 TSS / 达成率"；审计的 `rest_days_respected` / `under_delivery` 跳过 `d.past`。

**验收**：周三生成 → 周一/周二显示"已过去"、不计入周 TSS；W1 目标按 5/7 折算；审计仍 12/12；M8 不产生"过去缺课"提案（已有 createdAt 过滤，双保险）。

---

### 0-4 Treff PI 公式（P3）

**位置**：`computeProductiveState` 1189 行。

```js
// 现在
const treffPi = ... Math.log10((t1 / t2) * t3 * 100);
// 改成（Treff 2019：(Z1+Z2)/Z3 × Z5+/Z3）
const treffPi = ... Math.log10((t1 / t2) * (t3 / t2) * 100);
```

**验收**：56/32/12 时显示 1.33（不是 0.85）；G3 的触发条件保持不变（按偏差，不按 PI）。

---

### 0-5 hard_share 阈值对齐（P2）

`auditPlanInvariants` 2831 行：`(hardTss / wkTss) > 0.65` → **0.60**，与规格一致。

**验收**：构造硬课 TSS 占 62% 的一周，审计报 `hard_share_cap`。

---

## 批次 1：三档目标校准

### 1-1 生成后补量（不改选课算法）

**目的**：公式已经在了，问题是"目标给到 420+，实际只排到 390"。用确定性补量把净 CTL 顶到目标，而不是重写 ramp 公式。

**位置**：`generateFullPlan` 末尾（`STATE.plan = {...}` 之前）。

```js
const MODE_TARGET = { maintain: 0.0, build: 4.0, breakthrough: 7.0 }; // 12 周净 CTL
function projectNetCtl(plan, startCtl) {
  let ctl = startCtl;
  for (const wk of plan.weeks) {
    let tss = 0;
    for (const d of wk.days) if (d.workoutId && !d.skipped) tss += workoutTss(d);
    for (let i = 0; i < 7; i++) ctl += (tss / 7 - ctl) / 42;
  }
  return ctl - startCtl;
}

let targetNet = MODE_TARGET[cfg.goalMode] ?? 4;
let net = projectNetCtl(plan, prod.cyclingCtl ?? prod.ctl);
for (let pass = 0; pass < 2 && net < targetNet - 0.3; pass++) {
  for (const wk of plan.weeks) {
    // 每周最多给 2 个最长的 LOW/REC 日 +15min（单课 ≤120）
    const easy = wk.days.filter(d => (d.role === 'LOW' || d.role === 'REC') && d.workoutId)
      .sort((a, b) => workoutDuration(b) - workoutDuration(a)).slice(0, 2);
    for (const d of easy) {
      const w = CATALOG_BY_ID[d.workoutId];
      if (workoutDuration(d) >= 120) continue;
      d.mod = { ...(d.mod || {}), z2DeltaMin: (d.mod?.z2DeltaMin || 0) + 15 };
    }
  }
  net = projectNetCtl(plan, prod.cyclingCtl ?? prod.ctl);
}
// 可选：仍不达标时，每周长骑 +15min（上限 240），只做一次
if (net < targetNet - 0.3) { ...long ride +15... }
```

要求：

- **只动 LOW/REC 的 `mod.z2DeltaMin` 和 LONG 的时长**，不改变 HI 数量、不换课、不碰 taper；
- 每次加完重新计算周 TSS 与净 CTL；
- 若受 `wkTssMax`/`capMax` 挡住，写进 `plan.floorNote`（"受周上限限制，目标差 X CTL"），**不要静默截断**；
- 补量后同步 `wk.targetWkTss = Math.max(wk.targetWkTss, 实际TSS)`，避免 UI 显示负偏差。

> 辅助函数自己写：`workoutTss(d)` / `workoutDuration(d)` 都是
> `calcMetricsFromSegments(getEffectiveSegments(CATALOG_BY_ID[d.workoutId], cfg.filters, d.mod || {}))`
> 的 `tss` / `durationMin`；不要缓存到 catalog 对象上（`mod` 会变）。

**验收（用真实 fixture、12 周、5 练）**：

| 档位 | v11 实测 | v12 目标 |
|---|---|---|
| maintain | −1.8 | **≥ −0.5** |
| build | +1.3 | **+3 ~ +5** |
| breakthrough | +2.8 | **+6 ~ +8** |

且：HI 数不变、审计仍 12/12、单周不超 `wkTssMax` 5%。

### 1-2 ctl_floor 生效校验与展示

**现状**：maintain 分支已有 `ctlFloorTss = refCtl*7*1.04`，但实测净 CTL 仍 −1.8（被容量/上限吃掉）。

**改法**：在 `buildWeekPlan` 计算完 `targetWkTss` 后加一条显式记录：

```js
if (goalMode === 'maintain' && ctlFloorTss) {
  wk.floorInfo = { floor: Math.round(refCtl * 7 * 1.04), applied: targetWkTss >= ctlFloorTss };
}
```

UI：计划头部 tooltip 显示"维持下限 402，本周 380，受容量限制"。

**验收**：maintain 12 周 net ≥−0.5；若仍不足，`floorInfo.applied=false` 且 UI 说明原因。

---

## 批次 2：日历契约（ICU-Planner）

### 2-1 只填空白天 / 已完成 / 假期

**位置**：`pushEventsToIntervals`（3354）。现状只按自己的 `external_id` 前缀删事件，不读其他事件。

**改法**：在构造 `payloads` 前查询一次（全类别），构建占用集合：

```js
const rangeStart = daysToPush[0].date, rangeEnd = daysToPush[daysToPush.length - 1].date;
const rAll = await icuFetch(`/api/v1/athlete/${id}/events?oldest=${rangeStart}&newest=${rangeEnd}`);
const allEvents = rAll.ok ? await rAll.json() : [];
const ownPrefix = `cad_plan_${STATE.plan.id}_`;
const occupied = new Set(), holiday = new Set();
for (const e of allEvents) {
  const d0 = (e.start_date_local || '').slice(0, 10);
  if (!d0) continue;
  if (e.category === 'HOLIDAY') {
    const d1 = (e.end_date_local || e.start_date_local || '').slice(0, 10);
    for (let d = new Date(d0 + 'T00:00:00'); d < new Date(d1 + 'T00:00:00'); d.setDate(d.getDate() + 1)) holiday.add(localDateStr(d));
    continue;
  }
  if (!(e.external_id || '').startsWith(ownPrefix) && e.category !== 'NOTE') occupied.add(d0);
}
for (const a of STATE.activities) {
  if ((a.moving_time || 0) > 0 && a.type !== 'Workout') occupied.add((a.start_date_local || '').slice(0, 10));
}
```

过滤：

```js
const skipped = [];
const payloads = [];
for (const d of daysToPush) {
  if (!d.workoutId || d.skipped) continue;
  if (occupied.has(d.date)) { skipped.push([d.date, '已有安排或已完成']); continue; }
  if (holiday.has(d.date)) { skipped.push([d.date, '假期']); continue; }
  ...原构造...
}
```

确认弹窗加"将跳过 N 天：11-30（已有安排）…"；全部被跳过则提示"没有可推送的空白天"并中止。

**验收**：在 Intervals 手加一堂 12-01 的课 → 推送不覆盖、弹窗列出跳过；加 HOLIDAY 12-03~12-04 → 两天不排；重复推送不产生重复事件。

### 2-2 部分周与假期占位

- 部分周（0-3 已让 startDate 取今天）：`push` 时只推 `date >= startDate` 的天；
- HOLIDAY 可选"占位模式"：在假期首日推一个 0 TSS 的 NOTE（"假期"），而不是排课。默认关闭，设置页加开关。

**验收**：周三生成 + 推送，只出现 12-02 之后的课；开占位模式后假期首日出现 NOTE。

---

## 批次 3：选课质量

### 3-1 role → 允许内容

**位置**：`pickWorkout`（1348）与 `buildWeekPlan` 的调用处。

**现状**：`pickWorkout` 的 fallback 链会逐级放弃 `criteria.purposes`，最终可能返回任意课——这是"轻松槽塞硬课"和 R1/R2 的根因。

**改法**：

1. 调用 `pickWorkout` 时传 `criteria.role`（`'HI' | 'LOW' | 'REC' | 'LONG'`）。
2. 在 `pickWorkout` 返回前加最后一道内容闸：

```js
const ifOf = w => calcMetricsFromSegments(getEffectiveSegments(w, filters, {})).ifVal;
const roleOk = w => {
  if (criteria.role === 'HI') return w.int === 'HIGH';
  if (criteria.role === 'LOW') return w.int !== 'HIGH' && ifOf(w) < 0.85;
  if (criteria.role === 'REC') return w.int === 'LOW' && ifOf(w) < 0.75;
  if (criteria.role === 'LONG') return w.int !== 'HIGH';
  return true;
};
const safe = cands.filter(roleOk);
if (safe.length) return safe[0];
if (criteria.role === 'LOW' || criteria.role === 'REC') return CATALOG_BY_ID['RECOVERY_45'] || CATALOG_BY_ID['BASE_45'] || null;
return null;   // 调用方按"本周无法满足"处理，给原因，不要兜底成硬课
```

3. `buildWeekPlan` 对 `null` 的处理：该日变 REST，并把原因写进 `wk.audit.solverNotes`（"LOW 槽无合规课，改为休息"）。

**验收**：随机 20 份计划，LOW/REC 槽 0 堂 `int==='HIGH'`；用当前 136 课池跑不出现 null（若出现，说明池需要补变体）。

### 3-2 优先级阶梯

**定义**：`P1 质量(HI) > P2 长骑(LONG) > P3 easy(LOW) > P4 恢复(REC)`。

**应用**：

- 漏练/顺延：只允许同优先级或更高优先级移动；**永远不把 LONG 顺延掉**，也不为补 easy 而占掉 HI；
- 周日刷新降阶：按 P4→P3 砍，绝不砍 P1/P2；
- 周内时间不足：先砍 REC，再砍 LOW；HI 数量与长骑保留。

**验收**：人为漏掉周二 HI → 提案只考虑"移到空闲日"或"跳过"，不会把长骑替换掉；低达成率刷新后 HI 数不变、长骑仍在。

---

## 批次 4：解释与补给

### 4-1 证据卡 8 条（无 LLM）

新增：

```js
const EVIDENCE = {
  tid:      { grade:'A', topic:'强度分布', plain:'大部分时间要真的轻松，硬课才练得动', ref:'Seiler & Kjerland 2006' },
  threshold:{ grade:'C', topic:'阈值',     plain:'先拉长甜区/阈值的时间，再加难度', ref:'Seiler 2010' },
  vo2_long: { grade:'A', topic:'长间歇',   plain:'3–8 分钟的硬间歇最能抬高有氧上限', ref:'Helgerud 2007' },
  vo2_short:{ grade:'B', topic:'短间歇',   plain:'30/15 这种短间歇，总工作时间更容易堆够', ref:'Rønnestad 2015' },
  progression:{grade:'C',topic:'进阶',     plain:'每周只加一点，3–4 周安排一个轻松周', ref:'Issurin 2010' },
  taper:    { grade:'A', topic:'减量',     plain:'赛前减量 40–60%，但强度要保留', ref:'Bosquet 2007' },
  recovery: { grade:'B', topic:'恢复',     plain:'睡够 7–9 小时；累了先砍强度，不是先砍轻松量', ref:'Walsh 2021' },
  fueling:  { grade:'A', topic:'补给',     plain:'超过 90 分钟的骑行，每小时 60–90g 碳水', ref:'Jeukendrup 2014' }
};
function evidenceCards(goalMode) { /* 按档位选 2–4 条 */ }
```

渲染在课程详情"教练笔记"下方：`[A] 大部分时间要真的轻松… —— Seiler & Kjerland 2006`。

**验收**：任意课程详情出现"科学依据"，至少 2 条，带 A/B/C 与文献；断网也显示。

### 4-2 补给 note

```js
function fuelNote(w) {
  const min = w.realDm || w.dm;
  if (min < 90) return '';
  const lo = Math.round(min / 60 * 60), hi = Math.round(min / 60 * 90);
  return `今天 ${min} 分钟，骑行中碳水 60–90 g/h（合计约 ${lo}–${hi} g），出发前 1–2 小时 1–1.5 g/kg 碳水。`;
}
```

渲染在"训练目标"下方；LONG 追加"每 45 分钟补一次"；休息日不显示。

**验收**：3 小时长骑显示 180–270g；45 分钟恢复课不显示。

---

## 5. 可选（仅在前四批通过后做）：DFS 周内选课

**不建议本轮做**。若要做，参考 v10 方案 §C2：

- 7 槽 × ≤30 候选，DFS + 剪枝，目标在 4 个强度带的份额空间；
- 硬约束（时长/TSS/HI 间隔/长骑）作为剪枝；
- 50ms 超时回退 `pickWorkout`；不可行返回原因；
- 这是 R1/R2/R3/R4 的根治方案，但风险最高，必须保留贪心兜底。

---

## 6. 不要做的事

| 不要 | 原因 |
|---|---|
| 重写 ramp 公式 | v11 已有 `CTL_INV_K`/`ctlFloorTss`，问题在容量与补量 |
| 再改 M1–M5/M8/M9 的核心逻辑 | 已验证通过，避免回归 |
| 扩到 4,232 堂 ZWO | 版权与体积 |
| 用 scipy/MILP | 单文件跑不了 |
| 自动覆盖 Intervals 已有事件 | 手调周会被毁 |
| 把 LLM 拉进本轮 | 本轮全是确定性规则 |

---

## 7. 汇报格式

每批完成后：

```
批次 X 完成
- 改动：函数 / 行数 / 新增 UI
- runSelfTest：pass / failed
- 验收用例：逐条结果（贴 console 输出）
- 回归：7 种配置审计通过数、三档净 CTL、冲刺执行分
- 未解决/回退：...
```

---

## 8. 最终验收清单

```js
// 1) 自检
runSelfTest().pass === true

// 2) 三档净 CTL（真实 fixture，12w/5练）
maintain >= -0.5; build in [3,5]; breakthrough in [6,8]

// 3) 冲刺执行分
// 完美冲刺课（Z6/Z7）>= 85

// 4) 审计
// 整周 BASE_60（200/407）→ under_delivery 报红
// THRD 塞非相邻 LOW → easy_slot_content 报红
// 上周日 HI + 本周一 HI → hard_day_spacing 报红

// 5) 提案
// 周三生成 → buildPlanProposals() 长度 0（无过去缺课误报）

// 6) 离线
window.Chart = undefined; switchTab('analytics') 不抛错

// 7) 日历
// 手动加课日期推送不被覆盖；HOLIDAY 不排课

// 8) 全量回归
// 2/3/4/5/6/7 练 × 4/8/12/16/24 周，audit 12/12，0 运行时错误
```

---

## 附录 A：v11 锚点

| 函数 | 行 |
|---|---|
| `generateFullPlan` | 1916 |
| `pushEventsToIntervals` | 3354 |
| `pickWorkout` | 1348 |
| `auditPlanInvariants` | 2787 |
| `buildPlanProposals` | 2912 |
| `renderWorkoutsTab` | 2016 |
| `renderAnalyticsTab` | 3132 |
| `renderHistoryDetail` | 3067 |
| `getCoachNotes` | 1943 |
| `runSelfTest` | 4127 |
| `applyLiveState` / ramp 块 | 1519 / 1556–1624 |

## 附录 B：关键阈值

```
ramp 反解：CTL_INV_K = 1/(1-exp(-7/42)) ≈ 6.52
档位净 CTL 目标（12 周）：maintain ≥0 / build +3~+5 / breakthrough +6~+8
G4：ACWR>1.5 → ×0.85、HI−1（W1–W2）
审计 hard_share：>60%
Treff PI：log10((low/high)*(ana/high)*100)
补给：≥90min → 60–90 g/h
```
