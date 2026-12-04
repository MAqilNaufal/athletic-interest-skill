# Episode dossier

Create a dossier before polishing a documentary edit. It turns the editorial method into reviewable artifacts and prevents unsupported claims, orphaned assets, and motion with no explanatory job.

## Required files

### Claim map

Record central question, working answer, falsifier, and one row per claim:

`ID | claim | source/evidence | date and scope | review level | counterevidence or uncertainty | status`

Add a section-handoff table:

`section | question | answer supported here | evidence IDs | handoff question`

### Asset ledger

Use one row per asset:

`asset ID | sequence ID | description | proof/context/analogy/reconstruction | source | date | rights status | credit need | crop/usage notes | substitute | status`

Do not replace an unavailable licensed asset silently; record the substitute and its changed narrative role.

### Sequence board

Use one row per sequence:

`sequence ID | narration cue | claim IDs | visual job | asset IDs | entry state | operation | result/consequence | audio intent | review status`

Below each row, state actor, resource, unit, relation, constraint, reason for the chosen medium, continuity treatment, and any reading-time/safe-area requirement.

### Review gates

Maintain separate `PASS`, `FAIL`, `UNREVIEWED`, or `BLOCKED` verdicts for:

- Technical: decode, duration, aspect, safe areas, boundaries, sync.
- Factual: claims, sources, dates, units, subject match, rights.
- Editorial: question, proof, mechanism, payoff, handoff.
- Audio: direct listening to the delivered encoded mix.

Label the delivery honestly as storyboard, animatic, rendered draft, or final film. Export success is not a review verdict.

## Working sequence

1. Fill the claim map before collecting decorative assets. Completion: every factual claim is supported, narrowed, or provisional.
2. Add only assets with a named narrative job. Completion: every asset is classified and traceable.
3. Build the sequence board from narration meaning units. Completion: every beat has a visual operation and consequence.
4. Review the animatic before production polish. Completion: each section answers its stated question and earns its handoff.
5. Complete the four independent gates against the encoded deliverable. Completion: no required review remains implied or unlabeled.

## Recover prior research and media

Verify the loaded skill pack before declaring prior work missing or starting production: resolve the local skill path and owning repository, inspect its HEAD and dirty state, compare the canonical remote revision, and inventory its reference documents and templates. A successful skill load does not prove the full published pack is present. If the local copy is stale and dirty, preserve its changes and read the published revision in an isolated location; do not reset or pull over another worker's edits. Load the relevant shot, asset, narration and music guidance from that verified revision before assigning production work. Distinguish the public generalized skill from the private research corpus: neither missing local reference files nor a compact SKILL.md proves the broader study was never packaged.

Reconcile historical coverage against the latest audit manifest, session checkpoints and skill revisions before stating how much reference research exists. Distinguish the corpus previously studied from files inspected in the current session; an earlier partial archive must not overwrite later channel-wide findings. Recover and apply the broader editorial synthesis before producing a new film rather than asking the user to repeat completed research. Report coverage by canonical video ID and modality: list public titles inventoried, titles processed, and titles reviewed continuously with sound as separate counts. Keep archive-only IDs outside the public denominator. Full-duration shot detection establishes detector coverage, not viewing. If an earlier completion claim exceeds the ledger, retract it and give the verified scope. For a deep study, retain source hashes, replay commands, timestamped evidence and a versioned private snapshot; restore it into an empty directory and verify its manifest. State separately whether an authorized off-host copy has been restored, local recovery does not protect against host loss. Validate audio-analysis methods with silent controls: a system that invents music or percussion on silence cannot supply production rules about music/SFX, even if its speech recognition works.

Before requesting reference media again, recover the user's existing assets: search project memories using the relevant project keywords, inspect the returned study/archive records, search session history for attachment and Drive IDs, and check local media paths. Use recorded archive receipts or authenticated Drive access to recover the exact files, then verify them with `ffprobe`. A missing working directory or a blocked fresh YouTube download does not establish that previously supplied media is unavailable. Ask for a resend only after these recovery routes are checked; distinguish a recorded asset location from a successfully recovered file. Reuse the prior study as background, but inspect the recovered media before claiming a new shot-level review.

