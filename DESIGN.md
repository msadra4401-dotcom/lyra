---
name: LyraDev Modern RTL
colors:
  surface: '#f7fafe'
  surface-dim: '#d7dade'
  surface-bright: '#f7fafe'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f8'
  surface-container: '#ebeef2'
  surface-container-high: '#e5e8ec'
  surface-container-highest: '#e0e3e7'
  on-surface: '#181c1f'
  on-surface-variant: '#404753'
  inverse-surface: '#2d3134'
  inverse-on-surface: '#eef1f5'
  outline: '#717785'
  outline-variant: '#c0c7d6'
  surface-tint: '#005fb0'
  primary: '#005cac'
  on-primary: '#ffffff'
  primary-container: '#0075d7'
  on-primary-container: '#fefcff'
  inverse-primary: '#a6c8ff'
  secondary: '#4d5e86'
  on-secondary: '#ffffff'
  secondary-container: '#bdcefd'
  on-secondary-container: '#46577f'
  tertiary: '#00685d'
  on-tertiary: '#ffffff'
  tertiary-container: '#008376'
  on-tertiary-container: '#f4fffb'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e3ff'
  primary-fixed-dim: '#a6c8ff'
  on-primary-fixed: '#001c3b'
  on-primary-fixed-variant: '#004786'
  secondary-fixed: '#d9e2ff'
  secondary-fixed-dim: '#b5c6f4'
  on-secondary-fixed: '#051a3f'
  on-secondary-fixed-variant: '#35466d'
  tertiary-fixed: '#5afae5'
  tertiary-fixed-dim: '#30ddc9'
  on-tertiary-fixed: '#00201c'
  on-tertiary-fixed-variant: '#005048'
  background: '#f7fafe'
  on-background: '#181c1f'
  surface-variant: '#e0e3e7'
typography:
  display-lg:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 68px
  display-lg-mobile:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 48px
  headline-lg:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 52px
  headline-lg-mobile:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 38px
  headline-md:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 36px
  headline-sm:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 30px
  body-lg:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 28px
  body-sm:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 22px
  label-md:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
  label-sm:
    fontFamily: Vazirmatn, Inter, sans-serif
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-sm: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system delivers a fresh, forward-looking identity for a Persian digital product and engineering agency. Blending technical mastery with an approachable, energetic spirit, the aesthetic merges Modern Corporate precision with luminous Glassmorphism and organic fluid forms inspired by dynamic curved petals and digital sparks.

Key visual attributes include:
- **Atmospheric Clarity:** Crisp, airy light canvas backgrounds layered with organic curved ambient shapes, avoiding harsh dark modes by default in favor of high-productivity luminescence.
- **RTL-Native Ergonomics:** Built from the core around right-to-left logical flows, ensuring Persian typography feels native, balanced, and rhythmically aligned with modern interactive patterns.
- **Friendly Professionalism:** Balanced between technical sophistication (structured layouts, code blocks, deep navy surfaces) and human warmth (vibrant teal accents, fluid rounded containers, playful mascot touches, and soft luminous glows).

## Colors

The color palette centers on high-trust naval depths illuminated by electric azure and neon teal:

- **Primary Action (`#168BFA`):** Vivid digital blue used for primary interaction points, interactive links, active tabs, and forward action indicators.
- **Secondary / Deep Navy (`#0B1F44`):** Grounding dark hue for primary Persian headlines, high-priority dark feature sections, navigation headers, and inverted high-contrast cards.
- **Tertiary Accent / Vibrant Teal (`#20D6C2`):** Luminous spark color reserved for status badges, live project counters, glowing decorative sparks, and subtle gradient stops paired with the primary blue.
- **Neutral Canvas (`#F3F6FA`):** Ambient cool light gray for page backgrounds that preserves high contrast without the clinical glare of pure white.
- **Surface Gray (`#E2E8F0`):** Secondary container backgrounds, input borders, structural dividers, and soft organic backdrop ribbons.
- **Pure Card White (`#FFFFFF`):** High-level elevation surfaces, content card containers, and active floating menus.

## Typography

Typography is calibrated specifically for the Persian script with English alphanumeric fallback:
- **Font Stack:** Primary Persian font `Vazirmatn` supplemented with `Inter` for Latin alphanumeric strings, URLs, and code snippets.
- **RTL Metrics:** Persian glyphs require generous vertical metrics. Line-height is tuned 20-30% taller than standard Western typography scales (e.g., body text pairs 16px font size with 28px line-height) to prevent ascender/descender clipping on complex ligatures and accents.
- **Hierarchy:** High impact display and headline elements employ bold weights (`700` and `800`) in Deep Navy (`#0B1F44`). Secondary explanatory text uses `400` weight with subdued navy-slate tints (`#4A5568`).

## Layout & Spacing

