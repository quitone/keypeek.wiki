# Keypeek（键览）规划中心

跨平台**只读**快捷键浏览桌面工具（Rust + fltk-rs，中文界面）。
本 wiki 是 `specification-doc/` 的镜像层：正文在这里，任务在 Issues，看板在 Project。

## 三份契约

| 文档 | Wiki 页 | 仓库真源 |
|---|---|---|
| 产品需求（数据模型、键帽九条用例、F/N 编号） | [PRD](PRD) | `specification-doc/prd.md` |
| 技术方案（分层禁令、算法、错误模型、ADR-001~011） | [Tech-Plan](Tech-Plan) | `specification-doc/tech-plan.md` |
| Sprint 计划（S0~S5 任务与验收标准） | [Sprint-Plan](Sprint-Plan) | `specification-doc/sprint-plan.md` |

## 追踪

- [需求追踪矩阵](Traceability) —— F/N/ADR/Q/R ↔ 任务，含 13 个未被引用的 PRD 编号
- Issues：73 条，里程碑 S0–S5（S0=6, S1=22, S2=11, S3=15, S4=10, S5=9）；其中 16 条带 `area:` 标签（仅当正文出现字面路径证据时才打）
- Project 看板：Sprint / 状态 / 标签

## 动手前必读的三条硬约束

1. **分层禁令表**（Tech-Plan §2.2）：domain 禁 fltk/std::fs/dirs，app 禁 fltk/std::fs/noyalib，infra 禁 fltk，ui 禁 std::fs/noyalib/dirs。由 `scripts/check-layering.sh` 在 CI 阻塞合并。
2. **只读产品边界**（PRD §2 非目标）：无编辑、无监听、无网络、无手动刷新入口、无导入导出。
3. **键帽九条用例 100%**（PRD §5.5）与 **F-04 四场景**是 CI 硬门禁，不是理想目标。

## 维护约定

- **不要在 wiki 侧编辑正文**：wiki 与仓库没有合并冲突机制，两边改会静默分叉。
- 契约变更走 PR：改 `specification-doc/*.md` → 合并 → `sync-wiki.sh` → `gen.py` 刷新 issue 草稿。
- issue 正文由 `gen.py` 逐字生成，讨论写在评论里，避免重新生成时覆盖。