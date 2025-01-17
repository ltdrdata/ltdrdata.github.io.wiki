<B>Keywords: v0.3.11, New Manager, comfyregistry </B>

ComfyUI v0.3.11 is released
(https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.11)
* Nvidia Cosmos 7B and 14B: text to video and image to video diffusion model support.
* New sampler: res_multistep, New scheduler: kl_optimal
* New nodes: SetFirstSigma, fov and mask for load 3d node
* ckpt/pt/etc.. files are now always loaded safely on pytorch 2.4 and above.
* Fix some cases of ancestral samplers not being deterministic.
* Support ascend npu by @ji-huazhong in https://github.com/comfyanonymous/ComfyUI/pull/5436
* serve workflow templates from custom_nodes by @bezo97 in #6193
* And much more....

Issue News:
* [New Manager] To developer: Starting from ComfyUI-Manager V3 and above, installation in the custom_nodes path is no longer guaranteed to use the Git repository name. Please be cautious if you use importing custom nodes when developing nodes.

Features/Updates News:
* [comfyregistry] ComfyUI Registry is launched. https://blog.comfy.org/p/launching-comfyui-registry
  - ComfyUI-Manager V3.0 or higher supports Comfy Registry. The custom node management system has been completely changed.

