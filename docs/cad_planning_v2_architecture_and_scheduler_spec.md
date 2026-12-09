# CAD Planning v2.1（最终冻结版）：骑行智能排课与复盘管理系统 — 网站框架、系统架构与核心算法规格书

本规格书已完成全部技术与业务边界冻结，整合了 **Riduck 133 堂结构化课程库（`riduck.workout.v1`）**、**Runyala 13 周实战逆向结论**、**Intervals.icu 近半年真实户外路骑画像**、**Intervals 课表防解析失败规范** 与 **中国大陆区 Garmin Personal API 实测结论**，可直接作为单文件纯前端 WebUI（PC + 移动端适配）的开发依据。

---

## 一、产品定位、交付形态与分阶段演进

1. **交付形态**：**纯前端单文件 HTML（响应式布局，PC 端与移动端均可直接打开使用，必要时可拆分为桌面版与移动极速版）**；全部配置实时自动保存至 `localStorage`，海量时序与课表档案落盘 `IndexedDB`，代码内严禁硬编码个人数据或密钥。
2. **引擎优先级**：**本地确定性排课与复盘引擎为第一优先级**（完全离线/无 LLM Key 即可独立跑通）；设置页预留 **DeepSeek（OpenAI 兼容）** 与 **Google Gemini API** 可选接入，仅用于锦上添花的自然语言点评润色，绝不干预功率/TSS 算术。
3. **数据源策略**：
   - **主源（Intervals.icu）**：全量骑行活动、秒级流 `streams`、90 天功率曲线、`CTL/ATL/TSB` 与课表日历写入；自动将同步进来的 `Workout` 标为候选射箭项，支持一键改标并沿用 CAD 叠加补偿公式。
   - **增强源（中国区 Garmin Personal API，`personal.connectapi.garmin.cn`）**：经实测 `dailysummaries`、`sleep`、`hrv`、`activities` 均返回 `HTTP 200`（需经本地代理 `cad_garmin_gateway.py` 或 Cloudflare Worker 穿透 CORS，且 Token 返回为**纯文本 JWT** 而非 JSON）；用于补充晨间睡眠/HRV/压力/身体电量与跨项原生负荷。

---

## 二、网站框架与 5+1 页面信息架构（Garmin Connect 深色专业风格）

深色高对比专业运动风格（背景 `#080b10`、卡片 `#151c28`、功能色条 `#007cc3` / `#10b981` / `#f59e0b` / `#ef4444` / `#8b5cf6`），移动端自动折叠为底部 5 键导航栏 + 单列卡片流。

| Tab 导航 | 核心视图与交互组件 |
| :--- | :--- |
| **Tab 1：训练课程** | 计划进度与当前「高效训练状态」徽章、第 `1..N` 周横向切换器、7 天课表卡片；单日展开功率块图、`±5 rpm` 踏频范围、Intervals DSL 预览（含解析校验通过标识）与四段式「教练说」；一键推送单日/整周至 Intervals.icu |
| **Tab 2：排课工具** | **子页 A（长期计划与周日刷新）**：4–24 周可调计划向导、**全部可开关/可调范围的时长与 TSS 约束面板**（不再写死）、133 课全池动态开关、单双周周六交替开关、每周日一键滚动刷新。<br>**子页 B（周内微调与漏练处置）**：严格按当前周隔离；漏练默认跳过不补/可选手动顺延（背靠背预警）；支持单课微调（`±1 组` / `recoveryStretch` 切档 / 尾段 Z2 增减 / 室转外）、勾选当周候选射箭（`Workout`）执行 CAD 叠加补偿；微调后自动**删除微调节点后的未配对 `[CAD]` 课表并重发** |
| **Tab 3：历史复盘** | 骑行/户外/射箭/徒步筛选；**单日复盘**（计划↔实际自动/手动配对、基础 8 项 KPI、Runyala 8 维高阶流图表、`applied-v2` 课后 `HOLD/COMPLETION/KJ` 自动打分、四段式单日总结）；**每周训练报告**（计划 vs 实际达成率、平均解耦率、28 天三柱负荷重点、下周进阶/维持/减量信号） |
| **Tab 4：数据分析** | 多时间窗（42d / 90d / 6m / 1y）PMC（`CTL/ATL/TSB/ACWR`）看板、**本地「高效训练」状态评估卡（训练准备程度 + 28 天低有氧/高有氧/无氧三柱负荷重点 + 短期负荷比）**、**90 天外包络线功率曲线 + `TTE 26min` 参考 FTP 对比卡** |
| **Tab 5：系统设置** | 用户手动输入 FTP（默认基准）+ 每 1–2 月更新提醒；心率与功率区间；Intervals.icu 凭证与连通测试；预留 DeepSeek & Gemini API Key；中国区佳明代理地址与 `GCDC_` 密钥；`IndexedDB` 全量 JSON 备份/恢复 |
| *（可选启用）Tab 0：休息状况* | 接入中国区佳明代理后解锁：本地计算训练准备程度圆环（0–100）、恢复度/稳定性双五维雷达、睡眠结构与 28 天 HRV/RHR/压力/呼吸率/血氧趋势 |

