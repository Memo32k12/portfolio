# Mohammad Ali Khaddour — Personal Portfolio

Bilingual (Arabic / English) personal portfolio website for **Mohammad Ali Khaddour (محمد علي خضور)** — Informatics Engineer (Software Engineering) & Professional Karate Coach in Latakia, Syria.

## Project Structure

```text
├── index.html          # Semantic HTML5 markup (RTL/LTR bilingual)
├── css/
│   └── style.css       # Stylesheet (layout, responsive rules, animations)
├── js/
│   └── main.js         # Deferred script (i18n, gallery, lightbox, WhatsApp forms)
├── assets/
│   └── images/         # 8 deduplicated JPEG assets (lazy-loaded below the fold)
├── .nojekyll           # Disables Jekyll processing on GitHub Pages
├── .gitignore
└── README.md
```

## Performance Optimizations Applied

- **Modular Separation**: Split monolithic single-file HTML into cacheable `index.html`, `css/style.css`, `js/main.js`, and external `assets/images/`.
- **Image Extraction & Deduplication**: Removed 14 inline Base64 images (including 6 exact duplicates) and extracted 8 clean JPEG files, reducing initial HTML payload by ~97%.
- **Lazy Loading & CLS Prevention**: Added `loading="lazy"`, `decoding="async"`, and explicit `width`/`height` attributes to gallery and media images, and `fetchpriority="high"` to the hero portrait.
- **Non-Blocking Script & Smooth Scrolling**: Loaded `js/main.js` with `defer`, throttled scroll progress updates with `requestAnimationFrame`, and unobserved revealed sections in `IntersectionObserver`.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub (e.g. `portfolio` or `<username>.github.io`).
2. Extract this ZIP archive and upload all files inside the folder (making sure `index.html` is at the repository root).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. Your site will be live within 1–2 minutes.
