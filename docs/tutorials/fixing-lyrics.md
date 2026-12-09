# Fixing Lyric Errors

> Learn how to fix typos, mispronounced words, or weak lines in your songs on [MakeBestMusic](https://makebestmusic.com/)

## Overview

Even with clear prompts, AI vocals can occasionally mispronounce a word, skip a syllable, or sing a typo. On [MakeBestMusic](https://makebestmusic.com/), you do not need to throw away a great melody—you can fix lyric mistakes using **Chorus Regeneration**, **Reference (Lyric Adaptation)**, or **Extend + Get Whole Song** inside [Create Music](https://makebestmusic.com/app/create-music-new).

## Three Ways to Fix Lyric Errors

1. **Section-Specific Chorus Regeneration** *(Best for chorus mistakes)*: Re-roll only the chorus section while keeping your verse melody and groove intact.
2. **Reference Mode (`Lyric Adaptation`)** *(Best for rewriting verses while keeping the melody)*: Select your track in **Custom Mode -> Reference**, edit the lyrics, and keep the original vocal melody (keep `Style Influence` and `Audio Influence` below 90%).
3. **Extend + Get Whole Song** *(Best for fixing a specific timestamp onward)*: Regenerate from just before the mistake and merge the clean beginning with the corrected ending.

## Step-by-Step Fix Process (Extend + Get Whole Song)

### Step 1: Identify the Error

Listen carefully and note:
- **What** needs fixing (typo, wrong word, garbled syllable)
- **When** it occurs (exact timestamp)
- **Context** (a clean pause or breath point just before the mistake)

### Step 2: Open Extend in Create Music

1. Locate your track in your [Create Music](https://makebestmusic.com/app/create-music-new) library
2. Click the **Extend** button

### Step 3: Copy and Correct Lyrics

Paste the lyrics from the **Extension Start Point** onward and fix the mistake:

**Original (with typo):**
```text
[Chorus]
We're dancing in the moom light
Under stars so bright
```

**Corrected:**
```text
[Chorus]
We're dancing in the moonlight
Under stars so bright
```

### Step 4: Configure Extend Settings

| Setting | Action |
|---------|--------|
| **Styles (Optional)** | Keep the auto-populated original style prompt unchanged |
| **Extension Start Point** | Set to a clean pause just before the error |
| **New Lyrics** | Paste your corrected lyrics from that point onward |

### Step 5: Create Extension

Click **Create** to generate two **`Extend Song`** variations with your corrected lyrics, then audition both and pick the smoothest match.

### Step 6: Merge With `Get Whole Song`

Open **`More Options (...)`** on your chosen **`Extend Song`** segment and click **`Get Whole Song`**. MakeBestMusic merges the clean opening with your corrected extension into one **`Merge Song`** track.

## Example Workflow

### Before Fix

```text
Song Timeline:
0:00 -------- 1:30 -------- 2:15 -------- 3:00
[Clean]       [Error]       [Clean]       [End]
              ^
              Typo at 1:30
```

### Fix Process

1. **Keep**: `0:00 – 1:28` (stop right before the error)
2. **Extension Start Point**: `1:28`
3. **New Lyrics**: Corrected lines from `1:28` onward
4. **Create**: Audition the two **`Extend Song`** variations
5. **Merge**: **`More Options (...)`** -> **`Get Whole Song`**

### After Fix

```text
Song Timeline:
0:00 -------- 1:28 ------------------------ 3:00
[Original]    [Corrected Extend Song] -> [Merge Song]
```

## Common Fix Scenarios

### Typo Correction

**Problem:** `"moonligt"` instead of `"moonlight"`  
**Fix:** Fix the spelling in the lyrics, extend from just before the line (or use Reference Lyric Adaptation), and merge.

### Wrong Word or Skipped Syllable

**Problem:** Vocalist slurs or skips a word  
**Fix:** Simplify dense syllables, add line breaks for breathing room, or spell out phonetic spacing cleanly.

### Chorus Hook Needs Rewriting

**Problem:** Verses sound great, but a chorus line is off  
**Fix:** Use **Chorus Regeneration** or **Reference** mode rather than rebuilding the whole song.

## Tips for Successful Fixes

### Preserve Style Consistency

Keep your `Styles (Optional)` prompt identical:

```text
Original: Upbeat indie pop, acoustic guitar, female vocal, 118 BPM
Extension: Upbeat indie pop, acoustic guitar, female vocal, 118 BPM
```

### Choose Clean Extension Start Points

Pick timestamps where:
- There is a natural breath or pause
- A phrase or section ends (never mid-word)
- A chord resolves cleanly

## Prevention Tips

### Before Creating

Review your draft in **Custom Mode** or [AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio) for:
- Spelling accuracy
- Natural syllable counts
- Easy-to-pronounce phrasing

### Word Choice Matters

| May Sound Unclear | Clearer Alternative |
|-------------------|---------------------|
| Dense technical jargon | Simple everyday words |
| Unusual proper names | Phonetic or familiar words |
| Tongue-twister clusters | Spaced, open-vowel phrases |

## When to Start Fresh

Starting a new track is usually faster when:
- Multiple errors appear across every section
- The overall genre or tempo missed the mark
- You want a completely different vocal persona

## Quick Fix Checklist

- [ ] Note exact error and timestamp
- [ ] Decide between Chorus Regeneration, Reference, or Extend
- [ ] Fix spelling or simplify dense syllables
- [ ] Keep `Styles (Optional)` identical to the original
- [ ] Set **Extension Start Point** at a clean pause before the error
- [ ] Audition **`Extend Song`** takes and merge via **`Get Whole Song`**

## Related Resources

| Topic | Link |
|-------|------|
| AI Music Generator | [MakeBestMusic Home](https://makebestmusic.com/) |
| Writing Lyrics | [AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio) |
| Create Music | [Open Workspace](https://makebestmusic.com/app/create-music-new) |
| Official Guide | [makebestmusic.com/guide](https://makebestmusic.com/guide) |

---

**Need to fix a track?** [Open Create Music](https://makebestmusic.com/app/create-music-new)
