# Aseprite

Use it for pixel art kept in `.aseprite` or `.ase` files. The person draws in Aseprite; you export, and draw or change frames with scripts.

Run each command from the game's folder:

- `ocaplay game-plugins run aseprite sheet --input '{"file":"assets/hero.aseprite"}' --json` writes `assets/hero.aseprite.png` and `assets/hero.aseprite.json`. Run it again after every change to the drawing, and never edit the `.png` by hand.
- `ocaplay game-plugins run aseprite draw --input '{"script":"tools/hero.lua"}' --json` runs a Lua script without a window. The script saves what it makes with `sprite:saveAs("assets/hero.aseprite")`. A script that stops with an error may still answer `ok`, so check that the file is there and open a picture of it.
- `ocaplay game-plugins run aseprite edit --input '{"file":"assets/hero.aseprite"}'` opens a drawing for the person. Only when they ask.

Never start Aseprite any other way: with the plugin off, the person does not want it running.

## In the game

The `.json` has `frames`, in order, each with `frame` (`x`, `y`, `w`, `h`) and `duration` in milliseconds, and `meta.frameTags`, one for each animation, with `name`, `from`, `to` and `direction`. Play each frame for its own `duration`, in the order `direction` says. For frames 0 to 3: `forward` is 0,1,2,3; `reverse` is 3,2,1,0; `pingpong` is 0,1,2,3,2,1; `pingpong_reverse` is 3,2,1,0,1,2; then it starts over. Draw with smoothing off and at whole multiples of the size.

Never write over a drawing the person made: save yours under a new name, or ask first.
