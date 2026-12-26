# Cinematic Language — Detail

Companion to `cinematic-language.md`: exhaustive tables, the axis diagram, full vertical-format guidance, and the shared worked example. Open it when a shot decision needs the full focal-length row, coverage cost/AI adaptation, aspect-ratio row, or the neutral baseline scene. Core rules stay in the main reference.

## Focal-length table

| mm | On a face | On a space | Distance between planes | Edge behavior | Typical use | The failure it invites |
|---|---|---|---|---|---|---|
| 12–14 | Unusable close: nose balloons, ears vanish, forehead stretches | Whole room from one corner; walls race away | Wildly expanded — a 1 m gap between two people reads several times deeper than it would at 50mm | Severe stretch; corner heads go egg-shaped | Dislocation POV, cramped interiors made vast, in-car action, grotesque comedy | The subject shrinks to nothing and the frame becomes an empty architectural photo |
| 18 | Distorted at CU, acceptable from chest down | Aggressive space; ceilings and floors both present | Strongly expanded | Visible stretch in the outer 20% | Wide with attitude; a room that presses on people | Actors freeze because the camera is 40 cm from their face |
| 24 | Slight nose enlargement at MCU; fine at MS | The "walk into the room with them" wide | Expanded | Mild edge stretch; keep faces off the corners | Handheld interiors, moving masters, environment-as-character | Everything looks bigger than the scene deserves; intimacy is impossible |
| 28 | Reportage face — honest but broad | Room plus person, both readable | Moderately expanded | Slight; usable for faces near center | News/verité register, kitchen-sink drama | Reads as unstyled by default; you get "footage", not a shot |
| 35 | Truthful, unflattering-in-a-good-way | Person and place in equal weight | Near-neutral, mildly expanded | Clean | The workhorse for "we are in the scene with them" | Chosen by default rather than by decision; the film has no lens opinion |
| 40 | Closest to how one eye reads a face | The space you would actually notice standing there | Neutral | Clean | Invisible, honest coverage; scenes that must not feel authored | Nothing goes wrong — which means nothing is stated either |
| 50 | Neutral to mildly intimate | Fragment of the room, not the room | Neutral | Clean | Dialogue singles, the default "no comment" lens | It flatters nobody and separates nothing; scenes go inert |
| 85 | Flattering; jaw and nose settle; skin smooths | Background becomes texture, not geography | Compressed | Clean | Portrait CU, the lens of sympathy | Space disappears; the audience forgets where the scene is happening |
| 100 | Flattened, clinical, slightly cold | Background is a color field | Strongly compressed | Clean | Inserts, hands, objects, macro detail | Focus falls off so fast that a 3 cm sway ruins the take |
| 135 | Observed; the subject does not know we are here | Layers stack like cut-out cards | Strongly compressed | Clean | Surveillance register, isolation-in-a-crowd, the follow at distance | Reads as sports coverage if the camera hunts for the subject |
| 200 | Pinned to the background, unable to escape it | Depth collapses; crowds become a wall | Extremely compressed | Clean | Fate, entrapment, heat shimmer, the long approach that never arrives | Any camera or subject movement becomes unreadable jitter |

## Focus arithmetic limits and split diopter

The depth-of-field proportionality in the main reference only holds while the subject sits well inside the hyperfocal distance
(roughly `focal-length² / (f-number × 0.03mm)` on full frame — about 9.6 m for a 24mm at f/2).
Past that the far limit runs to infinity and no amount of extra distance buys you anything, so
do not use the doubling rule to reason about wide lenses on exteriors.

The split-diopter look — a half lens that holds a very near and a very far plane sharp at once,
with a visible soft seam between them — buys you a rack-free two-plane frame. It fails if the
seam is not hidden along a vertical edge (a door frame, a pillar, a wall join), and it breaks
outright if either subject moves across the seam.

## Axis of action — diagram and crossings

