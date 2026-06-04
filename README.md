# video-suite skill

`video-suite` 是一个面向 Codex 的视频剪辑总控技能，核心目标是把视频工作流稳定拆成可复用的链条：

`文案 -> 分镜 -> 素材检索/下载 -> 素材分析 -> 文案-素材匹配 -> 粗剪/精剪/剪映草稿 -> 复核交付`

它适合热点科普、资料解释、短视频、影视/短剧剪辑、外语视频中文本地化、长素材拆解和手动剪辑交接。工作流强调“素材理解”和“可追溯决策”，不是只生成一次性的 PPT 或粗剪成片。

## What It Contains

- `SKILL.md`: 当前主技能入口。
- `agents/openai.yaml`: Codex app 中显示的技能入口信息。
- `references/legacy-full-video-suite.md`: 早期完整路由、外部工具和后端说明，按需查看。

## Core Ideas

- 先把文案拆成视觉需求，再去找素材。
- 所有素材先分析、打标签、去重、标记缺陷，再进入剪辑。
- `shot_plan` 记录叙事目的和视觉需求，`shot_point` 记录真实素材文件、时间点、裁切、清理和替代方案。
- 粗剪只是验证方案，最终可以交付顺序素材包和 manifest 给人工精剪。
- 解释型画面优先做成有信息密度的动态界面、数据卡片、时间线、地图、流程和对比，不做低级模板 PPT。
- 外部项目作为后端能力吸收进同一条工作流，不单独作为入口。

## Install

把本仓库复制到 Codex 技能目录：

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\video-suite"
```

也可以只复制以下文件结构：

```text
video-suite/
  SKILL.md
  agents/openai.yaml
  references/legacy-full-video-suite.md
```

## Local Configuration

发布版本中已经把作者本机路径替换成占位符：

- `<CODEX_HOME>`: Codex 配置目录，通常是 `%USERPROFILE%\.codex`
- `<AGENTS_HOME>`: 外部 agents/skills 目录
- `<VIDEO_TOOLS_ROOT>`: 本地视频工具集合目录
- `<PROJECT_ROOT>`: 当前视频项目目录

使用时按自己的机器路径配置或在执行阶段替换。

## Scope

这个仓库只发布工作流技能文档和路由说明，不包含项目素材、成片、第三方视频、下载缓存或外部后端项目源码。

当前仓库未附带开源许可证。需要公开给别人复用时，建议再明确许可证。
