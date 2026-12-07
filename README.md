# Athar Al-Zilal — P0 Asset Delivery

P0 production assets for the horror game **أثر الظلال** (Athar Al-Zilal / The Locked Room).

## Releases

- **Full masters (`ATHAR_AL_ZILAL_P0_ASSET_DELIVERY.zip`, ~607 MB)** — the complete P0 package: 484 files, 74 GLBs, 205 WAV masters, 136 textures, HDRI, font, docs, manifest + validation + license register. Use this if you need the masters.
- **Slim runtime (`ATHAR_AL_ZILAL_P0_RUNTIME.zip`)** — same structure, audio converted to OGG and textures compressed for direct ingest into the game. Use this for the build.

## Notes for Claude (ingest)

- WAV masters are production masters; the game ships OGG runtime audio (see the runtime pack).
- Music stems share exact sample counts — do not re-normalise stems individually.
- Watcher model is GATED: concepts/sheets only (S0/S1) until Ahmed approves G1/G2. Do not build S2 yet.
- Voice: BLOCKED by design — no recordings included (see `audio/voice/voice_recording_package.md`).
- Licenses: everything third-party is CC0 1.0 or SIL OFL 1.1 (see `03_LICENSE_REGISTER.md`). No Quaternius files in this delivery.
