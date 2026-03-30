# Head Rotary Encoder (FaceMesh + pygame)

Use your head like a rotary encoder:
- **Yaw (left/right)** scrubs through an audio track
- **Pitch (up/down)** changes playback speed

Stack: **MediaPipe FaceMesh**, **OpenCV**, **pygame mixer**.

## Shipped

- ✅ **Head yaw scrubs audio position** (left = rewind, right = forward)
- ✅ **Head pitch changes playback speed**
- ✅ **Visual feedback shows current head position**
- ✅ **README filled in**

## Common fixes

- **Librosa pitch shifting is slow**: this project **does not use `librosa.pitch_shift`**. Speed changes are implemented by resampling playback chunks (changing speed, not pitch_shift).
- **Yaw/pitch returns weird values**: usually the face is too close to the edge of the frame. The script guards against this and treats the face as invalid until your nose/eyes are comfortably inside the view (“stay centered”).
- **Audio clicks between chunks**: expected. The approach restarts small resampled chunks, so you may hear minor discontinuities when speed changes. This is normal.

## Requirements

1. Python 3.10+ recommended
2. Install dependencies:

```bash
pip install -r requirements.txt
```

## How to run

1. Put your audio file at `audio/sample.wav` (or pass your own path).
2. Start:

```bash
python main.py --audio audio/sample.wav --auto-start
```

Optional flags:
- `--camera 0` (camera index)
- `--no-mirror` (disable horizontal flip)
- `--invert-yaw` (if left/right scrubbing direction is reversed)
- `--start-at 12.5` (start at 12.5 seconds)
- `--chunk-seconds 0.08` (smaller = more responsive, more CPU; larger = fewer resampling calls)
- `--encoder-tick-seconds 0.12` (how much audio cursor time each yaw “tick” moves)
- `--yaw-tick-norm 0.05` (how sensitive the encoder ticks are to head yaw)

Controls:
- Press `Space` to pause/resume audio.
- Press `q` (or `Esc`) to quit.

## Visual feedback (what to look for)

The OpenCV window shows:
- face validity (`Face: OK` / `Face: NO`)
- smoothed `Yaw` and `Pitch` values
- encoder tick delta + current speed multiplier
- current playback cursor position (seconds)

## Notes / Limitations

- This uses an *approximate* head pose mapping from FaceMesh landmarks (nose + eye landmarks). It works best when your face is centered and fills a reasonable part of the frame.
- Playback is chunk-based resampling. That gives responsive scrubbing/speed control but may introduce minor artifacts (clicks) during transitions.

