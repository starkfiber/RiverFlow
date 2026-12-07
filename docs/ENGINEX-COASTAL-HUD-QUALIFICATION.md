# Native coastal HUD qualification

The isolated Skywater host consumes RiverFlow for coastal route phase, progress, waypoint selection, range, turn direction and terrain-clearance classification. The Windows host presents those values and supplies a bounded heightfield sample. It rejects clearance samples outside the verified raster because the generic heightfield sampler clamps at its edges. The local flight route and artwork remain candidates.

Two automated 1080p flights on the RX 6600 XT each completed 960 ticks with coastal material, wave, foliage, reflection and cloud settings enabled. The runs returned 59.40 FPS each. Their p95 values were 17.68 and 17.70 ms, with maxima of 19.20 and 18.51 ms. The native simulation fingerprint matched between runs and matched the earlier route witness. These results qualify this replay configuration, with interactive content and the production launcher outside its scope.

The separate compiler repair queue accepted five RF² policies spanning race penalties, rescue-checkpoint state, flight-medium hysteresis, wet-limestone roughness, and cosmetic eligibility. Including rejected attempts and the retry passes, the batch used an estimated USD 0.00538056 at peak rates, approximately 929 accepted builds per dollar for the measured sample. These functions passed isolated native probes and a full host compile. Gameplay and material call sites for these five policies remain future integration work.

[GameStudio MCP repair evidence](ENGINEX-GAMESTUDIO-MCP-REPAIR.md)
