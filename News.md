<B>Keywords: RAM, --fast, FLUX LyCORIS, --reserve-vram</B>

ComfyUI v0.1.x Release: Devil In the Details
* https://blog.comfy.org/comfyui-v0-1-x-release-devil-in-the-details-2
* Install v0.1.2 as DoRA malfunctions in versions prior to v0.1.2.

Issue News:
* [RAM] The issue of rapidly increasing memory usage due to models not being properly released from memory has been fixed.

Feature/Update News:
* [--fast] A '--fast' option has been added that can boost performance for 'float8_e4m3fn' on 'RTX 4000' or 'ADA' GPUs.
  (A recent version of torch is required.)
* [FLUX LyCORIS] Support for LyCORIS trained with SimpleTuner has been added.
* [--reserve-vram] An option has been added to limit ComfyUI from using all available VRAM. Use this option to prevent image generation from becoming extremely slow due to shared VRAM issues, or if you want to run other GPU tasks simultaneously with ComfyUI.
