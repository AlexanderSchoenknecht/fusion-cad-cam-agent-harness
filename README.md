# An agent harness for CAD and CAM in Autodesk Fusion: design, toolpath checks and a shared knowledge base

*28 December 2026, updated 29 December: both arms, both large pulleys and the two J1 plates are milled. Six parts machined so far, and the two arm joints have moved under joystick control.*

<table align="right"><tr><td width="400"><img src="images/robot-simulation-part-pick.gif" alt="Simulated robot arm reaches into a printer, grips a part and brings it out" width="400"><br><sub>The robot these parts are for. Motion recorded from the simulation, rendered in Blender. Not the real arm.</sub></td></tr></table>

**New, 1 January 2027: [Designing a robot gripper with an AI agent](scara-robot-gripper/README.md)** — a parallel gripper for this arm, two clamping ranges, what I decided and what the agent did.

**Question:** what does an AI agent need around it to get from a CAD model to a toolpath I would run on my mill?

**Method:** one harness drives Autodesk Fusion for both design and CAM. It has a registry of tools, reads the model back after every change, and shares a written manual with every model I use. I worked through a real job with it: four plate designs of a SCARA robot arm, in aluminium.

**Main results**

- **Six parts are cut.** The upper arm, 550 x 100 x 20 mm, on 24 December 2026. The lower arm, 500 x 100 mm, on 28 December. Both 100-tooth pulleys and the two J1 clamp plates on 29 December; the plates still need their slit and edge holes. The upper arm's two 70 mm seats for cross roller bearings were bored to size by hand adjustment, checked with bore gauges, and the bearings are installed.
- **The program covers more than the arms:** 67 operations in 11 setups. The calculated machine time was about 3 h 23 min before the last changes.
- **"Valid" does not mean correct.** In the first CAM session, eight toolpaths had no warning in Fusion and were wrong. A picture and the calculated machining time are now checked for every operation.
- **The manual is the part that lasts.** 492 linked pages, and any model can read and write them.

I don't publish the harness code. This post describes how it is built, what it measured and where it failed. It is an independent project, not affiliated with Autodesk.

<br clear="all">

## Who did what

| Step | Done by |
|---|---|
| CAM programming in Fusion | Claude, step by step with me |
| Tools, cutting values, workholding, decisions on the design | me |
| Simulation check of both arms | me |
| Boring the bearing seats to size, measuring | me, at the machine |
| Saving the file, posting G-code, running the machine | me or on my word; posting and machining always me |
| Design edits in the same harness | Claude and local models |

Local models have done design edits in this harness. They have not programmed CAM yet.

## The harness

