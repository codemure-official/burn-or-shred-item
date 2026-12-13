# Keepsake

A small journal about keeping things—and letting them go. Open **index.html** directly in a modern browser. No server, installation, CDN, or build step is needed.

## Recording

- Hold any trash button for 600 ms. Release early to cancel.
- **Burn / Shred** selects the next destruction effect.
- **R** restores all five entries; **T** plays a burn, a shred, and a restore.
- **M** toggles synthesized audio. Sound starts off and requires a user gesture.
- Add **?record=1** to hide sound controls and hints and start a take after 1.5 seconds. M still enables sound.
- A focused delete button supports a plain **Enter**, **Delete**, or **Space** press without a timed hold. Arrow keys switch modes.

## Files and implementation

All CSS, application code, shaders, and audio synthesis are inline in `index.html`. `CONFIG` holds the effect timings, rendering limits, colors, strip count, and spring parameters. Local Instrument Serif and DM Sans fonts include their OFL licenses.

`assets/` includes four generated 900 × 1100 photographs and a 1200 × 1200 paper texture. Three photographs are used in the collection; the fourth is supplied as an alternate. The exact built-in image-generation prompts are in `assets/PROMPTS.md`. The optional desk image is replaced by a restrained CSS background.

The JPEGs are also embedded as data URLs in `IMAGE_DATA` so canvas textures remain origin-clean under `file://`, without browser security flags. When replacing a photograph, update both its local JPEG and its corresponding embedded data URL. The same canvas compositor paints both the resting card and its burn/shred texture.

Burn uses WebGL with a Canvas2D fallback. Shred uses bent texture ribbons. Reduced motion uses a short fade and collapse. The animation loop sleeps when idle, pauses when hidden, caps particles, and releases effect textures and contexts after use. Artwork DPR is capped at 2; effect rendering uses 1.25 DPR, and diffuse particles use 1 DPR.

## Verification

Validation was run through `file://` without special browser flags: pointer cancellation, keyboard deletion, both effects, simultaneous deletes, interrupted restores, empty state, auto-demo, resize during destruction, audio activation, reduced motion, and the forced Canvas2D fallback. No console errors were observed.

The final recorded run on Chrome / AMD Radeon 610M at DPR 2 measured a 16.7 ms median frame at both sizes; p95 was 16.8 ms at mobile size and 16.9 ms at desktop size. These are workstation browser measurements, not a claim of validation on a physical phone. Safari/iOS and actual phone recording remain untested.

## Art-direction review

The first pass had an overly smooth, neon-like burn outline, stepped ribbon edges, and an oversized mobile introduction. The final pass replaces these with granular carbon, pinholes and uneven incandescent flecks; continuous ribbon bends; and a tighter mobile composition. The effect reads as singeing paper rather than a flame sticker. It is a crafted demo, not physically simulated combustion or an assertion of an Awwwards-level result.
