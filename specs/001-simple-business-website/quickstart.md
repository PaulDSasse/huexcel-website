# Quickstart: Simple Business Website

**Date**: 2026-05-15  
**Audience**: Developers and business owner (Paul)  
**Goal**: Deploy Help You Excel website to HUExcel.com in < 30 minutes

---

## Prerequisites

- Git installed
- Text editor or Visual Studio (free community edition)
- Web browser (Chrome, Firefox, or Safari for testing)
- GitHub account (for GitHub Pages hosting)
- Domain DNS access (to point HUExcel.com to GitHub Pages)

---

## Step 1: Repository Setup (5 minutes)

### Option A: Using Existing Repository

If working in the current repository:

```bash
cd c:\__Code\website
git status
```

Confirm you're in the correct branch: `master`

### Option B: Create New Repository

If starting fresh:

```bash
# Create new folder
mkdir HUExcel
cd HUExcel

# Initialize git
git init
git config user.name "Paul"
git config user.email "Paul@HuExcel.com"

# Create GitHub repo and set origin
git remote add origin https://github.com/YOUR_USERNAME/HUExcel.git
```

---

## Step 2: Create Project Structure (2 minutes)

Create the following folder and files:

```
HUExcel/
├── docs/                      # GitHub Pages root (IMPORTANT: must be "docs")
│   ├── index.html            # Main page (copy from template below)
│   ├── styles.css            # Stylesheet (copy from template below)
│   └── README.md             # Deployment notes
├── _config.yml               # GitHub Pages config (see below)
└── .gitignore                # Standard git ignore
```

### Create `_config.yml` (Disable Jekyll Processing)

```yaml
# GitHub Pages configuration
theme: null
future: false
```

This prevents GitHub Pages from processing Jekyll templates (we want raw HTML/CSS).

### Create `.gitignore`

```
.DS_Store
*.swp
*.swo
node_modules/
```

---

## Step 3: Create HTML Page (10 minutes)

Create `/docs/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Help You Excel - Practical Technology Help for Small Businesses</title>
    <meta name="description" content="Affordable technology solutions for small businesses and individuals.">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header role="banner">
        <h1>Help You Excel</h1>
        <p class="tagline">Practical Technology Help for Small Businesses</p>
    </header>

    <main>
        <section id="about">
            <h2>About</h2>
            <p>Help You Excel provides affordable, straightforward technology solutions for small businesses and individuals who need help getting organized, improving workflows, or creating professional content — without the complexity or cost of a large agency.</p>
            <p>Whether you need a custom spreadsheet, a simple database, or basic video production support, the goal is the same: practical tools that help your business run better.</p>
        </section>

        <section id="services">
            <h2>Services Include</h2>
            <ul>
                <li>Microsoft Excel spreadsheet design and automation</li>
                <li>Microsoft Access database development</li>
                <li>Simple and affordable video production</li>
                <li>Small business technology support</li>
                <li>Process organization and workflow improvement</li>
                <li>General problem-solving for everyday tech challenges</li>
            </ul>
        </section>

        <section id="approach">
            <h2>A Practical Approach</h2>
            <p>Not every business needs enterprise software or expensive production services. Sometimes you just need someone who can understand the problem, build a solution that works, and explain it in plain English.</p>
            <p>Help You Excel focuses on flexible, right-sized solutions tailored to small business needs and budgets.</p>
        </section>
    </main>

    <footer role="contentinfo">
        <section id="contact">
            <h2>Get in Touch</h2>
            <p>If you have a project, idea, or technology challenge you'd like to discuss, reach out and start the conversation.</p>
            <p><strong>Email:</strong> <a href="mailto:Paul@HuExcel.com">Paul@HuExcel.com</a></p>
            <p><strong>Website:</strong> HUExcel.com</p>
        </section>
    </footer>

    <script>
        // Optional: Simple analytics or future interactivity
        console.log("Help You Excel website loaded");
    </script>
</body>
</html>
```

---

## Step 4: Create Stylesheet (10 minutes)

Create `/docs/styles.css`:

