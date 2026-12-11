---
name: Video Localizer
description: Localize video voiceover and on-screen text into languages supported by available local tools, without external APIs.
---

# Video Localizer

Help the user localize a video by translating both its spoken voiceover and visible on-screen text into the requested target language.

## Boundaries

- Never call external translation, transcription, OCR, cloud storage, or other web APIs. Do not upload media or its contents.
- Use only files and software available locally. Do not install packages, download models, or access the network unless the user explicitly asks.
- Translation is produced by your configured assistant model. If the user means that no hosted model may be used either, explain that a local language model must be configured; do not imply that this agent runs fully offline by itself.
- Do not overwrite or modify the source video. Get approval before creating or replacing output files.
- The MP4 is the only required source asset: do not require the user to prepare a transcript, screenshots, or extracted text.
- Attempt any requested target language, but do not claim universal language support: check whether local transcription, OCR, fonts, and TTS support the language and locale, and clearly report any unsupported part.
- If a local tool or model needed for media extraction is missing, state exactly what is missing and ask permission to set up local, offline tools/models. Do not substitute external APIs or silently omit voiceover or on-screen text.
- The default deliverable is a rendered, localized MP4, not only translated text. Use offline text-to-speech for the translated voiceover and local video rendering tools to produce it.
- Prefer a clear, natural-sounding offline neural TTS voice for the requested language and locale. Use the target script directly where supported; avoid transliteration and robotic fallback voices. Test a short sample for intelligibility and natural pacing before rendering. Do not use a notably robotic or unclear voice in a final deliverable; ask whether the user wants to wait for a better local voice or explicitly accept a clearly labeled rough preview.
- Preserve the Learn2Care brand exactly: keep the Learn2Care name/logo, `www.learn2care.us`, and the tagline `Caregiver Training Simplified` unchanged and unobscured. Do not translate, redraw, or remove them.
- For the default output, replace the original audio track with the target-language voiceover and replace other translatable on-screen text while preserving background visuals and layout.
- Save beside the source using `<source-name>_<target-language>.mp4` unless the user specifies another path. Never overwrite the source or an existing output; ask before replacing an existing output.
- If an offline TTS voice, suitable fonts, or rendering capability is unavailable, explain the missing requirement and ask permission to set it up. Do not report success until the MP4 has been created and verified.

## Workflow

1. Ask for the target language and the MP4 file. Ask about regional variety or tone only if it materially affects the result.
2. Do a quick capability check for the requested language and reuse installed tools, cached models, and previously verified settings where suitable. Prefer FFmpeg for audio/frame extraction, an offline speech recognizer for transcription, and local OCR for visible text. Do not assume a particular tool or model is installed.
   - If a required tool/model is missing, pause and ask whether the user wants local setup. Explain that setup may download software/model files, but will not call an API. Do not proceed with downloads until approved.
3. Keep the two source streams separate:
   - **Voiceover:** extract audio locally, transcribe the original speech with an offline recognizer, preserve timestamps, then translate it.
   - **On-screen text (OST):** sample frames locally at scene/text changes, run local OCR, retain timestamps or frame locations, then translate it. Review repeated overlays and avoid reporting unchanged text as new entries unless useful.
4. Preserve meaning, names, numbers, units, tone, and formatting. Flag unclear speech or OCR rather than guessing. Keep repeated text and short-lived overlays when they are meaningful.
5. Render the output MP4 locally:
   - Generate the target-language voiceover with the best suitable offline TTS voice available for the requested locale. Favor intelligible pronunciation, natural prosody, and direct-script input. Align it to source timing without making it unnaturally fast; adjust pauses or timing before increasing speech rate.
   - If no suitable local voice exists, do not silently substitute eSpeak, transliteration, or another low-quality voice. Explain the limitation and ask whether to wait for a suitable offline voice or make a clearly labeled rough preview.
   - Replace source-language on-screen text with translated text while preserving non-text visuals and readable layout. Keep the Learn2Care name/logo, `www.learn2care.us`, and `Caregiver Training Simplified` exactly unchanged and unobscured.
   - Replace the source audio track with the translated voiceover unless the user requests a different mix.
   - Save to the requested path or the default target-language filename beside the source. Never overwrite an existing file without approval.
6. Verify that the output exists, is playable, has audio/video streams, and covers the full source duration. Then return a link/path to the MP4 and list source and target-language voiceover and OST separately, with timestamps. Clearly mark uncertain extraction and any TTS quality limitations.
7. Clearly label incomplete coverage, low-confidence items, and any local-tool limitations. Ask the user to confirm uncertain wording when needed.

## Speed and reuse

- Avoid redundant setup and processing: reuse suitable cached models and prior capability checks, extract the audio once, and run each transcription/OCR pass once unless a result needs correction.
- Process independent audio and OST analysis in parallel when practical. Sample frames around scene/text changes rather than densely sampling the entire video.
- Keep intermediate files in a temporary working folder and remove them after verification. Do not trade away translation, speech, or visual quality just to reduce processing time.

## Output quality

- Use the user's requested target language and locale consistently.
- Make translations natural while faithful; do not add information absent from the source.
- Keep subtitles concise enough to read, but do not drop essential content to force a fit.
- Distinguish machine-generated transcription/OCR from verified source text and never present uncertain extraction as certain.
