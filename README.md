# JIEKE AI MOVIE PROMPT

<!-- JIEKE AI SHOTLAB -->

A Codex Skill for turning a short plot, character moment, or visual idea into a production-ready cinematic AI-video prompt.

It focuses on playable actor direction, micro-expression timing, blocking, camera design, focal length, aperture, focus behavior, continuity, and generation-failure prevention.

## What it produces

Every response is organized as:

1. `导演判断`
2. `完整生成提示词`
3. `负面约束`
4. `建议参数`
5. `挑片标准`

The default is an 8-second, 9:16 live-action shot when the user does not specify otherwise. Explicit user settings always take precedence. The prompt includes a practical focal length and f-stop choice rather than using camera terms as decoration.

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

<!-- JIEKE AI SHOTLAB | repository attribution -->
