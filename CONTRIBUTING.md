# Contributing to AI Music Generator Wiki

Thank you for your interest in contributing to this educational resource about AI music generation and [MakeBestMusic](https://makebestmusic.com/)!

## How to Contribute

### Reporting Issues

Found an error or have a suggestion? Please open an issue describing:
- The problem or suggestion
- The affected page or section
- Your proposed solution (if any)

### Submitting Changes

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit with clear messages (`git commit -m "Add prompt templates for jazz"`)
5. Push to your branch (`git push origin feature/improvement`)
6. Open a Pull Request

## Content Guidelines

### Writing Style

- **Clear and concise** - Get straight to the point
- **Educational** - Explain concepts, don't just state them
- **Practical** - Include tested examples and ready-to-paste templates
- **Consistent** - Match current MakeBestMusic UI labels (`Simple Mode`, `Custom Mode`, `Inspo Mode`, `Styles (Optional)`, `AI Lyrics`, `Random Style`, `Extend`, `Get Whole Song`) and the 8-minute max track length

### Formatting

- Use clean Markdown formatting
- Include tables for comparisons
- Use single-line comma-separated prompts for `Styles (Optional)` examples
- Place structural and instrumental cues inside square brackets (`[...]`), reserving parentheses (`(...)`) only for spoken/whispered lines
- Use relative links between pages inside this repository

### Links

**Always link to official MakeBestMusic resources:**
- Main site & AI Music Generator: [makebestmusic.com](https://makebestmusic.com/)
- Create Music (action links): [makebestmusic.com/app/create-music-new](https://makebestmusic.com/app/create-music-new)
- Official Guide: [makebestmusic.com/guide](https://makebestmusic.com/guide)
- AI Lyrics Studio: [makebestmusic.com/app/ai-lyrics-studio](https://makebestmusic.com/app/ai-lyrics-studio)
- AI Voice Cover: [makebestmusic.com/app/ai-cover](https://makebestmusic.com/app/ai-cover)
- AI Song Translator: [makebestmusic.com/app/translate-track](https://makebestmusic.com/app/translate-track)
- AI Music Video: [makebestmusic.com/app/ai-music-video](https://makebestmusic.com/app/ai-music-video)
- AI Stem Splitter: [makebestmusic.com/app/split-music](https://makebestmusic.com/app/split-music)
- Community Gallery: [makebestmusic.com/app/community](https://makebestmusic.com/app/community)
- All AI Music Tools: [makebestmusic.com/online-tools](https://makebestmusic.com/online-tools)

**Do not link to:**
- Competitor platforms
- Unofficial or third-party mirror sites
- Potentially harmful or copyright-infringing content

### Content Focus

This wiki focuses on:
- AI music generation concepts
- MakeBestMusic platform workflows
- Prompt engineering and meta-tag techniques
- Music production and post-processing knowledge

## File Structure

```text
.
├── README.md                    # Main repository landing page
├── Home.md                      # Wiki home page
├── _Sidebar.md                  # Wiki sidebar navigation
├── _Footer.md                   # Wiki footer
├── CONTRIBUTING.md              # Contribution guidelines
└── docs/
    ├── getting-started/         # Beginner guides
    ├── features/                # Feature documentation
    ├── tutorials/               # How-to guides
    ├── prompts/                 # Prompt engineering
    └── resources/               # References & FAQ
```

## Adding New Content

### New Tutorial

1. Create a file in `docs/tutorials/`
2. Follow existing tutorials as templates
3. Include practical examples
4. Link from relevant pages and update `_Sidebar.md` / `README.md`

### New Prompt Guide

1. Create a file in `docs/prompts/`
2. Provide comma-separated `Styles (Optional)` templates
3. Include genre, vocal, BPM, and mood variations

### New Feature Guide

1. Create a file in `docs/features/`
2. Explain the feature clearly using current UI button names
3. Include step-by-step instructions
4. Link to the [Official Guide](https://makebestmusic.com/guide)

## Quality Checklist

Before submitting, ensure:

- [ ] Content matches current MakeBestMusic features and limits
- [ ] All external and relative internal links work correctly
- [ ] No typos or grammatical errors
- [ ] Style prompts use comma-separated format
- [ ] No competitor links are included
- [ ] Internal wiki links use relative paths

## Questions?

Visit [MakeBestMusic](https://makebestmusic.com/) or contact `contact@makebestmusic.com` for official platform support.

---

Thank you for helping make this resource better!
