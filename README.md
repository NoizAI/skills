# Unmute your intelligent bot
<img width="1760" height="608" alt="banner" src="https://github.com/user-attachments/assets/79efa5ae-e056-426c-ae67-362dd0f44963" />

English | [简体中文](./README.zh-CN.md)

Add natural speech to your AI assistant with skills, hosted **Voice MCP**, or **speech, voice cloning, emotion and sound effects APIs** from [Noiz](https://developers.noiz.ai/?utm_source=github_skills).

## Connect via Hosted Voice MCP (Claude Code, Cursor, Codex, VS Code)

[![Noiz AI MCP connector](https://glama.ai/mcp/connectors/io.github.NoizAI/noiz/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.NoizAI/noiz)

Connect to Noiz with OAuth 2.1 to synthesize speech, clone voices, create sound effects and transcribe audio without a local server or API key. Run this command in Claude Code.

```bash
claude mcp add --transport http noiz https://noiz.ai/v1/mcp
```

- **10,000 free characters included** on every new account — no credit card required.
- **Step-by-step setup (Cursor 1-click, Claude Code, Codex, Claude Desktop, VS Code)**: [developers.noiz.ai/guides/voice-mcp](https://developers.noiz.ai/guides/voice-mcp?utm_source=github_skills)
- **Pricing & free tier**: [developers.noiz.ai/guides/tts-pricing](https://developers.noiz.ai/guides/tts-pricing?utm_source=github_skills) ($1 Starter Pack, standalone credit packs from $5, tiered pay-as-you-go pricing)
- **Voice cloning & emotion TTS API**: [developers.noiz.ai/guides/voice-cloning-emotion-tts](https://developers.noiz.ai/guides/voice-cloning-emotion-tts?utm_source=github_skills) · [API Docs](https://developers.noiz.ai/docs/api-documentation.html?utm_source=github_skills) · [llms.txt](https://developers.noiz.ai/llms.txt?utm_source=github_skills)

## Install with `npx skills add`

```bash
# List skills from GitHub repository
npx skills add NoizAI/skills --list --full-depth

# Install a specific skill from GitHub repository
npx skills add NoizAI/skills --full-depth --skill tts -y

# Install from GitHub repository
npx skills add NoizAI/skills

# Local development (run in this repo directory)
npx skills add . --list --full-depth
```

## Highlights

- 🔒 Secure and local-first: run skills on your own machine to keep sensitive text and assets localized.
- 🧠 Character-style controls: tune fillers, emotion, and speaking presets for companion-like output.
- 🎙️ Production-ready voice: from quick TTS generation to timeline-aligned rendering.
- 📤 One-command delivery to chat platforms: generate speech and send it as a native voice message to Feishu, Telegram, or Discord — zero extra code.

## Available skills

| Name | Description | Documentation | Run command |
|------|-------------|---------------|-------------|
| tts | Convert text into speech with Kokoro or Noiz: simple mode, timeline-aligned rendering, precise duration control, and reference-audio voice cloning. | [SKILL.md](./skills/tts/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill tts -y` |
| chat-with-anyone | Chat with any real person or fictional character in their own voice by automatically finding their speech online, extracting a clean reference sample, and generating audio replies. | [SKILL.md](./skills/chat-with-anyone/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill chat-with-anyone -y` |
| characteristic-voice | Make generated speech feel companion-like with fillers, emotional tuning, and preset speaking styles. | [SKILL.md](./skills/characteristic-voice/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill characteristic-voice -y` |
| video-translation | Translate and dub videos from one language to another, replacing the original audio with TTS while keeping the video intact. | [SKILL.md](./skills/video-translation/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill video-translation -y` |
| daily-news-caster | Fetch the latest real-time news and automatically generate a dual-host conversational podcast with audio. | [SKILL.md](./skills/daily-news-caster/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill daily-news-caster -y` |
| sound-fx | Generate any sound effect from a text description — animals, ambience, cartoon sounds, sci-fi, and more. One command, 1–30 seconds, WAV/MP3/FLAC output. | [SKILL.md](./skills/sound-fx/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill sound-fx -y` |
| text-to-music | Generate a full song with vocals from a music description and lyrics (your own, or written for you), or cover an existing song in a new style with its lyrics auto-recognized. Two variants per request, MP3 output. | [SKILL.md](./skills/text-to-music/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill text-to-music -y` |
| music-video | Build a 24fps music video from an existing song, either as p5.js animation or by assembling local stills and clips. | [SKILL.md](./skills/music-video/SKILL.md) | `npx skills add NoizAI/skills --full-depth --skill music-video -y` |

`music-video` needs `ffmpeg`. Code mode also needs Node.js, Google Chrome, and git. Hybrid mode reads only local images and clips: it does not upload them or call an image or video generation API.

## Quick Verify

For example, characteristic-voice
```bash
bash skills/characteristic-voice/scripts/speak.sh \
  --preset comfort -t "Hmm... I'm right here." -o comfort.wav
```

## English Audio Demos

Sample outputs for quick listening (MP4 for inline playback):

- Breaking news style


https://github.com/user-attachments/assets/e1e75371-49e2-4858-9993-428d999c3723




- Mindful calm style  


https://github.com/user-attachments/assets/d2e6472d-9edf-449d-a5ee-51ad7e19a861





- Podcast intro style  


https://github.com/user-attachments/assets/e8f78ffa-7f12-4475-b1af-09161b3ee01b



- Startup hype style  


https://github.com/user-attachments/assets/0d3b8af9-2288-4a63-9246-2748ed232b0e



## Noiz API Key (recommended)

For the best experience (faster synthesis, emotion control, instant voice cloning), create a free API key at [developers.noiz.ai/api-keys](https://developers.noiz.ai/api-keys?utm_source=github_skills) (**10,000 free characters included, no credit card required**):

```bash
export NOIZ_API_KEY="your_api_key_here"
python3 skills/tts/scripts/tts.py config --set-api-key "$NOIZ_API_KEY"
```

The key is persisted to `~/.config/noiz/api_key` and loaded automatically. Alternatively, pass `--backend kokoro` to use the local Kokoro backend.

Looking for standalone Python, Node.js, cURL, Kotlin, C#, or **LiveKit Agents** voice integrations? See [NoizAI/noizAPIExamples](https://github.com/NoizAI/noizAPIExamples).

## Contributing

For skill authoring rules, directory conventions, and PR guidance, see `CONTRIBUTING.md`.

## Feedback & Discussion
[Join Developer Discord](https://discord.gg/Qy7rDUBfWJ)

## Project Trends

### GitHub Star Trend

[![Star History Chart](https://api.star-history.com/image?repos=NoizAI/skills&type=date&legend=top-left)](https://www.star-history.com/?repos=NoizAI%2Fskills&type=date&legend=top-left)

### Git Clone Trend

[![Git Clone Trend](./Clones.png)]()
