# ElevenLabs TTS Skill for OpenClaw Clinical Hackathon

This ClawHub skill adds **ElevenLabs text-to-speech** to your OpenClaw agent for clinical and healthcare projects.

## What it does

- Teaches the agent when and how to use ElevenLabs for **patient-facing voice**: instructions, reminders, discharge info, multilingual messages, and accessibility.
- Gates on **ELEVENLABS_API_KEY** so the skill is only active when the key is set.

## Setup

1. Get an API key at [elevenlabs.io](https://elevenlabs.io/) (free tier available).
2. Set `ELEVENLABS_API_KEY` in your environment, or in `~/.openclaw/openclaw.json` under `skills.entries.elevenlabs.apiKey` or `skills.entries.elevenlabs.env.ELEVENLABS_API_KEY`.
3. Install this skill into your workspace (e.g. copy into `./skills/elevenlabs/` or use `clawhub install` if published to ClawHub).

## Publish to ClawHub

From this directory:

```bash
clawhub publish . --slug elevenlabs --name "ElevenLabs TTS (Clinical)" --version 1.0.0 --tags latest,clinical,hackathon
```

## License

MIT
