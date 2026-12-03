# RF² EngineX

EngineX is RiverFlow’s native graphics, simulation and scene-authoring project. **Skywater** is its first game showcase, with a skimmer that travels from Rill Harbour through Abyss Array to Orbital Crown.

**Status as of 3 December 2026.** Engineering preview on Apple Silicon macOS. This page records the EngineX work qualified in the Skywater project. The public RiverFlow packages contain the language and compiler tools. [RiverFlow package choices](START-HERE.md#choose-a-package)

Game Studio is the public home of RF² EngineX and the RF² Studio authoring preview. [Game Studio](https://starkfiber.my/gamestudio)

## From project to playable scene

| Task | Demonstrated workflow |
| --- | --- |
| Create | Studio edits the Harbour sample, saves and reopens its project, and exports a `.rf2scene` bundle. Camera shots support editable keyframes, preview and short draft movie export. |
| Explore | The standalone Scene Viewer opens exported scenes and lets the creator fly a keyboard-and-mouse camera. It reproduced the edited Harbour still and rejected malformed scene bundles in qualification. |
| Play | Skywater 0.8 opens one native Flight Deck for Voyage, The Sixth Light, Breakwater and Grand Tour. **Fly Voyage** starts free flight across Harbour, Abyss and orbit. The in-flight HUD shows heading, speed, altitude or depth, and boost charge. Pause offers keyboard help, sound control, continuation of the current flight and a fresh start. |
| Tune | A native CLI and a local MCP server make the same validated `.rf2fx` effect profiles. The Voyage capture path applies water roughness, sunlight intensity and cloud drift to a fixed route state so the same shot can be compared after an edit. |

The Mac desktop check exercised the Flight Deck, Voyage HUD, pause controls, keyboard help, sound toggle and current-session continuation. Voyage shows moving cloud reflections, the ferry wake, and dive and resurfacing effects driven by water-surface crossings. The Abyss Array backdrop uses the same distant haze colour as the water and seafloor, removing dark horizon bands in the matched replay.

## Skywater 0.8 on the M5 desktop

Desktop tests saved mid-race, quit and relaunched Skywater, and finished Breakwater and all three Grand Tour legs. In The Sixth Light, a relaunch restored the selected waypoint. A second desktop test completed the first survey from a prepared checkpoint and restored survey progress after relaunch. Fixture-seeded native replays exercised both the Broadcast and Archive endings.

Voyage and The Sixth Light use Metal. Breakwater and Grand Tour use the native RF² software renderer. The 0.8 qualification covers gameplay and persistence. GPU race parity and displayed frame pacing remain open for this build.

## How it runs

RiverFlow emits ARM64 code for the native Voyage host, fixed-step flight simulation and effects control. The macOS build uses AppKit for its window and input, Metal for GPU work and presentation, and AVFoundation for playback. The broader graphics compiler has separately demonstrated RF²-authored compute, vertex and fragment stages with deformed meshes, textures and particles. That compiler evidence and the game’s current shader integration describe different builds.

Voyage advances physics at 120 Hz. One input sample drives two simulation ticks in the qualification replay. Captures can be compared at the same flight state, and input replay checks simulation independently of rendering and actual display timing.

The authoring preview validates a 40-byte `.rf2fx` packet before capture. The CLI exposes `effects-schema`, `effects-pack` and `effects-inspect`. Its local MCP tools are `engine_x_effects_schema` and `engine_x_effects_pack`. For the same edit the two interfaces produced byte-identical packets, and the Voyage renderer produced identical frames from them. Voyage requires the packet’s wave-amplitude field to remain at 360 mm so the rendered water follows its simulation surface. [Public RiverFlow MCP setup](START-HERE.md#connect-an-ai-host)

## What the M5 qualification measured

Earlier 1280 × 720, sound-on Voyage trials replayed 3,735 inputs and 7,470 physics ticks through Orbital Crown. Both runs of the same scheduling profile recorded 3,735 actual Metal presentation timestamps and active audio through all three environments. One run measured **60.0002 displayed fps**, with intervals from **16.6663 to 16.6669 ms**. The other measured **59.9681 displayed fps**, with two **33.33 ms** intervals. These measurements predate the Flight Deck and HUD build. The BASTION repeatability gate requires two passing full-route runs of the same build and presentation mode.

The Scene Viewer has its own successful display result. It presented all 600 frames at 60.0002 fps during a Harbour camera flight at 960 × 540. When evaluating a candidate, report the app, viewport, route, sound state and longest displayed interval alongside the average. Keep offscreen GPU completion timings separate from presentation timings.

## Release work

- Complete both Sixth Light endings in continuous desktop playthroughs. Qualify GPU race rendering against the current software renderer.
- Check the same waterways across chase and cockpit views, including steering cues, wake, splash, water shedding and the move into orbit. Use identical flight states when evaluating a rendering edit.
- Rerun matched sound-on flights against the display gate and verify a fresh extraction of the signed build before release.
- Run Studio’s edit, play, export and verification loop on a second independently authored project. Track non-Metal backends under their own runtime and packaging qualifications.

[First RiverFlow application](FIRST-APP.md) · [Native compiler](NATIVE-COMPILER.md) · [RiverFlow target matrix](RF2-EVERYWHERE.md#present-target-matrix)
