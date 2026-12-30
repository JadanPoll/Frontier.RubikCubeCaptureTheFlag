# Challenge Format

Challenges are data first. The engine should be able to render the same challenge as a text prompt, a 3D exercise, or a camera-assisted physical-cube exercise.

```json
{
  "id": "ctf.protected.cross-edge-insert.001",
  "family": "capture-the-flag",
  "title": "Insert one edge without breaking the cross",
  "state": { "kind": "scramble", "value": "..." },
  "target": {
    "kind": "piece-placement",
    "piece": "edge:red-blue",
    "slot": "red-blue",
    "orientation": "matched"
  },
  "preserve": ["structure:white-cross"],
  "constraints": { "allowedMoves": null, "maxMoves": null },
  "scaffolding": {
    "showRelevantPieces": true,
    "explainInvariant": true,
    "hideSolutionUntilAttempt": true
  },
  "strategy": {
    "name": "extract-align-insert",
    "reason": "The target edge is not directly insertable without first making its orientation and location visible."
  },
  "difficulty": {
    "visibility": 1,
    "sequence": 1,
    "state": 2,
    "target": 2,
    "constraint": 3,
    "feedback": 1,
    "time": 1
  }
}
```

## Contract

- `state` supplies a legal cube state or a reproducible generator seed.
- `target` is a verifiable predicate, not a prose-only goal.
- `preserve` contains predicates that must remain true throughout or at completion.
- `constraints` describes the allowed action space and budget.
- `strategy` records the intended human explanation, not necessarily a unique solution.
- `difficulty` is a vector so progression can isolate the capability being trained.

## Important distinction

The engine may use a solver internally to verify legality, discover candidate routes, or generate distractors. The player-facing task must remain about the target transformation and the reasoning required to reach it—not about reproducing the engine's shortest path.
