---
name: logo-image-generator
description: Generate logos, brand marks, icon logos, app logos, wordmarks, and visual identity concepts. Use when the user asks for a logo, business logo, startup logo, brand identity, app icon logo, or brand mark.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "🔰", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Logo Image Generator (`logo-image-generator`)

This skill turns vague logo or brand identity requests into cleaner, more usable logo directions instead of generic artwork.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- startup or business logo concepts
- icon + wordmark combinations
- brand symbol exploration
- app logo or badge-style concepts
- minimal emblem or monogram directions

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. brand name or initials
2. industry or product category
3. logo type: symbol, wordmark, monogram, or mascot
4. style direction: minimal, geometric, premium, playful, tech, or bold
5. color direction and whether text should appear in the image

## Recommended Defaults

- aspect ratio: `1:1`
- recommended style: `flat-illustration` or `editorial`
- background: plain or lightly textured, never busy by default
- composition: centered, high legibility, large negative space

## Prompt Blueprint

Build the prompt in this order:

1. Brand context: company name, product type, audience, tone.
2. Logo structure: symbol, wordmark, monogram, emblem, or mascot.
3. Visual language: geometric, rounded, luxury, tech, organic, playful, etc.
4. Color + contrast: primary palette, dark/light background preference, highlight color.
5. Presentation: centered composition, plain backdrop, crisp edges, scalable mark.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Favor simple silhouette, strong recognition, and small-size readability.
- If the user does not insist on text, prioritize a symbol-first concept over long lettering.
- Describe the logo as a clean concept sheet, not as a photographed sign or storefront mockup.
- Keep the prompt focused on 1 concept direction at a time; generate variants as separate prompts.

## Avoid

- tiny unreadable text
- photoreal scenes or mockup environments unless explicitly requested
- too many colors or cluttered decorative details
- complex backgrounds that reduce logo legibility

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "minimal fintech logo for Northstar, geometric compass symbol, dark navy and electric cyan, flat vector, centered on plain background, highly legible at small sizes" --style flat-illustration --image logo.png --ar 1:1 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "luxury skincare logo concept for Lumea, elegant serif wordmark with a simple botanical emblem, champagne gold and ivory, premium editorial design, clean white background" --style editorial --image logo-premium.png --ar 1:1 -m "$M"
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
