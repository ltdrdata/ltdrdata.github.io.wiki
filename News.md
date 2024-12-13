<B>Keywords: security, Impact Pack v8.0, v0.3.7, ComfyUI V1 (Closed Beta)</B>

Issue News:
* [security] The security patch for ComfyUI-Manager has been released. Please update to the latest version (v2.55.5+).
* [Impact Pack v8.0] Starting from "Impact Pack V8.0", the "Impact Subpack" is no longer installed automatically. Therefore, to use the "UltralyticsDetectorProvider", installing the "ComfyUI Impact Subpack" separately through ComfyUI-Manager is required.
* [security] The specific version (8.3.41 to 8.3.42) of the ultralytics package, commonly used in 'Impact Pack' and many YOLO-related custom nodes, has been found to be compromised and has been removed from PyPi. Users with this version of ultralytics installed are advised to check and remove it immediately. https://blog.comfy.org/comfyui-statement-on-the-ultralytics-crypto-miner-situation/

v0.3.7 is Released (https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.7)
* ModelPatcher Overhaul and Hook Support by @Kosinkadink in https://github.com/comfyanonymous/ComfyUI/pull/5583
* Improved memory management. by @comfyanonymous in https://github.com/comfyanonymous/ComfyUI/pull/5450
* Add rescaling_scale from STG to SkipLayerGuidanceDiT
* resolve relative paths in YAML configuration for extra model paths by @bigcat88 in https://github.com/comfyanonymous/ComfyUI/pull/5847
* Add Create Hook Keyframes Interp. Node by @Kosinkadink in https://github.com/comfyanonymous/ComfyUI/pull/5896
* [Developer Experience] Add node typing by @huchenlei in https://github.com/comfyanonymous/ComfyUI/pull/5676
* Reland union type by @webfiltered in https://github.com/comfyanonymous/ComfyUI/pull/5900


Features/Updates News:
* -


ComfyUI V1 (Closed Beta):
* Introducing ComfyUI V1, a packaged desktop application. https://blog.comfy.org/comfyui-v1-release/
