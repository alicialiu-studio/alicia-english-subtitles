---
name: alicia-english-subtitles
description: Create and review English subtitles for long Chinese teaching videos, especially movement, qigong, tai chi, and traditional Chinese medicine content. Use when accuracy, phone readability, timing, and batch review matter.
---

# Alicia English Subtitles

## Workflow

1. Transcribe the Chinese speech first. Preserve the speaker's own words, short movement cues, named sources, and specialist terms. Mark unclear speech instead of guessing.
2. Understand the professional context before translating. Do not replace the speaker's explanation with a generic fitness or wellness version.
3. Translate into clear English. Check every movement cue against the body part and action actually being cued. If one cue is wrong, check repeated cues in the same passage.
4. Build subtitles with timing tied to speech and action. Keep negations with the action they modify. Keep Let, Where, If, When, They, and similar words with their own sentence instead of stranding them on the previous screen. Do not remove key words before they are spoken.
5. Review independently against the original speech, English text, and picture. Automated checks may screen timing, line length, and structure, but they cannot verify meaning.

## Long videos

Work in resumable sections when needed, then unify terminology, timing, and style across the full video. Return one complete issue list grouped by wording, translation, timing, and style. Fix in one batch instead of asking for repeated continuation.

Save a checkpoint after each completed stage, recording the input versions and the outputs produced. On restart, resume from the last valid checkpoint. If a source file, subtitle file, or setting changes, rerun the affected stages.

Let local scripts scan the full video and list all structural issues at once. The model reads the summary first, then only the bilingual passages and context needed for judgment, instead of rereading large materials repeatedly. Review the full bilingual text in sections on the first pass, saving progress and conclusions per section; reuse reviewed, unchanged sections after an interruption. After batch fixes, rerun the script checks across the full video and focus semantic review on changed and affected passages.

## Phone sample gate

Before exporting the full video, render a phone sample containing the opening, longest English line, fastest speech, bright background, and a movement-cue passage. Check full-screen without zooming: readable text, no overflow or cropping, and no conflict with platform buttons, captions, or the top search bar. Export the full video only after the sample passes.

## Diagrams

Check diagrams enlarged for text and line placement, then again in the finished phone frame for readability. Review Chinese and English versions separately and record which version the video uses.

## Delivery

Deliver one clearly named latest version. State which parts received listening review, which received automated checks only, and which remain unverified.

Comparing track timestamps checks for timing drift introduced during export. To verify subtitle sync, play the exported video and spot-check the beginning, middle, and end against the original speech. For movement cues, also check that the subtitle appears with the action it describes.


## Revision checks

- **Reuse reviewed sections.** For example, review 60 seconds at a time with five seconds of context on either side. Save the decision and its reason. Reopen unresolved sections and any section whose source, captions, surrounding context or review rules changed. Keep listening and visual checks separate from text review.
- **Check across pauses.** Inspect adjacent cues even after a long pause or before a capital letter. In “Ready? They / turn left”, move “They” to the next cue. Check for a stranded subject after a comma as well. Preserve standalone commands such as “Stop.”
- **Limit edits to the request.** Keep a baseline and list the cues approved for editing. Compare wording, line breaks and timing before export. If cue numbers changed, align by time and content first. Stop export on unexpected changes, resolve them and repeat the comparison. Report any requested edits still outstanding.