Plan-view positions and the ranked legitimate crossings. The rule itself is in the main reference.

```text
Plan view, looking down on the room. The axis is the line through A and B;
further down the page means further out from the axis.

                            [X]  a camera here is across the line

     A (*)= = = = = = = = = AXIS = = = = = = = = = (*) B

     A faces camera-right            B faces camera-left

 [1]                        [2]                           [3]

                                                             [4]

     [1] behind A, shooting past her  -> OTS over A; we see B
     [2] centre, square to the axis   -> two-shot
     [3] behind B, shooting past him  -> OTS over B; we see A
     [4] past B and further out       -> clean single of A; B clears frame

     [1]-[4] all sit below the axis, so in every one of them A is
     screen-left looking right and B is screen-right looking left.
     Cut to [X] and they swap sides: A is now screen-right looking
     left, and the audience reads it as the two of them changing seats.

     A third figure C standing off the line changes nothing while A
     and B hold the beat; once C takes it, the live line is B-C or
     A-C and [1]-[4] must be re-checked against that line instead.
```

Legitimate ways across the line, in ascending order of how much they interrupt the scene:

1. Let a character move and re-form the axis: when A crosses to the other side of B, the line
   redraws itself and every new position is legal. Costs nothing; the scene does the work.
2. Move the camera across on screen — a dolly or arc that carries the audience over the axis.
   Costs a move, but the audience never loses the room.
3. Cut to a neutral shot on the axis itself — head-on, or straight down the line of travel —
   then land on the new side. Costs one shot.
4. Cut away to something else entirely (an insert, a third party), then re-establish. Costs a
   shot and a beat of attention.
5. Re-establish with a wide. Blunt, always works, costs you a shot and drops the scene's
   temperature back to zero.

Crossing by accident fails loudly: the audience feels seasick without being able to say why,
and in an action beat two people appear to change which way they are running.

## Coverage patterns

| Pattern | What it costs | What it buys | AI-video adaptation |
|---|---|---|---|
| Master + singles | Most setups, most time; performance must repeat | Total edit freedom; you can find the scene in the cutting room | You cannot re-shoot one performance from another angle. Generate the master, then generate each single from the **same keyframe world state** (same wardrobe, light, props, position), not from a re-description. Extract a frame from the master and re-angle it with an image model where supported |
| Triangle system (three cameras on one side: two singles + one two-shot) | Careful axis discipline; the two-shot constrains blocking | Cuttable dialogue with guaranteed screen direction | Build all three keyframes from one source image so identity holds; keep the axis fixed in the continuity bible; fails if you let the model re-invent the room in each keyframe |
| Oner / continuous take | Rehearsal, one bad beat kills the whole thing | Real time, unbroken pressure, spatial truth | A single generation is short, and shorter still once a face has to stay legible for its whole length — see the duration strategy in [ai-video-tool-adapters.md](references/external/cinematic-director/references/ai-video-tool-adapters.md). Build the oner as a chain instead: feed each clip's last frame in as the next one's first frame where the tool exposes that slot, and hide the seam on a whip, a body-wipe, or a dark passage. Fails as soon as the model drifts identity — check the face at every seam |
| Walk-and-talk | Track/steadicam, background continuity, sound | Momentum; exposition that does not feel static | Worst case for AI: sustained gait plus lip movement produces leg-swapping and gait morph. Shorten to 3–4 s, shoot in profile or from the front at MS rather than a long backward dolly on faces, and cut on footfalls |
| Over-shoulder pair | Two matched setups; foreground shoulder eats frame | Confrontation with both parties present | Generate the pair from one two-shot keyframe so the shoulder, wardrobe, and light match. Fails when each OTS is generated independently — the shoulder changes size and the room flips |
| Insert cluster (hands, objects, clues, faces of things) | Cheap to shoot, easy to over-shoot | Rhythm, subtext, and the ability to rescue any edit | The highest-yield AI shots: short, small, no faces, no gait. Generate 3–5 per scene as insurance. Fails only when the object was never planted in a wider shot, so the audience does not know what they are looking at |

