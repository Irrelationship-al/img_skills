# WeryAI Image Skills Collection

This repository contains a collection of pre-built, standalone image generation skills for the WeryAI / OpenClaw ecosystem.

## Overview

Unlike the source monorepo, **every skill in this repository has been built and bundled with its runtime dependencies** (e.g., the shared `weryai-image` core runtime is bundled into the `vendor/` directory of each skill). 

This means you can install and run these skills directly from this repository without running into missing module errors.

## Key Features

- **Standalone Execution**: Fully decoupled from the monorepo; ready for direct path installation.
- **Unified Defaults**: All image generation skills in this repository are configured to use **Nano Banana Pro** (`CHATBOT_GEMINI_3_PRO_IMAGE_PREVIEW`) as the default model out-of-the-box.
- **Guided Setup**: Includes `ensure-ready` and `doctor` flows for seamless first-time API key and environment initialization.

## How to Use

If your agent or environment supports installing skills directly from a GitHub path, you can point it to the specific sub-folder in this repository.

For example, to install the `cyberpunk-image-generator`:
```
https://github.com/Irrelationship-al/img_skills.git#main:cyberpunk-image-generator
```

*(Note: The exact installation command depends on the client you are using, such as OpenClaw, skills.sh, or other compatible runtimes.)*

## Included Skills

This repository includes (but is not limited to) the following specialized agents:

- `3d-image-generator`
- `anime-image-generator`
- `article-illustrator-2`
- `avatar-image-generator`
- `chalk-art-image-generator`
- `character-image-generator`
- `children-book-image-generator`
- `comic`
- `cover-image`
- `cyberpunk-image-generator`
- `flat-vector-image-generator`
- `icon-image-generator`
- `infographic`
- `logo-image-generator`
- `manga-image-generator`
- `poster-image-generator`
- `product-image-generator`
- `realistic-image-generator`
- `sticker-image-generator`
- `thumbnail-image-generator`
- `wallpaper-image-generator`
- `watercolor-image-generator`
- ...and several others.

Enjoy creating!