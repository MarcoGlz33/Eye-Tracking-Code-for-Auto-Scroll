# Eye-Tracking Auto-Scroll for PDFs

A lightweight Python prototype using **OpenCV** and **PyAutoGUI** to scroll through documents hands-free via webcam eye tracking.

## How It Works

1. **Detection:** Uses OpenCV Haar Cascades to locate your face and eye region in real time.
2. **Gaze Estimation:** Applies histogram equalization and Otsu thresholding to segment the sclera from the iris, dividing the eye box into horizontal thirds to compute a left-to-right white-pixel ratio.
3. **Scroll Control:** Smooths the gaze ratio over a 5-frame rolling window and triggers `pyautogui.scroll()` up or down when the ratio crosses preset thresholds (`>= 1.2` or `<= 0.8`).

## Limitations (Early Prototype)

* **Horizontal Gaze Mapping:** The eye region is sliced vertically (left/center/right), meaning side-to-side eye glances trigger vertical page scrolling.
* **Hardcoded Thresholds:** The `calibrate()` step acts as a ready check before tracking starts rather than dynamically offsetting the `1.2` / `0.8` scroll thresholds.
* **Lighting Sensitivity:** Because it relies on Haar Cascades and Otsu thresholding, consistent front lighting improves tracking stability.

Press c to start tracking and q to quit.

## Usage

```bash
pip install opencv-python numpy pyautogui
python EyeTrackerForPDFs
