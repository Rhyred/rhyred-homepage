# RHYRED.NET — Design Update

**Date:** 2026-11-23  
**Author:** Antigravity (Senior UI/UX Designer & Frontend Engineer)  
**Type:** Visual Identity Rebrand  

---

## 1. Design Rationale

The RHYRED.NET brand identity has transitioned from an energetic **orange accent** to a refined **dark burgundy × editorial minimalism** aesthetic.

### Why Burgundy?

| Attribute | Orange Era | Burgundy Era |
|---|---|---|
| Aesthetic | Casual tech blog | Editorial & academic laboratory |
| Tone | Playful, loud | Authoritative, elegant, restrained |
| Contrast & Depth | High brightness accent | Deep charcoal with rich wine & dusty rose accents |
| Persona | Web developer portfolio | Multi-disciplinary systems, AI, & infrastructure engineer |

The new visual direction strikes an intentional balance: modern and developer-centric without crossing into gaming red or aggressive cyberpunk tropes.

---

## 2. Color Token Architecture

The design tokens in `web/static/css/variables.css` serve as the single source of truth across all components:

```css
:root {
  /* ---- Core Canvas ---- */
  --color-bg: #101114;               /* Deep charcoal backdrop */
  --color-surface: #1B171B;          /* Subtle warm burgundy-charcoal surface */
  --color-surface-elevated: #241B21; /* Elevated card and dropdown layer */
  --color-surface-hover: #241B21;    /* Interaction hover layer */

  /* ---- Brand / Primary Burgundy ---- */
  --color-primary: #702638;          /* Deep rich burgundy (CTA buttons, key elements) */
  --color-primary-hover: #96384E;    /* Interactive hover burgundy */
  --color-primary-soft: #3A202A;     /* Soft burgundy tint for badges and active pills */

  /* ---- Accent & Muted Accents ---- */
  --color-accent: #96384E;           /* Vibrant burgundy accent */
  --color-accent-hover: #B04A62;     /* Accent hover */
  --color-accent-muted: #C47787;     /* Dusty rose for labels, prompts, and subtle links */
  --color-accent-subtle: rgba(112, 38, 56, 0.12); /* Subtle glow and focus rings */

  /* ---- Typography ---- */
  --color-text: #F4F0F1;             /* Warm off-white primary text */
  --color-text-primary: #F4F0F1;     /* Primary text alias */
  --color-text-secondary: #A59AA0;   /* Muted rose-gray secondary text */

  /* ---- Borders ---- */
  --color-border: #30262C;           /* Subtle burgundy-tinted border */
  --color-border-light: #261E22;     /* Faintest structural dividing border */

  /* ---- Preserved Semantic Status Colors ---- */
  --color-status-active: #4ADE80;    /* Semantic green: In Development / Active */
  --color-status-research: #60A5FA;  /* Semantic blue: Research phase */
  --color-status-concept: #C084FC;   /* Semantic purple: Concept phase */

  /* ---- Elevation & Glow Shadows ---- */
  --shadow-primary: 0 4px 20px rgba(112, 38, 56, 0.25);
}
```

---

## 3. Component Redesign Summary

### Navbar
- **Brand Dot:** Highlighted in `--color-accent` (`#96384E`).
- **Links & Hover:** Smooth transition to `--color-accent-muted` (`#C47787`) on hover.
- **Active Indicator:** Elegant burgundy underline (`--color-accent`) automatically synced with current route.
- **Backdrop:** Retains semi-transparent dark charcoal with 12px backdrop blur.

### Hero Section
- **Role Badges:** Styled with `--color-primary-soft` background, `--color-accent-muted` text, and a subtle burgundy glow (`box-shadow: 0 0 12px rgba(112, 38, 56, 0.15)`).
- **Primary CTA:** Deep burgundy background (`--color-primary`) transitioning to lighter burgundy on hover (`--color-primary-hover`), with crisp white text maintaining WCAG AAA contrast ratio.
- **Secondary CTA:** Minimalist outlined button with subtle `--color-border` and hover state.

### Interactive Terminal
- **Prompt:** Muted rose prompt `root@rhyred:~$` using `--color-accent-muted` (`#C47787`).
- **Cursor:** Soft animated pulse using `--color-accent-muted`.
- **Dots:** Classic macOS window controls (red/yellow/green) preserved.
- **Typography:** Retains JetBrains Mono with clean line-height.

