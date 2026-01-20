# Malachi Patton Creative Portfolio

## Overview

This is a personal portfolio website for Malachi Patton, a creative designer and photographer. The site showcases graphic design projects, packaging work, and photography. It's built as a static website using HTML, CSS, and minimal JavaScript, with W3.CSS as the primary styling framework.

The portfolio is structured around three main content areas:
- **Projects** - Graphic design work
- **Packaging** - Product packaging designs
- **Photography** - Photography portfolio

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Static HTML Site**
- The site uses a multi-page static HTML structure rather than a single-page application
- Pages include: `index.html` (main portfolio), `about.html` (about page), `photography.html` (photography gallery)
- No build tools, bundlers, or transpilers are currently in use

**Styling Approach**
- Primary framework: W3.CSS (loaded via CDN from w3schools.com)
- Custom styles in `style.css` for project-specific design (masonry grid, typography, spacing)
- Page-specific inline styles used in `about.html` for hero sections
- Responsive design using CSS columns with media query breakpoints at 1200px, 900px, and 600px

**Layout Patterns**
- Masonry-style grid layout for project galleries using CSS `column-count`
- Fixed top navigation bar with W3.CSS utility classes
- Hero sections with centered overlay text on background images

**JavaScript**
- `script.js` exists but is currently empty
- Smooth scrolling enabled via CSS (`scroll-behavior: smooth`)

### Navigation Structure

- Top navigation bar is consistent across pages
- Uses anchor links for same-page sections (`#projects`, `#photography`)
- Uses relative paths for cross-page navigation (`about.html`, `/index.html`)

### Content Organization

- Images are stored in the root directory (e.g., `City_min.jpg`, `WTC.jpg`)
- CSS files are stored in root (`style.css`) and potentially in `css/` folder (`css/style.css` referenced in about.html)

## External Dependencies

### CSS Framework
- **W3.CSS v4** - Loaded via CDN (`https://www.w3schools.com/w3css/4/w3.css`)
  - Provides utility classes for layout, typography, cards, buttons, and responsive design
  - No local fallback currently implemented

### External Assets
- Hero image on photography page loaded from external URL (`https://wallpapercave.com/wp/wp3102516.jpg`)

### Development Tools
- npm is available in the environment (config shows update notifier for npm)
- No package.json present, indicating no npm dependencies are currently installed

### Databases & APIs
- None currently integrated
- This is a purely static site with no backend or data persistence