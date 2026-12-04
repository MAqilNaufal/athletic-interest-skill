# Research protocol

## Scope and enumeration

Define the source set and date of collection. Canonical identifiers are stronger than search-result titles. Deduplicate by identifier, preserve category membership where useful, and keep absent or inaccessible material distinct from material that was reviewed.

## Evidence levels

- **Metadata only:** title, identifier, duration, and category; no editorial judgment.
- **Transcript read:** wording and structure only; timing remains separate.
- **Timeline sampled:** exact timestamps, ranges, display limits, and sampling method.
- **Native window:** bounded frame interval and inspected count; supports local motion observations only.
- **Continuous visual review:** actually played intervals and playback conditions.
- **Direct audio review:** listened intervals, speed, and sound observations.
- **Full audiovisual review:** complete, gap-free visual and audio coverage.

Do not promote a lower level into a higher one. Compute coverage by interval union rather than adding overlapping ranges.

## Handling media and rights

Check available storage and authorized sources before retrieval. At an authentication, verification, rate-limit, or access barrier, stop that route rather than bypassing it. Keep raw media, transcripts, frame caches, credentials, and private receipts outside version control. Retain only the minimum lawful metadata, method, and review-status records needed to reproduce a conclusion.

## Repeatable film audit

1. Freeze the public inventory and compare ID sets with the channel uploads list; retain differences, not just totals. Join recovered media by canonical ID, not filename. Run `ffprobe` and hash each input before analysis.
2. Run the pinned detector in an isolated environment on a short opening first. Save the successful command, revision, dependency versions, settings and output paths. Check storage before processing whole films; keep pilot and full-duration outputs separate.
3. Check that detected shot ranges meet without gaps from frame zero to the end of the picture track. Record detector estimates separately from OCR sample times, valid caption intervals and actually reviewed audiovisual intervals. If captions collapse into one cue, use verified sample anchors rather than assigning sentence times.
4. For each proposed editorial rule, link a timestamped example and test a counterexample. Compare narration beats against shot boundaries rather than treating every cut as a change of idea. Mark interpretations as inferences.
5. Save a fresh private snapshot without replacing the prior one. Keep relative-path `SHA256SUMS`, replay instructions and explicit exclusions. After extraction into an empty directory, run `sha256sum -c SHA256SUMS` there and retain the receipt. For off-host protection, confirm destination and transfer scope first; verify a retrieved copy rather than relying on an upload receipt.

## Evidence language

Use `measured` for instrument output, `observed` for directly inspected material, `inferred` for a lesson derived from observations, and `provisional` for incomplete or model-generated interpretation. A caption, waveform, decode, or model report is not direct listening.

## Scope ledger and pack freshness

Before assigning work, resolve installed skill realpath, owning Git root, HEAD/dirty state and canonical remote revision. Inventory references, templates and validator at the selected revision. Preserve dirty installed work and inspect the published tree in isolation; never reset or pull over active edits. Record which revision actually directed production. A loaded entry point or missing local reference does not establish that a broader pack or prior study never existed.

Keep a private scope ledger: source set/canonical IDs, snapshot date, previously recorded review mode, this session's actual inspection mode, inaccessible entries, interval-union coverage and provenance receipts. A public generalized pack is not the private study itself. Do not copy corpus counts, timecodes, screenshots, private asset/voice locations or session IDs into the public skill. Transfer only general lessons and newly authored examples. Sampled images do not establish a soundtrack recipe; validate model audio methods with a silent control before using their descriptions, and never call model output direct listening.
