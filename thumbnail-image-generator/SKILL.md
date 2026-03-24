---
name: thumbnail-image-generator
description: Generate YouTube thumbnails, video thumbnails, video cover images, and high-click social preview art. Use when the user asks for a thumbnail, YouTube thumbnail, video cover, preview image, or attention-grabbing cover art.
version: 0.5.0
metadata: { "pattern": ["generator", "pipeline"], "openclaw": { "emoji": "▶️", "primaryEnv": "IMAGE_GEN_API_KEY", "requires": { "env": ["IMAGE_GEN_API_KEY"], "anyBins": ["bun", "npx"], "bins": ["node", "npm"] } } }
---

# Thumbnail Image Generator (`thumbnail-image-generator`)

This skill focuses on strong focal points, emotional clarity, and title-safe composition for YouTube and video thumbnail surfaces.

## Safety & Scope

- **Network**: This skill calls the WeryAI gateway over HTTPS (`https://api.weryai.com`).
- **Reference images**: Must be public URLs (`https://` recommended). `http://` may work but is insecure. Local file paths and `data:` URLs are rejected.
- **No arbitrary shell**: The generation runtime does not execute arbitrary shell commands.

## Use Cases

- YouTube thumbnails
- video cover images
- podcast episode visuals
- reaction-style hero images
- educational or commentary video covers

Before the first generation run in a new project or environment:

4. If no model is configured yet, initialize **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default

## Clarify These Decisions

Ask **one question at a time**. Prioritize:

1. video topic and target audience
2. single subject, scene, or comparison layout
3. emotion level: calm, curious, urgent, dramatic, shocking
4. whether large text or title space must be reserved
5. platform and aspect ratio: usually `16:9`

## Recommended Defaults

- aspect ratio: `16:9`
- recommended style: `cinematic`, `editorial`, or `photoreal`
- composition: one dominant focal point with exaggerated clarity
- contrast: high contrast, readable even on mobile

## Prompt Blueprint

Build the prompt in this order:

1. Topic hook: what the viewer should instantly feel or understand.
2. Primary subject: person, object, or visual metaphor.
3. Emotional framing: surprise, tension, authority, curiosity, transformation, etc.
4. Layout: left/right split, centered hero, foreground object, reserved text space.
5. Visual finish: dramatic lighting, crisp edges, mobile-first readability.

Use one clean prompt direction at a time instead of mixing many competing ideas.

## Prompt Rules

- Bias toward one obvious visual hook instead of multiple equal subjects.
- Reserve negative space if text will be added later.
- Make the emotional read visible in under one second.
- Prefer stronger lighting and simplified background over realistic clutter.

## Avoid

- dense detail across the whole frame
- more than 2 major focal subjects unless comparison is required
- muted, low-contrast compositions
- placing the focal subject where titles or timestamps usually overlap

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

${BUN_X} {baseDir}/scripts/main.ts --prompt "YouTube thumbnail for a video about AI replacing jobs, shocked presenter on left, glowing robot office silhouette on right, dramatic contrast, bold empty space for title, highly clickable" --style cinematic --image thumbnail.png --ar 16:9 -m "$M"

${BUN_X} {baseDir}/scripts/main.ts --prompt "educational thumbnail about habit tracking, giant checklist turning into upward momentum arrow, modern editorial illustration, clean title-safe area, high contrast for mobile" --style editorial --image thumbnail-edu.png --ar 16:9 -m "$M"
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
