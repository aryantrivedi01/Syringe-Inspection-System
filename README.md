# Vision-Based Syringe Inspection System

**Real-time syringe needle quality inspection on a Raspberry Pi 5 — detecting defects, measuring bevel taper angle, and checking surface unevenness, entirely on CPU with no GPU.**

![Python](https://img.shields.io/badge/Python-OpenCV-blue?logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8n-Ultralytics-purple)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-5-C51A4A?logo=raspberrypi&logoColor=white)
![No GPU](https://img.shields.io/badge/Inference-CPU%20Only-orange)

> Built as part of a 4-member college team project. My primary contributions: the YOLOv8n detection pipeline, the bevel angle (taper) measurement logic, and the live inspection GUI integration.

---

## Overview

This system inspects syringe needles in real time using a Raspberry Pi 5 and camera module, combining three complementary vision techniques into a single pass/fail decision:

1. **YOLOv8n** detects the needle and classifies it as `good` or `defect`.
2. **Canny edge detection + probabilistic Hough Line Transform** measures the needle's bevel (taper) angle directly from the live camera feed.
3. **Template matching** checks the needle surface against a bank of reference images to catch unevenness that object detection alone might miss.

The entire pipeline runs on the Pi's CPU — no GPU, no external inference server — using YOLOv8n specifically for its speed/accuracy tradeoff at this scale.

---

## Architecture

```
┌──────────────────┐
│  Pi Camera (Picamera2) │
└─────────┬──────────────┘
          │  live frame, on REFRESH button press
          ▼
┌──────────────────────────┐
│  YOLOv8n Detection          │
│  → bounding box + label       │
│    (good / defect)             │
└─────────┬──────────────────┘
          │  crop region around detected needle
          ▼
┌──────────────────────────┐      ┌────────────────────────┐
│  Bevel Angle Measurement    │      │  Template Matching        │
│  Canny edges → Hough        │      │  cv2.matchTemplate         │
│  Lines (band near tip)        │      │  vs. reference templates    │
│  → median angle over 7          │      │  → PASS / FAIL               │
│    consecutive frames            │      └───────────┬────────────┘
└─────────┬──────────────────┘                          │
          │                                              │
          └──────────────────┬───────────────────────────┘
                              ▼
                  ┌────────────────────────┐
                  │  Combined Result           │
                  │  PASS only if template       │
                  │  match passes; overlaid on     │
                  │  live OpenCV feed                │
                  └────────────────────────┘
```

**Inspection flow:**
1. The live camera feed is displayed in an OpenCV window with a custom-drawn **REFRESH** button (mouse-callback based — no separate GUI toolkit).
2. On button press, the current frame is run through YOLOv8n. If a needle is detected, its bounding box and `good`/`defect` label are drawn and persist on screen.
3. **Bevel angle measurement:** a padded region around the detected needle is captured across **7 consecutive frames**. For each, Canny edge detection finds the needle tip, a horizontal band near the tip is searched via `HoughLinesP` for line segments, and each line's deviation from vertical (90°) is computed. Deviations between 3–25° are kept as candidate bevel measurements; the **median across all 7 frames** is reported as the final taper angle, filtering out single-frame noise.
4. **Unevenness check:** the frame is compared against a bank of reference template images using OpenCV's normalized cross-correlation template matching (`cv2.matchTemplate`). If any template matches above the threshold, the surface is classified as `PASS`.
5. The final result is `PASS` only if the unevenness check passes; detection label, taper angle, unevenness result, and overall PASS/FAIL are all overlaid directly on the live feed.

---

## Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Object Detection | YOLOv8n (Ultralytics) | Detects the needle and classifies good vs. defective |
| Bevel Angle Measurement | OpenCV — Canny + `HoughLinesP` | Measures needle tip taper angle from edge geometry |
| Surface Inspection | OpenCV — Template Matching | Flags surface unevenness against reference templates |
| Camera Interface | Picamera2 | Captures live frames from the Pi Camera Module |
| UI | OpenCV (`cv2.imshow` + mouse callbacks) | Live feed display and interactive REFRESH control, with no separate GUI framework |
| Hardware | Raspberry Pi 5 | Runs the entire pipeline on-device, CPU-only |

---

## Key Technical Decisions

- **YOLOv8n over larger YOLO variants** — The "nano" variant was chosen specifically to run inference fast enough on a Raspberry Pi 5's CPU with no GPU acceleration, trading a small amount of accuracy for the inference speed needed in a real-time, on-device inspection loop.
- **Median-of-7-frames for bevel angle, not a single reading** — A single frame's edge detection can be noisy (motion blur, lighting flicker, partial occlusion). Sampling 7 consecutive frames and taking the median of valid readings makes the taper measurement robust to single-frame outliers without needing heavier temporal filtering.
- **Restricting the Hough search to a band near the needle tip** — Rather than searching the whole frame for lines, edge detection is restricted to a horizontal band starting at the detected tip (`tip_y` to `tip_y + 30% of frame height`). This avoids picking up irrelevant edges elsewhere in the frame and focuses compute on the region that actually determines the bevel geometry.
- **Combining detection + geometric measurement + template matching, rather than relying on YOLO alone** — Object detection alone can tell you a needle looks "defective" or "good" in a general sense, but can't precisely quantify the bevel angle or catch subtle surface unevenness patterns that don't look like a distinct "object." Layering a geometric measurement (Hough-based angle) and an appearance-based check (template matching) on top of detection gives a more complete quality signal than any single method alone.
- **Custom OpenCV UI over a separate GUI framework** — Since the inspection logic and live camera feed were already being rendered through OpenCV, building the button/overlay UI directly in OpenCV (rather than adding Tkinter or another GUI library) kept the whole pipeline — camera capture, inference, and display — in one dependency-light loop suited to running directly on the Pi.

---

## Performance

| Metric | Result |
|---|---|
| mAP | 98.4% |
| Inference time | 5.8ms / image |
| Hardware | Raspberry Pi 5 (CPU only, no GPU) |

Training results (YOLOv8n on the custom needle dataset):

| Precision-Recall Curve | Confusion Matrix | Training Results |
|---|---|---|
| ![PR Curve](training_results/PR_curve.png) | ![Confusion Matrix](training_results/confusion_matrix.png) | ![Results](training_results/results.png) |

---

## Sample Output

| |
|---|
| ![Sample](GUI.png) |

---

## Prerequisites

- Raspberry Pi 5 with Camera Module (via `picamera2`)
- Python 3.9+

---

## How to Run

1. **Clone the repository onto your Raspberry Pi**
   ```bash
   git clone https://github.com/aryantrivedi01/syringe-inspection-system.git
   cd syringe-inspection-system
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the inspection system**
   ```bash
   python main.py
   ```
   This opens a live camera feed window. Position a needle in frame and click the **REFRESH** button (bottom of the window) to run detection, taper measurement, and unevenness check. Press `q` to quit.

---

## Repository Contents

- `main.py` — the full integrated inspection pipeline (detection, bevel angle measurement, template matching, and UI).
- `models/best.pt` — trained YOLOv8n weights.
- `templates/` — reference images used for unevenness template matching.
- `training_results/` — YOLOv8n training evaluation plots (PR curve, confusion matrix, training curves).
- `sample_results/` — example frames captured during live inspection.
