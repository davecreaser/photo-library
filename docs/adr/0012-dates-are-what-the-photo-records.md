# Dates are what the photo records; clock corrections removed

Supersedes the clock-correction part of ADR 0001. The app used to fix a camera whose clock was wrong virtually: it suggested a correction per camera from dated folder names (`08.25.sail_amsterdam`), stored it in `clock_corrections`, and showed and searched the corrected time while the files kept the wrong one. The owner's only wrong clock was one camera, and those photos now carry the right date in the files themselves (fixed once, outside the app, with the owner's approval). So the feature was removed: a photo's capture time is the time it records, or unknown.

## Consequences

- Schema v9 drops `taken_at_raw`, `clock_corrections` and the dismissed clock suggestions. Upgrading sets every `taken_at` back to what the photo records, so a library still relying on a correction shows the camera's dates again.
- The app still never writes to the photo folder (ADR 0001). A wrong date is fixed in the file, by the owner, with another tool.
- Simpler: no derived capture time, nothing to recompute after scans but whether a photo is present.
