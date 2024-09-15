<B>Keywords:Long CLIP, FLUX Inpaint CNet, TorchCompileModel, v0.2.2</B>

ComfyUI v0.2.2 Release
* https://github.com/comfyanonymous/ComfyUI/releases/tag/v0.2.2
* Mistoline Flux controlnet support
* pytorch 2.4.1+cu124 (portable)
* Make live preview size a configurable launch argument (--preview-size)

Feature/Update News:
* [Long CLIP] Long CLIP L support for SDXL, SD3 and Flux. (NOTE: Use the CLIPLoader)
* [FLUX Inpaint CNet] Support AliMama SD3 and Flux inpaint controlnets.
* [TorchCompileModel] A 'TorchCompileModel' node has been added that can improve performance. When the model or resolution is changed, a one-time, very long preparation time in KSampler is required.

Issue News:
* -
