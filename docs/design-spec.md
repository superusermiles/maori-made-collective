# Māori Made Collective — Design Specification

## Design Intent
Create a premium marketplace that feels culturally grounded, materially rich, and editorial. The site should merge refined commerce patterns with atmosphere: dark volcanic tones, woven textures, strong image-led storytelling, and restrained motion. The experience should feel like stepping into a curated gallery-store in Rotorua rather than browsing a generic marketplace template.

## Brand Personality
- Confident
- Tactile
- Rooted in place
- Collectable rather than casual
- Contemporary with ancestral influence

## Overall Experience
- **Overall feel:** Moody, curated, immersive
- **Density:** Medium density with breathing room around key product and story modules
- **Geometry:** Mostly structured grid with occasional asymmetric image breaks
- **Motion feel:** Calm and deliberate, with soft fade/slide reveals and gentle hover elevation
- **Navigation style:** Dark top bar with centered wordmark and compact links, becoming a simpler stacked mobile drawer
- **Hero style:** Full-bleed image with dark gradient overlay, offset content block, and featured collection card overlapping the lower edge
- **Section layout mix:** Editorial split sections, 3-up collection cards, artist portrait strip, full-width storytelling image bands, and a magazine-style product highlight row
- **Footer style:** Wide multi-column footer with brand statement, navigation, artist/shop links, and contact details

---

## Visual Identity

### Color Palette
Use a dark, earthy palette with one mineral accent and one warm metallic tone.

- **Volcanic Black** — `#171311` — primary background, header, footer
- **Pounamu Green** — `#1F4D43` — buttons, highlights, active states
- **Kōkōwai Clay** — `#A44A2F` — editorial accent, badges, custom order highlights
- **Bone White** — `#F3EBDD` — primary light background and text on dark sections
- **River Stone** — `#8A8178` — muted copy, borders, metadata
- **Burnished Copper** — `#C9874A` — fine accents, icons, hover lines

### Typography
Use a pairing that feels crafted and editorial.

- **Headings:** `Cormorant Garamond` — 500, 600, 700
- **Body/UI:** `Manrope` — 400, 500, 600, 700

Usage:
- H1: Cormorant Garamond 56/60 desktop, 40/44 tablet, 32/36 mobile
- H2: Cormorant Garamond 40/44 desktop, 30/34 mobile
- H3: Cormorant Garamond 28/32 desktop, 24/28 mobile
- Body large: Manrope 18/30
- Body: Manrope 16/28
- Small/meta: Manrope 14/22 with slight tracking
- Buttons/nav: Manrope 14/16, 600, uppercase optional only for micro labels

### Design Tokens
#### Spacing
- `space-1`: 4px
- `space-2`: 8px
- `space-3`: 12px
- `space-4`: 16px
- `space-5`: 24px
- `space-6`: 32px
- `space-7`: 48px
- `space-8`: 64px
- `space-9`: 96px
- `space-10`: 128px

#### Radius
- `radius-sm`: 8px
- `radius-md`: 14px
- `radius-lg`: 22px
- `radius-xl`: 32px
- `radius-pill`: 999px

#### Shadows
- `shadow-card`: `0 12px 30px rgba(0,0,0,0.14)`
- `shadow-overlay`: `0 24px 60px rgba(0,0,0,0.28)`
- `shadow-hover`: `0 18px 40px rgba(0,0,0,0.22)`

#### Borders
- Standard light border: `1px solid rgba(243,235,221,0.14)` on dark
- Standard dark border: `1px solid rgba(23,19,17,0.08)` on light

---

## Logo Specification

### Logo Concept
A minimal emblem plus wordmark. The emblem is a woven diamond/kete-inspired mark built from four tapered shapes meeting around a central negative diamond, symbolising collective making, interconnection, and craft. The wordmark is set in refined serif uppercase with generous tracking.

