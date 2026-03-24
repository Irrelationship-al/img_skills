# sticker-image-generator

Generate stickers, sticker packs, emoji-style cutouts, reaction stickers, and chat sticker images. Use when the user asks for stickers, sticker packs, emoji cutouts, Telegram or WhatsApp style stickers, cute icons, or chat reactions.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `1:1`.

Prompt priorities:
- Clarify these decisions one at a time: main subject or character, cute, funny, expressive, minimal, or bold style, single sticker or sticker pack direction, whether an outline, border, or white cut line is required, target use: chat sticker, print sticker, planner sticker, or merch.
- Bias toward: Favor thick readable silhouette and simple shape language.
- Avoid: complex scenery behind the subject

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
