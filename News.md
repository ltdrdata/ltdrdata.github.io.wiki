<B>Keywords: --fast, FLUX LyCORIS, --reserve-vram, dpmpp_2s_ancestral, model path, TAEF1</B>

Feature/Update News:
* [--fast] A '--fast' option has been added that can boost performance for 'float8_e4m3fn' on 'RTX 4000' or 'ADA' GPUs.
  (A recent version of torch is required.)
* [FLUX LyCORIS] Support for LyCORIS trained with SimpleTuner has been added.
* [--reserve-vram] An option has been added to limit ComfyUI from using all available VRAM. Use this option to prevent image generation from becoming extremely slow due to shared VRAM issues, or if you want to run other GPU tasks simultaneously with ComfyUI.
* [dpmpp_2s_ancestral] Now 'dpmpp_2s_ancestral' can be used with Rectified Flow (FLUX.1, SD3 and AuraFlow).
* [model path] The 'models/unet' model path has been changed to 'models/diffusion_models'.
* [TAEF1] Support for TAEF1(TAE for FLUX.1) has been added.
(You can download TAEF1 models in 'Model Manager')

BIG UPDATE: (IMPORTANT!! BREAKING CHANGE!!)
* August 2024: Flux Support, New Frontend, For Loops, and more!
  - https://blog.comfy.org/august-2024-flux-support-new-frontend-for-loops-and-more/
* Developer guide for this update: https://docs.comfy.org/essentials/execution_model_inversion_guide

Issue News:
* -