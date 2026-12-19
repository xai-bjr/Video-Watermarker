# Bulk Video Watermarker

A Windows-oriented Python desktop utility for bulk video watermarking and short-form video formatting.

## Current repository contents

- `main.py` — desktop application entry point
- `core/` — media-processing logic
- `ui/` — Tkinter interface
- `assets/` — application assets
- `requirements.txt` — Python dependencies
- `setup.bat` — creates a virtual environment and installs dependencies
- `run.bat` — launches the application
- `selfcheck.py` — checks the local project setup
- `build_exe.bat` and `VideoWatermarker.spec` — Windows packaging configuration

## Requirements

- Windows 10 or Windows 11
- Python installed and available on PATH
- FFmpeg and FFprobe binaries for media processing

The repository does not include FFmpeg binaries. Obtain FFmpeg from its official distribution source and place `ffmpeg.exe` and `ffprobe.exe` inside a local `bin/` directory. Keep third-party binary licensing and redistribution requirements in mind.

## Setup

1. Clone the repository:

   ```powershell
   git clone https://github.com/xai-bjr/Video-Watermarker.git
   cd Video-Watermarker
   ```

2. Run the setup script:

   ```powershell
   .\setup.bat
   ```

3. Add `ffmpeg.exe` and `ffprobe.exe` to the local `bin/` directory if they are not already installed.

4. Launch the application:

   ```powershell
   .\run.bat
   ```

5. Optional diagnostics:

   ```powershell
   .\.venv\Scripts\python.exe selfcheck.py
   ```

## Build a Windows executable

After setup and after both FFmpeg binaries are available in `bin/`:

```powershell
.\build_exe.bat
```

The packaging script writes output under `dist/VideoWatermarker/`. Review the output and test it on a clean Windows machine before distributing it. The repository does not currently provide a signed installer.

## Privacy and file handling

Use copies of your source videos when testing. Review the output folder and watermark settings before processing large batches. Do not commit private media, client files, API keys, or personal data to the repository.

## Project status

This repository contains the desktop application's Python source and Windows packaging scripts. Build and runtime behaviour should be verified on the target Windows environment before describing a particular build as production-ready.

## License

See [LICENSE](LICENSE).
