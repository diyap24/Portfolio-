# Diya Patel — Portfolio

Personal portfolio for Diya Patel — Full-Stack & AI/ML Engineer.

## Files

```
portfolio/
├── index.html          # Main portfolio (single-page, all CSS + JS inline)
├── Diya-Resume.pdf     # Resume — downloaded when visitor clicks "Resume" in navbar
├── .gitignore
└── README.md
```

## Deployment

### Option 1 — GitHub Pages (free, recommended)
1. Push this folder to a GitHub repo (e.g. `diyap24/diyap24.github.io`)
2. Go to **Settings → Pages → Source: Deploy from branch → main / root**
3. Site goes live at `https://diyap24.github.io`

### Option 2 — Vercel (free, custom domain support)
1. Import the GitHub repo at vercel.com
2. Framework: **Other** (static)
3. Output directory: `.` (root)
4. Deploy → instant live URL

### Option 3 — Netlify (drag & drop)
1. Go to app.netlify.com → "Add new site" → "Deploy manually"
2. Drag the entire `portfolio/` folder onto the drop zone
3. Live in seconds

### Option 4 — Local preview
```bash
# Python (built-in)
python3 -m http.server 8080

# Then open http://localhost:8080
```

## Updating the Resume
Replace `Diya-Resume.pdf` with the new file (keep the same filename), then redeploy.

## Customisation
All content, colours, and copy live inside `index.html` — search for the relevant section:
- **Colour palette** → `:root` CSS variables at the top of `<style>`
- **Hero text** → `data-text` attributes on `#heroName`, `#heroRole`, `#heroSubtext`
- **Projects** → `const projects = [...]` array in the `<script>` block
- **GitHub stats** → `data-target` attributes on `.stat-num` elements
- **Contact links** → `<a class="endpoint">` elements in `#contact`
