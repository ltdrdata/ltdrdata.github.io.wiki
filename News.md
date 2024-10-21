<B>Keywords:scaled fp8, ComfyUI V1 (test), latent operation, v0.2.3</B>

ComfyUI v0.2.3 Release
* https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.2.3
* torch.compile node (TorchCompileModel)
* Add an optional VAE input to the ControlNetApplyAdvanced node and deprecate the other controlnet nodes.
* Support AliMama SD3 and Flux inpaint controlnets (ControlNetInpaintingAliMamaApply).
* Add CFG++ to DPM++ 2S Ancestral
* add laplace scheduler
* Add dpmpp_2m_cfg_pp sampler
* Add a LoraSave node to save a lora from a ModelMergeSubtract and/or CLIPMergeSubtract output.
* ...and bunch of updates...

Feature/Update News:
* [scaled fp8] Support for scaled fp8 diffusion model has been added. (It shows better results compared to the existing fp8.)
  https://huggingface.co/comfyanonymous/flux_dev_scaled_fp8_test/tree/main  
* [ComfyUI V1 (test)] A test version of ComfyUI V1 (Electron) has been released. https://drip-art.notion.site/V1-Electron-User-Testing-Guide-1146d73d365080a49058e8d629772f0a
  * As it is a test version, it may not be stable, so please be cautious.
* [latent operation] LatentApplyOperation, LatentApplyOperationCFG, and LatentOperationTonemapReinhard nodes have been added.

Issue News:
* -
