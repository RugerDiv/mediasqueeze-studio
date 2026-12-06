# MediaSqueeze maintenance prompt

Maintain this browser-only FFmpeg WebAssembly audio and video tool.

- Inspect the current FFmpeg command construction and UI state before changing a media operation.
- Keep media processing in the browser; do not add uploads, embedded credentials, or remote file storage.
- Keep input/output formats, MIME types, extensions, and stream-copy versus re-encode behavior consistent.
- Document lossy quality trade-offs, browser memory/CPU limits, and the initial WebAssembly download.
- Test changed operations with small representative media files and verify downloaded outputs play.
- Report changed files, behavior, and checks performed.
