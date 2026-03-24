# icon-image-generator

Generate app icons, UI icons, feature icons, symbol sets, and polished icon concepts. Use when the user asks for an icon, app icon, UI icon, 3D icon, feature symbol, or visual metaphor in icon form.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `1:1`.

Prompt priorities:
- Clarify these decisions one at a time: what the icon should represent, single app icon or reusable icon style direction, flat, skeuomorphic, 3D, premium, playful, or minimal look, platform context: mobile app, dashboard, website, or presentation, color system and background shape: rounded square, circle, plain tile, etc..
- Bias toward: Reduce the concept to one clean metaphor whenever possible.
- Avoid: multi-object scenes that stop reading as an icon

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
