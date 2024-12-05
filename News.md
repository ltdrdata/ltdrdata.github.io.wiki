<B>Keywords: security, v0.3.6, ComfyUI V1 (Closed Beta)</B>

Issue News:
* [security] The specific version (8.3.41) of the ultralytics package, commonly used in 'Impact Pack' and many YOLO-related custom nodes, has been found to be compromised and has been removed from PyPi. Users with this version of ultralytics installed are advised to check and remove it immediately. https://github.com/ltdrdata/ComfyUI-Impact-Pack/issues/843

v0.3.6 is Released (https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.6)
* fast previews for LTXV
* Cropping can now be disabled in CLIPVisionEncode node to work around flux redux not working well on non square images.
* Add a basic multiply strength mode to the style model apply node as a rudimentary way to control the strength of flux redux.
* dpm_2_ancestral sampler now works on flow models (Flux, SD3.5, mochi, ltxv, etc...)
fix multi add makedirs error by @lyksdu in #5786
Remove internal model download endpoint by @huchenlei in #5432
* Update web content to release v1.4.13 by @huchenlei in #5807
* fix: backward compatibility patch for InpaintModelConditioning.encode by @ltdrdata in #5825


Features/Updates News:
* -


ComfyUI V1 (Closed Beta):
* Introducing ComfyUI V1, a packaged desktop application. https://blog.comfy.org/comfyui-v1-release/
