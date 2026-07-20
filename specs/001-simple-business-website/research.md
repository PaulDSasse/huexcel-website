# Research: Simple Business Website

**Date**: 2026-05-15  
**Purpose**: Resolve technology and implementation approach decisions for Help You Excel website

## Technology Decisions

### Static Site vs. Dynamic/CMS

**Decision**: Static HTML/CSS website  
**Rationale**: 
- Spec explicitly states "no dynamic content" and "static pages, maintainable via Visual Studio"
- GitHub Pages provides free hosting for static sites; no backend infrastructure needed
- Simplest possible architecture aligns with Constitution Principle I (Minimal Complexity)
- Single page means no routing complexity, no database, zero dependencies

**Alternatives Considered**:
- WordPress/Headless CMS: Adds complexity (PHP/database, plugins, security updates), overkill for static content
- Next.js/React SPA: Requires build process, node_modules, bundler—violates simplicity principle
- GitHub Pages with Jekyll: Adds templating layer; plain HTML/CSS is simpler for single page

---

### Hosting: GitHub Pages

**Decision**: Deploy via GitHub Pages (repository `/docs/` folder)  
**Rationale**:
- User specified "Host GitHubPages"—explicit requirement
- Free hosting, automatic deployments on git push
- Static files only—perfect fit
- Repository doubles as backup and version control for site content

**Alternatives Considered**:
- Traditional web hosting: Adds cost and maintenance burden
- Netlify: Good, but GitHub Pages is free and already integrated with repo

---

### Styling: Vanilla CSS (No Framework)

**Decision**: Custom CSS only, no Bootstrap/Tailwind/utility frameworks  
**Rationale**:
- Single page with simple layout (business info + contact) doesn't justify framework overhead
- 1980s console aesthetic is custom anyway—frameworks don't provide green-on-black by default
- Smaller bundle = faster load (< 2 sec target)
- Easier to maintain and edit in Visual Studio

**Alternatives Considered**:
- Tailwind CSS: Requires build process, contradicts no-build-process goal
- Bootstrap: Bloated for single page, adds 50KB+ CSS

---

### Interactivity: Minimal JavaScript

**Decision**: Vanilla JavaScript only, used sparingly for:
- Responsive menu toggle on mobile (if needed)
- Email link fallback for older browsers
- No frameworks (Vue/React) required

**Rationale**:
- Most functionality is static text and links
- Mobile responsiveness achieved via CSS media queries
- Minimal JS keeps bundle small and loading fast

**Alternatives Considered**:
- React/Vue: Overkill for this use case, requires build tooling
- jQuery: Unnecessary—vanilla JS is fine for simple interactions

---

### 1980s Console Aesthetic

**Decision**: 
- Background: `#000000` (black)
- Text: `#00FF00` (phosphor green) with optional `#00AA00` (darker green) for hover/secondary text
- Font: Monospace (system fonts: `"Courier New", "IBM Plex Mono", monospace`)
- Additional: Optional monospace borders/lines using ASCII characters or CSS borders

**Rationale**:
- User explicitly requested "1980 console application...Black screen, green text"
- Achievable with pure CSS (no images or custom fonts needed for basic aesthetic)
- Nostalgic but readable; green phosphor is easier on eyes than pure white
- Aligns with Principle IV (Observable and Maintainable)—accessible color contrast

**Alternatives Considered**:
- Custom pixel fonts: Would require web fonts, adds load time
- Amber text (#FFAA00): Classic terminal color, but user specified green

---

### Accessibility Strategy

**Decision**: WCAG 2.1 Level AA compliance via:
- Semantic HTML (`<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`)
- Alt text for any images
- Sufficient color contrast (luminance ratio ~4.5:1 for green on black)
- Keyboard navigation support (tab order, focus indicators)
- Responsive design (mobile-first CSS media queries)

**Rationale**:
- Spec requires "WCAG 2.1 Level AA accessibility standards"
- Success Criterion SC-005 validates compliance
- Semantic HTML aids screen readers and search engines

**Validation**:
- Test with axe DevTools (automated accessibility checker)
- Manual keyboard navigation testing
- Mobile device testing (iPhone Safari, Chrome Android)

---

### Performance Strategy

**Decision**: Target < 2 seconds page load via:
- Single HTML file (minimal requests)
- Inline critical CSS (no separate CSS request if <15KB)
- Optimize images for web (if any)
- No external dependencies, no CDN delays
- Gzip compression enabled (GitHub Pages default)

**Rationale**:
- Spec requires "load and render all content within 2 seconds"
- Success Criterion SC-003 validates via Lighthouse
- Single page means single HTTP request (optimal)

**Validation**:
- Lighthouse audit (performance, accessibility, best practices)
- Real device testing on 4G throttling

---

### Visual Studio Editability

**Decision**: 
- Plain HTML/CSS/JS files in `/docs/` folder
- No build process—edit, save, commit, deploy
- Include inline documentation in HTML for easy updates

**Rationale**:
- User specified "maintainable via Visual Studio"
- VS supports HTML/CSS/JS natively; no extensions needed
- No build step = faster iteration cycles

**Implementation**:
- Clear file structure in `/docs/`
- Comments in HTML explain business info sections for easy editing
- CSS variables for colors (makes aesthetic adjustments simple)

---

## Unresolved Decisions (Clarified by User Input)

| Item | Decision | Source |
|------|----------|--------|
| Business name | Help You Excel (HUExcel.com) | User input |
| Email | Paul@HuExcel.com | User input |
| Domain | HUExcel.com | User input |
| Hosting | GitHub Pages | User input |
| Aesthetic | 1980s console (black, green, monospace) | User input |
| Business description | Provided (Services list included) | User input |
| Mobile support | iPhone and Android | User input |

---

## Summary

**All technology decisions confirmed. No blockers to Phase 1 design.**

- Static HTML/CSS/minimal JS architecture
- GitHub Pages hosting
- Custom CSS for 1980s console aesthetic
- WCAG 2.1 AA accessibility compliance
- Performance target achievable with single page
- Fully editable in Visual Studio

**Ready to proceed to Phase 1: Generate data-model.md, contracts/, quickstart.md**
