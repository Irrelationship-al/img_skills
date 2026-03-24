---
name: poster-image-generator
description: Generate posters, event posters, promo posters, campaign posters, and flyer-style key visuals with headline-safe composition. Use when the user asks for a poster, event poster, promo poster, campaign visual, flyer, or key art with title space.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "🪧", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Poster Image Generator (`poster-image-generator`)

This skill is poster-first: strong visual hierarchy, large focal areas, and deliberate space for titles, typography, or headlines.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- event posters
- music, exhibition, or launch posters
- campaign key visuals
- sale or promo posters
- editorial one-sheet graphics

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. poster purpose: event, sale, campaign, announcement, or decorative print
2. headline or title text needs and language
3. visual direction: minimal, retro, cinematic, luxury, bold, or artistic
4. audience and emotional tone
5. print-like vertical format or social-poster format

## Recommended Defaults

- aspect ratio: `2:3` or `4:5`
- recommended style: `poster`, `editorial`, or `cinematic`
- composition: one dominant focal element with typography-safe zones
- contrast: bold and distant-readable

## Prompt Blueprint

Build the prompt in this order:

1. Purpose + audience: concert, launch, workshop, promotion, art print, etc.
2. Hero concept: person, product, object, abstract symbol, or scene.
3. Hierarchy: title zone, subtitle zone, CTA zone, or no-text decorative print.
4. Style: retro, brutalist, premium editorial, cinematic, minimal, surreal, etc.
5. Color strategy: high contrast, limited palette, neon accent, monochrome + accent, etc.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Think in hierarchy: hero image first, headline space second, supporting accents third.
- If text will be added later, explicitly reserve clean space instead of asking the model to typeset complex copy.
- Poster prompts should have stronger color and shape contrast than normal illustrations.
- Keep the poster idea singular; avoid mixing several unrelated motifs.

## Avoid

- crowded collage with no focal point
- small unreadable text rendered by the model unless explicitly desired
- weak contrast that fails at distance
- background details that compete with title placement

## Workflow

2. Clarify the scenario-specific decisions above
3. Build a single strong prompt from the blueprint
4. Choose a recommended style only if it helps the request
5. Generate the image
6. If the user wants variations, change one major variable at a time and re-generate

## Script

`{baseDir}` is the directory containing this file. `${BUN_X}` is either `bun` or `npx -y bun`.

| Path | Purpose |
| --- | --- |
| `{baseDir}/scripts/main.ts` | the only execution entrypoint |

## Usage Examples

```bash
# examples only; M should be chosen by the user or resolved by the agent
M=<chosen model key>

${BUN_X} {baseDir}/scripts/main.ts --prompt "music festival poster, giant moon over desert stage, bold title-safe space at top, neon orange and blue palette, graphic high-contrast composition, premium poster design" --style poster --image poster.png --ar 2:3 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "luxury exhibition poster, sculptural perfume bottle as hero object, minimal black and gold palette, elegant editorial composition, clean empty space for headline and date" --style editorial --image poster-editorial.png --ar 4:5 -m "$M"
```

## Delivery Rules

- Tell the user what you are generating and which model is being used before you start
- Show the image directly when it is ready; do not reply with only a filename
- If the user asks for revisions, only change the necessary direction instead of restarting everything
- If the request is underspecified, use the clarification order above before writing the final prompt

## References

- [references/config/first-time-setup.md](references/config/first-time-setup.md)
- [references/config/preferences-schema.md](references/config/preferences-schema.md)
- [references/config/model-registry-schema.md](references/config/model-registry-schema.md)
- [references/style-presets.md](references/style-presets.md)
- [references/weryai-platform.md](references/weryai-platform.md)
