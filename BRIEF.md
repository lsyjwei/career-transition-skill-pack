# BRIEF — Career Transition Skill Pack（形态 C · 总 Skill 包）

> 一页内说清「做什么、为什么、怎么算成功」。立项后填完 success criteria 才能标记为 `active`。

## 背景

Career Transition 产品闭环为「画像 → 获客 → 评估 → 工作台 → 简历/作品集/面试/打招呼」。形态 **C** 采用三仓并存：Kit（契约与剧本）、多平台采集扩展（通道 A）、**总 Skill 包**（口令编排与导航）。本仓只做编排层，不承载业务实现。

## 目标

一个可安装的 Cursor Skill 包：提供全链路口令表，引用两仓（Kit + 采集扩展），引导用户按闭环推进；不复制 sibling 业务代码。

## 约束

- 技术栈：Markdown Skill（`skill/SKILL.md`）+ 文档索引
- 时间：M7a 脚手架可先 ship；口令接通随 Kit/扩展里程碑迭代
- 不做：
  - Kit / 扩展仓业务代码实现
  - 三仓 monorepo 硬合并
  - 真实 jobs-seed、个人投递记录进入本仓
  - 未授权登录爬取 / 官方私有 API

## Success Criteria

- [x] 目录含 BRIEF / PLAN / STATUS / AGENTS / README / REFERENCES / `skill/SKILL.md`
- [x] `SKILL.md` 含全链路口令表，并引用两仓 GitHub
- [x] README 说明三仓关系、双通道、安装顺序、合规边界
- [x] REFERENCES 指向 sibling 本地路径与 GitHub
- [ ] 随 M7a–M9 口令与下游 mode 对齐（迭代验收，非本脚手架阻塞）

## 参考

- 计划：Skill包双通道Intake（形态 C）
- Kit：https://github.com/lsyjwei/career-transition-kit
- 采集扩展：https://github.com/lsyjwei/boss-jd-batch-tool
