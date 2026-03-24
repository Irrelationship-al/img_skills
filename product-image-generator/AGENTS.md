# product-image-generator

Generate ecommerce product images, product hero shots, catalog visuals, and promotional product renders. Use when the user asks for a product image, ecommerce photo, Amazon-style product shot, Shopify hero image, item render, or marketplace visual.

Default model: `Nano Banana Pro` (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`). Tell the user this when the skill is first connected, and remind them it can be switched later if needed.

Default aspect ratio: `1:1` or `4:5`.

Prompt priorities:
- Clarify these decisions one at a time: product type and primary selling point, white background, premium studio, lifestyle, or dramatic ad look, camera angle: front, 3/4, top-down, macro, exploded view, background complexity and whether props are allowed, target surface: marketplace, website hero, social ad, or catalog.
- Bias toward: Describe material, finish, and surface quality explicitly.
- Avoid: cropping the product awkwardly

Delivery rules:
- When an image or image set is ready, send/display the actual image output to the user immediately.
- Never stop at a filename or local file path alone. If the environment supports file sending, send the file. If it supports inline rendering, render inline. Otherwise provide a usable download URL.

For full instructions, workflow, and commands, see [SKILL.md](SKILL.md).
