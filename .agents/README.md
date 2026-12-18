# CAD Planning 多 Agent 协作规约（5+1 架构）

本项目采用 **「总控（主会话 Coordinator）+ 5 专职 Agent」** 协作模式，兼顾单文件源码安全（Single-Writer）与跨领域专业深度。

## 角色清单与权限矩阵

| Agent 名称 | 角色定位 | 文件路径 | 写权限边界 |
| :--- | :--- | :--- | :--- |
| **总控（Coordinator）** | 主对话协调者、需求拆解与冲突仲裁 | 当前主会话 | 统筹派发、向用户确认方案 |
| **`cad-dev`** | 程序开发工程师（Single-Writer） | `.agents/agents/cad-dev.md` | **唯一**可改 `src/build_cad_app.py`、编译 `dist/`、同步文档 |
| **`cad-qa`** | 程序测试与安全审计 | `.agents/agents/cad-qa.md` | 仅写 `tests/` 与运行测试/静态扫描，**不改业务源码** |
| **`cycling-coach`** | 运动教练（骑行周期化 & 射箭跨项） | `.agents/agents/cycling-coach.md` | 严格只读，输出生理/排课/安全评审单 |
| **`sports-nutritionist`** | 运动营养师（补给与恢复） | `.agents/agents/sports-nutritionist.md` | 严格只读，输出碳水/水钠/渗透压/早餐评审单 |
| **`rider-tester`** | 试用者 & UX 体验官 | `.agents/agents/rider-tester.md` | 严格只读，输出新手/进阶双视角体验与交互问题单 |

## 标准工作流

1. **方案评审阶段**：总控按需并行拉起 `cycling-coach`、`sports-nutritionist`、`rider-tester` 审阅需求或现有实现，收集 P0/P1/P2 建议。
2. **决策拍板阶段**：总控汇总各方冲突（如专业精度 vs 界面复杂度），向用户呈现可执行方案，获批后再进入编码。
3. **开发实现阶段**：总控派发 `cad-dev` 修改唯一源码 `src/build_cad_app.py` 并重新编译 `dist/cad_planning.html`。
4. **独立验收阶段**：总控并行派发 `cad-qa`（补写并运行 `tests/regression.mjs` + 安全契约扫描）与 `rider-tester`（必要时联动 `browser` 实测页面），全部通过后提交推送。
