# Camera rules

Read this before writing `film/shots.json` (phase 2, step 5 of `SKILL.md`, which has the
four framings and the default track). `python3 scripts/camera.py build` enforces these
and names the fix when one fails; knowing them up front saves rebuilds.

Rules, from the references' numbers:

- a new shot every 1.2-2.5s, none longer than 3.5s, twelve or more in 30s
- wide for at most 40% of the film, hook and end card included; macro for at least 2.5s
- the phone laid back in two shots or more, rolled 10deg in three or more, 18deg in one
- four cuts or more, and a cut changes the zoom 1.5x, the tilt, or the roll by 15deg;
  a cut into nearly the same framing is a jump cut
- calm beats lively. The camera is never snappy: outside the turn nothing in the
  frame travels faster than 50px a frame, and around a cut about 8. A film that
  passes every other check and feels fast is wrong
- a transition is a plain hard cut inside one long, slow eased move, most of the
  time: two cuts or more for every move. `"in": "cut"` does it: the shot before
  eases in (quadratic) over up to its last second, so it is travelling, gently, when
  the picture changes, and the new shot starts at that same speed and eases out
  (quadratic) over up to 1.2s into its drift. The picture itself only cuts: no
  flash, no dip, no overshoot, no quick settle, which read as explosive and bouncy.
  Each shot is one move in one direction, a little faster at its ends than in the
  middle
- `"in": "fade"` is the same move with the picture fading to the backdrop and back
  over 0.9s. It marks a change of chapter (out of the turn, into the end card): two
  a film at most, never more than one cut in four
- a cut between two frames at rest reads as a slideshow. `"in": "hard"` makes one,
  for a montage of flashes only, twice a film at most
- `"carry"` at the top of `shots.json` scales how fast the camera is travelling at
  every cut (1 by default; 0.6 when the film should feel calmer, 1.5 harder). Change
  it when the user asks for softer or stronger transitions, not shot by shot
- a move is rare and slow: `push` (1.4s) and `glide` (2s) are one continuous move,
  eased in and out, in which the phone turns from its old pose to the new one while
  the camera travels. Two to four a film, two of them changing the tilt, and only
  between framings that are close to each other (wide to medium, medium to close).
  A change of 2x in zoom or more is a cut, because a move that has to cover it in a
  second or two is the snap this skill avoids; the build's "calm moves" check says
  which move is too fast, and a longer `dur` or a cut fixes it. The one exception is
  the turn's pull-back, which may run faster
- a shot starts on an action: cut to the macro 0.3-0.5s before the tap so the tap
  lands as the ease runs out, push as the phone lands, cut when the result appears
- nothing holds still: every shot drifts from the frame it lands on to its last (3%
  of zoom and 0.7deg of roll a second by default, or a track across the ui with
  `drift.to`). After a push or glide the default drift keeps going the way the move
  went, so a pull-back lands and keeps pulling back; a drift that reverses the move
  stops the camera dead and starts it the other way, a visible bump
- a cut is a step 1ms wide, which the build writes; never a pair of keyframes a
  frame apart, which a 60/120Hz preview plays as a whip
- a macro is full of phone: the phone covers half the frame or more. A control near
  the screen's edge goes off-centre toward that edge with `place`, and a laid-back
  phone is narrower than a flat one, so it takes more zoom. The build names the
  `place` and zoom that fix a shot with too much backdrop
- the turn happens with the phone flat: a handoff rect is only identical without tilt
- no title over a macro: when a line is up, the shot is wide or medium and `place`
  moves the phone off-centre to make room
