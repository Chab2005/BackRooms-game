Free PSX style science and military prop samples

Each pack is kept in its own folder. Mesh source files are FBX; textures, per-pack readmes and license notes are included. Several packs also ship separate Unreal collision FBXs under collision/.

Import into Unreal Engine 5.8
1. In Content Browser, open the matching folder under Content/PSX_FreeSamples.
2. Import the FBX files. For files that contain multiple FBX mesh nodes, turn off Combine Meshes to make one Static Mesh asset per node. Enable Import Textures if desired.
3. For AftermathLab, its separate *_collision.fbx files are custom collision meshes. Those are source references; they are not wired to render meshes automatically by this source-file staging step.
4. Set texture filtering to nearest/point and disable mipmaps for the intended PS1 look (some pack readmes may specify settings).

The packs contain separate prop files rather than one full scene. AftermathLab's Bench Clutter Set is an intentionally grouped clutter asset; import its FBX with Combine Meshes off to keep its individual FBX nodes as separate assets when available.

This folder contains source files, not imported .uasset files. Import them in the UE editor to create Content Browser assets.
