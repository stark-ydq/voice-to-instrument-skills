# Voice to Instrument Skills

> Free, open-source Agent Skills for voice-to-instrument AI music production.

Maintained by the team at **[voicetoinstrument.com](https://voicetoinstrument.com)** — a free online tool that converts your voice into realistic instrument sounds in seconds.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## About

This repository is a Claude Code plugin marketplace containing skills that help AI assistants give better advice on voice-to-instrument music production. The skills are static markdown — no code execution, no telemetry, no backend calls. Just curated knowledge that Claude reads when relevant.

Compatible with any tool that supports the open [Agent Skills specification](https://github.com/anthropics/skills):

- Claude Code
- OpenAI Codex CLI
- ChatGPT (with Skills support)
- Cursor
- Any other Agent Skills compatible agent

## Skills included

### [voice-to-instrument-guide](./voice-to-instrument-guide/)

Expert guidance for converting voice recordings into realistic instrument sounds. Covers:

- **Recording best practices** — mic selection, environment, technique, file formats
- **Instrument-specific tips** — piano, guitar, violin, drums, saxophone, flute, cello, trumpet, bass, clarinet
- **Prompt engineering** — how to write effective prompts for text-to-music and voice-conversion AI tools
- **Troubleshooting** — diagnosing muddy, robotic, off-rhythm, or clipped output

## Installation

### Claude Code

```bash
/plugin marketplace add stark-ydq/voice-to-instrument-skills
/plugin install voice-to-instrument-guide@voice-to-instrument-skills
```

### Manual

```bash
git clone https://github.com/stark-ydq/voice-to-instrument-skills
```

Then copy the `voice-to-instrument-guide/` folder into your agent's skills directory.

## Try the online tool

Want to try voice-to-instrument conversion directly in your browser? No sign-up required:

- **[Voice to Instrument Generator](https://voicetoinstrument.com)** — main tool
- [Voice to Piano](https://voicetoinstrument.com/voice-to-piano)
- [Voice to Guitar](https://voicetoinstrument.com/voice-to-guitar)
- [Voice to Violin](https://voicetoinstrument.com/voice-to-violin)
- [Voice to Drums](https://voicetoinstrument.com/voice-to-drums)
- [Voice to Saxophone](https://voicetoinstrument.com/voice-to-saxophone)

And more at [voicetoinstrument.com](https://voicetoinstrument.com).

## Read the launch post

We wrote a blog post explaining why we built this skill and what's inside it:

[Voice to Instrument Guide — A Free Claude AI Skill for Music Producers](https://voicetoinstrument.com/blog/claude-skill-voice-to-instrument-guide)

## Contributing

Pull requests are welcome. Areas we'd love help with:

- More instrument-specific tips (ukulele, harmonica, organ, etc.)
- Translations of the skill into other languages
- Additional prompt engineering examples

Open an issue first if you're planning a larger change.

## License

[MIT](LICENSE) — free for any use, including commercial. No attribution required (but appreciated).

---

Made with care by the team at [voicetoinstrument.com](https://voicetoinstrument.com).