---

## 三、关键接口规范与防踩坑设计

### 3.1 Intervals.icu 零解析失败课表编译器（`dslCompiler.ts`）
针对「写入 Intervals 课表后经常无法正确读取/被截断」的历史痛点，编译器强制执行以下 5 条铁律：
1. **默认采用「扁平显式步骤」语法（Flat Explicit Steps）**：直接将所有重复组展开为逐行标准步骤（例如 `- 10m ramp 35-65%`、`- 12m 95% 85-95rpm`、`- 4m 50%`），彻底规避 Intervals.icu 对 `3x`/`4x` 循环头因缩进、注释或空行异常导致整个主项被吞掉的解析 Bug。
2. **纯 ASCII 指令行**：每行 `- <时长> <功率> [<踏频>]` 中严禁混入中文标点、全角空格或中文说明文字；中文提示仅可放在独立分组标题行（且标题行前后强制留空行）。
3. **标准单位与格式**：时长统一用 `Xm` 或 `Xs`（如 `15m`、`90s`）；功率统一用 `%` 相对值（如 `90%`、`88-92%`、`ramp 35-65%`）或 `freeride`；踏频统一按 **`±5 rpm` 范围** 输出为 `85-95rpm`（不加多余空格）。
4. **本地日期与防误删外键**：`start_date_local` 严格使用 `"YYYY-MM-DDT00:00:00"`（无 `Z`）；写入 `external_id = "cad_plan_{planId}_w{week}_{YYYY-MM-DD}"`；周内微调删除重发时，**仅删除 `external_id` 匹配前缀且 `paired_activity_id == null` 的未来 `WORKOUT` 事件**，并弹窗确认后再执行。
5. **下发后解析自检**：每次 `POST /api/v1/athlete/{id}/events` 返回后，代码自动校验响应体中的 `workout_doc.steps.length > 0` 且 `icu_training_load > 0`；若解析为空立即弹窗告警并展示原始 DSL，杜绝静默失败。

### 3.2 中国区佳明 Personal API 能力边界与本地「高效训练」还原引擎
经实测与官方文档核验，Garmin 官方 Personal API（26 个只读端点）**不直接开放**专有的 `Training Status`、`Training Readiness`、`Training Load Focus` 与 `Acute Load` 端点（均返回 `HTTP 404`），但完整开放了底层全部原始生理与活动指标（`dailysummaries`、`sleep`、`hrv`、`activities` 含 `activityTrainingLoad`、`aerobicTrainingEffect`、`anaerobicTrainingEffect`）。

因此系统内置 **本地「高效训练（Productive）」状态引擎**，融合佳明原始指标 + Intervals 功率流，实时还原并监控四大参数：
1. **训练准备程度（0–100）**：基于佳明睡眠得分/时长、昨夜 HRV 相对个人基线（如 `47–64 ms`）偏离度、静息心率、全天压力与 Body Battery 加权计算。
2. **短期训练负荷（7d Acute Load）与负荷比（ACWR）**：以 7 天急性负荷 / 28 天慢性负荷计算 `ACWR`（同步对照 Intervals `ATL/CTL`），将常规强化周维持在 **`0.85–1.25` 高效区**（`<0.8` 提示强度不足/退步风险，`>1.3` 触发疲劳降级）。
3. **28 天训练负荷重点（三柱均衡）**：基于每场活动功率区间时长（`Z1–Z2` 低有氧、`Z3–Z4` 高有氧、`Z5–Z7` 无氧）与佳明 `aerobic/anaerobicTrainingEffect` 汇总三柱占比，目标维持在 **低有氧 50–65% / 高有氧 25–35% / 无氧 8–15%**。
4. **训练状态判定**：综合 `CTL` 近 14 天斜率（`rampRate`）、`ACWR` 与 28 天三柱缺口，判定为 `高效训练 (Productive)`、`维持 (Maintaining)`、`恢复 (Recovery)` 或 `过度负荷 (Overreaching)`，直接作为下周日选课的反馈输入。

---

## 四、核心排课与防失控算法规格

