# realistic-image-generator

Generate photorealistic images and portraits. Use when the user asks for a realistic photo, photography, or highly detailed lifelike image.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).

**IMPORTANT**: Always use `--style photoreal` and include keywords: "photorealistic, 8k resolution, raw photo, highly detailed, realistic lighting, macro photography".