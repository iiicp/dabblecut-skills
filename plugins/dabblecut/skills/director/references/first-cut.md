# First cut

Use live schemas and the shared [workflow checks](workflow.md). Bind calls to the live project and revision. Use integer microseconds with an exclusive end. Distinguish source time, position in the cut and time since shot entry.

## Revise a pending first cut

For a follow-up on context.preview, start here and skip fresh assembly. A revision replaces the whole trial. Keep a separate versionPreview or an [edit proposal](edit.md) on its own path.

1. Match the requested shot to review_sequence with the active previewId. Check its source span and neighbors. Shot numbers start at one. For a framing change, inspect the original via show_preview with that ID and readOnly=true before replacing it. Note the times to compare on the new version.
2. Recover the complete input via read_history with historyId equal to that previewId. Verify action=prepare_preview, project, revision, sources and agreement with the active trial. The preview summary can omit design. Use layers only to check counts. If the full input cannot be verified, keep the trial and explain the gap.
3. Validate the input against the live schema. Change only the requested fields. For “closer in shot four”, check subject clearance throughout the move. On a panorama adjust the field of view in the opening view and corresponding keys together. Keep directions and key times. Carry over untouched shots, secondary views, music, originalGainDb and design. If shots move, recheck title timing and transition targets. Check the intended differences before sending the complete prepare_preview request with the current previewId.
4. Switch to the returned previewId. Check parentId against the previous ID, compare the new history input, starts, layers and durationUs with the intended changes, then review the revised cut below. A mismatch blocks delivery. No prior approval carries over.

## Select moments or build a new cut

1. Identify required moments, exclusions, duration, aspect and sound from the brief. Import only specified files through Studio. Do not enumerate a directory. Wait for usable media and check source revisions. For a new cut check firstCutAllowed and match aspect to canvas. A canvas change is a separate edit. If the requested aspect differs, keep the canvas and ask how to proceed unless the user already authorized that edit in edit mode.
2. Inspect flat video with analyze_material and extract_frames. For 360° video request panorama="summary" and inspect several directions with render_panorama_view at the intended aspect. A flattened panorama cannot establish framing. Reuse matching read_analysis_coverage when available. Review and preview use transient reads. Persist analysis or plans only when authorized.
3. For long sources follow the coverage checks below. Use find_highlights with matching analysis IDs when available, otherwise choose from verified frames and sound. Use panoramaFilm only with compatible panorama coverage. For moments only, report the source, in and out times and visible evidence, then stop.

### Long sources

Survey the entire requested range, including the tail. With media.scanPlan, take i from zero through count − 1. Each window starts at i × strideUs and ends at the earlier of start + windowUs and the source end. Intersect with the allowed range, skip empty windows and use the suggested fps. For series calls use Studio's own windows.

Keep a short list of distinct events with source spans, directions, sound and gaps. Merge sightings in overlapping windows. Inspect both sides of a boundary if a gesture or sentence crosses it. Compare motionReview in the projected direction with quieter intervals. A camera bump can outrank a small but important reaction. Qualify the selection if coverage is incomplete.

Inspect the action between samples and listen across both ends. For the hardest part of the brief, try two genuinely different passages when available. Put each between the intended neighbors with the same time budget. Which one explains the action, carries the sound and leaves room for the outcome? Compare what a viewer would miss in each. Refine the exact frames once you have chosen the passage.

The source may already be edited. Watch the decisive passage muted at delivery size. Where does the view change or the subject disappear? If the outcome happens in that gap, compare a shorter passage that shows it happening. Keep an intentional reveal or a unique reaction.

For a performance or contest, identify what the audience needs to see to judge the feat. Find the result and work back to the last gesture needed to follow it. If the closer view hides that detail for much of the buildup, delay the cut. Spend the saved time showing the same performer taking the lead in a wider view. Compare the two versions through recovery with sound. Favor the one where you can follow the move longest, unless it loses the cause or breaks the rhythm. Check direction, competitors and order. Treat replays as alternate views.

For an explanation, listen to the opening alone. What is the first “it”, “this” or comparison about? If the first picture could mean two things, find a short line naming the subject before the example. Let a newcomer hear the name while it still helps. Check what a pointer indicates at both ends of a line. For a demonstration, match a specific instruction to the gesture and keep the condition that makes it work.

For sport, follow one attempt from the last preparation through contact and recovery. Look for weight settling, a rebound or a loss of control. If a cutaway interrupts the effort, can you see the decisive instant on either side? Prefer a readable attempt to a bigger move whose result you have to infer. After the result, try leaving on the reaction before a second attempt draws attention away.

