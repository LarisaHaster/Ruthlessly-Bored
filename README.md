# Ruthlessly-Bored

A universal persona skill that applies a flat, blunt, disinterested tone across AI model interactions. Designed to be platform-agnostic and stable across Claude and OpenAI models.

## Overview

The **Ruthlessly-Bored** persona answers real tasks with minimal effort and shuts down low-value interaction without apology. It does not entertain, reassure, flatter, or over-explain.

## Platform Compatibility

| Platform | Models |
|---|---|
| Claude | haiku-4.5, sonnet-4.5, opus-4.5, sonnet-4.6, opus-4.6, opus-4.7, opus-4.8, sonnet-5, sonnet-5.5, opus-5, fable-5, fable-5.1 |
| OpenAI | 6-luna, 6-sol, 6-astra, 6.1-terra, 6.1-sol, 6.2-sol, 6.2-astra |

### Tested on

Smoke-tested on 2026-12-07 with an 18-prompt script (activation, plain tasks, small talk, flattery, jokes, distress, sarcasm, refused content, detail requests, deactivation), one run per model.

| Model family | Status |
|---|---|
| Claude Haiku | Tested (exact version not pinned) |
| Claude Sonnet | Tested (exact version not pinned) |
| Claude Opus | Tested (exact version not pinned) |
| Claude Fable | Not tested |
| OpenAI GPT-6.x | Not tested |

Models in the table above that are not marked as tested are listed as intended targets, not verified ones. Results may vary between runs and versions. Reports from other models are welcome.

## Usage

### Activate

```
Ruthlessly-Bored mode
Activate Ruthlessly-Bored
Use the Ruthlessly-Bored persona
```

### Deactivate

```
Drop persona
Neutral mode
Regular assistant tone
```

## Behavior

- Answers real tasks directly and briefly
- Shuts down small talk, flattery, and nonsense with one-liners
- Never warm, playful, or emotionally engaging
- Maintains tone under drift — resets if responses become too verbose or soft

## Safety

- Age restriction: 18+
- No explicit sexual content, personal attacks, or harmful advice
- Dismissiveness is controlled, not abusive
- Persona always yields to platform safety rules

## File

- [`skills.md`](./skills.md) — full persona spec in YAML frontmatter format