```css
/* 1980s Console Aesthetic Stylesheet */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: #000000;
    color: #00FF00;
    font-family: "Courier New", "IBM Plex Mono", monospace;
    line-height: 1.6;
    font-size: 16px;
    padding: 20px;
}

/* Typography */
h1, h2, h3 {
    font-weight: bold;
    margin-bottom: 1rem;
    text-transform: uppercase;
    letter-spacing: 2px;
}

h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
    border-bottom: 2px solid #00FF00;
    padding-bottom: 0.5rem;
}

h2 {
    font-size: 1.8rem;
    margin-top: 2rem;
    color: #00AA00;
}

p {
    margin-bottom: 1rem;
}

/* Links */
a {
    color: #00FF00;
    text-decoration: underline;
    transition: color 0.2s ease;
}

a:hover, a:focus {
    color: #00AA00;
    outline: 2px solid #00FF00;
    outline-offset: 2px;
}

a:focus {
    outline: 2px solid #00FF00;
}

/* Sections */
header {
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 2px solid #00FF00;
}

header .tagline {
    font-size: 0.9rem;
    color: #00AA00;
    font-style: italic;
}

main {
    max-width: 800px;
    margin: 0 auto 2rem;
}

section {
    margin-bottom: 2rem;
}

section#about {
    padding: 1rem;
    border-left: 2px solid #00FF00;
    border-right: 2px solid #00FF00;
    margin-bottom: 1rem;
}

section#services ul {
    list-style: none;
    margin: 1rem 0;
    padding-left: 1.5rem;
}

section#services li {
    margin-bottom: 0.8rem;
    padding-left: 1.5rem;
    position: relative;
}

section#services li::before {
    content: "> ";
    position: absolute;
    left: 0;
    color: #00AA00;
}

footer {
    border-top: 2px solid #00FF00;
    padding-top: 1rem;
    margin-top: 2rem;
    text-align: center;
}

section#contact {
    margin-top: 1rem;
}

section#contact strong {
    color: #00AA00;
}

/* Responsive Design */
@media (max-width: 768px) {
    body {
        padding: 16px;
        font-size: 14px;
    }

    h1 {
        font-size: 1.8rem;
    }

    h2 {
        font-size: 1.4rem;
    }

    main {
        margin: 0 auto 1rem;
    }

    section {
        margin-bottom: 1.5rem;
    }
}

@media (max-width: 480px) {
    body {
        padding: 12px;
        font-size: 13px;
        line-height: 1.5;
    }

    h1 {
        font-size: 1.5rem;
        border-bottom: 1px solid #00FF00;
    }

    h2 {
        font-size: 1.2rem;
    }

    section#about {
        border-left: 1px solid #00FF00;
        border-right: 1px solid #00FF00;
    }

    footer {
        border-top: 1px solid #00FF00;
    }
}

/* Accessibility: Print Styles */
@media print {
    body {
        background-color: white;
        color: black;
    }

    a {
        color: blue;
        text-decoration: underline;
    }

    h1, h2 {
        border-color: black;
        color: black;
    }
}
```

---

## Step 5: Test Locally (3 minutes)

### Option A: Python Simple Server (Recommended)

```bash
cd docs
python -m http.server 8000
```

Then open: `http://localhost:8000`

### Option B: Live Server Extension (VS Code)

1. Install "Live Server" extension
2. Right-click `index.html` → "Open with Live Server"
3. Browser opens automatically

### Testing Checklist

- [ ] Business name visible and prominent
- [ ] All services listed
- [ ] Email link is clickable
- [ ] Green text on black background is readable
- [ ] Page looks good on phone (mobile responsive)
- [ ] No JavaScript errors in console (F12 Dev Tools)

---

## Step 6: Validate Accessibility (2 minutes)

### Using axe DevTools (Browser Extension)

