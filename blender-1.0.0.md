# Blender

Use it to make 3D models for the game, or to turn a `.blend`, `.fbx` or `.obj` file into one the game loads.

Run each command from the game's folder:

- `ocaplay game-plugins run blender script --input '{"script":"tools/barrel.py"}' --json` runs a Blender script in an empty scene and writes what it made to `models/barrel.glb`.
- `ocaplay game-plugins run blender bring --input '{"file":"art/hero.blend"}' --json` writes `models/hero.glb`. The file must be inside the game's folder: copy one from elsewhere first, together with its images and its `.mtl`.

Both replace the `.glb` that has the same name, and nothing else in the game. `ok` is true only with no errors. The end of `output` says how many triangles the model has and the names of its animations.

Never start Blender any other way: with the plugin off, the person does not want it running.

## The script

- Build the object with `bpy`, in meters, standing on Z = 0, with colored materials. Never export: the command does it.
- The scene starts empty, with no camera, no light and nothing selected.
- Keep it light for a browser: a few hundred triangles for a small object, a few thousand for the hero.

Look at the model in the running game before you say it is done.
