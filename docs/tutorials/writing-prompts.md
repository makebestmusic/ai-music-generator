# Writing Effective Prompts

> Master the art of AI music prompting on [MakeBestMusic](https://makebestmusic.com/)

## Overview

The quality of your songs on [MakeBestMusic](https://makebestmusic.com/) directly reflects how clearly you write your prompts. This guide shows you how to structure comma-separated `Styles (Optional)` prompts and lyrics tags inside [Create Music](https://makebestmusic.com/app/create-music-new).

## The Anatomy of a Great Prompt

### Essential Components

A complete `Styles (Optional)` prompt includes up to six concise elements separated by commas (`,`):

```text
1. Genre/Style  - One clear primary genre or unified fusion
2. Instruments  - Core lead and rhythm instruments
3. Vocals       - Vocal tone and delivery (paired with Vocal Gender)
4. Tempo        - BPM and rhythmic feel
5. Mood         - Emotional tone and atmosphere
6. Production   - Mix clarity and sonic character
```

### Example: From Basic to Studio-Ready

**Level 1 - Basic:**
```text
Pop song
```

**Level 2 - Better:**
```text
Upbeat pop, female vocal
```

**Level 3 - Good:**
```text
Upbeat pop, female vocal, acoustic guitar, bright production
```

**Level 4 - Studio-Ready (`Styles (Optional)`):**
```text
Upbeat indie pop, jangly acoustic guitar, shimmering synth pads, warm intimate breathy female vocal, 118 BPM, steady driving rhythm, nostalgic hopeful golden-hour mood, bright airy organic mix
```

## Genre Specification

### Be Specific About Genre

Broad genre words produce generic results. Narrow down to a specific subgenre:

| Instead of | Try |
|------------|-----|
| Pop | Synth-pop, Indie pop, Power pop, Bedroom pop |
| Rock | Alt-rock, Punk rock, Post-rock, Indie rock |
| Electronic | House, Techno, Ambient, Drum and bass |
| Hip-Hop | Boom bap, Trap, Lo-fi hip-hop, Cloud rap |

### Combining Genres Without Conflicts

Avoid stacking two conflicting base genres in the same `Styles` box. Use unified fusion terms instead:

```text
Folktronica (indie folk with electronic textures)
Orchestral synthwave
Country pop
Jazz rap with soulful hooks
```

## Instrument Selection

### Specifying Instruments

Detail creates sonic clarity:

- **Vague**: `Guitar and drums`
- **Specific**: `Jangly electric guitar, vintage tube amp warmth, tight punchy drums with crisp snare, melodic bassline`

### Guiding Arrangement Roles

```text
Fingerpicked acoustic guitar lead, warm synth pads, subtle strings, light brush drums, glockenspiel chorus accents
```

## Vocal Direction

### Vocal Characteristics

Pair the **Vocal Gender** selector with descriptive vocal cues in `Styles (Optional)`:

| Element | Examples |
|---------|----------|
| **Tone** | Warm, Bright, Dark, Raspy, Deep baritone |
| **Style** | Belting, Breathy, Spoken, Falsetto, Layered harmonies |
| **Emotion** | Joyful, Melancholic, Fierce, Tender |
| **Delivery** | Intimate, Powerful, Laid-back, Urgent |

### Example Vocal Cues

```text
Warm soulful male tenor, subtle rasp, controlled vibrato, intimate verses, powerful chorus
Ethereal dreamy female alto, airy floating delivery, whispered verses, soaring harmonies
```

## Tempo and Rhythm

### Specifying BPM

| Genre | Typical BPM |
|-------|-------------|
| Ballad | 60–80 |
| Pop | 100–130 |
| Rock | 110–140 |
| Dance / House | 118–130 |
| Drum & Bass | 160–180 |

### Rhythm Descriptions

```text
Driving four-on-the-floor beat
Syncopated off-beat groove
Laid-back shuffle feel
Punchy staccato rhythm
Flowing legato phrasing
```

## Mood and Atmosphere

### Emotional Vocabulary

| Basic | Nuanced |
|-------|---------|
| Happy | Euphoric, Carefree, Triumphant, Playful |
| Sad | Melancholic, Wistful, Heartbroken, Bittersweet |
| Angry | Fierce, Frustrated, Rebellious, Defiant |
| Calm | Serene, Peaceful, Meditative, Dreamy |

### Atmospheric Cues

In **Simple Mode**, vivid scene descriptions work especially well:
```text
Late-night drive through empty city streets
Morning coffee and golden sunlight
Standing on a cliff overlooking the ocean
```

## Production Quality

### Sonic & Mix Cues for `Styles (Optional)`

```text
Clean polished radio-ready mix
Raw organic live-room feel
Lo-fi warmth with subtle vinyl crackle
Spacious mix with lush reverb and delay
Vocals forward and clear, deep low end, crisp highs
```

## Advanced Techniques

### Using Meta Tags in Lyrics

Use square-bracket tags with colons (`:`) to control song structure inside the **Lyrics** box:

```text
[Intro: instrumental, building atmosphere]
[Verse 1: soft, intimate]
[Pre-Chorus: building energy]
[Chorus: full arrangement, powerful]
[Bridge: stripped back, emotional]
[Outro, Fade out]
```

### Describing a Sound Without Naming Real Artists

Describe the production traits instead of referencing real-world musicians:

- **Acoustic Pop**: `Acoustic-driven pop, percussive guitar loops, intimate male vocal, folk-inspired melody`
- **Minimalist Dark Pop**: `Dark minimalist pop, whispered intimate vocal, heavy sub-bass, bedroom aesthetic`

## Prompt Templates (`Styles (Optional)`)

### Pop Song Template

```text
[Subgenre] pop, [key instrument], [vocal tone and delivery], [BPM] BPM, [rhythm feel], [mood], [production quality]
```

### Rock Song Template

```text
[Subgenre] rock, [guitar tone], [drum style], [vocal power and grit], [BPM] BPM, [energy mood], [live or polished mix]
```

### Electronic Template

```text
[Subgenre], [synth types], [vocal style or toggle Instrumental ON], [BPM] BPM, [beat pattern], [mood], [mix character]
```

## Common Mistakes

### Avoid These

| Mistake | Problem | Fix |
|---------|---------|-----|
| Too vague | Generic results | Add genre, instrument, vocal, and BPM cues |
| Overly long prose | Confuses style parsing | Use concise comma-separated tags |
| Conflicting genres | Muddy arrangement | Stick to one cohesive genre and use section tags for contrast |
| Clichés | Flat output | Use specific instrument and texture words |

### Contradiction Example

- **Avoid**: `Calm relaxing music with aggressive drums and screaming vocals`
- **Better**: Use section tags in Lyrics (`[Verse 1: calm acoustic]` -> `[Chorus: powerful drums, intense vocal]`)

## Iteration Strategy

### Refine Your Prompts

1. **Create** an initial preview in [Create Music](https://makebestmusic.com/app/create-music-new)
2. **Listen** critically to melody, vocals, and instrumentation
3. **Adjust** specific tags in `Styles (Optional)` or use **Chorus Regeneration** to fix just the hook
4. **Fine-tune** `Weirdness` or `Style Influence` in `Advanced Options`

### Keep Notes

Track which cues give you the best results:

```text
✓ "jangly guitar" produces a crisp indie tone
✓ "118 BPM" locks in an upbeat pop groove
✗ "experimental" alone is too vague
✓ "golden hour feeling" adds warm nostalgia
```

## Quick Reference

| Need | Prompt Element |
|------|----------------|
| Genre | `Indie pop`, `Lo-fi hip-hop` |
| Instruments | `Acoustic guitar, synth pads` |
| Vocals | `Warm breathy female vocal` |
| Tempo | `120 BPM, steady groove` |
| Mood | `Nostalgic, bittersweet` |
| Production | `Polished, radio-ready` |

## Related Resources

- **[Prompt Structure Guide](../prompts/structure-guide.md)** - Official universal prompt formula
- **[Meta Tags Guide](../resources/meta-tags.md)** - Complete square-bracket tag reference
- **[AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio)** - Draft structured lyrics to pair with your prompts
- **[Official Guide](https://makebestmusic.com/guide)** - Full MakeBestMusic documentation

---

**Ready to create?** [Try Your Prompts in Create Music](https://makebestmusic.com/app/create-music-new)
