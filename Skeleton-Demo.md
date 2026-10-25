# Skeleton Demo

The standalone skeleton demo displays a live camera view with estimated
body landmarks plus detailed tracking of both hands and all five fingers.
Each hand has 21 landmarks. It does not score movements, record video, or save
body or hand positions.

A shaded cube and labeled XYZ axes appear over the preview. The cube is offset
from the axes' origin. The cube and axes rotate together around that origin;
the cube's coordinates and orientation relative to the axes stay fixed, and
the labels follow the rotating axes. Spread your thumb, index fingertip,
and middle fingertip; the first valid hand acquires
control. Turn your hand to rotate the cube and axes. Tilting the finger plane changes the
rotation axis. Movements below the speed cutoffs rotate it; faster movements
are ignored. The very next slower movement resumes rotation without holding
still or replaying the ignored motion. Reversals follow the same speed rule.
A second hand
does not take over while the controlling hand remains identifiable.

Lowering the hand quickly disengages through screen movement. Apparent hand-size
changes provide only a coarse cue for movement toward/away from the camera;
hand-centered 3D landmarks are not room-position measurements. An unstable finger
triangle, lost/ambiguous hand, or tracking gap requires a new reference
observation, followed by immediate evaluation of the next movement.
Motion thresholds are prototype defaults that need physical-camera tuning.
The speed cutoffs are now three times the initial demo values: 720 degrees/s
for turning, 6 palm widths/s for screen movement, and 4.5/s for apparent-size
change. There is no hold-still timer, separate reconnection speed threshold,
or reversal-specific acceleration cutoff. Tracking-quality checks remain in place.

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
Stopping, switching, or hiding the camera clears gesture acquisition but retains
the cube's displayed orientation within the mounted unit. Leaving the unit
discards it. Only the previous gesture sample and its timestamp are kept
in browser memory; nothing is recorded or uploaded.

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
Three.js renders the cube locally and is loaded only for this demo. WebGL2 is
required; a graphics failure stops the camera and shows an explicit error.
The distributed MIT notice is at `/licenses/three-LICENSE.txt`.

For acceptance, try both hands with repeated slow/fast/slow strokes, lowering
the hand, finger bending, and movement toward the camera. Confirm the cube stays
still during fast movement and resumes immediately on slower movement without jumping. Automated synthetic and
layout checks do not establish physical gesture quality.

Implementation, setup, reuse boundaries, and verification commands are documented
in the application repository's `docs/skeleton-demo.md`.
