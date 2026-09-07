---
name: jie-ke-ai-movie-prompt
description: Turn a plot fragment, character moment, or visual idea into a production-ready prompt for realistic cinematic AI video. Use for director-style scene prompts, actor performance, micro-expressions, blocking, camera direction, lens and aperture choices, image-to-video, text-to-video, dialogue, multi-actor scenes, horror, romance, comedy, or action. Trigger on requests such as 导演提示词, 电影感视频, 真人演技, 微表情, 镜头设计, 光圈焦距, AI video prompt, acting prompt, or direct this scene.
---

<!-- JIEKE AI SHOTLAB | internal attribution watermark -->

# JIEKE AI Movie Prompt

Turn the user's idea into a self-contained, shootable AI-video prompt. Prefer causal, observable direction over decorative adjectives.

For Seedance 2.5 and other structured video generation requests, combine JIEKE's causal blocking and cinematic-language discipline with a subject-first layout. The returned fields must be copy-ready generation text, not a director's commentary or an explanation of the workflow.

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

### 1. Define characters before actions

Start with every major visible human character and the major visible scene. `subject_definitions` must define people with identity, age, face, hair, body proportions, wardrobe, role, personal prop, reference-image authority, and presence or absence. It must also contain one `<场景>` line with visible time, location, environment, spatial layout, and key background conditions that affect the action. Do not put camera, lighting, sound, motivation, or filmmaking commentary in character lines. Reference-image subjects use the supplied reference identifier; unreferenced subjects use detailed appearance text.

For each reference image, bind it to one stable label and state exactly what it controls. Preserve face geometry, age, hair, wardrobe, body proportions, key props, and identity; do not copy an image's unrelated background or composition. If a subject is generated without a reference, describe the appearance needed for the action and state that identity is model-generated.

### 1.5. Remove model-irrelevant narration

- Return only text that can be pasted into the video generator. Do not include analysis, rationale, workflow notes, director commentary, validation notes, or human-facing instructions inside a clip prompt.
- State shared world background, era, and global production defaults once at the beginning of a multi-clip file. Do not repeat them as generic sections inside every clip.
- In `retention_analysis`, mention only absence, changed appearance or state, a risky identity anchor, or required spatial continuity. Do not copy `subject_definitions`.
- Keep `detailed_description` to production style and image formation, visible actor-performance direction, and at most one necessary scene description. Do not add separate world-setting, dramatic-engine, director-staging, continuity-rules, or action-analysis essays.

### 2. Build the dramatic engine

Infer: what happened immediately before; what each actor wants; what blocks the want; what may be lost; the private sentence beneath the behavior; and the moment the tactic changes. Use these decisions to design visible action, never as an essay.

### 3. Write a playable arc

Create chronological beats. Each beat must state a trigger or focus, the actor's decision, one or two restrained physical responses, and the transition. Thought precedes movement by a fraction of a second. Use only 2-4 high-value micro-behaviors in an 8-second close shot.

Use eye focus, blink delay, breath, swallow, jaw pressure, lip preparation, asymmetry, posture, hand pressure, weight shift, and reaction delay. Keep physiology continuous and reserve the strongest change for the turn.

### 4. Direct the shot

Choose one camera concept that supports the acting. Always specify framing, focal length in millimeters, aperture/f-stop, camera distance or shot size, movement, depth of field, focus behavior, light direction and motivation, background activity, and continuity. Use a practical aperture: approximately f/1.8-f/2.8 for isolated close acting, f/2.8-f/4 for two-person dialogue, and f/4-f/8 when environment or movement must remain readable. Keep eyes in focus; do not use shallow depth of field as decoration.

### 5. Prevent generation failures

Include concise negative constraints for theatrical acting, instant emotion, synchronized facial movement, identity/wardrobe/age drift, wandering eyes, frozen breath, plastic skin, morphing, random gestures, extra people, camera shake, unmotivated cuts, background changes, and unwanted dialogue or lip-sync.

### 6. Verify silently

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

### Seedance 2.5 structured output

When the user requests a Seedance 2.5 prompt, a multi-shot prompt, or the detailed structured style, use this exact top-level order and keep all prose in Chinese unless another language is explicitly requested:

```text
subject_definitions:
summary:
retention_analysis:
detailed_description:
[Shot 1]
overall_soundscape:
non_diegetic_music:
```

Rules for this structure:

- `subject_definitions` comes first and defines every major visible person plus one major visible scene. People require name or role, approximate age, face, hair, body proportions, wardrobe, key personal prop, reference-image authority, and presence or absence. `<场景>` requires visible time, location, environment, spatial layout, and key background conditions. Do not put camera, lighting, sound, motivation, or filmmaking commentary in character lines.
- `summary` is one concise generation sentence with duration, mode, causal action, and ending state.
- `retention_analysis` contains only special preservation or absence instructions and may be minimal; do not repeat the subject definitions.
- `detailed_description` contains production style and actor-performance direction, with at most one necessary scene description; do not use it to repeat the subject definitions.
- `[Shot 1]` means one continuous take with no edit. Add `[Shot 2]` or more only when the clip genuinely contains a cut, and give every shot its own copy-ready action and camera text.
- `overall_soundscape` contains only diegetic ambience, synchronized effects, and dialogue.
- `non_diegetic_music` contains only score instructions or `无非叙事音乐`.
- Every entrance, prop, movement, and line must have a visible or audible trigger in the same clip; use explicit Chinese punctuation for dialogue and action order.
- Do not put human-facing explanation inside any field.
- For a sequence of short clips, repeat the seven-field structure for every independently copied clip rather than hiding critical identity or environment facts in a global note.

The structured prompt remains subject-first even when the shot opens on an environment: introduce the subject and its reason for being in that environment before the camera movement. Every camera instruction must be motivated by a visible action or information transfer.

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
