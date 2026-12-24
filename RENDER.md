# Blind beggar short (bc008): final render on Linux

**Status:** the full film has NOT been rendered with the new people, and these Linux scripts have NOT been run on Linux yet (only syntax-checked on the Mac). Start with `check`, then `test`.

| | |
|---|---|
| Tool | **Blender 5.2.4 LTS**, engine EEVEE (`BLENDER_EEVEE`, ray tracing on). Not a Remotion project |
| Other tools | bash, ffmpeg, ffprobe (Ubuntu packages). `setup.sh` installs everything |
| Scene file | `work/blender/bc008_new.blend` |
| Composition name | none (Remotion only). Blender scene `Scene`, camera `CAM` |
| Size | 1080 x 1920 (vertical) |
| Frame rate | 30 fps |
| Length | 1608 frames (1 to 1608) = 53.6 seconds |
| Sound | `work/voice/mix.wav`: finished voice + effects mix. Use it as it is. No music |
| Output | `out/bc008_final.mp4`, H.264 CRF 16, AAC 256k |

## Commands (Ubuntu 22.04 or 24.04, Intel/AMD 64-bit)
```
cat bc008-blind-beggar.tar.gz.part-* > bc008-blind-beggar.tar.gz    # only if it was downloaded in parts
tar -xzf bc008-blind-beggar.tar.gz && cd bc008-blind-beggar
./setup.sh           # Blender 5.2.4 into ./tools, ffmpeg, Mesa
./render.sh check    # every file against SHA256SUMS (run before the first render)
./render.sh test     # 2 real frames at full quality; prints how many hours the whole film needs HERE
./render.sh all      # THE FINAL RENDER: check, glasses pictures, all frames, final mp4
```
Run `all` inside `tmux` or `nohup`. It can be stopped and started again: finished pictures are kept.

What one batch of final frames really runs:
```
tools/blender/blender -b work/blender/bc008_new.blend --gpu-backend opengl -P overlap.py -P work/vast/worker.py -- <out> 0 <frame,frame,...>
```
(`SAMPLES=16 PCT=100`; without a graphics card also `LIBGL_ALWAYS_SOFTWARE=1`.)

## Must be done before the frames
The beggar's glasses reflect the street. 41 of the 105 pictures are ready in `work/refl` (`r_0067` to `r_0107`); **64 are missing (`r_0108` to `r_0171`)**. `all` makes them first, or run `./render.sh refl`. Frames 71 to 169 are wrong without them.

## Graphics card (important)
- EEVEE is a graphics-card renderer. With 4 cores and no card, Mesa (`llvmpipe`) has to imitate one on the processor. It may refuse to start, and if it works it is **very slow**.
- 1452 of the 1608 frames need three renders each (sharp, blurred street, cast mask) for the approved tracking blur, so the film is about 4500 renders.
- `test` gives the real time. Do not promise a finish time before it.
- If OpenGL fails: `BACKEND=vulkan ./render.sh test`, or `xvfb-run -a ./render.sh test`.
- One NVIDIA RTX card is the practical choice: earlier films of this type took 6 to 23 minutes on one RTX 5090. With a card use `BACKEND=vulkan`.
- Several machines can share the film: `./render.sh frames 1 400` on one, `frames 401 800` on the next, and so on (copy the finished `work/refl` to all of them first). Put all `f*.jpg` in one `out/frames`, then `./render.sh finish`.
- Faster draft, NOT the final: `OUT=$PWD/draft PCT=50 SAMPLES=8 ./render.sh frames`.

## Memory (15 GB)
Run one Blender only. Textures are 1.6 GB before the graphics copies; real use on Linux is not measured. If it runs out, use `BATCH=5`.

## Paths and Mac-only things
- Nothing has to change for the render. All 104 scene textures are packed in the .blend; the ten outside picture sequences are relative (`//../cards/...`, `//../refl/...`). Keep the `work` folder layout. The sign font is Blender's built-in one: no font files are needed.
- Old `/Users/ismail/...` texture paths still written in the .blend are not used, because the pictures are packed.
- `newcast/lowmem.py` had a Mac-only memory call; this copy also works on Linux.
- Only for REPAINTING the people (not needed: all 3517 pictures are in `work/cards`): `npm i @napi-rs/canvas@1.2.1` in `source/our-characters`, then set `OUR_CHARACTERS` to that folder. `eyes.cjs` and `paint_all.sh` use Mac paths.
- `source/package.json` and `package-lock.json` are the main editor's files, for reference. The render does not use them.

## Do not change
Never save over the .blend. Always load `overlap.py`: without it, overlapping people cut each other with a straight line. Keep the approved script, movement, camera and sound.

## Look at these when it is finished
New people were seen only in stills and one 2-second clip, never in the whole film: check cards for blank or pink pictures, the glasses at frames 67 to 171, the bullet ride (18 to 59), people passing close to each other, and the wink at the end.

## Not in this bundle
The separate effect recordings and the first scene-building scripts (they are on a drive that is not connected; only the finished mix and the finished scene are here), and old renders.
