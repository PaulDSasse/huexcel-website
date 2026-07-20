# Interface Contract: Website HTML Structure

**Date**: 2026-05-15  
**Format**: HTML5 Semantic Structure  
**Target**: Static website served via GitHub Pages

## Page Contract

The website MUST render a single HTML page with the following structural contract.

### Required Sections

#### 1. Document Head

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Help You Excel - Practical Technology Help</title>
    <meta name="description" content="Affordable technology solutions for small businesses.">
    <link rel="stylesheet" href="styles.css">
</head>
```

**Contract**:
- `charset`: UTF-8 (required)
- `viewport`: Responsive design meta tag (required)
- `title`: Must include business name; visible in browser tab
- `description`: Brief summary for search engines and sharing
- `styles.css`: External stylesheet reference

---

#### 2. Header Section

```html
<header role="banner">
    <h1>Help You Excel</h1>
    <p class="tagline">Practical Technology Help for Small Businesses</p>
</header>
```

**Contract**:
- `<h1>`: Business name, exactly once per page (accessibility requirement)
- `<p class="tagline">`: Business tagline, secondary styled text
- Semantic role: `banner` (implies header landmark)
- **Styling**: Must use 1980s console aesthetic (green text, black background, monospace font)

---

#### 3. Main Content Section

```html
<main>
    <section id="about">
        <h2>About</h2>
        <p>Help You Excel provides affordable, straightforward technology solutions...</p>
    </section>
    
    <section id="services">
        <h2>Services Include</h2>
        <ul>
            <li>Microsoft Excel spreadsheet design and automation</li>
            <li>Microsoft Access database development</li>
            <!-- ... more services ... -->
        </ul>
    </section>
    
    <section id="approach">
        <h2>A Practical Approach</h2>
        <p>Not every business needs enterprise software...</p>
    </section>
</main>
```

**Contract**:
- `<main>`: Single main landmark (accessibility requirement)
- `<section id="...">`: Logical sections with unique IDs
- `<h2>`: Section headers (hierarchy: h1 for title, h2 for sections)
- `<ul>` or `<ol>`: Service list (semantic list structure)
- All text content must be present in HTML (not hidden by CSS)

---

#### 4. Footer / Contact Section

```html
<footer role="contentinfo">
    <section id="contact">
        <h2>Get in Touch</h2>
        <p><a href="mailto:Paul@HuExcel.com">Paul@HuExcel.com</a></p>
        <p>Domain: <strong>HUExcel.com</strong></p>
    </section>
</footer>
```

**Contract**:
- `<footer>`: Footer landmark (accessibility requirement)
- `role="contentinfo"`: Semantic landmark role
- Email must be clickable link: `<a href="mailto:...">`
- Phone number (if present) must be clickable: `<a href="tel:...">`
- All contact info must be easily locatable (not buried below fold)

---

### Accessibility Contract

1. **Semantic HTML**:
   - `<header>`, `<main>`, `<footer>`, `<section>`, `<h1>–<h6>`, `<nav>` where applicable
   - Avoid `<div>`-only layouts

2. **Heading Hierarchy**:
   - Single `<h1>` (business name)
   - Sections use `<h2>`
   - No skipped heading levels (h1 → h3 not allowed)

3. **Link and Button Contracts**:
   - All links must have descriptive text (not "click here")
   - Email links: `<a href="mailto:email@example.com">email@example.com</a>`
   - All links must be keyboard-accessible

4. **Color Contrast**:
   - Text color (#00FF00) on background (#000000) must meet WCAG AA standard (luminance ratio ≥ 4.5:1)
   - Hover/focus states must also meet contrast requirement

5. **Focus Indicators**:
   - All interactive elements must have visible focus indicators
   - Focus outline must be visible and styled appropriately

6. **Mobile Responsiveness**:
   - Page must be readable on 320px wide viewport (iPhone SE)
   - Text must not require horizontal scrolling
   - Touch targets (links, buttons) must be ≥ 44px × 44px

---

### Visual Styling Contract

1. **Color Scheme**:
   - Background: `#000000` (black)
   - Primary text: `#00FF00` (bright phosphor green)
   - Secondary/hover text: `#00AA00` (darker green) or shade thereof
   - No additional colors needed (monochrome retro aesthetic)

2. **Font Contract**:
   - Primary: Monospace system fonts: `"Courier New", "IBM Plex Mono", monospace`
   - No custom web fonts required (faster load)

3. **Layout Contract**:
   - Single column layout (mobile-first)
   - Max width on desktop (optional): ~800px for readability
   - Padding: Minimum 16px on mobile, 32px on desktop
   - Line height: ≥1.5 for readability

