# Māori Made Collective — Development Handoff

Build a static-export Next.js 14 site using App Router, TypeScript, and Tailwind. Use plain `<img>` tags for all external Unsplash images. The site should feel premium, editorial, and tactile. Avoid generic SaaS spacing and flat white sections.

## Repo Path
`/home/bob/workspace/maori-made-collective`

## Pages to Build
- Home `/`
- Shop `/shop`
- Artists `/artists`
- Our Story `/our-story`
- Custom Orders `/custom-orders`
- Contact `/contact`

## Tailwind Design Tokens
```ts
colors: {
  volcanic: '#171311',
  pounamu: '#1F4D43',
  kokowai: '#A44A2F',
  bone: '#F3EBDD',
  stone: '#8A8178',
  copper: '#C9874A',
},
fontFamily: {
  heading: ['Cormorant Garamond', 'serif'],
  body: ['Manrope', 'sans-serif'],
},
boxShadow: {
  card: '0 12px 30px rgba(0,0,0,0.14)',
  overlay: '0 24px 60px rgba(0,0,0,0.28)',
  hover: '0 18px 40px rgba(0,0,0,0.22)',
},
borderRadius: {
  sm: '8px',
  md: '14px',
  lg: '22px',
  xl: '32px',
},
spacing: {
  1: '4px',
  2: '8px',
  3: '12px',
  4: '16px',
  5: '24px',
  6: '32px',
  7: '48px',
  8: '64px',
  9: '96px',
  10: '128px',
}
```

## Google Fonts
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600;700&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
```

## Logo SVG
Ready to paste into a React component.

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

### Logo Variants
- On dark backgrounds: switch text fill to `#F3EBDD`
- One-colour variant: all fills `currentColor`
- Minimum full-lockup width `120px`

## Global Build Notes
- Use `main` only
- Add consistent section container: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- Use dark body background sections mixed with bone background sections
- Image-heavy layout. Every page needs multiple real images.
- Favour rounded large image corners and restrained borders
- Buttons: solid pounamu primary, ghost bone on dark hero, underline text link in copper
- Cart/search can be non-functional placeholders if no commerce backend yet

## Component Breakdown

### 1. `SiteHeader`
**Props:** none or optional `dark?: boolean`
- Centered logo
- Desktop nav links
- Right-side search/cart icons
- Mobile menu trigger
- Optional slim top utility bar with `Rotorua, Aotearoa`

### 2. `MobileNavDrawer`
**Props:** `open`, `onClose`, `links`
- Full-height panel from right
- Dark overlay
- Large stacked nav links

### 3. `HeroEditorial`
**Props:** `image`, `eyebrow`, `title`, `body`, `primaryCta`, `secondaryCta`, `featureCard`
- Full-bleed image with dark gradient overlay
- Text block aligned left
- Overlap card anchored bottom-right on desktop

### 4. `SectionHeading`
**Props:** `eyebrow`, `title`, `body`, `align?`
- Reusable section intro

### 5. `CollectionCard`
**Props:** `title`, `description`, `image`, `href`
- Tall image card
- Gradient overlay on hover
- Copper underline animation

### 6. `ProductCard`
**Props:** `name`, `artist`, `price`, `image`, `tag?`
- Product image with rounded corners
- Metadata below
- Hover lift and reveal quick note like `Handmade in Rotorua`

### 7. `ArtistCard`
**Props:** `name`, `discipline`, `region`, `image`, `href`
- Portrait-led card with image zoom on hover

### 8. `StorySplit`
**Props:** `image`, `title`, `body`, `cta?`, `reverse?`
- 2-column editorial block

### 9. `ValuesGrid`
**Props:** array of cards with `title`, `body`, `icon?`
- 2x2 on desktop, 1 column mobile

### 10. `ProcessTimeline`
**Props:** items array
- Numbered steps with connecting line desktop / stacked mobile

### 11. `ImageMosaic`
**Props:** image array
- Asymmetric layout desktop, simple grid mobile

### 12. `CtaBanner`
**Props:** `title`, `body`, `primaryCta`, `secondaryCta?`, `tone?`
- Use kokowai or pounamu background variants

### 13. `Accordion`
**Props:** items array
- For shipping and returns on Contact

### 14. `SiteFooter`
**Props:** none
- 4 columns: brand statement, shop links, about links, contact/social

## Page-by-Page Build Notes

## Home
### Layout
1. Header
2. HeroEditorial with overlap feature card `This Season: Gathered Forms`
3. Featured Collections grid of 3
4. Artist spotlight row of 3 portraits with short bios
5. StorySplit introducing the collective
6. CtaBanner for custom commissions
7. Three-column values/editorial strip
8. ImageMosaic of products and making process
9. Footer