### 4.1 133 堂 Riduck 全池 + 3 堂实测户外模板动态筛选
全量纳入 133 堂 `riduck.workout.v1`（排除 `TEST_100S`）与 3 堂户外距离模板（`OUTDOOR_55KM_BASE_TEMPO`、`OUTDOOR_55KM_RACE_SIM`、`OUTDOOR_65KM_HILLY_PEAK`）：
- **`allowMicroIntervals`（默认关）**：关闭时过滤全部含 `<60s` 分段的 33 堂课（防 Erg 10s 延迟）。
- **`allowAbnormalCadence`（默认关）**：关闭时实行**分类处置**——
  - 对纯低频扭矩与踏频专项课（`LCT_2X15`、`LCT_3X10`、`LCT_5X5`、`SKILL_CADENCE_45`、`TEMPO_4X4_CAD`）**直接整堂滤除**；
  - 对 `AW2_FONDO`、`AW2_ULTRA`、`AW2_CLIMB`、`CLIMB_TEMPO`、`HILL` 等复合耐力/爬坡课，**仅剥离 `<80` 或 `>100 rpm` 的踏频限制、保留完整功率结构**。
- **全局踏频范围**：所有保留的踏频指令统一输出为 **`基准 ± 5 rpm`**（如 `90` → `85-95rpm`）。
- **`allowNonErgPowerMode` / `enablePeriodicFtpTest` / `allowAppliedV2Progression`**：均作为独立开关按需启停。

### 4.2 全可配置约束面板（告别硬编码限制）
所有时间与 TSS 约束全部设计为**「开关 + 可编辑区间」**（默认关闭或给参考初值，用户随时可改）：

| 约束项 | 开关字段 | 可调默认范围 | 校验与弹性处置 |
| :--- | :--- | :--- | :--- |
| 周总时长限制 | `limits.weeklyHours.enabled` | `5.0 – 9.0 h` | 超限时优先裁剪周二/周五或周六 Z2 尾段 |
| 工作日单次时长限制 | `limits.weekdayMaxMin.enabled` | `≤ 90 min` | 过滤超长模板；微调时允许尾段 Z2 裁切 |
| 工作日高强度 TSS 限制 | `limits.weekdayHiTss.enabled` | `60 – 90 TSS` | 选课打分优先命中区间；超限时通过 `REDUCE_REPETITIONS` 减 1 组 |
| 周六长距离时长限制 | `limits.saturdayMinMax.enabled` | `120 – 240 min` | 单数周室内 LSD / 双数周户外 55km 模板 |
| 周总 TSS 区间限制 | `limits.weeklyTss.enabled` | `350 – 500 TSS` | 常规周钳位区间内；减量周受 `DeloadWeekLock` 覆盖 |

### 4.3 防「强度超低 / 超高 / 无效训练」的四重有效刺激保护
1. **有效刺激下限（防超低/无效）**：
   - 高强度槽位强制满足 **主项有效做功时长 ≥ 15 分钟且主项功率 ≥ 85% FTP**（防止选出仅 30 TSS 的无效“假高强度课”）。
   - 若过去 28 天「负荷重点」显示 **无氧/VO2 柱缺失（<5%）** 且 `ACWR < 1.15`、准备程度 ≥75，周四高强度槽位自动加权优先选择 `VO2MAX` / `Over-Under`；若 **高有氧柱缺失（<20%）**，周一加权优先选择 `SST` / `Threshold`；若 **低有氧柱缺失（<45%）**，周六强制锁定 `BASE_180` / `END_150_FUEL` / `END_180_FUEL` 夯实有氧底座。
2. **过载上限与减量周硬锁（防超高）**：
   - 每第 4 周（W4/W8/W12）硬锁 `isDeloadLocked = true`，周 TSS 严格控制在前三周均值的 **`65%–70%`**，禁排 VO2max。
   - 当 `ACWR > 1.30`、`TSB < -25` 或训练准备程度 `< 65` 时，自动将高强度课切换为 `recoveryStretch` 的 `Band 1~3` 或降级为 Sweet Spot/Tempo，确保快速拉回「高效训练」区。
3. **手动 FTP + 外包络线 `TTE 26min` 参考与防震缓冲**：
   - 默认以用户输入 FTP 为准；每 1–2 个月基于近 90 天功率曲线（自动跳过 `15m≈20m≈30m` 次极限 ERG 平台）以外包络线推算 `TTE 26min` 参考值，与 `90天实测 26m/60m` 并列展示供用户手动拍板。
   - 一旦用户确认上调 FTP 且涨幅 `≥4%`，强制触发 1–2 周 `FtpShockAbsorber`（保留减量锁、高强度容量系数 `0.85×`、暂停 `T+1` 升级）。
4. **射箭 CAD 叠加补偿与漏练/微调隔离**：
   - 当周勾选 Intervals 同步的 `Workout`（改标为射箭）时，按 `原生 Load + 小时数 × 28 × (RPE/6)` 计算叠加负荷；单场总负荷 `≥60` 时次日高强度自动切换 `recoveryStretch Band 2` 或降级。
   - 漏练默认跳过不补，允许手动顺延（背靠背高强度自动预警）；所有周内微调仅作用于当前周。
