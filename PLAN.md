# PLAN — Career Transition Skill Pack

> 由子项目负责人维护。每个 milestone 须有可验证的完成标准。
> 本仓只做编排与文档；Kit / 扩展实现不在此仓编码。

## 里程碑

### M0 — 脚手架（本阶段）

- **目标**：立项目录 + 总 Skill 口令表 + 三仓关系文档
- **验收**：BRIEF/PLAN/STATUS/AGENTS/README/REFERENCES/`skill/SKILL.md` 齐全；口令表覆盖计划中的全链路；不改根 `PROJECTS.md`
- **状态**：done（2026-07-22）

### M7a — 获客/导入口令对齐

- **目标**：通道 A（多平台扩展说明）与「导入本批 JD」口令与 Kit `intake-guide` / `import_jobs` 对齐
- **验收**：SKILL 口令可指向 Kit 文档与扩展 README；用户能按文档完成「收集 → 导入」路径说明
- **状态**：pending（依赖 Kit M7a + 扩展多平台）

### M7b — 通道 B 口令接通

- **目标**：`搜公开岗` / `拉取这个 URL` / `找某某公司` 委托 Kit `intake-search` / `intake-extract`
- **验收**：SKILL 引用对应 modes 路径（modes 落地后）
- **状态**：pending

### M7c — 工作台口令

- **目标**：`打开工作台` / `更新投递进度` 指向 Kit 工作台模板
- **验收**：口令与模板路径一致
- **状态**：pending

### M8–M9 — 投递产出口令

- **目标**：简历 / 作品集建议 / 面试包 / 打招呼语口令接通 Kit modes
- **验收**：口令表与 Kit modes 一一对应
- **状态**：pending

### Publish — GitHub 发布

- **目标**：总 Skill 包独立仓发布；更新看板与素材包（不写小红书正文）
- **验收**：公开 README + SKILL 可安装；无私有数据
- **状态**：pending

## 任务 backlog

- [x] 脚手架与口令表
- [ ] Kit M7a 文档锚点就绪后回填 SKILL 链接
- [ ] 扩展多平台 README 就绪后更新「安装采集扩展」说明
- [ ] 发布前脱敏与 GitHub 清单

## 风险与决策

| 项 | 说明 | 决策 |
|----|------|------|
| 职责边界 | 易误写成业务实现仓 | 只编排口令与引用；实现在 Kit/扩展 |
| 扩展仓名 | 现名 boss-jd-batch-tool，将演进多平台 | 文档用「多平台采集扩展」；GitHub 暂沿用旧 URL |
| 看板 | 根 PROJECTS.md | **不**由本仓改；STATUS 请总监登记 |
