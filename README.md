# JIEKE AI MOVIE PROMPT

<!-- JIEKE AI SHOTLAB -->

A Codex Skill for turning a short plot, character moment, or visual idea into a production-ready cinematic AI-video prompt. It supports a subject-first structured format for Seedance 2.5 while retaining JIEKE's causal direction and actor-performance discipline.

It focuses on playable actor direction, micro-expression timing, blocking, camera design, focal length, aperture, focus behavior, continuity, and generation-failure prevention.

## What it produces

Every response is organized as:

1. `导演判断`
2. `完整生成提示词`
3. `负面约束`
4. `建议参数`
5. `挑片标准`

The default is an 8-second, 9:16 live-action shot when the user does not specify otherwise. Explicit user settings always take precedence. The prompt includes a practical focal length and f-stop choice rather than using camera terms as decoration.

For Seedance 2.5 structured output, use this exact order for each independently copied clip:

```text
subject_definitions:
summary:
retention_analysis:
detailed_description:
[Shot 1]
overall_soundscape:
non_diegetic_music:
```

The subject definitions come before action and define people only: identity, age, appearance, wardrobe, role, reference authority, and presence or absence. Shared background and global production defaults appear once at the beginning of a multi-clip file. `retention_analysis` only records special preservation or absence needs. `detailed_description` contains production style, actor-performance direction, and at most one necessary scene description. `[Shot 1]` means one continuous take; add `[Shot 2]` only for a real cut. Every field is copy-ready generation text. `overall_soundscape` is diegetic audio; `non_diegetic_music` is score only.

## 中文说明

这是一个用于 Codex 的电影级 AI 视频提示词技能，帮助把剧情片段、人物表演和视觉想法转换成可执行的镜头提示词。

它重点处理主体定义、人物动机、因果动作、微表情、走位、景别、焦距、光圈、焦点、光线、声音和连续性。针对 Seedance 2.5，技能采用主体优先的结构化输出，并要求每个独立片段都重复必要的人物、年代、场景、动作触发和结束状态。

Seedance 2.5 结构固定为：

```text
subject_definitions:
summary:
retention_analysis:
detailed_description:
[Shot 1]
overall_soundscape:
non_diegetic_music:
```

其中 `subject_definitions` 只定义人物、年龄、外形、服装、角色、参考图和是否出镜。全片背景和统一制作基准只在文件开头说明一次；`retention_analysis` 只写特殊留存或缺席；`detailed_description` 只写制作风格、表演指导和必要场景。`[Shot 1]` 表示一镜到底，只有真实剪辑才增加 `[Shot 2]`。所有字段都应能直接复制给视频模型，不加入面向人的解释。

## Installation

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/jie-ke-ai-movie-prompt/
```

On Windows, the equivalent is usually:

```text
C:\Users\<your-user>\.codex\skills\jie-ke-ai-movie-prompt\
```

Then invoke it with `$jie-ke-ai-movie-prompt`, or use a natural request such as “把这段剧情写成电影级 AI 视频提示词，包含光圈和焦距”。

## Repository layout

```text
SKILL.md
agents/openai.yaml
references/scene-framework.md
references/calibration-examples.md
references/quality-rubric.md
README.md
```

The watermark phrase `JIEKE AI SHOTLAB` is stored in source comments and metadata so it identifies the Skill without being appended to copy-ready prompts or altering generation behavior.

## Safety

Use only original, fictional, public-domain, or authorized likenesses and voices. When authorization is unclear, the Skill substitutes a fictional character and notes that change in `导演判断`.

## 安全

只使用原创、虚构、公共领域或已获授权的人物形象与声音。授权不明确时，技能会改用虚构角色，并在 `导演判断` 中说明调整。

<!-- JIEKE AI SHOTLAB | repository attribution -->