## Aspect ratio and format

| Ratio | What it does to blocking | What it does to the eye | Fails when |
|---|---|---|---|
| 2.39:1 | Lateral staging; two faces can share one CU-distance frame | Eye scans horizontally; landscape and confrontation both come free | Tall subjects, stairwells, standing figures — you get dead headroom and floor |
| 1.85:1 | Slightly more lateral room than 16:9, same instincts | Neutral theatrical; nothing announced | You expected scope's lateral pairing and did not get it |
| 16:9 (1.78) | The safe default; tolerates almost any staging | States nothing; the audience reads "video" | The format itself was supposed to mean something |
| 4:3 (1.33) | Vertical staging; one body fills the frame naturally | Faces and standing figures; the frame presses in from the sides | You need two people abreast, or landscape scale |
| 1:1 | Kills both lateral and vertical staging; forces centering | Object clarity, direct address, feed-native | Any scene with a relationship in it — there is nowhere to put the second person |
| 9:16 | Depth staging only; lateral pairing is impossible | Single subject, huge, close, present | You try to shoot a wide the way you would at 16:9 |
| 2:1 | Compromise; crops acceptably to both scope-ish and 16:9 | Mildly widescreen, delivery-flexible | You needed scope's real lateral extremity |

AI note: most video tools expose a short list of output ratios rather than a free
choice, with 16:9 and 9:16 the ones you can count on; check the tool's current options before
you plan a format. Anything outside that list — scope, 4:3, 1:1 — has to be reached by
letterboxing or by cropping a wider generation. Generate native where the ratio is offered, and
crop or letterbox in the edit rather than in the prompt: asking for "anamorphic black bars"
tends to produce bars painted into the image, leaving you a smaller picture inside a fixed
frame.

### Vertical (9:16) direction

Vertical is not 16:9 turned sideways. It is a different grammar and needs a different plan.

- Lateral blocking fails. At 9:16 a medium shot gives you barely more than one body-width of
  usable horizontal space; two people side by side become two slivers with no faces. Stage in
  depth instead: one person near camera occupying the lower half of the frame, the second
  further back and therefore higher in frame. The frame's long axis maps to depth, and vertical
  screen position becomes your distance cue. That cue lives in the ground plane, not in the
  heads: shoot from slightly above eye level and keep the floor visible, because at exact eye
  height both heads sit on the same horizon line and the depth reads only as a size difference.
  Fails when both figures are the same size in frame — then it just looks like a mistake.
- Scale the subject up. Whatever size you would have chosen at 16:9, go one step tighter: a
  wide becomes a medium, a medium becomes an MCU. Fails if you go tighter than CU by reflex —
  ECU in vertical loses all geography.
- Headroom shrinks. Put the eyes at roughly one-third from the top and let the body fill the
  rest. Fails when you keep 16:9 headroom habits — you get a floating head over a lot of torso.
- The wide-shot problem: an EWS in vertical wastes sky and floor and reduces the subject to a
  few pixels. Four fixes, in order of preference: (a) find a genuinely vertical subject —
  stairwell, tower, alley, escalator, elevator, waterfall; (b) fill the bottom third with a
  foreground element so the frame has three layers; (c) make it a tilt reveal rather than a
  static hold; (d) go high-angle so the ground plane, not sky, fills the frame.
- Safe zones (hedge and verify): most social platforms overlay UI across roughly the top
  10–12% and the bottom 18–25% of a 9:16 frame — captions, handles, buttons — and the exact
  numbers change per platform and per release. Keep faces and any burned-in text inside the
  middle ~60% of frame height, and check against the current spec before delivery.