## Measured narration and music

Create an episode dossier before production: claim map, asset ledger, visual-asset plan, narration cue map, music cue map, sequence board, and independent review gates. For each narration cue, record the asset class/source/treatment and its visual job; generic B-roll cannot silently replace unavailable evidence. For any recorded or synthetic narration, render the actual lines first and measure each file's duration with `ffprobe`; do not fit a nominal runtime from word count or draft timing. Use those same measured segment starts and ends for shot boundaries and captions, leaving deliberate breaths, then inspect a frame-probe storyboard before the full render. When the user has authorized their own voice clone, use it as the final narrator unless they choose otherwise; keep reference audio and embeddings private, verify per-line ASR plus speaker similarity, then retime the sequence board from the final takes. Choose original or licensed instrumental music only after final VO timing; cue its energy, entry/exit, and ducking or silence around narration and source audio. Use the complete [dossier templates](../templates/) and [executable storyboard contract](../templates/storyboard-contract.json); the tables above are a conceptual overview, not a replacement for their required fields.

Treat audio as its own deliverable: narration clarity, clip sound, music, silence, and transitions require direct review. When a music arrangement is already scene-locked and self-modulates (thins under narration-heavy sections), do not layer a second chapter-gain or intensity pass on top of it; the two passes compound and double-duck the bed under the voice. Pick one thinning mechanism and keep the mixing sidechain as the only other gain mover.

## Production safeguards

