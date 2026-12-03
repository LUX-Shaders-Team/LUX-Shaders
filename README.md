<img src="https://github.com/user-attachments/assets/baa74c07-c669-4d25-82f0-01201567808e"
     alt="800"
     width="400">

# About

For Users:<br>
LUX Shaders serves as a Set of Shaders for the [Source Engine](https://developer.valvesoftware.com/wiki/Source), that supersedes existing Shaders in functionality.<br>
<br>
For Developers:<br>
LUX Shaders serves as an improved `materialsystem\`, it is easier to work and significantly faster to compile.<br>
<br>

---
# Target

LUX aims to support the following Source Branches/Mods as best as possible

- Mapbase (1)
- The 'TF2SDK' — Current SDK2013
- Source Filmmaker (2) — Available [via Addon](https://steamcommunity.com/sharedfiles/filedetails/?id=3749980470)
- Team Fortress 2 Classified

<br>
(1) To compile for this, LUX must be installed into its Source Code.<br>
(2) To compile for this, LUX must be installed into another Repository<br>

#### Branches with limited Support

- Alien Swarm (1)
- SDK2013SP (2)
- SDK2013MP (2)

<br>
(1) Not all Features and Shaders have been accounted for.<br>
(2) This Branch has been superseded by the 'TF2SDK', but may still be used due to unsolved Issues with the 'TF2SDK'<br>

#### Unsupported Branches
##### Closed Source Branches
This refers to Branches that LUX cannot support.<br>
Reasons include the lack of a Base-Repository that LUX Source Code can be installed into (a), or questionable legality of any existing Repositories (b).<br>
Examples of this include but are not limited to: Garry's Mod(a), Portal 2(b), Postal 3(b), CS:GO(b)<br>

##### Superseded Source Branches
SDK2006/SDK2007

---
## Features
For more Details, see **[LUX Github Wiki](https://github.com/LUX-Shaders-Team/LUX-Shaders/wiki)**.
<details>
<summary> Total Overhaul of the materialsystem\ Folder </summary>
Implementing LUX is intended to be as easy as possible.<br>
To ensure this, all Changes have been restricted to the `materialsystem\` Folder.<br>
<br>
Using Code from the Orange Box and Alien Swarm,<br>
`materialsystem\shaderlib` has been reimplemented.<br>
On LUX, it has been heavily modified to allow for some of the new Features.<br>
Previously LUX was limited to the `materialsystem\stdshaders` Folder.<br>
Due to the ShaderLib Implementation, it is now restricted to `materialsystem\`<br>

</details>

<details>
<summary> Faster Shader Compiles </summary>

Large Portions of and entire Shaders have been rewritten.<br>
To keep Visuals the same as Stock, often times they are forced to use the same mathematical Functions.<br>
This doesn't mean the Systems and Setups they use couldn't be entirely reevaluated.<br>
<br>
All of the Shaders in **LUX** combined can be compiled in ~15 Minutes, even on dated Hardware.<br>
These are some of the CPU's LUX has been compiled with, in well under 15 Minutes:
* R7-7530u
* AMD Fx8350
* i7-6700k
* i7-5600U

Newer Hardware (R9-5950x), can go down to as low as 3-4 Minutes.<br>
NOTE: With SFM Support came a "ASW" Variant of some Shaders, they were not counted to the total.<br> 
<br>
Various Shaders now have dedicated .bat Scripts.<br>
If a specific Shader is being modified, it will be faster to compile the subset of Shaders instead.<br>
This is an Issue alluded to in the Stock common_ps_fxc2.h<br>
<code>
// This file is here so you can add new utility functions without
// changing common_fxc.h and causing a recompile of the entire universe.
</code>
<br>
In Addition to this, Header Files are now more or less minimalistic.<br>
This avoids the constant parsing of monolithic File Structures, often filled with unused Functions, on every Shader Combo.<br>
There are some Exceptions to this like the LUX EnvMap Header which has a lot of Functions to handle the large Amounts of Features that EnvMaps require for Parity.<br>
If you write new Shaders, splitting Features by Headers and Functions is suggested.<br>

</details>

<details>
<summary> Compatibility with Mapbase </summary>

**LUX** aims to be a viable Replacement for Mapbase Shaders.<br>
Because of this, specific Features have been added to accomodate it.<br>
Some of the Features from Mapbase require modifying Client.dll and/or Compilers.<br>  
If you are planning on using a Feature otherwise only available with Mapbase you will have to port these yourself.<br>
* Parallax Corrected Cubemaps require a custom VBSP.
* Treesway requires a custom Client.dll on SDK2013SP.
* Radial-Fog only controllable via ConVar on SDK2013SP.
<br>
To facilitate LUX working on Mapbase,<br>
every Shader has SDK_ Fallbacks that lead to the LUX_ Variants.<br>

</details>

<details>
<summary> Selective Stock Shader Replacement </summary>

Anyone who has touched the TF2SDK in recent Days,<br>
will have noticed that the VPC Setup isn't exactly great.<br>
Some People had Issues compiling Shaders like Core for ps20b because of new Instructions..<br>
To replace a Shader, it has to be added to the Project in VPC.<br>
This has two major Downsides.<br>
1. Need to regenerate the Solution File, everytime a new Shader is to be replaced.
2. Some Shaders have dependencies in the Files of other Shaders.<br>
This _sometimes_ makes it impossible to be selective.<br>
<br>
**LUX** solves both of these Issues.<br>
It provides a Headerfile with Defines that allow for the selective replacing of Shaders (Among other Things).<br>
By Default all available Shaders are contained in the Project.<br>
Having to mess with the VPC Scripts to add an existing Shader is not necessary.<br>
<br>
**NOTE**:<br>
SDK2013SP does not allow for the replacement of Stock Shaders.<br>
Using Various Methods ( Memory Patches, the Material Passthrough Method ),<br>
the replacement Functionality may be used on SDK2013SP.<br>
Replacing Stock Shaders is optional, all LUX Shaders are using the LUX_ Prefix, Stock Shader Replacement is handled via Fallback Shaders.<br>
The same goes for SDK_ Shaders, they fallback to LUX_ too.<br>

</details>

<details>
<summary> Shadermodel 3.0 only </summary>

To allow for many of the new Features, all of the Shaders now use **Shadermodel 3.0**.  
A Limitation created by this is that Linux on  **Source 2013 Singleplayer** cannot run LUX.<br>
This is a Limitation imposed by Valve's ToGL Implementation, a Translation-Layer that allows using DirectX Shaders on OpenGL.<br>
Support for SM3.0 on ToGL was added in Team Fortress 2, but it never made it's way to SDK2013SP.<br>
* **DXVK** may serve as an alternative here for Linux Users.<br>
* **SM3.0** released in 2004, Valve considered **ps2.0b** low end hardware in **~2008**.<br>
* Three DirectX Versions have released since DX9.<br>
* The Shadercompiler on the TF2SDK doesn't even allow Shaders below ps20b anymore.<br>
Meaning you couldn't add support for DX8 if you wanted to.<br>
<br>
Older hardware that is not capable of running SM3.0 will not be able to use the new Shaders.<br>
There are no Fallbacks for DX8 and DX7 and DX6.<br>
NOTE: If you have an Intel integrated CPU that DOES support SM3.0 but has Issues, run with  -force_vendor_id 0x10DE -force_device_id 0x1180
</details>

<details>
<summary> Documentation on Shaders and Parameters
</summary>

Due to the Development of **LUX**, Articles on the **VDC** such as `$lightwarptexture`, `$detail`, `UnlitTwoTexture` and `$envmapmask`
received massive updates, detailing new information about Caveats and Bugs.<br>
**LUX** Shaders themselves are heavily commented — sometimes more than necessary..<br>
Structural Comments ( Section Separation ) have been added to every Shader to clearly differentiate the different Systems.<br>
Draw Functions have been organised to reflect this Change.<br>
Shaders now follow clear Layouts, which makes it easier to find Things in a Shader and to make new ones by following the already provided Structure of other Shaders.<br>
Instances where whacky Behaviour from Stock-Shaders has to be considered to keep visual consistency, have been commented with "Stock-Consistency".<br>
<br>
On this Repositories Wiki you can find a List of all Shaders and their Parameters.<br>
Porting existing Shaders is not recommended, it is better to refactor them.<br>
If you choose to adapt a Shader to LUX anyways, please reach out if you need Help or share the Things you had to change and how so we can (try to) document this on the Wiki.<br>
<br>
Several Console Commands have been added to help with Documentation.<br>
One of them allows dumping Information about Shaders in the .dll in a markdown ready Format. ( See also the Wiki )<br>
Shaders now list in ( to varying degrees of Detail ) what Geometry they are made to support and what Limitations apply.<br>
<br>
Helper Strings have been added to *all* Parameters.<br>
They are massively more documented compared to their stock Variants.<br>
Texture Parameters detail their Channel-Usages, other Parameters define their Size and Type.<br>
Internal Shader Documentation can be looked at using the in-game Console as well. ( See also the Wiki )<br>

</details>

<details>
<summary> Features previously unavailable to Source 2013 </summary>

Various Features from other Branches have been implemented or recreated.<br>
This includes older Features, such as `$SelfIllumTexture` and `$EnvMapSphere`.<br>
Newer Features like `$PhongAlbedoBoost` (only in CS:GO) have been approximated.<br>
**NOTE**:
Features like `$SSBumpMathFix have been derived from visual research and logical conclusions, using the Games the Features are from as a visual Reference.<br>
( Left 4 Dead 2, CS:GO, Portal 2 .. )<br>
A lot of People helped in this Endeveaour.<br>
by providing Reference Images, testing these Features and comparing to Branches with these Features.<br>
Some even ported entire Maps from Left 4 Dead for their Mod Projects,<br>
Going as far as replicating the common Infected themselves from both L4D1 and L4D2.<br>

</details>

<details>
<summary> Fixing Bugs, Caveats, and missing Combos </summary>

**LUX** addresses *many* of the Issues Stock Shaders are known for.<br>
From straight up missing or broken Features, to whacky stock Behaviour.<br>
There is a lot to cover, so much so that it's not possible to find representative Examples.<br>
<br>
If there is something you want fixed, check if it is first!<br>
**NOTE:** Some fixes may be locked behind certain Material Parameters ( like $PhongNewBehaviour ).<br>
Going through the Parameter List for the Shader is recommended.<br>

</details>

---
## IMPORTANT NOTICE FOR SDK USERS

SM30 Constant Registers don't work in SDK2013 ( old and new ).<br>
We have gotten **multiple** Confirmations that this will get fixed for the TF2SDK (26.01.2026 DMY).<br>
As of right now (21.11.2026 DMY) these Issues are still not addressed.<br>
The last SDK Update ( 18.02.2025 DMY ) is almost **2 Years ago**,<br>
critical Issues like this and others ( Save-Restore ) remain unaddressed.<br>
<br>
Here's what this means in practice.<br>
#### SDK2013SP

SDK2013SP will crash if any Registers above c31 is used at all.<br>
On LUX, that is basically at all times.<br>
To solve this, apply **[this Memory-Patch](https://github.com/Nbc66/source-sdk-2013-ce/commit/e39cceab4fb8199a1ba7927de27069bf8b8f6883)** from SDK2013CE.<br>

#### 'TF2SDK'

The TF2SDK will crash if any Register above c31 is used on UnlitGeneric during launch.<br>
The TF2SDK will crash if any Register above c31 has been used and the game is shutting down.<br>
The TF2SDK may experience incorrectly set Constants above c31 when used.<br>
<br>
To solve this, apply **[this Memory-Patch](https://github.com/Zeldaboy14/Srcbox_2025/commit/4840b49ec89b5a5227ec49324faf5f94cdedb201)** from Srcbox.<br>

---
## Build instructions
Steps for building a **LUX** Shader .dll after installing LUX into a Repositories Source Code.<br>

### Building Shaders

Run `src\materialsystem\stdshaders\!Compile_All.bat` to compile all the Shaders.<br>
This may take upwards of 10 Minutes depending on the Capabilities of your Processor.
Note that this Step is **very** CPU intensive.<br>
<br>
This Step is known to tip over otherwise stable Systems that suffer from insufficient CPU-Cooling or overvoltage ( SoC Voltage ).<br>
If you experience a crash during the Shader-Compile Process, I suggest monitoring your CPU's Core-Temperature first as it's the easiest to rule out.<br>

### SDK2013SP / Mapbase on SDK2013SP

1. LUX uses a heavily modified `cshader.h` that is not compatible with the Perl-generated Include Files that SDK2013SP provides.<br>
Your first Objective will be to install a newer Version of the Shader Compiler.<br>
Grab `ShaderCompile2.exe` and `process_shaders.ps1` from the `src/devtools/bin` Path of this Repository or the original from Valve's SDK2013 Repository.<br>
Install it into the same Location on SDK2013SP.<br> 

2. Open `src\materialsystem\stdshaders\lux_common_defines.h` using a Text Editor.<br>
This File contains shared 'Directives' that are used by the `.fxc` and `c++` Code.<br>
By default, it is set up for the TF2SDK.<br>
Your Objective is to change them so that this actually compiles on SDK2013SP.<br>
Right after the Header, comment the `TF2SDK`'s `#define` and uncomment the `SDK2013SP` one.<br><br>
On SDK2013SP you cannot replace Stock Shaders out of the Box.<br>
Comment all the `#define REPLACE_*` guarded by `#ifndef REPLACE_ALL_SHADERS`<br>
If these Instructions appear unclear — This refers to all Lines from and including Line `57` up to and including Line `100`<br>
If you failed to do this, the Engine will throw an Error on Launch saying that N Shader cannot be replaced.<br>

3. Follow 'Building Shaders'<br>

4. **Regenerate** the Solution File by running `createallprojects.bat` and restart Visual Studio.<br>
NOTE: The Shaders Project is not available in the Solution File created by `creategameprojects.bat`<br>
You may create your own .bat or modify the existing one to add it<br>
For the Purposes of these Instructions we will use the `Everything.sln` that contains the Shader Project out of the Box.<br>

5. Follow 'IMPORTANT NOTICE FOR SDK USERS' if you haven't yet<br>

6. Build the Shader Project or the whole Solution<br>
It does not matter whether you use the Result of the `episodic` or `hl2` Project, as the Shaders do not change between the two.<br>

### TF2SDK / Mapbase on TF2SDK

1. Follow 'Building Shaders'<br>
2. **Regenerate** the Solution File by running `createallprojects.bat` and restart Visual Studio.<br>
3. Follow 'IMPORTANT NOTICE FOR SDK USERS' if you haven't yet<br>
4. Build the Shader Project or the whole Solution<br>

### Alien Swarm

**NOTE: These Instructions are incomplete and will not compile currently**

1. Open `src\materialsystem\stdshaders\lux_common_defines.h` using a Text Editor.<br>
This File contains shared 'Directives' that are used by the `.fxc` and `c++` Code.<br>
By default, it is set up for the TF2SDK.<br>
Your Objective is to change them so that this actually compiles on the Alien Swarm SDK.<br>
Right after the Header, comment the `TF2SDK`'s `#define` and uncomment the `ASWSDK` one.<br><br>

2. Follow 'Building Shaders'<br>

3. **Regenerate** the Solution File by running `creategameprojects2013.bat` and restart Visual Studio.<br>

4. Build the Shader Project or the whole Solution<br> 

### Source Filmmaker

To compile LUX for Source Filmmaker, it's `materialsystem/` Folder must be installed into [this Repository](https://github.com/WhiteRedDragons/sfm_pbr_additions)<br>
This may become a dedicated Repository under `LUX-Shaders-Team` in the Future.<br>
<br>
After installing LUX..<br>

1. Open `src\materialsystem\stdshaders\lux_common_defines.h` using a Text Editor.<br>
This File contains shared 'Directives' that are used by the `.fxc` and `c++` Code.<br>
By default, it is set up for the TF2SDK.<br>
Your Objective is to change them so that this actually compiles for Source Filmmaker.<br>
Right after the Header, comment the `TF2SDK`'s `#define` and uncomment the `SFM_COMPATIBILITY` one.<br>
2. Edit `ShadersBuildDirectories.bat` in `materialsystem/stdshaders/`.<br>
Change the `targetdir` to `..\..\..\game\usermod\shaders`<br>
Change the `GAME_DIR` to `..\..\..\game\usermod`<br>

3. Follow 'Building Shaders'<br>
4. Open `sfm_pbr.sln`<br>
5. Right click the Project in the Solution Explorer ( there is only one )
and navigate to `Properties`<br>
I  suggest changing the Name of the .dll while you are it.<br>
6. For both the Release and Debug `Configuration:`, set the `Output Directory` ( full Path including Drive Letter ) for the .dll.<br>
I suggest `src/game/usermod/`<br>
7. Compile the Solution

8. To use the resulting .dll File you require the Addon Loader and Shader Loader.<br>
Navigate to these from the [LUX Addon](https://steamcommunity.com/sharedfiles/filedetails/?id=3749980470) and follow their respective Instructions.<br>
9. Place the compiled .dll File in `SourceFilmmaker\game\workshop\addons\`
10. Create a `shader_*.vdf` next to the .dll and fill out this Information within it.<br>
```
"Plugin"
{
     "file" "addons/shader_*.dll"
}
```
11. Place the `.vcs` Files from `game\usermod\shaders\fxc\` in `SourceFilmmaker\game\workshop\shaders\fxc\`<br>

---
## Technical
For developing with **LUX** either as a Programmer, Artist or both see also:<br>
 - **[LUX Shader Wiki](https://github.com/LUX-Shaders-Team/LUX-Shaders/wiki)**<br>
 - **[LUX replaced Shaders Table](https://github.com/LUX-Shaders-Team/LUX-Shaders/wiki#replaced-shaders)**<br>
 - **[Debugging Shaders](https://github.com/LUX-Shaders-Team/LUX-Shaders/wiki/DebuggingMethods)**<br>
 - **[Writing new Shaders on LUX](https://github.com/LUX-Shaders-Team/LUX-Shaders/wiki/WritingShadersOnLux)**<br>

## Additional Resources
* Vanilla `vbsp.exe` does not recognize custom Shaders.<br>
This causes `vrad.exe` to not compile Lightmaps for custom Shaders.<br> This is fixed in Forks like **[Mapbase](https://github.com/mapbase-source/source-sdk-2013)**. 
* For Parallax corrected Cubemaps, `vbsp.exe` must be modified.<br>
See **[Parallax corrected Cubemaps](https://github.com/mapbase-source/source-sdk-2013/commit/cba218f7c2c17965eb53f2a2c0b847d4c43db4c2)** changes for VBSP from Mapbase.
 - **[Creating Shaders in the Source SDK 2013](https://developer.valvesoftware.com/wiki/Source_SDK_2013:_Shader_Authoring)**
 - **[LUX Valve Developer Wiki Page](https://developer.valvesoftware.com/wiki/LUX)**

## Contact
* Join the **[LUX Discord Server](https://discord.gg/cGv8GGSkpc)**

## Legal
Any Game or Modification that incorporates **LUX** or any Portion of its Codebase is required to include and redistribute the **`thirdpartylegalnotice.txt`** File.

---
## Contributing
Thank you for your interest in **LUX**!<br>
LUX is open to Contributions via the Pull-Request System.<br>
By submitting a Pull-Request, you agree to comply with the **[SOURCE 1 SDK LICENSE](LICENSE)**.<br>
Before making *any* Contribution, read the **[License Section](###license)**.<br>

Proposed Contributions that violate the Terms of the **[SOURCE 1 SDK LICENSE](LICENSE)** or the **[STEAM SUBSCRIBER AGREEMENT](https://store.steampowered.com/subscriber_agreement)** will *not* be accepted.<br>
This includes, but is not limited to:
- Using leaked Code.<br>
- Unauthorized use of Code.<br>
- Reverse-engineered Code.<br>

If your Contribution includes third-party Code, you **must** provide Attribution in accordance with that Code's License.<br>
If possible the use of third-party Code should be avoided altogether.<br>

---
## Credits  
Contributors refers to all Individuals or Entities that have submitted Code, Documentation, or other Materials to the **LUX** Project, during its Creation, either directly or indirectly.<br>
Each Contributors work is provided under the same License Terms as the **LUX** Project itself.<br>
Contributors are not legally liable or responsible for any Consequences, Damages, or Issues arising from the use, modification, or distribution of the **LUX** Codebase.<br>
Some **LUX** Contributors have chosen to remain anonymous; They are not listed below.<br>
If your contribution to the Project is not listed below, don't hesitate to get in contact.<br>

### Major Contributors
 - **[ShiroDkxtro2](https://github.com/WhiteRedDragons)**: Creator of **LUX**.
 - **[Trico Everfire](https://github.com/Trico-Everfire)**: Tools, Research.
 - **[Unusuario2](https://github.com/Unusuario2)** : GitHub README, Wiki, Shader Descriptions, and the ConCommand GitHub Wiki Dumper.   
 - **[Azzy]()**: C++ Contributions.
 - **[InevitablyDivinity](https://github.com/InevitablyDivinity/)**: C++ Contributions, Linux Testing and general Source Engine-related Support.
 - **[Kerim 'Nbc66' Čamdžić](https://github.com/Nbc66)**: C++ Contributions, Github Setup.
 - **[Zeldaboy14](https://github.com/Zeldaboy14)**: Tester on **SDK2013SP** and **SDK2013MP** and **TF2SDK**.
 - **[Fortress Connected](https://store.steampowered.com/app/3561600/Fortress_Connected/)**: Testing Maps from various Source Branches.
 - **[Team Fortress 2 Classified](https://store.steampowered.com/app/3545060/Team_Fortress_2_Classified/)**: Critical Role in Testing.

 ### Minor Contributors
 - **MrFunreal**: Provided their Infected Shader Documentation and Suggestions for **LUX** ($BlendModulateTransparency, $FlipNormal for the Refract Shader).
 - **MrKleiner**: Tools & Research.
 - **Krispy**: Tester on SDK2013MP before the TF2SDK.
 - **[Jay]**: Tester.
 - **URAKOLOUY5 ( Den Urakolouy )**: Tester.
 - **Dana Cief**: Materials used in Testing.
 - **.HAL9000.**: $SSBump + $Detail References from Portal 2
 - **Polydot**: Tester.
 - **Hexadot**: Tester.

---
### Third Party Code  
**LUX** uses Third-Party-Code, those are listed below.<br>
For more Details see **`thirdpartylegalnotices.txt`**  
 - **[Mapbase](https://github.com/mapbase-source/source-sdk-2013)**
 - **[Alien Swarm: Reactive Drop]([(https://github.com/ReactiveDrop/reactivedrop_public_src))**

---
## License

The **LUX** Codebase is licensed under the **[SOURCE 1 SDK LICENSE](LICENSE)**, which can be found in the LICENSE File at the root of this Repository.<br>
Proper Attribution must be included when using or redistributing any Part of the Codebase.<br>
The required Attribution is provided in **`thirdpartylegalnotices.txt`**, any additional Credits are always appreciated.

---

