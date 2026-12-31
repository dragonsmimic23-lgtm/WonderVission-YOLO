# WonderVision

Welcome to **WonderVision** — an unofficial Android YOLO vision app for real-time object detection using your own custom TFLite (`.tflite`) models.

## Features

- **Custom Model Import** — Load your own YOLO TFLite (`.tflite`) model files directly on device.
- **Broad Model Support** — Works with any YOLO architecture in FP32, FP16, INT8, and mixed/quantized formats.
- **Hardware Acceleration** — Supports NPU, GPU, and CPU inference across compatible Android mobile devices.
- **Auto-Detection** — Automatically detects supported execution backends and YOLO input resolution.
- **Custom Theme Picker** — Personalize the app appearance right inside the interface.

## Screenshots

| Preview 1 | Preview 2 | Preview 3 |
| :-------: | :-------: | :-------: |
| ![Preview 1](screenshots/preview1.png) | ![Preview 2](screenshots/preview2.png) | ![Preview 3](screenshots/preview3.png) |

## Installation

1. Go to the [**Releases**](../../releases) page and download `WonderVision-1.0.0.apk`.
2. Open the `.apk` on your Android device.
3. Enable **Install unknown apps** for the app you're installing from:
   - *Settings → Apps → Special access → Install unknown apps → [your browser / file manager] → Allow*
4. Confirm the installation, then open WonderVision.

### Requirements

- Android 8.0 (API 26) or newer
- A `.tflite` YOLO model exported via Ultralytics or a compatible pipeline

## Usage

1. Copy your `.tflite` model file to your device.
2. Open WonderVision and import the model.
3. The app auto-detects the input resolution and available backends (NPU / GPU / CPU).
4. Point the camera at your scene to start detecting.

## Notes

- WonderVision is **unofficial** and is not affiliated with or endorsed by Ultralytics or the YOLO project.
- Backend availability (NPU / GPU / CPU) depends on your device's chipset and installed TensorFlow Lite delegates.
