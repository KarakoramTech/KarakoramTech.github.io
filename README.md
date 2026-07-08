# KarakoramTech.github.io

AI-First Information Security — Kernel-Level Malware Detection, Zero-Trust PKI, Hardware-Rooted Cryptography

## Development

### Prerequisites

- [Hugo Extended](https://gohugo.io/installation/) (v0.139.0 or later)

### Local Development

```bash
# Install Ananke theme as a Git submodule
git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke

# Start Hugo development server
hugo server -D

# Build for production
hugo --minify
```

### GitHub Pages Deployment

1. Build the site:
   ```bash
   hugo --minify
   ```

2. The `public/` directory contains the static site. Push to `gh-pages` branch or configure GitHub Pages to serve from `/docs`.

3. Alternatively, use GitHub Actions for automated deployment (see `.github/workflows/hugo.yml` template).

## Structure

```
.
├── content/
│   ├── _index.md              # Landing page
│   ├── products/              # Product portfolio
│   ├── services/              # Consulting services
│   ├── about/                 # Company narrative
│   ├── blog/                  # Technical articles
│   └── contact/               # Contact information
├── layouts/
│   └── _default/
│       └── baseof.html        # Base template with custom fonts
├── static/
│   └── css/
│       └── custom.css         # Dark theme overrides
├── hugo.toml                  # Site configuration
└── README.md                  # This file
```

## Theme

Built on [Ananke](https://github.com/theNewDynamic/gohugo-theme-ananke) with custom dark-theme styling and monospaced typography for a cryptographic engineering aesthetic.

## License

Copyright © 2026 KarakoramTech. All rights reserved.
