# Skeleton Demo

The standalone skeleton demo displays a live camera view with estimated
body landmarks plus detailed tracking of both hands and all five fingers.
Each hand has 21 landmarks. It does not score movements, record video, or save
body or hand positions.

A left palette offers Cube and Pyramid as miniature labeled 3D wireframes,
using the same exact geometry, projection, solid/faded dashed edges, midpoint
equality ticks, and AB annotation as the active figure on the right. Initially neither is selected. Place camera-tracked
thumb/index fingertips over a button and pinch, with the middle finger apart;
the center between those tips must hit the button. Opening anywhere in the preview arms selection;
closing just before reaching the button keeps it armed until selection succeeds.
Open before selecting again. Brief tracking loss preserves the open/consumed pinch latch while clearing
motion references, so a held pinch cannot repeat and an opening is not lost.
Body/hand tracking lines appear above the icons, with the camera image behind them. Click, touch and
keyboard activation are also supported. Palette space consumes gestures without
rotating or resizing. Rotation/resizing retain the controlling hand while it
remains identifiable. Either valid hand can select a figure from the palette;
an accepted selection transfers control and establishes a fresh reference.
The existing status area explains blocked targeting, reopening, middle-finger
separation, and missing or uncertain hand tracking.

Away from the palette, spread thumb, index and middle tips about an inch apart.
The figure follows their full orientation: both tilt and twist rotate it at
1:1 gain about its solid-volume centroid. Triple pinch all three tips, then move
up to increase edge length/display size or down to decrease them. A quarter of
the preview height doubles/halves length, within 0.25-4 units. Rotation stays
unchanged during resizing. Each figure remembers its own rotation and size.

Both are exact labeled wireframes with solid visible edges, 30%-opacity dashed
hidden edges, matching midpoint equality ticks, and no XYZ axes. Cube letters
are A-H; pyramid A-D surround its square base with E at the apex. All edges start
at 1 unit, and the AB label updates on resizing. Pyramid height is 1/sqrt(2), with
its volume centroid one-quarter of that height above the base. A fixed
orthographic view fits maximum size; text and ticks retain screen-sized dimensions.
Letters and the AB annotation have fixed 3D anchors that rotate and scale with
the solid. Text stays upright; labels are not rearranged to avoid overlaps or
clamped independently at viewport edges. Anchors that project to the same
screen position can overlap.

Slow movements apply, fast movements are ignored, and the next slower increment
resumes immediately without holding still or replaying motion. Each mode/hand
change establishes a fresh reference. Triple pinch takes priority over selection.

Lowering the hand quickly disengages through screen movement. Apparent hand-size
changes provide only a coarse cue for movement toward/away from the camera;
hand-centered 3D landmarks are not room-position measurements. An unstable finger
triangle, lost/ambiguous hand, or tracking gap requires a new reference
observation, followed by immediate evaluation of the next movement.
Motion thresholds are prototype defaults that need physical-camera tuning.
Rotation enters at all pairwise fingertip distances >=25.4 mm and exits below
20 mm, subject to triple-pinch priority. Both pinches close at 50% of estimated
3D palm width and open at 70%. Palm width uses the index and little-finger base
landmarks. Selection uses the thumb-index gap, with the middle finger more than
50% of palm width from both. Triple pinch uses the largest of the three gaps
and takes priority over selection and rotation. Markers need not touch: for a
60 mm estimated palm width, the thresholds are 30 mm and 42 mm. These ratios are
prototype values to tune through physical use. Finite palm landmarks can extend
past a preview edge while all three fingertips remain visible.
Distances are model estimates, not calibrated
physical measurements.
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
both figures' displayed orientations and lengths within the mounted unit.
Leaving discards them. Only current landmarks, a previous gesture reference,
pinch recognition, and per-figure transforms/lengths exist in browser memory;
nothing is recorded or uploaded.

**Camera** and **Wireframe** visibility buttons are independent. Camera hides
the video view; Wireframe hides the body/hand tracking lines and dots. The
geometric figure remains visible in all four combinations. Hiding either or
both keeps capture and gesture tracking running; **Stop camera** releases it.
Both visibility settings initially start On and persist across camera restarts
and switching until this demo unit is left. Pressed states are announced and
the buttons work with the keyboard.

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
The controls, demonstration canvas, and figure palette use the shared `card`
style, including theme-controlled surface, border and rounding. The application
theme also owns toggle/selection buttons and the figure's text/accent colors.

Both models run in the browser using locally hosted assets. No camera images or
body positions are transmitted. Hidden joints may have no overlay; inferred
depth is not a calibrated room measurement. The demo's labels are English.
Three.js math projects both figures into a theme-owned SVG display loaded only
for this demo. No WebGL context is required. Display loading/projection failure
stops the camera and shows an explicit error.
The distributed MIT notice is at `/licenses/three-LICENSE.txt`.

For acceptance, try both hands with repeated slow/fast/slow strokes, lowering
the hand, finger bending, and movement toward the camera. Confirm the figure stays
still during fast movement and resumes immediately on slower movement without jumping. Automated synthetic and
layout checks do not establish physical gesture quality.
Also test both palette targets, full-plane tilt, approximate-inch spread, triple
pinch resizing in both directions, size-limit reversal and per-figure restoration.
Automated browser checks cover all four layer combinations while retaining the
camera stream and gesture control, plus Default/Dark Industrial card styling.

Implementation, setup, reuse boundaries, and verification commands are documented
in the application repository's `docs/skeleton-demo.md`.
