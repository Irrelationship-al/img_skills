# thumbnail-image-generator

Generate YouTube thumbnails, video thumbnails, video cover images, and high-click social preview art. Use when the user asks for a thumbnail, YouTube thumbnail, video cover, preview image, or attention-grabbing cover art.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `16:9`.

Prompt priorities:
- Clarify these decisions one at a time: video topic and target audience, single subject, scene, or comparison layout, emotion level: calm, curious, urgent, dramatic, shocking, whether large text or title space must be reserved, platform and aspect ratio: usually `16:9`.
- Bias toward: Bias toward one obvious visual hook instead of multiple equal subjects.
- Avoid: dense detail across the whole frame

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
