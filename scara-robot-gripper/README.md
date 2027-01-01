# Designing a robot gripper with an AI agent in Autodesk Fusion: what the engineer decided, what the agent did, where it failed

*1 January 2027. A parallel gripper for my SCARA robot arm, designed in Autodesk Fusion (Fusion 360) with an AI agent, built to be CNC machined.*

<table align="right"><tr><td width="420"><img src="../images/scara-gripper/scara-robot-gripper-flip-to-top-finger-set.gif" alt="SCARA robot gripper rolling 180 degrees on the J4 axis to bring the top finger set down for the 60 to 120 mm clamping range" width="420"><br><sub>The gripper rolls 180° on J4 to switch from the 0.2–60 mm finger set to the 60–120 mm set. Rendered from the CAD model in Blender. <a href="../images/scara-gripper/scara-robot-gripper-demo-film-720p.mp4">Full demo film (66 s, mp4)</a></sub></td></tr></table>

**Question:** can an AI agent working inside Autodesk Fusion design a machinable robot part with an engineer, and how much of the result comes from each side?

**Method:** one gripper for my SCARA arm, designed over two evenings through the same agent harness as the arm plates ([main post](../README.md)). I set the requirements and made every design call. Claude built the geometry through the Fusion API, measured it after every change, ran the clearance and motion checks, and rendered the demo film in Blender. Local models did not take part in this job.

**Main results**

- **A working parallel gripper design in two evenings**: end-mounted NEMA17 pancake stepper, 3:1 GT2 belt, Tr8×8 left/right lead screw on an MGN12 linear rail, ISO 9409-1-31.5 robot flange. Design versions v16 to v25 in this job.
- **Two clamping ranges with one drive**: a bottom finger set for 0.2–60 mm and a top set for 60–120 mm on the same carriages. Changing range = rolling the gripper 180° on J4.
- **One finger part for all four places**, flat aluminium plate stock, teeth on both faces: it clamps inward and outward.
- **Every concept decision below is mine; the agent's value was speed and measurement.** It also made mistakes that a "prompt and walk away" workflow would have shipped. They are listed below with who caught them.
- **Homing for the whole arm** was laid out and measured in the same session: micro switches at the measured end of travel on J1, J2 and Z, hall sensors on J3 and J4.

**Design files are not public.** This post shows the gripper and how it was made. It is an independent project, not affiliated with Autodesk.

<br clear="all">

## Who did what

| Step | Done by |
|---|---|
| Requirements: two ranges, chess-piece picking, flat stock, machinable on my mill | me |
| Concept: flip on J4 for the second range, one modular finger, protruding tip, inward and outward teeth | me |
| Manufacturing rules: radii, tool sizes, drilled teeth, edge breaks, pocket rims | me |
| Geometry through the Fusion API, parameters, joints, rigid groups | Claude |
| Readback after every change: volumes, wall thickness, fillet presence, positions | Claude |
| Clearance checks: jaw sweep with interference, J4 roll sweep on the arm | Claude |
| Accepting or rejecting every proposal, saving the file | me |
| Demo film: storyboard, rig, render, edit (Blender on my render box) | Claude, overnight; reviewed by me |

## The design decisions that shaped the gripper

Each of these came from me as a requirement or a correction, not from the agent.

### A second finger set, reached by a 180° roll on J4

<img src="../images/scara-gripper/scara-robot-gripper-flip-top-finger-set-90mm-block.jpg" alt="Top finger set of the robot gripper closing on a 90 mm block after the 180 degree roll, with a live gap readout" width="720">

- **Reason:** one gripper for 0.2–120 mm without a tool change.
- **What it changed:** a top set for 60–120 mm on the carriage top, with the same front edge as the bottom set.

### The protruding fingertip

<img src="../images/scara-gripper/robot-gripper-protruding-fingertip-chess-pick.jpg" alt="Robot gripper fingertip reaching down to pick a rook from a chess board while the finger bar passes over the pawn behind it" width="720">

- **Reason:** pick a chess piece without touching the pieces next to it.
- **What it changed:** only the toothed tip reaches down; the finger behind it is raised, so the bar passes over the neighbouring pieces.

### Teeth on both faces: inside-out clamping

<img src="../images/scara-gripper/parallel-gripper-inside-out-clamping-bore.jpg" alt="Parallel gripper fingers opening outward inside a turned ring to grip the bore, with a bore readout" width="720">

- **Reason:** inward and outward clamping with the same part.
- **What it changed:** drilled Ø2.5 semicircles on both faces of the tip. Drill first, then mill the face: the tooth profile follows the machining sequence.

### One finger for all four places, only the length different

<img src="../images/scara-gripper/modular-flat-finger-mounting-m4-screws.jpg" alt="Modular flat gripper finger sliding into the carriage channel with two M4 cap screws turning in" width="720">

- **Reason:** modular, mix and match, one machining program.
- **What it changed:** the finger length is a parameter per place, so both sets end flush. Flat plate stock instead of fingers milled from a block. Two M4 screws through ±2 mm centring slots.

### End drive, not a centre drive

<img src="../images/scara-gripper/gripper-belt-drive-gt2-3-to-1-lead-screw.jpg" alt="Gripper belt drive seen through the clear belt cover: 20 tooth motor pulley, 3 to 1 GT2 belt and 60 tooth pulley on the Tr8x8 lead screw" width="720">

