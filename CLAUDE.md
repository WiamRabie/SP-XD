# CLAUDE.md — AI Assistant Guide for SP-XD

This file provides context for AI assistants (e.g., Claude Code) working in this repository.

---

## Repository Purpose

This is the **personal GitHub profile README repository** for [SP-XD (Somnath Paul)](https://github.com/SP-XD). When pushed to the `master` branch, `README.md` renders as the public-facing profile page at `github.com/SP-XD`.

There is no application code, build system, or test suite. The repository is purely a **profile/portfolio page** composed of:
- A single Markdown file (`README.md`)
- Animated GIF assets (`images/`)
- An optimized hero GIF (`hello-coders-optimized.gif`)

---

## Repository Structure

```
SP-XD/
├── README.md                        # GitHub profile page (the only file that matters)
├── hello-coders-optimized.gif       # Hero animation (800×138 px, 656 KB)
├── CLAUDE.md                        # This file
└── images/
    ├── hellocoders_rounded.gif      # Main greeting banner (1.8 MB)
    ├── dev-working_rounded.gif      # Dev activity animation (1.3 MB)
    ├── dino_rounded.gif             # Dinosaur mascot (560 KB)
    ├── letterbox.gif                # Decorative element (662 KB)
    ├── message.gif                  # Contact indicator (285 KB)
    ├── this_page_is.gif             # Page indicator (224 KB)
    ├── Developer.gif                # Learning indicator (93 KB)
    ├── linux_rounded.gif            # Linux indicator (55 KB)
    ├── hyperkitty.gif               # Linux mascot (43 KB)
    ├── lightning.gif                # Fun fact icon (6.6 KB)
    └── not-used/                    # Archived/superseded assets (do not use)
```

---

## README.md Conventions

The README uses a mix of standard Markdown and inline HTML. Key patterns to maintain:

### Layout & Structure
- Outermost wrapper: `<div align="center" width="50">` for centered content
- Sections separated by `<hr></hr>` tags
- Collapsible sections use `<details>` / `<summary>` HTML elements
- Stats section: `<div align="center">` wrapper around GitHub stat cards

### Badges
All badges use the [shields.io](https://shields.io) flat style:
```markdown
![Label](https://img.shields.io/badge/TEXT-COLOR?style=flat&logo=LOGO&logoColor=COLOR)
```
- Style is always `flat` (not `flat-square`, `for-the-badge`, etc.)
- Badge color scheme follows each technology's official brand color

### Image References
All images stored in this repo are referenced with **raw GitHub URLs** pointing to the `main` branch:
```markdown
https://github.com/SP-XD/SP-XD/blob/main/images/<filename>?raw=true
```
- Always append `?raw=true` for GIF/image rendering
- Images are wrapped in `<img>` tags (not `![]()` syntax) to allow width control

### Dart Code Block
The tools section includes a decorative Dart code snippet. This is cosmetic only and not executable:
```dart
class About extends Me {
  const myTools = { ... };
}
```
Update this block if tool/language additions are made elsewhere in the README.

### External Integrations
- **Spotify widget**: hosted at `https://spotify-readme.sp-xd.vercel.app/api/spotify`
- **GitHub Stats**: sourced from `https://raw.githubusercontent.com/SP-XD/profile-summary-cards/master/...`
- **Profile view counter**: `https://komarev.com/ghpvc/?username=SP-XD&style=flat&color=orange`
- **Hit counter**: `https://hits.seeyoufarm.com/...`

---

## Asset Conventions

- All active GIFs in `images/` use the `_rounded` suffix for the current design era
- The `not-used/` subdirectory holds superseded assets — do not restore or reference them
- When adding new images: prefer GIF format, use rounded corners for consistency, keep file sizes reasonable (aim for <1 MB)
- Image widths are set as percentages (`width="40%"`) to be responsive on mobile

---

## Git Workflow

- The **main branch is `master`** — this is the branch GitHub renders as the profile README
- Commit messages have historically been brief (e.g., `"Update README.md"`, `"feat: dark and optimised hello gif"`)
- There are no CI/CD pipelines, linters, or pre-commit hooks

### Branching (for AI-assisted changes)
AI assistants should work on `claude/...` feature branches and open a pull request targeting `master`.

---

## Development Guidelines for AI Assistants

1. **No build steps required.** Editing `README.md` and pushing is sufficient.
2. **Preserve the visual layout.** The README is carefully designed; avoid restructuring sections unless asked.
3. **Keep badges consistent.** Match the existing `flat` style and color conventions.
4. **Do not add files unnecessarily.** This repo is intentionally minimal.
5. **Image paths use `main` branch URLs.** If adding new images, push them to `master`/`main` before referencing them, or use relative paths for local preview.
6. **No testing needed.** Render-check by reviewing the Markdown source manually.
7. **Respect the `not-used/` directory.** Do not delete it (preserves history), but do not reference assets from it.

---

## Owner Profile Summary

| Field | Value |
|---|---|
| Username | SP-XD |
| Name | Somnath Paul |
| Telegram | [@spxd007](https://t.me/spxd007) |
| Currently Learning | Frappe |
| Interests | GNU/Linux, PC building, Movies |
| Primary Languages | Go, Dart, Python, JavaScript, Java, C++, C |
| Frameworks | Flutter, React Native, Chakra-UI |
| Databases | Firebase, SQLite, PostgreSQL |
| Editors | VSCode, Xcode, Sublime Text, Neovim |
| Design Tools | Figma, Adobe Photoshop, Adobe Lightroom, GIMP |
| Platforms | macOS, GNU/Linux, Windows |
