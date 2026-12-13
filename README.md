# What Returns to Us

**Jingyuan Yang** · M.S. Computational Design Practices, Columbia GSAPP · Review 3: Propose, Fall 2026

![What Returns to Us, home page](cover.jpg)

**Live site:** [What Returns to Us](index.html) · **Final review deck:** [What-Returns-to-Us-Review3.pptx](LINK-TO-SHARED-DRIVE)

---

## a. Project Brief

When a machine reads what we keep, its version is shaped by what it has seen most and what it can measure. *What Returns to Us* asks: when an AI reads a person's return to a meaningful object, how does that reading change what the person remembers?

## b. Project Description

Most people have one object they keep going back to: a mended toy, a ticket, a tool. Twelve friends each chose one, and each said one sentence about it. Each object was scanned into a point-cloud room. In AR the participant returns to the room three times. A model watches where their gaze and hands go and writes its own reading of what the object means. That reading is placed back into the room as a spatial edit, and the participant replies to it.

What is at stake is authorship over memory. AI systems already caption photographs, summarise diaries and suggest "memories" on our phones. Their readings feel neutral, but they follow from training data and from what a sensor can count. *What Returns to Us* keeps both versions side by side: the person's sentence and the model's reading. The interval between visits stays visible, so the drift between the two can be studied rather than hidden.

The project works at three scales:
- the object in the hand;
- the room as a field of attention;
- an atlas of twelve rooms, the star map.

It proposes a practice for the built environment in which spatial records of personal places are made and reread with the people they belong to.

## c. Computational Methods

The workflow turns one return into a rebuilt room in six steps:

- **Capture:** photogrammetry and LiDAR scans are sampled into point clouds by surface area. Colour is taken from the textures.
- **Fixation:** the head-mounted gaze signal at 60 Hz is segmented with velocity-threshold identification (I-VT) into fixations on scene regions.
- **Regions:** in each scan, the three regions holding the most attention are selected and checked against hand contact.
- **Reading:** the model scores competing hypotheses about the object with a softmax over the evidence. Confidence is kept as a value, not hidden.
- **Edition:** the winning reading is written into the room as a spatial edit, eased with a smoothstep falloff.
- **Reply:** the participant's reply re-ranks the hypotheses.

The *locating instrument* uses constrained stochastic sampling. A bearing selects fragments within a window, and weights fall off with angular distance and with repeated visits. Each draw is therefore a reconstruction, never a retrieval. These methods matter because each one is a point where measurement becomes interpretation. Exposing the parameters shows where a model's reading is decided.

## d. Design Methods

The approach is **critical and speculative**, not problem-solving. *What Returns to Us* does not try to make AI memory more accurate. It stages the moment a machine's account meets a person's own, so that the gap can be seen and argued with.

Using the Forms of Practice framework:
- **Modes of design:** *critique*, *experiential* and *participatory*.
  - Critique: the model's reading is shown as one reception among others, never the record.
  - Experiential: the reading is met in space, by walking and looking, not read as a caption.
  - Participatory: participants choose the object, keep the final reply, and decide how their memory appears.
- **Modes of computation:** *generating* (point-cloud rooms and spatial edits), *simulating* (the gaze and reading pipeline) and *mapping* (the register, the return map and the star map).

The practice this makes possible is design research in which data collection is a revisitable encounter, not extraction.

## e. System Diagram

```
INPUTS                      OPERATIONS                               OUTPUTS
object + one sentence  ─┐
3D scan of the place   ─┼─▶ point-cloud room ─▶ AR return (×3) ─▶  encounter register
gaze · hands · dwell   ─┘        │                  │               (readings across visits)
                                 ▼                  ▼
                        regions of attention ─▶ model hypotheses ─▶ spatial edit in the room
                                                    ▲                       │
                                                    └──── participant reply ◀┘
                                                                     ▼
                                                     return map · star map (12 rooms)
```

The full diagram is on the Process page and on Plate 03 (Technical workflow) of the site.

## f. Precedents

- **The Legible City**, Jeffrey Shaw and Dirk Groeneveld.
  - Relation: a cyclist moves through streets built from letters, so text belongs to position. In *What Returns to Us*, a sentence likewise belongs to a place in a room.
  - Difference: Shaw's text is authored in advance; ours is written by a model during the visit.
- **Homemade**, Heba Khalifa.
  - Relation: sitters co-direct how their experience is staged. This informs participant authorship over which object is recorded and how it appears.
- **FRAMERATE: Pulse of the Earth**, ScanLAB Projects.
  - Relation: repeated scans make the interval between visits visible.
  - Difference: we keep a later *interpretation* distinct from a measured change.
