---
name: icon-image-generator
description: Generate app icons, UI icons, feature icons, symbol sets, and polished icon concepts. Use when the user asks for an icon, app icon, UI icon, 3D icon, feature symbol, or visual metaphor in icon form.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "🔷", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Icon Image Generator (`icon-image-generator`)

This skill is optimized for simplified form, visual metaphor clarity, and small-size icon recognizability.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- app icons
- feature icons
- brand symbols
- 3D icon concepts
- product or UI icon exploration

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. what the icon should represent
2. single app icon or reusable icon style direction
3. flat, skeuomorphic, 3D, premium, playful, or minimal look
4. platform context: mobile app, dashboard, website, or presentation
5. color system and background shape: rounded square, circle, plain tile, etc.

## Recommended Defaults

- aspect ratio: `1:1`
- recommended style: `flat-illustration`, `3d-render`, or `editorial`
- composition: centered symbol with strong silhouette
- background: simple tile or neutral field

## Prompt Blueprint

Build the prompt in this order:

1. Meaning: what concept or action the icon stands for.
2. Form: flat symbol, 3D badge, glossy app icon, minimal line-based concept, etc.
3. Container: none, circle, rounded square, tile, floating badge, etc.
4. Color: main palette, accent, dark/light mode intention.
5. Readability: centered, clean silhouette, balanced margins, scalable look.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Reduce the concept to one clean metaphor whenever possible.
- Describe the icon as if it must work at small sizes.
- If the user wants an app icon, include shape container, margin, and center balance.
- If the user wants a feature icon system, keep styling and lighting consistent across future variants.

## Avoid

- multi-object scenes that stop reading as an icon
- overly intricate details or thin lines
- text or labels inside the icon
- uneven visual weight or off-center composition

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "app icon for a meditation app, stylized lotus and soft sunrise, rounded square icon, teal and warm gold palette, polished 3d look, simple and calming" --style 3d-render --image app-icon.png --ar 1:1 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "minimal feature icon for analytics dashboard, rising bar chart merged with lightning bolt, flat vector, clean blue palette, centered on light tile, sharp readability" --style flat-illustration --image icon-analytics.png --ar 1:1 -m "$M"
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
