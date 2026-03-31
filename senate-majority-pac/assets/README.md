# Assets — Senate Majority PAC × Middle Seat Proposal Site

Drop files into the appropriate subfolder. The site references these paths automatically once added.

## Folder Structure

```
assets/
├── images/       — Candidate photos, campaign photography, background images
├── icons/        — SVG icons, Texas star/state icons, issue icons
├── maps/         — Texas district maps, SVG state outlines, choropleth data
├── video/        — Ad clips, testimonial video, b-roll (MP4/WebM)
├── fonts/        — Any custom or licensed font files (WOFF2 preferred)
└── logos/        — Middle Seat logo, Senate Majority PAC logo, partner logos
```

## File Naming Conventions

- Use lowercase, hyphen-separated names: `texas-map-districts.svg`
- Logos: `logo-middleseat.svg`, `logo-smp.svg`
- Candidate photos: `photo-[name].jpg` (use 400×400px square crops for team cards)
- Maps: `map-texas-senate.svg`, `map-texas-regions.svg`
- Icons: `icon-star.svg`, `icon-healthcare.svg`, `icon-ballot.svg`

## How to Reference in the Site

Once you drop a file in, update `index.html` to reference it:
```html
<img src="assets/images/texas-rally.jpg" alt="..." />
<img src="assets/maps/map-texas-senate.svg" alt="Texas Senate District Map" />
```

For background images via CSS:
```css
background-image: url('../assets/images/texas-skyline.jpg');
```
