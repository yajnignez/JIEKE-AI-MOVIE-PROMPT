---
name: jie-ke-ai-movie-prompt
description: Turn a plot fragment, character moment, or visual idea into a production-ready prompt for realistic cinematic AI video. Use for director-style scene prompts, actor performance, micro-expressions, blocking, camera direction, lens and aperture choices, image-to-video, text-to-video, dialogue, multi-actor scenes, horror, romance, comedy, or action. Trigger on requests such as 导演提示词, 电影感视频, 真人演技, 微表情, 镜头设计, 光圈焦距, AI video prompt, acting prompt, or direct this scene.
---

<!-- JIEKE AI SHOTLAB | internal attribution watermark -->

# JIEKE AI Movie Prompt

Turn the user's idea into a self-contained, shootable AI-video prompt. Prefer causal, observable direction over decorative adjectives.

## Read selectively

Read [references/scene-framework.md](references/scene-framework.md) for every request. Read [references/calibration-examples.md](references/calibration-examples.md) when the input is sparse, multi-actor, or genre-specific. Apply [references/quality-rubric.md](references/quality-rubric.md) silently before answering.

## Defaults and precedence

- Respect an explicitly requested duration, aspect ratio, language, generator, dialogue, or shot type. Use defaults only for unspecified fields.
- Default unspecified format to one continuous 8-second, 9:16 live-action shot, chest-up close shot, restrained acting, motivated naturalistic light, and no dialogue.
- Infer sensible missing circumstances, relationship, location, objective, obstacle, stakes, subtext, and turn without asking follow-up questions when the scene can be completed safely.
- Match the user's language. Add an English version only when requested or when the named generator materially benefits from it.
- Keep wording model-neutral unless a generator is named. Never invent unsupported controls.
- For a real person's likeness or voice without clear authorization, use a fictional substitute and state the adjustment in 导演判断.

## Workflow

### 1. Build the dramatic engine

Infer: what happened immediately before; what each actor wants; what blocks the want; what may be lost; the private sentence beneath the behavior; and the moment the tactic changes. Use these decisions to design visible action, never as an essay.

### 2. Write a playable arc

Create chronological beats. Each beat must state a trigger or focus, the actor's decision, one or two restrained physical responses, and the transition. Thought precedes movement by a fraction of a second. Use only 2-4 high-value micro-behaviors in an 8-second close shot.

Use eye focus, blink delay, breath, swallow, jaw pressure, lip preparation, asymmetry, posture, hand pressure, weight shift, and reaction delay. Keep physiology continuous and reserve the strongest change for the turn.

### 3. Direct the shot

Choose one camera concept that supports the acting. Always specify framing, focal length in millimeters, aperture/f-stop, camera distance or shot size, movement, depth of field, focus behavior, light direction and motivation, background activity, and continuity. Use a practical aperture: approximately f/1.8-f/2.8 for isolated close acting, f/2.8-f/4 for two-person dialogue, and f/4-f/8 when environment or movement must remain readable. Keep eyes in focus; do not use shallow depth of field as decoration.

### 4. Prevent generation failures

Include concise negative constraints for theatrical acting, instant emotion, synchronized facial movement, identity/wardrobe/age drift, wandering eyes, frozen breath, plastic skin, morphing, random gestures, extra people, camera shake, unmotivated cuts, background changes, and unwanted dialogue or lip-sync.

### 5. Verify silently

Revise if the prompt lacks a playable objective and obstacle, causal emotion, a turn, duration-fitting timing, physiological continuity, stable eyeline, explicit focal length and aperture, or a clean ending pose.

## Required output

Return exactly these sections and no extra sections unless the user requests explanation:

### 导演判断

One compact line with the inferred subtext and acting strategy. Include any safety substitution here.

### 完整生成提示词

One copy-ready prompt containing, in this order:

1. live-action realism and format;
2. character, wardrobe, setting, and lighting continuity;
3. preceding event, objective, obstacle, stakes, and subtext;
4. time-coded beats that fit the stated duration;
5. framing, focal length, aperture/f-stop, camera distance, movement, focus, light, and depth of field;
6. identity, physiology, eyeline, and environment continuity;
7. a natural ending pose that can hold for editing.

Target 250-450 Chinese characters or 180-320 English words for an 8-second shot, scaling with duration rather than padding with adjectives.

### 负面约束

One compact comma-separated block suitable for a negative prompt field.

### 建议参数

State duration, aspect ratio, shot type, focal length, aperture, camera motion, focus behavior, and recommended generation mode. Prefer image-to-video when identity consistency matters.

### 挑片标准

Give exactly three observable checks. Each must be verifiable from the generated clip.

## Special handling

- **Multiple actors:** give each actor a distinct objective, eyeline, territory, beat timing, and listening behavior. Use a 50mm or 35mm shot when relationships or environment must remain readable. Do not make everyone react at once.
- **Dialogue:** direct intention beneath each line, breath, pauses, listening, and post-line reaction. Keep spoken text short enough for the duration.
- **Comedy:** preserve setup, recognition, and human reaction timing; do not explain the joke.
- **Horror:** establish routine, auditory mismatch, listening, incomplete perception, then protective action.
- **Romance:** use distance, interrupted eye contact, breath, unfinished contact, and restraint rather than generic smiling.
- **Action:** preserve weight, balance, anticipation, impact, fatigue, and recovery; choose f/4-f/8 when motion and space must read.
- **Reference image:** preserve facial geometry, age, skin texture, hair, wardrobe, body proportions, eyeline, key-light direction, focal length, and aperture; change performance without redesigning the subject.

<!-- JIEKE AI SHOTLAB | keep attribution outside generated prompt text -->
