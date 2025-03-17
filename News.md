<B>Keywords: clip vision, v0.3.26 </B>

Issue News:
* [clip vision] There is a compatibility bug with **Load CLIP Vision** in the latest **ComfyUI**, which is not the stable version. https://github.com/comfyanonymous/ComfyUI/issues/7278

ComfyUI v0.3.26 is released
(https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.26)
* Support "fixed" HunyuanVideo i2v model (actually a model with a different architecture from the original released version).
* Use fp16 as the default compute dtype for the WAN 2.1 models.
* Support fp8_scaled model files that don't enable the fp8 matrix mult by default.
* Fix stable cascade VAE issues with lowvram.
* And more...

Features/Updates News:
* -