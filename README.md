# Career Transition Skill Pack

形态 **C** 三仓之一：**口令 Skill 包**——全链路口令编排与导航。不实现评岗/采集业务代码。

## 三仓关系

```text
┌─────────────────────────────────────────────────────────┐
│  career-transition-skill-pack（本仓）                      │
│  口令表 · 安装顺序 · 双通道说明 · 合规边界                   │
└────────────┬──────────────────────────┬─────────────────┘
             │ 委托剧本/契约              │ 委托通道 A
             ▼                          ▼
┌────────────────────────┐  ┌────────────────────────────┐
│ career-transition-kit  │  │ boss-jd-batch-tool         │
│ 画像·导入·评估·简历·面试 │  │ 多平台 JD 手动采集扩展       │
│ GitHub ↓               │  │ GitHub ↓                  │
└────────────────────────┘  └────────────────────────────┘
```

| 仓 | 角色 | GitHub |
|----|------|--------|
| **本仓** | 编排层 Skill | https://github.com/lsyjwei/career-transition-skill-pack |
| **Kit** | 契约、modes、workspace、脚本 | https://github.com/lsyjwei/career-transition-kit |
| **采集扩展** | 通道 A：详情页手动收集 → batch JSON | https://github.com/lsyjwei/boss-jd-batch-tool |

产品闭环：画像 → 获客建库 → 综合评估 → 个人工作台 → 简历 / 作品集建议 / 面试 / 打招呼话术。

## 双通道获客

| 通道 | 做法 | 归一 |
|------|------|------|
| **A · 多平台手动** | 浏览器扩展：BOSS / 智联 / 前程无忧 / 猎聘等详情页点「收集」→ 导出 JSON | Kit `import_jobs.py` → `jobs-seed` |
| **B · AI 公开搜** | 口述搜岗、给 URL、官网/公开 ATS 抽取 | 同上（人确认后写入） |

## Kit 关键能力（与本仓口令对应）

| 能力 | Kit 路径 |
|------|----------|
| 批量导入 | `scripts/import_jobs.py` |
| 获客指南 | `docs/intake-guide.md` |
| 个人工作台 | `wizard/workbench.html` |
| 新 modes | `intake-search` / `intake-extract` / `greeting` / `portfolio-advice` 等 |

扩展多平台：见 sibling `boss-jd-batch-tool/extension/extractors/`（四站）。

## 安装顺序

1. Clone / Fork **Kit**，运行 `python scripts/init_workspace.py`，完成画像校验  
2. 将本仓 `skill/` 加入 Cursor Skills（或按发布说明安装）  
3. （可选）按扩展仓 README 加载 **采集扩展**，导出目录指向 Kit `workspace/inbox/`  
4. 在对话中使用口令（见 [`skill/SKILL.md`](skill/SKILL.md)）

仅用通道 B 时可不装扩展。

## 合规边界

**允许**

- 用户已打开 / 已登录页面的前端抽取与本地导出（通道 A）
- 公开招聘页、公开 ATS、用户提供的 URL 与口述检索候选（通道 B）
- 本地 workspace 私有数据仅存用户机器

**禁止**

- 未授权登录爬取、打官方私有 API、自动翻页刷库
- 将真实 jobs-seed、投递记录、简历原文提交到本仓或公开 Release
- 三仓源码硬合并为 monorepo（形态 C 刻意分仓）

## 文档索引

| 文件 | 内容 |
|------|------|
| [`skill/SKILL.md`](skill/SKILL.md) | 全链路口令表 |
| [`BRIEF.md`](BRIEF.md) | 目标与成功标准 |
| [`PLAN.md`](PLAN.md) | 里程碑 |
| [`STATUS.md`](STATUS.md) | 进度 |
| [`REFERENCES.md`](REFERENCES.md) | sibling 路径与外链 |

## 看板

请总监在试验田根 `PROJECTS.md` 登记本项目；本仓维护者不修改该文件。
