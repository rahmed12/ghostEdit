# Render each Beat and Transition as its own clip

The edit is rendered as one clip per **Beat**, plus one short clip for each cross-beat **Transition**, and FFmpeg joins the clips into the **Video**. We don't render the whole timeline as one composition. This way, applying a **Note**, swapping a **Hook** for a **Variant**, or cutting a same-aspect **Clip** re-renders only the affected Beats and their neighbouring Transitions, not the whole Video. Without that, every change costs a full render.

## Considered Options

- **One full-timeline composition**: the simplest to author, and transitions anywhere are free, but every change re-renders everything. Rejected because iterating is most of the work.
- **Per-beat clips with transitions inside the incoming Beat only**: simpler, but it can't do effects that span two Beats.

## Consequences

- Hard cuts are the default between Beats. A cross-beat Transition is its own clip, so changing Beat N also re-renders the Transitions on either side of it.
- Captions are a separate layer across the whole Video, so they don't depend on Beat boundaries.
