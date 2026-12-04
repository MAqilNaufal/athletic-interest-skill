# Quality review

Use `PASS`, `FAIL`, `UNREVIEWED`, or `BLOCKED` for each gate. Do not average them into a similarity score.

| Gate | Evidence required | Common failure |
|---|---|---|
| Technical | Full decode, expected duration and aspect, visible assets, readable encoded frames, clean boundaries, and sync checks | Blank frame, cropped label, duplicate cadence, drift. Enforce a fixed safe-area band (top/bottom/side) in the build itself and assert every text element's bounding rect stays inside it on every frame; forbid any decorative stroke from crossing the frame edge. A build that leaves clipping to the renderer silently ships text-on-asset collisions and edge-cropped captions — reject the build in code, not in review |
| Factual | Claim, source, date, units, subject match, evidence/illustration distinction, and rights status | Generic image presented as proof, stale claim, unlabeled schematic |
| Editorial | Candidate and reference compared by editorial job; clear question, proof, mechanism, and payoff | Decorative motion, repeated generic objects, slide resets, obscured mechanism. Near-identical consecutive frames (motion reduced to sub-pixel drift) are a cadence defect, not a beat |
| Audio | Direct listening to the delivered mix, narration clarity, phrase timing, music, effects, silence, and transitions | Audio exists but was not listened to, voice masked by music |

## Before implementation

Prepare a claim map, source and rights inventory, narration cue map, annotated sequence board, mechanism sketch, and missing-capability list. Confirm that each asset has a narrative job and that each diagram can be explained without decorative movement.

## Review questions

1. What new understanding does the sequence create?
2. Does the image establish a claim, context, or mechanism—or only echo a keyword?
3. Is the main change visible and legible while it happens?
4. Does continuity aid a comparison, or merely keep an object on screen?
5. Does the next section answer a genuinely new question?
6. Has delivered audio been directly reviewed?

## Reference parity vs production value

When a candidate is measured against a reference film, separate two failures that need different responses:

- **Wrong system** (different palette, wrong medium, panel layout instead of integrated scene) — fix by rebuilding to the reference's grammar.
- **Right system, lower production value** (correct grammar, but primitives instead of textured objects, ambient light instead of a key/rim/fill rig, flat inserts instead of a continuous world) — this is not fixable by tweaking edges. Say so explicitly rather than claiming parity, and scope the remaining gap as a production-value gap (real 3D assets, lighting rig, unified world) before spending more rounds.

## After rejection

Record the feedback, inspect the encoded sequence, and identify the smallest evidence-supported change. Do not treat a longer rule list or a successful export as artistic approval.

## Exact-master final approval

Keep upload permission separate from artifact approval. Record destination, visibility and authorization in the brief; default to no upload. After technical, factual, editorial and audio review, each gate records a receipt and the exact encoded master SHA256 reviewed. Final approval records that same hash, reviewer and approval receipt. Never prefill PASS or auto-approve on encoder success. If the picture, audio, facts, subtitles or mux changes, invalidate approval and repeat affected reviews against the new master. A prior chapter proof or sampled contact sheet does not approve the assembled film. Transfer only the approved artifact when upload is separately authorized, then verify remote size/hash where the destination supports it.