- **Boreal Dreams**, Jakob Kudsk Steensen.
  - Relation: fieldwork becomes an environment with its own light and pace. It is a model for meeting research spatially.
- **Feral Atlas**, Tsing, Deger, Keleman Saxena and Zhou (eds.).
  - Relation: readers move between landscape and single encounters. The star map borrows this shift of scale.
- **100 Lost Species**, Immersive Garden and 60fps.
  - Relation: a clock gives loss a duration. The instrument's turn gives searching a gesture.
- **David Whyte Experience**, Immersive Garden.
  - Relation: poems unfold in painted landscapes. It suggests how a line of writing can appear while crossing a room.

## g. Sequence of Steps (Storyboard)

0. **Capture:** a participant names an object and says one sentence; the place is scanned.
1. **Return:** they revisit the point-cloud room in AR, and gaze and hands are recorded.
2. **Hypotheses:** the model ranks what the object might mean.
3. **Edition:** the leading reading appears in the room as a spatial change.
4. **Reply:** the participant answers, and the model's ranking shifts.
5. **Atlas:** all twelve rooms are read together on the return map and star map.

## h. Proof of Concept

The proof of concept is the working website (open `index.html` in Chrome):

- **Project:** the twelve receivers, the concept of a receiver, and one full case (Lu Yi).
- **Register:** readings across visits, viewing slices with gaze peaks, interactions, collectors, gaze log and memory changes for all twelve participants.
- **Process:** the full path from evidence to a room that keeps both readings.
- **Plates:**
  1. taxonomy;
  2. research framework (study protocol);
  3. technical workflow;
  4. algorithms;
  5. encounter site;
  6. data processing;
  7. hypotheses;
  8. return map.
- **Instrument:** constrained sampling of fragments.
- **Star map:** the twelve point-cloud rooms as one atlas.

## i. Data

- **Point clouds:** the author's own scans, plus credited Sketchfab models sampled into point clouds (≈200,000–300,000 points each, with colour and normals). Sketchfab models are user-uploaded under their individual licences; credits are kept with each scene.
- **Participant sentences:** twelve objects and twelve sentences from friends who agreed to take part.
- **Gaze, readings and replies:** scripted for this demonstration, following the protocol on Plate 02. Real sessions are planned for Colloquium 3.
- **Reference images:** Wikimedia Commons, museum catalogues and project archives, credited in place.
- **Politics:** gaze and dwell are intimate data. They measure attention, not meaning. The project treats every model output as a reading, never as the person's memory, and participants keep the last word.

## j. Materials / Sensors

- Head-mounted AR headset with eye tracking (gaze at 60 Hz) and hand tracking.
- Phone LiDAR / photogrammetry for scanning.
- Point-cloud processing in Python (trimesh, NumPy).
- The web build uses Three.js / WebGL. Algorithms are listed in section c.

## k. Annotated Bibliography

1. **Paul Fry, "The Social Permeability of Reader and Text,"** Open Yale Courses, ENGL 300, Lecture 16.
   Through Jauss, meaning lives in the horizon a reader brings. *What Returns to Us* extends this to a person revisiting an object.
2. **Henri Bergson, *Matter and Memory*, Chapter I.**
   Memory participates in present perception. An earlier encounter shapes how someone sees a bed or a doorway today.
3. **Paul Ricœur, *Time and Narrative*** (via the Internet Encyclopedia of Philosophy).
   A life becomes legible when it is told again. This is why each version a participant sees is recorded.
4. **Dario D. Salvucci and Joseph H. Goldberg, "Identifying Fixations and Saccades in Eye-Tracking Protocols,"** *Proc. ETRA*, 2000.
   It defines the velocity-threshold (I-VT) method used to segment gaze into fixations.
5. **Emily M. Bender, Timnit Gebru, Angelina McMillan-Major and Shmargaret Shmitchell, "On the Dangers of Stochastic Parrots,"** *FAccT*, 2021.
   A model's output reflects what it has seen most. This is the bias *What Returns to Us* makes visible in its readings.
6. **Kate Crawford and Trevor Paglen, "Excavating AI: The Politics of Images in Machine Learning Training Sets,"** 2019.
   Classification is never neutral. It grounds the refusal to let a model's label stand as the meaning of an object.
7. **Sherry Turkle (ed.), *Evocative Objects: Things We Think With*,** MIT Press, 2007.
   Personal objects carry thought and memory. It is the basis for choosing one kept object per participant.

## Next: Colloquium 3

- **Data:** more participants and richer, real sessions.
- **Algorithm:** a model that reads with doubt and shows its own bias in re-reading memory.
- **Form:** spatial forms for what a memory holds but does not say, its sensory and ineffable side.
