# How Clipy Local Picks Moments

Clipy Local identifies important moments in a screen recording and selects frames worth capturing as screenshots.

It uses two kinds of evidence:

1. **Interaction evidence:** What the user does with the mouse, keyboard and drawing tools.
2. **Spoken cues:** What the user says while recording, interpreted by an optional AI model.

The interaction rules work locally and do not require an AI model. Spoken-cue analysis is optional.

## 1. Interaction-Based Moment Detection

Clipy examines interaction events to understand where the user's attention is focused.

### Hold-Control Highlights

Holding the Control key while recording creates a highlight, also called a *flare*.

- A flare must last at least **400 ms** to become a standalone moment.
- A **120 ms grace period** is used when detecting the highlight gesture.
- A short Control tap is treated as an accidental press.

### Pen Strokes

When the user draws using annotation tools, Clipy treats the strokes as evidence of an important area.

- Nearby pen strokes are grouped together.
- Consecutive strokes separated by no more than **2,500 ms** can belong to the same drawing.
- The drawing is represented by an anchor point based on its position.

### Click Clusters

Repeated clicks close together can indicate an important part of the screen.

| Parameter | Threshold | Description |
|---|---:|---|
| Click cluster time gap | 1,500 ms | Maximum time gap between consecutive clicks |
| Click cluster radius | 28 px | Maximum distance used to group nearby clicks |

Click clusters can also include accessibility labels, helping identify the element that was clicked.

### Pointer Rests

When the pointer stays near the same position, Clipy treats it as a possible sign of attention.

| Parameter | Threshold | Description |
|---|---:|---|
| Hover radius | 28 px | Maximum pointer movement radius |
| Minimum hover duration | 900 ms | Minimum time required to detect a pointer rest |
| Standalone hover duration | 2,000 ms | Minimum duration for an independent hover moment |

A short pointer movement does not automatically become an important moment.

## 2. What the AI Model Adds

Interaction rules can identify where a user clicks, draws or pauses. However, they cannot fully understand what the user is saying.

When a model provider is configured, Clipy can also analyse the transcript and compacted cursor context.

For example, spoken phrases such as:

- "This button is not working."
- "It breaks here."
- "Look at this section."

can provide additional context for selecting important moments.

The model produces spoken cues. Clipy then combines these cues with interaction evidence using deterministic fusion rules.

The model is optional. Without it, Clipy still identifies moments using local interaction rules.

## 3. How the Evidence Comes Together

Clipy combines spoken cues with clicks, pointer rests, highlights and drawings.

The fusion process uses additional thresholds to decide whether interactions belong to a spoken cue or should become separate moments.

| Parameter | Threshold | Description |
|---|---:|---|
| Clicks before a spoken cue | 3,000 ms | Time window before a cue |
| Clicks after a spoken cue | 5,000 ms | Time window after a cue |
| Maximum pointer speed | 180 px/s | Above this, the pointer is considered to be travelling |
| Fallback sample gap | 600 ms | Maximum time gap for a fallback pointer sample |
| Interaction deduplication window | 2,000 ms | Prevents nearby interactions from creating duplicate moments |
| Drawing cluster gap | 2,500 ms | Groups nearby pen strokes |

If an interaction is already represented by an existing moment, Clipy avoids creating an unnecessary duplicate.

The final moments are ordered by timestamp. Each moment can contain:

- `timestamp_ms`: When the moment is relevant.
- `frame_at_ms`: The instant used to capture the screenshot.
- `reason`: Why the moment was selected.
- `source`: The type of evidence that produced the moment.

The available sources include `spoken`, `fused`, `flare`, `draw`, `click` and `hover`.

The plan contains at most 96 moments.

## 4. Example AREC Excerpt

The following simplified example illustrates a moment and its associated screenshot frame in a recording.

```text
## Transcript

[00:05.000 - 00:07.000] This button is not working.

## Moments

### 00:06.000
- Source: fused
- Reason: A spoken cue and nearby interaction indicate an important moment.
- Frame timestamp: 00:06.000
- Frame: frames/000006.jpg
```

This is an illustrative excerpt, not a real recording.

The moment identifies the relevant point in the recording, while the frame reference identifies the screenshot associated with it.

## 5. Where These Rules Are Implemented

The moment-selection logic is implemented in both TypeScript and Rust.

**TypeScript implementation:**

- `packages/moments/src/generated/keyMomentsCursorContext.ts`
- `packages/moments/src/generated/keyMomentsFusion.ts`

**Rust implementation:**

- `desktop/src-tauri/crates/clipy-local-moments/src/evidence.rs`
- `desktop/src-tauri/crates/clipy-local-moments/src/fusion.rs`

The TypeScript files shown above are generated files. They are synced from the monorepo source and should not be edited directly.

The Rust implementation in Clipy Local follows the TypeScript planner's behaviour. The thresholds documented in this guide match the corresponding implementation constants.

---

Clipy Local combines what users do with what they say to identify meaningful moments and select useful screenshots. Its basic interaction rules work locally, while an optional model can add context from spoken cues.
