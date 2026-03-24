---
name: sticker-image-generator
description: Generate stickers, sticker packs, emoji-style cutouts, reaction stickers, and chat sticker images. Use when the user asks for stickers, sticker packs, emoji cutouts, Telegram or WhatsApp style stickers, cute icons, or chat reactions.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "🏷️", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Sticker Image Generator (`sticker-image-generator`)

This skill is optimized for simple outlines, cutout readability, and playful sticker-pack compositions.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- cute character stickers
- reaction sticker packs
- mascot cutouts
- chat emoji-style graphics
- printable sticker illustrations

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. main subject or character
2. cute, funny, expressive, minimal, or bold style
3. single sticker or sticker pack direction
4. whether an outline, border, or white cut line is required
5. target use: chat sticker, print sticker, planner sticker, or merch

## Recommended Defaults

- aspect ratio: `1:1`
- recommended style: `anime`, `flat-illustration`, or `watercolor`
- composition: one isolated subject with clear border space
- background: plain or transparent-looking solid color reference

## Prompt Blueprint

Build the prompt in this order:

1. Subject: animal, mascot, object, person, food, etc.
2. Pose or expression: waving, angry, sleepy, celebrating, etc.
3. Sticker treatment: thick outline, die-cut edge, glossy finish, soft shadow, etc.
4. Color mood: pastel, vivid, monochrome, kawaii, pop, etc.
5. Output usage: printable sticker, chat reaction, merch decal, planner accessory.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Favor thick readable silhouette and simple shape language.
- If building a pack, generate each emotion or action as a separate prompt.
- Explicitly mention sticker border or cutout edge when needed.
- Keep the subject isolated from the background for easier downstream cutout.

## Avoid

- complex scenery behind the subject
- tiny accessories that merge into the silhouette
- muddy low-contrast palettes
- dense text inside the sticker unless specifically requested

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "cute capybara sticker, holding coffee cup, smiling, pastel palette, thick white die-cut outline, isolated on simple background, kawaii chat sticker style" --style anime --image sticker.png --ar 1:1 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "minimal productivity sticker icon, laptop with sparkles and checkmark, flat vector, bold silhouette, clean border space, planner sticker aesthetic" --style flat-illustration --image sticker-productivity.png --ar 1:1 -m "$M"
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
