# WonderVision

Welcome to **WonderVision** — the official stable release of the WonderVision Android YOLO vision app for real-time object detection using your own custom TFLite (`.tflite`) models.

> ⚠️ **Note:** WonderVision is an independent project. It is not affiliated with or endorsed by Ultralytics or the YOLO project.

## Features

- **Custom Model Import** — Load your own YOLO TFLite (`.tflite`) model files directly on device.
- **Broad Model Support** — Works with any YOLO architecture in FP32, FP16, INT8, and mixed/quantized formats.
- **Seven Model Types** — Detect, Segment, Semantic, Depth, Classify, Pose, and OBB, with automatic model-type detection on import.
- **Hardware Acceleration** — Supports NPU, GPU, and CPU inference across compatible Android mobile devices.
- **Auto-Detection** — Automatically detects supported execution backends, YOLO input resolution, and box format (xyxy vs. cxcywh).
- **Capture & Detect** — Shutter button captures a photo from the live camera and immediately runs detection with boxes and percentages.
- **Performance Modes** — Battery Saver, Balanced, and Performance modes tune NPU/GPU/CPU delegates, thread priority, and frame pacing.
- **Custom Theme Picker** — Light/Dark mode, accent colors, and six Dark Theme styles (Obsidian, OLED, Midnight, Graphite, Pine, and Plum).
- **Auto Updates** — Checks for new releases on startup (and via *Check Updates* in Settings), showing the changelog with in-app APK installation.

## Screenshots

| Preview 1 | Preview 2 | Preview 3 |
| :-------: | :-------: | :-------: |
| ![Preview 1](/images/image_1.jpg) | ![Preview 2](/images/image_2.jpg) | ![Preview 3](/images/image_3.jpg) |

## Installation

1. Go to the [**Releases**](../../releases) page and download `WonderVision-1.0.1.apk`.
2. Open the `.apk` on your Android device.
3. Enable **Install unknown apps** for the app you're installing from:
   - *Settings → Apps → Special access → Install unknown apps → [your browser / file manager] → Allow*
4. Confirm the installation, then open WonderVision.

### Requirements

- Android 8.0 (API 26) or newer
- A `.tflite` YOLO model exported via Ultralytics or a compatible pipeline
- Camera permission (granted automatically via Android's native dialog on launch)

## Usage

1. Copy your `.tflite` model file to your device.
2. Open WonderVision and tap the **upload** button (upward arrow, next to the Settings icon) to import the model.
3. The app auto-detects the model type, input resolution, and available backends (NPU / GPU / CPU).
4. Point the camera at your scene to start detecting, or tap the **shutter** button to capture and detect a still image.
5. Tap the top HUD bar or any area outside the bottom panel to minimize the controls.

## Model Types

| Type | Description |
| --- | --- |
| **Detect** | Object detection with bounding boxes |
| **Segment** | Instance segmentation masks |
| **Semantic** | Per-pixel class segmentation |
| **Depth** | Monocular depth estimation |
| **Classify** | Image classification |
| **Pose** | Keypoint / skeleton estimation |
| **OBB** | Oriented bounding boxes |

## Performance Modes

| Mode | Description |
| --- | --- |
| **Battery Saver** | Lower frame rate and CPU-preferring delegates to save power |
| **Balanced** | Default mix of accuracy and speed |
| **Performance** | Prioritizes NPU/GPU with tuned thread priority and frame pacing to reduce FPS drops |

## Updates

WonderVision checks for new releases on startup and via **Settings → Check Updates**. When a new version is available, a panel shows the changelog, package size, and live download progress, then installs the APK directly through Android's installer.

## Troubleshooting

- **Model won't load:** Verify the file is a valid `.tflite` exported with a supported YOLO head (e.g., `yolo11`, `yolov8`, `yolov6`, `yolov10`).
- **Slow inference:** Try **Performance** mode, or use an INT8/FP16 model.
- **App can't install:** Enable *Install unknown apps* for the app you're installing from.

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

## License

See [`LICENSE.md`](LICENSE.md) for the full Terms and Conditions.

## Acknowledgements

- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) for model training and export
- [TensorFlow Lite](https://www.tensorflow.org/lite) for on-device inference
