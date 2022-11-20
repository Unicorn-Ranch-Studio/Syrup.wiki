Here lies the art bible we artists wield to be contributing members of this game...

### Art Direction
Prioritize saturation of color over definition of texture

Trash should convey dismay and unnaturalness through:
* Dark colorizations, featuring cool colors, especially violet
* Jagged shaping, to contrast the “natural” shapings
* Some trash should feature slightly emissive materials for added effect

Plants should convey comfort and naturalness through:
* Light + Bright colorizations, featuring warmer, fall colors (yellow-brown leaves, green-brown grasses)
* Round shaping

Expect some, yet little shine on the models.
Texture the models flat for now, after post-processing, retexturing will occur

### Concept Art

1. Front and side view of prop/character/foliage
2. Clean enough to be traceable in the 3d program 
3. All views for the ortho concept much line up with proportions semi-perfectly 
4. Concepts of a character with a backpack or larger accessory will need an ortho view without the accessory, an example of how the accessory will be worn on the character, and the accessory itself will need its own front and side concept 

### User Interface

1. Art must be centered on image 
2. Loseless file format (png, tga)
3. Must be named based on UI (ex: journal forward button / menu credit button / general empty button) 
4. No extra space around drawing 
5. Transparent background
6. In power of two

### 3D Models

1. Imported as .obj if going into another program before unreal 
2. Import as .fbx when going into unreal 
3. No n-gons 
4. Max of 4k polygons per mesh
5. Model as exact in-game size, when imported should be the correct scale
6. Scale reference: Syrup is 60cm tall and the sides of the tiles are also 60cm long.
7. Must be Z up
8. Models should be manifold unless there is a special circumstance 
9. Pivot must be at the bottom middle or corner of mesh

### Textures and Materials

1. Each part should be properly named (including: basecolor, normal, roughness, metallic, etc) when imported 
2. The blueprint of that same texture/material will share the same name (ex: T_featurename_LightGreenGrass -> BP_featurename_LightGreenGrass)

### Importing into UE4

User Interface 
* Disable mipmaps 
* UI compression settings

General 
* Must follow naming conventions 
* Need to be submitted in the correct subfolder

### Naming conventions

* See [developer's guide](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/Developer's-Guide#naming-conventions)
* For textures: Normal -> N_featurename_texturename 
* Basecolor: BC 
* Metallic: MT
* Roughness: R
* Height: H
* Diffuse: DF
* Specular: SP
* Glossiness: G
* User Interface: HUD_featurename_name




