# Alicia English Subtitles

A subtitle workflow for long Chinese teaching videos that need accurate English subtitles on a phone screen.

It was built while subtitling a 27-minute Baduanjin lesson with 570 subtitle lines, traditional Chinese medicine terms, movement cues, and diagrams. The hard part was not typing subtitles. It was keeping meaning, timing, body cues, and readability together.

## How to use

Give your AI assistant this `SKILL.md`, then provide your edited video, Chinese transcript, or existing subtitles and ask it to follow the workflow below. For example: “Use alicia-english-subtitles to review this video and return one complete issue list before exporting.”

This repository contains the workflow and review rules. It does not include the original video, full subtitles, or local automation scripts.

## Workflow

1. Transcribe the Chinese speech, keeping the speaker's own words and short movement cues. Mark anything unclear instead of guessing.
2. Understand the professional context before translating. Keep named sources and specialist terms; do not replace the speaker's explanation with a generic one.
3. Translate into clear English. Check movement cues against the body part actually being cued.
4. Build subtitles in a structured format. Keep negations with the action they modify, and keep words such as Let, Where, If, When, and They with their own sentence instead of leaving them stranded on the previous screen.
5. Review independently against the original speech, the English text, and the picture. Automated checks can find timing and line-length problems; they cannot catch a mistranslated cue.

## Sample gate

Before exporting a long video, render a phone sample that includes the opening, the longest English line, the fastest speech, a bright background, and a movement-cue passage. Check it full-screen on a phone: readable without zooming, no overflow, no cropped text, and nothing hidden under platform buttons, captions, or the top search bar.

Only export the full video after the sample passes.

## Batch review

Check the whole video once and return one complete list, grouped by wording, translation, timing, and style. Fix in one batch, then recheck the changed passages plus the start, middle, and end. State clearly which parts were listened to, which were only automatically checked, and which remain unverified.

## Diagrams

Check each diagram at two sizes: enlarged, for text and line placement; and in the finished phone frame, for actual readability. Accept Chinese and English versions separately, and record which version the video uses.
