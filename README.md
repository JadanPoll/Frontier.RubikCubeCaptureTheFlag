# Frontier.RubikCubeCameraSolve

## Cube Gym

A Rubik's Cube is already a solved problem if the task is merely:

> Give me a sequence that turns this state into the solved state.

**Cube Gym** treats the cube as an instrument for training spatial reasoning, working memory, transformation fluency, and human algorithmic planning.

You already know how to solve a Rubik's Cube. This project is for pushing beyond that skill.

## What this becomes

Cube Gym is a collection of camera-ready cognitive games and Capture-the-Flag exercises:

- **Capture the Flag** — reach a target pattern or satisfy a precise state predicate.
- **Rotation Memory** — track whole-cube rotations and remap the meaning of faces.
- **Placement Memory** — remember where selected pieces belong after hidden transformations.
- **Prediction Bench** — predict a move sequence's result before revealing the cube.
- **Protected Structure** — transform one region while preserving a cross, block, pair, or pattern.
- **Human Strategy** — identify the next sensible action rather than receive a blind solution.
- **Recovery** — diagnose what changed and repair a partially damaged structure.

The cube is the **instruction set**. The goal is to make the solver's internal model richer, faster, and more flexible—not to repeatedly practice a routine solve.

## Design thesis

Existing cube solvers answer:

> How do I solve this cube?

Cube Gym asks:

> What transformation am I being asked to perform, what structure matters, and what human strategy is appropriate?

A challenge should make the player reason about the current state, target condition, relevant pieces, protected structure, plausible strategy, predicted consequence, and execution or recovery.

The system should reward **human-sensible transformations**, not only the shortest move count.

## Challenge families

### Capture the Flag

- Place the red-blue edge without disturbing the white cross.
- Orient all last-layer corners while preserving their permutation.
- Convert pattern A into pattern B.
- Solve one F2L pair while preserving another.
- Reach a target using only R, U, and F.
- Execute a familiar trigger repeatedly and predict the result.
- Restore a damaged block with a move budget.

### Rotation and Placement Memory

- Track the top/front/right colors through whole-cube rotations.
- Identify which physical face a later move acts on after y, x, or z rotations.
- Hide the cube after showing a target piece and recall its location.
- Determine whether a piece is correctly placed, correctly oriented, both, or neither.

### Prediction and Strategy

- Predict a face pattern without seeing the animation.
- Identify which solved pieces a trigger will disturb.
- Choose the rotation that makes a target slot front-right.
- Select the sensible extract-align-insert plan for a local subproblem.

## Difficulty axes

| Axis | Easy → hard |
| --- | --- |
| Visibility | full cube → partial cube → hidden cube |
| Sequence | one move → short sequence → long sequence |
| State | solved → structured → arbitrary |
| Target | one piece → relationship → global pattern |
| Constraint | none → preserve structure → restricted moves |
| Feedback | immediate → delayed → no visual feedback |
| Time | deliberate → timed → dual-task |

## Project lineage and credit

This project began as an attempt to build a camera-based Rubik's Cube solver. Years ago, before modern AI tooling, that meant experimenting with OpenCV without yet having the computer-vision or cube-modeling knowledge to make the idea practical.

The project direction changed decisively after finding [leereilly/rubiks-rubrics](https://github.com/leereilly/rubiks-rubrics). Rubik's Rubrics had already realized the camera-scanned, animated, human-method teaching experience I had been reaching toward—and did it beautifully. Its existence made the right next question obvious:

> If camera scanning and ordinary human-method guidance already exist, what should this project train that a normal solver does not?

Cube Gym is the answer. Rubik's Rubrics is the direct inspiration and deserves substantial credit for forcing this project to move up a level.

This repository should link to and learn from existing work rather than pretend to reinvent it:

- [Rubik's Rubrics](https://github.com/leereilly/rubiks-rubrics) — camera scan, animated solving, and beginner coaching.
- [Cube Coach](https://github.com/donsolo-khalifa/RubikSolver) — camera guidance across beginner, intermediate, and advanced methods.
- [RubikPI](https://github.com/gkerherve/RubikPI) — staged solving, camera follow mode, and a tree of possibilities.
- [Rubik's Cube Detector and Solver](https://github.com/brian-quiroz/rubiks-cube-detector-and-solver) — explicit beginner-method solving from computer vision.

## Initial build order

1. Define a cube-state and challenge contract.
2. Build a text/keyboard challenge engine before camera input.
3. Implement Rotation Memory and Prediction Bench.
4. Implement legal Capture-the-Flag target predicates.
5. Add human-strategy annotations and adaptive difficulty.
6. Add a 3D cube interface.
7. Reuse or adapt camera-scanning ideas from existing projects.
8. Add camera-based physical-cube play and progress recovery.

The first milestone is not a camera demo. It is a genuinely good challenge loop.

## Status

Early foundation. The repository has been redirected from “camera solver” to **Cube Gym**.
