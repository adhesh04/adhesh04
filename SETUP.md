# Adhesh04 / Systems Atelier V2 — Installation

This is a **visual-rich GitHub profile README**, designed using the content of your uploaded original `README(2).md` and custom SVG assets.

## Install

1. Download and unzip the package.
2. In GitHub, open `https://github.com/adhesh04/adhesh04`.
3. Back up your current `README.md` and `assets/` directory or commit them before replacing anything.
4. Copy the new `README.md` into the repository root and copy **all** new `.svg` files to `assets/`.
5. Do not delete your existing assets unless you have independently checked they are no longer needed.
6. Commit to the repository default branch and open your public GitHub profile in **dark mode, light mode and on mobile**.

The design uses `<picture>` elements for dark/light selection; the fallback is the dark SVG.

## What changed from the old version

- Restored the original sections: `whoami`, achievements, all five featured projects, extended project table, KaarTech experience, IEEE publication, detailed skills, GitHub stats, all certifications, awards, roles, education, and contact.
- Three **distinct new illustrated project diagrams** replace the compact old project cards.
- Static hero conveys visual identity without hiding the real Markdown heading or intro.
- Separate proof, production, publication, skill-atlas and footer panels add meaningful visual variety. Mobile-specific layouts are included for the hero, proof strip, and three flagship cards. Mobile-specific layouts are included for the hero, proof strip, and three flagship cards.
- Only `system-loop-*.svg` animates. Its CSS honors reduced-motion preferences in viewers that support it.
- Assets are repository-local vector graphics, not external image generation services.

## Performance and GitHub limitations

- All 32 local SVG files together are about 134 KB of uncompressed source. With GitHub-supported `<picture>` sources, a compatible browser selects one theme/viewport variant per image, avoiding downloading all 32. Compressed transfer size and server response time differ.
- There is **no promise of lazy loading**. Moving animation lower in the README is for information hierarchy, not guaranteed deferred fetching.
- Three optional remote GitHub statistics widgets are inside a collapsed `<details>` near the bottom. GitHub may still fetch them even when collapsed; for **zero external image dependencies**, delete the entire `github --pulse` `<details>` block while keeping the ordinary repository links above it.
- SVG and `<picture>` support may be affected by GitHub's sanitization/proxy. Test the actual public profile after publishing.
- Project links for Financial Document Analyzer and Transit Route Optimization use their current canonical repository names, verified by public GitHub redirects in December 2026.
- Three older projects (`Retro Rush`, `Budget Buddy`, `IoT Water Converter`) are plain text because the uploaded README linked them to the profile root rather than a dedicated public repo. Add exact repository links if available.
- The personal site was preserved from the original. Verify it is active before sharing this profile with recruiters.
- Publication details, achievements, awards, and experience descriptions come from **your uploaded original README**. Please fact-check anything that may have changed before publishing.

## Files

- `README.md` — complete GitHub Markdown profile.
- `assets/*-dark.svg` / `assets/*-light.svg` — theme-paired visuals, including dedicated `*-mobile-*` designs for the five most prominent images.
- `assets/system-loop-*.svg` — the only animated pair.
- `preview-dark.html`, `preview-light.html` — **local design previews** (not GitHub-hosted renders).

Design rule: no visual is the only place that critical information appears. All core claims, links and details are available in native text.
