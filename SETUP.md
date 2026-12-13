# Installation — Adhesh GitHub profile redesign

This package is intended for **github.com/adhesh04/adhesh04**, the repository that GitHub renders on your profile.

## Files to deploy

```
adhesh04/
├── README.md
└── assets/
    ├── identity-dark.svg         # static / dark theme
    ├── identity-light.svg        # static / light theme
    ├── identity-mobile-dark.svg  # phone / dark theme
    ├── identity-mobile-light.svg # phone / light theme
    ├── system-flow-dark.svg      # animated / dark theme
    ├── system-flow-light.svg     # animated / light theme
    ├── system-flow-mobile-dark.svg  # phone / dark theme
    └── system-flow-mobile-light.svg # phone / light theme
```

`SETUP.md` is for your reference, not essential to deploy.

## Easiest method (website)

1. Open your profile repository: https://github.com/adhesh04/adhesh04
2. Copy the *existing* README to a backup (or use Git history to revert).
3. Add/upload the eight new SVG files to `assets/`; leave existing assets alone initially.
4. Replace the repository's root `README.md` with the new `README.md` in this package.
5. Commit changes to `main`. Open **https://github.com/adhesh04** in a signed-out tab.
6. Check on mobile and in GitHub dark and light appearances.
7. Once happy, optionally remove no-longer-used old SVG files (`hero.svg`, old cards and dividers) in a *separate* cleanup commit.

## Via terminal

After cloning the original repo, copy this package's `README.md` and eight SVGs into the clone; then:

```bash
git add README.md assets/identity-*.svg assets/system-flow-*.svg
git commit -m "Redesign profile README with lightweight local artwork"
git push origin main
```

## Why the top should be faster

The first heading, bio, links, and accomplishments are **actual Markdown text**, not an SVG. Even if images take time to load, the content remains visible. There are no third-party stats-card image APIs or badge services. The signature graphic is static and small; phone-sized assets are separate; the schematic lower down uses only CSS animation, no scripts and no remote resources.

**Important:** positioning the animation farther down does *not* guarantee browser lazy loading inside GitHub. GitHub controls loading behavior. The improvement is that the profile is useful without waiting for graphics, and the number of image requests is deliberately small.

## Things to double-check

- **Current links:** project names and target URLs were checked against your public GitHub repositories in December 2026.
- **Public claims:** the work/metrics and KaarTech dates come from your previous README, not a private HR record. Review before publishing.
- **Portfolio URL:** your previous PythonAnywhere address could not be verified, so it was intentionally omitted. Reinsert it in the contact line if working.
- **Animations:** SVG CSS animation can vary in browsers and GitHub's image proxy. All diagrams have a meaningful static appearance and use `prefers-reduced-motion` to turn off movement when possible.
- **Profile sidebar:** set the GitHub display name to "Adhesh Murali" and add a concise biography via GitHub profile settings.
- **Pinned repositories:** Pin EmoFocusAI, Financial_Document_Analyzer_AI, and Public-Transit-Route-Optimisation-System to reinforce the same story below the README.

## Style tokens

- Base: `#0D141E` / `#F7F9FC`
- Text: `#F3F6FC` / `#162337`
- Signal blue: `#80ADFA` / `#285EB4`
- Mint: `#78D4BA` / `#187D70`
- Native type, sparse linework, intentional negative space

## Rendering notes

A GitHub profile README is not a full website. It cannot run JavaScript or reliably control image-loading strategy. The design uses documented GitHub-supported Markdown and theme-aware and viewport-aware `<picture>` elements instead.
