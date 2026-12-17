# Owlsmith Publishing Website

A lightweight, editorial-style static website for **Owlsmith Publishing**, the independent publishing imprint for science fiction author [Lucifer Read](https://luciferread.com). Built with Jekyll for free hosting on **GitHub Pages**.

## Features
- **Editorial Dark Theme**: Custom dark obsidian and antique gold palette with responsive desktop, tablet, and mobile layouts.
- **Book Catalog**: Dedicated showcase for published titles (currently *The Radiants*, Book 1 of the *Heliopaides* saga) with purchase and preview links.
- **Author Routing**: Clean links throughout the site directing readers, reviewers, and media to [luciferread.com](https://luciferread.com) for author news, writing progress, and newsletter signups.
- **Contact Form**: Static-friendly inquiry form powered by [Formspree](https://formspree.io/).
- **Privacy-Focused Analytics**: Cookie-free pageview tracking via [GoatCounter](https://www.goatcounter.com/).
- **Self-Hosted Open-Source Fonts**: Uses *Cormorant Garamond* and *Inter* hosted locally in `assets/fonts/` with zero external font requests.
- **SEO Ready**: Configured with `jekyll-seo-tag`, `jekyll-sitemap`, and `jekyll-feed`.

## Local Development

### Prerequisites
- Ruby (3.0 or higher)
- Bundler

### Setup
1. Clone the repository.
2. Install dependencies:
   ```bash
   bundle install
   ```
3. Start the local development server:
   ```bash
   bundle exec jekyll serve
   ```
4. Open `http://localhost:4000` in your browser.

## Using This as a Template
If you are adapting this structure for your own imprint or site on **GitHub Pages**:
1. Update site identity, `url`, `baseurl`, and `goatcounter_code` in `_config.yml`.
2. Point the `<form action="...">` in `pages/contact.html` to your own Formspree endpoint.
3. Replace all logos, book covers, titles, blurbs, and imprint copy with your own original content and branding.
4. Push to GitHub and enable **Settings → Pages → Deploy from a branch (`main` / `/root`)**.

## License & Rights

### The Code
The structural code of this website (HTML, CSS, JavaScript, and Jekyll configuration) is open for you to use directly or as inspiration for your own website or publishing template.

### The Fonts
The self-hosted font files in `assets/fonts/` (*Cormorant Garamond* and *Inter*) are licensed under the **SIL Open Font License, Version 1.1** (see the `*-LICENSE.txt` files in `assets/fonts/`).

### The Content & Assets
**Copyright © Owlsmith Publishing & Lucifer Read. All rights reserved.**

All creative content and brand assets remain the intellectual property of Owlsmith Publishing and Lucifer Read, including:
- **Images & Branding**: The Owlsmith Publishing logos and emblems, book covers (*The Radiants* cover art by [Adam Fyda](https://adamfyda.com/)), and promotional graphics.
- **Text & Copy**: Book titles, synopses, blurbs, endorsement quotes, and imprint copy.

These assets may **not** be reproduced, redistributed, or used as your own. *Permission is granted for legitimate book reviews, press features, or blog spotlights, provided proper credit is given.*