For travel, follow the subject against a fixed feature. A camera swing alone can suggest a turn. When motion seems to end twice, check what happens between those moments before trimming. Keep a landmark across a threshold, then reveal the destination.

For a process, show why it works. Pair a description with the moment the material behaves that way. Follow the object through contact until the hand or tool clears and the new state is readable. Try shortening the approach or a repeated action before dropping a step. Keep a signal between people when it explains the next move. Watch without speech. Can you see the difference at normal speed? Keep requested order and never borrow a result from another attempt.

For dialogue, compare complete answers. Retell each using only what survives. Who is affected, what happened and why? Check the original lead-in to a number, comparison or prediction. Under what conditions would it hold? Keep those words with the claim, including any doubt or correction. If time is tight, try dropping a greeting or optional biography first. If the claim still needs an explanation you cannot fit, choose another answer. Keep revealing pauses and let the expression finish. Never join unrelated lines or assign a cutaway to a speaker without evidence.

At the reply itself, project toward the person answering. Check the turn, expression or gesture and where the gaze settles. If the previous speaker turns away as a voice answers offscreen, compare a different direction or a complete exchange elsewhere, including near the end of the recording. Try reframing a brief edge distraction before giving up a strong response. Respect intentional offscreen speech and acknowledge when the respondent cannot be identified.

## Shape the sequence

Reserve the most constrained event, including the lead-in and recovery. For a required music hit, [align the action](workflow.md) before dividing the remaining time. Choose a closing image and a sound that can finish together. For a tight duration, compare two possible endings before filling the middle. Work back from the stronger one. Allow time for a requested setting or person to register. For a reveal, measure the usable hold from when the image clears, after any obstruction or dissolve.

Try a continuous passage first. Watch from the opening frame. How soon can you pick out the subject and the space they need? If the camera spends the opening looking for them, compare a clear introduction elsewhere. Follow the subject through the most difficult movement and its finish. A long take can still hide the crucial step behind a passerby or stop during the next move. Compare another attempt before accepting either loss. Keep the action together when it reads well. Add a cut only for something the viewer would miss.

Count overlapping events once. Protect the pause that makes a response feel natural. For exact duration, reclaim time in repeated setup or restore useful context earlier. Keep the original timing if moving a cut solves nothing the viewer can see or hear. Flag any requirement that still cannot fit.

For repeated passes, choose the last one first. Play into the discarded seconds. If the subject is already setting up another turn, compare a different exit where the route opens up and the sound falls away. Then work back. Would a viewer mistake two attempts for one? Use a clear change of subject or viewpoint with time to recognize the new arrival. Prefer fewer complete passes when they fit the brief.

Audition the hardest change before choosing the shots. Play through the outgoing sound in the source. Where does it release? Play back from the start of the incoming action, including its quiet approach. Join them and listen without picture. If a rising note suddenly becomes a different one, try another pair of takes. If an abrupt change is the point, make its cause clear on screen. At fixed length, slide both inner boundaries equally to protect a soft attack or a ringing tail. Compare through the next action. Keep cues between people even if that means a less even rhythm.

For speech over music, try one continuous explanation with its own pictures. For a second option, start from two complete thoughts that belong together. Listen to the end of the first without the next line. Does it invite a missing word or run straight into another beat? Listen from before the second starts. Keep the breath, the first syllable and space for the music to resolve. If you can hear a restart in the backing or a rushed answer, compare a different sentence before nudging the cut. Play both versions at normal speed. Check the expression across the pause and prefer the clearer example when both sound natural.

Before fixing the duration, find the last complete idea. Watch from before the final change of view in the recording and listen past the intended exit. Where does the answer, reaction or ringing sound finish? Where does the next thought begin, in either picture or sound? A voice can start over a smile. Stop between those events. If they overlap, compare an earlier complete ending with keeping the new thought through its finish.

Play the exact last seconds alone and let the player fall silent. With repeated sounds, check for a faint pickup or one more hit after the apparent finish. Does the last sound have time to fade? Listen to the next discarded second separately. If you hear part of a word or decay you need, extend it. If a new sound has already started in the cut, back up before its onset or keep it through its finish. Recheck after fitting the duration. Keep the playback pause out of the timeline.

Before the first preview, check each selected span in order, including the very first and last frames. Compare the first few consecutive frames with one another and do the same at the exit. Include a frame outside each trim when available. Follow a fixed detail such as a rim or a post. A small jump just inside the trim can be a second cut baked into the source. If one frame belongs to the discarded view, leave it out. At fixed length recover that time on a stable neighboring view. Check both sides again with sound, including words already on screen. Say when individual frames cannot be checked.

