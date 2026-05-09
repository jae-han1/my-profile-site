# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **developer profile portfolio website** built with pure HTML/CSS (no frameworks). It's a single-page static site featuring sections for introduction, tech stack, career history, and contact information.

### Key Features
- Dark theme with gradient background
- Fully responsive design (mobile-first)
- Smooth scrolling navigation
- Timeline layout for career section
- Skill cards with hover effects
- Contact section with external links

## File Structure

```
my-profile-site/
├── index.html       # Main HTML file (single page, ~140 lines)
├── styles.css       # Complete stylesheet with responsive media queries (~350 lines)
├── README.md        # User documentation
└── CLAUDE.md        # This file
```

## Common Development Tasks

### Update Profile Content
Edit `index.html`:
- **Name/Title**: Line ~40-42 (inside `.hero-text h1` and `.title`)
- **Bio**: Line ~44-46 (inside `.bio` paragraph)
- **Skills**: Line ~72-80 (skill cards within `.skills-grid`)
- **Experience**: Line ~85-107 (timeline items within `.timeline`)
- **Contact**: Line ~112-124 (contact cards within `.contact-links`)

### Customize Colors
Edit `styles.css` at `:root` (lines 1-9):
- `--primary`: Main brand color (currently blue `#2563eb`)
- `--accent`: Highlight color (currently orange `#f59e0b`)
- `--bg`: Background (currently dark blue `#0f172a`)
- `--text`: Text color (currently light `#f1f5f9`)

### Adjust Typography/Spacing
- Hero section font size: Line ~196-198 (`.hero-text h1`)
- Section padding: Line ~134 (`.section`)
- Timeline spacing: Line ~273-275 (`.timeline-item`)

### Test Responsiveness
1. Open `index.html` in browser
2. DevTools → F12 → Toggle device toolbar (Ctrl+Shift+M)
3. Test breakpoints: 768px (tablet), 375px (mobile)

## Architecture Notes

### Layout Structure
- **Fixed navbar** (top): Uses `position: fixed` with blur backdrop
- **Hero section**: Flexbox layout, becomes stacked on mobile
- **Skills grid**: CSS Grid with `auto-fit` (responsive columns)
- **Timeline**: Absolute positioning for vertical line, flexbox items
- **Contact section**: Grid layout with auto-fit

### Color System
Uses CSS variables (custom properties) for theming. All colors inherit from `:root` definitions, making site-wide color changes trivial.

### Responsive Strategy
- Desktop-first approach with `@media (max-width: 768px)` breakpoint
- Flexbox for hero, grid for skills/contact
- Font sizes scale down on mobile
- Multi-column layouts collapse to single column

## Testing Before Deployment

1. **Visual check**: Open `index.html` directly in browser
2. **Links**: Click all nav links (should smooth scroll)
3. **External links**: Test Contact section links (email, GitHub, LinkedIn)
4. **Mobile**: DevTools device emulation at 375px width
5. **Performance**: Simple HTML/CSS is already optimized (no build needed)

## No Build Process

This project requires **zero build tools**. Simply:
- Edit files in text editor
- Open `index.html` in browser
- Changes reflect immediately (hard refresh if needed)

## Common Gotchas

- **Images**: Current setup uses placeholder images via `https://via.placeholder.com/160`. Replace with actual image URLs.
- **Links**: Contact links use placeholder URLs (`hong@example.com`, `github.com/honggildong`). Update to real URLs.
- **Font loading**: Uses system fonts (no custom fonts). Add `@font-face` rules if custom fonts needed.
- **CSS variables**: Ensure `styles.css` is linked in HTML before any CSS depends on `:root` variables.
