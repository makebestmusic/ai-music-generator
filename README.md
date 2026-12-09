# AI Music Generator Wiki

<p align="center">
  <a href="https://makebestmusic.com/">
    <img src="https://makebestmusic.com/icon-128.png" alt="MakeBestMusic Logo" width="128" height="128">
  </a>
</p>

<p align="center">
  <strong>AI-Powered Music Generation &amp; Audio Production Platform</strong>
</p>

> A comprehensive guide to AI-powered music generation and the [MakeBestMusic](https://makebestmusic.com/) platform

## What is AI Music Generation?

AI music generation uses machine learning algorithms to compose, arrange, and produce music. Modern AI music generators leverage deep learning techniques including:

- **Neural Networks**: Learn patterns across melody, harmony, and rhythm
- **Transformers & Sequence Models**: Handle long-range song structures such as verses, choruses, and bridges
- **Diffusion & Audio Synthesis Models**: Render studio-style vocals and multi-instrument arrangements from text prompts

## About MakeBestMusic

[MakeBestMusic](https://makebestmusic.com/) is an all-in-one AI music generation platform that transforms text descriptions, lyrics, and audio references into complete tracks. Whether you are a content creator, musician, or producer, MakeBestMusic lets you compose songs, create music videos, translate vocals across languages, and split stems in one browser workspace.

### Key Features

| Feature | Description | Link |
|---------|-------------|------|
| **[AI Music Generator](https://makebestmusic.com/)** | Create complete songs with vocals or instrumentals from text prompts | [Create Music](https://makebestmusic.com/app/create-music-new) |
| **AI Lyrics Studio** | Draft structured verses, hooks, and genre-ready lyrics | [Create Lyrics](https://makebestmusic.com/app/ai-lyrics-studio) |
| **AI Voice Cover** | Swap vocals or clone your singing voice to cover any track | [Try AI Cover](https://makebestmusic.com/app/ai-cover) |
| **AI Song Translator** | Translate and re-sing tracks across 62 languages while keeping rhythm | [Translate Track](https://makebestmusic.com/app/translate-track) |
| **AI Music Video** | Turn finished songs into beat-synced story or lyric music videos | [Create Video](https://makebestmusic.com/app/ai-music-video) |
| **AI Mastering** | Polish your final mixdown for balanced loudness | [Master Audio](https://makebestmusic.com/app/ai-mastering) |
| **AI Stem Splitter** | Separate vocals, drums, bass, and backing instruments for DAW mixing | [Split Tracks](https://makebestmusic.com/app/split-music) |
| **AI Vocal Remover** | Isolate clean vocals or remove lead singing for karaoke and practice | [Remove Vocals](https://makebestmusic.com/vocal-remover) |
| **All AI Music Tools** | Browse audio utilities and 15+ genre-specific generators | [Browse Tools](https://makebestmusic.com/online-tools) |

## Documentation

For official product documentation, visit the [MakeBestMusic Official Guide](https://makebestmusic.com/guide), or browse the tutorials and references in this repository:

### Getting Started

- [Introduction to MakeBestMusic](./docs/getting-started/introduction.md) - Platform overview and first steps
- [Create Your First Song](./docs/getting-started/create-first-song.md) - Step-by-step tutorial
- [Creating Longer Songs](./docs/getting-started/creating-longer-songs.md) - Extend tracks up to 8 minutes
- [Share & Earn Credits](./docs/getting-started/share-and-earn.md) - Referral and community rewards guide

### Features Guide

- [AI Music Generator](./docs/features/ai-music-generator.md) - Complete guide to music creation
- [Voice Cover System](./docs/features/voice-cover.md) - Clone your voice and create AI covers
- [Lyrics Generator](./docs/features/lyrics-generator.md) - AI-powered lyric writing
- [Music Extension](./docs/features/music-extension.md) - Extend and merge full compositions

### Tutorials

- [Writing Effective Prompts](./docs/tutorials/writing-prompts.md) - Master `Styles (Optional)` prompting
- [Spoken Word & Narration](./docs/tutorials/spoken-word.md) - Add speech and narration to your music
- [Fixing Lyric Errors](./docs/tutorials/fixing-lyrics.md) - Correct lyrics with Chorus Regeneration, Reference, or Extend
- [Advanced Techniques](./docs/tutorials/advanced-techniques.md) - Pro workflows with Persona and stems

### Prompt Engineering

- [Prompt Structure Guide](./docs/prompts/structure-guide.md) - Official universal prompt formula
- [Genre & Style Prompts](./docs/prompts/genre-styles.md) - Comma-separated prompts for every genre
- [Mood & Atmosphere](./docs/prompts/mood-atmosphere.md) - Set the emotional tone
- [Prompt Templates](./docs/prompts/templates.md) - Ready-to-use prompt templates

### Resources

- [Music Genres Reference](./docs/resources/genres.md) - Complete list of supported genres
- [Meta Tags Guide](./docs/resources/meta-tags.md) - Square-bracket tags for song structure
- [FAQ](./docs/resources/faq.md) - Frequently asked questions
- [Glossary](./docs/resources/glossary.md) - AI music terminology

## Quick Start

### 1. Access the Platform

Visit [MakeBestMusic](https://makebestmusic.com/) and sign up to receive free starter credits for online creation and preview.

### 2. Choose Your Mode

- **Simple Mode**: Describe your song idea in plain language and let MakeBestMusic compose lyrics and music automatically
- **Custom Mode**: Control structured lyrics, `Styles (Optional)`, `Vocal Gender`, `Persona`, `Reference`, `Beat Box`, and `Advanced Options` (`Exclude styles`, `Weirdness`, `Style Influence`, `Duration`)
- **Inspo Mode**: Reshape and reimagine existing audio across seven creative workflows

### 3. Write Your Prompt

Enter comma-separated style attributes in the **Styles (Optional)** field, and use bracketed tags in the **Lyrics** box to guide song structure:

```text
Styles (Optional):
Upbeat pop, acoustic guitar, happy summer vibes, 120 BPM, bright female vocal

Lyrics:
[Intro]
[Verse 1]
Sunlight hits the open road...
[Chorus]
We're chasing golden skies tonight...
```

### 4. Create & Refine

Click **Create** to preview your track. You can regenerate specific sections (such as the chorus), extend the duration up to 8 minutes, or separate stems for further DAW editing.

## How AI Music Creation Works

```mermaid
graph LR
    A["Text Prompt or Lyrics"] --> B["AI Processing"]
    B --> C["Music Composition"]
    C --> D["Audio Synthesis"]
    D --> E["Final Song & Stems"]
```

1. **Input**: You provide a text prompt, structured lyrics, or reference audio
2. **Analysis**: The model interprets genre, mood, instrumentation, and section tags
3. **Composition**: Neural models arrange melody, harmony, and rhythm
4. **Synthesis**: Audio is rendered with vocals and instrumentals
5. **Output**: Preview online, create an AI music video, or export audio and stems on a paid plan

## Best Practices for AI Music

### Do's

- Specify genre, core instruments, vocal style, and BPM separated by commas
- Use square-bracket meta tags (`[Verse]`, `[Pre-Chorus]`, `[Chorus]`, `[Outro]`) for cleaner transitions
- Keep `Style Influence` and `Audio Influence` below 90% when using Reference mode to avoid distortion
- Iterate on chorus sections or style tags based on your preview results

### Don'ts

- Avoid vague prompts like "good music"
- Don't stack conflicting genre prompts in the same `Styles` field
- Avoid uploading copyrighted commercial audio when using Reference or Split Music

## Community & Support

- **Official Documentation**: [MakeBestMusic Guide](https://makebestmusic.com/guide)
- **Music Gallery**: [Explore Community Creations](https://makebestmusic.com/app/community)
- **All Online Tools**: [AI Music Tools Directory](https://makebestmusic.com/online-tools)
- **Blog**: [Tips, Guides & Updates](https://makebestmusic.com/blog)

## Contributing

This wiki is a community resource. See [CONTRIBUTING.md](./CONTRIBUTING.md) to report issues, share tested prompt templates, or contribute guides.

## License

This documentation is provided for educational purposes. All rights to the MakeBestMusic platform belong to their respective owners.

---

**Ready to create?** [Start Creating Music](https://makebestmusic.com/app/create-music-new)
