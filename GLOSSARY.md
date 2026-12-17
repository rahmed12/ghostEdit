# Video Editing

A staged workflow for turning raw talking-head and screen-recorded footage into an edited short-form vertical video, with a human review gate at each stage.

## Language

### Inputs

**Video**:
One piece of content being edited, from **Raw Footage** to **Final Render**. Everything produced along the way belongs to exactly one Video.
_Avoid_: Project, job, edit

**Raw Footage**:
The unedited recording(s) a **Video** starts from: a vertical screen recording or phone recording.
_Avoid_: Source, clip, input

**Reference**:
An existing video whose look or sound the **Video** should imitate.
_Avoid_: Inspiration, example

**Creative Direction**:
The few sentences describing the intended vibe of a **Video**, usually pointing at **References** or a **Template**.
_Avoid_: Brief, prompt

### Stages

**Rough Cut**:
The **Raw Footage** with dead air and filler words removed. It fixes timing only and has no graphics or sound effects.
_Avoid_: First cut, trim, assembly

**Filler Word**:
A spoken word with no meaning (um, uh) that the **Rough Cut** removes.

**Take**:
One spoken attempt at a line in the **Raw Footage**.
_Avoid_: Attempt, try

**Retake**:
A group of **Takes** of the same line. It is flagged for the user to resolve, never cut automatically, unless the user says "keep this take" right after one **Take**.
_Avoid_: Duplicate, repeat

**Spoken Marker**:
An instruction the user says aloud while recording, always starting with the **Wake Phrase**. It is never part of the finished **Video**.
_Avoid_: Command, cue, voice tag

**Wake Phrase**:
The fixed words ("hey robot") that begin every **Spoken Marker**, so markers can't be confused with normal speech.
_Avoid_: Trigger word, hotword

**Storyboard**:
The **Beats** of a **Video**, each shown as a description and a few still frames, reviewed before anything is rendered as video.
_Avoid_: Plan, outline

**Beat**:
A stretch of the approved **Rough Cut**, a few seconds long, with one on-screen idea. It is tied to its words, not to fixed times.
_Avoid_: Scene, segment, shot

**Transition**:
A visual effect that spans the boundary between two adjacent **Beats**.
_Avoid_: Wipe, cut

**Captions**:
On-screen words that follow the speech across the whole **Video**, independent of **Beats**.
_Avoid_: Subtitles

**Note**:
A user comment pinned to an exact second of a **Video** (and so to a **Beat**). It is open until Claude applies it.
_Avoid_: Comment, feedback, annotation

### Reuse

**Aspect Ratio**:
The frame shape of a **Video** (9:16, 16:9, 1:1, 4:5), chosen when the **Video** is set up. **Templates** and layouts are made for one Aspect Ratio.
_Avoid_: Orientation, format

**Clip**:
A **Video** made from a time range of another finished **Video**. It has the same **Aspect Ratio** as its source or, for a 16:9 source, 9:16.
_Avoid_: Short, cutdown, excerpt

**Template**:
A saved look and sound for **Videos**: caption style, colors, fonts, graphic components and **Sound Library** picks. It is refined over successive **Videos**.
_Avoid_: Style, preset, theme

**Hook**:
One alternative opening of a **Video**, spoken separately during recording. The rest of the **Video** (the body) is shared across Hooks.
_Avoid_: Intro, opener

**Variant**:
An alternate version of a finished **Video** with a different **Hook** and/or color palette, sharing everything else.
_Avoid_: Version, copy, remix

**Render Profile**:
A named set of output settings for a platform (size, frame rate, quality, loudness) used for a **Final Render**.
_Avoid_: Preset, export settings

**Sound Library**:
The small set of sound effects the user has approved. These are the only sounds Claude may use.
_Avoid_: SFX pack, sound bank

**Approval**:
The user's explicit sign-off that ends a stage. Nothing downstream is built or rendered until the stage before it has an Approval.
_Avoid_: Sign-off, accept

**Final Render**:
The finished, full-quality output of a **Video**.
_Avoid_: Export, deliverable
