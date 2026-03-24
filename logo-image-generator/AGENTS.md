# logo-image-generator

Generate logos, brand marks, icon logos, app logos, wordmarks, and visual identity concepts. Use when the user asks for a logo, business logo, startup logo, brand identity, app icon logo, or brand mark.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `1:1`.

Prompt priorities:
- Clarify these decisions one at a time: brand name or initials, industry or product category, logo type: symbol, wordmark, monogram, or mascot, style direction: minimal, geometric, premium, playful, tech, or bold, color direction and whether text should appear in the image.
- Bias toward: Favor simple silhouette, strong recognition, and small-size readability.
- Avoid: tiny unreadable text

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
