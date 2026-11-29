# Silence Cutter — Local Video Processing Application

## Problem

Long pauses make recorded videos harder to watch, but finding and removing silence manually in a full video editor is repetitive. Silence Cutter was created as a focused tool that detects configurable periods of silence, removes them while preserving the order of the remaining content, and leaves the original video untouched.

The project began as a Python/CustomTkinter desktop application. That implementation proved the processing idea, but its interface was basic and closely coupled to the desktop GUI, making it difficult to share the workflow with a web interface.

## Solution

Silence Cutter evolved into a React/Vite workflow backed by a local Python/Flask bridge. The bridge runs the shared Python processing service in a worker process, exposes job status and cancellation, and keeps the media-processing rules out of the UI.

The processing pipeline is:

```text
FFprobe validates the input
    ↓
FFmpeg detects silence intervals
    ↓
Python builds the intervals to keep
    ↓
One FFmpeg filter graph trims, retimestamps, and concatenates video/audio
    ↓
The final MP4 is validated against the expected duration
```

The React interface supports video selection, metadata review, adjustable silence duration and dB threshold, progress/status polling, cancellation, and result actions. The exporter creates a separate H.264/AAC MP4 with a timestamped name; it does not modify the source file.

The bridge also supports a bounded public Render demo. Public jobs use temporary per-job storage, one active job at a time, upload and duration limits, a 1080p resolution guard, and temporary retention before cleanup. A small `pywebview` desktop-shell prototype reuses the React interface and Flask bridge; the original Tkinter GUI remains in the repository as a fallback.

## Outcome

The core local processing workflow, React/Vite interface, and Flask bridge are implemented. The application handles successful exports as well as no-audio inputs, no matching silence, overly aggressive settings, cancellation, processing failures, and output-timing warnings.

The repository documents a macOS end-to-end check of the `pywebview` desktop-shell prototype and a working Render portfolio deployment. The current desktop workflow is source-based and development-oriented: no installable macOS, Windows, or Linux package is produced, and FFmpeg/FFprobe are expected to be available in the runtime environment rather than bundled by the application.

At inspection, the repository's automated checks passed 30 Python tests, and `npm run build` completed successfully. The test coverage includes bridge validation, silence parsing, retained-interval construction, filter-graph generation, cancellation-related states, and output-duration verification.

Links: [source repository](https://github.com/shawwnn/silence-cutter) · [portfolio demo](https://silence-cutter-portfolio.onrender.com/)

## Tradeoffs

- React was chosen for the intended product interface because it provides a reusable, responsive workflow for both web and desktop-shell contexts. The tradeoff is that desktop use requires the Flask bridge and a wrapper, while the simpler Tkinter implementation remains as legacy fallback code.
- Local processing keeps ordinary user videos on the computer and avoids cloud storage, but users must install the Python dependencies and FFmpeg/FFprobe. The public demo adds upload, retention, resource, and resolution limits to keep hosted processing bounded.
- A single FFmpeg filter graph improves boundary and timestamp control compared with separate segment exports, but it requires re-encoding the retained content rather than relying on simpler stream-copy operations.
- Installers and FFmpeg bundling were deferred until distribution is required. This keeps the current workflow easier to inspect and develop, but it is less convenient for nontechnical users.
- The public MVP intentionally supports one active job and temporary retention. This keeps the deployment small, but it is not a queueing or multi-user production architecture.