### Primary SVG
```svg
<svg width="200" height="32" viewBox="0 0 200 32" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Māori Made Collective logo">
  <g>
    <path d="M16 4L24 12L16 20L8 12L16 4Z" fill="#1F4D43"/>
    <path d="M16 8L20 12L16 16L12 12L16 8Z" fill="#F3EBDD"/>
    <path d="M4 12L8 8V16L4 12Z" fill="#C9874A"/>
    <path d="M28 12L24 8V16L28 12Z" fill="#C9874A"/>
    <path d="M16 24L12 20H20L16 24Z" fill="#A44A2F"/>
  </g>
  <text x="40" y="13" fill="#171311" font-family="Cormorant Garamond, serif" font-size="12" font-weight="700" letter-spacing="2.4">MĀORI MADE</text>
  <text x="40" y="25" fill="#171311" font-family="Manrope, sans-serif" font-size="8" font-weight="600" letter-spacing="2.2">COLLECTIVE</text>
</svg>
```

### Color Variants
- **Primary on light:** emblem in Pounamu Green, Burnished Copper, Kōkōwai Clay; wordmark in Volcanic Black
- **Reversed on dark:** emblem colours unchanged or simplified to Bone White/Pounamu; wordmark in Bone White
- **Monochrome:** all elements in one solid colour, preferably Volcanic Black or Bone White

### Usage Notes
- Minimum width: `120px` for full lockup
- Minimum width for emblem alone: `24px`
- Clear space: at least the width of the inner diamond around all sides
- Do not stretch, add shadows, or place on low-contrast imagery

---

## Page-by-Page Layout

## 1. Home
### Sections
1. **Header**
   - Dark bar
   - Left: small utility text `Rotorua, Aotearoa`
   - Centre: logo
   - Right: links `Shop`, `Artists`, `Our Story`, `Custom Orders`, `Contact`
   - Secondary icons/links for search and cart
2. **Hero**
   - Full-bleed background image
   - Large headline left aligned
   - Short supporting copy
   - Primary CTA `Shop the Collection`
   - Secondary CTA `Meet the Artists`
   - Overlapping featured collection card at lower right
3. **Featured Collections**
   - 3 card grid with strong imagery and category labels
4. **Artist Spotlight Row**
   - Horizontal strip with 3 maker portraits and quick bio snippets
5. **Story Section**
   - Split layout: large image left, text block right
6. **Custom Orders Banner**
   - Full-width clay-coloured panel with project examples and CTA
7. **Journal/Values Style Section**
   - Three editorial columns: provenance, materials, gifting
8. **Instagram-style Product Mosaic**
   - 5-image irregular grid
9. **Footer**

### Home Image Plan
- Hero: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=1920&h=1080&fit=crop` — hands making a crafted object, warm studio mood
- Featured collection 1: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=900&h=1100&fit=crop` — woven texture close-up
- Featured collection 2: `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=900&h=1100&fit=crop` — artisan jewellery detail
- Featured collection 3: `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=900&h=1100&fit=crop` — ceramic vessel in natural light
- Artist spotlight: `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=640&h=800&fit=crop` — maker portrait 1
- Artist spotlight: `https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=640&h=800&fit=crop` — maker portrait 2
- Artist spotlight: `https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=640&h=800&fit=crop` — maker portrait 3
- Story section: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1200&h=900&fit=crop` — craft workspace with tools
- Mosaic 1: `https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=700&h=700&fit=crop`
- Mosaic 2: `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=700&h=700&fit=crop`
- Mosaic 3: `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=700&h=700&fit=crop`
- Mosaic 4: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=700&h=700&fit=crop`
- Mosaic 5: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=700&h=700&fit=crop`

## 2. Shop
### Sections
1. Page hero with collection intro
2. Category chips
3. Filter/sort toolbar
4. Product grid, 3 columns desktop / 2 tablet / 1 mobile
5. Featured collection banner between rows
6. Shipping and gifting notes

### Shop Image Plan
- Hero banner: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1800&h=700&fit=crop`
- Product card 1: `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=800&h=1000&fit=crop`
- Product card 2: `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=800&h=1000&fit=crop`
- Product card 3: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=800&h=1000&fit=crop`
- Product card 4: `https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=800&h=1000&fit=crop`
- Product card 5: `https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=800&h=1000&fit=crop`
- Product card 6: `https://images.unsplash.com/photo-1491553895911-0055eca6402d?w=800&h=1000&fit=crop`
- Feature banner: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=1600&h=800&fit=crop`

## 3. Artists
### Sections
1. Intro hero with statement about collective practice
2. Artist directory cards with portrait, medium, iwi affiliation or region where supplied
3. Featured artist longform spotlight
4. Process gallery
5. CTA to enquire about commissions

### Artists Image Plan
- Hero: `https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=1800&h=800&fit=crop`
- Artist card 1: `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=700&h=900&fit=crop`
- Artist card 2: `https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=700&h=900&fit=crop`
- Artist card 3: `https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=700&h=900&fit=crop`
- Process gallery 1: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=900&h=700&fit=crop`
- Process gallery 2: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=900&h=700&fit=crop`
- Process gallery 3: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=900&h=700&fit=crop`

