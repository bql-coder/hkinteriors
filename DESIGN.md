# Design System — HK Interiors and Exterior Concept

## Direction Contract

**THESIS:** This website proves HK Interiors transforms spaces with confidence — every section demonstrates mastery, not just claims it. The category default is a generic template with stock photos and boilerplate copy; this surface refuses that by making the work itself the hero.

**OWN-WORLD:** Deep charcoal and warm gold palette with rich walnut wood textures. Components feel architectural — clean lines, generous whitespace, precise typography hierarchy. Navigation is minimal and confident. Cards feel like material samples.

**STORY:** Visitor arrives, immediately understands this is a premium but approachable Nigerian interior design firm, sees proof of transformative work, and feels compelled to reach out for a consultation.

**FIRST VIEWPORT:** Full-viewport hero with atmospheric interior scene (placeholder), company name in elegant serif, tagline "Home of Kings" in refined gold, primary CTA "Get a Free Consultation" in high-contrast button. Navigation floats above with subtle transparency.

**FORM:** Persuade surface — every element earns attention and drives toward contact. No decorative dead ends.

**FINISH:** Unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.

---

## Color Palette

### Primary Colors
| Role | Name | Value | Usage |
|------|------|-------|-------|
| Background | Midnight | `#1a1a1a` | Primary dark background |
| Surface | Charcoal | `#2a2a2a` | Cards, sections, elevation |
| Accent | Heritage Gold | `#c9a84c` | CTAs, highlights, premium touches |
| Text Primary | Warm White | `#f5f0e8` | Headlines, body text on dark |
| Text Secondary | Stone | `#a09888` | Subtitles, captions |

### Neutral Scale
| Role | Value |
|------|-------|
| White | `#ffffff` |
| Off-White | `#f8f6f2` |
| Light Gray | `#e8e4de` |
| Medium Gray | `#8a8278` |
| Dark Gray | `#3d3832` |
| Near Black | `#1a1815` |

### Accent Colors
| Role | Value | Usage |
|------|-------|-------|
| Success | `#4a7c59` | Contact confirmations |
| Alert | `#c44b3f` | Urgency, limited offers |

---

## Typography

### Type Scale
| Role | Font | Size | Weight | Line Height | Tracking |
|------|------|------|--------|-------------|----------|
| Display | Playfair Display | 4rem | 700 | 1.1 | -0.02em |
| H1 | Playfair Display | 3rem | 600 | 1.15 | -0.01em |
| H2 | DM Sans | 2rem | 500 | 1.2 | 0 |
| H3 | DM Sans | 1.5rem | 500 | 1.3 | 0.01em |
| Body | DM Sans | 1rem | 400 | 1.6 | 0.02em |
| Small | DM Sans | 0.875rem | 400 | 1.5 | 0.03em |
| Label | DM Sans | 0.75rem | 500 | 1.4 | 0.08em |

### Font Strategy
- **Playfair Display**: Headlines only — conveys elegance, heritage, craftsmanship
- **DM Sans**: Body and UI — clean, modern, highly legible on mobile
- **Fallback stack**: `'Playfair Display', Georgia, serif` / `'DM Sans', -apple-system, sans-serif`

---

## Spacing & Layout

### Spacing Scale (8px base)
| Token | Value |
|-------|-------|
| xs | 0.25rem (4px) |
| sm | 0.5rem (8px) |
| md | 1rem (16px) |
| lg | 1.5rem (24px) |
| xl | 2rem (32px) |
| 2xl | 3rem (48px) |
| 3xl | 4rem (64px) |
| 4xl | 6rem (96px) |
| 5xl | 8rem (128px) |

### Grid System
- Max width: 1200px
- Gutter: 24px (mobile: 16px)
- Columns: 12

### Section Rhythm
- Section padding: 6rem (mobile: 4rem)
- Between heading and content: 2rem
- Between sections: 0 (connected feel, with visual separators)

---

## Components

### Buttons
**Primary (Gold)**
- Background: Heritage Gold
- Text: Midnight (dark)
- Padding: 1rem 2rem
- Border radius: 2px (sharp, architectural)
- Font: DM Sans 500, 0.875rem, uppercase, 0.1em tracking
- Hover: 10% darker, subtle scale(1.02)

**Secondary (Outline)**
- Border: 1px solid Heritage Gold
- Text: Heritage Gold
- Background: transparent
- Hover: Heritage Gold background, Midnight text

### Cards
- Background: Charcoal (#2a2a2a)
- Border: 1px solid rgba(201, 168, 76, 0.15)
- Border radius: 4px
- Padding: 2rem
- Hover: border brightens to 0.3 opacity
- Shadow: none (flat, architectural)

### Navigation
- Fixed, transparent on scroll
- Background on scroll: rgba(26, 26, 26, 0.95) with backdrop-blur
- Height: 80px
- Logo left, links right, CTA button far right
- Mobile: hamburger with slide-in drawer

### Footer
- Background: Near Black (#1a1815)
- 4-column grid (mobile: stacked)
- Gold accent line at top

---

## Imagery Style

### Placeholder Approach
Since real project photos aren't available yet, use:
- **Hero**: Dark, atmospheric interior shot (moody lighting, rich textures)
- **Services**: Icon-based with gold accent lines
- **Portfolio**: Elegant placeholder frames with "Coming Soon" in refined type
- **About**: Abstract architectural patterns or textures

### Image Treatment
- Subtle vignette on hero images
- Consistent warm color grading
- 16:9 aspect ratio for portfolio items
- No rounded corners (architectural sharpness)

---

## Motion & Interaction

### Transitions
- Duration: 300ms
- Easing: cubic-bezier(0.4, 0, 0.2, 1)
- Hover states: background, border-color, transform

### Scroll Animations
- Fade-in-up on section entry
- Staggered reveal for service cards
- Parallax on hero image (subtle, 20% movement)

### Micro-interactions
- Button hover: subtle lift + shadow
- Card hover: border glow
- Nav link hover: gold underline slide-in

---

## Responsive Breakpoints

| Name | Width | Adaptations |
|------|-------|-------------|
| Mobile | < 640px | Single column, stacked layout, hamburger nav |
| Tablet | 640-1024px | 2-column grids, adjusted spacing |
| Desktop | > 1024px | Full layout, 3-4 column grids |

---

## Accessibility

- WCAG AA contrast ratios minimum
- Focus visible states on all interactive elements
- Skip-to-content link
- Semantic HTML structure
- Alt text on all images
- Reduced motion media query support
