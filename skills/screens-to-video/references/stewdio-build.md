# Building the film in Stewdio: the detail

Read this with phase 3 of `SKILL.md`, after Stewdio's own `overview`, `xml` and `graphic`
documentation.

## The end of the `xml` page

The `xml` page is long and a tool result can cut its end off. What it says there: a
string input carries its value as element text (`<input key="copy" type="string">words</input>`),
number, color and boolean inputs use `value=`, asset inputs `ref=`; a keyframe's
`easing` shapes the segment that starts at it; `size` can be keyframed like any box
field. A group's box is fitted to its children and their positions are measured from
its top-left corner, so lay a group's children out from `0 0`; a new group's
`position` is read before the box is fitted, so read the group back and set its
position with `edit_xml`. Inside a clipped node, keyframe time 0 is its `clip-start`:
keep `clip-start="0"` and cut with `clip-trim`, and the keyframes stay on the film's
clock. A field shows its first keyframe's value before that keyframe, so anything that
appears mid-film starts with a keyframe at 0 that hides it.

## Layers

Split wherever someone would edit independently, back to front, with
descriptive names. One root `<composition name="<feature> launch" duration="30"
size="1920 1080" background="<a2 backdrop>">` holding:
- `Backdrop` Graphic when a2's backdrop is a gradient, moves or has grain; a flat
  colour is the composition's background.
- `Camera` composition (background `#00000000`, size 5760x3240, position 960 540):
  the world. Everything the camera can look at is a child, laid out in world px with
  the wide shot's frame in the middle (the centre is 2880 1620). It is never written
  by hand: `camera.py build` writes it whole to `film/rig.xml`, with the shot list
  as keyframes (`anchor` is the point the camera looks at, `scale` the zoom,
  `rotation` the roll, `position` where that point sits in the frame, `opacity` the
  fades), the `Tilt` rig and the phone. Your layers go in through four
  files beside `shots.json`, which the build splices in at its markers:
  `film/screens.xml` (one composition per screen, between the phone's body and its
  glass), `film/below.xml` and `film/above.xml` (world layers behind and in front
  of the phone) and `film/tilt.xml` (`<animation>` blocks for `Tilt`: the
  `position` keyframes of the phone rising in, and `position` or `opacity` taking it
  away before the end card; it rests at `phone.at`).
  Each file is a run of sibling elements with no wrapper. Every composition that
  holds a keyframe needs `duration="30"`.
- The phone is `template/phone.xml`, placed by the build and never redrawn: a
  `Tilt` composition (1600x1600, at `phone.at`) holding the `Phone shadow` Graphic
  and the `Phone` composition, which holds `Phone body`, the screens and
  `Phone glass`. Stewdio is 2D, so the build lays the phone back the way a long
  lens would draw it: `Tilt`'s `scale` and `rotation` and the `Phone`'s
  `rotation` squash the screen, and the three Graphics take the same pose through
  `lay` and `yaw` inputs and draw what a flat shape cannot: a metal frame with its
  thickness swept back from the glass and lit along one edge, side buttons, speaker
  holes and a port on the bottom wall, a thin black bezel whose inner corners round
  the screen (a composition crops square), the camera cutout, a sheen across the
  glass, and a contact shadow under a long soft one. A rounded rect with a stroke
  reads as a sticker; the references are lit renders, and this stands in for one.
  Set it in `phone` of `shots.json`: `screen` is the screenshot's size in dp;
  `frame` the metal's colour, chosen against a2's backdrop so the edge shows
  (`#B9B5AD` natural, `#3A3A3C` graphite, `#E3E1DC` silver); `cutout` follows the
  screenshots (`punch` for Android, `island` for iOS, `none`); `shadow` its
  strength (1.6; in the first wide capture the phone has to sit on the floor, not
  float over it, so raise it on a pale backdrop and drop it on a dark one); `radius`,
  `bezel`, `band` and `depth` only when the device differs, with `radius` at
  most 2.3x `bezel` + `band` or the screen's square corners show.