### Home content suggestions
- Hero title: `Contemporary Māori craft, gathered with integrity.`
- Hero body: `Discover handmade taonga, homewares, and limited pieces from Māori artists across Aotearoa.`
- Feature card content: `New works in carving, weaving, ceramics, and adornment.`

### Home image URLs
- `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=1920&h=1080&fit=crop`
- `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=900&h=1100&fit=crop`
- `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=900&h=1100&fit=crop`
- `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=900&h=1100&fit=crop`
- `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=640&h=800&fit=crop`
- `https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=640&h=800&fit=crop`
- `https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=640&h=800&fit=crop`
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1200&h=900&fit=crop`

## Shop
### Layout
1. Slim hero intro
2. Filter chip row
3. Product grid
4. Mid-page feature banner
5. Shipping/gifting info strip

### Sample categories
- Whakairo
- Raranga
- Jewellery
- Ceramics
- Prints
- Gifting

### Shop image URLs
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1800&h=700&fit=crop`
- `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=800&h=1000&fit=crop`
- `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=800&h=1000&fit=crop`
- `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=800&h=1000&fit=crop`
- `https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=800&h=1000&fit=crop`
- `https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=800&h=1000&fit=crop`
- `https://images.unsplash.com/photo-1491553895911-0055eca6402d?w=800&h=1000&fit=crop`

## Artists
### Layout
1. Hero intro
2. Artist card directory grid
3. Featured artist longform section
4. Process gallery row
5. Commission CTA

### Suggested artist fields
- Name
- Discipline
- Region / iwi affiliation when provided
- Short bio
- Featured works

### Artists image URLs
- `https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=1800&h=800&fit=crop`
- `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=700&h=900&fit=crop`
- `https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=700&h=900&fit=crop`
- `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=900&h=700&fit=crop`
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=900&h=700&fit=crop`

## Our Story
### Layout
1. Dark immersive hero
2. Timeline section
3. Values grid
4. Materials/process imagery
5. Collaborator strip

### Suggested timeline items
- 2019: first pop-up market in Rotorua
- 2021: formal collective launch
- 2024: expanded custom commissions and nationwide shipping

### Our Story image URLs
- `https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1800&h=900&fit=crop`
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1000&h=800&fit=crop`
- `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=700&h=700&fit=crop`
- `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=700&h=700&fit=crop`
- `https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=700&h=700&fit=crop`

## Custom Orders
### Layout
1. Hero intro
2. Three service cards
3. Timeline / process
4. Gallery of example outcomes
5. Enquiry CTA

### Service card titles
- Private Commissions
- Hospitality & Commercial
- Event & Corporate Gifting

### Custom Orders image URLs
- `https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=1800&h=900&fit=crop`
- `https://images.unsplash.com/photo-1459908676235-d5f02a50184b?w=800&h=900&fit=crop`
- `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=800&h=900&fit=crop`
- `https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?w=800&h=900&fit=crop`
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=900&h=700&fit=crop`

## Contact
### Layout
1. Simple intro hero
2. 2-column form and details section
3. Showroom/visit note
4. Shipping + returns accordion
5. Footer

### Suggested business details
- Email: `kiaora@maorimadecollective.co.nz`
- Phone: `+64 7 777 4182`
- Showroom by appointment in Rotorua
- Hours: Mon–Fri 10am–4pm

### Contact image URLs
- `https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?w=1800&h=700&fit=crop`
- `https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=900&h=1100&fit=crop`
- `https://images.unsplash.com/photo-1513694203232-719a280e022f?w=900&h=700&fit=crop`

## Responsive Notes
- Mobile header uses drawer menu. Keep logo visible.
- Hero text max width `max-w-xl` on desktop, full width on mobile.
- Overlap card becomes regular stacked card below hero image under `md`.
- Product and artist cards move to single column on small screens.
- Mosaic becomes 2-column equal grid on mobile.
- Footer becomes stacked sections with 24px gaps.

## Hover / Micro-interactions
- Buttons: `translate-y-[-2px]` and shadow increase
- Text links: animated bottom border in copper
- Cards: image scale to `1.03`, subtle shadow increase
- Nav items: underline grow from center
- Form inputs: border shifts from stone to pounamu on focus

## Accessibility / Content Implementation
- One H1 per page
- Alt text must mention material/object context, not `image of`
- Minimum text contrast AA
- Use semantic landmarks: header, nav, main, footer
- Keyboard focus ring in copper with visible offset

## Git / Delivery
- Initial commit prefix: `Design:`
- Push to `main`
- Repo target: `superusermiles/maori-made-collective`
