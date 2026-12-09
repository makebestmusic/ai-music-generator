# Music Extension Feature

> Build longer compositions with the Extend Music feature on [MakeBestMusic](https://makebestmusic.com/)

## Overview

The Music Extension feature allows you to take an existing track and append new musical segments to it, enabling full-length compositions up to **8 minutes** long.

## Key Features

### Extend Music

Add new sections to existing tracks while maintaining musical coherence.

**Capabilities:**
- Continue from a custom **Extension Start Point**
- Add new lyrics and section tags
- Auto-populate your original style prompt for consistency
- Create two extended variations labeled with the **`Extend Song`** tag

### Get Whole Song

Merge your original track and the selected extension segment into a single, seamless track.

**Output:**
- Unified composition labeled with the **`Merge Song`** tag
- Natural transitions between the original audio and extended section
- Option to reuse **Extend** on the merged track up to the 8-minute limit

## How to Extend Music

### Step 1: Select Your Song

Navigate to your track in the library and click the **Extend** button.

### Step 2: Configure Extension

| Setting | Description |
|---------|-------------|
| **Extension Start Point** | Exact timestamp where the new segment begins |
| **New Lyrics / Style** | Enter new lyrics and keep the auto-populated style consistent |
| **Track Name** | Rename the newly extended segment |

### Step 3: Create

Click **Create** to produce two extended variations. Both outputs represent only the extension segment and are tagged **`Extend Song`**.

### Step 4: Review & Select

Listen to both variations and choose the one with the smoothest transition.

### Step 5: Complete Song

Open the **`More Options (...)`** menu on your chosen extended track and click **`Get Whole Song`**. MakeBestMusic will merge the original track and extension into one complete song tagged **`Merge Song`**.

## Extension Best Practices

### Maintaining Consistency

```text
✓ Keep the same tempo (BPM) throughout
✓ Use consistent instrumentation
✓ Match vocal style and delivery
✓ Preserve emotional tone
✓ Avoid drastic style changes between segments
```

### Strategic Planning

Plan your full song structure before starting:

```text
Initial Track: Verse 1 + Chorus (1:30)
Extension 1: Verse 2 + Chorus (add 1:00)
Extension 2: Bridge + Final Chorus (add 1:30)
Total: ~4:00 complete song (extendable up to 8:00 max)
```

### Lyrical Continuity

Connect verses thematically:

```text
Verse 1: Introduce the situation
Verse 2: Develop the story
Bridge: Provide a new perspective
Final Chorus: Resolution or climax
```

## Common Extension Patterns

### Pattern 1: Standard Song

```text
Base:     [Verse 1] [Chorus]
Extend 1: [Verse 2] [Chorus]
Extend 2: [Bridge] [Final Chorus] [Outro]
```

### Pattern 2: Epic Build

```text
Base:     [Intro] [Verse 1]
Extend 1: [Pre-Chorus] [Chorus]
Extend 2: [Verse 2] [Intense Chorus]
Extend 3: [Bridge] [Final Chorus] [Outro]
```

### Pattern 3: Verse-Heavy

```text
Base:     [Verse 1] [Verse 2]
Extend 1: [Chorus] [Verse 3]
Extend 2: [Verse 4] [Final Chorus]
```

## Technical Tips

### Timestamp Selection

Choose an **Extension Start Point** that creates natural transitions:

| Good Points | Avoid |
|-------------|-------|
| End of phrases | Mid-word |
| After breath points | During held notes |
| At section endings | During instrumental solos |
| After chord resolution | At peak volume moments |

### Style Consistency

Keep the auto-populated style prompt intact when extending. Large style differences can prevent smooth transitions:

**Original:**
```text
Upbeat indie pop, acoustic guitar, female vocals, 118 BPM
```

**Extension (Same):**
```text
Upbeat indie pop, acoustic guitar, female vocals, 118 BPM
```

## Troubleshooting Extensions

### Issue: Abrupt Transition

**Cause:** Extension Start Point poorly chosen

**Solution:**
- Select an earlier or later timestamp
- Add transitional lyrics
- Include structural cue tags like `[Pre-Chorus]` or `[Break]`

### Issue: Style Mismatch

**Cause:** Style description changed significantly between segments

**Solution:**
- Keep the original style text consistent
- Avoid introducing conflicting genres mid-song
- Keep BPM identical

### Issue: Vocal Shift

**Cause:** Model interpreting vocal phrasing differently

**Solution:**
- Specify vocal details clearly in `Styles`
- Maintain similar lyric cadence
- Keep emotional cues consistent

## Credit Management

### Optimization Tips

- Check the credit cost displayed in the workspace before submitting
- Plan your song structure before creating extensions
- Pick the cleanest take before clicking **Get Whole Song**
- Use extensions purposefully within the 8-minute maximum track length

## Advanced Workflows

### Iterative Building

```text
1. Create base track -> Review -> Approve
2. Extend -> Review -> Approve
3. More Options (...) -> Get Whole Song -> Final review
4. (Optional) Extend the Merge Song track further up to 8 minutes
```

### Parallel Versions

Create alternate endings by extending from the same base track:

```text
Base Song
├── Extension A (Upbeat ending)
│   └── Merge Song A
└── Extension B (Acoustic stripped-back ending)
    └── Merge Song B
```

## Integration

Works seamlessly with:

- **[AI Music Generator](https://makebestmusic.com/)** - Create your initial song concept
- **[AI Voice Cover](https://makebestmusic.com/app/ai-cover)** - Apply custom vocal styles to your finished track
- **[AI Lyrics Studio](https://makebestmusic.com/app/ai-lyrics-studio)** - Draft lyrics for new verses and bridges
- **[Official Guide](https://makebestmusic.com/guide)** - Full platform documentation

## Quick Reference

| Action | Where |
|--------|-------|
| Extend Song | Track card -> **Extend** button |
| Get Whole Song | Extended track -> **More Options (`...`)** -> **Get Whole Song** |
| Create Music | [Open Create Music Workspace](https://makebestmusic.com/app/create-music-new) |

---

**Ready to build longer songs?** [Start Extending in Create Music](https://makebestmusic.com/app/create-music-new)
