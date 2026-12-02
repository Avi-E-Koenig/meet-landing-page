# Frontend Mentor - Meet landing page solution

This is a solution to the [Meet landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/meet-landing-page-rbTDS6OUR). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Running it locally](#running-it-locally)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Known trade-offs](#known-trade-offs)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive landing page for a group video chat app, with a hero framed by profile photos, a four-photo features section and a tinted call-to-action banner; the three buttons have matching hover and keyboard focus styles, and "What is it?" jumps to the features section.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![Meet landing page at desktop width](./screenshot.jpg)

### Links

- Solution URL: [Meet landing page on Frontend Mentor](https://www.frontendmentor.io/solutions/meet-landing-page-with-css-grid-display-contents-and-sass-4xCT6tiaHu)
- Repository URL: [github.com/Avi-E-Koenig/meet-landing-page](https://github.com/Avi-E-Koenig/meet-landing-page)
- Live Site URL: [avi-e-koenig.github.io/meet-landing-page](https://avi-e-koenig.github.io/meet-landing-page/)

## My process

Colors, type sizes and spacing come from the Figma file. The layout was compared with the mobile, tablet and desktop frames and checked from 320px to 1920px in Chromium, WebKit and Firefox.

### Built with

- Semantic HTML5 markup
- Sass (modules, tokens and mixins)
- CSS Grid and Flexbox
- CSS custom properties for the button themes
- Mobile-first layout with two `em` breakpoints
- GitHub Actions to compile the Sass and deploy to GitHub Pages
- Google Fonts (Red Hat Display 500, 900)

### Running it locally

The compiled CSS is not committed, so build it once before opening `index.html`:

```bash
npm ci
npm run build # or: npm run dev, to watch
```

### What I learned

**One set of photos, two layouts.** On mobile and tablet the two groups of faces sit side by side above the title. On desktop they go on either side of it. `display: contents` removes the wrapper there, so each image becomes a grid item of the hero and no markup is duplicated:

```scss
.hero__faces {
  display: flex;
  justify-content: center;

  @media (min-width: $bp-desktop) {
    display: contents;
  }
}
```

**The tinted photo.** The supplied photo has no tint, so the banner layers a 90% cyan gradient over it. I got the 90% by comparing the photo's tonal range with the Figma render.

### What tripped me up

**The faces row stretched the whole hero.** It is wider than a phone screen on purpose, and as a grid item it widened the only column to 433px at a 375px viewport. The text went off-center and the buttons stopped stacking. `grid-template-columns: minmax(0, 1fr)` lets the column stay at the available width while the photos run off both edges.

**Large default fonts.** With a 20px browser default font on a 320px screen, the title wrapped to four lines. A `clamp()` size brings it back to two and still gives 40px at 375px.

### Known trade-offs

I kept the design's default colors, and some don't reach the 4.5:1 that WCAG AA asks for: grey body text (3.36:1), white on the cyan button and the small cyan heading (3.22:1), and the "v1.3" labels (2.32:1 on cyan, 2.87:1 on purple). The white text on the cyan banner is in the same range.

The one place I changed the design is button hover and focus. White text there would be 1.97:1 on cyan and 2.65:1 on purple, so it turns dark instead.

### Continued development

- Offer a higher-contrast palette with `prefers-contrast: more`.
- Self-host the fonts (subset WOFF2) instead of using Google Fonts.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the work, chose Sass, and decided how to handle contrast. Claude drafted the markup, Sass, workflow and this README, and read the exact values from the Figma file.
- Verification was tool-driven: a width sweep in three browser engines (plus Firefox with a 20px default font), side-by-side comparison with the Figma frames, automated hover and keyboard focus checks, and WCAG contrast calculations.
- The width sweep caught the stretched hero and the four-line title.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
