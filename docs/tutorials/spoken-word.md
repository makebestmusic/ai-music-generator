# Spoken Word & Narration in AI Music

> Learn how to add speech and narration to your AI songs on [MakeBestMusic](https://makebestmusic.com/)

## Overview

Sometimes you want spoken elements in your music—narration, recitation, or spoken-word poetry. [MakeBestMusic](https://makebestmusic.com/) supports these techniques in **Custom Mode** inside [Create Music](https://makebestmusic.com/app/create-music-new) through square-bracket annotation tags and parentheses.

## Annotation Tags for Speech

### Primary Tags

Use these tags to signal spoken delivery:

| Tag | Effect | Best For |
|-----|--------|----------|
| `[Recitation]` | Clear spoken delivery | Announcements, intros |
| `[Narration]` | Storytelling voice | Narrative passages |
| `[Spoken Paragraph]` | Conversational speech | Dialogues, monologues |
| `[Sprechgesang]` | Speech-song hybrid | Artistic expression |

### Usage Examples

**Opening Narration:**
```text
[Narration]
They say every story has a beginning.
This one starts on a rainy Tuesday night.

[Verse 1]
Standing at the window watching drops fall down
...
```

**Mid-Song Recitation:**
```text
[Chorus]
We're dancing through the night...

[Recitation]
And in that moment, everything changed.
Nothing would ever be the same again.

[Verse 2]
The morning sun revealed...
```

## Parentheses Technique

Wrapping short lines in parentheses can cue spoken or whispered delivery:

```text
(This is the story of an unforgettable night.)
(Where dreams and reality collided.)

[Verse]
Under the stars we made our plans...
```

### Combined Approach

For clearer separation between speech and singing, combine a bracketed tag with parentheses:

```text
[Narration]
(The night was quiet. Everything was changing.)

[Verse]
We didn't know what was coming next...
```

## Creating Effective Spoken Sections

### Keep It Natural

Write as people naturally speak:

**Too Formal:**
```text
[Narration]
The protagonist subsequently commenced their journey.
```

**Natural:**
```text
[Narration]
And just like that, I started walking.
```

### Rhythm Matters

Even speech has rhythm. Keep line lengths balanced:

```text
[Spoken Paragraph]
Every night (3) I wonder (3)
What tomorrow brings (4)
Will the dawn (3) remind me (3)
Of all forgotten things (5)
```

### Emotional Direction

Guide the delivery with colon cues inside brackets:

```text
[Narration: whispered, intimate]
She told me a secret that night...

[Narration: urgent, excited]
Then suddenly, everything made sense!
```

## Use Cases

### Storytelling Songs

Create narrative-driven music:

```text
[Narration]
Chapter One: The Meeting

[Verse 1]
I saw you standing there in the crowd
A face that stood out, singing loud

[Narration]
Little did I know, that moment would change everything.

[Chorus]
From that day on...
```

### Spoken Intros & Outros

Frame your song with speech:

```text
[Intro: spoken]
(Welcome to the show. Tonight, we're going to take a journey.)

[Verse 1]
The lights go down, the music starts to play...
```

```text
[Final Chorus]
...forever and always

[Outro: spoken]
(Thank you for listening. Until next time.)
```

### Poetry Integration

Blend spoken poetry with sung choruses:

```text
[Spoken Paragraph]
What is love but a whisper in the dark
A flame that flickers, leaves its mark

[Verse 1: sung]
Love is everything I see in your eyes
The truth behind the pretty lies
```

### Dramatic Moments

Create impact through contrast:

```text
[Verse: building intensity]
Running faster, can't slow down
Heart is racing, losing ground

[Spoken: sudden stop]
(Then silence.)

[Chorus: explosive]
WE RISE AGAIN!
```

## Tips for Success

### Experimentation Helps

Because AI vocal interpretation varies by genre and tempo, it may take a couple of tries to get spoken cues exactly right.

**Strategy:**
1. Pair `[Narration]` or `[Spoken]` tags with parentheses
2. Keep spoken lines concise
3. Separate spoken sections cleanly from sung verses
4. Iterate or adjust `Styles (Optional)` if needed

### Clear Boundaries

Make spoken sections distinct from sung lyrics:

**Unclear:**
```text
The story begins and we're dancing in the moonlight
```

**Clear:**
```text
[Narration]
(The story begins.)

[Verse]
We're dancing in the moonlight
```

### Smooth Transitions

Connect spoken and sung elements:

```text
[Narration: building]
(The moment was finally here...)

[Pre-Chorus: emerging into melody]
And I knew what I had to do

[Chorus: full singing]
I took the leap of faith!
```

## Common Issues

### Problem: AI Sings Instead of Speaks

**Solutions:**
- Combine `[Narration]` or `[Spoken]` with `(parentheses)`
- Keep spoken lines short and conversational
- Add an `[Interlude]` or `[Break]` before the spoken line

### Problem: Unnatural Speech

**Solutions:**
- Write conversationally
- Read aloud before creating your track
- Use natural punctuation (commas and periods)
- Avoid overly dense vocabulary

### Problem: Timing Issues

**Solutions:**
- Keep spoken passages brief
- Use clear tag boundaries
- Separate transitions with `[Build-up]` or `[Break]`

## Genre-Specific Applications

### Hip-Hop / Rap

```text
[Intro: spoken]
(Yeah, check it out, let me tell you something...)

[Verse 1: rhythmic flow]
Coming through with the flow so clean
Representing every single dream
```

### Electronic / EDM

```text
[Vocal Sample: spoken]
(Are you ready for this?)

[Build-up]

[Drop]
```

### Rock / Alternative

```text
[Spoken: intense]
(They told us we couldn't do it. They said we'd never make it.)

[Verse 1: powerful]
But here we are, standing tall!
```

### Folk / Acoustic

```text
[Narration: warm, nostalgic]
(My grandmother used to tell me stories about the old days, before the city grew...)

[Verse 1: gentle acoustic]
She'd sit by the fire, eyes aglow
```

## Quick Reference

| Want | Use | Example |
|------|-----|---------|
| Clear speech | `[Narration]` | Storytelling |
| Recited words | `[Recitation]` | Poems, quotes |
| Casual speech | `[Spoken Paragraph]` | Dialogue |
| Speech-singing | `[Sprechgesang]` | Artistic delivery |
| Simple speech | `(Parentheses)` | Short spoken lines |

## Related Resources

- **[Meta Tags Guide](../resources/meta-tags.md)** - Complete reference for structure and vocal tags
- **[AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio)** - Draft structured lyrics and spoken intros
- **[Official Guide](https://makebestmusic.com/guide)** - Full MakeBestMusic documentation

---

**Ready to add narration?** [Open Create Music](https://makebestmusic.com/app/create-music-new)
