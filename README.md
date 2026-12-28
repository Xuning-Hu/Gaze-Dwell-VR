# Gaze-based dwell selection in virtual reality

Data for *From Acquisition to Activation: Modeling Dwell-Based Gaze Selection in Virtual Reality* by Xuning Hu, Xinan Yan, Yichuan Zhang, Yushi Wei, Wolfgang Stuerzlinger, Yoshifumi Kitamura, Xiaojuan Ma, and Hai-Ning Liang.

The dataset contains **18,000 target selections** and **3,045,853 synchronized application frames** from 24 participants. Each participant completed ten selections in each of 75 conditions. Leaving the target reset the dwell timer.

## Download

[Download the dataset from the Releases page](https://github.com/Xuning-Hu/Gaze-Dwell-VR/releases). Extract the ZIP to obtain the `open_data_24Users_anonymized` directory.

SHA-256 of `Gaze-Dwell-VR-Dataset.zip`:

    58a575671a19b9063a3aa84cc70b3b95d7ccc863b5d26218d0e376fc5e65c9ec

## Experimental design

| Factor | Trial table field | Levels |
|---|---|---|
| Nominal movement amplitude (A) | `ringDiameterDegrees` | 20°, 30°, 40° |
| Target width (W) | `targetDiameterDegrees` | 1.5°, 2°, 2.5°, 3°, 3.5° |
| Dwell threshold (DT) | `dwellSeconds` | 0.3, 0.5, 0.7, 0.9, 1.1 s |

The actual inter-target separation (`amplitudeDegrees`) is slightly smaller than the nominal amplitude due to the 11-target ring geometry. Round dwell threshold values to one decimal place when matching nominal conditions.

## Data organization

Each `data/userXX` directory contains two CSV tables.

- `trial_level.csv`: one row per selection (750 rows per participant). `movementTime` is total selection time, `saccadeTime` is first-entry time, and `dwellTime` is elapsed post-entry time. Times are in seconds. `totalInsideTime`, `exitCount` and `sampleCount` record cumulative inside time, exits and recorded frame count.
- `serial_data.csv`: one row per application frame. `isTouch` indicates whether the gaze cursor is inside the target. `cursorWorld*` stores gaze cursor coordinates. `headPos*` and `headRot*` store head position and quaternion components. Current and previous target coordinates are also included.

Join on both `participantId` and `trialId`. Participant labels are anonymized codes `user01`–`user24`. Trials are numbered 1–750 for each participant. `sessionTimeSeconds` is elapsed time from the first retained frame. Absolute acquisition timestamps are absent. Use `sampleIndex` to order frames within a trial.

## Loading the data

```python
from pathlib import Path
import pandas as pd

root = Path("open_data_24Users_anonymized/data")
trials = pd.concat(
    [pd.read_csv(p) for p in sorted(root.glob("user*/trial_level.csv"))],
    ignore_index=True,
)
assert len(trials) == 18_000
assert trials["sampleCount"].sum() == 3_045_853
assert trials["exitCount"].sum() == 48_095

frames = pd.read_csv(root / "user01" / "serial_data.csv")
keys = ["participantId", "trialId"]
joined = frames.merge(trials[keys + ["dwellSeconds", "movementTime"]],
                      on=keys, validate="many_to_one")
assert len(joined) == len(frames)
```

## Timing and analysis notes

- Application logging operated at a nominal 90 Hz. Consecutive frames may contain the same eye-tracking sample.
- The first 500 trials of `user17` have whole-second frame timestamps. All 500 trials and 1,942 exits are preserved. The exit-progress analysis uses the 46,153 other exits with subsecond timing.
- Eight frames in `user12`, trial 562, contain missing gaze cursor coordinates (`NaN`). The records are retained. Long intervals can occur between trials, so compute durations within trial boundaries.
- All 18,000 behavioral trials are included without trial-level outlier filtering. The original semi-Markov analysis reports 17,613 trials. The historical inclusion mask is not part of this data archive.

The downloadable ZIP preserves the original anonymized data package byte for byte.
