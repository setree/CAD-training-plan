# CAD Planning (v19.0)

单文件、零后端、纯前端的骑行 + 射箭自适应训练规划系统，基于 Intervals.icu、佳明数据体系与智能骑行台工作流。

## 快速开始

```bash
# 1. 从唯一源码编译生成单文件网页
python3 src/build_cad_app.py

# 2. 运行全量自动化回归测试（Node.js 18+）
node tests/regression.mjs
```

编译完成后直接用浏览器打开 `dist/cad_planning.html` 即可使用，所有个人设置与 Intervals.icu 凭据仅保存在本地浏览器 `localStorage`。

## 目录结构

- `AGENTS.md`：给 Antigravity / AI Agent 的完整架构交接书与 5 条开发铁律
- `src/build_cad_app.py`：唯一源码真相（所有改动均改此文件后重新编译）
- `data/riduck_workout_catalog.json`：136 堂课程库数据源（133 Riduck + 3 户外课）
- `dist/cad_planning.html`：编译生成的单文件应用（v19.0）
- `tests/regression.mjs`：自动化回归测试（20 项全量回归：自检、30 组排课矩阵、射箭 A-TSS、云端续写、AI 边界护栏与补给计算引擎）
- `docs/`：历史架构白皮书、射箭模块设计说明、开源对标与审阅报告
