# The Oiled Man (code name: orang-minyak)

First-person PS1-style horror game in Godot 4.5.1 about Orang Minyak, the oily man of Malaysian folklore.
Built to learn game-dev fundamentals, and meant to grow from a tiny demo into a full game.
Demo target: IGDA Malaysia chapter hangout at Passion Republic, 10 Dec 2026.

Premise: a Malay kampung at the edge of an oil palm estate, at night. The power is out.
Find 3 fuses for the generator and get the lights back on before Orang Minyak reaches you.
Keep him a stalker/intruder; leave the folklore's sexual-predation element out.

Decided: modern-day era · keep 320x240 for now · Malay voices recorded by the user and friends ·
Windows builds shared on itch.io.
Open: Orang Minyak's rule (user is researching the folklore first) · story and game design (later).
Language: voice/audio in Malay, on-screen text in English, all text through Godot's translation system.

- Engine: `C:\Users\Zarin Yusri\Downloads\Godot_v4.5.1-stable_win64.exe\Godot_v4.5.1-stable_win64.exe`
  (call the main exe; the `_console` wrapper fails because the folder name ends in `.exe`).
- Renderer: Forward+ (since 0.1.3), for modern lighting (volumetric fog, shadows) on PS1-style models.
  No web build any more; the GitHub Pages link is frozen at 0.1.2.
- Look: low-poly models and low-res textures, modern lighting. Rendered at 320x240 and scaled up
  (`display/window/stretch/mode="viewport"`); may move to 640x480 once the lighting is in.
- Build: export the "Windows Desktop" preset to `build/windows/TheOiledMan.exe` (one file, data embedded).
  Keep `build/.gdignore` so the editor doesn't import build output.
- GitHub CLI: portable copy at `tools/gh/x/bin/gh.exe` (git-ignored), signed in as muhammadzahrin.
  Git's credential helper points at that path; after moving the folder, run `gh auth setup-git` again.

## Versions

- Version lives in `project.godot` as `application/config/version`; the HUD shows it bottom-right.
- Middle number up when a new step goes live (0.2.0 → 0.3.0), last number for fixes (0.3.0 → 0.3.1).
  Stay below 1.0.0 until people play it for real.
- Bump on the branch before merging, then tag the merge on main as vX.Y.Z and push the tag.

## Steps

Done: 0.1.0 walk around · 0.1.1 web export · 0.1.2 renamed to The Oiled Man / orang-minyak ·
0.1.3 Forward+ renderer, Windows build (fog density retuned 0.08 → 0.04: Forward+ fog is thicker).

Core (a finished, story-telling game):
- 0.2.0 kampung at night: oil palms in rows (`tree.tscn` → `palm.tscn`, `forest.gd` → `estate.gd`),
  laterite ground, 1-2 modern kampung houses, darkness + torch
- 0.3.0 fuses for the generator at the balai raya · localization set-up (tr() keys, English CSV)
- 0.4.0 Orang Minyak: glossy black figure, gleams in the torch beam
- 0.5.0 sound (crickets, frogs, wet footsteps, dripping) + escape: lights come back on
- 0.6.0 dialogue box + one NPC villager (typewriter text, a choice, a flag)
- 0.7.0 intro cutscene (AnimationPlayer, Mixamo animations)

Should have:
- 0.8.0 menus and settings · 0.9.0 saving and loading

Nice to have (0.10.0 onwards, order flexible; "0.10.0" is a version, not 0.1.0):
- 0.10.0 own mocap with PoseCap (needs Blender 4.2+; SMPL-X licence is non-commercial)
- 0.11.0 deeper sound design (music that reacts to danger)
- 0.12.0 Orang Minyak pathfinding (only if he gets stuck on trees)
- 0.13.0 shaders: oil sheen for Orang Minyak, beyond the built-in PS1 look
