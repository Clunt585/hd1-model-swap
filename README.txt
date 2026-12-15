HD1 MODEL SWAP SCRIPTS (Helldivers 1)
=====================================

Heads up: this isn't a polished Blender plugin. It's the set of Python scripts I used to
put custom armor/outfit models into Helldivers 1. They're messy and partly hardcoded to
my own models, so expect to read and edit them.

REQUIREMENTS
- Helldivers 1 (Steam). The scripts assume the default install:
    C:\Program Files (x86)\Steam\steamapps\common\Helldivers\contents
  If yours is elsewhere, change CONTENTS in find_unit_textures.py and GAME in build.py.
- Python 3.11 with numpy and Pillow. I ran everything with the Python that ships inside
  Blender 4.2 (blender\4.2\python\bin\python.exe). These are plain Python scripts, run
  from a command line, not from inside Blender's UI.
- usd-core (pxr) only for the scripts that read .usd models (usdmodel.py, batman_*, trooper_arms).

THE CORE PIECES (reusable)
- bundlestream.py      read/write HD1 bundle + stream archives
- find_unit_textures.py  file IDs / hashes (murmur64) for units, textures, materials
- unitmesh.py          read and write HD1 .unit meshes
- dds.py, texture.py   DDS texture encode/decode
- body.py, skins.py, rigged.py, poser.py   the stock Helldiver body, skin weights, posing
- helmet.py            fits a model onto the original helmet (OBJ is Y-up, game is Z-up)
- outfit.py            builds a body-armor outfit from a model onto the original body
- make_patch.py, package.py, merge_patches.py, script_patch.py, bundle.py, build.py
                       write the finished .patch files into the game's contents folder
- render.py, studio.py, preview_*.py   quick preview renders so you can check before launching

PER-MODEL EXAMPLES (copy one and change it for your model)
- tusk*.py             FBX model -> helmet + armor
- batman_*.py          USD model -> outfit
- executioner_*.py + garb.py   full outfit with a cape; executioner_rebuild.sh shows the run order:
      python executioner_model.py
      python executioner_body.py
      python make_executioner_pack.py
  NOTE: executioner_body.py borrows helpers from gyro_body.py, which I haven't included
  (it depends on another game's model tools). Use tusk or batman as your starting point,
  or copy the needed functions out of executioner_body.py.

GENERAL PROCESS
1. Export your model as OBJ/FBX/USD, A-pose, roughly the Helldiver's size.
2. Copy the closest example script, point it at your model and textures.
3. Run it to build the unit + textures, then run a preview script and check the render.
4. Run the make_*_pack script to write the patch files into Helldivers\contents.
5. BACK UP the contents folder first. Delete the patch files to uninstall.

Use them however you like; credit is appreciated but not required.