1. Install [axe DevTools](https://www.deque.com/axe/devtools/) for your browser
2. Open the page in browser
3. Run axe DevTools: Right-click → "Inspect" → "axe DevTools" tab
4. Check for violations
5. Ensure no Level AA violations

### Using Lighthouse (Built-in Chrome)

1. Open page in Chrome
2. Press `F12` (DevTools)
3. Click "Lighthouse" tab
4. Select "Desktop" or "Mobile"
5. Click "Analyze page load"
6. Check scores:
   - **Performance**: ≥ 90
   - **Accessibility**: ≥ 95
   - **Best Practices**: ≥ 80

---

## Step 7: Commit and Push to Git (2 minutes)

```bash
git add .
git commit -m "feat: initial help you excel website with 1980s console aesthetic"
git push origin master
```

---

## Step 8: Deploy to GitHub Pages (5 minutes)

### Enable GitHub Pages

1. Go to repository on GitHub
2. Navigate to **Settings** → **Pages**
3. Under **Source**, select:
   - Branch: `master` (or `main`)
   - Folder: `/docs`
4. Click **Save**
5. Wait 1–2 minutes for deployment

GitHub will display: "Your site is published at `https://HUExcel.github.io`"

### Configure Custom Domain

1. In GitHub repo **Settings** → **Pages** → **Custom Domain**
2. Enter: `HUExcel.com`
3. Click **Save**
4. GitHub generates `CNAME` file

### Update DNS Records (At Your Domain Registrar)

For DNS registrar (GoDaddy, NameCheap, etc.):

**Option A: Using A Records (Recommended)**

Add four A records pointing to GitHub's IP addresses:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**Option B: Using CNAME**

Point `www` subdomain to: `HUExcel.github.io`

(Full domain CNAME isn't standard; use A records for root domain)

### Verify Deployment

1. Wait 5–15 minutes for DNS propagation
2. Visit `https://HUExcel.com` in browser
3. Confirm page loads with correct content

---

## Step 9: Future Maintenance

### Editing Content in Visual Studio

1. Open the repository in Visual Studio
2. Navigate to `/docs/index.html`
3. Edit business description, services, or contact info
4. Save file
5. Commit and push:
   ```bash
   git add docs/index.html
   git commit -m "docs: update services description"
   git push origin master
   ```
6. Changes deploy automatically within 1–2 minutes

### Editing Styling

1. Open `/docs/styles.css`
2. Modify colors, fonts, spacing as needed
3. Test locally with Live Server or Python server
4. Commit and push when ready
5. Changes live automatically

### No Build Process Needed

- No npm, no webpack, no build step
- Edit HTML/CSS directly
- Push to GitHub, and it's live

---

## Troubleshooting

### Page Not Loading After Push

- **Issue**: GitHub Pages takes 1–2 minutes to deploy
- **Solution**: Wait and refresh (`Ctrl+Shift+R` hard refresh)

### Domain Not Pointing to Site

- **Issue**: DNS changes can take up to 48 hours to propagate
- **Solution**: Check DNS records; use online DNS checker (e.g., [MXToolbox](https://mxtoolbox.com))

### Green Text Not Showing

- **Issue**: Stylesheet not loading
- **Solution**: Check browser console (F12) for CSS errors; verify `styles.css` exists in `/docs/`

### Accessibility Violations

- **Issue**: axe DevTools reports contrast issues
- **Solution**: Verify colors in `styles.css` match contract (#000000 background, #00FF00 text)

---

## Success Checklist

- [ ] Repository created and committed
- [ ] `/docs/index.html` and `styles.css` created
- [ ] Local testing passed (all acceptance scenarios)
- [ ] Lighthouse scores: Performance ≥ 90, Accessibility ≥ 95
- [ ] No axe DevTools violations at Level AA
- [ ] GitHub Pages enabled and deployed
- [ ] Custom domain DNS configured
- [ ] Website accessible at `https://HUExcel.com`
- [ ] Mobile (iPhone/Android) responsive
- [ ] Owner (Paul) can edit HTML in Visual Studio

---

## Next Steps

After initial deployment:

1. **Monitor Analytics** (optional): Add Google Analytics to track visitors
2. **Future Features**: Consider adding:
   - Portfolio/examples section
   - Simple contact form (using Formspree or similar service, if needed)
   - Blog or case studies (keep static, or use GitHub Pages Jekyll)
3. **Iterate**: Gather feedback from visitors and update content/styling accordingly

---

## Support

For questions or issues:
- Check [GitHub Pages Documentation](https://docs.github.com/en/pages)
- Review [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- Use axe DevTools for accessibility issues
- Use Lighthouse for performance diagnostics
