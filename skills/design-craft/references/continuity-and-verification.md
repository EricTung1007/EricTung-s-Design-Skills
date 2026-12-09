# Continuity and verification

Read for complex interaction work, animation, shared entities, transitions, responsive changes, or a reported continuity failure. Use the relevant parts in the project's own vocabulary and test tools. Do not introduce a new framework or public documentation solely to satisfy this guide.

## 1. Inventory the affected world

Record the intended invariant for each important entity. Possible attributes include logical identity, visible count, screen or world anchor, orientation, position, velocity, scale, selection, content, edit state, progress, focus, and ownership. Only preserve attributes that should remain meaningful in the experience; an intentional transformation can change them.

Distinguish logical state, visual representation, transient presentation, and external process state. Inspect how they are synchronized. Identify whether an observed discontinuity originates in unmounting, defaults, coordinate conversions, asynchronous completion, browser layout, or competing controllers before patching it.

## 2. Build a transition coverage map

List affected stable states and in-flight phases; include idle, working, paused, completed, cancellation, errors and recovery as relevant. List actual events, prerequisites, and valid directed edges. Independent dimensions such as viewport, focus and drag state may overlap a transition. Do not invent invalid edges or require exhaustive unrelated Cartesian products. For a small finite subsystem, cover every reachable directed edge. For larger systems, cover all affected edges and meaningful overlapping paths, explain equivalence classes or omitted combinations, and do not claim exhaustive coverage unless it was achieved.

Use a working table with these fields:

| From / event / to | Invariants | Expected sequence | During interruption | Evidence / result |
| --- | --- | --- | --- | --- |
| A / activate / B | Same entity, current pose | Retarget from live pose, settle at B | Reverse without resetting | Not yet tested |
| B / return / A | Same entity and user state | Retarget, restore layout | Re-activate during return | Not yet tested |
| A to B / resize / B | Logical identity and meaningful anchor | Adapt layout and motion together | Input stays usable | Not yet tested |

Replace these illustrative rows with real transitions. Include direct entry, reverse directions, rapid switches, repeated activation, input during motion, cancellation, route change, errors, and relevant device events. For unavailable transitions, verify that the interaction is safely rejected or redirected where appropriate.

For each affected edge and overlapping interaction, inspect the actual response to input, progress, result, and cancellation or rejection as applicable. Pair this map with [Feedback and surprise coverage](feedback-and-surprise.md). The same event may have one integrated response; record its deliberate omissions rather than requiring a separate effect for every phase.

## 3. Inspect runtime evidence

- Establish the expected visual or behavioral tolerance before testing. Use meaningful geometry/velocity tolerances for the actual scale and frame rate; do not impose arbitrary universal pixel or millisecond budgets.
- Capture before, early, middle, interrupted, handoff, and settled states where relevant. Observe the motion in real time as well. A correct endpoint does not excuse a transient disappearance, duplicate, rotation jump, blocked input, frame of wrong content, or long dead interval.
- Assert relevant logical and visual invariants: stable identity, count, pose at handoff, no stale callbacks, progress from actual state, final state, input readiness, focus and cleanup. Check continuity of movement and direction where motion is supposed to be continuous. Use real interaction, not only manually setting internal state.
- Test actual input modes and responsive conditions. When virtual keyboard behavior matters, inspect a real keyboard or a faithful simulation and disclose the difference. Exercise changes mid-interaction. Check reduced motion, keyboard navigation, focus, accessible alternatives, and performance as applicable.
- Re-run the reported scenario after corrections, then check its related paths and primary tasks. Keep durable regressions in the project's existing test structure when justified.
- Report pass, fail, or unverified for each relevant coverage group. State what was observed, where, and by what method. Compilation and a passing final-state assertion are not visual verification. Never describe unavailable device/runtime tests as performed.

## 4. Example regression scenarios

These are transferable examples, not required features or visual styles.

| Scenario | Common failure | Expected outcome |
| --- | --- | --- |
| A persistent media player moves from a full view to a compact view, then back | Playback restarts, two players flash, or the timeline jumps | One logical player; current playback and meaningful position survive; a coherent handoff |
| A model changes from assembled to exploded view and reverses midway | Replacement starts from a default orientation | Parts emerge from the live model pose and return from their current positions |
| A map marker changes from an overview to a detail view during a drag | Marker teleports or drag offset is lost | Same marker with coherent coordinate conversion and continued interaction |
| A simulated assistant finishes a subtask while other work remains | Disappears or shows fake activity while waiting | Moves to the next justified task or visibly rests in an established idle state |
| A modal or input opens a virtual keyboard during an unrelated animation | Active input is hidden; unrelated persistent object jumps | Input remains usable; unrelated objects preserve intended anchors; animation continues or adapts coherently |
| A document reflows after a viewport change | Reading position or selection is lost | Meaningful reading position and selection are preserved where feasible |
| An optional hidden interaction is activated twice, then interrupted | Duplicate elements, trapped mode, or leaked timers | Deterministic activation, interruption and exit; primary experience remains intact |
| A decorative sequence overlaps a real progress update | Delayed or fabricated feedback | Real state appears promptly; decoration does not block independent interaction |

A fix is incomplete if it passes the reported direction but the same underlying defect remains on another supported in-scope path. Do not add unrelated functionality, artificial physics, or motion to satisfy these examples.
