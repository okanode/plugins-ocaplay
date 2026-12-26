# Godot

Use it for a game that already has `project.godot`, or when the person asks for Godot. Never move a web game to Godot on your own.

Run each command from the game's folder:

- `ocaplay game-plugins run godot check --input '{"frames":120}' --json` runs the main scene without a window. Add `"scene":"scenes/level-1.tscn"` for another one. Run it after every change. `ok` is true only with no errors; each error says the script and line. Fix them all before you say it works.
- `ocaplay game-plugins run godot export --json` makes `build/index.html`, which the person plays in the Jogo tab. Run it once `check` is clean, and again after the last change.
- `ocaplay game-plugins run godot edit` opens the editor for the person. Only when they ask.

Never start Godot any other way: with the plugin off, the person does not want it running.

## A new game

- `project.godot` at the top of the game's folder, with `config/name`, `run/main_scene`, `config/features=PackedStringArray("4.3")` and `renderer/rendering_method="gl_compatibility"`, also for `.mobile`: browsers need it.
- GDScript only. C# games do not export to the web.
- An empty `build/.gdignore`, so Godot does not import its own export.
- Leave `.godot/` alone and out of git. Keep `.uid` and `.import` files.
- In a `.tscn`, every `ExtResource` and `SubResource` id must exist in the same file. For a complex scene, build it in `_ready()`.

## The web export

`export` needs a preset named `Web`. When `export_presets.cfg` has none, add this, with the next free number:

```
[preset.0]

name="Web"
platform="Web"
runnable=true
export_filter="all_resources"
include_filter=""
exclude_filter="build/*"
export_path="build/index.html"

[preset.0.options]

variant/thread_support=false
html/canvas_resize_policy=2
html/focus_canvas_on_start=true
```

If it answers that export templates are missing, ask the person to open Godot and choose Editor > Manage Export Templates > Download and Install. It is a big download, and only they can decide it.
