# Neptune Edit Studio

Neptune Edit Studio is a local-first video editing application for short-form video. It combines a browser-based timeline with speech-to-text, caption editing, preview, and export.

## What I built

- A Python and FastAPI backend serves project state and coordinates transcription, preview, and render jobs. The editing interface uses JavaScript and Canvas.
- The timeline represents changes as typed edit operations. A proposed operation can be validated against the current project revision before it is applied. Revision checks and a recovery path help protect saved edits.
- The caption workflow uses faster-whisper for speech recognition. Caption timing is tied to the source timeline so it can follow edits such as trims.
- Preview and export use the same timeline-to-source mapping. The export pipeline uses FFmpeg and PyAV for media processing and can fall back to a CPU render path.

## Engineering trade-off

Preview needs to stay responsive while export needs to finish predictably. Keeping time mapping common to both paths lets each use its own presentation implementation while preserving the source range each clip refers to. Video and speech processing run as background jobs so the editor can track their progress and handle cancellation.

The [public Neptune source snapshot](https://github.com/Rohitjangir14/neptune-edit-studio) includes the editor and its core packages. The release starts with an empty workspace. Working media, project records, and model weights are excluded.

## Try the release

The [editor preview and sample clip](https://github.com/Rohitjangir14/neptune-edit-studio#editor-preview) show the released browser editor with a synthetic eight-second video. The sample was imported into a fresh workspace and remained available after reopening the project. The renderer and optional model features require their own runtime checks.
