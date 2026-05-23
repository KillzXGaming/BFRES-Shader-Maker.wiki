## Shader Extraction

To start developing a shader, you need to extract an existing one to build off of.
While there is a GUI for this in progress, it will be releasing later this year. For now you can use this tool to extract them manually.

Drag/drop a .bfsha to the exe and it will output extracted contents to "Extracted/ShaderName/" .
It outputs the following:
- alRenderMaterialSettings.json : Settings json which can be used as a base to convert shaders. It has version info.
- alRenderMaterial_samplers.txt : A list of samplers and their locations.
- alRenderMaterial_attributes.txt : A list of attribute inputs and their locations.
- alRenderMaterial_options.txt : A list of option macros.
- alRenderMaterial_blocks.txt : A list of uniform blocks. The user must full in with proper uniforms based on reverse engineered code. You only need to fill in the blocks you need for rendering. If the game uses gsys, you may be able to reuse my existing gsys uniforms from Turbo (MK8) shaders.

## Supported Games

Feel free to look at the supported game shaders to get an idea how these are implemented.

- MK8 (Turbo Folder)
- SMO (ALMaterial Folder)
- SP3 (in development)
- TOTK (in development)
