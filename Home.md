Welcome to the BFRES-Shader-Maker wiki!

Notes:

- Wii U is very experimental and you must provide gshCompile.exe to compile shaders. 
There are plans to change to cemu shader compiler but had no success in getting basic shaders working, so help for that would be appreciated. Conversion is done in `\ShaderLibrary\WiiU\GSHCompile.cs` which uses glsl to .gsh.
- Games can use any glsl shader, but you want to make them with original attribute, sampler, and uniform block data as the passing of data is hardcoded. The uniform block data often has to be reverse engineered per game but games with gsys engine you can often reuse the same blocks with the shaders I provide (which is used in most Nintendo games).
- To get started on making shaders, please check the [extraction](https://github.com/KillzXGaming/BFRES-Shader-Maker/wiki/Shader-Development) guide here.
- This supports bfsha and bnsh NVN shaders. There are plans for making sharcfb (engine shaders for post effects and passes) and possibly other games/formats.
- When processing a bfres, it will reassign the shader archive/model in materials to the glsl shaders provided. Only one shader model is supported atm but multiple is planned. 

## Tool usage
- **-i (input file)**. Should be the .bfres to recompile or blender .xml to make .bfres
- **-s (folder with glsl shaders)**
- **-o (output file name)** If existing bfres/szs, it will inject keeping original animations/skeleton)
- **-e**  embeds the bfsha into the bfres (used for MK8). Default will save next to the output file.

Optional
- **-w** Sets the tool to use wii u bfres/bfsha. Only supports MK8U bfsha, latest versions (ie BOTW/SP1) is not supported as it is not known how to do gx2 reg data for those versions. Help is wanted for that. 


Example usage:

Recompiles szs with the shader code. User can modify the shader options and skin count as they please in the target .bfres along with raw code in Turbo folder, and the shader will be recompiled. -e makes the bfsha embed into the binary which mk8d uses.

`BfresShaderMaker.exe -i AnimalBoy.szs -s Turbo -o AnimalBoyNew.szs -e`

Makes bfres data from blender xml but injects into an existing szs/bfres. 

`BfresShaderMaker.exe -i AnimalBoy.xml -s Turbo -o AnimalBoy.szs -e`
