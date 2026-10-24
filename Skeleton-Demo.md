# Skeleton Demo

The standalone skeleton demo displays a live camera view with estimated
body landmarks. It does not score movements, record video, or save body positions.

Add `"skeletondemosession": {}` to a unit with a `unitname`. Do not combine it with
another session selector, adaptive transitions, or enabled `gazeTracking`.
The test package is `C:\dev\mofacts_config\Skeleton_Demo.zip`; editable source is
in `C:\dev\mofacts_config\Skeleton Demo`. It contains exactly one demo unit and an
empty stimulus file, with no questions or placeholder answers.

Use HTTPS or localhost. Choose **Start camera**, allow camera access, and move
your head, shoulders, and arms to inspect alignment. **Stop camera** releases the
camera; **Continue** finishes the unit through normal lesson progression. That
existing completion state is the only saved information. Leaving the unit or
switching to another tab stops the camera and tracking. Return and choose Start
camera to resume the display.

On phones and touch devices, **Switch camera** selects the rear or front camera.
If the camera is running, switching releases it and starts the selected camera.
The front view is mirrored; the rear view is not. If the selected camera is
unavailable, switch back and choose Start camera. Controls appear above the
preview, and the preview fits within half the mobile screen height without
stretching the video or skeleton overlay.

The model runs in the browser using locally hosted assets. No camera images or
body positions are transmitted. Hidden joints may have no overlay; inferred
depth is not a calibrated room measurement. The demo's labels are English.

Implementation, setup, reuse boundaries, and verification commands are documented
in the application repository's `docs/skeleton-demo.md`.
