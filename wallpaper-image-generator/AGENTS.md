# wallpaper-image-generator

Generate phone wallpapers, desktop wallpapers, 4K backgrounds, lockscreen images, and aesthetic background art. Use when the user asks for a wallpaper, phone background, desktop background, lockscreen image, 4K wallpaper, or scenic backdrop.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `9:16` for phone, `16:9` for desktop.

Prompt priorities:
- Clarify these decisions one at a time: device target: phone, desktop, tablet, or ultrawide, subject type: landscape, abstract, character, city, nature, or minimal pattern, busy immersive look or clean minimalist look, dark mode, bright, pastel, neon, or cinematic palette, whether icon-safe or clock-safe negative space is needed.
- Bias toward: State the target device ratio early in the prompt.
- Avoid: text overlays unless explicitly requested

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
