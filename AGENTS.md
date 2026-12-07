# AGENTS.md

## Project overview

VIVA Reference System contains the CAD designs and Python utilities for a wearable stereo video-oculography eye tracker. The main application captures synchronized camera images, guides camera/mirror calibration, and includes pupil and gaze-processing code.

## Repository layout

- `frames/`: 3D-printable STL hardware designs.
- `tool/main.py`: application entry point.
- `tool/app/app.py`: Tkinter application shell and main update loop.
- `tool/app/ui_capture.py`, `tool/app/camera.py`: camera configuration, streaming, recording, and stimulus synchronization.
- `tool/app/data_structures.py`: shared enums, dataclasses, camera/preset definitions, and calibration result types.
- `tool/app/ui_calibration.py`, `tool/app/calibration_utils.py`, `tool/app/stereo_calib_opencv.py`, `tool/app/pair_images.py`: calibration workflow and geometry.
- `tool/app/detect_pupil_ellseg.py`, `tool/app/EllSeg/`: PyTorch/EllSeg pupil segmentation and bundled model weights.
- `tool/app/eye_crop_and_glint.py`: large standalone CLI for eye cropping, glint/pupil processing, and related experiments.
- `tool/app/viva_*.py`, `tool/app/pure.py`, `tool/app/swirski.py`: additional segmentation and gaze-estimation algorithms.

The Gaze Estimation tab exists in the shell, but its controller is currently disabled in `app.py`; most of `ui_gaze_estimation.py` is commented out.

## Setup and run

Python 3.12 is required. The code uses Python 3.12 `type` aliases and will not parse under older interpreters.

Run the application from `tool/`, not the repository root, so `app.*` imports and relative output paths resolve as expected:

```bash
cd tool
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

The first startup may be slow. Camera URLs or USB serial names, adapter IP, and output paths are configured in the GUI. The root README's `python app.py` instruction is stale; use `tool/main.py`.

## Data and calibration conventions

- `CameraIndex` values `ro`, `ri`, `lo`, `li`, and `sc` identify cameras and are also on-disk folder names. Preserve these identifiers across capture, calibration, and gaze code.
- Capture and calibration presets are centralized in `CAPTURE_PRESET_CONFIGS`. When adding a preset, also update the relevant `PRESET_ORDER`, dependencies, labels, and workflow documentation.
- Recordings and calibration data belong under ignored `recordings/` or `data/` directories. Do not commit captured datasets or generated calibration results.
- Calibration steps write results beneath their preset folder in `cal/`, using `.pkl` and `.json` files. Only load pickle files from trusted sources.
- Calibration transforms use 4x4 matrices and are transformed into the common world coordinate system defined by the right camera pair. Preserve documented matrix direction, array shapes, and millimeter/pixel units.

## Coding conventions

- Follow the existing Python style: dataclasses and enums for state/results, NumPy and OpenCV for image/geometry operations, and Tkinter/`ttk` for UI.
- Use absolute `app.*` imports in the main application.
- Existing UI code uses names such as `UIApp...State`, `cb_...` callbacks, `sv_...` Tkinter variables, and `ui_...` widgets. Match these conventions in nearby code.
- Keep camera I/O and long-running processing off the Tkinter update loop. Preserve thread/process termination events, queue backpressure, and native subprocess cleanup.
- Avoid unrelated reformatting, especially in `eye_crop_and_glint.py` and the bundled EllSeg implementation. Keep changes scoped to the requested behavior.
- Preserve the bundled EllSeg weights and platform-specific `libuvc_wrapper` binaries unless a task explicitly replaces them.

## Validation

No automated test suite, formatter, linter, or type-checker configuration is present. GitLab CI currently provides SAST and secret detection, not application tests.

With Python 3.12 available, run a syntax check from `tool/`:

```bash
python3.12 -m compileall -q main.py app
```

Manually exercise the affected GUI workflow for functional changes. Camera capture requires physical hardware or suitable recorded fixtures; calibration changes should be checked against real calibration images and their reprojection results.

## Platform constraints

USB capture uses bundled `libuvc` executables for Windows and macOS. `camera.py` currently raises an unsupported-OS error when imported on Linux. Do not claim an end-to-end GUI or camera verification without a supported platform, display, and the required hardware.