- Screens, in `film/screens.xml`: one composition per screen (`Screen: <name>`,
  with the `size` and `position` the SCREENS marker in `rig.xml` names,
  `duration="30"`, background the app's surface and never transparent). Each holds
  a `<name> ui` Graphic drawing the chrome one-to-one from the screenshot (bars, mono
  labels, pills, icon weight; fonts as font inputs), the drops as native `image`
  layers, and the touches as `vector` ellipses on top. Keep the status bar clear of
  the cutout, as the screenshot does. Graphics and text stay sharp at macro zoom;
  images are as sharp as their crop. The screen composition crops to the screen,
  which is what lets content be clipped inside the phone and released for the turn.
- Stage-level copies of the drops that escape in the turn, as `image` layers in
  `film/above.xml`, outside the phone, and the `Saved chip` group, which the camera follows
  out of the phone. Image layers cannot blur: a blur-in taken from a motion ref
  becomes opacity and scale. When content has to grow out of the screen without
  popping at its edge, put it in a `Turn window` composition that starts on the
  screen's rect and keyframes its `size` open, with the content counter-moving
  inside it.
- Anything the camera should not move sits after the Camera, in frame px: the titles,
  the frost pill, the end card. A title stays level while the phone rolls under it.
- Titles: one Graphic per line (`Hook`, `Title <n>`, `Turn line`) for the
  word-by-word blur, with a `copy` string input, a font input (`Geist` from Google
  Fonts, or the app's own), size and color inputs, and `progress` and `exit` number
  inputs keyframed 0->1, so a line's way in and way out are timed apart. A title with no blur is native `text`.
- `Frost pill` (translucent white rect vector with a hairline stroke) behind the
  turn line, and an `End card` group (native text name, the accent dot as a vector,
  mono "now in <app>").

## Motion

Position, scale, rotation and opacity are field keyframes on the layers
(`<animation field="position">`, `easing="bezier(x1 y1 x2 y2)"`); custom effects are
input keyframes on Graphics. Nothing is timed inside a script: every Graphic draws
from its inputs and `graphic.size` alone, so any frame renders on its own. Clips
(`clip-start`, `clip-duration`, `clip-trim`, always together) sequence screens and
titles. The rules that made the worked example read well still hold:
- the camera is built, not written: to change a shot, the phone or a layer inside
  the Camera, edit `film/shots.json` or the part file and build again; a keyframe
  nudged in the File is lost at the next build
- a cut is one step: `camera.py` holds the shot before it until 1ms before `t`, so
  no player draws a frame between the two framings (a cut a whole frame wide plays as
  a whip on a 60/120Hz preview, which reads as jitter; `camera.py check` fails it).
  Time your own cuts the same way: a screen swap or handoff is a clip edge or a
  keyframe pair 1ms apart, never two keyframes a frame apart. The camera is at its
  fastest on both sides of a cut: a screen swap belongs on the cut frame, and anything that has to be read lands 0.3s
  or more after it, as the ease runs out. A fade hides the picture for 0.3s either
  side of `t`
- touches are timed to the shot list: a tap lands 0.3-0.5s after its macro cuts in
- handoffs between layers happen on one frame at an identical rect (in-screen drop
  -> stage drop for the turn); `camera.py point film/shots.json <shot> <x> <y>` turns
  a screen point in dp into world px for that shot. Never crossfade two copies of the
  same thing
- ~0.5s between an outgoing title and the next one; overlapping blurred words read
  as a glitch
- touches live inside the screen composition so they ride the moving phone: press is
  scale 1 -> 0.85, the ripple a second ellipse scaling up while it fades

## Capture troubleshooting

- A tab that has gone to the background stops answering ("did not respond"): `open -g "<url>"` loads a fresh one without taking the person's focus; close your own older tabs of the File as you go instead of leaving a stack of them in the person's browser.
- When a time has hundreds of layers on screen (the turn), capture 2 times per call instead of 8.
- If the tab says the File is unavailable, the browser is signed in to another Stewdio account than the MCP: ask the user to open the url in a session on that account, keep building, and report plainly that nothing has been seen yet.
- The first capture after a large write can time out once while the session loads it; capture one time again before concluding anything.