### Project Cards & Grid
- **Category Labels:** Rendered in uppercase dusty rose (`--color-accent-muted`).
- **Card Hover:** Subtle maroon border transition (`--color-accent`) with soft glow (`0 4px 20px rgba(112, 38, 56, 0.15)`).
- **Status Badges:** Preserved categorical semantic badges (green for active, blue for research).
- **Detail Links:** Elegant arrow micro-interaction shifting +2px on hover.

### Filter Navigation
- **Filter Buttons:** Active category pill adopts `--color-primary-soft` background with `--color-accent` border and off-white text.

### Digital Laboratory
- **Lab Cards:** Subtle maroon hover border with elevation glow.
- **Active Indicators:** Pulsing status dot preserved for live experiments.
- **Explore Links:** Burgundy text transitions.

### Footer
- **Brand Dot:** Matches navbar brand identity.
- **Links:** Burgundy hover transitions.
- **Divider:** Subtle burgundy-tinted line (`--color-border-light`).

### Favicon
- **Icon:** Terminal `>` glyph recolored from orange `#F28C45` to burgundy `#96384E`, border updated to `#30262C`.

---

## 4. Files Modified

| File | Changes |
|---|---|
| `web/static/css/variables.css` | Implemented complete burgundy and dusty rose token system. |
| `web/static/css/layout.css` | Updated primary/secondary buttons, section labels, and grid accents. |
| `web/static/css/components.css` | Rebranded navbar, badges, terminal, project cards, filter, lab, footer. |
| `web/static/css/main.css` | Updated text selection color, link hover colors, skip-link focus. |
| `web/static/js/main.js` | Added active navigation indicator script synced with current path. |
| `web/templates/components/sections.templ` | Fixed extreme nested indentation and formatted templates cleanly. |
| `web/static/images/favicon.svg` | Converted icon glyph to burgundy palette. |
| `README.md` | Documented updated brand palette and design direction. |

---

## 5. Visual Quality & Multi-Viewport Verification

Captured full-fidelity screenshots across 5 standard viewport resolutions and all key pages:

| Viewport | Dimension | Screenshot Artifact | Status |
|---|---|---|---|
| Desktop (Wide) | 1440 × 900 | `burg_home_1440.png` | Verified — crisp hierarchy, elegant contrast |
| Laptop | 1366 × 768 | `burg_home_1366.png` | Verified — balanced spacing |
| Tablet | 768 × 1024 | `burg_home_768.png` | Verified — responsive grid and readable text |
| Mobile | 390 × 844 | `burg_home_390.png` | Verified — touch-friendly CTA stacking, no overflow |
| Small Mobile | 360 × 740 | `burg_home_360.png` | Verified — no horizontal overflow |
| Projects Listing | 1440 × 900 | `burg_projects_1440.png` | Verified — category labels and active filter |
| Project Detail | 1440 × 900 | `burg_project_detail_1440.png` | Verified — breadcrumbs, sidebar, note callout |
| Digital Lab | 1440 × 900 | `burg_lab_1440.png` | Verified — terminal experiments and lab areas |
| About Page | 1440 × 900 | `burg_about_1440.png` | Verified — typography and code preview |
| Journal Page | 1440 × 900 | `burg_journal_1440.png` | Verified — editorial cards and metadata |

---

## 6. Build & Test Validation

```bash
# Templ format & code generation
templ fmt web/templates/components/sections.templ  # (✓) Format Complete (0 errors)
templ generate                                    # (✓) Complete (0 errors)

# Go test suite (15 unit and integration tests)
go test -v ./...
# PASS: TestHealth, TestStatus, TestHome, TestHome404, TestProjects,
#       TestProjectsHTMXFilter, TestProjectDetailNotFound, TestProjectDetailFound,
#       TestAbout, TestLab, TestJournal, TestSecurityHeaders, TestFaviconRoute,
#       TestStaticAssetsCaching, TestStaticDirectoryListingDisabled
# ok github.com/Rhyred/rhyred-homepage/internal/handlers
# ok github.com/Rhyred/rhyred-homepage/internal/router

# Go binary build
go build -o bin/server.exe ./cmd/server            # (✓) Clean compilation
```

---

## 7. Status & Completion

All requirements for the **Orange Accent → Burgundy / Deep Maroon** visual identity update have been met:
- Zero remnants of legacy orange (`#F28C45`, `#E07B35`).
- Pure Vanilla CSS and Go standard library architecture preserved.
- WCAG AA/AAA contrast maintained across all viewports.
- Templ code generation issues resolved cleanly.
