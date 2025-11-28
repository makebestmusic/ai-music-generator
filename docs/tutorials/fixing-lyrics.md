# Fixing Lyric Errors

> Learn how to correct mistakes in AI-generated lyrics on [MakeBestMusic](https://makebestmusic.com)

## Overview

AI generation isn't perfect—sometimes lyrics contain typos, unclear words, or sections you want to change. While you can't directly edit existing songs, MakeBestMusic provides a workaround using the [Extend feature](https://makebestmusic.com/app/create-music-new).

## Understanding the Challenge

### Why Direct Editing Isn't Possible

Generated songs have synchronized lyrics and music. Changing text would:
- Alter the rhythm and timing
- Misalign vocals with instrumentals
- Break the musical coherence

### The Solution: Extend & Regenerate

Use the Extend feature to regenerate sections with corrected lyrics while maintaining the song's musical style.

## Step-by-Step Fix Process

### Step 1: Identify the Error

Listen carefully and note:
- **What** needs fixing (typo, wrong word, unclear phrase)
- **When** it occurs (timestamp in the song)
- **Context** (surrounding lyrics)

### Step 2: Access the Extend Feature

1. Navigate to your song in [Create Music](https://makebestmusic.com/app/create-music-new)
2. Click the **Extend** button

### Step 3: Copy and Correct Lyrics

Extract lyrics from the error point onward and make corrections:

**Original (with error):**
```
[Chorus]
We're dancing in the moom light
Under stars so bright
```

**Corrected:**
```
[Chorus]
We're dancing in the moonlight
Under stars so bright
```

### Step 4: Configure Settings

| Setting | Action |
|---------|--------|
| **Style of Music** | Keep unchanged from original |
| **Extend from** | Set to timestamp just before the error |
| **New Lyrics** | Paste your corrected lyrics |

### Step 5: Generate Extension

Create the extended portion with corrected lyrics. The AI will generate new audio matching your corrections.

### Step 6: Merge with "Get Whole Song"

Use the "Get Whole Song" feature to:
- Combine the original good section
- With your corrected extended portion
- Into one complete, fixed track

## Example Workflow

### Before Fix

```
Song Timeline:
0:00 -------- 1:30 -------- 2:15 -------- 3:00
[Good]        [Error]       [Good]        [End]
              ↑
              Typo at 1:30
```

### Fix Process

1. **Keep**: 0:00 - 1:28 (just before error)
2. **Extend from**: 1:28
3. **New lyrics**: Corrected version from 1:28 onward
4. **Generate**: New ending with corrections
5. **Merge**: Get Whole Song

### After Fix

```
Song Timeline:
0:00 -------- 1:28 -------- 3:00
[Original]    [Regenerated with fix]
              [No error]
```

## Common Fix Scenarios

### Typo Correction

**Problem:** "moonligt" instead of "moonlight"

**Fix:** Copy lyrics from error point, correct spelling, extend from that timestamp.

### Wrong Word

**Problem:** AI interpreted "love" as "live"

**Fix:** Extend with explicit correct word in lyrics.

### Unclear Pronunciation

**Problem:** Lyrics are muddy or garbled

**Fix:**
- Simplify the syllables
- Add spacing in lyrics
- Use clearer words with similar meaning

### Missing Words

**Problem:** AI skipped or dropped words

**Fix:** Extend with emphasized words, possibly restructured for clarity.

## Tips for Successful Fixes

### Preserve Style Consistency

Always use the exact same style description:

```
Original: "Upbeat indie pop, acoustic guitar, female vocals, 118 BPM"
Extension: "Upbeat indie pop, acoustic guitar, female vocals, 118 BPM"
```

### Choose Clean Extend Points

Select timestamps where:
- There's a natural breath or pause
- Between phrases, not mid-word
- At musical transitions if possible

### Match Energy Levels

If fixing a chorus, ensure your corrected lyrics match the energy:

```
✗ Extending high-energy chorus with low-energy words
✓ Maintaining or building on the original energy
```

### Test Multiple Generations

Generate a few versions and pick the best:
- Each generation varies slightly
- Some will match the original better
- Choose the most seamless option

## Prevention Tips

### Before Generating

Review lyrics for:
- Spelling errors
- Clear syllable patterns
- Easy-to-pronounce words
- Logical flow

### During Writing

Use MakeBestMusic's spell-check features:
- Platform checks for obvious typos
- Review suggestions before generating

### Word Choice Matters

Some words generate clearer than others:

| May Be Unclear | Clearer Alternative |
|----------------|---------------------|
| Technical jargon | Simple words |
| Unusual names | Common names |
| Complex phrases | Direct statements |
| Rapid syllables | Spaced syllables |

## When to Regenerate Entirely

Sometimes it's easier to start fresh:

- Multiple errors throughout
- Style doesn't match expectations
- Overall quality issues
- Better creative direction emerged

## Quick Fix Checklist

- [ ] Identify exact error and timestamp
- [ ] Copy lyrics from error point onward
- [ ] Make corrections
- [ ] Match original style description exactly
- [ ] Set extend point before error
- [ ] Generate extension
- [ ] Review new section
- [ ] Get Whole Song to merge
- [ ] Final quality check

## Related Resources

| Topic | Link |
|-------|------|
| Extend Feature | [Music Extension](../features/music-extension.md) |
| Writing Lyrics | [Lyrics Generator](../features/lyrics-generator.md) |
| Create Music | [MakeBestMusic](https://makebestmusic.com/app/create-music-new) |
| Official Guide | [Modify Lyrics Docs](https://makebestmusic.com/docs/how-to/how-to-modify-generated-song-lyrics) |

---

**Need to fix something?** [Open Your Song](https://makebestmusic.com/app/create-music-new)