The layout is built upon an 8pt spatial grid designed to support fluid RTL reading patterns:
- **Grid Architecture:** 12-column layout on desktop (max width 1280px) with 24px (`1.5rem`) gutters and 32px (`2rem`) page margins. Tablets shift to 8 columns with 16px gutters; mobile reflows to 4 columns with 16px margins.
- **RTL Logical Properties:** Use `margin-inline-start`, `padding-inline-end`, and flex/grid direction `row-reverse` equivalent patterns rather than directional physical left/right rules.
- **Whitespace Density:** Sections leverage wide macro-spacing (80px to 120px) to balance dynamic background petal shapes and technical card content, establishing an uncluttered agency feel.

## Elevation & Depth

Visual hierarchy combines physical layering with luminous glassmorphism:
- **Tier 0 (Canvas):** Solid Neutral Light Gray (`#F3F6FA`) decorated with subtle, organic organic SVG petal vectors rendered in pale tones (`#EAF0F8` to `#E2E8F0` at 40–60% opacity) with Gaussian blur ranges between 40px and 80px.
- **Tier 1 (Surface Cards):** Pure White (`#FFFFFF`) with a hairline border (`1px solid rgba(226, 232, 240, 0.8)`) and an ambient, low-contrast shadow: `0 8px 24px -4px rgba(11, 31, 68, 0.05), 0 2px 6px -2px rgba(11, 31, 68, 0.02)`.
- **Tier 2 (Interactive Floating / Glass):** Frosted glass elements (such as sticky RTL navigation bars, floating badges, and popovers) use `rgba(255, 255, 255, 0.82)` with `backdrop-filter: blur(16px)` and a translucent highlight edge `border: 1px solid rgba(255, 255, 255, 0.6)`.
- **Tier 3 (Elevated Accent / Modals):** High-order focus containers feature colored ambient halos tinted with primary blue (`0 16px 36px -8px rgba(22, 139, 250, 0.16)`).

## Shapes

The geometry reflects LyraDev's organic curved logo mark and friendly persona:
- **Standard UI Elements:** Default radius is set to 8px (`0.5rem`) for form inputs, chips, and small tags.
- **Containers & Content Cards:** Prominent cards use smooth `16px` to `24px` borders (`rounded-lg` to `rounded-xl`), creating soft, non-aggressive modular blocks.
- **Interactive Buttons:** Action buttons use fully rounded pill profiles (`9999px`) to emphasize dynamism, playfulness, and tap affordance.
- **Decorative Organic Silhouettes:** Asymmetric radii (e.g., `32px 12px 32px 12px`) are selectively applied to feature illustrations, testimonial card corners, and floating portfolio chips to mirror the petal motif.

## Components

### Buttons
- **Primary Action:** Solid Blue (`#168BFA`) fill, white text, fully pill-shaped (`rounded-full`), padded `12px 28px`. Hover introduces a gradient shift towards Teal (`#20D6C2`) and an ambient blue glow. RTL icons (e.g., arrow pointing left `←`) are anchored to the physical left (`inline-start` or end depending on context, leading into the flow).
- **Secondary Action:** Ghost/Outline button with a 1.5px border in Navy (`#0B1F44`) or Surface Gray (`#E2E8F0`), navy text, and a soft background fill on hover (`rgba(22, 139, 250, 0.06)`).
- **Hero Dark CTA:** Solid Deep Navy (`#0B1F44`) with luminous Teal (`#20D6C2`) accent icon badges.

### Cards
- **Product & Service Cards:** Constructed with Pure White backgrounds, `20px` border radius, micro-hairline border (`#E2E8F0`), and soft deep-navy ambient drop shadow. Contains top-right aligned Persian service titles, teal accent bullet points, and bottom-aligned inline metadata.
- **Featured Tech Cards:** Deep Navy background (`#0B1F44`) with neon teal sparkle motifs, glass card overlays, and white typography.

### Input Fields
- **Text Controls:** Background `#FFFFFF`, border `1.5px solid #E2E8F0`, radius `12px`, padding `14px 18px`. Text is right-aligned (`dir="rtl"`). Focus state triggers an outline transition to Primary Blue (`#168BFA`) with a `0 0 0 3px rgba(22, 139, 250, 0.12)` halo.

### Chips & Badges
- **Status Chips:** Pill-shaped tags using translucent tinted backgrounds (Teal tint: `rgba(32, 214, 194, 0.12)`, Blue tint: `rgba(22, 139, 250, 0.1)`) with saturated dark text, paired with a small 6px circular glowing indicator dot.

### Checkboxes & Radio Controls
- **Selectors:** 20px controls with a 2px border in `#CBD5E1`. Checked state transitions seamlessly to a solid `#168BFA` fill with an animated white check/radio dot.

### Navigation Header
- **RTL Bar:** Floating pill or soft rectangular container positioned at the viewport top, utilizing glassmorphism (`backdrop-filter: blur(16px)`). The brand logo sits on the physical right (start of reading flow), nav links occupy the center, and the primary "شروع کنید" (Get Started) CTA anchors the physical left.