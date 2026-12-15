# CoMaker

**AI render engine inside Blender. SDXL, FLUX and ComfyUI on your own NVIDIA GPU. No cloud, no subscription.**

[Get CoMaker on Superhive](https://superhivemarket.com/products/comaker-ai-render-engine?utm_source=github&utm_medium=readme&utm_campaign=comaker_beta) (Beta, one-time purchase)

[Watch the 74-second demo](video/CoMaker_demo_social.mp4)

![Blockout to finished render](images/blockout-to-render.png)

## What it does

CoMaker adds an **AI** tab to the sidebar of Blender's 3D viewport.
You block in a scene, write a prompt and press Render.
CoMaker sends your scene's depth, outlines and mask to a local engine.
The engine paints the picture on your own graphics card and shows it in Blender.
Your scene guides the AI, so the picture keeps your composition.

## Workflow

1. **Block in** your scene with simple shapes and set the camera.
2. **Prompt**: describe the picture you want.
3. **Low-res render**: get a fast first picture to check the idea.
4. **Render in Details**: add fine detail tile by tile, up to print size. You watch the tiles appear live.
5. **Export layers**: keep render, depth, outline and mask as layers. Export PNG, PSD (Photoshop layers) or EXR.

![Blockout vs. render](images/harbour-before-after.png)

## Features

- **SDXL** rendering from your viewport or camera.
- **FLUX** rendering, if you add FLUX models.
- **ComfyUI workflows**: run starter ComfyUI workflows from inside Blender.
- **Model Hub**: download starter models in one click, search CivitAI and Hugging Face, or point CoMaker at models you already have.
- **LoRA training**: train your own LoRA from your photos and use it in the next render.
- **Mask and inpaint**: paint a mask with a brush and re-render only that area with a new prompt.

![SDXL workflow in the panel](images/sdxl-workflow.png)

## Requirements

- Windows 10 or 11, 64-bit.
- NVIDIA graphics card with **8 GB VRAM or more**.
- Blender 4.2 to 5.1.
- About 15 GB free disk space. The engine is about 4 GB. Starter models are about 12 GB. FLUX and extra models need more.
- Internet for the first model download.
- Not supported yet: macOS, AMD or Intel graphics cards.

**Models are large downloads.** They are not included in the product. CoMaker downloads the ones you choose.

## Status and price

CoMaker is in **Beta**.
It is a **one-time purchase**. There is no subscription.

## What data is sent

- **Usage counts are on by default.** CoMaker tells you about this the first time you open it.
- It sends anonymous counts such as install, engine start, Render clicks, finished renders (time, size, steps, model file name), model downloads, graphics card, memory, OS, versions and country setting. It uses a random id made on your computer.
- It **never** sends your prompts, .blend files or scene data.
- **Pictures and feedback are sent only when you press the button for them.**
- Turn it off at any time: Edit > Preferences > Add-ons > CoMaker > uncheck **Send usage data**. When Blender's "Allow Online Access" is off, nothing is sent.

## License

- The Blender add-on is licensed **GPL-3.0-or-later**.
- The render engine is licensed **MIT**.
- Downloaded models have their own licenses. You must follow them.

See [LICENSE-NOTES.md](LICENSE-NOTES.md).

![Same shapes, new light](images/blue-hour-before-after.png)

## FAQ

**Does it need the internet?**
Only for model downloads and optional usage counts. Rendering runs on your PC.

**Does it work on Mac or AMD cards?**
Not yet. It needs Windows and an NVIDIA GPU with 8 GB VRAM or more.

**Is there a subscription?**
No. You pay once.

**Are the models included?**
No. You choose models in the Model Hub and CoMaker downloads them.

**Does it replace Blender's render engines?**
No. It adds a tab. Blender's own tabs and render engines stay as they are.

**Windows says "Windows protected your PC". Is that normal?**
Yes. The installer is not code-signed yet. Click **More info**, then **Run anyway**.

**Where is the source code?**
This repository holds documentation only. The engine source code (MIT) comes with the product download.

## Buy

[CoMaker on Superhive](https://superhivemarket.com/products/comaker-ai-render-engine?utm_source=github&utm_medium=readme&utm_campaign=comaker_beta)
