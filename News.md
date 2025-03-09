<B>Keywords: v0.3.25, Hunyuan I2V, LTXV 0.9.5, new front </B>

ComfyUI v0.3.25 is released
(https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.25)
* Support "fixed" HunyuanVideo i2v model (actually a model with a different architecture from the original released version).
* Use fp16 as the default compute dtype for the WAN 2.1 models.
* Support fp8_scaled model files that don't enable the fp8 matrix mult by default.
* Fix stable cascade VAE issues with lowvram.
* And more...

Features/Updates News:
* [Hunyuan I2V] Hunyuan Image2Video Day-1 Native support in ComfyUI https://blog.comfy.org/p/hunyuan-image2video-day-1-support
* [LTXV 0.9.5] LTX-Video 0.9.5 Day-1 Support in ComfyUI! https://blog.comfy.org/p/ltx-video-095-day-1-support-in-comfyui
* [Wan] Wan2.1 Video Model Native Support in ComfyUI! https://blog.comfy.org/p/wan21-video-model-native-support

Announcement: https://github.com/comfyanonymous/ComfyUI/issues/7025
* The front-end distribution method has changed to dependency installation via PyPI. When manually updating ComfyUI, always update the front package via 'requirements.txt'.

Issue News:
* -





