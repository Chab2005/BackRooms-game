PSX Cold War Lab: Free Sample  (version 1.0.1)
==============================================

8 low-poly, PS1-style pieces from "PSX Cold War Lab: Machines & Props", one from each of 8 categories.
The full pack (132 pieces in 13 categories, including a modular kit of walls, floors, ceilings and doors,
.blend files, a manifest with every size and hinge, and a free PSX effect for three.js and Godot 4):
https://semayt.itch.io/psx-cold-war-lab

Version 1.0.1: the FBX files now come in standing with a clean root (rotation 0,0,0, scale 1) and no import
option to tick; invisible zero-area triangles were removed. Tested in Unity 6.3 LTS (URP) and Godot 4.7.2
(Forward+); Unreal not tested yet.

Pieces
------
  Machines/ComputerCore        glowing tube and screens
  Furniture/Safe               door (hinge on the left, opens to -100 deg) and a spinning combination dial
  Medical/SurgicalLamp         arm swivels around the column; lamp head tilts -40 to +40 deg; the lamp glows
  Lab/Centrifuge               domed lid, hinge at the back, opens to -100 deg
  Comms/ReelToReel             two tape reels that spin on their hubs; glows
  Workshop/ToolChest           5 drawers that slide out 0.36 m to the front
  Security/AlarmSiren          rotating beacon; glows; wall piece (suggested height of its bottom: 2.20 m)
  Containers/Drum200LHazard    200 L drum with hazard markings

Folder layout
-------------
<Category>/<Name>/<Name>.glb          glTF binary, textures embedded
<Category>/<Name>/<Name>.fbx          FBX 7.4, textures referenced from textures/
<Category>/<Name>/<Name>.obj + .mtl   Wavefront OBJ, textures referenced from textures/
<Category>/<Name>/textures/           PNG, 256 px or smaller
<Category>/<Name>/collision/          <Name>_Unreal.fbx (UCX_ box) and <Name>_Godot.glb (-convcolonly box)

Scale, axes and pivots
----------------------
- Real-world scale, 1 unit = 1 metre.
- GLB, OBJ and FBX: +Y up, the front of each piece faces +Z. The FBX root comes in with rotation (0,0,0) and
  scale 1, no import option to tick. Unity: leave "Bake Axis Conversion" OFF (the default); with it on, Unity
  turns the piece 180 degrees.
- Pivot: on the floor at the centre of the footprint. The AlarmSiren is a wall piece: its pivot is on the wall
  plane (the back of the piece), centred left-right, at its bottom.
- Moving parts are separate child objects named <Name>_<Part>, with the origin on the hinge / axis.
  In glTF/Three.js axes: doors turn about +Y, the centrifuge lid about +X, drawers slide along +Z.

Textures
--------
- Made for POINT / NEAREST filtering (the GLB files already ask for it). Unity: Filter Mode = Point.
  Godot 4: Default Texture Filter = Nearest. Unreal: Filter = Nearest, no mipmaps.
- Glowing parts use a material ending in "_Glow": the same texture is the base colour and the emission
  (glTF emissiveTexture; map_Ke in the .mtl).
- The wobbly-vertex / dithered "PSX" look seen in the screenshots is a shader effect, not part of the models.

License: see LICENSE.txt (free for personal and commercial projects; do not resell or share the files as assets).
