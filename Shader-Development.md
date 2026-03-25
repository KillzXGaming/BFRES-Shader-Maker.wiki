## Shader Extraction

To start developing a shader, you need to extract an existing one to build off of.
While there is a GUI for this in progress, it will be releasing later this year. For now you can use this tool to extract them manually.

- **-i (input bfsha)**
- **-p (program id to extract**

Example `BfresShaderMaker.exe -i ALMaterial.bfsha -p 0`

This will make atleast 4 files.

`options.glsl` This contains all shader option choices.

<img width="773" height="476" alt="image" src="https://github.com/user-attachments/assets/4f6667f8-4092-48cd-8e8d-c70d7df99d0f" />

These work like this. When you have shader code, you want to split code for multiple materials by adding in macros. Here we have the original macros in options.glsl which we can apply to our shader. The options.glsl should be adjusted if needed.

<img width="679" height="321" alt="image" src="https://github.com/user-attachments/assets/8700d1b0-14a8-4735-ad94-fe3780312b78" />

You can also add your own, simply include #define with an //@. Make sure the value is an int or bool.

<img width="806" height="111" alt="image" src="https://github.com/user-attachments/assets/175635db-e20d-4c8c-b83e-b004b926c6db" />

When the shader compiles, those settings will determine what shader code to use. If you code your shader with the original options, you can use the original bfres materials. Note that actual coding requires time reverse engineering the shaders and a good understanding of glsl and shaders.

`variation0.xml`

This contains all the variation option settings used in the program exported.

<img width="1006" height="674" alt="image" src="https://github.com/user-attachments/assets/20109d36-ba1b-4857-a651-1a908a1f94d3" />

You can use these variation xml by themselves in a folder to build a bfsha, or you can recompile from a given bfres or blender xml.

`shader.vert` and `shader.frag`

This is the actual shader code but in decompiled form. Sometimes you can reuse these but it is advised you write your own to replicate the visuals along with the original shader macro/options. **Recompiling these will not always display properly in game due to decompiler quirks!**


<img width="899" height="164" alt="image" src="https://github.com/user-attachments/assets/c5d863fb-fe46-4800-abec-f259ccb545e5" />

## Making it all work



## Supported Games

Feel free to look at the supported game shaders to get an idea how these are implemented.

- MK8 (Turbo Folder)
- SMO (ALMaterial Folder)
- SP3 (in development)
- TOTK (in development)
