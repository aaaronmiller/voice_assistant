# Changelog

## [Unreleased]

### Added
- Added a lean local voice assistant MVP using Parakeet STT, OpenWakeWord wake detection, RMS silence detection, Ollama responses, and espeak-ng TTS.
- Added Echo-Node v2 with Kokoro ONNX TTS, Silero VAD barge-in, OpenWakeWord `hey_jarvis`, and WSL2/Windows install scripts.
- Added v2 configuration docs, Kokoro voice audition tooling, custom wake-word sample recording, terminal Enter hotkey triggering, and an Echo-Node installation/configuration skill.
- Added Fedora 43/PipeWire install support, Hermes API-server integration, Odysseus `/api/v1/chat` integration, and a grounded council review document.
- Added Fedora/GNOME and Windows hotkey launch installers for Echo-Node v2.
- Added MIT license, deployment guide, ASCII project title, and a terminal configuration/deployment wizard.

### Changed
- Updated v2 setup to accept any Python 3.11+ interpreter instead of requiring the exact `python3.11` command.
- Replaced stale Hermes WebSocket integration notes with Hermes OpenAI-compatible API-server routing.
