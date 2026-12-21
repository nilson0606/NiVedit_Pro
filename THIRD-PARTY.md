# Third-party components

| Component | Use | License |
| --- | --- | --- |
| [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) | Bundled MP4 muxing | [MIT](licenses/mp4-muxer.txt) |
| [webm-muxer](https://github.com/Vanilagy/webm-muxer) | Bundled WebM muxing | [MIT](licenses/webm-muxer.txt) |
| [MP4Box.js](https://github.com/gpac/mp4box.js) | Bundled MP4/MOV demuxing | [BSD 3-Clause](licenses/mp4box.txt) |
| [OpenCC](https://github.com/BYVoid/OpenCC) | Embedded conversion dictionary data, adapted for browser use in `48_s2t.js` | [Apache 2.0](licenses/OpenCC.txt) |
| [Transformers.js](https://github.com/huggingface/transformers.js) | Downloaded AI subtitle runtime | [Apache 2.0](licenses/transformers.js.txt) |

The bundled libraries retain the v9.1 editor versions. This publication does not upgrade dependencies. Downloaded models and runtime dependencies have their own upstream license terms.

## Background music (current v2 library; archived v3 and v4)

The original NiVedit arrangements are rendered with **GeneralUser GS v2.0.3** by S. Christian Collins. Its [license](licenses/GeneralUser-GS.txt) permits music production; the original full terms and provenance notes are also included with the MP3 download. The SoundFont itself is not delivered to the browser.

Production tools: [TinySoundFont / tinysoundfont](https://github.com/nwhitehead/tinysoundfont-pybind) (MIT), NumPy, and ffmpeg. These tools are not bundled into the editor. SoundFont source, pinned commit and checksum are recorded under nivedit-src/tools/music-v2-notices/.

The additional **Cheerful example music** track is the original project audio, explicitly authorized by the user on 2026-09-17. It is preserved byte-for-byte and is separate from the 60 GeneralUser GS arrangements in the current library (40 v2 everyday cues + 20 relaxed & breezy diverse-instrument cues). See example-provenance.json in the music download.

**Happy & joyful (tracks 61–80, file names ending in `_claude`)** are original compositions and arrangements made by Claude (Anthropic) for NiVedit_Pro in December 2026. No sample library or SoundFont is used: every instrument is synthesized in code by nivedit-src/tools/music_happy20_claude/ (NumPy, SciPy and ffmpeg at build time; none of them is bundled into the editor). They are distributed under the same terms as the rest of this project. Files written by Claude carry a C2PA Content Credentials manifest in the MP3 ID3 tag identifying them as AI-generated.


**Polished & lush (tracks 81–90, file names ending in `_claude`)** are original compositions, arrangements and mixes made by Claude (Anthropic) for NiVedit_Pro in December 2026. They are rendered with the same **GeneralUser GS v2.0.3** SoundFont (same license and pinned checksum as the v2 library) through tinysoundfont 0.3.7, then mixed in NumPy (EQ, stereo width, algorithmic reverb, delay, compression, limiting) and encoded with ffmpeg. Source: nivedit-src/tools/music_polish10_claude/. None of these tools is bundled into the editor.

Tracks 91–100 in the same category were made the same way by Claude (Anthropic) in December 2026, with the same SoundFont and toolchain. Source: nivedit-src/tools/music_polish_set2_claude/.

## Polished motion overlays (polish-001 – polish-006)

The six animated WebP overlays in the "精緻動畫 · 6" pack are original procedural animations drawn by Claude (Anthropic) with Pillow and NumPy in December 2026 (nivedit-src/tools/effects_polish_claude/). Text in the "訂閱", "下三分標題條" and "GO!" overlays is rendered from **Noto Sans TC** (SIL Open Font License 1.1) into the image pixels only; no font file is distributed with the editor.

## Optional video compatibility converter (v12.5)

The unmodified UMD JavaScript and WebAssembly from **@ffmpeg/core 0.12.10** are loaded on demand in a separate Worker. This single-thread core is licensed **GPL-2.0-or-later**, not the MIT license of the wrapper package. Full license and corresponding release source/build archives are provided alongside the binary payload at [video-compat/README.html](video-compat/README.html). Hashes and exact upstream release commit are recorded in its manifest and source index. Individual library notices remain in the source archives.

The file-compatible base64 wrapper does not change core bytes; tools/unpack_compat_core.py recovers and verifies the original JS/WASM. The application invokes the core through a local worker message interface. User media is never uploaded for conversion.

## Built-in 20 Pro showcase projects & raw sample media (V4.0+)

The 20 showcase project files (`範例專案/01_*.nvproj` – `20_*.nvproj`), their derived offline JS bundles (`example-project/example-*.js`, `nivedit-src/example-assets/example-*.js`), and the raw sample media under `範例專案/原始素材/` consist of three asset types:

1. **Sample videos & images (`ex1_*` – `ex20_*`, 20 MP4 + 20 PNG)**: Original synthetic / AI-generated visuals created specifically for NiVedit Pro and encoded locally with FFmpeg / Pillow. No third-party stock footage or stock photography is redistributed.
2. **Embedded background music (20 MP3 tracks)**: Reused directly from the built-in NiVedit v2 background music library (`background-music/`), rendered with **GeneralUser GS v2.0.3** by S. Christian Collins under [licenses/GeneralUser-GS.txt](licenses/GeneralUser-GS.txt).
3. **Embedded animated overlays (20 GIF files, `effects-001` – `effects-020`)**: Reused directly from the built-in NiVedit animation-effects library (`animation-effects/`), procedurally generated for this project.

## Polished showcase project (2026-12)

The eleven `example-project/example-polish-*.js` files package the editable 3-minute project **精緻範例**, built by nivedit-src/tools/build_polish_showcase.py. It reuses 18 example videos from the 20 projects above, the six polished WebP overlays and six tracks from the 精緻悅耳 category (91, 83, 81, 84, 92, 88); the embedded copies match those files byte for byte.

## Three-minute Pro practice project (V4.2)

The nine `example-project/example-3min-*.js` files package the editable project **把一天還給自己**. The project reuses 13 video files, one image, five music cues and two animated overlays from the 20 projects above. The embedded copies match the corresponding project media byte for byte.

The separate Mandarin narration track `旁白_把一天還給自己.mp3` was synthesized for the course with the Microsoft `zh-TW-HsiaoChenNeural` voice using edge-tts. The editor includes the rendered recording. It does not bundle the voice model or the synthesis service.

*Updated 2026-12-17.*
