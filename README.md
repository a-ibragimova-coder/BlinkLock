# BlinkLock - Day 04 Starter

A computer vision-based screen locking system that uses eye blink detection to lock and unlock your computer screen. This is a starter project for learning computer vision concepts with OpenCV and MediaPipe.

## Description

BlinkLock monitors your webcam feed to detect facial landmarks and calculate the Eye Aspect Ratio (EAR) to determine when your eyes are closed (blinking). By detecting a specific pattern of rapid blinks (3 blinks within 2.5 seconds by default), the program locks the screen with a dark overlay. Press 'u' to unlock.

This project demonstrates:
- Real-time computer vision processing
- Facial landmark detection with MediaPipe
- Eye Aspect Ratio (EAR) calculation for blink detection
- State machine implementation
- Debouncing techniques (similar to embedded systems)
- Threshold tuning and timing configuration

## Requirements

- Python 3.7+
- Webcam (built-in or external)
- Libraries:
  - OpenCV (`opencv-python`)
  - MediaPipe (`mediapipe`)

## Installation

1. Install Python dependencies:
   ```bash
   pip install opencv-python mediapipe
   ```

2. Ensure your webcam is accessible and not in use by other applications.

## Usage

Run the script:
```bash
python day04_starter.py
```

### Controls
- **Blink 3 times rapidly**: Lock the screen
- **Press 'u'**: Unlock the screen when locked
- **Press 'q'**: Quit the program

### Configuration

The script includes several configurable parameters that you can tune:

- `EAR_THRESHOLD`: Eye Aspect Ratio threshold for detecting closed eyes (default: 0.23)
- `BLINK_TIME_WINDOW`: Time window in seconds to detect 3 blinks (default: 2.5)
- `BLINKS_TO_LOCK`: Number of blinks required to lock (default: 3)
- `MIN_BLINK_DURATION`: Minimum frames eye must be closed to count as blink (debounce, default: 2)

Adjust these values in the code to fine-tune the sensitivity and behavior.

## How It Works

1. **Face Detection**: Uses MediaPipe FaceMesh to detect facial landmarks in real-time from webcam feed.

2. **Eye Aspect Ratio (EAR)**: Calculates EAR for both eyes by measuring the ratio of vertical eye opening to horizontal eye width.

3. **Blink Detection**: When EAR drops below the threshold, the eye is considered closed. A debounce mechanism ensures only sustained closures count as blinks.

4. **State Machine**: Implements a simple state machine with three states:
   - **IDLE**: Waiting for first blink
   - **COUNTING**: Counting blinks within the time window
   - **LOCKED**: Screen is locked, waiting for unlock command

5. **Lock Screen**: When 3 blinks are detected within the time window, displays a lock overlay.

## Troubleshooting

- **No webcam found**: Ensure your webcam is connected and not used by other apps. The script tries camera 0, then 1.
- **Poor detection**: Adjust lighting, face position, or EAR_THRESHOLD.
- **False triggers**: Increase EAR_THRESHOLD or MIN_BLINK_DURATION.
- **Missed blinks**: Decrease EAR_THRESHOLD or BLINK_TIME_WINDOW.

## Learning Objectives

This starter code is designed to teach:
- Computer vision fundamentals
- Real-time image processing
- Algorithm tuning and parameter optimization
- State machine design
- Debouncing and timing considerations

Experiment with the TODO sections in the code to understand how each parameter affects behavior.

## Next Steps

- Day 05: [Coming soon - advanced features]

Enjoy learning computer vision!</content>
<parameter name="filePath">c:\Users\Asemay\Desktop\Lock\README.md