4. **Styling via CSS**:
   - No inline styles in HTML (all styling in `styles.css`)
   - CSS classes for semantic meaning (e.g., `.tagline`, `.service-list`)

---

### JavaScript Contract

**Allowed**:
- Responsive menu toggle (if multi-section nav needed)
- Email fallback for older browsers
- Analytics tracking (optional)

**Not Allowed**:
- Framework dependencies (React, Vue, Angular)
- Build tools or transpilation
- External API calls
- Form processing (no form submission beyond mailto/tel links)

---

### Performance Contract

1. **Page Load**:
   - Initial HTML + CSS must load in < 2 seconds (4G throttling)
   - No render-blocking JavaScript
   - Fonts must load synchronously (none, using system fonts)

2. **Bundle Sizes**:
   - HTML: < 30 KB
   - CSS: < 15 KB (inline if <15KB, otherwise external)
   - JavaScript (if used): < 10 KB

3. **HTTP Requests**:
   - Primary: 1 HTML request
   - CSS: 1 external stylesheet (or inlined)
   - JS: 1 external script (if needed, otherwise inline)
   - Images: 0–3 optimized images (JPG/PNG/WebP)
   - **Total**: 2–4 HTTP requests max

---

### Testing Contract

Before deployment, MUST validate:

1. **Accessibility**:
   - axe DevTools: No violations (Level AA)
   - Manual keyboard navigation: Tab order is logical
   - Screen reader test (NVDA/JAWS on Windows, VoiceOver on Mac)

2. **Performance**:
   - Lighthouse: Performance score ≥ 90, Accessibility ≥ 95

3. **Responsive Design**:
   - iPhone 12/SE: Text readable, no horizontal scroll
   - iPad: Layout adapts to tablet width
   - Desktop: Layout displays correctly at 1024px+

4. **Cross-Browser**:
   - Chrome (latest)
   - Firefox (latest)
   - Safari (latest)
   - Mobile Safari (iOS 14+)
   - Chrome Mobile (Android 10+)

---

## Example Valid HTML (Minimal)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Help You Excel</title>
    <style>
        body {
            background-color: #000000;
            color: #00FF00;
            font-family: "Courier New", monospace;
            padding: 2rem;
        }
        a { color: #00FF00; }
        a:hover { color: #00AA00; }
    </style>
</head>
<body>
    <header role="banner">
        <h1>Help You Excel</h1>
        <p class="tagline">Practical Technology Help for Small Businesses</p>
    </header>
    
    <main>
        <section id="about">
            <h2>About</h2>
            <p>...</p>
        </section>
        <section id="services">
            <h2>Services Include</h2>
            <ul>
                <li>Service 1</li>
                <li>Service 2</li>
            </ul>
        </section>
    </main>
    
    <footer role="contentinfo">
        <section id="contact">
            <h2>Get in Touch</h2>
            <p><a href="mailto:Paul@HuExcel.com">Paul@HuExcel.com</a></p>
        </section>
    </footer>
</body>
</html>
```

---

## Non-Compliance Examples

❌ **Invalid**: No `<h1>` tag  
❌ **Invalid**: Multiple `<h1>` tags  
❌ **Invalid**: Skipped heading levels (h1 → h3)  
❌ **Invalid**: Color contrast < 4.5:1 (WCAG AA failure)  
❌ **Invalid**: Focus indicators hidden (CSS `outline: none` with no alternative)  
❌ **Invalid**: No semantic landmarks (`<header>`, `<main>`, `<footer>`)  
❌ **Invalid**: Form with POST submission (use mailto: instead)  
❌ **Invalid**: Images without alt text  
❌ **Invalid**: External CSS/JS dependencies not listed/approved  

---

## Deployment Contract

1. **GitHub Pages**:
   - Files must be in `/docs/` folder at repository root
   - `index.html` is entry point
   - MUST have `_config.yml` with `theme: null` or equivalent (disable Jekyll processing)

2. **Domain**:
   - GitHub Pages custom domain: `HUExcel.com`
   - Requires DNS CNAME or A record configuration (outside this contract)

3. **Version Control**:
   - All files committed to git
   - Deployment is automatic on push to main/master branch

---

## Success Criteria Mapping

| SC-001 | Locatable within 5 seconds | Header prominently styled in console aesthetic; Contact section visible |
| SC-002 | Mobile/tablet/desktop rendering | Responsive CSS with media queries; console aesthetic visible on all sizes |
| SC-003 | < 2 sec load time | Single HTML file, inline CSS, minimal JS; Performance audit required |
| SC-004 | Owner approval | Owner can edit HTML in Visual Studio; clear comments guide content updates |
| SC-005 | WCAG 2.1 AA | Semantic HTML, color contrast ≥4.5:1, keyboard accessible |
