Welcome to the BFRES-Shader-Maker wiki!

Notes:

- Wii U is very experimental and you must provide gshCompile.exe to compile shaders. 
There are plans to change to cemu shader compiler but had no success in getting basic shaders working, so help for that would be appreciated. Conversion is done in `\ShaderLibrary\WiiU\GSHCompile.cs` which uses glsl to .gsh.
- Games can use any glsl shader, but you want to make them with original attribute, sampler, and uniform block data as the passing of data is hardcoded. The uniform block data often has to be reverse engineered per game but games with gsys engine you can often reuse the same blocks with the shaders I provide (which is used in most Nintendo games).
- To get started on making brand new shaders, please check the [extraction](https://github.com/KillzXGaming/BFRES-Shader-Maker/wiki/Shader-Development) guide here.
- This supports bfsha and bnsh NVN shaders. SharcConverter can convert .sharc to source folder, drag/drop that to exe to make sharcfb (extra edits may be needed to make it work with the compiler).
- When processing a bfres, it will reassign the shader archive/model in materials to the glsl shaders provided. Only one shader model is supported atm but multiple is planned. 

## Tool usage
- Add bfres/szs files to bfres folder. "Bfres" for MK8, "BfresSMO" for Super Mario Odyssey. For SMO, it will load all bfres files in the .szs.
- Drag/drop the settings json of the game shader you want to edit. If you just run the exe, Settings.json is used by default.
- To add your own shaders for another game or checking how the glsl works, refer to this [guide](https://github.com/KillzXGaming/BFRES-Shader-Maker/wiki/Shader-Development)

## Json materials
You can extract bfres materials as json by drag/dropping the bfres to the exe. When the tool is ran, it will inject the materials.
Note that they export to "Bfres" folder unless the SMO settings json is in the arguments so you need to copy them to "BfresSMO" for Super Mario Odyssey.

<img width="734" height="497" alt="image" src="https://github.com/user-attachments/assets/50d895ba-fa9b-429b-a96c-f32c67e75e10" />

## Settings

<img width="714" height="876" alt="image" src="https://github.com/user-attachments/assets/26edd09a-a569-4351-b067-e2f497078ef3" />

Settings configures how everything is output.
- ShaderFolder is the folder of glsl shaders.
- BfresFolder is a folder for bfres files to process.
- OutputShaderFolder is where the bfsha is output if not embedded in bfres.
- OutputBfresFolder is where bfres is saved.
- IsEmbeddedBfsha embeds the bfsha to shader (used by MK8)
- IsWiiU toggles Wii U usage (must provide gshCompile.exe).
- ShaderSarc determines to make a sarc .szs (used by SMO)
- Yaz0Level determines compression level for bfres if in .szs format.

Then there are version settings. You can match them based on the extraction guide which makes a settings json for a given bfsha.

Extra settings include
- SharedStageBfsh: The file path of the bfsha to share stage data
- SharedVertexStageProgramIndex: the program index for what vertex shader to share
- SharedPixelStageProgramIndex: the program index for what pixel shader to share

Currently shared shaders are used for Super Mario Odyssey where characters need the original vertex shader to prevent flicker/depth issues.

- OptionOverrides allows the user to add more variants used for each material.
SMO uses this to add a forward and deferred variant shader. The GUI (for costumes, transparency, mario menu model) uses forward, deferred for the rest.


