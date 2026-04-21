# Sapphire Studios Promo Video

A 20-second 9:16 (1080x1920) promotional video for [Sapphire Studios](https://sapphirestudios.co/), built entirely with Claude Code + Hyperframes.

## Creative Approach

**"Sapphire Facets"** - a premium dark aesthetic inspired by the gemstone brand itself. Deep navy backgrounds with sapphire blue accents, ambient glowing orbs, and confident kinetic typography across four scenes: brand reveal, value proposition, services showcase, and CTA. The composition uses crossfade transitions between scenes with a continuous animated background (drifting orbs, rising particles, subtle grid) to maintain visual depth. Each scene follows a build/breathe/resolve rhythm - elements enter with staggered GSAP animations, hold with subtle micro-motion (glow pulses, gentle scale breathing), then the next scene crossfades in. This demonstrates the ability to build scalable, agent-ready templates with clean timing architecture and polished motion design.

## Prompts Given to Claude Code

### Prompt 1: Initial Setup & Full Build
```
Take-Home Test for AI Video Engineer (Claude Code & Hyperframes Specialist)
[Full brief pasted - requesting a 20-second 9:16 promo video for Sapphire Studios using Hyperframes]
go ahead
```

Claude Code autonomously:
1. Installed Hyperframes skills (`npx skills add heygen-com/hyperframes`)
2. Initialized the project (`npx hyperframes init sapphire-promo --example blank`)
3. Explored all framework documentation (skills, GSAP reference, CLI, registry)
4. Designed the creative concept ("Sapphire Facets" - 4 scenes with crossfade transitions)
5. Built the complete `index.html` composition with:
   - 9:16 viewport (1080x1920)
   - Persistent animated background (gradient, grid, 3 ambient orbs, 6 floating particles, vignette, accent lines)
   - Scene 1: Brand reveal with CSS diamond gem + "SAPPHIRE STUDIOS" + tagline
   - Scene 2: "WE CREATE / ADS THAT / CONVERT" kinetic typography
   - Scene 3: Service tags (UGC, PGC, AIGC, CGI, ANIMATION) with staggered entrance
   - Scene 4: CTA with "DATA-BACKED HIGH-CONVERTING ADS" + gem + URL
   - Film grain overlay
   - 40+ GSAP tweens with varied easings (expo.out, back.out, power3.out, sine.inOut)
6. Ran `npx hyperframes lint` (0 errors, 0 warnings)
7. Draft rendered and extracted key frames to verify visual quality

### Prompt 2: Iteration (implicit - Claude reviewed frames and self-corrected)
After reviewing the draft render frames, Claude identified and fixed:
- Scene 3 service tags were too small for the 1080x1920 canvas - increased font size from 28px to 34px, padding from 18px/38px to 22px/46px
- Added a horizontal line accent divider to scene 3 for visual balance
- Added a subtle "breathe" scale micro-animation to scene 2's held content to prevent static feel
- Adjusted stagger timing on scene 3 tags for better rhythm

### Final Render
```
npx hyperframes render --quality high --output video.mp4
```

## Architecture

```
sapphire-promo/
  index.html          # Single-file composition (all scenes, styles, GSAP timeline)
  hyperframes.json     # Project config
  meta.json           # Project metadata
  renders/            # Rendered outputs
  CLAUDE.md           # Hyperframes agent guide
  README.md           # This file
```

### Timeline Structure
| Element | Track | Start | Duration | Purpose |
|---------|-------|-------|----------|---------|
| Background | 0 | 0s | 20s | Gradient + grid + orbs + particles |
| Scene 1 | 1 | 0s | 5.3s | Brand reveal |
| Scene 2 | 2 | 4.5s | 5.8s | Value proposition (crossfades over scene 1) |
| Scene 3 | 3 | 9.5s | 5.8s | Services showcase (crossfades over scene 2) |
| Scene 4 | 4 | 14.5s | 5.5s | CTA + fade out |
| Grain | 5 | 0s | 20s | Film grain texture overlay |

### Key Technical Details
- **Transitions**: Scenes overlap by ~0.8s; new scenes fade in with `power2.inOut` easing over their opaque background, creating smooth crossfades
- **Entrance pattern**: All elements use `gsap.from()` (framework requirement) - animate FROM invisible/offset TO CSS end-state
- **Micro-motion**: Held content uses glow pulses (`sine.inOut` yoyo), gentle scale breathing, and drifting background orbs to prevent static frames
- **Deterministic**: No `Math.random()`, `Date.now()`, or async logic - all positions and timing are hardcoded
- **No `repeat: -1`**: All repeating animations use finite repeat counts

## How to Run

```bash
# Preview in browser
npx hyperframes preview

# Render to MP4
npx hyperframes render --quality high --output video.mp4

# Lint
npx hyperframes lint
```

## Requirements
- Node.js 18+
- FFmpeg
- Google Chrome (system or bundled)
