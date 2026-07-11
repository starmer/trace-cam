# TraceCam

A single-file webpage for tracing: your camera feed fills the screen, and a photo
you pick is overlaid on top with adjustable opacity so you can line things up and trace.

**No hosting, no uploads.** Everything is one `index.html`. The photo is read
directly by your browser from your disk (or clipboard) and never leaves your
machine — there is no server and no network traffic at all.

## Use it

1. Open `index.html` in Chrome, Edge, Firefox, or Safari (double-click the file).
2. Allow camera access when prompted.
3. Click **📷 Load photo** (or drag a photo onto the page, or paste one from the clipboard).
4. Line it up, set the opacity, hit **Lock**, and trace.

## Controls

| Action | How |
| --- | --- |
| Move photo | Drag anywhere on screen (or arrow keys; hold Shift for fine steps) |
| Zoom | Pinch, or scroll wheel (zooms toward the cursor), or `+` / `-` |
| Rotate | Two-finger twist, or Shift + scroll, or `[` / `]` |
| Opacity | Slider in the bottom bar |
| Lock | Freezes the photo so you can't nudge it while tracing |
| Reset | Recenters the photo and resets opacity |

## Notes

- Browsers treat locally opened files (`file://`) as a secure context, which is why
  the camera works without a web server. If your browser refuses camera access,
  serve the folder locally instead: `python3 -m http.server` then open
  `http://localhost:8000`.
- On phones/tablets the rear camera is preferred automatically when available.
