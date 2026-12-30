# Challenge Library

This directory will contain the executable challenge corpus.

## First seed set

### Rotation Memory

- Track a cube orientation through x/y/z rotations.
- Translate a move written in the current viewpoint into a physical face move.
- Restore a target color to the top without rotating the cube incorrectly.

### Placement Memory

- Track one edge through a short sequence.
- Track one corner through a sequence containing a whole-cube rotation.
- Recall the destination slot for several pieces after the cube is hidden.

### Capture the Flag

- Place one edge while preserving a solved cross.
- Orient a selected set of corners without changing their locations.
- Transform a known pattern under a restricted move alphabet.
- Repair one deliberately damaged block under a move budget.

### Prediction Bench

- Predict whether a trigger preserves a target pair.
- Choose the resulting top-face pattern from several candidates.
- Predict the next relevant piece location before revealing the cube.

Each challenge should eventually have a machine-checkable target, a human explanation, a difficulty vector, and a replayable seed.
