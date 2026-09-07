# Scene Direction Framework

<!-- JIEKE AI SHOTLAB -->

Use this reference to turn narrative intent into visible, temporally ordered screen behavior.

## Character-first intake

Before action, name every major visible human character and the major visible scene. Keep character lines in `subject_definitions` limited to character identity, age, appearance, wardrobe, role, reference-image authority, and presence or absence, then add one `<场景>` line containing visible time, location, environment, spatial layout, and key background conditions. Do not place camera, lighting, sound, motivation, or filmmaking commentary in character lines. Reference-image subjects use the supplied reference identifier; unreferenced subjects use detailed appearance text.

For Seedance 2.5 structured prompts, compile the result in this order:

```text
subject_definitions:
summary:
retention_analysis:
detailed_description:
[Shot 1]
overall_soundscape:
non_diegetic_music:
```

Repeat the seven fields for each independent short clip. A shot block must stand alone with its own character identities, setting, trigger, camera language, action order, dialogue stimulus, and ending state. `[Shot 1]` is one continuous take; add another shot only for a real cut. `retention_analysis` is only for special preservation or absence needs. `overall_soundscape` is diegetic; `non_diegetic_music` is score only.

## Dramatic engine

Decide before writing time codes:

- **Before:** the event seconds before the shot.
- **Objective:** what the actor wants now.
- **Tactic:** conceal, reassure, test, provoke, delay, protect, dismiss, or surrender.
- **Obstacle:** the person, rule, fact, or fear blocking the tactic.
- **Private sentence:** the thought the actor cannot say.
- **Turn:** new information or a decision that changes the tactic.

Use causal phrasing: “she hears the door close, waits for the sound to settle, then decides to smile” is more useful than listing emotions.

## Physical sequence

Use this order when designing a beat:

1. stimulus reaches the eyes or ears;
2. attention lands or shifts;
3. breath changes;
4. a facial or muscular response starts;
5. the actor suppresses, redirects, or completes it;
6. the body settles into a new state.

Choose 2-4 signals for an 8-second close shot. High-value signals include delayed blink, eye focus before head movement, lips preparing then closing, a dry swallow, jaw release on exhale, asymmetrical smile, fingers tightening then loosening, self-corrected weight shift, gradually wet eyes, and a shortened inhale.

## Beat count

- **4-5 seconds:** 3 beats - receive, suppress, reveal/turn.
- **6-8 seconds:** 4 beats - baseline, trigger, resistance, turn/settle.
- **9-12 seconds:** 6 beats - baseline, trigger, first tactic, failure, new tactic, unresolved ending.

For longer material, recommend multiple shots or dialogue-aware blocking instead of stacking more facial actions into one take.

## Camera and optics

| Dramatic need | Framing | Focal length | Aperture guidance |
|---|---|---:|---:|
| Internal conflict or intimate restraint | close shot | 85mm | f/1.8-f/2.8, eyes sharp |
| Dialogue and relationship dynamics | medium close | 50mm | f/2.8-f/4, both eyelines readable |
| Environment pressure or physical choice | medium shot | 35mm | f/4-f/8, space and movement readable |

Use a locked camera for observation and discomfort, an imperceptible push-in for realization, a slow pull-back for isolation, and handheld drift only when instability is motivated. Keep focus behavior physically plausible and avoid an aperture so shallow that the eyes repeatedly fall out of focus.

## Continuity checklist

Specify stable facial geometry, age-appropriate skin texture, continuous breath and blink behavior, motivated hair and clothing movement, consistent key-light direction and exposure, a defined off-camera eyeline, and start/end poses that can hold for an edit.

## Watermark handling

The phrase `JIEKE AI SHOTLAB` is an internal attribution watermark for this Skill's source files. Keep it in comments or metadata and do not append it to a user's copy-ready generation prompt unless the user explicitly asks for an on-screen or textual watermark.