## 4. Our Story
### Sections
1. Immersive hero with manifesto line
2. Founding story timeline
3. Values grid: provenance, mana, community, quality
4. Material and process imagery
5. Stockists/collaborators strip

### Our Story Image Plan
- Hero: `https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1800&h=900&fit=crop`
- Timeline image: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1000&h=800&fit=crop`
- Values image 1: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=700&h=700&fit=crop`
- Values image 2: `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=700&h=700&fit=crop`
- Values image 3: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=700&h=700&fit=crop`

## 5. Custom Orders
### Sections
1. Intro hero with statement for collectors, designers, and gifting clients
2. Three service pathways: private commission, hospitality/commercial, event gifting
3. Process timeline from brief to delivery
4. Project examples gallery
5. Enquiry CTA block

### Custom Orders Image Plan
- Hero: `https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=1800&h=900&fit=crop`
- Service image 1: `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=800&h=900&fit=crop`
- Service image 2: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=800&h=900&fit=crop`
- Service image 3: `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=800&h=900&fit=crop`
- Gallery image 1: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=900&h=700&fit=crop`
- Gallery image 2: `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=900&h=700&fit=crop`
- Gallery image 3: `https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=900&h=700&fit=crop`

## 6. Contact
### Sections
1. Simple intro hero
2. Split layout with enquiry form and contact details
3. Visit/showroom information
4. Shipping and returns accordion
5. Social links/footer

### Contact Image Plan
- Hero/banner: `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1800&h=700&fit=crop`
- Side image: `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=900&h=1100&fit=crop`
- Secondary image: `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=900&h=700&fit=crop`

---

## Components
- Header / mobile drawer
- Logo lockup
- Hero with overlay card
- Section heading block
- Collection cards
- Product cards
- Artist cards
- Story split section
- Timeline
- Value cards
- Custom order service cards
- Image mosaic grid
- CTA banner
- Footer columns
- Form fields and accordions

## Interaction Notes
- Buttons lift by 2px on hover with darker shadow
- Product cards reveal secondary metadata and underline on hover
- Navigation links use copper underline animation from centre out
- Artist cards slightly scale portrait image on hover
- Accordion opens with smooth height transition
- Mobile menu slides from right with dimmed overlay

## Responsive Behaviour
- Keep one-column stack for all editorial splits under 768px
- Hero overlap card drops below hero image on mobile
- Product grid shifts from 3 to 2 to 1 columns
- Footer collapses into stacked sections with generous spacing
- Timeline becomes vertical single-column on tablet/mobile
- Image mosaics simplify to uniform grid on small screens

## Accessibility Notes
- Ensure all text over photography passes contrast with dark overlays
- All controls keyboard reachable with visible focus states in Burnished Copper
- Alt text should describe craft object, material, and context
- Form labels always persistent, no placeholder-only inputs