- Native vertical vs shoot-16:9-and-reframe: compose native when the composition carries the
  meaning (depth staging, vertical architecture, headroom-driven power) and when 9:16 is the
  only delivery. Shoot 16:9 and reframe when the same content must ship to both, and when the
  action is single-subject and centrally staged. For AI specifically, generating natively at
  9:16 usually beats cropping a 16:9 generation, because the crop throws away resolution and
  slices through faces — but some models are visibly weaker at 9:16, so test one shot before
  committing a whole sequence.

Vertical framing:

- Weak: "wide shot of a woman standing in a city street, vertical format".
- Strong: "9:16. Low angle, 35mm. She stands centered at mid-frame, head and shoulders in the
  upper third, eyes about one-third down from the top; a wet railing crosses the bottom quarter
  of frame in soft foreground; a lit tower recedes behind her filling the top of the frame.
  Nothing important in the outer 20% at top or bottom."

## Worked example: the shared control scene

Every director style module directs this same beat, so you can diff a style against this neutral
baseline: *a person stands at a closed apartment door holding something they intend to give
away, hesitates, and leaves without knocking.* Decisions taken in the main reference's order — function,
size, height, lens, angle, move.

| # | Function | Size / lens | Height / angle | Move | Why |
|---|---|---|---|---|---|
| 1 | Establishing | EWS, 24mm, camera ~14 m back at the far end of the hall | 1.5 m, level | Locked, 4 s | The corridor is the antagonist. A 24mm on full frame sees a frame height roughly equal to the subject distance, so at 14 m she reads about an eighth of frame height and the door and the length of the hall stay legible with her. A level axis refuses to editorialize before she has done anything |
| 2 | Relation (person vs door) | MS, 40mm | Her eye height, level, swung ~40° round to her side | Push-in ~15 cm over 6 s | 40mm at her own eye height takes no side, so the only thing that changes is the push, and the audience reads the change as coming from her rather than from the camera |
| 3 | Insert | CU, 50mm at f/8, camera ~0.5 m out | Just above her hands, tilted slightly down | Locked, 3 s | The object carries the beat, so all of it must be sharp. Even stopped to f/8, 0.5 m away buys only about 5 cm of depth — her fingers and the face of the parcel, nothing behind. The door therefore has to be planted in shot 1; do not expect to hold it here |
| 4 | Aftermath | EWS, 24mm, identical to shot 1 | 1.5 m, level | Locked, 5 s | Repeating the opening frame with her gone is the whole point. Nothing new may enter the frame, or the repeat stops registering as a repeat |

Geometry check on those cuts. Shot 1 to shot 2 moves two size steps and about 40 degrees
around her, so it is comfortably clear of the 30-degree rule; had shot 1 been a WS *and* shot 2
stayed on the corridor axis, it would have been one step and no angle change, and read as a
stutter — either change on its own would have saved it. Shot 4 deliberately returns to shot 1's
exact setup: an identical repeat is not a stutter, because the intervening shots break it and
the content has changed — she is no longer in it.

Axis: the corridor runs camera-left to camera-right; she faces the door screen-right in shots 1
to 3. She turns on screen before leaving, so exiting screen-left in shot 4 is legal — hold on the
empty door for at least two seconds after she clears frame.

Shot 2 as a finished image-to-video prompt:

```text
Medium shot, 40mm, camera at her eye height, level. A woman stands facing a closed apartment
door, her body three-quarters away from us toward the door at the right of frame, holding a
small wrapped parcel against her chest with both hands. The corridor recedes behind her to the
left. The camera pushes in very slowly, about 15 centimetres across the whole shot. She lifts
the parcel about an inch, holds it there, then lowers it and lets her shoulders drop. She does
not knock and does not speak; her feet stay planted. A single ceiling fixture lights her from
above and behind; the door stays in shadow.
```

Why it is written that way: one camera move, one actor action, one light source, and the
hesitation is spelled out as three timed physical events — lift, hold, lower — rather than as
the word "hesitates", which a model has no way to render.