- For an end-to-end film request, carry the job through script, final voice, measured edit, rendered master, independent review and the authorized upload. Reference analysis, a short sample, an upload utility and a launched synthesis process are intermediate deliverables, not completion. After each worker returns, inspect its actual output and advance the next dependency; an essay returned in place of an assigned artifact leaves that production stage open. Report progress with the concrete completed stage and current running stage, not repeated promises of future production.
- Define the shared production contract before parallelizing script and renderer work: stable take IDs, exact spoken text, supported visual types and properties, source IDs, and measured start/end timestamps. Validate the real script against the renderer before full synthesis/render; a storyboard prose field that silently falls back to a generic scene is not an implemented shot. Freeze narration text once synthesis starts; corrections require regenerating the affected take and downstream timings.
- When adapting an external motion-production repository, extract its portable control mechanisms, preflight probe, route selection, hardest-sequence proof, deterministic timing, dependency-aware resume, and exact-master review, rather than copying its renderer-specific commands or house style. Read its entry point and the workflow, verification, and recovery guidance before mapping each adopted mechanism to the episode dossier; a tool-specific green check is not an editorial gate in a different pipeline.
- Choose a toolchain after the edit and asset plan; browser, NLE, compositor, canvas, and hybrid workflows are implementation choices, not styles.
- For HTML work, make time deterministic, support reverse seeking, wait for assets and layout, and validate encoded output rather than DOM state.
- Use the user's previously approved, published film as the production baseline before designing a replacement workflow. Match the actual published artifact to its source using title, runtime, archive receipts and encoded frames; similarly named projects, abandoned openers and earlier exports are not interchangeable. Recover its visual assets, staging, edit structure and caption treatment, not only its narration. Reuse the proven implementation where appropriate; do not silently replace photographic/editorial construction with a diagram generator.
- Before scaling to a long film, render one complete representative short sequence against the approved baseline and obtain creative-direction feedback. Compare the same editorial job, source treatment, visual operation, continuity and density, not merely palette or a checklist of effects. When feedback accepts the opening but rejects the continuation, lock the accepted picture through its last frame; compare decoded frames against that master before delivery. Rebuild the rejected beat around an action with a visible consequence: show the selected input enter the system and change the possible outcomes. Text appearing over a stationary photograph does not explain either step. Once the user accepts the sequence and requests the full film, use it as the opening and cut the remaining chapters to measured narration; do not restart the proof cycle. A technically valid render or an internal sampled-review pass does not override the user's rejection of its creative direction.
- When a fix targets one shot, verify that shot at full resolution in the encoded output, not only in a downsampled contact sheet. A contact sheet's sampling interval and scale can hide a duplicated caption, a clipped overlay, or a text-on-asset collision that is obvious on the suspect frame itself. Render the specific frames and inspect them individually before re-encoding the whole timeline.
- Reject a candidate that repeatedly resolves into headline-plus-panel layouts, generic product diagrams, or a source card as the main scene. Replace the sequence concept first: give each shot a distinct evidentiary or causal job, and make its visual operation intelligible without reading the heading. Audit which storyboard fields the renderer actually consumes; prose describing a causal operation is not implementation. For relationship explanations, retain the actors across successive beats and change obligations, flows or consequences rather than resetting cards. For documentary evidence, use inspected, attributed source excerpts rather than dressing newly typeset summaries as original documents. Prove the correction in one complete encoded sequence before expanding it across the film.
- For the user's short editorial proofs, prioritize clean asset selection and one clear focal subject per shot. Choose assets with strong silhouettes, useful negative space and crops that expose the narrative subject; reduce competing cutouts, background detail and simultaneous labels rather than merely restyling them. Remove tiny lower-left informational overlays when requested, moving attribution to accompanying credits only where the source's terms permit; keep material factual qualifiers readable. Preserve an approved proof's pacing while revising its assets and composition, and deliver a lightweight preview alongside the full-resolution master.
- Keep clean narration subtitles distinct from tiny credits, source footers and decorative labels. Inspect the approved film's actual subtitle placement, line length, contrast and entrance timing before recreating that treatment; do not infer its font or size without evidence. Use readable, short phrases with consistent safe margins and avoid duplicating the narration as headings or covering the focal subject. Removing small corner text does not authorize removing narration subtitles. Align captions to the selected spoken take and update them after pronunciation rewrites. For a music/SFX-only proof, do not fabricate speech subtitles; label any separate caption-style demonstration as a design test.
- Treat reference fidelity as a publication gate for the user, not a cosmetic preference. Compare narration-specific staging, real visual evidence, causal reveals, media variety and continuity against the inspected reference sequence; a dark palette, successful encode or large count of diagram types does not establish the requested documentary quality. State the actual reference-review scope, never imply all videos were watched from sampled frames. Hold publication and revise failed sequences rather than lowering the creative bar to match the renderer.
- Keep technical, factual, editorial, and audio verdicts independent. An unreviewed gate remains unreviewed. Label delivery as storyboard, animatic, rendered draft, or final film; an export is not approval. Public-upload authorization specifies destination and visibility, not approval of an unchecked master. Set final-artifact approval only after the required reviews, bound to the exact master hash; invalidate it after any audio, picture or factual change.
- Resolve runtime after measured narration and before final music/edit lock. If it exceeds the requested duration, obtain an explicit exception or revise the edit; do not silently stretch speech or pad scenes. Carry an accepted exception into the acceptance criteria and chapter metadata so later reviewers do not reopen the same question. Re-cue music to the accepted duration and review any loop join and ending instead of automatically looping a shorter score.
- Before handing over a proof, retain its editable source, assets or licensed recovery pointers, fonts, audio stems, timing data and master hash in an authorized non-pruned project workspace; a chat attachment is not an editable project. When the user asks to see a code-based edit, show the actual export with scrubbing, code-derived shot boundaries and the relevant assets and source-code excerpts. Label this a read-only process viewer, not a live editing timeline. On a resumed production request, inspect the existing process, latest progress log and output before launching anything. Preserve completed takes and validated chunks, prevent duplicate jobs, and report only observed progress, not the previous turn's promised pipeline. Keep updates brief: verified completed stage, current running stage, and concrete blocker if any.