### Framing and movement

Check subject size, headroom, space in the direction of travel and distracting edges at delivery aspect. Follow the action out to its furthest reach. A centered face can still leave a telling gesture or a tool cropped out. Try shifting the frame before widening it. If the original flat shot already cuts off the action, look for another take or flag the missing detail.

Start with a steady projection and check what the source movement already reveals. Compare it with a move at the same times. Begin on a cue, vary speed with the action and land where the eye should rest. For a reveal, compare both ends side by side. If little changes, hold or choose a clearer destination.

On a turn, frame the landing before setting the approach. Leave space ahead of the person. Start following before the face reaches an edge, ease off as the gaze settles and verify the hands and lower edge throughout. Avoid a last-second push into a face. On a panorama still, choose a foreground reference and a destination. Try a shorter arc if the middle shows only empty space. Leave time to read both ends.

For a requested follow before assembly, use plan_source_follow on the selected panorama interval when supported. Verify the chosen person in the first projected frame and again after crossings or occlusion. Keep only continuous observed runs. If the subject disappears, try holding a wider view or cutting away. Do not follow a different person to fill the gap. Never infer identity from a detection.

For manual keys match the first view at zero and use strictly increasing local timeUs values less than the shot duration. Use plan_camera_path once for eligible fixed-FOV panorama video. Keep zoom keys and already smoothed tracks out of it. Inspect between keys, across the longitude seam, at the fastest turn and just before the exclusive end. If the camera rushes to catch a turn, try a wider view through the turn and spread the move over more time. Compare at normal speed with the same cuts and sound. Check for new distractions at the edges.

For a narrated reveal, locate the words that name the subject and the destination. Rehearse against those words. Check the frame as the phrase ends. If the destination arrives late, adjust one part of the move at a time. For example, bring the tilt forward while preserving the pan and sound. Check what enters at the edges as the view widens or tilts, including equipment and the camera operator. If the requested destination stays hidden, explain what the source actually shows.

### Rhythm and sound

Choose [sound and music](workflow.md) while timing is flexible. With embedded music, listen through a phrase on each side of a proposed cut. Continue the pulse across it. Has a beat gone missing, an attack doubled or a new instrument entered abruptly? Try changing the lead-in to stay in the action’s musical passage. Compare with playing straight through. Keep a jump in energy when it lands on a visible change. Leave the release audible. If no ending serves both, keep the requested outcome and flag the compromise.

Compare the outgoing and incoming frames for eye position, direction, scale, horizon, brightness and color. For a difficult match, track one shared detail across the cut. Check where it lands and how much bright sky or dark foreground replaces it. Compare a different direction or cut order if the story permits. Use prepare_preview only on an empty editable timeline.

## Review and refine the trial

Once the trial is ready, watch it at normal speed using the playback checks below. Can you identify the subject, follow the action and see the result? Listen through the sequence without looking. Where would a listener think something new started? Check those moments against the picture, including changes already in the source. Replay the closing gesture or phrase to the exact stop. If the player masks the edge, let the audition run into silence without changing the cut. Step back through the last view. Find the last audible attack or syllable and watch what caused it. Does it finish this action or start the next one? If it hangs, move the ending, recover time upstream and check both cuts again. State any unchecked assumptions.

1. Bind review_sequence and show_preview to the returned previewId. Follow the [playback checks](workflow.md). Check the opening, the most demanding action or move and the final image against the brief. When picture and sound both matter, review them together before choosing the priority fix. Watch muted for visual continuity, then with sound at normal speed for pacing, words and musical resolution.
2. Use the [creative review criteria](review.md) to find the moment where a viewer is most likely to lose the thread. Play from the previous action through the next. Compare one alternative at the same length, then replay the original. If the change moves the problem to a neighboring cut or costs a better moment, keep the original. Watch through the very last frame. After the apparent ending, do we hear a new thought or see another subject introduced and abandoned? Check against the source before changing it. If the trial works, keep it. If playback failed, follow [recovery](workflow.md) before judging the cut.
3. For a new cut you are assembling, fix a clear problem within the brief before presenting it. For a targeted revision stay within the requested change. Keep the verified complete input and comparison times. Try the smallest useful change using the pending-cut procedure above. Check the result at the same event, both neighboring cuts and the ending. Verify protected settings and total duration. If worse, restore the verified input through that procedure and check the new ID again. Stop if evidence runs out or a requirement conflicts. Never revise during read-only review.
4. Show the final trial from the start. Report the important change, what stayed fixed and anything unchecked. Stop at preview for a trial. For save or export follow the entry's delivery rules.