| Layer | What it does |
|---|---|
| Connection | an add-in inside Fusion takes commands over the local network; it comes from the open-source [fusion360-mcp-server](https://github.com/faust-machines/fusion360-mcp-server) |
| Tool registry | 127 entries: 101 live, 16 that only propose, 8 known gaps, 2 blocked |
| Readback | after a change, the tool measures the model and returns numbers |
| Standards and known traps | 42 of my design rules and 135 API traps, the relevant ones placed in the prompt |
| Manual | the Fusion Vault, looked up when needed |

### CAD and CAM share it

CAM is not a second system. It uses the same connection, readback and manual. The live design tools are in front of the model from the start. The CAM entries are not, and are found by search when a job needs them.

CAM is also the younger half. It has three registered tools: two that only propose, and posting, which is blocked. The arm was programmed through the general scripting tool, following the CAM pages in the manual. The next step is to turn the scripts that worked into registered tools.

### Rules in code

- **Units:** the model works in millimetres. The conversion to Fusion's centimetres happens in one place.
- **Measure, then look:** numbers first, picture second. A part can look right and be wrong.
- **Repeats are stopped:** the same call with the same arguments is refused after the third time.
- **Claims are compared:** hole counts, diameters and materials in the final report are checked against the document.
- **Posting is blocked.** The agent stops at a calculated toolpath. It doesn't know the clamps on my table, so a human presses the button.

One warning from testing: the same impeller prompt on unchanged code scored 6, 3, 5, 4 and 5 out of 6. A single good run proves nothing.

## From my design to a consistent model

I designed the robot by hand first. Claude (Fable 5.1 and Opus 5.5) then redesigned it through the harness. The function came from my design. The redesign gave it proper form: consistent parameters, clear names, and my design standards applied as fixed steps of the process.

The difference showed further down the line. In the first export, parts had to be matched to robot joints by generic body numbers. In the redesigned export, a script assigns them by name. Joint limits were then measured by sweeping the actual part meshes until first contact, for example ±107.5° at the first joint.

## Case: SCARA arm plates

| Part | Calculated time | State on 29 December |
|---|---|---|
| Upper arm | 67.7 min | milled, bearings installed |
| Lower arm | 67.9 min | milled, bearing seat and pin hole bored |
| Two J1 plates | 35.1 min | flat side milled; slit and edge holes still to do |
| Carriage plate | 32.0 min | programmed |
| **Total of the four plate designs** | **202.7 min** | |
| Two 100-tooth pulleys, bolt holes | 0.6 min each | milled |

The times assume 5,000 mm/min rapids and 15 s per tool change. Clamping, flipping, zeroing and the repeated boring passes are not included. I plan with 20 % on top, about 4 h. The times were read on 23 December, before three operations were added to the lower arm.

The smaller plates are nested in the stock left over next to the two arms.

![Render of the robot arm on its column: both arm plates, both large pulleys and the two clamp plates at the column in blue, all other parts white](images/milled-parts-in-the-design.png)

*The design in Fusion. Blue: the parts machined so far. Rendered from the same document the toolpaths are in.*

![Left: the upper arm in the mill, covered in chips. Right: the finished arm in hand with both bearings installed](images/upper-arm-milling-and-finished.jpg)

*The upper arm during machining, and finished with both cross roller bearings installed.*

![Toolpaths on part of the upper arm in Fusion: outline, stand-off pockets and one bearing seat](images/upper-arm-toolpaths.png)

*Toolpaths of the upper arm, one end shown. Blue is cutting, yellow is rapid movement, green is the stock.*

### The bearing seats: where the program stops

<table align="right"><tr><td width="370"><img src="images/upper-arm-bored-seats.jpg" alt="The machined upper arm held in front of the mill, with both bearing seats still empty" width="370"><br><sub>Both seats of the upper arm before the bearings went in.</sub></td></tr></table>

The two 70 mm seats hold cross roller bearings, so diameter and concentricity decide whether the joint works. I chose a boring head over interpolating the circle with an end mill for that reason.

In the program this is the simplest operation of the part: the end mill leaves 0.5 mm, then a plain drilling cycle moves the boring head down and up. The cycle knows nothing about the final diameter. That is set on the head itself:

1. Run the cycle.
2. Measure the seat with a bore gauge.
3. Adjust the cutting offset on the boring head by hand.
4. Run the same G-code again, creeping up on the target, slightly under the nominal size.

I took my time with it. An agent can write this cycle, but the result depends on someone standing at the machine with a gauge. The operation needs a person by design, and a toolpath marked as finished doesn't show that.

<br clear="all">

![Close-up of the roughing toolpath in a bearing seat](images/bearing-seat-toolpath.png)

*The end mill roughs the seat and leaves 0.5 mm. The boring head takes the rest, by hand adjustment.*

### Second part: the lower arm

The lower arm has one 52 mm bearing seat and a 20 mm pin hole, both finished with the boring head. Before cutting, I went through the program with Claude again. Three things changed:

- **The pin hole had no material left for boring.** The existing toolpath milled it to full size. Claude found this when I asked for boring clearance on both holes. The finishing pass is now split, and the pin hole keeps 0.3 mm per side.
- **Boring values came from the first arm.** Same cutting speed and same plunge feed. Only the spindle speed was recalculated for the diameter: 1,627 rpm at 70 mm, 2,190 rpm at 52 mm and 5,694 rpm at 20 mm, as programmed. **At the machine I ran every bore at 1,000 to 1,400 rpm instead** and adapted the feed, because my boring head is not balanced. The calculation was right on paper and wrong for this tool.
- **Smaller pecks for the 6 mm end mill.** I reduced the peck depth from 1.5 to 0.75 mm to go easier on the tool.

<table><tr>
<td><img src="images/lower-arm-boring-head-measuring.jpg" alt="Boring head above the bearing seat of the lower arm, with a telescoping gauge and a calliper lying on the plate" width="466"><br><sub>Between two boring passes. The calliper reads 51.34 mm: the end mill leaves 51 mm, and the seat is 52 mm nominal.</sub></td>
<td><img src="images/lower-arm-clearing-chips.gif" alt="Compressed air blows chips off the milled underside of the lower arm, still in the vises" width="300"><br><sub>The underside of the lower arm after milling.</sub></td>
</tr></table>

![Both milled arms on the bench, one carrying two motors with pulleys and belts](images/both-arms-on-the-bench.jpg)

*Both milled arms on the bench, with motors, pulleys and belts in place.*

### Third and fourth: the pulleys and the J1 plates

<table align="right"><tr><td width="300"><img src="images/pulley-drilling-bolt-holes.gif" alt="A small drill pecks bolt holes into a toothed pulley clamped on the mill table" width="300"><br><sub>Drilling the bolt holes. The hole in the side of the pulley is one of the two set-screw channels.</sub></td></tr></table>

**Pulleys.** The two 100-tooth pulleys are bought parts. They needed six bolt holes with counterbores to mount on the inner race of the bearing. I indicated the zero off the 20 mm bore. Two set screws run through the hub along X and Y, so the bolt pattern had to stay clear of them.

- Six holes at 60° against two channels at 90° can't miss both. Turned by 15°, the nearest holes sit 3.62 mm to the side of a channel.
- Claude calculated that a hole would break into the channel by 0.5 to 1 mm with M5 or M6 set screws, and that each degree of clamping error costs another 0.24 mm.
- We tried four bolts to avoid it. I went back to six: the set screws are short, and the pattern stays symmetrical.
- The channels got clipped, as calculated. It works.

![Render of the pulley on the arm, with six bolt holes around the centre bore, the belt and a motor mount](images/pulley-bolt-pattern-render.png)

*The bolt pattern in the design, turned 15° off the set-screw axes.*

<br clear="all">

**J1 plates.** The two clamp plates are nested in the stock behind the lower arm and held by tabs while the outline is cut. Before cutting, I moved the zero point and looked at the tabs again:

- One tab held nothing. The stock ended 5 mm past the plate, and the 6 mm cutter needs 6.2 mm. The slot broke out of the stock, so there was no material left for the tab to hold on to.
- Tabs towards the thin wall between the two plates were removed as well. That wall is cut free on both sides.
- Now one side stays clean and the other sides carry two tabs each. The triangular tabs, 6 mm wide and 3 mm high, held.

![Render of the two blue clamp plates at the column with the large pulley between them](images/j1-clamp-plates-render.png)

*The two J1 plates at the column, with the second pulley between them.*

### First motion: the milled SCARA arm under ROS 2 joystick control

<table align="right"><tr><td width="300"><img src="images/arm-moving-under-joystick-control.gif" alt="CNC-milled SCARA robot arm: two aluminium arm links with belts, pulleys and two stepper motors swing back and forth on a workbench" width="300"><br><sub>Both joints moving on the bench, 29 December.</sub></td></tr></table>

On the evening of 29 December the milled parts moved for the first time. Both arms, both pulleys, the belts and the two stepper motors are assembled and clamped to the bench, and I jogged the two joints with a joystick.

- **The control software was there before the parts.** ROS 2 with MoveIt, my own firmware on a Teensy 4.1 and the stepper drivers were built and tested months earlier, against the simulation and against bare motors.
- **The joystick drives the joints directly,** and RViz shows the model following the real arm on the screen.
- **Nothing in the design had to change for it.** The bearing seats, the bolt patterns and the belt line came off the mill as programmed. The one correction was a printed spacer, shortened by 1.3 mm so the belt runs true.

This is two joints on a bench. The column, the vertical axis and the gripper aren't built yet.

<table><tr><td width="300"><img src="images/joystick-jog.gif" alt="Joystick jog of the SCARA robot arm with ROS 2 and RViz: a hand moves a joystick in the foreground; in the background the arm swings on the bench and a screen shows the robot model" width="300"><br><sub>Joystick in the foreground, the arm on the bench and RViz on the screen behind it.</sub></td></tr></table>

<br clear="all">

### What went wrong

| What happened | Fusion's status | Caught by | Rule now |
|---|---|---|---|
| Slot contour cut on the outside of the wall | valid | me, on screen | look at a picture before reporting |
| Bearing seat cleared everything around the circle | valid | me and a picture; the time gave it away too: 368 min for a job of about 12 | select round pockets by face, not by edge |
| Facing pass milled a boss away | valid | machining time: 1.1 min, far too short | give the pocket its real boundary and islands |
| End mill plunged deep into solid | valid | me, in simulation | use the deep-drilling cycle for plunges |
| Chamfer skipped both ends of every slot | valid | picture | picture of every chamfer |
| CAM started on an old copy of the lower arm | valid | me | list every match with size and position first |
| Claude made up two tool numbers for the boring head | valid | me, reading its report | only tool numbers from my tool library; ask if one is missing |
| A tab on a nested plate had no stock to hold on to | valid | me, after moving the zero point; Claude found which tab | a tab needs stock on both sides: compare the stock margin with the cutter diameter |
| Drilling refused with "No holes to drill" after a model change | error, selections correct | Claude, after several wrong attempts | Manufacture was working on the old model: switch to Design and back, then regenerate |
| Claude hid most of the assembly to tidy my view and reported it done without looking | none | me, on screen | a changed view is checked by picture, like a toolpath |

![Two views of the same bearing seat: first with toolpaths all around the outside of the part, then with circles inside the seat only](images/seat-wrong-and-corrected.png)

*The bearing seat operation from the second row. Left: the cutter clears everything around the part and leaves the seat alone. Right: after selecting the seat by its face.*

The tool numbers could have done damage. The number tells the machine which length offset to use, and no toolpath picture shows that it is wrong.

The machining time turned out to be a cheap test. If a pocket should take 12 minutes and Fusion says 368, the cutter is in the wrong place.

These checks don't replace simulation. On day two I still found a move there that no warning showed: the cutter left a narrow groove sideways, into solid metal, at full depth.

## The Fusion Vault

The manual is a folder of linked Markdown notes. It follows [Andrej Karpathy's LLM wiki idea](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): sources stay untouched, and the models maintain the pages compiled from them.

| Section | Pages |
|---|---|
| Tools, one page each | 138 |
| Known API traps | 135 |
| Lessons from sessions | 92 |
| My design standards | 42 |
| Parts | 23 |
| Techniques | 21 |
| Operations | 20 |
| CAM | 17 |
| Harness | 4 |
| **Total** | **492** |

What keeps it usable:

- **Every page has a trust level:** 398 measured, 46 confirmed by me, 48 unverified. A model may write anything, but it can't raise the level without naming the evidence.
- **Every tool is a link.** A tool page shows which parts used it and what went wrong there.
- **Nothing is deleted.** Old statements are marked as replaced, and earlier versions are kept.
- **A check finds** broken links, orphan pages and missing fields.
- **[Graphify](https://github.com/Graphify-Labs/graphify)** turns the links into a graph a model can query: 535 nodes, 2,570 links.

After a session, the agent writes back what was measured. The CAM playbook started that way and was used for the next plates of the same job.

## Links across vaults

Design knowledge doesn't sit in one place. A product note in the business vault and a part page in the Fusion Vault can describe the same coupling without knowing about each other.

EmbeddingGemma 2 compares notes by meaning across five vaults. It runs on the CPU of a ThinkPad and answers a short query in about 0.1 s.

- First pass: 3,764 notes.
- 113 close pairs across vaults were checked, and 93 were linked.
- Changed notes are embedded again every hour.
- For CAD jobs, titles of up to three close Fusion pages go into the task brief.

**Not measured yet:** whether these links lead to better parts. For now they help models find standards and earlier designs.

## Limits

- Six machined parts of four designs, one machine, one material.
- The first motion was two joints jogged by hand on a bench. No positions were measured, so it says nothing yet about accuracy or repeatability.
- Claude did not check the pulley toolpaths or the reworked tabs by picture before they were cut.
- The bearing seats were measured with bore gauges at the machine, but I haven't recorded the final readings here. Real machining time was not logged either.
- CAM was done with a frontier model and an experienced machinist beside it. This is not evidence of autonomous CAM.
- No comparison yet of the same job with and without the manual.

## Roadmap

1. **Recipe encyclopedia.** I have years of my own CAM files. The plan is to extract tool, material, strategy and settings, and store them as pages in the vault.
2. **Training data.** The same recipes become examples for a LoRA, a small add-on trained on top of a local model. The test is whether it chooses closer to how I would than the same model with the encyclopedia alone.
3. **Registered CAM tools,** starting with the read-only checks.
4. **Local models on CAM,** on parts I have already programmed, so there is something to compare with.

None of these four is built yet.

## Related

- [Designing a robot gripper with an AI agent](scara-robot-gripper/README.md): the SCARA gripper, engineer and agent.
- [Heterogeneous agent teams on local hardware](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams): model behaviour, roles, team against single model
- [48 GB of VRAM on an old X99 board](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build): the machine behind most of the local models

## Licence

Text and data: [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Use and adapt them as you like, with credit to Alexander Schoenknecht and a link to this repo.
