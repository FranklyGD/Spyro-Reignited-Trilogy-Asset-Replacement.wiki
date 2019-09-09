* 3ds Max 2019 PSK Importer ([Download Here](https://www.gildor.org/projects/unactorx))
    - Settings
        - Default (You don't need to change anything)
* 3ds Max 2019 FBX Exporter
    - Settings
        - Default (You don't need to change anything)
* Mesh/Armature [Blender] (Only Root Object)
    - Position: Origin (0.0 XYZ)
    - Scale: Unscaled (1.0 XYZ)
    - Rotation: 90.0 X, 0.0 Y, 0.0 Z
* Blender FBX Exporter (Rename the armature to `Armature`)
    - Main
        - Scale: 0.01
        - Only Armature and Mesh
        - !Experimental! Apply Transform: Enabled
    - Geometry
        - Apply Modifiers: Enabled
        - Smoothing: Face
        - Tangent Space: Enabled
* Unreal FBX Importer
    - Mesh
        - Skeletal Mesh: Enabled
        - Import Mesh: Enabled
        - Normal Import Method: Normals and Tangents
    - Transform
        - Import Uniform Scale: 1.0
    - Miscellaneous
        - Convert Scene: Enabled
        - Force Front XAxis: Disabled
        - Convert Scene Unit: Disabled
    - Material
        - Import Materials: Enabled
        - Import Textures: Enabled

If there are settings that don't seem to really affect the output, please let us know and we will update it.