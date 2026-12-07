# Stickman skill voiceover upgrade

Version: 1.1.0 (voiceover enhancement)

## Added
- `scripts/tts.py` supports Kokoro, Edge-TTS and Piper.
- Separate optional dependency files under `requirements/`.
- `references/voiceover.md` documents generation, timing, audio mixing, host limitations and model/service licensing.
- Narration workflow now generates audio before film duration and shot timing are finalized.

## Changed
- Skill no longer describes ElevenLabs as the only voiceover route.
- Script playbook is provider-neutral.
- Existing supplied-audio workflow remains available.

## Compatibility note
The skill cannot guarantee that Claude Free's browser runtime can install dependencies, download models, access Edge-TTS, launch Chromium or run FFmpeg. Kokoro and Piper are local runtimes; Edge-TTS requires network access. The package includes a fallback path and requires the host to be tested before claiming end-to-end MP4 generation.

## Preserved
The original uploaded ZIP was not modified. This package is a separate derived version.
