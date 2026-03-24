# poster-image-generator

Generate posters, event posters, promo posters, campaign posters, and flyer-style key visuals with headline-safe composition. Use when the user asks for a poster, event poster, promo poster, campaign visual, flyer, or key art with title space.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `2:3` or `4:5`.

Prompt priorities:
- Clarify these decisions one at a time: poster purpose: event, sale, campaign, announcement, or decorative print, headline or title text needs and language, visual direction: minimal, retro, cinematic, luxury, bold, or artistic, audience and emotional tone, print-like vertical format or social-poster format.
- Bias toward: Think in hierarchy: hero image first, headline space second, supporting accents third.
- Avoid: crowded collage with no focal point

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
