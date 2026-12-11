# Learning Studio narration

Recorded clips for Learning Studio lessons, made offline with Kokoro-82M (voice "Kokoro Heart", speed 0.9, -20 LUFS, mono MP3 24 kHz 32 kbps) by `tools/narrate.py` in muck83/LearningStudio.

Served by GitHub Pages at `https://muck83.github.io/learning-studio-audio/<lesson-id>-v<version>/<key>.mp3`, where `key` is the FNV-1a hash of the spoken line. Each lesson folder has a `manifest.json` listing its lines. Lines without a clip use the browser's voice.
