# 问卷分析 Skill · Survey Analysis

触发词：**「帮我分析问卷」**

问卷数据分析：回收质量与样本偏差、量表信度 Cronbach α、NPS、交叉表与卡方检验、开放题编码，样本量与显著性如实报告，不把小样本结论推广到总体。Analyze survey data with sample-bias checks, reliability, NPS and significance reported honestly.

这是「百个 Skill」计划中的数据分析类通用中文 skill，适用于 Muse / Claude Code 等支持 Agent Skills 的工具。把数据、口径与目标说清，agent 会按 SKILL.md 的边界、步骤、公式口径与质量检查执行，并如实报告样本量、显著性与不确定性。

## 安装

```bash
git clone https://github.com/oaze-aigc/survey-analysis-skill.git
# 方式一：把仓库里的 SKILL.md 放进你的 skills 目录（目录名用下划线名）
mkdir -p ~/workspace/custom-skills/survey_analysis
cp survey-analysis-skill/SKILL.md survey-analysis-skill/skill.yaml ~/workspace/custom-skills/survey_analysis/
# 方式二：支持 skills/<name>/SKILL.md 布局的工具，直接使用仓库内镜像
cp -r survey-analysis-skill/skills/survey-analysis ~/.claude/skills/  # 路径按你的工具调整
```

安装后对 agent 说「帮我分析问卷」并附上数据与目标即可触发。

## 仓库结构

- `SKILL.md` — skill 本体（边界 / 需求确认 / 步骤流程与公式口径 / 输出格式 / 质量检查）
- `skills/survey-analysis/SKILL.md` — 同内容镜像，兼容按目录发现的工具
- `skill.yaml` — 元数据（版本 0.1.0）
- `examples/example.md` — 使用示例（示例数据为虚构演示，已标注）
- `CHANGELOG.md` / `LICENSE`（MIT）

## 边界

- 不编造数据：无来源数字不写成事实，估算标注方法与区间。
- 样本量、显著性、覆盖范围如实说明；结论分级（事实/推断/不能得出）。
- 个人数据只做聚合与脱敏。



## License

MIT © 2026 oaze-aigc
