<B>Keywords: v0.3.9, security, Impact Pack v8.0, ComfyUI V1 (Closed Beta)</B>

v0.3.9 is Released (https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.3.9)
* LTXV 0.9.1 support (new VAE architecture)
* Tiled VAE encode node now works with video VAEs
* Fix a memory issue that lead to OOM when using a partially loaded model multiple times in a row.
* Support preview images embedded in safetensors metadata by @catboxanon in https://github.com/comfyanonymous/ComfyUI/pull/6119

Issue News:
* [security] The security patch for ComfyUI-Manager has been released. Please update to the latest version (v2.55.5+).
* [Impact Pack v8.0] Starting from "Impact Pack V8.0", the "Impact Subpack" is no longer installed automatically. Therefore, to use the "UltralyticsDetectorProvider", installing the "ComfyUI Impact Subpack" separately through ComfyUI-Manager is required.
* [security] The specific version (8.3.41 to 8.3.42) of the ultralytics package, commonly used in 'Impact Pack' and many YOLO-related custom nodes, has been found to be compromised and has been removed from PyPi. Users with this version of ultralytics installed are advised to check and remove it immediately. https://blog.comfy.org/comfyui-statement-on-the-ultralytics-crypto-miner-situation/


Features/Updates News:
* -


ComfyUI V1 (Closed Beta):
* Introducing ComfyUI V1, a packaged desktop application. https://blog.comfy.org/comfyui-v1-release/
