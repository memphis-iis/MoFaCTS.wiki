# Skeleton Demo

The standalone skeleton demo displays a live camera view with estimated
body landmarks plus detailed tracking of both hands and all five fingers.
Each hand has 21 landmarks. It does not score movements, record video, or save
body or hand positions.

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

**Start camera** opens the default/preferred camera, including desktop webcams
that do not identify themselves as front or rear cameras. **Switch camera**
appears only after starting capture when the browser reports more than one
camera. It cycles through those devices; a single-camera computer has no switch
button. Switching releases the current camera before opening the selected one.
The front/webcam view is mirrored; a camera reporting rear-facing is not.
If switching fails, choose Start camera to reopen the default camera.

A compact toolbar, brief status, and short privacy note surround the preview.
The lesson heading appears once in the application header. Small side margins,
buttons, colors, and typography follow the main application's theme. The preview
uses the remaining screen space and shrinks proportionally to fit both width and
height, preserving the complete video and overlay without a scrollbar.

Both models run in the browser using locally hosted assets. No camera images or
body positions are transmitted. Hidden joints may have no overlay; inferred
depth is not a calibrated room measurement. The demo's labels are English.

Implementation, setup, reuse boundaries, and verification commands are documented
in the application repository's `docs/skeleton-demo.md`.
