# 跨项目引用

> 本仓不复制 sibling 源码与私有数据，仅索引路径与 GitHub。

## Sibling（试验田本地）

| Slug | 本地路径 | 关系 |
|------|----------|------|
| career-transition-guide（Kit） | `../career-transition-guide/` | 契约 · modes · workspace · 使用态 Skill |
| boss-jd-batch-tool（采集扩展） | `../boss-jd-batch-tool/` | 通道 A；多平台手动采集（BOSS / 智联 / 前程 / 猎聘） |
| job-search-plan | `../job-search-plan/` | 个人 OS 实例；**仅框架参考，永不迁私有数据** |

## GitHub

| 仓 | URL |
|----|-----|
| career-transition-kit | https://github.com/lsyjwei/career-transition-kit |
| boss-jd-batch-tool（多平台） | https://github.com/lsyjwei/boss-jd-batch-tool |
| 本仓（口令 Skill 包） | https://github.com/lsyjwei/career-transition-skill-pack |

## Kit 常用锚点（本地）

| 用途 | 路径 |
|------|------|
| 使用态 Skill | `../career-transition-guide/skill/career-transition/SKILL.md` |
| PRD / 路线图 | `../career-transition-guide/PRD.md` · `PRODUCT-ROADMAP.md` |
| modes | `../career-transition-guide/modes/` |
| 批量导入脚本 | `../career-transition-guide/scripts/import_jobs.py` |
| 获客指南 | `../career-transition-guide/docs/intake-guide.md` |
| 个人工作台 | `../career-transition-guide/wizard/workbench.html` |
| job schema | `../career-transition-guide/templates/job.schema.json` · `docs/job-schema.md` |
| 样例 JD（脱敏） | `../career-transition-guide/docs/examples/sample-jobs.json` |
| 样例批量导入 | `../career-transition-guide/docs/examples/sample-batch-import.json` |
| 评岗框架 | `../career-transition-guide/docs/evaluation-framework.md` |

## 扩展仓锚点（本地）

| 用途 | 路径 |
|------|------|
| 扩展 README / 使用说明 | `../boss-jd-batch-tool/README.md` |
| BRIEF | `../boss-jd-batch-tool/BRIEF.md` |
| 多平台 extractors | `../boss-jd-batch-tool/extension/extractors/`（boss / zhilian / 51job / liepin + common） |
| fixtures | `../boss-jd-batch-tool/extension/fixtures/` |

## 明确不引用进本仓

- `job-search-plan` 下真实 `profile.json` / `jobs-seed.json` / 深评 / 简历
- 任何含个人投递进度的工作台数据文件

## 同步约定

- Kit / 扩展 M7+ 文档与 modes 路径变更 → 更新本仓 `skill/SKILL.md` 口令委托表
- 本仓 GitHub 发布后 → 回填本表「本仓」URL，并请总监更新 `PROJECTS.md`
