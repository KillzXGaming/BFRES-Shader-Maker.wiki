## Shader Binary (Switch)
The Switch uses a Maxwell shader binary for the Nvidia Tegra X1.
I use UAM tool to convert the binaries and have a modified fork which outputs additional info like reflection.

https://github.com/KillzXGaming/uam/tree/nvn

The shader binaries are made into 2 parts. A control shader that provides shader information, then the byte code that stores the raw code. 
A control shader can also store constants (used for the c1 block), assembly info, and other things.

The converter will run the UAM tool (linux/mac binaries not provided yet) and will output both control.bin and program.bin (bytecode) data.
This same conversion can be used for any Switch shader if someone wants to add additional shader formats.

<img width="216" height="136" alt="image" src="https://github.com/user-attachments/assets/798196d0-6723-4c61-8db3-e22e4f342b7e" />

Code based on this is used in `ShaderConvert/UAMShaderCompiler.cs`. `CompileByText()` will compile glsl code and return bytecode, control code, and symbols.

## Bfsha

This is a shader archive format used to store multiple shaders. 