- **Reason:** packaging on the arm. The centre drive was modelled and rejected.
- **What it changed:** pancake stepper beside the plate, 3:1 GT2 belt under a printed cover, left/right Tr8×8 lead screw with brass nuts.

### Built to be CNC machined, lighter where it can be

<img src="../images/scara-gripper/cnc-machined-gripper-plate-pockets.jpg" alt="CNC machined gripper base plate with weight saving pockets, milled floors and cut-back carriages" width="720">

- **Reason:** the parts are milled on my own machine; weight matters at the end of the arm.
- **What it changed:** R3 and R1 inside corners, tooth gaps for a 2 mm end mill, edge break 0.75 mm outside and 0.5 mm on holes, slots and counterbores, pocket rims treated as outside edges. Carriages cut back; an isogrid was tried and rejected as amateurish.

### M3 through-holes for custom finger attachments

<img src="../images/scara-gripper/gripper-custom-finger-attachment-v-pads.jpg" alt="3D printed V-pad attachments screwed under the gripper fingertips with M3 screws, above a steel rod" width="720">

- **Reason:** custom attachments, usable from either side.
- **What it changed:** replaced the insert holes in the gripping faces.

### Home switches at the real end of travel

<img src="../images/scara-gripper/j4-magnetic-home-hall-sensor.jpg" alt="J4 homing on the robot arm: magnet on a standoff lined up with an M12 hall sensor whose LED lights" width="720">

- **Reason:** range is the point of the arm.
- **What it changed:** the J2 switch moved from −155° to −166°, with the hard stop at −168°. J4 homes on a Ø8×5 magnet and an M12 hall sensor.

## Clamping ranges

| Finger set | Clamping |
|---|---|
| Bottom, inward | 0.2 – 60 mm |
| Top (after the 180° roll), inward | 60 – 120 mm |
| Bottom, outward | bores from about 37 mm |

From the model, ±1 mm. Jaw travel 30 mm per jaw, 8 mm per screw turn, 3:1 belt.

## What the AI agent did

<img src="../images/scara-gripper/gripper-clamping-range-live-gap.jpg" alt="Front view of the gripper jaws closing with a live gap readout between the fingertips" width="720">

- **Geometry by API, one small step at a time**, with the design parameters kept live: changing a finger length rebuilds the tip, the teeth, the mounting holes and every chamfer.
- **Measured, not assumed:** volumes, positions and feature health read back after each change. A wall check sampled every slot and counterbore outline at ≥ 1.5 mm.
- **Clearance:** jaw sweep at 0, 15 and 30 mm with full interference. The gripper rolled through 360° on the arm in 15° steps; the closest approach was 7.5 mm, motor against the lower arm.
- **Edge breaks by rule:** every convex edge classified by face loop and convexity, tooth edges detected and given 0.2 mm, refused edges retried at smaller sizes and reported.
- **Homing for the whole arm:** the hard end of travel measured per joint (and against J1 for J2), switches and sensors placed, trip, body and hard-stop angles reported together.
- **The demo film:** geometry exported face-tagged from Fusion, every moving part driven from the jaw travel per frame (lead 8 mm, 3:1 belt, screws turning in at their thread pitch), 1596 frames in Cycles. The readouts in the film are measured from the same values.

## Where the agent failed, and who caught it

| Failure | Caught by | Rule now |
|---|---|---|
| Rebuilt parts I had not asked about (the top fingers, the finger shape) | me | change only the named part; ask first |
| Missed a repeated point four times (length as a parameter per place) | me | restate a repeated point before building |
| Two screw rows 8 mm apart left 0.5 mm between counterbores | me, before its own wall check | wall check on every slot outline |
| Deleting old features silently removed corner fillets | me | check fillets by volume, not by feature health |
| Placed the J2 home switch 13° before the end of travel | me | trip 1–2° before the measured hard stop |
| Classed pocket rims as inside edges (0.5 instead of 0.75) | me | pocket rims count as outside edges |
| A heavy clearance check froze Fusion for 25 minutes; a timed-out check left a joint moved | the agent, on readback | named bodies only; reset joints after a timeout |
| Film: textures 1000× too fine, blur smeared across cuts, captions a third too small at 1080p | the agent, in frame review | review every pass in the real output |

## What this says about AI-assisted design

<img src="../images/scara-gripper/robot-gripper-chess-piece-pick.gif" alt="Robot gripper lowering its protruding fingertips between chess pieces and lifting a rook" width="560">

A prompt such as "design me a gripper" would not have produced this part. The two ranges, the flip, the protruding tip and the machining-driven geometry all came from knowing the robot, the mill and the job. What the agent added was throughput and checking: it kept ten design versions measured and consistent in two evenings, and it ran checks I would not have run by hand, such as a full roll sweep at every change and a wall check on every outline. The errors in the table were caught because I was there for every step.

## Limits

- One part, one engineer, one agent (Claude). No comparison with a human-only or agent-only design.
- Clamping force has not been calculated; the ranges come from the model (±1 mm).
- The film is a render from the CAD model, not footage of the built gripper.

## Related

- [The agent harness and the CNC-milled SCARA arm](../README.md): harness, CAM, machined parts.
- [heterogeneous-agent-teams](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams): model behaviour and agent teams.

<img src="../images/scara-gripper/scara-robot-gripper-dt3d.jpg" alt="SCARA robot gripper by DT3D with printed finger pads" width="720">
