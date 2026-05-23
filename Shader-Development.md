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

## Creation example

For this example, I will be making a basic shader. First make a folder for the shader.

<img width="182" height="232" alt="image" src="https://github.com/user-attachments/assets/8c114530-ff74-43bb-aaad-a355ea03cbb5" />

Inside make 3 txt files and name them like:

<img width="196" height="113" alt="image" src="https://github.com/user-attachments/assets/72c317fe-3f9c-4a77-aca9-d0ccf01f91a1" />

The naming can be whatever, but make sure the extensions are:
- .vert for vertex shader
- .frag for fragment shader
- .geom for geometry shader
- .comp for compute shader

You will need to copy the alRenderMaterial_options txt values along with the alRenderMaterial_blocks txt data.

For this sample, I will make up a simple example:

```glsl //-----------------------------------
//Static Options
//-----------------------------------
#define enable_albedo_texture false //@

//-----------------------------------
//Dynamic Options
//-----------------------------------
#define skin_weight_count 0 //@ branch="dynamic" choices="0 1 2 3 4"

layout(std140, binding = 0)  uniform cContext //@ id="cContext" size="128"
{
  vec4 data[4096];
}context;

layout(std140, binding = 1)  uniform cMaterial //@ id="cMaterial"
{
  vec4 data[4096];
}material;
```

The options determine what part of the code is compiled for the shader. Dynamic options are often set by the game at runtime, often the vertex skin count (the max amount of weights per vertex).

The actual uniform data you need to figure out on your own, but I plan to make some guide for viewing existing shaders to figure things out later.
You only need to define what values are important for rendering. 

```glsl

layout(std140, binding = 0)  uniform cContext //@ id="cContext" size="128"
{
    mat3x4 cView;
    mat4 cViewProj;
    mat4 cProj;
}context;

layout(std140, binding = 1)  uniform cMaterial //@ id="cMaterial"
{
  vec4 albedo_color;
}material;

```

Next setup your vertex and fragment shaders. We need to paste in alRenderMaterial_attributes.txt data to Vertex.vert. Optionally you can add in some samplers in alRenderMaterial_samplers if your vertex may shader uses any.
Make sure you include our shared glsl with ```#include "Shared.glsl"```

```glsl
#version 450 core

#include "Shared.glsl"

layout (location = 0) in vec3 vPosition; //@ id="_p0"
layout (location = 1) in vec3 vNormal; //@ id="_n0"
layout (location = 2) in vec4 vTangent; //@ id="_t0"
layout (location = 4) in vec4 vBoneWeight; //@ id="_w0"
layout (location = 6) in ivec4 vBoneIndices; //@ id="_i0"
layout (location = 8) in vec2 vTexCoords0; //@ id="_u0"
layout (location = 9) in vec2 vTexCoords1;//@ id="_u1"
layout (location = 10) in vec2 vTexCoords2;//@ id="_u2"
layout (location = 12) in vec4 vColor; //@ id="_c0"

layout (location = 0) out vec3 fNormals;
layout (location = 1) out vec2 fTexCoords;

void main()
{
    gl_Position = vec4(vPosition.xyz, 1.0) * context.cViewProj;
    fNormals = vNormal;
    fTexCoords = vTexCoords0;
}
```

For Pixel.frag, make sure you have alRenderMaterial_samplers.

```glsl
#version 450 core

#include "UniformBlocks.glsl"

layout (binding = 0) uniform sampler2D cAlbedoTexture; //@ id="_a0"

layout (location = 0) in vec3 fNormals;
layout (location = 1) in vec2 fTexCoords;

layout (location = 0) out vec4 fFragColor;

void main()
{
        vec4 albedo = material.albedo_color;
        if (enable_albedo_texture) // If a material option has enable_albedo_texture set to 1, this will enable
              albedo *= texture(cAlbedoTexture, fTexCoords);

        vec3 lightDir = vec3(-0.3, -0.2, -1);
        float half_lambert = dot(fNormals.xyz, lightDir) * 0.5 + 0.5;

        // Apply to the frag color output.
        fFragColor.rgb = albedo.rgb * half_lambert;
        fFragColor.a = albedo.a
}

```

Shaders are for the most part fairly standard. A few important notes:
- Version use #version 450 core
- You must define what binding/location an input/output/sampler/block uses.
- //@ is used for meta data when building the bfsha. This keeps things like the IDs (used for the game to push the data), original sizes, default values, etc.


## Supported Games

Feel free to look at the supported game shaders to get an idea how these are implemented.

- MK8 (Turbo Folder)
- SMO (ALMaterial Folder)
- SP3 (in development)
- TOTK (in development)
