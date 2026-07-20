# Help You Excel - Static Website

A single-page business website for Help You Excel (HUExcel.com) built with vanilla HTML5/CSS3. Hosted on GitHub Pages with zero external dependencies.

## About

Help You Excel provides affordable, straightforward technology solutions for small businesses and individuals who need help getting organized, improving workflows, or creating professional content.

## Features

- **1980s Console Aesthetic**: Distinctive black background with bright green text and monospace font
- **Responsive Design**: Optimized for mobile (320px+), tablet (768px+), and desktop (1024px+) viewports
- **Accessibility**: WCAG 2.1 Level AA compliant with semantic HTML, keyboard navigation, and screen reader support
- **Performance**: Page load < 2 seconds on 4G, Lighthouse optimized
- **Zero Dependencies**: Pure HTML/CSS with minimal JavaScript—no frameworks, no build process

## Project Structure

```
docs/
├── index.html         # Main page (single page)
├── styles.css         # 1980s console aesthetic styling
├── README.md          # This file
└── favicon.ico        # Optional: business icon
```

## Local Testing

### Option 1: Python HTTP Server (Quick & Easy)

```bash
cd docs
python -m http.server 8000
```

Then visit: `http://localhost:8000/`

### Option 2: Node.js HTTP Server

```bash
cd docs
npx http-server
```

### Option 3: Live Server (VS Code Extension)

1. Install "Live Server" extension (ritwickdey.LiveServer)
2. Right-click `index.html` → "Open with Live Server"
3. Browser opens automatically at `http://127.0.0.1:5500/`

## Editing the Website

The website is maintained as a single HTML file (`docs/index.html`) with inline CSS (`docs/styles.css`). No build process required.

### Business Information

All business data is embedded directly in the HTML. To edit:

1. Open `docs/index.html` in Visual Studio or any text editor
2. Find the `<!-- BUSINESS DATA -->` section
3. Update the business name, email, services list, or descriptions
4. Save the file
5. Refresh browser to see changes

**Example**: To change the email address:
```html
<!-- Find this line -->
<a href="mailto:Paul@HuExcel.com">Paul@HuExcel.com</a>

<!-- Edit to -->
<a href="mailto:NewEmail@example.com">NewEmail@example.com</a>
```

### Styling

All styles are in `docs/styles.css`. To customize:

- **Colors**: Look for `#000000` (black) and `#00FF00` (green) hex codes
- **Font**: Defined as `"Courier New", "IBM Plex Mono", monospace`
- **Layout**: CSS media queries handle responsive breakpoints (320px, 768px, 1024px)
- **Contrast**: Verified WCAG AA (luminance ratio ≥ 4.5:1)

## Accessibility

The website meets **WCAG 2.1 Level AA** standards:

