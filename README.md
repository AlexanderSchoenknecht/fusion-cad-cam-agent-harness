# An agent harness for CAD and CAM in Autodesk Fusion: design, toolpath checks and a shared knowledge base

*28 December 2026. One part machined so far.*

![Left: the upper arm in the mill, covered in chips. Right: the finished arm in hand with both bearings installed](images/upper-arm-milling-and-finished.jpg)

*The upper arm during machining, and finished with both cross roller bearings installed.*

**Question:** what does an AI agent need around it to get from a CAD model to a toolpath I would run on my mill?

**Method:** one harness drives Autodesk Fusion for both design and CAM. It has a registry of tools, reads the model back after every change, and shares a written manual with every model I use. I worked through a real job with it: four plate designs of a SCARA robot arm, in aluminium.

**Main results**

- **One part is cut.** The upper arm, 550 x 100 x 20 mm, was milled on 24 December 2026. Its two 70 mm seats for cross roller bearings were bored to size by hand adjustment, checked with bore gauges, and the bearings are installed.
- **The program covers more than that part:** 61 operations in 10 setups, about 3 h 23 min of calculated machine time.
- **"Valid" does not mean correct.** In the first CAM session, eight toolpaths had no warning in Fusion and were wrong. A picture and the calculated machining time are now checked for every operation.
- **The manual is the part that lasts.** 490 linked pages, and any model can read and write them.

I don't publish the harness code. This post describes how it is built, what it measured and where it failed. It is an independent project, not affiliated with Autodesk.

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

![Simulated robot arm reaches into a printer, grips a part and brings it out](images/robot-simulation-part-pick.gif)

*Motion recorded from the robot simulation and rendered in Blender. This is a simulation, not the real arm.*

## Case: SCARA arm plates

| Part | Calculated time | State on 28 December |
|---|---|---|
| Upper arm | 67.7 min | milled, bearings installed |
| Lower arm | 67.9 min | programmed and simulated |
| Two J1 plates | 35.1 min | programmed, slit cut still missing |
| Carriage plate | 32.0 min | programmed |
| **Total** | **202.7 min** | |

The times assume 5,000 mm/min rapids and 15 s per tool change. Clamping, flipping, zeroing and the repeated boring passes are not included. I plan with 20 % on top, about 4 h.

The smaller plates are nested in the stock left over next to the two arms.

![Toolpaths on part of the upper arm in Fusion: outline, stand-off pockets and one bearing seat](images/upper-arm-toolpaths.png)

*Toolpaths of the upper arm, one end shown. Blue is cutting, yellow is rapid movement, green is the stock.*

### The bearing seats: where the program stops

The two 70 mm seats hold cross roller bearings, so diameter and concentricity decide whether the joint works. I chose a boring head over interpolating the circle with an end mill for that reason.

In the program this is the simplest operation of the part: the end mill leaves 0.5 mm, then a plain drilling cycle moves the boring head down and up. The cycle knows nothing about the final diameter. That is set on the head itself:

1. Run the cycle.
2. Measure the seat with a bore gauge.
3. Adjust the cutting offset on the boring head by hand.
4. Run the same G-code again, creeping up on the target, slightly under the nominal size.

<img src="images/upper-arm-bored-seats.jpg" alt="The machined upper arm held in front of the mill, with both bearing seats still empty" width="420">

*Both seats before the bearings went in.*

I took my time with it. An agent can write this cycle, but the result depends on someone standing at the machine with a gauge. The operation needs a person by design, and a toolpath marked as finished doesn't show that.

![Close-up of the roughing toolpath in a bearing seat](images/bearing-seat-toolpath.png)

*The end mill roughs the seat and leaves 0.5 mm. The boring head takes the rest, by hand adjustment.*

### What went wrong

| What happened | Fusion's status | Caught by | Rule now |
|---|---|---|---|
| Slot contour cut on the outside of the wall | valid | me, on screen | look at a picture before reporting |
| Bearing seat cleared everything around the circle | valid | me and a picture; the time gave it away too: 368 min for a job of about 12 | select round pockets by face, not by edge |
| Facing pass milled a boss away | valid | machining time: 1.1 min, far too short | give the pocket its real boundary and islands |
| End mill plunged deep into solid | valid | me, in simulation | use the deep-drilling cycle for plunges |
| Chamfer skipped both ends of every slot | valid | picture | picture of every chamfer |
| CAM started on an old copy of the lower arm | valid | me | list every match with size and position first |

![Two views of the same bearing seat: first with toolpaths all around the outside of the part, then with circles inside the seat only](images/seat-wrong-and-corrected.png)

*The bearing seat operation from the second row. Left: the cutter clears everything around the part and leaves the seat alone. Right: after selecting the seat by its face.*

The machining time turned out to be a cheap test. If a pocket should take 12 minutes and Fusion says 368, the cutter is in the wrong place.

These checks don't replace simulation. On day two I still found a move there that no warning showed: the cutter left a narrow groove sideways, into solid metal, at full depth.

## The Fusion Vault

The manual is a folder of linked Markdown notes. It follows [Andrej Karpathy's LLM wiki idea](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): sources stay untouched, and the models maintain the pages compiled from them.

| Section | Pages |
|---|---|
| Tools, one page each | 138 |
| Known API traps | 135 |
| Lessons from sessions | 91 |
| My design standards | 42 |
| Parts | 22 |
| Techniques | 21 |
| Operations | 20 |
| CAM | 17 |
| Harness | 4 |
| **Total** | **490** |

What keeps it usable:

- **Every page has a trust level:** 396 measured, 46 confirmed by me, 48 unverified. A model may write anything, but it can't raise the level without naming the evidence.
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

- One machined part, one machine, one material.
- The bearing seats were measured with bore gauges at the machine, but I haven't recorded the readings here. Real machining time was not logged either.
- CAM was done with a frontier model and an experienced machinist beside it. This is not evidence of autonomous CAM.
- No comparison yet of the same job with and without the manual.

## Roadmap

1. **Recipe encyclopedia.** I have years of my own CAM files. The plan is to extract tool, material, strategy and settings, and store them as pages in the vault.
2. **Training data.** The same recipes become examples for a LoRA, a small add-on trained on top of a local model. The test is whether it chooses closer to how I would than the same model with the encyclopedia alone.
3. **Registered CAM tools,** starting with the read-only checks.
4. **Local models on CAM,** on parts I have already programmed, so there is something to compare with.

None of these four is built yet.

## Related

- [Heterogeneous agent teams on local hardware](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams): model behaviour, roles, team against single model
- [48 GB of VRAM on an old X99 board](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build): the machine behind most of the local models

## Licence

Text and data: [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Use and adapt them as you like, with credit to Alexander Schoenknecht and a link to this repo.
