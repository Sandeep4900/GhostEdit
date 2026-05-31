# 👻 GhostEdit: Client-Side EXIF Scrubber

A privacy-first web application designed to strip hidden metadata (EXIF/GPS data) from images and obscure sensitive details using client-side processing.

## Technical Architecture & Privacy
Standard image sharing often unknowingly passes along exact GPS coordinates, camera types, and timestamp metadata. GhostEdit solves this locally:
Zero-Server Processing: Utilizes the native HTML5 `FileReader` API to load image bytes directly into browser memory. The image never touches a server.
Canvas API Scrubbing: By drawing the image data into an HTML5 `<canvas>` object and re-exporting it via `.toDataURL()`, the application inherently destroys all original EXIF metadata payloads.
Dynamic Image Manipulation: Implements native canvas `ctx.filter` rendering for real-time blurring and exposure balancing to protect visual anonymity.

Core Tech Stack: Vanilla Javascript, DOM Manipulation, HTML5 Canvas, CSS Variables.
