# Render reliability

1. Validate a short motion sequence with audio before a full render.
2. Benchmark representative photo, document, and diagram sequences, not only frame zero.
3. Render resumable chunks with bounded retries and integer-frame boundaries.
4. Before reusing a chunk, verify frame count, duration, and decode integrity.
5. Gate post-processing on renderer success and all chunk checks; do not let trailing logging mask failure.
6. After concatenation or muxing, independently check full duration, boundary continuity, audio sync, dimensions, codecs, and measured loudness.
7. Report fresh progress and label estimates. A launch receipt proves only that a process started; require advancing frame counts or equivalent encoder progress before saying it is rendering.

## Resume and release gates

1. Recover the production manifest, exact input paths, take IDs, timing file, output path and tracked process handle. Inspect process state and the latest log; do not infer an active render from an old assistant message or an existing MP4.
2. Probe any existing output with `ffprobe -v error -show_format -show_streams <master>` and test full decoding with `ffmpeg -v error -i <master> -f null -`. A small header-only file, missing final container metadata or partial duration is not a reusable master. Preserve it while rendering a separately named replacement; reuse only validated chunks.
3. Launch one tracked render with completion notification using the available durable-job mechanism when authorized. Keep the orchestration owner alive or hand off the job explicitly; a worker returning an analysis report is not evidence its child encoder survived.
4. Check a second progress observation before reporting execution. Record the actual process handle, frame count and output growth; do not invent task IDs, throughput or completion times.
5. Keep encode, technical validation, editorial/audio review and publication separate. A shell chain that uploads after `ffprobe` and a hash skips the creative and narration gates. Bind release approval to the reviewed master hash, then upload and read back the exact video's processing and visibility state before calling it live.

## Rendering on an authorized workstation

1. Verify the render environment itself: connect to the intended WSL peer over the existing private route, then check `nproc`, `free -h` and `command -v ffmpeg`. An online Windows desktop does not establish a usable Linux worker.
2. Encode one second of the actual approved input using the intended codec and filter. Return and decode the result before transferring a full production. This proves picture rendering only; test one real narration take separately before scheduling voice synthesis.
3. Use a private per-project directory. Resume interrupted asset transfers with `rsync --partial`; keep the transfer under a process owner that survives delegation. Check destination hashes and execute the target interpreter before treating copied models or environments as ready.
4. Keep the editable workspace on the authorized worker. After transfer back, compare `sha256sum` of the master at both ends and decode the delivery copy. If the opening was locked, compare decoded frame hashes through the agreed boundary at master resolution, not hashes of a resized messaging preview.

## Timing and visual QC

- Render each narration line as its own file and measure duration with `ffprobe`; allocate shot timing from those measured lengths plus planned breaths, not a guessed read speed. Drive captions from the same text and measured start/end times so script, audio, and on-screen wording cannot drift apart.
- Before a full render, render representative frames from every shot at opening, midpoint, transition, and hold; inspect them at full resolution for crops, text collisions, incorrect source imagery, and value readability. A contact sheet is useful for sequence rhythm, but it is not a substitute for checking suspect frames individually.
- Run text through a measured-width/wrapping check against its actual container before rendering every frame. Avoid drawing a moving card off-canvas if any copy inside it becomes clipped during the entrance; keep content in bounds and animate the divider or reveal instead.
- Treat a synthetic or procedural score as its own original deliverable: use the final cut's distinct energy map and motif, then independently inspect the delivered mix by listening; decode and loudness checks alone do not pass the audio gate.

## Delivery

Distinguish a storyboard, motion preview, rendered draft, and final film. Source corrections do not automatically change already-rendered output. Keep temporary media and copyrighted source material out of version control, and verify destination hashes for any authorized transfer.

## Resume and invalidate by dependency, not filename

Record chunk ID, half-open integer frame range `[start_frame, end_frame)`, rational frame rate, expected frame count, renderer/version hash, script/contract hash, used asset hashes, relevant take/mix hashes, render settings hash, output SHA256, decode/probe receipt and status. Adjacent chunks must meet exactly with no missing or duplicated frame. The final boundary is the accepted edit's integer frame count; audio keeps its measured sample timeline, not repeatedly rounded chapter durations.

On resume inspect active owner/process and progress first. Reuse only chunks whose dependency hashes, range, frame count and decode check still match; partial files or names alone are not a cache hit. A shot-only change invalidates its affected chunks; a take-duration change invalidates downstream timing-dependent chunks, subtitles and music alignment. A renderer/font/settings change invalidates every dependent chunk. A mix-only change can reuse verified picture but requires a new mux and audio/sync review. Use bounded retries and atomic completed-file promotion; never start a duplicate worker over an active output.

Example: chunk A covers frames `[0, 240)`, B `[240, 480)`. A changed asset used only in B invalidates B, not A. If a preceding cue grows by frames, recompute both the cue/frame mapping and every shifted range instead of joining the old filenames. Hash the final mux, not a pre-mux picture file. Any changed master invalidates approval, even if only captions or loudness changed.
