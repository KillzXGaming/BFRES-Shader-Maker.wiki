Extracting a shader can be used for referencing how the shader should be replicated.

Drag/drop a .bfsha to the exe and it will output extracted contents to "Extracted/ShaderName/" .
It outputs the following:
- alRenderMaterialSettings.json : Settings json which can be used as a base to convert shaders. It has version info.
- alRenderMaterial_samplers.txt : A list of samplers and their locations.
- alRenderMaterial_attributes.txt : A list of attribute inputs and their locations.
- alRenderMaterial_options.txt : A list of option macros.
- alRenderMaterial_blocks.txt : A list of uniform blocks. The user must full in with proper uniforms based on reverse engineered code. You only need to fill in the blocks you need for rendering. If the game uses gsys, you may be able to reuse my existing gsys uniforms from Turbo (MK8) shaders.

Look at the existing shaders providied such as the "Turbo" folder (MK8) to see how the glsl is all setup and working.
More samples and an easier setup is planned.