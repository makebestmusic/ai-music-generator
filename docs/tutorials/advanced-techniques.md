# Advanced Techniques

> Pro tips and advanced production strategies on [MakeBestMusic](https://makebestmusic.com/)

## Overview

Take your AI music production further with advanced **Custom Mode**, **Persona**, **Reference**, and post-production workflows on [MakeBestMusic](https://makebestmusic.com/).

## Custom Mode Mastery

### Full Control Workflow

Use **Custom Mode** inside [Create Music](https://makebestmusic.com/app/create-music-new) for precise control:

```text
1. Write structured lyrics with square-bracket meta tags
2. Enter comma-separated attributes in Styles (Optional)
3. Set Vocal Gender and v-Vox (or attach a Persona / Reference)
4. Fine-tune Advanced Options (Exclude styles, Weirdness, Style Influence, Duration)
5. Preview, regenerate weak chorus sections, and split stems if needed
```

### Comma Separation for Clarity

Always separate attributes with commas inside `Styles (Optional)`:

```text
Gothic style, alternative metal, ethereal female vocal, dark string accents, 140 BPM, B minor
```

Compare that with a long run-on sentence—comma-separated tags help the model parse genre, instruments, and tempo cleanly.

### Using Advanced Options Effectively

- **Exclude styles**: List instruments or genres you want to avoid (note: signature instruments tied closely to your main genre may still appear lightly).
- **Weirdness (0%–100%)**: Higher values create more experimental chord progressions; extreme values may drift from your target style.
- **Style Influence (0%–100%)**: Controls how strictly the track follows `Styles (Optional)`. Keep both `Style Influence` and `Audio Influence` **below 90%** in Reference mode to avoid audio distortion.

## Bracket Techniques

### Section & Colon Instructions

Place tags on their own line using colons (`:`) inside square brackets:

```text
[Verse 1: soft acoustic guitar, building]
Starting lyrics here...

[Chorus: full band, powerful, anthemic]
Main hook here...

[Bridge: stripped back, intimate piano]
Emotional pivot here...
```

### Vocal & Choir Directions

```text
[Verse 1: female mezzo, ethereal]
Floating on the wind...

[Chorus: male bass, powerful]
Rising from the ashes!

[Final Chorus: male & female duet, mixed choir]
Together we stand...
```

### Instrumental & Transition Cues

Keep instrumental cues inside square brackets (never parentheses) so they are not sung as lyrics:

```text
[Interlude: 8bars, guitar solo, emotional]

[Build-up: drums intensifying]

[Drop: full band, heavy bass]

[Outro, Fade out]
```

## Style Layering

### Multi-Layer `Styles (Optional)` Descriptions

Layer genre, texture, and mix feel in one comma-separated line:

```text
Indie folk foundation, ambient electronic textures, orchestral string swells, warm vintage analog mix, 98 BPM
```

### Era Blending

Combine era cues cleanly:

```text
1980s synth-pop meets modern bedroom pop, warm analog synths, crisp modern drums, 116 BPM
```

### Unified Genre Fusion Formulas

Enter the **unified fusion genre** rather than stacking conflicting base genres:

| Base + Addition | Unified Style Cue to Enter |
|-----------------|----------------------------|
| Folk + Electronic | `Folktronica` |
| Rock + Orchestral | `Symphonic Rock` |
| Hip-Hop + Jazz | `Jazz Rap` |
| Country + Pop | `Country Pop` |
| R&B + Lo-Fi | `Chill R&B` |

## Emotional Arc & Dynamic Contrast

### Building Tension Across Sections

Use section tags in your **Lyrics** box to shape energy from verse to climax:

```text
[Intro 8bars: sparse, atmospheric]

[Verse 1: whispered, intimate, acoustic guitar]
Soft opening...

[Verse 2: stronger vocal, light percussion]
Building lyrics...

[Pre-Chorus: rising energy, synth swells]
Almost there...

[Chorus: full band, powerful, layered harmonies]
The payoff!

[Bridge: piano only, vulnerable]
Quiet contrast...

[Final Chorus: maximum intensity, choir]
Climactic release!

[Outro, Fade out]
```

## Lyric Engineering

### Syllable Optimization

Match syllables to natural musical phrases:

```text
5 syllables (tight fit): Walking through the rain
4 syllables (cleaner 4/4): Walkin' through the rain
```

### Phonetic Considerations

| Easier to Sing | Harder to Sing |
|----------------|----------------|
| Open vowels (`ah`, `oh`, `ay`) | Dense consonant clusters (`ks`, `tch`) |
| Flowing two-syllable words | Tongue-twister technical terms |
| Conversational phrasing | Overly long run-on lines |

## Production Specification

Add concise mix and space cues directly inside `Styles (Optional)`:

```text
Vocals forward, light compression, subtle vocal doubling, punchy drums, warm supporting bass
Close intimate mix: dry vocals, minimal reverb
Wide epic mix: lush hall reverb, wide stereo spread
Vintage mix: warm tape saturation, live room ambience
```

## Copyright & Content Guidelines

- **Use owned or licensed audio**: When using **Reference**, **AI Voice Cover**, or **Split Music**, upload only your own recordings or licensed audio—avoid copyrighted commercial songs.
- **Original concepts**: Write original lyrics and virtual artist concepts rather than imitating real-world celebrities.

## Iteration Strategies

### The Refinement Loop

```text
Create -> Listen -> Identify Weak Sections -> Regenerate Chorus or Adjust Styles -> Finalize
```

### Section-Specific Chorus Regeneration

If your verses sound great but the hook falls flat, use **Chorus Regeneration** to re-roll only the chorus without losing your verse melody or groove.

### A/B Testing Prompts

Test small, focused changes across versions:

```text
Version A: Upbeat pop, female vocal, acoustic guitar, 120 BPM
Version B: Energetic pop, bright female vocal, jangly electric guitar, 122 BPM
```

## Multi-Song Projects & Album Consistency

### Keeping a Consistent Sound Across Tracks

1. **Save a Persona**: Extract a vocal **Persona** from your favorite track or voice sample so every song on an EP shares the same singer.
2. **Reuse Core Style Anchors**: Keep your primary genre, BPM range, and mix texture consistent across songs.
3. **Use Reference Mode**: Condition new songs on an existing track's groove while keeping `Style Influence` and `Audio Influence` below 90%.
4. **Export Stems for DAW Mixing**: Use [AI Stem Splitter](https://makebestmusic.com/app/split-music) (5-stem Normal or 12-stem Advanced) and [AI Mastering](https://makebestmusic.com/app/ai-mastering) to unify loudness across your project.

## Quick Reference: Pro Techniques

| Technique | How to Apply |
|-----------|--------------|
| Section & bar tags | `[Intro 8bars]`, `[Verse 1: acoustic]`, `[Outro, Fade out]` |
| Vocal & choir tags | `[female mezzo]`, `[male & female duet]`, `[mixed choir]` |
| Dynamics & drops | `[Build-up]`, `[Drop]`, `[Break]` |
| Clean style parsing | Comma-separated tags in `Styles (Optional)` |
| Album consistency | Reuse **Persona** + **Stem Splitter** + **AI Mastering** |

## Related Resources

- **[AI Music Generator](https://makebestmusic.com/)** - Return to MakeBestMusic homepage
- **[Official Guide](https://makebestmusic.com/guide)** - Complete guide to Persona, Reference, Extend, and Meta Tags
- **[All AI Music Tools](https://makebestmusic.com/online-tools)** - Explore Stem Splitter, AI Mastering, AI Cover, and Song Translator

---

**Ready for advanced creation?** [Open Create Music](https://makebestmusic.com/app/create-music-new)