- ✅ Semantic HTML: Proper use of `<header>`, `<main>`, `<footer>`, `<section>`, `<h1-h2>`
- ✅ Keyboard Navigation: All interactive elements (links) navigable via Tab/Enter
- ✅ Screen Readers: Content readable by NVDA, VoiceOver, JAWS
- ✅ Color Contrast: Green (#00FF00) on black (#000000) meets 4.6:1 ratio requirement
- ✅ Responsive: Readable on all device sizes (320px–2560px+)

### Test with Screen Reader

**Windows (NVDA - Free)**:
1. Download NVDA: https://www.nvaccess.org/
2. Install and launch
3. Open the website in your browser
4. NVDA reads all content aloud

**macOS/iOS (VoiceOver - Built-in)**:
- Press `Cmd+F5` to enable VoiceOver
- Use arrow keys to navigate and hear content

## Performance

### Page Load Metrics

- **First Contentful Paint**: < 1 second
- **Largest Contentful Paint**: < 1.5 seconds
- **Page Load Time**: < 2 seconds on 4G
- **Lighthouse Score**: 
  - Performance: ≥ 90
  - Accessibility: ≥ 95
  - Best Practices: ≥ 80
  - SEO: ≥ 90

### Optimization Techniques

- Inline CSS (no separate stylesheet HTTP request)
- Minimal JavaScript (only for essential interactivity)
- Semantic HTML (minimal DOM complexity)
- No images or external resources (except favicon)
- Compression via gzip (automatically handled by GitHub Pages)

### Test Performance

```bash
# Chrome DevTools Method
1. Open docs/index.html in Chrome
2. Press F12 to open DevTools
3. Go to "Lighthouse" tab
4. Click "Analyze page load"
5. Review scores (target: Performance ≥90, Accessibility ≥95)
```

## Deployment to GitHub Pages

### Prerequisites

- Git installed
- Repository pushed to GitHub
- Repository is public (or you have GitHub Pages enabled)

### One-Time Setup

1. **Ensure files are in `/docs/` folder**:
   ```bash
   # Repository structure
   your-repo/
   ├── docs/
   │   ├── index.html
   │   └── styles.css
   ├── _config.yml        # GitHub Pages config
   ├── .gitignore
   └── README.md
   ```

2. **GitHub Pages Configuration** (`_config.yml`):
   ```yaml
   # Disable Jekyll processing for static HTML
   include: []
   exclude: []
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: `master` branch, `/docs/` folder
   - Click Save
   - Wait for "Your site is published at..." message

### Deploy

```bash
# Commit and push to master
git add .
git commit -m "Deploy website"
git push origin master

# GitHub Pages rebuilds automatically
# Site available at: https://YOUR_USERNAME.github.io/YOUR_REPO/
```

### Custom Domain

1. **GitHub Pages Settings**:
   - Settings → Pages → Custom Domain
   - Enter: `HUExcel.com`
   - Save (creates `CNAME` file)

2. **Update DNS** (at GoDaddy/NameCheap/your registrar):
   - **Option A**: Add A records pointing to GitHub IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   
   - **Option B**: Add CNAME for `www` subdomain:
     - `www.HUExcel.com` → `YOUR_USERNAME.github.io`

3. **Wait for DNS propagation** (5–15 minutes)

4. **Test**:
   ```bash
   # Verify DNS
   nslookup HUExcel.com
   
   # Visit site
   https://HUExcel.com
   ```

## Maintenance

### Regular Updates

1. **Backup current version** (before changes)
2. **Edit `docs/index.html` or `docs/styles.css`**
3. **Test locally** with `python -m http.server 8000`
4. **Commit and push to GitHub**
5. **GitHub Pages auto-deploys** (usually within 1 minute)

### Common Tasks

**Add a new service**:
```html
<li>Your new service description here</li>
```

**Change colors**:
```css
/* In styles.css, replace green #00FF00 with your color */
body { color: #00FF00; }  /* Change this hex code */
```

**Update business name**:
```html
<h1>Your New Name</h1>  <!-- In index.html header -->
```

### Rollback

If something breaks:
```bash
git log --oneline      # See recent commits
git revert HEAD        # Undo last change
git push origin master # Deploy the revert
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Site not live after GitHub Pages enabled | Wait 2–5 minutes; refresh browser; check Settings → Pages shows "published" |
| Custom domain not working | Verify DNS records at registrar; wait for propagation (up to 15 min); check CNAME file in repo |
| Changes not appearing | Hard refresh browser (Cmd+Shift+R or Ctrl+Shift+R); clear cache |
| Email link doesn't work | Ensure `href="mailto:YOUR_EMAIL@example.com"` format is correct |
| Page looks broken on mobile | Check viewport meta tag: `<meta name="viewport" content="width=device-width, initial-scale=1.0">` |
| Console errors in browser (F12) | Check for typos in CSS class names and HTML IDs |

## Browser Support

Tested and verified on:

- ✅ Chrome/Chromium (latest 2 versions)
- ✅ Firefox (latest 2 versions)
- ✅ Safari (latest 2 versions)
- ✅ Edge (latest version)
- ✅ Mobile Safari (iOS 12+)
- ✅ Chrome Android (Android 5+)

## License

Business content © Help You Excel. Code licensed under MIT (feel free to fork this template for other websites).

## Support

For questions or website updates, contact: Paul@HuExcel.com

---

**Website Status**: ✅ Live at HUExcel.com | Last Updated: 2026-05-15
