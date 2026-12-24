# MiniMax H3 RefPacks + OBVPM timeline (ComfyUI)

Make one long, continuous AI film in ComfyUI with MiniMax H3, and keep the same characters, places and voices in every clip.

This workflow puts [BExplains RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) inside ChanonDevs' [OBVPM timeline](https://github.com/chanon/comfyui-obvpm-timeline). It replaces the RefMods in the [earlier RefMod + OBVPM workflow](https://github.com/TheBeast-Spec/minimax-h3-refmod-obvpm-comfyui).

Video walkthrough: [Noncoder on YouTube](https://www.youtube.com/@noncoderr).

## Why RefPacks instead of RefMods

- **H3 follows the prompt more closely.** A RefPack shows its reference pictures to the text encoder, the way the native Reference-to-Video node does. The RefMod path only added latents.
- **Characters stay the same from clip to clip.** In my tests, faces and outfits held better across extensions than they did with RefMods.
- **Shorter prompts.** A pack carries its own subject, so you no longer write subject definitions or retention notes in the prompt.
- **More than characters.** A pack can be a character, an item, an outfit, a location or a voice.

## Download

[MiniMax_H3_RefPacks_OBVPM_Timeline.json](workflows/MiniMax_H3_RefPacks_OBVPM_Timeline.json): open it, click **Download raw file**, then drag it onto the ComfyUI canvas.

## Quick start

1. Install the [dependencies](#dependencies) and the [models](#models), then restart ComfyUI.
2. **Make at least one RefPack first** (group **0**, below). The workflow can't run until a pack exists.
3. Press **R** to refresh, pick a pack in **Pack 1** (group **1**), write a prompt in group **2**, and press **Run**. Slots 2 to 8 are off until you [turn them on](#1--characters-pick-your-refpacks).
4. Review the clip in the timeline (group **3**). Keep it with **Add to timeline**, then click the clip's pin and choose **Extend new** for the next scene. Each new clip carries motion from the last one.
5. When the film is done, upscale the whole timeline (group **5**).

## 0 · New character: make a RefPack

1. Load two photos of the same subject: one full body and one close-up. The same image shape works best.
2. Type a **Character name**.
3. Turn **Save new characters** on.
4. Click the **Save character** node, then press ▶ in the bar above it to run just that part.
5. Turn **Save new characters** off again.

Packs save to `models/refpacks/`. A name that already exists isn't overwritten.

**Voice:** add a clean clip of one speaker (no music, 10–30 s), type a **Voice name**, and run **Save voice** the same way. I made my voices in ElevenLabs.

## 1 · Characters: pick your RefPacks

There are 8 slots. Slot 1 is on. Slots 2 to 8 start bypassed (purple). To use one:

1. Select its **Pack** and **Role** nodes together and press **Ctrl+B**.
2. Pick a pack and set its **role**.

Don't leave a slot switched on with no pack picked, because ComfyUI won't make the video. Once a slot has a pack, you can use its **enabled** toggle to turn it on and off.

| Role | Use it for |
|---|---|
| `character` | a person or creature |
| `item` | a prop, vehicle or object |
| `outfit` | clothing |
| `location` | a place you want to look the same every time |
| `audio` | a voice pack, so that character speaks in it |
| `motion` | a video reference |

Each role is numbered in slot order: the first enabled character is `<Character 1>`, the next is `<Character 2>`, the first location is `<Location 1>`, the first voice is `<Audio 1>`, and so on. After a run, the **Picture map** shows every tag, the pack behind it, and the subject definitions the encoder wrote for you. Turn off the slots a scene doesn't need.

If ComfyUI marks **Voice clip**, **Photo 1** or **Photo 2** in group **0** red when you press **Run**, ignore it. Those are only needed for saving a new character or voice, and the video still generates.

## 2 · Prompt & Seed

Write the scene: who is in it, what happens, the camera, and the sound. Refer to your packs by their tags. For example: *"The captain (`<Character 1>`) stands at the table in `<Location 1>`. Use `<Audio 1>` for her voice."* Set the seed to **increment** to get a new take on every run.

The default size is **0.7 megapixels**, which is good for drafting. Upscale at the end.

## 5 · Upscale the finished film

Select any clip in the timeline and click **Upscale**. It upscales every clip and joins them into one film. Set the final size in **H3 Upscale Options** (`upscale_to_megapixels`). More VRAM lets you go higher. On 16 GB, about 2–3 megapixels is safe.

## Faster runs: the `lightx2v` preset

Both engine settings default to `lightx2v`: 8 steps with the lightx2v turbo LoRA, instead of 20 steps without it (`vanilla`). It needs [`minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors). Put it directly in `models/loras`, not in a subfolder. To run without it, switch both presets to `vanilla`.

## Dependencies

Install through ComfyUI Manager. These are the versions the workflow was built on:

- ComfyUI **0.47.0** (MiniMax H3 support and nested subgraphs)
- [ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) **1.2.0** and [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks) **1.1.2**
- [comfyui-obvpm](https://github.com/chanon/comfyui-obvpm) **0.2.17**
- [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline) **0.1.4**
- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) **1.5.0**
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) **1.2.3** (optional `larryvrh` preset)
- [ComfyUI-Spectrum-MiniMax-H3](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) **0.2.28** (optional speed-up, off by default)
- [Comfyui_Minimax_h3_latent_Upscaler](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler)

The optional packs still need to be installed so the whole graph opens.

## Models

| Purpose | File |
|---|---|
| Diffusion model | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| Text/vision encoder | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` |
| Generation video VAE | `minimax_h3_video_vae_int8_convrot.safetensors` |
| Upscale video VAE | `minimax_h3_video_vae_fp16.safetensors` |
| Audio VAE | `minimax_h3_audio_vae_fp32.safetensors` |
| Live preview | `taeh3.safetensors` |
| Latent upscaler | `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors` |
| Turbo LoRA (`lightx2v` preset) | `minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` |

Most files are in [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). If you have a different version of a file, select it in its loader.

## Privacy and testing

The JSON was rebuilt from an allowlist: prompts, file names, pack selections, project folders, timeline state, previews and session metadata were removed, and model paths were cut to plain file names. No images, RefPacks, voices, videos or model weights are included. The cleaned graph was checked node for node against the original. It opens on ComfyUI 0.49.3 with no missing nodes, and its inputs were checked against ComfyUI's rules with one, two and three packs. It has not been run as a fresh generation after cleaning.

## Credits

- RefPacks: [B Explains Everything](https://github.com/BExplains) ([ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks), [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks), MIT).
- Original OBVPM timeline: ChanonDevs ([OBVPM 007 video](https://youtu.be/k5GF5cu72ps), [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline)).
- Models: [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). Turbo LoRA: [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo).

## License

The workflow is an adaptation of the OBVPM timeline and is distributed under GPL-3.0, the upstream license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [licenses/OBVPM-GPL-3.0.txt](licenses/OBVPM-GPL-3.0.txt). This repository contains a workflow file only: no custom-node code or model weights. Those keep their own licenses.
