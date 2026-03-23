# Privacy Center

A centralized hub for privacy policies, terms of service, and support pages across all projects.

**Live URL:** `https://<username>.github.io/privacy-center/`

---

## Structure

```
privacy-center/
├─ index.html              # Main hub — links to all projects
├─ assets/
│  └─ style.css            # Shared styles
├─ shared/
│  └─ logo.png             # Shared assets (images, icons)
├─ audible-loop/
│  └─ index.html           # Audible Loop privacy policy
├─ project-b/
│  └─ index.html           # Project B privacy policy
└─ project-c/
   └─ index.html           # Project C privacy policy
```

## URLs

| Page | URL |
|------|-----|
| Hub | `https://<username>.github.io/privacy-center/` |
| Audible Loop | `https://<username>.github.io/privacy-center/audible-loop/` |
| Project B | `https://<username>.github.io/privacy-center/project-b/` |
| Project C | `https://<username>.github.io/privacy-center/project-c/` |

## Adding a New Project

1. Create a new folder: `<project-name>/`
2. Add `<project-name>/index.html`
3. Link it from `index.html`

Each project folder can later expand to include:
- `index.html` — Privacy Policy
- `terms.html` — Terms of Service
- `support.html` — Support page
- `data-deletion.html` — Data deletion request

## GitHub Pages Setup

1. Go to **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `root`
