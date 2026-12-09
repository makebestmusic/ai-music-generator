# Meta Tags Guide

> Control song structure, vocals, and transitions with square-bracket meta tags on [MakeBestMusic](https://makebestmusic.com/)

## Overview

Meta tags are square-bracket (`[...]`) instructions placed inside the **Lyrics** box in **Custom Mode** on [MakeBestMusic](https://makebestmusic.com/). They guide song structure, transitions, featured instruments, and vocal delivery.

> **Note:** Always place structural cues inside **square brackets** (`[...]`) rather than parentheses (`(...)`) so the AI treats them as production instructions instead of singing them as lyrics. Because generative models have natural variability, tags act as strong guidance rather than rigid rules.

## Structure Tags

### Basic Section Tags

| Tag | Purpose | Usage |
|-----|---------|-------|
| `[Intro]` | Opening section | Beginning of song |
| `[Verse]` | Story / narrative section | Main lyrical content |
| `[Pre-Chorus]` | Build to chorus | Creates anticipation |
| `[Chorus]` | Hook / refrain | Repeated memorable part |
| `[Interlude]` | Instrumental break | Musical breathing room |
| `[Bridge]` | Contrast section | Shift in melody or mood |
| `[Outro]` | Closing section | End of song |

### Numbered Sections & Bar Lengths

You can number sections and specify bar counts directly inside brackets:

```text
[Intro 16bars]

[Verse 1]
First verse lyrics...

[Interlude: 8bars]

[Verse 2]
Second verse lyrics...

[Outro, Fade out]
```

### Special Structural & Transitional Tags

| Tag | Purpose | Description |
|-----|---------|-------------|
| `[Hook]` | Catchy core phrase | Memorable centerpiece line |
| `[Refrain]` | Repeated line | Recurring lyric anchor |
| `[Build-up]` | Rising intensity | Energy increase before a drop |
| `[Drop]` | Impact moment | Full beat and bass release |
| `[Climax]` | Peak intensity | Highest emotional or dynamic point |
| `[Break]` / `[Breakdown]` | Stripped section | Reduced instrumentation |
| `[Sample Section]` | Sample highlight | Featured sampled motif |
| `[Lead-in]` | Section intro | Short transition into next part |
| `[Fade out]` | Smooth ending | Gradually lowers volume to end |

## Vocal Style Tags

### Section Vocal & Delivery Tags

Combine vocal types inside section brackets (using colons `:`), or pair them with `Vocal Gender`:

| Tag Example | Effect | Best For |
|-------------|--------|----------|
| `[Verse 1: female mezzo]` | Warm mid-range female lead | Storytelling verses |
| `[Verse 2: male bass]` | Deep baritone/bass vocal | Grounded, dramatic verses |
| `[Chorus: male & female duet]` | Two-voice duet | Emotional or anthemic hooks |
| `[Chorus: mixed choir]` | Full layered choir | Epic or uplifting choruses |
| `[Bridge: whispered]` | Quiet, intimate delivery | Stripped-back contrast |
| `[Intro: spoken]` | Speaking voice | Narrative openings |

### Additional Vocal Cues

```text
[female lead vocal with backing choir]
[teen lead vocal]
[male choir]
[Belting]
[Falsetto]
```

## Instrumental & Solo Tags

### Cue Tags

| Tag | Effect | Usage |
|-----|--------|-------|
| `[Guitar solo]` | Featured guitar | Rock, country, or pop bridges |
| `[Piano solo]` | Featured piano | Ballads and intros |
| `[Synth solo]` | Electronic lead | Synth-pop and EDM breaks |
| `[Drum Fill]` | Percussion break | High-energy transitions |
| `[Instrumental]` | Instrumental break | Non-vocal interlude sections |

*(Tip: To make an entire track with no vocals, switch the workspace toggle at the top from **Vocal Song** to **Instrumental**.)*

### Arrangement Tags

```text
[Full Band]
[Acoustic Only]
[Strings]
[Horns]
```

## Dynamic & Mood Tags

### Energy & Tempo Cues

| Tag | Effect | Description |
|-----|--------|-------------|
| `[Soft]` | Low energy | Quiet, gentle |
| `[Building]` | Increasing | Rising arrangement |
| `[Loud]` / `[Intense]` | High energy | Powerful, full-band impact |
| `[Half Time]` | Half-time groove | Heavy, spacious rhythmic shift |
| `[Double Time]` | Faster feel | Energetic rhythmic push |

### Emotional Markers

```text
[Emotional]
[Calm]
[Melancholic]
[Triumphant]
```

## Using Tags Effectively

### Placement & Colon Syntax

Place tags on their own line right above the lyrics they apply to, separating instrument or vocal details with colons (`:`) or commas (`,`):

```text
[Verse 1: acoustic guitar, soft female vocal]
These are the verse lyrics
Following the tag above

[Chorus: full band, layered harmonies]
This is the chorus part
Hook and memorable lines
```

## Example: Fully Tagged Song

```text
[Intro 8bars: ambient synth pads, mysterious]

[Verse 1: soft piano, intimate female vocal]
Walking through the empty streets tonight
Stars above reflecting city lights
Every step I take brings memories back
Of the love we had, now faded to black

[Pre-Chorus 1: building energy]
But I know, somewhere deep inside
There's a fire that refuses to hide

[Chorus 1: full band, powerful, anthemic]
Rise up from the ashes
We won't be defined by our crashes
Rise up, let them see
Everything we're meant to be

[Interlude: 8bars, guitar solo, emotional]

[Verse 2: driving rhythm]
Turning pain into something more
Opening up every closed door
What was broken now makes us whole
Stronger spirit, untouchable soul

[Pre-Chorus 2: building energy]
And I know, without a doubt
This is what life's all about

[Chorus 2: full band, powerful, anthemic]
Rise up from the ashes
We won't be defined by our crashes
Rise up, let them see
Everything we're meant to be

[Bridge: stripped back, piano only, emotional]
We've come so far
To become who we are
No going back now
We remember how

[Final Chorus: maximum intensity, mixed choir harmonies]
Rise up from the ashes
We won't be defined by our crashes
Rise up, let them see
Everything we're meant to be

[Outro, Fade out: gentle acoustic fade]
```

## Quick Reference

| Category | Common Tags |
|----------|-------------|
| **Structure** | `[Intro]` `[Verse]` `[Pre-Chorus]` `[Chorus]` `[Bridge]` `[Outro]` |
| **Transitions & Drops** | `[Build-up]` `[Drop]` `[Break]` `[Lead-in]` `[Fade out]` |
| **Vocals** | `[male & female duet]` `[mixed choir]` `[Whispered]` `[Spoken]` |
| **Instruments** | `[Guitar solo]` `[Piano solo]` `[Interlude: 8bars]` `[Acoustic Only]` |
| **Dynamics** | `[Soft]` `[Building]` `[Intense]` `[Half Time]` |

## Related Resources

- **[AI Music Generator](https://makebestmusic.com/)** - Return to MakeBestMusic homepage
- **[AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio)** - Generate structured lyrics with section tags
- **[Official Guide](https://makebestmusic.com/guide)** - Full documentation on Meta Tags, Styles, and `Extend Music`

---

**Use these tags:** [Open Create Music](https://makebestmusic.com/app/create-music-new)
