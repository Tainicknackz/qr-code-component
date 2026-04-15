# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![Screenshot [Desktop]](./screenshots/Screenshot%20[Desktop].png)
![Screenshot [Mobile]](./screenshots/Screenshot%20[Mobile].png)

### Links

- Solution URL: https://github.com/Tainicknackz/qr-code-component
- Live Site URL: https://resplendent-peony-5f6d21.netlify.app/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Responsive design (media queries)

### What I learned

- How to build a design system using CSS variables
- The difference between fluid scaling (clamp()) and media queries
- How to correctly use the BEM naming
- How to create responsive layouts using Flexbox

```css
:root {
  /* COLORS */
  --clr-white: hsl(0, 0%, 100%);
  --clr-slate-300: hsl(212, 45%, 89%);
  --clr-slate-900: hsl(218, 44%, 22%);
  --clr-slate-500: hsl(216, 15%, 48%);

  /* SPACING */
  --space-xs: 0.5rem;
  --space-sm: 0.75rem;
  --space-md: 1rem;
  --space-lg: 2rem;

  /* TYPOGRAPHY [DESKTOP] */
  --fs-xs: 0.75rem;
  --fs-sm: 0.9375rem;
  --fs-md: 1rem;
  --fs-lg: 1.5rem;

  /* TYPOGRAPHY [MOBILE] */
  --fs-sm-mobile: 0.875rem;
  --fs-md-mobile: 1.4rem;

  /* RADIUS */
  --radius-md: 12px;
  --radius-lg: 20px;

  /* SHADOW */
  --shadow-card:
    0 10px 25px rgba(31, 50, 81, 0.08), 0 4px 10px rgba(31, 50, 81, 0.05);
  --shadow-text: 0 0 4px rgba(255, 255, 255, 0.3), 0 1px 2px rgba(0, 0, 0, 0.4);
  --shadow-text-hover:
    0 0 6px rgba(255, 255, 255, 0.6), 0 0 12px rgba(255, 255, 255, 0.4);
}

}
```

### These variables ensure:

- Consistency across the UI
- Easy maintenance and scalability
- More design control

### Continued development

- Replace media queries with clamp() for fluid typography
- Explore building resuable UI components from this card
- Implement dark mode using CSS variables

### AI Collaboration

AI tools (ChatGPT) were used to:

- Review and refactor CSS into a scalable system
- Debug issues (e.g., CSS variables)
- learn modern CSS concepts like: clamp() vs media queries and Design setup
  This helped improve both code quality and the concept of understanding

## Author

- GitHub: https://github.com/Tainicknackz
- Frontend Mentor - https://www.frontendmentor.io/profile/Tainicknackz
