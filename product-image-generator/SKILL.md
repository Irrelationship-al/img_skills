---
name: product-image-generator
description: Generate ecommerce product images, product hero shots, catalog visuals, and promotional product renders. Use when the user asks for a product image, ecommerce photo, Amazon-style product shot, Shopify hero image, item render, or marketplace visual.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "📦", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Product Image Generator (`product-image-generator`)

This skill is tuned for product clarity, selling points, clean lighting, and ecommerce-friendly composition.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- ecommerce hero images
- product showcase visuals
- catalog or landing-page product shots
- promo renders with simple props
- feature-first commercial imagery

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. product type and primary selling point
2. white background, premium studio, lifestyle, or dramatic ad look
3. camera angle: front, 3/4, top-down, macro, exploded view
4. background complexity and whether props are allowed
5. target surface: marketplace, website hero, social ad, or catalog

## Recommended Defaults

- aspect ratio: `1:1` or `4:5`
- recommended style: `photoreal`, `editorial`, or `3d-render`
- lighting: crisp studio lighting unless a lifestyle scene is requested
- composition: product dominant, no unnecessary clutter

## Prompt Blueprint

Build the prompt in this order:

1. Product identity: category, model, colorway, unique feature.
2. Shot type: hero shot, macro detail, floating render, lifestyle setup, etc.
3. Environment: white seamless, premium gradient, desk scene, luxury set, etc.
4. Lighting + materials: glossy, matte, metallic, translucent, softbox, rim light.
5. Commerce goal: trust, premium feel, clean clarity, dramatic desire, etc.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Describe material, finish, and surface quality explicitly.
- Keep the product large in frame so details read immediately.
- If the goal is ecommerce, prefer clean background and simple props.
- If the goal is advertising, keep one strong mood idea rather than many scattered props.

## Avoid

- cropping the product awkwardly
- busy props that compete with the product
- inconsistent reflections or unclear materials
- text overlays unless explicitly requested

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "premium skincare bottle hero shot, frosted glass, gold cap, soft studio reflections, ivory seamless background, luxury ecommerce photography, centered product, crisp label visibility" --style photoreal --image product.png --ar 4:5 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "wireless earbuds product render, floating 3/4 angle, matte black finish, subtle blue glow accents, dark premium backdrop, polished commercial ad look" --style 3d-render --image product-render.png --ar 1:1 -m "$M"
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
