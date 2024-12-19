<B>Keywords: v0.3.8, security, Impact Pack v8.0, ComfyUI V1 (Closed Beta)</B>

v0.3.8 is Released (https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.8)
* Hunyuan Video Support: [Example workflows](https://comfyanonymous.github.io/ComfyUI_examples/hunyuan_video/)
* Improve Timestep ranges on rectified flow models. (Potentially breaking change for workflows that use nodes with start/end percent on rectified flow models)
* Experimental support for sage attention with: --use-sage-attention, make sure to install it first.
* Add support for attention masking in Flux by @Slickytail in https://github.com/comfyanonymous/ComfyUI/pull/5942 (better way of reducing the * strength of flux redux, use strength_type attn_bias in "Apply Style model" node.
* ltxv: add noise to guidance image to ensure generated motion. by @michaellightricks in https://github.com/comfyanonymous/ComfyUI/pull/5937
* Add MaHiRo (improved/alternate CFG) by @yoinked-h in https://github.com/comfyanonymous/ComfyUI/pull/5975
* Fix SDXL generating black images when using --fast (fp8_ops) by @Haoming02 in https://github.com/comfyanonymous/ComfyUI/pull/5928
* Add cond_scale to sampler_post_cfg_function by @catboxanon in https://github.com/comfyanonymous/ComfyUI/pull/5985
* [Security] Fix potential XSS on /view by @huchenlei in https://github.com/comfyanonymous/ComfyUI/pull/6034
* add load 3d node support by @jtydhr88 in https://github.com/comfyanonymous/ComfyUI/pull/5564
* (fix): added "model_type" to photomaker node by @bigcat88 in https://github.com/comfyanonymous/ComfyUI/pull/6047
* use String directly to set bg color for load 3d canvas by @jtydhr88 in https://github.com/comfyanonymous/ComfyUI/pull/6057
* add preview 3d node by @jtydhr88 in https://github.com/comfyanonymous/ComfyUI/pull/6070
* Make CLIP set last layer node work with T5 models
* Add ConditioningStableAudio node to set some stable audio specific model conditioning.

Issue News:
* [security] The security patch for ComfyUI-Manager has been released. Please update to the latest version (v2.55.5+).
* [Impact Pack v8.0] Starting from "Impact Pack V8.0", the "Impact Subpack" is no longer installed automatically. Therefore, to use the "UltralyticsDetectorProvider", installing the "ComfyUI Impact Subpack" separately through ComfyUI-Manager is required.
* [security] The specific version (8.3.41 to 8.3.42) of the ultralytics package, commonly used in 'Impact Pack' and many YOLO-related custom nodes, has been found to be compromised and has been removed from PyPi. Users with this version of ultralytics installed are advised to check and remove it immediately. https://blog.comfy.org/comfyui-statement-on-the-ultralytics-crypto-miner-situation/


Features/Updates News:
* -


ComfyUI V1 (Closed Beta):
* Introducing ComfyUI V1, a packaged desktop application. https://blog.comfy.org/comfyui-v1-release/
