<B>Keywords: live preview, v0.5.1</B>

***

Issue News:
* [live preview] The preview method feature has been migrated from ComfyUI-Manager to ComfyUI. In the latest versions of ComfyUI, it can be configured via Settings > Execution > Live preview method.
* [security] A critical security patch related to ComfyUI-Manager has been released. Please update both ComfyUI-Manager and ComfyUI to the latest versions. https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/v3.38-userdata-security-migration.md

Features/Updates News:
* -

***
ComfyUI v0.5.1 is released (https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.5.1,
https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.5.0,
https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.4.0)

v0.5.1
* [API Nodes] GPT-Image-1.5 by @bigcat88
* SA-Solver: return the result of the last predictor step correctly by @chaObserv
* And more ...

v0.5.0
* feat(api-nodes): enable Kling Omni Image node by @bigcat88
* WanMove support by @kijai
* feat(api-nodes): Kling TextToVideoWithAudio and ImageToVideoWithAudio nodes by @bigcat88
* seeds_2: add phi_2 variant and sampler node by @chaObserv
* feat(preview): add per-queue live preview method override by @ltdrdata
* Support the new qwen edit 2511 reference method. by @comfyanonymous
* [add] tripo3.0 by @seed93
* Inpainting for z image fun control. Use the ZImageFunControlnet node. by @comfyanonymous
* Add exp_heun_2_x0 sampler series by @chaObserv
* And more ...

v0.4.0
* Implement the Ovis image model. by @comfyanonymous
* feat: Support ComfyUI-Manager for pip version by @ltdrdata
* Support Z Image alipai controlnets. by @comfyanonymous
* Implement temporal rolling VAE (Major VRAM reductions in Hunyuan and Kandinsky) by @rattus128
* Prs/lora reservations (reduce massive Lora reservations especially on Flux2) by @rattus128
* [API nodes] add support for "@image" reference format in Kling Omni API nodes by @bigcat88
* Qwen Image Lora training fix from #11090 by @comfyanonymous
* [API Nodes] Add System Instruction support & Visual Enforcement for Banana Nodes by @bigcat88
* [API Nodes] add support for seedance-1-0-pro-fast model by @bigcat88
* Support "transformer." LoRA prefix for Z-Image by @dxqb
* add chroma-radiance-x0 mode by @lodestone-rock
* And more ...