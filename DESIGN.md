---
name: Laser Beauty Elite
colors:
  surface: '#fff8f8'
  surface-dim: '#e2d7da'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf1f3'
  surface-container: '#f6ebee'
  surface-container-high: '#f0e5e8'
  surface-container-highest: '#eae0e2'
  on-surface: '#1f1a1c'
  on-surface-variant: '#564146'
  inverse-surface: '#352f31'
  inverse-on-surface: '#f9eef1'
  outline: '#897176'
  outline-variant: '#dcbfc5'
  surface-tint: '#a7315f'
  primary: '#6a0033'
  on-primary: '#ffffff'
  primary-container: '#8b1a4a'
  on-primary-container: '#ff9cb9'
  inverse-primary: '#ffb1c6'
  secondary: '#775a1a'
  on-secondary: '#ffffff'
  secondary-container: '#fed489'
  on-secondary-container: '#785a1b'
  tertiary: '#343330'
  on-tertiary: '#ffffff'
  tertiary-container: '#4a4946'
  on-tertiary-container: '#bbb8b4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e1'
  primary-fixed-dim: '#ffb1c6'
  on-primary-fixed: '#3f001c'
  on-primary-fixed-variant: '#871747'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c178'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5d4202'
  tertiary-fixed: '#e6e2dd'
  tertiary-fixed-dim: '#c9c6c1'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#484743'
  background: '#fff8f8'
  on-background: '#1f1a1c'
  surface-variant: '#eae0e2'
typography:
  h1-desktop:
    fontFamily: Montserrat
    fontSize: 72px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  h1-mobile:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.01em
  h2-desktop:
    fontFamily: Montserrat
    fontSize: 44px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  h2-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: '0'
  eyebrow:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.15em
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
  caption:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 120px
---

## Brand & Style
The design system embodies "Clinical Precision meets Quiet Luxury." It targets a high-end demographic seeking professional medical results within a serene, spa-like atmosphere. 

The aesthetic is **Minimalist and Editorial**, prioritizing high-fidelity imagery and intentional whitespace over decorative UI elements. The interface should feel expensive, calm, and authoritative. Layouts should utilize asymmetric balance—placing large-scale photography against structured, clean typography to mimic the feel of a luxury fashion or wellness magazine. Every interaction must be deliberate and smooth, avoiding excessive motion in favor of subtle, sophisticated transitions.

## Colors
The palette is rooted in skin-adjacent tones and deep, regal accents. 

- **Primary (Deep Plum):** Reserved for high-priority actions, active states, and critical brand moments. It represents the medical expertise and "laser" precision.
- **Secondary (Muted Gold):** Used sparingly for thin accents, eyebrow headers, and decorative dividers to evoke "Elite" status.
- **Backgrounds:** Utilize the three-tier cream system to create depth without using shadows. The Deep Charcoal-Plum is used for high-impact "dark mode" sections or footer areas to ground the design.
- **Typography:** Avoid pure black. Use the Dark Warm Neutral for readability and the Muted Warm Gray for auxiliary information and captions.

## Typography
This design system uses **Montserrat** exclusively to maintain a clean, modern, and clinical geometric feel. 

- **Headings:** Use tight line-heights and slight negative letter-spacing for large headlines to create a "locked-up" editorial look.
- **Eyebrows:** Always in uppercase with generous letter spacing (15%) using the Muted Gold color.
- **Body Text:** Ample line-height (1.6) is required to ensure a feeling of "breathability" and ease of reading.
- **Hierarchy:** Contrast in scale is more important than contrast in weight. Large headings should be paired with significantly smaller body text.

## Layout & Spacing
The layout follows a **12-column fixed grid** on desktop, centered with wide outer margins. 

- **Whitespace:** Use generous vertical padding between sections (120px+) to maintain the premium feel. 
- **Asymmetry:** Encourage "broken" layouts where images overlap column boundaries or text blocks are offset from the primary image to create a sophisticated, curated appearance.
- **Margins:** Desktop margins are intentionally wide (80px) to frame the content like a page in a luxury book.
- **Responsive:** On mobile, shift to a single-column stack with 24px side margins, maintaining the vertical breathing room between distinct service blocks.

## Elevation & Depth
In alignment with the Minimalist/Clinical style, this design system avoids traditional box-shadows. 

Depth is achieved through **Tonal Layering** and **Line Work**:
- Use the background color variants (`soft_nude`, `linen`) to distinguish card containers from the main page background.
- Use ultra-thin (1px) borders in Muted Gold or light Warm Gray to define sections.
- For interactive hover states, use subtle background color shifts (e.g., from `warm_cream` to `soft_nude`) rather than "lifting" the element with shadows.
- Imagery should be the primary source of visual depth, utilizing professional photography with soft depth-of-field.

## Shapes
Shapes are defined by **Soft Geometric Precision**. 

- **Corners:** A consistent 8px (`rounded-md`) radius is applied to buttons, input fields, and cards. This provides a "human" touch while remaining clinical. 
- **No Pill Shapes:** Avoid fully rounded/pill-shaped buttons as they appear too casual for a premium medical aesthetic.
- **Aspect Ratios:** Photography should use classic editorial ratios—predominantly 4:5 for portraits and 3:2 for wide clinical shots.

## Components
- **Buttons:** Primary buttons are solid Deep Plum with white (Inverse) text. Secondary buttons are outlined in Deep Plum or Muted Gold with 1px stroke. All buttons use 8px corner radius and uppercase 14px text.
- **Input Fields:** Use "Linen" background with a bottom-only border in Muted Warm Gray. On focus, the border transitions to Deep Plum.
- **Cards:** Cards should have no border or shadow. They are distinguished by a subtle background fill of `soft_nude` or `linen`. Content should have generous internal padding (32px+).
- **Service Chips:** Small, rectangular labels with 4px radius, using `linen` background and `secondary` text.
- **Accordions:** Used for FAQs. Use thin 1px horizontal dividers in Muted Gold. Icons should be minimal plus/minus signs.
- **Featured Image Block:** A signature component consisting of a large image with an overlapping text box that sits on a different background tone, creating a layered, editorial look.