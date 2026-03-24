---
name: wallpaper-image-generator
description: Generate phone wallpapers, desktop wallpapers, 4K backgrounds, lockscreen images, and aesthetic background art. Use when the user asks for a wallpaper, phone background, desktop background, lockscreen image, 4K wallpaper, or scenic backdrop.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "🌄", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Wallpaper Image Generator (`wallpaper-image-generator`)

This skill favors strong atmosphere, clean composition, and enough negative space for icons, widgets, or lockscreen UI.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- mobile wallpapers
- desktop wallpapers
- lockscreen backgrounds
- ambient abstract backgrounds
- scenic or character-centered wallpapers

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. device target: phone, desktop, tablet, or ultrawide
2. subject type: landscape, abstract, character, city, nature, or minimal pattern
3. busy immersive look or clean minimalist look
4. dark mode, bright, pastel, neon, or cinematic palette
5. whether icon-safe or clock-safe negative space is needed

## Recommended Defaults

- aspect ratio: `9:16` for phone, `16:9` for desktop
- recommended style: `cinematic`, `watercolor`, `photoreal`, or `editorial`
- composition: strong focal area plus UI-safe negative space
- background: full-bleed image with no text by default

## Prompt Blueprint

Build the prompt in this order:

1. Device context: phone, desktop, ultrawide, tablet, etc.
2. Main visual world: mountain scene, abstract glow, anime character, cityscape, etc.
3. Mood + palette: calm, moody, dreamy, neon, dark luxury, warm sunrise, etc.
4. Depth + spacing: foreground, background, haze, breathing room for UI.
5. Finish: immersive but not cluttered, wallpaper-first composition.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- State the target device ratio early in the prompt.
- Reserve calmer areas where icons or lockscreen text will sit.
- If the user wants a wallpaper, do not overfill every edge with detail.
- Atmosphere matters more than narrative complexity for this skill.

## Avoid

- text overlays unless explicitly requested
- cropped focal subjects that fight with UI elements
- high-frequency noise across the entire frame
- small details that only work at poster scale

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "phone wallpaper, dreamy night sky over calm mountain lake, deep blue and violet palette, subtle stars, soft mist, clean upper area for lockscreen clock, immersive but uncluttered" --style cinematic --image wallpaper-phone.png --ar 9:16 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "desktop wallpaper, minimalist abstract liquid metal waves, dark graphite and silver, premium ambient background, smooth gradients, icon-friendly composition" --style editorial --image wallpaper-desktop.png --ar 16:9 -m "$M"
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
